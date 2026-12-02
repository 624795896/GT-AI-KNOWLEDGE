## 热点项目榜单

**GitHub 开源技术趋势日报｜2026-11-30分类：github-trends**

本期合并去重后覆盖 **12 个项目** ，按材料中的 Trending 日榜名次排列， **并非完整榜单** 。“周期新增 Star”沿用材料快照口径，不另行推算。Trending 排名与 Star 代表关注度信号， **不直接等同于生产采用率、技术成熟度或实际效果** 。

| Trending 名次 | 项目 | 核心用途 | 主要语言 | 周期新增 Star | 总 Star | 来源 |
|---------------|------|------------|------------|-----------------|--------|------|
| #1 | elementalsouls/Claude-BugHunter | 面向 Claude Code 的漏洞挖掘与外部红队技能包 | Python | 1,221 | 28,669 | 【GitHub Trending 2026-11-30 #1: elementalsouls/Claude-BugHunter】 |
| #2 | obra/superpowers | 智能体技能框架与软件开发方法论 | Shell | 826 | 329,930 | 【GitHub Trending 2026-11-30 #2: obra/superpowers】 |
| #3 | HKUDS/CLI-Anything | 让软件更便于 AI Agent 通过命令行调用 | Python | 622 | 68,225 | 【GitHub Trending 2026-11-30 #3: HKUDS/CLI-Anything】 |
| #4 | jingyaogong/minimind | 从零训练 64M 参数大语言模型的学习与实践项目 | Python | 353 | 73,021 | 【GitHub Trending 2026-11-30 #4: jingyaogong/minimind】 |
| #5 | cursor/plugins | 提供 Cursor 插件规范和官方插件 | TypeScript | 175 | 20,397 | 【GitHub Trending 2026-11-30 #5: cursor/plugins】 |
| #6 | firecrawl/firecrawl | 通过统一 API 提供搜索、网页抓取及数据访问 | TypeScript | 655 | 213,008 | 【GitHub Trending 2026-11-30 #6: firecrawl/firecrawl】 |
| #8 | openvinotoolkit/openvino | AI 推理优化与部署工具包 | C\+\+ | 101 | 13,172 | 【GitHub Trending 2026-11-30 #8: openvinotoolkit/openvino】 |
| #9 | cathrynlavery/diagram-design | 为 AI 编码工具提供图表设计，输出自包含 HTML \+ SVG | HTML | 530 | 75,529 | 【GitHub Trending 2026-11-30 #9: cathrynlavery/diagram-design】 |
| #10 | mvanhorn/last30days-skill | 跨社交平台及网页检索主题信息，生成有依据的综合摘要 | Python | 552 | 77,523 | 【GitHub Trending 2026-11-30 #10: mvanhorn/last30days-skill】 |
| #11 | google-labs-code/stitch-skills | 配合 Stitch MCP 服务器使用的跨编码代理技能库 | TypeScript | 332 | 14,339 | 【GitHub Trending 2026-11-30 #11: google-labs-code/stitch-skills】 |
| #13 | Tracer-Cloud/opensre | 面向 CI/CD 可靠性的开源智能体 | Python | 309 | 16,727 | 【GitHub Trending 2026-11-30 #13: Tracer-Cloud/opensre】 |
| #16 | zhouxiaoka/autoclip | 将长视频转为短视频，并生成字幕、封面和发布文案 | Python | 557 | 18,699 | 【GitHub Trending 2026-11-30 #16: zhouxiaoka/autoclip】 |

**读榜提示：** Claude-BugHunter 在本次样本中排名最高、周期新增 Star 最多；AutoClip 虽位列 #16，周期新增 Star 仍高于多个更靠前的项目。不能将 Trending 名次简单理解为新增 Star 排序，也不能根据单次快照判断持续增长。【GitHub Trending 2026-11-30 #1: elementalsouls/Claude-BugHunter】【GitHub Trending 2026-11-30 #16: zhouxiaoka/autoclip】【GitHub Trending 2026-11-30 #5: cursor/plugins】【GitHub Trending 2026-11-30 #8: openvinotoolkit/openvino】

## 热点项目分析

