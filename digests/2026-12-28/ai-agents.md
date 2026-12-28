# OpenClaw 生态日报 2026-12-28

> Issues: 45 | PRs: 68 | 覆盖项目: 13 个 | 生成时间: 2026-12-28 01:53 UTC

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
**日期：2026-12-28 · 仓库：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> **数据口径**：基于所提供的过去 24 小时更新快照，未额外核验 GitHub 实时状态。PR 仅提供部分明细，且评论数均为 `undefined`；Issue 仅有摘要、没有评论正文。因此，下文不将“关闭”等同于“已合并或已修复”，也不虚构评论观点与讨论热度。

## 1. 今日速览

过去 24 小时共记录 **45 条 Issue 更新、68 条 PR 更新**，其中新开或活跃 Issue 34 条、待合并 PR 57 条，项目保持较高开发活跃度，但缺少历史基线，无法判断是否较往日增长。今日主线是**会话状态、消息可靠性与多账号／多 Gateway 隔离**，而非大规模新增功能。重点风险包括手动压缩导致会话阻塞、子智能体被误判失败，以及缓存聊天和位置权限的隐私边界问题，多项已有开放中的修复 PR。窗口内没有新版本发布，当前更适合评价为“修复持续推进、交付效果仍待合并与验证”，而非稳定性问题已经消除。代表性进展见 [PR #234287](https://github.com/openclaw/openclaw/pull/234287)、[PR #234300](https://github.com/openclaw/openclaw/pull/234300)。

## 2. 项目进展

### 已关闭事项：交付结论仍需谨慎

汇总显示 **11 条 PR 已合并或关闭**，但可见明细中仅 [PR #234352](https://github.com/openclaw/openclaw/pull/234352) 明确标记为 `CLOSED`，没有合并状态，无法据此列出完整的“今日已合并成果”。

| 事项 | 当前状态与价值 | 交付判断 |
|---|---|---|
| 队列消息撤销编辑后丢失 `@` 提及对象 | [PR #234352](https://github.com/openclaw/openclaw/pull/234352) 与 [Issue #234351](https://github.com/openclaw/openclaw/issues/234351) 均关闭；修复目标是保留文本之外的提及元数据，避免消息发出却未通知目标用户 | **关闭已确认，合并与发布未确认** |
| 非 systemd Linux 上更新预演错误要求停止 Gateway | [Issue #234189](https://github.com/openclaw/openclaw/issues/234189) 已关闭，涉及 `--dry-run` 与真实更新行为不一致 | 未提供解决方式或对应合并记录 |
| 测试与依赖检查故障 | [Issue #234318](https://github.com/openclaw/openclaw/issues/234318)、[Issue #234267](https://github.com/openclaw/openclaw/issues/234267) 已关闭，分别涉及 unit-fast 路由检查和未使用导出扫描 | 不能仅凭关闭推断主分支 CI 已恢复 |

### 在途推进：核心可靠性修复较集中

- **会话可恢复性**：[PR #234287](https://github.com/openclaw/openclaw/pull/234287) 尝试让 `/stop` 取消挂起的 `/compact` 并约束会话锁；仍在等待作者处理，带兼容性与会话状态风险标签。
- **消息最终送达**：[PR #234246](https://github.com/openclaw/openclaw/pull/234246) 针对私有 worker 交接后“工作完成、答案未送达”；[PR #234312](https://github.com/openclaw/openclaw/pull/234312) 针对语音被未确认的短片段打断后无法恢复。
- **并发与前端性能**：[PR #234349](https://github.com/openclaw/openclaw/pull/234349) 减少 Codex 高频进度保存对其他聊天发送的阻塞；[PR #234374](https://github.com/openclaw/openclaw/pull/234374) 减少回复过程中的重复历史下载。

**整体评价：** 修复覆盖了执行、持久化、交付和展示链路，方向具有系统性；但多数仍为开放 PR，不能把候选修复数量当作实际交付量。

## 3. 社区热点

可见 Issue 的最高评论数仅为 **4 条**，全部条目的 👍 均为 0，尚无证据表明出现大规模社区共识。以下按可见评论数与相关议题聚集度归纳，而非按不可用的 PR 评论数排名。

| 议题 | 可见热度 | 背后诉求 |
|---|---:|---|
| 记忆自动晋升被移除，替代路径能力不足 | [Issue #234270](https://github.com/openclaw/openclaw/issues/234270)：4 评论，已关闭 | 用户关注的不只是接口替换，而是短期记忆到长期记忆的自动维护能力能否延续 |
| 备份被强制终止后遗留临时目录 | [Issue #234365](https://github.com/openclaw/openclaw/issues/234365)：2 评论，开放 | 运维用户希望 Doctor 和后续备份具备异常后的自愈能力，而非依赖人工清理 |
| Cron 名称解析器失效后持续抛错 | [Issue #234330](https://github.com/openclaw/openclaw/issues/234330)：2 评论，开放 | 自动化内部缓存失效不应持续影响聊天历史与转录更新 |
| 手机返回键无法关闭菜单，反而离开聊天 | [Issue #233791](https://github.com/openclaw/openclaw/issues/233791)：2 评论，开放 | 移动端基础导航应符合系统交互预期 |
| Linux Quick Chat 跨 Gateway 误投草稿 | [Issue #234372](https://github.com/openclaw/openclaw/issues/234372)：1 评论；出现两个相关 PR | [PR #234378](https://github.com/openclaw/openclaw/pull/234378)、[PR #234380](https://github.com/openclaw/openclaw/pull/234380) 同时响应，体现修复关注度，也需要维护者协调重叠实现 |

## 4. Bug 与稳定性

以下首先列出项目标记的 P1，再按隐私、数据与服务连续性影响排列 P2；这不是对官方优先级的重新定级。部分问题于 12 月 27 日创建，但处于本次更新窗口。

| 优先级／风险 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **P1 · 会话阻塞** | [#234286](https://github.com/openclaw/openclaw/issues/234286)：手动压缩挂起后，Stop 可能漏取消或报告成功，但后续轮次仍被阻塞 | [#234287](https://github.com/openclaw/openclaw/pull/234287) 开放，等待作者 |
| **P1 · 子智能体误失败** | [#234262](https://github.com/openclaw/openclaw/issues/234262)：先使用返回媒体的工具，再等待后台命令并调用 `sessions_yield`，可能被标记失败 | 所给明细中未见对应 PR；标记为可排队修复 |
| **P1 PR · 缓存隐私** | [#234300](https://github.com/openclaw/openclaw/pull/234300)：同一浏览器切换账号后，保存的聊天可能短暂显示上一账号消息 | 修复 PR 开放，等待作者；涉及安全边界 |
| **P2 · 位置隐私** | [#234288](https://github.com/openclaw/openclaw/issues/234288)：Mac 关闭精确位置后仍向智能体提供精确坐标 | [#234289](https://github.com/openclaw/openclaw/pull/234289) 开放，待补充验证证据 |
| **P2 · 跨 Gateway 误投** | [#234372](https://github.com/openclaw/openclaw/issues/234372)：旧草稿可能发送到新 Primary Gateway 中同 ID 的智能体 | [#234378](https://github.com/openclaw/openclaw/pull/234378)、[#234380](https://github.com/openclaw/openclaw/pull/234380) 均开放 |
| **P2 · 数据损失** | [#234368](https://github.com/openclaw/openclaw/issues/234368)：空白 `--agent` 静默回退到 `main`，执行 usage reset 会清除其学习分数和导入元数据 | 标签提示已有开放关联 PR，但明细未给出编号 |
| **P2 · 待处理输入不持久** | [#234355](https://github.com/openclaw/openclaw/issues/234355)：繁忙 Telegram 会话中的后续消息可能只在内存等待，重启存在丢失风险 | 标签提示已有开放关联 PR，编号未提供 |
| **P2 · 语音回复丢失** | [#234128](https://github.com/openclaw/openclaw/issues/234128)：Twilio＋ElevenLabs STT 的短暂转录片段可打断或丢弃回复 | [#234312](https://github.com/openclaw/openclaw/pull/234312) 开放 |
| **P2 · 自动化／历史故障** | [#234330](https://github.com/openclaw/openclaw/issues/234330)：Cron resolver 在失效或新增任务后持续报错，影响 `chat.history` 等路径 | 所给明细中未见对应 PR |
| **P2 · 备份恢复缺口** | [#234365](https://github.com/openclaw/openclaw/issues/234365)：备份被 kill 后残留临时目录，Doctor 和后续备份均不清理 | 所给明细中未见对应 PR |
| **P2 · 压缩上下文不足** | [#234346](https://github.com/openclaw/openclaw/issues/234346)、[#234347](https://github.com/openclaw/openclaw/issues/234347)：分别涉及摘要 token 上限计入推理 token，以及保留上下文低于 `keepRecentTokens` 预期 | 均待维护者进一步处理，未见明确修复 PR |

此外，[QA Lab 内存耗尽 #234257](https://github.com/openclaw/openclaw/issues/234257) 会在子智能体扇出场景中导致测试进程退出、无法生成报告；[CSS 体积超限 #234294](https://github.com/openclaw/openclaw/issues/234294) 则影响发布构建检查。两者分别削弱回归验证能力和构建可交付性。

## 5. 功能请求与路线图信号

以下为候选方向，**不是维护者承诺的下一版本计划**。

| 方向 | 需求与现有进展 | 纳入近期版本的信号 |
|---|---|---|
| 浏览器聊天缓存策略 | [PR #234377](https://github.com/openclaw/openclaw/pull/234377) 提议从“最近 20 个聊天”改为“保留 30 天，仍受体积上限约束” | 已有实现，但明确需要维护者接受保留策略变化 |
| EPUB 附件 | [PR #234324](https://github.com/openclaw/openclaw/pull/234324) 允许发送经类型识别的本地 EPUB | 实现已提出，仍需安全边界审查和验证证据 |
| Claude 插件智能体兼容 | [PR #233993](https://github.com/openclaw/openclaw/pull/233993) 加载插件中的 `agents/<name>.md` | 有明确生态兼容收益，但 XL 改动且存在兼容性／可用性风险 |
| 消息交付可观测性 | [PR #234340](https://github.com/openclaw/openclaw/pull/234340) 在 `message_sent` hooks 暴露 runId 和交付关联信息 | 有助插件识别重试、部分送达；仍待作者处理 |
| 同 Gateway 跨设备个人身份 | [Issue #234364](https://github.com/openclaw/openclaw/issues/234364) 希望跨设备、跨登录保持同一个人资料 | 涉及身份、安全和产品决策，未见对应实现，短期确定性较低 |
| 聊天内切换已保存账号并显示准确配额 | [Issue #234317](https://github.com/openclaw/openclaw/issues/234317) | 需求明确，但仍待产品决策，未见对应 PR |
| 第三方上下文引擎持久化压缩边界 | [Issue #234337](https://github.com/openclaw/openclaw/issues/234337) | 显示插件生态需要更完整的宿主持久化接口，尚待补充信息和设计决策 |

**路线图判断：** 多设备身份连续性、插件互操作、交付可追踪性正在成为重要需求；相比新功能，已有修复 PR 的会话与消息可靠性问题更值得优先完成验证和交付。

## 6. 用户反馈摘要

**没有提供评论正文，以下仅从 Issue 报告与 PR 摘要归纳，不能视为逐条评论分析。**

- **“任务完成”不等于“用户收到结果”。** 私有 worker 交接、后台排队和语音中断暴露了执行状态与用户可见结果之间的缺口。场景包括等待后台检查、长任务期间继续发消息，以及电话中自然插话。见 [PR #234246](https://github.com/openclaw/openclaw/pull/234246)、[Issue #234355](https://github.com/openclaw/openclaw/issues/234355)、[Issue #234128](https://github.com/openclaw/openclaw/issues/234128)。
- **长期使用者在意记忆与上下文的可预测性。** 自动记忆晋升移除、聊天索引未生效、压缩保留量不达预期，会削弱“个人助手持续了解我”的体验。见 [#234270](https://github.com/openclaw/openclaw/issues/234270)、[#234066](https://github.com/openclaw/openclaw/issues/234066)、[#234347](https://github.com/openclaw/openclaw/issues/234347)。
- **多账号、多 Gateway 用户要求明确的目标边界。** 草稿不能因 ID 相同被发送到另一个环境，空白参数也不应静默扩大或改变操作对象。见 [#234372](https://github.com/openclaw/openclaw/issues/234372)、[#234368](https://github.com/openclaw/openclaw/issues/234368)、[PR #234353](https://github.com/openclaw/openclaw/pull/234353)。
- **弱网与离线体验仍有摩擦。** 保存聊天仍等待 Gateway、长聊天滚动卡顿、iOS 离线无法新建聊天，说明本地可用性尚未完全满足移动使用场景。见 [#234322](https://github.com/openclaw/openclaw/issues/234322)、[#234314](https://github.com/openclaw/openclaw/issues/234314)、[#234216](https://github.com/openclaw/openclaw/issues/234216)。

当前材料以缺陷反馈为主，**没有足够直接证据总结用户满意度或满意度变化**。

## 7. 待处理积压与维护者关注项

本批条目集中创建于 12 月 27—28 日，无法认定哪些是“长期未响应”。更准确的观察对象是以下**高影响待决事项**：

1. **优先疏通 P1 审查链路。** 会话压缩取消 [PR #234287](https://github.com/openclaw/openclaw/pull/234287) 和缓存聊天隐私 [PR #234300](https://github.com/openclaw/openclaw/pull/234300) 均等待作者；子智能体误失败 [Issue #234262](https://github.com/openclaw/openclaw/issues/234262) 尚未在所给明细中出现修复 PR。
2. **集中处理安全与产品边界决策。** 密钥出口代理下本地推理命令失败 [#234376](https://github.com/openclaw/openclaw/issues/234376)、跨设备个人身份 [#234364](https://github.com/openclaw/openclaw/issues/234364) 均需要维护者／安全审查，而不是单纯增加补丁。
3. **协调同题 PR，减少重复投入。** Linux Quick Chat 的 [#234378](https://github.com/openclaw/openclaw/pull/234378) 与 [#234380](https://github.com/openclaw/openclaw/pull/234380) 应尽早统一验收场景和实现方向。
4. **补齐安全修复证据。** 位置精度 [PR #234289](https://github.com/openclaw/openclaw/pull/234289) 与空白 provider 校验 [PR #234353](https://github.com/openclaw/openclaw/pull/234353) 均标记待证据，适合优先补充边界条件回归测试。
5. **关注已可进入维护者审阅的低范围改动。** 备份 SQLite 完整性读取优化 [PR #234373](https://github.com/openclaw/openclaw/pull/234373) 已标记 `ready for maintainer look`；摘要中的实际案例为 23 个数据库验证耗时 25 分 51 秒，但尚未提供优化后结果。

---

**项目健康度结论：活跃度较高，修复响应可见，交付与回归验证仍是关键。** 当前最需要关注的不是新增了多少补丁，而是会话能否恢复、消息能否最终送达，以及账号与权限边界能否得到一致执行。建议下一期日报重点追踪上述 P1／隐私修复的合并状态、验证证据和正式发布去向。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2026-12-28｜覆盖 13 个项目**

> **口径说明：**仅依据所给快照，未核验 GitHub 实时状态；Issue、PR 数均指窗口内更新条目，不是新增量或仓库总积压。`CLOSED` 不等于已合并，开放 PR 不代表能力已交付。部分项目存在时间窗口或仓库链接差异，以下结论据此保留边界。

## 1. 生态全景

本期 13 个项目合计记录 **106 条 Issue 更新、178 条 PR 更新**，活动主要集中在 OpenClaw、Hermes Agent、ZeroClaw 和 CoPaw，四者贡献约 **95% 的更新条目**。生态关注点明显偏向**长会话、任务状态、消息交付、异常恢复和权限隔离**，新增模型与搜索服务接入仍在推进，但不是唯一主线。多个项目同时暴露“任务状态与实际结果不一致”“历史可搜索却不可浏览”“配置生效范围不透明”等问题，说明长期运行体验正在成为重要竞争维度。当前可确认的发布事件仅有 Hermes Agent 的一个 Canary，整体更适合概括为**修复与功能提案活跃，实际交付和回归效果仍待验证**。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 本期健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 45 | **68** | 无新版本 | 活跃度领先；会话、消息及隐私修复集中，合并与验证是关键 |
| **Hermes Agent** | **50** | 50 | **1 个 Canary** | 高活跃；Windows 生命周期、压缩和插件兼容风险较突出 |
| **ZeroClaw** | 6 | 35 | 未提供发布记录 | 修复与测试加固密集；技能截断、本地模型超时仍待处理 |
| **CoPaw** | 2 | 15 | 无新版本 | 提案活跃但贡献集中；渠道启动及调度修复需要闭环 |
| **NanoBot** | 3 | 5 | 无新版本 | WebUI 持续打磨；子代理空完成与历史加载值得优先核查 |
| **NanoClaw** | 0 | 2 | 无新版本 | 小规模维护；PR 合并结果及仓库归属待确认 |
| **PicoClaw** | 0 | 1 | 无新版本 | 聚焦错误协议修复；单日样本不足以判断长期状态 |
| **NullClaw** | 0 | 1 | 无新版本 | 有新增网关提案；兼容性及安全主张尚待验证 |
| **LobsterAI** | 0 | 1 | 无新版本 | 自动化安全维护可见；高危依赖升级尚未落地 |
| IronClaw | 0 | 0 | 无活动记录 | 无法据单日静默判断维护健康度 |
| TinyClaw | 0 | 0 | 无活动记录 | 同上 |
| Moltis | 0 | 0 | 无活动记录 | 同上 |
| ZeptoClaw | 0 | 0 | 无活动记录 | 同上 |

**解读限制：**
- NanoBot 的 PR 时间与统计窗口存在差异。
- NanoClaw 的 PR 指向 `nanocoai/nanoclaw`；CoPaw 条目指向 `agentscope-ai/QwenPaw`，归属关系未核验。
- “高活跃”不等于“高稳定”，“无活动”也不等于“停止维护”。

## 3. OpenClaw 在生态中的定位

### 优势：覆盖个人助手完整使用链路

OpenClaw 的 **68 条 PR 更新为本期最多**，Issue 更新量仅次于 Hermes Agent。可见议题贯穿多渠道消息、子智能体、上下文压缩、长期记忆、移动端、浏览器缓存、多账号及多 Gateway，体现出较广的产品与运行场景覆盖。

相较之下：
- **NanoBot** 的本期工作更集中于 WebUI 和并行任务展示。
- **PicoClaw、NullClaw** 的可见活动分别集中于错误协议和提供商接入。
- **ZeroClaw** 同样覆盖运行时与生态扩展，但本期测试真实性、本地模型及底层输入边界更突出。
- **Hermes Agent** 是本期活动强度最接近的参照，桌面端、Windows 生命周期和插件兼容信号更鲜明。

### 技术路线：多环境协同带来更复杂的状态与隔离要求

OpenClaw 的突出特征不是单一模型接入，而是**多渠道、多设备、多账号、多 Gateway 与多智能体之间的协同**。跨 Gateway 草稿误投、账号切换后的缓存残留、worker 完成后结果未送达，均说明其难点已延伸到端到端状态管理。

这种覆盖面是潜在优势，也是工程负担：功能越广，越需要统一的身份、会话、持久化和交付语义。当前开放修复尚不足以证明这些问题已经得到系统性解决。

### 社区规模：可确认活动领先，不能据此认定用户规模最大

OpenClaw 本期共 **113 条 Issue/PR 更新**，高于 Hermes Agent 的 100 条、ZeroClaw 的 41 条和 CoPaw 的 17 条。但缺少活跃贡献者、安装量、下载量及历史留存数据，**只能认定其本期开发与问题反馈规模领先，不能推断用户或社区总规模最大**。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **任务状态与实际结果一致** | OpenClaw、NanoBot、PicoClaw、Hermes Agent | 避免工作完成却未送达、未执行却报告完成、错误被当作正常回答、暂缓被显示为断线 |
| **长会话与上下文治理** | OpenClaw、Hermes Agent、NanoBot、CoPaw、ZeroClaw | 压缩可取消且可恢复；上下文预算准确；历史分页稳定；技能不应被静默截断 |
| **身份、权限与数据隔离** | OpenClaw、ZeroClaw、CoPaw、NanoBot | 账号缓存隔离、Gateway 目标绑定、私有记忆处理边界、可信 MCP 身份、本地文件授权 |
| **异常后的恢复能力** | OpenClaw、Hermes Agent、CoPaw、ZeroClaw | 备份中断清理、更新与启动恢复、渠道超时重试、运行时回滚一致性 |
| **插件与服务商互操作** | OpenClaw、Hermes Agent、NanoBot、CoPaw、ZeroClaw、NullClaw | 智能体插件格式、MCP 接入、原生多模态结果保留、模型与搜索网关扩展 |
| **并行任务的可理解性与资源控制** | NanoBot、OpenClaw、Hermes Agent、ZeroClaw | 任务名称与状态清晰、减少跨会话阻塞、调度并发上限、后台结果合理分流 |

其中，**长会话可靠性与完成状态可信度**是跨项目重复出现、最值得优先投入的基础能力。

## 5. 差异化定位分析

以下为从本期活动推断的侧重，不等同于项目完整产品定位，也不能据此比较性能、资源占用或架构优劣。

| 项目 | 本期功能侧重 | 更贴近的用户场景 | 可见架构信号 |
|---|---|---|---|
| **OpenClaw** | 多端、多渠道个人助手 | 长期使用、多账号及多环境协同 | Gateway、worker、子智能体、上下文引擎与交付 hooks |
| **Hermes Agent** | 桌面助手与任务运行 | 桌面交互、Windows 部署、项目协作 | 桌面应用与网关进程生命周期、SDK 插件、看板及房间会话 |
| **ZeroClaw** | 运行时、模型接入与测试质量 | 本地模型、自定义部署、多渠道集成 | provider profile、SQLite 向量记忆、AMQP、GPIO 等多样集成点 |
| **CoPaw** | 自动化与工作区办公 | 定时任务、文档处理、消息渠道接入 | 调度器、MCP、服务商级限流、SQLite 与桌面文件入口 |
| **NanoBot** | 交互效率与并行代理展示 | 手机端管理任务、开发截图审阅 | WebUI、子代理面板、MCP 预设、本地图片访问 |
| **PicoClaw** | 客户端通信正确性 | 自建 WebSocket 客户端 | 可关联错误事件与普通消息的协议区分 |
| **NullClaw** | 模型网关选择 | 希望增加隐私导向接入选项的用户 | OpenAI 兼容 provider 扩展；安全宣传未经独立验证 |
| **NanoClaw** | 渠道测试维护 | Slack 集成维护 | 平台真实标识与测试样例一致性 |
| **LobsterAI** | 技能依赖安全 | PPTX 技能使用与维护 | 技能目录下的图像处理依赖管理 |

IronClaw、TinyClaw、Moltis、ZeptoClaw 缺少本期技术活动，无法据此进行差异化判断。

## 6. 社区热度与成熟度

### 活跃度分层

- **第一层：高强度迭代——OpenClaw、Hermes Agent**  
  更新量明显领先，基础可靠性修复与体验、生态扩展并行。两者均有较多关键开放修复，尚不能视为已完成稳定性收敛。

- **第二层：持续推进——ZeroClaw、CoPaw**  
  ZeroClaw 更突出运行时修复与测试加固；CoPaw 的调度、桌面工作流和配额提案较密集。CoPaw 本期 15 条 PR 中 10 条来自同一贡献者，说明提交供给集中，但不能据此判断整个社区长期结构。

- **第三层：局部优化——NanoBot**  
  以一组 WebUI 改进为主，同时出现执行正确性问题，体现交互优化与核心可靠性需要同步推进。

- **第四层：低活动或无活动样本——其余项目**  
  可见工作多为单点维护或接入，缺少趋势数据，不宜直接贴上“成熟”或“衰退”标签。

### 热度不等于更新量，质量投入不等于成熟度

可见 Issue 的最高评论数仅为 **4 条**，展示条目的 👍 均为 0，PR 评论数据又普遍缺失，因此没有充分证据识别大规模讨论热点。更准确的判断是：**开发活动集中，讨论反馈较分散。**

本期质量巩固信号较明确的有 OpenClaw、Hermes Agent、ZeroClaw，以及分别进行测试、协议和安全维护的 NanoClaw、PicoClaw、LobsterAI。但要评价成熟度，仍需补充修复发布时延、回归率、长期任务成功率和维护响应时间。

## 7. 值得关注的趋势信号

### ① 智能体验收正在从“能执行”走向“交付可验证”

OpenClaw 的结果未送达、NanoBot 的空完成、PicoClaw 的错误被当作回答，指向同一缺口：**执行成功、产物生成、结果持久化和用户收到结果是不同状态。**

**开发参考：**拆分任务状态，加入交付物检查、消息确认和可追踪关联标识，不以模型自述作为唯一成功依据。

### ② 上下文管理已是可靠性工程，而非单纯 token 优化

压缩阻塞、旧工具结果回填超限、技能静默截断，以及历史加载问题同时出现。它们并非都由同一机制引起，却共同影响长期使用的可预测性。

**开发参考：**分别管理模型上下文预算、持久化历史和前端分页状态；明确告知哪些内容被压缩、截断或未加载。

### ③ 多用户、多环境正在推动权限校验下沉到运行时

跨账号缓存、跨 Gateway 草稿、provider 配置回退、私有记忆重建和 MCP 身份绑定，说明安全边界不能只靠提示词或界面约定。

**开发参考：**在缓存、路由、工具参数、检索及外部服务调用处校验身份与归属；缺失配置时优先明确拒绝，而非静默回退。

### ④ 自动化需求正在转向“可恢复、可限流、可观察”

并发上限、账号级配额、启动重试、备份清理和运行耗时展示，表明用户开始关心日常运行成本，而不只是一次演示能否成功。

**开发参考：**将超时、重试、取消、资源预算和恢复流程纳入默认设计，并验证慢速设备及异常中断场景。

### ⑤ 测试价值正在从“覆盖代码”转向“证明行为”

ZeroClaw 的实际执行验证、NanoClaw 的真实 Slack 标识测试，均强调测试必须验证目标路径，而非仅满足模拟条件。

**开发参考：**优先补充故障注入、跨账号切换、升级回滚、长会话和并发竞争测试，并将修复 PR 追踪到具体发布版本。

---

## 决策结论

**本期最值得比较的，不是功能清单长度，而是端到端可靠性和修复交付能力。** OpenClaw 在更新规模与场景覆盖上领先；Hermes Agent 是桌面及任务运行方向的重要参照；ZeroClaw 的运行时与测试加固、CoPaw 的自动化与工作区提案也值得跟踪。

技术选型宜围绕实际场景开展统一验收：**长任务能否恢复、完成状态是否可信、结果是否最终送达、身份与数据是否隔离、修复是否进入可验证版本。** 当前快照尚不足以选出整体稳定性最优的项目。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-28｜项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **数据口径说明**：概览统计为过去 24 小时 Issue 更新 3 条、PR 更新 5 条；但所列 PR 的更新时间均为 12 月 27 日，存在时间窗口径差异。下文将其作为本期提供的最新 PR 动态分析；同时，`CLOSED` 不等于已合并，本文不将关闭状态直接视为代码已落地。PR 评论数为 `undefined`，不参与热度比较。

## 1. 今日速览

NanoBot 本期记录了 **3 条 Issue 和 5 条 PR 动态，无新版本发布**，在提供的样本中表现出一定开发活跃度。工作重点明显集中在 **WebUI 易用性与多任务展示**，5 条 PR 均由同一贡献者提交，其中 4 条已关闭、1 条仍开放，但实际合并情况无法从当前数据确认。新增的两个 Bug 分别涉及**子代理空完成**与**长会话历史无法继续加载**，前者值得优先核查，因为它影响任务完成状态的可信度。总体看，项目正推进交互层打磨，但核心代理执行可靠性和长会话体验仍有待验证的稳定性风险。  
相关：[最新 PR](https://github.com/HKUDS/nanobot/pulls) · [子代理问题 #7630](https://github.com/HKUDS/nanobot/issues/7630) · [历史加载问题 #7629](https://github.com/HKUDS/nanobot/issues/7629)

## 2. 项目进展

### 本期已关闭的重要 PR

以下为变更提案描述的改进，**是否已合并、是否进入可用版本仍需确认**。

| PR | 推进内容 | 用户价值 | 当前状态 |
|---|---|---|---|
| [#7626：避免并行活动分支挤占任务名称](https://github.com/HKUDS/nanobot/pull/7626) | 调整并行活动图的空间占用，针对十个后台任务同时运行时名称被截断的问题 | 改善窄屏和高并发任务场景下的任务辨识度 | 已关闭，合并状态未知 |
| [#7625：移除子代理面板标题的重复加载指示器](https://github.com/HKUDS/nanobot/pull/7625) | 有 Stop 按钮时以其外围动画作为运行提示；独立聊天无 Stop 按钮时保留标题动画 | 减少重复状态提示，让运行状态更清楚 | 已关闭，合并状态未知 |
| [#7624：精简确认、编辑器及连接面板](https://github.com/HKUDS/nanobot/pull/7624) | 优化确认按钮排列，减少空输入框、重复状态标签等对首屏空间的占用 | 降低手机端操作成本，提高关键控件可见性 | 已关闭，合并状态未知 |
| [#7623：MCP 工具描述可展开，简化技能删除](https://github.com/HKUDS/nanobot/pull/7623) | 优化长描述展示与描述阅读交互，并精简删除确认流程 | 改善小屏浏览体验，降低查看工具说明时误触开关的风险 | 已关闭，合并状态未知 |

**进展判断**：本期体现的是一组范围明确的体验优化，而非底层架构或能力边界的大幅扩展。若相关 PR 已合并，其主要收益将是提升移动端和多代理并行使用时的可读性、操作效率与状态一致性；现有数据不足以确认这些收益已交付用户。

## 3. 社区热点

**无法按讨论量识别真正的“热门话题”**：3 条 Issue 均为 **0 评论、0 👍**，PR 评论数缺失，所有所列 PR 的 👍 也为 0。以下按潜在影响与需求代表性列出关注点，而非热度排名。

- **代理任务究竟有没有完成？**  
  [Issue #7630](https://github.com/HKUDS/nanobot/issues/7630) 中，主会话收到 `done (completed)`，但子代理未执行调查、也未生成约定文件。背后的核心诉求是：**完成状态应与实际交付相符**，且工作区规则需要区分主代理与子代理的适用范围。

- **历史仍可搜索，为何不能滚动查看？**  
  [Issue #7629](https://github.com/HKUDS/nanobot/issues/7629) 指向长会话中的浏览与搜索体验不一致。用户需要的是长期使用后仍可稳定回溯的会话记录，而不只是继续发送消息的能力。

- **本地开发产物应能直接在聊天中展示。**  
  [PR #7627](https://github.com/HKUDS/nanobot/pull/7627) 来自 Git worktree 截图对比场景：工作区和媒体目录之外的图片显示为 “Attachment unavailable”。这体现了开发型个人助手对多目录、本地产物可视化的需求，同时涉及文件访问边界。

## 4. Bug 与稳定性

以下优先级为日报基于影响面的分析排序，**不是仓库官方定级**。

| 建议优先级 | 问题与影响 | 当前状态／缓解方式 | 是否有对应 fix PR |
|---|---|---|---|
| **高：任务正确性** | [#7630 子代理空完成](https://github.com/HKUDS/nanobot/issues/7630)：误将主会话分派规则应用于自身，尝试嵌套创建子代理被拒绝后停止，却返回完成状态 | 开放。报告者在明确子代理角色、禁止嵌套分派并调整指令顺序后成功交付；这只是单次重派结果，尚不能视为通用修复 | **所给数据中未见** |
| **中：历史可访问性** | [#7629 长会话向上滚动提前停止](https://github.com/HKUDS/nanobot/issues/7629)：报告称上下文压缩失败后无法继续查看更早消息，但搜索仍可命中，会话仍能使用 | 开放。报告称约 20 分钟后恢复；根因及其与压缩失败的因果关系尚未确认，不能据此认定消息丢失 | **所给数据中未见** |
| **中：附件展示** | [#7627 工作区外 Markdown 图片不可显示](https://github.com/HKUDS/nanobot/pull/7627)：影响 Git worktree 等多目录工作流 | 修复 PR 开放，带 `security`、`priority: p2` 等标签 | **有：#7627，待合并** |
| **较低：界面可读性与状态提示** | 并行任务名称被挤占、子代理面板重复加载动画 | 相关 PR 已关闭，实际合并状态未知 | [#7626](https://github.com/HKUDS/nanobot/pull/7626)、[#7625](https://github.com/HKUDS/nanobot/pull/7625) |

**维护重点**：优先为 #7630 补充可复现用例和产物验收检查；对 #7629 核查历史加载状态及恢复条件；对 #7627 则应同时验证展示能力和文件访问授权边界。

## 5. 功能请求与路线图信号

- **Seltz MCP 预设：降低搜索服务接入成本。**  
  [Issue #7628](https://github.com/HKUDS/nanobot/issues/7628) 请求增加 Seltz Web 搜索与页面抓取预设，使用 Streamable HTTP，使其接入方式接近现有 Tavily 等预设。Issue 已关闭，但未提供关闭原因或关联 PR，**无法判断是已实现、重复需求还是暂不采纳**。

- **MCP 配置体验持续细化。**  
  [PR #7623](https://github.com/HKUDS/nanobot/pull/7623) 与 [PR #7624](https://github.com/HKUDS/nanobot/pull/7624) 共同反映出工具说明、连接面板及确认流程的易用性方向。它们是较明确的近期产品打磨信号，但进入下一版本仍取决于实际合并情况。

- **工作区外本地图片支持是明确的在途变更。**  
  [PR #7627](https://github.com/HKUDS/nanobot/pull/7627) 已提出实现方案，若通过审查，有望改善多工作目录下的截图审阅体验；目前不能承诺发布版本或时间。

## 6. 用户反馈摘要

**本期没有可提炼的 Issue 评论内容**，以下仅依据 Issue 正文与 PR 描述，不代表社区共识。

| 使用场景 | 可确认的痛点或反馈 | 来源 |
|---|---|---|
| 主会话分派调查任务，并安排独立审核 | 子代理角色边界不清可能导致不执行任务却上报完成；更明确的角色指令在一次重试中奏效 | [#7630](https://github.com/HKUDS/nanobot/issues/7630) |
| 数千条消息的长期会话回溯 | 搜索能找到旧消息，滚动却无法抵达，影响历史查阅；继续对话不受影响 | [#7629](https://github.com/HKUDS/nanobot/issues/7629) |
| 在 Git worktree 中对比截图 | 图片存在但聊天界面无法显示，打断本地开发与审阅流程 | [#7627](https://github.com/HKUDS/nanobot/pull/7627) |
| 手机端管理 MCP 工具和并行任务 | 长描述、宽活动图及重复控件挤占屏幕，妨碍识别与操作 | [#7623](https://github.com/HKUDS/nanobot/pull/7623)、[#7626](https://github.com/HKUDS/nanobot/pull/7626) |

当前数据没有明确的满意度评价；重派成功或故障自行恢复，也不应被解读为用户满意或问题已解决。

## 7. 待处理积压

**无法识别长期未响应积压**：所列条目均创建于 12 月 27—28 日，观察窗口过短。维护者可优先跟进以下新近待办：

1. **确认子代理空完成的复现条件与状态语义**：补充失败日志、角色指令边界及交付物检查，避免只修提示词而遗漏完成判定问题。  
   [Issue #7630](https://github.com/HKUDS/nanobot/issues/7630)

2. **补齐长会话加载故障的诊断信息**：核查加载请求、前端状态、分页边界与压缩失败时序，明确为何约 20 分钟后恢复。  
   [Issue #7629](https://github.com/HKUDS/nanobot/issues/7629)

3. **审查本地图片访问范围与兼容性**：验证工作区外图片展示所需权限，避免以扩大文件访问面换取便利。  
   [PR #7627](https://github.com/HKUDS/nanobot/pull/7627)

4. **补充 Seltz 请求的处理结论**：当前关闭状态无法告诉用户该预设是否可用，建议注明实现位置、重复条目或不采纳原因。  
   [Issue #7628](https://github.com/HKUDS/nanobot/issues/7628)

**健康度结论**：本期可见持续的 WebUI 改进活动，但讨论互动有限、PR 合并与发布证据不足。下一阶段最值得观察的是：**代理完成状态是否可靠、长会话历史访问是否稳定，以及关闭的体验优化是否真正交付。**

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-28**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **统计口径**：基于提供的过去 24 小时数据汇总；具体分析覆盖展示的 30 条 Issue 和 20 条 PR。PR 评论数为 `undefined`，不能用于热度排名；未提供完整评论、合并记录及 Release 正文的部分，不作推断。

## 1. 今日速览

过去 24 小时，Hermes Agent 有 **50 条 Issue 更新、50 条 PR 更新和 1 个 Canary 版本发布**，开发与问题反馈均较活跃。Issue 中 49 条为新开或活跃、1 条关闭；PR 中 44 条待合并、6 条合并或关闭，但现有明细不足以确认实际合并数量。当前工作重点明显偏向**稳定性收敛**，涉及 Windows 更新与启动、长对话压缩、Anthropic 插件兼容及桌面端交互。总体看，项目修复提案供应积极，但多项关键修复仍处于 OPEN 状态，尚不能视为已交付成果。  
[项目仓库](https://github.com/NousResearch/hermes-agent)

## 2. 版本发布

### Canary：`canary.20261227T064431Z-v1.1.1`

- **版本标识**：`v1.1.1+canary.20261227T064431Z`
- **发布日期**：2026-12-27；计入本次日报的发布统计。
- **已知内容**：发布说明包含 Hermes Desktop 下载表，当前截取可确认提供 macOS Apple Silicon DMG。
- **更新内容与破坏性变更**：提供的正文在下载表处截断，**无法确认具体修复清单、破坏性变更或官方迁移要求**，也不能将今日 OPEN PR 归入该版本。
- **升级建议**：作为 Canary，建议先在非关键环境验证，重点回归长对话压缩、桌面端启动和更新流程；这属于基于当日风险的操作建议，并非发布说明中的迁移指引。

[Release 详情](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1)

## 3. 项目进展

### 已关闭事项：目前只能确认状态，不能确认交付

| 事项 | 已知进展 | 解读 |
|---|---|---|
| [PR #177621：JS 自动格式修复](https://github.com/NousResearch/hermes-agent/pull/177621) | CLOSED | 工作流既可能自动合并，也可能因 CI 失败或主分支变化自动关闭；缺少 merged 信息，不能计为已合并成果。 |
| [Issue #177517：Claude 订阅直连提供商不显示提示建议](https://github.com/NousResearch/hermes-agent/issues/177517) | CLOSED | 未提供关闭原因或关联提交，不能确认问题已修复。 |

**交付判断**：汇总中有 6 条 PR“已合并/关闭”，但展示明细不足以还原重要合并清单。因此，今日可以确认的是**修复方案持续形成**，无法可靠量化已有多少进入主分支或发布版本。

### 重要推进中 PR：均尚未合并

| 方向 | 提案及预期收益 |
|---|---|
| Windows 生命周期 | [#177632](https://github.com/NousResearch/hermes-agent/pull/177632) 替换来自已删除应用包的旧网关；[#177631](https://github.com/NousResearch/hermes-agent/pull/177631) 避免启动时等待已退出进程。两项均标记 P1。 |
| 长对话可靠性 | [#177628](https://github.com/NousResearch/hermes-agent/pull/177628) 限制压缩后重新放回的旧工具结果，避免上下文再次超限乃至会话重置，标记 P1。 |
| 插件与模型兼容 | [#177627](https://github.com/NousResearch/hermes-agent/pull/177627) 修复 Anthropic 下无严格 schema 的 JSON 模式；[#177618](https://github.com/NousResearch/hermes-agent/pull/177618) 保留 SDK 插件的原生多模态工具结果。 |
| 多机 Webapp | [#177635](https://github.com/NousResearch/hermes-agent/pull/177635) 修正远端聊天弹窗额外连接回页面来源机器的问题。 |

## 4. 社区热点

展示的 Issue 最高评论数为 **4**，所有展示条目的 👍 均为 **0**；目前更像分散的问题排查，而非形成大规模社区共识。

| 热点 | 热度 | 背后的诉求 |
|---|---:|---|
| [#177499：压缩暂缓被显示为回复截断或断线](https://github.com/NousResearch/hermes-agent/issues/177499) | 4 评论 | 用户需要区分“后台忙、稍后继续”和“真正失败”，避免无效重试与信任损耗。 |
| [#177501：删除房间成员会话后，该成员通道持续失效](https://github.com/NousResearch/hermes-agent/issues/177501) | 3 评论 | 托管房间需要可恢复的会话生命周期，以及准确、可操作的错误信息。 |
| [#177475：代理注入输出预留导致上下文超限](https://github.com/NousResearch/hermes-agent/issues/177475) | 3 评论 | 自定义代理、本地模型部署要求输入长度与输出额度联合约束，而非请求阶段才报 400。 |
| [#177578：搜索请求被静默限制为 20 条](https://github.com/NousResearch/hermes-agent/issues/177578) | 2 评论 | 工具实际行为应与 schema 一致，并明确告知截断，避免影响检索完整性。 |
| [#177496：macOS/Windows 看板调度缺少默认并发上限](https://github.com/NousResearch/hermes-agent/issues/177496) | 2 评论 | 自动化任务需要跨平台一致的资源保护，防止一次启动整个积压队列。 |

PR 因评论数据缺失，不作“讨论最热”排名；`ci-reviewed` 标签也不等同于已经合并。

## 5. Bug 与稳定性

以下按**潜在用户影响**排序，原有 P 级别另行注明。“未见 fix PR”仅表示本次提供的数据中没有明确对应项。

| 严重程度 | 问题及影响 | 修复状态 |
|---|---|---|
| **高｜P1** | Windows 更新后可能继续连接已删除应用包中的旧网关，导致每条消息失败。 | 已有 OPEN [PR #177632](https://github.com/NousResearch/hermes-agent/pull/177632)。 |
| **高｜P1** | Windows 启动误认已退出进程仍在运行，可能长时间无法启动。 | 已有 OPEN [PR #177631](https://github.com/NousResearch/hermes-agent/pull/177631)。 |
| **高｜P1** | 压缩后旧工具结果重新填满上下文，反复超限后可能触发会话重置。 | 已有 OPEN [PR #177628](https://github.com/NousResearch/hermes-agent/pull/177628)。 |
| **高｜原标 P2** | 开启压缩后首次模型请求因缺少 `summary_target_ratio` 属性崩溃。 | [Issue #177591](https://github.com/NousResearch/hermes-agent/issues/177591)，未见对应 fix PR。 |
| **高｜原标 P3** | 删除托管房间成员会话后，该成员通道据报持续失效，错误被标为 `runtime_draining`。 | [Issue #177501](https://github.com/NousResearch/hermes-agent/issues/177501)，未见对应 fix PR；建议按影响复核优先级。 |
| **中高｜P2** | macOS/Windows 配置未显式设限时，看板手动调度可能启动整个积压队列。 | [Issue #177496](https://github.com/NousResearch/hermes-agent/issues/177496)，未见对应 fix PR。 |
| **中高｜P2** | 安装失败后立即重试可能卡在“0 of 0 steps”；更新模式的取消按钮无效。 | [#177490](https://github.com/NousResearch/hermes-agent/issues/177490)、[#177491](https://github.com/NousResearch/hermes-agent/issues/177491)，未见对应 fix PR。 |
| **中高｜P2** | 后台任务结束与用户发言竞争，用户消息气泡被混入任务命令及原始输出。 | [Issue #177516](https://github.com/NousResearch/hermes-agent/issues/177516)，未见对应 fix PR。 |
| **中｜P1** | Anthropic 插件请求无 schema 的 JSON 输出，或 schema 未设 `additionalProperties` 时返回 400。 | 已有 OPEN [PR #177627](https://github.com/NousResearch/hermes-agent/pull/177627)。 |
| **中｜P2** | `computer_use` 在特定 cua-driver 能力发现结果下截图失败，未进入预期回退路径。 | [Issue #177526](https://github.com/NousResearch/hermes-agent/issues/177526)，未见对应 fix PR。 |
| **中｜P2/P3** | 损坏的持久化数据泄漏 `JSONDecodeError` 等底层异常，而非规范化拒绝或存储错误。 | 涉及 [#177483](https://github.com/NousResearch/hermes-agent/issues/177483)、[#177486](https://github.com/NousResearch/hermes-agent/issues/177486)、[#177481](https://github.com/NousResearch/hermes-agent/issues/177481)、[#177479](https://github.com/NousResearch/hermes-agent/issues/177479)，未见对应 fix PR。 |

**稳定性判断**：风险集中在会话状态、压缩、进程生命周期和异常恢复这些基础路径，影响不局限于界面体验。尤其应注意，[压缩 PR #177628](https://github.com/NousResearch/hermes-agent/pull/177628) 与[首请求崩溃 #177591](https://github.com/NousResearch/hermes-agent/issues/177591) 是不同故障，不能视为相互覆盖。

## 6. 功能请求与路线图信号

| 方向 | 需求或实现提案 | 纳入后续版本的信号 |
|---|---|---|
| 自动化任务上下文 | [PR #177634](https://github.com/NousResearch/hermes-agent/pull/177634)：向有限次 `chat -q` 任务转发白名单客户端环境变量。 | 已有代码提案，面向调度器传递 job ID、服务地址等任务级配置；合并时间未定。 |
| 消息平台解耦 | [PR #177633](https://github.com/NousResearch/hermes-agent/pull/177633)：`receive: false` 支持平台只发送、不接收。 | 有利于复用已有 Telegram webhook 架构，已进入 PR 阶段。 |
| 插件生态兼容 | [PR #177624](https://github.com/NousResearch/hermes-agent/pull/177624)：支持安装 Agent Plugins 1.1.0 格式。 | 已有实现提案，涵盖 skills 与 MCP 加载；摘要提示 hooks 存在限制，不能解读为全部能力兼容。 |
| 跨看板查询 | [Issue #177569](https://github.com/NousResearch/hermes-agent/issues/177569)：新增只读 `kanban_query`，支持跨板搜索与有界依赖查询。 | 仅见需求，未见对应 PR。 |
| 项目优先的信息架构 | [Issue #177488](https://github.com/NousResearch/hermes-agent/issues/177488)：Projects 与 Agents 平级，让多个智能体在同一项目中工作。 | 反映多智能体协作需求，但目前仍是需求信号。 |
| 设置渐进展示 | [PR #177630](https://github.com/NousResearch/hermes-agent/pull/177630)：默认隐藏低频设置，保留搜索入口和用户修改项。 | 已有实现，体现降低桌面端认知负担的方向。 |

**判断**：已有 OPEN PR 的功能比纯 Issue 更接近交付，但未提供里程碑，不能断言会进入下一版本。

## 7. 用户反馈摘要

> 未提供评论正文，以下仅提炼 Issue 描述中的用户报告，不补写评论观点或满意度结论。

- **“任务在继续，但我正在看的内容被打断。”** 用户查看并放大的视觉分析图片会随智能体下一步而关闭；点击侧边栏聊天也可能替换当前工作区。诉求是后台执行与前台阅读状态解耦。  
  [#177595](https://github.com/NousResearch/hermes-agent/issues/177595) · [#177522](https://github.com/NousResearch/hermes-agent/issues/177522)

- **“配置看起来有效，运行时却不是这样。”** `reasoning_effort` 出现校验误报与静默回退，旧安装还可能保留历史 `max_turns` 上限。痛点在于配置行为不透明，以及升级未带来预期默认值。  
  [#177514](https://github.com/NousResearch/hermes-agent/issues/177514) · [#177455](https://github.com/NousResearch/hermes-agent/issues/177455)

- **“自定义模型链路需要端到端保留能力信息。”** 后台 review 分支丢失 provider 信息后，支持原生视觉的模型仍可能收到图像文字描述，削弱用户自建模型配置的效果。  
  [#177524](https://github.com/NousResearch/hermes-agent/issues/177524)

- **“输入内容应保持原样。”** 粘贴代码时，代码块或行内代码中的 `@path` 被转换为文件引用 chip，妨碍命令和技术文本的准确传递。  
  [#177585](https://github.com/NousResearch/hermes-agent/issues/177585)

现有样本以缺陷报告为主，缺少明确正向评价，**不足以推导整体用户满意度**。

## 8. 待处理积压

所展示 Issue 基本创建于 12 月 27—28 日，且没有维护者回复时间线，**无法识别“长期未响应”事项**。下面列出应优先跟踪、避免形成长期积压的问题：

| 建议关注项 | 原因 |
|---|---|
| [#177591：首请求压缩崩溃](https://github.com/NousResearch/hermes-agent/issues/177591) | 直接阻断核心使用路径，当前未见对应修复提案。 |
| [#177501：房间成员通道持续失效](https://github.com/NousResearch/hermes-agent/issues/177501) | 用户报告缺少自愈与常规修复路径，原 P3 优先级值得复核。 |
| [#177455：旧安装保留历史轮数上限](https://github.com/NousResearch/hermes-agent/issues/177455) | 属于跨版本遗留配置问题，可能让升级用户继续遭遇任务中断。 |
| [#177472：macOS launchd 禁用状态被误判](https://github.com/NousResearch/hermes-agent/issues/177472) | 影响网关监督与启动可靠性，容易在重启或更新时反复暴露。 |
| [#177483](https://github.com/NousResearch/hermes-agent/issues/177483)、[#177486](https://github.com/NousResearch/hermes-agent/issues/177486)、[#177481](https://github.com/NousResearch/hermes-agent/issues/177481)、[#177479](https://github.com/NousResearch/hermes-agent/issues/177479)：持久化异常处理系列 | 建议统一审查解析、校验和错误映射，避免逐点修复后继续遗漏同类路径。 |

### 项目健康度结论

**活跃度高，稳定性修复投入明确，但交付闭环仍需观察。** 下一观察重点应是 Windows 与压缩相关 P1 PR 是否合并、是否进入可验证版本，以及首请求崩溃和会话失效问题是否获得明确处置；不宜仅凭 PR 更新量判断稳定性已改善。  
[Windows 修复 #177632](https://github.com/NousResearch/hermes-agent/pull/177632) · [压缩修复 #177628](https://github.com/NousResearch/hermes-agent/pull/177628) · [崩溃报告 #177591](https://github.com/NousResearch/hermes-agent/issues/177591)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-28**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**

> 本日报仅依据提供的过去 24 小时数据整理。PR 摘要存在截断，评论数未提供有效值，因此不推断完整实现、讨论热度或全仓库积压情况。

## 1. 今日速览

今日 PicoClaw 活跃度较低：Issues 更新 **0 条**，PR 更新 **1 条**，无新版本发布。唯一更新为待合并的稳定性修复 [PR #3509](https://github.com/sipeed/picoclaw/pull/3509)，聚焦 Pico WebSocket 客户端对 provider/agent 失败的识别与处理。今日没有 PR 合并或关闭，因此尚无可确认已进入主分支的新增改进。整体来看，开发关注点落在错误处理与客户端交互可靠性，但单日数据不足以判断项目长期健康趋势。

## 2. 项目进展

### 待合并：为 provider 失败发送可关联的错误帧
[PR #3509 — fix(pico): emit correlated error frame for provider failures](https://github.com/sipeed/picoclaw/pull/3509)

- **作者 / 状态**：`leni8ec`；OPEN；今日创建并更新。
- **当前问题**：Pico WebSocket 客户端目前会将 provider/agent 失败作为普通 `message.create` 文本接收，难以可靠区分错误与正常模型回答。
- **改进方向**：根据标题与可见摘要，该 PR 拟发送可关联的错误帧，改善客户端识别和处理失败的能力；具体关联字段、兼容行为及测试覆盖尚无法从现有资料确认。
- **实际推进程度**：已提出修复方案，但**尚未合并，不能视为问题已解决或已随版本交付**。

今日没有合并或关闭的重要 PR 记录。

## 3. 社区热点

今日唯一可见讨论对象为 [PR #3509](https://github.com/sipeed/picoclaw/pull/3509)。

| 指标 | 已知情况 |
|---|---|
| 状态 | 待合并 |
| 👍 反应 | 0 |
| 评论数 | 未知，原始字段为 `undefined` |
| 热度判断 | 缺少有效评论数据，无法认定为高热度讨论 |

该 PR 反映的核心诉求是：**客户端需要明确区分“正常回答”和“执行失败”**，避免把失败信息当成已完成的模型回复展示或保存。由于今日无其他 Issues/PRs 更新，无法形成有意义的社区热度排名。

## 4. Bug 与稳定性

### 中等风险：provider/agent 失败被当作正常回复
**修复状态：已有待合并 fix PR**  
关联：[PR #3509](https://github.com/sipeed/picoclaw/pull/3509)

- **影响范围**：Pico WebSocket 客户端的错误识别、结果展示及消息持久化流程。
- **可见症状**：失败信息通过普通 `message.create` 文本传递，客户端可能将原始 provider 错误详情保存或展示为完整回答。
- **风险评估**：主要影响交互正确性与会话记录质量；现有数据未报告崩溃、服务不可用或数据丢失。上述严重程度为基于摘要的分析判断，非项目官方分级。
- **建议关注**：审查错误帧与原请求的关联方式、现有客户端兼容性，以及失败路径是否仍可能被标记为正常完成。

今日无新增或更新的 Bug Issue；这不代表仓库不存在其他稳定性问题。

## 5. 功能请求与路线图信号

今日未发现独立的新功能请求。唯一可见信号来自 [PR #3509](https://github.com/sipeed/picoclaw/pull/3509)：项目正在尝试让 WebSocket 错误从普通文本转向更明确、可由程序识别的协议事件。

若该 PR 合并，可能改善客户端错误提示及失败状态管理；但现有资料没有里程碑、维护者承诺或发布计划，**不能确认其会进入下一版本**。

## 6. 用户反馈摘要

今日没有 Issues 更新，也未提供可读取的 Issues 评论，因此无法提炼真实用户的满意度、抱怨频率或典型使用案例。

[PR #3509](https://github.com/sipeed/picoclaw/pull/3509) 的作者描述揭示了一项具体痛点：接入 Pico WebSocket 的客户端可能把 provider 失败误当成正常回答。这属于 **PR 作者提供的问题描述**，不应扩展解读为已被多名用户验证的普遍反馈。

## 7. 待处理积压

| 待关注事项 | 当前状态 | 建议 |
|---|---|---|
| [PR #3509：provider 失败错误帧修复](https://github.com/sipeed/picoclaw/pull/3509) | 今日新建、待合并 | 关注协议兼容性、失败路径测试及审查进度 |

该 PR 创建于今日，**不属于长期积压**。本次数据未提供历史未响应 Issue 或 PR，无法识别长期滞留的重要事项，也不能据此判断维护响应速度。

---

**健康度结论**：今日呈现“低活跃、聚焦可靠性修复”的状态。积极信号是已有贡献者针对明确的客户端错误处理缺陷提交修复；待验证事项是审查、合并和最终交付进度。缺少历史活动、有效评论数据及完整待办列表，暂不宜对项目整体维护健康度作更强判断。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-28｜统计范围：所提供的过去 24 小时数据**

> **数据说明：**目标项目为 [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)，但提供的 PR 链接指向 `nanocoai/nanoclaw`，下文保留该来源，仓库归属有待核验。两条 PR 均标记为 **CLOSED**，不能据此认定已合并；评论数为 `undefined`，不按 0 处理。记录的创建、更新日期均为 2026-12-27，本文按所给统计窗口纳入。

## 1. 今日速览

过去 24 小时，数据记录到 **0 条 Issue 更新、2 条 PR 更新、0 个新版本**，可见活动量偏低，主要集中在维护与测试清理。两条 PR 均已关闭，但缺少合并信息，尚无法确认相关改动是否进入主分支。最明确的技术信号是 Slack 提及消息长度测试的真实性改进，另有一条范围较广的更新 PR，但摘要不足以判断实际内容。总体来看，今日更接近小规模维护日，现有数据不足以单独判断项目长期健康度。  
来源：[项目仓库](https://github.com/qwibitai/nanoclaw) · [PR #4770](https://github.com/nanocoai/nanoclaw/pull/4770) · [PR #4771](https://github.com/nanocoai/nanoclaw/pull/4771)

## 2. 项目进展

| PR | 状态 | 主要内容与进展判断 |
|---|---|---|
| [#4770：test(slack): use member ids in the mention-dense length test](https://github.com/nanocoai/nanoclaw/pull/4770) | 已关闭；是否合并未知 | 将 Slack 高密度提及场景的长度测试，从虚构用户名改为成员 ID。原测试预期将 `@user0` 转换为 `<@user0>`，但这并非有效的 Slack 提及格式，可能导致正确保留未知名称的适配器被误判为失败。该改动旨在提高测试有效性，不能据此认定修复了生产环境故障。 |
| [#4771：Update 2026.11.0](https://github.com/nanocoai/nanoclaw/pull/4771) | 已关闭；是否合并未知 | 标签涉及 channels、credentials、repository-maintenance、skills，但摘要主要是 PR 模板，缺少实际变更说明。标题中的版本号不等于正式发布，也不足以推断新增能力、兼容性或迁移要求。 |

**整体推进判断：**当前能确认的是两条 PR 完成了关闭流程；能明确解释的技术工作主要是 Slack 测试清理，尚无证据确认重大功能落地。

## 3. 社区热点

- **无法按讨论热度可靠排名。**两条 PR 的 👍 均为 0，评论数均缺失；没有 Issue 更新，因此不能识别“评论最多”或形成社区共识的话题。来源：[PR #4770](https://github.com/nanocoai/nanoclaw/pull/4770) · [PR #4771](https://github.com/nanocoai/nanoclaw/pull/4771)。
- **技术上值得关注的是 Slack 适配器测试边界。**[PR #4770](https://github.com/nanocoai/nanoclaw/pull/4770) 反映出一个维护诉求：测试应采用真实平台支持的标识方式，避免把合理的适配器行为误判为缺陷。这是测试质量信号，而非已证实的社区热点。

## 4. Bug 与稳定性

| 严重程度 | 问题 | 修复状态 |
|---|---|---|
| 低：测试准确性问题 | Slack 提及密集型长度测试使用不合法的提及示例，存在误报测试失败的风险；未提供生产影响证据。 | 已有针对性修改：[PR #4770](https://github.com/nanocoai/nanoclaw/pull/4770)，已关闭，是否合并待核验。 |

**未记录到新增崩溃、生产回归或高严重度 Bug 报告。**这仅表示所给窗口内无相关记录，不代表项目不存在此类问题。来源：[项目 Issues](https://github.com/qwibitai/nanoclaw/issues)。

## 5. 功能请求与路线图信号

- **无新增功能请求可供评估。**本窗口没有 Issue 更新，无法判断新的用户需求或优先级变化。来源：[项目 Issues](https://github.com/qwibitai/nanoclaw/issues)。
- **暂无可靠的下一版本功能预测。**[PR #4771](https://github.com/nanocoai/nanoclaw/pull/4771) 的标签提示涉及多个维护领域，但没有足够的变更正文与合并信息；[PR #4770](https://github.com/nanocoai/nanoclaw/pull/4770) 则属于测试清理，不宜解读为新增产品能力。

## 6. 用户反馈摘要

- **缺少可核验的真实用户反馈。**没有提供 Issue 评论或 PR 讨论正文，无法提炼用户使用场景、满意度及实际痛点。Slack 测试问题来自 PR 作者的技术说明，不应扩大解释为用户普遍遭遇的故障。来源：[项目 Issues](https://github.com/qwibitai/nanoclaw/issues) · [PR #4770](https://github.com/nanocoai/nanoclaw/pull/4770)。

## 7. 待处理积压

- **无法识别长期未响应事项。**本次数据没有开放 Issue、开放 PR 清单及历史等待时长；“本窗口无待合并 PR 更新”不等于“项目没有待合并 PR”。来源：[项目 Issues](https://github.com/qwibitai/nanoclaw/issues) · [项目 Pull Requests](https://github.com/qwibitai/nanoclaw/pulls)。
- **建议优先核验关闭结果与仓库归属。**确认两条 PR 是否合并、关闭原因及所属仓库，并补充 [PR #4771](https://github.com/nanocoai/nanoclaw/pull/4771) 的实际变更摘要，才能更准确评估交付进展。来源：[PR #4770](https://github.com/nanocoai/nanoclaw/pull/4770) · [PR #4771](https://github.com/nanocoai/nanoclaw/pull/4771)。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报
**日期：2026-12-28**  
**项目：[nullclaw/nullclaw](https://github.com/nullclaw/nullclaw)**

> 统计口径：基于所提供的过去 24 小时 GitHub 数据。数据未覆盖完整历史积压，且 PR 评论数字段缺失，因此不据此推断长期维护状态或讨论热度。

## 1. 今日速览

过去 24 小时，NullClaw 记录到 **1 条 PR 更新、0 条 Issue 更新、0 个新版本**，可见开发活动较少。唯一活跃项是待合并的 [PR #1109](https://github.com/nullclaw/nullclaw/pull/1109)，拟新增 TrustedRouter 这一 OpenAI 兼容网关提供商。本统计窗口内没有 PR 合并或关闭，因此尚无已落地的功能交付或修复成果。整体呈现**低活跃、仍有功能贡献流入**的状态，但单日数据不足以判断项目长期健康度。

## 2. 项目进展

### 新增网关接入提案，尚未合并
- **PR：**[feat(providers): add TrustedRouter as an OpenAI-compatible gateway #1109](https://github.com/nullclaw/nullclaw/pull/1109)
- **作者 / 状态：**jperla / OPEN。
- **拟推进内容：**新增标识为 `trustedrouter` 的 OpenAI 兼容提供商，参照现有 OpenRouter、Eden AI 网关条目的接入方式。
- **潜在价值：**扩展模型网关选择，为关注推理请求隐私及可信计算的用户提供另一种接入选项。
- **实际进度：**目前仅能确认提案已提交；本窗口内无合并或关闭记录，不能计为已交付能力。摘要中的加密、可信执行环境证明等描述属于 PR 的产品介绍，不能视为已完成独立安全验证。

## 3. 社区热点

### 唯一可见活跃项：TrustedRouter 集成
[PR #1109](https://github.com/nullclaw/nullclaw/pull/1109) 是本次数据中唯一更新的讨论载体，👍 为 **0**，评论数字段为 `undefined`，应视为**未知，而非零评论**。

其背后的潜在诉求是：在保持 OpenAI 兼容接口的同时，增加更重视隐私与可信计算的网关选择。不过，现有数据没有提供评论正文或用户响应，**不足以认定该需求已形成社区共识或讨论热点**。

## 4. Bug 与稳定性

- **新增故障信号：**所提供数据中没有 Bug、崩溃或回归问题报告，因此没有可按严重程度排序的条目，也没有对应 fix PR 可列出。这仅代表本窗口未观察到报告，不代表项目不存在问题。参见[项目 Issues](https://github.com/nullclaw/nullclaw/issues)。
- **待验证的集成风险：**唯一 PR 是功能接入，而非修复。后续评审可关注 OpenAI 兼容行为、鉴权配置、错误处理及现有提供商是否受到影响；这些是建议核验项，**并非已发现缺陷**。参见 [PR #1109](https://github.com/nullclaw/nullclaw/pull/1109)。

## 5. 功能请求与路线图信号

### 提供商生态继续扩展
[PR #1109](https://github.com/nullclaw/nullclaw/pull/1109) 释放出的明确信号是：贡献者希望通过既有网关接入模式扩展提供商生态，并加入以隐私和可信计算为卖点的选项。

**下一版本判断：**该能力已有具体 PR，具备进入后续版本的候选条件；但当前没有维护者批准、测试结果、里程碑或发布时间信息，无法确认是否会纳入下一版本。该信号来自贡献者提案，不能直接等同于官方路线图。

## 6. 用户反馈摘要

本次未提供任何 Issue 或评论正文，**无法提炼可验证的真实用户痛点、使用场景或满意度**。[PR #1109](https://github.com/nullclaw/nullclaw/pull/1109) 可以体现贡献者对新增隐私导向网关选项的意图，但不能替代用户反馈，也不足以推断用户对现有网关不满意。

## 7. 待处理积压

- **当前待处理项：**[PR #1109](https://github.com/nullclaw/nullclaw/pull/1109) 仍处于 OPEN 状态，创建于 2026-12-27，属于近期提交，**不应归类为长期积压**。建议维护者明确接入规范、测试及文档要求，并反馈评审方向。
- **长期未响应项：**本次未提供历史 Issue、PR 年龄或维护者响应记录，无法识别长期积压。完整情况需结合[开放 Issues](https://github.com/nullclaw/nullclaw/issues)与[开放 PR](https://github.com/nullclaw/nullclaw/pulls)进一步评估。

---

**健康度结论：**本日可见活动集中于一个新增网关提案，尚无合并交付，也未观察到新增故障报告。短期值得跟踪的是 [PR #1109](https://github.com/nullclaw/nullclaw/pull/1109) 能否获得维护者反馈并完成兼容性验证；现有数据不足以判断响应效率、积压压力或整体稳定性趋势。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期：2026-12-28**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> 统计范围为所提供的过去 24 小时数据，不代表项目全部存量事项。唯一 PR 的创建、更新时间均标注为 2026-12-27；本日报沿用其被纳入统计窗口的口径。

## 1. 今日速览

过去 24 小时，LobsterAI 记录到 **1 条 PR 更新、0 条 Issue 更新、0 次版本发布**，可见开发与社区活动较低。唯一更新是机器人提交的安全依赖升级 [PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597)，拟修复 `SKILLs/pptx` 中 `sharp` 依赖的高危漏洞。该 PR 仍处于开放状态，当前没有已合并或已发布的修复成果。整体呈现“**低活跃度、以安全维护为主**”的状态；已出现自动化漏洞发现与修复提案，但维护者响应、测试验证及修复落地情况尚不可见。

## 2. 项目进展

### 安全依赖升级已提出，尚未合并
- **事项：**[PR #3597 — fix(deps): bump sharp to 0.35.5 to fix a high-severity vulnerability](https://github.com/netease-youdao/LobsterAI/pull/3597)
- **作者 / 状态：**`skytale-bot` / OPEN。
- **变更范围：**将 `SKILLs/pptx` 中的 `sharp` 从 `0.34.5` 升级至 `0.35.5`，针对公告编号 `GHSA-f88m-g3jw-g9cj` 所指向的高危漏洞。
- **实际进展：**已形成明确的修复提案，但过去 24 小时没有 PR 合并或关闭记录，因此不能将其计为已完成的稳定性改进。
- **待确认：**提供的数据不包含 CI 结果、人工审查意见或兼容性验证记录，暂无法判断是否已具备合并条件。

## 3. 社区热点

### 唯一可见关注事项：`sharp` 高危漏洞修复
[PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597) 是本次数据中唯一的活跃条目，👍 为 **0**；评论数字段为 `undefined`，属于数据缺失，**不能视为零评论**。

该事项反映的是依赖安全维护需求，而非已获广泛讨论的社区热点。由于没有 Issue 更新和可用评论内容，当前无法判断用户关注度、维护者态度或社区共识。

## 4. Bug 与稳定性

| 严重程度 | 问题 | 修复状态 | 影响与不确定性 |
|---|---|---|---|
| **高危，按 PR 摘要标注** | `SKILLs/pptx` 使用的 `sharp 0.34.5` 被报告涉及 `GHSA-f88m-g3jw-g9cj` | 已有 [fix PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597)，尚未合并 | 已知涉及该目录下的依赖；实际可触发路径、部署暴露面及用户影响未在数据中说明 |

今日没有新增 Bug、崩溃或回归 Issue 的记录，但这不等于不存在相关问题。

**维护建议：**优先审查该依赖升级，确认受影响调用路径，并验证依赖安装、构建及相关 PPTX 技能流程是否正常。现有数据不足以断言漏洞可被实际利用，也不足以认定升级完全兼容。  
关联：[PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597)

## 5. 功能请求与路线图信号

- **没有可识别的新功能需求。**本次数据没有 Issue 更新，唯一 PR 属于安全修复，不涉及新增用户能力。
- **近期信号偏向维护性工作。**若 [PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597) 通过验证并合并，可成为后续版本的安全更新内容；目前没有发布计划或维护者承诺，不能认定其将进入下一版本。

## 6. 用户反馈摘要

本次没有提供 Issue 评论或 PR 评论正文，**无法提炼真实用户痛点、使用场景或满意度**。[PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597) 来自自动化机器人，其漏洞报告不能替代终端用户反馈，也不能据此推断已有用户遭遇故障或安全事件。

## 7. 待处理积压

### 优先关注：尚未落地的高危依赖修复
[PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597) 仍待审查与合并。建议维护者明确验证结果及处理安排，避免安全修复长期停留在提案阶段。

该 PR 创建于 2026-12-27，**不能归类为长期未响应积压**；数据也未提供完整历史清单，因此无法识别其他长期悬而未决的重要事项。

---

**项目健康度结论：**今日可见活动较少，但存在自动化安全维护信号。当前最值得跟踪的是 [PR #3597](https://github.com/netease-youdao/LobsterAI/pull/3597) 能否完成审查、测试与合并；仅凭一天的数据，尚不足以判断项目长期活跃度或整体维护质量。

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
**日期：2026-12-28｜统计范围：所提供的过去 24 小时 GitHub 更新**

> **数据口径**：项目名称按 CoPaw 展示，但所提供条目均指向 `agentscope-ai/QwenPaw`，下文链接据此生成，不推断仓库更名或迁移关系。PR 评论数为 `undefined`，且未提供 Issue 评论正文，因此无法完整评估讨论热度或引用评论观点。

## 1. 今日速览

过去 24 小时共更新 **2 条 Issue、15 条 PR**，其中 **12 条 PR 待合并、3 条已关闭**，没有新版本发布。提交侧活跃度较高，重点集中在任务调度、会话恢复、服务商限流和桌面使用体验，但数据中**没有可确认已合并的 PR**，尚不能将这些提案视为已交付成果。稳定性方面，文本定时任务转 Agent 任务崩溃已有两份修复 PR，Telegram 在慢速机器上的启动超时则尚未见对应修复。贡献结构较集中：ykakade 提交了 15 条 PR 中的 **10 条**，同时有带首次贡献者标签的提交，显示社区参与面在扩大，但维护者仍面临较明显的审查压力。  
相关：[调度修复 #9512](https://github.com/agentscope-ai/QwenPaw/pull/9512) · [Telegram 问题 #9514](https://github.com/agentscope-ai/QwenPaw/issues/9514) · [首次贡献者 PR #9513](https://github.com/agentscope-ai/QwenPaw/pull/9513)

## 2. 项目进展

### 今日关闭的重要 PR：暂未形成可确认的交付

以下 3 条 PR 均为 **CLOSED**，并带有 `Close-and-review-later` 标签。应理解为关闭、留待后续评估，而非已合并上线；标签也不足以证明存在明确的重启时间表。

| PR | 拟解决的问题 | 当前进展与意义 |
|---|---|---|
| [#9524 飞书合并同一次回复的文本消息](https://github.com/agentscope-ai/QwenPaw/pull/9524) | 非流式回复中，每个文本步骤单独发消息，工具调用较多时产生大量手机通知 | 降低通知噪声的需求明确，但本次关闭不代表能力已落地 |
| [#9523 Console 展示回复耗时](https://github.com/agentscope-ai/QwenPaw/pull/9523) | 用户需查日志或编写插件才能了解耗时 | 拟展示总耗时、模型调用和工具调用次数，属于可观测性增强，暂未交付 |
| [#9520 允许禁用内置 ASK 规则](https://github.com/agentscope-ai/QwenPaw/pull/9520) | 用户修改 Tool Guard 或增加 allow 规则后，内置规则仍可能要求审批 | 暴露治理配置优先级和可解释性问题，方案仍待后续评估 |

**整体判断**：本日更多是“问题定位与方案储备”的推进，而不是已验证的功能交付。尤其是上述 3 项，不宜计入已完成的版本改进。

## 3. 社区热点

由于 PR 评论数缺失，以下仅按 **Issue 已知评论数**及关联提交判断关注度，不构造完整热度排名。

### ① 定时任务类型转换崩溃：讨论与修复最集中
[#9510](https://github.com/agentscope-ai/QwenPaw/issues/9510) 有 **3 条评论、0 个 👍**，是本批数据中评论最多的 Issue，并出现两份关联修复：[PR #9511](https://github.com/agentscope-ai/QwenPaw/pull/9511)、[PR #9512](https://github.com/agentscope-ai/QwenPaw/pull/9512)。

背后诉求是：用户希望将已有提醒直接升级为 Agent 任务，而不是重新创建任务。故障发生在 CLI 发出更新请求之前，直接阻断这一操作。

### ② Telegram 启动超时：基础接入可靠性受关注
[#9514](https://github.com/agentscope-ai/QwenPaw/issues/9514) 有 **2 条评论、0 个 👍**。报告涉及 Windows 10 慢速机器上 worker 错过启动期限、之后不再重试，以及 Console 插件更新未生效。

这反映出低性能设备场景对**启动容错、自动恢复和错误诊断信息**的需求。本批数据中未见对应修复 PR。

## 4. Bug 与稳定性

以下按对核心使用流程的影响作相对排序，**并非项目官方严重等级**。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：渠道不可用** | [#9514 Telegram 启动超时](https://github.com/agentscope-ai/QwenPaw/issues/9514)：报告称慢速机器上启动超时后不再重试，导致渠道无法启动；同时存在错误原因不清晰、插件更新未生效的反馈 | **未见对应 fix PR**；后两项是否同一根因尚不明确 |
| **高：会话持续失败** | [#9525 视频数量超限后的会话恢复](https://github.com/agentscope-ai/QwenPaw/pull/9525)：特定供应商报错措辞未被识别，后续轮次继续发送相同视频，导致会话持续失败 | **修复 PR 待合并**；拟扩展视频、音频数量限制错误识别及恢复处理 |
| **中高：浏览器读取异常** | [#9526 FastAPI 路由兼容性](https://github.com/agentscope-ai/QwenPaw/pull/9526)：FastAPI 0.168.5 的部分路由候选对象没有 `matches()`，使带作用域的 PawApp 浏览器读取抛异常 | **修复 PR 待合并**；拟使用 `effective_route_contexts()` |
| **中：调度更新受阻** | [#9510 文本任务转 Agent 任务崩溃](https://github.com/agentscope-ai/QwenPaw/issues/9510)：`request: null` 导致 CLI 处理失败；原任务保持不变，暂无数据丢失迹象 | **两份修复 PR 待处理**：[#9511](https://github.com/agentscope-ai/QwenPaw/pull/9511)、[#9512](https://github.com/agentscope-ai/QwenPaw/pull/9512) |
| **中：历史记录访问受限** | [#9522 发送消息后无法继续加载旧历史](https://github.com/agentscope-ai/QwenPaw/pull/9522)：清理缓存时连同历史范围及分页游标一起删除，滚动加载因此中断 | **修复 PR 待合并**；摘要指向分页状态问题，不能据此认定历史数据丢失 |

两条 Issue 均报告于 **2.3.1.post1**；仅凭当前数据，不能确认这些问题是否由该版本引入。

## 5. 功能请求与路线图信号

以下均属于**社区已提交的方案**，不是官方版本承诺。

| 方向 | PR 与需求 | 路线图信号 |
|---|---|---|
| 服务商级配额 | [#9521 跨模型共享请求配额](https://github.com/agentscope-ai/QwenPaw/pull/9521)：缓解按模型限流与账号总额度不匹配造成的 429 | 对免费模型、多模型用户价值直接，但涉及限流语义变更，需重点验证兼容性 |
| MCP 身份边界 | [#9518 将工具参数绑定可信请求身份](https://github.com/agentscope-ai/QwenPaw/pull/9518)：通过可选 `context_arguments` 避免身份参数完全由模型填写 | 多用户数据访问安全是明确方向；仍需审查可信上下文来源与隔离边界 |
| 存储运维 | [#9519 存储用量报告及数据库压缩](https://github.com/agentscope-ai/QwenPaw/pull/9519)：删除历史后 SQLite 文件不自动缩小 | 从功能可用走向长期运行维护；摘要给出的案例为约 239 MB 文件仅含约 9 MB 有效数据 |
| 桌面文件工作流 | [#9516 使用默认应用打开、定位工作区文件](https://github.com/agentscope-ai/QwenPaw/pull/9516) | 减少下载副本后脱离工作区编辑的问题，面向办公文档场景 |
| 搜索扩展 | [#9517 增加 Keenable 可选搜索提供方](https://github.com/agentscope-ai/QwenPaw/pull/9517) | 扩大搜索选择；提案保留 AnySearch 为默认 |
| 模型生态 | [#9515 内置 Maritaca AI](https://github.com/agentscope-ai/QwenPaw/pull/9515) | 扩展 OpenAI 兼容服务商接入及模型发现 |
| 国际化 | [#9513 巴西葡萄牙语模板与 Console 翻译](https://github.com/agentscope-ai/QwenPaw/pull/9513) | 与 Maritaca 接入共同体现对葡语用户使用体验的关注，但不能据此推断官方市场计划 |

**下一版本观察重点**：调度转换、历史分页和路由兼容性修复范围相对明确，更适合作为近期补丁候选；大型功能 PR 仍需更多审查与验证。当前没有发布计划，不能确认任何一项将进入下一版本。  
相关：[调度修复 #9512](https://github.com/agentscope-ai/QwenPaw/pull/9512) · [历史分页 #9522](https://github.com/agentscope-ai/QwenPaw/pull/9522) · [路由兼容性 #9526](https://github.com/agentscope-ai/QwenPaw/pull/9526)

## 6. 用户反馈摘要

**未提供 Issue 评论正文，以下仅提炼报告及 PR 描述中的使用痛点，不将其包装为评论共识。**

- **希望自动化任务能够平滑升级**：用户将普通提醒转换为 Agent 任务时被 CLI 崩溃阻断；既有任务保留，但转换操作无法完成。[Issue #9510](https://github.com/agentscope-ai/QwenPaw/issues/9510)
- **慢速设备也需要可恢复的渠道启动流程**：Telegram 超时后不重试，使一次启动失败演变为持续不可用。[Issue #9514](https://github.com/agentscope-ai/QwenPaw/issues/9514)
- **长会话既要能恢复，也要能回查**：视频限额错误导致会话持续失败，分页状态问题则影响旧记录访问。[PR #9525](https://github.com/agentscope-ai/QwenPaw/pull/9525) · [PR #9522](https://github.com/agentscope-ai/QwenPaw/pull/9522)
- **用户关注运行成本和维护成本**：账号级配额、数据库占用、飞书通知数量都表明需求正延伸到长期日常使用体验。[PR #9521](https://github.com/agentscope-ai/QwenPaw/pull/9521) · [PR #9519](https://github.com/agentscope-ai/QwenPaw/pull/9519) · [PR #9524](https://github.com/agentscope-ai/QwenPaw/pull/9524)

当前没有足够材料判断用户整体满意度，也没有可引用的明确正面评价。

## 7. 待处理积压

本批条目创建于 12 月 27—28 日，且缺少维护者响应时间，**无法识别“长期未响应”的积压**。以下是建议优先处理的当前队列：

1. **补齐 Telegram 问题的诊断与负责路径**：确认超时后重试策略、复现条件，并分开核查插件更新失败是否相关。[Issue #9514](https://github.com/agentscope-ai/QwenPaw/issues/9514)
2. **收敛重复调度修复**：比较两份实现、选定合并方案，并覆盖 `request: null` 的回归测试，减少重复审查。[PR #9511](https://github.com/agentscope-ai/QwenPaw/pull/9511) · [PR #9512](https://github.com/agentscope-ai/QwenPaw/pull/9512)
3. **明确“关闭后再审”的后续入口**：对飞书文本合并、耗时展示、ASK 配置给出重提条件或跟踪 Issue，避免需求失联。[PR #9524](https://github.com/agentscope-ai/QwenPaw/pull/9524) · [PR #9523](https://github.com/agentscope-ai/QwenPaw/pull/9523) · [PR #9520](https://github.com/agentscope-ai/QwenPaw/pull/9520)
4. **优先审查安全与数据维护类变更**：可信身份绑定和数据库压缩分别涉及权限边界与数据操作，应避免仅以功能演示作为验收依据。[PR #9518](https://github.com/agentscope-ai/QwenPaw/pull/9518) · [PR #9519](https://github.com/agentscope-ai/QwenPaw/pull/9519)

**健康度结论**：项目提交活跃、问题到修复提案的响应较快，但本日尚无可确认合并成果；短期健康度的关键在于，将开放修复转化为经过验证的交付，并为未解决的渠道启动故障建立清晰的处理闭环。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-28｜统计范围：所提供的过去 24 小时 GitHub 数据**

> **数据边界**：本日报依据提供的 6 条 Issue 和 20 条 PR 明细整理；PR 更新总数为 35 条，其余 15 条未展示。PR 评论数均为 `undefined`，且未提供评论正文，因此无法可靠评选 PR 讨论热度、总结评论观点，或核实未展示的合并成果。

## 1. 今日速览

[ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) 过去 24 小时有 **6 条 Issue、35 条 PR 更新**，贡献活动较活跃，工作覆盖运行时、模型接入、记忆、消息渠道和测试质量。PR 中 **31 条待合并、4 条已合并或关闭**，但后者未提供明细，因此当天实际交付成果尚无法确认。当前最值得关注的是技能因提示词预算被静默丢弃、本地模型默认超时，以及待修复的模型配置回退和私有记忆重建索引问题。整体呈现出“**修复与测试加固密集、同时扩展服务商生态**”的特征，但提交活跃度不能直接等同于发布成熟度。

## 2. 项目进展

### 已合并／关闭成果：暂无法逐项确认

统计显示有 **4 条 PR 已合并或关闭**，但未提供编号、内容及最终状态；当前展示的 20 条 PR 均为 OPEN。因此，不能将下列工作计入“已落地修复”，也无法量化当天实际合入的功能规模。[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)

### 待合并工作的主要推进方向

| 方向 | 代表 PR 与预期价值 | 状态 |
|---|---|---|
| 网页聊天事件完整性 | [#13795](https://github.com/zeroclaw-labs/zeroclaw/pull/13795) 提前订阅 WebSocket 广播，避免首个客户端消息前的事件丢失；[#13793](https://github.com/zeroclaw-labs/zeroclaw/pull/13793) 在聊天轮次结束后刷新会话列表 | 待合并 |
| 运行时恢复与审批 | [#13784](https://github.com/zeroclaw-labs/zeroclaw/pull/13784) 修正 AMQP 激活回滚后的关联任务取消记录；[#13782](https://github.com/zeroclaw-labs/zeroclaw/pull/13782) 重算审批票数时保留渠道身份 | 待合并 |
| 长期记忆质量 | [#13785](https://github.com/zeroclaw-labs/zeroclaw/pull/13785) 防止相似事实在合并时错误继承“偏好”类型，改善记忆分类准确性 | 待合并 |
| 测试有效性 | [#13774](https://github.com/zeroclaw-labs/zeroclaw/pull/13774)、[#13775](https://github.com/zeroclaw-labs/zeroclaw/pull/13775)、[#13771](https://github.com/zeroclaw-labs/zeroclaw/pull/13771) 分别强化 MCP 参数过滤、Firecrawl 回退、IPv6 HTTP 请求的实际执行验证 | 待合并 |

**进展判断**：候选改动具有较强的可靠性导向，尤其重视消除“测试通过但未真正验证目标行为”的情况。不过，当前证据主要反映修复储备增加，而非已完成交付。

## 3. 社区热点

可见 Issue 中，仅两条获得 **1 条评论**，其余均为 0 条；所有展示条目的 👍 均为 0，尚未形成明显的高热度讨论。

- **技能被静默丢弃：[Issue #13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)**  
  1 条评论，与本地模型超时问题并列可见 Issue 评论数首位。诉求不仅是扩大默认预算，更是避免启用更多工具后，智能体能力在缺少明显提示的情况下退化。

- **本地推理默认超时不一致：[Issue #13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779)**  
  1 条评论。报告称 Ollama 已获得更长默认超时，但 llama.cpp、vLLM、LM Studio 及自定义入口仍可能在 120 秒被中断，反映本地模型用户对一致配置行为的需求。

- **Matrix 问题出现对应修复提交：[Issue #13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791) → [PR #13792](https://github.com/zeroclaw-labs/zeroclaw/pull/13792)**  
  讨论量不高，但问题与修复均在提供的数据中出现，是较明确的社区响应信号；修复仍待合并。

**注意**：PR 评论数缺失，不能将展示顺序视为真实热度排名。

## 4. Bug 与稳定性

### 用户新报告的 Bug

以下三项均由报告者标注为 **S2：行为退化**；同级内按潜在影响范围排序，并非重新定级。

| 优先关注 | 问题与影响 | 修复状态 |
|---|---|---|
| 1 | [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)：默认 `max_system_prompt_chars=64000` 在身份文件与大量工具 schema 共存时可能不足，导致部分技能被静默截断；可能影响全工具配置下的智能体行为 | 所给明细中未见对应 fix PR |
| 2 | [#13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779)：多个本地模型服务在未设置 `timeout_secs` 时仍采用 120 秒超时，长推理请求可能提前终止 | 所给明细中未见对应 fix PR |
| 3 | [#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791)：Matrix 回复处理会误删用户合法的前置 Markdown 引用，包括纯引用消息 | 已有 [#13792](https://github.com/zeroclaw-labs/zeroclaw/pull/13792)，待合并 |

### 待审 PR 暴露的其他重要风险

- **模型配置隔离——优先审查**：[PR #13778](https://github.com/zeroclaw-labs/zeroclaw/pull/13778) 带有 `domain:security`、`risk:high` 标签，拟在指定 provider profile 已移除时明确拒绝执行，避免回退使用智能体自身配置的密钥和地址。该标签不等同于已确认的漏洞等级，但涉及凭据与路由边界。
- **私有记忆处理边界**：[PR #13780](https://github.com/zeroclaw-labs/zeroclaw/pull/13780) 拟限制 SQLite 向量重建仅处理共享记录，在缓存查询或调用 embedding 服务前排除私有笔记，并在写回时复查归属。
- **硬件输入安全性**：[PR #13773](https://github.com/zeroclaw-labs/zeroclaw/pull/13773) 拟在触碰 GPIO 前拒绝缺失或格式错误的参数，避免无效输入导致错误电平操作。

提供的数据中未见明确的崩溃报告；上述内容主要涉及功能退化、状态一致性及安全边界。

## 5. 功能请求与路线图信号

| 需求／方向 | 用户价值 | 下一版本信号 |
|---|---|---|
| 定时任务结果改为仪表盘通知 | 避免无绑定会话的 `cron_result` 被追加到每个打开的聊天中，并提供运行详情入口 | [Issue #13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794)，未见直接对应 PR |
| 正式支持 MySQL 8.4 LTS | 从兼容 MariaDB 协议的“尽力支持”，推进到明确测试和支持的记忆后端 | [Issue #13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761)，仍处需求阶段 |
| 说明模型级输出预算 | 文档需覆盖同一端点、相同上下文容量但输出上限不同的模型 | [Issue #13788](https://github.com/zeroclaw-labs/zeroclaw/issues/13788)，尚无补丁 |
| 新增模型与搜索服务 | Xindu 模型接入，以及可选的 Seltz 网页搜索 | 已有 [PR #13790](https://github.com/zeroclaw-labs/zeroclaw/pull/13790)、[PR #13789](https://github.com/zeroclaw-labs/zeroclaw/pull/13789) |
| Telegram 命令菜单可选 | 保持渠道运行，同时允许运营者不发布机器人命令菜单；拟新增默认开启的 `register_commands` | 已有 [PR #13787](https://github.com/zeroclaw-labs/zeroclaw/pull/13787) |

**判断**：已有实现 PR 的 Xindu、Seltz 和 Telegram 配置项，比纯需求更接近候选交付，但没有维护者承诺、合并结果或版本计划，不能断言会进入下一版本。

## 6. 用户反馈摘要

**未提供评论正文，以下仅提炼 Issue 描述中的用户反馈，不将其视为评论共识。**

- **“配置更完整，能力反而可能减少”**：全工具启用场景暴露系统提示词预算问题。用户需要的不只是更大容量，还包括技能是否成功加载的可观测性。[#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)
- **本地模型需要更合理的等待策略**：较慢推理被固定默认时限中断，且不同本地服务的行为不一致，增加配置排查成本。[#13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779)
- **多会话与后台任务需要清晰分流**：定时任务结果进入所有打开的聊天，会干扰会话上下文和仪表盘使用体验。[#13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794)
- **部署用户重视正式支持承诺**：MySQL 需求强调测试覆盖和官方支持，而非仅能接受 `mysql://` 连接串。[#13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761)

数据中没有明确的满意度表达，不宜据此推断整体用户满意度。

## 7. 待处理积压与维护建议

**无法识别长期未响应积压**：所展示条目均于 2026-12-27 创建或更新，缺少历史等待时间、维护者回复和评审记录。以下是当前待处理重点，而非“长期搁置”认定。

1. **优先评审安全与隔离边界**：检查 [#13778](https://github.com/zeroclaw-labs/zeroclaw/pull/13778)、[#13780](https://github.com/zeroclaw-labs/zeroclaw/pull/13780) 的回归覆盖及兼容影响。
2. **为高影响 S2 问题明确负责人**：技能截断 [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) 与本地模型超时 [#13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779) 在可见数据中尚无对应修复 PR。
3. **推进已有修复闭环**：重点跟进 Matrix [#13792](https://github.com/zeroclaw-labs/zeroclaw/pull/13792)、网关事件 [#13795](https://github.com/zeroclaw-labs/zeroclaw/pull/13795) 和会话刷新 [#13793](https://github.com/zeroclaw-labs/zeroclaw/pull/13793) 的测试、评审与合入。
4. **关注待合并队列消化能力**：本次更新集合中有 31 条待合并 PR，但这不是仓库总积压量；建议补充仓库级等待时长与评审数据后，再判断是否存在维护瓶颈。[PR 队列](https://github.com/zeroclaw-labs/zeroclaw/pulls)

**综合健康度判断：贡献活跃、修复方向务实；交付完成度与评审吞吐仍待更多数据验证。**

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*