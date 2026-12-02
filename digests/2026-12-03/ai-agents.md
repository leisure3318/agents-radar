# OpenClaw 生态日报 2026-12-03

> Issues: 10 | PRs: 42 | 覆盖项目: 13 个 | 生成时间: 2026-12-02 18:28 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报
**日期：2026-12-03｜统计口径：所提供的过去 24 小时 GitHub 更新数据**

## 1. 今日速览

过去 24 小时，OpenClaw 有 **10 条 Issue 更新、42 条 PR 更新**，其中 5 条 Issue 已关闭，36 条 PR 仍待合并，开发与问题分诊活跃。工作重点集中在 **Agent 会话生命周期、技能加载一致性、模型适配、多端交互及发布流水线稳定性**，整体更偏向质量收敛而非大规模功能扩张。窗口内没有新版本发布；多个面向用户的修复仍处于开放 PR 阶段，不能视为已交付。总体健康度表现为“**修复活动活跃，但待审队列与 CI、发布链路问题值得关注**”，且缺少历史基线，暂不能判断积压是否正在恶化。

> **数据说明：**42 条 PR 中仅提供了 30 条明细，评论数字段均为 `undefined`，不能据此排列 PR 讨论热度；“已合并/关闭”合计为 6 条，但展示的两条终结 PR 仅标记为 `CLOSED`，无法确认是否合并。以下区分“问题关闭”“修复提案”和“已发布”。

## 2. 项目进展

### 已关闭的重要事项

