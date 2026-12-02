# BISHENG & 项素实验室 · Agent Skills

收录 BISHENG 与项素实验室日常研发、内容生产与自动化工作流的通用 Agent Skills 及品牌素材包。

## 已收录 Skills

| Skill 名称 | 路径 | 适用场景 |
| --- | --- | --- |
| `bisheng-xiangsu-oral-video` | [`skills/bisheng-xiangsu-oral-video`](./skills/bisheng-xiangsu-oral-video/SKILL.md) | 录屏口播实操类视频工业化剪辑工作流：ASR + Non-VAD 补检、对照口播稿去重与 4 级气口收紧、Remotion 帧级工程、防重影平滑运镜、冷启动钩子（结果四连击 / 金句暴击混剪）、内置 BISHENG & 项素实验室片头片尾素材包与全自动音画校验 |

## 内置品牌素材包与封面规范 (`resources/` & `examples/`)

`skills/bisheng-xiangsu-oral-video/resources/` 已内置两套品牌标准片头片尾（`1920×1080 @ 60fps`）：
- **项素实验室 (`dataelemlab/`)**：4s 片头 + 2.5s 片尾
- **BISHENG (`bisheng/`)**：4s 片头 + 2.5s 片尾（标准版），以及 4s 片头 + 3.2s 片尾（政企/SOE 版）

`skills/bisheng-xiangsu-oral-video/references/cover-design-rules.md` 与 `examples/` 已沉淀两套品牌封面生图规范与参考案例（每次生图必出 **`3:4`、`4:3`、`16:9`** 三种尺寸）：
- **BISHENG 封面**（固定深蓝科技渐变背景）：[`examples/cover-bisheng-3x4.jpg`](./skills/bisheng-xiangsu-oral-video/examples/cover-bisheng-3x4.jpg)
- **项素实验室封面**（白底青蓝笔刷开源科普风）：[`examples/cover-xiangsu-lab-3x4.jpg`](./skills/bisheng-xiangsu-oral-video/examples/cover-xiangsu-lab-3x4.jpg)

## 安装方式

将 `skills/<skill-name>` 复制或软链接到以下任一目录即可生效：

- **全局生效（推荐）**：`~/.gemini/config/skills/<skill-name>/`
- **单项目生效**：`<项目根目录>/.agents/skills/<skill-name>/`
