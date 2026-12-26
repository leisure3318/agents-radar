# OpenClaw 生态日报 2026-12-26

> Issues: 44 | PRs: 52 | 覆盖项目: 13 个 | 生成时间: 2026-12-26 01:58 UTC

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
**日期：2026-12-26**  
**项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> **统计口径**：依据所提供的过去 24 小时数据整理，部分条目的更新时间仍显示为 12 月 25 日，本文保留该时间窗口径。Release 正文、PR 列表及评论正文均不完整；下文严格区分“已关闭”“待合并”和“已发布”，不将关闭状态等同于修复已上线。

## 1. 今日速览

过去 24 小时，项目有 **44 条 Issue 更新**（32 条新开或活跃、12 条关闭）及 **52 条 PR 更新**（47 条待合并、5 条合并或关闭），开发与问题分诊活跃度较高。今日工作重心明显集中在**长会话性能、后台任务结果交付、移动端体验和模型认证一致性**，而非单纯扩展功能。版本列表包含一个稳定版和一个 Beta，其中 Beta 已明确改善升级失败后的回滚数据保护。当前主要健康风险是：P1 消息丢失、iOS 语音崩溃、macOS 签名异常仍待处理，而多项修复 PR 尚处于等待作者、补充验证或安全审查阶段。  
来源：[Issues](https://github.com/openclaw/openclaw/issues) · [PRs](https://github.com/openclaw/openclaw/pulls) · [Releases](https://github.com/openclaw/openclaw/releases)

## 2. 版本发布

### [v2026.12.24-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.1)

**已能确认的更新：**
- 升级失败后执行回滚，现可**保留聊天记录，并恢复 `HEARTBEAT.md`**，降低升级失败影响个人助手连续工作的风险。
- 发布说明还提到“部分发送后交付完整回答”，但后续文件相关内容被截断，无法确认完整适用范围。

**破坏性变更与迁移注意事项：**
- 所提供片段未列出破坏性变更，**不能据此判断不存在**。
- 建议升级前备份聊天、配置与工作区，并在测试环境验证升级—回滚链路；该修复不应被理解为对所有数据的无条件恢复保证。
- 社区报告当前 Beta 与稳定版均存在 npm audit 告警，部署前应结合实际依赖路径评估，而非仅凭升级判断风险已消除。参见 [#233051](https://github.com/openclaw/openclaw/issues/233051)。

### [v2026.12.21](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21)

发布说明列出 **3,361 次提交、1,894 个 PR、157 位贡献者**，反映该版本较大的变更规模，**不是今日新增贡献量**。所提供正文未包含具体变更清单，无法可靠列举全部功能、破坏性变更或迁移步骤；部署前应查阅完整发布说明。

## 3. 项目进展

### 可确认关闭的重点 PR

| PR | 推进方向 | 当前可确认结论 |
|---|---|---|
| [#233143](https://github.com/openclaw/openclaw/pull/233143) | Gateway 权限丢失测试在读取历史前等待目标轮次，处理会话切换导致的偶发失败 | PR 与关联 [Issue #233139](https://github.com/openclaw/openclaw/issues/233139) 均关闭；未提供合并证据 |
| [#233138](https://github.com/openclaw/openclaw/pull/233138) | 使用身份索引优化可见会话统计，减少逐行 JSON 检查 | PR 已关闭；不能确认优化已进入主分支或发布版 |

### 已关闭的问题

- **存储与备份链路**：知识搜索逐结果持久化等待、并发备份临时目录冲突、SQLite 文件描述符生命周期异常等 Issue 已关闭，表明维护范围覆盖数据层可靠性；关闭原因和上线版本仍需核实。  
  [#233108](https://github.com/openclaw/openclaw/issues/233108) · [#233073](https://github.com/openclaw/openclaw/issues/233073) · [#233101](https://github.com/openclaw/openclaw/issues/233101)
- **Android 文本交互**：代码框长按出现重复菜单、长回答选择菜单定位错误两个问题已关闭。  
  [#232997](https://github.com/openclaw/openclaw/issues/232997) · [#233013](https://github.com/openclaw/openclaw/issues/233013)

**进展判断：** 今日呈现的是持续的性能与可靠性治理。按统计，关闭 Issue 占更新 Issue 的约 **27%**，合并或关闭 PR 占更新 PR 的约 **10%**；这些仅是窗口内状态构成，不能作为修复率或交付效率指标。现有数据尚不足以量化“已上线改善”，大量收益仍停留在待审 PR 中。

## 4. 社区热点

> Issue 评论数最高仅为 3，所列点赞均为 0；PR 评论字段为 `undefined`，无法可靠评选“讨论最多的 PR”。因此，下列热点依据可见评论量与影响范围，而非假定的热度排名。

| 话题 | 可见讨论 | 背后诉求 |
|---|---:|---|
| [自然语言记忆检索回归 #233131](https://github.com/openclaw/openclaw/issues/233131) | 3 条评论 | 用户用固定 20 个查询、1,718 份笔记测试，要求升级不能损害“找回已有知识”的核心能力 |
| [iOS 语音模式反复闪退 #232865](https://github.com/openclaw/openclaw/issues/232865) | 3 条评论 | 语音作为日常入口需要稳定可用，重启手机只能临时缓解，使用成本较高 |
| [长任务工作记录淹没正式回答 #232486](https://github.com/openclaw/openclaw/issues/232486) | 2 条评论 | 用户希望区分过程信息与需要本人处理的结果，而不是增加更多进度消息 |
| [macOS 安装包签名异常 #232980](https://github.com/openclaw/openclaw/issues/232980) | 2 条评论 | 发布物不仅要校验和匹配，还需通过平台签名验证，关系安装信任与企业部署 |
| [依赖审计告警 #233051](https://github.com/openclaw/openclaw/issues/233051) | 2 条评论 | 社区要求澄清稳定版与 Beta 中 25 项告警的实际可达性、影响及修复计划 |

## 5. Bug 与稳定性

以下按原始优先级及潜在影响排序；“未见修复 PR”仅指本次提供的数据。

### P1：优先处理

| 问题 | 影响 | 修复状态 |
|---|---|---|
| [A2A 后台命令等待后丢失最终回答 #232931](https://github.com/openclaw/openclaw/issues/232931) | 代理间任务可能执行成功，却无法把最终结果返回调用方 | 未见直接关联 fix PR；[#233050](https://github.com/openclaw/openclaw/pull/233050) 涉及相似 CLI 等待链路，不能视为已覆盖 |
| [iOS 语音模式闪退 #232865](https://github.com/openclaw/openclaw/issues/232865) | 语音入口不可持续使用，重启仅临时恢复 | 未见 fix PR；仍需环境信息 |
| [macOS ARM64 / Universal 签名验证失败 #232980](https://github.com/openclaw/openclaw/issues/232980) | 影响安装信任及分发可靠性；报告涉及 v2026.12.20 | 未见 fix PR；待信息补充及安全审查 |

另有 **P1 待合并修复 [#233134](https://github.com/openclaw/openclaw/pull/233134)**：试图避免升级后既有自动化从订阅认证切换到 OpenAI API key、产生非预期计费。该项涉及认证兼容性，仍在等待作者处理。

### P2：安全、结果正确性与性能

| 问题 | 主要风险 | 是否已有 fix PR |
|---|---|---|
| [依赖审计告警 #233051](https://github.com/openclaw/openclaw/issues/233051) | 报告 10 项 high、15 项 moderate；实际可利用性尚未确认 | 未见；待安全审查与实测 |
| [自然语言记忆检索回归 #233131](https://github.com/openclaw/openclaw/issues/233131) / [CJK 查询无法匹配 #233128](https://github.com/openclaw/openclaw/issues/233128) | 个人知识库召回质量下降，中文等无空格查询尤其受影响 | 均未见 |
| [长聊天阻塞其他发送 #233100](https://github.com/openclaw/openclaw/issues/233100) | 报告一次统计占用共享写入器约 18.2 秒 | 标签显示有关联开放 PR；不能用已关闭的 #233138 推定修复完成 |
| [子代理结果保存扫描全部自定义消息 #233036](https://github.com/openclaw/openclaw/issues/233036) | 同一代理下其他聊天等待共享写入器 | 有：[#233135](https://github.com/openclaw/openclaw/pull/233135)，待作者 |
| [SMS 拒绝 WAV 附件 #233111](https://github.com/openclaw/openclaw/issues/233111) | 语音回复或文件无法通过 MMS 发送 | 有：[#233141](https://github.com/openclaw/openclaw/pull/233141)，待补充验证 |
| [模型思考档位与运行时不一致 #232947](https://github.com/openclaw/openclaw/issues/232947) | UI 可展示实际不可用的档位 | 有：[#233146](https://github.com/openclaw/openclaw/pull/233146)，开放 |
| [Android 启动加载 WebView 导致变慢 #232995](https://github.com/openclaw/openclaw/issues/232995) | 未使用浏览器登录的用户也承担启动开销 | 有：[#233137](https://github.com/openclaw/openclaw/pull/233137)，待维护者审阅 |
| [DeepSeek DSML 标签进入用户回复 #233147](https://github.com/openclaw/openclaw/issues/233147) | 内部协议片段未被完整过滤，破坏最终输出 | 未见 |
| [非 Claude 提供商仍被限制输出 Token #233065](https://github.com/openclaw/openclaw/issues/233065) | 模型声明的较高输出上限未传入请求 | 未见 |

**共同模式：** 多项性能问题集中在共享写入器、历史扫描和重复初始化，说明长会话与多会话并发已成为主要扩展压力，而不只是单个页面响应慢。

## 6. 功能请求与路线图信号

| 方向 | 需求与实现信号 | 下一版本判断 |
|---|---|---|
| **更快恢复聊天** | 缓存能力列表、按需加载详情与图标、轻量连接探测：[#233153](https://github.com/openclaw/openclaw/pull/233153)、[#233149](https://github.com/openclaw/openclaw/pull/233149)、[#233148](https://github.com/openclaw/openclaw/pull/233148) | 多个具体 PR 并行推进，近期落地信号较强，但均未合并 |
| **长会话优先响应** | 先回答再总结 [#233142](https://github.com/openclaw/openclaw/pull/233142)，减少 Code Mode 历史重放 [#233136](https://github.com/openclaw/openclaw/pull/233136) | 投入明显；涉及上下文和会话语义，仍需充分回归测试 |
| **iOS 经 Gateway 听写** | 功能 PR [#233056](https://github.com/openclaw/openclaw/pull/233056) | 已有实现，但验证、认证和消息交付风险使交付时间不确定 |
| **插件端到端关联能力** | 为工具上下文增加入站消息 ID [#233145](https://github.com/openclaw/openclaw/issues/233145)，为自动化完成事件增加 agent run ID [#233144](https://github.com/openclaw/openclaw/issues/233144) | 仍属需求讨论，未见实现 PR |
| **敏感命令绑定调用方身份** | 可选的调用方绑定授权 [#233133](https://github.com/openclaw/openclaw/issues/233133) | 待产品与安全决策，不能推断即将发布 |
| **长任务信息分层与诊断** | 折叠旧工作记录 [#232486](https://github.com/openclaw/openclaw/issues/232486)；worker 内存分配采样 [#233117](https://github.com/openclaw/openclaw/issues/233117) | 分别体现用户端可读性与运维端可观测性需求，尚未见实现 |

## 7. 用户反馈摘要

> 未提供评论正文，本节仅提炼 Issue 正文中的使用场景与反馈，不虚构评论观点或满意度。

- **“任务完成”不等于“用户收到结果”。** A2A 调用、并行语音提问、后台命令等待等场景都暴露交付链路问题，用户真正需要的是可靠的最终结果，而不是提前出现的等待提示。  
  [#232931](https://github.com/openclaw/openclaw/issues/232931) · [#233088](https://github.com/openclaw/openclaw/issues/233088)
- **长期使用后，性能问题会跨聊天传播。** 长聊天和子代理结果积累不仅拖慢自身，还会阻塞同一代理下其他聊天，影响团队 Gateway 的日常体验。  
  [#233100](https://github.com/openclaw/openclaw/issues/233100) · [#233036](https://github.com/openclaw/openclaw/issues/233036)
- **移动端需要诚实、可理解的状态反馈。** Android 在服务重试时仍表现得像模型正在思考，用户难以判断应该等待、重试还是排查服务。  
  [#233095](https://github.com/openclaw/openclaw/issues/233095)
- **个人知识库用户重视检索质量不随升级倒退。** 固定语料测试和 CJK 分词报告表明，用户已开始系统验证核心能力，而非只反馈主观体验。  
  [#233131](https://github.com/openclaw/openclaw/issues/233131) · [#233128](https://github.com/openclaw/openclaw/issues/233128)
- **自动化用户要求配置和费用保持可预期。** 升级不应悄然改变定时任务所用认证路径或计费方式。  
  [#233134](https://github.com/openclaw/openclaw/pull/233134)

现有材料以缺陷报告为主，没有足够的明确正面评价，不能据此量化整体满意度。

## 8. 待处理积压

**数据限制：** 本批条目主要创建于 12 月 25—26 日，且缺少首次维护者响应时间，无法认定任何条目“长期未响应”。以下为应优先跟踪的待办，而非已证实的陈年积压。

1. **高影响且未见直接修复方案的问题**：A2A 最终回答丢失、iOS 语音闪退、macOS 签名异常。建议补齐复现环境、明确负责人和受影响版本。  
   [#232931](https://github.com/openclaw/openclaw/issues/232931) · [#232865](https://github.com/openclaw/openclaw/issues/232865) · [#232980](https://github.com/openclaw/openclaw/issues/232980)
2. **认证与费用相关修复**：订阅保持、Antigravity helper 启动涉及兼容性或安全边界，需尽快明确验证要求，避免高优先级修复长期停留在等待状态。  
   [#233134](https://github.com/openclaw/openclaw/pull/233134) · [#232985](https://github.com/openclaw/openclaw/pull/232985)
3. **已有实现、需要推进审阅的修复**：Android 启动优化已标记可供维护者查看；SMS WAV 支持仍需补充验证。  
   [#233137](https://github.com/openclaw/openclaw/pull/233137) · [#233141](https://github.com/openclaw/openclaw/pull/233141)
4. **安全告警需形成可追踪结论**：建议公开区分受影响依赖、运行时可达路径及处置计划，避免审计告警长期悬而未决。  
   [#233051](https://github.com/openclaw/openclaw/issues/233051)
5. **关闭状态与实际交付需要对齐**：核实性能 PR 的关闭原因、替代方案及关联 Issue 状态，避免把关闭误当作发布完成。  
   [#233138](https://github.com/openclaw/openclaw/pull/233138) · [#233100](https://github.com/openclaw/openclaw/issues/233100)

---

**总体健康度判断：开发活跃，可靠性治理方向明确，但交付完成度仍待验证。** 近期最重要的观察指标不是新增 PR 数量，而是消息丢失与认证问题能否闭环、长会话优化能否安全合并，以及这些改进是否进入明确可验证的发布版本。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-26｜依据所提供的过去 24 小时快照，未经额外在线核验**

> **口径说明：**Issue、PR 数量均指窗口内更新条目，不等于新增量；PR 关闭不等于合并，合并也不等于已发布。NanoClaw 的条目链接指向 `nanocoai/nanoclaw`，CoPaw 的链接指向 `agentscope-ai/QwenPaw`，仓库对应关系尚待核实。

## 1. 生态全景

13 个项目合计记录 **110 条 Issue 更新、172 条 PR 更新**，其中 OpenClaw 与 Hermes Agent 合计占 Issue 更新约 **85%**、PR 更新约 **59%**，可见活动明显集中。生态的共同议题已从“增加工具和模型入口”，转向“长期运行后是否仍能正确执行、保存历史并交付结果”。多 Agent 并发、长会话压缩、跨渠道投递和桌面状态一致性成为主要工程压力，认证、费用及隐私边界也进入核心质量要求。整体呈现**功能扩张与质量巩固并行**的态势，但大量改动仍处于待审或关闭原因不明的状态，不能把贡献活跃直接等同于交付成熟。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当日健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 44 | 52 | 列表含稳定版 `v2026.12.21`、Beta `v2026.12.24-beta.1`；不宜全部计为当日新发 | **高活跃、可靠性治理集中**；消息丢失、认证计费和移动端风险尚未闭环 |
| **NanoBot** | 4 | 20 | 无新版本 | **执行正确性与架构升级并行**；P0 配置回写问题开放，客户端重构增加协调复杂度 |
| **Hermes Agent** | 50 | 50 | 新增 1 个 Canary 构建 | **高反馈、高开发活动**；桌面修复密集，历史完整性、投递与备份权限需优先处理 |
| PicoClaw | 0 | 0 | 无活动记录 | 单日静默，无法判断长期健康度 |
| **NanoClaw** | 1 | 5 | 无新版本 | **小规模可靠性治理**；5 条 PR 均开放，尚待审查兑现 |
| NullClaw | 0 | 0 | 无活动记录 | 单日静默，无法判断长期健康度 |
| **IronClaw** | 1 | 0 | 无新版本 | **低活动、单一接入风险待核验**；Anthropic OAuth 故障未见修复 |
| **LobsterAI** | 1 | 8 | 无新版本 | **跨端质量巩固明显**；测试描述较充分，但 8 条关闭 PR 的合并情况未知 |
| TinyClaw | 0 | 0 | 无活动记录 | 单日静默，无法判断长期健康度 |
| **Moltis** | 0 | 2 | 无新版本 | **低量维护与集成扩展**；交付和用户反馈信号有限 |
| **CoPaw** | 8 | 10 | 发布 `v2.3.1.post1` | **修复贡献活跃**；Console、Cron 与安全检查仍需验证闭环 |
| ZeptoClaw | 0 | 0 | 无活动记录 | 单日静默，无法判断长期健康度 |
| **ZeroClaw** | 1 | 25 | 无新版本 | **贡献输入活跃**；25 条 PR 全部开放，审查与发布兑现待观察 |

**解读：**OpenClaw 的 PR 更新最多，Hermes 的 Issue 更新最多；ZeroClaw 和 NanoBot 的代码贡献活动也较突出。但这些数量不支持修复率、维护效率或净积压变化的直接排名。

## 3. OpenClaw 在生态中的定位

### 3.1 核心定位：覆盖面较广的持续运行助手平台

从本次动态看，OpenClaw 同时涉及 **Gateway、多端入口、A2A/子代理、自动化、个人知识库及多模型认证**，其工程问题具有较强的平台性：不仅要完成一次对话，还要保证长时间、多会话、多入口下的连续工作。

| 比较维度 | OpenClaw 的相对特点 | 同类参照 |
|---|---|---|
| **工作流覆盖** | 个人知识、后台任务、跨代理交付与移动交互同时推进 | Hermes 更突出桌面、插件与任务组织；LobsterAI 更突出桌面—移动远程任务协同 |
| **性能治理** | 问题已深入共享写入器、历史扫描、重复初始化与长会话响应顺序 | Hermes 同样面临压缩、搜索和请求前开销；NanoBot 更突出流式状态与连接生命周期 |
| **持续运行保障** | Beta 明确保留回滚后的聊天记录并恢复 `HEARTBEAT.md` | NanoClaw 强调投递健康检查、启动失败处理；CoPaw 强调 Cron 状态恢复 |
| **兼容性成本** | 多提供商、订阅/API key、移动端与插件边界同时存在 | 覆盖面带来价值，也扩大了认证、计费和回归测试矩阵 |

### 3.2 优势与约束

**相对优势**
- **可见贡献活动领先**：52 条 PR 更新为本组最高，44 条 Issue 更新位居第二。
- **系统层治理较深入**：性能优化不止停留在 UI，而是触及存储竞争、索引和历史处理路径。
- **真实使用验证较具体**：固定查询集、1,718 份笔记、跨会话阻塞耗时等报告，为建立回归基准提供了条件。

**主要约束**
- **端到端结果交付尚未稳固**：A2A 最终回答丢失影响核心可信度。
- **兼容性可能直接影响费用**：认证路径变化不只是可用性问题，还可能造成非预期计费。
- **候选优化不等于已上线改善**：大量 PR 仍待审，不能凭活动量断言成熟度领先。

**社区规模边界：**目前只能比较单日活动规模。稳定版说明中的 **157 位贡献者、1,894 个 PR、3,361 次提交**属于版本范围，不能与其他项目的单日指标直接比较；缺少统一的活跃贡献者和用户数据，无法可靠排名长期社区规模。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **最终结果可靠交付** | OpenClaw、Hermes、NanoClaw | 避免任务执行成功但回复丢失；正确处理后台等待、平台限流、时钟变化和渠道失败 |
| **长会话与记忆质量** | OpenClaw、Hermes、CoPaw、ZeroClaw、LobsterAI | 降低历史扫描开销，保留压缩后可追溯性，防止检索回归，确保裁剪和搜索参数真正生效 |
| **异步任务与多 Agent 状态机** | NanoBot、OpenClaw、LobsterAI、Hermes | 区分完整与不完整结果；支持不中断任务的交互、停止后续接、任务谱系和正确的空闲状态 |
| **状态展示与实际行为一致** | NanoBot、CoPaw、ZeroClaw、Hermes、OpenClaw | 暂停不应误报故障；重载应刷新目录；模型选择、思考档位和运行状态必须反映真实行为 |
| **认证、用量与费用可预期** | OpenClaw、IronClaw、ZeroClaw、NanoBot、LobsterAI | 保障认证兼容，适配远程 OAuth，保留失败请求用量，展示推理 Token 与单轮成本 |
| **安全、隐私与分发信任** | Hermes、NanoBot、OpenClaw、CoPaw、NanoClaw | 收紧凭据备份权限、保证断网停止录音、验证签名、完善命令检查和构建隔离 |
| **MCP 与垂直场景接入** | Hermes、NanoBot、Moltis、ZeroClaw | 降低会议和行业工具接入成本，同时保障发现、认证、取消和会话生命周期正确 |

**共同本质：**项目正在补齐的不只是“能不能调用工具”，而是调用前后的状态、资源、数据和交付语义。

## 5. 差异化定位分析

以下为**本次动态显示的侧重点**，并非完整产品架构结论；目标用户属于基于功能场景的推断。

| 项目 | 功能与目标场景 | 可见技术路线或架构侧重 |
|---|---|---|
| **OpenClaw** | 重度个人助手、知识库、多端自动化用户 | Gateway、共享存储路径、A2A/子代理及多认证协同 |
| **Hermes Agent** | 桌面重度用户、任务编排与行业插件使用者 | Desktop、插件宿主、Kanban、压缩会话与队列管理 |
| **NanoBot** | 需要交互式自动化和任务干预的用户、开发者 | 线程内异步控制、可恢复决策卡、WebUI 状态治理；提议迁移 Svelte 5 |
| **LobsterAI** | 桌面执行、移动查看和干预远程任务的用户 | 跨端会话恢复、停止续接、用量详情；涉及 native host IPC 迁移 |
| **ZeroClaw** | 多渠道、远程或容器部署用户 | MCP 独立认证 CLI、渠道语义适配、工具参数校验和配置热生效 |
| **CoPaw** | Web Console、ACP 外部客户端及定时任务用户 | 会话索引贯通、AgentScope/ReMe 兼容、Console 与 Cron 状态一致性 |
| **NanoClaw** | 重视渠道可用性和可运维性的部署者 | 投递循环、失败即退出、业务健康检查、Docker 构建上下文隔离 |
| **Moltis** | 关注模型/MCP 扩展和调度维护的开发者 | 表驱动 OpenAI 兼容接入、Rust crate 调度逻辑复用 |
| **IronClaw** | 本窗口主要体现订阅 OAuth 接入用户需求 | 当前证据仅覆盖 Anthropic OAuth 兼容性，不足以概括整体架构 |

PicoClaw、NullClaw、TinyClaw、ZeptoClaw 当日无活动，**不宜据此推断产品定位、能力或维护状态**。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活动层：OpenClaw、Hermes Agent。**  
  分别有 96、100 条 Issue/PR 更新，显示较强开发和问题反馈活动；同时也承受更明显的复杂场景质量压力。

- **中高代码贡献层：ZeroClaw、NanoBot。**  
  分别有 25、20 条 PR 更新。前者以适配与正确性修复为主，后者同时推进执行语义和客户端架构变化。

- **定向维护层：CoPaw、LobsterAI、NanoClaw。**  
  改动集中于具体使用链路：Console 与 Cron、跨端会话、渠道投递与运维。

- **低量或静默层：Moltis、IronClaw，以及四个无活动项目。**  
  只能描述当日样本，不能等同于项目停滞。

### 快速迭代与质量巩固并不互斥

- **架构/交互探索较明显**：NanoBot 的 Svelte 5 重构与可恢复问答；Hermes 的行业 MCP 和空间化体验。
- **质量巩固最突出**：OpenClaw、ZeroClaw、LobsterAI、CoPaw、NanoClaw。
- **多线并行最明显**：OpenClaw、Hermes、NanoBot，一边扩展能力，一边修补持续运行中的正确性问题。

**热度不应夸大：**已展示 Issue 的最高评论数仅为 **4**，点赞普遍为 0，PR 评论数据大量缺失。因此，本报告衡量的是**可见活动强度与工程关注点**，不是用户人气或社区共识。

**成熟度也不能只看关闭数量：**当前更缺少的是“问题—修复—合并—版本—用户验证”的完整证据链，而非更多状态变更。

## 7. 值得关注的趋势信号

### ① Agent 的成功标准正在从“执行完成”转向“结果到达”

OpenClaw、Hermes 和 NanoClaw 都暴露了执行与投递脱节的问题。

**开发参考：**分别记录“已执行、已生成、已持久化、已投递、投递失败”，并为重试和去重建立明确语义，避免单一 `success` 掩盖用户未收到结果。

### ② 长会话已经成为基础设施问题

OpenClaw 的共享写入器阻塞、Hermes 的历史压缩和前置延迟、CoPaw 的压缩有效性，说明问题已超出模型上下文窗口本身。

**开发参考：**把长历史、多工具调用、多会话并发和多次压缩加入基准测试，分解存储、检索、编排与模型调用耗时。

### ③ “静默”与“失败”需要不同的产品语义

NanoBot 的空回复误报与 Hermes 的 `[SILENT]` 投递问题表明，同样是“不输出”，可能代表预期行为，也可能代表交付失败。

**开发参考：**用结构化结果区分“有意不通知”“尚未完成”和“失败”，不要仅依赖空字符串或文本标记。

### ④ 配置与认证正在成为信任边界

OpenClaw 的认证计费变化、NanoBot 的旧配置回写、Hermes 的指令覆盖和 ZeroClaw 的配置生效问题，都可能在没有明显报错时改变系统行为。

**开发参考：**提供配置差异、来源追踪、升级迁移验证与费用路径提示，把静默回归纳入高优先级测试。

### ⑤ 可观测性正从日志工具变成产品能力

健康接口、运行中工具展示、队列维护面板、单轮成本和诊断复制功能，正在多个项目同时出现。

**开发参考：**优先建设用户能够理解的状态与恢复入口，而不是仅增加日志量；监控对象应覆盖业务链路，而非只检查进程存活。

### ⑥ MCP 的下一阶段是接入治理，而不只是目录扩张

行业服务、会议工具和托管 MCP 持续加入，但 NanoBot 的取消发现问题、ZeroClaw 的远程认证提案说明，入口数量不是全部。

**开发参考：**同步验证权限、认证、连接失效、取消和错误恢复，避免“工具可发现但不可调用”。

---

## 决策结论

**本轮生态竞争的关键，正在从功能覆盖转向持续运行的可信度。** OpenClaw 在活动规模、场景覆盖和系统层治理上较突出；Hermes 展现出桌面与插件生态的并行推进；NanoBot 的异步交互与客户端重构值得跟踪；ZeroClaw、LobsterAI、CoPaw 和 NanoClaw 则提供了渠道正确性、跨端连续性及可运维性的不同实践。

对技术选型而言，建议优先实测 **最终结果送达、长会话恢复、配置与费用一致性、升级回滚、安全边界**五项能力，并要求修复关联到明确版本。相比单日 PR 数，这些指标更能反映一个智能体是否适合成为长期工作的个人助手。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-26**  
**项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **统计口径**：依据所提供的过去 24 小时数据整理，条目时间均标记为 2026-12-25，未提供具体时区。PR 的 `CLOSED` 状态不等于已合并，以下统一标注“已关闭”，不据此判断代码已进入主分支。Issue 仅有摘要与评论数量，PR 评论数缺失，因此无法核实评论内容或完整讨论热度。

## 1. 今日速览

NanoBot 今日开发活跃度较高：共 **20 条 PR 更新，其中 8 条开放、12 条已关闭**；另有 **4 条 Issue 更新，3 条开放、1 条已关闭**，无新版本发布。工作重点集中在 **Agent 执行正确性、WebUI 状态一致性、流式响应处理与连接生命周期**，体现出对复杂交互边界的持续治理。风险最高的待处理项是可能回写旧配置的 [设置自动保存问题 #7612](https://github.com/HKUDS/nanobot/pull/7612)，另一个 P0 工具结果丢失修复 [#7594](https://github.com/HKUDS/nanobot/pull/7594) 已关闭，但是否合并仍需确认。与此同时，[Svelte 5 客户端重构 #7607](https://github.com/HKUDS/nanobot/pull/7607) 与 [线程内异步任务控制 #7605](https://github.com/HKUDS/nanobot/pull/7605) 显示，项目正并行推进架构调整与交互能力升级。

## 2. 项目进展

### 已关闭的重要 PR

| 方向 | PR 与状态 | 解决的问题及价值 |
|---|---|---|
| **Agent 执行正确性** | [#7594：保留复用调用 ID 后的工具结果](https://github.com/HKUDS/nanobot/pull/7594) · 已关闭、P0 | 修复模型在后续轮次复用调用 ID 时，工具实际执行但后续结果未进入模型请求和持久化对话的问题，是本批次最关键的正确性改动之一。 |
| 子 Agent 结果可信度 | [#7595：标识同步等待时的不完整结果](https://github.com/HKUDS/nanobot/pull/7595) · 已关闭 | 区分正常完成与耗尽工具迭代次数，降低父 Agent 将未完成结果当作完整答案使用的风险。 |
| 多 Agent 可视化 | [#7604：将已完成后台分支归回主干](https://github.com/HKUDS/nanobot/pull/7604) · 已关闭 | 修正后台子任务结束后分支仍持续高亮、挤占活动信息的问题，使任务状态更易理解。 |
| Provider 容错 | [#7602：保留 Responses 流中的瞬时服务端错误](https://github.com/HKUDS/nanobot/pull/7602) · 已关闭 | 保留 `server_error`、`overloaded` 等错误码及重试信号，避免仅凭消息文本误判可重试故障。 |
| 生命周期清理 | [#7600：监听器提前退出后的请求清理](https://github.com/HKUDS/nanobot/pull/7600) · 已关闭 | 处理 WebUI 监听器退出时操作及投递任务可能继续运行的问题。 |
| MCP 连接一致性 | [#7599：取消发现后不注册工具](https://github.com/HKUDS/nanobot/pull/7599) · 已关闭 | 避免失败服务器的工具仍被搜索到、调用时却使用已关闭会话。 |
| 录音隐私边界 | [#7593：离线后松开按钮仍停止录音](https://github.com/HKUDS/nanobot/pull/7593) · 已关闭 | 修复按住录音期间断网后，松开按钮仍可能保持麦克风工作的异常行为。 |
| 回归测试覆盖 | [#7598：纳入引用已修改测试辅助代码的测试](https://github.com/HKUDS/nanobot/pull/7598) · 已关闭 | 改进测试选择器的反向依赖追踪，降低共享测试辅助代码变动后漏测的风险。 |

另有四项已关闭工作分别涉及：[流式更新局部化与应用状态拆分 #7610](https://github.com/HKUDS/nanobot/pull/7610)、[阅读排版优化 #7603](https://github.com/HKUDS/nanobot/pull/7603)、[Mattermost 身份验证失败上报 #7601](https://github.com/HKUDS/nanobot/pull/7601)、[点击“跳到底部”后持续跟随流式回复 #7596](https://github.com/HKUDS/nanobot/pull/7596)。

**进展判断**：本批次更偏向“提高现有能力的可信度与可维护性”，而非单纯增加功能数量。改动覆盖执行、展示、连接和测试多个环节；但由于没有合并标记和发布记录，不能将这些关闭项直接视为已交付成果。

## 3. 社区热点

已知 Issue 热度如下；全部 Issue 的 👍 均为 0，无法据反应数判断需求规模。

| 热点 | 已知互动 | 背后诉求 |
|---|---:|---|
| [#7597：暂停本地触发器后误显示“Needs attention”](https://github.com/HKUDS/nanobot/issues/7597) | **3 条评论**，本批次最高 | 用户主动暂停属于正常操作，不应被显示为需要修复的故障；自动化状态必须准确反映用户意图。 |
| [#7606：DeepSeek 失败响应丢失 usage](https://github.com/HKUDS/nanobot/issues/7606) | 1 条评论 | 即使请求失败，也需要保留服务端报告的用量，以支持成本核对与运行审计。 |
| [#7592：增加 Thine 会议 MCP 预设](https://github.com/HKUDS/nanobot/issues/7592) | 1 条评论，已关闭 | 降低会议工具接入门槛，减少手工查找服务器地址和配置的成本。 |
| [#7609：可选完成提示音及自定义上传](https://github.com/HKUDS/nanobot/issues/7609) | 0 条评论 | 用户希望按个人偏好和工作环境调整任务完成通知。 |

**值得关注但不能称为“讨论最热”的 PR**：[Svelte 5 重构 #7607](https://github.com/HKUDS/nanobot/pull/7607) 影响面显著，但 PR 评论数据缺失，无法判断社区支持度或争议程度。

## 4. Bug 与稳定性

以下按潜在影响排序；“优先关注”为分析判断，不替代仓库标签。

| 严重程度 | 问题及影响 | Fix PR 状态 |
|---|---|---|
| **P0，仓库标注** | 编辑单个设置时，未触碰的表单可能将旧的搜索超时或本地服务访问配置写回，涉及配置完整性与安全相关设置。 | [#7612](https://github.com/HKUDS/nanobot/pull/7612) **开放** |
| **P0，仓库标注** | 工具调用 ID 跨轮复用后，后续执行结果可能丢失，影响推理输入及对话记录完整性。 | [#7594](https://github.com/HKUDS/nanobot/pull/7594) **已关闭，合并状态未知** |
| **优先关注：录音隐私** | 按住录音时离线，松开后可能继续录音直至手动停止或达到上限。仓库标签为 P2。 | [#7593](https://github.com/HKUDS/nanobot/pull/7593) **已关闭，合并状态未知** |
| **运行可靠性** | 子 Agent 耗尽迭代后，同步调用方难以识别结果不完整；MCP 取消发现后仍可能暴露不可调用工具。 | [#7595](https://github.com/HKUDS/nanobot/pull/7595)、[#7599](https://github.com/HKUDS/nanobot/pull/7599) 均已关闭 |
| **计量准确性** | DeepSeek Responses 流以 `response.failed` 结束时丢失用量。 | Issue [#7606](https://github.com/HKUDS/nanobot/issues/7606)；修复 PR [#7611](https://github.com/HKUDS/nanobot/pull/7611) **开放** |
| **自动化状态误报** | 暂停触发器后，排队消息被正确跳过，但界面将 `trigger is disabled` 显示为需要处理的异常。 | Issue [#7597](https://github.com/HKUDS/nanobot/issues/7597)；**未见直接对应修复 PR** |
| **静默执行语义缺失** | 本地触发器按要求不输出时，空回复被记为 `empty_final_response`，界面出现不必要的“Continue”。 | [#7608](https://github.com/HKUDS/nanobot/pull/7608) **开放**；与 #7597 不应混为同一问题 |
| **键盘与移动端交互** | 窄屏消息导航后，焦点可能落回页面或菜单，而非选中的消息提示。 | [#7613](https://github.com/HKUDS/nanobot/pull/7613) **开放** |

所给数据没有明确的进程崩溃报告；风险主要集中在静默数据错误、资源未释放及界面状态失真。

## 5. 功能请求与路线图信号

| 方向 | 当前证据 | 下一阶段判断 |
|---|---|---|
| **线程内异步任务控制与可恢复问答** | [#7605](https://github.com/HKUDS/nanobot/pull/7605) 已提交 PR，包含并发任务控制、不取消任务的实时轮次交接、原位问答和可恢复决策卡。 | 有明确实现提案，是重要功能候选；涉及 Agent 与多渠道交互，需重点验证恢复和并发语义。 |
| **Web 客户端迁移至 Svelte 5** | [#7607](https://github.com/HKUDS/nanobot/pull/7607) 提议移除 `webui/`、在 `app/` 重建客户端，标题带破坏性变更标记。 | 属于架构级路线信号，不宜据此断言下一版本必然采用。需关注现有 WebUI PR 的迁移和重复实现成本。 |
| **视觉与无障碍统一** | [#7615](https://github.com/HKUDS/nanobot/pull/7615) 覆盖明暗主题、排版、边距与 WCAG 对比度。 | 已有 PR，比单纯需求更接近交付，但仍待评审。 |
| **跨平台桌面候选安装包** | [#7614](https://github.com/HKUDS/nanobot/pull/7614) 提供 macOS、Windows、Linux 一次触发构建流程。 | 有助于扩大测试覆盖、降低预发布验证成本；不等同于已有新版本发布。 |
| **完成提示音个性化** | Issue [#7609](https://github.com/HKUDS/nanobot/issues/7609) 请求增加九种内置音效、预览及音频上传。 | 尚未看到对应 PR，近期纳入版本的证据不足。 |
| **Thine 会议集成预设** | Issue [#7592](https://github.com/HKUDS/nanobot/issues/7592) 已关闭。 | 关闭原因及关联实现未提供，不能认定预设已加入。 |

## 6. 用户反馈摘要

**以下是从 Issue 描述提炼的痛点，不是对评论正文的复述：**

- **自动化需要“少打扰、准确告警”**：用户暂停任务后看到红色警示，会难以区分正常停用与真正故障，增加排查负担。[#7597](https://github.com/HKUDS/nanobot/issues/7597)
- **失败请求也需要可核对的用量记录**：服务端已报告 usage，但客户端丢弃，会削弱用量记录的完整性。[#7606](https://github.com/HKUDS/nanobot/issues/7606)
- **个人会议记录是明确使用场景**：Thine 用户希望通过内置预设连接 iPhone 上记录的线下对话和会议，而不是自行配置 MCP 地址。[#7592](https://github.com/HKUDS/nanobot/issues/7592)
- **通知体验需要适配个人环境**：单一固定提示音无法满足差异化偏好，用户希望拥有选择、预听和上传能力。[#7609](https://github.com/HKUDS/nanobot/issues/7609)

现有材料没有足够的明确正向评价，不能据此推断整体满意度。

## 7. 待处理积压与维护提醒

**本批次条目均创建于 2026-12-25，无法识别“长期未响应”积压。** 更适合列为近期待跟进队列：

1. **首先确认 P0 修复的实际落地状态**：优先评审仍开放的 [#7612](https://github.com/HKUDS/nanobot/pull/7612)，并核实已关闭的 [#7594](https://github.com/HKUDS/nanobot/pull/7594) 是否合并、是否进入可供用户使用的版本。
2. **为触发器状态误报建立明确处理路径**：[Issue #7597](https://github.com/HKUDS/nanobot/issues/7597) 是已知评论最多的条目，且标注 `good first issue`，适合补充验收标准并引导贡献者认领。
3. **协调客户端重构与增量修复**：[Svelte 重构 #7607](https://github.com/HKUDS/nanobot/pull/7607) 与 [视觉优化 #7615](https://github.com/HKUDS/nanobot/pull/7615)、[焦点修复 #7613](https://github.com/HKUDS/nanobot/pull/7613) 并行，需要明确合入顺序及迁移责任，避免重复工作。
4. **补齐闭环信息**：为已关闭的 [Thine 需求 #7592](https://github.com/HKUDS/nanobot/issues/7592) 标明实现、重复或不采纳原因；为开放的 [提示音需求 #7609](https://github.com/HKUDS/nanobot/issues/7609) 给出初步范围判断。

**健康度结论**：项目表现出较高开发活跃度，且正在系统性处理执行正确性、隐私边界和测试覆盖问题。当前主要不确定性不是“有没有改动”，而是关闭项的实际合并与发布情况，以及大型客户端重构如何与持续修复协调交付。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-26｜统计窗口：所提供数据中的过去 24 小时**  
项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> **数据说明**：本报告依据 50 条 Issue、50 条 PR 的汇总及其中展示的 30 条 Issue、20 条 PR 摘要编写，未进行额外在线核验。PR 的 `CLOSED` 不等同于已合并；评论正文、完整发布说明及历史响应记录未提供，相关结论将明确保留。

## 1. 今日速览

- **项目活跃度较高**：过去 24 小时有 50 条 Issue 更新，其中新开/活跃 47 条、关闭 3 条；另有 50 条 PR 更新，其中待合并 41 条、合并或关闭 9 条。这反映了较强的反馈与开发活动，但不能据此计算新增量、净积压或修复吞吐率。[Issues](https://github.com/NousResearch/hermes-agent/issues) · [PRs](https://github.com/NousResearch/hermes-agent/pulls)
- **桌面端稳定性是当前主要工作方向**：已关闭 PR 涵盖输入交互、失败消息、模型切换、文件保存和压缩会话展示，显示维护工作正集中于日常使用中的可靠性问题。[#176600](https://github.com/NousResearch/hermes-agent/pull/176600) · [#176591](https://github.com/NousResearch/hermes-agent/pull/176591)
- **长会话与自动化可靠性仍承压**：用户报告压缩后历史不可见、每轮请求前出现 6–9 秒等待，以及定时任务“执行成功但未投递”等问题，影响持续使用和无人值守场景。[#176571](https://github.com/NousResearch/hermes-agent/issues/176571) · [#176442](https://github.com/NousResearch/hermes-agent/issues/176442) · [#176489](https://github.com/NousResearch/hermes-agent/issues/176489)
- **生态扩展与运维能力同步推进**：法律、税务、知识产权 MCP 插件，以及运行状态展示、队列维护面板均有开放 PR；同时，包含凭据的备份文件权限问题应优先核验。[#176605](https://github.com/NousResearch/hermes-agent/pull/176605) · [#176609](https://github.com/NousResearch/hermes-agent/pull/176609) · [#176554](https://github.com/NousResearch/hermes-agent/issues/176554)

## 2. 版本发布

### 新增 Canary 构建：`canary.20261225T064627Z-v1.1.1`

- **完整版本**：`v1.1.1+canary.20261225T064627Z`
- **标注发布日期**：2026-12-25，进入本次统计窗口。
- **可确认内容**：发布摘要展示 Hermes Desktop 下载区，至少包含 macOS Apple Silicon 的 DMG 下载项。
- **更新内容、破坏性变更、迁移要求**：所给发布说明在下载表格处截断，**无法确认具体变更，也不能认定不存在破坏性变更**。本次展示的多项修复 PR 创建于 12 月 26 日，不应直接归入该 12 月 25 日构建。
- **升级建议**：将其作为 Canary 构建进行独立验证，重点覆盖长会话压缩、Windows 更新、文件编码与消息投递；升级前核对完整说明，并检查备份文件权限。

[查看该 Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1)

## 3. 项目进展

以下重要 PR 在快照中均为 **CLOSED**，但未提供合并标记，因此只能确认已关闭，不能确认代码已进入主分支或发布版本。

| 方向 | PR 与变更摘要 | 对项目的意义 |
|---|---|---|
| 运行中消息交互 | [#176600](https://github.com/NousResearch/hermes-agent/pull/176600)：忙碌时按 Enter 遵循用户设置，而不是中断当前工作 | 针对正在运行的命令被杀死、结果丢失的问题 |
| 模型选择一致性 | [#176607](https://github.com/NousResearch/hermes-agent/pull/176607)：回退后手动选择模型可真正切换聊天模型 | 减少界面显示与实际请求目标不一致、重复回退 |
| 失败消息可恢复性 | [#176598](https://github.com/NousResearch/hermes-agent/pull/176598)：限制长失败消息卡片溢出，保持关闭控件可达 | 与已关闭的 [Issue #176477](https://github.com/NousResearch/hermes-agent/issues/176477) 描述对应 |
| 文件保存保真 | [#176591](https://github.com/NousResearch/hermes-agent/pull/176591)：保存文件时保留 Windows 换行符与编码 | 避免微小编辑产生整文件差异，保护已有文件格式 |
| 长会话展示 | [#176590](https://github.com/NousResearch/hermes-agent/pull/176590)：独立窗口显示压缩后的子代理聊天完整历史 | 改善历史浏览，但不能据此认定主会话压缩问题已解决 |
| 指令编辑一致性 | [#176589](https://github.com/NousResearch/hermes-agent/pull/176589)：防止旧指令副本覆盖新编辑 | 降低静默覆盖配置的风险 |
| 输入焦点 | [#176588](https://github.com/NousResearch/hermes-agent/pull/176588)：点击文件标签后恢复正常输入、粘贴与删除 | 修复输入内容丢失和误编辑文件标签的问题 |

**进展判断**：今天的推进以**可靠性补强**为主，而非核心能力的大规模扩张。上述变更覆盖多条高频桌面操作路径；但主会话持久化、消息投递和后台调度问题仍开放，尚不足以判断稳定性压力已明显缓解。

## 4. 社区热点

展示的 Issue 中，最高评论数为 **4 条**，所有点赞均为 **0**，讨论尚未形成高反应量热点。PR 评论字段为 `undefined`，无法据此评估 PR 讨论热度。

| 热点 | 评论 / 状态 | 背后的诉求 |
|---|---|---|
| [#176534：Windows 分离运行网关时，终端 Ctrl+C 无法终止程序](https://github.com/NousResearch/hermes-agent/issues/176534) | 4 / OPEN | 用户需要保留基本进程控制能力，而不是通过关闭终端恢复使用 |
| [#176477：失败提示卡片溢出聊天区](https://github.com/NousResearch/hermes-agent/issues/176477) | 4 / CLOSED | 失败后的取消、清理操作必须始终可达 |
| [#176438：设置插件显示多页数量，却没有子页入口](https://github.com/NousResearch/hermes-agent/issues/176438) | 4 / OPEN | 设置重设计不能牺牲功能可发现性 |
| [#176571：反复压缩后，桌面历史消息不可见](https://github.com/NousResearch/hermes-agent/issues/176571) | 3 / OPEN | 长时工具任务需要可追溯、可恢复的完整记录 |
| [#176489：Cron 返回 `[SILENT]` 后记录成功但跳过投递](https://github.com/NousResearch/hermes-agent/issues/176489) | 3 / OPEN | 用户关注的是承诺的交付结果，而不只是执行状态 |
| [#176442：长会话每轮模型调用前停顿 6–9 秒](https://github.com/NousResearch/hermes-agent/issues/176442) | 3 / OPEN | 本地快速模型用户需要降低框架自身的延迟开销 |

**共同信号**：热点集中在“可控、可见、可恢复”，表明长期运行体验和状态一致性，正在成为比单次生成能力更突出的质量要求。

## 5. Bug 与稳定性

下表按**潜在影响**排序，不替代仓库原始 P2/P3 标签。“未见 fix PR”仅指本次展示数据未提供明确对应项。

| 风险层级 | 问题与影响 | 当前修复信号 |
|---|---|---|
| **优先核验：凭据安全** | [#176554](https://github.com/NousResearch/hermes-agent/issues/176554)：更新前完整备份被报告以 `0644` 权限写出，内含各 profile 的 `.env`、`auth.json`；在允许其他本地用户读取的环境中存在泄露风险。原标签 P3 | OPEN；未见 fix PR。建议先检查现有备份权限与目录访问控制 |
| **高：历史可见性与恢复** | [#176571](https://github.com/NousResearch/hermes-agent/issues/176571)：大量工具调用、重复压缩后，只显示最后约 15 条消息，重启后仍未恢复。报告涉及 v1.0.8，不能泛化到全部版本 | OPEN；[#176590](https://github.com/NousResearch/hermes-agent/pull/176590) 处理的是压缩子代理聊天窗口，不能视为同一问题的确认修复 |
| **高：静默交付失败** | [#176489](https://github.com/NousResearch/hermes-agent/issues/176489)：Cron 跳过投递仍标记成功；[#176459](https://github.com/NousResearch/hermes-agent/issues/176459)：Telegram 限流拒绝消耗重投次数，最终回复可能丢失 | 均 OPEN；未见对应 fix PR |
| **高：消息丢失缺少告警** | [#176492](https://github.com/NousResearch/hermes-agent/issues/176492)：WhatsApp 群组发送者密钥缺失造成的消息丢失未在健康检查中体现 | OPEN；未见 fix PR |
| **中高：维护与更新受阻** | [#176560](https://github.com/NousResearch/hermes-agent/issues/176560)：Kanban 持续派发任务阻碍优雅重启；[#176582](https://github.com/NousResearch/hermes-agent/issues/176582)：Store 更新在包已暂存后仍停留于下载状态 | 均 OPEN；未见对应 fix PR |
| **中高：进程与插件可用性** | [#176534](https://github.com/NousResearch/hermes-agent/issues/176534)：Windows Ctrl+C 失效；[#176465](https://github.com/NousResearch/hermes-agent/issues/176465)：隔离插件宿主启动流程丢失 `PYTHONPATH`；[#176567](https://github.com/NousResearch/hermes-agent/issues/176567)：移动连接器插件宿主失败并返回 502 | 均 OPEN；未见对应 fix PR |
| **中：性能与计算浪费** | [#176442](https://github.com/NousResearch/hermes-agent/issues/176442)：每轮前置等待；[#176597](https://github.com/NousResearch/hermes-agent/issues/176597)：跨代理实例重复生成压缩摘要；[#176542](https://github.com/NousResearch/hermes-agent/issues/176542)：搜索分页前处理所有匹配消息 | 均 OPEN；未见对应 fix PR |
| **中：语音流程异常** | [#176556](https://github.com/NousResearch/hermes-agent/issues/176556)：多语言配置作为单一语言码提交，导致 OpenAI 转写 HTTP 400；[#176431](https://github.com/NousResearch/hermes-agent/issues/176431)：Discord 语音中断唤醒回合后执行两次 | 均 OPEN；未见对应 fix PR |
| **中：桌面布局与操作阻断** | [#176438](https://github.com/NousResearch/hermes-agent/issues/176438)：设置子页不可达；[#176456](https://github.com/NousResearch/hermes-agent/issues/176456)：窄窗口预览高度为 0；[#176498](https://github.com/NousResearch/hermes-agent/issues/176498)：预览自动化无法选择原生下拉选项 | 均 OPEN；未见对应 fix PR |
| **需关注：运行目录清理** | [#176602](https://github.com/NousResearch/hermes-agent/issues/176602)：`disk-cleanup` 删除 Hermes 自建的空运行目录 | OPEN；未见 fix PR，实际后续影响需进一步验证 |

另需关注 [#176441](https://github.com/NousResearch/hermes-agent/issues/176441)：`/loop` 在参数位于首位时忽略 `--times`、`--until`，可能导致用户期望的运行上限未生效；当前仍开放，未见对应修复 PR。

## 6. 功能请求与路线图信号

以下按“已有具体 PR”与“仅有需求”区分，**不代表官方版本承诺**。

| 方向 | 需求或实现信号 | 近期落地判断 |
|---|---|---|
| 队列维护与可观测性 | [PR #176609](https://github.com/NousResearch/hermes-agent/pull/176609) 提议在 Sessions 页面查看并清理卡住的 `unknown` admissions | 已有 UI 与 API 方案，是较明确的候选功能 |
| 运行状态可见性 | [PR #176587](https://github.com/NousResearch/hermes-agent/pull/176587) 添加 `now-running` 插件，展示当前工具调用及关键详情 | 已有目录接入 PR，但仍待合并 |
| Kanban 派生任务组织 | [PR #176594](https://github.com/NousResearch/hermes-agent/pull/176594) 按任务谱系分组，包含四种语言支持 | 功能边界明确，需验证界面与翻译 |
| 垂直行业 MCP | [#176605：土耳其税务会计](https://github.com/NousResearch/hermes-agent/pull/176605)、[#176604：土耳其法律研究](https://github.com/NousResearch/hermes-agent/pull/176604)、[#176603：知识产权与 WIPO](https://github.com/NousResearch/hermes-agent/pull/176603) | 生态向行业工作流延伸，但目录接入不等于服务质量已获验证 |
| 空间化个人助手 | [PR #176593](https://github.com/NousResearch/hermes-agent/pull/176593) 的 Hermes Nook 提供 3D 房间、聊天记录及语音交互 | 属于探索性体验扩展 |
| Web UI 加载规模控制 | [Issue #176476](https://github.com/NousResearch/hermes-agent/issues/176476) 请求限制模型目录、侧栏和分析窗口加载量 | 有明确性能动机，未见对应实现 PR |
| 插件读取编排配置 | [Issue #176480](https://github.com/NousResearch/hermes-agent/issues/176480) 请求开放子代理并发与派生深度配置 | SDK 能力缺口已被提出，尚无对应 PR |

## 7. 用户反馈摘要

**未提供评论正文，以下是对 Issue 报告内容的归纳，而非评论引语或满意度调查。**

- **重度用户需要历史记录可追溯。** 连续约两小时、数百次工具调用后的历史不可见，说明真实使用已超出短对话测试场景；长会话正确性应成为回归测试重点。[#176571](https://github.com/NousResearch/hermes-agent/issues/176571)
- **本地模型用户对框架开销更敏感。** 模型服务尚未收到请求前就等待数秒，容易被误判为模型推理慢，需要端到端延迟分解和诊断能力。[#176442](https://github.com/NousResearch/hermes-agent/issues/176442)
- **桌面重设计存在可用性缺口。** 设置入口、窄窗口预览和失败卡片等问题共同表明，布局适配与异常状态交互仍需加强。[#176438](https://github.com/NousResearch/hermes-agent/issues/176438) · [#176456](https://github.com/NousResearch/hermes-agent/issues/176456) · [#176477](https://github.com/NousResearch/hermes-agent/issues/176477)
- **自动化用户看重结果，而非表面成功。** Cron 和消息平台的问题表明，需要区分“已执行”“已生成结果”“已投递”三个状态。[#176489](https://github.com/NousResearch/hermes-agent/issues/176489) · [#176459](https://github.com/NousResearch/hermes-agent/issues/176459)
- **正向满意度证据不足。** 当前材料没有明确表扬或修复后的用户确认，不能仅凭关闭 Issue 或 PR 推断用户已满意。[#176477](https://github.com/NousResearch/hermes-agent/issues/176477)

## 8. 待处理积压与维护提醒

展示条目的创建时间集中在 **12 月 25–26 日**，且缺少维护者回复记录，**无法识别长期未响应事项**。以下应视为优先跟进队列，而非长期积压榜单。

1. **安全核验与处置闭环**：确认备份权限问题的适用平台、实际权限和历史备份影响，补充测试与用户处置指引。[#176554](https://github.com/NousResearch/hermes-agent/issues/176554)
2. **明确会话历史问题边界**：区分主会话与子代理窗口、存储状态与渲染问题，避免将相邻修复误认为完整解决。[#176571](https://github.com/NousResearch/hermes-agent/issues/176571) · [PR #176590](https://github.com/NousResearch/hermes-agent/pull/176590)
3. **补齐投递端到端测试**：覆盖静默响应、平台限流、消息解密失败及健康检查告警，避免“系统成功、用户无结果”。[#176489](https://github.com/NousResearch/hermes-agent/issues/176489) · [#176459](https://github.com/NousResearch/hermes-agent/issues/176459) · [#176492](https://github.com/NousResearch/hermes-agent/issues/176492)
4. **验证维护操作可以收敛**：优雅重启应停止新增派发，Store 更新应能从下载进入安装；这些问题会直接影响后续修复的交付能力。[#176560](https://github.com/NousResearch/hermes-agent/issues/176560) · [#176582](https://github.com/NousResearch/hermes-agent/issues/176582)
5. **明确 PR 的交付状态**：对已关闭修复标明是否合并、进入哪个版本；队列维护等开放 PR 则应关注测试覆盖与误操作保护。[PR #176600](https://github.com/NousResearch/hermes-agent/pull/176600) · [PR #176609](https://github.com/NousResearch/hermes-agent/pull/176609)

---

**综合判断**：Hermes Agent 当前呈现出“**开发活跃、桌面修复集中、生态持续扩展，但长期运行可靠性仍需补强**”的状态。短期最值得关注的健康指标，不是新插件数量，而是凭据备份安全、会话历史完整性、消息交付成功率，以及修复从 PR 到实际版本的可追踪闭环。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-26｜统计范围：所提供的过去 24 小时数据**

> **数据说明**：请求中的项目地址为 `qwibitai/nanoclaw`，但 Issue/PR 数据指向 `nanocoai/nanoclaw`。下文采用条目所示仓库生成链接，仓库归属或迁移关系尚未核实。PR 评论数字段均缺失，不能视为零评论。

## 1. 今日速览

过去 24 小时，NanoClaw 有 **1 条 Issue、5 条 PR 更新**，全部处于开放状态，未记录合并、关闭或新版本发布。开发活动集中在**消息投递可靠性、渠道故障处理、运行状态可观测性与配置加固**，属于以稳定性为主的维护窗口。新增健康检查接口是本批次最明确的功能增量，其余 PR 主要修复异常场景或统一输入校验。整体呈现**代码侧有持续推进、交付侧尚待合并验证**的状态；仅凭单日数据，无法判断长期活跃度变化或维护吞吐趋势。

主要进展：[投递循环修复 #4764](https://github.com/nanocoai/nanoclaw/pull/4764)、[健康检查接口 #4762](https://github.com/nanocoai/nanoclaw/pull/4762)。

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR，以下均为待合并工作，不能视为已进入主分支或可用版本。**

| 方向 | 待合并进展 | 预期价值 |
|---|---|---|
| 消息投递 | [#4764：修复系统时钟回拨导致投递循环暂停](https://github.com/nanocoai/nanoclaw/pull/4764) | 避免时钟变化触发异常长等待，提升回答持续投递能力 |
| 渠道启动 | [#4763：已配置渠道启动失败时终止启动](https://github.com/nanocoai/nanoclaw/pull/4763) | 避免进程仍运行、渠道却不可用的状态，使服务管理器有机会触发重启 |
| 运行监控 | [#4762：新增 `GET /webhook/health`](https://github.com/nanocoai/nanoclaw/pull/4762) | 暴露待投递消息数量、最老到期未投递消息的等待时长，以及渠道连接状态 |
| 时区兼容 | [#4761：接受全部官方 IANA 时区别名](https://github.com/nanocoai/nanoclaw/pull/4761) | 改善会话与任务时区输入兼容性，并将别名解析为当前规范名称 |
| 配置与容器 | [#4760：包名校验及分组构建上下文隔离](https://github.com/nanocoai/nanoclaw/pull/4760) | 统一 apt/npm 包名白名单，并为各组 Docker 构建使用独立的空临时上下文 |

**推进程度判断**：本批次已形成较完整的稳定性改进提案，但尚无合并成果；实际收益仍取决于审查、测试及后续发布。

## 3. 社区热点

当前**无法按讨论热度可靠排序**：唯一 Issue 为 0 评论、0 👍；5 条 PR 均为 0 👍，评论数未知。以下按问题关联性与潜在影响选取，而非宣称它们讨论最热。

- **配置输入与构建隔离形成配套处理链**  
  [Issue #4759](https://github.com/nanocoai/nanoclaw/issues/4759) 与 [PR #4760](https://github.com/nanocoai/nanoclaw/pull/4760) 分别提出和处理 `config add-package` 包名校验不一致、分组构建上下文隔离问题。背后诉求是让配置写入与镜像构建遵循一致的约束。Issue 提交者明确确认其**不是可利用漏洞**，不宜将其描述为已确认安全事件。

- **关注“服务运行但消息链路不可用”的运维盲区**  
  [PR #4763](https://github.com/nanocoai/nanoclaw/pull/4763) 处理渠道启动失败，[PR #4762](https://github.com/nanocoai/nanoclaw/pull/4762) 增加投递与连接状态观测。两者共同体现了对故障可发现、可恢复能力的重视，但尚无评论内容可用于验证社区共识。

## 4. Bug 与稳定性

以下按**潜在运行影响**排序，不代表维护者已确认的严重等级；实际发生频率和受影响部署数量均未提供。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| 高 | **系统时钟回拨后消息投递暂停**：投递循环依赖墙上时钟计算间隔，回拨可能造成异常等待，影响回答送达。 | 已有开放修复 [#4764](https://github.com/nanocoai/nanoclaw/pull/4764) |
| 高 | **渠道初始化失败但宿主继续运行**：配置了凭据的渠道无法启动时，服务可能保持运行却缺失该渠道能力。 | 已有开放修复 [#4763](https://github.com/nanocoai/nanoclaw/pull/4763) |
| 中 | **配置与构建路径校验、隔离不足**：`add-package` 未应用已有 apt/npm 白名单；分组构建上下文需要更明确隔离。属于加固事项，不能据此认定可利用漏洞。 | [Issue #4759](https://github.com/nanocoai/nanoclaw/issues/4759)；已有开放修复 [#4760](https://github.com/nanocoai/nanoclaw/pull/4760) |
| 中 | **合法 IANA 时区别名兼容不足**：影响会话时区及任务 `--timezone` 输入。 | 已有开放修复 [#4761](https://github.com/nanocoai/nanoclaw/pull/4761) |

所给数据没有明确报告崩溃，也不足以判断上述问题是否属于近期回归。

## 5. 功能请求与路线图信号

- **健康检查从进程存活延伸到业务链路状态**  
  [PR #4762](https://github.com/nanocoai/nanoclaw/pull/4762) 是本批次唯一标注为 feature 的 PR。若合并，外部监控将能直接观察投递积压和渠道连接情况，是最明确的近期功能候选；当前没有合并或发布承诺。

- **可靠性与可运维性可能是近期维护重点**  
  [#4764](https://github.com/nanocoai/nanoclaw/pull/4764)、[#4763](https://github.com/nanocoai/nanoclaw/pull/4763) 与 [#4762](https://github.com/nanocoai/nanoclaw/pull/4762) 分别覆盖异常处理、启动失败行为和状态监控，方向一致。不过，这只是基于本批次 PR 的判断，并非官方路线图。

- **配置兼容与构建加固已有实现提案**  
  [#4761](https://github.com/nanocoai/nanoclaw/pull/4761) 和 [#4760](https://github.com/nanocoai/nanoclaw/pull/4760) 已进入 PR 阶段，可列为后续版本候选，但不能据此预测具体发布日期。

## 6. 用户反馈摘要

**当前没有可供提炼的 Issue 评论。** 唯一 Issue 的评论数为 0，PR 评论内容也未提供，因此无法可靠总结真实用户的满意度、投诉频率或实际损失。

从提交者的问题描述中，只能识别以下待验证痛点：

- 自动化运行中，回答可能因时钟回拨停止投递：[PR #4764](https://github.com/nanocoai/nanoclaw/pull/4764)。
- 仅观察宿主进程是否存活，不足以判断渠道和投递链路是否正常：[PR #4763](https://github.com/nanocoai/nanoclaw/pull/4763)、[PR #4762](https://github.com/nanocoai/nanoclaw/pull/4762)。
- 合法时区别名及包管理配置需要更一致的处理：[PR #4761](https://github.com/nanocoai/nanoclaw/pull/4761)、[Issue #4759](https://github.com/nanocoai/nanoclaw/issues/4759)。

## 7. 待处理积压

**无法识别长期未响应积压**：本批条目均创建于 12 月 25—26 日，且没有完整历史数据或审查记录。5 条开放 PR 代表当前待处理队列，不等于长期积压。

建议维护者优先关注：

1. **投递与渠道可用性修复**：优先审查 [#4764](https://github.com/nanocoai/nanoclaw/pull/4764) 和 [#4763](https://github.com/nanocoai/nanoclaw/pull/4763)，核验异常场景覆盖及行为变化。
2. **加固事项闭环**：确认 [#4760](https://github.com/nanocoai/nanoclaw/pull/4760) 是否完整覆盖 [#4759](https://github.com/nanocoai/nanoclaw/issues/4759) 的诉求，并在合并后同步处理 Issue。
3. **健康接口的运维约定**：审查 [#4762](https://github.com/nanocoai/nanoclaw/pull/4762) 时明确字段语义与访问控制要求，便于后续接入监控。

**健康度结论**：当前样本显示项目正在主动处理可靠性与配置质量问题，且已报告的加固事项有对应修复 PR；但尚无合并或发布成果，评论与审查数据也不完整。后续应重点观察这些 PR 的审查时效、测试结果与落地情况。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报
**日期：2026-12-26**  
**项目：[nearai/ironclaw](https://github.com/nearai/ironclaw)**

> 本日报基于所提供的过去 24 小时数据。唯一 Issue 的创建、更新时间均标注为 2026-12-25；因未提供具体时间与时区，按给定统计窗口纳入。Issue 内容仅包含截断摘要，相关故障原因尚不能视为已获维护者确认。

## 1. 今日速览

过去 24 小时，IronClaw 有 **1 条 Issue 更新、0 条 PR 更新、0 个新版本发布**，可见开发与社区活动较低。唯一新增信号集中在 Anthropic OAuth 订阅接入：报告者称，使用 Claude Pro/Max OAuth token 的请求持续返回 HTTP 429，可能影响该接入路径的可用性。目前该 Issue 仍为 Open，评论与点赞均为 0，提供的数据中未出现关联修复 PR。整体上，今日没有可确认的代码交付进展，但出现了一项值得优先核实的兼容性风险；单日低活跃不足以判断项目长期健康度下降。  
来源：[Issue #8183](https://github.com/nearai/ironclaw/issues/8183)

## 2. 项目进展

- **今日无可确认的合并或关闭成果。** 统计窗口内没有 PR 更新，因此无法报告已交付的功能、修复或重构，也没有证据表明 #8183 已进入代码修复阶段。当前进展主要是社区暴露了新的接入故障，而非修复已经落地。  
  关联：[Issue #8183](https://github.com/nearai/ironclaw/issues/8183) · [项目 PR 列表](https://github.com/nearai/ironclaw/pulls)

## 3. 社区热点

### Anthropic OAuth 订阅请求返回 429
[Issue #8183](https://github.com/nearai/ironclaw/issues/8183)｜作者：digit1024｜**Open**｜评论 **0**｜👍 **0**

这是今日唯一的社区议题，但尚未形成多方讨论，不能据此认定为广泛反馈。

- **报告内容：** 作者称，自约 2026-12-23 起，使用 Claude Pro/Max OAuth token 发出的 Messages 请求持续失败并返回 429。
- **作者归因：** 请求是否包含特定 Agent SDK 标记 system block，可能与失败有关。该解释目前仅来自报告者，尚缺少独立验证与维护者确认。
- **背后诉求：** 用户希望现有订阅接入方式保持可用，并能准确区分限流、认证失败与接入策略变化，避免误判故障。

## 4. Bug 与稳定性

| 优先级 | 问题与影响 | 当前状态 | 是否已有 fix PR |
|---|---|---|---|
| **高：待验证的接入可用性故障** | `anthropic_oauth` 请求持续返回 429；若报告属实，依赖 Claude Pro/Max OAuth 的用户可能无法完成模型调用。暂无证据表明其他模型提供商或认证方式受到影响。 | [#8183](https://github.com/nearai/ironclaw/issues/8183) 为 Open；影响范围与根因未确认 | **提供的数据中未见** |

**建议优先核查：** 复现条件、实际响应内容、受影响版本及认证方式，并确认服务方支持的接入要求。Issue 标题中的“prepend marker block”只是报告者提出的修复方向，**不等于已有经过验证、可发布的修复**。  
来源：[Issue #8183](https://github.com/nearai/ironclaw/issues/8183)

## 5. 功能请求与路线图信号

- **没有明确的新功能请求。** 今日信号属于现有接入能力的稳定性与兼容性问题，而非新增产品能力。若问题被确认，可能推动认证兼容性维护、错误分类或诊断提示改进；但目前没有关联 PR、里程碑或维护者承诺，**不能判断其会进入下一版本**。  
  来源：[Issue #8183](https://github.com/nearai/ironclaw/issues/8183)

## 6. 用户反馈摘要

**当前没有 Issue 评论可供提炼**，以下仅归纳报告者在标题和摘要中表达的信息，不代表社区共识。

| 维度 | 可确认的反馈信号 |
|---|---|
| 使用场景 | 通过 `anthropic_oauth`，使用 Claude Pro/Max OAuth token 调用 Messages 接口。 |
| 核心痛点 | 报告者称请求持续返回 429，阻断正常使用。 |
| 诊断困扰 | 报告者认为该 429 并非普通限流，说明错误原因可能难以辨识；这一判断仍待验证。 |
| 满意度 | 未提供正向反馈，也没有足够信息评估整体用户满意度。 |

来源：[Issue #8183](https://github.com/nearai/ironclaw/issues/8183)

## 7. 待处理积压

- **暂无足够数据识别长期未响应的重要积压。** 唯一 Issue 创建于 2026-12-25，不能因其暂无评论就归类为长期积压。建议维护者优先对其进行初步分诊，确认是否为可复现的接入故障、影响范围以及后续处理责任。  
  关注项：[Issue #8183](https://github.com/nearai/ironclaw/issues/8183)

---

**项目健康度结论：** 今日呈现“**低活动量、单一接入风险待核实**”的状态。最关键的后续信号是 #8183 是否得到复现确认、维护者回应及修复跟进，而不是仅看 Issue 数量变化。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期：2026-12-26**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> **统计口径**：依据所提供的过去 24 小时数据；条目创建、更新时间均标记为 2026-12-25，可能与日报统计窗口或时区有关。8 条 PR 均标记为 `CLOSED`，未提供合并状态，以下不将“关闭”直接视为“已合并”或“已上线”。测试结果均为 PR 描述中的自报结果。

## 1. 今日速览

过去 24 小时，项目有 **1 条 Issue、8 条 PR 更新，无新版本发布**，呈现较高的代码维护活跃度，但用户讨论样本较少。工作重点集中在桌面端 Agent 会话恢复、任务中断与续接、历史消息一致性，以及移动端远程会话和用量展示，体现出较强的稳定性收敛取向。发布分支回流 PR [#3593](https://github.com/netease-youdao/LobsterAI/pull/3593) 描述了向 `main` 汇入 56 个提交的计划，但仅凭关闭状态不能确认已完成合并。社区唯一活跃 Issue 是定时任务工作目录配置需求 [#3592](https://github.com/netease-youdao/LobsterAI/issues/3592)，反映出用户对自动化任务运行环境可控性的需求。

## 2. 项目进展

### 运行时与 Agent 协作：重点修复“任务结束却无法继续”

- **空闲会话恢复**：[PR #3591](https://github.com/netease-youdao/LobsterAI/pull/3591) 针对子 Agent 唤醒同级 Agent 后，桌面端误将原任务判为结果待确认、阻塞后续输入的问题，增加空闲核验与本地运行记录恢复，保留历史和原始结果。
- **排队消息调整与停止后续接**：[PR #3587](https://github.com/netease-youdao/LobsterAI/pull/3587) 区分可直接调整当前任务的文本输入，以及需要停止后重新执行的模型、技能和媒体变更；处理迟到回执、重复点击和停止超时等边界情况。描述称通过 **328 项测试**。
- **历史消息一致性**：[PR #3586](https://github.com/netease-youdao/LobsterAI/pull/3586) 避免上下文裁剪产生的工具结果替换事件被当成新消息，修复工具框闪现、轮次计数虚增和历史耗时异常。描述称通过 **565 项相关测试**。

**进展判断**：这组改动覆盖多 Agent 协作、用户主动干预、长会话模型切换等关键路径，主要提升任务连续性与状态可信度，而非扩大功能范围。

### 移动端：补齐远程使用体验与成本可见性

- **会话恢复及产物预览**：[PR #3589](https://github.com/netease-youdao/LobsterAI/pull/3589) 为 iOS、Android、鸿蒙保留已完成会话的阅读位置，增加缩略图限流重试与原位重试，并处理桌面端因文件 `ctime` 变化误判 HTML 内容变更的问题。描述列出了桌面端及三类移动端测试与真机验证。
- **单轮用量详情**：[PR #3588](https://github.com/netease-youdao/LobsterAI/pull/3588) 在移动端展示远程桌面、云端任务的积分、Token 分项、计价时段及缓存节省，并支持诊断信息复制；缺少明细的旧记录沿用原有展示。
- **鸿蒙订阅体验对齐**：[PR #3590](https://github.com/netease-youdao/LobsterAI/pull/3590) 调整试用优惠、员工折扣和首页推荐展示，并加入购买资格重新核验相关交互。
- **桌面交互清理**：[PR #3585](https://github.com/netease-youdao/LobsterAI/pull/3585) 移除图片/视频生成菜单旁含义不明的状态点，保留已有选中标识。

### 发布准备

[PR #3593](https://github.com/netease-youdao/LobsterAI/pull/3593) 汇总了发布分支的 **56 个提交**，涉及 DeepSeek Harness 升级至 `0.3.0-rc.5`、内部 Electron 桥接迁移至 native host IPC，以及启动、工作区恢复和取消流程改进。

**整体评价**：本轮进展以跨端体验对齐和运行稳定性治理为主；尚无新 Release，不能将上述改动等同于用户已可获得的正式版本。

## 3. 社区热点

| 条目 | 可见互动 | 背后诉求 |
|---|---|---|
| [Issue #3592：为定时任务设置工作目录](https://github.com/netease-youdao/LobsterAI/issues/3592) | 1 条评论、0 个 👍，当前开放 | 用户希望每个定时任务能够指定独立目录，而不是运行时回退到 Agent 的工作目录，以提高自动化行为的可预期性。 |
| [PR #3593：发布分支回流](https://github.com/netease-youdao/LobsterAI/pull/3593) | 评论数缺失、0 个 👍 | 从变更范围看是本轮维护重点，但不能据此认定为讨论热点。 |

**热度判断限制**：所有 PR 的评论数均为 `undefined`，不能按“0 评论”处理，也无法可靠比较 PR 讨论热度。唯一 Issue 仅有 1 条评论，尚不足以判断为广泛社区共识。

## 4. Bug 与稳定性

以下按**用户影响推定优先级**排序，非项目官方严重性评级。本窗口没有新增 Bug 类 Issue，问题主要来自修复 PR 描述；未见明确崩溃报告。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **高** | 多 Agent 消息使已空闲会话仍被判为结果待确认，直接阻塞后续输入。 | 已有 [#3591](https://github.com/netease-youdao/LobsterAI/pull/3591)，已关闭，合并及发布待确认。 |
| **中高** | 调整任务方向时，停止回执与队列续接存在时序边界，影响消息是否在正确轮次执行。 | 已有 [#3587](https://github.com/netease-youdao/LobsterAI/pull/3587)，已关闭。 |
| **中** | 长会话裁剪导致工具结果重复呈现、计数及历史耗时异常。 | 已有 [#3586](https://github.com/netease-youdao/LobsterAI/pull/3586)，已关闭。 |
| **中** | 移动端返回前台后阅读位置丢失、产物图片预览失败，以及 HTML 文件被误判为内容变化。 | 已有 [#3589](https://github.com/netease-youdao/LobsterAI/pull/3589)，已关闭。 |
| **低** | 媒体生成菜单状态点含义不清，造成界面理解负担。 | 已有 [#3585](https://github.com/netease-youdao/LobsterAI/pull/3585)，已关闭。 |

**健康度信号**：修复描述包含边界场景测试、诊断日志与旧数据兼容措施，工程验证意识较强。不过，各 PR 测试可能重叠，不宜相加作为独立覆盖规模；也缺少发布后故障率来验证实际改善。

## 5. 功能请求与路线图信号

- **明确新增需求：定时任务独立工作目录。**  
  [Issue #3592](https://github.com/netease-youdao/LobsterAI/issues/3592) 来自 macOS 26、应用版本 `2026.12.22` 场景。当前任务不能单独设置目录，会回退到 Agent 工作目录。本批数据没有对应实现 PR，**暂无证据表明已排入下一版本**。

- **较强近期交付信号：移动端用量透明度和跨端体验一致性。**  
  [#3588](https://github.com/netease-youdao/LobsterAI/pull/3588)、[#3589](https://github.com/netease-youdao/LobsterAI/pull/3589)、[#3590](https://github.com/netease-youdao/LobsterAI/pull/3590) 已有具体实现描述，说明这些方向已进入实现或交付流程，但仍需确认合并与发布状态。

- **持续投入方向：运行时恢复与可观测性。**  
  [#3591](https://github.com/netease-youdao/LobsterAI/pull/3591)、[#3587](https://github.com/netease-youdao/LobsterAI/pull/3587)、[#3586](https://github.com/netease-youdao/LobsterAI/pull/3586) 均强化状态处理或日志，显示维护重心正在向复杂 Agent 工作流的可靠性倾斜；这属于变更趋势，不是官方路线图承诺。

## 6. 用户反馈摘要

当前可确认的直接反馈仅来自 [Issue #3592](https://github.com/netease-youdao/LobsterAI/issues/3592)：

- **使用场景**：在 macOS 上创建 scheduled task。
- **真实痛点**：无法为任务指定工作目录，只能沿用 Agent 的目录配置。
- **期望体验**：创建任务时即可明确指定运行位置，减少对隐式默认值的依赖。

数据未包含该 Issue 的评论正文，因此不能提炼评论者态度、维护者承诺或用户满意度。其余稳定性痛点来自 PR 的问题描述，不能替代独立用户反馈。

## 7. 待处理积压

**本批数据无法识别长期未响应积压**：只覆盖过去 24 小时，没有历史开放列表或最后维护者响应时间。

建议维护者优先核实：

1. **回应定时任务目录需求**：在 [Issue #3592](https://github.com/netease-youdao/LobsterAI/issues/3592) 中明确是否接受，并澄清默认目录、目录失效及权限校验行为。该条为新需求，不应标为长期积压。
2. **澄清发布回流结果**：核实 [PR #3593](https://github.com/netease-youdao/LobsterAI/pull/3593) 是已合并还是关闭未合并，并说明对应发布安排。
3. **跟踪高影响修复是否交付**：优先确认会话阻塞修复 [#3591](https://github.com/netease-youdao/LobsterAI/pull/3591) 和任务停止续接修复 [#3587](https://github.com/netease-youdao/LobsterAI/pull/3587) 的目标版本及发布后表现。

---

**综合结论**：LobsterAI 本轮呈现“**代码维护活跃、稳定性治理集中、社区反馈样本有限**”的状态。8 条更新 PR 均由同一作者提交，说明本窗口贡献较集中，但不足以推断长期维护者结构。当前最值得关注的是：已关闭 PR 的实际合并与交付情况，以及定时任务工作目录需求能否获得明确回应。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-12-26

> 项目：[moltis-org/moltis](https://github.com/moltis-org/moltis)  
> 统计口径：基于提供的过去 24 小时更新数据。两条 PR 的创建及更新时间均标注为 2026-12-25，以下按其被纳入本次统计窗口处理；不推断具体时区。

## 1. 今日速览

过去 24 小时，Moltis 共记录 **2 条 PR 更新、0 条 Issue 更新、0 个新版本**，整体呈现低量、以代码贡献为主的活跃状态。工作主要集中在定时任务调度实现重构，以及新增 AI/ML API 模型提供商和托管 MCP 服务入口。两条 PR 中，1 条处于开放状态，另 1 条标记为关闭，但数据未提供合并标记，**不能将关闭直接视为功能已落地**。当前样本未出现新增 Bug 或用户反馈，亦不足以据此判断整体稳定性或长期社区健康度。  
来源：[PR #1426](https://github.com/moltis-org/moltis/pull/1426) · [PR #1425](https://github.com/moltis-org/moltis/pull/1425)

## 2. 项目进展

### 定时任务调度重构：PR 已关闭，是否合并待确认

**[#1426 — refactor(cron): compute run times with moonkit-schedule](https://github.com/moltis-org/moltis/pull/1426)**  
作者：`penso`｜状态：**CLOSED**

- **变更内容**：提议使用 MIT 许可的 `moonkit-schedule` crate 计算 cron 任务的下次运行时间，替代 `moltis-cron` 中重复维护的规则实现。
- **接口影响**：摘要明确说明 `compute_next_run` 保持原有签名；但仅凭接口不变，不能确认调度行为完全兼容。
- **工程价值**：若被合并，有望减少重复逻辑及调度规则的维护成本。
- **落地判断**：本次数据仅能确认 PR 已关闭，无法确认是否进入主分支。因此，今日可确认的是该提案已结束开放处理，不能计作已交付改进。

**整体进展判断**：本日变更方向覆盖内部可维护性与外部服务接入，但尚无可从数据中确认的已合并成果或发布交付。  
来源：[PR #1426](https://github.com/moltis-org/moltis/pull/1426) · [PR #1425](https://github.com/moltis-org/moltis/pull/1425)

## 3. 社区热点

当前两条 PR 的评论数字段均为 `undefined`，👍 均为 **0**，因此无法按讨论热度、评论量进行有效排名。以下是**值得关注的议题**，而非已证实的社区热点。

| 议题 | 可见信号 | 背后的需求或工程动机 |
|---|---|---|
| [AI/ML API 与托管 MCP 接入 #1425](https://github.com/moltis-org/moltis/pull/1425) | 开放中的功能 PR，由 `Lookoff-AIMLAPI` 提交 | 扩展模型服务选择，并提升托管 MCP 服务的可发现性与接入便利性。尚无评论可验证用户需求规模。 |
| [cron 调度逻辑复用 #1426](https://github.com/moltis-org/moltis/pull/1426) | 已关闭的重构 PR，由 `penso` 提交 | 减少重复调度规则，改善实现的一致性与维护成本；未提供关闭原因或评审讨论。 |

## 4. Bug 与稳定性

**本次数据未包含可按严重程度排序的 Bug、崩溃或回归报告，也未提供明确关联的修复 PR。** 这仅表示统计样本中没有相关记录，不代表项目不存在稳定性问题。  
核查入口：[项目 Issues](https://github.com/moltis-org/moltis/issues)

与稳定性相关的主要变更是 [cron 重构 #1426](https://github.com/moltis-org/moltis/pull/1426)。若该变更实际合并，建议关注调度边界条件及行为兼容性的测试结果；这是变更审查建议，并非已发现的缺陷。

## 5. 功能请求与路线图信号

### AI/ML API 内置支持与托管 MCP 服务入口

**[#1425 — feat(providers): add AI/ML API provider and hosted MCP server entry](https://github.com/moltis-org/moltis/pull/1425)**  
作者：`Lookoff-AIMLAPI`｜状态：**OPEN**

提案包括：

- 将 **AI/ML API** 作为内置的 OpenAI 兼容提供商；
- 默认使用 `https://api.aimlapi.com/v1`；
- 通过 `AIMLAPI_API_KEY` 配置凭据，并支持可选的 `AIMLAPI_BASE_URL`；
- 将其托管 MCP 服务加入 **Popular MCP Servers**；
- 使用表驱动的 `OpenAiCompatDef` 接入方式。

**路线图信号**：该 PR 为更多模型提供商和 MCP 服务接入提供了具体实现提案。它是本次数据中最明确的待交付功能候选，但缺少评审、CI、里程碑及维护者承诺信息，**不能判断是否会纳入下一版本**。  
来源：[PR #1425](https://github.com/moltis-org/moltis/pull/1425)

## 6. 用户反馈摘要

本次没有 Issue 或 Issue 评论内容，PR 评论数字段也不可用，因此无法提炼真实用户的痛点、满意度或具体使用体验。AI/ML API 接入与 cron 逻辑复用只能视为贡献者提出的功能及工程方向，不宜替代用户反馈。  
来源：[项目 Issues](https://github.com/moltis-org/moltis/issues) · [PR #1425](https://github.com/moltis-org/moltis/pull/1425) · [PR #1426](https://github.com/moltis-org/moltis/pull/1426)

## 7. 待处理积压

当前数据不含长期未响应的 Issue 或 PR，**无法识别历史积压或评估维护者响应时效**。两条 PR 均创建于 2026-12-25，不应归类为长期积压。

| 关注项 | 建议后续动作 |
|---|---|
| [开放 PR #1425](https://github.com/moltis-org/moltis/pull/1425) | 确认接入范围、配置约定与验证情况，明确是否接受该贡献。 |
| [已关闭 PR #1426](https://github.com/moltis-org/moltis/pull/1426) | 核实是否合并及关闭原因，避免下游将未合并提案误记为已交付功能。 |

---

**健康度结论**：本日可见少量代码贡献活动，方向涉及维护性改进与集成扩展；暂无可确认的发布交付或新增缺陷信号。由于合并状态、评论、CI 及历史积压数据不足，当前更适合判断为“**有开发活动，交付与反馈信号有限**”，而非对项目健康度作强结论。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-12-26｜统计窗口：所提供的过去 24 小时数据**

> **数据口径**：本报基于提供的快照，条目时间均显示为 2026-12-25。项目名称按需求使用 CoPaw，但源数据中的仓库与发布链接均指向 **agentscope-ai/QwenPaw**，下文保留原始链接。PR 的 `CLOSED` 不等于已合并；发布说明被截断、评论正文缺失的部分，不作推断。

## 1. 今日速览

过去 24 小时共更新 **8 条 Issue、10 条 PR，并发布 1 个版本**，社区贡献较活跃，工作重心明显偏向稳定性修复。Console 是最集中的问题区域，涉及金额与范围文本渲染、发送交互、页面自动刷新及历史记录滚动。[相关 PR：#9495](https://github.com/agentscope-ai/QwenPaw/pull/9495)

ACP 会话可见性和输入框清空延迟均已出现对应修复 PR，说明部分用户反馈能较快转化为代码贡献，但目前仍待合并。[#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491) · [#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490)

**整体健康度判断：贡献活跃、修复响应积极，但修复落地与发布验证仍需跟进。** 尤其应关注命令安全检查、决策压缩和 Cron 状态恢复问题；现有数据无法确认本日实际合并数量。[#9492](https://github.com/agentscope-ai/QwenPaw/pull/9492) · [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) · [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)

## 2. 版本发布

### [v2.3.1.post1](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1.post1)

可见发布说明包含两项明确更新：

| 更新 | 内容与影响 |
|---|---|
| Creator 功能更新 | 发布说明记录 Creator 2.1.0，包含视频复刻与网关媒体相关能力；具体接口和使用范围未在摘要中展开。[#9192](https://github.com/agentscope-ai/QwenPaw/pull/9192) |
| Cron 时区修复 | 修复跨时区比较重复任务截止时间的问题，涉及定时任务的时间判断正确性。[#9245](https://github.com/agentscope-ai/QwenPaw/pull/9245) |

**破坏性变更与迁移注意事项：**
- 可见内容未提及破坏性变更或必须执行的迁移步骤，**但不能据此确认不存在**；发布说明在第三项开头即被截断，应以[完整发布页](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1.post1)为准。
- 安装验证工单仍为 OPEN，快照未提供跨平台验证结果，不能视为已全部通过。[#9483](https://github.com/agentscope-ai/QwenPaw/issues/9483)
- 有用户报告输入框延迟清空在 **2.3.1 和 2.3.1.post1** 均可复现，而 2.3.0 未出现；对聊天交互敏感的部署应重点回归测试。[#9489](https://github.com/agentscope-ai/QwenPaw/issues/9489)

## 3. 项目进展

### 今日已关闭的重要 PR

| PR | 推进方向 | 状态解读 |
|---|---|---|
| [#9488：金额按普通文本显示](https://github.com/agentscope-ai/QwenPaw/pull/9488) | 处理两个美元金额之间文本被误识别为数学公式的问题 | CLOSED，未提供合并标记 |
| [#9487：避免金额解析为 LaTeX](https://github.com/agentscope-ai/QwenPaw/pull/9487) | 针对相同类别的货币文本渲染问题提出修复 | CLOSED，未提供合并标记 |

对应的金额渲染 Issue [#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484) 也已关闭，说明该问题的跟踪状态发生了推进；但没有关闭原因、合并信息或版本归属，**不能宣称修复已经进入发布版**。

### 已形成修复方案、尚待合并

- **ACP 与 Web Console 会话贯通**：将非临时 ACP 会话登记到 `chats.json`，让外部客户端发起的会话出现在 Web 列表中。[#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491)
- **聊天发送体验优化**：在等待状态查询或响应头之前清空输入框，避免用户二次点击误触 Stop。[#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490)
- **工具结果裁剪兼容修复**：适配 AgentScope 2.0 的 `ToolCallBlock.input`，使文件扩展名豁免配置能正确生效。[#9493](https://github.com/agentscope-ai/QwenPaw/pull/9493)

**进展评价**：本日主要是缺陷收敛与兼容性补强，而非大规模功能扩张。候选修复较充足，但实际交付程度仍取决于评审、合并与回归验证。

## 4. 社区热点

按 **Issue 评论数** 排序；PR 评论数为 `undefined`，不能参与热度排名。全部条目 👍 均为 0，暂无点赞维度的热点差异。

| 议题 | 评论数 | 背后的诉求 |
|---|---:|---|
| [#9484：美元金额误渲染，已关闭](https://github.com/agentscope-ai/QwenPaw/issues/9484) | 4 | 费用、订阅价格和模型成本回答需要准确保留金额与正文，不能被数学排版吞掉 |
| [#9494：Cron 重启后状态丢失](https://github.com/agentscope-ai/QwenPaw/issues/9494) | 3 | 用户需要跨重启保留任务运行状态，以便判断执行结果和排障 |
| [#9481：发送或流式回复期间页面自动刷新，已关闭](https://github.com/agentscope-ai/QwenPaw/issues/9481) | 3 | 用户重视长回复与工具执行过程中的会话连续性，非预期刷新会削弱可靠性感知 |

讨论集中于**日常使用的可信度和可观测性**，而不是单纯追求更多模型或功能入口。

## 5. Bug 与稳定性

以下为依据潜在影响给出的**建议排查优先级**，不是维护者官方定级。

| 优先级 | 问题与影响 | 当前状态 / Fix PR |
|---|---|---|
| 高 | **递归删除命令安全检查存在解析遗漏**：PR 描述涉及 shell 包装、带引号及多行目标的识别问题，可能影响危险操作拦截 | 修复 PR OPEN；尚未验证影响范围。[#9492](https://github.com/agentscope-ai/QwenPaw/pull/9492) |
| 高 | **模型配额错误导致无法使用**：报告者称持续遇到 `MODEL_QUOTA_EXCEEDED`；目前无法区分服务配额、配置问题或项目缺陷 | OPEN；本批数据未见 fix PR。[#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) |
| 高 | **决策压缩未产生有效折叠**：报告者认为 ReMe 提问措辞使过时、重复证据仍被保留，可能削弱上下文压缩效果 | OPEN；未见 fix PR，根因尚待确认。[#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) |
| 中高 | **Console 非预期整页刷新**：发生在发送消息或流式生成时，影响交互连续性 | Issue CLOSED；未提供对应 fix PR 或关闭原因。[#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481) |
| 中 | **Cron 重启后显示“从未运行”**：执行历史已持久化，但内存状态未恢复，影响状态展示与运维判断，不等同于任务未执行 | OPEN；未见 fix PR。[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) |
| 中 | **ACP 会话在 Web 列表不可见**：会话及转录已保存，但缺少索引登记 | Issue OPEN；已有 OPEN 修复 [#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491)。[Issue #9485](https://github.com/agentscope-ai/QwenPaw/issues/9485) |
| 中 | **输入框延迟清空、二次点击误停止**：用户报告为相对 2.3.0 的回归 | Issue OPEN；已有 OPEN 修复 [#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490)。[Issue #9489](https://github.com/agentscope-ai/QwenPaw/issues/9489) |
| 中 | **工具结果裁剪豁免失效**：实际数据结构与字段读取方式不匹配 | 修复 PR OPEN。[#9493](https://github.com/agentscope-ai/QwenPaw/pull/9493) |
| 中低 | **Markdown 误解析**：美元金额被识别为公式；单个 `~` 配对后被识别为删除线 | 金额相关 PR 已关闭但合并未知；波浪号修复 OPEN。[#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) · [#9495](https://github.com/agentscope-ai/QwenPaw/pull/9495) |
| 低 | **平台识别与显示细节**：Python 3.11 下 Windows 11 识别，以及高缩放下历史消息的一像素跳动 | 两项修复均 OPEN。[#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482) · [#9479](https://github.com/agentscope-ai/QwenPaw/pull/9479) |

本批数据没有明确的进程崩溃报告，不宜把页面刷新或配额报错归类为崩溃。

## 6. 功能请求与路线图信号

今日 Issue 以缺陷报告和运行体验改进为主，**未出现明确、独立的大型新功能请求**。从现有 PR 可见三个近期方向：

- **模型思考控制更精细化**：阿里云模型目录的 thinking 控制声明根据实际 API 探测补全，表明项目在加强模型能力配置与服务端行为的一致性。已有实现 PR，具备进入后续版本的候选条件，但无合并承诺。[#9486](https://github.com/agentscope-ai/QwenPaw/pull/9486)
- **多入口会话统一管理**：ACP 会话索引修复将改善外部客户端与 Web Console 的协同体验，属于跨入口使用流程的补齐。[#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491)
- **长期运行与上下文管理可靠性**：Cron 状态恢复、决策压缩有效性反映用户对持续运行助手的要求正在提高；两者尚未在本批数据中出现 fix PR，交付确定性低于已有实现的项目。[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) · [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496)

## 7. 用户反馈摘要

> 未提供评论正文，以下仅提炼 Issue 标题和描述中的明确反馈，不将其包装为评论共识。

- **聊天操作需要即时、可预测的反馈**：发送后文本仍停留在输入框，会让用户误以为没有发送成功，继而误触停止按钮。[#9489](https://github.com/agentscope-ai/QwenPaw/issues/9489)
- **数据已保存，不代表用户能找到**：ACP 用户的会话执行与转录持久化正常，但 Web 列表不可见，形成“功能完成、管理入口缺失”的割裂体验。[#9485](https://github.com/agentscope-ai/QwenPaw/issues/9485)
- **后台状态必须经得起重启**：Cron 用户希望重启后仍能查看最近运行时间、状态和错误，而不是重新变成“从未运行”。[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)
- **高级能力需要可验证的收益**：决策压缩报告提供多轮测试结果，诉求不仅是开关可用，更是实际产生压缩效果。[#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496)

现有材料主要体现问题反馈，没有足够证据总结用户满意度或整体情绪趋势。

## 8. 待处理积压

**无法确认长期积压**：本批条目均创建或更新于 2026-12-25，且缺少完整响应记录，不能据此判定“长期未响应”。当前更适合列为近期跟进队列：

| 待跟进事项 | 建议动作 |
|---|---|
| [发布安装验证 #9483](https://github.com/agentscope-ai/QwenPaw/issues/9483) | 核实各平台验证结果；快照中未见截止后的结论 |
| [安全检查修复 #9492](https://github.com/agentscope-ai/QwenPaw/pull/9492) | 优先完成影响范围确认、回归测试和评审 |
| [决策压缩 #9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) | 将报告中的测试整理为可重复用例，明确与 ReMe 的修复边界 |
| [Cron 状态恢复 #9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) | 明确恢复逻辑，并补充重启前后状态一致性测试 |
| [配额错误 #9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) | 请求脱敏错误日志、模型与供应商配置，先完成问题分流 |
| [金额修复 #9487](https://github.com/agentscope-ai/QwenPaw/pull/9487) · [#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) | 补充关闭原因、最终采用方案与发布版本，形成可追踪闭环 |

**维护重点建议：先确认安全与发布验证，再推动已有修复落地，最后补齐问题关闭原因和版本归属。** 这将比单纯增加关闭数量更直接地提升项目的交付可信度。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-26**  
**项目：**[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

> **统计口径：**基于所提供的过去 24 小时数据。共更新 1 条 Issue、25 条 PR，其中仅提供了 20 条 PR 明细；PR 评论数为 `undefined`，不能视为零，也无法据此进行讨论热度排名。以下所有修复与新增功能均仍处于待合并状态。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **25 条 PR 更新、1 条 Issue 更新**，贡献侧较活跃，但没有 PR 合并或关闭，也没有新版本发布，因此本日报窗口内尚无已交付成果。已展示的 20 条 PR 中，18 条为修复类、2 条为功能类，工作重点明显偏向渠道适配、工具参数校验和运行时行为一致性。新增功能主要涉及远程 MCP OAuth 登录体验和 CommentLLM 提供商接入，体现出部署适应性与模型生态扩展方向。整体健康度表现为“**提交活跃、修复覆盖面广，但审查与交付进度仍待观察**”，单日数据不足以认定存在长期积压。  
相关：[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls) · [Issue 列表](https://github.com/zeroclaw-labs/zeroclaw/issues)

## 2. 项目进展

### 已交付进展：本窗口内无合并记录

今日没有合并或关闭的重要 PR，不能将下列改动视为已经进入主分支或正式版本。当前进展主要体现在待审方案的积累，集中于以下方向：

| 方向 | 待合并进展 | 预期价值 |
|---|---|---|
| MCP 身份认证 | 增加粘贴 URL 的登录回退方式，以及 `zeroclaw mcp signin/status/signout` 命令 | 缓解容器、远程环境下浏览器无法访问本机回环监听器的问题。[#13714](https://github.com/zeroclaw-labs/zeroclaw/pull/13714) |
| 记忆检索 | SQLite `memory_recall` 按单次请求的 `search_mode` 执行查询嵌入与排序 | 使工具声明与实际检索行为一致。[#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708) |
| 会话配置生效 | 执行 `/new` 时重新加载工作区文件 | 减少修改 `MEMORY.md`、`SOUL.md`、`USER.md` 后必须重启的情况。[#13705](https://github.com/zeroclaw-labs/zeroclaw/pull/13705) |
| 用量可观测性 | 补齐 OpenAI 两类 API 的 `reasoning_tokens` 读取 | 提高推理 Token 用量统计完整性；不能据此认定已有计费错误。[#13711](https://github.com/zeroclaw-labs/zeroclaw/pull/13711)、[#13710](https://github.com/zeroclaw-labs/zeroclaw/pull/13710) |

**进展判断：**候选修复已覆盖多个日常使用环节，但实际推进幅度仍需以合并、测试与发布结果衡量。

## 3. 社区热点

**无法可靠评选“评论最多”或“讨论最热”的条目。**唯一 Issue 为 0 评论、0 点赞；已展示 PR 均为 0 点赞，但评论数缺失。以下按影响范围选取关注议题，不代表热度排名。

- **远程部署下的 MCP 登录可用性。**现有流程依赖浏览器访问 `127.0.0.1:<port>`，且需在交互式智能体回合中触发。新增回退登录与独立 CLI 命令，反映出容器和远程部署场景对独立认证管理的需求。该 PR 标记为 `size:XL`，值得重点审查。[#13714](https://github.com/zeroclaw-labs/zeroclaw/pull/13714)
- **管理界面与运行状态的一致性。**“Reload daemon”之后工具目录缓存不失效，使权限网格可能继续显示旧目录；已有对应修复方案。这是本次数据中最清晰的“问题报告—修复 PR”配对。[Issue #13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698) · [PR #13699](https://github.com/zeroclaw-labs/zeroclaw/pull/13699)
- **跨渠道对话质量。**Bluesky 线程根节点、Reddit 回复目标，以及 Slack/Discord 代码块拆分均有修复提案，说明渠道适配工作正细化到对话结构与内容呈现层面。[#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713) · [#13702](https://github.com/zeroclaw-labs/zeroclaw/pull/13702) · [#13707](https://github.com/zeroclaw-labs/zeroclaw/pull/13707) · [#13694](https://github.com/zeroclaw-labs/zeroclaw/pull/13694)

## 4. Bug 与稳定性

以下按**已标注严重度及潜在影响**分层排列。除第一项的 S2 来自 Issue 原文外，其余仅为分析性分组，并非项目官方定级；未提供崩溃或已确认回归的证据。

| 优先关注层级 | 问题与影响 | 修复状态 |
|---|---|---|
| **已标注 S2：行为退化** | Web Dashboard 在守护进程重载后不刷新工具目录缓存，可能导致权限界面显示过时信息。现有材料不能证明后端权限执行失效。 | [Issue #13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698)；已有待合并修复 [#13699](https://github.com/zeroclaw-labs/zeroclaw/pull/13699) |
| **优先核查：错误信息处理** | OpenRouter 流式路径将原始 HTTP 错误响应体写入错误信息，PR 拟进行清理。是否存在实际敏感信息暴露，仍需审查确认。 | 待合并 [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) |
| **配置与检索正确性** | WebUI 将 `chat_template_kwargs`、`provider_extra` 保存为字符串而非结构化 TOML 对象；SQLite 记忆检索忽略单次 `search_mode`。 | 待合并 [#13706](https://github.com/zeroclaw-labs/zeroclaw/pull/13706)、[#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708) |
| **工具输入校验** | 多个工具对错误类型静默回退或继续传递参数，可能造成意外阻塞、默认超时或请求行为不符预期。涉及 A2A/LLM 参数、Composio 对象参数、人工交互超时及 LinkedIn 定时参数。 | 待合并 [#13701](https://github.com/zeroclaw-labs/zeroclaw/pull/13701)、[#13700](https://github.com/zeroclaw-labs/zeroclaw/pull/13700)、[#13697](https://github.com/zeroclaw-labs/zeroclaw/pull/13697)、[#13696](https://github.com/zeroclaw-labs/zeroclaw/pull/13696) |
| **消息语义与时间正确性** | Bluesky/Reddit 回复定位不准确；邮件 Date 头 UTC 偏移被丢弃；iMessage tapback 记录需要过滤。 | 待合并 [#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713)、[#13702](https://github.com/zeroclaw-labs/zeroclaw/pull/13702)、[#13709](https://github.com/zeroclaw-labs/zeroclaw/pull/13709)、[#13703](https://github.com/zeroclaw-labs/zeroclaw/pull/13703) |
| **输出与展示正确性** | `http_request` 输出响应头名称而非实际值；Slack/Discord 拆分长消息时未保持代码围栏平衡。 | 待合并 [#13704](https://github.com/zeroclaw-labs/zeroclaw/pull/13704)、[#13707](https://github.com/zeroclaw-labs/zeroclaw/pull/13707)、[#13694](https://github.com/zeroclaw-labs/zeroclaw/pull/13694) |

**稳定性信号：**多项修复针对“接受了输入或执行了操作，但结果与预期不一致”的问题。相较显式报错，这类问题更难被用户察觉，值得补充参数边界与端到端行为测试。

## 5. 功能请求与路线图信号

本次没有独立的新功能请求 Issue；以下信号来自已提交 PR，**不等于维护者已承诺纳入下一版本**。

- **认证流程独立化、适配远程环境。**MCP 登录管理已有具体实现提案，是最明确的新功能候选；但改动规模较大，合并时间仍取决于审查结果。[#13714](https://github.com/zeroclaw-labs/zeroclaw/pull/13714)
- **扩展模型提供商生态。**新增 `commentllm` 提供商入口，使用 OpenAI Chat Completions 兼容接口与 Bearer Token 认证，旨在减少用户配置通用自定义提供商的步骤。[#13695](https://github.com/zeroclaw-labs/zeroclaw/pull/13695)
- **强化“配置修改后可及时生效”的体验。**`/new` 重载工作区文件，以及 daemon 重载后的工具目录失效处理，显示出减少重启依赖、改善状态同步的方向。[#13705](https://github.com/zeroclaw-labs/zeroclaw/pull/13705) · [#13699](https://github.com/zeroclaw-labs/zeroclaw/pull/13699)

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论内容**，因此无法给出评论层面的满意度、共识或情绪判断。可确认的反馈与使用场景如下：

- **直接用户报告：重载操作没有带来预期的界面刷新。**唯一 Issue 指出，在风险配置页面查看工具权限时，工具目录缓存不会在“Reload daemon”后失效。这体现出用户对“重载后界面应反映当前状态”的明确预期。[#13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698)
- **PR 描述反映的场景，并非评论反馈：**远程/容器环境需要不依赖浏览器直连回环端口的认证方式；经常编辑人格、用户与记忆文件的用户希望新会话立即采用修改。这些需求已有实现提案，但不能据此推断受影响用户规模。[#13714](https://github.com/zeroclaw-labs/zeroclaw/pull/13714) · [#13705](https://github.com/zeroclaw-labs/zeroclaw/pull/13705)

## 7. 待处理积压与维护建议

**现有数据无法识别长期未响应的积压。**已展示条目均创建于 12 月 25—26 日，且缺少审查、CI、维护者回复及完整历史信息；25 条开放更新 PR 也不等于项目全部开放 PR 数量。相关：[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)

建议近期关注：

1. **优先闭环唯一明确上报的 S2 问题。**核验缓存失效修复能否覆盖重载后刷新及并发请求场景，并在验证后关联关闭 Issue。[#13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698) · [#13699](https://github.com/zeroclaw-labs/zeroclaw/pull/13699)
2. **集中审查同类参数校验修复。**统一错误类型、缺省值和错误提示策略，避免工具之间形成不同约定。[#13701](https://github.com/zeroclaw-labs/zeroclaw/pull/13701) · [#13700](https://github.com/zeroclaw-labs/zeroclaw/pull/13700) · [#13697](https://github.com/zeroclaw-labs/zeroclaw/pull/13697)
3. **为大型认证功能与小型正确性修复分配独立审查节奏。**MCP OAuth 为 XL 级变更，而用量统计等修复规模较小，可分别评估风险与验证要求。[#13714](https://github.com/zeroclaw-labs/zeroclaw/pull/13714) · [#13710](https://github.com/zeroclaw-labs/zeroclaw/pull/13710)

**结论：**今日属于“高贡献输入、待审查兑现”的维护窗口。下一步最值得跟踪的不是 PR 数量继续增长，而是已报告缺陷能否完成验证闭环，以及这些候选修复何时进入主分支和发布版本。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*