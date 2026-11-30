# OpenClaw 生态日报 2026-11-30

> Issues: 9 | PRs: 58 | 覆盖项目: 13 个 | 生成时间: 2026-11-30 04:30 UTC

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
**日期：2026-11-30｜统计范围：过去 24 小时**

## 1. 今日速览

OpenClaw 今日保持较高开发活跃度：**9 条 Issue 更新、58 条 PR 更新**，其中 34 条 PR 待合并，24 条已合并或关闭，暂无新版本发布。开发重心集中在大型工具目录兼容性、Gateway 权限边界、升级过程状态安全及多渠道会话隔离，而非新增大型功能。大型 MCP 工具目录触发的 Codex 请求失败是今日最值得关注的问题；Claude CLI 的工具数量上限问题已出现对应修复 PR（[#208770](https://github.com/openclaw/openclaw/issues/208770)、[#208784](https://github.com/openclaw/openclaw/issues/208784)、[#208797](https://github.com/openclaw/openclaw/pull/208797)）。整体呈现“修复响应活跃、关键问题仍待验证与评审”的状态，不能将 PR 关闭数量直接等同于已交付修复。

> **数据口径：**仅提供了 58 条 PR 中的 30 条明细；PR 评论数均为 `undefined`，无法据此排序讨论热度。`CLOSED` 不代表一定已合并，以下将明确区分“关闭”“待合并”和“已确认进入 main”。

## 2. 项目进展

### 已关闭 PR：稳定性与测试维护为主

| 事项 | 今日进展与价值 | 状态说明 |
|---|---|---|
| 大型仓库 worktree 清理与恢复 | 针对完整 Git 输出仍受 16 MiB 上限影响的问题，补齐清理、快照与恢复链路；标注 P1、可用性风险，是今日关闭项中较重要的一项 | [#208775](https://github.com/openclaw/openclaw/pull/208775) 已关闭，未提供合并信息 |
| 聊天恢复链接测试 | 确保恢复链接指向发生故障的 provider，避免错误引导 | [#208765](https://github.com/openclaw/openclaw/pull/208765) 已关闭；摘要明确同一断言已通过 [#208762](https://github.com/openclaw/openclaw/pull/208762) 进入 `main` |
| 模型目录加载优化 | 将会话凭证存储的加载限制在完整目录发现路径，减少不必要的启动依赖 | [#208771](https://github.com/openclaw/openclaw/pull/208771) 已关闭，是否合并未确认 |
| Goal 恢复操作提示 | 在工作状态仍显示 active、会话实际空闲时，提示检查队列与 worker 结果，并说明 `/goal resume` | [#208769](https://github.com/openclaw/openclaw/pull/208769) 已关闭，是否合并未确认 |
| CI 与测试覆盖补强 | 涉及富文本文件拖放等待、插件 worker 生命周期清单、Workboard 分页总数保护等 | [#208763](https://github.com/openclaw/openclaw/pull/208763)、[#208779](https://github.com/openclaw/openclaw/pull/208779)、[#208785](https://github.com/openclaw/openclaw/pull/208785) 均已关闭，合并状态未确认 |

**进展判断：**今日更像是一次横跨运行时、更新器、UI 和测试设施的维护推进，而非功能里程碑。核心风险修复仍有多项处于开放状态，因此实际改善幅度需以合并、验证及后续发布为准。

## 3. 社区热点

### ① 大型工具目录暴露出模型接入链路的边界问题
- [#208756](https://github.com/openclaw/openclaw/issues/208756) 有 **2 条评论**，为提供的 Issue 中最多：Claude CLI 会话允许工具超过 512 个时，`host=node` 的执行请求在分发前失败。
- [#208770](https://github.com/openclaw/openclaw/issues/208770)、[#208784](https://github.com/openclaw/openclaw/issues/208784) 各有 **1 条评论**：特定 `tools.deny` 配置会使 Codex 内联发送大量工具信息，触发请求体或描述大小限制。

**背后诉求：**用户需要在多 MCP 连接器、大工具目录环境中，仍能可靠执行任务并配置工具权限。这两条 Codex 报告症状相关，但现有数据不足以判定为同一根因。

### ② 多 Gateway、多 profile 的使用需求浮现
- [跨 Gateway 的 `sessions_send` 请求 #208790](https://github.com/openclaw/openclaw/issues/208790)：希望消息进入另一 Gateway 的既有会话，并保留上下文。
- [Control UI profile 指引问题 #208766](https://github.com/openclaw/openclaw/issues/208766)：登录提示命令漏掉 `--profile`，容易操作默认环境。

**背后诉求：**用户需要明确的环境边界与跨环境协作能力，而不只是单 Gateway 场景下的可用性。

### ③ 权限与会话边界是高风险评审重点
- [Stop 授权修复 #208792](https://github.com/openclaw/openclaw/pull/208792) 为开放的 P1 安全敏感 PR，拟限制谁能停止没有 owner 记录的任务。
- [Telegram topic 与 Home 历史隔离 #208778](https://github.com/openclaw/openclaw/pull/208778) 拟避免群组 topic 消息进入 Home 后续模型请求。

**热度限制：**所有给出的条目 👍 均为 0，且缺少 PR 评论数，无法认定存在高互动“爆款”讨论；以上按评论数和影响范围选择。

## 4. Bug 与稳定性

以下按优先级及潜在影响排序；**有修复 PR 不等于已解决**。

| 严重程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P1** | Codex 中特定 `tools.deny` 项导致大量工具内联或生成约 1 MiB 的 exec 描述，请求在模型运行前失败 | [#208770](https://github.com/openclaw/openclaw/issues/208770)、[#208784](https://github.com/openclaw/openclaw/issues/208784)；未见对应 fix PR，仍需产品决策或现场复现 |
| **P1** | 更新候选版本维护插件时，可能提前迁移仍在服务的 Gateway 所共享的状态，导致旧 Gateway 无法读取 | 已有开放 PR [#208776](https://github.com/openclaw/openclaw/pull/208776)，等待作者推进 |
| **P1／安全** | 缺少 owner 记录的任务需要更严格的 Stop 授权，避免不符合条件的请求者终止任务 | 已有开放 PR [#208792](https://github.com/openclaw/openclaw/pull/208792)，拟采用默认拒绝策略 |
| **P1** | npm 全局安装位于其他 Git 仓库内时，更新器可能误判安装类型，例如 Homebrew 前缀场景 | 已有开放 PR [#208600](https://github.com/openclaw/openclaw/pull/208600)，等待维护者 |
| **P2** | Claude CLI 大型工具目录会话无法执行 node 命令，报工具集合超过支持上限 | Issue [#208756](https://github.com/openclaw/openclaw/issues/208756)；对应开放 fix PR [#208797](https://github.com/openclaw/openclaw/pull/208797) |
| **P2** | 嵌套 `sessions_send` 的未标记 `AbortError` 被误分类为 timeout，触发模型 fallback 链切换 | [#208758](https://github.com/openclaw/openclaw/issues/208758)；未见 fix PR，需维护者评审和现场复现 |
| **P2／会话状态** | Telegram topic 消息可能进入 Home 历史，进而进入下一次模型请求 | 已有开放 PR [#208778](https://github.com/openclaw/openclaw/pull/208778) |
| **P2／交互** | Control UI 缺少 profile 参数，导致设备审批或 token 查询指向错误环境 | [#208766](https://github.com/openclaw/openclaw/issues/208766)；未见对应 fix PR |
| **P3** | iOS 已删除 Overview 页面，但侧栏仍请求月度费用并保存无用状态 | Issue [#208786](https://github.com/openclaw/openclaw/issues/208786)；对应开放 PR [#208795](https://github.com/openclaw/openclaw/pull/208795) |

另外，[安装包条目预算 Issue #208295](https://github.com/openclaw/openclaw/issues/208295) 今日关闭：报告记录为 **47,745 项**，超出 47,500 项预算，距更新器拒绝更新的上限仅余 2,255 项。**关闭原因及是否完成瘦身未提供，不能认定风险已消除。**

## 5. 功能请求与路线图信号

- **跨 Gateway 会话消息投递：明确需求，但尚未进入确定实施阶段。**  
  [#208790](https://github.com/openclaw/openclaw/issues/208790) 希望以 opt-in 方式向其他 Gateway 的既有会话发送消息。标签明确要求产品决策与安全评审，且无新 fix PR，短期应视为探索项，而非下一版本承诺。

- **自动化任务的检查点可靠性：已有实现推进。**  
  [#208783](https://github.com/openclaw/openclaw/pull/208783) 解决“可保存约 76,000 字符检查点，但下一轮无法完整读取”的问题。它直接影响持续运行的定时自动化，目前等待作者处理，有进入后续版本的可能。

- **本地模型选择兼容性：聚焦真实安装命名。**  
  [#208793](https://github.com/openclaw/openclaw/pull/208793) 拟保留 Ollama 模型自身的命名空间，避免选择模型后错误改写名称并请求不存在的标签。

- **性能与清理仍是近期主线。**  
  [共享 Gateway worker 轻量启动 #208782](https://github.com/openclaw/openclaw/pull/208782)、[长会话性能优化 #208581](https://github.com/openclaw/openclaw/pull/208581)、[iOS Overview 残留清理 #208795](https://github.com/openclaw/openclaw/pull/208795) 表明近期更偏向减少启动、历史读取和无用请求的成本。上述均未合并，具体发布归属未知。

## 6. 用户反馈摘要

**未提供评论正文，以下仅依据 Issue 描述提炼，不代表评论共识。**

- **工具越多，基础能力反而失效。** 多 MCP 连接器用户遭遇 node 执行失败；Codex 用户仅添加一项 deny 配置就可能导致每轮请求失败。这是“配置规模扩大后可用性下降”的直接痛点（[#208756](https://github.com/openclaw/openclaw/issues/208756)、[#208770](https://github.com/openclaw/openclaw/issues/208770)）。
- **多环境操作缺少足够明确的引导。** 用户照抄 UI 命令后可能看不到设备审批请求，或取得错误 Gateway 的 token，增加排查成本（[#208766](https://github.com/openclaw/openclaw/issues/208766)）。
- **跨 agent 协作需要延续上下文。** 跨 Gateway 需求强调投递到“既有会话”，反映用户不希望通过新会话或手工转发丢失历史语境（[#208790](https://github.com/openclaw/openclaw/issues/208790)）。
- **错误分类会改变模型执行路径。** 内部中止被解释为超时并触发 fallback，使行为偏离用户预期（[#208758](https://github.com/openclaw/openclaw/issues/208758)）。

现有数据没有可核实的满意度反馈，不宜据此判断整体用户满意或不满意。

## 7. 待处理积压与维护建议

**本批数据只覆盖约两天的创建记录，无法识别真正“长期未响应”的项目。** 以下是值得优先跟进的当前积压：

| 优先级 | 待处理项 | 建议 |
|---|---|---|
| 高 | Codex 大型工具目录故障：[#208770](https://github.com/openclaw/openclaw/issues/208770)、[#208784](https://github.com/openclaw/openclaw/issues/208784) | 确认两者根因关系，补齐现场复现并明确修复责任 |
| 高 | 升级状态安全：[#208776](https://github.com/openclaw/openclaw/pull/208776) | 优先验证旧 Gateway 服务期间的插件维护与跨版本升级路径 |
| 高 | Stop 权限边界：[#208792](https://github.com/openclaw/openclaw/pull/208792) | 完成安全敏感代码评审，确认拒绝行为与授权规则一致 |
| 高 | 安装类型误判：[#208600](https://github.com/openclaw/openclaw/pull/208600) | 已标记等待维护者，应尽快完成针对 npm-global/Homebrew 场景的评审 |
| 中 | 长会话性能：[#208581](https://github.com/openclaw/openclaw/pull/208581) | 仍需验证证据，且带兼容性、会话状态风险标签，需补齐回归测试 |
| 中 | 安装包容量风险：[#208295](https://github.com/openclaw/openclaw/issues/208295) | 核实关闭原因，并确认打包产物已回到预算内，而不只看 Issue 状态 |

**综合判断：**项目维护节奏活跃，部分新问题当天已出现对应修复；但大型工具目录、升级共享状态和授权边界仍是当前健康度的主要约束。下一阶段应优先推动这些高影响修复完成验证与落地，而不只是增加关闭数量。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-11-30｜观察窗口：过去 24 小时**

> **口径说明：**仅依据所给摘要分析，Issue、PR 数为当日更新量，不一定是新增量；PR 关闭不等于合并，待审实现不等于已交付。单日活动不能代表长期社区规模或维护质量；CoPaw 唯一反馈实际来自 QwenPaw 仓库，归属仍待确认。

## 1. 生态全景

本次覆盖的 **13 个项目中，4 个有可见活动、9 个过去 24 小时无活动**，合计记录 **14 条 Issue 更新、67 条 PR 更新**，未见新版本发布。OpenClaw 贡献了约 **87% 的 PR 更新量**，是本日样本中最主要的工程活动中心，但不能据此推断其长期用户规模或市场份额。活跃项目的关注点正从“增加能力”转向“让复杂部署可靠运行”，集中表现为多 MCP 工具兼容、多 Gateway 会话路由、权限隔离、本地模型接入和 IM 工作流修复。当前更突出的生态约束是**验证与交付闭环**：多项修复已有提案，但尚未合并或发布。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 当日健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 9 | 58 | 无新版本 | **高活动、风险修复密集。**34 条待合并，24 条已合并或关闭；大型工具目录、升级状态及授权边界仍待验证 |
| **Hermes Agent** | 4 | 7 | 无新版本 | **中等活动、候选变更较广。**全部开放，无当日交付闭环；安全和本地模型调用值得优先跟进 |
| **LobsterAI** | 0 | 2 | 无新版本 | **低量聚焦投入。**两条 PR 均待审，来自同一贡献者，主要修复 IM 使用链路 |
| **CoPaw** | 1* | 0 | 无新版本 | **低可见活动。**有工具注册冲突反馈，但仓库归属及影响范围尚待确认 |
| NanoBot | 0 | 0 | 未见发布活动 | 单日静默，长期健康度不可判定 |
| PicoClaw | 0 | 0 | 未见发布活动 | 同上 |
| NanoClaw | 0 | 0 | 未见发布活动 | 同上 |
| NullClaw | 0 | 0 | 未见发布活动 | 同上 |
| IronClaw | 0 | 0 | 未见发布活动 | 同上 |
| TinyClaw | 0 | 0 | 未见发布活动 | 同上 |
| Moltis | 0 | 0 | 未见发布活动 | 同上 |
| ZeptoClaw | 0 | 0 | 未见发布活动 | 同上 |
| ZeroClaw | 0 | 0 | 未见发布活动 | 同上 |

\* CoPaw 栏统计的是输入中归入该项目的反馈；实际链接为 `agentscope-ai/QwenPaw`，不能直接认定为 CoPaw 缺陷。

**数据限制：**OpenClaw 58 条 PR 仅提供了 30 条明细；各项目均缺少完整 PR 评论数据，因此不能进行可靠的讨论热度排名。

## 3. OpenClaw 在生态中的定位

### 优势：工程覆盖最广，复杂部署问题最充分暴露

OpenClaw 当日 PR 更新量约为 Hermes 的 **8.3 倍**，涉及模型接入、MCP、Gateway、更新器、会话状态、桌面/移动端及测试设施。与其他活跃项目相比，它更突出的是**跨组件工程维护能力与复杂运行场景覆盖**，而非当天新增某项独占功能。

部分问题当天已出现对应修复提案，例如 Claude CLI 大型工具目录问题的 [#208797](https://github.com/openclaw/openclaw/pull/208797)。但 Codex 工具目录故障、升级共享状态和 Stop 授权等关键事项仍未形成可确认的交付闭环，维护活跃不能直接等同于稳定性领先。

### 技术路线：更强调 Gateway 与会话治理

从本日议题看，OpenClaw 的工程重点围绕 **Gateway、profile、会话和工具权限**展开：

- **相较 Hermes：**两者均面临跨网关和授权隔离问题；OpenClaw 更突出运行时、升级及会话状态治理，Hermes 同时体现出 Desktop/TUI、插件扩展和模型代理成本可见性的需求。
- **相较 LobsterAI：**OpenClaw 更偏底层执行与控制机制，LobsterAI 更聚焦飞书、微信、钉钉和 Electron 桌面中的用户任务闭环。
- **相较 CoPaw 相关反馈：**OpenClaw 暴露的是工具目录规模与模型接口限制，QwenPaw 报告暴露的是工具命名冲突与日志可见性，两者属于工具治理的不同层面。

### 社区规模：只能确认当日活动领先

本批数据没有 Stars、活跃贡献者、安装量、响应时延和历史增长率，**不足以给出真实社区规模排名**。可确认的是 OpenClaw 当日工程吞吐明显领先；不能将其转换为用户数量、生态占有率或长期维护效率结论。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求及差异 |
|---|---|---|
| **工具治理与 MCP 可靠性** | OpenClaw、CoPaw 相关反馈、LobsterAI | OpenClaw 需要处理工具数量、请求大小和 deny 配置；QwenPaw 反馈涉及同名覆盖与告警缺失；LobsterAI 需要明确技能/MCP 的全局继承关系 |
| **多 Gateway、多进程会话协作** | OpenClaw、Hermes | OpenClaw 请求向其他 Gateway 的既有会话投递消息；Hermes 需要跨后端投递插件卡片、读取远程会话产物 |
| **授权隔离与默认拒绝** | OpenClaw、Hermes | OpenClaw 补强无 owner 任务的 Stop 授权；Hermes 拟在工具前置钩子异常时拒绝执行，并防止 profile 克隆继承永久批准列表 |
| **本地模型接入一致性** | OpenClaw、Hermes | OpenClaw 拟保留 Ollama 模型命名空间；Hermes 面临 llama.cpp 子智能体调用鉴权失败 |
| **长期任务与状态可信度** | OpenClaw、Hermes | OpenClaw 关注检查点可读性、长会话性能及升级状态兼容；Hermes 需要修复空 PID 导致的后台进程存活误判 |
| **多入口体验与配置可解释性** | OpenClaw、Hermes、LobsterAI | 分别体现为 profile 命令准确性、模型 namespace 展示，以及主智能体能力说明与 IM 执行反馈 |

**共同结论：**“支持连接”正在让位于“连接后能否正确隔离、可靠调用、持续观测”。这些需求相关，但不能据此认定不同项目存在相同根因。

## 5. 差异化定位分析

以下为**当日工程重心所呈现的定位**，不是对项目完整能力的评测。

| 项目 | 功能侧重 | 更直接涉及的目标用户 | 技术架构侧信号 |
|---|---|---|---|
| **OpenClaw** | 多工具执行、多环境协作、持续自动化 | 多 MCP、跨 Gateway、长任务及多渠道用户 | Gateway/profile/session 边界突出；更新兼容与权限治理复杂 |
| **Hermes Agent** | 模型路由、桌面/TUI、插件扩展与子智能体 | 本地模型用户、插件开发者、多后端使用者 | 工具钩子、profile 授权、独立 backend 与 Gateway 协作 |
| **LobsterAI** | 中文 IM 助手工作流、文件输入、技能设置 | 飞书、微信、钉钉与桌面助手用户 | Electron 主进程/渲染层及渠道适配；多账号上下文路由 |
| **CoPaw 相关反馈** | 多 MCP Driver 注册与运维诊断 | 容器化部署及多工具服务用户 | workspace 内工具命名空间、注册键与日志出口；归属待核实 |
| **其余 9 项目** | 本日无可用信号 | 无法判断 | 不宜依据名称推断轻量化、安全性或部署架构 |

## 6. 社区热度与成熟度

### 活跃度分层

- **高频工程迭代：OpenClaw。**更新量显著领先，多个风险项并行推进；当前更像高吞吐维护期，而非大型功能发布期。
- **多方向提案推进：Hermes。**安全、桌面、本地模型与插件均有投入，但当天无合并、关闭或发布成果，交付速度仍需后续观察。
- **聚焦质量修复：LobsterAI。**主要补齐已有 IM 工作流，不是扩展新渠道；贡献集中于单一提交者。
- **问题暴露阶段：CoPaw 相关反馈。**已有故障线索，尚无可见实现进展。
- **单日静默：其余 9 项目。**不能区分正常间歇、发布周期还是维护放缓。

### 热度与成熟度不能混为一谈

现有 Issue 互动很少，所给条目点赞均为 0，PR 评论数缺失，**没有足够证据识别真正的高热度社区讨论**。OpenClaw 和 Hermes 暴露出复杂部署问题，说明其维护议题具有较高复杂度，但不自动证明整体更成熟；判断成熟度还需持续观察回归测试、修复周期、发布质量和升级成功率。

总体上，活跃项目当天呈现的是 **“质量巩固主导、功能提案并行”**，尚不足以认定生态进入功能高速扩张阶段。

## 7. 值得关注的趋势信号

### ① 工具规模开始成为可靠性瓶颈
OpenClaw 的工具数量/描述大小限制，与 QwenPaw 的命名冲突反馈表明：增加 MCP 连接器并不必然提升可用能力。

**开发参考：**工具层应具备命名冲突检测、权限过滤后的大小预算、调用前校验及可观测告警；不能仅验证“注册成功”。

### ② Gateway 边界正在成为产品边界
OpenClaw 的跨 Gateway 既有会话投递，以及 Hermes 的卡片和 Artifacts 访问问题，显示用户已需要跨进程、跨网关延续同一工作流。

**开发参考：**及早明确会话归属、路由、产物访问和跨网关授权规则，避免后续仅靠 UI 补丁解决底层一致性问题。

### ③ 安全设计从正常路径延伸到异常与复制路径
钩子异常、owner 缺失、profile 克隆都属于容易遗漏的边界场景。

**开发参考：**将“异常时默认拒绝”和“配置复制不自动复制授权”纳入回归测试，而不是只检查常规审批流程。

### ④ 本地模型支持需要覆盖完整执行链
模型名称能被选择，不代表子智能体、不同路由和鉴权方式都能正常工作。

**开发参考：**兼容性测试应贯穿“模型选择—请求鉴权—工具调用—子任务委派”，避免只验证一次普通聊天请求。

### ⑤ 用户更需要可信的执行状态，而不只是任务结果
飞书流式反馈、后台进程存活检测、Goal 恢复提示和日志盲区，均指向“任务现在究竟处于什么状态”的共同需求。

**开发参考：**把开始、运行、等待、失败、中止和恢复设计为可观测状态，并提供明确失败原因，而非依赖聊天文本猜测。

---

**决策结论：**本日数据支持将 OpenClaw 视为工程活动最密集、复杂部署问题最集中的观察对象；Hermes 值得关注安全、本地模型与插件提案的落地；LobsterAI 的重点是 IM 工作流回归质量；CoPaw 相关反馈应先完成仓库归属和影响范围确认。技术选型不宜仅按 PR 数排序，更应验证各项目在自身目标场景中的**工具规模上限、授权隔离、会话归属、升级兼容和故障可观测性**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-11-30**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> 本报告仅依据提供的过去 24 小时 GitHub 数据；PR 均未合并，不能视为已交付功能或已生效修复。

## 1. 今日速览

今日共有 **4 条 Issue、7 条 PR 更新**，全部处于开放状态，未出现 Issue 关闭、PR 合并或新版本发布。贡献方向覆盖安全边界、本地模型鉴权、跨网关会话、桌面体验及插件生态，呈现出较广的开发活跃面，但当天交付闭环尚未形成。最值得关注的是两项安全加固提案，以及可能阻断本地子智能体调用的鉴权问题。社区互动证据较少：4 条 Issue 均为零评论、零点赞，PR 评论数缺失，暂不能据此判断讨论热度或维护者响应速度。

## 2. 项目进展

**今日无已合并或关闭的重要 PR，因此没有可确认进入主线的新增成果。** 以下为主要待审进展：

| 方向 | 待审内容及价值 | 状态 |
|---|---|---|
| 工具调用安全 | 当 `pre_tool_call` 钩子分发异常时，改为拒绝继续执行工具，避免异常路径绕过前置检查。[PR #161685](https://github.com/NousResearch/hermes-agent/pull/161685) | OPEN，尚未生效 |
| 配置权限隔离 | 防止克隆 profile 时继承源配置的永久命令批准列表，避免把原操作者的授权决定带入新配置。[PR #161675](https://github.com/NousResearch/hermes-agent/pull/161675) | OPEN，尚未生效 |
| 用量与成本可见性 | 增加 LiteLLM Proxy profile，并在 `/usage` 展示按 API Key 统计的消费信息。[PR #161678](https://github.com/NousResearch/hermes-agent/pull/161678) | OPEN，待审 |
| 桌面模型选择 | 对同一提供商下显示名称相同的模型补充 namespace，帮助区分不同项目或路由。[PR #161683](https://github.com/NousResearch/hermes-agent/pull/161683) | OPEN，待审 |

**进展判断：** 今日主要增加了修复和功能候选，而非完成交付；后续健康度应重点观察安全 PR 的评审、测试与合并情况。

## 3. 社区热点

**目前无法按评论或反应排出真实热度榜。** Issue 评论及点赞均为 0；PR 点赞均为 0、评论数未提供。以下按影响面列出值得关注的议题，而非“最热讨论”：

- **智能体执行的权限边界。** 钩子异常后是否继续执行工具、克隆配置是否继承长期授权，均涉及“授权应在何种边界内有效”。两项提案显示贡献者正在补强异常路径和配置复制场景下的默认安全行为。  
  链接：[PR #161685](https://github.com/NousResearch/hermes-agent/pull/161685)、[PR #161675](https://github.com/NousResearch/hermes-agent/pull/161675)。

- **分布式会话的一致体验。** 插件卡片无法送达独立后端会话，Artifacts 页面又无法读取非当前网关所属会话，反映出多进程、多网关部署下的会话路由与归属处理需求。  
  链接：[Issue #161682](https://github.com/NousResearch/hermes-agent/issues/161682)、[Issue #161679](https://github.com/NousResearch/hermes-agent/issues/161679)。

- **自托管模型服务的可操作性。** 本地 llama.cpp 的鉴权失败与 LiteLLM Proxy 缺少用量视图，分别对应“能否可靠调用”和“能否看清成本”两类诉求。  
  链接：[Issue #161684](https://github.com/NousResearch/hermes-agent/issues/161684)、[PR #161678](https://github.com/NousResearch/hermes-agent/pull/161678)。

## 4. Bug 与稳定性

以下优先按 Issue 标注的 P2/P3 排列；同级内按潜在影响范围整理，**不代表新增官方严重性评级**。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **P2** | **本地子智能体调用返回 401。** `delegate_task` 通过 model-map 的 `language`、`coding`、`structured` 等选项路由到托管 llama.cpp 时，报告因 Bearer 与原始 `Authorization` 格式差异而立即失败，影响本地多智能体工作流。[Issue #161684](https://github.com/NousResearch/hermes-agent/issues/161684) | 提供的数据中未见对应 fix PR；带有 `cause/upstream` 标签，但最终归因与修复位置仍需核实。 |
| **P2** | **后台进程存活状态误判。** env-log 探针在 bash POSIX 模式下，对空 PID 执行 `kill -0 ''` 可能返回成功，从而把无有效 PID 的进程标为运行中。[Issue #161676](https://github.com/NousResearch/hermes-agent/issues/161676) | 提供的数据中未见对应 fix PR。 |
| **P3** | **远程网关会话的 Artifacts 无法读取。** Desktop 读取非当前网关所属会话时出现静默 404 和“N could not be read”，影响跨网关产物访问及排障体验。[Issue #161679](https://github.com/NousResearch/hermes-agent/issues/161679) | 提供的数据中未见对应 fix PR。 |

**另有两项安全相关修复待审：**

- 工具前置钩子分发异常后仍继续执行工具：[PR #161685](https://github.com/NousResearch/hermes-agent/pull/161685)。
- profile 克隆继承可跳过审批的命令白名单：[PR #161675](https://github.com/NousResearch/hermes-agent/pull/161675)。

二者虽标注为 P3，但涉及执行控制边界，建议优先评审；现有摘要不足以判断可利用条件或实际风险范围。今日数据中未出现明确的崩溃报告。

## 5. 功能请求与路线图信号

| 需求 / 提案 | 路线图信号 |
|---|---|
| **让插件卡片触达 TUI / Desktop 独立后端会话。** 用户在 macOS、v0.23.5 环境下报告，`ctx.post_card` 受限于 gateway 自身事件循环和持有的会话。[Issue #161682](https://github.com/NousResearch/hermes-agent/issues/161682) | 指向跨进程会话消息投递能力；当前未见实现 PR，短期交付不确定。 |
| **LiteLLM Proxy 的按 Key 消费展示。** [PR #161678](https://github.com/NousResearch/hermes-agent/pull/161678) | 已有实现提案，是后续版本候选；是否纳入取决于评审、测试与发布安排。 |
| **同名模型显示 namespace。** [PR #161683](https://github.com/NousResearch/hermes-agent/pull/161683) | 范围相对聚焦的桌面可用性改进，已有待审 PR，但尚无发布承诺。 |
| **插件目录增加 Mob。** 提案将其作为 agent swarm 的合并门禁，以记录输出保持逐字节一致、以及特定目标下的性能验证来约束变更。[PR #161681](https://github.com/NousResearch/hermes-agent/pull/161681) | 多智能体协作生态扩展信号，不等同于 Hermes 核心已集成该能力。 |
| **插件目录增加 Kalends v0.3.1。** 将 iCloud Calendar 带入 Hermes 侧栏。[PR #161680](https://github.com/NousResearch/hermes-agent/pull/161680) | 个人助手场景进一步向日历管理延伸；属于插件收录提案。 |
| **mediarag 更名为 bibliotheque 0.1.27。** 涉及目录文件替换与工具 ID 更名。[PR #161677](https://github.com/NousResearch/hermes-agent/pull/161677) | 插件生态维护事项；若合并，依赖旧名称或工具 ID 的配置、工作流需核对兼容性。 |

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论。** 以下来自提交者的问题描述，不代表社区共识：

- **本地模型用户：** 已配置的本地运行时在子任务路径上仍遭遇鉴权失败，痛点是不同调用路径的鉴权行为不一致。[Issue #161684](https://github.com/NousResearch/hermes-agent/issues/161684)
- **插件开发者及远程桌面用户：** 希望卡片消息不受 gateway 与独立 backend 进程边界限制。[Issue #161682](https://github.com/NousResearch/hermes-agent/issues/161682)
- **多网关用户：** 需要访问其他网关所属会话的产物；静默 404 使故障原因不够清晰。[Issue #161679](https://github.com/NousResearch/hermes-agent/issues/161679)
- **后台任务使用者：** 需要可信的进程存活状态，避免空 PID 导致“仍在运行”的误导。[Issue #161676](https://github.com/NousResearch/hermes-agent/issues/161676)

现有数据没有明确的满意度表达，不宜推断整体用户情绪。

## 7. 待处理积压

**无法识别长期未响应项。** 本批 Issue 和 PR 均创建于 2026-11-30，且缺少历史响应数据；当日开放项不能直接归为长期积压。

建议维护者优先跟进：

1. **安全边界验证：** 审查异常路径是否默认拒绝执行，以及克隆 profile 后授权是否正确隔离。  
   [PR #161685](https://github.com/NousResearch/hermes-agent/pull/161685)、[PR #161675](https://github.com/NousResearch/hermes-agent/pull/161675)
2. **P2 问题复现与分工：** 确认 llama.cpp 鉴权问题的责任边界，并为 POSIX 模式下的空 PID 检查补充测试。  
   [Issue #161684](https://github.com/NousResearch/hermes-agent/issues/161684)、[Issue #161676](https://github.com/NousResearch/hermes-agent/issues/161676)
3. **跨网关会话问题的共同排查：** 核查卡片投递与产物读取是否涉及共同的会话归属或路由机制，避免仅做界面层补丁。  
   [Issue #161682](https://github.com/NousResearch/hermes-agent/issues/161682)、[Issue #161679](https://github.com/NousResearch/hermes-agent/issues/161679)

**总体健康度结论：** 当日贡献覆盖面较好，安全与真实部署问题均有暴露；但零合并、零关闭以及有限的互动数据，使交付效率和维护响应质量仍需继续观察。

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

# LobsterAI 项目动态日报
**日期：2026-11-30｜统计范围：过去 24 小时**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

## 1. 今日速览
今日记录到 **2 条 PR 更新，均为当日新建且仍待合并**；无 Issue 更新、无 PR 合并或关闭，也无新版本发布，整体属于低量、聚焦式的贡献活动。两项提交均由同一位贡献者发起，分别聚焦 IM 集成修复与主智能体设置体验优化。重点是恢复飞书流式反馈、微信多账号和 IM 文件接收，同时明确主智能体对全局技能及 MCP 连接器的继承关系。当前可确认的是修复方案已提交，尚不能视为功能已交付；仅凭单日数据也不足以判断项目长期健康度。  
相关提交：[PR #3246](https://github.com/netease-youdao/LobsterAI/pull/3246)、[PR #3245](https://github.com/netease-youdao/LobsterAI/pull/3245)。

## 2. 项目进展
**今日无已合并或关闭的 PR，暂无可确认已进入主线的新增成果。** 待审进展如下：

| PR | 主要进展 | 当前状态与交付判断 |
|---|---|---|
| [#3246：恢复飞书流式反馈、微信多账号和 IM 文件接收](https://github.com/netease-youdao/LobsterAI/pull/3246) | 飞书增加“正在输入”反馈，将同轮公开回复增量写入同一卡片，并在完成、报错或中断时清理状态；微信恢复按账号索引加载已登录账号、独立轮询及会话路由；钉钉与飞书文件接入会话工作区并将路径传给模型 | **OPEN**。涉及 IM、主进程、渲染层及文档，覆盖多个用户工作流，需重点验证兼容性与异常路径 |
| [#3245：明确主智能体全局技能并增加管理入口](https://github.com/netease-youdao/LobsterAI/pull/3245) | 说明主智能体自动继承所有全局启用的技能和 MCP 连接器，替代含义不够明确的静态标签，并增加技能管理快捷入口 | **OPEN**。主要改善配置可理解性与操作路径，不代表新增技能执行能力 |

**推进程度：** 今日主要推进了修复准备与界面改进，实际交付仍取决于后续审查、合并和发布。

## 3. 社区热点
所给数据中没有活跃 Issue；两条 PR 的评论数均为 `undefined`，不能按零评论处理，且均为 **0 个 👍**，因此无法可靠评选“讨论最热”条目。按影响范围，值得优先关注：

- **多平台 IM 工作流恢复：** [PR #3246](https://github.com/netease-youdao/LobsterAI/pull/3246) 同时涉及消息反馈、多账号会话与附件输入。其背后诉求是让用户在飞书、微信和钉钉中稳定完成“发送任务—观察执行—传入文件”的闭环。
- **能力配置透明度：** [PR #3245](https://github.com/netease-youdao/LobsterAI/pull/3245) 反映出主智能体能力来源需要更清晰的说明，并应提供直接管理入口，减少用户寻找配置位置的成本。

以上为依据 PR 内容判断的关注重点，不代表已有高热度社区讨论。

## 4. Bug 与稳定性
今日没有新增 Bug Issue。以下问题根据修复 PR 描述归纳，优先级为基于影响范围的分析判断，**并非维护者官方定级**。

| 建议优先级 | 问题与影响 | Fix PR |
|---|---|---|
| **高** | **微信多账号恢复与会话保持。** 修复目标包括恢复所有已登录账号、独立上下文与会话路由，以及在新增或重扫账号时保留主号和历史会话。建议重点回归已有迁移安装及多账号并行场景 | [#3246](https://github.com/netease-youdao/LobsterAI/pull/3246)，待合并 |
| **中** | **钉钉、飞书附件输入链路。** 普通文件与引用文件需下载到工作区、展示可点击条目并向模型提供路径；失败时应提示文件名，关系到文件分析类任务能否完成 | [#3246](https.com/netease-youdao/LobsterAI/pull/3246)，待合并 |
| **中** | **飞书流式反馈与状态清理。** 修复输入状态、增量卡片更新，以及完成、报错、中断后的清理，降低用户误判任务停滞的可能 | [#3246](https://github.com/netease-youdao/LobsterAI/pull/3246)，待合并 |
| **低** | **主智能体能力说明不清晰。** 静态“全部全局 / All global”标签缺少明确说明与操作入口，可能导致用户误解技能及 MCP 的生效方式 | [#3245](https://github.com/netease-youdao/LobsterAI/pull/3245)，待合并 |

[#3246](https://github.com/netease-youdao/LobsterAI/pull/3246) 摘要提到在 Windows 上使用 Playwright/CDP 驱动真实 Electron 进行验证，但内容被截断，无法确认完整测试结果。今日数据未提供崩溃、数据丢失或安全漏洞报告。

## 5. 功能请求与路线图信号
今日没有可直接归因于用户 Issue 的新功能请求，但待审 PR 呈现两项短期方向：

- **优先完善现有 IM 集成，而非扩展新渠道。** 多账号恢复、流式状态和附件接收均围绕已有渠道补齐可用性，可能成为后续版本的修复候选；尚无合并或版本归属确认。[PR #3246](https://github.com/netease-youdao/LobsterAI/pull/3246)
- **提升智能体配置的可发现性。** 通过解释全局技能/MCP 继承关系和增加管理快捷入口，降低设置理解成本；该变更范围相对集中，但不能据此确认合并时间。[PR #3245](https://github.com/netease-youdao/LobsterAI/pull/3245)

## 6. 用户反馈摘要
**今日无 Issue 及其评论数据，无法提炼可核验的真实用户评价或满意度。** 只能从提交内容识别以下待验证的使用痛点：

- 在 IM 中使用个人助手时，需要及时知道任务是否已开始、仍在执行或已经结束；对应飞书输入状态与流式卡片修复。[PR #3246](https://github.com/netease-youdao/LobsterAI/pull/3246)
- 多个微信账号需要保留各自上下文，新增或重扫账号不应干扰原有会话；对应多账号恢复与迁移兼容处理。[PR #3246](https://github.com/netease-youdao/LobsterAI/pull/3246)
- 用户需要理解主智能体当前可用哪些技能，以及到哪里管理这些能力；对应设置说明及快捷入口改进。[PR #3245](https://github.com/netease-youdao/LobsterAI/pull/3245)

上述是对修复目标的归纳，不应视为用户原话或社区共识。

## 7. 待处理积压
本次数据没有历史 Issue/PR 清单，两条 PR 均为今日创建，**不存在可据此确认的长期未响应积压**。

维护者近期可关注：

1. **优先审查跨平台修复的回归覆盖。** 建议确认飞书私聊、群聊、话题及中断路径，微信多账号迁移与重扫，以及钉钉/飞书普通文件、引用文件和下载失败路径。[PR #3246](https://github.com/netease-youdao/LobsterAI/pull/3246)
2. **核对设置文案与实际继承行为一致性。** 确认全局启用技能/MCP 的说明准确，管理入口跳转符合预期，并检查中英文文案。[PR #3245](https://github.com/netease-youdao/LobsterAI/pull/3245)

**健康度结论：** 今日有明确、贴近核心使用场景的修复投入，但活动集中于单一贡献者，且尚未产生合并或发布成果。后续应重点观察审查响应、回归验证和合并落地，而不是将待审提交数量直接等同于交付进度。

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
**日期：2026-11-30｜统计范围：过去 24 小时**

> **数据口径提示：**本日报面向 [CoPaw](https://github.com/agentscope-ai/CoPaw)，但所提供的唯一 Issue 链接指向 `agentscope-ai/QwenPaw`。以下将其作为相关项目反馈分析，不将其直接认定为已确认的 CoPaw 缺陷。

## 1. 今日速览

过去 24 小时，数据中有 **1 条新开/活跃 Issue、0 条关闭 Issue、0 条 PR 更新，且无新版本发布**，可见开发与社区活跃度偏低。唯一新增反馈聚焦 MCP 工具注册：报告称 `display_name` 命名空间碰撞会导致同名工具被静默覆盖，且相关警告未出现在主日志中。今日未见可确认的代码修复或功能交付，主要进展来自问题暴露，而非实现落地。单日样本不足以判断项目长期健康度，但该反馈值得优先排查，因为它同时涉及工具可用性与故障可观测性。  
来源：[项目主页](https://github.com/agentscope-ai/CoPaw) · [Issue #8981](https://github.com/agentscope-ai/QwenPaw/issues/8981)

## 2. 项目进展

- **今日无可报告的 PR 合并或关闭记录。**所给数据中 PR 更新数为 0，无法确认有新功能、修复或重构交付，也无法据此估算下一版本的完成度。
- **问题识别有所推进，修复尚无可见进展。**新增反馈为 MCP 多驱动配置场景提供了故障线索，但尚未见关联 fix PR 或修复验证。

参考：[CoPaw PR 列表](https://github.com/agentscope-ai/CoPaw/pulls) · [问题反馈 #8981](https://github.com/agentscope-ai/QwenPaw/issues/8981)

## 3. 社区热点

### MCP 工具重名覆盖与日志盲区
[Issue #8981](https://github.com/agentscope-ai/QwenPaw/issues/8981)｜**OPEN｜1 条评论｜👍 0**

这是今日数据中唯一的讨论项，也是评论数最高的条目，但 **1 条评论不足以说明已形成广泛社区关注**。

报告涉及同一 workspace 下配置多个 `streamable_http` MCP Driver 的场景。其核心诉求包括：

- **工具注册可靠性：**同名工具不应在用户不知情的情况下被覆盖。
- **配置冲突可诊断性：**发生命名碰撞时，应明确指出冲突来源与影响。
- **运行日志可见性：**即使已有重复工具警告，若主日志不可见，实际排障仍可能受阻。

这反映出多 MCP 服务并用时，对命名隔离和运维可观测性的更高要求。

## 4. Bug 与稳定性

| 优先级评估 | 问题 | 潜在影响 | 当前状态 / fix PR |
|---|---|---|---|
| **较高，待复现确认** | `display_name` 命名空间碰撞导致同名工具静默覆盖 | 可能使部分已配置工具无法按预期被调用，影响多 MCP Driver 场景的完整性 | OPEN；所给数据未见 fix PR |
| **中等，伴随性问题** | 重复工具警告未进入主日志 | 增加发现配置冲突与定位根因的成本 | 与上述问题同一报告；所给数据未见 fix PR |

来源：[Issue #8981](https://github.com/agentscope-ai/QwenPaw/issues/8981)

**报告环境：**Python 3.11、site-packages 安装，Linux Docker 容器运行，使用 supervisord 管理进程。当前摘要未提供完整复现步骤、实际影响范围或维护者确认，**尚不能认定为普遍性缺陷或版本回归**。

建议维护者优先验证：重复 `display_name` 是否为触发条件、工具注册键的生成方式，以及覆盖警告在实际部署中的日志去向。

## 5. 功能请求与路线图信号

今日没有独立的新功能请求，但 [Issue #8981](https://github.com/agentscope-ai/QwenPaw/issues/8981) 暴露出三类潜在改进方向：

- **命名冲突预检：**在配置保存或工具注册阶段提示重复项。
- **明确命名空间机制：**降低多个 MCP Driver 导出同名工具时发生冲突的风险。
- **统一告警出口：**让工具覆盖等关键事件进入用户实际查看的日志。

以上是基于问题的分析建议，**并非维护者已确认的路线图**。由于今日无 PR 更新，也无发布计划信息，无法判断哪些改进可能进入下一版本。

## 6. 用户反馈摘要

基于 [Issue #8981 的报告摘要](https://github.com/agentscope-ai/QwenPaw/issues/8981)，可提炼出以下使用场景与痛点：

- **使用场景：**在容器化、进程托管环境中，为一个 workspace 配置多个 MCP Driver。
- **主要痛点：**工具可能在注册时被静默覆盖，而主日志又无法清晰暴露冲突，形成“功能异常但缺乏可见线索”的排障困境。
- **反馈指向：**用户不仅关注工具是否能用，也关注出错后是否可发现、可解释、可定位。

数据仅给出 **1 条评论的数量，未提供评论正文**，因此无法进一步提炼评论中的真实观点，也不能判断维护者是否已回应或用户是否认可处理方案。今日没有可识别的正向满意度反馈。

## 7. 待处理积压

- **新增待分诊：**[#8981](https://github.com/agentscope-ai/QwenPaw/issues/8981) 当日创建、仍为 OPEN。建议先确认仓库归属、CoPaw 是否受同类实现影响，以及问题能否复现；该条目尚不属于长期积压。
- **历史关联待核查：**报告引用 [#8175](https://github.com/agentscope-ai/QwenPaw/issues/8175)，称其同属“静默吞异常与日志盲区”类问题。当前未提供该历史 Issue 的状态、时间线和修复情况，不能将其认定为长期未响应项。
- **长期积压无法评估：**现有数据缺少历史 Issue/PR 的等待时长和响应记录，不宜据此评价维护响应效率。

---

**健康度结论：**今日呈现“**低可见活动、无可见交付、出现一项值得优先分诊的稳定性反馈**”的状态。后续最值得跟踪的是：该问题是否影响 CoPaw、是否获得维护者确认，以及是否出现覆盖多驱动重名场景的修复与测试。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

过去24小时无活动。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*