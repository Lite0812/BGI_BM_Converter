# BGI BM Converter

面向 .bm / BF_Movie 动画资源的 Windows 图形化转换工具。适用于 BGI (Buriko General Interpreter) / Ethornell 引擎。

BM Converter 提供图形界面、C 加速解码、PNG 序列导出、透明视频导出、Ren'Py 输出适配，以及去黑底、去块/去噪、批量处理等能力，适合把历史游戏资源里的 BM 动画快速整理成现代工作流可用的格式。

## 项目介绍

- 开箱即用的 GUI，直接选择 BM 文件或文件夹即可转换。
- C 解码器 + Python 回退双路径，兼顾速度与稳定性。
- 支持透明输出：WebM VP9 Alpha、MOV ProRes 4444、APNG。
- 支持兼容输出：MP4 H.264、MPG MPEG-1。
- 支持批量处理、并行解码、自动输出目录补全。
- 支持去黑底、FFmpeg 去块、双边滤波、NLM、BM3D、WNNM 等后处理。
- 支持 Ren'Py 侧边遮罩和色彩/遮罩双视频工作流。
- 自带一键 MSVC 重编脚本，便于重新生成 bm_decoder.dll。

## 支持能力

| 类别 | 说明 |
| --- | --- |
| 输入 | 单个 .bm 文件、包含多个 .bm 的文件夹 |
| 图片输出 | PNG 序列 |
| 视频输出 | WebM、MOV、APNG、MP4、MPG |
| 透明输出 | WebM VP9 Alpha、MOV ProRes 4444、APNG |
| 后处理 | 去黑底、FFmpeg 去块、双边滤波、非局部均值、中值、高斯、边缘保持、BM3D、WNNM |
| 特殊输出 | Ren'Py 侧边遮罩单视频、色彩/遮罩双视频 |
| 性能相关 | C 解码、Python 回退、文件级并行、帧级并行、速度对比 |

## BM 格式简介

### 1. 文件级结构

BM 文件可以理解为一个逐帧动画容器，整体由这几部分组成：

1. 固定头部。
2. 量化表区。
3. 帧偏移表。
4. 各帧压缩载荷。

当前实现按小端序读取整份文件，已经确认的头部字段如下：

| 偏移 | 长度 | 类型 | 含义 |
| --- | --- | --- | --- |
| 0x00 | 16 | bytes | 文件标识区，前 8 字节包含 ASCII 字符串 BF_Movie |
| 0x10 | 4 | u32 | 未确认，当前解码器不使用 |
| 0x14 | 4 | u32 | 图像宽度 |
| 0x18 | 4 | u32 | 图像高度 |
| 0x1C | 4 | u32 | 头部记录的位深，当前实现主要按 24 / 32 处理 |
| 0x20 | 4 | u32 | 未确认，当前解码器不使用 |
| 0x24 | 4 | u32 | 文件头帧率 |
| 0x28 | 4 | u32 | 观察上常与帧数一致，但当前实现不依赖它 |
| 0x2C | 4 | u32 | 未确认，当前解码器不使用 |
| 0x30-0x3F | 16 | bytes | 保留区 / 未使用 |
| 0x40-0xBF | 128 | bytes | 量化表，前 64 字节用于亮度表，后 64 字节用于色度表 |
| 0xC0-... | 4 x N | u32[] | 帧偏移表，每项为一帧在文件内的绝对偏移 |

帧偏移表的解析规则也已经在代码中固定：

- 从 0xC0 开始，每次读取一个 4 字节小端偏移。
- 当“当前读表位置 >= 第一帧偏移”时停止，说明偏移表结束、帧载荷开始。
- 因此偏移表长度不是单独字段，而是由第一帧起始位置反推出来的。

以 ani003a.bm 为例，前 256 字节可以观察到：

```text
0x00: 42 46 5F 4D 6F 76 69 65 5F 5F 5F 5F 5F 5F 5F 00
0x14: 00 05 00 00  -> width  = 1280
0x18: D0 02 00 00  -> height = 720
0x1C: 18 00 00 00  -> bit depth = 24
0x24: 1E 00 00 00  -> fps = 30
0x40: ...          -> 128-byte quant table
0xC0: 28 02 00 00  -> first frame offset = 0x228
```

因为 0x228 - 0xC0 = 0x168，正好是 90 个 4 字节偏移项，所以这个样例的 0x28 字段值 0x5A 也恰好等于 90 帧。这也是为什么当前说明把 0x28 标成“观察上常与帧数一致”，但没有把它写成硬性规则。

### 2. 帧载荷结构

