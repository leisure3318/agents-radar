# OpenClaw 生态日报 2026-12-29

> Issues: 30 | PRs: 73 | 覆盖项目: 13 个 | 生成时间: 2026-12-29 04:06 UTC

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
**日期：2026-12-29｜统计窗口：过去 24 小时｜[项目仓库](https://github.com/openclaw/openclaw)**

> **数据口径**：本报基于所提供的 GitHub 快照。PR 仅展示 73 条更新中的 30 条，且评论数均为 `undefined`，无法核实讨论排名；Release 说明存在截断；未提供 Issue 评论正文。下文严格区分“已关闭”“待合并”和“已发布”，不将修复提案视为已上线。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **30 条 Issue 更新**（24 条新开或活跃、6 条关闭）及 **73 条 PR 更新**（60 条待合并、13 条合并或关闭），开发与问题分诊活跃。今日技术重点集中在 **Gateway 状态恢复、消息与草稿保全、跨端会话一致性，以及权限与资源边界**，而非单纯扩展功能。发布数据列出 4 个版本，形成稳定版、Beta 与 Gateway extended-stable 并行维护的格局，但现有摘要不足以核实完整变更清单。整体看，项目响应积极、修复供给充足；不过，多项 P1 提案仍在等待作者或维护者处理，**审查与回归验证是当前更值得关注的健康度指标**。  
来源：[仓库](https://github.com/openclaw/openclaw) · [数据完整性 PR #235020](https://github.com/openclaw/openclaw/pull/235020) · [安全 PR #234982](https://github.com/openclaw/openclaw/pull/234982)

## 2. 版本发布

### v2026.12.24-beta.3：共享 Gateway 的账户会话隔离
- 可确认的更新：共享 Gateway 重连时清理上一账户保存的聊天；“New Session”仅展示当前账户自己的近期会话。
- 价值：减少多人共用 Gateway 时的会话混淆与跨账户展示风险。
- 升级验证重点：账户切换、重连后的历史列表与新建会话入口。其余 Highlights 已截断，无法确认完整变更及是否存在破坏性调整。

[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.3)

### v2026.12.24-beta.2：中断恢复与长对话韧性
- 设备聊天保留未保存文件，以便在 Gateway 停止或更新打断命令后恢复。
- 长对话可从摘要失败中恢复，避免每条后续消息都重复触发同一失败。
- 升级验证重点：中断后的文件恢复及长会话继续交互。摘要中的命令提示已截断，不据此给出具体迁移命令。

[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.2)

### v2026.12.22：较大规模稳定版更新
- 发布说明列出 **292 次提交、259 个 PR、82 位贡献者**，体现较广的协作规模。
- 提供的正文未包含具体变更条目，不能据此列举功能、兼容性变化或迁移步骤。
- 升级时建议重点验证配置错误退出行为；今日已有用户报告从 2026.12.21 升级后出现循环重启问题。

[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.22) · [相关回归 #235253](https://github.com/openclaw/openclaw/issues/235253)

### v2026.11.35：Gateway extended-stable 分支
- 定位为当前近似 LTS 的 **Gateway-only** 版本。
- 基于 2026 年 11 月底代码，回补关键安全、可靠性、性能修复，以及新模型支持等功能。
- 选型注意：其支持范围是 Gateway，不能直接理解为所有客户端与扩展组件的完整 LTS 承诺；具体覆盖内容仍需查阅完整发布说明。

[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.11.35)

**迁移结论**：现有 Release 摘要没有明确列出破坏性变更，但“未列出”不等于“不存在”。生产升级前应检查完整说明，并验证账户隔离、恢复流程、CLI 自动化和配置错误处理。

## 3. 项目进展

### 可确认的关闭进展

| 条目 | 推进内容 | 状态与判断 |
|---|---|---|
| [PR #234710](https://github.com/openclaw/openclaw/pull/234710) / [Issue #234547](https://github.com/openclaw/openclaw/issues/234547) | 修正 iOS 返回 Claude CLI 会话时进度说明重复展示 | PR、Issue 均已关闭；**未提供合并标记，不能确认已进入主线或发布版** |
| [Issue #235217](https://github.com/openclaw/openclaw/issues/235217) | Claude CLI runtime 下 computer 坐标操作失败 | Issue 已关闭，缺少关闭原因与对应修复记录 |
| [Issue #235200](https://github.com/openclaw/openclaw/issues/235200) | 隐藏子代理审计记录丢失父执行关联 | Issue 已关闭；涉及多代理执行链的可追踪性，修复落地情况待核实 |
| [Issue #235181](https://github.com/openclaw/openclaw/issues/235181) | hooks 命令遇到异常 Gateway 响应时暴露原始 TypeError | Issue 已关闭，但仍带 `linked-pr-open` 标签，不能直接视为已发布修复 |
| [Issue #235239](https://github.com/openclaw/openclaw/issues/235239) | Git wrapper 集成测试未执行到部分克隆断言 | Issue 已关闭；测试覆盖修复是否合并仍待确认 |
| [Issue #235035](https://github.com/openclaw/openclaw/issues/235035) | 只读代理每条消息重复输出约 11 次迁移警告，并建议增加写权限 | Issue 已关闭；有助于降低日志噪声及权限配置误导，具体处理结果未提供 |

**进展评估**：今日有明确的问题关闭与修复推进，但受 PR 明细缺失影响，无法完整复盘全部 13 条“合并或关闭”记录。当前可见成果更偏向**稳定性、诊断体验与测试维护**，尚不足以认定有大型新功能正式落地。

## 4. 社区热点

### 讨论量最高：角色配置“明明存在，却显示为 0”
[Issue #234951](https://github.com/openclaw/openclaw/issues/234951) 有 **4 条评论**，为所给 Issue 中最多。直接访问或刷新 `/settings/roles` 后，界面显示没有角色，背后诉求是：**权限管理页面必须准确反映配置状态**。目前证据指向展示或加载问题，不能据此推断实际授权已失效。

### 第二梯队：诊断、工具重连与自动化交付
以下 Issue 均有 **2 条评论**：
- [#235259](https://github.com/openclaw/openclaw/issues/235259)：模型服务不可达，但日志既不说明地址，也不说明原因；已出现 [修复 PR #235279](https://github.com/openclaw/openclaw/pull/235279)。
- [#235063](https://github.com/openclaw/openclaw/issues/235063)：MCP 服务重启后首个工具调用沿用旧 session ID，导致 404。
- [#235005](https://github.com/openclaw/openclaw/issues/235005)：定时任务能生成报告，却无法通过 Telegram 交付沙箱附件。

这些问题共同反映：用户需要的不只是“模型能执行”，而是**执行失败可定位、连接中断可恢复、产物最终可送达**。

### PR 关注点：风险等级比“热度”更有参考价值
PR 评论数缺失，不能判断谁讨论最多；从标签看，值得优先关注的是 [SQLite 锁保护 #235020](https://github.com/openclaw/openclaw/pull/235020)、[入站语音资源限制 #234961](https://github.com/openclaw/openclaw/pull/234961) 与 [Gateway 认证目标绑定 #234982](https://github.com/openclaw/openclaw/pull/234982)。所给条目的 👍 均为 0，不宜用反应数推断需求强弱。

## 5. Bug 与稳定性

以下优先级兼顾原有 P1/P2 标签与潜在影响；**“已有 PR”仅表示存在修复提案**。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **P1：消息丢失** | [#235220](https://github.com/openclaw/openclaw/issues/235220)：视频生成成功后，Slack 大文件上传进入死信流程，未唤醒请求会话；报告者称一周丢失 7 次完成通知。报告环境为 2026.12.17，不应直接外推为最新版本已复现 | 未展示；等待维护者 |
| **P1：数据完整性风险** | [PR #235020](https://github.com/openclaw/openclaw/pull/235020) 指出，Gateway 进程内按路径检查或读取 SQLite 文件，可能释放进程持有的 POSIX 文件锁 | PR 开放，XL，等待作者；这是 PR 披露的问题，不等于已确认发生数据库损坏 |
| **P1：安全与可用性** | [PR #234961](https://github.com/openclaw/openclaw/pull/234961)：入站语音未充分受并发预算约束，可能无界分配实时流资源 | PR 开放，等待作者 |
| **P1：连接信任边界** | [PR #234982](https://github.com/openclaw/openclaw/pull/234982)：`nativeControlAuth` 片段可静默替换活动 Gateway URL，绕过相关确认流程 | PR 开放，等待作者 |
| **P2：循环重启回归** | [#235253](https://github.com/openclaw/openclaw/issues/235253)：升级至 2026.12.22 后，无效配置不再以预期的 78 退出，而是反复启动 | 未展示；等待维护者及产品决策 |
| **P2：本地消息/草稿丢失** | [#235272](https://github.com/openclaw/openclaw/issues/235272)：离线排队消息在浏览器关闭后消失；[#235218](https://github.com/openclaw/openclaw/issues/235218)：Workboard 未发送笔记在重连后丢失 | 均标注存在开放关联 PR，但编号未提供；前者还需产品与安全审查 |
| **P2：会话阻塞或首轮丢失** | [#235274](https://github.com/openclaw/openclaw/issues/235274)：队列停止后 CLI 消息无法重新启动处理；[#235221](https://github.com/openclaw/openclaw/issues/235221)：Claude CLI 启动时 MCP 连接失败导致首轮结束 | 未展示；后者等待维护者及产品决策 |
| **P2：工具与附件链路** | [#235063](https://github.com/openclaw/openclaw/issues/235063)：MCP 旧会话 ID；[#235005](https://github.com/openclaw/openclaw/issues/235005)：Telegram 无法发送沙箱报告附件 | 未展示 |
| **P2：卸载残留** | [#235244](https://github.com/openclaw/openclaw/issues/235244)：强制重装后卸载仍留下约 60 MB 副本 | [PR #235255](https://github.com/openclaw/openclaw/pull/235255) 开放，待补证据 |
| **P2：重连与流式 UI 一致性** | [#235252](https://github.com/openclaw/openclaw/issues/235252)：聊天标题不更新；[#235214](https://github.com/openclaw/openclaw/issues/235214)：工具启动时文本重复、选区丢失 | 分别有 [#235269](https://github.com/openclaw/openclaw/pull/235269)、[#235223](https://github.com/openclaw/openclaw/pull/235223)，均开放、等待作者 |

**稳定性判断**：风险主要集中在“断线—恢复—继续执行—交付”这一整条状态链路。修复时需要联合验证消息去重、持久化、权限复核和完成通知，而非只消除单个界面症状。

## 6. 功能请求与路线图信号

| 方向 | 需求与进展 | 纳入后续版本的信号 |
|---|---|---|
| 单轮 Full access | [#235262](https://github.com/openclaw/openclaw/issues/235262) 希望对已验证所有者的单次交互自动启用 Full access，而不改变会话 | 尚需产品与安全审查，未展示对应 PR，近期落地不确定 |
| 原始语音理解 | [PR #234859](https://github.com/openclaw/openclaw/pull/234859) 拟向回复模型传递原始 Ogg 语音，保留语气、停顿与背景声 | 已有实现提案，但标记 `needs proof`，不能承诺下一版 |
| 模型切换与 runtime 解耦 | [PR #235266](https://github.com/openclaw/openclaw/pull/235266) 让同提供商模型切换时重新解析 runtime，同时保留显式固定设置 | 已进入修复流程，但存在兼容性与会话状态风险，等待作者 |
| 多代理协作不中断当前步骤 | [PR #235286](https://github.com/openclaw/openclaw/pull/235286) 调整跨会话 `steer` 消息处理，避免跳过已安排的工具调用 | 表明团队在强化多代理执行顺序与协作可靠性 |
| 模型能力适配 | [PR #235267](https://github.com/openclaw/openclaw/pull/235267) 修正 MiniMax M3.1 Flash 输出预算 | 改动目标明确，是值得关注的近期兼容性候选 |
| 模板化引导与插件安装体验 | [#235283](https://github.com/openclaw/openclaw/pull/235283)、[#235282](https://github.com/openclaw/openclaw/pull/235282)、[#235284](https://github.com/openclaw/openclaw/pull/235284) 分别整理模板设置、安装确认和默认值说明 | 多个小型提案方向一致，显示降低首次配置门槛是持续投入点 |

## 7. 用户反馈摘要

> 未提供评论正文，以下提炼自 Issue 作者的问题描述，不代表对评论区共识的判断。

- **“完成执行”不等于“完成任务”。** Telegram 定时报表与 Slack 视频生成场景都暴露了最后一公里交付问题；用户真正需要的是附件到达、失败告知与可恢复的重试。  
  [#235005](https://github.com/openclaw/openclaw/issues/235005) · [#235220](https://github.com/openclaw/openclaw/issues/235220)

- **用户希望断线恢复是无感的，而不是重新输入。** 离线消息、卡片笔记和 Claude CLI 首轮输入的丢失，都会损害对助手长期驻留能力的信任。  
  [#235272](https://github.com/openclaw/openclaw/issues/235272) · [#235218](https://github.com/openclaw/openclaw/issues/235218) · [#235221](https://github.com/openclaw/openclaw/issues/235221)

- **移动端与跨设备使用已是重要场景。** 慢网络返回应用、其他设备重命名聊天、恢复运行中会话等操作，持续暴露状态同步与渲染问题。  
  [#235235](https://github.com/openclaw/openclaw/issues/235235) · [#235252](https://github.com/openclaw/openclaw/issues/235252) · [#234547](https://github.com/openclaw/openclaw/issues/234547)

- **运维用户需要可直接执行、且不会误导的诊断建议。** 日志缺少目标地址、Doctor 建议遗漏 `--profile`、节点安装提示错误配置路径，都会增加排障成本。  
  [#235259](https://github.com/openclaw/openclaw/issues/235259) · [#235229](https://github.com/openclaw/openclaw/issues/235229) · [#235270](https://github.com/openclaw/openclaw/issues/235270)

现有样本以故障反馈为主，**不足以评估整体满意度，也没有足够依据提炼明确的正向口碑**。

## 8. 待处理积压

本次条目均创建于 12 月 28—29 日，且缺少最后维护者响应时间，**无法识别真正“长期无人响应”的积压**。更适合列出高风险待决队列：

1. **优先解除三项 P1 审查阻塞**：SQLite 锁保护、入站语音资源限制、Gateway 认证目标绑定均等待作者。建议明确最小修复范围、复现证据及回归测试要求。  
   [#235020](https://github.com/openclaw/openclaw/pull/235020) · [#234961](https://github.com/openclaw/openclaw/pull/234961) · [#234982](https://github.com/openclaw/openclaw/pull/234982)

2. **尽快确认消息丢失与重启循环问题的负责人及适用版本**：前者影响任务交付，后者影响升级可运维性。  
   [#235220](https://github.com/openclaw/openclaw/issues/235220) · [#235253](https://github.com/openclaw/openclaw/issues/235253)

3. **明确断线草稿的产品与安全边界**：离线消息持久化应同时考虑共享设备、账户切换、自动重发与权限变化，而非简单保存到浏览器。  
   [#235272](https://github.com/openclaw/openclaw/issues/235272)

4. **推动已标记可供维护者审查的提案进入下一步**：包括重置或解绑后终止远程后台命令，以及 Knowledge 工具定义可见性调整。  
   [#234950](https://github.com/openclaw/openclaw/pull/234950) · [#234894](https://github.com/openclaw/openclaw/pull/234894)

**结语**：OpenClaw 当前表现为“高活跃、修复密集、审查承压”。接下来最有价值的进展，不只是新增多少 PR，而是能否将高风险修复可靠合并、发布，并形成覆盖断线恢复、跨端同步和任务交付的端到端回归验证。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2026-12-29｜统计窗口：所提供的过去 24 小时快照**

> **口径说明**：以下比较基于提供材料，未在线核验。Issue、PR 数均为窗口内更新数，不是新增量或仓库总积压；`CLOSED` 不等于已合并，开放 PR 不等于已交付。不同项目的明细覆盖率不同，因此活跃度可以比较，交付效率与社区规模不宜直接排名。

## 1. 生态全景

本次覆盖的 **13 个项目合计记录 100 条 Issue、213 条 PR 更新，以及 5 条 Release 记录**，活动主要集中在 OpenClaw、Hermes Agent、NanoBot、ZeroClaw 和 LobsterAI。可见工作的共同重心，已从增加工具入口转向保障长期运行中的**状态一致性、数据完整性、权限隔离和任务最终交付**。功能扩展仍在继续，但更多围绕多设备接入、插件执行控制、历史检索和专业办公场景展开。整体呈现“贡献活跃、修复密集、交付验证不足”的态势：当前更值得观察的是高风险修复能否完成评审、发布与回归，而非单纯比较 PR 数量。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 健康度评估与主要观察点 |
|---|---:|---:|---|---|
| **OpenClaw** | 30 | **73** | 4 条：稳定版、2 个 Beta、Gateway extended-stable | 本组 PR 活动最多；维护面广，重点关注 P1 审查、升级回归与恢复链路 |
| **Hermes Agent** | **50** | 50 | 1 个 Canary | 问题发现与修复提案密集；49 条 PR 待合并，安全与持久化修复待形成交付闭环 |
| **NanoBot** | 11 | 32 | 无 | 集中巩固记忆、调度和交互质量；25 条 PR 属“合并或关闭”，实际合入待核实 |
| **ZeroClaw** | 1 | 24 | 无 | 全部 PR 开放；迁移、消息投递与沙箱修复集中，安全扫描告警需闭环 |
| **LobsterAI** | 0 | 19 | 无 | 18 条 PR 已关闭，功能与修复并行；部分测试依据较具体，合并与发布归属不明 |
| **CoPaw** | 6 | 7 | 无 | 沙箱、模型兼容和会话恢复响应积极；6 条 PR 待合并 |
| **NanoClaw** | 1 | 7 | 无 | 全部 PR 开放；Hook 扩展与自动化维护并行，暂无确认交付 |
| **PicoClaw** | 0 | 1 | 无 | 聚焦多智能体历史归属修复；样本不足以判断长期维护效率 |
| **Moltis** | 1 | 0 | 无 | 新增优雅关闭需求，尚未观察到实现推进 |
| NullClaw | 0 | 0 | 无记录 | 窗口内无活动，不能推断停滞 |
| IronClaw | 0 | 0 | 无记录 | 同上 |
| TinyClaw / TinyAGI | 0 | 0 | 无记录 | 同上 |
| ZeptoClaw | 0 | 0 | 无记录 | 同上 |
| **合计** | **100** | **213** | **5 条** | 数量反映活动强度，不代表完成量 |

**集中度：**OpenClaw、Hermes Agent、NanoBot 三者贡献了本窗口约 **73% 的 PR 更新**。但不能用“关闭数÷更新数”计算合并率或处理效率，因为这些记录并非同一批创建、处理的事项。

**仓库标识风险：**NanoClaw 的项目地址与条目链接分别使用 `qwibitai`、`nanocoai`；CoPaw 条目指向 `QwenPaw`。开展自动化跟踪前，应先核验是否存在迁移或更名关系。

## 3. OpenClaw 在生态中的定位

### 核心判断：本次样本中，OpenClaw 最突出的是广泛的运行与维护覆盖面

| 比较维度 | OpenClaw 的表现 | 与同类的区别 |
|---|---|---|
| **活动强度** | 73 条 PR 更新，本组最高 | 高于 Hermes 的 50 条、NanoBot 的 32 条；体现贡献与审查活动，不等于交付领先 |
| **维护范围** | Gateway、CLI、移动端、浏览器、消息渠道、多代理共同推进 | 本窗口暴露出的组件联动更多，端到端回归压力也更大 |
| **发布渠道** | 稳定版、Beta、Gateway extended-stable 并行 | 相比多数项目本窗口无发布，展现出更细分的发布渠道；extended-stable 仅覆盖 Gateway |
| **技术主线** | 恢复、持久化、跨端会话、认证目标绑定、消息交付 | 比 NanoClaw 的 Hook 扩展、LobsterAI 的办公工作台更偏运行平台可靠性 |
| **主要瓶颈** | 多项 P1 提案等待作者或审查 | 贡献供给较充足，关键在于风险修复的评审、验证和发布 |

**相对优势：**
- 使用场景覆盖较广，能够同时承接长期驻留、远程操作、跨设备会话和多渠道交付需求。
- 多渠道发布与 Gateway extended-stable，为不同风险偏好的部署提供了选择。
- 已形成较具体的问题定位与修复队列，而不只是概念性需求。

**需要付出的代价：**
- 组件越多，账户隔离、消息去重、重连恢复和升级兼容越容易出现组合问题。
- “执行成功但通知丢失”等问题表明，运行平台的可信度仍取决于端到端保障，而非单个模块可用。

**社区规模边界：**OpenClaw 稳定版说明列出 **82 位贡献者、259 个 PR、292 次提交**，可以支持其具备较广协作基础的判断；但这些是版本级数据，不能与其他项目的单日更新数直接比较。缺少统一的活跃贡献者、下载量及用户数据，无法据此认定其社区规模最大。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与技术含义 |
|---|---|---|
| **任务全生命周期可靠性** | OpenClaw、NanoBot、Hermes、LobsterAI、Moltis | 断线后继续执行、取消不被旧状态覆盖、退出不重复执行、长任务不被误取消、关闭前排空工作 |
| **身份与上下文隔离** | OpenClaw、NanoBot、Hermes、PicoClaw | 当前账户只见自身会话；每轮绑定正确发送者；Profile 凭据隔离；历史读取遵循所属智能体 |
| **执行到交付的闭环** | OpenClaw、ZeroClaw、LobsterAI | 附件与通知真正送达，后台任务不因通道超时中断；执行状态与投递状态需要分开表达 |
| **持久化与异常容错** | OpenClaw、NanoBot、Hermes、ZeroClaw、LobsterAI | SQLite 锁、压缩并发、畸形记录容错、记忆恢复解析、原文件备份与预览保留 |
| **安全边界与资源约束** | OpenClaw、NanoBot、Hermes、CoPaw、ZeroClaw | 语音与下载资源上限、密钥目标绑定、沙箱策略生效、构建与依赖链加固 |
| **模型能力与接口兼容** | NanoBot、Hermes、CoPaw、OpenClaw | 兼容历史工具调用格式、本地多模态、音频能力声明、模型切换后的 runtime 解析 |
| **插件化与执行可控性** | NanoClaw、LobsterAI、Hermes、CoPaw | Hook 拦截、运行时插件发现、插件目录更新、官方插件包与审批回调接入 |
| **上下文与成本治理** | CoPaw、Hermes、ZeroClaw | 减少重复 schema、浏览器增量快照、跨会话检索、缓存覆盖与 reasoning tokens 可观测性 |

其中最明显的共识是：**“配置已保存”“任务已完成”“工具可用”等状态，必须与真实运行行为一致。**

## 5. 差异化定位分析

以下是根据本窗口工作内容形成的定位判断，不替代完整产品或架构评测。

| 项目 | 功能侧重 | 更相关的目标场景 | 可观察的架构重点 |
|---|---|---|---|
| **OpenClaw** | 多端、多渠道、长期运行助手 | 需要跨设备使用与自主任务执行的用户、部署团队 | Gateway 中心化连接与状态协调，覆盖 CLI、客户端和多代理 |
| **NanoBot** | 记忆、调度和日常交互质量 | 本地模型用户、周期自动化、共享聊天助手 | 请求上下文、记忆压缩、调度状态与多种界面之间的一致性 |
| **Hermes Agent** | 多 Profile、远程部署、CLI/桌面及插件 | 多模型、多配置、远程开发与工具集成用户 | Profile 运行域、凭据解析、远程 Gateway、插件及持久化恢复 |
| **LobsterAI** | 办公产物、桌面自动化和移动审批 | 文档办公、长任务委托、手机远程控制 | DSH 插件化工作台、运行时能力发现、专业阅读与预览模块 |
| **NanoClaw** | 插件对执行过程的干预 | 希望定制 Agent 行为的插件开发者 | 配置读取与 Hook 执行分层，进一步接入 Claude Agent |
| **CoPaw** | 沙箱执行、模型配置和控制台管理 | 关注执行隔离及可视化管理的开发者 | Landlock 沙箱、模型能力约束、会话配置恢复与资源管理 |
| **ZeroClaw** | 配置演进、消息通道和历史检索 | 依赖 IM 自动化、需迁移现有配置的部署者 | V2→V3 配置语义、沙箱调用、跨会话索引与用量展示 |
| **PicoClaw** | 多智能体连续对话 | 使用独立智能体工作区的场景 | 会话所属者与历史、压缩路径的统一 |
| **Moltis** | 网关生命周期管理 | Docker、systemd 长驻部署 | 停止接单、排空任务与持久化收尾的关闭语义 |

NullClaw、IronClaw、TinyClaw、ZeptoClaw 本窗口没有足够信息，**不宜仅凭项目名称推断功能定位或架构优势**。

## 6. 社区热度与成熟度

### 活跃度与阶段应分开看

- **高活动、质量巩固为主：OpenClaw、NanoBot。**  
  主要在处理长期运行后的可靠性与交互边界；OpenClaw 同时承担较广的发布维护。
- **高活动、集中发现与修复提案阶段：Hermes、ZeroClaw。**  
  待审工作突出。ZeroClaw 已展示的 20 条 PR 中有 17 条修复，迁移维护特征尤其明显。
- **功能扩展与质量巩固并行：LobsterAI、CoPaw。**  
  前者扩展插件化办公工作流，后者推进控制台与插件能力，同时修补执行和安全边界。
- **定向扩展或局部维护：NanoClaw、PicoClaw、Moltis。**  
  分别聚焦 Hook、上下文归属、优雅关闭；数据不足以给出整体成熟度排名。
- **窗口内静默：其余四个项目。**  
  单日无活动既不证明稳定，也不证明停止维护。

### 热度不等于风险或成熟度

可见 Issue 中，NanoBot 本地模型兼容问题有 **7 条评论**，OpenClaw 角色设置问题有 **4 条**，Hermes 工具发现触发 OAuth 刷新问题有 **3 条**。这些只代表各自所展示样本中的互动，不能构成生态统一热度榜。

更适合技术决策的成熟度指标是：

1. 高影响问题从复现到发布的周期；
2. 升级及断线恢复回归覆盖；
3. 修复版本与受影响范围是否清晰；
4. 失败、重试和副作用是否可追踪。

当前材料不足以据此进行可靠的总体排名。

## 7. 值得关注的趋势信号

### ① 智能体的可靠性，越来越像工作流系统问题
取消竞态、重复执行、断线恢复、关闭排空在多个项目同时出现。  
**开发参考：**将任务状态持久化，明确恢复语义，为有副作用的操作设计幂等与去重机制，而不是仅依赖对话历史恢复。

### ② “完成任务”正在被重新定义为“结果已交付”
OpenClaw 和 ZeroClaw 都出现执行成功但用户未收到结果的场景。  
**开发参考：**分别记录执行、产物生成、投递和确认状态；投递失败应可见、可重试、可追踪。

### ③ 身份、配置与数据归属成为基础安全模型
账户、发送者、Profile、智能体工作区的串用，是不同层面上的同类问题。  
**开发参考：**在请求、会话、凭据、工具授权及存储记录间保持明确的身份绑定，并覆盖切换与重连测试。

### ④ 插件正从“增加工具”走向“控制执行”
NanoClaw 的 Hook、LobsterAI 的运行时插件发现，以及审批回调 SDK 诉求，表明扩展点正在深入执行链路。  
**开发参考：**插件接口需要同时定义权限、超时、失败行为、拦截语义与审计，不能只定义调用格式。

### ⑤ 模型兼容需要能力协商，而不只是 API 地址兼容
工具调用格式、音频支持、视觉投影器和 runtime 切换均暴露了这一点。  
**开发参考：**建立模型能力矩阵和兼容测试，避免把“连接测试通过”等同于完整工作流可用。

### ⑥ 发布透明度正在成为采用门槛
大量修复已有 PR，却缺少明确合并与版本归属。  
**开发参考：**为安全和稳定性问题提供“受影响版本—修复提交—发布版本—验证方式”的映射，比单纯增加变更条目更能建立信任。

---

**决策结论：**OpenClaw 在本次样本中具有最广的运行维护覆盖和最高的 PR 活动，适合重点评估通用、多端助手平台能力；LobsterAI、NanoClaw 等则体现出办公工作台和执行扩展层的差异化方向。无论选择哪个项目，生产采用都应优先验证**身份隔离、任务恢复、产物交付和升级回归**，而不是把活跃度或功能数量当作可靠性的替代指标。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-29

## 1. 今日速览

过去 24 小时，NanoBot 共记录 **11 条 Issue 更新、32 条 PR 更新**，其中 7 条 Issue 已关闭，25 条 PR 进入“已合并/关闭”状态，整体开发活跃度较高。工作重点偏向**稳定性与交互质量收敛**：包括记忆压缩并发保护、无效定时任务校验，以及 WebUI、TUI 和桌面端的误操作防护。新增能力中，手机二维码配对及独立设备凭据值得关注，但相关 PR 仍待处理；今日无新版本发布。项目呈现较强的缺陷处理动能，不过多用户上下文隔离、任务取消竞态与网络响应内存占用仍值得优先跟踪。  
相关入口：[项目仓库](https://github.com/HKUDS/nanobot) · [记忆并发修复 #7664](https://github.com/HKUDS/nanobot/pull/7664) · [手机配对 #7671](https://github.com/HKUDS/nanobot/pull/7671)

> **数据口径说明**：本文依据所提供快照，未进行在线核验。PR 的 `CLOSED` 不等同于确认合并；以下统一称“已关闭”，具体是否进入主分支需核验。32 条 PR 仅展示了 20 条详情，且评论数均为 `undefined`，因此不能据此判断 PR 讨论热度。部分记录最后更新时间为 12 月 28 日，本文保留为窗口内动态，不将其全部认定为 29 日发生。

## 2. 项目进展

| 方向 | 重要进展与价值 | 当前状态 |
|---|---|---|
| **记忆数据完整性** | 历史压缩过程拟全程持有既有追加锁，避免并发写入的新摘要被重写覆盖；直接关系长期记忆可靠性。 | Issue 与修复 PR 均已关闭：[Issue #7657](https://github.com/HKUDS/nanobot/issues/7657)、[PR #7664](https://github.com/HKUDS/nanobot/pull/7664) |
| **定时任务有效性** | 创建或修改 cron 时，先验证是否存在下一次执行时间，避免“2 月 30 日”获报成功，或无效更新覆盖原本可运行的计划。 | Issue 与修复 PR 均已关闭：[Issue #7679](https://github.com/HKUDS/nanobot/issues/7679)、[PR #7680](https://github.com/HKUDS/nanobot/pull/7680) |
| **工具结果一致性** | 对齐内置 `grep` 与 `read_file` 对特殊换行符的处理，减少检索命中后跳错行、越过文件末尾的问题。 | Issue 与修复 PR 均已关闭：[Issue #7678](https://github.com/HKUDS/nanobot/issues/7678)、[PR #7681](https://github.com/HKUDS/nanobot/pull/7681) |
| **外部搜索集成** | 新建 Parallel Search 连接改用统一 MCP 端点，并限定既有的搜索、抓取工具范围。现有连接并未被描述为失效。 | Issue 与相关 PR 均已关闭：[Issue #7672](https://github.com/HKUDS/nanobot/issues/7672)、[PR #7682](https://github.com/HKUDS/nanobot/pull/7682) |
| **终端交互可靠性** | 改善 TUI 键鼠操作一致性，覆盖控件、菜单、差异查看器及工具结果展开。 | [PR #7661](https://github.com/HKUDS/nanobot/pull/7661) 已关闭 |
| **界面可读性与无障碍** | 修复 WebUI 键盘焦点模式回归，并优化 Windows 简体中文字体显示。 | [PR #7649](https://github.com/HKUDS/nanobot/pull/7649)、[PR #7677](https://github.com/HKUDS/nanobot/pull/7677) 已关闭 |

**整体判断**：本轮推进主要不是扩张功能，而是补强“数据不丢、计划有效、工具输出可信、操作不误触”等基础体验。其价值更接近日常使用可靠性的提升；由于缺少合并记录、CI 结果与版本发布，暂不能量化为已交付给用户的改善。

## 3. 社区热点

### 讨论最活跃：本地模型服务兼容性

[Issue #7666](https://github.com/HKUDS/nanobot/issues/7666) 有 **7 条评论**，是所列 Issue 中讨论最多的一项。反馈涉及本地 OpenAI 兼容服务的两类工具调用解析问题：非流式响应中的旧式 `function_call` 被遗漏，以及流式响应中字典参数处理异常。

背后诉求是：用户希望连接旧版 LM Studio、llama.cpp 风格服务时，工具调用仍能保持兼容。该 Issue 已关闭，但展示数据中未提供对应修复 PR。

### 低评论量但高影响：多用户隔离与长期记忆

- [Issue #7675](https://github.com/HKUDS/nanobot/issues/7675)：**1 条评论**。共享聊天中的后续请求沿用前一发送者上下文，出现 Bob 被识别为 Alice 的情况。其重要性高于讨论量，涉及身份归属与潜在跨用户数据误用。
- [Issue #7657](https://github.com/HKUDS/nanobot/issues/7657)：**1 条评论**。历史压缩与追加写入竞争，可能静默丢失记录，反映长期运行助手对记忆完整性的要求。
- [Issue #7676](https://github.com/HKUDS/nanobot/issues/7676)：**1 条评论**。下一轮追问重复上轮迭代上限提示，暴露对话轮次状态清理问题。

**热度边界**：所列记录点赞均为 0；PR 评论数缺失，不能将高优先级标签或列表位置解释为“社区最热”。

## 4. Bug 与稳定性

以下按潜在影响排序，属于日报风险研判，并非全部为仓库官方优先级；其中也包含前一日提出、今日仍在跟踪的问题。

| 风险层级 | 问题与影响 | 状态 / Fix PR |
|---|---|---|
| **高：身份隔离** | 后续消息使用前一发送者的 `RequestContext`，可能造成账号身份误判及跨用户操作风险。 | [#7675](https://github.com/HKUDS/nanobot/issues/7675) 已关闭；展示数据未见对应修复 PR，建议核验回归测试。 |
| **高：数据完整性** | 记忆压缩可能覆盖并发追加的历史记录。 | [#7657](https://github.com/HKUDS/nanobot/issues/7657) 已关闭；有 [修复 PR #7664](https://github.com/HKUDS/nanobot/pull/7664)，已关闭、标记 P0。 |
| **高：资源占用** | `web_fetch` 在执行 `maxChars` 截断前已完整缓冲响应，字符上限并不等同于下载量或内存上限。 | [#7673](https://github.com/HKUDS/nanobot/issues/7673) 开放、标记 P2；未见对应修复 PR。 |
| **中高：取消语义失效** | 目标重试请求仍在执行时取消，先前保存操作可能将已取消目标重新设为 `active`。 | [#7670](https://github.com/HKUDS/nanobot/issues/7670) 开放、标记 P2；未见对应修复 PR。 |
| **中高：调度可靠性** | 无效日期可被保存，修改操作还可能替换原有有效计划。 | [#7679](https://github.com/HKUDS/nanobot/issues/7679) 已关闭；有 [修复 PR #7680](https://github.com/HKUDS/nanobot/pull/7680)，已关闭。 |
| **中：工具调用兼容性** | 本地服务旧式调用字段与流式参数解析异常，可能阻断工具执行。 | [#7666](https://github.com/HKUDS/nanobot/issues/7666) 已关闭；未展示对应修复 PR。 |
| **中：调度状态误导** | 删除被拒绝时界面仍显示“Removed schedule”；禁用任务执行结束后又显示未来运行时间，后者不代表已确认会继续执行。 | [#7683](https://github.com/HKUDS/nanobot/issues/7683)、[#7669](https://github.com/HKUDS/nanobot/issues/7669) 均开放；未见对应修复 PR。 |
| **中低：轮次与工具体验** | 重复迭代上限提示；特殊换行导致文件定位错误。 | [#7676](https://github.com/HKUDS/nanobot/issues/7676)、[#7678](https://github.com/HKUDS/nanobot/issues/7678) 已关闭；后者有 [PR #7681](https://github.com/HKUDS/nanobot/pull/7681)。 |

## 5. 功能请求与路线图信号

- **手机接入与设备级凭据管理**：开放中的 [PR #7671](https://github.com/HKUDS/nanobot/pull/7671) 提供二维码配对、每设备独立凭据及单设备撤销，并考虑代理部署。它表明项目正补齐多设备接入能力，**但不包含手机 App，也不代表已承诺下个版本交付**。
- **误操作防护成为交互改进主线**：WebUI 正推进密钥编辑取消与错误后状态保留，以及避免按 Tab 意外触发停止任务。这些均已有实现 PR，是后续版本的候选内容：[PR #7656](https://github.com/HKUDS/nanobot/pull/7656)、[PR #7651](https://github.com/HKUDS/nanobot/pull/7651)。
- **桌面与 TUI 体验继续完善**：桌面关闭确认、托盘忙碌状态、WebView 恢复，以及 TUI 配置草稿保护仍在待处理队列中：[PR #7663](https://github.com/HKUDS/nanobot/pull/7663)、[PR #7662](https://github.com/HKUDS/nanobot/pull/7662)。
- **搜索与导航更贴近日常使用**：临时聊天搜索、项目过滤器、配对码编辑和提示范围调整已有开放 PR，显示界面迭代正在从“可用”走向更细致的可访问性与状态一致性：[PR #7650](https://github.com/HKUDS/nanobot/pull/7650)、[PR #7652](https://github.com/HKUDS/nanobot/pull/7652)。

## 6. 用户反馈摘要

**所给数据没有评论正文**，因此不能真正提炼评论区观点或满意度。以下仅归纳 Issue 作者描述的使用场景：

- **共享聊天机器人**：包裹查询场景要求每轮请求严格绑定当前发送者；身份串用会直接损害信任。[#7675](https://github.com/HKUDS/nanobot/issues/7675)
- **月末与周期性报告助手**：用户依赖定时执行、取消和追问；无效计划获报成功、已取消目标重新激活，会使自动化行为难以预测。[#7679](https://github.com/HKUDS/nanobot/issues/7679)、[#7670](https://github.com/HKUDS/nanobot/issues/7670)、[#7676](https://github.com/HKUDS/nanobot/issues/7676)
- **本地模型部署**：用户需要兼容不同实现和历史接口，而不只是连接形式上符合 OpenAI API 的服务。[#7666](https://github.com/HKUDS/nanobot/issues/7666)
- **管理操作反馈**：用户需要界面准确区分“已完成”“被拒绝”和“没有发生变更”，而不是统一显示成功。[#7683](https://github.com/HKUDS/nanobot/issues/7683)

目前没有足够信息支持“用户满意度提升”的结论；Issue 关闭本身也不等于用户已验证问题解决。

## 7. 待处理积压与维护建议

本批记录集中创建于 12 月 28—29 日，**不足以识别长期未响应积压**。以下是当前优先跟进队列，而非长期滞留清单：

| 优先关注 | 建议维护动作 | 链接 |
|---|---|---|
| 网络响应资源边界 | 明确响应体读取上限、超限行为及相关测试，避免仅在完整下载后截断文本。 | [Issue #7673](https://github.com/HKUDS/nanobot/issues/7673) |
| 取消与重试竞态 | 补充“重试进行中取消”的状态一致性回归测试，确保取消结果不会被旧操作覆盖。 | [Issue #7670](https://github.com/HKUDS/nanobot/issues/7670) |
| 高优先级交互防护 | 优先评审 TUI P0 与桌面 P1 PR；具体风险仍需按改动逐项核验，不能仅凭标签推定漏洞严重性。 | [PR #7662](https://github.com/HKUDS/nanobot/pull/7662)、[PR #7663](https://github.com/HKUDS/nanobot/pull/7663) |
| 调度状态可信度 | 统一后端操作结果、持久化状态与前端活动文案，避免“显示成功但未执行”。 | [Issue #7683](https://github.com/HKUDS/nanobot/issues/7683)、[Issue #7669](https://github.com/HKUDS/nanobot/issues/7669) |
| 新设备接入评审 | 核验配对流程、设备凭据撤销及代理场景，再决定发布节奏。 | [PR #7671](https://github.com/HKUDS/nanobot/pull/7671) |

**健康度结论**：NanoBot 当前呈现“高活跃、集中修复、尚待验证交付”的状态。下一步最值得观察的是：重要关闭项是否已合并并随版本交付，以及开放中的资源边界、取消竞态和多设备接入能否形成完整测试与发布闭环。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-29**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：依据提供的过去 24 小时更新数据；Issue 展示 30/50 条、PR 展示 20/50 条。未提供评论正文、完整发布说明及 PR 合并标记，因此下文区分“用户报告”“待审修复”与“已确认交付”，不将关闭等同于已合并。

## 1. 今日速览

- **项目活跃度高**：过去 24 小时各有 50 条 Issue、50 条 PR 更新，其中 Issue 新开或活跃 47 条、关闭 3 条，PR 待合并 49 条、合并或关闭 1 条；当前快照显示，待处理工作明显多于完成项。[Issues](https://github.com/NousResearch/hermes-agent/issues) · [PRs](https://github.com/NousResearch/hermes-agent/pulls)
- **工作重心偏向可靠性与安全加固**：可见 PR 集中在凭据隔离、CI 权限、依赖供应链、打包校验，以及终端任务恢复和数据持久化，新增能力主要包括视频辅助模型配置、CLI 管道输入。[安全加固示例 #178719](https://github.com/NousResearch/hermes-agent/pull/178719) · [CLI 输入 #178707](https://github.com/NousResearch/hermes-agent/pull/178707)
- **多端、多 Profile 的状态一致性是主要压力点**：远程地址切换未实时生效、SSH 重连通道残留、并发配置写入导致请求失败等问题，影响长期运行与远程部署体验。[#178721](https://github.com/NousResearch/hermes-agent/issues/178721) · [#178469](https://github.com/NousResearch/hermes-agent/issues/178469) · [#178522](https://github.com/NousResearch/hermes-agent/issues/178522)
- **健康度判断：贡献活跃，交付仍待验证**。部分新报告已有对应修复 PR，但多数尚未合并；另有一个 canary 发布，现有说明不足以确认上述问题是否已随包修复。[修复示例 #178702](https://github.com/NousResearch/hermes-agent/pull/178702) · [最新发布](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2)

## 2. 版本发布

### v1.1.2+canary.20261228T065539Z

| 项目 | 信息 |
|---|---|
| 标签 | `canary.20261228T065539Z-v1.1.2` |
| 标注发布日期 | 2026-12-28 |
| 渠道 | Canary，非稳定版发布 |
| 已知分发内容 | 发布说明展示 Hermes Desktop 下载表，至少包含 macOS Apple Silicon DMG |
| 链接 | [Release 页面](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2) |

**更新内容与迁移边界：**
- 提供的发布说明在下载表处截断，**无法确认完整功能清单、修复清单、破坏性变更或迁移步骤**。
- 今日列出的开放 PR 不应视为已经包含在该 canary 中。
- 对依赖多 Profile、远程 Gateway 或本地视觉模型的部署，建议先核对完整发布说明并进行小范围验证；这是升级建议，并非该版本已公布的迁移要求。[发布说明](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2)

## 3. 项目进展

### 已关闭的重要 PR：插件目录更新

**[#178705：更新 Home Assistant、Spotify、Google、TouchDesigner 与 Memory Wiki 插件目录](https://github.com/NousResearch/hermes-agent/pull/178705)**

- PR 摘要称，五项官方插件的贡献者变更已经合并，但安装或更新流程仍指向旧版本；该 PR 旨在更新目录引用。
- 可见的具体升级包括 **Home Assistant 2.0.8 → 2.1.0**，其余插件完整变更未提供。
- **状态为 CLOSED，未提供 merged 标记**，不能确认目录更新最终是否进入主分支。

### 已关闭的用户事项

| 事项 | 意义 | 状态边界 |
|---|---|---|
| [#178476：统一插件的 Agent/Desktop 两部分启用状态不一致](https://github.com/NousResearch/hermes-agent/issues/178476) | 涉及从 CLI、配置或其他 Webapp 来源启用插件后的桌面端一致性 | Issue 已关闭，修复提交和发布归属未知 |
| [#178580：从定时任务会话创建新聊天时携带上下文](https://github.com/NousResearch/hermes-agent/issues/178580) | 改善自动化结果到人工追问的衔接 | 功能请求已关闭，不能据此判断已实现 |
| [#178620：引用回答中的选中文本](https://github.com/NousResearch/hermes-agent/issues/178620) | 降低针对长回答局部追问的操作成本 | 功能请求已关闭，关闭原因未知 |

**整体推进判断**：今天更明显的成果是形成了一批针对性修复方案，而非已确认的大规模交付。仅凭当前快照，无法量化主分支实际完成量。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls)

## 4. 社区热点

可见 Issue 的最高评论数为 3，说明讨论相对分散；PR 评论字段均为 `undefined`，不能据此排序或当作零评论。

| 热点 | 互动数据 | 背后诉求 |
|---|---:|---|
| [#178544：`x_search` 工具发现触发 xAI OAuth 刷新，阻塞无关请求](https://github.com/NousResearch/hermes-agent/issues/178544) | 3 评论 | 工具注册与凭据联网刷新应解耦，避免未使用的工具拖慢本地文本对话 |
| [#178522：并发配置写入使 Profile 运行域失效](https://github.com/NousResearch/hermes-agent/issues/178522) | 2 评论 | 多 Profile Gateway 需要更可靠的并发配置处理，已接纳请求不应因其他配置写入失败 |
| [#178580：定时任务结果上下文续聊](https://github.com/NousResearch/hermes-agent/issues/178580) | 2 评论，已关闭 | 用户希望把自动执行结果直接转为可交互工作流，而非停留在只读记录 |
| [#178519：Muse Glimmer 1.5 视觉投影器无法加载](https://github.com/NousResearch/hermes-agent/issues/178519) | 1 评论、1 👍 | 本地多模态用户期待模型支持与底层推理引擎同步更新 |

**解读**：当前热点不是单一爆款功能，而是工具隔离、自动化续接与多模型兼容等日常可用性问题。互动样本较小，不宜将其解读为整个社区的需求排名。

## 5. Bug 与稳定性

> 以下按潜在影响排序，为日报分析优先级，不替代仓库的 P2/P3 标签。安全项部分来自 PR 描述，尚不能据此确认受影响范围或已发布修复。

### 高优先关注：凭据与执行副作用

| 问题 | 潜在影响 | Fix PR 状态 |
|---|---|---|
| 手动指定 `--base-url` 时仍可能携带默认 Provider 保存的密钥 | 凭据可能发送至非预期服务地址 | [#178704](https://github.com/NousResearch/hermes-agent/pull/178704) 开放，带 `hold` 标签 |
| 多 Profile 下特定环境变量前缀的凭据解析隔离不足 | 可能读到非预期 Profile 的凭据 | [#178719](https://github.com/NousResearch/hermes-agent/pull/178719) 开放 |
| Gateway 退出终止的前台命令被误判为完成 | 子代理恢复后可能重复执行命令 | [#178714](https://github.com/NousResearch/hermes-agent/pull/178714) 开放 |

同日还提出 Electron 包校验、CI 最小权限、自动修复补丁复检、归档链接复检及依赖版本下限等加固，均为待合并方案，不能当作已完成修复。[#178725](https://github.com/NousResearch/hermes-agent/pull/178725) · [#178716](https://github.com/NousResearch/hermes-agent/pull/178716) · [#178715](https://github.com/NousResearch/hermes-agent/pull/178715) · [#178712](https://github.com/NousResearch/hermes-agent/pull/178712) · [#178718](https://github.com/NousResearch/hermes-agent/pull/178718)

### 中高优先关注：请求失败、恢复中断与资源残留

| 用户报告 | 影响 | 是否已有 Fix PR |
|---|---|---|
| [#178522：Profile 运行域失效异常未捕获](https://github.com/NousResearch/hermes-agent/issues/178522) | 并发配置或环境变量写入时，已接纳请求失败 | 提供的数据中未见 |
| [#178590：NULL 事件 payload 引发 TypeError](https://github.com/NousResearch/hermes-agent/issues/178590) | Kanban 崩溃恢复扫描中断 | 未见 |
| [#178587：异常 tombstone 行触发 KeyError/TypeError](https://github.com/NousResearch/hermes-agent/issues/178587) | 清理事务中断 | 未见 |
| [#178589：损坏的 `model_config` JSON](https://github.com/NousResearch/hermes-agent/issues/178589) | 最近会话列表查询中断 | 未见 |
| [#178591：损坏的 worker receipt JSON](https://github.com/NousResearch/hermes-agent/issues/178591) | 会话标题处理报错 | [#178703](https://github.com/NousResearch/hermes-agent/pull/178703) 提出对应容错，开放 |
| [#178469：SSH 重连遗留服务通道](https://github.com/NousResearch/hermes-agent/issues/178469) | 长时间运行可能积累资源占用 | 未见 |
| [#178709：macOS 绑定 Tailscale IP 后重启失败](https://github.com/NousResearch/hermes-agent/issues/178709) | API Server 可能持续不可用 | 未见 |

**稳定性信号**：同日多条 SQLite 异常数据报告集中暴露了读取与清理路径的容错不足；这些报告并不等同于数据库会自行损坏，但值得统一审查异常记录是否会阻断正常业务。[相关报告 #178588](https://github.com/NousResearch/hermes-agent/issues/178588)

### 中优先关注：配置、兼容性与界面一致性

| 用户报告 | 影响 | 是否已有 Fix PR |
|---|---|---|
| [#178721：修改远程 Gateway URL 后仍走旧路由](https://github.com/NousResearch/hermes-agent/issues/178721) | 配置已保存，运行态需重启才切换 | 未见 |
| [#178449：密钥存储策略先改内存、后写磁盘](https://github.com/NousResearch/hermes-agent/issues/178449) | 写盘失败时内存与持久化状态不一致 | 未见 |
| [#178434：Quick Entry 设置保存失败仍报告成功](https://github.com/NousResearch/hermes-agent/issues/178434) | 用户误以为配置已持久化 | 未见 |
| [#178519：Muse Glimmer 1.5 mmproj 不兼容](https://github.com/NousResearch/hermes-agent/issues/178519) | 文本可用、视觉模型无法加载 | 未见 |
| [#178657：后台心跳显示为聊天消息](https://github.com/NousResearch/hermes-agent/issues/178657) | 移动端消息流被内部通知干扰 | [#178702](https://github.com/NousResearch/hermes-agent/pull/178702) 开放 |
| [#178659：rustfmt 未获得正确 Rust Edition](https://github.com/NousResearch/hermes-agent/issues/178659) | 现代 Rust 代码可能被误报为不合法 | [#178713](https://github.com/NousResearch/hermes-agent/pull/178713) 开放 |

## 6. 功能请求与路线图信号

### 已有实现 PR：相对更接近交付

- **视频辅助模型配置槽位**：PR 将 `video` 纳入辅助任务配置、API 和模型选择流程。这是配置入口扩展，不代表完整视频能力已交付。[#178723](https://github.com/NousResearch/hermes-agent/pull/178723)
- **CLI 显式接收管道输入**：新增 `--stdin`，并在未传递管道内容时向 stderr 提示，面向代码审查、摘要等 Shell 工作流。[#178707](https://github.com/NousResearch/hermes-agent/pull/178707)

### 需求明确，尚未见对应实现

- **浏览器紧凑无障碍快照与增量差异**：减少完整页面树重复进入上下文，指向浏览器代理的 Token 效率优化。[#178708](https://github.com/NousResearch/hermes-agent/issues/178708)
- **公开审批与澄清卡片回调 SDK**：第三方聊天平台适配者需要完整接入人机交互闭环。[#178628](https://github.com/NousResearch/hermes-agent/issues/178628)
- **Jira Cloud Webhook 签名支持**：让带签名的企业工作流事件能够被正常验证和接入。[#178717](https://github.com/NousResearch/hermes-agent/issues/178717)
- **CLI 最近会话与完整会话 ID 快捷命令**：服务多会话、长任务用户。[#178655](https://github.com/NousResearch/hermes-agent/issues/178655)
- **聊天文件链接右键菜单**：补齐复制路径、定位文件、选择打开方式等桌面操作。[#178637](https://github.com/NousResearch/hermes-agent/issues/178637)

**下一版本判断**：已有开放 PR 的视频配置和管道输入，比仅有 Issue 的需求更接近交付；但当前没有里程碑或合并承诺，不能认定已纳入下一版本。

## 7. 用户反馈摘要

**未提供评论正文，以下仅归纳 Issue 描述中的使用场景与痛点，不作为评论原话或满意度调查。**

| 使用场景 | 可验证的反馈信号 |
|---|---|
| 定时任务结束后继续分析 | 只读运行会话阻断自然追问，用户希望保留上下文后续聊。[#178580](https://github.com/NousResearch/hermes-agent/issues/178580) |
| 自建 OpenAI 兼容网关 | 模型重复、名称丢失、含空格 ID 无法切换，说明“接口可连接”还不足以保证完整兼容。[#178687](https://github.com/NousResearch/hermes-agent/issues/178687) |
| 远程桌面部署 | 保存新地址后仍使用旧路由，使界面状态与实际网络行为不一致。[#178721](https://github.com/NousResearch/hermes-agent/issues/178721) |
| 手机端使用 | 聊天抽屉不关闭、后台心跳进入消息流，反映跨端交互与显示语义仍需统一。[#178720](https://github.com/NousResearch/hermes-agent/issues/178720) · [#178657](https://github.com/NousResearch/hermes-agent/issues/178657) |
| 再次发起定时任务 | 一次超时结果中的“Do not retry it”被模型理解为长期限制，导致后续明确请求也无法执行。[#178680](https://github.com/NousResearch/hermes-agent/issues/178680) |

**反馈结论**：用户集中要求“操作结果可预期、保存状态可信、跨端行为一致”。数据中缺少明确正面评价，不能据此推断总体满意度较低。

## 8. 待处理积压

### 无法确认长期积压

展示条目主要创建于 12 月 28—29 日，缺少历史年龄、维护者回复和评审等待时间，**不足以识别“长期未响应”事项**；零评论也不等于维护者未处理。[Issue 列表](https://github.com/NousResearch/hermes-agent/issues)

### 建议优先跟进的当前队列

1. **明确安全修复的阻塞原因与发布计划**：尤其是带 `hold` 的自定义地址凭据处理 PR，建议说明解除条件及适用范围。[#178704](https://github.com/NousResearch/hermes-agent/pull/178704)
2. **集中审查安全加固批次**：多项相关改动由同一贡献者提交，宜按凭据、构建、CI、安装链路分组评审，避免重要修复滞留。[#178719](https://github.com/NousResearch/hermes-agent/pull/178719) · [#178725](https://github.com/NousResearch/hermes-agent/pull/178725) · [#178716](https://github.com/NousResearch/hermes-agent/pull/178716)
3. **统一处理持久化异常容错**：将 NULL、畸形 JSON、缺字段记录纳入一致的回归测试，而非仅逐项补丁。[#178590](https://github.com/NousResearch/hermes-agent/issues/178590) · [#178589](https://github.com/NousResearch/hermes-agent/issues/178589) · [#178703](https://github.com/NousResearch/hermes-agent/pull/178703)
4. **闭环多 Profile 与远程连接问题**：优先验证并发配置、SSH 重连、独立 Profile 空闲退出三类长期运行场景。[#178522](https://github.com/NousResearch/hermes-agent/issues/178522) · [#178469](https://github.com/NousResearch/hermes-agent/issues/178469) · [#178641](https://github.com/NousResearch/hermes-agent/issues/178641)

---

**日报结论**：Hermes Agent 当前展现出较强的贡献活跃度和具体的问题定位能力，但这一快照更像“集中发现与提出修复”的阶段，而非“已完成交付”的阶段。短期健康度的关键观察点，是安全与稳定性 PR 能否及时完成评审、合并，并通过清晰的发布说明向用户确认修复覆盖范围。[PR 队列](https://github.com/NousResearch/hermes-agent/pulls) · [Releases](https://github.com/NousResearch/hermes-agent/releases)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-29**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**

> 本日报基于所提供的近 24 小时数据。唯一 PR 的创建、更新时间均标为 2026-12-28，但被纳入本次统计窗口；以下沿用该统计口径，不推断具体时区。评论字段缺失，不视为零评论。

## 1. 今日速览

过去 24 小时，PicoClaw 未记录到 Issue 更新或新版本发布，仅有 **1 条待合并 PR**，整体公开活跃度偏低。今日变化集中在多智能体场景下的会话归属与历史上下文读取一致性，相关修复为 [PR #3510](https://github.com/sipeed/picoclaw/pull/3510)。该 PR 尚未合并，因此当前进展属于修复方案待审阅阶段，不能视为已交付。单日样本不足以判断项目长期健康度，后续值得关注该修复的审阅、测试与合并情况。

## 2. 项目进展

### 多智能体会话归属修复进入待审阅阶段
- **PR：**[fix(agent): use the session owner for legacy history and compaction #3510](https://github.com/sipeed/picoclaw/pull/3510)
- **作者 / 状态：**elven-cris / OPEN。
- **问题背景：**根据摘要，在多智能体使用独立工作区时，被路由到的智能体会将消息写入自己的会话存储，但旧版上下文管理器仍从默认智能体读取历史，存在读写归属不一致。
- **拟推进的修复：**以会话所属智能体为依据处理旧版历史读取与上下文压缩，改善多智能体连续对话的一致性。具体实现及测试覆盖仍需查看完整 PR。
- **交付判断：**今日无已合并或已关闭 PR；已有明确修复方向，但尚未形成可确认的主分支交付。

## 3. 社区热点

### 唯一可观察议题：多智能体对话中的上下文连续性
[PR #3510](https://github.com/sipeed/picoclaw/pull/3510) 是本次数据中唯一更新的条目，👍 为 **0**，评论数为 **缺失值（undefined）**。因此，无法将其认定为高热度讨论，也无法按评论或反应数量进行有效排名。

其反映的核心诉求是：**路由到某个智能体后，后续对话应沿用该智能体所属会话的正确历史**。摘要以“Do 1”这类依赖前文的简短指令举例，说明历史读取归属可能影响连续任务交互；由于摘要被截断，具体错误表现仍待核实。

## 4. Bug 与稳定性

| 优先级评估 | 问题与可能影响 | 修复状态 |
|---|---|---|
| **中等，条件性影响；非官方定级** | 多智能体独立工作区场景中，旧版上下文管理器读取默认智能体历史，与消息实际存储位置不一致，可能影响依赖前文的后续交互。PR 标题也涉及上下文压缩，但摘要不足以确认其具体影响范围。 | 已有 [fix PR #3510](https://github.com/sipeed/picoclaw/pull/3510)，尚未合并。 |

今日未提供其他 Bug、崩溃或回归报告。这代表**当前数据中没有新增记录**，不代表项目不存在其他稳定性问题。

## 5. 功能请求与路线图信号

- **新增功能请求：**本次数据中没有 Issue 更新，无法识别新的用户功能需求。
- **可观察方向：**[PR #3510](https://github.com/sipeed/picoclaw/pull/3510) 指向既有多智能体能力的可靠性完善，而非新功能扩展。
- **下一版本判断：**该修复可作为后续版本的候选内容，但目前没有合并、里程碑或发布计划信息，**不能确认会进入下一版本**。

## 6. 用户反馈摘要

本次未提供 Issue 或 Issue 评论，无法提炼可核验的真实用户满意度、投诉或需求频次。

从 [PR #3510](https://github.com/sipeed/picoclaw/pull/3510) 的问题描述中，仅能识别以下使用场景与潜在痛点：
- **使用场景：**多个智能体分别使用独立工作区，并通过路由承接对话。
- **潜在痛点：**用户使用简短指令承接前文时，需要系统读取正确的会话历史。

以上来源于 PR 描述，不等同于用户评论反馈。

## 7. 待处理积压

- **暂无足够数据识别长期未响应事项。**唯一待合并项 [PR #3510](https://github.com/sipeed/picoclaw/pull/3510) 创建于 2026-12-28，不能归类为长期积压。
- **建议维护者关注：**优先核查该 PR 对跨智能体历史隔离、连续对话及上下文压缩的测试覆盖，并验证默认单智能体路径是否保持兼容。此为审阅建议，不代表已发现额外缺陷。

---

**健康度结论：**今日呈现“**低活跃、聚焦稳定性修复**”的状态。有针对性的修复提案是积极信号，但缺少合并结果、测试信息和社区反馈，暂不足以判断修复质量或整体维护效率。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-29｜统计范围：所提供的过去 24 小时数据**

> **数据说明：**项目地址标注为 `qwibitai/nanoclaw`，但条目链接均指向 `nanocoai/nanoclaw`。以下按条目提供的仓库路径生成链接，仓库归属及是否存在迁移关系尚未核验。PR 评论数为 `undefined`，不视为零；本报告不据此判断讨论热度。

## 1. 今日速览

今日窗口内共有 **1 条 Issue、7 条 PR 更新**，全部仍处于开放状态，未记录到合并、关闭或新版本发布。开发重点是插件 Hook 支持：两项配套 PR 分别提供配置读取与脚本执行基础设施，以及 Claude Agent 的实际接入。维护侧有 **2 项 Agent 镜像刷新、3 项依赖升级**，显示自动化维护持续运行。整体属于**提案与维护活跃、交付结果尚待确认**的一天；现有数据不足以判断社区讨论热度或功能是否已可用。

## 2. 项目进展

### 已完成交付：本窗口内无记录

今日没有已合并或已关闭的重要 PR，因此不能将下列变更计为已落地成果。当前进展主要体现在待审代码与维护提案的积累。

| 方向 | 待合并进展 | 意义与当前边界 |
|---|---|---|
| 插件 Hook 基础设施 | [#4776：读取并运行插件的 hooks.json](https://github.com/nanocoai/nanoclaw/pull/4776) | 增加配置读取器与脚本执行器；摘要明确说明该 PR 尚不接入实际调用。 |
| Claude Hook 接入 | [#4777：在 Claude Agent 上运行插件 Hook](https://github.com/nanocoai/nanoclaw/pull/4777) | 拟支持脚本补充上下文、阻止消息或工具调用，以及让 Agent 继续执行任务；与 #4776 构成两阶段实现。 |
| Agent 镜像维护 | [#4775](https://github.com/nanocoai/nanoclaw/pull/4775)、[#4779](https://github.com/nanocoai/nanoclaw/pull/4779) | 分别提出使用 `20261228T0910`、`20261228T1518` 时间戳的加固镜像；均未合并，不能认定默认镜像已更新。 |
| 依赖维护 | [#4774：cron-parser](https://github.com/nanocoai/nanoclaw/pull/4774)、[#4773：MCP SDK](https://github.com/nanocoai/nanoclaw/pull/4773)、[#4772：Anthropic SDK](https://github.com/nanocoai/nanoclaw/pull/4772) | 覆盖调度解析与 Agent 运行依赖；具体行为变化、兼容性和测试结果未包含在摘要中。 |

**推进程度判断：**插件扩展能力已有明确的代码提案，但距离可用交付仍需审查、测试与合并；今日未出现可确认的交付里程碑。

## 3. 社区热点

**无法可靠评选“讨论最活跃”条目。**唯一 Issue 为 0 评论、0 👍；全部 PR 的评论数缺失、👍 均为 0。以下按议题重要性列出，而非按互动热度排名。

- **插件从“可安装”走向“可干预执行”。**  
  [#4776](https://github.com/nanocoai/nanoclaw/pull/4776) 与 [#4777](https://github.com/nanocoai/nanoclaw/pull/4777) 是本窗口最值得关注的功能组合。它们体现出对 Agent 执行过程可扩展性的投入，而不只是增加插件安装入口。涉及消息和工具调用拦截，后续值得关注权限边界、错误处理及执行隔离的审查结果。

- **Teams 引导式与手动配置的一致性。**  
  [Issue #4778](https://github.com/nanocoai/nanoclaw/issues/4778) 指出两条安装路径使用不同的应用配置来源，导致一处修正无法自动覆盖另一处。核心诉求是减少配置漂移与重复维护，而不是新增一个 Teams 接入渠道。

## 4. Bug 与稳定性

**未提供明确标记为 Bug、崩溃或回归的新增报告，无法形成严重程度排序。**当前可关注的稳定性事项如下，但不应将其等同于已确认故障。

| 事项 | 已知情况 | 修复状态 |
|---|---|---|
| Teams 配置来源不一致 | 手动设置使用项目内模板，引导式设置使用 Teams CLI 默认配置；存在配置漂移风险，但未提供具体故障或影响范围。 | [#4778](https://github.com/nanocoai/nanoclaw/issues/4778) 仍为未解决功能请求，所给数据中未见对应 fix PR。 |
| Agent 镜像刷新 | 两项 PR 均描述为加固镜像更新，未列出具体漏洞或故障。 | [#4775](https://github.com/nanocoai/nanoclaw/pull/4775)、[#4779](https://github.com/nanocoai/nanoclaw/pull/4779) 待合并。 |
| Agent 依赖兼容性 | MCP SDK 从 `1.32.2` 升至 `1.32.3`；Anthropic SDK 从 `1.7.0` 升至 `1.20.0`。没有已知回归证据，仍需测试确认。 | [#4773](https://github.com/nanocoai/nanoclaw/pull/4773)、[#4772](https://github.com/nanocoai/nanoclaw/pull/4772) 待合并。 |

## 5. 功能请求与路线图信号

### 较强信号：Claude 插件 Hook 支持

[#4776](https://github.com/nanocoai/nanoclaw/pull/4776) 与 [#4777](https://github.com/nanocoai/nanoclaw/pull/4777) 由同一作者提交，带有 `core-team` 标签，并明确拆分为前后两部分，说明该方向已进入具体实现阶段。

**下一版本判断：**相较于仅有 Issue 的需求，更接近候选交付；但尚未合并，也没有版本里程碑信息，不能承诺进入下一版本。

### 待分诊信号：统一 Teams 应用模板

[#4778](https://github.com/nanocoai/nanoclaw/issues/4778) 希望引导式 Teams 设置也使用项目自有模板 `setup/assets/teams/manifest.template.json`，统一配置来源。

**下一版本判断：**问题边界相对清晰，但目前仍标记为 `triage/unresolved`，没有对应实现 PR，纳入近期版本的确定性低于 Hook 功能。

## 6. 用户反馈摘要

**本批数据未提供可供提炼的 Issue 评论；以下仅来自 Issue 正文，不代表广泛用户共识。**

- **真实痛点：**同一 Teams 集成存在两套配置来源，修复无法自然同步，增加维护与排障成本。
- **涉及场景：**手动安装、引导式安装，以及后续 Teams 应用配置更新。
- **期望结果：**两条设置路径复用项目模板，使配置变更保持一致。
- **满意度边界：**没有提供正向反馈、实际故障案例或满意度评价，不能据此推断整体用户满意或不满意。

来源：[Issue #4778](https://github.com/nanocoai/nanoclaw/issues/4778)。

## 7. 待处理积压

**无法识别长期未响应积压。**所给条目均创建于 12 月 28—29 日，缺少更早历史，也无法从 PR 评论字段判断维护者是否已响应。近期建议关注：

| 优先级 | 待处理事项 | 维护建议 |
|---|---|---|
| 高 | [Hook 基础设施 #4776](https://github.com/nanocoai/nanoclaw/pull/4776) 与 [Claude 接入 #4777](https://github.com/nanocoai/nanoclaw/pull/4777) | 联动审查依赖关系与合并顺序，重点验证脚本失败、消息拦截及工具调用拦截行为。 |
| 中 | [镜像刷新 #4775](https://github.com/nanocoai/nanoclaw/pull/4775)、[#4779](https://github.com/nanocoai/nanoclaw/pull/4779) | 核对两项更新是否存在替代关系，避免重复或冲突合并。 |
| 中 | [Teams 模板统一 #4778](https://github.com/nanocoai/nanoclaw/issues/4778) | 完成分诊，明确模板复用方案及配置兼容性要求。 |
| 常规 | [Anthropic SDK #4772](https://github.com/nanocoai/nanoclaw/pull/4772)、[MCP SDK #4773](https://github.com/nanocoai/nanoclaw/pull/4773)、[cron-parser #4774](https://github.com/nanocoai/nanoclaw/pull/4774) | 检查变更说明与测试结果，避免将依赖升级直接等同于功能或安全修复。 |

---

**项目健康度结论：**自动化维护持续运转，核心功能演进方向清晰；但本窗口没有合并交付，讨论与测试数据也不完整。后续最值得观察的是 **Hook 两阶段 PR 的合并情况、重复镜像更新的收敛，以及 Teams 配置一致性需求的分诊进展**。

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
**日期：2026-12-29**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> **统计口径**：本报告基于提供的 GitHub 快照，未进行在线核验。概览统计为过去 24 小时 PR 更新 19 条，其中 18 条关闭、1 条开放；但部分条目的更新时间标为 12 月 28 日，且 `CLOSED` 无法区分“已合并”与“未合并关闭”。因此，下文以“窗口内记录”“已关闭 PR”表述，不将其等同于已合并或已发布。

## 1. 今日速览

LobsterAI 本窗口呈现出**代码侧高活跃、功能扩展与稳定性修复并行**的状态：共记录 19 条 PR 更新，按标题分类包含 5 条功能、13 条修复和 1 条 CI 改进。主要推进方向是 DSH 插件化工作台、桌面 Computer Use、PDF 阅读，以及移动端会话和订阅体验。可靠性工作覆盖长任务误取消、跨轮停止恢复、Office 文件覆盖保护等关键流程，说明开发重点不只在增加功能，也在补齐日常使用中的边界场景。窗口内无 Issue 更新、无新版本发布，现有数据不足以判断社区讨论热度或这些改动的实际发布覆盖情况。  
相关记录：[工作台增强 #3615](https://github.com/netease-youdao/LobsterAI/pull/3615)、[长任务修复 #3606](https://github.com/netease-youdao/LobsterAI/pull/3606)、[CI 改进 #3600](https://github.com/netease-youdao/LobsterAI/pull/3600)。

## 2. 项目进展

### 2.1 DSH 工作台与插件体系：本窗口最集中的功能主线

- **Computer Use 转向内置插件**：在支持的桌面会话中默认启用 DSH `ui-cua`，增加原生设置与权限入口，并退役旧版自建 kit、runtime 和 MCP server。这是执行能力与插件体系收敛的重要信号；不过摘要截断，旧配置如何迁移仍需查阅完整 PR。**状态：已关闭。**  
  [PR #3612](https://github.com/netease-youdao/LobsterAI/pull/3612)

- **插件发现由静态扫描转向运行时注册信息**：从 Loader/slot registry 发现面板和能力，替代客户端源码正则提取，有助于减少插件实际加载状态与界面展示之间的偏差。**状态：已关闭。**  
  [PR #3607](https://github.com/netease-youdao/LobsterAI/pull/3607)

- **工作过程展示更可配置，插件入口做减法**：新增 `compact / standard / detailed / verbose` 四档工作详情偏好及高级插件设置；另一个 PR 移除冗余的拼图图标插件选择器，保留新标签页工具及既有工作台入口。方向是同时改善信息密度和操作一致性。**状态：均已关闭。**  
  [PR #3615](https://github.com/netease-youdao/LobsterAI/pull/3615) · [PR #3616](https://github.com/netease-youdao/LobsterAI/pull/3616)

- **PDF 阅读成为独立能力模块**：新增支持论文阅读、标注场景的交互式 PDF 阅读器，并将相关引擎抽为独立 `dsh-darkline-pdf` 插件，推动产物面板向专业文档工作流扩展。**状态：已关闭。**  
  [PR #3601](https://github.com/netease-youdao/LobsterAI/pull/3601)

### 2.2 移动端：会话阅读与远程审批更顺畅

- **已回答问题自动收起**：iOS、Android、鸿蒙统一云端提问折叠行为，优化摘要、长内容滚动和工具行间距；使用“已回答”而非批准性文案，避免错误表达用户决定。摘要明确不修改提交、计费或网络请求逻辑。**状态：已关闭。**  
  [PR #3617](https://github.com/netease-youdao/LobsterAI/pull/3617)

- **长命令审批与失败诊断改善**：在服务器声明支持时协商更大的审批载荷，减少长命令被迫转到桌面审批的情况；三端同步修复运行 ID 换行后的菜单定位，并统一诊断信息复制操作。**状态：均已关闭。**  
  [PR #3609](https://github.com/netease-youdao/LobsterAI/pull/3609) · [PR #3604](https://github.com/netease-youdao/LobsterAI/pull/3604)

### 2.3 工程效率：按变更范围分层验证

- **CI 平台检查分层与并行化**：普通 PR 以 Linux 为主，桌面变更增加 Windows 原生检查和冒烟测试，特定 macOS、运行时及依赖升级触发更广泛的 macOS 检查。设计目标是兼顾反馈速度与跨平台覆盖，实际耗时和漏检率仍需后续数据验证。**状态：已关闭。**  
  [PR #3600](https://github.com/netease-youdao/LobsterAI/pull/3600)

**整体推进判断**：本窗口不是单点补丁，而是覆盖“能力模块化—工作台呈现—移动远程交互—运行可靠性”的一轮集中迭代；但缺少合并与发布信息，尚不能量化为已交付给用户的功能增量。

## 3. 社区热点

**无法按评论量或反应数建立可信的热度排名。** 所有 PR 的评论字段均为 `undefined`，不能解释为零评论；可见 👍 均为 0，且无 Issue 更新。以下仅为值得关注的技术议题，而非已证实的社区热门讨论。

| 关注议题 | 对应记录 | 背后诉求或信号 |
|---|---|---|
| 自带密钥的模型供应商选择 | [#3613：TrustedRouter](https://github.com/netease-youdao/LobsterAI/pull/3613) | 扩展模型接入渠道，强调隐私与可信执行；相关安全特性为 PR 描述，未独立验证 |
| 桌面自动化的权限与维护方式 | [#3612：内置 Computer Use](https://github.com/netease-youdao/LobsterAI/pull/3612) | 统一能力入口、权限设置与运行时，降低旧实现维护负担 |
| 工作过程的透明度与信息密度 | [#3615：Work details](https://github.com/netease-youdao/LobsterAI/pull/3615) | 让不同用户在简洁展示与详细执行过程之间选择 |

## 4. Bug 与稳定性

以下为**按潜在影响排序的修复记录**，不是官方严重性定级，也不代表问题均在当日报告。所列均已有 fix PR，状态均为关闭；是否合并、是否进入发布版本仍待确认。

| 优先级 | 问题与影响 | 修复记录 |
|---|---|---|
| **高：文件原件保护** | Office 交付覆盖已有目标文件时，需保留首份原件，避免原始内容被替换后难以恢复 | [#3599](https://github.com/netease-youdao/LobsterAI/pull/3599)：保留原件并在预览中展示备份状态 |
| **高：长任务连续性** | IM 处理器可能在工具仍运行时，因十分钟超时取消任务 | [#3606](https://github.com/netease-youdao/LobsterAI/pull/3606)：八个 IM 通道改为检查运行状态、进度重置计时并退避重试 |
| **高：中断恢复** | 跨子任务轮次的进程中断可能导致桌面持续等待停止确认、反复告警 | [#3605](https://github.com/netease-youdao/LobsterAI/pull/3605)：补齐中断记录、清理匹配停止标记并降低重复告警 |
| **中：订阅与支付状态** | iOS 同步中与待 Apple 批准状态混淆；退款审核信息共享选项影响购买流程；Android 部分扣款、退款与升级结果提示不清 | [#3610](https://github.com/netease-youdao/LobsterAI/pull/3610) · [#3614](https://github.com/netease-youdao/LobsterAI/pull/3614) · [#3603](https://github.com/netease-youdao/LobsterAI/pull/3603) |
| **中：预览连续性** | 会话缓存淘汰可能清除仍有打开预览标签的产物数据 | [#3602](https://github.com/netease-youdao/LobsterAI/pull/3602)：保留存在打开预览的会话产物 |
| **中：移动审批受限** | 长命令可能触发不必要的桌面审批要求 | [#3609](https://github.com/netease-youdao/LobsterAI/pull/3609)：按服务端能力扩大载荷限制 |
| **较低：展示与业务一致性** | Android 员工折扣未显示；鸿蒙在线开票范围与其他端不一致 | [#3608](https://github.com/netease-youdao/LobsterAI/pull/3608) · [#3611](https://github.com/netease-youdao/LobsterAI/pull/3611) |
| **较低：交互与诊断体验** | 提问回答后占用过多空间、失败菜单错位或复制不便 | [#3617](https://github.com/netease-youdao/LobsterAI/pull/3617) · [#3604](https://github.com/netease-youdao/LobsterAI/pull/3604) |

**验证信号**：PR 摘要报告了较明确的测试覆盖，例如 #3617 的 Android 1,082 项和鸿蒙 1,098 项测试通过，#3605 的 474 项测试通过，#3604 包含 Android 单测及真机交互验证。这些是积极的质量信号，但不能相加为项目独立测试总数，也不能替代发布后回归监控。  
[验证记录 #3617](https://github.com/netease-youdao/LobsterAI/pull/3617) · [#3605](https://github.com/netease-youdao/LobsterAI/pull/3605) · [#3604](https://github.com/netease-youdao/LobsterAI/pull/3604)

## 5. 功能请求与路线图信号

本窗口没有可引用的用户功能请求 Issue，以下判断来自实现型 PR，而非已确认的官方路线图。

- **明确的近期方向：插件化与可配置工作台。** Computer Use 内置化、运行时能力发现、PDF 独立插件和详情显示偏好构成连续的实现链，可能成为后续版本的重要内容；前提是确认相关关闭 PR 已合并并进入发布分支。  
  [#3612](https://github.com/netease-youdao/LobsterAI/pull/3612) · [#3607](https://github.com/netease-youdao/LobsterAI/pull/3607) · [#3601](https://github.com/netease-youdao/LobsterAI/pull/3601) · [#3615](https://github.com/netease-youdao/LobsterAI/pull/3615)

- **待评审方向：TrustedRouter BYOK 接入。** 这是快照中唯一开放 PR，拟在 OpenRouter 之外增加模型供应商选择。尚无足够评审信息判断接纳概率或发布时间。  
  [#3613](https://github.com/netease-youdao/LobsterAI/pull/3613)

## 6. 用户反馈摘要

**没有 Issue 评论原文，无法提炼可核验的真实用户评价，也不能判断满意度。** 从修复说明只能间接识别以下使用摩擦：

- **长时间委托执行**：用户需要 IM 中的工具任务持续运行，而不是被固定超时终止。  
  [#3606](https://github.com/netease-youdao/LobsterAI/pull/3606)
- **多会话、多文档办公**：切换会话时希望预览保留，覆盖交付文件时希望原件可追溯。  
  [#3602](https://github.com/netease-youdao/LobsterAI/pull/3602) · [#3599](https://github.com/netease-youdao/LobsterAI/pull/3599)
- **移动端控制桌面任务**：需要在手机上完成复杂审批，并便捷复制失败诊断。  
  [#3609](https://github.com/netease-youdao/LobsterAI/pull/3609) · [#3604](https://github.com/netease-youdao/LobsterAI/pull/3604)
- **购买决策的清晰度与自主性**：订阅同步、支付失败和退款审核共享应有明确且不混淆的状态表达。  
  [#3610](https://github.com/netease-youdao/LobsterAI/pull/3610) · [#3614](https://github.com/netease-youdao/LobsterAI/pull/3614) · [#3603](https://github.com/netease-youdao/LobsterAI/pull/3603)

## 7. 待处理积压

- **唯一可见待处理项：TrustedRouter 接入。** #3613 于 12 月 28 日创建，仍开放；截至报告日期仅约一天，**不应标为长期积压**。建议维护者明确评审结论，并核对供应商配置、密钥处理、兼容性及隐私说明。  
  [PR #3613](https://github.com/netease-youdao/LobsterAI/pull/3613)

- **长期未响应事项：数据不足，无法识别。** 当前仅提供近期 PR 和零条 Issue，不能据此断言仓库没有历史积压。健康度跟踪还需结合完整的开放 Issue、PR 及评审时间数据。  
  [开放 Issues](https://github.com/netease-youdao/LobsterAI/issues?q=is%3Aissue%20is%3Aopen) · [开放 PR](https://github.com/netease-youdao/LobsterAI/pulls?q=is%3Apr%20is%3Aopen)

---

**健康度结论**：本窗口的积极信号是功能推进集中、修复覆盖关键执行链路、多个 PR 提供了具体测试依据；主要观察盲区是合并状态、发布归属、社区反馈及实际回归率。近期应优先确认文件原件保护、长任务连续性和停止恢复三类修复是否进入可用版本。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-12-29

> 数据范围：所提供的过去 24 小时 GitHub 更新记录，不代表仓库全部历史状态。  
> 项目地址：[moltis-org/moltis](https://github.com/moltis-org/moltis)

## 1. 今日速览

今日 Moltis 记录到 **1 条新建 Issue、0 条 PR 更新、0 个新版本**，按更新数量看活跃度较低。唯一新增议题是网关优雅关闭：用户希望在 Docker 或 systemd 环境停止网关时，先完成已接受的 Agent 工作与持久化写入，避免中断处理。该请求目前为 Open，暂无评论或点赞，尚未出现讨论热度或实现承诺。今日未观察到交付层面的增量，但出现了面向部署可靠性的新需求信号；仅凭单日数据，无法判断项目长期健康度。[项目仓库](https://github.com/moltis-org/moltis) · [Issue #1429](https://github.com/moltis-org/moltis/issues/1429)

## 2. 项目进展

- **暂无可确认的代码交付进展。** 所提供数据中没有 PR 更新，也没有合并或关闭记录，因此无法确认今日推进了哪些功能或修复。可见进展主要停留在需求提出阶段，不能将新 Issue 视为已进入开发或已完成。[项目 PR 列表](https://github.com/moltis-org/moltis/pulls)
- **新增网关关闭流程改进议题。** #1429 将关注点放在停止服务前排空活跃 Agent 工作、完成持久化写入，属于生命周期管理与运行可靠性方向。[Issue #1429](https://github.com/moltis-org/moltis/issues/1429)

## 3. 社区热点

### #1429：网关关闭前排空已接受的工作

- **状态与互动：** Open；由 `leni8ec` 今日创建；评论 **0**，👍 **0**。
- **核心诉求：** 在 Docker 或 systemd 中停止网关时，不打断网关已经接受的工作，并在退出前妥善完成持久化写入。
- **分析：** 这是今日唯一可见议题，而非已有高热度讨论。它反映出用户对服务停止行为的可预测性、后台任务完整性及数据落盘保障的关注。
- **相关背景：** 提案提及 #939、#940 为相关工作，但当前数据未提供其内容或状态，不能判断已有实现覆盖了多少需求。

链接：[Issue #1429](https://github.com/moltis-org/moltis/issues/1429) · [相关 #939](https://github.com/moltis-org/moltis/issues/939) · [相关 #940](https://github.com/moltis-org/moltis/issues/940)

## 4. Bug 与稳定性

今日未提供明确标记为 Bug 的新增报告，也没有可确认的崩溃或回归记录。唯一稳定性相关事项如下：

| 事项 | 严重程度判断 | 当前状态 | Fix PR |
|---|---|---|---|
| 停止网关时，用户希望先完成活跃 Agent 工作与持久化写入 | **待评估**：涉及任务完整性和持久化可靠性，但摘要未提供可复现故障或实际损失证据 | 以功能请求形式提出，尚无评论 | 所提供数据中未见 |

来源：[Issue #1429](https://github.com/moltis-org/moltis/issues/1429)

**判断边界：** 该议题提示了关闭流程可能存在的可靠性风险，但不能据此认定已经发生数据丢失、任务损坏或高严重度故障。

## 5. 功能请求与路线图信号

### 优雅关闭：等待活跃工作与持久化写入完成

- **需求方向：** 让网关关闭不仅是停止进程，还能对已接受工作及待完成写入进行有序收尾。
- **适用场景：** Docker 容器停止、systemd 服务停止等部署运维操作。
- **路线图信号：** 体现出用户对长期运行和可运维性的要求，值得与提案引用的已有工作一并评估。
- **下一版本可能性：** **暂无足够依据判断。** 当前未见关联实现 PR、维护者回复、里程碑或版本承诺。

来源：[Issue #1429](https://github.com/moltis-org/moltis/issues/1429)

## 6. 用户反馈摘要

今日没有 Issue 评论可供提炼；以下仅来自提案正文摘要，不代表社区共识：

| 维度 | 可确认的反馈 |
|---|---|
| 使用场景 | 用户希望在 Docker 或 systemd 环境中停止 Moltis 网关 |
| 核心痛点 | 希望停止操作不会打断网关已经接受的工作 |
| 期望行为 | 退出前排空活跃 Agent 工作，并完成持久化写入 |
| 满意度信号 | 暂无明确满意度评价，也没有其他用户评论佐证问题覆盖面 |

来源：[Issue #1429](https://github.com/moltis-org/moltis/issues/1429)

## 7. 待处理积压

**当前数据不足以识别长期未响应的重要 Issue 或 PR。** #1429 为今日新建，不应归类为长期积压；#939、#940 仅被引用，缺少创建时间、最近互动及处理状态。

维护者近期可关注：

- **对 #1429 做初步分诊：** 明确预期关闭语义、影响范围，以及是否需要补充复现步骤或日志。[Issue #1429](https://github.com/moltis-org/moltis/issues/1429)
- **核对关联工作边界：** 确认 #939、#940 与本提案的关系，避免重复建设，并识别尚未覆盖的关闭流程需求。[Issue #939](https://github.com/moltis-org/moltis/issues/939) · [Issue #940](https://github.com/moltis-org/moltis/issues/940)

---

**健康度小结：** 今日呈现“低活动量、无可见交付、新增可靠性需求”的状态。后续最值得观察的是 #1429 是否获得维护者响应、明确验收标准并关联实现 PR；现阶段不能将其视为已排期功能。[跟踪 #1429](https://github.com/moltis-org/moltis/issues/1429)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报｜2026-12-29

> **数据口径**：基于提供的过去 24 小时更新记录，不代表仓库全量状态。项目名称沿用 CoPaw，但条目指向 `agentscope-ai/QwenPaw`，下文链接据此生成。Issue 评论正文及 PR 评论数未提供，因此讨论分析主要依据标题、摘要与已知评论数量。

## 1. 今日速览

过去 24 小时共记录 **6 条 Issue 更新、7 条 PR 更新**，其中 6 个 PR 待合并，1 个 PR 已关闭，暂无新 Release。开发活动集中在**沙箱安全、模型能力适配、会话故障恢复，以及控制台管理体验**，整体活跃度较高，但现有数据不足以判断相较历史是否增长。沙箱访问控制与音频兼容问题均已有对应修复 PR，体现了较快的响应；不过它们仍处于待合并状态，尚不能视为已交付修复。今日唯一关闭的 PR 是版本号调整，**没有足够证据确认已完成实质功能合并**。[PR 列表](https://github.com/agentscope-ai/QwenPaw/pulls)

## 2. 项目进展

### 已关闭：推进版本号调整，但不等于正式发布

- **[#9541：版本号调整至 2.3.2b1](https://github.com/agentscope-ai/QwenPaw/pull/9541)**  
  该 PR 已关闭，但数据未提供是否合并，摘要也未列出有效更新内容。因此只能确认存在版本号调整活动，不能据此宣布 `2.3.2b1` 已正式发布，也无法说明破坏性变更或迁移要求。

### 待合并：主要进展仍在修复与评审阶段

| 方向 | 进展与价值 | 状态 |
|---|---|---|
| 沙箱访问控制 | 修复系统只读目录下 `deny_paths` 不生效，补齐配置与实际权限之间的偏差。[#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539) | OPEN |
| 沙箱启动隔离 | 将 Landlock 启动器移出共享临时存储，并调整策略传递、临时目录隔离和进程清理。[#9531](https://github.com/agentscope-ai/QwenPaw/pull/9531) | OPEN |
| 音频兼容 | 尊重 `supports_audio=false`，识别 `input_audio` 拒绝错误，避免历史音频持续阻断会话。[#9538](https://github.com/agentscope-ai/QwenPaw/pull/9538) | OPEN |
| 模型故障恢复 | 改善失效会话模型配置的报错与恢复指引，同时保留“不静默切换供应商”的约束。[#9529](https://github.com/agentscope-ai/QwenPaw/pull/9529) | OPEN |
| 控制台体验 | 统一设置与资源管理流程，涉及 MCP 编辑、渠道错误归属及技能安装取消等场景。[#9533](https://github.com/agentscope-ai/QwenPaw/pull/9533) | OPEN |

**进展判断**：修复方案已覆盖多个关键故障点，但今天的主要推进是“形成待合并方案”，而非“完成用户可用交付”。

## 3. 社区热点

当前 Issue 讨论量较为分散：**5 条各有 2 条评论，1 条有 1 条评论，全部为 0 个 👍**，没有明显领先的高热度议题。PR 评论数缺失，不能进行跨 Issue、PR 的热度排名。

- **安全配置是否真正生效**：[#9537](https://github.com/agentscope-ai/QwenPaw/issues/9537)，2 条评论。用户关注的不只是“只读”，而是显式禁止读取的路径是否确实不可访问，涉及对安全边界的信任。
- **会话能否从不兼容内容中恢复**：[#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536)，2 条评论。一次音频内容进入历史后可能持续触发错误，反映用户对会话韧性的诉求。
- **上下文成本与配置可控性**：[#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540)，2 条评论。报告称工具说明与系统提示重复注入，每请求固定增加约 5.3K 字符，同时用户配置无法覆盖模型实际看到的 schema。
- **“显示可用”与“实际可用”一致性**：[#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535)，2 条评论。自定义供应商通过连接测试，却无法保存为决策模型，暴露了配置流程前后校验不一致的问题。

## 4. Bug 与稳定性

以下为依据影响范围、可恢复性及安全边界作出的**分析性优先级**，并非官方严重等级。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高：安全边界** | 系统只读目录的子路径可能不受 `deny_paths` 约束；报告在 `v2.3.1` 和 `2.3.2b1` 均可复现。[#9537](https://github.com/agentscope-ai/QwenPaw/issues/9537) | 已有 [#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539)，待合并 |
| **高：会话持续不可用** | `supports_audio=false` 被忽略，历史音频被反复发送，且错误码 3209 未被识别，导致会话持续失败。[#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536) | 已有 [#9538](https://github.com/agentscope-ai/QwenPaw/pull/9538)，待合并 |
| **中高：代码执行挂起** | Windows 代码模式中，Python 子进程继承 worker 标准输入后可能挂起，影响自动化任务完成。[#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530) | 所给数据未见对应 fix PR |
| **中：配置流程阻断** | 自定义 OpenAI 兼容供应商的决策模型显示可用，但保存时报 `unsupported_provider`。[#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535) | 所给数据未见对应 fix PR |
| **中：上下文开销与配置失效** | `recall_history` 规范重复注入，且 `BuiltinToolConfig.description` 无法覆盖模型可见说明；约 5.3K 字符为报告者估算，不能直接等同于 token 数。[#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540) | 所给数据未见对应 fix PR |
| **低至中：消息展示错误** | Telegram 的 Markdown 链接标签包含行内代码时，标识符被内部占位符替换；发送和最终流式编辑均受影响。[#9542](https://github.com/agentscope-ai/QwenPaw/issues/9542) | 所给数据未见对应 fix PR |

此外，[#9531](https://github.com/agentscope-ai/QwenPaw/pull/9531) 涉及沙箱启动链路加固，值得重点审查，但不能据此认定已发生安全事件。

## 5. 功能请求与路线图信号

本批 Issue 全部属于缺陷报告，**没有明确的独立新功能请求**。从开放 PR 可观察到以下方向，但不构成版本承诺：

- **设置与资源管理整合**：[#9533](https://github.com/agentscope-ai/QwenPaw/pull/9533) 是明确的产品体验方向，覆盖多个控制台入口；标记为 XXXL，需关注跨流程回归。
- **官方插件包扩展**：[#9532](https://github.com/agentscope-ai/QwenPaw/pull/9532) 拟将 CoBranch Live 加入官方 bundle。摘要仍是模板，具体能力、依赖和兼容性尚不清楚。
- **模型配置可解释、故障可恢复**：[#9529](https://github.com/agentscope-ai/QwenPaw/pull/9529) 表明项目在补齐错误可见性与恢复指引，并兼顾 cron/heartbeat 等无人值守场景。
- **近期候选修复**：已有小型对应 PR 的沙箱权限问题和音频兼容问题，是较明确的近期修复候选，但是否进入下一版本仍取决于评审与合并。[#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539) · [#9538](https://github.com/agentscope-ai/QwenPaw/pull/9538)

## 6. 用户反馈摘要

**未提供评论正文，以下是从 Issue 报告中提炼的痛点，不是评论原话或满意度调查。**

- **配置需要可信**：禁止读取的目录仍可读、禁用音频仍发送音频、模型测试可用却无法保存，都说明用户期待“配置声明、校验结果、实际运行”一致。[#9537](https://github.com/agentscope-ai/QwenPaw/issues/9537) · [#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536) · [#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535)
- **长期会话需要成本可控、错误可恢复**：重复提示增加固定上下文负担；不兼容音频则可能让历史记录持续阻断后续交互。[#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540) · [#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536)
- **桌面与渠道体验仍有细节缺口**：Windows 子进程挂起影响代码执行，Telegram 标识符丢失影响技术信息传递。[#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530) · [#9542](https://github.com/agentscope-ai/QwenPaw/issues/9542)

现有材料没有明确的正向满意反馈，不宜将缺陷报告样本泛化为整体用户满意度。

## 7. 待处理积压

**无法识别长期未响应积压**：所列条目均创建于 12 月 28—29 日，且缺少维护者回复与历史等待时间。建议将以下条目列为近期跟踪项，而非标记为长期积压：

1. **优先完成沙箱修复评审及验证**：关注权限策略与启动隔离两组改动的兼容性。[#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539) · [#9531](https://github.com/agentscope-ai/QwenPaw/pull/9531)
2. **为尚无对应修复的阻断问题明确负责人**：Windows 挂起和决策模型保存失败直接影响核心工作流。[#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530) · [#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535)
3. **补齐大型 PR 的说明与验收范围**：控制台整合需要清晰回归清单，插件扩展需要补充实际功能及安全、兼容性信息。[#9533](https://github.com/agentscope-ai/QwenPaw/pull/9533) · [#9532](https://github.com/agentscope-ai/QwenPaw/pull/9532)
4. **澄清版本交付状态**：明确版本号 PR 是合并还是直接关闭，以及与 Release 的对应关系，避免用户误判修复可用性。[#9541](https://github.com/agentscope-ai/QwenPaw/pull/9541)

**健康度结论**：项目呈现出积极的修复响应和持续的体验建设，但安全边界、会话恢复及平台兼容仍有待处理缺口。下一步最值得观察的是关键修复能否完成评审、回归验证并进入可追踪的正式交付。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-29｜统计范围：所提供的过去 24 小时 GitHub 更新**

> 数据说明：本期有 1 条 Issue、24 条 PR 更新，其中仅提供了 20 条 PR 的明细；全部处于 Open 状态。PR 评论数为 `undefined`，不能视为 0，也无法据此判断讨论热度。以下功能与修复均为**待合并提案**，不代表已进入主分支或正式版本。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **24 条 PR、1 条 Issue 更新，无 PR 合并/关闭，无新版本发布**，呈现“提交活跃、交付效果尚待确认”的状态。已展示的 20 条 PR 中，17 条为修复、3 条为功能新增，工作重点明显偏向配置迁移、消息投递与工具可靠性。安全方面，自动化依赖公告扫描失败 Issue 被标记为 `security`、`risk:high`，同时有两项 Firejail 沙箱启动兼容性修复待审。整体看，维护与改进活动较活跃，但安全告警处置、修复合入与回归验证仍是判断项目健康度的关键。

相关入口：[安全扫描 Issue #13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798) · [项目 PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)

## 2. 项目进展

### 已交付进展：本窗口无合并或关闭记录

本期没有可确认的已合入成果，因此不能将以下改动计为已上线能力。项目的主要进展体现在**修复方案与功能实现已提交，进入待审阶段**。

| 方向 | 待合并进展 | 对项目的意义 |
|---|---|---|
| Web 对话体验 | [#13823：活动对话中排队追加纯文本消息](https://github.com/zeroclaw-labs/zeroclaw/pull/13823) | 允许用户不取消当前轮次即可安排后续输入，并区分草稿与显式队列 |
| 用量可观测性 | [#13822：展示缓存报告覆盖情况与 reasoning tokens](https://github.com/zeroclaw-labs/zeroclaw/pull/13822) | 改善缓存命中率与 token 用量的解释准确性 |
| 跨会话检索 | [#13804：新增 `sessions_search`](https://github.com/zeroclaw-labs/zeroclaw/pull/13804) | 通过会话全文索引查找历史内容，减少逐份读取对话记录的需求 |
| 企业消息通道 | [#13814：钉钉投递改用 Open API](https://github.com/zeroclaw-labs/zeroclaw/pull/13814) | 修复定时公告依赖会过期的会话 Webhook、导致消息丢失的问题 |
| 配置升级可靠性 | [#13813：迁移后路由指向规范 provider alias](https://github.com/zeroclaw-labs/zeroclaw/pull/13813)、[#13815：agent brain 归入规范 provider family](https://github.com/zeroclaw-labs/zeroclaw/pull/13815) | 减少 V2→V3 升级后的引用与归类错误 |

**进展判断：**本期更接近一次集中补齐边界条件的维护周期，而非已完成的功能交付；当前数据不足以量化完成比例或实际稳定性提升。

## 3. 社区热点

**无法建立“评论最多”或“反应最多”的有效排名。**所展示 PR 的评论数缺失，👍 均为 0；唯一 Issue 评论为 0、👍 为 0。以下按主题聚集度与潜在影响列出关注点，不代表实际讨论热度。

- **V2→V3 迁移成为集中修复主题。**飞书 cron 投递目标、访问控制迁移，以及 provider 命名规范化均有修复提案，反映升级后配置语义一致性是当前维护重点。  
  相关：[飞书投递迁移 #13817](https://github.com/zeroclaw-labs/zeroclaw/pull/13817) · [飞书 `allowed_users` 迁移 #13816](https://github.com/zeroclaw-labs/zeroclaw/pull/13816) · [provider 路由 #13813](https://github.com/zeroclaw-labs/zeroclaw/pull/13813)

- **后台任务“执行成功但用户未收到”值得优先关注。**钉钉 PR 明确描述任务显示 `ok`、生成了内容，但私聊收不到消息；另有飞书心跳目标兼容性修复，说明消息投递链路存在多处边界问题。  
  相关：[钉钉 #13814](https://github.com/zeroclaw-labs/zeroclaw/pull/13814) · [飞书心跳 #13820](https://github.com/zeroclaw-labs/zeroclaw/pull/13820)

- **个人助手向连续交互和历史检索增强。**对话追加队列与跨会话搜索分别改善“当前任务进行中如何补充要求”和“如何找回历史上下文”的体验。  
  相关：[对话队列 #13823](https://github.com/zeroclaw-labs/zeroclaw/pull/13823) · [历史会话搜索 #13804](https://github.com/zeroclaw-labs/zeroclaw/pull/13804)

## 4. Bug 与稳定性

> 除安全 Issue 的 `risk:high` 为已有标签外，下表优先级均为基于摘要的分析判断，不等同于官方定级。所有 fix PR 均仍 Open。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：安全告警待核实** | 自动化 Advisory 扫描失败，摘要列出 10 个 RUSTSEC 公告编号；受影响依赖、可达性及实际风险未提供 | [Issue #13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798)；已给数据未显示对应修复 PR |
| **高：沙箱调用不可用** | Firejail 包装器使用不受支持的 `--nowheel`；临时 home 参数 `--private=home` 也可能导致启动失败 | 已有 [#13809](https://github.com/zeroclaw-labs/zeroclaw/pull/13809)、[#13810](https://github.com/zeroclaw-labs/zeroclaw/pull/13810)；不应据此推断存在沙箱逃逸 |
| **高：消息静默丢失** | 钉钉定时公告任务成功但消息未送达，问题不易从任务状态发现 | 已有 [#13814](https://github.com/zeroclaw-labs/zeroclaw/pull/13814) |
| **中高：认证恢复不完整** | 交互式 OIDC 重新登录跳过托管设备证书重新签发步骤 | 已有 [#13821](https://github.com/zeroclaw-labs/zeroclaw/pull/13821) |
| **中高：迁移后访问控制语义** | V2 飞书 `allowed_users` 未经过预期的 peer group 转换；是否造成权限扩大，摘要不足以判断 | 已有 [#13816](https://github.com/zeroclaw-labs/zeroclaw/pull/13816) |
| **中：迁移后投递与模型配置异常** | 飞书 cron 指向错误目标；agent brain 与路由未按规范 provider 名称处理 | 已有 [#13817](https://github.com/zeroclaw-labs/zeroclaw/pull/13817)、[#13815](https://github.com/zeroclaw-labs/zeroclaw/pull/13815)、[#13813](https://github.com/zeroclaw-labs/zeroclaw/pull/13813) |
| **中：记忆恢复解析错误** | 笔记正文中类似条目标题的行可能被误解析为新记忆，影响恢复结果完整性 | 已有 [#13811](https://github.com/zeroclaw-labs/zeroclaw/pull/13811) |
| **中：通道与传输边界问题** | 飞书心跳目标不被接受；ACP 失败轮次保留被拒绝的视频标记；WebSocket 重试中的拨号地址数量控制需修正 | 已有 [#13820](https://github.com/zeroclaw-labs/zeroclaw/pull/13820)、[#13818](https://github.com/zeroclaw-labs/zeroclaw/pull/13818)、[#13808](https://github.com/zeroclaw-labs/zeroclaw/pull/13808) |
| **中低：Git 工具输出失真** | `status` 返回错误路径、`diff` 无法保留带空格路径、`log` 截断含 `\|` 的提交标题 | 已有 [#13806](https://github.com/zeroclaw-labs/zeroclaw/pull/13806)、[#13807](https://github.com/zeroclaw-labs/zeroclaw/pull/13807)、[#13805](https://github.com/zeroclaw-labs/zeroclaw/pull/13805) |
| **低：搜索文本展示异常** | DuckDuckGo 标题与摘要中的 HTML 实体未解码 | 已有 [#13812](https://github.com/zeroclaw-labs/zeroclaw/pull/13812) |
| **工程检查阻塞** | 启用特定插件特性时，测试依赖声明被 `cargo deny check bans` 判定为 wildcard | 已有 [#13803](https://github.com/zeroclaw-labs/zeroclaw/pull/13803) |

本期未提供明确的崩溃报告，也不足以确认上述问题是否均为近期引入的回归。

## 5. 功能请求与路线图信号

本期唯一 Issue 是自动化安全告警，**没有独立的用户功能请求记录**。功能方向主要来自以下已提交实现：

| 路线图信号 | 预期价值 | 下一版本判断 |
|---|---|---|
| [对话追加队列 #13823](https://github.com/zeroclaw-labs/zeroclaw/pull/13823) | 支持长任务中的连续交互，降低取消当前轮次的需要 | 已有实现提案；未合并，不能确认发布安排 |
| [缓存覆盖与 reasoning tokens 展示 #13822](https://github.com/zeroclaw-labs/zeroclaw/pull/13822) | 让资源使用数据更准确、可解释 | 涉及 Web、gateway、配置及文档，需关注跨层一致性 |
| [跨会话搜索 #13804](https://github.com/zeroclaw-labs/zeroclaw/pull/13804) | 增强助手查找历史信息的能力 | 已进入 PR 阶段，但暂无里程碑或发布时间依据 |

总体方向是：**增强持续交互、历史信息检索与用量透明度，同时修补基础可靠性。**

## 6. 用户反馈摘要

**本期无法从 Issue 评论提炼真实用户评价。**唯一 Issue 来自机器人且无评论，PR 也未提供评论正文，因此不能判断用户满意度或社区共识。

PR 描述提供了以下具体使用场景，但应与用户评论区分：

- **定时提醒必须真正送达。**钉钉任务“状态成功但收不到消息”表明，仅有执行成功状态不足以代表端到端任务完成。来源：[PR #13814](https://github.com/zeroclaw-labs/zeroclaw/pull/13814)。
- **版本升级应保留原配置语义。**飞书投递目标与访问控制迁移修复，体现配置升级需要同时保证可用性和权限一致性。来源：[PR #13817](https://github.com/zeroclaw-labs/zeroclaw/pull/13817)、[PR #13816](https://github.com/zeroclaw-labs/zeroclaw/pull/13816)。
- **工具返回值需要忠实反映原始内容。**Git 路径与提交标题解析修复，有助于避免智能体基于错误输出继续操作。来源：[PR #13806](https://github.com/zeroclaw-labs/zeroclaw/pull/13806)、[PR #13807](https://github.com/zeroclaw-labs/zeroclaw/pull/13807)、[PR #13805](https://github.com/zeroclaw-labs/zeroclaw/pull/13805)。

## 7. 待处理积压

### 尚无证据确认“长期未响应”

已展示条目创建于 12 月 28—29 日，时间跨度较短；也缺少完整评审、分配与历史活动数据。因此，不能将其标记为长期积压。**24 条是本窗口内更新且仍开放的 PR 数，不是仓库总积压量。**

建议维护者优先跟进：

1. **安全扫描告警闭环**：明确受影响依赖、风险判断、负责人及修复计划。  
   [Issue #13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798)

2. **高影响修复评审与验证**：优先核验沙箱能否正常启动，以及钉钉定时消息是否端到端送达。  
   [PR #13809](https://github.com/zeroclaw-labs/zeroclaw/pull/13809) · [PR #13810](https://github.com/zeroclaw-labs/zeroclaw/pull/13810) · [PR #13814](https://github.com/zeroclaw-labs/zeroclaw/pull/13814)

3. **迁移修复联合回归**：将飞书投递、访问控制和 provider 引用纳入同一套 V2→V3 迁移验证，避免分别合入后仍存在组合问题。  
   [PR #13816](https://github.com/zeroclaw-labs/zeroclaw/pull/13816) · [PR #13817](https://github.com/zeroclaw-labs/zeroclaw/pull/13817) · [PR #13813](https://github.com/zeroclaw-labs/zeroclaw/pull/13813) · [PR #13815](https://github.com/zeroclaw-labs/zeroclaw/pull/13815)

**健康度结论：贡献活跃，修复覆盖面较广；但本窗口尚无合入交付，安全告警也未见处置闭环。下一观察重点应是高影响修复的评审、合并和验证结果，而非仅看 PR 数量增长。**

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*