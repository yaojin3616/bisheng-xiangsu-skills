---
name: bisheng-oral-video
description: >-
  BISHENG 官号口播实操类视频全流程 Skill。适用于 BISHENG 企业级产品、AgentOps 平台、行业工作台等录屏口播视频的脚本撰写、ASR 与 Non-VAD 剪辑、4 级气口收紧、Remotion 帧级工程、防重影平滑运镜、冷启动钩子（结果四连击 / 金句暴击混剪）、BISHENG 品牌片头片尾拼接、三尺寸封面生成（固定深蓝底图）与官号发布文案输出。
---

# BISHENG · 官号口播类视频通用剪辑与发布 Skill

本 Skill 专用于 **BISHENG** 官方账号的企业级产品实操口播视频，覆盖「脚本文案 → 帧级精剪 → 防重影运镜 → 钩子与品牌包装 → 固定底图三尺寸封面 → 官号发布文案」全链路。

---

## 一、环境与硬性约束（执行前必读）

1. **原始素材只读**：原始录屏文件及 `remotion-edit/public/` 下的硬链接严禁修改或覆盖。
2. **全流程落盘工作盘（避开 C 盘）**：所有脚本、FFmpeg、Node/Remotion 必须强制指定工作盘临时目录：
   - `TEMP=<项目根目录>\temp`、`TMP=<项目根目录>\temp`
   - `NPM_CONFIG_CACHE=<项目根目录>\.npm-cache`、`NODE_COMPILE_CACHE=<项目根目录>\temp\node-compile-cache`
