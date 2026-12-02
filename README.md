# BISHENG & 项素实验室 · Agent Skills

收录 BISHENG 与项素实验室日常研发、内容生产与自动化工作流的通用 Agent Skills。

## 已收录 Skills

| Skill 名称 | 路径 | 适用场景 |
| --- | --- | --- |
| `bisheng-xiangsu-oral-video` | [`skills/bisheng-xiangsu-oral-video`](./skills/bisheng-xiangsu-oral-video/SKILL.md) | 录屏口播实操类视频工业化剪辑工作流：ASR + Non-VAD 补检、对照口播稿去重与 4 级气口收紧、Remotion 帧级工程、防重影平滑运镜、冷启动钩子（结果四连击 / 金句暴击混剪）、品牌动效包装与全自动音画校验 |

## 安装方式

将 `skills/<skill-name>` 复制或软链接到以下任一目录即可生效：

- **全局生效（推荐）**：`~/.gemini/config/skills/<skill-name>/`
- **单项目生效**：`<项目根目录>/.agents/skills/<skill-name>/`
