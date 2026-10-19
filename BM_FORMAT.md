# BM / BF_Movie 格式说明

本文根据当前工程里的 `bm_gui.py` 与 `bm_decoder.c` 反推整理，面向本项目支持的 `.bm` / `BF_Movie` 动画资源。字段含义以现有解码器行为为准；未被代码使用或尚未完全确认的字段会明确标注为“未知/推测”。

## 1. 项目代码概览

当前工程核心由两部分组成：

- `bm_gui.py`
  - PyQt6 图形界面入口。
  - 负责选择输入/输出、批量转换、视频导出、透明处理、去黑底、去块/去噪、Ren'Py 输出等上层流程。
  - 内置 Python 版 BM 解码器，作为 `bm_decoder.dll` 不可用或失败时的回退路径。
- `bm_decoder.c`
  - C 版单帧解码器，编译成 `bm_decoder.dll`。
  - 由 `bm_gui.py` 通过 `ctypes` 加载调用。
  - 负责 Huffman、DCT、YCbCr 转 RGB、Alpha 解码等耗时核心步骤。

大体流程是：

1. GUI 读取 `.bm` 文件头，取得宽、高、位深、帧率、量化表。
2. 读取帧偏移表，定位每帧压缩数据。
3. 对每帧优先调用 C 解码器。
4. 若 C 解码器不可用或失败，回退到 Python 解码器。
5. 将解出的 RGBA 帧保存为 PNG 序列，或交给 FFmpeg 输出 WebM / MOV / APNG / MP4 / MPG。

## 2. BM 文件整体结构

BM 文件可以看成一个逐帧动画容器，文件级结构如下：

```text
+----------------------+ 0x0000
| 文件头 / Header      |
+----------------------+ 0x0040
| 量化表 / Quant table |
+----------------------+ 0x00C0
| 帧偏移表             |
+----------------------+
| 第 0 帧压缩数据      |
+----------------------+
| 第 1 帧压缩数据      |
+----------------------+
| ...                  |
+----------------------+
```

所有已确认的整数均按小端序读取。

## 3. 文件头字段

当前代码中确认使用的头部字段如下：

| 偏移 | 长度 | 类型 | 含义 |
|---:|---:|---|---|
| `0x00` | 16 | bytes | 文件标识区，前 8 字节包含 ASCII `BF_Movie` |
| `0x10` | 4 | u32 | 未确认，当前解码器不使用 |
| `0x14` | 4 | u32 | 图像宽度 |
| `0x18` | 4 | u32 | 图像高度 |
| `0x1C` | 4 | u32 | 位深，当前主要处理 24 / 32 bpp |
| `0x20` | 4 | u32 | 未确认，当前解码器不使用 |
| `0x24` | 4 | u32 | 文件头帧率 |
| `0x28` | 4 | u32 | 观察上常与帧数一致，但代码不依赖它 |
| `0x2C` | 4 | u32 | 未确认，当前解码器不使用 |
| `0x30` | 16 | bytes | 保留/未知 |
| `0x40` | 128 | bytes | 量化表，前 64 字节为亮度表，后 64 字节为色度表 |
| `0xC0` | 变长 | u32[] | 帧偏移表，每项是某帧在文件内的绝对偏移 |

示例：`ani003a.bm` 的头部可见：

```text
0x00: 42 46 5F 4D 6F 76 69 65 ... -> "BF_Movie"
0x14: 00 05 00 00 -> width  = 1280
0x18: D0 02 00 00 -> height = 720
0x1C: 18 00 00 00 -> bpp    = 24
0x24: 1E 00 00 00 -> fps    = 30
0xC0: 28 02 00 00 -> first frame offset = 0x228
```

## 4. 帧偏移表

帧偏移表从 `0xC0` 开始，每项 4 字节小端无符号整数。

读取规则来自 `read_frame_offsets()`：

1. 跳到 `0xC0`。
2. 连续读取 u32 offset。
3. 第一项就是第 0 帧压缩数据在文件内的绝对偏移。
4. 当当前读表位置 `>= 第一帧偏移` 时停止。
5. 相邻两个偏移的差值就是一帧压缩数据长度。
6. 最后一帧长度为 `file_size - last_frame_offset`。

因此，帧数不是必须从文件头字段读取，而是由偏移表项数确定。

伪代码：

```text
seek(0xC0)
frame_offsets = []
while true:
    pos = tell()
    if frame_offsets 非空 and pos >= frame_offsets[0]:
        break
    offset = read_u32le()
    if offset < pos:
        break
    frame_offsets.append(offset)
```

## 5. 单帧压缩数据结构

每一帧不是完整裸图，而是块级压缩数据。单帧大致结构：

```text
+-----------------------------+
| Huffman 权重表 1，16 项      |
+-----------------------------+
| Huffman 权重表 2，176 项     |
+-----------------------------+
| 行块偏移表                  |
+-----------------------------+
| 行块/Stripe 压缩数据区      |
+-----------------------------+
| 可选 Alpha 数据区           |
+-----------------------------+
```

