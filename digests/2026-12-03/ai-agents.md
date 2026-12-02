# OpenClaw 生态日报 2026-12-03

> Issues: 33 | PRs: 79 | 覆盖项目: 13 个 | 生成时间: 2026-12-02 17:16 UTC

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
**日期：2026-12-03｜统计窗口：过去 24 小时**

> **数据口径**：基于提供的 GitHub 快照，条目更新时间主要为 12 月 2 日。PR 仅展示部分记录，且评论数为 `undefined`，无法核实讨论热度排名；`CLOSED` 不等于已合并，以下不将其直接视为已交付。未提供评论正文，用户反馈仅从 Issue 描述中提炼。

## 1. 今日速览

过去 24 小时，[OpenClaw](https://github.com/openclaw/openclaw) 有 **33 条 Issue 更新、79 条 PR 更新、2 个版本发布**，开发与问题处理活跃度较高。Issue 中 27 条新开或活跃、6 条关闭；PR 中 53 条待合并、26 条已合并或关闭，但这不是当日净新增或净积压数据。今日主线是 **v2026.12.1 发布后的稳定性收敛**，风险集中在会话状态、旧版本迁移、后台自动化与移动端语音。多个问题已有修复 PR，但 P0 会话暂停、P1 进程风暴和平台回归仍未解决，生产环境宜先做针对性验证，而非仅凭发布状态全面升级。

## 2. 版本发布

### [v2026.12.1 正式版](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1)

- 发布页列出 **3,466 commits、3,184 pull requests、180 contributors**；这些是发布说明中的规模数据，**不能计作今日贡献量**。
- 所给正文仅包含发布说明入口，未提供完整变更清单，因此无法核实新增能力、全部修复及正式声明的破坏性变更。
- **兼容性判断**：目前只能确认有升级后回归报告，不能据此认定它们属于有意的破坏性变更。

### [v2026.12.1-beta.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.4)

可确认的更新重点是 **Gateway 重启与重连的任务连续性**：

- 平滑重启时保留已接受消息的队列。
- 重试提示会提醒用户：此前任务可能已经执行，降低误判和重复操作风险。
- 计划内账号重连后，渠道会话轮次可以继续。

上述内容来自 beta.4 摘要；正式版是否完整包含这些变更，应以完整发布说明为准。

### 升级与迁移注意事项

| 适用场景 | 已报告风险与建议 |
|---|---|
| 从 2026.9.x 跨版本升级 | Doctor 同次运行升级数据库后，可能遗漏旧会话记录规范化，导致升级无法完成。建议备份状态数据库并先做迁移演练；修复 PR 尚未合并。[Issue #210838](https://github.com/openclaw/openclaw/issues/210838) · [PR #210906](https://github.com/openclaw/openclaw/pull/210906) |
| 使用 `MEMORY.md` / `USER.md` | 文件可能被隔离且无法按文档路径恢复信任；升级后应检查是否仍进入自动上下文。[Issue #210881](https://github.com/openclaw/openclaw/issues/210881) |
| 使用脚本 cron 后台命令 | `background: true` 被报告不再及时返回，任务超时可能终止已启动进程；建议验证关键自动化。[Issue #210803](https://github.com/openclaw/openclaw/issues/210803) · [PR #210836](https://github.com/openclaw/openclaw/pull/210836) |
| macOS 上运行 Codex | 检查受保护进程时的 `EPERM` 被报告会阻断执行、定时任务和心跳。[Issue #210874](https://github.com/openclaw/openclaw/issues/210874) |

## 3. 项目进展

**整体判断：以修复为主，部分工作已关闭，但可确认的交付量有限。** 汇总中有 26 条 PR 已合并或关闭；展示记录没有 merge 信息，以下仅描述关闭 PR 的工作目标，不认定已经进入正式版。

| 已关闭的重要 PR | 推进方向 |
|---|---|
| [#210578：默认模型使用原生 ACP Agent](https://github.com/openclaw/openclaw/pull/210578) | 解决模型目录已显示可用、但新会话首条消息仍提示模型不存在的问题，改善原生 Agent 路由一致性。 |
| [#210583：`/model` 切换到已发现的原生模型](https://github.com/openclaw/openclaw/pull/210583) | 缩小模型选择器与聊天命令之间的行为差异。 |
| [#210499：保留引用选区中的 Markdown 字符](https://github.com/openclaw/openclaw/pull/210499) | 避免“Add to chat”改变代码、标题符号或链接定义，提升引用保真度。 |
| [#210408：Wear OS 不确定投递后的重发与编辑](https://github.com/openclaw/openclaw/pull/210408) | 改善手表端丢失发送确认后的恢复路径，减少误导性成功提示。 |
| [#210630：识别待完成的 Gateway 重启检查点](https://github.com/openclaw/openclaw/pull/210630) | 改善两类运行时的 QA 检测，降低重启恢复测试误判风险。 |

**推进幅度**：工作覆盖了模型路由、消息准确性、移动端恢复和测试可靠性，属于跨模块的渐进改善；但核心迁移与自动化修复仍在开放 PR 阶段，尚不能判断发布后稳定性已经收敛。

## 4. 社区热点

当前 Issue 评论规模不大：最高为 4 条，多个议题为 2 条，展示条目点赞均为 0。因此，热点更应按**重复出现的诉求和影响面**判断，而非称为高热度讨论。

- **记忆信任恢复路径：最高评论数，且出现多份相关报告。**  
  [#210736](https://github.com/openclaw/openclaw/issues/210736) 有 4 条评论，已关闭；相关的 [#210832](https://github.com/openclaw/openclaw/issues/210832) 也已关闭，但 [#210881](https://github.com/openclaw/openclaw/issues/210881) 仍开放。核心诉求是：安全隔离机制必须提供可理解、可操作的恢复路径。关闭原因和修复交付状态未提供，不能视为问题整体解决。

- **长生命周期会话的可维护性。**  
  [#210850](https://github.com/openclaw/openclaw/issues/210850) 有 2 条评论，报告 71 个历史 ACP 子会话导致 reset 阻塞约 391 秒；[#210846](https://github.com/openclaw/openclaw/issues/210846) 同为 2 条评论，新会话首条 goal 消息即触发数据库唯一约束错误。两者反映出用户对会话初始化、清理与恢复可靠性的需求。

- **无人值守自动化升级后失效。**  
  [#210803](https://github.com/openclaw/openclaw/issues/210803) 有 2 条评论，后台命令不再及时返回直接影响长任务；[PR #210836](https://github.com/openclaw/openclaw/pull/210836) 已提出修复，但仍需要补充验证。

- **PR 侧关注方向，而非热度排名。**  
  [#210556：手机完成 Google AI Ultra 登录](https://github.com/openclaw/openclaw/pull/210556) 和 [#210871：账号恢复后自动恢复自动化](https://github.com/openclaw/openclaw/pull/210871) 均涉及减少跨设备认证、账号生命周期带来的人工操作；由于评论数缺失，无法证明它们是讨论最多的 PR。

## 5. Bug 与稳定性

以下按标签严重程度及潜在影响排列。**“未见 fix PR”仅指本次提供的数据，不能推断仓库中不存在修复。**

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **P0** | [#210847：provider-review 线程不匹配](https://github.com/openclaw/openclaw/issues/210847)，现有会话持续暂停，继续和 reset 都受阻。 | 未见 fix PR；仍需现场复现、产品决策与安全审查。 |
| **P1** | [#210850：reset 触发无界并发 ACP 子进程](https://github.com/openclaw/openclaw/issues/210850)，可能长时间阻塞 Gateway 主线程。 | 未见 fix PR。 |
| **P1** | [#210846：新会话首次启动 goal 失败](https://github.com/openclaw/openclaw/issues/210846)，模型请求前即触发 transcript 序号唯一约束。 | 未见 fix PR。 |
| **P1** | [#210838：旧会话迁移遗漏](https://github.com/openclaw/openclaw/issues/210838)，阻断旧版升级。 | [#210906](https://github.com/openclaw/openclaw/pull/210906) 开放。 |
| **P1** | [#210803：cron 后台 exec 回归](https://github.com/openclaw/openclaw/issues/210803)，任务超时会杀死后台进程。 | [#210836](https://github.com/openclaw/openclaw/pull/210836) 开放，需补充验证，带兼容性风险标签。 |
| **P1** | [#210874：macOS 进程扫描 EPERM](https://github.com/openclaw/openclaw/issues/210874)，阻断 Codex 等执行链路。 | 未见 fix PR；需维护者审查。 |
| **P1** | [#210866：iOS Talk 扬声器播放崩溃](https://github.com/openclaw/openclaw/issues/210866)，内置扬声器触发、AirPods 场景正常。 | 未见 fix PR。 |
| **P1** | [#210860：iOS Talk 首次启动自取消](https://github.com/openclaw/openclaw/issues/210860)，延迟可达 20–60 秒或无法连接。 | 未见 fix PR。 |
| **P1** | [#210881：隔离后的记忆无法恢复](https://github.com/openclaw/openclaw/issues/210881)，影响自动上下文。 | 未见直接 fix PR；标记为主分支未复现，需区分发布版与 main。 |
| **P2／安全审查** | [#210862：Slack 按钮事件缺失发送者身份](https://github.com/openclaw/openclaw/issues/210862)，Agent 无法确认操作人。 | 未见 fix PR；需安全审查，不能据此认定已可被利用。 |
| **P2** | [#210811：Windows SQLite 写事务超时](https://github.com/openclaw/openclaw/issues/210811)，清理任务长时间占用共享写事务。 | 未见 fix PR。 |
| **未标优先级／供应链** | [#210876：请求升级 tar 8](https://github.com/openclaw/openclaw/issues/210876)，报告称安全公告导致下游镜像构建受阻。 | 未见 fix PR；漏洞范围与可达性仍需核验。 |

另有一项值得关注的 **P1 开放修复**：[PR #210822](https://github.com/openclaw/openclaw/pull/210822) 处理后台结果进入上下文后自动 reset 失败的问题，目前等待作者处理。它与 #210850 的进程风暴并非同一问题。

## 6. 功能请求与路线图信号

### 已有 PR，具备近期纳入候选条件

- **手机端完成 Google AI Ultra 登录，无需手工粘贴回调**：[PR #210556](https://github.com/openclaw/openclaw/pull/210556) 已待维护者审阅，但涉及认证与安全，不能据此承诺下一版交付。
- **使用 `agy` CLI 自带 ACP Server 运行 Antigravity**：[PR #210897](https://github.com/openclaw/openclaw/pull/210897) 旨在减少独立约 100 MB 组件下载及手工部署。
- **账号恢复后自动恢复定时自动化**：[PR #210871](https://github.com/openclaw/openclaw/pull/210871) 已提出实现，但等待作者处理，并有兼容性、认证风险标签。
- **记忆召回库满后仍可晋升长期记忆**：[PR #210779](https://github.com/openclaw/openclaw/pull/210779) 等待维护者，涉及会话状态兼容性；它并不是隔离记忆恢复问题的直接修复。

### 尚处需求或产品决策阶段

- [HarmonyOS 支持 #210852](https://github.com/openclaw/openclaw/issues/210852)：新增移动平台诉求，目前未见实现。
- [内置百度智能云词元所 #210810](https://github.com/openclaw/openclaw/issues/210810)：希望从标准连接流程接入多模型服务。
- [Control UI 稳定布局模式 #210855](https://github.com/openclaw/openclaw/issues/210855)：希望减少更新后重新学习界面的成本。
- [macOS 审批 socket token 轮换 #210859](https://github.com/openclaw/openclaw/issues/210859)：要求受支持的凭据生命周期管理。
- [macOS 原生 Dev 更新路径 #210816](https://github.com/openclaw/openclaw/issues/210816)：已关闭，但缺少关闭原因，不能判定为已接受或已否决。

## 7. 用户反馈摘要

*以下来自问题描述，不代表对未提供评论正文的分析。*

| 使用场景 | 真实痛点与需求 |
|---|---|
| 长期个人助手、持久记忆 | 安全隔离后无法恢复熟悉的上下文，文档路径与实际行为不一致；用户需要可解释的诊断和可支持的恢复操作。[#210881](https://github.com/openclaw/openclaw/issues/210881) |
| 无人值守任务 | 后台进程存活与调度超时行为变化，会把升级转化为业务中断；用户重视执行语义的兼容性。[#210803](https://github.com/openclaw/openclaw/issues/210803) |
| iPhone 实时语音 | Gateway 响应较快，但客户端启动取消与音频播放崩溃破坏“即开即用”体验。[#210860](https://github.com/openclaw/openclaw/issues/210860) · [#210866](https://github.com/openclaw/openclaw/issues/210866) |
| 固定屏幕与固定工作流 | 界面结构频繁改变增加学习成本，用户希望保留布局肌肉记忆。[#210855](https://github.com/openclaw/openclaw/issues/210855) |
| 跨设备使用 | 手机浏览器回调与远程 Gateway 不在同一设备，认证流程产生手工操作负担。[PR #210556](https://github.com/openclaw/openclaw/pull/210556) |

**满意度边界**：没有明确正面评价或满意度数据。用户提供了版本、复现条件和运行细节，有助于定位，但不能把持续反馈等同于满意。

## 8. 待处理积压与维护者提醒

本批条目大多创建于 12 月 2 日，**不足以识别“长期未响应”积压**。以下是高影响待办，而非已证实长期无人处理的项目：

1. **优先打通 P0 会话恢复路径**：确认 [#210847](https://github.com/openclaw/openclaw/issues/210847) 的线程状态与审核状态，给出受支持的恢复方案。
2. **补齐高风险缺陷的修复闭环**：进程风暴 [#210850](https://github.com/openclaw/openclaw/issues/210850) 和首条 goal 失败 [#210846](https://github.com/openclaw/openclaw/issues/210846) 均有复现线索，但本批未见 fix PR。
3. **加速验证已有修复**：迁移 [#210906](https://github.com/openclaw/openclaw/pull/210906)、cron [#210836](https://github.com/openclaw/openclaw/pull/210836)、自动 reset [#210822](https://github.com/openclaw/openclaw/pull/210822) 直接影响生产可用性，值得优先安排回归。
4. **统一记忆隔离问题的状态与文档**：解释已关闭的 [#210736](https://github.com/openclaw/openclaw/issues/210736)、[#210832](https://github.com/openclaw/openclaw/issues/210832) 与仍开放的 [#210881](https://github.com/openclaw/openclaw/issues/210881) 之间的关系，避免“关闭即已修复”的误解。
5. **安排供应链及身份边界审查**：核实 [tar 升级诉求 #210876](https://github.com/openclaw/openclaw/issues/210876) 与 [Slack 身份缺失 #210862](https://github.com/openclaw/openclaw/issues/210862) 的实际风险范围。

**健康度结论**：项目研发活跃、修复响应已有迹象，但发布后仍有多个关键路径回归。下一阶段应重点观察：高优先级问题是否获得验证通过的修复、修复是否进入可安装版本，以及迁移与恢复文档是否同步闭环。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-03｜基于所提供的过去 24 小时社区快照**

> **口径说明**：Issue、PR 数均为窗口内更新条目数，不是净新增量或仓库总量；`CLOSED` 不等于已合并，修复提案不等于已发布。部分项目仅提供明细子集，评论数据不完整，因此下文的健康度为定性判断，不代表用户满意度或安全评级。

## 1. 生态全景

本次覆盖的 **13 个项目中，8 个有活动，合计 105 条 Issue、219 条 PR 更新**，开发活动主要集中在 OpenClaw、Hermes Agent、ZeroClaw 和 NanoBot。生态竞争重点正从“接入更多模型与工具”转向**长期运行可靠性**：会话持久化、压缩失败恢复、重启续跑、后台任务控制和账号生命周期成为共同难题。桌面与移动端正在加快产品化，但界面重设计、语音接入和远程控制也带来了明显的回归测试压力。整体呈现“能力继续扩张、质量保障同步补课”的状态，技术选型应优先核查修复是否进入可安装版本，而非只比较 PR 数量。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 健康度与主要观察点 |
|---|---:|---:|---|---|
| **OpenClaw** | 33 | **79** | 2 个：正式版与 beta | 开发活跃度最高；发布后存在 P0/P1 会话、迁移与自动化问题，稳定性尚待收敛 |
| **Hermes Agent** | **50** | 50 | 最新 v0.23.6 发布于 12 月 1 日，非当日新增 | 反馈和修复提案密集；Desktop、多 Profile、消息路由及数据库边界需重点验证 |
| **ZeroClaw** | 8 | 35 | 无；v0.9.1 调整 PR 仍为草稿 | 基础设施投入集中；31 条 PR 待合并，架构集成与审批边界是主要风险 |
| **NanoBot** | 2 | 34 | 无 | 高频体验与性能改进；会话压缩完整性、工具接口迁移需优先处理 |
| **LobsterAI** | 0 | 8 | 无；有发布命名 PR | 远程控制与 Windows 修复方向明确；8 条 PR 均关闭，但合并及实机验证信息不足 |
| **NanoClaw** | 3 | 6 | 无 | 3 条问题报告均有对应修复提案；更新回滚安全值得优先审查，全部 PR 仍开放 |
| **CoPaw** | 8 | 6 | 无 | 反馈具体、修复覆盖多；通道路由泄漏、旧数据兼容与备份失败尚待闭环 |
| **PicoClaw** | 1 | 1 | 无 | 小规模维护窗口；搜索摘要错配已有修复提案，供应商集成仍处需求阶段 |
| NullClaw | 0 | 0 | 无活动记录 | 单日无活动，无法判断长期健康度 |
| IronClaw | 0 | 0 | 无活动记录 | 同上 |
| TinyClaw | 0 | 0 | 无活动记录 | 同上 |
| Moltis | 0 | 0 | 无活动记录 | 同上 |
| ZeptoClaw | 0 | 0 | 无活动记录 | 同上 |

**集中度观察**：前四个项目贡献 **198 条 PR 更新，占总量约 90%**。这反映当前窗口的开发集中度，不等同于用户规模、贡献者规模或长期市场份额。

**数据归属提醒**：NanoClaw 的项目标识与条目仓库路径不一致；CoPaw 条目链接指向 `agentscope-ai/QwenPaw`。正式尽调前应核实仓库归属，避免混用历史数据。

## 3. OpenClaw 在生态中的定位

### 优势：覆盖面广、集成链路复杂，修复活动密集

- **本窗口 PR 活跃度领先**：79 条 PR 更新，高于 Hermes Agent 的 50 条、ZeroClaw 的 35 条和 NanoBot 的 34 条。
- **产品链路覆盖较广**：可见活动涉及 Gateway、ACP 原生 Agent、模型路由、持久记忆、cron、桌面与移动语音，以及 Wear OS 消息恢复。其定位更接近综合个人助手平台，而非单一聊天界面或工具执行器。
- **具备较大的发布协作规模信号**：正式版说明列出 180 名贡献者、3,184 条 PR 和 3,466 次提交，但这些是该发布说明的规模数据，不能当作当日贡献量。

### 技术路线差异

| 对照项目 | OpenClaw 的相对侧重 |
|---|---|
| **Hermes Agent** | OpenClaw 更突出 Gateway、ACP 与跨设备执行连续性；Hermes 当日更突出多 Profile、插件、Desktop 和多 Agent 工作流 |
| **ZeroClaw** | OpenClaw 更突出既有集成链路的稳定化；ZeroClaw 更集中于内核职责拆分、事件持久化契约与存储实现 |
| **NanoBot** | OpenClaw 的跨端、认证与后台运行议题更多；NanoBot 更集中于 WebUI、模型适配、工具接口和运行开销优化 |
| **LobsterAI** | OpenClaw 呈现更广的通用助手集成面；LobsterAI 当前信号更集中于远程操作、付费确认和桌面连接体验 |

### 社区规模与风险边界

**可以确认 OpenClaw 当日开发活动领先，但不能确认其社区总规模最大。** 数据缺少可比的总贡献者、活跃用户、下载量及长期留存指标；Issue 评论量也普遍较低，无法形成可信热度排名。

其主要代价是复杂性：会话、记忆、认证、任务调度和多端状态相互关联，发布回归可能影响多条关键路径。**对生产用户而言，OpenClaw 的评估重点应是升级与恢复能力，而不只是功能覆盖。**

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与横向判断 |
|---|---|---|
| **会话与历史完整性** | OpenClaw、NanoBot、Hermes、ZeroClaw、CoPaw | 迁移旧会话、压缩失败保留历史、避免上下文重置、统一事件存储与时间戳兼容；持久状态已成为核心基础设施 |
| **无人值守任务可靠性** | OpenClaw、Hermes、CoPaw、LobsterAI | 后台进程不被错误终止、运行预算有效、重启后续跑、通道容量可恢复、任务可取消 |
| **授权、审批与身份边界** | OpenClaw、Hermes、ZeroClaw、LobsterAI | 操作者身份明确、OAuth 刷新可恢复、审批参数完整可信、远程付费操作可批准或取消 |
| **模型兼容与配置一致性** | OpenClaw、NanoBot、CoPaw、PicoClaw | 原生模型路由、Bedrock 参数差异、供应商白名单与 UI 一致、具名兼容提供商；“可配置”必须转化为“可运行” |
| **跨端与低摩擦交互** | OpenClaw、NanoBot、Hermes、LobsterAI、ZeroClaw | 手机认证、移动布局、实时语音、远程审批、浏览器直达会话，降低跨设备操作成本 |
| **测试、更新与发布保障** | NanoClaw、CoPaw、ZeroClaw、NanoBot、LobsterAI | 回滚快照隔离、桌面构建前移、补齐 CI 覆盖、浏览器回归及 Windows 实机验证 |

其中最值得优先投入的是前三项：它们直接决定智能体能否从“有人看守的演示”进入“可委托的长期运行”。

## 5. 差异化定位分析

*以下依据当日可见研发信号归纳，不代表各项目完整能力边界。*

| 项目 | 功能侧重 | 更匹配的用户或场景 | 可见技术特征 |
|---|---|---|---|
| **OpenClaw** | 跨端通用助手、记忆与后台自动化 | 需要多入口、长期上下文和复杂执行链路的用户 | Gateway、ACP Agent、会话状态与渠道恢复 |
| **Hermes Agent** | 多 Agent/Profile、桌面工作台与插件 | 多角色协作、插件开发、桌面与消息渠道并用 | Profile 生命周期、插件 API、SQLite 与调度控制 |
| **NanoBot** | WebUI、模型调用与工具体验 | 重视操作便利和运行效率的开发者、个人用户 | 延迟加载、提示缓存、图片复用、工具接口调整 |
| **ZeroClaw** | 会话基础设施、审批与运行边界 | 关注可扩展性、存储抽象和监督执行的开发者 | Kernel 分层、事件契约、SQLite/JSONL 后端 |
| **LobsterAI** | 桌面与移动远程操作 | 跨设备办公、企业通讯连接、付费媒体生成 | 连接器 CLI、远程确认协议、云同步管理 |
| **CoPaw** | 消息渠道、浏览器与决策模型 | 飞书等渠道中的日常自动化和模型配置场景 | Channel worker 路由管理、浏览器超时、供应商能力校验 |
| **NanoClaw** | 安装、更新和部署可靠性 | 自部署用户及贡献者 | 流式输出解码、快照回滚、测试隔离与代理镜像维护 |
| **PicoClaw** | 检索正确性与模型服务接入 | 使用搜索工具和兼容模型服务的用户 | 搜索结果解析、OpenAI 兼容提供商入口 |

其余五个项目本窗口没有活动，**不宜仅依据名称推断其架构或目标用户**。

## 6. 社区热度与成熟度

### 活跃度分层

1. **高频开发层：OpenClaw、Hermes Agent、ZeroClaw、NanoBot**  
   均有 34 条以上 PR 更新，但阶段不同：OpenClaw 和 Hermes 以发布或重设计后的稳定化为主；ZeroClaw 处于集中架构改造；NanoBot 则兼有体验快迭代和性能优化。

2. **定向改进层：LobsterAI、CoPaw、NanoClaw**  
   活动规模较小但方向集中，分别偏向远程产品体验、运行兼容性和工程可靠性。

3. **低活动或观察层：PicoClaw 及五个无活动项目**  
   单日样本不足以判断维护衰退，也不足以证明项目已稳定成熟。

### 成熟度不能由热度替代

- **广覆盖不等于稳定**：OpenClaw、Hermes 暴露的跨模块状态问题，说明能力丰富后仍需强化故障隔离。
- **高 PR 数不等于高交付量**：ZeroClaw 的大量在途架构变更，需要观察依赖顺序、集成测试和发布结果。
- **问题有修复提案，不等于闭环完成**：NanoClaw、CoPaw 等项目已有明确修复路径，但仍缺少合并、发布及用户验证证据。
- **评论少不等于需求弱**：多数议题只有 0–4 条评论，当前更适合按影响面和复现质量判断优先级，而不是按互动量排序。

## 7. 值得关注的趋势信号

### 1. 智能体的差异化正在转向“状态工程”
会话压缩、数据库锁、历史迁移、重连绑定和事件存储在多个项目同时出现。对开发者而言，应将**状态一致性、失败不推进、恢复可验证**纳入核心设计，而非作为后期补丁。

### 2. 人工审批本身正在成为安全边界
ZeroClaw 的参数截断与富文本呈现、OpenClaw 的操作人身份问题，以及 LobsterAI 的远程付费确认，说明“有审批按钮”并不充分。审批系统需要确保**真实参数可完整查看、操作人与请求版本可核验、授权范围明确**。

### 3. 自动化价值取决于完整任务生命周期
用户开始要求重启续跑、账号恢复后恢复任务、预算有效、后台进程存活以及可靠取消。调度器应围绕“接受—执行—中断—恢复—取消—审计”设计，而不只是提供 cron 入口。

### 4. 模型适配需要从接口兼容走向能力协商
Bedrock 参数差异、模型路由和供应商白名单问题表明，统一 API 格式不足以保证实际可用。值得建设模型级能力元数据、参数过滤、配置预检及回归测试矩阵。

### 5. 产品化越快，兼容与发布纪律越重要
桌面重设计、工具退役、存储 API 调整和云同步入口变化都会影响既有工作流。迁移指南、插件契约、跨平台测试和明确的修复版本映射，正在成为生态成熟度的重要指标。

**决策建议**：选型时优先验证四类场景——**旧数据升级、长任务失败恢复、审批信息保真、跨端重连一致性**。本轮数据中，OpenClaw 值得作为综合能力参照，Hermes 值得关注多 Agent 与插件工作流，ZeroClaw 值得关注基础设施设计；但生产采用都应以目标版本实测为准，不宜把社区活跃度直接转换为可靠性结论。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-03

> 项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)  
> 统计口径：所提供的过去 24 小时更新数据，条目日期主要为 2026-12-02。PR 共 34 条，仅提供其中 20 条的详情；`CLOSED` 不等于已合并，以下不将关闭状态直接视为功能已上线。PR 评论数缺失，不能据此判定讨论热度。

## 1. 今日速览

NanoBot 今日开发活跃度较高：过去 24 小时有 **34 条 PR 更新、2 条 Issue 更新**，其中 29 条 PR 已合并或关闭、5 条仍待处理，暂无新版本发布。可见变更集中于 **WebUI 体验打磨、Bedrock 模型兼容性、运行性能与工具接口调整**，体现出持续完善产品体验和底层能力的节奏。稳定性方面，Bedrock 请求失败问题已有对应关闭的修复 PR，但会话压缩失败可能损伤历史记录的问题仍处于修复待审阶段，应优先关注。整体呈现“高频迭代、修复跟进及时”的状态，但界面回归和工具接口迁移风险仍值得警惕。  
相关入口：[PR 列表](https://github.com/HKUDS/nanobot/pulls) · [Issue 列表](https://github.com/HKUDS/nanobot/issues)

## 2. 项目进展

### 模型接入与性能：重点改善兼容性及重复开销

| 重要 PR | 状态 | 进展与影响 |
|---|---|---|
| [#6913 Bedrock Claude 参数兼容修复](https://github.com/HKUDS/nanobot/pull/6913) | CLOSED | 针对部分 Claude 模型拒绝 `temperature`、推理强度参数不兼容的问题调整请求参数；关联 Issue #6912 已关闭。直接关系到受影响模型能否正常调用。 |
| [#6904 Bedrock 提示前缀缓存](https://github.com/HKUDS/nanobot/pull/6904) | CLOSED | 为受支持的 Claude 模型添加缓存检查点，旨在减少工具循环中对不变前缀的重复计费；未提供实际成本降幅。 |
| [#6898 复用内联图片编码](https://github.com/HKUDS/nanobot/pull/6898) | CLOSED | 跨工具轮次复用图片编码结果，减少同一图片被反复处理的本地准备开销。 |
| [#6919 网关与 CLI 延迟加载优化](https://github.com/HKUDS/nanobot/pull/6919) | CLOSED | 延后交互式 CLI 依赖导入及 tokenizer 初始化，并释放空闲 tokenizer，旨在降低非交互网关的无效加载开销。 |

### 工具与配置：减少操作摩擦，但存在迁移风险

- **文件编辑工具调整**：[PR #6915](https://github.com/HKUDS/nanobot/pull/6915)（CLOSED）将普通对话、子智能体和 Dream 中的局部文件编辑转向 `apply_patch`，退役 `edit_file`，且不保留别名。**这是需要重点核验的兼容性变化**：若进入目标版本，自定义提示、技能或工作流中的旧工具调用需要更新；`replace` 仍要求唯一精确匹配。
- **运行设置即时生效**：[PR #6907](https://github.com/HKUDS/nanobot/pull/6907)（CLOSED）针对“保存设置即要求重启”、残留重启提示及无关保存可能触发引擎重启等问题作出调整，有助于降低配置过程对运行中任务的干扰。
- **工作区说明简化**：[PR #6918](https://github.com/HKUDS/nanobot/pull/6918)（CLOSED）精简默认 `AGENTS.md`，将其聚焦于项目专属规则；摘要明确说明无运行时变化。

### WebUI：从布局完善推进到跨平台细节

- **移动端布局与输入体验**：[PR #6920](https://github.com/HKUDS/nanobot/pull/6920)（CLOSED）调整聊天布局、输入框、顶部栏及底部面板；随后 [PR #6924](https://github.com/HKUDS/nanobot/pull/6924)（CLOSED）修复输入框水平内边距回归，说明快速迭代同时带来了样式作用域风险。
- **工作区目录选择更贴近宿主环境**：[PR #6909](https://github.com/HKUDS/nanobot/pull/6909)（CLOSED）展示运行 NanoBot 的主机位置，而非依据浏览器操作系统推断，利于远程访问场景。
- **浏览器回归与 CI 优化**：[PR #6914](https://github.com/HKUDS/nanobot/pull/6914)（CLOSED）修正与新交互行为不匹配的浏览器测试，并减少重复测试工作。

**进展判断：**今日更像一次覆盖面较广的增量完善，而非单一重大功能交付；由于没有新版本、合并状态及性能实测数据，尚不能量化正式版本的收益。

## 3. 社区热点

**当前数据不足以形成可靠的“讨论热度榜”**：两条 Issue 均为 0 👍，仅 #6912 显示 1 条评论；PR 评论数均为 `undefined`。以下按可观察互动及实际影响筛选，而非按热度排名。

| 关注主题 | 可见互动 | 背后诉求 |
|---|---|---|
| [Issue #6912：Bedrock 新 Claude 模型请求失败](https://github.com/HKUDS/nanobot/issues/6912) | 1 条评论，0 👍，已关闭 | 用户首先需要接入层正确适配不同模型的参数约束，而非仅支持模型名称。关联 [PR #6913](https://github.com/HKUDS/nanobot/pull/6913) 摘要称保留了报告者已测试补丁的原始提交与署名，体现出用户参与修复的协作信号。 |
| [Issue #6925：本地 GPU 检测与使用](https://github.com/HKUDS/nanobot/issues/6925) | 0 条评论，0 👍，开放中 | 希望明确本机 GPU 是否可用、状态如何，以及本地 AI 工作负载能否实际利用硬件加速。 |
| [PR #6926：压缩失败时保留会话历史](https://github.com/HKUDS/nanobot/pull/6926) | 评论数未知，开放中 | 反映长会话用户对历史完整性和失败可恢复性的需求，影响比视觉改进更直接。 |

## 4. Bug 与稳定性

以下按潜在影响排序，属于分析性分级，并非项目官方严重度。

| 严重程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：历史完整性风险** | 压缩 303 条消息失败后仍报告成功，并以 16,000 字符的转录切片替代模型摘要提交，可能破坏预期的会话归档语义。 | [PR #6926](https://github.com/HKUDS/nanobot/pull/6926) **OPEN**；拟在失败时保留消息、原检查点及归档位置。 |
| **高：特定模型无法调用** | Bedrock 对所报告的 Claude Opus 4.8、Claude 5 模型拒绝 `temperature`；Opus 4.7 的命名推理强度设置也存在不兼容。 | [Issue #6912](https://github.com/HKUDS/nanobot/issues/6912) 已关闭；对应 [PR #6913](https://github.com/HKUDS/nanobot/pull/6913) 为 CLOSED，是否已合并需核验。 |
| **中：设置操作干扰运行** | 重启提示残留，原生宿主上后续无关保存甚至可能触发引擎重启。 | 已有 [PR #6907](https://github.com/HKUDS/nanobot/pull/6907)，CLOSED。 |
| **中：macOS 操作不可点击** | 全尺寸窗口中部分标题栏按钮看似可用但无响应，涉及原生拖拽覆盖层与交互区域的冲突。 | 已有 [PR #6921](https://github.com/HKUDS/nanobot/pull/6921)，**OPEN**。 |
| **低：输入框样式回归** | 样式规则失去页面作用域，导致占位文字、光标和草稿贴近输入框边缘。 | 已有 [PR #6924](https://github.com/HKUDS/nanobot/pull/6924)，CLOSED。 |
| **低：侧栏选中态错位** | 被动调整尺寸时，高亮动画追逐变化中的位置，影响视觉稳定性。 | 已有 [PR #6906](https://github.com/HKUDS/nanobot/pull/6906)，CLOSED；摘要明确仅覆盖更广泛动效问题中的侧栏部分。 |

本批数据未提供明确的进程崩溃报告；风险主要集中在数据完整性、请求兼容性及界面回归。

## 5. 功能请求与路线图信号

- **本地 GPU 感知与加速：需求已提出，实施信号尚弱。**  
  [Issue #6925](https://github.com/HKUDS/nanobot/issues/6925) 希望增加 GPU 检测、状态展示及受支持场景下的加速使用。当前没有提供关联实现 PR，不能据此判断会进入下一版本；建议先界定“检测展示”与“推理后端调度”的范围。

- **话题标题随任务变化：已有实现候选。**  
  [PR #6922](https://github.com/HKUDS/nanobot/pull/6922)（OPEN，P1）提出通过后台请求，在任务明确或切换时更新标题。相较纯需求 Issue，它更接近交付，但后台请求成本、误改名体验及最终合并情况仍需观察。

- **跨浏览器 Liquid Glass 视觉系统：已有实现候选，但偏体验增强。**  
  [PR #6927](https://github.com/HKUDS/nanobot/pull/6927)（OPEN，P2）覆盖浮动界面、弹窗、抽屉和提示，并声称不新增依赖。是否进入下一版本取决于审查结果及浏览器兼容性验证。

- **近期更应优先验证可靠性修复。**  
  从用户影响看，[会话历史保护 #6926](https://github.com/HKUDS/nanobot/pull/6926) 和 [macOS 标题栏交互 #6921](https://github.com/HKUDS/nanobot/pull/6921) 比视觉增强更具紧迫性；这是优先级建议，不代表维护者的发布承诺。

## 6. 用户反馈摘要

> 未提供 Issue 评论正文，无法提炼评论中的具体评价或满意度；以下仅依据 Issue 描述与 PR 摘要归纳，不将其包装为用户原话。

- **模型“可选”不等于“可用”。** Bedrock 用户的实际痛点是普通聊天请求也会因参数不兼容而失败，说明多模型支持需要覆盖模型级参数差异。证据：[Issue #6912](https://github.com/HKUDS/nanobot/issues/6912)。
- **用户希望看见本地算力是否真正被利用。** GPU 需求不仅关乎速度，也关乎资源可见性和部署判断；当前材料尚未证明所有本地工作负载均未使用 GPU。证据：[Issue #6925](https://github.com/HKUDS/nanobot/issues/6925)。
- **长任务对失败恢复有更高要求。** 会话压缩案例表明，“失败后不损伤已有状态”应优先于表面完成压缩；这是 PR 中披露的问题，不是已提供的 Issue 评论反馈。证据：[PR #6926](https://github.com/HKUDS/nanobot/pull/6926)。

## 7. 待处理积压与维护建议

**无法确认长期未响应积压。** 所展示条目均创建或更新于 2026-12-02，缺少更早的开放时间、维护者回应和评审记录。以下是当前待跟进项，而非“长期无人处理”清单。

| 待跟进项 | 建议 |
|---|---|
| [#6926 会话压缩失败保护](https://github.com/HKUDS/nanobot/pull/6926) | 优先评审失败路径，验证消息、检查点及归档位置均不被错误推进。 |
| [#6921 macOS 标题栏点击修复](https://github.com/HKUDS/nanobot/pull/6921) | 覆盖不同窗口宽度、工具栏内容和会话状态，验证拖拽区与按钮区不会冲突。 |
| [#6925 本地 GPU 检测需求](https://github.com/HKUDS/nanobot/issues/6925) | 明确支持的平台、检测范围及加速后端，避免将资源展示误解为自动推理加速。 |
| [#6915 编辑工具接口调整](https://github.com/HKUDS/nanobot/pull/6915) | 若确认合并并计划发布，应提供迁移说明，明确旧工具无别名兼容及新调用方式。 |
| [全部开放 PR](https://github.com/HKUDS/nanobot/pulls) | 概览显示 5 条待处理，但详情仅展示 4 条 OPEN PR；需补齐未展示条目，才能完整评估待办风险。 |

**健康度结论：**NanoBot 当前表现为高频维护和多方向完善，用户报告到修复关联的链路较清晰；下一阶段的关键，是优先闭环历史完整性风险、验证跨平台交互回归，并为工具接口变化提供明确的发布与迁移边界。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-03**  
项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> **统计口径**：依据提供的过去 24 小时数据：50 条 Issue 更新、50 条 PR 更新及 1 个最新 Release。详情仅展示其中 30 条 Issue、20 条 PR；PR 评论数缺失，未提供评论正文及明确的合并记录。因此，下文区分“已关闭”“待合并”和“已发布”，不将关闭等同于修复上线。

## 1. 今日速览

过去 24 小时，项目有 **50 条 Issue 更新、50 条 PR 更新**，开发与问题反馈活跃；其中 Issue 新开/活跃 48 条、关闭 2 条，PR 待合并 43 条、合并或关闭 7 条。可见活动主要集中在 **Desktop 重设计后的回归修复、多 Profile 隔离、Gateway 持久化与运行可靠性**，反映项目正处于界面升级后的稳定化阶段。多个问题已有对应修复 PR，但大多仍为 OPEN，暂不能视为已交付。最新版本为 **12 月 1 日发布的 v0.23.6**；当前可见 Issue 最高仅 1 条评论，说明反馈覆盖面广，但不足以认定出现高热度讨论。  
相关链接：[Issues](https://github.com/NousResearch/hermes-agent/issues) · [PRs](https://github.com/NousResearch/hermes-agent/pulls) · [v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

## 2. 版本发布

### [v0.23.6：稳定版本汇总发布](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

| 项目 | 内容 |
|---|---|
| 实际发布日期 | **2026-12-01**，不是日报当日 |
| 发布定位 | Patch release，将 v0.23.5 以来约 **586 个已合并 PR** 汇总为稳定版本 |
| 分发范围 | GitHub Release（CLI、安装器）、Microsoft Store、Docker、Hermes Cloud |
| 详细说明 | 完整精选变更说明计划随 **v0.24.0** 提供 |
| 破坏性变更 | 当前 Release 说明**未列出**，不能据此断言不存在 |

**升级与迁移注意事项：**

- **插件开发者应重点验证存储接口兼容性。** 社区报告，原先在 v0.23.1 使用的语音/陪伴平台插件，在适配 v0.23.6 存储接口时遇到公共 API 缺口，涉及会话读取、切换、审批及后台助手调用。这是兼容性风险信号，并非已确认的全局破坏性变更。[Issue #162930](https://github.com/NousResearch/hermes-agent/issues/162930)
- **Desktop 用户应回归验证核心工作流。** 已有 v0.23.6+511 环境报告本地皮肤 CSS 不生效；重设计界面还收到会话列表、头像和置顶等问题反馈。建议升级前备份配置及会话数据，升级后检查多 Profile、插件 UI 和聊天路由。[Issue #162979](https://github.com/NousResearch/hermes-agent/issues/162979) · [Issue #162981](https://github.com/NousResearch/hermes-agent/issues/162981)

## 3. 项目进展

### 已关闭事项：有处理动作，但交付状态仍需核实

| 条目 | 推进内容与当前判断 |
|---|---|
| [PR #162983](https://github.com/NousResearch/hermes-agent/pull/162983) | Desktop 重设计后续整合，涵盖工作台模式、256 种 Agent orb 图标及侧栏/Gateway 修复。状态为 **CLOSED**，未提供是否合并的信息，不能计入已上线成果。 |
| [PR #162989](https://github.com/NousResearch/hermes-agent/pull/162989) | 自动格式化 PR，已关闭。该工作流既可能自动合并，也可能因 CI 或主分支变化自动关闭，无法确认合并结果。 |
| [Issue #162954](https://github.com/NousResearch/hermes-agent/issues/162954) | Kanban 工具不允许创建无负责人 triage 卡的问题已关闭，但对应 [修复 PR #162985](https://github.com/NousResearch/hermes-agent/pull/162985) 仍 OPEN，需核对关闭原因与最终交付状态。 |
| [Issue #162880](https://github.com/NousResearch/hermes-agent/issues/162880) | GitHub 套餐不支持分支规则 API 时，被误报为认证失败的问题已关闭；所给数据未展示修复提交或 PR。 |

### 待合并进展：稳定性修复较集中

- **持久化性能**：通过覆盖索引处理本地策略回执的目标查询与启动扫描，避免读取、解析大量 JSON 快照。[PR #162980](https://github.com/NousResearch/hermes-agent/pull/162980)
- **数据库可靠性**：修复 `read_file` 读取进程已打开的 SQLite 数据库时，可能释放进程文件锁的问题。[PR #162974](https://github.com/NousResearch/hermes-agent/pull/162974)
- **后台任务可观测性**：同步断线重连、重新绑定及工具事件后的后台进程栏，并补充侧栏运行状态指示。[PR #162988](https://github.com/NousResearch/hermes-agent/pull/162988) · [PR #162976](https://github.com/NousResearch/hermes-agent/pull/162976)
- **调度控制**：增加精确 Job ID 查询、受保护的暂停/恢复接口和持久化幂等回执。[PR #162987](https://github.com/NousResearch/hermes-agent/pull/162987)

**进展判断**：当天可确认的是一批具体修复方案进入评审，而不是大批功能已经交付。由于 7 条“合并/关闭”记录未完整展示，也未区分两种状态，无法准确计算实际合并产出。

## 4. 社区热点

可见 Issue 的评论上限仅 **1 条**，PR 评论数为 `undefined`，因此以下是“相对活跃或影响较大”的议题，而非高讨论量排行榜。

| 议题 | 可见互动 | 背后诉求 |
|---|---|---|
| [删除 Profile 后持续输出 FATAL：#162896](https://github.com/NousResearch/hermes-agent/issues/162896) | **1 评论、1 👍**，展示列表中反应最多 | 多 Agent 长期运行时，删除 Profile 应完整清理资源，不应依赖重启 Gateway 恢复。 |
| [启动扫描读取全部策略回执：#162953](https://github.com/NousResearch/hermes-agent/issues/162953) | 1 评论 | 历史数据增长后，启动性能不应被大型回执快照拖累；已有 [PR #162980](https://github.com/NousResearch/hermes-agent/pull/162980)。 |
| [终端误判 heredoc 中的 `&`：#162946](https://github.com/NousResearch/hermes-agent/issues/162946) | 1 评论 | 安全防护需要理解命令语法，避免拦截正常脚本执行。 |
| [删除 Profile 导致其他 Agent 丢失工具：#162927](https://github.com/NousResearch/hermes-agent/issues/162927) | 1 评论 | 用户期待 Profile 的生命周期和工具权限真正隔离，尤其不能影响进行中的会话。 |
| [Telegram DM Topics 澄清按钮失效：#162919](https://github.com/NousResearch/hermes-agent/issues/162919) | 1 评论 | 澄清、审批等关键交互需要兼容平台新消息形态。 |

另一个明显信号是 **Desktop 重设计反馈成簇出现**，覆盖头像、置顶、聊天列表、皮肤和布局。它说明重设计已进入真实使用场景的检验阶段，但不能把同一贡献者的多项反馈当成广泛用户投票。[相关示例：#162968](https://github.com/NousResearch/hermes-agent/issues/162968) · [#162940](https://github.com/NousResearch/hermes-agent/issues/162940)

## 5. Bug 与稳定性

以下按潜在影响排序，**为日报分析优先级，不替代仓库 P2/P3 标签**。“未见 fix PR”仅指提供的数据中未展示。

### 高优先级：数据、凭据和消息边界

| 问题 | 风险 | 修复状态 |
|---|---|---|
| [SQLite 文件锁被释放，PR #162974](https://github.com/NousResearch/hermes-agent/pull/162974) | 涉及 `state.db`、`kanban.db` 或插件数据库的锁保护，值得优先验证；当前未提供实际数据损坏证据。 | **修复 PR OPEN** |
| [群聊面板重连后指向私聊，#162981](https://github.com/NousResearch/hermes-agent/issues/162981) | 用户发给群组的消息进入同 Profile 私聊，属于消息路由与会话边界错误。 | 未见 fix PR |
| [借用 OAuth 凭据刷新后无法回写，#162931](https://github.com/NousResearch/hermes-agent/issues/162931) | 根目录不可写时仍消耗一次性刷新令牌，后续刷新可能导致登录失效。 | 未见 fix PR |
| [大文件引用触发压缩循环并重置会话，#162934](https://github.com/NousResearch/hermes-agent/issues/162934) | 已接受的上下文无法压缩，最终触发 `session_reset`，丢失工作上下文。 | 未见 fix PR |

### 中高优先级：长任务与多 Profile 可靠性

| 问题 | 风险 | 修复状态 |
|---|---|---|
| [运行预算未限制挂起调用，#162947](https://github.com/NousResearch/hermes-agent/issues/162947) | 报告中 160 秒预算实际运行约 1,020 秒，削弱自动化耗时控制。 | 未见 fix PR |
| [删除 Profile 后每 5 秒输出 FATAL，#162896](https://github.com/NousResearch/hermes-agent/issues/162896) | 残留 SessionDB 句柄持续报错，直到 Gateway 重启。 | 未见 fix PR |
| [删除 Profile 影响其他 Agent 工具，#162927](https://github.com/NousResearch/hermes-agent/issues/162927) | 剩余 Bot Chat 静默失去 `message_agent`，跨 Profile 状态耦合明显。 | 未见 fix PR |
| [命名 Profile 加载默认 Profile 插件 UI，#162941](https://github.com/NousResearch/hermes-agent/issues/162941) | 不同插件版本可能发生前后端不匹配。 | 未见 fix PR |
| [安全模式配置视图不一致，#162977](https://github.com/NousResearch/hermes-agent/issues/162977) | 原始配置与忽略用户配置后的视图混用，导致 Kanban 能力不刷新。 | 未见 fix PR |

### 中优先级：性能、集成和界面回归

- **Gateway 启动扫描放大开销**：已有覆盖索引修复提案。[Issue #162953](https://github.com/NousResearch/hermes-agent/issues/162953) → [PR #162980，OPEN](https://github.com/NousResearch/hermes-agent/pull/162980)
- **定时任务挤入普通聊天列表**：已有排除 routine run 的修复。[Issue #162955](https://github.com/NousResearch/hermes-agent/issues/162955) → [PR #162990，OPEN](https://github.com/NousResearch/hermes-agent/pull/162990)
- **重设计界面不显示头像**：已有相关的头像与图标同步 PR，但仍需验证是否完整覆盖该问题。[Issue #162968](https://github.com/NousResearch/hermes-agent/issues/162968) · [PR #162994，OPEN](https://github.com/NousResearch/hermes-agent/pull/162994)
- **Buzz 静默连接每 300 秒被拆断、Telegram 澄清按钮失败**：均影响聊天渠道的连续使用，未见对应修复 PR。[Issue #162952](https://github.com/NousResearch/hermes-agent/issues/162952) · [Issue #162919](https://github.com/NousResearch/hermes-agent/issues/162919)
- **会话费用变为未知、引用验证误判**：分别涉及缺少缓存价格字段，以及 URL 含 `)` 的边界情况，未见 fix PR。[Issue #162960](https://github.com/NousResearch/hermes-agent/issues/162960) · [Issue #162945](https://github.com/NousResearch/hermes-agent/issues/162945)

**依赖安全维护**：FFmpeg 升级至 9.1、TUI 的 `ws` 升级至 8.23.0 均有 OPEN PR。前者声明修复四项 CVE，后者关联公开安全公告；均不应视为已随稳定版交付。[PR #162995](https://github.com/NousResearch/hermes-agent/pull/162995) · [PR #162978](https://github.com/NousResearch/hermes-agent/pull/162978)

## 6. 功能请求与路线图信号

| 方向 | 需求与进展 | 下一版本信号 |
|---|---|---|
| 每个 Agent 独立语音偏好 | “Read replies aloud”从机器级改为 Agent 级。[PR #163004](https://github.com/NousResearch/hermes-agent/pull/163004) | **较强**：已有实现，待评审 |
| 更可靠的定时任务管理 | 精确 Job 控制、幂等请求及隔离保障。[PR #162987](https://github.com/NousResearch/hermes-agent/pull/162987) | **较强**：已有实现 |
| 重启后低风险任务自动续跑 | 默认继续只读/本地工作，仅外部副作用需询问。[Issue #162975](https://github.com/NousResearch/hermes-agent/issues/162975) | **待设计**：涉及恢复与授权边界 |
| 飞书单轮聚合进度卡 | 用一张持续更新的卡片替代每次工具调用发卡；提出者称已有小补丁，但未见 PR。[Issue #162950](https://github.com/NousResearch/hermes-agent/issues/162950) | **中等**：需求具体，交付未确认 |
| 语音/陪伴插件公共 API | 提供会话、澄清、审批及后台助手的稳定扩展接口。[Issue #162930](https://github.com/NousResearch/hermes-agent/issues/162930) | **中长期**：生态接口诉求 |
| 用户主题提供强调色 | 从预设主题迈向自定义品牌色。[Issue #162982](https://github.com/NousResearch/hermes-agent/issues/162982) | **较弱**：仅见需求 |

整体方向是：**多 Agent 个性化、长任务可控性及平台插件可扩展性**。这些是开发信号，而非 v0.24.0 的已承诺范围。

## 7. 用户反馈摘要

> 未提供评论正文，以下从 Issue 描述中的使用场景提炼，不能作为评论情绪或满意度统计。

- **“多 Agent”已是实际工作方式。** 有用户在默认 Agent 加四个命名 Profile 的环境中使用 Bot Chat，删除部分 Profile 却影响其他会话。用户需要的是独立、可预测的管理行为。[Issue #162927](https://github.com/NousResearch/hermes-agent/issues/162927)
- **重连后应恢复原来的工作现场。** 群聊绑定错误和后台进程栏同步修复说明，用户关注的不只是能否连上，而是聊天目标、任务状态是否保持一致。[Issue #162981](https://github.com/NousResearch/hermes-agent/issues/162981) · [PR #162988](https://github.com/NousResearch/hermes-agent/pull/162988)
- **个人助手需要“少打扰”。** 飞书每次工具调用发卡造成消息洪泛，Gateway 重启后的人工选择也被认为打断工作。[Issue #162950](https://github.com/NousResearch/hermes-agent/issues/162950) · [Issue #162975](https://github.com/NousResearch/hermes-agent/issues/162975)
- **桌面用户首先关注已有能力不退化。** 头像、皮肤 CSS、置顶和普通聊天列表均有回归反馈；视觉升级需要与原有工作流完整性同步验证。[Issue #162968](https://github.com/NousResearch/hermes-agent/issues/162968) · [Issue #162979](https://github.com/NousResearch/hermes-agent/issues/162979) · [Issue #162940](https://github.com/NousResearch/hermes-agent/issues/162940)

数据未包含明确的正向评价，不能据此推断整体满意度下降。

## 8. 待处理积压

**无法识别“长期未响应”条目**：展示的 Issue/PR 均创建并更新于 12 月 2 日，也缺少维护者回复与评审记录。以下是建议重点跟踪的新近未决事项，而非确认的历史积压：

| 建议关注 | 原因与下一步 |
|---|---|
| [OAuth 回写失败 #162931](https://github.com/NousResearch/hermes-agent/issues/162931) | 优先复现权限受限场景，明确刷新前的可写性检查和失败恢复策略。 |
| [群聊路由错误 #162981](https://github.com/NousResearch/hermes-agent/issues/162981) | 补充重连、重新打开面板和切换会话的绑定回归测试。 |
| [SQLite 锁修复 PR #162974](https://github.com/NousResearch/hermes-agent/pull/162974) | 优先进行并发与跨平台审查，验证不会破坏数据库锁语义。 |
| [运行预算失效 #162947](https://github.com/NousResearch/hermes-agent/issues/162947) | 明确总预算、单次 API 超时和 stale watchdog 的优先关系。 |
| [Kanban 已关闭 Issue #162954](https://github.com/NousResearch/hermes-agent/issues/162954) / [OPEN PR #162985](https://github.com/NousResearch/hermes-agent/pull/162985) | 核实关闭理由，避免问题状态与实际可用版本脱节。 |
| [FFmpeg PR #162995](https://github.com/NousResearch/hermes-agent/pull/162995) / [TUI PR #162978](https://github.com/NousResearch/hermes-agent/pull/162978) | 确认安全依赖更新的合并、发布及用户获取路径。 |

### 健康度结论

**项目贡献活跃、问题定位具体，多个反馈能迅速形成修复提案；当前主要风险在于修复尚未交付，以及 Desktop 重设计和多 Profile 生命周期管理暴露的状态一致性问题。** 下一观察窗口应优先检查高影响修复的合并与发布情况，而不只是 PR 数量增长。相关跟踪：[PR 列表](https://github.com/NousResearch/hermes-agent/pulls) · [Release 列表](https://github.com/NousResearch/hermes-agent/releases)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报｜2026-12-03

> 统计范围：所提供的过去 24 小时 GitHub 数据。相关条目的创建、更新时间均标记为 2026-12-02；以下不推断未提供的评论内容、维护者反馈或合并计划。

## 1. 今日速览

过去 24 小时，PicoClaw 有 **1 条 Issue、1 条 PR 更新**，均处于开放状态，无合并、关闭或新版本发布记录，整体活跃度偏低。当前工作集中在两方面：修复 DuckDuckGo 搜索结果与摘要错配，以及增加具名的 OpenAI 兼容模型提供商。前者已有待合并修复 PR，后者仍处于功能提案阶段，尚未看到实现或维护者确认。现有样本不足以判断项目长期健康趋势，但搜索数据准确性问题值得优先审查。  
相关：[修复 PR #3483](https://github.com/sipeed/picoclaw/pull/3483) · [功能请求 #3484](https://github.com/sipeed/picoclaw/issues/3484)

## 2. 项目进展

### 尚无已落地变更，搜索结果修复进入待审查阶段

今日数据中没有已合并或已关闭的重要 PR，因此**无法确认主分支新增了功能或修复**。

开放的 [PR #3483：fix(web): keep DuckDuckGo snippets with their results](https://github.com/sipeed/picoclaw/pull/3483) 针对搜索结果解析逻辑提出修复：当前实现分别收集链接和摘要，当某条结果缺少摘要时，后续摘要可能被错误地配给前一条链接。

这项工作意在改善搜索结果的内容对应关系，而非扩展功能。其价值在于降低智能体使用错误来源上下文的风险；实际效果仍需代码审查、测试及合并确认。

## 3. 社区热点

当前没有足够证据表明存在高热度讨论，两条更新更适合视为今日关注点：

| 关注点 | 可见互动 | 背后诉求 |
|---|---|---|
| [Issue #3484：新增 AI/ML API 具名提供商](https://github.com/sipeed/picoclaw/issues/3484) | 0 评论、0 👍 | 降低持有 AI/ML API 密钥的用户配置聊天模型、在 Web UI 中选择模型的成本 |
| [PR #3483：DuckDuckGo 摘要与结果错配修复](https://github.com/sipeed/picoclaw/pull/3483) | 评论数未提供、0 👍 | 确保搜索结果标题、URL 与摘要对应，提升信息可靠性 |

功能请求由 AI/ML API 团队账号提出，属于供应商主动推动的集成诉求，不能直接等同于广泛用户需求。PR 评论字段为 `undefined`，不应按零评论统计。

## 4. Bug 与稳定性

### 中等严重度：DuckDuckGo 搜索摘要可能对应错误链接

- **问题表现**：某条搜索结果有标题和 URL、但没有摘要时，分开收集链接与摘要的逻辑可能导致后续摘要向前错位。
- **潜在影响**：智能体可能将摘要内容归因到错误网页，影响检索理解、来源引用与回答可信度。
- **严重度判断**：属于数据正确性问题；现有材料未显示崩溃、数据丢失或安全漏洞。
- **修复状态**：已有开放的 [fix PR #3483](https://github.com/sipeed/picoclaw/pull/3483)，尚未合并，不能视为已修复。
- **建议验证**：重点覆盖首条或中间结果缺少摘要、连续缺少摘要，以及限制返回结果数量等边界情况。

所提供数据中没有其他 Bug、崩溃或回归报告。

## 5. 功能请求与路线图信号

### AI/ML API 希望成为具名 OpenAI 兼容提供商

[Issue #3484](https://github.com/sipeed/picoclaw/issues/3484) 请求将 AI/ML API 作为具名的 OpenAI 兼容提供商加入 PicoClaw。摘要描述的场景是：用户持有该服务的 API Key，希望配置聊天模型并在 Web UI 中选择使用。

- **需求方向**：提升第三方模型服务的可发现性与配置便利性。
- **当前阶段**：开放提案，0 评论；没有对应实现 PR 或维护者承诺。
- **下一版本信号**：尚不能判断该集成是否会进入下一版本。相比之下，[搜索修复 PR #3483](https://github.com/sipeed/picoclaw/pull/3483) 已有代码提交，距离可交付状态更近，但仍取决于审查与合并。
- **评估重点**：维护者可先确认现有通用 OpenAI 兼容配置能否满足需求，再评估新增具名入口的收益与维护成本。

Issue 中关于服务模型数量和用户规模的表述来自提案方自述，本日报不将其作为独立验证的采用度证据。

## 6. 用户反馈摘要

**当前没有可供提炼的 Issue 评论**：[Issue #3484](https://github.com/sipeed/picoclaw/issues/3484) 评论数为 0，PR 评论内容也未提供。因此，无法判断用户满意度、抱怨强度或需求普遍性。

仅从条目正文可识别两类使用痛点：

- **配置与选择体验**：AI/ML API 提案方希望用户更便捷地配置服务并在 Web UI 中选用模型；这是供应商描述的用户场景，尚无独立用户反馈佐证。  
  来源：[Issue #3484](https://github.com/sipeed/picoclaw/issues/3484)
- **检索内容可信度**：搜索摘要与 URL 错配可能让用户或智能体误判内容来源，是修复提案直接指出的正确性问题。  
  来源：[PR #3483](https://github.com/sipeed/picoclaw/pull/3483)

## 7. 待处理积压

现有两条记录均创建于 2026-12-02，**不足以认定存在长期未响应的重要积压**。建议维护者按以下顺序处理：

1. **优先审查搜索正确性修复**：确认错配场景是否被测试覆盖、修复是否保持缺少摘要时的结果顺序与完整性。  
   [PR #3483](https://github.com/sipeed/picoclaw/pull/3483)
2. **对提供商集成请求给出初步分流意见**：明确应使用现有兼容配置、补充文档，还是新增具名提供商，避免提案长期停留在需求不明状态。  
   [Issue #3484](https://github.com/sipeed/picoclaw/issues/3484)

**总体判断**：今日属于低活跃、少量待审查事项的维护窗口。最值得关注的是搜索结果数据准确性修复能否得到验证并合并；提供商扩展则仍处于早期需求评估阶段。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-03｜统计范围：所提供的过去 24 小时数据**

> 数据说明：项目名称指向 `qwibitai/nanoclaw`，但条目中的链接标识为 `nanocoai/nanoclaw`。下文按条目所示仓库构造链接，仓库归属差异有待核实。所有事项的创建、更新时间均为 2026-12-02；本日报不将待合并修复视为已经发布。

## 1. 今日速览

过去 24 小时共更新 **3 条 Issue、6 条 PR**，全部处于开放状态，未观察到 Issue 关闭、PR 合并或关闭，也没有新版本发布。活动集中在安装与更新可靠性、测试环境隔离以及代理镜像刷新，属于**维护修复型活跃**，而非新功能扩张。3 条新报告的问题均已有对应修复 PR，说明贡献者的问题响应较及时，但尚未形成合并与发布闭环。整体健康度信号偏正面，不过修复的实际有效性、审核进度和交付时间仍需后续验证。

## 2. 项目进展

**今日无已合并或已关闭的重要 PR，因此暂无可确认已经进入主线的新增成果。** 待审核工作主要包括：

| 方向 | 进展与价值 | 当前状态 |
|---|---|---|
| 安装输出编码 | 分别处理 stdout、stderr 的 UTF-8 解码，避免字符跨输出块时状态字段和实时输出损坏，同时保留原始日志字节。[PR #4621](https://github.com/nanocoai/nanoclaw/pull/4621) | 待合并 |
| 更新回滚安全 | 限制回滚仅使用当前切换尝试的快照，避免重试更新误用此前尝试留下的快照状态。[PR #4614](https://github.com/nanocoai/nanoclaw/pull/4614) | 待合并 |
| 测试可靠性 | 缓解高负载下 Mattermost 发现测试超时，并使发布目标检查测试不受开发者全局 Git 配置干扰。[PR #4619](https://github.com/nanocoai/nanoclaw/pull/4619)、[PR #4618](https://github.com/nanocoai/nanoclaw/pull/4618) | 待合并 |
| 代理镜像维护 | 机器人提交两个 `v2026.11.0` 加固镜像更新候选：`20261202T0125`、`20261202T0631`。它们不等同于项目新版本发布。[PR #4615](https://github.com/nanocoai/nanoclaw/pull/4615)、[PR #4622](https://github.com/nanocoai/nanoclaw/pull/4622) | 均待合并 |

**推进幅度判断：** 今日主要完成了问题定位与修复方案提交；尚不能据此认定主线稳定性已改善。

## 3. 社区热点

**没有足够数据识别“讨论最热”事项。** 3 条 Issue 均为 **0 评论、0 点赞**；6 条 PR 的点赞均为 0，评论数为 `undefined`，应视为缺失值，而不是零评论。

按问题关联度和使用影响，值得关注的议题是：

- **中文等多字节字符的安装可观测性。** 状态字段因 UTF-8 字符跨块而损坏，反映安装流程需要正确处理流式输出，尤其是非英文环境。[Issue #4620](https://github.com/nanocoai/nanoclaw/issues/4620)、[PR #4621](https://github.com/nanocoai/nanoclaw/pull/4621)
- **开发与测试环境的可复现性。** 高负载机器和个人 Git 配置都可能让测试失败，背后的诉求是减少环境相关失败，降低贡献与排障成本。[Issue #4617](https://github.com/nanocoai/nanoclaw/issues/4617)、[Issue #4616](https://github.com/nanocoai/nanoclaw/issues/4616)
- **更新重试的回滚边界。** 当前尝试与历史快照的隔离关系直接影响更新失败后的恢复可信度，值得优先审核。[PR #4614](https://github.com/nanocoai/nanoclaw/pull/4614)

## 4. Bug 与稳定性

以下为**基于摘要的相对风险排序，并非维护者正式严重等级**。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **较高** | **更新重试可能回滚到旧快照。** 当前切换尚未完成自身快照时，可能读取前一次尝试遗留的 `state.snapshot`，导致恢复到错误状态。该问题来自 PR 摘要，具体影响范围尚不明确。 | 已有 [PR #4614](https://github.com/nanocoai/nanoclaw/pull/4614)，待合并 |
| **中等** | **安装状态字段与实时输出乱码。** 子进程输出的 UTF-8 字符跨 stdout 数据块时发生解码损坏；报告给出了 `中文` 场景，影响安装结果的可读性与诊断。[Issue #4620](https://github.com/nanocoai/nanoclaw/issues/4620) | 已有 [PR #4621](https://github.com/nanocoai/nanoclaw/pull/4621)，待合并 |
| **较低，偏工程效率** | **Mattermost 发现测试在高负载下偶发失败。** 本地命令的 3 秒超时可能使测试误得 `config_access: "unavailable"`；现有证据主要指向测试稳定性，不足以认定实际频道连接故障。[Issue #4617](https://github.com/nanocoai/nanoclaw/issues/4617) | 已有 [PR #4619](https://github.com/nanocoai/nanoclaw/pull/4619)，待合并 |
| **较低，偏工程效率** | **全局 `fetch.prune=true` 导致发布测试失败。** Git 配置影响测试仓库的远端引用，导致两项发布目标检查测试以退出码 128 失败。[Issue #4616](https://github.com/nanocoai/nanoclaw/issues/4616) | 已有 [PR #4618](https://github.com/nanocoai/nanoclaw/pull/4618)，待合并 |

今日数据未报告崩溃，也不足以确认上述问题由哪个版本引入，不能直接判定为新回归。

## 5. 功能请求与路线图信号

- **未出现明确的新功能请求。** 当前贡献集中在安装、更新、测试和镜像维护，短期工作重心更接近现有能力加固。[PR #4621](https://github.com/nanocoai/nanoclaw/pull/4621)、[PR #4614](https://github.com/nanocoai/nanoclaw/pull/4614)
- **候选后续交付内容：** UTF-8 输出修复、更新回滚隔离和两项测试修复均已进入 PR 阶段；但没有合并记录、里程碑或发布计划，无法确认会纳入下一版本。[PR #4621](https://github.com/nanocoai/nanoclaw/pull/4621)、[PR #4614](https://github.com/nanocoai/nanoclaw/pull/4614)、[PR #4619](https://github.com/nanocoai/nanoclaw/pull/4619)、[PR #4618](https://github.com/nanocoai/nanoclaw/pull/4618)
- **镜像刷新持续进行。** 同日出现两个加固镜像候选，但摘要没有列出具体漏洞或依赖变化，不能据此推断修复了哪些安全问题。[PR #4615](https://github.com/nanocoai/nanoclaw/pull/4615)、[PR #4622](https://github.com/nanocoai/nanoclaw/pull/4622)

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论，以下仅依据报告正文，不代表广泛用户共识。**

- **非英文安装场景：** 中文状态字段会损坏，痛点是安装输出不可信、排障信息难读；报告显示无需 Docker、频道或代理提供商即可复现。[Issue #4620](https://github.com/nanocoai/nanoclaw/issues/4620)
- **高负载开发场景：** 本机负载会引发测试偶发失败，增加重复运行和区分真实缺陷的成本。[Issue #4617](https://github.com/nanocoai/nanoclaw/issues/4617)
- **个性化开发环境：** 合理的全局 Git 配置影响测试结果，说明测试隔离仍有改进空间。[Issue #4616](https://github.com/nanocoai/nanoclaw/issues/4616)

现有数据不包含明确的满意度评价或修复后验证反馈。

## 7. 待处理积压

**无法识别长期未响应事项：本批条目均在 2026-12-02 创建，且缺少完整历史、审核与 CI 信息。** 当前更适合作为近期待办关注：

1. **优先审核更新回滚修复**，重点验证重试失败、快照未完成及多次切换的边界条件。[PR #4614](https://github.com/nanocoai/nanoclaw/pull/4614)
2. **推动 3 组问题—修复闭环**，确认验证通过并合并后，再关闭对应 Issue；目前摘要中的 `Closes` 不代表问题已经解决。[PR #4621](https://github.com/nanocoai/nanoclaw/pull/4621)、[PR #4619](https://github.com/nanocoai/nanoclaw/pull/4619)、[PR #4618](https://github.com/nanocoai/nanoclaw/pull/4618)
3. **确认两个镜像候选的取舍**，检查较新的候选是否取代较早候选，避免重复审核或镜像指向混淆。[PR #4615](https://github.com/nanocoai/nanoclaw/pull/4615)、[PR #4622](https://github.com/nanocoai/nanoclaw/pull/4622)

**总结：今日呈现“问题响应及时、稳定性修复集中、交付尚待闭环”的状态。下一观察重点是高风险回滚修复能否完成审核，以及新报告问题能否在验证后进入主线。**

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
**日期：2026-12-03**  
**统计范围：所提供的过去 24 小时 GitHub 数据**

> **数据说明：**8 条 PR 的状态均为 `CLOSED`，未提供合并标记，因此下文不将“关闭”直接视为“已合并”。PR 评论数字段为 `undefined`，不能据此判断讨论热度。所列 PR 的创建、更新时间均为 2026-12-02。

## 1. 今日速览

过去 24 小时，LobsterAI 有 **8 条 PR 更新、0 条 Issue 更新、0 个新版本发布**，呈现出以开发和收尾工作为主的活跃状态。工作重点集中在 **Windows 连接器稳定性、移动端远程控制、云同步设置整合**三个方向。8 条 PR 均已关闭，但现有数据无法确认其合并情况，也不能据此认定相关功能已进入可用版本。整体来看，开发活动较集中，但社区讨论数据和 Windows 实机验证结果仍不足以完整评估交付质量。  
相关 PR：[Windows 修复 #3270](https://github.com/netease-youdao/LobsterAI/pull/3270)、[移动端确认 #3268](https://github.com/netease-youdao/LobsterAI/pull/3268)、[云同步整合 #3272](https://github.com/netease-youdao/LobsterAI/pull/3272)。

## 2. 项目进展

| 方向 | 重要 PR 与状态 | 进展及价值 |
|---|---|---|
| Windows 连接器体验 | [#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)、[#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)，均已关闭 | 针对企业微信、飞书、钉钉等连接器授权或状态检查时弹出控制台的问题，加入控制台隐藏、重复检查抑制及脚本打包措施。#3274 标题同时涉及恢复任务取消能力。 |
| 云同步设置整合 | [#3272](https://github.com/netease-youdao/LobsterAI/pull/3272)，已关闭 | 将云同步入口、历史数据回填、同步状态及失败诊断集中至 **设置 → 数据与隐私**，减少侧栏、悬浮卡片、智能体设置和聊天详情中的分散入口。摘要未完整展示默认策略的具体变更。 |
| 移动端远程审批 | [#3268](https://github.com/netease-youdao/LobsterAI/pull/3268)，已关闭 | 为付费图片、视频生成提供移动端远程确认，覆盖单次批准、本轮批量批准、取消及过期报价重新定价，并使用带修订号的请求标识区分确认版本。 |
| 远程应用与连接 | [#3273](https://github.com/netease-youdao/LobsterAI/pull/3273)、[#3271](https://github.com/netease-youdao/LobsterAI/pull/3271)、[#3269](https://github.com/netease-youdao/LobsterAI/pull/3269)，均已关闭 | 标题显示持续投入远程应用和 DSH 远程连接；但摘要为空或仅含模板，无法判断具体能力、完成度及 PR 间关系。 |
| 发布准备 | [#3267：Release/2026.12.2](https://github.com/netease-youdao/LobsterAI/pull/3267)，已关闭 | 存在发布命名的 PR，但摘要缺少有效变更说明，且本次数据没有新 Release，不能视为正式版本已发布。 |

**进展判断：**本轮工作同时覆盖桌面端体验修复、远程操作闭环和设置入口收敛，方向较明确；但缺少合并记录、完整变更说明和发布记录，尚不能量化实际交付程度。

## 3. 社区热点

**无法可靠评选“讨论最多”的条目。**本次没有 Issue 更新，全部 PR 的评论数均缺失，👍 均为 0。以下仅按变更内容识别关注主题，不代表社区热度排名。

- **连接器授权时的桌面干扰。**两条相关 PR 连续处理控制台弹窗和重复检查，反映开发侧正集中改善 Windows 连接流程的可用性。  
  链接：[#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)、[#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)。
- **远程使用中的费用确认与控制权。**移动端审批不仅覆盖“同意”，也包括取消、批量批准和报价失效处理，说明远程执行正关注付费操作的完整交互。  
  链接：[#3268](https://github.com/netease-youdao/LobsterAI/pull/3268)。
- **同步状态的可见性与可诊断性。**将入口、状态和失败诊断统一管理，有助于降低用户寻找同步设置、排查同步失败的成本。  
  链接：[#3272](https://github.com/netease-youdao/LobsterAI/pull/3272)。

## 4. Bug 与稳定性

本期没有新增 Bug Issue。以下问题来自修复 PR，严重程度为基于摘要的分析判断，并非仓库官方分级。

| 优先级 | 问题与影响 | Fix PR / 验证情况 |
|---|---|---|
| **中高：任务控制** | #3274 标题提及“恢复任务取消”，可能影响用户中止执行的能力；触发条件、影响范围和根因未披露。 | 已有修复 PR [#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)，已关闭，是否合并及验证结果未知。 |
| **中：Windows 连接器授权体验** | 连接企业微信、飞书、钉钉或执行状态检查时反复出现 CMD 窗口；重复后台检查还可能反复启动 CLI。 | 已有修复 PR [#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)、[#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)。#3270 明确注明 Windows 实机授权尚待验证。 |
| **低：测试与代码检查维护** | #3270 披露 CI 中存在两项过期 HTML 远程产物断言；全仓 ESLint 仍有既有排序错误和未使用变量警告。 | [#3270](https://github.com/netease-youdao/LobsterAI/pull/3270) 表示已更新相关测试，本地构建及变更文件 ESLint 通过；不等同于全仓检查通过。 |

**稳定性关注点：**优先补齐 Windows 实机授权、状态检查和任务取消的验证证据。本次数据未披露新增崩溃、数据丢失或安全问题，但不能据此证明这些问题不存在。

## 5. 功能请求与路线图信号

本次没有用户新提功能请求，以下仅是从 PR 推断的研发方向，不构成版本承诺。

- **移动端远程控制继续完善：信号较强。**付费媒体确认已有具体实现描述，远程应用与 DSH 连接也有相关 PR；下一步值得关注这些能力是否形成完整可用流程。  
  链接：[#3268](https://github.com/netease-youdao/LobsterAI/pull/3268)、[#3269](https://github.com/netease-youdao/LobsterAI/pull/3269)、[#3271](https://github.com/netease-youdao/LobsterAI/pull/3271)、[#3273](https://github.com/netease-youdao/LobsterAI/pull/3273)。
- **云同步管理集中化：信号明确。**统一设置入口与失败诊断是清晰的产品调整；是否涉及默认同步行为、隐私选择或迁移步骤，仍需完整说明。  
  链接：[#3272](https://github.com/netease-youdao/LobsterAI/pull/3272)。
- **Windows 连接器体验有望成为后续交付重点。**连续两条修复 PR 说明该问题正在被处理，但是否纳入下一版本仍取决于合并、验证及发布情况。  
  链接：[#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)、[#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)。

## 6. 用户反馈摘要

**本次没有可供提炼的 Issue 评论，无法提供真实用户满意度或不满意度结论。**从开发者提交说明中，只能识别以下待用户验证的场景：

- Windows 用户连接企业通讯工具时，需要减少控制台弹窗及重复授权检查带来的干扰。[#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)
- 手机远程操作用户需要对付费图片、视频生成保留批准、取消与重新确认的控制权。[#3268](https://github.com/netease-youdao/LobsterAI/pull/3268)
- 云同步用户需要更容易找到同步状态和失败诊断入口。[#3272](https://github.com/netease-youdao/LobsterAI/pull/3272)

以上是 **PR 描述所反映的需求场景**，不是用户评论或上线后的效果反馈。

## 7. 待处理积压与维护提醒

本次数据没有未关闭条目，也没有历史等待时长，**无法识别长期未响应积压**。“待合并 0 条”仅适用于本次更新集合，不代表仓库全量没有开放 PR。

建议维护者跟进以下交付事项：

1. **补齐 Windows 实机验证结果**，覆盖连接器授权、重复状态检查、控制台隐藏与任务取消。  
   [#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)、[#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)
2. **完善远程功能 PR 说明**，明确能力范围、测试方式及多条 PR 的关联，降低审阅和发布整理成本。  
   [#3269](https://github.com/netease-youdao/LobsterAI/pull/3269)、[#3271](https://github.com/netease-youdao/LobsterAI/pull/3271)、[#3273](https://github.com/netease-youdao/LobsterAI/pull/3273)
3. **补全发布与迁移信息**，说明哪些关闭 PR 已合并、何时对用户可用，以及云同步入口和策略是否需要用户调整。  
   [#3267](https://github.com/netease-youdao/LobsterAI/pull/3267)、[#3272](https://github.com/netease-youdao/LobsterAI/pull/3272)

**健康度结论：**开发活动集中、改进方向清晰；当前主要信息缺口在于合并状态、验证证据和发布说明，而非本期可见的社区积压。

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
**日期：2026-12-03｜统计窗口：所提供的过去 24 小时数据**

> **数据口径**：本批记录的创建、更新时间均标为 2026-12-02；项目名称按 CoPaw 展示，但条目链接指向数据中的 `agentscope-ai/QwenPaw`。PR 数据仅提供 OPEN/CLOSED，未提供合并标记；下文不将“关闭”视为“已合并”。PR 评论数缺失，用户反馈分析仅依据 Issue 正文及摘要。

## 1. 今日速览

过去 24 小时共有 **8 条 Issue 更新、6 条 PR 更新**，其中 5 条 Issue 和 5 条 PR 仍处于开放状态，项目保持较活跃的缺陷反馈与修复提案节奏。工作重点集中在浏览器超时语义、聊天表格布局、消息通道可靠性及模型供应商兼容性，代表性修复包括 [#9016](https://github.com/agentscope-ai/QwenPaw/pull/9016)、[#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) 和 [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027)。本期无新版本发布，唯一关闭的 PR [#9020](https://github.com/agentscope-ai/QwenPaw/pull/9020) 无法确认是否已合并，因此尚不能认定这些改进已交付。整体健康度呈现“**反馈具体、修复覆盖多，但待验证与待合并事项较集中**”的特征。

## 2. 项目进展

### 已关闭事项：交付结果仍需核实

- **桌面构建质量保障：[#9020](https://github.com/agentscope-ai/QwenPaw/pull/9020)**  
  提议每晚验证正式发布路径的桌面构建，针对三平台打包问题往往到发布时才被发现的风险，将检查前移。该 PR 已关闭，但缺少合并信息，**不能确认 nightly 构建检查已落地**。

- **界面问题关闭：[#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014)、[#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017)、[#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018)**  
  涉及长文本或表格右侧遮挡、会话区域重合。后两条标题与截图相同，疑似重复反馈；数据未说明关闭原因，不能据此认定已修复。开放中的 [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) 与表格显示问题方向相关，但未提供明确关联关系。

### 主要待合并成果

| 方向 | 当前进展 | 预期价值 |
|---|---|---|
| 浏览器自动化 | [#9016](https://github.com/agentscope-ai/QwenPaw/pull/9016)：保留显式 `timeout=0` | 避免无期限等待被静默改为 30 秒默认超时 |
| 消息通道可靠性 | [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027)：容量报错前回收泄漏的活跃路由 | 缓解失败回复累积后无法继续接收消息的问题 |
| 聊天展示 | [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023)：修正 Markdown 表格行高及横向溢出 | 改善长命令、大表格的阅读体验 |
| 飞书接入 | [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)：过滤 `@all` 并恢复配置重载 | 减少群广播误触发，改善配置生效行为 |
| 决策模型兼容 | [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)：支持 Aliyun Token Plan | 修复配置可保存、运行时却被供应商白名单拒绝的问题 |

**推进判断**：本期积累了多项可审查的修复方案，进展以稳定性和兼容性为主；没有可确认的新版本或合并成果，交付成效仍取决于后续审查与验证。

## 3. 社区热点

当前讨论深度有限：Issue 评论数均为 **1–2 条**，所有条目 👍 均为 **0**，PR 评论数不可用，不宜据此判断广泛社区共识。

- **界面可读性是本期相对最集中的反馈。**  
  [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) 与 [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017) 各有 2 条评论，为已知评论数最高的 Issue。前者明确指出“标准”和“加宽”消息宽度均不能避免遮挡，说明现有配置不足以解决内容布局问题。

- **兼容性边界测试集中出现。**  
  同一贡献者提交了旧时间戳、特殊目录名和历史文件时间三个可复现问题：[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)、[#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025)、[#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026)，各有 1 条评论。这更像一组系统性边界检查信号，而非三个已被大量用户证实的高频故障。

- **模型选择自由度持续受到关注。**  
  用户提出接入国产决策模型 zleap 的请求 [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019)；同期的 [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021) 则处理另一供应商的实际兼容问题，两者共同指向更灵活的决策模型接入需求。

## 4. Bug 与稳定性

以下按潜在影响排序，属于分析优先级，**并非维护者官方严重等级**。本批数据未报告明确的数据丢失或安全漏洞。

| 优先级 | 问题与影响 | 状态 / Fix PR |
|---|---|---|
| 高 | **消息路由泄漏**：回复失败、重启或 WebSocket 中断后，路由可能持续占用容量，导致长期运行的 channel worker 停止接收消息 | 已有开放修复 [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) |
| 高 | **旧聊天时间戳不兼容**：无时区与有时区时间混用，导致最新会话选择失败，completion、touch 操作抛出 `TypeError` | [#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) 开放；本批无对应修复 |
| 中高 | **备份失败**：skill 文件修改时间早于 1980 年时，ZIP 写入报错并删除临时归档，阻断备份创建 | [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) 开放；本批无对应修复 |
| 中高 | **Mission Git 排除失效且提示成功**：目录名含 `[lang]`、`#docs`、`!notes` 等模式字符时，任务文件未被正确忽略，存在误提交风险 | [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) 开放；本批无对应修复 |
| 中 | **模型配置与运行行为不一致**：Aliyun Token Plan 配置可被 UI 接受，却在运行时遭拒 | 开放修复 [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)，关联 #9002 |
| 中 | **浏览器零超时被覆盖**：显式 `timeout=0` 被改为 30 秒，偏离调用者预期 | [#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015) 开放；已有修复 [#9016](https://github.com/agentscope-ai/QwenPaw/pull/9016) |
| 中 | **飞书群广播误触发及配置重载问题** | 开放修复 [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) |
| 中低 | **长文本、表格遮挡及异常行高**：影响输出阅读；Issue 提及版本 `V2.3.0.post1`，但不足以确认属于回归 | [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) 已关闭；相关开放修复 [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) |
| 中低 | **会话区域重合** | [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017)、[#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) 已关闭；修复及关闭原因未知 |

## 5. 功能请求与路线图信号

- **明确的新功能请求：zleap 决策模型接入。**  
  [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) 尚无本批可见的实现 PR，不能判断是否进入下一版本。

- **更接近近期交付：Aliyun Token Plan 决策支持。**  
  [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021) 已有代码提案，并增加供应商能力及 API Key 校验；相较纯需求反馈，它更可能成为近期版本候选，但仍需通过审查与测试。

- **近期工作重心偏向体验和稳定性，而非大型功能扩张。**  
  浏览器 [#9016](https://github.com/agentscope-ai/QwenPaw/pull/9016)、控制台 [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023)、飞书 [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) 与通道 [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) 均已有修复提案，是更有依据的近期版本观察项，并非官方发布承诺。

## 6. 用户反馈摘要

**数据未提供评论正文，无法从评论中提炼真实情绪或满意度。** 从 Issue 正文可确认的痛点包括：

- **阅读复杂模型输出受阻**：用户需要查看长文本、宽表格，调整消息宽度后仍遭遮挡，属于实际工作内容无法完整阅读的问题。[#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014)
- **历史数据升级兼容不足**：旧版聊天记录中的时间格式会影响会话检索和后续操作，提示应关注存量用户升级路径。[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)
- **备份对文件元数据过于敏感**：单个历史时间戳文件即可阻断整次备份，暴露归档流程的容错需求。[#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026)
- **配置应忠实反映用户意图**：显式传入零超时却被替换为默认值，削弱自动化行为的可预测性。[#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015)

## 7. 待处理积压

**无法识别长期未响应事项**：本批条目均为 2026-12-02 创建，且缺少维护者响应身份、完整讨论和更早历史，不能将其标记为长期积压。

建议维护者优先关注：

1. **尚无修复提案的兼容性问题**：优先分诊旧会话时间戳 [#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)、备份失败 [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) 和 Git 排除误报 [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025)，补齐回归测试。
2. **高影响修复的验证**：对 [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) 重点测试失败回复后的容量恢复，以及正常活跃路由不被误回收。
3. **状态闭环与可追溯性**：明确 [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014)、[#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017)、[#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) 的关闭原因，并核实 [#9020](https://github.com/agentscope-ai/QwenPaw/pull/9020) 的合并结果，避免“条目关闭”与“问题解决”混淆。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-03** · [项目仓库](https://github.com/zeroclaw-labs/zeroclaw)

> **统计口径**：依据提供的过去 24 小时更新汇总；Issue 明细为 8 条，PR 仅展示 35 条中的 20 条。部分记录更新时间为 12 月 1—2 日，本文沿用汇总窗口，不据此推断具体发生时刻；PR 评论数为 `undefined`，不能视为零评论。

## 1. 今日速览

ZeroClaw 今日保持较高开发活跃度：**8 条 Issue 更新、35 条 PR 更新**，其中 31 条 PR 仍待合并，4 条已合并或关闭。开发重心集中在会话持久化与 API 分层，同时推进语音接入、Web 交互和运行时边界修复。稳定性方面，审批卡片的信息完整性、模型参数的富文本渲染，以及出站发送忽略规则失效值得优先关注，其中出站规则问题已有待合并修复。今日没有新版本发布；[v0.9.1 版本调整 PR #12910](https://github.com/zeroclaw-labs/zeroclaw/pull/12910) 仍处于开放状态，摘要明确称其为草稿，不能视为已发布。整体呈现“**开发投入活跃、架构改造集中、实际交付仍待验证**”的状态。

## 2. 项目进展

### 已关闭事项：有处理进展，但不能直接等同于交付

汇总显示有 **4 条 PR 已合并或关闭**，但所展示的 20 条 PR 全部为 OPEN，因此**无法确认这些 PR 的具体内容，也无法计算实际合并数量**。

可确认关闭的 Issue 有：

| 事项 | 推进意义 | 证据边界 |
|---|---|---|
| [#12901：Managed SOP 保留旧插件唤醒速率](https://github.com/zeroclaw-labs/zeroclaw/issues/12901) | 涉及修改 `dispatch_rate_per_min` 后，既有 SOP 步骤仍使用旧速率的问题 | 已关闭，但未提供关联修复 PR、关闭原因或发布版本 |
| [#12897：通过 URL 的 `?q=` 预填 Web 聊天提示词](https://github.com/zeroclaw-labs/zeroclaw/issues/12897) | 降低从浏览器地址栏或外部链接发起提问的操作成本 | 已关闭；后续 [#12908](https://github.com/zeroclaw-labs/zeroclaw/pull/12908) 表明相关交互仍在完善 |

### 主要在途工作：会话基础设施成为开发主线

- **持久化契约与模块解耦**：[#12915](https://github.com/zeroclaw-labs/zeroclaw/pull/12915)、[#12916](https://github.com/zeroclaw-labs/zeroclaw/pull/12916)、[#12917](https://github.com/zeroclaw-labs/zeroclaw/pull/12917)、[#12918](https://github.com/zeroclaw-labs/zeroclaw/pull/12918) 将后端组合、API 契约与调用方依赖逐步拆开，意在减少业务层对具体存储实现的耦合。
- **原生会话事件存储**：从 [持久事件契约 #12920](https://github.com/zeroclaw-labs/zeroclaw/pull/12920)、[统一校验及擦除规则 #12923](https://github.com/zeroclaw-labs/zeroclaw/pull/12923)、[会话与追踪读取投影 #12926](https://github.com/zeroclaw-labs/zeroclaw/pull/12926)，延伸到 [SQLite #12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928) 和 [JSONL #12929](https://github.com/zeroclaw-labs/zeroclaw/pull/12929) 两种实现，形成较完整的基础设施改造链。
- **审批策略分层**：[PR #12919](https://github.com/zeroclaw-labs/zeroclaw/pull/12919) 拟将审批策略、临时允许列表和决策记录等提取到 `zeroclaw-kernel`。这是职责划分调整，**不能据此认定今日审批 Bug 已修复**。

**进展判断**：本日提交内容覆盖面较广，但上述工作均待合并；项目的主要前进体现在方案与实现准备，而非已发布能力的增加。

## 3. 社区热点

**当前数据不足以建立“评论最多”或“反应最多”的可信排行榜**：8 条 Issue 均为 0 评论、0 个 👍，展示的 PR 均为 0 个 👍，评论数缺失。以下按议题集中度与影响范围列出关注点，而非社区热度排名。

| 关注议题 | 代表条目 | 背后诉求 |
|---|---|---|
| 人工审批是否可信、可核验 | [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)、[#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) | 操作者需要看清真实工具参数，避免富文本表现或截断影响审批判断 |
| 会话数据的一致性与持久性 | [#12920](https://github.com/zeroclaw-labs/zeroclaw/pull/12920)、[#12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928)、[#12929](https://github.com/zeroclaw-labs/zeroclaw/pull/12929) | 用统一事件契约支撑不同存储后端、读取模型和数据擦除规则 |
| 更低摩擦的个人助手入口 | [#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899)、[#12908](https://github.com/zeroclaw-labs/zeroclaw/pull/12908) | 从浏览器直接提问，同时保留新建会话和手动确认发送的控制权 |
| 实时语音与自定义服务接入 | [#12912](https://github.com/zeroclaw-labs/zeroclaw/pull/12912)、[#12913](https://github.com/zeroclaw-labs/zeroclaw/pull/12913) | 支持本地或云端转写服务，并为流式语音交互建立共享会话抽象 |

## 4. Bug 与稳定性

以下按**潜在影响与建议处理优先级**排列；其中官方严重程度尚不能由现有数据确认。

| 优先级 | 问题与影响 | 状态 / Fix PR |
|---|---|---|
| **高：安全相关，待核实** | [#12922：审批提示将模型生成的参数渲染为标记文本](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)。涉及 Slack、Discord、Lark 等渠道，可能影响审批信息呈现。报告者标注“S0 (?)”，同时明确说明需要模型先接触攻击者控制的内容，不能直接定性为已确认严重漏洞。 | OPEN；**未见明确 fix PR** |
| **中高：审批信息不完整** | [#12924：Telegram 审批卡片将参数值截断为 80 字符](https://github.com/zeroclaw-labs/zeroclaw/issues/12924)。在 v0.9.0 的受监督 `file_write` 场景下，操作者难以完整检查长参数，且无配置开关。报告等级 S2。 | OPEN；**未见明确 fix PR** |
| **中：出站限制匹配失效** | [#12889：`ignore` 条目未去除首尾空格](https://github.com/zeroclaw-labs/zeroclaw/issues/12889)。`" * "` 或 `" alice "` 无法按预期阻止发送；报告等级为 S3，但涉及发送边界，建议提高验证优先级。 | OPEN；已有待合并修复 [#12921](https://github.com/zeroclaw-labs/zeroclaw/pull/12921) |
| **中：响应体读取缺少及时限流** | [PR #12925](https://github.com/zeroclaw-labs/zeroclaw/pull/12925) 指出链接摘要会先完整读取网页，再截取 256 KiB；无结束流此前主要依赖超时约束。 | **修复 PR OPEN**；改为读取过程中限制响应体 |
| **中：运行时配置更新不生效** | [#12901：Managed SOP 沿用旧唤醒速率](https://github.com/zeroclaw-labs/zeroclaw/issues/12901)，影响插件调度配置变更后的行为一致性，报告等级 S2。 | CLOSED；**未提供关联 fix PR** |
| **交互回归风险** | [PR #12908](https://github.com/zeroclaw-labs/zeroclaw/pull/12908) 处理 URL 预填文本可能被听写静默自动发送连带提交的问题，并调整焦点行为。 | **修复 PR OPEN** |

质量保障方面，[PR #12927](https://github.com/zeroclaw-labs/zeroclaw/pull/12927) 拟将 Dashboard 逻辑测试纳入 CI，摘要指出此前有 11 个测试文件未被现有 CI 脚本覆盖。这有助于降低 Web 交互回归风险，但仍待合并。

## 5. 功能请求与路线图信号

| 方向 | 当前证据 | 下一版本判断 |
|---|---|---|
| **浏览器直达新会话** | [Issue #12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) 请求 `/agent/<alias>/new`，并支持 `?q=` 预填 | 与现有 URL 提示词功能相邻，具备延续开发的基础；**未见该请求的直接实现 PR** |
| **按 Agent 关闭自动记忆召回** | [Issue #12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891) 提议 `[agents.<alias>.memory] auto_recall` | 体现用户对上下文注入的精细控制需求；**暂无实现证据** |
| **自定义转写与实时语音** | [#12912](https://github.com/zeroclaw-labs/zeroclaw/pull/12912) 支持自定义 HTTP、WebSocket PCM；[#12913](https://github.com/zeroclaw-labs/zeroclaw/pull/12913) 引入共享实时语音会话 | 已有代码提案，但后者包含前者提交且摘要称为草稿，仍需关注依赖与评审进度 |
| **会话事件存储升级** | [SQLite #12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928)、[JSONL #12929](https://github.com/zeroclaw-labs/zeroclaw/pull/12929) 及配套契约 PR | 是明确的开发方向，但改造范围大，**无法确认进入哪个版本** |
| **ShareOpen 生态接入** | [Issue #12892](https://github.com/zeroclaw-labs/zeroclaw/issues/12892) 提出集成建议，无摘要细节 | 仅能视为外部集成提议，不能认定为官方路线图 |

发布方面，[v0.9.1 PR #12910](https://github.com/zeroclaw-labs/zeroclaw/pull/12910) 提到基于选定提交审查 v0.9.0 以来的 15 项回移，并明确要求暂不进入 master。因此，**不能把当前开放 PR 清单当作 v0.9.1 更新清单**。

## 6. 用户反馈摘要

现有 Issue **没有评论内容可供提炼**。以下仅来自提交者的问题描述，不代表社区共识，也没有足够证据评价整体满意度。

- **“让我看清楚再批准”**：长工具参数被截断、参数被当作标记文本渲染，共同反映人工监督场景对完整、忠实展示的需求。见 [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924)、[#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)。
- **“从地址栏直接问，每题可独立开聊”**：用户希望减少 Dashboard 操作步骤，同时避免不同问题混用会话上下文。见 [#12897](https://github.com/zeroclaw-labs/zeroclaw/issues/12897)、[#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899)。
- **“记忆与发送规则应可控、可预测”**：每轮强制召回记忆缺少单 Agent 开关，忽略规则又可能因空格失效，说明用户在意自动化行为能否严格遵守配置。见 [#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891)、[#12889](https://github.com/zeroclaw-labs/zeroclaw/issues/12889)。

## 7. 待处理积压与维护建议

**本批数据无法识别长期未响应事项**：所列条目主要创建于 12 月 1—2 日，PR 评论数据缺失，Issue 零评论也不足以证明维护者未处理。建议将以下项目列为近期跟踪队列：

1. **优先确认审批安全边界**：为 [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) 明确复现条件、影响渠道与严重程度；为 [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) 确定完整参数查看或展示改进方案。
2. **闭环已有修复**：推进 [#12921](https://github.com/zeroclaw-labs/zeroclaw/pull/12921) 的评审与回归验证，并同步 [#12889](https://github.com/zeroclaw-labs/zeroclaw/issues/12889) 状态。
3. **控制架构改造集成风险**：对 [事件契约 #12920](https://github.com/zeroclaw-labs/zeroclaw/pull/12920)、[SQLite #12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928)、[JSONL #12929](https://github.com/zeroclaw-labs/zeroclaw/pull/12929) 明确依赖顺序、恢复与擦除验证要求，避免把 PR 数量误当作交付进度。
4. **明确版本范围**：在 [#12910](https://github.com/zeroclaw-labs/zeroclaw/pull/12910) 中持续区分 v0.9.1 回移内容与 master 新能力，减少用户升级预期偏差。

**健康度结论**：项目开发活跃、基础设施投入明显；当前主要观察点是大量在途变更的评审与集成能力，以及审批、发送边界问题的闭环速度。现有数据不足以判断长期积压趋势或社区讨论热度。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*