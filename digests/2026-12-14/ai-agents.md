# OpenClaw 生态日报 2026-12-14

> Issues: 33 | PRs: 52 | 覆盖项目: 13 个 | 生成时间: 2026-12-14 10:58 UTC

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
**日期：2026-12-14｜观察窗口：过去 24 小时｜项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> **数据口径**：本日报基于提供的 GitHub 快照。PR 仅展示部分记录，评论数均为 `undefined`，且 `CLOSED` 未区分“已合并”与“直接关闭”；Release 说明存在截断。因此，下文不将关闭等同于修复上线，也不推断缺失的评论内容或迁移要求。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **33 条 Issue 更新**（23 条新开/活跃、10 条关闭）、**52 条 PR 更新**（40 条待合并、12 条已合并/关闭），并记录了 **3 个版本发布条目**，开发与问题分诊活跃度较高。今日主线是 **Gateway 更新与恢复、会话状态一致性、消息交付真实性，以及权限与依赖安全**，而非大规模新增功能。风险侧值得优先关注两项 P0：重复卸载导致工作区数据丢失的问题已关闭，但修复上线情况不明；macOS 更新后反复要求凭据修复的问题仍开放。整体来看，项目修复投入较集中，但多项 PR 仍等待作者补充或维护者审查，**活跃度高不等于稳定性风险已经收敛**。  
来源：[仓库](https://github.com/openclaw/openclaw) · [数据丢失问题 #222029](https://github.com/openclaw/openclaw/issues/222029) · [macOS 更新问题 #222273](https://github.com/openclaw/openclaw/issues/222273)

## 2. 版本发布

### [v2026.12.12-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.3)
可见更新集中在 **Persistent reasoning 与上下文压缩后的连续性**：

- 切换 Persistent reasoning 开关时，保持 GPT-6.3 Astra 对话能够继续响应。
- 重新打开已压缩的对话时恢复截止时间。
- 对话压缩后，将已经完成的工具结果交回原始响应。

**影响与注意事项**：有利于减少长对话、推理模式切换和工具调用交错时的状态丢失。该版本为 Beta；建议重点回归“模式切换—压缩—工具结果返回”链路。提供的说明已截断，**无法确认完整变更、破坏性变更或迁移步骤**。

### [v2026.12.11](https://github.com/openclaw/openclaw/releases/tag/v2026.12.11)
可见亮点包括：

- 群组工具与媒体权限按**当前轮次请求者**执行，覆盖 WhatsApp、Discord 语音消息交付。
- Gateway 重启和中断交付的保留工作相关改进，但具体说明被截断。

**影响与注意事项**：权限按请求者执行，意味着群组中不同成员可能得到不同的工具或媒体操作结果；管理员应回归测试角色权限及语音消息场景。现有摘要不足以确认是否需要配置迁移。

### [v2026.11.33](https://github.com/openclaw/openclaw/releases/tag/v2026.11.33)
这是 **仅面向 Gateway 的 `extended-stable` 版本**，项目将其定位为当前相当于 LTS 的维护通道：

- 基于 2026 年 11 月末的 OpenClaw。
- 纳入关键安全、可靠性与性能修复，以及新模型支持等更新。

**影响与注意事项**：适合希望减少主线功能变动的 Gateway 部署者评估；不能据此推断桌面端也获得相同更新。具体回补清单及跨通道迁移方式需查看完整发布说明。

## 3. 项目进展

### 已关闭的重要事项：有推进，但不能全部认定已上线

| 事项 | 今日状态与推进意义 |
|---|---|
| [依赖检查修复 PR #222360](https://github.com/openclaw/openclaw/pull/222360)、[PR #222364](https://github.com/openclaw/openclaw/pull/222364) | 两条均关闭，处理 `CleanupPathUnresolved` 无使用者却被导出的检查失败；对应 [Issue #222359](https://github.com/openclaw/openclaw/issues/222359) 也已关闭。目标是恢复主线依赖检查，不改变运行时行为；具体合并关系未知。 |
| [跨会话任务期间回复用户 PR #222362](https://github.com/openclaw/openclaw/pull/222362) | 已关闭。针对其他会话通过 `sessions_send` 派发任务时，本地用户消息被导入该任务、导致用户收不到回复的问题。属于多智能体交互正确性改进，但未提供合并标记。 |
| [原生应用翻译刷新 PR #222368](https://github.com/openclaw/openclaw/pull/222368) | 已关闭，目标是通过可审查流程同步生成的本地化资源；不能据此认定 Android 手工资源翻译滞后问题也已解决。 |

### 仍在推进的重点

- **Gateway 更新一致性**：[PR #221880](https://github.com/openclaw/openclaw/pull/221880) 修复 macOS Git 重装后 CLI 已更新、运行中 Gateway 仍服务旧版本；[PR #222286](https://github.com/openclaw/openclaw/pull/222286) 修复旧 Clawdbot Gateway 因安装路径含 `openclaw` 而漏清理。两者仍开放。
- **子智能体结果恢复**：[PR #222257](https://github.com/openclaw/openclaw/pull/222257) 尝试恢复“先报告失败、稍后实际成功”的任务结果；[PR #222361](https://github.com/openclaw/openclaw/pull/222361) 处理准备工作区期间运行时变化导致的提前失败。
- **大型数据库恢复成本**：[PR #222365](https://github.com/openclaw/openclaw/pull/222365) 保留失效进程租约回收后的完整性验证记录，避免重启时重复全量验证；摘要给出了 125 GiB 数据库场景。

**整体判断**：今日进展以修复正确性和消除维护阻塞为主。现有材料无法量化实际合入量，但开放 PR 已覆盖多个核心可靠性链路，后续重点是审查、验证和发布闭环。

## 4. 社区热点

当前 Issue 评论量最高仅为 **3 条**，且展示记录的 👍 均为 0；更适合称为“相对活跃议题”，尚不能认定存在广泛社区共识。PR 评论数缺失，无法可靠排名。

| 相对活跃议题 | 互动与背后诉求 |
|---|---|
| [#221918：ChatGPT 路由丢失 catalog compat](https://github.com/openclaw/openclaw/issues/221918) | **3 条评论，开放**。显式配置 OpenAI 模型后，缓存与 Code Mode 兼容信息可能丢失；诉求是自定义配置不应削弱原有模型能力。 |
| [#222252：Windows 控制台反复闪现](https://github.com/openclaw/openclaw/issues/222252) | **2 条评论，开放**。运行时探测反复启动 `node.exe --version`，成功结果未缓存且未隐藏窗口；体现常驻个人助手对“安静后台运行”的要求。 |
| [#222084：取消子智能体丢失部分回复](https://github.com/openclaw/openclaw/issues/222084) | **2 条评论，已关闭**。用户希望停止任务时仍保留已有产出与终止标记，而非丢弃执行过程。 |
| [#222276：Memory Import 返回导航测试错误](https://github.com/openclaw/openclaw/issues/222276) | **2 条评论，已关闭**。重点是区分不同入口的返回行为，避免测试错误预期阻塞开发。 |

## 5. Bug 与稳定性

以下按原始优先级及潜在影响排序；没有给出可确认 PR 编号时，明确保留不确定性。

| 严重度 | 问题与影响 | 状态 / Fix PR |
|---|---|---|
| **P0 · 数据丢失** | [#222029](https://github.com/openclaw/openclaw/issues/222029)：重复执行 `uninstall --state` 删除首次保留的工作区，且仍声称“已保留”。 | **Issue 已关闭**；未提供可确认的对应修复 PR 或发布版本。 |
| **P0 · 更新阻塞** | [#222273](https://github.com/openclaw/openclaw/issues/222273)：macOS 离线维护期间更新重启，反复要求修复凭据；报告者请求列为发布阻断项。 | **开放**，需维护者审查与产品决策；未见明确 Fix PR。 |
| **P2 · 权限边界** | [#222311](https://github.com/openclaw/openclaw/issues/222311)：要求 sandbox 的自定义角色仍可创建启用状态的命令自动化，需验证权限约束是否贯穿执行链路。 | **开放**，标记已有开放关联 PR，但快照未给编号。 |
| **P2 · 插件固定版本记录** | [#222325](https://github.com/openclaw/openclaw/issues/222325)：启动后安装记录被规范化为裸包名，导致安全审计认为插件未固定版本。 | **开放**，待安全审查与补充信息；不能直接认定实际安装版本发生漂移。 |
| **P2 · 消息交付误报** | [#222312](https://github.com/openclaw/openclaw/issues/222312)：仅发送附件拒绝警告，也可能报告回复交付成功。 | **开放**，未见明确 Fix PR。 |
| **P2 · 更新状态残留** | [#222321](https://github.com/openclaw/openclaw/issues/222321)：切回正在运行的版本后，先前暂存的更新仍待执行，下次启动可能进入已放弃的版本。 | **开放**，标记有关联开放 PR，编号未提供。 |
| **P2 · Code Mode 状态** | [#222304](https://github.com/openclaw/openclaw/issues/222304)：会话中途切换 sandboxMode 后 Code Mode 不可用；[#222305](https://github.com/openclaw/openclaw/issues/222305)：策略拒绝或插件重载后 MCP 返回内部投影错误。 | **均开放**，分别待补充信息、现场复现；未见明确 Fix PR。 |
| **P2 · Gateway 版本不一致** | [#221832](https://github.com/openclaw/openclaw/issues/221832)：macOS Git 重装未更新运行中 Gateway；[#222270](https://github.com/openclaw/openclaw/issues/222270)：Linux 旧 Gateway 漏清理。 | 对应 [#221880](https://github.com/openclaw/openclaw/pull/221880)、[#222286](https://github.com/openclaw/openclaw/pull/222286) 均开放。 |
| **回归 · Termux 维护受阻** | [#222370](https://github.com/openclaw/openclaw/issues/222370)：2026.12.10 的 SQLite 暂存祖先目录检查阻止 `doctor --fix`。 | **开放**，未见明确 Fix PR。 |

另有两类需要跟进：

- **已关闭但发布闭环不明**：子智能体取消丢失部分回复 [#222084](https://github.com/openclaw/openclaw/issues/222084)、Tlon 将 SSE 拒绝误报为成功 [#222251](https://github.com/openclaw/openclaw/issues/222251)。关闭不能替代版本验证。
- **依赖与 CI 安全加固仍在审查**：Convex CLI 修补 [#221970](https://github.com/openclaw/openclaw/pull/221970)、minimatch 修补 [#221977](https://github.com/openclaw/openclaw/pull/221977)、限制 CI 缓存写权限 [#222366](https://github.com/openclaw/openclaw/pull/222366)。可见影响范围主要是 QA/CI 工具链，不能外推为所有运行时部署均受影响。

## 6. 功能请求与路线图信号

### 已有实现 PR，近期可重点观察

- **`/btw` 更接近完整聊天上下文**：[PR #222363](https://github.com/openclaw/openclaw/pull/222363) 提议允许读取文件并复用当前聊天提示缓存，解决快捷追问无法查看刚生成文件的问题。涉及工具权限且变更较大，仍需安全审查。
- **Antigravity 长会话持续遵守工作区规则**：[PR #222367](https://github.com/openclaw/openclaw/pull/222367) 尝试让 `AGENTS.md` 规则贯穿整个聊天，并更新 acpx 依赖。
- **更细的模型推理控制**：[PR #222318](https://github.com/openclaw/openclaw/pull/222318) 为 Mistral 上的 GLM 5.4、DeepSeek V4.1 Flash 提供 reasoning effort 选择。
- **Google AI Ultra 成为独立发布验证路径**：稳定版真实 OAuth 验证 [#222316](https://github.com/openclaw/openclaw/pull/222316) 与 Beta 模拟验证 [#222317](https://github.com/openclaw/openclaw/pull/222317)，表明维护方向不再把 API Key 或 Gemini CLI 验证视为该登录路径的替代证明。

### 需求明确，但尚无对应实现证据

- **OpenAI 独立登录选项**：[#222324](https://github.com/openclaw/openclaw/issues/222324) 希望避免静默复用 Codex CLI 登录及共享 refresh token，仍需产品决策。
- **Slack 线程自动标题**：[#222295](https://github.com/openclaw/openclaw/issues/222295) 希望达到 Telegram、Discord 的可辨识性，解决多线程侧栏难区分的问题。
- **讯飞 Spark 原生配置入口**：[#222272](https://github.com/openclaw/openclaw/issues/222272) 请求加入 Spark X2.6、X2.6-4B，降低自定义 OpenAI-compatible 接入门槛。

### 方向性变化

[PR #222218](https://github.com/openclaw/openclaw/pull/222218) 提议移除内置 Dreaming，同时保留手工会话导入。依据是单个工作区 30 晚、2,974 次候选出现却未记录晋升的观察；**不能推广为所有用户的效果结论**。该 PR 仍开放，也尚非已确定的发布计划。

## 7. 用户反馈摘要

**未提供评论正文，以下仅从 Issue 描述提炼，不冒充评论原话，也不推断用户满意度。**

- **“成功”提示必须对应真实结果**：附件警告被计成交付成功 [#222312](https://github.com/openclaw/openclaw/issues/222312)，以及回复已到达却收到 Telegram 失败提示 [#222269](https://github.com/openclaw/openclaw/issues/222269)，说明用户需要可信的交付回执，而不仅是操作已提交。
- **自动化场景更在意失败分类与重试**：Codex 在 WAN 中断时将路由发现失败记为 `unknown` [#222282](https://github.com/openclaw/openclaw/issues/222282)，会降低定时任务故障诊断的可操作性。
- **个人部署环境并不标准化**：Windows 窗口闪烁 [#222252](https://github.com/openclaw/openclaw/issues/222252)、Termux 修复受阻 [#222370](https://github.com/openclaw/openclaw/issues/222370)、fake-IP 代理下设备码登录失败 [#222319](https://github.com/openclaw/openclaw/issues/222319)，体现跨平台与代理环境兼容性的现实压力。
- **长任务必须可中止、可恢复、保留成果**：取消子智能体丢失部分回复 [#222084](https://github.com/openclaw/openclaw/issues/222084)，与迟到成功结果恢复 PR [#222257](https://github.com/openclaw/openclaw/pull/222257)，指向持久化执行过程的共同需求。

## 8. 待处理积压

**当前快照不足以识别“长期未响应”积压**：展示条目主要创建于 12 月 13—14 日，且缺少维护者响应时间线。以下是应优先跟进的审查队列，而非长期无人处理的定论。

| 优先事项 | 建议关注点 |
|---|---|
| [P0 macOS 更新问题 #222273](https://github.com/openclaw/openclaw/issues/222273) | 明确是否正式列为发布阻断，并区分离线维护暂态与真实凭据损坏，避免引导用户进行不必要的恢复操作。 |
| [卸载状态保护 PR #222048](https://github.com/openclaw/openclaw/pull/222048) | 当前标记 `needs proof`，涉及数据丢失及多种目录重叠边界；应优先补充可重复验证。它关联的是 #222039，不能视作 #222029 的已确认修复。 |
| [cron 编辑保留失败计数 PR #221813](https://github.com/openclaw/openclaw/pull/221813) | 已标记证据充分、等待维护者查看，适合尽快完成审查，防止编辑任务时清零故障历史。 |
| [定时读取来源授权 PR #221857](https://github.com/openclaw/openclaw/pull/221857) | 涉及已批准来源在插件或连接器替换后是否仍保持授权边界，需同时审视安全性与兼容性。 |
| [消息接纳延迟 #222058](https://github.com/openclaw/openclaw/issues/222058) | 同一 agent 数据库的其他写入会拖慢消息持久接纳，当前仍需现场复现；建议补充并发负载与延迟数据。 |

**健康度结论**：OpenClaw 今日呈现出高活跃、重可靠性修复的状态。最需要改善的不是提交数量，而是 **P0 风险确认、开放修复 PR 的验证与审查，以及“问题关闭—修复合入—版本可用”的可追踪闭环**。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-14｜观察范围：所提供的过去 24 小时 GitHub 快照**

> **分析口径**：Issue、PR 数均为窗口内更新条目，不是新增量或仓库总量；`CLOSED` 不等于已合并，发布也不代表包含当日 PR。项目详情、评论及发行说明存在缺失，因此健康度评估仅反映本次可见信号，不作为长期维护能力或安全性的排名。NanoClaw、CoPaw 的项目名称与条目仓库路径存在差异，沿用原摘要口径。

## 1. 生态全景

个人 AI 助手开源生态的竞争重点，正在从“接入更多模型和工具”转向“可靠、安全地完成完整任务”。本批 13 个项目合计记录 **136 条 Issue 更新、222 条 PR 更新、5 个 Release 条目**，活动主要集中在 OpenClaw、Hermes Agent、ZeroClaw、NanoBot 和 CoPaw。执行授权、会话一致性、子智能体恢复、真实消息交付，以及手机远程接续，构成跨项目共同议题。与此同时，开发活跃与实际交付之间仍存在证据缺口：大量变更处于待审或关闭状态，不能直接视为用户已获得修复。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 本窗口健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 33 | 52 | 3 条：Beta、常规版、Gateway extended-stable | 活跃度高，可靠性治理集中；P0 风险及修复发布闭环仍需确认 |
| **NanoBot** | 15 | 28 | 无 | 界面与执行链路打磨活跃；执行防护、摘要残留、最终回复丢失待处理 |
| **Hermes Agent** | 50 | 50 | 1 个 v1.0.3 Canary 构建 | 问题与方案密集；窗口内无 PR 合并/关闭，审批阻塞与脱敏问题需优先验证 |
| **PicoClaw** | 4¹ | 0 | 无 | 执行权限安全报告集中，暂无可见修复进展 |
| **NanoClaw** | 1 | 6 | 无 | 自动化维护较强，4 条 PR 来自机器人；渠道兼容与重连结果待核实 |
| **NullClaw** | 4¹ | 1 | 无 | 安全反馈集中；尚无对应修复，私密披露渠道可用性值得关注 |
| **IronClaw** | 3 | 0 | 无 | 当日活动全部来自安全报告；审批边界待确认 |
| **LobsterAI** | 2 | 20 | 无 | 办公与移动端工程推进较强；海外登录阻塞、实际交付状态待确认 |
| **TinyClaw / TinyAGI** | 0 | 0 | 无 | 单日无活动，无法据此判断长期健康度 |
| **Moltis** | 0 | 5 | 无 | 桌面与远程接入开发集中；缺少合并及用户验证证据 |
| **CoPaw / QwenPaw** | 15 | 17 | 无 | 修复提案活跃；安全规则、会话不可恢复及白屏问题优先级较高 |
| **ZeptoClaw** | 0 | 0 | 无 | 单日无活动，无法据此判断长期健康度 |
| **ZeroClaw** | 9 | 43 | v0.9.1 | 有明确版本交付；动态配置投入较大，安全边界与发布链路仍需核验 |

¹ PicoClaw、NullClaw 各含一条时间口径存在差异的随附记录。

**解读重点：**
- **活动量领先不等于交付领先**：Hermes Agent 有 50 条 PR 更新，但窗口内均待合并；OpenClaw、NanoBot 等项目的关闭记录也不能直接计为合并产出。
- **发布渠道更值得结合部署目标看**：Beta、Canary 适合验证，不能与常规发布等同；OpenClaw 的 extended-stable 仅面向 Gateway。

## 3. OpenClaw 在生态中的定位

### 优势：覆盖面广，开始体现分层运维需求

OpenClaw 在本窗口拥有**最多的 PR 更新量（52 条）与 Release 条目（3 条）**，同时覆盖 Gateway、原生应用、多消息渠道、模型认证、长期会话和子智能体，呈现综合型助手平台特征。

相较其他项目，其较突出的信号是：

- **兼顾功能演进与维护通道**：Gateway extended-stable 为减少主线变动提供选择，是部署者需求分化的体现；但不能外推至桌面端。
- **可靠性治理覆盖多个层次**：从会话压缩后恢复工具结果，到 Gateway 重启、进程租约与大型数据库恢复，关注点不止聊天界面。
- **多渠道权限正在细化**：群组工具与媒体权限按当前轮次请求者执行，比简单的群组级允许/拒绝更贴近真实多人使用场景。

### 技术路线差异

| 对照项目 | OpenClaw 的相对侧重 | 对方更突出的当日信号 |
|---|---|---|
| NanoBot | 多端、多渠道及运行时边界治理 | 子智能体统一为后台 Session、Apps 配置目录统一，偏向内部模型简化 |
| Hermes Agent | Gateway 运维、升级恢复、渠道交付正确性 | Desktop、Kanban、审批、插件热重载和任务树预算，偏向工作流运营 |
| ZeroClaw | 会话连续性、更新一致性与分层维护通道 | 配置轮次间动态生效、长驻 worker 更新、Provider 一致性 |
| LobsterAI、Moltis | 较广的平台与集成覆盖 | 办公产物、原生桌面、手机远程接续等具体产品体验 |

### 社区规模：只能比较活动，不能据此排名用户体量

OpenClaw 的 **33 条 Issue、52 条 PR** 显示其处于高活动梯队；Hermes Agent 的 Issue 更新更多，ZeroClaw 的 PR 活动也较密集。但缺少活跃贡献者、独立用户、Stars、下载量和长期响应数据，**无法断言 OpenClaw 社区规模最大**。ZeroClaw 发布说明中的 77 位贡献者属于版本累计数据，也不能与单日活动直接比较。

**定位结论**：OpenClaw 是本样本中覆盖面较广、维护渠道较分化的综合型项目；其代价是升级、权限、会话和渠道之间的交互复杂度较高。当前关键不是继续增加集成，而是证明核心链路能够稳定闭环。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **执行授权必须贯穿所有入口** | OpenClaw、NanoBot、PicoClaw、NullClaw、IronClaw、CoPaw、ZeroClaw | 普通工具、PTY、cron、后台任务采用一致策略；模型生成的 `confirmed=true` 不应替代可信授权 |
| **会话状态与生命周期一致性** | OpenClaw、NanoBot、Hermes Agent、CoPaw、LobsterAI | 清空后不残留旧摘要；压缩后保留工具结果；跨端恢复正常；达到迭代上限后仍可继续使用 |
| **多智能体可取消、可恢复、可计费** | OpenClaw、NanoBot、Hermes Agent、ZeroClaw | 保留部分成果、接纳迟到成功结果、超时终止后台 worker、统一任务树预算 |
| **交付与显示必须反映真实结果** | OpenClaw、NanoBot、Hermes Agent、LobsterAI | 区分已提交、已生成、已送达、已显示；避免警告被计为成功或最终答复消失 |
| **手机接续本地助手** | NanoBot、LobsterAI、Moltis | PWA 可用性、远程历史同步、附件预览、受控配对与撤销、跨地区登录 |
| **配置与运行时保持一致** | OpenClaw、Hermes Agent、NanoBot、CoPaw、ZeroClaw | 避免磁盘代码与运行代码不一致；统一配置目录；验证热重载和动态策略生效 |
| **非标准环境适配** | OpenClaw、NanoBot、Hermes Agent、CoPaw、NanoClaw | Windows 后台窗口、Termux、代理语义、离线初始化、容器重建与外部客户端版本兼容 |

这些需求的共同点是：**用户要求控制的不只是模型输出，而是整个执行系统的状态和后果。**

## 5. 差异化定位分析

以下目标用户是依据本日功能与问题推断的适配人群，不代表官方市场定位；架构判断仅限摘要中可见的组件。

| 项目/组别 | 功能侧重 | 更适配的用户与场景 | 可见技术特征 |
|---|---|---|---|
| **OpenClaw** | 综合助手、多渠道、长期任务 | 需要多端接入和持续运行的个人部署者 | Gateway、持久会话、上下文压缩、跨会话委派、分层发布通道 |
| **NanoBot** | WebUI/PWA、插件、Agent 执行 | 重视网页与手机体验、希望配置较统一的用户 | 拟将子智能体统一为常规后台 Session，并建立 Apps 设置目录 |
| **Hermes Agent** | 桌面工作流、看板、审批、预算 | 多网关、无人值守及多智能体编排用户 | Kanban、Profile、审批门、插件重载、任务树成本关联 |
| **ZeroClaw** | 长驻服务配置、Provider 与渠道 | 经常调整配置、关注运行控制的部署者 | cron/heartbeat worker、动态配置、SQLite 会话与回执事务提案 |
| **LobsterAI** | 办公产物、浏览器、移动远程 | 文档与演示创作、跨设备办公用户 | 可编辑 PPT、模板版本、浏览器执行、桌面至手机历史同步 |
| **Moltis** | 原生桌面与个人远程访问 | 本地运行、手机访问、偏重桌面体验的用户 | 原生设置管理、实验性 Relay 配对、签名测试版流水线提案 |
| **NanoClaw** | 消息渠道与运行环境维护 | 依赖 WhatsApp、Signal 等渠道的部署者 | Agent/Node 镜像、外部客户端及 OneCLI 集成维护 |
| **CoPaw** | 本地工具、插件、精细模型配置 | 需要文件处理、记忆配置和多平台扩展的用户 | Tool Guard、治理规则、Windows AppContainer、独立摘要模型提案 |
| **PicoClaw、NullClaw、IronClaw** | 本窗口主要体现执行安全审查 | 需要重点核查权限边界的评估者 | 分别暴露 hook/PTY、调度/沙箱、审批优先级等不同审查面 |
| **TinyClaw、ZeptoClaw** | 无当日信息 | 无法据本快照判断 | 不宜从名称或零活动推断架构与定位 |

## 6. 社区热度与成熟度

### 活跃度分层

- **高频迭代层：OpenClaw、Hermes Agent、ZeroClaw**  
  PR 更新均超过 40 条。OpenClaw 偏可靠性治理与维护通道建设；Hermes Agent 偏问题发现和工作流能力扩展；ZeroClaw 同时推进版本发布与动态配置。

- **持续推进层：NanoBot、LobsterAI、CoPaw**  
  分别有 28、20、17 条 PR 更新。NanoBot 兼顾体验巩固和会话重构；LobsterAI 产品能力扩展较明显；CoPaw 更需要优先消除核心可用性和安全配置问题。

- **聚焦维护或产品开发层：NanoClaw、Moltis**  
  前者以依赖、镜像和渠道维护为主，后者集中于桌面与远程访问。活动规模较小不意味着维护质量较低。

- **安全报告主导层：PicoClaw、NullClaw、IronClaw**  
  本窗口的主要信号来自安全报告，尚不足以评价修复速度，更不能据此认定漏洞普遍可利用。

- **无可见活动层：TinyClaw、ZeptoClaw**  
  只能确认单日静默，不能判定停更。

### 热度不等于成熟度

可见 Issue 的最高评论数仅为 **3 条**，大部分为 0–2 条，点赞也普遍为 0；当前更准确的表述是“开发和报告密集”，而非“社区讨论热烈”。

成熟度应观察：**风险分诊、测试证据、合并结果、版本可用性和恢复能力**。OpenClaw 的维护通道、ZeroClaw 的安全公告、Moltis 的签名测试版提案分别体现不同维度的工程建设，但都不足以单独构成整体成熟度排名。

## 7. 值得关注的趋势信号

### 1. 安全竞争正在从“有配置”转向“能强制执行”

多个项目同时出现拒绝规则、沙箱、审批、急停或 hook 未按预期生效的报告。不能据此认定存在同源漏洞，但说明**配置存在与执行约束成立是两回事**。

**开发参考**：建立跨入口权限测试矩阵，覆盖即时调用、PTY、cron、子智能体、热重载和异常失败；明确哪些策略失败时必须拒绝执行。

### 2. Agent 正在成为持久化任务系统，而不只是聊天循环

迟到结果、容器重建、租约回收、超时后 worker 继续运行和任务树预算，都是持续执行系统的问题。

**开发参考**：将任务状态、幂等性、取消传播、恢复语义和成本归属作为基础设施设计，而不是交给提示词解决。

### 3. “完成”的定义正在变严格

生成成功、发送成功、客户端显示成功并非同一事件。OpenClaw 的交付误报、NanoBot 的最终答复丢失、Hermes 的显示异常和 LobsterAI 的刷新问题共同说明这一点。

**开发参考**：拆分“已接纳—执行中—已生成—已投递—已呈现”状态，避免单一成功标记掩盖中间失败。

### 4. 手机正在成为本地助手的控制端

NanoBot、LobsterAI、Moltis 的方向表明，手机价值不仅是聊天，还包括远程接续、审批、查看产物和访问本地能力。

**开发参考**：远程授权、设备撤销、历史同步与账号准入应和界面一起设计；否则移动端功能会被登录或连接环节阻断。

### 5. 可运营性正在成为新的差异化能力

稳定维护通道、插件重载、动态配置、任务树预算和签名测试版，说明生态开始补齐长期运行所需的运维体系。

**开发参考**：选型时应把升级恢复、版本可核验性、权限可观测性、成本上限和安全披露流程纳入验收，而不只比较模型与工具数量。

---

**决策结论**：本日样本中，OpenClaw 更适合作为综合能力与长期运行治理的核心参照；Hermes Agent、ZeroClaw 分别值得跟踪工作流运营和动态配置路线；NanoBot、LobsterAI、Moltis 在交互与产品体验上提供了不同选择。对任何项目，投入生产前最重要的验证仍是：**权限是否真正生效、任务能否停止与恢复、结果是否真实送达，以及修复能否追踪到具体可用版本。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-14｜项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **数据口径**：依据提供的过去 24 小时快照；28 条 PR 中仅展示了 20 条详情。PR 的 `CLOSED` 状态不能单独证明已合并，以下统一称“已关闭”，不将其直接视为已进入主分支。未提供 Issue 评论正文，PR 评论数为 `undefined`，因此无法判断具体评论观点及 PR 讨论排名。

## 1. 今日速览

过去 24 小时共有 **15 条 Issue 更新、28 条 PR 更新**，其中 Issue 关闭 5 条，PR 合并或关闭共 23 条，开发与问题处理活跃度较高。今日工作主要集中在 **WebUI 移动端体验、流式显示及 Agent 执行可靠性**，多项用户反馈已有对应关闭的修复 PR，例如图片转发回归与移动端语言菜单问题（[#7288](https://github.com/HKUDS/nanobot/pull/7288)、[#7299](https://github.com/HKUDS/nanobot/pull/7299)）。架构层面，后台子智能体会话重构和 Apps 配置目录统一正在推进，但仍处于待合并阶段（[#7306](https://github.com/HKUDS/nanobot/pull/7306)、[#7303](https://github.com/HKUDS/nanobot/pull/7303)）。当前主要风险是执行命令防护、会话清理残留及最终回复丢失；今日无新版本，不能将 PR 关闭等同于用户已获得更新。

## 2. 项目进展

### WebUI：集中处理移动端可用性与阅读体验

| 方向 | 重要 PR（均为已关闭） | 推进价值 |
|---|---|---|
| 移动端菜单 | [#7299](https://github.com/HKUDS/nanobot/pull/7299) 语言选择器保持在菜单内；[#7286](https://github.com/HKUDS/nanobot/pull/7286) 避免触摸操作后出现悬浮提示 | 对应语言菜单越界、提示遮挡等实际操作障碍 |
| Android PWA | [#7298](https://github.com/HKUDS/nanobot/pull/7298) 尊重系统旋转锁；[#7280](https://github.com/HKUDS/nanobot/pull/7280) 调整主屏幕图标适配 | 改善安装式移动端使用体验 |
| 流式阅读 | [#7308](https://github.com/HKUDS/nanobot/pull/7308) 增加节奏化 Blur-in 与实时预览；[#7312](https://github.com/HKUDS/nanobot/pull/7312) 流式显示代码行号 | 针对文字突现、停顿及代码结束后布局跳动提出改进 |
| 工作区与通知 | [#7302](https://github.com/HKUDS/nanobot/pull/7302) 隐藏失效工作区；[#7281](https://github.com/HKUDS/nanobot/pull/7281) 避免通知遮挡移动工具栏 | 降低无效项目入口与误触风险 |

### Agent 与运行环境：补齐“能执行、能转发、能离线”的可靠性

- **恢复图片的可用文件引用**：[#7288](https://github.com/HKUDS/nanobot/pull/7288) 为模型输入中的图片配对文件路径，对应“看得见图片、却不能转发原文件”的回归。
- **降低首次离线使用的外部依赖**：[#7297](https://github.com/HKUDS/nanobot/pull/7297) 打包 `cl100k_base`，针对本地模型部署仍因分词资源下载失败而无法完成首次请求的问题。
- **改善命令执行及诊断信息**：[#7305](https://github.com/HKUDS/nanobot/pull/7305) 为 Unix 子进程提供默认 `PATH`；[#7279](https://github.com/HKUDS/nanobot/pull/7279) 在无法保存工具输出时保留首尾内容；[#7309](https://github.com/HKUDS/nanobot/pull/7309) 针对重复得到相同结果的 shell 调用增加一次提示。以上 PR 均已关闭。

**进展判断**：今日更像一次覆盖面较广的质量打磨，而非已完成的大功能发布。移动端与执行链路有明确修复活动，但是否落地仍需核验合并记录与后续发行内容。

## 3. 社区热点

可见 Issue 的讨论量整体较低，最高仅 **2 条评论**，全部条目的 👍 均为 0，尚无明显高热度争议。

- **MCP OAuth 账号切换**：[#7267](https://github.com/HKUDS/nanobot/issues/7267)，已关闭，2 条评论，为可见 Issue 中最多。用户希望不删除服务器配置就能退出 OAuth，并提出 Cloudflare 预设需求；核心诉求是将“凭据生命周期”与“集成配置生命周期”分离。关闭原因及是否实现未提供。
- **同一聊天中的进度消息可能吞掉最终答复**：[#7278](https://github.com/HKUDS/nanobot/issues/7278)，开放，1 条评论。相比界面问题，它直接影响用户能否收到任务结果，值得优先跟进。
- **移动端与图片回归形成集中反馈**：[#7283](https://github.com/HKUDS/nanobot/issues/7283)、[#7285](https://github.com/HKUDS/nanobot/issues/7285)、[#7284](https://github.com/HKUDS/nanobot/issues/7284)、[#7287](https://github.com/HKUDS/nanobot/issues/7287) 各有 1 条评论且均已关闭，显示手机端真实使用问题得到集中处理。
- **Telegram 需求成组出现**：同一贡献者提交了推理展示、提示合并、引用上下文、话题命名及静默进度等 5 项需求。它们更能说明渠道体验存在系统性改进空间，不能据此认定已有广泛社区共识（[#7290](https://github.com/HKUDS/nanobot/issues/7290)、[#7289](https://github.com/HKUDS/nanobot/issues/7289)、[#7294](https://github.com/HKUDS/nanobot/issues/7294)、[#7291](https://github.com/HKUDS/nanobot/issues/7291)、[#7292](https://github.com/HKUDS/nanobot/issues/7292)）。

## 4. Bug 与稳定性

以下按**潜在影响**排序，不代表维护者已确认的严重级别；“未见 fix PR”仅指所给数据。

| 优先级 | 问题与影响 | 状态及修复信号 |
|---|---|---|
| **高：执行防护** | [#7293](https://github.com/HKUDS/nanobot/issues/7293)：报告称 `restrictToWorkspace=false` 时，危险命令规则及 deny/allow 列表不生效，可能造成用户预期与实际防护不一致 | 开放；未见 fix PR，需优先复现并界定影响 |
| **高：会话隔离** | [#7311](https://github.com/HKUDS/nanobot/issues/7311)：清空会话后，自动压缩摘要仍进入下一次系统提示，可能引入旧任务信息 | 开放；未见 fix PR |
| **高：结果交付** | [#7278](https://github.com/HKUDS/nanobot/issues/7278)：向当前聊天发送进度消息后，最终回复可能不再送达 | 开放；未见 fix PR |
| **中：网络策略** | [#7295](https://github.com/HKUDS/nanobot/issues/7295)：共享代理路径忽略 `NO_PROXY`；[#7296](https://github.com/HKUDS/nanobot/issues/7296)：环境代理未同步至 `network.proxy` | 均开放；未见 fix PR，可能导致部署网络行为偏离配置预期 |
| **中：引用上下文** | [#7294](https://github.com/HKUDS/nanobot/issues/7294)：Telegram 的 `quote`、`external_reply` 等上下文未传给 Agent | 开放；未见 fix PR |
| **中：媒体转发回归** | [#7284](https://github.com/HKUDS/nanobot/issues/7284)：模型可识别上传图片，却缺少转发原文件所需引用 | Issue 已关闭；对应 [#7288](https://github.com/HKUDS/nanobot/pull/7288) 已关闭 |
| **中：离线首次请求失败** | 首次分词需访问外部资源，可能使本地模型部署也无法离线启动请求 | 修复 PR [#7297](https://github.com/HKUDS/nanobot/pull/7297) 已关闭 |
| **低至中：移动端交互** | 语言菜单越界、旋转锁失效、提示遮挡 | 对应 [#7299](https://github.com/HKUDS/nanobot/pull/7299)、[#7298](https://github.com/HKUDS/nanobot/pull/7298)、[#7286](https://github.com/HKUDS/nanobot/pull/7286) 均已关闭 |

## 5. 功能请求与路线图信号

### 已有开放 PR：近期候选方向较明确

- **子智能体升级为可提升的后台会话**：[#7306](https://github.com/HKUDS/nanobot/pull/7306) 将子智能体重建为直接运行于 `AgentLoop` 的常规后台 `Session`，净减少约 **7,343 行代码**。这是今日最显著的架构信号，指向更统一的会话模型；但变更规模较大，代码减少并不自动意味着回归风险降低。
- **Apps 配置与展示统一**：[#7300](https://github.com/HKUDS/nanobot/pull/7300) 区分独立插件与 CLI 包装；[#7303](https://github.com/HKUDS/nanobot/pull/7303) 在网关提供统一设置目录；[#7304](https://github.com/HKUDS/nanobot/pull/7304) 让 WebUI 消费该目录。三者形成堆叠依赖链，方向是减少分类错误与前后端状态不一致，合并需关注依赖顺序。

### 仍以需求为主：纳入下一版本的依据较弱

- **Telegram 输出体验**：推理展示、工具提示合并、静默进度，分别见 [#7290](https://github.com/HKUDS/nanobot/issues/7290)、[#7289](https://github.com/HKUDS/nanobot/issues/7289)、[#7292](https://github.com/HKUDS/nanobot/issues/7292)。
- **Telegram 话题管理**：自动生成话题标题，见 [#7291](https://github.com/HKUDS/nanobot/issues/7291)。
- **MCP 凭据管理**：保留配置的 OAuth 退出与 Cloudflare 预设，见 [#7267](https://github.com/HKUDS/nanobot/issues/7267)。Issue 虽已关闭，但缺少实现信息，不能确认进入下一版本。

## 6. 用户反馈摘要

以下提炼自 **Issue 描述**，不代表评论区共识或修复后的满意度。

- **用户需要完整任务闭环，而非仅有模型能力**：图片能够被识别却不能转发、完整答案生成后却未送达，都说明工具与渠道衔接是关键体验瓶颈（[#7284](https://github.com/HKUDS/nanobot/issues/7284)、[#7278](https://github.com/HKUDS/nanobot/issues/7278)）。
- **会话清理应符合“重新开始”的直觉**：社区活动文案场景中，旧摘要残留可能将上一任务的信息带入新任务，削弱用户对上下文控制的信任（[#7311](https://github.com/HKUDS/nanobot/issues/7311)）。
- **手机端已是实际使用入口**：Android 竖屏、PWA 与触摸菜单相关报告说明，界面越界和遮挡已影响日常操作，而非纯视觉偏好（[#7283](https://github.com/HKUDS/nanobot/issues/7283)、[#7285](https://github.com/HKUDS/nanobot/issues/7285)、[#7287](https://github.com/HKUDS/nanobot/issues/7287)）。
- **Telegram 用户希望保留过程可见性，但减少消息噪声**：合并工具提示、静默发送进度与展示推理的需求，应作为一组输出策略协调设计（[#7289](https://github.com/HKUDS/nanobot/issues/7289)、[#7292](https://github.com/HKUDS/nanobot/issues/7292)、[#7290](https://github.com/HKUDS/nanobot/issues/7290)）。

## 7. 待处理积压

**本快照不足以识别长期未响应积压**：列出的 Issue/PR 大多创建于 12 月 13—14 日，不能因零评论就判定维护停滞。建议关注以下待处理队列：

1. **优先完成风险分诊**：执行防护、会话摘要残留及最终答复丢失，分别需要复现、回归测试及明确修复归属（[#7293](https://github.com/HKUDS/nanobot/issues/7293)、[#7311](https://github.com/HKUDS/nanobot/issues/7311)、[#7278](https://github.com/HKUDS/nanobot/issues/7278)）。
2. **统一处理代理语义**：将环境变量导入与 `NO_PROXY` 例外规则联动检查，避免局部修复后仍存在行为分歧（[#7296](https://github.com/HKUDS/nanobot/issues/7296)、[#7295](https://github.com/HKUDS/nanobot/issues/7295)）。
3. **避免堆叠 PR 审阅阻塞**：Apps 三个开放 PR 应按依赖顺序核验与推进（[#7300](https://github.com/HKUDS/nanobot/pull/7300)、[#7303](https://github.com/HKUDS/nanobot/pull/7303)、[#7304](https://github.com/HKUDS/nanobot/pull/7304)）。
4. **核验历史分词问题的闭环**：[#7297](https://github.com/HKUDS/nanobot/pull/7297) 提及历史报告 [#2145](https://github.com/HKUDS/nanobot/issues/2145)、[#3647](https://github.com/HKUDS/nanobot/issues/3647)，但其当前状态未提供，建议确认是否真正解决原始复现条件。

**总体健康度：开发活跃、修复方向具体；下一步重点应从界面打磨延伸到执行安全、上下文隔离和消息交付可靠性，并明确区分“PR 已关闭”与“修复已发布”。**

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-14** · [GitHub 仓库](https://github.com/NousResearch/hermes-agent)

> **统计口径**：基于所提供的过去 24 小时数据：50 条 Issue 更新、50 条 PR 更新及 1 个 Release；其中仅提供了 30 条 Issue、20 条 PR 的详情。PR 评论数为 `undefined`，且未提供评论正文，因此无法完整比较讨论热度或分析评论观点。下文严格区分“已发布”“待合并方案”和“用户报告”。

## 1. 今日速览

- **项目活动密集，但交付情况尚不能由提交量证明**：过去 24 小时有 50 条 Issue、50 条 PR 更新；PR 全部处于待合并状态，统计窗口内没有合并或关闭记录。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls)
- 发布了一个 **v1.0.3 Canary 构建**，但提供的发行说明被截断，无法确认具体修复清单，也不能将今日 PR 视为该版本已包含的变更。[Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261214T070524Z-v1.0.3)
- 可见反馈主要围绕 **Desktop 会话显示、跨端会话恢复、无人值守审批、插件生命周期与任务调度可靠性**，反映使用场景正向多网关、长期运行和自动化编排扩展。[会话恢复问题 #169740](https://github.com/NousResearch/hermes-agent/issues/169740) · [审批阻塞 #169610](https://github.com/NousResearch/hermes-agent/issues/169610)
- **响应信号积极，修复落地仍待观察**：多项当日问题已有对应 PR，但大多数可见 Issue 只有 0–1 条评论，不宜把更新量直接解释为讨论热烈或问题已解决。[修复 PR #169763](https://github.com/NousResearch/hermes-agent/pull/169763)

## 2. 版本发布

### v1.0.3 Canary
- **标签**：`canary.20261214T070524Z-v1.0.3`
- **版本标题**：`Hermes Agent v1.0.3+canary.20261214T070524Z`
- **发布日期**：2026-12-14
- **可确认内容**：发行说明包含 Hermes Desktop 下载区，展示了 macOS Apple Silicon DMG 条目。
- **无法确认内容**：具体新增功能、修复列表、完整平台支持、破坏性变更及迁移步骤；现有正文截断于下载链接，不能据此认定“无破坏性变更”。

**升级建议**：将该版本作为 Canary 验证对象，而非默认稳定升级目标。macOS 用户升级后应核对实际版本号：当日有人报告，应用下载更新并重启后仍停留在旧版本，且 UI 未显示错误；尚不能确认该报告对应的具体构建范围。

[发行页](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261214T070524Z-v1.0.3) · [macOS 更新异常 #169598](https://github.com/NousResearch/hermes-agent/issues/169598)

## 3. 项目进展

### 已完成事项：证据有限

- **没有可报告的已合并/关闭 PR**：所给统计为 0，不能将下述修复描述为已经交付。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls)
- **唯一已关闭 Issue：Desktop 重试后旧消息覆盖新回复**。报告指出真实回复仍存在于会话数据中，但显示被旧消息替换；缺少关闭原因和关联提交，暂不能判断是已修复、重复还是其他原因关闭。[#169603](https://github.com/NousResearch/hermes-agent/issues/169603)

### 主要在途进展

| 方向 | 待合并方案及价值 |
|---|---|
| 跨端会话恢复 | 修复已认证本地操作者恢复消息平台会话后被错误拒绝的问题，减少“提交成功但空回复”的体验。[PR #169763](https://github.com/NousResearch/hermes-agent/pull/169763) |
| Desktop 容错 | 对非字符串消息内容进行防御处理，避免单条异常消息导致整个聊天工作区无法渲染。[PR #169747](https://github.com/NousResearch/hermes-agent/pull/169747) |
| 多智能体可靠性 | 避免向无法接收进程完成通知的子智能体承诺通知，降低任务提前结束风险。[PR #169751](https://github.com/NousResearch/hermes-agent/pull/169751) |
| 成本治理 | 为预算插件提供任务来源关联，使整棵子智能体树能够计入统一限额。[PR #169744](https://github.com/NousResearch/hermes-agent/pull/169744) |
| 插件运维 | 显示磁盘代码与运行中代码不一致的状态，并支持原地重载。[PR #169757](https://github.com/NousResearch/hermes-agent/pull/169757) |

**进展判断**：今天更多是“问题发现与修复方案形成”，而非可验证的合并交付；方向上明显强调个人助手长期运行所需的状态一致性、可恢复性和成本控制。

## 4. 社区热点

**热度说明**：展示的 Issue 最高评论数仅为 **1**，全部展示项均为 **0 👍**；PR 评论数缺失，因此以下属于“相对活跃且具有代表性的话题”，不是强共识排名。

- **长期自动化的重试成本**：Kanban 配额受限后按固定间隔无限重试，提出连续触发限额时使用指数退避。背后诉求是减少无效调度和持续告警，而非单纯缩短等待时间。**1 条评论**。[#169749](https://github.com/NousResearch/hermes-agent/issues/169749)
- **审批机制不可达导致任务失活**：Telegram 审批提示发送失败后仍可能等待完整超时；报告环境设置为 24 小时，活动心跳还会掩盖阻塞。**1 条评论**。[#169610](https://github.com/NousResearch/hermes-agent/issues/169610)
- **Desktop 回复可见性与可信度**：工具调用前已经显示的正文在消息最终确定时消失，用户难以确认输出是否完整。**1 条评论**。[#169624](https://github.com/NousResearch/hermes-agent/issues/169624)
- **跨平台身份统一**：希望将 Profile 头像、显示名同步到 Telegram 和 Matrix，减少分别配置账号的维护成本。**1 条评论，已有待合并实现**。[Issue #169687](https://github.com/NousResearch/hermes-agent/issues/169687) · [PR #169758](https://github.com/NousResearch/hermes-agent/pull/169758)
- **Linux 桌面环境兼容性**：COSMIC 下首次 `computer_use` 调用意外启用 Orca，并在聊天结束后持续朗读，影响整个桌面会话。**1 条评论**。[#169728](https://github.com/NousResearch/hermes-agent/issues/169728)

## 5. Bug 与稳定性

以下按**潜在影响**排序，不替代仓库 P2/P3 标签；安全问题均为报告或 PR 描述，未在本日报中独立验证。“未见修复 PR”仅指提供的数据中未显示。

| 关注级别 | 问题与影响 | 修复状态 |
|---|---|---|
| 高：敏感数据 | Telegram 群组观察消息的 `[name\|id]` 前缀，据报告在启用 `privacy.redact_pii` 后仍向 LLM 传递原始用户 ID。[#169729](https://github.com/NousResearch/hermes-agent/issues/169729) | 未见对应 PR |
| 高：敏感数据 | 终端输出的整行密钥赋值，在部分非环境变量导出命令下可能未被遮蔽。[历史 Issue #163227](https://github.com/NousResearch/hermes-agent/issues/163227) | 待合并 [PR #169755](https://github.com/NousResearch/hermes-agent/pull/169755) |
| 高：依赖安全待核验 | 有报告质疑 `cryptography==50.0.2` 所捆绑 OpenSSL 的安全补丁覆盖情况，需核对实际版本、CVE 与可利用条件。[#169754](https://github.com/NousResearch/hermes-agent/issues/169754) | 未见对应 PR |
| 高：任务长时间阻塞 | 审批消息发送失败仍保持审批门，可能等待完整超时且绕过看门狗识别。[#169610](https://github.com/NousResearch/hermes-agent/issues/169610) | 未见对应 PR |
| 高：无人值守失效 | Peer 投递到无桌面连接的 Bot Chat 后被当作有人值守，审批等待忽略无人值守模式。[#169683](https://github.com/NousResearch/hermes-agent/issues/169683) | 未见对应 PR |
| 高：界面不可用 | 非字符串消息可导致整个 Desktop 聊天工作区渲染失败。 | 待合并 [PR #169747](https://github.com/NousResearch/hermes-agent/pull/169747) |
| 中高：授权判定错误 | 已认证本地操作者恢复 Telegram 等历史会话后，输入被错误判为未授权并静默丢弃。[#169740](https://github.com/NousResearch/hermes-agent/issues/169740) | 待合并 [PR #169763](https://github.com/NousResearch/hermes-agent/pull/169763) |
| 中高：调度恢复 | 容器重建导致 hostname 改变后，旧实例占用的 Kanban `running` 卡片无法被回收。[#169750](https://github.com/NousResearch/hermes-agent/issues/169750) | 报告者有本地补丁；未见上游 PR |
| 中高：运行时一致性 | 依赖 generation 切换与并发 import 存在竞态，可能残留旧版模块。[#169681](https://github.com/NousResearch/hermes-agent/issues/169681) | 未见对应 PR |
| 中：显示与升级 | 工具调用前正文消失；macOS 更新静默失败。[#169624](https://github.com/NousResearch/hermes-agent/issues/169624) · [#169598](https://github.com/NousResearch/hermes-agent/issues/169598) | 均未见对应 PR |
| 中低：状态显示 | API 创建的会话恢复后显示“0 tools · 0 skills”，但实际工具仍可用。[#169762](https://github.com/NousResearch/hermes-agent/issues/169762) | 待合并 [PR #169764](https://github.com/NousResearch/hermes-agent/pull/169764) |

此外，`DOCKER_HOST` 审批规则会误匹配 `echo/printf` 中的文本，属于安全控制误报而非已证实的绕过；已有待合并修复。[Issue #169684](https://github.com/NousResearch/hermes-agent/issues/169684) · [PR #169756](https://github.com/NousResearch/hermes-agent/pull/169756)

## 6. 功能请求与路线图信号

### 已有实现候选，较接近后续交付
*“已有 PR”代表实现路径更清晰，不代表维护者承诺纳入下一版。*

- **Profile 身份同步**：Telegram/Matrix 显示名与头像同步；方案默认关闭、显式启用，并包含分 Profile 状态隔离。[Issue #169687](https://github.com/NousResearch/hermes-agent/issues/169687) · [PR #169758](https://github.com/NousResearch/hermes-agent/pull/169758)
- **插件侧栏告警点与数量徽标**：让插件页面像内置 Inbox、Routines 一样提示待处理事项。[Issue #169752](https://github.com/NousResearch/hermes-agent/issues/169752) · [PR #169753](https://github.com/NousResearch/hermes-agent/pull/169753)
- **多智能体统一预算**：预算从单会话走向整个任务树，是控制委派任务成本的重要基础能力。[PR #169744](https://github.com/NousResearch/hermes-agent/pull/169744)
- **更可控的个人助理简报**：限定信息源与条目数、支持预演，并补充经过授权的邮件发送者关系背景；体现从自由生成向可审阅工作流演进。[PR #169739](https://github.com/NousResearch/hermes-agent/pull/169739) · [PR #169761](https://github.com/NousResearch/hermes-agent/pull/169761)

### 仍处于需求阶段
- **外部取消运行中会话**：希望通过 CLI 按 session ID 终止任务，补足会话繁忙、无法附着时的运维入口。[#169745](https://github.com/NousResearch/hermes-agent/issues/169745)
- **客户端至远程 Machine 的应用层 E2EE**：诉求是让 TLS 终止代理无法读取个人会话内容，涉及更系统性的协议与密钥管理设计。[#169724](https://github.com/NousResearch/hermes-agent/issues/169724)
- **受限 Profile 的受控 Kanban 入口**：允许用户明确授权后的任务进入看板，同时不授予 Profile 普遍创建权限。[#169721](https://github.com/NousResearch/hermes-agent/issues/169721)
- **自定义链接协议白名单**：例如允许打开 `obsidian://`，增强个人知识库工作流集成。[#169664](https://github.com/NousResearch/hermes-agent/issues/169664)

## 7. 用户反馈摘要

**资料限制**：未提供评论正文，以下来自 Issue 描述，不代表对评论内容的归纳。

- **“成功提示”与实际状态不一致正在削弱信任**：macOS 显示重启安装却仍为旧版本；Windows 插件移除报告成功，但语音按钮和渲染文件仍残留。[#169598](https://github.com/NousResearch/hermes-agent/issues/169598) · [#169732](https://github.com/NousResearch/hermes-agent/issues/169732)
- **高级用户已在运行多网关、容器及无人值守任务**：现有痛点集中在重复打开会话、容器重建后的任务归属、审批无人响应，而不只是聊天质量。[#169579](https://github.com/NousResearch/hermes-agent/issues/169579) · [#169750](https://github.com/NousResearch/hermes-agent/issues/169750) · [#169683](https://github.com/NousResearch/hermes-agent/issues/169683)
- **桌面“打扰感”影响使用意愿**：一名用户因宠物动画循环过快而关闭该功能；Windows 定时任务频繁闪出控制台窗口，报告环境约 850 次/日。[#169765](https://github.com/NousResearch/hermes-agent/issues/169765) · [#169584](https://github.com/NousResearch/hermes-agent/issues/169584)
- **缺少可量化的正向满意度证据**：提供的数据主要是问题和需求，不能据此推断整体用户不满意，也无法估算受影响用户比例。[Issue 列表](https://github.com/NousResearch/hermes-agent/issues)

## 8. 待处理积压

**无法确认“长期未响应”的条目**：展示的 Issue/PR 均创建于当日，缺少完整历史列表、首次维护者响应时间与关闭原因。50 条待合并 PR 是当前窗口的在途工作，不能直接等同于长期积压。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls)

建议维护者优先关注：

1. **尚未见修复方案的高影响问题**：审批投递失败、无人值守审批、PII 脱敏遗漏，优先完成复现、影响范围确认及临时缓解说明。[#169610](https://github.com/NousResearch/hermes-agent/issues/169610) · [#169683](https://github.com/NousResearch/hermes-agent/issues/169683) · [#169729](https://github.com/NousResearch/hermes-agent/issues/169729)
2. **已有 PR 的安全与容错修复**：重点审查脱敏覆盖、操作者身份边界和异常消息兼容性，避免修复引入新的权限或数据行为变化。[#169755](https://github.com/NousResearch/hermes-agent/pull/169755) · [#169763](https://github.com/NousResearch/hermes-agent/pull/169763) · [#169747](https://github.com/NousResearch/hermes-agent/pull/169747)
3. **自动安全扫描告警变化**：CodeQL 机器人报告 alert-count drift，需要查看运行详情；仅凭该 Issue 不能认定出现了新的可利用漏洞。[#169707](https://github.com/NousResearch/hermes-agent/issues/169707)
4. **补齐关闭与发布证据链**：为已关闭的消息覆盖问题补充原因或修复版本，并让 Canary 说明明确包含哪些修复，方便用户验证。[#169603](https://github.com/NousResearch/hermes-agent/issues/169603) · [Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261214T070524Z-v1.0.3)

**健康度结论**：项目展现出密集的贡献活动和较快的方案响应，但本窗口尚无 PR 合并记录，运行可靠性与安全边界也有多项待验证反馈。下一阶段最值得观察的指标是：**关键修复的合并与发布闭环、审批阻塞的恢复能力，以及跨端会话状态的一致性**。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-14**  
项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)

## 1. 今日速览

过去 24 小时的数据概览记录了 **4 条新开或活跃 Issue、0 条关闭 Issue、0 条 PR 更新、0 个新版本**，活动主要集中在安全与配置可靠性问题报告。今日新建的 3 条 Issue 均由同一报告者提交，涉及工具调用拦截、PTY 命令执行及定时任务授权边界，显示社区正在集中审视智能体的执行权限控制。当前未见对应修复 PR、维护者回复或问题关闭记录，因而只能确认风险反馈增加，不能认定问题已被验证或解决。整体呈现“**问题报告集中、修复进展尚不可见**”的状态，不宜仅凭单日数据判断长期维护健康度。

> **统计口径提示：**[#3492](https://github.com/sipeed/picoclaw/issues/3492) 的创建与更新时间均为 12 月 13 日，与概览中的“过去 24 小时更新”存在口径差异；下文将其作为随附问题线索，不计为明确的今日新增。

## 2. 项目进展

- **今日无可确认的合并或关闭 PR。**提供的数据中 PR 更新为 0，未见功能交付或修复落地证据。项目今日可观察到的进展主要是风险识别与问题建档，而非代码层面的交付。  
  链接：[Pull Requests](https://github.com/sipeed/picoclaw/pulls)
- **安全反馈形成了相互关联的问题簇。**[#3495](https://github.com/sipeed/picoclaw/issues/3495)、[#3494](https://github.com/sipeed/picoclaw/issues/3494)、[#3493](https://github.com/sipeed/picoclaw/issues/3493) 均指向提交 `bbf6893ca7afad27f1d00a0f5a45982a549c6ed6`，分别覆盖拦截失败处理、交互式命令入口和任务调度授权，便于维护者集中核查，但尚无已完成整改的证据。

## 3. 社区热点

所列 **4 条 Issue 均为 0 评论、0 👍**，没有足够数据评选“讨论最热”或“反应最多”的条目。以下按风险关联度列出关注主题，而非热度排名：

| 主题 | 相关 Issue | 背后的诉求 |
|---|---|---|
| 安全拦截是否真正阻断执行 | [#3495](https://github.com/sipeed/picoclaw/issues/3495)、[#3492](https://github.com/sipeed/picoclaw/issues/3492) | 用户希望 hook 超时、错误或重载期间仍维持既定安全边界 |
| 多入口权限检查是否一致 | [#3494](https://github.com/sipeed/picoclaw/issues/3494) | 对 `run` 的限制应同样覆盖 PTY 后续输入及远程会话访问 |
| 模型能否自行“确认”高风险操作 | [#3493](https://github.com/sipeed/picoclaw/issues/3493) | 授权应来自可信策略或用户，而非 LLM 自行提供的参数 |

## 4. Bug 与稳定性

以下按**潜在影响与建议核查优先级**排序，不代表官方严重性评级。所有内容均来自报告者描述，尚未见维护者确认；所给数据中均**未见关联 fix PR**。

### ① 高优先级：PTY 输入可能绕过命令限制
**[#3494 — ExecTool PTY write/send-keys Bypass & Unscoped globalSessionManager](https://github.com/sipeed/picoclaw/issues/3494)**

- **报告内容：**`allowRemote` 与 `guardCommand` 据称仅在 `action="run"` 时检查，`write` / `send-keys` 可向后台 PTY 注入命令；同时指出全局会话管理器缺乏作用域隔离。
- **潜在影响：**若成立，可能绕过命令过滤与远程访问限制；会话隔离的实际影响范围仍需核查。
- **修复状态：**OPEN，未见 fix PR。

### ② 高优先级：BeforeTool 在失败时放行
**[#3495 — Fail-Open HookManager.BeforeTool](https://github.com/sipeed/picoclaw/issues/3495)**

- **报告内容：**hook 崩溃、错误或 5 秒超时后，相关逻辑据称忽略 `!ok`，继续返回 `HookActionContinue`。
- **潜在影响：**依赖 `BeforeTool` 执行策略拦截的部署，可能在异常情况下继续执行工具调用。
- **修复状态：**OPEN，未见 fix PR。与 [#3492](https://github.com/sipeed/picoclaw/issues/3492) 的超时放行描述存在重叠，建议关联核查。

### ③ 高优先级：模型参数可能覆盖授权配置，定时任务缺少 hook
**[#3493 — Model-Controlled command_confirm + Hookless CronTool.ExecuteJob](https://github.com/sipeed/picoclaw/issues/3493)**

- **报告内容：**LLM 提供的 `command_confirm: true` 据称可覆盖 `allow_command = false`；同时指出 `CronTool.ExecuteJob` 缺少 hook 检查，并提及硬件工具存在类似 `confirm: true` 模式。
- **潜在影响：**若确认字段被当作可信授权，可能削弱配置限制；定时执行路径也可能与即时调用采用不同的安全边界。
- **修复状态：**OPEN，未见 fix PR。

### ④ 需优先分诊：v0.3.1 多项设置未按预期生效
**[#3492 — Six settings that do not hold in v0.3.1](https://github.com/sipeed/picoclaw/issues/3492)**

- **已知线索：**上下文文件可经链接读取工作区外内容、`web_fetch` 私有主机过滤不覆盖 exec、hook 超时放行，以及配置热重载时出现无 hook 的执行轮次。
- **潜在影响：**涉及工作区隔离、网络访问策略及配置重载一致性；其中部分条目可能应提升至高优先级。
- **信息限制：**摘要被截断，无法完整还原标题所称的六项问题；也不能仅据此将后续 3 条报告全部归于 v0.3.1。
- **修复状态：**OPEN，未见 fix PR。

## 5. 功能请求与路线图信号

今日没有明确的新功能请求，也没有 PR 可支持“下一版本将纳入”的判断。现有反馈释放的是**安全加固需求**：

- **统一执行入口的权限检查：**覆盖普通命令、PTY 输入及定时任务。关联：[#3494](https://github.com/sipeed/picoclaw/issues/3494)、[#3493](https://github.com/sipeed/picoclaw/issues/3493)。
- **明确异常情况下的安全策略：**包括 hook 超时、报错及热重载期间的行为。关联：[#3495](https://github.com/sipeed/picoclaw/issues/3495)、[#3492](https://github.com/sipeed/picoclaw/issues/3492)。
- **区分模型意图与可信授权：**避免由模型生成的确认字段替代真实授权。关联：[#3493](https://github.com/sipeed/picoclaw/issues/3493)。

以上属于从问题中归纳的改进方向，**不是维护者已承诺的路线图**。

## 6. 用户反馈摘要

当前没有 Issue 评论可供提炼真实对话、满意度或维护者回应，只能归纳报告正文反映的痛点：

- **“配置关闭”不应仍能执行：**报告者关注禁用设置和确认机制是否真正具有约束力。关联：[#3493](https://github.com/sipeed/picoclaw/issues/3493)、[#3492](https://github.com/sipeed/picoclaw/issues/3492)。
- **安全策略应跨执行路径保持一致：**交互式终端和定时任务不应成为绕过即时调用检查的替代入口。关联：[#3494](https://github.com/sipeed/picoclaw/issues/3494)、[#3493](https://github.com/sipeed/picoclaw/issues/3493)。
- **异常不能静默降低保护：**超时、崩溃及热重载是当前可靠性担忧的共同触发条件。关联：[#3495](https://github.com/sipeed/picoclaw/issues/3495)、[#3492](https://github.com/sipeed/picoclaw/issues/3492)。

## 7. 待处理积压

本批数据仅覆盖 12 月 13—14 日的问题，**无法识别长期未响应的重要积压**；0 评论也不足以证明维护者长期忽视。

建议优先关注以下待分诊事项：

1. **确认三条新安全报告的复现条件、受影响版本与实际权限边界。**关联：[#3495](https://github.com/sipeed/picoclaw/issues/3495)、[#3494](https://github.com/sipeed/picoclaw/issues/3494)、[#3493](https://github.com/sipeed/picoclaw/issues/3493)。
2. **拆分或关联综合报告，避免重复修复和遗漏。**尤其应核对 hook 超时问题，并补全被截断的设置失效清单。关联：[#3492](https://github.com/sipeed/picoclaw/issues/3492)。
3. **建立“问题—修复 PR—回归测试”追踪链。**当前尚无可见闭环，后续项目健康度应重点观察确认速度、修复交付和测试覆盖，而不只是 Issue 数量。关联：[Issues](https://github.com/sipeed/picoclaw/issues)、[Pull Requests](https://github.com/sipeed/picoclaw/pulls)。

**今日结论：安全反馈密集，但风险确认与修复闭环尚不可见；优先验证执行权限边界，比扩展新功能更为紧迫。**

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-14｜统计范围：所提供的过去 24 小时 GitHub 数据**

> **数据说明：**项目标识为 `qwibitai/nanoclaw`，但本批 Issue/PR 指向 `nanocoai/nanoclaw`，下文链接按条目提供的仓库路径生成。PR 评论数均为 `undefined`，不能视为零；另有 PR #4674 的创建、更新时间均为 12 月 13 日，虽被纳入本批数据，但不计作已确认的今日新增活动。

## 1. 今日速览

今日共收录 **1 条 Issue、6 条 PR 更新**，其中 5 条 PR 待合并、1 条已关闭，没有新版本发布。活动主要围绕依赖更新、容器及 Agent 镜像维护，以及消息渠道兼容性，整体呈现**维护型活跃、功能交付证据有限**的状态。6 条 PR 中有 4 条来自自动化机器人，人工提交聚焦 WhatsApp 重连与 OneCLI 升级。当前最值得跟进的是 [Signal 客户端版本滞后问题 #4679](https://github.com/nanocoai/nanoclaw/issues/4679)，以及已关闭但无法确认是否合并的 [WhatsApp 重连修复 #4680](https://github.com/nanocoai/nanoclaw/pull/4680)。

## 2. 项目进展

### 已关闭：WhatsApp 重连修复
**[PR #4680 — Fix whatsapp relink](https://github.com/nanocoai/nanoclaw/pull/4680)**  
作者：`nir-mo`｜状态：**CLOSED**

- 标题表明该 PR 尝试修复 WhatsApp 重新关联流程。
- 提供的摘要主要为 PR 模板，缺少故障成因、改动范围和验证结果。
- **关闭不等于合并**：当前数据无法确认修复是否进入主分支，也不能据此宣称问题已解决。

**进展判断：**今日有一项修复提案结束处理，但没有可确认的已合并交付；其余更新仍停留在候选变更阶段。

### 待合并的主要维护工作

| PR | 变更内容 | 预期价值与当前限制 |
|---|---|---|
| [#4675 Agent 镜像刷新](https://github.com/nanocoai/nanoclaw/pull/4675) | 将 `v2026.11.0` 对应的加固镜像更新为 `v2026.11.0-20261213T1450`，替换镜像摘要 | 推进运行环境维护；未提供具体漏洞修复清单 |
| [#4676 Node 容器升级](https://github.com/nanocoai/nanoclaw/pull/4676) | `/container` 中 Node 从 `22.23.5-slim` 升至 `22.24.0-slim` | 更新运行时基线；兼容性与测试结果未提供 |
| [#4677 GitHub Actions 更新](https://github.com/nanocoai/nanoclaw/pull/4677) | 更新 `setup-node`、`setup-go`、`create-github-app-token` | 维护 CI 工具链 |
| [#4678 开发依赖更新](https://github.com/nanocoai/nanoclaw/pull/4678) | 批量更新 6 项开发依赖，包括 `@types/node`、`globals` | 维护开发工具链，不代表新增用户功能 |

## 3. 社区热点

**本批数据不足以判断“讨论最热”或“反应最多”的话题。**唯一 Issue 评论数为 0，全部条目的 👍 均为 0，而 PR 评论数缺失。以下是按潜在影响筛选的关注点，并非热度排名：

- **消息渠道持续可用性：**[Issue #4679](https://github.com/nanocoai/nanoclaw/issues/4679) 提醒 Linux 安装脚本仍固定使用 signal-cli `0.14.9`，上游已发布 `0.14.11`。核心诉求是避免外部协议与客户端更新造成渠道失效。
- **WhatsApp 重新关联体验：**[PR #4680](https://github.com/nanocoai/nanoclaw/pull/4680) 指向账号重新连接流程的可靠性，但缺少用户讨论与复现细节。
- **已有集成的升级能力：**[PR #4674](https://github.com/nanocoai/nanoclaw/pull/4674) 拟将 `/add-onecli` 从 OneCLI gateway `1.45` 升至 `3.3.1`，并为现有安装提供升级路径，体现对存量用户迁移的关注。

## 4. Bug 与稳定性

以下按**潜在用户影响**排序，不代表已确认的正式严重级别。

| 优先级 | 问题与风险 | 修复状态 |
|---|---|---|
| **优先核查：渠道兼容性风险** | [#4679 signal-cli Linux 版本固定值滞后](https://github.com/nanocoai/nanoclaw/issues/4679)：上游提醒，发布超过三个月的版本可能停止工作。当前数据未证明 `0.14.9` 已达到该期限或已造成故障 | Issue 开放；本批数据未见对应 fix PR |
| **待确认：WhatsApp 重连异常** | [#4680](https://github.com/nanocoai/nanoclaw/pull/4680)：标题指向重新关联问题，影响范围与复现条件未知 | 已有修复提案，但 PR 已关闭，是否合并未知 |
| **细节不足：OneCLI 既有缺陷** | [#4674](https://github.com/nanocoai/nanoclaw/pull/4674)：标题包含 bug fixes，摘要未列出具体缺陷，无法评估严重性 | 升级 PR 开放，尚未交付 |

**未见明确的崩溃、数据丢失或安全漏洞报告。**这仅说明本批数据未覆盖此类问题，不代表项目不存在相关风险。

## 5. 功能请求与路线图信号

今日没有明确的、由用户提出的新功能 Issue。当前可见信号更偏向**集成升级与基础设施维护**：

- **OneCLI 升级是较明确的功能演进候选。**[PR #4674](https://github.com/nanocoai/nanoclaw/pull/4674) 将网关版本从 `1.45` 推进至 `3.3.1`，包含现有安装升级路径，并强调不做额外重构。若通过评审，可能成为后续版本的集成更新；但其最后更新时间为 12 月 13 日，不能算作已确认的今日进展。
- **近期变更候选集中于运行基线。**[Agent 镜像 #4675](https://github.com/nanocoai/nanoclaw/pull/4675) 与 [Node 容器 #4676](https://github.com/nanocoai/nanoclaw/pull/4676) 均已提出，但尚无合并或发布日期信息，不能视作既定路线图承诺。

## 6. 用户反馈摘要

**无法从本批数据提炼真实用户评论反馈。**唯一 Issue 由机器人创建且评论为 0，PR 评论正文未提供，因此没有可引用的满意度评价、负面反馈或具体使用案例。

从变更主题只能识别以下**维护需求，而非用户原话**：

- 消息渠道需要持续适配上游客户端更新：[Signal #4679](https://github.com/nanocoai/nanoclaw/issues/4679)。
- 账号重新关联流程需要可靠运行：[WhatsApp #4680](https://github.com/nanocoai/nanoclaw/pull/4680)。
- 集成升级应兼顾现有安装，而不仅是新部署：[OneCLI #4674](https://github.com/nanocoai/nanoclaw/pull/4674)。

## 7. 待处理积压与维护建议

本批记录均较新，**没有证据识别长期未响应的积压**。以下应视为近期跟进清单，而非历史积压：

1. **处理 Signal 版本固定值更新。**核查安装脚本升级、下载校验及 Linux 安装验证，降低渠道兼容性风险。[Issue #4679](https://github.com/nanocoai/nanoclaw/issues/4679)
2. **澄清 WhatsApp 修复关闭原因。**确认是否合并、被替代或需要重提，避免关闭状态被误读为修复完成。[PR #4680](https://github.com/nanocoai/nanoclaw/pull/4680)
3. **审核 OneCLI 存量迁移路径。**重点验证跨版本升级行为和回退方案。[PR #4674](https://github.com/nanocoai/nanoclaw/pull/4674)
4. **审查运行环境更新的验证结果。**Agent 镜像与 Node 基础镜像均待合并，建议关注构建、启动及渠道集成测试。[PR #4675](https://github.com/nanocoai/nanoclaw/pull/4675) · [PR #4676](https://github.com/nanocoai/nanoclaw/pull/4676)

**健康度结论：**自动化维护信号较强，依赖与镜像刷新持续推进；但合并、测试和讨论数据不足，尚无法评价实际交付效率。短期重点应是将消息渠道兼容性风险转化为可验证的修复，并明确已关闭修复 PR 的最终去向。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报
**日期：2026-12-14**  
**项目：[nullclaw/nullclaw](https://github.com/nullclaw/nullclaw)**

> 本报仅依据所提供的 GitHub 数据。安全问题均为报告者提出的风险，尚不能据此认定为已确认漏洞；摘要截断也限制了影响范围判断。另，#1098 的创建与更新时间均为 12 月 13 日，与“过去24小时更新”口径存在差异，本报将其列为窗口内关注项，不计作今日新报。

## 1. 今日速览

今日数据包含 **4 条开放 Issue、1 条待合并 PR**，没有 Issue 关闭、PR 合并或新版本发布记录。活动主要集中在安全边界反馈：4 条 Issue 均涉及工具策略、工作区隔离、沙箱或访问控制，而唯一 PR 是 Alpine 基础镜像升级。整体呈现“**反馈侧活跃、交付侧暂无可见推进**”的状态，且 Issue 评论均为 0，尚未看到维护者公开确认或处置记录。值得优先关注的是，多位报告者反映仓库的私密漏洞报告渠道不可用，可能影响后续安全问题的协调披露与响应效率。  
相关：[安全报告 #1102](https://github.com/nullclaw/nullclaw/issues/1102) · [综合安全问题 #1098](https://github.com/nullclaw/nullclaw/issues/1098) · [依赖升级 PR #1099](https://github.com/nullclaw/nullclaw/pull/1099)

## 2. 项目进展

### 暂无可确认的合并交付
所给数据中，今日重要 PR **合并/关闭数量为 0**，因此无法确认有新功能或安全修复已进入主分支。当前更明确的进展是安全问题被集中提出，而不是修复已经完成。  
相关：[Issue #1100](https://github.com/nullclaw/nullclaw/issues/1100) · [#1101](https://github.com/nullclaw/nullclaw/issues/1101) · [#1102](https://github.com/nullclaw/nullclaw/issues/1102)

### 待合并：Alpine 3.24 → 3.25
Dependabot 提交了 Docker 镜像依赖升级，属于基础环境维护。若合并，可推进容器构建环境更新；但当前没有测试结果或合并记录，不能认定兼容性已经验证，也没有证据表明该 PR 修复了今日报告的安全问题。  
相关：[PR #1099](https://github.com/nullclaw/nullclaw/pull/1099)

## 3. 社区热点

**今日没有形成可按互动量区分的热点。** 4 条 Issue 的评论数与点赞数均为 0；PR #1099 的评论数未提供，不能视为 0。以下按议题集中度而非讨论热度列出重点：

| 重点议题 | 数据表现 | 背后诉求 |
|---|---|---|
| 工具调用与策略边界 | 同一报告者提交 3 条安全 Issue，均无评论、无点赞 | 希望工具名处理、调度执行与命令解析使用一致且不可绕过的约束。[#1100](https://github.com/nullclaw/nullclaw/issues/1100)、[#1101](https://github.com/nullclaw/nullclaw/issues/1101)、[#1102](https://github.com/nullclaw/nullclaw/issues/1102) |
| 工作区、沙箱及 IRC 授权 | 一条 Issue 汇集多个隔离与访问控制问题 | 用户期待限制配置真正生效，尤其不希望沙箱不可用时静默失去隔离。[#1098](https://github.com/nullclaw/nullclaw/issues/1098) |
| 私密漏洞报告渠道 | 多条报告反映 PVR 未启用；#1100—#1102 称提交返回 HTTP 403，且未找到安全邮箱 | 需要与 `SECURITY.md` 一致、实际可用的安全披露入口。[#1102](https://github.com/nullclaw/nullclaw/issues/1102)、[#1098](https://github.com/nullclaw/nullclaw/issues/1098) |

## 4. Bug 与稳定性

以下是**建议排查优先级，而非已确认的漏洞评级**。当前数据未提供崩溃、性能回归或已完成修复的记录。

| 优先级 | 报告内容与潜在影响 | 状态 / Fix PR |
|---|---|---|
| **高：优先核实** | **ScheduleTool / CronScheduler 策略约束与沙箱缺失**：标题指向调度执行路径的安全约束问题；若成立，可能影响自动化任务的执行边界。摘要不足以确认触发条件与范围。 | OPEN；未见关联修复 PR。[#1102](https://github.com/nullclaw/nullclaw/issues/1102) |
| **高：优先核实** | **工作区越界读取、沙箱后端不可用时无隔离、IRC 空 `allow_from` 被视为全部允许**：报告涉及数据访问、执行隔离和消息来源授权。摘要明确提及 `workspace_only: true` 下，启动文件通过链接访问工作区外文件的问题。 | OPEN；未见关联修复 PR。[#1098](https://github.com/nullclaw/nullclaw/issues/1098) |
| **待定：安全边界类** | **工具名非对称 Trim 绕过**：标题暗示工具名称在不同处理阶段的规范化不一致，可能影响策略匹配；需完整报告与维护者复现确认。 | OPEN；未见关联修复 PR。[#1101](https://github.com/nullclaw/nullclaw/issues/1101) |
| **待定：安全边界类** | **输入重定向 Basename 欺骗**：标题指向输入重定向与 basename 判断相关的校验问题；当前摘要无法确定影响范围。 | OPEN；未见关联修复 PR。[#1100](https://github.com/nullclaw/nullclaw/issues/1100) |

**稳定性判断：** 这些报告集中触及智能体的信任边界，潜在重要性高于一般界面或体验缺陷；但缺少维护者确认、完整复现信息与修复记录，不宜直接推断整个项目已存在可利用漏洞。

## 5. 功能请求与路线图信号

今日**没有明确的新功能请求**，可见信号主要来自安全修复与维护需求：

- **统一工具策略校验与隔离行为**：工具名处理、调度执行和沙箱问题共同指向安全边界一致性，可能成为近期修复重点，但尚无实现 PR 或维护者排期支持这一判断。[#1101](https://github.com/nullclaw/nullclaw/issues/1101) · [#1102](https://github.com/nullclaw/nullclaw/issues/1102)
- **明确安全默认值与失败行为**：沙箱后端不可用、IRC 空允许列表等报告提示，需要明确配置语义及是否“默认拒绝”。这是从问题中归纳出的改进方向，并非已承诺路线图。[#1098](https://github.com/nullclaw/nullclaw/issues/1098)
- **更新容器基础镜像**：Alpine 3.25 是当前唯一已有 PR 支撑的变更，因此比上述修复更接近可交付状态，但是否进入下一版本仍未知。[PR #1099](https://github.com/nullclaw/nullclaw/pull/1099)

## 6. 用户反馈摘要

**所给 Issue 均无评论，无法从评论中提炼满意度或维护者回应。** 以下仅归纳 Issue 正文与标题反映的痛点：

- **“配置了限制，就应持续生效”**：用户关注工作区约束是否覆盖启动文件读取，以及沙箱不可用时是否仍能保持安全边界。涉及使用启动上下文文件、启用工作区限制和沙箱执行的场景。[#1098](https://github.com/nullclaw/nullclaw/issues/1098)
- **自动化与消息接入需要可靠授权**：调度工具和 IRC 访问控制报告表明，后台任务与外部消息入口的权限语义是关注重点。[#1102](https://github.com/nullclaw/nullclaw/issues/1102) · [#1098](https://github.com/nullclaw/nullclaw/issues/1098)
- **安全报告流程存在阻碍**：报告者称按文档尝试私密披露未能成功，最终公开提交。这是当前最明确的流程性负面反馈；没有可见的正向满意度反馈。[#1100](https://github.com/nullclaw/nullclaw/issues/1100) · [#1102](https://github.com/nullclaw/nullclaw/issues/1102)

## 7. 待处理积压

当前数据只覆盖近期条目，**不足以识别长期未响应的积压，也不能将当日零评论视为维护者响应迟缓**。建议维护者优先关注：

| 待办 | 关注理由 | 链接 |
|---|---|---|
| 确认安全报告接收与分级 | 对涉及执行隔离、工作区边界及授权的问题给出确认状态，并明确是否需要补充复现信息。 | [#1098](https://github.com/nullclaw/nullclaw/issues/1098)、[#1102](https://github.com/nullclaw/nullclaw/issues/1102) |
| 检查相邻安全边界是否存在共性缺陷 | 工具名规范化、命令解析与调度策略可分别验证，并检查是否需要共同的回归测试；目前不能认定它们同源。 | [#1100](https://github.com/nullclaw/nullclaw/issues/1100)、[#1101](https://github.com/nullclaw/nullclaw/issues/1101)、[#1102](https://github.com/nullclaw/nullclaw/issues/1102) |
| 核实并修复披露入口 | 确保 PVR 或替代安全联系方式实际可用，并同步文档。 | [#1102](https://github.com/nullclaw/nullclaw/issues/1102) |
| 审查镜像依赖升级 | 验证构建与运行兼容性，再决定合并；无需将其与安全 Issue 修复混为一谈。 | [PR #1099](https://github.com/nullclaw/nullclaw/pull/1099) |

**总体健康度结论：** 今日可见活动以安全反馈为主，尚未出现对应的确认—修复—发布闭环。短期最有价值的健康度信号，将是维护者对报告的分级回应、修复 PR 的出现，以及私密披露渠道恢复可用。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报
**日期：2026-12-14**  
**项目：**[nearai/ironclaw](https://github.com/nearai/ironclaw)  
**统计范围：**所提供的过去 24 小时 GitHub 更新数据。

## 1. 今日速览

今日新增或活跃 Issue **3 条**，均为同一贡献者提交的安全相关报告；PR 更新和新版本发布均为 **0**。三条报告集中在 Shell 解析、自动批准优先级与内置能力审批豁免，核心诉求是确保智能体执行操作时的授权边界可靠。所有报告目前均处于 **OPEN** 状态，评论和点赞均为 **0**，现有数据尚未显示维护者公开确认或修复跟进。整体来看，今日活跃度主要来自安全问题发现，而非功能交付；这些报告值得优先分诊，但不能据此认定漏洞已被证实。  
相关报告：[审批策略优先级 #8180](https://github.com/nearai/ironclaw/issues/8180) · [内置能力审批豁免 #8179](https://github.com/nearai/ironclaw/issues/8179) · [Shell 解析差异 #8181](https://github.com/nearai/ironclaw/issues/8181)

## 2. 项目进展

今日没有 PR 更新，也没有可确认的合并、关闭或版本交付，**无法从本批数据确认新增功能或修复落地**。

今日的主要增量是三项安全风险被记录，且均指向同一提交 [`b0b999d`](https://github.com/nearai/ironclaw/commit/b0b999d96781516ee05e6ba961d6f3ead900da96)，为后续复现和定位提供了共同基线。这属于风险识别进展，尚不代表问题已修复。  
相关报告：[#8181](https://github.com/nearai/ironclaw/issues/8181) · [#8180](https://github.com/nearai/ironclaw/issues/8180) · [#8179](https://github.com/nearai/ironclaw/issues/8179)

## 3. 社区热点

三条 Issue 均为 **0 评论、0 点赞**，没有可按互动量区分的热门话题。今日议题集中在以下三类授权边界问题：

| 议题 | 报告关注点 | 背后的诉求 |
|---|---|---|
| [#8180：默认全局自动批准覆盖审批策略](https://github.com/nearai/ironclaw/issues/8180) | 报告称，默认开启的 `global_auto_approve` 在 `ApprovalPolicy` 和 `OrgPolicyConstraints` 之前求值 | 用户级便利设置不应削弱显式审批规则或组织约束 |
| [#8179：onboard 能力豁免审批门禁](https://github.com/nearai/ironclaw/issues/8179) | 报告称，声明为 `PermissionMode::Ask`、涉及文件系统和网络写入的能力，依赖模型可控的 `confirmed=true` | 真实用户授权应与模型生成的参数明确区分 |
| [#8181：Shell 单引号中的反斜杠解析不一致](https://github.com/nearai/ironclaw/issues/8181) | 报告称，内部解析把单引号内的反斜杠当作转义符，与 POSIX `sh` 语义不一致 | 安全检查与实际执行必须采用一致的命令解释方式 |

**观察：**这些议题共同指向“审批机制是否能在执行前形成可靠约束”，但目前仍是单一报告者提供的风险信号，尚未形成社区讨论共识。

## 4. Bug 与稳定性

以下按**潜在影响与建议分诊优先级**排列，并非经验证的漏洞严重性评级。所提供摘要不足以确认可利用性、完整影响范围或实际损害。

| 优先级 | 问题 | 潜在风险与待核实点 | 状态 / Fix PR |
|---|---|---|---|
| **高：优先核实** | [#8180：`global_auto_approve` 优先于审批与组织策略](https://github.com/nearai/ironclaw/issues/8180) | 若报告成立，默认设置可能使显式审批要求或组织约束失效。需核实策略优先级及受影响操作范围。报告标注 CWE-636、CWE-863。 | **OPEN**；所提供数据中未见 fix PR |
| **高：优先核实** | [#8179：`builtin.trace_commons.onboard` 绕过审批门禁](https://github.com/nearai/ironclaw/issues/8179) | 若模型可控的 `confirmed=true` 被视为有效授权，可能导致应询问用户的写入操作无需独立审批。需核实调用路径及其他约束。报告标注 CWE-862。 | **OPEN**；所提供数据中未见 fix PR |
| **潜在高风险：需复现验证** | [#8181：Shell 单引号反斜杠解析差异](https://github.com/nearai/ironclaw/issues/8181) | 解析语义差异可能导致安全检查与实际执行理解不一致；是否构成审批绕过，仍需复现确认。报告标注 CWE-636、CWE-863。 | **OPEN**；所提供数据中未见 fix PR |

今日没有提供崩溃、性能退化或明确回归报告；上述问题均聚焦于**安全控制正确性**。

## 5. 功能请求与路线图信号

今日没有明确的新功能请求，也没有 PR 可用于判断下一版本的功能范围。三条安全报告释放出的潜在加固方向包括：

- **明确审批策略优先级**：验证全局自动批准与组织约束、显式审批策略之间的关系。来源：[#8180](https://github.com/nearai/ironclaw/issues/8180)。
- **强化授权来源校验**：区分模型传参中的“确认”与可信用户审批，审查能力豁免规则。来源：[#8179](https://github.com/nearai/ironclaw/issues/8179)。
- **补充 Shell 语义一致性测试**：覆盖单引号、反斜杠及安全检查与执行行为的差异。来源：[#8181](https://github.com/nearai/ironclaw/issues/8181)。

以上是基于报告推导的修复方向，**并非维护者已承诺的路线图或下一版本计划**。

## 6. 用户反馈摘要

三条 Issue 均无评论，因此无法从评论中提炼真实使用场景、满意度或维护者回应。可确认的反馈仅来自 Issue 标题与摘要：

- **对默认授权行为的担忧**：自动批准设置可能与用户预期的审批策略不一致。来源：[#8180](https://github.com/nearai/ironclaw/issues/8180)。
- **对确认机制可信度的担忧**：模型提供的布尔参数不应等同于用户实际同意。来源：[#8179](https://github.com/nearai/ironclaw/issues/8179)。
- **对命令执行可预测性的担忧**：内部解析应与目标 Shell 的语义一致。来源：[#8181](https://github.com/nearai/ironclaw/issues/8181)。

这些属于安全审查反馈，**不能视为已发生生产事故、数据损失或普遍用户不满的证据**。

## 7. 待处理积压

本批数据仅包含今日创建的三条 Issue，**无法识别长期未响应的重要积压**；零评论也不应被直接解读为维护者响应迟缓。

建议优先跟进以下新报告：

1. **确认默认配置下的审批策略是否有效**，优先复现 [#8180](https://github.com/nearai/ironclaw/issues/8180)。
2. **核验 onboard 的实际授权路径**，确认是否存在独立用户审批或其他有效防护，跟进 [#8179](https://github.com/nearai/ironclaw/issues/8179)。
3. **为 Shell 解析差异构造最小复现与回归测试**，跟进 [#8181](https://github.com/nearai/ironclaw/issues/8181)。

**项目健康度结论：**今日呈现“安全报告集中出现、公开修复尚未可见”的状态。后续最值得观察的是报告确认、复现结果及修复 PR 是否形成闭环；仅凭这一天的数据，无法判断项目整体维护效率或长期健康趋势。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期：2026-12-14** · [项目仓库](https://github.com/netease-youdao/LobsterAI)

> 数据口径：依据提供的 GitHub 快照整理。PR 的 `CLOSED` 不等于已合并，以下统一称“已关闭”，不据此认定功能已进入主分支或正式版本。PR 评论数缺失，Issue 评论正文未提供；部分条目的更新时间为 12 月 13 日，仍按给定统计窗口纳入观察。

## 1. 今日速览

过去 24 小时共有 **20 条 PR 更新、2 条 Issue 更新**，其中 17 条 PR 已关闭、3 条仍开放，开发活动较为密集，但不能仅凭关闭数量判断合并产出。[PR 列表](https://github.com/netease-youdao/LobsterAI/pulls)  
工作重点集中在移动端远程使用体验、浏览器执行稳定性，以及 PPT 原生创作能力，体现出从“可用”向“稳定完成工作流”推进的方向。[#3392](https://github.com/netease-youdao/LobsterAI/pull/3392) · [#3406](https://github.com/netease-youdao/LobsterAI/pull/3406) · [#3408](https://github.com/netease-youdao/LobsterAI/pull/3408)  
社区反馈暴露出两项产品边界问题：海外手机号无法完成移动端登录，以及企业管理端是否开放源码尚不明确。[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389) · [#3395](https://github.com/netease-youdao/LobsterAI/issues/3395)  
今日无新版本发布；整体可评价为**研发活跃、可靠性持续补强，但交付落地和问题解决状态仍需后续验证**。[项目 Releases](https://github.com/netease-youdao/LobsterAI/releases)

## 2. 项目进展

以下重要 PR 均显示为 **CLOSED，合并情况未获确认**。

| 方向 | 主要进展 | 对用户与项目的意义 |
|---|---|---|
| PPT 创作 | 从简述、源文件或模板创建可编辑演示文稿；支持个人模板预览、版本管理、项目固定版本及幻灯片审查。[#3408](https://github.com/netease-youdao/LobsterAI/pull/3408) | 从单次内容生成向可复用、可审查的办公产物工作流扩展，是本日较突出的功能增量。 |
| 移动端附件体验 | Android 本地预览 DOCX/XLSX/PPTX/CSV；改用系统音频播放器；双端对超过 2 MiB 的文本类文件分段读取。[#3410](https://github.com/netease-youdao/LobsterAI/pull/3410) | 增强在手机上查看和消费智能体产物的完整性，减少依赖外部应用。 |
| 远程历史同步 | 桌面端分页补传已授权旧会话，iOS 展示设备可用性与历史同步进度，并处理去重和续读。[#3392](https://github.com/netease-youdao/LobsterAI/pull/3392) | 改善跨端会话连续性，避免把“尚未同步”误认为“没有历史”。 |
| 浏览器执行 | 防护已销毁的 `WebContents` 引用，并处理脱离连接的 DSH 回合恢复。[#3406](https://github.com/netease-youdao/LobsterAI/pull/3406) | 加固标签页、弹窗、休眠与销毁等生命周期边界。 |
| 浏览器登录兼容 | 为 macOS 上 X 的 Google 登录增加独立 Chrome 流程，规避内嵌浏览器登录限制。[#3400](https://github.com/netease-youdao/LobsterAI/pull/3400) | 扩展智能体浏览器在真实网站登录场景中的可用性。 |
| 移动端更新与授权 | 双端增加更新提示和个人页版本标识；Android 登录改为用户明确同意协议。[#3398](https://github.com/netease-youdao/LobsterAI/pull/3398) · [#3401](https://github.com/netease-youdao/LobsterAI/pull/3401) · [#3409](https://github.com/netease-youdao/LobsterAI/pull/3409) | 补齐版本触达与合规体验，而非仅增加功能入口。 |

**进度判断：**今日进展覆盖“生成产物—移动端查看—远程历史延续—底层执行可靠性”多个环节，广度较好。但不能将 17 条已关闭 PR 等同于 17 项独立交付：其中 [#3396](https://github.com/netease-youdao/LobsterAI/pull/3396)、[#3404](https://github.com/netease-youdao/LobsterAI/pull/3404)、[#3405](https://github.com/netease-youdao/LobsterAI/pull/3405) 缺少摘要，快捷键相关改动也存在范围重叠。

## 3. 社区热点

现有数据不足以形成严格的热度排名：两条 Issue 均为 **1 条评论、0 个 👍**，PR 评论数则缺失。

- **海外用户的移动端准入障碍。**[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389) 指出手机号区号固定为 `+86`，且没有其他登录方式。背后诉求不仅是国际区号支持，更是让海外用户能够使用远程会话、工具执行、审批和产物下载。
- **企业管理能力的开源边界。**[#3395](https://github.com/netease-youdao/LobsterAI/issues/3395) 询问“企业级管理端有开源吗”。这是企业部署兴趣的信号，但现有材料不足以确认具体功能需求，也无法判断维护者是否已答复。

## 4. Bug 与稳定性

以下按潜在用户影响排序，**不是维护者官方严重等级**。除第一项外，多数问题来自修复 PR 描述，并非今日新增的独立 Bug 报告。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| 高 | **非中国大陆号码无法登录移动端**，进而无法使用依赖同账号连接的远程能力。[Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389) | Issue 开放；本批数据未见对应 fix PR。Android 协议授权修复不等于解决区号限制。 |
| 高 | **历史智能体被认领后，定时任务失败、钉钉消息无响应**，涉及旧匿名自动化来源与账号归属检查。[PR #3397](https://github.com/netease-youdao/LobsterAI/pull/3397) | 有 fix PR，已关闭；是否合并待确认。 |
| 中高 | **浏览器对象销毁后的访问异常、DSH 回合脱离连接后的恢复问题**，影响自动化执行连续性。[PR #3406](https://github.com/netease-youdao/LobsterAI/pull/3406) | 有 fix PR，已关闭；摘要不足以认定存在普遍性崩溃。 |
| 中 | **后台刷新遭遇 HTTP 429 时，已完成回复无法稳定保留显示**。双端改为合并刷新、有限重试并尊重服务端等待时间。[iOS #3402](https://github.com/netease-youdao/LobsterAI/pull/3402) · [Android #3403](https://github.com/netease-youdao/LobsterAI/pull/3403) | 两条 fix PR 均已关闭；任务提交逻辑不在该修复范围内。 |
| 中 | **已授权旧会话历史缺失或同步状态不清晰**。[PR #3392](https://github.com/netease-youdao/LobsterAI/pull/3392) | 有 fix PR，已关闭；不能据此认定 Android 同步体验已同等完善。 |
| 中 | **停止过程中任务恰好完成后，仍可能无法删除**，属于停止与完成状态竞争。[PR #3390](https://github.com/netease-youdao/LobsterAI/pull/3390) | fix PR 仍开放。 |
| 低 | **含 `+` 的快捷键解析丢失按键**，以及窗口缩放预占快捷键造成冲突。[PR #3394](https://github.com/netease-youdao/LobsterAI/pull/3394) · [PR #3407](https://github.com/netease-youdao/LobsterAI/pull/3407) | 相关 fix PR 均已关闭。 |

另需关注 Android 登录协议默认勾选的**合规风险**：[#3409](https://github.com/netease-youdao/LobsterAI/pull/3409) 已关闭，方案为默认不勾选，并仅恢复用户本次明确作出的选择。

## 5. 功能请求与路线图信号

- **企业管理端开源：明确的用户询问，尚非已承诺路线图。**目前未见对应实现 PR，建议维护者先澄清开源范围、部署边界及相关文档。[#3395](https://github.com/netease-youdao/LobsterAI/issues/3395)
- **国际化登录：用户需求明确，但暂未看到实现信号。**其优先级应结合海外用户规模与远程能力定位评估。[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389)
- **模型选择扩展：**开放 PR 拟在 MiniMax 默认模型列表中、`MiniMax-M3` 之后增加 `DeepSeek-Flash`。这是下一版本候选项，尚未确认交付。[#3393](https://github.com/netease-youdao/LobsterAI/pull/3393)
- **运行时升级：**开放 PR 拟将 DeepSeek Harness 升至 `0.3.0-rc.1`，同步升级 Electron 至 `43.9.2`，开发环境要求变为 Node.js `>=24.22.3 <25`。若合入，开发者需关注环境及插件接口适配；这些并非已发布的迁移要求。[#3391](https://github.com/netease-youdao/LobsterAI/pull/3391)
- **办公与移动端体验有较强近期交付信号。**PPT 原生创作和附件预览已有具体实现 PR，但仍需核实合并及发布状态。[#3408](https://github.com/netease-youdao/LobsterAI/pull/3408) · [#3410](https://github.com/netease-youdao/LobsterAI/pull/3410)

## 6. 用户反馈摘要

**未提供评论正文，因此以下只提炼 Issue 正文与标题，不代表评论区共识。**

- **明确不满：桌面端能用，移动端却在登录第一步被阻断。**海外用户已经具备桌面端使用条件，却无法连接手机，说明账号入口限制正在影响跨端产品价值的兑现。[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389)
- **真实场景：希望在手机上接续电脑端智能体工作。**提报者明确列举远程会话、实时工具执行、远程审批和产物下载，诉求是完整远程工作流，而非仅查看聊天记录。[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389)
- **企业使用兴趣存在，但满意度未知。**管理端开源询问说明有人关注企业侧能力；不能进一步推断其已在企业部署，或认定已有正负面评价。[#3395](https://github.com/netease-youdao/LobsterAI/issues/3395)

## 7. 待处理积压与维护提醒

**本批数据无法识别“长期未响应”积压。**开放条目均创建于 12 月 13—14 日，且没有完整响应记录。建议重点跟进：

1. **优先分诊海外登录阻塞**：明确是否支持国际区号、是否有替代认证方案，并提供可行的临时路径。[Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389)
2. **评审运行时升级的兼容性与回归范围**：关注 Node.js/Electron 环境变化、插件工具可见性、审批及会话存储适配。[PR #3391](https://github.com/netease-youdao/LobsterAI/pull/3391)
3. **补足任务状态竞争测试**：验证“停止未确认但任务已结束”的删除路径，避免残留不可清理任务。[PR #3390](https://github.com/netease-youdao/LobsterAI/pull/3390)
4. **完成模型默认项评审与企业开源范围答复**：分别关闭配置扩展与产品边界的信息缺口。[PR #3393](https://github.com/netease-youdao/LobsterAI/pull/3393) · [Issue #3395](https://github.com/netease-youdao/LobsterAI/issues/3395)

**总体结论：**项目呈现较强的工程推进与稳定性治理信号；下一步最值得追踪的是已关闭 PR 的实际合并/发布情况，以及海外登录这一功能入口阻塞是否获得明确处理。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期：2026-12-14** · [项目仓库](https://github.com/moltis-org/moltis)

## 1. 今日速览

过去 24 小时的数据汇总包含 **5 条 PR 更新，其中 1 条待合并、4 条已关闭**；没有 Issue 更新，也没有新版本发布。开发重点集中在桌面端体验、iPhone 远程接入和测试版分发，体现出对个人 AI 助手产品化的持续投入。全部 PR 均由同一位作者提交，说明本次样本中的开发活动较集中，但不足以判断整个社区的贡献分布。整体呈现“**功能开发活跃、社区反馈信号不足**”的状态，且关闭状态不能直接视为已合并或已交付。[查看 PR](https://github.com/moltis-org/moltis/pulls)

> **数据口径提醒：**原始列表未提供合并标记，评论数均为 `undefined`，不能据此判断合并情况或讨论热度。另外，#1390 的更新时间为 12 月 13 日，与日报日期存在偏差；下文将其作为本次数据集中的关联进展列示，不认定为 12 月 14 日发生的更新。

## 2. 项目进展

### 桌面设置界面：覆盖面较大的体验改造
**[#1394 — 原生 Settings UI 重设计](https://github.com/moltis-org/moltis/pull/1394)** · 已关闭，是否合并未确认

PR 涉及设置窗口及 **16 个管理页面**，引入平台自适应样式、统一原生窗口装饰，并以深度搜索为目标之一。摘要明确提到隐藏系统标题栏、集成 macOS 窗口控制按钮等调整。

**进展意义：**改造范围覆盖日常配置入口，有望改善跨平台一致性与设置可发现性；但现有数据不足以确认最终落地范围和可用版本。

### 桌面导航：降低新建对话的操作成本
**[#1392 — 在 Recents 旁添加新建聊天按钮](https://github.com/moltis-org/moltis/pull/1392)** · 已关闭，是否合并未确认

在侧边栏 Recents 旁增加“+”按钮，复用已有 New chat 操作，同时保留标题控制列表展开的行为。摘要还提到文档与导航测试更新。

**进展意义：**属于范围较小、目标明确的易用性改进，改善高频入口的可发现性；测试与文档同步是积极的维护信号。

### 跨设备接入：探索 iPhone 配对
**[#1391 — 通过 Sheprd Relay 配对 iPhone](https://github.com/moltis-org/moltis/pull/1391)** · 已关闭，是否合并未确认

新增实验性 Sheprd Relay 接入，覆盖 Web 引导、Web 远程访问设置和新 macOS 应用。方案支持本地管理员通过二维码与六位数字配对一台 iPhone，由守护进程管理批准和撤销；Tailscale Serve 可独立保持启用。

**进展意义：**为“本地运行助手、手机远程访问”的使用场景提供实现路径，但仍属实验性能力，不能据此认定已稳定可用。

### 发布工程：完善测试版分发流程
**[#1390 — 主分支 CI 通过后发布签名测试版](https://github.com/moltis-org/moltis/pull/1390)** · 已关闭，是否合并未确认；更新时间为 12 月 13 日

计划在 `main` 推送通过 CI 后，为被测试的提交发布 GitHub 预发布版本，复用桌面端与 CLI 的多平台构建任务，并包含 Mac 应用签名相关流程。

**进展意义：**若落地，可缩短开发成果到用户验证的反馈周期。不过，本次数据中没有新 Release，不能将该 PR 等同于测试版已经发布。

## 3. 社区热点

**目前无法可靠评选“讨论最活跃”条目。**5 条 PR 的评论数均缺失，👍 均为 0，且没有 Issue 活动；缺失评论数不代表没有讨论。[查看 PR 列表](https://github.com/moltis-org/moltis/pulls)

从功能影响看，以下条目值得关注，但这并非社区热度排名：

- **回复后的操作闭环：**[#1393](https://github.com/moltis-org/moltis/pull/1393) 提议加入 Retry、Voice、Fork 和反馈按钮，指向重新生成、对话分支及结果评价等需求。
- **手机访问本地助手：**[#1391](https://github.com/moltis-org/moltis/pull/1391) 体现跨设备可达性与受控配对的产品方向。
- **复杂设置的可发现性：**[#1394](https://github.com/moltis-org/moltis/pull/1394) 通过设置界面与搜索改造，尝试降低管理功能的使用门槛。

以上属于从 PR 内容推断的产品诉求，不是已验证的用户反馈。

## 4. Bug 与稳定性

本次数据中**没有明确的 Bug、崩溃或回归报告，也没有可识别为修复上述问题的 fix PR**，因此无法按严重程度排列。没有新增报告不等于没有缺陷。[查看 Issues](https://github.com/moltis-org/moltis/issues)

需要后续验证的风险面包括：

- **远程访问与授权边界：**实验性 Relay 涉及配对、批准和撤销，应重点验证访问控制与撤销生效行为；当前没有已报告漏洞证据。[#1391](https://github.com/moltis-org/moltis/pull/1391)
- **桌面布局兼容性：**设置窗口改造范围较大，应关注不同操作系统上的窗口控制、布局和搜索体验。[#1394](https://github.com/moltis-org/moltis/pull/1394)
- **对话状态一致性：**回复操作 PR 明确涉及历史记录中的 run ID、存储索引及逐条回复状态隔离，后续应验证历史对话与流式回复场景。[#1393](https://github.com/moltis-org/moltis/pull/1393)

## 5. 功能请求与路线图信号

没有新增 Issue 型功能请求；以下信号来自开发者提交的 PR，而非独立用户需求统计。

| 方向 | 当前证据 | 后续判断 |
|---|---|---|
| 桌面回复操作增强 | [#1393](https://github.com/moltis-org/moltis/pull/1393) 开放中，加入 Retry、Voice、Fork 和反馈入口 | 是当前最明确的待推进功能候选，但尚无合并或发布承诺 |
| 桌面体验打磨 | [#1392](https://github.com/moltis-org/moltis/pull/1392)、[#1394](https://github.com/moltis-org/moltis/pull/1394) 已关闭 | 显示原生桌面体验是近期重点；是否进入下一版本仍需核验 |
| iPhone 远程接入 | [#1391](https://github.com/moltis-org/moltis/pull/1391) 已关闭，标注实验性 | 可能先以试验功能供验证，不宜预期为成熟能力 |
| 自动测试版交付 | [#1390](https://github.com/moltis-org/moltis/pull/1390) 已关闭 | 若落地，将为上述功能提供更快的用户验证渠道 |

## 6. 用户反馈摘要

**没有可提炼的真实 Issue 评论。**本次未提供 Issue 或评论正文，因此无法判断用户满意度、主要抱怨及场景出现频率。[查看 Issues](https://github.com/moltis-org/moltis/issues)

PR 可揭示潜在场景，例如通过手机访问本地助手、对回答重试或分叉、快速找到设置项，但不能把这些设计目标表述为用户已经反馈的痛点。

## 7. 待处理积压

- **当前明确待处理项：**[#1393](https://github.com/moltis-org/moltis/pull/1393) 仍处于开放状态，建议关注回复操作行为、历史记录兼容性与状态隔离的评审验证。该 PR 当日创建，**不属于长期积压**。
- **长期未响应项：**现有数据没有历史等待时长或长期未更新列表，无法识别真正的陈旧 Issue/PR；不应将本次关闭条目视为积压。[查看开放 PR](https://github.com/moltis-org/moltis/pulls)

**总体判断：**Moltis 本期在桌面产品体验、跨设备接入和发布工程上均有明确动作，开发推进信号积极。当前最需要补充的是关闭 PR 的合并结果、实际构建产物与用户验证反馈，才能进一步判断交付完成度和稳定性。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报｜2026-12-14

> **数据口径**：基于提供的过去 24 小时 GitHub 快照。项目名称沿用 CoPaw，但所给 Issue/PR 均指向 `agentscope-ai/QwenPaw`，下文链接按该路径生成。未提供评论正文、PR 合并记录及测试结果，因此用户反馈仅依据议题描述，`CLOSED` 不视为已合并。

## 1. 今日速览

- 今日有 **15 条 Issue 更新、17 条 PR 更新**，其中 14 条 Issue 仍开放、14 条 PR 待合并，项目提交与问题反馈较活跃；但互动深度有限，Issue 评论均为 1–2 条、点赞均为 0，PR 评论数缺失。
- 工作重心明显偏向**稳定性与兼容性修复**，涉及输入框回归、插件更新、Windows 沙箱、定时任务和模型选择器等多个环节，代表性修复为 [PR #9260](https://github.com/agentscope-ai/QwenPaw/pull/9260) 与 [PR #9266](https://github.com/agentscope-ai/QwenPaw/pull/9266)。
- 最值得优先核验的是**安全策略可能未生效**的两组报告，以及达到迭代上限后会话持续不可用的问题；这些问题分别触及 Agent 的权限边界与核心可用性（[Issue #9243](https://github.com/agentscope-ai/QwenPaw/issues/9243)、[#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244)、[#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257)）。
- 今日无新版本发布，也没有可确认的已合并 PR。整体呈现“**问题响应和修复提案活跃，但修复交付仍待验证**”的状态。

## 2. 项目进展

### 已关闭 PR：尚不能计入修复落地

| PR | 涉及进展 | 当前结论 |
|---|---|---|
| [#9263：会话消息校验修复](https://github.com/agentscope-ai/QwenPaw/pull/9263) | 针对达到 100 次迭代上限后，持久化提示块导致后续消息校验失败的问题提出修复 | 已关闭，带 `Close-and-review-later` 标签；不能认定 [Issue #9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) 已解决 |
| [#9261：记忆模型选择器修复](https://github.com/agentscope-ai/QwenPaw/pull/9261) | 尝试解决模型选择器重复请求、始终加载的问题 | 已关闭，带 `Close-and-review-later` 标签；对应 [Issue #9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) 仍开放 |
| [#9262：v2.3.1 发布说明](https://github.com/agentscope-ai/QwenPaw/pull/9262) | 标题显示涉及下一版本发布说明维护 | 已关闭，摘要缺少实际更新内容；不代表版本已发布 |

### 待合并的主要推进项

- **插件生命周期修复**：[PR #9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) 针对带 `config_fields` 的 SDK 插件无法重装或升级，提出避免注册过程修改已解析 manifest 的方案。
- **聊天输入体验修复**：[PR #9260](https://github.com/agentscope-ai/QwenPaw/pull/9260) 尝试在清除已发送消息的同时保留用户随后输入的新草稿。
- **Windows 兼容性完善**：包括 AppContainer 标准输入输出限制、系统命令编码与父进程 PID 类型处理（[PR #9255](https://github.com/agentscope-ai/QwenPaw/pull/9255)、[#9254](https://github.com/agentscope-ai/QwenPaw/pull/9254)、[#9246](https://github.com/agentscope-ai/QwenPaw/pull/9246)）。
- **基础可靠性修复**：涉及 IPv6 API 地址、跨时区定时任务校验，以及聊天端到端测试的等待条件（[PR #9250](https://github.com/agentscope-ai/QwenPaw/pull/9250)、[#9245](https://github.com/agentscope-ai/QwenPaw/pull/9245)、[#9247](https://github.com/agentscope-ai/QwenPaw/pull/9247)）。

**进展判断**：已有多项问题进入具体补丁阶段，但今日可确认的是“修复方案增加”，而非“用户可用版本已改善”。

## 3. 社区热点

今日评论最多的议题均为 **2 条评论、0 个点赞**，没有形成高热度讨论；以下排序结合互动量与影响范围。

| 热点 | 互动 | 背后的诉求 |
|---|---:|---|
| [#9244：Tool Guard 与治理规则失效](https://github.com/agentscope-ai/QwenPaw/issues/9244) | 2 评论 | 用户希望高风险判定、自定义规则及保存后的规则路径具有稳定、可预期的执行效果 |
| [#9243：四类安全配置未生效](https://github.com/agentscope-ai/QwenPaw/issues/9243) | 2 评论 | 用户关注定时任务、工具禁用和安全配置是否真正约束执行，而非仅配置可见 |
| [#9236：离线图像编辑工具](https://github.com/agentscope-ai/QwenPaw/issues/9236) | 2 评论 | 希望 Agent 直接完成工作区图片处理，不再切换外部编辑器或调用外部图像 API |

此外，[插件更新问题 #9265](https://github.com/agentscope-ai/QwenPaw/issues/9265) 已有同日提交的 [PR #9266](https://github.com/agentscope-ai/QwenPaw/pull/9266)，体现了从问题报告到补丁提案的较快衔接，但仍需审查与验证。

## 4. Bug 与稳定性

> 以下为基于影响的分析优先级，非维护者正式定级；安全报告尚未提供独立验证结果。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **最高：安全边界** | [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243)：报告 cron 治理、`denied_tools`、`agent.json security` 等保护未按预期应用，涉及本应受限的工具调用 | 所给数据中无对应 PR |
| **最高：安全边界** | [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244)：报告 HIGH 风险判定被覆盖、自定义规则漏匹配 `append_file`、规则路径变化 | 所给数据中无对应 PR |
| **高：会话不可用** | [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257)：达到 100 次迭代上限后，持久化提示块导致后续请求持续校验失败 | [#9263](https://github.com/agentscope-ai/QwenPaw/pull/9263) 已关闭，待后续处理 |
| **高：页面崩溃** | [#9249](https://github.com/agentscope-ai/QwenPaw/issues/9249)：托管 Console 打开历史会话白屏；报告指向同一 chunk 经两种 URL 重复加载 | 未见对应 PR |
| **中高：插件维护受阻** | [#9265](https://github.com/agentscope-ai/QwenPaw/issues/9265)：工具声明 `config_fields` 时，插件重装与升级报 `DEPENDENCY_ORIGIN_INVALID` | [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) 开放 |
| **中高：配置功能不可用** | [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)：ReMeLight 模型选择器约每 100ms 重复请求，始终无法完成加载 | [#9261](https://github.com/agentscope-ai/QwenPaw/pull/9261) 已关闭，待后续处理 |
| **中：模型接入受阻** | [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253)：SiliconFlow 表单固定要求 `sk-`，拒绝用户报告的官方 `pk-` 密钥 | 未见对应 PR |
| **中：输入框回归** | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259)：Desktop 发送后文本经本地存储恢复；类似 Console 问题 [#9258](https://github.com/agentscope-ai/QwenPaw/issues/9258) 已关闭，但关闭原因未提供 | 相关修复 [#9260](https://github.com/agentscope-ai/QwenPaw/pull/9260) 开放，覆盖范围待验证 |

**稳定性信号**：问题同时出现在 `2.3.0.post1` 与 `2.3.1-beta.3`，不能全部归因于测试版回归。建议分别验证稳定版既有缺陷、测试版新增回归及平台特有问题，避免混用修复结论。

## 5. 功能请求与路线图信号

| 方向 | 需求及价值 | 下一版本信号 |
|---|---|---|
| **离线图像编辑** | [Issue #9236](https://github.com/agentscope-ai/QwenPaw/issues/9236)：支持缩放、裁剪、旋转、格式转换与压缩，扩大本地文件处理能力 | 已有开放 [PR #9237](https://github.com/agentscope-ai/QwenPaw/pull/9237)，但标为 XL，审查范围较大，不能确认近期交付 |
| **Scroll 摘要模型独立配置** | [PR #9238](https://github.com/agentscope-ai/QwenPaw/pull/9238)：新增可选 `summary_model`，未配置时沿用对话模型；回退开关默认关闭 | 已进入实现提案阶段，有助于分离对话与摘要模型的成本、性能选择 |
| **会话级模型选择** | [Issue #9267](https://github.com/agentscope-ai/QwenPaw/issues/9267)：Codex harness 模型当前按 Agent 配置，更改会影响所有会话 | 所给数据中无对应 PR，仍处需求阶段 |

这些信号显示项目正向“**本地工具更完整、模型配置更精细**”演进，但尚无可确认的版本承诺。

## 6. 用户反馈摘要

*未提供评论正文，以下是 Issue 描述反映的痛点，不代表评论共识或满意度调查。*

- **安全配置需要“配置即生效”**：用户在意的不只是能设置拒绝规则，而是定时任务、工具调用等不同执行路径都遵守同一约束（[#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243)、[#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244)）。
- **长期任务必须可恢复**：长链路 Agent 任务触及迭代上限后，不应使整个会话失去后续使用能力（[#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257)）。
- **日常维护与聊天流程存在阻塞**：插件不能更新、输入框不清空、模型选择器无法加载，分别影响扩展维护、连续对话与记忆功能配置（[#9265](https://github.com/agentscope-ai/QwenPaw/issues/9265)、[#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259)、[#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)）。
- **用户期待减少工作流切换**：图像编辑需求中的“调整 Logo 尺寸、压缩截图”等场景，体现个人助手从回答问题转向直接完成文件任务的期待（[#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236)）。

数据中没有足够的明确正向评价，无法据此判断用户满意度。

## 7. 待处理积压与维护提醒

**本次快照仅覆盖短期更新，无法识别长期未响应事项。** 更值得关注的是以下可能形成积压的项目：

1. **优先分诊安全报告**：为 [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243)、[#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) 明确复现结果、影响范围和处理路径；当前未见关联修复。
2. **避免“PR 已关闭、问题仍开放”的断档**：为 [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) 与 [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) 补充后续负责人或替代修复，说明 `Close-and-review-later` 的下一步。
3. **确认历史会话白屏的部署影响**：[Issue #9249](https://github.com/agentscope-ai/QwenPaw/issues/9249) 已给出托管入口与 Web App 入口的差异线索，应优先核查构建资源加载路径。
4. **清理信息不足的模板议题**：[#9242](https://github.com/agentscope-ai/QwenPaw/issues/9242)、[#9241](https://github.com/agentscope-ai/QwenPaw/issues/9241)、[#9240](https://github.com/agentscope-ai/QwenPaw/issues/9240)、[#9239](https://github.com/agentscope-ai/QwenPaw/issues/9239) 摘要均以模板占位内容为主，宜请求补充信息，避免将其计作有效需求增长。

**总体判断**：项目贡献活跃、修复覆盖面较广，但今日健康度的关键不在 PR 数量，而在于能否优先闭环安全规则失效、会话不可恢复和页面崩溃问题，并将开放补丁转化为可验证的交付。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-14**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> 数据口径：基于所提供的过去 24 小时快照。43 条更新 PR 中仅展示了 20 条；PR 评论数缺失，Issue 评论正文未提供，Release 说明被截断。因此，下文区分“已发布”“待合并”“已关闭但合并状态不明”，不将提案视为已交付功能。

## 1. 今日速览

ZeroClaw 今日保持较高开发活跃度：**9 条 Issue 更新、43 条 PR 更新，并发布 v0.9.1**；其中 Issue 全部仍开放，PR 中 42 条待合并、1 条已合并或关闭。新版重点涉及 ZeroCode 对话轮次引导、Telegram 群组信任机制，以及新增模型与搜索服务商，但版本累计的 **533 次提交、77 位贡献者并非今日增量**。当前可见开发工作集中在运行时配置动态生效、Provider 配置一致性和渠道可靠性，安全控制与 CI 发布流程则出现需要优先核实的问题。整体呈现“贡献活跃、能力持续扩展，但待审变更较多”的状态；仅凭单日快照尚不能判断积压是否恶化。  
链接：[版本发布](https://github.com/zeroclaw-labs/zeroclaw/releases/tag/v0.9.1) · [PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)

## 2. 版本发布

### v0.9.1：交互、群组信任与服务商生态扩展

已提供的发布摘要确认以下内容：

| 更新方向 | 已知内容 | 对用户的意义 |
|---|---|---|
| ZeroCode | 引入 turn steering | 增强对任务执行过程中对话轮次的引导能力；具体交互方式需查完整说明 |
| Telegram | 增加群组信任能力 | 为群组场景提供新的信任相关机制，具体权限边界尚未展示 |
| 模型与搜索 | 新增合计 8 个模型及 Web 搜索服务商 | 扩展后端选择范围；具体名单未包含在数据中 |
| 安全 | 修复 shell 路径检查问题 | 涉及工具执行安全，建议优先阅读安全公告 |

链接：[v0.9.1](https://github.com/zeroclaw-labs/zeroclaw/releases/tag/v0.9.1) · [安全公告 GHSA-c465-588p-7gpc](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-c465-588p-7gpc)

**破坏性变更与迁移注意事项：**
- 发布摘要未提供破坏性变更或迁移步骤，**不能据此认定不存在兼容性变化**。升级前应核对完整 Release 说明与安全公告。[版本说明](https://github.com/zeroclaw-labs/zeroclaw/releases/tag/v0.9.1)
- 有 Issue 报告 v0.9.1 首次发布时曾仅包含来源验证说明，缺少正常发布说明；需核查当前发布页是否已补齐。该报告不等同于发布二进制损坏。[#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332)
- 新版宣称修复的 shell 路径检查，与另一个 Issue 报告的路径检查竞态及控制失效问题之间，关系尚不明确，**不应推断后者已全部修复**。[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)

## 3. 项目进展

### 已关闭 PR：状态不足以确认交付

**SQLite 会话与投递回执原子提交：[#13344](https://github.com/zeroclaw-labs/zeroclaw/pull/13344)**  
该 PR 拟将最终回复追加或裁剪后对话记录替换，与投递回执写入放进同一 SQLite 事务；重复回执则回滚暂存的对话变更。这有助于维护会话记录与投递状态的一致性，但当前仅标记为 **CLOSED**，没有合并信息，不能计为已落地主干的能力。

### 待合并工作的主要推进方向

- **运行时配置动态生效**：覆盖轮次间刷新提示词、工具与召回限制，更新已有 cron/heartbeat worker，以及无需 reload 的有界数值配置修改。说明项目正尝试降低配置调整对长驻服务的干扰，但相关 PR 仍开放，部分标为高风险。[#13347](https://github.com/zeroclaw-labs/zeroclaw/pull/13347) · [#13352](https://github.com/zeroclaw-labs/zeroclaw/pull/13352) · [#13356](https://github.com/zeroclaw-labs/zeroclaw/pull/13356)
- **Provider 配置一致性**：拟修复 Azure OpenAI、Bedrock 超时配置不生效，以及诊断探测忽略别名 URI 的问题。[#13365](https://github.com/zeroclaw-labs/zeroclaw/pull/13365) · [#13366](https://github.com/zeroclaw-labs/zeroclaw/pull/13366) · [#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363)
- **清理无调用代码**：两个删除废弃包装函数的 PR 与对应 Issue 形成明确响应，属于范围较小的维护性改进。[#13364](https://github.com/zeroclaw-labs/zeroclaw/pull/13364) · [#13360](https://github.com/zeroclaw-labs/zeroclaw/pull/13360)

**进展判断：**今日可确认的交付是 v0.9.1 发布；当前 PR 流显示较大开发投入，但尚无足够合并证据量化当日主干增量。

## 4. 社区热点

现有数据中，**6 个 Issue 均为 1 条评论、0 个赞，其余为 0 评论；PR 评论数全部缺失**。因此无法可靠排列“最热讨论”，以下按影响面归纳，而非按热度排序。

| 关注议题 | 可见互动 | 背后诉求 |
|---|---:|---|
| 安全控制是否真正约束工具调用 | 1 评论、0 赞 | 用户需要 OTP、急停和命令限制成为实际执行边界，而不只是配置项。[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) |
| 自定义 Anthropic 兼容端点无法刷新模型 | 1 评论、0 赞 | 要求运行时、诊断与模型发现使用一致的 Provider 配置。[#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361) |
| 跨平台构建重试及发布说明缺失 | 各 1 评论、0 赞 | 要求 CI 重试可恢复、正式发布流程完整可信。[#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) · [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) |
| 超时后委派任务仍运行、指标高基数 | 各 1 评论、0 赞 | 关注后台资源消耗与生产可观测性的可控性。[#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) · [#13319](https://github.com/zeroclaw-labs/zeroclaw/issues/13319) |

## 5. Bug 与稳定性

以下按建议处置优先级排列；S1/S2 为报告者给出的级别，并非已核实结论。

| 优先级 | 问题与影响 | 级别/状态 | 可见修复进展 |
|---|---|---|---|
| **优先核实安全边界** | OTP `gated_actions`、急停 `tool-freeze` / `domain-block`、`forbidden_commands` 被报告未约束工具调用，shell 路径检查存在竞态 | 报告标为 S2，仍开放 | 展示列表中未见完整对应修复；不能用新版安全修复替代核实。[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) |
| **高：CI 阻断** | 单目标重试会拒绝其他成功目标保留的归档，影响跨平台构建恢复 | S1，仍开放 | 未见对应 fix PR。[#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) |
| **中：后台任务失控** | 渠道轮次超时后，平行委派 worker 仍继续发起 Provider 请求，可能产生额外消耗 | S2，仍开放 | 未见对应 fix PR。[#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) |
| **中：发布完整性** | notes 输出缺失时，Stable 流程仍可能发布仅含验证说明的 Release | S2，仍开放 | 未见对应 fix PR。[#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) |
| **中：可观测性成本** | LLM 指标带有每次调用变化的 `turn_id`、`duration_s` 属性，可能造成时间序列膨胀 | S2，仍开放 | 未见对应 fix PR。[#13319](https://github.com/zeroclaw-labs/zeroclaw/issues/13319) |
| **中：模型发现失败** | Anthropic-family 别名运行时可用，但刷新模型时触发密钥前缀校验并回退官方端点 | 未标级别，仍开放 | 已有相关 PR 传递别名 URI；是否同时解决密钥校验问题仍需测试。[#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361) · [#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363) |

**PR 另外揭示的稳定性问题，均尚待合并：**

- Nostr 停机期间收到的私信未被处理，拟补充恢复后的消息接收能力。[#13359](https://github.com/zeroclaw-labs/zeroclaw/pull/13359)
- bubblewrap 后端平台判断错误，拟使其成为 Linux 的兜底沙箱选项；这并非上述全部安全问题的修复。[#13358](https://github.com/zeroclaw-labs/zeroclaw/pull/13358)
- Gateway 启用 TLS 后仍显示 `http://` 提示，可能误导连接与排障。[#13362](https://github.com/zeroclaw-labs/zeroclaw/pull/13362)

本次摘要中未出现明确的进程崩溃报告，也不足以确认上述问题是否为新版本回归。

## 6. 功能请求与路线图信号

- **明确用户需求：SOP cron 支持 IANA 时区。** 当前 SOP cron 按 UTC 计算，用户希望按本地固定时间执行并适应夏令时；已有普通 cron 时区能力构成一致性诉求。当前未见对应 PR，纳入下一版本的证据较弱。[#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345)
- **较强开发信号：降低配置变更的重启需求。** PR 已覆盖轮次间 Provider profile 调整、定时任务重排、日志保留设置动态更新等，但部分 PR 基于功能分支，存在集成依赖，不能视为下一版本承诺。[#13349](https://github.com/zeroclaw-labs/zeroclaw/pull/13349) · [#13352](https://github.com/zeroclaw-labs/zeroclaw/pull/13352) · [#13353](https://github.com/zeroclaw-labs/zeroclaw/pull/13353)
- **安全配置一致性：将收窄后的策略绑定到调度修订。** 这是策略与运行中任务边界管理的信号，但 PR 标为高风险，需要重点审查行为与测试覆盖。[#13357](https://github.com/zeroclaw-labs/zeroclaw/pull/13357)

从代码准备程度看，Provider 超时与 URI 修复比尚无 PR 的 SOP 时区请求更接近可集成状态；是否进入下一版仍取决于审查与测试。[#13365](https://github.com/zeroclaw-labs/zeroclaw/pull/13365) · [#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363)

## 7. 用户反馈摘要

**未提供评论正文，以下仅提炼 Issue 描述中的使用痛点，不代表评论共识或满意度调查。**

- **自定义兼容端点用户：**“运行时可调用，管理命令却不能识别”增加配置困惑与排障成本。[#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361)
- **安全敏感部署用户：**实际工具执行与文档承诺不一致，会削弱对自动化权限边界的信任。[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)
- **多智能体长驻服务用户：**希望超时能真正停止子任务，而不只是结束前台等待。[#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324)
- **本地定时自动化用户：**需要流程始终在当地同一时间运行，避免手工适配 UTC 与夏令时。[#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345)

可见反馈以问题报告和改进请求为主，没有足够材料归纳正向满意点。

## 8. 待处理积压

**当前数据不足以识别“长期未响应”事项**：所列 Issue 创建于 12 月 13—14 日，快照也未提供维护者响应身份、PR 审查等待时间或历史积压趋势。

建议维护者优先跟踪以下队列：

1. **安全问题确认与关闭标准**：明确 #13331 的受影响版本、复现结果，以及与现有安全公告的覆盖关系。[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)
2. **发布链路可靠性**：避免构建重试与发布说明缺失持续影响后续版本交付。[#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) · [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332)
3. **已有相关修复的闭环验证**：确认模型别名 URI 修复是否覆盖原 Issue 全部症状，而非仅解决部分路径。[#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363) · [#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361)
4. **高风险动态配置 PR 的集成审查**：42 条待合并 PR 是本次更新集合中的开放项，并非全仓库总积压；建议优先厘清功能分支依赖和统一回归测试要求。[#13351](https://github.com/zeroclaw-labs/zeroclaw/pull/13351) · [#13354](https://github.com/zeroclaw-labs/zeroclaw/pull/13354) · [#13356](https://github.com/zeroclaw-labs/zeroclaw/pull/13356)

**总体判断：ZeroClaw 的开发投入与生态扩展信号积极，当前最需要关注的是安全控制的实际有效性、发布链路可靠性，以及大量运行时变更从“提交”到“验证交付”的闭环。**

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*