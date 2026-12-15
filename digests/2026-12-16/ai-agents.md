# OpenClaw 生态日报 2026-12-16

> Issues: 61 | PRs: 77 | 覆盖项目: 13 个 | 生成时间: 2026-12-15 17:00 UTC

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
**日期：2026-12-16** · [GitHub 仓库](https://github.com/openclaw/openclaw)

> **统计口径**：基于提供的过去 24 小时数据；明细更新时间主要为 12 月 15 日。Issue 展示 50/61 条，PR 展示 30/77 条，因此主题分析不代表全部活动。PR 的 `CLOSED` 未区分“已合并”与“未合并关闭”；评论正文与完整 Release Notes 未提供，以下不将关闭等同于修复上线，也不推断未展示的评论观点。

## 1. 今日速览

OpenClaw 过去 24 小时有 **61 条 Issue 更新、77 条 PR 更新和 2 个版本发布记录**，开发与问题分流活跃度高，其中 Issue 新开/活跃 43 条、关闭 18 条，PR 待合并 54 条、已合并/关闭 23 条。产品演进继续围绕移动端交互、运行中纠正 Agent，以及多模型与插件生态展开，但当前修复工作明显集中在升级链路、插件生命周期和会话维护。稳定性方面，出现带 **P0 标签的 iOS 凭据持久化报告**，以及误删 Agent、插件更新导致会话失效、Gateway 无法启动等 P1 问题，需要优先验证和处置。总体判断是：**项目迭代活跃、修复响应可见，但升级与长时运行场景仍存在较高运维风险**；现有数据不足以判断积压是在扩大还是收敛。[项目活动](https://github.com/openclaw/openclaw)

## 2. 版本发布

### v2026.12.15-beta.1：增强不中断主任务的交互能力

- **已确认更新**：iPhone 可从已保存聊天打开 **Side Chat**，围绕原对话提问，而不打断 Agent 正在执行的工作。关联 [#220405](https://github.com/openclaw/openclaw/pull/220405)、[#220404](https://github.com/openclaw/openclaw/issues/220404)。
- **部分可见更新**：发布摘要提到，ACP Agent 工作期间可以接收纠正消息并在执行过程中响应；但后续文本截断，具体适用范围与限制尚不能确认。[版本详情](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.1)
- **破坏性变更**：所给摘要未列出，**不能据此认定没有破坏性变更**。升级前应核对完整发布说明。[版本详情](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.1)
- **迁移注意**：已有从 `2026.12.12` 升级后无法识别原有 launcher 的回归报告；修复 PR 已提出，但仍为 OPEN。依赖系统服务部署的用户宜先验证 launcher 识别与 Gateway 重启。[Issue #223366](https://github.com/openclaw/openclaw/issues/223366) · [修复 PR #223409](https://github.com/openclaw/openclaw/pull/223409)

### v2026.12.12：大规模稳定版发布记录

- 发布页标注包含 **2,017 commits、1,278 PR、200 位贡献者**，体现该版本的集成规模；这些不是今日贡献量。提供的正文仅展示说明入口，无法可靠列出功能清单、破坏性变更或完整迁移步骤。[版本详情](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12)
- **升级核验重点**：已有升级通道选择错误、npm-global 安装更新失败，以及已包含的停机修复未实际生效等报告。建议确认实际安装版本、运行中的 Gateway 行为及所选更新通道，而非只看更新命令是否成功退出。[#223334](https://github.com/openclaw/openclaw/issues/223334) · [#223246](https://github.com/openclaw/openclaw/issues/223246) · [#223365](https://github.com/openclaw/openclaw/issues/223365)

## 3. 项目进展

### 已关闭的重要 PR：运行时正确性与工程效率并进

以下均可确认 **PR 已关闭**，但无法从现有数据确认是否合并或进入发行版。

| PR | 目标与推进价值 |
|---|---|
| [#223352](https://github.com/openclaw/openclaw/pull/223352) | 处理另一个请求结束后，聊天使用的插件 generation 被提前退休的问题，涉及并发会话的插件可用性。 |
| [#222953](https://github.com/openclaw/openclaw/pull/222953) | 针对更新暂存阶段提前迁移共享数据库、导致旧 Gateway 无法重启的风险提出修复，关系到升级隔离与回退能力。 |
| [#222891](https://github.com/openclaw/openclaw/pull/222891) | 调整重试抖动，避免大量请求因等待时间被裁剪而再次集中重试，目标是降低失败后的同步重试压力。 |
| [#223413](https://github.com/openclaw/openclaw/pull/223413) | 在扩展 lint 分片间共享 SDK 准备过程，减少重复初始化，提高 CI 效率。 |
| [#223324](https://github.com/openclaw/openclaw/pull/223324) | 保留 Linux AWS 验证环境的原生 checkout 身份，使验证机器能够复用，降低开发验证摩擦。 |

**进展评价**：本轮工作偏向“让现有系统更可靠、更易验证”，而非大规模新增功能。上述运行时修复若已合并，将直接改善并发请求、升级回退与请求恢复能力；但其交付状态仍需核验。[PR 列表](https://github.com/openclaw/openclaw/pulls)

### 待合并的关键进展

- **Codex 插件原地更新后的会话恢复**：[#223276](https://github.com/openclaw/openclaw/pull/223276) 为 P1，标记为可供维护者审阅，同时带兼容性风险标签。目标是避免插件替换后必须重启 Gateway 才能继续聊天。
- **模型兼容性与会话维护**：DeepSeek 工具调用后手动压缩失败、SQLite 维护遇忙会话中断整批处理，均已有 OPEN 修复 PR。[#223433](https://github.com/openclaw/openclaw/pull/223433) · [#223430](https://github.com/openclaw/openclaw/pull/223430)

## 4. 社区热点

可见 Issue 的最高评论数仅为 **4 条**，全部展示条目的 👍 均为 0，因此当前热点主要体现为问题讨论，而不是大规模社区共识。PR 评论数字段为 `undefined`，不能进行讨论热度排名。

| 热点 | 活跃度 | 背后的诉求 |
|---|---:|---|
| [#222532：允许配置后台命令的 20 轮暂停阈值](https://github.com/openclaw/openclaw/issues/222532) | 4 评论 | 命令已成功，但验证、汇报仍被自动暂停机制阻断；无人值守用户希望自主执行边界可配置。 |
| [#223144：插件安装/重载使当前轮次及 fallback 全部失败](https://github.com/openclaw/openclaw/issues/223144) | 4 评论 | 用户期待维护操作与正在执行的任务相互隔离，重试与备用模型真正具备恢复能力。 |
| [#222571：非实时交互会话无法准入](https://github.com/openclaw/openclaw/issues/222571) | 3 评论 | 新 Agent、cron、跨会话发送都需要与普通聊天同等可靠的 MCP 认证与启动路径。 |
| [#223369：按显示名删除时误选其他 Agent](https://github.com/openclaw/openclaw/issues/223369) | 2 评论 | 多 Agent 管理需要精确身份匹配与破坏性操作保护，而不能依赖模糊选择。 |

## 5. Bug 与稳定性

按已有优先级标签与潜在影响排列；“未见 fix PR”仅指提供的明细中没有明确对应项。

| 严重度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P0，待补充信息** | iOS 配对两台 Gateway 后，iPhone 每次重启都会丢失其中一台的 token，迫使用户重新登录。[#223264](https://github.com/openclaw/openclaw/issues/223264) | 未见对应 fix PR；需维护者复核。虽有 P0/发布阻断标签，但报告中的 Beta blocker 字段为 No，不宜直接认定为全局发布阻断。 |
| **P1 / 数据损失风险** | `agents delete` 接收显示名时可能误删另一个 Agent，并将其 workspace 移入废纸篓。[#223369](https://github.com/openclaw/openclaw/issues/223369) | 未见 fix PR；标记为可排队修复。处置前应避免以显示名执行删除并备份工作区。 |
| **P1 / Gateway 不可用** | 自动安装已启用但缺少配置的插件后，更新或重启可能使 Gateway 持续不可用。[#223377](https://github.com/openclaw/openclaw/issues/223377) | 标签显示有关联 OPEN PR，但本次明细未给出对应编号。 |
| **P1 / 消息与恢复失败** | 运行中安装或重载插件后，同模型重试及所有 fallback 均报 “This operation was aborted”。[#223144](https://github.com/openclaw/openclaw/issues/223144) | 未见明确对应 fix PR。不能将其他插件生命周期 PR 直接视为该问题已修复。 |
| **P1 / 自动化会话不可用** | 新 Agent、cron 和跨会话发送可能立即遭遇 MCP 认证错误。[#222571](https://github.com/openclaw/openclaw/issues/222571) | 未见 fix PR；仍需信息与维护者审查。 |
| **P2 / 备份不可恢复** | Git LFS 跟踪 JSONL 表时，备份创建报告成功，但 verify/restore 失败。[#223333](https://github.com/openclaw/openclaw/issues/223333) | 未见 fix PR；备份使用者应优先做恢复演练。 |
| **P2 / 升级回归** | Beta 无法识别稳定版 launcher；`update --channel` 使用旧通道而非本次指定值。[#223366](https://github.com/openclaw/openclaw/issues/223366) · [#223334](https://github.com/openclaw/openclaw/issues/223334) | launcher 已有 OPEN [#223409](https://github.com/openclaw/openclaw/pull/223409)；通道问题未见对应 PR。 |
| **P2 / 运行中资源被回收** | `node run` 未取得 release lease，更新清理可能删除仍被运行节点使用的版本目录。[#223227](https://github.com/openclaw/openclaw/issues/223227) | 未见 fix PR；影响长时运行节点及 Windows 清理行为。 |
| **P2 / 会话维护失败** | cron 准备与 SQLite 清理发生冲突，错误日志还被记录为 `{}`。[#223360](https://github.com/openclaw/openclaw/issues/223360) | OPEN [#223430](https://github.com/openclaw/openclaw/pull/223430)，拟跳过忙会话而非中止整批维护。 |
| **P2 / 调度漏跑** | Lord Howe 前拨 30 分钟后，cron 跳过第一个有效运行时点。[#223357](https://github.com/openclaw/openclaw/issues/223357) | OPEN [#223384](https://github.com/openclaw/openclaw/pull/223384)，仍需补充验证证据。 |

另有静默 cron 修复仍向 Telegram 发送上下文警告的问题已关闭，但仅凭 Issue 状态无法确认修复在哪个版本生效。[#223305](https://github.com/openclaw/openclaw/issues/223305)

## 6. 功能请求与路线图信号

### 有明确实现，较值得关注近期交付

- **Google Live 自定义复制音色**：已有对应修复 PR，使 Talk 将复制音色按正确字段传递。不过仍处于需要验证证据、涉及安全边界的阶段，不能视为已确定进入下一版本。[Issue #223240](https://github.com/openclaw/openclaw/issues/223240) · [PR #223241](https://github.com/openclaw/openclaw/pull/223241)
- **聊天启动性能**：缩小 effort picker 启动依赖，降低 Chat 加载的 JavaScript 体积，同时保留现有选项。变更范围较小、问题与 PR 对应清楚，是近期可交付的优化候选。[Issue #223417](https://github.com/openclaw/openclaw/issues/223417) · [PR #223418](https://github.com/openclaw/openclaw/pull/223418)
- **Code Mode 配置一致性**：模型 profile 为本地、参与式轮次与 worker 提供一致默认值的重构已提出，但 PR 为 XL 且等待作者处理，集成不确定性较高。[PR #223322](https://github.com/openclaw/openclaw/pull/223322)

### 尚需产品或安全决策

- **后台自主执行阈值可配置**：反映从交互助手向无人值守 Agent 的需求扩展，仍需平衡自主性、成本与失控保护。[#222532](https://github.com/openclaw/openclaw/issues/222532)
- **运维可观测性**：用户希望本地健康端点报告实际运行 build，并可量化审计积压及写入不确定性；二者都指向“命令成功不等于系统状态已确认”的治理诉求。[#223341](https://github.com/openclaw/openclaw/issues/223341) · [#223301](https://github.com/openclaw/openclaw/issues/223301)
- **生态与长期安全**：Lazu provider 插件、浏览器后量子设备证明均为提案，当前未见明确实现 PR，不宜预测为下一版本内容。[#223254](https://github.com/openclaw/openclaw/issues/223254) · [#223290](https://github.com/openclaw/openclaw/issues/223290)

## 7. 用户反馈摘要

**以下依据 Issue 正文摘要提炼，不是对未提供评论的引用。**

- **“任务不该等我再发一句话才能完成。”** 发布监控、cron 等场景暴露了后台轮次暂停与非交互认证链路的问题，用户需要真正闭环的无人值守执行。[#222532](https://github.com/openclaw/openclaw/issues/222532) · [#222571](https://github.com/openclaw/openclaw/issues/222571)
- **“升级成功，不代表运行状态正确。”** launcher 识别、通道选择和停机修复未生效的反馈，说明用户最痛苦的是软件包状态、服务状态与运行行为不一致。[#223366](https://github.com/openclaw/openclaw/issues/223366) · [#223334](https://github.com/openclaw/openclaw/issues/223334) · [#223365](https://github.com/openclaw/openclaw/issues/223365)
- **“维护或纠正指令不应打断工作。”** 插件重载可能破坏 fallback，Claude CLI 长命令期间又不能及时读取新消息，削弱了用户对执行可控性的信任。[#223144](https://github.com/openclaw/openclaw/issues/223144) · [#223345](https://github.com/openclaw/openclaw/issues/223345)
- **“界面需要解释权限与状态，而不只是等待。”** 缺少 `operator.read` 时模型设置无限加载，以及 Codex 已保存权限与当前生效审批状态混淆，都体现出状态反馈不足。[#223259](https://github.com/openclaw/openclaw/issues/223259) · [#223396](https://github.com/openclaw/openclaw/issues/223396)

**满意度边界**：本批数据主要是缺陷与需求记录，没有足够直接正面反馈，不能据此推断整体用户满意度。

## 8. 待处理积压

当前明细创建时间集中于 12 月 14—15 日，**不足以识别“长期未响应”事项**；也没有完整维护者回复记录。以下是应优先跟进的待处理项，而非长期滞留结论：

| 待跟进项 | 维护建议 |
|---|---|
| [#223264：iOS token 丢失](https://github.com/openclaw/openclaw/issues/223264) | 尽快补齐重启、双 Gateway、凭据存储的复现矩阵，澄清 P0 标签与实际发布阻断范围。 |
| [#223369：误删 Agent](https://github.com/openclaw/openclaw/issues/223369) | 优先安排修复与回归测试，重点覆盖显示名、ID、前缀和中文名称的冲突匹配。 |
| [#222571：非交互会话认证失败](https://github.com/openclaw/openclaw/issues/222571) | 区分配置问题与公共准入链路缺陷，明确所需日志，避免自动化场景持续失效。 |
| [#223276：Codex 插件更新后会话恢复](https://github.com/openclaw/openclaw/pull/223276) | 已待维护者审阅，建议优先完成兼容性审查及更新前后会话连续性测试。 |
| [#223333：LFS 备份不可恢复](https://github.com/openclaw/openclaw/issues/223333) | 优先消除“成功但不可恢复”的误导，修复前至少明确告警与支持边界。 |

**健康度结论**：OpenClaw 展现了高活跃度和持续的修复投入，多个具体问题已形成对应 PR。接下来最能改善项目健康度的不是增加变更数量，而是完成 **高风险修复验证、升级状态核验、备份恢复验证，以及明确标注修复进入哪个版本**。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-16｜依据所提供的过去 24 小时项目动态**

> **口径说明**：Issues、PR 数均指窗口内更新条目，不是新增数量或全仓库存量；部分项目明细不完整、时间窗口存在偏差。PR 的 `CLOSED` 不能等同于已合并或已发布。以下健康度评价仅反映本批数据中的活跃度、风险及修复信号，不构成长期排名。

## 1. 生态全景

个人 AI 助手生态的竞争重点，正从“接入更多模型和工具”转向“长期运行、可中途干预、结果可信”的工程能力。本批 13 个项目合计记录 **147 条 Issue 更新、215 条 PR 更新、5 条 Release 记录**，开发活动主要集中在 OpenClaw、Hermes Agent、ZeroClaw、LobsterAI、CoPaw 和 NanoBot。跨项目问题集中于长会话压缩、消息与任务状态一致性、插件生命周期、跨端成果交付及安全策略执行，说明复杂真实工作流正在检验系统边界。与此同时，多数修复仍缺少明确的合并和版本归属证据，**贡献活跃不等于交付成熟，无活动也不等于项目停滞**。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 窗口内健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | **61** | **77** | 2 条：`v2026.12.15-beta.1`、`v2026.12.12` | 活跃度最高，修复投入明显；升级、插件生命周期及高优先级缺陷带来较高验证压力 |
| **Hermes Agent** | **50** | **50** | 1 条：`v1.0.4` Canary | 开发与生态扩展活跃；长会话压缩、消息抢占和多网关状态风险集中 |
| **ZeroClaw** | 8 | **26** | 无 | 修复提案充足，窗口内无 PR 关闭；记忆数据完整性与隔离边界应优先处理 |
| **LobsterAI** | 1 | **22** | 无 | 跨端与任务恢复持续加固；20 条 PR 已关闭，但实际合并及发布范围待确认 |
| **CoPaw** | 10 | **18** | 1 条：`v2.3.1` | 移动入口扩展与修复并行；16 条 PR 开放，长会话、备份和治理风险需跟进 |
| **NanoBot** | 15 | **16** | 1 条：`v0.5.1` | 客户端可靠性重构明确；工具结果、渠道回执和回复关联仍有一致性风险 |
| **NanoClaw** | 2 | 4 | 无 | 小规模工程维护；凭据配置规范和容器审计追溯是主要关注点 |
| **PicoClaw** | 0 | 1 | 无 | 仅一条关闭 PR，说明不足，无法确认交付增量 |
| **ZeptoClaw** | 0 | 1 | 无 | 仅自动化工具链升级，兼容性及审查结果待验证 |
| **NullClaw** | 0 | 0 | 无 | 本窗口无活动，无法据此评价长期健康度 |
| **IronClaw** | 0 | 0 | 无 | 同上 |
| **TinyClaw** | 0 | 0 | 无 | 同上 |
| **Moltis** | 0 | 0 | 无 | 同上 |

**数据质量提醒**：NanoClaw 条目链接指向 `nanocoai/nanoclaw`，CoPaw 条目指向 `agentscope-ai/QwenPaw`；进行选型尽调前，应核实仓库归属及版本关系。

## 3. OpenClaw 在生态中的定位

### 优势：综合能力覆盖与工程活动领先

- **窗口内活动量领先**：OpenClaw 占本批 Issue 更新约 **41.5%**、PR 更新约 **35.8%**，体现出较强的问题发现与贡献活动。
- **可见能力覆盖较广**：同时涉及 iOS、Gateway、多 Agent、多模型、ACP、插件及后台调度，属于综合型个人助手平台路线。
- **运行中协作已有发布证据**：Beta 明确包含 iPhone Side Chat，可围绕原对话提问而不打断主任务；ACP 执行中纠正也出现在发布摘要中，但范围尚不完整。
- **存在较大规模协作基础**：`v2026.12.12` 标注 2,017 commits、1,278 PR、200 位贡献者，说明该版本集成规模较大；这些不能作为今日贡献量，也不足以直接排名各项目总社区规模。

### 技术路线差异

| 对比项目 | OpenClaw 的相对侧重 | 对方在本窗口的突出方向 |
|---|---|---|
| Hermes Agent | 移动交互、Gateway 运维及插件运行时管理 | Desktop、多网关、持久目标与长会话连续性 |
| NanoBot | 综合平台覆盖、系统服务升级和插件生命周期 | WebUI 客户端状态集中管理、多消息渠道一致性 |
| LobsterAI | 多模型、插件和自动化运行平台 | DSH 任务控制、桌面执行与移动端成果交付 |
| CoPaw | iOS 原生交互与 Gateway 运行维护 | Mobile Web、云/本地工作区及跨入口统一执行控制 |
| ZeroClaw | 广覆盖助手平台与交互体验 | 记忆后端、daemon 在线管理及系统隔离边界 |

### 主要代价：广覆盖带来更复杂的运行风险

OpenClaw 的问题横跨凭据持久化、Agent 删除、插件热更新、数据库迁移、launcher 和 release lease。其挑战不只是单点 Bug，而是**升级、并发请求、资源回收和持久状态之间的协调**。

**定位结论**：OpenClaw 是本批数据中活动量最大、可见能力覆盖较广的综合型平台，但不能据此认定稳定性领先。对生产使用者，升级回归、破坏性操作保护和恢复验证应与功能评估同等重要。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求与共同问题 |
|---|---|---|
| **长会话与上下文生命周期** | OpenClaw、Hermes、CoPaw、NanoBot | 压缩触发可靠、token 估算准确、工具结果可保留、检查点开销可控；Hermes 与 CoPaw 已出现影响持续可用性的报告 |
| **不中断任务的执行中干预** | OpenClaw、LobsterAI、CoPaw | Side Chat、纠正消息、`steer`、可操作队列；用户希望补充要求，而不是停止后重启任务 |
| **消息与结果端到端一致性** | NanoBot、LobsterAI、Hermes、OpenClaw | 投递回执真实、工具结果不丢失、回复关联正确、重复消息不抢占有效任务、成果文件完整可取回 |
| **插件与运行资源生命周期** | OpenClaw、Hermes、CoPaw、LobsterAI | 热更新不破坏会话、依赖可恢复、旧环境可清理、停止监听后旧回调失效 |
| **跨端、多网关与混合部署** | OpenClaw、Hermes、NanoBot、LobsterAI、CoPaw | 手机发起任务、桌面或云端执行；明确路由、附件归属、网关隔离和实际执行设备 |
| **安全策略与审计追溯** | ZeroClaw、NanoClaw、CoPaw、Hermes、NanoBot | 隔离是否真实生效、策略异常是否 fail-open、凭据是否进入对话、容器能否追溯到会话、安装依赖是否固定 |
| **持久化与恢复可信度** | ZeroClaw、OpenClaw、CoPaw | 更新失败不丢旧数据、清空后不复活、备份成功必须能恢复、升级后运行状态可核验 |

**共同主线**：这些方向都在解决同一个问题——将“模型完成一次回答”升级为“系统完成一项可验证的工作”。

## 5. 差异化定位分析

以下定位依据本窗口可见能力与开发重心，不代表完整产品边界。

| 项目 | 功能侧重 | 更匹配的用户/场景 | 可见架构特征 |
|---|---|---|---|
| **OpenClaw** | 综合助手、移动协作、多模型插件、后台自动化 | 多 Agent、多入口及自托管运维需求较多的用户 | Gateway、插件 generation、系统服务与版本资源生命周期 |
| **Hermes Agent** | 长任务、Desktop、多网关及工具生态 | 长会话、委派执行、本地与云混合使用者 | 持久状态恢复、压缩链路、profile 路由与插件目录 |
| **NanoBot** | 多渠道助手、WebUI 与桌面工作台 | 消息平台用户、渠道集成开发者 | 客户端核心统一 outbox、重连、回放和停止状态 |
| **LobsterAI** | 桌面任务执行、移动控制、文件与内容创作 | 跨设备办公、文档/PPT 与远程任务用户 | DSH 执行控制、Electron 桌面、移动端设备选择与文件同步 |
| **CoPaw** | Console、Mobile Web、云/本地工作区 | 工作区协作、审批及自托管用户 | 多入口执行协调、插件运行时、备份与治理体系 |
| **ZeroClaw** | 记忆、daemon 管理、渠道及隔离 | 重视持久化、在线配置和部署控制的开发者 | 多记忆后端、运行时重配置、Landlock 等边界控制 |
| **NanoClaw** | 容器运行的安全运维与工程质量 | 重视执行环境审计和凭据处理的用户 | 容器执行线索、加固镜像及 CI 静态检查 |
| **其他项目** | 本窗口信息不足 | 不宜仅据项目名称或低活动量推断 | 无法可靠比较完整架构与目标用户 |

## 6. 社区热度与成熟度

### 活跃度分层

- **高活动层：OpenClaw、Hermes Agent。** 两者合计占本批 Issue 更新约 **75.5%**、PR 更新约 **59.1%**；既有功能推进，也承受复杂工作流带来的稳定性压力。
- **持续迭代层：ZeroClaw、LobsterAI、CoPaw、NanoBot。** PR 更新在 16–26 条之间，但推进重点不同：ZeroClaw 偏记忆与安全，LobsterAI 偏任务与跨端交付，CoPaw 偏移动扩展与运行时控制，NanoBot 偏客户端可靠性。
- **低活动维护层：NanoClaw、PicoClaw、ZeptoClaw。** 样本小，不能直接比较吞吐、响应效率或产品成熟度。
- **无可见活动层：NullClaw、IronClaw、TinyClaw、Moltis。** 单日静默不构成停维证据。

### 快速迭代与质量巩固并非互斥

**OpenClaw、Hermes、CoPaw、LobsterAI**更明显地体现“扩能力与补可靠性并行”；**NanoBot、ZeroClaw、NanoClaw**在本窗口更偏向质量巩固。尤其是 NanoBot 的共享客户端状态管理、ZeroClaw 的失败安全修复，属于比零散补丁更具结构性的工程方向，但交付效果仍待验证。

### 讨论热度不足以支持社区规模排名

可见 Issue 最高评论数仅为 **2–4 条**，展示条目点赞普遍为 0，PR 评论数据又缺失。因此，应区分：

- **开发活动量**：可观察；
- **广泛用户共识、满意度及总社区规模**：证据不足；
- **问题影响范围**：不能用评论数量替代。

NanoBot、ZeroClaw 还存在单一报告者集中提交问题的情况，更可能体现系统性排查，而不是同等数量的独立用户受影响。

## 7. 值得关注的趋势信号

### 1. “成功”正在被重新定义为可验证的端到端完成

NanoBot 的附件假成功、LobsterAI 的文件交付遗漏、OpenClaw 的升级状态不一致，以及 CoPaw 的备份风险，说明命令返回或模型总结都不能充当最终证据。

**开发建议**：分别记录执行完成、状态提交、渠道投递和成果可访问性；只有核验最终状态后，才标记任务成功。

### 2. 执行中协作成为重要产品能力

OpenClaw、LobsterAI 和 CoPaw 分别出现 Side Chat、steer 或统一队列方向。用户需要在任务继续运行的同时纠偏，而非在“完全放手”和“立即停止”之间二选一。

**开发建议**：将旁路提问、执行中纠正、排队消息、停止请求建模为不同操作，明确各自何时生效。

### 3. 上下文管理已成为可用性基础设施

Hermes 的压缩故障与 CoPaw 的中文估算偏差表明，上下文管理不仅影响成本，也决定长任务能否继续运行。

**开发建议**：覆盖 CJK、多模态和工具密集场景；为压缩建立触发、执行、提交及完成遥测，并识别“重复尝试但无进展”。

### 4. 混合部署推动状态归属显式化

多个项目都面临“界面所在设备不等于任务执行设备”的问题，进一步影响附件路径、模型路由、凭据、历史记录和后台调度。

**开发建议**：在数据模型和 UI 中显式展示 workspace、gateway、agent、实际模型及执行设备，而不是依赖隐式默认值。

### 5. 安全竞争从权限配置延伸到运行时有效性

ZeroClaw 的 Landlock 风险、Hermes 与 CoPaw 的策略执行修复、NanoClaw 的凭据指引问题，说明“配置了策略”并不意味着策略真正生效。

**开发建议**：优先验证失败路径、策略异常传播、隔离探测和凭据注入方式；供应链及审计风险报告不应被误读为已发生安全事件。

### 6. 发布可追溯性将成为成熟度分水岭

本批大量 PR 只有关闭状态，完整发布说明也经常缺失。对选型者而言，知道“有人提出修复”远不如知道“哪个版本已验证修复”有价值。

**开发建议**：建立 **Issue → PR → 合并提交 → Release → 回归测试**的追踪链路，并提供实际运行 build、备份恢复及升级后的状态核验能力。

---

## 决策摘要

- **评估综合平台能力**：优先深入考察 OpenClaw，但必须同步验证升级、插件更新和破坏性操作保护。
- **评估长期自主任务**：重点比较 Hermes、OpenClaw、CoPaw 的上下文恢复、消息控制和后台执行边界。
- **评估跨端办公与成果交付**：重点考察 LobsterAI；多渠道消息集成则应深入验证 NanoBot 的真实投递与回复关联。
- **评估记忆与安全底座**：重点跟踪 ZeroClaw 的数据完整性和隔离修复，以及 NanoClaw 的凭据与审计改进。

**最终选型标准应从“功能是否存在”升级为“异常发生后，任务、数据、权限和成果是否仍然可信”。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-16｜项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **统计口径：**基于提供的过去 24 小时数据，条目更新时间主要为 12 月 15 日。PR 数据仅标记 `OPEN/CLOSED`，无法区分已合并与直接关闭；下文统一称“已关闭”，不将其直接视为已上线。Issue 评论正文未提供，用户反馈仅依据标题、摘要及评论数量归纳。

## 1. 今日速览

过去 24 小时，NanoBot 有 **15 条 Issue 更新、16 条 PR 更新，并发布 v0.5.1**，开发与问题反馈均较活跃。版本更新聚焦长对话中的重复计算、恢复检查点开销及断线恢复，而近期 PR 明显集中于 WebUI 状态管理和消息渠道可靠性。社区新报告的问题主要涉及**工具结果语义、消息丢失、错误投递状态和回复关联错误**，表明真实场景下的端到端一致性仍是当前稳定性重点。整体来看，项目处于持续打磨阶段：修复工作密集，但不能仅凭 PR 关闭数量判断修复已发布或风险已消除。  
相关：[版本发布](https://github.com/HKUDS/nanobot/releases/tag/v0.5.1) · [WebUI 重连处理 #7341](https://github.com/HKUDS/nanobot/pull/7341) · [工具结果丢失报告 #7358](https://github.com/HKUDS/nanobot/issues/7358)

## 2. 版本发布

### [v0.5.1](https://github.com/HKUDS/nanobot/releases/tag/v0.5.1)：减少长对话重复工作，改善断线恢复

从现有发布说明可以确认：

- **会话与工具调用优化：**在工具调用之间复用稳定的提示词内容，减少重复处理。
- **恢复检查点优化：**减少检查点写入的数据量。
- **连接恢复改进：**发布说明明确将连接中断后的恢复列为改进方向。
- **Token 计数：**新增 `cl100k_base` 词表支持；原始说明在此处截断，具体适用条件无法确认。

**破坏性变更与迁移注意事项：**

- 提供的发布说明中**未披露破坏性变更或强制迁移步骤**，但由于文本不完整，不能据此确认完全没有兼容性变化。
- 升级后建议重点验证长对话、连续工具调用和断线重连，尤其检查是否存在回复重复、工具事件缺失或待发送消息顺序异常。
- 版本准备 PR 仅描述分发版本号与源码回退版本号更新；不能由此推断本日报所有已关闭 PR 均包含在 v0.5.1 中。

相关：[发布准备 #7318](https://github.com/HKUDS/nanobot/pull/7318) · [README 与发布归档更新 #7319](https://github.com/HKUDS/nanobot/pull/7319)

## 3. 项目进展

本期 **11 条 PR 已关闭、5 条仍开放**。重要已关闭 PR 的工作内容如下，实际合并状态及版本归属仍需核验。

| 方向 | PR 与主要内容 | 推进价值 |
|---|---|---|
| WebUI 回复恢复 | [#7350](https://github.com/HKUDS/nanobot/pull/7350)：统一实时回复与历史回放处理 | 处理重连时累计文本、历史请求并发造成的重复与工具事件顺序问题 |
| WebUI 发送队列 | [#7347](https://github.com/HKUDS/nanobot/pull/7347)：共享聊天 outbox，保持重连前后发送顺序 | 避免新消息抢先发送，以及已提交消息的参数被后续编辑改变 |
| WebUI 请求重放 | [#7341](https://github.com/HKUDS/nanobot/pull/7341)：请求管理移入客户端核心，仅重放待处理工作 | 减少重复请求及调用方超时后任务仍继续执行的问题 |
| 多网关隔离 | [#7343](https://github.com/HKUDS/nanobot/pull/7343)：隔离相同会话 ID 的历史、草稿与等待消息 | 防止切换网关时显示另一网关的会话内容 |
| 渠道与图片回复 | [#7328](https://github.com/HKUDS/nanobot/pull/7328)：Markdown 图片渲染、进度消息后的最终回复保留 | 针对图片说明重复、最终报告被进度消息遮蔽等问题 |
| Windows 回归修复 | [#7349](https://github.com/HKUDS/nanobot/pull/7349)：修复生成图片未进入最终回复 | 处理 #7328 后出现的 Windows 路径与 Markdown 转义回归 |
| Telegram 体验 | [#7342](https://github.com/HKUDS/nanobot/pull/7342)：工具提示分组、进度静默、可选私有话题命名 | 降低通知噪声，改善移动端对话查找 |
| 首次发送体验 | [#7345](https://github.com/HKUDS/nanobot/pull/7345)：统一首条消息发送动画 | 减少临时气泡、重复草稿及消息跳动 |

**进展判断：**工作重点不是扩展大量新能力，而是将 WebUI 的队列、回放、重连逻辑逐步收敛到客户端核心，并修补跨渠道输出问题。这是有助于长期维护的结构性推进；同时，图片修复后又出现 Windows 回归，说明跨平台回归验证仍值得加强。  
相关：[客户端核心重构 #7341](https://github.com/HKUDS/nanobot/pull/7341) · [Windows 回归 #7349](https://github.com/HKUDS/nanobot/pull/7349)

## 4. 社区热点

可见 Issue 的讨论规模总体有限：最高 **4 条评论**，所有条目点赞均为 **0**；PR 评论字段为 `undefined`，无法进行讨论热度排名。

| 热点 | 可见互动 | 背后的诉求 |
|---|---:|---|
| [#7365：Chat Completions 工具消息携带 `image_url`](https://github.com/HKUDS/nanobot/issues/7365) | 4 评论 | 不仅要求 API 接受请求，更要求图像内容能被模型正确理解；报告中出现数字识别错误 |
| [#7344：Spicrawl MCP 预设](https://github.com/HKUDS/nanobot/issues/7344) | 2 评论 | 希望通过统一入口完成整站抓取、浏览器渲染和需人工完成登录的流程 |
| [#7339：让 NanoBot 使用浏览器](https://github.com/HKUDS/nanobot/issues/7339) | 2 评论，已关闭 | 用户期待 Chromium、Lightpanda 等浏览器能力；关闭原因未知，不能视为已实现 |
| [#7354：Bedrock 工具失败仍标记成功](https://github.com/HKUDS/nanobot/issues/7354) | 1 评论 | 要求工具执行状态被准确传递给模型，避免后续决策建立在错误前提上 |

**观察：**多模态兼容与浏览器访问是当前最明确的讨论焦点，但样本互动量较小，不宜据此推断广泛社区共识。

## 5. Bug 与稳定性

以下按**潜在影响**排序，并非维护者官方定级。“未见 fix PR”仅表示本批数据中未发现明确对应项，不代表仓库中不存在修复。

| 关注级别 | 问题与影响 | 状态 / Fix PR |
|---|---|---|
| 高 | [#7358：同轮复用工具调用 ID 导致结果丢失](https://github.com/HKUDS/nanobot/issues/7358)，工具已执行但结果可能未进入模型上下文 | OPEN；未见对应 PR |
| 高 | [#7353：WhatsApp 超限附件未发送却记为 sent](https://github.com/HKUDS/nanobot/issues/7353)，且清空载荷，可能形成静默漏报 | OPEN；未见对应 PR |
| 高 | [#7359：Matrix 附件被房间拒绝仍记为已发送](https://github.com/HKUDS/nanobot/issues/7359)，投递记录与实际结果不一致 | OPEN；未见对应 PR |
| 高 | [#7357：Telegram 流式长回复后续分块丢失](https://github.com/HKUDS/nanobot/issues/7357)，最终编辑返回“Message is not modified”后可能截断回复 | OPEN；未见直接对应 PR；不能认定 #7328 已覆盖 |
| 高 | [#7354：Bedrock 工具失败标为 success](https://github.com/HKUDS/nanobot/issues/7354)，可能误导模型继续推理 | OPEN；未见对应 PR |
| 中高 | [#7365：工具消息中的图像块兼容问题](https://github.com/HKUDS/nanobot/issues/7365)，报告中模型输出错误数字 | OPEN；未见对应 PR |
| 中 | [#7356：企业微信回复绑定最新缓存消息](https://github.com/HKUDS/nanobot/issues/7356)，并发消息或定时报告可能回复错对象 | OPEN；未见对应 PR |
| 中 | [#7355：邮件回复头关联到同一发件人的另一封邮件](https://github.com/HKUDS/nanobot/issues/7355)，导致邮件线程错位 | OPEN；未见对应 PR |
| 中 | [#7325：上下文超限仅显示通用内部错误](https://github.com/HKUDS/nanobot/issues/7325)，用户无法判断应缩短上下文还是重试 | CLOSED；关闭原因及对应修复未知 |
| 中，回归 | [#7349：Windows 生成图片不显示](https://github.com/HKUDS/nanobot/pull/7349) | 已有修复 PR，状态 CLOSED；合并及发布情况待核验 |

另有供应链风险提醒：[Issue #7361](https://github.com/HKUDS/nanobot/issues/7361) 指出文档直接运行 `npx --yes clawhub@latest`，建议固定版本并增加执行前审查。**该条是风险报告，不是已发生供应链事件的证据。**

**稳定性结论：**本期未提供明确的进程崩溃报告，风险更集中在“任务看似成功、实际结果不完整或不正确”。建议优先建立覆盖工具结果、渠道回执及重试恢复的端到端测试。相关：[工具结果丢失 #7358](https://github.com/HKUDS/nanobot/issues/7358) · [静默投递失败 #7353](https://github.com/HKUDS/nanobot/issues/7353)

## 6. 功能请求与路线图信号

### 更接近落地：已有开放 PR

- **桌面文档工作流：**[#7363](https://github.com/HKUDS/nanobot/pull/7363) 支持在兼容桌面窗口中打开本地项目生成的原始文档，或在文件管理器中定位，减少重复下载。
- **Windows WebUI 布局：**[#7346](https://github.com/HKUDS/nanobot/pull/7346) 将整个工具栏放到原生窗口控制按钮下方，避免遮挡。
- **停止与等待消息状态：**[#7364](https://github.com/HKUDS/nanobot/pull/7364) 将停止请求和等待提示协调逻辑集中到客户端核心，延续近期可靠性重构。
- **CI 效率：**[#7366](https://github.com/HKUDS/nanobot/pull/7366) 尝试取消过期 PR 检查，同时避免旧版本重试打断新版本检查。

这些项目已有代码提案，**相较纯 Issue 更接近进入后续版本**，但没有明确发布承诺。

### 需求探索：尚未见对应实现 PR

- [#7362：聊天旁固定外部 Web 应用](https://github.com/HKUDS/nanobot/issues/7362)：面向内部仪表盘、Grafana、运行手册等并排工作场景。
- [#7344：Spicrawl MCP](https://github.com/HKUDS/nanobot/issues/7344) 与 [#7339：浏览器能力](https://github.com/HKUDS/nanobot/issues/7339)：指向从纯文本检索扩展到浏览器及站点级访问。
- [#7352：Treg MCP](https://github.com/HKUDS/nanobot/issues/7352)：在授权付费工具前比较输入要求和计费单位，体现成本可控诉求。
- [#7338：OpenSERP 搜索后端](https://github.com/HKUDS/nanobot/issues/7338)：希望借助浏览器渲染提高搜索提取成功率。

## 7. 用户反馈摘要

**以下为 Issue 描述反映的痛点，并非对未提供评论正文的复述。**

- **“标记成功”必须等于实际完成。**定时报告、附件投递是个人助手的重要场景，静默失败比明确报错更难发现。相关：[WhatsApp #7353](https://github.com/HKUDS/nanobot/issues/7353)、[Matrix #7359](https://github.com/HKUDS/nanobot/issues/7359)。
- **回复需要绑定正确的原始请求。**企业微信和邮件报告显示，按聊天或发件人缓存最新消息，可能不足以支持并发处理。相关：[#7356](https://github.com/HKUDS/nanobot/issues/7356)、[#7355](https://github.com/HKUDS/nanobot/issues/7355)。
- **用户想把助手嵌入现有工作台。**外部应用并排显示、浏览器访问和本地文档打开，均指向减少窗口切换与手动搬运。相关：[#7362](https://github.com/HKUDS/nanobot/issues/7362)、[#7339](https://github.com/HKUDS/nanobot/issues/7339)、[PR #7363](https://github.com/HKUDS/nanobot/pull/7363)。
- **授权前需要看清成本与执行风险。**工具价格比较及安装器版本固定需求，反映用户对权限、费用和供应链可控性的关注。相关：[#7352](https://github.com/HKUDS/nanobot/issues/7352)、[#7361](https://github.com/HKUDS/nanobot/issues/7361)。

本批数据没有可验证的满意度评价，不宜将活跃提问或 PR 关闭直接解读为用户满意。

## 8. 待处理积压与维护提醒

**无法识别长期未响应积压：**本批 Issue 均创建于 12 月 15 日，PR 最早创建于 12 月 14 日；缺少更长时间范围和维护者回复记录。零评论也不等于长期无人处理。

建议列入下一轮分诊：

1. **优先处理静默丢失与错误成功状态：**工具结果丢失、WhatsApp/Matrix 假成功，以及 Telegram 长回复截断，应优先补充复现与回归测试。相关：[#7358](https://github.com/HKUDS/nanobot/issues/7358)、[#7353](https://github.com/HKUDS/nanobot/issues/7353)、[#7359](https://github.com/HKUDS/nanobot/issues/7359)、[#7357](https://github.com/HKUDS/nanobot/issues/7357)。
2. **核验同一报告者集中提交的问题：**yakumo-hx 本期提交 7 条问题报告，建议逐项确认，避免数量集中掩盖不同渠道各自独立的缺陷。相关：[#7354](https://github.com/HKUDS/nanobot/issues/7354)、[#7355](https://github.com/HKUDS/nanobot/issues/7355)、[#7356](https://github.com/HKUDS/nanobot/issues/7356)。
3. **明确已关闭 Issue 的处理结论：**浏览器能力与上下文超限提示均已关闭，但现有数据看不出是已解决、重复还是不计划支持。相关：[#7339](https://github.com/HKUDS/nanobot/issues/7339)、[#7325](https://github.com/HKUDS/nanobot/issues/7325)。
4. **关注客户端核心重构的连续验证：**停止请求、待发送消息、历史回放与重连共享状态，应联动测试，避免局部修复引入新竞态。相关：[开放 PR #7364](https://github.com/HKUDS/nanobot/pull/7364)、[已关闭 PR #7350](https://github.com/HKUDS/nanobot/pull/7350)、[#7347](https://github.com/HKUDS/nanobot/pull/7347)。

**总体判断：项目开发活跃、可靠性建设方向明确；当前健康度的关键不在功能数量，而在能否让工具执行、消息投递与会话恢复形成可验证的一致性闭环。**

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-16｜统计窗口：所提供的过去 24 小时数据**

> **数据说明**：本次共记录 50 条 Issue 更新、50 条 PR 更新和 1 个版本发布；明细仅展示其中 30 条 Issue、20 条 PR，时间主要为 12 月 15 日。PR 的 `CLOSED` 不代表已合并，评论数 `undefined` 不代表零评论；以下不将待审代码或已关闭 PR 视为已交付功能。

## 1. 今日速览

Hermes Agent 保持较高开发活跃度：过去 24 小时有 **49 条新开/活跃 Issue、1 条关闭 Issue，以及 40 条待合并、10 条已合并/关闭 PR 更新**。从可见样本看，工作重点是 v1.0.4 相关稳定性反馈、Desktop 多网关体验，以及插件目录扩展与维护。风险最集中的领域是**长会话压缩、消息调度与多代理状态一致性**，部分问题会影响任务连续性，而不仅是界面体验。社区已经针对连接器图标和未登录状态下的 Cloud 列表故障提交直接关联的修复 PR，但当前数据不足以确认整体修复交付速度。  
相关：[项目仓库](https://github.com/NousResearch/hermes-agent) · [压缩问题 #170504](https://github.com/NousResearch/hermes-agent/issues/170504) · [修复 PR #170554](https://github.com/NousResearch/hermes-agent/pull/170554)

## 2. 版本发布

### Canary：`canary.20261215T065603Z-v1.0.4`
- **发布日期**：2026-12-15。
- **版本标识**：`v1.0.4+canary.20261215T065603Z`。
- **已知内容**：发布说明展示 Hermes Desktop 下载区域，包括 macOS Apple Silicon DMG。
- **信息限制**：提供的发布说明在下载表处截断，**无法确认具体功能更新、修复清单、破坏性变更或迁移步骤**，也不能将下文 PR 自动归入本次构建。
- **升级建议**：这是 Canary 构建，生产环境升级前应核对完整发布说明，备份配置和会话数据，并重点回归长会话压缩、远程附件与多网关路由；这些是基于当前风险的建议，不是官方迁移要求。

[查看版本发布](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261215T065603Z-v1.0.4)

## 3. 项目进展

### 已关闭 PR：方向明确，交付状态仍待核实

| PR | 推进方向与价值 | 状态解读 |
|---|---|---|
| [#170539](https://github.com/NousResearch/hermes-agent/pull/170539) Windows Python 路径修复 | 避免旧虚拟环境抢占托管 Python，使工具终端使用与 Hermes 自身一致的运行环境 | 已关闭；是否合并未提供 |
| [#170558](https://github.com/NousResearch/hermes-agent/pull/170558) Flux Web Search | 增加网页搜索和页面提取后端；请求发送给 Flux，并由用户账户计费 | 已关闭；不能确认已上架 |
| [#170552](https://github.com/NousResearch/hermes-agent/pull/170552) soldy、tokenlane 目录条目 | 维护者代提交已审阅的集成条目，处理 fork 分支协作限制 | 已关闭；不能确认已上架 |
| [#170540](https://github.com/NousResearch/hermes-agent/pull/170540) 下架四个退役集成 | 按作者要求清理目录；PR 描述明确已安装副本不受影响 | 已关闭；是否合并未提供 |

**进展判断**：可见变更体现了“修复运行环境一致性、扩大工具生态、清理退役集成”三条推进线。但当前缺少合并记录和完整发布清单，不宜量化为“已完成多少功能”。

### 仍在推进的重要修复
- **网关路由一致性**：[#170565](https://github.com/NousResearch/hermes-agent/pull/170565) 拟报告实际服务网关并淘汰过期 profile 路由，降低 profile 迁移后仍访问旧连接的风险。
- **插件更新磁盘占用**：[#170551](https://github.com/NousResearch/hermes-agent/pull/170551) 拟修复依赖淘汰探测为每个插件残留完整环境、进而填满磁盘的问题。
- **无头安装可靠性**：[#170559](https://github.com/NousResearch/hermes-agent/pull/170559) 拟提前安装 `libatomic`，避免容器、LXC、CI 在下载工具链后才失败。
- **Desktop 新建会话回归**：[#170545](https://github.com/NousResearch/hermes-agent/pull/170545) 拟恢复 Advanced 模式的 `+` 按钮，并调整侧栏新会话标签及移动端抽屉行为。

## 4. 社区热点

**讨论热度整体偏低，问题覆盖面比互动量更值得关注。** 可见 Issue 的最高评论数仅为 2，所有所示条目均为 0 个 👍；PR 评论数缺失，不能建立可靠的 PR 热度排名。

| 热点 | 互动 | 背后诉求 |
|---|---:|---|
| [#170447：重复消息先打断任务、后被拒绝](https://github.com/NousResearch/hermes-agent/issues/170447) | 2 评论 | 用户需要消息去重与任务抢占顺序正确，避免合法任务被重复事件破坏 |
| [#170418：非聊天模型进入聊天选择器](https://github.com/NousResearch/hermes-agent/issues/170418) | 2 评论 | 提供商模型目录应按能力过滤，而不是把可列出的模型都当成可聊天模型 |
| [#170504：超过阈值仍不自动压缩](https://github.com/NousResearch/hermes-agent/issues/170504) | 1 评论 | 长期运行助手需要可靠的上下文生命周期管理 |
| [#170499：压缩缺少完成日志和审计记录](https://github.com/NousResearch/hermes-agent/issues/170499) | 1 评论 | 用户不仅需要恢复机制，也需要可验证、可排查的执行结果 |
| [#170511：承诺输出 diff 后直接结束](https://github.com/NousResearch/hermes-agent/issues/170511) | 1 评论 | 多步任务应有明确交付物，不能以“即将输出”的话语替代实际结果 |

## 5. Bug 与稳定性

以下按**潜在业务影响**排序；不是重新定义仓库优先级。多数高风险条目原标签为 P2，当前展示样本中未见 P0/P1。

### 高影响：任务连续性、上下文与存储

| 问题 | 影响 | Fix PR |
|---|---|---|
| [#170447 消息准入与抢占顺序](https://github.com/NousResearch/hermes-agent/issues/170447) | 重复消息可能先中断或引导正在执行的任务，再被准入逻辑拒绝，导致用户轮次丢失 | 所示 PR 中未见 |
| [#170504 自动压缩不触发](https://github.com/NousResearch/hermes-agent/issues/170504) | 报告会话达到 218K–246K tokens，超过 196,608 阈值仍未压缩；报告者怀疑与状态重载有关 | 所示 PR 中未见 |
| [#170555 压缩静默空转](https://github.com/NousResearch/hermes-agent/issues/170555) | 报告称 5.3 天内 1,376 次尝试约 60% 无进展，长工具循环可能持续消耗资源 | 所示 PR 中未见 |
| [#170499 压缩状态与日志不一致](https://github.com/NousResearch/hermes-agent/issues/170499) | 压缩期间连接被回收，缺少完成遥测和提交记录，但状态显示记录过压缩，增加排障难度 | 所示 PR 中未见 |
| [#170557 FTS 表结构不匹配](https://github.com/NousResearch/hermes-agent/issues/170557) | 向不存在的 `tool_name` 列写入，导致主动工具结果清理提交失败 | 所示 PR 中未见 |
| [#170482 子代理续跑丢上下文](https://github.com/NousResearch/hermes-agent/issues/170482) | 自定义委派提供商从持久化状态恢复路由时收到空上下文，影响任务恢复 | 所示 PR 中未见 |

### 中高影响：集成不可用与结果不可见

| 问题 | 影响 | Fix PR |
|---|---|---|
| [#170523 MCP 握手顺序回归](https://github.com/NousResearch/hermes-agent/issues/170523) | `protocol: auto` 在初始化前发送发现请求，严格遵循生命周期的 stdio 服务可能直接断连 | 所示 PR 中未见 |
| [#170534 视频上传 HTTP 500](https://github.com/NousResearch/hermes-agent/issues/170534) | 多路复用网关中媒体探测触发 `UnscopedSecretError`，提示词到达 Agent 前即失败 | 所示 PR 中未见 |
| [#170485 回复被折叠块吞入](https://github.com/NousResearch/hermes-agent/issues/170485) | 实际回答进入 “Worked/thinking” 折叠区域，用户难以看到结果 | 所示 PR 中未见 |
| [#170532 云附件预览失败](https://github.com/NousResearch/hermes-agent/issues/170532) | 本地主窗口检查远程文件时误判不存在；同一卡片下载却正常 | 未见直接关联修复 |
| [#170528 macOS 启动后卡死](https://github.com/NousResearch/hermes-agent/issues/170528) | 从 Git checkout 启动 Desktop 后，Electron 主线程阻塞于 TTY 写入；报告记录 28.77 秒挂起 | 所示 PR 中未见 |
| [#170542 端点共享语义不一致](https://github.com/NousResearch/hermes-agent/issues/170542) | UI 宣称端点跨代理共享，实际按代理存储，影响多代理配置管理 | 所示 PR 中未见 |

### 已有直接修复提案
- **未登录时只读根目录触发 `auth.lock` 写入**：[#170546](https://github.com/NousResearch/hermes-agent/issues/170546) → **开放 PR [#170554](https://github.com/NousResearch/hermes-agent/pull/170554)**，拟跳过未登录默认 profile 的 Cloud 启动列表。
- **严格 CSP 下连接器图标破损**：[#170536](https://github.com/NousResearch/hermes-agent/issues/170536) → **开放 PR [#170556](https://github.com/NousResearch/hermes-agent/pull/170556)**，拟在图片加载失败时回退到字母标识。

**稳定性结论**：最值得集中治理的是压缩链路，而非把各报告视为孤立故障。其问题横跨触发条件、可压缩窗口、连接生命周期、状态提交和遥测；不过目前不能确认它们具有共同根因。另有 [#170560](https://github.com/NousResearch/hermes-agent/issues/170560) 指出工具结果缩短后仍额外调用模型压缩，提示恢复流程还存在延迟与成本优化空间。

## 6. 功能请求与路线图信号

### 已有代码提案，近期进入候选版本的信号较强
- **视频片段按需复查**：开放 PR [#170544](https://github.com/NousResearch/hermes-agent/pull/170544) 拟让其描述中的 Codex OAuth 模型按需查看具体视频区间，补足稀疏抽帧遗漏。是否纳入下一版本仍取决于审查和测试。
- **实际提供商与 fallback 可见性**：开放目录 PR [#170563](https://github.com/NousResearch/hermes-agent/pull/170563) 提交 Provider Lens，反映用户对“当前究竟由谁服务”的透明度需求。
- **外部知识与搜索扩展**：开放目录 PR [#170561](https://github.com/NousResearch/hermes-agent/pull/170561) 提交 X 搜索插件，开放 PR [#170547](https://github.com/NousResearch/hermes-agent/pull/170547) 提交 WikiVectors；属于生态候选能力，不等于核心内置功能。

### 用户需求明确，但未见对应实现
- **云端休眠可控**：[#170553](https://github.com/NousResearch/hermes-agent/issues/170553) 希望公开 scale-to-zero 开关，避免空闲休眠连带冻结 cron、后台进程和隧道。
- **多代理导航简化**：[#170541](https://github.com/NousResearch/hermes-agent/issues/170541) 请求可选代理切换器；[#170471](https://github.com/NousResearch/hermes-agent/issues/170471) 请求跨客户端同步侧栏顺序与远程网关偏好。
- **持久目标支持附件**：[#170506](https://github.com/NousResearch/hermes-agent/issues/170506) 希望 `/goal` 能与截图、文件一并发送，减少任务初始化步骤。
- **插件开发契约补全**：[#170514](https://github.com/NousResearch/hermes-agent/issues/170514) 请求明确 `MessageEvent` 可设置字段，降低第三方适配器依赖未文档化行为的风险。

## 7. 用户反馈摘要

> 未提供评论正文，以下仅从 Issue 标题和摘要提炼，不能视为完整评论分析或用户满意度调查。

- **长期自主运行已成为真实场景**：用户在单个会话中执行数百次工具调用，要求压缩机制能够长期稳定运行，而非只满足短对话。[#170555](https://github.com/NousResearch/hermes-agent/issues/170555)
- **混合部署带来认知负担**：本地 Desktop、云会话和多个代理同时使用时，用户期待路由、附件归属及端点共享规则一致。[#170532](https://github.com/NousResearch/hermes-agent/issues/170532) · [#170542](https://github.com/NousResearch/hermes-agent/issues/170542)
- **界面重设计的摩擦集中在可见性与效率**：用户报告回答被折叠、代理名截断和竖屏空间浪费；核心诉求是更快找到会话、看清结果。[#170485](https://github.com/NousResearch/hermes-agent/issues/170485) · [#170541](https://github.com/NousResearch/hermes-agent/issues/170541) · [#170487](https://github.com/NousResearch/hermes-agent/issues/170487)
- **部署环境明显多样化**：只读 Docker、无头 LXC、Windows 更新安装和 macOS 源码启动路径均出现问题，说明测试需要覆盖默认安装之外的环境。[#170546](https://github.com/NousResearch/hermes-agent/issues/170546) · [#170559](https://github.com/NousResearch/hermes-agent/pull/170559) · [#170483](https://github.com/NousResearch/hermes-agent/issues/170483)
- **正向反馈证据不足**：当前样本主要是缺陷和功能请求，没有足够评论或反应数据支持“用户普遍满意”或“不满意”的结论。[Issue 列表](https://github.com/NousResearch/hermes-agent/issues)

## 8. 待处理积压与维护建议

**无法识别“长期未响应”条目**：展示的条目基本均在 12 月 15 日创建并更新，且缺少维护者回复时间。以下是优先跟进候选，不是已证实的长期积压。

| 优先跟进项 | 建议 |
|---|---|
| [压缩故障簇 #170504](https://github.com/NousResearch/hermes-agent/issues/170504)、[#170499](https://github.com/NousResearch/hermes-agent/issues/170499)、[#170555](https://github.com/NousResearch/hermes-agent/issues/170555) | 统一梳理复现条件、状态转换和完成遥测，判断是否需要关联追踪 |
| [消息丢失 #170447](https://github.com/NousResearch/hermes-agent/issues/170447) | 优先验证重复事件是否能破坏已运行任务，并补充准入/抢占顺序测试 |
| [MCP 回归 #170523](https://github.com/NousResearch/hermes-agent/issues/170523) | 补充严格初始化服务的兼容性测试，明确协议自动选择行为 |
| [策略错误传播 PR #170548](https://github.com/NousResearch/hermes-agent/pull/170548) | 尽快审查其描述的 fail-open 行为，确认策略异常是否可能被吞掉 |
| [仓库严格校验 #170489](https://github.com/NousResearch/hermes-agent/issues/170489) | 核实 `git fsck --strict` 的文件模式错误；报告者称组织策略因此阻止更新 |
| [目录工作流 #170563](https://github.com/NousResearch/hermes-agent/pull/170563)、[#170558](https://github.com/NousResearch/hermes-agent/pull/170558) | 排查状态检查和审查中继缺失，减少维护者重复代提交的成本 |

### 综合健康度判断

**开发与生态活跃，但关键可靠性仍需优先治理。** 已出现部分问题到修复 PR 的快速响应，说明贡献链路具有执行力；与此同时，长会话、消息准入和多网关状态的一致性问题，直接关系到个人 AI 助手能否被长期托付任务。下一阶段应优先验证这些高影响修复的实际合入与发布情况，而不能只以 PR 数量或目录扩张衡量进展。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-16**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**

> 数据口径：本报告基于提供的过去 24 小时更新数据。唯一 PR 的创建、更新时间均标为 2026-12-15；因未提供具体时刻与时区，以下按其属于本次统计窗口处理。

## 1. 今日速览

过去 24 小时，PicoClaw 未出现 Issue 更新或新版本发布，仅有 1 条 PR 关闭记录，**可观测开发与社区活跃度较低**。唯一变动为 [PR #3501「Passive notice ingest」](https://github.com/sipeed/picoclaw/pull/3501)，但数据仅标注 `CLOSED`，无法确认是否合并。该 PR 的描述主要为未填写的模板，尚不足以验证具体功能、实现范围或交付效果。当前更接近低活动窗口，不能据此判断项目停滞，也不能将“无新增 Bug 报告”视为稳定性已提升。

## 2. 项目进展

### PR #3501：Passive notice ingest
- **作者：** chinshr
- **状态：** 已关闭；是否合并未知。
- **可能方向：** 标题暗示与“被动通知接入/摄取”有关，但缺少有效描述，无法确认具体场景、接口或行为变化。
- **进展判断：** 本窗口可确认的是一次 PR 状态收尾，**不能认定已有新功能或修复进入主分支**。对项目实际交付增量的判断，仍需核对合并记录与代码差异。
- **链接：** [PR #3501](https://github.com/sipeed/picoclaw/pull/3501)

## 3. 社区热点

本窗口没有足够数据形成“热门讨论”排名。[PR #3501](https://github.com/sipeed/picoclaw/pull/3501) 是唯一更新条目，👍 为 **0**，评论数为 `undefined`，属于数据缺失，不能按零评论处理。

从标题看，该贡献可能关注助手对外部通知的接收能力，但无法据此确认用户需求强度、讨论共识或维护者态度。**当前社区热度证据不足，而非已证实无人关注。**

## 4. Bug 与稳定性

本窗口 **无 Issue 更新，也没有可确认的 Bug、崩溃或回归报告**，因此无法建立严重程度排序或列出对应 fix PR。[PR #3501](https://github.com/sipeed/picoclaw/pull/3501) 的变更类型未明确，不能归类为稳定性修复。

这一结果仅说明本次数据未呈现新增稳定性信号，不代表现有缺陷已清零。  
**核查入口：** [项目 Issues](https://github.com/sipeed/picoclaw/issues)

## 5. 功能请求与路线图信号

唯一潜在线索是 [PR #3501「Passive notice ingest」](https://github.com/sipeed/picoclaw/pull/3501)：其标题可能指向被动通知接入能力，但这只是标题层面的弱信号，并非已确认的新功能需求。

由于该 PR 已关闭、合并情况未知，且缺少里程碑、维护者意见与实现说明，**目前无法判断其是否会纳入下一版本**。

## 6. 用户反馈摘要

提供的数据不包含 Issue 评论正文，PR 评论数也缺失，因此无法可靠提炼真实用户痛点、使用场景或满意度。PR 标题可以作为贡献方向的线索，但不应替代用户反馈，更不能据此推断普遍需求。  
**相关条目：** [PR #3501](https://github.com/sipeed/picoclaw/pull/3501)

## 7. 待处理积压

本次数据仅覆盖过去 24 小时更新，不含历史开放条目的等待时长、最后维护者回复或阻塞信息，**无法识别长期未响应的重要积压**；本窗口待合并 PR 为 0，也不代表全仓库没有待处理 PR。

建议维护者优先核对 [PR #3501](https://github.com/sipeed/picoclaw/pull/3501) 的关闭原因与合并状态，并补充有效说明，以区分功能已交付、方案被替代或贡献终止等情况。历史积压仍需结合 [开放 Issues](https://github.com/sipeed/picoclaw/issues) 与 [开放 PR](https://github.com/sipeed/picoclaw/pulls) 单独评估。

---

**项目健康度结论：** 今日呈现“低活动、交付增量待核实”的状态。没有新增风险报告，但样本过少、PR 信息不完整，尚不足以支持对项目稳定性、社区满意度或开发趋势作进一步判断。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-16**

> **统计口径**：按所提供的“过去 24 小时”数据汇总，条目更新时间主要为 12 月 15 日；PR #4684 的更新时间为 12 月 14 日，时间窗口归属需复核。项目名称给定为 `qwibitai/nanoclaw`，但条目来源均指向 `nanocoai/nanoclaw`，以下链接沿用条目来源。数据仅标注部分 PR 为 **CLOSED**，不能据此确认已经合并。

## 1. 今日速览

过去 24 小时共记录 **2 条 Issue 更新、4 条 PR 更新，无新版本发布**，整体属于小规模、维护型活跃。工作重点集中在容器安全可追溯性、凭据使用规范、CI 质量检查与 OpenCode 安装测试兼容性，而非新增用户功能。两项工程维护 PR 已关闭，另有两项机器人生成的加固镜像更新 PR 待处理，但现有数据不足以确认修复是否已进入主分支。两条 Issue 均无评论、无点赞，尚未形成明显讨论热点；项目呈现持续维护信号，但响应效率和交付效果仍需后续验证。

## 2. 项目进展

### 已关闭的重要 PR：质量检查与环境兼容性

| PR | 推进内容与价值 | 当前可确认状态 |
|---|---|---|
| [#4689：在 CI checks 中运行 ESLint](https://github.com/nanocoai/nanoclaw/pull/4689) | 将已有 lint 规则接入 CI，使未等待的 Promise、Promise 误用、未使用变量、错误原因丢失等问题具备自动拦截机会。若落地，可增强异步代码与错误处理的质量门禁。 | **已关闭，是否合并未知** |
| [#4688：修正 OpenCode 配置目录测试对 umask 的假设](https://github.com/nanocoai/nanoclaw/pull/4688) | 修正目录默认权限预期错误，目标是避免非 `022` umask 环境中的测试失败及相关安装受阻。摘要指向此前 #4628 引入的测试用例。 | **已关闭，是否合并未知** |

### 待处理：加固镜像更新

- [PR #4685](https://github.com/nanocoai/nanoclaw/pull/4685)：将 `v2026.11.0` 对应的加固镜像更新为 `v2026.11.0-20261215T0249`。
- [PR #4684](https://github.com/nanocoai/nanoclaw/pull/4684)：同样针对 `v2026.11.0`，目标为较早的 `v2026.11.0-20261214T1527`。

**整体判断**：今日进展偏向工程底座加固，覆盖代码检查、测试可移植性与运行镜像维护。两条镜像 PR 的摘要显示它们替换同一旧摘要，建议确认是否存在替代关系，避免重复处理；不能仅凭时间戳判断哪条已通过验证。

## 3. 社区热点

**当前没有可由互动数据支持的“高热度讨论”。** 两条 Issue 的评论和点赞均为 0，PR 评论字段为 `undefined`，无法进行可靠的评论热度排序。值得关注的议题如下：

- **安全告警如何关联到具体 Agent 会话**  
  [Issue #4687](https://github.com/nanocoai/nanoclaw/issues/4687) 指出，Agent 容器 ID 未被记录，导致主机安全工具报告的 overlay rootfs 路径难以追溯到会话。其核心诉求是提升安全调查与审计效率，而不是新增交互功能。

- **集成文档不应引导用户将原始凭据粘贴到对话中**  
  [Issue #4686](https://github.com/nanocoai/nanoclaw/issues/4686) 涉及 `add-gchat`、`add-github` 等集成技能文档，反映了凭据配置便利性与秘密信息暴露风险之间的矛盾。

- **让现有静态检查真正成为质量门禁**  
  [PR #4689](https://github.com/nanocoai/nanoclaw/pull/4689) 针对“已有 lint 命令但工作流未执行”的缺口，体现工程规范从本地可选检查转向自动验证的方向。

## 4. Bug 与稳定性

以下按**潜在影响与处理优先级**排序，并非官方严重性评级。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| 优先关注 | **凭据配置指引存在暴露风险**：文档引导粘贴原始凭据，可能增加秘密信息进入对话记录的风险；数据未显示已发生泄露。[#4686](https://github.com/nanocoai/nanoclaw/issues/4686) | Issue 开放；所给数据中无对应 fix PR |
| 优先关注 | **容器与会话缺少可追溯关联**：主机安全告警难以定位到具体 Agent 会话，影响事件调查。报告者明确说明这不是可利用漏洞。[#4687](https://github.com/nanocoai/nanoclaw/issues/4687) | Issue 开放；所给数据中无对应 fix PR |
| 中等 | **OpenCode 测试权限预期错误**：非默认 umask 环境可能出现测试失败及安装受阻。[#4688](https://github.com/nanocoai/nanoclaw/pull/4688) | 已有修复 PR，状态为关闭；合并及发布情况未知 |

今日未提供运行时崩溃、数据损坏或服务中断报告。另有 [PR #4689](https://github.com/nanocoai/nanoclaw/pull/4689) 提供预防性质量改进，但不能将静态检查覆盖的问题类型视为已发生的具体故障。

## 5. 功能请求与路线图信号

- **安全可观测性补强**：记录容器 ID 并建立会话关联，是 [#4687](https://github.com/nanocoai/nanoclaw/issues/4687) 的直接需求。它可能推动运行记录或审计信息的完善，但目前无实现 PR 或维护者承诺。
- **凭据配置流程与文档规范化**：[#4686](https://github.com/nanocoai/nanoclaw/issues/4686) 可能带动集成技能中的秘密信息处理指引调整。现有摘要未给出统一替代方案，不能确认具体实现方向。
- **近期集成候选偏向维护改进**：加固镜像已有开放的 [#4685](https://github.com/nanocoai/nanoclaw/pull/4685) 与 [#4684](https://github.com/nanocoai/nanoclaw/pull/4684)；CI 和 OpenCode 测试修正则已有关闭 PR。它们比尚无实现的需求更接近交付，但**没有下一版本排期证据**。

## 6. 用户反馈摘要

**没有可用于提炼的 Issue 评论内容**，因此以下仅归纳报告正文中的痛点，不代表社区共识或满意度评价：

- **安全运维场景**：主机 EDR、文件完整性监控或杀毒工具发现文件后，需要把宿主机路径映射到具体会话；当前缺少容器 ID 记录使调查链路中断。[#4687](https://github.com/nanocoai/nanoclaw/issues/4687)
- **第三方集成配置场景**：用户不希望为了完成集成，将服务账号 JSON 等原始凭据直接放入聊天提示或不安全的示例操作中。[#4686](https://github.com/nanocoai/nanoclaw/issues/4686)
- **不同主机权限配置场景**：OpenCode 安装相关测试需要适应不同 umask，而非依赖常见默认值。这一痛点来自 PR 描述，并非独立用户评论。[#4688](https://github.com/nanocoai/nanoclaw/pull/4688)

现有样本不足以判断用户总体满意度。

## 7. 待处理积压

**所给数据没有足够长的历史记录，不能认定存在“长期未响应”积压。** 当前更适合关注以下待办：

1. **为两项安全相关报告提供首次回应**：明确凭据文档整改范围，以及容器 ID 记录的需求边界和优先级。两条 Issue 当前均为 0 评论。  
   链接：[凭据指引 #4686](https://github.com/nanocoai/nanoclaw/issues/4686) · [容器追溯 #4687](https://github.com/nanocoai/nanoclaw/issues/4687)

2. **梳理重复目标的镜像刷新 PR**：确认较新构建是否替代较早构建，以及各自验证结果，减少队列冗余。  
   链接：[#4685](https://github.com/nanocoai/nanoclaw/pull/4685) · [#4684](https://github.com/nanocoai/nanoclaw/pull/4684)

3. **核实已关闭 PR 的最终处置**：确认 CI lint 与 OpenCode 修正是已合并、被替代还是未采纳，避免将“关闭”误读为“已修复”。  
   链接：[#4689](https://github.com/nanocoai/nanoclaw/pull/4689) · [#4688](https://github.com/nanocoai/nanoclaw/pull/4688)

**健康度结论**：NanoClaw 保持了安全与工程质量方向的维护活动，但当前互动样本较小、合并状态信息不完整。短期最值得跟踪的是安全 Issue 的首次响应、镜像更新队列的收敛，以及两项关闭 PR 是否真正进入主分支。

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

# LobsterAI 项目动态日报
**日期：2026-12-16**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> **统计口径**：依据提供的过去 24 小时快照，条目时间均标为 2026-12-15。22 条更新 PR 中仅展示 20 条；`CLOSED` 无法区分“已合并”与“未合并关闭”，以下不将其直接视为已进入主分支。PR 评论数缺失，不据此判断讨论热度。今日无新版本发布。

## 1. 今日速览

过去 24 小时，项目有 **1 条 Issue、22 条 PR 更新**，其中 20 条 PR 已合并或关闭、2 条仍待处理，开发活跃度较高。工作重心集中在 **DSH 任务连续性、桌面远程连接与文件交付、移动端多电脑体验**，体现出对个人 AI 助手长任务与跨端使用可靠性的持续投入。功能侧出现不中断任务的追加指令、会话头部插件扩展、PPT 入口与样式优化等进展。整体呈现“功能迭代与稳定性加固并行”的状态，但尚无新版本发布，实际交付范围仍需结合合并记录和后续 Release 确认。[PR 列表](https://github.com/netease-youdao/LobsterAI/pulls)

## 2. 项目进展

以下为本次数据中状态为 **CLOSED** 的重点 PR，不代表均已合并。

| 方向 | 重点进展 | 对项目的意义 |
|---|---|---|
| **任务执行与恢复** | [#3426](https://github.com/netease-youdao/LobsterAI/pull/3426) 对默认策略下的 HTTP 502/503/504 延长退避，最多重试 5 次，并提供重试状态及失败后继续执行能力；[#3434](https://github.com/netease-youdao/LobsterAI/pull/3434) 加固停止收尾、只读观察及后续任务交接 | 减少短暂模型网关故障导致的整轮任务中断，完善停止与恢复边界 |
| **不中断的追加指令** | [#3431](https://github.com/netease-youdao/LobsterAI/pull/3431) 通过 DSH `mode: 'steer'` 在下一步骤投递排队指令，而非停止并重启当前轮次 | 改善用户在 Agent 执行途中补充要求的协作体验 |
| **远程连接与成果交付** | [#3425](https://github.com/netease-youdao/LobsterAI/pull/3425) 加强连接存活检测和无人值守恢复；[#3423](https://github.com/netease-youdao/LobsterAI/pull/3423) 持久化文件交付证据并合并大回复；[#3436](https://github.com/netease-youdao/LobsterAI/pull/3436) 修复目录基线超过每根目录 256 项时的交付遗漏，增加历史任务文件手动重同步 | 集中补齐“移动端发起、桌面执行、跨端取回结果”链路 |
| **历史会话与日志边界** | [#3438](https://github.com/netease-youdao/LobsterAI/pull/3438) 保持恢复的 IM 历史会话只读，并对聊天、实例标识脱敏；[#3422](https://github.com/netease-youdao/LobsterAI/pull/3422) 防止恢复会话后的消息翻页重复请求 | 降低历史会话误写、同步边界混乱及重复加载风险 |
| **桌面启动稳定性** | [#3429](https://github.com/netease-youdao/LobsterAI/pull/3429) 将阻塞式子进程操作移出 Electron 主事件循环，改善窗口加载恢复并延后部分后台扫描 | 面向启动卡顿、窗口恢复及低性能渲染环境进行加固 |
| **插件与内容创作** | [#3437](https://github.com/netease-youdao/LobsterAI/pull/3437) 增加动态会话头插件扩展、内置 `chat` DSH Agent 预设并刷新插件界面；[#3424](https://github.com/netease-youdao/LobsterAI/pull/3424) 调整 PPT 首页展示、视觉样式与行内指标更新 | 同时推进扩展能力与面向普通用户的创作入口 |
| **移动端一致性** | iOS、Android 优先展示在线可执行设备（[#3427](https://github.com/netease-youdao/LobsterAI/pull/3427)、[#3433](https://github.com/netease-youdao/LobsterAI/pull/3433)），移除 Agent 侧栏冗余设备切换器（[#3428](https://github.com/netease-youdao/LobsterAI/pull/3428)、[#3432](https://github.com/netease-youdao/LobsterAI/pull/3432)）；[#3418](https://github.com/netease-youdao/LobsterAI/pull/3418) 改善移动表格阅读与文件操作 | 减少多电脑场景下的选择混淆，提升附件使用体验 |

**进展判断：** 本轮不是单一功能突破，而是围绕 Agent 任务生命周期和跨端交付进行多点补强。移动端 PR 摘要提供了单测、模拟器或真机验证信息，是积极的质量信号；但这些是提交者报告，不能替代合并后回归与发布验证。

## 3. 社区热点

现有数据不足以生成可信的“评论最多 PR”排行榜：所有展示 PR 的评论数均为 `undefined`，点赞均为 0。

- **唯一可量化的 Issue 讨论：[Issue #3419：不支持 opencode](https://github.com/netease-youdao/LobsterAI/issues/3419)**  
  目前为 OPEN，1 条评论、0 个点赞。用户反馈 LobsterAI 无法连接 opencode，而其所称的“dsh 官方”可以，指向对 **底层能力与应用集成能力一致性** 的期待。快照未提供评论正文，无法确认维护者回应或排查结论。

- **开发活动最集中的主题：远程可靠性与任务恢复。**  
  [#3425](https://github.com/netease-youdao/LobsterAI/pull/3425)、[#3426](https://github.com/netease-youdao/LobsterAI/pull/3426)、[#3436](https://github.com/netease-youdao/LobsterAI/pull/3436) 等共同覆盖断连、网关失败和结果交付。它们体现工程投入方向，**不等同于社区讨论最热**。

## 4. Bug 与稳定性

以下优先级按潜在影响推定，并非项目官方定级；PR 描述中的既有问题不一定是当天首次报告。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高：结果正确性** | 表格 “Add to chat” 包含已过滤掉的行，可能让模型基于不应选入的数据生成错误结果；示例涉及订单拣货数量失真 | 已有 **OPEN** 修复 PR [#3420](https://github.com/netease-youdao/LobsterAI/pull/3420) |
| **高：任务完成与交付** | 短暂网关 502 可能快速耗尽重试；远程连接可能静默失活；任务文件可能未完整交付 | 已有 CLOSED PR [#3426](https://github.com/netease-youdao/LobsterAI/pull/3426)、[#3425](https://github.com/netease-youdao/LobsterAI/pull/3425)、[#3423](https://github.com/netease-youdao/LobsterAI/pull/3423)、[#3436](https://github.com/netease-youdao/LobsterAI/pull/3436)，合并情况待核实 |
| **中高：会话与隐私边界** | 恢复的 IM 会话写入边界、替代会话同步及日志标识暴露需要加固；数据未证明已发生泄露事件 | 已有 CLOSED PR [#3438](https://github.com/netease-youdao/LobsterAI/pull/3438) |
| **中高：桌面响应** | 主进程中的阻塞式子进程操作、窗口加载停滞及高开销合成可能影响启动响应 | 已有 CLOSED PR [#3429](https://github.com/netease-youdao/LobsterAI/pull/3429) |
| **中：技能监听生命周期** | 监听停止后，旧回调仍可能触发比较、重新挂接监听器并发送技能变更 | 已有 **OPEN** 修复 PR [#3421](https://github.com/netease-youdao/LobsterAI/pull/3421)，关联 [Issue #629](https://github.com/netease-youdao/LobsterAI/issues/629) |
| **中：连接兼容性** | 用户报告不能连接 opencode，影响该集成场景 | [Issue #3419](https://github.com/netease-youdao/LobsterAI/issues/3419) 仍开放；所给数据未见对应修复 PR |

**使用提醒：** 网关失败后“继续执行”并不意味着外部操作可无条件重放；[#3426](https://github.com/netease-youdao/LobsterAI/pull/3426) 明确提到，已有外部写入等操作仍需核对。

## 5. 功能请求与路线图信号

- **明确用户需求：opencode 连接支持或兼容性补齐。**  
  [Issue #3419](https://github.com/netease-youdao/LobsterAI/issues/3419) 尚无可见对应 PR，不能判断已纳入下一版本；应先确认是配置差异、版本差异还是适配缺口。

- **较强的近期交付信号：任务中途协作与插件扩展。**  
  [#3431](https://github.com/netease-youdao/LobsterAI/pull/3431) 的 steer 追加指令、[#3437](https://github.com/netease-youdao/LobsterAI/pull/3437) 的会话头插件扩展均已有 CLOSED PR，说明相关能力已有具体实现活动，但发布时间未定。

- **产品体验方向：跨端成果可达与创作入口强化。**  
  手动文件重同步（[#3436](https://github.com/netease-youdao/LobsterAI/pull/3436)）和 PPT 展示升级（[#3424](https://github.com/netease-youdao/LobsterAI/pull/3424)）表明项目同时关注交付可靠性与功能可发现性；这些属于开发信号，不能据此认定来自用户功能请求。

## 6. 用户反馈摘要

**可直接归因于 Issue 作者的反馈只有一项：**

- 用户希望在 LobsterAI 中连接 opencode，并以“dsh 官方可以”作为对照，表达的是对集成可用性及能力一致性的不满，而非已得到验证的根因结论。[Issue #3419](https://github.com/netease-youdao/LobsterAI/issues/3419)

**从 PR 问题描述可补充识别的使用痛点：**

- **表格辅助决策必须忠实于当前筛选范围**，否则错误数据会进一步影响模型输出。[#3420](https://github.com/netease-youdao/LobsterAI/pull/3420)
- **远程任务完成后，成果文件必须能被找到和取回**，连接在线本身不足以保证任务闭环。[#3423](https://github.com/netease-youdao/LobsterAI/pull/3423)、[#3436](https://github.com/netease-youdao/LobsterAI/pull/3436)
- **多电脑用户需要区分“浏览历史的设备”与“执行新任务的设备”**，移动端界面调整正在减少两者混淆。[#3428](https://github.com/netease-youdao/LobsterAI/pull/3428)、[#3432](https://github.com/netease-youdao/LobsterAI/pull/3432)

未提供 Issue 评论正文或明确正向评价，因此不能提炼真实的满意度结论。

## 7. 待处理积压

当前快照不足以识别“长期未响应”条目：可见的开放 Issue 和 PR 均创建于 2026-12-15。建议关注以下待办，而非将其标记为陈旧积压：

1. **优先审查表格数据范围修复。** [PR #3420](https://github.com/netease-youdao/LobsterAI/pull/3420) 涉及模型输入正确性，建议重点回归筛选、选区和发送前草稿的一致性。
2. **审查技能监听停止后的旧回调隔离。** [PR #3421](https://github.com/netease-youdao/LobsterAI/pull/3421) 关联 [Issue #629](https://github.com/netease-youdao/LobsterAI/issues/629)，但缺少该 Issue 的时间和互动记录，不能判断其是否长期停滞。
3. **补齐 opencode 问题复现信息。** [Issue #3419](https://github.com/netease-youdao/LobsterAI/issues/3419) 建议收集 LobsterAI/DSH 版本、连接配置、错误日志及官方环境对照步骤，以确定适配责任边界。

**总体健康度：开发活动较强，稳定性治理方向清晰；发布落地与用户问题响应效果仍待验证。** 下一观察重点应是开放修复 PR 的处理、CLOSED PR 的实际合并情况，以及这些跨端与任务恢复改进能否进入可验证的新版本。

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

# CoPaw 项目动态日报
**日期：2026-12-16｜统计范围：所提供的过去 24 小时 GitHub 更新**

> **数据口径**：项目入口为 [agentscope-ai/CoPaw](https://github.com/agentscope-ai/CoPaw)，但所提供的 Issue、PR 和 Release 均指向 `agentscope-ai/QwenPaw`，下文保留原始记录链接。具体条目的时间均为 2026-12-15；PR 仅提供 OPEN/CLOSED 状态，无法确认 CLOSED 是否代表已合并。

## 1. 今日速览

过去 24 小时，项目有 **10 条 Issue、18 条 PR 更新，并发布 v2.3.1**，开发与社区反馈较活跃。工作重心呈现“移动端入口扩展 + 发布后稳定性修补”双线推进，16 条 PR 仍待合并，2 条已关闭，但不能据此认定修复已进入主分支。社区反馈集中在 Console 交互、备份可靠性、插件运行与长会话上下文管理，其中长会话 token 估算问题的潜在影响最突出。多个当天报告的问题已出现对应修复 PR，响应速度积极，但修复落地和验证仍是当前项目健康度的关键观察点。  
相关入口：[v2.3.1](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1) · [长会话问题 #9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) · [Console 修复 #9296](https://github.com/agentscope-ai/QwenPaw/pull/9296)

## 2. 版本发布

### [v2.3.1：新增 Mobile Web App](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1)

本次提供的 Release 摘要明确包含以下能力：

- 通过[手机浏览器入口](https://platform.agentscope.io/m)使用 Mobile Web App。
- 在云端工作区与已连接的本地工作区之间切换。
- 在手机上继续对话、处理审批。
- 本地工作区接入需要宿主在线；后续连接条件在原始摘要中被截断，需查阅完整发布说明。

**破坏性变更与迁移注意事项：**
- 当前摘要未提供破坏性变更、配置迁移或兼容性说明，**不能据此认定没有破坏性变更**。
- 发布安装验证任务已建立，但数据未提供各平台通过结果；安装或升级前宜检查验证状态。
- v2.3.1 已收到输入框不清空、MCP 页头样式及备份计数等反馈；尚不能确认这些都是该版本新引入的回归。

相关记录：[安装验证 #9281](https://github.com/agentscope-ai/QwenPaw/issues/9281) · [输入框问题 #9293](https://github.com/agentscope-ai/QwenPaw/issues/9293) · [MCP 页头 #9290](https://github.com/agentscope-ai/QwenPaw/issues/9290)

## 3. 项目进展

### 已关闭的 PR：推进结果仍需核实

| PR | 方向与意义 | 当前可确认状态 |
|---|---|---|
| [#9284：版本号调整至 2.3.2b1](https://github.com/agentscope-ai/QwenPaw/pull/9284) | 显示下一开发版本的版本号准备工作 | CLOSED，无法确认已合并，也不代表 2.3.2b1 已发布 |
| [#9271：防止 Agent 重载期间手动 heartbeat 失败](https://github.com/agentscope-ai/QwenPaw/pull/9271) | 面向定时任务与运行时重载的稳定性改进 | CLOSED，摘要为模板内容，缺少实施和验证详情 |

### 待合并的重要进展

- **统一运行时执行控制**：[PR #9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) 为 WIP、规模 XXXL，拟统一 Console、消息渠道和后台任务在 Agent 忙碌时的消息处理、steering 与执行协调，并恢复可操作队列。这是当天最显著的架构级信号，但尚未形成可交付成果。
- **备份链路集中改进**：[PR #9294](https://github.com/agentscope-ai/QwenPaw/pull/9294) 避免签名时重复压缩文件；[PR #9292](https://github.com/agentscope-ai/QwenPaw/pull/9292) 修正归档 Agent 数量；[PR #9278](https://github.com/agentscope-ai/QwenPaw/pull/9278) 在暂存写入失败时中止备份，覆盖性能、统计准确性与完整性三个层面。
- **桌面端与会话恢复**：[PR #9272](https://github.com/agentscope-ai/QwenPaw/pull/9272) 改善 Windows 插件启动阻塞和初始化请求恢复；[PR #9275](https://github.com/agentscope-ai/QwenPaw/pull/9275) 跳过数据库文件缺失的过期会话目录记录。
- **治理与任务收尾**：[PR #9274](https://github.com/agentscope-ai/QwenPaw/pull/9274) 修补策略执行缺口；[PR #9273](https://github.com/agentscope-ai/QwenPaw/pull/9273) 拟在达到迭代上限时给模型一次无工具总结机会。

**进展判断：** 当天形成了较丰富的修复候选，但不能把 18 条 PR 更新等同于 18 项已交付改进。除新版本发布外，工程进展主要仍处于审查、验证与集成阶段。

## 4. 社区热点

Issue 评论数最高仅为 **2 条**，且全部 Issue 的 👍 均为 **0**，目前没有形成高热度讨论；PR 评论数字段缺失，无法进行 PR 热度排名。

| 议题 | 互动 | 反映的诉求 |
|---|---:|---|
| [MCP 页头样式不统一 #9290](https://github.com/agentscope-ai/QwenPaw/issues/9290) | 2 评论 | 插件页面应与宿主 Console 保持一致的设计与布局 |
| [容器重建后插件依赖丢失 #9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 2 评论 | 容器部署应具备可重建、可恢复的依赖生命周期 |
| [main 分支 mypy 检查失败 #9279](https://github.com/agentscope-ai/QwenPaw/issues/9279) | 2 评论 | 主分支应保持贡献者可运行的质量检查基线 |
| [会话重命名自动取消 #9270](https://github.com/agentscope-ai/QwenPaw/issues/9270) | 2 评论 | 高频基础操作需要稳定的焦点管理 |
| [长会话上下文膨胀 #9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | 1 评论 | 中文、多媒体长会话需要可靠的预算估算与压缩触发 |

**值得区分：讨论热度不等于风险等级。** #9295 评论不多，但报告了远高于其他 UI 问题的可用性风险，应优先排查。

## 5. Bug 与稳定性

以下等级为基于现有描述的分析优先级，并非项目官方定级；用户报告尚不等于维护者已复现。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | [#9295：中文为主的上下文估算被低估 5–7 倍](https://github.com/agentscope-ai/QwenPaw/issues/9295)。报告者在 v2.3.0.post1 部署中观察到 42 条消息累计约 349 万 prompt tokens、连续 68 次请求失败；压缩触发失效还可能阻断媒体回收 | 所给数据中未见对应 fix PR；v2.3.1 是否受影响待验证 |
| **高** | [#9283：容器重建后 creator 插件依赖丢失](https://github.com/agentscope-ai/QwenPaw/issues/9283)，插件持续处于 `failed` 状态 | 未见对应 fix PR |
| **中** | [#9289：附件路径含 `#`、`?` 或字面量 `%20` 时路径丢失](https://github.com/agentscope-ai/QwenPaw/issues/9289)，影响上传后的附件引用链路 | 未见对应 fix PR |
| **中** | [#9279：main 分支 pre-commit/mypy 失败](https://github.com/agentscope-ai/QwenPaw/issues/9279)，影响开发与质量检查 | [#9282](https://github.com/agentscope-ai/QwenPaw/pull/9282) OPEN |
| **中** | [#9293：消息已发送但输入框未清空](https://github.com/agentscope-ai/QwenPaw/issues/9293)，干扰后续输入，并存在误重复发送风险 | [#9296](https://github.com/agentscope-ai/QwenPaw/pull/9296) OPEN |
| **中** | [#9287：备份列表 Agent 数量与可恢复内容不一致](https://github.com/agentscope-ai/QwenPaw/issues/9287)，削弱备份结果可信度；尚不能据此认定实际数据丢失 | [#9292](https://github.com/agentscope-ai/QwenPaw/pull/9292) OPEN |
| **中低** | [#9270：右键重命名自动取消](https://github.com/agentscope-ai/QwenPaw/issues/9270)，会话组织操作受阻 | [#9276](https://github.com/agentscope-ai/QwenPaw/pull/9276) OPEN |
| **低** | [#9290：MCP 管理按钮、版本行与页头布局不一致](https://github.com/agentscope-ai/QwenPaw/issues/9290) | [#9291](https://github.com/agentscope-ai/QwenPaw/pull/9291) OPEN |

**PR 额外揭示的风险：**
- [#9274](https://github.com/agentscope-ai/QwenPaw/pull/9274) 涉及 HIGH 风险检测、ALLOW 规则及 OFF 模式下拒绝列表等治理执行缺口，应优先安全审查。
- [#9278](https://github.com/agentscope-ai/QwenPaw/pull/9278) 指出备份暂存写入失败可能被静默忽略，需验证失败传播与归档完整性。
- [#9288](https://github.com/agentscope-ai/QwenPaw/pull/9288) 修复 Windows PowerPoint COM 导出回退路径可能关闭用户演示文稿的问题，重点应验证用户已有应用会话不受影响。

## 6. 功能请求与路线图信号

- **持续展示最新文件链接**：用户希望多次修改文件后，仍能便捷访问最新产物，而非向上翻找历史消息。该需求直接关联个人助手的文档、设计稿与规格协作场景；当前未见对应 PR。  
  [Issue #9285](https://github.com/agentscope-ai/QwenPaw/issues/9285)

- **跨入口统一任务控制**：消息渠道 steering、Console 队列和后台任务协调已进入大型 WIP PR，表明项目在强化多入口 Agent 的执行一致性。但规模大、尚未完成，不宜承诺进入下一版本。  
  [PR #9286](https://github.com/agentscope-ai/QwenPaw/pull/9286)

- **扩展 SiliconFlow 密钥兼容性**：拟同时接受 `pk-` 与 `sk-` 前缀，属于边界较小的兼容修复，是后续版本候选，但仍取决于审核合并。  
  [PR #9269](https://github.com/agentscope-ai/QwenPaw/pull/9269)

- **更可操作的错误恢复与任务收尾**：会话消息校验失败时提供恢复指引、迭代上限时生成最终总结，反映产品正从“报错/中断”向“可解释、可继续处理”演进。  
  [PR #9280](https://github.com/agentscope-ai/QwenPaw/pull/9280) · [PR #9273](https://github.com/agentscope-ai/QwenPaw/pull/9273)

## 7. 用户反馈摘要

**数据限制：未提供评论正文，以下仅依据 Issue 描述提炼，不代表对评论内容或社区总体满意度的判断。**

- **长任务用户关注持续可用性**：长会话失败报告说明，上下文管理不是单纯的成本优化，而是能否完成多轮交接任务的基础能力。  
  [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)
- **自托管用户关注重建后能否恢复工作**：容器重建导致插件失效，暴露了部署可重复性与依赖恢复的痛点。  
  [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)
- **Console 用户被高频小故障打断**：输入框残留、重命名取消和文件链接难找，分别增加重复操作、组织会话与回溯成果的成本。  
  [#9293](https://github.com/agentscope-ai/QwenPaw/issues/9293) · [#9270](https://github.com/agentscope-ai/QwenPaw/issues/9270) · [#9285](https://github.com/agentscope-ai/QwenPaw/issues/9285)
- **备份用户需要结果可核验**：列表数量与恢复项不一致，会让用户难以判断备份是否完整。  
  [#9287](https://github.com/agentscope-ai/QwenPaw/issues/9287)

现有数据以问题报告为主，没有足够信息提炼正向满意反馈；也不应据此推断项目整体用户满意度低。

## 8. 待处理积压与维护建议

本批条目均为 12 月 15 日创建或更新，且缺少维护者回复身份和历史记录，**无法识别“长期未响应”的积压**。建议将以下事项列入近期跟踪队列：

1. **优先确认长会话风险的影响范围**：复现 CJK 估算偏差、压缩触发及媒体回收的联动关系，并明确 v2.3.1 是否受影响。  
   [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)
2. **为尚无修复 PR 的部署与附件问题明确负责人**：容器依赖恢复、特殊字符路径处理都涉及实际工作流阻断。  
   [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) · [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289)
3. **优先审核治理与备份完整性修复**：避免安全策略缺口和静默备份遗漏被普通 UI 修复淹没。  
   [#9274](https://github.com/agentscope-ai/QwenPaw/pull/9274) · [#9278](https://github.com/agentscope-ai/QwenPaw/pull/9278)
4. **补齐发布验证与关闭 PR 的结果证据**：确认安装验证结果，以及 CLOSED PR 的合并状态，形成可审计的发布闭环。  
   [#9281](https://github.com/agentscope-ai/QwenPaw/issues/9281) · [#9284](https://github.com/agentscope-ai/QwenPaw/pull/9284) · [#9271](https://github.com/agentscope-ai/QwenPaw/pull/9271)

**总体评价：项目活跃、问题响应较快，但稳定性压力明确。下一阶段应重点观察高风险问题是否完成复现、修复合并及发布验证，而不只是 PR 数量增长。**

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw 项目动态日报
**日期：2026-12-16**  
**统计范围：所提供的过去 24 小时 GitHub 更新数据**  
**项目地址：[qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw)**

## 1. 今日速览

ZeptoClaw 今日活跃度较低：统计窗口内没有 Issue 更新，仅有 1 条待合并 PR，且由 Dependabot 自动提交。唯一变更是将 Docker 配置中的 Rust 镜像从 `1.98-slim-trixie` 升级至 `1.100-slim-trixie`，属于工具链依赖维护，而非产品功能迭代。今日没有新版本发布，也没有 PR 合并或关闭，因此尚无已落地的功能或修复增量。当前数据体现出自动化依赖维护仍在运行，但不足以判断整体维护响应速度、用户满意度或长期项目健康状况。  
关联：[PR #730](https://github.com/qhkm/zeptoclaw/pull/730)

## 2. 项目进展

- **已落地进展：无。** 所提供数据中，今日没有合并或关闭的 PR，不能将待审变更计为已经交付的成果。  
  来源：[项目 PR 列表](https://github.com/qhkm/zeptoclaw/pulls)

- **待合并：Rust Docker 镜像升级。** [PR #730](https://github.com/qhkm/zeptoclaw/pull/730) 将 `rust:1.98-slim-trixie` 升级为 `rust:1.100-slim-trixie`，标签为 `dependencies`、`docker`，由 `dependabot[bot]` 提交，目前仍为 **OPEN**。该变更主要推进工具链版本跟进；给定数据未提供 CI 结果、实际兼容性评分或完整差异，尚不能确认其对构建产物、运行行为及兼容性的影响。

**进展判断：** 今日可见推进集中在依赖维护，功能交付层面暂无新增；该升级的实际价值仍取决于验证与合并结果。

## 3. 社区热点

- **唯一可见活动：[PR #730 — Rust Docker 镜像升级](https://github.com/qhkm/zeptoclaw/pull/730)。** 该 PR 获得 **0 个 👍**，评论数为 `undefined`，即评论数据缺失，不能据此认定没有评论，也无法可靠评估讨论热度。其背后的直接诉求是保持 Docker 配置中的 Rust 工具链版本更新，而非已证实的用户功能诉求。

今日没有 Issue 更新，因此没有足够证据识别活跃讨论、争议话题或社区共识。

## 4. Bug 与稳定性

- **未见新增 Bug、崩溃或回归报告。** 给定统计窗口内 Issue 更新为 0，无法建立按严重程度排列的问题清单，也没有可确认关联到具体 Bug 的修复 PR。此结论仅限本次数据，不代表项目不存在已知问题。  
  来源：[项目 Issues](https://github.com/qhkm/zeptoclaw/issues)

- **待验证项：工具链升级兼容性。** [PR #730](https://github.com/qhkm/zeptoclaw/pull/730) 是依赖升级，不应仅因标题使用 `fix(deps)` 就认定其修复了已知故障。建议合并前确认 Docker 构建、编译及测试结果；目前没有证据表明该变更已经造成回归。

## 5. 功能请求与路线图信号

- **今日未出现可确认的新功能需求。** 没有 Issue 更新，唯一待合并 PR 也不涉及 AI 智能体能力、个人助手交互或新的用户功能，无法据此推断下一版本的功能方向。  
  来源：[项目 Issues](https://github.com/qhkm/zeptoclaw/issues)、[PR #730](https://github.com/qhkm/zeptoclaw/pull/730)

- **有限信号：继续跟进工具链依赖。** 若 PR #730 验证通过并合并，后续代码或发布可能包含该镜像升级；目前没有证据表明它已被纳入某个版本计划。  
  关联：[PR #730](https://github.com/qhkm/zeptoclaw/pull/730)

## 6. 用户反馈摘要

- **暂无可提炼的真实用户反馈。** 本次没有提供 Issue 评论，唯一 PR 来自自动化机器人，且评论数据缺失。因此无法客观归纳用户痛点、使用场景或满意／不满意之处，也不应将“没有 Issue 更新”等同于“用户没有问题”。  
  来源：[项目 Issues](https://github.com/qhkm/zeptoclaw/issues)、[PR #730](https://github.com/qhkm/zeptoclaw/pull/730)

## 7. 待处理积压

- **待审事项：[PR #730](https://github.com/qhkm/zeptoclaw/pull/730)。** 该 PR 创建于 2026-12-15，截至日报日期仅约一天，不能归类为长期积压。维护者可优先检查 CI 状态及工具链兼容性，再决定是否合并。
- **长期未响应事项：数据不足，无法识别。** 本次数据不包含历史开放 Issue／PR、最后维护者响应时间或阻塞关系，无法据此评价长期积压程度。  
  排查入口：[开放 Issues](https://github.com/qhkm/zeptoclaw/issues?q=is%3Aissue+is%3Aopen)、[开放 PR](https://github.com/qhkm/zeptoclaw/pulls?q=is%3Apr+is%3Aopen)

---

**健康度结论：** 今日属于**低活跃度、自动化依赖维护驱动**的更新日。没有新增故障报告，也没有已合并的修复或功能成果；短期最明确的观察点是 [PR #730](https://github.com/qhkm/zeptoclaw/pull/730) 的验证与审查进度。单日样本不足以支持“维护停滞”或“稳定性良好”等更强结论。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-16** · [项目仓库](https://github.com/zeroclaw-labs/zeroclaw)

> **统计口径**：以下按所提供的“过去24小时”数据汇总；部分记录的更新时间为 12 月 14 日，未与日报日期严格对齐，因此将其视为本批次活跃条目，而非全部认定为今日新增。PR 仅展示 26 条中的 20 条，评论数字段均缺失，且未提供评论正文。

## 1. 今日速览

过去24小时共有 **8 条 Issue、26 条 PR 更新**，但没有 Issue 关闭、PR 合并或关闭，也没有新版本发布，呈现出“贡献活跃、交付尚待落地”的状态。记忆系统是最集中的问题域：8 条 Issue 中有 **6 条涉及记忆后端**，覆盖数据丢失、清空后恢复、持久化查询和 Markdown 读取问题。待审 PR 同时推进守护进程运行时更新、渠道配置与安全加固，但这些仍属于候选改进，不能视为已交付能力。当前最需优先关注的是 **Qdrant 更新失败导致旧记忆丢失**，以及 **Landlock 不受内核支持时可能未实际隔离命令**的风险。  
相关：[Issues](https://github.com/zeroclaw-labs/zeroclaw/issues) · [PRs](https://github.com/zeroclaw-labs/zeroclaw/pulls)

## 2. 项目进展

**本批次合并/关闭 PR 为 0，因此无法确认主干已交付新的功能或修复。** 以下是待审工作的主要方向，而非已完成进展：

| 方向 | 关键待审 PR | 潜在推进 |
|---|---|---|
| 记忆可靠性 | [#13381](https://github.com/zeroclaw-labs/zeroclaw/pull/13381)、[#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) | 分别处理 Qdrant 更新失败丢失旧记录、SQLite 清空后被旧快照恢复 |
| 运行中配置更新 | [#13406](https://github.com/zeroclaw-labs/zeroclaw/pull/13406)、[#13386](https://github.com/zeroclaw-labs/zeroclaw/pull/13386)、[#13385](https://github.com/zeroclaw-labs/zeroclaw/pull/13385) | 将部分 CLI 修改交给运行中的 daemon，支持网关端口交接、轮次间重建符合条件的知识工具 |
| 安全边界 | [#13401](https://github.com/zeroclaw-labs/zeroclaw/pull/13401)、[#13382](https://github.com/zeroclaw-labs/zeroclaw/pull/13382) | 在工具派发前重新校验原生策略，纠正 Landlock 可用性判断 |
| 安装与发行质量 | [#13409](https://github.com/zeroclaw-labs/zeroclaw/pull/13409)、[#13408](https://github.com/zeroclaw-labs/zeroclaw/pull/13408) | 预编译安装下载失败时停止；为两种架构的 macOS CLI 归档补充签名、公证流程 |

**进展判断**：修复方案供给较充足，但实际交付增量尚未体现。运行时更新相关 PR 中有多项标记为 `risk:high`，且部分基于功能分支，维护者需关注依赖顺序与集成回归，不能将它们简单视为可独立合并的小改动。

## 3. 社区热点

当前只能按 **Issue 已知评论数**判断讨论热度；PR 评论数据缺失，不能据此排名。展示条目的 👍 均为 0。

- **Qdrant 更新的失败安全性：2 条评论，为已知评论最多的 Issue。**  
  [Issue #13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) 指出“先删除、后写入”会在写入失败时丢失旧记忆，已有待审 [PR #13381](https://github.com/zeroclaw-labs/zeroclaw/pull/13381)。其核心诉求是：一次失败的更新不应破坏原有数据。

- **服务启动时执行一次任务：1 条评论。**  
  [Issue #13383](https://github.com/zeroclaw-labs/zeroclaw/issues/13383) 请求新增 `@reboot` 类型的 cron 调度，反映出用户希望把启动初始化、状态恢复等自动化任务纳入统一调度体系。

- **记忆系统形成集中反馈，但不等于广泛共识。**  
  6 条记忆相关 Issue 均由同一位贡献者提交，更接近一次系统性的边界场景排查，不能仅凭数量推断受影响用户规模。代表问题包括 [SQLite 清空后恢复 #13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) 与 [Markdown 路径不一致 #13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390)。

## 4. Bug 与稳定性

以下优先级综合数据破坏性和安全影响排列；**S0/S2 为 Issue 提交者标注，并非已确认的维护者分级**。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **最高：S0 数据丢失** | [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377)：Qdrant 替换同一 agent、同一 key 的记录时先删除旧数据；后续写入失败会丢失旧记忆 | 已有 [#13381](https://github.com/zeroclaw-labs/zeroclaw/pull/13381)，**待合并** |
| **高：隔离失效风险** | [#13382](https://github.com/zeroclaw-labs/zeroclaw/pull/13382) 报告：不支持 Landlock 的内核可能仍被识别为可用，导致命令执行没有实际约束 | 该 PR 本身为修复，**待合并**；未提供独立 Issue |
| **S2：删除语义失效** | [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379)：SQLite 清空后，`memory reindex` 可从旧快照恢复已清除记录 | 已有 [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399)，**待合并** |
| **S2：持久化查询异常** | [#13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395)：RPC 写入带点号的 `session_id` 后，SQLite 重开时无法按原 ID 找回 | 已展示 PR 中未见对应修复 |
| **S2：读写路径不一致** | [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390)：Markdown 后端中，agent 写入工作区，但 `memory list` 读取 `data_dir`，无法列出相应记录 | 已展示 PR 中未见对应修复 |
| **S2：编码兼容性** | [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389)：UTF-16LE 日志可导致 Markdown 记忆列表失败，即使仅列 Core 内容 | 已展示 PR 中未见对应修复 |

其他值得关注的待审修复包括：SQLite 容量统计误将字符数当字节数 [#13394](https://github.com/zeroclaw-labs/zeroclaw/pull/13394)、达到分类或命名空间上限后无法原位更新 [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393)，以及切换 embedding 提供方后旧缓存写入的竞态 [#13391](https://github.com/zeroclaw-labs/zeroclaw/pull/13391)。

## 5. 功能请求与路线图信号

| 需求/方向 | 当前证据 | 纳入后续版本的信号 |
|---|---|---|
| **启动一次性任务** | [Issue #13383](https://github.com/zeroclaw-labs/zeroclaw/issues/13383) 请求 `@reboot` 调度 | 尚处需求阶段，展示数据中没有对应 PR |
| **Podman 容器启动器** | [Issue #13397](https://github.com/zeroclaw-labs/zeroclaw/issues/13397) 请求远程 daemon、pod 和 `/workspace` 存储卷支持 | 指向 rootless、Podman-only 主机适配；尚无可见实现 |
| **自托管图片生成** | [PR #13396](https://github.com/zeroclaw-labs/zeroclaw/pull/13396) 支持命名的 OpenAI-compatible Images API 配置，保留 fal.ai 默认值 | 已有实现提案，交付信号强于纯需求，但仍待审 |
| **渠道使用体验** | [#13398](https://github.com/zeroclaw-labs/zeroclaw/pull/13398) 增加微信 iLink 可选原生文本格式；[#13400](https://github.com/zeroclaw-labs/zeroclaw/pull/13400) 支持验证后轮换 Telegram token | 表明渠道格式保真与在线运维体验正在完善 |
| **减少重启的运行时管理** | [#13404](https://github.com/zeroclaw-labs/zeroclaw/pull/13404)、[#13406](https://github.com/zeroclaw-labs/zeroclaw/pull/13406) 等 | 多项关联 PR 构成较明显的方向性信号，但高风险标签和分支依赖增加了交付不确定性 |

**尚无发布计划或维护者承诺，不能确认上述功能会进入下一版本。**

## 6. 用户反馈摘要

未提供评论正文，因此不能提炼或引用评论中的真实观点；以下仅依据 Issue 描述归纳使用痛点：

- **“成功返回”不等于跨重启后仍可检索。** RPC 写入后即时可查、重开 SQLite 后不可查，会削弱会话记忆的可信度。见 [#13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395)。
- **清空操作需要具备持久、可预期的语义。** 旧快照重新带回已删除内容，会破坏用户对数据生命周期的理解。见 [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379)。
- **文件型记忆需兼顾人工编辑场景。** Windows 编辑器产生的 UTF-16LE 文件可能影响列表功能，暴露编码兼容边界。见 [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389)。
- **部署环境不只限于 Docker。** Podman 请求反映了 rootless、远程容器及持久化工作区场景的需求。见 [#13397](https://github.com/zeroclaw-labs/zeroclaw/issues/13397)。

现有材料不足以判断用户满意度，也未提供明确正向评价。

## 7. 待处理积压与维护建议

**无法确认“长期未响应”积压**：所列记录主要创建于 12 月 14—15 日，缺少维护者回复身份、历史审查和更早条目。当前更适合标注为“优先关注队列”：

1. **优先审查数据丢失与隔离修复**：先验证 [Qdrant #13381](https://github.com/zeroclaw-labs/zeroclaw/pull/13381) 和 [Landlock #13382](https://github.com/zeroclaw-labs/zeroclaw/pull/13382) 的失败路径及回归测试。
2. **补齐尚无可见修复的记忆问题分诊**：重点确认 [#13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395)、[#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390)、[#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) 的复现范围、负责人和测试覆盖。
3. **梳理高风险 PR 的依赖与合并顺序**：尤其是 [工具策略复核 #13401](https://github.com/zeroclaw-labs/zeroclaw/pull/13401) 与 [运行中资源编辑 #13406](https://github.com/zeroclaw-labs/zeroclaw/pull/13406)，避免局部通过、组合后回归。
4. **为功能需求给出方向性答复**：[Podman #13397](https://github.com/zeroclaw-labs/zeroclaw/issues/13397) 与 [`@reboot` #13383](https://github.com/zeroclaw-labs/zeroclaw/issues/13383) 值得先确认范围和架构适配，再进入实现。

**总体健康度：贡献活跃，交付效果待验证。** 本批次显示了较好的问题发现与修复提案能力，但零合并、零关闭不足以判断长期吞吐；短期最重要的不是扩大功能面，而是让数据完整性与安全边界相关修复经过验证并真正落地。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*