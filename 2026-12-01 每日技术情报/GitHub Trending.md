分类：github-trends

## 热点项目榜单

本报合并去重后覆盖 **12 个项目** ，按材料标注的 GitHub Trending 日榜名次排列，不代表完整榜单。日期、排名与 Star 均沿用所给材料快照；“周期新增 Star”指材料记录的统计周期值，不作额外推算。

| Trending 名次 | 项目 | 核心用途 | 主要语言 | 周期新增 Star | 总 Star |
|---------------|------|------------|------------|-----------------|--------|
| #1 | elementalsouls/Claude-BugHunter | 为漏洞猎人和外部红队提供 Claude Code 安全测试技能包 | Python | 1,516 | 30,401 |
| #2 | obra/superpowers | 智能体技能框架与软件开发方法体系，覆盖编码及开发流程 | Shell | 911 | 330,950 |
| #3 | HKUDS/CLI-Anything | 通过命令行接口，让软件可被 AI 智能体操作 | Python | 723 | 68,935 |
| #4 | jingyaogong/minimind | 从零训练 64M 参数语言模型，项目宣称两小时完成 | Python | 681 | 73,804 |
| #5 | cursor/plugins | 提供 Cursor 插件规范与官方插件 | TypeScript | 247 | 20,666 |
| #6 | firecrawl/firecrawl | 为智能体提供网页搜索、抓取、提取及 HTML 转 Markdown 等能力 | TypeScript | 794 | 213,868 |
| #8 | openvinotoolkit/openvino | 优化与部署视觉、NLP、生成式 AI 等模型的推理 | C\+\+ | 143 | 13,337 |
| #9 | cathrynlavery/diagram-design | 为 AI 编程工具提供图表设计能力，输出自包含 HTML 与 SVG | HTML | 683 | 76,356 |
| #10\* | mvanhorn/last30days-skill | 跨平台检索主题信息，并综合生成有依据的摘要 | Python | 763 | 78,325 |
| #11 | google-labs-code/stitch-skills | 与 Stitch MCP 服务器配套、面向多种编码代理的技能库 | TypeScript | 571 | 14,925 |
| #13 | Tracer-Cloud/opensre | 面向 CI/CD 可靠性的开源代理 | Python | 320 | 17,070 |
| #16 | zhouxiaoka/autoclip | 本地优先的视频剪辑桌面工具及 MCP 服务器，将长视频转为短视频并生成配套素材 | Python | 741 | 19,571 |

表中各行来源按顺序为：【GitHub Trending 2026-12-01 #1: elementalsouls/Claude-BugHunter】、【GitHub Trending 2026-12-01 #2: obra/superpowers】、【GitHub Trending 2026-12-01 #3: HKUDS/CLI-Anything】、【GitHub Trending 2026-12-01 #4: jingyaogong/minimind】、【GitHub Trending 2026-12-01 #5: cursor/plugins】、【GitHub Trending 2026-12-01 #6: firecrawl/firecrawl】、【GitHub Trending 2026-12-01 #8: openvinotoolkit/openvino】、【GitHub Trending 2026-12-01 #9: cathrynlavery/diagram-design】、【GitHub Trending 2026-12-01 #10: mvanhorn/last30days-skill】、【GitHub Trending 2026-12-01 #11: google-labs-code/stitch-skills】、【GitHub Trending 2026-12-01 #13: Tracer-Cloud/opensre】、【GitHub Trending 2026-12-01 #16: zhouxiaoka/autoclip】。

\* **排名冲突：** last30days-skill 的标题、摘要与要点均标为第 10，但材料末尾截断的 Original Content 写作“rank: #1”。本报暂采用多处一致的第 10 名，实际名次仍待核验。【GitHub Trending 2026-12-01 #10: mvanhorn/last30days-skill】

