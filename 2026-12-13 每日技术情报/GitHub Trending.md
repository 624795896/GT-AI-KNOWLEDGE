分类：`github-trends`。本期材料收录 9 个项目，以下保留它们在日榜快照中的原始名次；未收录的名次不作推测。“周期新增 Star”沿用材料口径。Trending 名次和 Star 反映关注度，不能直接视为生产采用率。

## 热点项目榜单

| 日榜名次 | 项目 | 核心用途 | 主要语言 | 周期新增 Star | 总 Star |
|------------|------|------------|------------|-----------------|--------|
| 1 | `mksglu/context-mode` | 将编码代理的工具输出留在上下文窗口外，按需检索 | JavaScript | 1,273 | 37,706 【GitHub Trending 2026-12-13 #1: mksglu/context-mode】 |
| 3 | `langbot-app/LangBot` | 将智能体、知识库和工作流接入聊天及协作平台 | Python | 926 | 23,770 【GitHub Trending 2026-12-13 #3: langbot-app/LangBot】 |
| 4 | `BaaRai/ARTEX` | 面向授权安全测试的自托管 AI 系统 | Go | 1,068 | 38,900 【GitHub Trending 2026-12-13 #4: BaaRai/ARTEX】 |
| 6 | `cloudflare/security-audit-skill` | 为编程代理提供多阶段安全审计技能 | JavaScript | 1,418 | 86,108 【GitHub Trending 2026-12-13 #6: cloudflare/security-audit-skill】 |
| 7 | `koala73/worldmonitor` | 提供全球态势仪表盘、REST API 和 MCP 服务 | TypeScript | 608 | 93,398 【GitHub Trending 2026-12-13 #7: koala73/worldmonitor】 |
| 8 | `CopilotKit/OpenBot` | 构建可自托管、可定制的 AI 机器人 | TypeScript | 223 | 15,439 【GitHub Trending 2026-12-13 #8: CopilotKit/OpenBot】 |
| 9 | `NousResearch/hermes-agent` | 探索“随用户共同成长”的 AI 智能体 | Python | 336 | 271,010 【GitHub Trending 2026-12-13 #9: NousResearch/hermes-agent】 |
| 10 | `DietrichGebert/ponytail` | 用技能、规则和提示约束 AI 编程代理的工程决策 | JavaScript | 1,110 | 210,320 【GitHub Trending 2026-12-13 #10: DietrichGebert/ponytail】 |
| 11 | `weave-os/router` | 为智能体请求选择模型 | Go | 293 | 6,224 【GitHub Trending 2026-12-13 #11: weave-os/router】 |

在这 9 个项目中，`context-mode` 的日榜名次最高，`security-audit-skill` 的周期新增 Star 最多；两种指标衡量的关注度不同，材料也未提供足以解释名次差异的排名机制。【GitHub Trending 2026-12-13 #1: mksglu/context-mode】 【GitHub Trending 2026-12-13 #6: cloudflare/security-audit-skill】

## 热点项目分析

### 编码代理：上下文、安全与工程取舍

**事实：**`context-mode` 是面向 Claude Code、Codex、Gemini CLI 等编码代理的本地插件，结合沙箱和 SQLite FTS5，把工具输出保留在上下文窗口之外，供代理按需搜索。项目声称可减少 99% 的上下文字节，材料没有提供独立验证。 **推断：** 长日志和大量命令输出会占用代理上下文；直接处理这一问题，又能接入现有工具，可能是其排名第一的原因。【GitHub Trending 2026-12-13 #1: mksglu/context-mode】

**事实：**`cloudflare/security-audit-skill` 为编程代理提供多阶段安全审计流程，强调独立验证和机器可读的发现；`BaaRai/ARTEX` 则是面向授权安全测试的社区延续项目，强调自托管、模型无关以及有证据支撑的发现。材料未给出两者的实际检出效果。 **推断：** 前者适合关注如何把审计结果接入代码审查流程的团队，后者可能吸引需要控制部署与模型选择的安全团队。两者分别新增 1,418 和 1,068 Star，显示“可复核的 AI 安全发现”受到关注，但不能据此判断审计质量。【GitHub Trending 2026-12-13 #6: cloudflare/security-audit-skill】 【GitHub Trending 2026-12-13 #4: BaaRai/ARTEX】