### 1\. 技能与开发方法论：Claude-BugHunter、superpowers、stitch-skills

**事实｜专业知识、开发流程与跨工具复用成为三种切入点。**
- **Claude-BugHunter** 面向漏洞赏金研究员、渗透测试人员和应用安全团队，将安全研究组织为 Claude Code 技能包。材料列出 **85 项技能、16 个斜杠命令，以及覆盖 24 类核心漏洞的 681 个已披露报告模式** ，并扩展到企业身份与基础设施攻击矩阵。值得关注的是“技能＋命令＋报告模式”的知识组织方式，而不是未经验证的漏洞发现效果。【GitHub Trending 2026-11-30 #1: elementalsouls/Claude-BugHunter】
- **superpowers** 定位为智能体技能框架与软件开发方法论，覆盖需求构思、编码和开发流程组织，主题包括技能、软件开发生命周期及子智能体驱动开发。其主要语言为 Shell，但材料不足以确认具体运行平台、支持的代理产品或集成方式。【GitHub Trending 2026-11-30 #2: obra/superpowers】
- **stitch-skills** 提供配合 Stitch MCP 服务器使用的技能库；每项技能遵循 Agent Skills 开放标准，旨在兼容 Antigravity、Gemini CLI、Claude Code 和 Cursor。其设计重点是技能资产跨编码代理复用，但材料没有提供各代理中的一致性测试结果。【GitHub Trending 2026-11-30 #11: google-labs-code/stitch-skills】

**推断｜走红原因：** 这组项目分别回应“如何复用专业经验”“如何组织完整开发过程”“如何避免技能绑定单一工具”。相比泛化聊天入口，这类项目具备更明确的使用场景与复用路径，可能更容易吸引开发者关注。榜首和榜二的热度支持“技能与工作流受到关注”，但不能证明安全研究准确率或软件交付效率已经提升；安全工具的实际评估也应限于获授权的测试范围。【GitHub Trending 2026-11-30 #1: elementalsouls/Claude-BugHunter】【GitHub Trending 2026-11-30 #2: obra/superpowers】【GitHub Trending 2026-11-30 #11: google-labs-code/stitch-skills】

### 2\. 工具接入层：CLI-Anything 与 cursor/plugins

**事实｜让 Agent 接触既有软件，而非只生成代码。** CLI-Anything 以“Making ALL Software Agent-Native”为目标，方向是让软件便于 Agent 通过命令行使用，主要语言为 Python，采用 Apache-2.0 许可证，并提供 CLI-Hub 网站。cursor/plugins 则以 TypeScript 提供 Cursor 插件规范和官方插件。前者关注软件调用入口，后者关注 AI 编程环境中的扩展组织方式。【GitHub Trending 2026-11-30 #3: HKUDS/CLI-Anything】【GitHub Trending 2026-11-30 #5: cursor/plugins】

**推断｜目标用户与关注原因：** 两者可能分别吸引 Agent 工作流开发者和 Cursor 扩展开发者。CLI-Anything 排名靠前，提示“把现有软件接入 Agent”具有传播吸引力；“规范＋官方插件”则可能降低扩展开发的组织成本。不过，材料没有披露软件适配范围、执行隔离、插件权限或兼容机制，尚不能判断接入的安全性与稳定性。【GitHub Trending 2026-11-30 #3: HKUDS/CLI-Anything】【GitHub Trending 2026-11-30 #5: cursor/plugins】

### 3\. 信息获取与成果交付：Firecrawl、last30days-skill、diagram-design

**事实｜三者覆盖从外部信息进入到结果输出的不同环节。**
- **Firecrawl** 面向智能体及大模型应用开发者，提供网页搜索、抓取、数据提取和 HTML 转 Markdown 等能力。仓库描述称，统一 API 可访问 **550 多个数据提供方** ；主要语言为 TypeScript，采用 AGPL-3.0 许可证，集成时需评估相应许可义务。【GitHub Trending 2026-11-30 #6: firecrawl/firecrawl】
- **last30days-skill** 围绕指定主题检索 Reddit、X、YouTube、Hacker News、Polymarket 和网页内容，再生成有依据的综合摘要，主要语言为 Python。材料中的 golang 标签不能作为其主要实现语言为 Go 的依据。【GitHub Trending 2026-11-30 #10: mvanhorn/last30days-skill】
- **diagram-design** 面向 Claude Code、Codex 等 AI 编码工具，提供 **52 种图表类型** ，输出自包含 HTML \+ SVG。其明确设计特点是交付独立文档形式的图表成果，而不只是文字描述。【GitHub Trending 2026-11-30 #9: cathrynlavery/diagram-design】

