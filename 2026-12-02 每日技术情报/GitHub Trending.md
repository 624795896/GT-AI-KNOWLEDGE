分类：github-trends

## 热点项目榜单

本期合并材料共覆盖 **13 个项目** ，并非完整日榜；未提供第 #7、#13、#14 名材料，不作补全。“周期新增 Star”沿用材料口径，不解释为精确的过去 24 小时。 **Trending 与 Star 是关注度信号，不直接等同于生产采用率、成熟度或实际效果。**

| Trending 名次 | 项目 | 核心用途 | 主要语言 | 周期新增 Star | 总 Star | 来源 |
|---------------|------|------------|------------|-----------------|--------|------|
| #1 | elementalsouls/Claude-BugHunter | Claude Code 漏洞挖掘与外部红队技能包 | Python | 1,587 | 31,862 | 【GitHub Trending 2026-12-02 #1: elementalsouls/Claude-BugHunter】 |
| #2 | obra/superpowers | 智能体技能框架与软件开发方法体系 | Shell | 1,022 | 未知 | 【GitHub Trending 2026-12-02 #2: obra/superpowers】 |
| #3 | HKUDS/CLI-Anything | 以让软件具备智能体使用能力为目标，连接软件操作与工具集成 | Python | 618 | 69,478 | 【GitHub Trending 2026-12-02 #3: HKUDS/CLI-Anything】 |
| #4 | jingyaogong/minimind | 从零训练小规模语言模型，服务学习与训练实验 | Python | 699 | 74,338 | 【GitHub Trending 2026-12-02 #4: jingyaogong/minimind】 |
| #5 | cursor/plugins | Cursor 插件规范与官方插件 | TypeScript | 228 | 未知 | 【GitHub Trending 2026-12-02 #5: cursor/plugins】 |
| #6 | firecrawl/firecrawl | 为 AI 智能体接入网络及 Alexandria 知识库 | TypeScript | 814 | 未知 | 【GitHub Trending 2026-12-02 #6: firecrawl/firecrawl】 |
| #8 | openvinotoolkit/openvino | AI 推理优化与部署，帮助模型集成到应用 | C\+\+ | 164 | 未知 | 【GitHub Trending 2026-12-02 #8: openvinotoolkit/openvino】 |
| #9 | cathrynlavery/diagram-design | 为 AI 编程工具提供图表设计能力，以自包含 HTML、SVG 呈现 | HTML | 897 | 未知 | 【GitHub Trending 2026-12-02 #9: cathrynlavery/diagram-design】 |
| #10 | mvanhorn/last30days-skill | 跨平台检索主题信息，生成有来源依据的综合摘要 | Python | 757 | 未知 | 【GitHub Trending 2026-12-02 #10: mvanhorn/last30days-skill】 |
| #11 | google-labs-code/stitch-skills | 为 Stitch MCP server 提供遵循 Agent Skills 开放标准的技能 | TypeScript | 465 | 未知 | 【GitHub Trending 2026-12-02 #11: google-labs-code/stitch-skills】 |
| #12 | mjmirza/app-store-compliance | 应用商店合规手册、提交前检查与代理技能 | Shell | 571 | 未知 | 【GitHub Trending 2026-12-02 #12: mjmirza/app-store-compliance】 |
| #15 | XiaoYouChR/Ghost-Downloader-3 | 综合下载工具 | Python | 821 | 未知 | 【GitHub Trending 2026-12-02 #15: XiaoYouChR/Ghost-Downloader-3】 |
| #16 | zhouxiaoka/autoclip | 长视频自动剪辑，生成字幕、封面及发布文案，并提供 MCP 服务器 | Python | 799 | 未知 | 【GitHub Trending 2026-12-02 #16: zhouxiaoka/autoclip】 |

