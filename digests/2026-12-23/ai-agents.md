# OpenClaw 生态日报 2026-12-23

> Issues: 26 | PRs: 66 | 覆盖项目: 13 个 | 生成时间: 2026-12-23 05:15 UTC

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
**日期：2026-12-23｜统计窗口：过去 24 小时｜[项目仓库](https://github.com/openclaw/openclaw)**

> **数据口径**：活跃度统计采用所提供的汇总数据；PR 明细仅覆盖所列的 30 条。PR 的 `CLOSED` 不等于已合并，以下不将关闭状态直接视为修复已发布。Release 正文、Issue 摘要存在截断，且未提供评论正文；相关分析将明确区分事实与判断。

## 1. 今日速览

OpenClaw 今日保持**高活跃开发状态**：过去 24 小时有 **26 条 Issue 更新、66 条 PR 更新及 2 个版本发布记录**，其中 50 条 PR 仍待合并，16 条已合并或关闭。开发重心集中在**消息可靠性、会话状态恢复、多配置环境隔离及 Control UI 体验**，并持续扩展音频、搜索与插件交互能力。稳定性方面，值得优先关注流式回复静默截断、已接受的代理指令在重启后丢失，以及多代理共享凭据被意外覆盖等问题。总体判断是：**迭代动能强，但关键可靠性修复仍有待完成，关闭数量不能直接代表交付质量或问题解决率**。  
相关：[PR 更新列表](https://github.com/openclaw/openclaw/pulls) · [消息截断 #230957](https://github.com/openclaw/openclaw/issues/230957) · [凭据覆盖 #230915](https://github.com/openclaw/openclaw/issues/230915)

## 2. 版本发布

### v2026.12.21-beta.1：身份与远程访问升级

已提供的发行说明显示：

- **OpenClaw ID v2**：支持从 Control UI 主动启用。
- **远程访问升级保留地址**：降低升级造成访问入口变化的影响。
- **恢复资料保存至 1Password**：支持保存可读的 recovery kit。
- **Side Chat**：出现旁路讨论功能介绍，但正文截断，无法确认具体交互、支持范围及限制。

**破坏性变更与迁移提示**：现有摘要未列出明确的破坏性变更，不能据此认定不存在。ID v2 为主动启用机制，升级前应核对完整说明、身份恢复方式及远程地址兼容性。此外，已有报告称该 Beta 中接受的 `sessions_send` 指令可能在 Gateway 重启后丢失，依赖长任务和运行中纠偏的用户应重点评估。

链接：[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.1) · [重启丢失指令 #230823](https://github.com/openclaw/openclaw/issues/230823)

### v2026.12.18：大规模稳定版发布记录

发行说明列出 **3,088 次提交、2,221 个 PR、210 位贡献者**，体现出较大的版本整合规模；这些是该版本的统计，**不是今日贡献量**。所提供文本未包含具体变更清单，无法可靠归纳全部功能、破坏性变更及迁移步骤。

**升级验证重点**：今日反馈涉及从 `2026.12.16` 升级到此版本时，纯前台 Node 部署更新不生效，以及此版本中 Codex 新会话偶发状态异常。建议相关用户升级后验证实际运行版本及首轮会话行为，而不只检查更新命令是否成功。

链接：[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18) · [更新不生效 #230990](https://github.com/openclaw/openclaw/issues/230990) · [Codex 状态异常 #230978](https://github.com/openclaw/openclaw/issues/230978)

## 3. 项目进展

### 今日重要关闭项

以下 PR 均显示为 **CLOSED，合并状态未提供**。

| 方向 | 关闭项及实际意义 | 交付判断 |
|---|---|---|
| 配置隔离 | [#230628](https://github.com/openclaw/openclaw/pull/230628)：Gateway token 恢复提示保留 `--profile`，避免操作默认配置 | 对应 [Issue #230627](https://github.com/openclaw/openclaw/issues/230627) 亦已关闭，形成处理闭环信号 |
| 更新诊断 | [#230961](https://github.com/openclaw/openclaw/pull/230961)：更新状态中的修复命令保留所选 profile | 针对跨配置误操作，但是否合入仍需确认 |
| UI 更新测试 | [#230679](https://github.com/openclaw/openclaw/pull/230679)：等待 Service Worker 激活及配置草稿丢弃完成 | 提升测试可信度，不应当作直接新增用户功能 |
| 草稿恢复测试 | [#230944](https://github.com/openclaw/openclaw/pull/230944)：固定草稿加载与聊天切换的竞态测试条件 | 降低偶发失败，增强草稿保护回归检测 |
| 本地化维护 | [#230994](https://github.com/openclaw/openclaw/pull/230994)：同步 Control UI 语言资源 | 常规维护，不能据摘要确认新增语言范围 |

此外，[Signal、WhatsApp、Matrix 配对读取失败导致私信丢失 #230753](https://github.com/openclaw/openclaw/issues/230753) 和 [JSON 输出混入插件安装菜单 #230828](https://github.com/openclaw/openclaw/issues/230828) 已关闭，但所列 PR 中没有足够信息验证具体交付路径。

**整体推进评估**：今日可见进展主要是修复边缘行为、强化配置作用域和测试可靠性；对消息持久性、工作区恢复等核心能力，重要 PR 仍处于开放状态，尚不能判断这些问题已得到系统性解决。相关：[指令持久化 #230985](https://github.com/openclaw/openclaw/pull/230985) · [工作区恢复 #230664](https://github.com/openclaw/openclaw/pull/230664)

## 4. 社区热点

**互动强度有限，不能据此宣称出现高热讨论。** 已列 Issue 的评论数集中在 1–2 条、点赞均为 0；PR 评论数为 `undefined`，无法验证所谓“评论最多”的排序。

| 可见热点 | 互动情况 | 背后诉求 |
|---|---|---|
| [多代理 API Key 被共享覆盖 #230915](https://github.com/openclaw/openclaw/issues/230915) | 2 评论，0 赞 | `--agent` 应具有一致、可预测的凭据隔离语义 |
| [流式输出静默截断 #230957](https://github.com/openclaw/openclaw/issues/230957) | 2 评论，0 赞 | 用户需要完整交付结果，不能把部分输出误当作最终答案 |
| [Claude 迁移忽略源路径 #230983](https://github.com/openclaw/openclaw/issues/230983) | 2 评论，0 赞 | 从其他助手迁移时，读取来源必须明确且可预览 |
| [纯 Node 部署更新不生效 #230990](https://github.com/openclaw/openclaw/issues/230990) | 2 评论，0 赞 | 远程 Gateway、独立执行节点应具有完整的升级生命周期 |

从主题聚集看，社区更关心的是**既有工作流能否可信运行**，而非单纯增加模型或工具数量。

## 5. Bug 与稳定性

下表按影响程度排序；“未见 PR”仅指**本次提供的 PR 明细中未见明确对应项**。

| 优先级 | 问题与影响 | 当前处理状态 |
|---|---|---|
| **P1** | [#230957：流式块发送超过 15 秒后截断](https://github.com/openclaw/openclaw/issues/230957)，后续块被跳过，最终回复也被抑制 | **OPEN；未见对应 fix PR** |
| **P1，已关闭** | [#230753：已配对用户因授权读取失败收到新配对码并丢失私信](https://github.com/openclaw/openclaw/issues/230753)，涉及 Signal、WhatsApp、Matrix | **CLOSED；修复是否已发布未知** |
| **P2，安全/凭据** | [#230915：`paste-api-key --agent` 覆盖共享 Key](https://github.com/openclaw/openclaw/issues/230915)，与 `auth login --agent` 行为不一致 | **OPEN；需产品决策和安全审查，未见 fix PR** |
| **P2，PR 标为 P1** | [#230823：已接受的 steering 指令在重启后丢失](https://github.com/openclaw/openclaw/issues/230823) | 有开放 PR [#230985](https://github.com/openclaw/openclaw/pull/230985)，仍等待作者处理，涉及兼容性及安全边界 |
| **P2，安全/配置** | [#230857：Doctor 修复提示丢失 profile 或 container](https://github.com/openclaw/openclaw/issues/230857)，可能操作错误环境 | **OPEN；标签显示有关联开放 PR，但本次明细未给出编号** |
| **P2，消息/语音** | [#230758：代理工作期间继续说话，回答出现于聊天却不播报](https://github.com/openclaw/openclaw/issues/230758) | **OPEN；标签显示有关联开放 PR，编号未提供** |
| **P2，更新** | [#230990：仅运行前台 Node 的机器更新不生效](https://github.com/openclaw/openclaw/issues/230990) | **OPEN；未见 fix PR** |
| **P2，启动性能** | [#230967：Gateway 首条消息触发不必要插件复制并冻结数秒](https://github.com/openclaw/openclaw/issues/230967) | **OPEN；有关联开放 PR，编号未提供** |
| **P2，会话状态** | [#230978：Codex 新会话偶发 native grant 状态异常](https://github.com/openclaw/openclaw/issues/230978)，报告称当轮仍正常完成 | **OPEN；需维护者审查，未见 fix PR** |

另有两项开放修复值得关注：

- **文件持久性**：[PR #230998](https://github.com/openclaw/openclaw/pull/230998) 尝试解决附加 Crabbox 机器上，前一条命令生成的文件在下一条命令前消失的问题，可能影响代码检出、依赖和日志。
- **录音数据路由边界**：[PR #230992](https://github.com/openclaw/openclaw/pull/230992) 尝试避免 Codex 限流重试时将麦克风录音转发到其他已配置 provider；仍待作者处理，具有安全边界风险标记。

**判断**：当前最需要守住的是“消息已接受、答案已生成、文件已写入”这些承诺与实际持久化、最终交付之间的一致性。

## 6. 功能请求与路线图信号

以下为开发方向判断，**不是已承诺的下一版本计划**。

| 方向 | 进展信号 | 近期纳入判断 |
|---|---|---|
| **按设备筛选会话** | [Issue #230618](https://github.com/openclaw/openclaw/issues/230618) 已有对应 [PR #230645](https://github.com/openclaw/openclaw/pull/230645) | 需求与实现对应明确，值得近期跟踪 |
| **仅归档空闲会话** | [PR #230999](https://github.com/openclaw/openclaw/pull/230999) 引入 `requireIdle`，避免检查后工作启动却被归档取消 | 面向自动化调用的并发安全增强，尚在开放阶段 |
| **可续跑的聊天历史学习** | [PR #230965](https://github.com/openclaw/openclaw/pull/230965) 按批次学习并恢复进度，标记为等待维护者查看 | 在可见条目中具有较明确的评审推进信号 |
| **本地音频理解** | [PR #230585](https://github.com/openclaw/openclaw/pull/230585) 让 `read` 读取本地 WAV/MP3 并交给兼容模型理解 | 多模态能力扩展明显，但涉及多个 provider，兼容性验证范围较大 |
| **Anthropic 托管搜索** | [PR #230825](https://github.com/openclaw/openclaw/pull/230825)，后续关联 [独立 fetch 回退选择 #230911](https://github.com/openclaw/openclaw/pull/230911) | 体现搜索与抓取配置解耦方向，前者仍待作者处理 |
| **在线重建沙箱** | [Issue #230991](https://github.com/openclaw/openclaw/issues/230991) / [PR #230997](https://github.com/openclaw/openclaw/pull/230997) | 运维诉求明确，但需安全审查及更多验证，不宜预判即将合入 |

## 7. 用户反馈摘要

> 未提供评论正文，以下来自 Issue 描述与 PR 问题陈述，不是对评论内容或整体用户情绪的直接统计。

- **多环境用户反复遇到“命令成功，但改错环境”**：profile、container、agent 参数在提示命令或凭据保存中未被一致保留，影响工作/个人配置隔离。相关：[Doctor #230857](https://github.com/openclaw/openclaw/issues/230857) · [凭据 #230915](https://github.com/openclaw/openclaw/issues/230915)。
- **个人助手入门文档与实际路径存在偏差**：五分钟快速开始中的 WhatsApp 登录缺少必要参数，替换最小配置块还可能撤销前序配置，增加首次成功成本。相关：[文档反馈 #231004](https://github.com/openclaw/openclaw/issues/231004)。
- **复杂任务用户需要不中断、可恢复的会话**：重启后保留纠偏消息、工作区清理后继续聊天，正在成为真实使用场景，而非边缘需求。相关：[指令丢失 #230823](https://github.com/openclaw/openclaw/issues/230823) · [工作区恢复 PR #230664](https://github.com/openclaw/openclaw/pull/230664)。
- **语音助手用户关心交互闭环**：聊天界面有回答不等于语音场景完成交付；工作中插话后的回答不播报，会让用户感知为助手失去响应。相关：[Talk #230758](https://github.com/openclaw/openclaw/issues/230758)。

现有材料以缺陷反馈为主，**没有足够证据总结用户满意度或正面口碑变化**。

## 8. 待处理积压

所列条目基本在 **12 月 22—23 日创建或更新**，不能据此识别“长期无人响应”的积压。以下应视为**优先处理队列**，而非已证实的陈年问题：

1. **尽快确认流式截断的修复负责人**：P1、静默消息损失，且未见明确 fix PR，应优先于一般体验优化。[#230957](https://github.com/openclaw/openclaw/issues/230957)
2. **推动凭据作用域的产品与安全决策**：明确 `--agent` 保存 API Key 的预期行为，避免修复被接口语义分歧阻塞。[#230915](https://github.com/openclaw/openclaw/issues/230915)
3. **推进高风险持久化修复评审**：已接受指令跨重启保留的 PR 同时涉及数据持久性、兼容性和安全边界，需要完整验证。[#230985](https://github.com/openclaw/openclaw/pull/230985)
4. **系统检查修复提示的上下文传递**：类似 profile 丢失问题在 token 恢复、更新状态和 Doctor 中重复出现，建议按缺陷类别回归，而非仅逐项修补。[#230628](https://github.com/openclaw/openclaw/pull/230628) · [#230961](https://github.com/openclaw/openclaw/pull/230961) · [#230857](https://github.com/openclaw/openclaw/issues/230857)
5. **为安全敏感运维功能设清晰准入条件**：沙箱重建 RPC 已有实现提案，但仍缺验证且要求安全审查，应明确权限、作用范围和失败行为后再推进。[#230997](https://github.com/openclaw/openclaw/pull/230997)

**健康度结论：开发活跃，可靠性仍是首要交付门槛。** 下一阶段最有价值的进展，不只是新增能力，而是确认关键修复真正合入并发布，并补齐消息、凭据和配置隔离的端到端回归验证。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-23｜依据：所提供的过去 24 小时社区快照**

> **口径说明**：Issue、PR 数均指窗口内更新量，不是新增量或仓库总量；`CLOSED` 不等于已合并，发布记录也不代表当天 PR 已随版本交付。以下健康度为基于有限快照的定性判断，不是安全评级或长期维护评分。

## 1. 生态全景

个人 AI 助手生态正从“接入模型与工具”转向“持续、可信地完成任务”，消息完整交付、长会话恢复、定时任务和状态持久化成为多项目共同关注的核心问题。多 Agent、多 Profile、多渠道并行使用，正在推动权限与配置隔离从局部功能升级为系统性要求。产品形态持续向桌面、移动端与 IM 延伸，而 MCP、搜索插件和模型适配仍是能力扩展的重要入口。**高活跃度与高可靠性尚不能画等号**：多个项目修复候选丰富，但合并、发布和用户验证证据不足，是本期最显著的共同特征。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 健康度与当前阶段 |
|---|---:|---:|---|---|
| **OpenClaw** | 26 | **66** | 2 条发布记录：稳定版、Beta | 高活跃、覆盖面广；消息交付、持久化和凭据隔离仍是关键门槛 |
| **Hermes Agent** | **50** | 50 | 1 个 Canary | 修复管线活跃；48 条 PR 待合并，群聊、调度和多 Profile 可靠性承压 |
| **NanoBot** | 13 | 29 | 无 | 性能与质量治理密集；Restricted 权限边界、长会话恢复需优先核查 |
| **ZeroClaw** | 6 | 25 | 无 | 能力扩展与可靠性改进并行；依赖安全告警、Wayland 启动问题未闭环 |
| **LobsterAI** | 2 | 24 | 发布 `2026.12.22` | 有明确功能发布；运行时、桌面与 IM 修复密集，真实环境验收仍需补齐 |
| **CoPaw¹** | 5 | 22 | 无 | 平台、MCP、会话方案并行推进；大改评审与回归压力较高 |
| **NanoClaw²** | 2 | 8／9 | 无；Beta 发布准备中 | 发布前收敛；重点处理升级冲突、运行时与记忆注入可靠性 |
| **Moltis** | 0 | 1 | 无 | 低活跃，唯一更新为 MCP 文档 PR；不足以判断长期健康度 |
| PicoClaw | 0 | 0 | 无 | 窗口内无活动，长期状态未知 |
| NullClaw | 0 | 0 | 无 | 同上 |
| IronClaw | 0 | 0 | 无 | 同上 |
| TinyClaw | 0 | 0 | 无 | 同上 |
| ZeptoClaw | 0 | 0 | 无 | 同上 |

¹ CoPaw 提供的条目实际指向 `agentscope-ai/QwenPaw`，仓库归属需核验。  
² NanoClaw 汇总为 8 条 PR，明细为 9 条；项目标识与条目仓库分别为 `qwibitai/nanoclaw`、`nanocoai/nanoclaw`。

**对比结论**：OpenClaw 的 PR 更新量最高，Hermes 的 Issue 更新量最高；LobsterAI 的发布说明提供了较清晰的新增能力证据。三者分别体现开发吞吐、问题反馈和版本交付的不同侧面，不宜据此直接排出综合质量名次。

## 3. OpenClaw 在生态中的定位

### 优势：覆盖个人助手完整使用链路

OpenClaw 的可见工作横跨身份与恢复、远程访问、多渠道消息、语音、多模态、会话管理、沙箱和 Control UI，呈现出**通用个人助手平台**的特征，而非单一 Agent 执行器。

- **开发吞吐领先**：66 条 PR 更新，高于 Hermes 的 50 条、NanoBot 的 29 条。
- **多环境使用场景较丰富**：profile、container、agent 等作用域问题反复出现，说明其已承载较复杂的部署与工作流。
- **升级与恢复链路受到重视**：ID v2、远程地址保留、1Password recovery kit，关注的不只是任务执行，还包括长期使用中的身份与运维体验。

### 技术路线差异

| 对照项目 | 本期相对侧重 | OpenClaw 的区别 |
|---|---|---|
| Hermes Agent | Desktop/Webapp、多 Profile、群聊与任务队列 | 更突出消息渠道、Gateway、远程访问与个人身份管理的组合 |
| NanoBot | 性能、长驻网关、CI 门禁及权限治理 | 工作面更广，本期改动并非主要集中于底层工程优化 |
| LobsterAI | 桌面生产力、文档工具、IM 自动化及移动团队能力 | 更突出多配置部署与通用助手运行管理；文档编辑不是本期核心 |
| NanoClaw | 多 Agent 运行时集成、Hook、升级与发布收敛 | 更强调统一平台中的会话、渠道与管理体验 |
| ZeroClaw | Rust 依赖治理、SOP、PostgreSQL 记忆及渠道文件处理 | 更突出身份、消息可靠性、Control UI 和多环境隔离 |

这些是**本期可见工程重心**，不能替代完整架构评估。

### 社区规模：只能比较当日参与活动，不能确认用户体量

OpenClaw 的 PR 活动领先，但 Hermes 的 Issue 更新更多，二者均处于本期高活跃梯队。缺少统一的独立贡献者、活跃用户、下载量与长期趋势数据，不能据此认定 OpenClaw 拥有最大社区；其稳定版列出的 **210 位贡献者**是跨版本统计，也不能直接与其他项目的单日数据比较。

**核心短板**：流式静默截断、重启后已接受指令丢失、共享凭据被覆盖，均涉及平台承诺是否兑现。OpenClaw 下一阶段的竞争力，更取决于这些问题的发布闭环，而非继续扩大功能清单。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **长任务与状态恢复** | OpenClaw、NanoBot、Hermes、ZeroClaw、CoPaw | 重启后保留指令；超预算会话可恢复；worker 丢失后队列继续；历史恢复不覆盖新消息；断线重连保留运行状态 |
| **权限与配置隔离** | OpenClaw、NanoBot、Hermes、CoPaw | 凭据按 Agent 隔离；Restricted 约束覆盖跨会话和工具入口；共享会话授权按发送者生效；工具和运行配置按会话隔离 |
| **长会话与记忆有效性** | NanoBot、Hermes、NanoClaw、ZeroClaw、OpenClaw | 压缩不锁死会话；历史增长不拖垮群聊；记忆注入不被截断；向量真正参与召回；学习进度可续跑 |
| **IM 自动化闭环** | LobsterAI、OpenClaw、Hermes、ZeroClaw、NanoBot | 定时结果回投原会话；避免消息截断、延迟与旧任务串入；附件可持久保存并供后续处理 |
| **桌面与跨平台交付** | NanoBot、Hermes、LobsterAI、ZeroClaw、CoPaw | 三平台宿主整合；Windows SSH 与路径兼容；Wayland 启动；系统进程和凭据交互优化 |
| **MCP 与工具扩展** | CoPaw、Moltis、Hermes | 支持用户确认和多轮输入；明确无认证服务配置；扩展社区服务接入 |
| **运维和质量保障** | NanoBot、OpenClaw、NanoClaw、CoPaw、ZeroClaw、Hermes | 测试门禁、升级兼容、清理过期数据、依赖告警、可解释诊断与安全恢复 |

**共同变化**：工具调用成功已不再是终点；用户要求“授权正确、执行可控、状态可恢复、结果送达”同时成立。

## 5. 差异化定位分析

> 以下目标用户为依据功能与问题场景作出的分析判断，并非官方市场定位。

| 项目 | 功能侧重 | 更匹配的用户场景 | 可见架构或集成特点 |
|---|---|---|---|
| **OpenClaw** | 通用个人助手、多渠道、远程访问与身份 | 需要常驻、多环境、多设备助手的高级用户和集成者 | Gateway、Control UI、profile/agent/container 多层作用域 |
| **NanoBot** | Agent 交互、性能与工程质量 | 重视 CLI/TUI、WebUI、可测试性及部署效率的开发者 | Python/异步 HTTP 工程链路，长驻网关，桌面宿主整合提案 |
| **Hermes** | 多 Agent 协作、群聊、任务与 Profile | 团队协作、持续调度及桌面/托管混合使用 | Desktop/Webapp、队列、A2A、MCP、worktree |
| **NanoClaw** | 多运行时适配、上下文注入与升级 | 希望组合不同编码 Agent 运行时的技术用户 | Claude Code、Codex、OpenCode、Cursor SDK 集成与 Hook |
| **LobsterAI** | 桌面生产力、文档、IM 与移动团队 | 办公自动化、内容与文档处理、团队任务投递 | Electron、DeepSeek Harness、ProseMirror、多 IM 集成 |
| **CoPaw** | 平台设备管理、插件与会话配置 | 多设备、MCP 工具密集、需要精细会话配置的用户 | Platform/Console、ACP 与原生执行配置统一提案、插件 SDK |
| **ZeroClaw** | 可编排流程、记忆后端、渠道文件 | 自托管工作流、结构化 SOP、语义记忆集成 | Rust 工程链路、SOP、PostgreSQL/pgvector 提案 |
| **Moltis** | 本期仅见 MCP 接入文档 | 无法据此判定完整目标用户 | 可见 `streamable-http` 配置支持说明 |

PicoClaw、NullClaw、IronClaw、TinyClaw、ZeptoClaw 缺少本期有效信息，不宜仅凭名称推断定位。

## 6. 社区热度与成熟度

### 活跃度分层

- **高吞吐、广覆盖迭代**：OpenClaw、Hermes。复杂场景暴露充分，修复与需求持续流入，但待审压力显著。
- **活跃开发、重点各异**：NanoBot、ZeroClaw、LobsterAI、CoPaw。分别突出质量治理、工作流与基础设施、产品交付、平台与协议整合。
- **发布前收敛**：NanoClaw。运行时、默认行为、升级和安全扫描修复构成本期主线。
- **低活动或无活动快照**：Moltis 及其余五个无活动项目。仅能描述当天状态，不能判定停更。

### 快速迭代与质量巩固并非互斥

- **扩展信号较强**：LobsterAI 的文档、移动与多 Agent 功能；CoPaw 的平台、搜索插件和会话改造；ZeroClaw 的 SOP 与语义记忆。
- **质量巩固最集中**：NanoBot 的性能、测试和 CI 工作；NanoClaw 的 Beta 前收敛。
- **扩展与可靠性治理并行**：OpenClaw、Hermes，在广泛能力之上处理持久化、队列和隔离问题。

**讨论热度证据整体偏弱**：可见 Issue 通常只有 0–4 条评论、点赞多为 0，PR 评论数据缺失。因此应把“开发更新密集”与“社区讨论热烈”分开描述，也不能从缺陷数量推导质量排名——用户更多、使用更深的项目往往会暴露更多问题。

## 7. 值得关注的趋势信号

### ① 可靠性正在成为核心差异化能力
从 OpenClaw 消息截断、NanoBot 会话压缩失败，到 Hermes cron 延迟，问题都集中于长期使用而非首次启动。

**开发参考**：建立“已接受—已持久化—已执行—已交付”的状态模型；用任务恢复率、消息完整交付率和调度延迟衡量质量，而非只统计工具调用成功率。

### ② 多 Agent 的竞争焦点正转向权限传播与生命周期
NanoBot 的跨会话权限报告、Hermes 的发送者级授权与 drain 问题、OpenClaw 的凭据作用域问题，表明多 Agent 不只是增加并发执行者。

**开发参考**：将授权主体、会话身份、任务来源与配置作用域显式建模，覆盖跨会话、定时任务、重试和重启路径。

### ③ 记忆能力进入“实际有效性”验证阶段
ZeroClaw 关注嵌入是否真正参与检索，NanoClaw 关注注入是否完整，NanoBot 关注压缩后是否还能继续工作。

**开发参考**：分别验收存储、召回、注入和压缩；“已保存记忆”不等于“模型有效使用了记忆”。

### ④ MCP 正从工具接口演进为交互流程接口
CoPaw 的 elicitation、MRTR 需求显示，部分工具服务需要用户确认和补充输入，而非一次请求即可结束。

**开发参考**：将审批、等待输入、恢复执行和取消纳入工具状态机，不宜把 MCP 客户端只实现为同步调用封装。

### ⑤ 产品入口扩张，增加了端到端验收的重要性
桌面、移动、IM、远程 Gateway 与托管部署共同存在，使“单元测试通过但真实工作流失败”的概率上升。LobsterAI 尚未实测的真实群聊推送，以及 Hermes 明确 HOLD 的 worktree PR，都是具体提醒。

**开发参考**：围绕关键用户流程建设跨端回归，尤其覆盖升级、断线、重启、长历史和部分失败。

---

## 决策结论

**本期没有足够证据选出统一的“最成熟项目”，但已有清晰的选型方向：**

- 通用助手、多渠道与远程管理：优先评估 **OpenClaw**。
- 多 Agent 群聊、任务协作与多 Profile：重点评估 **Hermes**。
- 工程质量、性能与 CLI/TUI 体验：关注 **NanoBot**。
- 文档办公、IM 自动化与移动团队场景：关注 **LobsterAI**。
- SOP、PostgreSQL 语义记忆与自托管流程：关注 **ZeroClaw**。
- MCP 交互与平台设备管理：跟踪 **CoPaw/QwenPaw** 的整合进展。
- 多编码 Agent 运行时组合：关注 **NanoClaw** 的 Beta 验证。

**实际采购或生产选型，应以目标工作流的隔离测试、故障恢复和已发布修复覆盖为准，而不是以单日 PR 数或关闭数代替成熟度判断。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-23**  
**项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **统计口径**：基于提供的过去 24 小时更新快照。PR 的 `CLOSED` 状态无法区分“已合并”与“未合并关闭”，下文不将其直接视为已落地主干；评论正文、关闭原因及关联修复记录未提供，相关结论会注明限制。

## 1. 今日速览

过去 24 小时，项目有 **13 条 Issue 更新、29 条 PR 更新**，其中 Issue 开放/活跃 9 条、关闭 4 条，PR 待合并 7 条、合并或关闭 22 条，开发活跃度较高。工程工作集中于 **性能优化、CI 质量门禁和长期运行稳定性**，同时出现将三大桌面平台宿主纳入仓库的重要提案。风险侧，社区集中报告了 Restricted 会话权限边界问题，以及上下文压缩失败导致会话持续不可用的问题，值得优先核查。今日无新版本发布，当前更接近集中工程治理阶段，尚不能据此判断这些改动已交付用户。  
[Issue 列表](https://github.com/HKUDS/nanobot/issues) · [PR 列表](https://github.com/HKUDS/nanobot/pulls)

## 2. 项目进展

以下重要 PR 均标记为 **CLOSED，是否合并需进一步核实**。

| 方向 | 重要进展与价值 | 相关 PR |
|---|---|---|
| WebUI 大图性能与交互 | 将上下文图键盘控件分帧挂载，针对 500 节点场景出现的 170ms 主线程任务；另处理节点详情出屏及快速 Escape 操作问题 | [#7547](https://github.com/HKUDS/nanobot/pull/7547)、[#7548](https://github.com/HKUDS/nanobot/pull/7548) |
| 网关长期运行稳定性 | 回收外部渠道上下文图状态，为长期存活的 turn/stream 跟踪器增加有界 LRU 淘汰，旨在降低持续流量及中断流带来的内存累积风险 | [#7532](https://github.com/HKUDS/nanobot/pull/7532) |
| Agent 与网络性能 | 优化流式文本处理中的重复正则扫描；复用异步 HTTP 客户端连接，减少逐请求初始化及连接开销 | [#7538](https://github.com/HKUDS/nanobot/pull/7538)、[#7539](https://github.com/HKUDS/nanobot/pull/7539) |
| CLI/TUI 性能 | 延迟重型导入和版本元数据加载；优化 LaTeX 流式处理及不可见 diff 渲染 | [#7536](https://github.com/HKUDS/nanobot/pull/7536)、[#7540](https://github.com/HKUDS/nanobot/pull/7540) |
| 测试有效性 | 修正测试影响分析中动态覆盖图与静态依赖图的组合逻辑；为受影响测试模式增加变更行覆盖率约束 | [#7524](https://github.com/HKUDS/nanobot/pull/7524)、[#7537](https://github.com/HKUDS/nanobot/pull/7537) |
| 安全与质量门禁 | 扩大 Agent 工具直接 HTTP 调用的静态限制；加强 pytest 对未等待协程、线程异常及配置错误的检查 | [#7528](https://github.com/HKUDS/nanobot/pull/7528)、[#7527](https://github.com/HKUDS/nanobot/pull/7527) |
| CI 成本与可靠性 | 调整 Playwright 并发及重试可见性；在调度阶段裁剪无关 Python 测试矩阵；更新保留卷升级测试基线 | [#7525](https://github.com/HKUDS/nanobot/pull/7525)、[#7534](https://github.com/HKUDS/nanobot/pull/7534)、[#7529](https://github.com/HKUDS/nanobot/pull/7529) |

**进展判断**：这些工作覆盖启动、流式输出、网络请求、长驻网关及测试体系，体现出较广的工程治理投入；但缺少合并结果和统一基准，暂不能量化实际性能提升或发布完成度。

## 3. 社区热点

现有数据中，Issue 最高评论数仅 **3 条**，全部点赞为 0；PR 评论数均为 `undefined`，因此不能认定所列 PR 就是讨论最热的 PR。

| 热点 | 可见互动 | 背后诉求 |
|---|---:|---|
| [#7549：iPhone Safari 玻璃背景竖缝](https://github.com/HKUDS/nanobot/issues/7549) | 3 条评论，OPEN | 移动端深色模式下的界面一致性；菜单背景局部透出正文，影响视觉质量 |
| [#7544：超长会话压缩失败](https://github.com/HKUDS/nanobot/issues/7544) | 2 条评论，OPEN | 长期会话达到输入预算后应具备恢复能力，而不是每轮重复报错 |
| [#7520：导入会话覆盖当前工作区提示词](https://github.com/HKUDS/nanobot/issues/7520) | 1 条评论，OPEN | 迁移历史记录时，既保留对话，又遵守新工作区的当前指令 |
| [#7519：旧超时消息污染新会话](https://github.com/HKUDS/nanobot/issues/7519) | 1 条评论，OPEN | `/new` 应形成明确生命周期边界，旧异步任务不应开启新一轮对话 |
| [#7551：Cron 回放权限来源](https://github.com/HKUDS/nanobot/issues/7551) | 1 条评论，CLOSED | 定时任务执行时，应保持 Restricted 会话的权限约束 |

另一个值得关注的产品方向是 **[桌面宿主整合 PR #7550](https://github.com/HKUDS/nanobot/pull/7550)**，但没有有效评论数据支持将其列为“讨论热点”。

## 4. Bug 与稳定性

以下为依据报告影响作出的**编辑性优先级排序**，不代表维护者已确认漏洞或严重等级。

### 高优先级：权限边界与会话不可用

| 问题 | 当前状态 | Fix PR 情况 |
|---|---|---|
| Restricted 会话可通过跨会话消息驱动高权限会话，涉及权限跨边界传递 | [#7510](https://github.com/HKUDS/nanobot/issues/7510) OPEN | 提供数据中未见关联修复 |
| Restricted 会话可修改工作区指令，影响后续 Full 会话行为 | [#7515](https://github.com/HKUDS/nanobot/issues/7515) OPEN | 未见关联修复 |
| `exec_session` 与 `run_cli_app` 的限制检查可能未覆盖完整工具入口 | [#7514](https://github.com/HKUDS/nanobot/issues/7514)、[#7511](https://github.com/HKUDS/nanobot/issues/7511) OPEN | 未见关联修复 |
| 已超出输入预算的会话无法完成压缩，后续每轮重复 `ArchiveError` | [#7544](https://github.com/HKUDS/nanobot/issues/7544) OPEN | 未见关联修复 |
| Cron 回放采用持久化权限模式；执行规则在未开启工作区限制时可能不生效 | [#7551](https://github.com/HKUDS/nanobot/issues/7551)、[#7512](https://github.com/HKUDS/nanobot/issues/7512) CLOSED | 关闭原因及修复关联未知 |

### 中优先级：数据完整性、上下文和生命周期

- **同名附件覆盖旧媒体**：涉及企业微信、飞书、微信及 NapCat，可能使历史消息引用的附件内容发生变化。Issue 已关闭，未提供修复 PR。  
  [#7518](https://github.com/HKUDS/nanobot/issues/7518)
- **导入历史系统消息替代当前工作区指令**：影响 Anthropic 兼容 API 下的迁移与指令一致性，仍开放。  
  [#7520](https://github.com/HKUDS/nanobot/issues/7520)
- **未启用的 fallback 缩小主模型有效上下文窗口**：报告称预算取主模型和全部 fallback 配置的最小值，仍开放。它与压缩故障同属上下文管理问题，但目前不能认定存在直接因果关系。  
  [#7545](https://github.com/HKUDS/nanobot/issues/7545)
- **旧请求超时通知进入 `/new` 后的新会话**：存在异步任务与会话生命周期隔离问题，仍开放。  
  [#7519](https://github.com/HKUDS/nanobot/issues/7519)

上述开放项在提供数据中均未见明确关联的 fix PR。

### 较低优先级及待核实项

- **iPhone Safari 玻璃背景渲染异常**：目前属于视觉缺陷，未提供功能失效证据或修复 PR。  
  [#7549](https://github.com/HKUDS/nanobot/issues/7549)
- **AgentWorkflow handoff 权限报告**：Issue 已关闭，但摘要中的 `AgentWorkflow` 和版本 `0.14.26` 与其他 NanoBot 报告口径不同，应先核实归属及关闭原因，不能直接计为已修复的 NanoBot 漏洞。  
  [#7516](https://github.com/HKUDS/nanobot/issues/7516)

> **安全结论边界**：HTTP 调用静态门禁 [#7528](https://github.com/HKUDS/nanobot/pull/7528) 属于独立防护工作，不能据此认定上述会话与工具权限问题已经解决。

## 5. 功能请求与路线图信号

本批 Issues 主要是缺陷反馈，**未见明确的独立新功能请求**；路线图信号主要来自开放 PR。

| 信号 | 可能带来的变化 | 下一版本判断 |
|---|---|---|
| [#7550：macOS、Windows、Linux 原生宿主纳入仓库](https://github.com/HKUDS/nanobot/pull/7550) | 让原生窗口与 WebUI 改动可以在同一 PR 中协同开发和测试 | 产品方向信号最强，但整合范围大，发布时点未知 |
| [#7535：Docker 与 CI 瘦身](https://github.com/HKUDS/nanobot/pull/7535) | 缩小构建上下文和运行镜像占用，减少 runner 与缓存浪费 | 属于明确的工程优化候选，尚待审查 |
| [#7526：TUI 发布流程加固](https://github.com/HKUDS/nanobot/pull/7526) | 固定第三方 Actions 提交，增加测试和清单校验，降低发布漂移风险 | 指向发布可靠性提升，不代表新版本即将发布 |

以上均为 **OPEN**；没有里程碑或维护者承诺支持“必进下一版”的判断。

## 6. 用户反馈摘要

由于未提供评论正文，下述仅提炼 **Issue 描述中的使用场景与痛点**，不推测评论共识或用户满意度。

- **长会话用户重视可恢复性**：上下文超限不应让会话永久陷入重复错误；fallback 配置也不应无声压缩主模型能力。  
  [#7544](https://github.com/HKUDS/nanobot/issues/7544) · [#7545](https://github.com/HKUDS/nanobot/issues/7545)
- **迁移用户希望“保留历史、采用新规则”**：导入旧对话是为了延续工作，而非恢复旧工作区的系统指令。  
  [#7520](https://github.com/HKUDS/nanobot/issues/7520)
- **服务台和多助手协作场景需要可靠的重置语义**：用户清空会话后，不希望旧的同事回复等待任务继续触发新对话。  
  [#7519](https://github.com/HKUDS/nanobot/issues/7519)
- **多渠道用户需要历史附件可信**：同名文件不应静默替换早先消息对应的内容。  
  [#7518](https://github.com/HKUDS/nanobot/issues/7518)
- **Restricted 的用户预期是端到端约束**：不仅约束当前文件工具，也应覆盖跨会话通信、定时任务及后续高权限执行。  
  [#7510](https://github.com/HKUDS/nanobot/issues/7510) · [#7515](https://github.com/HKUDS/nanobot/issues/7515) · [#7551](https://github.com/HKUDS/nanobot/issues/7551)

本批数据没有足够的明确正向反馈，不能用点赞为 0 推断用户不满意或不关注。

## 7. 待处理积压与维护者关注清单

**无法识别“长期未响应积压”**：所列条目均在 12 月 22 日创建，缺少历史等待时间及维护者响应记录。以下应视为新近待分诊项，而非长期遗留：

1. **优先统一审查 Restricted 权限边界**：将跨会话、工具入口和工作区指令影响纳入同一检查清单，避免孤立修补。  
   [#7510](https://github.com/HKUDS/nanobot/issues/7510) · [#7511](https://github.com/HKUDS/nanobot/issues/7511) · [#7514](https://github.com/HKUDS/nanobot/issues/7514) · [#7515](https://github.com/HKUDS/nanobot/issues/7515)
2. **优先分诊会话无法恢复问题**：明确超预算时的恢复路径，并分别核查上下文预算计算。  
   [#7544](https://github.com/HKUDS/nanobot/issues/7544) · [#7545](https://github.com/HKUDS/nanobot/issues/7545)
3. **补齐关闭项的可追溯性**：注明修复、重复、无效或不属于本项目，尤其是安全和数据完整性报告。  
   [#7551](https://github.com/HKUDS/nanobot/issues/7551) · [#7512](https://github.com/HKUDS/nanobot/issues/7512) · [#7518](https://github.com/HKUDS/nanobot/issues/7518) · [#7516](https://github.com/HKUDS/nanobot/issues/7516)
4. **明确桌面整合的审查与发布边界**：区分宿主代码迁入、跨平台验证和实际分发就绪状态。  
   [#7550](https://github.com/HKUDS/nanobot/pull/7550)

**总体健康度判断：开发投入活跃、质量治理方向积极，但权限隔离与长会话恢复仍是当前最需要确认的风险。** 本次仅展示 29 条更新 PR 中的 20 条，且 7 条待合并 PR 仅有 3 条的明细，因此以上并非完整的合并进展或待审队列。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-23**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：基于提供的过去 24 小时更新概览及部分条目摘要。Issue 展示 30/50 条，PR 展示 20/50 条；未提供评论正文，PR 评论数为 `undefined`。下文区分用户报告、拟议修复与已确认交付，不将关闭 Issue 等同于修复已发布。

## 1. 今日速览

过去 24 小时，项目分别有 **50 条 Issue、50 条 PR 更新**，并记录 **1 个 Canary 版本发布**，贡献活动较活跃。Issue 中 45 条处于新开或活跃状态、5 条关闭；PR 中 48 条待合并、2 条已合并或关闭，但后两条未出现在明细中，**无法核实今日实际交付成果**。当前问题集中于多 Profile 隔离、会话与任务队列、群聊性能及 Desktop/Webapp 状态一致性，反映复杂工作流下的可靠性仍是主要压力。值得关注的是，子代理 worktree 恢复 PR 明确标注 **HOLD、禁止合并**，提示自动化测试通过仍不足以覆盖数据与分支安全风险。  
来源：[Issues](https://github.com/NousResearch/hermes-agent/issues) · [PRs](https://github.com/NousResearch/hermes-agent/pulls) · [高风险 PR #175014](https://github.com/NousResearch/hermes-agent/pull/175014)

## 2. 版本发布

### Canary：`canary.20261222T064612Z-v1.0.8`

- **版本标识**：`v1.0.8+canary.20261222T064612Z`
- **发布页标注日期**：2026-12-22；属于本次统计窗口内记录的新发布。
- **已知内容**：发布摘要包含 Hermes Desktop 下载区，至少列出 macOS Apple Silicon 的 DMG 下载。
- **更新内容与破坏性变更**：提供的发布说明已截断，无法确认修复清单、配置变更、兼容性变化或迁移步骤；不能据此判断“无破坏性变更”，也不能认定本文待合并 PR 已包含其中。
- **升级建议**：生产环境应先核对完整发布说明；多 Profile、群聊及 Windows 远程连接用户，宜在隔离环境回归核心流程。

[查看 Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8)

## 3. 项目进展

### 已关闭事项：状态有推进，修复交付尚待核实

可见明细中的 5 条关闭 Issue 如下。由于没有关闭原因和关联提交，不能判定全部已修复：

| 已关闭事项 | 涉及方向 |
|---|---|
| [#174999](https://github.com/NousResearch/hermes-agent/issues/174999)：GLM-5.3 未应用 `reasoning_effort` | 模型参数适配 |
| [#174855](https://github.com/NousResearch/hermes-agent/issues/174855)：所有 Profile 的 MCP 发现阻塞 Gateway 启动 | 启动性能、多 Profile |
| [#174946](https://github.com/NousResearch/hermes-agent/issues/174946)：残留图片草稿无法清理 | Desktop 易用性 |
| [#174863](https://github.com/NousResearch/hermes-agent/issues/174863)：认证文件更新导致模型目录缓存失效 | 认证与模型目录 |
| [#174843](https://github.com/NousResearch/hermes-agent/issues/174843)：工具及思考详情自动收起 | 技术用户阅读体验 |

### 待合并进展：可靠性修复比新功能更突出

- **配置一致性**：[PR #175016](https://github.com/NousResearch/hermes-agent/pull/175016) 拟在同一 Profile 配置快照下解析模型与端点，避免旧模型标识被发送到新端点。
- **会话数据保留**：[PR #175005](https://github.com/NousResearch/hermes-agent/pull/175005) 拟修复非默认 Profile 下有效聊天的草稿、置顶和排队提示词被误清理。
- **队列恢复**：[PR #175006](https://github.com/NousResearch/hermes-agent/pull/175006) 拟解决 worker 丢失后，用户丢弃当前回合却导致下一条消息永久排队的问题。
- **增长日志读取**：[PR #174996](https://github.com/NousResearch/hermes-agent/pull/174996) 报告本地压力测试由主分支 **320 次调用中失败 116 次**降至分支上的零失败；这是局部测试结果，不能外推为生产故障率。
- **敏感信息保护**：[PR #175004](https://github.com/NousResearch/hermes-agent/pull/175004) 拟调整压缩摘要中的处理顺序，在截断用户引用之前先脱敏私钥。

**进展判断**：修复管线覆盖了有实际价值的可靠性问题，但展示的 20 条 PR 均为 OPEN。今日更适合描述为“修复储备增加”，而非“稳定性改善已交付”。

## 4. 社区热点

可见 Issue 的讨论量整体不高：最高 4 条评论，所有展示条目的 👍 均为 0。PR 评论数据缺失，因此不做 PR 热度排名。

| 话题 | 评论数 | 背后诉求 |
|---|---:|---|
| [#174953：A2A drain 未阻止新任务进入](https://github.com/NousResearch/hermes-agent/issues/174953) | 4 | 优雅停机不仅要显示 `draining`，还应真正阻止任务创建和会话准入。 |
| [#175009：按发送者启用 `/yolo`](https://github.com/NousResearch/hermes-agent/issues/175009) | 3 | 共享会话需要个人级授权边界，避免一人的自动批准设置影响其他参与者。已有待合并 [PR #174995](https://github.com/NousResearch/hermes-agent/pull/174995)。 |
| [#174944：长历史群聊性能退化](https://github.com/NousResearch/hermes-agent/issues/174944) | 2 | 用户希望群聊能够长期运行，而不是历史增长后出现超时、无响应和 UI 冻结。 |
| [#174942：`routing: lead` 难发现且无法无头配置](https://github.com/NousResearch/hermes-agent/issues/174942) | 2 | 多 Agent 团队需要可发现、可自动化配置的路由机制，避免每条消息唤醒所有成员。 |
| [#174959：Profile 导出包无法重新导入](https://github.com/NousResearch/hermes-agent/issues/174959) | 2 | 用户期待备份、迁移具有可往返验证的一致性，尤其涉及外部符号链接时。 |

## 5. Bug 与稳定性

以下按**潜在影响和使用阻断程度**排序，不替代仓库原有优先级。除特别注明外，“未见 fix PR”仅表示本次提供的数据中没有对应记录。

| 关注级别 | 问题与影响 | 修复状态 |
|---|---|---|
| **优先核查：数据/分支风险** | [PR #175014](https://github.com/NousResearch/hermes-agent/pull/175014) 的独立测试发现，错误归档可能使子代理恢复到错误分支，甚至在清理时删除指向子提交的唯一分支引用。 | **OPEN，明确 HOLD**；不能视为安全可用的修复。 |
| **高：核心功能不可用** | [#174944](https://github.com/NousResearch/hermes-agent/issues/174944)：托管群聊随历史增长出现分钟级回合、1830 秒超时及 UI 冻结；约 2300 事件房间被报告完全无法推进。 | 未见 fix PR。 |
| **高：定时任务可靠性** | [#174988](https://github.com/NousResearch/hermes-agent/issues/174988)：托管实例中相隔数十分钟的 cron 任务同时派发，最迟约延误 1 小时 45 分；报告称连续六个工作日复现。 | 未见 fix PR。 |
| **高：启动/连接阻断** | [#174894](https://github.com/NousResearch/hermes-agent/issues/174894)：更新后次级 Profile 插件依赖导入失败并返回 502；[#174927](https://github.com/NousResearch/hermes-agent/issues/174927)：Windows Desktop 无法连接 Linux SSH 后端，尽管远端探测成功。 | 均未见对应 fix PR。 |
| **高：并发与生命周期** | [#174994](https://github.com/NousResearch/hermes-agent/issues/174994)：Signal 上压缩期间发送 `/queue` 会直接运行完整回合，并阻塞 SSE 读取；[#174953](https://github.com/NousResearch/hermes-agent/issues/174953)：drain 状态仍接收新 A2A 任务。 | 均未见 fix PR。 |
| **中高：状态保留** | 非默认 Profile 聊天的草稿、置顶和排队消息可能被清理。 | 已有 [PR #175005](https://github.com/NousResearch/hermes-agent/pull/175005)，待合并。 |
| **中高：自动化输出正确性** | [#174874](https://github.com/NousResearch/hermes-agent/issues/174874)：Anthropic 的 `schema_enforcement_failed` 被按正常结束处理，可能使下游错误接受不符合 schema 的结果。 | 未见 fix PR。 |
| **中：无人值守阻塞** | [#174895](https://github.com/NousResearch/hermes-agent/issues/174895)：缺少技能必需环境变量时等待完整 120 秒；[#175013](https://github.com/NousResearch/hermes-agent/issues/175013)：延迟插件加载超时后长期持有发现锁。 | 均未见 fix PR。 |
| **中：前端性能** | [#174924](https://github.com/NousResearch/hermes-agent/issues/174924)：滚动反复触发 20–35ms 强制布局；[#174932](https://github.com/NousResearch/hermes-agent/issues/174932)：轮询缺少隐藏标签页及请求在途保护，后者来自静态代码审计。 | 均未见 fix PR。 |

此外，[PR #175004](https://github.com/NousResearch/hermes-agent/pull/175004) 的压缩摘要私钥脱敏修复值得优先审查，但当前仍不能视为已部署保护。

## 6. 功能请求与路线图信号

以下仅为“需求与代码准备度”判断，不是官方版本承诺：

- **共享会话的发送者级 `/yolo`：已有实现候选。**  
  [Issue #175009](https://github.com/NousResearch/hermes-agent/issues/175009) 与 [PR #174995](https://github.com/NousResearch/hermes-agent/pull/174995) 直接关联，是当前较明确的近期功能信号；合并前应重点验证权限隔离。

- **聊天模型跟随全局默认设置：已有实现候选。**  
  [PR #175018](https://github.com/NousResearch/hermes-agent/pull/175018) 增加 `Use default` 选项，减少用户修改 Settings 后仍需逐个聊天调整模型的负担。

- **多 Agent 群聊路由：需求明确，暂无可见实现。**  
  [Issue #174942](https://github.com/NousResearch/hermes-agent/issues/174942) 要求提高 `routing: lead` 的可发现性并支持无头设置，体现从试用型群聊走向可运维团队工作流的需求。

- **诊断能力向状态残留扩展：暂无可见实现。**  
  [Issue #174889](https://github.com/NousResearch/hermes-agent/issues/174889) 建议 `hermes doctor` 检测已退役会话残留，帮助定位持续触发恢复循环的问题。

- **插件与可选技能持续扩展。**  
  待合并内容包括 [Ambar Mesh MCP](https://github.com/NousResearch/hermes-agent/pull/175011)、[追加式 Markdown 日志技能](https://github.com/NousResearch/hermes-agent/pull/175008) 和[数据校验封存技能](https://github.com/NousResearch/hermes-agent/pull/175007)。生态供给持续增加，但上架与核心可靠性改善应分别评估。

## 7. 用户反馈摘要

**以下依据 Issue 正文摘要归纳，不冒充对评论内容的提炼。**

- **长期运行比首次跑通更重要。** 群聊历史增长和连续多日 cron 延迟说明，用户已把 Hermes 用于持续协作与周期性任务，对性能退化、静默回合和延迟容忍度较低。  
  来源：[#174944](https://github.com/NousResearch/hermes-agent/issues/174944)、[#174988](https://github.com/NousResearch/hermes-agent/issues/174988)。

- **多 Profile 已是实际生产场景。** 用户依赖独立插件、模型端点和会话状态；更新后的 502 以及草稿误清理风险，都会削弱对隔离机制的信任。  
  来源：[#174894](https://github.com/NousResearch/hermes-agent/issues/174894)、[PR #175005](https://github.com/NousResearch/hermes-agent/pull/175005)。

- **用户需要明确、可解释的授权状态。** 共享会话 `/yolo` 范围过大，而已人工批准的操作仍被来源保护拦截，分别体现“授权过宽”和“授权未被正确识别”两类痛点。  
  来源：[#175009](https://github.com/NousResearch/hermes-agent/issues/175009)、[#174848](https://github.com/NousResearch/hermes-agent/issues/174848)。

- **跨平台故障的可诊断性不足。** Windows 用户遇到 SSH 探测成功但连接失败、安装器未保留原始 Git 错误等情况，难以判断问题位于环境、安装器还是应用自身。  
  来源：[#174927](https://github.com/NousResearch/hermes-agent/issues/174927)、[#174858](https://github.com/NousResearch/hermes-agent/issues/174858)。

数据中未提供明确的满意度评价或成功修复后的用户确认，不能据此推断整体口碑转好或转差。

## 8. 待处理积压

**无法识别真正“长期未响应”的积压。** 可见条目均创建于 12 月 22–23 日，且没有维护者回复时间、负责人及完整讨论记录。以下是建议建立跟踪的近期事项，而非长期无人处理清单：

| 建议跟进事项 | 维护重点 |
|---|---|
| [PR #175014：worktree 恢复](https://github.com/NousResearch/hermes-agent/pull/175014) | 保持 HOLD，补齐错误归档、分支身份和清理安全测试后再评审。 |
| [#174944：群聊性能](https://github.com/NousResearch/hermes-agent/issues/174944) | 建立随历史规模增长的基准，定位回合耗时与 UI 冻结是否为同一根因。 |
| [#174988：cron 延迟](https://github.com/NousResearch/hermes-agent/issues/174988) | 区分调度、排队与执行时间，提供托管侧排查结论。 |
| [#174894：次级 Profile 插件回归](https://github.com/NousResearch/hermes-agent/issues/174894) | 补充升级后依赖导入回归测试及临时处置说明。 |
| [#174953：drain 准入边界](https://github.com/NousResearch/hermes-agent/issues/174953) | 将状态展示与任务创建、会话准入限制一并验收。 |

### 项目健康度结论

**贡献活跃，可靠性压力明显，交付效果仍待验证。** 项目已有针对配置一致性、会话保留、队列恢复及敏感信息脱敏的修复候选，这是积极信号；但本批数据不能证明这些改善已经合并或发布。下一阶段最值得观察的不是 PR 数量增长，而是高影响问题的复现闭环、修复合并、版本落地以及用户验证。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-23｜统计范围：所提供的过去 24 小时 GitHub 数据**

> **数据口径提示：**汇总数据为 8 条 PR 更新，其中待合并 5 条、已合并/关闭 3 条；但明细实际列出 **9 条 PR：6 条 OPEN、3 条 CLOSED**。以下逐项分析以明细为准；`CLOSED` 不代表已合并。项目名称指向 `qwibitai/nanoclaw`，条目却使用 `nanocoai/nanoclaw`，本文链接沿用条目所给仓库，未独立核验。

## 1. 今日速览

- 项目处于 **12 月 Beta 发布前的维护与稳定性收敛阶段**，已有 `v2026.12.0-beta.1` 发布准备 PR，但今日没有新 Release。[#4730](https://github.com/nanocoai/nanoclaw/pull/4730)
- 活跃度属**中等偏活跃**：更新覆盖运行时、升级流程、记忆注入与镜像维护；贡献主要集中于少数维护者，并有机器人定期刷新镜像。[PR 列表](https://github.com/nanocoai/nanoclaw/pulls)
- 当前最直接的用户阻塞是升级时的 `package.json` 冲突，以及网关访问部分公共网站遭遇 403；前者已有开放中的修复 PR，后者尚无关联修复记录。[#4731](https://github.com/nanocoai/nanoclaw/issues/4731) · [#4729](https://github.com/nanocoai/nanoclaw/issues/4729)
- 项目健康信号总体偏正面：问题报告后已有针对性修复推进，也在处理安全扫描与上下文可靠性问题；但不能依据 PR 关闭状态认定修复已进入主线或发布版本。[#4732](https://github.com/nanocoai/nanoclaw/pull/4732) · [#4726](https://github.com/nanocoai/nanoclaw/pull/4726)

## 2. 项目进展

### 已关闭的重要 PR

| PR | 主要变化 | 对项目的意义 |
|---|---|---|
| [#4726：修复 harness 标签正则的指数级回溯](https://github.com/nanocoai/nanoclaw/pull/4726) | 针对两条 `js/redos` CodeQL 告警；摘要称特制的 148 字符输入可导致 Node 执行耗时 59 秒 | 面向运行时卡顿与异常资源消耗的稳定性修复，值得优先确认是否合入 |
| [#4727：更新四类 Agent 运行时](https://github.com/nanocoai/nanoclaw/pull/4727) | 涉及 Claude Code 2.1.352、Codex 0.179.0、OpenCode 1.19.6、Cursor SDK 1.6.1，并提出固定 Codex 默认模型 | 为下一 Beta 做依赖与运行时更新；兼容性仍需结合合入情况和测试结果判断 |
| [#4733：撤销 Codex 固定默认模型](https://github.com/nanocoai/nanoclaw/pull/4733) | 提议让未指定模型的群组继续使用 Codex 自身选择的模型，而非固定为 `gpt-6.2-sol` | 反映发布前对默认行为兼容性的调整，避免无配置用户被动切换模型 |

**推进幅度判断：**今日更接近“发布前收敛”，而非新功能集中扩张。发布 PR 自述，自 `v2026.11.0` 以来 `main` 累积 54 条 PR，另有 `channels` 上 2 条面向用户的变更；这是跨版本累计量，不能计作今日成果。[#4730](https://github.com/nanocoai/nanoclaw/pull/4730)

## 3. 社区热点

**现有数据不足以形成真实的讨论热度排名。**两条 Issue 均为 0 评论、0 👍；PR 评论数为 `undefined`，应视为缺失值，而非 0。以下按用户影响与开发关联度筛选：

- **升级可靠性：从旧版本升级不应被安装流程添加的依赖阻断。**Issue 与修复 PR 同日出现，说明该问题已进入维护者处理流程，但仍待合入确认。[Issue #4731](https://github.com/nanocoai/nanoclaw/issues/4731) · [PR #4732](https://github.com/nanocoai/nanoclaw/pull/4732)
- **网关兼容性：同一网站直连成功，经 OneCLI 网关却失败。**核心诉求是代理访问与宿主机直接访问的行为更一致；报告还指出，注入浏览器 User-Agent 未解决问题。[Issue #4729](https://github.com/nanocoai/nanoclaw/issues/4729)
- **长期记忆的实际可用性。**开放 PR 正处理记忆注入超过 Hook 输出限制的问题，关注点从“能保存记忆”进一步延伸到“启动时能否完整传递关键记忆”。[PR #4728](https://github.com/nanocoai/nanoclaw/pull/4728)

## 4. Bug 与稳定性

以下为基于现有摘要的影响优先级，**并非项目官方严重性评级**。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | **正则异常耗时**：特制模型输出可能触发指数级回溯，造成明显执行停顿 | [#4726](https://github.com/nanocoai/nanoclaw/pull/4726) 已关闭；是否合并未知 |
| **高** | **升级流程中断**：从 `v2026.11.0` 升级到当前 `main` 时，安装新增依赖与上游修改发生冲突，停在 `prepare` 的 `phase: conflict` | [Issue #4731](https://github.com/nanocoai/nanoclaw/issues/4731) 开放；已有开放修复 [#4732](https://github.com/nanocoai/nanoclaw/pull/4732)，拟按键合并 `package.json` |
| **中** | **记忆 Hook 输出超限**：Claude Code 的单个 `SessionStart` Hook 输出上限为 10,000 字符；超限会被替换为指针与约 2 KB 预览，可能影响启动上下文完整性 | 开放修复 [#4728](https://github.com/nanocoai/nanoclaw/pull/4728)，同时提出上下文大小监测 |
| **中** | **网关请求遭 Cloudflare 403**：影响部分公共网站访问，但尚不能从单条报告确定根因及覆盖范围 | [Issue #4729](https://github.com/nanocoai/nanoclaw/issues/4729) 开放；提供数据中无关联 fix PR |

另外，两条机器人 PR 正更新加固镜像映射，但**不能据此推断存在特定漏洞或安全修复已经交付**。[#4734](https://github.com/nanocoai/nanoclaw/pull/4734) · [#4735](https://github.com/nanocoai/nanoclaw/pull/4735)

## 5. 功能请求与路线图信号

今日没有独立的新功能请求 Issue，主要信号来自维护与修复 PR：

- **下一版本明确指向 `v2026.12.0-beta.1`。**发布准备 PR 已开启，但发布时间、最终范围与是否存在破坏性变更，现有摘要均不足以确认。[#4730](https://github.com/nanocoai/nanoclaw/pull/4730)
- **升级体验自动化是近期候选重点。**按键处理依赖冲突，可减少用户手工解决安装定制与上游更新之间的冲突；该 PR 仍开放，不能视为下一版本已承诺内容。[#4732](https://github.com/nanocoai/nanoclaw/pull/4732)
- **上下文可观测性正在增强。**记忆输出预算与上下文大小 watchdog 被放在同一 PR，体现出对长会话和记忆可靠性的关注。[#4728](https://github.com/nanocoai/nanoclaw/pull/4728)
- **运行时更新同时强调默认行为兼容。**Codex 默认模型的后续调整表明，维护方向并非单纯追随版本，还在控制配置行为变化。[#4727](https://github.com/nanocoai/nanoclaw/pull/4727) · [#4733](https://github.com/nanocoai/nanoclaw/pull/4733)

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论，以下仅来自 Issue 正文，不代表社区共识。**

- **已有安装用户的痛点：常规升级被依赖冲突阻断。**场景涉及安装过程中自动加入 SDK 或通道适配器，用户需要的是保留本地安装配置的同时顺利更新。[#4731](https://github.com/nanocoai/nanoclaw/issues/4731)
- **网站访问用户的痛点：网关行为难以解释。**同一 URL 在宿主机直接请求成功，经网关失败，且调整 User-Agent 无效，增加了排障成本。[#4729](https://github.com/nanocoai/nanoclaw/issues/4729)
- **满意度暂无法判断。**两条报告均无后续评论，尚无“修复有效”、替代方案可用或问题扩大的用户确认。[#4731](https://github.com/nanocoai/nanoclaw/issues/4731) · [#4729](https://github.com/nanocoai/nanoclaw/issues/4729)

## 7. 待处理积压

当前条目均为近期活动，**没有证据识别长期未响应积压**。建议维护者优先跟进：

1. **升级阻塞的闭环验证**：确认按键合并方案能保留本地新增依赖，并对真实升级场景完成回归测试。[#4731](https://github.com/nanocoai/nanoclaw/issues/4731) · [#4732](https://github.com/nanocoai/nanoclaw/pull/4732)
2. **网关 403 的首次诊断响应**：补充脱敏复现信息、请求日志与环境差异，厘清故障边界。[#4729](https://github.com/nanocoai/nanoclaw/issues/4729)
3. **Beta 发布范围核对**：确认正则修复、默认模型调整与运行时更新的实际合入状态，避免关闭状态与发布内容混淆。[#4730](https://github.com/nanocoai/nanoclaw/pull/4730)
4. **重复镜像更新 PR 收敛**：两条开放 PR 指向同一基础版本、不同时间戳，建议确认替代关系，避免冗余审查。[#4734](https://github.com/nanocoai/nanoclaw/pull/4734) · [#4735](https://github.com/nanocoai/nanoclaw/pull/4735)

**总体判断：项目正积极推进发布前稳定性工作；接下来的关键不是继续增加变更数量，而是确认修复合入、完成用户验证，并将其准确纳入 Beta 发布说明。**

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
**日期：2026-12-23**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> **数据口径**：本日报依据所提供的过去 24 小时更新数据，部分记录日期为 12 月 22 日。24 条 PR 中仅展示了 20 条；`CLOSED` 不等同于已合并，因此下文不会将关闭状态直接视为代码已进入主分支。Release 说明存在截断，PR 评论数为 `undefined`，Issue 评论正文未提供。

## 1. 今日速览

LobsterAI 今日保持**较高开发活跃度**：过去 24 小时有 24 条 PR 更新，其中 23 条已合并或关闭、1 条待合并，同时发布了 `2026.12.22` 版本。版本主线是增强多智能体委派、完善 IM 定时任务投递，并扩展编辑器与移动端能力；相关进展可见于[版本发布页](https://github.com/netease-youdao/LobsterAI/releases)及[运行时升级 PR #3511](https://github.com/netease-youdao/LobsterAI/pull/3511)。修复工作密集覆盖运行时中断、桌面会话状态、平台兼容性和文档预览，显示项目正处于“功能扩展与稳定性收敛并行”的阶段。社区侧只有 2 条 Issue 更新，诉求集中于账号服务恢复和晨报内容去重；由于缺少评论正文及 PR 评论统计，暂不能据此判断社区满意度或响应效率。

## 2. 版本发布

### LobsterAI 2026.12.22

**版本入口：[GitHub Releases](https://github.com/netease-youdao/LobsterAI/releases)**

| 更新方向 | 已披露内容 | 用户价值与关联链接 |
|---|---|---|
| 智能体运行时 | DeepSeek Harness 升级至 `0.3.0-rc.4`，支持跨智能体委派任务投影与交接 | 提升跨智能体任务的可见性和接续体验；[PR #3511](https://github.com/netease-youdao/LobsterAI/pull/3511)、[PR #3505](https://github.com/netease-youdao/LobsterAI/pull/3505) |
| Markdown 编辑 | 引入基于 ProseMirror 的所见即所得编辑器 | 改善内容编辑体验；[版本说明](https://github.com/netease-youdao/LobsterAI/releases) |
| IM 与自动化 | 从 IM 创建的定时任务可回投来源会话；增强 POPO 媒体处理 | 减少在桌面端与聊天工具之间切换，支持更丰富的附件输入；[PR #3502](https://github.com/netease-youdao/LobsterAI/pull/3502)、[PR #3508](https://github.com/netease-youdao/LobsterAI/pull/3508) |
| 移动端 | iOS、Android、HarmonyOS 团队登录，以及移动端云定时任务 | 扩展团队与移动场景下的使用能力；[版本说明](https://github.com/netease-youdao/LobsterAI/releases) |

**破坏性变更与迁移注意事项：**

- **未在已提供说明中看到明确的破坏性变更或强制迁移步骤**；由于发布说明被截断，不能据此确认完全没有兼容性变化。[版本说明](https://github.com/netease-youdao/LobsterAI/releases)
- 对自行构建或维护运行时补丁的开发者，建议核对 DSH `0.3.0-rc.4` 对应补丁及工具包装适配；升级 PR 涉及 30 个版本化运行时补丁文件。[PR #3511](https://github.com/netease-youdao/LobsterAI/pull/3511)
- 对使用 IM 定时任务的团队，建议验收原会话、群聊及话题路由，并检查是否仍有自定义脚本重复发送结果。后续修复明确要求优先使用内置投递。[PR #3502](https://github.com/netease-youdao/LobsterAI/pull/3502)、[PR #3519](https://github.com/netease-youdao/LobsterAI/pull/3519)

## 3. 项目进展

以下重点 PR 在数据中均标为 **CLOSED**；是否合并及进入哪个版本，仍需查看各 PR 的合并记录。

| 方向 | 重要进展 | 对项目的推进 |
|---|---|---|
| 多智能体协作 | 跨智能体委派任务投影、交接及委派运行 UI 简化 | 不只是增加任务执行能力，也在改善用户追踪委派任务的路径。[#3505](https://github.com/netease-youdao/LobsterAI/pull/3505)、[#3511](https://github.com/netease-youdao/LobsterAI/pull/3511) |
| IM 自动化闭环 | 定时任务回投来源聊天，覆盖 8 个保留的 IM 平台；补充内置投递提示 | 推进“聊天中创建任务—后台执行—原会话接收结果”的完整流程，减少重复发群风险。[#3502](https://github.com/netease-youdao/LobsterAI/pull/3502)、[#3519](https://github.com/netease-youdao/LobsterAI/pull/3519) |
| 文档工具 | 集成 Darkline PDF 阅读与工具，涵盖文本搜索、提取、OCR、比较及页面操作 | 从文档预览进一步向文档处理扩展，并对接 Electron 与 DSH。[#3517](https://github.com/netease-youdao/LobsterAI/pull/3517) |
| 会话与执行可靠性 | 处理中断轮次边界、瞬时流式错误、模型上下文元数据及停止提醒 | 集中修复长任务与交互控制链路中的状态一致性问题。[#3509](https://github.com/netease-youdao/LobsterAI/pull/3509)、[#3515](https://github.com/netease-youdao/LobsterAI/pull/3515)、[#3522](https://github.com/netease-youdao/LobsterAI/pull/3522) |
| 桌面平台体验 | 减少 Windows 后台进程和忙碌光标，避免 macOS Git 凭据存储触发钥匙串重置提示 | 降低日常使用中的资源与系统交互干扰。[#3503](https://github.com/netease-youdao/LobsterAI/pull/3503)、[#3506](https://github.com/netease-youdao/LobsterAI/pull/3506)、[#3521](https://github.com/netease-youdao/LobsterAI/pull/3521) |

**整体判断**：本轮进展较为实质，既有已发布的协作与自动化能力，也有一批针对核心使用路径的修复。但不能将 23 条“已合并/关闭”全部计作已交付功能，也不能认定 12 月 23 日关闭的 PR 已包含于 `2026.12.22` 版本。[版本入口](https://github.com/netease-youdao/LobsterAI/releases)

## 4. 社区热点

现有数据中，两条 Issue 均为 **1 条评论、0 个点赞**，热度并列；PR 缺少可用评论数，无法进行讨论热度排名。

| 议题 | 观察与背后诉求 |
|---|---|
| **账号限制与付费积分到期**：[Issue #3523](https://github.com/netease-youdao/LobsterAI/issues/3523) | 用户自述使用第三方反向代理/插件转接违反规则，已停止并请求提前解除限制。核心矛盾是服务恢复时间晚于套餐及另购积分的到期时间，体现出对申诉时效和付费权益处理的关注；不能将其直接归类为产品 Bug。 |
| **晨报标题去重预览**：[Issue #3514](https://github.com/netease-youdao/LobsterAI/issues/3514) | 用户希望在定时晨报执行前预览去重效果，同时避免丢失来源归属、误隐藏修订内容。诉求并非单纯“减少重复”，而是让去重规则可验证、可解释。 |

## 5. Bug 与稳定性

以下按**潜在影响**排序，并非维护者正式严重性评级。本批数据未显示已确认的崩溃事故或数据丢失报告；多数问题来自修复 PR，而非新增 Bug Issue。

| 优先级 | 问题及影响 | Fix 状态 |
|---|---|---|
| **高** | 停止请求、被动进度提醒与中断轮次上下文处理不当，可能影响任务控制和后续对话理解 | 已有修复 PR，均为 CLOSED；待核对发布归属。[#3522](https://github.com/netease-youdao/LobsterAI/pull/3522)、[#3509](https://github.com/netease-youdao/LobsterAI/pull/3509) |
| **高** | HTTP 200 流中发生部分瞬时错误时，重试分类不足，影响生成连续性 | 已有 CLOSED 修复 PR，针对特定流式错误增加重试分类。[#3515](https://github.com/netease-youdao/LobsterAI/pull/3515) |
| **中高** | DSH 冷启动就绪后，桌面运行模式预设可能不刷新，影响任务配置 | **修复 PR 仍 OPEN**，是当前明确待处理项。[#3507](https://github.com/netease-youdao/LobsterAI/pull/3507) |
| **中** | 首次发消息前工作目录被移动，影响临时会话、草稿和权限预设展示 | 已有 CLOSED 修复 PR。[#3520](https://github.com/netease-youdao/LobsterAI/pull/3520) |
| **中** | macOS Git 保存凭据可能弹出钥匙串重置提示，造成误操作风险 | 已有 CLOSED 修复 PR；改为只读标准凭据助手，忽略写入和删除操作。[#3521](https://github.com/netease-youdao/LobsterAI/pull/3521) |
| **中** | IM 通道退出、POPO STOMP 生命周期及 Windows 残留 DSH 进程清理问题 | 已有 CLOSED 修复 PR。[#3510](https://github.com/netease-youdao/LobsterAI/pull/3510) |
| **中低** | Word 预览卡在加载、Windows 忙碌光标和进程偏多、移动端签到横幅闪烁 | 均已有 CLOSED 修复 PR。[#3516](https://github.com/netease-youdao/LobsterAI/pull/3516)、[#3503](https://github.com/netease-youdao/LobsterAI/pull/3503)、[#3506](https://github.com/netease-youdao/LobsterAI/pull/3506)、[#3512](https://github.com/netease-youdao/LobsterAI/pull/3512) |

**验证信号**：PR #3516 报告相关 265 项测试通过；PR #3519 报告相关测试、编译与检查通过，但明确表示**尚未实测真实群聊推送**。这说明存在积极的自动化回归投入，同时 IM 投递仍需端到端验收。[#3516](https://github.com/netease-youdao/LobsterAI/pull/3516)、[#3519](https://github.com/netease-youdao/LobsterAI/pull/3519)

## 6. 功能请求与路线图信号

- **用户需求：晨报去重预览。** 当前展示的 PR 中没有直接对应实现，尚无足够证据判断会进入下一版本。它与定时任务方向相关，但去重逻辑、来源保留和修订识别仍是独立需求。[Issue #3514](https://github.com/netease-youdao/LobsterAI/issues/3514)
- **后续版本候选：PDF 工具与预览扩展。** 已出现完整功能 PR，但现有发布摘要未明确列入，建议跟踪其合并记录及后续版本说明。[PR #3517](https://github.com/netease-youdao/LobsterAI/pull/3517)
- **近期修复候选：桌面预设刷新与 IM 投递提示。** 前者仍待合并，后者已关闭；二者都紧贴现有核心功能，值得优先关注，但没有已确认的版本承诺。[PR #3507](https://github.com/netease-youdao/LobsterAI/pull/3507)、[PR #3519](https://github.com/netease-youdao/LobsterAI/pull/3519)
- **产品方向信号：降低任务发起成本。** Banner 支持跳转新任务、指定模型及预填提示词，显示项目在完善功能入口与任务启动体验。[PR #3504](https://github.com/netease-youdao/LobsterAI/pull/3504)

## 7. 用户反馈摘要

**由于未提供评论正文，以下仅提炼 Issue 主文，不将其表述为评论结论。**

- **付费用户的时效性痛点**：账号限制与积分到期重叠，使用户担忧已付费额度无法使用；其明确请求是提前恢复服务。现有材料无法确认维护者是否提供了解封、延期或补偿方案。[Issue #3523](https://github.com/netease-youdao/LobsterAI/issues/3523)
- **信息聚合用户的可信度诉求**：晨报需要在减少重复的同时保留来源和更新差异，说明“自动整理是否丢信息”是实际使用顾虑。[Issue #3514](https://github.com/netease-youdao/LobsterAI/issues/3514)
- **满意度证据不足**：两条 Issue 均无点赞，且缺少评论内容，不能推导总体满意或不满意，也不能用 PR 数量代替用户体验评价。[Issues 列表](https://github.com/netease-youdao/LobsterAI/issues)

## 8. 待处理积压

本批材料只覆盖短时间窗口，**无法识别长期未响应的重要积压**。目前可明确提醒维护者关注：

| 优先级 | 待处理项 | 建议 |
|---|---|---|
| 高：时效敏感 | [Issue #3523：账号申诉](https://github.com/netease-youdao/LobsterAI/issues/3523) | 尽快明确申诉路径及积分到期规则；公开回复避免扩散账号信息，必要时转入私密客服渠道。 |
| 中高：核心流程 | [PR #3507：冷启动预设刷新](https://github.com/netease-youdao/LobsterAI/pull/3507) | 优先完成评审，验证 Host 就绪与连接状态未变化的启动路径。 |
| 中：需求澄清 | [Issue #3514：晨报去重预览](https://github.com/netease-youdao/LobsterAI/issues/3514) | 明确“重复标题”和“内容修订”的处理边界，并判断需求属于示例文档、预览界面还是执行逻辑。 |

**健康度结论**：开发侧产出活跃，功能扩展与回归修复并重；主要待观察项是核心修复的实际发布覆盖、IM 真实环境验证，以及时效敏感用户问题的处理闭环。现有数据不足以评价长期积压规模或维护者响应速度。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期：2026-12-23**  
**项目：[moltis-org/moltis](https://github.com/moltis-org/moltis)**

> 本报依据提供的过去 24 小时数据生成；不代表仓库完整历史状态。唯一更新的 PR 时间字段为 2026-12-22，以下按给定统计窗口纳入。

## 1. 今日速览
过去 24 小时，Moltis 共记录 **0 条 Issue 更新、1 条 PR 更新、0 个新版本发布**，整体活跃度较低。唯一更新为待合并的 MCP 文档 PR，补充无需密钥的 `streamable-http` 服务配置示例及社区服务参考。统计窗口内没有 PR 合并或关闭，因此尚无已落地的功能、修复或文档变更。当前数据不足以判断项目长期维护趋势，也不能将“无 Bug 报告”视为稳定性改善的证据。  
来源：[项目仓库](https://github.com/moltis-org/moltis) · [PR #1424](https://github.com/moltis-org/moltis/pull/1424)

## 2. 项目进展
**暂无合并或关闭的重要 PR，当前进展集中在待审文档贡献。**

- **[#1424：补充免密钥 MCP `streamable-http` 配置示例](https://github.com/moltis-org/moltis/pull/1424)**  
  作者：`pluginmd`；状态：**OPEN**；创建及更新日期：2026-12-22。  
  根据提供的摘要，该 PR 增加省略 `Authorization`、设置描述性 `User-Agent` 的配置示例，并在 Community Servers 中引用 [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com)，标注 `v1.2.0` 与 `CC-BY-4.0`。  
  **推进价值：**有助于明确无需认证的 MCP 服务接入方式，降低配置试错成本；属于文档与生态可发现性改进，不能据此认定新增了底层协议能力。该 PR 尚未合并，收益仍待落地。

## 3. 社区热点
- **唯一可见议题：无需密钥的 MCP 服务如何配置。**  
  [PR #1424](https://github.com/moltis-org/moltis/pull/1424) 获得 **0 个 👍**，评论字段为 `undefined`，即评论数未知，不能按零评论处理，也无法判断讨论热度。其背后体现的是对“认证头是否必需”和“可参考哪些社区服务”的说明需求，但这只是贡献内容所反映的方向，并非已验证的广泛用户诉求。

## 4. Bug 与稳定性
- **统计窗口内未提供新增或活跃的 Bug、崩溃、回归问题。**  
  因 Issue 更新为 0，无法形成严重程度排序，也没有可确认的对应 fix PR。唯一可见的 [PR #1424](https://github.com/moltis-org/moltis/pull/1424) 是文档变更，不应计为运行时缺陷修复。  
  跟踪入口：[项目 Issues](https://github.com/moltis-org/moltis/issues)

## 5. 功能请求与路线图信号
- **未观察到新的正式功能请求；MCP 接入文档与社区服务发现是本次可见的改进方向。**  
  [PR #1424](https://github.com/moltis-org/moltis/pull/1424) 显示贡献者正在补齐无认证服务的使用示例。若获合并，该内容可能进入后续文档更新；目前没有合并记录、里程碑或发布计划，**不能判断其会被纳入下一版本**。

## 6. 用户反馈摘要
- **暂无可提炼的真实用户评论反馈。**  
  本次未提供 Issue 或评论正文，无法判断用户满意度、具体故障场景或使用痛点。[PR #1424](https://github.com/moltis-org/moltis/pull/1424) 仅能说明贡献者认为免密钥配置示例具有补充价值，不宜扩展为社区普遍反馈。

## 7. 待处理积压
- **待审：[PR #1424](https://github.com/moltis-org/moltis/pull/1424)。**  
  该 PR 于前一日创建，尚不足以认定为长期积压。建议维护者核对配置示例与当前实现的一致性，以及社区服务版本、许可标注和引用方式。
- **长期积压情况未知。**  
  当前数据不包含历史待处理列表，无法识别长期未响应的重要事项。  
  排查入口：[开放 Issues](https://github.com/moltis-org/moltis/issues?q=is%3Aissue+is%3Aopen) · [开放 PR](https://github.com/moltis-org/moltis/pulls?q=is%3Apr+is%3Aopen)

**健康度结论：**今日呈现低活跃、以文档贡献为主的状态；没有可见的新稳定性风险信号，但样本过少，尚不足以评价维护响应效率或项目长期健康度。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-12-23｜统计口径：所提供的过去 24 小时数据**

> **数据说明**：任务标注项目为 CoPaw，但提供的 Issue/PR 均指向 `agentscope-ai/QwenPaw`，下文保留日报名称并使用数据中的实际仓库链接。22 条 PR 更新仅展示了 20 条；PR 评论数为 `undefined`，且未提供 Issue 评论正文，因此无法核实讨论热度排行或提炼评论原话。`CLOSED` 也不等同于已合并。

## 1. 今日速览

过去 24 小时共有 **5 条 Issue、22 条 PR 更新**，其中 17 条 PR 待合并、5 条已合并或关闭，开发活动较活跃，但 Issue 关闭数为 0。工作重点集中在 **MCP 协议兼容、平台账号与设备管理、会话运行隔离、搜索插件化**，同时补齐 Windows 安装与长期运行维护能力。部分分散的平台功能已向统一方案收敛，但现有数据无法确认今天实际合并了哪些代码，不能把关闭数量直接视为交付量。今日无新版本发布；[`#9443`](https://github.com/agentscope-ai/QwenPaw/pull/9443) 正提议将主线版本从 `2.3.2b1` 调整为 `2.3.1.post1`，尚不能据此确认发布计划。

## 2. 项目进展

### 平台能力整合：旧方案关闭，统一方案待审

- **账号会话、手机登录和设备管理统一推进**：[`#9445`](https://github.com/agentscope-ai/QwenPaw/pull/9445) 试图区分本地安装、托管部署和隔离 Web App，并复用 Platform 的移动登录服务。其说明明确替代 #9395、#9427 和 #9442，体现出从局部修补转向统一实现。
- 今日已关闭的 [`#9442`](https://github.com/agentscope-ai/QwenPaw/pull/9442) 解决“重装或换机后，旧设备占满账号节点额度”的问题；已关闭的 [`#9427`](https://github.com/agentscope-ai/QwenPaw/pull/9427) 处理嵌入式 Console 的 Platform 来源校验问题。**两项需求仍应跟踪 #9445，而非认定已交付。**

### 两项小修复关闭，但不能计入已落地成果

- [`#9438`](https://github.com/agentscope-ai/QwenPaw/pull/9438)：拟在 Skill 的 YAML frontmatter 解析失败、元数据回退为空时给出警告，改善故障可见性。
- [`#9437`](https://github.com/agentscope-ai/QwenPaw/pull/9437)：拟允许清空图片工具 API Key，以使用已有的环境变量回退机制。

两者均标注 **Close-and-review-later**，当前只能确认关闭，不能确认修复已进入主线。

### 会话 UI 继续迭代

[`#9424`](https://github.com/agentscope-ai/QwenPaw/pull/9424) 已关闭，但描述为模板，无法判断其实际贡献。相关方向仍有开放中的 [`#9425`](https://github.com/agentscope-ai/QwenPaw/pull/9425)：提供可选的新会话界面，处理运行恢复和逐会话工具隔离，并保留旧聊天界面作为默认。

**进展判断**：今天的主要成果更接近“方案整合与候选实现积累”，而非可验证的大批量发布。核心能力方向明确，实际交付仍取决于后续评审、合并与测试。

## 3. 社区热点

**无法建立真实热度榜**：5 条 Issue 均为 1 条评论、0 个 👍；PR 评论数缺失。以下按问题关联度和影响范围列出重点议题，而非按讨论量排名。

| 重点议题 | 关联条目 | 背后诉求 |
|---|---|---|
| MCP 请求用户确认与多轮交互 | [Issue #9439](https://github.com/agentscope-ai/QwenPaw/issues/9439)、[Issue #9440](https://github.com/agentscope-ai/QwenPaw/issues/9440)、[PR #9441](https://github.com/agentscope-ai/QwenPaw/pull/9441) | MCP 客户端不应只完成工具调用，还需支持服务端请求用户同意及补充输入 |
| 换机、重装与多设备接入 | [PR #9445](https://github.com/agentscope-ai/QwenPaw/pull/9445)、[PR #9442](https://github.com/agentscope-ai/QwenPaw/pull/9442) | 用户需要在无法访问旧电脑时仍能释放绑定额度，完成新设备登录 |
| 长期运行的存储维护 | [PR #9434](https://github.com/agentscope-ai/QwenPaw/pull/9434)、[PR #9433](https://github.com/agentscope-ai/QwenPaw/pull/9433) | 常驻智能体需要自动清理过期结果，也需要可预览的离线维护工具 |
| 大型 Skill Pool 的可用性 | [PR #9436](https://github.com/agentscope-ai/QwenPaw/pull/9436)、[PR #9429](https://github.com/agentscope-ai/QwenPaw/pull/9429) | 按名称之外，还需按更新时间排序；同题并行实现值得维护者协调 |

## 4. Bug 与稳定性

以下为**基于摘要的排查优先级**，不是官方严重性评级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：安全相关待核实** | [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435) 涉及工具配置敏感字段及 API Key；摘要被截断，无法确认具体暴露方式、范围与条件 | 关联 [#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) 仅处理清空 Key 的表单校验，已关闭；**不能据此认定安全问题已修复** |
| **高：MCP 功能阻断** | [#9439](https://github.com/agentscope-ai/QwenPaw/issues/9439)：未声明或响应 `elicitation/create`，使用该机制请求用户同意的服务会失败 | 有开放 fix PR [#9441](https://github.com/agentscope-ai/QwenPaw/pull/9441)，计划接入审批 UI |
| **高：Windows 插件启动失败** | [#9431](https://github.com/agentscope-ai/QwenPaw/issues/9431)：关闭长路径支持时，依赖状态目录生成的 reader lease 路径可能超过 `MAX_PATH` | 有开放 fix PR [#9432](https://github.com/agentscope-ai/QwenPaw/pull/9432) |
| **中：现代 MCP 协议兼容缺口** | [#9440](https://github.com/agentscope-ai/QwenPaw/issues/9440)：缺少 2026-07-28 MRTR 的 `input_required / inputResponses` 支持 | 未见明确对应实现；不能假定 #9441 已覆盖 |
| **低／待确认：界面显示** | [#9426](https://github.com/agentscope-ai/QwenPaw/issues/9426)：反馈 MCP 界面原始图标显示异常 | 未见对应 fix PR；需补充预期效果及复现条件 |

**其他稳定性修复候选：**

- **MCP 连接状态误判**：[`#9422`](https://github.com/agentscope-ai/QwenPaw/pull/9422) 拟区分“仍在连接”和“握手失败”，避免保存客户端后立即打开权限页出现误导性的 502/503。
- **过期工具结果持续占盘**：[`#9434`](https://github.com/agentscope-ai/QwenPaw/pull/9434) 拟在运行期间定期清理，补上仅关闭 Agent 时清理的缺口。
- **uv 环境升级失败**：[`#9430`](https://github.com/agentscope-ai/QwenPaw/pull/9430) 拟在当前虚拟环境缺少 pip、PATH 也无 uv 时，通过 `ensurepip` 尝试恢复升级能力。

## 5. 功能请求与路线图信号

以下均为开放 PR，说明已有实现提案，**不代表已承诺纳入下一版本**。

- **搜索后端插件化**：[`#9444`](https://github.com/agentscope-ai/QwenPaw/pull/9444) 允许第三方通过公开 SDK 提供搜索服务，同时保留既有 `web_search` 工具接口，是扩展生态的重要信号。
- **会话级运行配置统一**：[`#9423`](https://github.com/agentscope-ai/QwenPaw/pull/9423) 将 ACP 与原生执行统一到经过验证的会话配置，使同一 Agent 的不同会话可使用不同模型、目录和运行模式。
- **可恢复、隔离的新会话体验**：[`#9425`](https://github.com/agentscope-ai/QwenPaw/pull/9425) 面向切换 Agent、刷新页面及断线重连时的消息与工具状态归属问题；可选启用有利于渐进验证。
- **日常交互改进**：[`#9428`](https://github.com/agentscope-ai/QwenPaw/pull/9428) 保存新聊天的偏好 Loop 模式；[`#9421`](https://github.com/agentscope-ai/QwenPaw/pull/9421) 用 `/history compact` 解释上下文压缩判断。
- **Skill 排序**：[`#9436`](https://github.com/agentscope-ai/QwenPaw/pull/9436) 与 [`#9429`](https://github.com/agentscope-ai/QwenPaw/pull/9429) 同时覆盖名称、更新时间排序，需求清楚，但应先收敛实现。

**下一版本观察点**：MCP elicitation、Windows 路径兼容和安装升级修复具有明确问题指向，值得优先观察；平台、搜索插件化和会话重构涉及较大变更，更需关注集成测试与评审结果。

## 6. 用户反馈摘要

**未提供评论正文，无法提炼评论中的满意度或直接引语。** 从 Issue 描述及 PR 问题陈述，可确认以下使用痛点：

- **工具接入被协议能力卡住**：使用需要用户确认的 MCP 服务时，客户端能力缺失会直接中断调用，而不只是影响体验。[#9439](https://github.com/agentscope-ai/QwenPaw/issues/9439)
- **Windows 环境兼容仍有边界问题**：目录可写不意味着插件能启动，路径长度仍会影响依赖协调文件创建。[#9431](https://github.com/agentscope-ai/QwenPaw/issues/9431)
- **设备生命周期需要完整支持**：重装、丢失旧电脑等场景下，用户需要从新设备解除旧绑定。[#9442](https://github.com/agentscope-ai/QwenPaw/pull/9442)
- **配置界面需与后端行为一致**：后端支持环境变量回退，但表单强制要求 API Key，会阻断本可成立的配置方式。[#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437)

## 7. 待处理积压与维护提醒

现有条目均为近期创建或更新，**不足以识别“长期未响应”的积压**。建议优先跟踪：

1. **明确安全报告的事实与处置状态**：补全 [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435) 的问题拆分、影响范围及对应修复，避免把表单修复误当作安全问题闭环。
2. **划清两代 MCP 交互支持范围**：分别跟踪 [#9439](https://github.com/agentscope-ai/QwenPaw/issues/9439) 的 elicitation 和 [#9440](https://github.com/agentscope-ai/QwenPaw/issues/9440) 的 MRTR，明确 [#9441](https://github.com/agentscope-ai/QwenPaw/pull/9441) 的覆盖边界。
3. **收敛重复贡献**：尽快协调 [#9436](https://github.com/agentscope-ai/QwenPaw/pull/9436) 与 [#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429)，减少重复评审和后续冲突。
4. **为关闭但延期审查的修复保留追踪入口**：关注 [#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437)、[#9438](https://github.com/agentscope-ai/QwenPaw/pull/9438)，避免需求随 PR 关闭而丢失。
5. **关注大体量 PR 的验证负担**：平台整合 [#9445](https://github.com/agentscope-ai/QwenPaw/pull/9445)、会话 UI [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425)、运行时重构 [#9423](https://github.com/agentscope-ai/QwenPaw/pull/9423) 并行推进，应重点验证登录、会话隔离、断线恢复及配置兼容。

**总体健康度：开发活跃，需求响应有可见进展；但合并交付证据不足，多项大改并行增加了评审与回归测试压力。短期应优先推动安全报告澄清、MCP 兼容修复和 Windows 启动问题形成可验证闭环。**

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-23｜统计范围：所提供的过去 24 小时 GitHub 数据**

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **6 条 Issue 更新、25 条 PR 更新**，其中 **19 条 PR 待合并、6 条已合并或关闭**，开发活跃度较高。工作重点集中在飞书附件处理、PostgreSQL 记忆检索、SOP 工作流控制，以及运行时可靠性。当前最值得关注的是 **RustSec 依赖安全告警仍未闭环**，以及 Linux AppImage 在 Wayland 下无法启动的问题。本期无新版本发布，多项功能仍处于提案或审查阶段，不能视为已交付能力。  
[项目仓库](https://github.com/zeroclaw-labs/zeroclaw) · [Issues](https://github.com/zeroclaw-labs/zeroclaw/issues) · [PRs](https://github.com/zeroclaw-labs/zeroclaw/pulls)

> **数据口径：**25 条 PR 仅提供了其中 20 条详情；PR 评论数为 `undefined`，无法据此判断讨论热度。`CLOSED` 不等于已合并，下文对这类条目只确认“已关闭”。

## 2. 项目进展

### 已关闭的重要 PR：有推进记录，但合入情况待确认

| PR | 工作内容与价值 | 当前可确认状态 |
|---|---|---|
| [#13589 飞书附件下载边界修复](https://github.com/zeroclaw-labs/zeroclaw/pull/13589) | 根据响应 `Content-Type` 选择附件大小限制，并限制分块读取，改善附件处理的正确性与资源边界控制。 | 已关闭，未提供合并标记 |
| [#13592 新增 AIGROW 模型提供商](https://github.com/zeroclaw-labs/zeroclaw/pull/13592) | 提议内置 OpenAI 兼容提供商配置，减少手动填写自定义端点的成本。 | 已关闭，不能据此认定提供商已可用 |
| [#13588 更新 distroless 基础镜像](https://github.com/zeroclaw-labs/zeroclaw/pull/13588) | 更新容器基础镜像摘要，属于依赖维护工作；机器人同时提示无法应用更新冷却期。 | 已关闭，未提供合并标记 |

**整体推进判断：**本期能确认的是修复与功能提案持续流入、部分 PR 已结束处理；由于缺少合并标记和另外 5 条 PR 的详情，无法准确计算实际交付量。工程重心明显偏向完善既有能力，而非单纯扩充模型接入数量。  
[全部 PR](https://github.com/zeroclaw-labs/zeroclaw/pulls)

### 仍待合并、值得关注的工程进展

- **会话数据一致性：**[#13605](https://github.com/zeroclaw-labs/zeroclaw/pull/13605) 修复会话记录恢复、冷缓存重载期间，新增消息可能被旧快照覆盖的问题，直接关系到对话历史完整性。
- **工作流可控性：**[#13602](https://github.com/zeroclaw-labs/zeroclaw/pull/13602) 提议支持 SOP 在步骤边界暂停、恢复时检查容量，更适合需要人工介入或资源调度的长流程。
- **故障可诊断性：**[#13601](https://github.com/zeroclaw-labs/zeroclaw/pull/13601) 让 `sop list` 显式报告加载失败；[#13600](https://github.com/zeroclaw-labs/zeroclaw/pull/13600) 区分浏览器探测超时与未安装；[#13598](https://github.com/zeroclaw-labs/zeroclaw/pull/13598) 改善守护进程启动时的日志位置提示。

## 3. 社区热点

**可见讨论量较低，尚无明显“高热度”话题。**提供的 Issue 中，以下三项均为 **1 条评论、0 个点赞**，并列最高；PR 评论数缺失，不作热度排序。

| 话题 | 可见信号 | 背后诉求 |
|---|---|---|
| [#13586 安全扫描失败](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | 1 条评论，`security`、`risk:high` | 需要及时处理依赖告警，避免部分升级被误判为全部修复。 |
| [#13585 PostgreSQL 向量与混合召回](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) | 1 条评论，已有对应 PR | 用户期望记忆后端真正使用嵌入向量，而不仅是保存相关字段、检索仍依赖全文搜索。 |
| [#13577 回合前决策模型层](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | 1 条评论 | 希望以轻量模型先做分类、路由和编排，反映多模型协作及成本、延迟优化需求。 |

## 4. Bug 与稳定性

以下按潜在影响与处置优先级排序；除原始标签外，不额外推定官方严重等级。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高：依赖安全告警** | [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) 涉及多项 RustSec 公告，Issue 仍开放。现有摘要不足以判断具体部署的可利用性。 | **有部分修复 PR，尚未合并：**[#13595](https://github.com/zeroclaw-labs/zeroclaw/pull/13595) 升级 wasmtime、cranelift；其明确说明 matrix-sdk 的相关告警仍未解决。 |
| **高：桌面端启动阻断** | [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) 报告 v0.9.1 Linux x86_64 AppImage 在 Wayland 下出现 `EGL_BAD_PARAMETER`，无法启动；原报告标为 S1。 | 所提供数据中**未见对应修复 PR**。该条最后更新时间为 12 月 22 日，本期作为持续风险列入。 |
| **高：会话消息可能丢失** | 恢复会话记录时的读写竞争，可能覆盖期间追加的消息。 | **有待合并修复：**[#13605](https://github.com/zeroclaw-labs/zeroclaw/pull/13605)。 |
| **中：语音回退配置不一致** | [#13604](https://github.com/zeroclaw-labs/zeroclaw/issues/13604) 指出公共 Voice Wake 构造器需遵循全局转录回退；[#13603](https://github.com/zeroclaw-labs/zeroclaw/issues/13603) 要求校验默认提供商确已配置。 | 未见直接对应修复 PR；两者均关联 #12198 所引入或恢复的配置能力。 |
| **中：模型输出中断后的重复执行风险** | 中断后直接提示重试，可能让用户重新发起已部分执行的工作。 | **有待合并改进：**[#13584](https://github.com/zeroclaw-labs/zeroclaw/pull/13584)，带 `needs-author-action` 标签。 |
| **中低：错误提示误导排障** | SOP 加载失败被静默忽略、浏览器探测超时被误报为未安装。 | 分别已有待合并修复 [#13601](https://github.com/zeroclaw-labs/zeroclaw/pull/13601)、[#13600](https://github.com/zeroclaw-labs/zeroclaw/pull/13600)。 |

## 5. 功能请求与路线图信号

以下仅按“是否已有实现 PR”判断落地信号，**不代表维护者已承诺纳入下一版本**。

| 方向 | 需求与实现信号 | 判断 |
|---|---|---|
| **PostgreSQL 语义记忆** | [Issue #13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) 已有 [PR #13587](https://github.com/zeroclaw-labs/zeroclaw/pull/13587)，计划支持 pgvector 余弦检索和混合召回。 | 落地信号明确，但 PR 为 XL、`risk:high` 且需作者处理，合入仍有不确定性。 |
| **飞书附件工作流** | [#13607](https://github.com/zeroclaw-labs/zeroclaw/pull/13607) 将图片、二进制文件及被截断文本保存到工作区 `lark_files/`；[#13606](https://github.com/zeroclaw-labs/zeroclaw/pull/13606) 开放附件大小限制配置。 | 同一场景连续改进，体现从“接收内容”向“让 Agent 后续处理文件”延伸。 |
| **可暂停的 SOP 编排** | [#13602](https://github.com/zeroclaw-labs/zeroclaw/pull/13602) 已有步骤边界暂停和容量检查实现提案。 | 已进入代码审查阶段，但改动规模为 XL。 |
| **回合前模型路由** | [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) 提出配置驱动、可选启用的轻量决策层。 | 当前可见仍是需求阶段，未见对应实现 PR。 |
| **外部服务接入** | [#13597 Gemini Files API](https://github.com/zeroclaw-labs/zeroclaw/pull/13597)、[#13593 Gainflow 搜索](https://github.com/zeroclaw-labs/zeroclaw/pull/13593)、[#13590 Sidehop 提供商](https://github.com/zeroclaw-labs/zeroclaw/pull/13590) 均在待合并队列。 | 接入面继续扩大；前两项带高风险标签，Gemini PR 还需作者处理。 |
| **多 Agent 识别体验** | [#13594](https://github.com/zeroclaw-labs/zeroclaw/pull/13594) 为各 Agent 增加可选工作区头像。 | 反映多 Agent 并行使用时的界面辨识需求，已有实现 PR。 |

## 6. 用户反馈摘要

**未提供评论正文，无法从评论中提炼真实评价、维护者回应或满意度。**以下仅依据 Issue 描述归纳，不代表社区共识：

- **“能安装但无法启动”是最直接的使用阻断。**Wayland 用户报告桌面应用在进入工作流前即失败，兼容性排查优先级应高于一般体验增强。  
  [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591)
- **用户关注功能是否真正生效，而非仅有配置或数据结构。**PostgreSQL 记忆请求明确指出嵌入字段未参与召回，说明实际检索行为与用户预期存在差距。  
  [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585)
- **部署者希望全局配置具有一致、可校验的语义。**转录默认提供商既要被各入口遵循，也应在配置变更时验证有效性，避免问题延迟到运行时暴露。  
  [#13603](https://github.com/zeroclaw-labs/zeroclaw/issues/13603) · [#13604](https://github.com/zeroclaw-labs/zeroclaw/issues/13604)

## 7. 待处理积压与维护提醒

本批条目主要创建于 **12 月 22—23 日**，不足以认定任何项目“长期未响应”。建议将以下内容作为**优先跟进队列**：

1. **安全告警需要完整闭环。**跟进 wasmtime 升级审查，同时明确 matrix-sdk 剩余告警的处理负责人和状态，避免只关闭部分问题。  
   [Issue #13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) · [PR #13595](https://github.com/zeroclaw-labs/zeroclaw/pull/13595)

2. **为 Wayland 启动失败补充排查进展。**当前可见评论为 0、未见修复关联，建议优先收集发行版、图形驱动及启动日志。  
   [Issue #13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591)

3. **推动 `needs-author-action` 条目解除阻塞。**重点包括 PostgreSQL 混合召回、Gemini 文件 API 和中断恢复提示；该标签只说明需要作者行动，不能据此认定维护停滞。  
   [#13587](https://github.com/zeroclaw-labs/zeroclaw/pull/13587) · [#13597](https://github.com/zeroclaw-labs/zeroclaw/pull/13597) · [#13584](https://github.com/zeroclaw-labs/zeroclaw/pull/13584)

**健康度结论：开发活跃、可靠性改进方向明确，但安全告警闭环、桌面端可用性及待合并改动的实际交付仍需持续观察。**

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*