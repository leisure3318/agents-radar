# OpenClaw 生态日报 2027-01-02

> Issues: 22 | PRs: 38 | 覆盖项目: 13 个 | 生成时间: 2027-01-02 02:22 UTC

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
**日期：2027-01-02｜统计窗口：过去 24 小时**  
项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据口径**：本报基于提供的 22 条 Issue、38 条 PR 更新统计及其中展示的 30 条 PR。PR 的 `CLOSED` 状态不能单独证明已合并；评论正文、PR 评论数及部分发布说明缺失，因此不推断合并结果、用户满意度或未披露的更新内容。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **22 条 Issue 更新、38 条 PR 更新及 3 条版本发布记录**，开发与问题分诊活跃。工作重心集中在**消息可靠性、会话状态一致性、移动端体验，以及命令审批和工作区隔离**，而非大规模新增功能。版本侧最值得关注的是：`v2027.1.1-beta.1` 将已配对的 Mac、Linux 设备默认用于承载聊天，需要保持“仅命令执行”用途的用户主动检查配置。当前仍有 **33 条待合并 PR**，其中多项安全相关 P1 修复等待作者更新，显示项目修复投入较强，但审查和兼容性验证压力也较大。  
相关：[版本发布](https://github.com/openclaw/openclaw/releases) · [命令审批修复 #238606](https://github.com/openclaw/openclaw/pull/238606) · [工作区隔离 #238614](https://github.com/openclaw/openclaw/pull/238614)

## 2. 版本发布

### v2027.1.1-beta.1：配对设备的默认职责发生变化

- **更新内容**：已配对的 Mac 和 Linux 设备现在默认承载聊天。
- **行为兼容性影响**：过去只用于执行命令的设备，升级后可能承担额外的聊天工作；发布说明特别提醒，旧配对中未保存该选择的设备也需要检查。
- **迁移操作**：希望保持“仅命令执行”的机器，应设置：
  ```yaml
  nodeHost.workerRuns.enabled: false
  ```
- **部署建议**：升级前盘点配对设备用途，尤其是共享机器或资源受限节点；升级后验证聊天承载位置是否符合预期。现有摘要未披露其他破坏性变更。

链接：[Release](https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1) · [关联 PR #236341](https://github.com/openclaw/openclaw/pull/236341)

### v2026.12.27、v2026.12.26：发布规模可见，具体改动不完整

| 版本 | 发布说明中的规模 | 本次数据可确认内容 |
|---|---:|---|
| [v2026.12.27](https://github.com/openclaw/openclaw/releases/tag/v2026.12.27) | 101 commits、95 PR、71 位贡献者 | 提供 Release Notes 与 Changelog 两种展示格式 |
| [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) | 106 commits、98 PR、73 位贡献者 | 同上 |

两份摘要均被截断，**无法确认具体功能、破坏性变更或迁移要求**。上述提交、PR 和贡献者数量属于各版本范围，不能累计为今日开发产出；版本名称中的日期也不能代替实际发布时间判断。

## 3. 项目进展

### 已关闭的重要 PR：移动端恢复路径与权限行为得到处理

展示数据中有以下 4 条重要 PR 标记为 `CLOSED`；**是否合并、是否进入发行版仍需核实**。

| PR | 拟解决的问题与价值 | 当前可确认进展 |
|---|---|---|
| [#238642](https://github.com/openclaw/openclaw/pull/238642) Android 通知跳转 | 应用重启后，点击通知仍应打开对应会话，避免进入空白或错误聊天 | PR 已关闭；对应 [Issue #238640](https://github.com/openclaw/openclaw/issues/238640) 也已关闭 |
| [#238641](https://github.com/openclaw/openclaw/pull/238641) Android 连接期间无响应 | 调整连接启动流程，避免重连 Gateway 时应用卡住 | PR 已关闭；对应 [Issue #238639](https://github.com/openclaw/openclaw/issues/238639) 也已关闭 |
| [#238856](https://github.com/openclaw/openclaw/pull/238856) Teams 线程工具限制 | 让线程继承所属频道及团队的工具限制，统一权限边界 | PR 已关闭，合并结果未知 |
| [#238845](https://github.com/openclaw/openclaw/pull/238845) 自动化权限失效处理 | 所有者失去访问权时暂停自动化，并解释原因，权限恢复后继续 | PR 已关闭，合并结果未知 |

此外，iOS 点击 Stop 可能丢弃排队消息的 **P1 Issue** 已关闭，是值得跟进确认发布状态的重要事项，但提供的数据没有对应修复 PR：[Issue #238712](https://github.com/openclaw/openclaw/issues/238712)。

### 仍在推进的重要改进

- **PostgreSQL 并发隔离与可观测性**：多个 PR 分别处理新聊天被无关写入阻塞、跨会话检查等待、阻塞来源误归因，以及追踪记录与数据库日志关联。它们共同指向多会话部署中的性能和排障体验。  
  链接：[#238847](https://github.com/openclaw/openclaw/pull/238847)、[#238861](https://github.com/openclaw/openclaw/pull/238861)、[#238849](https://github.com/openclaw/openclaw/pull/238849)、[#238824](https://github.com/openclaw/openclaw/pull/238824)
- **测试与检查规则校准**：针对设置断线后自动保存、Chat Context 部分数据展示，以及未使用导出误报，已有多项小型 PR 等待维护者查看。这些工作主要改善 CI 信号，不能全部计作运行时缺陷修复。  
  链接：[#238863](https://github.com/openclaw/openclaw/pull/238863)、[#238859](https://github.com/openclaw/openclaw/pull/238859)、[#238857](https://github.com/openclaw/openclaw/pull/238857)、[#238854](https://github.com/openclaw/openclaw/pull/238854)

**进展判断**：今日更接近一次持续的可靠性收敛。已关闭事项覆盖关键移动端路径，但由于合并信息缺失，不能把 5 条“合并/关闭”PR 统计直接解释为 5 项已交付修复。

## 4. 社区热点

### 按可见 Issue 评论数排序

| 热点 | 互动量 | 背后的需求 |
|---|---:|---|
| [#238499：Control UI 使用本地 Ollama 时触发 GPU 驱动崩溃](https://github.com/openclaw/openclaw/issues/238499) | **6 条评论** | 用户报告 Ollama 应用和 WSL 直连正常，而 UI 路径出现黑屏转储；需要定位不同请求路径的差异，当前仍待补充信息 |
| [#238852：回退操作竞争导致消息丢失](https://github.com/openclaw/openclaw/issues/238852) | **2 条评论** | 用户需要明确的操作进行中提示，并避免慢响应期间重复点击或输入破坏会话状态 |
| [#238278：长会话工具发现与实际加载脱节](https://github.com/openclaw/openclaw/issues/238278) | **2 条评论** | 用户希望长时间运行的助手保持工具能力一致，而不是“搜索可见、调用不可用” |

其余所列 Issue 多为 1 条评论，最新的 Gateway worker 重试问题为 0 条。所有展示条目的 👍 均为 0，**没有反应数层面的明显热点**。PR 评论数均为 `undefined`，无法可靠生成 PR 讨论热度榜。

从议题集中度看，**消息是否真正送达、后台任务是否正确结束、会话状态是否可恢复**，比外观定制更值得优先关注。相关：[Teams 重复告警 #238831](https://github.com/openclaw/openclaw/issues/238831) · [自动化无法自行清理 #238866](https://github.com/openclaw/openclaw/issues/238866)

## 5. Bug 与稳定性

以下按现有优先级标签、潜在影响和处理状态排列；“未见 fix PR”仅表示提供的数据中未展示，并不代表仓库中一定不存在。

| 严重程度 | 问题与影响 | 状态 / fix PR |
|---|---|---|
| **P1 · 安全边界** | Gateway 执行所用 shell 可能与审批时不同；配对设备命令可能偏离获批程序或文件；共享沙箱中的私有工作区隔离需加固 | 三项修复均待合并、等待作者更新，并带兼容性等风险标签：[#238606](https://github.com/openclaw/openclaw/pull/238606)、[#238605](https://github.com/openclaw/openclaw/pull/238605)、[#238614](https://github.com/openclaw/openclaw/pull/238614) |
| **P1 · 消息丢失** | iOS 点击 Stop 可能丢弃尚未处理的排队消息 | [#238712](https://github.com/openclaw/openclaw/issues/238712) 已关闭；未展示对应 fix PR |
| **P2 · 崩溃** | Control UI 经 Ollama 推理时，用户报告 AMD 驱动崩溃，错误为 `VIDEO_DXGKRNL_BLACK_SCREEN_LIVEDUMP (1a8)` | [#238499](https://github.com/openclaw/openclaw/issues/238499) 开放、待补充信息；未见 fix PR，根因未确认 |
| **P2 · 安全审查 / 消息失败** | 跨渠道发送 Signal 消息时继承源 `accountId`，并忽略配置的 Unix socket，转连本地 TCP 地址 | [#238721](https://github.com/openclaw/openclaw/issues/238721) 开放、待安全审查；未见 fix PR，尚不能据此认定存在可利用漏洞 |
| **未标级 · 可用性** | spawn broker 持续 `listen EPERM` 后 Gateway 反复启动 catalog worker；报告者统计到 3,351 条失败消息 | [#238870](https://github.com/openclaw/openclaw/issues/238870) 开放；未见 fix PR，建议优先分诊重试行为 |
| **P2 · 会话状态** | Control UI 回退响应较慢时，重复点击或输入可能导致消息丢失 | [#238852](https://github.com/openclaw/openclaw/issues/238852) 开放，标记可排队修复；未见 fix PR |
| **P2 · 工具可用性** | 长会话中 `tool_search` 返回工具，但实际调用提示未加载 | [#238278](https://github.com/openclaw/openclaw/issues/238278) 开放、待补充信息；未见 fix PR |
| **P2 · 回复不可见** | Gemini Live 通话提前结束后，最终答案既未播完，也因 `display: false` 不显示 | [#238855](https://github.com/openclaw/openclaw/issues/238855) 开放，等待维护者及产品决策；未见 fix PR |
| **P2 · 重复通知** | Teams 私信已到达，但送达状态仍未知，导致周期 watcher 重复告警 | [#238831](https://github.com/openclaw/openclaw/issues/238831) 开放、待维护者审查；未见 fix PR |
| **未标级 · 自动化生命周期** | 自动化报告完成后，触发的回合不携带所有者权限，无法删除自身，任务持续运行 | [#238866](https://github.com/openclaw/openclaw/issues/238866) 开放；未见 fix PR |
| **P2 · 移动端可用性** | Android 通知打开错误会话、连接时无响应 | Issues 均关闭，对应 PR 也关闭；合并待核实：[#238642](https://github.com/openclaw/openclaw/pull/238642)、[#238641](https://github.com/openclaw/openclaw/pull/238641) |

**稳定性判断**：现有样本反复出现“状态变化与异步事件竞争”的问题，包括回退、重连、语音结束、后台命令完成和通知冷启动。这是跨客户端的共同风险信号，但尚无证据说明它们具有同一根因。相关：[语音消息发送竞争修复 #238718](https://github.com/openclaw/openclaw/pull/238718)。

## 6. 功能请求与路线图信号

以下仅反映需求和 PR 成熟度，**不是官方版本承诺**。

| 方向 | 用户价值 | 近期信号 |
|---|---|---|
| **iOS 内直接设置主题与强调色** | 不必先在浏览器打开 Control UI | 新功能请求，未见对应实现 PR：[#238865](https://github.com/openclaw/openclaw/issues/238865) |
| **iOS 跨会话消息重发** | 发送失败后可以直接恢复操作，与 Web 端能力对齐 | 已有 PR，但涉及消息投递和安全边界，等待作者更新：[#238789](https://github.com/openclaw/openclaw/pull/238789) |
| **按会话创建者查看模型用量构成** | 从总 token 数进一步理解模型消耗来源 | 已提供验证材料，等待维护者查看，是相对成熟的候选项：[#238674](https://github.com/openclaw/openclaw/pull/238674) |
| **外呼查询发起聊天上下文** | 让电话助手使用本项目事实，避免混入其他项目的通话背景 | 已有大型 PR，仍需证明且涉及权限边界：[#238198](https://github.com/openclaw/openclaw/pull/238198) |
| **LINE 使用免费回复 token** | 避免工具回复被计入付费 push 配额 | 已有 PR，仍待作者更新并需验证投递兼容性：[#238816](https://github.com/openclaw/openclaw/pull/238816) |
| **浏览器 profile 登录共享规则说明** | 让用户清楚了解登录状态与会话数据的隔离边界 | Issue 已有对应文档 PR，范围较小：[#238844](https://github.com/openclaw/openclaw/issues/238844)、[#238868](https://github.com/openclaw/openclaw/pull/238868) |

近期更具落地条件的是已有验证材料、等待维护者查看的用量展示，以及小范围文档和测试修订；涉及外呼上下文、消息重发和权限边界的改动仍有更高审查成本。

## 7. 用户反馈摘要

**所给数据不含评论正文，以下提炼自 Issue 描述和 PR 问题陈述，不作为评论原话或满意度调查。**

- **“显示已完成”必须与真实结果一致。** Teams 消息已送达却仍被判为未知，自动化宣告完成却不能停止，暴露的是状态反馈可信度问题。  
  链接：[#238831](https://github.com/openclaw/openclaw/issues/238831)、[#238866](https://github.com/openclaw/openclaw/issues/238866)

- **用户希望异步操作可见、可恢复，而不是静默丢失。** 回退没有进行中提示，语音最终答案不可见，iOS Stop 曾影响排队消息，都可能让用户误以为助手停止工作或吞掉输入。  
  链接：[#238852](https://github.com/openclaw/openclaw/issues/238852)、[#238855](https://github.com/openclaw/openclaw/issues/238855)、[#238712](https://github.com/openclaw/openclaw/issues/238712)

- **移动端正在承担完整工作流，而不只是查看结果。** 通知进入正确会话、失败消息重发、归档后返回列表，以及应用内外观设置，体现了用户对独立移动端体验的要求。  
  链接：[#238640](https://github.com/openclaw/openclaw/issues/238640)、[#238789](https://github.com/openclaw/openclaw/pull/238789)、[#238851](https://github.com/openclaw/openclaw/pull/238851)、[#238865](https://github.com/openclaw/openclaw/issues/238865)

- **长会话和多会话使用暴露更深层可靠性需求。** 工具加载脱节、PostgreSQL 无关聊天互相等待，说明持续运行和并发场景需要更多验证，但不能据此推断这些场景的用户占比。  
  链接：[#238278](https://github.com/openclaw/openclaw/issues/238278)、[#238847](https://github.com/openclaw/openclaw/pull/238847)

没有足够材料判断用户对修复后的满意程度；Issue 关闭也不能自动视为用户验证通过。

## 8. 待处理积压

### 无法确认“长期未响应”，但可识别当前处理瓶颈

本次展示条目的创建日期集中在 **1 月 1—2 日**，没有长期历史或维护者响应记录。因此，以下是建议关注的当前队列，而非已证实的长期积压。

1. **安全 P1 修复需要集中协调审查。** 三项命令审批、配对节点执行和工作区隔离 PR 均等待作者更新，涉及多个组件或兼容性风险。建议明确剩余验证项与升级顺序，避免跨组件版本不一致。  
   链接：[#238606](https://github.com/openclaw/openclaw/pull/238606)、[#238605](https://github.com/openclaw/openclaw/pull/238605)、[#238614](https://github.com/openclaw/openclaw/pull/238614)

2. **产品决策正在阻塞行为修正。** Gemini Live 最终答案的可见性需要确定语音与文本的兜底规则；Teams 重复告警需要明确送达确认及重试语义。  
   链接：[#238855](https://github.com/openclaw/openclaw/issues/238855)、[#238831](https://github.com/openclaw/openclaw/issues/238831)

3. **待补充复现信息的问题，应给出具体采集清单。** GPU 崩溃和长会话工具加载脱节影响明显，但当前证据仍不足，宜明确所需版本、日志、会话持续时间和最小复现步骤。  
   链接：[#238499](https://github.com/openclaw/openclaw/issues/238499)、[#238278](https://github.com/openclaw/openclaw/issues/238278)

4. **已有多项“小范围、待维护者查看”的 PR，可考虑批量审查。** 导出检查、重连自动保存测试、Chat Context 测试均已有对应修改，有机会降低 CI 噪声。  
   链接：[#238857](https://github.com/openclaw/openclaw/pull/238857)、[#238854](https://github.com/openclaw/openclaw/pull/238854)、[#238863](https://github.com/openclaw/openclaw/pull/238863)、[#238859](https://github.com/openclaw/openclaw/pull/238859)

### 综合健康度结论

**项目活跃度较高，可靠性治理方向明确；主要压力在于待合并队列、安全敏感改动验证，以及消息与会话状态问题的跨端收敛。** 当前最重要的不是把 PR 数量直接视为交付量，而是确认关键修复是否合并、进入哪个版本，并完成真实设备和多渠道场景的验证。对用户而言，今日最明确的行动项是检查 Beta 升级后的配对设备默认行为。  
链接：[发布记录](https://github.com/openclaw/openclaw/releases) · [配对设备默认行为变更](https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1)

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2027-01-02｜观察窗口：所提供的过去 24 小时动态**

> **口径说明**：以下 Issues、PR 数均为窗口内的**更新条目数**，不是新增数或合并数；`CLOSED` 不自动等于已合并。健康度仅评价当日可见维护信号，不代表长期排名。NanoClaw、CoPaw 的项目名称与条目仓库地址存在不一致，需进一步核实。

## 1. 生态全景

本次覆盖的 **13 个项目共记录 86 条 Issue 更新、134 条 PR 更新、6 条发布记录**，活动主要集中在 OpenClaw、Hermes Agent 和 ZeroClaw，三者贡献了约 **85% 的 PR 更新量**。当日生态工作重心不是单纯扩展模型接入，而是提升消息送达、会话一致性、自动化可控性及工具反馈的可信度。多智能体编排、MCP 工具接入和 microVM 隔离执行形成新的探索方向，但多数仍处于开放 PR 或提案阶段。整体呈现“**能力继续扩张、可靠性加速补课**”的状态，项目间真正值得比较的是可验证交付，而非更新数量本身。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当日健康度与主要观察 |
|---|---:|---:|---|---|
| **OpenClaw** | 22 | 38 | 3 条记录：1 个 Beta、2 个历史版本记录 | 高活跃、可靠性治理明确；安全 P1、跨端状态和待审队列带来验证压力 |
| **NanoBot** | 1 | 8 | 无 | 修复密集，覆盖用量历史、目标取消、WebUI；P0 关闭项需核实交付 |
| **Hermes Agent** | 50 | 50 | 3 条：v1.1.3、2 个 Canary | 当日更新量最高；多智能体扩张与数据库、网关可靠性压力并存 |
| **PicoClaw** | 0 | 1 | 无 | 仅文档链接修复，样本不足以评价长期健康度 |
| **NanoClaw** | 0 | 4 | 无 | 配置与技能文档维护；其中 2 条为镜像机器人 PR，均待合并 |
| **NullClaw** | 0 | 0 | 无活动记录 | 当日无活动，不能据此判断停滞 |
| **IronClaw** | 0 | 0 | 无活动记录 | 同上 |
| **LobsterAI** | 4 | 1 | 无 | 账号支持与 MCP 接入为主；申诉尚未形成明确闭环 |
| **TinyClaw** | 0 | 0 | 无活动记录 | 当日无活动，长期状态未知 |
| **Moltis** | 1 | 0 | 无 | 新增 microVM 后端提案，尚无集成实现 |
| **CoPaw** | 4 | 6 | 无 | 稳定性修复供给积极；调度结束条件与跨会话记忆需优先处理 |
| **ZeptoClaw** | 0 | 0 | 无活动记录 | 当日无活动，长期状态未知 |
| **ZeroClaw** | 4 | 26 | 无；有 v0.9.2 准备信号 | 工程修复活跃，至少一项插件修复确认合并；依赖告警仍待闭环 |
| **合计** | **86** | **134** | **6 条记录** | 发布记录不等于 6 个全新稳定版本 |

**解读边界：**OpenClaw 的两个历史版本规模、Hermes v1.1.3 汇总的 1,691 个 PR，均不能计入当日交付量；单日开放 PR 数也不能直接证明长期审查积压。

## 3. OpenClaw 在生态中的定位

### 优势：跨端、多渠道与设备协同的工程覆盖较广

OpenClaw 当日工作同时覆盖 Android、iOS、Teams、Signal、LINE、语音、配对设备和 PostgreSQL。相较主要聚焦桌面交互的 NanoBot，以及当日以插件、渠道适配为主的 ZeroClaw，OpenClaw 显示出更广的**跨端协同与执行权限治理需求**。

这也是其复杂度来源：消息投递、会话恢复、异步任务和节点审批必须跨多个组件保持一致，局部修复难以替代端到端验证。

### 技术路线：更强调“助手在哪里运行、以什么权限执行”

- **OpenClaw**：配对节点、聊天承载位置、命令审批和工作区隔离，是当日最清晰的系统性议题。
- **Hermes Agent**：更突出的候选方向是多智能体结果汇总、分支集成测试、任务恢复及消息来源身份。
- **ZeroClaw**：可见工作侧重 WASM 插件生命周期、渠道适配、可选 provider 与运行时扩展。
- **NanoBot / CoPaw**：更多围绕最终用户的桌面交互、目标取消、调度正确性和历史信息复用。

尤其值得注意的是，OpenClaw Beta 将已配对 Mac、Linux 设备默认用于聊天承载，属于**部署职责变化**，而非普通界面更新。仅执行命令的节点应检查：

```yaml
nodeHost.workerRuns.enabled: false
```

### 社区规模：属于当日高活动梯队，但无法判断用户规模领先

OpenClaw 的 **38 条 PR 更新**低于 Hermes 的 50 条，高于 ZeroClaw 的 26 条，属于本窗口的核心活动项目。历史版本记录中的 71、73 位贡献者说明其存在多人协作，但这些是版本口径，不能与其他项目的单日数据直接比较。

**结论：OpenClaw 的可见优势是场景广度与系统集成深度；现有数据不足以证明其用户数、开发者数或社区满意度领先。**

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与分析 |
|---|---|---|
| **异步状态与消息可靠性** | OpenClaw、Hermes、NanoBot、CoPaw、ZeroClaw | 消息排队、回复目标、流式输出、UI 状态及插件生命周期需保持一致；不能把“已提交”当作“已完成” |
| **自动化可控结束与可靠告警** | OpenClaw、NanoBot、CoPaw、Hermes | 防止任务无法清理、取消后复活、有限任务无限重复、告警未入队便标记已通知 |
| **长期记忆与多会话数据治理** | OpenClaw、Hermes、CoPaw、NanoBot、ZeroClaw | 并发隔离、跨会话检索、历史保留、资料切分及费用记录，正在成为长期使用的基础能力 |
| **MCP 与真实事务工具接入** | NanoBot、LobsterAI、Hermes、ZeroClaw | 本地文件与媒体、邮件、远程 MCP、工具替换与连接兼容性；接入后仍需治理权限和数据完整性 |
| **执行隔离与授权边界** | OpenClaw、Hermes、Moltis、ZeroClaw | 审批与实际执行一致、智能体消息来源区分、microVM 后端；不同问题不能混同为同一种隔离方案 |
| **部署与更新体验** | NanoBot、Hermes、NanoClaw、PicoClaw、OpenClaw | 首次启动、网关升级、配置解析、部署文档及默认职责变化，直接影响可用性 |

其中两组跨项目信号需要降权解读：

- **OmniGet** 同时出现在 NanoBot 与 LobsterAI：说明有跨生态接入活动，不足以证明广泛用户需求。
- **ChronoVM** 同时出现在 Moltis 与 ZeroClaw：说明隔离执行方案正在寻求集成，不代表两个项目已采纳，更不代表性能与安全主张已验证。

## 5. 差异化定位分析

以下为**本窗口体现的侧重点**，不是对项目全部能力的完整定义。

| 项目 | 可见功能侧重 | 更匹配的需求场景 | 技术架构信号 |
|---|---|---|---|
| **OpenClaw** | 跨端助手、多渠道消息、设备协作 | 多设备持续运行、需要明确执行授权的个人或团队 | Gateway、配对节点、PostgreSQL、审批与工作区隔离 |
| **Hermes Agent** | 多智能体编排、分支任务、办公与语音 | 复杂任务自动化、并行智能体、自托管与桌面混合使用 | 共享状态库、网关、插件、会话树与任务恢复候选实现 |
| **NanoBot** | 桌面/WebUI、本地文件交付、用量可视化 | 重视安装与日常交互顺畅度的个人用户 | Windows Python 运行时预构建、WebUI、MCP 预设 |
| **ZeroClaw** | 渠道与 provider 扩展、插件运行质量 | 需要可选集成和运行时扩展的开发者 | Rust/Cargo、WASM 插件、可选 provider、远程隔离执行提案 |
| **CoPaw** | 定时任务、历史检索、Console 工具交互 | 依赖周期任务和长期信息积累的用户 | 每会话数据库、工具批处理、Shell 输出治理 |
| **NanoClaw** | 容器化运行、安装配置和技能准确性 | 希望维护可预测运行环境的自托管用户 | agent 镜像、宿主与安装脚本共享配置逻辑 |
| **LobsterAI** | MCP 市场与事务型工具接入 | 希望通过市场降低外部工具配置成本的用户 | 邮件连接器、本地 MCP 接入；账号服务连续性同样重要 |
| **Moltis** | 执行沙箱扩展探索 | 关注自有基础设施上隔离执行的开发者 | `SandboxBackend` 与 KVM microVM 集成提案 |

PicoClaw 当日仅有文档更新；NullClaw、IronClaw、TinyClaw、ZeptoClaw 无活动，**不能用本窗口数据推导其功能定位、架构优劣或目标用户变化**。

## 6. 社区热度与成熟度

### 活跃度分层

| 分层 | 项目 | 判断 |
|---|---|---|
| **高活动量** | Hermes、OpenClaw、ZeroClaw | 更新面广，但迭代方向不同，不能统一解释为新增功能快速交付 |
| **中等活动量** | NanoBot、CoPaw | 聚焦具体体验与核心行为修复，质量巩固特征明显 |
| **低活动量、有维护或提案** | NanoClaw、LobsterAI、PicoClaw、Moltis | 配置、文档、支持或集成探索为主 |
| **窗口内无活动** | NullClaw、IronClaw、TinyClaw、ZeptoClaw | 无法评价长期迭代阶段 |

### 快速扩张与质量巩固并非互斥

- **Hermes**：多智能体候选能力扩张最明显，同时承担较大的基础可靠性修复压力。
- **OpenClaw**：以质量收敛为主，但设备默认职责变化表明部署模型仍在演进。
- **ZeroClaw**：修复、发布准备和可选扩展并行。
- **NanoBot、CoPaw**：当日更接近质量巩固阶段。

### 开发活跃不等于讨论热烈，更不等于成熟

可见 Issue 中，OpenClaw 最高为 **6 条评论**，NanoBot、ZeroClaw 等项目的展示条目互动很少，PR 评论数据又普遍缺失。因此，当前能识别的是**开发活动集中度**，而非可靠的社区人气排名。

成熟度更应看：修复是否发布、升级能否回滚、异步任务能否恢复、权限行为能否验证。目前各项目的数据都不足以支持统一成熟度评分。

## 7. 值得关注的趋势信号

### 1. “状态可信”正在成为智能体产品的核心质量指标

消息已送达却继续告警、任务宣告完成却无法结束、取消后目标重新出现，说明问题不只在模型能力，而在运行系统的状态管理。

**开发参考：**明确区分“请求已接收、执行中、外部结果已确认、失败、结果未知”，建立幂等操作、重试边界与可恢复记录。

### 2. 多智能体竞争开始转向编排工程，而不只是智能体数量

Hermes 的结果压缩、集成测试、恢复运行和消息来源区分，显示复杂协作需要解决上下文、故障恢复与授权语义。

**开发参考：**优先建设结果协议、失败汇总、恢复点和集成验证，再扩大并行规模。

### 3. 长期运行暴露数据架构取舍

OpenClaw、Hermes 面临共享数据写入干扰；CoPaw 则出现拆分会话库后跨会话检索受限的报告。两者共同说明：**写入隔离与全局检索不能只优化一端。**

**开发参考：**同时测试会话数量增长、长会话压缩、并发写入和跨会话查询，而非只测试单次对话。

### 4. 工具生态的重点从“能连接”转向“连接后可信”

Gmail 字段缺失、MCP 工具优先级不确定、渠道回复目标丢失等问题，可能让模型基于不完整上下文作出错误判断。

**开发参考：**为连接器定义必需字段、缺失值语义、权限范围和兼容性测试；让不确定性对模型与用户都可见。

### 5. 隔离执行受到关注，但不能替代授权治理

microVM 提案与 OpenClaw 的审批修复分别针对不同层次：前者限制执行环境，后者确保执行符合批准意图。

**开发参考：**分别设计执行前授权、运行中隔离和执行后审计，避免把沙箱视为完整安全方案。

### 6. 升级和默认配置本身就是产品接口

设备承载职责变化、Windows 旧网关残留、Linux 重启失败，都可能在“功能没有变化”的情况下破坏工作流。

**开发参考：**将升级测试、默认值迁移、配置校验与回滚路径纳入发布门禁。

---

## 决策结论

- **关注跨设备、跨渠道与执行授权：**优先评估 OpenClaw，同时核验安全 P1 的实际发布状态和 Beta 默认行为。
- **关注复杂多智能体任务：**重点跟踪 Hermes，但应区分候选 PR 与稳定版已具备能力。
- **关注可扩展运行时与渠道适配：**ZeroClaw 值得观察，短期重点是依赖告警和渠道修复闭环。
- **关注个人桌面体验或定时自动化：**分别评估 NanoBot、CoPaw，并针对历史保留、取消语义和调度结束条件做验收。

**本期最重要的选型原则：以真实工作流的可验证可靠性为首要依据，用更新量判断投入方向，而不用它替代交付质量。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2027-01-02｜统计范围：所提供的过去 24 小时数据**

> 数据说明：本次记录的创建、更新时间均标注为 2027-01-01，未提供具体时间与时区。PR 的 `CLOSED` 状态无法区分“已合并”与“关闭未合并”，下文统一按“已关闭”表述，不将其视为已落地功能；PR 评论数缺失，也不据此判断讨论热度。

## 1. 今日速览

过去 24 小时，NanoBot 有 **8 条 PR 更新、1 条 Issue 更新，无新版本发布**，其中 3 条 PR 待合并、5 条已关闭，唯一更新的 Issue 也已关闭。开发活动主要集中在 WebUI 交互、用量数据可靠性、Windows 首次启动体验和目标取消逻辑，整体呈现**稳定性修复与使用体验打磨并行**的态势。风险上最值得关注的是标注 P0 的用量历史保留问题，以及仍待处理、标注 P1 的目标取消竞态问题。贡献较集中：chengyongru 提交了本批 8 条 PR 中的 6 条；工程活动较活跃，但现有数据不足以评估社区讨论强度或修复实际交付情况。  
相关链接：[PR 列表](https://github.com/HKUDS/nanobot/pulls) · [用量历史 #7797](https://github.com/HKUDS/nanobot/pull/7797) · [目标取消 #7795](https://github.com/HKUDS/nanobot/pull/7795)

## 2. 项目进展

本次有 **5 条 PR 已关闭**，覆盖数据可靠性、文件交互、输入体验和 Android 工程检查；是否已合并、是否进入可安装版本，仍需核实。

| 已关闭 PR | 主要推进内容 | 对用户或项目的价值 |
|---|---|---|
| [#7797 用量历史保留与仪表盘查询优化](https://github.com/HKUDS/nanobot/pull/7797) · P0 | 针对调用记录数量上限、400 天清理规则可能造成历史丢失的问题，提出保留单次调用记录并限制仪表盘查询范围 | 兼顾统计历史完整性与查询性能，是本批最重要的数据可靠性修复方向 |
| [#7800 本地视频播放与二进制文件下载](https://github.com/HKUDS/nanobot/pull/7800) · P2 | 修复可读本地视频链接不可点击、ZIP 等文件链接难以区分的问题 | 改善智能体生成文件后的查看与下载流程，减少要求重新输出附件的操作 |
| [#7796 恢复第二次 Enter 立即发送队列消息](https://github.com/HKUDS/nanobot/pull/7796) | 修复流式回复期间，首次 Enter 排队消息后，再次 Enter 无效的回归 | 恢复键盘优先用户的连续对话效率 |
| [#7789 Android Lint 与测试报告完善](https://github.com/HKUDS/nanobot/pull/7789) · P2 | 为多个模块增加 Lint，检查失败时仍上传报告；收紧工作流权限，APK 缺失时使上传步骤失败 | 提升 CI 可诊断性、构建产物检查与权限控制水平 |
| [#7790 Paper 输入框背景模糊修复](https://github.com/HKUDS/nanobot/pull/7790) · P2 | 处理聊天文本在输入框后方仍清晰可见、与草稿重叠的视觉回归 | 改善阅读与编辑体验，并提示仅检查 CSS filter 不足以捕捉该问题 |

**整体判断：**本批进展以修复和工程加固为主，而非新增大型能力。若上述关闭项均已合并，将改善“统计记录—文件交付—消息输入—构建检查”多个常用环节；但不能据关闭数量直接计算交付完成率。  
来源：[本批 PR 所在列表](https://github.com/HKUDS/nanobot/pulls?q=is%3Apr)

## 3. 社区热点

**当前无法按评论数或反应数识别真实讨论热点。**唯一 Issue 为 0 评论、0 👍；全部 PR 均为 0 👍，评论数字段缺失。以下按影响面列为“值得关注的议题”，不代表社区热度排名。

- **本地文件与媒体工作流**：用户提出为 Apps → MCP 增加 OmniGet 预设；同时，WebUI 出现本地视频播放和二进制下载改进。两者共同反映出“个人助手处理本机文件与媒体”的需求，但没有证据说明它们属于同一实施计划。  
  链接：[Issue #7794](https://github.com/HKUDS/nanobot/issues/7794) · [PR #7800](https://github.com/HKUDS/nanobot/pull/7800)

- **长期使用数据的可信度**：用量历史问题涉及失败请求挤占真实活动记录，以及旧记录清理，影响用户对长期使用统计的信任。  
  链接：[PR #7797](https://github.com/HKUDS/nanobot/pull/7797)

- **用户对后台目标的控制权**：取消目标不应终止当前回复，也不应随后被仍在运行的创建操作恢复，是个人助手可控性的重要边界。  
  链接：[PR #7795](https://github.com/HKUDS/nanobot/pull/7795)

## 4. Bug 与稳定性

以下优先采用 PR 已给出的优先级；无标签项单独列出，不自行补定严重级别。

| 严重程度 | 问题与影响 | 是否已有 Fix PR | 当前状态 |
|---|---|---|---|
| **P0** | 失败请求激增、记录数量上限和时间清理规则可能导致真实用量历史被删除 | 有：[ #7797](https://github.com/HKUDS/nanobot/pull/7797) | 已关闭，合并情况待核实 |
| **P1** | 取消目标可能中断当前回复；创建目标操作尚未完成时，目标可能在取消后重新出现 | 有：[ #7795](https://github.com/HKUDS/nanobot/pull/7795) | **待合并** |
| **P2** | 请求历史含截图时，无关 HTTP 400 可能被误判为图片能力问题，误导用户切换预设 | 有：[ #7799](https://github.com/HKUDS/nanobot/pull/7799) | **待合并** |
| **P2** | 可读本地视频链接不可用，二进制文件链接与缺失文件表现相似 | 有：[ #7800](https://github.com/HKUDS/nanobot/pull/7800) | 已关闭，合并情况待核实 |
| **P2** | Paper 模式下，输入框后方聊天文本未正确模糊，与草稿重叠 | 有：[ #7790](https://github.com/HKUDS/nanobot/pull/7790) | 已关闭，合并情况待核实 |
| **未标注** | 流式回复期间，第二次 Enter 无法立即发送已排队消息 | 有：[ #7796](https://github.com/HKUDS/nanobot/pull/7796) | 已关闭，合并情况待核实 |

本批数据**未提供明确的崩溃报告**。稳定性关注点主要是数据保留、异步操作竞态和 WebUI 回归；维护者应优先确认 P0 修复是否实际进入主分支，并推动 P1 目标取消修复完成验证。

## 5. 功能请求与路线图信号

| 方向 | 当前信号 | 下一版本判断 |
|---|---|---|
| **Windows 安装及首次启动提速** | [PR #7798](https://github.com/HKUDS/nanobot/pull/7798) 提议在 Windows 构建端预构建可重定位 Python 环境，减少首次启动时安装 CPython 和依赖的等待 | 已有开放实现 PR，是明确的近期候选；仍取决于审查及打包验证 |
| **本地媒体预览与文件下载** | [PR #7800](https://github.com/HKUDS/nanobot/pull/7800) 已关闭，面向现有聊天文件链接交互 | 若已合并，可能成为后续版本体验改进；当前不能确认已纳入 |
| **OmniGet MCP 预设** | [Issue #7794](https://github.com/HKUDS/nanobot/issues/7794) 请求补充本机文件和媒体相关预设，现已关闭，未提供关联实现或关闭原因 | 只能视为需求信号，不能认定已接受或已完成 |

当前最清晰的产品方向是：**降低桌面端首次使用门槛，并完善助手处理本地文件后的交付体验**。上述记录未提供正式里程碑或发布时间承诺。

## 6. 用户反馈摘要

**本次没有可供提炼的 Issue 评论正文**：唯一 Issue 的评论数为 0，因此无法报告基于评论的满意度、共识或不满程度。以下仅来自需求正文与 PR 问题描述：

- **本机文件与媒体接入存在预设缺口**：需求提出者指出，现有 MCP 预设覆盖云服务和本地 Figma，但缺少面向用户自身文件与媒体的选项。  
  来源：[Issue #7794](https://github.com/HKUDS/nanobot/issues/7794)

- **生成结果可访问性不足会增加对话成本**：视频和压缩包已存在，却无法通过普通链接顺畅使用，用户需要再次要求特殊 Markdown 或独立附件。  
  来源：[PR #7800](https://github.com/HKUDS/nanobot/pull/7800)

- **键盘工作流对交互回归敏感**：排队消息后仍需点击“Send now”，打断了连续键盘操作。  
  来源：[PR #7796](https://github.com/HKUDS/nanobot/pull/7796)

- **错误提示必须与真实原因匹配**：将普通 HTTP 400 归因于图片能力，会让用户沿错误方向排查。  
  来源：[PR #7799](https://github.com/HKUDS/nanobot/pull/7799)

## 7. 待处理积压

**现有样本无法识别“长期未响应”积压**：记录均创建于 2027-01-01，且缺少维护者响应时间、审查记录和更早的开放条目。当前应关注的是以下待处理项，而非将其标记为陈年积压。

| 关注顺序 | 待处理项 | 建议维护动作 |
|---|---|---|
| 1 | [#7795 目标取消逻辑 · P1](https://github.com/HKUDS/nanobot/pull/7795) | 优先审查异步竞态，验证“取消不打断当前回复”和“目标不会复活” |
| 2 | [#7799 HTTP 400 错误归因 · P2](https://github.com/HKUDS/nanobot/pull/7799) | 核验原始 provider 错误透传，并确保显式禁用图片输入的提示仍正常 |
| 3 | [#7798 Windows 预构建运行时 · P2](https://github.com/HKUDS/nanobot/pull/7798) | 验证干净系统首次启动、环境可重定位性及离线修复路径 |
| 状态核验 | [#7797 用量历史 · P0](https://github.com/HKUDS/nanobot/pull/7797) | 确认是否合并及发布，明确修复生效范围；现有摘要未说明历史已删数据能否恢复 |
| 需求闭环 | [#7794 OmniGet 预设](https://github.com/HKUDS/nanobot/issues/7794) | 核实关闭原因，避免将关闭误解为已支持 |

**健康度结论：**NanoBot 本期工程活动较活跃，修复覆盖面广，并有测试、CI 和权限收紧等质量投入。主要不确定性不在更新数量，而在于高优先级修复的实际合并与交付状态；社区互动和长期积压状况则需要更完整的数据才能判断。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2027-01-02｜统计范围：所提供的过去 24 小时 GitHub 更新**

> **数据口径**：本报告基于 50 条 Issue、50 条 PR 的统计，以及其中展示的 30 条 Issue、20 条 PR 摘要。未提供完整评论、审查记录及合并记录；下文区分“用户报告”“待合并方案”和“已发布内容”，不将关闭等同于合并，也不将开放 PR 视为已交付功能。

## 1. 今日速览

Hermes Agent 过去 24 小时有 **50 条 Issue 更新、50 条 PR 更新及 3 个版本发布**，开发与问题反馈活跃。正式版 **v1.1.3** 发布说明称汇总了自 v1.1.2 以来合并的 **1,691 个 PR**，覆盖桌面、CLI、Docker 与 Cloud 等渠道，但这一数字不是当天合并量。[发布记录](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)

当前最鲜明的开发方向是**多智能体编排工程化**：批量结果压缩、分支集成测试、可恢复任务运行与智能体消息身份区分均有开放 PR。[相关 PR #181876](https://github.com/NousResearch/hermes-agent/pull/181876)、[#181861](https://github.com/NousResearch/hermes-agent/pull/181861)

稳定性方面，共享数据库写锁、网关升级与重启、语音误打断是值得优先跟进的风险；其中数据库查询优化已有待合并方案，但尚不能据此宣布问题解决。[Issue #181779](https://github.com/NousResearch/hermes-agent/issues/181779)、[PR #181866](https://github.com/NousResearch/hermes-agent/pull/181866)

**健康度判断：开发活跃、覆盖场景广，但交付后的可靠性验证压力较大。** 本窗口 PR 中 49 条仍开放、1 条已合并或关闭，不能据此推断长期合并效率；已展示条目的讨论量也不足以证明形成了广泛社区共识。[PR 列表](https://github.com/NousResearch/hermes-agent/pulls)

## 2. 版本发布

| 版本 | 已知更新 | 破坏性变更与迁移提示 |
|---|---|---|
| [**v1.1.3**](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3) | 2027-01-01 发布，定位为补丁版。发布说明称汇总 v1.1.2 以来的 1,691 个已合并 PR，为 macOS、Windows、Linux 桌面端、Microsoft Store、CLI、Docker 与 Hermes Cloud 提供稳定发布。 | 所给摘要**没有列出**具体破坏性变更、数据库迁移或配置调整，不能据此认定完全无兼容风险。 |
| [canary.20270101T192859Z-v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T192859Z-v1.1.3) | 基于 v1.1.3 的 Canary 构建；摘要展示了桌面下载信息。 | 未提供变更清单，无法确认相对稳定版的新增功能与修复范围。 |
| [canary.20270101T064715Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T064715Z-v1.1.2) | 基于 v1.1.2 的 Canary 构建。 | 该构建有 Hermes Mail 控制接口返回 404 的用户报告；尚不清楚稳定版是否受影响。[Issue #181806](https://github.com/NousResearch/hermes-agent/issues/181806) |

**升级建议（非官方迁移说明）**：生产用户宜先备份配置与会话数据，再验证网关重启、定时任务和语音等关键工作流。Windows MSIX 用户尤其应检查更新后是否仍残留指向旧安装包的网关进程；已有相关故障报告，但不能确认 v1.1.3 是否修复。[Issue #181774](https://github.com/NousResearch/hermes-agent/issues/181774)

## 3. 项目进展

### 已关闭：回复目标保留修复，交付状态仍需核实

- [**PR #181858：跨命令与排队轮次保留回复目标**](https://github.com/NousResearch/hermes-agent/pull/181858)  
  状态为 **CLOSED**，拟将回复链上下文保留扩展至 `/btw`、steering、队列、目标启动及 WhatsApp 回复媒体等路径。摘要自述通过 155 项 Python 测试与 4 项 Node 测试，但**未提供已合并证据**。
- [**PR #181864：同主题开放实现**](https://github.com/NousResearch/hermes-agent/pull/181864)  
  同日另有开放 PR 处理回复目标保留。两者的替代或承接关系未明确，维护者宜说明后续跟踪入口。

### 正在推进：重点能力仍处于候选阶段

| 方向 | 待合并进展 | 对项目的意义 |
|---|---|---|
| 多智能体结果汇总 | [#181876](https://github.com/NousResearch/hermes-agent/pull/181876)：大批子智能体结果超长时，生成简洁总览并优先显示失败 | 减少主智能体上下文被结果淹没，提高故障定位效率 |
| 多分支集成验证 | [#181869](https://github.com/NousResearch/hermes-agent/pull/181869)：将多个智能体分支汇入同一测试分支并定位冲突 | 从“各自测试通过”迈向“组合后仍可用” |
| 大规模任务恢复 | [#181861](https://github.com/NousResearch/hermes-agent/pull/181861)：脚本化运行大量智能体并支持崩溃后恢复 | 增强长时间、多任务执行的可恢复性 |
| 工具调用防循环 | [#181860](https://github.com/NousResearch/hermes-agent/pull/181860)：归一化结果中的易变时间字段，改善重复调用识别 | 针对同一浏览器调用连续执行 25 次仍未触发防护的案例 |

**进展评估**：今日可见的候选能力推进较实质，尤其集中于多智能体运行质量；但已展示数据不足以确认任何一项上述开放 PR 已交付。版本发布是明确里程碑，单日新增功能落地量则无法准确量化。

## 4. 社区热点

**互动数据限制**：已展示 Issue 的最高评论数仅为 **1**，点赞均为 **0**；PR 评论字段为 `undefined`，不能当作零，也无法据此排名。以下是并列高评论条目中的重点，以及重复出现的问题主题，而非高热度共识。

| 议题 | 可见互动 | 背后诉求 |
|---|---:|---|
| [语音回复被误打断 #181715](https://github.com/NousResearch/hermes-agent/issues/181715) | 1 评论 | Windows 桌面语音用户需要可靠的打断检测、静音配置和一致的状态反馈 |
| [MCP 默认 User-Agent 导致 403 #181789](https://github.com/NousResearch/hermes-agent/issues/181789) | 1 评论 | 远程 MCP 接入应减少客户端默认行为引发的兼容性障碍 |
| [Kanban 派发板上下文错误 #181837](https://github.com/NousResearch/hermes-agent/issues/181837) | 1 评论 | 多看板自动化需要严格隔离上下文，避免插件读取错误任务环境 |
| [插件更新后后台仍运行旧代码 #181679](https://github.com/NousResearch/hermes-agent/issues/181679) | 1 评论 | 插件更新需要完整的依赖失效与重载机制，而非仅检查 `dashboard/` 文件 |
| [cron 告警入队失败却提前标记已通知 #181694](https://github.com/NousResearch/hermes-agent/issues/181694) | 1 评论 | 自动化失败不仅要记录日志，还必须确保告警真正送达 |

语音问题另有独立报告描述“麦克风拾取扬声器声音后中断自身回复”，说明该使用场景值得集中排查，但两条报告是否完全同源仍需确认。[Issue #181857](https://github.com/NousResearch/hermes-agent/issues/181857)

## 5. Bug 与稳定性

以下为**基于潜在影响范围的分析排序，并非官方严重等级**。“未见 fix PR”仅指所给摘要中未展示对应修复。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：跨会话可用性** | [#181779](https://github.com/NousResearch/hermes-agent/issues/181779)：压缩后的提示刷新据报持有共享 `state.db` 写锁至少 **105.4 秒**，其他聊天写入等待上限为 60 秒，导致无关会话中断 | **有疑似相关开放方案**：[PR #181866](https://github.com/NousResearch/hermes-agent/pull/181866) 优化同一函数的索引利用；是否完整解决锁占用仍需验证 |
| **高：会话身份可恢复性** | [#181850](https://github.com/NousResearch/hermes-agent/issues/181850)：Android 官方应用归档 Bot Chat 后，据报无法通过恢复操作找回其 Bot Chat 身份；不等同于已确认聊天内容丢失 | 未见 fix PR |
| **高：网关升级可靠性** | [#181774](https://github.com/NousResearch/hermes-agent/issues/181774)：Windows MSIX 更新后旧网关残留，可能引发 cron 找不到文件及 “No shell found” | 未见 fix PR |
| **高：服务恢复** | [#181743](https://github.com/NousResearch/hermes-agent/issues/181743)：Linux/systemd 重启可能把旧 PID 当成替代进程，跳过兜底启动，令服务保持非活动状态 | 未见 fix PR |
| **高：告警可靠性** | [#181694](https://github.com/NousResearch/hermes-agent/issues/181694)：通知尚未成功入队便标记已告警，可能在默认六小时节流期间继续抑制通知 | 未见 fix PR |
| **中高：本地资源控制** | [#181820](https://github.com/NousResearch/hermes-agent/issues/181820)：统一内存主机的本地运行时提示缓存缺少约束，规划器缺少预留内存调节项 | 未见 fix PR；摘要不足以确认是否发生 OOM |
| **中高：语音核心体验** | [#181715](https://github.com/NousResearch/hermes-agent/issues/181715)、[#181857](https://github.com/NousResearch/hermes-agent/issues/181857)：误打断、回声触发、静音参数未生效及状态不同步 | 未见 fix PR |
| **中：自动化上下文隔离** | [#181837](https://github.com/NousResearch/hermes-agent/issues/181837)：Kanban claim/block hook 携带进程级当前看板，而非被派发看板 | 未见 fix PR |
| **中：连接器数据完整性** | [#181759](https://github.com/NousResearch/hermes-agent/issues/181759)：Google Calendar LIST/GET 返回缺少事件标题 | 未见日历修复；[PR #181875](https://github.com/NousResearch/hermes-agent/pull/181875) 修复的是 **Gmail** 缺少抄送、附件和接收时间，不能混为同一修复 |
| **中：损坏状态容错** | [#181733](https://github.com/NousResearch/hermes-agent/issues/181733)、[#181734](https://github.com/NousResearch/hermes-agent/issues/181734)、[#181732](https://github.com/NousResearch/hermes-agent/issues/181732)：会话环境或冻结终端策略损坏时泄漏 `JSONDecodeError` | 未见 fix PR；反映多个入口的异常处理一致性问题 |

另需关注桌面新版本反馈：[v1.1.3+52 用户消息悬停闪烁 #181854](https://github.com/NousResearch/hermes-agent/issues/181854)。它是新版环境中的问题报告，尚不能直接认定为相对旧版的回归。

## 6. 功能请求与路线图信号

### 已有实现 PR：近期候选信号较强，但无发布承诺

- **多智能体控制与可信协作**：新增消息来源区分，避免把其他智能体发来的消息包装成用户指令；另有竞赛式任务运行和计分机制。两者显示项目正补齐多智能体的权限语义与评测基础设施。[PR #181862](https://github.com/NousResearch/hermes-agent/pull/181862)、[PR #181867](https://github.com/NousResearch/hermes-agent/pull/181867)
- **会话树与分支探索**：支持从已完成轮次分叉、设置分支标签与摘要，并从 CLI 查看树结构。[PR #181868](https://github.com/NousResearch/hermes-agent/pull/181868)
- **桌面模型列表刷新**：在模型选择器中主动重新获取提供商模型目录，改善缓存过时体验。[PR #181863](https://github.com/NousResearch/hermes-agent/pull/181863)
- **Marketplace 前向兼容**：旧版遇到较新的代理包格式时仍展示条目并给出提示，而非直接隐藏或判为损坏。[PR #181878](https://github.com/NousResearch/hermes-agent/pull/181878)

### 需求已提出：尚未看到对应实现

- **自托管接入**：Hermes Light 首次设置时支持 SSH，服务于远程网关仅监听 loopback 的部署。[Issue #181856](https://github.com/NousResearch/hermes-agent/issues/181856)
- **跨 Profile 单向搜索授权**：允许 A 搜索 B、但禁止 B 搜索 A，替代当前双向开关。[Issue #181784](https://github.com/NousResearch/hermes-agent/issues/181784)
- **展示层隐私脱敏**：直播时隐藏工具参数、内网地址与会话敏感信息，而不改变实际执行内容。[Issue #181752](https://github.com/NousResearch/hermes-agent/issues/181752)
- **原生生成式 UI**：以交互卡片呈现天气、比较和计划等回答。[Issue #181741](https://github.com/NousResearch/hermes-agent/issues/181741)
- **Piper 语音细粒度配置**：暴露上游已支持的句间静音参数。[Issue #181719](https://github.com/NousResearch/hermes-agent/issues/181719)

## 7. 用户反馈摘要

> 未提供评论正文，以下从 Issue 描述及 PR 中的使用案例提炼，不冒充评论引述，也不推断整体满意度。

| 使用场景 | 真实痛点与反馈信号 |
|---|---|
| **免耳机语音助手** | 用户希望自然使用扬声器，但助手可能被自己的声音打断；一位报告者称降低麦克风增益可缓解。这是场景可用性问题，不只是音质问题。[#181857](https://github.com/NousResearch/hermes-agent/issues/181857) |
| **多聊天并行工作** | 用户无法接受一个聊天压缩上下文时，其他聊天也中断，说明会话隔离是实际可靠性需求。[#181779](https://github.com/NousResearch/hermes-agent/issues/181779) |
| **办公信息助手** | Gmail 返回字段不完整，曾导致助手误称邮件“只发给你”，实际存在抄送人；用户需要数据缺失可见，而非基于不完整数据作肯定判断。[PR #181875](https://github.com/NousResearch/hermes-agent/pull/181875) |
| **MCP 替代内置工具** | 用户配置 MCP 搜索/提取并在 `SOUL.md` 表达偏好后，助手仍使用失败的内置工具，暴露出工具优先级与替换配置缺少确定性。[#181834](https://github.com/NousResearch/hermes-agent/issues/181834) |
| **跨设备连续使用** | 桌面新建的空会话在移动/Web 最近列表中不可见，削弱跨端状态一致性。[#181773](https://github.com/NousResearch/hermes-agent/issues/181773) |
| **生态贡献** | Marketplace 投稿流程要求开 PR，但无写权限贡献者可能被五个开放 PR 的限制阻挡，形成贡献入口与仓库规则的冲突。[#181744](https://github.com/NousResearch/hermes-agent/issues/181744) |

**满意度结论**：现有样本主要是缺陷与需求，缺少明确正向评价，不能据此计算或判断总体满意度。可以确认的是，反馈已覆盖自托管、语音、办公连接器、多会话和生态贡献等较深入的使用场景。

## 8. 待处理积压

**无法确认“长期未响应”**：已展示条目主要创建于 2027-01-01 至 01-02，且缺少维护者回复时间、完整审查历史。以下应视为**优先跟进队列**，而非已证实的长期积压。

1. **先闭环跨会话数据库阻塞**：关联问题报告、查询优化与并发回归测试，确认修复覆盖锁持有时间，而不只是查询计划改善。[Issue #181779](https://github.com/NousResearch/hermes-agent/issues/181779)、[PR #181866](https://github.com/NousResearch/hermes-agent/pull/181866)
2. **补齐升级与重启故障回归测试**：分别覆盖 Windows 旧网关残留、Linux stale PID 误判，两者均影响后台服务持续运行。[#181774](https://github.com/NousResearch/hermes-agent/issues/181774)、[#181743](https://github.com/NousResearch/hermes-agent/issues/181743)
3. **明确重复 PR 的承接关系**：为回复目标保留修复指定唯一跟踪入口，解释关闭原因与最终交付状态。[已关闭 #181858](https://github.com/NousResearch/hermes-agent/pull/181858)、[开放 #181864](https://github.com/NousResearch/hermes-agent/pull/181864)
4. **核查第三方 CLI 与权限规则的一致性**：有报告称可选技能文档中的 `opencode pr` 操作未被仅面向 `gh/git` 的禁止 PR 规则覆盖；需确认实际授权边界，而非只调整文档措辞。[Issue #181859](https://github.com/NousResearch/hermes-agent/issues/181859)
5. **消除 Marketplace 投稿阻塞**：明确达到开放 PR 上限后的替代投稿或维护者接收流程，避免生态贡献被流程性拒绝。[Issue #181744](https://github.com/NousResearch/hermes-agent/issues/181744)

---

**日报结论**：Hermes Agent 已完成新的稳定版汇总发布，同时在多智能体编排、恢复与验证方面形成了一批重要候选能力。下一阶段最值得观察的不是新增功能数量，而是**数据库并发、网关生命周期、语音误打断及信息完整性问题能否形成可验证的修复闭环**。当前最强的项目健康信号是持续开发与具体场景反馈；主要风险则是候选能力扩张快于已验证交付。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报｜2027-01-02

> 统计范围：所提供的过去 24 小时 GitHub 更新数据。以下结论仅反映该窗口内的活动，不代表仓库全部历史状态。  
> 项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)

## 1. 今日速览

过去 24 小时，PicoClaw 仅有 **1 条 PR 更新**，无 Issue 更新、无 PR 合并或关闭，也无新版本发布，整体活跃度较低。唯一变更是修复英文 Docker 指南中指向模型配置说明的失效链接，目前仍待合并。本次活动体现了对文档可用性的维护，但尚未形成已合入的功能或稳定性改进。当前样本过少，不足以据此判断项目长期健康度或维护响应速度。  
相关链接：[PR #3515](https://github.com/sipeed/picoclaw/pull/3515)

## 2. 项目进展

**今日无已合并或关闭的 PR，暂无可确认的已落地变更。**

待合并进展如下：

| PR | 作者 / 状态 | 变更内容 | 影响与进度 |
|---|---|---|---|
| [#3515：修复 Docker 指南的 `model_list` 锚点](https://github.com/sipeed/picoclaw/pull/3515) | Aschenbath / OPEN | 英文 Docker 指南 `docs/guides/docker.md` 原先使用同页锚点 `#model-configuration-model_list`，但对应标题实际位于 `docs/guides/providers.md`；该 PR 将链接改为跨文档定位。 | 有助于读者从 Docker 部署说明跳转到模型配置说明。属于局部文档修复，尚未合并，不涉及已确认的运行时功能变化。 |

**整体推进幅度：**本日可见进展集中于一处文档导航问题，尚无代码功能交付或发布层面的推进。  
来源：[PR #3515](https://github.com/sipeed/picoclaw/pull/3515)

## 3. 社区热点

### 唯一可见活动：Docker 部署文档导航修复

- **讨论对象：**[PR #3515](https://github.com/sipeed/picoclaw/pull/3515)
- **互动数据：**👍 0；评论字段为 `undefined`，无法确认评论数量，不能将其视为零评论。
- **背后诉求：**Docker 部署流程中的模型配置入口应准确、可达，避免读者因失效锚点而中断配置查阅。
- **热度判断：**这是统计窗口内唯一更新项，但缺乏可确认的讨论和互动数据，不宜认定为高热度议题。

## 4. Bug 与稳定性

| 严重程度 | 问题 | 用户影响 | 修复状态 |
|---|---|---|---|
| 低：文档可用性 | Docker 指南中的模型配置锚点指向错误页面 | 读者无法通过该链接直接定位模型配置说明；现有数据未表明其影响程序运行 | 已有修复 PR，待合并：[PR #3515](https://github.com/sipeed/picoclaw/pull/3515) |

本统计窗口未提供新增崩溃、运行时 Bug 或回归问题报告。**无报告不等于不存在问题**，仅说明当前数据中未出现相关更新。  
数据范围参考：[项目 Issues](https://github.com/sipeed/picoclaw/issues)

## 5. 功能请求与路线图信号

- **未观察到新增功能需求。**窗口内无 Issue 更新，唯一 PR 为文档纠错，不能据此推断新增模型能力、智能体功能或部署特性正在推进。  
  链接：[项目 Issues](https://github.com/sipeed/picoclaw/issues)、[PR #3515](https://github.com/sipeed/picoclaw/pull/3515)
- **可见信号限于文档质量维护。**若 #3515 获得合并，将改善 Docker 部署与模型配置文档之间的衔接；目前没有版本归属或发布计划信息，无法判断是否纳入下一版本。  
  链接：[PR #3515](https://github.com/sipeed/picoclaw/pull/3515)

## 6. 用户反馈摘要

本次未提供 Issue 评论正文，也未提供可用的 PR 评论数据，因此**无法提炼真实用户的满意度、抱怨或使用频率**。

从 PR 描述只能确认一个具体使用场景：读者在查阅英文 Docker 指南时，需要进一步访问模型配置说明，而原有链接无法正确定位。这是贡献者报告的文档导航问题，不应扩大解释为普遍用户反馈。  
来源：[PR #3515](https://github.com/sipeed/picoclaw/pull/3515)

## 7. 待处理积压

- **当前待处理：**[PR #3515](https://github.com/sipeed/picoclaw/pull/3515) 仍处于 OPEN 状态，创建及更新日期均为 2027-01-01。建议维护者核对目标标题及相对链接在 GitHub 页面和文档站点中的跳转效果，再决定合并。
- **长期积压：**现有数据不足以识别长期未响应的重要 Issue 或 PR；#3515 创建时间较近，不应标记为长期积压。完整情况需结合[开放 Issues](https://github.com/sipeed/picoclaw/issues)与[开放 PR](https://github.com/sipeed/picoclaw/pulls)进一步核查。

---

**健康度结论：**本日呈现“低活动量、局部文档维护”的状态。可见维护信号是贡献者提交了一项明确的文档修复；但缺少评审、合并、发布及用户讨论数据，暂不宜对项目整体健康度作更强判断。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2027-01-02｜统计窗口：过去 24 小时**

> **数据说明**：本报告仅依据所提供的 GitHub 数据。项目标识为 `qwibitai/nanoclaw`，但 PR 条目指向 `nanocoai/nanoclaw`；下文链接按条目中的仓库信息构造，仓库归属关系有待核实。评论数为 `undefined`，表示数据缺失，不能视为零评论。

## 1. 今日速览

过去 24 小时共记录 **4 条 PR 更新，均处于待合并状态**；没有 Issue 更新，也没有新版本发布。活动主要集中在容器镜像刷新、安装配置一致性修复和自定义技能文档纠偏，整体呈现**低至中等强度、维护导向**的活跃状态。4 条 PR 中，2 条来自镜像刷新机器人，另 2 条涉及代码或文档调整，说明仍有持续维护，但不能据此判断社区讨论热度。当前没有已合并成果，相关改进尚不能视为已进入主分支或正式版本。

相关条目：[镜像刷新 #4820](https://github.com/nanocoai/nanoclaw/pull/4820)、[配置修复 #4819](https://github.com/nanocoai/nanoclaw/pull/4819)、[文档纠偏 #4818](https://github.com/nanocoai/nanoclaw/pull/4818)、[镜像刷新 #4817](https://github.com/nanocoai/nanoclaw/pull/4817)。

## 2. 项目进展

**今日合并或关闭的重要 PR：无。** 当前进展集中在待审变更，而非已交付功能。

| PR | 主要内容 | 进展与价值 |
|---|---|---|
| [#4819：统一 `.env` 读写逻辑](https://github.com/nanocoai/nanoclaw/pull/4819) | Photon 安装脚本改用共享辅助函数，消除其与宿主端 `src/env.ts` 的解析、写入差异 | 有望解决重复配置键导致凭据更新不生效，以及读取保留引号的问题；仍待合并 |
| [#4818：纠正 self-customize 技能说明](https://github.com/nanocoai/nanoclaw/pull/4818) | 移除通过已删除的 `send_to_agent` 工具委派源码修改等不准确承诺 | 使智能体指导更符合容器实际能力，减少无效操作和错误预期；属于文档修正，不是新增自修改能力 |
| [#4817](https://github.com/nanocoai/nanoclaw/pull/4817)、[#4820](https://github.com/nanocoai/nanoclaw/pull/4820)：刷新 agent 镜像 | 分别将 `v2026.11.0` 对应镜像更新至时间戳为 `20270101T0829`、`20270101T1146` 的 hardened 镜像 | 体现镜像维护活动；摘要未说明具体漏洞、依赖差异或验证结果，不能据此确认安全问题已修复 |

**整体判断**：当天主要在补齐可靠性和文档准确性，尚无可确认的功能交付增量。

## 3. 社区热点

**无法可靠评选“讨论最活跃”条目**：所有 PR 的评论数均缺失，已提供的 👍 数均为 0，且没有 Issue 更新。

从影响范围而非讨论热度看，值得关注的是：

- **配置修改是否真正生效**：[#4819](https://github.com/nanocoai/nanoclaw/pull/4819) 暴露出安装脚本与运行时对同一 `.env` 文件理解不一致的问题。其背后的核心诉求是配置行为可预测，避免“已更新凭据，但服务仍使用旧值”。
- **智能体能力说明是否可信**：[#4818](https://github.com/nanocoai/nanoclaw/pull/4818) 反映技能文档需要与工具生命周期、容器权限边界同步，避免智能体依照过时说明执行不可完成的任务。

## 4. Bug 与稳定性

以下按**潜在影响**排序，并非维护者给出的正式严重级别；这些问题来自 PR 摘要，不是当天新增 Issue。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **中：配置可靠性** | `.env` 存在重复键时，旧写入器更新第一处，而宿主读取最后一处，可能继续使用旧 Photon 凭据；独立读取器还会保留引号 | 已有 fix PR，待合并：[ #4819](https://github.com/nanocoai/nanoclaw/pull/4819) |
| **低至中：技能执行可靠性** | self-customize 文档引用已删除工具，并对容器内源码修改能力作出不准确承诺，可能造成执行失败或误导 | 已有文档修复 PR，待合并：[ #4818](https://github.com/nanocoai/nanoclaw/pull/4818) |

镜像刷新 [#4817](https://github.com/nanocoai/nanoclaw/pull/4817) 和 [#4820](https://github.com/nanocoai/nanoclaw/pull/4820) 未提供具体漏洞信息，不列为已确认安全事件。现有数据也未报告崩溃、数据丢失或明确回归。

## 5. 功能请求与路线图信号

**未观察到明确的新功能请求。** 当前 PR 更像是短期维护方向，而非新增功能路线图：

- **统一安装与运行时的配置处理**：[#4819](https://github.com/nanocoai/nanoclaw/pull/4819) 是一个具体修复候选，但是否进入下一版本仍取决于审查与合并。
- **校准技能说明与实际能力边界**：[#4818](https://github.com/nanocoai/nanoclaw/pull/4818) 表明维护重点包含智能体指令的准确性，不能解读为正在新增 builder agent 或容器内源码编辑能力。
- **持续刷新运行镜像**：[#4820](https://github.com/nanocoai/nanoclaw/pull/4820) 显示镜像维护仍在进行，但镜像时间戳更新不等同于正式版本发布。

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论或用户评价**，因此无法判断用户满意度、抱怨频率或问题覆盖面。

仅从贡献者提交的 PR 描述，可以识别两类潜在使用痛点：

- **安装与凭据更新场景**：用户修改配置后，实际运行仍可能读取旧值，增加排障成本。来源：[配置修复 #4819](https://github.com/nanocoai/nanoclaw/pull/4819)。
- **通过智能体自定义项目的场景**：过时技能说明可能让智能体尝试不存在的工具或无法生效的源码修改。来源：[文档修复 #4818](https://github.com/nanocoai/nanoclaw/pull/4818)。

上述内容属于 **PR 描述反映的问题**，不是已核实的用户评论反馈。

## 7. 待处理积压

现有数据未提供长期未响应条目；4 条 PR 均于 2027-01-01 创建，**不能认定为长期积压**。建议维护者优先关注：

1. **审查配置修复及边界测试**：重点验证重复键、引号和凭据更新后的实际读取行为。[#4819](https://github.com/nanocoai/nanoclaw/pull/4819)
2. **核对技能文档中的其他过时引用**：确认是否仍有类似的工具或容器能力描述不一致。[#4818](https://github.com/nanocoai/nanoclaw/pull/4818)
3. **厘清两个镜像刷新 PR 的关系**：两者摘要显示替换相同旧摘要，需确认较晚提交是否覆盖较早提交，避免重复处理。[#4817](https://github.com/nanocoai/nanoclaw/pull/4817)、[#4820](https://github.com/nanocoai/nanoclaw/pull/4820)

**健康度结论**：项目存在持续维护信号，关注点贴近配置可靠性和智能体行为准确性；但当天没有合并交付，且缺少评论、测试和历史积压数据，尚不足以评价审查效率或长期社区健康度。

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
**日期：2027-01-02｜统计范围：所提供的过去 24 小时 GitHub 更新**

## 1. 今日速览

过去 24 小时，LobsterAI 有 **4 条 Issue 更新、1 条 PR 更新**，未发布新版本，整体呈现**低量活跃、以账号支持与生态接入为主**的状态。3 条开放 Issue 中，2 条是账号禁用申诉，另 1 条希望 MCP 市场收录下载工具 OmniGet。唯一更新的 PR 提议增加 Atomic Mail 邮件连接器，目前仍待合并，尚无已交付功能增量。唯一关闭的 Issue 是因信息填写错误而作废的重复申诉，**不代表账号问题已解决**。  
相关：[账号申诉 #3648](https://github.com/netease-youdao/LobsterAI/issues/3648) · [OmniGet 提议 #3646](https://github.com/netease-youdao/LobsterAI/issues/3646) · [Atomic Mail PR #3647](https://github.com/netease-youdao/LobsterAI/pull/3647) · [作废申诉 #3649](https://github.com/netease-youdao/LobsterAI/issues/3649)

## 2. 项目进展

### 暂无合并交付，新增一项 MCP 集成候选

- **Atomic Mail 邮件连接器仍待合并。** PR 提议在 Productivity 分类下增加可选的 Atomic Mail MCP 连接器，使 Agent 能搜索专用收件箱、确认注册邮件是否到达，并报告发件人与主题；PR 标题还包含邮件回复能力。当前未提供评审、测试或合并信息，不能视为功能已经可用。  
  [PR #3647](https://github.com/netease-youdao/LobsterAI/pull/3647)

- **申诉记录完成纠错，但支持工单尚未闭环。** #3649 因账号信息填写有误而关闭，作者另开 #3650 提交正确申诉。此次关闭属于工单整理，不是修复交付或解封确认。  
  [Issue #3649](https://github.com/netease-youdao/LobsterAI/issues/3649) · [Issue #3650](https://github.com/netease-youdao/LobsterAI/issues/3650)

**进展判断：** 当日可确认的进展主要是生态集成提案进入评审队列，以及申诉信息纠正；没有证据表明主分支新增了功能或修复。

## 3. 社区热点

现有数据中，3 条 Issue 各有 **1 条评论**，所有条目均为 **0 个 👍**；PR 评论数缺失，不能按 0 条处理。因此，当前没有明显高热度讨论，以下按议题集中度与用户影响排序。

| 议题 | 活跃情况 | 背后的诉求 |
|---|---|---|
| **账号禁用与申诉路径** | #3648 有 1 条评论；#3650 暂无评论；相关作废记录 #3649 有 1 条评论 | 用户希望恢复访问，并明确第三方工具调用、凭据使用与官方客户端使用的合规边界。相关说明属于申诉者陈述，尚无维护者结论。 |
| **OmniGet 进入 MCP 市场** | #3646 有 1 条评论、0 个 👍 | 希望减少手动配置成本，让 Agent 更方便地使用下载、文件和媒体工具。 |
| **邮件工具接入** | #3647 开放中，评论数未知 | 将邮件检查与处理纳入 Agent 工作流；示例场景是检查注册邮件是否到达，而不打开邮件中的链接。 |

链接：[账号申诉 #3648](https://github.com/netease-youdao/LobsterAI/issues/3648) · [账号申诉 #3650](https://github.com/netease-youdao/LobsterAI/issues/3650) · [作废记录 #3649](https://github.com/netease-youdao/LobsterAI/issues/3649) · [OmniGet #3646](https://github.com/netease-youdao/LobsterAI/issues/3646) · [Atomic Mail #3647](https://github.com/netease-youdao/LobsterAI/pull/3647)

## 4. Bug 与稳定性

**本批数据没有可确认的崩溃、数据丢失或版本回归报告。** 主要风险是账号层面的可用性受阻；不能据此认定为客户端 Bug，也不能判断服务整体存在故障。

| 优先级 | 问题与影响 | 当前状态 | Fix PR |
|---|---|---|---|
| **高：受影响用户无法使用服务** | 用户反馈账号已无法使用，申诉中提及第三方工具签到返回停止服务提示；使用环境包含 Windows 64 位客户端 2026.12.25。属于单个用户报告，原因待核实。 | 开放，0 条评论 | 所提供数据中未见 |
| **高：账号访问受阻，细节待确认** | 另一条账号封禁申诉包含停用第三方插件、清除凭据等整改说明；正文部分使用“例如”等模板表述，具体错误码及触发条件不宜视为已核实事实。 | 开放，1 条评论 | 所提供数据中未见 |

链接：[Issue #3650](https://github.com/netease-youdao/LobsterAI/issues/3650) · [Issue #3648](https://github.com/netease-youdao/LobsterAI/issues/3648)

**维护建议：** 优先确认申诉受理状态、补充信息要求与处理渠道；若涉及账号凭据或身份核验，应引导至私密支持渠道，避免继续在公开 Issue 中披露个人信息。

## 5. 功能请求与路线图信号

### Atomic Mail：已有实现提案，距离交付相对更近
该 PR 提议新增可选邮件 MCP 连接器，指向收件箱搜索、注册邮件检查及邮件回复等 Agent 场景。相较单纯的功能请求，它已进入代码贡献阶段，**是本批数据中更接近落地的候选项**；但缺少评审与测试信息，无法判断是否会进入下一版本。  
[PR #3647](https://github.com/netease-youdao/LobsterAI/pull/3647)

### OmniGet：降低本地工具接入门槛
项目作者请求 MCP 市场收录 OmniGet，提供本地 Streamable HTTP 接入方向。工具自述支持 Windows、macOS、Linux，可向 Agent 提供网页读取、文件与媒体工具、下载队列查询等能力。当前仅有 Issue，未见对应实现 PR，仍属需求评估阶段。  
[Issue #3646](https://github.com/netease-youdao/LobsterAI/issues/3646)

**路线图信号：** 两项贡献都围绕 MCP 工具生态，分别扩展邮件生产力与本地下载/媒体工作流。这说明外部工具作者存在接入意愿，但尚不足以认定为维护团队已承诺的路线图。

## 6. 用户反馈摘要

> 数据仅提供 Issue 摘要和评论数量，未提供评论正文。以下提炼来自议题正文，不推断评论者立场或维护者态度。

- **核心痛点是访问连续性与申诉确定性。** 账号无法使用后，用户希望知道如何恢复服务、需要提交哪些材料，以及第三方工具使用是否触发了限制。现有记录未显示解封结果。  
  [#3648](https://github.com/netease-youdao/LobsterAI/issues/3648) · [#3650](https://github.com/netease-youdao/LobsterAI/issues/3650)

- **手动配置 MCP 是明确的使用门槛。** OmniGet 提议直接指出，下载和媒体任务目前需要用户自行配置 MCP，期望通过市场收录简化接入。  
  [#3646](https://github.com/netease-youdao/LobsterAI/issues/3646)

- **Agent 的需求正在延伸到具体事务。** 检查注册邮件、查看下载队列、操作文件与媒体工具，体现的是可执行工作流，而非单纯对话需求。不过这些场景来自集成提案，不能等同于广泛用户验证。  
  [#3647](https://github.com/netease-youdao/LobsterAI/pull/3647) · [#3646](https://github.com/netease-youdao/LobsterAI/issues/3646)

本批数据没有明确的满意度评价，无法据此判断整体用户满意度趋势。

## 7. 待处理积压

**无法识别长期积压：** 所提供条目均在 2027-01-01 创建，且没有维护者回复内容或历史等待时长。以下仅列为近期待跟进事项，不标记为“长期未响应”。

| 建议优先级 | 待跟进事项 | 建议动作 |
|---|---|---|
| **高** | [账号申诉 #3650](https://github.com/netease-youdao/LobsterAI/issues/3650) | 确认受理并关联已作废的 #3649，避免重复流转；通过私密渠道核验账号信息。 |
| **高** | [账号申诉 #3648](https://github.com/netease-youdao/LobsterAI/issues/3648) | 核实实际报错与使用情况，明确整改后是否需要额外审核及下一步流程。 |
| **中** | [Atomic Mail PR #3647](https://github.com/netease-youdao/LobsterAI/pull/3647) | 评审连接器配置、认证与权限范围，并验证搜索、回复等能力及用户确认边界。 |
| **中** | [OmniGet 请求 #3646](https://github.com/netease-youdao/LobsterAI/issues/3646) | 明确市场收录标准，评估本地连接配置、跨平台可用性与工具权限说明。 |

---

**健康度结论：** 项目仍有外部生态贡献流入，但当日没有合并或发布形成交付闭环。短期最值得关注的是账号申诉能否得到明确响应，以及 MCP 集成提案能否进入可验证的评审、测试与合并流程；仅凭这一天的数据，尚不能判断长期维护效率或稳定性趋势。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2027-01-02

> 统计范围：所提供的过去 24 小时 GitHub 更新数据。以下判断仅基于该数据，不代表仓库全部历史状态。  
> 项目仓库：[moltis-org/moltis](https://github.com/moltis-org/moltis)

## 1. 今日速览

过去 24 小时，Moltis 有 **1 条 Issue 更新、0 条 PR 更新、0 个新版本发布**，窗口内可见活跃度较低。唯一新增信号是社区提出的 **ChronoVM KVM microVM 沙箱后端**方案，关注 AI 智能体命令与代码执行的硬件隔离能力。目前该提案仍为开放状态，评论和点赞均为 0，尚未形成可见讨论，也未出现配套 PR。当前数据体现的是功能探索，而非实现交付；不足以据此判断项目整体维护健康度发生变化。  
来源：[项目仓库](https://github.com/moltis-org/moltis) · [Issue #1435](https://github.com/moltis-org/moltis/issues/1435)

## 2. 项目进展

- **本统计窗口内无 PR 更新，也无可报告的合并或关闭成果。** 因此，无法确认今日有功能落地、缺陷修复或工程改进交付。
- **沙箱方向新增一项社区提案。** #1435 提议提供纯 Rust 的 `ChronoVMSandboxBackend`，将 Moltis 智能体命令与代码执行放入硬件隔离的 KVM microVM 中。这是候选集成方向，**不等于 Moltis 已具备该能力或维护者已接受该方案**。  
  来源：[Issue #1435](https://github.com/moltis-org/moltis/issues/1435)

**进展评估：** 今日可见推进主要在需求输入层面，尚无可确认的代码交付。

## 3. 社区热点

### #1435：为智能体执行引入 ChronoVM microVM 沙箱

| 指标 | 当前数据 |
|---|---|
| 状态 | OPEN |
| 作者 | apenugon |
| 创建 / 更新日期 | 2027-01-01 / 2027-01-01 |
| 评论数 | 0 |
| 👍 数 | 0 |

这是本窗口内唯一有更新的议题，但**尚不能称为高热度讨论**。提案涉及纯 Rust、`rustls-tls`，以及在裸金属 AMD EPYC Zen 5 环境上运行 Linux 6.12 KVM microVM，反映出对智能体执行隔离、后端集成和特定部署环境支持的需求。

所提供摘要包含截断的性能描述，不能据此确认完整指标或实际表现。  
来源：[Issue #1435](https://github.com/moltis-org/moltis/issues/1435)

## 4. Bug 与稳定性

- **所提供数据中没有新增 Bug、崩溃或回归报告，也没有对应的修复 PR。** 唯一 Issue 属于沙箱功能提案，并非已报告的稳定性缺陷。
- **隔离能力需求不等于现有安全缺陷。** #1435 表达了引入硬件隔离执行环境的意愿，但未提供现有沙箱失效、逃逸或生产事故的证据，不宜将其归类为安全漏洞。  
  来源：[Issue #1435](https://github.com/moltis-org/moltis/issues/1435)

以上仅说明本窗口内未见相关报告，不能推导为项目不存在稳定性问题。

## 5. 功能请求与路线图信号

### 候选方向：ChronoVM `SandboxBackend` 集成

- **请求内容：** 新增纯 Rust 的 `ChronoVMSandboxBackend`，用于在 KVM microVM 内执行智能体命令与代码。
- **潜在价值：** 为希望在自有裸金属基础设施上运行智能体任务的用户提供一种硬件隔离后端选择。
- **当前成熟度：** 处于提案阶段。作者给出了外部实现路径，但现有数据中没有 Moltis 集成 PR、测试结果或维护者采纳意见。
- **下一版本判断：** **暂无足够证据认为会进入下一版本。** 更明确的信号应包括维护者确认、集成 PR，以及兼容性和验证结果。
- **建议评审重点：** `SandboxBackend` 接口适配、KVM 与硬件依赖、部署复杂度，以及隔离和性能主张的可复现性。

来源：[Issue #1435](https://github.com/moltis-org/moltis/issues/1435) · [提案所指实现目录](https://github.com/apenugon/chronovm/tree/main/packages/moltis-sandbox-chronovm)

## 6. 用户反馈摘要

**本次数据未提供 Issue 评论，且 #1435 评论数为 0，因此无法提炼真实使用体验或满意度反馈。**

从提案正文可以识别出的只是需求信号：希望将 Moltis 的命令与代码执行置于硬件隔离环境，并支持所描述的裸金属部署场景。尚无证据说明该方案解决了哪些已发生的故障，也没有维护者或其他用户的验证意见。  
来源：[Issue #1435](https://github.com/moltis-org/moltis/issues/1435)

## 7. 待处理积压

- **无法识别长期未响应的积压项。** 当前仅提供 1 条于 2027-01-01 创建的 Issue，没有历史 Issue/PR 清单；不能将这一新提案归类为长期积压。
- **近期可关注项：#1435 的首次评审。** 建议维护者确认是否接受该类沙箱后端、应以核心组件还是外部集成方式推进，并说明所需的验证材料。当前未见评论，但不足以认定存在响应延迟。  
  来源：[Issue #1435](https://github.com/moltis-org/moltis/issues/1435)

---

**健康度结论：** 今日呈现“**低更新量、无可见交付、新增隔离执行提案**”的状态。没有新增缺陷报告，也没有足够的讨论或交付数据支持更强的健康度判断；后续最值得跟踪的是 #1435 是否获得维护者反馈并转化为可验证的集成 PR。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报｜2027-01-02

> **数据口径**：基于所提供的过去 24 小时 GitHub 更新数据，条目时间均为 2027-01-01。项目名称按要求使用 CoPaw，但源数据中的 Issue、PR 均指向 `agentscope-ai/QwenPaw`，下文保留对应链接。数据未提供评论正文、PR 合并标记及 CI 结果，相关判断仅依据标题、摘要与状态。

## 1. 今日速览

过去 24 小时共更新 **4 条 Issue、6 条 PR**，其中 **5 条 PR 待合并、1 条已关闭**，无新版本发布。活动集中于定时任务正确性、Console 交互稳定性、历史检索和工具输出治理，呈现明显的稳定性修复导向。社区已针对定时任务重复次数丢失、问卷输入失焦提交修复方案，说明问题响应较快，但尚无证据表明这些修复已合入。整体看，**贡献侧较活跃，维护侧的审查、合并与发布成效仍待观察**；优先关注可能导致任务无限重复的 [#9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) 和跨会话记忆检索异常的 [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602)。

## 2. 项目进展

### 已关闭：定时任务参数校验方案，不能视为修复落地

- **[#9605](https://github.com/agentscope-ai/QwenPaw/pull/9605)**：尝试拒绝会被 `cron update` 静默丢弃的重复次数、截止时间等参数组合，避免有限任务意外变为无限重复。
- **进展判断**：源数据仅标记为 `CLOSED`，没有合并信息，不能计为已合入；关闭原因也未提供。同方向的 **[#9607](https://github.com/agentscope-ai/QwenPaw/pull/9607)** 仍开放，拟校验合并后的调度配置、保留合法的局部更新，并清理模式切换后的残留字段。

**总体推进程度**：今日可确认的进展主要是修复方案进入评审队列，而非功能已交付。除上述调度修复外，前端组件引用稳定化方案 **[#9606](https://github.com/agentscope-ai/QwenPaw/pull/9606)** 也已提交；本批数据中没有可确认的已合并成果。

## 3. 社区热点

Issue 评论总计 **6 条**，全部点赞数为 **0**；PR 评论数缺失，无法纳入讨论热度排名。

| 热点 | 互动情况 | 背后诉求 |
|---|---:|---|
| [#9604：`question_modal` 输入随机失焦](https://github.com/agentscope-ai/QwenPaw/issues/9604) | 2 条评论，并列最高 | 长文本问卷需要连续、稳定的输入体验；内容未丢失并不意味着交互可用。 |
| [#9600：调度更新丢失重复次数限制](https://github.com/agentscope-ai/QwenPaw/issues/9600) | 2 条评论，并列最高 | CLI 返回成功应代表配置按预期生效，尤其不能静默扩大自动化任务的执行范围。 |
| [#9602：无法跨会话检索历史](https://github.com/agentscope-ai/QwenPaw/issues/9602) | 1 条评论 | 个人助手的长期记忆能力应与“跨所有会话”的文档承诺一致。 |
| [#9598：发送消息或流式输出时页面随机刷新](https://github.com/agentscope-ai/QwenPaw/issues/9598) | 1 条评论 | 干净安装环境也需要可预测的会话体验，而非依赖用户反复重试。 |

**解读**：讨论量尚小，不能认定为大规模故障；但问题横跨任务执行、记忆与交互三条核心使用链路，值得优先处理。

## 4. Bug 与稳定性

以下严重程度为基于已知影响的相对评估，并非项目官方定级。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高** | [#9600](https://github.com/agentscope-ai/QwenPaw/issues/9600)：`cron update` 接受 `--repeat-count` 后却未形成结束条件，有限任务可能变成无限重复，带来持续执行及资源消耗风险。 | **已有开放 fix PR [#9607](https://github.com/agentscope-ai/QwenPaw/pull/9607)**；另一个方案 [#9605](https://github.com/agentscope-ai/QwenPaw/pull/9605) 已关闭。 |
| **较高** | [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602)：报告称 2.3.x 拆分为每会话数据库后，`recall_history` 只挂载当前会话库，无法检索其他会话。涉及长期记忆能力与文档一致性。 | 本批数据中**未见对应 fix PR**。 |
| **中** | [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598)：发送消息或流式输出期间 Console 随机刷新，复现不稳定。虽标为 enhancement，描述实际属于稳定性问题。 | 本批数据中**未见明确对应 fix PR**，不能认定与失焦问题同源。 |
| **中** | [#9604](https://github.com/agentscope-ai/QwenPaw/issues/9604)：问卷文本框持续输入时随机失焦；内容通过 `localStorage` 保留，但需反复点击恢复输入。 | **已有开放 fix PR [#9606](https://github.com/agentscope-ai/QwenPaw/pull/9606)**，拟稳定自定义工具渲染组件引用。 |

另外，两项主动加固值得关注：

- **Shell 输出可靠性**：[#9603](https://github.com/agentscope-ai/QwenPaw/pull/9603) 针对输出边界、顺序及退出码提出改进，尤其关注现有截断方式丢失日志尾部、影响错误定位的问题。
- **JSON Pointer 规范一致性**：[#9601](https://github.com/agentscope-ai/QwenPaw/pull/9601) 拟拒绝负数、前导加号、前导零等非 RFC 6901 数组索引形式，减少文件修改时的非预期行为。

## 5. 功能请求与路线图信号

本批数据**没有明确的大型新增功能请求**，主要信号是提升现有能力的可靠性与效率。

- **近期修复候选：调度安全与前端交互。** [#9607](https://github.com/agentscope-ai/QwenPaw/pull/9607)、[#9606](https://github.com/agentscope-ai/QwenPaw/pull/9606) 已有具体方案，具备进入后续版本的条件，但合并与发布时间尚不明确。
- **工具上下文轻量化。** [#9597](https://github.com/agentscope-ai/QwenPaw/pull/9597) 拟将 `run_tool_batch` 的完整语法和示例改为按需加载，保留精简定义，减少未使用批处理时的提示上下文负担；实际收益尚无数据。
- **增强智能体工具反馈。** [#9603](https://github.com/agentscope-ai/QwenPaw/pull/9603) 关注命令输出完整性及可解释性，有助于模型获取错误线索并判断命令结果。
- **长期记忆语义待澄清。** [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) 暴露了存储架构变化与跨会话检索预期之间的差距，但目前尚不能判断会通过实现修复还是文档调整解决。

## 6. 用户反馈摘要

> 未提供评论正文，以下从 Issue 描述提炼，不代表评论区共识。

- **自动化用户需要“可控结束”。** [#9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) 的核心不满不是命令报错，而是命令成功后执行语义发生静默变化。
- **重度使用者依赖跨会话记忆。** [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) 的报告环境约有 **618 个会话库**，体现了长期积累场景下对历史信息复用的需求。
- **长文本交互被反复打断。** [#9604](https://github.com/agentscope-ai/QwenPaw/issues/9604) 中，内容持久化降低了数据丢失影响，但频繁失焦仍显著损害填写体验。
- **基础部署也需要稳定。** [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598) 报告在干净环境和当前主分支测试时遇到随机刷新；缺乏稳定复现路径增加了排查难度。

数据中未出现明确的满意度评价，不能据此推断整体用户满意度。

## 7. 待处理积压

**无法确认长期未响应积压**：本批条目均为 2027-01-01 创建，且未提供维护者回应时间、历史标签或审查记录。当前应建立以下重点跟踪清单，而非将其认定为长期搁置：

1. **优先审查调度修复**：[Issue #9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) / [PR #9607](https://github.com/agentscope-ai/QwenPaw/pull/9607)，重点验证次数、截止时间、结束类型及局部更新的组合行为。
2. **补齐跨会话检索处置方案**：[Issue #9602](https://github.com/agentscope-ai/QwenPaw/issues/9602)，明确预期语义、影响范围及多会话数据库下的测试覆盖。
3. **分别验证两类前端异常**：[失焦修复 PR #9606](https://github.com/agentscope-ai/QwenPaw/pull/9606) 与 [随机刷新 Issue #9598](https://github.com/agentscope-ai/QwenPaw/issues/9598)，避免在缺少证据时合并归因。
4. **跟踪工具层改进的审查与验证**：[#9603](https://github.com/agentscope-ai/QwenPaw/pull/9603)、[#9601](https://github.com/agentscope-ai/QwenPaw/pull/9601)、[#9597](https://github.com/agentscope-ai/QwenPaw/pull/9597)，分别关注输出边界、标准兼容性与按需帮助可发现性。

**健康度结论**：项目表现出较好的社区问题发现与补丁供给能力；当前主要不确定性是修复能否及时完成验证、合并并发布，尤其是涉及自动化执行边界和长期记忆的核心问题。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2027-01-02**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> 数据口径：过去 24 小时共更新 4 条 Issue、26 条 PR；以下分析基于全部 4 条 Issue 和已展示的 20 条 PR。PR 评论数字段为 `undefined`，不能据此进行讨论热度排名；`CLOSED` 也不直接等同于已合并。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **4 条 Issue、26 条 PR 更新**，其中 22 条 PR 仍待合并、4 条已合并或关闭，开发活动较活跃，但没有历史基线可用于判断活跃度是否上升。工作主要集中在渠道集成、Web 控制台、插件运行时与工程质量，整体以修复和打磨为主，同时出现搜索服务和远程隔离执行的新扩展方向。今日**没有新版本发布**，但发布说明维护表明项目正在准备 v0.9.2，不能将其视为已发布或新增 PR 已确定纳入。健康度方面，自动依赖审计持续发挥作用，但安全告警尚未关闭，多项影响实际使用的修复也仍待审查。  
关联：[PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls) · [v0.9.2 发布说明维护 #13948](https://github.com/zeroclaw-labs/zeroclaw/pull/13948) · [依赖审计告警 #13934](https://github.com/zeroclaw-labs/zeroclaw/issues/13934)

## 2. 项目进展

### 今日已合并／关闭的重要 PR

| PR | 状态判断 | 推进内容与实际意义 |
|---|---|---|
| [#13939：保留被 typing 中断影响的 WASM 渠道实例](https://github.com/zeroclaw-labs/zeroclaw/pull/13939) | **已合并**，由 #13948 摘要交叉确认 | 避免 typing 刷新被中断后丢失已初始化的 WASM store、导致下一次调用重新配置插件，改善插件实例生命周期稳定性。 |
| [#13954：修正 macOS codesign 参数](https://github.com/zeroclaw-labs/zeroclaw/pull/13954) | 已关闭，未提供合并标志 | 为签名 requirement 添加 `=` 前缀，避免 `codesign -R` 将策略文本当作文件路径；同时强化测试。是否已进入主干仍需核实。 |
| [#13948：补充 v0.9.2 发布说明](https://github.com/zeroclaw-labs/zeroclaw/pull/13948) | 已关闭，未提供合并标志 | 补录版本号更新之后合并的三项变更，表明发布准备仍在推进；不代表 v0.9.2 已发布。 |
| [#13936：修正远程重载提示](https://github.com/zeroclaw-labs/zeroclaw/pull/13936) | 已关闭，未提供合并标志 | 将不存在的 `zeroclaw reload` 提示改为实际可用的服务重启命令，减少远程运维误导。 |

**进展判断：**今日可确认的落地成果主要是插件稳定性修复；其余关闭项涉及发布和运维质量。整体属于增量完善，而非重大功能交付，不能把 26 条 PR 更新都计作已交付成果。

## 3. 社区热点

**无法可靠评选“评论最多”或“讨论最热”条目：**4 条 Issue 均为 0 评论、0 👍；已展示 PR 的评论数缺失，👍 均为 0。以下按影响范围与需求代表性列出关注点，而非互动量排名。

- **跨渠道会话统一管理。**用户反馈 Web 会话选择器隐藏 Telegram、Slack 等渠道会话，反映个人助手用户希望在统一控制台查看和管理多渠道上下文。该需求带有 `risk:high` 标签，但标签本身不等于安全漏洞。  
  [Issue #13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946)

- **无需本地 Docker 的隔离编码执行。**提议通过可选 Cargo feature，引入 ChronoVM 远程 KVM microVM 后端，诉求是兼顾硬件隔离和本地部署便利性，目前仍是功能提案。  
  [Issue #13942](https://github.com/zeroclaw-labs/zeroclaw/issues/13942)

- **渠道回复从整段等待转向流式反馈。**已有 PR 提议将共享 `StreamMode` 默认值改为 `Partial`，改善用户等待体验；由于改变默认行为，也需要重点评估兼容性和配置说明。  
  [PR #13944](https://github.com/zeroclaw-labs/zeroclaw/pull/13944)

- **第三方服务接入意愿持续出现。**Olostep 提交可选搜索 provider，Automatio 则希望贡献远程 MCP 服务文档示例并咨询企业 CLA。两者体现生态参与，但不应解读为已获维护者接受。  
  [PR #13941](https://github.com/zeroclaw-labs/zeroclaw/pull/13941) · [Issue #13927](https://github.com/zeroclaw-labs/zeroclaw/issues/13927)

## 4. Bug 与稳定性

以下按**建议排查优先级**排列；由于仅有摘要，不能替代正式严重性评估。

| 优先级 | 问题与潜在影响 | 修复状态 |
|---|---|---|
| **高：安全核查** | 自动审计报告 `RUSTSEC-2026-0752`。摘要显示 resolved dependency graph 检查通过，但完整 `Cargo.lock` 审计存在告警；尚不能判断运行时可达性及实际暴露面。 | Issue 未关闭；所给条目中未见明确对应修复。[#13934](https://github.com/zeroclaw-labs/zeroclaw/issues/13934) |
| **高：渠道消息处理** | Gmail push 原先使用没有 listener 的独立渠道实例；拟改为路由至实际启用邮箱的监听器。涉及网关、监听器和邮箱选择，需重点回归验证。 | fix PR 开放，带 `needs-author-action`、`risk:manual` 标签。[#13938](https://github.com/zeroclaw-labs/zeroclaw/pull/13938) |
| **中高：代理连接兼容性** | WebSocket 的 SOCKS5 用户名、密码未先做百分号解码，可能使含特殊字符的凭据认证失败。不能仅凭安全标签认定存在凭据泄露。 | fix PR 开放。[#13943](https://github.com/zeroclaw-labs/zeroclaw/pull/13943) |
| **中：外部 API 兼容性** | ClawdTalk 未按 Telnyx 顶层 `data` 包装解析拨号响应；Gitea/Forgejo 同时返回两个时间字段时存在 release 解析问题。 | 两项 fix PR 均开放。[#13955](https://github.com/zeroclaw-labs/zeroclaw/pull/13955) · [#13947](https://github.com/zeroclaw-labs/zeroclaw/pull/13947) |
| **中：插件运行与恢复** | WASM typing 中断可能丢失热实例；插件拒绝移除时，恢复收尾失败可能被静默忽略。 | 前者已合并，后者 fix PR 开放。[#13939](https://github.com/zeroclaw-labs/zeroclaw/pull/13939) · [#13945](https://github.com/zeroclaw-labs/zeroclaw/pull/13945) |
| **中：记忆数据切分** | Markdown 代码围栏内以 `#` 开头的注释被误认为标题，可能破坏资料切分边界，影响后续检索质量。 | fix PR 开放。[#13950](https://github.com/zeroclaw-labs/zeroclaw/pull/13950) |
| **中：费用统计完整性** | OpenRouter 返回的 `usage.cost` 未被充分纳入费用载体，可能使原先未定价的调用成本统计不完整。 | fix PR 开放，待维护者审查。[#13937](https://github.com/zeroclaw-labs/zeroclaw/pull/13937) |
| **中低：控制台与显示质量** | 渠道会话不可见、ComboBox 选择后重开、缺少翻译字符串，以及链接标题大小写丢失。 | 会话问题未见对应 fix；其余已有开放 PR。[Issue #13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946) · [#13949](https://github.com/zeroclaw-labs/zeroclaw/pull/13949) · [#13951](https://github.com/zeroclaw-labs/zeroclaw/pull/13951) · [#13953](https://github.com/zeroclaw-labs/zeroclaw/pull/13953) |

当前摘要未明确报告进程崩溃或数据丢失，不宜把解析、状态管理或 UI 问题扩大描述为崩溃事件。

## 5. 功能请求与路线图信号

| 方向 | 当前证据 | 下一版本判断 |
|---|---|---|
| **默认部分流式回复** | 已有实现 PR，涉及共享流模式默认值。 | 具备近期交付基础，但默认行为变化需审查，尚未确认纳入版本。[#13944](https://github.com/zeroclaw-labs/zeroclaw/pull/13944) |
| **Olostep 搜索 provider** | 已有较大规模的可选 provider PR。 | 比单纯提案更接近交付，但配置、安全和文档仍需审查。[#13941](https://github.com/zeroclaw-labs/zeroclaw/pull/13941) |
| **跨渠道会话选择** | 用户提供了版本、平台和源码定位，暂无对应 PR。 | 需求具体，适合进一步分诊；无证据承诺下一版本。[#13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946) |
| **远程 microVM 编码执行** | 仅有可选后端提案，未见实现 PR。 | 更偏中期架构探索，不能视为已排期。[#13942](https://github.com/zeroclaw-labs/zeroclaw/issues/13942) |
| **Automatio MCP 文档示例** | 企业希望贡献纯文档内容，正在确认 CLA 流程。 | 技术改动范围小，但需先完成贡献流程确认。[#13927](https://github.com/zeroclaw-labs/zeroclaw/issues/13927) |

## 6. 用户反馈摘要

**数据限制：没有可供提炼的 Issue 评论。**以下仅来自 Issue 正文，不代表社区共识，也没有足够证据评估整体满意度。

- **多渠道管理存在可发现性障碍。**一位使用 macOS Apple Silicon、Homebrew 安装的 0.9.1 用户反映，完成 dashboard 配对后，渠道会话仍未出现在会话选择器中。痛点是控制台会话呈现不完整，而非已有证据证明消息本身丢失。  
  [Issue #13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946)

- **编码执行用户希望减少本地基础设施依赖。**ChronoVM 提案明确强调“不需要本地 Docker daemon”，同时要求可选接入和硬件隔离，体现远程执行与隔离能力的需求。  
  [Issue #13942](https://github.com/zeroclaw-labs/zeroclaw/issues/13942)

- **企业贡献者需要清晰的合规入口。**Automatio 已表达具体文档贡献意向，当前阻塞点是代表公司贡献时的 CLA 流程，而不是代码实现。  
  [Issue #13927](https://github.com/zeroclaw-labs/zeroclaw/issues/13927)

## 7. 待处理积压与维护者提醒

**无法识别长期未响应积压：**所给条目均创建于 1 月 1—2 日，缺少更早记录、审查轨迹和首次响应时间，不能称为“长期无人处理”。当前更适合关注以下待办：

1. **优先闭环依赖告警。**明确受影响依赖路径、构建条件及升级方案，避免只依据标签判断风险。  
   [Issue #13934](https://github.com/zeroclaw-labs/zeroclaw/issues/13934)

2. **推进带明确审查阻塞标记的 PR。**Gmail push 修复需要作者继续处理；OpenRouter 费用解析需要维护者审查。  
   [PR #13938](https://github.com/zeroclaw-labs/zeroclaw/pull/13938) · [PR #13937](https://github.com/zeroclaw-labs/zeroclaw/pull/13937)

3. **尽早分诊具体用户反馈和贡献流程问题。**会话选择器问题已有环境和源码线索；企业 CLA 咨询若及时响应，有利于促成外部贡献。  
   [Issue #13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946) · [Issue #13927](https://github.com/zeroclaw-labs/zeroclaw/issues/13927)

4. **兼顾审查吞吐与回归覆盖。**本窗口仍有 22 条开放 PR；仪表盘测试去重、翻译键检查和本地化无关测试等工作，有助于降低后续维护成本。仅凭一天的数据，尚不能判断是否形成审查瓶颈。  
   [PR #13952](https://github.com/zeroclaw-labs/zeroclaw/pull/13952) · [PR #13951](https://github.com/zeroclaw-labs/zeroclaw/pull/13951) · [PR #13933](https://github.com/zeroclaw-labs/zeroclaw/pull/13933)

**综合评价：**ZeroClaw 当前呈现出积极的修复与发布准备节奏，主要健康信号是问题覆盖面广、自动审计有效、外部贡献方向多样；短期重点则是安全告警闭环、渠道修复验证，以及将开放 PR 转化为可确认的稳定版本交付。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*