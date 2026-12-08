# OpenClaw 生态日报 2026-12-08

> Issues: 27 | PRs: 48 | 覆盖项目: 13 个 | 生成时间: 2026-12-08 08:32 UTC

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

# OpenClaw 项目动态日报｜2026-12-08

> 基于提供的过去 24 小时 GitHub 快照整理。统计总量沿用数据概览；PR 仅提供部分明细，且评论数字段为 `undefined`，因此无法可靠排名 PR 讨论热度。`CLOSED` 不等同于已合并，下文不将关闭记录直接视为修复交付。

## 1. 今日速览

- **开发活动密集，主线围绕可靠性与权限透明度展开。** 过去 24 小时有 **27 条 Issue 更新**，其中新开/活跃 23 条、关闭 4 条；另有 **48 条 PR 更新**，其中待合并 43 条、已合并/关闭 5 条。[项目仓库](https://github.com/openclaw/openclaw)
- 发布 **v2026.12.6-beta.3**，重点改善云端新会话首轮排队、子任务等待状态和大型会话列表分页，继续补强智能体运行的基础可靠性。[版本说明](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.3)
- 风险集中在 **Windows Gateway 卡死、跨会话消息无回复，以及审批信息展示不完整**。其中跨会话消息和移动端审批范围问题已有开放修复 PR，Windows 卡死仍需维护者确认。[#215569](https://github.com/openclaw/openclaw/issues/215569) · [#215600](https://github.com/openclaw/openclaw/issues/215600) · [#215006](https://github.com/openclaw/openclaw/issues/215006)
- **健康度判断：修复响应积极，但待审与验证压力较高。** 多个问题已形成“Issue—复现—修复 PR”链路，不过大量变更仍未合并，不能将修复供给等同于用户侧问题已经消失。[PR 列表](https://github.com/openclaw/openclaw/pulls)

## 2. 版本发布

### v2026.12.6-beta.3：强化会话可靠性

发布说明列出三项重点：

| 更新 | 对用户的意义 | 关联记录 |
|---|---|---|
| 云端新会话保留第一个排队轮次 | 降低会话刚建立时首条请求丢失的风险 | [#214186](https://github.com/openclaw/openclaw/pull/214186) |
| 请求方完成后，子任务等待保持关闭 | 避免等待状态在任务结束后错误恢复 | [#213880](https://github.com/openclaw/openclaw/pull/213880) |
| 大型会话列表返回完整分页 | 提高会话数量较多时的列表完整性 | [#212095](https://github.com/openclaw/openclaw/pull/212095) |

该组更新由 **@steipete** 编写，发布说明感谢 **@daniel-lxs、@vincent**。

**破坏性变更与迁移：** 提供的发布说明片段未列出破坏性变更、配置迁移或数据库迁移要求；这不代表完整版本没有其他注意事项。由于仍为 Beta，建议升级前备份状态目录，并重点回归首条消息、并发子任务和大规模会话列表。[完整版本入口](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.3)

## 3. 项目进展

### 已关闭的重要 PR：结果仍需核实

| PR | 推进内容 | 可确认的状态 |
|---|---|---|
| [#215370](https://github.com/openclaw/openclaw/pull/215370) | 容忍插件 SDK 预热期间的 ESM `require` 竞态，针对多 Discord 账号启动失败 | PR 已关闭，对应 [Issue #215360](https://github.com/openclaw/openclaw/issues/215360) 也已关闭；快照未提供合并信息 |
| [#215560](https://github.com/openclaw/openclaw/pull/215560) | 避免 macOS worker 取消测试等待十分钟，提高测试反馈效率 | PR 已关闭；是否合并、是否由其他提交替代尚不明确 |

其他已关闭问题包括飞书消息工具绕过流式卡片、Windows 卸载报告成功但 Gateway 仍运行，以及插件图标加载延迟。由于缺少关闭原因和合并记录，**只能确认问题已完成状态流转，不能确认修复已进入发布版本**。[#214812](https://github.com/openclaw/openclaw/issues/214812) · [#215093](https://github.com/openclaw/openclaw/issues/215093) · [#215118](https://github.com/openclaw/openclaw/issues/215118)

### 开放 PR：下一阶段的主要增量

- **审批安全与只读边界：** 完整展示 MCP 工具参数、显示移动端审批范围，并阻止只读会话修改持久化技能库。[#215599](https://github.com/openclaw/openclaw/pull/215599) · [#215046](https://github.com/openclaw/openclaw/pull/215046) · [#215594](https://github.com/openclaw/openclaw/pull/215594)
- **会话恢复：** 修复 TUI 启动查询失败后遗忘聊天，以及 Claude CLI 父会话文件消失后的分叉失败。[#215589](https://github.com/openclaw/openclaw/pull/215589) · [#215593](https://github.com/openclaw/openclaw/pull/215593)
- **规模化运行：** 降低大型状态迁移的内存占用，减少大型侧边栏在聊天切换时的会话事件处理工作。[#215607](https://github.com/openclaw/openclaw/pull/215607) · [#215598](https://github.com/openclaw/openclaw/pull/215598)

**整体进展判断：** 今日可明确交付的增量是 Beta 版本中的会话可靠性更新；开放 PR 则形成了覆盖安全、恢复和性能的修复队列，但尚不足以判断下一版本的实际交付规模。

## 4. 社区热点

**互动数据不足以支持“高热度”排名。** 提供的 Issue 中，[飞书流式卡片问题 #214812](https://github.com/openclaw/openclaw/issues/214812) 有 2 条评论，其余大多为 1 条或 0 条，所有展示条目的 👍 均为 0；PR 评论数不可用。以下按影响与问题聚集度选取，而非声称其讨论最热。

1. **多智能体协作中的回复归属。** 用户在其他会话通过 `sessions_send` 发起的运行期间插话，消息可能被并入该运行，却未在原聊天收到回答。诉求是“并发协作不能牺牲当前用户的回复可见性”。已有 [修复 PR #215574](https://github.com/openclaw/openclaw/pull/215574)。[Issue #215600](https://github.com/openclaw/openclaw/issues/215600)
2. **审批必须展示实际授权内容。** 移动端审批卡缺少持续授权、收件人、支付等范围信息；Codex MCP 审批又可能省略大部分工具参数。共同诉求是让用户知道“允许什么”，而不只是获得一个确认按钮。[Issue #215006](https://github.com/openclaw/openclaw/issues/215006) · [PR #215599](https://github.com/openclaw/openclaw/pull/215599)
3. **渠道体验需要一致性。** 飞书消息工具输出没有沿用流式卡片，说明不同执行路径可能产生不一致的交互体验。该问题评论数在所给 Issue 中最高，但仅有 2 条，不能据此推断广泛关注。[Issue #214812](https://github.com/openclaw/openclaw/issues/214812)

## 5. Bug 与稳定性

以下优先级以 Issue 标签为主；“已有 PR”不代表修复已生效。

| 严重程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P0** | Windows Store Gateway 2026.11.12 在 Skills 目录递归监听中卡死，停止响应 HTTP/WebSocket，随后被 watchdog 终止 | 待维护者审查；所给明细未见对应 fix PR。[#215569](https://github.com/openclaw/openclaw/issues/215569) |
| **P1** | `sessions_send` 运行期间用户插话，原聊天收不到回复 | 已有开放 [PR #215574](https://github.com/openclaw/openclaw/pull/215574)，标记证据充分、待维护者查看。[#215600](https://github.com/openclaw/openclaw/issues/215600) |
| **P1，已关闭** | 多 Discord 账号因插件 SDK 的 ESM 竞态无法启动 | Issue 与 [PR #215370](https://github.com/openclaw/openclaw/pull/215370) 均关闭，合并情况未提供。[#215360](https://github.com/openclaw/openclaw/issues/215360) |
| **P2／安全** | iOS、Android 审批卡不展示实际授权范围 | 已有开放 [PR #215046](https://github.com/openclaw/openclaw/pull/215046)；Issue 标记需安全审查。[#215006](https://github.com/openclaw/openclaw/issues/215006) |
| **P2／会话状态** | 父会话 fork 不幂等，失败后留下空记录并复制完整历史 | 待维护者审查；所给明细未见 fix PR。[#215587](https://github.com/openclaw/openclaw/issues/215587) |
| **P2／任务控制** | 整个会话 Stop 后，等待中的定时 cron occurrence 仍留在队列 | 标记已有开放关联 PR，但所给明细没有对应编号。[#215564](https://github.com/openclaw/openclaw/issues/215564) |
| **P2／认证兼容** | Ollama 模型目录刷新丢弃配置的代理请求头 | 已有开放 [PR #215576](https://github.com/openclaw/openclaw/pull/215576)。[#215596](https://github.com/openclaw/openclaw/issues/215596) |
| **P2／升级可靠性** | Linux shell 升级在替代 Gateway 尚未监听时提前验证失败 | 所给明细未见直接对应 fix PR；不要与旧 heartbeat 配置迁移修复混同。[#215583](https://github.com/openclaw/openclaw/issues/215583) |
| **P2／安装策略** | Windows 安装器重新激活用户明确禁用的 Gateway 计划任务 | 已复现、可排队修复；所给明细未见 fix PR。[#215318](https://github.com/openclaw/openclaw/issues/215318) |

另有两项值得单独关注：

- **MCP 信任判定不一致：** 本地闭世界工具被调用时豁免，但通过 `tool_search` / `tool_describe` 发现或检查时仍触发 `MEMORY.md` 隔离。优先级尚未标注，需检查发现、描述、调用三条路径是否使用一致规则。[#215603](https://github.com/openclaw/openclaw/issues/215603)
- **执行结果展示滞后：** Codex Code Mode 脚本已完成且结果已保存，但运行期间 UI 仍显示 “No result available”。现有摘要指向显示状态问题，而非已证实的执行结果丢失。[#215606](https://github.com/openclaw/openclaw/issues/215606)

## 6. 功能请求与路线图信号

| 方向 | 信号 | 下一版本判断 |
|---|---|---|
| **欧洲推理服务接入** | 请求新增 Vora Compute provider，支持 OpenAI 兼容接口、图文输入及模型发现 | 仍为需求阶段，所给数据未见实现 PR；模型规格属于提案描述，尚非已支持能力。[#215605](https://github.com/openclaw/openclaw/issues/215605) |
| **OpenClaw ID 多 relay** | 增加可选 relay 列表，随 iroh home relay 变化更新 Discovery | 已有 PR，证据充分、待维护者查看，是较明确的候选功能；仍未合并。[#215581](https://github.com/openclaw/openclaw/pull/215581) |
| **更透明的授权流程** | MCP 参数、移动端 scope、exec 环境变量覆盖名称同时进入修复队列 | 多端一致性方向明确，但部分变更有兼容性风险或等待作者处理，交付时间不确定。[#215599](https://github.com/openclaw/openclaw/pull/215599) · [#215046](https://github.com/openclaw/openclaw/pull/215046) · [#214878](https://github.com/openclaw/openclaw/pull/214878) |
| **大型会话与长期使用优化** | 导航事件处理、iOS 增量缓存、迁移内存优化 | 多个实现 PR 已出现，显示项目正在处理会话规模增长后的成本问题。[#215598](https://github.com/openclaw/openclaw/pull/215598) · [#215602](https://github.com/openclaw/openclaw/pull/215602) · [#215607](https://github.com/openclaw/openclaw/pull/215607) |

## 7. 用户反馈摘要

> 未提供评论正文，以下仅从 Issue 描述及 PR 中记录的复现场景提炼，不作为评论原话或满意度调查结果。

- **“助手应该记住我正在使用的聊天。”** TUI 一次临时查询失败就覆盖已记忆的会话；Claude CLI 本地历史文件消失则导致分叉中断。痛点是短暂故障造成持续的上下文体验退化。[#215559](https://github.com/openclaw/openclaw/issues/215559) · [#215565](https://github.com/openclaw/openclaw/issues/215565)
- **“停止和禁用必须真正有效。”** cron 等待任务未随 Stop 清理、安装器激活已禁用任务，反映用户对自动化生命周期可控性的要求。[#215564](https://github.com/openclaw/openclaw/issues/215564) · [#215318](https://github.com/openclaw/openclaw/issues/215318)
- **真实部署并非单账号、单 Gateway、直连模型。** 多 Discord 账号、iOS 次级 Gateway、带自定义请求头的 Ollama 代理均暴露边界问题，说明兼容性验证需要覆盖组合配置。[#215360](https://github.com/openclaw/openclaw/issues/215360) · [#215571](https://github.com/openclaw/openclaw/issues/215571) · [#215596](https://github.com/openclaw/openclaw/issues/215596)
- **界面必须准确反映运行状态。** 空闲聊天被计入运行中的子智能体、已完成脚本没有结果展示，都会让用户难以判断任务是否卡住。[#214749](https://github.com/openclaw/openclaw/issues/214749) · [#215606](https://github.com/openclaw/openclaw/issues/215606)

当前资料主要是缺陷与修复记录，**没有足够证据归纳明确的正向满意反馈**。

## 8. 待处理积压

当前快照中的展示条目主要创建于 12 月 7—8 日，缺少首次响应时间及完整历史，**无法确认“长期未响应”积压**。以下是优先跟进队列，而非长期无人处理清单：

1. **优先完成 P0 定性。** Windows Store Gateway 卡死需要确认影响版本、复现条件和缓解措施；该条同时带有发布阻断影响标签，而模板填写“非 Beta blocker”，应统一发布风险判断。[#215569](https://github.com/openclaw/openclaw/issues/215569)
2. **推动高影响、已有证据的修复进入合并决策。** 跨会话无回复修复已标记证据充分、待维护者查看，值得优先审查。[#215574](https://github.com/openclaw/openclaw/pull/215574)
3. **集中审查安全相关变更。** 移动端 scope、完整 MCP 参数和只读技能修改涉及同一授权边界，宜统一检查绕过路径、展示完整性及兼容性。[#215046](https://github.com/openclaw/openclaw/pull/215046) · [#215599](https://github.com/openclaw/openclaw/pull/215599) · [#215594](https://github.com/openclaw/openclaw/pull/215594)
4. **补齐会话 fork 与认证存储生命周期问题的处理结论。** 前者可能累积无效记录，后者会让健康的认证存储短暂报错并建议执行修复，均需要避免误导性恢复操作。[#215587](https://github.com/openclaw/openclaw/issues/215587) · [#215570](https://github.com/openclaw/openclaw/issues/215570)
5. **明确已关闭 PR 的最终去向。** 对插件启动和 macOS 测试修复，补充合并、替代或拒绝原因，有助于用户准确判断修复可用性。[#215370](https://github.com/openclaw/openclaw/pull/215370) · [#215560](https://github.com/openclaw/openclaw/pull/215560)

**结论：** OpenClaw 今日展现出较强的问题发现与修复供给能力，但项目健康度的下一步提升取决于：关闭 P0/P1 风险、完成安全审查，以及把开放修复转化为可验证的发布交付。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-08｜基于所提供的过去 24 小时 GitHub 快照**

> **统计口径：**Issue、PR 数量均为当日更新条目数，不是仓库累计数量；`CLOSED` 不代表已合并。健康度仅评价本次快照中的维护信号，不代表长期项目评级。由于缺少 Stars、贡献者总数、用户量与完整讨论数据，不能据此排名社区总体规模或用户满意度。

## 1. 生态全景

本次覆盖的 **13 个项目中，5 个有可见活动、8 个未观察到活动**，合计有 **32 条 Issue、93 条 PR 更新**，仅 OpenClaw 有新版本发布。OpenClaw 与 Hermes Agent 合计贡献约 **96% 的 Issue 更新、96% 的 PR 更新**，当天开发活动高度集中，但这并不等于它们占据相同比例的用户或贡献者规模。活跃项目的工作重心主要是会话连续性、异常恢复、安全审批和真实部署兼容性，而非单纯增加功能。整体上，今日生态呈现出“**强化既有能力的可靠性与可控性**”的共同方向，实际交付仍受制于评审、回归测试和发布验证。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 当日健康度与主要判断 |
|---|---:|---:|---|---|
| **OpenClaw** | **27** | **48** | **v2026.12.6-beta.3** | 高活跃且有发布；修复供给充分，但 Windows P0、跨会话 P1及安全审查仍有压力 |
| **Hermes Agent** | **3** | **41** | 无 | 高活跃；Desktop 发布前质量收敛与插件适配并行，关键关闭 PR 的合并状态待核实 |
| **NanoBot** | 0 | 2 | 无 | 低量、聚焦型迭代；长度截断恢复与停止提示均待合并 |
| **ZeroClaw** | 2 | 1 | 无 | 低量但暴露高影响问题；工具调用阻断、Slack 静默失联待确认，抓取修复待审 |
| **LobsterAI** | 0 | 1 | 无 | 单点功能推进；System One 模型配置 PR 已关闭，是否交付不明 |
| PicoClaw | 0* | 0* | 未观察到 | 单日无活动，无法判断健康趋势 |
| NanoClaw | 0* | 0* | 未观察到 | 同上 |
| NullClaw | 0* | 0* | 未观察到 | 同上 |
| IronClaw | 0* | 0* | 未观察到 | 同上 |
| TinyClaw / TinyAGI | 0* | 0* | 未观察到 | 同上 |
| Moltis | 0* | 0* | 未观察到 | 同上 |
| CoPaw | 0* | 0* | 未观察到 | 同上 |
| ZeptoClaw | 0* | 0* | 未观察到 | 同上 |
| **合计** | **32** | **93** | **1 个可见版本** | 活跃度高度集中，已交付成果少于变更提案数量 |

\* 根据“过去 24 小时无活动”记为本次快照中的零更新，不表示不存在开放事项或历史积压。

**评审队列值得关注：**OpenClaw 有 43 条、Hermes Agent 有 37 条当日更新 PR 仍待合并；NanoBot 两条、ZeroClaw 一条也仍开放。这说明修复方案正在形成，但不能据此认定相关问题已解决，也不能仅凭一天数据判断评审积压失控。

## 3. OpenClaw 在生态中的定位

### 优势：问题覆盖面广，且具备当日可验证的发布动作

- **维护覆盖面最广。**当天问题涉及云端会话、多智能体通信、Windows Gateway、移动端审批、渠道插件、模型代理认证及大型状态迁移，显示其维护场景具有较高复杂度。
- **从问题报告到修复提案的链路较完整。**跨会话回复丢失、移动端授权范围、Ollama 请求头等问题已有对应开放 PR，体现出较强的修复供给能力。
- **是本次唯一发布新版本的项目。**Beta 版本明确改善首轮排队、子任务等待状态及会话列表分页，提供了比“提交 PR”更强的交付证据；但发布效果仍需实际回归验证。

### 技术路线差异：更突出多端、多渠道与长期会话协同

从今日改动观察，OpenClaw 更像是在维护一个**跨 Gateway、跨客户端、跨会话的助手运行体系**：

- 相比 **NanoBot** 的执行循环恢复，OpenClaw 的维护范围更偏向端到端会话与协作状态管理。
- 相比 **Hermes Agent** 的 Desktop、插件目录和 Goal 工作流，OpenClaw 当天更关注多端授权、多会话通信与后台运行可靠性。
- 相比 **ZeroClaw** 的协议解析、长连接与抓取兼容性，OpenClaw 同时承受更多用户界面、状态生命周期和部署组合问题。
- 相比 **LobsterAI** 的决策模型配置扩展，OpenClaw 当日工作更偏向已有系统的稳定性与安全边界。

这类广度也带来成本：**会话越多、渠道越多、权限路径越多，回归矩阵和状态一致性负担越重。**

### 社区规模：只能确认当日维护活动领先

OpenClaw 的 Issue 更新量明显高于其他项目，但 PR 更新量与 Hermes Agent 接近，分别为 **48 条与 41 条**。因此可以判断其当天维护活动处于第一梯队，**不能进一步断言其贡献者规模、用户规模或社区影响力最大**。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与证据 |
|---|---|---|
| **异常结束与任务恢复** | OpenClaw、NanoBot | OpenClaw 修复首轮排队、等待状态、会话恢复；NanoBot 处理 `finish_reason="length"`、推理耗尽及工具调用截断 |
| **用户控制权与任务生命周期** | OpenClaw、NanoBot、Hermes Agent | Stop 应清理等待任务；停止提示应基于确认；危险命令审批不应阻断后续纠正消息 |
| **授权与完成状态不能只靠模型判断** | OpenClaw、Hermes Agent | OpenClaw 补齐审批 scope、MCP 参数及只读边界；Hermes 用户要求宿主强制验证 Goal 的 `done` 转换，后者仍是需求 |
| **模型兼容性不止于文本生成** | OpenClaw、ZeroClaw、LobsterAI、Hermes Agent | 分别涉及代理认证头、工具调用字段、按提供商模型配置、价格元数据解析 |
| **界面必须准确反映真实运行状态** | OpenClaw、NanoBot、Hermes Agent | 避免已完成却无结果、停止后无说明、最终答案被折叠、旧会话错误上浮 |
| **长期在线与规模化使用** | OpenClaw、ZeroClaw | 大会话分页、缓存和迁移内存优化；Slack 半开连接检测与恢复 |
| **插件与工具接入的兼容、安全边界** | OpenClaw、Hermes Agent、ZeroClaw | MCP 信任规则一致性、Desktop 插件版本约束、网页重定向逐跳校验 |

共同点不是“功能越来越多”，而是**执行、授权、展示和恢复路径需要保持一致**。这些问题在任务跨越模型、工具、宿主和聊天渠道时尤其明显。

## 5. 差异化定位分析

以下是依据当日动态形成的能力侧重画像，并非完整产品架构评测。

| 项目 | 可见功能侧重 | 更相关的用户群体 | 当日暴露的关键工程边界 |
|---|---|---|---|
| **OpenClaw** | 多渠道助手、多会话协作、跨端授权与持续运行 | 多平台个人助手用户、复杂部署与自动化使用者 | Gateway、会话路由、子任务、持久化状态与权限一致性 |
| **Hermes Agent** | Desktop 体验、插件生态、Goal 工作流与可观测性 | 桌面用户、插件开发者、工作流集成者 | 桌面呈现与插件兼容、宿主状态转换、跨渠道审批 |
| **NanoBot** | 执行器韧性与对话生命周期反馈 | 使用聊天、`/goal`、子智能体等执行入口的用户与开发者 | 共用执行循环的截断恢复、网关取消确认与 UI 同步 |
| **ZeroClaw** | 模型端点、Slack 与网页工具的实际可用性 | 自定义模型服务接入者、长期在线部署者 | 协议解析、Socket 存活检测、DNS 与重定向安全 |
| **LobsterAI** | System One 决策模型的配置与发现 | 需要切换提供商或接入兼容决策模型的用户 | 按提供商持久化、旧配置迁移、减少白名单限制 |
| **其余 8 项目** | 当日无足够信息 | 无法据此判断 | 不能仅凭项目名称推断语言、轻量化程度或隔离架构 |

**选型含义：**需要多端、多渠道协作的团队，应重点评估 OpenClaw 的状态一致性与权限回归；重视桌面插件和工作流扩展的团队，可关注 Hermes Agent。对其余活跃项目，更适合围绕具体需求验证执行恢复、协议兼容或模型配置能力，而不是依据当天 PR 数量做整体性能排序。

## 6. 社区热度与成熟度

### 活跃度分层

- **第一梯队：OpenClaw、Hermes Agent。**占据绝大多数更新，均处于密集迭代阶段；前者有 Beta 发布，后者集中处理 Desktop 发布阻塞与插件适配。
- **聚焦型迭代：NanoBot、ZeroClaw、LobsterAI。**活动量较小，但主题明确。NanoBot、ZeroClaw 偏可靠性补强，LobsterAI 偏模型接入能力扩展。
- **观察不足：其余 8 个项目。**单日无活动不能解读为停滞、成熟或维护不足。

### 快速迭代与质量巩固并存

OpenClaw 和 Hermes Agent 并非简单的“快速扩功能”：大量变更在修复结果不可见、会话错位、授权不完整和状态污染，说明**质量巩固正在占据重要开发资源**。NanoBot 也在补强异常执行路径；ZeroClaw 则暴露出真实部署中的基础可靠性缺口。

### 不能把更新量等同于社区热度或成熟度

已展示 Issue 的评论大多为 0–1 条，最高可见条目仅 2 条，PR 评论数又不可用。因此，本报告能比较的是**开发活动和维护议题**，不能可靠比较讨论热度、满意度或社区共识。项目成熟度还需要结合长期发布节奏、故障恢复时间、测试覆盖与升级成功率评估。

## 7. 值得关注的趋势信号

### 1. 可靠性正在从“模型能否回答”转向“整个任务能否正确收尾”

截断恢复、子任务等待、停止清理、答案展示和完成验证共同表明，真正的失败往往发生在模型调用之外。

**开发参考：**建立显式任务状态机，测试取消、超时、截断、重试和恢复路径；不要把收到模型结束信号直接等同于任务成功。

### 2. 安全审批需要成为可继续交互的流程

OpenClaw 要解决“用户看不清授权内容”，Hermes Agent 要解决“审批期间无法继续沟通”。两者共同说明，安全性与可用性必须一起设计。

**开发参考：**审批应展示对象、范围和关键参数，并提供明确的取消、纠正与恢复路径；避免把审批做成不透明的阻塞弹窗。

### 3. “OpenAI 兼容”正成为需要分项验证的能力声明

工具调用字段、认证头、模型发现和价格元数据在不同项目中分别出问题，说明接口兼容不能只通过一次文本请求验证。

**开发参考：**建立提供商契约测试，分别覆盖流式响应、工具调用、认证、模型目录、限制与价格字段，明确哪些差异被容忍。

### 4. 智能体可信度越来越依赖宿主约束与可观测性

只读会话不能修改持久化技能、Goal 完成应有外部验证、UI 应反映真实状态，这些信号都指向一个方向：**关键约束不能只依赖模型自觉遵守。**

**开发参考：**在宿主层实施权限检查与状态转换验证，为用户消息、运行、工具调用和结果建立可追踪关联。

### 5. 长期在线能力需要独立验收

Slack 静默失联与 OpenClaw 大规模会话优化说明，“能够启动并完成一次演示”远不足以证明助手能持续运行。

**开发参考：**增加长时间运行测试、半开连接故障注入、大状态迁移测试；把静默时长、恢复时间和资源增长纳入运维指标。

---

## 综合判断

**OpenClaw 是本次快照中维护覆盖最广、且唯一有新版本发布的项目；Hermes Agent 是开发活动量最接近的同梯队项目，但两者当天技术重心不同。**NanoBot、ZeroClaw 和 LobsterAI 分别提供执行恢复、部署兼容性、决策模型开放配置方面的局部信号，尚不足以据此作整体成熟度排名。

对技术决策者而言，下一步最有价值的观察不是“谁又增加了多少 PR”，而是：**高影响问题是否完成确认，修复是否合并并进入版本，异常路径是否经过验证，以及用户能否清楚地理解、停止和恢复智能体行为。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-08

## 1. 今日速览

过去 24 小时，[NanoBot](https://github.com/HKUDS/nanobot) 有 **2 条 PR 更新**，均为今日新建、尚未合并；未观察到 Issue 更新或新版本发布。两项贡献均来自 **chengyongru**，分别聚焦智能体执行过程中的长度截断恢复，以及 WebUI 中主动停止响应的状态提示。今日属于**低量、聚焦型开发活动**：已有具体修复与体验改进方案，但尚无合并交付。PR 评论数在数据中缺失，不能据此判断讨论热度；仅凭单日数据，也不足以评价项目的长期活跃度。

## 2. 项目进展

**今日没有已合并或关闭的 PR**，因此未观察到已落地主分支的新增交付。当前推进中的工作包括：

| PR | 进展与价值 | 状态 |
|---|---|---|
| [#7064：强化长度截断恢复](https://github.com/HKUDS/nanobot/pull/7064) | 面向 `AgentRunner.run` 在模型返回 `finish_reason="length"` 时的恢复问题，涉及交互聊天、`/goal`、子智能体及 Dream 等执行场景。 | 待合并 |
| [#7065：标记已停止的响应](https://github.com/HKUDS/nanobot/pull/7065) | 在网关确认取消后，为对应对话轮次添加低干扰的 **“Response stopped”** 分隔提示，解释响应为何结束。 | 待合并 |

整体上，今日进展主要是**提出了跨执行路径的稳定性修复，以及一项明确的交互改进**；实际效果仍需等待代码审查、测试与合并验证。

## 3. 社区热点

今日没有 Issue 活动，两个 PR 的评论数均为 `undefined`、👍 均为 **0**，因此**无法识别“讨论最多”或“反应最热”的话题**。从技术影响与使用体验看，值得关注的是：

- **智能体遇到长度上限后的恢复能力**：[PR #7064](https://github.com/HKUDS/nanobot/pull/7064)  
  其背后诉求是：当模型耗尽输出预算，尤其涉及推理耗尽或工具调用截断时，执行器应能妥善处理，而不是让任务陷入不完整状态。由于涉及正常执行循环，该议题的影响面可能较广。

- **停止操作后的状态可解释性**：[PR #7065](https://github.com/HKUDS/nanobot/pull/7065)  
  其背后诉求是让用户区分“回答正常结束”和“被主动停止”。仅在网关确认取消后显示标记，也有助于避免界面误报停止状态。

## 4. Bug 与稳定性

以下按潜在影响排序；严重程度为基于 PR 摘要的分析，并非维护者正式分级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **较高：执行可靠性** | `AgentRunner.run` 在 `finish_reason="length"` 下存在恢复问题。PR 摘要提到四类失败模式，但所给内容仅展示了部分信息；标题明确涉及推理耗尽与截断工具调用。相关路径覆盖交互聊天、`/goal`、子智能体与 Dream。 | 已有 [fix PR #7064](https://github.com/HKUDS/nanobot/pull/7064)，尚未合并。 |
| **较低：界面反馈不足** | 用户停止响应后，界面可能仅保留最后一条提示或部分回答，未解释结束原因，容易造成状态理解上的混淆。 | 已有 [改进 PR #7065](https://github.com/HKUDS/nanobot/pull/7065)，尚未合并。 |

今日数据中**没有新增崩溃报告、独立 Bug Issue 或已确认的回归记录**。[#7064](https://github.com/HKUDS/nanobot/pull/7064) 被描述为对 #7063 的后续工作，但缺少该前序变更详情，不能据此认定问题由其引入。

## 5. 功能请求与路线图信号

今日没有来自 Issue 的新增功能请求。现有 PR 释放出两项近期方向信号：

- **提升智能体异常结束时的恢复韧性**：[#7064](https://github.com/HKUDS/nanobot/pull/7064) 表明开发关注点覆盖模型输出受限时的执行可靠性，而不仅是正常完成路径。
- **完善对话生命周期提示**：[#7065](https://github.com/HKUDS/nanobot/pull/7065) 为停止响应增加明确标记，并沿用上下文压缩提示的样式，体现出对状态提示一致性的关注。

两项工作均已进入 PR 阶段，属于近期候选变更；**目前没有版本计划或合并信息，不能确认会进入下一版本**。

## 6. 用户反馈摘要

**今日没有可供提炼的 Issue 评论，无法提供真实用户满意度或反馈趋势。** 以下仅为 PR 描述所反映的问题，不应视作独立用户反馈：

- **对话使用场景**：停止生成后缺少明确提示，用户可能不清楚回答是否完整、停止是否生效。对应 [#7065](https://github.com/HKUDS/nanobot/pull/7065)。
- **智能体任务场景**：当模型因长度限制终止输出时，执行器需要处理推理耗尽与不完整工具调用等边界情况。对应 [#7064](https://github.com/HKUDS/nanobot/pull/7064)。

## 7. 待处理积压

当前数据**未提供长期未响应的 Issue 或 PR**；两条 PR 均于今日创建，不应归类为长期积压。建议维护者优先关注：

1. **审查恢复逻辑的测试覆盖**：核验长度截断、推理耗尽及工具调用截断场景，尤其是多个入口共用执行循环时的行为一致性。见 [#7064](https://github.com/HKUDS/nanobot/pull/7064)。
2. **验证取消确认与界面标记的一致性**：确保停止提示仅在确认取消后出现，且不会错误标记正常完成的响应。见 [#7065](https://github.com/HKUDS/nanobot/pull/7065)。

**健康度结论：** 今日可见活动集中于可靠性和交互细节，方向明确；但尚无合并、发布或可量化的社区讨论证据。后续应重点观察这两项 PR 的审查、测试与合并进度。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-08**  
项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> **数据口径**：过去 24 小时共有 3 条 Issue、41 条 PR 更新；本日报可分析全部 3 条 Issue 及已展示的 20 条 PR。PR 评论数均为 `undefined`，无法据此判断讨论热度；`CLOSED` 不等同于已合并，以下不将关闭记录直接视作已落地修复。

## 1. 今日速览

今日项目开发活跃，过去 24 小时有 **41 条 PR 更新，其中 37 条待合并、4 条已合并或关闭**；3 条更新的 Issue 均为当日新建且仍开放，暂无新版本发布。工作重点集中于 **Desktop 改版后的稳定性、插件目录适配，以及多渠道会话与模型计费解析修复**。两条标注“1.0.0 release blocker”的 Desktop PR 已关闭，显示发布阻塞项正在被处理，但现有数据不足以确认是否已合并或解除阻塞。总体上，项目呈现高提交活跃度，但大量待合并改动仍需评审与回归验证，不能仅凭提交量判断交付完成度。  
相关：[PR #166087](https://github.com/NousResearch/hermes-agent/pull/166087)、[PR #166083](https://github.com/NousResearch/hermes-agent/pull/166083)

## 2. 项目进展

### 发布阻塞项有处理动作，但落地状态待核实

| PR | 当前状态 | 修复目标与进展意义 |
|---|---|---|
| [#166087](https://github.com/NousResearch/hermes-agent/pull/166087) | CLOSED，P2 | 修复纯图片回复上方出现空的 “Worked for” 行，并调整核心 E2E 测试以匹配逐次调用工作日志。摘要明确标注为 **1.0.0 发布阻塞项**。 |
| [#166083](https://github.com/NousResearch/hermes-agent/pull/166083) | CLOSED，P2 | 修复回复末尾更新 todo 时，正文被收进折叠工作日志、导致用户看不到答案的问题；同步调整相关 E2E 测试，同样标注为发布阻塞项。 |

上述两项直接关系到“用户能否正确看到最终产出”，比一般界面美化更影响交付质量。不过，**关闭原因与合并状态未提供**，目前只能确认相关 PR 已结束，不能确认修复已进入主分支。

另外两条关闭记录为自动格式化 PR，不宜计作功能推进：[PR #166086](https://github.com/NousResearch/hermes-agent/pull/166086)、[PR #166082](https://github.com/NousResearch/hermes-agent/pull/166082)。

**整体判断**：今日可见进展更偏向发布前质量收敛，而非核心能力的大幅扩张；当前尚无版本发布或明确合并信息可用于量化实际交付成果。

## 3. 社区热点

**当前无法形成可靠的“讨论热度榜”**：3 条 Issue 的评论和点赞均为 0，展示的 PR 点赞均为 0、评论数缺失。以下为按改动集中度与潜在影响筛选的关注主题，而非评论排名。

### Desktop 改版带动插件集中适配

同一维护者提交了多项插件目录版本更新，涉及主题、窄屏布局、文案与最低 Hermes 版本约束，说明 Desktop 改版正在带动生态侧适配。

- 记忆与会话工具：[Memory Pane #166092](https://github.com/NousResearch/hermes-agent/pull/166092)、[Session Diff #166093](https://github.com/NousResearch/hermes-agent/pull/166093)。
- 办公与数据工具：[Office #166085](https://github.com/NousResearch/hermes-agent/pull/166085)、[Sheets #166080](https://github.com/NousResearch/hermes-agent/pull/166080)、[Data #166079](https://github.com/NousResearch/hermes-agent/pull/166079)、[Stave #166081](https://github.com/NousResearch/hermes-agent/pull/166081)。
- 用量与价格工具：[Resetwatch #166091](https://github.com/NousResearch/hermes-agent/pull/166091)、[Nous Portal Pricing #166084](https://github.com/NousResearch/hermes-agent/pull/166084)。

**背后诉求**：默认桌面界面变更后，插件不仅要能运行，还要保持视觉一致、布局可用和兼容边界明确。上述 PR 均仍开放，目录升级尚不能视为已交付。

### 安全审批与对话连续性存在冲突

[Issue #166088](https://github.com/NousResearch/hermes-agent/issues/166088) 报告：Discord/Telegram 中危险命令审批卡打开时，新输入的普通文本既不能替代或释放审批，也无法送达 Agent。

**背后诉求**：安全确认不应让会话进入无法继续沟通的状态，需要清晰的取消、转向或排队恢复机制；这不等于用户要求绕过安全审批。

## 4. Bug 与稳定性

以下按标签优先级排序；同级顺序结合潜在用户影响，不代表已完成严重性验证。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **P2** | **危险命令审批期间文本滞留**：用户无法通过普通消息继续引导 Agent，影响 Discord/Telegram 会话连续性。[Issue #166088](https://github.com/NousResearch/hermes-agent/issues/166088) | 所提供数据中未见对应 fix PR。 |
| **P2** | **Token 上限被误识别为价格**：部分 OpenAI 兼容服务返回的 `limit.output` 被计价解析逻辑当作单价，可能造成成本估算异常；不能据此认定发生实际扣费错误。[PR #166076](https://github.com/NousResearch/hermes-agent/pull/166076) | fix PR 已开放，关联 Issue #166037。 |
| **P2** | **后台关闭旧会话污染最近活跃时间**：旧聊天跳到侧栏顶部、可能重新显示未读，并影响项目排序。[PR #166095](https://github.com/NousResearch/hermes-agent/pull/166095) | fix PR 已开放。 |
| **P2** | **最终答案被折叠、纯图片回复出现空日志行**：影响结果可见性与工作日志展示。[PR #166083](https://github.com/NousResearch/hermes-agent/pull/166083)、[PR #166087](https://github.com/NousResearch/hermes-agent/pull/166087) | 两条 PR 已关闭；是否合并待核实。 |
| **P3** | **群聊标签页身份冲突**：规范键被截断后可能丢失房间 UUID，打开第二个群聊会替换第一个标签页。[PR #166078](https://github.com/NousResearch/hermes-agent/pull/166078) | fix PR 已开放。 |
| **P3** | **Telegram Guest Mode 更新进入普通消息处理器**：访客消息被当作常规消息匹配处理。[PR #166096](https://github.com/NousResearch/hermes-agent/pull/166096) | fix PR 已开放。 |
| **P3** | **Windows cron 执行环境与 POSIX 不一致**：拟为托管安装下的脚本进程树设置 `HERMES_DISABLE_LAZY_INSTALLS=1`。[PR #166075](https://github.com/NousResearch/hermes-agent/pull/166075) | fix PR 已开放。 |

现有摘要未出现明确的崩溃报告；风险主要集中在交互阻塞、结果展示、会话状态和计费元数据解析。

## 5. 功能请求与路线图信号

### 为可观测性补充可读的用户身份

[Issue #166094](https://github.com/NousResearch/hermes-agent/issues/166094)，P3，建议向 `pre_llm_call` hooks 暴露发送者显示名。目前 Langfuse 端用户归因使用平台 sender ID，虽然能作为标识，但 Users 页面难以直接辨认用户。

**路线图判断**：属于插件接口与可观测性增强；当前未见对应 PR，暂无下一版本纳入依据。

### 将 Goal 完成判断从“模型遵循”升级为“宿主强制验证”

[Issue #166072](https://github.com/NousResearch/hermes-agent/issues/166072)，P3，要求在 Goal 保存为 `done` 前，由宿主执行插件定义的完成验证，而非仅依赖模型和 judge 遵守完成契约。

**路线图判断**：这是面向有序工作流、外部证据校验的可靠性需求，涉及状态转换权限，可能需要接口设计与兼容性讨论；当前未见实现 PR。

### 插件生态扩展已有具体提交

[PR #166090](https://github.com/NousResearch/hermes-agent/pull/166090) 拟将 Waitlister 加入插件目录，通过本地 MCP 服务接入产品发布候补名单、排队位置与推荐计划等能力。

**下一版本信号**：相比尚无实现的两项功能请求，Waitlister 和 Desktop 插件适配已有具体 PR，更接近可评审交付阶段；但仍无合并或发版承诺。

## 6. 用户反馈摘要

**本次没有可供提炼的 Issue 评论**，因此只能基于 Issue 正文归纳报告者的直接痛点，不能扩展为社区共识或满意度评价：

- **聊天渠道用户需要保持控制权**：危险命令待审批时，仍希望发送纠正或后续指令，而不是让文本滞留。[#166088](https://github.com/NousResearch/hermes-agent/issues/166088)
- **可观测性使用者需要“认得出人”**：平台用户 ID 适合机器关联，却不便于在 Langfuse 中人工分析终端用户行为。[#166094](https://github.com/NousResearch/hermes-agent/issues/166094)
- **工作流插件开发者需要可信的完成状态**：插件能够验证外部证据，却缺少对 `done` 状态转换的强制约束权。[#166072](https://github.com/NousResearch/hermes-agent/issues/166072)

没有足够数据判断用户满意度变化，也不能将 0 评论解读为维护者忽视或用户不关注。

## 7. 待处理积压与维护建议

### 暂无法识别长期未响应条目

本次展示的 Issue 与 PR 均创建于当日，且缺少其余 21 条 PR 的详情，**无法据此列出长期积压或评审超时项目**。37 条待合并 PR 只能说明当前评审队列规模，不能单独证明项目存在积压失控。

### 建议优先跟进

1. **确认发布阻塞项的最终去向**：核实两条已关闭 PR 是否合并、是否由其他提交替代，以及相关 E2E 是否通过。[#166083](https://github.com/NousResearch/hermes-agent/pull/166083)、[#166087](https://github.com/NousResearch/hermes-agent/pull/166087)
2. **优先分诊审批交互阻塞**：补充跨渠道复现与恢复路径测试；现有 Issue 已指出此前修复仅覆盖选择提示，未覆盖危险命令审批。[#166088](https://github.com/NousResearch/hermes-agent/issues/166088)
3. **优先评审 P2 数据正确性修复**：关注模型价格解析和会话活跃时间，分别影响成本认知与日常导航可信度。[#166076](https://github.com/NousResearch/hermes-agent/pull/166076)、[#166095](https://github.com/NousResearch/hermes-agent/pull/166095)
4. **统一检查插件兼容性要求**：批量适配时重点核查主题、窄屏与 `requires_hermes`，避免仅更新目录版本号而遗漏兼容边界。[#166085](https://github.com/NousResearch/hermes-agent/pull/166085)、[#166084](https://github.com/NousResearch/hermes-agent/pull/166084)

**健康度结论**：今日贡献活跃、维护主题集中，表现出发布前稳定性收敛与插件生态跟进的积极信号；主要待验证点是关键修复的实际合并状态、跨渠道审批交互，以及大量开放 PR 的后续评审与回归结果。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

过去24小时无活动。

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
**日期：2026-12-08**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

## 1. 今日速览
过去 24 小时，LobsterAI 有 **1 条 PR 更新、0 条 Issue 更新、0 个新版本发布**，可见开发与社区活动量偏低。唯一更新的 [PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329) 聚焦 System One 决策模型的可配置性、模型发现及旧配置迁移，目前状态为 **CLOSED，无法据此确认是否已合并**。该变更以 `release/2026.12.4` 为目标分支，体现出改善模型接入灵活性的方向，但不能认定相关功能已进入可用版本。今日没有新增 Bug 或用户反馈记录，现有数据不足以判断整体稳定性是否改善或社区需求是否下降。

## 2. 项目进展

### System One 决策模型配置与发现能力
**[PR #3329 — feat(decision-model): support configurable System One models and discovery](https://github.com/netease-youdao/LobsterAI/pull/3329)**  
作者：fisherdaddy ｜ 今日创建并更新 ｜ 状态：**已关闭，合并情况未确认**

根据提供的 PR 摘要，该变更基于 [PR #3287](https://github.com/netease-youdao/LobsterAI/pull/3287)，主要涉及：

- **按提供商持久化模型配置**：为 System One 决策模型保存 `model` 与 `modelIds`。
- **放宽模型接入限制**：支持 Jev、Clef 及兼容模型，不依赖厂商白名单。
- **兼容旧配置**：包含历史配置迁移逻辑。
- **完善模型发现与界面体验**：标题和摘要提及相关改进，但摘要被截断，无法确认具体交互与实现范围。

**进展判断：**这是一项范围明确的模型配置能力扩展，有助于提高决策模型接入的灵活性。不过，由于缺少合并记录、测试结果及完整变更内容，今日更适合判定为“出现明确的功能推进信号”，而非“功能已经交付”。  
来源：[PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)

## 3. 社区热点

### 唯一可见议题：决策模型接入的开放性与可发现性
今日仅有 [PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329) 更新，**👍 为 0，评论数缺失（原始字段为 `undefined`）**，因此无法认定其讨论活跃，也无法进行评论热度排名。

从变更内容看，该议题指向两个潜在需求：
- 让使用者按提供商配置决策模型，减少对预设厂商范围的依赖。
- 改善模型发现及配置体验，降低接入兼容模型的操作成本。

以上是对功能方向的分析，**并非来自用户评论的直接反馈**。  
来源：[PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)

## 4. Bug 与稳定性

今日提供的数据中，**没有新增或更新的 Bug、崩溃、回归问题**，因此无可按严重程度排序的问题，也无可确认的对应 fix PR。

值得关注的是，[PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329) 涉及旧配置迁移与配置持久化。若后续合入，应重点验证历史配置迁移、提供商切换以及模型列表保存行为。这些属于**建议验证的风险面**，不是已报告缺陷。

## 5. 功能请求与路线图信号

| 功能方向 | 已有信号 | 下一版本判断 |
|---|---|---|
| System One 按提供商保存模型配置 | #3329 明确提出持久化 `model`、`modelIds` | 有实现意图，但是否纳入版本尚未确认 |
| 支持更多兼容决策模型 | #3329 提出不依赖厂商白名单 | 显示出提高模型兼容性的方向 |
| 模型发现与 UI 改进 | PR 标题与摘要明确提及 | 具体范围及交付状态仍需核实 |

上述信号均来自同一项开发变更，**不是今日新增的独立用户功能请求**。PR 以 `release/2026.12.4` 为目标分支，但分支名称不能作为发布时间或已交付的证明。  
来源：[PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)

## 6. 用户反馈摘要

今日无 Issue 更新，也未提供任何 Issue 评论正文，**无法提炼可验证的真实用户痛点、使用场景或满意度评价**。

模型配置灵活性与发现体验是今日 PR 所体现的改进方向，但不能据此推断用户已普遍遇到配置困难，也不能推断其对现有体验不满。  
来源：[PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)

## 7. 待处理积压

当前数据未包含历史未响应 Issue、开放 PR 或等待时长，**无法识别长期积压，也不能据此认定项目没有积压**。

维护者可优先核实以下事项：
- **确认 #3329 的关闭结果**：是否已合并、被替代或暂缓，以及相关能力是否进入目标分支，避免将“已关闭”误读为“已交付”。[查看 PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)
- **核对与前置工作的关系**：明确 #3329 与 #3287 的覆盖范围及最终落地位置；现有数据不足以将 #3287 列为积压项。[查看 PR #3287](https://github.com/netease-youdao/LobsterAI/pull/3287)

---

**健康度结论：**今日项目呈现“**低活动量、单点功能推进、交付状态待确认**”的特征。未见新增稳定性问题，但缺少足够的讨论、测试和合并信息，暂不宜对项目整体健康度作强结论。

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

过去24小时无活动。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-08**  
**项目：**[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **2 条 Issue、1 条 PR 更新**，均处于开放状态；没有 PR 合并或关闭，也没有新版本发布。今日活动量较小，主题集中在 **OpenAI 兼容接口的工具调用、Slack 长连接可靠性和网页抓取重定向**，以实际部署中的兼容性与稳定性问题为主。新增 PR 正尝试修复 `web_fetch` 跨主机重定向失败，但尚未合并，不能视为已交付改进。两条 Issue 均暂无评论和点赞，PR 评论数据缺失，因此尚无高热度讨论；当前更值得关注的是工作流阻断与静默失联风险，而非讨论量。

## 2. 项目进展

### 尚无已合并成果，网页抓取修复进入待审阶段

今日没有合并或关闭的重要 PR，**可确认的已交付增量为零**。目前唯一的新增 PR 是：

- **[PR #13135：允许 `web_fetch` 跨主机重定向，并逐跳校验](https://github.com/zeroclaw-labs/zeroclaw/pull/13135)**  
  现有行为会拒绝跳转到其他主机，因此 `example.com → www.example.com` 这类常见跳转也可能失败。作者说明，限制与 reqwest 重定向策略无法为新主机重新执行 DNS 固定有关；该 PR 尝试以逐跳校验方式解决这一问题。  
  **进展判断：**网页抓取兼容性已有修复方案，但 PR 仍开放，标注为 `size:L`，实际收益与安全边界仍需审查验证。摘要提及真实部署中的失败情况，但数据被截断，无法确认失败比例。

## 3. 社区热点

今日没有足够互动数据形成“热门讨论”排名。以下是按影响范围和诉求归纳的关注点，而非按热度排序：

| 议题 | 互动情况 | 背后诉求 |
|---|---|---|
| [#13134：自定义 OpenAI 兼容接口工具调用失败](https://github.com/zeroclaw-labs/zeroclaw/issues/13134) | 0 评论、0 👍 | 提高对不同模型服务端响应格式的适配能力，避免工具调用被解析错误阻断 |
| [#13133：Slack Socket Mode 静默失联](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | 0 评论、0 👍 | 长时间运行的助手需要可靠的连接存活检测与故障恢复机制 |
| [#13135：网页抓取支持跨主机重定向](https://github.com/zeroclaw-labs/zeroclaw/pull/13135) | 评论数未提供、0 👍 | 在保留逐跳安全校验的前提下，提升真实网页访问成功率 |

整体来看，今日反馈指向的是**已有能力在真实环境中的可用性**，而非新增产品功能。

## 4. Bug 与稳定性

以下按已报告影响排序；除明确标注的 S1 外，其余优先级为本日报基于影响的判断。

### ① 工作流阻断：自定义模型服务工具调用解析失败
**[Issue #13134](https://github.com/zeroclaw-labs/zeroclaw/issues/13134)｜报告严重级别：S1｜未见关联 fix PR**

- **触发条件：**使用 `[providers.models.custom.<alias>]` 配置自定义 OpenAI 兼容端点，返回的 `tool_calls` 缺少 `index` 字段。
- **现象：**出现 `invalid semantic completion` 错误，`web_search` 等工具调用受阻。
- **影响：**依赖相关端点的工具调用工作流无法正常完成。
- **待确认：**需核实响应所属协议场景及字段要求，判断应由服务端修正响应，还是由 ZeroClaw 增加兼容处理。

### ② 高优先级可靠性风险：Slack 连接失效后读取循环可能长期挂起
**[Issue #13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133)｜未见关联 fix PR**

- **使用环境：**Linux、Slack Socket Mode、客户端位于 NAT 后。
- **用户报告：**曾出现 **28 小时静默中断**；读取循环缺少超时、静默检测和最大连接存续时间限制。
- **版本范围：**报告者称 v0.9.0 与当日 `main`（`47967f1`）均存在，相关读取循环代码一致；该结论尚待维护者确认。
- **影响：**助手可能保持进程运行，却无法继续处理 Slack 消息，故障不易被及时发现。
- **性质：**更像既存可靠性缺口，现有数据不足以认定为近期回归。

### ③ 网页访问兼容性：跨主机重定向被拒绝
**[PR #13135](https://github.com/zeroclaw-labs/zeroclaw/pull/13135)｜已有待合并 fix PR**

- **现象：**`web_fetch` 无法处理跳转到其他主机的链接，包括常见的裸域名到 `www` 子域名跳转。
- **影响：**部分正常网页无法抓取，降低网页检索与内容提取流程的成功率。
- **修复状态：**PR 已提出逐跳校验方案，但尚未合并或发布，不能认定问题已解决。

## 5. 功能请求与路线图信号

今日没有明确的独立新功能请求，路线图信号主要来自兼容性与可靠性补强：

- **网页抓取重定向支持：相对最接近交付。**已有具体实现 PR，是当前最明确的候选改进；能否进入下一版本仍取决于审查、测试和合并结果。  
  [PR #13135](https://github.com/zeroclaw-labs/zeroclaw/pull/13135)

- **自定义模型服务适配：存在明确需求，尚无实现信号。**若问题被复现确认，可能推动工具调用响应解析与校验逻辑的改进。  
  [Issue #13134](https://github.com/zeroclaw-labs/zeroclaw/issues/13134)

- **Slack 长连接自恢复：存在运维需求，尚无排期依据。**存活检测、读取超时或连接轮换可作为评估方向，但目前不能视为项目已承诺的方案。  
  [Issue #13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133)

## 6. 用户反馈摘要

**数据限制：两条 Issue 均无评论，无法从评论区提炼共识或满意度。**以下仅依据问题正文及 PR 描述：

- **模型接入用户：希望“OpenAI 兼容”能覆盖实际端点差异。**当前痛点不是模型回答质量，而是工具调用结果无法被接受，直接阻断使用。  
  [Issue #13134](https://github.com/zeroclaw-labs/zeroclaw/issues/13134)

- **Slack 部署用户：更担心无告警的失联。**28 小时静默中断的报告说明，长期在线场景不仅需要自动恢复，也需要及时暴露连接异常。现有资料未提供监控配置细节。  
  [Issue #13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133)

- **网页抓取使用者：常见跳转不应导致任务失败。**PR 作者以自身部署体验推动修复，反映出抓取兼容性问题已有实际使用影响；尚无足够数据量化其普遍程度。  
  [PR #13135](https://github.com/zeroclaw-labs/zeroclaw/pull/13135)

## 7. 待处理积压

提供的三条记录均为当日创建，**无法识别长期未响应积压，也不能据此评价维护者响应速度**。建议后续重点跟踪：

| 待跟踪事项 | 建议关注点 |
|---|---|
| [#13134：工具调用阻断](https://github.com/zeroclaw-labs/zeroclaw/issues/13134) | 优先获取最小复现和脱敏响应样本，确认 S1 影响及兼容处理边界 |
| [#13133：Slack 静默失联](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | 验证半开连接场景，明确检测、恢复及可观测性方案 |
| [#13135：跨主机重定向修复](https://github.com/zeroclaw-labs/zeroclaw/pull/13135) | 审查逐跳校验与 DNS 固定逻辑，并验证常见重定向和异常链路 |

**健康度结论：**今日呈现“低活动量、稳定性问题集中、已有一项修复提案但尚未交付”的状态。样本不足以判断项目整体健康趋势；近期最值得观察的是两项高影响故障能否获得确认，以及网页抓取修复能否完成安全审查并落地。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*