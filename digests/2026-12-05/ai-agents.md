# OpenClaw 生态日报 2026-12-05

> Issues: 43 | PRs: 69 | 覆盖项目: 13 个 | 生成时间: 2026-12-05 09:25 UTC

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

> 数据范围：过去 24 小时，43 条 Issue 更新、69 条 PR 更新；PR 明细仅覆盖所提供的 30 条。PR 的 `CLOSED` 状态不等于已合并，本文统一称“已关闭”，不推定修复已进入主线。数据未提供评论正文，用户反馈依据 Issue 描述提炼。

## 1. 今日速览

今日 OpenClaw 保持较高开发活跃度：Issues 更新 **43 条**，其中新开/活跃 26 条、关闭 17 条；PR 更新 **69 条**，其中待合并 41 条、合并/关闭 28 条。工作重点集中在 **Gateway 生命周期、SQLite 状态一致性、消息交付以及权限边界**，更偏向可靠性加固而非新功能扩张。需要警惕的是，多项 P1 报告描述了“健康检查正常、内部任务已经停滞”的故障，另有一项 Windows 更新失败被标记为 P0，但仍待补充信息。当天没有新增 Release；虽然出现 2026.12.3 发布收尾相关 PR，但不能据此认定当天已正式发布。  
项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)

## 2. 项目进展

### 已关闭的重要 PR：交付可靠性与安全边界得到集中处理