| 事项 | 推进情况与意义 | 状态边界 |
|---|---|---|
| **CLI 后端 yielded turn 等待超时**：[Issue #210251](https://github.com/openclaw/openclaw/issues/210251) | 该 P1 问题涉及 `claude-cli` 场景下后续任务已完成、CLI 却仍等待至 `--timeout`，影响自动化任务的退出状态与可靠性。 | Issue 已关闭；数据未提供对应修复 PR 的合并信息。 |
| **原生 Agent 模型接入**：[默认模型 #210502](https://github.com/openclaw/openclaw/issues/210502)、[`/model` 切换 #210530](https://github.com/openclaw/openclaw/issues/210530) | 两个入口的问题均已关闭，涉及默认会话以及 Telegram、Discord 等频道中的模型选择。 | 不能仅凭关闭状态确认已进入可安装版本。 |
| **跨平台会话发现与提示准确性**：[Windows Claude Desktop 会话 #210268](https://github.com/openclaw/openclaw/issues/210268)、`sessions_yield` [#210311](https://github.com/openclaw/openclaw/issues/210311) | 分别处理 Windows 会话目录兼容问题，以及已有后台唤醒来源却仍报告“无继续来源”的误导性提示。 | 均已关闭，具体交付状态未提供。 |

### 已关闭 PR：主要涉及工程稳定性

- **QA 超时不应破坏共享构建产物**：[PR #210631](https://github.com/openclaw/openclaw/pull/210631) 针对测试超时后误启动真实 Docker 打包流程、删除共享 `dist` 的问题。该 PR 已关闭，但无法确认是否合并。
- **清理主分支 Gateway lint 阻塞**：[PR #210917](https://github.com/openclaw/openclaw/pull/210917) 针对会波及无关 PR 的三处 lint 错误。该 PR 已关闭，实际修复落地仍需核实。

**进展判断：**本窗口出现了用户问题关闭和工程阻塞处理，但可核验的成果主要是“问题状态收敛”，不足以量化已交付功能增量。

## 3. 社区热点

当前 Issue 评论数最高仅为 **2 条**，所有已展示条目的 👍 均为 0。因此，下面是相对活跃或具有代表性的议题，而非高热度讨论榜。

| 议题 | 讨论信号 | 背后的诉求 |
|---|---|---|
| **技能同名冲突与加载确定性**：[Issue #210719](https://github.com/openclaw/openclaw/issues/210719) | 2 条评论；已有开放的 [修复 PR #210919](https://github.com/openclaw/openclaw/pull/210919)。 | 用户希望调整发现数量只影响加载规模，而不改变已可见技能的指令来源，避免 Agent 行为随配置变化。 |
| **Matrix 回复兼容性回归**：[Issue #210895](https://github.com/openclaw/openclaw/issues/210895) | 2 条评论；仍开放。 | 心跳等网关主动消息需要生成有效的 Matrix 回复关系，不能在 Element X 中显示为“Unsupported event”。 |
| **Windows Claude Desktop 会话不可见**：[Issue #210268](https://github.com/openclaw/openclaw/issues/210268) | 2 条评论；已关闭。 | 用户期待跨平台会话目录发现能力一致，而非依赖 macOS 特定路径。 |

值得额外关注的是 **Codex 工具权限语义**：[PR #210937](https://github.com/openclaw/openclaw/pull/210937) 与 [PR #210938](https://github.com/openclaw/openclaw/pull/210938) 尝试避免禁用部分工具时连带移除原生编码能力。后者仍涉及产品决策，说明这里不仅是实现缺陷，也存在权限边界定义问题。

## 4. Bug 与稳定性

以下按影响优先排列；未明确标注优先级的项目按摘要中的潜在影响分析，不视为官方评级。

| 优先级／影响 | 问题与用户影响 | 修复状态 |
|---|---|---|
| **P1：CLI 挂起与错误退出** | [`claude-cli` yielded turn 完成后仍等待超时，#210251](https://github.com/openclaw/openclaw/issues/210251)。 | Issue 已关闭，修复落地信息不足。 |
| **发布阻塞** | Linux AppImage 上游资产重建导致固定 SHA-256 失配；插件认证延期未被核心发布闸门识别，可能阻塞发布。 | 开放修复：[PR #210945](https://github.com/openclaw/openclaw/pull/210945)、[PR #210944](https://github.com/openclaw/openclaw/pull/210944)。 |
| **P2：消息丢失** | 停止实时听写时可能丢失最后几个词，或已收到文本仍显示超时。 | 开放修复：[PR #210914](https://github.com/openclaw/openclaw/pull/210914)，涉及 ElevenLabs、OpenAI。 |
| **P2：审批消息无法送达** | `gateway.publicOrigin` 为 localhost 时，Telegram 可能拒绝带本地链接的审批提示。 | 开放修复：[PR #210920](https://github.com/openclaw/openclaw/pull/210920)。 |
| **P2：技能指令来源不稳定** | 调整 `maxSkillsLoadedPerSource` 会切换同名技能的实际提供方。 | [Issue #210719](https://github.com/openclaw/openclaw/issues/210719) 开放；已有 [PR #210919](https://github.com/openclaw/openclaw/pull/210919)。 |
| **P2：Matrix 显示回归** | 报告称升级到 2026.11.6 后，非事件 ID 被用于回复／线程关联。 | [Issue #210895](https://github.com/openclaw/openclaw/issues/210895) 开放；所给数据未见对应修复 PR。 |
| **P2：技能校验误报与漏报** | 可读文件被报告缺失，目录却被接受为文件，降低 lint 的可信度。 | [Issue #210908](https://github.com/openclaw/openclaw/issues/210908) 开放；标签提示已有开放关联 PR，但未提供编号。 |
| **P2：停止会话后 CLI 继续等待** | 父会话已停止，CLI 仍可能无限等待不会到来的回复。 | 开放修复：[PR #210762](https://github.com/openclaw/openclaw/pull/210762)；这是与 #210251 不同的生命周期边界。 |

**稳定性观察：**会话结束状态、技能解析和消息投递是当前值得重点回归的用户路径；发布闸门与 lint 问题则会影响整个修复队列的交付效率。

## 5. 功能请求与路线图信号

- **按频道配置思考等级**  
  [Issue #210896](https://github.com/openclaw/openclaw/issues/210896) 希望增加类似 `modelByChannel` 的 `channels.thinkingByChannel`，让不同群组、房间拥有不同推理成本与响应时延策略。当前标记为 P3，且需要维护者审阅和产品决策，**尚无明确近期交付信号**。

- **让非网关所有者及定时任务写入可信精选记忆**  
  [Issue #210901](https://github.com/openclaw/openclaw/issues/210901) 指出，即使未接触外部内容，只要 `senderIsOwner === false`，对 `MEMORY.md`、`USER.md` 的写入仍被记录为不可信。它反映家庭共享网关、多用户 Agent 与后台记忆整理的需求，**涉及信任模型，不能简单视为放宽校验即可解决**；目前未见实现 PR。

- **扩展模型思考等级支持**  
  [PR #210928](https://github.com/openclaw/openclaw/pull/210928) 提议为 Gemini 4 Hydrogen、Neon 提供 `xhigh`，并调整默认思考等级。已有具体实现提案，较纯需求更接近交付，但仍待合并，**不能确认纳入下一版本**。

- **保留 Codex 原生编码能力的细粒度权限控制**  
  [PR #210937](https://github.com/openclaw/openclaw/pull/210937) 与 [PR #210938](https://github.com/openclaw/openclaw/pull/210938) 表明项目正在完善“限制特定工具，但不意外削弱整个编码环境”的能力；后者依赖前者并涉及产品决策，交付仍有前置条件。

## 6. 用户反馈摘要

> 未提供评论正文，以下从 Issue 描述提炼使用场景与痛点，不作为评论原话或满意度调查结论。

- **多插件用户需要可预测的 Agent 行为。** 调整技能数量上限却切换指令来源，会增加排错难度，也让配置变更的影响范围难以判断。来源：[Issue #210719](https://github.com/openclaw/openclaw/issues/210719)。
- **聊天频道用户希望获得与本地控制台一致的模型选择能力。** 原生 Agent 模型无法通过 `/model` 使用，影响 Telegram、Discord 等远程入口。来源：[Issue #210530](https://github.com/openclaw/openclaw/issues/210530)。
- **自动化用户关心“工作完成后能否正确退出”。** CLI 超时和错误的继续执行提示会让上层脚本难以区分成功、失败与等待。来源：[Issue #210251](https://github.com/openclaw/openclaw/issues/210251)、[Issue #210311](https://github.com/openclaw/openclaw/issues/210311)。
- **共享网关场景正在挑战单所有者信任假设。** 非所有者用户和定时任务希望在无外部内容介入时，也能建立可信长期记忆。来源：[Issue #210901](https://github.com/openclaw/openclaw/issues/210901)。

目前没有足够数据确认用户对关闭结果的满意度，也不宜把 Issue 关闭直接解读为用户验证通过。

## 7. 待处理积压与维护建议

所给明细主要创建于 **12 月 1—2 日**，不足以识别“长期未响应”事项。以下是当前应关注的待处理队列，而非已证实的陈旧积压：

1. **先排查交付链路阻塞。** 核实 Linux 打包、插件认证延期及主分支 lint 的实际状态，避免无关 PR 持续受影响。关联：[PR #210945](https://github.com/openclaw/openclaw/pull/210945)、[PR #210944](https://github.com/openclaw/openclaw/pull/210944)、[PR #210923](https://github.com/openclaw/openclaw/pull/210923)。
2. **优先审阅已有明确修复的用户路径问题。** 技能来源一致性、听写尾句丢失和审批消息投递均有开放提案，适合优先验证。关联：[PR #210919](https://github.com/openclaw/openclaw/pull/210919)、[PR #210914](https://github.com/openclaw/openclaw/pull/210914)、[PR #210920](https://github.com/openclaw/openclaw/pull/210920)。
3. **为尚无明确修复的回归建立闭环。** Matrix 回复格式问题已有版本与客户端症状，应明确修复负责人、复现测试及关联 PR。关联：[Issue #210895](https://github.com/openclaw/openclaw/issues/210895)。
4. **及时处理产品决策型需求。** 每频道思考等级、可信记忆写入及 Codex 权限语义需要先明确规则，避免实现工作长期等待。关联：[Issue #210896](https://github.com/openclaw/openclaw/issues/210896)、[Issue #210901](https://github.com/openclaw/openclaw/issues/210901)、[PR #210938](https://github.com/openclaw/openclaw/pull/210938)。

**结论：**OpenClaw 本窗口展现出活跃的问题响应和较广的修复覆盖面。下一阶段最值得观察的不是新增提案数量，而是关键修复能否完成审阅、回归验证并随版本交付。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-03｜观察窗口：所提供的过去 24 小时 GitHub 更新**

> **口径说明：**Issue、PR 数均为窗口内更新条目数，不等于新增数；PR 关闭不等于合并，Issue 关闭不等于修复已发布。“无活动”仅说明本次数据未记录到活动，不能据此判断项目停滞。以下定位与健康度判断仅基于所给摘要，不代表完整产品评测。

## 1. 生态全景

本次覆盖的 **13 个项目中，3 个有更新记录**，合计 **14 条 Issue、64 条 PR 更新**，活动主要集中在 OpenClaw、Hermes Agent 和 ZeroClaw。OpenClaw 与 Hermes Agent 以可靠性修复、配置一致性和多端体验优化为主，ZeroClaw 则集中建设会话、历史与成本基础设施。共同关注点正从“能否执行任务”扩展到“能否持续、可控、可追溯地执行任务”。三个活跃项目均无新版本发布，且多数 PR 尚待审阅，因此今日更能证明开发投入，而非已交付能力增长；其余项目的单日静默不足以支持生态衰退或项目失活的结论。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 本窗口健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 10，含 5 条关闭 | 42，36 条开放 | 无新版本 | **修复活跃、交付待验证**；发布链路、CI 与审阅队列值得关注 |
| **Hermes Agent** | 4 | 18，16 条开放、2 条关闭 | 无新版本 | **持续迭代**；凭据安全、压缩超时及输入完整性修复尚待落地 |
| **ZeroClaw** | 0 | 4，全部开放 | 无新版本 | **集中建设基础设施**；单一贡献者提交，关联大型变更需充分评审 |
| NanoBot | 0* | 0* | 未单列报告 | 单日无活动，无法评估 |
| PicoClaw | 0* | 0* | 未单列报告 | 同上 |
| NanoClaw | 0* | 0* | 未单列报告 | 同上 |
| NullClaw | 0* | 0* | 未单列报告 | 同上 |
| IronClaw | 0* | 0* | 未单列报告 | 同上 |
| LobsterAI | 0* | 0* | 未单列报告 | 同上 |
| TinyClaw / TinyAGI | 0* | 0* | 未单列报告 | 同上 |
| Moltis | 0* | 0* | 未单列报告 | 同上 |
| CoPaw | 0* | 0* | 未单列报告 | 同上 |
| ZeptoClaw | 0* | 0* | 未单列报告 | 同上 |

\* 根据“过去 24 小时无活动”记录为本窗口零更新，不表示仓库没有存量 Issue 或 PR。

**量化观察：**OpenClaw 占全部 PR 更新的 **65.6%**，Hermes Agent 占 **28.1%**，ZeroClaw 占 **6.3%**。这些比例反映本窗口的活动分布，不代表市场份额、社区规模或开发效率。

## 3. OpenClaw 在生态中的定位

### 优势：集成覆盖广，真实使用边界暴露充分

OpenClaw 的更新同时覆盖 CLI、Telegram、Discord、Matrix、语音听写、Windows 会话发现、技能系统和模型权限，显示其维护面较广。相较 Hermes Agent 更集中的桌面与插件体验、ZeroClaw 更集中的后端基础设施建设，OpenClaw 当前更突出的是**多入口、多模型、多技能环境下的集成可靠性**。

本窗口有 5 条 Issue 关闭，说明存在问题分诊与状态收敛；但由于缺少对应合并和发布证据，不能据此确认修复已交付。

### 技术路线差异

- **OpenClaw：**重点处理网关、消息频道、会话生命周期、技能解析与工具权限之间的一致性。
- **Hermes Agent：**重点处理长任务连续性、CLI/TUI/桌面配置统一，以及插件跨入口行为。
- **ZeroClaw：**重点构建会话索引、执行事件采集、授权历史视图与成本账本。

这些是当前工程重心的差异，不宜解释为项目完整架构的优劣排名。

### 社区规模：活动领先，规模证据不足

OpenClaw 的 PR 更新量约为 Hermes Agent 的 **2.3 倍**，Issue 更新量为 **2.5 倍**，是本窗口最活跃项目。但缺少活跃贡献者、独立用户、下载量及长期响应数据，**不能断言其社区规模同比例领先**。其已展示 Issue 最多仅 2 条评论，也不支持“高讨论热度”的判断。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目与具体诉求 | 横向判断 |
|---|---|---|
| **长任务连续性与会话生命周期** | OpenClaw：任务完成或父会话停止后 CLI 仍等待；Hermes：压缩超时中断回合、压缩后偏离既定计划；ZeroClaw：采集上下文转换、中断及子智能体事件 | 可靠性不只是模型回答质量，还包括任务状态能否正确延续、结束和追溯 |
| **技能、插件与配置一致性** | OpenClaw：同名技能来源随加载上限变化、工具限制误伤编码能力；Hermes：统一配置来源、插件命令跨入口一致、恢复技能来源记录 | 扩展生态越复杂，确定性与可解释性越重要 |
| **身份、权限与凭据边界** | OpenClaw：非所有者可信记忆写入、细粒度工具权限；Hermes：重定向携带 API Key 风险、实时凭据优先逻辑；ZeroClaw：授权历史读取 | 安全边界正在覆盖记忆、工具、网络请求与历史数据，而非仅做入口认证 |
| **可观测性与成本治理** | ZeroClaw：执行采集及成本账本；OpenClaw：按频道配置思考等级；Hermes：连续性评估需求及状态反馈优化 | 三者分别关注运行记录、推理预算与行为评估，尚不能视为同一套完整治理能力 |
| **多端与个性化体验** | OpenClaw：聊天频道、Windows、语音路径；Hermes：桌面会话管理、按 Agent/profile 朗读 | “同一 Agent、多种入口”正在带来新的配置、状态与权限一致性要求 |

## 5. 差异化定位分析

以下目标用户为根据当前议题推断的适配场景，并非用户构成统计。

| 维度 | OpenClaw | Hermes Agent | ZeroClaw |
|---|---|---|---|
| **当前功能侧重** | 多频道接入、会话控制、技能与模型适配 | 长任务体验、桌面/TUI、插件及配置统一 | 会话数据、执行留痕、授权历史、成本核算 |
| **更匹配的场景** | 通过聊天频道或 CLI 操作助手、组合多模型与技能 | 同时使用桌面和终端、运行长回合或多个 Agent | 构建需要审计、检索和成本归因的 Agent 系统 |
| **架构关注点** | 网关与执行后端、技能和权限之间的协同 | 统一配置、上下文压缩、插件分发与多界面一致性 | 可重建索引、采集接口、结构化视图、仅追加账本 |
| **主要工程挑战** | 集成面广，回归与发布验证复杂 | 长任务不中断、插件凭据安全及跨入口行为一致 | 持久化语义、授权边界及跨模块一致性 |

其余 10 个项目缺少本窗口的具体动态，无法据此可靠比较技术路线或目标用户；不宜仅凭项目名称推断其定位。

## 6. 社区热度与成熟度

### 活跃度分层

1. **高活动、质量收敛：OpenClaw**  
   更新量最高，修复横跨用户路径和发布流水线。当前最关键的不是增加提案，而是完成审阅、回归验证和版本交付。

2. **持续迭代、体验与可靠性并进：Hermes Agent**  
   18 条 PR 涉及桌面体验、插件维护与稳定性。既有功能优化，也有安全和任务中断问题，属于增量建设与质量巩固并行。

3. **集中式基础设施建设：ZeroClaw**  
   4 条关联 PR 均由同一贡献者提交，其中两条为 XL。体现出方向一致的工程投入，但尚不足以证明广泛社区参与或持续快速迭代。

4. **观察不足：其余 10 个项目**  
   单日无活动，无法区分稳定维护、阶段性暂停或采集窗口差异。

### 热度与成熟度应分别判断

本批数据没有可验证的高热讨论：Hermes 的 4 条 Issue 均为零评论，PR 评论数普遍缺失，ZeroClaw 无 Issue 更新。因此，**开发活跃不等于社区讨论热烈，更不等于产品成熟**。成熟度还需结合发布节奏、修复交付率、回归率、安全响应及长期维护者分布评估。

## 7. 值得关注的趋势信号

### ① Agent 可靠性的评价单位正在从“回答”转向“完整任务”
CLI 正确退出、压缩后继续执行、中断状态可追溯，分别出现在三个活跃项目中。

**开发参考：**将“启动—执行—压缩—审批—中断—恢复—结束”作为完整测试链路，不能只测试单次模型调用。

### ② 长期记忆与历史数据正在成为权限系统的一部分
OpenClaw 的可信记忆写入需求与 ZeroClaw 的授权历史视图，都表明“能保存”与“谁能写、谁能读”必须同时设计。

**开发参考：**区分操作者、任务来源、内容来源与数据所有者，避免将单一 owner 标记作为全部信任判断。

### ③ 扩展能力越强，越需要稳定的来源与权限语义
技能同名冲突、插件命令差异和工具禁用副作用，都暴露出隐式规则带来的维护成本。

**开发参考：**提供确定的解析顺序、来源记录、权限解释和配置诊断，让用户能够回答“为何加载它、为何允许它”。

### ④ 成本与行为可观测性开始进入后端设计
ZeroClaw 的成本账本是明确实现提案；OpenClaw 的按频道思考等级需求则反映按场景分配推理预算的诉求。

**开发参考：**尽早统一会话、模型调用、Token、缓存用量和定价状态的关联方式，避免后期依赖日志拼接补账。

### ⑤ 当前更需要观察“交付兑现”，而非提案数量
三个活跃项目合计有 **56 条开放 PR 更新记录**，但没有新版本；OpenClaw 还存在发布与 CI 阻塞信号。

**决策参考：**后续优先跟踪关键修复是否合并、是否进入可安装版本、是否经过用户验证，而不是单纯比较 PR 数量。

---

**综合结论：**本窗口中，OpenClaw 最突出的是广泛集成场景下的质量治理，Hermes Agent 最突出的是长任务与多端工作体验，ZeroClaw 最突出的是可追溯、可授权、可核算的后端建设。技术选型应围绕接入场景、任务连续性和治理要求展开，并将“已有能力”与“待审提案”严格分开。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**报告日期：2026-12-03**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：按所提供的过去 24 小时数据汇总，记录中的创建、更新时间均为 2026-12-02。PR 仅提供 OPEN/CLOSED 状态，无法据此确认是否合并；PR 评论数字段缺失，不视为零评论。今日无新版本发布。

## 1. 今日速览

过去 24 小时共有 **4 条 Issue、18 条 PR 更新**，其中 16 条 PR 仍开放、2 条已关闭，开发活动主要集中在稳定性修复、桌面端体验和插件目录维护。按提交与更新量看，项目保持活跃，但由于缺少合并记录和 CI 结果，尚不能将这些活动等同于已交付成果。稳定性方面，值得重点关注上下文压缩超时、凭据回退、插件重定向携带 API Key，以及 Windows/WSL2 输入完整性问题。社区新增需求则围绕长期任务连续性、多 Agent 个性化配置和自动化生态集成展开；目前没有足够的评论或反应数据证明某一议题形成讨论热点。

## 2. 项目进展

### 已关闭的 PR：交付状态仍需核实

| PR | 变更内容 | 对项目的意义与状态限制 |
|---|---|---|
| [#163013：hermes-workflow 0.2.0](https://github.com/NousResearch/hermes-agent/pull/163013) | 维护者复制已审阅的插件目录升级，处理原分支无法 rebase 的问题，并保留原作者身份 | 推进工作流插件版本维护；**已关闭，但未提供合并证据** |
| [#163027：JS 自动格式化](https://github.com/NousResearch/hermes-agent/pull/163027) | 自动执行 `pnpm run fix` | 属于代码卫生维护。该工作流既可能在 CI 通过后合并，也可能在失败或主分支变动时关闭，不能仅凭 CLOSED 判断结果 |

**整体推进判断：**今日可确认的是形成了较多待审变更，而非核心功能已经落地。以下开放 PR 构成了主要推进方向：

- **配置统一**：[#163035](https://github.com/NousResearch/hermes-agent/pull/163035) 让经典 CLI 基于 `load_config()` 构建配置，减少独立默认值表与统一配置来源之间的偏差；属于配置重构计划的一步。
- **桌面侧栏完善**：[#163031](https://github.com/NousResearch/hermes-agent/pull/163031) 恢复项目拖拽排序并补充上移/下移操作；[#163015](https://github.com/NousResearch/hermes-agent/pull/163015) 增加会话筛选与排序。
- **插件目录维护**：[code-assurance-engine 0.1.3](https://github.com/NousResearch/hermes-agent/pull/163029)、[Thought We Wouldn't Notice v0.1.8](https://github.com/NousResearch/hermes-agent/pull/163025)、[Memanto 文档固定到已审阅提交](https://github.com/NousResearch/hermes-agent/pull/163014)、[nvidia-compass 更新](https://github.com/NousResearch/hermes-agent/pull/163012) 均仍待合并。

## 3. 社区热点

**没有可验证的“评论最多”或“反应最多”条目**：4 条 Issue 均为 0 评论、0 👍；所有 PR 的 👍 均为 0，评论数未提供。以下是按潜在影响筛选的观察议题，而非热度排名：

- **长任务中的决策连续性**：[Issue #162999](https://github.com/NousResearch/hermes-agent/issues/162999) 提议在压缩上下文时，按顺序逐字保留 Agent 自身的可见文字与动作，并引入可选上下文引擎及连续性评估。核心诉求不是单纯保存信息，而是避免 Agent 在压缩后放弃已经决定执行的计划。
- **多 Agent 并行时的个性化体验**：[Issue #163003](https://github.com/NousResearch/hermes-agent/issues/163003) 希望“朗读回复”按 Agent/profile 设置，而非整台机器统一设置，反映出并行使用多个 Agent 的场景。
- **命令扩展行为一致性**：[Issue #162998](https://github.com/NousResearch/hermes-agent/issues/162998) 指出 TUI/桌面 JSON-RPC 网关与其他入口在插件处理内置命令、未知命令方面存在差异，诉求是让插件跨界面行为更可预测。

## 4. Bug 与稳定性

以下按**潜在影响**排序；这是分析优先级，不替代仓库标签。除特别注明外，修复 PR 均为 OPEN，尚不能视为问题已解决。

| 优先关注 | 问题与影响 | 修复状态 |
|---|---|---|
| **凭据安全** | 8 个插件的共享 HTTP 客户端存在 API Key 随重定向继续发送的风险，拟限制密钥留在 API 主机 | 已有 [#163011](https://github.com/NousResearch/hermes-agent/pull/163011)，仓库标记 P3；未提供实际泄露证据 |
| **认证回归** | 存在实时凭据来源时，模型元数据认证逻辑仍可能附带已保存密钥；由官方插件 CI 测试暴露 | 已有 [#163036](https://github.com/NousResearch/hermes-agent/pull/163036) |
| **任务中断，P2** | API 调用前压缩超时会直接结束回合，并触发消息网关自动重置会话；PR 拟让超时后的请求仍满足上下文窗口限制 | 已有 [#163009](https://github.com/NousResearch/hermes-agent/pull/163009) |
| **输入完整性，P2** | WSL2 + Windows Terminal 下，按住 Enter 可能持续提交；另有分段 UTF-8 读取重组问题 | 已有 [#163022](https://github.com/NousResearch/hermes-agent/pull/163022) |
| **安装诊断误报，P2** | `hermes doctor` 将正常源码安装的更新通道记录误判为过期；按提示删除可能改变更新通道 | 已有 [#163033](https://github.com/NousResearch/hermes-agent/pull/163033) |
| **恢复后技能管理，P2** | 备份恢复的 profile 含内置技能文件，却可能缺少 `.bundled_manifest` 来源记录，现有同步条件无法正确恢复这些记录 | 已有 [#163017](https://github.com/NousResearch/hermes-agent/pull/163017) |
| **持久化性能，P2** | `state_meta` 前缀查询使用默认大小写不敏感的 `LIKE`，无法利用主键索引；大量 cron 回执场景会增加全表扫描 I/O | 已有 [#163030](https://github.com/NousResearch/hermes-agent/pull/163030) |
| **状态反馈，P2** | 长时间 prefill 不产生 reasoning token，导致桌面宠物未进入预期的 review 动画状态 | 已有 [#163010](https://github.com/NousResearch/hermes-agent/pull/163010) |
| **布局异常，P3** | 桌面 “Make it yours” 页面切换明暗主题后水平偏移、右边缘裁切 | 已有 [#163034](https://github.com/NousResearch/hermes-agent/pull/163034) |

另外，[#163025](https://github.com/NousResearch/hermes-agent/pull/163025) 被标记为 P2 Bug，但所给摘要未说明具体故障，暂不据此推断严重性或用户影响。

## 5. 功能请求与路线图信号

| 新需求 | 当前信号 | 近期落地判断 |
|---|---|---|
| [按 Agent/profile 设置回复朗读 #163003](https://github.com/NousResearch/hermes-agent/issues/163003) | P3，暂无对应实现 PR | 与多 Agent 桌面体验方向一致，但尚无交付依据 |
| [压缩后保留 Agent 原文及连续性评估 #162999](https://github.com/NousResearch/hermes-agent/issues/162999) | P3，提出可选上下文引擎方案 | 与压缩可靠性修复形成共同主题，但 [#163009](https://github.com/NousResearch/hermes-agent/pull/163009) 处理的是超时问题，并非该方案的实现 |
| [TUI 网关插件命令扩展 #162998](https://github.com/NousResearch/hermes-agent/issues/162998) | P3，暂无对应实现 PR | 需要进一步明确插件与内置命令的分发规则 |
| [n8n Hermes Agent 节点 #162996](https://github.com/NousResearch/hermes-agent/issues/162996) | P3，明确提出外部自动化集成需求 | 当前仅处于需求阶段，不能判断会进入下一版本 |

**更接近近期交付的候选项**是已有实现 PR 的桌面项目排序、会话筛选排序，以及配置统一重构；但没有版本计划或合并状态，不能确认它们将随下一版本发布。参见 [#163031](https://github.com/NousResearch/hermes-agent/pull/163031)、[#163015](https://github.com/NousResearch/hermes-agent/pull/163015)、[#163035](https://github.com/NousResearch/hermes-agent/pull/163035)。

## 6. 用户反馈摘要

**本批 Issue 没有评论，因此以下仅提炼自 Issue 正文，不代表评论共识或总体满意度。**

- **“朗读”也是任务完成提醒。** 用户在 Agent 执行长回合时会转去做其他事，希望通过语音获知完成状态；同时打开多个 Agent 时，需要单独控制哪些 Agent 发声。[#163003](https://github.com/NousResearch/hermes-agent/issues/163003)
- **用户关心计划能否持续执行，而不只是上下文是否被保存。** 压缩后偏离既定计划是明确提出的体验问题，但现有数据没有提供发生频率或 Hermes 专项评估结果。[#162999](https://github.com/NousResearch/hermes-agent/issues/162999)
- **外部工作流接入仍有门槛。** n8n 用户希望像使用现有 AI Agent 节点一样调用 Hermes，说明需求指向可复用的原生集成，而非仅靠手动调用。[#162996](https://github.com/NousResearch/hermes-agent/issues/162996)

## 7. 待处理积压

**无法识别“长期未响应”积压**：本批条目均为当日创建或更新，缺少历史等待时长、审阅记录和维护者响应数据。以下是当前待处理队列的关注建议：

1. **优先核实安全与认证修复**：确认重定向密钥保护和实时凭据优先逻辑的测试覆盖、影响范围与合并状态。[#163011](https://github.com/NousResearch/hermes-agent/pull/163011)、[#163036](https://github.com/NousResearch/hermes-agent/pull/163036)
2. **优先审阅会中断任务或影响输入的 P2 修复**：重点验证压缩超时后的会话行为，以及 Windows/WSL2 的 Enter 与 UTF-8 回归测试。[#163009](https://github.com/NousResearch/hermes-agent/pull/163009)、[#163022](https://github.com/NousResearch/hermes-agent/pull/163022)
3. **为新增需求补充初步分诊**：尤其是上下文连续性和 n8n 集成，需明确可接受方案、评估方式及维护边界。[#162999](https://github.com/NousResearch/hermes-agent/issues/162999)、[#162996](https://github.com/NousResearch/hermes-agent/issues/162996)

**健康度结论：**开发输入活跃，稳定性与插件维护覆盖面较广；但 16 条开放 PR 的审阅、测试和合并结果仍是下一阶段观察重点。现有数据不足以评价长期积压、合并效率或用户满意度。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-03**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> 统计口径：基于所提供的过去 24 小时数据；4 条 PR 均创建、更新于 2026-12-02，当前均为 OPEN。以下区分“提交中的能力”与“已合并成果”，不将 PR 提案视为已上线功能。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **4 条 PR 更新、0 条 Issue 更新，无新版本发布**，活动集中在开发侧。4 条 PR 均由同一位贡献者 NiuBlibing 提交，围绕会话索引、执行过程采集、授权历史读取和成本账本展开，呈现出较一致的基础设施建设方向。今日没有 PR 合并或关闭，因此可确认的进展是**新增待审实现，而非功能交付**。整体活跃度可评为**开发侧集中活跃、社区讨论活跃度无法判断**：评论数均为 `undefined`，不能据此视为零评论；已有数据中的点赞数均为 0。

项目入口：[GitHub 仓库](https://github.com/zeroclaw-labs/zeroclaw)

## 2. 项目进展

**今日无已合并或关闭的重要 PR。** 当前推进主要体现在以下 4 项待审工作：

| PR | 拟推进的能力 | 价值与当前边界 |
|---|---|---|
| [#12930：持久化可重建的会话索引](https://github.com/zeroclaw-labs/zeroclaw/pull/12930) | 为 `SessionIndexRecord` 投影建立可重建索引，保存身份、标题、创建来源、工作目录、Git 等会话列表元数据 | 有助于快速发现与检索会话；仍待审查，不能据此确认已有性能或恢复能力提升 |
| [#12931：定义会话采集端口](https://github.com/zeroclaw-labs/zeroclaw/pull/12931) | 定义用于记录模型提供方调度、工具执行、审批、模型切换、上下文转换、子智能体、交付及中断结果的 API 端口 | 为智能体执行过程留痕提供接口基础；API 定义不等同于完整采集链路已接通 |
| [#12933：授权的结构化历史视图](https://github.com/zeroclaw-labs/zeroclaw/pull/12933) | 增加带授权的历史与上下文读取视图，将历史消息附件表示为显式类型化引用 | 指向更可靠的历史读取与附件表达，减少依靠文本推断附件的需求；授权实现仍需审查 |
| [#12934：后端原生成本账本](https://github.com/zeroclaw-labs/zeroclaw/pull/12934) | 在会话事件之外增加仅追加成本账本，记录会话 ID、智能体别名、模型、时间、输入输出 Token、缓存 Token 与定价状态等 | 为会话级成本归因和用量核算打基础；尚不能视为已提供完整账单或报表功能 |

**推进幅度判断：** 这批变更覆盖了“会话发现—执行留痕—历史读取—成本核算”多个环节，方向较完整；但 4 项全部待合并，当前成果仍处于实现与评审阶段。其中 [#12933](https://github.com/zeroclaw-labs/zeroclaw/pull/12933) 和 [#12934](https://github.com/zeroclaw-labs/zeroclaw/pull/12934) 均标有 `size:XL`，且涉及多个模块，值得关注审查成本及跨模块一致性。

## 3. 社区热点

**无法按讨论热度排序。** 本次没有 Issue 更新，4 条 PR 的评论数均缺失，点赞均为 0；因此下列仅是值得关注的技术议题，而非已证实的社区热点。

- **智能体运行成本能否准确归因？**  
  [成本账本 PR #12934](https://github.com/zeroclaw-labs/zeroclaw/pull/12934) 将模型用量、缓存 Token 和定价状态与会话关联，体现了对成本可观测性的投入。其背后可能对应多模型、多智能体场景下的用量核算需求，但没有用户评论可验证需求热度。

- **历史上下文能否被安全、结构化地读取？**  
  [结构化历史视图 PR #12933](https://github.com/zeroclaw-labs/zeroclaw/pull/12933) 同时涉及授权和附件类型化表达，关注点不仅是“读到历史”，也包括访问边界与数据表达的准确性。

- **复杂执行过程能否留下可追溯记录？**  
  [会话采集端口 PR #12931](https://github.com/zeroclaw-labs/zeroclaw/pull/12931) 覆盖审批、子智能体、中断等环节，显示采集范围正从消息本身扩展到智能体执行生命周期。

## 4. Bug 与稳定性

**今日数据中未提供新增 Bug、崩溃或回归报告，也没有可确认的对应修复 PR。** 这仅代表本次数据没有相关记录，不代表项目不存在稳定性问题。

以下是待审变更的**建议验证重点，不是已知缺陷**：

| 优先关注程度 | 建议验证项 | 关联 PR |
|---|---|---|
| 高 | 历史和上下文读取的授权边界，以及附件引用是否可能泄露未授权信息 | [#12933](https://github.com/zeroclaw-labs/zeroclaw/pull/12933) |
| 中 | 成本记录是否重复或遗漏，缓存 Token 与定价状态的核算语义是否一致 | [#12934](https://github.com/zeroclaw-labs/zeroclaw/pull/12934) |
| 中 | 会话索引重建后是否与原始数据一致，异常退出后是否可恢复 | [#12930](https://github.com/zeroclaw-labs/zeroclaw/pull/12930) |
| 中 | 工具执行、审批、子智能体和中断等路径的采集语义是否完整一致 | [#12931](https://github.com/zeroclaw-labs/zeroclaw/pull/12931) |

## 5. 功能请求与路线图信号

**今日没有可直接归因于用户的新功能请求。** 从待审 PR 可观察到以下开发方向，但不能据此认定为已承诺路线图：

- **会话管理基础设施强化**：通过可重建索引支撑会话列表和快速查找。见 [#12930](https://github.com/zeroclaw-labs/zeroclaw/pull/12930)。
- **智能体过程可观测性增强**：为模型调用、工具执行、审批和中断等事件建立采集接口。见 [#12931](https://github.com/zeroclaw-labs/zeroclaw/pull/12931)。
- **历史读取的结构化与权限控制**：将历史内容作为受授权约束的数据视图提供。见 [#12933](https://github.com/zeroclaw-labs/zeroclaw/pull/12933)。
- **成本追踪后端化**：在后端持久化细粒度用量与成本相关信息。见 [#12934](https://github.com/zeroclaw-labs/zeroclaw/pull/12934)。

**下一版本判断：** 这些方向已有具体 PR，较纯概念提议更接近落地；但缺少维护者评审、合并计划和里程碑信息，尚无法可靠判断哪些会进入下一版本。

## 6. 用户反馈摘要

**本次没有可提炼的真实用户评论。** 数据中无 Issue 更新，PR 也未提供评论正文，因此无法判断用户满意度、明确痛点或典型使用场景。

仅从实现方向看，会话找回、执行追溯、历史附件读取和成本归因是潜在使用场景；这些是对开发意图的解读，不应当作用户反馈。相关依据：[会话索引](https://github.com/zeroclaw-labs/zeroclaw/pull/12930)、[采集端口](https://github.com/zeroclaw-labs/zeroclaw/pull/12931)、[历史视图](https://github.com/zeroclaw-labs/zeroclaw/pull/12933)、[成本账本](https://github.com/zeroclaw-labs/zeroclaw/pull/12934)。

## 7. 待处理积压

**无法识别长期未响应的积压。** 本次 4 条 PR 均于 2026-12-02 创建，不能将它们列为长期积压；也缺少更早的 Issue/PR 和维护者响应记录。

建议维护者近期关注：

- **明确相关 PR 的依赖与合并顺序**：会话索引、采集接口、历史视图和成本账本在概念上关联紧密，宜核对公共数据结构和接口约定。见 [#12930](https://github.com/zeroclaw-labs/zeroclaw/pull/12930)、[#12931](https://github.com/zeroclaw-labs/zeroclaw/pull/12931)、[#12933](https://github.com/zeroclaw-labs/zeroclaw/pull/12933)、[#12934](https://github.com/zeroclaw-labs/zeroclaw/pull/12934)。
- **为大型变更安排分层审查**：优先关注授权、持久化一致性和成本核算语义；两个 XL PR 可考虑按关注领域组织评审。见 [#12933](https://github.com/zeroclaw-labs/zeroclaw/pull/12933)、[#12934](https://github.com/zeroclaw-labs/zeroclaw/pull/12934)。

**健康度结论：** 今日呈现出方向一致的基础设施开发活动，但尚无合并交付。后续关键观察点是这批关联变更能否获得充分评审、验证并逐步合入；仅凭本次窗口，无法评价长期维护响应速度、社区满意度或发布稳定性。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*