**关注度观察〔事实〕：** Claude-BugHunter 和 superpowers 同时占据本期样本的排名、增星前列；diagram-design、Ghost-Downloader-3、Firecrawl、AutoClip 的周期新增 Star 也较突出。Ghost-Downloader-3 与 AutoClip 排名较后但增星明显，说明不能把 Trending 名次直接视为本表增星数的降序排列；材料未提供排名算法。【GitHub Trending 2026-12-02 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-02 #2: obra/superpowers】 【GitHub Trending 2026-12-02 #9: cathrynlavery/diagram-design】 【GitHub Trending 2026-12-02 #15: XiaoYouChR/Ghost-Downloader-3】 【GitHub Trending 2026-12-02 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-02 #16: zhouxiaoka/autoclip】

## 热点项目分析

### 1\. 智能体开发与工具连接：superpowers、CLI-Anything、cursor/plugins、stitch-skills
- **superpowers｜把开发经验组织成技能与方法。事实：** 项目定位为智能体技能框架与软件开发方法体系，主要语言为 Shell。 **推断：** 其潜在用户是 AI 编程开发者和工程团队，吸引力可能在于复用经验、组织任务并规范智能体参与开发的过程。值得关注的是“技能框架＋开发方法”的组合，但材料不足以确认其具体测试、审查或任务编排机制；高增星也不能验证方法效果。【GitHub Trending 2026-12-02 #2: obra/superpowers】
- **CLI-Anything｜扩大智能体可操作的软件范围。事实：** 项目以“Making ALL Software Agent-Native”为目标，使用 Python，并提供 CLI-Hub 入口。 **推断：** 它面向智能体应用开发者、工具集成工程师与自动化开发者；结合名称与定位，通过命令行连接既有软件与智能体可能是其主要吸引力。需要核实软件覆盖、操作可靠性及适配成本，不能把目标宣言理解为“所有软件均已支持”。【GitHub Trending 2026-12-02 #3: HKUDS/CLI-Anything】
- **cursor/plugins 与 stitch-skills｜扩展规范和技能标准并行。事实：** cursor/plugins 同时提供 Cursor 插件规范与官方插件；stitch-skills 为 Stitch MCP server 提供遵循 Agent Skills 开放标准的技能，并列出 Antigravity、Gemini CLI、Claude Code、Cursor 等兼容目标，二者主要语言均为 TypeScript。 **推断：** 目标用户主要是插件、技能及智能体工作流开发者；前者的看点是规范与官方实现配套，后者是开放标准与跨工具复用。它们可能降低扩展开发中的重复工作，但不能据此认定生态规模、兼容性或各环境体验已经得到验证。【GitHub Trending 2026-12-02 #5: cursor/plugins】 【GitHub Trending 2026-12-02 #11: google-labs-code/stitch-skills】

### 2\. 专业知识进入代理流程：Claude-BugHunter、app-store-compliance

**Claude-BugHunter｜把安全研究经验封装为可调用技能。事实：** 项目面向漏洞赏金研究员、渗透测试人员及应用安全团队，包含 **85 项技能、16 个斜杠命令，以及覆盖 24 类核心漏洞的 681 个已披露报告模式** ，另提供企业身份与基础设施攻击矩阵。其设计看点是技能、交互命令与案例模式的组合。 **推断：** 这种组织方式可能降低调用安全研究经验的门槛，是解释其榜首位置及显著增星的合理因素；但材料没有验证走红原因，也没有提供漏洞发现率、误报率或独立测试结果。【GitHub Trending 2026-12-02 #1: elementalsouls/Claude-BugHunter】

**app-store-compliance｜把上架规则转化为提交前检查。事实：** 项目记录 **128 种拒审模式及修复方法** ，涵盖隐私清单、Google Play Data safety，并跟踪 **117 项法规相关截止日期** ，同时提供 AI 编程代理 skill。 **推断：** 移动开发者和发布团队是潜在用户；把分散要求、修复建议和检查入口组织在一起，可能回应了上架准备中容易遗漏合规事项的痛点。其增星值得关注，但不能推导出规则覆盖完整、内容始终有效或能够保证审核通过。【GitHub Trending 2026-12-02 #12: mjmirza/app-store-compliance】

