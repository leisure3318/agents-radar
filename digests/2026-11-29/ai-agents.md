# OpenClaw 生态日报 2026-11-29

> Issues: 27 | PRs: 84 | 覆盖项目: 13 个 | 生成时间: 2026-11-29 02:51 UTC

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
**日期：2026-11-29**  
项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据口径**：依据所提供的过去 24 小时更新汇总及明细。PR 仅展示部分记录，且评论数均为 `undefined`；Issue 未提供评论正文。下文区分“用户报告”“修复提案”“已关闭”，不将关闭自动视为已合并或已修复。

## 1. 今日速览

- **开发活跃度高**：过去 24 小时有 **27 条 Issue 更新、84 条 PR 更新、1 个版本发布**；其中 Issue 新开/活跃 24 条、关闭 3 条，PR 待合并 65 条、合并/关闭 19 条。[项目动态](https://github.com/openclaw/openclaw/activity)
- 工作重点集中在 **Gateway 重启恢复、消息交付、会话状态一致性、工具权限及自动化体验**，可见 PR 以修复和工程维护为主。[代表 PR：#207617](https://github.com/openclaw/openclaw/pull/207617)
- 稳定性压力仍较明显：出现 **1 条 P0、3 条 P1** 的开放问题，涉及 macOS 更新无法激活、iMessage 重复分发、Telegram 压缩后无法回复，以及旧版本会话生命周期阻塞。[P0 #207878](https://github.com/openclaw/openclaw/issues/207878)
- **健康度判断：贡献与修复响应活跃，但高优先级问题尚未收敛。** 两条涉及工具限制与插件守卫的安全边界报告仍待评审，不能视为已确认漏洞。[#207904](https://github.com/openclaw/openclaw/issues/207904)、[#207906](https://github.com/openclaw/openclaw/issues/207906)

## 2. 版本发布

### [v2026.11.11 — openclaw 2026.11.11](https://github.com/openclaw/openclaw/releases/tag/v2026.11.11)

| 项目 | 已知信息 |
|---|---|
| 发布规模 | **134 commits、100 pull requests、40 contributors** |
| 发布说明 | 声明 Release notes 与 Changelog 内容相同、呈现格式不同 |
| 具体更新 | 所给正文被截断，无法核实功能和修复清单 |
| 破坏性变更 | **资料未提供，不能判定为“无”** |
| 迁移步骤 | **资料未提供，需查看完整发布说明** |

**升级注意事项：**

- macOS 托管 Gateway 用户应关注候选版本验证通过、但激活失败并继续运行旧版本的报告；升级后建议核实实际运行版本，而不只检查更新命令结果。[#207878](https://github.com/openclaw/openclaw/issues/207878)
- 使用 iMessage、Telegram＋Ollama 的用户，应重点回归消息重复处理与自动压缩后的回复流程。当前数据**不能证明 v2026.11.11 已修复这些问题**。[#207850](https://github.com/openclaw/openclaw/issues/207850)、[#207555](https://github.com/openclaw/openclaw/issues/207555)

## 3. 项目进展

### 已关闭的重要 PR

以下记录状态为 `CLOSED`，**缺少 merged 字段，不能确认已进入主分支**。

| PR | 推进内容 | 实际意义 |
|---|---|---|
| [#207859](https://github.com/openclaw/openclaw/pull/207859) | 修正 Activity 测试在纽约夏令时切换下的午夜刷新断言 | 减少跨时区测试误报；对应 Issue [#207856](https://github.com/openclaw/openclaw/issues/207856) 也已关闭 |
| [#207887](https://github.com/openclaw/openclaw/pull/207887) | 在 Devices 中区分主机规则与 Gateway 命令默认策略 | 避免用户将主机侧“Full”误认为 Gateway 已允许命令 |
| [#207888](https://github.com/openclaw/openclaw/pull/207888) | 修正配对连接导致的 Stop 恢复 CI 检查失败 | 改善端到端测试可信度，并非直接证明 Stop 运行时存在缺陷 |

### 仍在推进的关键修复

- **恢复链路**：Gateway 重启后回收托管 Codex worker 的最终回复；避免失联子任务被错误标为已完成，从而触发重复工作。[#207617](https://github.com/openclaw/openclaw/pull/207617)、[#207713](https://github.com/openclaw/openclaw/pull/207713)
- **资源与成本**：减少大型工具目录准备阶段的 CPU、内存开销；修正 Claude CLI 用量漏计及系统提示变化引发的整段对话重新缓存。[#207900](https://github.com/openclaw/openclaw/pull/207900)、[#207908](https://github.com/openclaw/openclaw/pull/207908)、[#207765](https://github.com/openclaw/openclaw/pull/207765)
- **自动化与权限体验**：克隆自动化时保留脚本及相关配置，修改 Agent 设置时保留继承的工具权限。[#207877](https://github.com/openclaw/openclaw/pull/207877)、[#207884](https://github.com/openclaw/openclaw/pull/207884)

**进展判断**：今日可见工作有助于降低误报、重复执行和配置误解，但关键恢复类 PR 仍开放，尚不足以判断核心可靠性问题已被解决。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **5 条**，全部点赞为 **0**；PR 评论数缺失，因此这里的“热点”反映相对讨论量，而非广泛社区共识。

| 热点 | 互动 | 背后诉求 |
|---|---:|---|
| [iMessage 每条私信被分发两次 #207850](https://github.com/openclaw/openclaw/issues/207850) | 5 条评论 | 用户需要一次输入对应一次可靠响应，内部会话冲突不应以额外错误消息暴露给联系人 |
| [Telegram 在自动压缩后仍拒绝回复 #207555](https://github.com/openclaw/openclaw/issues/207555) | 3 条评论 | 本地模型、较小上下文窗口下，压缩应真正恢复对话能力 |
| [worktree 清理使 Gateway suspend 长时间 busy #207752](https://github.com/openclaw/openclaw/issues/207752) | 2 条评论 | 后台维护不应长时间阻碍管理操作，尤其是在主机 I/O 紧张时 |

另一个值得关注的技术议题是：**配置限制究竟约束某个工具，还是约束最终行为**。两条相关报告暴露出用户对权限语义和跨工具一致性的期待，需维护者明确设计边界。[#207904](https://github.com/openclaw/openclaw/issues/207904)、[#207906](https://github.com/openclaw/openclaw/issues/207906)

## 5. Bug 与稳定性

按所给优先级排列；“未见 fix PR”仅指当前明细中未提供，不代表仓库中不存在。

| 严重度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P0** | macOS 托管 Gateway 更新激活失败，旧版本继续运行。[#207878](https://github.com/openclaw/openclaw/issues/207878) | 未见 fix PR；待维护者审查 |
| **P1** | iMessage 同一 GUID 重复分发，首个执行被中止并向用户发送冲突提示。[#207850](https://github.com/openclaw/openclaw/issues/207850) | 未见 fix PR；待补充信息 |
| **P1** | Telegram＋32K Ollama 上下文自动压缩后，历史估算从 29,532 降至 1,114 tokens，仍无法回复。[#207555](https://github.com/openclaw/openclaw/issues/207555) | 未见 fix PR；待补充信息 |
| **P1** | 2026.9.37 会话生命周期操作在 WAL checkpoint 阻塞后长期不结束，后续操作排队且 abort 无效。[#207852](https://github.com/openclaw/openclaw/issues/207852) | 未见 fix PR；旧版本报告，当前版本适用性待核实 |
| **P2／安全待评审** | 守卫插件加载失败仅告警；只读会话可通过 `sessions_send` 委派工作。[#207906](https://github.com/openclaw/openclaw/issues/207906) | 未见 fix PR；需产品与安全评审 |
| **P2／安全待评审** | 多项限制仅绑定具名工具，报告称可经 exec、MCP 或插件工具实现同类动作。[#207904](https://github.com/openclaw/openclaw/issues/207904) | 未见 fix PR；需补充信息与安全评审 |
| **P2** | Code Mode 执行后遇到主模型过载，因重放安全限制无法进入模型 fallback。[#207895](https://github.com/openclaw/openclaw/issues/207895) | 标记为修复方向清晰、可排队；未见 fix PR |
| **P2** | SQLite 备份超过 180 秒归档期限；缓存淘汰缺索引导致写锁占用数十秒。[#207725](https://github.com/openclaw/openclaw/issues/207725)、[#207778](https://github.com/openclaw/openclaw/issues/207778) | 均标记可排队修复；未见 fix PR |
| **P2** | Claude CLI 通过 `message(final: true)` 回复时整轮用量计为 0。[#207907](https://github.com/openclaw/openclaw/issues/207907) | 已有开放 PR [#207908](https://github.com/openclaw/openclaw/pull/207908)，仍需验证证据 |
| **P2** | Workboard Sessions 错误提示指向默认目录中不可用的恢复工具。[#207903](https://github.com/openclaw/openclaw/issues/207903) | 已有开放 PR [#207905](https://github.com/openclaw/openclaw/pull/207905)，等待维护者 |

**其他观察项：**

- 一次性自动化删除、重建后运行历史不可达；等待自动化唤醒时聊天界面缺少“仍有待办”信号。[#207835](https://github.com/openclaw/openclaw/issues/207835)、[#207836](https://github.com/openclaw/openclaw/issues/207836)
- macOS 临时路径别名导致 coverage scratch 无法过期清理，可能形成磁盘维护负担。[#207914](https://github.com/openclaw/openclaw/issues/207914)
- Telegram DM topics 重复注入历史、Memory Dreaming 重复及递归产物问题已关闭，但未提供关闭原因或修复落点。[#207657](https://github.com/openclaw/openclaw/issues/207657)、[#207771](https://github.com/openclaw/openclaw/issues/207771)

## 6. 功能请求与路线图信号

| 需求 | 用户价值 | 近期信号 |
|---|---|---|
| [iOS／Android 按项目分组会话 #207902](https://github.com/openclaw/openclaw/issues/207902) | 与 Web 端保持一致，便于多仓库、多工作区切换 | 待产品决策，未见对应实现 PR |
| [Android 麦克风持续监听至 Send／Stop #207899](https://github.com/openclaw/openclaw/issues/207899) | 避免思考停顿被当作讲话结束 | 待现场复现与产品决策 |
| [Memory Wiki 允许 Agent 注册 Markdown 来源 #207840](https://github.com/openclaw/openclaw/issues/207840) | 打通“生成草稿—登记来源—引用”的自主知识工作流 | 未见实现 PR，仍属提案 |
| [WhatsApp 原分辨率图片发送 #207857](https://github.com/openclaw/openclaw/issues/207857) | 避免长边超过 2048 px 的图片被强制降采样 | 待产品决策 |
| [插件延迟摘要按聊天当前模型与账户运行并返回回执 #207804](https://github.com/openclaw/openclaw/issues/207804) | 支持可追踪、路由一致的后台轻量工作 | 未见实现 PR |

**更接近交付的改动**是已有开放 PR 的体验完善：向已打开的 Home Agent 发送选中文本、删除空默认 Workboard、修正文档中沙箱不可用的 CLI 指令。它们比尚待产品决策的需求更接近下一轮交付，但**没有下一版本纳入承诺**。[#207773](https://github.com/openclaw/openclaw/pull/207773)、[#207909](https://github.com/openclaw/openclaw/pull/207909)、[#207871](https://github.com/openclaw/openclaw/pull/207871)

## 7. 用户反馈摘要

**说明：未提供评论正文，以下从 Issue 描述提炼，不虚构评论观点或满意度。**

- **长期自主运行需要可信的状态反馈。** 用户不仅关心任务是否执行，还需要知道“等待调度”“失联”“已结束”分别意味着什么，否则容易将仍有工作待执行的会话误认为已停止。[#207836](https://github.com/openclaw/openclaw/issues/207836)、[相关修复 #207713](https://github.com/openclaw/openclaw/pull/207713)
- **本地模型和成本敏感场景需要准确上下文与用量。** 压缩后不能回复、用量计为零、自动化引发全量重新缓存，分别影响可用性、预算判断与执行效率。[#207555](https://github.com/openclaw/openclaw/issues/207555)、[#207907](https://github.com/openclaw/openclaw/issues/207907)、[#207642](https://github.com/openclaw/openclaw/issues/207642)
- **“可自主完成”仍受工具缺口影响。** 沙箱 Agent 被文档引导使用不存在的主机 CLI，Memory Wiki 草稿也需操作者手动登记，暴露出端到端工作流断点。[#207845](https://github.com/openclaw/openclaw/issues/207845)、[#207840](https://github.com/openclaw/openclaw/issues/207840)
- **移动端用户期待更少打断、更强组织能力。** 麦克风提前结束和项目分组缺失，分别影响长语音输入与多项目检索。[#207899](https://github.com/openclaw/openclaw/issues/207899)、[#207902](https://github.com/openclaw/openclaw/issues/207902)

## 8. 待处理积压

**无法据此识别“长期未响应”事项**：可见 Issue 均创建于 11 月 28—29 日，且没有维护者回复时间。以下是应优先跟进的开放队列，而非已证实的长期积压。

1. **优先确认 P0 更新激活失败的范围与恢复路径。** 应补齐日志、受影响 LaunchAgent 状态及稳定复现条件。[#207878](https://github.com/openclaw/openclaw/issues/207878)
2. **为三条 P1 建立明确分诊结论。** 区分当前版本回归、特定渠道问题与旧版本历史缺陷，避免统一按同一风险处理。[#207850](https://github.com/openclaw/openclaw/issues/207850)、[#207555](https://github.com/openclaw/openclaw/issues/207555)、[#207852](https://github.com/openclaw/openclaw/issues/207852)
3. **完成安全语义裁定。** 明确只读、工具审批、插件加载失败是否应跨工具强制执行，以及哪些场景应失败即拒绝。[#207904](https://github.com/openclaw/openclaw/issues/207904)、[#207906](https://github.com/openclaw/openclaw/issues/207906)
4. **推进已有实现的短链路修复。** Workboard 引导 PR 等待维护者，用量修复和沙箱模板修复仍需证据验证，可优先完成闭环。[#207905](https://github.com/openclaw/openclaw/pull/207905)、[#207908](https://github.com/openclaw/openclaw/pull/207908)、[#207871](https://github.com/openclaw/openclaw/pull/207871)
5. **关注规模化使用下的数据库维护成本。** 归档超时、缓存淘汰持锁与后台清理阻塞共同提示：长时运行和大数据量场景需要持续性能回归。[#207725](https://github.com/openclaw/openclaw/issues/207725)、[#207778](https://github.com/openclaw/openclaw/issues/207778)、[#207752](https://github.com/openclaw/openclaw/issues/207752)

**总结：今日最强的积极信号是修复提案覆盖面广，部分问题已形成当日 Issue—PR 配对；最大风险则是更新、消息与会话恢复等关键链路仍有高优先级开放报告。短期项目健康度的改善，应以这些问题的验证、合并与发布闭环为准，而不是仅看 PR 数量。**

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-11-29｜依据：所提供的过去 24 小时社区动态**

> **口径说明**：Issue、PR 数均为窗口内更新条目数，不等于新增数；`CLOSED` 不自动代表已合并或已修复。部分项目仅提供部分明细，健康度评价仅针对当前可见信号，不代表长期维护水平。NanoClaw、CoPaw 的项目入口与条目仓库路径存在差异，本文沿用原始资料，不推断迁移或更名。

## 1. 生态全景

个人 AI 助手开源生态的可见工作重心，正从“增加工具与渠道”转向**长期运行可靠性、跨工具权限一致性及任务状态可信度**。OpenClaw 与 Hermes Agent 占据本窗口绝大多数开发活动，但两者均面临修复供给活跃、验证与发布闭环仍不足的情况。ZeroClaw 出现集中安全整改提交，PicoClaw、IronClaw 则新增权限边界报告，说明安全约束的实际覆盖范围正在接受更细致的审视。与此同时，上下文压缩、多智能体记忆隔离、凭据接入和 Windows 兼容性，成为多个项目共同暴露的工程难点。**当前不宜仅凭 PR 数或单日无活动判断成熟度，真正值得追踪的是问题能否完成复现、测试、合并和发布。**

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当前窗口健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 27 | 84 | 1：`v2026.11.11` | 修复覆盖面广；1 条 P0、3 条 P1 开放报告，关键链路尚待收敛 |
| **Hermes Agent** | 50 | 50 | 1：`v0.23.5` Canary，11 月 28 日发布 | 贡献活跃；桌面、Gateway、安全一致性与跨平台验证压力较大 |
| **ZeroClaw** | 1 | 10 | 无 | 安全与数据隔离修复集中提交，尚无合并交付；贡献来源较集中 |
| **CoPaw** | 4 | 1 | 无 | 配置热重载与 Windows 问题集中暴露；上下文隔离修复待审 |
| **NanoBot** | 3 | 0 | 无 | 工具调用兼容性与附件语义问题待分诊，暂无可见修复提交 |
| **PicoClaw** | 2 | 1 | 无 | 两组安全边界报告待确认；唯一 PR 为本地化修复 |
| **NanoClaw** | 1 | 2 | 无 | 消息状态修复和镜像维护持续推进，但均未合并 |
| **IronClaw** | 1 | 0 | 无 | 新增跨工具路径限制报告，尚无可见处理闭环 |
| NullClaw | 0 | 0 | 无 | 窗口内无活动，无法评价长期维护状态 |
| LobsterAI | 0 | 0 | 无 | 同上 |
| TinyClaw | 0 | 0 | 无 | 同上 |
| Moltis | 0 | 0 | 无 | 同上 |
| ZeptoClaw | 0 | 0 | 无 | 同上 |

**汇总观察：**13 个项目合计 **89 条 Issue 更新、148 条 PR 更新、2 个发布记录**。OpenClaw 与 Hermes Agent 合计贡献约 **87% 的 Issue 更新、91% 的 PR 更新**；这是本窗口的活动集中度，**不是用户份额或社区规模份额**。

## 3. OpenClaw 在生态中的定位

### 优势：产品覆盖较广，修复供给较强

- **本窗口 PR 活动最多**：84 条，高于 Hermes Agent 的 50 条；但 Issue 更新少于 Hermes，不能简单等同于整体社区更大。
- **个人助手产品链路覆盖较广**：可见议题横跨 Gateway、消息渠道、移动端、Workboard、自动化、Memory Wiki、本地模型与模型 CLI，用于多渠道、长时运行场景的产品特征明显。
- **已有一定协作广度证据**：发布记录披露 **134 commits、100 PR、40 contributors**。该数字属于该次发布，不是过去 24 小时统计，但比单纯 PR 数更能支持协作参与度判断。
- **部分问题能迅速形成修复候选**：例如 Claude CLI 用量漏计、Workboard 恢复引导已有对应开放 PR，体现出较强修复供给能力。

### 技术路线差异：集成面广，也带来更长的一致性链路

OpenClaw 当前的主要挑战不是单个工具是否可用，而是 **Gateway、worker、会话、消息交付和权限配置之间能否保持一致**。重启后最终回复回收、失联子任务状态、自动化配置继承等修复，都反映出平台化编排的工程复杂度。

相比之下：

- **Hermes Agent**：同样覆盖较广，但本窗口更突出 Desktop、多 profile、平台插件生命周期及凭据恢复。
- **NanoBot**：反馈更聚焦模型协议兼容、输入语义和默认约定可选化。
- **ZeroClaw**：本窗口更突出网关安全默认值、请求校验、插件信任与存储隔离。
- **PicoClaw、IronClaw**：主要可见信号是工具边界是否与用户理解、文档承诺一致。

**定位结论：**OpenClaw 是本窗口中**集成范围较广、工程活动最密集的项目之一**，但尚无依据称其可靠性领先。P0 更新激活失败与消息、会话恢复问题，是技术选型时比功能数量更应优先验证的事项。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **跨工具权限一致性** | OpenClaw、Hermes、PicoClaw、IronClaw、ZeroClaw | 文件工具受限后，Shell、MCP、插件、API 或委派路径是否仍能执行同类动作；限制究竟约束工具还是最终行为 |
| **长期任务恢复与状态可信度** | OpenClaw、Hermes、NanoClaw、CoPaw | 重启后找回结果、取消不永久挂起、发送失败不记为送达、配置保存成功不掩盖运行态未更新 |
| **上下文压缩与工具协议正确性** | OpenClaw、NanoBot、Hermes、ZeroClaw | 压缩后继续回复、保留合法工具消息结构、避免旧任务重新激活、正确解析流式调用与结束标签 |
| **多智能体状态与记忆隔离** | OpenClaw、Hermes、CoPaw、ZeroClaw | 子任务状态不误判、派生轮次不继承错误执行上下文、记忆删除不跨 agent、替代结果持久化生效 |
| **凭据治理与人在回路** | Hermes、NanoClaw；ZeroClaw 涉及相关授权默认值 | 外部 Vault 复用、减少重复登记、凭据锁定时请求解锁并恢复、缺少密钥时拒绝请求 |
| **跨平台与多入口一致性** | OpenClaw、Hermes、CoPaw、ZeroClaw | 更新后实际运行版本正确，CLI/Desktop/API 行为一致，Windows 测试可靠，前端配对规则匹配后端 |
| **长期资源与成本治理** | OpenClaw、Hermes | SQLite 持锁与归档、后台清理、隐藏窗口资源占用、临时 agent 配额、用量与缓存成本准确计量 |

其中，**安全边界报告多数仍待复现或设计裁定**。多个项目出现相似议题，并不能证明其具有相同根因，也不能据此认定存在同一类已确认漏洞。

## 5. 差异化定位分析

以下为从本窗口议题推导的产品侧重与适配人群，不替代完整架构评估。

| 项目 | 可见功能侧重 | 更相关的目标用户/场景 | 架构与工程特征 |
|---|---|---|---|
| **OpenClaw** | 多渠道助手、自动化、工作区、移动端与知识工作流 | 多项目、多渠道、长时运行的个人助手用户 | Gateway 与托管 worker、会话、权限及消息路由协同；集成面较广 |
| **Hermes Agent** | Desktop、远程桌面、多 profile、平台插件、凭据工作流 | 桌面使用与自托管并重、需要远程操作的用户 | Gateway、插件、profile 与多入口协同，启动和生命周期管理突出 |
| **NanoBot** | 模型工具调用、WebUI/TUI 输入、约定可配置 | 跨模型使用、偏好精简行为与显式配置的用户 | 工具消息组装、上下文压缩和文件约定加载是当前关键接口 |
| **PicoClaw** | 工具访问边界与界面完善 | 需要清楚理解工作区保护范围的部署者 | 文件、exec、MCP 等入口的防护覆盖需澄清 |
| **NanoClaw** | WhatsApp 交付、凭据网关、运行镜像 | 消息自动化、希望复用组织密钥设施的用户 | 宿主交付状态、重连队列、agent 镜像与 OneCLI 衔接 |
| **IronClaw** | Shell 与文件工具权限语义 | 需要明确本地文件写入范围的用户 | 工具局部路径限制与 Shell 执行权限的关系待明确 |
| **CoPaw** | Code Mode、子智能体、渠道配置、Windows 桌面 | Windows 桌面用户及脚本化多智能体开发者 | 进程内执行上下文隔离与配置运行态一致性是当前重点 |
| **ZeroClaw** | 网关安全、插件信任、多后端记忆 | 重视安全配置和多智能体数据隔离的自托管开发者 | 涉及 Rust/组件反序列化路径，以及 Postgres、SQLite 和 Turso 草案 |

NullClaw、LobsterAI、TinyClaw、Moltis、ZeptoClaw 本窗口没有足够信息，**不宜据此补全其功能定位或架构优劣**。

## 6. 社区热度与成熟度

### 活跃度分层

1. **高密度迭代：OpenClaw、Hermes Agent**  
   功能完善与稳定性修补并行，已有较多真实部署问题进入队列。当前关键约束更像是评审、回归与交付验证，而非缺少贡献。

2. **集中质量整改：ZeroClaw**  
   10 条 PR 中 9 条为修复类，但 8 条来自同一贡献者，应视为集中整改批次，不能直接推断贡献者网络已扩大。

3. **低量反馈与定向维护：CoPaw、NanoBot、PicoClaw、NanoClaw、IronClaw**  
   可见问题较具体，但代码交付样本少；后续维护者确认、测试覆盖与关联 PR 比活动总量更有判断价值。

4. **单日静默：其余五个项目**  
   只能说明窗口内无活动，不足以判定停滞或失去维护。

### 热度不等于成熟度

本批数据最高可见 Issue 评论数仅 **5 条**，展示条目点赞普遍为 0，PR 评论数据又不完整，因此更适合评价**工程活动强度**，不适合制作社区人气榜。

同样，“质量巩固”是当前工作重心，不代表项目已进入稳定成熟阶段。OpenClaw、Hermes 的高活动量既体现修复能力，也暴露较大的兼容性与可靠性压力；成熟度应以**关闭原因、合并证据、发布归属和用户侧验证**衡量。

## 7. 值得关注的趋势信号

### ① 权限控制正在从“工具开关”转向“行为边界”
跨 Shell、MCP、插件、API、子智能体的约束一致性反复出现。开发者应明确区分提示性限制、工具级检查和操作系统级隔离，避免将局部规则描述为全局安全保证。

参考：[OpenClaw #207904](https://github.com/openclaw/openclaw/issues/207904)、[IronClaw #8175](https://github.com/nearai/ironclaw/issues/8175)。

### ② “成功但未生效”成为智能体可靠性的重要风险
消息实际未发送、配置未加载、记忆未替代、更新后仍运行旧版本，都说明接口成功不等于用户目标达成。状态模型应区分**已接受、已执行、已持久化、已交付、已验证**，并提供可核查的回执。

参考：[NanoClaw #4587](https://github.com/nanocoai/nanoclaw/pull/4587)、[CoPaw #8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)。

### ③ 上下文压缩已是执行协议的一部分
压缩不仅需要保留语义，还需保留工具调用配对、任务有效状态与供应商消息格式约束。回归测试应覆盖“压缩后继续调用工具、恢复任务和取消任务”，而不只检查摘要质量。

参考：[NanoBot #6825](https://github.com/HKUDS/nanobot/issues/6825)、[Hermes #161347](https://github.com/NousResearch/hermes-agent/issues/161347)。

### ④ 个人助手开始承接更复杂的自托管运维需求
外部 Vault、凭据解锁、运行配额、长期数据库维护与资源清理，表明部分用户正在把助手作为持续服务使用。组织级凭据与可恢复的人机协作流程，可能比继续增加单一工具更有实际价值。

### ⑤ 安全默认值必须与完整产品流程同步交付
ZeroClaw 的默认配对加固与前端输入限制冲突，是典型警示：后端更安全，如果 UI、文档和部署模板未同步，可能直接阻断使用。安全变更应与端到端可用性测试共同验收。

参考：[ZeroClaw #12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)、[PR #12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788)。

---

**决策结论：**当前生态的竞争重点正在从功能覆盖转向**可验证的执行可靠性**。选型时，建议先用实际工作流验证权限范围、异常恢复、消息回执、凭据处理和升级路径，再比较工具数量与界面功能；跟踪项目时，则优先看关键问题的发布闭环，而不是 PR 数量继续增长。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-11-29**  
**项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> 统计依据：所提供的过去 24 小时数据。3 条 Issue 的创建及更新时间均标注为 2026-11-28，本文按本次统计窗口纳入；不据此推断具体时区。以下分析仅覆盖提供的数据，不代表仓库全部活动。

## 1. 今日速览

过去 24 小时，NanoBot 有 **3 条新开或活跃 Issue、0 条关闭 Issue、0 条 PR 更新、0 个新版本**，可见活动以问题反馈为主，交付侧暂无新增记录。社区关注点集中在 **Gemini 工具调用兼容性、附件与文本的语义关联，以及 OpenClaw 相关约定的可选化**。讨论热度偏低：仅 [#6825](https://github.com/HKUDS/nanobot/issues/6825) 有 1 条评论，其余两条暂无评论，所有条目均为 0 个 👍。整体呈现“**反馈侧有活动、修复进展待确认**”的状态；仅凭单日窗口，尚不足以判断长期维护健康度。

## 2. 项目进展

本统计窗口内**没有 PR 更新或合并/关闭记录**，因此没有可确认已落地的功能推进或修复，也不宜将新增反馈视为已经完成的改进。

当前新增信息主要帮助项目明确了三个待解决方向：

- **模型提供商兼容性**：Gemini 严格 OpenAI 兼容端点下的工具调用与上下文压缩边界问题。［[#6825](https://github.com/HKUDS/nanobot/issues/6825)］
- **交互语义保真**：WebUI/TUI 将文件路径转换为附件时，丢失文件在原文中的引用位置。［[#6827](https://github.com/HKUDS/nanobot/issues/6827)］
- **配置可控性**：用户希望按需禁用部分 OpenClaw 相关文件约定或功能。［[#6828](https://github.com/HKUDS/nanobot/issues/6828)］

## 3. 社区热点

| 议题 | 互动情况 | 背后诉求 |
|---|---:|---|
| [#6825 Gemini 工具调用失败](https://github.com/HKUDS/nanobot/issues/6825) | 1 条评论，0 👍 | 用户需要跨模型端点稳定执行工具调用，尤其是流式并行调用和长会话压缩之后的请求。 |
| [#6828 禁用 OpenClaw 相关特性](https://github.com/HKUDS/nanobot/issues/6828) | 0 条评论，0 👍 | 希望减少默认约定带来的行为影响，保留更精简、可配置的助手运行方式。 |
| [#6827 附件转换丢失引用位置](https://github.com/HKUDS/nanobot/issues/6827) | 0 条评论，0 👍 | 多文件任务不仅需要上传文件，还需要保留“哪个文件对应哪条指令”的明确关系。 |

**热度判断：**[#6825](https://github.com/HKUDS/nanobot/issues/6825) 是本窗口内讨论最多的议题，但仅有 1 条评论，尚不能认定为广泛社区共识。

## 4. Bug 与稳定性

以下按潜在影响排序，**严重程度为分析判断，并非维护者正式定级**。

### 高优先级：Gemini OpenAI 兼容端点工具调用失败
**Issue：**[#6825](https://github.com/HKUDS/nanobot/issues/6825) · **状态：OPEN**

报告涉及两类问题：

1. 流式并行 `tool_calls` 缺少 `index` 时，多个调用被合并到槽位 `0`。
2. 上下文压缩后，请求以 `tool_calls` 开头可能触发严格兼容端点的 HTTP 400 错误。

**潜在影响：**工具调用结构可能被错误组装，或后续请求直接失败，影响依赖工具执行的智能体会话连续性。  
**Fix PR：**提供的数据中未见关联修复 PR，尚无法确认修复进度。

### 中优先级：WebUI/TUI 附件转换丢失原文引用关系
**Issue：**[#6827](https://github.com/HKUDS/nanobot/issues/6827) · **状态：OPEN**

用户粘贴的文件路径被转成附件后，文件仍被保留，但文本中的对应位置丢失。例如，“保持 A.png 不变，只编辑 B.png”可能变成附件加上“保持不变，只编辑”，使操作对象不明确。

**潜在影响：**多文件编辑任务的指令语义受损，存在修改错误文件的风险；这不是文件丢失问题，而是引用关系丢失。  
**Fix PR：**提供的数据中未见关联修复 PR，尚无法确认修复进度。

## 5. 功能请求与路线图信号

### 为 OpenClaw 相关特性增加禁用开关
**Issue：**[#6828](https://github.com/HKUDS/nanobot/issues/6828) · **状态：OPEN**

用户希望通过环境变量禁用 `SOUL.md`、`USER.md`、`heartbeat.md`、`tools.md` 等相关特性，并将其与自己认为更广泛采用的 `AGENTS.md`、`SKILL.md` 约定区分开来。

- **需求信号：**部分用户偏好更少隐式行为、更精简的配置，以及对文件约定加载范围的控制。
- **待澄清事项：**禁用范围是文件读取、提示词注入，还是相关运行机制；是否需要逐项开关。
- **下一版本判断：**目前没有关联 PR 或维护者承诺，**无法判断是否会纳入下一版本**。

## 6. 用户反馈摘要

> 输入未提供评论正文，以下依据 Issue 描述归纳，不推断评论中的态度或维护者回应。

- **跨模型使用场景：**Gemini 用户关注的不只是端点能否接通，还包括流式并行工具调用、上下文压缩后的持续可用性。痛点是工具会话可能中断。［[#6825](https://github.com/HKUDS/nanobot/issues/6825)］
- **多文件编辑场景：**用户需要准确表达“保留哪个文件、修改哪个文件”。附件保留但引用位置丢失，仍会使指令失真。［[#6827](https://github.com/HKUDS/nanobot/issues/6827)］
- **精简部署场景：**有用户不希望默认启用全部 OpenClaw 相关约定，希望获得显式关闭能力。［[#6828](https://github.com/HKUDS/nanobot/issues/6828)］

现有材料主要是缺陷与改进反馈，**没有足够信息评价整体满意度**。

## 7. 待处理积压

现有 Issue 均为 2026-11-28 创建，**没有证据表明存在长期未响应的重要积压**；同时，本次数据不包含更早的 Issue/PR，无法全面评估仓库积压。

建议维护者优先跟进：

1. **确认 Gemini 问题复现条件**：收集脱敏请求、流式响应样本和压缩后消息结构，分别验证两类故障。［[#6825](https://github.com/HKUDS/nanobot/issues/6825)］
2. **补充附件语义回归测试**：验证 WebUI/TUI 在多文件、不同引用顺序下能否保留指令与附件的映射。［[#6827](https://github.com/HKUDS/nanobot/issues/6827)］
3. **明确可选化需求边界**：先确认需要禁用的具体行为，再讨论环境变量或配置项设计。［[#6828](https://github.com/HKUDS/nanobot/issues/6828)］

**健康度结论：**本窗口暴露的问题涉及工具执行可靠性和指令语义完整性，值得优先分诊；但尚无可见修复交付。后续应重点观察 [#6825](https://github.com/HKUDS/nanobot/issues/6825) 与 [#6827](https://github.com/HKUDS/nanobot/issues/6827) 是否获得维护者确认、测试覆盖及关联修复 PR。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-11-29** ｜ [GitHub 仓库](https://github.com/NousResearch/hermes-agent)

> **数据口径**：过去 24 小时共有 50 条 Issue、50 条 PR 更新；本报告依据提供的 30 条 Issue 和 20 条 PR 明细分析。PR 的 `CLOSED` 不等于已合并；评论正文、PR 评论数、完整 Release Notes 均未提供，因此不据此推断合并结果、用户原话或完整版本变更。

## 1. 今日速览

- **开发活跃度高**：50 条 Issue 更新中，47 条新开或仍活跃、3 条关闭；50 条 PR 更新中，42 条待合并、8 条已合并或关闭，显示较强的贡献活跃度，也存在明显的评审与验证压力。
- 今日工作主要围绕 **Desktop 会话体验、Gateway/插件启动、跨平台兼容及安全策略一致性**展开，功能扩展与稳定性修补并行。例如，会话入口统一正在由 [`/resume` PR #161331](https://github.com/NousResearch/hermes-agent/pull/161331) 推进。
- 稳定性风险集中在认证循环、远程桌面不可用、多智能体上下文丢失以及工具安全钩子失效；其中部分已有修复提案，但尚不能视为交付，如 [Firecrawl 修复 PR #161349](https://github.com/NousResearch/hermes-agent/pull/161349)。
- 数据窗口记录了 **1 个 canary 发布**，实际发布日期为 11 月 28 日；由于发布说明截断，无法确认今日 PR 是否包含在该构建中。[版本链接](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261128T064458Z-v0.23.5)

## 2. 版本发布

### v0.23.5+canary.20261128T064458Z
- **标签**：`canary.20261128T064458Z-v0.23.5`
- **发布日期**：2026-11-28
- **渠道**：Canary
- **已知信息**：发布页包含 Hermes Desktop 下载表，截取内容可见 macOS Apple Silicon DMG。
- **更新内容、破坏性变更与迁移要求**：提供的数据没有完整变更日志，**无法确认**，不宜将今日待合并 PR 当作该版本新增能力。
- **升级建议**：生产环境先核对完整发布说明，并在测试配置中验证插件加载、Gateway 启动及 Desktop 会话行为。当前已有针对 v0.23.5 的插件目录冷启动性能报告，但不能直接认定本 canary 同样受影响。

链接：[Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261128T064458Z-v0.23.5) · [v0.23.5 冷启动问题 #161316](https://github.com/NousResearch/hermes-agent/issues/161316)

## 3. 项目进展

### 已关闭的重要 PR：启动可靠性是主要方向

| PR | 推进内容 | 状态与判断 |
|---|---|---|
| [#161334](https://github.com/NousResearch/hermes-agent/pull/161334) | 拟让 Docker/Desktop 启动不再等待所有默认平台插件安装，减少启动阻塞 | **CLOSED，是否合并未知**。目标是缓解启动链路被插件安装拖慢的问题 |
| [#161325](https://github.com/NousResearch/hermes-agent/pull/161325) | 为容器中同时自动启动的独立 profile 增加准备等待，避免默认控制 socket 尚未就绪时提前启动 | **CLOSED，是否合并未知**。针对多 profile 启动竞态 |

### 已关闭 Issue：有处置，但仍需验证结果

- [#161306：插件 `PYTHONPATH` 污染子进程](https://github.com/NousResearch/hermes-agent/issues/161306) 已关闭。问题涉及定时脚本、终端及代码执行使用其他虚拟环境时被干扰；缺少关联修复信息，不能确认交付版本。
- [#161290：SSH profile 的 Live Bot Screen 无画面](https://github.com/NousResearch/hermes-agent/issues/161290) 已关闭，但相似问题 [#161299](https://github.com/NousResearch/hermes-agent/issues/161299) 仍开放，**不能据关闭状态认定远程桌面问题已解决**。
- [#161277：移动推送平台静音名单](https://github.com/NousResearch/hermes-agent/issues/161277) 已关闭，同名需求 [#161274](https://github.com/NousResearch/hermes-agent/issues/161274) 仍开放，建议确认重复关系与实际处理结果。

**整体判断**：今日有多项具体修复方案进入评审，但所给明细不足以量化“已合并交付”的进展；更准确的描述是：**修复供给活跃，交付确认不足**。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **2 条**，所有展示条目的 👍 均为 0；PR 评论数缺失。因此，以下是“相对活跃议题”，并非高热度共识。

| 议题 | 活跃度 | 背后诉求 |
|---|---:|---|
| [SSH Live Bot Screen #161290](https://github.com/NousResearch/hermes-agent/issues/161290) | 2 评论，已关闭 | 用户需要真实可观看、可操作的远程桌面，而非仅有任务缩略图；另见仍开放的 [#161299](https://github.com/NousResearch/hermes-agent/issues/161299) |
| [Dashboard 无限刷新 #161278](https://github.com/NousResearch/hermes-agent/issues/161278) | 2 评论，开放 | 从 Gateway 自身监听端口访问也应有完整认证流程，不能陷入每秒约 2–5 次刷新 |
| [Desktop 隐藏窗口 DOM 滞留 #161224](https://github.com/NousResearch/hermes-agent/issues/161224) | 2 评论，开放 | 长期开启、后台运行的个人助手需要稳定资源占用 |
| [定时任务请求 Bitwarden 解锁 #161295](https://github.com/NousResearch/hermes-agent/issues/161295) | 1 评论，开放 | 自动化遇到凭据锁定时，应请求用户介入并从暂停处恢复，而非中断整条任务 |

## 5. Bug 与稳定性

以下按**潜在影响**排序；保留仓库原有优先级，不将报告直接视为已确认漏洞。安全类条目中，部分报告明确将相关机制定位为进程内启发式防护，而非强安全边界。

| 优先关注 | 问题与影响 | 原标签 | Fix PR 状态 |
|---|---|---|---|
| 高：主机可用性 | [#161207](https://github.com/NousResearch/hermes-agent/issues/161207)：Windows 用户报告双屏黑屏、音频停止，需要强制重启；与 Hermes 的因果关系仍待排查 | P3 | 所给明细未见 |
| 高：防护一致性 | [#161241](https://github.com/NousResearch/hermes-agent/issues/161241)：`execute_code` 超时后，后续工具调用据报绕过 `pre_tool_call` 钩子 | P3 | 未见 |
| 高：防护覆盖 | [#161342](https://github.com/NousResearch/hermes-agent/issues/161342)、[#161341](https://github.com/NousResearch/hermes-agent/issues/161341)、[#161340](https://github.com/NousResearch/hermes-agent/issues/161340)：分别涉及写入限制覆盖不足、审批规则漏检、Python API 不应用部分配置策略 | P3 | 未见 |
| 高：凭据请求目标 | [#161270](https://github.com/NousResearch/hermes-agent/issues/161270)：自托管 Firecrawl 检查忽略实例 URL，仍携带配置密钥请求云端 | P2 | [#161349](https://github.com/NousResearch/hermes-agent/pull/161349) **OPEN** |
| 高：核心入口不可用 | [#161278](https://github.com/NousResearch/hermes-agent/issues/161278)：Dashboard 认证刷新循环；[#161299](https://github.com/NousResearch/hermes-agent/issues/161299)：SSH 实时桌面无帧、无法控制 | P2 | 未见 |
| 高：任务正确性 | [#161347](https://github.com/NousResearch/hermes-agent/issues/161347)：委派任务压缩上下文后重新激活旧任务；[#161346](https://github.com/NousResearch/hermes-agent/issues/161346)：群聊跟进丢失房间历史 | P2 | 未见 |
| 中高：凭据恢复 | [#161247](https://github.com/NousResearch/hermes-agent/issues/161247)：冷启动 DNS/限流故障后，1Password 部分或空快照可能持续至 Gateway 重启 | P2 | 未见 |
| 中：API 与模型兼容 | [#161321](https://github.com/NousResearch/hermes-agent/issues/161321)：技能接口参数不匹配抛出 TypeError；[#161280](https://github.com/NousResearch/hermes-agent/issues/161280)：消息格式混用导致 HTTP 400 与静默模型回退 | P2 | 未见 |
| 中：长期资源与记忆 | [#161224](https://github.com/NousResearch/hermes-agent/issues/161224)：隐藏窗口保留旧视图；[#161287](https://github.com/NousResearch/hermes-agent/issues/161287)：Hindsight 替换记忆后旧镜像仍有效 | P3 / P2 | 未见 |

**另有三项 P1 修复正在评审，值得优先跟进：**

- [PR #161333](https://github.com/NousResearch/hermes-agent/pull/161333)：为 Discord 任务取消增加有界等待，避免重连流程永久挂起。
- [PR #161332](https://github.com/NousResearch/hermes-agent/pull/161332)：拒绝重启未刷新的旧 systemd Gateway unit，避免误报更新成功。
- [PR #161330](https://github.com/NousResearch/hermes-agent/pull/161330)：Windows 服务工具优先使用 System32，避免 GNU `whoami` 抢占路径。

以上均为 **OPEN**，尚不能视为已修复。

## 6. 功能请求与路线图信号

### 已有实现 PR，短期落地信号较强
- **统一会话与命令体验**：[PR #161331](https://github.com/NousResearch/hermes-agent/pull/161331) 以 `/resume` 统一返回历史对话；[PR #161327](https://github.com/NousResearch/hermes-agent/pull/161327) 收敛命令别名并按使用界面提供命令。
- **会话增量读取与看板导航**：[PR #161344](https://github.com/NousResearch/hermes-agent/pull/161344) 增加基于行 ID 的转录分页；[PR #161339](https://github.com/NousResearch/hermes-agent/pull/161339) 支持直接打开指定 Kanban 看板和卡片。
- **成本展示可配置**：[PR #161338](https://github.com/NousResearch/hermes-agent/pull/161338) 引入本地价格覆盖及显示币种标签，底层账本仍保持美元。
- **平台插件迁移兼容**：[PR #161335](https://github.com/NousResearch/hermes-agent/pull/161335) 按 Hermes 版本启用默认插件，避免已内置相关平台的旧核心重复安装。

### 仍处需求阶段，尚无明确交付信号
- **人在回路的凭据流程**：[Bitwarden 定时任务解锁 #161295](https://github.com/NousResearch/hermes-agent/issues/161295)、[移动端原生自动填充 #161289](https://github.com/NousResearch/hermes-agent/issues/161289)。
- **资源治理与任务准入**：[临时 Agent 存储配额/按任务清理 #161296](https://github.com/NousResearch/hermes-agent/issues/161296)、[插件阻止新 worker 启动的策略 API #161326](https://github.com/NousResearch/hermes-agent/issues/161326)。
- **平台交互补齐**：[Matrix reaction 支持 #161307](https://github.com/NousResearch/hermes-agent/issues/161307)。

**判断**：已有开放 PR 的会话体验、命令整合和插件兼容更接近短期交付；凭据自动化与资源治理体现明确需求，但不能据此承诺进入下一版本。

## 7. 用户反馈摘要

> 未提供评论正文，以下依据 Issue 描述归纳，不作为评论原话或总体满意度结论。

- **“能启动”不等于“能完成任务”**：远程桌面没有画面、Slack 后台命令失败后任务静默停住，反映用户更关注端到端执行结果，而非单个组件是否在线。[#161299](https://github.com/NousResearch/hermes-agent/issues/161299) · [#161272](https://github.com/NousResearch/hermes-agent/issues/161272)
- **用户期待跨入口行为一致**：CLI 修复未覆盖 Desktop 插件更新路径，以及 Python API 与配置文件策略不一致，增加了排障和信任成本。[#161318](https://github.com/NousResearch/hermes-agent/issues/161318) · [#161340](https://github.com/NousResearch/hermes-agent/issues/161340)
- **长驻、自托管、多 profile 是重要使用场景**：冷启动网络故障、隐藏窗口资源滞留和临时运行时磁盘占用，说明真实部署条件比单次交互测试复杂。[#161247](https://github.com/NousResearch/hermes-agent/issues/161247) · [#161224](https://github.com/NousResearch/hermes-agent/issues/161224) · [#161296](https://github.com/NousResearch/hermes-agent/issues/161296)
- **没有足够正向反馈样本**：本批数据以缺陷和需求为主，不能据此判断整体满意度下降；同样，也没有证据支持满意度改善。

## 8. 待处理积压

**无法确认“长期未响应”**：展示的条目大多创建于 11 月 28–29 日，缺少维护者响应记录。以下是应重点追踪的积压风险，而非已证实长期搁置的事项。

1. **优先评审 P1 修复**：Discord 挂起、systemd 更新及 Windows 服务命令路径问题均已有候选方案，宜尽快完成测试与发布归属确认。[#161333](https://github.com/NousResearch/hermes-agent/pull/161333) · [#161332](https://github.com/NousResearch/hermes-agent/pull/161332) · [#161330](https://github.com/NousResearch/hermes-agent/pull/161330)
2. **为防护一致性报告建立统一验证矩阵**：覆盖 CLI、Python API、代码执行超时恢复及不同后端，避免逐项修补后仍存在入口差异。[#161241](https://github.com/NousResearch/hermes-agent/issues/161241) · [#161340](https://github.com/NousResearch/hermes-agent/issues/161340) · [#161342](https://github.com/NousResearch/hermes-agent/issues/161342)
3. **清理“关闭但症状仍开放”的关联问题**：明确 SSH 桌面两条报告、移动推送两条同名需求的重复关系、关闭原因和验证结果。[#161290](https://github.com/NousResearch/hermes-agent/issues/161290) / [#161299](https://github.com/NousResearch/hermes-agent/issues/161299)；[#161277](https://github.com/NousResearch/hermes-agent/issues/161277) / [#161274](https://github.com/NousResearch/hermes-agent/issues/161274)
4. **复核跨界面修复遗漏**：Desktop 的链接插件更新问题表明，既有 CLI 修复未自动覆盖其他入口，应补充跨入口回归测试。[#161318](https://github.com/NousResearch/hermes-agent/issues/161318)

### 项目健康度结论

**贡献活跃、修复方向具体，但可靠性与交付验证仍有压力。** 当前最值得优先投入的不是继续扩展功能面，而是确保安全策略跨入口一致、后台任务可恢复，以及桌面和 Gateway 在真实部署环境下稳定运行。下一观察窗口应重点确认：**P1 PR 是否合并、安全类报告是否完成复现，以及已关闭问题是否获得用户侧验证。**

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-11-29**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**

## 1. 今日速览

过去 24 小时，共有 **2 条 Issue、1 条 PR 更新**，均为今日新建且仍处于开放状态；没有 Issue 关闭、PR 合并或新版本发布，整体活跃度偏低。今日最值得关注的是同一报告者提交的两组安全边界问题，涉及工作区路径限制、工具间防护覆盖差异及命令拦截机制，但尚无维护者确认或修复记录。唯一新增 PR 聚焦巴西葡萄牙语界面的登录文案修正，属于小范围本地化改进。现有数据表明，今日以**问题发现与修复提案**为主，尚未形成已交付成果，安全问题的复现和分级应成为后续关注重点。

相关条目：[安全边界报告 #3480](https://github.com/sipeed/picoclaw/issues/3480) · [路径检查报告 #3479](https://github.com/sipeed/picoclaw/issues/3479) · [本地化 PR #3478](https://github.com/sipeed/picoclaw/pull/3478)

## 2. 项目进展

### 暂无合并交付，本地化修复等待审核
今日没有已合并或关闭的重要 PR，因此不能将新增提案视为已经落地的功能或修复。

- **[#3478：统一巴西葡萄牙语设备代码文案](https://github.com/sipeed/picoclaw/pull/3478)**  
  将 OpenAI 登录流程中的设备代码统一译为“código do dispositivo”，修正 Web UI 中四处部分或全部使用英语的值，涵盖操作与对话框标签。PR 作者将其标记为非破坏性 Bug 修复，目前仍待合并。

**进展判断：**今日积累了明确的问题线索和一项小型修复候选，但从合并与发布口径看，尚无可确认的交付增量。

## 3. 社区热点

**目前没有形成可量化的讨论热点。**两条 Issue 均为 0 评论、0 👍；PR 为 0 👍，评论数未提供，不能据此判断其讨论热度。以下按潜在影响而非互动量列出关注事项：

| 条目 | 当前互动情况 | 反映的核心诉求 |
|---|---|---|
| [#3480：不同工具路径的防护覆盖不一致](https://github.com/sipeed/picoclaw/issues/3480) | 0 评论、0 👍 | 工作区限制、隔离与命令拦截应在不同工具入口保持一致，且与文档承诺相符 |
| [#3479：工作区与路径检查可能被绕过](https://github.com/sipeed/picoclaw/issues/3479) | 0 评论、0 👍 | 默认启用的工作区限制需要提供可靠的文件访问边界 |
| [#3478：巴西葡萄牙语登录文案修复](https://github.com/sipeed/picoclaw/pull/3478) | 评论数未提供、0 👍 | 减少登录流程中的语言混用，提升本地化完整性 |

两条安全报告来自同一作者，应视为集中提交的安全审查线索，**不能据此推断已有广泛用户受影响**。

## 4. Bug 与稳定性

以下为基于报告摘要的**初步排查优先级**，并非维护者确认的漏洞评级。

### ① 高优先级待核实：工作区与路径检查边界
**[#3479](https://github.com/sipeed/picoclaw/issues/3479)**

- **报告内容：**在默认启用 `restrict_to_workspace: true` 的情况下，报告者指出 allow-path 相邻目录、符号链接目录、shell 执行前的路径替换及 `.git` 指针等场景可能使路径检查失效。
- **潜在影响：**若得到复现，可能削弱用户对工作区外文件访问受限的预期，涉及文件工具与命令执行边界。
- **状态：**Open，尚无评论。
- **Fix PR：**所提供数据中未见关联修复 PR。

### ② 高优先级待核实：工具间安全防护覆盖存在差异
**[#3480](https://github.com/sipeed/picoclaw/issues/3480)**

- **报告内容：**工作区限制据称不适用于 MCP 工具；子进程隔离不覆盖 `edit_file` / `append_file`；命令词加引号后，exec 拒绝模式据称无法继续拦截。
- **潜在影响：**若属实，同一类操作可能在一个入口被阻止、在另一入口被允许，造成文档描述与实际保护范围不一致。
- **状态：**Open，尚无评论。
- **Fix PR：**所提供数据中未见关联修复 PR。

### ③ 低严重度：登录界面本地化不完整
**[PR #3478](https://github.com/sipeed/picoclaw/pull/3478)**

- **问题：**巴西葡萄牙语 OpenAI 登录界面中，四处设备代码相关文案仍部分或全部为英语。
- **影响：**主要影响语言一致性与操作理解，未见导致登录失败的证据。
- **Fix PR：**已有，即 #3478，尚未合并。

今日数据中**没有明确的崩溃报告或已确认回归问题**。

## 5. 功能请求与路线图信号

今日没有明确的新功能请求，可观察到的信号主要集中在质量改进：

- **安全边界一致性可能成为后续修复重点。**两条报告共同指向路径限制、工具执行与文档承诺之间的一致性，但目前没有修复 PR、里程碑或维护者承诺，不能判断是否进入下一版本。  
  关联：[Issue #3479](https://github.com/sipeed/picoclaw/issues/3479) · [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)
- **本地化修复已有具体候选。**#3478 改动范围较小，是当前数据中最明确的后续版本候选变更，但仍取决于审核与合并。  
  关联：[PR #3478](https://github.com/sipeed/picoclaw/pull/3478)

## 6. 用户反馈摘要

**无法从 Issue 评论提炼用户反馈：两条 Issue 当前均无评论。**以下仅概括提交者在正文摘要中表达的诉求，不代表社区共识：

- **对安全边界可预期性的要求：**报告者关注默认工作区限制是否真正覆盖各类文件访问与执行入口，痛点是“用户理解的保护范围”可能大于实际覆盖范围。  
  来源：[Issue #3479](https://github.com/sipeed/picoclaw/issues/3479) · [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)
- **对文档准确性的要求：**防护机制的例外与适用范围需要清晰说明，避免用户基于文档作出过强的安全假设。  
  来源：[Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)
- **对登录体验语言一致性的要求：**本地化贡献者希望减少巴西葡萄牙语界面中的英语残留。现有数据没有提供用户满意度或登录受阻反馈。  
  来源：[PR #3478](https://github.com/sipeed/picoclaw/pull/3478)

## 7. 待处理积压

**无法识别长期未响应的积压。**本次提供的三个条目均创建于今日，不能将暂无回复等同于维护滞后。

建议纳入后续跟踪：

| 待跟踪项 | 建议关注点 |
|---|---|
| [#3479](https://github.com/sipeed/picoclaw/issues/3479) | 优先确认复现条件、受影响配置与实际访问边界；核实后开展安全分级 |
| [#3480](https://github.com/sipeed/picoclaw/issues/3480) | 分别核实 MCP、文件编辑工具及 exec 防护覆盖，区分实现缺陷与文档范围问题 |
| [#3478](https://github.com/sipeed/picoclaw/pull/3478) | 审核术语一致性及四处文案修改，确认后推进合并 |

**健康度结论：**今日仍有问题报告与外部修复贡献，但样本不足以评价长期维护效率。短期最关键的健康度信号，是维护者能否及时确认两条安全报告的有效性、明确影响范围，并给出修复或文档澄清路径。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-11-29｜统计范围：所提供的过去 24 小时 GitHub 数据**

> 数据说明：本批条目的创建、更新时间均为 2026-11-28。项目入口标注为 `qwibitai/nanoclaw`，条目链接则指向 `nanocoai/nanoclaw`；下文按条目提供的仓库路径生成链接，不据此推断仓库迁移。

## 1. 今日速览

过去 24 小时共更新 **1 条 Issue、2 条 PR**，均处于开放状态，未记录合并、关闭或新版本发布，整体属于**低量活跃、变更待落地**阶段。工作重点集中在 WhatsApp 消息发送状态准确性、外部密钥管理器接入，以及代理运行镜像刷新。最值得关注的是 [WhatsApp 修复 PR #4587](https://github.com/nanocoai/nanoclaw/pull/4587)：它针对发送被拒绝却可能被宿主记为已送达的问题，有助于改善消息链路的可观测性与可靠性。现有数据尚不足以判断响应速度、修复周期或长期项目健康趋势。

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR，尚无可确认已进入主线的新增成果。** 当前推进主要体现在两项待审变更：

| 待合并变更 | 推进内容 | 当前判断 |
|---|---|---|
| [#4587：修复 WhatsApp 拒绝发送后的状态上报](https://github.com/nanocoai/nanoclaw/pull/4587) | 让被 WhatsApp 拒绝的发送以错误形式到达宿主，避免误记为已送达 | 直接面向消息可靠性，但尚未合并，不能视为线上问题已解决 |
| [#4585：刷新 agent 镜像](https://github.com/nanocoai/nanoclaw/pull/4585) | 将 `v2026.11.0` 对应的加固镜像更新为 `v2026.11.0-20261128T0454`，替换镜像摘要 | 属于运行环境维护；摘要未说明具体加固内容，不能认定修复了特定漏洞 |

**整体推进幅度：有限。** 已有明确修复方案和镜像更新候选，但实际交付仍取决于审查与合并。

## 3. 社区热点

当前没有足够互动数据形成“讨论热度榜”：唯一 Issue 为 **0 评论、0 👍**；两条 PR 均为 **0 👍**，评论数缺失，不能按零评论处理。以下按议题重要性列出，而非按热度排名：

- **外部密钥管理器与凭据网关的衔接**：[Issue #4586](https://github.com/nanocoai/nanoclaw/issues/4586)  
  提出者希望直接使用保存在 HashiCorp Vault 等外部系统中的凭据，避免在 OneCLI 凭据网关重复登记。核心诉求是减少运维重复配置，改善已有密钥基础设施与智能体之间的集成。

- **消息是否真正发送成功**：[PR #4587](https://github.com/nanocoai/nanoclaw/pull/4587)  
  关注点不是新增通信能力，而是确保宿主能够正确识别发送失败。这类状态一致性问题直接影响用户对助手执行结果的信任。

- **运行镜像维护**：[PR #4585](https://github.com/nanocoai/nanoclaw/pull/4585)  
  由自动化机器人提交，体现了镜像刷新流程的持续运行，但目前没有用户讨论或采用反馈可供分析。

## 4. Bug 与稳定性

### 优先关注：WhatsApp 拒绝发送可能被误报为已送达
**状态：已有修复 PR，尚未合并。**  
链接：[PR #4587](https://github.com/nanocoai/nanoclaw/pull/4587)

- **触发条件**：连接仍在时，`sock.sendMessage` 抛出异常。
- **现有行为**：`sendRawMessage` 将文本放入内存重连队列并返回 `undefined`；按 PR 描述，该路径可能导致宿主误记为已送达。
- **影响**：实际发送结果与宿主记录不一致，可能干扰失败告警、后续重试判断及任务完成确认。
- **建议验证**：覆盖“连接中发送被拒绝”、正常发送、断线重连队列三类路径，确认错误正确上报且既有重连行为未被破坏。

本批数据未提供崩溃、数据丢失或明确安全漏洞报告。[镜像更新 PR #4585](https://github.com/nanocoai/nanoclaw/pull/4585) 虽使用“加固镜像”描述，但不足以据此认定存在安全事件。

## 5. 功能请求与路线图信号

### 外部密钥管理器凭据接入
链接：[Issue #4586](https://github.com/nanocoai/nanoclaw/issues/4586)

当前痛点是：运维人员即使已在外部系统保存密钥，仍需在 OneCLI 中逐项注册，智能体才能通过网关使用。这反映出对**既有密钥管理设施复用、减少双重登记与配置漂移**的需求。

- **路线图信号**：项目用户正在提出更贴近组织级部署的凭据集成需求。
- **下一版本判断**：目前没有对应实现 PR，也无维护者承诺，不能判断会进入下一版本。
- **相对成熟度**：已有实现的 [WhatsApp 修复](https://github.com/nanocoai/nanoclaw/pull/4587) 和 [镜像刷新](https://github.com/nanocoai/nanoclaw/pull/4585) 比该功能请求更接近交付，但均不构成发布承诺。

## 6. 用户反馈摘要

**本批数据没有可供提炼的 Issue 评论**；以下仅来自 [Issue #4586](https://github.com/nanocoai/nanoclaw/issues/4586) 的正文：

- **真实痛点**：同一凭据需要在外部密钥管理器和网关中重复登记，增加维护负担。
- **使用场景**：已有 HashiCorp Vault 等密钥管理设施，希望让智能体沿用现有体系。
- **不满集中点**：现有网关仅注入已注册凭据，外部系统中的密钥无法直接复用。
- **反馈边界**：没有满意度评价，也没有更多用户响应，不能将单个请求扩大为社区普遍共识。

## 7. 待处理积压

**无法从本批数据识别长期未响应积压。** 所列条目均于 2026-11-28 创建，且缺少完整维护者响应记录，不应标记为长期搁置。

建议维护者优先关注：

1. **审查消息可靠性修复**：[PR #4587](https://github.com/nanocoai/nanoclaw/pull/4587)，确认错误传播与重连队列行为兼容。
2. **分流并澄清功能需求**：[Issue #4586](https://github.com/nanocoai/nanoclaw/issues/4586)，明确外部密钥接入方式、权限边界和实现范围。
3. **核对镜像更新依据**：[PR #4585](https://github.com/nanocoai/nanoclaw/pull/4585)，补充可追溯的变更或验证信息，便于部署者评估影响。

**健康度结论：** 今日可见维护活动仍在持续，且包含自动化更新和明确的可靠性修复；但互动数据稀少、变更尚未合并，暂不足以得出维护效率良好或积压恶化的结论。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报
**日期：2026-11-29｜统计窗口：过去 24 小时**

## 1. 今日速览

IronClaw 今日可见活跃度较低：过去 24 小时仅有 **1 条 Issue 更新**，无 PR 更新、无 Issue 关闭，也无新版本发布。唯一新增问题涉及 Shell 工具与文件工具对工作区路径限制的行为差异，以及文档是否准确说明限制范围。该问题值得优先核查工具权限边界，但目前仅有报告者描述，尚不能判定为已确认的安全漏洞。整体来看，今日新增了一项待验证风险，未观察到代码交付或问题闭环，现有数据不足以判断长期维护健康度。

项目：[nearai/ironclaw](https://github.com/nearai/ironclaw)

## 2. 项目进展

- **今日无可见的合并或关闭 PR。** 提供的数据中 PR 更新为 0，因此没有可确认的功能落地、修复交付或技术债清理进展。
- **问题发现多于问题解决。** 今日新增/活跃 Issue 为 1，关闭为 0；可见进展主要是识别了工具间权限行为与文档说明的潜在不一致，而非完成修复。

来源：[项目 PR 列表](https://github.com/nearai/ironclaw/pulls) · [Issue #8175](https://github.com/nearai/ironclaw/issues/8175)

## 3. 社区热点

### #8175：Shell 可写入工作区外路径，而 `write_file` 拒绝同类操作
- **状态：** OPEN
- **作者：** Android-Login-Analysis
- **互动：** 0 条评论、0 个 👍
- **环境：** 本地克隆项目；报告版本为 `1.4.1` 发布二进制，标签 `ironclaw-v1.4.1`，提交 `b011eb3`
- **QA 测试日期：** 2026-11-26；Issue 创建于 2026-11-29

这是今日唯一可见议题，但尚未形成社区讨论热度。其背后的核心诉求是：**明确工作区路径限制究竟是文件工具的局部规则，还是覆盖所有工具的统一边界。** 对可执行 Shell 的个人 AI 助手而言，这一区别直接影响用户对文件写入范围和运行隔离能力的预期。

链接：[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)

## 4. Bug 与稳定性

| 优先级评估 | 问题 | 当前证据与影响 | Fix PR |
|---|---|---|---|
| **建议优先核查；实际严重程度待定** | Shell 与文件工具的工作区写入限制不一致 | 报告称 `builtin__write_file` 拒绝工作区外写入，但 `builtin__shell` 可以执行；文档未明确限制仅适用于文件工具。若产品承诺统一限制，则可能涉及权限边界缺口；若 Shell 本就允许更广访问，则重点在权限提示与文档准确性。 | 今日提供的数据中未见关联修复 PR |

**建议验证重点：**
1. 确认问题能否在所报告版本和当前主分支复现。
2. 对照实际配置与预期权限模型，区分实现缺陷、配置行为和文档缺口。
3. 若要求统一限制，补充跨工具的路径访问回归测试；若属于设计行为，应明确告知 Shell 的访问范围。

当前无崩溃、数据丢失或回归来源的相关证据，不宜进一步推定影响程度。

链接：[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)

## 5. 功能请求与路线图信号

今日**没有明确的新功能请求**。从 #8175 可提炼出两项潜在改进方向，但它们尚不是已确认的开发计划：

- **权限边界可解释性：** 文档和工具说明应区分文件工具的路径限制与 Shell 的执行权限。
- **跨工具约束一致性：** 若项目目标是限制所有写入均发生在工作区内，需要评估 Shell 是否也应受对应约束。

由于今日无 PR 更新，也未见维护者承诺，**无法判断上述改进是否会进入下一版本**。

来源：[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)

## 6. 用户反馈摘要

今日 Issue 评论数为 **0**，因此没有可供提炼的评论区反馈。以下仅来自 Issue 标题与摘要：

- **使用场景：** 本地运行 IronClaw，对内置文件工具和 Shell 工具进行工作区路径限制测试。
- **核心痛点：** 不同工具的写入行为存在差异，而文档未清楚说明限制的适用范围，可能让用户误判助手能够修改哪些文件。
- **满意度信号：** 未提供正面评价或其他满意度信息；不能据单条 QA 报告推断整体用户态度。

来源：[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)

## 7. 待处理积压

**当前数据无法识别长期未响应的积压。** 唯一可见的 #8175 为当日新建，虽然尚无评论，但不能据此认定维护响应迟缓。

建议维护者优先对该问题进行分诊：确认可复现性、预期权限模型，以及是否需要安全层面的进一步评估。今日无关闭记录，也未见修复 PR，后续应关注其是否获得明确归类与处理方案。

链接：[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)

---

**健康度结论：** 今日交付与互动均较少，尚无问题闭环。最值得关注的不是活动数量，而是工具权限边界的清晰度；后续响应、复现结论和修复或文档方案，将比单日活跃度更能反映项目维护质量。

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
**日期：2026-11-29｜统计窗口：过去 24 小时**

> **数据口径说明**：本日报基于所提供的更新记录。项目名称为 [CoPaw](https://github.com/agentscope-ai/CoPaw)，但条目来源均指向 `agentscope-ai/QwenPaw`，以下保留原始仓库链接，不据此推断项目更名或迁移。记录中的创建、更新时间均为 2026-11-28，按提供的过去 24 小时窗口纳入统计。

## 1. 今日速览

过去 24 小时共有 **4 条 Issue、1 条 PR 更新**，全部处于开放状态，没有合并、关闭或新版本发布。活动主要集中在 Windows 平台兼容性、配置热重载，以及 Code Mode 子智能体执行上下文隔离，整体呈现“问题发现与修复准备为主”的特征。4 条 Issue 各有 1 条评论、均无点赞，讨论热度较低，尚未形成显著社区共识。项目健康度方面，已有贡献者提交针对性修复，但当前窗口内尚无修复落地记录；配置变更不生效及测试挂起值得优先分诊。  
相关记录：[配置热重载 #8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) · [执行上下文修复 #8966](https://github.com/agentscope-ai/QwenPaw/pull/8966)

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR，不能将待审代码视为已交付成果。**

- **Code Mode 执行上下文隔离进入待审阶段**：[PR #8966](https://github.com/agentscope-ai/QwenPaw/pull/8966) 由首次贡献者 Ajax-1 提交，标记为 `size/M`。摘要指出，脚本工具执行时会修改 `_execution_toolkit` 和 `current_script_tool_call`，进程内派生子智能体轮次可能继承不合适的执行上下文。该 PR 旨在隔离这些状态，改善多智能体调用的正确性；目前仍为 OPEN，测试结果和合并时间未提供。

**进展判断**：今天的增量主要是问题暴露和修复方案提交，而非可确认的功能交付。

## 3. 社区热点

现有数据不足以选出明显领先的“最热讨论”：4 条 Issue **评论数均为 1、点赞数均为 0**；PR 评论数为 `undefined`，不能按零评论处理。

| 关注主题 | 活跃记录 | 背后诉求 |
|---|---|---|
| Windows 开发与测试可靠性 | [#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)、[#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968) | 测试应适配实际 Shell，子进程退出测试不应阻塞完整测试流程 |
| 配置保存与运行态一致性 | [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) | 保存成功应意味着配置真正生效，而不只是接口返回成功 |
| Windows 桌面端基础体验 | [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967) | 国际化、图片粘贴和宽表格展示应在桌面环境正常工作 |

其中 3 条 Issue 由同一作者 xiaoyesoso 提交，说明本窗口的缺陷发现较集中；**不能据此推断这些问题已被大量用户复现**。

## 4. Bug 与稳定性

以下按**潜在影响与排查优先级**排列，并非维护者官方定级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | **配置热重载回归**：[Issue #8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)。报告称 #8532 之后，保存渠道配置可能返回 HTTP 200，但默认 Scroll 工作区仍使用旧配置；重载候选在比较 outgoing history sink 时失败。存在“操作成功、运行态未更新”的隐性风险。 | 当前数据中未见关联 fix PR |
| **中高** | **Windows ACP 测试挂起**：[Issue #8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)。完整 pytest 执行在 `test_subprocess_active_pipe_close_exits_cleanly[False]` 停滞，涉及 stdin 关闭后的子进程退出。可能阻塞 Windows 测试验证，但尚不能认定为生产运行故障。 | 当前数据中未见关联 fix PR |
| **中** | **Windows 桌面端多项可用性缺陷**：[Issue #8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)。报告涉及聊天消息锚点硬编码中文日期、粘贴图片附件路径被截为 `C:\`、宽 Markdown 表格裁切且无滚动条。环境为 Windows 11、Tauri/WebView2，用户报告使用 v2.3.1b1。 | 当前数据中未见关联 fix PR |
| **中低** | **Windows Shell 集成测试命令不兼容**：[Issue #8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)。成功路径测试向真实应用子进程发送 POSIX `printf`、`true`，在 PowerShell 环境中无法按预期验证成功结果，影响跨平台测试可信度。 | 当前数据中未见关联 fix PR |

另有一项处于修复提案阶段的稳定性工作：[PR #8966](https://github.com/agentscope-ai/QwenPaw/pull/8966) 针对 Code Mode 派生轮次的执行上下文隔离，**不应视为上述 4 条 Issue 的修复**。

## 5. 功能请求与路线图信号

- **未发现明确的新功能请求**。本窗口新增反馈均属于缺陷或兼容性问题，因此没有依据推断新增产品功能计划。相关记录：[Issues #8967–#8970](https://github.com/agentscope-ai/QwenPaw/issues?q=is%3Aissue+is%3Aopen+%238967+%238968+%238969+%238970)。
- **最明确的候选改进是 Code Mode 上下文隔离**：已有具体 [PR #8966](https://github.com/agentscope-ai/QwenPaw/pull/8966)，比仅有 Issue 的事项更接近可交付状态，但是否进入下一版本仍取决于审查、测试与发布安排。
- **Windows 质量保障值得持续关注**：[测试挂起](https://github.com/agentscope-ai/QwenPaw/issues/8968)、[Shell 适配](https://github.com/agentscope-ai/QwenPaw/issues/8970)和[桌面体验](https://github.com/agentscope-ai/QwenPaw/issues/8967)同时出现，提示后续可重点观察跨平台回归测试投入；这不是已确认路线图。

## 6. 用户反馈摘要

**数据限制：未提供评论正文，以下提炼自 Issue 标题与摘要，不将其包装为评论原话或社区情绪统计。**

- **配置管理需要可验证的生效反馈**：渠道配置保存成功但工作区未更新，会增加排障成本，削弱用户对保存结果的信任。来源：[Issue #8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)。
- **桌面端用户依赖完整的内容输入与阅读体验**：图片粘贴、宽表格阅读和日期本地化属于实际聊天使用中的基础需求。来源：[Issue #8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)。
- **Windows 贡献者需要可稳定完成的验证流程**：测试挂起和命令不匹配会妨碍贡献者区分产品缺陷与测试自身问题。来源：[Issue #8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)、[Issue #8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)。

当前材料没有明确的满意度反馈，也不足以判断整体用户情绪。

## 7. 待处理积压

**无法识别长期未响应事项**：本批记录均为近期创建，且没有维护者身份、首次响应时间或历史积压数据。建议将以下事项列为近期跟踪队列，而非长期积压：

1. **优先确认热重载回归的影响范围及失败反馈机制**，避免 HTTP 成功状态掩盖配置未生效。[Issue #8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)
2. **定位 Windows ACP 测试退出阻塞点**，明确是否仅影响测试，并检查超时与进程清理行为。[Issue #8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)
3. **审查首次贡献者的上下文隔离 PR**，重点验证父轮次、子轮次及后续工具调用之间的状态边界。[PR #8966](https://github.com/agentscope-ai/QwenPaw/pull/8966)
4. **将桌面端复合报告拆分验证**，分别跟踪国际化、图片附件和表格布局问题，降低修复验收歧义。[Issue #8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)

**总体结论**：今日项目处于低量活跃、稳定性问题集中暴露的阶段。后续健康度的关键观察点，是配置回归能否快速确认并修复、Windows 验证链路能否恢复可靠，以及待审上下文隔离 PR 能否完成验证并落地。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-11-29｜范围：所提供的过去 24 小时 GitHub 更新数据**

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **1 条 Issue、10 条 PR 更新**，没有 PR 合并或关闭，也没有新版本发布。贡献主要集中在安全加固、工具调用解析和多智能体记忆隔离，10 条 PR 中有 9 条为修复类、1 条为功能预览。提交活跃度较高，但其中 **8 条 PR 来自同一位贡献者 tidux**，目前更像一轮集中修复提交，尚不能视为已交付成果。项目健康度的积极信号是安全边界和数据隔离问题获得集中关注；主要观察点则是审查、测试和合并能否及时跟进，以及配对安全与前端可用性能否同步解决。  
参考：[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)、[配对问题 #12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)。

## 2. 项目进展

**今日没有已合并或关闭的重要 PR，因此可确认的是“修复方案进入审查队列”，而不是主分支已完成改进。**

| 推进方向 | 本日提交或活跃内容 | 当前状态 |
|---|---|---|
| 跨模块安全整改 | 覆盖 runtime、gateway、channels、providers、plugins、memory 和 UI 的集中整改，标题标注处理 P0/P1 审计发现 | [#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785)，开放，XL |
| 网关与容器默认安全 | 管理接口本地性、Gmail webhook 拒绝式默认行为、WebAuthn 隔离与原子性；容器默认启用配对 | [#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792)、[#12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788)，均开放 |
| 模型接入与工具可靠性 | Compatible 代理配置键、SSE 解码、OpenAI 协议处理，以及工具调用结束标签解析 | [#12790](https://github.com/zeroclaw-labs/zeroclaw/pull/12790)、[#12787](https://github.com/zeroclaw-labs/zeroclaw/pull/12787)，均开放 |
| 多智能体记忆正确性 | 限制 Postgres 删除范围，修复命名 agent 的记忆替代操作 | [#12786](https://github.com/zeroclaw-labs/zeroclaw/pull/12786)、[#12782](https://github.com/zeroclaw-labs/zeroclaw/pull/12782)，均开放 |

**进展判断：** 修复覆盖面较广，但交付进度尚无法由合并结果验证。大型综合修复 [#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785) 与多个专项 PR 涉及相近模块，建议维护者明确依赖和重叠关系，降低重复审查、冲突及遗漏回归测试的风险。

## 3. 社区热点

> 数据限制：唯一 Issue 的评论和点赞均为 0；所有 PR 的评论字段为 `undefined`、点赞均为 0。因此，**无法按讨论量评出热点**。以下按议题集中度和潜在影响列出关注项，而非声称其社区热度最高。

- **安全整改成为本日主要议题。** 综合审计修复与网关、外部请求、插件加载等专项修复同时出现，体现出对智能体执行边界、外部输入和默认授权策略的集中治理。当前只能确认修复提案已提交，不能据此认定漏洞已修复或存在实际利用事件。  
  链接：[#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785)、[#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792)、[#12791](https://github.com/zeroclaw-labs/zeroclaw/pull/12791)、[#12789](https://github.com/zeroclaw-labs/zeroclaw/pull/12789)。

- **配对流程出现安全配置与 UI 不一致。** 用户报告 0.8.7 的仪表盘仍只允许输入 6 位，而网关默认生成 32 位、区分大小写的字母数字配对码。与此同时，容器默认启用配对的 PR 正在审查，应联动验证完整配对体验。  
  链接：[Issue #12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)、[PR #12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788)。

- **本地 Turso 后端进入设计征询。** 提案希望为新建存储提供显式选择的本地 Turso 后端，但明确说明目前是设计反馈草案，且所选引擎版本不符合仓库依赖政策。  
  链接：[#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)。

## 4. Bug 与稳定性

以下按**潜在影响**排序，不代表维护者已确认的漏洞等级。除配对问题外，主要依据 PR 作者的修复描述整理；所有列出的 fix PR 均尚未合并。

| 优先级 | 问题与潜在影响 | 修复状态 |
|---|---|---|
| 高：权限与网关边界 | 综合整改涉及工具拒绝策略、委派工具排除项等；专项修复提出在 Gmail webhook 密钥为空时返回 401，并加固管理接口、限流器及 WebAuthn | 已有开放 PR：[#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785)、[#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792) |
| 高：外部请求与工具安全 | 多模态远程图片等请求拟实施公共地址校验、DNS 固定及直连传输，并加强浏览器跳转验证、Git 操作安全 | 已有开放 PR：[#12791](https://github.com/zeroclaw-labs/zeroclaw/pull/12791) |
| 高：插件反序列化信任边界 | 非 Cranelift 构建路径可能将任意字节传给 `unsafe Component::deserialize`；提案要求先验证独立的原生构建来源 | 已有开放 PR：[#12789](https://github.com/zeroclaw-labs/zeroclaw/pull/12789) |
| 高：记忆删除隔离 | 未显式指定 agent 的 `PostgresMemory::forget(key)` 需限制到默认 agent，避免删除范围跨越预期所有者边界 | 已有开放 PR：[#12786](https://github.com/zeroclaw-labs/zeroclaw/pull/12786) |
| 中高：容器默认鉴权 | 提案为 Docker 配置及镜像内模板默认开启 `gateway.require_pairing`，减少未认证暴露风险 | 已有开放 PR：[#12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788) |
| 中：配对流程受阻 | 0.8.7 前端 `maxLength={6}` 与默认 32 位配对码不匹配，按报告描述会阻止用户完整输入 | Issue 开放；**所给数据未明确列出对应 fix PR**：[ #12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) |
| 中：记忆更新“成功但未生效” | 命名 SQLite agent 的显式 `supersede` 操作可能落入默认空实现，返回成功，但重新打开后旧事实仍为当前事实 | 已有开放 PR：[#12782](https://github.com/zeroclaw-labs/zeroclaw/pull/12782) |
| 中：模型接入和解析可靠性 | Compatible 代理配置键不匹配、SSE 解码及 OpenAI 协议处理需修正；JSON 字符串内的结束标签可能干扰工具调用包装解析 | 已有开放 PR：[#12790](https://github.com/zeroclaw-labs/zeroclaw/pull/12790)、[#12787](https://github.com/zeroclaw-labs/zeroclaw/pull/12787) |

本批数据没有独立的崩溃报告；这不等于项目不存在崩溃问题。

## 5. 功能请求与路线图信号

- **明确的新功能方向：原生本地 Turso 记忆后端。** [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) 面向新建存储、强调显式选用，目前仍在征询设计意见。依赖政策问题尚未解决，**不能据此判断会进入下一版本**。
- **近期候选更偏向安全与正确性修复。** 网关安全、插件来源验证、请求校验、记忆隔离均已有具体 PR，是明确的工程推进信号；但没有合并记录、里程碑或发布时间承诺，不能给出确定发布预测。参考：[#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792)、[#12789](https://github.com/zeroclaw-labs/zeroclaw/pull/12789)、[#12786](https://github.com/zeroclaw-labs/zeroclaw/pull/12786)。
- **默认安全配置可能改变部署体验。** 若容器默认配对提案合并，首次部署流程将更依赖配对功能正确工作，建议同步处理 UI 输入限制并补充端到端测试。参考：[#12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788)、[#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)。

## 6. 用户反馈摘要

**本批数据没有可供提炼的 Issue 评论，不能构造用户评价或满意度结论。** 唯一直接用户反馈来自 Issue 正文：

- **使用场景：** 在 0.8.7 Web 仪表盘输入网关生成的配对码。
- **具体痛点：** 输入框提示仍为“6-digit code”，且最多接受 6 个字符，与默认 32 位码冲突。
- **诉求：** 让前端输入规则与实际配对策略保持一致。
- **后续信号：** 标题注明是对 #11648 的跟进，说明报告者认为此前相关处理仍未覆盖该场景；仅凭当前摘要，无法确认旧问题的处理经过或回归原因。  
  来源：[Issue #12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)。

## 7. 待处理积压

**无法识别长期未响应积压：** 所列条目均创建于 11 月 28—29 日，且缺少历史响应、审查与 CI 数据，不宜将其标记为长期停滞。

建议维护者优先关注以下新近待处理项：

1. **为配对阻断问题确认负责人及修复关联。** 该 Issue 当前 0 评论，且与默认启用容器配对的提案形成直接联动风险。  
   链接：[#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)、[#12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788)。

2. **明确综合安全整改与专项 PR 的合并顺序。** 避免大范围变更与专项修复之间产生覆盖遗漏，并分别验证权限边界、网络访问和插件加载路径。  
   链接：[#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785)、[#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792)、[#12791](https://github.com/zeroclaw-labs/zeroclaw/pull/12791)、[#12789](https://github.com/zeroclaw-labs/zeroclaw/pull/12789)。

3. **优先验证记忆修复的数据隔离与持久化行为。** 应重点检查跨 agent 删除范围，以及重启后记忆替代结果是否保留。  
   链接：[#12786](https://github.com/zeroclaw-labs/zeroclaw/pull/12786)、[#12782](https://github.com/zeroclaw-labs/zeroclaw/pull/12782)。

**总体结论：今日呈现“修复提交活跃、审查交付待兑现”的状态。下一步最值得跟踪的不是 PR 数量继续增加，而是安全修复能否经测试完成合并，以及配对与记忆问题能否形成可验证的闭环。**

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*