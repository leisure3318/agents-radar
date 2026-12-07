# OpenClaw 生态日报 2026-12-07

> Issues: 70 | PRs: 80 | 覆盖项目: 13 个 | 生成时间: 2026-12-07 03:00 UTC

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
**日期：2026-12-07｜仓库：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> **统计口径**：基于所提供的过去 24 小时数据。Issue 明细仅覆盖 70 条中的 50 条；PR 明细所标注的 `CLOSED` 未区分“已合并”与“未合并关闭”，因此下文不将其直接视为已交付。Release 正文存在截断，且未提供评论原文，相关结论均限于可见信息。

## 1. 今日速览

- 项目保持**高活跃度**：过去 24 小时有 **70 条 Issue 更新**，其中新开/活跃 56 条、关闭 14 条；另有 **80 条 PR 更新**，其中待合并 58 条、已合并/关闭 22 条。上述数字反映更新量，不代表净新增或净积压。
- 今日数据包含新版本 **[v2026.12.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.4)**，可确认的核心变化是加强共享聊天中断恢复时的身份与权限隔离。
- 开发重点集中在**消息可靠性、会话状态一致性、模型接入和移动端交互**，例如 [ACP 断线恢复](https://github.com/openclaw/openclaw/pull/214393)、[Moonshot CN 引导配置](https://github.com/openclaw/openclaw/pull/214381)均已有修复 PR。
- 健康度呈现“**修复响应积极，但关键稳定性风险仍未收敛**”：可见未关闭问题中包括 macOS 无界面启动、Kimi 开箱不可用等 P0，以及语音咨询失败、子代理完成后消息未回复等 P1；详见 [#214279](https://github.com/openclaw/openclaw/issues/214279)、[#214330](https://github.com/openclaw/openclaw/issues/214330)。

## 2. 版本发布

### [v2026.12.4 — openclaw 2026.12.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.4)

**已确认的更新**

- **共享聊天重启恢复更安全**：当原始请求者身份未保存、且会话已有其他参与者加入时，中断任务不再以会话所有者权限继续执行。该变化降低了恢复执行时误用所有者权限的风险，关联 [#212137](https://github.com/openclaw/openclaw/issues/212137)。
- **模型权限覆盖聊天之外的路径**：可见 Release 标题为 “Model permissions apply beyond chat”，但后续正文被截断，无法确认具体涉及哪些工具、入口及兼容性变化。应以[完整发布说明](https://github.com/openclaw/openclaw/releases/tag/v2026.12.4)为准。
- **macOS 自动更新分发仍有待办**：更新稳定版 Sparkle appcast 的 [PR #214439](https://github.com/openclaw/openclaw/pull/214439)仍为 OPEN，拟发布 universal、arm64、x86_64 对应订阅信息。版本已发布不意味着所有客户端均已可通过应用内更新发现它。

**破坏性变更与迁移注意事项**

- 当前摘录**未展示明确的破坏性变更或迁移指令**，不能据此断言不存在。
- 共享会话使用者应检查重启后待恢复任务；安全策略收紧后，不应再依赖“缺失请求者身份时以所有者身份继续”的旧行为。依据：[恢复权限修复](https://github.com/openclaw/openclaw/issues/212137)。
- 升级前建议备份配置和状态数据，升级后实测 Gateway 健康状态，而非只看安装成功提示：当前仍有[安装验证误报成功](https://github.com/openclaw/openclaw/issues/214376)及[数据库 schema 预检失败](https://github.com/openclaw/openclaw/issues/214403)报告；这些报告不等于已证实影响 v2026.12.4。

## 3. 项目进展

### 今日关闭的重要 PR

以下仅确认“已关闭”，**是否合并、是否进入发布版本需进一步核实**。

| PR | 拟解决的问题与价值 | 当前证据 |
|---|---|---|
| [#214397](https://github.com/openclaw/openclaw/pull/214397) | 修复紧凑聊天模型选择器中 Effort 滑块无法用鼠标点击、拖动的问题 | PR 与对应 [Issue #214340](https://github.com/openclaw/openclaw/issues/214340)均关闭 |
| [#214326](https://github.com/openclaw/openclaw/pull/214326) | 避免归档会话在目录刷新期间返回空历史，维护历史读取一致性 | PR 与对应 [Issue #214309](https://github.com/openclaw/openclaw/issues/214309)均关闭 |
| [#214428](https://github.com/openclaw/openclaw/pull/214428) | 关闭移动端模型选择器后恢复草稿输入焦点 | PR 已关闭，但 [Issue #214402](https://github.com/openclaw/openclaw/issues/214402)仍开放，闭环状态待确认 |

### 正在推进、尚未交付的关键工作

- **消息链路修复**：[ACP 缩进回复断线恢复 #214393](https://github.com/openclaw/openclaw/pull/214393)等待作者处理；[Discord 排队回复引用 #214432](https://github.com/openclaw/openclaw/pull/214432)已待维护者审阅。
- **模型接入修复**：Moonshot CN 同时存在 [#214381](https://github.com/openclaw/openclaw/pull/214381)与 [#214379](https://github.com/openclaw/openclaw/pull/214379)两个方案，前者待维护者审阅，后者等待作者处理。
- **安全加固**：[拒绝易受攻击的 pnpm 工具链 #214436](https://github.com/openclaw/openclaw/pull/214436)、[配对批准界面显示请求权限 #214438](https://github.com/openclaw/openclaw/pull/214438)均待维护者审阅。

**进展判断**：今日可见推进以修复和安全加固为主，而非大规模新能力交付。若干问题已形成“复现—PR—关闭”的处理链，但关键修复仍在评审队列，不能用 22 条“合并/关闭”推导出实际交付数量。

## 4. 社区热点

> 所展示 Issue 的最高评论数为 4，所有条目 👍 均为 0；PR 评论数为 `undefined`。因此这里的“热点”主要依据 Issue 评论数与影响范围，而非点赞或 PR 评论排名。

| 热点 | 可见热度 | 背后的诉求 |
|---|---:|---|
| [macOS 启动后无菜单栏、无窗口 #214279](https://github.com/openclaw/openclaw/issues/214279) | 4 条评论，P0 | 应用进程存活却无法操作，且常规重装无效；用户需要可恢复的启动流程和可诊断错误 |
| [MEMORY.md 未注入但不可观测 #213874](https://github.com/openclaw/openclaw/issues/213874) | 3 条评论 | 用户需要明确知道哪些记忆进入上下文，而非依赖隐蔽日志推断助手行为 |
| [命令型定时任务失败不告警 #214105](https://github.com/openclaw/openclaw/issues/214105) | 3 条评论 | 自动化必须做到“失败可见”，不能只有内部失败记录却没有配置好的通知 |
| [`/usage` 确认后意外应用 `off` #214290](https://github.com/openclaw/openclaw/issues/214290) | 3 条评论 | 命令菜单应区分“查询”和“修改”，避免默认选项造成静默配置变更 |
| [macOS 更新失败 #214263](https://github.com/openclaw/openclaw/issues/214263) | 3 条评论 | 安装与升级路径的可靠性仍是基础信任问题，不能被功能迭代掩盖 |

## 5. Bug 与稳定性

按现有优先级和影响程度排序。包含今日新报及今日仍活跃的问题；“未见 PR”仅指提供的数据中未展示。

| 严重程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P0** | [macOS 启动后无界面 #214279](https://github.com/openclaw/openclaw/issues/214279)：报告涉及 macOS 27.2.1 arm64，启动被待处理 Gateway 更新试运行流程中止 | **未见 fix PR**；需维护者审阅及现场复现 |
| **P0** | [Moonshot CN 引导后 Kimi 无法解析 #214330](https://github.com/openclaw/openclaw/issues/214330)：引导生成空 `models[]`，阻断开箱使用 | 有 OPEN PR：[ #214381](https://github.com/openclaw/openclaw/pull/214381)、[#214379](https://github.com/openclaw/openclaw/pull/214379) |
| **P1** | [Postgres Gateway 的 Talk 咨询失败 #214136](https://github.com/openclaw/openclaw/issues/214136)：报告在两个客户端上 5 次尝试均失败，错误要求数据库连接在 worker 中执行 | **未见 fix PR**；已有源码复现标签 |
| **P1** | [子代理完成回合期间 DM 消息未获回复 #214327](https://github.com/openclaw/openclaw/issues/214327)：涉及飞书私聊和回复交付 | **未见 fix PR**；待维护者审阅 |
| **P1** | [原生 acp-antigravity 每次工具调用都要求人工放行 #214387](https://github.com/openclaw/openclaw/issues/214387)：无人值守任务失败 | **未见 fix PR**；需产品与安全共同决策，不宜简单放宽授权 |
| **P2，修复 PR 标 P1** | [ACP 重连丢失缩进 Claude 回复 #214356](https://github.com/openclaw/openclaw/issues/214356) | [PR #214393](https://github.com/openclaw/openclaw/pull/214393) OPEN，等待作者 |
| **P2** | [Slack DM 防抖合并丢失富文本或前一条消息 #214355](https://github.com/openclaw/openclaw/issues/214355) | **未见 fix PR**；已有源码复现、可排队修复标签 |
| **P2** | [Telegram 表情反馈丢失或落入错误会话 #214409](https://github.com/openclaw/openclaw/issues/214409) | **未见 fix PR**；已有源码复现 |
| **P2** | [命令型 cron 非零退出不触发 failureAlert #214105](https://github.com/openclaw/openclaw/issues/214105)：报告称为 2026.11.10 回归 | **未见 fix PR** |
| **未标优先级** | [一次性提醒在静默时段结束后被视为过期而丢弃 #214443](https://github.com/openclaw/openclaw/issues/214443) | **未见 fix PR**；摘要描述已有隔离复现 |

另外两类“状态看起来正常、实际不正常”的缺陷值得优先处理：

- **安装成功假象**：[Gateway 已失败但验证仍成功 #214376](https://github.com/openclaw/openclaw/issues/214376)，已有 [PR #214434](https://github.com/openclaw/openclaw/pull/214434)，待维护者审阅。
- **运行状态假象**：[`session_state` 触发的活动回合在列表中显示未运行 #214412](https://github.com/openclaw/openclaw/issues/214412)，已有 OPEN [PR #214440](https://github.com/openclaw/openclaw/pull/214440)。

## 6. 功能请求与路线图信号

以下为基于 PR 状态的判断，**不是官方版本承诺**。

| 需求 | 当前推进 | 近期纳入判断 |
|---|---|---|
| [运行中的分步技能转入后台 #214429](https://github.com/openclaw/openclaw/issues/214429) | 已有 XL [PR #214437](https://github.com/openclaw/openclaw/pull/214437)，等待作者，带安全边界风险标签 | 产品价值明确，但涉及任务迁移、会话与权限，近期落地仍有较大不确定性 |
| [移动端恢复独立 Model / Effort 控件 #214419](https://github.com/openclaw/openclaw/issues/214419) | 已有 XL [PR #214421](https://github.com/openclaw/openclaw/pull/214421)，等待作者 | 反馈集中，已有实现；但交互方案仍需收敛 |
| [Sessions 页面支持可扫描列表、批量归档和人/群筛选 #214431](https://github.com/openclaw/openclaw/issues/214431) | 需产品决策，未见实现 PR | 属于中期信息架构信号，暂无近期交付依据 |
| [设置开关增加确认或撤销 #214085](https://github.com/openclaw/openclaw/issues/214085) | 需维护者审阅与产品决策 | 需求合理，但缺少具体实现 |
| [工具调用后 Hook 提供 requester #214404](https://github.com/openclaw/openclaw/issues/214404) | 未见 PR，需产品决策 | 反映插件审计和调用者身份传递需求，短期时间表不明 |

相较上述功能，已进入维护者审阅的小型修复更具近期合入条件，例如[配对权限展示](https://github.com/openclaw/openclaw/pull/214438)和[Discord 回复引用](https://github.com/openclaw/openclaw/pull/214432)；但仍不能确认会进入下一版本。

## 7. 用户反馈摘要

**未提供评论原文，以下从 Issue 正文摘要提炼，不作为评论引语或满意度调查结果。**

- **“任务完成不等于我收到结果。”** 飞书子代理完成后无法交付、Slack 入站内容损失、ACP 重连丢回复，说明多通道助手的核心痛点仍是端到端消息可靠性。依据：[飞书 #214327](https://github.com/openclaw/openclaw/issues/214327)、[Slack #214355](https://github.com/openclaw/openclaw/issues/214355)、[ACP #214356](https://github.com/openclaw/openclaw/issues/214356)。
- **“我需要知道助手到底在用什么上下文、是否仍在执行。”** MEMORY.md 注入不可见与运行状态误报，削弱了用户排障和监督代理的能力。依据：[#213874](https://github.com/openclaw/openclaw/issues/213874)、[#214412](https://github.com/openclaw/openclaw/issues/214412)。
- **“移动端不能为了紧凑牺牲高频操作。”** 模型列表空间不足、Effort 多一步访问、关闭选择器后失焦，反映用户希望移动端保留桌面级操作效率。依据：[#214391](https://github.com/openclaw/openclaw/issues/214391)、[#214419](https://github.com/openclaw/openclaw/issues/214419)、[#214402](https://github.com/openclaw/openclaw/issues/214402)。
- **“个人助手应支持持续对话和无人值守，但授权要可控。”** 后台技能需求与 ACP 每次人工批准的冲突，体现用户正从单轮聊天转向持续运行代理。依据：[#214429](https://github.com/openclaw/openclaw/issues/214429)、[#214387](https://github.com/openclaw/openclaw/issues/214387)。
- **缺少直接满意度证据**：当前样本偏向缺陷和需求反馈，不能从点赞为零或机器人提交活跃推断用户满意或不满意的总体比例。

## 8. 待处理积压

**数据不足以识别“长期未响应”事项**：可见记录大多创建于 12 月 6—7 日，且没有首次响应时间或完整历史。以下列为应重点跟踪的待办，而非长期陈旧积压。

| 建议关注项 | 维护动作 |
|---|---|
| [macOS P0 启动阻断 #214279](https://github.com/openclaw/openclaw/issues/214279) | 优先取得现场复现和更新试运行日志，确认恢复或回滚路径 |
| [Moonshot CN P0 #214330](https://github.com/openclaw/openclaw/issues/214330) | 统一 [#214381](https://github.com/openclaw/openclaw/pull/214381)与 [#214379](https://github.com/openclaw/openclaw/pull/214379)修复方案，减少重复评审 |
| [Postgres Talk P1 #214136](https://github.com/openclaw/openclaw/issues/214136) | 明确 worker/存储调用边界的修复负责人；当前已有较强复现证据 |
| [Slack 消息丢失 #214355](https://github.com/openclaw/openclaw/issues/214355) | 尽快进入修复队列，并覆盖富文本与普通消息的不同排列组合 |
| [MEMORY.md 可观测性 #213874](https://github.com/openclaw/openclaw/issues/213874) | 协调安全、产品与诊断输出设计，避免静默缺失上下文 |
| [移动端焦点问题 #214402](https://github.com/openclaw/openclaw/issues/214402) | 核对已关闭 [PR #214428](https://github.com/openclaw/openclaw/pull/214428)的处理结果，解释 Issue 仍开放的原因 |

### 总结

OpenClaw 今日展现出较强的缺陷发现和修复产出能力，但**评审吞吐、消息交付可靠性及发布后的可用性验证**仍是健康度关键。下一阶段最有价值的进展，不只是新增 PR，而是将 P0/P1、消息丢失和“成功状态误报”问题推进到可验证的发布闭环。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2026-12-07｜覆盖 13 个项目**

> **口径说明：**以下数字均为过去 24 小时的更新条目数，不代表净新增、总积压或社区总规模；`CLOSED` 不等于已合并。健康度为基于本次快照的定性评估，不是长期评级。NanoClaw、CoPaw 的条目链接与名义仓库路径存在差异，相关归属仍需核实。

## 1. 生态全景

本次样本合计有 **139 条 Issue 更新、185 条 PR 更新**，其中 OpenClaw 与 Hermes Agent 占全部更新量约 **77%**，开发活动明显集中于头部项目。生态当日工作的重心是**消息可靠性、权限一致性、会话状态与执行可观测性**，而非大规模新增功能。多会话委派、后台执行、定时任务与远程连接需求，表明用户正从单轮问答转向持续运行的助手工作流。与此同时，大量修复仍处于评审阶段；本次仅 OpenClaw 出现新版本，说明**贡献活跃不等于修复已经交付**。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 健康度与主要观察 |
|---|---:|---:|---|---|
| **OpenClaw** | **70** | **80** | **v2026.12.4** | 修复响应活跃、已有发布；但仍有 P0/P1、消息丢失及成功状态误报 |
| **Hermes Agent** | **50** | **50** | 无 | 高活跃、高评审压力；风险涉及资源隔离、配置保护与任务正确性 |
| **NanoBot** | 3 | 14 | 无 | WebUI 与多会话快速迭代；自循环防护、跨模型历史兼容需验证 |
| **CoPaw** | 9 | 11 | 无 | 修复提案较活跃；Windows/QQ、历史加载及 CI 故障报告值得优先核实 |
| **ZeroClaw** | 3 | 18 | 无 | 策略边界与评测质量加固明显；18 条 PR 全部开放，待验证落地 |
| **Moltis** | 0 | 10 | 无 | 安全修复集中提交，全部开放且由同一作者提交；需关注评审能力 |
| **NanoClaw** | 2 | 1 | 无 | 聚焦初始化与拒绝后会话恢复；尚无合并、发布闭环 |
| **LobsterAI** | 1 | 1 | 无 | 核心多轮对话阻断已有修复提案；尚待验收 |
| **IronClaw** | 1 | 0 | 无 | 仅见提供商接入需求，样本不足以评价整体健康度 |
| **PicoClaw** | 0 | 0 | 无 | 窗口内无活动，不能推断停滞或稳定 |
| **NullClaw** | 0 | 0 | 无 | 同上 |
| **TinyClaw** | 0 | 0 | 无 | 同上 |
| **ZeptoClaw** | 0 | 0 | 无 | 同上 |

**解读：**OpenClaw 的更新量最大；Hermes Agent 同样处于高强度开发期。其余活跃项目多数呈现“问题定位—提交修复”的输入增长，但合并、发布及用户验证证据较少。

## 3. OpenClaw 在生态中的定位

### 核心定位：覆盖面较广的多渠道、持续任务助手

从当日样本看，OpenClaw 同时覆盖聊天渠道、共享会话、子代理、定时任务、模型接入、移动端和 macOS 客户端，其工程复杂度来自**多个入口共享任务、身份与状态体系**。

### 相对优势

- **贡献输入与问题覆盖最强。**其 150 条 Issue/PR 更新约占样本总量 **46%**，分别为 Hermes Agent 的 1.4 倍 Issue 更新、1.6 倍 PR 更新。
- **具有可观察的发布动作。**本次唯一新版本已确认加强共享聊天重启恢复时的身份隔离；但不能据此认为当日其他修复均已进入版本。
- **反馈场景丰富。**Slack、Telegram、Discord、飞书、ACP 及原生客户端问题同时出现，有助于暴露跨渠道助手的真实边界。
- **权限治理开始覆盖完整执行生命周期。**共享任务恢复不再在请求者身份缺失时默认借用所有者权限，体现了对恢复执行安全的重视。

### 与同类的路线差异

| 对比对象 | 当日样本体现的主要差异 |
|---|---|
| **Hermes Agent** | OpenClaw 更突出多渠道消息与客户端一致性；Hermes 更突出 Desktop、Profile、远程连接和 Kanban 执行管理 |
| **NanoBot** | OpenClaw 侧重跨渠道持续运行；NanoBot 更集中于 WebUI 多会话工作台、聊天引用与任务委派 |
| **Moltis / ZeroClaw** | OpenClaw 的问题更多体现端到端产品可靠性；两者当日工作更集中于执行审批、访问边界、配置校验及底层治理 |
| **NanoClaw / LobsterAI** | OpenClaw 的可见场景更广；后两者本次围绕特定会话恢复或回合结算问题推进 |

**社区规模判断边界：**OpenClaw 在本窗口具有最高协作活动量，但缺少独立贡献者、活跃用户和下载量，不能直接认定用户规模最大。其可见 Issue 最高评论数为 4，NanoBot、Hermes 多为 0—1，说明当前差异主要是**活动量与议题覆盖**，而非已证明的讨论深度。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求与共性 |
|---|---|---|
| **端到端消息可靠性** | OpenClaw、Hermes、CoPaw、LobsterAI | 修复断线丢回复、适配器切换丢答案、投递失败取消任务、完成回合无法结算；模型生成成功不等于用户收到结果 |
| **权限与审批一致性** | OpenClaw、Moltis、ZeroClaw、Hermes | 请求者身份传递、跨接口 scope、宿主机执行审批、首个实际步骤审批、插件可信审批通道 |
| **长任务与多会话编排** | OpenClaw、NanoBot、Hermes | 技能转后台、创建独立任务会话、Kanban 状态与结果持久化；需同时处理路由、自循环和状态一致性 |
| **执行可观测性** | OpenClaw、Hermes、CoPaw、ZeroClaw | 失败告警、Cron 执行证据、运行状态提示、插件拒绝原因；让失败与策略决策可解释 |
| **模型与工具互操作** | OpenClaw、NanoBot、Hermes、Moltis、IronClaw、ZeroClaw | 模型引导、跨提供商历史归一化、Responses API 工具循环、MCP 协商、新提供商与搜索接入 |
| **上下文与长期状态管理** | OpenClaw、Hermes、CoPaw、NanoClaw | 记忆注入可见性、压缩保留终态证据、历史加载边界、拒绝后恢复上下文 |
| **客户端操作效率** | OpenClaw、NanoBot、Hermes、CoPaw | 移动端模型/Effort 控件、导航、Profile 边界、状态标识与内容可读性 |

其中最重要的交叉点是：**任务状态、权限身份和结果投递必须同步设计**。单独修复某一个环节，往往不足以恢复完整用户体验。

## 5. 差异化定位分析

以下为依据可见工作推导的侧重与适用场景，**不是官方完整定位**。

| 项目 | 功能侧重 | 更匹配的使用场景 | 可见技术架构信号 |
|---|---|---|---|
| **OpenClaw** | 多渠道助手与持续自动化 | 同时使用聊天平台、移动端和桌面端的用户 | Gateway、渠道适配、子代理、共享会话与恢复权限 |
| **Hermes Agent** | 桌面/远程工作台与任务执行 | 多 Profile、远程机器、Kanban 工作流 | worker/cgroup、配置与备份、上下文压缩、远程连接 |
| **NanoBot** | WebUI 多会话工作台 | 跨聊天汇总、项目内委派与会话管理 | `@handle`、会话工具、任务队列、跨模型历史适配 |
| **Moltis** | 权限治理与工具安全 | 需要 API Key 分权和受控执行的部署 | REST/GraphQL scope、MCP/hooks、shell 审批与网络边界 |
| **ZeroClaw** | 运行时策略与工具治理 | 重视访问控制、插件策略及评测可信度的开发者 | allowed-root、审批、插件签名、runtime 校验 |
| **NanoClaw** | 初始化体验与会话连续性 | 自定义模型配置、需要可靠续聊的用户 | `.env` 加载、SDK 终态处理、会话节点恢复 |
| **LobsterAI** | 桌面插件工作流 | 使用插件注入上下文的多轮对话 | 插件消息来源识别、远程回合归属与恢复状态 |
| **CoPaw** | 多渠道交互与 Console | Windows/QQ、浏览器自动化和远程访问 | 渠道 worker、历史分页、热重载、Relay WebSocket |
| **IronClaw** | 本次仅见提供商扩展 | 希望原生接入更多模型服务的用户 | 提供商配置目录；不足以判断完整架构 |

PicoClaw、NullClaw、TinyClaw、ZeptoClaw 当日没有可用于定位比较的新证据，不宜仅根据名称推断轻量化、边缘部署或成熟度。

## 6. 社区热度与成熟度

### 活跃度分层

- **第一层：高强度协作——OpenClaw、Hermes Agent。**两者合计 250 条更新，议题复杂、修复输入密集；重点应观察评审和发布能否跟上。
- **第二层：持续迭代——CoPaw、ZeroClaw、NanoBot、Moltis。**分别有 20、21、17、10 条更新，形成明确开发主题，但交付状态仍待核验。
- **第三层：局部问题驱动——NanoClaw、LobsterAI、IronClaw。**活动围绕少数问题或接入需求，不能据单日低更新量判断维护能力。
- **第四层：窗口内静默——其余四个项目。**无活动是观测结果，不是生命周期结论。

### 快速迭代与质量巩固并存

**NanoBot、Hermes、CoPaw**具有较明显的界面与工作流快速迭代特征；**Moltis、ZeroClaw**当日更偏向权限、运行时及验证质量巩固；**OpenClaw**则同时承担广覆盖产品迭代和稳定性收敛。

成熟度不宜按 PR 数排序。更有效的指标是：

1. 核心故障是否有负责人、复现和直接关联修复；
2. 修复是否经过 CI、负向测试及端到端回归；
3. 是否进入可安装版本，并获得用户验证；
4. 是否具备回滚、备份和故障恢复路径。

## 7. 值得关注的趋势信号

### ① 智能体竞争正在扩展到“执行与交付可靠性”

OpenClaw 丢回复、CoPaw 投递失败取消整轮、LobsterAI 回合完成后仍阻塞，均说明模型能力只是链路的一部分。

**开发参考：**将生成结果、任务终态和投递状态分开持久化，支持独立重试与幂等交付，避免因发送失败重新执行整项任务。

### ② 授权需要跨入口、跨恢复过程保持一致

共享会话恢复、API Key scope、hooks/MCP 执行、cron 收件人等问题，反复暴露“聊天入口有控制、辅助路径缺控制”的风险。

**开发参考：**统一传递请求者身份与授权上下文，在实际执行点重新校验；恢复任务不能静默提升权限。

### ③ 上下文管理正在成为任务正确性基础设施

Hermes 的压缩误判、OpenClaw 的记忆注入不可见、NanoBot 的历史字段不兼容，说明上下文已不仅是 token 成本问题。

**开发参考：**关键终态、工具结果和审计证据应结构化保存，不依赖自然语言摘要作为唯一事实来源。

### ④ 多会话协作扩大了状态与路由风险

NanoBot 自我对话、OpenClaw 后台技能、Hermes 多 Profile/Kanban，体现助手从聊天窗口向任务工作台演进。

**开发参考：**在扩展委派能力前，先明确会话身份、禁止目标、循环限制、资源配额、取消与结果回收协议。

### ⑤ “可验证失败”正在成为基础产品能力

失败不告警、运行状态误报、文件发送失败却显示成功，比普通界面缺陷更容易破坏用户信任。

**开发参考：**成功状态应依赖可验证证据；故障提示应区分执行、存储、投递和展示阶段，并提供恢复动作。

---

## 决策结论

**OpenClaw 是本次样本中活动量最大、场景覆盖较广且唯一出现版本发布的参照项目，但这些优势尚不能消除其关键稳定性风险。**Hermes Agent 在桌面、远程与任务执行管理上表现出不同侧重；NanoBot 值得关注多会话工作台体验；Moltis、ZeroClaw 的权限与策略修复可为安全设计提供参考。

对技术选型者，下一步应优先验证目标环境下的**消息完整交付、长任务恢复、授权一致性和升级回滚**，而不是仅比较功能清单或当日 PR 数量。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-07｜项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **统计口径**：基于所提供的近 24 小时更新清单。PR 的 `CLOSED` 状态不能单独证明已合并，下文统一称为“已关闭”，不将其等同于功能已进入主分支。部分条目的更新时间为 12 月 6 日，仍按给定窗口纳入分析。

## 1. 今日速览

NanoBot 今日保持较高开发活跃度，共有 **14 条 PR 更新，其中 6 条开放、8 条关闭**；Issue 更新 3 条，其中 2 条开放、1 条关闭。工作重点集中在 **WebUI 导航与多会话工作流打磨**，同时涉及会话自发消息防护、跨模型提供商兼容性和长消息处理性能。值得优先关注的是“会话向自己发送消息导致循环对话”和“切换至 Groq 后历史字段不兼容”两类可靠性问题，前者已有关闭的修复 PR，后者尚未在本批数据中看到对应修复。今日无新版本发布；整体呈现快速迭代、持续收尾的状态，但闭环是否已进入主分支及发布版本，仍需进一步核验。  
相关：[PR 列表](https://github.com/HKUDS/nanobot/pulls) · [Issue 列表](https://github.com/HKUDS/nanobot/issues)

## 2. 项目进展

### 重要已关闭 PR

| 方向 | 进展与价值 | 状态 |
|---|---|---|
| **阻断会话自发消息** | [#7032](https://github.com/HKUDS/nanobot/pull/7032) 在目标解析为发送会话自身时拒绝发送，针对工具原先返回成功、消息重新成为输入而导致的循环对话问题增加防护。 | 已关闭，合并情况未确认 |
| **解除单条消息的聊天引用数量限制** | [#7031](https://github.com/HKUDS/nanobot/pull/7031) 移除原先最多 8 个聊天引用的限制，覆盖输入、选择器、拖放、队列校验及后端保留逻辑，服务于跨多个聊天汇总周报等场景。 | 已关闭，合并情况未确认 |
| **多窗格与顶部导航优化** | [#7017](https://github.com/HKUDS/nanobot/pull/7017) 调整多窗格工作台体验、顶部导航和信息架构，并包含 ContextGraph、Liquid Glass 相关打磨。 | 已关闭，合并情况未确认 |
| **视觉与交互一致性修复** | [#7024](https://github.com/HKUDS/nanobot/pull/7024) 处理顶部视图切换后 Liquid Glass 边缘效果丢失及胶囊对齐；[#7025](https://github.com/HKUDS/nanobot/pull/7025) 移除不可点击设置行的整行悬停与焦点高亮，减少误导。 | 均已关闭，合并情况未确认 |
| **会话标题提示澄清** | [#7021](https://github.com/HKUDS/nanobot/pull/7021) 明确任务清晰后命名、任务变化时在最终回复前重命名的规则；摘要报告 5 项现有 MCP/WebSocket 标题测试通过。 | 已关闭，合并情况未确认 |
| **维护性与社区入口** | [#7016](https://github.com/HKUDS/nanobot/pull/7016) 清理废弃路径及旧 UI 资源；[#7026](https://github.com/HKUDS/nanobot/pull/7026) 更新过期的微信二群邀请。 | 均已关闭，合并情况未确认 |

**整体推进判断**：本日以体验完善和可靠性补强为主，而非大规模架构扩张。跨会话引用能力与自发消息防护具有直接使用价值；WebUI 的连续调整说明工作台体验仍处于快速收敛阶段。上述收益能否作为“已交付能力”确认，还需核对合并与发布记录。

## 3. 社区热点

当前数据不足以形成明显的“高热讨论榜”：**Issue 最高仅 1 条评论，所有条目均为 0 个 👍，PR 评论数缺失**。以下按讨论信号与问题影响筛选，而非以关注度排名：

- **会话自我对话：1 条评论，Issue 已关闭。**  
  [Issue #7033](https://github.com/HKUDS/nanobot/issues/7033) 描述模型 @ 自己并持续对话数轮。背后的诉求是多会话工具必须具备基础的路由安全边界，而不能完全依赖模型自行识别错误；对应 [PR #7032](https://github.com/HKUDS/nanobot/pull/7032) 已关闭。

- **Groq 跨提供商历史兼容：1 条评论，仍开放。**  
  [Issue #7019](https://github.com/HKUDS/nanobot/issues/7019) 指出，其他提供商产生的 `reasoning_content` 留在历史中，会导致 Groq 拒绝请求。它反映了用户对 fallback 和 `/model` 切换无缝工作的要求，是本日最值得追踪的开放可靠性议题。

- **顶部工具提示串位：0 条评论，仍开放。**  
  [Issue #7030](https://github.com/HKUDS/nanobot/issues/7030) 描述鼠标移动到相邻按钮后仍显示前一个操作的提示。虽然讨论量低，但与近期密集的顶部导航改动处于同一体验区域，值得联动排查。

## 4. Bug 与稳定性

> 以下严重度为基于影响范围的分析判断，并非项目官方分级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | **会话向自身发送消息，触发重复对话**：可能造成无效模型调用及会话噪声。来源：[Issue #7033](https://github.com/HKUDS/nanobot/issues/7033)。 | Issue 已关闭；已有 [fix PR #7032](https://github.com/HKUDS/nanobot/pull/7032)，PR 已关闭，是否合并待确认。 |
| **高** | **Groq 拒绝带 `reasoning_content` 的历史消息**：影响混合提供商、fallback 或 `/model` 切换后的请求成功率。来源：[Issue #7019](https://github.com/HKUDS/nanobot/issues/7019)。 | 仍开放；本批数据未见对应 fix PR。 |
| **中** | **归档当前聊天后错误跳转 Overview**：即使还有活跃聊天，也可能无法自动打开下一会话；已读状态还会影响候选导航目标。来源：[PR #7035](https://github.com/HKUDS/nanobot/pull/7035)。 | 已有开放 fix PR，保留现有优先级并增加剩余活跃聊天兜底。 |
| **低** | **顶部工具提示残留或错配**：影响操作识别，尤其是相邻按钮快速切换。来源：[Issue #7030](https://github.com/HKUDS/nanobot/issues/7030)。 | 仍开放；本批数据未见明确对应 fix PR。 |
| **低** | **顶部栏视觉与设置行交互误导**：包括玻璃边缘效果丢失、对齐偏差和不可点击行高亮。来源：[#7024](https://github.com/HKUDS/nanobot/pull/7024)、[#7025](https://github.com/HKUDS/nanobot/pull/7025)、[#7022](https://github.com/HKUDS/nanobot/pull/7022)。 | 前两项 PR 已关闭；顶部面包屑对齐 PR #7022 仍开放。 |

本批数据**未提供崩溃或数据丢失报告**。顶部栏相关问题与近期调整存在时间上的邻近性，但不能据此认定为回归。

## 5. 功能请求与路线图信号

本批 Issue 主要为 Bug，**没有明确的独立新功能请求**；以下信号主要来自 PR，代表开发方向，不等同于已承诺路线图。

- **从对话中启动、管理独立任务会话。**  
  [PR #7023](https://github.com/HKUDS/nanobot/pull/7023) 拟通过 `start_session(title, task)` 在同一项目中创建已保存聊天、排队任务并返回 `@handle`，同时支持归档。它指向更完整的跨会话任务委派工作流；目前开放，是后续版本的候选能力。

- **降低工作台操作成本。**  
  [PR #7034](https://github.com/HKUDS/nanobot/pull/7034) 拟恢复桌面单窗格面包屑的悬停/聚焦展开行为，并新增 “New topic” 菜单动作；[#7035](https://github.com/HKUDS/nanobot/pull/7035) 补齐归档后的会话导航。两者说明当前重点是让已有工作流更连贯，而非单纯增加入口。

- **支持更大范围的跨聊天汇总。**  
  [PR #7031](https://github.com/HKUDS/nanobot/pull/7031) 已关闭，提出解除 8 个聊天引用上限。若确认合并，可作为后续版本中面向周报、项目回顾等聚合场景的实用增强。

- **持续改善性能与维护成本。**  
  [PR #7020](https://github.com/HKUDS/nanobot/pull/7020) 避免长消息分段时反复复制剩余字符串；[#7036](https://github.com/HKUDS/nanobot/pull/7036) 继续清理退役历史格式化器及冗余路径。两者均开放，前者没有提供可量化性能收益，后者声明不预期改变用户行为。

## 6. 用户反馈摘要

**证据限制**：输入未包含实际评论正文，因此不能从评论中提炼用户态度或满意度；以下仅依据 Issue 描述与 PR 场景归纳。

- **多会话协作需要可靠的防误操作机制。** 用户报告模型持续与自己对话，说明仅有 `@handle` 能力还不够，发送工具应主动阻止无效目标。[Issue #7033](https://github.com/HKUDS/nanobot/issues/7033)
- **模型切换不应让既有会话失效。** Groq 问题体现了混合模型使用中的真实摩擦：历史兼容性应由适配层处理，而不应要求用户清空聊天规避。[Issue #7019](https://github.com/HKUDS/nanobot/issues/7019)
- **密集工具栏需要准确、即时的操作反馈。** 残留 tooltip 会让用户不确定当前按钮的作用，削弱界面的可预测性。[Issue #7030](https://github.com/HKUDS/nanobot/issues/7030)
- **跨聊天汇总存在规模需求。** “一份周报引用 9 个以上聊天”是明确的产品场景，但来自 PR 说明，不能据此判断需求普遍程度。[PR #7031](https://github.com/HKUDS/nanobot/pull/7031)

## 7. 待处理积压

现有条目均创建于 **12 月 6—7 日**，不能认定存在“长期未响应”积压。建议维护者重点跟踪以下近期未完成事项：

| 待办 | 建议关注点 |
|---|---|
| [Issue #7019：Groq 历史兼容](https://github.com/HKUDS/nanobot/issues/7019) | 优先确认适配边界，并补充跨提供商切换、fallback 的回归测试。 |
| [Issue #7030：顶部 tooltip 错配](https://github.com/HKUDS/nanobot/issues/7030) | 明确复现条件及对应修复，避免被其他顶部栏视觉调整掩盖。 |
| [PR #7023：启动及归档已保存聊天](https://github.com/HKUDS/nanobot/pull/7023) | 关注任务排队、句柄返回及归档后的状态一致性；与 [#7035](https://github.com/HKUDS/nanobot/pull/7035) 联动验证。 |
| [PR #7020：长消息分段优化](https://github.com/HKUDS/nanobot/pull/7020) | 核验换行、空格和频道长度限制等分割优先级保持不变。 |
| [PR #7034：面包屑交互调整](https://github.com/HKUDS/nanobot/pull/7034) | 其部分恢复 [#7017](https://github.com/HKUDS/nanobot/pull/7017) 之前的行为，建议覆盖鼠标、键盘与触摸设备测试。 |

**健康度结论**：项目短期开发节奏活跃，功能、修复与维护工作并行推进；但低评论量不足以证明社区反馈闭环充分。下一步应优先验证会话自循环防护是否落地、补齐 Groq 跨提供商兼容，并让连续的 WebUI 调整通过一致的回归测试收敛。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-07** · [GitHub 仓库](https://github.com/NousResearch/hermes-agent)

> **统计口径**：过去 24 小时共更新 50 条 Issues、50 条 PR；本文分析基于展示的 30 条 Issues 与 20 条 PR。PR 的 `CLOSED` 状态不等同于已合并；评论正文、PR 评论数及未展示条目的详情缺失，因此不推断合并结果、社区共识或长期积压情况。

## 1. 今日速览

Hermes Agent 今日开发与反馈活跃度较高，Issues 与 PR 各有 50 条更新，其中 48 条 Issues 为新开或活跃状态，44 条 PR 仍待合并。可见工作主要集中在 **Desktop 重设计打磨、远程连接可靠性，以及 Agent/Kanban 执行安全与上下文管理**。稳定性方面，出现了网关内存隔离失效、配置覆盖、压缩导致任务协议误判等值得优先处理的报告；与此同时，重连机制已有多项针对性修复 PR。今日没有新版本发布，整体更接近“密集修复与评审期”，尚不能把提交中的改进视为已交付能力。参考：[连接问题 #165247](https://github.com/NousResearch/hermes-agent/issues/165247)、[资源隔离问题 #165228](https://github.com/NousResearch/hermes-agent/issues/165228)。

## 2. 项目进展

全量统计显示，今日有 **6 条 PR 合并或关闭**；展示数据中仅有以下两条标记为 `CLOSED`，无法确认是否合并。

| PR | 拟解决的问题及价值 | 已知状态 |
|---|---|---|
| [#165264：隔离 Kanban worker 的 Python 导入路径](https://github.com/NousResearch/hermes-agent/pull/165264) | 避免任务工作目录中的 `inspect.py` 或同名 Hermes 包被辅助进程优先加载，强化工作区与运行时代码之间的边界。 | 已关闭，合并状态待核实 |
| [#165269：修正免费层新会话的模型显示](https://github.com/NousResearch/hermes-agent/pull/165269) | 让新安装界面从一开始显示实际使用的 `Welcome`，避免先显示 Opus 4.6、首条回复后才改变所造成的误导。 | 已关闭，合并状态待核实 |

**推进程度判断**：可见关闭项涉及安全边界与界面信息准确性，但不足以确认这些改动已进入主分支。更大规模的推进仍在评审队列中，包括连接恢复、流式输出、Desktop 操作体验等；例如 [#165270](https://github.com/NousResearch/hermes-agent/pull/165270) 拟修复回合中途切换适配器后最终答案丢失的问题。

## 3. 社区热点

### 互动量有限，不能把“提交密集”当成“讨论热烈”

展示的 Issues 中，仅以下两条各有 **1 条评论**，其余均为 0；所有展示条目的 👍 均为 0。PR 评论数缺失，因此无法建立可靠的 PR 热度排名。

- **Kanban 完成结果缺失**：[Issue #165206](https://github.com/NousResearch/hermes-agent/issues/165206)，已关闭。推荐使用的 `summary` 参数没有写入 `tasks.result`，导致任务虽完成，却缺少可读取的结果凭据。背后诉求是：**任务完成状态必须与可审计的交付内容一致**。
- **完成任务摘要无法移除**：[Issue #165189](https://github.com/NousResearch/hermes-agent/issues/165189)，已关闭。用户希望继续使用同一会话时，能够清除已经完成的“Previous tasks”区块，而不只是折叠内容。

### 按议题聚集度观察

- **Desktop 重设计的可控性与可理解性**：用户集中反馈导航、Profile 边界、字体和顶栏定制问题。代表条目包括 [返回路径不清晰 #165241](https://github.com/NousResearch/hermes-agent/issues/165241)、[Home 混合各 Profile 会话 #165234](https://github.com/NousResearch/hermes-agent/issues/165234)。
- **远程连接体验**：连接断开、故障检测慢、重连后重复获取数据被归为一组问题，且已有拆分修复 PR，说明该方向正获得具体工程投入。参考 [#165247](https://github.com/NousResearch/hermes-agent/issues/165247)。

## 4. Bug 与稳定性

以下按**潜在影响优先级**排序，不替代项目原有 P2/P3 标签；问题均为报告或 PR 描述，未独立验证。

| 优先关注 | 问题与影响 | 修复进展 |
|---|---|---|
| **高：服务可用性** | [#165228](https://github.com/NousResearch/hermes-agent/issues/165228)：Kanban 实际执行进程及终端命令运行在 gateway cgroup，未受 worker 的 `MemoryMax` 约束；失控测试可能使整个网关因 OOM 停止。 | 展示数据中未见对应 fix PR |
| **高：安全与信任边界** | [#165286](https://github.com/NousResearch/hermes-agent/issues/165286)：恶意注入内容被存储、展示为合法线程中的 assistant 消息。摘要称模型拒绝执行，当前证据指向内容来源和角色边界问题，不能据此认定攻击已成功执行。 | 未见对应 fix PR |
| **高：配置与数据保护** | [#165273](https://github.com/NousResearch/hermes-agent/issues/165273)：Desktop 保存完整配置快照，可能静默覆盖并发外部修改；[#165271](https://github.com/NousResearch/hermes-agent/issues/165271)：历史清理未排除置顶会话；[#165218](https://github.com/NousResearch/hermes-agent/issues/165218)：备份静默跳过符号链接，恢复结果不完整。 | 均未见对应 fix PR |
| **中高：上下文与任务正确性** | [#165277](https://github.com/NousResearch/hermes-agent/issues/165277)：摘要中引用结束标记会触发错误截断；[#165251](https://github.com/NousResearch/hermes-agent/issues/165251)：压缩移除终态工具调用后，Kanban stop-guard 可能误报协议违规。 | 均未见对应 fix PR |
| **中高：连接可靠性** | [#165247](https://github.com/NousResearch/hermes-agent/issues/165247)：单次心跳失败即断连、约 45 秒故障感知盲区、重握手成本及重复传输叠加。 | **已有待合并 PR**：[两次 pong 缺失再断开 #165283](https://github.com/NousResearch/hermes-agent/pull/165283)、[停滞请求探活 #165284](https://github.com/NousResearch/hermes-agent/pull/165284)、[ETag/304 #165285](https://github.com/NousResearch/hermes-agent/pull/165285)。覆盖部分问题，不代表全链路已解决 |
| **中：流式答案丢失** | 回合中切换 Profile/来源适配器后，流消费者仍向旧适配器输出，可能丢失最终答案。 | **已有待合并 PR**：[动态解析适配器 #165270](https://github.com/NousResearch/hermes-agent/pull/165270) |
| **中：平台回归** | [#165224](https://github.com/NousResearch/hermes-agent/issues/165224)：报告 v0.23.6 的 Mattermost 私信分线程会话相较 v0.16.0 回归。 | 未见对应 fix PR |
| **中：模型与会话选择** | [#165237](https://github.com/NousResearch/hermes-agent/issues/165237)：本地端点探测失败后回退到较小上下文目录值，导致过早压缩；[#165262](https://github.com/NousResearch/hermes-agent/issues/165262)：新会话忽略当前选择的 Profile，转用默认 Profile。 | 均未见对应 fix PR |
| **中低：Desktop 可用性** | Linux 平铺窗口可能遮住输入框；遥测同意窗口的说明链接无法打开。 | **已有待合并 PR**：[#165281](https://github.com/NousResearch/hermes-agent/pull/165281)、[#165265](https://github.com/NousResearch/hermes-agent/pull/165265)，后者对应 [Issue #165231](https://github.com/NousResearch/hermes-agent/issues/165231) 的链接问题 |

**建议回归测试重点**：任务资源隔离、配置并发修改、压缩前后任务状态一致性，以及休眠/弱网/切换 Profile 下的完整回复交付。

## 5. 功能请求与路线图信号

### 已有实现 PR，进入近期候选的信号较强
*仅表示已进入实现阶段，不构成下一版本承诺。*

- **入站媒体插件扩展点**：[PR #165288](https://github.com/NousResearch/hermes-agent/pull/165288) 提议新增 `transform_inbound_media`，允许插件在网关分类前替换附件，扩展媒体预处理能力。
- **TUI 图片管理**：[PR #165276](https://github.com/NousResearch/hermes-agent/pull/165276) 增加 `/images` 并支持安全清除待发送图片，改善多模态输入的发送前检查。
- **Cron 执行可观测性**：[PR #165287](https://github.com/NousResearch/hermes-agent/pull/165287) 提议保留脱敏后的投递内容指纹，并增加 90 天每日执行聚合，增强执行证据与长期统计。
- **自愿遥测下的机器连接统计**：[PR #165267](https://github.com/NousResearch/hermes-agent/pull/165267) 拟统计保存的机器类型与连接结果，为本机、SSH、远程 URL、Cloud 使用情况提供产品反馈。

### 仍处于需求信号阶段

- **Responses API 客户端工具循环兼容**：[Issue #165240](https://github.com/NousResearch/hermes-agent/issues/165240)。Codex Desktop 自行执行工具后提交 `function_call_output` 遭遇 HTTP 400，反映用户希望 Hermes 不仅是助手，也能作为兼容模型网关。
- **插件接入可信审批通道**：[Issue #165208](https://github.com/NousResearch/hermes-agent/issues/165208)。希望插件通过内置审批提示请求所有者决定，而不是把风险操作授权留在 Agent 可控制的对话通道内。
- **开放免密钥 Web provider 选择**：[Issue #165198](https://github.com/NousResearch/hermes-agent/issues/165198)。诉求是让实现公开接口的插件真正进入免密钥搜索候选，而非受硬编码名单限制。
- **Desktop 可发现性与个性化**：[Web App 入口 #165236](https://github.com/NousResearch/hermes-agent/issues/165236)、[顶栏控件定制 #165235](https://github.com/NousResearch/hermes-agent/issues/165235)。尚未看到对应实现 PR。

## 6. 用户反馈摘要

*未提供评论正文，以下来自 Issue 正文摘要及其中转述的社区反馈，不是对评论内容的引用。*

- **长期使用需要更明确的状态边界**：用户希望完成任务可清理、置顶会话不被批量删除、当前 Agent/Profile 始终可辨认。这些诉求反映 Hermes 已被用于持续、多会话工作，而非一次性问答。参考 [#165189](https://github.com/NousResearch/hermes-agent/issues/165189)、[#165271](https://github.com/NousResearch/hermes-agent/issues/165271)、[#165234](https://github.com/NousResearch/hermes-agent/issues/165234)。
- **部署形态多样化带来兼容压力**：Linux 平铺桌面、本地大上下文服务、Docker Web App 和 Mattermost 等场景，暴露了窗口、模型探测与会话路由差异。参考 [#165281](https://github.com/NousResearch/hermes-agent/pull/165281)、[#165237](https://github.com/NousResearch/hermes-agent/issues/165237)、[#165224](https://github.com/NousResearch/hermes-agent/issues/165224)。
- **国际化不只是字符可显示**：泰语用户表示 fallback-font 修复后仍难阅读，且无法自行更换字体，说明可读性与可配置性需要一起验证。参考 [#165232](https://github.com/NousResearch/hermes-agent/issues/165232)。
- **产品能力存在发现成本**：有社区反馈称长期 Desktop 用户不知道内置 Web App；其中也有用户因 Desktop 性能负担改用 Docker Web App。该反馈值得关注，但不足以推断为普遍性能结论。参考 [#165236](https://github.com/NousResearch/hermes-agent/issues/165236)。

当前样本主要是缺陷与需求，**不足以评价整体用户满意度**。

## 7. 待处理积压与维护提醒

数据中可见条目均创建于 12 月 6—7 日，无法识别“长期未响应”的 Issue 或 PR。以下是**新增但应尽早分诊的候选项**，并非已证实的长期积压：

1. **优先核实可导致整体服务停止的问题**：为 [#165228](https://github.com/NousResearch/hermes-agent/issues/165228) 补充进程归属与资源限制测试，确认 worker 限额是否覆盖真实执行链。
2. **为静默数据变化设立保护措施**：关注 [配置覆盖 #165273](https://github.com/NousResearch/hermes-agent/issues/165273)、[置顶会话清理 #165271](https://github.com/NousResearch/hermes-agent/issues/165271)、[备份遗漏 #165218](https://github.com/NousResearch/hermes-agent/issues/165218)，在修复前考虑明确警告或操作保护。
3. **联合评审压缩相关正确性问题**：[摘要截断 #165277](https://github.com/NousResearch/hermes-agent/issues/165277) 与 [终态调用丢失 #165251](https://github.com/NousResearch/hermes-agent/issues/165251) 应覆盖摘要内容完整性和任务状态持久化两条测试线。
4. **核实关闭项是否真正交付**：对 [安全 PR #165264](https://github.com/NousResearch/hermes-agent/pull/165264) 及已关闭的 [Issue #165206](https://github.com/NousResearch/hermes-agent/issues/165206) 补充关联修复、替代 PR 或关闭原因，避免将关闭状态误解为问题已解决。

**健康度结论**：项目提交活跃、修复响应方向明确，但待合并队列较大，且新增问题已触及资源隔离、数据保护和任务正确性。近期最重要的健康度指标不是提交数量，而是这些高影响修复能否完成评审、通过回归测试并进入可验证的发布版本。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-07｜统计范围：所提供的过去 24 小时数据**

> **数据说明：**请求中的仓库为 `qwibitai/nanoclaw`，但条目链接指向 `nanocoai/nanoclaw`。以下使用条目提供的仓库路径生成链接，仓库归属差异需进一步核实；所有更新判断仅基于本次数据。

## 1. 今日速览

过去 24 小时，NanoClaw 有 **2 条 Issue 更新、1 条 PR 更新**，没有 Issue 关闭、PR 合并或关闭，也没有新版本发布。活动集中在两条主线：**首次启动与配置体验**，以及 **Claude 会话在安全拒绝后的恢复能力**。整体活跃度偏低，呈现少量、问题驱动的维护活动，尚未观察到修复交付。两条 Issue 均无评论、无点赞，PR 评论数缺失，因此目前不足以判断社区关注规模或维护响应效率。

## 2. 项目进展

**本期没有已合并或已关闭的 PR，尚无可确认的落地进展。**

- **待合并：Claude 安全拒绝后的会话恢复修复**  
  [PR #4640 — fix: recover Claude sessions after safeguard refusals](https://github.com/nanocoai/nanoclaw/pull/4640)  
  PR 描述指出，Claude 的一次 safeguard refusal 会作为终止型 SDK 结果返回，导致既有的失效会话恢复逻辑未被触发；拒绝回合又保留在恢复后的上下文中，从而持续影响后续对话。拟议修复是将续接位置回退到被拒绝回合的父节点。  
  **推进程度：**已提出具体修复方案，但仍处于 OPEN 状态，不能视为已经解决或发布。该变更针对会话连续性，而非解除安全限制。

## 3. 社区热点

本期**没有可由评论量或反应数确认的热门讨论**。两条 Issue 均为 0 评论、0 👍；唯一 PR 为 0 👍，评论数未提供。值得关注的议题如下：

| 议题 | 互动情况 | 背后诉求 |
|---|---|---|
| [#4642：onecli 错误处理与传播异常](https://github.com/nanocoai/nanoclaw/issues/4642) | 0 评论、0 👍 | 启动失败时需要准确、可操作的错误提示，而非统一归因于密码问题 |
| [#4641：setup 读取 `.env`](https://github.com/nanocoai/nanoclaw/issues/4641) | 0 评论、0 👍 | 希望复用已有配置，减少初始化失败后重复输入的成本 |
| [PR #4640：安全拒绝后的会话恢复](https://github.com/nanocoai/nanoclaw/pull/4640) | 评论数缺失、0 👍 | 一次拒绝不应持续破坏同一聊天中的后续交互 |

两条 Issue 均由 **FlorianHeigl** 提交，属于同一用户围绕初始化流程的集中反馈，不能据此推断为广泛共性问题。

## 4. Bug 与稳定性

以下按**潜在影响**排序，并非项目官方严重等级。

### ① 较高：一次安全拒绝可能持续影响后续对话
- **表现：**PR 描述称，被拒绝回合留在恢复上下文中，导致同一聊天的后续轮次持续受影响。
- **影响：**对话连续性与会话恢复能力。
- **修复状态：**已有 [fix PR #4640](https://github.com/nanocoai/nanoclaw/pull/4640)，尚未合并；所给数据中没有对应独立 Issue。
- **待验证：**修复后能否正常续聊，以及回退是否影响上下文完整性。

### ② 中等：首次启动错误被误判为默认密码错误
- **表现：**用户报告，首次启动时 onecli 的任何错误都会被解释为默认密码错误，而不区分实际错误信息，例如 API 错误。
- **环境：**Linux；报告涉及提交 `e6c005e20201e354992d2626bd48370f92863a1f`。
- **影响：**误导排障方向，增加部署与配置定位成本。
- **修复状态：**[Issue #4642](https://github.com/nanocoai/nanoclaw/issues/4642) 为 OPEN，标记 `kind/bug`、`triage/unresolved`；本次数据未见关联 fix PR。

**本期未提供崩溃、数据丢失或已确认回归的报告。**

## 5. 功能请求与路线图信号

- **初始化时读取 `.env` 并预填配置**  
  [Issue #4641](https://github.com/nanocoai/nanoclaw/issues/4641) 请求 setup／首次启动读取 `NANOCLAW_DEFAULT_MODEL`、基础 URL 等已有配置，自动预填交互式对话框。用户还表示，即使先执行 `source .env`，这些配置也未被识别。  
  **价值：**降低初始化重试成本，提升自定义模型与 API 地址场景下的部署体验。  
  **纳入下一版本的信号：**目前无关联 PR、维护者反馈或里程碑，尚不能判断是否会采纳。

- **会话韧性是当前更明确的开发方向**  
  [PR #4640](https://github.com/nanocoai/nanoclaw/pull/4640) 已提供实现方案，相比仅有需求描述的条目，更接近可交付状态；但没有合并和发布证据，不能承诺进入下一版本。

## 6. 用户反馈摘要

**本期没有可提炼的 Issue 评论内容**，以下仅来自 Issue 正文：

- **反复配置令人沮丧：**用户在 setup 出现问题后，需要一遍遍输入已配置的值，希望直接复用 `.env`。[Issue #4641](https://github.com/nanocoai/nanoclaw/issues/4641)
- **错误提示不利于排障：**实际错误被统一提示为默认密码问题，用户希望保留真实错误类别与信息。[Issue #4642](https://github.com/nanocoai/nanoclaw/issues/4642)

这些反馈主要来自**首次部署、初始化重试和自定义配置**场景。本期未提供明确的正向满意度反馈，也不足以评价整体用户满意度。

## 7. 待处理积压与维护建议

**无法确认长期积压。**本次条目均创建于 2026-12-06，缺少历史未响应条目及完整审查记录，不宜将其标记为长期无人处理。

建议维护者优先关注：

1. **审查并测试会话恢复修复：**确认拒绝后的后续正常请求能够继续执行，同时不破坏上下文或安全边界。[PR #4640](https://github.com/nanocoai/nanoclaw/pull/4640)
2. **完成 onecli 错误分类与复现确认：**区分密码、API 及其他启动错误，避免错误提示误导用户。[Issue #4642](https://github.com/nanocoai/nanoclaw/issues/4642)
3. **明确配置加载规则：**说明 `.env`、环境变量和交互式输入的读取时机与优先级，再评估预填行为。[Issue #4641](https://github.com/nanocoai/nanoclaw/issues/4641)

**健康度结论：**本期有用户反馈和具体修复提案，但尚未形成“报告—确认—合并—发布”的闭环。短期最值得跟踪的是会话恢复 PR 的审查结果，以及两项初始化问题能否获得维护者确认。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报
**日期：2026-12-07**  
**项目：**[nearai/ironclaw](https://github.com/nearai/ironclaw)  
**统计范围：**所提供的过去 24 小时 GitHub 更新数据；不代表项目全部历史活动或积压情况。

## 1. 今日速览
过去 24 小时，IronClaw 仅有 **1 条 Issue 更新**，无 PR 更新、无新版本发布，可见协作活跃度偏低。唯一新增需求是将 OpenAny 纳入内置的 OpenAI 兼容 LLM 提供商目录，体现了外部集成方对智能体模型与服务接入的诉求。该 Issue 当前为开放状态，尚无评论或点赞，也未提供关联实现 PR，因此仍处于需求提出阶段。现有样本未出现 Bug 或回归报告，但不足以据此判断整体稳定性改善或恶化。  
来源：[项目仓库](https://github.com/nearai/ironclaw) · [Issue #8176](https://github.com/nearai/ironclaw/issues/8176)

## 2. 项目进展
- **今日未观察到交付层面的推进。**统计窗口内没有 PR 更新，也没有合并或关闭记录，无法确认有新功能落地或修复完成。可见进展集中在收集新的提供商接入需求，而非代码交付。  
  来源：[项目 PR 列表](https://github.com/nearai/ironclaw/pulls) · [Issue #8176](https://github.com/nearai/ironclaw/issues/8176)

## 3. 社区热点
- **唯一活跃议题：OpenAny 内置提供商支持。**[#8176](https://github.com/nearai/ironclaw/issues/8176) 由 `siopenany` 提出，当前 **0 评论、0 👍**。虽然它是本次数据中唯一的社区议题，但尚不能称为高热度讨论。
- **核心诉求是获得一等接入支持。**请求希望将 OpenAny 加入 `crates/domains/ironclaw_llm/assets/providers.json`，与 io.net、Together、MiniMax 等提供商并列。其背后诉求是让 OpenAny 成为项目原生可识别的提供商，而不只是依赖通用兼容方式接入。  
  来源：[Issue #8176](https://github.com/nearai/ironclaw/issues/8176)

## 4. Bug 与稳定性
- **所提供数据中没有 Bug、崩溃或回归报告**，因此没有可按严重程度排序的问题，也没有可核实的关联 fix PR。唯一 Issue 属于功能请求；“未报告问题”不等同于“已验证稳定”。  
  来源：[本次唯一 Issue #8176](https://github.com/nearai/ironclaw/issues/8176)

## 5. 功能请求与路线图信号
- **需求：新增 OpenAny 内置 OpenAI 兼容 LLM 提供商。**提案明确指向提供商配置目录，并将 OpenAny 描述为连接 AI 智能体与模型、数据 API、工具的 B2A 网关。不过，当前请求的明确范围是 **LLM 提供商目录接入**，不能据此推断 IronClaw 将同步支持其全部数据 API 或工具能力。  
  来源：[Issue #8176](https://github.com/nearai/ironclaw/issues/8176)
- **下一版本纳入概率尚无法判断。**需求已有明确入口，但没有维护者讨论、关联 PR 或版本安排证据。当前应视为早期生态扩展信号，而非已承诺路线图。  
  来源：[Issue #8176](https://github.com/nearai/ironclaw/issues/8176)

## 6. 用户反馈摘要
- **可确认的使用诉求：**提案者希望在 IronClaw 中直接使用 OpenAny，反映出对更多原生提供商选项的需求。由此可合理推测，内置入口有助于降低接入配置与发现成本，但该收益尚未得到评论或使用反馈验证。  
  来源：[Issue #8176](https://github.com/nearai/ironclaw/issues/8176)
- **反馈证据有限：**该 Issue 没有评论，摘要也未包含实际使用失败、性能体验或满意度评价，因此无法提炼更广泛的用户痛点与满意／不满意结论。  
  来源：[Issue #8176](https://github.com/nearai/ironclaw/issues/8176)

## 7. 待处理积压
- **新增待分诊事项：**[#8176](https://github.com/nearai/ironclaw/issues/8176) 于 2026-12-06 创建，当前开放且无评论，尚不属于长期未响应积压。建议维护者优先确认提供商收录标准、兼容性验证要求及实现负责人。
- **长期积压无法评估。**本次数据未包含历史未响应 Issue、长期待审 PR 或积压时长，不能据此判断整体维护响应速度。  
  参考入口：[Issues](https://github.com/nearai/ironclaw/issues) · [Pull requests](https://github.com/nearai/ironclaw/pulls)

**健康度结论：**今日呈现“低活动量、单一生态接入需求、无可见交付”的状态。未出现明确稳定性风险信号，但样本过少；后续值得观察的是 OpenAny 提案能否获得维护者响应并转化为实现 PR。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期：2026-12-07｜统计范围：所提供的过去 24 小时 GitHub 更新**

## 1. 今日速览
过去 24 小时，LobsterAI 有 **1 条 Issue、1 条 PR 更新**，均处于开放状态，无 PR 合并或关闭，也无新版本发布，整体活跃度偏低但关注点集中。今日主要问题是桌面端连续对话受阻：插件注入的上下文可能使已完成回合无法被正确确认，进而阻止用户发送第二条消息。报告者已提交对应修复 PR，形成了“问题报告—修复提案”的初步闭环，但尚无合并与发布层面的交付证据。项目当前最值得关注的是桌面会话稳定性，以及插件上下文与回合归属判定之间的兼容性。  
关联：[Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306) · [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307)

## 2. 项目进展
**今日无已合并或已关闭的重要 PR，进展主要停留在修复提案阶段。**

- **桌面回合结算修复已提交，等待审查与验证。**  
  [PR #3307：fix(dsh): settle desktop turns that contain plugin-injected context](https://github.com/netease-youdao/LobsterAI/pull/3307) 针对插件上下文导致的回合归属误判提出修复。根据 PR 摘要，Cordis 插件注入的 `user/message` 行没有 `rpcId`，且 `source` 形如 `{ kind: 'plugin:<name>', form: 'recall' }`；现有 `inspectRemoteTurn()` 未将其识别为可接受的被动上下文，进而把回合标记为 `sharedTurn` 与 `foreignInput`，使实际已完成的回合被判为 `unknown`。  
  **推进程度：**问题已定位到具体判定链路并出现对应修复提案；尚不能视为用户端问题已解决，现有数据也未提供测试结果或维护者审查结论。

## 3. 社区热点
今日社区活动集中于同一项桌面会话故障，尚不足以形成多个独立热点。

| 条目 | 互动情况 | 核心诉求 |
|---|---|---|
| [Issue #3306：插件上下文导致会话只能发送一次消息](https://github.com/netease-youdao/LobsterAI/issues/3306) | 1 条评论、0 个 👍 | 恢复同一桌面会话内的连续对话，避免已完成任务仍阻塞后续输入 |
| [PR #3307：修复含插件上下文的桌面回合结算](https://github.com/netease-youdao/LobsterAI/pull/3307) | 评论数未提供、0 个 👍 | 让插件注入的上下文不再干扰回合归属与完成状态识别 |

**热点解读：**当前互动量较小，不能据此推断影响用户规模；但该问题触及个人 AI 助手的核心使用链路——多轮交互，而非边缘功能。Issue 与 PR 均由 `dcn-autotest-team` 提交，表明报告方同时提供了问题定位与修复方案，但不能替代维护者验收。

## 4. Bug 与稳定性
### 高严重度：桌面连续对话被阻断
- **现象：**据报告，受影响的桌面会话只能成功发送第一条消息；首轮完成后，第二次发送失败，提示任务执行或模型设置尚未确认。
- **诊断信号：**主进程日志出现 `Blocked by pending recovery`，同时记录 `runStatus: 'reconciling'`、`hasSyncTarget: false`。
- **疑似机制：**结合 PR 摘要，插件注入的上下文被当作外来输入，造成完成回合状态判定异常，最终阻塞后续提交。
- **影响判断：**对受影响环境属于核心功能阻断；目前无法确认影响版本、插件覆盖范围、复现比例，也无法判断是否属于近期回归。
- **修复状态：****已有开放 fix PR，尚未合并。**  
  跟踪：[Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306) · [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307)

## 5. 功能请求与路线图信号
今日提供的数据中**没有独立的新功能请求**。可观察到的工程信号是：桌面回合结算需要更准确地区分“真实用户输入”与“插件注入上下文”，以维持插件扩展场景下的连续对话可靠性。

[PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307) 是明确的近期修复候选，但尚无合并、里程碑或发布计划信息，**不能确认会进入下一版本**。对更多插件上下文形态的兼容与回归覆盖，可作为后续审查重点，而非已确认路线图。

## 6. 用户反馈摘要
**数据限制：**Issue 显示有 1 条评论，但未提供评论正文，因此无法从评论中提炼观点；以下仅依据问题描述。

- **使用场景：**用户在启用了插件上下文注入的桌面会话中进行连续对话。
- **主要痛点：**首轮看似正常结束，但无法继续追问，直接破坏多轮任务体验。
- **恢复成本：**错误提示要求稍后重试或新建任务，会增加操作负担；现有数据未确认这些方式是否有效。
- **反馈边界：**没有可验证的满意度评价，也没有足够材料判断此问题是否普遍存在。  
  来源：[Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306)

## 7. 待处理积压
现有样本中的 Issue 与 PR 均创建、更新于 **2026-12-06**，无法认定为长期积压，也无法判断是否长期未获维护者响应。建议关注以下短期待办：

| 待办 | 建议关注点 | 链接 |
|---|---|---|
| 审查修复 PR | 确认插件上下文识别的边界，避免将真实外来输入错误归入当前回合 | [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307) |
| 完成端到端验证 | 覆盖插件注入、首轮完成、同一会话发送第二条消息的完整路径 | [Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306) |
| 补齐影响范围与交付状态 | 明确受影响版本、插件条件，以及修复合并后的发布安排 | [Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306) · [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307) |

**健康度结论：**今日样本显示问题定位与修复提案衔接较快，但修复尚未完成交付闭环。短期应优先验证核心多轮对话恢复情况；仅凭本次 2 条更新，不能进一步判断整个项目的维护吞吐、长期积压或整体稳定性趋势。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-12-07

## 1. 今日速览

过去 24 小时，Moltis 共更新 **10 条 PR，全部为今日新建且仍处于 OPEN 状态**；无 Issue 更新，无 PR 合并或关闭，也无新版本发布。所有 PR 均由 **penso** 提交，工作重点集中在权限控制、执行审批、网络安全边界及依赖安全，同时涉及 MCP、模型提供商和 WebSocket 兼容性。今日呈现出**修复提交密集、交付尚待验证**的状态：提交活跃度高，但不能将这些改动视为已进入主干或正式版本。社区讨论热度暂无法判断，因为评论数缺失，且所有 PR 的 👍 均为 0。  
项目入口：[moltis-org/moltis](https://github.com/moltis-org/moltis)

## 2. 项目进展

**今日没有已合并或已关闭的 PR，实际落地进展为零；主要增量是形成了一批待审修复。**

| 方向 | 待合并进展及预期价值 |
|---|---|
| 权限与认证 | [#1343](https://github.com/moltis-org/moltis/pull/1343) 拟统一 API Key scope 在 REST、GraphQL、凭据/密钥库、备份及终端接口的执行；[#1339](https://github.com/moltis-org/moltis/pull/1339) 拟修复认证重置、重启后的远程初始化码约束。 |
| 工具执行安全 | [#1341](https://github.com/moltis-org/moltis/pull/1341) 覆盖 process、MCP、hooks 的宿主机执行边界；[#1335](https://github.com/moltis-org/moltis/pull/1335) 加强完整 shell 命令分析，防范安全命令白名单与命令串联绕过。 |
| 网络及依赖安全 | [#1342](https://github.com/moltis-org/moltis/pull/1342) 涉及 SSRF、受限主机沙箱、SVG 媒体及代理 XFF 解析；[#1338](https://github.com/moltis-org/moltis/pull/1338) 升级 Rust/npm 依赖，包括将 wasmtime 与 wasmtime-wasi 从 `36.0.9` 升至 `36.0.24`。 |
| 渠道访问控制 | [#1340](https://github.com/moltis-org/moltis/pull/1340) 拟统一渠道绑定对话的访问策略，并保留 Matrix 一对一私聊分类。 |
| 互操作与连接稳定性 | [#1337](https://github.com/moltis-org/moltis/pull/1337) 改善 MCP 协议协商和远程启动/会话恢复；[#1334](https://github.com/moltis-org/moltis/pull/1334) 拟限制 TLS ALPN 为 HTTP/1.1，避免 WebSocket 升级失败。 |
| 模型适配 | [#1336](https://github.com/moltis-org/moltis/pull/1336) 标题及摘要提出 GPT-6.2 提示词缓存与原生 OpenAI GPT-6 支持；目前仅能确认存在该待合并适配工作。 |

**健康度判断：**修复覆盖面较广，但同日集中进入评审的跨模块改动较多。当前数据未提供 CI、测试结果或评审状态，尚不能判断其合并成熟度。

## 3. 社区热点

**无法按评论量或反应量评出今日“最热讨论”。**所有 PR 的评论字段均为 `undefined`，不能等同于零评论；👍 全部为 0，也不足以衡量关注度。按改动主题看，值得关注的是：

- **最小权限能否端到端生效**：API Key scope 与渠道访问策略同时进入修复队列，反映不同入口授权一致性的工程需求。见 [#1343](https://github.com/moltis-org/moltis/pull/1343)、[#1340](https://github.com/moltis-org/moltis/pull/1340)。
- **AI 工具执行是否始终受审批约束**：宿主机执行路径与 shell 命令分类均被加固，重点是避免辅助执行入口或复合命令绕开既有控制。见 [#1341](https://github.com/moltis-org/moltis/pull/1341)、[#1335](https://github.com/moltis-org/moltis/pull/1335)。
- **外部工具连接兼容性**：MCP 版本协商和远程会话恢复被同时处理，指向工具生态互操作与连接可靠性需求。见 [#1337](https://github.com/moltis-org/moltis/pull/1337)。

以上属于**开发主题聚集**，不代表已观察到社区讨论热潮。

## 4. Bug 与稳定性

以下按潜在影响排序，**属于基于摘要的初步风险分级，不是官方漏洞评级**。今日无新增 Issue 数据，问题线索均来自 PR；所有 fix PR 均尚未合并。

| 优先级 | 问题与影响 | Fix PR |
|---|---|---|
| 高 | API Key scope 在多个接口上的执行不一致，涉及凭据、配置、备份及宿主机终端等敏感能力。 | [#1343](https://github.com/moltis-org/moltis/pull/1343) |
| 高 | process、MCP、hooks 的部分宿主机执行路径存在绕过执行审批或沙箱边界的问题。 | [#1341](https://github.com/moltis-org/moltis/pull/1341) |
| 高 | ExecTool 快速自动批准及白名单匹配未充分分析完整 shell 命令，存在安全命令与命令串联绕过风险。 | [#1335](https://github.com/moltis-org/moltis/pull/1335) |
| 高 | 认证重置、重启后的远程初始化码生命周期与校验需要加固。 | [#1339](https://github.com/moltis-org/moltis/pull/1339) |
| 高，具体程度待核实 | SSRF、受限主机沙箱、SVG 媒体和代理 XFF 解析等多处安全边界需要加固。 | [#1342](https://github.com/moltis-org/moltis/pull/1342) |
| 高，依赖公告详情缺失 | Rust/npm 依赖存在待修复安全告警；摘要未提供各公告的严重等级及利用条件。 | [#1338](https://github.com/moltis-org/moltis/pull/1338) |
| 中高 | 非 gateway 的渠道绑定对话需要执行渠道访问策略；同时处理 Matrix 私聊分类。 | [#1340](https://github.com/moltis-org/moltis/pull/1340) |
| 中 | TLS 优先协商 HTTP/2 后，浏览器新连接或刷新可能导致 WebSocket 升级返回 `405 Method Not Allowed`。 | [#1334](https://github.com/moltis-org/moltis/pull/1334) |
| 中 | MCP 协议版本硬编码及远程启动/会话恢复问题，可能影响工具连接兼容性与可靠性。 | [#1337](https://github.com/moltis-org/moltis/pull/1337) |

数据中未提供崩溃日志、受影响版本范围或实际利用情况，不宜据此断言所有部署均受影响。

## 5. 功能请求与路线图信号

今日没有新增功能请求 Issue；以下仅依据待合并 PR 判断短期方向，不构成发布承诺。

- **模型适配与缓存能力**：[#1336](https://github.com/moltis-org/moltis/pull/1336) 关联 [#1332](https://github.com/moltis-org/moltis/issues/1332)、[#1298](https://github.com/moltis-org/moltis/issues/1298)，提出提示词缓存和模型支持改进。已有实现 PR，属于明确候选项，但缺少评审与发布计划。
- **MCP 协议现代化**：[#1337](https://github.com/moltis-org/moltis/pull/1337) 拟优先声明 `2025-11-25`，并按序回退至 `2025-06-18`、`2025-03-26`、`2024-11-05`，是明确的兼容性演进信号。
- **近期重心偏向安全维护**：权限、执行、认证、网络和依赖修复集中出现，说明当前提交重心更接近安全与稳定性维护，而非大规模新增用户功能。代表条目：[权限修复 #1343](https://github.com/moltis-org/moltis/pull/1343)、[依赖升级 #1338](https://github.com/moltis-org/moltis/pull/1338)。

## 6. 用户反馈摘要

**本次数据没有 Issue 正文或评论，无法提炼可核实的用户原话、满意度或抱怨频率。**从 PR 关联关系只能识别待核验的使用场景：

- **远程 MCP 工具使用**：涉及协议协商和连接恢复，关联 [#1326](https://github.com/moltis-org/moltis/issues/1326)、[#1271](https://github.com/moltis-org/moltis/issues/1271)，修复见 [#1337](https://github.com/moltis-org/moltis/pull/1337)。
- **多渠道个人助手使用**：涉及渠道访问策略和 Matrix 私聊分类，关联 [#1303](https://github.com/moltis-org/moltis/issues/1303)、[#1333](https://github.com/moltis-org/moltis/issues/1333)，修复见 [#1340](https://github.com/moltis-org/moltis/pull/1340)。
- **浏览器通过 TLS 访问**：新连接或刷新后的 WebSocket 失败是摘要明确描述的使用障碍，修复见 [#1334](https://github.com/moltis-org/moltis/pull/1334)。

## 7. 待处理积压

**无法识别“长期未响应”条目**：所给 PR 全部今日创建，Issue 数据为空，且缺少历史响应时间。当前应关注的是待审队列，而非将其直接认定为长期积压。

1. **优先审查安全边界修复**：重点验证低权限 Key、宿主机执行审批及初始化码约束的负向测试。见 [#1343](https://github.com/moltis-org/moltis/pull/1343)、[#1341](https://github.com/moltis-org/moltis/pull/1341)、[#1335](https://github.com/moltis-org/moltis/pull/1335)、[#1339](https://github.com/moltis-org/moltis/pull/1339)。
2. **核对依赖升级替代关系**：[#1338](https://github.com/moltis-org/moltis/pull/1338) 声明取代 [#1284](https://github.com/moltis-org/moltis/pull/1284)，建议确认旧 PR 的后续处理；本次数据未提供其当前状态。
3. **合并后回访关联问题**：MCP 与渠道修复均关联既有 Issue，需在验证通过后同步解决状态，不能仅凭 PR 中的“Fixes”描述认定已经解决。见 [#1337](https://github.com/moltis-org/moltis/pull/1337)、[#1340](https://github.com/moltis-org/moltis/pull/1340)。

**总结：今日是高密度修复提交日，而非交付日。下一步最值得观察的是安全 PR 的评审、回归验证与实际合并情况。**

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报｜2026-12-07

> **数据范围**：所提供的过去 24 小时 GitHub 更新快照。项目名称按 CoPaw 展示；条目实际指向 `agentscope-ai/QwenPaw`，以下链接沿用数据中的仓库路径。问题描述与影响尚未独立验证。

## 1. 今日速览

过去 24 小时共有 **9 条 Issue、11 条 PR 更新**，其中 Issue 关闭 1 条、其余 8 条处于开放状态；11 条 PR 均未合并，未发布新版本。贡献活动较活跃，但工作主要集中在**修复提案与问题排查**，尚未转化为已合并成果。稳定性压力集中在 Windows 渠道消息投递、QQ 群消息处理、大会话历史加载及配置热重载等核心链路。另有用户报告 PR 工作流无法启动，值得优先核实，以免影响修复验证与交付节奏（[#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095)）。

## 2. 项目进展

### 已完成：1 条 Issue 关闭，暂无 PR 合并

- **宽 Markdown 表格导致消息右侧裁切的问题已关闭**：不仅表格，同一消息内普通段落也可能被截断。快照未提供关闭原因或关联修复 PR，**不能据此确认修复已发布**。  
  链接：[Issue #9103](https://github.com/agentscope-ai/QwenPaw/issues/9103)

### 待合并：核心可靠性与界面体验并行推进

| 方向 | 主要进展与价值 | 状态 |
|---|---|---|
| 远程访问 | 让 Relay WebSocket 遵循代理配置，并在 Console 中展示恢复状态，改善“HTTP 取票成功但连接失败”的体验。[PR #9105](https://github.com/agentscope-ai/QwenPaw/pull/9105) | 待合并 |
| 会话历史 | 防止客户端乐观生成的 UUID 被用作历史分页游标，并限制运行恢复重试次数。[PR #9090](https://github.com/agentscope-ai/QwenPaw/pull/9090) | 待合并 |
| 配置重载 | 对无路径历史存储执行 drain，避免重载时抛错；对应既有问题 #8969。[PR #9094](https://github.com/agentscope-ai/QwenPaw/pull/9094) | 待合并 |
| 浏览器工具 | 排除不支持的 Linux URL handler；保留显式 `timeout=0`；补充连接既有 Chrome 的 `cdp_url` 与身份配置说明。[#9091](https://github.com/agentscope-ai/QwenPaw/pull/9091)、[#9088](https://github.com/agentscope-ai/QwenPaw/pull/9088)、[#9089](https://github.com/agentscope-ai/QwenPaw/pull/9089) | 均待合并 |
| Console 体验与规范 | 恢复运行状态 favicon、统一新任务按钮样式、降低工具卡片高度抖动，并建立 UI 贡献规范与图标门禁。[#9097](https://github.com/agentscope-ai/QwenPaw/pull/9097)、[#9093](https://github.com/agentscope-ai/QwenPaw/pull/9093)、[#9092](https://github.com/agentscope-ai/QwenPaw/pull/9092)、[#9104](https://github.com/agentscope-ai/QwenPaw/pull/9104) | 均待合并 |
| 任务与 Git 集成 | 转义项目目录名中的 glob 特殊字符，避免任务文件忽略规则失效。[PR #9087](https://github.com/agentscope-ai/QwenPaw/pull/9087) | 待合并 |

**进度判断**：修复覆盖面较广，但今天的可确认推进主要是“形成可评审方案”，不是“修复已交付”。

## 3. 社区热点

当前讨论规模有限：**Issue #9103 有 2 条评论，其余每条均为 1 条；全部条目 👍 为 0。PR 评论数缺失，无法做讨论热度排序。**

- **消息可读性：宽表格裁切是评论最多的条目。** 痛点不局限于表格滚动，而是整条回答内容的可见性；对依赖表格比较、结构化输出的用户影响直接。该问题已关闭，但交付情况待确认。  
  链接：[Issue #9103](https://github.com/agentscope-ai/QwenPaw/issues/9103)

- **Windows + QQ 构成最集中的反馈簇。** 同一报告者提交了 6 条 Issue，覆盖群消息接收、文件发送、投递失败、日志与重载等环节。这表明一条真实使用链路暴露了多处故障，但不能据此推断影响用户数量。  
  代表链接：[#9101](https://github.com/agentscope-ai/QwenPaw/issues/9101)、[#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100)、[#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)

- **运行状态提示出现明确恢复诉求。** 用户要求恢复浏览器标签页中的运行指示，已有对应 PR，反映出后台执行状态对多任务使用的重要性。  
  链接：[Issue #9096](https://github.com/agentscope-ai/QwenPaw/issues/9096) → [PR #9097](https://github.com/agentscope-ai/QwenPaw/pull/9097)

## 4. Bug 与稳定性

以下严重程度为依据描述作出的分析排序，**不是维护者官方定级**。“未见 fix PR”仅指本次提供的数据。

| 优先级 | 问题与主要影响 | 修复状态 |
|---|---|---|
| **高：服务可用性** | `full_history=true` 无上限加载，被报告会压满后端，使大型 QQ 会话无法通过 `/new` 恢复。涉及 2.3.1-beta.2，报告称 main 仍有该路径。[#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) | 未见直接 fix PR；#9090 针对其他历史游标/重试问题，不能视为本问题修复 |
| **高：消息接收** | QQ 开启 `require_mention=true` 后群消息被静默丢弃，涉及提及标记和事件支持缺口。[#9101](https://github.com/agentscope-ai/QwenPaw/issues/9101) | 未见 fix PR |
| **高：任务连续性** | 渠道投递失败会取消整个 agent turn，生成的回答丢失。[#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) | 未见 fix PR |
| **高：文件交付** | Windows 路径前缀损坏、暂存目录被当作文件传入；报告还称失败被错误呈现为成功。[#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100) | 未见 fix PR |
| **高：研发基础设施** | 报告称所有 `pull_request_target` 工作流启动即失败、零 job，且不生成 check run。应核实检查覆盖与分支保护的实际表现。[#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) | 未见 fix PR |
| **中高：配置生效** | 修改渠道配置后热重载失败，出现 `SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT`，需重启。[#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099) | #9094 处理另一类重载故障，未确认覆盖本问题 |
| **中：可观测性** | `runner_process` 插件 worker 日志不可用，stderr 非 ASCII 文本乱码，增加排障难度。[#9102](https://github.com/agentscope-ai/QwenPaw/issues/9102) | 未见 fix PR |
| **中：内容显示** | 宽表格及同消息段落右侧被裁切。[#9103](https://github.com/agentscope-ai/QwenPaw/issues/9103) | Issue 已关闭；修复与发布状态未知 |
| **低至中：体验回归** | 浏览器标签页运行指示被移除，影响后台任务状态判断。[#9096](https://github.com/agentscope-ai/QwenPaw/issues/9096) | 已有 [PR #9097](https://github.com/agentscope-ai/QwenPaw/pull/9097)，待合并 |

## 5. 功能请求与路线图信号

本批数据**没有明确的全新功能请求**，主要体现既有能力的可靠性与可用性诉求。

- **远程部署环境适配**：代理环境下 Relay 连接与恢复提示已有实现提案，是后续版本的候选改进，但无合并或发布承诺。  
  链接：[PR #9105](https://github.com/agentscope-ai/QwenPaw/pull/9105)

- **后台任务状态可见性**：恢复运行中、已完成未读状态标记，形成了明确的 Issue—PR 对应关系。  
  链接：[Issue #9096](https://github.com/agentscope-ai/QwenPaw/issues/9096)、[PR #9097](https://github.com/agentscope-ai/QwenPaw/pull/9097)

- **浏览器自动化语义完善**：连接既有 Chrome 的配置说明，以及 `timeout=0` 的保留，指向减少配置误解与兼容性意外。  
  链接：[PR #9089](https://github.com/agentscope-ai/QwenPaw/pull/9089)、[PR #9088](https://github.com/agentscope-ai/QwenPaw/pull/9088)

- **UI 贡献流程标准化**：规范、证据要求与自动图标检查正在进入提案阶段，体现维护者对界面一致性和评审质量的关注。  
  链接：[PR #9104](https://github.com/agentscope-ai/QwenPaw/pull/9104)

## 6. 用户反馈摘要

> 数据未包含评论正文，以下仅依据 Issue 描述提炼，不能视作评论引用或社区共识。

- **“静默失败”比显式报错更影响信任。** QQ 消息不进入会话、文件发送失败却反馈成功，都会让用户难以判断是模型、渠道还是配置问题。  
  链接：[#9101](https://github.com/agentscope-ai/QwenPaw/issues/9101)、[#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100)

- **长期运行需要可恢复能力。** 大会话无法通过 `/new` 恢复，以及投递失败导致整轮回答丢失，暴露出故障隔离与恢复路径的需求。  
  链接：[#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)、[#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)

- **桌面用户希望减少重启与排障成本。** 渠道配置修改后仍需重启，叠加 worker 日志缺失和乱码，使问题定位与验证更困难。  
  链接：[#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)、[#9102](https://github.com/agentscope-ai/QwenPaw/issues/9102)

本批样本以故障反馈为主，**没有足够的明确正向反馈来评价用户满意度**。

## 7. 待处理积压

本次 Issue 均创建于 12 月 6 日，且均有评论；缺少评论内容与维护者响应时间，**无法识别“长期未响应”条目**。建议重点跟进以下待办，而非将其标记为长期积压：

1. **优先核实 CI 故障范围**，保障后续 PR 能被可靠验证。  
   [Issue #9095](https://github.com/agentscope-ai/QwenPaw/issues/9095)

2. **为高影响且暂无直接修复的故障建立跟踪关系**：后端饱和、QQ 静默丢消息、整轮取消及 Windows 文件发送。  
   [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)、[#9101](https://github.com/agentscope-ai/QwenPaw/issues/9101)、[#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)、[#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100)

3. **明确相近修复的覆盖边界**，避免将 #9094 误认为解决所有重载问题，或将 #9090 误认为解决无界历史加载。  
   [PR #9094](https://github.com/agentscope-ai/QwenPaw/pull/9094)、[Issue #9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)、[PR #9090](https://github.com/agentscope-ai/QwenPaw/pull/9090)

**总体健康度判断**：贡献活跃、修复方向具体；但核心渠道可靠性与验证基础设施仍有风险。下一观察重点应是高影响问题能否形成直接修复、通过验证并实际合并，而非单纯增加 PR 数量。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-07**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> 统计范围为所提供的过去 24 小时数据。所有 18 条 PR 均为开放状态；PR 评论数未提供，不能据此判断讨论热度。以下涉及 PR 的改动均为提案或待合并修复，不代表已进入主分支。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **3 条 Issue 更新、18 条 PR 更新**，无 Issue 关闭、无 PR 合并或关闭，也没有新版本发布。贡献活动较活跃，但本窗口尚未形成可确认的交付成果，整体处于“修复与功能提案集中进入评审”的阶段。改动重点集中在工具路径访问边界、审批与消息投递策略、运行时配置校验，以及评测结果可信度。新增需求中，Autom 搜索接入、Telegram 语音转写回显和审批预览长度配置较贴近个人助手使用场景；项目健康度仍需结合后续评审、CI 和合并情况观察。  
相关：[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls) · [Issue 列表](https://github.com/zeroclaw-labs/zeroclaw/issues)

## 2. 项目进展

**今日没有已合并或关闭的重要 PR。** 因此，不能将下列工作计为已交付进展；它们体现的是待落地工作的方向与覆盖面。

| 方向 | 待合并进展 | 意义 |
|---|---|---|
| 文件工具访问边界 | [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120) 为 `~/` 和 Windows 驱动器路径补充 `glob_search` allowed-root 检查；[#13114](https://github.com/zeroclaw-labs/zeroclaw/pull/13114) 增加工作区符号链接指向允许根目录的测试 | 同时覆盖拒绝越界访问与允许合法访问的行为 |
| 审批与投递约束 | [#13104](https://github.com/zeroclaw-labs/zeroclaw/pull/13104) 修正首个实际执行步骤的审批；[#13101](https://github.com/zeroclaw-labs/zeroclaw/pull/13101) 限制 cron announce 收件人 | 减少不同执行路径之间的策略不一致 |
| 运行时可靠性 | [#13109](https://github.com/zeroclaw-labs/zeroclaw/pull/13109) 处理无限记忆召回边界及频道配置重载；[#13113](https://github.com/zeroclaw-labs/zeroclaw/pull/13113) 拒绝尚不支持的响应评分配置 | 降低配置与实际运行行为不一致的风险 |
| 插件管理 | [#13105](https://github.com/zeroclaw-labs/zeroclaw/pull/13105) 为旧插件迁移增加串行化锁；[#13102](https://github.com/zeroclaw-labs/zeroclaw/pull/13102) 展示严格签名策略拒绝的包 | 改善并发操作一致性和故障可诊断性 |
| 评测可信度 | [#13110](https://github.com/zeroclaw-labs/zeroclaw/pull/13110)、[#13111](https://github.com/zeroclaw-labs/zeroclaw/pull/13111)、[#13112](https://github.com/zeroclaw-labs/zeroclaw/pull/13112) 分别收紧工具调用判分、区分执行错误与负样本、抑制不完整配对的性能差值 | 避免评测“假通过”或基准比较失真 |

**进展判断：** 本日扩大了可靠性与策略边界的修复覆盖，但主分支实际前进幅度无法从本窗口的合并数据中确认。

## 3. 社区热点

### 热度数据限制
3 条 Issue 均为 **0 评论、0 👍**；18 条 PR 的 👍 均为 0，评论数缺失。因此，**没有足够数据选出“讨论最多”或“反应最多”的条目**。按关联工作密度和影响范围，值得关注的议题如下：

- **文件搜索权限边界**：Issue [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) 与修复 PR [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120) 形成直接对应，另有测试 PR [#13114](https://github.com/zeroclaw-labs/zeroclaw/pull/13114)。核心诉求是不同路径写法应接受一致的访问控制。
- **运行时配置应明确失败，而非静默降级**：Issue [#13107](https://github.com/zeroclaw-labs/zeroclaw/issues/13107) 与 PR [#13108](https://github.com/zeroclaw-labs/zeroclaw/pull/13108) 提议移除未实现的 `cloudflare` runtime，并拒绝未知类型，体现对可预测配置行为的要求。
- **Agent 评测结果是否可信**：连续三个评测相关 PR 指向判分与样本完整性问题，说明贡献者正在补强质量验证机制，而非只增加功能。相关：[工具调用评测](https://github.com/zeroclaw-labs/zeroclaw/pull/13110) · [触发试验](https://github.com/zeroclaw-labs/zeroclaw/pull/13111) · [基准配对](https://github.com/zeroclaw-labs/zeroclaw/pull/13112)。

## 4. Bug 与稳定性

以下按**潜在影响优先级**排列，不替代项目正式严重度分级。新报告的两个 Bug 均标为 **S2：行为退化**；其余问题来自 PR 描述。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| 优先核查：访问边界 | `glob_search` 对 `~/…`、Windows 驱动器路径未走绝对路径 allowed-root 检查，可能造成访问策略检查遗漏；现有数据不足以判定完整可利用范围。Issue 标注 S2。 | [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116)；已有开放修复 [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120) |
| 优先核查：审批策略 | 受监督流程原先只对编号 1 的步骤设审批门槛；若该步骤跳过，首个实际执行步骤可能未被正确拦截。 | 已有开放修复 [#13104](https://github.com/zeroclaw-labs/zeroclaw/pull/13104) |
| 优先核查：投递策略 | cron announce 可接受常规 `send_via` 会拒绝的收件地址，存在策略不一致。 | 已有开放修复 [#13101](https://github.com/zeroclaw-labs/zeroclaw/pull/13101) |
| 运行时回归 | 无限记忆召回配置直接传入后端，以及频道配置重载跟随问题。PR 作者称相关前序合并未包含评审发现的修正。 | 已有开放修复 [#13109](https://github.com/zeroclaw-labs/zeroclaw/pull/13109) |
| 登录兼容性 | Pocket ID 等基于 fosite 的发行方未返回 `token_type`，导致 introspection 模式登录令牌被拒绝。 | 已有开放修复 [#13115](https://github.com/zeroclaw-labs/zeroclaw/pull/13115) |
| S2：历史状态失真 | 频道历史首条非系统消息已不再是 trim marker，但 breadcrumb 标记仍保持 `true`，导致状态语义与实际历史不符。 | Issue [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119)；**提供的数据中未见对应修复 PR** |

本次数据未出现明确的崩溃报告；这不代表项目不存在其他崩溃问题。

## 5. 功能请求与路线图信号

以下均已形成开放 PR，具备进入后续版本的候选条件，但**没有合并或发布承诺**。

- **Autom 搜索提供商**：新增 `search_provider = "autom"` 及别名，通过一个 SERP API 接入多个搜索引擎。由 Autom 团队成员提交，属于外部生态扩展信号。  
  [PR #13117](https://github.com/zeroclaw-labs/zeroclaw/pull/13117)

- **Telegram 语音转写回显**：为每个 Telegram alias 增加默认关闭的 `send_transcript`，将语音转写发回原聊天或话题，方便用户核对识别内容。  
  [PR #13106](https://github.com/zeroclaw-labs/zeroclaw/pull/13106)

- **可配置审批预览长度**：在风险配置中新增 `approval_preview_chars`，默认保持 80 字符，兼顾现有行为与更长参数审查需求。  
  [PR #13100](https://github.com/zeroclaw-labs/zeroclaw/pull/13100)

- **配置收敛与潜在破坏性变更**：移除未实现的 `runtime.kind = "cloudflare"`，未知 runtime 类型不再静默回退到 `native`。若合并，使用这些配置的部署需要显式修正配置，而不能依赖旧回退行为。  
  [Issue #13107](https://github.com/zeroclaw-labs/zeroclaw/issues/13107) · [PR #13108](https://github.com/zeroclaw-labs/zeroclaw/pull/13108)

## 6. 用户反馈摘要

**本次没有可供提炼的 Issue 评论**，无法报告评论层面的满意度或用户共识。仅从问题正文与 PR 动机，可以归纳出以下明确诉求：

- **配置必须真实、可预测**：未实现选项和未知 runtime 不应造成误导或静默切换。  
  [#13107](https://github.com/zeroclaw-labs/zeroclaw/issues/13107)
- **现有身份服务应能正常登录**：Pocket ID 等场景暴露了 OIDC introspection 响应兼容问题。  
  [#13115](https://github.com/zeroclaw-labs/zeroclaw/pull/13115)
- **语音交互需要可核验反馈**：Telegram 转写回显可帮助用户确认助手实际接收到的文本。  
  [#13106](https://github.com/zeroclaw-labs/zeroclaw/pull/13106)
- **插件不可用时应解释原因**：严格签名策略拒绝的插件需要在查询结果中明确呈现，减少“磁盘上存在但无法使用”的排障困惑。  
  [#13102](https://github.com/zeroclaw-labs/zeroclaw/pull/13102)

这些是需求与痛点信号，不能据此推断用户整体满意或不满意。

## 7. 待处理积压

所列条目均创建于 **12 月 6—7 日**，不足以认定为“长期未响应”。当前能确认的是本窗口 **18 条 PR 全部待合并**，建议按以下顺序分流：

1. **先审策略边界修复**：文件路径检查、首个实际步骤审批、cron 收件人限制。  
   [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120) · [#13104](https://github.com/zeroclaw-labs/zeroclaw/pull/13104) · [#13101](https://github.com/zeroclaw-labs/zeroclaw/pull/13101)
2. **为尚无可见修复的 S2 问题明确负责人**：频道 breadcrumb 状态错误目前无评论，也未见对应 PR，宜先完成复现与关联。  
   [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119)
3. **核查回归修复与评审落地流程**：确认运行时修复覆盖此前评审发现的问题，并补齐验证。  
   [#13109](https://github.com/zeroclaw-labs/zeroclaw/pull/13109)
4. **为破坏性配置调整准备迁移说明**：明确受影响配置及替代方式，避免合并后升级失败。  
   [#13108](https://github.com/zeroclaw-labs/zeroclaw/pull/13108)

**总体结论：** ZeroClaw 本日呈现出较活跃的贡献输入和明显的可靠性加固倾向；短期重点应是优先审查策略边界与回归修复，并将待审工作转化为经过验证的合并成果。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*