3. **FFmpeg / FFprobe 二进制**：Windows 下优先使用剪映自带 `ffmpeg.exe` / `ffprobe.exe`（`%LOCALAPPDATA%\JianyingPro\Apps\<version>\`），避免 `@remotion/compositor` 内置 `ffmpeg.exe` 出现 `0xC0000142` DLL 错误。
4. **Windows 中文路径与 OpenCV**：使用 `ffmpeg -f rawvideo -pix_fmt bgr24 pipe:1` → Python/NumPy/OpenCV → `ffmpeg -f rawvideo -pix_fmt bgr24 -i pipe:0` 管道流，或用 `PIL.Image` 读写静态图。
5. **Whisper 运行兼容**：精简 Python 环境调用 `faster_whisper` 前需先 `sys.modules['av'] = types.ModuleType('av')` 并通过 `wave` 读取 `.wav`。

---

## 二、七步标准剪辑工作流 (SOP)

### Step 1：素材盘点、只读挂载与转写（ASR + Non-VAD 补检）
1. 建立 `work/`、`temp/`、`remotion-edit/`、`out/` 目录，将原片硬链接至 `remotion-edit/public/part*.mp4`。
2. 导出 `16kHz` 单声道 `.wav`，运行 `faster-whisper` 生成逐字时间戳 JSON/TXT。
3. 对长停顿边缘或短促词句使用 `vad_filter=False` 复检，防止吞字。

### Step 2：口播台词精剪与 4 级气口收紧
1. **台词删改原则**（对照真实录制口播脚本）：
   - 重复试说保留**最后一遍、最流畅完整**版本；删净脱稿暖场废话、口癖与半截句；截断已被下一段重录覆盖的冗余尾部；AI 等待仅留 `0.8s–1.2s` 过渡。
2. **声学谷底对齐**：扫描 `10ms` RMS 能量包络对齐静音谷底，清辅音/鼻音收尾留 `30ms–45ms` 余量，片段首尾施加 `10ms–15ms` 音频淡入淡出。
3. **4 级气口停顿**：句内连读 `0.04s–0.07s` / 逗号换气 `0.10s–0.14s` / 句号换段 `0.16s–0.22s` / 视觉操作留白 `0.35s–0.80s`。
4. **响度统一**：`-16.0 LUFS`（`48kHz` 立体声 AAC）。

### Step 3：帧级初剪工程与 Remotion 时间线
- 输出 `work/edit-plan.json`、`work/delete-audit.json` 与同名 UTF-8 `.srt`；构建 `remotion-edit/src/Root.tsx`（`<Series.Sequence name="...">` + `tsc --noEmit` 校验）；渲染初剪成片并保留基准音轨 `audio_hash`。

### Step 4：防重影平滑运镜与左下角悬浮人像
> 详细算法与参数见 [technical-specs.md](./references/technical-specs.md)。
- **70%+ 原生 `1.0x` 全景**，仅在三栏小字/关键按钮/地址栏推近（`1.25x–1.65x`），先抽帧实测 UI 坐标，严禁盲猜。
- 统一使用 `cubic-bezier(0.22, 1.0, 0.36, 1.0)` 缓动。
- 缩放前用**单列垂直条带 85 分位数算法**擦除底图原人像与阴影，再叠加未缩放 `1.0x` 圆形人像；音频直接 `-c:a copy` 复用。

### Step 5：冷启动钩子 (Hook) 与 BISHENG 品牌片头片尾包装
1. **两种 Hook 模板**（可先出 `25s` 试看版）：
   - **方案一（结果四连击）**：截取 4–6 个核心实操高光（每段 `1.3s–4.4s`），`3 帧` Lead-in + `6 帧` 定格 + `9 帧` 淡出至 `3 帧` 黑场 + `5 帧` 淡入正片。
   - **方案二（片尾金句暴击 + 四连实操混剪）**：片尾金句原声作主音轨，画面混剪 4 组高燃实操镜头。
2. **BISHENG 内置片头片尾素材（`1920×1080 @ 60fps`）**：
   - 标准版：[`bisheng-intro-4s-scheme2.mp4`](./resources/bisheng-intro-4s-scheme2.mp4)（`4.0s`）+ [`bisheng-outro-2.5s-scheme2.mp4`](./resources/bisheng-outro-2.5s-scheme2.mp4)（`2.5s`）
   - 政企/SOE 版：[`bisheng-intro-4s-soe.mp4`](./resources/bisheng-intro-4s-soe.mp4)（`4.0s`）+ [`bisheng-outro-2.5s-soe.mp4`](./resources/bisheng-outro-2.5s-soe.mp4)（`3.2s`）
   - 拼接前需转码匹配正片分辨率与 `30fps`（`scale/pad + fps=30 + 48kHz AAC + timescale=30000`），并顺延 `.srt` 字幕时间轴。

### Step 6：全自动交付校验与版本归档
- `ffprobe` 逐流校验（`nb_frames`、PTS 单调等步长、`start_pts == 0`、音画差 `< 1ms`）、`audio_hash` 一致、`ffmpeg -xerror -err_detect explode -f null -` 零报错解码、接触表视觉终检、原子替换发布；迭代前备份至 `out/v<N>_backup/`。

---

## 三、BISHENG 封面生图规范（必出 `3:4` / `4:3` / `16:9`）

> 详细规范见 [cover-design-rules.md](./references/cover-design-rules.md)，参考案例见 [`examples/cover-bisheng-3x4.jpg`](./examples/cover-bisheng-3x4.jpg)。

- 每次必须输出 **`3:4`、`4:3`、`16:9`** 三种比例，且**直接复用内置固定深蓝底图**叠加前景：
  - [`resources/cover-bg-3x4.jpg`](./resources/cover-bg-3x4.jpg)
  - [`resources/cover-bg-4x3.jpg`](./resources/cover-bg-4x3.jpg)
  - [`resources/cover-bg-16x9.jpg`](./resources/cover-bg-16x9.jpg)

---

## 四、BISHENG 文案输出规范

> 详细脚本、封面与多平台发布文案模板见 [copywriting-rules.md](./references/copywriting-rules.md)。

- 覆盖**口播录制脚本**（操作步骤表 + 可复制指令 + 口语化台词）、**封面主副标文案**及**视频号/小红书/B站发布文案**（含章节时间戳与 `bisheng.ai` 官网引导）。