### 3\. 信息接入与研究自动化：Firecrawl、last30days-skill

**事实：** Firecrawl 定位于智能体知识基础设施，连接网络与 Alexandria 知识库；last30days-skill 则围绕主题汇集 Reddit、X、YouTube、Hacker News、Polymarket 及网页内容，生成带来源依据的综合摘要。前者侧重知识入口，后者将多来源检索与综合组织为研究技能。【GitHub Trending 2026-12-02 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-02 #10: mvanhorn/last30days-skill】

**推断：** 目标用户包括智能体开发者、研究人员和内容工作者；其共同吸引力可能是减少搜集信息与整理结果的手工步骤。技术上值得跟踪的是接入能力、来源可追溯性及研究流程封装，但材料没有披露检索排序、去重或来源核验机制，不能认定其采用特定 RAG 架构，或已经解决信息质量问题。【GitHub Trending 2026-12-02 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-02 #10: mvanhorn/last30days-skill】

### 4\. 模型训练与部署：MiniMind、OpenVINO

**MiniMind｜将模型训练变成具体学习实验。事实：** 项目主打“两小时从零训练一个 6400 万参数模型”，主要语言为 Python，采用 Apache-2.0 许可证；时间目标属于项目自述，材料未提供训练硬件、数据规模或独立性能验证。 **推断：** 它面向学习者、研究人员及希望理解训练过程的开发者，小规模模型与明确实验目标可能降低理解门槛。但不能据此认定所有环境均能复现相同训练时间或效果。【GitHub Trending 2026-12-02 #4: jingyaogong/minimind】

**OpenVINO｜关注模型进入应用后的执行环节。事实：** 项目是开源 AI 推理优化与部署工具包，主要语言为 C\+\+，面向构建或部署 AI 应用的开发者。 **推断：** 其关注点偏向系统层和推理运行时，上榜可能反映开发者对模型落地的兴趣；但材料未提供硬件范围、模型兼容性或基准测试，不能宣称具体加速效果，也无法确定本次关注由何种事件驱动。【GitHub Trending 2026-12-02 #8: openvinotoolkit/openvino】

### 5\. 成果交付与通用工具：diagram-design、AutoClip、Ghost-Downloader-3

**diagram-design｜把图表风格和交付格式纳入 AI 工作流。事实：** 面向 Claude Code、Codex、GitHub Copilot、Cursor 等工具，列出 **54 种图表类型** ，以自包含 HTML、SVG 呈现，并强调编辑设计风格和无阴影视觉。 **推断：** 潜在用户是编写技术文档、架构说明及演示材料的开发者与技术作者。明确的版式、风格和输出格式约束，可能是其显著增星的原因；跨工具一致性及实际设计质量仍待验证。【GitHub Trending 2026-12-02 #9: cathrynlavery/diagram-design】

**AutoClip｜把长内容复用串成发布准备流程。事实：** 面向内容创作者、播客制作者、教育工作者和社交媒体运营者，将长视频转为短视频，并生成字幕、封面与发布文案；项目定位为本地优先、无需订阅的开源 OpusClip 替代方案，同时提供 MCP 服务器。 **推断：** 明确的产出流程和成本控制诉求可能推动关注；MCP 也提示其可探索接入智能体工作流。但材料没有说明具体可调用操作，“本地优先”亦不等于全部处理均可离线完成。【GitHub Trending 2026-12-02 #16: zhouxiaoka/autoclip】

