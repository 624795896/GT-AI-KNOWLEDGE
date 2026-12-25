## 热点项目榜单

三批材料合并后覆盖 **11 个项目** 。下表保留日榜原名次；未提供的名次不补录。Star 数据均来自所给快照。

| Trending 名次 | 项目 | 核心用途 | 主要语言 | 周期新增 Star | 总 Star | 来源 |
|---------------|------|------------|------------|-----------------|--------|------|
| #1 | `google/GNM` | 以 GNM Head 为起点，构建开放的参数化人体模型与感知技术生态 | Python | 1,241 | 3,854 | 【GitHub Trending 2026-12-21 #1: google/GNM】 |
| #2 | `HiveForensics-AI/knolo-core` | 打包和共享智能体知识，固定版本并追溯来源 | JavaScript | 326 | 692 | 【GitHub Trending 2026-12-21 #2: HiveForensics-AI/knolo-core】 |
| #3 | `Leonxlnx/cinetic` | 用代码和编程代理制作产品发布短片与动态设计 | TypeScript | 1,368 | 6,455 | 【GitHub Trending 2026-12-21 #3: Leonxlnx/cinetic】 |
| #4 | `ag-ui-protocol/ag-ui` | 为 AI 智能体与前端应用提供用户交互协议 | TypeScript | 91 | 23,227 | 【GitHub Trending 2026-12-21 #4: ag-ui-protocol/ag-ui】 |
| #5 | `1jehuang/jcode` | 为多智能体编程工作流提供终端运行框架 | Rust | 180 | 22,954 | 【GitHub Trending 2026-12-21 #5: 1jehuang/jcode】 |
| #6 | `antirez/ds4` | 在本地运行 DeepSeek 4 Flash 和 PRO 的推理引擎 | C | 202 | 24,994 | 【GitHub Trending 2026-12-21 #6: antirez/ds4】 |
| #7 | `sickn33/agentic-awesome-skills` | 为多种 AI 编程工具提供可复用的智能体技能 | Python | 613 | 52,599 | 【GitHub Trending 2026-12-21 #7: sickn33/agentic-awesome-skills】 |
| #9 | `SnailSploit/Claude-Red` | 以 Claude Skills 的形式整理红队与安全测试方法 | Python | 191 | 12,826 | 【GitHub Trending 2026-12-21 #9: SnailSploit/Claude-Red】 |
| #10 | `fastrepl/anarlog` | 提供本地优先、无需机器人参会的 AI 会议笔记 | Rust | 532 | 11,517 | 【GitHub Trending 2026-12-21 #10: fastrepl/anarlog】 |
| #12 | `openhackai/OpenHack` | 组织 AI 辅助渗透测试工作流 | TypeScript | 512 | 2,660 | 【GitHub Trending 2026-12-21 #12: openhackai/OpenHack】 |
| #14 | `debpalash/VoiceStudio` | 提供本地声音克隆、配音与转录等语音工具 | Python | 656 | 131,088 | 【GitHub Trending 2026-12-21 #14: debpalash/VoiceStudio】 |