### 5.1 变长整数

两张 Huffman 权重表中的权重使用变长整数保存。

编码规则：

- 每个字节低 7 位是数据位。
- 最高位 `0x80` 为 continuation bit。
- 低位优先累积，即 little-endian base-128。

解码逻辑对应 `read_integer()` / `bs_read_varint()`：

```text
value = 0
shift = 0
循环读取 byte:
    value |= (byte & 0x7F) << shift
    shift += 7
    如果 byte & 0x80 == 0:
        结束
```

### 5.2 Huffman 权重表

单帧开头有两张权重表：

| 表 | 项数 | 用途 |
|---|---:|---|
| table1 | `0x10` / 16 | 解 DC 差分的 bit count |
| table2 | `0xB0` / 176 | 解 AC 系数的 run-length / size 组合 |

解码器根据权重构建 Huffman 树，然后按 MSB-first 比特流读取 token。

## 6. 8x8 块与行块 Stripe

BM 图像以 8x8 block 组织。宽高先向上对齐到 8 的倍数：

```text
aligned_width  = (width  + 7) & ~7
aligned_height = (height + 7) & ~7
```

垂直方向每 8 行为一个 stripe：

```text
y_blocks = aligned_height / 8
```

单帧内的行块偏移表项数通常为：

```text
offset_count = y_blocks + 1
```

偏移表中的原始 offset 是相对“单帧起始位置”的某种绝对位置。代码会减去 `input_base` 转成相对压缩数据区的偏移：

```text
input_base = offset_table_pos + offset_count * 4
offsets[i] = raw_offsets[i] - input_base
```

如果这一套不合法，代码会把误读为最后一个 raw offset 的 4 字节补回压缩数据前面，并按 `y_blocks` 项重新解释。本次验证的 24bpp 样本每条带只有一个起点，共 `y_blocks` 项，没有额外的终止偏移；32bpp 样本使用 `y_blocks + 1` 项，额外一项指向 Alpha 数据。

最后条带有后续偏移时，以该偏移为终点，保持颜色数据与 Alpha 数据分离；没有后续偏移时，以剩余压缩数据末尾为终点。C 与 Python 解码器均按此规则处理，避免漏解底部 8 行。

## 7. Block mask 与增量更新

每个 stripe 开头有一段 block mask，长度：

```text
mask_bytes = ceil((aligned_width / 8) / 8)
           = ((aligned_width >> 3) + 7) >> 3
```

mask 的每一 bit 对应横向一个 8x8 block：

- bit = 1：该 block 在当前帧中有编码数据，需要更新。
- bit = 0：该 block 当前帧不更新，沿用上一帧内容。

这意味着 BM 是“块级增量帧”动画格式：很多帧只保存变化的 8x8 块，而不是每帧完整保存整张图片。

代码解码时会把上一帧 RGBA 缓冲传入，然后只覆盖 mask 标记的块。

## 8. 系数数据编码

每个 stripe 的 mask 后面是压缩系数数据。

### 8.1 block_size

stripe 压缩数据先读取一个变长整数 `block_size`，表示后续系数数组长度。

对于无 mask 的整行块，理论上接近：

```text
横向 block 数 * 64 * 3
```

三个平面分别为：

1. Y
2. Cb
3. Cr

对于有 mask 的 stripe，只编码 present block：

```text
present_count = mask 中 bit=1 的 block 数
plane_size = present_count * 64
```

### 8.2 DC 差分

每个 8x8 系数块的 DC 项使用差分编码：

1. 用 Huffman table1 解出 `count`。
2. 如果 `count != 0`，读取 `count` 个比特。
3. 按有符号规则还原差分值。
4. 累加到 `acc`。
5. 写入当前 64 系数块的第 0 项。

这与 JPEG 的 DC differential coding 很相似。

### 8.3 AC Run-Length 编码

AC 系数使用 Huffman table2 解 token。

规则：

- token = 0：当前 8x8 块 AC 结束。
- token = `0x0F`：跳过 16 个零系数。
- 其他 token：
  - 低 4 位表示前导零个数。
  - 高 4 位表示后续数值需要读取的 bit 数。

写入位置使用 Zigzag 顺序表 `block_fill_order` / `ZIGZAG`。

## 9. 量化、IDCT 与颜色空间

BM 颜色恢复链路接近 JPEG：

1. Huffman + RLE 解出量化后的 8x8 DCT 系数。
2. 按 Zigzag 顺序还原到 8x8 系数矩阵。
3. 乘以文件头里的量化表。
4. 做二维 IDCT。
5. 得到 Y、Cb、Cr 三个 8x8 平面。
6. YCbCr 转 RGB。
7. 写入 RGBA 缓冲。

量化表在文件偏移 `0x40`，共 128 字节：