每一帧不是完整位图，而是一段压缩块数据。当前 Python 解码器在 decode_frame() 中按如下顺序解析单帧：

1. 读取第一张 Huffman 权重表，长度固定为 0x10 项。
2. 读取第二张 Huffman 权重表，长度固定为 0xB0 项。
3. 读取行块偏移表，项数为 align8(height) / 8 + 1。
4. 读取真正的压缩块数据区。

其中两张 Huffman 权重表的每一项都不是定长整数，而是变长整数：

- 每个字节低 7 位为数据位。
- 高位 0x80 为 continuation bit。
- 采用 little-endian base-128 累积方式。

这部分逻辑在 read_integer() 和 read_weight_table() 里可以直接看到。

### 3. 行块与 8x8 对齐

BM 的图像数据按 8x8 block 组织，宽高都会先向上对齐到 8 的整数倍：

- aligned_width = (width + 7) & -8
- aligned_height = (height + 7) & -8

随后按“每 8 行为一组”的方式解码：

- y_blocks = aligned_height / 8
- 每组对应一条 row block stripe

每个 stripe 还会先带一段 block mask，长度为：

- mask_bytes = ceil((aligned_width / 8) / 8)

也就是“横向 8x8 block 数量的 bitset”。

含义是：

- 没有 mask 或 mask 全开时，表示这一条 8 行 stripe 的所有 8x8 block 都编码在当前帧里。
- 使用 mask 时，只编码发生变化的 block，未出现的 block 继续沿用前一帧内容。

这就是为什么 BM 在工程上更接近“块级压缩 + 增量帧更新”的动画格式，而不是简单的逐帧整图存储。

### 4. 系数编码与颜色恢复

当前实现显示，颜色数据的恢复链路与 JPEG 风格非常接近：

- tree1 用于解码每个 64 系数块的 DC 差分。
- tree2 用于解码 AC 系数的 run-length / size 组合。
- AC 系数按 Zigzag 顺序写回 8x8 系数矩阵。
- 系数乘以量化表后做逆量化和 IDCT。
- 最后从 YCbCr 转成 RGBA 输出。

其中当前解码器里使用的 Zigzag 顺序就是 block_fill_order，对应标准的 8x8 系数重排思路。

### 5. Alpha 段

32bpp 资源可能会在颜色块数据后附加独立 Alpha 段。当前实现可确认这些规则：

- 当 bpp = 32 且颜色 stripe 偏移表之后还有额外 offset 时，会尝试把它当作 alpha section。
- alpha section 开头先读取 4 字节 header。
- 当前解码器明确识别到的 header 值为 1 和 2。
- 当 header = 1 时，会继续按独立 Alpha 流进行解码。
- 当 header = 2 时，当前实现把它视为一种特殊 Alpha 模式，但不会再走同样的逐字节 Alpha 解码流程。

header = 1 的 Alpha 流本身也是压缩流，包含：

- 控制位字节。
- 直接字节写入。
- 16 位回溯引用 token。

从实现看，它更像一个针对 Alpha 通道的轻量 LZ / RLE 混合编码，而不是简单的逐像素原始 Alpha 平面。

## 快速开始

### 运行环境

- Windows 10 / 11
- Python 3.10 或 3.11
- FFmpeg

说明：

- FFmpeg 主要用于视频导出和 FFmpeg 去块。
- 如果只是导出 PNG 序列，缺少 FFmpeg 仍可使用大部分功能。
- 仓库内的 bm_decoder.dll 为 Windows 构建版本；若未成功加载，程序会自动退回 Python 解码。

### 安装依赖

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

依赖建议：

- 基础运行：PyQt6、Pillow
- 推荐安装：numpy、numba、opencv-python
- 若需要 BM3D：使用 opencv-contrib-python 替代 opencv-python

### 启动程序

```powershell
python bm_gui.py
```

### 基本使用流程

1. 选择输入文件或输入文件夹。
2. 程序会自动把输出目录补成同级的“原名_out”。
3. 选择导出模式：PNG 序列或视频文件。
4. 如果导出视频，确认 FFmpeg 可用。
5. 根据需要开启去黑底、去块/去噪、Ren'Py 输出或并行选项。
6. 点击“开始转换”。

## 输出说明

### PNG 序列

适合以下场景：

- 检查逐帧透明效果和边缘质量。
- 给后续脚本或引擎做二次处理。
- 不依赖 FFmpeg 做基础导出。

输出文件名类似：

- 文件名_frame_0000.png

### 视频输出

| 格式 | 特点 |
| --- | --- |
| WebM | VP9 + Alpha，适合保留透明 |
| MOV | ProRes 4444 + Alpha，适合高质量中间产物 |
| APNG | 动画 PNG，适合短动画和快速验证 |
| MP4 | H.264，无 Alpha，兼容性最好 |
| MPG | MPEG-1，无 Alpha，老环境兼容 |