**关注度口径：** 本期所给项目中，Claude-BugHunter 的周期新增 Star 最高，为 1,516；superpowers 的累计 Star 最高，为 330,950。榜单顺序并非新增 Star 的简单排序，例如 Firecrawl、last30days-skill 和 AutoClip 的增星均高于部分排名更靠前的项目。Trending 与 Star 只表示关注度信号，不能直接换算为生产采用率、活跃用户数或软件质量。【GitHub Trending 2026-12-01 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-01 #2: obra/superpowers】 【GitHub Trending 2026-12-01 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-01 #10: mvanhorn/last30days-skill】 【GitHub Trending 2026-12-01 #16: zhouxiaoka/autoclip】

## 热点项目分析

### 1\. Claude-BugHunter 与 superpowers：领域知识和开发方法被封装为技能

**事实｜用途与设计。** Claude-BugHunter 面向漏洞猎人和外部红队，提供 85 个技能、16 个斜杠命令，覆盖 24 类核心漏洞，并整理了 681 种已披露报告模式及企业身份、基础设施攻击矩阵。superpowers 则定位于智能体技能框架与软件开发方法体系，涉及编码、头脑风暴、开发生命周期及子智能体驱动开发。两者分别位居第 1、第 2，周期新增 Star 为 1,516 和 911。【GitHub Trending 2026-12-01 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-01 #2: obra/superpowers】

**推断｜目标用户与吸引力。** 前者的价值在于帮助安全人员在具体任务中调用漏洞知识和报告经验；后者更适合希望将智能体纳入持续开发流程的开发者与团队。值得关注的共同设计，是把知识、步骤和操作入口组织成可重复使用的工作方式。明确的专业任务与流程复用诉求，可能解释其关注度，但材料没有提供漏洞发现效果、误报率或开发效率改善的验证。【GitHub Trending 2026-12-01 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-01 #2: obra/superpowers】

### 2\. CLI-Anything、Cursor plugins 与 stitch-skills：智能体能力如何接入软件

**事实｜用途与设计。** CLI-Anything 以“让软件具备智能体可操作性”为定位，采用命令行接口方向；cursor/plugins 提供 Cursor 插件规范与官方插件；stitch-skills 提供与 Stitch MCP 服务器配套的技能库，声明遵循开放标准，并列出 Antigravity、Gemini CLI、Claude Code 和 Cursor 等适用代理。【GitHub Trending 2026-12-01 #3: HKUDS/CLI-Anything】 【GitHub Trending 2026-12-01 #5: cursor/plugins】 【GitHub Trending 2026-12-01 #11: google-labs-code/stitch-skills】

**推断｜目标用户与吸引力。** 这组项目面向智能体开发者、插件作者及使用多种编码工具的用户，共同处理“模型如何调用软件能力”的问题。CLI 提供操作入口，插件规范提供扩展参考，技能库与 MCP 服务提供任务能力的接入方式。它们受到关注，可能反映开发者对工具接入和能力复用的需求；但 CLI-Anything 的愿景不能视为已经适配所有软件，跨代理支持列表也不能证明兼容性和迁移成本已经得到验证。【GitHub Trending 2026-12-01 #3: HKUDS/CLI-Anything】 【GitHub Trending 2026-12-01 #5: cursor/plugins】 【GitHub Trending 2026-12-01 #11: google-labs-code/stitch-skills】

### 3\. Firecrawl 与 last30days-skill：从获取网页到完成主题研究

**事实｜用途与设计。** Firecrawl 面向智能体的外部信息获取，涵盖搜索、抓取、提取及 HTML 转 Markdown；last30days-skill 则围绕主题检索 Reddit、X、YouTube、Hacker News、Polymarket 和网页内容，再综合生成有依据的摘要。两者周期新增 Star 分别为 794 和 763，是本期值得关注的信息获取类项目。【GitHub Trending 2026-12-01 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-01 #10: mvanhorn/last30days-skill】

**推断｜目标用户与吸引力。** Firecrawl 更适合需要为应用接入网络数据的开发者，last30days-skill 更贴近研究人员和内容分析人员的主题研究任务。前者把网页转成便于后续处理的内容，后者将多源检索和摘要综合封装为技能，两者分别体现通用数据能力与具体任务工作流的价值。外部信息需求可能是热度来源，但当前材料无法验证抓取准确率、检索覆盖率、摘要可靠性或增星的直接诱因。【GitHub Trending 2026-12-01 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-01 #10: mvanhorn/last30days-skill】

