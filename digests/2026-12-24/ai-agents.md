# OpenClaw 生态日报 2026-12-24

> Issues: 44 | PRs: 70 | 覆盖项目: 13 个 | 生成时间: 2026-12-24 02:10 UTC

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
**日期：2026-12-24**  
**项目：**[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据口径：**本报告依据提供的过去 24 小时更新快照，不含额外在线核验。PR 的 `CLOSED` 状态不等于已合并；Release 摘要存在截断；PR 评论数为 `undefined`，不能据此进行热度排名。用户反馈部分基于 Issue 正文摘要，而非未提供的评论内容。

## 1. 今日速览

过去 24 小时，项目有 **44 条 Issue 更新、70 条 PR 更新和 2 个版本发布记录**，开发与问题分诊活跃度较高。Issue 中新开或活跃 29 条、关闭 15 条；PR 中待合并 56 条、合并或关闭 14 条，但这些数字不能直接视为新增量或修复完成率。今日工作重点集中在 **Gateway 可用性、多智能体结果交付、认证与权限边界、升级恢复**，同时继续推进长耗时 MCP 工具、知识学习和远程访问功能。整体呈现“功能持续扩展、可靠性集中补强”的状态，但多个 P1 问题仍开放，关键修复还需经过评审、合并与发布验证。  
来源：[Issues](https://github.com/openclaw/openclaw/issues) · [Pull requests](https://github.com/openclaw/openclaw/pulls) · [Releases](https://github.com/openclaw/openclaw/releases)

## 2. 版本发布

### v2026.12.21-beta.2：重点改善升级回滚后的聊天保留
- **已知更新：**升级失败并回滚后，之前导入的旧聊天仍可在旧版本阅读，并可在重试升级时保留。
- **其他内容：**摘要提及自动更新清理和 `openclaw update cleanup`，但后文被截断，无法确认具体保留策略。
- **破坏性变更：**现有摘要未披露，不能据此认定没有。
- **迁移注意：**对涉及历史导入、回滚再升级的用户具有直接价值；生产环境采用前应核对完整说明，并备份会话与配置。  
链接：[Release v2026.12.21-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.2)

### v2026.12.19：较大规模稳定版发布
- 发布说明列出 **295 次提交、273 个 PR、98 名贡献者**；这是该版本的汇总规模，不是当日开发量。
- 当前片段仅说明 release notes 与 changelog 内容一致，未提供具体变更清单，因此无法可靠展开功能、破坏性变更或迁移步骤。  
链接：[Release v2026.12.19](https://github.com/openclaw/openclaw/releases/tag/v2026.12.19)

**升级提醒：**当前仍有升级后定时任务可能切换到付费 API 凭据、插件生命周期锁导致恢复延迟等报告。它们不应被自动归因于上述新版本，但升级验证应覆盖任务凭据、计费来源和 Gateway 恢复状态。  
链接：[#231605](https://github.com/openclaw/openclaw/issues/231605) · [#231614](https://github.com/openclaw/openclaw/issues/231614)

## 3. 项目进展

### 今日进入关闭状态的重要 PR
以下只能确认已关闭，**不能确认已合并或已进入发行版**。

| PR | 推进方向与价值 | 状态 |
|---|---|---|
| [#231649](https://github.com/openclaw/openclaw/pull/231649) | 调整子代理启动恢复逻辑，避免已停止的父代理在重启后被再次唤醒，同时保留合法恢复路径 | CLOSED，合并待核验 |
| [#231674](https://github.com/openclaw/openclaw/pull/231674) | 改善双操作员配置就绪测试，避免慢速代理删除导致 CI 误报 | CLOSED，合并待核验 |
| [#231663](https://github.com/openclaw/openclaw/pull/231663) | 消除自动化计费错误详情中的重复提示，保留供应商错误码 | CLOSED，合并待核验 |
| [#231675](https://github.com/openclaw/openclaw/pull/231675) | 补充 Abliteration 的 Arlen-1、Large Flash v2 模型条目及映射 | CLOSED，合并待核验 |

### 已关闭、值得回归验证的问题
- **macOS 大写 profile 名称导致 Gateway 无法启动**：P1 Issue 已关闭，直接涉及升级后可用性。链接：[#231156](https://github.com/openclaw/openclaw/issues/231156)
- **删除聊天后仍被跨会话记忆召回**：P1 隐私相关 Issue 已关闭，但快照未给出修复版本。链接：[#231573](https://github.com/openclaw/openclaw/issues/231573)
- **仅卸载状态却删除 CLI 和私有 Node**：Issue 已关闭，仍需核对交付版本与测试覆盖。链接：[#231315](https://github.com/openclaw/openclaw/issues/231315)

**进展判断：**今日可见推进主要在恢复正确性、测试稳定性和错误展示，而不是可以确认已交付的大型新功能。缺少合并标记、提交关联及完整发行说明，暂不能量化净交付成果。

## 4. 社区热点

### Issue 评论数领先的话题
1. **Android 经 Tailscale Serve 连接后无法自动重连：8 条评论。**短暂重启却可能导致数小时离线，需要通过网络切换恢复，反映移动端用户对无人值守重连的强烈需求。  
   链接：[#231110](https://github.com/openclaw/openclaw/issues/231110)

2. **外部卷阻塞可能耗尽 Gateway 文件系统线程池：3 条评论，P1。**问题可能从单次工具读取扩散为整个 Gateway 长时间无响应，核心诉求是资源隔离与故障影响范围控制。  
   链接：[#231159](https://github.com/openclaw/openclaw/issues/231159)

3. **Discord 按钮回复成功但本地会话未记录：2 条评论。**多代理场景下，“消息已发出”与“系统记住已发出”不一致，会影响后续上下文和审计。  
   链接：[#231632](https://github.com/openclaw/openclaw/issues/231632)

4. **HTTP MCP 调用传递 W3C `traceparent`：2 条评论。**用户希望模型调用、代理执行与远端工具组成完整链路，体现部署需求向可观测性深化。  
   链接：[#231507](https://github.com/openclaw/openclaw/issues/231507)

**热度限制：**所列记录的 👍 均为 0；PR 评论数缺失，因此不能声称某个 PR “讨论最多”或“反应最热”。

## 5. Bug 与稳定性

### P1：优先处理

| 问题 | 主要影响 | 修复 PR 情况 |
|---|---|---|
| [#231159](https://github.com/openclaw/openclaw/issues/231159) 外部卷读取阻塞 | Gateway 全局无响应，可持续数小时 | 快照未展示 |
| [#231636](https://github.com/openclaw/openclaw/issues/231636) 云工作区恢复遇 EPERM，回滚补丁失败 | 待处理结果卡住、会话队列阻塞 | 快照未展示；仍需补充信息 |
| [#231614](https://github.com/openclaw/openclaw/issues/231614) 更新后执行 `doctor --fix` 长时间等待 | Gateway 可能停机超过五分钟 | 标注有关联开放 PR，编号未提供 |
| [#231605](https://github.com/openclaw/openclaw/issues/231605) 升级改变定时任务认证来源 | 可能从 ChatGPT 订阅切换至计量 API，产生意外费用 | 快照未展示；需维护者及产品决策 |
| [#231436](https://github.com/openclaw/openclaw/issues/231436) 常规 OAuth 刷新终止执行中回合 | 正常令牌维护被当作授权替换或断开 | 快照未展示；需安全评审 |

### P2 及其他重要问题
- **子代理清理干扰另一子代理结果交付**：父代理可能错过响应机会，重启也不会重试。已有开放修复 [PR #231642](https://github.com/openclaw/openclaw/pull/231642)。  
  Issue：[#231640](https://github.com/openclaw/openclaw/issues/231640)

- **Gateway 重启后父代理未继续作答**：辅助代理结果已到达，但父代理仍可能沉默；快照未展示修复 PR。  
  Issue：[#231676](https://github.com/openclaw/openclaw/issues/231676)

- **Claude CLI 网络内容缺少不可信标记**：可能影响后续受信任记忆导入；已有开放修复 [PR #231628](https://github.com/openclaw/openclaw/pull/231628)，仍待作者处理。  
  Issue：[#231584](https://github.com/openclaw/openclaw/issues/231584)

- **访问校验前启动保存的重启任务**：需安全评审。正文称基于代码审查、未实际复现，不能因标签而认定已运行复现；未展示修复 PR。  
  Issue：[#231536](https://github.com/openclaw/openclaw/issues/231536)

- **延迟 `/stop` 可能取消后续甚至关联聊天中的工作**：正文明确尚未复现，需优先验证取消目标的时间语义；未展示修复 PR。  
  Issue：[#231527](https://github.com/openclaw/openclaw/issues/231527)

- **可信代理允许名单变更误伤保留用户**：新报回归，影响登录、worker 启动和自动化。尚无 P 等级，已有开放修复 [PR #231684](https://github.com/openclaw/openclaw/pull/231684)。  
  Issue：[#231683](https://github.com/openclaw/openclaw/issues/231683)

- **飞书会话出现 `terminal_unreleased` 后持续不回复**：报告者称三天内同一 sessionKey 出现 34 次，但当前仍标记需复现，未展示修复 PR。  
  Issue：[#231682](https://github.com/openclaw/openclaw/issues/231682)

## 6. 功能请求与路线图信号

| 方向 | 需求与进展 | 纳入后续版本的判断 |
|---|---|---|
| 长耗时 MCP 工具 | [PR #231564](https://github.com/openclaw/openclaw/pull/231564) 拟支持 MCP Tasks，允许工具数分钟后返回结果 | 已有实现提案，但体量 XL，存在交付及可用性风险，尚不宜判断下一版落地 |
| PostgreSQL 恢复副本保留策略 | [Issue #231506](https://github.com/openclaw/openclaw/issues/231506)、[PR #231576](https://github.com/openclaw/openclaw/pull/231576) 希望限制 `restore_` schema 持续增长 | 有实现，但涉及数据保留与恢复安全，需谨慎评审 |
| 持续学习历史聊天 | [PR #231651](https://github.com/openclaw/openclaw/pull/231651) 提议持续追赶全量聊天学习进度 | 明确等待存储方案维护者决策，合并前置条件尚未满足 |
| 插件安装显式确认 | [PR #231503](https://github.com/openclaw/openclaw/pull/231503) 用安装卡片替代代理直接安装插件和技能 | 人工授权边界更清晰，但仍待作者处理 |
| 新远程接入默认使用 ID v2 | [PR #231390](https://github.com/openclaw/openclaw/pull/231390) 减少用户后续重复迁移和设备审批 | 涉及兼容性与安全边界，需验证后推进 |
| Side chat 延迟复制 | [PR #231496](https://github.com/openclaw/openclaw/pull/231496) 首次发送时才复制父会话 | 面向长会话性能的明确优化，但存在会话状态风险 |
| MCP 分布式追踪 | [Issue #231507](https://github.com/openclaw/openclaw/issues/231507) 请求向 HTTP MCP 服务传递追踪上下文 | 当前主要是需求信号，未展示对应实现 |

**近期判断：**小范围正确性修复比上述大型特性更接近可评审落地，例如子代理清理修复已标记“证据充分、待维护者查看”；这仍不构成发布日期承诺。链接：[PR #231642](https://github.com/openclaw/openclaw/pull/231642)

## 7. 用户反馈摘要

以下是从报告者描述中归纳的真实场景，不能替代评论分析或满意度调查。

- **“恢复服务不该依赖手工干预。”**Android 用户遇到短暂服务重启后长时间断连；升级用户则可能在修复命令中等待数分钟。共同痛点是恢复过程缺少可靠性和可解释性。  
  链接：[#231110](https://github.com/openclaw/openclaw/issues/231110) · [#231614](https://github.com/openclaw/openclaw/issues/231614)

- **“后台已完成，不等于用户得到答案。”**多代理结果、重启续答和 Discord 回复镜像均存在完成状态与可见结果不一致的问题。  
  链接：[#231640](https://github.com/openclaw/openclaw/issues/231640) · [#231676](https://github.com/openclaw/openclaw/issues/231676) · [#231632](https://github.com/openclaw/openclaw/issues/231632)

- **“升级不能悄悄改变收费方式。”**计划任务从订阅凭据切换到计量 API 的报告，直接触及成本可控性和用户信任。  
  链接：[#231605](https://github.com/openclaw/openclaw/issues/231605)

- **“删除应真正影响记忆召回。”**跨会话记忆重新带回已删除聊天，说明用户对删除语义的预期不仅限于界面移除。该 Issue 已关闭，修复交付仍需核验。  
  链接：[#231573](https://github.com/openclaw/openclaw/issues/231573)

- **“长对话需要稳定的阅读体验。”**滚动时内容区域空白、回退消息后错误残留，都削弱了用户判断会话状态的能力。  
  链接：[#231557](https://github.com/openclaw/openclaw/issues/231557) · [#231677](https://github.com/openclaw/openclaw/issues/231677)

快照没有足够的正向评价材料，不能据此推断整体满意度。

## 8. 待处理积压

**未发现可据此确认的“长期未响应”条目。**所列对象多在 12 月 23—24 日创建，且缺少维护者响应身份和完整时间线。以下应视为优先评审队列，而非长期积压：

1. **升级后任务凭据与费用变化**：P1 且需产品决策，建议明确迁移规则、用户确认和凭据回退语义。  
   链接：[#231605](https://github.com/openclaw/openclaw/issues/231605)

2. **Gateway 全局阻塞与云工作区卡死**：优先补齐外部文件系统阻塞、权限失败和回滚失败的隔离测试。  
   链接：[#231159](https://github.com/openclaw/openclaw/issues/231159) · [#231636](https://github.com/openclaw/openclaw/issues/231636)

3. **权限降级后的运行中自动化**：P1 修复 PR 仍待作者处理，涉及高权限任务能否及时停止。  
   链接：[PR #231469](https://github.com/openclaw/openclaw/pull/231469)

4. **安全标记与重启任务授权顺序**：分别需要完成修复评审和实际复现验证。  
   链接：[PR #231628](https://github.com/openclaw/openclaw/pull/231628) · [Issue #231536](https://github.com/openclaw/openclaw/issues/231536)

5. **已具备评审条件的小型修复**：子代理结果交付、严格主线漂移恢复提示已标记待维护者查看，可优先确认以减少队列等待。  
   链接：[PR #231642](https://github.com/openclaw/openclaw/pull/231642) · [PR #231669](https://github.com/openclaw/openclaw/pull/231669)

**总体结论：**OpenClaw 保持高开发活跃度，问题描述中也出现了较多明确复现与配套修复；但当前健康度的关键不只是关闭数量，而是 **P1 故障修复是否实际发布，以及升级、权限变更和多代理恢复是否通过端到端回归验证**。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-24｜依据：所提供的过去 24 小时项目快照，未额外在线核验**

> **口径说明：**Issue、PR 数量均为窗口内更新条目数，不等于新增量；`CLOSED` 不代表已合并。Release 为发布记录数，不代表均在日报当天创建。Hermes 明细仅覆盖部分条目；NanoClaw、CoPaw 存在项目标识与条目仓库路径不一致的情况，跨项目结论应保留这一数据限制。

## 1. 生态全景

本次覆盖的 **13 个项目中，8 个有更新、5 个未记录活动**，合计 **107 条 Issue 更新、170 条 PR 更新、5 条 Release 记录**。OpenClaw 与 Hermes 合计贡献 **214 条 Issue/PR 更新，占总量约 77%**，是本窗口的主要活动中心，但这不等同于用户规模或市场份额。生态共同关注点正从“接入更多模型和工具”，转向**长期任务可靠执行、跨端结果送达、状态恢复及权限一致性**。功能扩张与质量巩固仍在并行，而大量关键修复尚处开放状态，“修复提案—合并—发布—用户验证”的闭环比活动数量更值得关注。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 健康度评估与主要观察 |
|---|---:|---:|---|---|
| **OpenClaw** | 44 | 70 | 2 条：稳定版、Beta | **高活跃、可靠性承压**；Gateway、升级凭据、多代理交付仍有关键开放问题 |
| **Hermes Agent** | 50 | 50 | 2 条：v1.1.0、Canary | **高活跃、大版本后修复密集**；配置完整性、上下文与客户端兼容性需重点验证 |
| **ZeroClaw** | 2 | 18 | 无 | **贡献活跃、高影响风险待闭环**；会话并发写入丢失及跨配置权限修复仍开放 |
| **CoPaw** | 2 | 11 | 无 | **贡献活跃、交付待验证**；全部 PR 开放，大体量变更增加评审和回归成本 |
| **NanoClaw** | 2 | 8 | 1 条：首个 Beta | **测试迭代与稳定版维护并行**；Beta 消息丢失、时间解析问题值得优先跟踪 |
| **NanoBot** | 6 | 7 | 无 | **小步维护与移动端探索并行**；关键修复是否合并未知，macOS 远程入口问题仍开放 |
| **LobsterAI** | 1 | 5 | 无 | **运行时与跨端体验集中调整**；5 条 PR 均关闭，但不能确认交付 |
| **NullClaw** | 0 | 1 | 无 | **低活动量、安全相关性高**；子代理沙箱配置传递修复待审 |
| PicoClaw | 0 | 0 | 无 | 本窗口无活动，长期健康度无法判断 |
| IronClaw | 0 | 0 | 无 | 同上 |
| TinyClaw | 0 | 0 | 无 | 同上 |
| Moltis | 0 | 0 | 无 | 同上 |
| ZeptoClaw | 0 | 0 | 无 | 同上 |
| **合计** | **107** | **170** | **5 条** | 活动高度集中，实际交付量无法据此计算 |

**判断边界：**不能将单日零活动视为停滞，也不能将高 PR 数直接视为高质量或高修复效率。

## 3. OpenClaw 在生态中的定位

### 综合定位：本样本中覆盖面较广、活动量领先的持续运行型助手平台

**相对优势**
- **维护活动密集。**114 条 Issue/PR 更新为本窗口最高，略高于 Hermes 的 100 条；问题分诊覆盖 Gateway、认证、调度、多代理、插件、记忆及多渠道。
- **实际部署场景丰富。**Android/Tailscale、Discord、飞书、云工作区、远程接入等反馈，显示其使用已涉及多设备、多入口和持续后台运行。
- **平台能力仍在扩展。**MCP Tasks、持续学习历史聊天、插件安装确认、远程接入 ID v2 等提案，体现出向长期运行、可扩展助手发展的方向。

**与同类的技术路线差异**
- 相比 **Hermes**：两者都面对持续运行和跨端协作挑战；OpenClaw 今日更集中于 **Gateway 恢复、多代理结果交付、认证与权限状态**，Hermes 则更多暴露 **大版本兼容、上下文管理、桌面与本地部署**问题。
- 相比 **NanoClaw**：OpenClaw 的问题与提案覆盖面更广；NanoClaw 今日更集中于 **调度时间、线程归属和投递可靠性**。
- 相比 **CoPaw、ZeroClaw、NullClaw**：OpenClaw 的平台级运维与集成信号更密集；后三者分别突出运行时治理、会话完整性与跨配置授权、子代理沙箱一致性。

**社区规模应谨慎比较。**当前只能确认 OpenClaw 的**单日活动规模领先**，无法判断其累计贡献者或用户规模最大。Hermes v1.1.0 披露的 850+ 贡献者是版本累计数据；OpenClaw v2026.12.19 的 98 名贡献者同样是版本口径，二者不可直接比较。

**主要短板：**广泛的平台覆盖也带来了较多状态交互风险。Gateway 全局阻塞、OAuth 刷新中断回合、升级后计费凭据变化，均说明其下一阶段的竞争力取决于**关键链路的确定性，而非功能数量**。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求与共同问题 |
|---|---|---|
| **任务完成与结果送达一致性** | OpenClaw、NanoClaw、CoPaw、Hermes | 子代理完成但父代理沉默；Teams 原线程删除后消息丢失；提醒标记成功但未进入目标聊天；回合宣布下一步却提前结束 |
| **重启、升级与异常恢复** | OpenClaw、Hermes、NanoBot、CoPaw、LobsterAI | 重连无需人工干预；恢复不重复消息、不丢配置；缺失数据库仍能恢复绑定；超时后保留选择并继续会话 |
| **多代理权限与执行隔离** | OpenClaw、NullClaw、ZeroClaw、CoPaw | 子代理继承沙箱；委派使用目标方权限；权限降级及时作用于运行中任务；插件、Shell 与临时凭据受统一治理 |
| **长期任务与调度正确性** | OpenClaw、Hermes、NanoClaw、CoPaw | 长耗时 MCP 异步结果；跨重试绝对截止时间；升级排空期间保留任务触发；DST 与重复次数准确执行 |
| **记忆、上下文与历史完整性** | OpenClaw、Hermes、CoPaw、ZeroClaw、NanoBot | 删除影响后续召回；压缩不误删请求和工具结果；召回有预算；并发写入不覆盖历史；长会话阅读连续 |
| **模型及工具配置一致性** | NanoBot、LobsterAI、CoPaw、ZeroClaw | 参数适配不同模型；思考等级可配置；会话和子代理选模真正生效；工具 Schema 与 provider 兼容 |
| **资源与成本可控性** | OpenClaw、Hermes、CoPaw、LobsterAI | 避免升级改变付费来源；限制后台 CPU、Git GC 与审批开销；控制召回 token；准确解释积分不足 |

其中，**“后台执行成功”不等于“用户收到且系统记录了结果”**，是多个项目最一致的可靠性缺口。

## 5. 差异化定位分析

以下是依据本期变更推断的侧重点，**不是对项目完整能力的排名**。

| 项目 | 本期功能侧重 | 更契合的用户需求 | 可观察的技术/架构特征 |
|---|---|---|---|
| **OpenClaw** | 多渠道、多代理、远程接入、记忆与自动化 | 需要持续在线、跨入口个人助手的用户及集成者 | Gateway、多代理恢复、插件体系、MCP 与会话状态管理 |
| **Hermes** | 长期任务、桌面/移动体验、本地部署、跨设备 worker | 将助手作为日常个人基础设施的深度用户 | 桌面客户端、网关、上下文压缩、本地推理与远程 worker 提案 |
| **NanoBot** | 模型兼容、WebUI、远程实例与移动端 | 重视聊天界面、多模型使用及移动访问的用户 | Provider 适配、桌面 WebView、Kotlin/Compose Android 草稿 |
| **NanoClaw** | 定时任务、时区、消息线程与插件兼容 | 依赖提醒、周期任务和渠道投递的用户 | Agent Runner、宿主调度、任务级时区、插件 Schema 兼容 |
| **CoPaw** | 可视化工作区、模型编排、记忆与运行时治理 | 需要 Console 操作、细粒度选模及可控自动化的用户 | ACP/harness、ReMe 召回、检查点与渠道管理 |
| **ZeroClaw** | 多入口会话完整性、跨配置委派、工作区文件体验 | 重视并发会话、配置隔离及模块化集成的开发者 | Rust crate 模块化、SQLite 检索、WebSocket/RPC 与策略绑定 |
| **LobsterAI** | 跨端交互、BYOK 思考控制、媒体费用提示 | 重视桌面/移动产品体验与模型配置的用户 | DeepSeek Harness、Named Pipe/Unix Domain Socket 本机 IPC 改造 |
| **NullClaw** | 子代理执行隔离 | 依赖 Shell 沙箱边界的自动化使用者 | `spawn` 执行路径中的沙箱配置传递 |

PicoClaw 等五个无活动项目，缺少本期差异化判断依据；**不能由名称推断其资源占用、架构或目标用户**。

## 6. 社区热度与成熟度

### 活跃度分层

- **第一层：高活动平台型项目——OpenClaw、Hermes。**  
  合计占约 77% 的更新量，覆盖场景广，修复队列密集。OpenClaw 呈现功能扩张下的可靠性补强，Hermes 则处于大版本发布后的兼容与质量收敛阶段。

- **第二层：持续提交、专题推进——ZeroClaw、CoPaw、NanoBot、NanoClaw、LobsterAI。**  
  分别围绕数据完整性、运行时治理、模型/WebUI、调度、跨端与运行时改造推进；其中 NanoClaw 正在 Beta 验证，CoPaw 大 PR 较多，ZeroClaw 高影响修复尚未落地。

- **第三层：低活动量、单点加固——NullClaw。**  
  只有一条更新，但涉及沙箱边界，技术优先级不能以活动量衡量。

- **观察层：本窗口无活动的五个项目。**  
  无法推断其迭代阶段或长期维护状态。

### 热度不等于成熟度

可见 Issue 中，OpenClaw 单条最高 **8 条评论**，Hermes 为 **3 条**，NanoBot、CoPaw 为 **2 条**；互动规模不足以支持“广泛热议”的判断，PR 评论又普遍缺失。

当前更可靠的成熟度观察指标是：

1. 高影响问题是否明确受影响版本和恢复办法；
2. 修复是否具有端到端回归证据；
3. 是否标明首次修复版本；
4. 升级是否保留数据、权限、配置及计费语义。

**这些材料尚不足以给出可信的整体成熟度排名。**

## 7. 值得关注的趋势信号

### ① 竞争焦点正从工具接入转向端到端任务可靠性
多个项目暴露出执行、持久化、通知、用户可见状态不一致的问题。  
**开发参考：**将“执行完成、结果保存、投递确认、失败可重试”分别建模，并用端到端测试验收，而非仅检查工具调用成功。

### ② 权限必须贯穿委派和生命周期变化
沙箱、跨配置策略、权限降级和重启恢复问题表明，入口授权不够。  
**开发参考：**审查子代理、后台 worker、恢复任务是否重新验证当前权限，避免沿用过期或错误主体的策略。

### ③ 记忆系统开始面对数据治理要求
删除语义、误召回、并发覆盖和压缩错误，说明记忆不再只是检索质量问题。  
**开发参考：**明确数据来源、删除传播、并发一致性与召回预算；将记忆管理视为数据基础设施的一部分。

### ④ 升级兼容性扩展到了成本和用户选择
OpenClaw 的凭据费用变化、Hermes 的插件状态丢失、LobsterAI 的费用提示，指向相同诉求：系统变化不能悄悄改变用户预期。  
**开发参考：**迁移测试除配置格式外，还应覆盖计费来源、权限选择、客户端协议和回滚后的历史可读性。

### ⑤ 跨端与本地部署使资源隔离更加重要
移动端重连、NAS/旧 CPU、空闲资源消耗、GPU 争用与文件系统线程池阻塞，都反映部署环境日益多样化。  
**开发参考：**为文件系统、工具调用、后台维护建立独立预算与超时边界，并公开兼容性矩阵。

### ⑥ 开源项目需要加强交付可追踪性
本批材料普遍难以确认“关闭后是否合并、在哪个版本修复”，但这首先是**快照可见性不足**，不宜直接归因于项目治理缺陷。  
**开发参考：**建立 Issue—PR—提交—Release—回归结果关联，降低用户验证修复和选择升级版本的成本。

---

## 决策结论

- **评估广覆盖持续运行助手：**优先深入验证 OpenClaw、Hermes，但应围绕真实部署链路验收，不以活动量代替稳定性。
- **评估特定技术能力：**重点跟踪 NanoClaw 的调度、CoPaw 的运行时治理与选模、ZeroClaw 的会话一致性、LobsterAI 的跨端恢复，以及 NullClaw 的沙箱修复。
- **生产采用的共同门槛：**关键问题必须有**可确认的修复版本、可执行的回归测试和可用的恢复路径**。

**整体判断：生态正在从“能调用工具的聊天助手”，走向“需要兑现持续运行承诺的个人自动化系统”；可靠交付、权限一致性和状态治理将越来越决定项目价值。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-24

项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)

> **统计说明**：本日报依据所提供的过去 24 小时数据生成。PR 数据仅标记 `OPEN/CLOSED`，无法区分“已合并”与“未合并关闭”；以下不将关闭状态视为已交付。部分条目的更新时间显示为 12 月 23 日，仍按给定统计窗口纳入。

## 1. 今日速览

过去 24 小时，NanoBot 共更新 **6 条 Issue、7 条 PR**，其中 5 条 Issue 仍开放、1 条已关闭，PR 则为 1 条开放、6 条关闭，**无新版本发布**。从更新数量及覆盖范围看，项目保持较活跃的维护节奏，重点集中在模型兼容性、WebUI 体验和工程检查，而非大规模功能发布。原生 Android 客户端已出现草稿 PR，但仍依赖前置工作，尚不能视为可用功能。当前健康度信号是“维护响应可见、交付状态仍需核实”：Claude 兼容性问题已有对应修复 PR 并关闭，但 macOS 远程实例无法加载等问题仍待跟进。  
相关入口：[Issues](https://github.com/HKUDS/nanobot/issues) · [PRs](https://github.com/HKUDS/nanobot/pulls) · [Releases](https://github.com/HKUDS/nanobot/releases)

## 2. 项目进展

### 核心修复与工程维护

| 方向 | 今日合并/关闭范围内的重要 PR | 进展及意义 |
|---|---|---|
| 模型兼容性 | [#7557：修复 Claude 5.5/5.6 在 `reasoningEffort: none` 下报错](https://github.com/HKUDS/nanobot/pull/7557) | 针对模型切换后请求失败的问题调整 provider 行为，关联 Issue #7555 已关闭。PR 为 **CLOSED，合并状态未提供**。 |
| 会话历史完整性 | [#7559：修复缓冲回复后无法向上滚动至首条提问](https://github.com/HKUDS/nanobot/pull/7559) | 针对后台运行会话重新打开后，回复存在、原始提问却无法通过滚动访问的情况，改善历史消息浏览。**CLOSED，待核实是否合并**。 |
| 类型检查 | [#7558：修正 JSON Schema 数值类型检查器的类型描述](https://github.com/HKUDS/nanobot/pull/7558) | 针对 `main` 及相关 PR 的严格类型检查失败，属于工程质量与 CI 稳定性维护。**CLOSED，待核实是否合并**。 |
| 协作治理 | [#7561：限制候选维护者并行 PR 数量，退役发布后 TUI 上传流程](https://github.com/HKUDS/nanobot/pull/7561) | 提议候选维护者最多同时开放 10 条 PR，包含草稿，并调整 CI 流程。可能降低审阅负担，但不能据关闭状态确认规则已生效。 |
| 社区文档 | [#7553：微信群二维码改由 preview 提供](https://github.com/HKUDS/nanobot/pull/7553)、[#7552：更新微信群 2 邀请码](https://github.com/HKUDS/nanobot/pull/7552) | 前者旨在减少二维码定期过期带来的主分支维护成本，后者更新邀请入口；两项均为 **CLOSED**。 |

**整体判断**：本轮进展更接近“小步稳定性收敛与维护流程优化”。修复提案覆盖真实使用阻断和 CI 问题，但在缺少合并标记、提交记录及版本发布的情况下，不能量化为已上线的功能增量。

## 3. 社区热点

- **评论最多：移动端 WebUI 的 More 按钮高亮偏移**  
  [Issue #7556](https://github.com/HKUDS/nanobot/issues/7556) 有 **2 条评论**，是所给数据中评论最多的 Issue。点击后高亮偏心且持续显示，反映移动触控状态与视觉反馈仍需打磨；`good first issue` 标签也使其适合作为新人贡献入口。

- **兼容性关注：只更换模型名称，原有配置即失效**  
  [Issue #7555](https://github.com/HKUDS/nanobot/issues/7555) 有 **1 条评论**，已关闭，并有对应 [PR #7557](https://github.com/HKUDS/nanobot/pull/7557)。其核心诉求是配置在不同模型间具有可预期的兼容性，避免模型升级破坏原本可用的预设。

- **功能观察点：原生 Android 客户端**  
  [PR #7562](https://github.com/HKUDS/nanobot/pull/7562) 引入 Kotlin 与 Jetpack Compose 客户端，但明确标记为 **WIP / Draft**。这是功能方向信号，而非已被评论或点赞验证的社区热点。

**热度边界**：所有所列条目点赞均为 0；PR 评论数缺失，不能按 0 处理，也无法据此给 PR 做讨论热度排名。

## 4. Bug 与稳定性

以下按**用户影响评估**排序，并非项目官方严重性分级。除特别注明外，未在所给数据中发现对应 fix PR。

| 影响级别 | 问题与影响 | 状态 / 修复进展 |
|---|---|---|
| **高：请求完全失败** | [#7555：Claude 特定模型配合 `reasoningEffort: "none"` 返回 400](https://github.com/HKUDS/nanobot/issues/7555)。报告涉及 Opus 5.5/5.6、Sonnet 5.5/5.6，属于受影响配置下的请求阻断。 | Issue **已关闭**；有 [fix PR #7557](https://github.com/HKUDS/nanobot/pull/7557)，PR 已关闭，是否合并未知。 |
| **高：核心入口不可用** | [#7560：macOS 桌面端无法加载远程实例界面](https://github.com/HKUDS/nanobot/issues/7560)。后端连接正常，但界面持续加载并在约 60 秒后报错；报告指向 WKWebView 导航策略阻止 iframe。 | **OPEN**；未见对应 fix PR。建议优先验证与处理。 |
| **中：历史消息访问受阻** | [#7559：后台回复缓冲后无法滚动回首条提问](https://github.com/HKUDS/nanobot/pull/7559)。摘要显示提问仍可通过导航器访问，因此不能认定为消息丢失。 | 已有修复 PR，**CLOSED**；未提供对应 Issue 或合并信息。 |
| **中：工程检查失败** | [#7558：严格类型检查失败](https://github.com/HKUDS/nanobot/pull/7558)。影响主分支及相关 PR 的检查流程，不能据此认定运行时功能异常。 | 已有修复 PR，**CLOSED**；合并状态未知。 |
| **低：连接状态显示错误** | [#7563：浅色模式已连接时，状态点仍呈灰色](https://github.com/HKUDS/nanobot/issues/7563)。悬停文本正常，可能使用户误判连接状态。 | **OPEN**；报告已指出样式合并覆盖颜色的原因，未见 fix PR。 |
| **低：焦点提示范围异常** | [#7564：Ctrl+K 跳转后焦点边框横跨窗口](https://github.com/HKUDS/nanobot/issues/7564)。宽屏下难以辨认实际聚焦的消息。 | **OPEN**；未见 fix PR。 |
| **低：移动端视觉反馈异常** | [#7556：More 按钮高亮偏移且菜单打开时持续显示](https://github.com/HKUDS/nanobot/issues/7556)。主要影响触控反馈与界面观感。 | **OPEN**；未见 fix PR，标记为 `good first issue`。 |

## 5. 功能请求与路线图信号

### Ateve 搜索服务接入：明确需求，尚缺实现信号

[Issue #7554](https://github.com/HKUDS/nanobot/issues/7554) 请求在 `web_search` provider 选择器中加入支持密钥配置的 Ateve 选项。现有 Ateve 用户需要通过 MCP 再暴露一个搜索工具，可能使智能体提示中出现两个相互竞争的搜索入口。

**判断**：诉求是统一搜索配置、减少工具冗余。目前未见配套 PR、维护者承诺或版本里程碑，不能判断会进入下一版本。

### 原生 Android：已有代码入口，但仍处早期

[PR #7562](https://github.com/HKUDS/nanobot/pull/7562) 在 `android/` 下新增原生客户端工作，并依赖 [#7463：移动端局域网配对](https://github.com/HKUDS/nanobot/pull/7463)。

**判断**：相比纯需求，已有草稿实现是更强的路线图信号；但其 WIP 状态及前置依赖意味着交付时间仍不确定，不宜据此承诺下一版本支持 Android。

## 6. 用户反馈摘要

> 未提供评论正文，以下从 Issue 描述提炼用户痛点，不推断评论中的满意度或维护者态度。

- **模型升级应尽量保持原有配置可用**：用户仅更换模型名便遭遇全部请求失败，说明跨模型配置兼容性会直接影响升级体验。[#7555](https://github.com/HKUDS/nanobot/issues/7555)
- **“连接成功”不等于“能够使用”**：远程实例后端健康，但桌面视图无法加载，提示连接探测与界面可用性需要分别验证。[#7560](https://github.com/HKUDS/nanobot/issues/7560)
- **状态和焦点提示需要可信**：连接点颜色与实际状态不符、搜索跳转后的焦点框过宽，都会降低用户对界面反馈的信任。[#7563](https://github.com/HKUDS/nanobot/issues/7563) · [#7564](https://github.com/HKUDS/nanobot/issues/7564)
- **已有服务账号希望直接复用**：Ateve 请求体现了用户对统一 provider 配置的需求，而非额外维护一套 MCP 搜索入口。[#7554](https://github.com/HKUDS/nanobot/issues/7554)

当前材料没有明确的正向评价或满意度数据，不宜推断社区总体满意或不满意。

## 7. 待处理积压与维护提醒

**无法确认长期积压**：所列条目均创建于 12 月 23—24 日，缺少历史列表、维护者回复记录及审阅时间，不能认定存在“长期未响应”。建议将以下事项列入近期跟踪队列：

1. **优先分诊 macOS 远程实例加载失败**：影响核心使用入口，当前仍开放且未见修复 PR。[#7560](https://github.com/HKUDS/nanobot/issues/7560)
2. **核实关键修复是否真正落地**：确认 Claude 兼容性、历史滚动及类型检查 PR 是已合并还是直接关闭，并明确用户应使用的提交或版本。[#7557](https://github.com/HKUDS/nanobot/pull/7557) · [#7559](https://github.com/HKUDS/nanobot/pull/7559) · [#7558](https://github.com/HKUDS/nanobot/pull/7558)
3. **跟踪 Android 前置依赖和验收范围**：明确配对能力、客户端最小可用范围及草稿转正式审阅的条件。[#7562](https://github.com/HKUDS/nanobot/pull/7562) · [#7463](https://github.com/HKUDS/nanobot/pull/7463)
4. **及时回应搜索 provider 扩展需求**：确认是否接受 Ateve 集成及配置方式，减少外部贡献的不确定性。[#7554](https://github.com/HKUDS/nanobot/issues/7554)

**结论**：NanoBot 本轮维护活动较活跃，稳定性修复和移动端探索并行推进。下一步最值得关注的是核心故障修复的实际合并与发布状态，以及 macOS 远程实例问题能否得到及时分诊。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-24｜项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **统计口径**：基于提供的过去 24 小时数据，共 50 条 Issue 更新、50 条 PR 更新及 2 个版本发布记录。详情仅覆盖其中 30 条 Issue、20 条 PR；未提供完整评论、合并记录和发布说明，因此下文严格区分“用户报告”“待合并修复”与“已交付能力”。

## 1. 今日速览

Hermes Agent 处于 **v1.1.0 大版本发布后的密集反馈与修复阶段**，过去 24 小时有 100 条 Issue/PR 更新，开发与社区参与活跃。[版本记录](https://github.com/NousResearch/hermes-agent/releases)

本次更新样本中，40/50 条 Issue 仍开放或活跃，47/50 条 PR 待合并，说明修复与功能供给充足，但评审、验证和交付仍存在压力；这些比例不代表整个仓库的积压率。[Issues](https://github.com/NousResearch/hermes-agent/issues) · [PRs](https://github.com/NousResearch/hermes-agent/pulls)

当前主要风险集中在 **升级兼容性、配置完整性、长任务与上下文管理、多端连接可靠性**，其中移动端认证兼容问题已有待合并修复，值得升级用户重点关注。[PR #175538](https://github.com/NousResearch/hermes-agent/pull/175538)

社区需求则继续向“长期运行的个人助手”演进：用户希望助手记住未完成事项、减少无人阅读的定时通知，并能跨设备委派任务。[Issue #175517](https://github.com/NousResearch/hermes-agent/issues/175517) · [Issue #175516](https://github.com/NousResearch/hermes-agent/issues/175516) · [PR #175543](https://github.com/NousResearch/hermes-agent/pull/175543)

## 2. 版本发布

### v1.1.0 — The Marquee Release
**发布日期：2026-12-23｜[发布页](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)**

发布摘要给出的 **自 v1.0.0 以来累计变化**：

| 指标 | 规模 |
|---|---:|
| 提交 | 约 9,880 次 |
| 合并 PR | 约 2,250 个 |
| 文件变更 | 约 12,850 个 |
| 代码增删 | 约新增 993,000 行、删除 435,000 行 |
| 关闭 Issue | 约 810 个 |
| 贡献者 | 850+ |

这是一次大规模版本迭代，但上述数据**不是当日贡献量，也不能单独证明稳定性提升**。所提供发布说明被截断，无法据此完整列出新功能、正式破坏性变更或官方迁移步骤。

**升级注意事项：**
- **移动端兼容性需优先验证**：PR #175538 报告，当前 `main` / v1.1.0 的认证响应新增 `login_id` 后，已发布移动客户端可能拒绝解析；修复仍为 OPEN，不能视为已经随版本交付。[PR #175538](https://github.com/NousResearch/hermes-agent/pull/175538)
- **升级前备份配置与本地修改**：已有删除单个 MCP 连接器导致其他定义丢失、桌面启动流程覆盖本地补丁的报告；两者尚不能认定均由 v1.1.0 引入，但会影响升级与恢复操作。[Issue #175412](https://github.com/NousResearch/hermes-agent/issues/175412) · [Issue #175522](https://github.com/NousResearch/hermes-agent/issues/175522)
- **Windows Store 用户检查更新流程**：后台 ticket helper 被报告会阻塞从 v1.0.8 更新，对应修复尚待合并。[PR #175523](https://github.com/NousResearch/hermes-agent/pull/175523)

### Canary 构建
**`canary.20261223T203905Z-v1.1.0`｜发布日期：2026-12-23｜[发布页](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261223T203905Z-v1.1.0)**

摘要确认存在 `v1.1.0+canary.20261223T203905Z` 构建及桌面端下载表，但未提供相对稳定版的提交差异。**不能据此认定其包含下文 12 月 24 日提交的修复。**

## 3. 项目进展

### 已关闭项目：交付证据有限

概览记录 3 条 PR 已合并或关闭，但展示明细中仅能识别以下一条 CLOSED PR：

| 条目 | 推进方向 | 状态判断 |
|---|---|---|
| [PR #175539](https://github.com/NousResearch/hermes-agent/pull/175539) | 拟将 `model.ollama_num_ctx` 覆盖限制在本地 Ollama 服务，避免影响远程服务 | **已关闭，未提供 merged 信息**，不能认定已进入主线 |

此外，更新超时、定时任务完整提示词读取、语音确认语可配置等 Issue 已关闭，但没有关闭原因或关联交付记录，**关闭不等于功能实现或问题修复**。[#175525](https://github.com/NousResearch/hermes-agent/issues/175525) · [#175414](https://github.com/NousResearch/hermes-agent/issues/175414) · [#175494](https://github.com/NousResearch/hermes-agent/issues/175494)

### 待合并进展：可靠性加固最值得关注

| PR | 预期推进 |
|---|---|
| [#175536](https://github.com/NousResearch/hermes-agent/pull/175536) | 为 MCP 工具列表刷新增加等待边界，避免服务器沉默后阻塞后续调用 |
| [#175533](https://github.com/NousResearch/hermes-agent/pull/175533) | 将运行预算落实为跨重试、恢复和流式请求的绝对截止时间 |
| [#175530](https://github.com/NousResearch/hermes-agent/pull/175530) | 更新期间网关排空时保留定时任务触发，避免未执行就被计为失败 |
| [#175519](https://github.com/NousResearch/hermes-agent/pull/175519) | 在备份恢复中保留已保存的工具输出；作者报告 151 项定向测试及 4 项质量检查通过 |
| [#175520](https://github.com/NousResearch/hermes-agent/pull/175520) | 将智能审批 guardian 限定为本地、单次有界尝试，约束命令数据与费用边界 |

**进展判断：** 今日可见增量主要是“修复方案与测试进入评审”，而不是已确认的大批功能落地。若这些 PR 合并并发布，将改善无人值守任务的可恢复性、资源边界和运行确定性。

## 4. 社区热点

当前展示的 Issue 最高仅 **3 条评论**，其余热点多为 1–2 条；所有展示项 👍 均为 0。PR 评论数字段为 `undefined`，因此不能进行可信的 PR 热度排名。

| 热点 | 互动 | 背后诉求 |
|---|---:|---|
| [#175476：旧 x86_64 CPU 构建时 SIGILL](https://github.com/NousResearch/hermes-agent/issues/175476) | 3 评论 | Linux 桌面依赖链应明确 CPU 指令集要求，避免隐性抬高硬件门槛 |
| [#175441：恢复会话重复持久化用户消息](https://github.com/NousResearch/hermes-agent/issues/175441) | 2 评论 | 网关重启后应保证消息幂等与任务连续性 |
| [#175396：插件更新后丢失启用状态](https://github.com/NousResearch/hermes-agent/issues/175396) | 2 评论 | 更新应保留用户明确的权限与启用选择 |
| [#175387：Bot Chat 循环保护误计数](https://github.com/NousResearch/hermes-agent/issues/175387) | 2 评论 | 多智能体唤醒与消息投递需要准确归因，避免保护机制干扰正常协作 |

**解读：** 当前并非集中爆发的高互动争议，而是多个部署环境暴露出的可靠性问题。维护优先级应结合影响面与数据风险，不能只看评论数。

## 5. Bug 与稳定性

以下按**潜在用户影响**排序，不替代仓库原有 P2/P3 标签。“未见 fix PR”仅指提供的明细中未出现。

| 优先关注度 | 问题与影响 | 修复状态 |
|---|---|---|
| 高 | [#175412](https://github.com/NousResearch/hermes-agent/issues/175412)：从过期状态删除单个 MCP 连接器，可能清空无关定义并导致连接断开；用户依赖备份恢复 | 未见对应 fix PR |
| 高 | [#175511](https://github.com/NousResearch/hermes-agent/issues/175511)：工具输出引用摘要时被误识别为正式压缩摘要，可能替换用户请求并丢弃工具结果 | 未见对应 fix PR |
| 高 | [#175541](https://github.com/NousResearch/hermes-agent/issues/175541)：无效 YAML 阻断启动及更新，影响自助恢复路径 | 未见对应 fix PR |
| 高 | [移动端认证兼容问题](https://github.com/NousResearch/hermes-agent/pull/175538)：新增响应字段可能破坏已发布客户端的登录后续流程 | **fix PR #175538 OPEN** |
| 高 | [#175467](https://github.com/NousResearch/hermes-agent/issues/175467)：Matrix 密钥轮换后密钥共享失败，接收方无法解密机器人消息 | 未见对应 fix PR；[#175534](https://github.com/NousResearch/hermes-agent/pull/175534) 处理的是回复上下文，非此问题 |
| 高 | [#175354](https://github.com/NousResearch/hermes-agent/issues/175354)：长会话压缩失效后仍超上下文，最终 HTTP 400，影响 cron/看板工作流 | 未见直接对应 fix PR |
| 中高 | [#175540](https://github.com/NousResearch/hermes-agent/issues/175540)：Agent 宣布下一步后以纯文本结束回合，需要用户再次催促 | 未见对应 fix PR |
| 中高 | [#175441](https://github.com/NousResearch/hermes-agent/issues/175441)：会话恢复重复写入同一 `message_uid` 并再次回答 | 未见对应 fix PR |
| 中高 | [#175476](https://github.com/NousResearch/hermes-agent/issues/175476)、[#175392](https://github.com/NousResearch/hermes-agent/issues/175392)：分别影响无 AVX2 的旧 CPU 构建与 UGREEN NAS 容器首次启动 | 未见对应 fix PR |
| 中 | [#175524](https://github.com/NousResearch/hermes-agent/issues/175524)：空闲 hosted rooms 仍持续消耗约一个 CPU 核，开销随历史增长 | 未见对应 fix PR |
| 中 | [#175373](https://github.com/NousResearch/hermes-agent/issues/175373)、[#175521](https://github.com/NousResearch/hermes-agent/issues/175521)：语音重复朗读、蜂鸣伪影及修复未交付反馈 | 未见可确认已交付的修复 |
| 中 | [#175506](https://github.com/NousResearch/hermes-agent/issues/175506)：Android 视频上传后主模型未收到帧与音频 | 未见对应 fix PR |

**稳定性结论：** 问题覆盖配置、会话、调度、客户端和部署环境，但部分报告明确来自 v1.0.8，不能将它们全部归因于 v1.1.0 回归。当前最需优先处理的是配置误删、上下文语义错误与升级后跨端兼容性。

## 6. 功能请求与路线图信号

| 方向 | 用户需求与开发信号 | 下一版本判断 |
|---|---|---|
| 跨设备协作 | [PR #175543](https://github.com/NousResearch/hermes-agent/pull/175543) 增加远程 worker 放置、WebSocket 与脱敏扩展接口 | 已有实现提案，但只是基础设施，不能等同于完整分布式功能已可用 |
| 未完成事项与通知节制 | [#175517](https://github.com/NousResearch/hermes-agent/issues/175517) 希望日报提醒未完成对话；[#175516](https://github.com/NousResearch/hermes-agent/issues/175516) 希望无人阅读的周期任务逐渐静默 | 产品信号明确，未见直接实现 PR |
| 定时任务上下文延续 | [PR #175532](https://github.com/NousResearch/hermes-agent/pull/175532) 提交 cron-recall 社区插件目录项 | 有近期落地机会，但属于插件生态，非核心能力承诺 |
| 本地推理资源友好 | [PR #175542](https://github.com/NousResearch/hermes-agent/pull/175542) 提供 Reduce Effects 开关，减少桌面动画与本地推理争抢 GPU | 已有具体 PR，交付路径较清晰 |
| 语音可控性 | [#175492](https://github.com/NousResearch/hermes-agent/issues/175492) 要求配置语音回复长度；[#175494](https://github.com/NousResearch/hermes-agent/issues/175494) 要求配置或关闭确认语 | 后者已关闭但实现不明，暂不能判断已排期 |
| 模型接入与运维 | [#175510](https://github.com/NousResearch/hermes-agent/issues/175510) 请求显式列出 Google AI Studio；[PR #175531](https://github.com/NousResearch/hermes-agent/pull/175531) 提交模型故障管理插件目录项 | 易用性与多模型运维需求持续增强 |

## 7. 用户反馈摘要

**说明：未提供评论正文，以下仅从 Issue 描述提炼，不虚构评论观点或满意度。**

- **“我没有操作，助手却重复行动。”** 空闲后重复朗读、后台完成通知打断技能复盘，说明主动助手需要更清晰地区分用户输入、内部事件和静默维护任务。[#175373](https://github.com/NousResearch/hermes-agent/issues/175373) · [#175527](https://github.com/NousResearch/hermes-agent/issues/175527)
- **“升级不应抹掉我的选择与修补。”** 插件启用状态丢失、本地桌面补丁被覆盖，反映深度用户对状态持久性、变更告知与回滚能力的要求。[#175396](https://github.com/NousResearch/hermes-agent/issues/175396) · [#175522](https://github.com/NousResearch/hermes-agent/issues/175522)
- **“长期任务不能只说下一步，却不执行。”** 回合提前结束、长会话溢出等问题直接削弱无人值守运行的可信度。[#175540](https://github.com/NousResearch/hermes-agent/issues/175540) · [#175354](https://github.com/NousResearch/hermes-agent/issues/175354)
- **实际使用已经扩展到多机、NAS 和移动端。** 跨机器同步设置与密钥、NAS 部署和手机视频输入等反馈，显示用户将 Hermes 作为持续运行的个人基础设施，而非单一聊天工具。[#175489](https://github.com/NousResearch/hermes-agent/issues/175489) · [#175392](https://github.com/NousResearch/hermes-agent/issues/175392) · [#175506](https://github.com/NousResearch/hermes-agent/issues/175506)

当前材料以缺陷与需求为主，**不足以判断总体满意度或用户留存趋势**。

## 8. 待处理积压

**无法确认“长期未响应”条目。** 展示记录均在 12 月 23–24 日创建，且缺少维护者回复、指派及历史时间线。以下是建议优先分诊的候选，而不是已证实的长期积压：

| 建议动作 | 关注条目 |
|---|---|
| 优先确认复现、影响范围与恢复方案 | 配置误删 [#175412](https://github.com/NousResearch/hermes-agent/issues/175412)、摘要误识别 [#175511](https://github.com/NousResearch/hermes-agent/issues/175511) |
| 优先安排跨版本兼容测试与发布说明 | 移动认证 [PR #175538](https://github.com/NousResearch/hermes-agent/pull/175538)、Windows Store 更新 [PR #175523](https://github.com/NousResearch/hermes-agent/pull/175523) |
| 为无人值守场景建立回归测试组 | 重复消息 [#175441](https://github.com/NousResearch/hermes-agent/issues/175441)、技能复盘被中断 [#175527](https://github.com/NousResearch/hermes-agent/issues/175527)、回合停滞 [#175540](https://github.com/NousResearch/hermes-agent/issues/175540) |
| 补齐关闭原因、关联 PR 和首次修复版本 | 更新超时 [#175525](https://github.com/NousResearch/hermes-agent/issues/175525)、完整 cron 提示词读取 [#175414](https://github.com/NousResearch/hermes-agent/issues/175414)、语音确认语 [#175494](https://github.com/NousResearch/hermes-agent/issues/175494) |

### 综合判断

**项目活跃度高，稳定性交付仍需观察。** v1.1.0 展示出可观的累计开发规模，今日待合并 PR 也体现出对运行边界与恢复能力的持续加固。下一阶段最重要的健康度信号，是高影响问题能否形成“确认复现 → 修复合并 → 明确发布版本 → 用户验证”的闭环，而不仅是新增 PR 或关闭 Issue 的数量。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-24｜统计范围：所提供的过去 24 小时更新数据**

> **数据口径说明**：本日报仅依据所给摘要，未核验 GitHub 实时状态。项目地址标为 `qwibitai/nanoclaw`，但 Issue/PR 数据指向 `nanocoai/nanoclaw`；下文条目链接沿用后者，版本链接沿用前者。PR 评论数为 `undefined`，不视为零；`CLOSED` 不等于已合并。所列活动时间均为 12 月 23 日，日报日期按要求标注。

## 1. 今日速览

过去 24 小时，NanoClaw 有 **2 条 Issue 更新、8 条 PR 更新和 1 个新版本发布**，从条目数量与覆盖范围看，开发活动较活跃。项目发布了 **2026.12.0 首个 Beta**，同时继续维护 2026.11.0 稳定版的加固镜像，体现出新版本验证与稳定版维护并行的节奏。工作重点集中在定时任务可靠性、时区处理、线程归属，以及插件和宿主环境兼容性。需要注意的是，8 条 PR 中有 7 条仍开放，另 1 条仅标为关闭，**当前数据不足以确认任何 PR 已合并落地**。  
相关：[Beta 发布](https://github.com/qwibitai/nanoclaw/releases/tag/v2026.12.0-beta.1) · [时区支持 #4740](https://github.com/nanocoai/nanoclaw/pull/4740) · [稳定版镜像更新 #4743](https://github.com/nanocoai/nanoclaw/pull/4743)

## 2. 版本发布

### v2026.12.0-beta.1：进入首轮 Beta 验证
[发布页面](https://github.com/qwibitai/nanoclaw/releases/tag/v2026.12.0-beta.1)

| 项目 | 已知信息 |
|---|---|
| 发布定位 | 2026.12.0 的首个 Beta，官方提示属于早期测试构建，可能存在问题 |
| Beta 渠道 | 安装 Beta 渠道的用户会获得该版本 |
| Stable 渠道 | 继续停留在 **2026.11.0** |
| 切换方式 | 通过 `/update-nanoclaw` 请求切换渠道，底层执行 `set-channel --channel beta` |
| 完整更新内容 | 发布说明在 “Since 2026.11.0” 后被截断，无法完整归纳 |
| 破坏性变更 | 现有摘要未披露，**不能据此判断不存在** |

**升级与迁移提醒：**
- 对可靠性要求较高的部署，建议继续使用 Stable，待完整发布说明和验证结果明确后再评估升级。
- Beta 用户应重点验证定时任务与 Teams 消息投递；本期已有一项明确报告于该 Beta 的消息丢失问题。
- 本期开放 PR 不能直接视为已包含在 Beta 中，尤其是时区、插件兼容性等功能。

相关：[Beta 版本 Teams 投递问题 #4742](https://github.com/nanocoai/nanoclaw/issues/4742)

## 3. 项目进展

### 唯一已关闭 PR：不可解析的周期任务改为暂停
[PR #4738](https://github.com/nanocoai/nanoclaw/pull/4738)｜作者：glifocat｜**CLOSED，是否合并未知**

该 PR 提出：当周期任务的 cron 无法再被解析时，暂停任务并提供修复提示，替代此前“任务静默停止、宿主每分钟重复记录相同错误”的行为。

- **推进方向**：改善调度异常的可观测性与可恢复性，减少日志噪声。
- **实际落地程度**：当前仅能确认 PR 已关闭，无法确认代码已进入主分支或发布版本。

### 其余进展仍处于待合并阶段

- **定时任务修复与增强**：覆盖 DST 时间解析、任务线程继承、会话与任务级时区配置。  
  [#4737](https://github.com/nanocoai/nanoclaw/pull/4737) · [#4744](https://github.com/nanocoai/nanoclaw/pull/4744) · [#4740](https://github.com/nanocoai/nanoclaw/pull/4740)
- **生态与部署兼容性**：推进 Agent Plugins 1.1.0 支持及 openSUSE/SLES CA 证书路径适配。  
  [#4745](https://github.com/nanocoai/nanoclaw/pull/4745) · [#4741](https://github.com/nanocoai/nanoclaw/pull/4741)
- **稳定版镜像维护**：两个机器人 PR 提交了不同时间戳的加固镜像更新，仍需确认最终采用项。  
  [#4739](https://github.com/nanocoai/nanoclaw/pull/4739) · [#4743](https://github.com/nanocoai/nanoclaw/pull/4743)

**进展判断：** 本期形成了较集中的修复与功能候选，但“提交活跃”尚不能等同于“交付完成”。

## 4. 社区热点

**无法按讨论热度可靠排序**：两条 Issue 均为 0 评论、0 👍；所有 PR 的评论数缺失，👍 均为 0。以下是按相关变更集中度识别的重点主题，而非互动量排行榜。

| 重点主题 | 相关条目 | 背后诉求 |
|---|---|---|
| 定时任务时间准确性 | [Issue #4736](https://github.com/nanocoai/nanoclaw/issues/4736)、[PR #4737](https://github.com/nanocoai/nanoclaw/pull/4737)、[PR #4740](https://github.com/nanocoai/nanoclaw/pull/4740) | 提醒必须按用户所在时区和指定本地时间执行，不能受 DST 或全局时区设置干扰 |
| 任务执行后的消息可达性 | [Issue #4742](https://github.com/nanocoai/nanoclaw/issues/4742)、[PR #4744](https://github.com/nanocoai/nanoclaw/pull/4744) | Agent 不仅要执行任务，还要把结果可靠地投递到正确上下文 |
| 插件标准兼容 | [PR #4745](https://github.com/nanocoai/nanoclaw/pull/4745) | 用户希望直接安装新版标准插件，避免因 schema 限制被拒绝 |

## 5. Bug 与稳定性

以下为基于摘要的**相对风险排序**，并非项目官方严重性评级；本期未提供进程崩溃报告。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | **Teams 定时消息丢失**：当原线程被删除时，含文本与文件的定时消息可能丢失。明确报告于 `v2026.12.0-beta.1`。 [Issue #4742](https://github.com/nanocoai/nanoclaw/issues/4742) | 未见对应 fix PR；仍为 OPEN、`triage/unresolved` |
| **中高** | **一次性任务时间偏移**：本地 `--process-after` 在 DST 切换附近可能偏移一小时，或重复计算毫秒。报告影响 `main` 上指定提交。 [Issue #4736](https://github.com/nanocoai/nanoclaw/issues/4736) | 已有 [fix PR #4737](https://github.com/nanocoai/nanoclaw/pull/4737)，待合并 |
| **中** | **任务丢失线程归属**：在审批结果等 host note 之后创建任务，可能未能继承原线程。 [PR #4744](https://github.com/nanocoai/nanoclaw/pull/4744) | 修复 PR 待合并；数据未提供独立 Issue |
| **中** | **周期任务异常处理不足**：cron 无法解析时，任务静默停止并反复产生日志。 [PR #4738](https://github.com/nanocoai/nanoclaw/pull/4738) | PR 已关闭，是否合并待核验 |
| **中，特定环境** | **openSUSE/SLES 证书路径缺失**：可能导致非 Node 客户端无法通过 TLS 访问 OneCLI 网关。 [PR #4741](https://github.com/nanocoai/nanoclaw/pull/4741) | 修复 PR 待合并 |

**稳定性判断：** 风险主要集中在“按时执行—保留上下文—送达结果”这一任务链路，回归测试应覆盖跨 DST、原线程删除及 host note 后创建任务等边界场景。

## 6. 功能请求与路线图信号

### 较明确的候选：Agent Plugins 1.1.0 兼容
[PR #4745](https://github.com/nanocoai/nanoclaw/pull/4745)｜OPEN｜`core-team`

拟在保留 1.0.0 支持的同时接受 1.1.0 插件与模板，解决现有读取器拒绝新版 `$schema` 的问题，包括官方示例的兼容性。

**判断：** 目标明确、具备核心团队标签，是值得关注的近期兼容性候选；尚无合并或版本归属证据。

### 影响面较广的候选：会话与任务级时区
[PR #4740](https://github.com/nanocoai/nanoclaw/pull/4740)｜OPEN｜`core-team`

拟引入可插拔的会话级时区解析钩子、Agent Runner 动态时钟更新，以及任务级 `--timezone`，减少多时区用户共享安装或群组时区带来的偏差。

**判断：** 显示项目正加强多时区使用场景，但涉及配置、运行器、CLI 与调度等多个模块，集成验证范围较大。不能将其视为已承诺进入下一版本。

## 7. 用户反馈摘要

**本期没有可供提炼的 Issue 评论**。以下仅来自问题正文摘要，不代表社区普遍意见：

- **需要可依赖的提醒时间**：一次性提醒即使遇到 DST 切换，也应保持用户指定的本地时间；毫秒解析错误进一步削弱调度可信度。  
  [Issue #4736](https://github.com/nanocoai/nanoclaw/issues/4736)
- **需要在上下文失效时仍能收到结果**：Teams 原线程删除后，定时任务不应导致文本和附件无声丢失，体现出对投递回退或明确失败提示的需求。  
  [Issue #4742](https://github.com/nanocoai/nanoclaw/issues/4742)

**满意度结论：** 当前没有正向评价或足够互动数据，无法判断总体满意度，也不宜将这两份报告外推为大面积故障。

## 8. 待处理积压

**无法确认长期积压**：本期列出的 Issue/PR 均创建于 2026-12-23，不能归类为长期未响应。建议维护者优先跟进以下待办：

| 优先级 | 待处理项 | 建议关注点 |
|---|---|---|
| 高 | [Issue #4742](https://github.com/nanocoai/nanoclaw/issues/4742) | 完成 Beta 消息丢失问题的分诊，明确线程删除后的投递行为 |
| 高 | [Issue #4736](https://github.com/nanocoai/nanoclaw/issues/4736) / [PR #4737](https://github.com/nanocoai/nanoclaw/pull/4737) | 审查 DST、显式偏移与小数秒的回归覆盖 |
| 中 | [PR #4740](https://github.com/nanocoai/nanoclaw/pull/4740) | 核查与现有调度时间解析逻辑的交互及兼容性 |
| 中 | [PR #4738](https://github.com/nanocoai/nanoclaw/pull/4738) | 核验关闭原因，避免误将未合并修复计入发布进展 |
| 常规 | [PR #4739](https://github.com/nanocoai/nanoclaw/pull/4739) / [PR #4743](https://github.com/nanocoai/nanoclaw/pull/4743) | 确认两个镜像更新是否存在替代关系，并清理过期项 |

---

**总体结论：** NanoClaw 本期呈现“**Beta 已发布、修复候选集中、交付状态待确认**”的特征。积极信号是定时任务边界问题已有多项针对性改进，且稳定版维护仍在继续；主要风险则是 Beta 中已报告消息丢失，以及多项关键修复尚未确认合并。下一观察重点应是 **#4742 的分诊进展、#4737 的合并情况，以及完整 Beta 发布说明的补充**。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报
**日期：2026-12-24**  
**项目：[nullclaw/nullclaw](https://github.com/nullclaw/nullclaw)**

## 1. 今日速览

过去 24 小时，NullClaw 数据集中有 **1 条 PR 更新、0 条 Issue 更新、0 个新版本发布**，整体活跃度较低。唯一动态是待合并的 [PR #1107](https://github.com/nullclaw/nullclaw/pull/1107)，旨在修复子智能体执行 Shell 命令时未应用已配置沙箱的问题。当天没有 PR 合并或关闭记录，因此该修复尚不能视为已进入主分支或正式版本。项目当前呈现以安全与稳定性修复为主的维护信号，但仅凭单日数据不足以判断长期健康度。

## 2. 项目进展

### 子智能体沙箱配置传递修复进入待审阶段
[PR #1107 — fix(subagent): run subagent shell commands in the configured sandbox](https://github.com/nullclaw/nullclaw/pull/1107)  
**作者：** RamiNoodle733 ｜ **状态：** Open ｜ **创建/更新：** 2026-12-23

- **问题定位：** 通过 `spawn` 创建的子智能体执行 Shell 命令时，`subagentTools` 构建 `ShellTool` 未传入 `sandbox_backend`，导致配置的沙箱未被应用。
- **拟议修复：** 将 `security.sandbox.backend` 与沙箱启用标志，从 `SubagentManager` 经 `TaskRunRequest` 传递至 `subagentTools`，用于配置子智能体的 Shell 工具。
- **推进价值：** 补齐子智能体执行路径中的安全配置传递，使实际执行行为与用户设置保持一致。
- **落地程度：** 今日无已合并或关闭的重要 PR；当前进展是提交了修复方案，仍待审查与合并，所给摘要未提供测试结果。

## 3. 社区热点

### 唯一可观察话题：子智能体是否遵守沙箱配置
[PR #1107](https://github.com/nullclaw/nullclaw/pull/1107) 是本期唯一更新条目，关注点是多智能体任务委派中的执行隔离一致性。

- **互动数据：** 👍 为 **0**；评论字段为 `undefined`，应视为数据缺失，不能解读为零评论。
- **背后诉求：** 用户配置沙箱后，应能预期该约束同样覆盖被派生的子智能体，而不只覆盖部分执行路径。
- **热度判断：** 该事项技术重要性较高，但没有足够互动数据将其认定为社区热议话题。

## 4. Bug 与稳定性

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高优先级关注：涉及安全边界，实际严重程度待确认** | `spawn` 子智能体执行 Shell 命令时，未应用配置的沙箱后端。对依赖沙箱隔离执行环境的部署，可能造成预期约束与实际行为不一致。 | 已有 [fix PR #1107](https://github.com/nullclaw/nullclaw/pull/1107)，尚未合并。 |

**证据边界：** 当前材料没有说明受影响版本范围、默认配置下是否触发、是否存在其他隔离措施，也没有披露实际利用或损害。不能据此断言所有子智能体命令均完全不受限制。当天也没有新增 Issue 形式的崩溃或回归报告。

## 5. 功能请求与路线图信号

- **未观察到新增功能请求。** 本期唯一 PR 属于现有沙箱行为的纠正，而非新增能力。[相关 PR #1107](https://github.com/nullclaw/nullclaw/pull/1107)
- **短期信号偏向安全加固。** 若该修复通过审查并合并，它可能成为后续版本的稳定性更新内容；目前没有发布计划或里程碑信息，无法确认是否进入下一版本。[相关 PR #1107](https://github.com/nullclaw/nullclaw/pull/1107)

## 6. 用户反馈摘要

本期没有可分析的 Issue 评论，PR 评论数据也缺失，**无法提炼有直接证据支持的用户满意度或真实反馈趋势**。

从 [PR #1107](https://github.com/nullclaw/nullclaw/pull/1107) 描述中只能识别出一个使用场景：通过 `spawn` 委派子智能体执行 Shell 任务，并期望其沿用已配置的沙箱策略。这是从修复内容推导出的使用需求，不应当作用户评论原文或普遍反馈。

## 7. 待处理积压

### 建议优先审查：子智能体沙箱修复
[PR #1107](https://github.com/nullclaw/nullclaw/pull/1107) 尚处于 Open 状态，涉及执行隔离，值得维护者优先确认：

- 沙箱后端及启用标志是否完整传递至子智能体 Shell 工具；
- 启用、禁用及不同后端配置下的行为是否符合预期；
- 是否有回归测试覆盖 `spawn` 子智能体执行路径。

该 PR 创建于 2026-12-23，**不能认定为长期积压或长期未响应**。当前数据也未包含其他历史待处理条目，无法评估项目整体积压规模。

---

**数据口径说明：** 输入将 #1107 计入过去 24 小时更新，但其创建与更新时间均标记为 2026-12-23；本日报沿用所给统计窗口，不推断具体时区。整体来看，本期活动量有限，但修复目标具有较高安全相关性；后续应重点观察审查、测试与合并进展。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期：2026-12-24**  
**项目：**[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

> **数据口径：**基于所提供的过去 24 小时更新记录，条目时间均显示为 2026-12-23。5 条 PR 均标记为 `CLOSED`，但缺少明确的合并信息，因此下文不将“关闭”等同于“已合并”或“已上线”。PR 评论数缺失，Issue 评论正文未提供。

## 1. 今日速览

过去 24 小时，项目有 **1 条 Issue、5 条 PR 更新，无新版本发布**，呈现出开发侧较活跃、公开讨论量有限的状态。PR 涉及运行时升级、本机通信架构、自定义模型思考深度，以及媒体生成和移动端交互修复，覆盖底层与用户体验两端。稳定性工作集中在断线重连、超时恢复和错误提示准确性，表明维护重点不仅是新增能力，也包括完善异常路径。唯一活跃 Issue 是账号停用申诉，仍处于开放状态；其处理结果及影响范围尚不明确。  
相关记录：[运行时升级 #3529](https://github.com/netease-youdao/LobsterAI/pull/3529) · [移动端修复 #3524](https://github.com/netease-youdao/LobsterAI/pull/3524) · [账号申诉 #3526](https://github.com/netease-youdao/LobsterAI/issues/3526)

## 2. 项目进展

以下 5 条 PR 均已关闭，**是否合并及进入哪个版本仍需确认**。

| 方向 | 重要进展 | 价值与关注点 |
|---|---|---|
| 运行时升级 | [#3529：DeepSeek Harness 升至 0.3.0-rc.5](https://github.com/netease-youdao/LobsterAI/pull/3529) | 将 `dsh.version` 从 `0.3.0-rc.4` 更新至 `0.3.0-rc.5`，配套 30 个 `.cjs` 补丁及 2 个 `.mjs` 辅助文件，并适配 PowerShell 审批相关返回结构。说明升级涉及实际接口适配，而非单纯修改版本号。 |
| 本机通信架构 | [#3528：以原生 Host IPC 替换内部回环代理](https://github.com/netease-youdao/LobsterAI/pull/3528) | 主进程与 DSH 的内部 TCP 回环服务改为统一的原生 IPC：Windows 使用 Named Pipe，macOS/Linux 使用 Unix Domain Socket，并以临时内存密钥认证。属于底层通信架构调整，应重点验证跨平台兼容性。 |
| 媒体生成体验 | [#3527：展示图片、视频生成积分缺口](https://github.com/netease-youdao/LobsterAI/pull/3527) | 对 `40204` 错误显示预计所需积分、可用积分和差额，明确本次未扣费；旧服务端缺少明细时降级为通用提示，减少“仍有积分却被要求等待重置”的困惑。 |
| 模型配置能力 | [#3525：支持自定义模型思考等级与目录元数据](https://github.com/netease-youdao/LobsterAI/pull/3525) | 通过每模型 `thinkingLevelMap`，让自定义/BYOK 模型配置可选思考深度及 API 参数值，并在聊天模型选择器中切换；同时从内置目录解析已知模型元数据。 |
| 移动端可靠性 | [#3524：恢复超时、重连后的问题处理](https://github.com/netease-youdao/LobsterAI/pull/3524) | 完善 iOS、Android、鸿蒙的问题卡片状态、重连后保留选择与恢复提交、超时停止及原会话继续对话；桌面端同步强化截止时间与问题归属校验。 |

**整体判断：**本轮工作同时推进了模型可配置性与跨端可靠性，底层 IPC 改造则具有更广的影响面。不过，缺少合并状态与版本发布信息，目前更适合评价为“形成了一批重要变更”，而非“已完成用户侧交付”。

## 3. 社区热点

### 账号停用申诉是唯一可确认的公开讨论热点
[#3526：申诉，账号被封，恳请解封](https://github.com/netease-youdao/LobsterAI/issues/3526) 当前为 **OPEN，1 条评论、0 个 👍**。用户提供的错误包含 `40302`、账户状态 `DISABLED`，且 `restrictedUntil` 为 `null`；现有信息未给出恢复时间，但不能据此认定为永久停用。

其核心诉求是**恢复账号访问与获得明确的申诉处理路径**。错误信息要求通过官方渠道使用并联系客服，但没有说明具体停用原因；该案例提示账号处置流程的可理解性值得关注。

**热度限制：**5 条 PR 的评论数均缺失，不能将其当作零评论，也无法据此评选讨论最活跃的 PR；所有提供条目的 👍 均为 0。

## 4. Bug 与稳定性

以下按已知使用影响排序，不代表已确认的官方严重等级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：单账号访问受阻** | [#3526](https://github.com/netease-youdao/LobsterAI/issues/3526)：账号停用导致该用户无法继续访问相关服务。尚不能判定为软件 Bug，也无证据表明是普遍故障。 | Issue 开放；未见关联 fix PR，需账号服务或客服渠道核查。 |
| **中高：移动端交互恢复异常** | [#3524](https://github.com/netease-youdao/LobsterAI/pull/3524)：超时或断线重连影响问题卡片提交和会话继续，涉及三类移动平台。 | 已有 fix PR，状态为关闭，合并情况未知。摘要列出三端真机验证及桌面端相关测试 3,664 项，但完整结果未提供。 |
| **中：积分不足提示误导** | [#3527](https://github.com/netease-youdao/LobsterAI/pull/3527)：图片、视频生成积分不足时，旧提示可能让仍有余额的用户误以为只需等待周期重置。 | 已有 fix PR，状态为关闭，合并情况未知；摘要称 6 个改动文件通过严格 ESLint。 |

**回归关注：**[#3528 的 IPC 改造](https://github.com/netease-youdao/LobsterAI/pull/3528)与 [#3529 的运行时升级](https://github.com/netease-youdao/LobsterAI/pull/3529)并非已报告故障，但均涉及底层路径，适合在发布前重点验证跨平台通信、模型调用桥接及 PowerShell 审批流程。本批数据未出现独立的崩溃报告。

## 5. 功能请求与路线图信号

- **自定义/BYOK 模型的可控性增强。**[#3525](https://github.com/netease-youdao/LobsterAI/pull/3525)体现了让自定义模型获得更完整配置与交互能力的方向，思考深度切换是明确的功能增量。
- **运行时与本机通信基础设施持续演进。**[#3528](https://github.com/netease-youdao/LobsterAI/pull/3528)、[#3529](https://github.com/netease-youdao/LobsterAI/pull/3529)显示维护者正同步调整运行时版本和宿主通信层。
- **跨端异常恢复、费用透明度成为体验重点。**[#3524](https://github.com/netease-youdao/LobsterAI/pull/3524)、[#3527](https://github.com/netease-youdao/LobsterAI/pull/3527)均聚焦失败或中断后的可解释性与可恢复性。

本批 Issue **没有独立的新功能请求**。上述 PR 可作为后续版本候选内容观察，但不能据关闭状态断言会进入下一版本。

## 6. 用户反馈摘要

**直接用户反馈：**[#3526](https://github.com/netease-youdao/LobsterAI/issues/3526)明确表达了账号被停用后的解封诉求，主要痛点是无法使用服务。由于未提供那 1 条评论的正文，无法判断维护者是否已回应、用户是否补充材料或问题是否得到缓解。

**从修复说明反映的使用痛点，而非评论原话：**
- 媒体生成用户需要知道“差多少积分、是否已经扣费”，而不是收到不适用的等待建议。[#3527](https://github.com/netease-youdao/LobsterAI/pull/3527)
- 移动端用户需要在离线、超时和重连后理解当前状态，并保留已有选择、继续处理会话。[#3524](https://github.com/netease-youdao/LobsterAI/pull/3524)

现有数据未包含明确的正面评价，无法据此判断整体用户满意度。

## 7. 待处理积压

**无法确认长期积压。**所给条目均于 2026-12-23 创建并更新，缺少更早的 Issue、等待时长和维护者回应记录，因此不宜将任何条目标记为“长期未响应”。

当前建议跟踪：

1. **账号申诉闭环：**确认 [#3526](https://github.com/netease-youdao/LobsterAI/issues/3526) 是否已转入正式客服流程，并在保护隐私的前提下记录处理状态。
2. **关闭 PR 的实际去向：**核对底层变更 [#3528](https://github.com/netease-youdao/LobsterAI/pull/3528)、[#3529](https://github.com/netease-youdao/LobsterAI/pull/3529) 是否合并，以及对应回归验证情况。
3. **修复交付可追踪性：**为 [#3524](https://github.com/netease-youdao/LobsterAI/pull/3524)、[#3527](https://github.com/netease-youdao/LobsterAI/pull/3527) 补充目标版本或发布说明，帮助用户确认何时能够获得修复。

**健康度结论：**开发活动覆盖面较好，且已有针对异常流程的验证记录；但交付状态与社区响应信息不完整。下一步最值得关注的是底层改造的回归结果、已关闭 PR 的合并与发布去向，以及账号申诉能否形成处理闭环。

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
**日期：2026-12-24｜统计范围：所提供的过去 24 小时 GitHub 数据**

> **数据说明**：项目名称按 CoPaw 展示，但本批 Issues/PRs 的仓库路径为 `agentscope-ai/QwenPaw`，以下链接沿用数据中的路径。分析仅依据所给摘要；未提供完整评论、评审记录及 CI 结果。

## 1. 今日速览

过去 24 小时共有 **2 条 Issue、11 条 PR 更新**，全部仍为开放状态，未记录 Issue 关闭、PR 合并/关闭或新版本发布。贡献侧较活跃，11 条 PR 来自 **9 位贡献者**，主要覆盖运行时治理、模型选择、聊天体验、记忆召回及渠道稳定性。当前变化以**修复与加固为主，功能增强并行**，但尚未转化为已合入、可发布的成果。项目健康度呈现“**贡献活跃、交付效果待验证**”的状态，尤其需要关注大体量改动的评审与回归测试。

## 2. 项目进展

### 已落地进展：本期无合并或关闭记录

本期不能将开放 PR 视为已交付功能，也无法据此判断主分支稳定性已经改善。主要推进体现在以下候选改动：

| 方向 | 关键进展 | 当前判断 |
|---|---|---|
| 核心运行时与治理 | [#9458](https://github.com/agentscope-ai/QwenPaw/pull/9458)：加固 ACP 生命周期、临时凭据处理、AST Shell 治理及多模态能力解析 | `XXL` 级改动，覆盖面广，应重点审查模块间交互 |
| 聊天体验与恢复 | [#9451](https://github.com/agentscope-ai/QwenPaw/pull/9451)：跨历史分页保留阅读位置及完整消息；[#9450](https://github.com/agentscope-ai/QwenPaw/pull/9450)：转录数据库缺失时保留目录绑定 | 同时针对日常可用性与异常恢复；前者为 `XXXL` 级，验证成本较高 |
| 渠道与资源使用 | [#9449](https://github.com/agentscope-ai/QwenPaw/pull/9449)：避免微信令牌过期后持续轮询；[#9448](https://github.com/agentscope-ai/QwenPaw/pull/9448)：限制 Git GC 资源消耗、后台执行完整压缩 | 面向长期运行场景中的请求风暴、日志膨胀和 CPU 争用 |
| 插件维护 | [#9452](https://github.com/agentscope-ai/QwenPaw/pull/9452)：将 `local-llamacpp` 清单版本升至 1.1.1、QQ 升至 0.1.5 | 仅修改两处清单版本；不代表本期已有新版本发布 |

**整体推进判断**：候选修复覆盖较全面，但实际向前推进的程度仍取决于后续评审、合并及发布，当前应计为“在途进展”。

## 3. 社区热点

### 可量化的讨论热度集中在两个调度问题

1. **提醒显示投递成功，却没有进入聊天**
   - [Issue #9447](https://github.com/agentscope-ai/QwenPaw/issues/9447)：**2 条评论、0 个 👍**，是本批数据中评论最多的 Issue。
   - 诉求不仅是“提醒被保存”，而是提醒需要出现在用户指定的聊天界面，并进入会话历史。该问题暴露了系统投递状态与用户可见结果之间的语义落差。

2. **跨春季夏令时后，按次数重复的任务少执行一次**
   - [Issue #9457](https://github.com/agentscope-ai/QwenPaw/issues/9457)：**1 条评论、0 个 👍**。
   - 背后需求是重复次数约束在时区切换时仍然可靠，涉及个人助手长期自动化的可预期性。

**热度限制**：所有 PR 的评论字段均为 `undefined`，不能视为零评论，也无法据此评选“最热 PR”；所列条目的 👍 均为 0，不宜将当前讨论解读为广泛社区共识。

## 4. Bug 与稳定性

以下按**潜在影响范围与用户后果**排序，并非维护者正式严重级别。

### 本期报告的 Bug

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | [#9447：Console 提醒假成功](https://github.com/agentscope-ai/QwenPaw/issues/9447)。Windows 桌面端 2.3.1 中，一次性 cron 提醒显示 `delivery_status=success`，但仅进入 Inbox，不出现在目标聊天及其历史中。可能导致用户误以为提醒已按预期送达。 | **所给数据中未见对应 fix PR** |
| **中** | [#9457：夏令时切换导致最后一次调度丢失](https://github.com/agentscope-ai/QwenPaw/issues/9457)。在所述 main 提交上可复现：设置重复 4 次，实际仅执行 3 次。 | **所给数据中未见对应 fix PR** |

### 开放 PR 揭示的其他稳定性风险

这些问题已有候选修复，但不代表均在本期首次报告。

- **工作区启动受阻**：[#9450](https://github.com/agentscope-ai/QwenPaw/pull/9450) 处理转录数据库缺失、旧索引缺少 `storage_id` 时的恢复与绑定问题，属于高影响可用性风险。
- **微信失效令牌引发紧密轮询**：[#9449](https://github.com/agentscope-ai/QwenPaw/pull/9449) 修复特定错误响应下跳过重试延迟的路径，避免持续请求与过量告警日志。
- **检查点仓库压缩占满 CPU**：[#9448](https://github.com/agentscope-ai/QwenPaw/pull/9448) 拟默认限制 delta 搜索线程为 1、搜索窗口为 128 MiB，并将完整压缩移至后台。
- **中日韩文本上下文估算偏低**：[#9455](https://github.com/agentscope-ai/QwenPaw/pull/9455) 调整统一字节除数对 CJK 文本的不准确估算，降低上下文预算判断失真的风险。
- **Skill 扫描存在识别盲区**：[#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) 拟标记零宽/形似字符伪装文本及远程下载执行载荷；这是防护增强信号，现有摘要不足以认定已发生安全事件。

## 5. 功能请求与路线图信号

本批新增 Issues 均为 Bug；功能方向主要来自开放 PR，而非新增功能请求。

| 方向 | 需求与候选实现 | 下一版本信号 |
|---|---|---|
| 会话级模型选择真正生效 | [#9456](https://github.com/agentscope-ai/QwenPaw/pull/9456)：让 harness-backed turn 使用 Console 保存的会话模型覆盖设置 | 补齐界面选择与执行行为的一致性，具备明确用户价值 |
| 子智能体按任务选模型 | [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454)：父智能体可为各子智能体选择已配置模型；未指定时保持原行为 | 指向按任务复杂度分配模型、兼顾成本和能力的编排方向 |
| 自动记忆召回受控 | [#9446](https://github.com/agentscope-ai/QwenPaw/pull/9446)：限制 ReMe 自动召回规模，过滤简短确认语触发 | 指向减少无关上下文、控制 token 消耗及交互负担 |
| Skill 安全治理 | [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453)：增强对伪装指令及远程载荷的检测 | 反映插件/技能生态扩张后的治理需求 |

**判断**：上述方向已有实现提案，比纯需求讨论更接近交付；但全部仍开放，且缺少里程碑、维护者承诺和 CI 信息，**不能确认会进入下一版本**。

## 6. 用户反馈摘要

> 未提供完整 Issues 评论，以下仅提炼问题正文与 PR 摘要中明确体现的痛点，不虚构用户引语或满意度。

- **“成功”必须与实际可见结果一致**：Windows 用户把定时提醒目标设为 Console 聊天后，仍需去 Inbox 才能找到内容，削弱了对自动提醒的信任。[#9447](https://github.com/agentscope-ai/QwenPaw/issues/9447)
- **跨时区自动化需要确定性**：用户配置明确重复次数，预期系统兑现该次数，而不是在夏令时边界静默少执行。[#9457](https://github.com/agentscope-ai/QwenPaw/issues/9457)
- **长对话阅读需要连续性**：历史分页、流式回复与返回最新消息之间的状态变化，不应打断正在阅读的位置或丢失已加载内容。[#9451](https://github.com/agentscope-ai/QwenPaw/pull/9451)
- **记忆功能需要克制**：简短确认语也可能触发数千字符的关联笔记，说明自动召回的相关性与预算控制仍有改进空间。[#9446](https://github.com/agentscope-ai/QwenPaw/pull/9446)

当前材料以问题反馈为主，**没有足够证据总结正向满意度，也不能据此推断整体用户不满意**。

## 7. 待处理积压

### 无法确认“长期未响应”条目

本批条目创建于 12 月 23—24 日，且缺少首次维护者响应时间、评审历史和完整旧 Issue 数据，因此不能将它们标记为长期积压。建议维护者优先关注以下待办：

1. **为两个调度 Bug 建立明确闭环**：优先确认 [#9447](https://github.com/agentscope-ai/QwenPaw/issues/9447) 的成功状态定义与实际投递路径，并为 [#9457](https://github.com/agentscope-ai/QwenPaw/issues/9457) 补充夏令时边界回归测试；本批未见对应修复。
2. **安排大 PR 的专项评审**：[#9458（XXL）](https://github.com/agentscope-ai/QwenPaw/pull/9458) 与 [#9451（XXXL）](https://github.com/agentscope-ai/QwenPaw/pull/9451) 改动面较大，应明确分模块评审责任与回归范围，避免后续形成评审瓶颈。
3. **核对历史问题的修复关联与验收条件**：[#9449](https://github.com/agentscope-ai/QwenPaw/pull/9449) 声明修复 [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368)，[#9448](https://github.com/agentscope-ai/QwenPaw/pull/9448) 声明修复 [#9411](https://github.com/agentscope-ai/QwenPaw/issues/9411)；应在合入后验证原始场景，不能仅凭 PR 描述视为解决。

**日报结论**：CoPaw 当前贡献输入活跃，工程重心明显偏向可靠性、执行一致性及安全治理。近期最值得跟踪的不是开放 PR 数量继续增长，而是关键修复能否完成评审、补齐验证，并形成实际发布闭环。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-24** · [项目仓库](https://github.com/zeroclaw-labs/zeroclaw)

> 本日报基于所提供的过去 24 小时 GitHub 数据。PR 的 `CLOSED` 状态未区分“已合并”与“未合并关闭”，因此下文不将其直接视为已落地；PR 评论数为 `undefined`，不能据此判断讨论热度。

## 1. 今日速览

过去 24 小时共记录 **2 条 Issue 更新、18 条 PR 更新**，其中 **13 条 PR 仍开放、5 条已关闭**，没有新版本发布，代码贡献侧保持较高活跃度。工作重心集中在**会话记录并发写入完整性、跨配置委派的权限隔离，以及模型提供商兼容性**，同时继续推进 Web 工作区体验和模块拆分。最值得关注的是被报告者标为 **S0** 的会话记录丢失问题，目前已有三条相关修复 PR，但均未合并。整体呈现“修复与功能供给活跃、交付状态仍待确认”的态势，不能仅凭 PR 数量判断稳定性已改善。  
相关：[会话丢失 #13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) · [权限隔离 #13627](https://github.com/zeroclaw-labs/zeroclaw/pull/13627)

## 2. 项目进展

### 已关闭的重要 PR：有工作收口，但落地情况待确认

| PR | 涉及进展 | 当前判断 |
|---|---|---|
| [#13615：聊天会话重命名](https://github.com/zeroclaw-labs/zeroclaw/pull/13615) | 在 Chat 输入区通过 `/rename-session` 修改已保存会话的显示名称，并调用守护进程接口 | 已关闭；若已合并，可改善多会话管理体验 |
| [#13614：过滤不兼容的编码 CLI](https://github.com/zeroclaw-labs/zeroclaw/pull/13614) | 构建工具注册表时，依据实际沙箱兼容性决定是否暴露 `claude_code`、`codex_cli`、`opencode_cli` | 已关闭；涉及工具可用性与沙箱配置一致性，需确认合并结果 |
| [#13609：安装预览检查](https://github.com/zeroclaw-labs/zeroclaw/pull/13609) | 修复提前结束的预览流程未检查指定应用的问题 | 已关闭；目标是提高安装前检查的可信度 |
| [#13610：补记例外审批](https://github.com/zeroclaw-labs/zeroclaw/pull/13610)、[#13611：记录技能审计委派决策](https://github.com/zeroclaw-labs/zeroclaw/pull/13611) | 补齐运行时例外与审计相关决策记录 | 已关闭；主要改善治理可追溯性，而非直接增加用户功能 |

**进展评估：**今日可确认有 5 条 PR 结束开放状态，但无法计算实际合并数量。更重要的稳定性修复仍在开放队列中，因此当前进展主要体现为**修复方案形成与审查推进**，而非已发布能力的明确增长。

## 3. 社区热点

**数据不足以生成“讨论最热”排行榜：**两条 Issue 均为 0 评论、0 👍；全部 PR 的评论数缺失，👍 均为 0。以下按风险和关联开发密度列出重点，而非按互动热度排名。

- **会话记录在多写入方场景下丢失。**  
  [Issue #13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) 对应 [#13621](https://github.com/zeroclaw-labs/zeroclaw/pull/13621)、[#13622](https://github.com/zeroclaw-labs/zeroclaw/pull/13622)、[#13623](https://github.com/zeroclaw-labs/zeroclaw/pull/13623) 三条修复 PR，覆盖 Webhook、频道裁剪、WebSocket 和 RPC Chat。背后的核心诉求是：多个入口或工作进程共同操作会话时，不能用旧的内存快照覆盖其他写入方新增的内容。

- **跨配置委派应使用目标方的权限策略。**  
  [PR #13627](https://github.com/zeroclaw-labs/zeroclaw/pull/13627) 指出，受限委派可能把捕获了调用方 `SecurityPolicy` 的文件和 Shell 工具实例交给目标方。其关注点是多智能体、多配置运行时的权限边界一致性；实际影响范围尚需审查确认。

- **Web 工作区从“查看文本”向“处理文件”扩展。**  
  [图片预览 #13618](https://github.com/zeroclaw-labs/zeroclaw/pull/13618) 与 [PDF 打开及文件下载 #13619](https://github.com/zeroclaw-labs/zeroclaw/pull/13619) 指向更完整的浏览器端工作流，但目前只能视为贡献方向，不能推断已有广泛用户支持。

## 4. Bug 与稳定性

以下优先级结合报告者分级与潜在影响排列；未给出严重等级的项目不擅自定级。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **最高：报告者标为 S0** | [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620)：重写会话记录时，可能丢弃其他写入方追加的行，构成数据完整性风险。虽然报告等级包含安全风险表述，但摘要中明确描述的是数据丢失 | **已有开放 fix PR**：[Webhook #13621](https://github.com/zeroclaw-labs/zeroclaw/pull/13621)、[频道 #13622](https://github.com/zeroclaw-labs/zeroclaw/pull/13622)、[WebSocket/RPC #13623](https://github.com/zeroclaw-labs/zeroclaw/pull/13623) |
| **高优先关注：权限边界，未定级** | [#13627](https://github.com/zeroclaw-labs/zeroclaw/pull/13627)：跨配置受限委派的工作区工具沿用调用方策略，可能与目标配置的权限要求不一致 | **修复 PR 开放中**；未提供独立 Issue |
| **S2：行为降级** | [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612)：SQLite 下，`memory_recall` 的单次 `search_mode="bm25"` 覆盖未生效，仍调用嵌入服务，返回结果与预期检索模式不符 | **本批数据未见对应 fix PR** |
| **可靠性问题，未定级** | [#13625](https://github.com/zeroclaw-labs/zeroclaw/pull/13625)：最后一个回退模型候选遇到 HTTP 429 时的重试处理不完善 | **修复 PR 开放中** |
| **兼容性问题，未定级** | [#13624](https://github.com/zeroclaw-labs/zeroclaw/pull/13624)：Gemini 拒绝工具参数 Schema 中的 `if`、`then`、`else`，导致 HTTP 400 | **修复 PR 开放中** |
| **输入健壮性，未定级** | [#13613](https://github.com/zeroclaw-labs/zeroclaw/pull/13613)：为反序列化后的 `UntrustedIntent` 应用既有清洗规则，包括移除控制字符、规范空白、长度限制及空输入拒绝 | **修复 PR 开放中** |
| **界面一致性，未定级** | [#13626](https://github.com/zeroclaw-labs/zeroclaw/pull/13626)：非原生 Codex 路由也显示 Codex 用量按钮 | **修复 PR 开放中** |

**验证建议：**会话修复应优先验证跨入口并发追加、裁剪及回滚场景；权限修复应重点验证调用方与目标方策略不同的情况。当前数据没有提供 CI、回归测试结果或实际发布信息，不能认定上述问题已经解决。

## 5. 功能请求与路线图信号

本批数据未包含独立的功能请求 Issue；以下信号来自开放 PR，不代表维护者已承诺纳入下一版本。

| 方向 | 具体信号 | 下一版本判断 |
|---|---|---|
| **工作区文件体验** | [#13618](https://github.com/zeroclaw-labs/zeroclaw/pull/13618) 增加受限的栅格图片预览；[#13619](https://github.com/zeroclaw-labs/zeroclaw/pull/13619) 支持打开 PDF、下载完整文件 | 已有实现提案，是明确候选功能，仍待评审 |
| **推理服务扩展** | [#13616](https://github.com/zeroclaw-labs/zeroclaw/pull/13616) 增加 GMI Cloud provider，减少用户手工配置兼容端点的负担 | 可能进入后续版本，尚无发布承诺 |
| **搜索服务扩展** | [#13608](https://github.com/zeroclaw-labs/zeroclaw/pull/13608) 增加 Exa 搜索及结果摘录支持 | 带有 `needs-author-action`，仍需作者跟进 |
| **模块化架构** | [#13617](https://github.com/zeroclaw-labs/zeroclaw/pull/13617) 将技能及相关工具从运行时抽离至 `zeroclaw-skills` crate | 显示持续模块化方向，用户可见收益更多是间接的 |

从风险角度看，会话完整性和权限边界修复比新增集成更值得优先评审，但现有数据不足以预测实际合并顺序。

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论。**以下仅来自 Issue 正文，不代表社区共识，也不能据此判断整体满意度。

- **多入口协作需要可靠保存历史。**[Issue #13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) 描述了 `sessions_send`、RPC 追加、其他工作进程或连接同时写入的场景。痛点不只是历史显示异常，而是已写入内容可能被后续覆盖。
- **显式检索参数应可预测地生效。**[Issue #13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) 反映用户希望全局使用向量检索、单次查询切换 BM25。覆盖失效既影响结果可控性，也会产生非预期的嵌入服务调用。

两条报告都没有评论互动，尚未看到维护者确认、复现结果或用户回访。

## 7. 待处理积压与维护提醒

**无法从本批数据识别长期积压。**所有条目均创建于 12 月 23—24 日，不应将其描述为“长期无人响应”；PR 评论数据缺失也不能证明未获维护者关注。

近期建议优先跟踪：

1. **会话数据丢失修复闭环：**确认 [#13621](https://github.com/zeroclaw-labs/zeroclaw/pull/13621)、[#13622](https://github.com/zeroclaw-labs/zeroclaw/pull/13622)、[#13623](https://github.com/zeroclaw-labs/zeroclaw/pull/13623) 的覆盖范围、是否需要协同合并，以及如何回归验证。
2. **尚未见修复的 SQLite 检索问题：**为 [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) 明确复现确认和修复归属。
3. **高影响权限变更的审查：**[PR #13627](https://github.com/zeroclaw-labs/zeroclaw/pull/13627) 涉及权限策略且标注 `size:XL`，应重点核查隔离语义与回归覆盖。
4. **需作者行动的集成提案：**跟进 [Exa PR #13608](https://github.com/zeroclaw-labs/zeroclaw/pull/13608)，明确剩余阻塞项。

**项目健康度结论：**贡献活跃，核心风险已有针对性修复提案；但高严重度问题仍开放、实际合并与测试结果不可见。下一观察重点应是**关键修复能否通过验证并形成发布闭环**，而不是新增 PR 数量。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*