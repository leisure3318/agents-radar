# OpenClaw 生态日报 2026-12-06

> Issues: 13 | PRs: 49 | 覆盖项目: 13 个 | 生成时间: 2026-12-06 04:16 UTC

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
**日期：2026-12-06｜统计窗口：过去 24 小时**  
项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据口径**：本日报基于提供的 13 条 Issue 和 30 条 PR 明细；PR 更新总量为 49 条，明细未覆盖全部记录。PR 的 `CLOSED` 状态无法单独证明已合并，下文统一称为“已关闭”，不将其视为已进入主分支。PR 评论数均缺失，用户反馈依据 Issue 正文摘要提炼，而非未提供的评论内容。

## 1. 今日速览

- **开发与维护活跃度较高**：过去 24 小时更新了 **13 条 Issue、49 条 PR**；其中 Issue 新开/活跃 12 条、关闭 1 条，PR 待合并 36 条、合并或关闭 13 条。
- 今日工作明显偏向**稳定性与体验收敛**，重点涉及 Gateway 生命周期、升级迁移、MCP 权限与登录、子智能体协作，以及集成测试可靠性。
- 安全方面值得优先关注 Windows MXC 沙箱启动的可执行文件查找风险，已有 **P1 修复 PR，但仍待合并**：[PR #213726](https://github.com/openclaw/openclaw/pull/213726)。
- 今日**无新版本发布**。整体呈现“问题发现和修复提交活跃、交付仍待验证”的状态；部分补丁仍受 CI、兼容性审查和维护者审核约束，例如明确要求暂缓合并的 [PR #213702](https://github.com/openclaw/openclaw/pull/213702)。

## 2. 项目进展

### 今日重要关闭项

以下项目均已关闭，但现有数据不足以确认其是否合并、是否已经随版本交付。

| 事项 | 解决目标及意义 | 状态 |
|---|---|---|
| [#213322：避免将数据库版本不兼容误报为凭证问题](https://github.com/openclaw/openclaw/pull/213322) | 当较旧 CLI 读取由新版迁移过的状态数据库时，正确呈现版本/schema 拒绝原因，避免用户反复排查 Token。关联 [Issue #213321](https://github.com/openclaw/openclaw/issues/213321) 也已关闭。 | PR、Issue 均已关闭 |
| [#213703：WhatsApp 消息操作遵守会话限制](https://github.com/openclaw/openclaw/pull/213703) | 统一文件上传、表情回应等操作的目标解析与会话策略，减少不同参数写法造成的限制不一致。 | PR 已关闭 |
| [#213719：保留被拒绝 MCP 工具的列表项，并拒绝调用](https://github.com/openclaw/openclaw/pull/213719) | 调整群聊中按发送者限制 MCP 工具的行为，涉及工具可见性与调用授权的一致性。 | PR 已关闭 |
| [#213697：已投递消息不因等待回复权限不足而整体报错](https://github.com/openclaw/openclaw/pull/213697) | 针对只有 session 权限的调用者，区分“消息已接受”和“无权等待回复”，改善跨会话协作的结果语义。 | PR 已关闭 |
| [#213728：降低会话列表搜索的 Gateway CPU 开销](https://github.com/openclaw/openclaw/pull/213728) | 优化长会话列表的元数据搜索及标题处理，针对 Gateway 主线程停顿问题。 | PR 已关闭 |
| [#213724：测试区分模型切换通知与回复](https://github.com/openclaw/openclaw/pull/213724) | 避免测试把聊天历史中的模型切换提示误判为模型输出。 | PR 已关闭 |

**进展判断**：今日推进主要是修正权限边界、状态反馈和性能细节，而非发布大型新功能。关闭项覆盖多个核心路径，但由于缺少合并记录及发布信息，不能据此认定这些修复已对所有用户生效。

## 3. 社区热点

**无法可靠评出“讨论最热”条目**：13 条 Issue 均只有 1 条评论、0 个 👍，PR 评论数全部缺失。因此，下列是按影响范围与需求代表性筛选的关注主题，不是互动量排行榜。

- **多智能体体验：完成通知应直接面向用户。**  
  [Issue #213710](https://github.com/openclaw/openclaw/issues/213710) 指出，子智能体完成后，父智能体收到的指令未明确说明“本次回复会直接到达用户”，容易生成第三人称工作备忘录。背后的诉求是让多智能体编排保持自然对话体验，而非暴露内部交接过程；已有 [PR #213711](https://github.com/openclaw/openclaw/pull/213711)。

- **消息通道控制：关闭流式输出后仍收到中间说明。**  
  [Issue #213708](https://github.com/openclaw/openclaw/issues/213708) 报告 Signal 在多步骤执行期间仍发送独立的中间 commentary 消息。用户希望“只收最终结果”的配置能真正约束通道行为；所给 PR 明细中未见对应修复。

- **身份与所有权表达不清。**  
  [Issue #213734](https://github.com/openclaw/openclaw/issues/213734) 描述单用户 Tailscale 部署中，个人身份与 Shared owner 可能显示相同名称，使 People、Owner 筛选和 Automations 更难理解。该问题标注需要维护者审查及产品决策，说明需求不仅是改名，还涉及共享与个人身份的产品模型。

- **升级“成功”必须与服务可用一致。**  
  [Issue #213731](https://github.com/openclaw/openclaw/issues/213731) 报告 Gateway 无法访问时安装器仍提示升级完成；[PR #213735](https://github.com/openclaw/openclaw/pull/213735) 已提出让验证失败正确返回失败。核心诉求是提升无人值守部署的可信度。

## 4. Bug 与稳定性

以下按安全、可用性、功能正确性和体验影响排序；这是日报处理优先级，不替代仓库标签。除单独标明外，相关 Issue 均为 P2。

### 高优先级：安全与服务可用性

| 问题 | 影响与风险 | 修复状态 |
|---|---|---|
| **Windows MXC 沙箱启动可能受工作区可执行文件影响** | 沙箱工作目录被用作宿主启动器工作目录，可能影响初始化时的可执行文件查找；PR 标为 **P1 / security**。 | [PR #213726](https://github.com/openclaw/openclaw/pull/213726) 待合并 |
| **macOS Gateway 在原生退出阶段停滞** | 配置重载后监听器已关闭，但 launchd 仍认为旧进程运行；PR 摘要记载一次离线持续 **15 小时 36 分钟**。 | [PR #213744](https://github.com/openclaw/openclaw/pull/213744) 待合并 |
| **Linux 安装验证误报成功** | systemd 用户服务启动失败、Gateway 不可达，安装器仍输出完成并以成功状态退出，可能误导自动化部署。 | [Issue #213731](https://github.com/openclaw/openclaw/issues/213731)；[PR #213735](https://github.com/openclaw/openclaw/pull/213735) 待合并 |
| **升级迁移受 session-scoped sandbox 状态阻塞** | 旧数据库 schema 与新构建要求不匹配，已有会话级沙箱 agent 的升级可能被拒绝。 | [PR #213709](https://github.com/openclaw/openclaw/pull/213709) 等待维护者，涉及安全敏感改动 |

### 中优先级：认证、执行与消息行为

| 问题 | 影响 | 修复状态 |
|---|---|---|
| **Ollama 模型级 Authorization 使用 SecretRef 时图片描述失败** | 先前能力级请求头修复未覆盖匹配的 `tools.media.models[]` 配置，影响特定认证配置下的视觉能力。 | [Issue #213737](https://github.com/openclaw/openclaw/issues/213737)；所给明细未见对应 PR |
| **Linux npm 更新后无法切换 dev 渠道** | 更新成功后，继续使用同一 npm 执行渠道切换仍遭拒绝。 | [Issue #213715](https://github.com/openclaw/openclaw/issues/213715)；[PR #213716](https://github.com/openclaw/openclaw/pull/213716) 待合并 |
| **Signal 忽略用户对中间输出的限制** | 多步骤任务仍产生额外中间消息，偏离用户预期。 | [Issue #213708](https://github.com/openclaw/openclaw/issues/213708)；待维护者审查，未见对应 PR |
| **子智能体完成回复采用内部汇报口吻** | 父智能体未被明确告知本轮输出直接面向用户。 | [Issue #213710](https://github.com/openclaw/openclaw/issues/213710)；[PR #213711](https://github.com/openclaw/openclaw/pull/213711) 待合并，仍需现场复现 |
| **长任务被误报为停滞** | 子智能体运行超过 15 分钟，即使持续输出，也可能触发停滞通知。 | [PR #213736](https://github.com/openclaw/openclaw/pull/213736) 待合并 |

### 测试可靠性、诊断与界面回归

- **CLI 账户历史与模型恢复测试过早结束等待**：两项测试将首次 30 秒 `agent.wait` 超时当作任务最终结果。[Issue #213723](https://github.com/openclaw/openclaw/issues/213723)、[Issue #213722](https://github.com/openclaw/openclaw/issues/213722) 已有共同修复 [PR #213739](https://github.com/openclaw/openclaw/pull/213739)。这首先是测试等待逻辑问题，不能直接等同于模型恢复功能失效。
- **子智能体 turnover 测试存在 reset 竞态**：历史读取早于 requester reset 完成，已有 [PR #213738](https://github.com/openclaw/openclaw/pull/213738)，对应 [Issue #213720](https://github.com/openclaw/openclaw/issues/213720)。
- **Control UI 浏览器测试失败**：涉及 worker 启动及设备停止确认；[Issue #213732](https://github.com/openclaw/openclaw/issues/213732) 在基线和 PR CI 中均出现相同失败，尚不能简单归因于该 PR。
- **Bun watchdog 丢失准备阶段诊断**：停止报告可能遗漏 `awaiting: preparing`，降低卡住任务的可诊断性；[Issue #213721](https://github.com/openclaw/openclaw/issues/213721) 已有 [PR #213740](https://github.com/openclaw/openclaw/pull/213740)。
- **关闭聊天查找后宽表格横向位置丢失**：当表格曾被搜索过滤移出 transcript，再显示时回到第一列；[Issue #213725](https://github.com/openclaw/openclaw/issues/213725) 已标记修复路径明确、可排队处理，所给明细未见修复 PR。

## 5. 功能请求与路线图信号

今日明确的新功能提案不多，更多是从缺陷中显露出的产品完善方向。

| 方向 | 当前信号 | 下一版本判断 |
|---|---|---|
| **跨 agent 会话导航** | [PR #213741](https://github.com/openclaw/openclaw/pull/213741) 拟在侧边栏按 agent 展示会话，减少跨对话时跳转到独立 Sessions 页。 | 已有具体实现候选，仍待评审 |
| **MCP 登录后即时可用** | [PR #213730](https://github.com/openclaw/openclaw/pull/213730) 修复登录成功后当前聊天仍复用旧工具列表的问题。 | 有望进入后续迭代，但当前等待作者处理 |
| **降低首次听写延迟** | [PR #213743](https://github.com/openclaw/openclaw/pull/213743) 尝试复用录音开始时解析的 provider，减少停止录音后的重复发现流程。 | 补丁范围小，属于明确体验优化候选 |
| **复用云设备仓库准备产物** | [PR #213702](https://github.com/openclaw/openclaw/pull/213702) 面向重复 capture、上传、staging 和验证的成本优化。 | **明确 HOLD**，需 exact-head CI 通过，且有自动化与兼容性风险 |
| **个人与共享 owner 的区分** | [Issue #213734](https://github.com/openclaw/openclaw/issues/213734) 需要产品决策，暂无对应实现。 | 仍处需求澄清阶段，不宜预测近期交付 |

以上为实现成熟度判断，**不代表维护者承诺或正式版本计划**。

## 6. 用户反馈摘要

由于未提供评论正文，以下只提炼 Issue/PR 摘要中的使用场景与痛点：

- **自托管用户需要可信的运维反馈**：升级输出与真实健康状态不一致，以及数据库版本问题被呈现为凭证问题，都会增加无效排障成本。见 [#213731](https://github.com/openclaw/openclaw/issues/213731)、[#213321](https://github.com/openclaw/openclaw/issues/213321)。
- **多智能体用户希望隐藏内部协调细节**：第三人称完成备忘录和误触发停滞通知，会削弱“助手已理解并完成任务”的体验。见 [#213710](https://github.com/openclaw/openclaw/issues/213710)、[#213736](https://github.com/openclaw/openclaw/pull/213736)。
- **消息渠道用户重视输出节奏可控**：Signal 用户明确关闭相关输出后仍收到中间消息，反映配置语义与实际投递行为未对齐。见 [#213708](https://github.com/openclaw/openclaw/issues/213708)。
- **重度 Web UI 用户关注阅读连续性**：宽表格滚动位置、跨 agent 会话切换以及 owner 名称区分，都是长期使用时的实际摩擦。见 [#213725](https://github.com/openclaw/openclaw/issues/213725)、[#213741](https://github.com/openclaw/openclaw/pull/213741)、[#213734](https://github.com/openclaw/openclaw/issues/213734)。

**满意度证据有限**：本批数据以缺陷与修复为主，没有足够的正向反馈，不能推断社区总体满意或不满意。

## 7. 待处理积压

**本批记录主要创建于 12 月 5—6 日，无法识别真正“长期未响应”的完整积压。** 以下是值得跟进的审查队列，而非长期无人处理的定论：

| 待关注事项 | 当前阻塞或提醒 |
|---|---|
| [#213117：防止被拒绝的 Active Memory 结果进入用户轮次](https://github.com/openclaw/openclaw/pull/213117) | 摘要称原始 [PR #211064](https://github.com/openclaw/openclaw/pull/211064) 于 12 月 3 日补充真实行为证明后尚未重新审核。建议确认是否可解除验证阻塞，并避免重复处理。 |
| [#213490：官方 Codex 插件旧 API 警告](https://github.com/openclaw/openclaw/pull/213490) | 已有充分证明、等待维护者审查，但为 XL 改动且标注兼容性风险，需要跨插件兼容性验证。 |
| [#213709：升级迁移 session-scoped sandbox agent](https://github.com/openclaw/openclaw/pull/213709) | 等待维护者，涉及升级路径及安全敏感改动；建议优先确认存量用户迁移保障。 |
| [#213717：已完成请求仍被显示为 pending](https://github.com/openclaw/openclaw/pull/213717) | 等待作者，且标注会话状态风险；应验证通过 reaction 等消息工具完成任务后的状态闭环。 |
| [#213327：记忆扫描剪枝无关目录](https://github.com/openclaw/openclaw/pull/213327) | 等待作者，关联 [Issue #205462](https://github.com/openclaw/openclaw/issues/205462)；需继续推进路径 glob 与扫描行为验证。 |

### 健康度结论

OpenClaw 今日表现为**高维护活跃度、较强的问题复现与修复响应，但尚未形成可确认的发布闭环**。优先事项应是推动 P1 沙箱修复、Gateway 可用性修复和升级迁移补丁完成验证；同时继续区分真实产品故障与测试等待/竞态问题，避免 CI 噪声掩盖核心回归。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-06｜观察窗口：过去 24 小时**

> **统计口径：**以下基于所提供摘要，不代表完整仓库审计。Issues、PR 数均指窗口内更新量，不等于新增量；`CLOSED` 不等于已合并。OpenClaw、Hermes 的 PR 明细未覆盖全部更新，因此可比较维护活动，不能据此比较实际交付率。

## 1. 生态全景

本次覆盖的 **13 个项目中，6 个有可见活动，合计更新 21 条 Issue、78 条 PR，未见新版本发布**。维护活动明显集中：OpenClaw、Hermes Agent、NanoBot 合计贡献 **77 条 PR，占 98.7%**，但这仅反映当日活动分布，不代表长期社区规模。主要工作从增加功能入口转向提升日常可用性，集中于升级与恢复、权限与认证、会话管理、本地模型兼容及测试可靠性。生态的共同挑战正从“Agent 能否执行任务”，延伸到“能否在多渠道、多会话、长任务和真实部署环境中可靠完成任务”。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当日健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 13 | 49 | 无新版本 | **高维护活跃度**；核心运行链路修复密集，P1 安全与服务可用性补丁仍待验证 |
| **Hermes Agent** | 6 | 23 | 无新版本 | **较高维护活跃度**；多端、本地模型与配置完善并行，部分任务阻断问题未见修复 |
| **NanoBot** | 0 | 5 | 无新版本 | **集中式体验维护**；5 条 PR 来自同一贡献者，交付结果与参与广度待确认 |
| **PicoClaw** | 1 | 0 | 无新版本 | **低活动、需求提出阶段**；官方 WhatsApp 商业接口尚无实现动量 |
| **CoPaw** | 1 | 0 | 无新版本 | **低活动、体验反馈阶段**；定时任务会话标识问题具体，但未见修复 |
| **ZeroClaw** | 0 | 1 | 无新版本 | **低活动、测试维护**；Windows 测试容错补丁待合并 |
| NanoClaw | 0* | 0* | 未见发布 | 单日无活动，不足以判断长期健康度 |
| NullClaw | 0* | 0* | 未见发布 | 同上 |
| IronClaw | 0* | 0* | 未见发布 | 同上 |
| LobsterAI | 0* | 0* | 未见发布 | 同上 |
| TinyClaw | 0* | 0* | 未见发布 | 同上 |
| Moltis | 0* | 0* | 未见发布 | 同上 |
| ZeptoClaw | 0* | 0* | 未见发布 | 同上 |
| **合计** | **21** | **78** | **未见新版本发布** | 活动高度集中，缺少可确认的发布闭环 |

\* 原始摘要仅标注“过去 24 小时无活动”，此处按本次窗口记零，不表示没有存量 Issue、PR 或其他开发工作。

**解读重点：**PR 多说明维护吞吐需求大，既可能反映积极迭代，也可能反映较大的维护面；不能直接作为稳定性或成熟度排名。

## 3. OpenClaw 在生态中的定位

### 核心定位：覆盖面广的个人助手运行平台

与本日其他项目相比，OpenClaw 的工作跨越 **Gateway、沙箱、数据库迁移、MCP、消息渠道、子智能体、Web UI 和自动化身份模型**。从可见维护面看，它更接近需要持续运行和治理的助手平台，而非单一聊天入口或模型客户端。

| 对比维度 | OpenClaw 的表现 | 同类参照 |
|---|---|---|
| **运行与运维深度** | 关注进程退出、服务健康、升级验证、数据库兼容和沙箱迁移 | Hermes 更突出 Provider、配置和远程工作区一致性；NanoBot 更突出交互流畅度 |
| **多智能体协作** | 涉及完成通知、长任务停滞判断、跨会话权限、请求状态闭环 | Hermes 有后台 Kanban worker 与交互聊天的资源竞争治理 |
| **权限治理** | 涉及 MCP 工具可见性与调用授权、消息操作限制、Windows 沙箱安全 | NanoBot侧重权限提示清晰度；Hermes侧重认证票据、脱敏和资源边界 |
| **当日维护规模** | 49 条 PR，占全部样本 **62.8%** | 约为 Hermes 的 **2.1 倍**、NanoBot 的 **9.8 倍** |
| **当前约束** | 安全、可用性、兼容性及 CI 验证负担较重 | 功能面较广也意味着更复杂的回归矩阵 |

**优势判断：**OpenClaw 当日表现出的优势是问题覆盖面、修复响应和跨层运行治理，而非已证实的交付速度或更低故障率。

**社区规模边界：**当前只能认定 OpenClaw 的**当日维护活动最大**。缺少活跃贡献者数、独立报告者数、评审时长和长期趋势，不能据此断言其社区人数或用户规模最大。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求及含义 |
|---|---|---|
| **会话规模与连续性** | OpenClaw、NanoBot、Hermes、CoPaw | 长会话列表搜索与读取性能、终端恢复、`/resume` 恢复、定时任务目标识别；会话已成为需要持久化管理的工作对象 |
| **认证、权限与边界可理解性** | OpenClaw、NanoBot、Hermes | MCP 授权、工作区访问标签、llama.cpp 密钥发现、插件范围化票据；既要正确执行权限，也要让用户理解权限 |
| **升级、迁移与恢复可靠性** | OpenClaw、Hermes、ZeroClaw | 升级健康验证、数据库迁移、YAML 迁移、Windows 更新测试；部署生命周期成为核心工程问题 |
| **本地与自定义模型兼容** | OpenClaw、Hermes | Ollama SecretRef、llama.cpp 认证发现、图片请求降级、自定义 Provider 恢复；“接口兼容”不等于完整工作流兼容 |
| **多渠道接入与控制** | OpenClaw、NanoBot、PicoClaw | Signal 中间输出控制、WhatsApp 会话策略、渠道配对识别、官方商业 API；接入之后还需要一致的策略与身份语义 |
| **附件与多模态边界** | OpenClaw、NanoBot、Hermes | 图片描述认证、附件命名与预览限制、Slack 下载大小限制；需要同时管理能力、资源和安全边界 |
| **测试可信度与可诊断性** | OpenClaw、Hermes、ZeroClaw | 等待超时、竞态、共享测试状态污染、瞬时文件锁；必须区分产品故障与测试环境噪声 |

其中，会话治理与权限治理最具跨项目共性：前者决定长期使用能否持续，后者决定 Agent 能否被放心授权。

## 5. 差异化定位分析

以下是**基于当日议题的定位信号**，并非对完整技术架构的定论。

| 项目 | 功能侧重 | 主要适配用户／场景 | 可见架构特征与权衡 |
|---|---|---|---|
| **OpenClaw** | 多渠道、多智能体、持续运行与治理 | 自托管用户、复杂助手工作流、多会话与自动化用户 | Gateway、状态数据库、沙箱和 MCP 共同构成较宽运行面；集成丰富，但兼容与运维成本较高 |
| **Hermes Agent** | Desktop/Webapp、本地模型、浏览器和远程工作区 | 多 Provider、本地推理、浏览器自动化及远程开发用户 | 可见 Electron/Webapp、Profile、SSH 路由和后台 worker；灵活性高，但跨端与后端一致性要求高 |
| **NanoBot** | WebUI/TUI 使用流畅度与上下文恢复 | 重视聊天体验、终端多窗格和渠道接入的用户 | SQLite 会话读取、原生 TUI、终端恢复协议；当前重点是高频路径优化，部分能力受终端兼容性限制 |
| **PicoClaw** | 消息渠道扩展 | 希望采用官方 WhatsApp 商业接口的集成用户 | 已有桥接及 whatsmeow 路径；官方 Cloud API 仍是需求，不是现成能力 |
| **CoPaw** | 聊天与定时任务配置衔接 | 配置周期任务、向指定会话投递结果的用户 | 暴露出对话条目与执行会话标识的映射问题；对象模型需要在界面上保持清晰 |
| **ZeroClaw** | Windows 更新流程测试可靠性 | 本日信号主要面向维护者和 Windows 验证场景 | 有界重试用于测试瞬时共享冲突，不能据此推断生产更新机制或整体架构 |

其余七个项目当日无足够信息，**不宜仅凭名称或静默状态推断轻量性、安全性、目标硬件或技术路线**。

## 6. 社区热度与成熟度

### 活跃度分层

- **高频迭代、同时巩固质量：OpenClaw、Hermes Agent。**  
  PR 更新量明显领先，但当日主题主要是修复、兼容性和体验补齐，不能简单归为功能扩张期。
- **集中式体验迭代：NanoBot。**  
  改动覆盖性能、附件、权限和恢复，但贡献来源集中，尚不能证明形成广泛社区协作。
- **低频专项维护：ZeroClaw。**  
  本日只见测试修复，样本不足以评价整体迭代速度。
- **需求发现阶段：PicoClaw、CoPaw。**  
  这里指当日议题的阶段，而不是项目整体发展阶段。
- **窗口静默：其余七个项目。**  
  需要更长观察期，不能认定项目停滞。

### 热度与成熟度应分开评价

本批 Issue 评论与点赞普遍偏少，PR 评论又大量缺失，因此**可以比较代码维护活动，无法可靠评选社区讨论热度**。

成熟度也不应由 PR 数决定。OpenClaw 和 Hermes 暴露出较复杂的真实部署与工作流问题，说明维护关注已进入运行深水区；但两者都缺少本日可确认的发布闭环，尚不能认定这些问题已得到稳定解决。

更适合后续跟踪的指标包括：**修复进入主干的时间、发布覆盖率、升级成功率、回归率，以及关键模块的独立维护者数量**。

## 7. 值得关注的趋势信号

### ① Agent 的竞争开始包含“运行正确性”
OpenClaw 的升级误报成功、长任务误报停滞，以及 Hermes 的图片请求重复失败，都说明任务执行之外的状态判断至关重要。

**开发者启示：**明确区分“请求已接受、正在执行、已完成、无法获取结果”，避免用单一成功／失败状态描述复杂任务生命周期。

### ② 权限治理正在从底层机制走向产品界面
MCP 工具权限、工作区标签、Owner 身份和插件票据共同指向一个问题：用户不仅需要被保护，还需要知道当前授权给谁、允许做什么。

**开发者启示：**权限校验、工具可见性、身份展示和审计记录应共享一致语义；改进文案不能替代底层授权验证。

### ③ 本地模型兼容需要端到端测试
Ollama、llama.cpp 和自定义 Provider 的问题覆盖认证发现、图片输入、会话恢复和资源竞争，已超出基础 API 连通性。

**开发者启示：**兼容测试应覆盖认证、多模态、失败降级、恢复和并发负载，而不只是一次文本请求。

### ④ 长期会话正在成为助手的核心基础设施
搜索性能、终端恢复、跨 agent 导航和定时投递目标识别，说明用户期待助手承载持续工作，而非一次性问答。

**开发者启示：**及早建立稳定的会话标识、可读名称、索引与恢复机制，避免后续由不同界面各自解释同一对象。

### ⑤ 官方商业渠道出现需求信号，但尚未形成广泛动量
PicoClaw 的官方 WhatsApp Cloud API 请求提示了企业接入需求；目前只有单一反馈，不能上升为已确认的生态转向。

**开发者启示：**如面向商业集成，应预留官方 API、Webhook 和凭证管理边界，同时先验证真实需求规模。

---

## 决策结论

**本日最显著的分化不是“谁增加了更多功能”，而是“谁正在承担更复杂的运行与治理问题”。**OpenClaw 是维护活动和运行治理覆盖面最突出的参照；Hermes 更集中于多端、本地模型和工作区兼容；NanoBot 则突出高频交互路径的体验优化。

技术选型不宜按当日 PR 数排序。应先按目标场景筛选，再对**稳定版本中的实际能力、未合并关键修复及升级回退路径**做验证——尤其不要把已关闭 PR 或路线图信号当作已交付能力。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-06** · [GitHub 仓库](https://github.com/HKUDS/nanobot)

## 1. 今日速览

过去 24 小时，NanoBot 共更新 **5 条 PR**，其中 **1 条仍开放、4 条已关闭**；未记录到 Issue 更新，也没有新版本发布。今日改动集中在 **WebUI 会话列表性能、附件展示与预览限制、权限提示及渠道接入体验**，另有一项面向本地 TUI 的终端重启恢复能力。全部 PR 均由同一位贡献者提交，呈现出集中推进体验与稳定性改进的特征，代码侧有持续活动，但无法据此判断社区参与度上升。需要注意，数据仅标注 `CLOSED`，**不能确认这 4 条 PR 是否已合并**；下文将关闭状态与实际交付区分。

## 2. 项目进展

今日进展主要体现为现有交互链路的优化，而非大规模功能扩张。

| PR | 状态 | 主要推进内容 | 价值与边界 |
|---|---|---|---|
| [#7014：WebUI 会话列表覆盖索引优化](https://github.com/HKUDS/nanobot/pull/7014) | 已关闭，合并情况未提供 | 针对打开 Chats 面板或一轮对话结束后的卡顿，优化 SQLite 会话列表读取，仅查询 WebUI 所需记录与展示元数据 | 从后端读取侧补足此前浏览器渲染优化；摘要提及原查询仍可能耗时数秒，但未提供优化后的量化结果 |
| [#7012：配对弹窗与渠道配置体验改进](https://github.com/HKUDS/nanobot/pull/7012) | 已关闭，合并情况未提供 | 调整配对弹窗布局、展示渠道与发送者标识、增加底部拒绝操作，并涉及渠道安装预览和设置体验 | 降低接入流程的识别与操作成本；提供 Playwright 前后对比材料，但不等同于完整回归测试结论 |
| [#7013：终端重启后恢复活跃聊天](https://github.com/HKUDS/nanobot/pull/7013) | 已关闭，合并情况未提供 | 利用 OSC 7577 / Program Resume Protocol，让恢复的终端窗格重新打开各自聊天 | 改善多窗格工作的会话连续性；仅适用于支持该协议的终端中的本地原生 TUI |
| [#7011：工作区权限标签与内联说明](https://github.com/HKUDS/nanobot/pull/7011) | 已关闭，合并情况未提供 | 将权限标签调整为更明确的 `Workspace only` / `Full access`，并覆盖 11 种语言 | 提升文件访问边界的可见性；这是提示与文案改进，不能据此认定底层权限机制发生变化 |

**整体判断：** 今日触及性能、接入体验、权限理解与会话恢复等高频使用环节，改进范围较广，但以渐进优化为主。由于缺少合并记录、测试结果与发布信息，尚不能将这些改动全部计入已交付能力。

## 3. 社区热点

**当前无法可靠评选“讨论最活跃”的条目。** 所有 PR 的评论数均为 `undefined`，表示数据缺失而非零评论；已提供的 👍 均为 0，且没有 Issue 更新记录。

从改动主题看，以下两类需求值得关注，但它们反映的是开发关注点，并非已证实的社区热度：

- **操作流畅性与连续性：** 会话列表查询优化和终端聊天恢复，分别对应“打开聊天更快”和“重启后继续工作”的诉求。参见 [#7014](https://github.com/HKUDS/nanobot/pull/7014)、[#7013](https://github.com/HKUDS/nanobot/pull/7013)。
- **可理解、可控的助手交互：** 附件文件名、渠道发送者信息和工作区权限标签的改进，都在增强用户对“当前对象是谁、允许做什么”的判断能力。参见 [#7015](https://github.com/HKUDS/nanobot/pull/7015)、[#7012](https://github.com/HKUDS/nanobot/pull/7012)、[#7011](https://github.com/HKUDS/nanobot/pull/7011)。

## 4. Bug 与稳定性

以下按潜在影响排序；这不是已验证的事故严重等级。今日未提供崩溃报告，也没有新增 Bug Issue。

| 优先关注问题 | 影响与证据 | Fix PR 状态 |
|---|---|---|
| **会话列表读取卡顿** | PR 摘要明确指出，打开 Chats 面板或完成一轮对话时，SQLite 读取仍可能耗时数秒，影响常用路径的响应体验。标签为 P2 | [#7014](https://github.com/HKUDS/nanobot/pull/7014) 已关闭，是否合并待核实 |
| **附件预览限制与临时聊天防护** | 改动拟拒绝非文本 PDF/Office 预览，并强化临时聊天防护。现有摘要不足以确认具体失败模式、是否存在数据泄露或实际安全事件。标签为 P2 | [#7015](https://github.com/HKUDS/nanobot/pull/7015) **开放中** |
| **配对弹窗及渠道设置体验问题** | 涉及弹窗布局、渠道与发送者识别、拒绝操作及安装预览，主要影响接入流程的清晰度。标签为 P2 | [#7012](https://github.com/HKUDS/nanobot/pull/7012) 已关闭，是否合并待核实 |

另有 [#7011](https://github.com/HKUDS/nanobot/pull/7011) 改善权限边界说明，有助于减少误解，但不能将其解读为已披露安全漏洞的修复。

## 5. 功能请求与路线图信号

今日没有可直接引用的用户功能请求 Issue。根据现有 PR，可观察到以下近期方向：

- **更完整的文档附件体验：** [#7015](https://github.com/HKUDS/nanobot/pull/7015) 拟让文档附件卡片显示真实文件名，并增加预览限制与临时聊天防护；涉及 23 个文件、测试及 11 种语言同步，规模为 `+312 / -67`。这是当前仍待处理的明确候选改动，但不能保证进入下一版本。
- **本地终端工作流恢复：** [#7013](https://github.com/HKUDS/nanobot/pull/7013) 指向多窗格、长会话的连续使用场景，后续是否交付及适用范围需结合合并记录与终端兼容性说明确认。
- **WebUI 易用性与权限透明度：** [#7012](https://github.com/HKUDS/nanobot/pull/7012)、[#7011](https://github.com/HKUDS/nanobot/pull/7011) 表明开发工作正在细化渠道接入和工作区权限提示，而非仅增加新入口。

**下一版本判断：** 这些是近期开发方向信号，而非已确认的发布计划；当前没有版本说明或里程碑数据可用于确定交付时间。

## 6. 用户反馈摘要

**今日没有 Issue 或 Issue 评论数据，因此无法提炼真实用户评价，也不能判断满意度。** 以下仅为 PR 描述所反映的使用痛点，不应视为用户原话：

- **等待成本：** 会话列表加载慢，会打断打开聊天或继续对话的节奏。来源：[开发者问题描述 #7014](https://github.com/HKUDS/nanobot/pull/7014)。
- **上下文恢复成本：** 多个终端窗格恢复后，需要各自回到原聊天，而非重新启动会话。来源：[#7013](https://github.com/HKUDS/nanobot/pull/7013)。
- **对象与权限识别成本：** 用户需要清楚辨认附件文件名、配对请求来源以及助手的文件访问范围。来源：[#7015](https://github.com/HKUDS/nanobot/pull/7015)、[#7012](https://github.com/HKUDS/nanobot/pull/7012)、[#7011](https://github.com/HKUDS/nanobot/pull/7011)。

## 7. 待处理积压

**现有数据无法识别长期未响应的积压。** 所列 PR 均在今日创建并更新，没有历史 Issue、等待时长或评审记录支持“长期搁置”的判断。

当前建议关注：

1. **跟进唯一开放 PR 的评审与验证：** [#7015](https://github.com/HKUDS/nanobot/pull/7015) 同时涉及附件展示、文档预览限制、临时聊天防护与多语言同步，建议重点核验行为边界和回归测试。
2. **核实已关闭 PR 的交付去向：** 确认 [#7014](https://github.com/HKUDS/nanobot/pull/7014)、[#7012](https://github.com/HKUDS/nanobot/pull/7012)、[#7013](https://github.com/HKUDS/nanobot/pull/7013)、[#7011](https://github.com/HKUDS/nanobot/pull/7011) 是已合并、被替代还是放弃，避免发布说明误计功能。
3. **补足效果证据：** 会话查询优化宜补充前后耗时，终端恢复宜明确兼容范围，以便用户判断实际收益。对应 [#7014](https://github.com/HKUDS/nanobot/pull/7014)、[#7013](https://github.com/HKUDS/nanobot/pull/7013)。

**健康度结论：** 今日呈现持续的工程维护活动，重点是高频体验与边界清晰度；但贡献来源集中，且缺少评论、合并及测试结果数据，尚不足以判断社区响应质量与最终交付质量。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-06**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> 数据口径：过去 24 小时共更新 6 条 Issue、23 条 PR；本日报可见全部 6 条 Issue 和其中 20 条 PR。PR 的 `CLOSED` 状态不等于已合并，以下不将关闭记录视为已交付功能。今日无新版本发布。

## 1. 今日速览

过去 24 小时，Hermes Agent 有 **6 条 Issue、23 条 PR 更新**，其中 16 条 PR 待合并、7 条已合并或关闭，开发活动较活跃。工作主要集中在 **Desktop/Webapp 体验、本地模型接入、认证与脱敏、配置可靠性**，以修复和补齐现有能力为主。新增 Issue 全部为 Bug，其中 1 条 P2、5 条 P3，较突出的问题包括图片请求失败、SSH 工作区 Git 路由不一致，以及自定义 Provider 会话恢复失败。整体呈现“持续完善、多端兼容问题仍待收敛”的状态，但现有数据不足以确认实际合并量、修复交付率或社区满意度趋势。

## 2. 项目进展

### 重要合并／关闭候选进展

以下 PR 均显示为 **CLOSED，是否合并尚待确认**：

| 方向 | 重要 PR | 预期推进与价值 |
|---|---|---|
| 浏览器端本地模型 | [#164837：在浏览器模型选择器中显示已配置的本地模型](https://github.com/NousResearch/hermes-agent/pull/164837) | 放宽原先偏向 Electron 的选择限制，减少 Webapp 与桌面端的能力差异；安装界面仍保持 Electron 专属。 |
| Profile 导出 | [#164832：通过浏览器流式下载完整 Profile 归档](https://github.com/NousResearch/hermes-agent/pull/164832) | 提供经脱敏处理的归档下载路径，并处理临时文件清理，有助于迁移与备份。 |
| 侧边栏状态 | [#164844：移除空闲会话前的圆点](https://github.com/NousResearch/hermes-agent/pull/164844) | 减少已读、当前会话与未读提示之间的视觉混淆。 |
| Portal 导航 | [#164834：直接进入 Plans 时隐藏返回箭头](https://github.com/NousResearch/hermes-agent/pull/164834) | 让导航控件与实际入口一致，避免产生错误返回预期。 |

**进展判断：**可见工作主要是浏览器端能力补齐与界面细节修复，而非大规模架构升级。由于缺少合并标记及其余 3 条 PR 的详情，无法可靠量化今日实际落地主干的变更。

## 3. 社区热点

**目前无法按讨论热度排序。**6 条 Issue 均为 0 评论、0 👍；展示的 PR 评论数为 `undefined`，不能视为零，也不能用于认定“评论最多”。以下是按问题关联度和潜在影响识别的关注主题，而非热度榜。

- **受保护的本地模型能否被正确发现。**  
  [PR #164853](https://github.com/NousResearch/hermes-agent/pull/164853) 和 [PR #164843](https://github.com/NousResearch/hermes-agent/pull/164843) 都针对设置 API Key 的 llama.cpp 服务发现失败。两项工作高度相关，反映本地部署用户对“配置了密钥就应能连接”的诉求，也需要维护者协调实现，避免重复修复。

- **浏览器自动化能否沿用真实登录态。**  
  [Issue #164850](https://github.com/NousResearch/hermes-agent/issues/164850) 报告 Omarchy 的默认浏览器包装入口无法被识别，导致真实 Profile 不生效；同日已有 [修复 PR #164854](https://github.com/NousResearch/hermes-agent/pull/164854)。这一问题直接影响依赖已登录网站的自动化任务。

- **后台 Agent 与交互聊天的资源竞争。**  
  [PR #164833](https://github.com/NousResearch/hermes-agent/pull/164833) 拟让 Kanban worker 遇到普通 429 时先退避重试主 Provider，而非立即切换备用服务，避免后台大提示词占用单槽本地推理后端、拖慢交互聊天。

## 4. Bug 与稳定性

### 今日新增 Bug：按标注优先级排列

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **P2** | [#164826：内联 Base64 图片请求遇到 HTTP 400 后原样重试三次](https://github.com/NousResearch/hermes-agent/issues/164826)。通过特定本地 OpenAI 兼容网关发送图片时失败，且未回退为文本图片描述；属于多模态任务阻断。 | 所给数据中未见对应修复。 |
| **P3** | [#164849：SSH Profile 的 Git API 在网关本机执行](https://github.com/NousResearch/hermes-agent/issues/164849)。文件树跟随远端，但 Git 路由访问本机，造成工作区语义不一致，应优先核查操作目标。 | 所给数据中未见对应修复。 |
| **P3** | [#164827：`/resume` 将 `custom` 错误修复为 `custom:custom`](https://github.com/NousResearch/hermes-agent/issues/164827)。特定仅含模型设置的配置会使恢复会话在发起请求前失败。 | 所给数据中未见对应修复。 |
| **P3** | [#164850：Omarchy 默认浏览器包装入口不被识别](https://github.com/NousResearch/hermes-agent/issues/164850)。启用真实 Profile 后仍启动未登录的新浏览器。 | 已有开放的 [#164854](https://github.com/NousResearch/hermes-agent/pull/164854)，尚未确认交付。 |
| **P3** | [#164845：TUI 版本信息陈旧](https://github.com/NousResearch/hermes-agent/issues/164845)。缺少提交距离，发布日期固定为旧日期，影响版本核对和故障定位。 | 所给数据中未见对应修复。 |
| **P3** | [#164852：桌面侧边栏 Agent 卡片左右留白不一致](https://github.com/NousResearch/hermes-agent/issues/164852)。头像距离左边缘过近，属于视觉一致性问题。 | 所给数据中未见对应修复。 |

### 其他值得关注的稳定性修复

- **配置迁移可靠性：**[PR #164831](https://github.com/NousResearch/hermes-agent/pull/164831) 修复删除带注释区块中最后一个键时生成无效 YAML 的问题，涉及 `v56 → v57` 配置迁移场景。仍为 OPEN。
- **附件内存边界：**[PR #164847](https://github.com/NousResearch/hermes-agent/pull/164847) 拟在 Slack 文件流式下载期间执行媒体大小限制，避免完整响应先进入内存后才检查上限。仍为 OPEN。
- **测试隔离：**[PR #164840](https://github.com/NousResearch/hermes-agent/pull/164840) 清理共享 Python 进程中的 TLS 状态、假 SDK 模块和结果记录问题，以减少跨测试文件污染。仍为 OPEN。
- **脱敏准确性：**[PR #164841](https://github.com/NousResearch/hermes-agent/pull/164841) 修复短密钥子串误伤普通输出；[PR #164846](https://github.com/NousResearch/hermes-agent/pull/164846) 避免将 PostgreSQL 认证方式配置误判为秘密。两者均仍为 OPEN，核心是在敏感信息保护与可诊断性之间取得平衡。

**稳定性结论：**今日数据未显示明确的进程崩溃报告；风险主要表现为任务失败、后端路由不一致、配置损坏及资源占用问题。

## 5. 功能请求与路线图信号

今日没有独立的新功能 Issue；以下方向来自开放中的功能 PR，**仅代表候选工作，不构成下一版本承诺**。

| 候选功能 | 用户价值 | 当前信号 |
|---|---|---|
| [按 Profile 设置 Provider 显示名称 #164839](https://github.com/NousResearch/hermes-agent/pull/164839) | 通过 `display.provider_labels` 区分不同部署中的同名 Provider，改善多配置使用体验。 | OPEN，P2，已提出具体配置设计。 |
| [浏览器插件 WebSocket 范围化票据认证 #164842](https://github.com/NousResearch/hermes-agent/pull/164842) | 通过短时、限定用途的票据建立插件连接，为实时事件流提供认证路径。 | OPEN，是 Webapp 实时能力的基础工作。 |
| [浏览器端脱敏诊断日志 #164836](https://github.com/NousResearch/hermes-agent/pull/164836) | 为“发送诊断”补充客户端日志，降低浏览器端故障复现门槛。 | OPEN，方案包含日志缓冲与脱敏。 |
| [文件变化后自动刷新浏览器预览 #164835](https://github.com/NousResearch/hermes-agent/pull/164835) | 避免 Agent 修改文件后用户仍看到旧预览。 | OPEN，方案采用文件状态轮询和页面可见性感知。 |

**路线图判断：**多项可见 PR 指向 Webapp 与桌面端能力对齐，以及多 Profile、本地模型和浏览器插件的可用性提升；尚无证据表明它们已被纳入确定的发布计划。

## 6. 用户反馈摘要

**Issue 没有评论，因此以下提炼自报告正文，而非评论讨论。**

- **远程开发用户希望文件视图与 Git 操作指向同一机器。**SSH Profile 的路由分裂破坏了工作区的一致预期。来源：[Issue #164849](https://github.com/NousResearch/hermes-agent/issues/164849)。
- **本地模型用户需要兼容性失败后的有效降级，而非重复同一失败请求。**图片请求三次原样重试仍失败，暴露出错误分类与多模态回退不足。来源：[Issue #164826](https://github.com/NousResearch/hermes-agent/issues/164826)。
- **浏览器自动化用户依赖已有登录态。**即使默认浏览器受支持，发行版包装入口识别失败也会让真实 Profile 功能失效。来源：[Issue #164850](https://github.com/NousResearch/hermes-agent/issues/164850)。
- **长会话用户重视配置变更后的恢复连续性。**仅增加模型级设置便触发 Provider 名称错误，会阻断已有会话继续使用。来源：[Issue #164827](https://github.com/NousResearch/hermes-agent/issues/164827)。

现有反馈以故障报告为主，**没有足够的正向评价或满意度数据**，不能据此推断整体用户情绪。

## 7. 待处理积压与维护建议

本批 Issue 和展示的 PR 均在当日创建，**无法识别长期未响应积压**。以下是建议尽快跟进的当日队列：

1. **优先处理任务阻断和操作目标一致性。**关注图片请求失败 [#164826](https://github.com/NousResearch/hermes-agent/issues/164826)、SSH Git 路由 [#164849](https://github.com/NousResearch/hermes-agent/issues/164849) 和会话恢复失败 [#164827](https://github.com/NousResearch/hermes-agent/issues/164827)，补充负责人、复现验证及修复关联。
2. **协调重复修复。**核对 llama.cpp 认证发现相关的 [#164853](https://github.com/NousResearch/hermes-agent/pull/164853) 与 [#164843](https://github.com/NousResearch/hermes-agent/pull/164843)，统一覆盖场景与测试。
3. **优先验证迁移路径。**为 [#164831](https://github.com/NousResearch/hermes-agent/pull/164831) 增加带注释配置的迁移回归验证，避免升级过程生成不可解析配置。
4. **确认 CLOSED PR 的最终结论。**尤其是功能性变更 [#164832](https://github.com/NousResearch/hermes-agent/pull/164832) 与 [#164837](https://github.com/NousResearch/hermes-agent/pull/164837)，应核实是合并、替代还是放弃，再纳入交付统计。

**总体健康度：开发活跃，修复覆盖面较广；交付状态与社区响应证据仍不足。**下一阶段应重点观察上述阻断性问题是否获得修复，以及开放 PR 能否转化为经验证的主干交付。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-06**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**  
**统计范围：所提供的过去 24 小时 GitHub 更新数据**

## 1. 今日速览

过去 24 小时，PicoClaw 有 **1 条 Issue 新建并更新、0 条 PR 更新、0 个新版本发布**，可观测开发与讨论活跃度偏低。今日唯一新增需求是接入 **Meta 官方 WhatsApp Business Cloud API**，指向项目在企业消息渠道集成方面的能力缺口。该 Issue 尚无评论或点赞，也没有相关 PR 出现在本次数据中，因此目前只能视为早期需求信号。今日未见 Bug 报告或修复交付，但仅凭单日有限样本，无法判断项目整体稳定性或维护健康度。  
来源：[功能请求 #3487](https://github.com/sipeed/picoclaw/issues/3487) · [项目仓库](https://github.com/sipeed/picoclaw)

## 2. 项目进展

**今日未记录到 PR 更新，也未记录到 PR 合并或关闭。** 因此，无法确认有新增功能、修复或重构落地；本日可见进展主要是提出了一项渠道扩展需求，而非实现交付。

这不代表仓库没有代码提交，仅表示所提供的数据中没有 PR 层面的交付证据。  
参考：[项目 PR 列表](https://github.com/sipeed/picoclaw/pulls) · [新增需求 #3487](https://github.com/sipeed/picoclaw/issues/3487)

## 3. 社区热点

### 官方 WhatsApp Business Cloud API 接入
**[#3487 — [Feature] WhatsApp Business Cloud API (official Meta) channel](https://github.com/sipeed/picoclaw/issues/3487)**

- **状态：** Open
- **提出者：** LeonardoDiasRR
- **创建及更新：** 2026-12-06
- **互动：** 0 条评论、0 个 👍

这是今日唯一的社区议题，但尚未形成讨论热度。根据 Issue 摘要，PicoClaw 当前支持两条非官方 WhatsApp 接入路径：

| 现有路径 | 摘要中的说明 |
|---|---|
| `pkg/channels/whatsapp` | 通用 WebSocket bridge |
| `pkg/channels/whatsapp_native` | 基于 whatsmeow，通过个人号码扫码配对 |

提出者希望增加 Meta 官方 Business Cloud API 渠道。其背后的核心诉求是：**现有 WhatsApp 接入方式不能完全替代官方商业 API 路径**。这体现了从个人号码配对、桥接式使用向企业消息集成扩展的需求，但目前没有足够互动证明这一需求具有广泛共识。

## 4. Bug 与稳定性

**今日提供的数据中没有新增 Bug、崩溃或回归报告，也没有对应的 fix PR。**

唯一新增 Issue 属于功能请求，不宜将其归类为现有 WhatsApp 渠道故障。当前可确认的是官方 API 接入能力尚未覆盖，而不是已有渠道不可用。由于缺少测试、运行遥测和历史缺陷数据，不能据此得出“项目无稳定性问题”的结论。  
参考：[Issue #3487](https://github.com/sipeed/picoclaw/issues/3487) · [项目 Issues](https://github.com/sipeed/picoclaw/issues)

## 5. 功能请求与路线图信号

| 需求 | 用户价值 | 当前阶段 | 下一版本判断 |
|---|---|---|---|
| 新增官方 WhatsApp Business Cloud API 渠道 | 为需要 Meta 官方商业接口的使用场景提供接入选择，补充现有非官方路径 | 新建 Issue；暂无评论、维护者反馈或相关 PR 更新 | **暂无纳入下一版本的证据** |

这一请求是值得关注的企业渠道扩展信号，但还不是已确认的路线图承诺。若进入评估，建议维护者首先明确：目标使用场景、与现有两种渠道的并存关系，以及凭证配置、Webhook 和官方平台约束带来的实现边界。以上为评估建议，并非已经确定的开发计划。  
来源：[Issue #3487](https://github.com/sipeed/picoclaw/issues/3487)

## 6. 用户反馈摘要

今日 Issue **没有评论**，无法从评论区提炼多用户反馈；以下仅来自提出者的需求描述：

- **明确痛点：** 现有两条 WhatsApp 接入路径均未使用 Meta 官方 WhatsApp Business Cloud API。
- **使用场景信号：** 希望通过官方商业 API 接入 WhatsApp，而不只依赖个人号码扫码配对或通用桥接。
- **反馈边界：** 摘要未提供具体失败案例、故障日志或性能评价；不能将该需求解读为对现有渠道稳定性或整体体验的不满。

来源：[Issue #3487](https://github.com/sipeed/picoclaw/issues/3487)

## 7. 待处理积压

**本次数据不足以识别长期未响应的重要 Issue 或 PR。** 唯一列出的 Issue 当日创建，不能认定为积压。

建议后续跟进 [#3487](https://github.com/sipeed/picoclaw/issues/3487) 的需求分诊：确认是否支持官方 Cloud API、是否已有相关工作，以及是否需要贡献者补充使用场景和方案。当前没有足够证据将其标记为高优先级或维护响应异常。

---

**健康度结论：** 今日呈现“**低活跃、无可见 PR 交付、新增单一功能诉求**”的状态。官方 WhatsApp 商业渠道值得持续观察，但尚未形成实现动量；项目整体维护与稳定性趋势仍需结合更长时间窗口判断。  
参考：[项目仓库](https://github.com/sipeed/picoclaw) · [今日新增需求 #3487](https://github.com/sipeed/picoclaw/issues/3487)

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

# CoPaw 项目动态日报
**日期：2026-12-06｜统计范围：过去 24 小时**

> 本日报基于提供的 GitHub 数据整理。项目入口为 [agentscope-ai/CoPaw](https://github.com/agentscope-ai/CoPaw)，但唯一 Issue 的来源标注为 `agentscope-ai/QwenPaw`；以下保留该来源链接，不推断仓库更名或迁移关系。

## 1. 今日速览

过去 24 小时，CoPaw 有 **1 条新开且活跃的 Issue、0 条 PR 更新、0 个新版本发布**，可见开发与讨论活跃度偏低。今日反馈集中在定时任务的目标会话选择体验：下拉框仅显示 UUID，且聊天列表复制出的对话条目 `id` 与任务所需的 `session_id` 不一致。该需求目前保持开放，有 **1 条评论、0 个 👍**，尚不足以判断其是否具有广泛代表性。现有数据没有显示相关修复 PR 或交付成果，也不足以据此判断项目整体停滞或稳定性变化。  
来源：[项目仓库](https://github.com/agentscope-ai/CoPaw)｜[Issue #9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)

## 2. 项目进展

- **今日无可报告的 PR 合并或关闭。** 提供的数据中 PR 更新为 0，无法确认有功能实现、修复落地或代码审查推进。
- **新增一项明确的体验改进诉求。** [#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085) 指出了定时任务配置与聊天列表之间的会话标识差异，为后续排查前后端字段映射、完善会话选择交互提供了具体入口；当前仍处于需求反馈阶段，不能计为已交付改进。

入口：[CoPaw PR 列表](https://github.com/agentscope-ai/CoPaw/pulls)

## 3. 社区热点

### [#9085：定时任务目标会话下拉显示名称，并支持查看、复制真正的会话 ID](https://github.com/agentscope-ai/QwenPaw/issues/9085)

| 状态 | 作者 | 创建 / 更新日期 | 评论 | 👍 |
|---|---|---|---:|---:|
| OPEN · enhancement | ZidongY | 2026-12-06 | 1 | 0 |

这是本次数据中唯一的讨论条目，因此也是今日评论最多的议题，但**不宜将其解读为高热度社区共识**。

其背后的诉求有两层：
- **可识别性：** 用户希望用对话名称而非裸 UUID 识别定时任务的投递目标。
- **标识一致性：** 用户需要明确区分对话条目 `id` 与 `session_id`，避免从聊天列表复制出的标识无法直接用于任务配置。

这反映出个人 AI 助手从“聊天”走向“定时执行”时，跨页面对象识别与配置衔接仍有体验摩擦。

## 4. Bug 与稳定性

**今日未提供崩溃、数据丢失、服务不可用或明确回归问题的报告。** 唯一 Issue 被标记为功能增强，但包含值得排查的配置易错点。

| 风险级别（分析判断） | 问题 | 当前影响与边界 | Fix PR |
|---|---|---|---|
| 中低：配置易用性风险 | 目标会话下拉仅展示 UUID；聊天列表复制的 `id` 并非所需的 `session_id` | 增加选择目标会话和获取正确标识的成本，存在配置错误风险；未报告已发生误投递或任务执行失败 | 提供的数据中未见 |

来源：[#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)

维护者可优先确认这属于界面文案与字段语义问题，还是存在实际的会话解析或任务投递缺陷；目前没有证据支持将其定性为后端故障。

## 5. 功能请求与路线图信号

[#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085) 提出了三个具体需求：

1. **目标会话下拉展示对话名称**，降低会话识别成本。
2. **对话本身支持查看真正的 `session_id`**，便于配置与排查。
3. **支持复制 `session_id`**，使聊天页提供的信息能直接用于定时任务。

提交者勾选了 **Core / Backend 与 Console** 两类影响组件，但这不等于已确认必须同时修改两端。

**下一版本判断：暂无依据确认会纳入。** 当前未见关联 PR、实现方案或排期信息。该需求较具体，但开发范围仍取决于会话名称与标识是否已由现有接口完整提供。

## 6. 用户反馈摘要

根据 [#9085 正文](https://github.com/agentscope-ai/QwenPaw/issues/9085)，可提炼出以下使用场景与痛点：

- **使用场景：** 编辑定时任务，并选择已有对话作为目标会话。
- **识别困难：** UUID 缺乏业务语义，用户难以判断每个选项对应哪条对话。
- **操作预期落差：** 聊天列表已有“复制对话 ID”入口，但得到的值不是任务所需的 `session_id`，导致看似可复用的操作不能直接完成配置。
- **期望改善：** 以对话名称辅助选择，同时保留真实标识的查看和复制能力。

**数据限制：** 虽然该 Issue 有 1 条评论，但未提供评论正文，因此无法提炼评论中的新增反馈、维护者回应或满意度变化；以上仅依据 Issue 正文。

## 7. 待处理积压

- **无法识别长期未响应的重要积压。** 本次仅提供当天创建的 1 条 Issue，无历史等待时长、维护者响应记录或存量 PR 数据，不应将其列为长期积压。
- **当前可跟进事项：** 对 [#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085) 明确 `id` 与 `session_id` 的语义，确认现有复制入口是否需要调整文案，并评估会话名称展示及正确标识复制的实现范围。

**健康度结论：** 今日可见活动量较低，新增反馈具体、可行动，集中于定时任务配置的可用性；没有观察到严重稳定性警报，也没有可验证的交付进展。项目整体响应效率与积压健康度仍需结合更长时间窗口判断。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-06｜统计窗口：过去 24 小时**

## 1. 今日速览
今日记录到 **1 条 PR 更新、0 条 Issue 更新，无新版本发布**，项目可见活跃度较低。唯一更新是针对 Windows 更新流程测试的稳定性修复，重点缓解文件共享冲突导致的瞬时失败。该 PR 仍处于待合并状态，今日没有已合并或已关闭的 PR，尚无可确认落地的功能或修复。从本次数据看，维护工作聚焦测试可靠性，但不足以据此判断项目长期健康度或社区需求强弱。  
来源：[项目仓库](https://github.com/zeroclaw-labs/zeroclaw) · [PR #13099](https://github.com/zeroclaw-labs/zeroclaw/pull/13099)

## 2. 项目进展
### Windows 更新流程测试容错改进，尚待合并
[PR #13099 — `[cli] test(update): retry transient Windows sharing violations`](https://github.com/zeroclaw-labs/zeroclaw/pull/13099)  
**作者：** NginxL｜**状态：** OPEN｜**目标分支：** `master`

- **修改内容：** 两个 Windows update-runtime 测试针对 `ERROR_SHARING_VIOLATION`（系统错误码 32）增加有界重试，重试窗口为 **5 秒**。
- **覆盖位置：** 测试准备阶段的重命名操作，以及测试中的 `rollback_binary` 调用。
- **解决目标：** 缓解新启动的可执行文件短暂占用文件时引发的测试失败。
- **进展评估：** 属于测试可靠性改进，不是新增用户功能。由于尚未合并，其收益目前仍停留在候选修复阶段；现有摘要也不能证明生产更新逻辑发生变化。

**今日无已合并或已关闭的重要 PR，暂无可确认的落地主线增量。**

## 3. 社区热点
今日唯一可见的讨论对象是 [PR #13099](https://github.com/zeroclaw-labs/zeroclaw/pull/13099)，主题为 **Windows 平台测试对短暂文件占用的容忍度**。

- **互动数据：** 👍 0；评论数字段为 `undefined`，无法确认实际评论数量，也无法进行讨论热度排名。
- **背后诉求：** 从补丁内容看，贡献者希望减少环境时序造成的偶发测试失败，提高 Windows 更新流程测试结果的可信度。
- **热度判断：** 目前仅能认定为当日维护焦点，不能认定为社区广泛关注的问题。

## 4. Bug 与稳定性

| 严重程度 | 问题与影响范围 | 修复状态 |
|---|---|---|
| 低：测试稳定性 | Windows update-runtime 测试中的重命名或 `rollback_binary` 操作可能遭遇短暂共享冲突，导致测试失败。现有数据未显示生产崩溃、数据丢失或用户侧更新失败。 | 已有候选修复 [PR #13099](https://github.com/zeroclaw-labs/zeroclaw/pull/13099)，尚未合并；针对错误码 32 增加最长 5 秒的重试窗口。 |

今日没有新增或活跃的 Bug Issue；这表示本次窗口内**没有记录到相关报告**，不代表项目不存在其他已知问题。  
来源：[Issues](https://github.com/zeroclaw-labs/zeroclaw/issues)

## 5. 功能请求与路线图信号
今日未记录到新功能请求。唯一 PR 释放的信号是：维护关注点包含 **Windows 平台测试可靠性与更新流程验证**，而非功能扩展。

[PR #13099](https://github.com/zeroclaw-labs/zeroclaw/pull/13099) 若获合并，将改善后续开发中的测试稳定性；但目前没有版本归属、发布时间或维护者承诺，不能判断其是否进入下一版本。

## 6. 用户反馈摘要
今日没有 Issue 更新，也未提供 Issue 评论正文，**无法提炼真实用户的使用场景、满意度或不满点**。

[PR #13099](https://github.com/zeroclaw-labs/zeroclaw/pull/13099) 反映的是贡献者发现的测试可靠性问题，不应直接视为终端用户反馈。当前数据不足以判断该问题在真实使用环境中的发生频率。

## 7. 待处理积压
本次数据仅覆盖过去 24 小时，无法识别长期未响应的重要 Issue 或 PR。

- **当前待处理：** [PR #13099](https://github.com/zeroclaw-labs/zeroclaw/pull/13099) 于今日创建并更新，属于新提交，**不构成长时间积压**。
- **建议审查重点：** 确认重试仅针对错误码 32、超过 5 秒后仍明确报错，并验证该处理不会掩盖持续性文件占用问题。现有数据未提供完整差异或 CI 结果，需在审查中核实。

---

**健康度小结：** 今日呈现“低活跃、维护型更新、尚无落地增量”的状态。Windows 测试稳定性得到针对性关注是积极信号，但受限于单日数据、缺失的评论数量及 CI 信息，暂不能对整体维护效率与项目健康趋势作出更强判断。  
来源：[PR #13099](https://github.com/zeroclaw-labs/zeroclaw/pull/13099)

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*