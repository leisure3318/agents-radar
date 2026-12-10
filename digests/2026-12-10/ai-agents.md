# OpenClaw 生态日报 2026-12-10

> Issues: 46 | PRs: 66 | 覆盖项目: 13 个 | 生成时间: 2026-12-10 10:11 UTC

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
**日期：2026-12-10｜统计范围：过去 24 小时**  
项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据口径**：活跃度采用提供的汇总数据；PR 明细仅覆盖所列 30 条，且评论数字段均为 `undefined`，无法验证其讨论热度排名。Release 说明存在截断，Issue 评论正文未提供，因此下文严格区分“用户报告”“修复提案”和“已交付成果”，不将关闭状态等同于已修复或已合并。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **46 条 Issue 更新、66 条 PR 更新和 2 个版本发布**，开发与社区反馈活跃。工作重点集中在升级恢复、多智能体会话状态、自动化授权，以及 Antigravity/ACP 接入补齐，显示项目正在强化复杂使用场景的可靠性。汇总中有 **9 条 Issue 关闭、17 条 PR 合并或关闭**，但展示的 PR 明细不足以确认具体合并成果，不能据此计算修复交付率。当前主要风险是未关闭的 P1 安全与运行故障，以及 v2026.12.7 的 Docker 构建回归；整体呈现“开发响应积极、稳定性与安全审查压力并存”的状态。  
[Issues](https://github.com/openclaw/openclaw/issues) · [PRs](https://github.com/openclaw/openclaw/pulls) · [Releases](https://github.com/openclaw/openclaw/releases)

## 2. 版本发布

### v2026.12.9-beta.2：强化重装与升级失败恢复

可确认的更新包括：

- **Git 重装保留未推送提交**：从分支重新安装时，保留本地尚未推送的提交，降低开发者或定制部署丢失本地工作的风险。关联 [#216574](https://github.com/openclaw/openclaw/pull/216574)、[#216559](https://github.com/openclaw/openclaw/pull/216559)。
- **包升级失败自动回退**：当系统服务无法启动新版 Gateway 时，恢复此前版本，改善无人值守升级的可恢复性。关联 [#215144](https://github.com/openclaw/openclaw/pull/215144)。

**迁移注意事项**：这是 Beta 版本，建议先在测试环境验证分支重装、系统服务启动和回退路径。提供的发布说明在“Backup”处截断，无法确认备份相关功能、完整兼容性说明或是否存在破坏性变更；不能据此宣称“无破坏性变更”。  
[发布详情](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.2)

### v2026.12.7：较大规模发布，需关注构建回归

发布说明标注包含 **209 次提交、178 个 PR、50 位贡献者**，反映较广的贡献参与度；这些是该版本规模，不是当天合并量。具体变更清单被截断，无法完整归纳功能或迁移要求。  
[发布详情](https://github.com/openclaw/openclaw/releases/tag/v2026.12.7)

**升级提醒**：已有用户报告，启用 WhatsApp 扩展时，从源码构建 v2026.12.7 Docker 镜像会因 `INEFFECTIVE_DYNAMIC_IMPORT` 失败。依赖该部署方式的用户应先验证构建；所给数据中未见明确修复 PR。  
[Issue #217476](https://github.com/openclaw/openclaw/issues/217476)

## 3. 项目进展

### 已关闭事项：重要问题完成状态流转，但交付仍需核验

| 事项 | 对项目的意义 | 当前可确认状态 |
|---|---|---|
| [#217432：嵌套 worker 结果丢失](https://github.com/openclaw/openclaw/issues/217432) | 影响多层智能体编排：worker 已完成，但根会话仍收到“等待结果” | P1 Issue 已关闭；带关联 PR 开放标签，尚不能确认修复已发布 |
| [#217353：沙箱 worktree 恢复目录失效](https://github.com/openclaw/openclaw/issues/217353) | 影响子任务结束后父智能体恢复执行 | P1 Issue 已关闭；合并与发布状态未提供 |
| [#217540：Claude CLI 工具前说明被记作最终回复](https://github.com/openclaw/openclaw/issues/217540) | 改善会话历史与回合完成状态的一致性 | Issue 已关闭；无可核验的修复合并明细 |
| [#216859：编辑 cron 条件后重复补跑](https://github.com/openclaw/openclaw/issues/216859) | 涉及定时任务检查点与补偿执行正确性 | Issue 已关闭；修复交付情况待核验 |

展示的 PR 中，唯一标记为关闭的是 [#217559：识别 MIME 类型为 `unknown` 的 iMessage 语音](https://github.com/openclaw/openclaw/pull/217559)。它旨在让远程 iMessage 语音进入转写流程，但数据没有 `merged` 信息，**不能将其计为已合并功能**。

### 在途推进：多项用户问题已有直接修复提案

- **知识持续积累**：[#217570](https://github.com/openclaw/openclaw/pull/217570) 修复“Learn from conversations”检查点笔记写满后无法继续保存的问题，当前开放。
- **worktree 恢复可靠性**：[#217524](https://github.com/openclaw/openclaw/pull/217524) 避免工作区恢复后，已交付回复仍被标记为失败，当前开放。
- **自动化授权连续性**：P1 PR [#217546](https://github.com/openclaw/openclaw/pull/217546) 处理另一个 CLI 配对后既有自动化失效的问题，等待维护者及安全审查。
- **UI 请求去重**：会议刷新 [#217565](https://github.com/openclaw/openclaw/pull/217565) 和共享浏览器 Go [#217551](https://github.com/openclaw/openclaw/pull/217551) 均已有开放修复 PR。

**进展判断**：今天的主要前进方向是“恢复能力与状态正确性”，而非单纯新增功能。多个问题在报告当天出现修复 PR，响应较快；但实际交付量仍需补充合并记录确认。

## 4. 社区热点

当前 Issue 的最高评论数为 **3 条**，互动量总体不高，更适合称为“相对热点”，尚不足以推断广泛社区共识。

### 记忆来源追踪：安全隔离与专属智能体可用性的冲突

- [#216852](https://github.com/openclaw/openclaw/issues/216852)：**3 评论、1 👍，已关闭**。多用户 Gateway 中，专属智能体的实际使用者不一定是 Gateway owner，来源信任规则可能导致其 `USER.md` 无法正常保留或使用。
- [#217453](https://github.com/openclaw/openclaw/issues/217453)：**3 评论，开放**。请求允许针对单个智能体关闭记忆来源追踪/隔离；已有开放 PR [#217454](https://github.com/openclaw/openclaw/pull/217454)。

**背后诉求**：用户希望权限模型能区分“平台所有者”和“某个智能体的可信使用者”。放宽记忆隔离涉及安全边界，不能只按易用性修补处理。

### Control UI 媒体不可见

[#217439](https://github.com/openclaw/openclaw/issues/217439)：**3 评论，开放**。文本和头像正常、Gateway 能返回媒体字节，但 UI 的媒体读取门控或可用性探测阻止展示。

**背后诉求**：媒体访问状态应与服务端实际能力一致；错误提示也需要帮助用户区分权限、证书和探测失败。

### Antigravity 希望获得与 Codex 对等的能力

工具接入请求 [#217381](https://github.com/openclaw/openclaw/issues/217381) 有 **2 评论**，总跟踪项为 [#217459](https://github.com/openclaw/openclaw/issues/217459)。

**背后诉求**：用户需要的不只是模型可聊天，而是能访问会话、自动化、技能和受控工具的完整智能体运行环境。

## 5. Bug 与稳定性

以下按标签优先级及影响范围排序；用户报告不等同于已确认漏洞或普遍复现。

| 严重程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P1 · 安全/服务中断** | [#217508](https://github.com/openclaw/openclaw/issues/217508)：报告称跨会话消息触发 `update.run`，没有 owner 请求仍执行升级并停止 Gateway | 开放，需产品决策与安全审查；未见明确 fix PR |
| **P1 · 可用性** | [#217521](https://github.com/openclaw/openclaw/issues/217521)：Windows 切换网络后技能发现 singleton worker 长时间挂起，连带消息分发失败 | 开放、待补充信息；未见 fix PR。报告版本为 2026.11.2，需复测新版 |
| **P1 · 运行时路由** | [#217474](https://github.com/openclaw/openclaw/issues/217474)：ACP 会话 pin/override 可能进入不兼容的原生运行候选 | 开放；Issue 指向修复 PR [#217429](https://github.com/openclaw/openclaw/pull/217429)，合并状态未提供 |
| **P2 · 沙箱安全** | [#217307](https://github.com/openclaw/openclaw/issues/217307)：Podman 特定网络模式可绕过“禁止 host 网络”检查，且审计未报告 | 开放，待安全审查；未见 fix PR |
| **P2 · 发布回归** | [#217476](https://github.com/openclaw/openclaw/issues/217476)：v2026.12.7 WhatsApp 扩展导致 Docker 构建失败 | 开放，已标记修复方向明确；未见 fix PR |
| **P2 · 自动化授权** | [#217568](https://github.com/openclaw/openclaw/issues/217568)：配置 owner 无法从 Discord 或 Control UI 修改既有自动化提示词 | 开放，待信息与安全审查；未见直接 fix PR |
| **状态持久化** | [#217569](https://github.com/openclaw/openclaw/issues/217569)：知识检查点达到 24,000 字符后停止保存进度 | 已有开放 PR [#217570](https://github.com/openclaw/openclaw/pull/217570) |
| **P2 · 多智能体执行** | [#217187](https://github.com/openclaw/openclaw/issues/217187)：managed worktree 内并行启动部分子智能体失败 | 带关联 PR 开放标签，具体 PR 编号未展示 |
| **P2 · 插件生命周期** | [#217465](https://github.com/openclaw/openclaw/issues/217465)：插件 reload 等待约 60 秒后失败，旧代工具出现不可用错误 | 开放、待补充信息；未见 fix PR |
| **P2 · 认证降级** | [#217411](https://github.com/openclaw/openclaw/issues/217411)：锁定 OAuth 配置过期/刷新失败时抛普通错误，未使用 `FailoverError` | 带关联 PR 开放标签，具体编号未展示 |

另需关注 [#217473](https://github.com/openclaw/openclaw/issues/217473)：托管 GitHub 身份刷新失败超过两天，导致发布工具和 `gh` 不可用，且缺乏主动故障提示。这既是认证问题，也是可观测性不足。

## 6. 功能请求与路线图信号

### 已有 PR，具备近期进入候选版本的条件

- **Antigravity 手动压缩上下文**：请求 [#217566](https://github.com/openclaw/openclaw/issues/217566)，对应开放 PR [#217572](https://github.com/openclaw/openclaw/pull/217572)。问题和修复范围清晰，是较明确的近期补齐项。
- **单智能体关闭记忆隔离**：[#217453](https://github.com/openclaw/openclaw/issues/217453) → [#217454](https://github.com/openclaw/openclaw/pull/217454)。已有实现，但兼容性及安全语义决定其落地速度。
- **通过自然语言恢复或清除目标**：开放 PR [#217555](https://github.com/openclaw/openclaw/pull/217555) 让智能体不必再把用户引回 Resume 按钮，已标记可供维护者审阅。
- **提供商内部模型排序**：开放 PR [#217086](https://github.com/openclaw/openclaw/pull/217086) 支持拖动和键盘排序，属于边界较清晰的体验增强。

### 方向明确，但不能推断即将发布

- **智能体主动推送 iPhone 通知**：[#217549](https://github.com/openclaw/openclaw/issues/217549)，面向待办提醒和主动助理场景，仍需维护者及产品决策。
- **Antigravity 一等运行引擎**：[#217459](https://github.com/openclaw/openclaw/issues/217459)，涉及工具权限、压缩、上下文窗口等成组能力，不能由单个 PR 代表完成。
- **Windows Local AI 模型加载/卸载**：[#217147](https://github.com/openclaw/openclaw/pull/217147)，已有较大实现，但依赖前置 PR 和 Windows 侧配套工作。
- **可选身份升级**：[#217426](https://github.com/openclaw/openclaw/pull/217426) 涉及后量子签名密钥与身份恢复证明，仍属于安全敏感的开放提案。

## 7. 用户反馈摘要

**未提供评论正文，以下仅提炼 Issue 描述中的使用场景，不将其包装为评论共识或满意度调查。**

- **多用户、多智能体已是实际部署方式**：专属 Telegram bot、独立工作区等场景暴露出全局 owner 模型与按智能体信任需求的错位。[#216852](https://github.com/openclaw/openclaw/issues/216852)
- **用户更关注长期任务能否持续，而不只是单次回答成功**：知识学习检查点写满、worktree 恢复后仍标记失败，都会削弱对持久运行的信任。[#217569](https://github.com/openclaw/openclaw/issues/217569) · [#217513](https://github.com/openclaw/openclaw/issues/217513)
- **移动端希望“新对话”保持简单直观**：手机和平板上新会话自动成为当前会话子节点，容易形成不断加深的会话树，用户希望可退出这种默认行为。[#217477](https://github.com/openclaw/openclaw/issues/217477)
- **CLI 轻量查询成本偏高**：用户报告只读会话列表需要约 4.9–6.0 秒 CPU、峰值内存约 440 MB，影响脚本化高频调用；报告基于 2026.11.6，仍需新版对照测量。[#217385](https://github.com/openclaw/openclaw/issues/217385)
- **正向满意度证据不足**：当前数据以问题和需求为主，不能由其推断用户整体不满意，也没有足够材料总结明确赞誉。

## 8. 待处理积压

当前快照主要是近两天创建或更新的事项，**无法识别真正“长期未响应”的积压，也无法计算维护者首次响应时长**。建议优先跟踪以下高影响、仍未解决或审查受阻的队列：

| 关注项 | 建议维护动作 |
|---|---|
| [#217508：无 owner 请求触发升级](https://github.com/openclaw/openclaw/issues/217508) | 明确维护操作授权边界，给出安全结论及临时规避建议 |
| [#217307：Podman 网络模式检查缺口](https://github.com/openclaw/openclaw/issues/217307) | 同步检查运行时防护和安全审计规则，避免只修一侧 |
| [#217473：GitHub 身份持续不可用](https://github.com/openclaw/openclaw/issues/217473) | 提供恢复诊断步骤，并验证故障能否主动暴露给用户 |
| [#217546：CLI 自动化授权连续性](https://github.com/openclaw/openclaw/pull/217546) | 优先完成 P1 安全审查，覆盖多 CLI 配对与撤销授权场景 |
| [#217454：记忆隔离开关](https://github.com/openclaw/openclaw/pull/217454) | 先形成产品与安全决策，再确定配置默认值和迁移文档 |
| [#217537：Google 授权恢复](https://github.com/openclaw/openclaw/pull/217537) | 跟进作者待办，验证权限撤销、客户端禁用和令牌续期路径 |

### 健康度结论

**活跃度高、修复提案响应积极；可确认交付证据不完整，安全与稳定性仍需重点投入。** 下一阶段最有价值的工作，是把已有修复推进到审查、合并、回归验证和发布说明的闭环，并明确关闭 Issue 与实际修复版本的对应关系。这样才能将目前较强的开发活动，转化为用户可感知、可验证的可靠性提升。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2026-12-10｜范围：所提供的过去 24 小时社区动态**

> **口径说明**：Issue、PR 数量均指本观察窗口内的更新量，不是仓库累计量；PR 关闭不等于合并，Issue 关闭不等于修复已发布。健康度评价仅反映本期信号，不构成长期排名。NanoClaw、CoPaw 的项目名称与明细仓库路径存在差异，涉及贡献或依赖决策时应先核验。

## 1. 生态全景

本期覆盖的 **13 个项目合计有 125 条 Issue 更新、195 条 PR 更新和 4 次版本发布**，其中 9 个项目有可见活动，4 个项目过去 24 小时无活动。开发重心正从“接入更多模型与工具”转向“让长任务、多会话和多智能体持续可靠地运行”，恢复机制、授权生命周期、消息完整性成为共同难点。产品形态也在从聊天入口向桌面工作台、移动客户端和跨设备任务管理延伸，但界面升级同时暴露出存储、同步与运行时状态一致性的压力。**高开发活跃度尚不能直接转化为高成熟度**：本期大量进展仍是开放修复提案，可验证的合并、回归与版本交付信息不足。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 本期健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 46 | **66** | 2：v2026.12.7、v2026.12.9-beta.2 | 活跃度领先；恢复能力有明确发布增量，但 P1 授权、运行故障及构建回归需优先跟踪 |
| **Hermes Agent** | **50** | 50 | 2 个 Canary | 快速迭代；Desktop 消息完整性、远程兼容和限流恢复压力突出 |
| **ZeroClaw** | 10 | 41 | 无 | 修复与工程治理密集；依赖安全告警、配置不生效问题待闭环 |
| **LobsterAI** | 2 | 13 | 无 | 跨端建设活跃；会话锁死和内存异常是核心风险 |
| **CoPaw** | 12 | 9 | 无 | 问题发现与补丁响应积极；备份完整性、认证及静默失败值得关注 |
| **NanoBot** | 4 | 9 | 无 | WebUI 打磨集中；MCP OAuth 恢复与上游会话识别仍有缺口 |
| **NanoClaw** | 0 | 5 | 无 | 维护活动持续，5 条 PR 均开放；主要补强拒绝响应后的会话韧性 |
| **IronClaw** | 1 | 1 | 无 | 有贡献输入，未见交付输出；维护连续性需要官方澄清 |
| **Moltis** | 0 | 1 | 无 | 单点可观测性增强；信息不足以评价整体维护效率 |
| PicoClaw | 0 | 0 | 无 | 本窗口无活动，不据此判断停滞 |
| NullClaw | 0 | 0 | 无 | 本窗口无活动，不据此判断停滞 |
| TinyClaw | 0 | 0 | 无 | 本窗口无活动，不据此判断停滞 |
| ZeptoClaw | 0 | 0 | 无 | 本窗口无活动，不据此判断停滞 |

**集中度信号**：OpenClaw、Hermes Agent、ZeroClaw 三者合计占本期 **80% 的 Issue 更新、约 81% 的 PR 更新**。这是开发与反馈活动的集中度，不是用户份额或社区规模排名。

## 3. OpenClaw 在生态中的定位

### 综合型智能体运行平台，而不只是聊天客户端

从本期涉及的能力看，OpenClaw 同时覆盖 Gateway、多渠道入口、多用户信任、多智能体编排、worktree、自动化、记忆及 ACP/Antigravity 接入，体现出较宽的运行平台定位。

| 比较维度 | OpenClaw 的相对特点 | 同类对照 |
|---|---|---|
| **运行生命周期** | 已发布升级失败回退、本地未推送提交保留，关注部署与恢复闭环 | Hermes 本期发布为 Canary；其他项目未提供新 Release |
| **复杂任务执行** | 嵌套 worker、worktree 恢复、自动化授权问题集中，反映复杂编排使用场景 | NanoClaw 聚焦拒绝响应恢复；CoPaw 聚焦工具调用与多模态降级 |
| **权限与信任模型** | 多用户 Gateway 与专属智能体之间的信任边界成为显性议题 | CoPaw 关注认证 fail-closed、脚本审批；ZeroClaw 关注路径校验和依赖风险 |
| **产品迭代重心** | 本期更偏运行时状态正确性、恢复与接入补齐 | NanoBot 偏 WebUI；Hermes 偏 Desktop 工作台；LobsterAI 偏移动端与同步 |

### 优势与代价

- **优势是覆盖广、活动密集，并有可确认的恢复能力交付。** 66 条 PR 更新在本期居首，且 Beta 发布说明明确列出部分恢复改进。
- **代价是跨模块一致性和授权治理更复杂。** 无 owner 请求触发升级的报告、自动化授权连续性及记忆隔离争议，都涉及平台级边界，不能仅靠局部体验修补解决。
- **不能据此认定质量领先。** 当前仍有开放 P1 和构建回归；版本发布频率也不等于缺陷修复率。

### 社区规模：只能比较本期活动

OpenClaw 的 Issue、PR 总更新量为 **112 条**，高于 Hermes 的 100 条和 ZeroClaw 的 51 条。v2026.12.7 标注的 **50 位贡献者、178 个 PR**说明该版本具有较广参与，但这是版本口径，不能与其他项目的单日数据直接比较。缺少活跃贡献者、独立报告者、下载量和留存数据，因此尚不能建立可靠的社区规模排名。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与技术含义 |
|---|---|---|
| **长任务恢复与状态机正确性** | OpenClaw、Hermes、NanoClaw、LobsterAI、CoPaw | worker 结果送达、后台完成通知、拒绝后恢复、reconciling 解锁、视频降级；需要明确终态、超时、幂等和恢复路径 |
| **授权与令牌全生命周期** | OpenClaw、NanoBot、Hermes、CoPaw | 多 CLI 授权连续性、OAuth 重启续期、刷新令牌持久化、认证加载异常拒绝访问；首次登录成功远远不够 |
| **多会话、多智能体隔离** | OpenClaw、NanoBot、Hermes、LobsterAI、ZeroClaw | 按智能体建立信任、上游会话亲和性、Profile 路由、子任务状态拆分、隔离记忆保护 |
| **模型与协议兼容性的运行语义** | NanoBot、OpenClaw、Hermes、CoPaw、ZeroClaw | MCP OAuth/CIMD、ACP 生命周期与压缩、限流退避、错误分类、超时配置；“接口兼容”不等于“行为兼容” |
| **执行可观测性与成本控制** | Moltis、Hermes、CoPaw、NanoBot、ZeroClaw | 工具调用 ID、Token 累计、轨迹展示、真实错误状态；需要贯通调用、结果、持久化与 UI |
| **跨端长期任务工作台** | Hermes、NanoBot、LobsterAI、OpenClaw | 会话交接、主题固定、多窗口识别、移动同步和主动通知；核心是跨设备保持任务连续性 |
| **安全边界显式化** | OpenClaw、CoPaw、ZeroClaw | 维护操作授权、沙箱网络限制、脚本审批、技能扫描、附件路径和依赖告警；检测与执行防护需同时覆盖 |

## 5. 差异化定位分析

以下是依据本期变更推断的侧重点，**不代表完整产品能力或官方市场定位**。

| 项目 | 功能侧重 | 更匹配的用户场景 | 本期可见架构特征 |
|---|---|---|---|
| **OpenClaw** | 综合运行平台、自动化、多智能体 | 需要多渠道、长期任务和复杂部署的开发者及自托管用户 | Gateway、沙箱/worktree、插件与多运行引擎 |
| **Hermes Agent** | 桌面多任务工作台、Profile、协作执行 | 多窗口、多 Agent、远程后端使用者 | Desktop/后端协同、Profile 命名空间、ACP 与 Provider 扩展 |
| **ZeroClaw** | 多供应商、多渠道、可配置运行时 | 强调自托管、接入控制和运行参数的开发者 | Rust crate 拆分，配置与运行时职责解耦 |
| **NanoBot** | 执行过程展示、主题与项目管理 | 希望清晰跟踪长期任务的 WebUI 用户 | Python 网关、WebUI/TUI、远程 MCP 接入 |
| **LobsterAI** | 移动端、远程同步、订阅展示一致性 | 跨端使用个人助手的用户 | 客户端与服务端同步、远程 turn 状态管理 |
| **CoPaw** | 多模态、渠道、工具与技能扩展 | 对接本地/兼容模型及媒体工作流的开发者 | 工具调用恢复、降级重试、认证与审批机制 |
| **NanoClaw** | Claude 会话连续性、部署制品维护 | 依赖 Claude Code 交互链路的使用者 | 拒绝处理、fallback 状态及加固镜像 |
| **IronClaw** | 本期为模型配置体验修补 | 本期仅能观察到 MiniMax 接入需求 | 已有适配器与设置页能力标记需对齐 |
| **Moltis** | Hook 集成与事件追踪 | 需要外部审计、日志或工具事件集成的开发者 | Rust Hook Payload 的调用标识扩展 |

PicoClaw、NullClaw、TinyClaw、ZeptoClaw 本期没有足够材料，不宜仅凭名称推断架构或目标用户。

## 6. 社区热度与成熟度

### 活跃度分层

- **高强度迭代：OpenClaw、Hermes、ZeroClaw。** 三者既有大量问题反馈，也有密集修复与治理工作；当前关键约束是评审、回归和交付闭环。
- **聚焦迭代：LobsterAI、CoPaw、NanoBot。** 分别围绕跨端建设、执行兼容性和 WebUI 持续推进，同时暴露核心可靠性问题。
- **局部维护：NanoClaw、Moltis、IronClaw。** 更新量较低但仍有具体贡献；IronClaw 额外面临维护透明度问题。
- **本窗口静默：其余四个项目。** 单日静默不足以判断生命周期阶段。

### 快速迭代与质量巩固并非互斥

**Hermes、LobsterAI、NanoBot**呈现较明显的产品界面扩张信号；**OpenClaw、ZeroClaw**本期更突出恢复、配置契约、模块边界与安全治理；**CoPaw、NanoClaw**集中处理异常路径和执行连续性。这些只能说明当期工作重心，不能推出“已进入成熟稳定期”。

此外，展示样本中的最高 Issue 评论数仅 **3 条**，多数条目为 0–2 条，PR 评论数据普遍缺失。因而应区分：

> **代码活动密集 ≠ 社区讨论火热 ≠ 用户满意度高 ≠ 产品成熟。**

真正有助于评估成熟度的指标，应包括修复首次包含版本、恢复成功率、回归覆盖、响应时延和长期任务完成率；本期材料尚不足以横向量化这些指标。

## 7. 值得关注的趋势信号

### ① 竞争单元正在从“单轮回答”转向“完整任务生命周期”

拒绝、限流、断连、重启、上下文降级都可能破坏后续任务，而不是只造成一次失败。

**开发参考**：优先建立端到端恢复测试矩阵，覆盖“执行中断—重启—续跑—结果可见”，不要只验证正常路径。

### ② 多智能体首先是状态与权限问题，其次才是分工问题

记忆归属、Profile 路由、子任务结算、上游会话识别共同表明，增加 Agent 数量会放大隔离和一致性成本。

**开发参考**：将用户、Agent、会话、任务及工具调用身份显式分层，避免用单一全局 owner 或隐式上下文承担所有授权语义。

### ③ 协议兼容层正在成为可靠性的关键瓶颈

MCP、ACP、OpenAI 兼容服务的问题集中在错误分类、元数据持久化、退避和超时，而非请求格式本身。

**开发参考**：为适配器建立行为契约测试，特别验证重启续期、撤销授权、长响应、降级和配置生效。

### ④ 可观测性正在从运维功能变成产品基础能力

“显示 Working 但没有回复”“备份成功但缺文件”“工具调用被丢弃”都会损害结果可信度。

**开发参考**：让成功状态可验证、失败状态可操作；以调用 ID 串联执行、持久化、日志和 UI，并同步暴露成本与重试信息。

### ⑤ 跨端扩张会把后端一致性问题直接带到用户面前

桌面、手机、SSH 后端和多窗口协作，使版本兼容、会话迁移与同步冲突不再是边缘问题。

**开发参考**：推进客户端能力协商、接口版本识别和历史数据迁移验证，避免仅靠相同版本号判断兼容。

### ⑥ 治理透明度正在成为技术选型指标

IronClaw 的维护状态疑问，以及多项目“关闭但交付不明”的情况，说明外部用户不仅需要代码，还需要可预期的维护机制。

**开发参考**：建立 **Issue → PR → 修复提交 → 首个包含版本** 的追踪链，并明确安全响应和维护责任。

---

## 综合判断

**OpenClaw 在本期表现出较强的综合平台广度与开发活动优势，但也承担更高的系统复杂性和安全治理成本；Hermes 的主要观察点是 Desktop 核心链路稳定性，ZeroClaw 是配置契约与安全治理，LobsterAI 是跨端扩张后的会话和资源可靠性。**

对技术决策者而言，下一阶段最值得比较的不是功能清单或 PR 数量，而是三项能力：**异常后能否恢复、任务结果能否验证、安全边界能否解释并落实。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-10

项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)  
统计口径：所提供的过去 24 小时更新数据，包含 12 月 9 日至 10 日的记录。

> **数据说明**：PR 数据仅标注 `OPEN` / `CLOSED`，未提供合并标记；下文将关闭的 PR 称为“已关闭”，不等同于已合并或已上线。PR 评论数缺失，无法据此衡量讨论热度。

## 1. 今日速览

NanoBot 过去 24 小时共有 **4 条 Issue、9 条 PR 更新**，其中 3 条 PR 待处理、6 条已关闭，开发活动较活跃，但本期没有新版本发布。工作重心明显偏向 WebUI：9 条 PR 中有 7 条直接涉及界面体验，覆盖推理轨迹、主题组织、动效与图标等方面。稳定性风险主要集中在 **MCP OAuth 授权生命周期**和 **OpenAI 兼容网关的会话亲和性**，其中 OAuth 重启后刷新参数丢失已有[修复 PR #7106](https://github.com/HKUDS/nanobot/pull/7106)。整体呈现“界面持续打磨、协议兼容性问题待收敛”的状态；由于缺少合并、测试与评论数据，尚不能确认交付质量或社区讨论强度。

## 2. 项目进展

### 已关闭的重要 PR

| 方向 | PR 与状态 | 推进内容与实际意义 |
|---|---|---|
| 推理过程可视化 | [#7102：Git-History Trajectory](https://github.com/HKUDS/nanobot/pull/7102) · 已关闭 | 将盒状活动列表改为无边框轨迹视图，并以 Python 网关的并行批次信息为依据，旨在提升复杂 Agent 执行过程的可读性。 |
| 长周期任务管理 | [#7112：固定 Active topics](https://github.com/HKUDS/nanobot/pull/7112) · 已关闭 | 引入主题置顶机制，设计上可跨越 8 小时“最近查看”和 30 分钟“最近活跃”窗口，并跨网关重启、设备保持，服务于持续多日的任务。 |
| 布局一致性 | [#7114：统一 Reasoning Shell 宽度](https://github.com/HKUDS/nanobot/pull/7114) · 已关闭 | 移除旧宽度限制，使推理展示及相关文件区域与线程输入列对齐。 |
| 信息组织 | [#7109：区分独立主题与项目文件夹](https://github.com/HKUDS/nanobot/pull/7109) · 已关闭 | 独立主题以“Topics”和对话气泡呈现，减少“No project”文件夹造成的语义混淆。 |
| 交互与视觉完善 | [#7108：Motion 微交互](https://github.com/HKUDS/nanobot/pull/7108)、[#7101：聊天渠道内置图标](https://github.com/HKUDS/nanobot/pull/7101) · 均已关闭 | 分别推进界面动效及渠道识别体验；后者用现有图标替代部分渠道的双字母占位块。 |

**进展判断**：本期已关闭 PR 主要覆盖“看清执行过程、找回长期任务、识别主题与渠道”三类体验问题，属于较集中的产品易用性迭代，而非核心能力扩张。上述成果是否进入主分支，仍需核验各 PR 的合并记录。

### 仍在推进的工程工作

- [#7115：移除死代码与废弃资源](https://github.com/HKUDS/nanobot/pull/7115) · **待处理**。清理范围覆盖 Python 网关/核心、WebUI 和 TUI；作者声明不改变运行行为，潜在价值是降低维护成本，但仍需回归验证。

## 3. 社区热点

**本期无法可靠评选“评论最多”或“反应最多”的条目**：4 条 Issue 的评论与 👍 均为 0；全部 PR 的 👍 为 0，评论数未提供。以下为按议题集中度识别的关注方向，而非互动热度排名。

- **MCP OAuth 兼容性集中暴露**：同一贡献者提交了 [#7103：CIMD 支持](https://github.com/HKUDS/nanobot/issues/7103)、[#7104：刷新拒绝后的异常处理](https://github.com/HKUDS/nanobot/issues/7104)、[#7105：重启后刷新缺少 resource](https://github.com/HKUDS/nanobot/issues/7105)。背后诉求是让远程 MCP 连接在更严格的授权服务器、进程重启及令牌失效场景下仍可用。
- **WebUI 从展示优化走向任务管理**：[主题固定 #7112](https://github.com/HKUDS/nanobot/pull/7112)与[项目关注提示 #7110](https://github.com/HKUDS/nanobot/pull/7110)表明，界面正在围绕多项目、长周期任务的持续跟踪进行打磨。
- **兼容网关的会话边界**：[#7107](https://github.com/HKUDS/nanobot/issues/7107)关注不同对话在 Magpie 中被归入同一会话的问题，反映出本地会话隔离与上游网关会话识别之间需要保持一致。

## 4. Bug 与稳定性

以下按**潜在影响**排序；数据未提供官方严重等级，也未显示这些问题已被确认为回归。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| 高：授权恢复受阻 | [#7104：刷新被拒后抛出 `httpx.ResponseNotRead`](https://github.com/HKUDS/nanobot/issues/7104)。令牌端点返回 `invalid_grant` 等错误时，异常发生在清理已存令牌之前，可能阻断重新授权流程，并向用户暴露堆栈。 | Issue 开放；本期未见对应 fix PR。 |
| 高：重启后 MCP 连接可能失败 | [#7105：OAuth 刷新缺少 `resource`](https://github.com/HKUDS/nanobot/issues/7105)。进程重启后未保留受保护资源元数据，导致刷新请求可能被要求该参数的服务器拒绝。 | 已有 [fix PR #7106](https://github.com/HKUDS/nanobot/pull/7106)，仍开放。 |
| 中：上游会话归属异常 | [#7107：`x-session-affinity` 未按对话生成](https://github.com/HKUDS/nanobot/issues/7107)。不同 NanoBot 对话在 Magpie 中显示为同一会话，影响上游会话识别。 | Issue 开放；本期未见对应 fix PR。**尚无证据表明本地历史串线或发生数据泄露。** |
| 低：界面对齐问题 | [#7114：Reasoning Shell 宽度修正](https://github.com/HKUDS/nanobot/pull/7114)。旧宽度限制导致推理区域与线程列不对齐。 | 修复 PR 已关闭，是否合并待核验。 |

**建议回归重点**：围绕 [#7106](https://github.com/HKUDS/nanobot/pull/7106)验证“重启＋过期令牌＋强制 resource 参数”的组合场景；同时结合 [#7104](https://github.com/HKUDS/nanobot/issues/7104)测试授权撤销后能否正常清理令牌并引导重新授权。

## 5. 功能请求与路线图信号

| 需求 | 当前信号 | 后续判断 |
|---|---|---|
| 支持 CIMD URL，连接不开放动态注册的 MCP 授权服务器 | [Issue #7103](https://github.com/HKUDS/nanobot/issues/7103)指出，现有 MCP SDK 已支持 `client_metadata_url`，但 NanoBot 尚未提供相应入口。 | 具备依赖层能力基础；本期无对应 PR，尚不能判断进入下一版本。 |
| 更醒目的项目待关注状态 | [PR #7110](https://github.com/HKUDS/nanobot/pull/7110)拟在项目包含需关注会话时，使用半透明橙色文件夹，并覆盖桌面与移动端分组。 | 已有开放实现 PR，是较明确的候选增量，但仍待评审。 |
| 跨天任务主题固定 | [PR #7112](https://github.com/HKUDS/nanobot/pull/7112)已关闭，方案覆盖 TTL、重启和多设备保持。 | 有明确实现记录；需确认是否合并后，才能判断是否随下一版本交付。 |

此外，[OAuth 修复 #7106](https://github.com/HKUDS/nanobot/pull/7106)与[清理 PR #7115](https://github.com/HKUDS/nanobot/pull/7115)均处于开放状态，是短期工程推进的观察重点；以上不构成已确认路线图。

## 6. 用户反馈摘要

**本期没有 Issue 评论可供提炼**，以下仅依据问题正文，不代表社区共识或满意度调查。

- **需要“重启后仍能自动恢复”的 MCP 连接**：[#7105](https://github.com/HKUDS/nanobot/issues/7105)表明，用户场景不仅是首次授权成功，也包括令牌过期后的进程重启与自动续期。
- **需要可操作的失败恢复，而非异常堆栈**：[#7104](https://github.com/HKUDS/nanobot/issues/7104)反映授权被撤销后，用户期望重新授权提示，而不是底层 HTTP 读取错误。
- **需要对接不允许开放注册的服务**：[#7103](https://github.com/HKUDS/nanobot/issues/7103)体现了对更广泛 MCP 授权服务器兼容性的需求。
- **需要端到端一致的会话划分**：[#7107](https://github.com/HKUDS/nanobot/issues/7107)显示，即使 NanoBot 本地历史独立，上游网关中的会话呈现仍会影响用户体验和排查判断。

本期没有可验证的正向满意度反馈，不宜将功能 PR 的提交直接视为用户认可。

## 7. 待处理积压

**无法确认长期积压**：所给条目均创建于 12 月 9—10 日，缺少更早记录及维护者响应时间。以下仅是当前应跟进的开放事项。

| 待跟进项 | 维护建议 |
|---|---|
| [#7104：刷新失败后的恢复流程](https://github.com/HKUDS/nanobot/issues/7104) | 优先确认复现及异常处理路径，本期尚无对应修复 PR。 |
| [#7105](https://github.com/HKUDS/nanobot/issues/7105) / [#7106](https://github.com/HKUDS/nanobot/pull/7106)：resource 持久化 | 已有修复候选，重点推进评审、重启场景测试和最终交付确认。 |
| [#7107：会话亲和性](https://github.com/HKUDS/nanobot/issues/7107) | 明确亲和标识的生命周期，并验证多会话并发及网关兼容性。 |
| [#7103：CIMD 支持](https://github.com/HKUDS/nanobot/issues/7103) | 明确配置入口及与现有动态客户端注册流程的兼容策略。 |
| [#7110：项目关注提示](https://github.com/HKUDS/nanobot/pull/7110)、[#7115：代码清理](https://github.com/HKUDS/nanobot/pull/7115) | 分别关注桌面/移动端视觉回归，以及跨 Python、WebUI、TUI 清理后的行为一致性。 |

**总体健康度判断**：开发提交活跃、WebUI 迭代集中，且部分稳定性问题已出现修复候选；但 OAuth 失效恢复与重启持久化仍是当前较突出的可靠性风险。下一观察点应是 [#7106](https://github.com/HKUDS/nanobot/pull/7106)的处理结果，以及 [#7104](https://github.com/HKUDS/nanobot/issues/7104)、[#7107](https://github.com/HKUDS/nanobot/issues/7107)是否获得验证和修复响应。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-10｜观察窗口：过去 24 小时｜[项目仓库](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：本日报依据所提供的 50 条 Issue、50 条 PR 更新统计，以及其中展示的 30 条 Issue、20 条 PR 摘要。PR 的 `CLOSED` 不等同于已合并；评论正文、完整发布说明与其余条目未提供，相关结论将明确保留。

## 1. 今日速览

今日项目开发与反馈活动密集：过去 24 小时有 **50 条 Issue 更新、50 条 PR 更新，以及 2 个 Canary 构建发布**，显示较高的迭代活跃度，但不能仅凭更新量判断交付效率。[仓库动态](https://github.com/NousResearch/hermes-agent)

从可见样本看，反馈集中在 **Desktop 1.0.0 的消息渲染、会话组织、多 Profile 与远程后端一致性**；其中消息标识与渲染崩溃问题被标为 P1，应优先关注。[#167358](https://github.com/NousResearch/hermes-agent/issues/167358)

修复供给较及时：限流退避、Desktop 错误边界、跨设备提示缓存等问题已出现对应或相关 PR，但均仍处于待合并状态。[#167370](https://github.com/NousResearch/hermes-agent/pull/167370)、[#167359](https://github.com/NousResearch/hermes-agent/pull/167359)、[#167365](https://github.com/NousResearch/hermes-agent/pull/167365)

**健康度判断：开发活跃、修复方向明确，但短期稳定性压力较大。** 待合并 PR 达 44 条，且现有讨论深度有限，后续需要重点观察评审、合并和发布验证能否形成闭环。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls)

## 2. 版本发布

今日新增两个基于 v1.0.0 标识的 **Canary 构建**：

| 版本 | 时间（UTC，按标签） | 可确认内容 |
|---|---|---|
| [canary.20261210T065530Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261210T065530Z-v1.0.0) | 06:55:30 | 发布摘要包含 Hermes Desktop 下载区及 macOS Apple Silicon 下载项 |
| [canary.20261210T022429Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261210T022429Z-v1.0.0) | 02:24:29 | 同上，完整平台列表未展示 |

**更新内容与迁移判断：**
- 提供的发布说明被截断，**无法确认两个构建间的具体修复、破坏性变更或迁移要求**；不能将今日待合并 PR 视为已进入上述版本。[发布列表](https://github.com/NousResearch/hermes-agent/releases)
- 对远程 Desktop 用户，建议升级前备份配置及会话数据，并验证会话移动、编辑与历史聊天访问。已有用户报告客户端与后端均显示 v1.0.0，但仍出现接口不可用或旧聊天只读问题；这些是兼容性风险信号，**并非已确认的 Canary 回归**。[#167332](https://github.com/NousResearch/hermes-agent/issues/167332)、[#167322](https://github.com/NousResearch/hermes-agent/issues/167322)

## 3. 项目进展

### 已关闭条目：交付结果仍需核实

全量统计为 **6 条 PR 已合并或关闭**，但展示样本仅能确认以下 3 条为 `CLOSED`，无法据此认定已合并：

| PR | 工作内容 | 进展判断 |
|---|---|---|
| [#167346](https://github.com/NousResearch/hermes-agent/pull/167346) | 清理重复的 hosted-room 工作记录 SQL 模块，以及旧审批 shim 导入 | 属于技术债治理；若已合并，可降低重复实现与维护负担 |
| [#167348](https://github.com/NousResearch/hermes-agent/pull/167348)、[#167343](https://github.com/NousResearch/hermes-agent/pull/167343) | 自动格式化与 lint 修复 | 工作流既可能自动合并，也可能因 CI 或主分支变化而关闭，不能视为功能交付 |

两条 Issue 也已关闭：Desktop 分组管理问题 [#167298](https://github.com/NousResearch/hermes-agent/issues/167298)、Windows 托盘交互问题 [#167251](https://github.com/NousResearch/hermes-agent/issues/167251)。**关闭原因与是否随版本修复均未提供。**

### 待合并的重要推进

- **Agent 执行可靠性**：阻止超出既有检测窗口的重复工具调用循环，以及改善无头运行中的后台任务完成通知。前者报告过单轮 504 次终端调用，说明成本与失控执行治理正成为重点。[#167367](https://github.com/NousResearch/hermes-agent/pull/167367)、[#167342](https://github.com/NousResearch/hermes-agent/pull/167342)
- **个人助手记忆可靠性**：拟在明确要求写入记忆的回合移除 MoA 参考指导，避免模型采纳“没有记忆工具”的错误判断，导致信息未持久化。[#167372](https://github.com/NousResearch/hermes-agent/pull/167372)
- **编辑器集成生命周期**：拟将 ACP 编辑器 MCP 发现延迟到会话首轮，处理会话尚无查看者时的资源生命周期问题。[#167364](https://github.com/NousResearch/hermes-agent/pull/167364)

**整体推进幅度**：今日可确认的是修复方案和能力扩展持续进入评审队列；现有数据不足以量化已落地到主分支或正式版本的功能增量。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **1**，全部展示条目的 👍 均为 **0**；PR 评论字段为 `undefined`，不能进行可靠的热度排名。以下更适合视为“值得关注的反馈主题”，而非高热讨论。

| 主题 | 代表条目 | 背后诉求 |
|---|---|---|
| 消息完整性与渲染稳定性 | [#167358](https://github.com/NousResearch/hermes-agent/issues/167358)，1 评论 | 用户需要完整、稳定地查看 Agent 输出，而非部分回复、隐藏中间答案或渲染崩溃 |
| 多 Profile 的配置一致性 | [#167363](https://github.com/NousResearch/hermes-agent/issues/167363)、[#167282](https://github.com/NousResearch/hermes-agent/issues/167282)，各 1 评论 | 多 Agent 工作流需要同步 Provider，并正确显示各 Profile 的插件状态 |
| 并行会话与任务交接 | [#167312](https://github.com/NousResearch/hermes-agent/issues/167312)、[#167257](https://github.com/NousResearch/hermes-agent/issues/167257)，各 1 评论 | 用户希望从当前任务派生独立工作流，并在多个紧凑窗口中辨识任务 |
| 限流后的自动恢复 | [#167369](https://github.com/NousResearch/hermes-agent/issues/167369)，1 评论 | 用户期待指数退避真正累积，而非每轮重复试探受限主模型 |

## 5. Bug 与稳定性

以下按已有优先级标签及影响范围排序；症状和原因均来自报告，尚不代表维护者已复现。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **P1** | Desktop 使用位置参与消息标识，列表变化可能引发部分回复、答案隐藏及双重卸载崩溃。[#167358](https://github.com/NousResearch/hermes-agent/issues/167358) | 可见数据中无直接对应 PR；下项错误边界补丁不能视为完整修复 |
| **P2** | 持久化消息 ID 的 `useClientLookup` 错误未被根错误边界正确恢复，导致渲染崩溃。[#167355](https://github.com/NousResearch/hermes-agent/issues/167355) | **已有待合并 PR** [#167359](https://github.com/NousResearch/hermes-agent/pull/167359) |
| **P2** | Webapp 显示 Connected / Working，但会话历史找不到对应用户回合，也无回复或发送错误。[#167352](https://github.com/NousResearch/hermes-agent/issues/167352) | 未见对应修复；应优先排查消息是否进入持久化与执行链路 |
| **P2** | Profile 命名空间下的 Desktop 会话修改返回 `503 storage_unavailable`、`route mismatch`。[#167354](https://github.com/NousResearch/hermes-agent/issues/167354) | 未见对应修复 |
| **P2** | SSH 后端移动会话报未知方法；远程旧 `webui` 聊天全部只读。[#167332](https://github.com/NousResearch/hermes-agent/issues/167332)、[#167322](https://github.com/NousResearch/hermes-agent/issues/167322) | 未见对应修复，涉及远程兼容与迁移能力 |
| **P2** | 限流退避计数每轮重置；Gateway 回退后缓存 Agent 被驱逐，导致每条消息重试尚未恢复的主模型。[#167369](https://github.com/NousResearch/hermes-agent/issues/167369)、[#167360](https://github.com/NousResearch/hermes-agent/issues/167360) | 前者有 **待合并 PR** [#167370](https://github.com/NousResearch/hermes-agent/pull/167370)；后者未见直接修复 |
| **P2** | Docker 下 Google Workspace 刷新令牌后无法保存，后续调用持续失败；Windows 浏览器工具缺少 `cdp_use` 依赖。[#167371](https://github.com/NousResearch/hermes-agent/issues/167371)、[#167256](https://github.com/NousResearch/hermes-agent/issues/167256) | 均未见对应修复 |
| **P2／性能** | 跨设备切换破坏系统提示缓存前缀；ACP 每次模型调用新建会话且压缩阈值未应用；Profile 中间件阻塞事件循环。[#167327](https://github.com/NousResearch/hermes-agent/issues/167327)、[#167361](https://github.com/NousResearch/hermes-agent/issues/167361)、[#167326](https://github.com/NousResearch/hermes-agent/issues/167326) | 缓存前缀问题已有相关待合并 PR [#167365](https://github.com/NousResearch/hermes-agent/pull/167365)；其余未见直接修复 |

此外，Desktop 将中途长报告折叠隐藏，虽未必影响底层执行，却会削弱用户对任务结果的可见性与信任，应纳入消息完整性回归测试。[#167353](https://github.com/NousResearch/hermes-agent/issues/167353)

## 6. 功能请求与路线图信号

**已有实现 PR、较接近交付候选，但无版本承诺：**

- **运行中的成本可观测性**：为 CLI `stream-json` 输出持续 Token 累计，方便上层系统在长任务执行或中止前展示用量。[#167357](https://github.com/NousResearch/hermes-agent/pull/167357)
- **多 Agent 独立并行分工**：群聊成员基于同一消息独立执行，并按成员顺序汇总结果，强化协作型 Agent 场景。[#167356](https://github.com/NousResearch/hermes-agent/pull/167356)
- **Provider 与记忆生态扩展**：AMD Token Lab Provider、自托管 Palimpsest 记忆 Provider，以及 eventmem 更新均进入目录评审。[#167362](https://github.com/NousResearch/hermes-agent/pull/167362)、[#167351](https://github.com/NousResearch/hermes-agent/pull/167351)、[#167341](https://github.com/NousResearch/hermes-agent/pull/167341)

**需求明确、但可见数据中尚无对应实现 PR：**

- 独立 Desktop 会话交接、扁平 Recent chats 视图、紧凑窗口显示会话标题：指向更成熟的多任务工作台。[#167312](https://github.com/NousResearch/hermes-agent/issues/167312)、[#167334](https://github.com/NousResearch/hermes-agent/issues/167334)、[#167257](https://github.com/NousResearch/hermes-agent/issues/167257)
- Profile Provider 同步与创建时选择：指向多 Agent 配置管理能力。[#167363](https://github.com/NousResearch/hermes-agent/issues/167363)
- 路由执行结果可见、只读 reviewer 启动预检：指向执行透明度和操作前验证。[#167331](https://github.com/NousResearch/hermes-agent/issues/167331)、[#167337](https://github.com/NousResearch/hermes-agent/issues/167337)

## 7. 用户反馈摘要

**未提供评论正文，以下仅提炼 Issue 描述，不能作为评论共识或满意度调查。**

- **新界面获得明确肯定，但导航方式影响留存。** 有用户称赞重设计界面，同时因缺少扁平“最近聊天”视图而考虑回到 Classic，说明信息架构是实际使用阻力。[#167334](https://github.com/NousResearch/hermes-agent/issues/167334)
- **多窗口并行工作已是具体场景。** 用户会将多个 Agent 会话压缩到较窄窗口并排监控，因此会话标题不是装饰，而是任务识别需求。[#167257](https://github.com/NousResearch/hermes-agent/issues/167257)
- **远程、自托管用户更关心完整操作能力。** 聊天能列出但无法继续编辑、移动或修改，会阻断日常工作流。[#167322](https://github.com/NousResearch/hermes-agent/issues/167322)、[#167354](https://github.com/NousResearch/hermes-agent/issues/167354)
- **“看不见结果”与“任务失败”具有相近的体验成本。** 报告被折叠、路由结果不可查看，会让用户难以判断 Agent 是否真正完成工作。[#167353](https://github.com/NousResearch/hermes-agent/issues/167353)、[#167331](https://github.com/NousResearch/hermes-agent/issues/167331)

## 8. 待处理积压与维护提醒

**本批展示条目均为当日创建，缺少首次响应时间、历史评论与评审记录，无法识别“长期未响应”积压。** 当前只能确认 48 条 Issue 仍为新开／活跃、44 条 PR 待合并，不能据此判断处理超时。[Issues](https://github.com/NousResearch/hermes-agent/issues)、[PRs](https://github.com/NousResearch/hermes-agent/pulls)

建议维护者优先处理以下队列：

1. **为 P1 消息渲染问题建立明确修复关联**，区分消息身份根因与错误边界兜底，避免将局部恢复误判为彻底解决。[#167358](https://github.com/NousResearch/hermes-agent/issues/167358)、[#167359](https://github.com/NousResearch/hermes-agent/pull/167359)
2. **联合验证两条限流恢复路径**：计数重置补丁之外，还需覆盖 Gateway Agent 缓存生命周期。[#167369](https://github.com/NousResearch/hermes-agent/issues/167369)、[#167360](https://github.com/NousResearch/hermes-agent/issues/167360)
3. **建立远程会话兼容性测试矩阵**，覆盖 Profile 路由、SSH 方法可用性及历史 `webui` 会话迁移。[#167354](https://github.com/NousResearch/hermes-agent/issues/167354)、[#167332](https://github.com/NousResearch/hermes-agent/issues/167332)、[#167322](https://github.com/NousResearch/hermes-agent/issues/167322)
4. **补齐关闭与发布追踪**：明确已关闭条目的处理原因、修复提交及首次包含修复的版本，提升社区对交付状态的可验证性。[#167298](https://github.com/NousResearch/hermes-agent/issues/167298)、[#167251](https://github.com/NousResearch/hermes-agent/issues/167251)、[Releases](https://github.com/NousResearch/hermes-agent/releases)

**结论：今日最重要的信号不是新增能力数量，而是核心使用链路的可靠性修复能否尽快落地。** 消息完整性、限流恢复和远程会话一致性，将直接决定高活跃开发能否转化为用户可感知的质量提升。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-10**

> **数据口径**：本日报基于提供的 GitHub 快照，未额外核验仓库状态。项目地址标注为 [`qwibitai/nanoclaw`](https://github.com/qwibitai/nanoclaw)，但 PR 数据指向 `nanocoai/nanoclaw`，下文保留后者作为 PR 链接。部分记录更新时间为 12 月 9 日，沿用数据中的“过去 24 小时”统计口径。

## 1. 今日速览

NanoClaw 本期共有 **5 条 PR 更新，全部待合并**，无 Issue 更新、无 PR 合并或关闭，也无新版本发布。工作集中在两条主线：**Claude 拒绝响应后的会话恢复与回合终止处理**，以及 **Agent 加固镜像刷新**。其中 2 条为修复 PR，3 条为自动化镜像更新，整体呈现“维护活动持续、功能交付尚未落地”的状态。由于评论数缺失、所有 PR 的 👍 均为 0，目前无法据此判断社区讨论热度或维护者响应效率。  
相关：[修复 #4663](https://github.com/nanocoai/nanoclaw/pull/4663) · [修复 #4660](https://github.com/nanocoai/nanoclaw/pull/4660) · [镜像更新 #4662](https://github.com/nanocoai/nanoclaw/pull/4662)

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR，不能将以下候选改动视为已交付。**

| 方向 | 待合并进展 | 当前意义 |
|---|---|---|
| Claude 回合处理 | [#4663](https://github.com/nanocoai/nanoclaw/pull/4663)：正确结束拒绝响应回合，并将回合中途发送路由至 `send_message` | 修复拒绝结果被当作普通回复处理的异常路径 |
| Claude 会话恢复 | [#4660](https://github.com/nanocoai/nanoclaw/pull/4660)：安全保护拒绝后恢复聊天 | 减少会话持续异常、需要用户手动 `/clear` 的情况 |
| Agent 镜像维护 | [#4659](https://github.com/nanocoai/nanoclaw/pull/4659)、[#4661](https://github.com/nanocoai/nanoclaw/pull/4661)、[#4662](https://github.com/nanocoai/nanoclaw/pull/4662)：更新 `v2026.11.0` 对应的加固镜像 | 提供新的镜像摘要候选；摘要未披露具体加固内容 |

**进展判断**：本期主要推进了稳定性修复方案与部署制品更新，尚无可确认的已交付增量。

## 3. 社区热点

现有数据**无法按评论量评选最热讨论**：评论字段均为 `undefined`，不能当作零评论；👍 均为 0，也没有明显反应量差异。按问题影响和主题集中度，值得关注的是：

- **Claude 拒绝响应后的交互连续性**：[#4660](https://github.com/nanocoai/nanoclaw/pull/4660) 与 [#4663](https://github.com/nanocoai/nanoclaw/pull/4663) 分别涉及跨回合会话恢复和当前回合收尾。两条 PR 共同反映出一项维护诉求：拒绝响应应成为可恢复、可正常结束的状态，而非破坏后续聊天的异常。
- **镜像自动刷新频率较高**：3 条机器人 PR 均为同一基础版本提供不同时间戳的加固镜像。它们体现了自动化维护活动，但不能据此认定存在已披露安全漏洞。相关：[最新候选 #4662](https://github.com/nanocoai/nanoclaw/pull/4662)。

## 4. Bug 与稳定性

本期没有新增 Bug Issue，以下问题来自 PR 描述。**严重程度为基于摘要的相对评估，并非维护者正式分级。**

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：会话持续受损** | 安全保护拒绝后的交互残留在历史中，Claude Code 会话持续使用 fallback 模型；据 PR 描述，用户可能需要 `/clear` 才能恢复，影响后续聊天连续性 | 已有 fix PR，**待合并**：[ #4660](https://github.com/nanocoai/nanoclaw/pull/4660) |
| **中：拒绝回合收尾异常** | `stop_reason: "refusal"` 的空文本或部分文本被当作普通结果传递，轮询逻辑将其视为未送达回复，可能触发后续催促逻辑；摘要涉及无 fallback 或 fallback 同样拒绝的场景 | 已有 fix PR，**待合并**：[ #4663](https://github.com/nanocoai/nanoclaw/pull/4663) |

尚无数据可确认上述问题的影响范围、引入版本或回归测试覆盖情况，也没有已提供的崩溃报告。

## 5. 功能请求与路线图信号

- **未观察到新的明确功能请求**：本期无 Issue 更新，所列人工 PR 均以修复为主。不能据此推断完整路线图。[项目入口](https://github.com/qwibitai/nanoclaw)
- **近期候选方向是会话韧性提升**：两条修复 PR 表明，拒绝响应后的正常收尾、恢复和消息发送路径是当前关注点；可能成为后续版本的稳定性改进，但尚无合并或发布承诺。[#4660](https://github.com/nanocoai/nanoclaw/pull/4660) · [#4663](https://github.com/nanocoai/nanoclaw/pull/4663)
- **镜像维护与应用版本发布需区分**：`v2026.11.0-20261209T2231` 在数据中是加固镜像标记，并非本期新 Release。[#4662](https://github.com/nanocoai/nanoclaw/pull/4662)

## 6. 用户反馈摘要

**本期没有 Issue 评论可供提炼，无法提供直接用户评价或满意度结论。** 仅从修复作者的问题描述，可提炼出两类使用痛点：

- **连续聊天容易被单次拒绝打断**：需要手动 `/clear` 会增加恢复成本，也可能打断既有上下文。此结论来自 PR 描述，不代表已统计的普遍用户反馈。[#4660](https://github.com/nanocoai/nanoclaw/pull/4660)
- **拒绝后的消息状态不够清晰**：空回复、部分回复与未送达状态混淆，会影响助手交互的可预期性。[#4663](https://github.com/nanocoai/nanoclaw/pull/4663)

## 7. 待处理积压

本批 PR 均创建于 **12 月 9—10 日**，且缺少评论与评审记录，**没有证据认定存在长期未响应积压**。建议维护者优先关注：

1. **协调两条拒绝处理修复的覆盖边界**：确认会话恢复与回合收尾逻辑是否互补，并补充无 fallback、fallback 同样拒绝、后续继续聊天等测试。[#4660](https://github.com/nanocoai/nanoclaw/pull/4660) · [#4663](https://github.com/nanocoai/nanoclaw/pull/4663)
2. **确认镜像更新的取舍关系**：3 条 PR 指向同一基础版本、不同镜像摘要，应确认是否由最新候选取代早先候选，避免重复评审或误合并。[#4659](https://github.com/nanocoai/nanoclaw/pull/4659) · [#4661](https://github.com/nanocoai/nanoclaw/pull/4661) · [#4662](https://github.com/nanocoai/nanoclaw/pull/4662)

**健康度结论**：项目保持维护活动，且核心交互稳定性问题已有修复候选；但本期尚无合并和发布成果。后续应重点跟踪修复能否完成评审、测试与交付，而非仅以 PR 数量衡量进展。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报
**日期：2026-12-10**  
**项目：**[nearai/ironclaw](https://github.com/nearai/ironclaw)  
**统计范围：**所提供的过去 24 小时 GitHub 更新数据；不代表仓库完整历史或全部积压。

## 1. 今日速览

今日记录到 **1 条新开 Issue、1 条新开 PR，未记录到 PR 合并/关闭，也没有新版本发布**，可见活动量较低。社区新增的主要关切是开源维护是否仍在持续，但目前仅有用户提出疑问，不能据此认定项目已停止维护。技术侧出现一项 MiniMax 模型发现功能修复，表明仍有贡献者提交针对性改进，但尚未形成已合并交付。综合来看，项目当前呈现“**有贡献输入、交付进展有限、维护状态待澄清**”的健康度信号。  
相关：[维护状态讨论 #8177](https://github.com/nearai/ironclaw/issues/8177) · [MiniMax 修复 PR #8178](https://github.com/nearai/ironclaw/pull/8178)

## 2. 项目进展

### 暂无已合并成果，新增一项模型配置修复

今日数据中没有已合并或已关闭的重要 PR，因此**无法确认有新功能或修复进入主分支**。

新增待合并的 [PR #8178：fix(llm): enable MiniMax model discovery in settings](https://github.com/nearai/ironclaw/pull/8178)，拟为内置 MiniMax 提供商启用设置页中的 **“Fetch models”** 控件：

- **现有问题：**注册信息表明不支持模型发现时，设置页会隐藏该控件。
- **修复依据：**PR 作者指出，MiniMax 提供 OpenAI 兼容的模型列表接口，IronClaw 已有对应适配器。
- **预期价值：**让用户可通过设置页获取可选模型，改善 MiniMax 接入体验。
- **当前阶段：**仍为 Open；合并、测试和发布状态均未得到确认。

**进展判断：**今日推进主要停留在修复提案阶段，尚无可确认的发布级增量。

## 3. 社区热点

### 开源维护连续性受到质疑

[Issue #8177：Did NEAR.com Kill the opensource maintenance of ironclaw ?](https://github.com/nearai/ironclaw/issues/8177) 是今日唯一新增 Issue，作者 Westixy 对项目维护状态提出疑问。

其摘要列出的观察包括：

- `main` 分支最近提交日期为 **2026-09-10**；
- 最近版本为 **ironclaw-v1.4.1，发布于 2026-09-29**。

**这些信息来自 Issue 作者陈述，未在本次数据中独立核验。** 标题提到 NEAR.com，但所给材料不足以证明其与维护活动变化存在因果关系。

背后的核心诉求是确认：项目是否仍被维护、贡献是否会被处理，以及用户能否继续依赖其后续更新。该 Issue 当前 **0 评论、0 👍**，尚未形成讨论热度；它的重要性主要在于项目健康度，而非互动规模。

另一个技术议题是 [MiniMax 模型发现 PR #8178](https://github.com/nearai/ironclaw/pull/8178)，当前 **0 👍**，评论数缺失，无法判断讨论活跃程度。

## 4. Bug 与稳定性

| 严重程度 | 问题与影响 | 修复状态 |
|---|---|---|
| 低：功能可用性问题 | MiniMax 设置页可能隐藏“Fetch models”，导致用户无法通过该入口获取模型列表。现有摘要未显示会影响已配置模型的推理调用。 | 已有 [fix PR #8178](https://github.com/nearai/ironclaw/pull/8178)，尚未合并 |

本次数据未报告崩溃、数据丢失、安全漏洞或严重回归；这仅表示**今日样本中未出现相关报告**，不代表项目不存在此类问题。

## 5. 功能请求与路线图信号

- **MiniMax 模型发现能力补齐：**[PR #8178](https://github.com/nearai/ironclaw/pull/8178) 是当前最明确的短期功能信号，更接近现有集成的能力修复，而非新增提供商。由于已有具体 PR，其实现路径比纯需求讨论更清晰；但缺少维护者反馈、测试结果和发布计划，**不能确认会进入下一版本**。
- **维护透明度需求：**[Issue #8177](https://github.com/nearai/ironclaw/issues/8177) 反映出社区需要清晰的维护状态与后续安排说明。这是治理和沟通层面的需求，并非已确认的产品路线图事项。

## 6. 用户反馈摘要

今日没有可供提炼的 Issue 评论：[Issue #8177](https://github.com/nearai/ironclaw/issues/8177) 评论数为 0，因此以下结论仅来自 Issue 正文与 PR 摘要：

- **信任与长期使用顾虑：**Issue 作者关注公开开发活动是否持续，体现出对项目可持续维护的担忧，而非针对具体功能表达不满。
- **模型接入体验痛点：**[PR #8178](https://github.com/nearai/ironclaw/pull/8178) 指向 MiniMax 模型配置流程中的功能缺口；这是贡献者描述的使用问题，尚无更多用户反馈交叉验证。
- **满意度证据不足：**目前不能据此概括社区整体满意或不满意，也不能判断受影响用户规模。

## 7. 待处理积压与维护建议

**本次数据未提供可确认的长期未响应 Issue 或 PR。** 今日两条记录均为当日创建，不应将其计入长期积压。

建议维护者优先关注：

1. **回应维护状态疑问。** 在 [Issue #8177](https://github.com/nearai/ironclaw/issues/8177) 中说明维护责任、当前开发节奏及可公开的后续安排，减少信息缺口带来的信任风险。
2. **为具体修复建立审查反馈。** 对 [PR #8178](https://github.com/nearai/ironclaw/pull/8178) 确认 MiniMax 模型列表兼容性、凭据要求及设置页行为，并明确是否接受该修复。

**健康度结论：**今日有外部贡献输入，但未见合并或发布输出。维护连续性的疑问值得优先回应；不过，仅凭当前有限数据，仍不足以判定项目已停止维护。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期：2026-12-10** · [GitHub 仓库](https://github.com/netease-youdao/LobsterAI)

> 统计依据为所提供的过去 24 小时数据，包含部分 12 月 9 日记录。PR 的 `CLOSED` 状态不能单独证明已合并；以下统一称为“已关闭”，功能是否进入主分支或正式版本仍需核验。PR 评论数未提供，不能据此判断讨论热度。

## 1. 今日速览

过去 24 小时，项目有 **2 条 Issue、13 条 PR 更新**，其中 11 条 PR 已关闭、2 条仍开放，代码协作活跃度较高。主要推进方向是 Android/iOS 移动端、远程同步与多智能体执行状态管理，另有一个涉及 55 个 PR、113 次提交的发布分支整合 PR 关闭。稳定性方面，新增的会话永久阻塞与主进程内存暴涨报告均影响核心对话连续性，是当前最值得关注的风险。**今日没有新 Release**，现有数据也不足以确认这些变更已交付给正式版用户。

相关记录：[移动端 #3351](https://github.com/netease-youdao/LobsterAI/pull/3351) · [分支整合 #3354](https://github.com/netease-youdao/LobsterAI/pull/3354) · [会话阻塞 #3358](https://github.com/netease-youdao/LobsterAI/issues/3358) · [内存异常 #3364](https://github.com/netease-youdao/LobsterAI/issues/3364)

## 2. 项目进展

### 移动端：从客户端接入推进到权益展示一致性

- **Android/iOS 应用及配套修复**：新增双端应用的 [#3351](https://github.com/netease-youdao/LobsterAI/pull/3351) 已关闭；随后 Android [#3355](https://github.com/netease-youdao/LobsterAI/pull/3355)、iOS [#3352](https://github.com/netease-youdao/LobsterAI/pull/3352) 跟进产物占位符及避免重复会话刷新等问题。摘要信息有限，尚不能判断客户端功能完整度或发布状态。
- **订阅权益服务端驱动**：[#3359](https://github.com/netease-youdao/LobsterAI/pull/3359) 将个人月订阅权益展示与服务端规则对齐，减少活动和额度文案调整对移动端发版的依赖；[#3363](https://github.com/netease-youdao/LobsterAI/pull/3363) 进一步统一移动端与 Portal 的有效期、签到文案。两项 PR 均已关闭。

**进展判断：**移动端工作已覆盖客户端、同步展示和订阅信息一致性，而非仅新增应用入口。

### 远程执行与同步：加强状态管理、降低非必要错误干扰

- **子智能体状态拆分**：[#3361](https://github.com/netease-youdao/LobsterAI/pull/3361) 将活跃子任务、排队结算和排队转发分别跟踪，处理子任务被再次唤醒时的结算保留问题，涉及多智能体执行正确性。
- **同步错误隔离**：[#3353](https://github.com/netease-youdao/LobsterAI/pull/3353) 为部分不可操作的本地同步错误增加会话级退避，并加强显示健康度处理；[#3356](https://github.com/netease-youdao/LobsterAI/pull/3356) 简化云同步设置中的状态和后台错误展示。
- **协作会话与媒体处理**：[#3350](https://github.com/netease-youdao/LobsterAI/pull/3350) 涉及分叉会话标题、侧聊提升、媒体引用规范化及远程同步加固。上述 PR 均已关闭。

**进展判断：**可靠性治理覆盖面较广，但“减少错误展示”不等于“消除底层故障”，仍需结合新增 Bug 验证实际效果。

### 更新体验与分支整合

- [#3362](https://github.com/netease-youdao/LobsterAI/pull/3362) 已关闭，重设计安装阻塞面板，改进进度、更新说明展示，并支持减少动态效果偏好。
- [#3354](https://github.com/netease-youdao/LobsterAI/pull/3354) 已关闭，目标是将 `release/2026.12.4` 整合到 `main`，摘要称包含 **55 个 PR、113 次提交**。这是较大的集成批次，但不能将其视为今日新增工作量，也不能据此认定已有新版本发布。

## 3. 社区热点

| 话题 | 可见热度 | 诉求分析 |
|---|---|---|
| [#3358 会话被 pending recovery 锁死](https://github.com/netease-youdao/LobsterAI/issues/3358) | **2 条评论、0 👍**，是已提供 Issue 中讨论最多的一条 | 用户需要任务恢复流程有明确终态、超时兜底和可操作的解锁路径，不能长期阻断后续输入。 |
| [#3364 内存暴涨、mux 断连与 turn 中断](https://github.com/netease-youdao/LobsterAI/issues/3364) | **0 条评论、0 👍** | 关注点是持续运行时的资源占用和任务连续性，而不只是界面体验。 |

两条 Issue 均来自同一位报告者，样本较集中，尚不能推断为普遍故障。PR 评论数缺失，无法可靠评选“讨论最热 PR”；所有所列记录的 👍 均为 0，也没有明显的反应热度差异。

## 4. Bug 与稳定性

以下严重程度为基于影响的分析分级，并非维护者官方标注。

| 优先级 | 问题与影响 | 当前状态 / Fix PR |
|---|---|---|
| **高：核心会话不可用** | [#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)：报告称会话首条消息后持续被 `pending recovery` 拒绝，run 卡在 `reconciling`，重启客户端无效。涉及 2026.12.9 / dsh 运行时。 | **OPEN**；所给数据中未见明确对应的 fix PR。 |
| **高：资源异常并中断任务** | [#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)：主进程 RSS 约 10 分钟从 **238.7MB 增至 6899.4MB**，峰值 **7889.7MB**；伴随 **11 次** mux `1006` 断连及进行中的 turn 中断。报告称重启后症状消失。 | **OPEN**；所给数据中未见明确对应的 fix PR。内存、断连和中断同时发生，但因果关系尚未确认。 |
| **中：编辑任务可能扩大执行范围** | [#3360](https://github.com/netease-youdao/LobsterAI/pull/3360)：即便只修改标题，也可能丢失原 Cron 约束；修复方案保留月份、显式时区及特定小时规则中的星期限制。 | **Fix PR 已开放，待合并**；未提供对应 Issue。 |

**维护建议：**优先为会话恢复状态补充超时与解锁验证，并采集内存异常时的堆信息及 mux 生命周期日志。[#3361](https://github.com/netease-youdao/LobsterAI/pull/3361) 虽涉及远程 turn 状态，但没有证据表明它已修复上述两项新报告。

## 5. 功能请求与路线图信号

今日两条 Issue 均为 Bug，**没有明确的新功能请求**。从 PR 可以观察到以下方向：

- **BYOK 模型扩展**：[#3357](https://github.com/netease-youdao/LobsterAI/pull/3357) 仍开放，拟加入 MiniMax M4，并为已有配置提供增量迁移。PR 描述的配置包括图像、视频、思考能力，以及 1M token 上下文和 262,144 token 输出上限；这些是拟登记的能力信息，不代表已完成实际效果验证。
- **定时任务语义保真**：[#3360](https://github.com/netease-youdao/LobsterAI/pull/3360) 已有修复实现，是后续版本可关注的候选项，但尚无合并或发布日期承诺。
- **跨端与服务端配置协同**：[#3359](https://github.com/netease-youdao/LobsterAI/pull/3359)、[#3363](https://github.com/netease-youdao/LobsterAI/pull/3363) 显示项目正减少移动端与网页端权益展示差异。该方向有代码活动支撑，但不应视为官方路线图承诺。

## 6. 用户反馈摘要

> 未提供 Issue 评论正文，以下仅提炼报告正文中的用户体验，不推测评论立场或满意度。

- **恢复流程缺乏可用出口**：[#3358](https://github.com/netease-youdao/LobsterAI/issues/3358) 中，用户被提示稍后重试或新建任务，但原会话重启后仍无法继续。核心痛点是既有会话的连续性，以及异常状态下的可恢复性。
- **长时间运行可靠性不足**：[#3364](https://github.com/netease-youdao/LobsterAI/issues/3364) 描述资源占用、连接异常和任务中断同时出现；重启虽能临时恢复，却会打断工作流。
- **暂无正向满意度证据**：所给材料没有明确表扬或满意度反馈，不能仅凭 PR 活跃就判断用户体验已改善。

## 7. 待处理积压

**本批数据不足以识别长期未响应积压**：开放条目均创建于 12 月 9—10 日，且缺少维护者回复内容与更长历史窗口。

近期建议跟踪：

1. **高影响 Bug 的维护者确认与修复关联**：[会话锁死 #3358](https://github.com/netease-youdao/LobsterAI/issues/3358)、[内存异常 #3364](https://github.com/netease-youdao/LobsterAI/issues/3364)。重点确认复现条件、受影响范围及临时规避措施。
2. **影响执行正确性的待审修复**：[Cron 约束保留 #3360](https://github.com/netease-youdao/LobsterAI/pull/3360)。建议重点验证“仅改标题”和复杂规则往返编辑。
3. **模型目录扩展的兼容性验证**：[MiniMax M4 #3357](https://github.com/netease-youdao/LobsterAI/pull/3357)。关注已有配置迁移、能力声明与实际接口行为是否一致。

**总体健康度判断：代码推进活跃，跨端建设明显；但核心会话恢复与资源稳定性存在高影响风险。下一观察重点应是这两项 Bug 是否获得明确诊断、修复关联与回归验证，而非仅看关闭 PR 数量。**

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-12-10

## 1. 今日速览

过去 24 小时，Moltis 仅有 **1 条 PR 更新**，没有 Issue 更新、新版本发布或 PR 合并/关闭记录，整体活跃度偏低。今日开发焦点是为工具生命周期 Hook 增加 `tool_call_id`，以增强不同阶段事件之间的关联能力。该变更仍处于待合并状态，因此目前体现为功能提案进展，而非已交付成果。现有数据不足以判断维护响应速度或整体稳定性是否发生变化。  
来源：[项目仓库](https://github.com/moltis-org/moltis) · [PR #1357](https://github.com/moltis-org/moltis/pull/1357)

## 2. 项目进展

### 工具生命周期 Hook 的调用标识支持进入 PR 阶段

今日没有合并或关闭的重要 PR；新增进展集中于以下待审变更：

- **[PR #1357 — feat(hooks): include tool_call_id in tool lifecycle hook payloads](https://github.com/moltis-org/moltis/pull/1357)**
  - **作者与状态**：`kodespire`，今日创建并更新，当前为 **OPEN**。
  - **变更范围**：在 `crates/common/src/hooks.rs` 中，为以下三类 Hook Payload 增加可选字段 `tool_call_id: Option<String>`：
    - `HookPayload::BeforeToolCall`
    - `HookPayload::AfterToolCall`
    - `HookPayload::ToolResultPersist`
  - **兼容性设计**：字段使用 `#[serde(default, skip_serializing_if = "Option::is_none")]`，缺失时按默认值处理，为空时不输出，体现出尽量保持序列化兼容性的增量设计。
  - **实际价值**：有助于 Hook 消费方将调用前、调用后及结果持久化事件关联到同一次工具调用，改善日志追踪与外部集成的可观测性。
  - **交付判断**：目前仅进入待合并阶段；完整字段填充逻辑、测试覆盖和最终兼容性仍需查看完整 diff 与评审结果，不能据摘要认定已经全部落实。

## 3. 社区热点

### 唯一可见活动：工具调用事件的关联能力

**[PR #1357](https://github.com/moltis-org/moltis/pull/1357)** 是今日唯一更新条目，关联需求为 **[Issue #1254](https://github.com/moltis-org/moltis/issues/1254)**。

- **热度数据**：👍 为 **0**；评论数为 `undefined`，应视为**数据缺失**，不能解释为零评论。
- **背后诉求**：从 PR 设计看，主要需求是在工具生命周期各阶段提供一致的调用标识，方便集成方追踪事件链路。
- **热度判断**：它是今日唯一可观察的开发焦点，但没有足够互动数据证明其属于社区高热度话题。

## 4. Bug 与稳定性

今日数据中**没有新增或更新的 Bug、崩溃、回归报告**，因此不存在可据此按严重程度排列的问题清单。这仅表示本次数据窗口未观察到相关报告，不代表项目没有未解决缺陷。

| 相关事项 | 严重程度 | Fix PR 状态 |
|---|---|---|
| 工具生命周期 Hook 增加调用标识，关联 [Issue #1254](https://github.com/moltis-org/moltis/issues/1254) | 无法判断：未提供 Issue 正文，不能确认其属于缺陷还是能力增强 | 有关联的 [PR #1357](https://github.com/moltis-org/moltis/pull/1357)，尚未合并 |

## 5. 功能请求与路线图信号

### Hook 可观测性与集成能力增强

[PR #1357](https://github.com/moltis-org/moltis/pull/1357) 表明，当前有贡献者推动工具生命周期事件的标识补全。该能力可为日志关联、调用链追踪、Hook 扩展等场景提供基础支持，但这些属于基于变更内容的用途分析，并非已确认的官方路线图。

- **需求来源**：PR 标注 `Fixes #1254`，说明已有对应的 [Issue #1254](https://github.com/moltis-org/moltis/issues/1254)。
- **下一版本可能性**：已有实现 PR，比单纯需求讨论更接近交付；但尚无合并记录、里程碑或发布计划，**不能确认会进入下一版本**。
- **兼容性信号**：可选字段及默认反序列化设计有利于渐进接入；严格校验字段或直接使用相关 Rust 类型的下游，仍需结合完整变更验证影响。

## 6. 用户反馈摘要

本次没有提供 Issue 评论正文，**无法提炼可验证的真实用户评价、满意度或具体使用案例**。

从 [PR #1357](https://github.com/moltis-org/moltis/pull/1357) 及其关联的 [Issue #1254](https://github.com/moltis-org/moltis/issues/1254) 只能识别出一项间接需求信号：工具事件消费者可能需要更明确地关联同一次调用的不同生命周期事件。该判断来自技术变更方向，不应视为用户原话或已确认的普遍痛点。

## 7. 待处理积压

现有数据**无法识别长期未响应的重要 Issue 或 PR**：唯一列出的 PR 为今日创建，不构成长期积压；关联 Issue 的创建时间、历史讨论和维护响应情况均未提供。

建议维护者关注：

- **[PR #1357](https://github.com/moltis-org/moltis/pull/1357)**：评审时重点检查三类 Payload 的字段填充是否完整、缺失字段的兼容行为，以及跨生命周期事件的 ID 一致性测试。
- **[Issue #1254](https://github.com/moltis-org/moltis/issues/1254)**：核对原始验收需求与 PR 实现范围，确认合并后是否足以关闭该问题。

---

**健康度结论**：今日呈现“低活动量、单点增强推进”的状态。可见变更关注兼容性，但没有合并交付或发布成果；评论与历史响应数据不足，暂不宜据此对社区参与度、维护效率或长期积压风险作出强判断。  
参考：[PR #1357](https://github.com/moltis-org/moltis/pull/1357)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报｜2026-12-10

> **数据口径**：本日报依据所提供的近24小时更新清单编写。项目名称沿用 CoPaw，但数据中的仓库链接、版本及源码名称为 QwenPaw，以下条目链接均按所给仓库路径构造。部分记录的更新时间为 12 月 9 日，因缺少时区和采集窗口信息，统一作为本次观察窗口内动态分析。

## 1. 今日速览

今日更新 **12 条 Issue、9 条 PR**，其中 8 条 PR 仍待合并、1 条已关闭，未提供可确认的新合并记录，也没有新版本发布。活动主要集中在**模型兼容性、会话可靠性、安全边界及 Windows 开发体验**，另有 Creator 视频与媒体能力扩展提案。两个直接影响智能体执行的问题——视频输入拒绝导致会话卡住、恢复出的工具调用 ID 重复——均已出现对应修复 PR，但尚未合并。整体看，社区问题发现与补丁响应较积极，交付成果仍待验证；当前主要健康风险是静默失败、错误分类与认证异常处理，而非已确认的大规模服务中断。

## 2. 项目进展

### 唯一关闭的 PR：聊天步骤组样式修复，不能视为已交付

- **[PR #9177：保持聊天步骤组标题全宽](https://github.com/agentscope-ai/QwenPaw/pull/9177)**  
  拟统一展开、折叠状态下的标题宽度、边框及左侧对齐，并增加 Chromium 回归检查。该 PR 当前为 **CLOSED**，带有 `Close-and-review-later` 标签；数据未标明已合并，因此不能将其计入已落地修复。

### 待合并队列中的关键进展

| 方向 | 进展与价值 | 当前状态 |
|---|---|---|
| 多模态容错 | [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) 识别 `video_not_available` 的 403 错误，触发移除视频后的降级重试 | OPEN；明确修复 #9183 |
| 工具执行可靠性 | [#9182](https://github.com/agentscope-ai/QwenPaw/pull/9182) 为从文本标签恢复的工具调用分配唯一 ID，避免后续调用被丢弃 | OPEN；明确修复 #9180 |
| 认证安全 | [#9174](https://github.com/agentscope-ai/QwenPaw/pull/9174) 在 `auth.json` 加载异常时拒绝放行，并采用原子写入 | OPEN |
| 聊天交互 | [#9187](https://github.com/agentscope-ai/QwenPaw/pull/9187) 稳定连续发送、流式响应、待处理 steer 输入及分页历史中的消息导航 | OPEN |
| Windows 附件 | [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) 返回标准 Windows 路径，避免扩展路径中的 `?` 干扰预览 URL | OPEN；关联 #8967 |

**推进程度判断**：今日取得的是“修复方案进入审查队列”的进展，尚缺合并与发布证据，不宜将待合并补丁描述为用户已可获得的修复。

## 3. 社区热点

本次清单中 Issue 评论数仅为 **1–2 条**，所有条目 👍 均为 **0**；PR 评论数为 `undefined`，不能按零评论处理，也无法据此排名。

- **备份成功状态可信度：[Issue #9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)，2 条评论**  
  staging worker 未能写入工作区文件后，备份仍可能继续并报告成功。背后的核心诉求不是“备份能否启动”，而是**成功结果是否足以证明数据完整**。

- **Windows 贡献门槛：[Issue #9178](https://github.com/agentscope-ai/QwenPaw/issues/9178)，2 条评论**  
  两个单元测试依赖符号链接创建权限，普通 Windows 开发环境可能在 fixture 阶段即失败。诉求是降低环境权限依赖，让测试失败真正反映产品行为。

- **视频错误恢复形成快速响应链：[Issue #9183](https://github.com/agentscope-ai/QwenPaw/issues/9183) → [PR #9186](https://github.com/agentscope-ai/QwenPaw/pull/9186)**  
  Issue 为 1 条评论，对应 PR 带有首次贡献者标签。虽然讨论量有限，但体现了社区围绕明确复现问题快速提供小范围补丁的能力。

- **MCP 权限配置效率：[Issue #9191](https://github.com/agentscope-ai/QwenPaw/issues/9191)，1 条评论**  
  每切换一次工具权限面板就关闭，迫使用户重复打开并滚动定位。反映出多工具场景下，用户需要连续配置而非单次操作式界面。

## 4. Bug 与稳定性

以下按**潜在影响与恢复难度**排序，为日报分析优先级，不代表项目官方严重性评级。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高：数据完整性** | [#9184 备份缺文件仍可能报成功](https://github.com/agentscope-ai/QwenPaw/issues/9184)：存在误判备份可恢复性的风险 | 清单中无对应 fix PR |
| **高：会话阻断** | [#9183 视频拒绝未触发降级](https://github.com/agentscope-ai/QwenPaw/issues/9183)：提供商返回 403 后，后续轮次持续重放含视频的上下文，导致会话卡住 | [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) 待合并 |
| **高：执行结果缺失** | [#9180 恢复的工具调用 ID 重复](https://github.com/agentscope-ai/QwenPaw/issues/9180)：多个调用均被赋予 `text_call_0`，首个之后的调用被丢弃 | [#9182](https://github.com/agentscope-ai/QwenPaw/pull/9182) 待合并 |
| **中高：通道静默失败** | [#9172 QQ 附件下载失败被吞掉](https://github.com/agentscope-ai/QwenPaw/issues/9172)：图片未落盘、消息正文为空且缺少日志，用户难以判断机器人为何不响应 | 清单中无对应 fix PR |
| **中高：错误分类与恢复** | [#9181 本地服务内存不足被误报为上下文超限](https://github.com/agentscope-ai/QwenPaw/issues/9181)：瞬时资源不足未进入重试路径 | 清单中无对应 fix PR |
| **中：定时任务兼容性** | [#9188 本地开始时间配 UTC 截止时间被拒绝](https://github.com/agentscope-ai/QwenPaw/issues/9188)：影响 repeat-until 调度配置 | 清单中无对应 fix PR |
| **中：测试环境兼容性** | [#9178 Windows 测试要求符号链接权限](https://github.com/agentscope-ai/QwenPaw/issues/9178)：两个测试在准备阶段触发 `WinError 1314` | 清单中无对应 fix PR |
| **中：静态检查阻塞** | [#9176 Windows shutdown 路径 mypy 报错](https://github.com/agentscope-ai/QwenPaw/issues/9176)：父进程 PID 的 `int \| None` 类型收窄导致三处参数类型错误 | 清单中无对应 fix PR |
| **中低：测试不稳定** | [#9175 键盘滚动 smoke test 断言过早](https://github.com/agentscope-ai/QwenPaw/issues/9175)：聊天历史挂载前即检查视口，可能造成不稳定失败 | 清单中无对应 fix PR |
| **中低：界面一致性** | [#9173 工具调用与折叠步骤 UI 不一致](https://github.com/agentscope-ai/QwenPaw/issues/9173)：影响聊天过程信息展示 | 相近修复 [#9177](https://github.com/agentscope-ai/QwenPaw/pull/9177) 已关闭；未确认合并或完整覆盖 |

### 需单独关注的安全信号

- **[PR #9174：认证加载异常时 fail closed](https://github.com/agentscope-ai/QwenPaw/pull/9174)**  
  摘要指出，关键认证路径未遵守 `_auth_load_error` 标记。这涉及认证失败时是否默认拒绝访问，应优先审查；目前仍为 OPEN，不能认为风险已解除。

- **[PR #9190：修复 outbound shell script approval](https://github.com/agentscope-ai/QwenPaw/pull/9190)**  
  标题指向脚本审批安全边界，但正文仍为模板，无法确认具体触发条件、影响范围和测试覆盖，建议补齐后再评估。

- **[Issue #9179：强化技能扫描器](https://github.com/agentscope-ai/QwenPaw/issues/9179)**  
  报告提出不可见字符、形似字符可绕过现有提示注入规则，同时缺少对下载并执行远程载荷脚本的检测。这是检测能力缺口的报告，**并非已确认的攻击事件**。

## 5. 功能请求与路线图信号

| 信号 | 用户价值与下一步判断 |
|---|---|
| **Creator 视频与媒体能力扩展** | [PR #9192](https://github.com/agentscope-ai/QwenPaw/pull/9192) 提议发布 Creator 2.1.0，标题包含 video replica 与 gateway media，规模为 `XXXL`。代表明显的功能扩展方向，但审查面较大，且只是待合并提案，不能视为正式版本发布。 |
| **ACP 每轮 Token 用量上报** | [PR #9185](https://github.com/agentscope-ai/QwenPaw/pull/9185) 为成本观察、单轮消耗分析提供基础信号。已有实现提案，但正文缺乏细节，字段、兼容性和统计口径仍待确认。 |
| **MCP 权限面板连续操作** | [Issue #9191](https://github.com/agentscope-ai/QwenPaw/issues/9191) 请求减少反复打开面板的操作成本；清单中暂无对应 PR，尚不能判断进入下个版本。 |
| **技能安全扫描增强** | [Issue #9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) 聚焦混淆文本与远程载荷脚本的检测，契合智能体扩展生态的安全需求；暂无对应 PR。 |

**近期落地信号更明确的是可靠性修复，而非新增功能**：[视频降级 #9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) 与 [工具调用 ID #9182](https://github.com/agentscope-ai/QwenPaw/pull/9182) 均有明确问题关联，且变更规模较小。不过，是否进入下一版本仍取决于审查、测试与合并结果。

## 6. 用户反馈摘要

> 所给数据没有评论正文，以下从 Issue 描述及摘要提炼，不将其表述为评论共识。

- **“失败至少要看得见。”**  
  QQ 图片未进入会话且没有告警，使用户无法区分网络、权限、代理或载荷问题；备份缺文件仍报成功则进一步触及结果可信度。两者共同指向**可观测性与失败语义不足**。  
  关联：[QQ 附件 #9172](https://github.com/agentscope-ai/QwenPaw/issues/9172)、[备份 #9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)。

- **“兼容服务不仅要接得上，还要能正确恢复。”**  
  自定义 OpenAI 兼容服务、本地 oMLX 及文本标签形式工具调用暴露出不同错误语义和响应格式。用户需要的是降级、重试和完整执行，而不只是接口兼容。  
  关联：[视频拒绝 #9183](https://github.com/agentscope-ai/QwenPaw/issues/9183)、[内存错误 #9181](https://github.com/agentscope-ai/QwenPaw/issues/9181)、[工具调用 #9180](https://github.com/agentscope-ai/QwenPaw/issues/9180)。

- **“日常高频操作应减少重复定位。”**  
  MCP 权限配置和聊天步骤展示的问题，说明用户已在进行较复杂的多工具配置与执行过程查看，对界面连续性、一致性的要求上升。  
  关联：[MCP 权限 #9191](https://github.com/agentscope-ai/QwenPaw/issues/9191)、[聊天 UI #9173](https://github.com/agentscope-ai/QwenPaw/issues/9173)。

- **正向反馈证据有限。**  
  当前记录以缺陷与改进建议为主，不能据此推断总体满意度。积极信号来自有人提交完整复现、环境信息及对应补丁，例如 [#9183](https://github.com/agentscope-ai/QwenPaw/issues/9183) 与 [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) 的响应链。

## 7. 待处理积压

**无法确认“长期未响应”积压。** 所给条目集中创建于 12 月 9–10 日，缺少更早历史及维护者回复内容；下列属于应优先跟进的开放事项，而非已证实长期搁置的问题。

1. **优先审查认证异常处理**：[PR #9174](https://github.com/agentscope-ai/QwenPaw/pull/9174)。建议明确加载失败时的访问行为，并覆盖不可读、解析失败及写入异常场景。
2. **给备份静默缺失建立处理闭环**：[Issue #9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)。当前无对应补丁，建议优先明确失败传播与归档完整性校验策略。
3. **推动两项执行链修复验证合并**：[PR #9186](https://github.com/agentscope-ai/QwenPaw/pull/9186)、[PR #9182](https://github.com/agentscope-ai/QwenPaw/pull/9182)。重点验证降级后后续轮次可继续，以及多工具调用不会被去重丢弃。
4. **补齐 QQ 附件失败诊断能力**：[Issue #9172](https://github.com/agentscope-ai/QwenPaw/issues/9172)。应同时关注日志和用户侧反馈，避免仅增加后台日志但会话仍呈现空消息。
5. **明确关闭后延期审查的去向**：[PR #9177](https://github.com/agentscope-ai/QwenPaw/pull/9177)。建议说明后续承接方案，并与 [Issue #9173](https://github.com/agentscope-ai/QwenPaw/issues/9173) 的覆盖范围对齐。
6. **提升安全 PR 的可审查性**：[PR #9190](https://github.com/agentscope-ai/QwenPaw/pull/9190)。模板正文不足以支持风险判断，应补充问题描述、行为变化与验证结果。

**总体判断**：CoPaw 当前呈现“问题发现活跃、修复提案跟进较快、落地状态尚待确认”的健康度特征。下一观察窗口最值得追踪的是关键修复是否合并，以及数据完整性、认证和静默失败问题是否获得明确处理闭环。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-10｜统计范围：过去 24 小时**

## 1. 今日速览

ZeroClaw 今日保持较高开发活跃度：**10 条 Issue 更新、41 条 PR 更新**，其中 7 条 Issue 仍开放、3 条已关闭，29 条 PR 待合并、12 条已合并或关闭。工作重心集中在 **模型供应商配置生效、消息渠道长连接稳定性、Web 操作体验及运行时模块拆分**，整体更偏向可靠性治理，而非大规模新增功能。需要优先关注的是自动扫描产生的 **高风险安全告警**，以及多个供应商存在的超时配置失效问题。今日没有新版本发布，多项修复仍处于开放 PR 阶段，尚不能视为已交付给用户。

> **数据边界：**提供了 41 条 PR 的汇总，但仅展示其中 20 条详情；所列 PR 评论数均为 `undefined`，且未提供 Issue 评论正文。以下不将 `CLOSED` 等同于“已合并”，也不据此推断讨论热度或修复已上线。  
> 项目入口：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

## 2. 项目进展

### 运行时模块拆分持续推进，但合并状态待核实

- **隧道能力独立成 crate**：PR [#13219](https://github.com/zeroclaw-labs/zeroclaw/pull/13219) 已关闭，方案将 `tunnel/` 的 8 个文件、约 3,900 行代码迁至 `zeroclaw-tunnel`，覆盖 Cloudflare、Tailscale、ngrok 等隧道实现，并将部分浏览器及集成职责移出 runtime。主要价值是明确模块边界，而非新增隧道能力。
- **RAG 与 CLI 输入职责迁移**：PR [#13213](https://github.com/zeroclaw-labs/zeroclaw/pull/13213) 已关闭，将约 353 行的 RAG 模块迁入 `zeroclaw-memory`，并将 `cli_input` 移出 `zeroclaw-runtime`。这与前项共同体现 runtime 瘦身方向。

**判断：**架构解耦有明确推进动作，但数据仅标注关闭，不能确认上述调整是否已经进入主分支。

### 静态检查约束向更多 crate 扩展

PR [#13231](https://github.com/zeroclaw-labs/zeroclaw/pull/13231)（config）与 [#13232](https://github.com/zeroclaw-labs/zeroclaw/pull/13232)（tools）均已关闭，拟要求使用带理由的 `#[expect]`，收紧 lint 豁免。对应的 channels 与 zerocode 改造仍开放，见 [#13235](https://github.com/zeroclaw-labs/zeroclaw/pull/13235)、[#13234](https://github.com/zeroclaw-labs/zeroclaw/pull/13234)。

这类改动有助于提高规则例外的可审计性，但属于工程质量投入，不直接增加用户功能。

### 测试与合并门禁议题完成本轮关闭

并行运行时门禁下配置锁测试偶发失败的 Issue [#13186](https://github.com/zeroclaw-labs/zeroclaw/issues/13186)，以及讨论差异范围检查、先报告后阻断、基线只减不增的 RFC [#13204](https://github.com/zeroclaw-labs/zeroclaw/issues/13204) 均已关闭。由于缺少关闭说明与关联提交，**不能确认前者已修复，也不能确认后者已被采纳**。

**整体进度评价：**今日有较多治理与修复工作在推进，但“12 条已合并/关闭 PR”不能直接解释为 12 项已交付成果；当前可确认的是提案和修复活动密集，实际落地范围仍需核验。

## 3. 社区热点

现有数据中，Issue 最高仅 **1 条评论**，所有展示条目的 👍 均为 0；PR 评论数缺失。因此，以下是**有讨论记录或影响面较大的议题**，而非可验证的高热度排行。

| 议题 | 可见互动 | 背后诉求 |
|---|---:|---|
| [#13217：OpenAI 兼容图片生成与编辑端点](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | 1 评论 | 希望 `image_gen` 接入自托管图片服务，在 Dashboard、Signal 等入口复用；重复项 [#13216](https://github.com/zeroclaw-labs/zeroclaw/issues/13216) 已关闭，不能将其视为独立需求增长。 |
| [#13192：配置 schema 路径查询失效](https://github.com/zeroclaw-labs/zeroclaw/issues/13192) | 1 评论 | 用户需要精确查询单个配置项，而不是接收约 2 MB 的全量 schema；已有开放修复 PR。 |
| [#13197：默认不注入内置文档技能](https://github.com/zeroclaw-labs/zeroclaw/issues/13197) | 1 评论 | 希望业务 Agent 的技能集合更精简，由运行时配置主动开启 ZeroClaw 操作指南。 |
| [#13198：启动时扫描完整 trace 日志](https://github.com/zeroclaw-labs/zeroclaw/issues/13198) | 1 评论 | 关注长期运行后日志增长带来的启动成本，尤其是持久化开启的部署。 |
| [#13204：合并门禁规则 RFC](https://github.com/zeroclaw-labs/zeroclaw/issues/13204) | 1 评论，已关闭 | 在现有门禁等待 37 个任务的背景下，寻求质量保障与贡献效率之间的平衡。 |

## 4. Bug 与稳定性

以下按**建议关注优先级**排列；除原始标签外，排序是基于影响面的分析判断。

| 优先级 | 问题与潜在影响 | 当前状态／Fix PR |
|---|---|---|
| **最高：安全待核验** | [#13233](https://github.com/zeroclaw-labs/zeroclaw/issues/13233)：依赖安全扫描失败，带 `security`、`risk:high` 标签，涉及 RUSTSEC-2026-0665 至 0669 共 5 项公告。 | 开放；展示数据中未见修复 PR。受影响依赖、版本及可利用条件尚不明确，不宜直接认定部署已可被利用。 |
| **高：路径校验** | [#13215](https://github.com/zeroclaw-labs/zeroclaw/pull/13215)：六类渠道的附件标记路径在检查工作区范围前先执行 canonicalize，拟调整校验顺序。 | Fix PR 开放；属于安全相关加固，具体风险需结合完整实现审查。 |
| **高：请求中断** | [#13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207)：Ollama 未配置 `timeout_secs` 时，非流式调用在 120 秒被中断，预期的 600 秒默认值未生效。 | Issue 开放；未见对应 fix PR。 |
| **高：长响应失败** | [#13206](https://github.com/zeroclaw-labs/zeroclaw/issues/13206)：Anthropic 非流式长请求可能触发整体超时、重试并最终失败。 | Issue 开放；提出底层使用流式请求的方向，未见对应 fix PR。 |
| **高：渠道静默失联** | Slack Socket Mode 可能无限等待；钉钉 Stream 忽略 WebSocket Ping，且存在超时与静默停滞处理不足。 | 开放修复 PR：[Slack #13214](https://github.com/zeroclaw-labs/zeroclaw/pull/13214)、[钉钉 #13226](https://github.com/zeroclaw-labs/zeroclaw/pull/13226)。 |
| **中高：内存处理与崩溃** | Markdown 形式的 Agent 隔离记忆未被排除在跨 Agent 冲突淘汰之外；HardwareRag 使用小写字符串偏移切原字符串，可能触发 Unicode 切片 panic。 | 开放修复 PR：[#13224](https://github.com/zeroclaw-labs/zeroclaw/pull/13224)、[#13223](https://github.com/zeroclaw-labs/zeroclaw/pull/13223)。 |
| **中：供应商配置失效** | Gemini、Telnyx、Copilot、OVH 的部分超时、代理、端点或 token 配置未被使用，可能导致长请求中断或运行参数不符预期。 | 开放修复 PR：[Gemini #13229](https://github.com/zeroclaw-labs/zeroclaw/pull/13229)、[Telnyx #13227](https://github.com/zeroclaw-labs/zeroclaw/pull/13227)、[Copilot #13225](https://github.com/zeroclaw-labs/zeroclaw/pull/13225)、[OVH #13222](https://github.com/zeroclaw-labs/zeroclaw/pull/13222)。 |
| **中：配置查询错误** | [#13192](https://github.com/zeroclaw-labs/zeroclaw/issues/13192)，标注 S2：`config schema --path` 返回全量 schema，未知路径也未正确报错。 | 开放修复 PR [#13218](https://github.com/zeroclaw-labs/zeroclaw/pull/13218)。 |
| **中：Web 状态与错误呈现** | SOP 运行详情切换后残留旧状态；Agent 列表加载失败被呈现为“尚未配置 Agent”。 | 开放修复 PR：[#13230](https://github.com/zeroclaw-labs/zeroclaw/pull/13230)、[#13228](https://github.com/zeroclaw-labs/zeroclaw/pull/13228)。 |
| **较低：启动性能** | [#13198](https://github.com/zeroclaw-labs/zeroclaw/issues/13198)，标注 S3：每次启动日志写入器均扫描活动 trace 日志以检查旧格式。 | Issue 开放；未见对应 fix PR。 |

**稳定性信号：**多家模型供应商同时出现“配置存在，但运行时未采用”的问题，提示维护者应考虑补充跨供应商的一致性测试，而不只逐项修补工厂方法。

## 5. 功能请求与路线图信号

### 已有 PR，具备较明确的近期交付路径

- **直达新会话的 Web 链接**：开放 PR [#13221](https://github.com/zeroclaw-labs/zeroclaw/pull/13221) 增加 `/agent/:alias/new`，可选携带 `?q=<text>`。有利于从外部页面或快捷入口发起指定 Agent 的新会话；是否进入下一版本仍取决于合并与发布安排。
- **配置“可解析但不可用”的显式告警**：开放 PR [#13220](https://github.com/zeroclaw-labs/zeroclaw/pull/13220) 拟在配置 `knowledge_bundles` 但没有运行时消费者时发出警告。**这不是知识包运行时功能实现**，而是防止用户误以为配置已经生效。
- **配置 schema 精确查询**：Issue [#13192](https://github.com/zeroclaw-labs/zeroclaw/issues/13192) 已有 PR [#13218](https://github.com/zeroclaw-labs/zeroclaw/pull/13218)，落地路径比纯需求阶段更明确。

### 仍处于需求阶段

- **自托管图片生成与编辑**：[#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) 请求兼容 `/v1/images/generations` 与 `/v1/images/edits`。体现用户希望图片能力与既有模型接入方式一样可配置、可自托管；当前未展示实现 PR。
- **内置技能改为显式启用**：[#13197](https://github.com/zeroclaw-labs/zeroclaw/issues/13197) 建议通过 `builtin_skills = true` 开启内置指南。若推进，将涉及默认行为变化，需要说明兼容性影响；目前不能判断发布时间。

## 6. 用户反馈摘要

**未提供评论正文，不能提炼评论中的真实评价或满意度。**以下仅依据 Issue 作者的问题描述归纳使用痛点：

- **小机器运行本地模型时，更需要长时间等待，而非过早失败。**Ollama 报告明确提到低性能设备生成回复可能需要数分钟。来源：[#13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207)。
- **长响应可靠性比单纯提高输出上限更重要。**Anthropic 报告指出，非流式请求仍会受到整体截止时间约束，增加默认超时并不覆盖所有长任务。来源：[#13206](https://github.com/zeroclaw-labs/zeroclaw/issues/13206)。
- **运维工具应给出小而准确的结果。**查询一个配置路径却获得约 2 MB schema，既影响人工定位，也不利于自动化消费。来源：[#13192](https://github.com/zeroclaw-labs/zeroclaw/issues/13192)。
- **用户希望自主选择基础设施与 Agent 能力边界。**自托管图片端点和内置技能按需开启，都指向更强的部署控制权。来源：[#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217)、[#13197](https://github.com/zeroclaw-labs/zeroclaw/issues/13197)。

## 7. 待处理积压与维护建议

**当前数据无法识别“长期未响应”积压**：所列 Issue 均创建于 12 月 9—10 日，缺少历史等待时长和维护者响应信息。以下应视为优先跟进队列，而非陈年积压：

1. **优先完成安全告警分诊**：明确 5 项公告对应的依赖、可达性和升级方案，关联修复 PR。见 [#13233](https://github.com/zeroclaw-labs/zeroclaw/issues/13233)。
2. **为尚无可见 fix PR 的长请求问题建立负责人和测试用例**：重点覆盖 Ollama 默认超时与 Anthropic 非流式长响应。见 [#13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207)、[#13206](https://github.com/zeroclaw-labs/zeroclaw/issues/13206)。
3. **优先评审渠道保活与记忆正确性修复**：这些问题可能表现为“服务仍在线但不工作”或记忆被错误淘汰，用户不易定位。见 [#13214](https://github.com/zeroclaw-labs/zeroclaw/pull/13214)、[#13226](https://github.com/zeroclaw-labs/zeroclaw/pull/13226)、[#13224](https://github.com/zeroclaw-labs/zeroclaw/pull/13224)。
4. **补全重要关闭项的结果说明**：尤其是运行时拆分、门禁 RFC 与偶发测试失败，明确已合并、被替代或不再推进，降低外部跟踪成本。见 [#13219](https://github.com/zeroclaw-labs/zeroclaw/pull/13219)、[#13204](https://github.com/zeroclaw-labs/zeroclaw/issues/13204)、[#13186](https://github.com/zeroclaw-labs/zeroclaw/issues/13186)。

**健康度结论：**项目开发与问题发现活跃，部分问题已迅速形成修复 PR；主要风险在于安全告警尚待澄清、多个配置契约缺陷集中暴露，以及开放修复尚未转化为发布成果。下一观察重点应是**高风险项关闭质量、修复合并情况与实际版本交付**，而不只是 PR 数量。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*