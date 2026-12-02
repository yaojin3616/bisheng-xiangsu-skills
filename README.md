# BISHENG & 项素实验室 · Agent Skills

收录 **BISHENG** 与 **项素实验室（DataElem Lab）** 的通用 Agent Skills，已按品牌与账号调性拆分为两个独立 Skill，各自内置专属片头片尾素材包、封面生图规范（含固定底图/案例图与三尺寸标准）及文案输出规范。

## 已收录 Skills

| Skill 名称 | 路径 | 适用账号与定位 | 内置素材与规范 |
| --- | --- | --- | --- |
| `bisheng-oral-video` | [`skills/bisheng-oral-video`](./skills/bisheng-oral-video/SKILL.md) | **BISHENG 官号**（企业级 AI 产品、AgentOps 平台、行业工作台实操演示） | 7 步剪辑 SOP + BISHENG 标准版/政企版片头片尾 + **固定深蓝三尺寸封面底图 (`3:4`/`4:3`/`16:9`)** + 企业向口播/发布文案规范 |
| `xiangsu-lab-oral-video` | [`skills/xiangsu-lab-oral-video`](./skills/xiangsu-lab-oral-video/SKILL.md) | **项素实验室 / DataElem Lab**（开源项目演示、AI 效率工具、零基础保姆级教程） | 7 步剪辑 SOP + 项素实验室 4s 片头 / 2.5s 片尾 + **白底青蓝笔刷三尺寸封面规范 (`3:4`/`4:3`/`16:9`)** + 开源教程向口播/发布文案规范 |

## 目录结构

```text
skills/
├── bisheng-oral-video/
│   ├── SKILL.md
│   ├── references/
│   │   ├── technical-specs.md     # 音画参数、防重影运镜算法、校验清单
│   │   ├── cover-design-rules.md  # BISHENG 封面规范（3:4 / 4:3 / 16:9）
│   │   └── copywriting-rules.md   # BISHENG 口播脚本、封面与发布文案规范
│   ├── resources/                 # BISHENG 片头片尾 MP4 + 三尺寸固定深蓝底图
│   └── examples/                  # BISHENG 封面案例图
└── xiangsu-lab-oral-video/
    ├── SKILL.md
    ├── references/
    │   ├── technical-specs.md     # 音画参数、防重影运镜算法、校验清单
    │   ├── cover-design-rules.md  # 项素实验室封面规范（3:4 / 4:3 / 16:9）
    │   └── copywriting-rules.md   # 项素实验室口播脚本、封面与发布文案规范
    ├── resources/                 # 项素实验室片头片尾 MP4
    └── examples/                  # 项素实验室封面案例图
```

## 安装方式

将需要使用的 `skills/<skill-name>` 复制或软链接到以下任一目录即可生效（也可两个都装，按场景分别触发）：

- **全局生效（推荐）**：`~/.gemini/config/skills/<skill-name>/`
- **单项目生效**：`<项目根目录>/.agents/skills/<skill-name>/`