**推断｜目标用户与走红原因：** Firecrawl 可能吸引需要统一数据入口的应用开发者；last30days-skill 可能服务研究人员、内容创作者和信息分析工作流；diagram-design 则适合有技术文档、架构说明和可视化需求的开发者。共同吸引力在于减少信息搜集、整理或交付的中间步骤，但材料并未提供抓取可靠性、摘要准确性或图表质量评测。【GitHub Trending 2026-11-30 #6: firecrawl/firecrawl】【GitHub Trending 2026-11-30 #10: mvanhorn/last30days-skill】【GitHub Trending 2026-11-30 #9: cathrynlavery/diagram-design】

### 4\. 模型训练与推理基础设施：minimind 与 OpenVINO

**事实｜一个强调训练实践，一个强调推理部署。** minimind 以从零训练 **64M 参数** 大语言模型为核心，主要使用 Python、采用 Apache-2.0 许可证，面向模型训练学习与实践。仓库宣称可在“两小时”内完成训练，但材料未提供硬件配置、训练条件或独立复测结果。OpenVINO 则是以 C\+\+ 为主要语言的 AI 推理优化与部署工具包，主题覆盖视觉、语言、LLM 推理及扩散模型；本次材料没有具体硬件清单、优化机制或性能基准。【GitHub Trending 2026-11-30 #4: jingyaogong/minimind】【GitHub Trending 2026-11-30 #8: openvinotoolkit/openvino】

**推断｜目标用户与走红原因：** minimind 的明确模型规模和训练时长承诺，可能吸引希望从“调用模型”走向“理解训练”的学习者；OpenVINO 则对应将模型投入应用的工程需求。两者说明热点并不局限于 Agent 封装，但不能把低门槛训练的宣传理解为已验证的低成本方案，也不能在缺少基准时推断推理加速幅度。【GitHub Trending 2026-11-30 #4: jingyaogong/minimind】【GitHub Trending 2026-11-30 #8: openvinotoolkit/openvino】

### 5\. 垂直工作流自动化：OpenSRE 与 AutoClip

**事实｜OpenSRE 将智能体定位于 CI/CD 可靠性。** 其主要语言为 Python，主题覆盖告警、可观测性、事件管理、根因分析和修复。Datadog、Grafana、GitLab CI、Slack、Ollama 等主题反映技术关联方向， **不能证明相应集成已经实现，更不能证明已经形成自动修复闭环** 。【GitHub Trending 2026-11-30 #13: Tracer-Cloud/opensre】

**事实｜AutoClip 聚焦长视频内容再利用。** 它面向播客、访谈、课程等素材，生成短视频、字幕、封面和发布文案，并适配多个短视频平台；主要使用 Python，采用 MIT 许可证，定位为本地优先、无需订阅的开源 OpusClip 替代品，并提供 MCP 服务。“本地优先”不等于全部离线运行，也不代表没有外部服务成本。【GitHub Trending 2026-11-30 #16: zhouxiaoka/autoclip】

**推断｜目标用户与走红原因：** OpenSRE 可能吸引 DevOps、SRE 和平台工程团队，AutoClip 则可能吸引创作者及内容运营人员。两者将 AI 嵌入明确工作流，便于用户理解潜在收益；AutoClip 的本地优先与无需订阅定位也可能增强吸引力。不过，故障定位准确率、自动执行边界，以及视频处理质量、性能和成本，仍需验证。【GitHub Trending 2026-11-30 #13: Tracer-Cloud/opensre】【GitHub Trending 2026-11-30 #16: zhouxiaoka/autoclip】

## 技术趋势与信号

### 1\. 开发范式：从单次生成转向可复用技能与流程

