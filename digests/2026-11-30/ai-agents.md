# OpenClaw 生态日报 2026-11-30

> Issues: 38 | PRs: 84 | 覆盖项目: 13 个 | 生成时间: 2026-11-30 03:10 UTC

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
**日期：2026-11-30｜统计窗口：过去 24 小时**  
项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)

> **数据口径**：本报基于所提供的 GitHub 快照。PR 的 `CLOSED` 状态不能区分“已合并”和“关闭未合并”；Release 正文存在截断；未提供评论正文，PR 评论数为 `undefined`。因此，以下严格区分“修复提案”“已关闭”和“已发布”，不推断未经确认的合并、上线或用户评价。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **38 条 Issue 更新、84 条 PR 更新和 2 个版本发布**，开发与问题分诊活跃度高；其中 29 条 Issue 仍开放/活跃，46 条 PR 待合并，表明处理队列仍有较大压力。今日工作主要围绕 **消息投递、调度任务生命周期、认证路由和桌面端更新可靠性**，产品重点偏向稳定性加固。值得警惕的是，快照中仍有 P0 级接入/升级问题，以及 P1 级会话失效、内存增长和 macOS 性能问题。部分关键缺陷已出现对应 PR，但仅凭关闭状态尚不能确认修复已进入发布版本。  
来源：[Issues](https://github.com/openclaw/openclaw/issues) · [PRs](https://github.com/openclaw/openclaw/pulls) · [Releases](https://github.com/openclaw/openclaw/releases)

## 2. 版本发布

### [v2026.11.12](https://github.com/openclaw/openclaw/releases/tag/v2026.11.12)

- **发布规模**：122 次提交、89 个 PR、38 位贡献者，显示出较广的贡献者参与。
- **更新内容**：提供的正文仅包含发布说明入口，无法可靠列出具体功能、修复或破坏性变更。
- **升级验证重点**：已有用户在该版本报告调度任务后会话持续抛出 `AsyncWorkScopeClosedError`，以及 DeepSeek Responses 工具续接返回 HTTP 400。它们是升级后的风险线索，**尚不能仅凭快照确认均为该版本引入的回归**。  
  关联：[会话失效 #208686](https://github.com/openclaw/openclaw/issues/208686) · [DeepSeek 续接 #208689](https://github.com/openclaw/openclaw/issues/208689)

### [v2026.12.1-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.2)

已知亮点包括：

- **邮件触发器收紧身份校验**：经过认证的发件邮箱必须与允许列表地址匹配，强化触发来源约束。
- **超大工具结果恢复**：恢复聊天记录中因截断而丢失的工具结果尾部信息，改善长输出的可追溯性。

**兼容与迁移注意事项**：

- 邮件工作流升级前应核对“认证发件邮箱”和允许列表；此前依赖二者不一致的流程可能不再触发。
- 这是 Beta 版本，建议先验证邮件自动化、长工具输出和关键渠道会话，再扩大部署范围。
- 未提供完整变更清单，不能确认除此之外是否存在破坏性变更。
- 工具结果尾部恢复**不等于**所有截断场景都已解决：自动化 `scratch_get` 仍有独立的读取上限报告。  
  关联：[scratch 读取限制 #208730](https://github.com/openclaw/openclaw/issues/208730)

## 3. 项目进展

统计窗口内有 **38 条 PR 已合并或关闭**，但无法拆分实际合并数量。以下是展示列表中较重要的已关闭 PR；其修复目标明确，是否进入主分支和发行版仍需核验。

| PR | 推进内容 | 对项目的意义 |
|---|---|---|
| [#208736](https://github.com/openclaw/openclaw/pull/208736) | 修复渠道账户计划重连后，后续会话受已关闭异步工作域影响的问题 | 直接关系长期运行会话可用性，与 [#208686](https://github.com/openclaw/openclaw/issues/208686) 描述高度相关 |
| [#208693](https://github.com/openclaw/openclaw/pull/208693) | 修复 ACP 桥接重连后，渠道已收到回复但编辑器仍等待完成的问题 | 改善编辑器与消息渠道之间的完成状态一致性 |
| [#208696](https://github.com/openclaw/openclaw/pull/208696) | 修复修改执行间隔后发生崩溃，重启时遗漏自动化执行时隙的问题 | 强化自动化任务的恢复语义 |
| [#208701](https://github.com/openclaw/openclaw/pull/208701) | 避免 OpenShell 镜像回写覆盖主机侧并发保存 | 降低沙箱与本地工作区协作时的数据丢失风险 |
| [#208706](https://github.com/openclaw/openclaw/pull/208706) | 保留提示词历史回看期间尚未发送的聊天草稿 | 改善 Control UI 的编辑可靠性 |
| [#208698](https://github.com/openclaw/openclaw/pull/208698) | 恢复完整仓库死代码检查 | 改善工程质量检查，减少主分支检查噪声 |

**进展判断**：本轮推进集中于“任务能否持续运行、回复能否完整交付、状态能否正确恢复”，属于重要的可靠性建设，而非大规模功能扩张。由于缺少合并标记和完整 PR 列表，不宜用关闭数量衡量实际交付完成度。

## 4. 社区热点

可见 Issue 的评论数最高为 6，所有展示条目的 👍 均为 0；因此只能识别**相对讨论热点**，不能据此推断广泛社区共识。PR 评论数据缺失，不做热度排名。

| 热点 | 可见讨论量 | 背后诉求 |
|---|---:|---|
| [Groq 首次接入即失败 #208464](https://github.com/openclaw/openclaw/issues/208464) | 6 条评论 | 新用户希望完成连接后即可使用模型；接入失败直接破坏首次体验，且被标注 P0 |
| [CUA 工具在提供商错误后消失 #208665](https://github.com/openclaw/openclaw/issues/208665) | 4 条评论 | 希望桌面操作工具具备故障恢复能力，并返回准确错误，而非退化为“工具不存在” |
| [WebChat 子代理结果投递到 Telegram #208339](https://github.com/openclaw/openclaw/issues/208339) | 4 条评论，已关闭 | 用户关注跨渠道输出边界、信息可见性和聊天记录完整性；关闭原因未提供 |
| [浏览器面板不显示 CLI 标签页 #208635](https://github.com/openclaw/openclaw/issues/208635) | 3 条评论 | 智能体需要知道页面是否真正呈现给用户，而不只是命令已成功分发 |

浏览器问题已形成两个互补提案：[显式标签页交接 #208697](https://github.com/openclaw/openclaw/pull/208697) 与 [呈现反馈 #208747](https://github.com/openclaw/openclaw/pull/208747)。这反映出产品正从“工具执行成功”走向“用户实际看到结果”的闭环设计。

## 5. Bug 与稳定性

以下按 GitHub 优先级标签和潜在影响排序。**“未见 fix PR”仅指提供的数据中未见，并不等于仓库中不存在。** 部分 P0/P1 Issue 的正文同时标注“非 Beta blocker”，应避免将优先级标签直接视为已确认发布阻断。

| 严重程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P0** | [macOS 更新后 Gateway 无法启动 #208707](https://github.com/openclaw/openclaw/issues/208707)：出现凭据恢复提示，同时 CLI 拒绝已退役的 `hooks.allowPromptInjection` 配置 | 未见 fix PR；已有明确修复形态/可排队标签 |
| **P0** | [Groq 立即失败 #208464](https://github.com/openclaw/openclaw/issues/208464)：首次连接后使用 GPTOSS-120B 持续失败 | 未见 fix PR；仍需补充信息和维护者审核 |
| **P1** | [调度任务后会话持续失效 #208686](https://github.com/openclaw/openclaw/issues/208686)：每个后续入站请求快速失败且无回复 | 有高度相关的已关闭 PR [#208736](https://github.com/openclaw/openclaw/pull/208736)，需核验合并及发布状态 |
| **P1** | [配置热重载导致堆内存累积 #208718](https://github.com/openclaw/openclaw/issues/208718)：每次渠道重启约保留 5 MiB，重复操作最终可能 OOM | 未见 fix PR |
| **P1** | [macOS 菜单栏动画占用主线程 #208715](https://github.com/openclaw/openclaw/issues/208715)：报告 CPU 达 58%–388%，并影响凭据处理 | 未见 fix PR |
| **P2** | [DeepSeek Responses 丢失 reasoning_text #208689](https://github.com/openclaw/openclaw/issues/208689)：工具调用后的无状态续接返回 HTTP 400 | 未见 fix PR；待产品决策 |
| **P2** | [thinking 拒绝后的记录修复反复失败 #208676](https://github.com/openclaw/openclaw/issues/208676)：每轮重复发生拒绝和重试 | 未见 fix PR |
| **P2** | [Cron 未应用 claude-cli 运行时 #208650](https://github.com/openclaw/openclaw/issues/208650)：转向 API-key 认证，可能因余额不足失败 | 未见 fix PR |
| **P2** | [Windows 本地准备耗时过长 #208720](https://github.com/openclaw/openclaw/issues/208720)：一次观测约 154 秒才达到 `stream-ready` | 未见 fix PR |
| **P2** | [CUA 工具故障后无法恢复 #208665](https://github.com/openclaw/openclaw/issues/208665)、[Windows 提权驱动无法启动应用 #208664](https://github.com/openclaw/openclaw/issues/208664) | 两项均未见 fix PR |
| **尚未分级** | [macOS 更新中断后长时间阻塞 #208752](https://github.com/openclaw/openclaw/issues/208752)：所有步骤显示 skipped，报告阻塞超过 75 分钟 | 新进入分诊，未见 fix PR |

另外两类问题值得独立跟踪：

- **消息记录与路由完整性**：[Telegram 单次投递写入双份记录 #208118](https://github.com/openclaw/openclaw/issues/208118) 仍开放；[群话题输出混入 main 会话 #208750](https://github.com/openclaw/openclaw/issues/208750) 尚需复现。前者是记录重复，不能误写为用户实际收到两次消息。
- **安全相关已关闭报告**：[子代理跨渠道投递 #208339](https://github.com/openclaw/openclaw/issues/208339) 和 [大型仓库清理错误暴露文件清单 #208632](https://github.com/openclaw/openclaw/issues/208632) 均有安全影响标签，但关闭原因和修复发布情况未知，不能视为风险已经解除。

## 6. 功能请求与路线图信号

| 方向 | 需求及关联 PR | 纳入后续版本的信号 |
|---|---|---|
| **浏览器交接与呈现确认** | [需求 #208635](https://github.com/openclaw/openclaw/issues/208635)；[交接原型 #208697](https://github.com/openclaw/openclaw/pull/208697)、[呈现反馈 #208747](https://github.com/openclaw/openclaw/pull/208747) | 已有实现提案，信号较强；但仍有补充验证、会话状态风险及较大改动范围 |
| **MCP 预注册公共客户端** | [PR #208523](https://github.com/openclaw/openclaw/pull/208523) 支持共享及按请求者模式 | 已进入实现与审查阶段，但要求安全审核，落地时间不确定 |
| **跨端身份与安全通知** | [PR #208525](https://github.com/openclaw/openclaw/pull/208525) 将 OpenClaw ID Inbox 事件推送至 Web Push 和聊天应用 | 功能范围明确；兼容性、消息投递风险和作者待处理项可能影响进度 |
| **工具发现精细控制** | [Codex 工具保持直接可用 #208656](https://github.com/openclaw/openclaw/issues/208656)、[MCP 描述上限可配置 #208657](https://github.com/openclaw/openclaw/issues/208657) | 需求集中指向大型工具集可用性；未见实现 PR，近期交付依据不足 |
| **补齐 DeepSeek Fetch 能力** | [#208705](https://github.com/openclaw/openclaw/issues/208705) 请求声明 `webFetchProviders` | 属于提供商能力补齐，仍待产品决策 |
| **多智能体可观测性** | [跨智能体请求通知 #208640](https://github.com/openclaw/openclaw/issues/208640)、[技能可见性版本令牌 #208639](https://github.com/openclaw/openclaw/issues/208639) | 面向协作状态和外部审计；未见实现 PR |

上述判断是基于实现与审查状态的信号分析，**不是官方下一版本承诺**。

## 7. 用户反馈摘要

由于未提供评论正文，本节提炼的是 Issue 作者在标题和摘要中表达的场景与痛点，不引用或虚构评论内容。

- **无人值守运行缺少足够可靠的恢复机制。** 定时任务导致会话持续失败、热重载累积内存、自动更新长时间卡住，对个人助理常驻部署影响尤为直接。  
  来源：[会话失效](https://github.com/openclaw/openclaw/issues/208686) · [内存累积](https://github.com/openclaw/openclaw/issues/208718) · [更新卡住](https://github.com/openclaw/openclaw/issues/208752)

- **用户需要可操作的诊断，而非笼统的重新登录提示。** 订阅账号与 API-key 路由不匹配时，提示用户再登录无法解决问题；更新拒绝信息被截断，也会隐藏实际恢复步骤。  
  来源：[认证提示 #208709](https://github.com/openclaw/openclaw/issues/208709) · [更新诊断 #208606](https://github.com/openclaw/openclaw/issues/208606)。前者已有开放 PR [#208739](https://github.com/openclaw/openclaw/pull/208739)。

- **跨渠道和多智能体使用放大了“结果属于谁、应出现在哪里”的问题。** 用户希望输出既送达正确渠道，也保留正确历史，避免串入其他会话。  
  来源：[#208339](https://github.com/openclaw/openclaw/issues/208339) · [#208750](https://github.com/openclaw/openclaw/issues/208750)

- **工具成功返回不等于任务完成。** 浏览器是否真正展示、scratch 是否能完整读回、CUA 是否可恢复，都关系智能体能否继续可靠决策。  
  来源：[#208635](https://github.com/openclaw/openclaw/issues/208635) · [#208730](https://github.com/openclaw/openclaw/issues/208730) · [#208665](https://github.com/openclaw/openclaw/issues/208665)

**满意度边界**：当前样本主要是缺陷与需求报告，没有可核实的正向评价，不能据此给出总体满意度结论。

## 8. 待处理积压

**本快照不足以识别“长期未响应”项**：展示对象大多创建或更新于 11 月 29–30 日，且缺少维护者回复时间。以下是应优先跟进的队列，不等同于已确认的长期积压。

| 关注队列 | 建议动作 |
|---|---|
| [P0 macOS 升级阻断 #208707](https://github.com/openclaw/openclaw/issues/208707)、[P0 Groq 接入失败 #208464](https://github.com/openclaw/openclaw/issues/208464) | 明确负责人、支持版本及复现要求，优先消除首次使用和升级阻断 |
| [内存增长 #208718](https://github.com/openclaw/openclaw/issues/208718)、[macOS 主线程负载 #208715](https://github.com/openclaw/openclaw/issues/208715) | 补充持续运行、反复重载的回归验证，评估是否需要临时规避措施 |
| [持久 ACP 线程回复 PR #208748](https://github.com/openclaw/openclaw/pull/208748) | P1 消息丢失修复仍开放，关联既有问题 #123933；应优先核查审查与交付状态 |
| [Telegram 定时任务身份路由 PR #208400](https://github.com/openclaw/openclaw/pull/208400) | 标注 waiting on author 且存在兼容性风险，需要明确剩余修改要求 |
| [MCP 公共客户端 PR #208523](https://github.com/openclaw/openclaw/pull/208523) | 正在等待维护者且要求安全审查，宜明确审查责任与阻塞条件 |
| [会话恢复 PR #208736](https://github.com/openclaw/openclaw/pull/208736) | 核实已关闭是否意味着合并，并向关联 Issue 同步可验证的修复版本 |

### 综合健康度判断

**开发活跃，稳定性仍有压力。** 大量 PR 和较广的发布贡献者参与显示项目迭代能力较强；但接入、升级、常驻运行和跨渠道状态一致性仍存在高影响问题。下一阶段最有价值的健康度改善，不只是增加修复提案，而是把关键问题闭环为 **“可复现—已合并—已发布—用户验证”**。  
跟踪入口：[高优先级 Issues](https://github.com/openclaw/openclaw/issues) · [待处理 PR](https://github.com/openclaw/openclaw/pulls) · [发布记录](https://github.com/openclaw/openclaw/releases)

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-11-30｜观察窗口：所提供的过去 24 小时快照**

> **口径说明：**Issue、PR 数均为窗口内更新条目数，不代表新增量或交付量；`CLOSED` 不等于已合并。ZeroClaw 按明细计 **13 条 PR**，概览口径为 12 条。NanoClaw、CoPaw 存在项目名称与链接仓库不一致的问题，相关归属仍待核实。以下定位主要依据当日工程信号，不视为完整产品能力评测。

## 1. 生态全景

个人 AI 助手生态的竞争重点，正从“能调用多少工具”转向“能否长期、可靠、受控地完成任务”。OpenClaw 与 Hermes Agent 构成当日最活跃的迭代梯队，但两者同时承受启动、会话恢复、网关和依赖链等关键路径的稳定性压力。MCP 已成为跨项目共同关注的集成层，需求从接入扩展到按需加载、认证授权和统一安全策略。桌面端与多模态工作流持续深化，安装更新、附件语义、本地资源开销和结果实际可见性，正在成为产品成熟度的重要衡量标准。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当日健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 38 | 84 | 2 个：v2026.11.12、v2026.12.1-beta.2 | **高活跃、稳定性承压**；接入、升级及常驻运行存在高优先级问题 |
| **Hermes Agent** | 50 | 50 | 2 个 v0.23.5 Canary | **高活跃、交付待验证**；桌面、网关与依赖安全压力较突出 |
| **ZeroClaw** | 3 | **13*** | 无 | **修复响应积极**；权限边界修复仍待合并验证 |
| **NanoBot** | 5 | 4 | 无 | **持续维护**；附件、运行时保护已有提案，安全与平台问题待核查 |
| **NanoClaw** | 0 | 4 | 无 | **维护导向**；CLI、安装及镜像更新均待合并 |
| **CoPaw** | 7 | 2 | 无 | **反馈持续、可确认交付有限**；治理检查与 UI 性能优先 |
| **LobsterAI** | 0 | 2 | 无 | **聚焦核心链路打磨**；上下文和附件 PR 已关闭，落地未知 |
| **PicoClaw** | 1 | 0 | 无 | **低活跃、需求驱动**；延迟加载工具的调用语义待澄清 |
| **Moltis** | 1 | 0 | 无 | **低活跃、有期限性维护风险**；外部语音 ID 据报即将到期 |
| **NullClaw** | 0 | 0 | 无 | 窗口内无活动，无法据此判断长期健康度 |
| **IronClaw** | 0 | 0 | 无 | 同上 |
| **TinyClaw / TinyAGI** | 0 | 0 | 无 | 同上 |
| **ZeptoClaw** | 0 | 0 | 无 | 同上 |

\* ZeroClaw 概览与明细存在 1 条 PR 的差异。

**集中度明显：**按上述口径，全样本约有 **105 条 Issue 更新、159 条 PR 更新、4 个 Release**；OpenClaw 与 Hermes Agent 合计贡献约 **84% 的 Issue 更新、84% 的 PR 更新**，并包揽全部版本发布。但更新量不能直接用于衡量代码质量或问题解决率。

## 3. OpenClaw 在生态中的定位

### 优势：工作流覆盖广，工程投入密集

- **当日 PR 更新量领先。**84 条 PR 更新高于 Hermes Agent 的 50 条；v2026.11.12 涉及 **122 次提交、89 个 PR、38 位贡献者**，是本批材料中最明确的多人协作规模证据。
- **跨渠道与自动化集成深。**消息渠道、调度任务、ACP 编辑器桥接、浏览器、桌面更新和身份通知均有工程活动，显示其关注的不只是聊天入口，而是持续运行的个人助手工作流。
- **开始补齐“用户实际收到结果”的闭环。**浏览器交接与呈现反馈提案，体现出对执行状态、界面状态和用户可见结果一致性的重视。

### 技术路线差异

| 对比对象 | OpenClaw 的相对侧重 | 对方当日呈现的侧重 |
|---|---|---|
| Hermes Agent | 多渠道投递、调度恢复、桌面与编辑器状态协同 | 插件扩展、上下文引擎兼容、专业检索与依赖链维护 |
| ZeroClaw | 复杂工作流的状态一致性与集成可靠性 | MCP 路径约束、无人值守审批、认证和记忆后端 |
| NanoBot / NanoClaw | 更广的跨端、跨渠道工程覆盖面 | 更局部的 WebUI、附件、安装与 CLI 正确性修复 |
| LobsterAI | 常驻助手与跨渠道运行 | Cowork 文件协作、长上下文及桌面聊天体验 |
| PicoClaw | 多场景集成与常驻服务恢复 | 旧 Android 语音助手场景中的工具上下文负担 |

### 社区规模与短板

**OpenClaw 可被定位为本样本中工程吞吐领先、集成复杂度较高的核心参照项目，但不能据此认定其用户规模或稳定性领先。**缺少统一的活跃贡献者、用户数和历史响应数据；Hermes Agent 当日 Issue 更新量还高于 OpenClaw。

OpenClaw 的突出风险恰好位于个人助手的基础承诺上：**首次可用、升级可恢复、常驻不失效、输出不串线**。这些问题的修复闭环，比新增功能数量更能决定其下一阶段竞争力。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体共同诉求 |
|---|---|---|
| **MCP 按需发现与加载** | OpenClaw、NanoBot、PicoClaw、CoPaw、Hermes Agent | 减少工具描述与启动连接开销，同时保持工具可发现、可调用；改善连接等待与配置体验 |
| **统一工具安全边界** | ZeroClaw、CoPaw、NanoBot | 路径、网络、审批规则应覆盖 MCP、批量调用、子智能体和间接调用，而非仅覆盖直接工具入口 |
| **无人值守任务连续性** | OpenClaw、Hermes Agent、ZeroClaw | 重启和重连后恢复任务，正确处理超时、子进程、供应商 fallback 与非交互审批 |
| **上下文与长会话管理** | LobsterAI、NanoBot、Hermes Agent、OpenClaw | 窗口配置、压缩、插件接口、历史展示及工具结果读回应保持一致 |
| **多模态与附件链路** | NanoBot、LobsterAI、Hermes Agent | 保留附件身份和指代关系，避免重复图片处理，统一原生上传，并维护音视频依赖 |
| **桌面交付与真实可用性** | OpenClaw、NanoBot、Hermes Agent、CoPaw、NanoClaw | 安装、启动、更新、浏览器交接与外链操作应形成可验证闭环，避免“报告成功但不可用” |
| **认证与授权生命周期** | OpenClaw、ZeroClaw、CoPaw、Hermes Agent | 正确处理订阅/API-key 路由、令牌刷新、OAuth、凭据存储与跨渠道会话授权 |

其中最值得关注的是 **MCP 的两面性**：它既扩大工具生态，也增加上下文成本、启动延迟和策略覆盖盲区。工具接入能力与工具治理能力必须同步建设。

## 5. 差异化定位分析

以下是快照支持的**使用重心与架构关注点**，不是对项目完整架构的断言。

| 项目 | 功能侧重 | 对应用户/场景 | 关键技术关注点 |
|---|---|---|---|
| **OpenClaw** | 跨渠道个人助手与自动化协同 | 需要常驻运行、多端接收结果的用户及集成开发者 | 网关、调度、会话作用域、投递路由、桌面与浏览器协同 |
| **Hermes Agent** | 可扩展助手与插件工作流 | 自托管、多配置及专业工具使用者 | 插件契约、上下文引擎、子任务、会话连续性、依赖维护 |
| **ZeroClaw** | 可控自主执行与后端扩展 | 重视权限、认证及数据库适配的部署者 | 统一安全门禁、非交互审批、OIDC、记忆后端隔离 |
| **NanoBot** | WebUI 与附件交互体验 | 桌面、多附件、多模态使用者 | 附件引用、私有 Python 运行时、图片缓存、MCP 启动成本 |
| **NanoClaw** | 安装与命令行可靠性 | CLI、脚本与容器部署使用者 | 异步初始化、参数解析、运行镜像维护 |
| **LobsterAI** | Cowork 文件协作与长会话 | 文件密集、长上下文桌面任务 | 原生上传协议、有效上下文窗口、压缩恢复、沙盒兼容 |
| **CoPaw** | 控制台连接器与工具治理 | 企业信息查询、桌面及自动化使用者 | MCP OAuth 预设、治理覆盖、模型元数据、前端性能 |
| **PicoClaw** | 受限设备语音与家电控制场景 | 本次反馈中的旧 Android 手机用户 | 延迟工具加载与精确名称调用 |
| **Moltis** | 本次可见为创作技能维护 | 使用相关语音生成技能的用户 | 技能资产中的第三方服务标识生命周期 |

NullClaw、IronClaw、TinyClaw、ZeptoClaw 当日无活动，**不宜仅凭名称推断轻量化、安全性或架构优势**。

## 6. 社区热度与成熟度

### 活跃度分层

1. **高频迭代梯队：OpenClaw、Hermes Agent**  
   同时拥有密集问题反馈、PR 更新和发布活动。二者并非单纯功能扩张，而是在高迭代强度下补稳定性基础。

2. **定向推进梯队：ZeroClaw、CoPaw、NanoBot**  
   已形成较清晰的“问题—候选实现”关系；ZeroClaw 偏安全与认证，CoPaw 偏治理与连接器，NanoBot 偏桌面及附件体验。主要观察点是审查、测试和发布能否跟上。

3. **局部质量巩固梯队：NanoClaw、LobsterAI**  
   活动集中于少数基础链路，改动目的明确，但缺少可确认的合并交付证据。

4. **低活动或观察不足：PicoClaw、Moltis及四个无活动项目**  
   单日数据只能说明可见活动较少，不能推导维护停滞或项目不成熟。

### 热度不等于成熟度

可见 Issue 的最高评论数仅为 OpenClaw 的 **6 条**，其他项目多数最高为 **1—2 条**；PR 评论数据普遍缺失。因此，当前更像是**分散而密集的工程反馈**，并非可验证的社区热潮。

成熟度应重点观察：

- 高影响问题是否完成 **复现 → 合并 → 发布 → 用户验证**；
- 安全策略能否跨入口一致执行；
- 常驻、重载、升级与大历史量场景是否有持续回归测试；
- 关闭问题是否附带明确原因和可验证版本。

## 7. 值得关注的趋势信号

### ① 自主性越强，授权越需要贯穿整个执行链

CoPaw、ZeroClaw 和 NanoBot 的报告共同提示：单个工具有检查，并不代表整个系统具备一致防护。  
**开发参考：**将权限校验放在统一执行边界，覆盖直接调用、MCP、子智能体、批处理和定时任务，并建立绕过路径测试。

### ② 工具发现正在成为运行时能力，而非静态配置

NanoBot 的惰性连接、PicoClaw 的精确名称调用，以及 OpenClaw 的工具发现控制需求，都指向“大工具集不应每轮全量加载”。  
**开发参考：**区分工具目录、schema 加载、连接建立和执行授权；不能为了降低上下文成本而牺牲参数验证或权限约束。

### ③ “命令执行成功”不再足以代表任务完成

OpenClaw 浏览器呈现、NanoBot WebUI 交接、CoPaw 桌面外链及 NanoClaw 安装日志，都暴露了内部状态与用户体验之间的断层。  
**开发参考：**分别记录“已提交、已执行、已投递、已呈现”，避免用单一成功状态掩盖失败环节。

### ④ 长期运行成本正在取代演示能力，成为选型重点

内存增长、事件循环阻塞、聊天历史导致 UI 冻结、重复图片处理，分别出现在多个项目。  
**开发参考：**除首轮延迟外，应测试持续运行、反复热重载、大历史量和多模态循环下的资源增长。

### ⑤ 供应链维护已扩展到技能资产和外部服务配置

Hermes Agent 的浏览器、音视频依赖，NanoClaw 的镜像引用，以及 Moltis 的语音 ID 到期，表明风险不只存在于应用代码。  
**开发参考：**将运行时、镜像、插件、示例配置和外部服务标识纳入依赖清单与弃用监控。

---

**决策结论：**若重视跨渠道自动化，应优先验证 OpenClaw 的升级、恢复和投递边界；若重视插件与自托管扩展，应重点评估 Hermes Agent 的插件兼容及依赖维护；若重视权限治理，可关注 ZeroClaw、CoPaw 的相关实现，但必须核实修复是否真正发布。**当前最有价值的比较单位，不是 PR 数，而是关键任务在真实部署中能否可靠、受控地完成。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-11-30**  
**项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> 统计口径：依据所提供的过去 24 小时更新数据。PR 的 `CLOSED` 状态不等同于已合并；评论正文、PR 审查及 CI 结果未提供，相关判断均以现有信息为限。

## 1. 今日速览

过去 24 小时，NanoBot 有 **5 条 Issue、4 条 PR 更新**，其中 4 条 Issue 仍开放、3 条 PR 待合并，未发布新版本。开发活动主要集中在 **WebUI 体验、附件引用准确性及桌面端更新安全性**，属于持续修补与体验打磨，而非大规模功能扩展。社区新增反馈涉及 Windows 启动兼容、安全防护边界、MCP 启动性能及图片处理开销，但最高评论数仅为 2，讨论热度有限。整体呈现“有持续提交、修复方向明确”的维护状态，不过安全边界与跨平台问题仍需优先确认，且现有数据不足以证明待审修复已经交付。

## 2. 项目进展

### 已关闭 PR：WebUI 版本信息与更新对话框整理
[PR #6837 — simplify about version rows and update dialogs](https://github.com/HKUDS/nanobot/pull/6837)

- 将 About 页面版本卡片调整为紧凑单行布局，版本及目标信息与标题并排展示。
- 将预览通道提示移至悬浮提示，减少分隔线和按钮视觉负担，并涉及更新对话框整理。
- **推进意义：**属于局部界面一致性与可读性改进，不涉及核心智能体能力升级。
- **状态限制：**该 PR 已关闭，但数据未说明是否合并，不能计为已进入主分支的成果。

### 待合并的重要进展

| PR | 推进内容 | 预期价值 |
|---|---|---|
| [#6839：仅显示最新上下文压缩提示](https://github.com/HKUDS/nanobot/pull/6839) | 实时对话与历史加载均只保留最新提示；保留早期事件对分叉边界的作用，不改变存储事件或网关行为 | 减少长会话界面噪声，变更范围相对集中 |
| [#6832：保留粘贴附件的行内引用](https://github.com/HKUDS/nanobot/pull/6832) | 在原粘贴位置保留文件引用，包括不同文件同名的情况；关联 [Issue #6827](https://github.com/HKUDS/nanobot/issues/6827) | 避免多附件编辑指令丢失目标对应关系 |
| [#6836：保护应用自带运行时](https://github.com/HKUDS/nanobot/pull/6836) | 避免包更新替换由桌面应用安装器管理的私有 Python 运行时 | 降低更新过程破坏应用完整性的风险，尤其是 macOS 签名包场景 |

**总体判断：**本日增量以可靠性与交互修复为主。最具实际用户价值的变化仍处于待合并阶段，尚不能视为已交付。

## 3. 社区热点

按可见评论数排序：

1. **Windows WebUI 启动后浏览器显示文件不存在：2 条评论**  
   [Issue #6831](https://github.com/HKUDS/nanobot/issues/6831)  
   Microsoft Store Python 环境下，浏览器交接文件虽已写入，但浏览器无法访问，NanoBot 仍报告启动成功。核心诉求不仅是兼容特定 Python 发行方式，也包括让“启动成功”的反馈更符合用户实际可用状态。

2. **安全检查与文档边界：1 条评论**  
   [Issue #6830](https://github.com/HKUDS/nanobot/issues/6830)  
   涉及 shell 路径检查、拒绝模式、插件 MCP 服务及 SSRF 拒绝行为。报告指向的是实际防护与文档、提示所形成的预期之间的差距；是否构成可利用漏洞仍需复现，不能直接定性。

其余所列 Issue 均为 0 条评论；全部条目的 👍 为 0。**PR 评论数缺失，无法与 Issue 做完整热度比较**，目前也没有证据表明某项议题已形成广泛社区共识。

## 4. Bug 与稳定性

以下为基于潜在影响的分级，并非项目官方严重性评级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高优先核查：安全边界** | [#6830](https://github.com/HKUDS/nanobot/issues/6830)：用户报告 0.4.2 中部分检查弱于文档或提示带来的预期。可能影响用户对工具权限与网络防护的判断，但影响范围和可利用性未确认 | 提供的数据中无对应 fix PR |
| **较高：更新完整性风险** | [#6836](https://github.com/HKUDS/nanobot/pull/6836)：包更新可能触及应用自带运行时；macOS 下相关文件属于签名应用包，修改可能影响签名完整性 | 已有 fix PR，待合并 |
| **较高：特定环境 WebUI 不可达** | [#6831](https://github.com/HKUDS/nanobot/issues/6831)：Windows Microsoft Store Python 下，浏览器打开缺失文件页面，而程序仍报告启动成功 | 提供的数据中无对应 fix PR |
| **中：附件指令语义丢失** | [#6832](https://github.com/HKUDS/nanobot/pull/6832)：粘贴两个路径后，附件被添加但原指令中的文件名被移除，可能使“保留 A、修改 B”的目标不清晰 | 已有 fix PR，待合并 |
| **低：重复压缩提示** | [#6839](https://github.com/HKUDS/nanobot/pull/6839)：多次上下文压缩留下多条分隔提示，增加会话阅读负担 | 已有 fix PR，待合并 |

本批数据中**没有明确的崩溃报告**；也不足以判断上述问题是否均为近期引入的回归。

## 5. 功能请求与路线图信号

### MCP 连接惰性加载
[Issue #6834](https://github.com/HKUDS/nanobot/issues/6834)

用户建议启动时仅展示已配置服务器目录，在首次使用时再建立 MCP 连接，以替代启动阶段集中连接。其背后诉求是减少启动等待和不必要的连接开销。

**下一版本信号：**需求描述较具体，标题标注 `priority: p2`，但这不能单独视为维护者排期承诺；当前数据中无对应 PR。

### 行内图片处理开关、格式选择与缓存
[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)

用户指出多轮或智能体式图片对话中，`_inline_images` 与 `_prepare_copies` 缺少可配置性及缓存，造成明显本地 CPU 开销。需求从“支持图片”进一步转向“可控制处理成本”。

**下一版本信号：**与待审的[附件引用修复 #6832](https://github.com/HKUDS/nanobot/pull/6832)同属多模态体验方向，但后者并未解决图片缓存或性能问题，不能据此推断新需求即将落地。

### 商业分发生态提议已关闭
[Issue #6838 — ShareOpen marketplace integration](https://github.com/HKUDS/nanobot/issues/6838)

该提议邀请项目接入智能体订阅市场，现已关闭、无评论。缺少关闭原因，**不能据此认定官方接受或拒绝商业化路线**。

综合来看，已有代码 PR 的附件引用、运行时保护和 WebUI 提示修复，比尚无实现的性能需求更接近交付，但具体版本归属仍未确定。

## 6. 用户反馈摘要

由于未提供评论正文，以下仅归纳 Issue 描述及 PR 问题说明，不将其冒充为评论区共识。

- **“显示成功”应意味着真正可用。**Windows 用户面对的是启动流程结束、浏览器却无法访问的断层，暴露了状态反馈与实际体验不一致的问题。[#6831](https://github.com/HKUDS/nanobot/issues/6831)
- **多附件任务需要保留语言中的指代关系。**“A 不动、修改 B”这类常见图片编辑场景，要求附件身份与原始指令位置保持关联。[#6832](https://github.com/HKUDS/nanobot/pull/6832)
- **长流程多模态任务对本地资源成本敏感。**用户明确表达对图片处理缺少缓存及配置的不满，性能正成为功能可用性之外的实际门槛。[#6833](https://github.com/HKUDS/nanobot/issues/6833)
- **安全能力需要准确表述边界。**用户关注的不只是是否存在检查，还包括哪些入口不受保护、错误信息是否可能造成误解。[#6830](https://github.com/HKUDS/nanobot/issues/6830)

目前没有足够材料总结用户满意度，或认定已关闭问题获得用户验证。

## 7. 待处理积压与维护提醒

**无法确认长期积压：**所列条目均在 11 月 29—30 日创建或更新，缺少更早历史、首次响应时间与审查记录，不能将其标为“长期未响应”。

建议维护者优先关注：

1. **确认安全报告的具体边界与复现条件**，区分已知非沙箱设计、文档表达问题与实际防护缺陷。[#6830](https://github.com/HKUDS/nanobot/issues/6830)
2. **审查运行时保护修复并补足跨平台验证**，降低更新路径对安装完整性的影响。[#6836](https://github.com/HKUDS/nanobot/pull/6836)
3. **复现 Windows Store Python 启动问题**，同时检查浏览器交接失败时的成功提示是否准确。[#6831](https://github.com/HKUDS/nanobot/issues/6831)
4. **为性能诉求补充可量化基线**：MCP 启动耗时、重复图片处理 CPU 时间及缓存收益，有助于后续排序。[#6834](https://github.com/HKUDS/nanobot/issues/6834) · [#6833](https://github.com/HKUDS/nanobot/issues/6833)

**健康度结论：**NanoBot 当前保持持续修复活动，但“提出修复”与“合并、发布、验证”之间仍存在待完成环节。下一步最值得观察的是安全报告的响应质量，以及跨平台与附件相关修复能否完成审查并获得验证。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-11-30**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：以下基于所提供的近24小时快照。Issue 明细仅覆盖50条中的30条，PR明细仅覆盖50条中的20条；PR评论数缺失，且未提供评论正文、关闭原因及已合并/关闭PR明细。因此，“已报告”“修复待合并”与“已交付”分别标注，不将关闭等同于修复完成。

## 1. 今日速览

过去24小时，项目有 **50条 Issue 更新、50条 PR 更新及2个 Canary 发布**，开发与社区反馈活跃。Issue中44条为新开或活跃、6条已关闭；PR中48条待合并、2条已合并或关闭，但不能据此计算真实合并率。可见工作集中在**桌面端与网关稳定性、依赖供应链维护、会话连续性及插件生态**，其中Windows启动冻结、事件循环阻塞和依赖安全报告值得优先关注。总体判断：**修复供给积极，但交付效果尚待验证**；当前快照不足以判断缺陷积压是否正在下降。[项目动态](https://github.com/NousResearch/hermes-agent/activity)

## 2. 版本发布

| 版本 | 发布日期 | 可确认内容 |
|---|---|---|
| [canary.20261129T161541Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T161541Z-v0.23.5) | 2026-11-29 | v0.23.5系列Canary；说明包含Hermes Desktop下载表 |
| [canary.20261129T064533Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T064533Z-v0.23.5) | 2026-11-29 | 同系列较早的Canary构建 |

- **更新内容限制**：提供的发布说明均被截断，无法确认具体修复清单、破坏性变更或迁移步骤；不能将今日待合并PR视为已随版本发布。
- **升级建议**：生产环境应先核对完整发布说明与提交范围，再在测试环境验证桌面启动、模型切换和会话恢复。尤其不宜假设Canary已解决当前报告的Windows回归。[相关回归 #161636](https://github.com/NousResearch/hermes-agent/issues/161636)

## 3. 项目进展

### 已关闭事项：处理状态有推进，交付结果待核实

提供的PR明细全部为OPEN，**无法列出今日实际合并的重要PR**。可确认的已关闭事项包括：

| 已关闭Issue | 对项目的意义 | 证据边界 |
|---|---|---|
| [#161664：网关同步fsync阻塞事件循环](https://github.com/NousResearch/hermes-agent/issues/161664) | 涉及磁盘压力下watchdog退出，属于核心可用性问题 | 无关联修复提交，不能确认已修复 |
| [#161647：HERMES_HOME被改为0700](https://github.com/NousResearch/hermes-agent/issues/161647) | 影响独立UID sidecar等部署方式 | 无关闭原因，部署者仍需验证 |
| [#161583：委派子任务干扰父会话恢复](https://github.com/NousResearch/hermes-agent/issues/161583) | 影响历史展示；报告称数据库内容仍完整 | 不能确认修复已进入发布版本 |
| [#161555：网关重启后重跑中断回合](https://github.com/NousResearch/hermes-agent/issues/161555) | 对无人值守任务连续性有价值 | 关闭不代表功能已实现 |

### 待合并修复：已有明确工程推进

- **后台任务回收**：[#161661](https://github.com/NousResearch/hermes-agent/pull/161661)拟在回收及超时时终止整个worker进程组，降低遗留子进程风险。
- **安装兼容性**：[#161672](https://github.com/NousResearch/hermes-agent/pull/161672)拟升级`browser-harness`，解决Python 3.14依赖不可解析。
- **中文会话检索**：[#161656](https://github.com/NousResearch/hermes-agent/pull/161656)拟按命中不同词项数量优先排序，改善短中文查询被近期结果淹没的问题。

**进展评估**：当前证据更支持“多个问题已有修复方案”，而非“已完成稳定性交付”。

## 4. 社区热点

可见Issue最高仅 **2条评论**，所有展示条目均为 **0个👍**；PR评论数为`undefined`。因此，今日更像是**分散的工程反馈**，而非形成大规模讨论的社区热点。

| 议题 | 可见热度 | 背后诉求 |
|---|---:|---|
| [#161632：Nix安装无法懒安装keychain extra](https://github.com/NousResearch/hermes-agent/issues/161632) | 2评论 | 声明式安装与运行时扩展安装机制需要兼容，避免凭据存储功能不可达 |
| [#161547：分类技能标识无法编辑](https://github.com/NousResearch/hermes-agent/issues/161547) | 2评论 | 技能读取和修改应采用一致的路径解析规则 |
| [#161636：Windows桌面启动冻结](https://github.com/NousResearch/hermes-agent/issues/161636) | 1评论 | 基础启动可靠性，尤其是非ASCII用户目录覆盖 |
| [#161623：反复失败模式转人工审核规则](https://github.com/NousResearch/hermes-agent/issues/161623) | 1评论 | 24/7多配置运行需要可审计、可执行的经验沉淀，而非反复人工解锁 |

## 5. Bug 与稳定性

以下按**潜在影响**排序，不替代仓库原有P2/P3标签；安全漏洞及崩溃描述均来自报告，未独立验证。“未见fix PR”仅指所提供明细中未见。

| 风险层级 | 问题与影响 | 当前状态 / fix PR |
|---|---|---|
| **高：系统可用性** | [#161636](https://github.com/NousResearch/hermes-agent/issues/161636)：Windows非ASCII用户目录环境，升级后桌面启动据报导致整个OS冻结；相对v0.23.2回归 | OPEN；未见 |
| **高：依赖安全** | [#161567](https://github.com/NousResearch/hermes-agent/issues/161567)：报告称内置Chromium缺少已被利用及严重漏洞修复 | OPEN；未见浏览器升级PR |
| **高：依赖安全** | [#161565](https://github.com/NousResearch/hermes-agent/issues/161565)：托管npm与ffmpeg存在已知漏洞报告 | OPEN；已有待合并的[npm拆分安装 #161651](https://github.com/NousResearch/hermes-agent/pull/161651)、[ffmpeg版本发现修复 #161652](https://github.com/NousResearch/hermes-agent/pull/161652)，尚不等于修复已交付 |
| **高：原生崩溃** | [PR #161653](https://github.com/NousResearch/hermes-agent/pull/161653)：报告PyAV音频解码相关double-free及语音处理时内存损坏 | fix PR OPEN；拟升级`av`至18.1.1 |
| **高：磁盘耗尽** | [PR #161673](https://github.com/NousResearch/hermes-agent/pull/161673)：部分克隆下版本探测触发lazy fetch，遗留`index-pack`可能填满磁盘 | fix PR OPEN |
| **高：网关阻塞** | [#161543](https://github.com/NousResearch/hermes-agent/issues/161543)：模型切换触发同步上下文探测，报告81.1秒停顿及WebSocket断开 | OPEN；未见 |
| **高：网关退出** | [#161664](https://github.com/NousResearch/hermes-agent/issues/161664)：同步fsync占用事件循环，磁盘压力下watchdog退出75 | CLOSED；修复与发布状态未知 |
| **中高：核心工具不可用** | [#161650](https://github.com/NousResearch/hermes-agent/issues/161650)：Windows终端包装脚本报EOF，退出码异常，`write_file`写入失败 | OPEN；未见 |
| **中高：回合中止** | [#161578](https://github.com/NousResearch/hermes-agent/issues/161578)：插件上下文引擎缺少内置压缩器属性，导致整回合终止 | OPEN；未见 |
| **中高：模型请求失败** | [#161574](https://github.com/NousResearch/hermes-agent/issues/161574)：Gemini Interactions API拒绝特定`anyOf`工具schema | OPEN；未见 |
| **中高：容错失效** | [#161568](https://github.com/NousResearch/hermes-agent/issues/161568)：委派主供应商额度耗尽时忽略fallback，无法创建子任务 | OPEN；未见 |
| **中：性能退化** | [#161595](https://github.com/NousResearch/hermes-agent/issues/161595)：新聊天冗余`/model`导致约12秒首轮延迟；[#161575](https://github.com/NousResearch/hermes-agent/issues/161575)：部分MCP连接额外等待5秒 | 均OPEN；未见 |

另一个值得关注的可靠性缺口是：多配置网关中默认profile的记忆钩子被拒绝，而工具调用仍可工作，容易造成“功能表面可用、记忆未同步”的隐性故障。[#161553](https://github.com/NousResearch/hermes-agent/issues/161553)

## 6. 功能请求与路线图信号

### 已有实现PR，交付路径相对明确

- **跨渠道延续会话**：签名Webhook允许在Discord私有线程继续原会话，而非复制结果后新建会话；有利于异步任务后续跟进。PR仍待合并。[#161670](https://github.com/NousResearch/hermes-agent/pull/161670)
- **密钥脱敏可解释性**：脱敏标记携带变量名，让Agent知道隐藏的是哪个凭据，而不暴露值。PR仍待合并。[#161668](https://github.com/NousResearch/hermes-agent/pull/161668)
- **插件生态扩展**：播客研究集成和索引插件升级显示，生态继续向专业检索与知识管理延伸。[Listen Notes #161663](https://github.com/NousResearch/hermes-agent/pull/161663)、[hermes-scout #161654](https://github.com/NousResearch/hermes-agent/pull/161654)

### 尚属需求信号，不能视为下一版本承诺

- **自托管Chat Completions适配**：区分客户端聊天、跟随上下文压缩、避免重复发送内联图片，反映Open WebUI等集成对会话边界的要求。[#161657](https://github.com/NousResearch/hermes-agent/issues/161657)
- **最小权限与可控扩展**：Docker只读挂载希望保留正常审批行为；私有MCP希望支持运营者预批准后按名称安装。[#161658](https://github.com/NousResearch/hermes-agent/issues/161658)、[#161634](https://github.com/NousResearch/hermes-agent/issues/161634)
- **桌面端成熟度**：指定消息引用回复、插件导航分组和侧栏可调尺寸均已关闭，但缺少实现证据；自托管模型推理强度配置仍开放。[#161660](https://github.com/NousResearch/hermes-agent/issues/161660)、[#161641](https://github.com/NousResearch/hermes-agent/issues/161641)、[#161642](https://github.com/NousResearch/hermes-agent/issues/161642)

## 7. 用户反馈摘要

**未提供评论正文，以下仅提炼Issue作者描述，不代表评论区共识。**

- **长期无人值守用户更关心任务连续性**：网关重启丢回合、委派fallback失效、重复审批中断，说明可靠完成任务比新增入口更紧迫。[#161555](https://github.com/NousResearch/hermes-agent/issues/161555)、[#161568](https://github.com/NousResearch/hermes-agent/issues/161568)、[#161623](https://github.com/NousResearch/hermes-agent/issues/161623)
- **桌面用户对等待和历史缺失敏感**：首轮约12秒延迟、模型切换长时间停顿，以及委派后只显示最新一轮，都会削弱使用信任；后者报告称底层数据仍在，不宜描述为数据丢失。[#161595](https://github.com/NousResearch/hermes-agent/issues/161595)、[#161543](https://github.com/NousResearch/hermes-agent/issues/161543)、[#161583](https://github.com/NousResearch/hermes-agent/issues/161583)
- **高级部署用户需要明确的隔离边界**：独立UID sidecar、默认profile记忆钩子和Web端独立工具集配置，体现项目已进入更复杂的自托管场景。[#161647](https://github.com/NousResearch/hermes-agent/issues/161647)、[#161553](https://github.com/NousResearch/hermes-agent/issues/161553)、[#161646](https://github.com/NousResearch/hermes-agent/issues/161646)
- **隐私预期与现有策略存在落差**：启用`privacy.redact_pii`后显示名仍进入提示词，报告指出这是文档明确的现有行为；诉求是更严格的匿名化，而非已确认的实现回归。[#161669](https://github.com/NousResearch/hermes-agent/issues/161669)

快照没有足够证据提炼明确的满意反馈，不以持续贡献或零点赞代替满意度判断。

## 8. 待处理积压

**无法识别“长期未响应”条目**：展示记录主要创建于11月29—30日，缺少历史等待时长及维护者回复信息。以下是建议优先跟踪的队列，不是长期积压认定。

| 优先跟踪事项 | 建议维护动作 |
|---|---|
| [Windows启动冻结 #161636](https://github.com/NousResearch/hermes-agent/issues/161636) | 明确复现范围、回归提交与临时规避方案，覆盖非ASCII用户路径测试 |
| [Chromium安全报告 #161567](https://github.com/NousResearch/hermes-agent/issues/161567) | 核实受影响版本、漏洞适用性与升级计划 |
| [npm修复 #161651](https://github.com/NousResearch/hermes-agent/pull/161651)、[PyAV修复 #161653](https://github.com/NousResearch/hermes-agent/pull/161653) | 优先审查，并明确修复进入哪个可用构建 |
| [插件上下文引擎兼容 #161578](https://github.com/NousResearch/hermes-agent/issues/161578) | 补齐接口契约与第三方引擎兼容测试 |
| [已关闭网关阻塞 #161664](https://github.com/NousResearch/hermes-agent/issues/161664)、[会话恢复异常 #161583](https://github.com/NousResearch/hermes-agent/issues/161583) | 补充关联PR、关闭原因与验证版本，形成可追踪闭环 |

**结论**：Hermes Agent当前呈现活跃的工程投入与生态扩张，但稳定性压力也覆盖了启动、网关、工具执行和依赖链等关键路径。下一阶段最有价值的健康度信号，不只是更多PR，而是**高影响修复完成合并、明确进入发布版本，并获得受影响用户验证**。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-11-30**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**

> 数据范围：所提供的过去 24 小时更新记录。Issue #3481 的创建、更新时间均标注为 2026-11-29，本日报按其被纳入统计窗口处理；摘要存在截断，不据此推断完整复现过程或维护者结论。

## 1. 今日速览

过去 24 小时，PicoClaw 有 **1 条 Issue 更新、0 条 PR 更新、0 个新版本发布**，可见开发与讨论活跃度偏低。唯一活跃议题聚焦于：当 MCP 工具被设为延迟加载时，是否允许模型通过精确工具名直接调用。该需求来自旧 Android 手机上的语音助手场景，体现了用户对减少无关工具描述、同时保持工具调用可用性的诉求。当前数据未显示相关代码修复或实现推进，也不足以判断项目长期健康度是否发生变化。  
来源：[项目仓库](https://github.com/sipeed/picoclaw) · [Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

## 2. 项目进展

- **今日未观察到 PR 层面的交付。** 提供的数据中没有待合并、已合并或已关闭的 PR 更新，因此无法确认今日有功能落地、修复交付或代码层面的推进。
- **新增进展主要是需求识别。** Issue #3481 提出了延迟加载 MCP 工具的调用边界问题，为后续讨论工具发现与调用机制提供了具体场景；目前仍处于开放需求阶段，不能视为已进入实现或发布流程。

来源：[PR 列表](https://github.com/sipeed/picoclaw/pulls) · [Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

## 3. 社区热点

### 唯一活跃议题：允许按精确名称调用延迟加载的 MCP 工具
**[Issue #3481 — Allow exact-name calls to deferred MCP tools](https://github.com/sipeed/picoclaw/issues/3481)**  
状态：**OPEN**｜作者：**yxp5123-wq**｜评论：**1**｜👍：**0**

用户在旧 Android 手机上以 **PicoClaw v0.3.1** 运行语音助手，并将电视相关 MCP 工具设为延迟加载，避免其 schema 出现在不相关请求中。在一次开电视请求里，模型输出了正确名称的工具调用，用户因此提出允许通过精确名称调用这些工具的需求。

**背后诉求：**
- **减少上下文负担：** 不希望每次请求都携带无关工具的 schema。
- **保留调用能力：** 工具延迟加载后，仍希望系统能够处理模型已明确给出的工具名。
- **改善语音交互连续性：** 让家电控制等明确意图能顺畅完成，而不是受工具加载状态影响。

这是今日唯一可见热点，但 **1 条评论、0 个点赞** 尚不足以证明其已形成广泛社区共识。提供的数据未包含评论正文，也无法判断维护者是否已回应。

## 4. Bug 与稳定性

**今日没有可明确确认并按严重程度分级的新增 Bug、崩溃或回归报告。**

| 观察项 | 性质与影响 | 严重程度 | Fix PR |
|---|---|---|---|
| 延迟加载 MCP 工具的精确名称调用 | 以功能请求提交；可能涉及相关配置下的工具调用可用性，但截断摘要不足以确认实际错误、失败范围及根因 | **待确认**，无证据表明涉及崩溃、数据丢失或安全问题 | 提供的数据中未见关联修复 PR |

来源：[Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

## 5. 功能请求与路线图信号

### 支持按精确名称调用 deferred MCP tools
用户希望在工具 schema 未预先加载时，系统仍可识别并处理指向该工具的精确名称调用。该请求显示，真实使用场景需要在**工具信息按需加载**与**调用可达性**之间取得平衡。

**路线图判断：**
- **需求具体：** 已提供运行版本、设备场景及电视控制用例，具备进一步澄清和验证的基础。
- **实现状态未知：** 今日无相关 PR 数据，无法确认是否已被接受、排期或开发。
- **下一版本纳入情况不可判断：** 不能仅凭单条开放 Issue 推断发布计划。维护者可优先确认预期行为、完整调用结果，以及是否需要在执行前补充加载工具 schema。

来源：[Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

## 6. 用户反馈摘要

> 未提供 Issue 评论正文，以下仅提炼自作者的 Issue 摘要，不代表评论区共识。

| 维度 | 可确认反馈 |
|---|---|
| 使用场景 | 旧 Android 手机上的语音助手，使用 PicoClaw v0.3.1 控制电视 |
| 配置选择 | 将电视 MCP 工具延迟加载，避免无关请求携带其 schema |
| 核心诉求 | 模型已输出正确工具名时，希望仍可直接调用对应工具 |
| 满意度信息 | 未提供明确的整体满意或不满意评价，不宜外推 |

来源：[Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

## 7. 待处理积压

**本次数据不足以识别长期未响应的重要 Issue 或 PR。** 唯一提供的 Issue 创建于 2026-11-29，不能认定为长期积压；其已有 1 条评论，但评论作者与内容未知，也不能判定维护者尚未响应。

建议对 [Issue #3481](https://github.com/sipeed/picoclaw/issues/3481) 做初步分流：确认这是预期限制、功能缺口还是调用路径缺陷，并补充完整工具调用、错误输出及复现步骤，以降低后续实现和验证成本。

---

**健康度结论：** 今日属于**低活跃、无可见代码交付、存在具体使用反馈**的一天。当前最值得跟进的是延迟加载 MCP 工具的调用语义；尚无足够证据表明项目出现稳定性恶化，也不能据此判断该需求已进入下一版本路线图。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-11-30｜统计范围：所提供的过去 24 小时 GitHub 更新**

> **数据说明：**项目名称指向 [`qwibitai/nanoclaw`](https://github.com/qwibitai/nanoclaw)，但所提供 PR 链接均标记为 `nanocoai/nanoclaw`。下文按 PR 数据中的仓库生成链接，仓库归属差异需进一步核实。评论数为 `undefined`，表示数据缺失，不等同于零评论。

## 1. 今日速览

过去 24 小时共记录 **4 条 PR 更新**，均处于待合并状态；没有 Issue 更新、PR 合并/关闭或新版本发布。活动集中在两项稳定性修复，以及两次由机器人发起的 agent 加固镜像引用更新，整体呈现**低至中等活跃度、维护导向**的特征。两项人工修复分别针对安装流程的异步等待问题和 CLI 参数解析问题，但尚不能视为已交付成果。当前数据说明项目仍在推进维护工作，但不足以判断整体积压、用户满意度或维护响应速度。  
相关：[安装流程修复 #4589](https://github.com/nanocoai/nanoclaw/pull/4589) · [CLI 修复 #4588](https://github.com/nanocoai/nanoclaw/pull/4588) · [镜像更新 #4591](https://github.com/nanocoai/nanoclaw/pull/4591)

## 2. 项目进展

**今日没有已合并或关闭的重要 PR，暂无可确认已经落地的功能或修复。**待合并进展如下：

| 方向 | 当前进展 | 预期价值 | 状态 |
|---|---|---|---|
| 安装与容器初始化 | 容器步骤等待异步 `reconcileDerivedImages()` 完成，避免成功拉取镜像后仍记录错误 | 提高安装结果与日志的一致性，减少误判 | [#4589，OPEN](https://github.com/nanocoai/nanoclaw/pull/4589) |
| CLI 参数解析 | 让 `--name=value` 与 `--name value` 按一致方式解析 | 避免可选参数被静默忽略，提高命令行为的可预测性 | [#4588，OPEN](https://github.com/nanocoai/nanoclaw/pull/4588) |
| agent 镜像维护 | 两次提交更新 `v2026.11.0` 对应的 hardened image 引用 | 推进运行镜像维护；摘要未提供具体补丁或漏洞清单 | [#4590，OPEN](https://github.com/nanocoai/nanoclaw/pull/4590) · [#4591，OPEN](https://github.com/nanocoai/nanoclaw/pull/4591) |

**推进程度：**目前处于“修复方案和镜像更新已提交、等待审查合并”阶段，尚无证据表明上述变更已进入主分支或正式发布。

## 3. 社区热点

**无法可靠评选“讨论最活跃”的条目：**本次没有 Issue 更新，4 条 PR 的评论数均缺失，点赞数均为 0。以下仅按技术影响列出值得关注的主题，不代表讨论热度排名。

- **CLI 参数兼容性：**[#4588](https://github.com/nanocoai/nanoclaw/pull/4588) 聚焦常见的等号形式参数。背后的诉求是让日常命令和自动化脚本中的参数真正生效，尤其避免无报错的参数丢失。
- **安装过程可信度：**[#4589](https://github.com/nanocoai/nanoclaw/pull/4589) 聚焦“操作成功但日志报错”的不一致。其价值在于降低排障噪声，避免用户把正常安装误判为失败。
- **运行镜像持续维护：**[#4590](https://github.com/nanocoai/nanoclaw/pull/4590) 与 [#4591](https://github.com/nanocoai/nanoclaw/pull/4591) 均由机器人提交。它们体现自动化维护活动，但不能据此认定存在活跃的社区讨论或紧急安全事件。

## 4. Bug 与稳定性

以下严重程度为依据摘要作出的**初步影响评估**，并非维护者官方定级。

| 优先级 | 问题与影响 | Fix PR |
|---|---|---|
| **中：CLI 参数静默失效** | `parseArgv` 将 `--rebuild=true` 一类输入整体识别为参数名，导致可选参数未被正确读取且不报错。可能使命令实际行为偏离用户预期；影响范围仍需测试确认。 | **已有，未合并：**[#4588](https://github.com/nanocoai/nanoclaw/pull/4588) |
| **低至中：安装日志误报** | `reconcileDerivedImages()` 异步化后，容器安装步骤未同步补充 `await`，导致成功拉取仍可能记录错误。摘要未显示其造成实际安装失败或崩溃。 | **已有，未合并：**[#4589](https://github.com/nanocoai/nanoclaw/pull/4589) |

镜像更新 PR 使用了“hardened image”描述，但没有给出漏洞编号、风险等级或补丁明细，**不宜将其直接归类为已确认安全漏洞修复**。参见 [#4590](https://github.com/nanocoai/nanoclaw/pull/4590)、[#4591](https://github.com/nanocoai/nanoclaw/pull/4591)。

## 5. 功能请求与路线图信号

- **未见新增功能需求。**现有人工 PR 均以修复为主，更接近安装体验和 CLI 正确性维护，而非新增 agent 能力或产品功能。参见 [#4588](https://github.com/nanocoai/nanoclaw/pull/4588)、[#4589](https://github.com/nanocoai/nanoclaw/pull/4589)。
- **后续更新候选明确，但版本归属未定。**上述两项修复已经进入 PR 阶段，具备成为后续补丁内容的可能；数据未提供里程碑、审查结论或发布计划，不能确认会进入下一版本。
- **镜像维护与应用版本发布应分开看待。**[#4591](https://github.com/nanocoai/nanoclaw/pull/4591) 提议将 `v2026.11.0` 对应的加固镜像引用更新为 `v2026.11.0-20261129T1408`，这不是本日新增 Release 的证据。

## 6. 用户反馈摘要

本次没有 Issue 或评论正文，**无法提炼可归属于真实用户的满意度、抱怨频率或具体使用案例**。仅能从修复说明归纳两类待验证的体验痛点：

- **参数传入却没有生效：**可能影响采用等号参数形式的 CLI 操作或脚本调用，且静默行为增加定位难度。来源：[PR #4588](https://github.com/nanocoai/nanoclaw/pull/4588)。
- **安装成功却出现错误日志：**可能引发不必要的重试或排障，但当前没有用户评论证实其发生频率。来源：[PR #4589](https://github.com/nanocoai/nanoclaw/pull/4589)。

## 7. 待处理积压

**当前数据不足以识别长期未响应的积压。**4 条 PR 均创建、更新于 2026-11-29，不能据此认定为长期搁置。近期建议关注：

1. **优先验证 CLI 修复的回归覆盖：**检查两种参数形式的等价性及现有调用兼容性，避免静默解析问题持续存在。参见 [#4588](https://github.com/nanocoai/nanoclaw/pull/4588)。
2. **确认异步等待修复的完整性：**验证成功、失败路径的安装日志与实际状态一致。参见 [#4589](https://github.com/nanocoai/nanoclaw/pull/4589)。
3. **核对两条镜像更新的替代关系：**两条 PR 指向同一基础版本、不同时间戳的镜像，应明确是否由较新提案替代较早提案，避免过时引用被后续合入。参见 [#4590](https://github.com/nanocoai/nanoclaw/pull/4590)、[#4591](https://github.com/nanocoai/nanoclaw/pull/4591)。

**健康度结论：**本日可见维护活动持续，方向集中在基础可靠性与镜像维护；但没有合并、发布或完整讨论数据，尚不足以证明交付提速或社区响应改善。下一观察点是两项修复的审查与测试结果，以及镜像更新提案能否及时收敛。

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
**日期：2026-11-30**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> **数据口径**：本日报依据所提供的 GitHub 快照。两条 PR 均标记为 `CLOSED`，未提供合并状态，因此不视为已合并；此外，#3243 的更新时间为 11 月 29 日，虽被纳入本次统计，仍需注意其日期边界。

## 1. 今日速览

过去 24 小时统计记录了 **2 条 PR 更新、0 条 Issue 更新，无新版本发布**，项目呈现低频、聚焦修复与体验打磨的活跃状态。工作主要围绕 DSH 上下文窗口一致性、上下文溢出恢复，以及 Cowork 原生附件处理和聊天界面优化展开。两条 PR 均由同一贡献者提交并已关闭，但仅凭当前数据无法确认相关改动是否进入主分支。整体来看，工程方向聚焦长会话稳定性与文件协作体验；由于缺少评论、测试结果及合并信息，尚不足以判断社区热度或修复落地效果。  
相关：[PR #3244](https://github.com/netease-youdao/LobsterAI/pull/3244) · [PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)

## 2. 项目进展

| PR | 主要进展 | 价值与落地状态 |
|---|---|---|
| [#3244：统一上下文窗口并改善溢出压缩恢复](https://github.com/netease-youdao/LobsterAI/pull/3244) | 统一 `model-bridge`、执行步骤前压缩、溢出恢复、手动 `/compact` 与 UI 进度显示所使用的会话级有效上下文窗口；让滑块覆盖值（如 1M）及自定义模型窗口的实时变更一致生效。 | 针对上下文判断不一致、`pi-ai` 错误拒绝及溢出恢复问题进行修复，有助于提升长会话可靠性。**已关闭，是否合并未知。** |
| [#3243：对齐 DSH 原生附件并优化 Cowork 聊天 UI](https://github.com/netease-youdao/LobsterAI/pull/3243) | 将附件接收、暂存和上传流程与 DSH 原生 `fileUploads`、`POST /api/session/uploadFileBinary` 及 `receiptId` 协议对齐；移除冗余前端 canvas 重压缩和 `.cowork-temp` 重复处理，并涉及 macOS 沙盒粘贴修复。 | 推进附件链路统一，减少重复处理环节，并改善桌面端文件协作体验。**已关闭，是否合并未知；更新时间为 11 月 29 日。** |

**进展判断**：本次变化属于核心交互链路的增量打磨，而非大型能力扩张。若改动已落地，主要收益将体现在长上下文任务连续性和附件处理一致性；当前无法量化实际改善幅度。

## 3. 社区热点

当前**无法可靠评选讨论最活跃或评论最多的条目**：两条 PR 的评论数均为 `undefined`，属于数据缺失，不能按零评论处理；已提供的 👍 数均为 0。

从工程议题看，值得关注的方向是：

- **长上下文配置能否真正贯穿运行链路**：#3244 反映出模型容量设置、压缩策略、错误恢复与界面反馈需要保持一致，尤其关系到大上下文配置和自定义模型使用场景。来源：[PR #3244](https://github.com/netease-youdao/LobsterAI/pull/3244)。
- **附件处理能否与底层协议及桌面环境协同**：#3243 聚焦原生上传协议与 macOS 沙盒粘贴，体现出 Cowork 文件工作流的兼容性诉求。以上为代码改动所反映的工程需求，**不代表已验证的社区共识**。来源：[PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)。

## 4. Bug 与稳定性

今日没有新增 Bug Issue。以下风险来自 PR 摘要，按潜在影响排序；严重程度为分析判断，并非仓库官方分级。

| 优先级 | 问题与潜在影响 | 修复状态 |
|---|---|---|
| **较高** | 上下文窗口在不同执行环节不一致，可能造成错误的溢出拒绝，影响长会话继续执行；溢出后的压缩恢复也属于本次修复范围。 | 已有修复 PR，已关闭；是否合并及验证通过未知。[#3244](https://github.com/netease-youdao/LobsterAI/pull/3244) |
| **中等** | macOS 沙盒环境下的附件粘贴问题，可能影响桌面端文件输入。摘要未提供具体复现条件或影响范围。 | 已有修复 PR，已关闭；是否合并未知。[#3243](https://github.com/netease-youdao/LobsterAI/pull/3243) |
| **中等** | 附件处理与原生上传协议未统一，且存在冗余重压缩、临时文件重复处理，增加流程复杂度。摘要未证实存在文件损坏或数据丢失。 | 已有调整 PR，已关闭；是否合并未知。[#3243](https://github.com/netease-youdao/LobsterAI/pull/3243) |

当前数据未提供崩溃、安全漏洞、数据丢失或明确回归报告，不能据此推断这些问题存在或已被排除。

## 5. 功能请求与路线图信号

今日没有新增 Issue，因而**没有可确认的用户新功能请求**。现有 PR 释放出两项工程方向信号：

- **完善大上下文与自定义模型支持**：重点是让已有窗口配置在运行、压缩与显示环节一致生效，而非证明新增了 1M 上下文能力。来源：[PR #3244](https://github.com/netease-youdao/LobsterAI/pull/3244)。
- **收敛 Cowork 附件实现并继续打磨聊天体验**：原生协议对齐、重复处理清理和桌面兼容性修复，表明文件协作链路仍在完善。来源：[PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)。

上述内容可作为后续版本的观察项，但**没有版本计划或合并证据支持“将进入下一版本”的判断**。

## 6. 用户反馈摘要

本次没有 Issue 或评论正文，无法提炼可核实的真实用户满意度、抱怨频率或直接反馈。只能从修复范围识别待验证的使用痛点：

- **长会话与自定义模型场景**：需验证用户设置的上下文窗口是否被正确执行，以及压缩、恢复和 UI 提示是否一致。来源：[PR #3244](https://github.com/netease-youdao/LobsterAI/pull/3244)。
- **Cowork 文件协作场景**：需验证附件上传、粘贴和原生文件引用是否顺畅，尤其是 macOS 沙盒环境。来源：[PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)。

以上是基于实现改动推导的场景，不应当作用户原话或满意度结论。

## 7. 待处理积压

当前快照没有开放 Issue、待合并 PR 或历史响应记录，**无法识别长期未响应的重要积压，也不能据此认定仓库没有积压**。

建议维护者优先补齐以下核验：

1. **核实关闭原因与落地状态**：确认两条 PR 是已合并、被替代还是直接关闭，避免将关闭状态误作交付完成。关联：[#3244](https://github.com/netease-youdao/LobsterAI/pull/3244)、[#3243](https://github.com/netease-youdao/LobsterAI/pull/3243)。
2. **确认关键路径回归覆盖**：重点检查自定义模型窗口实时变更、手动 `/compact`、溢出恢复，以及 macOS 沙盒粘贴和原生附件上传。关联：[#3244](https://github.com/netease-youdao/LobsterAI/pull/3244)、[#3243](https://github.com/netease-youdao/LobsterAI/pull/3243)。

**项目健康度结论**：当前可见工程活动聚焦核心稳定性与交互一致性，方向明确；但社区反馈、修复验证及实际交付状态的数据不足，宜保持审慎评价。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-11-30

## 1. 今日速览
过去 24 小时，Moltis 共有 **1 条 Issue 更新、0 条 PR 更新、0 个新版本发布**，可见开发与社区活跃度较低。唯一新增或活跃议题是 [Issue #1331](https://github.com/moltis-org/moltis/issues/1331)：贡献者报告 `ascii-video` 技能参考文件中使用的 **19 个 ElevenLabs 默认语音 ID 将于 2026-12-31 到期**。该议题目前仍开放，尚无评论或关联修复 PR 出现在本次数据中。整体来看，今日没有可确认的交付进展，但出现了一项需要提前处理的第三方依赖兼容性风险；单日样本不足以判断项目长期健康度。

> **统计口径：**以上采用提供的“过去 24 小时”汇总；唯一 Issue 的创建与更新时间均标为 2026-11-29，未提供具体时刻及统计时区。

## 2. 项目进展
- **今日无合并或关闭 PR 记录**，因此无法确认有功能、修复或重构完成交付。当前可见进展主要是风险识别：社区指出 `ascii-video` 参考输入中的语音 ID 存在到期问题，但尚未进入可观察的修复阶段。  
  链接：[项目 PR 列表](https://github.com/moltis-org/moltis/pulls) · [Issue #1331](https://github.com/moltis-org/moltis/issues/1331)

## 3. 社区热点
### 唯一活跃议题：ElevenLabs 默认语音 ID 即将到期
- **议题：**[#1331 — 19 ElevenLabs default voice IDs in ascii-video inputs.md expire December 31, 2026](https://github.com/moltis-org/moltis/issues/1331)
- **参与情况：**由 `bilbop1` 提出，当前 **0 条评论、0 个 👍**，尚未形成讨论热度。
- **核心诉求：**及时维护技能参考文件中的第三方服务配置，避免语音 ID 到期后影响依赖这些配置的生成流程。
- **分析：**这属于外部服务生命周期管理问题，而非已证实的 Moltis 核心运行时缺陷。虽然社区互动有限，但到期时间明确，值得优先核实与排期。

## 4. Bug 与稳定性

| 优先级评估 | 问题与潜在影响 | 当前状态 | Fix PR |
|---|---|---|---|
| **中等：有期限的兼容性风险** | `ascii-video` 的 `VOICE_POOL` 包含 19 个据报将于 2026-12-31 到期的 ElevenLabs 默认语音 ID。如果实际生成流程继续使用这些 ID，到期后可能出现语音生成失败或需要手动替换配置的情况。当前未提供实际失败日志。 | Issue 开放，尚无评论 | 本次数据未提供 |

来源：[Issue #1331](https://github.com/moltis-org/moltis/issues/1331) · [涉及文件第 339–358 行](https://github.com/moltis-org/moltis/blob/main/crates/skills/src/assets/creative/ascii-video/references/inputs.md#L339-L358)

**建议处理顺序：**核实官方弃用范围与日期，检查这些 ID 在实际流程中的使用方式，再更新语音池及相关说明。按报告日期计算，距离所述到期日约一个月，适合提前处理，而非等待用户遇到故障。

本次数据中未出现其他崩溃、回归或安全问题报告；这不代表项目不存在此类问题。

## 5. 功能请求与路线图信号
- **未出现明确的新功能请求。**[#1331](https://github.com/moltis-org/moltis/issues/1331) 更接近兼容性维护需求，释放的信号是：技能资产中的外部服务标识也需要持续维护。
- **下一版本判断：**由于没有相关 PR、维护者回复或版本排期，不能确认该问题会进入下一版本。从期限与影响面看，更新语音 ID、补充弃用说明可作为近期维护候选，但这只是分析建议，并非项目承诺。  
  链接：[Issue #1331](https://github.com/moltis-org/moltis/issues/1331)

## 6. 用户反馈摘要
当前唯一 Issue **没有评论**，因此无法从评论中提炼用户满意度、实际故障频率或具体使用体验。

从提交者的报告中，可识别出的痛点是：`ascii-video` 参考配置依赖即将到期的外部语音资源，可能增加后续使用者的排错与配置维护成本。尚无证据表明已有用户因此遭遇生成失败，也不能将单条报告视为广泛用户反馈。  
链接：[Issue #1331](https://github.com/moltis-org/moltis/issues/1331)

## 7. 待处理积压
- **近期需跟进：[#1331](https://github.com/moltis-org/moltis/issues/1331)。**该议题于 2026-11-29 创建，不能归类为长期积压，但目前未见评论或修复进展。建议维护者尽快确认影响范围，并在所述到期日前完成替换或给出迁移指引。
- **长期积压无法评估。**本次仅提供 1 条近期 Issue、无 PR 记录，不足以识别长期未响应的重要事项，也无法据此判断整体积压规模。  
  链接：[项目 Issues 列表](https://github.com/moltis-org/moltis/issues)

**健康度结论：**今日可见活动偏少，暂无交付记录或集中故障信号。最值得关注的是已被社区识别、但尚无可见修复进展的第三方语音资源到期风险。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-11-30**

> **数据口径**：本日报以提供的“过去 24 小时更新”列表为准；部分条目的最后更新时间标为 11 月 29 日，无法进一步核验统计窗口。项目名称沿用 CoPaw，但所给 Issue/PR 均指向 `agentscope-ai/QwenPaw`，以下链接按该仓库生成。未提供评论正文，用户反馈分析仅依据标题与摘要。

## 1. 今日速览

- 今日统计窗口内有 **7 条 Issue 更新、2 条 PR 更新**；其中 Issue 为 **6 条开放、1 条关闭**，两条 PR 均待合并，**没有新版本发布，也没有 PR 合并记录**。
- 活跃度处于**有持续反馈、交付落地有限**的状态：社区同时提交了稳定性问题、治理安全问题和连接器扩展需求，但尚无证据表明相关改动已进入正式版本。
- 最值得优先核查的是两项**工具治理与安全检查覆盖问题**，涉及批量调用、MCP、子智能体及规则匹配，可能影响安全边界的可信度（[#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)、[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)）。
- 功能侧出现明确的“需求—实现”配对：企查查原生 MCP OAuth 需求已有对应待合并 PR；同时，模型元数据识别有一项小范围兼容性修复待审（[#8975](https://github.com/agentscope-ai/QwenPaw/issues/8975)、[#8976](https://github.com/agentscope-ai/QwenPaw/pull/8976)、[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)）。

## 2. 项目进展

### 已落地进展：仅确认一条 Issue 关闭

定时任务开启 Stream 模式后，聊天页仍一次性显示最终结果的问题已关闭。用户期待实时看到工具调用、思考过程及输入输出，但摘要未说明关闭原因，也未给出关联修复，因此**不能将“已关闭”等同于“已修复”**。  
链接：[#8980](https://github.com/agentscope-ai/QwenPaw/issues/8980)

### 待合并进展：两项改动仍在评审阶段

| PR | 推进内容 | 当前判断 |
|---|---|---|
| [#8974：识别 `max_input_tokens`](https://github.com/agentscope-ai/QwenPaw/pull/8974) | 在 OpenAI 兼容模型发现中补充上下文窗口元数据候选字段，并保留既有字段优先级；关联 [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890) | `size/XS` 小范围兼容性修复，尚未合并 |
| [#8976：企查查 MCP OAuth 预设](https://github.com/agentscope-ai/QwenPaw/pull/8976) | 在控制台增加企查查快捷配置卡，减少手动填写 MCP 传输方式与端点的步骤 | `size/M`、首次贡献者提交；描述称用于 Draft 讨论，尚不能视为功能定稿 |

**整体推进判断**：今日主要完成了问题暴露和候选实现准备，尚无可确认的代码合并或版本交付增量。

## 3. 社区热点

已知 Issue 评论数最高为 **2 条**，所有列出条目的 👍 均为 **0**；PR 评论数为 `undefined`，无法参与热度比较。因此，当前更适合描述为“关注主题集中”，而非高热度讨论。

| 主题 | 已知互动 | 背后的诉求 |
|---|---:|---|
| [定时任务 Stream 展示 #8980](https://github.com/agentscope-ai/QwenPaw/issues/8980) | 2 条评论，已关闭 | 用户希望定时任务与交互式聊天具有一致的过程可观测性，而不只是交付最终结果 |
| [流式聊天页面冻结 #8977](https://github.com/agentscope-ai/QwenPaw/issues/8977) | 2 条评论，开放 | 随累计聊天数量增加，界面可能冻结数十秒，反映长期使用下的性能扩展性诉求 |
| [企查查 MCP 连接器 #8975](https://github.com/agentscope-ai/QwenPaw/issues/8975) | 2 条评论，开放；有对应 [PR #8976](https://github.com/agentscope-ai/QwenPaw/pull/8976) | 希望把企业信息查询接入从手工配置简化为授权、发现、调用的原生流程 |

## 4. Bug 与稳定性

以下按**潜在影响**排序；安全问题及根因描述均来自报告者，尚未见独立验证或维护者确认。

| 优先级 | 问题与影响 | 状态及 fix PR |
|---|---|---|
| **高：治理检查覆盖** | [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) 报告称，部分批量调用、MCP 工具、STRICT 下的子智能体及沙箱文件工具等路径可能跳过治理检查。若属实，将影响审批与工具策略的一致性 | **开放**；所给数据未见对应 fix PR |
| **高：规则匹配与检查后使用风险** | [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) 报告称，规则按命令、路径或 URL 的文本形式匹配，而非实际指向对象；还涉及路径检查后发生变化的风险 | **开放**；所给数据未见对应 fix PR |
| **中高：流式聊天 UI 冻结** | [#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977) 涉及 `v2.3.0.post1`，报告称流式期间界面无响应，且开销随累计聊天数量增加；报告者将其归因于消息更新时重复计算 alias closure | **开放**；所给数据未见对应 fix PR |
| **影响待核实：聊天注册与会话文件不一致** | [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) 标题提示 `chats.json` 无已注册聊天，但仍有一个会话文件未处理。摘要保留大量模板内容，无法确认触发条件或是否涉及数据不可访问 | **开放**；所给数据未见对应 fix PR |
| **中：Desktop 外链按钮失效** | [#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978) 在 macOS Desktop 2.3.0 中，“发布插件”按钮点击无反应。报告者称部分 `window.open` 未迁移为 `openExternalLink`，并指出既有修复覆盖不完整 | **开放**；所给数据未见新增 fix PR |
| **中低：定时任务流式展示不符预期** | [#8980](https://github.com/agentscope-ai/QwenPaw/issues/8980) 开启 Stream 后仍仅在任务完成时显示最终结果，影响过程可见性，未见任务执行失败的报告 | **已关闭**；未提供关闭原因或修复 PR |

另有一项**兼容性修复候选**：[PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) 补充识别模型返回的 `max_input_tokens` 字段，关联 [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890)。它尚未合并，不应计入已修复问题。

## 5. 功能请求与路线图信号

### 企查查原生 MCP 接入：最明确的近期功能候选

[Issue #8975](https://github.com/agentscope-ai/QwenPaw/issues/8975) 提出了以下完整体验：

- 从连接器卡片进入配置；
- 通过系统浏览器完成原生 OAuth 授权；
- 使用统一远程端点；
- 按需发现已授权工具，仅加载和调用相关工具。

对应 [PR #8976](https://github.com/agentscope-ai/QwenPaw/pull/8976) 已提供快捷预设实现，说明需求已有实际贡献承接。但 **PR 摘要主要确认预设卡与连接配置流程**，尚不足以认定全部按需发现、选择性加载能力均已覆盖，也没有下一版本纳入承诺。

### 模型发现兼容性：更聚焦的维护型改进

[PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) 改动范围较小、关联问题明确，是值得优先评审的兼容性候选；是否进入下一版本仍取决于评审、测试与合并结果。

## 6. 用户反馈摘要

**以下为 Issue 描述所体现的用户诉求，并非对未提供评论的转述。**

- **希望看到智能体“正在做什么”**：定时任务用户不仅需要最终答案，还希望实时观察执行过程。这反映了自动化任务对透明度与排障能力的需求（[#8980](https://github.com/agentscope-ai/QwenPaw/issues/8980)）。
- **历史积累不应拖垮交互**：聊天数量增长后，流式输出期间出现长时间冻结，会直接损害个人助手的持续使用体验（[#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)）。
- **安全规则应在不同调用路径下保持一致**：两项治理报告共同强调，策略不能只覆盖直接工具调用，也需要覆盖包装调用、子智能体和等价资源表达（[#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)、[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)）。
- **桌面端需要完整可用的操作闭环**：外链按钮无响应且无提示，会阻断插件发布入口，并使用户难以判断失败原因（[#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978)）。
- **连接器配置需要降低门槛**：企查查需求体现了对企业信息查询场景的兴趣，用户倾向于原生授权与自动发现，而非手动填写连接参数（[#8975](https://github.com/agentscope-ai/QwenPaw/issues/8975)）。

现有材料以问题反馈为主，**没有足够证据判断整体满意度，也没有明确的正向体验评价**。

## 7. 待处理积压

本次列表中的条目均创建于 **11 月 29—30 日**，无法识别真正“长期未响应”的积压；评论作者和内容也未提供，不能判断维护者是否已介入。建议优先跟进：

1. **安全问题建立统一核查清单**：确认治理检查在直接调用、批量调用、MCP、子智能体和沙箱路径中的覆盖范围，并补充回归测试（[#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)、[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)）。
2. **为流式冻结建立可复现基准**：量化聊天数量、消息更新频率与 UI 阻塞时长的关系，再验证报告者提出的根因（[#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)）。
3. **补齐会话异常的信息**：索取版本、操作步骤、完整日志与文件状态，先明确是否影响数据访问（[#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979)）。
4. **厘清关闭与交付状态**：为定时任务 Stream 问题补充关闭原因或修复关联；为企查查 PR 明确首期范围，避免将预设接入与完整按需发现能力混为一谈（[#8980](https://github.com/agentscope-ai/QwenPaw/issues/8980)、[#8976](https://github.com/agentscope-ai/QwenPaw/pull/8976)）。

**健康度结论**：项目仍有持续的社区反馈与外部贡献，但今日没有可确认的合并交付。短期最重要的工作是核查治理安全边界、解决长期会话下的交互性能，并明确已关闭问题的实际处理结果。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-11-30｜项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> **数据口径说明：**概览记录过去 24 小时有 3 条 Issue、12 条 PR 更新；但所附明细实际列出 **13 条 PR，其中 10 条 OPEN、3 条 CLOSED**。下文按明细分析，不将 CLOSED 自动视为已合并。PR 评论数为 `undefined`，不能据此判断讨论热度。本期无新版本发布。

## 1. 今日速览

ZeroClaw 今日开发活动较活跃，工作重点集中在**智能体安全边界、认证可靠性与记忆后端支持**，而非版本发布。3 条新增或活跃 Issue 中，2 条涉及权限边界，另 1 条涉及状态展示与实际运行配置不一致；其中 2 条已有对应修复 PR。Codex 登录、OIDC 刷新授权及安全依赖更新相关 PR 已关闭，但现有数据不足以确认是否合并。整体呈现“问题发现后较快提交修复”的积极信号，不过关键安全修复仍处于待合并状态，不能视为风险已经消除。  
相关：[MCP 路径约束修复 #12800](https://github.com/zeroclaw-labs/zeroclaw/pull/12800)｜[无人值守审批修复 #12809](https://github.com/zeroclaw-labs/zeroclaw/pull/12809)｜[MariaDB 后端 #12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807)

## 2. 项目进展

### 已关闭的重要 PR：认证与依赖安全是主要方向

| PR | 主要变化 | 进展判断 |
|---|---|---|
| [#12804：OpenAI Codex 设备码登录](https://github.com/zeroclaw-labs/zeroclaw/pull/12804) | 将通用设备码流程替换为 Codex 专用的 deviceauth 登录流程 | 改善提供商认证适配；后续已有修正 PR，说明工作区选择和过期处理仍需跟进 |
| [#12805：OIDC 刷新授权状态机](https://github.com/zeroclaw-labs/zeroclaw/pull/12805) | 通过单次并发刷新、版本比较更新以及先保存轮换令牌再释放访问令牌等机制，增强刷新授权的一致性 | 针对长期运行守护进程的认证可靠性推进 |
| [#12811：修补 curve25519-dalek](https://github.com/zeroclaw-labs/zeroclaw/pull/12811) | 提议将锁定依赖从 `5.0.0` 更新至 `5.1.0`，处理 RUSTSEC-2026-0620 | 属于安全依赖维护；仍需核实是否已进入主分支 |

**推进幅度判断：**本期进展以基础能力加固为主，覆盖认证链路、依赖安全和权限控制。由于没有新版本，且 CLOSED PR 的合并状态未知，不能量化为已交付功能数量，也不能据此认定现有安装已获得修复。

## 3. 社区热点

当前数据不足以形成可靠的“热度榜”：3 条 Issue 合计仅 **1 条评论**、均为 **0 个 👍**；所有 PR 的评论数均缺失。以下按可见互动和主题重要性排列，而非声量排名。

- **MCP 工具是否受统一沙箱策略约束**：[#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) 有 1 条评论，是唯一有可见评论的 Issue。背后诉求是：接入 MCP 后，用户仍希望 `forbidden_paths`、`workspace_only` 等配置保持一致约束，而不是只作用于内置工具。
- **自动化任务的权限边界**：cron 外部收件人问题 [#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810) 与无人值守审批修复 [#12809](https://github.com/zeroclaw-labs/zeroclaw/pull/12809)，共同指向“智能体无人值守运行时，授权是否仍然有效”的核心诉求；两者属于不同控制点，不能互相替代。
- **部署可观测性与数据库适配**：状态展示问题 [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) 和 MariaDB 后端提案 [#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807)，反映了用户对真实配置可见性及既有数据库基础设施复用的需求。

## 4. Bug 与稳定性

以下按潜在影响排序；除明确注明外，优先级为本报告分析判断，并非项目官方定级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：安全边界** | [#12799：MCP 参数未应用路径策略](https://github.com/zeroclaw-labs/zeroclaw/issues/12799)。报告称 0.9.0 中，内置文件工具和 shell 受路径限制，但 MCP 工具参数未受同样检查。Issue 原标注为 S2。 | 已有 **OPEN** 修复 [#12800](https://github.com/zeroclaw-labs/zeroclaw/pull/12800)，拟在转发前校验禁用路径、工作区边界、路径穿越、空字节及符号链接逃逸。 |
| **高：消息投递授权** | [#12810：cron 接受任意 `delivery.to`](https://github.com/zeroclaw-labs/zeroclaw/issues/12810)。报告称仅验证频道和收件人非空，可能向智能体 peer groups 之外的地址投递消息。 | 所给明细中**未见直接对应修复 PR**。 |
| **高：无人值守审批** | [#12809](https://github.com/zeroclaw-labs/zeroclaw/pull/12809) 披露非交互运行中缺少审批管理器可能被解释为“不需审批”，涉及 cron、heartbeat 等场景。 | 修复 PR **OPEN**；需验证各类无人值守入口是否一致执行风险配置。 |
| **中：状态展示失真** | [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)。实际使用 PostgreSQL 时，API 和仪表盘可能显示 `sqlite`。原标注为 S2；现有描述不代表真实存储后端发生切换或数据丢失。 | 已有 **OPEN** 修复 [#12803](https://github.com/zeroclaw-labs/zeroclaw/pull/12803)，改为报告实际生效后端。 |

其他稳定性修复还包括 [Codex 工作区选择与设备码过期处理 #12813](https://github.com/zeroclaw-labs/zeroclaw/pull/12813)、[会话恢复时 breadcrumb 标志计算 #12812](https://github.com/zeroclaw-labs/zeroclaw/pull/12812) 和 [日志轮转策略边界 #12808](https://github.com/zeroclaw-labs/zeroclaw/pull/12808)，均待合并。本期未提供明确的崩溃报告。

## 5. 功能请求与路线图信号

- **MariaDB/MySQL 记忆后端是最明确的功能扩展信号。**[PR #12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) 提议以可选方式支持 MariaDB/MySQL，覆盖智能体 UUID 隔离、命名空间、重要性、会话与时间过滤，以及清理、导出等能力，并提供关键词召回。它适合已有 MariaDB 基础设施的部署，但属于 XL 级改动，不能据此承诺下一版本纳入。
- **安全策略一致性可能成为近期修复重点。**[MCP 路径检查 #12800](https://github.com/zeroclaw-labs/zeroclaw/pull/12800) 与[无人值守审批 #12809](https://github.com/zeroclaw-labs/zeroclaw/pull/12809) 已有实现提案，比单纯的问题反馈更接近可交付状态，但仍取决于审查与测试。
- **小范围配置与文档修正具备较低集成复杂度。**[实际记忆后端展示 #12803](https://github.com/zeroclaw-labs/zeroclaw/pull/12803) 和 [Docker 配对说明 #12801](https://github.com/zeroclaw-labs/zeroclaw/pull/12801) 均为 XS 改动，是近期可关注项；后者仅调整文档，不表示默认行为已改变。

本期 Issue 中没有独立的新功能请求，路线图信号主要来自上述 PR。

## 6. 用户反馈摘要

**未提供评论正文，因此不能声称从评论中提炼了用户评价。**依据 Issue 描述，可确认的使用痛点包括：

- **安全配置存在覆盖盲区**：用户期待路径限制同样约束 MCP 工具，而不是因工具接入方式不同而失效。[#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799)
- **定时任务需要明确的收件人授权**：使用 cron 自动发送消息时，非空校验不足以表达用户允许的投递范围。[#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810)
- **运维界面必须反映实际状态**：PostgreSQL 部署显示为 SQLite，会干扰配置核验和故障排查。[#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)

目前没有足够证据评价整体满意度，也不能将低评论数解释为用户满意。

## 7. 待处理积压与维护建议

本期条目均创建于 11 月 29—30 日，**无法识别长期未响应的积压**。建议优先跟踪以下短期队列：

1. **为 cron 收件人授权问题建立明确修复关联。**当前未见直接修复 PR，应优先明确允许的收件人范围及兼容策略。[Issue #12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810)
2. **优先审查两项安全门禁修复。**重点验证 MCP 参数检查覆盖范围，以及无人值守审批是否存在遗漏入口。[PR #12800](https://github.com/zeroclaw-labs/zeroclaw/pull/12800)｜[PR #12809](https://github.com/zeroclaw-labs/zeroclaw/pull/12809)
3. **核实安全依赖更新是否真正落地。**CLOSED 不等于已合并，需要确认主分支和后续发布是否包含修补。[PR #12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811)
4. **关注大改动的审查负担。**MariaDB 后端涉及多模块，宜重点检查后端行为一致性、隔离语义和测试覆盖。[PR #12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807)

**健康度结论：**开发响应与修复供给较积极，但安全问题的闭环尚未完成。下一阶段最值得关注的是关键修复是否合并、验证并进入正式发布，而不只是 PR 数量增长。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*