### 4\. minimind 与 OpenVINO：训练实践和推理部署同时受到关注

**事实｜用途与设计。** minimind 提供从零训练 64M 参数语言模型的路径，主要语言为 Python，并宣称“两小时”完成；材料未交代对应硬件、数据量及效果评测。OpenVINO 以 C\+\+ 为主要语言，提供 AI 推理优化与部署能力，涵盖视觉、自然语言处理、LLM 推理和扩散模型等场景，但本期材料没有提供硬件支持矩阵或性能基准。【GitHub Trending 2026-12-01 #4: jingyaogong/minimind】 【GitHub Trending 2026-12-01 #8: openvinotoolkit/openvino】

**推断｜目标用户与吸引力。** minimind 的明确规模和从零训练目标，可能吸引希望理解模型训练的学习者与实验开发者；OpenVINO 则面向需要优化模型运行和部署的工程人员。两者合看，本期关注点同时涉及“如何训练”与“如何运行”。前者的学习价值不能直接外推为生产模型竞争力，后者的工具定位也不能替代具体场景的性能测试。【GitHub Trending 2026-12-01 #4: jingyaogong/minimind】 【GitHub Trending 2026-12-01 #8: openvinotoolkit/openvino】

### 5\. diagram-design 与 AutoClip：交付成果的表达质量成为产品卖点

**事实｜用途与设计。** diagram-design 覆盖 52 类图表，面向 Claude Code、Codex、GitHub Copilot、Cursor 等工具，以自包含 HTML 和 SVG 输出，并强调视觉设计规范。AutoClip 面向播客、访谈和课程创作者，将长视频转为短视频，同时生成字幕、封面与发布文案；它结合本地优先桌面工具和 MCP 服务器两种形态，并以开源、零订阅的 OpusClip 替代方案定位自身。两者周期新增 Star 分别为 683 和 741。【GitHub Trending 2026-12-01 #9: cathrynlavery/diagram-design】 【GitHub Trending 2026-12-01 #16: zhouxiaoka/autoclip】

**推断｜目标用户与吸引力。** diagram-design 可能吸引需要架构说明、流程图和技术文档的开发者；AutoClip 则对应创作者明确的内容再利用需求。两者都将生成能力与最终交付形式结合，吸引力可能来自成果更容易展示、检查和使用。需要区分产品定位与已验证能力：图表相关标签不能证明格式兼容性，AutoClip 的“本地优先”和“零订阅”也不能证明全部处理均在本地完成或不存在运行成本。【GitHub Trending 2026-12-01 #9: cathrynlavery/diagram-design】 【GitHub Trending 2026-12-01 #16: zhouxiaoka/autoclip】

### 6\. OpenSRE：智能体进入 CI/CD 可靠性任务

**事实｜已知范围。** OpenSRE 定位为面向 CI/CD 可靠性的开源代理，主要语言为 Python，本期排名第 13，周期新增 320 Star。提供的摘要在技术介绍处截断，具体架构、故障处理方式与效果指标均未知。【GitHub Trending 2026-12-01 #13: Tracer-Cloud/opensre】

**推断｜目标用户与吸引力。** 其潜在用户是处理流水线故障和可靠性问题的 DevOps、SRE 团队。将代理用于具体运维任务，可能比通用助手更容易形成清晰的价值预期；但现有材料不足以确认其具备自动修复、根因定位或自主执行变更等能力。【GitHub Trending 2026-12-01 #13: Tracer-Cloud/opensre】

## 技术趋势与信号

### 1\. 技能、命令和插件成为组织智能体能力的共同方式

**事实：** Claude-BugHunter、superpowers 和 stitch-skills 均以技能为主要组织形式；CLI-Anything 与 cursor/plugins 分别强调命令行入口和插件扩展。 **推断：** 这组样本显示，开发者关注的内容正在覆盖领域知识如何封装、工具能力如何接入、流程如何复用。它是本期样本中的共同信号，尚不足以证明整个开源生态已经采用统一的能力标准。【GitHub Trending 2026-12-01 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-01 #2: obra/superpowers】 【GitHub Trending 2026-12-01 #11: google-labs-code/stitch-skills】 【GitHub Trending 2026-12-01 #3: HKUDS/CLI-Anything】 【GitHub Trending 2026-12-01 #5: cursor/plugins】