**Ghost-Downloader-3｜非 AI 通用工具仍能吸引关注。事实：** 项目以 Python 为主要语言，定位为综合下载工具，周期新增 Star 明显。 **推断：** 潜在用户是需要管理文件下载的个人用户及开发者，其上榜说明本期关注并非仅限 AI。材料未披露协议、平台、性能和架构，不能把增星归因于下载速度、多线程能力或界面体验。【GitHub Trending 2026-12-02 #15: XiaoYouChR/Ghost-Downloader-3】

## 技术趋势与信号

### 1\. 开发范式：从单次提示转向可复用技能、规范与工具接口

**事实：** superpowers 提供技能框架，cursor/plugins 提供插件规范，stitch-skills 采用 Agent Skills 开放标准并连接 MCP，CLI-Anything 面向软件的智能体操作能力。 **趋势推断：** 本期热点体现出将任务经验与软件能力显式封装、复用的倾向，关注点不只在模型回答，也在智能体如何组织工作和调用工具。不同项目的协议与技能机制不能因此视为天然互通。【GitHub Trending 2026-12-02 #2: obra/superpowers】 【GitHub Trending 2026-12-02 #5: cursor/plugins】 【GitHub Trending 2026-12-02 #11: google-labs-code/stitch-skills】 【GitHub Trending 2026-12-02 #3: HKUDS/CLI-Anything】

### 2\. AI 工具链：知识获取、专业判断与成果交付同时受到关注

**事实：** Firecrawl、last30days-skill 处理信息接入与研究，Claude-BugHunter、app-store-compliance 封装领域知识，diagram-design、AutoClip 面向图表和视频产出。 **趋势推断：** 开发者兴趣正在覆盖“获取信息—组织专业流程—交付结果”的多个环节。这里体现的是可组合工作流的需求，并不意味着这些项目已组成可直接互操作的完整系统。【GitHub Trending 2026-12-02 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-02 #10: mvanhorn/last30days-skill】 【GitHub Trending 2026-12-02 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-02 #12: mjmirza/app-store-compliance】 【GitHub Trending 2026-12-02 #9: cathrynlavery/diagram-design】 【GitHub Trending 2026-12-02 #16: zhouxiaoka/autoclip】

### 3\. 技术栈：按任务分工，而非单一语言主导全部环节

**事实：** Python 出现在训练、研究技能和内容处理项目中；TypeScript 用于知识基础设施及扩展生态；Shell 出现在技能方法体系和合规工具中；C\+\+ 对应推理部署，HTML 对应图表呈现。 **趋势推断：** 样本更支持“围绕任务选择技术栈”的观察，不能据此推导全行业语言份额变化，也不能仅凭仓库主要语言认定其完整架构。【GitHub Trending 2026-12-02 #4: jingyaogong/minimind】 【GitHub Trending 2026-12-02 #10: mvanhorn/last30days-skill】 【GitHub Trending 2026-12-02 #16: zhouxiaoka/autoclip】 【GitHub Trending 2026-12-02 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-02 #5: cursor/plugins】 【GitHub Trending 2026-12-02 #2: obra/superpowers】 【GitHub Trending 2026-12-02 #12: mjmirza/app-store-compliance】 【GitHub Trending 2026-12-02 #8: openvinotoolkit/openvino】 【GitHub Trending 2026-12-02 #9: cathrynlavery/diagram-design】

### 4\. 基础设施与评估：不仅看能力清单，更要看可复现性与边界

**事实：** MiniMind 提出具体训练目标，OpenVINO 聚焦推理优化与部署，安全和合规项目则提供数量明确的知识资产。 **趋势推断：** 后续评估应从“提供了什么”进一步转向“在什么条件下有效”：训练与部署看环境和基准，专业技能看更新、适用范围及结果验证。单次 Trending 快照、Star 数量和技能条目数量，都不能替代这些证据。【GitHub Trending 2026-12-02 #4: jingyaogong/minimind】 【GitHub Trending 2026-12-02 #8: openvinotoolkit/openvino】 【GitHub Trending 2026-12-02 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-02 #12: mjmirza/app-store-compliance】