选择建议：

- 要透明：优先 WebM 或 MOV。
- 要兼容：优先 MP4。
- 要快速看效果：可以先用 PNG 或 APNG。

## 图形界面功能

当前 GUI 主要提供这些能力：

- 输入文件 / 文件夹拖拽与选择。
- 自动补全输出目录。
- 自动帧率或手动帧率。
- 并行方式选择：自动、多线程、多进程、关闭。
- 文件并行数和帧处理并行数设置。
- 去黑底规则：24bpp、32bpp 全不透明、自定义 BM 列表。
- 去块 / 去噪算法选择与强度控制。
- Ren'Py 视频输出模式选择。
- 速度对比，用于比较 C 解码与 Python 解码性能。

## 解码与性能策略

程序默认优先使用 bm_decoder.dll：

- 成功加载 DLL 时，优先走 C 解码路径。
- DLL 不可用或解码失败时，自动回退到 Python 解码。

自动并行策略大致是：

- C 解码可用时，更偏向多线程。
- 纯 Python 路径下，更偏向多进程。

如果你要处理大量文件，建议先用默认设置跑一轮，再视机器性能逐步提高并发度。

## 去黑底与去块说明

### 去黑底

项目内置三种常见处理方式：

- 按文件头 24bpp 规则处理。
- 按 32bpp 且全不透明规则处理。
- 对指定 BM 文件强制处理。

这类功能主要用于修复“黑底充当透明”的历史资源。若素材本身就有真实透明像素，建议先导出 PNG 检查后再启用。

### 去块 / 去噪

支持的主要算法包括：

- FFmpeg 去块
- 双边滤波
- 非局部均值
- 中值滤波
- 高斯模糊
- 边缘保持
- BM3D
- WNNM

经验上可先从双边滤波、强度 6 到 14 开始试。强度越高，压块会更轻，但细节也更容易被抹掉。

## Ren'Py 输出

针对 Ren'Py 视频透明方案，当前支持两种输出模式：

- 侧边遮罩单视频
- 色彩 / 遮罩双视频

如果勾选“保留原始视频”，程序会在拆分输出之外额外保留主视频文件，方便对比或回退。

## 重编 bm_decoder.dll

### 一键脚本

仓库内提供：

- build_decoder_msvc.bat

直接运行它即可自动查找 Visual Studio C++ 构建环境，并一键重编 DLL。

### 手动编译

```powershell
cl /nologo /utf-8 /LD /O2 /MT /arch:AVX2 bm_decoder.c /Febm_decoder.dll
```

说明：

- 建议保留 /utf-8，避免源码中的中文注释在编译时出现编码警告。
- 使用 /MT 后，生成的 DLL 不需要额外附带 MinGW 运行库文件。

## 仓库核心文件

| 文件 | 作用 |
| --- | --- |
| bm_gui.py | 主程序，包含 GUI、格式解析、Python 解码回退和导出流程 |
| bm_decoder.c | C 版解码器源码 |
| bm_decoder.dll | 已编译的 Windows 解码库 |
| build_decoder_msvc.bat | 一键 MSVC 重编脚本 |
| requirements.txt | Python 依赖列表 |

## 常见问题

### 找不到 bm_decoder.dll

请先确认 bm_decoder.dll 与 bm_gui.py 在同一目录。若 DLL 不可用，可以先用 Python 回退路径验证功能；若要重新生成，直接运行 build_decoder_msvc.bat。

### 找不到 FFmpeg

请把 ffmpeg 加入系统 PATH，或者在 GUI 里手动指定 ffmpeg.exe。视频导出和 FFmpeg 去块都依赖它。

### 去黑底没有生效

最常见原因是素材并不符合 24bpp 黑底伪透明或 32bpp 全不透明的前提。建议先导出 PNG 序列观察原始帧，再决定是否开启自定义去黑底。

### 去块后画面变糊

这通常是强度过高导致的。建议先降低强度，或从双边滤波改起，不要一上来就使用 BM3D / WNNM 这类强处理算法。

### 高并发时机器卡顿

请先降低文件并行数，再调整线程数。视频导出、去块和批量处理同时开启时，CPU 和内存占用会上升得很快。

## 已知限制

- 当前仓库主要面向 Windows 使用场景。
- MP4 / MPG 不保留透明通道。
- FFmpeg 去块不适合所有素材，极短动画还可能触发内部回退。
- BM3D、WNNM 这类高强度算法不适合大批量默认启用。