| 方向 | 今日关闭的 PR | 推进内容与价值 |
|---|---|---|
| 父子会话协作 | [#212962](https://github.com/openclaw/openclaw/pull/212962) | 处理子会话读取命令日志时，父会话完成通知被取消的问题；对应 [Issue #212945](https://github.com/openclaw/openclaw/issues/212945) 也已关闭。 |
| 自动化消息交付 | [#213022](https://github.com/openclaw/openclaw/pull/213022) | 处理失败的一次性任务重新启用后，新回复被按旧时间判定为过期、无法送达的问题。 |
| 文件系统权限 | [#213017](https://github.com/openclaw/openclaw/pull/213017) | 将 Google Meet 工具导出路径约束到当前运行的文件系统策略内，补齐导出动作的权限检查。 |
| MCP 授权生命周期 | [#212994](https://github.com/openclaw/openclaw/pull/212994) | 让应用断开连接后，其未使用配对授权同步失效，避免授权生命周期长于连接生命周期。 |
| 聊天搜索 | [#212987](https://github.com/openclaw/openclaw/pull/212987) | 改善 PostgreSQL 聊天搜索预览，使消息末尾的文件名命中能够展示并供客户端定位。 |
| SQLite 测试基础 | [#212924](https://github.com/openclaw/openclaw/pull/212924) | 修复 schema 46 与最低读取版本相关测试夹具，恢复数据库兼容性验证。 |

**进展判断：**今日可见成果主要是消除边界场景中的消息丢失、权限遗漏与测试回归，属于基础可靠性的持续推进。不过，仍有后续数据库测试修复 PR 待处理，说明 schema 46 的回归清理尚未完全结束：[PR #213037](https://github.com/openclaw/openclaw/pull/213037)、[PR #213044](https://github.com/openclaw/openclaw/pull/213044)。

## 3. 社区热点

> 所有提供条目的 👍 均为 0；PR 评论数为 `undefined`，无法对 PR 讨论热度进行可靠排名。以下按已知 Issue 评论数与影响范围筛选。

| 热点 | 已知互动 | 背后的诉求 |
|---|---:|---|
| [#212972：SQLite 写入准入队列静默卡死](https://github.com/openclaw/openclaw/issues/212972) | **5 条评论**，为所给 Issue 中最高 | 用户需要的不只是进程存活，而是健康检查能够反映真实任务处理能力。 |
| [#212257：发布启动器环境变量泄漏](https://github.com/openclaw/openclaw/issues/212257) | **3 条评论**，已关闭 | 从 Homebrew/npm 切换至 releases 安装后，定时脚本仍调用旧包，暴露升级后运行来源不一致的问题。 |
| [#213039：跨 A2A peers 的有界会议](https://github.com/openclaw/openclaw/issues/213039) | **3 条评论** | 希望多智能体协作能够产出可归属的结果，同时保持 Gateway 信任域与私有会话隔离。 |
| [#212925：模型运行时发布死锁](https://github.com/openclaw/openclaw/issues/212925) | **2 条评论** | 凭据变更或模型刷新不应让服务永久停滞，尤其不能继续呈现健康状态。 |
| [#212905：模型降级链提前终止](https://github.com/openclaw/openclaw/issues/212905) | **2 条评论** | 用户希望配置的 fallback 链真正覆盖服务过载，而不是把错误运行误记为成功。 |

整体看，社区关注点集中在“**长时间运行是否可信、失败后是否能正确恢复**”，而不只是模型或工具数量。

## 4. Bug 与稳定性

### P0：更新阻断，需优先核实

- **Windows 更新失败：`candidate-state-snapshot`**  
  [Issue #212940](https://github.com/openclaw/openclaw/issues/212940) 标记为 **P0 / release blocker**，报告环境为 OpenClaw 2026.11.4、Windows x64、Node 24.22.1，通过 Gateway RPC 更新失败。目前仍为 `needs-info`，**所给数据未见对应 fix PR**。优先级很高，但影响范围和根因尚不能确认。

### P1：内部停滞、恢复失败与权限边界

| 问题 | 影响 | Fix PR 状态 |
|---|---|---|
| [#212972：SQLite 写入准入队列卡死](https://github.com/openclaw/openclaw/issues/212972) | 报告称启动约 25–30 秒后队列可能永久阻塞，`/readyz` 仍返回正常。 | **未见**；待维护者审核、补充信息。 |
| [#212925：prepared-model-runtime 死锁](https://github.com/openclaw/openclaw/issues/212925) | 凭据或模型刷新触发运行时发布停滞，健康端点仍正常；报告涉及 2026.12.1/12.2、Linux、Node 26。 | **未见针对该持久死锁的 PR**。 |
| [#212926：watchdog 永久锁定 `cleanup_pending`](https://github.com/openclaw/openclaw/issues/212926) | 大型 SQLite 库在异常退出后的完整性检查超过 300 秒，可能阻断后续会话处理。 | **未见**；待补充信息。 |
| [#213048：Discord 线程目的地策略检查不足](https://github.com/openclaw/openclaw/pull/213048) | PR 描述名义目标通过检查后，实际投递可能选择其他频道或线程，涉及权限边界。 | **修复 PR 已开，P1，尚未合并**。 |

前三项 P1 报告来自同一作者，且均需进一步核实；它们共同提示应加强“存活”与“可处理任务”的区分，但目前不能断言具有同一根因。

### P2：消息、会话与自动化正确性

- **模型 fallback 错误判定成功**：[Issue #212905](https://github.com/openclaw/openclaw/issues/212905)。过载错误可能终止剩余降级链；**未见 fix PR**，仍需现场复现。
- **优雅重启后重复执行已回答消息**：[Issue #213018](https://github.com/openclaw/openclaw/issues/213018)。涉及入站消息 claim 尚未落稳时收到 SIGTERM；**未见 fix PR**，应重点验证执行去重。
- **干净退出却缺少数据库 clean-close seal**：[Issue #212946](https://github.com/openclaw/openclaw/issues/212946)。提示退出码 0 不足以证明持久化收尾完整；**未见明确对应 fix PR**。
- **工具失败但 `agent exec` 返回 0**：[Issue #213028](https://github.com/openclaw/openclaw/issues/213028)。自动化可能误判成功；已有 [PR #213031](https://github.com/openclaw/openclaw/pull/213031)，但标记为**需要证明、存在兼容性风险**。
- **Wear OS 静默回复后无法发送下一条消息**：[Issue #212944](https://github.com/openclaw/openclaw/issues/212944)。已有 [PR #213042](https://github.com/openclaw/openclaw/pull/213042)，等待维护者审阅。
- **macOS 删除旧 Node 后 Gateway 无法启动**：[Issue #213021](https://github.com/openclaw/openclaw/issues/213021)。已有 [PR #213025](https://github.com/openclaw/openclaw/pull/213025)。
- **模型凭据变更导致聊天命令元数据读取失败**：[Issue #213029](https://github.com/openclaw/openclaw/issues/213029)。已有 [PR #213046](https://github.com/openclaw/openclaw/pull/213046)；它处理的是一次读取失败，**不是 #212925 的持久死锁修复**。

## 5. 功能请求与路线图信号

| 需求或方向 | 当前信号 | 近期判断 |
|---|---|---|
| 跨 A2A peers 的有界、纯文本会议 | [Issue #213039](https://github.com/openclaw/openclaw/issues/213039)，待产品决策，无对应 PR | 多智能体编排方向明确，但仍处于需求阶段，不能判断将进入下一版本。 |
| 插件跨会话 describe / abort / reset，以及发送者身份上下文 | [Issue #213020](https://github.com/openclaw/openclaw/issues/213020)，待产品与安全审核 | 扩展插件治理能力的同时扩大权限面，预计需要先明确授权模型。 |
| LXC 中保留 updater runtimes 的安全回收流程 | [Issue #213045](https://github.com/openclaw/openclaw/issues/213045)，暂无对应 PR | 体现容器化运维诉求；用户明确要求 fail-closed，而非绕过进程归属检查。 |
| 降低默认工作区上下文开销 | [PR #212958](https://github.com/openclaw/openclaw/pull/212958) 已开 | 已进入实现阶段，相比纯需求更接近可交付，但仍需评审。 |
| 用量分析和原生聊天性能优化 | [PR #213043](https://github.com/openclaw/openclaw/pull/213043)、[PR #213047](https://github.com/openclaw/openclaw/pull/213047) 已开 | 分别减少用量汇总查询处理开销、避免 iOS 历史消息重复扫描，属于增量优化候选。 |

发布工程方面，[2026.12.3 主线收尾 PR #212939](https://github.com/openclaw/openclaw/pull/212939) 与 [macOS appcast PR #212954](https://github.com/openclaw/openclaw/pull/212954) 均仍开放，表明发布配套工作在推进，**不构成当天新增 Release 的证据**。

## 6. 用户反馈摘要

由于没有评论正文，以下为报告中可直接识别的痛点，而非用户满意度统计：

- **“显示成功”不等于实际成功。** 健康检查正常但队列停滞、工具失败却返回退出码 0，都会使运维监控和自动化失去可信度。来源：[SQLite 队列报告](https://github.com/openclaw/openclaw/issues/212972)、[agent exec 报告](https://github.com/openclaw/openclaw/issues/213028)。
- **个人助手最关键的是结果真正送达。** 重启重复回答、父会话通知消失、提醒重新启用后没有收到回复，均直接损害长期任务的可预测性。来源：[重启重复执行](https://github.com/openclaw/openclaw/issues/213018)、[父会话通知](https://github.com/openclaw/openclaw/issues/212945)、[一次性任务交付](https://github.com/openclaw/openclaw/issues/213004)。
- **工具发现质量决定小模型是否能完成任务。** Qwen3:4b 能发现提醒工具，却持续构造错误参数直到超时；直接提供 schema 时则可成功，提示工具搜索后的 schema 传递值得检查。来源：[Issue #213038](https://github.com/openclaw/openclaw/issues/213038)。
- **成本统计需要覆盖完整工具循环。** `claude-cli` 报告称每轮仅持久化最终回复用量，遗漏中间调用，并重新提交了曾因陈旧而关闭的问题。来源：[Issue #213049](https://github.com/openclaw/openclaw/issues/213049)。

数据不足以支持“用户普遍满意”或“满意度下降”的结论。

## 7. 待处理积压与维护建议

**当前快照无法识别长期未响应条目**：可见 Issue/PR 大多在当天创建或更新，也没有维护者回复时间。以下应视为优先跟进队列，而非已证实的长期积压：

1. **优先补齐高危故障证据。** 对 Windows P0 更新失败及三项 P1 停滞报告收集日志、复现环境与状态转移信息，避免问题长期停在 `needs-info`。  
   链接：[P0 #212940](https://github.com/openclaw/openclaw/issues/212940)、[P1 #212972](https://github.com/openclaw/openclaw/issues/212972)、[#212925](https://github.com/openclaw/openclaw/issues/212925)、[#212926](https://github.com/openclaw/openclaw/issues/212926)。

2. **集中审阅安全边界修复与权限扩展提案。** Discord 实际投递目标检查是当前修复事项；插件跨会话控制则应先明确授权规则。  
   链接：[PR #213048](https://github.com/openclaw/openclaw/pull/213048)、[Issue #213020](https://github.com/openclaw/openclaw/issues/213020)。

3. **收敛 schema 46 测试修复，避免重复或遗漏。** 多个 PR 持续修复相同类别夹具，应统一检查清单与回归覆盖。  
   链接：[PR #212924](https://github.com/openclaw/openclaw/pull/212924)、[#213037](https://github.com/openclaw/openclaw/pull/213037)、[#213044](https://github.com/openclaw/openclaw/pull/213044)。

4. **重新评估因陈旧关闭、但仍被报告存在的问题。** `claude-cli` 用量遗漏已被重新提交，应确认旧问题的关闭原因与当前适用性，而非仅依赖陈旧状态。  
   链接：[Issue #213049](https://github.com/openclaw/openclaw/issues/213049)。

### 综合健康度判断

**活跃度较高，修复推进积极，但稳定性风险仍需重点观察。** 当日已关闭多项交付与安全相关 PR，同时 41 条待合并 PR 中仍有关键修复等待审阅。下一步最有价值的工作，是验证高优先级停滞报告、补齐关闭流程的持久化保证，并确认已关闭修复是否实际合并及进入可用版本。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2026-12-05｜统计窗口：过去 24 小时**

> **口径说明：**本文依据所提供的更新摘要，Issue、PR 数均为窗口内更新数量，不是仓库总存量；`CLOSED` 不等于已合并。OpenClaw、Hermes 的 PR 明细分别仅覆盖 30 条、20 条，因此技术主题分析存在样本限制。单日无活动不代表停止维护，健康度评价也不等同于长期成熟度评级。

## 1. 生态全景

本次覆盖的 **13 个项目中，5 个有可见活动**，合计 **63 条 Issue 更新、130 条 PR 更新**，未见新增 Release。OpenClaw 与 Hermes 合计贡献约 **98% 的 Issue 更新、92% 的 PR 更新**，是当天最主要的开发与反馈中心。技术重心明显落在长期运行可靠性、Gateway 执行统一、消息交付和权限治理，而非单纯增加模型与工具数量。较小项目则通过确定性自动化、资源边界控制和审批链路改造切入，呈现“大项目治理复杂系统、小项目聚焦具体问题”的格局。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 当日健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | **43** | **69** | 无新增 | 活跃度最高；可靠性与安全修复集中，但 P0 更新阻断、P1 停滞报告待核实 |
| **Hermes Agent** | **19** | **50** | 无新增 | 快速迭代；有明确合并成果，桌面、多 profile 与会话一致性压力较大 |
| **ZeroClaw** | 0 | **9** | 无新增 | 审批与安全改造集中；全部待合并，交付效果尚不可验证 |
| **NanoBot** | 1 | 1 | 无新增 | 小规模需求与性能优化活动；不足以判断长期维护质量 |
| **NanoClaw** | 0 | 1 | 无新增 | 聚焦 OpenCode 输出缓存边界；修复待审，缺少运行实测 |
| PicoClaw | 0 | 0 | 未见新增 | 窗口内无活动，无法据此判断健康度 |
| NullClaw | 0 | 0 | 未见新增 | 同上 |
| IronClaw | 0 | 0 | 未见新增 | 同上 |
| LobsterAI | 0 | 0 | 未见新增 | 同上 |
| TinyClaw | 0 | 0 | 未见新增 | 同上 |
| Moltis | 0 | 0 | 未见新增 | 同上 |
| CoPaw | 0 | 0 | 未见新增 | 同上 |
| ZeptoClaw | 0 | 0 | 未见新增 | 同上 |
| **合计** | **63** | **130** | **未见新增** | 活动高度集中，不能替代长期趋势判断 |

**交付状态值得单独看：**

- OpenClaw 的 69 条 PR 更新中，41 条待合并、28 条合并或关闭，**不能将后者全部视作已合并**。
- Hermes 的 50 条中，44 条待合并、6 条合并或关闭；其中 **#164247 已明确合并**，将独立聊天默认统一到 Gateway。
- ZeroClaw、NanoBot、NanoClaw 当天可见 PR 均为 OPEN，体现的是实现投入，而非已发布能力。

## 3. OpenClaw 在生态中的定位

### 优势：覆盖面广，复杂运行场景反馈更充分

OpenClaw 当日活动涉及 Gateway、SQLite、父子会话、定时任务、多消息通道、MCP 授权及桌面/移动客户端，体现出较广的系统覆盖面。相较聚焦单项改进的小项目，它的优势是能够暴露并处理跨模块、跨生命周期的边界问题，尤其适合评估复杂个人助手的工程化需求。

但这种覆盖面同时带来更高的一致性成本：**队列是否前进、退出是否完整落盘、消息是否重复或丢失、权限是否覆盖最终执行目标**，都已成为核心挑战。

### 技术路线：偏向长期运行助手的基础设施治理

| 对比对象 | OpenClaw 的相对侧重 | 对方当日路线特征 |
|---|---|---|
| **Hermes** | Gateway 生命周期、SQLite 状态、交付与权限一致性 | 聊天入口向 Gateway 收敛，叠加 Desktop/Portal 与多 profile 产品化 |
| **ZeroClaw** | 多模块运行与授权边界的综合治理 | 围绕审批持久化、操作者归属及审计关联进行纵向改造 |
| **NanoBot** | 复杂会话与自动化系统的可靠性 | 用户提出绕过 LLM 的确定性脚本执行需求 |
| **NanoClaw** | 系统级状态与交付正确性 | 聚焦 OpenCode 集成中的输出缓存与资源边界 |

### 社区规模：可确认“当日活动领先”，不能确认“社区总规模最大”

OpenClaw 当日 Issue、PR 更新分别约为 Hermes 的 **2.3 倍、1.4 倍**。但缺少贡献者数、活跃用户、下载量与长期数据，不能据此判断社区总规模。

讨论强度也应谨慎解读：OpenClaw 已知单条 Issue 最高 5 条评论，Hermes 为 3 条，PR 评论数据普遍缺失。因此，更准确的定位是：**本次样本中开发与问题反馈最集中的项目，而非已证实具有最大或最成熟社区。**

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与信号 |
|---|---|---|
| **健康检查应反映真实处理能力** | OpenClaw、Hermes、ZeroClaw | OpenClaw 报告健康端点正常但任务停滞；Hermes 出现后台正常、UI 离线或状态滞后；ZeroClaw 提议将镜像测试从 `/health` 延伸至 webhook 实际交互 |
| **消息交付与会话一致性** | OpenClaw、Hermes、ZeroClaw | OpenClaw 关注通知丢失、重启重复执行；Hermes 关注 Slack 重复回复、失效会话绑定；ZeroClaw 推进审批回复交付前捕获或持久化 |
| **权限与调用主体可追溯** | OpenClaw、Hermes、ZeroClaw | OpenClaw 涉及导出路径、MCP 授权和实际投递目标；Hermes 请求宿主确认的调用主体并改进插件审核；ZeroClaw 强化审批归属和敏感路径限制 |
| **长期任务可停止、可纠正、可恢复** | OpenClaw、Hermes | OpenClaw 关注 watchdog、异常退出与重启恢复；Hermes 提出 `/loop` 纠正投递、Cron 熔断及语音打断修复 |
| **控制不必要的资源与模型开销** | NanoBot、NanoClaw、OpenClaw | NanoBot 请求固定脚本不经过 LLM；NanoClaw 限制日志缓存；OpenClaw 提交减少默认上下文与查询开销的优化 |
| **交互性能与基础体验** | NanoBot、Hermes、OpenClaw | 分别涉及 WebUI 渲染、长草稿与桌面状态显示、iOS 历史消息扫描 |

这些方向的共同点是：**智能体的价值越来越取决于执行链路是否可信，而不只是模型能否生成正确答案。**

## 5. 差异化定位分析

以下定位依据当天可见工作推断，不是对项目完整能力的排名。

| 项目 | 功能侧重 | 更匹配的用户/场景 | 可见架构特征与取舍 |
|---|---|---|---|
| **OpenClaw** | 多通道助手、会话协作、自动化与运维治理 | 需要长期运行、多入口和复杂任务的重度用户、集成开发者 | Gateway、持久化状态与多端协作紧密耦合；覆盖广，但恢复和权限一致性验证成本高 |
| **Hermes** | 桌面/Web 产品化、多 profile、长期任务 | 需要图形界面、多配置切换及 CLI/消息入口协同的用户 | 执行向共享 Gateway 收敛；有利于统一路径，但需处理 profile 隔离、路由和 UI 状态同步 |
| **ZeroClaw** | 多入口人工审批与安全治理 | 重视审批留痕、通道集成和敏感文件边界的部署者 | RPC、WebSocket、消息通道共享审批处理方向明确；依赖链较长，需整体回归 |
| **NanoBot** | 自动化执行效率与 WebUI 性能 | 有固定监控脚本、轻交互需求的用户 | 显现确定性任务与模型任务分流的需求；当前仍是需求，不能视为既有能力 |
| **NanoClaw** | OpenCode 集成运行可靠性 | 使用相关集成、关注长时间容器运行的用户 | 当日改动针对子进程输出管理；无法据单一 PR 推断整体架构优劣 |

其余 8 个项目无当日动态，**不宜仅凭名称或零活动记录补充技术定位**。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活跃：OpenClaw、Hermes。**  
  前者呈现明显的质量巩固特征；后者处于架构整合、产品重构和稳定性修复并行阶段。
- **主题集中型活跃：ZeroClaw。**  
  9 条 PR 中，6 条属于同一作者的审批堆叠系列，不能等同于 9 项独立功能或广泛社区参与。
- **低量聚焦型：NanoBot、NanoClaw。**  
  有具体需求或修复，但不足以评估评审效率、贡献者广度和持续交付能力。
- **静默观察组：其余 8 个项目。**  
  单日无活动，只能说明该窗口未出现可见更新。

### 成熟度判断：问题暴露深度与交付成熟度要分开

OpenClaw 和 Hermes 的反馈已深入重启竞态、多入口路由、持久化收尾和状态同步，说明存在较复杂的使用场景；**这既是工程深度信号，也是运行风险信号**，不能简单解释为更成熟或更不稳定。

当前主要缺口是“提交—评审—合并—发布”的可追踪性。所有项目均未见当日新增 Release，多项关键修复仍待审。技术选型应优先考察近期版本中的修复验证结果，而不是当天 PR 数量。

## 7. 值得关注的趋势信号

### 1. “可信执行”正在成为差异化核心

健康正常却不处理任务、工具失败却返回成功、退出成功却未完整收尾，都说明传统进程监控不足以覆盖智能体。

**开发参考：**围绕任务推进、交付结果和持久化状态设计可观测性；将“进程存活”“可接收任务”“任务实际完成”分开衡量。

### 2. 模型调用应从默认路径变成有选择的能力

NanoBot 的每分钟固定脚本场景表明，用户并不希望确定性工作都经过 LLM；OpenClaw 的工具 schema 与用量遗漏反馈，也凸显模型调用的可靠性和核算成本。

**开发参考：**明确区分脚本任务、规则任务和模型任务，并覆盖完整工具循环的成本与失败统计。

### 3. 人工审批正从确认按钮升级为可审计协议

ZeroClaw 的改造强调持久化、操作者归属和原始注册绑定；OpenClaw、Hermes 的扩展诉求同样要求明确调用主体及权限范围。

**开发参考：**审批应绑定具体操作、身份和有效期，并验证最终执行目标，而不只记录一次“允许”。

### 4. 自主性增强，必须同步增强可中止与可纠错能力

Hermes 的 `/loop` 纠正、Cron 熔断和语音打断，以及 OpenClaw 的恢复问题，都表明持续执行能力不能脱离控制能力单独扩展。

**开发参考：**将取消、暂停、纠正、幂等恢复作为任务协议的一部分，而不是事后附加的界面功能。

### 5. Gateway 统一是机会，也会集中故障影响

OpenClaw 的治理重点和 Hermes 的架构收敛显示，统一执行层可以减少入口差异，但也使状态机、路由和隔离错误影响更多入口。

**开发参考：**建立覆盖 CLI、Web、桌面、消息通道、多 profile、重启和异常退出的回归矩阵，并用真实任务路径验证就绪状态。

---

## 决策结论

**OpenClaw 是本次样本中最值得关注的综合可靠性治理参照；Hermes 适合观察统一 Gateway 与多端产品化的收益和风险；ZeroClaw 在可审计审批方面提供了集中的设计样本；NanoBot、NanoClaw 则分别提示了确定性任务分流与资源有界的重要性。**

对选型者而言，下一步最有价值的证据不是更多提交，而是：**关键故障能否复现、修复是否明确合并、回归是否覆盖真实使用路径，以及最终是否进入可用版本。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-05

> 数据范围：所提供的过去 24 小时 GitHub 更新，共 1 条 Issue、1 条 PR；不代表仓库全部存量活动。

## 1. 今日速览

NanoBot 今日可见活跃度较低：新增 1 条功能请求、1 条待合并 PR，无 Issue 关闭、PR 合并或关闭记录，也无新版本发布。社区需求聚焦于 **Automations 直接执行定时脚本、避免不必要的 LLM 参与**，开发侧则关注 **WebUI 渲染性能优化**。两项更新分别体现了用户对自动化执行效率和交互流畅度的关注，但尚未形成已交付成果。当前样本量较小，且没有可确认的活跃讨论，不足以判断项目整体维护响应速度或长期健康趋势。

## 2. 项目进展

**今日没有已合并或关闭的重要 PR，进展主要处于待审阶段。**

- **WebUI 性能优化已提交，尚未合并**  
  [PR #6997：perf(webui): reduce rendering work in chat, settings, and navigation](https://github.com/HKUDS/nanobot/pull/6997)  
  作者 Re-bin 提交了后续于 [#6989](https://github.com/HKUDS/nanobot/pull/6989) 的 WebUI 优化，覆盖聊天、设置和导航。已提供摘要明确提及：将音频电平表的逐帧更新限制在组件内部，并在浏览器支持时采用原生文本框尺寸调整能力。作者表示，优化不依赖缩短过渡动画、减少选项或改变网关行为。  
  **进展判断：** 已形成具体待审代码，但缺少完整差异、测试结果和性能测量，暂不能量化收益，也不能视为用户已获得的改进。

## 3. 社区热点

今日仅有两条更新，**尚未形成可验证的高热度讨论**。

| 条目 | 可见互动 | 背后诉求 |
|---|---|---|
| [Issue #6996：Automations 无需 LLM 直接运行定时脚本](https://github.com/HKUDS/nanobot/issues/6996) | 0 评论、0 👍 | 为确定性任务提供更直接的执行路径，减少不必要的模型参与 |
| [PR #6997：WebUI 渲染优化](https://github.com/HKUDS/nanobot/pull/6997) | 评论数缺失、0 👍 | 在保留现有交互和功能的前提下，减少界面渲染工作 |

其中，[#6996](https://github.com/HKUDS/nanobot/issues/6996) 的场景描述较具体，适合后续需求澄清；但目前没有其他用户附议，不能据此认定为广泛需求。PR 评论字段为 `undefined`，应视为数据缺失，而非零评论。

## 4. Bug 与稳定性

**所提供数据中没有新增的明确 Bug、崩溃或回归报告，因此无可按严重程度排序的缺陷。**

- [Issue #6996](https://github.com/HKUDS/nanobot/issues/6996) 属于增强请求。用户提到“脚本失败时希望收到简短通知”，这是对目标行为的描述，不是已确认的 NanoBot 故障。
- [PR #6997](https://github.com/HKUDS/nanobot/pull/6997) 属于性能优化，摘要未关联具体崩溃或回归，也未提供可用于评估严重程度的指标。建议审查时验证音频电平显示、文本框尺寸调整及相关交互是否保持一致。

## 5. 功能请求与路线图信号

### Automations 增加不经过 LLM 的脚本执行模式

[Issue #6996](https://github.com/HKUDS/nanobot/issues/6996) 由 morooi 提出，其使用场景是：

- 在 Docker 中运行 NanoBot；
- 每分钟执行同一个 Python 监控脚本；
- 大多数运行无需报告；
- 脚本失败时只需发送简短通知。

**路线图信号：** 用户希望将“确定性脚本执行”与“需要模型判断的智能体任务”区分开。这可能指向独立的脚本任务类型、按执行结果决定是否通知等设计方向，但这些是需求分析，尚非维护者承诺。

**下一版本可能性：** 当前没有与该需求对应的实现 PR，无法判断是否会进入下一版本。相比之下，[WebUI 优化 #6997](https://github.com/HKUDS/nanobot/pull/6997) 已有代码提交，交付路径更明确，但仍取决于审查、测试及合并结果。

## 6. 用户反馈摘要

今日没有可供提炼的 Issue 评论；以下反馈仅来自 [Issue #6996 的正文摘要](https://github.com/HKUDS/nanobot/issues/6996)：

- **真实场景：** Docker 部署下的高频、固定逻辑监控任务，执行频率为每分钟一次。
- **核心痛点：** 任务只是运行同一个 Python 脚本，用户不希望每次调度都依赖 LLM。
- **通知偏好：** 正常运行保持安静，失败时给出简短提示，便于人工排查。
- **反馈边界：** 用户没有提供模型成本、延迟或失败率数据，也未表达对项目整体的满意度，不宜进一步推断。

## 7. 待处理积压

**当前数据无法识别长期未响应的积压事项。** 两条记录均在今日创建和更新，不应归类为长期积压。

| 待处理事项 | 建议关注点 |
|---|---|
| [Issue #6996](https://github.com/HKUDS/nanobot/issues/6996) | 澄清脚本运行环境、失败判定、超时和通知规则，以及容器内执行的安全边界 |
| [PR #6997](https://github.com/HKUDS/nanobot/pull/6997) | 核查与前序优化的关系，补充可复现的性能对比，并验证原生文本框尺寸调整的兼容性 |

**健康度结论：** 今日呈现“小规模、方向明确”的需求与开发活动，重点是自动化执行效率和前端性能；但缺少合并成果、讨论数据及历史响应记录，尚不足以评价长期维护质量。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-05｜统计窗口：过去 24 小时**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

## 1. 今日速览

过去 24 小时共有 **19 条 Issue 更新**（17 条新开/活跃、2 条关闭）和 **50 条 PR 更新**（44 条待合并、6 条已合并/关闭），项目开发活跃度较高，今日无新版本发布。工作重点集中在 **Desktop/Portal 界面重构、多配置档案共享 Gateway，以及会话与工具执行一致性**。部分当天报告的问题已出现对应修复 PR，但桌面崩溃、外部消息接入失败、语音打断和会话路由异常仍需重点关注。整体呈现“快速迭代、集中补稳定性”的状态；由于仅展示了 20 条 PR，且评论数据缺失，无法完整判断合并吞吐和评审健康度。

## 2. 项目进展

### 已确认合并：独立聊天进一步统一到 Gateway

- **独立 serve/dashboard 聊天默认在 Gateway 中运行**：根据跟踪 Issue， [PR #164247](https://github.com/NousResearch/hermes-agent/pull/164247) 已于今日 **08:10 UTC** 合并，提交为 `ba07a99eda0a`。这是执行架构上的实质推进，使独立聊天入口进一步复用 Gateway。
- 已建立 [回归跟踪 #164494](https://github.com/NousResearch/hermes-agent/issues/164494)。摘要在 **09:25 UTC** 的记录显示当时尚无回归记录，但不能据此认定全天无回归。

### 已关闭：共享 Gateway 的主目录记录修复

- [PR #164497](https://github.com/NousResearch/hermes-agent/pull/164497) 针对 `reload-plugins` 将宿主记录中的启动目录错误覆盖为其他 profile 目录的问题；对应 [Issue #164491](https://github.com/NousResearch/hermes-agent/issues/164491) 也已关闭。该问题会导致从原启动 profile 执行 `gateway stop` 时拒绝操作自身宿主。
- **状态边界**：提供的数据仅标注 PR 为 `CLOSED`，没有合并字段，因此不能确认修复已经进入主分支。

### 已关闭问题，但交付信息不足

- Bot Chat 历史记录将 `[SILENT]` 渲染成普通消息气泡的 [Issue #164428](https://github.com/NousResearch/hermes-agent/issues/164428) 已关闭。它影响 Desktop、Webapp 和移动端的历史阅读体验；当前未提供关联修复或关闭原因。

**进展判断：** 今日有明确的架构整合成果，但展示范围内的大多数修复仍处于 OPEN。应区分“已有解决方案”与“已合并、已发布”，暂不宜把这些修复视为用户已可获得的改进。

## 3. 社区热点

> Issue 评论量整体较低，最高为 3 条；PR 评论字段均为 `undefined`，不能据此进行讨论热度排名。

| 议题 | 可见互动 | 背后的诉求 |
|---|---:|---|
| [#164422：向既有 `/loop` 唤醒投递带隔离保障的纠正指令](https://github.com/NousResearch/hermes-agent/issues/164422) | 3 评论 | 外部监督器希望在下一次唤醒前可靠纠正任务，避免竞态使控制指令退化为普通 FIFO 消息。 |
| [#164430：长草稿被输入框裁切，无法滚动](https://github.com/NousResearch/hermes-agent/issues/164430) | 2 评论、👍 1 | Portal 重构不能牺牲长提示词编辑这一基础体验，是今日可见反应最多的问题。 |
| [#164438：应用新建 profile 拒绝外部本地轮次](https://github.com/NousResearch/hermes-agent/issues/164438) | 1 评论 | 多 profile 用户需要 CLI、DM 与应用内入口保持一致；无日志失败也使排障困难。 |
| [#164428：`[SILENT]` 历史气泡](https://github.com/NousResearch/hermes-agent/issues/164428) | 1 评论，已关闭 | 用户希望协议层的静默控制标记不泄漏到聊天展示层。 |

这些热点并非大规模讨论，而是集中反映了 **长期任务可控性、跨入口一致性和基础交互可靠性**。

## 4. Bug 与稳定性

以下按潜在用户影响排序；**不是官方严重等级重标定**。主要问题均被标为 P2，未见 P0/P1。

### 高影响：崩溃、无法使用或错误提交

| 问题 | 影响 | 修复状态 |
|---|---|---|
| [#164503：切换视频 profile 导致 renderer 崩溃](https://github.com/NousResearch/hermes-agent/issues/164503) | `exitCode=5`，重载后回到默认 profile，阻断配置切换。摘要缺少复现正文。 | 展示数据中未见对应 PR |
| [#164438：新建 profile 拒绝外部本地请求](https://github.com/NousResearch/hermes-agent/issues/164438) | `chat -Q`、DM delivery 直接进入 `terminal/failed` 且无日志；cron、应用和 native 路径不受影响。 | 未见对应 PR |
| [#164424：Gateway 正常但 Desktop 显示离线](https://github.com/NousResearch/hermes-agent/issues/164424) | Windows 10 上连接状态失真；启动未完成时 Reconnect 无效果。 | 未见对应 PR |
| [#164425：Bot Chat 永久固定到失效会话](https://github.com/NousResearch/hermes-agent/issues/164425) | `/new`、重启和清理 UI 存储后仍无法恢复；涉及会话重置后的路由。 | [修复 PR #164490](https://github.com/NousResearch/hermes-agent/pull/164490) **OPEN** |
| [#164446：免提语音无法可靠打断，背景视频可提交轮次](https://github.com/NousResearch/hermes-agent/issues/164446) | 同时影响播放取消和输入可信度，存在非预期触发风险。 | [修复 PR #164502](https://github.com/NousResearch/hermes-agent/pull/164502) **OPEN** |

### 中高影响：重复投递、工具受阻与渲染异常

| 问题 | 影响 | 修复状态 |
|---|---|---|
| [#164508：Gateway 启动后首轮 Slack 回复偶发重复](https://github.com/NousResearch/hermes-agent/issues/164508) | 在关闭 streaming、启用 delivery ledger 的配置下仍出现重复最终回复。 | 未见对应 PR |
| [#164504：computer_use 拒绝输入](https://github.com/NousResearch/hermes-agent/issues/164504) | 上一轮截图可能触发过期令牌错误，提示还引用 Hermes 未暴露的底层工具。 | 未见对应 PR；摘要信息有限 |
| [#164458：按消息 ID 查询引发瞬时渲染竞态](https://github.com/NousResearch/hermes-agent/issues/164458) | 现有错误边界未识别新的 `Key-not-found` 错误形式。 | [修复 PR #164512](https://github.com/NousResearch/hermes-agent/pull/164512) **OPEN** |
| [#164430：长草稿无法滚动](https://github.com/NousResearch/hermes-agent/issues/164430) | 超过约 240px 高度后内容被裁切，长文本编辑受阻。 | 未见对应 PR |

### 较低影响：状态展示偏差

- [#164451](https://github.com/NousResearch/hermes-agent/issues/164451)：`/goal resume` 已成功激活任务，但 Desktop 仍显示 **Goal blocked**。报告明确指出这是展示问题，不代表调度器仍被阻塞；未见对应修复 PR。
- [#164496](https://github.com/NousResearch/hermes-agent/issues/164496)：侧栏分支会话的运行/未读状态点被裁切；未见对应修复 PR。

### 其他值得验证的修复候选

- [PR #164513](https://github.com/NousResearch/hermes-agent/pull/164513)：让 Gateway 聊天中的脚本与相对文件路径跟随终端 `cd`，减少工具在错误目录操作的风险，当前 **OPEN**。
- [PR #164509](https://github.com/NousResearch/hermes-agent/pull/164509)：Gateway 重启后重新关联存活的沙箱屏幕，当前 **OPEN**。
- [PR #164495](https://github.com/NousResearch/hermes-agent/pull/164495)：Kanban 配置优先回退读取 profile `.env`，避免任务落到默认看板，当前 **OPEN**。

## 5. 功能请求与路线图信号

### 用户提出的新需求

- **可靠监督长周期任务**：[Issue #164422](https://github.com/NousResearch/hermes-agent/issues/164422) 请求为 `/loop` 增加持久、受隔离约束的纠正投递机制。尚未看到对应 PR，反映多智能体监督能力的需求。
- **Cron 故障熔断**：[Issue #164449](https://github.com/NousResearch/hermes-agent/issues/164449) 提议连续失败 3 次后原子暂停任务，保留首次失败时间并暴露运行后失败钩子。现有机制只是提示检查，尚未自动停止；未见对应 PR。
- **不污染主上下文的旁路聊天**：[Issue #164432](https://github.com/NousResearch/hermes-agent/issues/164432) 希望在读取主会话的同时提问、总结或尝试替代方案，但不写回主线程；未见对应 PR。
- **更清晰的扩展接口**：[Issue #164487](https://github.com/NousResearch/hermes-agent/issues/164487) 请求中间件获得已解析的 provider 身份；[Issue #164427](https://github.com/NousResearch/hermes-agent/issues/164427) 请求原生命令读取由宿主确认的调用主体信息。两者都指向插件行为可预测性与权限边界，尚无可见实现 PR。

### 已有 PR，较接近后续交付的方向

- **Portal 产品化重构**：Agent Overview、选择面板、即时保存和 Chats Select 模式见 [PR #164498](https://github.com/NousResearch/hermes-agent/pull/164498)；Messaging 连接页卡片化见 [PR #164492](https://github.com/NousResearch/hermes-agent/pull/164492)。均为 OPEN，是较明确的界面路线图信号。
- **插件审核治理**：[PR #164499](https://github.com/NousResearch/hermes-agent/pull/164499) 允许维护者针对插件固定提交中已审查的扫描发现设置精确例外，在误报处理与安全约束之间寻找平衡。
- **接入便利性**：[PR #164515](https://github.com/NousResearch/hermes-agent/pull/164515) 改善 MCP 设备登录链接展示；[PR #164514](https://github.com/NousResearch/hermes-agent/pull/164514) 更新 Android 桥接插件固定版本至 FlipsiBridge v0.20.0。

**判断：** 已有 OPEN PR 的界面、接入和修复工作，比仅处于 Issue 阶段的需求更接近交付，但目前没有发布计划或合并承诺，不能确定会进入下一版本。

## 6. 用户反馈摘要

**数据限制：未提供评论正文。以下提炼自 Issue 描述，不能视为评论共识或满意度调查。**

- **多 profile 重度使用者最在意入口一致性。** Windows 用户报告了共享 Gateway 下 13 个本地 profile 的 Bot Chat 路由问题；另有用户遇到应用内可运行、外部 CLI/DM 却失败的差异。见 [#164425](https://github.com/NousResearch/hermes-agent/issues/164425)、[#164438](https://github.com/NousResearch/hermes-agent/issues/164438)。
- **“系统还活着，但界面说不可用”会显著增加排障成本。** 离线状态误报和 Goal 状态滞后说明，后台实际状态与 UI 展示需要更可靠同步。见 [#164424](https://github.com/NousResearch/hermes-agent/issues/164424)、[#164451](https://github.com/NousResearch/hermes-agent/issues/164451)。
- **用户希望长期运行的助手既能自动执行，也能及时停止。** 语音打断、Cron 熔断和 `/loop` 纠正需求共同强调可中止、可纠错的重要性。见 [#164446](https://github.com/NousResearch/hermes-agent/issues/164446)、[#164449](https://github.com/NousResearch/hermes-agent/issues/164449)、[#164422](https://github.com/NousResearch/hermes-agent/issues/164422)。
- **缺少可验证的正向反馈。** 当前材料以缺陷与需求报告为主，不能推断总体满意或不满意比例。

## 7. 待处理积压与维护建议

**无法确认长期积压。** 展示的 Issue 和 PR 均创建于今日，没有历史等待时间、评审记录或维护者响应数据；44 条待合并也是本统计窗口内的数量，不能等同仓库总积压。

建议优先关注以下新进入队列的事项：

1. **先补关键故障的可诊断性与修复入口**：新 profile 外部请求无日志失败 [#164438](https://github.com/NousResearch/hermes-agent/issues/164438)、Desktop 崩溃 [#164503](https://github.com/NousResearch/hermes-agent/issues/164503)、连接状态失真 [#164424](https://github.com/NousResearch/hermes-agent/issues/164424)。展示数据中均未见对应 fix PR。
2. **优先评审恢复核心交互的补丁**：会话重置路由 [#164490](https://github.com/NousResearch/hermes-agent/pull/164490)、语音打断 [#164502](https://github.com/NousResearch/hermes-agent/pull/164502)、消息渲染竞态 [#164512](https://github.com/NousResearch/hermes-agent/pull/164512)。建议评审时验证复现路径与回归测试。
3. **围绕 Gateway 默认化建立验证矩阵**：持续更新 [#164494](https://github.com/NousResearch/hermes-agent/issues/164494)，覆盖 serve/dashboard、CLI、DM、多 profile、相对路径和重启恢复，避免分散修复遗漏共同路径。
4. **补齐关闭到发布的可追踪信息**：对 [#164497](https://github.com/NousResearch/hermes-agent/pull/164497) 和 [#164428](https://github.com/NousResearch/hermes-agent/issues/164428) 明确合并提交或关闭原因，帮助用户判断是否需要升级。

**健康度结论：开发活跃、修复响应有积极信号，但稳定性压力明显。下一阶段最重要的不是继续增加改动数量，而是让关键修复完成评审、回归验证并形成可追踪的发布交付。**

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-05｜统计范围：过去 24 小时**

## 1. 今日速览

今日 NanoClaw 活跃度较低：仅有 **1 条 PR 更新**，无 Issue 更新、无 PR 合并或关闭，也无新版本发布。唯一更新是修复 OpenCode 服务启动过程中输出缓存无界增长的问题，关注点集中在资源使用与长期运行稳定性。该修复仍处于待合并状态，尚不能视为已交付。当前数据没有显示新增社区反馈，但不足以据此判断项目整体健康度或维护响应速度。

项目入口：[qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)

## 2. 项目进展

### OpenCode 输出缓存修复进入待审阶段
- **PR：**[#4637 — fix(add-opencode): bound the startup output kept by spawnOpencodeServer](https://github.com/nanocoai/nanoclaw/pull/4637)
- **作者：**KevinXuxuxu
- **状态：**OPEN；今日创建并更新。
- **改动目标：**停止在容器整个生命周期内持续缓存 OpenCode 服务的全部输出，为启动阶段保留的输出设置边界。
- **问题背景：**根据 PR 摘要，`spawnOpencodeServer()` 会将 stdout/stderr 持续追加至一个字符串，并在每次收到输出块时重新切分整个字符串。
- **推进程度：**今日形成了明确的稳定性修复提案，但**没有已合并或关闭的 PR**，实际交付仍取决于后续审查、测试与合并。

## 3. 社区热点

今日唯一可观察到的议题是 [PR #4637](https://github.com/nanocoai/nanoclaw/pull/4637)，其背后的诉求是：**避免启动诊断逻辑变成长时间运行服务的持续资源负担**。

- **👍 反应：**0。
- **评论数：**数据字段为 `undefined`，无法判断实际讨论量，不应视为 0 条。
- **热度判断：**只能将其列为今日唯一活跃议题，暂无证据表明它已形成广泛社区讨论。

## 4. Bug 与稳定性

### 优先关注：OpenCode 服务输出缓存无界增长
**来源与修复：**[PR #4637](https://github.com/nanocoai/nanoclaw/pull/4637)，已有 fix PR，尚未合并。

| 维度 | 判断 |
|---|---|
| 问题机制 | 持续累积服务 stdout/stderr，并反复处理整个已累积字符串 |
| 潜在影响 | 长时间运行或日志量较大时，可能增加内存占用与字符串处理开销 |
| 严重程度 | **中等风险，待验证**；现有数据未提供资源测量、崩溃记录或受影响范围 |
| 修复方向 | 限制启动阶段保留的服务输出，避免全生命周期无界缓存 |
| 建议验证 | 大量输出下缓存是否有界、启动失败信息是否仍完整可用，以及启动完成后是否停止不必要的输出累积 |

今日没有新增 Bug Issue，也没有可确认的崩溃或回归报告。上述风险来自 PR 描述，**不等同于已经发生的生产事故**。

## 5. 功能请求与路线图信号

今日没有新功能请求。唯一明确的开发信号来自 [PR #4637](https://github.com/nanocoai/nanoclaw/pull/4637)：维护工作正在触及 **OpenCode 集成的资源边界与长期运行可靠性**，而非新增用户功能。

该修复是后续版本的候选变更，但当前没有合并记录、发布计划或里程碑信息，不能确认会进入下一版本。

## 6. 用户反馈摘要

过去 24 小时没有 Issue 更新，也未提供可分析的 Issue 评论，因此**无法提炼真实用户的使用场景、满意度或不满反馈**。

[PR #4637](https://github.com/nanocoai/nanoclaw/pull/4637) 体现的是贡献者发现的工程问题，不能直接作为用户投诉或普遍痛点的证据。

## 7. 待处理积压

现有数据仅覆盖过去 24 小时，无法识别长期未响应的重要 Issue 或 PR。

当前可跟进事项是 [PR #4637](https://github.com/nanocoai/nanoclaw/pull/4637)：建议维护者关注输出缓存边界、启动异常诊断信息保留，以及相关测试覆盖。该 PR 今日才创建，**不属于长期积压**。

---

**健康度结论：**今日呈现“低活跃度、稳定性修复导向”的状态。已有具体修复提案，但无合并和发布成果；由于缺少历史积压、CI、审查时效与用户反馈数据，不宜进一步判断整体维护质量。

*数据说明：项目名称指定仓库为 `qwibitai/nanoclaw`，但所给 PR 链接标注为 `nanocoai/nanoclaw`。本文按原始 PR 标注生成链接；两者的仓库归属或跳转关系尚未核实。*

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

> 数据范围：过去 24 小时的 GitHub 更新。以下仅依据所提供的 PR 标题、标签及截断摘要分析；所有 PR 均处于 OPEN 状态，评论数为 `undefined`，不能据此判断讨论热度。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **9 条 PR 更新，均为当日新建且尚未合并**；没有 Issue 更新、PR 合并/关闭或新版本发布。开发活动主要集中在**审批回复的持久化、归属绑定与多通道交付**，相关 6 个 PR 由同一作者以堆叠方式推进。其余工作涉及敏感路径访问限制、国际化模块拆分以及无 Shell 容器镜像测试。整体呈现**提交活跃、主题集中，但尚未形成合并交付**的状态；当前数据不足以评价维护响应速度及社区满意度。  
相关链接：[审批基础 #13077](https://github.com/zeroclaw-labs/zeroclaw/pull/13077) · [安全加固 #13076](https://github.com/zeroclaw-labs/zeroclaw/pull/13076) · [容器测试 #13075](https://github.com/zeroclaw-labs/zeroclaw/pull/13075)

## 2. 项目进展

**今日没有已合并或关闭的重要 PR。** 以下属于待审进展，不代表功能已经进入主分支或发布版本。

| 方向 | 今日进展 | 状态与意义 |
|---|---|---|
| 审批结果建模 | 引入类型化审批回复结果，区分带操作者归属的回复与持久化捕获错误 | OPEN；为后续审批链路改造提供基础。[#13077](https://github.com/zeroclaw-labs/zeroclaw/pull/13077) |
| RPC / WebSocket 审批 | RPC 回复在交付前持久化；WebSocket 回复在交付前捕获，并绑定原始注册及审计能力 | OPEN；重点改善审批回复与原始操作之间的关联。[#13078](https://github.com/zeroclaw-labs/zeroclaw/pull/13078)、[#13080](https://github.com/zeroclaw-labs/zeroclaw/pull/13080) |
| 多通道审批 | 调整注册清理逻辑、在交付前捕获结构化回复，并通过共享交付路径接入 Lark 审批 | OPEN；推进多通道审批生命周期与回复处理的一致性。[#13081](https://github.com/zeroclaw-labs/zeroclaw/pull/13081)、[#13082](https://github.com/zeroclaw-labs/zeroclaw/pull/13082)、[#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) |
| 国际化模块化 | 从 `zeroclaw-runtime` 提取可独立发布的 `zeroclaw-i18n` crate | OPEN；目标是降低内部模块耦合，尚无构建或性能收益的实测数据。[#13079](https://github.com/zeroclaw-labs/zeroclaw/pull/13079) |
| 安全与交付验证 | 扩展默认禁止访问路径，并补充无 Shell 发布镜像的 webhook 交互冒烟测试 | OPEN；分别增强文件访问边界和镜像回归检测。[#13076](https://github.com/zeroclaw-labs/zeroclaw/pull/13076)、[#13075](https://github.com/zeroclaw-labs/zeroclaw/pull/13075) |

**进展判断：** 今日主要积累了实现与评审材料，尚无可确认的主分支交付增量。审批系列存在明确的父子依赖，不能将其视作 6 项独立完成的功能。

## 3. 社区热点

由于评论数缺失，且所有 PR 的 👍 均为 0，**无法选出“评论最多”或“反应最热烈”的条目**。以下按开发投入和变更集中度列出关注主题，而非社区热度排名。

- **审批可追溯性与生命周期管理是最集中的开发主题。** 6 个关联 PR 覆盖类型化结果、RPC、WebSocket、多消息通道和 Lark。背后反映的工程诉求是：审批回复应关联正确的注册与审计上下文，捕获失败不应被交付流程掩盖。  
  链接：[#13077](https://github.com/zeroclaw-labs/zeroclaw/pull/13077)、[#13078](https://github.com/zeroclaw-labs/zeroclaw/pull/13078)、[#13080](https://github.com/zeroclaw-labs/zeroclaw/pull/13080)、[#13081](https://github.com/zeroclaw-labs/zeroclaw/pull/13081)、[#13082](https://github.com/zeroclaw-labs/zeroclaw/pull/13082)、[#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)

- **本地文件工具的敏感数据边界。** 安全 PR 针对 Unix 凭据文件及 macOS `~/Library` 中的秘密存储路径增加默认限制，体现了“工作区可达不等于允许读取敏感文件”的防护诉求。  
  链接：[#13076](https://github.com/zeroclaw-labs/zeroclaw/pull/13076)

- **发布镜像是否真正可用，而不仅是健康检查通过。** Docker CI 提案将验证范围从 `/health` 延伸到 webhook 交互，以覆盖无 Shell 镜像的实际运行路径。  
  链接：[#13075](https://github.com/zeroclaw-labs/zeroclaw/pull/13075)

## 4. Bug 与稳定性

今日没有新增 Bug Issue 或崩溃报告。以下按**潜在影响优先级**排列，依据为 PR 摘要，不代表已经确认的漏洞等级或事故严重程度。

| 优先级 | 问题或风险 | 修复情况 |
|---|---|---|
| 高：敏感文件访问边界 | Unix 凭据文件及 macOS 秘密存储路径需纳入默认禁止访问列表，防止目录可达时被进程内文件工具访问。未提供实际泄露案例。 | 已有待合并修复：[ #13076](https://github.com/zeroclaw-labs/zeroclaw/pull/13076) |
| 中高：审批注册与清理关联 | 审批等待需要取消安全的注册机制，并将清理绑定至原始注册；摘要明确涉及 token 冲突处理。潜在影响是审批生命周期处理错误，具体复现与影响范围未提供。 | 已有待合并修复：[ #13081](https://github.com/zeroclaw-labs/zeroclaw/pull/13081) |
| 中：审批回复持久化与审计关联 | 系列提案旨在交付前捕获或持久化回复，并保留类型化结果和原始审计关联，反映对失败处理与可追溯性的强化需求。 | 待合并改造：[#13077](https://github.com/zeroclaw-labs/zeroclaw/pull/13077)、[#13078](https://github.com/zeroclaw-labs/zeroclaw/pull/13078)、[#13080](https://github.com/zeroclaw-labs/zeroclaw/pull/13080) |
| 中：无 Shell 镜像回归检测不足 | 摘要指出既有 CI 未对发布镜像执行超出 `/health` 的验证。此处是测试覆盖缺口，不能据此认定镜像当前不可用。 | 待合并测试补强：[#13075](https://github.com/zeroclaw-labs/zeroclaw/pull/13075) |

## 5. 功能请求与路线图信号

今日没有新的用户功能请求 Issue；可识别的方向来自开发者提交，**并非正式版本承诺**。

- **跨入口统一审批处理：信号最强。** RPC、WebSocket 和消息通道的连续改造，显示审批可追溯性与处理一致性是当前重点。若依赖链顺利合并，可能成为后续版本的重要改进，但尚无发布时间信息。  
  链接：[#13077](https://github.com/zeroclaw-labs/zeroclaw/pull/13077)、[#13078](https://github.com/zeroclaw-labs/zeroclaw/pull/13078)、[#13080](https://github.com/zeroclaw-labs/zeroclaw/pull/13080)、[#13082](https://github.com/zeroclaw-labs/zeroclaw/pull/13082)

- **Lark 审批接入共享回复交付：明确的通道增强提案。** 该层依赖前序审批改造，不能视作已可用功能。  
  链接：[#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)

- **国际化基础设施解耦：内部架构方向。** 独立 `zeroclaw-i18n` crate 是模块拆分信号，并不意味着本次新增语言支持。  
  链接：[#13079](https://github.com/zeroclaw-labs/zeroclaw/pull/13079)

## 6. 用户反馈摘要

**本日无法提炼可验证的真实用户反馈。** 数据中没有 Issue 或 Issue 评论，PR 评论数也不可用，因此不能判断用户满意度、抱怨频率或具体受影响人数。

从 PR 可识别的使用场景包括多入口人工审批、本地文件工具访问控制及无 Shell 容器部署，但这些属于**开发侧问题线索**，不能当作用户反馈引用。  
相关链接：[#13081](https://github.com/zeroclaw-labs/zeroclaw/pull/13081)、[#13076](https://github.com/zeroclaw-labs/zeroclaw/pull/13076)、[#13075](https://github.com/zeroclaw-labs/zeroclaw/pull/13075)

## 7. 待处理积压

**无法识别长期未响应条目：** 所列 9 个 PR 均为当日创建，且缺少历史积压与评审记录。维护者可优先关注以下当前待审事项：

1. **按父子层级审阅审批系列，避免重复计算改动范围。** 已知依赖链为 `#13077 → #13078 → #13080 → #13081 → #13082 → #13083`；其中 #13077 还依赖未包含在本次数据中的 #13074。多个 PR 标记 `size:XL`，但应依据各层增量而非累计 diff 评估评审负担。  
   链接：[#13077](https://github.com/zeroclaw-labs/zeroclaw/pull/13077)、[#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)

2. **优先核验安全路径规则与回归覆盖。** 建议确认新增禁止路径的匹配行为、平台差异以及对合法文件访问的影响。  
   链接：[#13076](https://github.com/zeroclaw-labs/zeroclaw/pull/13076)

3. **确认镜像测试和模块拆分的 CI 结果。** 当前摘要未提供测试通过情况，不宜仅凭提交描述判断交付可靠性。  
   链接：[#13075](https://github.com/zeroclaw-labs/zeroclaw/pull/13075)、[#13079](https://github.com/zeroclaw-labs/zeroclaw/pull/13079)

**总体健康度结论：** 今日开发投入明确，安全边界和可测试性均受到关注；主要观察点是审批堆叠 PR 的评审与合并进度。当前只能确认“开发活跃”，尚不能据此确认“交付加速”或“稳定性已经改善”。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*