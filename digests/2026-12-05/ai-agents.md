# OpenClaw 生态日报 2026-12-05

> Issues: 18 | PRs: 62 | 覆盖项目: 13 个 | 生成时间: 2026-12-05 04:42 UTC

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

# OpenClaw 项目动态日报｜2026-12-05

> 统计窗口：过去 24 小时。数据来源为所提供的 GitHub 快照；62 条 PR 更新中仅展示约 30 条明细。PR 的 `CLOSED` 状态不能单独证明已合并，以下严格区分“关闭”与“待合并”。

## 1. 今日速览

- **项目保持高活跃度**：24 小时内有 18 条 Issue、62 条 PR 更新；当前统计中，16 条 Issue 为新开或活跃状态，46 条 PR 待合并，另有 16 条 PR 已合并或关闭。
- 今日工作重心偏向**稳定性与安全边界收敛**，涉及会话续接、Slack 消息路由、工具权限及本地记忆写入安全，代表工作包括 [PR #212882](https://github.com/openclaw/openclaw/pull/212882)、[PR #212894](https://github.com/openclaw/openclaw/pull/212894) 和 [PR #212886](https://github.com/openclaw/openclaw/pull/212886)。
- 功能侧最明确的方向是**把插件安装、授权和后续使用串回聊天流程**，围绕 [Issue #212844](https://github.com/openclaw/openclaw/issues/212844) 已出现多项配套 PR。
- **本日无新版本发布**。整体呈现“问题复现与补丁提交较快、审查仍待消化”的状态；由于 PR 评论数缺失、合并明细不完整，暂不能据此判断审查吞吐量或社区热度上升。

## 2. 项目进展

### 已关闭的重要工作：有进展，但不能等同于已发布

| 项目 | 解决的问题及意义 | 当前可确认状态 |
|---|---|---|
| [PR #212876：向 Ollama 视觉服务传递请求头](https://github.com/openclaw/openclaw/pull/212876) | 修正聊天与视觉服务分离部署时，图像请求遗漏配置的认证头、导致 HTTP 401 的问题，改善自托管模型兼容性。 | PR 已关闭，对应 [Issue #212856](https://github.com/openclaw/openclaw/issues/212856) 也已关闭；是否合并需进一步核验。 |
| [PR #212870：等待工具策略就绪后接受 HTTP 工具调用](https://github.com/openclaw/openclaw/pull/212870) | 针对 Gateway 启动阶段的策略加载时序问题，避免认证后的工具调用在插件限制尚未就绪时执行。 | PR 已关闭；属于安全边界相关改动，快照未提供合并证据。 |
| [Issue #212852：Linux 节点握手提前断开](https://github.com/openclaw/openclaw/issues/212852) | 用户配置 60 秒握手超时后，已配对节点仍在约 30 秒放弃连接。 | Issue 已关闭，但保留“关联 PR 开放”标签，修复交付状态仍需核对。 |

### 已形成、尚未落地的关键进展

- **多智能体协作可见性**：[PR #212858](https://github.com/openclaw/openclaw/pull/212858) 将工作代理的澄清问题展示回发起任务的聊天，减少“任务在等人、用户却看不到问题”的隐性停滞；当前待维护者审阅。
- **重启恢复与消息可靠性**：[PR #212882](https://github.com/openclaw/openclaw/pull/212882) 尝试恢复保留子任务中的中断聊天轮次，避免 Gateway 重启后用户消息没有回复；当前待维护者审阅。
- **性能优化**：[PR #212898](https://github.com/openclaw/openclaw/pull/212898) 减少工具密集型历史的重放开销；[PR #212897](https://github.com/openclaw/openclaw/pull/212897) 降低 GitHub 工具结果包装成本；[PR #212860](https://github.com/openclaw/openclaw/pull/212860) 将默认 Usage 汇总下推至 SQL。三者均开放，尚不能视为已获得实际性能收益。

**进展判断：**今日主要推进的是已有能力的可靠性与一致性，而非新增大型功能。多个问题已进入补丁和审阅阶段，但可确认的“已交付增量”少于 PR 活跃度所呈现的规模。

## 3. 社区热点

> **热度数据限制：**所列 Issue 均为 1 条评论、0 个 👍；PR 评论数为 `undefined`。因此无法可靠评出“评论最多”或“反应最多”，以下按需求聚集度与关联开发活动筛选。

### 插件连接应用：从推荐到可用，仍有流程断点
[Issue #212844](https://github.com/openclaw/openclaw/issues/212844)

用户希望连接 Gmail 等应用时，不必离开聊天完成一系列割裂步骤。已有三项相关工作：

- [PR #212869](https://github.com/openclaw/openclaw/pull/212869)：插件真正就绪后继续聊天，避免仍需 MCP 登录时过早推进。
- [PR #212877](https://github.com/openclaw/openclaw/pull/212877)：允许插件发现并调用其自身 OAuth MCP 工具。
- [PR #212892](https://github.com/openclaw/openclaw/pull/212892)：改善推荐卡片的布局。

**背后诉求：**用户要的是“完成连接并继续办事”，而不只是“安装成功”。

### 执行审批：明确授权后仍反复被打断
[Issue #212881](https://github.com/openclaw/openclaw/issues/212881) · [Issue #212880](https://github.com/openclaw/openclaw/issues/212880)

同一用户报告 Discord 审批卡缺少“始终允许”，以及 macOS node-host 的手写 `argPattern` 白名单不匹配。

**背后诉求：**保留安全控制的同时，让长期授权具有可预测性。前者仍需补充信息，所给明细中均未见明确修复 PR。

### 插件上下文应当“一次性附带”，而不是长期残留
[Issue #212867](https://github.com/openclaw/openclaw/issues/212867) · [PR #212865](https://github.com/openclaw/openclaw/pull/212865)

用户希望插件页面引用仅附带到下一条消息，而非持续影响整段对话。该需求已转化为 PR，但涉及会话状态兼容性，且仍待作者处理。

## 4. Bug 与稳定性

以下优先级以原始标签为准；同级内按潜在影响排序。安全相关 PR 不代表已确认发生攻击或数据泄露。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **P1** | [#212891：Zalo 轮询模式无法及时响应 `/stop`](https://github.com/openclaw/openclaw/issues/212891)。运行期间的停止消息要等轮次结束才被读取，影响人工中断能力。 | 已有源码复现、可进入修复队列；明细未见 fix PR。 |
| **P2／安全** | [PR #212886：记忆提升写入可能穿透 `MEMORY.md` 符号链接](https://github.com/openclaw/openclaw/pull/212886)，涉及本地写入边界与写入过程中的链接替换。 | 修复 PR 开放，待作者处理；带兼容性风险标签。 |
| **P2／安全** | [PR #212854：Discord 语音与文字工具策略不一致](https://github.com/openclaw/openclaw/pull/212854)。语音轮次缺少完整身份与频道上下文，可能导致同一限制产生不同结果。 | 修复 PR 开放，待维护者审阅。 |
| **P2／消息与状态** | [#212861：Slack 群组私信中的进度帖回复被路由到新会话](https://github.com/openclaw/openclaw/issues/212861)，并可能请求删除已有回复的父帖。 | 已有开放修复 [PR #212894](https://github.com/openclaw/openclaw/pull/212894)。 |
| **P2／重复执行** | [#212879：重新启用过期单次任务会再次运行命令](https://github.com/openclaw/openclaw/issues/212879)，此前手动运行已被禁用操作停止。 | 已有 [PR #212884](https://github.com/openclaw/openclaw/pull/212884)，待维护者审阅。 |
| **P2／网络兼容** | [#212888：fake-IP 路由环境下 `web_fetch` HTTPS 握手失败](https://github.com/openclaw/openclaw/issues/212888)，报 `ERR_SSL_BAD_ECPOINT`。 | 明细未见 fix PR；影响范围需结合网络环境继续确认。 |
| **P2／更新可靠性** | [#212874：Windows 更新命令退出码为 0，但 CLI 版本未变化](https://github.com/openclaw/openclaw/issues/212874)。 | 待维护者审阅及产品决策，未见 fix PR。报告中提到的版本号不构成本日发布证据。 |
| **P2／工具输出正确性** | [#212872：抓取代码内含三个反引号时破坏 Python 缩进](https://github.com/openclaw/openclaw/issues/212872)，可能使示例无法运行。 | 已有开放修复 [PR #212887](https://github.com/openclaw/openclaw/pull/212887)。 |
| **P2／桌面状态** | [#212878：Linux Quick Chat 断线期间任务静默完成后仍显示 Interrupted](https://github.com/openclaw/openclaw/issues/212878)。 | 已复现、可进入修复队列；未见 fix PR。 |
| **P2／测试可信度** | [#212846：图像上下颜色颠倒仍通过 QA](https://github.com/openclaw/openclaw/issues/212846)，暴露断言仅检查颜色出现、未检查空间关系的问题。 | 未见 fix PR，值得优先补强测试。 |

另外，界面一致性问题已有较快响应：

- 搜索索引完整却持续警告结果不全：[Issue #212895](https://github.com/openclaw/openclaw/issues/212895) → [PR #212896](https://github.com/openclaw/openclaw/pull/212896)。
- 打开分页之外的固定 Dashboard 后仍显示新会话界面：[Issue #212849](https://github.com/openclaw/openclaw/issues/212849) → [PR #212875](https://github.com/openclaw/openclaw/pull/212875)。
- Kilo 刷新期间短暂丢失 pending 状态：[Issue #212885](https://github.com/openclaw/openclaw/issues/212885) → [PR #212893](https://github.com/openclaw/openclaw/pull/212893)。

## 5. 功能请求与路线图信号

| 方向 | 当前证据 | 下一版本判断 |
|---|---|---|
| **聊天内完成插件连接闭环** | [#212844](https://github.com/openclaw/openclaw/issues/212844) 已拆分为安装后续聊、OAuth MCP 调用、卡片布局等 PR。 | 开发信号最明确；但涉及授权与兼容性审查，不能承诺整套流程一次交付。 |
| **插件上下文仅用于下一条消息** | [PR #212865](https://github.com/openclaw/openclaw/pull/212865) 已实现提案，仍待作者处理。 | 有进入后续版本的基础，但须先解决会话语义与兼容性问题。 |
| **宿主机命令资源治理** | [Issue #212851](https://github.com/openclaw/openclaw/issues/212851) 请求超时硬上限、无输出超时及可选 CPU/资源限制。 | 当前待产品决策、未见实现 PR，更接近路线图需求。 |
| **受邀用户自主创建自动化** | [PR #212857](https://github.com/openclaw/openclaw/pull/212857) 修正已授予自动化权限的用户仍无法调度任务的问题。 | 已进入维护者审阅，近期落地信号较强，但涉及安全边界。 |

## 6. 用户反馈摘要

> 快照未包含评论正文，无法真实提炼“评论中的观点”或满意度变化。以下仅依据 Issue 描述归纳，不构造用户引语。

- **运行控制必须可信。**Zalo 的停止失效与单次任务重复执行说明，用户关心的不仅是任务能否运行，更是能否及时停止、是否会再次执行。[#212891](https://github.com/openclaw/openclaw/issues/212891) · [#212879](https://github.com/openclaw/openclaw/issues/212879)
- **系统提示必须对应真实结果。**更新成功但版本未变化、任务完成却仍显示中断，都会增加用户核验成本。[#212874](https://github.com/openclaw/openclaw/issues/212874) · [#212878](https://github.com/openclaw/openclaw/issues/212878)
- **实际部署环境复杂。**分离的 Ollama 视觉服务、fake-IP 网络及 macOS node-host 白名单，体现出自托管与跨平台适配的持续压力。[#212856](https://github.com/openclaw/openclaw/issues/212856) · [#212888](https://github.com/openclaw/openclaw/issues/212888) · [#212880](https://github.com/openclaw/openclaw/issues/212880)
- **缺乏可量化的正面反馈。**Issue 关闭可说明流程推进，但不能据此推断用户已验证修复或表示满意。

## 7. 待处理积压与维护者关注项

**本次快照不足以识别“长期未响应”积压。**所展示条目大多创建于 12 月 5 日，少量 PR 创建于前一天；缺少更长时间的等待记录。以下是当前需要关注的队列，而非已证实的长期积压：

1. **优先处理人工停止与执行边界。**P1 的 [Zalo `/stop` 问题 #212891](https://github.com/openclaw/openclaw/issues/212891) 尚未见 fix PR；[执行资源上限需求 #212851](https://github.com/openclaw/openclaw/issues/212851) 则需要产品层面明确治理策略。
2. **集中审阅安全敏感改动。**[记忆符号链接 #212886](https://github.com/openclaw/openclaw/pull/212886)、[Discord 语音策略 #212854](https://github.com/openclaw/openclaw/pull/212854)、[插件 OAuth MCP 隔离 #212877](https://github.com/openclaw/openclaw/pull/212877) 分别涉及文件、身份和插件权限边界。
3. **明确更新成功的验收标准。**[Windows 更新问题 #212874](https://github.com/openclaw/openclaw/issues/212874) 需要区分安装完成、CLI 生效与 Gateway 重启，避免成功提示与实际状态脱节。
4. **补齐关闭后的验证链路。**[节点握手问题 #212852](https://github.com/openclaw/openclaw/issues/212852) 与 [Ollama 认证问题 #212856](https://github.com/openclaw/openclaw/issues/212856) 应核验关联 PR、合并提交和首次包含修复的版本。

**健康度结论：**OpenClaw 今日呈现较强的问题发现、复现与补丁产出能力；主要压力在安全敏感审查、状态机边界和修复交付确认。下一阶段最值得观察的不是 PR 数量继续增长，而是关键补丁能否完成审查、用户复验并进入可追踪的发布版本。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-05｜统计窗口：过去 24 小时**

> **口径说明：**以下基于所提供快照，不代表对仓库的实时核验。Issue、PR 数均指窗口内更新数量，而非全部新增或累计规模；PR 关闭不等于合并。“无活动”仅描述当日窗口，不能推断项目停滞或成熟度不足。

## 1. 生态全景

本次覆盖的 **13 个项目共记录 27 条 Issue 更新、90 条 PR 更新**，活动集中于 OpenClaw、Hermes Agent 和 ZeroClaw，其余 10 个项目未记录活动。活跃项目的工作重点明显偏向**会话恢复、状态一致性、权限边界及部署可靠性**，而非大规模扩展新功能。插件生态正在从“能够接入”转向“授权流程完整、来源可信、失败可诊断”，显示工程治理与功能扩张并行推进。三个活跃项目均无新版本发布，且多数关键改动仍待审，因此今日反映的是开发投入与问题收敛方向，而非同等规模的已交付成果。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 当日健康度与阶段判断 |
|---|---:|---:|---|---|
| **OpenClaw** | **18** | **62** | 无新版本 | 补丁产出活跃；46 条 PR 待合并，安全审查、状态机边界与交付验证是主要压力 |
| **Hermes Agent** | **9** | **25** | 无新版本 | 桌面与 Gateway 并行修整；19 条 PR 待合并，核心交互和恢复能力仍需收敛 |
| **ZeroClaw** | **0** | **3** | 无新版本 | 3 条 PR 均待合并；以会话基础设施重构为主，需关注两项 XL 改动的验证 |
| NanoBot | 0 | 0 | 未记录发布活动 | 当日无活动，健康度无法据此判断 |
| PicoClaw | 0 | 0 | 未记录发布活动 | 同上 |
| NanoClaw | 0 | 0 | 未记录发布活动 | 同上 |
| NullClaw | 0 | 0 | 未记录发布活动 | 同上 |
| IronClaw | 0 | 0 | 未记录发布活动 | 同上 |
| LobsterAI | 0 | 0 | 未记录发布活动 | 同上 |
| TinyClaw | 0 | 0 | 未记录发布活动 | 同上 |
| Moltis | 0 | 0 | 未记录发布活动 | 同上 |
| CoPaw | 0 | 0 | 未记录发布活动 | 同上 |
| ZeptoClaw | 0 | 0 | 未记录发布活动 | 同上 |
| **合计** | **27** | **90** | 活跃项目均未发布 | 活动集中，但可确认交付有限 |

**集中度：**OpenClaw 占本次样本约 **69% 的 PR 更新、67% 的 Issue 更新**；与 Hermes Agent 合计占约 **97% 的 PR 更新**。这是当日活动分布，不是生态市场份额或社区人数分布。

## 3. OpenClaw 在生态中的定位

### 相对优势：复杂场景覆盖广，问题到补丁的关联较清晰

- **集成与运行场景广。**当日问题覆盖 Slack、Discord、Zalo、Ollama、桌面端、宿主机执行及自动化调度，表明维护工作涉及较多真实部署边界。
- **需求拆解较具体。**聊天内连接应用已拆分为安装后续聊、OAuth MCP 调用和推荐卡片等配套工作，体现出围绕完整使用流程推进的能力。
- **问题修复响应信号较强。**Slack 路由、单次任务重复执行、工具输出格式等均出现关联修复 PR，但尚不能据此计算响应时长或确认修复有效。

### 技术路线差异

| 对比对象 | OpenClaw 当日侧重 | 对方当日侧重 |
|---|---|---|
| Hermes Agent | 多渠道任务执行、插件授权闭环、工具策略和执行边界 | 桌面交互、测试环境、Gateway 运维及插件目录治理 |
| ZeroClaw | 面向具体用户场景修复会话、消息和权限问题 | 会话来源、历史 authority、配置快照与资源生命周期整合 |

这反映的是**当天工作的重心差异**，并不意味着其他项目缺少相应能力。

### 社区规模：只能比较活动量，不能比较真实人数

OpenClaw 的 PR 更新量约为 Hermes Agent 的 **2.5 倍**，Issue 更新量为 **2 倍**，是本次样本中最活跃的项目。但缺少独立贡献者数、活跃用户数、有效评论量及长期趋势，**不能据此认定其社区人数最大或增长最快**。更大的待审队列也不自动等于维护效率更高。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与差异 |
|---|---|---|
| **会话连续性与上下文一致性** | OpenClaw、Hermes、ZeroClaw | OpenClaw 修复重启后的中断轮次和 Slack 会话路由；Hermes 处理重启后无限暂停、压缩标记误入对话；ZeroClaw 推进来源传递与历史访问整合 |
| **状态可观测性与可诊断性** | 三者 | OpenClaw 存在“更新成功但版本未变”“任务完成仍显示中断”；Hermes 存在任务结束仍忙碌；ZeroClaw 拟提示 SOP 已定义但未启用 |
| **插件生态与信任治理** | OpenClaw、Hermes | 前者聚焦安装、OAuth 授权与继续执行的闭环；后者聚焦记忆插件接入、版本固定和 verified/official 等级审批 |
| **权限、审批与人工控制** | OpenClaw、Hermes | OpenClaw 关注停止指令、长期授权、工具策略与文件写入边界；Hermes 出现跨 Profile 调度授权、技能写入待审批需求 |
| **跨平台部署与更新可靠性** | OpenClaw、Hermes | 覆盖 Windows 更新、Gateway 重启、Docker 依赖、Linux 桌面及自托管模型认证 |
| **质量保障与回归验证** | OpenClaw、Hermes | OpenClaw 暴露图像 QA 断言不足；Hermes 集中修复桌面测试环境，说明测试本身也需验证有效性 |

**共同逻辑：**智能体不仅要“能做事”，还必须知道自己处于什么状态、获得了什么权限，以及中断后如何恢复。

## 5. 差异化定位分析

以下仅依据当日变更推断，不作为完整产品定位。

| 维度 | OpenClaw | Hermes Agent | ZeroClaw |
|---|---|---|---|
| **功能侧重** | 多渠道执行、插件连接、多智能体协作可见性 | 桌面体验、Gateway 运维、技能与记忆插件 | 会话上下文、历史 authority、SOP 诊断 |
| **体现出的用户场景** | 通过聊天连接应用、调度任务和控制宿主机 | 桌面与消息平台并用、多 Profile、技能管理 | 通过 daemon、CLI、ACP、worker 运行与集成 |
| **架构关注点** | Gateway、消息路由、插件权限、节点执行与恢复 | 桌面测试体系、Gateway 状态、上下文压缩及插件目录治理 | 内核端口适配、异步边界来源传递、配置快照和 turn lease |
| **主要验证重点** | 渠道策略一致性、停止能力、授权与写入边界 | 输入阅读体验、重启恢复、更新路径及附件传输 | 大规模重构的生命周期与上下文一致性 |

其余 10 个项目缺少当日变更信息，**不宜根据名称或“零活动”推断功能、目标用户或架构优劣**。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活动量、广范围质量收敛：OpenClaw。**功能推进与稳定性修复并行，重点观察待审补丁能否完成验证并进入版本。
- **活跃迭代、桌面与运维质量巩固：Hermes Agent。**桌面重设计后的回归、测试环境修复与 Gateway 恢复问题较集中。
- **较低更新量、底层架构整合：ZeroClaw。**仅 3 条 PR，但两项为 XL；不能仅凭数量低估改动规模，也不能据此判断社区活跃程度。
- **单日观察不足：其余 10 个项目。**需要更长窗口才能区分发布周期、维护节奏与潜在停滞。

### 热度与成熟度的判断边界

现有 Issue 评论和点赞极少，PR 评论数缺失，因此**可以比较开发活动，不能可靠比较讨论热度**。同时，没有足够的合并时长、回归率、发布频率和用户复验数据，无法给出可信的整体成熟度排名。

对选型而言，应优先查看：**关键故障是否有恢复路径、修复是否进入明确版本、安全边界是否有测试、升级结果是否可验证**，而非单看 PR 数量。

## 7. 值得关注的趋势信号

### ① “可恢复”正成为自主执行的核心验收项
OpenClaw 的中断轮次恢复与 Hermes 的重启后无限暂停，说明长期运行助手的故障恢复直接影响可用性。

**开发参考：**将重启、断网、中断与重试纳入端到端测试，明确哪些操作可以重放、哪些必须人工确认，避免重复执行副作用。

### ② 状态正确性本身就是产品能力
“忙碌”“完成”“中断”“更新成功”与实际结果不一致，会迫使用户反复核验；ZeroClaw 的 SOP 告警则体现了配置解释能力的重要性。

**开发参考：**让界面状态、API 状态与实际执行结果采用一致的状态定义，并为失败提供可操作的诊断信息。

### ③ 插件竞争从数量转向接入完成率与可信度
OpenClaw 推进聊天内授权闭环，Hermes 推进可信等级门禁，代表两种互补要求：**容易用起来，也能判断是否值得信任**。

**开发参考：**把安装、认证、权限校验、首次调用和失败恢复视为一个流程，而不是若干独立按钮。

### ④ 自主性越强，人工控制越不能模糊
停止失效、单次任务重复执行、授权反复弹出与技能写入审批需求，共同指向可预测的控制机制。

**开发参考：**优先明确取消语义、授权范围、执行超时与审计记录；被策略拦截的操作应提供安全的后续处理路径。

### ⑤ 测试通过不等于用户任务正确
图像 QA 未检查空间关系、桌面测试缺少正确运行环境，暴露出断言质量与环境真实性的双重问题。

**开发参考：**围绕任务结果建立验收测试，而不仅检查“调用成功”或“内容出现”；对消息渠道、桌面输入和重启恢复保留真实环境回归。

---

**综合判断：**今日最明确的生态信号不是新功能爆发，而是活跃项目正在补齐“长期运行、权限可控、状态可信”的工程基础。技术决策者应重点追踪关键修复的**合并—测试—发布—用户复验**闭环，而不是把开发活动量直接视为可用性或成熟度。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-05｜统计窗口：过去 24 小时**

> 数据口径：本日报依据提供的 9 条 Issue 和 20 条 PR 明细撰写；PR 更新总量为 25 条，其余 5 条未提供明细。`CLOSED` 不等于已合并；PR 评论数为 `undefined`，不能据此判断讨论热度。

## 1. 今日速览

今日共有 **9 条 Issue 更新、25 条 PR 更新**，其中 8 条 Issue 仍开放、19 条 PR 待合并，项目开发活动较密集，但交付效果仍需结合后续合并与测试结果判断。工作重点明显偏向**桌面重设计后的体验与测试修复、Gateway 更新和会话恢复可靠性**，而非大规模新增功能，代表条目包括 [#164399](https://github.com/NousResearch/hermes-agent/issues/164399)、[#164405](https://github.com/NousResearch/hermes-agent/issues/164405) 和 [#164403](https://github.com/NousResearch/hermes-agent/pull/164403)。生态侧继续推进记忆插件接入与目录可信度治理，见 [#164420](https://github.com/NousResearch/hermes-agent/pull/164420)、[#164397](https://github.com/NousResearch/hermes-agent/pull/164397)。**今日无新版本发布**；整体呈现“迭代活跃、稳定性收敛压力仍在”的状态。

## 2. 项目进展

### 已关闭的重要 PR：以测试环境修复为主

| 条目 | 推进内容 | 状态解读 |
|---|---|---|
| [#164404：7 组桌面 DOM 测试切回 jsdom](https://github.com/NousResearch/hermes-agent/pull/164404) | 针对桌面测试缺失浏览器环境导致的 24 项失败，恢复所需的模拟浏览器环境。 | **已关闭，未确认合并**；属于开发流水线修复，不是直接面向用户的功能交付。 |
| [#164409：4 组 ui-node 测试使用 jsdom](https://github.com/NousResearch/hermes-agent/pull/164409) | 处理 `window/document` 缺失，以及异常测试对共享 worker 的连带影响。 | **已关闭，未确认合并**；与上一项同属桌面测试环境修复，不能据此断言主分支 CI 已恢复。 |
| [#164398：可信插件等级门禁探针](https://github.com/NousResearch/hermes-agent/pull/164398) | 使用虚假 verified 条目验证门禁能否阻断。 | **已关闭**；描述明确为“不合并”的测试探针，不计为功能落地。 |

**进展判断：**已展示的关闭 PR 主要围绕质量保障。更新恢复、附件传输、技能审计和插件治理等重要改动仍处于开放状态，因此今天更像是**集中提交修复与补齐工程保障**，而不是已完成一轮可确认的功能交付。

## 3. 社区热点

现有数据不足以给出可靠的“讨论热度榜”：Issue 仅 [#164416](https://github.com/NousResearch/hermes-agent/issues/164416) 有 1 条评论，其余均为 0；所有条目 👍 均为 0，PR 评论数缺失。以下按问题集中度和影响范围归纳热点，**不代表互动量排名**。

- **Gateway 的状态可信度与重启连续性。**  
  [#164416](https://github.com/NousResearch/hermes-agent/issues/164416) 报告任务结束后仍显示忙碌；[#164405](https://github.com/NousResearch/hermes-agent/issues/164405) 则指出重启中断执行后，会话可能一直暂停。背后的共同诉求是：长期运行的个人助手需要准确呈现状态，并能在服务重启后恢复可用。

- **桌面重设计进入细节与回归收敛阶段。**  
  输入法预编辑与占位文字重叠、状态栏遮挡消息、标签栏密度不统一分别见 [#164399](https://github.com/NousResearch/hermes-agent/issues/164399)、[#164417](https://github.com/NousResearch/hermes-agent/issues/164417)、[#164402](https://github.com/NousResearch/hermes-agent/issues/164402)。需求重点不是“更多界面元素”，而是输入、阅读和布局的一致可靠。

- **插件生态扩张伴随信任治理。**  
  本地 SQLite 记忆提供商 Teresis 的目录接入 [#164420](https://github.com/NousResearch/hermes-agent/pull/164420)，与 verified/official 等级审批门禁 [#164397](https://github.com/NousResearch/hermes-agent/pull/164397) 同时推进，说明插件可选性与可信标识管理正在并行建设。

## 4. Bug 与稳定性

以下按已标注优先级及实际影响排序；“未见 fix PR”仅指本次提供的数据中未发现。

### P2：优先关注会话可用性与核心交互

| 问题 | 影响与状态 | Fix PR |
|---|---|---|
| [#164405：Gateway 重启后会话无限暂停](https://github.com/NousResearch/hermes-agent/issues/164405) | 执行中的用户回合被中断后，`unknown_execution` 防护使输入队列暂停，需要 `/discard` 或 CLI 操作；影响 Discord 等消息平台的持续使用。**开放**。 | 未见对应 PR |
| [#164399：桌面 IME 预编辑文字重叠](https://github.com/NousResearch/hermes-agent/issues/164399) | 占位提示未及时消失，影响中文等输入法的输入可读性。**开放**。 | 未见对应 PR |
| [#164417：状态栏遮挡末尾消息或工具调用](https://github.com/NousResearch/hermes-agent/issues/164417) | Subagents、Background 状态栏叠加时裁切聊天底部内容。**开放**。 | 未见对应 PR |
| [#164416：任务结束后 Gateway 仍显示忙碌](https://github.com/NousResearch/hermes-agent/issues/164416) | `/api/status`、`gateway_state.json` 与实时控制查询不一致，削弱监控可信度。**已关闭**。 | 未提供关联修复，不能确认关闭原因 |

### 已有开放修复 PR 的重点问题

- **更新与部署可靠性：**  
  [#164403](https://github.com/NousResearch/hermes-agent/pull/164403) 修正更新后裸 Gateway 的重放启动目录；[#164419](https://github.com/NousResearch/hermes-agent/pull/164419) 避免把 dashboard/serve 服务误当成应出现在 fleet 检查中的 Gateway；[#164408](https://github.com/NousResearch/hermes-agent/pull/164408) 将锁定版本的 pnpm 放入 Docker 运行时镜像，处理镜像自检缺依赖问题。**均待合并**。

- **上下文压缩正确性：**  
  [#164415](https://github.com/NousResearch/hermes-agent/pull/164415) 修复回合间压缩产生的内部标记被显示、并被模型当作用户消息的问题；[#164418](https://github.com/NousResearch/hermes-agent/pull/164418) 拟将 Codex 目录不可达时 GPT-6.1 Sol 的内置窗口回退值从 272K 调整为 PR 所述的 500K，以避免过早压缩。**均待合并**。

- **进程与开发环境：**  
  [#164412](https://github.com/NousResearch/hermes-agent/pull/164412) 处理 scratch 清理子进程残留为僵尸进程；[#164406](https://github.com/NousResearch/hermes-agent/pull/164406) 修复 worktree 下桌面 pre-push 检查的 `ENOBUFS` 失败。**均为 P2、待合并**。

- **消息平台附件可靠性：**  
  [#164396](https://github.com/NousResearch/hermes-agent/pull/164396) 为 Discord 上传中途断连增加重试；[#164407](https://github.com/NousResearch/hermes-agent/pull/164407) 让 Slack/Discord 超限附件不再对 Agent“静默消失”，而是提供明确提示。**均待合并**。

### P3：体验与边界条件

- [#164402](https://github.com/NousResearch/hermes-agent/issues/164402)：分屏标签栏 28px、非分屏聊天栏 48px，布局密度不一致；**未见对应修复 PR**。
- [#164411](https://github.com/NousResearch/hermes-agent/pull/164411)：Windows 更新进程 PID 被复用时，更新标记可能未清除；**已有开放修复 PR**。
- [#164414](https://github.com/NousResearch/hermes-agent/pull/164414)：将桌面占位示例轮换从 3.2 秒放慢至 9.6 秒；属于降低视觉干扰的调整，**不能视为 IME 重叠问题的修复**。

## 5. 功能请求与路线图信号

| 方向 | 需求与价值 | 近期落地信号 |
|---|---|---|
| 跨 Profile 调度管理 | [#164393](https://github.com/NousResearch/hermes-agent/issues/164393)：经授权列出、暂停和恢复其他 Profile 的定时任务，支持“协调者 Profile”场景。 | 未见实现 PR，仍是需求信号。 |
| 外部内容接触记录 | [#164392](https://github.com/NousResearch/hermes-agent/issues/164392)：在会话层记录读取过外部内容，并跨压缩保留、供插件和记忆使用。 | 涉及会话、压缩与安全边界，未见实现 PR。 |
| 技能写入审批暂存 | [#164391](https://github.com/NousResearch/hermes-agent/issues/164391)：写入被锁或策略拒绝后保留为待审批提案，避免经验丢失。 | 未见直接实现；[#164400](https://github.com/NousResearch/hermes-agent/pull/164400) 的审计结果持久化属于相邻治理改进，并非该功能实现。 |
| Windows 原生 xurl 技能 | [#164394](https://github.com/NousResearch/hermes-agent/issues/164394)：补齐平台支持，减少用户在技能体系外自行下载二进制的需要。 | 先前方案曾关闭未合并，本批次无新实现 PR。 |
| iMessage 轻量反馈 | [#164401](https://github.com/NousResearch/hermes-agent/pull/164401)：让 Agent 接收用户对其消息的 BlueBubbles tapback，支持更自然的确认交互。 | 已有开放 PR，比纯需求更接近交付。 |
| 记忆插件与目录治理 | [#164420](https://github.com/NousResearch/hermes-agent/pull/164420) 接入 Teresis；[#164413](https://github.com/NousResearch/hermes-agent/pull/164413) 更新 Qdrant 插件固定提交；[#164397](https://github.com/NousResearch/hermes-agent/pull/164397) 收紧可信等级审批。 | 均已有 PR，但不能据此承诺进入下一版本。 |

## 6. 用户反馈摘要

**未提供评论正文，因此以下来自 Issue 描述，而非评论内容或情绪统计。**

- **无人值守运维需要“状态准确、故障可恢复”。** NixOS/systemd 用户发现任务结束后状态仍忙碌；消息平台用户则遇到重启后必须手动解除暂停。两者都暴露出后台运行与用户可感知状态之间的落差。  
  来源：[#164416](https://github.com/NousResearch/hermes-agent/issues/164416)、[#164405](https://github.com/NousResearch/hermes-agent/issues/164405)。

- **桌面用户对基础输入和阅读体验更敏感。** IME 重叠与内容遮挡直接影响日常操作，优先级应高于纯视觉微调。  
  来源：[#164399](https://github.com/NousResearch/hermes-agent/issues/164399)、[#164417](https://github.com/NousResearch/hermes-agent/issues/164417)。

- **多 Profile、技能学习等进阶使用方式正在提出治理需求。** 用户既希望集中协调任务，也希望被策略拦截的学习成果不被直接丢弃，体现出“保留自动化能力，同时增加授权与审批”的诉求。  
  来源：[#164393](https://github.com/NousResearch/hermes-agent/issues/164393)、[#164391](https://github.com/NousResearch/hermes-agent/issues/164391)。

现有样本主要是缺陷和需求反馈，**不足以推断整体满意度**。

## 7. 待处理积压与维护提醒

本次展示条目均在当天创建，**无法识别长期未响应积压，也不能计算平均响应或关闭时长**。建议优先跟踪以下当日待办：

1. **先为会话暂停问题给出维护者回应与恢复指引。**  
   [#164405](https://github.com/NousResearch/hermes-agent/issues/164405) 影响消息平台持续可用性，当前 0 评论、未见对应修复。

2. **为桌面两项 P2 回归建立明确修复关联。**  
   [#164399](https://github.com/NousResearch/hermes-agent/issues/164399)、[#164417](https://github.com/NousResearch/hermes-agent/issues/164417) 均直接影响核心交互，当前未见 fix PR。

3. **核实已关闭测试修复的最终去向。**  
   对 [#164404](https://github.com/NousResearch/hermes-agent/pull/164404)、[#164409](https://github.com/NousResearch/hermes-agent/pull/164409) 应补充合并、替代或关闭原因，并以 CI 结果确认问题是否真正收敛。

4. **集中验证更新恢复与部署修复。**  
   [#164403](https://github.com/NousResearch/hermes-agent/pull/164403)、[#164419](https://github.com/NousResearch/hermes-agent/pull/164419)、[#164408](https://github.com/NousResearch/hermes-agent/pull/164408) 分别覆盖重启路径、健康检查与运行时依赖，适合纳入一轮升级回归验证。

**综合评估：开发活跃度较高，但稳定性仍处于收敛期。后续最值得观察的是会话恢复问题能否获得明确处理，以及当前开放修复能否转化为可验证、可发布的成果。**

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

过去24小时无活动。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-05**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> 本日报基于提供的过去 24 小时数据。PR 摘要存在截断，评论数未提供有效值；涉及实现细节、社区热度及后续发布的判断均以此为限。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **3 条 PR 更新，均为当日新建且仍待合并**，没有 Issue 更新、PR 合并/关闭或新版本发布。开发工作集中于 **会话来源传递、历史记录 authority 接入，以及 SOP 运行时配置告警**，以内部架构和运维可观测性改进为主。按本次更新数量看，项目有持续开发活动，但今日尚无已合并成果可计入主线交付。社区反馈和评审活跃度暂无法判断：没有 Issue 样本，3 条 PR 的评论数均缺失、👍 均为 0。  
相关：[项目仓库](https://github.com/zeroclaw-labs/zeroclaw) · [今日 PR](https://github.com/zeroclaw-labs/zeroclaw/pulls)

## 2. 项目进展

**今日没有已合并或关闭的重要 PR。** 以下进展均处于提案与待审阶段，不能视为已发布能力。

| PR | 主要进展 | 意义与当前边界 |
|---|---|---|
| [#13074 — 将 live agent admission 适配到 history authority](https://github.com/zeroclaw-labs/zeroclaw/pull/13074) | 新增 `live_config_authority/history.rs` 适配层，将现有 agent admission 接入内核的 history authority 端口；摘要还提及释放活动 turn lease 和准入时配置快照。 | 推进会话历史访问与运行时资源生命周期的架构整合。释放逻辑的完整触发条件未在摘要中展示，需要结合完整 diff 审查。**状态：OPEN，size:XL。** |
| [#13073 — 在 ACP 与独立 worker 中传递会话来源](https://github.com/zeroclaw-labs/zeroclaw/pull/13073) | 将 gateway 中由 generation 持有的 session source，跨两处 spawn 边界传递至 ACP 请求处理器和分离的 prompt worker；并将独立 ACP、CLI 来源绑定至现有 live configuration。 | 目标是让会话来源与配置上下文在异步执行路径中保持一致。是否修复了已发生的用户问题，现有数据未说明。**状态：OPEN，size:XL。** |
| [#13072 — SOP 已定义但运行时禁用时发出警告](https://github.com/zeroclaw-labs/zeroclaw/pull/13072) | 当 `SopConfig::runtime_enabled()` 为 false，且解析出的 SOP 目录含至少一个带 `SOP.toml` 的目录时，为 daemon 和 `channel start` 增加告警。 | 提升“已配置 SOP、但运行时未启用”场景的可诊断性；这不是自动启用 SOP 的功能。**状态：OPEN，size:M。** |

**整体推进评估：** 今日新增了两项会话架构重构提案和一项配置诊断修复，方向清晰，但主线实际交付增量仍为零。下一步主要取决于评审、测试及合并进度。

## 3. 社区热点

**无法按讨论热度排序。** 三条 PR 的评论数均显示为 `undefined`，不能等同于零评论；已知 👍 均为 0，因此也没有明显的反应热度差异。

按技术议题，可关注两个主题：

- **会话上下文与历史访问的一致性。** 同一作者 NiuBlibing 提交了 [#13073](https://github.com/zeroclaw-labs/zeroclaw/pull/13073) 和 [#13074](https://github.com/zeroclaw-labs/zeroclaw/pull/13074)，分别覆盖执行边界上的来源传递，以及历史 authority 的适配。两者体现了会话基础设施整合方向，但尚不能确认是否存在合并依赖。
- **配置状态的可解释性。** joalvaradon 提交的 [#13072](https://github.com/zeroclaw-labs/zeroclaw/pull/13072) 针对 SOP 定义与运行时开关不一致的情况补充提示，反映出减少“配置存在却不生效”排查成本的工程诉求；暂无用户评论可验证其影响范围。

## 4. Bug 与稳定性

今日没有新增 Bug Issue，也没有崩溃、数据丢失或明确回归报告。现有数据中可识别的稳定性相关事项如下：

| 严重程度 | 问题或风险 | 修复状态 |
|---|---|---|
| **较低：配置诊断缺口** | SOP 定义已存在，但运行时禁用，可能使使用者难以发现 SOP 未执行的原因；数据未显示崩溃或数据损坏。 | 已有待合并 fix PR：[ #13072](https://github.com/zeroclaw-labs/zeroclaw/pull/13072)。拟通过告警改善诊断，不改变启用状态。 |
| **未定级：重构验证关注项，非已确认 Bug** | 会话来源跨异步边界传递，以及 turn lease、配置快照生命周期调整，涉及运行时上下文管理，值得重点回归验证。 | 相关重构尚未合并：[ #13073](https://github.com/zeroclaw-labs/zeroclaw/pull/13073)、[#13074](https://github.com/zeroclaw-labs/zeroclaw/pull/13074)。不能据此断言当前版本存在故障。 |

## 5. 功能请求与路线图信号

今日没有用户提出的新功能 Issue，以下仅为从 PR 提炼的开发方向，**不构成官方路线图或下一版本承诺**：

- **继续整合会话基础设施。** [#13073](https://github.com/zeroclaw-labs/zeroclaw/pull/13073) 与 [#13074](https://github.com/zeroclaw-labs/zeroclaw/pull/13074) 指向来源传递、live configuration 和 history authority 之间的衔接，主要属于底层一致性建设，而非新增面向用户的功能。
- **改善运行配置反馈。** [#13072](https://github.com/zeroclaw-labs/zeroclaw/pull/13072) 范围相对聚焦，可作为后续版本的诊断体验改进候选；但目前没有里程碑、维护者批准或发布时间信息，无法判断是否进入下一版本。

## 6. 用户反馈摘要

**今日没有可提炼的真实用户评论样本。** 提供的数据中无 Issue，PR 评论内容也未提供，因此无法可靠总结满意度、负面反馈或具体用户使用场景。  
数据入口：[Issues](https://github.com/zeroclaw-labs/zeroclaw/issues) · [Pull Requests](https://github.com/zeroclaw-labs/zeroclaw/pulls)

从 [#13072](https://github.com/zeroclaw-labs/zeroclaw/pull/13072) 的变更动机，只能识别出一个潜在排障场景：SOP 文件已部署，但运行时未启用。该判断来自开发提案，**不应表述为已获得用户反馈验证的痛点**。

## 7. 待处理积压

本次数据只包含当天创建的 3 条 PR，**无法识别长期未响应的重要积压，也不能据此判断仓库没有积压**。当前可提醒维护者关注的是新增待审工作：

- **两项 XL 会话重构：** 建议明确两者的依赖关系，并重点检查来源传递、异步 worker、配置快照和 turn lease 的生命周期测试。宽泛的组件标签不等于每个对应模块均有实质修改，影响面仍需以 diff 为准。  
  链接：[#13073](https://github.com/zeroclaw-labs/zeroclaw/pull/13073) · [#13074](https://github.com/zeroclaw-labs/zeroclaw/pull/13074)
- **SOP 告警修复：** 建议核验未设置或空 `sop.sops_dir` 时的默认路径、SOP 定义检测，以及 daemon 与 `channel start` 两条入口的行为一致性。  
  链接：[#13072](https://github.com/zeroclaw-labs/zeroclaw/pull/13072)

**项目健康度结论：** 今日呈现“有开发投入、无合并交付、社区信号不足”的状态。值得持续跟踪的是两项大规模重构的评审与验证进度；没有 Issue 更新或版本发布，本身不足以说明项目稳定性变好或变差。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*