**事实：** Claude-BugHunter 封装专业安全知识，superpowers 组织开发方法论，stitch-skills 强调技能标准与跨代理兼容。 **推断：** 本期较强的关注信号是将经验沉淀为可重复调用的工作单元，而不只是优化一次对话。下一步值得检验的是技能的可测试性、版本兼容性和跨工具执行一致性，而非仅看技能数量。【GitHub Trending 2026-11-30 #1: elementalsouls/Claude-BugHunter】【GitHub Trending 2026-11-30 #2: obra/superpowers】【GitHub Trending 2026-11-30 #11: google-labs-code/stitch-skills】

### 2\. 工具方向：CLI、插件、MCP 与 API 共同扩展 Agent 的行动范围

**事实：** CLI-Anything 面向命令行调用，cursor/plugins 提供插件规范，stitch-skills 和 AutoClip 涉及 MCP，Firecrawl 提供统一数据 API。 **推断：** 这些项目展示了多种接入路径并存：Agent 不只需要模型，还需要连接软件、数据和专业任务的接口层。这不意味着某一种协议已经胜出，也不证明不同接口可以无缝互操作。【GitHub Trending 2026-11-30 #3: HKUDS/CLI-Anything】【GitHub Trending 2026-11-30 #5: cursor/plugins】【GitHub Trending 2026-11-30 #11: google-labs-code/stitch-skills】【GitHub Trending 2026-11-30 #16: zhouxiaoka/autoclip】【GitHub Trending 2026-11-30 #6: firecrawl/firecrawl】

### 3\. 技术栈：按任务分工，而非向单一语言收敛

**事实：** Python 出现在模型训练、软件调用、安全技能及垂直自动化项目中；TypeScript 用于插件、技能库和数据服务；Shell 承载开发流程框架，C\+\+ 用于推理工具包，HTML/SVG 用于图表交付。 **推断：** 本期样本更像是围绕“执行任务、扩展宿主、优化运行、交付结果”选择技术栈，而非单一语言主导全部层次；这一观察不能外推为整个 GitHub 的语言趋势。【GitHub Trending 2026-11-30 #4: jingyaogong/minimind】【GitHub Trending 2026-11-30 #3: HKUDS/CLI-Anything】【GitHub Trending 2026-11-30 #5: cursor/plugins】【GitHub Trending 2026-11-30 #6: firecrawl/firecrawl】【GitHub Trending 2026-11-30 #2: obra/superpowers】【GitHub Trending 2026-11-30 #8: openvinotoolkit/openvino】【GitHub Trending 2026-11-30 #9: cathrynlavery/diagram-design】

### 4\. AI 与基础设施：模型能力之外，数据、运行和业务流程同样受到关注

**事实：** minimind 对应训练实践，OpenVINO 对应推理部署，Firecrawl 对应外部数据入口，OpenSRE 对应工程可靠性。 **推断：** 这组项目显示，AI 开源关注点同时分布在模型底层与应用落地链路，而不只是通用助手。采用评估应分别核验训练可复现性、推理性能、数据质量和运维执行边界，不能以热度替代这些验证。【GitHub Trending 2026-11-30 #4: jingyaogong/minimind】【GitHub Trending 2026-11-30 #8: openvinotoolkit/openvino】【GitHub Trending 2026-11-30 #6: firecrawl/firecrawl】【GitHub Trending 2026-11-30 #13: Tracer-Cloud/opensre】

### 5\. 产品形态：明确任务与明确交付物，比泛化能力更容易被理解

**事实：** 图表项目交付 HTML \+ SVG，信息研究项目交付综合摘要，视频项目交付短视频及配套素材。 **推断：** “输入是什么、最终得到什么”越清晰，用户越容易判断工具是否值得试用，这可能是垂直技能传播的共同优势。但要从试用走向持续采用，仍需质量、成本和稳定性的证据；本次 Trending 快照只能提供进一步调研的线索。【GitHub Trending 2026-11-30 #9: cathrynlavery/diagram-design】【GitHub Trending 2026-11-30 #10: mvanhorn/last30days-skill】【GitHub Trending 2026-11-30 #16: zhouxiaoka/autoclip】
