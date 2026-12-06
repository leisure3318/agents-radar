# OpenClaw 生态日报 2026-12-06

> Issues: 75 | PRs: 71 | 覆盖项目: 13 个 | 生成时间: 2026-12-06 02:59 UTC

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
**日期：2026-12-06**  
项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据说明**：本日报基于所提供的过去 24 小时数据，详情仅覆盖展示的 50 条 Issues 与 30 条 PR。PR 的 `CLOSED` 状态无法区分“已合并”与“未合并关闭”；评论正文、PR 评论数及完整发布说明未提供，因此不将关闭等同于修复上线，也不推断评论观点或长期无人响应情况。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **75 条 Issue 更新、71 条 PR 更新及 1 个版本发布**，开发与问题分诊活跃度高；其中 Issues 新开/活跃 56 条、关闭 19 条，PR 待合并 48 条、合并/关闭 23 条。今日工作明显聚焦于**长会话状态、升级可靠性、消息路由及模型供应商兼容性**，多项问题已有对应修复 PR，但仍处于开放状态。稳定性方面，出现了 **3 项值得优先跟进的 P1 问题**，涉及 Beta 升级阻断、Telegram 配置热重启及原生 Codex 多分钟响应准备。项目同时发布面向 Gateway 的 `extended-stable` 版本，反映其正在并行维护稳定部署需求与主线演进；不过，活跃度高不等于修复已交付，当前仍需重点观察审查、合并与发布验证速度。  
[项目动态](https://github.com/openclaw/openclaw/activity)

## 2. 版本发布

### v2026.10.35：Gateway 专用 extended-stable 版本

[发布页面](https://github.com/openclaw/openclaw/releases/tag/v2026.10.35)

- **定位**：仅面向 Gateway，官方描述为目前相当于 LTS 的 `extended-stable` 发布。
- **代码基线**：以 2026 年 10 月末的 OpenClaw 为基础，叠加关键安全更新、可靠性与性能修复，以及新模型支持等功能。
- **适用判断**：对优先追求部署稳定性、而非追随最新主线功能的 Gateway 用户，值得评估。
- **破坏性变更**：提供的说明被截断，**无法确认是否存在破坏性变更、具体安全修复或数据库迁移要求**，不能据此宣称“无破坏性变更”。
- **迁移注意事项**：此版本号虽然早于当前 12 月主线，但属于独立维护定位，不应简单视作全量最新版。建议升级前核对完整发布说明、支持的客户端及插件组合，并备份配置与会话数据库。

**特别提醒**：下文所列 12 月主线/Beta 问题，不能据现有数据认定已包含在本次 extended-stable 修复范围内。

## 3. 项目进展

### 今日已关闭的重要 PR

以下 PR 均已关闭，但数据不足以确认是否合并，因而仅说明其处理方向，不将其计为已交付能力。

| PR | 推进方向与用户价值 | 当前可确认状态 |
|---|---|---|
| [#213632](https://github.com/openclaw/openclaw/pull/213632) | 修正飞书发送者级会话的 Agent 路由，避免群消息落到备用 Agent，进而采用错误的工具与权限集合。属于 P1、安全相关工作。 | 已关闭，合并情况待核实 |
| [#213624](https://github.com/openclaw/openclaw/pull/213624) | 对仅更新 Agent 版本元数据的迁移，跳过未变化会话表的同步完整性扫描，针对升级后启动耗时。 | 已关闭，合并情况待核实 |
| [#213683](https://github.com/openclaw/openclaw/pull/213683) | 保留量化 DeepSeek V4.1 Flash 在工具调用过程中的 reasoning，改善多轮工具交互的上下文连续性。 | 已关闭，合并情况待核实 |
| [#213548](https://github.com/openclaw/openclaw/pull/213548) | 在保存精确 worktree 状态前拒绝无效 Git 元数据，强化仓库对象存储的输入校验。 | 已关闭，合并情况待核实 |
| [#213669](https://github.com/openclaw/openclaw/pull/213669)、[#213686](https://github.com/openclaw/openclaw/pull/213686) | 分别改善离线归档比较测试、复用进程就绪检测，主要提升 CI 可重复性与测试维护性。 | 已关闭，合并情况待核实 |

### 主线仍在推进的关键工作

- **长会话压缩保真**：P1 PR [#213437](https://github.com/openclaw/openclaw/pull/213437) 尝试在多次压缩后保留目标、决策与用户消息，是个人助手持续执行任务的核心基础。
- **运行时上下文一致性**：[#213523](https://github.com/openclaw/openclaw/pull/213523) 提议将运行时上下文改为 append-only，减少上下文位置、角色变化及 Google 缓存前缀丢失问题。
- **云会话启动体验**：[#213671](https://github.com/openclaw/openclaw/pull/213671) 优化快照启动等待；[#213662](https://github.com/openclaw/openclaw/pull/213662) 将首条提示在设备启动期间纳入 Gateway 队列。

**进展判断**：今日推进主要体现为可靠性修复与基础设施治理，而非大规模新功能交付。总计 23 条 PR 合并/关闭说明处理活动较多，但无法据此计算真实合并数或交付率。

## 4. 社区热点

### 讨论最多的可见 Issues

| 议题 | 评论数 | 背后的诉求 |
|---|---:|---|
| [#213148：长会话中工具突然不可用](https://github.com/openclaw/openclaw/issues/213148) | 6 | 即使配置允许工具，陈旧或部分 checkpoint 后仍报“本轮不可用”。用户需要工具权限与会话恢复结果保持一致。 |
| [#213530：WebChat 同一回复重复显示图片](https://github.com/openclaw/openclaw/issues/213530) | 5 | 工具输出与显式附件应正确去重，避免用户误判生成结果。Issue 已关闭，交付状态未明。 |
| [#213269：自动化创建成功却提示回复失败](https://github.com/openclaw/openclaw/issues/213269) | 5 | 后台操作结果与前端回合状态不一致，容易诱发重复操作；报告涉及本地 `qwen3.5-9b`。 |
| [#213419：Android 模型刷新横幅无操作入口](https://github.com/openclaw/openclaw/issues/213419) | 4 | 未配置 OpenAI 时仍出现持续提示，且缺少所承诺的 Refresh 按钮，说明错误提示需要可执行的恢复路径。 |

**热度边界**：展示条目的 👍 均为 0，PR 评论数为 `undefined`，不能据此建立 PR 热度榜。上述议题是“可见样本中评论最多”，并非广泛共识或完整社区排名。

## 5. Bug 与稳定性

### P1：优先处理

| 问题 | 风险与影响 | Fix PR |
|---|---|---|
| [#213622：升级至 2026.12.6-beta.1 被拒绝](https://github.com/openclaw/openclaw/issues/213622) | 使用 sandbox `scope: session`、schema 43 Agent 数据库的配置，在候选版本检查阶段失败；报告明确标为 **Beta release blocker**。 | 展示数据中未见明确对应 PR |
| [#213571：Telegram 热重启升级为整个 Gateway 重启](https://github.com/openclaw/openclaw/issues/213571) | 禁用账户的非环境变量 SecretRef token 影响已启用账户的停止流程，使小范围配置变更扩大为服务级重启。 | 未见明确对应 PR |
| [#213654：原生 Codex 准备提示耗时数分钟](https://github.com/openclaw/openclaw/issues/213654) | 2026.12.3 的持久 Telegram 会话出现约 4–6.5 分钟准备耗时，伴随 watchdog 失败和后续回复被抑制。 | 未见明确对应 PR |

### P2：安全、状态与消息可靠性

| 问题 | 风险与进展 | Fix PR |
|---|---|---|
| [#213572：MCP 启动告警打印完整 URL 路径](https://github.com/openclaw/openclaw/issues/213572) | URL 已标记为 `url-secret`，但失败日志仍暴露路径，需安全审查。 | 未见明确对应 PR |
| [#213655：HTTP 调试捕获脱敏不一致](https://github.com/openclaw/openclaw/issues/213655) | 请求与 debug capture 的脱敏策略需对齐，属于安全加固。 | 标记关联开放 PR，但未提供编号 |
| [#213678：上下文 outbox 无法完成提交](https://github.com/openclaw/openclaw/issues/213678) | `lossless-claw` 下记录停留在 `admitted`，报告称下一次运行时被静默丢弃。 | 未见明确对应 PR |
| [#213148：checkpoint 后工具不可用](https://github.com/openclaw/openclaw/issues/213148) | 长会话工具能力与配置脱节，影响连续任务执行。 | 未见明确对应 PR |
| [#213684：TUI 将草稿误发到 main](https://github.com/openclaw/openclaw/issues/213684) | 记忆会话打开失败后切换目标，但保留草稿，存在发送到非预期会话的风险。 | 未见明确对应 PR |
| [#213652：迁移 Telegram 自动化残留旧 topic](https://github.com/openclaw/openclaw/issues/213652) | topic ID 仅在聊天内有效，跨聊天保留可能导致错误投递。 | [#213661](https://github.com/openclaw/openclaw/pull/213661)，开放 |
| [#213543](https://github.com/openclaw/openclaw/issues/213543)、[#213400](https://github.com/openclaw/openclaw/issues/213400)：安装目录迁移后插件加载失败 | A2A、Reef 等插件 SDK 解析受影响，涉及发行包移动及 macOS 更新流程。 | [#213562](https://github.com/openclaw/openclaw/pull/213562)，开放 |

### 兼容性与成本记录

- **TypeSafe/Ollama 模型标签被破坏**：带 `:tag` 的模型 ID 引发 404 或不透明错误；已有开放修复 [#213687](https://github.com/openclaw/openclaw/pull/213687)。[Issue #213663](https://github.com/openclaw/openclaw/issues/213663)
- **Deepgram 固定默认模型后忽略自定义端点**：可能把请求发往非预期 endpoint；已有开放修复 [#213682](https://github.com/openclaw/openclaw/pull/213682)。[Issue #213649](https://github.com/openclaw/openclaw/issues/213649)
- **Cortecs 成本被放大约百万倍**：问题指向报表单位解释，**不是实际收费被放大**；修复 [#213616](https://github.com/openclaw/openclaw/pull/213616) 尚需证明材料。[Issue #213505](https://github.com/openclaw/openclaw/issues/213505)

另需注意：[“memory forget”遗漏 dreaming 报告中的引文 #213642](https://github.com/openclaw/openclaw/issues/213642) 虽已关闭，但仍带有 `linked-pr-open` 标记，不能仅凭关闭状态认定隐私删除已完整生效。

## 6. 功能请求与路线图信号

### 明确提出、尚待产品决策的需求

- **全局禁用 Control UI 分屏**：希望避免每个会话单独关闭、浏览器持续恢复布局；未见对应实现 PR。[#213666](https://github.com/openclaw/openclaw/issues/213666)
- **开放 Antigravity 的 Claude/GPT 模型目录**：用户希望使用同一 Google AI Ultra 账户下运行时可见、但 OpenClaw 客户端未列出的模型。[#213644](https://github.com/openclaw/openclaw/issues/213644)
- **严格单次推理及独占 OAuth profile**：要求 fail-closed、最多一个推理 HTTP 请求，体现对认证选择和请求行为可预测性的需求。[#213646](https://github.com/openclaw/openclaw/issues/213646)
- **AssetFeed embedding/OCR provider**：贡献者先询问接纳意愿及 bundled/ClawHub 分发方式，仍处于方案讨论阶段。[#213611](https://github.com/openclaw/openclaw/issues/213611)

### 值得观察的近期变更

- **移动端语音交互完善**：[#213630](https://github.com/openclaw/openclaw/pull/213630) 改善键盘上方的听写与设置布局；[#213679](https://github.com/openclaw/openclaw/pull/213679) 尝试在申请麦克风权限前明确转录服务配置要求。已有实现，但后者仍等待作者处理。
- **Dreaming 从内置功能中退役**：大型开放 PR [#213579](https://github.com/openclaw/openclaw/pull/213579) 提议停止内置调度与入口，同时保留已有记忆和用户维护的自动化。这是重要产品边界调整，**尚不能视为正式落地路线图**。
- **小范围兼容修复更接近交付候选**：TypeSafe 标签保留、Deepgram endpoint 保留等 PR 已有实现且标记待维护者审阅，但没有证据确认会进入下一版本。[#213687](https://github.com/openclaw/openclaw/pull/213687)、[#213682](https://github.com/openclaw/openclaw/pull/213682)

## 7. 用户反馈摘要

由于没有评论正文，以下仅提炼自 Issue 描述，而非对讨论情绪的推断。

- **长期运行助手的首要诉求是连续性**：工具不可用、压缩遗忘、Codex 准备过慢共同表明，用户在实际使用持久会话与自动化，不能接受每轮“重新开始”。[#213148](https://github.com/openclaw/openclaw/issues/213148)、[#213654](https://github.com/openclaw/openclaw/issues/213654)
- **失败提示必须与实际结果一致**：自动化已创建却显示失败，会削弱用户信任并增加重复操作风险。[#213269](https://github.com/openclaw/openclaw/issues/213269)
- **本地及兼容供应商用户要求配置被严格遵守**：模型标签、endpoint、SecretRef 与成本单位问题，集中体现兼容层不能只匹配接口形状，还需保留供应商语义。[#213663](https://github.com/openclaw/openclaw/issues/213663)、[#213649](https://github.com/openclaw/openclaw/issues/213649)、[#213505](https://github.com/openclaw/openclaw/issues/213505)
- **多端体验仍有明显细节摩擦**：macOS 韩文组合输入、拖文件变成路径、iOS 重复播报等问题影响日常可用性。[#213689](https://github.com/openclaw/openclaw/issues/213689)、[#213406](https://github.com/openclaw/openclaw/issues/213406)、[#213635](https://github.com/openclaw/openclaw/issues/213635)

现有样本主要是缺陷报告，没有足够材料总结用户满意度或正向评价比例。

## 8. 待处理积压与维护者关注项

**无法识别真正的“长期未响应积压”**：可见条目多在 12 月 5–6 日创建，且缺少维护者回复时间。以下是当前待处理重点，而非已证实的长期失管项。

| 优先级 | 建议关注 | 具体待办 |
|---|---|---|
| 最高 | [Beta 升级阻断 #213622](https://github.com/openclaw/openclaw/issues/213622) | 明确候选发布是否阻断、迁移修复及受影响配置范围。 |
| 高 | [Telegram 热重启 #213571](https://github.com/openclaw/openclaw/issues/213571)、[Codex 延迟 #213654](https://github.com/openclaw/openclaw/issues/213654) | 补足复现与责任定位，避免局部故障扩大为 Gateway 中断或消息缺失。 |
| 高 | [上下文压缩 #213437](https://github.com/openclaw/openclaw/pull/213437)、[append-only 重构 #213523](https://github.com/openclaw/openclaw/pull/213523) | 两项均为 XL 变更，应重点审查会话兼容性、跨供应商行为及回归覆盖。 |
| 高 | [Dreaming 退役 #213579](https://github.com/openclaw/openclaw/pull/213579) | 明确数据保留、调度停用与迁移沟通，并与记忆主题修复协调范围。 |
| 中高 | [插件迁移修复 #213562](https://github.com/openclaw/openclaw/pull/213562)、[Deepgram 修复 #213682](https://github.com/openclaw/openclaw/pull/213682) | 已标记待维护者审阅，可优先核查验证材料并推进处理。 |

### 总体健康度判断

**开发活跃度高，稳定性治理投入明显；交付确定性与升级安全仍需加强。** 当前最值得跟踪的不是 PR 数量继续增长，而是 P1 阻断项能否闭环、安全相关修复是否完成验证，以及开放修复最终进入哪个发布通道。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-06｜基于所提供的过去 24 小时社区动态**

> **口径说明**：Issues、PR 数均为窗口内“更新条目数”，不是新增数或当前积压总量；部分项目明细仅覆盖样本。`CLOSED` 不能等同于已合并，无活动也不代表项目停滞。以下技术定位主要依据当日工作方向，不作为完整产品能力清单。

## 1. 生态全景

个人 AI 助手开源生态今日的重心，是从“增加能力”转向**保障长期运行、配置可信和操作可恢复**。13 个项目合计记录 **130 条 Issue 更新、156 条 PR 更新及 1 个版本发布**，其中 OpenClaw 与 Hermes Agent 占 Issue/PR 更新总量约 **86%**，活动明显集中。长会话连续性、多入口状态一致性、供应商兼容和细粒度权限，是跨项目反复出现的工程难题。多数改动仍处于提案或待审阶段，因此当前更应关注**修复验证与发布闭环**，而非仅比较 PR 数量。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 75 | 71 | **1：v2026.10.35**，Gateway extended-stable | 活跃度最高；稳定性治理深入，但存在 3 项优先关注的 P1 问题，升级风险需跟踪 |
| **Hermes Agent** | 50 | 50 | 无 | 高活跃；Desktop、云端和后台任务并行打磨，审批与隔离一致性值得优先核查 |
| **NanoBot** | 0 | 13 | 无 | 体验与工程治理集中推进；13 条 PR 均关闭，但合并及交付结果未知 |
| **ZeroClaw** | 2 | 13 | 无 | 会话架构与正确性修复并进；12 条 PR 开放，交付效果待验证 |
| **CoPaw** | 1 | 6 | 无 | 需求到实现链路清晰；压缩方案重复，需收敛评审 |
| **LobsterAI** | 2 | 1 | 无 | 小规模问题受理与修复；路径边界问题需优先确认影响 |
| **NanoClaw** | 0 | 2 | 无 | 镜像与工具链维护为主；两项均待合并，仓库归属需核实 |
| PicoClaw | 0 | 0 | 无活动记录 | 单日数据不足以评价维护健康度 |
| NullClaw | 0 | 0 | 无活动记录 | 同上 |
| IronClaw | 0 | 0 | 无活动记录 | 同上 |
| TinyClaw / TinyAGI | 0 | 0 | 无活动记录 | 同上 |
| Moltis | 0 | 0 | 无活动记录 | 同上 |
| ZeptoClaw | 0 | 0 | 无活动记录 | 同上 |
| **合计** | **130** | **156** | **1** | 活跃集中，实际合并率无法计算 |

**数据注意事项：**
- OpenClaw、Hermes 的总量高于所展示明细，分析不能视为覆盖全部更新。
- NanoClaw 的 PR 指向 `nanocoai/nanoclaw`，与目标仓库 `qwibitai/nanoclaw` 不一致。
- CoPaw 条目指向 `agentscope-ai/QwenPaw`，应核实命名或仓库对应关系。

## 3. OpenClaw 在生态中的定位

### 综合型助手基础设施，正在承担较复杂的运行治理

OpenClaw 当日工作横跨 Gateway、多渠道消息、会话存储、模型供应商、插件和移动端，体现出**综合型个人助手平台**的工程特征。相较之下，NanoBot 更集中于 WebUI/TUI 使用流程，Hermes 更突出 Desktop、Portal、多 Profile 与后台协作，ZeroClaw 则有明显的跨入口会话统一与模块化信号。

### 相对优势

- **问题发现与修复覆盖面广**：146 条 Issue/PR 更新，为本组最高；涉及路由、权限、迁移、上下文、供应商语义等多个关键层。
- **开始区分稳定部署与主线演进**：Gateway 专用 extended-stable 是本日唯一发布，为不追随主线的部署提供了独立选择。
- **长期任务连续性投入明确**：压缩保真、append-only 上下文、checkpoint 后工具可用性等工作，直接面向持久助手的核心可靠性。

### 主要约束

功能面广，也意味着跨组件回归风险更高：Beta 升级阻断、Telegram 热重启扩大为 Gateway 重启、Codex 多分钟准备耗时，分别触及**升级、服务隔离和响应时延**。稳定通道的存在不能证明这些主线问题已经解决。

### 社区规模应如何比较

OpenClaw 当日 Issue/PR 更新量约为 Hermes 的 **1.46 倍**，可见 Issue 最高评论数为 6，Hermes 为 2；这支持“**本窗口活动量和可见讨论量领先**”，但不足以判断长期社区规模、用户基数或维护者数量。NanoBot 的 13 条 PR 中 12 条来自同一作者，也说明**提交密度不能替代贡献者多样性**。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求及含义 |
|---|---|---|
| **长期会话连续性** | OpenClaw、Hermes、ZeroClaw | 分别关注压缩保真与工具恢复、长历史分页与缓存学习、跨入口持久化及裁剪上下文；关键是恢复后行为一致，而不只是保存聊天记录 |
| **失败可见、操作可恢复** | NanoBot、OpenClaw、Hermes、LobsterAI | 区分认证失败与未配置、避免操作成功却报失败、明确 Stop 语义、补齐插件打开入口 |
| **权限与隔离细粒度化** | OpenClaw、Hermes、ZeroClaw、LobsterAI | Agent 路由与秘密脱敏、审批及禁网配置、Telegram 话题级信任、技能目录边界检查 |
| **供应商及工具语义保真** | OpenClaw、NanoBot、Hermes、ZeroClaw | 保留模型标签与 endpoint、准确呈现认证错误、支持鉴权本地模型发现、防止 Schema 清理丢失约束 |
| **环境兼容与部署可靠性** | OpenClaw、NanoBot、Hermes、CoPaw | 插件安装目录迁移、复用已有 Bun、外部程序路径降级、Linux 浏览器启动检测 |
| **性能与资源治理** | OpenClaw、Hermes、NanoBot、CoPaw、ZeroClaw | 启动与推理准备耗时、历史读取与空会话积累、CI 提速、静态资源压缩、可观测性模块拆分 |

其中，CoPaw 报告的最大资源包压缩后体积减少约 **69.5%**，是少数带量化收益的反馈；但该数值不能直接解释为页面加载时间同幅下降。

## 5. 差异化定位分析

下表为**当日工作折射出的定位**，不是对各项目全部能力的排名。

| 项目 | 功能侧重 | 更贴近的使用群体 | 技术路线信号 |
|---|---|---|---|
| **OpenClaw** | 多渠道、长会话、Gateway 与插件协同 | 需要持续运行、多端接入和多供应商配置的用户及部署者 | 围绕 Gateway、上下文、路由和存储协同治理；并行维护稳定通道 |
| **Hermes Agent** | Desktop/Portal、多 Profile、后台任务与人机协作 | 同时管理多个机器人或异步任务的桌面、云端用户 | 强调前端控制与后台任务解耦，以及云端认证一致性 |
| **NanoBot** | WebUI/TUI、模型配置、终端工作流 | 重视终端效率、直接部署和低摩擦接入的开发者 | 多界面体验统一、运行时兼容与 CI 优化并进 |
| **ZeroClaw** | 跨入口会话、工具正确性、细粒度授权 | 多入口集成、自动化和权限敏感场景的开发者 | 类型化事件历史、统一持久化、独立 crate 拆分 |
| **CoPaw** | Console、浏览器集成、入口个性化 | 直接部署 Console、使用浏览器自动化的用户 | 应用内性能优化与浏览器环境适配 |
| **LobsterAI** | 客户端插件和技能管理 | 使用图形化客户端及插件工作流的用户 | 插件入口与目录边界治理；账号服务可用性也是使用约束 |
| **NanoClaw** | 本日仅见运行镜像与开发工具维护 | 本窗口主要反映维护者、贡献者需求 | 固定镜像摘要与提交钩子治理；不足以判断完整产品路线 |

其余六个项目无活动记录，不能据此补充架构、资源占用或用户定位结论。

## 6. 社区热度与成熟度

### 活跃度分层

1. **高密度迭代：OpenClaw、Hermes Agent**  
   工作覆盖面广，真实部署反馈具体。两者同时呈现功能演进与质量治理，而非单纯扩张；需要重点观察待审改动能否转化为可验证发布。

2. **集中推进：NanoBot、ZeroClaw**  
   均有 13 条 PR 更新，但方向不同：NanoBot 更偏**体验与工程质量巩固**；ZeroClaw 同时推进大型会话架构和小型正确性修复，具有更明显的结构性演进信号。

3. **专项改进：CoPaw、LobsterAI、NanoClaw**  
   聚焦加载性能、浏览器兼容、插件入口、路径检查和维护工具，属于针对性修补窗口，不能由此推断整体研发速度。

4. **本窗口静默：其余六个项目**  
   无法区分正常维护间歇、发布周期差异或活跃度变化，需要更长时间序列。

### 成熟度判断边界

- **规模大不等于更稳定**：OpenClaw 的稳定通道体现部署分层意识，但主线仍有高优先级风险。
- **Issue 少不等于缺陷少**：NanoBot 零 Issue 更新，却有多个修复类 PR。
- **需求响应快不等于交付快**：ZeroClaw、CoPaw 已形成问题与实现配对，但合并、CI 和发布结果仍缺失。
- **不能建立可靠的“社区热度榜”**：PR 评论数普遍缺失，展示条目点赞均为零，现有数据更适合比较工程活动，而非用户认同度。

## 7. 值得关注的趋势信号

### ① 竞争重心从“能调用工具”转向“能持续正确执行”
压缩遗忘、checkpoint 后工具不可用、跨入口历史不一致，都说明持久助手的核心难题是状态连续性。  
**开发参考：**将压缩、恢复、重启和跨入口切换纳入回归测试，验证目标、权限、工具状态和任务结果，而不只检查消息是否保留。

### ② 异步协作正在推动交互模型变化
Hermes 的 “Waiting on you” 收件箱需求，以及 Stop 保留后台任务的提案，表明聊天窗口已不足以承载多任务协作。  
**开发参考：**区分“停止回复”“取消任务”“结束进程”，为待确认决策提供可持久化队列。

### ③ 配置承诺正在成为产品可信度的核心
禁网未覆盖探测容器、手动审批可能未生效、自定义 endpoint 被忽略，均触及用户对控制权的预期。  
**开发参考：**把配置视为可测试的行为契约，对关键权限与目标端点提供明确校验和审计信息。

### ④ 兼容层需要保留语义，而非仅兼容接口形状
模型标签、Schema 组合约束、认证状态和成本单位，正在成为实际故障来源。  
**开发参考：**建立供应商语义测试矩阵，覆盖标识符、工具调用、多轮上下文、鉴权和计量单位。

### ⑤ 稳定通道与可追溯交付的重要性上升
OpenClaw 的 extended-stable 是明确的部署分层信号；多个项目同时暴露迁移、依赖和运行时兼容问题。  
**开发参考：**为关键修复建立“问题—提交—测试—版本”链路，并提供升级备份、兼容矩阵及回滚路径。

### ⑥ 资源效率已扩展到整个运行链路
上下文缓存、空会话存储、首屏传输、CI 和启动时延同时受到关注，说明成本优化已不局限于 token。  
**开发参考：**联合衡量响应时延、上下文占用、存储增长、网络传输和维护成本。

---

**综合结论：**OpenClaw 在本窗口呈现最广的工程覆盖面和唯一的稳定通道发布；Hermes 的突出信号是桌面与异步任务协作；NanoBot 更集中于使用体验及工程质量；ZeroClaw 更值得关注统一会话与权限架构。对技术决策者而言，选型不宜按单日活动量排序，应优先验证自身关键场景中的**连续执行能力、权限一致性、升级可回滚性，以及修复能否追溯到实际版本**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-06｜项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **数据口径**：本报按提供的“过去 24 小时”清单统计，其中部分记录更新时间为 12 月 5 日。13 条 PR 均标记为 `CLOSED`，缺少合并字段，**不能据此认定全部已合并**；下文描述的是 PR 提出的改动，是否进入主分支仍需核验。评论数为 `undefined`，不视为零。

## 1. 今日速览

统计窗口内共有 **13 条 PR 更新、0 条 Issue 更新、0 个新版本发布**，开发活动主要集中在 WebUI 易用性、TUI 交互和 CI 稳定性，属于较活跃的体验打磨周期。13 条 PR 中，12 条来自同一作者，体现出集中推进的维护节奏，但无法据此判断社区参与广度。重要工作包括配置与认证错误反馈、终端运行时兼容、历史消息编辑，以及 CI 提速后的回归修复。整体上，项目在“让失败可见、让操作可恢复”方面有明确推进，但实际交付程度仍需结合合并记录和测试结果确认。  
相关：[PR 清单](https://github.com/HKUDS/nanobot/pulls?q=is%3Apr)

## 2. 项目进展

### WebUI：集中改善配置流程与错误反馈
- **模型配置流程完善**：修正上游 401/403 被误判为“未配置”的问题，并改进配置校验、保存流程、Provider 排序和本地模型加载，减少用户在接入模型时的误操作与排障成本。  
  [#7003](https://github.com/HKUDS/nanobot/pull/7003)
- **失败路径显性化**：补充模型未配置、连接断开等场景的提示，并涉及 `hashchange` 认证处理和恢复指引，针对“点击后没有反馈”的体验问题进行修补。  
  [#7006](https://github.com/HKUDS/nanobot/pull/7006)
- **设置与移动端体验**：为手动运行时配置增加未保存离开保护，提供重启 Toast，并恢复移动端退出登录入口。  
  [#7005](https://github.com/HKUDS/nanobot/pull/7005)
- **布局与反馈规范化**：区分聊天面板的默认自动固定与用户显式固定，在受限视图中减少遮挡；通过 ESLint 和文档约束统一使用共享 Toast，降低提示交互碎片化。  
  [#7004](https://github.com/HKUDS/nanobot/pull/7004) · [#7009](https://github.com/HKUDS/nanobot/pull/7009)

### TUI：增强编辑能力与多终端可观察性
- **双击 Escape 编辑历史消息**：在空输入框、会话空闲等条件下进入历史用户消息选择与编辑流程，使纠正提示词不再只能依赖追加说明。  
  [#7001](https://github.com/HKUDS/nanobot/pull/7001)
- **通过 OSC 7501 上报面板状态**：兼容终端可展示正在工作、需要关注或结果就绪等状态，适合同时运行多个 NanoBot 终端的场景。该能力依赖终端支持。  
  [#7008](https://github.com/HKUDS/nanobot/pull/7008)
- **源码启动兼容已有 Bun**：源码 TUI 启动器接受 PATH 上稳定版 Bun `>=1.3.0, <1.5.0`，减少因下载指定版本失败而无法打开终端的情况。此调整不应扩大解读为所有安装方式的运行时策略变更。  
  [#7010](https://github.com/HKUDS/nanobot/pull/7010)

### 工程与自动化：提效，同时补齐回归修复
- **CI 提速与测试影响分析**：引入执行层并行、缓存和模块级 Test Impact Analysis，方案强调保留回归检查与持久化安全保证；后续又针对 Python 3.14 的 coverage context 故障提出专门修复。摘要未提供可核验的提速比例。  
  [#6999](https://github.com/HKUDS/nanobot/pull/6999) · [#7007](https://github.com/HKUDS/nanobot/pull/7007)
- **CLI 与触发器可靠性**：改善静态 WebSocket 校验错误呈现、host 保留及生命周期/PATH 说明；触发器复制命令则针对正确 gateway，并展示最近收到的消息，降低跨工作目录运行时的队列错投风险。  
  [#7002](https://github.com/HKUDS/nanobot/pull/7002) · [#6998](https://github.com/HKUDS/nanobot/pull/6998)
- **文档维护**：调整 README 的版本入口和可读性。摘要中引用 `v0.4.2`，**不代表当天发布了该版本**。  
  [#7000](https://github.com/HKUDS/nanobot/pull/7000)

**推进判断**：本轮更接近一次跨界面的稳定性与可用性收敛，而非核心 Agent 能力的大规模扩展；覆盖范围较广，但尚不能量化已交付比例。

## 3. 社区热点

**本次数据不足以评选“讨论最热”条目**：没有 Issue 更新，PR 评论数缺失，且全部 PR 的 👍 均为 0。以下仅按变更集中度识别关注主题，不代表社区热度排名：

| 关注主题 | 背后诉求 | 相关链接 |
|---|---|---|
| 模型接入与错误提示 | 用户需要区分认证失败、未配置和连接故障，并知道下一步如何恢复 | [#7003](https://github.com/HKUDS/nanobot/pull/7003)、[#7006](https://github.com/HKUDS/nanobot/pull/7006) |
| 多终端交互 | 减少查看会话全文和纠正历史输入的成本 | [#7008](https://github.com/HKUDS/nanobot/pull/7008)、[#7001](https://github.com/HKUDS/nanobot/pull/7001) |
| CI 效率与可信度 | 缩短反馈周期，同时避免测试选择或运行环境变化削弱质量保障 | [#6999](https://github.com/HKUDS/nanobot/pull/6999)、[#7007](https://github.com/HKUDS/nanobot/pull/7007) |

## 4. Bug 与稳定性

以下按**潜在影响**排序，不是新增官方严重性定级；列出的 Bug PR 均带 `priority: p2`。均已有对应修复 PR，但状态仅能确认关闭。

| 优先关注 | 问题与影响 | Fix PR |
|---|---|---|
| 高 | **Python 3.14 CI 回归**：摘要明确指出主分支 push 的 coverage 作业出现确定性失败；修复方案是在启用 `--cov-context` 时设置 `COVERAGE_CORE=ctrace` | [#7007](https://github.com/HKUDS/nanobot/pull/7007) |
| 高 | **源码 TUI 启动受阻**：已有兼容 Bun 仍触发下载，网络超时可导致终端无法打开 | [#7010](https://github.com/HKUDS/nanobot/pull/7010) |
| 中 | **模型配置误诊与静默失败**：认证错误被误报、未配置模型时发送反馈不足，增加首次接入难度 | [#7003](https://github.com/HKUDS/nanobot/pull/7003)、[#7006](https://github.com/HKUDS/nanobot/pull/7006) |
| 中 | **配置编辑与会话管理缺陷**：未保存配置缺少退出保护，重启反馈不足，移动端退出登录入口需恢复 | [#7005](https://github.com/HKUDS/nanobot/pull/7005) |
| 中 | **CLI 配置错误可见性及 host 保留问题**：可能影响部署排障与连接配置理解；不能据摘要认定存在已证实的安全漏洞 | [#7002](https://github.com/HKUDS/nanobot/pull/7002) |
| 较低 | **聊天浮层遮挡或固定行为不符合预期**：主要影响受限视图中的布局和操作体验 | [#7004](https://github.com/HKUDS/nanobot/pull/7004) |

本次数据未提供崩溃日志、数据丢失报告或生产影响范围，不能进一步判断事故规模。

## 5. 功能请求与路线图信号

没有新增 Issue 可用于确认用户提出的功能请求；以下是从已有 PR 推断的近期方向，**不是官方版本承诺**：

- **更完整的终端工作流**：历史消息编辑与面板状态上报同时出现，说明 TUI 正向日常高频使用体验完善。若相关 PR 已合并，属于后续版本值得关注的候选能力。  
  [#7001](https://github.com/HKUDS/nanobot/pull/7001) · [#7008](https://github.com/HKUDS/nanobot/pull/7008)
- **更可靠的自动化操作**：正确定位 gateway 的触发器命令和最近消息展示，指向多工作区、脚本调用场景的可用性增强。  
  [#6998](https://github.com/HKUDS/nanobot/pull/6998)
- **统一的错误恢复体验**：多项配置修复配合共享 Toast 约束，显示维护重点不只是增加功能，也包括统一失败提示与恢复路径。  
  [#7006](https://github.com/HKUDS/nanobot/pull/7006) · [#7009](https://github.com/HKUDS/nanobot/pull/7009)

## 6. 用户反馈摘要

**没有 Issue 评论原文，因此无法提炼可验证的用户满意度或直接用户评价。** PR 描述反映的使用痛点主要包括：

- **受限网络环境**：本地已有可用运行时，仍因外部下载失败无法启动。  
  [#7010](https://github.com/HKUDS/nanobot/pull/7010)
- **首次配置模型**：认证与配置状态混淆，发送失败缺乏明确原因和恢复指引。  
  [#7003](https://github.com/HKUDS/nanobot/pull/7003) · [#7006](https://github.com/HKUDS/nanobot/pull/7006)
- **多会话与自动化使用**：需要快速识别终端状态、修正历史输入，以及避免脚本命令指向错误队列。  
  [#7008](https://github.com/HKUDS/nanobot/pull/7008) · [#7001](https://github.com/HKUDS/nanobot/pull/7001) · [#6998](https://github.com/HKUDS/nanobot/pull/6998)

## 7. 待处理积压

本次没有开放 Issue、待合并 PR 或历史响应时间数据，**无法识别长期未响应条目，也不能据此认定项目没有积压**。建议维护者优先核验：

1. **关闭是否代表交付**：检查关键修复的合并状态、替代提交与版本归属，尤其是启动阻断及配置流程问题。  
   [#7010](https://github.com/HKUDS/nanobot/pull/7010) · [#7003](https://github.com/HKUDS/nanobot/pull/7003)
2. **CI 回归是否完整收敛**：确认 Python 3.14 修复后的主分支作业结果，以及测试影响分析的保守回退机制是否有效。  
   [#7007](https://github.com/HKUDS/nanobot/pull/7007) · [#6999](https://github.com/HKUDS/nanobot/pull/6999)

**健康度结论**：开发推进积极，体验修复和工程治理同步展开；但合并状态、测试结果及社区讨论数据不足，当前更适合评价为“维护活跃、交付效果待核验”，而非已确认稳定性全面提升。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-06**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **统计口径**：过去 24 小时共有 50 条 Issue、50 条 PR 更新；下文分析基于提供的 30 条 Issue 和 20 条 PR 明细。PR 评论数字段缺失，且未提供评论正文、合并记录和完整历史，因此不将“关闭”等同于“已合并”，也不据此判断长期无人响应。

## 1. 今日速览

过去 24 小时，项目共有 **100 条 Issue/PR 更新**，开发与反馈活动活跃；其中 Issue 新开或活跃 45 条、关闭 5 条，PR 待合并 40 条、已合并或关闭 10 条。今日可见工作主要围绕 **Desktop/Webapp 体验、云端认证兼容、会话性能和运行可靠性**，例如 [停止操作语义调整 #164809](https://github.com/NousResearch/hermes-agent/pull/164809) 与 [Webapp 认证兼容 #164802](https://github.com/NousResearch/hermes-agent/pull/164802)。用户反馈则集中于审批边界、配置升级、后台任务调度及插件行为，说明真实部署正在暴露更多跨组件问题。**今日无新版本发布**；整体呈现“高活跃、持续修补”的状态，但待合并项较多，修复从提出到交付的速度仍需观察。

## 2. 项目进展

### 已关闭事项：有进展信号，但不能直接认定已交付

| 事项 | 当前状态 | 对项目的意义 |
|---|---|---|
| [配置迁移破坏 YAML #164823](https://github.com/NousResearch/hermes-agent/issues/164823) | Issue 已关闭 | 涉及 `v56 → v57` 迁移删除 `delegation` 唯一有效键后生成多余 `{}`。这是升级可靠性问题，但资料未给出修复提交或关闭原因。 |
| [Portal 长对话滚动定位 #164806](https://github.com/NousResearch/hermes-agent/pull/164806) | PR 已关闭 | 方案针对状态行高度变化、工具流输出导致聊天视图失去底部锁定的问题；是否合并、是否由其他方案替代尚不明确。 |

### 正在推进的重点工作——以下均尚未合并

- **Desktop 操作可控性**：[PR #164809](https://github.com/NousResearch/hermes-agent/pull/164809) 拟让 Stop 只终止当前回复，保留后台进程、辅助任务和消息队列，并处理停止失败的反馈；[PR #164808](https://github.com/NousResearch/hermes-agent/pull/164808) 为重启、批量更新、清除令牌和解绑增加确认，并修正设置作用对象。
- **云端与 Webapp 认证兼容**：[PR #164802](https://github.com/NousResearch/hermes-agent/pull/164802) 和 [PR #164813](https://github.com/NousResearch/hermes-agent/pull/164813) 均涉及 Desktop/Mobile 使用 Portal 签发凭证访问网关 Webapp，指向云端入口兼容性的收敛。
- **长会话读取效率**：[PR #164822](https://github.com/NousResearch/hermes-agent/pull/164822) 拟减少压缩会话分页时对完整历史链的解码，仅转换当前页；摘要未提供完整性能结果，不宜量化收益。
- **多 Profile 群聊可见性**：[PR #164819](https://github.com/NousResearch/hermes-agent/pull/164819) 拟避免其他 Profile 承载的群聊从 Desktop 侧栏消失。

**进展判断**：可见工作更偏向打磨已有能力，而非新增大型功能。总体统计显示有 10 条 PR 合并或关闭，但明细不足以确认今日实际合入规模，不能把上述待审改动视为已交付成果。

## 3. 社区热点

可见 Issue 最高仅 **2 条评论**，所有展示条目均为 **0 个 👍**；今日没有形成高热度共识性议题，更多是分散的具体问题报告。PR 评论数缺失，无法可靠排序。

| 议题 | 可见互动 | 背后诉求 |
|---|---:|---|
| [外部进程命令路径失效 #164760](https://github.com/NousResearch/hermes-agent/issues/164760) | 2 评论 | 显式绝对路径失效后，即使 PATH 中存在可用程序也逐轮失败；用户希望提供合理降级，而非持续硬失败。 |
| [配置升级损坏 #164823](https://github.com/NousResearch/hermes-agent/issues/164823) | 1 评论，已关闭 | 用户关心自动升级是否能安全保留手工配置及注释结构。 |
| [插件“是否启用”提示与实际行为不一致 #164782](https://github.com/NousResearch/hermes-agent/issues/164782) | 1 评论 | 模型提供商插件即使选择默认“不启用”仍会加载，暴露出安装提示与实际激活规则不一致。 |
| [定时间隔任务多等一分钟 #164744](https://github.com/NousResearch/hermes-agent/issues/164744) | 1 评论 | 自动化用户需要可信的执行周期，而不仅是任务最终能够运行。 |
| [本地语音静音返回空成功 #164787](https://github.com/NousResearch/hermes-agent/issues/164787) | 1 评论 | 调用方需要区分“用户没有说话”与“识别引擎产出为空”。 |

## 4. Bug 与稳定性

以下按**潜在影响**排序，而非改写仓库原有 P2/P3 标签。“未见 fix PR”仅指本次提供的明细。

### 高关注：审批边界、隔离与升级安全

| 问题 | 状态与修复线索 |
|---|---|
| **单次执行模式绕过审批配置**：[Issue #164768](https://github.com/NousResearch/hermes-agent/issues/164768)，原标签 P3。报告称 `hermes -z` 即使设置 `approvals.mode: manual` 仍自动批准危险命令；属于安全策略与用户预期冲突。 | OPEN；未见对应 fix PR。 |
| **默认 smart 审批可能由同一模型自审**：[Issue #164769](https://github.com/NousResearch/hermes-agent/issues/164769)，原标签 P3。用户要求明确默认行为及配置说明。 | OPEN；属于安全设计反馈，不能据此认定已发生利用；未见 fix PR。 |
| **Docker 探测容器未遵循禁网配置**：[Issue #164766](https://github.com/NousResearch/hermes-agent/issues/164766)，原标签 P3。涉及资源探测容器的网络隔离及潜在镜像拉取。 | OPEN；未见对应 fix PR。 |
| **配置迁移破坏 `config.yaml`**：[Issue #164823](https://github.com/NousResearch/hermes-agent/issues/164823)，P2。影响升级后的配置可用性。 | CLOSED；未提供修复 PR。升级前宜备份配置，并检查迁移结果。 |
| **依赖安全加固**：[PR #164804](https://github.com/NousResearch/hermes-agent/pull/164804)，P3。PR 摘要称锁定的 `filelock 4.2.6` 被 OSV 标记多项公告，拟将最低版本提升至 `4.3.0`。 | fix PR OPEN；公告数量及适用性尚需维护者核验。 |

### P2：运行阻塞与功能失效

- **网关控制请求被串行阻塞**：[Issue #164776](https://github.com/NousResearch/hermes-agent/issues/164776)。等待 agent 构建的 RPC 占据 WebSocket 串行调度路径，同一客户端后续控制操作可能被阻塞最长约 30 秒。**未见 fix PR。**
- **外部 provider 每轮硬失败**：[Issue #164760](https://github.com/NousResearch/hermes-agent/issues/164760)。失效绝对路径覆盖缺少 PATH 回退。**未见 fix PR。**
- **浏览器验证码交互失效**：[Issue #164791](https://github.com/NousResearch/hermes-agent/issues/164791)。Desktop 已回答验证码卡片，工具仍返回 `prompt_unavailable`；分栏 OTP 填充也可能未被 React 接受。**未见 fix PR。**
- **受 API Key 保护的 llama.cpp 无法自动发现**：[Issue #164751](https://github.com/NousResearch/hermes-agent/issues/164751)。用户已提供有效密钥，但辅助任务仍报告没有本地服务器。**未见 fix PR。**
- **定时任务间隔偏长**：[Issue #164744](https://github.com/NousResearch/hermes-agent/issues/164744)。报告在 v0.23.5 中观察到 N 分钟任务实际间隔为 N+1 分钟。**未见 fix PR。**

### P2：性能与结果一致性

- **MCP 延迟加载被缓存路径绕过**：[Issue #164784](https://github.com/NousResearch/hermes-agent/issues/164784)。工具注册前恢复的 schema 可能被完整内联，削弱 Tool Search 的上下文节省效果。**未见 fix PR。**
- **空后台会话长期占用存储**：[Issue #164749](https://github.com/NousResearch/hermes-agent/issues/164749)。cron、看板、子代理等生成的空会话保留至完整保留期。**未见 fix PR。**
- **提示缓存寿命学习被异常命中永久停用**：[PR #164821](https://github.com/NousResearch/hermes-agent/pull/164821)。**已有 OPEN 修复 PR**，但尚未交付。

## 5. 功能请求与路线图信号

| 用户需求 | 路线图判断 |
|---|---|
| [Desktop “Waiting on you” 待办收件箱 #164816](https://github.com/NousResearch/hermes-agent/issues/164816)：集中展示多机器人、后台子代理的待答问题，避免短超时丢失决策。 | 体现个人助手从即时聊天向异步协作演进；未见直接实现 PR，不能判断下一版本会纳入。 |
| [群聊独立工作目录 #164786](https://github.com/NousResearch/hermes-agent/issues/164786)：为项目群聊设置共同工作空间，而非继承成员 Profile 的目录。 | 与多 Profile 群聊修复方向相关，但 [#164819](https://github.com/NousResearch/hermes-agent/pull/164819) 仅解决可见性，并未实现工作目录。 |
| [按 Profile 自定义 provider 显示名称 #164825](https://github.com/NousResearch/hermes-agent/issues/164825) | 改善 API Key、订阅登录等不同接入方式的辨识度；未见对应 PR。 |
| [Telegram relay 声明命令菜单 #164774](https://github.com/NousResearch/hermes-agent/issues/164774) | 面向 Cloud/Team Gateway 部署的控制入口补齐；未见对应 PR。 |
| [Bot Overview 增加截图预览与新建 routine 入口 #164805](https://github.com/NousResearch/hermes-agent/pull/164805) | 已有 OPEN 实现 PR，是比单纯需求更明确的近期候选项，但无发布承诺。 |

**下一版本更明确的候选方向**是已进入 PR 阶段的 Desktop 可控性、认证兼容和会话性能；尚未配套实现的功能请求应继续观察，不能视为确定路线图。

## 6. 用户反馈摘要

*未提供评论正文，以下提炼自用户提交的标题及描述，不代表完整讨论结论。*

- **多机器人和后台任务需要异步交互**：用户离开几分钟后，澄清问题便超时，影响多 Profile、后台子代理场景的决策衔接。见 [#164816](https://github.com/NousResearch/hermes-agent/issues/164816)。
- **自动化部署需要长期稳定，而非单次可用**：高频 cron 用户关注调度偏差及空会话累积，说明运行成本与数据维护已成为实际痛点。见 [#164744](https://github.com/NousResearch/hermes-agent/issues/164744)、[#164749](https://github.com/NousResearch/hermes-agent/issues/164749)。
- **提示必须准确反映系统行为**：“按 Esc 停止”却无法停止重试，以及“不启用插件”却仍加载 provider，都会削弱用户信任。见 [#164783](https://github.com/NousResearch/hermes-agent/issues/164783)、[#164782](https://github.com/NousResearch/hermes-agent/issues/164782)。
- **本地与自托管场景要求配置边界明确**：有效 API Key 仍无法发现本地模型、禁网配置未覆盖探测容器，反映高级用户对鉴权和隔离一致性的要求。见 [#164751](https://github.com/NousResearch/hermes-agent/issues/164751)、[#164766](https://github.com/NousResearch/hermes-agent/issues/164766)。

可见样本以缺陷和改进诉求为主，**不足以判断整体满意度，也没有明确的正面评价证据**。

## 7. 待处理积压与维护建议

本批明细主要创建于 **12 月 5—6 日**，无法识别“长期未响应”事项。当前更准确的提醒是：

1. **优先明确审批与隔离行为**：为 [#164768](https://github.com/NousResearch/hermes-agent/issues/164768)、[#164769](https://github.com/NousResearch/hermes-agent/issues/164769)、[#164766](https://github.com/NousResearch/hermes-agent/issues/164766) 给出复现结论、预期行为和临时规避建议，避免安全配置含义不清。
2. **补全已关闭问题的交付链路**：对 [配置迁移问题 #164823](https://github.com/NousResearch/hermes-agent/issues/164823) 关联修复提交和受影响版本，便于用户确认升级风险是否解除。
3. **确认认证修复之间的关系**：[#164802](https://github.com/NousResearch/hermes-agent/pull/164802) 与 [#164813](https://github.com/NousResearch/hermes-agent/pull/164813) 目标相近，建议明确依赖、覆盖差异或替代关系，减少重复审查。
4. **跟踪待合并修复的吞吐**：当前 40 条 PR 待合并；可优先审查 [控制操作语义 #164809](https://github.com/NousResearch/hermes-agent/pull/164809)、[依赖安全更新 #164804](https://github.com/NousResearch/hermes-agent/pull/164804) 等高影响项。不过，缺少历史趋势，尚不能据此判定积压正在恶化。

**健康度结论**：项目开发活跃、修复覆盖面广，真实使用反馈也足够具体；主要风险是审批策略一致性、后台运行可靠性以及大量待审修复的交付节奏。下一阶段最值得关注的不是 PR 数量继续增长，而是这些高影响问题能否形成可验证的修复与清晰的发布记录。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-06｜统计范围：所提供的过去 24 小时数据**

> **数据说明：**目标项目为 [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)，但所提供 PR 的链接指向 `nanocoai/nanoclaw`。下文保留数据中的 PR 链接，归属关系需进一步核实。两条 PR 的创建、更新时间均标为 2026-12-05，本报告按输入的统计窗口收录。

## 1. 今日速览

今日记录到 **2 条 PR 更新，均待合并**；没有 Issue 更新、PR 合并/关闭或新版本发布，整体属于**低活跃度、维护型更新**。工作集中在运行镜像刷新和提交前格式化流程修复，未出现新增用户功能的信号。目前没有可确认的已落地主干成果，两项改动的实际收益仍取决于后续审查和合并。由于缺少评论正文、评论数及 CI 状态，无法判断讨论热度或验证充分程度。

相关变更：[镜像刷新 #4639](https://github.com/nanocoai/nanoclaw/pull/4639) · [提交钩子修复 #4638](https://github.com/nanocoai/nanoclaw/pull/4638)

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR。**待审工作如下，尚不能计为正式交付：

| PR | 变更与价值 | 当前状态 |
|---|---|---|
| [#4639：刷新 agent 镜像](https://github.com/nanocoai/nanoclaw/pull/4639) | 将 `v2026.11.0` 对应的加固镜像更新为 `v2026.11.0-20261205T0436`，替换固定的镜像摘要。属于运行环境维护；摘要未披露具体依赖变化或安全修复清单。 | OPEN，由自动化机器人提交 |
| [#4638：仅格式化暂存的 TypeScript 文件](https://github.com/nanocoai/nanoclaw/pull/4638) | 修复 pre-commit 在没有暂存 TypeScript 文件时仍执行格式化的问题，减少无关文件被修改的风险。 | OPEN，由 NginxL 提交 |

**进展判断：**今日新增了两项维护改动供审查，但尚无数据证明它们已进入主干、发布版本或部署环境。

## 3. 社区热点

**暂无足够数据识别真正的讨论热点。**两条 PR 的 👍 均为 0，评论字段为 `undefined`，应视为评论数未知，而非零评论。

- **开发流程的可预测性：**[#4638](https://github.com/nanocoai/nanoclaw/pull/4638) 体现了避免“提交无关内容时触发额外格式化”的需求，关注点是减少 diff 噪声和提交副作用。
- **运行镜像维护：**[#4639](https://github.com/nanocoai/nanoclaw/pull/4639) 体现了镜像持续刷新的维护方向，但机器人提交本身不能作为社区关注度的证据。

## 4. Bug 与稳定性

按当前可见影响排列：

| 严重程度 | 问题 | 修复状态 |
|---|---|---|
| **低：开发工具链问题** | pre-commit 在 `$staged` 为空时仍运行 `pnpm run format:fix`，导致整个 `src/` 被格式化，可能引入无关改动。现有摘要未显示运行时故障或数据丢失。 | 已有 [fix PR #4638](https://github.com/nanocoai/nanoclaw/pull/4638)，尚未合并。 |

本窗口没有新增 Issue，因此**未观察到新报告的崩溃、运行时回归或高严重性故障**，但这不等于确认不存在此类问题。[#4639](https://github.com/nanocoai/nanoclaw/pull/4639) 虽涉及加固镜像，摘要未提供漏洞编号或修复细节，不宜将其认定为特定安全漏洞修复。

## 5. 功能请求与路线图信号

- **没有可确认的新功能请求。**今日无 Issue 更新，两条 PR 均偏维护性质，不足以推断新的产品路线图。
- **近期可能落地的方向：**开发体验改善与镜像维护，分别对应 [#4638](https://github.com/nanocoai/nanoclaw/pull/4638) 和 [#4639](https://github.com/nanocoai/nanoclaw/pull/4639)。若通过审查，可能进入后续维护更新；目前没有版本归属或发布时间承诺。

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论，无法形成真实用户满意度结论。**

唯一明确的痛点来自 [#4638 的 PR 描述](https://github.com/nanocoai/nanoclaw/pull/4638)：在不包含暂存 TypeScript 文件的提交中，提交钩子仍可能改写无关源码。这属于贡献者开发工作流反馈，不能外推为终端用户对 AI 助手能力、可靠性或使用体验的评价。

## 7. 待处理积压

**现有数据不足以识别长期未响应的积压。**两条 PR 均创建于 2026-12-05，不宜仅因仍处于 OPEN 状态就判定为长期搁置。

建议维护者关注：

- **[#4638](https://github.com/nanocoai/nanoclaw/pull/4638)：**验证“无暂存 TypeScript 文件时直接退出”和“有暂存文件时仅格式化目标文件”两类路径，确保修复不会扩大改动范围。
- **[#4639](https://github.com/nanocoai/nanoclaw/pull/4639)：**核验镜像摘要、来源及验证结果；如有依赖或安全修复清单，建议补充，方便评估升级收益与风险。

**健康度结论：**本窗口可见自动化镜像维护和人工工具链修复，但活动量较低，且尚无合并交付。不能仅凭单日低活动量判断项目停滞；后续应重点观察这两条 PR 的审查、验证与合并进度。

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
**日期：2026-12-06** · [GitHub 仓库](https://github.com/netease-youdao/LobsterAI)

> 本日报依据所提供的过去 24 小时数据生成。Issue 数据仅包含摘要，未提供评论正文；PR 评论数缺失，因此不推断评论内容或讨论热度。

## 1. 今日速览

过去 24 小时共更新 **2 条 Issue、1 条 PR**，均处于开放状态，无 Issue 关闭、PR 合并或新版本发布，整体呈现**低量活跃、问题受理与修复提案为主**的状态。今日最值得关注的是技能目录包含关系检查可能误匹配同级目录的问题，涉及路径边界校验，但实际影响仍待维护者确认。功能侧已有 PR 尝试补齐设置页中纯 Web 插件的打开入口，但尚未形成已合并交付。另有用户反馈账号风控禁用导致无法进入客户端，反映出服务可用性与申诉支持方面的需求。  
相关：[路径检查问题 #3303](https://github.com/netease-youdao/LobsterAI/issues/3303) · [插件入口修复 #3305](https://github.com/netease-youdao/LobsterAI/pull/3305) · [账号申诉 #3304](https://github.com/netease-youdao/LobsterAI/issues/3304)

## 2. 项目进展

**今日无已合并或已关闭的重要 PR，暂无可确认的落地变更。**

- **待合并：为纯 Web 插件补充设置页打开入口。**  
  [PR #3305 — fix(dsh): open web-only plugins from settings](https://github.com/netease-youdao/LobsterAI/pull/3305) 针对 DS Harness Remote 等已启用、但没有嵌入式面板的插件，在设置列表中增加 **“Open in full DSH view”** 操作，并复用现有窗口打开机制。该 PR 关联 [Issue #3289](https://github.com/netease-youdao/LobsterAI/issues/3289)，主要改善插件的可发现性与操作闭环。  
  **进展判断：** 已有具体修复提案，但仍待审查、合并及验证，不能视为用户端已修复。

## 3. 社区热点

当前两条 Issue 均为 **1 条评论、0 个 👍**，没有明显的高热度话题；PR 评论数未提供，无法纳入评论热度排序。

| 话题 | 已知互动 | 背后诉求 |
|---|---:|---|
| [#3304 账号禁用申诉](https://github.com/netease-youdao/LobsterAI/issues/3304) | 1 评论，0 👍 | 用户希望恢复访问，并厘清第三方脚本调用与服务风控之间的边界。 |
| [#3303 技能目录路径检查](https://github.com/netease-youdao/LobsterAI/issues/3303) | 1 评论，0 👍 | 提高路径包含判断的准确性，避免将同级目录误判为根目录内部。 |
| [#3305 纯 Web 插件打开入口](https://github.com/netease-youdao/LobsterAI/pull/3305) | 评论数缺失，0 👍 | 解决插件“已启用、可见，但无法从设置页打开”的体验断点。 |

**健康度观察：** 社区输入同时覆盖代码质量、插件体验和账号支持，但互动样本较小，不宜据此推断广泛用户趋势。

## 4. Bug 与稳定性

以下按**潜在风险与使用阻断程度**排序，并非维护者确认的严重性评级。

| 优先级 | 问题与影响 | 状态及 fix PR |
|---|---|---|
| **优先核查：路径边界判断** | [#3303](https://github.com/netease-youdao/LobsterAI/issues/3303) 指出 `skillManager.ts` 使用 `normalizedBaseDir.startsWith(normalizedRoot)`，未强制路径分隔符边界。例如根目录与同级前缀相似目录可能被错误判为包含关系。存在潜在目录隔离风险，但实际可达性、利用条件和影响范围未获确认。 | **OPEN**；所给数据未见关联 fix PR。 |
| **个体使用阻断：账号禁用** | [#3304](https://github.com/netease-youdao/LobsterAI/issues/3304) 中用户称登录后提示账号禁用，无法进入应用，并自述此前使用第三方签到脚本或插件调用内置模型接口。属于风控与账号支持事件，尚不能认定为客户端缺陷或误封。 | **OPEN**；未见关联 fix PR，需账号侧复核。 |
| **功能可用性：插件缺少打开入口** | [#3305](https://github.com/netease-youdao/LobsterAI/pull/3305) 描述纯 Web 插件在设置中显示，但没有可打开的操作入口，影响插件使用流程。 | 已有 fix PR **#3305**，仍待合并。 |

**建议：** 对 [#3303](https://github.com/netease-youdao/LobsterAI/issues/3303) 优先复现，并补充同级前缀目录、根目录本身及合法子目录的回归测试。今日数据中未见明确的崩溃报告或已确认回归。

## 5. 功能请求与路线图信号

- **最明确的近期候选：完善插件设置页操作。**  
  [PR #3305](https://github.com/netease-youdao/LobsterAI/pull/3305) 已给出实现，较纯需求讨论更接近交付；但缺少审查与发布计划信息，不能确认纳入下一版本。

- **潜在质量改进方向：强化技能目录边界校验。**  
  [Issue #3303](https://github.com/netease-youdao/LobsterAI/issues/3303) 更偏向正确性及潜在安全修复，而非新功能。是否进入近期版本，取决于复现结果与影响评估。

- **支持流程信号：明确自动化调用规则与申诉路径。**  
  [Issue #3304](https://github.com/netease-youdao/LobsterAI/issues/3304) 提示用户需要更清晰的第三方脚本使用边界和账号复核渠道。这是从反馈中提炼的改进方向，并非已确认路线图。

## 6. 用户反馈摘要

由于未提供评论正文，以下仅提炼 Issue 正文及 PR 摘要所反映的痛点：

- **账号不可用直接阻断个人工作流。** [#3304](https://github.com/netease-youdao/LobsterAI/issues/3304) 用户表示第三方工具用于本机个人场景，并称已停止相关使用，希望获得复核解封。其核心诉求是恢复访问；是否符合平台规则仍需官方核实。
- **插件配置与实际使用之间存在断点。** [#3305](https://github.com/netease-youdao/LobsterAI/pull/3305) 反映“能看到插件却无法打开”的问题，说明设置页不仅需要管理状态，也需要提供可执行入口。
- **贡献者关注底层实现的边界正确性。** [#3303](https://github.com/netease-youdao/LobsterAI/issues/3303) 定位到具体提交和代码位置，为维护者核查提供了线索，但不代表问题影响已被确认。

现有材料未包含明确的满意度评价，不宜推断总体用户满意或不满意程度。

## 7. 待处理积压

**数据不足以识别“长期未响应”的积压。** 当前条目创建于 12 月 5—6 日，且没有维护者响应时间或历史队列信息；已有评论也不等于已获维护者处理。

建议维护者按以下顺序跟进：

1. **[#3303 路径检查问题](https://github.com/netease-youdao/LobsterAI/issues/3303)：** 确认复现、影响范围及是否需要安全处理，建立修复与测试闭环。
2. **[#3304 账号申诉](https://github.com/netease-youdao/LobsterAI/issues/3304)：** 提供明确的私密复核渠道，避免继续在公开 Issue 中收集账号敏感信息。
3. **[#3305 插件入口 PR](https://github.com/netease-youdao/LobsterAI/pull/3305)：** 审查无嵌入面板插件的打开流程，验证相关窗口行为，并确认 [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289) 是否完整解决。

**总体判断：** 今日有问题发现和修复供给，但没有已合并交付；短期项目健康度的关键观察点，是路径问题能否及时定级、插件修复能否完成验证，以及账号申诉能否获得清晰处理。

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
**日期：2026-12-06｜统计范围：所提供的过去 24 小时更新数据**

> **数据说明：**项目名称按 CoPaw 展示；条目链接按源数据指向 `agentscope-ai/QwenPaw`。PR 评论数为 `undefined`，视为未知，不按零计算；`CLOSED` 不等同于已合并。

## 1. 今日速览

过去 24 小时共更新 **1 条 Issue、6 条 PR**，其中 **5 条 PR 待合并、1 条已关闭**，没有新版本发布。开发活动主要集中在 **Console 静态资源压缩、欢迎页个性化，以及浏览器集成的可靠性与配置文档**。静态资源压缩形成了“需求报告—多个实现方案”的活跃贡献链，但尚无确认合并的成果（[Issue #9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)、[PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)、[PR #9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)）。整体呈现**贡献活跃、交付待确认**的状态，当前更需要关注重复方案收敛和待合并 PR 的评审推进。

## 2. 项目进展

### 已关闭：一项 Console 压缩方案，不能据此认定功能已落地
[PR #9079](https://github.com/agentscope-ai/QwenPaw/pull/9079) 提议将压缩范围扩展至 JavaScript、CSS、SVG 和 Web Manifest 等文本类资源，解决没有反向代理或 CDN 时资源直接以未压缩形式传输的问题。

- **当前状态：**已关闭；提供的数据没有确认其是否合并，也没有说明关闭原因。
- **后续进展：**相同方向仍有 [PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 和 [PR #9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) 开放。
- **实际推进程度：**问题已明确且已有实现候选，但不能将关闭数量计为交付成果。本日数据中，**没有可确认已合并的重要 PR**。

## 3. 社区热点

### Console 首次加载性能：今日最集中的议题
[Issue #9080](https://github.com/agentscope-ai/QwenPaw/issues/9080) 是本次唯一更新的 Issue，记录 **1 条评论、0 个 👍**，并对应多个压缩相关 PR。

报告指出，`ResponseCompressionMiddleware` 当前仅处理 `application/json` 和 `text/plain`，导致 Console 构建后的 JS/CSS 不符合压缩条件。按报告中的测量，最大资源包可由 **2,020,026 B 降至 615,816 B，减少约 69.5%**。

这一诉求主要面向直接由应用服务 Console、未额外部署代理压缩的场景；预期价值是降低首次加载传输量，**但资源体积降幅不等同于页面加载耗时降幅**。

相关实现：
- [PR #9081：压缩文本类 Console 资源](https://github.com/agentscope-ai/QwenPaw/pull/9081)
- [PR #9083：压缩 Console JS/CSS](https://github.com/agentscope-ai/QwenPaw/pull/9083)

**热度边界：**所有条目的已知 👍 均为 0，PR 评论数未知，因此只能判断该议题的**贡献集中度最高**，不能认定其评论互动最多或已获得广泛社区共识。

## 4. Bug 与稳定性

以下按预期影响排序；严重程度为基于摘要的分析判断，并非项目官方分级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **中：浏览器功能启动受阻** | Linux 默认 HTTP 处理程序可能是 URL 分发器而非浏览器，例如 `kfmclient`。若被误判为 Chromium，Playwright 会向错误程序传递浏览器参数，导致启动失败。 | 已有开放的 [fix PR #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)，关联 [Issue #9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)。 |
| **低至中：Console 加载性能问题** | JS/CSS 未被应用内压缩，增加首次加载传输量；对没有代理/CDN 压缩的部署影响更直接。未报告服务崩溃或数据丢失。 | [Issue #9080](https://github.com/agentscope-ai/QwenPaw/issues/9080) 仍开放；已有 [PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)、[PR #9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)。 |
| **低：浏览器配置说明缺口** | CDP 配置参考缺少必要的 `cdp_url` 说明，连接现有 Chrome 时 `avatar` 与 `guest` 的区别需要澄清。属于文档与配置易用性问题，不能据此认定存在运行时缺陷。 | 已有中英文文档更新 [PR #9084](https://github.com/agentscope-ai/QwenPaw/pull/9084)，关联 [Issue #9075](https://github.com/agentscope-ai/QwenPaw/issues/9075)。 |

本次数据未出现安全漏洞、数据损坏或大范围崩溃报告，但这不代表项目不存在此类问题。

## 5. 功能请求与路线图信号

| 方向 | 当前信号 | 下一版本判断 |
|---|---|---|
| **Console 资源压缩** | 新需求已有两个开放实现，量化收益明确。见 [Issue #9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)、[PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)、[PR #9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)。 | 是较明确的近期候选，但需先收敛实现范围并完成评审；没有纳入下一版本的确认。 |
| **欢迎页外观设置** | [PR #9082](https://github.com/agentscope-ai/QwenPaw/pull/9082) 实现设置中心欢迎外观页面的首批能力：自定义欢迎语、描述文本，并支持恢复默认值，关联 [Issue #8732](https://github.com/agentscope-ai/QwenPaw/issues/8732)。 | 已从需求进入实现阶段；“首批能力”意味着不能将其视为完整外观定制方案。 |
| **浏览器接入体验完善** | Linux 启动检测修复与 CDP 文档改进并行推进，见 [PR #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)、[PR #9084](https://github.com/agentscope-ai/QwenPaw/pull/9084)。 | 表明项目正补齐环境兼容性与配置引导，是否进入下一版本仍待合并和发布确认。 |

## 6. 用户反馈摘要

**未提供 Issue 评论正文，因此无法从评论中提炼真实态度、满意度或维护者回应。**可从问题描述和 PR 摘要识别的使用诉求包括：

- **希望直接部署也有合理的加载性能：**资源压缩诉求反映出，不配置代理/CDN 的部署也需要应用自身提供优化能力（[Issue #9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)）。
- **希望浏览器功能适配真实桌面环境：**Linux URL 处理器差异暴露了启动检测对环境假设的局限（[PR #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)）。
- **希望降低接入现有 Chrome 的配置成本：**补充 `cdp_url`、示例及身份选项说明，有助于减少配置歧义（[PR #9084](https://github.com/agentscope-ai/QwenPaw/pull/9084)）。
- **希望定制助手入口体验：**欢迎语和描述覆盖功能体现出对聊天入口个性化的需求（[PR #9082](https://github.com/agentscope-ai/QwenPaw/pull/9082)）。

## 7. 待处理积压

当前样本中的条目均创建于 12 月 5—6 日，**无法认定存在长期未响应的积压**。关联旧 Issue 未提供创建时间和响应记录，也不能仅凭编号判断其滞留时长。

建议维护者优先关注：

1. **收敛重复压缩方案。**明确 [PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 与 [PR #9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) 的取舍、覆盖范围及测试要求，并说明 [PR #9079](https://github.com/agentscope-ai/QwenPaw/pull/9079) 的关闭原因，减少重复投入。
2. **优先验证影响功能可用性的修复。**[PR #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078) 涉及浏览器启动失败，建议确认不同 Linux 默认 URL 处理器下的检测结果。
3. **明确个性化功能的阶段边界。**[PR #9082](https://github.com/agentscope-ai/QwenPaw/pull/9082) 仅为欢迎外观设置的首批实现，宜同步说明已覆盖与尚未覆盖的需求。

**健康度结论：**今日贡献方向具体、需求到实现的响应链清晰；主要不确定性在于评审与合并结果，而非需求缺失。后续应以压缩方案是否收敛、浏览器修复是否合并，以及实际发布情况衡量进展。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-06｜统计范围：所提供的过去 24 小时 GitHub 更新**

## 1. 今日速览

过去 24 小时共记录 **2 条 Issue 更新、13 条 PR 更新**，其中 12 条 PR 仍开放、1 条已关闭，暂无新版本发布，贡献活动较活跃。工作重点集中在跨入口持久化会话、工具 Schema 正确性、Telegram 细粒度授权及 Web 界面稳定性。两个新报问题或需求均已有对应开放 PR，显示出较快的响应，但尚不能视为完成交付。唯一关闭的 PR 未提供合并标记，因此今天可以确认的是**提案与修复持续推进，不能确认有新增功能已合入主线**。  
相关：[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls) · [Issues](https://github.com/zeroclaw-labs/zeroclaw/issues)

## 2. 项目进展

### 已关闭：可观测性模块拆分 PR，合并状态不明
[PR #13093](https://github.com/zeroclaw-labs/zeroclaw/pull/13093) 已关闭，内容为将 `observability/`、`process_stats.rs` 和 `cost/` 从运行时中抽离为独立的 `zeroclaw-observability` crate。同主题的 [PR #13096](https://github.com/zeroclaw-labs/zeroclaw/pull/13096) 仍开放，说明这一模块化工作仍在推进。

**进展判断：**具备明确的架构解耦方向，但现有数据不足以判断关闭原因、两条 PR 的替代关系或代码是否已落地。

### 开放中的重要工作
| 方向 | 今日进展 | 当前判断 |
|---|---|---|
| 持久化会话 | [#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084) 拟在 CLI、RPC、ACP、网关及渠道入口统一持久化会话历史，记录模型输出、工具、审批与压缩等事件 | 影响面大，是重要架构信号；仍待审查 |
| Goal 体验修补 | [#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092) 汇集发布后修补，包括通知前缀和部分可恢复本地停止的续接行为 | 属于体验与恢复能力完善，尚未合并 |
| MCP 测试基础设施 | [#13098](https://github.com/zeroclaw-labs/zeroclaw/pull/13098) 提供无需 Node/Python 或第三方服务器的 stdio MCP 测试夹具 | 有望降低测试环境依赖、改善 CI 可重复性 |

**整体推进程度：**当前更接近“修复方案积累与架构审查”阶段，而非已完成一轮可发布交付。

## 3. 社区热点

**目前无法按讨论热度排名：**两条 Issue 均为 0 评论、0 点赞；PR 评论数为 `undefined`，不能当作零评论，所列 PR 点赞均为 0。以下是按用户影响与改动范围筛选的关注点，而非热度榜。

- **工具调用参数约束是否被保留。**[Issue #13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) 指出 Schema 清理可能丢失 `anyOf` / `oneOf` 旁的约束；已有 [修复 PR #13095](https://github.com/zeroclaw-labs/zeroclaw/pull/13095)。背后诉求是让工具定义在模型提供商适配过程中保持语义一致。
- **Telegram 授权能否缩小到单个话题。**[Issue #13088](https://github.com/zeroclaw-labs/zeroclaw/issues/13088) 与 [PR #13089](https://github.com/zeroclaw-labs/zeroclaw/pull/13089) 聚焦论坛话题级信任，体现共享群组环境下的最小授权需求。
- **会话历史能否跨入口保持一致。**[PR #13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084) 试图统一多个应用入口的持久化历史，对长期运行的个人助手及多渠道使用具有较大潜在价值。

## 4. Bug 与稳定性

以下按潜在影响排序；除第一项外，所给数据未提供正式严重级别。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| 高：工具行为正确性 | **Schema 清理丢失组合约束**：显式 `type` 可能被移除，联合类型简化还可能覆盖整个 Schema。报告标为 **S2：行为退化** | [Issue #13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094)；[fix #13095](https://github.com/zeroclaw-labs/zeroclaw/pull/13095) 开放 |
| 高关注：Windows 权限兼容 | ACL 加固逻辑将目录所有者与 `TOKEN_USER` 比较，但对象所有权来自 `TOKEN_OWNER`，可能不适配提权管理员或 LocalSystem 服务场景 | [fix #13097](https://github.com/zeroclaw-labs/zeroclaw/pull/13097) 开放；暂无对应 Issue 数据 |
| 中：技能编辑状态 | 切换技能后的迟到读取结果、草稿归属及保存时序可能造成界面状态不一致 | [fix #13087](https://github.com/zeroclaw-labs/zeroclaw/pull/13087) 开放 |
| 中：工作区预览 | 文件删除或重命名完成后，可能影响用户新选中的文件预览 | [fix #13085](https://github.com/zeroclaw-labs/zeroclaw/pull/13085) 开放 |
| 中：记忆搜索交互 | 加载或错误状态下搜索控件的可用性，以及过期请求结果覆盖问题 | [fix #13086](https://github.com/zeroclaw-labs/zeroclaw/pull/13086) 开放 |

本批数据未出现明确的崩溃报告；上述修复均**尚未确认合并或发布**。

## 5. 功能请求与路线图信号

- **Telegram 话题级信任：需求与实现已配对。**拟让 `trusted_groups` 接受 `chat_id:thread_id`，只信任指定论坛话题，而非整个超级群组；不新增配置字段，也不等同于新增通用话题限制功能。相较大型架构变更，更适合关注其近期合并进展，但无版本承诺。  
  [Issue #13088](https://github.com/zeroclaw-labs/zeroclaw/issues/13088) · [PR #13089](https://github.com/zeroclaw-labs/zeroclaw/pull/13089)

- **历史裁剪时保留客户端上下文。**网关消息拟支持可选 `trim_context`，在触发历史裁剪时写入裁剪提示记录；另有配套文档 PR 说明有边界的例外规则。应一并审查文本边界与行为约定。  
  [功能 PR #13090](https://github.com/zeroclaw-labs/zeroclaw/pull/13090) · [文档 PR #13091](https://github.com/zeroclaw-labs/zeroclaw/pull/13091)

- **统一持久化会话是中长期架构信号。**跨入口恢复已提交的类型化上下文、统一记录事件历史，意味着项目正在强化助手的连续性与可追溯性；由于变更规模为 XL，不能据此预测下一版本交付。  
  [PR #13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084)

## 6. 用户反馈摘要

**数据限制：没有可供提炼的 Issue 评论正文，且两条 Issue 评论数均为 0。**因此只能从作者的问题描述归纳痛点，不能推断社区整体满意度。

- **工具使用场景：**用户期望参数 Schema 清理不改变原有约束语义，当前反馈集中在正确性，而非新增能力。  
  [Issue #13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094)
- **Telegram 超级群组场景：**用户希望允许未列入名单的发送者在指定话题内使用助手，却不因此授权整个群组，反映出更细粒度的权限隔离需求。  
  [Issue #13088](https://github.com/zeroclaw-labs/zeroclaw/issues/13088)

## 7. 待处理积压与维护建议

**无法识别“长期未响应”积压：**本批条目均创建于 12 月 5—6 日，没有历史等待时长或审查记录。当前值得优先跟进的是：

1. **优先验证工具 Schema 修复**：覆盖组合约束保留与安全简化边界，避免修复一个提供商场景时影响其他适配路径。  
   [#13095](https://github.com/zeroclaw-labs/zeroclaw/pull/13095)
2. **确认 Windows ACL 修复的环境覆盖**：重点验证普通用户、提权管理员和 LocalSystem 服务场景。  
   [#13097](https://github.com/zeroclaw-labs/zeroclaw/pull/13097)
3. **为大型开放 PR 明确审查与回归边界**：持久化会话和 Goal 综合修补影响面广，宜避免与小型稳定性修复共用模糊的交付预期。  
   [#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084) · [#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092)
4. **厘清可观测性拆分 PR 的关闭与后续关系**：降低重复审查风险，明确以哪条 PR 跟踪落地。  
   [已关闭 #13093](https://github.com/zeroclaw-labs/zeroclaw/pull/13093) · [开放 #13096](https://github.com/zeroclaw-labs/zeroclaw/pull/13096)

**健康度结论：**贡献供给活跃、问题到修复提案的响应较快；但缺少合并、CI 和审查结果，尚不足以评价交付吞吐或发布稳定性。近期应重点观察这批开放修复能否经过验证并及时落地。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*