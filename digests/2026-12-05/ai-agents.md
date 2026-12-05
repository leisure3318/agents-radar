# OpenClaw 生态日报 2026-12-05

> Issues: 75 | PRs: 55 | 覆盖项目: 13 个 | 生成时间: 2026-12-05 03:22 UTC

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
**日期：2026-12-05**  
**项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> **统计口径**：过去 24 小时更新了 75 条 Issues、55 条 PR，并收录 2 个新版本。以下分析基于提供的 50 条 Issue、30 条 PR 摘要及截断的 Release 说明；`CLOSED` 不等同于已合并或已修复，PR 评论数为 `undefined`，不能据此判断讨论热度。部分条目的更新时间显示为 12 月 4 日，本文按给定数据窗口纳入，不重新推定时间。

## 1. 今日速览

- **开发与问题处理活跃度较高**：Issues 中新开/活跃 36 条、关闭 39 条；PR 中待合并 40 条、已合并/关闭 15 条，问题关闭数量略高于新增/活跃数量，但不能据此判断总积压下降。[项目动态](https://github.com/openclaw/openclaw/activity)
- 发布方向呈现两条主线：稳定版加强**插件安装与消息准入安全**，Beta 版推进**单会话共享和角色权限管理**。[稳定版](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3) · [Beta](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1)
- 工程工作集中于会话状态、消息交付、启动/热重载一致性和升级迁移；WhatsApp 历史保留、重置后搜索、SSH 输入等问题已有对应 PR 关闭记录，但是否合入发布版本仍需核实。[PR #212783](https://github.com/openclaw/openclaw/pull/212783) · [PR #212746](https://github.com/openclaw/openclaw/pull/212746)
- **健康度判断：迭代积极，稳定性和安全边界仍承压。** 启动期间工具策略可能被绕过、后台命令输出可能进入无关会话，值得优先处理；相关条目目前仍处于开放或待审状态。[Issue #212753](https://github.com/openclaw/openclaw/issues/212753) · [PR #212835](https://github.com/openclaw/openclaw/pull/212835)

## 2. 版本发布

### v2026.12.3：安全加固为主

已提供的 Release 片段确认：

- **插件安装安全**：安装中断后残留的插件，在能力获得批准前不能加载，降低不完整安装绕过能力审批的风险。[发布说明](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3)
- **消息访问规则**：WhatsApp、Matrix 的 allowlist 没有可用条目时拒绝消息。片段后半部分被截断，无法确认其他关联规则的具体调整。[发布说明](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3)

**兼容与迁移注意事项**：
- 依赖上述消息渠道的用户应检查 allowlist 是否实际包含有效条目，否则可能出现消息不再被接收的行为变化。
- 曾发生插件安装中断的环境，应核对能力审批状态，不宜将插件未加载直接视为安装故障。
- **没有足够信息确认其他破坏性变更、数据库迁移或依赖要求变化**，升级前仍需查看完整 Release。[完整说明](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3)

### v2026.12.6-beta.1：单会话共享与权限协作

- **按会话共享，而非开放全部内容**：邀请他人以读取、建议或发送等权限参与特定会话，操作受角色限制。
- 可在 **Control UI 或 iPhone** 管理访问权限。
- 发布说明提到 iPhone 界面重新设计，但内容截断，无法进一步说明。[发布说明](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1)

**试用注意事项**：这是预发布版本，建议在独立环境验证会话与角色权限。已有报告涉及角色编辑未保存即被浏览器返回丢弃，以及未知价格被展示为 `$0.00/min`；后者已有开放修复 PR，尚不能视为已交付。[Issue #212778](https://github.com/openclaw/openclaw/issues/212778) · [PR #212838](https://github.com/openclaw/openclaw/pull/212838)

## 3. 项目进展

### 重要已关闭 PR：进展明确，合并状态待核实

| 方向 | 已关闭 PR | 对用户的价值 |
|---|---|---|
| 消息上下文保留 | [#212783](https://github.com/openclaw/openclaw/pull/212783) | 针对 WhatsApp 群组提及因队列满被拒后，历史消息丢出后续上下文的问题 |
| 历史可访问性 | [#212746](https://github.com/openclaw/openclaw/pull/212746) | 针对每日自动重置后，旧消息可被搜索却无法打开的问题 |
| 服务运维 | [#212809](https://github.com/openclaw/openclaw/pull/212809) | 重启后检查实际安装端口，避免 macOS 健康 Gateway 被误报为仍在启动 |
| 工具执行 | [#212806](https://github.com/openclaw/openclaw/pull/212806) | 避免向 SSH 沙箱管道粘贴多行 JSON 时插入终端转义字符 |
| 任务可观测性 | [#212656](https://github.com/openclaw/openclaw/pull/212656) | 区分历史失败与当前状态，并标明正在等待的下级任务 |

**推进程度判断**：今日更多是对已有功能的可靠性补强，而非大量新增功能。上述条目覆盖“消息进入—会话保留—搜索回溯—工具执行—状态呈现”的多个环节，有助于降低日常使用中的不一致；但不能把 15 条“已合并/关闭”全部计作已合入成果。[项目 PR 列表](https://github.com/openclaw/openclaw/pulls)

### 仍在推进的工程优化

- **模型请求前减少 transcript 复制**：降低大型工具结果带来的内存分配开销，PR 已标记可供维护者审阅。[PR #212824](https://github.com/openclaw/openclaw/pull/212824)
- **减少出站媒体清理的 CPU 与分配开销**：优化逐会话扫描中的环境复制，PR 仍开放。[PR #212829](https://github.com/openclaw/openclaw/pull/212829)

## 4. 社区热点

可见 Issue 最高仅 **3 条评论**，全部可见条目的 👍 为 0，因此今日更适合解读为“问题集中上报”，而非形成高热度讨论。

| 热点 | 可见互动 | 背后诉求 |
|---|---:|---|
| [#212774：长生命周期会话的记忆刷新永久失败](https://github.com/openclaw/openclaw/issues/212774) | 3 评论 | 用户需要长期主会话在反复重置后仍能可靠压缩、保存记忆，而非被累计历史上限阻断 |
| [#212297：将 Doctor 检查结果呈现在 Control UI](https://github.com/openclaw/openclaw/issues/212297) | 3 评论 | 从一次性 CLI 排障转向可持续的运维面板，要求逐项记录、检查时间和单项重试 |
| [#212545：OpenAI 插件重载后 WebRTC Talk 持续 502](https://github.com/openclaw/openclaw/issues/212545) | 2 评论 | 希望插件维护和热重载不破坏实时语音会话 |
| [#212721：ClawRouter 刷新后目录与实际调用不一致](https://github.com/openclaw/openclaw/issues/212721) | 2 评论 | “模型显示可选”应意味着实际可用，避免 UI、目录缓存和执行路径各自持有不同状态 |
| [#212761：备份迁移后绝对路径悬空](https://github.com/openclaw/openclaw/issues/212761) | 1 评论、有关联 PR | 用户期待备份不仅能还原文件，也能恢复可运行的 Agent 环境 |

PR 评论数据缺失，无法客观选出“讨论最多的 PR”；安全相关 [#212835](https://github.com/openclaw/openclaw/pull/212835) 的重要性来自影响范围，而非已知互动量。

## 5. Bug 与稳定性

以下按安全、可用性和数据完整性风险排序；保留原始优先级，不将报告视为已完成安全定性。

| 优先级 / 状态 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **P1 · OPEN · 安全待审** | [#212753](https://github.com/openclaw/openclaw/issues/212753)：Gateway 启动监听后约 2 秒内，`/tools/invoke` 可能先于插件注册执行工具，绕过 `before_tool_call` 策略 | 提供的数据中未见对应 PR |
| **P1 · 开放修复** | 私有后台命令原始输出可能进入无关 Telegram 用户下一轮模型输入，涉及会话隔离 | [#212835 OPEN](https://github.com/openclaw/openclaw/pull/212835)，尚需环境核验；明确不负责迟到回复的原路交付 |
| **P1 · OPEN** | [#212720](https://github.com/openclaw/openclaw/issues/212720)：从 2026.9.9 升级时，Doctor 无法取得状态库独占访问，升级失败 | [#212785 OPEN](https://github.com/openclaw/openclaw/pull/212785)，标注会话状态合并风险 |
| **P1 · OPEN** | [#212545](https://github.com/openclaw/openclaw/issues/212545)：OpenAI 插件重载后 WebRTC Talk 每次 offer 返回 502 | 未见对应 PR |
| **P1 · OPEN** | [#212721](https://github.com/openclaw/openclaw/issues/212721)：ClawRouter 刷新更新选择器，但聊天仍使用旧模型可用性 | 未见对应 PR |
| **P1 · CLOSED** | [#212708](https://github.com/openclaw/openclaw/issues/212708)：TUI 切换会话后按 Enter，可能将旧草稿发送至新会话 | 未展示对应 PR，关闭原因不明 |
| **P2 · OPEN** | [#212774](https://github.com/openclaw/openclaw/issues/212774)：累计历史超过 64 MiB 或 10,000 事件后，压缩前记忆刷新持续失败 | 未见对应 PR |
| **P2 · OPEN** | [#212828](https://github.com/openclaw/openclaw/issues/212828)：TLS 热重载接受过期证书并报告续期成功，导致新连接失败 | [#212837 OPEN](https://github.com/openclaw/openclaw/pull/212837) |
| **P2 · OPEN** | [#212761](https://github.com/openclaw/openclaw/issues/212761)：备份异地还原后，workspace/agentDir 仍指向旧绝对路径 | [#212762 OPEN](https://github.com/openclaw/openclaw/pull/212762)，等待作者，标注兼容及会话状态风险 |
| **P2 · OPEN** | [#212815](https://github.com/openclaw/openclaw/issues/212815)：删除最后一个使用 Codex 的 Agent 时，插件重载竞态可能使会话未被清理 | 未见对应 PR |

**稳定性共性**：问题集中在**生命周期边界**——启动、重载、重置、升级和删除时，不同组件对“当前状态”的理解不同。相比单点界面缺陷，这类问题更需要跨模块回归测试。[启动策略问题](https://github.com/openclaw/openclaw/issues/212753) · [删除竞态](https://github.com/openclaw/openclaw/issues/212815)

## 6. 功能请求与路线图信号

### 已有实现，值得关注后续版本

- **Control UI 内拉取本地模型**：支持通过 llmman 或 Ollama 在 Settings → Models 直接下载，减少远程 Gateway 用户必须登录主机运行命令的负担。PR 为 XL、等待作者，说明已有实现但仍需审查，不宜认定必进下一版。[PR #212713](https://github.com/openclaw/openclaw/pull/212713)
- **将可确定的周期自动化改为脚本执行**：针对“读取数值、比较阈值”类任务，避免每次调用完整模型轮次。具备降 token 消耗的潜力，但 PR 等待作者且标注消息交付风险。[PR #212538](https://github.com/openclaw/openclaw/pull/212538)
- **本地模型接入体验完善**：已有修复 PR 保留 llama.cpp 现有服务器模型的列表展示，并改善模型服务器不可达时的恢复提示。这些属于范围较小的修复，较大功能更接近后续补丁候选，但仍未合并。[PR #212840](https://github.com/openclaw/openclaw/pull/212840) · [PR #212836](https://github.com/openclaw/openclaw/pull/212836)

### 尚需产品决策的需求

- **Doctor 图形化运维面板**：逐项结果、最后检查时间、单项复查及后续历史记录；当前标记需要维护者评审和产品决策。[Issue #212297](https://github.com/openclaw/openclaw/issues/212297)
- **会话列表自定义列**：横向比较模型、token 与状态，而非逐行展开。[Issue #212812](https://github.com/openclaw/openclaw/issues/212812)
- **会话详情信息层级优化**：优先展示“是否运行、使用哪个模型”，降低技术标识和覆盖配置的干扰。[Issue #212813](https://github.com/openclaw/openclaw/issues/212813)

**路线图信号**：OpenClaw 正在从“可运行的个人助手”扩展至**支持协作权限、可管理、可观测、可控制成本的持续运行系统**；但这些是方向性判断，不代表官方版本承诺。[Beta 发布说明](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1)

## 7. 用户反馈摘要

> 未提供评论正文，以下仅提炼 Issue/PR 描述中的反馈，不构造用户引语或满意度结论。

- **长期运行用户关心记忆连续性**：会话重置不应让记忆刷新永久失效；后台命令即使跨 Gateway 重启完成，也应保留结果。[Issue #212774](https://github.com/openclaw/openclaw/issues/212774) · [PR #212825](https://github.com/openclaw/openclaw/pull/212825)
- **本地模型用户面对“能聊天但找不到模型”的认知冲突**：llama.cpp 默认模型可被使用，却不出现在列表和选择器中；故障提示还可能要求重复执行刚失败的命令。[Issue #212821](https://github.com/openclaw/openclaw/issues/212821) · [Issue #212820](https://github.com/openclaw/openclaw/issues/212820)
- **运维用户需要准确而非乐观的状态反馈**：过期证书被报为续期成功、健康服务被报为启动中，都会增加排障成本。[Issue #212828](https://github.com/openclaw/openclaw/issues/212828) · [Issue #212802](https://github.com/openclaw/openclaw/issues/212802)
- **多模态委派场景要求附件随指令到达**：Claude CLI 子任务收到引导文本却未收到截图，意味着任务信息不完整。[Issue #212832](https://github.com/openclaw/openclaw/issues/212832)
- **成本与权限配置需要可解释性**：未知价格不应显示为免费，角色编辑不应在导航离开时静默丢失。[Issue #212826](https://github.com/openclaw/openclaw/issues/212826) · [Issue #212778](https://github.com/openclaw/openclaw/issues/212778)

数据中没有足够的正面评价或评论内容，无法可靠总结“用户满意的地方”。

## 8. 待处理积压与维护者提醒

**无法识别真正的长期未响应积压**：可见条目主要创建于 12 月 4—5 日，且缺少维护者回复、评审和历史等待时间。以下是优先跟进清单，不应称为长期无人处理。

1. **先完成安全定性与隔离验证**：启动工具策略窗口和后台输出跨会话问题都涉及信任边界，建议优先明确受影响配置、修复范围及回归覆盖。[Issue #212753](https://github.com/openclaw/openclaw/issues/212753) · [PR #212835](https://github.com/openclaw/openclaw/pull/212835)
2. **关注尚未见修复 PR 的 P1**：WebRTC 插件热重载和 ClawRouter 目录刷新问题均有复现描述，应明确负责人及处理路径。[Issue #212545](https://github.com/openclaw/openclaw/issues/212545) · [Issue #212721](https://github.com/openclaw/openclaw/issues/212721)
3. **协调升级与备份恢复修复评审**：这类路径涉及用户状态，不能仅以修复代码规模判断风险；相关 PR 已标注会话状态或兼容性风险。[PR #212785](https://github.com/openclaw/openclaw/pull/212785) · [PR #212762](https://github.com/openclaw/openclaw/pull/212762)
4. **核实 CLOSED 条目的交付结果**：尤其是错会话草稿发送、WhatsApp 上下文和历史搜索问题，应补足关闭原因、合并记录和首次包含修复的版本，避免用户将“已关闭”误解为“已可升级解决”。[Issue #212708](https://github.com/openclaw/openclaw/issues/212708) · [PR #212783](https://github.com/openclaw/openclaw/pull/212783) · [PR #212746](https://github.com/openclaw/openclaw/pull/212746)

**结论**：今日最突出的积极信号是问题复现、修复提交和关闭处理均较活跃；主要风险则是安全策略、会话隔离与生命周期一致性仍有开放缺口。近期维护重点应是把这些修复转化为**可验证的合并、回归测试和明确的版本交付记录**，而不只是增加关闭数量。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-05｜覆盖 13 个项目**

> **口径说明**：以下基于给定的过去 24 小时更新快照，不代表仓库全量数据或独立核验结果。Issues、PR 数为窗口内更新条目数，不等同于新增数；`CLOSED` 不等同于已合并或已发布。“无活动”仅指本窗口未记录活动，不代表项目停滞。NanoClaw、CoPaw 的项目标识与条目来源仓库存在差异，相关判断沿用所给数据，归属仍需核实。

## 1. 生态全景

本次覆盖的 13 个项目中，**6 个有更新，合计 133 条 Issue、144 条 PR 更新**，其中 OpenClaw 与 Hermes Agent 占 Issue 更新的约 **94%**、PR 更新的约 **73%**，活动明显集中。生态的共同重心正从“增加工具和模型入口”，转向**长期运行可靠性、会话连续性、权限隔离与可观测性**。OpenClaw 同时推进安全加固和协作权限，Hermes Agent 聚焦多端、多 Profile 体验，ZeroClaw 则集中调整底层会话执行架构。多数可见成果仍是待审 PR 或关闭记录，尚不能等同于版本交付；当前更值得关注的是修复验证与发布闭环，而非单纯的活动数量。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 窗口内健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 75 | 55 | 收录 2 个版本：稳定版与 Beta | 活跃度高、发布路径可见；启动策略、会话隔离及升级可靠性仍承压 |
| **Hermes Agent** | 50 | 50 | 无新版本 | 反馈与开发密集；多 Profile 重连、数据保护、任务恢复是重点风险 |
| **ZeroClaw** | 0 | 27 | 无新版本 | 架构开发集中，27 条均待合并；需观察安全升级与重构交付 |
| **NanoBot** | 1 | 6 | 无新版本 | 以性能、技能兼容和体验打磨为主；4 条 PR 关闭，合并未确认 |
| **CoPaw**¹ | 5 | 5 | 无新版本 | 持续质量治理，全部开放；模型与浏览器阻断问题尚待修复 |
| **NanoClaw**¹ | 2 | 1 | 无新版本 | 低活动量，自动镜像维护仍运行；未见功能交付 |
| PicoClaw | 0 | 0 | 未记录 | 单日无活动，无法判断长期健康度 |
| NullClaw | 0 | 0 | 未记录 | 同上 |
| IronClaw | 0 | 0 | 未记录 | 同上 |
| LobsterAI | 0 | 0 | 未记录 | 同上 |
| TinyClaw | 0 | 0 | 未记录 | 同上 |
| Moltis | 0 | 0 | 未记录 | 同上 |
| ZeptoClaw | 0 | 0 | 未记录 | 同上 |
| **合计** | **133** | **144** | **收录 2 个版本，均来自 OpenClaw** | 活动集中，交付状态信息仍不完整 |

¹ NanoClaw 条目来源为 `nanocoai/nanoclaw`；CoPaw 条目来源为 `agentscope-ai/QwenPaw`。

**阅读要点**：ZeroClaw 的 27 条 PR 全部待合并，不能据此认定审查长期堵塞；OpenClaw、Hermes Agent 的关闭数量也不能直接转换为修复吞吐率。

## 3. OpenClaw 在生态中的定位

### 优势：可见能力覆盖最广，且有版本交付信号

OpenClaw 的动态同时覆盖消息渠道、会话记忆、工具执行、本地模型、语音、移动端、协作权限和运维管理。在本次样本中，它更接近一个**持续运行、跨渠道的个人助手平台**，而不仅是单一聊天客户端或 Agent 执行内核。

其主要相对优势包括：

- **协作能力更明确**：Beta 已描述单会话共享及读取、建议、发送等角色权限；其他项目本轮没有同等明确的协作发布信号。
- **管理能力覆盖面较宽**：Doctor 图形化、本地模型下载、会话成本展示及自动化降本均有需求或实现提案，但多数尚未交付。
- **稳定版与预发布版并行**：稳定版加强插件审批和消息准入，Beta 探索协作功能，在本窗口中呈现出更清晰的发布分工。

### 技术路线：平台整合与状态治理并行

| 对比对象 | 该项目本轮重心 | 与 OpenClaw 的主要区别 |
|---|---|---|
| Hermes Agent | Desktop、多 Profile、远程连接与跨端连续性 | 更突出客户端和工作环境连续性；OpenClaw 的渠道、权限与平台管理覆盖更显著 |
| ZeroClaw | Rust/Tokio 原生会话上下文统一 | 更偏底层执行链路治理；OpenClaw 本轮更多表现为现有平台各模块的一致性修补 |
| NanoBot | WebUI 性能、共享技能、凭据边界 | 迭代主题更集中；OpenClaw 的可见功能面和跨模块耦合面更大 |
| CoPaw | 模型接口、浏览器工具、Windows 测试 | 更聚焦接入兼容和工作流可靠性 |
| NanoClaw | Telegram 持续菜单、容器镜像维护 | 本轮以渠道交互和运行环境维护为主 |

**代价同样明显**：广泛集成使 OpenClaw 更容易在启动、重载、重置、迁移等边界暴露状态不一致。工具策略启动窗口、后台输出跨会话等报告尤其需要优先验证；功能广度不能替代安全隔离证明。

### 社区规模：当日活动领先，不宜外推总规模

OpenClaw 的 Issue 更新量为 Hermes Agent 的 **1.5 倍**，PR 更新量为其 **1.1 倍**，是本窗口活动最多的项目。但缺少贡献者数量、活跃用户、Stars 和长期趋势，**无法据此认定其总体社区最大**。可见 Issue 最高评论数仅约 3 条，也说明“更新密集”不等于“讨论热度高”。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与信号 |
|---|---|---|
| **会话生命周期一致性** | OpenClaw、Hermes Agent、ZeroClaw | OpenClaw 的重置、热重载及会话隔离；Hermes 的重连 Profile 绑定、压缩与 `/resume` 竞态；ZeroClaw 的跨 Tokio 任务上下文传播 |
| **长期记忆与上下文治理** | OpenClaw、Hermes Agent、ZeroClaw | 历史累计导致记忆刷新失败、压缩索引膨胀，以及结构化工具记录与上下文恢复 |
| **权限与信任边界** | OpenClaw、NanoBot、Hermes Agent、ZeroClaw | 插件能力审批、密钥可用但不可读、MCP 审批一致性、回调签名及审批结果分类 |
| **运行状态可解释性** | OpenClaw、Hermes Agent、ZeroClaw | Doctor 面板、子 Agent 归因、工具活动降噪、恢复事件记录、实际生效配置展示 |
| **模型与工具接入容错** | OpenClaw、Hermes Agent、CoPaw | 模型目录与实际可用性一致、上下文窗口配置准确、usage 空值与流式错误兼容 |
| **技能生态治理** | NanoBot、Hermes Agent | 共享技能目录的受限读取，以及技能内容分类、过期叙述检查与来源扩展 |
| **资源与成本控制** | OpenClaw、Hermes Agent、NanoClaw、NanoBot | 确定性任务脚本化、临时文件和容器卷清理、按需唤醒、WebUI 与网关性能优化 |

共同点并非所有项目都在增加同一种功能，而是开始面对同一类问题：**Agent 一旦长期运行、多端接入并拥有工具权限，状态、身份和资源边界就成为核心工程对象。**

## 5. 差异化定位分析

以下是根据当日动态归纳的定位，不替代项目完整产品定义。

| 项目 | 功能侧重 | 更匹配的用户场景 | 可见架构特征与取舍 |
|---|---|---|---|
| **OpenClaw** | 跨渠道助手、协作权限、管理与自动化 | 希望统一管理消息、模型和长期任务的个人及协作用户 | Gateway、插件和多端集成面广；收益是能力整合，代价是生命周期耦合复杂 |
| **Hermes Agent** | Desktop 体验、远程网关、多 Profile、技能与委派 | 多环境、多设备、长任务工作流用户 | Profile、会话存储与客户端恢复紧密关联；身份连续性是重点 |
| **ZeroClaw** | 原生会话执行、上下文传播、多入口统一 | 关注运行时一致性和底层扩展的开发者 | Rust/Tokio、共享会话 Hub、类型化对话；集中重构带来集成与审查负担 |
| **NanoBot** | WebUI、共享技能、接入体验 | 重视界面响应与技能复用的用户 | 本轮涉及 Python 网关、SQLite 和前端热路径；性能收益仍缺实测 |
| **CoPaw** | 模型与浏览器工作流、项目内 harness | 浏览器自动化及代码项目使用者 | 关注上游接口差异、CDP 身份和跨平台 Shell；兼容边界是主要挑战 |
| **NanoClaw** | Telegram 操作入口、容器运行维护 | 希望在聊天渠道触发和管理任务的用户 | 菜单唤醒仍是需求；具体状态持久化与唤醒实现尚未展示 |

其余 7 个项目没有本窗口活动，**不宜仅凭项目名称或“无更新”推断定位、架构或成熟度**。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活动、快速迭代：OpenClaw、Hermes Agent。**  
  两者均有大量反馈与修复动作。OpenClaw 同时扩展协作能力，Hermes 在 Desktop 重设计后集中修补体验和长期运行问题。

- **集中架构推进：ZeroClaw。**  
  27 条待合并 PR 显示明确的开发输入，但尚无当日合并。重点应观察重构依赖顺序、跨入口回归和安全升级验证。

- **质量巩固：NanoBot、CoPaw。**  
  NanoBot 偏性能与体验打磨，CoPaw 偏模型、浏览器和跨平台兼容。后者仍存在基础工作流阻断报告。

- **低量维护或单日静默：NanoClaw及其余 7 个项目。**  
  现有数据不足以区分成熟稳定、维护节奏较慢或短期停顿。

### 成熟度不能用单一排序替代

OpenClaw 的**发布可见性与功能广度**较突出；Hermes 的问题样本体现了较复杂的实际部署场景；ZeroClaw 的底层治理方向明确。但这些都不足以单独证明生产成熟度。

更可靠的比较指标应是：**高影响问题解决时长、修复首次发布版本、升级与恢复成功率、安全边界回归覆盖，以及审查是否依赖少数贡献者。** 当前数据对这些指标的支撑仍不足。

## 7. 值得关注的趋势信号

### ① 竞争焦点从“能执行”转向“能持续正确执行”

多个项目同时出现重连、压缩、重载和异步恢复问题，说明长生命周期使用正在成为重要需求。

**开发参考**：将启动、断线、重载、压缩、取消、升级和恢复纳入统一测试矩阵，而不是只测试单次正常对话。

### ② 会话身份正在成为基础设施，而非界面元数据

OpenClaw 的跨会话输出、Hermes 的错误 Profile 存储、ZeroClaw 的跨任务上下文传播虽表现不同，都涉及执行身份是否被完整保留。

**开发参考**：显式传递并校验 session、profile、parent/subagent 和授权上下文，避免依赖隐式全局状态或默认存储。

### ③ 权限模型正从“允许调用工具”走向细粒度授权

OpenClaw 的会话角色、NanoBot 的不可读凭据、Hermes 的审批入口问题共同表明，简单的工具白名单不足以覆盖真实工作流。

**开发参考**：区分“能使用凭据”与“能读取凭据”、“能查看会话”与“能发送消息”，并保证不同客户端的审批语义一致。

### ④ 可观测性需要同时做到准确与低噪声

用户既希望看到 Doctor 检查、任务归因和失败原因，也希望折叠工具调用噪声。信息越多并不自动意味着系统越可管理。

**开发参考**：默认突出当前状态、阻断原因和下一步操作，将完整执行轨迹作为可展开的诊断层。

### ⑤ 生态扩展正在带来治理成本

技能共享、技能商店扩展、插件评级和敏感数据披露表明，能力来源越丰富，来源可信度、内容时效与授权范围越重要。

**开发参考**：将来源、权限、版本和数据流向纳入技能及插件元数据，不要只提供搜索与安装能力。

### ⑥ 成本优化开始下沉到执行机制

脚本化确定性任务、按需唤醒、临时资源清理与热路径优化，说明降本不再只是选择更便宜的模型。

**开发参考**：按任务确定性选择执行路径，用事件触发代替不必要的常驻等待，并分别度量 token、计算、存储和延迟成本。

---

**综合判断**：本窗口中，OpenClaw 的平台广度和版本发布信号最突出，Hermes Agent 的多端工作流与质量修补密集，ZeroClaw 的底层会话架构投入最集中。对技术决策者而言，下一阶段最值得跟踪的不是谁提交了更多 PR，而是**谁能把会话一致性、安全边界和恢复能力转化为可验证、可升级获得的版本成果**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-05**  
**项目：**[HKUDS/nanobot](https://github.com/HKUDS/nanobot)  
**统计范围：**所提供的过去 24 小时更新数据；记录中的创建与更新时间均为 2026-12-04。

## 1. 今日速览

过去 24 小时，NanoBot 有 **1 条 Issue、6 条 PR 更新**，其中 **2 条 PR 待处理、4 条 PR 已关闭**，无新版本发布。开发活动主要集中在 **WebUI 性能与交互体验、受限项目中的技能读取兼容性，以及新用户入门文档**，样本内活跃度较好。社区新增的凭据隔离提案，将“智能体可以使用密钥、但不能读取密钥”这一安全边界问题推到台前。需要注意，数据仅标记相关 PR 为 `CLOSED`，**不能据此确认已合并或进入可用版本**；同时，评论数据不足，尚不能判断讨论热度。

## 2. 项目进展

以下为今日已关闭的重要 PR，代表本轮工作的主要方向，**实际落地状态仍需核实合并记录**。

| 方向 | 主要变化与价值 | 状态 |
|---|---|---|
| **WebUI 全链路性能** | [#6989](https://github.com/HKUDS/nanobot/pull/6989) 涉及前端渲染、流式输出、资源包与冷启动，以及 Python 网关、SQLite、HTTP 热路径优化。覆盖面较广，但摘要未提供具体测量结果，无法量化实际收益。 | 已关闭，合并未确认 |
| **共享技能目录兼容性** | [#6990](https://github.com/HKUDS/nanobot/pull/6990) 处理 `~/.agents/skills` 符号链接到共享技能集合时，网关跳过技能并反复告警的问题；拟允许受限项目读取该集合中的说明和引用文件，不新增写权限。 | 已关闭，合并未确认 |
| **聊天列表交互** | [#6991](https://github.com/HKUDS/nanobot/pull/6991) 提出悬停聊天计数即可打开列表，并精简标签、调整列表定位，减少切换聊天时的点击操作。 | 已关闭，合并未确认 |
| **分栏视觉修复** | [#6987](https://github.com/HKUDS/nanobot/pull/6987) 调整聊天面板阴影绘制，消除双聊天窗格中浮动工具栏下方的多余横线。 | 已关闭，合并未确认 |

**进展判断：**本轮工作偏向已有功能的打磨，而非大规模能力扩张。其中，[性能优化](https://github.com/HKUDS/nanobot/pull/6989)和[共享技能读取修复](https://github.com/HKUDS/nanobot/pull/6990)对日常可用性的潜在价值较高，但不能把关闭数量直接视为交付数量。

## 3. 社区热点

**当前无法按评论量或反应量评选真正的“最热讨论”**：唯一 Issue 为 0 评论、0 点赞；所有 PR 的评论数均为 `undefined`，不能视为零，且点赞均为 0。以下按议题影响力列出值得关注的事项：

- **凭据使用与读取权限分离：**[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992) 指出，现有配置文件、进程环境等路径可能让智能体在使用凭据的同时读取凭据原文。背后的诉求是建立更明确的秘密边界，而不只是更换存储位置。当前仍是需求提案，未见配套实现。
- **通知效率与隐私之间的平衡：**[PR #6988](https://github.com/HKUDS/nanobot/pull/6988) 拟在浏览器通知中提供可选回复预览，避免用户为短答案重新打开聊天；功能默认关闭，使预览内容暴露成为用户主动选择。
- **首次使用体验：**[PR #6993](https://github.com/HKUDS/nanobot/pull/6993) 拟精简 README，突出工作台展示、安装与快速开始，反映出项目在降低新用户理解和上手成本。

## 4. Bug 与稳定性

以下按**潜在影响**排序，并非项目官方严重性评级；本批数据没有新增崩溃或明确回归报告。

| 优先关注程度 | 问题与影响 | 是否有 fix PR |
|---|---|---|
| **高：安全边界风险，待评估** | [#6992](https://github.com/HKUDS/nanobot/issues/6992)：智能体使用凭据时也可能读取凭据原文。属于功能缺口与安全设计诉求，**并非已确认的泄露事件或漏洞通告**。 | 所给数据中未见 |
| **中：功能可用性** | [#6990](https://github.com/HKUDS/nanobot/pull/6990)：共享技能目录通过符号链接接入时可能被跳过，并在扫描时持续产生告警。 | 有；PR 已关闭，合并未确认 |
| **低：界面显示** | [#6987](https://github.com/HKUDS/nanobot/pull/6987)：双窗格布局出现多余横线，主要影响视觉体验。 | 有；PR 已关闭，合并未确认 |

另外，[#6989](https://github.com/HKUDS/nanobot/pull/6989) 同时触及多个性能热路径，后续值得重点核查流式输出、冷启动和网关接口的回归测试结果；这属于验证建议，不代表已发现新回归。

## 5. 功能请求与路线图信号

- **近期实现候选：通知回复预览。**[PR #6988](https://github.com/HKUDS/nanobot/pull/6988) 已处于开放状态，设置入口与默认行为均有说明，相比纯需求提案更接近可交付阶段；是否进入下一版本仍取决于评审和合并。
- **近期文档候选：README 重构。**[PR #6993](https://github.com/HKUDS/nanobot/pull/6993) 将信息组织转向“看见产品—安装—开始使用”，显示项目在加强面向首次访问者的引导。
- **中长期安全信号：不可读凭据。**[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992) 涉及智能体权限边界设计，潜在影响大，但目前没有实现 PR 或维护者承诺，不能判断会纳入下一版本。

## 6. 用户反馈摘要

**本批数据没有可供提炼的 Issue 评论**：[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992) 评论数为 0，因此无法呈现评论中的满意度或社区共识。以下仅来自 Issue 正文及 PR 作者描述：

- **安全授权痛点：**用户希望让助手完成需要认证的任务，但不希望助手获得可直接读取的密钥原文。来源：[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992)。
- **共享技能使用受阻：**通过符号链接复用技能集合的场景中，技能被忽略且产生重复告警，影响配置复用。来源：[PR #6990](https://github.com/HKUDS/nanobot/pull/6990)。
- **后台任务结果获取不够直接：**通用的“任务完成”通知无法呈现简短结果，需要重新打开聊天查看。来源：[PR #6988](https://github.com/HKUDS/nanobot/pull/6988)。

这些反馈体现了具体场景诉求，但尚不足以推断其在全部用户中的普遍程度。

## 7. 待处理积压

**无法识别长期未响应积压。**本批记录均创建于 2026-12-04，缺少历史存续时间及维护者响应信息。当前应关注的开放事项为：

| 待办 | 建议关注点 |
|---|---|
| [Issue #6992：凭据安全边界](https://github.com/HKUDS/nanobot/issues/6992) | 明确威胁模型、预期保护范围及实现方向，避免将需求直接等同于已确认漏洞。 |
| [PR #6988：通知回复预览](https://github.com/HKUDS/nanobot/pull/6988) | 核查默认关闭行为，以及通知展示敏感内容时的用户预期。 |
| [PR #6993：README 精简](https://github.com/HKUDS/nanobot/pull/6993) | 确保删减后安装入口、快速开始和架构文档仍易于发现。 |

**总体健康度：**项目在本统计窗口内保持了较集中的维护活动，工作重心清晰，兼顾体验、性能与兼容性。不过，合并状态、性能实测结果和社区讨论证据仍不完整；当前更适合评价为“维护活动积极”，而非认定“改进已交付、稳定性已提升”。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-05** · [GitHub 仓库](https://github.com/NousResearch/hermes-agent)

> **统计口径**：过去 24 小时共更新 50 条 Issue、50 条 PR；本日报基于其中展示的 30 条 Issue 和 20 条 PR 分析。PR 数据仅标注 OPEN/CLOSED，无法确认 CLOSED 是否已合并；评论正文及 PR 评论数不可用，因此不将关闭等同于修复上线，也不推断评论中的具体观点。

## 1. 今日速览

过去 24 小时，Hermes Agent 有 **44 条新开/活跃 Issue、6 条关闭 Issue，以及 35 条待合并、15 条已合并/关闭 PR 更新**，开发与反馈活跃度较高。今日没有新版本发布，工作重心集中在 **Desktop 重设计收尾、长会话与多 Profile 稳定性、远程认证及存储可靠性**。可见样本中，一批桌面交互问题已关闭，但断线恢复丢失会话、重复显示回复、文件保存失败导致内容丢失等问题仍值得优先关注。整体呈现“持续修复、需求密集进入”的状态，不能仅凭更新数量判断积压正在下降。  
相关：[桌面重连问题 #164361](https://github.com/NousResearch/hermes-agent/issues/164361) · [文件保存保护 PR #164363](https://github.com/NousResearch/hermes-agent/pull/164363)

## 2. 项目进展

### 已关闭事项：桌面体验问题有所收敛，核心修复状态仍需核实

| 事项 | 今日状态与进展判断 |
|---|---|
| [上下文压缩反复注入归档索引 #164339](https://github.com/NousResearch/hermes-agent/issues/164339) | **Issue 已关闭**。报告涉及上下文基线不断增长、最终破坏压缩能力，是长会话的重要稳定性问题；当前数据未提供对应修复 PR 或关闭原因，尚不能确认解决方式。 |
| [内嵌浏览器无法关闭 #164259](https://github.com/NousResearch/hermes-agent/issues/164259) | **Issue 已关闭**。属于 Desktop 重设计中的明显交互缺口，但是否随代码修复关闭需进一步核实。 |
| [页面标题位置不一致 #164223](https://github.com/NousResearch/hermes-agent/issues/164223)、[侧栏折叠提示位置异常 #164224](https://github.com/NousResearch/hermes-agent/issues/164224) | **Issue 已关闭**，反映重设计正在清理跨页面一致性与操作提示问题。 |
| [设置面包屑无响应 #164219](https://github.com/NousResearch/hermes-agent/issues/164219)、[头像操作按钮错位 #164218](https://github.com/NousResearch/hermes-agent/issues/164218) | **Issue 已关闭**，主要属于设置页交互与布局收尾。 |
| [启用插件后提示需要重启 PR #164356](https://github.com/NousResearch/hermes-agent/pull/164356) | **PR 已关闭，合并状态未知**。提案通过重启标记和一键重启，避免用户误以为插件已立即生效；不能计为已交付。 |

此外，可见 CLOSED PR 中有多条是自动格式化任务，不宜将其计为实质功能交付：[PR #164379](https://github.com/NousResearch/hermes-agent/pull/164379)、[PR #164378](https://github.com/NousResearch/hermes-agent/pull/164378)、[PR #164372](https://github.com/NousResearch/hermes-agent/pull/164372)。

### 待合并进展：从界面修补扩展到长期运行可靠性

- **资源清理**：为所有 Profile 按小时清理过期 scratch 文件，并随 Docker 沙箱容器移除其关联卷，针对长期运行的磁盘占用问题。两项均为 OPEN。  
  [PR #164386](https://github.com/NousResearch/hermes-agent/pull/164386) · [PR #164382](https://github.com/NousResearch/hermes-agent/pull/164382)
- **会话一致性**：修复 Telegram 话题在压缩期间执行 `/resume` 后，被旧会话的压缩完成事件切回的问题，PR 为 OPEN。  
  [PR #164373](https://github.com/NousResearch/hermes-agent/pull/164373)
- **远程认证**：Webapp MCP OAuth 改用网关公共回调地址，目标是解决远程部署下本机回环地址不可达的问题，PR 为 OPEN。  
  [PR #164358](https://github.com/NousResearch/hermes-agent/pull/164358)

**进展判断**：今天可确认的成果主要是问题关闭与修复方案进入评审，尚不足以认定新能力已经发布；工程投入正在覆盖更深层的持久化、会话生命周期和多环境部署问题。

## 3. 社区热点

可见 Issue 的最高评论数仅为 **3 条**，且展示项均为 **0 个 👍**，因此以下属于相对热点，而非大规模社区共识；PR 评论数缺失，无法参与热度排名。

| 热点 | 互动 | 背后的诉求 |
|---|---:|---|
| [工具活动折叠为耗时摘要 #164236](https://github.com/NousResearch/hermes-agent/issues/164236) | 3 评论 | 长任务产生大量 Thought 与工具调用行，挤散真正的对话内容。用户需要“保留过程透明度，但默认降低信息噪声”。 |
| [Desktop 重连后会话失效 #164361](https://github.com/NousResearch/hermes-agent/issues/164361) | 2 评论 | 多 Profile、远程网关场景中，重连落到默认 Profile 存储，出现 `4001 not_found`。诉求是恢复过程必须保持会话与 Profile 绑定。 |
| [上下文压缩索引膨胀 #164339](https://github.com/NousResearch/hermes-agent/issues/164339) | 1 评论，已关闭 | 长期 WhatsApp 运维会话暴露压缩机制的累积性问题，说明长生命周期使用对上下文管理提出更高要求。 |
| [MCP 重载无法确认 #164285](https://github.com/NousResearch/hermes-agent/issues/164285) | 1 评论 | TUI 接入共享网关后，命令返回 `confirm_required` 却没有交互入口，反映跨客户端审批机制不一致。 |
| [公开新闻 URL 被密钥检测误拦截 #164266](https://github.com/NousResearch/hermes-agent/issues/164266) | 1 评论 | 安全规则误伤普通网页提取，影响研究和新闻阅读工作流；已有 [修复 PR #164360](https://github.com/NousResearch/hermes-agent/pull/164360)，尚未合并。 |

## 4. Bug 与稳定性

以下按**潜在影响**排序，不替代仓库原有 P2/P3 标签。“未见修复 PR”仅指本次提供的样本中未展示。

| 关注级别 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：数据完整性** | Desktop 保存文件时，磁盘写满或应用中途退出可能留下空文件或残片。 | [PR #164363](https://github.com/NousResearch/hermes-agent/pull/164363) **OPEN**，拟采用同目录暂存后替换，保留旧内容。 |
| **高：会话可用性** | 多 Profile 环境断线重连后落入错误存储，聊天被视为不存在。 | [Issue #164361](https://github.com/NousResearch/hermes-agent/issues/164361) **OPEN**；未见修复 PR。 |
| **高：运行环境隔离** | `HERMES_HOME` overlay 启动可能将共享 checkout 的启动器重新绑定到临时存储中的 Python。 | [Issue #164381](https://github.com/NousResearch/hermes-agent/issues/164381) **OPEN**；未见修复 PR。 |
| **高：任务恢复** | 异步委派子任务在运行中被硬中断后，没有触发自动恢复，记录最终静默过期。 | [Issue #164344](https://github.com/NousResearch/hermes-agent/issues/164344) **OPEN**；未见修复 PR。 |
| **中高：长会话稳定性** | 压缩后仍反复带入完整归档索引，导致上下文基线增长。 | [Issue #164339](https://github.com/NousResearch/hermes-agent/issues/164339) **CLOSED**；关闭原因及修复交付状态未知。 |
| **中：回复一致性** | 慢工具运行期间 WebSocket 重连后，同一回复显示两次。当前报告指向显示重复，不能据此认定模型重复执行。 | [Issue #164357](https://github.com/NousResearch/hermes-agent/issues/164357) **OPEN**；未见修复 PR。 |
| **中：模型上下文配置** | 报告称 Bedrock `amazon.ergo-1.0` 缺少上下文表项，1M 窗口被按 128K 处理，过早压缩。 | [Issue #164374](https://github.com/NousResearch/hermes-agent/issues/164374) **OPEN**；未见对应修复 PR。 |
| **中：认证与可诊断性** | 浏览器授权完成后，网关因应用连接数上限拒绝交换令牌，Desktop 未清楚展示原因。 | [Issue #164365](https://github.com/NousResearch/hermes-agent/issues/164365) **OPEN**；未见修复 PR。 |
| **中：网络与工具可用性** | Matrix 代理解析忽略 `NO_PROXY`；TUI 的 MCP 重载确认缺失。 | [Issue #164320](https://github.com/NousResearch/hermes-agent/issues/164320) · [Issue #164285](https://github.com/NousResearch/hermes-agent/issues/164285)，均 **OPEN**；未见修复 PR。 |
| **中：安全规则误报** | URL 路径中 `sk-` 等前缀触发密钥拦截，普通新闻页面无法提取。 | [Issue #164266](https://github.com/NousResearch/hermes-agent/issues/164266) → [PR #164360](https://github.com/NousResearch/hermes-agent/pull/164360)，**OPEN**。 |

**安全与信任补充**：

- [PR #164362](https://github.com/NousResearch/hermes-agent/pull/164362) 拟支持 Foil 生命周期回调的 `t=/v1=` HMAC 签名验证，目前 OPEN；仅凭摘要不能推断现有实现存在可利用的鉴权绕过。
- [PR #164385](https://github.com/NousResearch/hermes-agent/pull/164385) 拟将 Laso Finance 目录标记调整回 community，并披露身份证照片、人脸核验结果及 SSN 向发卡方共享的行为。它体现出插件来源评级与敏感信息披露需要更严格的治理，目前尚未合并。

## 5. 功能请求与路线图信号

| 方向 | 需求与实现信号 | 近期判断 |
|---|---|---|
| **大上下文模型支持** | Codex 订阅模型增加或修正 `-900k` 选项。见 [PR #164371](https://github.com/NousResearch/hermes-agent/pull/164371)。 | **已有 OPEN PR，落地路径较清晰**，但不是版本承诺。 |
| **Skills 内容治理** | 区分行为、信息和流程日志，并增加 `dated-narration` 提示，减少技能正文混入过期操作历史。见 [Issue #164369](https://github.com/NousResearch/hermes-agent/issues/164369)、[PR #164370](https://github.com/NousResearch/hermes-agent/pull/164370)、[PR #164368](https://github.com/NousResearch/hermes-agent/pull/164368)。 | **文档与检查规则均有 OPEN PR**，实现信号较强。 |
| **Skills 来源扩展** | 将 Skill Store 33 加入 Skills Hub 搜索来源。见 [PR #164359](https://github.com/NousResearch/hermes-agent/pull/164359)。 | 已进入贡献流程，仍待评审。 |
| **子智能体可观测性** | 工具/API hooks 携带 `subagent_id` 与 `parent_session_id`，便于归因委派任务。见 [Issue #164383](https://github.com/NousResearch/hermes-agent/issues/164383)。 | 未见实现 PR，但对多智能体监控和成本分析有直接价值。 |
| **跨端连续工作** | 草稿跨设备同步、浏览器会话跨本地/云端/Desktop 迁移。见 [Issue #164347](https://github.com/NousResearch/hermes-agent/issues/164347)、[Issue #164345](https://github.com/NousResearch/hermes-agent/issues/164345)。 | 方向明确，但涉及同步、身份与状态管理，不能判断会进入下一版本。 |
| **动态页面与多模态入口** | 页面数据变更后自动刷新；模型选择器展示图像、视频、音频输出模型。见 [Issue #164346](https://github.com/NousResearch/hermes-agent/issues/164346)、[Issue #164367](https://github.com/NousResearch/hermes-agent/issues/164367)。 | 仍是需求信号；尤其应区分“选择器可见”与“端到端生成能力已支持”。 |
| **低成本设备部署** | ARMv7/armv7l Linux 安装支持。见 [Issue #164323](https://github.com/NousResearch/hermes-agent/issues/164323)。 | 未见实现 PR，体现单板机部署需求。 |

## 6. 用户反馈摘要

**资料未提供评论正文，以下从 Issue 描述提炼，不作为评论引语或满意度调查结果。**

- **远程、多 Profile 已是实际工作场景**：用户不仅在单机聊天，还通过 Desktop 连接远程网关，并使用 overlay 或独立 Profile。当前痛点是重连和启动过程中环境身份未保持一致。  
  [#164361](https://github.com/NousResearch/hermes-agent/issues/164361) · [#164381](https://github.com/NousResearch/hermes-agent/issues/164381)
- **长会话与慢工具运行更容易暴露状态问题**：WhatsApp 运维会话遇到压缩膨胀，Desktop 慢工具任务遇到重连重复显示，异步委派任务遇到中断后不恢复。  
  [#164339](https://github.com/NousResearch/hermes-agent/issues/164339) · [#164357](https://github.com/NousResearch/hermes-agent/issues/164357) · [#164344](https://github.com/NousResearch/hermes-agent/issues/164344)
- **重设计的不满既有视觉细节，也有工作流退化**：图像缩放控件遮挡小图、图标像素化影响观感；新聊天按钮不能拖入分屏、例行任务挤占最近聊天则直接影响操作效率。  
  [#164253](https://github.com/NousResearch/hermes-agent/issues/164253) · [#164252](https://github.com/NousResearch/hermes-agent/issues/164252) · [#164317](https://github.com/NousResearch/hermes-agent/issues/164317) · [#164318](https://github.com/NousResearch/hermes-agent/issues/164318)
- **用户期待“换窗口、换设备但不中断工作”**：未发送草稿、浏览器登录状态、动态仪表盘都需要延续，而不是重新创建。  
  [#164347](https://github.com/NousResearch/hermes-agent/issues/164347) · [#164345](https://github.com/NousResearch/hermes-agent/issues/164345) · [#164346](https://github.com/NousResearch/hermes-agent/issues/164346)

当前样本没有明确的正向满意度评价，不宜把问题关闭直接解释为用户满意。

## 7. 待处理积压与维护建议

**无法识别真正的“长期未响应”积压**：展示条目均创建于 12 月 4—5 日，且没有维护者回复时间或评审等待时长。以下应视为优先跟进队列，而非长期无人处理的认定。

1. **优先确认高影响故障是否可复现、是否有负责人**：多 Profile 重连丢会话、overlay 启动器重绑定、委派自动恢复失效，当前均未见对应修复 PR。  
   [#164361](https://github.com/NousResearch/hermes-agent/issues/164361) · [#164381](https://github.com/NousResearch/hermes-agent/issues/164381) · [#164344](https://github.com/NousResearch/hermes-agent/issues/164344)
2. **优先评审数据保护与长期运行修复**：原子保存、scratch 周期清理、Docker 卷清理的收益直接关系到用户数据和磁盘健康。  
   [PR #164363](https://github.com/NousResearch/hermes-agent/pull/164363) · [PR #164386](https://github.com/NousResearch/hermes-agent/pull/164386) · [PR #164382](https://github.com/NousResearch/hermes-agent/pull/164382)
3. **补全关闭事项的交付链路**：为压缩故障及桌面问题关联修复提交、测试与目标版本，降低“已关闭但用户不知道何时可用”的沟通成本。  
   [#164339](https://github.com/NousResearch/hermes-agent/issues/164339) · [#164259](https://github.com/NousResearch/hermes-agent/issues/164259)
4. **将 Desktop 零散反馈归入回归测试矩阵**：覆盖重连、分屏拖拽、设置覆盖层、返回导航和最近会话筛选，避免只逐条修补布局。  
   [#164317](https://github.com/NousResearch/hermes-agent/issues/164317) · [#164376](https://github.com/NousResearch/hermes-agent/issues/164376) · [#164377](https://github.com/NousResearch/hermes-agent/issues/164377) · [#164318](https://github.com/NousResearch/hermes-agent/issues/164318)

**综合健康度判断**：项目贡献与反馈循环活跃，可靠性修复方向明确；当前主要风险不是缺少开发动作，而是多端、多 Profile、长生命周期任务中的状态一致性，以及待评审修复能否及时转化为可验证的版本交付。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报｜2026-12-05

> **统计范围**：所提供的过去 24 小时更新记录，条目创建及更新日期均为 2026-12-04。  
> **数据说明**：项目标识为 `qwibitai/nanoclaw`，但条目来源标注为 `nanocoai/nanoclaw`；下文按条目来源构造 GitHub 链接，仓库归属差异需进一步核实。

## 1. 今日速览

过去 24 小时共更新 **2 条 Issue、1 条 PR**，未发布新版本，整体活跃度偏低。唯一开放的功能请求聚焦 Telegram 持续交互菜单，反映出用户希望将聊天界面从“一次性问答”扩展为可反复使用的操作入口。开发侧新增一条机器人提交的加固镜像刷新 PR，但尚未合并，不能视为已交付更新。今日没有实质性功能 PR 合并，也未见新增 Bug 报告；由于样本量较小，暂不足以判断项目长期健康度或稳定性趋势。  
相关：[Telegram 菜单需求 #4635](https://github.com/nanocoai/nanoclaw/issues/4635) · [镜像刷新 PR #4634](https://github.com/nanocoai/nanoclaw/pull/4634)

## 2. 项目进展

### 加固镜像刷新进入待合并阶段

[PR #4634：agent-images: v2026.11.0 → v2026.11.0-20261204T0459](https://github.com/nanocoai/nanoclaw/pull/4634)

- **提交者**：`nanoclaw-image-refresh[bot]`
- **状态**：开放，尚未合并。
- **变更内容**：将 `v2026.11.0` 对应的加固镜像更新为 `v2026.11.0-20261204T0459`，替换所引用的容器镜像摘要。
- **进展判断**：属于运行环境维护，而非新增用户功能。摘要未披露具体漏洞、依赖变更或兼容性影响，不能据此认定其修复了某个安全问题。

**今日实际交付有限**：没有 PR 合并或关闭记录；唯一关闭的 Issue 是误提交清理，不代表功能或缺陷处理取得进展。  
相关：[误提交 Issue #4636](https://github.com/nanocoai/nanoclaw/issues/4636)

## 3. 社区热点

### Telegram 持续交互菜单是今日最值得关注的需求

[Issue #4635：Telegram menus: one message with pages, toggles and buttons that can wake the agent](https://github.com/nanocoai/nanoclaw/issues/4635)

- **互动数据**：0 条评论、0 个 👍，目前尚未形成讨论热度。
- **需求背景**：
  - `ask_user_question` 支持一次性提问，但等待点击时会保持容器运行。
  - `send_card` 可以发送带链接按钮的卡片，但不能满足分页、设置切换和持续复用等需求。
- **背后诉求**：用户希望在 Telegram 内保留一个可反复操作的交互入口，并通过按钮在需要时唤醒智能体，减少对持续运行容器和一次性会话的依赖。

其余条目中，[#4636](https://github.com/nanocoai/nanoclaw/issues/4636) 为误提交且无互动；[PR #4634](https://github.com/nanocoai/nanoclaw/pull/4634) 的评论数字段缺失，不能按 0 条评论处理。因此，今日没有数据支持认定某一条目属于“高热度讨论”。

## 4. Bug 与稳定性

**今日提供的数据中，没有明确的 Bug、崩溃或回归报告，暂无可按严重程度排列的缺陷清单。**

| 条目 | 性质与稳定性判断 | Fix PR 状态 |
|---|---|---|
| [#4635 Telegram 菜单](https://github.com/nanocoai/nanoclaw/issues/4635) | 交互能力缺口，不宜归类为已确认 Bug | 所给数据中未见对应实现或修复 PR |
| [#4634 镜像刷新](https://github.com/nanocoai/nanoclaw/pull/4634) | 加固镜像更新；具体修复内容及严重性未知 | PR 开放，尚未合并 |

**维护关注点**：建议为镜像刷新补充变更清单、验证结果和兼容性说明，以便判断升级收益与风险。现有摘要不足以支持紧急安全升级结论。  
相关：[PR #4634](https://github.com/nanocoai/nanoclaw/pull/4634)

## 5. 功能请求与路线图信号

### 从一次性问答向持续交互入口扩展

[Issue #4635](https://github.com/nanocoai/nanoclaw/issues/4635) 提出的能力包括：

- 在同一条 Telegram 消息内分页浏览。
- 使用开关切换设置。
- 保留可重复使用的按钮。
- 通过按钮交互唤醒智能体。

**路线图判断**：该需求为 Telegram 渠道的产品演进提供了明确信号，但目前没有维护者回应、关联实现 PR 或版本承诺，不能判断它会进入下一版本。

相比之下，[镜像刷新 PR #4634](https://github.com/nanocoai/nanoclaw/pull/4634) 已有具体变更，短期落地路径更明确；不过它属于现有版本的镜像维护，并不意味着即将发布新版本。

## 6. 用户反馈摘要

**当前没有可提炼的 Issue 评论反馈**：两条 Issue 评论数均为 0。以下仅依据 Issue 正文摘要，不代表社区共识。

- **真实痛点**：现有 Telegram 交互方式难以承载可长期保留、反复操作的菜单；一次性提问还需要保持容器等待点击。
- **使用场景**：分页查看内容、调整设置，以及在后续操作时重新触发智能体。
- **满意度信号**：作者指出了现有能力与目标体验之间的差距，但未提供整体满意度评价，也没有其他用户附和或反对。  
  来源：[Issue #4635](https://github.com/nanocoai/nanoclaw/issues/4635)

另有一名用户明确表示 Issue 开错仓库并致歉，该条已关闭，不属于产品体验反馈。  
来源：[Issue #4636](https://github.com/nanocoai/nanoclaw/issues/4636)

## 7. 待处理积压

**无法识别长期积压**：所给条目均为 2026-12-04 创建，缺少历史待办、维护者响应时间和完整讨论记录，不宜将其标为长期未响应。

当前建议关注的待办：

| 待办 | 建议下一步 | 当前信号 |
|---|---|---|
| [#4635 Telegram 菜单需求](https://github.com/nanocoai/nanoclaw/issues/4635) | 进行需求分诊，明确菜单状态、按钮生命周期及唤醒机制等实现边界 | 尚无评论，未见关联 PR |
| [#4634 加固镜像刷新](https://github.com/nanocoai/nanoclaw/pull/4634) | 审查镜像差异、测试结果及升级必要性 | 机器人已提交，等待审查与合并 |

**健康度结论**：今日呈现“低活动量、维护自动化仍在运行、出现明确交互能力需求”的状态。尚无缺陷激增或讨论失控的迹象，但也缺少合并交付和维护者响应数据，暂不能对项目持续交付能力作更强判断。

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

# CoPaw 项目动态日报｜2026-12-05

> **数据口径**：基于所提供的过去 24 小时快照。项目名为 CoPaw，但条目链接均指向 `agentscope-ai/QwenPaw`，下文按数据中的仓库路径生成链接。部分条目更新时间为 12 月 4 日，仍按所给窗口统计；未提供完整评论正文、CI 结果及历史积压数据。

## 1. 今日速览

过去 24 小时共有 **5 条 Issue、5 条 PR 更新**，全部处于开放状态，**无合并、关闭或新版本发布**。活动主要集中在模型调用可靠性、浏览器工具可用性、聊天界面稳定性，以及 Windows 测试与配置文档改进。5 条 PR 均由同一位贡献者提交，显示出持续的维护投入，但当前样本中的贡献来源较集中。总体看，项目处于**有持续活动、以质量治理为主、成果尚待合入验证**的阶段；其中模型调用失败与浏览器无法启动是最值得优先关注的用户阻断问题。

## 2. 项目进展

**本窗口无已合并或已关闭 PR，因此无法确认已有功能或修复正式落地。** 当前推进主要体现为以下待审变更：

| 方向 | 待合并进展 | 预期价值与当前边界 |
|---|---|---|
| 模型服务容错 | [#9073：重试无状态码的流式过载错误](https://github.com/agentscope-ai/QwenPaw/pull/9073) | 处理网关返回 HTTP 200、随后通过 SSE 报告过载但不带状态码的情况，拟改善瞬时过载恢复能力；尚未合入。 |
| Windows Shell 测试 | [#9074：集成测试使用 Windows 原生命令](https://github.com/agentscope-ai/QwenPaw/pull/9074) | 避免 POSIX 命令在 PowerShell 中未覆盖预期成功路径，提升跨平台测试有效性。 |
| Windows 插件测试 | [#9068：允许旧版生命周期探测完成](https://github.com/agentscope-ai/QwenPaw/pull/9068) | 针对多次启动 Python 进程、重复采集宿主模块证据造成的超时，改善测试可靠性。 |
| 贡献流程 | [#9072：说明如何复现 pre-commit CI](https://github.com/agentscope-ai/QwenPaw/pull/9072) | 澄清本地贡献环境与 CI 依赖配置不同的问题，降低复现和排查成本。 |
| 配置接口文档 | [#9069：说明环境变量 API 行为](https://github.com/agentscope-ai/QwenPaw/pull/9069) | 明确 PUT 为全量替换、PATCH 为合并更新，并补充相关接口文档，降低误配置风险。 |

**进展判断**：本轮更接近“补齐可靠性与开发基础设施”，而非扩展新能力；实际交付进度仍取决于后续评审、CI 与合并情况。

## 3. 社区热点

整体讨论量较低：5 条 Issue 合计 **6 条评论、0 个 👍**；PR 评论数未提供，不能据此视为零。以下是当前可见的主要讨论点：

- **聊天窗格间歇性清空：评论数最高，为 2 条。**  
  [Issue #9071](https://github.com/agentscope-ai/QwenPaw/issues/9071) 报告发送消息后聊天列表偶发空白，待助手回复结束后自行恢复。其背后诉求不仅是避免报错，还包括确保异步对话期间的界面连续性，并限制失败请求的重复重试。

- **模型兼容性与核心调用链可靠性。**  
  [Issue #9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) 有 1 条评论：使用 `agent2api` 服务模型时，空值 token 用量字段触发校验失败，连简单问候也无法完成。用户需要框架兼容不同上游服务的 usage 返回差异。

- **浏览器工具的环境适配与身份语义。**  
  [Issue #9076](https://github.com/agentscope-ai/QwenPaw/issues/9076) 和 [Issue #9075](https://github.com/agentscope-ai/QwenPaw/issues/9075) 各有 1 条评论，分别涉及 Linux 浏览器误识别，以及连接现有 CDP 浏览器时 `avatar`、`guest` 与上下文的关系。两者共同反映出浏览器能力在“自动发现”和“配置可理解性”上的摩擦。

## 4. Bug 与稳定性

以下优先级根据**所报告场景的阻断程度**评估，并非维护者正式定级。

| 优先级 | 问题与影响 | 受影响范围 | 是否已有 fix PR |
|---|---|---|---|
| **高：模型调用阻断** | [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)：`input_tokens` / `output_tokens` 为 `null`，导致 `ModelCallEndEvent` 校验失败；报告称每轮调用均失败。 | QwenPaw `2.3.0.post1`、AgentScope `2.0.10`，使用 `agent2api` 的指定模型场景。 | **所给数据中未见对应修复 PR。** |
| **高：浏览器工具不可用** | [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)：默认浏览器探测将非浏览器程序误判为 Chromium，实际尝试启动 `/usr/bin/kfmclient`，导致工具启动失败。 | Debian 13 / KDE Plasma、Python 3.13、pip 安装的 `2.3.0.post1`。 | **所给数据中未见对应修复 PR。** |
| **中高：交互异常与无界重试** | [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)：客户端随机 UUID 用作历史游标后返回 HTTP 400，并伴随前端无界重试；聊天窗格间歇性空白。 | `2.3.1b2` 桌面控制台；报告称回复完成后界面可恢复。 | **所给数据中未见对应修复 PR。** |
| **中：流式过载恢复不足** | [#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)：上游流式错误无状态码时被归为未知错误，未进入预期重试路径。 | 特定 OpenAI 兼容网关的 SSE 过载响应。 | **已有待合并修复 PR，即 #9073。** |

**稳定性判断**：问题分布于模型接入、浏览器发现和前端历史加载三个不同边界，暂不能归因为单一回归。尤其需要注意，[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073) 处理的是过载重试，**不能视为** [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) 的空值校验修复。

## 5. 功能请求与路线图信号

- **将智能体内部文件集中到 `.qwenpaw/`。**  
  [Issue #9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) 希望避免 harness 在项目根目录生成大量内部文件和目录。这指向“接入已有代码项目时减少侵入性”的产品诉求。当前无对应 PR，**尚无依据判断会进入下一版本**。

- **补齐 CDP 连接与身份上下文说明。**  
  [Issue #9075](https://github.com/agentscope-ai/QwenPaw/issues/9075) 请求明确必需的 `cdp_url`，并解释连接现有 Chrome 时各身份使用哪个上下文。它与当前文档完善方向一致，但没有直接配套 PR，不能视为已排期。

- **近期候选以容错和文档改进为主。**  
  [#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)、[#9069](https://github.com/agentscope-ai/QwenPaw/pull/9069)、[#9072](https://github.com/agentscope-ai/QwenPaw/pull/9072) 已形成具体变更，较仅有 Issue 的需求更接近交付；但全部仍开放，**不代表已承诺随下一版本发布**。

## 6. 用户反馈摘要

> 未提供评论正文，以下仅从 Issue 描述提炼，不推断评论中的态度或维护者回应。

- **已有明确正向反馈，但项目整洁度影响使用体验。**  
  [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) 作者明确表示喜欢 harness、总体使用满意，同时认为生成文件散落项目根目录是重要可用性问题。

- **基础对话成功率优先于高级能力。**  
  [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) 中连“你好”这类简单输入也失败，说明在该接入场景中，用户痛点是基础调用链被阻断，而非模型回答质量。

- **真实桌面环境需要更稳健的自动适配。**  
  [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076) 展示了 Debian/KDE 用户的使用环境；错误识别浏览器会使整个 browser 工具不可用，而不只是体验降级。

- **可恢复的界面问题仍会损害可用性。**  
  [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071) 虽会在回复结束后恢复，但发送消息后历史区域突然空白，仍会干扰用户判断对话是否正常进行。

## 7. 待处理积压与维护提醒

**无法据此识别“长期未响应”积压。** 本次条目均创建于 12 月 4—5 日，且缺少维护者回复、评审和历史等待时长数据，不宜将其标记为长期搁置。

建议维护者按以下顺序关注当前开放队列：

1. **优先确认两个功能阻断问题的复现与责任边界**：模型 usage 空值校验 [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)，以及 Linux 浏览器误识别 [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)。
2. **排查历史游标契约和前端重试终止条件**，避免间歇性界面异常继续放大请求失败影响：[ #9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)。
3. **评审已有可靠性修复及跨平台测试变更**：[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)、[#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074)、[#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068)，将贡献活动转化为可验证的质量收益。
4. **减少配置误用与支持成本**：推进环境变量 API 文档 [#9069](https://github.com/agentscope-ai/QwenPaw/pull/9069)，并明确 CDP 文档请求 [#9075](https://github.com/agentscope-ai/QwenPaw/issues/9075) 的处理方案。

**今日结论**：项目有持续维护活动，但本窗口尚无合入或发布成果。下一阶段最关键的健康度信号，是高影响 Bug 能否获得明确响应与修复，以及现有可靠性、跨平台测试 PR 能否通过验证并落地。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-05**  
**项目：**[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)  
**统计范围：**所提供的过去 24 小时数据；27 条更新 PR 中仅展示了 20 条明细。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **27 条 PR 更新，均处于待合并状态**，没有 PR 合并或关闭，也没有 Issue 更新和新版本发布，呈现出“提案与开发活跃、交付尚未兑现”的状态。可见变更主要围绕原生会话架构展开，涉及运行时、网关、渠道和 RPC 的统一执行上下文。安全方面，[#13066](https://github.com/zeroclaw-labs/zeroclaw/pull/13066) 提议升级 Wasmtime，以处理其摘要所述的 17 项 RUSTSEC 公告，值得优先核查。整体来看，**开发输入活跃，但当日合并吞吐为零**；仅凭单日数据，尚不能判断是否存在持续审查瓶颈。

> **数据边界：**所有展示 PR 的评论数字段均为 `undefined`，👍 均为 0，因此无法核实讨论热度或社区支持度；无 Issue 数据也不等于没有用户问题。

## 2. 项目进展

### 已交付进展：当日无合并或关闭 PR

统计窗口内没有可确认进入主干的功能或修复，因此不应将下列提案视为已上线能力。当天可观察到的进展主要是**待审实现方案的集中提交与更新**。

### 在途主线：统一原生会话执行链路

- **统一入口的会话来源。**  
  [#13065](https://github.com/zeroclaw-labs/zeroclaw/pull/13065)、[#13067](https://github.com/zeroclaw-labs/zeroclaw/pull/13067) 提议在 daemon generation 层共享 `NativeSessionHub`，并将同一会话来源传给网关、RPC 和渠道入口。其方向是减少不同入口各自维护会话状态所带来的行为差异。

- **补齐异步任务边界上的上下文传递。**  
  [#13068](https://github.com/zeroclaw-labs/zeroclaw/pull/13068)、[#13069](https://github.com/zeroclaw-labs/zeroclaw/pull/13069)、[#13070](https://github.com/zeroclaw-labs/zeroclaw/pull/13070)、[#13071](https://github.com/zeroclaw-labs/zeroclaw/pull/13071) 分别覆盖 RPC、WebSocket、渠道任务和 HTTP/SSE，显式传递或重新建立原生会话执行作用域，处理 Tokio task-local 不会自动跨任务传播的问题。

- **保留结构化对话与恢复状态。**  
  [#13060](https://github.com/zeroclaw-labs/zeroclaw/pull/13060) 保持工具调用、推理和工具结果的类型化表达；[#13058](https://github.com/zeroclaw-labs/zeroclaw/pull/13058) 按存储内容安装原生上下文快照；[#13056](https://github.com/zeroclaw-labs/zeroclaw/pull/13056) 记录上下文窗口恢复的开始、完成和失败结果。若合并，有望增强多轮工具执行和会话恢复的一致性与可追踪性。

**进展判断：**架构方向较集中，但可见相关 PR 多标记为 `size:XL`，且多由同一作者提交。维护者应重点核对相互依赖、审查顺序和跨入口回归覆盖；标签本身不能证明实际代码规模或受影响模块范围。

## 3. 社区热点

由于评论数缺失，**无法给出“评论最多”或“讨论最活跃”的可靠排名**。以下为按技术集中度和潜在影响筛选的关注主题：

| 关注主题 | 代表 PR | 背后的诉求 |
|---|---|---|
| 原生会话架构 | [#13067](https://github.com/zeroclaw-labs/zeroclaw/pull/13067)、[#13071](https://github.com/zeroclaw-labs/zeroclaw/pull/13071) | 让不同交互入口共享一致的会话执行基础设施，避免异步边界丢失上下文。 |
| 安全依赖升级 | [#13066](https://github.com/zeroclaw-labs/zeroclaw/pull/13066) | 修复依赖安全公告并恢复 `cargo audit` 检查。 |
| Perplexity 搜索接入 | [#13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061) | 为内置网页搜索提供可选后端；作者已披露其 Perplexity 任职关系。 |
| 原生语言 Agent 别名 | [#13052](https://github.com/zeroclaw-labs/zeroclaw/pull/13052) | 支持“审核助手”等本地语言命名，同时兼顾名称冲突与工作区目录身份校验。 |

这些主题体现的是**开发关注方向**，不能据此认定已经形成广泛社区共识。

## 4. Bug 与稳定性

以下按摘要所示的潜在影响排序，**不是经过复现验证的官方严重性评级**。所有对应修复 PR 均尚未合并。

| 优先级 | 问题与潜在影响 | 修复状态 |
|---|---|---|
| **高：依赖安全风险** | PR 摘要称，Wasmtime / `wasmtime-wasi-http` 48.0.10 受 17 项新公告影响，其中包含标注为 critical 9.8 的条目，并导致安全 CI 失败。具体部署是否受影响仍需核查。 | 已有 [#13066](https://github.com/zeroclaw-labs/zeroclaw/pull/13066)，拟升级至 48.0.11。 |
| **重点回归关注：跨任务会话上下文** | RPC、渠道和 HTTP 等任务边界需要显式保留会话执行上下文。现有摘要反映架构修正需求，但未提供生产事故或复现信息。 | 在途 [#13068](https://github.com/zeroclaw-labs/zeroclaw/pull/13068)、[#13070](https://github.com/zeroclaw-labs/zeroclaw/pull/13070)、[#13071](https://github.com/zeroclaw-labs/zeroclaw/pull/13071)。 |
| **中：轮次身份一致性** | 运行时循环应复用原生引擎已经接纳的 turn identity，而非重新生成身份，以保持执行记录对应关系。 | 已有 [#13059](https://github.com/zeroclaw-labs/zeroclaw/pull/13059)。 |
| **中：审批结果分类不准确** | 需要区分批准、替换、拒绝、超时、不可达和不可用，避免审批结果记录混淆。 | 已有 [#13054](https://github.com/zeroclaw-labs/zeroclaw/pull/13054)。 |
| **较低：测试环境隔离** | 1Password `op://` 响应性测试在多线程 Tokio 运行时内修改进程环境变量；PR 提议改为子进程执行。 | 已有 [#13062](https://github.com/zeroclaw-labs/zeroclaw/pull/13062)。 |

本次数据没有新增崩溃报告、用户复现记录或已验证的线上回归信息。

## 5. 功能请求与路线图信号

- **Perplexity 网页搜索后端**：[#13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061) 提供显式启用方案，计划通过 `[web_search]` 下的 `search_provider = "perplexity"` 选择。已有实现提案，但尚不能视为当前版本可用配置。
- **TrustedRouter 模型供应商**：[#13057](https://github.com/zeroclaw-labs/zeroclaw/pull/13057) 显示模型服务接入范围继续扩展；摘要信息有限，无法判断完整兼容性与配置要求。
- **原生语言 Agent 别名**：[#13052](https://github.com/zeroclaw-labs/zeroclaw/pull/13052) 面向多语言个人助手使用场景，同时涉及引用、会话归属和默认工作区命名。
- **更清晰的记忆后端状态展示**：[#13053](https://github.com/zeroclaw-labs/zeroclaw/pull/13053) 区分“实际生效后端”与“显式配置的选择器”，减少界面解释歧义。

**下一版本判断：**原生会话一致性是当前最明确的开发主线；安全升级具有较高处理紧迫性。上述功能均已有 PR，但缺少审批、CI、里程碑和发布计划数据，无法可靠预测纳入下一版本的概率。

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论，因此无法报告真实用户满意度或抱怨频率。**从 PR 问题描述中，只能识别以下待验证的使用痛点：

- **配置解释不清晰：**记忆后端界面可能把显式选择显示得像“没有单独覆盖”，影响用户理解配置状态。来源：[ #13053](https://github.com/zeroclaw-labs/zeroclaw/pull/13053)。
- **本地语言命名需求：**希望直接使用中文等语言命名助手，并在引用和工作区中保留原始拼写。来源：[ #13052](https://github.com/zeroclaw-labs/zeroclaw/pull/13052)。
- **搜索服务选择需求：**希望在内置搜索工具中选择 Perplexity。来源：[ #13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061)。

这些是贡献者提出的问题与需求，不能替代独立用户反馈。

## 7. 待处理积压与维护建议

**无法确认长期未响应积压。**所展示 PR 均创建于 12 月 4—5 日，另外 7 条 PR 无明细，且没有审查响应时间数据。

建议优先关注：

1. **核查安全修复及 CI 恢复情况**：优先验证 [#13066](https://github.com/zeroclaw-labs/zeroclaw/pull/13066) 的依赖升级范围、公告覆盖和兼容性。
2. **为会话重构明确合并顺序**：围绕 [#13065](https://github.com/zeroclaw-labs/zeroclaw/pull/13065)、[#13067](https://github.com/zeroclaw-labs/zeroclaw/pull/13067) 与各入口接入 PR，梳理依赖关系并验证端到端行为。
3. **单独评估用户可见改进**：为 [#13053](https://github.com/zeroclaw-labs/zeroclaw/pull/13053) 等相对独立变更安排审查，避免大型重构占用全部审查资源。

**健康度结论：**今日开发活动集中且方向明确，安全、会话一致性和可观测性均有对应提案；主要待观察项是这些提案能否通过验证并转化为合并与发布。当前不能据此认定项目存在长期积压或维护停滞。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*