# 技术规格与核心算法参考 (Technical Specs)

本文档为 [SKILL.md](../SKILL.md) 的工程细节补充，记录经过实测验证的参数、算法与校验标准。

---

## 一、输出成片基准规格

| 参数 | 标准值 | 说明 |
| --- | --- | --- |
| 分辨率 | `2880 × 1720`（或随原片保持一致） | 严禁缩放改变原生清晰度 |
| 帧率 | `30 fps`（`video_track_timescale = 30000`） | 所有帧号按 `round(t * 30)` 对齐 |
| 视频编码 | `H.264` (`libx264` / `h264_nvenc`) | `yuv420p`，`-movflags +faststart` |
| 音频编码 | `AAC` · `48000 Hz` · 立体声 | 响度标准 `-16.0 LUFS` |
| 字幕格式 | UTF-8 `.srt` | 与 `.mp4` 同名同目录 |

---

## 二、防重影平滑运镜算法（2880 × 1720 圆形左下角人像）

### 1. 像素几何坐标（Loom / 同款录屏标准）
- **人像圆心**：`FX = 314.0`, `FY = 1395.0`
- **人像清晰半径**：`FR_INNER = 173.0`（`x: 141..487`, `y: 1222..1568`）
- **外圈阴影擦除半径**：`FR_PATCH = 216.0`（垂直方向钳位 `y <= 1606`，避免触及底部导航栏）

### 2. 单列垂直条带 85 分位数擦除（Clean-Patch）
当 `scale > 1.001` 且缩放视口与人像阴影包围盒相交时，必须在 `cv2.warpAffine` 前擦除底图上的人像与阴影：
1. 预计算 `patch_alpha`（`r <= FR_PATCH - 12` 为 `1.0`，羽化至 `r = FR_PATCH` 为 `0.0`，`y > 1606` 为 `0.0`）。
2. 对 `x in [96..533]` 的每一列，分别取圆上方 `24px` 垂直条带与下方 `12px` 垂直条带的 **RGB 85 分位数**（`np.percentile(..., 85, axis=0)`），垂直线性插值填充人像区域。
   - **原理**：文档/界面中的深色文字仅占单列 2–4 行，85 分位数能 100% 还原纯白纸面或垂直渐变背景，同时保留 `1px` 侧边栏竖线与标尺，耗时 `< 2ms/帧`。
3. 对去人像底图执行 `cv2.warpAffine(..., flags=cv2.INTER_CUBIC, borderMode=cv2.BORDER_REPLICATE)`。
4. 将原图未缩放的 `1.0x` 圆形人像（`2.5px` 边缘羽化）及高斯软阴影圈叠加回左下角。
5. 当 `scale <= 1.0005` 时直接透传原帧（零开销快路径）。

### 3. 缓动与视口钳位
- **缓动函数**：`cubic-bezier(0.22, 1.0, 0.36, 1.0)`（Newton-Raphson 8 次迭代求解）。
- **视口钳位**（保证绝不露黑边）：
  - `scale = clamp(scale, 1.0, 1.65)`
  - `hw = (WIDTH / 2) / scale`, `hh = (HEIGHT / 2) / scale`
  - `cx = clamp(cx, hw, WIDTH - hw)`, `cy = clamp(cy, hh, HEIGHT - hh)`

---

## 三、冷启动钩子 (Hook) 拼接规范

### 1. 视频拼接与 GOP 复用技巧
- 为避免全片重编码画质损失与耗时，在钩子（Hook）与正片衔接处：
  - Hook 片段与转场（淡出/黑场/淡入）重编码为同参数视频流（`timescale=30000`）。
  - 正片仅重编码首个 GOP（如前 `60` 帧 `2.0s` 用于淡入），其余帧（`60..end`）使用 `-c copy` 直接流复制拼接（`ffconcat`）。

### 2. 转场默认节奏
- `LEAD_IN_FRAMES = 3`（`0.100s` 首帧缓冲，防止播放器吞掉第一个音节）
- `TAIL_HOLD_FRAMES = 6`（`0.200s` 画面定格余韵）
- `FADE_OUT_FRAMES = 9`（`0.300s` 余弦淡出至黑）
- `BLACK_HOLD_FRAMES = 3`（`0.100s` 黑场呼吸）
- `FADE_IN_FRAMES = 5`（`0.167s` 余弦淡入正片）

---

## 四、交付校验清单（`ffprobe` + `ffmpeg`）

```python
# 1. 严格帧数与 PTS 步长校验
pts = subprocess.check_output([
    ffprobe, "-v", "error", "-select_streams", "v:0",
    "-show_entries", "packet=pts", "-of", "csv=p=0", path
]).splitlines()
step = 1 / (Fraction(video_stream["time_base"]) * fps)
assert len(pts) == expected_frames and all(int(t) == i * step for i, t in enumerate(pts))

# 2. 音画时长误差 < 1ms
assert abs(Fraction(audio_stream["duration"]) - Fraction(expected_frames, fps)) < Fraction(1, 1000)

# 3. 音轨哈希无损一致
# ffmpeg -i <mp4> -map 0:a:0 -c copy -f hash -

# 4. 全片无错解码
# ffmpeg -xerror -err_detect explode -threads 4 -i <mp4> -map 0:v:0 -map 0:a:0 -f null -
```
