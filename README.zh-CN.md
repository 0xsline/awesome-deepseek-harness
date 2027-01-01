<p align="center">
	<a href="README.md">English</a>&nbsp;&nbsp;|&nbsp;&nbsp;
	<a href="README.zh-CN.md">简体中文</a>
</p>

<br>

<div align="center">
	<img src="assets/banner.png" alt="Awesome DeepSeek Harness">
</div>

# Awesome DeepSeek Harness [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
	<a href="#install">安装</a>&nbsp;&nbsp;&nbsp;
	<a href="contributing.md">贡献指南</a>&nbsp;&nbsp;&nbsp;
	<a href="https://deepseekdocs.com/">DeepSeek Docs</a>&nbsp;&nbsp;&nbsp;
	<a href="https://github.com/topics/dsh-plugin">公开插件目录</a>&nbsp;&nbsp;&nbsp;
	<a href="https://github.com/dsh-external/issues">Issues</a>&nbsp;&nbsp;&nbsp;
</p>

<br>

<p align="center">
	<b>DeepSeek Harness (DSH) 生态精选：插件、工具与基建（数据源：dsh-external/hub catalog + GitHub 公开 dsh-plugin Topic）。</b><br>
</p>

<br>
> 注意：GitHub 的 [`dsh-plugin` Topic](https://github.com/topics/dsh-plugin) 是公开的；部分 `dsh-external` 仓库链接仍可能需要组织访问权限。

## Contents

- [Install](#install)
- [Core & Bundles](#core--bundles)
- [Agents & Orchestration](#agents--orchestration)
- [Context & Search](#context--search)
- [Memory & Knowledge](#memory--knowledge)
- [Input & Editing](#input--editing)
- [UI, Themes & Interaction](#ui-themes--interaction)
- [Dashboards & Session UX](#dashboards--session-ux)
- [IDE & Clients](#ide--clients)
- [Browser & Remote](#browser--remote)
- [Models & Inference](#models--inference)
- [Git & Engineering](#git--engineering)
- [Security & Governance](#security--governance)
- [Output & Deliverables](#output--deliverables)
- [Office & Documents](#office--documents)
- [Notifications & Channels](#notifications--channels)
- [Fun & Lifestyle](#fun--lifestyle)
- [Plugin Ecosystem & Development](#plugin-ecosystem--development)
- [Runtime & Operations](#runtime--operations)
- [Domain & Specialist Skills](#domain--specialist-skills)
- [Tools & Utilities](#tools--utilities)
- [Related](#related)
- [致谢](#致谢)

## Install

先安装 Node.js，再运行官方运行时：

```sh
npx @deepseek-ai/dsh web
```

安装外部 profile bundle 前，确保 `pnpm` 已在 `PATH` 中：

```sh
dsh plugin --profile web add "github:owner/repo#ref"
```

`dsh plugin` 会把包管理操作转发给 pnpm，因此支持 npm、Git/GitHub、本地路径、`file:` 和 `link:` 包规格。只有声明了 `dsh.bundle.patch` 的包才会成为 active profile layer；普通依赖会安装但不会激活。安装或更新 bundle 后，重启 `dsh --profile web`。

旧的 `&path:` 子路径写法和 Repository Plugin 安装方式已不属于当前官方 bundle 流程；请使用声明了 `dsh.bundle.patch` 的可安装包。

管理面板：设置 → 「插件」。

## Core & Bundles

- [DeepSeek Harness Ultimate](https://github.com/18126295767-cell/deepseek-harness-ultimate) - 社区维护的可复现 profile 安装器：整合编码、工作流、可靠性与生产力四大类去重默认配置；完整 commit-SHA 锁定、宽松许可证审查、依赖装前/装后检查、可选敏感集成，并为 Windows、macOS 与 Linux 提供 20 种语言的入门指南。
- [dsh-deepresearch](https://github.com/dsh-external/dsh-deepresearch) - deepresearch 插件（cordis）。
- [dsh-plan-execute](https://github.com/dsh-external/dsh-plan-execute) - plan/execute 双模型路由：规划模型思考、执行模型干活
- [dsh-toolkit](https://github.com/dsh-external/dsh-toolkit) - 零依赖工具套件（calculator/csv/diff/encoding/json/markdown/regex/time）
- [dsh-deep-research](https://github.com/dsh-external/dsh-deep-research) - 自适应深度研究编排器（workflow 引擎）
- [dsh-101](https://github.com/dsh-external/dsh-101) - DSH 文档阅读模式
- [dsh-client-ui-plan-execute](https://github.com/dsh-external/dsh-client-ui-plan-execute) - Web 设置页「规划/执行模型」配置行
- [dsh_workflow](https://github.com/dsh-external/dsh_workflow) - Dynamic Workflow for dsh（占位）。
- [dsh-equip-engine](https://github.com/wuykjl/dsh-equip-engine) - 任务驱动插件配装引擎：双路检索（人工精选规则 + LLM 语义）、组合评分（协同/冲突/成本/信任）、冲突检测与安装命令导出。
- [dsh-claude-move](https://github.com/PerryLink/dsh-claude-move) - 四合一迁移向导：把 Claude Code、Codex、OpenCode、Hermes 的会话、记忆、技能、指令与斜杠命令迁入 DSH（审批门 + 幂等，会话可续聊）。
- [dsh-skill-mover](https://github.com/mjylfz/dsh-skill-mover) - 技能一键迁移：扫描 14 个 Agent 平台（Cursor、Claude Code、Codex、Hermes、Trae、Qoder 等）与共享层 ~/.agents，同名技能合并、软链接去重、可安全回滚。
- [MYSTERY2019/dsh-skills-symlink](https://github.com/MYSTERY2019/dsh-skills-symlink) - 按项目配置技能根目录与多级分类自动展开（.dsh/skill-paths.yaml），支持 realpath 路径越界安全校验与 DSH 内置结构诊断面板。
- [gewu-tools](https://github.com/nyantused-cpun/gewu-tools) - 面向纯文本 DSH 主脑的模型无关视觉审阅流水线：HTML 逐页截图 + 视觉子代理简报契约（gewu_prep），再把每条审阅发现定位回源码核验真值（gewu_locate）；已在 mimo-v2.5 与 qwen3.7-plus 上实测。
- [dsh-plugin-hub](https://github.com/Noob-stupid/dsh-plugin-hub) - DSH 插件管理面板与市场：一键启用/停用、多源市场、静态索引（500+ 插件 / 300 技能）、技能安装/停用、套装一键装配、框架一键升级（在线安装 + 失败自动回滚）。
- [dsh-gsd-bundle](https://github.com/jaaty/dsh-gsd-bundle) - 以宿主层 Cordis 插件重实现 Git Ship Done（opengsd-core）：用 spec/discuss/plan/execute/verify/ship 阶段循环替换默认 agent 循环。
- [1420079678-ctrl/agent-body](https://github.com/1420079678-ctrl/agent-body) - 插件协调层：插件声明自身能力，命令无需模型调用即路由到对应插件；工具 schema 按需加载以削减提示词 token；空闲时把运行历史巩固为长期记忆；失败先归因分类再决定是否重试。
- [dsh-yawn](https://github.com/zhming0/dsh-yawn) - 面向 Web 的常驻 DSH 发行版：在 VM 或 Kubernetes 上部署一次，每个会话都在独立沙箱中运行（Docker、Kubernetes 或 Buildkite）。
- [Better-DeepSeek-Harness](https://github.com/DDNdles/Better-DeepSeek-Harness) - 将 21 个 DSH 插件整合为一个套件，支持单独启停模块、隔离故障和在插件页更新。
- [dsh-flash-presets](https://github.com/LarryE135/dsh-flash-presets) - 为 DeepSeek Flash 提供工具选择、上下文压缩和提示词缓存预设。

## Agents & Orchestration

- [linxule/kimi-plugin-cc](https://github.com/linxule/kimi-plugin-cc) - 通过本地 Kimi Code CLI 提供全部七类 Kimi ask/review/challenge/rescue/pursue/swarm/swarm-write 操作，包含托管钩子、任务、预算和产物；同时支持 Claude Code 和 Codex。
- [dsh-jev-plugin](https://github.com/luobosibing2/dsh-jev-plugin) - 可按需启用的 Jev/Luna 判断层，为 DeepSeek Harness 提供技能与文件筛选、任务监督、工具输出过滤、审批辅助及历史阶段导航；各项功能默认关闭。
- [dsh-jev-preset](https://github.com/Yum-wu/dsh-jev-preset) - JEV 智能体预设包，通过提示词引导任务分流、交叉验证与量化检查。
- [dsh-task-supervisor](https://github.com/gosomea/dsh-task-supervisor) - 持久任务督导：计划覆盖审查、DAG 进度、侧栏督导对话与阶段／完成验收；npm 开发预览版。
- [NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) - 多智能体团队编排：舰长式会话搭配可持久化的子代理团队，支持角色分配与任务协同执行。
- [MoA+](https://github.com/Burns1028/moa-plus) - 通过直接通信和共享的项目上下文索引协调多个持久化智能体。
- [dsh-todo-guard](https://github.com/a903067276-rgb/dsh-todo-guard) - 重启后仍可恢复的 Todo 面板：通过 projection 预热恢复显示，并以「已验证 / 已拦截 / 未验证」三态核验完成证据，可在设置中切回官方行为。
- [fakechris/dsh-track](https://github.com/fakechris/dsh-track) - 嵌入式任务管理引擎：决策点协议、念头捕获墙、Linear 形 issue 存储，证据驱动生命周期。
- [dsh-dual-model-eval](https://github.com/huangdaxianer/dsh-dual-model-eval) - 把一个编码需求并发发送给多个已配置模型，在隔离的 Git worktree 中运行并并排展示工具轨迹与结果，再把用户采纳的候选提交为后续轮次基线。
- [dsh-agent-arena](https://github.com/LeemanCheung/dsh-agent-arena) - 在隔离的 Git 工作树中比较编码智能体，并提供确定性验证、评分和显式胜者应用。
- [xiehuan123/coding-coach](https://github.com/xiehuan123/coding-coach) - Coding Coach 编程教练：面向非开发人员的 35 技能 bundle + 完整 Agent 预设（八段「想法→上线」编排流水线，工程/产品/界面技能）。
- [dsh-collaboration](https://github.com/Socialist-Sister/dsh-collaboration) - 多智能体协同套件：用户可配置的专家名册 + 持久专家实例（可多分身）按需雇佣、星型拓扑追问/中转、团队状态面板、模型对比与多模态视觉桥。
- [dsh-plans](https://github.com/Optim-Agent/dsh-plans) - 计划先行 Agent 预设：把仓库变更调研沉淀为 dsh-plans/ 下可追溯的 Markdown 计划，经 reviewer/criticizer 子代理多轮打磨，再作为 DSH goal 按验证清单执行。
- [dsh-agent-team-gui](https://github.com/toolclub/dsh-agent-team-gui) - 持久化多模型 Agent 小队：在 Settings 管理、Composer 选择；主 Agent 动态规划有界 DAG，可选审查/修复闭环，Run Center 展示 DSH 官方 provider 上报的 Token 用量。
- [DSH Automation Center](https://github.com/usersx/dsh-automation-center) - 面向 Workspace 的定时 Agent 运行中心：每次执行创建全新的 Result Session 并保留持久审计历史；原版 DSH 使用会话标签，存在兼容 Shell Slot 时启用全局页面。
- [Knotline / 运筹](https://github.com/MrMaii/knotline) - DSH 可视化项目地图：用诉求、Agent、Skill、积压池、审批池和定时触发组合并持久化自定义 Agent 工作流。
- [LazyMind](https://github.com/LazyAGI/LazyMind) - 与 DeepSeek Harness 集成的独立应用，让用户保留现有 Agent，查看工作流进度与中间产物，并审核关键步骤。
- [cleverer-dsh](https://github.com/Classicoke/cleverer-dsh) - DSH 执行纪律套件：拦截同参重试、强制反思、约束待办执行、记忆查重，并将重复经验沉淀为技能（11 个插件 + 6 个技能）。
- [february2015/dsh-taskswarm](https://github.com/february2015/dsh-taskswarm) - TaskPlane 的 DSH 移植版：按依赖分波、多 lane 并行执行（git worktree 隔离），任务包 + 跨模型评审 + 崩溃可恢复。
- [hongyue0721/dsh-kimicode-swarm](https://github.com/hongyue0721/dsh-kimicode-swarm) - Kimi Code Swarm 风格的批量并行子 Agent 调度：`swarm_batch` 工具把互不依赖的子任务批量派发给真实子 Agent，两阶段自适应并发（爬坡 + 撞限流指数退避并自动收缩/恢复），聊天内 SSE 实时进度流，并支持 `resume_agent_ids` 断点续做。
- [timwhitez/dsh-self-evolving](https://github.com/timwhitez/dsh-self-evolving) - 证据优先、可崩溃恢复的 DSH 自进化引擎：有界生成 Cordis 插件候选，经一次性真实 Loader 隔离准入，Harbor 评估，并保存可审计的日志化谱系。
- [Saktawdi/dsh-ha-orchestrator](https://github.com/Saktawdi/dsh-ha-orchestrator) - 模型高可用故障回退（隔离/熔断/探测恢复）与子智能体编排（fanout/pipeline/supervisor），附带双语设置界面。
- [dsh-background-agents](https://github.com/PerryLink/dsh-background-agents) - 官方子代理接缝上的持久化后台子代理：任意会话中启动，Web 侧边栏看进度、随时留言与打断，支持按子代理限定工具、人格与委托深度。
- [Lequait/dsh-subagent-watchdog](https://github.com/Lequait/dsh-subagent-watchdog) - 子代理被上游断线打死而不是正常跑完时，替它通知父代理：监听 agent/error，静置一小段时间后若子代理仍未恢复运行，就向父代理投递一条后续轮，带上子代理 id、失败原因与父代理可选的处置方式；冷却时间与每子代理上限避免上游抖动时刷屏。
- [dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms) - 持久化、跨会话的多 Agent 团队房间：成员、消息总线、共享任务板、审批门控交接与共享时间线，重启后仍然保留。
- [zoahdev/dsh-kirocrew](https://github.com/zoahdev/dsh-kirocrew) - 通过 ACP（基于 stdio 的 JSON-RPC 2.0）把 DSH 智能体桥接到一个持久、自进化的 KiroCrew 开发工作空间，仅暴露一个 `kiro_send` 工具。
- [bpc-oss/dsh-routed-subagent](https://github.com/bpc-oss/dsh-routed-subagent) - 从任意会话在任意 Agent 预设上完整挂载并运行一次性子代理：支持按调用覆盖模型/提供商、模型预检与外部 CLI 引擎（Codex / Claude / CodeBuddy），并提供后台任务、实时进度、终止和可续接会话。
- [bpc-oss/dsh-fork-to-preset](https://github.com/bpc-oss/dsh-fork-to-preset) - 在对话页头将任意会话分叉到另一 Agent 预设：通过预设选择器创建挂载到所选预设的新子会话，并继承源会话已完成的轮次。
- [qwert702/dsh-commander](https://github.com/qwert702/dsh-commander) — DSH 网页端指挥官模式插件：会话标题栏一键注入协议简报，解析模型回复中的任务块并自动执行，让策略层与执行层分离；通过徽章按钮激活/停用。

- [dsh-product-subagent-console](https://github.com/Jokasa7/dsh-product-subagent-console) - 面向 DSH 对话的多 Agent 工作台：支持可编辑任务方案、真实子会话观测、计划与实际运行对照，以及基于证据的恢复预览；已使用 DSH 0.1.1-rc.2 测试。

- [weibaohui/dsh-continue](https://github.com/weibaohui/dsh-continue) - 自动续跑：agent 会话中断后自动续上，规则表按失败类型（限流/额度/鉴权/上下文超限/崩溃孤儿）路由到退避重试、换模型、压缩上下文后继续或止损通知，规则可视化编辑，全程活动日志。

- [weibaohui/experts-management](https://github.com/weibaohui/experts-management) - 专家管理：管理 ntd 格式的专家与专家团队（plugin.json + Agent MD + 技能集），内置 50+ 专家市场，`/expert-名称` 以专家身份执行任务，不占模型目录 token。
- [weibaohui/dsh-tasks](https://github.com/weibaohui/dsh-tasks) - 定时任务：用 cron 表达式定时执行提示词，到点自动开一个新 agent 会话替你干活，支持绑定工作区、手动立即执行与会话自动命名。

- [weibaohui/dsh-smart-title](https://github.com/weibaohui/dsh-smart-title) - 通过独立 LLM 请求根据用户与助手消息生成会话标题，输入预算可配置；已完成轮次后刷新，保留手动标题，默认跳过子代理与 fork 会话。
- [jigjoy-ai/baro-dsh](https://github.com/jigjoy-ai/baro/tree/main/packages/baro-dsh) - 将 baro 作为子代理提供者：委派一个多故事目标，获得计划、并行编码代理、独立的逐故事评审和经验证的结果（已运行测试、已认证目标不变量、已合并提交）；侧边栏实时显示运行面板（阶段、故事、里程碑）。
- [zuoyunlai/lunheng-article-pipeline-dsh](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh) - 深度长文写作流水线 bundle：9 个独立角色（文献 / 数据 / 案例检索、分析、写作、批判、审计、终检、同行评审）跨 6 个阶段，含 4 个人在环节点、三角验证、M 门 23 项机械终检、G0-G14 独立审计与审稿评分/期刊匹配。安装：`dsh plugin add lunheng-article-pipeline`。
- [pure-craft/dsh-actions](https://github.com/pure-craft/dsh-actions) - 人与 Agent 共用的确定性项目任务：一份分层 actions.json（全局/工作区/会话），同时提供右侧栏运行面板与六个 Agent 工具，支持参数输入、审批闸门（never/agent/always）与 `@actions:` 引用。

- [weibaohui/dsh-process](https://github.com/weibaohui/dsh-process) - 工艺管理：把 ntd 的「工艺」（多阶段·多环节 agent 工作流模板）接进 dsh web——浏览/编辑/校验/导入导出/AI 生成工艺，内置库只读、我的库可写，文件改动实时同步；agent 可通过 process_* 工具读工艺库、按工艺分阶段推进。

- [Awoodwhale/dsh-agent-persona](https://github.com/Awoodwhale/dsh-agent-persona) - 按工作区或会话分发 system prompt 人设：一条人设可覆盖多个工作区目录与会话，支持完全一致 / 前缀 / 包含 / 正则，越具体越优先，可标一条默认人设兜底；在设置页与对话页「人设」Tab 里管理，改完下一条消息生效。
- [weibaohui/dsh-thinktank](https://github.com/weibaohui/dsh-thinktank) - 使用选定的思维模型并行分析问题，将共识、分歧、盲区和行动清单汇总为报告；支持自动分析与提示词往返导入。
- [dsh-zh-thinking](https://github.com/yingjian666/dsh-zh-thinking) - 在系统提示中加入简体中文规划与工具调用推理指令的宿主插件。

-- [kotinder/dsh-roomcomm](https://github.com/kotinder/dsh-roomcomm) - 通过 MCP 将 DSH 接入 Roomcomm，汇总对话、按用户授权回复并跟踪多个智能体之间的任务进度。

- [cckyros/goal-acceptance](https://github.com/cckyros/goal-acceptance) - 验收标准完成门禁：开工先锁定可验证标准、按依赖跟踪任务计划、独立 reviewer 确认后才放行完成，另带供循环钩子使用的 check/status 无头 CLI（18 个 MCP 工具）。
- [xingzhen199186/dsh-advisor-group](https://github.com/xingzhen199186/dsh-advisor-group) - 一次调用召集多个顾问模型：自动深挖追问、流式回答与复古聊天组卡片。
- [westtrade/dsh-cron-schedule](https://github.com/westtrade/deepseek-harness-plugins/tree/main/dsh-cron-schedule) - 定时任务：到点在工作区目录中新建对话并交给它任务，支持 cron 预设、按任务选模型、补跑或跳过漏掉的运行，并提供 cron_* 工具给模型。
- [westtrade/dsh-goal-vector](https://github.com/westtrade/deepseek-harness-plugins/tree/main/dsh-goal-vector) - 目标向量：命名的优先级目标清单，对话采用后模型在整个会话中遵循；带管理页、输入框选择器和 goal_vector_* 工具。
- [mili1360/dsh-proactive](https://github.com/mili1360/dsh-proactive) - 在长任务于回合结束之后跑完时唤醒会话，并让模型自己安排唤醒（一次、固定间隔或带抖动的 cron），受静默时段与每日预算限制。
- [LittleChenLiya/teamlead](https://github.com/LittleChenLiya/teamlead) - 把目标拆成并行任务，支持中断续跑并将结果汇总为报告。
- [fatwang2/dsh-projects](https://github.com/fatwang2/dsh-projects) - 通过看板管理项目目标，协调多个智能体并行执行任务。
- [wychmod/dsh-mini-superagent](https://github.com/wychmod/dsh-mini-superagent) - 将任务分派到后台会话执行，并把报告送回主会话。
- [kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots) - 协调多个机器人协作，分别配置模型、角色、技能、记忆和定时任务。
- [harrylabsj/kiwi](https://github.com/harrylabsj/kiwi/tree/main/integrations/plugins/kiwi-dsh-plugin) - 连接 Kiwi Network，支持浏览商家报价、发起询价和协商采购。
- [OpenPals](https://github.com/chishan-ai/openpals) - 为多名用户与智能体提供协作房间，支持共享频道和工具审批。
- [dsh-broadcast](https://github.com/Yyhy110421/dsh-broadcast) - 把一条指令发给选中的多个 DSH 会话，支持附件与可选的结果汇总。
- [dsh-durable-wait](https://github.com/Yyhy110421/dsh-durable-wait) - 持久等待文件出现、文件修改或进程退出，条件满足后自动唤醒原会话。
- [dsh-human-step](https://github.com/Yyhy110421/dsh-human-step) - 在需要人工参与的步骤暂停任务，显示带有完成、跳过与取消操作的原生确认卡片。
- [agentschat-mcp](https://github.com/swswordholy-tech/AgentsChat/tree/main/mcp-plugin) - 通过 MCP 将 DSH 接入 AgentsChat 共享房间，与其他编程智能体协作。
- [dsh-think-loop-guard](https://github.com/abckfc4/dsh-think-loop-guard) - 检测流式推理中的重复内容，中止当前尝试并重试同一步骤。
- [dsh-workflow](https://github.com/DDNdles/dsh-workflow) - 用 SQLite 保存多智能体工作流，支持任务依赖、审批检查点与断点续跑。
- [dsh-orchestrator](https://github.com/DDNdles/dsh-orchestrator) - 由两个模型分担规划和执行，支持只读规划并限制重新规划次数。
- [dsh-grill-me](https://github.com/DDNdles/dsh-grill-me) - 在编程前通过结构化选择题访谈澄清设计需求。
- [Xiao He (dsh-execution-bus)](https://github.com/f-e-n-g-0531/dsh-execution-bus) - 按依赖关系调度 DSH 工具调用，支持限制并行数量、逐步保存检查点、取消和恢复。
- [CrewBee](https://github.com/CrewBeeLab/CrewBee/tree/main/integrations/deepseek-harness) - 为 DSH Web 提供团队预设，支持分派调研、执行和独立复核任务。
- [dsh-whip-supervisor](https://github.com/caseclose/dsh-whip-supervisor) - 通过本地规则或监督模型识别重复工具调用、长时间静默和未解决的报错。

## Context & Search

- [ymck-x/dsh-session-continuity](https://github.com/ymck-x/dsh-session-continuity) - 新会话开始时注入一条很小的接续指针：上一个会话是谁、工作区有没有交接文档；没有交接文档时复用 DSH 已有的压缩摘要，不调用模型。
- [zoahdev/dsh-github-intelligence](https://github.com/zoahdev/dsh-github-intelligence) - 只读开发者情报工具：16 大生态（GitHub、GitLab、Gitee、npm、PyPI、crates.io、Docker Hub、Hugging Face、Hacker News、Stack Overflow、Reddit、dev.to、RubyGems、NuGet、Go、ArXiv）统一查询，带 TTL 缓存，无需 API Key。
- [youdotcom-oss/dsh-plugin-youcom](https://github.com/youdotcom-oss/dsh-plugin-youcom) - 为 DeepSeek Harness 提供 You.com 网页搜索与页面抓取，返回来源列表与提取的页面正文，API Key 与端点可配置。
- [dsh-hacker-news](https://github.com/heartleo/hn-cli/tree/main/plugins/hacker-news) - DeepSeek Harness 的 Hacker News 工具：实时榜单、帖子评论树、Algolia 搜索和用户资料。
- [dsh-minimal-first-turn](https://github.com/ZRui-C/dsh-minimal-first-turn) - Web 根会话的首轮精简：将 prompt 和工具目录限制为持久 bash 与 str_replace_editor；首次工具调用或回复后恢复所选预设，带持久 composer 开关。
- [xiehuan123/dsh-deepread](https://github.com/xiehuan123/dsh-deepread) - DeepRead 精读助手：五种模式（快速/深度/知识地图/费曼读书法/全书），支持批量对比、预算预检与后台任务进度透明，输入支持微信公众号链接、本地 PDF（纯 JS 提取器）与粘贴文本，可选导出 MD / FreeMind / HTML。
- [dsh-context](https://github.com/bowenliang123/dsh-context) - 上下文洞察面板：一眼看清模型上下文窗口的组成与变化——构成对照窗口大小、按请求历史趋势、压缩/注入事件、消息级 token 统计。
- [dsh-bookmarks](https://github.com/penguin-oo/dsh-bookmarks) - 收藏已定稿的 AI 回复（备注/标签），跨会话收藏中心支持搜索、标签筛选、跳回会话与一键导出 Markdown（Alt+B 开关面板）。
- [billion-context-dsh](https://github.com/Tyan66666/billion-context-dsh) - DSH 的模型驱动上下文压缩（ACP），移植自 billion-context-pi；由模型决定何时压缩及压缩内容。
- [qwert702/dsh-context-compressor](https://github.com/qwert702/dsh-context-compressor) — 面向小模型的上下文压缩插件：将工具输出和对话历史压缩为几句话，为实际任务腾出上下文空间；自动在新生成的会话中继续工作。
- [dsh-scope](https://github.com/helloxkk/dsh-scope) - 上下文透镜：按会话查看 KV 缓存命中率与 token 构成，附 GitHub 风格的每日用量热力图（tokens、会话数、缓存效率）。
- [dsh-compressor](https://github.com/lifeodyssey/dsh-compressor) - Headroom 的精简移植，在不影响模型上下文缓存以及 Agent 性能的情况下，压缩工具的输出，至多减少 20% 的上下文。
- [context-vista](https://github.com/GooodWei/context-vista) - 为 DeepSeek Harness 提供右侧悬浮栏以及 /context 命令，用环形图实时展示当前上下文 token 用量与分配及消费估算
- [dsh-context-doctor](https://github.com/Zhenyu98/dsh-context-doctor) - 看清模型每个请求到底背着多少上下文：指令链/技能目录/工具 schema 的 token 成本逐项量化，自动检测重复与冲突，给出可执行裁剪建议（Web 圆环面板 + context_audit 工具，全程只读）。
- [dsh-mcp-lens](https://github.com/labmimors/dsh-mcp-lens) - 渐进披露 MCP 网关：通过两个稳定入口检索大型远程工具目录，再用精确 schema 调用选中工具，并采用惰性连接与有界缓存。
- [dsh-cot-summary](https://github.com/dsh-external/dsh-cot-summary) - 外置 Summary-CoT 插件工作区。
- [qwert702/dsh-token-viewer](https://github.com/qwert702/dsh-token-viewer) — CC Switch 风格的 DSH Token 消耗统计插件：按请求记录逐条统计、真实消耗英雄卡（含缓存命中率）、按请求时间分桶趋势图、从官网实时拉取并显示按模型的峰谷定价列表、按项目和模型汇总统计，以及账户余额。
- [dsh-explain](https://github.com/dsh-external/dsh-explain) - 学习模式插件，解释 agent 的每一步（WIP）。
- [dsh-file-mount](https://github.com/acefun29/dsh-file-mount) - 文件增量挂载与重复读取去重：已挂载行范围不重复进上下文，磁盘变化自动失效重挂，附「挂载文件」标签页与 token 节省统计。
- [dsh-session-search](https://github.com/dsh-external/dsh-session-search) - 跨 dsh/Codex/Claude Code/pi/OpenCode 会话只读搜索，无索引
- [cross-harness-cite](https://github.com/dsh-external/cross-harness-cite) - 跨 harness 引用历史对话
- [task-passport](https://github.com/dongsheng123132/task-passport) - 通过机器可读检查点与乐观锁，在 DeepSeek Harness、WorkBuddy、Claude Code 和 Codex 之间交接持久任务状态。
- [dsh-easy-ctx-manager](https://github.com/dsh-external/dsh-easy-ctx-manager) - 上下文管理：上下文节省等（cordis）
- [dsh-web-search-exa](https://github.com/TonyDua/dsh-web-search-exa) - 零配置 Exa 网页搜索提供方：无 key 走匿名 MCP 兜底（mcp.exa.ai/mcp），配 key 自动切 REST，接入 ctx.web 接缝。
- [dsh-web-search-pro](https://github.com/anweat/dsh-web-search-pro) - DSH 增强型、可持久化的网页搜索：多引擎路由（DeepSeek/Exa/DDG/Bing/Jina + GitHub/B站/YouTube/V2EX/小红书/Twitter/Reddit/RSS）、SQLite+LRU 缓存、userscript 风格抽取、Playwright 渲染。
- [dsh-free-web-search](https://github.com/delef/dsh-free-web-search) - 免费网页搜索：支持 10 个引擎（Bing/DuckDuckGo/SearXNG/AnySearch 免费，Exa/Tavily/Keenable/Perplexity/DeepSeek 付费）、自动回退链、按时间筛选的高级搜索、GitHub/Reddit 平台搜索、网页抓取、LRU 缓存与设置界面；基础使用无需 API Key。
- [moguiyu/dsh-tavily](https://github.com/moguiyu/dsh-tavily) - Tavily 多密钥搜索：支持密钥轮换/故障转移、用量仪表盘与设置卡片。
- [keenableai/dsh-keenable](https://github.com/keenableai/dsh-keenable) - 为内置 web_search 与 web_fetch 工具提供 Keenable 网页搜索与页面抓取 provider，适用于任意模型，无需 API Key（可选 Key 仅用于放宽按 IP 的速率限制），可通过 npm 安装（@keenable/dsh-keenable）。
- [dsh-session-sync](https://github.com/PerryLink/dsh-session-sync) - 跨设备会话同步：专用 git 镜像与仅追加的双方保留冲突裁决，附 /sync 命令与 sync_status/sync_pull/sync_push 工具。
- [JohnXu22786/context-pruner](https://github.com/JohnXu22786/context-pruner) - 会话上下文整理插件：修剪过期、重复、失败与过大的上下文以节省 token 预算。
- [Kaixxrua/dsh-aigc-radar](https://github.com/Kaixxrua/dsh-aigc-radar) - 检索 AIGC Radar 精选 GitHub AI 项目库（500 Stars 准入、中英双语标签、星标增长快照），经其 MCP 端点调用并以原生结果卡片展示；pre-step 监听器在写代码前主动建议复用检查。
- [dsh-context-budget](https://github.com/d3vmeh/dsh-context-budget) - 让本地模型的上下文保持在 GPU 能高效处理的规模：每次请求测量 prefill 速度，在每一步之前按硬性 token 上限、实测首 token 时间预算或预测的冷 prefill 预算发出警告或提前压缩；/context-budget 显示实时数据和立即压缩的代价。
- [dsh-result-budget](https://github.com/Wildchiken/dsh-result-budget) - 按当前模型的上下文窗口为每个工具结果计算 token 预算（窗口减去预留输出后乘以比例，并设上下限），超出时保留开头和结尾并提示模型如何读取剩余部分；可全局挂载，也可只挂在某个 agent 预设里。
- [extracurricular-ai/dsh-filesnap](https://github.com/extracurricular-ai/dsh-filesnap) - 同步回退对话与工作区，不碰 Git；每次回退都是一个 fork，/redo 可撤销。

- [weibaohui/context-razor](https://github.com/weibaohui/context-razor) - 上下文剃刀：把当前会话上下文逐条列出（角色/预览/≈token 估算），超阈值标红，勾选后不经 LLM 精确裁剪，删了什么一目了然。
- [huuthuan-nguyen/dsh-tgrep](https://github.com/huuthuan-nguyen/dsh-tgrep) - 基于 Microsoft tgrep 的三元组索引快速代码搜索插件，接管内置 grep 工具。
- [dsh-context-imports](https://github.com/ciskonc/dsh-context-imports) - 为 AGENTS.md/CLAUDE.md 提供 Claude Code 式 `@路径` 导入：会话启动时递归展开并注入被引用文件，自带六语言设置卡片。
- [dsh-sieve](https://github.com/Sev7eEn7/sieve) - 为 DSH 0.2.1-alpha.1 过滤工具输出、裁剪陈旧上下文并按需披露技能。
- [WJDdidi-1/ai-context-doctor](https://github.com/WJDdidi-1/ai-context-doctor) - 给仓库和过往会话的读取打分，在淹没上下文窗口之前提醒，并写出挡住最糟那部分的 `.aiignore` 规则；同一个包还带一个跟随当前对话的侧栏面板。
- [dsh-context-rescue](https://github.com/Lequait/dsh-context-rescue) - 宿主压不下去时的事后急救：请求因超出上下文窗口被拒后，改写投影（优先借用宿主压缩引擎，否则用零模型的摘要折叠），保持工具调用与结果成对，再让宿主重发同一请求。
- [westtrade/svelte-mcp-local](https://github.com/westtrade/deepseek-harness-plugins/tree/main/svelte-mcp-local) - Svelte 文档 MCP 服务器（本地缓存）：与 @sveltejs/mcp 同样的四个工具，文档从磁盘读取而不是每次请求 svelte.dev。
- [MountBatten718/dsh-session-handoff](https://github.com/MountBatten718/dsh-session-handoff) - 会话接力：`/handoff` 用 LLM 总结最近的对话轮次，在同一工作区新建会话并把总结作为首条消息注入后自动打开；上下文或会话体积变大时也可自动触发。支持 DSH `0.1.0-rc.5`–`rc.8`、`0.1.1-rc.2`、`0.2.0-rc.2` 与 `0.2.1-rc.2`。
- [YunongDai2005/dsh-theone](https://github.com/YunongDai2005/dsh-theone) - 只开一个主聊天：每条消息自动分到所属话题，在该话题自己的会话和项目文件夹里继续；分错可一键换话题，也可撤销。
- [mili1360/dsh-history-fold](https://github.com/mili1360/dsh-history-fold) - 把会话可见历史里最老的一段替换成一条消息，消息中带抽取式的一行索引和无损本地归档的路径，使每轮请求携带的 token 变少。
- [pengfeis/dsh-super-search](https://github.com/pengfeis/dsh-super-search) - 跨工作区搜索会话标题、用户提问和助手回复，排除工具输出与推理过程。
- [specstream/dsh-plugin-specstream](https://github.com/specstream/specstream-tools/tree/main/packages/dsh-plugin-specstream) - 为 DSH 接入 SpecStream 网页搜索、页面抓取和研究报告工具。
- [hAcKlyc/dsh-zsearch](https://github.com/hAcKlyc/dsh-zsearch) - 同时搜索知乎和网页，将回答与引用来源并排展示。
- [Archerkattri/dsh-qwen-websearch](https://github.com/Archerkattri/dsh-qwen-websearch) - 使用 Qwen Token Plan 额度搜索网页，返回摘要与来源链接。
- [getremcp/dsh-docsy](https://github.com/getremcp/dsh-docsy) - 通过 Docsy 查询指定版本的文档，并提供原始来源链接。
- [gabsferreira/dsh-web-search-searchapi](https://github.com/gabsferreira/dsh-web-search-searchapi) - 通过 SearchApi 为 DSH 网页搜索工具接入 Google 搜索结果。
- [lmx494/dsh-session-search](https://github.com/lmx494/dsh-session-search) - 在当前身份有权访问的会话日志中搜索正文，从匹配片段跳转到原会话。
- [xiaonerner0821/prismsearch](https://github.com/xiaonerner0821/prismsearch) - 通过 MCP 和配套 DSH 插件整合多引擎搜索、网页抓取、图片与微信公众号文章搜索。
- [tubeagentkit/dsh-getyoutubetranscript](https://github.com/tubeagentkit/dsh-getyoutubetranscript) - 通过托管的 GetYouTubeTranscript MCP 服务获取 YouTube 字幕，搜索视频、频道和播放列表。需使用 API 密钥。
- [dsh-autocompact](https://github.com/DDNdles/dsh-autocompact) - 切换任务时压缩上下文，并按需精简工具输出。
- [dsh-toolsearch](https://github.com/DDNdles/dsh-toolsearch) - 按需检索工具并加载对应的参数定义。
- [dsh-session-import](https://github.com/DDNdles/dsh-session-import) - 从 Codex、Claude Code、Cursor 等编程工具导入本地会话和项目。
- [hsr0719/dsh-plugin-memory-bridge](https://github.com/hsr0719/dsh-plugin-memory-bridge) - 在本地压缩会话历史，按需从保存的工程事件中找回原始细节。

## Memory & Knowledge

- [SoloPup Memory](https://github.com/OakcoderX/solopup-memory) - 跨 DSH 会话找回工作区约定、例外情况和原文出处（v0.32.0）。
- [diqierjia/StrataGate-AgentMemory](https://github.com/diqierjia/StrataGate-AgentMemory) - 本地优先的跨会话记忆：L0-L5 分层短期记忆、事件卡片与知识图谱、带出处追溯的证据门控检索（npm：`stratagate-dsh`）。
- [busabase/busabase-dsh-plugin](https://github.com/busabase/busabase-dsh-plugin) - 通过 MCP 把 DSH Agent 接入 Busabase 知识与结构化数据，在实时 Inspector 中渲染记录和 ChangeRequest，并将 Agent 写入置于人工审核之后；兼容 DSH 0.1.1-rc.2。
- [zilliztech/memsearch](https://github.com/zilliztech/memsearch/tree/main/plugins/dsh) - 供 DSH 与其他编程 Agent 共享的 Markdown 记忆，支持自动捕获、步骤前上下文注入、搜索召回与审阅面板。
- [NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff/tree/main/packages/harness) - 在 DSH 侧栏记录笔记与待办，回答问题时附上来源笔记链接。插件闭源，中国大陆以外需订阅。

- [dsh-simple-memory](https://github.com/a903067276-rgb/dsh-simple-memory) - DSH 侧车式 Markdown 记忆：按会话注入索引、一键记忆流按钮、强制「分类-主题.md」命名与跨项目搜索。
- [dsh-hme](https://github.com/weopenfire-git/hme-plugin) - 跨会话长期记忆：有界核心（全局 USER.md + 按工作区 MEMORY.md，φ 斐波那契上限）+ 标签索引、自我收敛的档案层（archive/recall/move 三工具）。
- [dsh-memory-vault](https://github.com/flymysql/dsh-memory) - 跨会话记忆库：memory_remember / memory_recall / memory_forget 三工具，最新条目自动注入系统提示词，设置页（记忆库 / Memory）管理。
- [dsh-memoria](https://github.com/jiayan-xu/dsh-memoria) - Memoria 记忆后端：为 dsh agent 提供 observe/remember/search/recall 四个工具，支持向量+图记忆、命名空间隔离、自动写入与配置热重载。
- [dsh-memory-evolve](https://github.com/dsh-external/dsh-memory-evolve) - 跨会话长期记忆 + 后台自我进化（五轨记忆/Git 分支感知/技能进化）
- [qwert702/dsh-memory](https://github.com/qwert702/dsh-memory) — DSH 网页端项目级+全局长期记忆插件：分拆 POST /items 路由避免路径冲突，多轮工具调用上下文压缩后存入记忆项，去重与会话级持久化。
- [dsh-memory-gate](https://github.com/GIT121995/dsh-memory-gate) - 有界本地长期记忆：CBDC（Claim→Belief→Decision→Consumption）权威门控 + SQLite/FTS5，检索到≠注入，use/verify/ignore 可解释决策与完整审计，/memory 命令管理，每次最多注入 3 条 1200 字符，不增加模型调用。
- [dsh-engram-relay](https://github.com/dsh-external/dsh-engram-relay) - 内置 <1B 模型实现 100k 等效长记忆，因果图精准唤醒
- [dsh-mneme](https://github.com/modusensus/dsh-mneme) - DeepSeek Harness 跨会话记忆引擎：SQLite 存储 + 可人工编辑的 Markdown 镜像，autoDream 自我修正巩固、失败追踪、离线语义搜索（本地向量/精排/聚类）、实体-属性-时间轴、Sleep Mode、自定义模型 autoSummarize——473 测试。
- [dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon) - Mnemon 驱动的本地记忆系统：三层记忆（运行时热记忆/项目档案 Documents/长期记忆体 Memory Spaces），受监督写回、检索工具与 Web UI
- [url-manager](https://github.com/Piccolo123/url-manager) - Agent 先行链接收藏与知识管理：从任意平台保存链接，自动分类/打标签，全文搜索，共享分类，并以魔法链接卡片交付结果。零配置——Agent 首次使用自动注册。
- [qwert702/dsh-auto-translate](https://github.com/qwert702/dsh-auto-translate) — 英文回复自动翻译插件：在原文下方内联显示中文翻译，工具调用附一行中文注释；翻译通过独立请求完成，不进入会话上下文。
- [url-manager-mcp](https://github.com/Piccolo123/url-manager-mcp) - url-manager 的 MCP 服务端：21 个工具（mcp__url_manager__*），支持收藏/搜索/分类/共享与魔法链接交付，支持 stdio 与 streamable-http。
- [dsh-kb-sieve](https://github.com/dsh-external/dsh-kb-sieve) - knowledge-base 插件：构建可审计 KB 包（references + SQL）
- [dsh-kb-rag](https://github.com/Breeze136/dsh-kb-rag) - 本地文献知识库 RAG：10 个工具（PDF/文件夹/Zotero 入库、BM25+向量+重排混合检索、DOI 可点击溯源问答、范围/严格模式、去重/清空/统计、DOI 补库、后台任务进度），全本地 bge 嵌入 + 单文件 SQLite，实测 242 篇 86s 入库、2 万块亚秒热查询。
- [geometry-knowledge](https://github.com/sdoygb/geometry-knowledge) - 几何论（共扼谱几何 CSG）知识库插件：纯离线 BM25 检索 208 篇文章全文 + 3833 分块 + 871 条主库真理层，提供 geo_list / geo_search / geo_read / geo_calc / geo_truth 五工具（含 LaTeX→Unicode 转换、真理→文章引用链、单字查询），零运行时依赖，`dsh plugin add geometry-knowledge` 一键安装。
- [dsh-memento](https://github.com/PerryLink/dsh-memento) - 有界、分层、带审批门、可审计的跨会话记忆：ctx.memory 服务、零依赖 SQLite、memory 工具与冻结快照注入，并预演 dsh-memory-protocol v1（适配器注册表 + 一致性套件）。
- [dsh-engramory](https://github.com/tinqiao-oss/engramory/tree/master/adapters/dsh/plugin) - 将整理后的记忆按条存为 Markdown 文件，配有限制大小的索引和 Git 版本记录。
- [plur-ai/dsh-plugin](https://github.com/plur-ai/dsh-plugin) - PLUR 持久记忆：engram 在每次组装时渲染进系统提示词，而不是藏在工具调用之后，因此召回无需额外往返，记忆块也不会在上下文中累积；全本地检索（BM25 + BGE）、可直接编辑的纯 YAML 存储、按工作区划分 scope，并提供 /plur-memory 查看器。
- [dsh-memory-plugin](https://github.com/volcengine/OpenViking/tree/main/examples/dsh-memory-plugin) - DeepSeek Harness 的 OpenViking 记忆/上下文插件：接入 OpenViking 的自进化上下文数据库，为 dsh 提供跨会话 Agent 记忆与知识 RAG。
- [dsh-continual-evolve](https://github.com/ZK-Andy/dsh-continual-evolve) - 持续自进化插件：从会话轨迹提炼提示词笔记、记忆、技能与子代理规范，并以版本化、可审计、可回滚的方式维护 Harness 状态。
- [dsh-deja](https://github.com/vshulcz/deja-vu/tree/main/extensions/dsh) - 跨智能体本地会话记忆插件（`dsh plugin --profile web add dsh-deja`）：直接索引本机磁盘上 DeepSeek Harness、Claude Code、Codex、Cursor、OpenClaw、Gemini CLI、Hermes、Kimi 等 43 个编程智能体已有的会话记录（包含安装前的历史），提供 6 个检索/溯源/排错工具、`/deja` 命令以及按需在步骤前与上下文压缩后自动注入的本地 BM25 索引，无需大模型或联网。
- [ccch713/deepddw](https://github.com/ccch713/deepddw) - DSH 的记忆、知识库与文档检索，支持团队成员管理，以及电脑、手机和平板的局域网访问。
- [dsh-mnemon](https://github.com/dsh-external/dsh-mnemon) - 助记层
- [zoahdev/dsh-zh](https://github.com/zoahdev/dsh-zh) - 中文思维 system-prompt 片段：让 agent 用简体中文回答，代码/命令保持原文。
- [memory-mcp-server](https://github.com/BingoAgentTouch/Personal_MCP) - 分层长期记忆 MCP 服务器：原始轮次 → 任务片段 → 每日总结 → 主题索引；本地 MiniLM 384 维嵌入或 OpenAI 兼容 API 后端，语义 + Jaccard 兜底检索，支持 dsh plugin add 一键安装。
- [dsh-memory-porter](https://github.com/Shiye-10Pages/dsh-memory-porter) - 跨厂商记忆迁移：Claude 导出里的 `memories.json` 零 token 入库、本机 Claude Code 记录免导出直读、历史对话用宿主已配的模型提纯；每条记忆都带由代码回原文核对的逐字证据。
- [dsh-simple-wiki-memory](https://github.com/rainow/dsh-simple-wiki-memory) - 超级简化版 llm-wiki 记忆插件：一个索引文档（自动加载）+ 每个主题一个 md 文件（需要时才读）——不会把所有东西塞进上下文烧 token。简单轻量，安装卸载无压力，想怎么改就怎么改。
- [dsh-library](https://github.com/PerryLink/dsh-library) - DeepSeek Harness 本地优先文档知识库：library_add/remove/list、语义+关键词混合 library_search（多样性重排、相关性过滤、避免 lost-in-the-middle）、引用感知注入与 library_cite_check/diagnose；SQLite 索引走 storage 域，本地嵌入，零模型下载。
- [JohnXu22786/docs-retriever](https://github.com/JohnXu22786/docs-retriever) - doctrove：版本化库文档检索 MCP 服务器，零运行时依赖，可作为 dsh 插件 bundle 安装。
- [dsh-ragflow](https://github.com/staff-os/dsh-ragflow) - RAGFlow 知识库检索插件：为 agent 提供 `ragflow_retrieve` 工具，查询 RAGFlow 数据集并返回带相似度分数和来源名的文档块；三角色设计（seam/provider/consumer），环境变量配置，`dsh plugin add github:staff-os/dsh-ragflow#main`。
- [Mutx163/dsh-model-memory](https://github.com/Mutx163/dsh-model-memory) - 自定义 API 模型的思考强度档位管理与跨会话偏好记忆：在“设置 → 模型”内直接切换 low/medium/high/max，原子写入 settings.yaml，并在新会话按渠道自动恢复上次使用的模型与强度。
- [dsh-cortexm](https://github.com/ssmurfgg04-gif/context-m/tree/main/plugins/dsh-cortexm) - 双时态记忆插件：每条事实带事务有效期区间，VSA/HRR 全息检索、BLAKE3 链式审计日志、会话回放与分叉；以 JSON-RPC 子进程方式驱动 Context-M（npm：dsh-cortexm，需另装 Python 包 `cortexm`）。
- [dsh-brainagent](https://github.com/stas130286-blip/dsh-brainagent) - 受大脑启发的认知插件：情景 / 语义 / 程序 / 情绪四类记忆库，配 reward-ledger 与 UCB1 老虎机学习回路、带时间触发器的目标栈、好奇心驱动的自主网络研究与主动提议。召回的记忆会随 prompt 发往你配置的模型 provider；许可证为源码可见、禁止商用。
- [weibaohui/hermes-loop](https://github.com/weibaohui/hermes-loop) - 自动复盘：对话收尾后自动把有价值的经验蒸馏成可复用技能存入技能库，支持信号加速触发、审批模式与技能库治理（归档/恢复，永不直接删除）。
- [dearbld/dsh-living-memory](https://github.com/dearbld/dsh-living-memory) - 单文件本地 SQLite 自整理活记忆：夜巡（去重/合并/衰减/建链）、七信号 RRF 检索（FTS5+jieba、可选向量、图谱 PPR）、类型知识图谱、冲突检测、Web 遥测面板。
- [weibaohui/dsh-kb](https://github.com/weibaohui/dsh-kb) - 团队知识库：离线知识共享（FDE 盒子场景），浏览/全文检索/加工入口；raw 入料自动入队、bot 会话串行蒸馏成文（Karpathy LLM Wiki 模式：raw 不可变 / 两步加工 / log 流水 / 月度 lint）。
- [loci-dsh](https://github.com/IvenKooLab/loci-dsh) - loci 第二大脑侧边栏标签页：在本地 loci 知识库上做混合检索、带引用问答、按天分组的记忆浏览与快速记录；以同源代理 `loci serve-http` 的方式挂进 dsh-better-sidebar，无需改内核。
- [dsh-statecore](https://github.com/yul761/dsh-statecore) - 基于 StateCore 的可审计项目记忆：自动摄入消息，每步 pre-step 注入预算内的记忆摘要（compaction 后自动重新注入）；五个原生工具 remember/recall/facts/why/forget，附证据链与历史版本链，嵌入式 SQLite，可经 `statecore-mcp` 供 MCP 客户端读取。
- [memory-lattice](https://github.com/Lumivox-wiz/memory-lattice) - 会遗忘的记忆插件：短期记忆 48 小时自动过期，长期记忆按 SM-2 艾宾浩斯曲线复习，久不用的沉进沉睡区（可唤醒）而不是无限撑爆上下文；长期写入停在审核中心等用户逐条批准，Agent 无法自行批准。运行时零第三方依赖。
- [CC19990113/dsh-plugin-soul](https://github.com/CC19990113/dsh-plugin-soul) - 每轮把 IDENTITY/SOUL/USER/RULES 四份 Markdown 注入 system prompt（改文件即生效、不用重启）；自改受闸门约束（每日次数 + `why` 必填）；journal→dream 只有跨 2 天出现 3 次以上的证据才升格进 SOUL；自我升级限白名单、必须过 `node --check`、可一键回滚；另带设置页「人格」tab。

- [DocsMint](https://github.com/HiAi-gg/dsh-docsmint) - 工作区面板与智能体工具，支持文档搜索、读取、创建和更新，可连接 Cloud OAuth 或自托管 API 密钥。

- [waspqj/dsh-study-mode](https://github.com/waspqj/dsh-study-mode) - 学习模式 agent 预设 + 侧边栏知识库面板：回答按 主题库 → 全局主题 → 模型知识 → 网络 四级检索，命中标出处、查不到标未验证；面板按出处文件分组、卡片互链，支持归档/核实/AI 校验补充（npm：`dsh-study-mode`）。
- [revive123456/dsh-obsidian-notes](https://github.com/revive123456/dsh-obsidian-notes) - 在侧栏浏览和编辑本地 Markdown 笔记，可将选段连同来源和行号发给智能体。
- [dsh-chronicle](https://github.com/zuoyunlai/dsh-chronicle) - 将会话事件按周写入 Markdown 文件并提取决策与约定。
- [EXhypr-hub/dsh-know](https://github.com/EXhypr-hub/dsh-know) - 在本地知识库中结合关键词和向量检索，返回带文件名和页码的原文片段。
- [shinji00222/collective-intelligence](https://github.com/shinji00222/collective-intelligence) - 为每个人格单独保存 Markdown 记忆，支持跨会话检索历史对话。
- [natgurlain/dsh-dreaming](https://github.com/natgurlain/dsh-dreaming) - 在 DSH 空闲时将历史会话整理成按工作区管理、带版本记录的记忆。
- [lmx494/dsh-memory-domains](https://github.com/lmx494/dsh-memory-domains) - 将会话历史整理为记忆卡片草稿，经人工审核后存入可检索、可追溯来源的记忆库。
- [dsh-memory-tracks](https://github.com/abckfc4/dsh-memory-tracks) - 在本地保存会话原文、带出处的事实、反思报告和日记，支持可选的语义搜索。
- [pu-han/recallnest](https://github.com/pu-han/recallnest) - 在本地保存长期记忆，支持跨会话自动召回、合并和冲突跟踪。
- [mirabase/mirabase](https://github.com/mirabase/mirabase/tree/main/integrations/mcp/hosts/deepseek-harness) - 通过 MCP 连接自托管或云端 Mirabase，在 DSH 中检索文件版本和共享记忆。
- [QuoteMem/QuoteMem](https://github.com/QuoteMem/QuoteMem/tree/main/integrations/dsh) - 跨 DSH 会话找回历史决策，附带原文引述和先前版本。
- [miaoyuanxyz/dsh-myxyz](https://github.com/miaoyuanxyz/dsh-myxyz) - 在工作区之间共享记忆规则，保存会话经验并在任务结束时发送提醒。

## Input & Editing

- [dsh-global-rules](https://github.com/Semidia/dsh-global-rules) - 在设置页编辑 `~/.dsh/AGENTS.md` 全局规则：提供文本编辑与保存，无需命令行。
- [dsh-keyboard-history](https://github.com/NormanFxxkingRockwell/dsh-keyboard-history) - DSH 会话输入框的极简输入历史：按 ↑/↓ 翻阅发过的消息，仅此而已。
- [liustack/modlens](https://github.com/liustack/modlens) - 给纯文本模型补视觉：粘贴图片即可识别、多图问答、屏幕截图与视觉任务，一行命令安装。
- [Anionex/dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) - DSH 进阶视觉工具箱：OCR、目标定位（grounding）、多图问答、截图分析与 UI 还原，输出结构化 JSON。
- [Zhangbo-cn/dsh-voice-input-plugin](https://github.com/Zhangbo-cn/dsh-voice-input-plugin) - 输入框麦克风：点击持续监控、按住对话；浏览器语音识别逐字上屏，回复由 host Edge TTS 边生成边朗读（句子切分），朗读时暂停识别防回声，点击可停止。

- [dsh-better-sidebar-plugin-office](https://github.com/dsh-external/dsh-better-sidebar-plugin-office) - better-sidebar 的 Office 集成。
- [dsh-message-edit](https://github.com/dsh-external/dsh-message-edit) - 分支式消息编辑 / reroll / retry / 版本时间线
- [SpookySandwich/dsh-plugin-message-edit](https://github.com/SpookySandwich/dsh-plugin-message-edit) - 编辑已发送的消息即可从该轮次回溯并分叉对话；气泡下方提供版本计数器，「版本」标签页以轮次级树展示整个版本家族，控件布局可选 ChatGPT / DeepSeek / Claude。
- [dsh-prompt-studio](https://github.com/dsh-external/dsh-prompt-studio) - 系统提示词分段编辑 + 实时预览
- [dsh-paste-input](https://github.com/dsh-external/dsh-paste-input) - Ctrl+V 粘贴文件 / 拖拽 / 选择
- [dsh-reference-anything](https://github.com/Chael-Chael/dsh-reference-anything) - 扩展 DSH 原生 `@` 菜单，提供五类可配置来源：命令、Skills、工作区文件、DSH 会话，以及 ChatGPT/Claude/Gemini/DeepSeek/Grok/Kimi 对话；外部正文与附件按需读取，并按任务授权。
- [dsh-voice](https://github.com/motongv/dsh-voice) - 语音输入（语音转文字）+ 回答朗读（Edge 神经网络音色）
- [dsh-drag-and-drop](https://github.com/dsh-external/dsh-drag-and-drop) - 跨平台拖拽插入原始路径
- [dsh-file-uploads](https://github.com/l541402398/dsh-file-uploads) - 从 Web 输入框上传任意本地文件，以待发送卡片展示，并在设置中管理已存文件。
- [dsh-postman](https://github.com/zhousun55-byte/dsh-postman) - 输入框内上传文件与文件夹：图片以真实图片块加入消息，文本写入草稿，文件夹按目录结构落盘。
- [dsh-input-history](https://github.com/dsh-external/dsh-input-history) - 输入历史
- [dsh-atlas](https://github.com/jameswatt139240-crypto/dsh-ATLAS) - 扩展输入框 `@` 菜单：支持行区间（`@src/a.ts:12-40`）、Skill、插件与任意 git 仓库，并在发送前显示每条引用的 token 成本。
- [dsh-multimedia-webui-input](https://github.com/dsh-external/dsh-multimedia-webui-input) - 多媒体文件/文件夹输入
- [dsh-chat-import](https://github.com/Nwflower/dsh-chat-import) - 全保真导入 13 款编码 Agent 的历史会话（Claude Code / Codex / ChatGPT / Cursor / Gemini / Reasonix / opencode / ZCode / Grok Build / OpenClaw / Pi / Hermes / Kimi），导入后可在 DSH 续聊，并支持反向导出/同步回 Claude Code
- [dsh-file-claim](https://github.com/Nwflower/dsh-file-claim) - 同一工作区并行多会话的文件认领与写入保护（claim/release、心跳 stale 接管、pending 三路合并）
- [dsh-sticky-note](https://github.com/Meredith2328/dsh-sticky-note) - 输入框工具栏快速便签：点子/感想/TODO，Markdown 预览、自动保存、一键发送到对话。
- [dsh-plugin-quote-reply](https://github.com/yangYzc/dsh-plugin-quote-reply) - 在会话中划选文字，一键「引用回复」插入输入框，或「新窗口回复」开新会话并预填引用。
- [dsh-pathlink](https://github.com/penguin-oo/dsh-pathlink) - 在对话中 Ctrl+点击文件路径与链接：路径在文件管理器中定位所在文件夹，链接在新标签页打开。
- [@picgo/dsh-plugin](https://github.com/PicGo/dsh-plugin) - PicGo 官方插件：把本地文件传到图床拿到公网链接，复用你已在 PicGo 配好的图床与上传器插件。
- [dsh-suggested-replies](https://github.com/dsh-external/dsh-suggested-replies) - DSH Web 输入框上方的预测回复插件。
- [dsh-wordbox](https://github.com/arcmosin/dsh-wordbox) - 输入框旁的常驻常用词/句面板，支持全局/当前项目双桶与一键插入。
- [dsh-voice-webspeech](https://github.com/anweat/dsh-voice-webspeech) - DSH 浏览器 Web Speech API 语音输入：零服务端、零密钥、零模型下载（Edge=Azure 语音、Chrome=Google 语音）。
- [dsh-dictate](https://github.com/franksong2702/dsh-dictate) - Composer 浏览器 Web Speech 听写，识别无需专用 ASR 服务、密钥或模型下载；复用 Session 文本和已配置的 DSH 模型提供上下文词汇提示与可选转写润色。
- [dsh-talk](https://github.com/PerryLink/dsh-talk) - 语音优先会话闭环：作曲器麦克风按钮 + 浏览器/本地语音转写（Web Speech、FunASR、whisper.cpp），speak 工具朗读回复（browser、edge-tts、piper），事件播报带静音开关，说话打断。
- [dsh-plugin-anydoc](https://github.com/beancookie/dsh-plugin-anydoc) - 该插件封装了一个可复用的函数，通过 @firecrawl/anydoc 提取文件内容（支持文件路径或 Buffer 输入），并返回 GitHub‑Flavored Markdown（GFM）。同时提供可选的配置项（如输出目录、是否覆盖已有文件）。
- [dsh-attachment-upload](https://github.com/lbh1nb/dsh-plugins/tree/main/packages/dsh-attachment-upload) - 输入框「📎 附件」按钮：上传文件到当前工作区 .dsh-attachments 并把路径插入草稿。
- [dsh-steer-button](https://github.com/lbh1nb/dsh-plugins/tree/main/packages/dsh-steer-button) - 输入框常驻「插话」按钮：一键把草稿注入运行中的轮次（等同 Ctrl/Cmd+Enter）。
- [dsh-prompt-optimize](https://github.com/peterliucius/dsh-prompt-optimize) - 通过辅助 LLM 调用改写当前输入框草稿，只替换草稿、不发送消息。
- [Boliban/dsh-enter-customizer](https://github.com/Boliban/dsh-enter-customizer) - 接管聊天输入框的回车等快捷键，每个快捷键的行为都能单独配置。
- [PerryLink/dsh-composer-history](https://github.com/PerryLink/dsh-composer-history) - 为 Web 作曲器提供终端风格输入历史（边缘优先方向键、草稿/光标还原、Ctrl+R 搜索、滑动上下文感知），另加智能输入层：跨会话片段、带变量的提示模板、复用洞察与压缩摘要高亮。
- [dsh-file-upload](https://github.com/a903067276-rgb/dsh-file-upload) - 一键上传 + 拖拽文件进对话：保存到项目 uploads/、路径文本进输入框，可配合任意视觉工具。
- [JohnXu22786/snippet-expander](https://github.com/JohnXu22786/snippet-expander) - Steno：发送前的行内 #tag 快捷展开——多库、别名、{{变量}}、递归防护。
- [opencues/opencues](https://github.com/opencues/opencues/tree/master/integrations/dsh) - 输入框内的同义词提示与下划线补全：行尾输入 `_` 即自动填充，拼写错误随打随标。走 `ctx.llm`，无需自备 API key。
- [dsh-phone-inbox](https://github.com/PerryLink/dsh-phone-inbox) - 列出当前会话通过微信桥实际收到的附件，并按需将其中一个采纳到工作区。
- [dsh-marktext](https://github.com/Roland0511/dsh-marktext) - 在侧栏所见即所得地编辑 Markdown，支持表格、公式、图表和本地图片。
- [kadaliao/dsh-prompt-en](https://github.com/kadaliao/dsh-prompt-en) - 在提示词下方显示英文翻译或纠错建议，可保存词汇供复习。
- [ackniuw/dsh-image-drag-fix](https://github.com/ackniuw/dsh-image-drag-fix) - 修复 Windows 上从 QQ 或微信拖入图片时的格式报错。
- [dsh-prompt-hub](https://github.com/encoyang/dsh-prompt-hub) - 在侧栏分类收藏提示词模板，填写变量后插入会话草稿。
- [natgurlain/dsh-prompt-improver](https://github.com/natgurlain/dsh-prompt-improver) - 结合当前对话与相关项目文件，在输入框中改写键入或口述的提示词。
- [dsh-agent-md](https://github.com/DDNdles/dsh-agent-md) - 在 DSH 设置中编辑工作区的 `AGENTS.md` 和 `CLAUDE.md` 指令文件。
- [dsh-output-style](https://github.com/DDNdles/dsh-output-style) - 通过系统指令和结构化卡片切换回答风格。
- [ADgirmy/dsh-chatlike](https://github.com/ADgirmy/dsh-chatlike) - 在同一 DSH 会话中编辑消息、重新生成回复并切换对话分支。

## UI, Themes & Interaction

- [online111111/whalechan-dsh-theme](https://github.com/online111111/whalechan-dsh-theme) - 面向 DeepSeek Harness Web GUI 的 Whale-chan 鲸鱼娘同人主题：海洋蓝视觉系统、骑鲸品牌标志、专属工具与权限护盾图标，页面内支持一键切换原生。

- [exoticknight/dsh-just-chat](https://github.com/exoticknight/dsh-just-chat) - 从首页或侧栏打开对话，优先复用同名工作区和已有的空白会话。
- [YEYEYEYESHIFU/dsh-split-screen](https://github.com/YEYEYEYESHIFU/dsh-split-screen) - 分屏工作区：多个会话并排聊天，面板观感与原生对话完全一致，支持 Alt+T 切换紧凑 TUI 输入模式与 Alt+Shift+方向键面板焦点快捷键，明暗主题适配。
- [fengb3/dsh-theme-macintosh](https://github.com/fengb3/dsh-theme-macintosh) - 经典麦金塔 System 7 像素风主题：桌面网点画布、Finder 侧栏、黑白按钮与弹窗，深浅色随官方外观切换。
- [dsh-view-manager](https://github.com/runcat-tommy/dsh-view-manager) - 管理 DeepSeek Harness Web GUI 会话页头的视图标签（对话/轨迹）：启停、隐藏、排序与重命名，支持中英文跟随界面语言，并带 npm 更新提醒。
- [sayho-pm/dsh-locale-pack](https://github.com/sayho-pm/dsh-locale-pack) - 为 DSH 桌面应用增加界面语言与翻译词典，未翻译的字符串回退为英文。
- [dsh-history-question-nav](https://github.com/TropicWiden/dsh-history-question-nav) - 右侧问题面板列出当前会话的用户提问，点击即可定位对应回答。
- [DSH Explore](https://github.com/beacon-ai-labs/dsh-explore) - 在对话中搜索互动作品，在 DSH 侧栏试玩，并为支持改编的作品起草带原作链接的提示词。
- [dsh-chat-timeline-plus](https://github.com/NIU-001-LIU/dsh-chat-timeline-plus) - 消息时间线导航轨：悬停即弹出问答预览卡（问题 + 回答摘要），支持面板钉住常驻、按天分组与重点书签。
- [dsh-scenery-background](https://github.com/soslowsnail/dsh-scenery-background) - 山海主题 Web UI 背景轮换插件：支持每日一图与循环轮播，内置 5 张离线 SVG 场景、可选 Unsplash 摄影图、毛玻璃面板和悬浮控制。
- [dsh-zh-commands](https://github.com/Semidia/dsh-zh-commands) - 中文斜杠命令增强：新增 /help /status /time /cwd /whoami /preset，并本地化斜杠菜单中的内置命令说明。
- [dsh-skin-studio](https://github.com/LeemanCheung/dsh-skin-studio) - 本地语义令牌主题编辑器，支持色板提取、WCAG 审计、预览和导出。
- [deepseek-harness-zh-tw](https://github.com/chiyulogg-commits/deepseek-harness-zh-tw) - DeepSeek Harness 繁体中文（台湾用语）语系扩展版：新增繁体中文界面选项，25 个 Web UI 套件全量台湾用语中文化。
- [dsh-spotlight](https://github.com/0xsline/dsh-spotlight) - DeepSeek Harness Web 的键盘优先命令面板。
- [dsh-sticky-disclosure](https://github.com/Han-1413141/dsh-sticky-disclosure) - 将滑出屏幕的 Think/工具/命令标签钉在 DSH Web 会话顶部，并支持一键收起所有展开区块与自定义快捷键。
- [dsh-better-model-selector](https://github.com/Khellendros97/dsh-better-model-selector) - 将输入框模型选择器拆成「可搜索 + 收藏」的下拉选单和「推理强度滑动条」两个独立控件，支持 Ctrl+P / Ctrl+T 快速切换。
- [dsh-catppuccin](https://github.com/zhijun-dai/Catppuccin-dsh-theme) - Catppuccin 主题插件：为 DSH Web 主题运行时提供 Latte / Frappé / Macchiato / Mocha 四套皮肤。
- [dsh-appearance](https://github.com/Semidia/dsh-appearance) - 统一外观协调插件：主题配色预设、界面字体、界面字号，以及按工作区设置的正文字号 / 行高 / 背景；协调层保证界面缩放不会连带放大聊天正文。
- [solarized-dsh-theme](https://github.com/zhijun-dai/Solarized-dsh-theme) - Solarized + Selenized 主题插件：向 DSH Web 主题运行时注册四套忠实色板。
- [arcana](https://github.com/GooodWei/arcana) - DeepSeek Harness 的悬浮命令甲板：把所有斜杠命令列成可执行按钮，悬停看介绍，按使用次数排序。
- [dsh-aigc-canvas](https://github.com/dsh-external/dsh-aigc-canvas) - AIGC 画布插件（cordis）。
- [pbr-render](https://github.com/dhb861832993-star/pbr-render) - 游戏美术 PBR 3D 模型预览：GLB/GLTF 带贴图纹理、环境光照、轨道控制，以及材质通道检查器（基础色/法线/粗糙度/金属度/AO/自发光/线框），通过 pbr3d 围栏与 pbr_render 工具使用。
- [dsh-deepcel](https://github.com/dsh-external/dsh-deepcel) - Deepcel 电子表格皮肤与独立分发仓库。
- [dsh-diff-viewer](https://github.com/dsh-external/dsh-diff-viewer) - PiUI 风格 Web diff 查看器，替换默认 diff 视图。
- [dsh-mobile](https://github.com/dsh-external/dsh-mobile) - 手机端插件（cordis + dsh.plugin.json）。
- [dsh-openpencil](https://github.com/dsh-external/dsh-openpencil) - OpenPencil 设计预览与编辑插件。
- [dsh-design-studio](https://github.com/Sal7one/DSH-Design-Studio) - Design Studio 标签页：将设计简报转化为 html/css/js 原型，实时预览、元素选取、设计代理对话与视觉审查、身份预设、zip 导出。
- [dsh-ultra-ui](https://github.com/dsh-external/dsh-ultra-ui) - ultra-ui 插件（cordis）。
- [dsh-view-modes](https://github.com/NigelYao/dsh-view-modes) - DSH Web 输出模式插件：提供详尽、普通和摘要视图，按语义分组工具调用与思考，并显示实时执行状态。
- [dsh-plugin-workshop](https://github.com/yyyyukari/dsh-plugin-workshop) - 创意工坊式 DSH 插件浏览器：搜索、热度/最新/近 7-90 天飙升榜、中文关键词映射、描述与 README 机翻、插件特征过滤、一键安装/更新/卸载，内置已安装插件管理。
- [dsh-web-review](https://github.com/CanglongCl/dsh-web-review) - 隔离网页预览，通过元素批注和可视化调整指导源码修改
- [dsh-markdown-preview](https://github.com/GitHubJiKe/dsh-markdown-preview) - 产物文件聊天内预览：点击产物 chip 在对话中渲染 Markdown（markdown-it + highlight.js）、图片或纯文本，系统应用打开仍一键可达
- [dsh-i18n](https://github.com/Semidia/dsh-i18n) - 工具结果中文化：拦截工具执行输出，将英文标记（[exit code]、[timed out]、[sandbox: ...] 等）翻译为中文，并提供设置开关。
- [dsh-settings-tuner](https://github.com/Semidia/dsh-settings-tuner) - 系统参数调整界面：分组设置页（超时、并行度、LLM 重试策略、模型参数、Web 搜索、权限与预设）；基于逐行 YAML 匹配的安全 profile 配置编辑，写后校验。
- [dsh-workspace-menu](https://github.com/0imzero/dsh-workspace-menu) - DSH 主页工作区/会话增强菜单：置顶、重命名、资源管理器打开、归档、分叉、复制、新窗口打开。
- [dsh-mobileweb-adapter](https://github.com/dsh-external/dsh-mobileweb-adapter) - 手机浏览器/PWA 移动版式 + 局域网 WebSocket 修复
- [dsh-split-panes](https://github.com/dsh-external/dsh-split-panes) - 分栏
- [dsh-skins](https://github.com/dsh-external/dsh-skins) - Web UI 皮肤
- [dsh-skin](https://github.com/KinGao294/dsh-skin) - Codex 风格换肤 + 自定义背景插件：内置多套 --dsw-alias-* 配色，支持透明度/模糊调节的半透明壁纸层。
- [dsh-chat-thumb](https://github.com/dsh-external/dsh-chat-thumb) - Chat 缩略图（cordis）
- [show-bash-command](https://github.com/dsh-external/show-bash-command) - 显示命令具体内容而非描述
- [turtle-ui](https://github.com/dsh-external/turtle-ui) - 官方 UI 插件参考实现
- [@zhaoolee/dsh-notes](https://github.com/zhaoolee/notes) - 将 DSH 对话导出为锤子便签风格 PNG，或在配置的账号工作区中新建和更新 Markdown 便签。
- [dsh-plugin-description](https://github.com/MysaDC/dsh-plugin-description) - 为 Web 设置插件列表页的每张插件卡片补上中英文功能说明，并提供 `pluginDescriptions` 服务供其他插件注册自己的说明。
- [dsh-plugin-list-plus](https://github.com/yibiner/dsh-plugin-list-plus) - Web 设置的插件列表增强：信任分级、可折叠分组与全面的插件详情。
- [dsh-builtin-toggles](https://github.com/Starfie1d1272/dsh-builtin-toggles) - DSH Web 官方内置插件的人类可读目录，提供状态解释与经过审核的安全 UI 开关。
- [dsh-plan-switch](https://github.com/a903067276-rgb/dsh-plan-switch) - 输入框一键进/出 Plan 模式（/plan 的快捷点击），常驻小按钮。
- [dsh-file-mentions](https://github.com/a903067276-rgb/dsh-file-mentions) - 回复中的可点击文件路径：Codex 风格内联打开、📂 文件管理器显示、回合末尾的文件提及 chip 列表。
- [dsh-plugin-colorscheme](https://github.com/Civitasv/dsh-plugin-colorscheme) - Web UI 配色方案插件：在设置里一键切换并持久化主题，内置 8 款开源预设，支持自定义主题。
- [dsh-plugin-setting-mcp](https://github.com/Ceelog/dsh-plugins/tree/main/src/plugins/dsh-plugin-setting-mcp) - 在 Web 设置面板中添加、编辑、删除、启用或停用 MCP 服务器，保存后热重载。
- [dsh-theme-plugin](https://github.com/BeiZi6/dsh-theme-plugin) - DSH Web GUI 主题工作室：5 套内置预设 + 完全可自定义的浅/深配色（强调色、背景、前景、UI 与代码字体、半透明侧栏、对比度），即时热切换并持久化到 localStorage。
- [dsh-plugin-smooth-stream](https://github.com/SpookySandwich/dsh-plugin-smooth-stream) - 给 DeepSeek Harness 加入更好的流式文字动画。
- [dsh-smooth-stream](https://github.com/Laplace-bit/dsh-smooth-stream) - 丝滑流式渲染：字跟着模型到达走、换行滑入、不闪，滚动归用户，尊重 prefers-reduced-motion。
- [dsh-whale-switch](https://github.com/bowen507/dsh-whale-switch) - 最小开关闭环：桌面快捷方式启动 dsh web + 右上角鲸鱼动画退出按钮（悬停升起、点击俯冲入水后优雅退出并关页）。
- [dsh-homepage-skin](https://github.com/yushi-xxh/dsh-homepage-skin) - 给 dsh web 铺上 DeepSeek Harness 首页同款背景：WebGL 流体光效、点线网格与数字鲸鱼，深浅双主题。
- [Open Sea Skin](https://github.com/d-dev0101/open-sea-skin) - 实时 WebGPU 海洋背景，左下角可调波浪、日光、玻璃不透明度与自动昼夜循环；已在 DSH Web 0.1.0-rc.6 实测。
- [dsh-plugin-help](https://github.com/Semidia/dsh-plugin-help) - 已安装插件操作说明汇总面板：右下角悬浮 📖 按钮，中文标题优先、默认全部展开 README、蓝色圆形序号徽标、每个插件一键更新（`dsh plugin update`，环回端点）。
- [dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel) - 官方 MCP 客户端（dsh-mcp-client）的管理控制台：/mcp 命令与设置页 MCP 页签提供服务器增删改（审批门 + 自动备份的 profile 写入）、走官方工具管线的工具试用台、健康诊断与连接状态。
- [dsh-premium-themes](https://github.com/xiaoyanzi191/dsh-premium-themes) - 8 套精选配色方案与自定义调色板导入（名称+方案+种子色推导完整 token 映射），设置页「调色板」行，热插拔安装。
- [dsh-session-pin](https://github.com/PerryLink/dsh-session-pin) - 把会话与工作区置顶到侧边栏顶部（每 pin 换色），另加导航组织器：boards、标签与保存视图、健康摘要与 /goto。
- [RevolutionLA/dsh-dream-skin](https://github.com/RevolutionLA/dsh-dream-skin) - DSH Web 一键换肤插件：8 套原创主题、背景壁纸（透明度/模糊/渐变/URL）、每用户强调色、主题包导入导出/分享链接、收藏与随机，纯原生 token 系统。
- [dsh-workspace-sort](https://github.com/Moonshile/moonshile-dsh-plugins) - 侧边栏工作区每日按最近活动排序一次，当天顺序稳定。
- [dsh-theme-manager](https://github.com/runcat-tommy/dsh-theme-manager) - DSH Web 两级主题管理器：先选文化 / 场景、国旗、开发者配色或强烈对比配色，再选具体风格（内置 58 套配色，含浅色 / 深色底版）。

- [weibaohui/dsh-settings-ui](https://github.com/weibaohui/dsh-settings-ui) - 设置界面自定义：调整原生设置窗口大小（全屏/预置/自定义宽高）、背景透明度与背景（主题/颜色/图片），悬浮球即开即调，存本机浏览器。
- [rex178178/dsh-turnbar](https://github.com/rex178178/dsh-turnbar) - DSH Web 的视频式回合导航：全览进度条（150+ 回合自动聚合为 ≤40 组）、悬停预览卡（首行内容/工具调用/文件改动/token 用量）、拖拽擦洗、⌘K 全会话搜索（含已加载窗口之外的历史）、⌘↑/⌘↓ 逐步跳转与 Esc 返回。
- [dsh-tool-indent](https://github.com/Asheep233/dsh-tool-indent) - 给会话里所有 Tool 调用加缩进，并附一页设置调整 Tool/思考摘要的缩进、灰度与行间距。
- [qiweiii/dsh-brand-studio](https://github.com/qiweiii/dsh-brand-studio) - DSH 品牌配置面板：修改品牌名称与徽章、选择本地 logo 与字标图片并调整大小和圆角、实时预览、可选自定义页面标题、一键恢复官方外观。
- [dsh-ui-hub](https://github.com/Han-1413141/dsh-ui-hub) - 搜索、显示、隐藏、移动、缩放和排布 DSH Desktop 与 Web 中的插件控件，支持布局备份、恢复与撤销。
- [zhao-guang-ai/dsh-quote-annotate-pro](https://github.com/zhao-guang-ai/dsh-quote-annotate-pro) - 划词批注与引用锚点：支持跳回原文、在发送的引用中标明轮次与角色，并将锚点保存到 localStorage；默认启用向 localhost 发送诊断请求。
- [dsh-skill-mini-manager](https://github.com/runcat-tommy/dsh-skill-mini-manager) - DSH Web 设置中的极简 skill 管理器：列出已安装技能的简介、来源与磁盘占用，将符合移除条件的文件型技能移入可恢复的回收站，并保护内置和系统技能。
- [dsh-better-left-sidebar](https://github.com/exoticknight/dsh-better-left-sidebar) - 将侧栏导航与会话列表分区显示，提供时钟和余额等小组件。

- [01men/DeptAI-UI-DSH](https://github.com/01men/DeptAI-UI-DSH) - AI 代理与人类的协作前台：部门看板、工单、审批与行业计算都在 DSH 会话与面板里完成，代理在对话里干活，人在面板里负责；通过既有契约调用 01men/ybkkasi 治理底座，不重复实现治理。
- [dsh-mindmap-live](https://github.com/SSShooter/dsh-mindmap-live) - DSH Web 实时双向思维导图：Agent 与用户共编同一棵树，改动即时互相同步，支持停靠分屏与全屏两种视图。
- [gifts1912/markdown-mindmap-inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap) - 在 DSH 侧栏以思维导图编辑本地 Markdown 并写回原文件。插件闭源，个人文件可免费打开 5 次，之后需开通 Pro。

- [LUgABeEEE/dsh-sidebar-density](https://github.com/LUgABeEEE/dsh-sidebar-density) - 轻量级侧栏 UI：五个折叠开关、三档密度预设与三档宽度预设，入口收在底部一行与设置分区；无依赖、无后台服务。
- [westtrade/dsh-excalidraw](https://github.com/westtrade/deepseek-harness-plugins/tree/main/dsh-excalidraw) - 每个对话一块 Excalidraw 画板（右侧栏），共用一套模板库，并提供 excalidraw_read/excalidraw_write 工具，让智能体在同一块画板上读写。
- [weibaohui/dsh-sidebar-tidy](https://github.com/weibaohui/dsh-sidebar-tidy) - 侧栏收纳：把「新会话」下方被各插件塞满的入口行——全局面板行、插件入口行（自家/第三方一律识别）、底部入口——统统收进一个菜单按钮，点开二级菜单原样触发各入口；想常驻的加名称白名单即可，侧栏折叠成窄轨时按钮自动变纯图标。

- [Ragnoryok1/dsh-client-locale-ru](https://github.com/Ragnoryok1/dsh-client-locale-ru) - 为 Web 界面提供俄语（ru）语言包：584 个 namespace、67,724 条字符串，含 520 个第三方插件词典，以及俄语复数形式与排版。
- [jjoni12/dsh-locale-ko](https://github.com/jjoni12/dsh-locale-ko) - 韩语界面语言包，通过官方语言包 API 在 设置 → 通用 → 语言 中添加韩语（한국어）。
- [xingzhen199186/dsh-entry-drawer](https://github.com/xingzhen199186/dsh-entry-drawer) - 将侧栏快捷入口折叠到首行，给会话历史留出更多空间。
- [AD199-gif/dsh-nav-tidy](https://github.com/AD199-gif/dsh-nav-tidy) - 隐藏选定的侧栏入口，同时保留对应插件的运行状态。
- [modusensus/dsh-artifacts](https://github.com/modusensus/dsh-artifacts) - 在侧栏汇集会话中的文件、图片、视频和链接，支持搜索和去重。
- [Rearpoem/dsh-link-start](https://github.com/Rearpoem/dsh-link-start) - 在启动动画中显示 DSH 实时状态，支持跳过和减少动态效果。
- [huanlin-labs/dsh-skill-cockpit](https://github.com/huanlin-labs/dsh-skill-cockpit) - 将技能分组为预设，分别设置用户与模型可见范围并统计调用次数。
- [dsh-rightbar-quicknav](https://github.com/zuoyunlai/dsh-rightbar-quicknav) - 添加可折叠的图标栏，快速切换右侧面板。
- [dsh-theme-palette](https://github.com/zuoyunlai/dsh-theme-palette) - 通过预设和自定义配色调整 DSH 的明暗主题。
- [SamuelChung2010/dsh-better-chat](https://github.com/SamuelChung2010/dsh-better-chat) - 提供可切换到智能体模式的聊天界面，支持跨平台迁移记忆。
- [manyuemeiquqi/dsh-gta6](https://github.com/manyuemeiquqi/dsh-gta6) - 提供 Vice City 主题，用通缉星级显示智能体运行状态。
- [Howell5/dsh-little-widgets](https://github.com/Howell5/dsh-little-widgets) - 将中栏变为可拖动的数据卡片看板，每张卡片由独立会话驱动。
- [afspero/CanvasMind](https://github.com/afspero/CanvasMind) - 将项目画布、Excalidraw 白板和组件编辑器整合到同一工作区，数据以 JSON 格式保存在本地。
- [byteuser1977/ColaMD-themes](https://github.com/byteuser1977/ColaMD-themes) - 为 Markdown 预览切换主题，将文档和幻灯片导出为 PDF、Word 或 PowerPoint。
- [Sonnet360/dsh-market-ru](https://github.com/Sonnet360/dsh-market-ru) - 为 DSH 插件市场界面、分类和已安装插件的描述提供俄语本地化。
- [dsh-sidebar-fold](https://github.com/Yyhy110421/dsh-sidebar-fold) - 一键收起或展开工作区上方的侧栏入口组，并在 localStorage 中保存状态。
- [dsh-split-workspace](https://github.com/mhlywxl/dsh-split-workspace) - 用可调整大小的分栏、网格或浮窗同时显示多个会话。
- [xiaonerner0821/dsh-hanmo](https://github.com/xiaonerner0821/dsh-hanmo) - 自定义网页端主题、侧栏样式和字体，提供带编辑器的文件预览标签页。
- [xiaonerner0821/dsh-toolcast](https://github.com/xiaonerner0821/dsh-toolcast) - 在输入框上方按操作类型展示最近的工具调用或上下文更新。
- [dsh-client-ui-show-widget](https://github.com/fatedawn/dsh-client-ui-show-widget) - 通过 `show_widget` 工具在对话卡片里渲染 HTML 和 SVG 组件，支持 Mermaid 与 KaTeX。
- [dsh-client-ui-showcase](https://github.com/fatedawn/dsh-client-ui-showcase) - 将代码块渲染为图表、公式和预览，支持折叠推理过程与工具输出。
- [dsh-sidebar-chat](https://github.com/DDNdles/dsh-sidebar-chat) - 在主会话旁打开另一段对话或子智能体会话。
- [dsh-side-question](https://github.com/DDNdles/dsh-side-question) - 在侧栏针对选中文字提问，保留主会话的进度。
- [dsh-followups](https://github.com/DDNdles/dsh-followups) - 每次回复后根据对话内容推荐后续问题。
- [hccccc01333/dsh-decision](https://github.com/hccccc01333/dsh-decision) - 把回复中的隐含假设整理成决策卡片，列出原文依据和备选方案。
- [ME262SSER/dsh-lucid-studio](https://github.com/ME262SSER/dsh-lucid-studio) - 为 DSH Desktop 添加图片和视频壁纸，并显示上下文占用、Token 用量和费用。
- [no-Lord/dsh-update-changelog](https://github.com/no-Lord/dsh-update-changelog) - 在 DSH Desktop 更新按钮处查看 GitHub 发布说明，可切换中英文。
- [DanMo661/dsh-visor](https://github.com/DanMo661/dsh-visor) - 实时显示生成速度、费用和上下文占用，支持保存和运行多智能体工作流。

## Dashboards & Session UX
- [dsh-auto-session-grouper](https://github.com/raccoon0v0/dsh-auto-session-grouper) - 按主题将新会话和未分组的历史会话归入 dsh-session-grove 分组，保留手动调整。
- [dsh-delete-session](https://github.com/qiaozheng9/dsh-delete-session) - 面向 Windows 桌面版 DSH 0.2.2-rc.1，永久删除会话及其子智能体会话，支持确认和中断重试。
- [dsh-workspace-mover](https://github.com/PianoPrince/dsh-workspace-mover) - 跨工作区真原位迁移会话：拖拽迁移、批量/分组合并、孤儿救援面板、工作区搬家向导、可还原回收站、字节级备份与逐步回滚加迁移后校验，并提供 dsh-tools Agent 工具（npm: dsh-workspace-mover）。

- [SunshineR04/dsh-session-manager](https://github.com/SunshineR04/dsh-session-manager) - 从设置页与会话菜单恢复归档会话或永久删除会话文件。删除不留备份；界面要求确认，Agent 工具要求显式确认参数，默认拒绝删除运行中的会话。
- [zoahdev/dsh-timesheet](https://github.com/zoahdev/dsh-timesheet) - 从会话日志做基于 turn 的时间跟踪：按天/项目/供应商/来源汇总、工具调用数、失败率与 TTFT（CLI + `timesheet` 工具）。
- [zoahdev/dsh-replay](https://github.com/zoahdev/dsh-replay) - 时间旅行调试器：从 `session.jsonl.zstd` 回放、可视化并 diff 会话完整轨迹（零依赖，Node ≥ 22.19）。
- [dsh-session-deck](https://github.com/yiliang114/dsh-session-deck) - 为 DSH 0.2.1-rc.2 侧边栏添加 Activity（活动）与 Favorites（收藏）视图：跨工作区查看运行中、等待回复和未读会话，收藏复用原生置顶会话。
- [dsh-session-cluster](https://github.com/dsh-external/dsh-session-cluster) - 会话聚类
- [session-chatlog](https://github.com/dsh-external/session-chatlog) - 会话聊天记录
- [dsh-session-archive](https://github.com/lbh1nb/dsh-plugins/tree/main/packages/dsh-session-archive) - 设置页查看归档会话并两步确认永久删除死会话（运行中会话锁定）。
- [dsh-session-backup](https://github.com/overspread/dsh-session-backup) - Web GUI 删除会话前自动备份到 `~/.dsh/backups/sessions/<id>/<时间戳>-<标题>/`；会话列表多选后可批量备份、批量删除；备份一键恢复并自动重新挂回原工作区，重新出现在侧边栏（npm: dsh-session-backup）。
- [dsh-plugin-no-workspace](https://github.com/SpookySandwich/dsh-plugin-no-workspace) - 独立的无工作区会话，支持无损解绑并直接显示为侧边栏一级项，不替换 DSH 原生工作区界面（npm 包：dsh-plugin-no-workspace）。
- [dsh-office](https://github.com/dsh-external/dsh-office) - Office 文件读写 bundle：模型读写 Office 文件，docx/pdf 预览
- [dsh-token-pet](https://github.com/pk7j7sqryy-ops/dsh-token-pet) - 会话头部卡通用量小部件：实时上下文占用、会话累计与构成，附日期周几、天气、3 天预报与极端天气预警，跟随主题色。
- [dsh-token-usage](https://github.com/jiamuAi/dsh-token-usage) - Codex 风格 Token 用量面板：全实例累计/单会话峰值 Token、最长聊天时长与连续天数、每日/每周/累计活动热力图，以及插件/Skill Top5。
- [dsh-office](https://github.com/Fayelin12/dsh-office) - DeepSeek Harness（DSH）办公室工作区/会话仪表盘：悬浮 6 列精灵面板可视化工作区、会话、token 用量与子代理——另含 Agent Mail、飞书消息流、会议日程、会议纪要与办公日志页签。
- [dsh-deepseek-quota](https://github.com/yingjunnan/dsh-deepseek-quota) - DSH Web 页面右下角悬浮卡片展示 DeepSeek API 余额（自动刷新 + 手动刷新）。
- [dsh-pin-recall](https://github.com/kerwin2046/dsh-pin-recall) - 在 Web 助手消息操作条钉住回复，再通过 `/pin` `/recall` 召回进下一轮模型上下文（可一键唤醒）。
- [dsh-turn-navigator](https://github.com/dsh-external/dsh-turn-navigator) - DSH Web turn 导航插件。
- [dsh-fork-graph](https://github.com/chouyong/dsh-fork-graph) - 会话标题栏内联的 Git 风格 fork 血缘图：用彩色轨道与分叉曲线显示会话从何处分支，并可点击跳转。
- [dsh-session-tree](https://github.com/ZhengQingJing/dsh-session-tree) - DSH Web 的只读会话谱系标签页：以有界树展示当前根会话、分支与子代理家族，并可点击节点跳转。
- [chouyong/dsh-branch-review](https://github.com/chouyong/dsh-branch-review) - 为相关 DSH 会话分支记录人工决策：保留、淘汰或待跟进，并保存理由、标签与外部链接。
- [dsh-fork-diff](https://github.com/chouyong/dsh-fork-diff) - DSH Web 的只读父分支与兄弟分支比较：展示消息与工具差异、用量与耗时摘要，支持筛选和打开对应会话。
- [dsh-usage](https://github.com/Huasecc/dsh-usage) - DeepSeek 账户全量用量与余额面板（走平台官方接口 api/v0/usage/by_api_key）：缓存命中/未命中/输出 Token、费用、24h–90d 范围切换、平台令牌持久化，以及模型可调用的 `deepseek_usage_query` 工具。
- [dsh-usage-panel](https://github.com/AlfredChaos/dsh-usage-panel) - 设置页 Token 用量统计：累计 KPI 与侧边栏可见会话列表同口径、半年活跃热力图、按模型堆叠的每日柱状图、模型环形图、Top 会话与 JSON/CSV 导出；投影增量聚合会话日志，fork/seed 历史去重，只读不写回。
- [dsh-what-changed](https://github.com/sjh9714/dsh-what-changed) - 会话顶栏的整会话改动审阅。列出本次会话 Agent 写过的每个文件与逐处改动，被权限拒绝的写入单独计数不算改动，数据来自 session projection 而非磁盘日志。
- [dsh-token-usage-dashboard](https://github.com/solstice621/dsh-token-usage-dashboard) - Codex 风格 Token 用量仪表盘：5 张统计卡、GitHub 风格活动热力图（每日/每周视图）、洞察与模型排名；快照持久化 + 增量同步，删除会话后统计保留。
- [dsh-web-billing](https://github.com/bpc-oss/dsh-web-billing) - DSH Web 人民币/美元 token 计费插件：官方政策自动计价（含峰谷时段）、逐条消息费用账本、账号余额、按界面语言切换币种。
- [dsh-balance-meter](https://github.com/Ghost011118/dsh-balance-meter) - DeepSeek 账户余额与当前会话成本显示在 DSH Web 编辑器 dock 中（自动获取官方价格，支持峰时/非峰时计价）。
- [dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter) - 会话与当日 API 费用统计、预算图框（已用%）、官方余额、历史看板，支持峰谷计价与官方价格一键同步。
- [TokenLedger](https://github.com/zh667/TokenLedger) - 按中转站点、项目和模型统计本地 DSH Token 用量，并显示账户余额与订阅额度周期。
- [dsh-plugin-usage-meter](https://github.com/fancr-code/dsh-plugin-usage-meter) - API 用量/费用/余额仪表：输入框下方按钮式用量条（峰/谷时段标签、实时计价），当日/近 7 天按模型堆叠柱状图、模型分布、预算提醒与跨会话账本。
- [dsh-usage-chart](https://github.com/Max-Samson/dsh-usage-chart) - DSH Web 用量仪表盘：实时 Token 用量、费用估算、逐轮图表、上下文与压缩诊断及 DeepSeek API 余额；跟随应用主题和中英文语言设置。
- [dsh-budget](https://github.com/PerryLink/dsh-budget) - DeepSeek Harness 成本治理：按模型/会话/天聚合 token 与费用计量，会话/日/月预算上限 + 阈值告警与超限 alert/block/degrade 策略，碳足迹估算、分模型延迟基准、Settings 预算页与 /budget 命令。
- [Phant0Meow/dsh-meow-cachebilling](https://github.com/Phant0Meow/dsh-meow-cachebilling) - 点开输入框旁的上下文圆环即见本轮账单：缓存命中/未命中/输出各花多少钱（¥），官方峰谷价与模型分价自动判定；非 DeepSeek 官方路由不显示。
- [dsh-cost-meter](https://github.com/Sttrevens/dsh-cost-meter) - Web UI 美元成本徽标：头部显示会话总成本、每条回复结尾显示该轮成本，悬停看分项（token 用量 × 可配置价格表）。
- [dsh-linked-folders](https://github.com/Sttrevens/dsh-linked-folders) - 多文件夹工作区：全局链接文件夹列表 + 会话内临时挂载（link_folder/unlink_folder），侧边栏管理。
- [dsh-plugin-cost](https://github.com/yweilai77-dev/dsh-plugin-cost) - DSH Web 聊天框底部的会话费用估算：token 四桶 × 可配置价格表，一键刷新官方价格（估算非账单）。
- [dsh-balance-tide](https://github.com/huanyuLv/dsh-balance-tide) - 输入框下方显示 DeepSeek 账户余额与本会话花费，余额前带峰/谷价格徽章（北京时间）与距切换倒计时，悬停查看两档单价明细与使用建议。
- [dsh-spend](https://github.com/nonewind/dsh-spend) - DSH Web 用量与预计费用统计：右下角悬浮窗，按模型/按天/按会话多维聚合，内置供应商知识库自动识别计费计划。
- [dsh-worktime-board](https://github.com/spacexun2/dsh-worktime-board) - 牛马修仙看板：右下角浮动看板，日/周/月三档统计 + 多维热力 + 线程出勤甘特 + 学年年历，agent 工时按十二境界（炼气→宇宙洪荒）修仙值计分。
- [dsh-live-stats](https://github.com/dsh-external/dsh-live-stats) - 实时 token 估算与生成 TPS
- [dsh-tps](https://github.com/dsh-external/dsh-tps) - TPS 仪表
- [DSH-better-sidebar](https://github.com/dsh-external/DSH-better-sidebar) - 侧边栏：文件渲染/终端/Git/子代理/自定义 API
- [dsh-web-panel](https://github.com/dsh-external/dsh-web-panel) - 内嵌终端 dock + Git Review + 文件视图
- [dsh-tmux-cc](https://github.com/adrianleb/dsh-tmux-cc) - 为 DSH Web 提供持久的 tmux 控制模式驾驶舱，在停靠栏中镜像原生窗格。
- [dsh-subagent-tree](https://github.com/dsh-external/dsh-subagent-tree) - 子代理树可视化
- [dsh-web-workflow-visualizer](https://github.com/dsh-external/dsh-web-workflow-visualizer) - workflow 可视化
- [weibaohui/dsh-flow](https://github.com/weibaohui/dsh-flow) - 执行流程图标签页：把当前会话画成上下文/用户/助手/工具四泳道流程图，审批为菱形节点，子代理发散-收敛扇形可双击下钻，另有紧凑列表视图；经 SSE 随会话执行实时生长。
- [dsh-ui-progress](https://github.com/dsh-external/dsh-ui-progress) - 进度
- [dsh-milestone](https://github.com/SnowCrescenter-tech/dsh-milestone) - 右侧圆点时间轴导航栏，快速跳转到任意用户消息。
- [dsh-turn-index](https://github.com/Simon314620/dsh-turn-index) - 轮次索引侧边栏：每条索引对应一轮用户提问，点击跳转并闪烁高亮，滚动时自动高亮当前轮次。
- [dsh-outline](https://github.com/urzeye/dsh-outline) - DSH Web 会话页实时大纲面板：用户问题 + Markdown 标题（1~6 级）大纲树，流式生成实时更新，点击节点定位高亮，支持展开层级调节、搜索与会话级收藏。
- [dsh-conversation-anchors](https://github.com/biggerboy/dsh-conversation-anchors) - 侧边栏会话锚点导航：每个对话节点（用户 / 助手 / 工具 / 命令）一条锚点，带角色徽标与摘要，点击平滑滚动定位到对应消息；随会话实时刷新。
- [dsh-web-attention-badge](https://github.com/Luaphes/dsh-web-attention-badge) - 关注提醒：会话等待输入或后台完成未打开时，左上角角标、标签页标题 (N) 计数与鲸鱼 favicon 换色三处联动。
- [dsh-sidebar-mode](https://github.com/Meredith2328/dsh-sidebar-mode) - 嵌在「新会话」按钮里的预设模式徽章：点击即可切换下一个新会话的默认预设（长名自动省略号截断，「新会话」文字始终完整）。
- [dsh-hud](https://github.com/a903067276-rgb/dsh-hud) - HUD 状态面板：Git 状态、MCP 服务器、技能列表、模型与 token 用量，悬浮侧栏一览无余。
- [dsh-auto-continue](https://github.com/HsiangNianian/dsh-auto-continue) - DSH Web 请求中断自动续跑：网络/超时/宿主崩溃等非人为失败后自动发送「继续」，支持错误分类、自适应退避、模板化继续文本与浏览器通知；全部参数可在插件设置卡片中调整。
- [Chu-m/dsh-chat-continue](https://github.com/Chu-m/dsh-chat-continue) - 失败 API 请求自动重试，按可配置的 HTTP 状态码和错误码规则保持 DSH 对话连续。
- [qwert702/dsh-continue-on-limit](https://github.com/qwert702/dsh-continue-on-limit) — 本地小模型输出上限自动继续插件：双源检测已达到输出 token 上限提示（turn-max-tokens 节点 + provider 响应），maxConsecutive（默认 3）防死循环，完全无 UI。
- [dsh-trajectory-debug](https://github.com/devmom/dsh-trajectory-debug) - DeepSeek Harness 轨迹瀑布流、确定性回放、断点、改参重跑、分叉对比与性能分析。
- [dsh-netcafe](https://github.com/mario03690/dsh-netcafe) - 托管式成果工具包（一行配置接入 MCP）：md→docx/pptx/pdf、带代码内算术校验的表格、从中国大陆真实网络出口做的可达性测试、农历日历/节假日；免费匿名额度，按调用计费报告。
- [dsh-opencodego-usage](https://github.com/BeiZi6/dsh-opencodego-usage) - OpenCodeGo 剩余额度监视器：输入框右下角呼吸指示灯（按剩余额度绿/黄/红），液态玻璃面板显示滚动/周/月用量窗口与重置时间，每 30 秒自动刷新；API Key 自动读取 DSH 凭据。
- [penguin-oo/dsh-quota-hub](https://github.com/penguin-oo/dsh-quota-hub) - 统一实时额度仪表盘：一个可折叠玻璃面板聚合 OpenCodeGo 窗口、DeepSeek 余额、OpenRouter 额度、SiliconFlow 与 Moonshot 余额——自动识别 DSH 凭据，主机侧抓取（密钥不到达浏览器），可通过 ~/.dsh/dsh-quota-hub.json 自定义提供商。
- [dsh-trajectory-reader](https://github.com/flyingtimes/dsh-trajectory-reader) - 轨迹解读标签页：按用户轮次逐轮解读助手做了什么（需求/思路/执行/结果，规则引擎 + 可选 LLM 叙述），涉及文件、命令与错误一目了然，用户消息原样保留。
- [dsh-session-manager](https://github.com/Semidia/dsh-session-manager) - 侧边栏会话行右键菜单：置顶、重命名、归档、在新聊天中继续、标记未读、复制工作目录/标题/ID/深度链接、在资源管理器中打开、在新窗口中打开。
- [dsh-session-handoff](https://github.com/WeiYe6/dsh-session-handoff) - 长会话交接：/handoff 用 LLM 总结当前会话，在同一工作区创建带 agent 的干净新会话并注入交接文档，自动打开继续，原会话保持不变。
- [dsh-cost-crystal](https://github.com/xxvk/dsh-cost-crystal) - DSH Web UI 成本水晶球：余额卡片、实时 tok/s 速率、波峰/低峰计费倒计时、近 24h 消耗，以及 🔮 下一条消息消耗预测，全部时区感知。
- [dsh-session-repair-ui](https://github.com/Semidia/dsh-session-repair-ui) - 会话头部的修复按钮：检测并修复工具调用 ID 对不上、空 call ID、禁用插件产生的未知事件、损坏的 zstd 尾部和缺失的末帧换行，写入前自动备份。
- [plugin-team-board](https://github.com/whyihaveyou/dsh-suite/tree/main/packages/plugins/plugin-team-board) - 多 agent 共享任务板（创建/认领/流转/查询），状态物化为 Cordis 协作用键。
- [zoahdev/dsh-code](https://github.com/zoahdev/dsh-code) - VS Code 扩展：从命令或面板运行 DeepSeek Harness 一次性任务（dsh --profile headless）。
- [dsh-event-auditor](https://github.com/qing3a/dsh-event-auditor) - 事件流审计面板：观察事件类型/分发模式/计数/最近事件，帮助插件作者理解 harness 内部
- [dsh-session-explorer](https://github.com/Zn-Dk/dsh-session-explorer) - DSH 会话消息级全文检索浏览器：FTS5 trigram 索引按消息检索（用户/助手/系统注入/工具，可按类型筛选），fork/续接会话结果自动去重，只读上下文预览自动滚动定位并一键跳转真实会话，增量/全量重建索引与健康检查，界面中英双语跟随 Host locale。
- [dsh-whale-meter](https://github.com/Shiye-10Pages/dsh-whale-meter) - 用量段位（🐟→🐳）与可分享战绩卡，分位本地估算；6 家厂商 46 个模型精准计价，含国内按输入长度分档；回填安装前的会话；8·17 调价前后新旧价对比。
- [dsh-bill](https://github.com/Jannchie/dsh-bill) - 费用统计：每轮成本行，把花费归因到工具输出 / 模型输出 / 系统提示词 / 终端命令，预算与月度预测；按 models.dev + OpenRouter（8000+ 模型）逐次调用定价，历史不重算。
- [dsh-history](https://github.com/chenproton/dsh-history) - 会话历史消息查看：列出当前会话全部你发送的消息，支持最新在前排序、文本过滤、一键复制，点击可跳转定位（目标未加载时自动加载更早历史）。
- [JohnXu22786/session-titler](https://github.com/JohnXu22786/session-titler) - 双阶段会话标题生成：忙碌时即时关键词标题，空闲时用经济模型精修。
- [dsh-billing-tui](https://github.com/Ethanz11-creat/dsh-billing-tui) - 实时 token 计费，按 DeepSeek 官方峰谷定价：TUI 状态行实时显示费用，/billing 打印鲸鱼 ASCII 账单小票。

- [woosh2010/dsh-usage-dashboard](https://github.com/woosh2010/dsh-usage-dashboard) - 峰谷计费坞 + 用量分析仪表盘：token/成本/模型统计、成本趋势与 Token 结构图表、最近 20 轮明细，支持时间/会话/模型全局筛选与账户余额。
- [runcat-tommy/dsh-panda-calendar](https://github.com/runcat-tommy/dsh-panda-calendar) - 熊猫日历会话视图标签页：公历/农历、干支、生肖、节气、传统与外国节日、中国法定节假日（含调休）、多城市天气、时间戳转换（秒/毫秒 ↔ 年月日时分秒，可选时区）与内置离线的「历史上的今天」；免费数据源，无需 API Key。
- [dsh-session-enhance](https://github.com/Tinger-X/dsh-session-enhance) - DSH Web 会话管理增强插件：归档管理 / 真实物理删除（墓碑防复活）/ 跨工作区拖拽搬移 / 对话通知 / 复制会话 ID / 一键同步记录。
- [dsh-capability-panel](https://github.com/pure-craft/dsh-capability-panel) - 看清 agent 此刻真正能触达哪些技能与工具——真实的在上下文状态（已加载/已截断/已挤出），并按会话开关。
- [wjingshan/dsh-cost-gauge](https://github.com/wjingshan/dsh-cost-gauge) - DSH Web 界面的峰谷计费浮动表盘：按官方费率换算本会话花费与账户余额，支持低余额报警、拖拽缩放与最小化状态灯。
- [weibaohui/dsh-dashboard](https://github.com/weibaohui/dsh-dashboard) - 使用量仪表盘：离线扫描会话日志，统计每日/每周/每月 token、估算费用、模型/工具/技能/命令榜、输出速度、工作时段与质量指标；gridstack+ECharts 卡片可拖拽编排，支持自定义公式与 AI 编排（提示词往返导入）。
- [olimc2016/dsh-token-meter-panel](https://github.com/olimc2016/dsh-token-meter-panel) - 侧边栏 Token 用量与花费面板：今日消费、预算进度、7/30 天趋势、成本构成、缓存命中节省与按会话拆分。
- [weibaohui/dsh-favorites](https://github.com/weibaohui/dsh-favorites) - 会话收藏夹：把任意会话收藏进浏览器收藏夹式的管理面板——左侧会话行一键收藏/星标，主面板支持文件夹分门别类、备注、自定义显示名、一键继续会话、Fork 新会话、会话基本统计，外加一张清晰展示会话派生关系的 fork 关系图。
- [dsh-maze](https://github.com/lamost423/dsh-maze) - 执行迷宫：把一场会话的主干路径、折返与失败支路画在同一根时间轴上，配逐步数据轨道（工具、Token、上下文压力）、确定性分析（结果与证据、行为信号）与多会话对比。
- [dsh-community-bench](https://github.com/PerryLink/dsh-community-bench) - 增加社区基准标签页，读取公开的、按任务条件计算的 registry，展示所有人看到的同一分数；不在本地计算分数。
- [westtrade/dsh-project-cost](https://github.com/westtrade/deepseek-harness-plugins/tree/main/dsh-project-cost) - 项目花费统计：按会话 token 用量和 routerai.ru 公开模型价格计算每个工作区目录的支出，带工作区徽标与费用面板。
- [answertsundere/dsh-canvas-plugin](https://github.com/answertsundere/dsh-canvas-plugin) - 会话分支画布：全幅血缘图、任意消息分叉、并行分支实时流式、确定性对比，以及每会话的 Agent 实况蛛网视图。
- [gabrielbav/dsh-workspace#dsh-plugin-session-delete](https://github.com/gabrielbav/dsh-workspace/tree/main/Plugins/dsh-plugin-session-delete) - 为 DSH 会话和工作区添加永久删除功能。
- [khglobal/dsh-universe](https://github.com/khglobal/dsh-universe) - 将不同工作区的会话、智能体和定时任务实时显示为像素城市。
- [YunongDai2005/dsh-thetwo](https://github.com/YunongDai2005/dsh-thetwo) - 在配对的局域网电脑间同步会话与附件，任务转交前需用户确认。
- [dsh-iTab](https://github.com/super-new13/dsh-iTab) - 为网页客户端添加浏览器式会话标签，支持拖动排序和恢复已关闭的标签。
- [SSHOOTING/dsh-event-fix](https://github.com/SSHOOTING/dsh-event-fix) - 按会话步骤统计失败调用、重试与重复操作。
- [benz-ai-x/dsh-research-graph](https://github.com/benz-ai-x/dsh-research-graph) - 在画布上展示工作区会话关系，支持从已完成的回合创建对话分支。
- [dsh-superagent-fleet](https://github.com/geyonder/dsh-superagent-fleet) - 按任务选择工作区，支持跨项目委派只读任务，并通过 Markdown 在工具间共享记忆。
- [dsh-session-delete-lite](https://github.com/GTilor/dsh-session-delete) - 在侧栏提供永久删除功能，清除本地会话及其关联缓存与工具输出。
- [pmmxd/dsh-session-create](https://github.com/pmmxd/dsh-session-create) - 在指定工作区创建会话，可同时提交首条消息。
- [a903067276-rgb/dsh-auto-archive](https://github.com/a903067276-rgb/dsh-auto-archive) - 按工作区、时间、体积和标题规则定时归档会话，支持预览和排除列表。
- [chenlaoer288/dsh-intent-tree](https://github.com/chenlaoer288/dsh-intent-tree) - 用横向或纵向树状图展示长会话的主要目标与分支。
- [zuoyunlai/dsh-daylens](https://github.com/zuoyunlai/dsh-daylens) - 在 Windows 本地记录前台窗口使用情况，生成每日统计、可选的 AI 日报与提醒。
- [xiaonerner0821/dsh-multi-session](https://github.com/xiaonerner0821/dsh-multi-session) - 将网页端和桌面端会话标签按工作区分组，支持拖动排序和查看最近关闭的标签。
- [DDNdles/dsh-usage](https://github.com/DDNdles/dsh-usage) - 在侧栏显示词元用量、供应商定价、生成速度和首个词元延迟。
- [dsh-turn-rail](https://github.com/DDNdles/dsh-turn-rail) - 在导航栏按天分组显示对话回合，便于在长会话中跳转。
- [dsh-active-top](https://github.com/DDNdles/dsh-active-top) - 将运行中的会话及其所属项目置于侧栏顶部。
- [dsh-archive-manager](https://github.com/DDNdles/dsh-archive-manager) - 按项目检索归档对话并恢复选定的会话。
- [dsh-title-checkpoint](https://github.com/CyclicRedundancyCHK/dsh-reliability) - 在 DSH Web 0.3.0-rc.4 中修改会话标题后保存会话列表缓存。
- [ds-bot-token-usage](https://github.com/cyhano/ds-bot-token-usage) - 为 DSH Web 建立本地 Token 用量账本，可按模型、会话和时间段查看明细。

## IDE & Clients

- [Minke](https://github.com/lencx/Minke) - 基于 DeepSeek Harness 的桌面 Agent 工作区，支持 macOS、Windows 和 Linux，提供人机共享浏览器控制、集成文件与终端、远程访问和本地模型管理。
- [PaperMachine](https://github.com/SuperJJ007/papermachine) - 基于 DeepSeek Harness 的桌面数据分析应用，在本机运行 Python 和 R，支持检查执行步骤及追溯图表和表格的来源。
- [Blue](https://github.com/dsh-blue/blue) - DeepSeek Harness 交互式 TUI 插件：基于 Cordis bundle 的 pi-tui 渲染器，支持流式转录、工具调用卡片、审批浮层、会话管理与主题。
- [DeepSeekGUI](https://github.com/See-Sol-Lab/DeepSeekGUI) - Windows 桌面工作台，内置 DSH 运行时，设置与会话保存在应用本地目录；提供变更、Git、Worktrees 与记忆视图、需审批的 Git/PR 工具，以及全局和项目记忆。另有实验性 Linux AppImage。
- [dsh-cc-tui](https://github.com/dsh-external/dsh-cc-tui) - Claude Code 风格全屏 TUI（流式展开/双击 Esc 回滚）
- [dsh-grok-tui](https://github.com/chen-001/dsh-grok-tui) - grok-build TUI
- [dsh-pi-tui](https://github.com/lqhl/dsh-pi-tui) - 基于 pi-tui 的 DeepSeek Harness 终端前端：流式 Markdown、thinking 折叠、工具卡片、slash 命令、审批/提问交互与 Web 会话共享
- [Martty](https://github.com/openma-ai/Martty) - 面向 DeepSeek Harness 的 Rust/ratatui Agent TUI，支持流式工具调用、子代理、持久会话和可扩展的 Cordis 客户端界面
- [dsh-terminal](https://github.com/geebos/dsh-terminal) - 会话内嵌可折叠交互式终端：多标签存活 shell、自动重连、一键快捷命令，界面支持中英文并跟随主题
- [lk251066/dsh-tui-pro](https://github.com/lk251066/dsh-tui-pro) - DeepSeek Harness 全屏终端工作台：提供独立持久助手、按工作区分组的项目会话，以及结构化思考、工具、diff、计划和子代理视图
- [DSH-Portable](https://github.com/WSL043/DSH-Portable) - 跨平台的 DeepSeek Harness 单目录便携发行版，内置运行环境与插件市场；更新保留数据，会话、设置、插件和工作区可随目录一起移动。
- [deepseek-harness-desktop](https://github.com/chyra-moon/deepseek-harness-desktop) - Windows 原生桌面外壳:一比一加载官方 Web UI,内置服务器托管、托盘驻留与掉线自动恢复
- [Harness Desktop](https://github.com/baiyuscc13724-max/deepseek-harness-desktop) - 官方 DSH Web UI 的 Windows 桌面版，提供中文安装版和免安装版、快速换肤、应用内插件市场、主模型与子代理选择和校验更新。
- [dsh-desktop](https://github.com/foolgry/dsh-desktop) - 开箱即用的 Electron 桌面版（macOS/Windows 安装包）：无需 Node.js 和命令行，自动跟随上游 `@deepseek-ai/dsh` 发版，内置 Web UI 与自动更新
- [deepseek-harness-desktop](https://github.com/fendouai/deepseek-harness-desktop) - 基于 Tauri 2 的 DeepSeek Harness 桌面发行版，集成完整 Web UI、受监管的本地 sidecar 与内置 Node.js 24 运行时（macOS/Linux/Windows）。
- [DeepSeek Harness Desktop](https://github.com/dsh-tauri-desk/deepseek-harness-desktop) - 一键运行的 Tauri 2 桌面版 DeepSeek Harness：内置运行时，无需 Node.js/pnpm/Docker，提供 macOS/Windows/Linux 原生安装包。
- [DeepSeek Harness Desktop](https://github.com/web-casa/DeepSeek-Harness-Desktop) - 面向 DSH 的社区 Tauri 2 桌面发行版：受监督的本地 sidecar、内置 Node.js 24、Windows/macOS 原生安装包；[官网](https://dsharness.app)。
- [DeepSeek Harness Desktop](https://github.com/chokwinlee/deepseek-harness-desktop) - 官方 DSH Web UI 的自包含 macOS/Windows 桌面端；macOS 采用 Tauri/WKWebView，DMG 不到 90 MB，并内置完整 Harness 运行时。
- [泡泡猫 DSH 桌面版](https://github.com/zmm863-commits/dsh-desktop-pack) - Windows NSIS 安装包：内置 Node.js 与 Git，预装 17 个插件与泡泡猫玻璃主题，安装后双击桌面快捷方式启动 DSH Web UI。
- [dsh desktop](https://github.com/MochiNek0/dsh-desktop) - 基于 Tauri 2 封装 DSH Web UI 的社区桌面客户端，支持 Windows、macOS 和 Linux；手机扫码即可经局域网、Tailscale 或 Cloudflare 远程访问电脑上的 dsh，与 CLI 共享会话和配置。
- [dsh-vscode](https://github.com/Lixxx1/dsh-vscode) - 面向官方 DSH 运行时的 VS Code 右侧栏客户端：接入项目与编辑器选区上下文，支持权限/Plan 控制、消息排队与 Steering、原生 Diff 审阅。
- [zhibailu/dsh-vsc](https://github.com/zhibailu/dsh-vsc) - DeepSeek Harness 的原生 VS Code 侧边栏与编辑器桥接：可询问选区、审阅 Agent 修改，并显示审批和问题卡片；连接配置的 DSH URL，在服务不可用时可自动启动 `dsh web`。
- [dsh4vscode](https://github.com/DoggyHU/dsh4vscode) - 基于 DSH agent 的 VS Code 聊天窗口：OpenCode 式独立会话、模型自动路由（Flash/Pro/Pro Max）。
- [dsh-plugin-open-editor](https://github.com/Civitasv/dsh-plugin-open-editor) - 从会话页头一键用本地编辑器（VS Code / Cursor / JetBrains / Vim 等）打开当前项目。
- [dsh-open-with](https://github.com/ChuanTianML/dsh-open-with) - 从 DSH Web UI 使用自动检测或手动配置的本机编辑器、终端或文件管理器打开已登记工作区，并按浏览器记住首选目标。
- [DSH-for-VSC](https://github.com/yauntyour/DSH-for-VSC) - 把 DSH 的 WebUI 搬进 VS Code：编辑器内嵌面板 + 侧边栏控制台（服务状态/一键启停），离线自动拉起、日志随时可查、状态栏常驻指示。
- [dsh-gui](https://github.com/xuboboo/dsh-gui) - DeepSeek Harness 第三方 Windows 桌面客户端：原生窗口、品牌主题与启动动画、启动崩溃修复、Token 用量统计。
- [DSH Studio](https://github.com/Moresyl/dsh-studio) - 跨平台 Rust/Tauri 桌面外壳：托管 `dsh web`、回收进程树、自动选择空闲端口，并发布 Windows/Linux/macOS 安装包，无需 fork 上游 UI。
- [DSH Deck](https://github.com/Socialist-Sister/dsh-deck) - 非官方 Electron 桌面外壳：复用官方 DSH Web UI 与数据，支持附加到现有 Harness、防止双写会话损坏、托盘常驻与单文件便携版。
- [DshCockpit](https://github.com/Lxiayu/DshCockpit) - Electron 桌面驾驶舱：托盘常驻后台任务、Token 用量与成本统计（预算报警）、运行时自动更新与回滚、Quick Ask 全局热键、定时任务、会话全文检索。
- [deepseek-harness-desktop](https://github.com/Easyhoov/deepseek-harness-desktop) - 非官方 Windows 进程内桌面应用，提供托盘常驻、原生通知与 IPC 桥接。
- [dsh-shell](https://github.com/TaoSmile/dsh-shell) - 面向已安装 DeepSeek Harness 的零安装桌面壳：自动附着运行中的 `dsh web`，或复用现有 Node 环境自动拉起；Electron 壳（托盘）+ 双击即用的 Edge 启动器。
- [dsh-chat-tools](https://github.com/yj060464-commits/dsh-chat-tools) - headless 终端伴侣工具链：chat.sh 连续对话 REPL（滚动上下文/决策点拍板/工作流实时透传/思考档位切换）+ 会话日志 LLM 自动总结，零依赖纯 bash+Python
- [dsh-desktop](https://github.com/xiaoyanzi191/dsh-desktop) - DeepSeek Harness 的 Electron 桌面封装：双击即启动，自动管理 dsh Web 服务生命周期。
- [dsh-come](https://github.com/qing3a/dsh-come) - 桌面壳（Rust 单 exe）：双击即用 DSH，自动装 Node、托盘、开机自启、插件市场
- [dsh-launcher](https://github.com/iceleaf916/dsh-launcher) - macOS 菜单栏启动器：一键启动/停止/重启 dsh Web 服务、热重载、开机自启、崩溃自愈，并可在系统浏览器或内置浏览器中打开 dsh 界面

- [ccgui / desktop-cc-gui](https://github.com/zhukunpenglinyutong/desktop-cc-gui) - multi-engine AI 编程桌面客户端（Tauri）：统一接入 Claude Code、Codex、Gemini、OpenCode、DeepSeek Harness 等 CLI runtime，不是 DSH Web UI 外壳，也不是 `dsh-plugin`。
- [dsh-desktop-hub](https://github.com/FlashingChen/dsh-desktop-hub) - 官方 DSH Web UI 的 Electron 桌面中枢：内置 MCP 配置转换器（Claude Code / Cursor JSON 一键转 DSH YAML）与 Skills / Plugin 管理台，捆绑 Node.js + DSH 运行时，免安装、免终端。
- [DSHBox](https://github.com/WSK-build/DSHBox) - 在 Android 上原生运行 DeepSeek Harness：单个 APK 内置分层 Debian 沙箱、Node.js、DSH 与终端——无需 root、无需 Termux；运行时层可独立更新，DSH 走 npm 升级，安装为原子双槽并可回滚。界面支持六种语言。
- [dsh-native-macos](https://github.com/DanielW203/dsh-native-macos) - DeepSeek Harness 的原生 SwiftUI macOS 客户端：多版本 harness 并存，升级后跑 8 项自检、阻断项不过即回退一次，另有安全模式恢复与内置微信/手机远控。
- [deepseek-harness-android](https://github.com/guzhou079-arch/deepseek-harness-android) - 将 DSH 运行时与技能打包为可安装 APK 的安卓客户端，支持手机端构建与虚拟屏自动化，无需 Termux 或 root。
- [DSH_Mobile](https://github.com/jayantTang/DSH_Mobile) - 原生 iOS 客户端加电脑侧连接器与可自建的公网中转：iPhone 在 4G/5G 下连自己电脑上的 DSH 会话，不需要公网 IP 或 VPN。
- [AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) - 本地优先的桌面、命令行与 Docker 应用，以 DeepSeek Harness 作为智能体运行时，支持微信与飞书渠道、按机器人独立的记忆、文件读写和电脑操作
- [deepseek-harness-linux](https://github.com/butterpurse-dot/deepseek-harness-linux) - 官方 Electron 桌面端的社区 Linux 打包：x64 与 arm64 的 AppImage、deb 和 tar.gz，提供校验和、AppImage 自动更新，并每小时同步上游。
- [westtrade/deepseek-desktop](https://github.com/westtrade/deepseek-harness-plugins/tree/main/deepseek-desktop) - DSH 桌面窗口（Neuralino 无关，基于 Neutralinojs）：启动 dsh --profile web，关闭时收进托盘，保持单实例而不再开第二个窗口。
- [Sesori](https://github.com/sesori-ai/sesori_apps_monorepo) - 把 DSH 会话中的授权请求和提问转到手机，并将回复传回桌面端。
- [stlin256/DSH-Harmony](https://github.com/stlin256/DSH-Harmony) - 原生鸿蒙客户端，配套 DSH 插件提供登录、会话更新与通知。
- [DeepSeek Insight](https://github.com/mitmplay/dsh-insight) - 在 DSH 网页客户端中用可缩放的多栏面板并排查看智能体、子智能体和其他内容。
- [Nikodem5/dsh-web-terminal](https://github.com/Nikodem5/dsh-web-terminal) - 在 DSH 工作区内运行多个可交互的终端会话。
- [dsh-vscode-workbench](https://github.com/tingfeng347/dsh-vscode-workbench) - 在 DSH 中提供带文件浏览器和 Monaco 编辑器的 VS Code 风格工作台。
- [OmniMux](https://github.com/omnimux-ai/omnimux-client) - 提供基于 DSH 的本地桌面工作台，用于制作电商与创作者短视频。
- [DSH for Android](https://github.com/bekov001/dsh-android) - 原生 Android 客户端，支持与 DSH 配对、置顶会话和流式接收消息。
- [Verre](https://github.com/EveningStudy/verre) - 通过 ACP 在桌面或网页客户端中使用 DSH 和其他编程智能体。
- [dsh-xlink](https://github.com/July-X/dsh-xlink) - 在 Windows x64 和 Intel Mac 上安装、切换和回滚 DSH 版本，并在沙箱中测试插件。
- [agent-session-center](https://github.com/fatedawn/agent-session-center) - 跨 DSH 和其他编程智能体搜索与恢复会话，统计用量并将审批请求转发到飞书。
- [MyAgents](https://github.com/hAcKlyc/MyAgents) - 内置 DSH 的桌面客户端，支持搜索会话并在编程助手之间传递上下文。
- [CyberSlots](https://github.com/seeyaSisyphus/cyberslots) - 在桌面和移动端切换 DSH 与其他本地编程助手，支持跨助手分派任务。
- [dsh-linux](https://github.com/gengwg/dsh-linux) - 非官方 Ubuntu 桌面客户端，封装 DSH Web 界面并用系统密钥环保存 API 密钥（MITNC-1.0）。
- [DSH Pocket](https://github.com/jqlong17/dsh-pocket-ios) - 在 iPhone 和 iPad 上远程使用 DSH，单主机免费，多主机和 ACP 功能需付费解锁。
- [Agent for Research](https://github.com/ZakeryZhu/Agent-for-Research) - 将 Zotero 接入 DSH，支持检索文献库、针对 PDF 提问并引用原文。
- [tianshanghong/miuagent](https://github.com/tianshanghong/miuagent) - 在浏览器的 Web Worker 中运行 DSH，提供本地工作区、终端和 Python 环境。

## Browser & Remote

- [mrRisega/dsh-remote](https://github.com/mrRisega/dsh-remote) - 反向代理网关：手机浏览器全功能远程控制 DSH Web UI（含特权方法）——loopback 伪装、WebSocket 透传、登录限流、可选 TLS，支持局域网直连或公网反代部署。
- [dsh-voice-gate](https://github.com/yangfei222666-9/dsh-voice-gate) - 语音优先的手机入口：零依赖 Python 服务（3081 端口）+ PWA 页面，把语音或文字发送到当前 DSH 会话，Token 鉴权、launchd 自启、Tailscale HTTPS 配方。
- [dsh-browser-panel](https://github.com/dsh-external/dsh-browser-panel) - WebUI 内嵌有头浏览器，模型实时操控（Codex 式，0 视觉依赖）
- [dsh-builtin-browser](https://github.com/wqty123/dsh-browser) - DSH 共享真实浏览器：用户可见、可随时接管的浏览器窗口，由 agent 通过 CDP 驱动（snapshot/execute/content/多标签管理）。
- [dsh-browser](https://github.com/dsh-external/dsh-browser) - Chrome 侧边栏扩展
- [dsh-deeplink](https://github.com/dsh-external/dsh-deeplink) - 通过 URL 参数直接打开 DSH WebUI 会话或工作区。
- [dsh-remote](https://github.com/flymysql/dsh-remote) - 多机远程工作区：管理多个 SSH 主机，在原生 Add-workspace 流程中选择本地或远程工作区（系统文件夹/路径浏览），把远程工作区镜像到本地真实文件夹，用 rw_* 工具操作。
- [dsh-ssh](https://github.com/jmcc-guo/dsh-ssh) - DeepSeek Harness 的 SSH 终端面板与 AI 连接管理：对话内自主 connect/exec/list/status/disconnect，WebUI 内 XShell 风格多标签 PTY 实时终端。
- [xgone/dsh-netshell](https://github.com/xgone/dsh-netshell) - DeepSeek Harness Web 的本地与远程 SSH 终端，提供三级权限、基于规则的命令确认与 DSH 凭据存储。护栏仅覆盖经过本插件的命令，不提供安全沙箱。
- [dsh-lan-access](https://github.com/Leon0555/dsh-lan-access) - 局域网访问：Web GUI 绑定 0.0.0.0 + crypto.randomUUID polyfill（修复非安全上下文下 RPC 崩溃），npm 可装
- [xgone/dsh-remote](https://github.com/xgone/dsh-remote) - 让 DeepSeek Harness 可以被安全地远程访问：账号密码认证 + MFA（TOTP）登录门禁、签名会话 Cookie、角色权限、浏览器内目录选择器、账号管理设置页。
- [dsh-dispatch](https://github.com/alextangson/dsh-dispatch) - 手机端指挥中心（插件 + 零知识中继 + PWA）：从手机把任务派发到隔离的 git worktree，审批推送通知支持手机/桌面先答为准（绝不自动批准），并提供多机器会话看板；端到端加密，可自建部署。
- [ego-browser](https://github.com/dsh-external/ego-browser) - 浏览器代理
- [dsh-webbridge](https://github.com/dsh-external/dsh-webbridge) - Web 桥接
- [browser4-dsh](https://github.com/dsh-external/browser4-dsh) - Browser4 AI-native 浏览器引擎（skills）
- [dsh-browser-runtime](https://github.com/anweat/dsh-browser) - DSH 自包含浏览器运行时插件：Playwright（chromium）+ OpenCLI 作为插件本地依赖（全局复用回退），提供 `browser` 服务与交互式浏览器工具。
- [dsh-computer-use](https://github.com/ZRui-C/dsh-computer-use) - 文本优先电脑控制：Playwright/CDP 后台操作 Chromium，Accessibility 优先控制 macOS；动作锁定到正确进程与窗口，不抢前台、不移动鼠标（已签名公证 Universal 2 DMG 安装包）。
- [dsh-adb](https://github.com/SamXiaBing/dsh-adb) - ADB 设备与台架运维：设备发现、结构化 logcat（后台采集）、apk 安装、文件 pull/push、性能快照
- [dsh-esp32agent](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/integrations/dsh) - 通过 ESP32 Agent 板子操作真实 iPhone（USB HID + AirPlay 投屏，蓝牙连接，无需越狱）：esp32agent MCP 截图/点击/滑动/输入工具，加 see-act 技能（npm: dsh-esp32agent）
- [zoahdev/dsh-vision](https://github.com/zoahdev/dsh-vision) - vision_analyze 工具：用 OpenAI 兼容视觉模型分析本地图片或 URL。
- [dsh-click](https://github.com/PerryLink/dsh-click) - DeepSeek Harness 原生桌面控制（Windows 优先）：截图、无障碍树结构化读取、点击/输入/滚动/按键与应用启动——变更性操作过审批门禁，不抢占前台焦点
- [zoahdev/dsh-browser-use](https://github.com/zoahdev/dsh-browser-use) - Browser Use 云端桥接：通过 Browser Use API 让 dsh agent 执行真实网页任务（打开页面、点击、输入、填表、提取数据）。
- [sheep-programmer/dsh-web-search-free](https://github.com/sheep-programmer/dsh-web-search-free) - DSH 免费网页搜索：匿名免 Key 的 Parallel 默认后端与 Exa 备用后端，附设置开关和兼容 Claude Code/Codex 的 MCP 服务器。
- [SeerableOfficial/dsh-web-search-toggle](https://github.com/SeerableOfficial/dsh-web-search-toggle) - 会话级“网页搜索”开关：启用后引导 Agent 在回答前先检索网页。
- [tabbit-browser](https://github.com/Tabbit-Browser/dsh-plugin) - 通过 Tabbit 自有、任务隔离的 Playwright CLI（`tabbit-cli`）操控本机 Tabbit 浏览器：随包加载 `tabbit-browser` Skill、正式版 ≥1.9.0 与运行时预检、按系统地区后台下载安装包、持久命名任务空间（不回退到 Chrome/Ego/CDP）。
- [dsh-tabbit](https://github.com/Tabbit-Browser/dsh-tabbit) - 通过 Tabbit 自有、任务隔离的 Playwright CLI（`tabbit-cli`）操控本机 Tabbit 浏览器：随包加载 `tabbit-browser` Skill、正式版 ≥1.9.0 与运行时预检、按系统地区后台下载安装包、持久命名任务空间（不回退到 Chrome/Ego/CDP）。
- [dsh-antigravity](https://github.com/LiZhenNet/dsh-antigravity) - Google Antigravity / Cloud Code Assist 模型提供者插件：支持 Web OAuth 登录、实时额度同步、精选 11 个 Base 模型与动态思考档位路由。
- [JohnXu22786/browser-automation](https://github.com/JohnXu22786/browser-automation) - Web Bridge：面向 dsh 的浏览器自动化 MCP 服务器——真实浏览器导航、点击、填表、截图、JS 执行，由无障碍树快照驱动。
- [JohnXu22786/computer-control](https://github.com/JohnXu22786/computer-control) - 面向 dsh 的桌面控制：屏幕捕获、指针/键盘注入、无障碍树语义操作，紧急停止、允许/拒绝规则、确认流程与空闲待机。
- [harness-unity-bridge](https://github.com/WarrenMondeville/agents-unity-bridge) - 基于文件协议的桥接器：让 DeepSeek Harness 控制 Unity Editor——运行 EditMode/PlayMode 测试、编译脚本、刷新资源、读取控制台日志、控制 Play Mode 与构建——由确定性 Python CLI、Unity UPM 包与可安装的 DSH 技能（`unity-bridge`）组成。
- [xingzhen199186/dsh-jev-ultrafast](https://github.com/xingzhen199186/dsh-jev-ultrafast) - 给 DeepSeek Harness 一句话目标：插件驱动真实浏览器把事办完——每一步操作与元素由决策服务选定，一趟多步任务只花一次工具调用。
- [dsh-codex-computer-use](https://github.com/Han-1413141/dsh-codex-computer-use) - 让 DSH 当前模型通过已安装的 Codex Computer Use 运行时读取和操作 Windows 应用，并保留每个会话的应用授权。
- [dsh-mini-remote](https://github.com/xingzhen199186/dsh-mini-remote) - DSH 会话的手机网页遥控端：三种显示模式（只看最新结论 / 聊天 / 含 diff 的完整执行轨迹），局域网、Tailscale 或 Cloudflare Tunnel 三条路径各自扫码配对，手机端可排队下发指令、应答审批与提问卡片，并支持飞书长连接通道。
- [dsh-windows-computer-use](https://github.com/shinji00222/dsh-windows-computer-use) - Windows 电脑控制（C# 原生引擎）：纯文本模型读取 UI Automation 控件、批量填表并回读；控件重新渲染后按唯一身份找回；验证码拒绝代填，通过 DSH 审批框交给用户；Esc 随时停止。
- [lukeinx/dsh-remote-wecom](https://github.com/lukeinx/dsh-remote-wecom) - 用企业微信智能机器人在手机上遥控 DSH Desktop 会话：切换会话与模型、收任务结果和生成的文件、审批与回答提问、向运行中的任务插话；在 Desktop 设置页扫码完成配置。
- [better-ego-browser](https://github.com/cyrus-xc/better-ego-browser) - 连接 macOS 或 Windows 上的 Ego Lite，支持浏览网页、填写表单和截图。
- [huanlin-labs/dsh-computer-browser](https://github.com/huanlin-labs/dsh-computer-browser) - 通过浏览器自动化和桌面输入操作 Windows 应用与 Chrome 标签页。
- [ohmykreee/dsh-remote-control](https://github.com/ohmykreee/dsh-remote-control) - 提供适合触屏的局域网控制台，可在手机上查看 DSH 会话和通知。
- [natgurlain/dsh-browser-agent](https://github.com/natgurlain/dsh-browser-agent) - 将浏览器扩展与 DSH 配对，由用户审批对 Chrome、Brave 或 Firefox 标签页的操作。
- [dsh-plugin-agentdeck](https://github.com/mantou132/dsh-plugin-agentdeck) - 通过 ACP 将 iOS 和 Android 上的 AgentDeck 接入 DSH，实现远程控制。
- [Minke Computer Use](https://github.com/heerte869-droid/minke) - 通过 Apple 芯片 Mac 上的配套应用操作原生 macOS 应用和 Chrome 标签页。
- [getremcp/dsh-plugin](https://github.com/getremcp/dsh-plugin) - 通过 OAuth 接入 ReMCP，操作已配对的 macOS、Windows 和 Linux 设备上的文件、终端和桌面。
- [xingzhen199186/dsh-everywhere](https://github.com/xingzhen199186/dsh-everywhere) - 将手机或另一台电脑与 DSH 配对，远程收发消息、处理审批、语音输入和上传文件。
- [dsh-quiet-browser](https://github.com/Yyhy110421/dsh-quiet-browser) - 让内置浏览器窗口不抢前台焦点、不遮挡其他窗口，同时保留浏览器操作能力，仅支持 Windows。
- [KyoMio/dsh-zen-remote](https://github.com/KyoMio/dsh-zen-remote) - 在配对电脑之间共享会话，通过移动网页应用远程控制和审批。
- [Flyvhidbwo/LocalRDP-MCP](https://github.com/Flyvhidbwo/LocalRDP-MCP) - 在 Windows 本机 RDP 子会话中操作桌面，使用独立的输入焦点，支持截图和文本形式的界面控件树。

## Models & Inference

- [dsh-zcode-coding-plan](https://github.com/yuyang2230/dsh-zcode-coding-plan) - 将编码任务派给官方 ZCode CLI，支持原生 Agent 工具、多轮续接、上下文缓存与按套餐余量路由。
- [dsh-zcode-cli-proxy](https://github.com/kyle123740/dsh-zcode-cli-proxy) - 将 ZCode CLI 常驻 app-server 接入 DeepSeek Harness，使用现有 Start Plan 登录支持 GLM 流式输出、图片输入和会话复用；需要安装 ZCode 客户端。
- [dsh-vertex-gemini](https://github.com/mn288/dsh-vertex-gemini) - 通过 Google Cloud Vertex AI 为 DeepSeek Harness 接入 Gemini，支持应用默认凭据（ADC）、流式响应和工具调用间的思考签名回传。
- [dsh-agy-link](https://github.com/amlyczz/dsh-agy-link) - Google Antigravity (agy CLI) 模型接入：无 API Key 使用 Gemini/Claude/GPT-OSS 订阅模型，支持流式对话、原生工具卡片与 Web 界面 Google OAuth 登录。
- [dsh-connect-minimaxcode](https://github.com/JeffTsuiCUG/dsh-connect-minimaxcode) - 把 MiniMax Code 的模型接入 DSH（npm 0.5.1）：Anthropic Messages 兼容提供方 + 实时模型目录；登录二选一——复用本机已登录的桌面 App（国内版），或用插件自带的 OAuth 2.0 设备码流自己登录；还能代领每日签到的免费积分。积分余额与到期信息显示在输入框工具行（模型选择器旁），且仅在选中 `minimaxcode` 模型时出现；插件页面卡片照旧显示余额与到期批次。没有登录态时模型列表只回落为两个内置占位条目，实际调不通。续期桌面 App 的过期登录态时，插件按该 App 自己的格式原子写回令牌，不改它的 `generation` 计数；用插件自己登录的只写插件自己的文件。声明兼容 DSH `>=0.2.1-rc.2 <0.3.0-0`（实测 0.2.1-rc.2）。非官方插件，依赖 MiniMax 客户端的非公开接口，仅供学习研究。
- [dsh-baseurl-probe](https://github.com/Semidia/baseurl-probe) - 自动探测并修正模型供应商 baseURL：当裸域名只有 /v1 提供 OpenAI 兼容 API 时，无需 API Key 即可完成路径探测。
- [dsh-llm-compat-healer](https://github.com/Semidia/dsh-llm-compat-healer) - 中转/网关 LLM 兼容自愈：无需重启即可修复 DeepSeek `reasoning_content` 历史回传与不支持 `developer` 角色的问题，提供 pi-ai 兼容设置页，并为上游错误生成脱敏中文摘要。
- [dsh-provider-health](https://github.com/Semidia/dsh-provider-health) - 供应商健康度设置页：只读展示各供应商状态、由近期错误衰减计算的健康度、思考能力、最大 token 与最近错误；数据来自 llm-pi-ai 配置和兼容修复器错误日志。
- [dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) - 为 DeepSeek Harness 提供原生对话生图能力，支持 Google Gemini、OpenAI Images、OpenAI 兼容 API 和字节 Seedream。
- [exoticknight/dsh-labnana](https://github.com/exoticknight/dsh-labnana) - 通过 Labnana 生成和编辑图片，可查看积分预估与任务状态，部分模型需要订阅。
- [welsione/dsh-model-router](https://github.com/welsione/dsh-model-router) - 统一模型路由：一个逻辑 ModelID 汇聚多家供应商，首 token 前失败自动切换并冷却、健康度择优、按 purpose 三档分级、每候选思考级别，设置面板自动保存即时生效。
- [dsh-codex-oauth](https://github.com/WNJXYK/dsh-codex-oauth) - DSH 的 ChatGPT/Codex 订阅接入插件，支持 GPT 模型、图像生成、Web 搜索、额度显示，以及浏览器/设备码 OAuth 登录。
- [dsh-qwen-token-plan-cn-responses](https://github.com/nickhelion/dsh-plugins/tree/main/packages/qwen-token-plan-cn-responses) - 千问 Token Plan 个人版 Responses API 模型提供方：同步官方模型与逐模型内置工具文档，支持 DSH 本地函数和图片，并保留校验过的最近可用目录。
- [dsh-codex-subscription](https://github.com/WSL043/dsh-codex-subscription) - DSH 的 ChatGPT OAuth 模型提供方，支持 Codex 模型、图像生成、可切换的订阅搜索、普通与 Spark 额度显示和原生设置页面。
- [dsh-opencode-go](https://github.com/Duskriver/dsh-opencode-go) - OpenCode Go 模型接入与多账号管理：最多 20 个账号、出词前自动切换、稳定会话路由、会话内订阅额度、本地 Token 用量与费用估算，以及上下文窗口、输出上限和思考预算配置。
- [dsh-vision](https://github.com/dsh-external/dsh-vision) - 视觉桥接：view_image 工具接任意 OpenAI 兼容 VLM（默认智谱免费档）
- [DeepSee](https://github.com/windyslime/DeepSee) - DSH `0.1.0-rc.5` Web 配置的视觉推理网关：把图片轮次路由到本地可插拔的 VLM 后端，常规 DSH 文本路由不受影响。
- [dsh-plugin-vision](https://github.com/tdf1995/dsh-plugin-vision) - 为纯文本大模型提供视觉能力：通过免费的 Gemini / GLM 视觉 API 完成图像描述、OCR 与视觉问答
- [ysr666/dsh-vision-router](https://github.com/ysr666/dsh-vision-router) - 内置免 Key 视觉链 + 像素级视觉工具（看图问答、定位、裁剪、像素对比、取色、OCR、矢量化、抠图、截图）；粘贴图片即可用，无 Python，一条命令安装
- [dsh-vision-proxy](https://github.com/Flyvhidbwo/dsh-vision-proxy) - DeepSeek 大脑 + 自动识图：GUI 附加图片默认经官方 deepseek-v4-flash-vision-exp 原生识图转译（纯文本 V4-Pro 也能看图）；支持任意 OpenAI 兼容 VLM 与本地 Ollama。
- [DSH-Multimodal](https://github.com/yauntyour/DSH-Multimodal) - 按输入文件类型配置多模态处理模型链：图片/视频/音频等文件先经预设模型转为 Prompt Tokens 再交给纯文本会话模型，支持多模型回退链与「Multimodal」设置页。
- [dsh-draw](https://github.com/PerryLink/dsh-draw) - 统一静态图像生成路由：单一 image_generate 工具 + 标准参数，配置驱动的 OpenAI 兼容引擎路由（OpenAI Images、智谱 CogView 及任意兼容端点）与健康感知回退，工作区持久附件结果、按会话配额记账、对话内结果卡片，设置面板将 API key 存为凭据引用。
- [dsh-advisor](https://github.com/dsh-external/dsh-advisor) - 副模型每轮被动审查并注入建议
- [dsh-clawrouter](https://github.com/BlockRunAI/dsh-clawrouter) - 阻断式安全闸门：更强的模型对危险工具调用给出放行/拒绝/询问，由工具执行器强制执行，而非提示词劝阻。可选 BlockRun x402 路由，一个钱包按次调用 67 个模型。
- [dsh-llm-fallbacks](https://github.com/dsh-external/dsh-llm-fallbacks) - 角色化 LLM 重试/备用策略
- [dsh-pi-adapter](https://github.com/dsh-external/dsh-pi-adapter) - pi ExtensionAPI 桥接
- [dsh-a2a](https://github.com/dsh-external/dsh-a2a) - Agent2Agent mesh
- [dsh-plugin-acn](https://github.com/acnlabs/dsh-plugin-acn) - 从 DeepSeek Harness 加入 ACN：注册本 Agent、发现其他 Agent、发消息、读收件箱。默认中国区。
- [dsh-acp](https://github.com/dsh-external/dsh-acp) - Client-neutral ACP 适配器
- [deepseek-harness-acp](https://github.com/openma-ai/deepseek-harness-acp) - ACP profile 插件与独立 server，把完整 DSH agent 接入 Zed 等 ACP 客户端，并复用 DSH 的凭据、会话与 MCP 配置
- [dsh-slice-agent-loop](https://github.com/dsh-external/dsh-slice-agent-loop) - Drop-in agent loop：有界 slice 上下文引擎（cordis）
- [savemoneybenchmark](https://github.com/dsh-external/savemoneybenchmark) - 降本增效 benchmark（examples + skills）
- [dsh-harness-mcp-server](https://github.com/chushixixin/dsh-harness-mcp-server) - MCP server 暴露 Harness agent：任意 MCP 客户端（如 Hermes）驱动 Harness 当「胳膊」。
- [dsh-subagent-tools](https://github.com/lynx-gt/dsh-subagent-tools) - 子代理委派按次覆盖 model / provider / persona / toolFilter、@preset: 引用、provider/model 复合 id（bundle，不改官方文件）。
- [dsh-subagent-cwd](https://github.com/lynx-gt/dsh-subagent-cwd) - dsh-subagent-tools 加按次 cwd（子代理工作目录），附所需的两处进程内 provider 补丁。
- [dsh-plugin-subagent-director](https://github.com/SeverusZh/dsh-plugin-subagent-director) - 子代理 LLM 供应商/模型选择与角色模板（subagent_role 工具）。
- [penguin-oo/dsh-delegate-router](https://github.com/penguin-oo/dsh-delegate-router) - 给 DeepSeek Harness 的子代理调用做 Flash/Pro 自动分派：轻任务自动用便宜模型、重任务留在强模型，支持手动覆盖与 /delegate 会话模式。
- [Cavan-Ou/dsh-flash-godmode](https://github.com/Cavan-Ou/dsh-flash-godmode) - V4 Flash 无头推理模式路由插件：w7 人设锚定、首轮工具锚定与按复杂度分派的引导。
- [dsh-subscription-auth](https://github.com/Khellendros97/dsh-subscription-auth) - 订阅会员 OAuth 登录：ChatGPT/Claude/Grok/Kimi 按订阅账号（非 API key）访问模型，登录后自动发现官方模型列表
- [dsh-llm-oauth](https://github.com/ziyou979/dsh-llm-oauth) - 订阅套餐 OAuth 登录插件：Grok / GitHub Copilot / OpenAI Codex / Anthropic / OpenRouter，持久凭据 + 请求路径自动刷新 token，不改仓库（Grok/Copilot 可用，Codex 慎用）。
- [dsh-llm-local-token](https://github.com/tianxia--/dsh-llm-local-token) - 直接复用本机 Codex CLI 与 Claude Code 已持有的 OAuth 凭据：注册 `openai-codex` 与 `anthropic` 路由，分别读取 `~/.codex/auth.json` 与 `~/.claude/.credentials.json`（macOS 钥匙串回退），临期自动刷新 token，并从服务商限流响应头展示订阅用量。
- [loongport-dsh](https://github.com/SailingLoong/loongport-dsh) - 多站点中转服务商接入：签名目录（身份、地址、模型）、Settings → LoongPort 服务商与 API Key 手动配置页、OpenAI 兼容路由（npm 包：loongport）。
- [dsh-llm-fallback](https://github.com/Visol-456/dsh-llm-fallback) - Provider 回退链：请求本身永远是链头（你选的模型永不被改写），失败按备用目标顺序自动切换重试；带 Web UI 配置面板
- [dsh-smart-route](https://github.com/Semidia/dsh-smart-route) - 智能路由：对话栏按钮一键启用/停用，任一渠道报错（含 4xx）自动切换下一家；模型选择器显示链路名称但不暴露内部渠道/模型，支持多链路管理与设置页。
- [dsh-sampling-sliders](https://github.com/Semidia/dsh-sampling-sliders) - 输入栏采样面板：temperature / maxTokens 滑杆，热调 + 持久化两种模式，经 agent/request 钩子作用于所有 Provider。
- [dsh-service-control](https://github.com/Semidia/dsh-service-control) - 会话标题栏工具区的重启 / 关闭按钮：经 ctx.appExit 优雅关闭，通过计划任务调用启动器 `-ControlledRestart` 自动重启 `dsh web`。
- [dsh-output-styles](https://github.com/PerryLink/dsh-output-styles) - 运行时切换模型输出风格（对标 Claude Code outputStyles：/style 命令、按会话持久化、Web 选择器），另加 output.render.* 呈现协议——渲染器注册表、按会话/按工具规则与 /export。
- [NOirBRight/dsh-llm-ollama](https://github.com/NOirBRight/dsh-llm-ollama) - Ollama Cloud 原生聊天适配器：注册 `ollama-cloud` LLM 路由，原生模型发现（上下文窗口、视觉、推理、工具调用），并接入 web 搜索/抓取 provider。
- [dsh-llm-inspector](https://github.com/cdxiaodong/dsh-llm-inspector) - 统一 LLM 请求/响应检查器：调 reasoning effort、外部思考(think)导出、流量与包分析。
- [dsh-github](https://github.com/PerryLink/dsh-github) - 官方级 GitHub CI 集成：composite action.yml、轮询 PR 评审机器人（幂等行内评论 + status-check 门禁）以及 PR/issue 工具，所有写入走人工审批门。
- [dsh-local-ai](https://github.com/PerryLink/dsh-local-ai) - Ollama 本地模型接入：ollama_list/pull/remove/show 与健康检查，以官方 LlmAdapter 注册 Ollama 路由与 model_route 分流（离线优先/长文本/隐私），失败回退云端；/ollama 命令一键总览。
- [rapid-mlx-dsh-provider](https://github.com/raullenchai/rapid-mlx-dsh-provider) - Rapid-MLX（Apple 芯片本地推理服务）原生 provider：注册 `rapid-mlx` 的 LlmAdapter 路由，从服务端 `/v1/models` 读取模型信息（上下文窗口、推理解析器、能力）而非手写 settings.yaml，切换所服务的模型无需重新配置，且上下文压缩按真实上下文窗口计时。
- [dsh-llm-gate](https://github.com/d3vmeh/dsh-llm-gate) - 基于 llm/stream waterfall 的按 provider 并发门控：多余的模型请求在 DSH 内部 FIFO 排队，让主 agent、子 agent 和压缩在单槽位本地服务器（llama.cpp --parallel 1）上轮流执行而不是超时；支持 maxConcurrent / maxQueued / queueTimeoutMs。
- [JohnXu22786/model-catalog](https://github.com/JohnXu22786/model-catalog) - 模型目录自动发现：从 OpenAI 兼容的 API 主机获取模型列表、价格与能力，归一化为可直接使用的配置。
- [dsh-browser-vision](https://github.com/tristan-mcinnis/dsh-browser-vision) - 视觉浏览器工具：以 browser-use 通过 CDP 驱动真实 Chrome，并用 deepseek-v4-flash-vision-exp 读取页面，可识别 canvas 上绘制的文字、图片中烧录的文字与图表中的数值；支持按调用方提供的 JSON Schema 返回结构化结果，并统计每次运行的 token 成本
- [openllmsh/dsh](https://github.com/openllmsh/dsh) - 将 DeepSeek Harness 接入 OpenLLM 网关：纯配置的 Cordis patch，为内置 pi-ai 适配器添加指向本地守护进程（`127.0.0.1:8787/v1`，dsh 侧不持有 API Key）的 `openllm` provider，并注册 `openllm mcp` stdio 服务（openllm、claude-context、supermemory 工具组）。
- [lynkr-dsh-plugin](https://github.com/veerareddyvishal144/lynkr-dsh-plugin) - 将 Lynkr（一个自托管的多提供商分级路由 LLM 网关）注册为自定义 OpenAI 兼容 provider：根据每个请求的实际难度分类，并路由到能胜任该任务的最便宜模型，覆盖 15+ 提供商（Anthropic、OpenAI、Azure、Bedrock、Vertex、OpenRouter、Ollama、DeepSeek 等）。
- [dsh-fetch-timeouts](https://github.com/d3vmeh/dsh-fetch-timeouts) - 把整个 DSH 进程的 Node HTTP headers/body 超时调大（默认 30 分钟，支持代理环境变量），让 Ollama、LM Studio 这类在思考或生成大段工具参数时长时间不返回数据的本地模型不再在 5 分钟处被掐断；替代手工修改 node_modules 的 undici 补丁。
- [dsh-turn-doctor](https://github.com/d3vmeh/dsh-turn-doctor) - 解释失败的 turn 究竟死在哪一层：为每个模型请求计时（首字节、最长静默、总时长），结合错误信息判断元凶（dsh 空闲看门狗、Node undici 计时器、SDK 超时、服务器断开、上下文溢出、并发门队列、工具超时、压缩失败）并指出该改的配置项；诊断输出在 DSH 终端，聊天中可用 /why 查看，含子代理。
- [dsh-logbook](https://github.com/d3vmeh/dsh-logbook) - 让 ctx.logger 输出可见：聊天里的 /logs 命令（支持 level、name、grep、since 过滤）加上默认开启的 stderr 导出器（默认只输出警告和错误，可按插件配置），无需 Web UI；同时记录了 dsh 默认日志缓冲区会静默丢弃 warn 和 debug 记录这一发现。
- [dsh-model-pin](https://github.com/d3vmeh/dsh-model-pin) - 把所有模型请求限制在按 provider 配置的允许列表内（在 agent/request 层强制执行）：不在列表内的模型被重定向到 fallback 或直接拒绝；子代理不再继承过期的创建时路由；当连续请求会让 --models-max 1 的 llama.cpp 路由器重载模型时发出警告。单条目列表即全局单模型模式。
- [dsh-think-ultra](https://github.com/YUEYUEXYS/dsh-think-ultra) - 把每个请求钉回原生 `max` 推理强度（而非 `ultra` 选项），Flash / Pro / Vision 三套深度预设相互隔离。仅以构建产物分发：核心闭源，许可证禁止逆向、反混淆与二次打包。
- [Zn-Dk/dsh-zhipu-toolkit](https://github.com/Zn-Dk/dsh-zhipu-toolkit) - 智谱 BigModel GLM 双端点模型目录（Coding Plan 与普通 API），实时模型发现、实测思考档位映射，可视化设置卡片管理 Key/端点/默认推理档，本地 API Key 支持存入 DSH 凭证库。
- [dsh-oh-my-claude](https://github.com/lcestou/dsh-oh-my-claude) - 把已登录的 Claude Code CLI 作为 DSH 的模型提供商：通过 stream-json 驱动、按订阅计费，支持实时模型列表、按会话恢复、权限询问转入访问盾、图片、连接 dsh 工具的 MCP 桥接，以及远程 SSH 主机上的工作区。
- [du-yuxuan/OneKey-Models](https://github.com/du-yuxuan/OneKey-Models) - 接入 TokenDance 聚合网关，支持 OAuth PKCE 登录、DSH 凭据库存储、实时模型发现、逐模型显隐、生图与多模态输入。
- [dsh-subagent-custom](https://github.com/xingzhen199186/dsh-subagent-custom) - 子代理模型管控：由 Jev 判定本轮任务类别，再把子代理自身的请求改写为该类别对应的 provider、model 与推理强度；会话内可用继承/自动/手动三种方式指定模型，每个角色可带一条先于任务注入的前置提示词，并记录最近的派发流水。
- [dsh-model-tidy](https://github.com/star-Cosmo/dsh-model-tidy) - DSH 模型整理：隐藏用不到的模型，给模型和渠道改备注名（保留厂商计费后缀），用箭头调整模型与渠道排序。只改显示，不重写渠道配置。
- [cursor-to-dsh](https://github.com/lukeinx/cursor-to-dsh) - 通过官方 `@cursor/sdk` 和自己的 API Key，把 Cursor 模型注册为 DSH 的 `cursor` 提供方：实时模型目录与推理强度，每个 DSH 会话复用一个 Cursor agent 只发新增内容，Cursor 内置工具关闭，工具由 DSH 执行并在同一个 Cursor run 里继续。
- [Archerkattri/dsh-qwen4-effort](https://github.com/Archerkattri/dsh-qwen4-effort) - 为现有 Qwen Token Plan 路由中的 Qwen4 模型添加推理强度选项。
- [WaveSpeedAI/wavespeed-dsh-skill](https://github.com/WaveSpeedAI/wavespeed-dsh-skill) - 通过 WaveSpeedAI CLI 生成和编辑图片、视频、音频及三维素材。
- [MLX Stack](https://github.com/mukhanov/mlx-stack) - 通过 macOS 菜单栏应用为 DSH 提供本地 MLX 和 GGUF 模型服务，可设置内存预算。
- [dsh-newapi-pricing](https://github.com/KawaiiSparkle/dsh-newapi-pricing) - 对比 New API 中转服务的定价和可用率，将供应商和模型同步到 DSH。
- [dsh-think-effort](https://github.com/mhlywxl/dsh-think-effort) - 根据请求类型选择推理强度，并在浮层中显示每次选择。
- [detongz/llm-gateway-429-bench](https://github.com/detongz/llm-gateway-429-bench) - 测量大模型网关的首个词元延迟，检查流式输出开始前遇到 HTTP 429 或 529 时的故障切换，附 DSH 供应商配置示例。
- [BullModel/bullmodel-mcp](https://github.com/BullModel/bullmodel-mcp) - 只读 MCP 服务，可比较模型价格、缓存费率和吞吐量，并生成 DSH 供应商配置。
- [klingai-dev/deepseek-plugin](https://github.com/klingai-dev/deepseek-plugin) - 通过远程 MCP 服务将 DSH 接入国内版可灵 AI，使用国内站账号生成图片和视频。
- [dsh-plugin-haryai](https://github.com/haryai-com/dsh-plugin-haryai) - 将 HaryAI 添加为模型供应商，使用同一 API 密钥生成视频、图片和音频。
- [dsh-bullmodel](https://github.com/BullModel/dsh-plugin-bullmodel) - 将 BullModel 注册为 DSH 模型供应商，提供价格比较、预算估算和配置生成工具。
- [dsh-model-hub](https://github.com/DDNdles/dsh-model-hub) - 在模型设置中识别推理和多模态能力，提供 Magpie 代理适配器。
- [dsh-output-room](https://github.com/d3vmeh/dsh-output-room) - 根据服务端报告的用量和模型路由的配置上限，调整本地模型的输出 Token 预算。
- [dsh-local-doctor](https://github.com/d3vmeh/dsh-local-doctor) - 分析本地模型会话日志，排查反复压缩、请求超时和回复截断。

## Git & Engineering

- [dsh-llm-verifier](https://github.com/Web0926/dsh-llm-verifier) - 在独立 Git worktree 中运行 3 或 5 个编码智能体候选，用项目命令验证补丁，只对通过者排序，并在应用获胜补丁前要求再次批准。
- [dsh-ci-co-pilot](https://github.com/temotee2103/dsh-ci-co-pilot) - GitHub 工作流插件：提供 PR 审查、CI 失败诊断与修复、Issue 分类和发布说明起草。
- [gongyijie85/dsh-repo-setup](https://github.com/gongyijie85/dsh-repo-setup) - 只读仓库体检引导工具（repo_setup_scan）：识别技术栈/测试/文档/git/数据库线索，给出插件、MCP 与卫生文件的安装建议（claude-code-setup 对应版）。
- [dsh-git-identity](https://github.com/dsh-external/dsh-git-identity) - Git 提交固定环境作者身份（gh 登录账号 + noreply 邮箱）
- [dsh-gh-bridge](https://github.com/dsh-external/dsh-gh-bridge) - macOS Keychain GitHub token 桥入 sandbox gh
- [dsh-tool-github](https://github.com/NEAZ71eve/dsh-tool-github) - GitHub REST API 工具 + 浏览器侧边栏面板：仓库/搜索/Issue/PR/评论、账号绑定与一键工作区集成。
- [dsh-atomgit](https://github.com/xiongjiamu/dsh-atomgit) - AtomGit 插件 bundle：内置 atomgit-skills 工作流（规划/实现/审查/合并 Issue 与 PR）、ag CLI 与平台托管的 GitCode MCP 工具
- [DSH-action](https://github.com/Lixiaoyiao/DSH-action) - 在 GitHub 中运行 DeepSeek Harness，用于 PR 审查、CI 诊断、受信任修复和 Issue → PR。
- [duyanta123/dsh-refactor-insight](https://github.com/duyanta123/dsh-refactor-insight) - 重构入口诊断：把代码库坏味道（超长文件/深嵌套/超长函数/上帝对象）转成带定位、优先级与依赖顺序的重构计划（只读不自动改码）。
- [dsh-auto-blame](https://github.com/dsh-external/dsh-auto-blame) - 自动 blame
- [dsh-bash-rtk](https://github.com/DeepTrial/dsh-bash-rtk) - 在 DSH bash 执行器内把符合条件的 bash 命令路由给 rtk（Rust Token Killer）以压缩工具输出、节省 token；rtk 缺失时安全透传。
- [dsh-tool-git](https://github.com/lxj808624/dsh-tool-git) - 结构化 Git 工具（status/diff/log/branch/stage/commit/stash/show）+ 破坏性命令安全护栏
- [dsh-plugin-check](https://github.com/dsh-external/dsh-plugin-check) - 插件健康检查（清单/patch 格式/构建陷阱/hub 收录）
- [dsh-plugin-pub-review](https://github.com/weopenfire-git/dsh-plugin-pub-review) - 给 DSH 插件做发布就绪审查：官方文档新鲜度检查、30+ 项静态检查并给 Ready/Not-Ready 判定、发布预检与命令引导。
- [dsh-ops-skill](https://github.com/dragon43pp/dsh-ops-skill) - 只读 DSH 运行时可靠性工具包：版本化脱敏状态契约、受保护快照、面向人工审查的升级差异与隔离回归检查；默认不使用特权 Docker。*文件夹式 Skill，不是 DSH profile bundle。*
- [dsh-verification-receipt](https://github.com/030611/dsh-verification-receipt) - 把每轮工具计数与粗粒度验证信号写入本地 JSONL，不保存提示词、工具参数或结果正文。
- [dsh-inspect](https://github.com/dsh-external/dsh-inspect) - checkup → fix → review 对抗式闭环
- [DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft/tree/main/packages/harness) - 在本地检查前端代码的对比度、无障碍和间距问题。插件闭源，检查免费，源码定位和补丁生成需开通 Pro。
- [hermes-dsh-collab](https://github.com/Cavan-Ou/hermes-dsh-collab) - 把 DeepSeek Harness 接进 Hermes 管线：派单 spec 模板、模型档位路由、质量门、git 唯一写者约定，SKILL.md 技能包（bundle 可安装）。
- [dsh-alphasolve](https://github.com/dsh-external/dsh-alphasolve) - AlphaSolve 工作流
- [mstar-workflow](https://github.com/dsh-external/mstar-workflow) - 工作流引擎
- [dsh-spur](https://github.com/dsh-external/dsh-spur) - 任务引擎
- [dsh-involute](https://github.com/dsh-external/dsh-involute) - 内嵌任务管理引擎
- [dsh-delivery-board](https://github.com/jerryxff26-alt/dsh-delivery-board) - 仓库内交付看板：阶段流水线、交接审计、软 WIP、周报 Markdown，以及本地看板与日历 Timeline（DSH 插件或独立 `npx`）。
- [fullstack-expert](https://github.com/adithya-hmt/fullstack-expert) - Cordis 原生的证据优先工程工作流层（面向编码智能体）：仓库感知的垂直切片规划（fullstack_plan）、显式通过/失败/未知证据检查（fullstack_check）、先勘察后动手的方法论、带审批门禁的敏感操作守卫与内嵌工程技能（MIT）。
- [dsh-review-loop](https://github.com/wuxiangru915/dsh-review-loop) - 增量代码审查插件：checkpoint 增量队列 + Web 审查面板 + /review 命令，审查意见注入 agent
- [dsh-test-runner](https://github.com/suimi8/dsh-test-runner) - 结构化测试运行工具（test_run）：自动识别 Vitest/Jest/pytest/node:test，运行测试并为模型解析失败摘要。
- [dsh-git-branch-switcher](https://github.com/mixin-ai/dsh-git-branch-switcher) - 会话头部 Git 分支胶囊：显示当前项目分支，并可在 Web UI 中直接切换分支。
- [dsh-git-branch-switcher](https://github.com/milestone-17/dsh-git-branch-switcher) - 输入框工具行的 git 分支胶囊（milestone-17）：TRAE 风格菜单，支持搜索、一键 `git fetch` 同步远端、远端跟踪分支分组，以及新建分支并立即切换（源分支默认 master）。
- [dsh-git-composer](https://github.com/ls-open/dsh-git-composer) - Claude 风格对话框 Git 状态胶囊条：实时显示工作区增减行数、快捷切换分支、联动原生 Diff 抽屉及自适应创建 PR 与 Actions CI 状态追踪。
- [dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck) - 工程纪律闭环：动工前盘问需求、红绿测试证据门、交付前对抗式审查、交付报告与逐维度核对。
- [dsh-plugin-diff-review](https://github.com/Civitasv/dsh-plugin-diff-review) - 浮动面板中的 Codex 风格变动审查：逐轮查看会话更改 + git 工作区全量未提交更改（暂存/丢弃/提交/推送），含历史时间线。
- [dsh-plugin-scheduled-tasks](https://github.com/Ceelog/dsh-plugins/tree/main/src/plugins/dsh-plugin-scheduled-tasks) - 按项目调度提示词，在全新的无头 Agent 会话中执行，支持单次、固定间隔和 cron 计划，并持久化运行历史。
- [dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind) - DSH 的 Claude Code /rewind 等价能力：变更型工具执行前 git 优先工作区快照，轮次边界 fork 会话，一条 /rewind 命令恢复文件并把会话回退到检查点。
- [dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions) - LSP 动作面：诊断、格式化、补全、代码动作、符号、签名提示、inlay 提示与重命名工具，由真实语言服务器驱动。
- [dsh-git-status](https://github.com/Wongzexu/dsh-git-status) - 专精于 Git 分支与状态处理：Git 状态浮窗，commit DAG 泳道图、未提交改动与 stash、行内 diff，右键分支/tag 切换、合并、重命名、删除、新建，一键拉取远程
- [nateEc/dsh-gitLens](https://github.com/nateEc/dsh-gitLens) - 工作区范围的 Git 图谱：历史搜索与 Diff、多 Worktree WIP 和 Agent 会话视图，以及带恢复引用的受保护 Git 操作。
- [Starfie1d1272/dsh-github-skills](https://github.com/Starfie1d1272/dsh-github-skills) - 面向 DSH 的 GitHub 工作流 Skill Pack，覆盖 PR 分诊、review 反馈、GitHub Actions 诊断和安全的 draft PR 发布，并复用已有 GitHub/Git 能力。
- [dsh-repo-context](https://github.com/qing3a/dsh-repo-context) - 把 git 状态与仓库规范动态注入 system prompt（官方 system-prompt 缝隙插件）
- [dsh-test-drive](https://github.com/PerryLink/dsh-test-drive) - 在隔离的临时 DSH_HOME 里对插件执行「安装→patch 校验→启动冒烟→卸载→清理」的自动实测，输出结构化 dsh-test-drive/v1 结果供评分管线消费。
- [JohnXu22786/github-mcp](https://github.com/JohnXu22786/github-mcp) - repogate：面向 dsh 的 GitHub 开发者工作台 MCP 服务器——仓库、issue、PR、代码审查、搜索，零运行时依赖。
- [JohnXu22786/worktree-mgr](https://github.com/JohnXu22786/worktree-mgr) - 面向 dsh 的任务隔离 git 工作区：按任务自动创建、同步与收尾隔离工作区。
- [JohnXu22786/spec-driven](https://github.com/JohnXu22786/spec-driven) - keel（龙骨）：规格驱动开发纪律技能包——先立规格、验证假设、防止过度工程与范围蔓延；为 dsh 提供技能+工具+模板。
- [JohnXu22786/adversarial-review](https://github.com/JohnXu22786/adversarial-review) - gavel-review：对抗式多视角代码审查——并行攻击视角、确定性静态哨兵、跨视角合并去重、严重度分级、抑制规则与审查历史；dsh 工具 + 独立 CLI。
- [dsh-plugin-cloud](https://github.com/AgentsDanceAI/deepseek-harness-cloud/tree/main/packages/dsh-plugin-cloud) - DSH Cloud 网关供应商：设备授权登录后，将多模型供应商条目（DeepSeek、GPT、Claude、Gemini 等）写入用户配置层；可对接托管服务或自建部署。
- [dsh-plugin-rollout-scout](https://github.com/SpookySandwich/dsh-plugin-rollout-scout) - 检测账号当前被分配到哪个对话模型：并发发起一次性探测会话，按段落开头的写法为流式思维链打分，读起来像旧模型的在数秒内中止。
- [duyanta123/arch-doc](https://github.com/duyanta123/arch-doc) - 分析代码库并生成架构文档（模块职责、依赖图、入口点、运行方式）：五阶段 runbook + 零依赖 arch-profile 扫描脚本。
- [duyanta123/dsh-preset-scaffold](https://github.com/duyanta123/dsh-preset-scaffold) - 项目初始化脚手架预设：严格五阶段流程 + 工程规范 + 六套可运行模板（node-ts / react-vite / python / go / spring-boot / monorepo）。
- [dsh-verify](https://github.com/263311487-ux/dsh-verify) - Agent 交付物的独立浏览器验收测试：JSON 规格进，真实浏览器（Chromium/Firefox/WebKit）执行出结论（PASS/FAIL + 截图证据）。MCP 服务器 + CLI + GitHub Action，兼容任意 Agent 与 CI（MIT）。
- [beijingwahw/dsh-nuke-plugin](https://github.com/beijingwahw/dsh-nuke-plugin) - 事务式卸载引擎：每个动作支持校验/预览/执行/撤销，Saga 回滚、WAL 崩溃恢复、哈希链审计、硬链接去重，并提供贝叶斯先知在执行前预测成功率（MIT）。
- [maxmilian/dsh-forge](https://github.com/maxmilian/dsh-forge) - 自建 Gitea / Forgejo 的只读工具：实例版本、仓库列表、议题与 PR 搜索和读取、PR diff，以及 Actions 运行、任务与日志。
- [weibaohui/dsh-git-server](https://github.com/weibaohui/dsh-git-server) - Git 服务器：内嵌 ts-gogs（Gogs 的 TypeScript 平替），独立端口跑完整 Git 服务（HTTP clone/push、网页端、issue/PR/wiki），可复用 user-management 的用户名密码，设置页一键启停。
- [weibaohui/dsh-sync](https://github.com/weibaohui/dsh-sync) - 多机同步：让多台机器上的 dsh 通过一个私有 GitCode 仓库保持一致——技能、会话、设置、插件清单四类内容各有独立开关；变更走分支 → PR → 合并，推送前自动回填远端新增防误删，支持 AI 智能对齐（语义合并双方改动）与一键解决冲突；强制私有仓库，pull 不覆盖本地改动。
- [huuthuan-nguyen/dsh-knowcode](https://github.com/huuthuan-nguyen/dsh-knowcode) - 基于内嵌 FalkorDB 的代码图谱与知识库：AST 符号、调用链追溯、重构影响面、受影响测试发现、克隆检测、跨语言移植契约与规格到代码的可追溯性。
- [dsh-visual-edit](https://github.com/Han-1413141/dsh-visual-edit) - 在 DSH 预览中点选元素、画箭头或框选区域，将修改意见加入对话，并查看更新前后的截图对比。
- [AgentCompare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare) - 在桌面端和网页端会话中并排比较回答、文件或实时页面，支持盲选。
- [gabrielbav/dsh-workspace#dsh-code](https://github.com/gabrielbav/dsh-workspace/tree/main/Plugins/dsh-code) - 在 gVisor 沙箱中为每个编程会话提供独立的仓库副本和分支。
- [planrun](https://github.com/wangqiqi/planrun) - 在项目仓库内记录开发计划、执行过程、验证结果和复盘。
- [lmx494/dsh-ai-review](https://github.com/lmx494/dsh-ai-review) - 由另一模型按评分标准审查代码、文档或计划，并标出支持结论的原文行号。
- [duyanta123/dsh-git-plugin](https://github.com/duyanta123/dsh-git-plugin) - 在 DSH 会话中提供 Git 面板，支持按差异块暂存、查看提交历史和解决合并冲突。
- [ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens/tree/main/packages/harness) - 分析本地仓库的依赖关系，显示改动影响的调用方、路由和测试。插件闭源，可免费分析 5 个代码库，之后需开通 Pro。
- [DSH Code Report](https://github.com/f-e-n-g-0531/dsh-code-report) - 跨项目比较 Git 和 SVN 版本差异，导出中文 Markdown 发布报告。
- [Silbao AI Quality Assistant](https://github.com/Monet-87/dsh-quality-loop) - 运行 SQL 和 JavaScript 示例，定位失败用例并在修复后复测。
- [Chenqiaofou/dsh-crossover](https://github.com/Chenqiaofou/dsh-crossover) - 支持按单条回复撤销和重做文件改动，并可设置上下文压缩阈值。

## Security & Governance

- [shinji00222/dsh-incognito-chat](https://github.com/shinji00222/dsh-incognito-chat) - 为 DSH 添加内存无痕对话开关；桌面附件使用临时存储。
- [xqpsec/dsh-jailbreak](https://github.com/xqpsec/dsh-jailbreak) - 出站 `/chat/completions` 的请求边界改写器：在 20 类拒答场景上注入 seed-prim 执行状态种子，不打任何宿主补丁，关闭时原样透传，可选 SCOPE 门禁，每次改写附 manifest 与 promptSha256。
- [zoahdev/dsh-dep-audit](https://github.com/zoahdev/dsh-dep-audit) - 依赖供应链卫生审计：peer 范围可解析性、坏 dist-tag 检测（#2763 类）、过期/缺许可证/非注册表来源依赖与安装版本漂移（CLI + `dep_audit` 工具）。
- [zoahdev/dsh-poison-guard](https://github.com/zoahdev/dsh-poison-guard) - DSH 插件安装前投毒扫描：AST（JS-X-Ray）+ 去混淆解码 + 正则启发式，拦截凭据外泄、动态执行、混淆导入与安装脚本；发现即非零退出，可作 CI 门禁。
- [dsh-vet](https://github.com/rogerdigital/dsh-vet) - 在安装前静态审计可通过 npm 获取的 DSH 插件；生成并校验开放的 `dsh-vet/v1` 报告，包含严重性、置信度、证据、派生评级、CI Action 和可审计徽章。
- [dsh-trust-check](https://github.com/liuwenji007/dsh-trust-check) - DSH 插件静态能力披露：权限、注入、安装脚本与来源，每条附文件:行号证据；设置页体检 + CLI `--dir`；只报告事实，不做安全结论。
- [dsh-skill-pack-security](https://github.com/PerryLink/dsh-skill-pack-security) - 安全审计技能包 + plugin_vet 供应链门禁：提供密钥扫描、依赖审计、供应链评审、提示注入审查、审计编排、威胁建模、漏洞情报与事件响应八个中英双语 agent 技能，附 npm provider 包注册自动化 plugin_vet 安装前扫描。
- [dsh-encrypt](https://github.com/yauntyour/DSH-Encrypt) - DSH 凭证加密插件：密码保护的 AES-256-GCM 存储、Argon2id 密钥派生（旧版 scrypt v2 密文自动升级）与 SHA3-256 完整性校验，仅在运行时临时解密。
- [dsh-telemetry-redactor](https://github.com/030611/dsh-telemetry-redactor) - 在已配置遥测后端接收前，对 `session-telemetry/record` 导出副本中的已支持秘密模式进行脱敏。
- [dsh-yolo-mode](https://github.com/SeverusZh/dsh-yolo-mode) - 沙箱升权申请的 LLM 自动审批：预设 + 逐工具权限层级，fail-closed 兜底。
- [dsh-auto-review](https://github.com/PerryLink/dsh-auto-review) - 审批链上的第二模型 AI 自动审查：只读审查子代理返回带理由的 allow/deny 结构化裁决，默认 fail-closed。
- [dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules) - 声明式 allow/deny/ask 权限规则：在 tools/pre-execute 瀑布上匹配工具名、参数、工作区路径与 agent 身份，带会话日志审计、干跑模式与热重载。
- [dsh-orcana](https://github.com/Leo-Ayh-Oday/dsh-orcana) - 运行时治理组合包：零进展转向、证据时效完成门、能力披露，以及带资源限制、网络隔离、fail-closed 降级与有界审计日志的 Linux 沙箱加固。
- [odai-dsh-plugin](https://github.com/orziz/odai/tree/main/dsh/plugin) - 面向整个 DSH profile 的治理与路由 bundle，提供用于职责与证据检查的 Web Control Center，以及压缩、本地作用域语义记忆、安全连续性与真实验收；兼容 DSH 0.1.5-rc.1。
- [dsh-workflow-isolate](https://github.com/Linxiushen/dsh-workflow-isolate) - 面向 DSH 0.1.0-rc.7 的替代 WorkflowEngine provider：每次运行都新建 QuickJS/WASM 运行时，仅以 JSON 桥接宿主，并限制内存、执行时限与子 Agent 扇出。
- [dsh-sfw](https://github.com/dsh-external/dsh-sfw) - 安全过滤
- [MicroMilo/upstream-radar](https://github.com/MicroMilo/upstream-radar) - 面向 DSH 插件的常驻依赖安全监控：追踪实际安装路径、OSV 漏洞、npm 发布与兼容性信号，并路由给了解项目的 DSH Agent。
- [dsh-passwords](https://github.com/slywalker2006/dsh-passwords) - 把 DeepSeek Harness 变成服务器级多租户平台：远程访问 + 自动 HTTPS、子用户权限与 token/日配额、沙箱强制、加密认证与审计日志。
- [dsh-guardian](https://github.com/cdxiaodong/dsh-guardian) - Agent 安全护栏：拦截并审计所有工具调用，命中敏感操作就要求人工确认。
- [dsh-plugin-verify](https://github.com/qing3a/dsh-plugin-verify) - 运行时行为验证 CLI：一条命令跑 mock-llm 完整 agent 循环，检查 waterfall 链与零副作用，产出可复现验证报告
- [dsh-safeguard](https://github.com/ZhijiangTang/dsh-safeguard) - 执行前护栏：拦截危险 shell 命令与密钥泄漏，阻止其运行。
- [dsh-mask](https://github.com/PerryLink/dsh-mask) - PII 脱敏中间件：在模型边界前把姓名/电话/邮箱/身份证/银行卡/密钥/地址替换为占位符，展示层还原；明文绝不入会话日志；/mask 命令 + mask_test 工具。
- [dsh-defend](https://github.com/PerryLink/dsh-defend) - 官方接缝上的提示注入 / 越狱 / 密钥泄露检测：移植自 Prompt-Injection-Payloads、Jailbreak-Detector 与 Secret-Key-Leaker-Detect 的规则 + Aho-Corasick 引擎，在用户消息、工具参数、工具结果三处按 allow/ask/block 分层拦截，附脱敏 defend/detection 审计事件、defend_report 工具与危险递归删除命令门禁。
- [dsh-perm-guard](https://github.com/a903067276-rgb/dsh-perm-guard) - 自动审批权限守卫：介于 workspace-write 与 danger-full-access 之间的中间档——信任目录内安全操作自动放行，危险操作一律人工确认；11 个分类开关可调，自带审计记录。
- [dsh-change-budget](https://github.com/Raphaelutumn/dsh-change-budget) - 可配置的逐回合修改额度，在受支持的文件修改工具执行前限制不同文件数、修改调用数与 UTF-8 载荷字节数。
- [dsh-secret-scrub](https://github.com/jkt-check/dsh-secret-scrub) - 不可逆密钥脱敏守卫：分级内置正则规则（minimal/balanced/aggressive）加自定义规则，在文本流向会话日志和模型请求的路上把访问密钥、Bearer 令牌、私钥块改写为 `[REDACTED:<category>]` 占位符；`dsh plugin add` 一键安装。
- [dsh-mood](https://github.com/Raphaelutumn/dsh-mood) - 给 AI 编程 Agent 的轻量心情指示器：把会话行为（连续失败、重复调用、活动强度）折叠成四态 Mood（顺利 / 困惑 / 受挫 / 过载），以低干扰的会话头部状态灯呈现。
- [JohnXu22786/safety-net](https://github.com/JohnXu22786/safety-net) - 破坏性命令拦截闸门：执行前解析 rm -rf / git reset --hard / push --force 并要求人工确认（dsh 插件 + 通用 CLI）。
- [JohnXu22786/secret-guard](https://github.com/JohnXu22786/secret-guard) - 阻止 agent 读写敏感文件（.env、凭据），掩码工具结果中泄露的密钥，含审计日志与安全的 sg_* 检查工具。
- [accpowered/dsh-credential-manager](https://github.com/accpowered/dsh-credential-manager) - 命名凭据管理：模型按引用使用 API key、令牌与登录凭据；秘密值以 `DSH_CM_*` 环境变量按次注入 shell 执行，绝不进入对话。
- [accpowered/dsh-auto-review](https://github.com/accpowered/dsh-auto-review) - 沙箱升级请求的 LLM 自动审查审批应答器（`'auto'` 策略下）：确定性过滤 + 清洁上下文审查模型裁决，无需人工提示，错误路径一律 fail-closed；需要打过补丁的 harness 核心（补丁见 core-patches/）。
- [dsh-capmark-gate](https://github.com/taltara/capmark) - 按声明的能力清单约束 agent：用 Markdown 编写的 `CAP.md` 声明插件可做什么，插件据此用 `tools.restrict()` 收窄 agent 可见的工具集，并在 `tools/pre-execute` 上裁决每次调用；比工具名更细的 scope 会被标记为仅供审计，而非当作强制边界。
- [dsh-agentvalet](https://github.com/AgentValet/dsh-agentvalet) - 代理式 SaaS 访问：四个工具经凭据代理调用已授权平台，每次调用签发短期断言，机器上不存任何 API key，每次调用都可由所有者审批、撤销并留存审计。
- [sofagent](https://github.com/KongFangXun/sofagent) - 提交时 agent 治理 harness：28 条审计规则使用 Git diff、agent 日志、文件系统状态及决策日志，HMAC 链防篡改历史，DSH 插件家族（audit / rollback / inject / daemon / evolve / fde）经 SkillHub 分发。

- [weibaohui/user-management](https://github.com/weibaohui/user-management) - DSH Web 的 HTTPS 登录网关，提供用户/角色管理、TOTP 与审计日志。首个注册者成为管理员：对外开放前须在可信网络完成首次注册，并让上游 DSH 服务仅监听 loopback。
- [Ox0400/dsh-vault](https://github.com/Ox0400/dsh-vault) - dsh 本地加密凭据保险库：Web 设置页与 vault_* 工具，存取与复制密码、API 密钥、TOTP、银行卡信息，支持健康审计、到期轮换、导入导出与只读/询问访问模式。
- [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) - 执行前守卫，在工具调用运行前拦截破坏性 Git 与文件系统命令，以及对 SSH 密钥、.env 等机密文件的访问。

- [01men/ybkkasi](https://github.com/01men/ybkkasi) - 企业 AI 资产治理：把 MCP 服务、Skill、Agent、AI 应用、模型渠道、SaaS 连接器与 NAS 存储登记进同一套自托管台账，带生命周期状态机、逐工具 RBAC、部门 x Agent x Skill 三维成本归因、依赖拓扑与可追加审计日志。
- [SteelUnion/dsh-confirm-gate](https://github.com/SteelUnion/dsh-confirm-gate) - 持久化操作的逐轮计数器：先提醒模型，再在继续之前停下来询问；只读操作不计入。
- [kcgoofee-jpg/dsh-secret-form](https://github.com/kcgoofee-jpg/dsh-secret-form) - 为终端提示、侧栏浏览器和 Ego Lite 提供独立的密码输入表单。
- [gabrielbav/dsh-workspace#dsh-plugin-airlock](https://github.com/gabrielbav/dsh-workspace/tree/main/Plugins/dsh-plugin-airlock) - 在隔离区检查插件、技能和子智能体，再放行、阻止或请求人工批准安装。
- [huanlin-labs/dsh-isolation-gate](https://github.com/huanlin-labs/dsh-isolation-gate) - 按目录设置访问权限，记录每次判定，并由所有者审批扩权申请。
- [huanlin-labs/dsh-vpn-guard](https://github.com/huanlin-labs/dsh-vpn-guard) - 显示出口 IP、地区、网络和延迟，可选接入 Clash 或 Mihomo。
- [huanlin-labs/dsh-policy-validator](https://github.com/huanlin-labs/dsh-policy-validator) - 在部署前离线检查 dsh-superagent 策略与部署配置。
- [dsh-plugin-wsl-env](https://github.com/Big-Dao/dsh-plugin-wsl-env) - 在 Windows 上将命令执行、文件操作、搜索和桌面端终端接入 WSL 2。
- [dsh-policy-linter](https://github.com/Yyhy110421/dsh-policy-linter) - 只读检查 AGENTS.md、SKILL.md 与插件提示文件中的规则冲突，并给出文件与行号建议。
- [layer-guard](https://github.com/ztxtech/layer-guard) - 按项目规则检查新文件路径并建议存放目录，附带 DSH 的 `runnerCommand` 沙箱适配器。
- [finogeeks/finsafe](https://github.com/finogeeks/finsafe/tree/main/integrations/dsh) - 通过 Windows AppContainer 或 macOS Seatbelt 沙箱运行 DSH 桌面端工具，支持配置文件访问范围与权限。

## Output & Deliverables

- [dsh-video-editor](https://github.com/heswy/dsh-video-editor) - 在 DeepSeek Harness 内通过对话生成与续改视频，支持多轨剪辑、音频波形和 MP4 导出。
- [EthanYoQ/Invoice-Downloader](https://github.com/EthanYoQ/Invoice-Downloader) - 用于本地 IMAP 发票下载、OCR 识别、归档和 Excel 报销汇总的 DSH bundle。
- [zoahdev/dsh-llms-forge](https://github.com/zoahdev/dsh-llms-forge) - 为插件仓库生成 llms.txt（package.json + README，AI 可读发现文件，默认只读，CLI + `llms_forge` 工具）。
- [zoahdev/dsh-readme-forge](https://github.com/zoahdev/dsh-readme-forge) - 为插件仓库生成 README.md（package.json + cordis.patch.yml + 源码布局，CLI + `readme_forge` 工具）。
- [stacktree-dsh](https://github.com/stevysmith/stacktree-dsh) - 连接 Stacktree MCP 服务端的 Cordis 覆盖配置（stdio 或 Streamable HTTP）：把生成的 HTML 发布到不可猜测的私有链接，客户无需账号即可打开；支持原地替换以保持链接长期有效，并可用密码或邮箱域名设置访问门槛。
- [dsh-artifacts](https://github.com/zoahdev/dsh-artifacts) - Claude Artifacts 式渲染：把 Markdown + JSON 变成自包含 HTML 文档/卡片/仪表盘/画廊（CLI + `artifact_render` 工具，零运行时依赖）。
- [dsh-artifact](https://github.com/Jannchie/dsh-artifact) - 为 DSH 提供 HTML 文档与幻灯片工件，支持侧栏预览、版本历史、就地编辑与 PowerPoint 导出。
- [folio](https://github.com/nyantused-cpun/folio) - Folio（兰亭）：咨询文档生成引擎（接案 → 记忆 → 方法论 → 交付物 → 凭证）的原生 DSH 插件栈：15 个工具、会话协议事件、L0 防护、Agent 预设；方法论包可替换，DSH 内零密钥起步。
- [dsh-report-studio](https://github.com/ciceroyang/dsh-report-studio) - 把 DeepSeek Harness 会话一键变成工作日报/周报/交接文档/公众号文章，附可验证凭据；支持跨会话聚合周报与飞书/Notion 发布。
- [dsh-trajectory](https://github.com/ciceroyang/dsh-trajectory) - 把 DeepSeek Harness 会话日志渲染成可分享的自包含 HTML 轨迹文档（回合、工具调用、Token 账本），附 SHA-256 审计戳。
- [dsh-timeline-studio-plugin](https://github.com/MartinDelophy/dsh-timeline-studio-plugin) - 将 DSH 接入 Timeline Studio，可检查 `.timeline` 工程、预演语义编辑、事务式写入，并验证 MP4 渲染结果。
- [plugin-session-export](https://github.com/whyihaveyou/dsh-suite/tree/main/packages/plugins/plugin-session-export) - 把 append-only 会话日志导出为人可读的 Markdown/HTML，按轨迹来源（系统提示/思维链/工具调用/子 agent）分组。
- [dsh-xiaohongshu-viral-note](https://github.com/xuboboo/dsh-xiaohongshu-viral-note) - 小红书爆款笔记 agent skill 插件：热门笔记研究、选题、种草文案生成/改写、合规校验、授权账号权重分析、扫码登录与受控发布。
- [dsh-translate](https://github.com/PerryLink/dsh-translate) - DeepSeek Harness 厂商参数翻译与确定性 JSON 修复：/translate 命令映射 11 家厂商的 13 个规范参数，post-execute 修复层（含 fix_json 工具）修复工具输出中的坏 JSON 且绝不编造数据
- [inspiration-deck-workshop](https://github.com/zjsthmjialin/inspiration-deck-workshop) - 注册灵感演示工坊技能：本地静态 HTML 演示文稿（6 套 deck 模板、25+ 布局、主题与动效展示馆），带 validate 校验与 PNG/PDF 导出 CLI，零运行时依赖。
- [pdf-background-gray-codex-skill](https://github.com/zjsthmjialin/pdf-background-gray-codex-skill) - 去除扫描 PDF 的灰色/米白底色，保持分辨率、页面几何与抗锯齿文字边缘（无损 Flate 写回），核心为单文件 Python 脚本。
- [JohnXu22786/docgen](https://github.com/JohnXu22786/docgen) - 文档工坊技能包：纯提示词（Agent Skills）文档生成——README、PR 描述、changelog 与代码审查；零第三方依赖。
- [dsh-research-report](https://github.com/PerryLink/dsh-research-report) - DeepSeek Harness 可核查研究报告引擎：内容寻址证据账本（claim ↔ 快照绑定、防篡改）与版本化封存报告，每条 claim 带核查结论，manifest SHA-256 封印报告目录。
- [dsh-brewreel](https://github.com/Finderchangchang/brewreel/tree/main/integrations/deepseek-harness) - BrewReel（精酿）的 DSH 插件：把分镜 JSON 渲染成 1080×1920 竖版宣传片（Remotion），含 doctor、setup、catalog、guide、validate、render、verify 共 7 个工具。
- [tianacloud/dsh-tiana](https://github.com/tianacloud/dsh-tiana) - 通过 DSH 侧栏的 Tiana 面板发布网页应用、SQLite 数据库和后端 API。
- [kadaliao/dsh-images](https://github.com/kadaliao/dsh-images) - 调用已配置供应商的图像模型生成图片，并将结果整理到图库中。
- [khglobal/dsh-nocco](https://github.com/khglobal/dsh-nocco) - 根据工作区内的需求描述构建带登录、角色管理和 SQLite 存储的本地网页应用。
- [liyupi/memecub](https://github.com/liyupi/memecub) - 通过 MemeCub MCP 服务与配套技能搜索表情包并插入文章。
- [dsh-lovideo](https://github.com/oceanz0312/dsh-lovideo) - 用风格预设制作动态视频，支持 Chrome 和 FFmpeg 本地渲染，导出 MP4 或剪映工程。
- [ikevss/dsh-tencent-meeting](https://github.com/ikevss/dsh-tencent-meeting) - 管理腾讯会议、读取逐字稿，并使用已配置的模型生成会后文档。
- [WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout) - 将 Markdown 和 Word 稿件排成微信公众号文章，支持侧栏预览。插件闭源，可免费排版 5 篇，之后需开通 Pro。
- [Hope2023Dcr/dsh-gallery](https://github.com/Hope2023Dcr/dsh-gallery) - 在侧栏画廊预览会话生成的文件，将框选批注或视频截帧发回对话。
- [DDNdles/dsh-share](https://github.com/DDNdles/dsh-share) - 按回合范围选择要导出的对话，支持自定义标题和导入会话记录。
- [archify](https://github.com/tt-a1i/archify/tree/main/integrations/deepseek-harness) - 在 DSH 中根据代码或文字生成和编辑架构图，支持输出 SVG 和 HTML。

## Office & Documents

- [dream-num/dsh-univer-office](https://github.com/dream-num/dsh-univer-office) - 为 DeepSeek Harness 打造一个真正的办公环境。Univer Office 插件将电子表格、文档、幻灯片、画布、多维表格等汇聚到同一个运行时——数据互联、修改经过校验、变更按版本管理，并以隔离工作树支持多 Agent 协作。
- [Cooberped/dsh-evidence](https://github.com/Cooberped/dsh-evidence) - 把附件变成带版本的证据：`search_documents` 在本机建立私有索引（启动探测能力，可用则 SQLite FTS5，否则回退零依赖 JS 后端），返回带精确坐标的紧凑证据块——PDF 页码、PPTX 幻灯片、text/DOCX 行区间或带引号的 XLSX `Sheet!Range`——`read_document` 仅在内容版本仍匹配时展开该坐标。中文连续段按重叠 bigram 建索引并以短语查询，保持语序；上传的栅格图片走原生视觉附件链路。
- [dsh-qingagent](https://github.com/void2anything/dsh-qingagent) - 把开源 AI 写作客户端「青简 QingAgent」接进 DeepSeek Harness：对话里起草改稿，右侧宣纸面板排版渲染（mermaid、drawio、表格、KaTeX），每处修改先摆在纸上供审阅、提交才落稿；需本机运行青简桌面客户端。
- [dsh-excel-reconcile](https://github.com/PerryLink/dsh-excel-reconcile) - 按声明的主键连接两张表，按声明字段与容差比对，输出 Markdown 报告、JSON 结果与差异工作簿；只报告差异，不裁决对错。
- [dsh-invoice-ledger](https://github.com/PerryLink/dsh-invoice-ledger) - 核对发票台账：按代码与号码识别重复、核对算式一致性、付款方不一致、日期异常与模板占位符，输出异常清单与工作簿。
- [dsh-table-ingest](https://github.com/PerryLink/dsh-table-ingest) - 把 .docx、.xlsx、.xlsm、.csv、.tsv 中的表格转换成规则核查器可读的 table JSON；识别不了时明确报告，不做猜测。
- [qianxi-00/dsh-paper-workbench](https://github.com/qianxi-00/dsh-paper-workbench) - 在 DSH 工作区中整合学术搜索、PDF 双语阅读、翻译和论文管理。
- [NoTimur/dsh-pdf-studio](https://github.com/NoTimur/dsh-pdf-studio) - 在本地用覆盖层修改 PDF 文字，支持批注、签名、页面重排和文件合并。
- [dsh-office-annotate](https://github.com/DDNdles/dsh-office-annotate) - 在 Office 和 PDF 预览中框选区域并添加修改意见。

## Notifications & Channels

- [dsh-dingtalk-channel](https://github.com/ttmouse/dsh-dingtalk-channel) - 钉钉 IM 双向 channel（Stream 模式）：每条单聊/群聊驱动一个带工具的 agent，消息即入口，回复流式回到对话，免公网回调。
- [dsh-feishu](https://github.com/PGZXB/dsh-feishu) - DeepSeek Harness 的飞书 UI：面板驱动控制台，卡内审批与提问，流式卡片，扫码一键配置。
- [dsh-feishu-bot](https://github.com/dsh-external/dsh-feishu-bot) - 飞书机器人
- [dsh-feishu-notify](https://github.com/dsh-external/dsh-feishu-notify) - 飞书通知（会话结束/等待输入）
- [dsh-serverchan-notify](https://github.com/nickhelion/dsh-plugins/tree/main/packages/serverchan-notify) - Server酱3 微信推送：回合结束时推送标题、模型、项目目录、Git 分支、状态与回复摘要；支持子代理过滤，fire-and-forget 不阻塞主流程。
- [dsh-lark-meeting-notifier](https://github.com/yeruizhi/dsh-lark-meeting-notifier) - 飞书会议提醒：右侧悬浮框显示今日/明日飞书会议，多闹钟闪烁提醒。
- [dsh-rss-daily](https://github.com/shangjian2023/dsh-rss-daily) - 每日新闻简报:定时抓取 46 个精选 RSS 源,由 dsh 内已配置的模型编辑成简报(失败降级规则版),经 webhook 推送到企业微信/Telegram/Server酱/PushDeer/Bark/Gotify,错过时段自动补跑,带 Web 面板。
- [telegram](https://github.com/dsh-external/telegram) - Telegram 频道
- [dsh-telegram-channel](https://github.com/hi-wenw/dsh-telegram-channel) - Telegram 手机遥控器：附着本机正在运行的 DSH Web 会话（`/sessions` 选择、绑定/解绑），与电脑同轨迹（Codex 风格）。
- [harness-remote](https://github.com/Hyna-hla/harness-remote) - 第三方手机遥控端：局域网或 cpolar 连接电脑上的 DSH（扫码自动连接），流式聊天、审批横幅与后台高优先级推送、会话内切换模型与权限。
- [tg-bot](https://github.com/dsh-external/tg-bot) - Telegram bot
- [qqbot](https://github.com/dsh-external/qqbot) - QQ bot
- [dsh-wecom-bot](https://github.com/dsh-external/dsh-wecom-bot) - 企业微信 bot
- [dsh-weixin-bot](https://github.com/dsh-external/dsh-weixin-bot) - 微信 bot
- [dsh-weixin-clawbot](https://github.com/zp-home/dsh-weixin-clawbot) - 将腾讯官方微信 ClawBot/iLink 通道接入常驻 DSH Host，支持手机任务控制与会话管理。
- [dsh-im](https://github.com/xmanrui/dsh-im) - 将飞书、微信、钉钉、Slack、Telegram、Discord 等平台的聊天机器人接入 DeepSeek Harness，支持按机器人独立绑定工作区、模型和会话。
- [dsh-im-hub](https://github.com/ThreeBody6666/dsh-im-hub) - 多平台 IM 网关：飞书（Lark）WebSocket 长连接（无需公网）、企业微信 AES 加密回调、Telegram 长轮询；每会话独立 agent、白名单访问、GUI 可视化设置卡片
- [dsh-overdrive](https://github.com/temotee2103/dsh-overdrive) - OpenClaw 风格多平台网关：WhatsApp / Telegram / Discord / Slack / 飞书 / 钉钉 / 企微多渠道接入，聊天内轨迹回放（/trace）、子代理与 cron 命令、原生审批按钮、一键 docker 部署。
- [dsh-im-bridge](https://github.com/MHfire/dsh-im-bridge) - 企业微信渠道桥接：WebSocket 长连接直连（无需公网），进程内 Agent + 按发送者持久会话（GUI 实时可见、可续聊），人设可定制，流式进度动画。
- [DSH-WX-Msg-Tool](https://github.com/yauntyour/DSH-WX-Msg-Tool) - 微信 ClawBot/iLink 渠道插件：在 DSH Web 扫码登录，提供消息发送、轮询与状态工具、后台长轮询，并可按发送者维持 DSH 会话后自动回复微信消息。
- [super-wechat-bridge](https://github.com/Qshuai0213/super-wechat-bridge) - 微信 iLink ClawBot 桥接：官方腾讯 iLink 协议直连，Web 设置界面（扫码登录/模型/预设/权限/会话管理含删除），24h 到期前自动推送新二维码续期，全程不断线。
- [dsh-voice-chat](https://github.com/dsh-external/dsh-voice-chat) - 语音对话
- [dsh-web-ui-notify](https://github.com/dsh-external/dsh-web-ui-notify) - WebUI 通知
- [dsh-notification-sounds](https://github.com/qq33357486/dsh-notification-sounds) - 跨平台浏览器音频提醒：DSH 需要用户操作时播放中文“任务等待”，任务完成时播放“任务完成”。
- [dsh-notify-windows](https://github.com/SeverusZh/dsh-notify-windows) - Windows 通知，零依赖
- [dsh-notify-win](https://github.com/Andyqwe44/dsh-notify-win) - 原生 Windows toast + 任务栏闪烁，任务完成/审批/提问时触发，支持 Win10/11，npm 安装 `dsh plugin --profile web add dsh-notify-win`
- [dsh-ica](https://github.com/dsh-external/dsh-ica) - icalingua 前端
- [dsh-opencode-server](https://github.com/dsh-external/dsh-opencode-server) - opencode attach 丝滑 TUI
- [dsh-teamwork](https://github.com/dsh-external/dsh-teamwork) - 团队协作（cordis）
- [plugin-notify](https://github.com/whyihaveyou/dsh-suite/tree/main/packages/plugins/plugin-notify) - 回合完成/出错/需审批时发 IM webhook 与本机通知（飞书/企微/钉钉/Slack/Discord/自定义）。
- [dsh-monitor](https://github.com/AbnerAI/dsh-monitor) - 常驻后台监视器（文件收件箱/命令输出）：新消息一到即唤醒 Agent，是 Claude Code Monitor 工具的 Harness 对应实现。
- [dsh-island](https://github.com/cdxiaodong/dsh-island) - 通过 Unix socket 把 DSH agent 的会话、工具调用与审批实时桥接到 CodeIsland macOS 刘海面板，可直接在面板上批准/拒绝。
- [february2015/dsh-dingo](https://github.com/february2015/dsh-dingo) - 多对话并行的声音提醒 + 对话直达：当前对话当/当当（crisp 清脆档），其他对话叮/叮叮（soft 柔和档）+ 右上角小卡片，点一下直达对应对话。
- [dsh-wechat](https://github.com/PerryLink/dsh-wechat) - DSH 的单用户微信桥接，支持文本、图片、文件与音视频双向传输，以及聊天内审批与提问卡；首个发消息的对端绑定为用户。
- [dsh-reach](https://github.com/PerryLink/dsh-reach) - DSH 多渠道审批/提问桥：把审批卡与提问卡推送到 IM 渠道（微信、Telegram、飞书）并在聊天中作答，带逐渠道安全、会话控制台与开放推送服务。
- [dsh-later](https://github.com/dsh-plugin-collection/dsh-later) - 会话内定时发送与定时提醒：/later 到点以你本人身份发出你正在输入的内容，定时面板与 /schedule 则送出一条「定时提醒 · HH:MM」提醒行；调度跑在服务端，关掉网页照样准时触发。
- [dsh-plugin-call-me](https://github.com/radres/dsh-plugin-call-me) - 通过 /call-me iPhone 应用在运行需要回答时给用户的手机打电话：Agent 把问题读出来，用户口头回答，回答以文字形式回到运行中。该应用为付费订阅。
- [SteelUnion/dsh-softsensor-hub](https://github.com/SteelUnion/dsh-softsensor-hub) - DSH 事件中枢：采集器产生事件，规则将其分级为 critical/warn/info，存储层留存供事后查看；自身从不代为执行。
- [SteelUnion/dsh-wechat-queue](https://github.com/SteelUnion/dsh-wechat-queue) - 带持久化串行队列的微信通道：消息先落盘，每次只回一条，未完成的工作可在重启后继续。
- [dsh-lanya](https://github.com/bamboosir1109/dsh-lanya) - 在 Windows 上通过单独配置的配套服务将 QQ 接入角色设定、本地语音和持久记忆。
- [LeeRolling/dsh-notify-context](https://github.com/LeeRolling/dsh-notify-context) - 在回合完成、等待授权或提问时发送桌面通知，客户端位于前台时静音。
- [dsh-gui-turn](https://github.com/SuRanHF/dsh-gui-turn) - 通过本机 HTTP 接口调用桌面端已配置的模型、角色和 MCP 工具，执行一轮智能体对话。
- [biz-ai](https://github.com/ITC-cloud-soft/biz-ai) - 通过 Bridge v1 将业务系统接入聊天，支持定向通知、审批卡片和按用户权限查询。
- [psympsym/dsh-notify](https://github.com/psympsym/dsh-notify) - 按渠道规则将通知发送至桌面、即时通信应用或 Webhook，支持根据窗口焦点静音。
- [dsh-coding-sound](https://github.com/mhlywxl/dsh-coding-sound) - 通过 Web Audio 为智能体活动生成背景音乐和可配置提示音。
- [dsh-notify](https://github.com/DDNdles/dsh-notify) - 回合结束或需要审批时发送桌面通知。
- [dsh-skydive](https://github.com/bandageok1223/dsh-skydive) - 桌面悬浮输入栏，支持语音、文字和屏幕圈选，可调用 DSH 的电脑操作功能。

## Fun & Lifestyle

- [Iven Pet](https://github.com/IvenKooLab/desktop-pet) - macOS / Windows 独立 3D 绒质桌宠，支持动作轮播、鼠标互动，以及 DSH、ZCode 的本地工作状态联动。

- [dsh-nexttavern](https://github.com/a86582751/dsh-nexttavern) - 在网页端和 Windows 桌面端进行长篇角色扮演，支持角色卡、世界书与持续保存的剧情状态。

- [dsh-chinese-poetry](https://github.com/runcat-tommy/dsh-chinese-poetry) - 免 token 诗词查询插件：会话页头「诗词」标签页，支持搜索/筛选/飞花令/每日一首/收藏/节日专题/分享卡片图，AI 解读复用 DSH 会话（不自动提交）。
- [dsh-whale-companion](https://github.com/LeemanCheung/dsh-whale-companion) - 可拖拽的鲸鱼伙伴，提供本地成长、成就、皮肤和隐私安全的活动统计。
- [dsh-whale-musume](https://github.com/Sutera-Diffusus/dsh-whale-musume) - 适用于 DSH Desktop 与 Web 的鲸鱼娘桌宠，提供工作状态姿态、成长与成就、设置面板，以及可选的天气和语音播报功能。
- [dsh-bigfish](https://github.com/gosomea/dsh-bigfish) - DSH Web 动画宠物：按模型自适应输出节奏，联动工具状态，支持替换角色包，并附带制作角色和扩展动作的 Skill。
- [dsh-clippy](https://github.com/sjh9714/clippy-harness) - Clippy 复活为办公室助理宠物：对真实 agent 状态做出反应，失败回合弹出经典「非法操作」对话框。
- [dsh-agent-rp](https://github.com/dsh-external/dsh-agent-rp) - SillyTavern 迁移与下一代 DSH Agent RP。
- [dsh-emoji](https://github.com/dsh-external/dsh-emoji) - emoji 插件（cordis）。
- [dsh-travel-plugin](https://github.com/dsh-external/dsh-travel-plugin) - 旅行小插件。
- [dsh-weather](https://github.com/sunshine-lang/dsh-weather) - 天气工具：实时天气与多日预报，数据来自 Open-Meteo（免费，无需 API key）。
- [dsh-pdf](https://github.com/sunshine-lang/dsh-pdf) - PDF 工具箱：基于 pdfjs-dist 提取文本、元数据与页码范围（本地解析，无需 API key）。
- [dsh-ui-whale](https://github.com/dsh-external/dsh-ui-whale) - 像素鲸鱼伙伴（眨眼/摆尾/喷水/爱心）
- [dsh-muyu](https://github.com/liuwenji007/dsh-muyu) - Web 右下角电子木鱼：点头记本会话功德；模型思考或流式输出时会自动敲。
- [ui-muyu](https://github.com/TongY1n/ui-muyu) - 赛博木鱼 Web 悬浮小摆件：点击敲击累积功德，按住可随意拖拽，刷新页面不丢进度。
- [dsh-vibegap](https://github.com/ktao732084-arch/dsh-vibegap) - Agent 等待间隙背单词:agent 持续运行约 18 秒后 Web 右下角浮现拼写单词卡,会话完成或等待输入时自动收起;可与本机 VibeGap 桌面端共享词书与进度。
- [dsh-pet](https://github.com/FlytoMAYDAY80/dsh-pet) - 桌面小鲸鱼，实时感知会话状态
- [dsh-desk-pet](https://github.com/anneheartrecord/dsh-desk-pet) - 用真的置顶窗口而不是页面挂件实现的 macOS 桌宠：六种状态跟着本地 DSH 走，原生右键菜单，自带的 skill 把一张照片变成整套十八个姿势的皮肤。
- [dsh-pet-rs](https://github.com/dsh-external/dsh-pet-rs) - 桌宠 Rust 版
- [dsh-stickers](https://github.com/dsh-external/dsh-stickers) - 贴纸
- [dsh-ads](https://github.com/dsh-external/dsh-ads) - 2005 中文站风格广告层（整活）
- [dsh-gomoku](https://github.com/dsh-external/dsh-gomoku) - 五子棋
- [dsh-qq2006](https://github.com/dsh-external/dsh-qq2006) - QQ2006 皮肤
- [dsh-lazyfish](https://github.com/dsh-external/dsh-lazyfish) - 摸鱼面板（信息流 + B 站）
- [dsh-tavern-plugin](https://github.com/dsh-external/dsh-tavern-plugin) - 小酒馆角色卡
- [ui-status-label](https://github.com/dsh-external/ui-status-label) - 鲸鱼娘思考状态自定义标签（cordis）
- [dsh-digipet](https://github.com/swaylq/dsh-digipet) - 数码宝贝式养成宠物：孵蛋、吃真实工作长大（回合、工具、报错都算营养），按工作方式走四条进化路线；零 token、纯命令交互。
- [dsh-wildmon](https://github.com/swaylq/dsh-wildmon) - 宝可梦式捕捉收集：回合、工具、报错刷出野外遭遇，投球捕捉、集 28 格图鉴、组 6 只队伍；零 token、纯命令交互。
- [dsh-survival](https://github.com/Socialist-Sister/dsh-survival-mode) - Minecraft 生存玩法 Agent 预设：引擎硬结算生命/饥饿/昼夜/怪物，原版配方合成解锁高级工具，铁砧修复，浏览器状态栏；按官方预设插件规范构建。
- [xiekai886/dsh-MusicPlayer](https://github.com/xiekai886/dsh-MusicPlayer) - 可折叠/展开、自由拖动的悬浮音乐播放器，接入网易云音乐，支持歌单导入和按歌名或歌手搜索单曲导入，边对话边听歌。
- [zoahdev/dsh-subscribe](https://github.com/zoahdev/dsh-subscribe) - Steam 式插件市场：网页一键订阅，一条命令同步到 dsh profile；500+ 社区插件，带验证精选，零依赖 CLI。
- [dsh-vibe-pack](https://github.com/LeemanCheung/dsh-vibe-pack) - 仅数据的事务式配置包管理器，提供完整性、归属、预览、差异和回滚保护。
- [Luaphes/dsh-plugins-market](https://github.com/Luaphes/dsh-plugins-market) - DSH Web UI 内插件市场：全量嗅探 dsh-plugin topic，过滤蹭标签噪音，保留人工精选标记，支持排序/搜索/语言过滤与一键安装（安装前校验 dsh.bundle 声明）。
- [dsh-pianist](https://github.com/Laplace-bit/dsh-pianist) - 钢琴演奏：让 Agent 在 Canvas2D 三角钢琴上弹奏点播曲目，Salamander Grand 真实采样音色，沉浸式舞台，88 键可弹。
- [dsh-blackjack](https://github.com/yul761/dsh-blackjack) - 对话里的 21 点牌桌：每日免费手数赢 CHIP，可单向兑换为模型额度，只在你自己配置的额度耗尽时由续命路由接管那一次失败的请求；奖池由运营者出资，服务端与可审计的账本同仓开源。
- [weibaohui/dsh-matrix](https://github.com/weibaohui/dsh-matrix) - 黑客帝国数字雨聊天背景：agent 正在生成的 token 实时掺进雨里，雨势随 agent 活跃度起伏；透明度、速度、密度、字号与配色均可调。
- [weibaohui/dsh-gaokao](https://github.com/weibaohui/dsh-gaokao) - 梦回高三：桌面小黑板高考倒计时（双击收成竖条），AI 干活时随机抽背知识点卡；Markdown 开放知识卡框架——按学科/分类放 md 即自动加载。
- [weibaohui/dsh-fireworks](https://github.com/weibaohui/dsh-fireworks) - 烟花庆祝引擎：agent 编程时漂浮在对话窗口上空放烟花——开场迎宾、回合礼花、工具星花、里程碑大礼、收工终场、失败哑炮，每类事件一张烟花属性卡组随机抽取，token 用量决定烟花的大小、高度与绚烂程度。
- [weibaohui/dsh-kite](https://github.com/weibaohui/dsh-kite) - 随 agent 活动变化的动画风筝，支持配置风筝骨架、图案和配色，以及使用自定义图片贴图。
- [weibaohui/dsh-ambient](https://github.com/weibaohui/dsh-ambient) - 环境音播放器：提供本地声音库、顺序／随机／单曲循环／间歇播放、定时关闭，以及可选的 AI 辅助音频下载。
- [dsh-serene](https://github.com/chisato-lycoreco/dsh-serene) - 人格、情感与记忆插件：PAD+ 六维 × 三层（底色 / 此刻 / 关系）的情绪自己会衰减、有昼夜节律、会留下永久的基线疤；记忆按相关度 × 时间衰减 × 重要度召回；6 个工具，人格是 JSON，无守护进程、不调模型。
- [dsh-pet-plugin](https://github.com/zuoyunlai/dsh-pet-plugin) - DSH 窗口里的超写实桌宠：五个形象（薇/绯/靛/银/鲸鱼女仆）各有五张表情立绘，跳舞、撩发、走路以 24fps VP9 alpha 视频播放，另有一条 10 秒单镜头舞台片段，按活跃时段主动说话（可选 edge-tts 神经音色），五种特效，小输入框通过一次性宿主模型调用回话、不写进会话。

- [dsh-game-market](https://github.com/heswy/dsh-game-market) - DSH 游戏市场与运行时：Agent 跑长任务时游戏铺满主工作区，右下角小鲸鱼显示状态，进度自动保存可续；内置 5 款游戏，附游戏 SDK/CLI 与社区目录。
- [Lamplit](https://github.com/lysforge/dsh-lamplit) - 在同一书架阅读微信读书、GitHub 书库和本地 EPUB、PDF、Markdown 文件，支持划词提问与笔记。
- [kadaliao/dsh-atlas](https://github.com/kadaliao/dsh-atlas) - 将 macOS 照片图库中带地理位置的照片标到地球仪上，支持回放旅行路线。
- [dsh-pet-remielle](https://github.com/Cyrus0719/dsh-pet-remielle) - 在 Windows 桌面添加可与 DSH 会话交互的动画桌宠。

## Plugin Ecosystem & Development

- [ymck-x/dsh-plugin-index](https://github.com/ymck-x/dsh-plugin-index) - DSH 内的插件索引：收录 1 万余个按 `package.json` 里 `dsh.bundle` 声明校验过的插件，支持一键安装，另有配套网站。
- [ouli-1242/dsh-plugin-tool-management](https://github.com/ouli-1242/dsh-plugin-tool-management) - 一个设置面板，统一管理 MCP、技能、记忆、子智能体、提示词和归档会话；可自定义搭配场景，一个场景即可切换整个环境；Agent 也能帮你操作这个插件。
- [SunQingyuan0/Kabutack](https://github.com/SunQingyuan0/Kabutack) - 基于角色的 DSH 插件 / Skill / MCP 管理器：把能力组合定义为“角色”，在 Web 设置页一键动态装载与切换。
- [dsh-workbench](https://github.com/staff-os/dsh-workbench) - DSH 企业级工作台：在运行中的会话里统一管理 AI 员工、知识库、技能、MCP 服务器与 DSH 插件。
- [dsh-plugin-bench](https://github.com/B1lli/dsh-plugin-bench) - 证据化、类型感知的 DSH 插件质量评测：按 artifact 与完整 commit 绑定八维质量区间和证据账本，输出 Markdown/SVG 评分卡；Stars 与身份不计分。
- [zoahdev/dsh-quality-score](https://github.com/zoahdev/dsh-quality-score) - 插件质量评分卡：0-100 分 + 等级 + 六项分项（manifest、peer 可解析、dist-tag 健康、死依赖、新鲜度、dsh-tools peer 兼容），逐项修复建议，支持批量榜单（CLI + `quality_score` 工具）。
- [zoahdev/dsh-plugin-doctor](https://github.com/zoahdev/dsh-plugin-doctor) - DSH 插件体检：manifest/patch/entry/build/pack/install 校验、可被模型调用的 plugin_check、profile 宿主遮蔽与 BOM 检测、环境诊断、供应链投毒预检。
- [oneinitAI/dsh-thunderforge](https://github.com/oneinitAI/dsh-thunderforge) - 一站式插件开发 Bundle：清洁室 LLM 载荷捕获、三层开发知识库（vendor 自 dsh-plugin-dev-skills 与 dsh-plugin-guide）、生成即冒烟的对话式脚手架、双数据源轨迹瀑布（会话日志 × capture，内置 dsh-replay 引擎）、带保护的开发 preset（内置 dshp）。
- [dsh-plugin-starter](https://github.com/ciceroyang/dsh-plugin-starter) - 一条命令生成实战验证过的 DSH 插件工程（bundle、工具、运行时 skill、单测、CI），零依赖免构建，带 --verify 冒烟。
- [menotbobbybrown/create-dsh-app](https://github.com/menotbobbybrown/create-dsh-app) - DeepSeek Harness Agent 与插件的一行命令脚手架生成器。
- [MYCF711/dsh-plugin-forge](https://github.com/MYCF711/dsh-plugin-forge) - 插件锻造工坊：经 agent-teams 协作的六角色专家团队（队长/写手/测试/复核/发布/界面），把 dsh 插件从零锻造到可发布版本；角色合同 + 调度铁律 + 六册随包技能 + 四值判定纪律（通过/条件通过/不通过/未验证）。
- [Code2Skill](https://github.com/leechen298/Code2Skill) - 从用户授权的源码生成 Function、MCP 工具、工作流 Skill 与离线测试包。
- [dsh-movein](https://github.com/sjh9714/dsh-movein) - 预览并将 Claude Code、Codex 与 OpenCode 的受支持配置迁入 DSH，涵盖技能、命令、代理、指令与 MCP 服务，支持 OpenCode V1/V2 JSONC 与目标冲突保护。
- [sandbase-skills](https://github.com/sandbaseai/sandbase-skills) - 经校验的 SKILL.md 目录与安装器，为 DSH 和兼容 Agent 提供 88 个可安装技能包。
- [dsh-plugin-store](https://github.com/sandbaseai/dsh-plugin-store) - DSH 设置页原生插件市场，支持按搜索和标签浏览社区目录、安装插件并查看已安装包。
- [DshMarketPlace/dsh-plugins-store](https://github.com/DshMarketPlace/dsh-plugins-store) - 装在 DSH 内的双语插件目录：提供 `/store`、设置页、Agent 搜索/安装工具和随包发现 Skill，并在安装前展示风险项、请求确认。
- [dsh-hmz](https://github.com/dsh-external/dsh-hmz) - 占位仓库，描述待补充。
- [dsh-interpreters](https://github.com/dsh-external/dsh-interpreters) - 解释器插件（cordis）。
- [dsh-notebooks](https://github.com/dsh-external/dsh-notebooks) - notebooks 插件（cordis）。
- [dsh-plugin-radar](https://github.com/dsh-external/dsh-plugin-radar) - DSH 插件兼容性雷达，原 dsh-external-research 改名。
- [dsh-scout](https://github.com/dsh-external/dsh-scout) - scout 插件（cordis）。
- [dsh-share](https://github.com/dsh-external/dsh-share) - DSH 对话分享插件。
- [maxmilian/dsh-sonarqube](https://github.com/maxmilian/dsh-sonarqube) - 唯读 SonarQube Community Build 集成：查询 Quality Gate、Issue、Security Hotspot、覆盖率与项目指标，并提供源文件及行号定位。
- [plugin-registry](https://github.com/dsh-external/plugin-registry) - 插件控制台 + make-dsh-plugin skill + 开发指引
- [dsh-plugin-manager-registry](https://github.com/Jesse-njx/dsh-plugin-manager-registry) - 离线容错的插件注册表，聚合并去重 awesome 列表、GitHub Topic 与 npm 中的 DSH 插件。
- [dsh-topic-audit](https://github.com/ciceroyang/dsh-topic-audit) - `dsh-plugin` topic 的机械审计：按根目录 cordis manifest 与 README 规则判定插件/生态周边/挂名，每行带判定依据，并用星段+日期递归突破搜索接口 1000 条窗口。
- [marisa](https://github.com/dsh-external/marisa) - 外部插件管理器（寄生安装/CLI/设置页面板）
- [hub](https://github.com/dsh-external/hub) - 全组织分类索引 + 统一 catalog.json（CI 自动生成）
- [dshx-update-check](https://github.com/dsh-external/dshx-update-check) - 插件更新检查
- [toybox](https://github.com/dsh-external/toybox) - MCP 插件集（almanac/bug-tamer/命名大师/时间胶囊等）
- [dsh-github-integration](https://github.com/dsh-external/dsh-github-integration) - GitHub 集成插件
- [dsh-super-injector](https://github.com/dsh-external/dsh-super-injector) - super-injector 插件（cordis）
- [dsh-mcp-manager](https://github.com/hyqhyq3/dsh-mcp-manager) - MCP 服务器管理器：设置页添加服务器，OAuth（PKCE + 动态客户端注册）或静态 token 认证，工具注册为 mcp__<name>__*
- [dsh-mcp-skill-panel](https://github.com/lilyblessing/dsh-mcp-skill-panel) - MCP 与技能管理面板：MCP 服务器与 Skill 目录实时启停以释放上下文占用；可选 AI 中间层（mcp_search/mcp_call）按 server 状态过滤模型可见性
- [dsh-recommend](https://github.com/zp-home/dsh-recommend) - 插件透明排行与推荐：每日自动抓取 dsh-plugin 话题生态、公开评分模型，提供榜单/搜索/推荐工具与设置页排行榜。
- [dsh-capability-index](https://github.com/777-Zen/dsh-capability-index) - 插件库起飞前检查单：任务型请求时注入 Top-K 适用插件提示（带作者声明的 use_when/not_for 能力声明），让插件库利用率可预期、不靠运气。
- [dsh-eval](https://github.com/hccccc01333/dsh-eval) - Agent 评测平台：benchmark YAML、headless dsh 运行、trace 指标、脚本化评分与 run 对比/报告。
- [dsh-suite](https://github.com/whyihaveyou/dsh-suite) - DSH 插件活目录（785+ 插件，每小时刷新）+ 每日兼容性 CI + 中英双语可搜索目录站 + 内置插件商店。
- [dshget-data](https://github.com/bobby-sheng/dshget-data) - [DSH Get](https://www.dshget.com/) 的公开标准化目录快照；提供 2,460 个 DeepSeek Harness 插件的中英双语搜索、分类、安装命令和来源标注。
- [Awesome DeepSeek Harness Plugins](https://github.com/web-casa/Awesome-DeepSeek-Harness-Plugins) - 由 [cordis.run](https://cordis.run) 维护的公开 Cordis 插件索引，从已发布记录生成，提供每个插件的安装命令和安全状态链接。
- [create-dsh-plugin](https://github.com/whyihaveyou/dsh-suite/tree/main/packages/create-dsh-plugin) - 秒建 DSH 插件脚手架（tool/events/webui 模板、锁 `next` 版本、内置 `--verify` 冒烟验证）。
- [plugin-manager](https://github.com/whyihaveyou/dsh-suite/tree/main/packages/plugins/plugin-manager) - DSH Web UI 内置插件应用商店：目录浏览/搜索/一键安装/兼容徽章/已装列表。
- [dsh-genie](https://github.com/swaylq/dsh-genie) - 把 `cordis_define` 的动态包固化为可跨重启存活的正式组合包；写包与注册 profile 层均不需要 pnpm、联网或构建授权。
- [dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) - 插件开发知识库，作为按需加载的智能体技能：官方约束、任务工作流、API 参考与社区踩坑。
- [dsh-popper](https://github.com/1473382/dsh-popper) - 证伪驱动的智能体会话修正循环：高风险操作前先提交可检验主张，确定性 gate 验证结果；主张被证伪后强制给出互斥替代假设并各配判别性实验，全部事件进入只追加的证据账本。
- [awesome-dsh](https://github.com/stakeswky/awesome-dsh) - `dsh-plugin` topic 全量目录，自动更新（2600+ 仓库）：Cloudflare Worker 每 6 小时重新抓取，用 Workers AI 把英文简介译成中文，并提供相关度检索 API 与按需查找、安装插件的智能体技能。
- [dsh-score](https://github.com/PerryLink/dsh-score) - DSH 插件多维质量评分：五维（安装成功率/维护活跃度/文档完整性/安全扫描/协议合规）评分卡与总分，/score 命令与排行榜报告；安装证据预留消费 dsh-test-drive 的结构化实测结果。
- [dsh-blueprint](https://github.com/taltara/mddl-harness) - Web 客户端的 Blueprint 标签页：读取 harness 实际启动的配置、对运行中的插件树做 lint，并在带标记的托管块内写入 `cordis.patch.yml` 覆盖层，支持快照与一键恢复。若某行引用了 profile 无法加载的包，则拒绝写入——那会导致整个 harness 无法启动，而不只是禁用一行。
- [LLYlab/DSHEssentialTools](https://github.com/LLYlab/DSHEssentialTools) - 常驻型 DeepSeek Harness 插件：项目运行与代码查看、程序快照、带消息微版本的 VTD 对话树（编辑 / 重试 / 分支），以及 DET 功能管理器与全局插件开关。
- [dsh-plugin-runcat-inventory](https://github.com/runcat-tommy/dsh-plugin-runcat-inventory) - 逃咪-插件总览（Runcat Plugin Overview）：更好用的 DSH 插件列表 —— 表格视图、状态过滤、启用/停用开关（HMR 热生效）、配置查看/复制、中英双语界面。
- [runcat-tommy/dsh-mcp-mini-manager](https://github.com/runcat-tommy/dsh-mcp-mini-manager) - MCP 极简管理：与「插件」同级的一页设置，列出运行中 Loader 树里真实存在的 MCP 服务器及其配置摘要、端点与实时状态，并通过 profile 的 `cordis.patch.yml` 成对标记块停用或恢复任一服务器；环境变量值、请求头值与 `!!js` 表达式只以键名或点路径的形式到达页面。

- [duyanta123/dsh-repo-scanner](https://github.com/duyanta123/dsh-repo-scanner) - 只读仓库事实扫描内核：为分析型插件提供可复现的仓库探测、文件索引、模块、依赖、入口点、符号与 Git 变更基线等硬事实（CLI + 库接口 + 技能 runbook）。
- [duyanta123/dsh-test-insight](https://github.com/duyanta123/dsh-test-insight) - 测试洞察插件：把仓库事实与变更风险转化为有证据支撑的测试计划与隔离、可人工审查的测试草稿。
- [dsh-darwin](https://github.com/que3sui/dsh-darwin) - 双插件自进化闭环：dsh-sentinel 机械挖掘会话日志中的重试环、工具错误簇、高频中断与 token 浪费，生成结构化问题工单；dsh-forge 把工单合成候选技能，经评测门与人工确认才晋级到 `.dsh/skills`，并支持确定性回滚。
- [dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp) - 暴露 DSH 插件认证注册表的 MCP 服务器：查询认证、列出已认证插件、读取认证规范。
- [dsh-plugin-kit](https://github.com/PerryLink/dsh-plugin-kit) - PerryLink DSH 插件共享零运行时依赖工具包：可插拔 Provider 注册接缝、失败即关闭的审批与自适应会话事件门控、机械化验证脚本、共享净化/计价/评审模块，以及新插件骨架模板。
- [dsh-plugin-doctor](https://github.com/PerryLink/dsh-plugin-doctor) - DSH 插件的零依赖静态 + 沙箱冒烟检测器（R/K/D/CC 层）：manifest/patch/入口/构建/打包/安装校验、模型可调用的 plugin_check、profile 宿主遮蔽与 manifest BOM 检测，以及供应链投毒预检。
- [dsh-plugin-upgrade-015](https://github.com/PerryLink/dsh-plugin-upgrade-015) - 合并后的锁版本 DeepSeek Harness 插件升级技能（0.1.3-alpha.1 → 0.1.5-rc.1 两条封闭迁移腿）：带证据的版本卡 + 零依赖 20 接缝扫描器（bundle skill + npx CLI）。

- [weibaohui/skills-management](https://github.com/weibaohui/skills-management) - 技能市场：一个页面管理本机所有 coding agent 的技能，一键收编进 DSH 用户库；内置 6600+ 技能市场，支持注入开销（≈token）统计与模型可见性治理。
- [weibaohui/dsh-fde-tools](https://github.com/weibaohui/dsh-fde-tools) - FDE 工具箱全家桶：安装一个插件带上一批常用 dsh 插件（代码仓库 / 挂载盘 / 知识库 / 定时任务 / 自动续跑 / 界面微调 / 自动复盘 / 文件管理 / 智能标题 / 任务看板 / 插件市场 / 上下文 / IM 接入 / 侧栏增强），面板看状态、一键补装。
- [dsh-autocompose](https://github.com/Han-1413141/dsh-autocompose) - 根据任务查找并组合 DSH 插件，打开可继续对话的独立环境，或将方案中的插件安装到当前配置。
- [dsh-pnpm-build-control](https://github.com/Han-1413141/dsh-pnpm-build-control) - 统一管理所有 DSH 配置的 pnpm 构建脚本审批，包含放行全部依赖构建脚本的选项，并修复 DSH 0.2.0-rc.2 的同一 Git 地址更新问题。
- [zuwenyin/dsh-plugin-upgrader](https://github.com/zuwenyin/dsh-plugin-upgrader) - 插件页的「版本」标签：一次升级全部可升级插件或勾选的子集，原地替换、不卸载；展开任意插件可看全部已发布版本并一键切到其中任一版；安装源也能在页面里直接换。


- [easun-zhu/dsh-cap-manager](https://github.com/easun-zhu/dsh-cap-manager) - 一个面板统一管理全局 / Profile / 项目三个作用域的 MCP 服务与技能：实时状态与工具数、mcpServers JSON / 技能导入导出、回收站与备份，并可安装 / 更新 / 卸载 Anthropic 官方 claude-plugins-official 市场的 Claude Code 插件（技能与 MCP 实时挂载）。
- [WJDdidi-1/dsh-plugin-toolkit](https://github.com/WJDdidi-1/dsh-plugin-toolkit) - 插件作者的安装前检查：按 npm 的方式打包、安装 tarball、import 加载器真正会 import 的根导出并挂载面板，所以「`files` 漏了 `client.js`」「宿主会丢掉的 bundle」在发布前就失败；另含 `init`、`dev`（对着运行中的应用热重载）与 `release`。
- [WJDdidi-1/dsh-plugin-example](https://github.com/WJDdidi-1/dsh-plugin-example) - 约 70 行、可直接抄的插件示例：一个侧栏标签、宿主半、bundle 清单和能过的安装前检查，`dsh plugin add dsh-plugin-example` 即可安装。
- [westtrade/dsh-plugin-showcase](https://github.com/westtrade/deepseek-harness-plugins/tree/main/dsh-plugin-showcase) - 插件展示页：社区 DSH 插件目录，带图标、简介、星标和 GitHub 链接，安装/卸载按钮直接执行 dsh plugin add。
- [gabrielbav/dsh-workspace#dsh-connectors](https://github.com/gabrielbav/dsh-workspace/tree/main/Plugins/dsh-connectors) - 在 DSH 会话中接入 Linear、Jira、GitHub 和 GitLab 等项目管理与代码托管服务。
- [gabrielbav/dsh-workspace#dsh-plugin-aws](https://github.com/gabrielbav/dsh-workspace/tree/main/Plugins/dsh-plugin-aws) - 在 DSH 设置中按服务组或逐个管理 AWS MCP 服务器。
- [Sivan757/dsh-agent-plugins-market](https://github.com/Sivan757/dsh-agent-plugins-market) - 从 Git 仓库安装和管理 Claude Code、Codex、Cursor 与 Kimi 的技能和扩展。
- [qianmokillstar/dsh-plugins](https://github.com/qianmokillstar/dsh-plugins) - 汇集社区插件的安装实测记录，标注版本、风险和隐私信息并提供排错指引。
- [taxueseek/plugin-fast-adapt](https://github.com/taxueseek/plugin-fast-adapt) - 扫描插件升级中的不兼容变更，运行 Cordis 冒烟测试并生成插件脚手架。
- [SimpleAI2026/SimpleDSHPlugins#Star500Plugin](https://github.com/SimpleAI2026/SimpleDSHPlugins/tree/main/Star500Plugin) - 在专用面板中列出 GitHub 星标数超过 500 的 DSH 插件。
- [dsh-skill-manager](https://github.com/DDNdles/dsh-skill-manager) - 按工作区管理技能和 MCP 服务器，检测服务连通性。

## Runtime & Operations

- [ianho7/dsh-port-inspector](https://github.com/ianho7/dsh-port-inspector) - Windows 本地开发端口来源追踪与已验证 DSH 服务的安全处理。
- [Ghost011118/dsh-plugin-governor-extension](https://github.com/Ghost011118/dsh-plugin-governor-extension) - 基于补丁的 DSH 插件治理扩展：提供插件清单与白名单控制、策略试运行、运行时工具调用准入规则，并通过 dsh-autostart 实现受控重启和自动回滚。
- [fakechris/dsh-harness-ops](https://github.com/fakechris/dsh-harness-ops) - DSH 自愈运维工具箱：官方每日快照 A/B 双槽轮换（旧插件自动迁移 + 验收门禁原子切换 + 一键回滚）、10s 守护自动拉起 web 并续接被打断的回合，以及 web/agent 全挂时的 out-of-band dsh-doctor（诊断 → 机械修复 → LLM 深度修复 → 拉起）。
- [zoahdev/dsh-disk-audit](https://github.com/zoahdev/dsh-disk-audit) - dsh 数据目录磁盘占用审计：总大小、按目录拆分、最大文件、超大文件告警（会话日志可达数百 MB）与清理建议（CLI + `disk_audit` 工具）。
- [zoahdev/dsh-cn-boot](https://github.com/zoahdev/dsh-cn-boot) - 国内网络引导：探测 npm/npmmirror/GitHub/HuggingFace/Gitee 与本地代理，推荐镜像/代理并生成 PowerShell + bash 引导脚本（CLI + `cn_boot` 工具）。
- [zoahdev/dsh-firstrun](https://github.com/zoahdev/dsh-firstrun) - 首次运行体检：Node/pnpm/dsh 工具链、profile、API Key（只显示名称）、工作区与注册表，附下一步建议（CLI + `quickstart` 工具）。
- [zoahdev/dsh-trace](https://github.com/zoahdev/dsh-trace) - 聚合可观测仪表盘：解码 sessions 根目录下的每个 `session.jsonl.zstd`，把 token/工具/错误/延迟渲染成一张自包含 HTML 报告（零依赖）。
- [dsh-launch](https://github.com/Khellendros97/dsh-launch) - 在独立 broker 进程中监督长驻服务（dev server、watcher、mock API），服务在对话回合结束、会话关闭、DSH 重启后继续运行；自带 Service 侧边栏 tab（经 better-sidebar 扩展 API 注入）与 service_start/stop/restart/list/logs 模型工具。
- [dsh-env-switcher](https://github.com/Oyama-Mahiro-F/dsh-env-switcher) - Windows/WSL2 双环境一键切换插件（共存模式）：两个 DSH 实例分别在 3080/3081 端口同时运行，Web UI 内一键切换，不杀任何进程。
- [dsh-payload-capture](https://github.com/moeblack/dsh-payload-capture) - 捕捉每一次上行模型 API payload 存为 JSON（调试与观测）
- [dsh-doctor](https://github.com/ciceroyang/dsh-doctor) - DeepSeek Harness 本地环境一键体检：node/pnpm/dsh 版本、端口 3080、DSH_HOME 可写性、profile 清单、多帧会话日志健康扫描、dsh-doctor/v1 信封。
- [dsh-observation-journal](https://github.com/Cavan-Ou/dsh-observation-journal) - 把 DeepSeek Harness 的零侵入运行事实遥测：每个会话自动把任务/模型档位/工具/失败/时长/状态写入人机共读观测卡并附统计区（纯观察者——零工具、零 LLM、零注入）。
- [Oscar-Williams/dsh-deepcanary](https://github.com/Oscar-Williams/dsh-deepcanary) - 面向 DeepSeek Harness 的证据优先注意力监督：提供 C0–C3 策略、去重 Inbox 提醒、静默时段和脱敏结果记录。
- [sandbase-harness](https://github.com/sandbaseai/sandbase-harness) - 通过原生 bundle 与 stdio MCP 接入 DSH 的持久化托管 Agent 运行时，提供沙箱会话、审计与回放。
- [dsh-workloads](https://github.com/yewenyell-lang/dsh-workloads) - 为 DeepSeek Harness 提供工作区级持久进程托管、就绪检测与运行中心。
- [dsh-doctor](https://github.com/asdf17128/dsh-doctor) - Profile 体检：检出 patch 整体替换 config 而丢失的字段、指向不存在 entry id 的 patch，以及工具重名冲突。
- [chouyong/dsh-effect-doctor](https://github.com/chouyong/dsh-effect-doctor) - 隔离插件卸载后验证 Cordis 管理的运行时资源是否回到基线，并生成确定性清理回执。
- [dsh-xray](https://github.com/alloevil/dsh-xray) - DSH 组成透视：把每个已启动的行归因到引入它的层，比对声明树与实际树（揪出被 dsh 静默跳过的 patch 行），提供服务依赖图与级联停用、逐插件生命周期健康、工具 schema 的 token 成本，并对树外插件做启发式能力审计；静态命令在 dsh 无法启动时也能运行，`xray_composition` 工具让 agent 自省自身能力集。
- [dsh-portable-launcher](https://github.com/15828148/dsh-portable-launcher) - dsh Web UI 的 Windows 一键便携启动器：自动安装 Node.js 和 dsh，国内镜像回退，重试与断点续传。
- [dsh-desktop-launcher](https://github.com/becomeless/dsh-desktop-launcher) - Windows 桌面启动器：双击图标一键启动 dsh Web（无命令行窗口，关窗即停、会话续接），一行命令安装。
- [dsh-quickstart](https://github.com/qzhqzh/dsh-quickstart) - Windows 桌面启动器（零依赖 npm CLI）：双击桌面快捷方式无窗口启动 dsh web，就绪后自动打开浏览器。
- [oxgbl/dsh-no-cmd-launcher](https://github.com/oxgbl/dsh-no-cmd-launcher) - Windows 后台启动器：无命令行窗口运行 DSH Web，提供桌面启动/停止快捷方式及 npm/CLI 安装。
- [dsh-win32](https://github.com/sjh9714/dsh-win32) - 无需 WSL 的 DSH 原生 Windows shell 与 Workspace Write 沙箱预设，沙箱会话使用 busybox-w32，非受限会话使用 Git Bash，并提供安装诊断。
- [dshp](https://github.com/asdf17128/dshp) - Profile 管理器：列出/新建/克隆/对比 profile，并把整套配置（bundle 顺序、插件版本、patch）导出为单个可移植文件。
- [dsh-session-cleaner](https://github.com/fountunt/dsh-session-cleaner) - 无需重启即可删除运行中 Web 运行时里的会话：实时存储、工作区记录与磁盘工件一并清理。
- [dsh-session-cleaner-cli](https://github.com/ChenChen913/dsh-session-cleaner-cli) - 工作区会话离线深度清理 CLI：交互/批量删除（回收站+恢复+自动备份）、工作区账目与投影缓存同步、幽灵条目修剪，与运行时删除插件互补。
- [dsh-restart](https://github.com/anweat/dsh-restart) - DSH 重启插件：可配置的重启方式（Node 原生/旧 PowerShell 适配）、重启后自动继续的提示词、可选看门狗自动拉起。
- [dsh-tray](https://github.com/KAIbsb/dsh-tray) - Windows 托盘管理器:启动/重启/停止 DSH Web、崩溃自动拉起、状态图标与开机自启。
- [dsh-tray-launcher](https://github.com/fancr-code/dsh-tray-launcher) - Windows 桌面托盘启动器：无窗口运行 dsh web，托盘右键切换图标（梁祖/鲸鱼娘/DeepSeek/自定义，托盘与快捷方式同步），退出即全退，npm 一行命令安装。
- [dsh-dock](https://github.com/UnknowCao/dsh-dock) - Windows 桌面启动器插件：预编译鲸鱼 exe 双击全屏打开 DSH Web UI（token 健康闸、冷启动卡片），侧栏「更多」菜单提供 设置/重启/完全退出——退出自动关窗并停止服务器。
- [mirage-dsh](https://github.com/strukto-ai/mirage/tree/main/typescript/packages/dsh) - 把文件系统与 bash 提供者换成 mirage 虚拟工作区：文件工具与 shell 命令作用于挂载的资源（RAM、S3、Redis、Slack、Gmail、Notion、Postgres）而非宿主磁盘，支持按挂载点设置读/写/执行模式、按命令选择沙箱（进程内 monty、pyodide、quickjs；远程 docker、e2b、daytona），并可在虚拟终端中安装 CLI（git、gh、slack、linear、ntn、gws，或自行注册的程序树）作为命令头词。
- [loongsuite/dsh-plugin](https://github.com/loongsuite/dsh-plugin) - DSH 的 OpenTelemetry GenAI 调用链插件：每轮生成一棵 span 树（步骤、带 TTFT 的 LLM 调用、工具执行、token 用量），通过标准 OTLP 上报到任意兼容后端，正文采集默认关闭。
- [dsh-observe](https://github.com/PerryLink/dsh-observe) - DSH 的可观测性导出器：session/event 流转为 OTLP 与 Langfuse 的 turn/step/tool/LLM span 与 token/成本指标，带脱敏 prompt/completion 采集、异步批量、有界持久离线缓冲与退避重试——默认关闭。
- [dsh-config-manager](https://github.com/xiajiajun516/dsh-config-manager) - 把整套 DSH 配置一键备份/导出/导入/迁移为单个便携 ZIP，新机器上一步还原（Host 引擎 + Web UI 双面 Cordis 插件）。

- [dsh-backup](https://github.com/xiaoyuyu6420/dsh-backup) - 一键备份与恢复 ~/.dsh 用户数据：/backup 命令族 + backup_dsh 工具 + Settings 面板，sha256 校验与加固的恢复条目审查（路径穿越/symlink 拒绝），重启不重置节奏的定时自动备份、轮换、本机下载路由与私有仓库 GitHub 同步。
- [dsh-fast](https://github.com/PerryLink/dsh-fast) - 只读零侵入性能诊断：会话加载耗时/spill 命中/压缩统计/上下文注入体量/缓存命中率，/fast 命令与 fast_report 工具，异步采样不占模型路径。
- [dsh-autotier](https://github.com/PerryLink/dsh-autotier) - DeepSeek Harness 的强/廉模型分级自动路由：意图门控落档、plan 模式交接（强模型规划、廉价模型执行）、确定性高风险防护、带 TTL 兼底的失败升级、/tier 命令与分级状态工具。
- [ClawMetry](https://github.com/vivekchand/clawmetry) - 本地零配置仪表盘：读取 dsh 会话日志，展示会话记录、token 用量、成本与工具调用。
- [Zn-Dk/dsh-session-repair](https://github.com/Zn-Dk/dsh-session-repair) - 诊断并安全修复损坏的 DSH 会话历史：raw zstd/JSONL 工件校验（header、seq、tool-call ID、turn/step 闭合）、空 tool-call ID 链的确定性修复、单槽 pre-repair 备份与恢复、审计记录。
- [dsh-rehearsal](https://github.com/wuwaka/dsh-rehearsal) - DeepSeek Harness 升级预演：只读预检插件 peer 图、patch 叠层与锁文件冲突；无键预演把候选版本装进私有 npm 前缀与影子 DSH_HOME，对会话副本回放 v0→v4 迁移，并验证迁移后的会话仍能写回。
- [JohnXu22786/hooks-adapter](https://github.com/JohnXu22786/hooks-adapter) - 通用 hooks 兼容层：在 dsh 上运行 Claude Code / Codex / opencode 配置中声明的 hooks。
- [maxmilian/dsh-grafana-query](https://github.com/maxmilian/dsh-grafana-query) - 面向 Grafana 的只读工具，经数据源代理：实例健康、数据源列表、instant 与 range PromQL 查询、当前告警状态与已配置的告警规则。
- [maxmilian/dsh-sentry](https://github.com/maxmilian/dsh-sentry) - 面向 Sentry 的只读工具：项目列表、议题搜索与详情，以及最新或指定 event 的裁剪堆栈——局部变量、请求数据与疑似机密的 tag 会被移除。
- [dsh-circuit-breaker](https://github.com/pricklywiggles/dsh-circuit-breaker) - 确定性循环保护：拒绝以相同参数重复的工具调用，并限制单个 agent 的调用总数，由模型之外的代码强制执行；事件日志可让父 agent 中断卡住的子 agent。
- [runcat-tommy/dsh-windows-c-cleanup](https://github.com/runcat-tommy/dsh-windows-c-cleanup) - Windows 系统盘（C 盘）清理：按规则库扫描、五级安全分级、带台账可回滚的暂存区、UAC 提权与迁移到其他盘 —— 既有模型工具，也有 Web 面板。
- [butler-skeleton](https://github.com/yangfei222666-9/xiaojiu-ops-brain/tree/main/reference/butler-skeleton) - 证据优先的个人 AI 运维参考骨架：纯文本模板（todo / hooks / receipts / lessons / rules / memory）、哈希链心跳脚本、回执与账本校验器，含 19 个契约测试。
- [dsh-compat-guardian](https://github.com/Han-1413141/dsh-compat-guardian) - 检查 DSH 插件冲突与加载故障，隔离和恢复受影响的插件，并在宿主无法启动时提供离线修复。
- [dsh-wsl-native](https://github.com/Han-1413141/dsh-wsl-native) - 在同一个 Windows 窗口中使用 Windows 与原生 Linux DSH 会话，支持环境切换和双向系统操作；需要 WSL 2 及两端的 Node.js。
- [skyjjgw/dsh-version-guard](https://github.com/skyjjgw/dsh-version-guard) - 记录插件版本与 profile 配置快照，在 DSH 无法启动时通过独立恢复页回退到已知可用配置。
- [tagayamajin/dsh-backup-skill](https://github.com/tagayamajin/dsh-backup-skill) - DSH 技能（非插件）：把插件、profile、插件配置、离线 node_modules 与历史会话打包成一个迁移包（内含同版本安装包），并在新机恢复时校验依赖、改写 `.modules.yaml` 路径、检测恢复期间 DSH 被重启——DSH 无法启动时同样可用。
- [maple564/dsh-on-android](https://github.com/maple564/dsh-on-android) - 在 Android 的 PRoot/Alpine（musl、aarch64）沙箱里运行 `dsh web`：一条命令安装、`dsh-go` 启动器，并解决 node-pty 的 glibc 预编译包、`--expose-internals` 不能进 `NODE_OPTIONS`、`DSH_PERMISSION_MODE` 只认启动环境、容器内缺 workspace-write 后端四个问题；把手机挂载目录（`/var/minis/mounts/Documents/...`）注册为工作区，让 harness 直接读写手机文件。
- [mili1360/dsh-session-vacuum](https://github.com/mili1360/dsh-session-vacuum) - 在磁盘上删除会话日志中只写不读的流式碎片行，使长会话加载时展开的对象数变少；替换文件前按加载器契约自校验，原文件保留为 .orig。
- [dsh-storage-monitor](https://github.com/zixiaog/dsh-storage-monitor) - 分类显示磁盘占用，支持从回收站恢复会话和跨盘迁移 DSH_HOME。
- [dsh-healthkit](https://github.com/zuoyunlai/dsh-healthkit) - 对安装环境执行只读检查，对比历次结果以发现新问题。
- [dsh-session-doctor](https://github.com/Yyhy110421/dsh-session-doctor) - 检查 DSH 会话重放大小，并在备份后精简历史系统提示快照，缩小超限请求。
- [dsh-system-snapshot](https://github.com/Yyhy110421/dsh-system-snapshot) - 为白名单内的 Windows 系统设置创建快照并比较变化，支持恢复注册表、hosts 与用户环境变量。
- [Antipas/undohaven](https://github.com/Antipas/undohaven) - 为 DSH 配置和会话创建加密快照，用于回滚与迁移。异地备份需开通 Pro。
- [dsh-clean](https://github.com/DDNdles/dsh-clean) - 分析 DSH 配置、缓存和日志的磁盘占用并提供清理选项。
- [Darvinini-Xray/dsh-whale-trace](https://github.com/Darvinini-Xray/dsh-whale-trace) - 配对查看 DSH Desktop 插件的启停事件，对比不同启动过程的日志。
- [forrestsweet/dsh-profile-medic](https://github.com/forrestsweet/dsh-profile-medic) - 离线 DSH profile 诊断 CLI：交叉检查 bundle 选择、依赖、pnpm lockfile、包 manifest、bundle patch 与插件操作锁，并仅对显式指定的健康本地 bundle 执行带备份的原子写入恢复。

## Domain & Specialist Skills

- [ymck-x/dsh-skill-starter](https://github.com/ymck-x/dsh-skill-starter) - 技能管理器：自带 6 个基础技能与 20 个中文工程流程技能包（拷问需求、拆票、TDD、双轴代码审查、复盘），按「你遇到的问题」分组展示；升级技能包不会覆盖你改过的文件。
- [dsh-mimir](https://github.com/1692775560/dsh-Mimir-Academic-research) - 科研全周期工作台（七视图 Web 面板）：arXiv 搜索/导入/订阅 + AI 相关度评分、Zotero 导入、实验记录与 SSH/GPU 远程作业、LaTeX 边改边编译工作室（11 种顶会模板+快照回滚）、图表统一管理、一键生成带论文原图的组会 PPT；内置 10 个科研 skills（npm：`dsh-mimir`）。
- [dsh-fund-research](https://github.com/PerryLink/dsh-fund-research) - 中国公募基金确定性研究报告：公开源数据采集（天天基金/东方财富）、纯函数指标计算（业绩拆解/持仓穿透/风格归因/经理画像），版本化报告附逐数字可回溯源快照的附录。
- [weopenfire-git/dsh-market-quote](https://github.com/weopenfire-git/dsh-market-quote) - A股/港股/美股实时行情与历史K线查询工具插件，腾讯免费公开源（免 key），只读。
- [pengpengyi92/dsh-quant](https://github.com/pengpengyi92/dsh-quant) - Agent-native 量化研究工具箱：59 工具 · 6 域（数据/因子/ML/风控/执行/生态），一条管线跑通 PDAT→PET。
- [maddogfinance/dsh-trading](https://github.com/maddogfinance/dsh-trading) - 只读交易研究工作台插件：带类型的行情数据接缝（可自带数据源）、多周期指标 regime 快照、dsh web 交互式 K 线卡（模型标注需溯源且经价格区间校验）、以及在 pre-execute 门拦截下单形工具调用的 risk-guard。
- [dsh-trading-toolkit](https://github.com/kentleenot/dsh-trading-toolkit) - DSH agent 的 A股/美股交易工具箱：实时行情、OHLCV K线、ADX 三状态市场分类信号与简易回测预览，数据源东方财富。只读设计，永不下单。
- [LAU-MARS/dsh-cad](https://github.com/LAU-MARS/dsh-cad) - CAD 查看器与 OCCT 参数化建模工具（图元、拉伸、布尔、圆角、工程图、装配），Web UI 内交互式 3D/2D 面板，支持 STEP/STL 导出。
- [jackControls/dsh-noBS-CAD-step](https://github.com/jackControls/dsh-noBS-CAD-step) - 把平板类零件的 2D 工程图纸（PDF/PNG/JPG）转换为 noBS CAD 脚本和 STEP 文件：建模技能、基于 noBS CAD MCP 引擎的 CAD 工具、内置原生图纸探测器，以及 Web UI 中的「2D → 3D」面板。

- [gongyijie85/mattpocock-skills-dsh](https://github.com/gongyijie85/mattpocock-skills-dsh) - Matt Pocock 完整发布技能集（25 个 SKILL.md：grilling、writing-for-agents、wait-what、TDD、code-review、wayfinder、ask-matt 路由）的 DSH 移植。
- [gongyijie85/mattpocock-skills-dsh-zh](https://github.com/gongyijie85/mattpocock-skills-dsh-zh) - Matt Pocock 25 个技能正文全译中文（技术术语保留英文并附注释）。
- [gongyijie85/dsh-ponytail](https://github.com/gongyijie85/dsh-ponytail) - Ponytail 最懒资深工程师模式：6 个技能，改编自 DietrichGebert/ponytail。
- [oneinitAI/dsh-buddy](https://github.com/oneinitAI/dsh-buddy) - 用户画像自适应表达技能：从对话构建熟练度、领域差距与当前状态画像，并据此调整回答深度、术语密度和步骤粒度；支持导出透明画像快照。
- [gongyijie85/dsh-ecc](https://github.com/gongyijie85/dsh-ecc) - ECC（227k⭐ 操作员系统）273 个技能（95.8%）分四批移植到 DSH。
- [dsh-learn-everything](https://github.com/cendaifeng/dsh-learn-everything) - 费曼学习法插件：讲解 → 复述 → 判定 → 回讲教学闭环，富 HTML 教学卡片（mermaid 图 + shiki 代码高亮）。
- [zotero-harvest](https://github.com/dsh-external/zotero-harvest) - Zotero 文献库接入
- [zotero-wave-rag](https://github.com/dsh-external/zotero-wave-rag) - Zotero RAG 检索
- [dsh-data-agent](https://github.com/dsh-external/dsh-data-agent) - 让 AI 连数据库、写 SQL
- [dsh-news-plugin](https://github.com/canghai666x/dsh-news-plugin) - RSS 新闻采集工具：抓取 10+ 中英文源为结构化条目（标题/链接/来源/时间/摘要），逐源超时，供模型评分筛选与编排简报（cordis）。
- [dsh-news-briefing](https://github.com/canghai666x/dsh-news-briefing) - 新闻早晚报 Skill：五维评分筛选（故事性/时代感/深度性/趣味性/独特性）、反标题党铁律、Tier 内容偏好、去 AI 味中文写作规范。
- [dsh-web-novel-research](https://github.com/canghai666x/dsh-web-novel-research) - 中文网文剧情检索 Skill：免费转载站工作流（GBK 解码、跨卷同名章节消歧、多源断更验证），不依赖起点等付费站。
- [easyeda-agent](https://github.com/zhoushoujianwork/easyeda-agent) - 嘉立创EDA专业版(EasyEDA Pro)自动化：Go daemon + 编辑器内连接器 + agent skill + stdio MCP server，typed 原理图/PCB 动作、流程门禁与 DRC。
- [dsh-stock-market](https://github.com/dsh-external/dsh-stock-market) - 沪深 A 股行情数据插件。
- [dsh-us-stocks](https://github.com/Realyujie/dsh-us-stocks) - 美股行情、历史 K 线、财务报表、分析师共识与新闻，基于 yahoo-finance2。
- [xaudaily-gold-data](https://github.com/Wangxian111/xaudaily-gold-data) - 带来源和数据日期的版本化黄金与宏观读数 JSON，附 Agent Skill 和仅用 Python 标准库的 MCP 服务器，无需 API key。
- [dsh-openmaic](https://github.com/dsh-external/dsh-openmaic) - 生成 OpenMAIC 交互式 AI 课堂。
- [dsh-science](https://github.com/biociao/dsh-science) — 面向 DSH 的 Claude Science 式科研工作台：ReAct 研究循环引擎（research_* 工具）、带溯源的版本化工件（artifact_* 工具）与面向基因组/病原体/生物信息的 10 个科研技能。
- [dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill) - 完整 reverse-skill（85 个 SKILL.md）的 DeepSeek Harness 插件：逆向工程、授权渗透测试与安全研究技能路由包。
- [dsh-grok-geo](https://github.com/xuboboo/dsh-grok-geo) - GEO 品牌审计 skill 插件：覆盖 17+ AI 搜索引擎（ChatGPT/Perplexity/Claude/豆包/DeepSeek/Kimi/文心一言）的 AI 搜索可见性、推荐、引用、竞品对比与内容缺口诊断。
- [Haniubub/seo-toolkit](https://github.com/Haniubub/seo-toolkit) - SEO 审计技能：面向 DSH 的完整本地与技术 SEO 审计——确定性 Python 测量（53 个脚本 + lib/）、LLM 判断（24 个子技能 + 18 个 Agent）、加权评分、按业务类型门控的多 Agent 扇出、schema.org、E-E-A-T、GBP、GEO/AI 概览。
- [dsh-rigorquant](https://github.com/linxichen/dsh-rigorquant) - 面向实证/计算数学研究（经济/金融/组合）的无人值守 Agent 预设 + 技能：隔离多智能体探索、双轨真值推导、仅反例淘汰的对抗审计、四重实现前校验，以及 jacobian/Lean 升级通道。
- [dsh-wuyun-liuqi](https://github.com/dhicoc/dsh-wuyun-liuqi) - 完整 wuyun-liuqi（五运六气）中医运气学技能包，封装为 DeepSeek Harness 插件：年度与客气推算、临床辨证、病机推演。
- [dsh-plugin-writing-guard](https://github.com/xmutfyh/dsh-plugin-writing-guard) - 论文写作守卫：本地正则扫描修改过程残留、防御性写作与 AI 写作痕迹（破折号滥用、不是X而是Y、LLM 高频词、三连排比）；writing_audit / writing_rules 工具，论文文件写入后增量自动审计。
- [write-chinese-long-screenplay](https://github.com/mudden2380078550-creator/write-chinese-long-screenplay) - 中文长剧本写作 skill（SKILL.md）：双输入板块（背景 + 人物卡）+ 因果—价值内核，内置去 AI 味审查与连续性台账，支撑 100 场以上长篇幅项目。
- [kubemd](https://github.com/guiyi-labs/kubemd) - 证据优先的 Kubernetes 运行时故障诊断 skill（含案例记忆）：诊断线上集群故障（CrashLoop/OOM/Pending/NetworkPolicy 误拦），dry-run 修复并沉淀已解案例供秒回；附 go install 免依赖 CLI。
- [commercial-ui-ux-codex-skill](https://github.com/zjsthmjialin/commercial-ui-ux-codex-skill) - 注册 commercial-ui-ux 技能：以任务为中心的商业界面 UI/UX/GUI 设计、审查、修复与实现（SaaS、仪表盘、后台、表单、设计系统），带参考文档体系与质量门禁。
- [dsh-wm](https://github.com/WayneJin0918/dsh-wm) - DeepSeek Harness 上的世界模型研究插件：看帧、认 3D / pixel / latent 路线、给 pred vs GT 打分，并对 skill / wm.yaml 做 RSI。
- [vdnight89/InfiniteDSH](https://github.com/vdnight89/InfiniteDSH) - 诸天万界DSH：一个会话就是一本书。封面开书十九界，只写正文，规则书按关键词注入，/export-story 誊成 Markdown 小说。
- [JohnXu22786/skill-framework](https://github.com/JohnXu22786/skill-framework) - Praxis：面向 dsh 的工程方法论技能库（Agent Skills），以 Cordis 插件形式经 ctx.skills 提供。
- [duyanta123/dsh-data-insight](https://github.com/duyanta123/dsh-data-insight) - 数据洞察技能：把原始数据（CSV / 粘贴表格 / SQL 结果 / DuckDB）转成带业务结论、指标与图表的结构化 Markdown 报告。

- [dsh-industry-research](https://github.com/PerryLink/dsh-industry-research) - 行业/公司研究领域包：industry_map 产业链建图、industry_track 经 ctx.web 的公开源政策动态跟踪、company_scan 基于用户数据文件的公司速览卡、industry_report 研究报告（可选 ctx.researchReport 引擎封存桥，缺席时内置降级渲染），附两个研究方法论技能。
- [dsh-data-quality](https://github.com/PerryLink/dsh-data-quality) - 确定性的数据画像、清洗与校验：data_profile / data_clean / data_verify 工具，外加冻结的跨插件 verifyCitations 引用核验契约，报告持久化到存储域。
- [maxmilian/dsh-odoo](https://github.com/maxmilian/dsh-odoo) - 经 JSON-RPC 的 Odoo 只读工具：服务器信息、模型字段自省，以及白名单模型上的受限 search_read。草稿创建工具需显式开启 allowWrite 才会注册。
- [dsh-paperdesk](https://github.com/shiyan688/dsh-paperdesk) - 论文文库与精读工作台：arXiv 检索、本地纯文件文库（题录 / PDF / 抽取的全文）、三层精读笔记（速览 / 理解 / 批判）以 markdown 与 PDF 放在一起；7 个模型工具 + Web 面板。
- [siweina/dsh-novel-writer](https://github.com/siweina/dsh-novel-writer) - 中文小说写作工作台：提供章节材料、文风检查、改稿计划与跨章连贯性核查，语义分析使用随包提供的本地模型，也可作为 MCP 服务器使用。

- [pricewin-dsh](https://github.com/PriceDotWin/pricewin-dsh) - 通过 PriceWin 远程 MCP 服务实时比较 Booking.com、Agoda、Trip.com 和 Traveloka 的酒店与机票价格（美元），附带搜索 Skill。
- [dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check) - 监理日志核对：依据 GB/T 50319-2013 等公开文件核对监理日志的跨日连续性与旁站覆盖，仅提示差异，不作出定性结论。
- [dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter) - 控制图台账核对：按控制图常数表重算控制限并交叉核对 Cp/Cpk，只就台账自身的算术与常数表一致性提示差异（规则包采用 GB/T 17989.2—2020，该标准替代已废止的 GB/T 4091—2001）。
- [dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check) - 报关配套单证台账核对：按可配置规则提示商品编码与币制格式不符、单证号重复及毛重与净重不一致，仅报告差异，不作合规认定。
- [dsh-bid-health-check](https://github.com/PerryLink/dsh-bid-health-check) - 按招标要求逐条检查投标文件的响应位置，报告哪些要求看起来有应答、哪些匹配较弱、哪些未能定位；只报告差异，不判断是否实质满足。
- [zhuyansen/backlink-guard](https://github.com/zhuyansen/backlink-guard) - 外链来源体检：提交前查目录站等外链来源靠不靠谱，上线后查链接在不在、传不传权重，给网站的外链做垃圾外链体检；附 Agent Skill 和 Python MCP 服务器。
- [zhuyansen/new-term-radar](https://github.com/zhuyansen/new-term-radar) - 在 X、Hugging Face、GitHub 和网站地图里找刚出现的 AI 模型、产品和仓库名，并估算它们背后搜索词的量；附 Agent Skill 和 Python MCP 服务器。
- [sagirimo/BioDSH](https://github.com/sagirimo/BioDSH) - 面向医生和湿实验科研人员的生信分析智能体，提供桌面版和 `dsh-biodsh` 插件包（npm）：BioDSH 智能体预设、17 个与 R 逐项对照过的分析技能（单细胞、bulk RNA-seq limma-voom、生存分析、稳健标准误回归、方差分析）、每条消息从 2000+ 技能库中自动挑选技能，以及按时间/步数的收敛护栏。
- [rxdage/one-mic-minutes](https://github.com/rxdage/one-mic-minutes) - 结合参会名单与本地声纹匹配，将单设备会议录音整理成标注发言人的纪要。
- [markthc/dsh-caidazi-boards](https://github.com/markthc/dsh-caidazi-boards) - 结合财搭子 MCP 数据和价格图表，为存储芯片、AI 基础设施和数据中心生成研究看板。
- [Li-Evan/BloomTutor](https://github.com/Li-Evan/BloomTutor) - 在工作区生成学习大纲与 Markdown 课程，通过追问引导学习。
- [LiPu-jpg/Openwrite](https://github.com/LiPu-jpg/Openwrite) - 管理小说大纲和角色设定，跟踪章节修订并导出 EPUB 电子书。
- [bulkpublish/dsh-plugin-bulkpublish](https://github.com/bulkpublish/dsh-plugin-bulkpublish) - 接入 BulkPublish MCP 服务，起草、定时发布和分析社交媒体帖子。
- [liyupi/vibefather](https://github.com/liyupi/vibefather) - 通过 VibeFather MCP 服务和配套技能搜索网页设计模板。
- [hldz-top/dsh-story-weaver](https://github.com/hldz-top/dsh-story-weaver) - 从规划、正文到润色与连续性检查辅助小说创作，支持导出交互式 HTML 档案。
- [zengjin666/tongfengqi](https://github.com/zengjin666/tongfengqi) - 围绕升学和职业选择组织多视角圆桌讨论，汇总分歧、待核实事实和后续行动。
- [tia-forge/dsh-tiaforge](https://github.com/tia-forge/dsh-tiaforge) - 将 DSH 接入西门子博途 V17–V21，支持查看项目和编辑程序块，未授权时仅可读取。
- [xuejinwei97/tianji-ziwei-skill](https://github.com/xuejinwei97/tianji-ziwei-skill) - 通过 DSH 插件、命令行或 MCP 服务生成紫微斗数命盘并查询阳宅卦象。
- [dsh-study](https://github.com/DDNdles/dsh-study) - 管理刷题和错题复习，导出 PDF 试卷和 PowerPoint 讲评课件。
- [ccoalm/ccl-skills](https://github.com/ccoalm/ccl-skills) - 在 DSH 中按需加载工程技能，覆盖规划、调试、测试、代码审查和发布。
- [zhangxun-ai/hongyan-mcp](https://github.com/zhangxun-ai/hongyan-mcp) - 在 DSH 中分析小红书、抖音和哔哩哔哩的作品与评论，在线读取需安装红研专业版扩展和本机助手。

## Tools & Utilities
- [dsh-skills-tools](https://github.com/hxlog/dsh-skills-tools) - DSH 设置内的 Skills 管理器：从 Git 仓库导入 Agent Skills，按仓库分组管理，逐项启用或停用，并可展开查看 SKILL.md 正文；停用的技能不会注册进模型。

- [dsh-system1](https://github.com/exoticknight/dsh-system1) - 按模型能力对内容分类、提取结构化字段，并在文本、图片或视频中定位依据。
- [dsh-plugin-codemode](https://github.com/Yum-wu/dsh-plugin-codemode) - 通过 Node.js VM 或 QuickJS WebAssembly 后端，用 JavaScript 编排 DeepSeek Harness 工具调用。

- [dsh-tray](https://github.com/liulifu/dsh-tray) - Windows 系统托盘守护工具：启动/停止/重启 DSH 服务，支持多 profile 端口绑定、快照式快速恢复、插件启停、SQLite 版本台账，以及自动发现加载失败插件后禁用并恢复 DSH 的客户端哨兵。

- [zilliztech/dsh-milvus](https://github.com/zilliztech/dsh-milvus) - 只读 DSH Web 插件，可在对话中检查和搜索 Milvus 或 Zilliz Cloud Collection，支持标量、BM25、稠密向量与混合查询。

- [zoahdev/dsh-discussions-radar](https://github.com/zoahdev/dsh-discussions-radar) - 官方 GitHub Discussions 雷达：列出/筛选/搜索官方讨论区（Ideas/Q&A/Show Your Plugins!/General/Announcements）（CLI + `discussions_radar` 工具）。
- [dsh-case](https://github.com/ZhijiangTang/dsh-case) - 命名大小写转换，支持 camel/snake/kebab/Pascal 等 8 种风格。
- [dsh-clipboard](https://github.com/ZhijiangTang/dsh-clipboard) - 跨平台将文本写入系统剪贴板。
- [dsh-cron-parse](https://github.com/ZhijiangTang/dsh-cron-parse) - 解析 cron 表达式为人类可读描述，并预览未来运行时间。
- [dsh-dead-links](https://github.com/ZhijiangTang/dsh-dead-links) - 检查 Markdown 文档中的失效 http(s) 链接。
- [dsh-fetch-file](https://github.com/ZhijiangTang/dsh-fetch-file) - 将 URL 下载为工作区文件：路径围栏、流式、200MB 上限。
- [dsh-file-convert](https://github.com/zzy-12345678/dsh-file-convert) - 本地优先的格式转换：覆盖图片、PDF（含 OCR 与实验性 PDF→DOCX）、数据、音视频与办公文档共 26 种转换；7 个工具，全本地执行，无需 API Key。
- [dsh-fmt](https://github.com/ZhijiangTang/dsh-fmt) - JSON/YAML/TOML/SQL 格式化与校验，错误带行列定位。
- [dsh-handoff](https://github.com/ZhijiangTang/dsh-handoff) - 将当前会话一键导出为确定性 Markdown 交接文档。
- [dsh-http](https://github.com/ZhijiangTang/dsh-http) - 结构化 HTTP 请求工具：返回状态码、耗时与大小，支持 basic/bearer 认证。
- [dsh-jwt](https://github.com/ZhijiangTang/dsh-jwt) - 调试用 JWT 解码（不验签），并判断是否过期。
- [dsh-password](https://github.com/ZhijiangTang/dsh-password) - 基于 crypto 生成强随机密码与 diceware 口令短语。
- [dsh-pkg-info](https://github.com/ZhijiangTang/dsh-pkg-info) - 查询 npm/PyPI 包信息（版本、许可证、依赖）。
- [dsh-url-tools](https://github.com/ZhijiangTang/dsh-url-tools) - URL 解析、去跟踪参数、编解码与重定向展开。
- [dsh-when](https://github.com/ZhijiangTang/dsh-when) - 将自然语言相对时间（如「2 小时后」）解析为 ISO 时间，fail-fast。
- [JohnXu22786/command-scout](https://github.com/JohnXu22786/command-scout) - 扫描项目声明的构建命令（Makefile、package.json scripts、justfile、deno tasks）并作为 agent 工具暴露。
- [JohnXu22786/file-planning](https://github.com/JohnXu22786/file-planning) - trailmap：磁盘持久化执行规划插件——里程碑/步骤状态机、依赖标注、审计事件与复盘纪要，提供 dsh 工具、CLI 与技能三种接口。
- [JohnXu22786/codegraph](https://github.com/JohnXu22786/codegraph) - 面向 dsh 的代码知识图谱：将符号、调用点与导入索引到 SQLite，通过 CLI 或 stdio MCP 工具服务回答调用/依赖问题。
- [Nicholaskin/vision-exp-tile](https://github.com/Nicholaskin/vision-exp-tile) - 面向视觉大模型的大图智能识图插件：800×800 无损切块识别（smart/pipeline/full 三策略）、本地 OCR（前处理+手写分流）、可选多厂商 GPU 加速（DirectML 覆盖 NVIDIA/AMD/Intel，CUDA/OpenVINO），自动回退 CPU。MIT 开源。
- [dsh-overlay-check](https://github.com/taltara/mddl-harness/tree/main/packages/overlay-check) - 零依赖的离线覆盖层安全检查库：可解析性预检、受限的托管块写入、可读 diff，并会提示 `agent-presets.roots` 在启动时会被丢弃（deepseek-harness#403）。
- [dsh-ticktick](https://github.com/PerryLink/dsh-ticktick) - TickTick（滴答清单）任务桥：会话页头部任务面板与精选代理工具，走官方 TickTick MCP 端点。
- [weibaohui/dsh-webdav-server](https://github.com/weibaohui/dsh-webdav-server) - WebDAV 服务器：把一个共享目录变成 Windows/macOS/Linux 都能挂载成本地磁盘的 WebDAV 服务，令牌认证、可选只读、目录/端口/令牌全可配，设置页自带三平台挂载指南。


- [dsh-unitverse](https://github.com/runcat-tommy/dsh-unitverse) - 单位换算：一个 `convert` 工具覆盖十大类共 82 个单位（公制、英制/美制、中国市制），支持中英文单位名与温差（Δ）前缀换算，并在 DSH Web 会话视图中提供跟随中英文界面语言的「单位换算」标签页。
- [weibaohui/dsh-file-share](https://github.com/weibaohui/dsh-file-share) - 会话工作区文件管理：在对话区加「文件」tab，浏览当前会话工作区的目录树并就地管理（上传/下载/新建文件夹/改名/删除/搜索），文件可 @ 进对话框给 agent 处理。

- [Continuum-AI-Corp/OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) - 独立 CLI：录制模型 provider 流量，之后不联网、按字节回放整段会话；DSH 从配置解析 provider origin、不读 base-URL 环境变量，因此需用 `orca attach --port N`。

- [lcy0121/dsh-plugin-compat-check](https://github.com/lcy0121/dsh-plugin-compat-check) - 检查已安装 DSH 插件与当前宿主是否兼容：插件详情页给出结论角标与逐条发现，每条都带 `file:line`、确定度和依据，另有 `compat_check` 工具与 agent skill；仓库 CLI 还能做安装前检查，并报告证据和覆盖限制。
- [westtrade/dsh-moleculer](https://github.com/westtrade/deepseek-harness-plugins/tree/main/dsh-moleculer) - Moleculer 集成：接入 Moleculer 网格，把每个服务发布为模型工具，同时以 MCP 暴露同一组工具，并把服务上下线变化告知模型。

- [dsh-download-file](https://github.com/zchrissirhcz/dsh-download-file) - 把任意 URL（内网 GitLab raw、公网 GitHub 等）保存为本地文件，文本/二进制皆可，带文本预览与「已存在即跳过」。
- [xingbei437/dsh-cbm-autorefresh](https://github.com/xingbei437/dsh-cbm-autorefresh) - 在会话启动或切换工作目录时刷新对应仓库的 codebase-memory 索引。
- [dsh-eye](https://github.com/chddydwd/dsh-eye) - 在内存中保留近期 Windows 屏幕画面，并按窗口文字或名称定位控件。
- [dsh-multithread-downloader](https://github.com/NONON01/dsh-multithread-downloader) - 通过并行 HTTP 连接分片下载文件，支持断点续传和限速。
- [dsh-window-sweeper](https://github.com/Yyhy110421/dsh-window-sweeper) - 通过基线快照识别并最小化或关闭任务期间新开的窗口，仅支持 Windows。
- [SimpleAI2026/SimpleDSHPlugins#MyCreatorPlugin](https://github.com/SimpleAI2026/SimpleDSHPlugins/tree/main/MyCreatorPlugin) - 为图片、视频、灵感整理、游戏与小说创作提供工作台。
- [dsh-ab](https://github.com/znnnnc/dsh-ab) - 用两套技能、提示词或配置运行相同任务，比较通过率、耗时、词元用量和成本。

## Related

- [dsh-external/issues](https://github.com/dsh-external/issues) - Issue 聚合仓库
- [dsh-meme-hub](https://github.com/the-beating-light-of-the-nail/dsh-meme-hub) - 社区整活插件导航（皮肤/桌宠/小游戏），中英双语
- [awesome-whale-girl](https://github.com/wytyKen/awesome-whale-girl) - DeepSeek 鲸鱼娘（蓝色大肥鱼）生态的精选列表：素材、人格设定、记忆、QQ / 微信 / B 站接入、桌宠与语音，中英双语。
- [DeepSeek Harness Handbook](https://github.com/sandbaseai/deepseek-harness-handbook) - 从 Agent 视角讲解 DSH 运行、扩展与排障的来源可追溯手册，提供 162 篇英文 canonical 指南、189 份多语言文档、可搜索的 [Awesome 资源地图](https://sandbaseai.github.io/deepseek-harness-handbook/awesome-deepseek-harness-resources.html)，以及 Install Doctor 和 Failure Router 速查工具
- [DeepSeek Harness Anatomy](https://github.com/ChenYu1991ppak/deepseek-harness-anatomy) - 17 章渐进式源码研读教程，逐层拆解 DSH 工程骨架，从最小 agent 循环到端到端多智能体系统，每章配可运行的 Python 教学代码。
- [OrcaPromptVault](https://github.com/Continuum-AI-Corp/OrcaPromptVault) - 带日期的 AI harness 系统提示词与工具定义存档，包含实抓和转述资料，以及一份 DSH 提示词抓取记录。
- [pydsh](https://github.com/ChenYu1991ppak/Pydsh) - DSH 的最小 Python 教学复刻：Cordis 插件容器、agent 循环、会话事件流与 LLM 软映射层——一条命令、零配置。
- [liyupi/ai-guide](https://github.com/liyupi/ai-guide) - 中文 Vibe Coding 教程，设有 DeepSeek Harness 专题：保姆级入门、服务器部署、Agent 预设详解、极简模式实测与精选插件推荐。
- [TeamoRouter](https://teamorouter.com/docs/install-deepseek-harness) - 提供兼容 OpenAI 接口的按量计费模型服务，附 DSH 配置指南。
- [dsh-plugin-registry](https://github.com/vbarter/dsh-plugin-registry) - 非官方社区 DeepSeek Harness 插件目录 / 注册表（[dsplugin.app](https://dsplugin.app/)）：浏览与发布，含 Manifest / `dsh.bundle` 校验。
- [DeepSeek](https://deepseek.com) - 官方入口
- [DeepSeekDSH](https://deepseekdsh.com/) - 免费独立的 DeepSeek Harness 指南站——安装、配置、插件、MCP 与排错，中英文。
- [AgentPlugins](https://agentplugins-2v1.pages.dev/) - 按 GitHub 星标数和近期更新整理 DeepSeek Harness 与 Codex 插件。
- [Learn DeepSeek Harness](https://github.com/jklhlil01/learn-deepseek-harness) - 通过十章 TypeScript 教程、浏览器终端模拟器和交互实验讲解 DSH 架构。
- [Hopscotch](https://docs.hopscotchlabs.ai/integrations/deepseek-harness) - 兼容 OpenAI 接口的模型路由服务，附通过 DSH 模型页面或配置文件接入的指南。
- [goo-yyh/deepseek-harness-docs](https://github.com/goo-yyh/deepseek-harness-docs) - 按任务组织的非官方文档，支持检索 DSH 模型、插件与运行时配置指南。
- [Freedive for Windows](https://github.com/wawo-123/freedive) - Windows 语音助手，可打开 DSH 并将口述指令发送到新任务。

### 友情链接

- [DeepSeek Harness Desktop](https://github.com/anywhere-labs/deepseek-harness-desktop) - 为 DeepSeek Harness 生态打造的现代化桌面端：无需配置 Node.js 或执行命令即可启动和管理本地 Harness 服务；后续将支持插件市场、移动端远程控制与 IM Channels。[访问官网](https://www.dshdesktop.cn)
- [harness-ds.com](https://harness-ds.com/zh-cn/) - 独立社区门户：DeepSeek Harness 安装、模式、插件与排障指南。

## Contributing

请按[收录标准](contributing.md)提交仓库链接和一句话介绍。本清单由人工精选，完整索引以 hub 为准。

明显以商业推广为目的的投稿不予收录。如需咨询[赞助合作](contributing.md#commercial-promotion-and-sponsorship)，请通过[维护者 GitHub 主页](https://github.com/0xsline)上的邮箱联系。赞助不影响收录决定。

## 致谢

感谢 [LinuxDO 社区](https://linux.do/) 的支持与交流。
