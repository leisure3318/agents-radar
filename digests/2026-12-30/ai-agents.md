# OpenClaw 生态日报 2026-12-30

> Issues: 33 | PRs: 58 | 覆盖项目: 13 个 | 生成时间: 2026-12-30 02:22 UTC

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
**日期：2026-12-30**  
**项目：**[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据口径：**基于所提供的过去 24 小时快照。PR 仅展示部分条目，评论数字段均为 `undefined`；Issue 仅提供摘要及评论数，未提供评论正文。因此，本文不推断 PR 的实际讨论排名，不将 `CLOSED` 等同于已合并，也不将 Issue 关闭等同于修复已发布。

## 1. 今日速览

过去 24 小时，项目有 **33 条 Issue 更新、58 条 PR 更新和 1 个版本发布记录**，开发与问题分诊活跃度较高。Issue 中新开或活跃 20 条、关闭 13 条；PR 中待合并 44 条、已合并或关闭 14 条，说明贡献持续流入，但审查队列仍有明显压力。今日工作主要围绕**多智能体任务生命周期、会话状态一致性、命令审批安全和安装升级恢复**，以可靠性修复为主，而非大规模新增功能。项目呈现出积极的稳定性治理信号，但多项关键修复仍在等待作者补充、维护者审查或验证，不能直接视为用户侧风险已经消除。  
[Issue 看板](https://github.com/openclaw/openclaw/issues) · [PR 看板](https://github.com/openclaw/openclaw/pulls)

## 2. 版本发布

### [v2026.12.23 — openclaw 2026.12.23](https://github.com/openclaw/openclaw/releases/tag/v2026.12.23)

| 项目 | 快照信息 |
|---|---|
| 版本规模 | 209 commits、183 个 PR、69 位贡献者 |
| 文档形式 | Release notes 与 changelog 内容相同，以两种形式呈现 |
| 详细更新内容 | 所提供正文被截断，无法核实 |
| 破坏性变更 | 数据不足，无法确认有无 |
| 迁移要求 | 数据不足，无法给出版本级迁移结论 |

**升级注意事项：**

- **多 profile 部署应核对恢复命令的目标实例。**当前存在升级失败后恢复提示丢失 `--profile`、误指向默认实例的开放报告；这属于部署风险提醒，不能据此认定为该版本新增回归。[#235402](https://github.com/openclaw/openclaw/issues/235402) · [#235953](https://github.com/openclaw/openclaw/issues/235953)
- **使用隔离 cron 与 manager/worker 分工的用户应做专项回归。**已有从 2026.12.13 升至 2026.12.20 后，旧 cron 的 payload 更新被拒绝的报告；该 Issue 已关闭，但快照未说明关闭原因或修复版本。[#235845](https://github.com/openclaw/openclaw/issues/235845)

**结论：**发布规模较大，但不能根据截断的发布说明补写功能清单，也不能把今日开放 PR 计入该版本。

## 3. 项目进展

### 已关闭的重要 PR：有处理结果，合并情况尚不明确

所展示的关闭 PR 主要涉及运维诊断与交互提示。以下为**拟解决的问题**，不是已确认交付的能力：

| PR | 拟推进的改进 | 快照状态 |
|---|---|---|
| [#235905](https://github.com/openclaw/openclaw/pull/235905) | 解决旧 CLI 遇到新版数据库后，升级提示陷入循环的问题 | CLOSED，未提供合并标记 |
| [#235709](https://github.com/openclaw/openclaw/pull/235709) | 明确提示社区插件被固定在旧版本，解释为何不升级 | CLOSED，未提供合并标记 |
| [#235914](https://github.com/openclaw/openclaw/pull/235914) | wiki 搜索无法读取共享记忆时，说明缺失原因，避免被误认为无搜索结果 | CLOSED，未提供合并标记 |
| [#235954](https://github.com/openclaw/openclaw/pull/235954) | 隐藏被禁用 provider 的快捷配置入口，减少“保存密钥却没有模型”的困惑 | CLOSED，未提供合并标记 |

### 更明确的近期推进：部分修复已进入维护者审查阶段

- **自定义模型接口兼容性：**保留自定义 Chat Completions 路由要求的 `reasoning_content`，对应已有复现问题；PR 标注 `proof: sufficient`、等待维护者查看。[Issue #235900](https://github.com/openclaw/openclaw/issues/235900) → [PR #235938](https://github.com/openclaw/openclaw/pull/235938)
- **能力声明与界面实际能力对齐：**在不支持任务卡片的聊天中，不再告诉 Codex 可以创建建议任务，减少失败工具调用；同样已进入维护者审查阶段。[PR #235851](https://github.com/openclaw/openclaw/pull/235851)
- **结构化诊断替代错误文本解析：**Doctor 修复对象、SQLite 重试分类、配置冲突和消息投递恢复均有相关 PR，显示多个模块正在减少对错误文案的逻辑依赖。其中 Doctor PR 已待维护者查看，其余仍需审查或补充。[#235962](https://github.com/openclaw/openclaw/pull/235962) · [#235961](https://github.com/openclaw/openclaw/pull/235961) · [#235964](https://github.com/openclaw/openclaw/pull/235964) · [#235966](https://github.com/openclaw/openclaw/pull/235966)

**进展判断：**今日更接近“扩大修复覆盖并推进审查”，而非“已完成集中交付”。仅凭 14 条已合并/关闭统计，无法量化实际合并成果。

## 4. 社区热点

### 按可见评论数，以下 Issue 讨论最多

| 议题 | 评论 / 👍 | 背后诉求 |
|---|---:|---|
| [#235606：Windows Gateway 单核满载、不再响应](https://github.com/openclaw/openclaw/issues/235606) | 3 / 0 | 用户需要的是可持续响应的服务，而不只是进程存活、端口仍监听；Issue 已关闭 |
| [#235877：刷新后最终答案被 commentary 覆盖](https://github.com/openclaw/openclaw/issues/235877) | 3 / 0 | 历史记录展示必须与流式输出一致，避免“回答明明出现过，刷新就消失” |
| [#235844：Claude Code 每条消息重复下载历史约四次](https://github.com/openclaw/openclaw/issues/235844) | 2 / 0 | 减少冗余网络请求和历史同步开销，目前等待维护者及产品决策 |
| [#235718：记忆搜索时间衰减压低参考资料精确匹配](https://github.com/openclaw/openclaw/issues/235718) | 2 / 0 | 持久参考资料与近期会话记忆需要不同的排序策略；Issue 已关闭 |

**热点解读：**讨论重点是“结果能否可靠保留、检索和呈现”，而非单纯模型回答能力。所有可见条目点赞均为 0，尚不足以用反应数判断广泛共识；PR 评论字段缺失，也无法验证其讨论热度排名。

## 5. Bug 与稳定性

以下按原始优先级及潜在影响排序；“未见 fix PR”仅指本次快照未展示。

| 优先级 | 问题与影响 | 状态 / 修复进展 |
|---|---|---|
| **P1** | [Windows Gateway 在 Anthropic 回合开始后单核满载、停止响应](https://github.com/openclaw/openclaw/issues/235606) | 已关闭；未见对应 fix PR，修复原因不明 |
| **P1** | [Memory flush 缺少总耗时上限，工具重试可阻塞会话超过 20 分钟](https://github.com/openclaw/openclaw/issues/235510) | 已关闭；未见对应 fix PR |
| **P1** | [配对 Mac 上 read/edit 失败，write 写入后校验报错](https://github.com/openclaw/openclaw/issues/235830) | 已关闭；带安全审查标签，未见对应 fix PR |
| **P2** | [停止聊天后，排队子智能体仍可能开始准备、活动数量上升](https://github.com/openclaw/openclaw/issues/235941) | OPEN；[修复 PR #235948](https://github.com/openclaw/openclaw/pull/235948) 待作者处理，带可用性风险标签 |
| **P2** | [history_guard 多次摘要超时，回退前延迟超过八分钟，下条消息再次重试](https://github.com/openclaw/openclaw/issues/235924) | OPEN；等待维护者及产品决策，未见 fix PR |
| **P2** | [流式输出每个增量重复扫描完整回复，可能阻塞 Gateway 事件循环](https://github.com/openclaw/openclaw/issues/235927) | OPEN；等待维护者审查，未见 fix PR |
| **P2** | [Control UI 刷新后最终答案不可见](https://github.com/openclaw/openclaw/issues/235877) | OPEN；仍需信息，未见 fix PR；摘要称原始 transcript 完整，暂不能认定底层数据丢失 |
| **P2** | [升级恢复提示丢失 profile，指向默认实例](https://github.com/openclaw/openclaw/issues/235402) | OPEN；标签显示有关联 PR，但所展示列表未给出该 PR 详情 |
| **P2** | [自定义 Chat Completions 后续请求发送空 `reasoning_content`](https://github.com/openclaw/openclaw/issues/235900) | OPEN；[PR #235938](https://github.com/openclaw/openclaw/pull/235938) 待维护者审查 |
| **P2** | [Android 刷新会话列表时延迟显示已收到的新消息](https://github.com/openclaw/openclaw/issues/235933) | OPEN；标签显示有关联 PR，具体条目未展示 |
| **P2** | [Web 侧栏中的子聊天每隔一次刷新消失](https://github.com/openclaw/openclaw/issues/235916) | OPEN；[PR #235963](https://github.com/openclaw/openclaw/pull/235963) 仍需验证证据 |
| **P2** | [不支持的平台仍进入 Node 安装流程，报错难以理解](https://github.com/openclaw/openclaw/issues/235955) | OPEN；[PR #235956](https://github.com/openclaw/openclaw/pull/235956) 待作者处理 |
| **P3** | [主会话派生 ACP 子任务时未应用 `maxChildrenPerAgent`](https://github.com/openclaw/openclaw/issues/235967) | OPEN；修复形态清晰、可排队处理，未见 fix PR |

### 安全相关审查重点

命令审批相关改动正在覆盖**旧授权续期、审批所见 shell 与实际执行一致、审批期间脚本变更复查**三个方面。相关 PR 均未合并，应视为安全边界加固候选，而非已落地保护；其中旧授权续期为 P1，并带可用性风险标签。  
[PR #235806](https://github.com/openclaw/openclaw/pull/235806) · [PR #235917](https://github.com/openclaw/openclaw/pull/235917) · [PR #235883](https://github.com/openclaw/openclaw/pull/235883)

## 6. 功能请求与路线图信号

| 方向 | 需求与现有信号 | 近期落地判断 |
|---|---|---|
| **子智能体安全恢复与父任务接管** | [#235968](https://github.com/openclaw/openclaw/issues/235968) 已记录获认可的设计范围，但明确不代表实现证明或合并批准 | 方向较明确，仍需安全审查与实现验证 |
| **更准确的子任务交付状态** | [PR #235973](https://github.com/openclaw/openclaw/pull/235973) 区分“子任务完成”“父任务处理结果”和“已确认回复用户” | 已有实现候选，但无充分审查状态，不能确认进入下一版 |
| **Firecrawl 启动性能优化** | [#235508](https://github.com/openclaw/openclaw/issues/235508) 希望减少工具注册时的模块加载；有关联 PR，仍需真实环境复现 | 有推进基础，效果验证是关键 |
| **混合订阅档位的鉴权调度** | [#235904](https://github.com/openclaw/openclaw/issues/235904) 希望避免无模型权限的 profile 报错后整组冷却 | 尚待信息与产品决策，排期不明确 |
| **跨端聊天层级一致性** | Android 无法呈现 Web 中已有的线程与子聊天结构；Web 侧栏另有修复 PR | Web 局部修复路径较清晰，Android 完整对齐尚无可见方案。[#235923](https://github.com/openclaw/openclaw/issues/235923) · [PR #235963](https://github.com/openclaw/openclaw/pull/235963) |

相较尚需产品决策的需求，**已具充分证据、进入维护者审查的修复更具近期落地基础**，例如自定义模型兼容性修复，但这不是版本承诺。[PR #235938](https://github.com/openclaw/openclaw/pull/235938)

## 7. 用户反馈摘要

> 未提供评论正文，以下从用户提交的 Issue 摘要提炼，不虚构评论观点、原话或满意度。

- **“任务可以耗时，但不能一直没有反馈。”**Telegram 首轮对话委派子任务后可能超过四分钟没有可见答复；另有子任务超时却不通知用户的报告。用户需要明确的等待提示、失败回执和终态通知。[#235898](https://github.com/openclaw/openclaw/issues/235898) · [#235607](https://github.com/openclaw/openclaw/issues/235607)
- **“停止应当真正停止。”**排队子任务在点击 Stop 后继续启动，会削弱用户对资源控制和任务取消的信任。[#235941](https://github.com/openclaw/openclaw/issues/235941)
- **“多实例运维必须保留上下文。”**使用工作/个人等不同 profile 的用户，需要诊断与恢复提示始终指向原实例，而不是默认实例。[#235402](https://github.com/openclaw/openclaw/issues/235402) · [#235953](https://github.com/openclaw/openclaw/issues/235953)
- **“跨端看到的应是同一套会话。”**Web 的聊天层级在 Android 上被展平，加上刷新期间新消息延迟，影响移动端续接工作。[#235923](https://github.com/openclaw/openclaw/issues/235923) · [#235933](https://github.com/openclaw/openclaw/issues/235933)
- **“出错后要告诉我下一步。”**Git ref 不存在、Alpine 运行时不符合要求、不支持的架构等报告，都反映出安装诊断可操作性不足。[#235970](https://github.com/openclaw/openclaw/issues/235970) · [#235930](https://github.com/openclaw/openclaw/issues/235930) · [#235955](https://github.com/openclaw/openclaw/issues/235955)

快照没有明确的正向评价，不能从 Issue 关闭推断用户满意。

## 8. 待处理积压与维护者提醒

**无法确认长期未响应积压。**所展示条目主要创建于 12 月 29—30 日，缺少更早时间线、首次响应时间及审查耗时。以下是当前值得优先处理的队列，而非已证实的长期积压：

1. **优先分诊高风险审批改动。**旧授权续期为 P1，相关 shell 和脚本复查改动也触及兼容性与安全边界；建议明确阻塞项及验证要求。[#235806](https://github.com/openclaw/openclaw/pull/235806) · [#235917](https://github.com/openclaw/openclaw/pull/235917) · [#235883](https://github.com/openclaw/openclaw/pull/235883)
2. **推动证据充分的小型修复完成维护者审查。**优先处理自定义模型兼容性、Codex 能力声明和 Doctor 结构化修复对象，有助于降低审查队列压力。[#235938](https://github.com/openclaw/openclaw/pull/235938) · [#235851](https://github.com/openclaw/openclaw/pull/235851) · [#235962](https://github.com/openclaw/openclaw/pull/235962)
3. **为长延迟问题明确产品策略。**历史压缩反复超时，以及任务委派后长时间静默，需要定义累计等待上限、重试规则和用户可见反馈。[#235924](https://github.com/openclaw/openclaw/issues/235924) · [#235898](https://github.com/openclaw/openclaw/issues/235898)
4. **补齐关闭问题的修复去向。**对 Gateway 卡死、memory flush 阻塞、Mac 文件工具失败等 P1，建议明确关闭原因、关联 PR 和包含修复的版本，便于用户判断是否应升级。[#235606](https://github.com/openclaw/openclaw/issues/235606) · [#235510](https://github.com/openclaw/openclaw/issues/235510) · [#235830](https://github.com/openclaw/openclaw/issues/235830)

---

### 项目健康度结论

**开发活跃，可靠性治理方向清晰；实际交付与审查吞吐仍需继续观察。**当前最值得关注的不是新增 PR 数量，而是关键修复能否完成验证和合并，以及是否建立“问题关闭—修复提交—发布版本”的清晰追踪链路。多智能体场景下，**取消、超时、恢复和结果送达**是今日最集中的稳定性主题。  
[子任务取消修复](https://github.com/openclaw/openclaw/pull/235948) · [交付状态修正](https://github.com/openclaw/openclaw/pull/235973) · [安全恢复设计](https://github.com/openclaw/openclaw/issues/235968)

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-30｜依据：所提供的过去 24 小时项目快照**

> **口径说明：**本报告比较的是单日可见活动，不是项目累计社区规模。Issue/PR 数均为更新条目数，不等于新增量或完整待处理量；`CLOSED` 不代表已合并，Issue 关闭也不代表修复已发布。部分明细及发布说明缺失，以下将事实与趋势判断区分表述。

## 1. 生态全景

本期覆盖 **13 个项目，8 个有可见活动，合计 112 条 Issue 更新、214 条 PR 更新、2 条版本发布记录**，贡献活动主要集中在 OpenClaw、Hermes Agent 和 NanoBot。共同重心已从扩充聊天与工具功能，转向**任务生命周期、执行安全、跨端状态一致性和长期运行可靠性**。多智能体能力正在接受实际工作流检验：能否正确委派、及时取消、保留结果和控制成本，比单纯增加工具数量更受关注。与此同时，标准 API、MCP、插件与共享运行基础设施继续拓展生态连接，但多数可见改动仍处于提案或审查阶段，不能将开发活跃度直接等同于交付成熟度。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 健康度与当前重点 |
|---|---:|---:|---|---|
| **OpenClaw** | 33 | **58** | 1：`v2026.12.23` | 活跃度高；任务生命周期、审批与恢复治理较系统，关键修复交付待核实 |
| **Hermes Agent** | **50** | 50 | 1：Canary `v1.1.2+…` | 反馈与贡献密集；凭证隐私、复杂部署及跨端可靠性压力突出 |
| **NanoBot** | 15 | 49 | 无 | WebUI 打磨密集；需关注多项交互变更的组合回归 |
| **ZeroClaw** | 7 | 28 | 无 | 安全与集成并进；本窗口无合并/关闭，审查转化值得跟踪 |
| **LobsterAI** | 0 | 12 | 无 | 工程质量巩固明显；Windows 回归与 CI 有量化验证报告 |
| **CoPaw** | 6 | 10 | 无 | 备份恢复、通知与执行正确性是重点，关键问题修复闭环不足 |
| **NanoClaw** | 1 | 5 | 无 | 聚焦上下文隔离与依赖维护；3 条 PR 为镜像刷新机器人提交 |
| **Moltis** | 0 | 2 | 无 | 低量聚焦维护；子智能体 MCP 工具继承是关键修复 |
| PicoClaw | 0* | 0* | 未记录 | 本窗口无活动，无法据此评价长期健康度 |
| NullClaw | 0* | 0* | 未记录 | 同上 |
| IronClaw | 0* | 0* | 未记录 | 同上 |
| TinyClaw / TinyAGI | 0* | 0* | 未记录 | 同上 |
| ZeptoClaw | 0* | 0* | 未记录 | 同上 |

\* 按摘要“过去 24 小时无活动”记载，不代表仓库不存在未处理事项。

**活动集中度：**OpenClaw、Hermes Agent、NanoBot 合计贡献 **157 条 PR 更新，占约 73%**；Issue 更新合计 **98 条，占 87.5%**。这说明本期可见活动高度集中，但不能据此推算 Stars、用户数或长期贡献者规模。

**数据完整性提醒：**NanoClaw 项目标识与条目链接分别使用 `qwibitai`、`nanocoai`；CoPaw 条目链接使用 `QwenPaw`，仓库归属或命名关系需核验。

## 3. OpenClaw 在生态中的定位

### 综合型助手平台，重点转向复杂任务的可靠运行

OpenClaw 本期工作同时覆盖**多智能体编排、会话持久化、模型兼容、命令审批、多 Profile 运维和移动端体验**。与较聚焦的项目相比，它呈现出更明显的综合平台维护特征，而不是单点功能优化。

| 比较对象 | OpenClaw 的相对特点 |
|---|---|
| NanoBot | NanoBot 可见工作更集中于 WebUI；OpenClaw 更强调后台任务、Gateway、取消与恢复语义 |
| Hermes Agent | 两者均涉及跨端、多 Profile 和复杂编排；OpenClaw 本期偏任务生命周期与审批，Hermes 偏日志隐私、凭证处理和模型调用可靠性 |
| ZeroClaw | 两者都关注执行安全；OpenClaw 偏授权生命周期与执行一致性，ZeroClaw 偏参数检查、人机确认顺序和标准接口扩展 |
| NanoClaw、Moltis | 后两者本期分别聚焦上下文传播、子智能体工具继承；OpenClaw 面对的是更广泛的端到端状态协调问题 |

**相对优势与证据：**

- **问题治理链条较完整。**取消、超时、恢复、结果送达均有具体问题或实现候选，表明维护重点已深入任务全生命周期。[取消修复](https://github.com/openclaw/openclaw/pull/235948) · [交付状态](https://github.com/openclaw/openclaw/pull/235973)
- **存在较广的贡献协作信号。**发布记录标注 **209 commits、183 个 PR、69 位贡献者**；这支持其具有多人协作基础，但不是单日数据，也不能与其他项目缺失的同类指标直接排名。
- **针对复杂部署有可见治理投入。**多 Profile、模型协议兼容、诊断结构化等改动，有利于降低长期运维的不确定性。

**主要约束：**本期 58 条 PR 更新中有 44 条待合并，且审批、任务取消等关键改动尚未确认交付。其优势更适合概括为**覆盖面广、治理方向系统**，而不是“当前最稳定”或“已消除主要风险”。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **任务生命周期与执行状态可信度** | OpenClaw、Hermes、CoPaw、ZeroClaw、NanoBot | Stop 后不再启动子任务；设置累计时间/工具预算；中断不返回成功；确认前不继续执行；CLI 失败使用正确退出码 |
| **隔离、授权与隐私边界** | OpenClaw、Hermes、NanoClaw、CoPaw、ZeroClaw、LobsterAI | 审批与实际执行一致、凭证和日志脱敏、线程/记忆隔离、查询外发披露、远程技能传输保护 |
| **跨端与持久化一致性** | OpenClaw、Hermes、NanoBot、ZeroClaw | 刷新后答案仍可见、压缩不破坏可见历史、附件不重复、不同入口及时同步会话状态 |
| **工具与标准接口互通** | Moltis、Hermes、NanoBot、ZeroClaw、OpenClaw | 子智能体获得获准 MCP 工具；工具可发现、可调用；提供或请求 OpenAI 兼容端点；兼容推理字段 |
| **可恢复部署与配置管理** | OpenClaw、CoPaw、Hermes、LobsterAI | 恢复命令保留 Profile、完整恢复模型配置、降低插件更新成本、隔离测试与生产环境 |
| **成本与执行过程可观测性** | Hermes、OpenClaw、LobsterAI、NanoBot | 模型定价、实际使用模型、重试进度、子任务终态、预计计划与实际执行记录 |

其中最关键的共同点是：**“完成”正在被拆分为执行完成、结果保存、父任务接收、用户确认收到等不同状态。**这是自主智能体从演示走向生产工作流时必须补齐的语义基础。

## 5. 差异化定位分析

以下“适合关注的用户”依据本期工作内容推断，并非官方定位；“技术侧重点”也不代表完整架构评估。

| 项目 | 功能侧重 | 适合关注的用户 | 可见技术侧重点 |
|---|---|---|---|
| **OpenClaw** | 综合助手与多智能体运行治理 | 多任务、多实例及跨端使用者 | Gateway、会话状态、审批、Profile 与任务编排 |
| **Hermes Agent** | 长会话、多端助手及复杂自动化 | 长期运行、批处理和多模型重度用户 | 桌面/移动端、多 Profile、凭证池、后台任务 |
| **NanoBot** | 易用的个人助手交互界面 | 本地部署、移动阅读及文件生产用户 | WebUI 流式渲染、设置状态、附件与 MCP 接入 |
| **ZeroClaw** | 执行策略与集成能力扩展 | 自托管、外部客户端及工具集成开发者 | Rust 构建、安全策略、兼容网关、检索后端 |
| **LobsterAI** | 桌面工作台与插件承载 | 桌面生产力及跨平台应用用户 | Electron、DSH/DockKit、插件槽位、E2E/CI |
| **CoPaw** | 工作区、通知与多智能体配置 | 重视备份迁移和后台工作流的用户 | worker 生命周期、恢复状态、工具结果与记忆授权 |
| **NanoClaw** | 任务平台中的会话边界 | Linear 按 Issue 委派任务的用户 | 线程上下文传播、agent-runner 与容器镜像 |
| **Moltis** | 子智能体工具与执行基础设施复用 | MCP、远程节点及运行环境集成开发者 | 工具快照、Moonkit、ACP、节点与 VM 协议 |

其余五个项目缺少本期技术活动材料，不宜仅凭名称补充定位或架构判断。

## 6. 社区热度与成熟度

### 活跃度分层

- **高密度迭代：OpenClaw、Hermes Agent、NanoBot。**每天约 50 条 PR 更新，具备持续贡献供给；前两者更多暴露复杂运行场景问题，NanoBot 更偏交互质量收敛。
- **中等活动、安全与能力并进：ZeroClaw、CoPaw。**既有接口、模型与检索扩展，也有执行边界和数据可靠性问题；应重点观察审查与发布转化。
- **聚焦型工程维护：LobsterAI、NanoClaw、Moltis。**工作分别集中在桌面测试、上下文隔离、工具继承与能力复用，活动量较低不等于维护质量较差。
- **本窗口静默：PicoClaw、NullClaw、IronClaw、TinyClaw、ZeptoClaw。**不足以判断停滞或衰退。

### 热度不等于成熟度

可见 Issue 的最高评论数仅为 **4 条**，多数项目展示条目的点赞为 0，PR 评论数普遍缺失。因此，可以比较**开发活动密度**，但无法可靠评选“社区最热”或“用户最认可”项目。

本期质量巩固信号最明确的例子之一是 LobsterAI：PR 报告 Windows **27/27 组、132 项检查通过**，另有流程耗时降低约 **62.9%** 的结果。不过，这仍是特定测试与对照口径下的工程证据，不是全产品稳定性结论。

## 7. 值得关注的趋势信号

### ① 智能体竞争正在转向“可靠执行”

用户更关心停止是否生效、失败是否可见、结果是否真的交付。  
**开发建议：**将取消传播、幂等处理、终态记录和交付确认纳入核心设计，而不是作为 UI 补丁追加。

### ② 多智能体的难点是边界管理，而非创建更多 Agent

NanoClaw 的线程串扰、CoPaw 的重叠记忆目录、Moltis 的工具快照，以及 Hermes 的 Profile 路由问题，分别暴露了不同边界。  
**开发建议：**明确会话、记忆、工具、凭证和产物的归属与继承规则；工具继承必须同时保留授权约束。

### ③ 人机确认必须成为执行层的暂停点

ZeroClaw 的确认顺序问题与 OpenClaw 的审批一致性改动说明，“向用户发问”并不天然意味着执行已暂停。  
**开发建议：**在调度器或执行器中实现确认状态与恢复规则，不能仅依赖提示词表达。[相关修复候选](https://github.com/zeroclaw-labs/zeroclaw/pull/13854)

### ④ 长期运行将推动成本和过程可观测性成为基础能力

持续轮询、付费后无输出、失败却返回成功，比单次回答质量更直接损害用户信任。  
**开发建议：**记录累计耗时、实际模型、Token/成本、重试次数和产物状态，并配置明确预算。

### ⑤ 互操作扩展与安全收紧将同时发生

标准 API、MCP 和插件正在扩大使用场景，也扩大工具、数据和供应链边界。  
**开发建议：**新增连接能力时同步设计认证、最小权限、敏感信息过滤和数据外发说明，而不是接入完成后再补安全。

---

## 决策结论

**OpenClaw 是本期综合覆盖面与 PR 活动量较突出的参照项目，但尚无证据证明其交付稳定性领先全部同类。**Hermes 值得关注复杂自动化与长期会话需求，NanoBot 值得关注交互产品化，ZeroClaw 值得关注安全策略与标准接口，LobsterAI 则提供了较具体的工程验证样本。

对选型者而言，下一步最有价值的比较不是继续统计 PR 数量，而是验证：**关键缺陷是否进入发布版本、真实工作流能否完成回归，以及取消、恢复、隔离和成本控制是否具备可重复的行为。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-30｜项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **统计口径**：基于所提供的过去 24 小时数据；49 条 PR 更新仅展示了其中 20 条。PR 的 `CLOSED` 状态无法单独证明已经合并；Issue 关闭也不等同于修复已交付。评论正文、PR 合并记录及 CI 结果未提供，以下据此区分事实与判断。

## 1. 今日速览

过去 24 小时，NanoBot 有 **15 条 Issue 更新、49 条 PR 更新**，其中 6 条 Issue 已关闭、15 条 PR 已合并或关闭，开发活动较为活跃。已展示的 PR 高度集中在 **WebUI 易用性、流式阅读体验、移动端适配和操作安全**，显示当前工作重心偏向产品打磨，而非新增底层智能体能力。用户需求则延伸到可选 API、远程访问、界面精简及 MCP 邮箱集成，反映个人助手正被用于更多本地部署和外部集成场景。今日**没有新版本发布**；整体健康度可概括为“修复响应活跃，但待合并队列较大，实际交付和回归验证仍需跟踪”。代表性进展见 [#7752](https://github.com/HKUDS/nanobot/pull/7752)、[#7704](https://github.com/HKUDS/nanobot/pull/7704)。

## 2. 项目进展

### 已关闭的重要 PR：三项直接面向用户体验的修复

| PR | 推进内容 | 当前可确认状态 |
|---|---|---|
| [#7752：流式附件说明去重](https://github.com/HKUDS/nanobot/pull/7752) | 处理模型先流式输出答案、随后通过 `message` 工具附带相同说明时产生的重复文本；与重复消息、附件反馈方向一致。 | **CLOSED**，是否合并待确认 |
| [#7756：Ctrl+K 搜索中状态](https://github.com/HKUDS/nanobot/pull/7756) | 搜索历史尚未完成时显示加载指示，避免用户把先返回的标题结果误认为完整结果。 | **CLOSED**，是否合并待确认 |
| [#7753：触屏操作图标回归修复](https://github.com/HKUDS/nanobot/pull/7753) | 修复临时对话、更多、滚动到底部等按钮图标不可见，以及复制按钮偏移、裁切的问题。 | **CLOSED**，是否合并待确认 |

**整体推进判断**：上述工作主要减少日常交互摩擦，涉及消息展示正确性、搜索反馈和触屏可用性，属于具有直接用户价值的质量改进。不过，15 条已合并/关闭 PR 中只有 3 条展示了详情，不能据此完整评价当天的合并成果或版本完成度。

### 正在推进的关键工作

- **高风险操作保护**：[#7704](https://github.com/HKUDS/nanobot/pull/7704) 为放宽安全限制增加确认和 allowlist 校验；[#7706](https://github.com/HKUDS/nanobot/pull/7706) 为批量删除、目标取消、重启及 MCP 覆盖等操作增加保护。均为 **OPEN**。
- **设置状态一致性**：[#7707](https://github.com/HKUDS/nanobot/pull/7707) 处理“放弃修改”却触发保存的问题；[#7712](https://github.com/HKUDS/nanobot/pull/7712) 提前标注需要重启的设置。均为 **OPEN**。
- **自动化日历增强**：[#7736](https://github.com/HKUDS/nanobot/pull/7736) 按任务时区展示支持的周期计划在当月的预计执行，并区分预计计划与实际记录，仍为 **OPEN**。

## 3. 社区热点

### 评论最多的 Issue：并列 2 条评论

1. **[界面功能与 API 访问开关 #7699](https://github.com/HKUDS/nanobot/issues/7699)**  
   **OPEN，2 条评论，0 👍。** 用户希望拥有更细粒度的功能开关。结合其后续外观、滚动和 API 提案，核心诉求是让个人助手适应不同设备、工作流和部署需求，而不是统一启用全部功能。

2. **[WebUI 消息与附件重复 #7694](https://github.com/HKUDS/nanobot/issues/7694)**  
   **CLOSED，2 条评论，0 👍。** 场景涉及子代理生成 Word 文件和 PNG 预览，再通过消息工具交付成果。重复显示影响结果辨识和文件交付体验；相关方向的 [#7752](https://github.com/HKUDS/nanobot/pull/7752) 已关闭，但其是否完整覆盖该 Issue 仍需核验。

### 次级讨论与热度限制

- [路径缩略未遵守长度限制 #7700](https://github.com/HKUDS/nanobot/issues/7700)：**1 条评论**，说明基础工具函数的边界行为也受到关注。
- [更新测试被残留目录干扰 #7692](https://github.com/HKUDS/nanobot/issues/7692)：**1 条评论**，关注测试独立性与故障定位效率。
- 所有已列条目的 👍 均为 **0**，PR 评论数均为 `undefined`，因此**无法可靠评选“讨论最热 PR”或以反应数判断需求共识**。此外，同一作者集中提交多项需求，不应直接视为广泛社区共识。

## 4. Bug 与稳定性

以下按潜在影响排序，**不是维护者官方严重级别**；当前数据未显示明确的生产崩溃或已确认安全事件。

| 优先级 | 问题与影响 | 状态及 fix PR |
|---|---|---|
| **高：操作安全** | 放宽主机访问限制缺少充分确认；目标面板关闭可能触发目标停止，容易造成非预期操作。 | 已有 **OPEN** PR：[安全开关保护 #7704](https://github.com/HKUDS/nanobot/pull/7704)、[危险操作保护 #7706](https://github.com/HKUDS/nanobot/pull/7706) |
| **较高：设置正确性** | 点击“放弃修改”时，失焦自动保存可能先行触发，使用户意图与实际配置不一致。 | 已有 **OPEN** PR：[设置保存规则 #7707](https://github.com/HKUDS/nanobot/pull/7707) |
| **较高：CLI 自动化可靠性** | `/compact` 被模型提供方拒绝后仍以退出码 0 结束，脚本可能误判压缩成功。 | Issue [#7693](https://github.com/HKUDS/nanobot/issues/7693) **CLOSED**；已展示数据中未见明确 fix PR |
| **中：结果展示** | 助手文本和附件重复显示，干扰成果交付。 | Issue [#7694](https://github.com/HKUDS/nanobot/issues/7694) **CLOSED**；相关 PR [#7752](https://github.com/HKUDS/nanobot/pull/7752) **CLOSED**，覆盖范围及合并状态待确认 |
| **中：触屏回归** | 操作图标不可见，复制按钮偏移并被裁切。 | 已有 **CLOSED** PR [#7753](https://github.com/HKUDS/nanobot/pull/7753)，是否合并待确认 |
| **中：搜索定位** | Markdown 加载后布局变化，搜索命中内容移出视口。 | Issue [#7691](https://github.com/HKUDS/nanobot/issues/7691) **CLOSED**，但 fix PR [#7754](https://github.com/HKUDS/nanobot/pull/7754) 仍 **OPEN**，需跟踪交付闭环 |
| **低至中：边界处理** | `abbreviate_path()` 遇到长文件名或长域名时可能明显超过 `max_len`。 | Issue [#7700](https://github.com/HKUDS/nanobot/issues/7700) **OPEN**；未见明确 fix PR |

**测试稳定性专项：**

- [#7692](https://github.com/HKUDS/nanobot/issues/7692)：一次 `pip install` 超时留下目录，后续更新测试以 `FileExistsError` 提前失败。
- [#7690](https://github.com/HKUDS/nanobot/issues/7690)：Windows 的 CRLF 差异使测试在进入预期 Linux 同步失败路径前退出，影响回滚逻辑验证。
- [#7689](https://github.com/HKUDS/nanobot/issues/7689)：WhatsApp 媒体测试虽模拟下载，URL 校验仍依赖真实 DNS，造成离线环境不稳定。

三项 Issue 均已关闭，但未提供对应修复 PR；应核验其是否真正消除了环境依赖并恢复目标测试路径覆盖。

## 5. 功能请求与路线图信号

| 需求方向 | 用户诉求 | 下一版本信号 |
|---|---|---|
| **界面精简与阅读控制** | [减少视觉效果 #7717](https://github.com/HKUDS/nanobot/issues/7717)、[持久化自动跟随 #7716](https://github.com/HKUDS/nanobot/issues/7716)、[隐藏会话卡片 #7715](https://github.com/HKUDS/nanobot/issues/7715) | **相邻工作较活跃**：[减少阅读动画 #7720](https://github.com/HKUDS/nanobot/pull/7720)、[选择文本时暂停跟随 #7726](https://github.com/HKUDS/nanobot/pull/7726) 已有 OPEN PR，但不等于上述完整需求已被接受 |
| **本地助手 API 化** | [恢复可选、带认证的 OpenAI 兼容 HTTP 端点 #7718](https://github.com/HKUDS/nanobot/issues/7718) | 未见对应 PR；说明存在被其他应用调用的需求，暂无落地时间依据 |
| **远程访问引导** | [可选 Cloudflare Tunnel 集成 #7719](https://github.com/HKUDS/nanobot/issues/7719) | 未见对应 PR；有望降低部署门槛，但仍属提案 |
| **邮箱工具接入** | [Atomic Mail MCP 预设及浏览器登录 #7730](https://github.com/HKUDS/nanobot/issues/7730) | 未见对应 PR；具体场景是注册流程测试及重复欢迎邮件检查 |
| **分屏拖放反馈** | [拖动窗格时预览落点 #7697](https://github.com/HKUDS/nanobot/issues/7697) | Issue 提及关联分支；已有 [分屏边界修复 #7729](https://github.com/HKUDS/nanobot/pull/7729)，但不能据此确认拖放预览将进入下一版本 |

**判断**：从已有 PR 看，近期更可能继续交付的是 WebUI 阅读、移动端、设置反馈和操作保护类改进；API、隧道和新邮箱预设尚缺少可见实施证据。

## 6. 用户反馈摘要

> 未提供评论正文，以下仅提炼 Issue 描述中的直接反馈，不将其表述为评论共识。

- **成果交付要清晰、唯一**：生成文档与预览图后出现重复内容，说明用户已把 NanoBot 用于实际文件生产，而不仅是问答。[#7694](https://github.com/HKUDS/nanobot/issues/7694)
- **不同设备需要不同界面密度**：旧电脑、手机及小屏用户希望减少装饰效果和会话卡片占用；性能收益仍需测量，不能直接认定。[#7717](https://github.com/HKUDS/nanobot/issues/7717)、[#7715](https://github.com/HKUDS/nanobot/issues/7715)
- **阅读偏好存在分歧，需要可选设置**：部分用户希望自动跟随流式回复，另一些用户希望阅读位置保持稳定。[#7716](https://github.com/HKUDS/nanobot/issues/7716)
- **集成成本仍是痛点**：用户希望避免手动查找 MCP 地址，也希望通过标准 HTTP 客户端调用本地助手。[#7730](https://github.com/HKUDS/nanobot/issues/7730)、[#7718](https://github.com/HKUDS/nanobot/issues/7718)
- **正面反馈有限但明确**：功能开关提案作者表达了对设计和细节投入的认可，同时提出可用性改进建议；不能据此推断整体用户满意度。[#7699](https://github.com/HKUDS/nanobot/issues/7699)

## 7. 待处理积压与维护提醒

**当前无法确认“长期未响应”积压**：所列条目均创建于 12 月 29—30 日，且缺少维护者回复时间。以下是应优先跟踪的待办，而非长期搁置判定：

1. **优先审阅高风险操作与设置保存 PR**：[#7704](https://github.com/HKUDS/nanobot/pull/7704)、[#7706](https://github.com/HKUDS/nanobot/pull/7706)、[#7707](https://github.com/HKUDS/nanobot/pull/7707)。这些变更关系到用户授权边界和配置意图，应先于纯视觉优化验证。
2. **补齐关闭到交付的追踪链路**：重点核对已关闭 Issue [#7691](https://github.com/HKUDS/nanobot/issues/7691) 与仍开放的 fix PR [#7754](https://github.com/HKUDS/nanobot/pull/7754)，避免将关闭状态误当作修复已可用。
3. **处理明确、可复现的边界缺陷**：[#7700](https://github.com/HKUDS/nanobot/issues/7700) 仍开放，建议补充长文件名、长域名及极小长度限制的回归测试。
4. **管理集中式 WebUI 变更的集成风险**：多个 OPEN PR 同时涉及滚动、搜索、分屏、触屏和设置交互，建议组合验证，而不仅逐 PR 验证。重点包括 [#7726](https://github.com/HKUDS/nanobot/pull/7726)、[#7732](https://github.com/HKUDS/nanobot/pull/7732)、[#7729](https://github.com/HKUDS/nanobot/pull/7729)。

**结论**：NanoBot 当前呈现较高的开发活跃度和明确的体验质量改进方向。下一阶段最值得观察的不是 PR 数量继续增长，而是这批修复能否完成合并、组合回归和版本交付，并使已关闭的问题形成可验证的解决闭环。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-30**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **统计口径**：基于提供的过去 24 小时数据；明细仅覆盖 30/50 条 Issue、20/50 条 PR。PR 评论数为 `undefined`，未提供评论正文或合并记录，因此不能确认 PR 讨论排名、关闭原因及实际合并情况。下文严格区分“已关闭”“修复提案”和“已发布”。

## 1. 今日速览

过去 24 小时共有 **50 条 Issue 更新、50 条 PR 更新和 1 个 Canary 版本发布**，项目开发与反馈活动密集。Issue 中 47 条处于新开/活跃状态、3 条关闭；PR 中 42 条待合并、8 条合并或关闭，但这些数字不足以单独判断积压是否增长。[项目入口](https://github.com/NousResearch/hermes-agent)

今日可见开发重点是**凭证脱敏、日志隐私、桌面会话一致性和模型调用可靠性**，相关修复大多仍处于 OPEN 状态。[安全修复示例](https://github.com/NousResearch/hermes-agent/pull/179560) · [桌面修复示例](https://github.com/NousResearch/hermes-agent/pull/179567)

用户问题集中在移动端能力缺口、多 Profile 路由、长会话连续性，以及自动化任务的成本与可观测性。整体呈现“**交付活跃，但跨端和复杂部署场景仍有稳定性压力**”的状态，当前数据尚不能证明这些问题已随最新版本解决。[移动端历史问题](https://github.com/NousResearch/hermes-agent/issues/179476) · [多 Profile 问题](https://github.com/NousResearch/hermes-agent/issues/179436)

## 2. 版本发布

### Canary：`canary.20261229T064713Z-v1.1.2`

- **版本标识**：`v1.1.2+canary.20261229T064713Z`
- **发布说明日期**：2026-12-29；本次统计窗口收录 1 个新版本。
- **已知内容**：发布说明包含 Hermes Desktop 下载区，可见 macOS Apple Silicon DMG 条目。
- **更新内容与破坏性变更**：提供的说明在下载表处截断，**无法确认功能清单、修复清单、兼容性变化或迁移要求**，也不能认定今日 OPEN PR 已包含在版本中。
- **升级建议**：作为 Canary，建议先在测试环境验证模型路由、历史记录、Profile 和远程网关连接；这是运维建议，并非该版本官方迁移要求。

[查看 Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2)

## 3. 项目进展

### 已关闭的重要 PR

| PR | 推进内容 | 状态与判断 |
|---|---|---|
| [#179559](https://github.com/NousResearch/hermes-agent/pull/179559) | 针对流式回复与持久化回复在边界空白不一致时，可能丢失开头字符的问题调整处理逻辑 | **CLOSED**；未提供合并信息，不能视为已进入主分支 |
| [#179562](https://github.com/NousResearch/hermes-agent/pull/179562) | 自动执行 JS 格式化与 lint 修正 | **CLOSED**；该工作流也可能因 CI 失败或主分支变化关闭，不能推断为合并 |

### 已关闭的相关 Issue

- [#179400](https://github.com/NousResearch/hermes-agent/issues/179400)：Codex WebSocket 复用受凭证轮换影响，涉及多凭证部署的连接复用效率。
- [#179388](https://github.com/NousResearch/hermes-agent/issues/179388)：通用 `/v1/models` 服务返回的推理等级未被模型选择器采用。
- [#179377](https://github.com/NousResearch/hermes-agent/issues/179377)：缺少单轮总耗时/工具调用预算，持续轮询可能无限运行并消耗 Token。

**进展评价**：可确认有问题进入关闭状态，也有持续的修复供给；但缺少关闭原因、完整合并清单和发布关联，今天更适合评价为“**修复管线活跃，落地程度待核实**”，而非“大批问题已解决”。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **3 条**，所有展示条目的 👍 均为 0，属于分散、低强度讨论，尚无高互动共识议题。

| 热点 | 评论 | 背后诉求 |
|---|---:|---|
| [#179473：DeepSeek 经 OpenRouter Anthropic Messages 接口报 400](https://github.com/NousResearch/hermes-agent/issues/179473) | 3 | 模型协议适配必须正确处理 reasoning/thinking 历史，避免工具链可用但请求失败 |
| [#179493：Android 暂停目标无法清除](https://github.com/NousResearch/hermes-agent/issues/179493) | 2 | 用户需要可控的长期目标生命周期，而非无法移除的残留状态 |
| [#179476：Android 压缩前历史不可见](https://github.com/NousResearch/hermes-agent/issues/179476) | 2 | 上下文压缩不应破坏用户可见的完整会话记录 |
| [#179339：iPhone Action Button 无响应](https://github.com/NousResearch/hermes-agent/issues/179339) | 2 | 移动助手的快捷入口需要真正可用，而不只是可配置 |

PR 端无法依据评论数排名；从主题密度看，凭证脱敏是值得关注的开发方向，但不应将其等同于社区讨论热度。[相关 PR #179568](https://github.com/NousResearch/hermes-agent/pull/179568)

## 5. Bug 与稳定性

以下按**潜在影响**排序，属于日报分析排序，不替代项目原有 P2/P3 标签。“未见 fix PR”仅指本次提供的明细。

| 优先关注 | 问题与影响 | 修复状态 |
|---|---|---|
| 高：服务崩溃 | [#179479](https://github.com/NousResearch/hermes-agent/issues/179479)：旧 CPU 上 NumPy 导入触发非法指令，客户端连接时可能使整个网关退出，即使关闭唤醒词也受影响 | OPEN；未见对应 fix PR |
| 高：凭证与隐私暴露 | 图像/视频分析错误可能包含 API Key、签名链接；无客户端会话事件可能进入服务日志并包含聊天内容或系统提示 | 修复提案 [#179560](https://github.com/NousResearch/hermes-agent/pull/179560)、[#179558](https://github.com/NousResearch/hermes-agent/pull/179558) 均 OPEN |
| 高：脱敏不完整 | Bearer 凭证、含引号值、以 `$` 开头的字面值，以及 JSON 工具结果存在脱敏遗漏或格式损坏风险 | 修复提案 [#179568](https://github.com/NousResearch/hermes-agent/pull/179568)、[#179569](https://github.com/NousResearch/hermes-agent/pull/179569)、[#179571](https://github.com/NousResearch/hermes-agent/pull/179571) 均 OPEN |
| 高：付费后结果丢失 | [#179572](https://github.com/NousResearch/hermes-agent/issues/179572)：`batch_runner --reasoning_disabled` 被报告完成付费调用后丢弃全部样本，输出为空且退出码为 0 | OPEN；未见对应 fix PR |
| 高：跨 Profile 归属错误 | [#179436](https://github.com/NousResearch/hermes-agent/issues/179436)：插件会话 RPC 使用环境 Profile 路由，可能让产物关联错误会话/Profile | OPEN；未见对应 fix PR |
| 中高：模型调用受阻 | [#179473](https://github.com/NousResearch/hermes-agent/issues/179473)：DeepSeek 请求 400；[#179477](https://github.com/NousResearch/hermes-agent/issues/179477)：初始化 fallback 后丢失 Claude 凭证池，额度耗尽时不轮换 | 均 OPEN；未见对应 fix PR |
| 中高：工具能力失效 | [#179547](https://github.com/NousResearch/hermes-agent/issues/179547)：`message_agent` 已注入但模型不可调用；[#179545](https://github.com/NousResearch/hermes-agent/issues/179545)：memory 批量 patch 失败 | 均 OPEN；未见对应 fix PR |
| 中：移动端会话体验 | [#179476](https://github.com/NousResearch/hermes-agent/issues/179476)：压缩前历史不可见；[#179493](https://github.com/NousResearch/hermes-agent/issues/179493)：目标无法清除；[#179573](https://github.com/NousResearch/hermes-agent/issues/179573)：语音收发链路缺失 | 均 OPEN；未见对应 fix PR |
| 中：桌面连接与运维 | [#179485](https://github.com/NousResearch/hermes-agent/issues/179485)：休眠后本机工具连接失效；[#179500](https://github.com/NousResearch/hermes-agent/issues/179500)：断连时诊断上传仍依赖网关；[#179520](https://github.com/NousResearch/hermes-agent/issues/179520)：无法删除 Profile | 均 OPEN；未见对应 fix PR |

另有浏览器私有地址对话框保护一致性修复 [#179576](https://github.com/NousResearch/hermes-agent/pull/179576)，当前仍为 OPEN，值得纳入安全回归检查。

## 6. 功能请求与路线图信号

### 已有 PR，具备近期交付信号

- **后台任务降噪**：每个后台任务完成时只做单行更新，全部完成后再输出完整报告，减少重复长篇回复。[PR #179570，OPEN](https://github.com/NousResearch/hermes-agent/pull/179570)
- **桌面工具过程可读性**：新增保持工具行展开的外观偏好，便于持续查看命令和输出。[PR #179561，OPEN](https://github.com/NousResearch/hermes-agent/pull/179561)
- **模型成本透明度**：为 SayGM 模型抓取定价并显示在 `/model` 选择器中。[PR #179566，OPEN](https://github.com/NousResearch/hermes-agent/pull/179566)

这些是明确的实现信号，但**尚不能承诺进入下一版本**。

### 需求明确，尚未见对应实现

- **长期会话读取**：突破 20,000 条导出上限对“读取最新消息”的影响；报告中的 Bot Chat 已有 21,250 条可导出消息。[Issue #179494](https://github.com/NousResearch/hermes-agent/issues/179494)
- **多智能体管理能力**：允许非 GUI Agent 发现、创建、共享 Projects，并在创建任务前检查 Kanban 绑定。[Issue #179447](https://github.com/NousResearch/hermes-agent/issues/179447) · [#179446](https://github.com/NousResearch/hermes-agent/issues/179446)
- **移动端性能可观测性**：Android 显示生成期间及完成后的 Tokens/s。[Issue #179537](https://github.com/NousResearch/hermes-agent/issues/179537)
- **定时任务可追踪性**：失败通知和执行记录应携带实际使用模型。[Issue #179578](https://github.com/NousResearch/hermes-agent/issues/179578)

**路线图信号**：需求正在从“单次聊天可用”延伸到“长期运行、多智能体协作、跨端管理与成本可控”；这是一种需求趋势判断，不是官方路线图声明。

## 7. 用户反馈摘要

> 未提供评论正文，以下仅提炼 Issue 描述中的用户报告，不能替代评论情绪分析。

- **移动端尚不能完全承担桌面替代角色**：历史记录、语音收发和硬件快捷入口存在缺口，影响随时查看与操作个人助手的体验。[#179476](https://github.com/NousResearch/hermes-agent/issues/179476) · [#179573](https://github.com/NousResearch/hermes-agent/issues/179573) · [#179339](https://github.com/NousResearch/hermes-agent/issues/179339)
- **长期自治需要明确成本边界**：持续轮询缺少总预算、批处理付费后无产出，说明“可停止、可核算、失败可见”是自动化工作流的重要诉求。[#179377](https://github.com/NousResearch/hermes-agent/issues/179377) · [#179572](https://github.com/NousResearch/hermes-agent/issues/179572)
- **高级用户已在实践复杂编排**：用户使用个人助手、A2A 协调器、开发者/审查者和 Docker 终端协作，但工具发现与看板绑定成为启动障碍。[#179446](https://github.com/NousResearch/hermes-agent/issues/179446)
- **局部功能正常反而增加排障难度**：Windows 休眠恢复后聊天仍可用，但本机工具不可用；移动端看不到旧历史，而同一会话在其他端仍可见，均体现出跨通道状态不一致。[#179485](https://github.com/NousResearch/hermes-agent/issues/179485) · [#179476](https://github.com/NousResearch/hermes-agent/issues/179476)

当前样本以缺陷与需求报告为主，**不足以计算满意度，也没有足够材料归纳明确的正向评价**。

## 8. 待处理积压

**无法确认“长期未响应”事项**：展示条目主要创建于 12 月 29—30 日，且缺少维护者回复与完整历史。0 评论不等于无人处理，不能据此认定维护响应不足。

建议优先进入后续跟踪队列：

| 跟踪事项 | 关注理由 |
|---|---|
| [#179479：旧 CPU 网关崩溃](https://github.com/NousResearch/hermes-agent/issues/179479) | 影响服务可用性，需确认支持范围与规避方案 |
| [#179572：批处理付费后丢样本](https://github.com/NousResearch/hermes-agent/issues/179572) | 同时涉及成本、结果完整性和错误退出语义 |
| [#179436：跨 Profile 会话路由](https://github.com/NousResearch/hermes-agent/issues/179436) | 需厘清影响范围及 Profile 隔离边界 |
| [#179486：多 Profile 插件更新耗时数小时](https://github.com/NousResearch/hermes-agent/issues/179486) | 影响规模化部署与更新效率 |
| [#179557：Kanban 调度时区漂移 PR](https://github.com/NousResearch/hermes-agent/pull/179557) | 摘要明确包含“do not merge from this card”，应先澄清流程，不能作为普通待合并修复处理 |

### 健康度结论

**活跃度高，稳定性修复方向清晰，但交付闭环仍需验证。** 下一期日报应优先追踪安全脱敏 PR 是否合并、网关崩溃与批处理丢样本是否获得修复，以及这些修复是否真正进入可用发布版本，而非仅统计新增 PR 数量。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls) · [版本列表](https://github.com/NousResearch/hermes-agent/releases)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-30｜统计范围：所提供的过去 24 小时更新数据**

> **数据说明：**项目标识为 `qwibitai/nanoclaw`，但所提供条目的链接均指向 `nanocoai/nanoclaw`。下文沿用条目中的仓库路径，仓库归属及链接有效性有待核实。PR 评论数字段为 `undefined`，不能视为零评论；`CLOSED` 也不能直接视为已合并。

## 1. 今日速览

过去 24 小时共有 **1 条 Issue、5 条 PR 更新**，其中 4 条 PR 待合并、1 条已关闭，没有新版本发布。按更新条目数看，项目保持一定维护活跃度，但 5 条 PR 中有 3 条来自镜像刷新机器人，人工开发主要集中在会话上下文隔离和依赖维护。最值得关注的是 Linear agent session 收到无关 Issue 上下文的报告，已有相关修复 PR，但尚未合并。整体呈现“**稳定性修复与供应链维护为主、尚无已确认交付的新功能**”的状态。  
参考：[Issue #4784](https://github.com/nanocoai/nanoclaw/issues/4784) · [修复 PR #4785](https://github.com/nanocoai/nanoclaw/pull/4785) · [依赖 PR #4782](https://github.com/nanocoai/nanoclaw/pull/4782)

## 2. 项目进展

### 已关闭：一次 agent 镜像刷新，是否落地尚不明确

- **[#4781：更新 hardened agent 镜像](https://github.com/nanocoai/nanoclaw/pull/4781)**  
  将 `v2026.11.0` 对应的镜像目标更新为 `v2026.11.0-20261229T0745`，当前状态为 **CLOSED**。由于数据未提供合并标志，不能认定该镜像已经进入主分支或部署环境，也不能据此判断包含了哪些具体安全修复。

### 待合并：两项实质性维护工作

- **[#4785：限制群组线程之间的上下文传播](https://github.com/nanocoai/nanoclaw/pull/4785)**  
  拟让线程消息仅传向会话顶层，新建或空闲线程也仅从顶层获得初始上下文，不再直接接收兄弟线程消息；DM 线程保持不变。这是当天最重要的行为修正，但目前仍属待交付改动。

- **[#4782：更新 agent-runner 依赖并保留锁文件中的 libc](https://github.com/nanocoai/nanoclaw/pull/4782)**  
  涉及 Anthropic SDK、MCP SDK 及 Bun/Node 类型依赖更新。PR 声称同时避免 agent 镜像增大约 **320 MB**，体现出对依赖升级与部署成本的兼顾；实际效果仍待验证及合并。

**进展判断：**修复方向已经明确，但提供的数据中没有可确认的已合并 PR，因此不宜将上述工作计为正式交付。

## 3. 社区热点

目前**无法按讨论热度可靠排序**：唯一 Issue 为 0 评论、0 👍，所有 PR 的评论数缺失，👍 均为 0。以下按影响程度而非互动量列出关注点：

| 关注主题 | 相关条目 | 背后诉求 |
|---|---|---|
| 多会话上下文隔离 | [#4784](https://github.com/nanocoai/nanoclaw/issues/4784)、[#4785](https://github.com/nanocoai/nanoclaw/pull/4785) | 用户期望每个 Linear Issue 对应的 agent session 保持清晰的上下文边界，避免无关任务信息干扰 |
| 依赖升级与镜像体积 | [#4782](https://github.com/nanocoai/nanoclaw/pull/4782) | 在跟进 SDK 的同时，避免部署包显著膨胀 |
| hardened 镜像持续刷新 | [#4786](https://github.com/nanocoai/nanoclaw/pull/4786)、[#4783](https://github.com/nanocoai/nanoclaw/pull/4783)、[#4781](https://github.com/nanocoai/nanoclaw/pull/4781) | 维护加固镜像基线；多个候选版本并存，需要明确最终采用版本 |

## 4. Bug 与稳定性

### 优先级高：Linear 会话混入无关 Issue 上下文

- **报告：**[Issue #4784](https://github.com/nanocoai/nanoclaw/issues/4784)，状态 OPEN。
- **报告环境：**NanoClaw `v2026.11.0`；macOS 26.6.1、arm64、Docker 29.10.1；Linear agent sessions；Claude Opus 5.5。
- **用户观察：**按 Issue 建立的 agent session 收到了其他无关 Issue 的上下文。
- **潜在影响：**可能导致任务理解、回答或执行结果被无关信息污染；也值得检查上下文隔离是否符合预期。现有摘要不足以确认存在越权访问或实际敏感数据泄露。
- **修复状态：****已有相关 fix PR，尚未合并**：[PR #4785](https://github.com/nanocoai/nanoclaw/pull/4785)。其线程传播规则与该问题直接相关，但是否完整解决 Linear 场景，仍需回归验证。

本批数据未提供其他崩溃、回归或已确认安全漏洞报告。

## 5. 功能请求与路线图信号

- **未出现明确的新功能请求。**当天用户诉求主要是修正既有会话隔离行为，而非增加新能力。[Issue #4784](https://github.com/nanocoai/nanoclaw/issues/4784)
- **近期候选：上下文传播规则收紧。**已有具体实现 PR，是较明确的近期稳定性改进信号；但没有合并时间或发布计划，不能认定会进入下一版本。[PR #4785](https://github.com/nanocoai/nanoclaw/pull/4785)
- **维护方向：SDK 跟进与运行环境更新。**依赖升级及镜像刷新表明项目继续维护 agent 运行基础设施，但不等同于新增产品功能。[PR #4782](https://github.com/nanocoai/nanoclaw/pull/4782) · [PR #4786](https://github.com/nanocoai/nanoclaw/pull/4786)

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论。**以下仅来自问题正文，而非社区讨论：

- **使用场景：**用户通过 Linear 按 Issue/线程组织 agent 工作，依赖会话边界管理多个任务。
- **明确痛点：**无关 Issue 的上下文进入当前 session，破坏了“当前任务只使用相关信息”的使用预期。
- **反馈边界：**当前只有一份报告，无法判断影响范围、复现频率或整体用户满意度，也没有足够依据概括普遍正面反馈。

来源：[Issue #4784](https://github.com/nanocoai/nanoclaw/issues/4784)

## 7. 待处理积压

**本批数据不足以识别长期未响应积压。**所有条目均创建于 12 月 29—30 日，不能将这些新条目标记为长期滞留。建议维护者优先跟进：

1. **验证上下文隔离修复的覆盖范围。**确认 Linear 的跨 Issue 场景是否被修复，并检查群组顶层、兄弟线程及 DM 行为是否符合预期。[#4784](https://github.com/nanocoai/nanoclaw/issues/4784) · [#4785](https://github.com/nanocoai/nanoclaw/pull/4785)
2. **明确镜像刷新 PR 的取舍。**#4783 与 #4786 均处于 OPEN，且摘要显示二者替换相同的旧摘要值，应核实是否存在替代关系，避免并行候选造成版本选择混淆。[#4783](https://github.com/nanocoai/nanoclaw/pull/4783) · [#4786](https://github.com/nanocoai/nanoclaw/pull/4786)
3. **验证依赖升级与体积控制结果。**重点检查 SDK 兼容性、锁文件变更及实际镜像大小。[#4782](https://github.com/nanocoai/nanoclaw/pull/4782)

**健康度结论：**项目存在持续维护信号，关键用户问题也已出现对应修复方案；当前主要不确定性在于修复是否通过验证并合并，以及镜像更新是否真正落地。仅凭这一天的数据，尚不足以评估长期响应效率或社区增长趋势。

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
**日期：2026-12-30** · [项目仓库](https://github.com/netease-youdao/LobsterAI)

> **统计口径**：依据所提供的近 24 小时数据：Issues 更新 0 条，PR 更新 12 条，其中 OPEN 2 条、CLOSED 10 条，无新版本发布。部分 PR 的更新时间标记为 12 月 29 日，本文按给定数据集汇总，不额外推断时区或统计边界。**CLOSED 不等于已合并**；下文不将关闭状态视为代码已进入主分支。

## 1. 今日速览

LobsterAI 本期呈现出**代码侧活跃、用户讨论侧证据不足**的状态：12 条 PR 涉及 4 位贡献者，但没有 Issues 更新，且 PR 评论数均未提供。开发重点集中在 DSH/Workbench 桌面工作台、Windows 稳定性和 CI 提效，同时推进移动端订阅信息展示与低余额提示。最明确的量化进展来自测试流水线：相关 PR 报告 Windows 27 组、132 项检查通过，以及回归流程耗时显著下降。当前最值得跟进的是仍开放的远程技能包 HTTPS 限制和失效符号链接复制修复；本期未发布新版本，上述改动是否合并、何时交付仍需核实。  
相关：[工作台整合 #3629](https://github.com/netease-youdao/LobsterAI/pull/3629) · [CI 提效 #3624](https://github.com/netease-youdao/LobsterAI/pull/3624) · [技能包安全 #3622](https://github.com/netease-youdao/LobsterAI/pull/3622)

## 2. 项目进展

以下为本期重要的 **CLOSED PR**，其实际合并状态需另行确认。

| 方向 | 重要进展 | 对项目的意义 |
|---|---|---|
| 工作台整合 | [#3629](https://github.com/netease-youdao/LobsterAI/pull/3629)：将右侧栏统一到 DSH 原生 `sidebarRight` / DockKit，通过可信槽位投影承载 LobsterAI 产物、编辑器和第三方插件 | 减少多套侧栏并存带来的交互割裂，为插件与原生功能共享标签栏、分栏布局提供基础 |
| 模型请求体验 | [#3628](https://github.com/netease-youdao/LobsterAI/pull/3628)：采用上游重试默认策略，在助手回合中展示重试进度，并区分重试通知、模型输出和最终错误 | 提升请求卡住或失败时的可解释性，减少用户将重试等待误认为无响应的可能 |
| Windows 交互与资源清理 | [#3620](https://github.com/netease-youdao/LobsterAI/pull/3620)：修复文件拖拽提示可见性；[#3627](https://github.com/netease-youdao/LobsterAI/pull/3627)：处理重复文件夹选择器取消及等待工作进程退出 | 同时改善桌面交互和测试环境清理可靠性 |
| 测试环境隔离 | [#3626](https://github.com/netease-youdao/LobsterAI/pull/3626)：在 Electron 会话启动前隔离 Workbench E2E 环境，避免临时测试配置触发生产更新检查、被计为新安装 | 减少测试对生产服务和安装统计的干扰 |
| 付费信息透明度 | [#3623](https://github.com/netease-youdao/LobsterAI/pull/3623)：Android/iOS 支付前展示可展开的升级额度明细，并链接对应语言的平台规则；[#3625](https://github.com/netease-youdao/LobsterAI/pull/3625)：在输入框上方展示符合条件的低余额优惠提示 | 提高升级费用、额度计算与优惠入口的可见性 |

### CI 的量化改善

- **回归覆盖恢复完整**：[ #3620](https://github.com/netease-youdao/LobsterAI/pull/3620) 报告 Windows 测试从 **23/27 组提升至 27/27 组**，132 项检查全部通过，无跳过或阻塞组。
- **完整回归提速**：[ #3624](https://github.com/netease-youdao/LobsterAI/pull/3624) 将 27 组 Windows 工作台测试分配到 4 个并行 runner；摘要报告流程耗时 **8 分 40 秒**，包含排队、Linux 和最终门禁，较其对照运行减少 **14 分 40 秒，约 62.9%**。
- **另一组 PR 检查提速**：[ #3618](https://github.com/netease-youdao/LobsterAI/pull/3618) 报告从工作流创建到最后一项选定检查完成的时间由 **9 分 07 秒降至 4 分 55 秒**，17 项选定检查通过，另有 7 项计划跳过；同时移除自动 macOS 作业，需关注替代验证安排。

**进展判断**：本期更接近“桌面工作台整合与工程质量收敛”，而非核心智能体能力的大幅扩张。CI 提速有明确数据支撑，但不同 PR 的测试范围与计时口径不同，不能直接累加收益。

另有已关闭的 [#3619「Bugfix/cron 2026.12.28」](https://github.com/netease-youdao/LobsterAI/pull/3619)，摘要主要是未填写的模板，无法判断具体修复内容或影响范围。

## 3. 社区热点

**无法客观评选“讨论最活跃”条目**：本期无 Issues 更新，所有 PR 的评论数均为 `undefined`，👍 均为 0。以下仅按技术影响列出值得关注的议题，不代表社区热度排名。

- **插件与原生工作台如何共存**：[ #3629](https://github.com/netease-youdao/LobsterAI/pull/3629) 聚焦统一标签栏和分栏布局，反映出随着产物、编辑器和插件增加，工作台需要更一致的承载机制。
- **远程技能安装的信任边界**：[ #3622](https://github.com/netease-youdao/LobsterAI/pull/3622) 提议拒绝明文 HTTP 技能压缩包，涉及可扩展智能体的供应链安全。
- **Windows 回归反馈速度**：[ #3624](https://github.com/netease-youdao/LobsterAI/pull/3624) 给出较完整的耗时改善数据，体现维护者在持续投入跨平台测试效率。

## 4. Bug 与稳定性

以下按**潜在影响**排序，并非项目官方严重性评级；本期没有新增 Issue 报告可供交叉验证。

| 优先级 | 问题与影响 | Fix PR / 状态 |
|---|---|---|
| **高：潜在供应链风险** | 远程技能压缩包接受明文 HTTP；在未提供可选 SHA-256 固定校验值时，网络攻击者可能替换传输内容。未提供实际利用事件证据 | [#3622](https://github.com/netease-youdao/LobsterAI/pull/3622)，**OPEN**，提议仅接受 HTTPS |
| **中：文件复制中断** | 递归复制在解引用失效符号链接时可能抛出 `ENOENT`，导致整个复制任务终止 | [#3621](https://github.com/netease-youdao/LobsterAI/pull/3621)，**OPEN**，提议跳过此类条目 |
| **中：Windows 资源清理失败** | 合并后检查曾因临时 DSH 目录 `EBUSY` 提前停止；摘要明确表示日志未识别锁持有者，不能断言根因已确定 | [#3627](https://github.com/netease-youdao/LobsterAI/pull/3627)，**CLOSED**，处理选择器与工作进程退出生命周期 |
| **中：测试流量污染生产环境** | 一次性 Workbench 配置可能触发生产更新检查，并被识别为新安装 | [#3626](https://github.com/netease-youdao/LobsterAI/pull/3626)，**CLOSED**，增加 E2E 环境隔离 |
| **中低：请求失败状态不清晰** | 模型请求卡住或失败时，重试过程缺少清晰展示 | [#3628](https://github.com/netease-youdao/LobsterAI/pull/3628)，**CLOSED**，统一重试策略并展示进度 |
| **中低：Windows 拖拽提示可见性** | 文件拖拽提示可能不可见，影响操作引导 | [#3620](https://github.com/netease-youdao/LobsterAI/pull/3620)，**CLOSED**，包含对应修复 |

## 5. 功能请求与路线图信号

本期没有用户新开功能请求，以下判断仅来自开发 PR，**不代表已承诺的下一版本计划**。

- **统一、可扩展的桌面工作台**：右侧栏承载机制整合是最明显的架构信号，后续值得观察第三方插件与原生产物界面的兼容性验证。[#3629](https://github.com/netease-youdao/LobsterAI/pull/3629)
- **更透明的请求执行状态**：重试进度进入聊天回合，说明交互重点不仅是最终结果，也包括等待与失败过程。[#3628](https://github.com/netease-youdao/LobsterAI/pull/3628)
- **订阅额度与优惠信息前置**：移动端支付前明细、桌面端输入区低余额优惠提示，均指向降低用户理解计费规则和寻找优惠入口的成本。[#3623](https://github.com/netease-youdao/LobsterAI/pull/3623) · [#3625](https://github.com/netease-youdao/LobsterAI/pull/3625)
- **技能安装安全收紧**：HTTPS 限制若被采纳，现有使用 HTTP 地址的远程技能分发入口将需要调整；目前仍是待处理提案。[#3622](https://github.com/netease-youdao/LobsterAI/pull/3622)

## 6. 用户反馈摘要

**缺少可引用的真实用户反馈**：数据中没有 Issues 或评论正文，因此无法提炼用户原话、满意度或痛点发生频率。

从 PR 描述只能识别开发者正在处理的使用场景，不能将其等同于已验证的社区共识：

- 长时间模型请求需要明确的重试状态，避免用户无法判断是否仍在执行。[#3628](https://github.com/netease-youdao/LobsterAI/pull/3628)
- Windows 文件拖拽和文件夹选择应提供稳定、可见的交互反馈。[#3620](https://github.com/netease-youdao/LobsterAI/pull/3620) · [#3627](https://github.com/netease-youdao/LobsterAI/pull/3627)
- 升级订阅前需要理解额度构成，低余额时需要更容易发现有效优惠。[#3623](https://github.com/netease-youdao/LobsterAI/pull/3623) · [#3625](https://github.com/netease-youdao/LobsterAI/pull/3625)

## 7. 待处理积压

本期仅有两条 OPEN PR，均创建于 12 月 29 日，**不足以认定为长期未响应积压**；也没有历史 Issue 数据可用于判断长期积压。

| 建议顺序 | 待处理项 | 维护建议 |
|---|---|---|
| **优先审查** | [#3622：拒绝 HTTP 远程技能包](https://github.com/netease-youdao/LobsterAI/pull/3622) | 核实协议限制的覆盖范围、现有分发地址兼容性，以及面向用户的错误提示 |
| **随后处理** | [#3621：跳过失效符号链接](https://github.com/netease-youdao/LobsterAI/pull/3621) | 验证失效链接被跳过，同时确保其他真实文件系统错误不会被意外吞掉 |

此外，建议补全 [#3619](https://github.com/netease-youdao/LobsterAI/pull/3619) 的变更说明，并核对 [#3618](https://github.com/netease-youdao/LobsterAI/pull/3618) 移除自动 macOS 作业后的覆盖安排。

**健康度结论**：工程活动积极，Windows 回归覆盖与流水线效率出现可量化改善；但发布交付、关闭 PR 的合并状态以及真实用户反馈仍存在信息缺口。短期最重要的是推进两个开放修复的审查，并确认工作台整合后的跨平台回归结果。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-12-30

> 数据范围：所提供的过去 24 小时 GitHub 更新快照。PR 的创建、更新时间均标注为 2026-12-29，本文按给定统计窗口归纳。`CLOSED` 不等同于已合并；评论字段为 `undefined`，不能据此判断讨论热度。

## 1. 今日速览

- 今日记录到 **2 条 PR 更新、0 条 Issue 更新、0 个新版本**，项目呈现低量、聚焦工程实现的维护节奏。[项目仓库](https://github.com/moltis-org/moltis)
- 工程调整主要围绕 Moonkit 集成、共享执行能力与协议展开；相关 PR 已关闭，但现有数据无法确认是否合并，因此不能认定这些改动已经落地。[PR #1431](https://github.com/moltis-org/moltis/pull/1431)
- 稳定性方面，一项开放修复正在处理 `spawn_agent` 子智能体无法获得 MCP 工具的问题，关系到多智能体任务委派时的工具可用性。[PR #1430](https://github.com/moltis-org/moltis/pull/1430)
- 整体看，项目仍有明确的维护与修复动作，但样本有限，尚不足以判断长期活跃度、维护响应速度或发布健康度。[PR 更新列表](https://github.com/moltis-org/moltis/pulls)

## 2. 项目进展

### 已关闭：Moonkit 集成与共享能力重构

**[PR #1431 — refactor(moonkit): share agent recipes, node execution, Daytona and VM protocols](https://github.com/moltis-org/moltis/pull/1431)**  
作者：`penso`｜状态：**CLOSED，是否合并未确认**

根据提供的摘要，该 PR 涉及：

- 将 Moonkit 固定到包含上游 `moonframehq/moonkit#12` 合并内容的提交，并包含既有调度器。
- 更新工作区及桌面端锁文件、Nix 源码哈希。
- 使用 Moltis 的智能体目录、ACP 默认配置、登录命令和安装配方。
- 标题还涉及节点执行、Daytona 与 VM 协议共享，但摘要截断，无法确认具体实现范围。

**进展判断：**这是一项面向依赖一致性与能力复用的工程重构，有望减少集成层面的重复维护。不过，由于仅能确认关闭状态，今日可确认的是该 PR 已结束当前处理流程，而非相关能力已经进入主分支。

### 待合并：补齐子智能体的 MCP 工具访问

**[PR #1430 — fix(tools): make MCP tools available to spawn_agent sub-agents](https://github.com/moltis-org/moltis/pull/1430)**  
作者：`Fourfire-lee`｜状态：**OPEN**

该修复针对主智能体已连接 MCP 服务、预设也允许相关工具，但 `spawn_agent` 子智能体仍收不到 `mcp__<server>__<tool>` 工具的问题。它是今日最明确、直接影响运行行为的修复进展，目前仍需等待评审与合并。

## 3. 社区热点

**目前无法按评论量或反应数确定“最热讨论”。**两条 PR 的评论数均缺失，👍 均为 0；以下仅按技术影响列出关注点。

| 关注点 | 可见诉求与影响 | 热度依据 |
|---|---|---|
| [子智能体 MCP 工具可用性 #1430](https://github.com/moltis-org/moltis/pull/1430) | 用户希望任务委派后，子智能体能按预设权限获得所需工具，避免主、子智能体能力不一致。 | 评论数未知，👍 0 |
| [Moonkit 共享能力重构 #1431](https://github.com/moltis-org/moltis/pull/1431) | 从改动方向看，维护侧关注智能体配置、执行能力及协议复用，以及依赖配置的一致性。 | 评论数未知，👍 0 |

## 4. Bug 与稳定性

### 中等：子智能体无法获得已获准的 MCP 工具

- **问题来源：**[Issue #1427](https://github.com/moltis-org/moltis/issues/1427)，由修复 PR 引用；该 Issue 正文与评论未包含在本次数据中。
- **受影响场景：**主智能体已连接 MCP 服务，预设允许相关工具，但通过 `spawn_agent` 创建的子智能体仍无法使用这些工具。
- **影响判断：**可能阻断依赖 MCP 的委派任务，属于功能可用性问题；现有资料未显示崩溃、数据丢失或权限越界。
- **已知原因：**PR 摘要明确提到工具的“过期快照”（stale snapshot）问题，同时指出有两个因素共同作用，但第二项原因因摘要截断而未知。
- **修复状态：**已有 [fix PR #1430](https://github.com/moltis-org/moltis/pull/1430)，仍处于开放状态。

本窗口没有新增 Issue 更新记录，也没有提供新的崩溃或回归报告；这表示**未观察到新增报告**，不代表项目不存在其他稳定性问题。[Issues 列表](https://github.com/moltis-org/moltis/issues)

## 5. 功能请求与路线图信号

今日没有可确认的新功能请求，现有 PR 主要释放两项方向信号：

| 方向 | 依据 | 对下一版本的判断 |
|---|---|---|
| 提升多智能体工具使用的一致性 | [PR #1430](https://github.com/moltis-org/moltis/pull/1430) 为已有问题提供具体修复。 | 是明确的候选修复项，但未提供里程碑或发布时间，不能确认纳入下一版本。 |
| 加强 Moonkit 与 Moltis 的能力复用 | [PR #1431](https://github.com/moltis-org/moltis/pull/1431) 涉及智能体配置、执行能力及协议共享。 | 可视为工程演进信号；需先核实关闭原因与合并状态，再判断交付情况。 |

## 6. 用户反馈摘要

**本次未提供 Issue 评论，无法提炼真实用户的满意度、原话或反馈频次。**目前只能从 [PR #1430](https://github.com/moltis-org/moltis/pull/1430) 的问题描述识别一项使用痛点：

- **使用场景：**主智能体连接 MCP 后，将需要外部工具的任务委派给子智能体。
- **实际障碍：**即使预设已允许工具，子智能体仍拿不到相应 MCP 工具。
- **体验落差：**工具连接与权限配置看似完成，但任务委派后能力不可用，增加排查成本。

以上属于问题描述所体现的使用障碍，不应视为已验证的广泛用户反馈。

## 7. 待处理积压

**当前数据不足以识别长期未响应的积压。**两条 PR 均创建于 2026-12-29，不宜归为长期滞留项。建议维护者优先跟踪：

| 跟踪项 | 当前状态 | 建议关注 |
|---|---|---|
| [PR #1430](https://github.com/moltis-org/moltis/pull/1430) | 开放，有明确修复目标 | 完成评审，并验证主智能体已连接服务、预设允许工具时，子智能体能否正确获得工具。 |
| [Issue #1427](https://github.com/moltis-org/moltis/issues/1427) | 状态与等待时长未知 | 随修复进展同步验证结果；不能仅凭 PR 中的 “Fixes” 判断问题已关闭。 |
| [PR #1431](https://github.com/moltis-org/moltis/pull/1431) | 已关闭，合并情况未知 | 核实是否合并、被替代或放弃，避免将未落地重构计入交付成果。 |

**健康度结论：**今日可见活动集中在集成维护与具体功能修复，方向明确；但尚无可确认的新版本发布或合并交付。近期最值得关注的是 MCP 子智能体修复的验证与合并进度，以及 Moonkit 重构的最终落地状态。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报｜2026-12-30

> **统计口径**：基于提供的过去 24 小时数据，包含 6 条 Issue 更新、10 条 PR 更新；未进行仓库实时核验。数据中的条目路径均为 `agentscope-ai/QwenPaw`，下文保留该路径，不据此推断项目是否更名。PR 评论数缺失，用户反馈仅依据所提供的 Issue 正文摘要提炼。

## 1. 今日速览

过去 24 小时共更新 **6 条 Issue、10 条 PR**，其中 **9 条 PR 待合并、1 条已关闭**，无新版本发布，项目贡献活动较活跃。工作重点集中在数据备份与恢复、后台通知可靠性、工具执行正确性，以及 Console 性能优化。风险侧，备份恢复异常和后台任务被超时取消值得优先处理；这些问题在当前数据中均未见对应修复 PR。整体呈现“**改进提案活跃、落地效果仍待确认**”的状态：唯一关闭的 [PR #9543](https://github.com/agentscope-ai/QwenPaw/pull/9543) 未提供合并标记，不能计为已交付修复。

## 2. 项目进展

### 已关闭：Telegram 格式修复，是否合并待确认

- **[PR #9543：保留 Markdown 链接标签中的行内代码文本](https://github.com/agentscope-ai/QwenPaw/pull/9543)**  
  针对 Telegram 回复中链接标签显示 NUL 分隔占位符、而非正常标识符的问题，提案调整受保护代码文本的还原顺序，兼顾链接可点击性与实体格式限制。  
  **状态：CLOSED，不等于已合并。** 该 PR 关闭原因、修复是否通过其他变更进入主线，均需进一步确认。

### 待合并：进展主要体现在修复与能力储备

| 方向 | 关键变更 | 当前意义 |
|---|---|---|
| 通道可靠性 | [#9558：解耦 worker 启动与平台连接](https://github.com/agentscope-ai/QwenPaw/pull/9558) | 避免冷启动慢或平台不可用导致本地健康 worker 提前退出；标记为 XXXL，评审与回归范围较大 |
| 执行正确性 | [#9547：报告工具中断并校验批量执行结果](https://github.com/agentscope-ai/QwenPaw/pull/9547) | 防止任务未完成却返回成功、或沿用上一步结果，降低智能体基于错误状态继续行动的风险 |
| Windows 兼容性 | [#9545：修复 Python 子进程挂起](https://github.com/agentscope-ai/QwenPaw/pull/9545) | 处理 `run_code` 子进程继承 stdin 后可能在执行首行前阻塞的问题 |

**推进程度判断**：本日形成了多项有针对性的改进方案，但缺少明确的已合并记录，尚不足以认定这些能力已进入主线或可供用户升级使用。

## 3. 社区热点

按已知评论数排序，讨论集中在以下问题；所有条目点赞数均为 0，PR 评论数不可用，因此不能比较 PR 讨论热度。

| 热点 | 评论数 | 诉求与分析 |
|---|---:|---|
| [#9552：工作区备份失败、模型参数无法恢复](https://github.com/agentscope-ai/QwenPaw/issues/9552) | 4 | 用户期待备份覆盖完整工作环境，而不只是部分文件；多模型配置重建成本突出 |
| [#9549：恢复后无法删除聊天，进一步阻塞备份](https://github.com/agentscope-ai/QwenPaw/issues/9549) | 3 | 恢复后的状态一致性影响后续日常操作，形成“恢复—清理失败—无法再次备份”的阻塞链 |
| [#9553：后台通知唤醒任务在 600 秒被强制取消](https://github.com/agentscope-ai/QwenPaw/issues/9553) | 2 | 长时后台工作需要与正常执行时长相匹配的超时、取消机制 |
| [#9554：失效聊天通知挤占 500 条扫描窗口](https://github.com/agentscope-ai/QwenPaw/issues/9554) | 1 | 通知系统不仅需要重试，还需要避免无效记录使有效调用方长期得不到处理 |

**热点判断**：备份相关两条 Issue 合计 7 条评论，是当前最明显的反馈聚集点；但样本规模较小，不宜外推为全部用户的普遍情况。

## 4. Bug 与稳定性

以下为依据潜在影响给出的**分析优先级**，并非仓库官方严重性分级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | [#9552：备份与恢复不完整](https://github.com/agentscope-ai/QwenPaw/issues/9552)。勾选工作区后备份失败；恢复时模型配置缺失。影响灾备与迁移，但尚不能据此认定发生数据丢失 | 当前数据未见对应 fix PR |
| **高** | [#9549：恢复后聊天清理阻塞后续备份](https://github.com/agentscope-ai/QwenPaw/issues/9549)。报错 `conversation deletion cleanup is pending`，工作区打包中止 | 当前数据未见对应 fix PR；与 #9552 症状相关，根因是否相同待查 |
| **高** | [#9547：工具中断后结果状态不准确](https://github.com/agentscope-ai/QwenPaw/pull/9547)。可能返回 `ok: true` 且零完成，或保留旧的 `last_step_result`，误导智能体后续决策 | 修复 PR 已开，待合并 |
| **中高** | [#9553：后台唤醒执行在 600 秒硬取消](https://github.com/agentscope-ai/QwenPaw/issues/9553)。影响通知触发的长时任务；报告环境为 Windows、2.3.1.post1 | 当前数据未见对应 fix PR |
| **中高** | [#9545：Windows Python 子进程挂起](https://github.com/agentscope-ai/QwenPaw/pull/9545)。可能在执行第一行代码前阻塞 | 修复 PR 已开，关联 #9530 |
| **中** | [#9554：通知扫描窗口遮蔽有效调用方](https://github.com/agentscope-ai/QwenPaw/issues/9554)。失效聊天的待处理记录可能占满最新 500 条窗口；报告基于 2.3.2b1 源码快照 | 当前数据未见对应 fix PR |
| **中** | [#9546：自定义 SystemOne 决策模型配置受阻](https://github.com/agentscope-ai/QwenPaw/pull/9546)。模型列表中可用，但保存决策槽时被拒绝；部分仅提供指定 POST 端点的服务也受表单限制 | 修复 PR 已开，关联 #9535 |
| **低** | [#9544：MCP 卡片高度与操作区不对齐](https://github.com/agentscope-ai/QwenPaw/issues/9544)。影响页面一致性与可读性 | 已有 [fix PR #9548](https://github.com/agentscope-ai/QwenPaw/pull/9548)，待合并 |

另外，[PR #9556](https://github.com/agentscope-ai/QwenPaw/pull/9556) 提出在多智能体记忆目录重叠时默认阻止检索，除非所有涉及的智能体显式允许共享。该提案关系到**智能体间数据隔离**，值得单独进行安全与兼容性评审；现有摘要不足以判断问题影响范围。

## 5. 功能请求与路线图信号

### 近期候选：已有直接实现提案

- **Console 按需加载与渲染优化**  
  [Issue #9550](https://github.com/agentscope-ai/QwenPaw/issues/9550) 希望空聊天不要提前加载语法高亮和 Mermaid；已有直接对应的 [PR #9551](https://github.com/agentscope-ai/QwenPaw/pull/9551)。另有 [PR #9557](https://github.com/agentscope-ai/QwenPaw/pull/9557) 缓存会话时间格式化器并记忆化切换菜单。两项均标记为 S，属于范围相对集中的性能优化，但尚无合并或发布承诺。

- **新增千问套餐与按量付费预设**  
  [PR #9555](https://github.com/agentscope-ai/QwenPaw/pull/9555) 为模型设置提供独立的 OpenAI 兼容地址与模型目录，关联 #8759。方向是减少手动配置步骤、降低接入门槛。

- **多智能体记忆共享显式授权**  
  [PR #9556](https://github.com/agentscope-ai/QwenPaw/pull/9556) 关联 #8881，反映多智能体场景正在强化隔离边界；如果合入，依赖重叠目录共享记忆的部署需要关注配置行为变化。

### 中期信号：通道生命周期重构

[PR #9558](https://github.com/agentscope-ai/QwenPaw/pull/9558) 将准备、插件激活和平台连接分离，显示项目正在处理连接波动下的 worker 生存与重连问题。由于变更规模为 XXXL，不宜仅凭提交时间判断其会进入下一版本。

## 6. 用户反馈摘要

> 未提供评论正文，以下是 Issue 正文体现的痛点，不代表对全部讨论内容的归纳。

- **用户需要的是“恢复后即可继续工作”。** [#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552) 明确指出，重新配置多个模型时，还需逐一查找多模态支持与思考强度等参数，恢复成本不只是重新填写密钥。
- **备份恢复的后续可操作性同样重要。** [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549) 表明恢复后聊天删除、清理和再次备份之间存在状态依赖。
- **个人助手承担的工作可能超过固定超时。** [#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553) 反映后台通知触发的真实任务可能持续十分钟以上，不能简单将执行时间长视作异常。
- **用户也在关注空载性能和界面细节。** [#9550](https://github.com/agentscope-ai/QwenPaw/issues/9550) 与 [#9544](https://github.com/agentscope-ai/QwenPaw/issues/9544) 分别涉及不必要的前端加载和 MCP 页面布局。

当前资料未包含明确的正向评价或满意度统计，不能据此判断整体用户满意度下降或上升。

## 7. 待处理积压与维护建议

**本批条目均创建于 12 月 29—30 日，且未提供维护者响应时间，因此无法识别“长期未响应”积压。** 现阶段更适合列为优先跟踪队列：

1. **优先梳理备份恢复问题的关联性。** 联合排查 [#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552) 与 [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549)，区分工作区打包失败、删除清理未完成、模型配置恢复缺失三个环节，避免过早归为同一根因。
2. **为两类通知异常补齐修复闭环。** [#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553) 与 [#9554](https://github.com/agentscope-ai/QwenPaw/issues/9554) 分别涉及执行超时和扫描公平性，当前都缺少可见 fix PR。
3. **优先评审影响执行可信度与隔离边界的变更。** 重点关注 [#9547](https://github.com/agentscope-ai/QwenPaw/pull/9547) 的中断状态语义，以及 [#9556](https://github.com/agentscope-ai/QwenPaw/pull/9556) 的共享记忆授权行为。
4. **为大规模通道重构明确回归范围。** [#9558](https://github.com/agentscope-ai/QwenPaw/pull/9558) 应重点验证慢启动、平台离线、重连与正常退出路径。
5. **明确关闭 PR 的最终去向。** 为 [#9543](https://github.com/agentscope-ai/QwenPaw/pull/9543) 补充合并、替代或放弃说明，避免用户将“关闭”误解为“已修复”。

**健康度结论**：项目贡献入口活跃，样本中有 3 条 PR 标记为首次贡献，且部分界面问题已出现对应修复提案；但数据可靠性和后台执行可靠性仍是主要风险。下一阶段最有价值的进展，不是继续增加 PR 数量，而是推动关键修复完成评审、回归验证并形成可确认的发布闭环。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-30**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> **统计口径**：基于所提供的过去 24 小时数据；Issue 更新 7 条、PR 更新 28 条，其中提供了 20 条 PR 的详情。所有条目均处于 Open 状态，未记录合并、关闭或新版本发布。PR 评论数为 `undefined`，因此无法据此进行讨论热度排名。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **7 条 Issue、28 条 PR 更新**，贡献活动较活跃，工作集中在安全边界、工具调用可靠性、模型适配及记忆检索能力上。统计窗口内没有 PR 合并或关闭，因此今天的主要进展是**修复与功能方案进入待审队列，而非已交付能力增加**。最值得关注的是 Shell 白名单检查、人机确认执行顺序，以及依赖安全扫描告警，相关风险均尚无已合并修复的证据。与此同时，OpenAI 兼容网关、通用 DocumentRag 和服务安装环境变量传递等提案，显示项目正拓展集成与部署能力。整体上，**贡献端活跃，但安全修复审查与发布验证需要优先关注**。  
相关：[安全修复 #13849](https://github.com/zeroclaw-labs/zeroclaw/pull/13849) · [执行顺序修复 #13854](https://github.com/zeroclaw-labs/zeroclaw/pull/13854) · [网关提案 #13845](https://github.com/zeroclaw-labs/zeroclaw/pull/13845)

## 2. 项目进展

### 合并与交付状态

**今日合并/关闭 PR 为 0，无法确认任何改动已进入主分支。** 下列内容均为待合并提案，应与“已修复”“已上线”区分。

| 方向 | 待审进展 | 意义与当前限制 |
|---|---|---|
| 安全策略 | [#13849](https://github.com/zeroclaw-labs/zeroclaw/pull/13849) 按实际执行行为检查白名单工具参数 | 对应高优先级安全报告；标题含 `!`，提示需要重点审查兼容性及迁移说明 |
| 人机协作 | [#13854](https://github.com/zeroclaw-labs/zeroclaw/pull/13854) 在 `ask_user` 处停止本轮后续工具执行 | 避免用户回答尚未被模型处理，后续动作就已执行；也覆盖等待响应的人工升级调用 |
| 记忆与 RAG | [#13851](https://github.com/zeroclaw-labs/zeroclaw/pull/13851) 以 DocumentRag 替代硬件专用 HardwareRag | 提议复用 FTS5、向量与重排后端，向通用文档检索扩展 |
| 接口集成 | [#13845](https://github.com/zeroclaw-labs/zeroclaw/pull/13845) 增加 OpenAI 兼容 `/v1/chat/completions` | 支持流式和非流式调用，默认关闭；有望降低现有客户端接入成本 |
| 发布工程 | [#13836](https://github.com/zeroclaw-labs/zeroclaw/pull/13836) 精简配置反序列化路径 | 作者报告可减少约 7.9 MB 发布二进制体积，针对超出 80 MiB 发布检查上限的问题 |

**推进程度判断**：安全、可靠性与扩展能力均出现了具体实现方案，但尚未转化为可确认的主分支成果；不能据此认定下一版本已经具备上述能力。

## 3. 社区热点

### 可量化的讨论热点有限

- **[Sessions 刷新问题 #13830](https://github.com/zeroclaw-labs/zeroclaw/issues/13830)**：在所给 Issue 中唯一有评论的条目，**1 条评论、0 个赞**。用户希望通过频道、CLI 和网页发起的交互，都能及时反映在 Dashboard 会话列表中，体现出多入口使用下对状态一致性的需求。
- 其余 6 条 Issue 均为 **0 评论、0 个赞**；PR 评论数缺失，无法判断哪个 PR 讨论最热。**不能将高风险或改动规模直接等同于社区热度。**

### 按影响值得关注的议题

- **代理执行边界**：[Shell 参数检查 #13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) 与 [人工确认顺序 #13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847) 均已有对应修复 PR，表明执行权限及用户确认语义是当前重要问题。
- **数据流向透明度**：[记忆检索描述 #13843](https://github.com/zeroclaw-labs/zeroclaw/issues/13843) 关注 embedding/hybrid 模式可能将查询发送给外部嵌入提供商，诉求不仅是检索效果，也包括模型能否获得充分的数据外发提示。
- **企业参与入口**：[企业 CLA 请求 #13855](https://github.com/zeroclaw-labs/zeroclaw/issues/13855) 显示 Wagent, LLC 希望贡献 AI API 模型提供商；明确签署流程及私密资料提交渠道，有助于推进后续贡献。

## 4. Bug 与稳定性

以下按风险及潜在影响排列；除明确标注外，优先级为本日报的分析判断。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **最高：安全边界** | [#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848)：报告称 Shell 参数检查遗漏等价形式，使允许的工具能够执行白名单本应拒绝的命令。报告者标为 **S0**，标签为 **P1** | 已有开放 PR [#13849](https://github.com/zeroclaw-labs/zeroclaw/pull/13849)，未合并 |
| **高：用户确认失效风险** | [#13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847)：同一模型回复包含 `ask_user` 和后续已获准动作时，用户即使回答“No”，动作也可能已执行 | 已有开放 PR [#13854](https://github.com/zeroclaw-labs/zeroclaw/pull/13854)，未合并 |
| **高：依赖安全告警待核查** | [#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832)：自动扫描报告 `RUSTSEC-2026-0724`，标签为 `risk:high`；摘要显示不同扫描范围的结果存在差异 | 所给 PR 详情中未见对应修复；不能仅凭摘要判断生产环境可利用性 |
| **较高：发布检查阻塞** | [#13836](https://github.com/zeroclaw-labs/zeroclaw/pull/13836)：作者报告特定构建产物为 89,000,064 字节，超过 80 MiB 上限，可能阻止该构建发布 | 已有开放优化 PR；体积收益仍需 CI 验证 |
| **中：工具参数解析可靠性** | XML 与 MiniMax 参数中的文本若包含 JSON，可能被错误提取或改变原始内容 | 已有开放 PR [#13858](https://github.com/zeroclaw-labs/zeroclaw/pull/13858)、[#13850](https://github.com/zeroclaw-labs/zeroclaw/pull/13850) |
| **中：失败状态可见性** | Dashboard 断线可能错过最终错误，恢复历史后只看到用户输入，且工具可能已经执行 | 已有开放 PR [#13842](https://github.com/zeroclaw-labs/zeroclaw/pull/13842) |
| **中：隐私提示不足** | [#13843](https://github.com/zeroclaw-labs/zeroclaw/issues/13843)：工具描述未说明 embedding/hybrid 检索可能外发查询；这是披露不足，不等于已证实发生未授权泄露 | 已有开放 PR [#13852](https://github.com/zeroclaw-labs/zeroclaw/pull/13852) |
| **低：界面状态刷新** | [#13830](https://github.com/zeroclaw-labs/zeroclaw/issues/13830)：频道或 CLI 交互结束后，Sessions 列表不会自动刷新；报告标为 **S3** | 所给 PR 详情中未见直接对应修复 |

其他兼容性修复也值得跟踪：HTTP 响应字符集解码 [#13839](https://github.com/zeroclaw-labs/zeroclaw/pull/13839)、Discord 回复提及识别 [#13841](https://github.com/zeroclaw-labs/zeroclaw/pull/13841)、OpenAI 输出上限参数 [#13835](https://github.com/zeroclaw-labs/zeroclaw/pull/13835)，以及 OpenRouter 用量字段保留 [#13840](https://github.com/zeroclaw-labs/zeroclaw/pull/13840)。以上均未合并。

## 5. 功能请求与路线图信号

| 需求或方向 | 当前证据 | 后续版本信号 |
|---|---|---|
| **自定义网页请求身份** | Issue [#13844](https://github.com/zeroclaw-labs/zeroclaw/issues/13844) 已有 PR [#13846](https://github.com/zeroclaw-labs/zeroclaw/pull/13846)，增加 `web_fetch.user_agent`，未配置时保留默认值 | 需求与实现直接对应，是明确候选；无合并或排期承诺 |
| **通用文档 RAG** | PR [#13851](https://github.com/zeroclaw-labs/zeroclaw/pull/13851) 将专用检索拓展为基于记忆后端的通用流水线 | 属于较明显的能力扩展，需关注替换既有实现的兼容性 |
| **标准客户端接入** | PR [#13845](https://github.com/zeroclaw-labs/zeroclaw/pull/13845) 提供 OpenAI 兼容入口 | 显示从内置交互向外部客户端集成延伸 |
| **服务部署便利性** | PR [#13853](https://github.com/zeroclaw-labs/zeroclaw/pull/13853) 提议 `service install --pass-env` | 面向需要将指定环境变量传入服务的部署场景 |
| **搜索意图表达** | PR [#13856](https://github.com/zeroclaw-labs/zeroclaw/pull/13856) 为 Keenable 增加可选 `objective` | 属于特定搜索提供商能力增强，而非通用搜索接口全面改造 |
| **模型生态与本地体验** | 新提供商 [#13838](https://github.com/zeroclaw-labs/zeroclaw/pull/13838)、本地提供商默认 600 秒超时 [#13834](https://github.com/zeroclaw-labs/zeroclaw/pull/13834)、模型独立输出预算文档 [#13857](https://github.com/zeroclaw-labs/zeroclaw/pull/13857) | 持续降低模型接入与配置摩擦；企业贡献意向见 [#13855](https://github.com/zeroclaw-labs/zeroclaw/issues/13855) |

## 6. 用户反馈摘要

**数据限制：未提供评论正文，不能从评论中提炼真实观点或满意度。** 以下仅归纳 Issue 作者描述的使用痛点，不代表社区共识。

- **多入口操作缺乏统一反馈**：通过频道或 CLI 完成交互后，网页会话列表仍可能停留在旧状态，降低 Dashboard 作为统一观察入口的可信度。来源：[ #13830](https://github.com/zeroclaw-labs/zeroclaw/issues/13830)。
- **“询问用户”应当是真正的执行暂停点**：用户明确拒绝之前或之后，后续动作不应抢先发生。该问题影响对助手可控性的信任。来源：[ #13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847)。
- **检索模式需要说明数据去向**：即使默认使用 BM25，显式选择 embedding/hybrid 仍可能触发外部请求，工具描述需要清楚披露这一差异。来源：[ #13843](https://github.com/zeroclaw-labs/zeroclaw/issues/13843)。
- **运维者需要配置空间，企业贡献者需要明确流程**：分别体现在 User-Agent 可配置请求与企业 CLA 请求中。来源：[ #13844](https://github.com/zeroclaw-labs/zeroclaw/issues/13844)、[ #13855](https://github.com/zeroclaw-labs/zeroclaw/issues/13855)。

当前数据中没有足够证据总结正向满意度，也不应将低评论量解读为用户满意或问题不重要。

## 7. 待处理积压与维护提醒

**本批条目均创建于 12 月 29—30 日，无法识别“长期未响应”积压。** 28 条 PR 更新也不等于项目全部待合并 PR 数量。建议将以下事项作为近期跟踪队列：

1. **优先完成安全与确认机制修复审查**：验证 [#13849](https://github.com/zeroclaw-labs/zeroclaw/pull/13849) 的兼容性影响，以及 [#13854](https://github.com/zeroclaw-labs/zeroclaw/pull/13854) 对工具批次中止和用户拒绝场景的覆盖。
2. **明确依赖告警处置结论**：为 [#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832) 补充受影响依赖、运行时相关性及修复或豁免依据。
3. **验证发布体积问题是否解除**：关注 [#13836](https://github.com/zeroclaw-labs/zeroclaw/pull/13836) 的 CI 结果，避免功能修复完成后仍受发布检查阻挡。
4. **分派尚未看到直接修复的界面问题**：为 [#13830](https://github.com/zeroclaw-labs/zeroclaw/issues/13830) 明确负责人或关联实现。
5. **及时回应企业贡献流程请求**：为 [#13855](https://github.com/zeroclaw-labs/zeroclaw/issues/13855) 提供 CLA 与私密信息提交渠道，减少潜在贡献的流程等待。

**健康度结论**：当前呈现“贡献活跃、修复提案响应较快，但交付尚待验证”的状态。下一观察窗口最关键的指标，是高风险修复能否通过审查、依赖告警能否明确处置，以及发布检查能否恢复，而不是 PR 数量是否继续增长。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*