### 2\. 开发范式向完整任务流程延伸

**事实：** superpowers 涉及开发生命周期和子智能体协作，last30days-skill 连接检索与摘要，AutoClip 连接剪辑与发布素材，diagram-design 关注可视化制品。 **推断：** 值得跟踪的变化是，项目越来越多地围绕任务步骤及交付成果组织能力。这类设计有望减少用户在工具之间手动衔接的工作，但材料没有给出效率或质量改善的量化证据。【GitHub Trending 2026-12-01 #2: obra/superpowers】 【GitHub Trending 2026-12-01 #10: mvanhorn/last30days-skill】 【GitHub Trending 2026-12-01 #16: zhouxiaoka/autoclip】 【GitHub Trending 2026-12-01 #9: cathrynlavery/diagram-design】

### 3\. AI 基础设施的关注范围同时覆盖数据、执行与运行效率

**事实：** Firecrawl 提供网络信息入口，CLI-Anything 提供软件操作入口，OpenVINO 提供推理优化与部署能力，OpenSRE 将代理定位于 CI/CD 可靠性。 **推断：** 本期基础设施信号集中在让 AI 获得可用数据、调用软件、运行模型并参与工程任务。各层均有项目进入榜单，但现有材料不能证明它们之间已形成成熟的集成链路。【GitHub Trending 2026-12-01 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-01 #3: HKUDS/CLI-Anything】 【GitHub Trending 2026-12-01 #8: openvinotoolkit/openvino】 【GitHub Trending 2026-12-01 #13: Tracer-Cloud/opensre】

### 4\. MCP 和多代理支持成为值得跟踪的接口设计

**事实：** stitch-skills 与 Stitch MCP 服务器配套，AutoClip 提供 MCP 服务器，diagram-design 列出了多种 AI 编程工具。 **推断：** 工具能否被调用、技能能否在不同代理中使用，正在成为产品设计的重要考量。不过，多工具支持声明不能替代兼容性测试，这些样本也不足以证明 MCP 已成为普遍标准。【GitHub Trending 2026-12-01 #11: google-labs-code/stitch-skills】 【GitHub Trending 2026-12-01 #16: zhouxiaoka/autoclip】 【GitHub Trending 2026-12-01 #9: cathrynlavery/diagram-design】

### 5\. 技术栈呈现场景分工，语言标签不能代替架构判断

**事实：** Python 出现在安全技能、软件操作、模型训练、主题研究、CI/CD 代理和视频工具中；TypeScript 出现在插件、技能库与网络数据工具中；此外还有 Shell 的开发方法框架、C\+\+ 的推理工具和 HTML 的图表项目。 **推断：** 这些选择体现了不同任务与交付形态下的技术分工，不能仅凭仓库主要语言判断系统完整架构、性能或某种语言的行业主导地位。【GitHub Trending 2026-12-01 #1: elementalsouls/Claude-BugHunter】 【GitHub Trending 2026-12-01 #3: HKUDS/CLI-Anything】 【GitHub Trending 2026-12-01 #4: jingyaogong/minimind】 【GitHub Trending 2026-12-01 #10: mvanhorn/last30days-skill】 【GitHub Trending 2026-12-01 #13: Tracer-Cloud/opensre】 【GitHub Trending 2026-12-01 #16: zhouxiaoka/autoclip】 【GitHub Trending 2026-12-01 #5: cursor/plugins】 【GitHub Trending 2026-12-01 #11: google-labs-code/stitch-skills】 【GitHub Trending 2026-12-01 #6: firecrawl/firecrawl】 【GitHub Trending 2026-12-01 #2: obra/superpowers】 【GitHub Trending 2026-12-01 #8: openvinotoolkit/openvino】 【GitHub Trending 2026-12-01 #9: cathrynlavery/diagram-design】