- `0x40..0x7F`：亮度/Y 使用。
- `0x80..0xBF`：色度/CbCr 使用。

代码中的颜色公式为：

```text
R = Y + 1.402   * Cr - 178.956
G = Y - 0.34414 * Cb - 0.71414 * Cr + 135.95984
B = Y + 1.772   * Cb - 226.316
```

内部缓冲在 C/Python 不同路径里有 BGRA/RGBA 转换细节；对外最终构造成 RGBA 图像。

## 10. Alpha 数据

当 `bpp == 32` 时，帧内可能存在独立 Alpha 段。

当前代码识别到两种 alpha header：

| header | 当前行为 |
|---:|---|
| `1` | 后面跟压缩 Alpha 流，执行 `unpack_alpha()` / `decode_alpha()` |
| `2` | 视为特殊 Alpha 模式；颜色解码时不强制写 alpha=255 |

Alpha 段开头 4 字节为小端整数 header。

### 10.1 header = 1 的 Alpha 流

Alpha 流只写 RGBA 缓冲中的 A 通道，RGB 不受影响。它使用类似 LZ/RLE 的控制位编码：

- 维护一个控制字节 `ctl`。
- 每次消费 1 个控制 bit。
- bit = 0：直接读取 1 字节 Alpha，写入当前像素 A。
- bit = 1：读取 16 位 token，从已经解出的 Alpha 中复制一段。

16 位 token 拆分：

```text
x     = token & 0x3F        # 水平回溯，6 位有符号
 y    = (token >> 6) & 0x7  # 垂直回溯，3 位有符号
count = ((token >> 9) & 0x7F) + 3
```

复制源位置：

```text
src = dst + (x + y * aligned_width) * 4
```

因为只写 A 通道，所以 `dst` 每次增加 4。

## 11. 24bpp、32bpp 与透明处理

- 24bpp BM：文件本身通常没有独立 Alpha。项目里提供“去黑底”功能，根据黑底合成关系反推透明度。
- 32bpp BM：可能有 Alpha 段，也可能出现全不透明 Alpha。项目提供检测和后处理选项。
- header = 2 的 32bpp 样本当前按特殊模式处理，避免颜色解码阶段覆盖已有 Alpha。

去黑底函数 `_restore_transparent_from_black_rgb()` 的基本思路是：

```text
alpha = max(R, G, B)
RGB_unpremultiplied = RGB / (alpha / 255)
```

适用于“原始颜色预乘到黑底上”的素材。

## 12. 与 JPEG 的相似点和差异

相似点：

- 8x8 DCT block。
- 量化表。
- Zigzag。
- DC 差分。
- AC run-length + Huffman。
- YCbCr 到 RGB。

差异：

- BM 是动画容器，有帧偏移表。
- BM 有按 8 行 stripe 组织的数据。
- BM 有 block mask，用于块级增量更新。
- BM 的 Huffman 权重表按帧保存，而不是文件级固定表。
- 32bpp BM 可能带独立 Alpha 压缩流。

## 13. 解码流程伪代码

```text
读取文件头:
    magic = file[0x00:0x10]
    width  = u32le(file[0x14:0x18])
    height = u32le(file[0x18:0x1C])
    bpp    = u32le(file[0x1C:0x20])
    fps    = u32le(file[0x24:0x28])
    quant  = file[0x40:0xC0]

读取帧偏移表:
    offsets = read_frame_offsets(file)

prev_frame = 全透明或全零 RGBA
for each frame_offset:
    frame_data = file[frame_offset : next_frame_offset]

    读取 16 项 Huffman 权重表 1
    读取 176 项 Huffman 权重表 2
    构建 Huffman 树

    y_blocks = align8(height) / 8
    读取行块 offset 表
    compressed_data = 剩余数据

    output = prev_frame.copy()

    for row in range(y_blocks):
        mask = compressed_data[offset[row] : offset[row] + mask_bytes]
        end = offset[row+1] if 有下一项 else len(compressed_data)
        block_stream = compressed_data[offset[row] + mask_bytes : end]
        block_size = read_varint(block_stream)
        解 DC 系数
        解 AC 系数
        对 mask 标记的 block 做反量化 + IDCT + YCbCr->RGB

    if bpp == 32 and alpha_header == 1:
        解 Alpha 流到 output.A

    保存/输出 output
    prev_frame = output
```

## 14. 当前实现中的注意点

1. BM 格式不是完全公开标准，本文是基于样本与代码行为的工程化说明。
2. `0x28` 字段常见情况下像帧数，但当前解码器仍以帧偏移表为准。
3. 帧内行块 offset 表存在兼容分支，说明不同 BM 文件可能有细节变体。
4. C 解码器负责单帧核心解码；文件头解析、批处理、视频封装等仍由 Python 负责。
5. 透明输出依赖后续保存/编码链路，尤其 WebM / MOV / APNG 需要正确处理 Alpha 通道。
