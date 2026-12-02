---
name: bisheng-xiangsu-oral-video
description: >-
  BISHENG & 项素实验室口播实操类视频通用剪辑工作流。适用于需要将录屏口播（带左下角圆形人像或纯录屏）剪辑为可发布官号成片的场景，涵盖：ASR 转写与 Non-VAD 补检、对照口播稿去重复与 4 级气口收紧、Remotion 帧级工程、防重影平滑运镜、冷启动钩子（结果四连击 / 金句暴击混剪）、品牌动效包装与全自动音画校验。
---

# BISHENG & 项素实验室 · 口播类视频通用剪辑 Skill

本 Skill 沉淀自 BISHENG / 项素实验室官号口播实操视频的工业化剪辑链路，核心目标是：**用代码实现帧级精确的“口播去废话 + 气口收紧 + Screen-Studio 级平滑运镜 + 冷启动钩子包装”**，并保证音画 100% 同步、零重影、零爆音。

---

## 一、环境与硬性约束（执行前必读）

1. **原始素材只读**：原始录屏文件（如 `D:\谷歌下载\`）及 `remotion-edit/public/` 下的硬链接严禁修改或覆盖。
2. **全流程落盘工作盘（避开 C 盘）**：所有脚本、子进程、FFmpeg、Node/Remotion 必须强制指定工作盘临时目录：
   - `TEMP=<项目根目录>\temp`
   - `TMP=<项目根目录>\temp`
   - `NPM_CONFIG_CACHE=<项目根目录>\.npm-cache`
   - `NODE_COMPILE_CACHE=<项目根目录>\temp\node-compile-cache`
3. **FFmpeg / FFprobe 二进制**：Windows 环境下优先使用剪映自带的 `ffmpeg.exe` / `ffprobe.exe`（位于 `%LOCALAPPDATA%\JianyingPro\Apps\<version>\`），避免 `@remotion/compositor` 内置 `ffmpeg.exe` 在受限终端中出现 `0xC0000142` DLL 初始化失败。
4. **Windows 中文路径与 OpenCV**：`cv2.imread` / `cv2.imwrite` 不支持中文路径，视频帧处理统一采用 `ffmpeg -f rawvideo -pix_fmt bgr24 pipe:1` → Python/NumPy/OpenCV → `ffmpeg -f rawvideo -pix_fmt bgr24 -i pipe:0` 管道流，或用 `PIL.Image` 读写静态图。
5. **Whisper 运行兼容**：若使用精简 Python 环境调用 `faster_whisper`，需先 `sys.modules['av'] = types.ModuleType('av')` 并通过标准库 `wave` 读取 `.wav`。

---

## 二、七步标准剪辑工作流 (SOP)

### Step 1：素材盘点、只读挂载与转写（ASR + Non-VAD 补检）
1. **目录初始化**：在项目根目录建立 `work/`（脚本与计划 JSON）、`temp/`（缓存与中间文件）、`remotion-edit/`（Remotion 工程）、`out/`（成片与 `.srt`）。
2. **只读硬链接**：将原始视频按叙事顺序硬链接到 `remotion-edit/public/part1_*.mp4`、`part2_*.mp4` 等。
3. **提取音频与转写**：导出 `16kHz` 单声道 `.wav`，使用 `faster-whisper` 生成逐字时间戳 `*-transcript.json` 和 `*-transcript.txt`。
4. **Non-VAD 补检（防吞字）**：对长停顿边缘或短促词句，使用 `vad_filter=False` 局部复检，确保没有短字词被 VAD 误过滤。

### Step 2：口播台词精剪与 4 级气口收紧
1. **台词删改原则**（优先对照真实录制口播脚本）：
   - **重复试说**：保留**最后一遍、最流畅完整**的版本，删掉前面所有卡顿/重录。
   - **脱稿废话与口癖**：删除暖场试说、无意义填充词（如冗余的 `"意思就是"`）、中途放弃的半截句。
   - **跨段覆盖**：若前一段末尾已被下一段视频开头完整重录，直接截断前段冗余尾部。
   - **超长等待**：AI 生成、页面加载等长静默仅保留 `0.8s–1.2s` 视觉过渡。
2. **声学谷底对齐（零爆音/零吞音）**：
   - 严禁只按 Whisper 时间戳硬切，必须扫描 `10ms` RMS 能量包络，将起止点对齐到真实静音谷底。
   - 清辅音（`s/sh/x/f/q/c/ch/h/t/k/p`）和鼻音/元音收尾保留 `30ms–45ms` 保护余量，片段首尾施加 `10ms–15ms` 音频淡入淡出。
3. **4 级气口停顿标准**：
   - **Tier 1（句内连读，无标点）**：`0.04s–0.07s`（1–2 帧 @ 30fps），消除分段看稿导致的句内断气。
   - **Tier 2（逗号 / 短语换气）**：`0.10s–0.14s`。
   - **Tier 3（句号 / 段落切换）**：`0.16s–0.22s`。
   - **Tier 4（纯视觉操作留白）**：`0.35s–0.80s`。
4. **响度统一**：全片统一至 `-16.0 LUFS`（`48kHz` 立体声 AAC）。

### Step 3：帧级初剪工程与 Remotion 时间线
1. 生成 `work/edit-plan.json`（含精确到帧的 `start_frame`、`frames`、`captions`，并修正专有名词同音错字）与 `work/delete-audit.json`（每段删除原因）。
2. 生成同名 UTF-8 `.srt` 字幕文件。
3. 构建 `remotion-edit/src/Root.tsx`：使用 `@remotion/media` 的 `<Video>` 与 `<Series.Sequence name="...">` 逐片段命名，运行 `tsc --noEmit` 确保零类型错误，支持在 Remotion Studio 中可视化微调。
4. 渲染各分段初剪及完整主成片至 `out/`，并保留一份完整音轨（如 `master-audio.m4a`）及 `audio_hash` 供后续运镜阶段无损复用。

### Step 4：防重影平滑运镜与左下角悬浮人像
> 详细算法参数、坐标测量与防重影代码模板见 [technical-specs.md](./references/technical-specs.md)。

1. **克制运镜原则（70%+ 原生全景）**：
   - 所有居中大弹窗保持 `1.0x` 原生全景，不挤压边缘。
   - 仅在三栏小字、关键按钮、地址栏等细节处推近（`1.25x–1.65x`）。
   - 关键点位可通过推近偏移，自然将屏幕边缘的无关报错或干扰区域移出画外。
2. **先抽帧测量，严禁盲猜坐标**：
   - 从初剪视频按 `2.0s` 或字幕切换点抽帧，实测目标 UI 边界框，确保重点内容避开左下角人像区域。
3. **丝滑缓动曲线**：
   - 统一使用 `cubic-bezier(0.22, 1.0, 0.36, 1.0)`（快起柔停，`0.60s–1.15s` 到位后完全静止不晃动）。
4. **去人像底图 + 悬浮原尺寸圆形人像（零双影）**：
   - 若画面左下角存在固定圆形口播人像，放大前必须用**单列垂直条带 85 分位数算法**擦除底图中的原人像及投影，再将未缩放的 `1.0x` 圆形人像（带 `2.5px` 羽化与柔和阴影）独立叠加于最上层。
   - 同时同步更新 `remotion-edit/src/CameraRig.tsx` 与 `camera-keyframes.json`，保持离线渲染与 Remotion Studio 预览一致。
5. **音轨无损拷贝**：运镜渲染后直接 `-c:a copy` 复用 Step 3 的定稿音轨，确保气口与响度 100% 比特一致。

### Step 5：冷启动钩子 (Hook) 与品牌片头/片尾包装
视发布平台与内容节奏，基于定稿主成片 `out/*.mp4` 衍生双版本或单版本冷启动开头（可先出 `25s` 试看版确认效果，再出完整版）：
1. **方案一：结果四连击（强产品实效向）**
   - 从正片高光环节截取 4–6 个最吸睛的结果/交互片段（每段 `1.3s–4.4s`），首帧保留 `3 帧 (0.10s)` Lead-in 防播放器吞首字，末尾留 `6 帧 (0.20s)` 停顿 + `9 帧` 余弦淡出至黑场（`3 帧` 黑屏）+ `5 帧` 淡入正片。
2. **方案二：片尾金句暴击 + 四连实操混剪（强情绪观点向）**
   - 提取片尾金句原声作为 Hook 主音轨，画面切分混剪 4 组高燃实操镜头，形成“金句听觉锚点 + 实操视觉冲击”，总长 `10s–15s` 后平滑切入正片。
3. **品牌动效片头 / 片尾（可选）**：
   - 可直接使用本 Skill 内置的 `resources/` 品牌素材包（详见下方「内置品牌片头片尾素材包」），或按需使用 Remotion 工程 `bisheng-motion/` 重新渲染定制版。
4. **字幕时间轴重算**：Hook 片段字幕与平移偏移后的正片字幕合并输出同名 `.srt`（若前置了片头，正片及字幕时间轴需同步顺延片头时长）。

### Step 6：全自动交付校验与原子发布
发布至 `out/` 前必须通过全部自动化校验：
1. **流参数校验 (`ffprobe`)**：`h264` 编码、分辨率一致、`aac` `48kHz` 立体声、`start_pts == 0`、`nb_frames` 与计划严格相等、所有视频帧 PTS 单调且步长严格等于 `time_base / fps`、音画时长差 `< 1ms`。
2. **音轨哈希校验**：`audio_hash` 与定稿基准完全一致。
3. **全片零错解码**：执行 `ffmpeg -xerror -err_detect explode -i <output.mp4> -map 0:v:0 -map 0:a:0 -f null -` 确认零损坏帧。
4. **视觉终检**：生成运镜核对接触表（Contact Sheet）及关键帧截图，确认无重影、无裁切、无穿帮。
5. **原子替换**：先写入临时文件校验通过后再 `rename` 到 `out/`，避免半成品覆盖。

### Step 7：版本归档规范
- 每次迭代（初剪 → 气口精修 → 运镜 → 钩子包装）前，将上一轮 `out/` 下的 `.mp4`、`.srt`、`*.json` 备份至 `out/v<N>_backup/`。
- 试看片段放于 `out/钩子预览/`，多方案定稿可集中交付至 `out/双版本交付_*/` 并附简明 `初剪剪辑说明.md`（记录时长、帧数、运镜点位表与 Studio 启动方式）。


---

## 三、内置品牌片头片尾素材包 (`resources/`)

本 Skill 自带 BISHENG 与项素实验室（DataElem Lab）标准品牌片头片尾（均为 `1920×1080` · `60fps` · `H.264 + AAC`）：

| 品牌 | 类型 | 文件路径 | 时长 | 说明 |
| --- | --- | --- | --- | --- |
| **项素实验室** | 片头 | [`resources/dataelemlab/dataelemlab-intro-4s-beat-final-v4.mp4`](./resources/dataelemlab/dataelemlab-intro-4s-beat-final-v4.mp4) | `4.0s` | 项素实验室标准 4 秒踩点片头 |
| **项素实验室** | 片尾 | [`resources/dataelemlab/dataelemlab-outro-2.5s.mp4`](./resources/dataelemlab/dataelemlab-outro-2.5s.mp4) | `2.5s` | 项素实验室标准 2.5 秒片尾 |
| **BISHENG** | 片头（标准版） | [`resources/bisheng/bisheng-intro-4s-scheme2.mp4`](./resources/bisheng/bisheng-intro-4s-scheme2.mp4) | `4.0s` | BISHENG 通用 4 秒动效片头 |
| **BISHENG** | 片尾（标准版） | [`resources/bisheng/bisheng-outro-2.5s-scheme2.mp4`](./resources/bisheng/bisheng-outro-2.5s-scheme2.mp4) | `2.5s` | BISHENG 通用 2.5 秒动效片尾 |
| **BISHENG** | 片头（政企/SOE 版） | [`resources/bisheng/bisheng-intro-4s-soe.mp4`](./resources/bisheng/bisheng-intro-4s-soe.mp4) | `4.0s` | BISHENG 政企/国央企场景 4 秒片头 |
| **BISHENG** | 片尾（政企/SOE 版） | [`resources/bisheng/bisheng-outro-2.5s-soe.mp4`](./resources/bisheng/bisheng-outro-2.5s-soe.mp4) | `3.2s` | BISHENG 政企/国央企场景 3.2 秒片尾 |

> **拼接注意事项**：由于素材包为 `1920×1080 @ 60fps`，与 `2880×1720 @ 30fps`（或其他规格）正片拼接前，需先将片头/片尾统一转码匹配正片参数（如 `scale=2880:1720:force_original_aspect_ratio=decrease,pad=2880:1720:(ow-iw)/2:(oh-ih)/2,fps=30`、`48kHz` 立体声 AAC、`-video_track_timescale 30000`），再用 `ffconcat` 无损拼接。


---

## 四、双品牌封面生图规范（必出 `3:4`、`4:3`、`16:9` 三尺寸）

> 完整排版细则与多尺寸适配规则见 [cover-design-rules.md](./references/cover-design-rules.md)。

1. **三尺寸硬性交付**：每次生成视频封面，**必须**同时输出 **`3:4`**、**`4:3`**、**`16:9`** 三种比例，且横版需按横版安全区重新构图，严禁直接拉伸或机械裁切。
2. **BISHENG 品牌封面**（参考案例：[`examples/cover-bisheng-3x4.jpg`](./examples/cover-bisheng-3x4.jpg)）：
   - **固定深蓝底图直接复用**：已内置三尺寸纯净底图 [`cover-bg-3x4.jpg`](./resources/bisheng/cover-bg-3x4.jpg)、[`cover-bg-4x3.jpg`](./resources/bisheng/cover-bg-4x3.jpg)、[`cover-bg-16x9.jpg`](./resources/bisheng/cover-bg-16x9.jpg)（含深蓝渐变、左上角 `BISHENG` Logo 胶囊与右上角半透明 `BISHENG` 水印），每次生图/排版直接基于对应底图叠加前景。
   - 冰蓝斜体英文/版本号 + 超大纯白粗黑体主标题 + 左侧真实产品截图卡片 + 右下角白边贴纸风人物抠图 + 左下角两行白色价值主张。
3. **项素实验室 (DataElem Lab) 封面**（参考案例：[`examples/cover-xiangsu-lab-3x4.jpg`](./examples/cover-xiangsu-lab-3x4.jpg)）：
   - 纯白/浅灰底色 + 青蓝色喷溅笔刷与手绘强调短线 + 右上角双圆角胶囊标签（如 `已开源` / `AI零基础教程`）。
   - 微倾斜深黑到钴蓝渐变粗斜体主标 + 多端真实产品截图斜放 + 居中偏下白边贴纸风互动人物抠图。