## 热点项目分析
- **GNM 与 cinetic：一个提供建模底座，一个把视频制作变成代码工作流。** GNM 从 GNM Head 切入参数化人体建模，潜在用户包括数字人和三维人脸研究者；其日榜排名第一，周期新增 1,241 Star。cinetic 则面向需要制作发布视频的开发者和创意团队，材料中的 Remotion、Claude Code 和 `agent-skills` 标签指向代理辅助的程序化创作；它虽排第 3，却以 1,368 颗新增 Star 领跑本次样本。 **推断：** GNM 的关注点可能在于开放的建模基础，cinetic 的吸引力则可能在于让开发者沿用熟悉的代码与代理工具制作视频。【GitHub Trending 2026-12-21 #1: google/GNM】【GitHub Trending 2026-12-21 #3: Leonxlnx/cinetic】
- **knolo-core、AG-UI、jcode 与 agentic-awesome-skills：分别补齐知识、交互、运行和技能层。** knolo-core 用可移植的 Knowledge Image 打包知识，按摘要固定版本，通过 MCP 在本地挂载，并采用无需向量数据库的确定性检索。AG-UI 面向需要将智能体接入前端的开发者；jcode 面向在终端组织多智能体编程任务的开发者；agentic-awesome-skills 面向多种 AI 编程工具的用户，提供本地技能发现和计划预览，项目称收录 **3,823\+** 项技能。 **推断：** 知识可复现、能力可复用，以及各环节能独立接入，可能是这类工具受到关注的原因；材料未证明这些项目可直接互操作。【GitHub Trending 2026-12-21 #2: HiveForensics-AI/knolo-core】【GitHub Trending 2026-12-21 #4: ag-ui-protocol/ag-ui】【GitHub Trending 2026-12-21 #5: 1jehuang/jcode】【GitHub Trending 2026-12-21 #7: sickn33/agentic-awesome-skills】
- **ds4、anarlog 与 VoiceStudio：“本地”解决的是三种不同问题。** ds4 面向希望在自有硬件上运行指定模型的开发者和研究者，列出 Metal、CUDA、ROCm 后端，但材料未提供性能或兼容性测试。anarlog 面向重视会议隐私的用户，以无需机器人参会、本地 SQLite 和自带 API 密钥（BYOK）为差异点；本地存储不等于模型推理也在本地。VoiceStudio 面向创作者与配音团队，主打本地语音制作；它虽排第 14，周期新增却达 656 Star，累计 Star 也是样本中最高。 **推断：** 硬件选择、会议数据控制和本地制作，分别构成这三类工具的关注点。【GitHub Trending 2026-12-21 #6: antirez/ds4】【GitHub Trending 2026-12-21 #10: fastrepl/anarlog】【GitHub Trending 2026-12-21 #14: debpalash/VoiceStudio】
- **Claude-Red 与 OpenHack：同属 AI 辅助安全测试，但产品形态不同。** Claude-Red 面向授权安全研究和红队人员，将测试方法整理为结构化的 `SKILL.md`；OpenHack 面向安全研究人员与开发者，定位为工作流平台。 **推断：** 前者的关注点可能是方法复用，后者则是流程组织。材料没有提供测试成效或部署规模的证据。【GitHub Trending 2026-12-21 #9: SnailSploit/Claude-Red】【GitHub Trending 2026-12-21 #12: openhackai/OpenHack】

## 技术趋势与信号
1. **开发范式：智能体应用开始把知识、交互、执行和技能拆成独立层。** knolo-core、AG-UI、jcode 和技能库分别承担不同职责，cinetic 则展示了代理工作流如何进入视频制作。 **趋势判断：** 这个样本的共同关注点不只是接入模型，而是如何组织可复用、可接入具体工具的任务流程。【GitHub Trending 2026-12-21 #2: HiveForensics-AI/knolo-core】【GitHub Trending 2026-12-21 #4: ag-ui-protocol/ag-ui】【GitHub Trending 2026-12-21 #5: 1jehuang/jcode】【GitHub Trending 2026-12-21 #7: sickn33/agentic-awesome-skills】【GitHub Trending 2026-12-21 #3: Leonxlnx/cinetic】
2. **AI 与基础设施：判断“本地优先”，要分开看数据存在哪、模型在哪跑。** knolo-core 和 anarlog 分别强调本地知识挂载与会议数据存储；ds4 和 VoiceStudio 则把本地计算作为产品卖点。 **趋势判断：** 比“本地 AI”标签更值得追踪的是数据是否离开设备、推理依赖哪些硬件，以及后端兼容性是否经过验证。【GitHub Trending 2026-12-21 #2: HiveForensics-AI/knolo-core】【GitHub Trending 2026-12-21 #10: fastrepl/anarlog】【GitHub Trending 2026-12-21 #6: antirez/ds4】【GitHub Trending 2026-12-21 #14: debpalash/VoiceStudio】
3. **技术栈：语言选择随工具职责分化。** 样本中，TypeScript 用于前端交互协议和程序化视频，Rust 用于终端运行框架与原生桌面应用，C 用于本地推理引擎，Python 则覆盖人体建模、技能库和语音工具。这是本次榜单样本的分工，不足以判断全站语言趋势。【GitHub Trending 2026-12-21 #4: ag-ui-protocol/ag-ui】【GitHub Trending 2026-12-21 #3: Leonxlnx/cinetic】【GitHub Trending 2026-12-21 #5: 1jehuang/jcode】【GitHub Trending 2026-12-21 #10: fastrepl/anarlog】【GitHub Trending 2026-12-21 #6: antirez/ds4】【GitHub Trending 2026-12-21 #1: google/GNM】【GitHub Trending 2026-12-21 #7: sickn33/agentic-awesome-skills】【GitHub Trending 2026-12-21 #14: debpalash/VoiceStudio】

**阅读口径：** 名次、周期新增 Star 和累计 Star 是不同的关注度信号：GNM 日榜第一，cinetic 周期增星最多，VoiceStudio 累计 Star 最高。三者都不能直接衡量产品效果、部署规模或生产采用率。【GitHub Trending 2026-12-21 #1: google/GNM】【GitHub Trending 2026-12-21 #3: Leonxlnx/cinetic】【GitHub Trending 2026-12-21 #14: debpalash/VoiceStudio】
