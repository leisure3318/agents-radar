# OpenClaw 生态日报 2026-12-04

> Issues: 63 | PRs: 76 | 覆盖项目: 13 个 | 生成时间: 2026-12-04 11:39 UTC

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
**日期：2026-12-04｜项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> **数据口径**：过去 24 小时共 63 条 Issue 更新、76 条 PR 更新；下文基于展示的 50 条 Issue 和 30 条 PR 分析。PR 数据仅区分 OPEN/CLOSED，无法确认 CLOSED 是否已合并；未提供评论正文，PR 评论数为 `undefined`，因此不推断评论观点或 PR 讨论热度。

## 1. 今日速览

过去 24 小时项目共有 **139 条 Issue/PR 更新**，其中 Issue 新开或活跃 41 条、关闭 22 条，PR 待合并 46 条、已合并或关闭 30 条，开发与问题处理活跃度较高。今日工作重心是**升级可靠性、代理权限边界、跨会话消息交付及客户端稳定性**，而非大规模新增功能，代表性进展包括[升级隔离修复 #212089](https://github.com/openclaw/openclaw/pull/212089)和[Slack 会话路由修复 #212195](https://github.com/openclaw/openclaw/pull/212195)。风险端仍有标记 P0 的[Windows 升级失败 #212052](https://github.com/openclaw/openclaw/issues/212052)，以及涉及安全插件、消息丢失和 macOS 内存增长的多个 P1 问题。今日无新版本发布，整体呈现“**修复活动密集，但关键稳定性与安全问题尚待验证收敛**”的状态。

## 2. 项目进展

### 今日重要关闭 PR
**以下只能确认 PR 已关闭，不能据此认定修复已合入或已发布。**

| 方向 | 重要 PR | 推进意义 |
|---|---|---|
| 升级隔离 | [#212089：避免另一 Gateway 触发更新回滚](https://github.com/openclaw/openclaw/pull/212089) | 针对同一 release launcher 下多个实例共享试运行记录的问题；关联 [Issue #212006](https://github.com/openclaw/openclaw/issues/212006)也已关闭。 |
| 命令审批安全 | [#212163：Bash 审批与实际执行保持一致](https://github.com/openclaw/openclaw/pull/212163) | 处理受限命令审批对 Bash 参数解析不一致的问题，标记 P1 和安全边界变更。 |
| 子代理策略 | [#212202：Codex V2 spawn 应用 hook 策略](https://github.com/openclaw/openclaw/pull/212202) | 旨在让 V2 多代理工具遵守 `before_tool_call` 阻止、审批和可信工具策略。 |
| 沙箱可用性 | [#212167：允许 workspace-only 会话读取自身持久命令日志](https://github.com/openclaw/openclaw/pull/212167) | 缓解“可以执行后台任务，却无法读取完整输出”的诊断障碍；关联 [#212149](https://github.com/openclaw/openclaw/issues/212149)已关闭。 |
| 子代理清理 | [#212087：清理已移除 agent 的遗留运行记录](https://github.com/openclaw/openclaw/pull/212087) | 针对 sweep 持续收到 `Unknown agent id` 的问题；关联 [#211831](https://github.com/openclaw/openclaw/issues/211831)已关闭。 |

**进展判断**：当天的实质推进集中在“执行、审批、清理和升级是否符合预期”这些基础能力，而非新增工具数量。由于缺少合并结果、测试结果及版本交付信息，不能量化为已上线的稳定性提升。

### 值得跟进的开放 PR

- **弱网连接容错**：[PR #212224](https://github.com/openclaw/openclaw/pull/212224)调整 Control UI 对短暂网络停顿的处理，回应高延迟网络频繁重连问题；尚不能视为 iOS 与 Gateway 全链路问题均已解决。
- **消息交付可见性**：[PR #212194](https://github.com/openclaw/openclaw/pull/212194)拟在 Automations 列表展示投递失败，区分“任务执行成功”和“用户收到结果”。
- **定时任务正确性**：[PR #212190](https://github.com/openclaw/openclaw/pull/212190)防止一次性 watcher 在执行中修改轮询间隔后重复运行。
- **系统服务升级体验**：[PR #212212](https://github.com/openclaw/openclaw/pull/212212)拟阻止服务账号发起注定因全局包权限不足而失败的自动升级。

## 3. 社区热点

展示的 Issue 中，最高评论数为 **4 条**，点赞均为 **0**；属于相对热点，不宜解读为广泛社区共识。

### Android 通知转发成为最集中的讨论主题

四个相关问题各有 4 条评论，覆盖默认行为、路由配置和内容信任边界：

- [#211953：开启转发默认覆盖所有应用](https://github.com/openclaw/openclaw/issues/211953)——空 Blocklist 的实际行为与“selected alerts”文案不符，反映用户对隐私默认值和知情开启的需求。
- [#211982：通知标题和正文缺少外部内容边界](https://github.com/openclaw/openclaw/issues/211982)——第三方通知文本进入 agent 时未明确隔离来源，涉及潜在提示注入风险，等待安全审查。
- [#211929：缺失 Route Session Key 配置项](https://github.com/openclaw/openclaw/issues/211929)——文档描述的定向路由无法在当前 Android UI 中设置。
- [#211954：文档缺少默认目标会话及第三方内容警告](https://github.com/openclaw/openclaw/issues/211954)——已关闭，但不能仅凭关闭状态认定相关行为风险均已消除。

**背后诉求**：通知接入不仅要“能转发”，还必须清楚回答“转发哪些应用、发给谁、agent 如何信任这些内容”。

### 升级与回滚仍是主要使用摩擦

- [#211859：树莓派 5 升级后仍正常服务，却在 20 分钟后回滚](https://github.com/openclaw/openclaw/issues/211859)，3 条评论，P1。
- [#212040：package-doctor 更新失败](https://github.com/openclaw/openclaw/issues/212040)，3 条评论，待补充信息。
- [#212169：升级问题与恢复机制反馈](https://github.com/openclaw/openclaw/issues/212169)，3 条评论，待维护者审查。

这些报告说明用户需要的不只是自动恢复机制，还包括**可解释的失败原因、准确的试运行判定以及多实例环境下的隔离保证**。

## 4. Bug 与稳定性

按仓库优先级排列；优先级标签不等于问题已经完成复现或安全定级。“未见 PR”仅指本次展示数据未提供明确对应关系。

| 优先级 | 问题及影响 | Fix PR 状态 |
|---|---|---|
| **P0** | [#212052：Windows 升级失败](https://github.com/openclaw/openclaw/issues/212052)，标记 `ux-release-blocker`，仍需信息 | 未见明确对应 PR |
| **P1／安全** | [#212214：guard 插件热替换后 `before_tool_call` 静默停止分发](https://github.com/openclaw/openclaw/issues/212214)，报告称会 fail-open 且无日志 | 未见明确对应 PR；待安全审查 |
| **P1／客户端** | [#212156：macOS Dashboard 冻结](https://github.com/openclaw/openclaw/issues/212156)，报告 WebContent 占用单核约 100%、内存增至 19 GB | 未见明确对应 PR；标记修复方向清晰 |
| **P1／消息丢失** | [#212153：跨 agent 消息触发后台任务后，完成回复无人收到](https://github.com/openclaw/openclaw/issues/212153) | 未见明确对应 PR |
| **P1／多代理** | [#212142：浏览器 Talk 委派回合无法 `sessions_spawn`](https://github.com/openclaw/openclaw/issues/212142)，同会话文本回合可成功 | 未见明确对应 PR；标记源码复现 |
| **P1／升级** | [#211859：树莓派正常服务仍自动回滚](https://github.com/openclaw/openclaw/issues/211859) | 未见明确对应 PR |
| **P2／安全** | [#211982：Android 通知缺少外部内容边界](https://github.com/openclaw/openclaw/issues/211982) | 标签显示有关联开放 PR，但未展示编号 |
| **P2／消息与会话** | [#212198：Slack compact progress 下的回复进入新会话，原线程父消息随后被删除](https://github.com/openclaw/openclaw/issues/212198) | [#212195](https://github.com/openclaw/openclaw/pull/212195) 开放，已有充分证明标签 |
| **P2／升级** | [#212158：多安装环境错误识别状态目录归属而拒绝更新](https://github.com/openclaw/openclaw/issues/212158) | [#212160](https://github.com/openclaw/openclaw/pull/212160) 开放，仍需证明 |
| **P2／配置状态** | [#212208：固定 SHA 更新被拒绝后仍改变保存的发布通道](https://github.com/openclaw/openclaw/issues/212208) | [#212222](https://github.com/openclaw/openclaw/pull/212222) 开放 |
| **P2／连接稳定性** | [#212210：高延迟链路被当作断线，触发昂贵重连](https://github.com/openclaw/openclaw/issues/212210) | [#212224](https://github.com/openclaw/openclaw/pull/212224) 开放，主要针对 Control UI |
| **P2／健康检查** | [#212207：维护定时器停止执行时 `/readyz` 仍返回 ready](https://github.com/openclaw/openclaw/issues/212207) | 未见明确对应 PR；待补充信息 |

**风险判断**：应优先核实安全插件 fail-open 和 P0 升级报告；消息丢失问题虽不一定导致进程崩溃，却直接影响个人助手与多代理工作流的可信度。

## 5. 功能请求与路线图信号

### 最明显信号：从“工具可用”转向“能力可治理”

同一贡献者集中提出多个 Gateway 级开关，不能据此推断广泛共识，但需求方向一致：

- 独立关闭[桌面控制 #212209](https://github.com/openclaw/openclaw/issues/212209)、[节点子系统 #212203](https://github.com/openclaw/openclaw/issues/212203)和[GitHub 集成 #212201](https://github.com/openclaw/openclaw/issues/212201)。
- 独立关闭[预览门户 #212216](https://github.com/openclaw/openclaw/issues/212216)及[agent presence 查询 #212217](https://github.com/openclaw/openclaw/issues/212217)。
- 功能被禁用时，从工具列表中移除对应的[theme／terminal 工具 #212215](https://github.com/openclaw/openclaw/issues/212215)。

这些请求多数仍待产品决策，没有展示对应实现 PR。相关的[PR #212197](https://github.com/openclaw/openclaw/pull/212197)正在修正“工具出现在列表中”不等于“本回合有权调用”的权限推断，但**并不等于上述开关已被实现**。

### 可观测性需求进一步细化

- [#212175：插件复用 Gateway 的 OpenTelemetry 管线](https://github.com/openclaw/openclaw/issues/212175)，希望插件工作作为当前运行的子 span，而非另建 exporter。
- [#212136：隐私保护的定向上下文诊断](https://github.com/openclaw/openclaw/issues/212136)，希望在限定 agent 身份范围内排查上下文预算与压缩问题。

**下一版本观察**：已有开放实现、且具备证明或待维护者审查标签的 [Slack 路由 #212195](https://github.com/openclaw/openclaw/pull/212195)、[投递失败展示 #212194](https://github.com/openclaw/openclaw/pull/212194)和[watcher 去重 #212190](https://github.com/openclaw/openclaw/pull/212190)，相较纯功能请求更接近交付；目前没有证据确认任何一项进入下一版本。

## 6. 用户反馈摘要

> 以下从 Issue 描述提炼，并非对未提供的评论正文进行转述。

- **长期驻留客户端需要可持续稳定运行**：macOS 用户报告数小时后窗口冻结和内存膨胀，说明短时功能测试不足以覆盖桌面助手的常驻场景。[#212156](https://github.com/openclaw/openclaw/issues/212156)
- **移动和远程访问并非总在低延迟网络中**：公共 Wi-Fi、Tailscale relay 等环境下，过早断线会导致重新加载状态和交互中断。[#212210](https://github.com/openclaw/openclaw/issues/212210)
- **“任务完成”不等于“用户收到回复”**：跨 agent 后台任务丢失回复，以及自动化缺少投递失败展示，均指向端到端交付保障不足。[#212153](https://github.com/openclaw/openclaw/issues/212153) · [PR #212194](https://github.com/openclaw/openclaw/pull/212194)
- **失败应尽早且明确地发生**：有用户报告 updater 在约 8 分钟准备后才以 `database-migration-owner-live` 拒绝继续，造成等待和无效安装工作。[#212159](https://github.com/openclaw/openclaw/issues/212159)
- **诊断权限需要兼顾安全与可用性**：workspace-only 会话无法读取自己启动任务的完整日志，体现过窄访问规则对排障的阻碍；相关 Issue 与 PR 均已关闭。[#212149](https://github.com/openclaw/openclaw/issues/212149) · [PR #212167](https://github.com/openclaw/openclaw/pull/212167)

数据中没有明确的满意度评价，不宜用 Issue 关闭数量代替用户满意度。

## 7. 待处理积压与维护建议

**当前无法识别“长期未响应”积压**：展示条目几乎均创建于 12 月 4 日，较早的 [#211831](https://github.com/openclaw/openclaw/issues/211831)创建于 12 月 3 日且已关闭；缺少长期开放时长及维护者最后响应时间。

建议优先关注以下**短期高风险待办**：

1. **补齐高优先级升级报告的复现材料**：优先处理 P0 [#212052](https://github.com/openclaw/openclaw/issues/212052)，区分环境配置、升级请求路径与实际发布阻塞，避免长期停留在 `needs-info`。
2. **推进安全问题验证**：核实插件热替换 fail-open [#212214](https://github.com/openclaw/openclaw/issues/212214)；对权限语义变更 [PR #212197](https://github.com/openclaw/openclaw/pull/212197)补齐安全边界测试。
3. **补齐修复证明**：多安装更新拒绝 [PR #212160](https://github.com/openclaw/openclaw/pull/212160)，以及 NFS/EFS 的 [SQLite inode 兼容 #212085](https://github.com/openclaw/openclaw/pull/212085)、[迁移备份清理 #212086](https://github.com/openclaw/openclaw/pull/212086)仍带 `needs proof` 标签。
4. **明确关闭结果与可用版本**：对安全敏感的 [PR #212163](https://github.com/openclaw/openclaw/pull/212163)、[#212202](https://github.com/openclaw/openclaw/pull/212202)标明是否合并、是否被替代及首次包含修复的版本，避免用户将 CLOSED 误认为已获得修复。

**总体结论**：OpenClaw 今日贡献活动旺盛，修复方向紧贴真实部署场景；项目健康度的下一关键指标不是更多关闭数量，而是高优先级问题完成验证、安全修复明确交付，以及消息与升级链路获得可重复的回归保障。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-04｜覆盖 13 个项目**

> **口径说明**：以下基于所给单日快照，不代表仓库全量数据或长期趋势。Issue/PR 数为过去 24 小时发生更新的条目数，不等于新增数；`CLOSED` 不等于已合并或已发布。健康度评估侧重当前工程信号与风险，不作项目综合排名。

## 1. 生态全景

本次样本共记录 **125 条 Issue 更新、212 条 PR 更新，合计 337 条**，活动主要集中于 OpenClaw、Hermes Agent 和 ZeroClaw，三者占总更新量约 **86%**。生态的共同重心正在从“增加工具与模型”转向“让长任务可控、消息可靠交付、历史安全迁移、权限持续有效”。桌面、移动、远程网关与消息渠道之间的状态一致性，已成为个人助手产品化的主要工程挑战。供给侧仍在扩张，MiniMax-M4 同时出现在 NanoBot 与 PicoClaw 的适配工作中，但多数改动尚缺少明确的合并、验证与发布闭环。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当日健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 63 | 76 | 无新发布 | **高活跃、风险待收敛**：升级、权限与消息链路修复密集；仍有 P0 升级和 P1 安全报告 |
| **Hermes Agent** | 50 | 50 | 1 个 Canary，基于 v0.23.6 | **高活跃、回归压力明显**：Desktop、多网关、持久化有修复候选；启动及运行中控制问题待处理 |
| **ZeroClaw** | 1 | 50 | 无新发布 | **高代码活跃、集成待验证**：45 条活跃 PR 仍开放，集中改造消息与工具语义 |
| **NanoBot** | 4 | 16 | 无新发布 | **迭代集中、可靠性补强**：进程控制与 WebUI 持续优化；16 条 PR 中 15 条来自同一贡献者 |
| **LobsterAI** | 1 | 12 | 2026.12.3 发布记录 | **功能推进与迁移加固并行**：远控、云同步与 DSH 修复密集，部分改动有实机验证 |
| **CoPaw** | 4 | 6 | 无新发布 | **升级质量承压**：历史存储膨胀、移动端旧会话加载失败，已有部分修复方案 |
| **NanoClaw** | 2 | 1 | 无新发布 | **低量活跃、高影响风险待分诊**：容器内存增长可能冻结宿主机，未见明确 fix PR |
| **PicoClaw** | 0 | 1 | 无新发布 | **单点适配推进**：MiniMax-M4 PR 待审，无法判断长期健康度 |
| NullClaw | 0 | 0 | 无活动记录 | 单日无活动，不足以判断维护状态 |
| IronClaw | 0 | 0 | 无活动记录 | 同上 |
| TinyClaw | 0 | 0 | 无活动记录 | 同上 |
| Moltis | 0 | 0 | 无活动记录 | 同上 |
| ZeptoClaw | 0 | 0 | 无活动记录 | 同上 |
| **合计** | **125** | **212** | **2 个项目有发布记录** | 更新量不等同于交付量或稳定性 |

**读表要点：**OpenClaw 的问题反馈与代码活动均较多；ZeroClaw 则明显偏向代码侧集中改造。二者反映不同的工程活动结构，不能直接据此比较用户规模或质量。

## 3. OpenClaw 在生态中的定位

### 优势：覆盖链路广，治理需求具体

- **当日活动规模领先。**139 条更新占样本总量约 **41%**，高于 Hermes Agent 的 100 条和 ZeroClaw 的 51 条，反馈覆盖 Windows、macOS、Android、树莓派、Slack 及多实例环境。
- **权限治理已深入实际执行路径。**Bash 审批一致性、子代理 hook 策略、工具可见性与调用权限分离，说明关注点不只是“有哪些工具”，而是“工具何时、由谁、在什么边界内执行”。
- **运维与可观测性需求较细。**升级隔离、回滚判定、OpenTelemetry 子 span、定向上下文诊断，体现出复杂部署对可解释性的要求。

### 技术路线差异

| 对比对象 | OpenClaw 的相对侧重 | 对方当日体现的侧重 |
|---|---|---|
| Hermes Agent | Gateway、插件策略、审批与多渠道交付 | Desktop、多网关交互、长任务持久化与压缩续接 |
| ZeroClaw | 部署与运行边界的端到端治理 | 消息结构、工具 ID、失败状态、附件等底层语义统一 |
| NanoBot | 跨子系统能力开关与复杂运行场景 | WebUI、CLI、进程管理与本地多实例体验 |
| LobsterAI | 当日仍围绕 Gateway、插件与会话链路加固 | 从 OpenClaw 向 DSH 迁移后的远控、同步与会话一致性 |

### 边界与短板

**能力覆盖广也意味着故障面广。**安全插件热替换 fail-open、跨 agent 结果丢失、升级失败等报告，直接涉及信任基础，优先级应高于新增功能。

社区规模方面，只能确认 OpenClaw **当日可见活动最大、场景较多样**；缺少活跃用户数、独立贡献者数和长期响应指标，不能据此认定它拥有最大的社区。部分能力开关请求集中来自同一贡献者，也不应当作广泛共识。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求与共同问题 |
|---|---|---|
| **端到端消息与结果交付** | OpenClaw、Hermes、LobsterAI、ZeroClaw | 后台任务结果丢失、重复提交、队列卡住、跨线程干扰、工具调用前说明缺失；“执行完成”不等于“交互完成” |
| **长任务控制与故障恢复** | NanoBot、Hermes、LobsterAI、OpenClaw | 工具错误后重复重试、Stop/纠正失效、中断后无法续接、watcher 重复运行；需要可靠取消、幂等与终止机制 |
| **会话历史与上下文保真** | CoPaw、Hermes、LobsterAI、ZeroClaw | 迁移存储膨胀、压缩后子代理工作丢失、旧历史重新进入请求、工具失败标记丢失 |
| **安全与资源边界** | OpenClaw、Hermes、NanoClaw | 插件失效时是否放行、不可信内容边界能否跨压缩保留、容器资源是否影响宿主机 |
| **多端、多实例一致性** | OpenClaw、Hermes、NanoBot、LobsterAI、CoPaw | 会话路由、远端已读状态、按 home 隔离进程、云同步冲突、移动端旧会话兼容 |
| **模型接入的语义正确性** | NanoBot、PicoClaw、ZeroClaw、Hermes | MiniMax-M4 目录与推理参数、工具结果失败状态、模型容量元数据；接入不能止于模型名称可选 |
| **诊断与审计** | OpenClaw、Hermes、LobsterAI | 统一 tracing、操作者归因、失败原因透传、运行证据与遥测恢复 |

其中，**消息身份、任务状态和历史语义**正在形成一组共同基础设施需求：它们同时决定交付是否可靠、重试是否安全、压缩是否可用、审计是否可信。

## 5. 差异化定位分析

以下是从当日工作推导的侧重，不等同于项目完整定位或官方目标用户声明。

| 项目 | 功能侧重 | 更相关的用户场景 | 可见架构特征 |
|---|---|---|---|
| **OpenClaw** | 广覆盖助手能力与权限治理 | 多渠道、多 agent、长期自托管部署 | Gateway、插件 hook、子代理、审批与沙箱 |
| **Hermes Agent** | 桌面工作流与长任务执行 | 多设备、多网关、多会话用户 | Desktop、Profile/网关、持久化与上下文压缩 |
| **ZeroClaw** | 跨 Provider 的执行语义一致性 | 需要多模型兼容与底层集成的开发者 | 结构化消息、显式附件、协议边界转换 |
| **NanoBot** | WebUI/CLI 可用性与本地管理 | 终端用户、SSH 运维、多 home 使用者 | 网关进程控制、按 home 实例隔离 |
| **LobsterAI** | 桌面—手机连续使用 | 手机远控、云同步、文件与图片交付 | DSH runtime、会话服务与远控同步链路 |
| **CoPaw** | 历史资产与持续会话管理 | 有较多存量历史、跨端访问需求的用户 | 会话数据库、revision 父链与增量存储候选方案 |
| **NanoClaw** | 容器化任务运行与 provider 扩展 | 运行 OpenCode 等任务容器的部署者 | 容器生命周期、共享服务进程、镜像维护 |
| **PicoClaw** | 当前为直连模型适配 | 使用 MiniMax 直连 provider 的用户 | 本次仅能确认 provider 与启动器适配工作 |

NullClaw、IronClaw、TinyClaw、Moltis、ZeptoClaw 当日无活动，**无法用本次数据补充其功能或架构定位**。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活动层：OpenClaw、Hermes Agent、ZeroClaw。**分别有 139、100、51 条更新。但 OpenClaw 和 Hermes 的 Issue 反馈较多，ZeroClaw 更偏 PR 驱动，不宜视作同一种社区热度。
- **持续迭代层：NanoBot、LobsterAI、CoPaw。**分别有 20、13、10 条更新，工作集中在明确的产品与质量问题上。
- **单点推进层：NanoClaw、PicoClaw。**活动量低，但 NanoClaw 的宿主机冻结报告具有较高潜在影响。
- **当日静默层：其余五个项目。**不能据此推断维护停滞。

### 快速迭代与质量巩固并非互斥

| 当前工程状态 | 项目 | 判断依据 |
|---|---|---|
| **快速迭代并处理回归** | Hermes、LobsterAI、CoPaw | 重设计、运行时迁移、存储结构变化带来兼容与稳定性压力 |
| **底层集中演进** | ZeroClaw | 工具历史、附件与 Provider 边界存在连续改造，集成验证是关键 |
| **质量与治理加固** | OpenClaw、NanoBot | 升级、审批、进程控制、失败恢复与交互体验占据较大比重 |
| **证据不足以判断阶段** | PicoClaw、NanoClaw及静默项目 | 单日样本过少，无法可靠推断整体演进阶段 |

**讨论热度整体有限。**可见 Issue 最高评论数为 OpenClaw 的 4 条，多数条目点赞为 0，且缺少评论正文。更可靠的成熟度信号是回归测试、实机验证、迁移保障和修复版本映射，而不是单日关闭数量。LobsterAI 部分修复提供实机验证与 SQLite 回归测试，是值得注意的质量证据，但不足以推导整体质量排名。

## 7. 值得关注的趋势信号

### 1. 智能体竞争正转向“执行可信度”
停止失效、重复执行、任务结果无人接收，比新增工具更直接影响实际可用性。  
**开发参考：**将提交幂等、任务状态机、取消传播和投递确认列为核心能力，而非外围 UI 功能。

### 2. 上下文压缩与历史迁移成为关键数据工程
CoPaw 的约 30 倍存储膨胀、Hermes 的压缩续接问题、LobsterAI 的迁移历史回退，说明历史不是简单日志，而是运行状态资产。  
**开发参考：**使用真实长期会话测试迁移，并验证存储增幅、失败标记、来源边界和恢复行为。

### 3. 安全边界必须贯穿整个生命周期
权限可能在插件热替换后失效，不可信内容边界可能在压缩时丢失，资源保护可能在任务空闲时失效。  
**开发参考：**除入口鉴权外，还需覆盖热加载、子代理、压缩、重试和空闲阶段的边界测试。

### 4. 多端助手的难点正在从连接转向状态一致性
远控、移动、桌面与消息平台接入之后，真正困难的是统一会话归属、已读状态、任务身份和历史游标。  
**开发参考：**优先统一身份与状态模型，避免每增加一个客户端就增加一套隐含状态逻辑。

### 5. 模型适配正在从“目录更新”走向“协议保真”
MiniMax-M4 的并行适配以及 ZeroClaw 的工具结果修复表明，参数、推理信息、工具 ID 和失败状态都影响实际能力。  
**开发参考：**建立 Provider 契约测试；“请求能成功”不应成为接入验收的唯一标准。

### 6. 发布可追溯性成为生态共同短板
大量条目只能确认 CLOSED，Hermes Canary 的修复覆盖也不完整可知。  
**技术决策参考：**评估项目时，应要求形成 **Issue → 修复 PR → 测试证据 → 首个包含版本** 的可追溯链，而非以 PR 活跃度替代生产就绪度。

---

**总体判断：**本日生态呈现“高活动、重可靠性、交付证据不足”的特征。OpenClaw 的突出信号是覆盖面与治理深度，Hermes 是桌面与长任务体验，ZeroClaw 是底层语义统一；其他活跃项目则在本地管理、移动远控、存储与容器运行等方向形成侧重。对选型者而言，下一步最值得验证的不是谁提交更多，而是目标场景中的安全边界、恢复能力和修复版本是否真正可复现、可追踪。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-04** · [项目仓库](https://github.com/HKUDS/nanobot)

## 1. 今日速览

过去 24 小时统计窗口内，NanoBot 有 **4 条 Issue、16 条 PR 更新**，其中 2 条 Issue 关闭、14 条 PR 已关闭，另有 2 条 Issue 和 2 条 PR 保持开放，工程活跃度较高。工作重点集中于 **WebUI 交互与可访问性、网关进程控制、CLI 中断体验及 MiniMax-M4 模型目录接入**。今日无新版本发布，因此不能将 PR 中描述的改动等同于已进入正式发行版。贡献明显集中：所列 16 条 PR 中，15 条由 chengyongru 提交；这体现了较强推进力度，也提示需要关注评审和维护工作的集中度。[PR 列表](https://github.com/HKUDS/nanobot/pulls)

> **数据口径说明：**输入仅标记 PR 为 `CLOSED`，未提供合并标志，以下统一称“已关闭”，不据此断言已合并。PR 评论数缺失，无法做讨论热度排名；两个开放 Issue 的更新时间为 12 月 3 日，本报告按所提供统计窗口收录。

## 2. 项目进展

### 运行控制与模型接入：实质性改进

| 方向 | 重要进展 | 状态与价值 |
|---|---|---|
| 网关进程安全 | [#6981](https://github.com/HKUDS/nanobot/pull/6981)：前台网关与调用方共享进程组时，仅向网关 PID 发信号；独立会话仍保留进程组清理 | **已关闭，P1**。降低停止网关时误伤 supervisor 或其他进程的风险 |
| CLI 中断体验 | [#6985](https://github.com/HKUDS/nanobot/pull/6985)：经典模式下 Ctrl+C 通过现有 `/stop` 停止当前任务，而非直接退出 CLI | **已关闭**。直接改善 SSH 运维等终端使用场景 |
| 模型目录 | [#6983](https://github.com/HKUDS/nanobot/pull/6983)：添加 MiniMax-M4，声明文本/图像输入、100 万 token 上下文和 131,072 token 输出上限 | **已关闭**，对应需求 [#6971](https://github.com/HKUDS/nanobot/issues/6971) 亦关闭；体现了对新模型接入需求的快速响应 |

### WebUI：由功能可用走向交互完善

- **搜索与可访问性：**[#6982](https://github.com/HKUDS/nanobot/pull/6982) 已关闭，涉及搜索语法可读性、清除按钮 44×44 px 点击区域、空结果恢复入口及聊天交互；后续统一搜索、表单和动效反馈的 [#6984](https://github.com/HKUDS/nanobot/pull/6984) 仍开放。
- **分屏工作流：**保留新增面板继承工作区的 [#6978](https://github.com/HKUDS/nanobot/pull/6978)、简化面包屑标题的 [#6977](https://github.com/HKUDS/nanobot/pull/6977)、改善共享输入区后方滚动布局的 [#6976](https://github.com/HKUDS/nanobot/pull/6976) 均已关闭，主要减少多会话操作中的视觉与上下文干扰。
- **恢复与状态表达：**远程连接加载失败恢复入口 [#6970](https://github.com/HKUDS/nanobot/pull/6970)、桌面托管窗口隐藏无必要退出入口 [#6975](https://github.com/HKUDS/nanobot/pull/6975)、工具提示与连接控件标签 [#6972](https://github.com/HKUDS/nanobot/pull/6972) 均已关闭。
- **维护性：**[#6968](https://github.com/HKUDS/nanobot/pull/6968) 已关闭，精简重复内置指导和 `$cron` 技能内容，保留原有 cron 工具与自定义技能能力。

**整体判断：**今日以稳定性补强和体验收敛为主，而非大规模架构扩张；进展覆盖模型、终端、网关及界面多个层面，但实际交付程度仍需结合合并记录和后续发布确认。

## 3. 社区热点

1. **工具参数错误引发重复调用循环——当前可确认的讨论焦点。**  
   [Issue #6969](https://github.com/HKUDS/nanobot/issues/6969) 有 **3 条评论**，是所列 Issue 中评论最多的一项。模型遇到参数校验错误后可能原样重试，直到人工取消或达到迭代上限。其背后诉求不仅是优化报错文字，更是让智能体具备可靠的失败恢复和循环终止机制。该 Issue 已关闭，但数据未给出关闭原因或关联修复。

2. **模型厂商主动推动目录接入。**  
   [Issue #6971](https://github.com/HKUDS/nanobot/issues/6971) 的提交者自述来自 MiniMax 团队，并因贡献规则限制先发起讨论。随后出现对应 [PR #6983](https://github.com/HKUDS/nanobot/pull/6983)，两者均关闭，显示项目对供应商协作需求存在响应通道。

3. **搜索提供商继续寻求接入。**  
   [Issue #6966](https://github.com/HKUDS/nanobot/issues/6966) 请求将 Bowmark 作为可选 `web_search` 提供商，并披露提交者与该产品的关联。诉求是扩展智能体访问实时网站的能力，但目前无评论、无所列关联 PR，尚不能判断维护者是否接受。

**热度限制：**所有列出条目的 👍 均为 0，PR 评论数未提供；不能据此认定存在广泛社区共识。

## 4. Bug 与稳定性

以下按潜在影响排序，不代表官方统一分级。

| 风险 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：进程控制外溢** | 停止前台网关可能向共享进程组发信号，影响调用方及无关进程 | 已有 **P1** 修复 PR [#6981](https://github.com/HKUDS/nanobot/pull/6981)，已关闭；合并情况待核实 |
| **高：智能体无法自恢复** | `exec` 等工具参数校验失败后，模型可能重复相同调用，持续占用执行轮次 | [Issue #6969](https://github.com/HKUDS/nanobot/issues/6969) 已关闭；**未见明确 fix PR** |
| **中：提供商兼容与配置风险** | 默认模型停用日期、`xai_grok` 每请求新建会话 ID、两条 `maxTokens` 设置路径的行为疑问 | [Issue #6965](https://github.com/HKUDS/nanobot/issues/6965) 开放；**未见关联修复**，具体影响待验证 |
| **中：任务中断导致 CLI 退出** | 经典模式 Ctrl+C 结束整个交互，打断 SSH 等工作流 | 修复 PR [#6985](https://github.com/HKUDS/nanobot/pull/6985) 已关闭 |
| **较低：恢复入口和会话界面误导** | 远程连接失败缺少页面重载操作；托管桌面提供不必要的退出入口 | 修复 PR [#6970](https://github.com/HKUDS/nanobot/pull/6970)、[#6975](https://github.com/HKUDS/nanobot/pull/6975) 均已关闭 |

## 5. 功能请求与路线图信号

- **MiniMax-M4：较强的近期交付信号。**需求与对应实现均已关闭，但是否进入下一版本仍需发布记录确认。[Issue #6971](https://github.com/HKUDS/nanobot/issues/6971) · [PR #6983](https://github.com/HKUDS/nanobot/pull/6983)
- **按 home 管理多个 WebUI/网关实例：已进入实现阶段。**开放的 [PR #6974](https://github.com/HKUDS/nanobot/pull/6974) 支持不同 `--home` 实例并行运行、重复命令打开对应实例、按 home 停止网关，指向多环境隔离和本地管理能力增强。
- **统一 WebUI 反馈：持续打磨信号明确。**开放的 [PR #6984](https://github.com/HKUDS/nanobot/pull/6984) 延续搜索改进，并涉及空结果恢复、触控目标及技能删除确认等，近期继续迭代的可能性较高。
- **Bowmark 搜索接入：仍处需求收集阶段。**只有开放 Issue，没有所列实现 PR，不宜列为确定路线图。[Issue #6966](https://github.com/HKUDS/nanobot/issues/6966)

## 6. 用户反馈摘要

**未提供评论正文，无法从评论中提炼直接引语或满意度结论。**依据 Issue 描述和 PR 中记录的使用场景，可确认：

- **用户需要智能体“出错后能停、能改”。**工具拒绝参数后反复原样重试，是执行可靠性而非单纯界面问题。[#6969](https://github.com/HKUDS/nanobot/issues/6969)
- **终端用户重视会话连续性。**SSH 场景需要“取消当前任务”与“退出程序”明确分离；该痛点来自 PR 描述，不是独立评论样本。[#6985](https://github.com/HKUDS/nanobot/pull/6985)
- **提供商层需要可预测性。**模型生命周期、缓存路由及 token 参数行为应与配置和文档一致，避免用户依赖代码阅读排查。[#6965](https://github.com/HKUDS/nanobot/issues/6965)
- **生态参与方希望有清晰接入路径。**MiniMax 与 Bowmark 的提案显示外部供给侧参与，但不能将厂商请求等同于终端用户广泛需求。[#6971](https://github.com/HKUDS/nanobot/issues/6971) · [#6966](https://github.com/HKUDS/nanobot/issues/6966)

## 7. 待处理积压与维护提醒

当前数据仅覆盖约一日，**不足以认定存在“长期未响应”积压**。建议优先跟进：

| 优先级 | 待跟进事项 | 建议 |
|---|---|---|
| 高 | [#6965：提供商默认值与参数行为](https://github.com/HKUDS/nanobot/issues/6965) | 拆分并验证三个问题，优先确认默认模型生命周期风险 |
| 高 | [#6969：重复工具调用循环](https://github.com/HKUDS/nanobot/issues/6969) | 补充关闭原因、修复提交或规避方法，避免“已关闭”掩盖未明确解决的风险 |
| 中 | [#6974：多 home 实例管理](https://github.com/HKUDS/nanobot/pull/6974) | 重点审查端口、进程归属及停止命令的隔离行为 |
| 中 | [#6984：WebUI 反馈统一](https://github.com/HKUDS/nanobot/pull/6984) | 核验搜索恢复、表单错误及删除确认等交互回归 |
| 常规 | [#6966：Bowmark 接入请求](https://github.com/HKUDS/nanobot/issues/6966) | 给出接入标准或初步取舍，明确与现有提供商的差异化价值 |

**健康度结论：**NanoBot 当前呈现高频工程迭代、体验修复密集的状态；主要观察点是关键可靠性问题的解决证据、关闭 PR 的实际合并情况，以及高集中度贡献模式下的评审保障。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-04**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：过去 24 小时有 50 条 Issue、50 条 PR 更新；本报告可见其中 30 条 Issue 与 20 条 PR 的详细摘要。PR 评论数缺失，Issue 评论正文未提供，因此不推断 PR 讨论热度，也不将 Issue 关闭等同于修复发布。

## 1. 今日速览

Hermes Agent 今日保持**较高开发活跃度**：50 条 Issue 更新中，44 条新开或活跃、6 条关闭；50 条 PR 更新中，46 条待合并、4 条已合并或关闭。项目发布了一个基于 v0.23.6 的 [Canary 构建](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6)，但所给发布说明未包含完整变更日志。可见开发工作集中在 **Desktop 重设计回归、多网关会话隔离、上下文压缩与持久化可靠性**，多个用户报告已出现对应修复 PR。整体呈现“**修复响应活跃，但稳定性压力仍在**”的状态，其中 QQBot 配置导致网关无法启动，以及中途停止、纠正消息失效等问题最值得优先关注。

## 2. 版本发布

### [v0.23.6+canary.20261204T064749Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6)

| 项目 | 已知信息 |
|---|---|
| 发布日期 | 2026-12-04 |
| 发布渠道 | Canary，非正式稳定版发布信号 |
| 下载内容 | 发布摘要展示了 Hermes Desktop 下载表，包含 macOS Apple Silicon DMG |
| 具体更新 | 提供的正文被截断，无法确认新增功能、修复清单或包含的提交 |
| 破坏性变更与迁移 | 无足够信息确认；不能据此认定“无破坏性变更” |

**升级注意事项：**

- **使用 QQBot 的部署应先验证网关启动。** 用户报告 v0.23.6 的 QQBot 插件引用已移除的 `Platform.QQBOT`，配置该平台后网关退出；目前可见数据没有对应 fix PR，也不能确认本次 Canary 是否解决。[Issue #163932](https://github.com/NousResearch/hermes-agent/issues/163932)
- **多网关、分屏及子代理重度用户应做定向回归测试。** 今日相关修复仍处于 OPEN 状态，不应默认已经进入此构建。[PR #164026](https://github.com/NousResearch/hermes-agent/pull/164026) · [PR #164016](https://github.com/NousResearch/hermes-agent/pull/164016)

## 3. 项目进展

### 已合并/关闭进展：数量可知，具体落地内容不可核验

概览记录 **4 条 PR 已合并或关闭**，但展示的 20 条 PR 均为 OPEN。因此，**无法列出今日已确认合并的重要功能，也无法将这 4 条全部计为已交付改进**。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls)

### 重点在途工作

| 方向 | 正在推进的改进 | 当前状态 |
|---|---|---|
| Desktop 重设计补齐 | 恢复 New chat 右键分屏、拖拽分屏；修复分屏聚焦后无法从 Settings 返回 Chats | OPEN：[ #164026](https://github.com/NousResearch/hermes-agent/pull/164026)、[#164025](https://github.com/NousResearch/hermes-agent/pull/164025) |
| 多网关会话一致性 | 已读状态写入正确远端网关；侧栏不混入其他网关的运行中会话；置顶会话显示机器来源 | OPEN：[ #164023](https://github.com/NousResearch/hermes-agent/pull/164023)、[#164022](https://github.com/NousResearch/hermes-agent/pull/164022)、[#164020](https://github.com/NousResearch/hermes-agent/pull/164020) |
| Agent 执行可靠性 | 数据库写锁暂时拒绝时重新探测，避免直接丢失回合；修复压缩后续跑子代理冻结聊天或丢失工作 | OPEN：[ #164018](https://github.com/NousResearch/hermes-agent/pull/164018)、[#164016](https://github.com/NousResearch/hermes-agent/pull/164016) |
| 启动性能 | 将插件目录下载改为进程级共享，减少多 Profile 启动时重复串行下载 | OPEN：[ #164038](https://github.com/NousResearch/hermes-agent/pull/164038) |
| 消息平台上下文 | Matrix 补齐线程、回复与房间上下文；Google Chat 修复长回复和输入状态卡跨线程干扰 | OPEN：[ #164035](https://github.com/NousResearch/hermes-agent/pull/164035)、[#164034](https://github.com/NousResearch/hermes-agent/pull/164034) |

**进展判断：** 今日形成了较明确的修复方案，尤其覆盖了多设备个人助手与长任务 Agent 的核心路径；但从可见状态看，推进主要发生在**待审、待合并阶段**，实际交付幅度尚不能确认。

## 4. 社区热点

可见 Issue 最高仅 **2 条评论**，展示条目均为 **0 👍**，目前没有明显的高互动爆点。以下是相对活跃、且具有代表性的讨论；PR 因评论数缺失，不做热度排名。

| 热点 | 可见互动 | 背后诉求 |
|---|---:|---|
| [Gemini 流式请求卡死无法真正中止 #164005](https://github.com/NousResearch/hermes-agent/issues/164005) | 2 评论，已关闭 | 用户需要 watchdog 不仅记录超时，还能真正释放挂起连接，恢复 Agent 可用性 |
| [New chat 丢失分屏入口 #163911](https://github.com/NousResearch/hermes-agent/issues/163911) | 2 评论，OPEN | Desktop 重设计需要保留旧版多任务工作流；已有 [修复 PR #164026](https://github.com/NousResearch/hermes-agent/pull/164026) |
| [折叠导航栏插件分隔线偏移 #163903](https://github.com/NousResearch/hermes-agent/issues/163903) | 2 评论，OPEN | 用户正在细致验证新桌面外壳，反馈不仅涉及功能，也涉及布局完成度 |
| [Kanban 状态事件缺少操作者 #164033](https://github.com/NousResearch/hermes-agent/issues/164033) | 1 评论，已关闭 | 自动化批量修改需要可追溯性，用户必须能解释“谁移动了任务、为什么移动” |

**观察：** 今日讨论更像分散的质量验收，而不是围绕单一新功能的集中讨论；评论少不代表影响小，启动失败和消息重复执行仍具有较高处置价值。

## 5. Bug 与稳定性

以下按**已标注优先级及潜在影响**排列；未标优先级的问题不擅自赋予 P1/P2。

| 严重程度/影响 | 问题与风险 | 状态及 fix PR |
|---|---|---|
| **P1：启动阻断** | QQBot 配置触发已移除枚举引用，导致网关退出、Desktop 无法连接。[#163932](https://github.com/NousResearch/hermes-agent/issues/163932) | OPEN；可见数据未发现对应 PR |
| **P2：交互控制失效** | Stop、运行中纠正消息被慢 RPC 阻塞，并可能随 30 秒超时丢失。[#163992](https://github.com/NousResearch/hermes-agent/issues/163992) | OPEN；未见对应 PR |
| **P2：重复执行/延迟执行** | Desktop 重试生成新的 `submission_id`，可能导致消息执行两次，或长时间无待处理反馈。[#163994](https://github.com/NousResearch/hermes-agent/issues/163994) | OPEN；未见对应 PR |
| **执行可靠性风险** | 短暂数据库写锁拒绝可中断多个会话；压缩后续跑子代理可能丢失工作并冻结聊天 | 已有 OPEN PR：[持久化 #164018](https://github.com/NousResearch/hermes-agent/pull/164018)、[子代理 #164016](https://github.com/NousResearch/hermes-agent/pull/164016) |
| **需优先评估：压缩语义完整性** | 压缩直接处理 `<untrusted_tool_result>` 包装文本，可能丢失失败标记并泄漏包装文本；尚不能据此认定已发生安全绕过。[#164041](https://github.com/NousResearch/hermes-agent/issues/164041) | OPEN，未标优先级；未见对应 PR |
| **P2：鉴权接入失败** | 控制套接字签发与 `/api/ws` 消费使用不同票据存储，出现 `unknown ticket`。[#164024](https://github.com/NousResearch/hermes-agent/issues/164024) | #164024 OPEN；同题 [#164028](https://github.com/NousResearch/hermes-agent/issues/164028) CLOSED，需核对重复关系与实际修复状态 |
| **P2：启动性能** | 每个 Profile 串行下载多 MB 插件目录，阻塞多 Profile 网关启动。[#164039](https://github.com/NousResearch/hermes-agent/issues/164039) | 已有 OPEN [PR #164038](https://github.com/NousResearch/hermes-agent/pull/164038) |
| **P2：配置与分析数据正确性** | 插件 enable 未移除 disabled 条目；ATIF 导出重复工具调用，影响下游分析。[#163915](https://github.com/NousResearch/hermes-agent/issues/163915) · [#164029](https://github.com/NousResearch/hermes-agent/issues/164029) | 均 OPEN；未见对应 PR |
| **P2：Desktop 回归** | 新建聊天分屏缺失、Settings 导航失效。[#163911](https://github.com/NousResearch/hermes-agent/issues/163911) · [#163909](https://github.com/NousResearch/hermes-agent/issues/163909) | 已有 OPEN [PR #164026](https://github.com/NousResearch/hermes-agent/pull/164026)、[#164025](https://github.com/NousResearch/hermes-agent/pull/164025) |

**已关闭但仍需核实发布覆盖的问题：** Gemini 挂起连接中止、Discord 自动 TTS 导致文本延后、浏览器 URL 正则误拦截。关闭记录本身不能证明修复已进入 Canary。[#164005](https://github.com/NousResearch/hermes-agent/issues/164005) · [#164004](https://github.com/NousResearch/hermes-agent/issues/164004) · [#163920](https://github.com/NousResearch/hermes-agent/issues/163920)

## 6. 功能请求与路线图信号

### 有代码提交支撑的近期候选

- **更完整的 Matrix 会话上下文**：线程根消息、显式回复与房间上下文进入模型输入，已有 OPEN PR，属于较具体的渠道能力补齐。[PR #164035](https://github.com/NousResearch/hermes-agent/pull/164035)
- **模型元数据适配**：拟修正 Amazon Ergo 的模型容量信息与 Grok 4.7 的层级归类，改善依赖模型表的功能表现。[PR #164036](https://github.com/NousResearch/hermes-agent/pull/164036)
- **项目与主动助手插件生态**：Projects Hub 申请进入社区目录；hyperactive 更新拟增加每日主动消息上限，并改善 yes/no 与审批提示的交互。这些是目录层变更，不等于核心功能已上线。[PR #164017](https://github.com/NousResearch/hermes-agent/pull/164017) · [PR #164014](https://github.com/NousResearch/hermes-agent/pull/164014)

### 尚处需求阶段

- **简化 Agent 选择器、区分两种 “Agent” 界面，并用画布组合多 Agent 集群**：反映用户希望从多入口配置走向更清晰的编排体验；未见对应实现 PR。[Issue #163898](https://github.com/NousResearch/hermes-agent/issues/163898)
- **零宽导航栏与沉浸聊天**：希望完全隐藏全局导航，而不只是折叠聊天侧栏；未见对应 PR。[Issue #164006](https://github.com/NousResearch/hermes-agent/issues/164006)
- **Codex MoA 聚合器使用 OpenAI 原生搜索**：希望最终回答模型能结合参考模型建议主动检索并引用来源；未见对应 PR。[Issue #164002](https://github.com/NousResearch/hermes-agent/issues/164002)

**下一版本判断：** 已有 PR 的兼容性修复、上下文补齐和目录更新，是更有依据的候选；画布式多 Agent 等结构性需求尚无足够证据支持近期交付判断。

## 7. 用户反馈摘要

> 未提供评论正文，以下来自 Issue 描述，不作为评论原文引用，也不据此估计整体满意度。

- **重设计不能牺牲成熟工作流。** 分屏入口消失、导航点击无效、拖出聊天同时改变侧栏排序，影响的是已有操作习惯，而非单纯视觉偏好。[#163911](https://github.com/NousResearch/hermes-agent/issues/163911) · [#163909](https://github.com/NousResearch/hermes-agent/issues/163909) · [#164027](https://github.com/NousResearch/hermes-agent/issues/164027)
- **多设备使用需要一致、可信的状态。** 用户报告设备切换后侧栏看不到已有聊天，以及通过远程 Dashboard 端口连接后 Inbox 消失，说明多入口之间仍有体验差异。[#164008](https://github.com/NousResearch/hermes-agent/issues/164008) · [#164031](https://github.com/NousResearch/hermes-agent/issues/164031)
- **长任务需要“可控制、可观察”。** 停止失效、纠正消息重复执行或延迟且无反馈，会让用户无法判断 Agent 是否仍在按预期工作。[#163992](https://github.com/NousResearch/hermes-agent/issues/163992) · [#163994](https://github.com/NousResearch/hermes-agent/issues/163994)
- **自动化需要可信的审计与诊断。** Kanban 状态变更没有操作者、崩溃输出混入上次运行日志，会直接增加排障成本。[#164033](https://github.com/NousResearch/hermes-agent/issues/164033) · [#164032](https://github.com/NousResearch/hermes-agent/issues/164032)

当前样本以问题报告为主，**没有足够正向反馈支持“用户满意度提升”的结论**。

## 8. 待处理积压

**无法识别“长期未响应”条目：** 所展示 Issue 和 PR 均在当天创建、更新，且缺少维护者响应时间与更早历史。因此，下列是建议持续跟踪的重点队列，而不是已证实的长期积压。

| 建议关注项 | 维护动作 |
|---|---|
| [QQBot 启动阻断 #163932](https://github.com/NousResearch/hermes-agent/issues/163932) | 优先明确影响范围、临时规避方法及修复归属 |
| [Stop/纠正失效 #163992](https://github.com/NousResearch/hermes-agent/issues/163992) 与 [重复提交 #163994](https://github.com/NousResearch/hermes-agent/issues/163994) | 联合审查 RPC 调度、超时与提交幂等性，避免只修复表面症状 |
| [票据问题 #164024](https://github.com/NousResearch/hermes-agent/issues/164024) / [#164028](https://github.com/NousResearch/hermes-agent/issues/164028) | 统一跟踪入口，解释关闭原因并关联修复，减少状态歧义 |
| [压缩包装语义 #164041](https://github.com/NousResearch/hermes-agent/issues/164041) | 明确失败标记及不可信内容边界在压缩后的保留规则，补充回归测试 |
| [持久化修复 #164018](https://github.com/NousResearch/hermes-agent/pull/164018) 与 [子代理修复 #164016](https://github.com/NousResearch/hermes-agent/pull/164016) | 优先验证并发写入、压缩续接和结果保存场景，跟踪合并与发布 |

### 总体健康度结论

**活跃度高，修复方向清晰，但稳定性与交付闭环仍需加强。** 今日最积极的信号是多个具体痛点已对应到实现 PR；主要风险则集中在启动可用性、运行中控制、会话数据可靠性和 Desktop 重设计回归。下一步比新增功能更值得关注的，是这些修复能否完成验证、合并，并在发布说明中明确覆盖范围。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-04**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**  
**统计范围：所提供的过去 24 小时 GitHub 更新数据**

## 1. 今日速览

今日 PicoClaw 活跃度较低：仅有 **1 条 PR 更新**，无 Issue 更新、无 PR 合并或关闭，也无新版本发布。唯一新增工作是 [PR #3485](https://github.com/sipeed/picoclaw/pull/3485)，聚焦 MiniMax-M4 在直连 provider 中的模型支持及推理信息传递问题。该 PR 尚处于待合并状态，因此今日进展主要体现为候选修复与功能补充，尚未形成已落地主线的交付。现有数据不足以判断项目长期健康度，不能仅凭单日低活跃推断维护停滞。

## 2. 项目进展

### MiniMax-M4 直连适配进入待审阶段
- **PR：**[feat: support MiniMax-M4 in the direct provider #3485](https://github.com/sipeed/picoclaw/pull/3485)
- **作者：**octo-patch
- **状态：**OPEN；今日创建并更新，尚未合并。
- **拟推进内容：**
  - 将 MiniMax-M4 加入可选预设，并在启动器中列为建议模型。
  - 处理直连 MiniMax provider 构建 MiniMax-M4 请求前丢弃 `thinking_level` 的问题。
  - 处理返回工具结果时剥离模型推理内容的问题。

**进展判断：**该工作同时涉及模型接入与调用链保真度，但今日无合并或关闭记录，不能视为修复已经交付。原始摘要被截断，完整实现、测试覆盖及兼容性影响仍需查看 PR 正文与代码。

## 3. 社区热点

### 唯一可见关注点：MiniMax-M4 的可用性与推理配置传递
[PR #3485](https://github.com/sipeed/picoclaw/pull/3485) 是今日唯一更新条目，👍 为 **0**，评论数未提供有效值，因此无法确认讨论规模，也不能将其判断为高热度议题。

其背后的需求信号是：模型支持不仅需要出现在配置列表中，还需要确保推理级别参数及工具交互中的推理信息得到正确处理。当前证据来自 PR 描述，**尚无用户评论可验证该问题的影响范围或需求普遍性**。

## 4. Bug 与稳定性

今日没有新增或活跃 Bug Issue；以下问题均来自 [PR #3485](https://github.com/sipeed/picoclaw/pull/3485) 的描述，而非独立用户报告。

| 优先级判断 | 问题 | 可能影响 | 修复状态 |
|---|---|---|---|
| 中等，暂定 | MiniMax-M4 请求构建前丢弃 `thinking_level` | 推理级别配置可能无法按预期传递 | 已有候选修复 PR，未合并 |
| 中等，暂定 | 返回工具结果时剥离模型推理内容 | 可能影响工具交互中的推理信息保留 | 已有候选修复 PR，未合并 |

**稳定性结论：**提供的数据中未见崩溃、数据丢失或安全问题报告。上述问题的严重程度仍需结合复现、受影响版本和测试结果确认，不宜认定为广泛回归。

## 5. 功能请求与路线图信号

- **MiniMax-M4 成为显式可选模型。**[PR #3485](https://github.com/sipeed/picoclaw/pull/3485) 提议增加 opt-in 预设与启动器建议项，表明其目标是降低模型发现和配置成本；不代表默认模型将发生变化。
- **直连 provider 的推理能力适配得到关注。**同一 [PR](https://github.com/sipeed/picoclaw/pull/3485) 将模型接入与参数、推理信息传递问题一并处理，体现出对调用行为完整性的补齐。

**下一版本判断：**这些改动已有具体 PR，可视为近期候选更新；但尚无合并、维护者批准或版本计划证据，不能确认会进入下一版本。

## 6. 用户反馈摘要

今日无 Issue 更新，也未提供 Issue 评论或 PR 评论正文，因此**无法提炼有直接证据支持的用户满意度、投诉或实际使用场景**。

[PR #3485](https://github.com/sipeed/picoclaw/pull/3485) 仅间接提示两个潜在痛点：推理级别设置可能未被正确传递，以及工具交互中的推理内容可能被剥离。这些应归类为贡献者描述的问题，不能替代真实用户反馈。

## 7. 待处理积压

- **当前可见待处理项：**[PR #3485](https://github.com/sipeed/picoclaw/pull/3485) 仍待审阅。建议重点检查 MiniMax-M4 请求中 `thinking_level` 的传递、工具交互中的推理内容保留，以及对既有 MiniMax 模型行为的兼容性。
- **长期积压无法评估：**该 PR 于今日创建，不属于长期未响应事项；提供的数据也不包含历史开放条目，无法识别长期无人处理的重要 [Issues](https://github.com/sipeed/picoclaw/issues) 或 [PRs](https://github.com/sipeed/picoclaw/pulls)。

**总体判断：**今日属于低活跃、单点适配推进日。最值得后续跟踪的是 [PR #3485](https://github.com/sipeed/picoclaw/pull/3485) 的审阅与验证结果，而不是将其提前计为已发布能力。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-04｜统计范围：过去 24 小时**

> 数据说明：本日报仅依据所提供的 GitHub 数据。项目标识为 `qwibitai/nanoclaw`，但条目链接指向 `nanocoai/nanoclaw`；下文按条目提供的仓库路径生成链接，仓库归属或迁移关系需另行核实。

## 1. 今日速览

今日共更新 **2 条 Issue、1 条 PR**，均处于开放状态；没有合并或关闭记录，也没有新版本发布，整体呈现**低量活跃、尚无交付闭环**的状态。最值得关注的是 [#4633](https://github.com/nanocoai/nanoclaw/issues/4633)：用户报告空闲 OpenCode 任务容器内存增长至约 7 GB，导致宿主机冻结，涉及资源隔离与超时保护。功能侧，[QwenCloud 接入提案 #4632](https://github.com/nanocoai/nanoclaw/issues/4632) 再次提出，尚未获得明确集成方向。维护侧有一条[加固镜像刷新 PR #4631](https://github.com/nanocoai/nanoclaw/pull/4631) 待合并，但当前数据不足以确认其具体安全修复内容。

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR，尚无可确认的已落地进展。**

- **待合并：Agent 镜像刷新** — [PR #4631](https://github.com/nanocoai/nanoclaw/pull/4631)  
  由 `nanoclaw-image-refresh[bot]` 提交，将 `v2026.11.0` 对应的加固镜像更新为 `v2026.11.0-20261204T0312`，并替换镜像摘要。该变更属于运行环境维护，不等同于 NanoClaw 新版本发布。摘要未列出漏洞编号、依赖变更或测试结果，不能据此推断已修复特定安全问题，也没有证据表明它解决了今日报告的内存问题。

**推进程度判断：** 今日主要增加了待处理输入，并产生一项镜像维护候选变更；功能与稳定性改善尚未形成交付闭环。

## 3. 社区热点

现有数据**无法形成有意义的热度排名**：两条 Issue 均为 0 评论、0 👍；PR 为 0 👍，评论数字段缺失，不能按 0 评论处理。以下按潜在影响排序，而非讨论热度排序：

| 条目 | 当前信号 | 背后诉求 |
|---|---|---|
| [#4633：OpenCode 容器内存失控](https://github.com/nanocoai/nanoclaw/issues/4633) | Bug，待分诊，无评论 | 用户需要可预测的资源上限，避免单个任务影响整台宿主机 |
| [#4632：QwenCloud 可选 provider skill](https://github.com/nanocoai/nanoclaw/issues/4632) | 功能提案再次提交，无评论 | 扩展模型服务选择，并获得维护者对集成方式的明确答复 |
| [#4631：加固镜像刷新](https://github.com/nanocoai/nanoclaw/pull/4631) | 自动化维护 PR，待合并 | 持续更新运行镜像；具体收益仍需变更说明与验证结果支撑 |

## 4. Bug 与稳定性

### 高风险：空闲 OpenCode 容器内存增长并冻结宿主机
**关联：[#4633](https://github.com/nanocoai/nanoclaw/issues/4633)**  
**状态：OPEN；`kind/bug`、`triage/unresolved`｜Fix PR：所给数据中未见**

- **用户报告：** 空闲任务容器内存增长至约 **7 GB**，最终导致宿主机冻结；预期的 **30 分钟上限未触发**。
- **涉及版本：** 报告发生于 `v2.4.0`（`58f9b5c8`）。报告者还检查了 main 的 `7189cc58`，指出 `CONTAINER_MEMORY_LIMIT` 仍默认为空，OpenCode provider 仍在容器生命周期内维持一个共享的 `opencode serve`。
- **风险判断：** 影响范围超出单个任务，可能波及同机服务，建议优先分诊。当前仍是用户报告，尚不能将内存增长的根因确认为内存泄漏，也不能认定所有部署均受影响。
- **建议核查：** 默认内存限制是否应采用安全值；30 分钟上限的实际作用范围；流静默监控是否覆盖报告中的空闲服务场景。受影响部署可优先评估显式设置容器内存上限，并验证限制确实生效。

## 5. 功能请求与路线图信号

### QwenCloud 作为可选 provider skill
**关联：[#4632](https://github.com/nanocoai/nanoclaw/issues/4632)**

提案请求以可选 provider skill 的形式接入 QwenCloud，并要求维护者确认首选集成方式。它是对 [#3232](https://github.com/nanocoai/nanoclaw/issues/3232) 的再次提出，提案者表示范围未变。

**路线图判断：** 这是模型供应商扩展需求的明确输入，但所给数据中没有配套实现 PR、维护者认可或里程碑安排，**暂无依据判断其会进入下一版本**。相比之下，[镜像刷新 #4631](https://github.com/nanocoai/nanoclaw/pull/4631) 已进入 PR 阶段，更接近可交付变更，但仍待审核合并。

## 6. 用户反馈摘要

今日两条 Issue 均无评论，因此以下仅提炼自**发帖正文摘要**，并非评论讨论结论。

- **后台运行安全感不足：** [#4633](https://github.com/nanocoai/nanoclaw/issues/4633) 反映，任务即使空闲也可能消耗大量内存，用户期待容器资源限制与超时机制能够保护宿主机。核心痛点是故障隔离失效，而不只是任务本身失败。
- **集成需求缺少明确反馈：** [#4632](https://github.com/nanocoai/nanoclaw/issues/4632) 不仅要求增加服务商支持，也明确请求分诊和集成方向确认，说明可预期的维护者沟通同样重要。
- **满意度证据不足：** 当前没有正向评价、多人复现或修复后反馈，无法推断整体用户满意度。

## 7. 待处理积压

| 优先级 | 条目 | 积压信号与建议 |
|---|---|---|
| 高 | [#3232：原 QwenCloud 提案](https://github.com/nanocoai/nanoclaw/issues/3232) | 据 #4632 作者描述，该提案自 2026-08-12 提出后约 **114 天**未获维护者回复。建议核实状态，并统一回复接受、暂缓或不计划支持，避免重复提案继续累积。 |
| 高，新增待分诊 | [#4633：宿主机冻结风险](https://github.com/nanocoai/nanoclaw/issues/4633) | 尚非长期积压，但潜在影响较大。建议优先确认复现条件、缓解配置及修复负责人，避免高影响问题长期停留在 unresolved 状态。 |

**健康度结论：** 自动化镜像维护仍在运转，但今日未出现问题关闭或代码合并。当前最重要的健康度信号，是高影响稳定性报告能否得到及时分诊，以及长期功能提案能否获得明确答复；仅凭一天的数据，尚不足以判断项目整体维护趋势。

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
**日期：2026-12-04**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> **数据口径**：基于所提供的过去 24 小时 GitHub 更新记录。12 条 PR 均标记为 `CLOSED`，无法进一步区分“已合并”与“未合并关闭”；发布说明、PR 摘要及 Issue 评论内容不完整，因此不将关闭状态等同于代码已上线。

## 1. 今日速览

LobsterAI 今日保持较高的**工程维护活跃度**：更新了 12 条 PR、1 条 Issue，并有 1 个版本发布记录，主要工作集中在移动远控、云同步及 DSH 运行时迁移后的稳定性修复。12 条 PR 中，10 条标题为修复类、2 条为功能类，显示当前处于新能力落地后的集中加固阶段。队列消息、会话恢复、文件交付及错误反馈等核心使用链路均有改进记录，但现有数据不能确认这些关闭的 PR 是否全部合并或包含在最新版本中。社区侧仅有一条账号禁用申诉，讨论样本较少，尚不足以评价整体用户满意度。  
来源：[PR 列表](https://github.com/netease-youdao/LobsterAI/pulls) · [Issue #3290](https://github.com/netease-youdao/LobsterAI/issues/3290) · [版本发布](https://github.com/netease-youdao/LobsterAI/releases)

## 2. 版本发布

### LobsterAI 2026.12.3

过去 24 小时数据中出现 **2026.12.3** 版本发布记录。可见说明突出以下方向：

| 更新方向 | 已知内容与意义 |
|---|---|
| 移动远程控制 | 手机远控基于 DSH runtime，目标是让移动会话行为与桌面会话保持一致。 |
| 连接器市场 | 发布说明强调连接器市场取得进展，但未提供具体连接器、安装机制或兼容性信息。 |
| 云同步 | 发布说明强调云同步与账号关联行为的调整；具体同步范围和账号迁移语义尚不明确。 |

**破坏性变更与迁移注意事项：**
- 提供的发布说明被截断，**无法确认是否存在破坏性变更**，不能据此认定升级完全兼容。
- 对从 OpenClaw 迁移至 DSH 的既有会话，建议重点验证压缩上下文恢复；[#3293](https://github.com/netease-youdao/LobsterAI/pull/3293) 指出了旧历史重新进入模型请求的问题。
- 启用手机远控及云同步前，建议核对历史会话、设备绑定和同步冲突处理，相关改动见 [#3292](https://github.com/netease-youdao/LobsterAI/pull/3292)、[#3298](https://github.com/netease-youdao/LobsterAI/pull/3298)。
- **上述当日 PR 是否已进入 2026.12.3，现有数据无法确定。**

发布入口：[LobsterAI Releases](https://github.com/netease-youdao/LobsterAI/releases)

## 3. 项目进展

以下重要 PR 今日均为 **CLOSED，合并状态未确认**。

| 方向 | 重要 PR | 推进内容 |
|---|---|---|
| 手机远控与云同步 | [#3295](https://github.com/netease-youdao/LobsterAI/pull/3295)、[#3292](https://github.com/netease-youdao/LobsterAI/pull/3292) | 手机远控功能推进；启用移动远控及云同步功能开关，调整连接、引导和管理流程，并优化 Markdown 渲染。 |
| 远程任务交付 | [#3302](https://github.com/netease-youdao/LobsterAI/pull/3302)、[#3299](https://github.com/netease-youdao/LobsterAI/pull/3299) | 修复交付收集、wire hashing、文件 worker 恢复与已保存生成图片的收集；将 DSH 失败原因传递到会话服务，并提供安全的本地化错误提示。 |
| 同步与控制状态校验 | [#3298](https://github.com/netease-youdao/LobsterAI/pull/3298)、[#3297](https://github.com/netease-youdao/LobsterAI/pull/3297)、[#3301](https://github.com/netease-youdao/LobsterAI/pull/3301) | 处理本地历史冲突造成的云同步恢复问题；要求运行证据后再封存控制检查点，并记录失败的安全证据检查。后三项细节主要来自标题。 |
| 追问与任务中断 | [#3296](https://github.com/netease-youdao/LobsterAI/pull/3296)、[#3291](https://github.com/netease-youdao/LobsterAI/pull/3291) | 修复自然完成后追问被误判为忙碌，以及“调整方向”后排队消息无法继续的问题。 |
| DSH 迁移与可观测性 | [#3293](https://github.com/netease-youdao/LobsterAI/pull/3293)、[#3300](https://github.com/netease-youdao/LobsterAI/pull/3300) | 恢复迁移会话的压缩上下文；补回迁移后丢失的 IM 轮次、工具失败与能力归因遥测。 |
| 飞书交互 | [#3294](https://github.com/netease-youdao/LobsterAI/pull/3294) | 按配置在飞书回复中展示耗时。 |

**进展判断：**今日更像一次覆盖核心链路的稳定性收敛，而非大规模扩张功能。尤其是两项队列修复提供了 Windows Electron 实机验证；其中 [#3291](https://github.com/netease-youdao/LobsterAI/pull/3291) 还增加真实 SQLite 回归测试，是本批改动中较明确的质量保障信号。

## 4. 社区热点

### 唯一可量化的 Issue 热点：账号禁用申诉
[#3290「申诉：账号被禁用，申请解封」](https://github.com/netease-youdao/LobsterAI/issues/3290)  
作者 Claire9518，今日创建，当前 OPEN，**1 条评论、0 个点赞**。诉求是恢复账号访问，但没有正文摘要和评论原文，无法判断封禁原因、是否误封或维护者是否已回应。

### 工程关注点：远控可靠性与连续交互
[#3302](https://github.com/netease-youdao/LobsterAI/pull/3302)、[#3296](https://github.com/netease-youdao/LobsterAI/pull/3296)、[#3291](https://github.com/netease-youdao/LobsterAI/pull/3291) 集中处理任务失败反馈、追问和中断后的续接，反映维护工作正在围绕“任务能完成、结果能交付、用户能继续操作”展开。

**热度限制：**所有 PR 评论数均为 `undefined`，点赞均为 0，无法可靠评选“评论最多的 PR”；上述工程关注点依据改动内容，而非讨论热度。

## 5. Bug 与稳定性

以下按潜在用户影响排序，**并非官方严重级别**。除账号申诉外，问题主要来自修复 PR，而非今日新增 Bug Issue。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| 高 | **账号访问受阻**：用户报告账号被禁用，无法确认原因或影响范围。 | [Issue #3290](https://github.com/netease-youdao/LobsterAI/issues/3290) 仍开放；未见关联 fix PR。 |
| 高 | **停止任务后队列卡住**：错误的 SQLite 外层事务导致会话更新失败、停止确认无法完成。原基线实测等待 125 秒仍排队，修复版同路径约 0.45 秒提交消息。 | 已有 [#3291](https://github.com/netease-youdao/LobsterAI/pull/3291)，CLOSED。 |
| 高 | **远程交付与云同步恢复异常**：涉及交付收集、文件 worker、生成图片，以及冲突本地历史下的同步恢复；影响范围未披露。 | 已有 [#3302](https://github.com/netease-youdao/LobsterAI/pull/3302)、[#3299](https://github.com/netease-youdao/LobsterAI/pull/3299)、[#3298](https://github.com/netease-youdao/LobsterAI/pull/3298)，均 CLOSED。 |
| 中 | **自然完成后追问被拒绝**：界面先收到完成通知，主进程仍判定运行中，触发 `REMOTE_SESSION_BUSY` 和“引导未送达”。 | 已有 [#3296](https://github.com/netease-youdao/LobsterAI/pull/3296)，CLOSED，包含实机验证。 |
| 中 | **迁移会话上下文回退**：已压缩的历史可能重新进入模型请求，触发不必要的多段摘要。 | 已有 [#3293](https://github.com/netease-youdao/LobsterAI/pull/3293)，CLOSED。 |
| 中 | **失败提示与诊断信息不足**：涉及错误信息透传、本地化提示、安全证据失败日志及 DSH 遥测归因缺失。 | 已有 [#3302](https://github.com/netease-youdao/LobsterAI/pull/3302)、[#3301](https://github.com/netease-youdao/LobsterAI/pull/3301)、[#3300](https://github.com/netease-youdao/LobsterAI/pull/3300)，均 CLOSED。 |
| 低 | **飞书耗时展示不符合配置**。 | 已有 [#3294](https://github.com/netease-youdao/LobsterAI/pull/3294)，CLOSED。 |

今日数据**未出现明确的崩溃报告或数据丢失报告**；控制检查点相关修复也不足以证明存在可利用的安全漏洞。

## 6. 功能请求与路线图信号

今日没有可确认的新增用户功能请求，以下是从开发活动中提炼的方向，而非官方承诺：

- **移动远控与云同步是当前明确主线。** 功能开关、手机远控及配套管理流程都有对应改动，说明工作已进入实现和体验打磨阶段。[#3292](https://github.com/netease-youdao/LobsterAI/pull/3292) · [#3295](https://github.com/netease-youdao/LobsterAI/pull/3295)
- **桌面与移动共享 DSH 会话行为仍需持续收敛。** 上下文恢复、轮次状态和遥测修复表明迁移后的行为一致性仍是重点。[#3293](https://github.com/netease-youdao/LobsterAI/pull/3293) · [#3300](https://github.com/netease-youdao/LobsterAI/pull/3300)
- **连续追问和中途调整方向可能成为后续补丁重点。** 两项修复已提供复现与验证信息，具备进入近期修复版本的信号，但合并及发布计划未知。[#3291](https://github.com/netease-youdao/LobsterAI/pull/3291) · [#3296](https://github.com/netease-youdao/LobsterAI/pull/3296)

## 7. 用户反馈摘要

**可确认的直接用户痛点只有账号恢复诉求。** [#3290](https://github.com/netease-youdao/LobsterAI/issues/3290) 的标题表明账号禁用阻断了用户访问，但评论正文未提供，无法提炼具体使用场景、处理满意度或维护者回应质量。

PR 中的“调整方向后继续发送”和“任务完成后自动追问”体现了重要使用场景，但这些属于**开发者复现与验证记录，不是用户评论反馈**，不应据此推断社区普遍不满。[#3291](https://github.com/netease-youdao/LobsterAI/pull/3291) · [#3296](https://github.com/netease-youdao/LobsterAI/pull/3296)

## 8. 待处理积压

- **待跟进：账号申诉。** [#3290](https://github.com/netease-youdao/LobsterAI/issues/3290) 尚未关闭，建议确认是否已有有效回复，并引导用户通过私密渠道提交账号核验信息。该 Issue 今日才创建，**不属于长期积压**。
- **长期未响应事项无法评估。** 当前仅提供过去 24 小时记录，缺少历史开放时间与维护者响应数据，不能判断是否存在长期无人处理的重要 Issue 或 PR。[Issues](https://github.com/netease-youdao/LobsterAI/issues) · [Pull requests](https://github.com/netease-youdao/LobsterAI/pulls)
- **发布追踪建议：核实关闭 PR 的去向。** 建议维护者标明关键修复是否合并、进入哪个版本，优先覆盖消息队列和远程交付问题，避免用户误以为“已关闭即已修复上线”。[#3291](https://github.com/netease-youdao/LobsterAI/pull/3291) · [#3296](https://github.com/netease-youdao/LobsterAI/pull/3296) · [#3302](https://github.com/netease-youdao/LobsterAI/pull/3302)

**总体判断：工程响应积极，稳定性仍是观察重点。** 今日改动覆盖了关键执行链路，并出现实机验证和回归测试等积极信号；但新功能落地与运行时迁移后的修复较为密集，仍需通过后续版本验证、实际合并记录及用户反馈确认质量改善是否兑现。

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
**日期：2026-12-04｜统计范围：过去 24 小时**

> **数据口径**：本日报依据所提供的 GitHub 快照整理。条目链接指向 `agentscope-ai/QwenPaw`，下文沿用项目名 CoPaw。PR 的 `CLOSED` 状态不能单独证明已合并；PR 评论数缺失，不参与热度排名。今日无新版本发布，故不设版本发布章节。

## 1. 今日速览

过去 24 小时共有 **4 条 Issue、6 条 PR 更新**，其中 3 条 PR 待合并、3 条已关闭，显示项目保持较活跃的开发节奏，但仅凭单日数据无法判断活跃度趋势。今日重点是 **2.3.1-beta.2 历史会话存储与兼容性问题**：用户报告迁移后存储约膨胀 30 倍，以及旧会话在移动端加载失败，前者已有相关修复 PR 推进（[#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)、[#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060)）。远程访问容错和浏览器截图目录配置也有待合并改进（[#9065](https://github.com/agentscope-ai/QwenPaw/pull/9065)、[#9058](https://github.com/agentscope-ai/QwenPaw/pull/9058)）。整体呈现“**问题暴露与修复并行**”的状态，当前健康度关注点在存量数据升级安全和跨端可用性，尚不能将相关问题视为已解决。

## 2. 项目进展

### 今日已关闭的重要 PR

| PR | 推进内容 | 价值与边界 |
|---|---|---|
| [#9064 历史迁移保留最终状态并回收旧快照](https://github.com/agentscope-ai/QwenPaw/pull/9064) | 新迁移仅保留最终 legacy runtime 边界，避免每个历史轮次重复存储累计 scroll 状态；同时涉及已迁移数据库的旧快照回收 | 直接针对历史迁移存储膨胀，声明保留会话展示与 Recall 历史。**已关闭，是否合并需核实** |
| [#9062 兼容缺少 channel 的请求](https://github.com/agentscope-ai/QwenPaw/pull/9062) | 为 ACP 等未携带 `channel` 字段的请求提供安全默认值，避免构造会话存储身份时触发 `AttributeError` | 改善非标准渠道入口的兼容性。**已关闭，是否合并需核实** |
| [#9066 更新 README 控制台截图](https://github.com/agentscope-ai/QwenPaw/pull/9066) | 将五种语言 README 的旧截图替换为 v2.3.1b3 聊天首页，并提供本地化替代文本 | 改善文档与界面一致性；**截图版本不代表今日发布了该版本** |

### 正在推进的关键工作

- **会话存储结构优化**：[PR #9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) 将 agent revision 改为不可变父链、scroll/seen 增量补丁及共享字段，减少正常对话轮次中累计状态的重复存储，并保留已完成轮次的分叉能力。与 #9064 相比，它进一步覆盖了**后续持续运行时的存储增长**。

**进展判断**：今日已有针对迁移膨胀、持续写入冗余和请求兼容性的具体代码方案，但缺少合并确认、测试结果与修复版本信息，实际用户收益仍待验证。

## 3. 社区热点

已知 Issue 评论量最高为 **2 条**；所有列出条目的 👍 均为 0，尚无明显高热度议题。

1. **历史数据迁移后体积异常——2 条评论**  
   [Issue #9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)：用户报告旧 `history.db` 为 **203 MB**，迁移后 12 个会话数据库合计约 **6.0 GB**，其中单会话约 **5.7 GB**。核心诉求是长期实例升级后的资源成本可控，以及历史数据迁移的可靠性。

2. **云端、多用户部署——2 条评论**  
   [Issue #9059](https://github.com/agentscope-ai/QwenPaw/issues/9059)：用户询问是否提供云端、多用户方案。这反映出超出单用户个人助手的部署需求，但现有描述尚不足以确定其需要托管服务、自托管多用户，还是团队共享能力。

3. **旧会话移动端加载失败、工具卡片跳动——各 1 条评论**  
   [Issue #9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) 关注历史会话可访问性；[Issue #9063](https://github.com/agentscope-ai/QwenPaw/issues/9063) 关注连续工具执行时的阅读稳定性。两者分别指向基础可用性和高频交互体验。

## 4. Bug 与稳定性

以下按潜在影响排序，**非项目官方严重性评级**。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **高** | [#9061：迁移后存储约膨胀 30 倍](https://github.com/agentscope-ai/QwenPaw/issues/9061)。发生于 2.3.1-beta.2 长期实例升级，可能显著增加磁盘压力；未报告数据丢失 | **有相关方案**：[迁移快照优化 #9064](https://github.com/agentscope-ai/QwenPaw/pull/9064) 已关闭；[revision 增量存储 #9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) 待合并。仍需确认落地和回收效果 |
| **高** | [#9060：旧消息 ID 分页返回 HTTP 400 `Invalid history cursor`](https://github.com/agentscope-ai/QwenPaw/issues/9060)。移动端 Platform Web App 提示会话加载失败，同一会话桌面控制台可打开 | **未见明确对应修复 PR**；不能将存储优化等同于游标兼容性修复 |
| **中** | [#9063：工具卡片执行状态切换导致高度跳动](https://github.com/agentscope-ai/QwenPaw/issues/9063)。并行执行多条命令时，聊天内容反复上移 | **未见对应修复 PR**；用户已提供复现步骤及 DOM 定位线索 |

此外，两项防御性修复值得关注：

- [PR #9065](https://github.com/agentscope-ai/QwenPaw/pull/9065)：针对远程访问凭证失效及异常 `NO_PROXY`，拟在 401/403/404 后持续重试、记录握手状态，并调整代理处理；当前待合并。
- [PR #9062](https://github.com/agentscope-ai/QwenPaw/pull/9062)：修复无 `channel` 请求引发的 `AttributeError`；当前仅能确认已关闭。

## 5. 功能请求与路线图信号

- **浏览器截图输出目录可配置：近期落地信号较强。**  
  [PR #9058](https://github.com/agentscope-ai/QwenPaw/pull/9058) 已提交实现，允许配置截图目录，避免动态截图 PNG 混入当前项目源码目录。适用于浏览器自动化、代码工作区与产物隔离场景；仍待合并，不能保证进入下一版本。

- **云端、多用户：需求明确，实施信号不足。**  
  [Issue #9059](https://github.com/agentscope-ai/QwenPaw/issues/9059) 尚无本批数据内的对应 PR 或维护者承诺，不能据此判断已进入路线图。

- **存储效率与长期运行成本：当前最强工程方向。**  
  [PR #9064](https://github.com/agentscope-ai/QwenPaw/pull/9064) 和 [PR #9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) 分别处理迁移快照和后续 revision 冗余，表明工作已从单点修补延伸到存储结构优化。

## 6. 用户反馈摘要

**所给数据不包含评论正文，以下仅提炼 Issue 描述，不能代表评论区共识或总体满意度。**

- **长期实例用户重视升级后的资源可控性**：历史资产累积后，一次迁移即可放大磁盘占用，影响持续运行信心（[#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)）。
- **移动端用户需要与桌面一致的历史访问能力**：桌面可打开而移动端失败，说明跨端兼容性是实际使用痛点（[#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060)）。
- **工具密集型用户在意视觉稳定性**：多命令连续执行时，卡片尺寸变化会干扰阅读与进度追踪（[#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063)）。
- **存在云端、多用户使用诉求**：但尚需进一步澄清部署形态与用户隔离要求（[#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059)）。

本批数据没有明确正向评价，**不宜据此推断整体满意度偏低**。

## 7. 待处理积压与维护提醒

**无法识别长期未响应积压**：本批条目均创建于 2026-12-04，缺少更早记录及维护者响应明细。建议优先跟踪：

1. **确认存储修复闭环**：核实 [#9064](https://github.com/agentscope-ai/QwenPaw/pull/9064) 是否合并、推进 [#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)，并用 [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) 的长期实例验证体积、历史展示和分叉能力。
2. **明确旧游标兼容性负责人**：[Issue #9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) 尚无明确修复映射，应独立跟踪。
3. **补齐修复发布说明**：对 [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) 涉及的升级场景，说明修复版本、备份建议、回收机制及是否需要手动操作。
4. **明确体验问题与部署需求的处置方向**：为 [#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063) 安排复现验证，并对 [#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059) 给出现有能力边界。

**结论：今日修复推进较集中，但“代码方案出现”尚未转化为“用户侧问题关闭”。下一观察重点是历史存储修复的实际效果、移动端会话恢复，以及待合并 PR 的交付状态。**

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-04**  
项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

> **数据范围**：过去 24 小时更新的 1 条 Issue、50 条 PR；仅提供其中 20 条 PR 的详情。PR 评论数均为 `undefined`，无法据此判断讨论热度；5 条“已合并/关闭”PR 未提供明细，不能区分合并与直接关闭。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **50 条 PR 更新、1 条新开/活跃 Issue**，代码贡献活跃度较高；其中 45 条 PR 仍待合并，占本次更新 PR 的 **90%**。可见工作主要围绕**结构化工具调用历史、多模态附件传递、Provider 适配与运行时职责收敛**展开，体现出强化智能体执行链路一致性的方向。稳定性方面，新增一条 Discord/Matrix 多消息模式缺失工具调用前说明文字的 S2 问题，但报告针对的是尚未合并的分支，不能认定为正式版本回归。今日无新版本发布；大量改动仍在评审阶段，**提交活跃度高，但实际交付进展尚需合并记录确认**。  
相关：[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls) · [问题 #12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998)

## 2. 项目进展

### 已合并/关闭：有数量，缺少内容核验

汇总显示今日有 **5 条 PR 已合并或关闭**，但未提供编号、状态细分和改动摘要，因此无法列出已落地主功能，也不能将下述待合并工作计为已交付。  
相关：[已关闭 PR](https://github.com/zeroclaw-labs/zeroclaw/pulls?q=is%3Apr+is%3Aclosed)

### 待合并工作的三条主线

| 主线 | 今日可见进展 | 意义与当前状态 |
|---|---|---|
| **工具调用与历史一致性** | 保留结构化原生历史、统一缺失工具调用 ID 的生成时机、移除旧 dispatcher 路径；在文本协议边界转换结构化工具信息 | 有望减少工具调用、执行结果与历史回放之间的信息失配。均为 OPEN，尚未确认落地。[#13043](https://github.com/zeroclaw-labs/zeroclaw/pull/13043) · [#13041](https://github.com/zeroclaw-labs/zeroclaw/pull/13041) · [#13042](https://github.com/zeroclaw-labs/zeroclaw/pull/13042) · [#13044](https://github.com/zeroclaw-labs/zeroclaw/pull/13044) |
| **多模态数据显式化** | 以 `ChatMessage.attachments` 为媒体引用的权威来源，并贯通原生 Provider、Compatible/OpenRouter 与 ACP CLI 请求 | 减少从正文扫描媒体引用的依赖，提升正文与附件边界的清晰度。均为 OPEN。[#13037](https://github.com/zeroclaw-labs/zeroclaw/pull/13037) · [#13038](https://github.com/zeroclaw-labs/zeroclaw/pull/13038) · [#13039](https://github.com/zeroclaw-labs/zeroclaw/pull/13039) · [#13040](https://github.com/zeroclaw-labs/zeroclaw/pull/13040) |
| **基础设施解耦** | 将 cron 表达式规范化迁出 runtime，解除 `security -> sop` 方向依赖环 | 更偏向可维护性与模块边界治理，而非新增终端用户能力。均为 OPEN。[#13035](https://github.com/zeroclaw-labs/zeroclaw/pull/13035) · [#13031](https://github.com/zeroclaw-labs/zeroclaw/pull/13031) |

**进展判断**：今日可见贡献集中在底层一致性建设，覆盖面较广；但在缺少合并明细和测试结果的情况下，不宜量化为“已完成多少功能”。

## 3. 社区热点

**无法可靠评选“评论最多”或“反应最多”条目**：已展示 PR 的评论数全部缺失、👍 均为 0；唯一 Issue 为 0 评论、0 👍。以下按改动集中度和潜在影响列出关注点，而非讨论热度排名。

- **工具历史结构化是最集中的工程议题。** NiuBlibing 提交的多条 PR 同时涉及工具身份、失败结果、历史回放和文本协议投影，反映出跨 Provider 保持工具语义一致的工程诉求。[#13041](https://github.com/zeroclaw-labs/zeroclaw/pull/13041) · [#13043](https://github.com/zeroclaw-labs/zeroclaw/pull/13043) · [#13028](https://github.com/zeroclaw-labs/zeroclaw/pull/13028)
- **多消息渠道需要保留执行过程可见性。** Discord/Matrix 问题指出，工具调用前的说明文字被丢弃；背后的需求不只是获得最终答案，还包括了解助手准备执行什么操作。[#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998)
- **安装体验需要与实际构建能力一致。** 两条待合并 PR 均针对无 gateway 构建仍出现浏览器设置引导的问题，显示首次使用路径是当前体验治理点；两者范围相近，值得协调重叠部分。[#13029](https://github.com/zeroclaw-labs/zeroclaw/pull/13029) · [#13030](https://github.com/zeroclaw-labs/zeroclaw/pull/13030)

## 4. Bug 与稳定性

以下优先列出唯一明确标注严重级别的问题；其余来自修复 PR 摘要，**未给出官方严重级别，亦不代表今日新增用户报告**。

| 优先级/类别 | 问题与影响 | Fix 状态 |
|---|---|---|
| **S2：行为降级** | Discord、Matrix 在 `stream_mode = "multi_message"` 下丢失工具调用前说明文字。报告针对未合并的 #12992 分支头 `4193c3f989`，正式版本是否受影响未获证实。[#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998) | 提供的数据中未见对应 fix PR；[#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992) 是关联改动，不应视为修复 |
| **执行语义，未分级** | 缺失工具调用 ID 需要统一补齐，确保解析、事件、执行和历史使用同一身份。[#13041](https://github.com/zeroclaw-labs/zeroclaw/pull/13041) | Fix PR OPEN |
| **失败状态传递，未分级** | Anthropic 工具结果请求需依据显式执行结果设置 `is_error`，并保留重复结果中的已知失败状态。[#13028](https://github.com/zeroclaw-labs/zeroclaw/pull/13028) | Fix PR OPEN |
| **记忆检索，未分级** | PostgreSQL 日期过滤存在参数类型错误；SQLite 无限量召回存在候选数溢出及 LIMIT 边界问题。[#13026](https://github.com/zeroclaw-labs/zeroclaw/pull/13026) · [#13025](https://github.com/zeroclaw-labs/zeroclaw/pull/13025) | 两条 Fix PR 均 OPEN |
| **升级决策，未分级** | 版本比较需遵循 SemVer 优先级，防止稳定版转向预发布版时绕过降级所需的 `--force`。[#13033](https://github.com/zeroclaw-labs/zeroclaw/pull/13033) | Fix PR OPEN |
| **界面与资源清理，未分级** | 定时任务删除失败影响页面可用性；长路径裁剪可能切断 UTF-8 字符；断连时部分剪贴板临时文件清理滞后。[#13034](https://github.com/zeroclaw-labs/zeroclaw/pull/13034) · [#13027](https://github.com/zeroclaw-labs/zeroclaw/pull/13027) · [#13032](https://github.com/zeroclaw-labs/zeroclaw/pull/13032) | 三条 Fix PR 均 OPEN |

**稳定性观察**：修复覆盖执行语义、检索边界和异常恢复，方向积极；但尚无足够证据确认修复已进入主分支。当前数据也不足以判断生产环境崩溃率或整体故障趋势。

## 5. 功能请求与路线图信号

今日唯一 Issue 为 Bug，**未见明确的新功能请求**。从待合并 PR 可观察到以下方向，但不应等同于官方版本承诺：

- **跨 Provider 的统一消息模型**：结构化历史、显式附件和边界投影形成连续改动，可能成为后续版本的重要底层改进。[#13036](https://github.com/zeroclaw-labs/zeroclaw/pull/13036) · [#13037](https://github.com/zeroclaw-labs/zeroclaw/pull/13037) · [#13043](https://github.com/zeroclaw-labs/zeroclaw/pull/13043)
- **按构建能力提供首次设置路径**：gateway、仅 CLI 和 kernel 构建对应不同引导，有望减少功能不可用造成的困惑。[#13029](https://github.com/zeroclaw-labs/zeroclaw/pull/13029) · [#13030](https://github.com/zeroclaw-labs/zeroclaw/pull/13030)
- **现有能力的可靠性优先于新增功能**：记忆检索、定时任务和更新器均有定向修复候选，但下一版本是否收录仍待合并及发布记录确认。[#13025](https://github.com/zeroclaw-labs/zeroclaw/pull/13025) · [#13034](https://github.com/zeroclaw-labs/zeroclaw/pull/13034) · [#13033](https://github.com/zeroclaw-labs/zeroclaw/pull/13033)

## 6. 用户反馈摘要

可直接归因于 Issue 报告的反馈只有一项：

- **场景**：通过 Discord 或 Matrix，以多消息模式与助手交互。
- **痛点**：工具调用前的说明文字未发送，交互过程的信息不完整。
- **反馈边界**：该 Issue 尚无评论，不能推断影响用户规模、社区共识或总体满意度；其他 PR 摘要体现的是贡献者识别的改进点，而非可核验的用户评论。  
  来源：[#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998)

## 7. 待处理积压与维护者关注事项

**无法识别长期未响应积压**：所展示条目均为当天创建和更新，缺少历史等待时间及维护者响应数据。45 条待合并仅代表本次活跃样本，不是仓库全部积压。

建议优先关注：

1. **合并前处理已报告的渠道回归**：核实 #12992 对 Discord/Matrix 多消息模式的影响，并覆盖工具调用前说明文字的发送路径。[#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998) · [#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992)
2. **协调跨运行时与 Provider 的评审、集成顺序**：多个大范围改动同时涉及消息结构、回放和请求构建，建议联合验证工具 ID、失败状态及附件是否端到端保留。[#13041](https://github.com/zeroclaw-labs/zeroclaw/pull/13041) · [#13043](https://github.com/zeroclaw-labs/zeroclaw/pull/13043) · [#13038](https://github.com/zeroclaw-labs/zeroclaw/pull/13038)
3. **协调安装脚本修复的重叠范围**：明确两条相近 PR 的取舍或拆分，降低重复评审和合并冲突成本。[#13029](https://github.com/zeroclaw-labs/zeroclaw/pull/13029) · [#13030](https://github.com/zeroclaw-labs/zeroclaw/pull/13030)

**健康度结论**：ZeroClaw 今日呈现较高的代码贡献活跃度，且修复重点贴近智能体执行可靠性。主要观察点是大范围待合并改动的集成质量与评审消化能力；现有数据不足以评价长期积压、社区响应速度或已发布版本的稳定性变化。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*