**事实：**`ponytail` 以 YAGNI 和减少过度设计为定位，通过技能、规则及提示配置影响 AI 编程代理；本期新增 1,110 Star。 **推断：** 使用 Claude Code、Cursor 等工具的开发者可能希望代理更克制地修改代码。材料没有展示具体规则的效果，因此其增星更适合作为需求信号。【GitHub Trending 2026-12-13 #10: DietrichGebert/ponytail】

### 智能体应用：渠道、界面与个性化

**事实：**`LangBot` 将 Agent、工作流、知识库、RAG 和插件组合起来，支持 Discord、Slack、飞书、钉钉、企业微信、Telegram 等渠道，并提供多种模型及工具集成。`OpenBot` 支持自托管和定制，材料列出的方向包括智能体与工具接入、AG-UI、MCP、浏览器自动化及生成式界面。 **推断：** 前者回应的是把知识问答和自动化接入现有沟通渠道的需求；后者更吸引希望控制机器人部署和交互体验的开发团队。它们的上榜可能与集成需求有关，材料没有指出本轮增长的具体事件。【GitHub Trending 2026-12-13 #3: langbot-app/LangBot】 【GitHub Trending 2026-12-13 #8: CopilotKit/OpenBot】

**事实：**`hermes-agent` 以“随用户共同成长”的智能体为定位，是本期样本中总 Star 最高的项目。 **推断：** 这一定位可能吸引探索长期使用同一助手的开发者；现有材料没有说明“成长”的实现机制，不能据此认定它具备长期记忆或持续学习能力。【GitHub Trending 2026-12-13 #9: NousResearch/hermes-agent】

### 信息与模型基础设施：同时服务人和代理

**事实：**`worldmonitor` 汇集地缘政治、冲突、航运、市场及国家风险信息，同时提供仪表盘、REST API 和 MCP 服务。 **推断：** 它让研究人员能够查看信息，也让开发者有机会通过接口将领域信息接入智能体；这两类入口可能共同带来关注，材料无法区分各自的贡献。【GitHub Trending 2026-12-13 #7: koala73/worldmonitor】

**事实：**`weave-os/router` 按请求为智能体和编程工具选择模型。项目宣称更换 API 端点即可接入、路由决策在 50 毫秒内完成，并可降低 40%–70% 的成本；材料没有提供独立基准或适用条件。 **推断：** 统一入口可能降低试用门槛，但实际成本收益仍取决于团队自身的请求类型与流量。【GitHub Trending 2026-12-13 #11: weave-os/router】

## 技术趋势与信号
1. **代理周边组件受到集中关注。**`context-mode` 管理工具输出，`security-audit-skill` 提供审计流程，`ponytail` 约束编码决策，`router` 处理模型选择。 **推断：** 本期关注点延伸到了现有代理工作流中的具体环节：上下文、安全、代码复杂度和请求成本。【GitHub Trending 2026-12-13 #1: mksglu/context-mode】 【GitHub Trending 2026-12-13 #6: cloudflare/security-audit-skill】 【GitHub Trending 2026-12-13 #10: DietrichGebert/ponytail】 【GitHub Trending 2026-12-13 #11: weave-os/router】
2. **接入方式趋于多样。**`LangBot` 连接聊天渠道和工作流，`OpenBot` 关注可定制的机器人界面，`worldmonitor` 同时提供人用仪表盘与机器接口。 **推断：** 开发者越来越关注如何把智能体放进已有渠道，并让外部信息可被程序调用；这些项目的具体部署规模仍未知。【GitHub Trending 2026-12-13 #3: langbot-app/LangBot】 【GitHub Trending 2026-12-13 #8: CopilotKit/OpenBot】 【GitHub Trending 2026-12-13 #7: koala73/worldmonitor】
3. **技术栈覆盖应用、工具和基础设施。** 本期 JavaScript、TypeScript 项目涉及代理插件、审计技能、规则配置、机器人与信息界面；Python 项目涉及智能体和工作流；Go 项目涉及安全系统与模型路由。 **推断：** 这说明本期 AI 相关关注点横跨多种实现层次；9 个项目不足以推导整个开源生态的语言份额变化。【GitHub Trending 2026-12-13 #1: mksglu/context-mode】 【GitHub Trending 2026-12-13 #3: langbot-app/LangBot】 【GitHub Trending 2026-12-13 #4: BaaRai/ARTEX】 【GitHub Trending 2026-12-13 #8: CopilotKit/OpenBot】 【GitHub Trending 2026-12-13 #11: weave-os/router】
