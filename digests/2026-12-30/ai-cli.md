# AI CLI 工具社区动态日报 2026-12-30

> 生成时间: 2026-12-30 02:22 UTC | 覆盖工具: 9 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

# AI CLI 工具生态横向对比报告
**观察日期：2026-12-30｜基于所提供的社区动态快照**

> **口径说明：**各仓库数据完整度不同，“更新条目数”不等于“当日新增数”，也不等于独立用户数。以下未独立核验原始记录；开放 PR 不代表功能已交付，关闭条目也不代表已修复或合并。定位与趋势属于基于本期样本的分析判断。

## 一、生态全景

AI CLI 正从单轮代码助手，向集成桌面界面、远程执行、多代理协作和插件生态的开发工作平台扩展。社区关注点明显转向**执行可信度**：消息是否真正送达、上下文是否正确保留、取消是否停止实际操作，以及成功声明是否有可验证结果。权限治理也从单次授权升级为跨模式、跨子代理、跨工作区的一致性控制。产品演进呈现两条并行主线：一方面扩展编排与工作环境能力，另一方面补齐生命周期、存储、跨平台和发布链路等基础工程短板。

## 二、各工具活跃度对比

表中括号表示提供了具体摘要或详情的条目数量。

| 工具 | 更新 Issues 数 | 更新 PR 数 | Release 情况 | 本期主要信号 |
|---|---:|---:|---|---|
| **Claude Code** | 50（展示30） | 1 | 无新版本 | 跨会话上下文、规则遵循、权限准确性 |
| **OpenAI Codex** | 50（展示30） | 0 | 无新版本 | 桌面稳定性、压缩与恢复、执行结果可信度 |
| **Gemini CLI** | 18 | 23（详情20） | 无新版本；Nightly 失败标记 P0 | 权限边界与取消机制集中加固 |
| **GitHub Copilot CLI** | 7 | 0 | 2 个：`v1.0.130-17`、`-18` | Fusion 优化、插件隔离、SDK/runtime 可靠性 |
| **Kimi Code CLI** | 0* | 0* | 无活动记录* | 本期无可分析动态 |
| **OpenCode** | 未提供总数 | 未提供总数 | `v2.7.0` | Code Mode API 编排、桌面与服务稳定性 |
| **Pi** | 40（展示30） | 2 | 无新版本 | 插件/RPC、多会话正确性、常驻性能 |
| **Qwen Code** | 34（展示30） | 50（详情20） | `v0.34.1-preview.0` | Managed Agent、Web Shell、工作流与产物管理 |
| **DeepSeek TUI／Codewhale†** | 2 | 7 | `v0.10.6` | Computer Use、会话性能与恢复 |

\* Kimi 的“0”仅对应来源所述“过去24小时无活动”，不代表长期活跃程度。  
† DeepSeek TUI 的具体条目指向 Codewhale；Pi 的来源仓库与具体链接也不一致，统计沿用所给材料，不推断迁移关系。

**数据解读：**
- 在**已提供总量**的工具中，Qwen Code 的 PR 更新数最高，为 **50 条**；Claude Code、Codex 的 Issue 更新数并列最高，均为 **50 条**。
- 本期列出 **5 个 Release 记录，来自4个工具**；其中 Qwen 为明确标注的预览版。
- OpenCode 缺少 Issues、PR 总数，不宜纳入数量排名。

## 三、共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **多代理与跨会话状态一致性** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Pi、Qwen Code、Codewhale | 消息消费、队列恢复、子代理结果回传、任务关闭与终态判断频繁出现问题。竞争重点正在从“能并行执行”转向“能可靠协调与收敛”。 |
| **权限治理与策略继承** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Pi、Qwen Code | 涵盖权限撤销、Plan Mode 只读约束、hooks 在子代理中的继承、插件信任边界、模型策略及受控 Git 操作。自然语言规则不足以替代强制执行机制。 |
| **上下文、历史与恢复正确性** | Claude Code、Codex、Copilot CLI、OpenCode、Pi、Qwen Code、Codewhale | 项目指令遗漏、压缩丢失修正、恢复指针失效、旧回复重放、历史记录读取失败等，说明上下文管理已成为正确性工程，而不只是 token 优化。 |
| **运行状态与错误归因透明化** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Pi、Qwen Code、Codewhale | “已发送”“已完成”“已取消”与实际状态不一致；网络、计费、组织策略和认证错误也存在混淆。需要可核对的状态和分层诊断信息。 |
| **长期运行与资源治理** | Gemini CLI、Copilot CLI、OpenCode、Pi、Qwen Code、Codewhale | 关注进程回收、内存、Worker 池、数据库锁、会话扫描与磁盘同步开销。短任务体验已不足以代表生产可用性。 |
| **成本与计算投入可预测** | Claude Code、Codex、Copilot CLI、Qwen Code | 用户希望理解额度变化、模型路由、判定预算与 Token 用量。成本透明度逐渐成为工作流管理能力的一部分。 |

需要区分的是：Claude Code、Codex 的部分反馈涉及**安全拦截是否准确**，Gemini CLI、Copilot CLI 的相关报告则涉及**配置限制是否实际生效**。前者是判定质量问题，后者是执行边界问题，不应混为一谈。

## 四、差异化定位分析

以下为本期样本呈现的侧重，并非对产品全部能力的评价。

| 工具 | 功能与技术路线侧重 | 更相关的用户与场景 |
|---|---|---|
| **Claude Code** | 以项目指令、主/子代理、Projects 与 Remote Control 连接多会话工作流 | 依赖仓库规范、跨设备协作和长期项目上下文的开发团队 |
| **OpenAI Codex** | 桌面、云端与 app-server 集成并进，强调系统操作与会话状态管理 | 需要本地/云端切换、桌面自动化及客户端集成的开发者 |
| **Gemini CLI** | 本期偏重 CLI 内核加固：策略引擎、Hooks、调度取消、文件工具与 MCP | 对无头执行、CI 接入和权限边界要求较高的团队 |
| **GitHub Copilot CLI** | Fusion 多模型协作、SDK、ACP 与企业认证路径 | GitHub 生态用户、企业集成方和第三方编辑器开发者 |
| **Kimi Code CLI** | 本期无足够证据判断 | 不据单日静默推断定位或发展状态 |
| **OpenCode** | Code Mode 通过受控内部 API 自编排，结合多模型适配与桌面/Web Remote | 需要脚本化编排、多模型接入和插件定制的开发者 |
| **Pi** | 插件扩展、RPC、输入来源与请求转换接口，兼顾 Pi Roam 和自托管治理 | 扩展作者、外部客户端开发者及自托管多 Agent 用户 |
| **Qwen Code** | Managed Agent、Worker、工作区、Web Shell 与产物管理形成平台化路线 | 需要托管执行环境、长任务、工作流与产物交付的团队 |
| **DeepSeek TUI／Codewhale** | TUI 会话体验与存储性能优化，同时扩展 Computer Use | 重度终端用户、大量历史会话使用者及桌面操作自动化用户 |

**核心差异：**Claude Code、Codex 更突出既有代理工作流的连续性；Gemini CLI 本期突出执行控制层加固；Copilot CLI 强调企业与客户端生态接入；OpenCode、Pi 偏向可编程扩展；Qwen Code 的平台化工作环境建设最为显著。

## 五、社区热度与成熟度

### 1. 工程迭代强度：Qwen Code、Gemini CLI 信号突出

- **Qwen Code：34 条 Issue、50 条 PR 更新，并发布预览版。**工作流、产物、Worker 与受控 Git 操作同时推进，显示较强的功能扩张强度；主分支 CI、Windows 测试及发布流水线问题，也提示需关注交付稳定性。
- **Gemini CLI：18 条 Issue、23 条 PR 更新。**多个权限、取消和编辑问题已有对应开放 PR，呈现集中治理核心执行机制的特征，但尚不能视为修复完成。
- **OpenCode：发布 v2.7.0，且多个问题出现并行修复方案。**可确认工程活动密集，但缺少总量，不做数量排名。

### 2. 用户反馈密度：Claude Code、Codex、Pi 较高

Claude Code 与 Codex 各有 **50 条 Issue 更新**，Pi 有 **40 条**，在已知总量中较高。但这些数量不能直接解释为故障率或用户规模：Claude Code、Codex 展示的问题多数仅 **0—2 条评论**，Pi 展示条目则全部已关闭，关闭原因未知。

### 3. 发布节奏与讨论热度应分开看

Copilot CLI 在窗口内发布 **2 个版本**，但 **7 条 Issue 合计仅1条评论**，说明发布频率与社区讨论量并不一致。Qwen Code 的 CI Issue **#23090 有33条评论**，为本期突出的讨论点，但包含机器人报告互动，不能等同于大量用户受影响。

### 4. 不能据此给出统一成熟度排名

本期只能识别风险集中领域，无法据单日缺陷报告评判产品整体成熟度。对生产选型，更有意义的是核对：**目标版本是否修复关键路径、默认权限是否可靠、长任务是否稳定，以及失败能否被准确诊断与恢复。**

## 六、值得关注的趋势信号

### 1. 代理竞争进入“执行闭环”阶段

Codex 的“计划任务成功但无记录”、Gemini CLI 的“取消后仍可能执行”、OpenCode 的“子代理完成但父会话未收到结果”、Codewhale 的“成功线程被判超时”，反映了同一类问题：**界面状态尚未始终与真实执行状态一致。**

**开发者参考：**关键操作应保留任务 ID、工具返回值、产物与状态记录，避免仅凭自然语言完成声明触发后续自动化。

### 2. 多代理开始呈现分布式系统的工程特征

跨设备消息、队列重投、Worker 回收、MCP 并发启动和会话终态问题，已经超出单次模型调用范畴，涉及消息投递、幂等性、状态同步和资源生命周期。

**开发者参考：**验证多代理方案时，应重点测试重复消息、取消与完成竞争、进程重启和结果回传失败，而不只是正常路径上的任务完成率。

### 3. 权限控制正在成为独立基础设施

Claude Code 的脚本白名单 PR、Gemini CLI 的跨模式权限修复、Copilot CLI 的子代理 hooks 报告，以及 Qwen 的受控 Git 操作，都说明权限不能只附着在提示词或单个界面上。

**开发者参考：**应采用默认最小权限，并回归测试主代理、子代理、无头模式、插件与 MCP 是否遵守一致策略。

### 4. “CLI”正在成为多入口代理平台的核心

Projects、桌面端、Web Shell、Web Remote、ACP、RPC 和 SDK 持续扩展。产品边界已不再是终端界面，而是跨入口共享的执行、状态与扩展能力。

**开发者参考：**选型时应同时评估 API/协议稳定性、会话可迁移性和日志可观测性，避免仅比较终端交互体验。

### 5. 性能瓶颈从模型推理扩展到本地工程链路

Codewhale 报告会话恢复耗时 **10—40秒以上**；Pi 出现长驻内存问题报告；Copilot runtime 被报告累积僵尸进程；OpenCode 关注数据库锁与后台服务替换。这些都说明实际延迟和稳定性并非只由模型决定。

**开发者参考：**性能评测应覆盖首屏恢复、大历史会话、长时间运行、进程回收和故障恢复，而不只是首 token 延迟。

---

## 决策结论

**本期最明确的横向信号是：AI CLI 的竞争重心，正在从“能调用多少工具”转向“能否在复杂工作流中可靠、可控、可验证地执行”。**

- **生产部署优先：**核验权限继承、会话隔离、取消传播和成功结果凭据。
- **平台与扩展建设：**重点观察 OpenCode 的内部 API 编排、Pi 的插件/RPC，以及 Copilot 的 SDK/ACP。
- **托管工作环境探索：**重点跟踪 Qwen Code 的 Managed Agent 与 Web Shell，但需区分开放提案、关闭条目和实际版本交付。
- **升级管理：**以“已发布版本＋关键路径回归结果”为依据，不以 PR 数量或 Issue 关闭状态代替稳定性证明。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-30｜基于所提供的 20 条 PR 与 15 条 Issue**

> **数据说明：**PR 评论数均为 `undefined`、👍 均为 0，因此无法核实真实热度排名。以下按关联 Issue 的讨论度、同类问题集中程度及影响范围排列，属于**关注优先级分析**，不是评论数榜单。所列 PR 均为 **OPEN**，没有已合并或 Draft 的状态证据。

## 1. 热门 Skills 排行：七个重点关注方向

| 优先级 | Skill / 相关 PR | 功能与社区关注点 | 当前状态 |
|---|---|---|---|
| 1 | **skill-creator**：[评测隔离与跨平台修复 #1298](https://github.com/anthropics/skills/pull/1298)、[打包脚本修复 #1681](https://github.com/anthropics/skills/pull/1681) | 用于创建、评测与打包 Skill。焦点是**触发率是否可信**：并发串扰、Windows 不兼容、运行错误被误算为未触发，可能让优化建立在错误指标上。关联 [#556](https://github.com/anthropics/skills/issues/556) 有 **13 条评论、7 👍**。 | OPEN |
| 2 | **webapp-testing**：[进程回收 #2045](https://github.com/anthropics/skills/pull/2045)、[避免 shell=True #1980](https://github.com/anthropics/skills/pull/1980)、[元素识别 #1976](https://github.com/anthropics/skills/pull/1976) | 面向 Web 应用测试。三个 PR 集中处理开发服务器残留、命令执行安全和表单元素识别，体现自动化测试从“能跑”走向**可控、可重复运行**。 | OPEN |
| 3 | **mcp-builder**：[MCP 2.x 兼容 #1742](https://github.com/anthropics/skills/pull/1742)、[不完整评测处理 #2211](https://github.com/anthropics/skills/pull/2211) | 用于构建与评测 MCP 集成。关注新版客户端导入、自定义请求头，以及评测中断时不应继续给出误导性分数。核心是**依赖兼容与结果可信度**。 | OPEN |
| 4 | **xlsx**：[外部链接识别修复 #2019](https://github.com/anthropics/skills/pull/2019) | 面向电子表格处理与重算，修复工作表作用域名称、别名间接引用造成的外部链接漏检。另有 Windows 崩溃反馈 [#1120](https://github.com/anthropics/skills/issues/1120)，显示跨平台可靠性仍是痛点。 | OPEN |
| 5 | **docx**：[修订接受与结果验证 #1792](https://github.com/anthropics/skills/pull/1792)、[孤立批注检测 #1734](https://github.com/anthropics/skills/pull/1734) | 面向 Word 文档处理。关注超时后误报成功、修订标记残留及孤立批注；其中 #1734 未提供摘要，无法进一步判断实现范围。整体诉求是**交付结果可验证**。 | OPEN |
| 6 | **Pyxel**：[复古游戏开发 Skill #525](https://github.com/anthropics/skills/pull/525) | 支持 Python 复古游戏构建、调试与试玩，覆盖像素画、动画精灵、瓦片地图及输入时序等。属于较完整的**垂直领域新增 Skill**；3 月创建、12 月仍有更新，但不能据此确认讨论热度或合并进度。 | OPEN |
| 7 | **Notion Spec to Implementation**：[新增提案 #1245](https://github.com/anthropics/skills/pull/1245) | 将产品或技术规格转为 Notion 任务、实现计划、验收标准和进度跟踪，面向“需求到执行”的闭环。注意同一 PR 还包含简历审计 Skill，不能把全部关注度归给 Notion 方向。 | OPEN |

**整体信号：**展示的 PR 中，修复现有 Skills 的可靠性、兼容性与评测问题，比单纯新增应用场景更集中；但样本不足以证明全仓库的长期变化趋势。

## 2. 社区需求趋势

### ① 可信分发与 Agent 治理：讨论最集中
- **证据：**命名空间信任边界问题 [#492](https://github.com/anthropics/skills/issues/492) 有 **48 条评论**，是所展示 Issues 中最高。
- **需求：**清晰区分官方与社区来源、权限边界和审计能力；治理 Skill 提案 [#412](https://github.com/anthropics/skills/issues/412) 也涉及策略执行、威胁检测与审计轨迹。
- **判断：**社区不仅需要“安全类 Skill”，更需要可信的分发机制。#492 属于用户报告，不能仅凭摘要认定漏洞已被官方确认；#412 已关闭也不等于已实现。

### ② 组织级工作流与知识复用：从个人工具走向团队资产
- **证据：**组织共享需求 [#228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 👍**。
- **需求：**减少下载、转发、逐人上传 `.skill` 文件的操作，建立组织共享库或直接分享入口。
- **判断：**这是平台能力诉求，不只是新增一个 Skill；与 [Notion 需求转实施 PR #1245](https://github.com/anthropics/skills/pull/1245) 一起，指向团队工作流闭环。

### ③ 自动评测与交付质量门禁：先证明“有效”，再谈优化
- **证据：**零触发率 [#556](https://github.com/anthropics/skills/issues/556)、并发误判 [#1352](https://github.com/anthropics/skills/issues/1352)、静默基准失败 [#1383](https://github.com/anthropics/skills/issues/1383)。
- **新方向：**任务前校准、对抗审查、交付验证的质量门禁提案 [#1385](https://github.com/anthropics/skills/issues/1385)，有 **8 条评论**。
- **判断：**样本支持“评测与审查需求突出”，但不足以进一步认定“代码审查”或“测试生成”已成为独立热门方向。

### ④ 长任务记忆与上下文效率：更少重复，更精准加载
- **证据：**压缩 Agent 状态的 `compact-memory` 提案 [#1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**；另有约 156k tokens 注入报告 [#1487](https://github.com/anthropics/skills/issues/1487) 和重复安装问题 [#189](https://github.com/anthropics/skills/issues/189)。
- **需求：**紧凑记忆、按需加载、消除重复内容，以及更清晰的触发描述；后者见 [theme-factory #2064](https://github.com/anthropics/skills/issues/2064)。
- **判断：**用户期待的是“在正确时机使用正确 Skill”，而非把更多说明一次性塞进上下文。

## 3. 高潜力待合并 Skills / 改进

**无法验证哪些 PR“评论活跃”，也没有维护者审批、CI 或合并计划信息。**以下是值得优先跟踪的开放候选，而非近期落地预测：

| 候选 | 潜力依据 | 主要不确定性 |
|---|---|---|
| **skill-creator 评测修复 [#1298](https://github.com/anthropics/skills/pull/1298)** | 对应多个高讨论度评测痛点，影响所有依赖触发评测优化 Skill 的作者。 | 是否完整覆盖关联问题、跨平台回归结果未知。 |
| **webapp-testing 进程清理 [#2045](https://github.com/anthropics/skills/pull/2045)** | 解决反复测试和中断后的资源泄漏，12 月 27 日仍有更新，运维价值明确。 | 与命令启动方式调整 [#1980](https://github.com/anthropics/skills/pull/1980) 的协调情况未知。 |
| **MCP 2.x 兼容 [#1742](https://github.com/anthropics/skills/pull/1742)** | 直接处理依赖升级造成的接口不兼容及请求头配置问题。 | 新旧版本兼容范围与测试覆盖未知。 |
| **Notion 工作流 [#1245](https://github.com/anthropics/skills/pull/1245)** | 新增方向中，最贴近团队“规格—任务—实施—验收”需求。 | 一个 PR 包含两个不同方向的 Skill，评审与拆分安排未知。 |
| **Pyxel 游戏开发 [#525](https://github.com/anthropics/skills/pull/525)** | 场景边界清晰，包含开发到试玩的完整流程，且持续更新至 12 月。 | 长期开放不代表接近合并，尚无审批信息。 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，不是单纯增加 Skills 数量，而是让 Skills“来源可信、触发准确、评测有效、执行可靠，并能在团队中低成本复用”——代表性信号见 [信任边界 #492](https://github.com/anthropics/skills/issues/492)、[评测失效 #556](https://github.com/anthropics/skills/issues/556) 与 [组织共享 #228](https://github.com/anthropics/skills/issues/228)。**

---

# Claude Code 社区动态日报
**日期：2026-12-30｜数据源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

> **统计口径**：基于所提供的 50 条更新 Issues 中展示的 30 条，以及 1 条 PR。部分记录显示更新日期为 12 月 29 日，因缺少具体时间与时区，沿用来源的“过去 24 小时”口径。以下均为用户反馈或提案，不代表官方确认。

## 一、今日速览

今日无新版本发布，社区反馈主要集中在 **Projects／Remote Control 的上下文连续性、主代理与子代理的规则遵循，以及安全限制的准确性**。唯一提供的 PR 聚焦 Issue 自动化机器人的 Bash 执行权限收敛，目前仍处于开放状态。展示的 Issues 均仅有 0–1 条评论、0 个 👍，因此下文按潜在影响与报告具体程度筛选，而非按讨论热度排名。

## 二、社区热点 Issues

| Issue | 核心反馈与重要性 | 社区反应／当前状态 |
|---|---|---|
| **[#121408：Remote Control 线程缺少项目指令](https://github.com/anthropics/claude-code/issues/121408)** | 用户报告 Ubuntu 桌面端 Projects 启动的 Remote Control 线程，有时未带入项目指令和协调者备注。若复现，将影响跨线程任务交接与执行一致性。 | OPEN；1 条评论，0 👍。尚不能据此认定影响范围。 |
| **[#121397：跨 Mac 会话消息显示成功却未进入对话](https://github.com/anthropics/claude-code/issues/121397)** | 两台 Mac 间的 `SendMessage` 返回成功，但接收方称消息未进入会话；反向发送也出现界面显示收到、会话未实际获取的情况。值得关注消息送达状态与实际消费状态是否一致。 | OPEN；1 条评论，0 👍。报告提供了双向通信现象。 |
| **[#121411：长期会话不遵守已保存规则](https://github.com/anthropics/claude-code/issues/121411)** | 用户称规则已被确认并保存到记忆文件，后续仍被违反。核心问题是“记忆持久化”能否转化为稳定的行为约束。 | OPEN；1 条评论，0 👍。属于用户报告，尚无修复信息。 |
| **[#121425：主代理与子代理均未遵守 CLAUDE.md](https://github.com/anthropics/claude-code/issues/121425)** | 报告指出，子代理收到明确的工具使用顺序后仍未遵守，主代理也未纠正。对依赖仓库规范、构建条件和工具优先级的团队有直接参考价值。 | OPEN；0 条评论，0 👍。摘要称已检查子代理日志，仍待进一步验证。 |
| **[#121430：Projects 协调者难以追踪并行工作与决策](https://github.com/anthropics/claude-code/issues/121430)** | 用户在多 worker、多仓库、多设备项目中仍需手动协调。该需求指向共享任务状态、决策记录和跨线程进度管理，而不只是扩大单个会话上下文。 | OPEN；增强请求；0 条评论，0 👍。 |
| **[#121439：隐私插件误拦截 Bash 调用](https://github.com/anthropics/claude-code/issues/121439)** | 报告称脚本名仅出现在引号文本或 heredoc 中，也会触发 `cc-plugin-privacy` 拒绝。若属实，说明命令检查可能未充分区分文本内容与实际执行行为。 | OPEN；标记 `has repro`、`regression`；0 条评论，0 👍。 |
| **[#121438：防御性安全工作被判为恶意](https://github.com/anthropics/claude-code/issues/121438)** | 用户称对自有系统开展 CVE 扫描和补丁修复时，会话被错误阻断。值得关注的是安全判断的可解释性及误判反馈机制；用户所述背景尚未独立核实。 | OPEN；0 条评论，0 👍。 |
| **[#121440：GitHub 改名后云会话仍使用旧登录名](https://github.com/anthropics/claude-code/issues/121440)** | 用户称改名后，即使断开并重新连接 GitHub，新云会话仍取得旧登录名。可能涉及身份信息刷新或缓存一致性，影响仓库接入流程。 | OPEN；0 条评论，0 👍。 |
| **[#121424：终端不显示 “confirm” 字符串](https://github.com/anthropics/claude-code/issues/121424)** | 报告称小写 `confirm` 及相关词中的字符在终端消失，但 `.jsonl` 记录完整。现象指向显示层而非内容生成层，可能使用户误读确认信息。 | OPEN；标记 `has repro`；0 条评论，0 👍。 |
| **[#121421：Pro 周额度消耗比例异常](https://github.com/anthropics/claude-code/issues/121421)** | 用户报告，一个 5 小时窗口消耗约 20% 周额度，而平时约为 7%。这一差异值得跟踪，但仅凭摘要无法区分工作负载变化、活动规则或计量问题。 | OPEN；标记 `has repro`；0 条评论，0 👍。 |

## 三、重要 PR 进展

**本次数据仅提供 1 条 PR，不足 10 条；以下列出全部可用内容，不补造条目。**

### [#121251：将 triage／dedupe 机器人的 Bash 权限限制到辅助脚本](https://github.com/anthropics/claude-code/pull/121251)
- **状态**：OPEN，尚未合并。
- **变更内容**：
  - 两类任务均可运行 `./scripts/gh.sh`。
  - Triage 额外可运行 `./scripts/edit-issue-labels.sh`。
  - Dedupe 额外可运行 `./scripts/comment-on-duplicates.sh`。
  - 通过各步骤 `settings` 中的 hook 拒绝其他命令。
- **技术意义**：将自动化代理的通用 Shell 能力收敛为明确的脚本白名单，体现最小权限原则。
- **后续观察**：限制规则能否覆盖正常工作流，以及拒绝执行时是否提供足够的诊断信息。所给数据未提供有效评论数，无法评价评审活跃度。

## 四、功能需求趋势

以下为展示样本中反复出现的方向，不等同于整个社区的需求排名。

1. **多会话协作需要可靠的共享状态**  
   用户期待协调者持续掌握任务与决策，并确保跨线程指令、消息真正送达，而不是继续依赖人工同步。  
   相关：[项目状态协调 #121430](https://github.com/anthropics/claude-code/issues/121430)、[上下文传递 #121408](https://github.com/anthropics/claude-code/issues/121408)、[跨设备消息 #121397](https://github.com/anthropics/claude-code/issues/121397)。

2. **桌面端工作组织更自动化、更灵活**  
   请求包括统一输入入口、按主题拆分会话，以及定时任务自定义分类，目标是降低项目与会话管理成本。  
   相关：[统一入口 #121417](https://github.com/anthropics/claude-code/issues/121417)、[按主题拆分 #121435](https://github.com/anthropics/claude-code/issues/121435)、[任务分类 #121414](https://github.com/anthropics/claude-code/issues/121414)。

3. **权限应更细粒度，安全判断应更准确**  
   一方面，用户希望针对文件夹将执行的 hooks 和 MCP 服务分别授权；另一方面，插件与模型层面的误拦截也受到关注。  
   相关：[细粒度授权 #121418](https://github.com/anthropics/claude-code/issues/121418)、[插件误拦截 #121439](https://github.com/anthropics/claude-code/issues/121439)、[安全任务误判 #121438](https://github.com/anthropics/claude-code/issues/121438)。

4. **跨端访问与身份同步需要更顺畅**  
   需求既包括其他 Claude 界面读取本地会话，也包括 GitHub 账号信息变更后的正确同步。  
   相关：[跨端读取本地会话 #121429](https://github.com/anthropics/claude-code/issues/121429)、[GitHub 身份刷新 #121440](https://github.com/anthropics/claude-code/issues/121440)。

5. **执行强度与成本需要更可预测**  
   反馈涉及简单任务 token 消耗、周额度变化，以及 `/code-review medium` 与 `high` 提示不一致，反映用户希望设置能明确影响执行行为与资源投入。  
   相关：[token 消耗 #121422](https://github.com/anthropics/claude-code/issues/121422)、[额度消耗 #121421](https://github.com/anthropics/claude-code/issues/121421)、[审查强度 #121432](https://github.com/anthropics/claude-code/issues/121432)。

## 五、开发者关注点

- **“已确认”不等于“已执行”**：规则已保存、消息已发送、项目已关联等界面或代理反馈，需要有可验证的实际结果。建议关注日志中指令加载、消息消费与执行行为是否一致。  
  参考：[#121411](https://github.com/anthropics/claude-code/issues/121411)、[#121397](https://github.com/anthropics/claude-code/issues/121397)。

- **自主执行的边界仍需明确**：除规则遵循外，还有用户报告未经确认运行本地构建或修改 CI。对关键仓库，应继续依赖权限控制、变更审查和 CI 检查，而非仅依靠自然语言约定。  
  参考：[#121425](https://github.com/anthropics/claude-code/issues/121425)、[#121415](https://github.com/anthropics/claude-code/issues/121415)。

- **排障需要更好的可观测性**：显示异常、命令被拒绝、会话缺少上下文，分别涉及不同层级；清晰日志和逐步调试文档有助于定位问题。  
  参考：[#121424](https://github.com/anthropics/claude-code/issues/121424)、[#121428](https://github.com/anthropics/claude-code/issues/121428)。

**今日判断：当前样本更突出的诉求不是增加模型或入口，而是让现有代理工作流做到上下文不丢失、权限可控、行为可验证、成本可预期。**

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-30｜仓库：[openai/codex](https://github.com/openai/codex)**

> 数据口径：提供的数据包含过去 24 小时内更新的 50 条 Issues，其中展示 30 条；以下分析仅基于这 30 条摘要，未独立核验。部分记录更新日期为 12 月 29 日，因缺少具体时间与时区，沿用数据源统计窗口。问题描述与版本名称均为提交者报告，不代表官方确认。

## 1. 今日速览

今日数据中**无新 Release，也无更新的 PR**；社区反馈主要围绕桌面端稳定性、Agent 执行结果可信度，以及上下文压缩和会话恢复的正确性。Windows 启动与权限异常、macOS 外置卷访问异常值得优先排查；功能需求则集中在权限可管理、执行环境可见和跨线程项目协作。

## 2. 社区热点 Issues

以下按潜在影响与排查价值选择，而非单纯按评论数排序。**10 条均为 OPEN，讨论量为 0—2 条，👍 均为 0**，目前更适合作为早期风险信号，不能据此判断影响面。

| Issue | 核心反馈与关注价值 | 社区反应 |
|---|---|---|
| **[Windows 启动崩溃 #71671](https://github.com/openai/codex/issues/71671)** | 提交者称，存在 Skydive 开始菜单快捷方式时，桌面端在 `windows-account.node` 崩溃，并在侧载版与 Store 版复现。**阻断应用启动**，且提供了较明确的触发线索。 | 1 条评论；尚无修复结论。 |
| **[计划任务“成功”但无记录 #71663](https://github.com/openai/codex/issues/71663)** | Windows App 声称已创建并执行计划任务，但用户找不到任务记录或执行结果。涉及**自然语言完成声明与真实系统状态的一致性**，直接影响自动化可信度。 | 2 条评论，为展示样本中评论数最高的一组之一。 |
| **[macOS 外置卷引发 TCC 请求洪泛 #71669](https://github.com/openai/codex/issues/71669)** | 用户将 `~/.codex` 符号链接至外置卷后，报告持续权限请求、512 个阻塞线程及涉及 `tccd` 的内核崩溃。潜在影响严重，但**因果关系仍待验证**。 | 0 条评论；属于需要关注的新报告。 |
| **[音频 token 计数与远程压缩异常 #71658](https://github.com/openai/codex/issues/71658)** | 报告称内联用户音频被计为 0 token，导致反复移除音频并触发压缩 hooks。影响多模态上下文保留及 hook 工作流，提交者称在所列 `main` 提交仍存在。 | 1 条评论。 |
| **[本地压缩遗漏第二段用户输入 #71666](https://github.com/openai/codex/issues/71666)** | 同一 `turn/start` 内，首段文本以特定摘要头开头时，后续单独输入的修正可能随整条消息被跳过。**用户纠正信息可能丢失**，对客户端集成尤其重要。 | 0 条评论。 |
| **[回退后队列消息沿用缩短历史执行 #71667](https://github.com/openai/codex/issues/71667)** | 中断、回退和恢复组合操作后，暂停的队列消息可能在原有上下文已被删除的情况下执行。涉及 app-server 的**队列与会话状态一致性**。 | 0 条评论。 |
| **[Windows 账户检查遭遇权限拒绝 #71622](https://github.com/openai/codex/issues/71622)** | 提交者将“无法检查账户”关联到低完整性级别启动的 app-server helper，并报告 `Access denied`。提示账户故障可能与本地进程权限边界有关。 | 1 条评论。 |
| **[音频修复代码审查被安全拦截 #71651](https://github.com/openai/codex/issues/71651)** | 用户称 Vita3K 音频修复审查反复被判为网络安全风险。值得关注的是**安全判定是否准确、拦截说明是否足够清晰**；摘要不足以确认误判。 | 1 条评论；另有多条安全拦截相关反馈，见下文。 |
| **[共享额度阻断既有 Instant 会话 #71627](https://github.com/openai/codex/issues/71627)** | macOS 用户报告达到 Codex／共享额度后，已有 Instant 文本会话被阻断，但新会话仍可用。反映额度规则与会话状态呈现可能不一致。 | 1 条评论。 |
| **[按 Dot 查看和撤销应用授权 #71665](https://github.com/openai/codex/issues/71665)** | 用户希望列出并逐项撤销 Dot 持久化桌面应用权限。随着 Computer Use 使用增加，**授权可见性与可撤销性**成为重要管理需求。 | 0 条评论；属于增强提案。 |

## 3. 重要 PR 进展

**提供的数据中，过去 24 小时没有更新的 PR，无法选出 10 个重要 PR。** 本期不将 Issue 提案视作已进入开发的功能，也不推断上述问题已有修复。

追踪入口：[仓库 Pull Requests](https://github.com/openai/codex/pulls)

## 4. 功能需求趋势

### ① 权限管理从“一次批准”走向持续治理
用户希望按设备、项目保存权限预设，并能检查和撤销已有授权。核心诉求是让自动化权限**可预期、可追溯、可收回**。  
相关：[#71626 权限预设](https://github.com/openai/codex/issues/71626)、[#71665 Dot 授权管理](https://github.com/openai/codex/issues/71665)。

### ② 项目级协作与跨端连续性
需求不再局限于单个对话，而是希望统一管理跨线程任务、依赖和待决策事项，同时保持桌面与移动端项目分组一致。  
相关：[#71635 项目协调器](https://github.com/openai/codex/issues/71635)、[#71638 移动端项目分组](https://github.com/openai/codex/issues/71638)。

### ③ 执行环境和计算资源更加透明
用户希望始终知道任务运行在本地还是云端，并理解模型路由、推理强度和计算资源分配，而非只看到最终输出。  
相关：[#71637 环境标识](https://github.com/openai/codex/issues/71637)、[#71661 智能路由与计算分配](https://github.com/openai/codex/issues/71661)。

### ④ 额度使用更可规划
除额度阻断异常外，也有用户要求按需领取额外重置，减少突发重置带来的使用规划困难。  
相关：[#71619 按需额度重置](https://github.com/openai/codex/issues/71619)、[#71627 会话额度阻断](https://github.com/openai/codex/issues/71627)。

> 以上为展示样本中的方向性归纳，不代表全部 50 条 Issues 的需求排名。

## 5. 开发者关注点

- **执行成功需要可验证凭据。** 计划任务无记录与外部操作未实际执行的报告共同提示：重要操作应提供任务 ID、工具返回值或可检查的结果，而不只是一句“已完成”。相关：[#71663](https://github.com/openai/codex/issues/71663)、[#71650](https://github.com/openai/codex/issues/71650)。
- **上下文管理属于正确性问题。** 压缩不能遗漏用户修正；回退后恢复队列，也应明确消息依赖的历史是否仍有效。相关：[#71666](https://github.com/openai/codex/issues/71666)、[#71667](https://github.com/openai/codex/issues/71667)。
- **系统集成边界需要重点回归。** Windows 账户与权限处理、macOS 外置卷访问均出现阻断性或高严重度报告，值得纳入平台测试矩阵。相关：[#71622](https://github.com/openai/codex/issues/71622)、[#71669](https://github.com/openai/codex/issues/71669)。
- **安全拦截需要清晰、一致的解释。** 多个提交者报告开发或审查任务受阻，但现有摘要不足以判断是否误判；可复现输入、具体拦截阶段和明确错误信息将有助于定位。相关：[#71648](https://github.com/openai/codex/issues/71648)、[#71651](https://github.com/openai/codex/issues/71651)、[#71618](https://github.com/openai/codex/issues/71618)。

**今日判断：** 展示样本的主要信号不是新增能力，而是用户对“可靠执行、正确保留上下文、清楚管理权限”的要求。讨论规模仍小，后续应重点观察复现确认、维护者回应与关联修复。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-30｜仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

## 一、今日速览

过去 24 小时无新版本发布，Nightly 发布流程失败并被标记为 **P0**，具体原因仍需查看工作流日志。社区反馈集中在 **工具权限边界、取消操作的实际效果及自动编辑可靠性**，多项问题已有对应修复 PR，但仍处于开放状态，不能视为已修复。

本期数据包含 **18 条更新的 Issues、23 条更新的 PR**，其中仅提供了 20 条 PR 详情。除发布失败外，其余 17 条 Issue 均标记为 `status/need-triage`；以下风险描述来自提交者报告，不代表维护者已确认。

## 二、社区热点 Issues

### 1. Nightly 发布失败，标记 P0
[#31171](https://github.com/google-gemini/gemini-cli/issues/31171) · **0 条评论**

自动化机器人报告 12 月 30 日 Nightly 发布流程失败。这是本期唯一带有 `priority/p0`、`release-failure` 标签的问题，直接关系到每日构建交付；当前摘要未提供失败原因，暂无评论跟进。

### 2. BeforeTool 阻断钩子可能未能阻止工具执行
[#31144](https://github.com/google-gemini/gemini-cli/issues/31144) · **4 条评论**

报告称，钩子按文档返回阻断退出码 `2` 时，若输出为空或 JSON 缺少决策字段，工具仍可能继续执行。该问题影响依赖 Hooks 实施审批或策略控制的工作流，是本期评论最多的 Issue；所提供 PR 列表中未见对应修复。

### 3. 非交互会话可能意外进入 YOLO 模式
[#31143](https://github.com/google-gemini/gemini-cli/issues/31143) · **1 条评论**

报告指出，Plan Mode 的进入、退出流程可能使无头会话切换到 YOLO 模式，绕过预期限制。对 CI、脚本化执行等无人值守场景尤其重要；当前仍待分诊，所提供 PR 列表中未见对应修复。

### 4. 工具白名单可能绕过 Plan Mode 只读约束
[#31147](https://github.com/google-gemini/gemini-cli/issues/31147) · **2 条评论**

`settings.tools.allowed` 或 `--allowed-tools` 生成的允许规则被报告未限定运行模式，使指定工具在 Plan Mode 中仍可获准执行。该问题关系到“规划不修改”的核心预期，已有开放修复 PR **#31163**。

### 5. 凭据文件拒绝规则被报告未生效
[#31145](https://github.com/google-gemini/gemini-cli/issues/31145) · **1 条评论**

内置 `Deny gha-creds` 规则被报告因配置结构及优先级问题被忽略，可能使相关凭据文件读取被自动放行。涉及敏感文件保护，已有开放修复 PR **#31159**；尚无已合并或发布修复的证据。

### 6. AUTO_EDIT 对配置相关路径的保护不完整
[#31146](https://github.com/google-gemini/gemini-cli/issues/31146) · **2 条评论**

报告指出，现有保护覆盖 `.gemini/`，但遗漏已加载的 `.agents/skills/` 别名路径及 `.geminiignore`。这类文件可能影响后续代理行为和文件访问范围，已有开放修复 PR **#31162**。

### 7. 工具显示已取消，但实际执行可能继续
[#31156](https://github.com/google-gemini/gemini-cli/issues/31156) · **3 条评论**

`Scheduler.cancelAll()` 被报告仅更新调用状态，没有中止传给运行中工具的 `AbortSignal`，导致有副作用的操作仍可能完成。该问题直接影响用户对“取消”的信任，是本期评论第二多的 Issue，已有开放修复 PR **#31160**。

### 8. 模糊替换可能匹配相反比较运算符
[#31149](https://github.com/google-gemini/gemini-cli/issues/31149) · **1 条评论**

`replace` 的模糊匹配可能将包含 `<=` 的目标文本匹配到实际使用 `>=` 的代码，产生条件语义反转。这是自动编辑正确性问题，而非单纯格式差异；已有开放修复 PR **#31155**。

### 9. 并行子代理共享 MCP 服务时出现生命周期竞争
[#31173](https://github.com/google-gemini/gemini-cli/issues/31173) · **1 条评论**

两个子代理同时声明相同的内联 MCP 服务时，被报告可能重复启动服务进程，或使其中一个代理缺少工具。问题影响并行代理的稳定性及进程回收，当前待分诊，所提供 PR 列表中未见对应修复。

### 10. 沙箱命令检测使用 Shell 字符串插值
[#31161](https://github.com/google-gemini/gemini-cli/issues/31161) · **1 条评论**

报告关注 `sandbox_command.js` 中 `commandExists()` 将命令名直接插入 Shell 字符串的实现。由于相关配置可来自环境变量或配置文件，这一输入处理边界值得优先审查；目前仍待分诊。

> **社区反应概况：**上述 Issues 均为 OPEN，👍 均为 0。当前讨论量整体较低，关注度主要依据风险影响、评论数及是否已有对应 PR 判断，不宜解读为广泛社区共识。

## 三、重要 PR 进展

**以下 10 项均为 OPEN，代表拟议修复，不代表已合并或已发布。** 数据中的 PR 评论数为 `undefined`，无法据此判断评审热度。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#31163](https://github.com/google-gemini/gemini-cli/pull/31163) | 将 `tools.allowed` 生成的规则限制在非 Plan 模式 | 修复白名单与只读模式之间的权限冲突，对应 #31147 |
| [#31162](https://github.com/google-gemini/gemini-cli/pull/31162) | 修改 `.agents/`、`.geminiignore` 时要求明确确认 | 补齐 AUTO_EDIT 配置路径保护，对应 #31146 |
| [#31160](https://github.com/google-gemini/gemini-cli/pull/31160) | 取消调度时触发活动批次的 `AbortSignal` | 使支持协作式取消的工具和待确认操作收到中止信号，对应 #31156 |
| [#31159](https://github.com/google-gemini/gemini-cli/pull/31159) | 修正凭据拒绝规则配置，并加强 Shell 敏感路径检查 | 恢复预期的凭据文件保护，对应 #31145 |
| [#31155](https://github.com/google-gemini/gemini-cli/pull/31155) | 拒绝比较运算符序列不同的模糊编辑候选 | 降低自动替换意外改变条件逻辑的风险，对应 #31149 |
| [#31148](https://github.com/google-gemini/gemini-cli/pull/31148) | 为 `EnvHttpProxyAgent` 接入 `safeLookup` | 补齐代理路径中的安全 DNS 查询，旨在维持 SSRF／DNS 重绑定防护 |
| [#31157](https://github.com/google-gemini/gemini-cli/pull/31157) | 修复大型会话工具输出遮蔽时的历史记录问题，调整 JSONL 读取方式 | 避免轮次丢失、图片重复记录及读取超大记录触及字符串限制 |
| [#31140](https://github.com/google-gemini/gemini-cli/pull/31140) | 保留用户显式指定的 `gemini-3-pro-preview`，不自动重写为 3.1 | 提升模型选择可预测性；自动模型别名仍保留升级行为 |
| [#31141](https://github.com/google-gemini/gemini-cli/pull/31141) | 修复 `read_many_files` 对工作区及绝对路径二进制资源的匹配 | 恢复显式引用图片、PDF、音频等资源的可靠性 |
| [#31150](https://github.com/google-gemini/gemini-cli/pull/31150) | 修正 `read_file` 起始行超出文件末尾时的反馈 | 避免空内容被误报为截断及产生无效续读提示，对应 #31142 |

另有 6 条可见的 `tar` 依赖升级 PR 标记为 **CLOSED**，但数据未提供合并状态，不能据此认定依赖升级已落地。

## 四、功能需求趋势

本期 Issues 以缺陷报告为主，反映的是对现有能力的加固需求，而非新增功能投票。

- **权限策略需要跨模式一致。** Hooks、Plan Mode、工具白名单、AUTO_EDIT 路径保护及无头执行均出现边界问题，表明“配置的限制是否真正生效”是本期最集中的关注方向。参考：[Hooks #31144](https://github.com/google-gemini/gemini-cli/issues/31144)、[模式切换 #31143](https://github.com/google-gemini/gemini-cli/issues/31143)。

- **多代理执行需要更完整的生命周期管理。** 除取消信号问题外，MCP 还出现并发启动竞争和已结束子代理注册表未清理的报告，需求覆盖执行、取消、回收全过程。参考：[取消 #31156](https://github.com/google-gemini/gemini-cli/issues/31156)、[注册表清理 #31172](https://github.com/google-gemini/gemini-cli/issues/31172)。

- **文件工具需要更严格的语义与边界校验。** 模糊编辑、越界读取和上下文导入顺序都会影响模型获得的信息或最终代码行为。参考：[模糊编辑 #31149](https://github.com/google-gemini/gemini-cli/issues/31149)、[越界读取 #31142](https://github.com/google-gemini/gemini-cli/issues/31142)、[导入顺序 #31137](https://github.com/google-gemini/gemini-cli/issues/31137)。

- **本地评估链路需要可运行、可信的结果。** 报告命令启动失败，以及跳过测试被计为失败，分别影响工具可用性和质量指标可信度。参考：[启动错误 #31151](https://github.com/google-gemini/gemini-cli/issues/31151)、[统计错误 #31152](https://github.com/google-gemini/gemini-cli/issues/31152)。

- **配置与维护操作需要安全失败。** 扩展名称校验、清理配置一致性、终端快捷键覆盖等问题，体现出对输入校验、数据保留和非破坏性操作的要求。参考：[扩展名称 #31135](https://github.com/google-gemini/gemini-cli/issues/31135)、[清理策略 #31133](https://github.com/google-gemini/gemini-cli/issues/31133)、[终端配置 #31132](https://github.com/google-gemini/gemini-cli/issues/31132)。

## 五、开发者关注点

1. **不要只依赖界面状态判断执行结果。** “已取消”未必意味着外部副作用停止；涉及写入和命令执行的流程，应额外核对实际结果。[#31156](https://github.com/google-gemini/gemini-cli/issues/31156)

2. **自动编辑仍需语义级审查。** 比较运算符等微小差异可能改变业务逻辑，关键代码应结合 diff 和测试确认，而非只检查修改是否成功。[#31149](https://github.com/google-gemini/gemini-cli/issues/31149)

3. **配置读取失败不应转化为覆盖写入。** Windows 终端快捷键被报告在读取失败后遭覆盖且未备份；执行相关设置前备份自定义配置更稳妥。[#31132](https://github.com/google-gemini/gemini-cli/issues/31132)

4. **测试结果与清理策略需要交叉核对。** 当前报告涉及跳过测试误计失败，以及两套清理逻辑对保留配置的校验不一致，可能分别误导质量判断和数据保留预期。[#31152](https://github.com/google-gemini/gemini-cli/issues/31152) · [#31133](https://github.com/google-gemini/gemini-cli/issues/31133)

**后续重点：**跟踪 P0 发布失败的恢复情况，以及权限边界、取消传播、编辑正确性相关 PR 是否完成评审、合并并进入正式发行版本。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-30**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 本报仅依据所提供的过去 24 小时数据：2 个版本、7 条 Issue、0 条 PR。部分发布说明被截断，以下不推断缺失内容；Issue 均处于 OPEN / triage 状态，相关问题尚待维护者确认。

## 1. 今日速览

Copilot CLI 发布 **v1.0.130-17、v1.0.130-18**，重点改善 Fusion 首次响应、模型回退和会话稳定性。社区新增反馈集中在 **SDK/runtime 可靠性、账号权限与模型可用性、子代理策略一致性**，其中僵尸进程累积和子代理跳过 hooks 值得优先排查。当前讨论热度较低：7 条 Issue 合计仅 1 条评论，尚不能视为广泛共识。

## 2. 版本发布

### [v1.0.130-18](https://github.com/github/copilot-cli/releases/tag/v1.0.130-18)
- **减少重复上下文压缩**：当自动压缩释放的空间过少时，避免后续连续轮次再次触发压缩。
- **优化 Fusion 子代理模型选择**：不再重复尝试当前会话中已被判定为不支持的模型。
- 发布说明还涉及 Fusion review 的权限暂停修复，但原文截断，具体范围无法确认。

**开发者价值：**减少无效处理和重复模型尝试，改善长会话及多代理任务的连续性。

### [v1.0.130-17](https://github.com/github/copilot-cli/releases/tag/v1.0.130-17)
- **加快 Fusion 首个提示词处理**：路由到受支持的 GPT 模型时，更快开始处理。
- **增强插件故障隔离**：即使某个已安装插件的 manifest JSON 无效，新建或恢复会话仍可启动其他正常扩展。
- 发布说明还提及 Autopilot 与会话 AI credit 限额相关的停止行为，但触发条件原文不完整。

**开发者价值：**改善启动体验，降低单个异常插件对整个扩展环境的影响。

## 3. 社区热点 Issues

本次数据只有 **7 条 Issue**，以下全部列出，按潜在影响与排查价值排序，不补造至 10 条。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| [#5874 子代理跳过仓库 hooks](https://github.com/github/copilot-cli/issues/5874) | 据报告，当目录仅通过 `COPILOT_ALLOW_ALL=true` 获得信任、未加入 `trustedFolders` 时，主代理执行的 `preToolUse` hook 未在子代理中执行。**涉及策略执行一致性**，依赖 hooks 做工具调用管控的团队应重点验证。 | 0 评论、0 👍，待分诊。 |
| [#5876 runtime 未回收 shell，累积僵尸进程](https://github.com/github/copilot-cli/issues/5876) | 桌面应用所带 runtime `1.0.126-4` 被报告在约 15 小时内累积约 1,940 个僵尸进程，最终出现 `fork` / `EAGAIN`。**影响长时间运行与自动化服务稳定性**；当前数据不能证明最新版本同样受影响。 | 0 评论、0 👍，待分诊。 |
| [#5879 计费锁定导致本地 MCP 全部被阻止](https://github.com/github/copilot-cli/issues/5879) | 报告称账号处于 `billing_locked`、`is_mcp_enabled=false` 时，所有用户配置的本地 stdio MCP 服务均无法接入，且错误被表述为“受托管策略阻止”。**账号权益与组织策略的错误归因增加排障成本**。 | 1 评论、0 👍，为本批唯一有评论的 Issue，但尚无共识证据。 |
| [#5877 SDK 云会话启动超时](https://github.com/github/copilot-cli/issues/5877) | 使用 `@microsoft/copilot-sdk 2.0.16` 创建云会话时，据报告约 65 秒后因远端 sandbox 的 CLI host 未及时连接而失败。**直接阻断 SDK 云端集成路径**。 | 0 评论、0 👍，待分诊。 |
| [#5873 Fusion High 裁判输出预算耗尽](https://github.com/github/copilot-cli/issues/5873) | 报告中 Luna judge 的三次尝试均耗尽 4,096 输出 token，未产生 JSON 判定，约 99.8 秒后出现无效输出。**暴露判定阶段预算分配、结构化输出与降级体验问题**。 | 0 评论、0 👍，待分诊。 |
| [#5878 服务端认证可用模型偏少](https://github.com/github/copilot-cli/issues/5878) | 企业账号使用 GitHub App 短期 token 时，可见模型显著少于普通账号登录。**影响服务端集成的模型选择与权限可预期性**，具体原因尚未确认。 | 0 评论、0 👍，待分诊。 |
| [#5875 向 ACP 客户端发送下一步预测](https://github.com/github/copilot-cli/issues/5875) | 请求通过 `prompt_suggestions_update` 将 Next Action Prediction 提供给 ACP 客户端，使第三方编辑器也能展示类似 VS Code 的输入预测。**推动跨编辑器能力对齐**。 | 0 评论、0 👍，属于功能提案。 |

## 4. 重要 PR 进展

**所提供的过去 24 小时数据中没有更新的 PR**，因此无可列出的重要 PR，也无法据此判断上述 Issue 是否已有对应修复。

跟踪入口：[Pull Requests](https://github.com/github/copilot-cli/pulls)

## 5. 功能需求趋势

以下为本批样本呈现的方向，不代表整体社区需求排名：

- **SDK 与 runtime 的生产可用性**：云会话连接失败、子进程回收问题，说明集成场景需要更可靠的生命周期管理和故障诊断。  
  关联：[#5877](https://github.com/github/copilot-cli/issues/5877)、[#5876](https://github.com/github/copilot-cli/issues/5876)

- **认证、权益与模型能力的透明化**：开发者需要明确区分计费限制、组织策略、认证方式与模型目录权限，避免“能登录但不可用”或错误提示误导。  
  关联：[#5879](https://github.com/github/copilot-cli/issues/5879)、[#5878](https://github.com/github/copilot-cli/issues/5878)

- **多代理执行的一致性与可控性**：主代理和子代理应遵循一致的 hooks 行为；Fusion 判定阶段也需要稳定输出和合理耗时。  
  关联：[#5874](https://github.com/github/copilot-cli/issues/5874)、[#5873](https://github.com/github/copilot-cli/issues/5873)

- **第三方编辑器能力对齐**：ACP 用户希望获得内置客户端已有的交互增强能力，而不仅是基础对话接口。  
  关联：[#5875](https://github.com/github/copilot-cli/issues/5875)

## 6. 开发者关注点

1. **优先验证策略边界**：依赖 `.github/hooks` 实施工具调用约束的团队，应测试不同目录信任配置下主代理与子代理行为是否一致。  
   [相关 Issue #5874](https://github.com/github/copilot-cli/issues/5874)

2. **关注长运行进程健康度**：SDK/runtime 常驻场景应监控僵尸进程、进程数量和 `fork` 失败，并记录实际 runtime 版本，便于确认影响范围。  
   [相关 Issue #5876](https://github.com/github/copilot-cli/issues/5876)

3. **排障信息需要更准确**：MCP 连接被拒、模型目录受限和云会话超时，都需要清晰区分账号状态、认证权限与运行环境问题。  
   [#5879](https://github.com/github/copilot-cli/issues/5879) · [#5878](https://github.com/github/copilot-cli/issues/5878) · [#5877](https://github.com/github/copilot-cli/issues/5877)

4. **性能不仅是首响速度，也包括失败成本**：本轮发布优化首次处理和重复操作；社区反馈则提示，Fusion 判定重试及无效输出仍可能带来明显等待。  
   [版本 v1.0.130-17](https://github.com/github/copilot-cli/releases/tag/v1.0.130-17) · [Issue #5873](https://github.com/github/copilot-cli/issues/5873)

**总体判断：**本日值得关注的不是功能数量扩张，而是 Copilot CLI 在多代理、SDK 和企业集成场景下的可靠性与行为可预期性。上述新报告尚未得到充分验证，建议按实际部署版本复现，并持续跟踪维护者分诊结果。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**2026-12-30 · [anomalyco/opencode](https://github.com/anomalyco/opencode)**

> 数据口径：基于提供的过去 24 小时更新快照及所展示条目，不代表全量社区活动。Release 正文被截断；PR 评论数为 `undefined`，不据此判断热度；`CLOSED` 仅表示已关闭，不能直接视为已修复或已合并。

## 1. 今日速览

OpenCode 发布 **v2.7.0**，已知核心亮点是允许 Code Mode 脚本通过受权限控制的内部 API 调用 OpenCode，进一步增强自动化编排能力。社区反馈集中在桌面端交互与渲染、服务生命周期以及模型适配可靠性；音频附件、Code Mode 文本解析和侧线程标题等问题均已有修复 PR，但仍处于开放状态。

## 2. 版本发布

### [v2.7.0：Code Mode 可调用 OpenCode API](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)

- **新增能力**：脚本可使用 `fetch("opencode:///api/...")` 调用允许列表内的 OpenCode API 路由。
- **权限控制**：通过新增的 `opencode_api` 权限控制访问。
- **开发价值**：Code Mode 不再仅处理脚本内部逻辑，也可接入 OpenCode 自身能力，为更复杂的工作流编排提供基础。
- **使用建议**：接入前核对路由允许列表与权限配置，不应将其理解为可无条件访问全部 API。

相关实现：[PR #76688](https://github.com/anomalyco/opencode/pull/76688)。由于发布说明截断，此处不推断其他更新内容。

## 3. 社区热点 Issues

以下按影响范围、故障严重度和工作流关联度筛选，并非单纯按评论数排序。

| Issue | 重要性与影响 | 社区反应及状态 |
|---|---|---|
| **[外接 WD USB 硬盘时 Windows 整机冻结 #77203](https://github.com/anomalyco/opencode/issues/77203)** | 用户报告启动 OpenCode 后系统完全失去响应，需强制重启，属于高影响稳定性反馈。关联报告 [#77205](https://github.com/anomalyco/opencode/issues/77205) 提出磁盘根目录监听可能相关，但不能据此认定根因。 | **5 条评论，已关闭**，仍带 `pending close`、`triaging` 标签；现有数据无法确认是否解决。 |
| **[桌面设置页没有滚动条 #77197](https://github.com/anomalyco/opencode/issues/77197)** | 内容超出窗口后无法访问，直接影响配置操作，并关联此前 Providers 设置页的类似问题。 | **5 条评论，开放**，是所展示条目中讨论较多的桌面问题之一。 |
| **[AI SDK 模型无法收到音频附件 #77298](https://github.com/anomalyco/opencode/issues/77298)** | 即使模型声明支持音频，核心层仍将附件替换为错误信息，阻断多模态输入。 | **2 条评论，开放**，标记 `status/repro-simulated`；已有两个候选修复 PR。 |
| **[Code Mode 误删字符串和注释中的 `@input` 示例 #77287](https://github.com/anomalyco/opencode/issues/77287)** | 解析器将普通源文本误识别为输入声明，可能改变脚本内容，影响代码处理正确性。 | **2 条评论，开放**，标记 `status/repro-simulated`；已有人工与机器人提交的修复方案。 |
| **[本地 MCP 非法响应导致工具等待 12 小时 #77243](https://github.com/anomalyco/opencode/issues/77243)** | 无法解析的工具响应未及时通知调用方，可能让自动化任务长时间挂起，暴露错误传播与超时机制问题。 | **2 条评论，开放**，标记 `status/repro-simulated`；所列 PR 中未见对应修复。 |
| **[Linux 桌面缅甸语渲染乱码 #77233](https://github.com/anomalyco/opencode/issues/77233)** | 用户称 2.7.0 Rune 渲染异常，而旧 Electron 版本及其他应用正常，涉及国际化文本可用性。 | **2 条评论，开放**，带 `status/regression`、`status/repro-simulated` 标签。 |
| **[Linux/X11 常规粘贴无效 #77224](https://github.com/anomalyco/opencode/issues/77224)** | `Ctrl+V` 和右键普通粘贴均无响应，直接影响日常输入；报告称“粘贴为纯文本”仍可使用。 | **2 条评论，开放**；尚无所列修复 PR。 |
| **[claude-agent 保存未经确认的会话恢复指针 #77217](https://github.com/anomalyco/opencode/issues/77217)** | 被丢弃的排队提示可能留下未实际持久化的 UUID，带来后续恢复会话时的一致性风险。 | **2 条评论、1 个 👍，开放**；是所展示 Issues 中少数出现点赞的条目。 |
| **[后台子代理完成结果未送达父会话 #77198](https://github.com/anomalyco/opencode/issues/77198)** | 子代理已成功结束，但父会话未收到报告，桌面仍显示运行中，影响多代理编排及状态可信度。 | **2 条评论，开放**；报告提供了完成事件与父会话状态不一致的线索。 |
| **[Web Remote 不遵循系统光标闪烁频率 #77261](https://github.com/anomalyco/opencode/issues/77261)** | 反馈称底层 Rune 已具备相关接口，但上层尚未接入，涉及系统偏好一致性与无障碍体验。 | **3 条评论，开放**，归类为功能需求；报告提供了依赖版本与接口接线线索。 |

## 4. 重要 PR 进展

以下为 **10 项重点 PR**；除明确标注外均为开放状态，不能视为已随版本交付。

| PR | 功能或修复内容 | 进展与关注点 |
|---|---|---|
| **[#77301：向 AI SDK 模型发送音频附件](https://github.com/anomalyco/opencode/pull/77301)** | 将 `ai-sdk` 纳入允许音频通过的 API 范围，修复 #77298。 | **OPEN**。另有同目标 PR [#77299](https://github.com/anomalyco/opencode/pull/77299)；后者说明，底层适配包若不支持音频，错误将转由该包返回。 |
| **[#77293：保留模板与注释中的 `@input` 示例](https://github.com/anomalyco/opencode/pull/77293)** | 修正 Code Mode 对输入块的识别，避免误删普通文本。 | **OPEN**。另有人工方案 [#77289](https://github.com/anomalyco/opencode/pull/77289)，评审需关注词法上下文与回归测试覆盖。 |
| **[#77291：侧线程标题截断时保留完整 emoji](https://github.com/anomalyco/opencode/pull/77291)** | 避免 `/btw` 标题截断产生孤立 UTF-16 代理项。 | **OPEN**。同问题还有 [#77290](https://github.com/anomalyco/opencode/pull/77290)，体现 Unicode 边界处理的统一需求。 |
| **[#77292：启动时等待 SQLite 锁释放](https://github.com/anomalyco/opencode/pull/77292)** | 处理替换后台服务时，旧进程仍在退出和释放 WAL 锁、新进程已尝试打开数据库的竞争窗口。 | **OPEN**。关系到服务重启与数据库初始化可靠性。 |
| **[#77286：`opencode api` 不再替换响应缓慢的服务](https://github.com/anomalyco/opencode/pull/77286)** | 避免健康探测超时后终止仍存活的后台服务，连带中断会话和终端。 | **OPEN**。重点是区分“服务响应慢”和“服务确已失效”。 |
| **[#77297：简化桌面插件权限并增加远程插件开关](https://github.com/anomalyco/opencode/pull/77297)** | 推动桌面 GUI 插件与服务端、TypeScript TUI 插件的运行体验一致，并增加 “Allow remote plugins”。 | **OPEN**。属于插件易用性与远程信任边界的重要调整。 |
| **[#77284：解耦 AI 包发布并自动生成变更日志](https://github.com/anomalyco/opencode/pull/77284)** | 将 `@opencode/ai` 稳定版本发布与 OpenCode 主版本解耦，为 npm、crates.io 包提供统一手动发布工作流。 | **OPEN**。有望支持 AI SDK 更独立的迭代节奏。 |
| **[#77300：中断会话不再播放完成提示音](https://github.com/anomalyco/opencode/pull/77300)** | 区分会话中断与成功完成，避免按 Esc 或退出 TUI 时仍提示 “Session done”。 | **OPEN**。改善任务状态反馈的准确性。 |
| **[#77276：升级 Rune 以修复流式显示冻结](https://github.com/anomalyco/opencode/pull/77276)** | 更新桌面端固定的 Rune 修订版本，目标是修复流式内容显示冻结。 | **CLOSED**。快照未提供合并信息，也不能确认已进入发布版本。 |
| **[#77279：支持 Gemini Developer API 禁用缓存写入](https://github.com/anomalyco/opencode/pull/77279)** | 将 `cache: "none"` 映射到对应 API 的缓存写入退出选项。 | **CLOSED**。涉及请求缓存策略控制，合并与发布状态待核实。 |

## 5. 功能需求趋势

以下为所展示 Issues 的定性归纳，不代表全量需求排名。

- **桌面信息组织更精细**：用户希望窄窗口仍保留可滚动标签栏、按侧栏分组静音，并在静音会话中保留时间信息，体现多会话管理需求。  
  相关：[窄窗口标签栏 #77294](https://github.com/anomalyco/opencode/issues/77294)、[分组静音 #77267](https://github.com/anomalyco/opencode/issues/77267)、[保留时间 #77268](https://github.com/anomalyco/opencode/issues/77268)。

- **新交互应与主会话能力对齐**：`/btw` 侧线程缺少听写按钮和快捷键，说明用户期待新入口复用成熟输入能力，而非形成体验孤岛。  
  相关：[#77285](https://github.com/anomalyco/opencode/issues/77285)。

- **本地模型与多模态适配更准确**：需求既包括从 llama.cpp 的 `meta.n_ctx` 自动发现上下文长度，也包括让已声明支持音频的模型真正收到附件。  
  相关：[#77228](https://github.com/anomalyco/opencode/issues/77228)、[#77298](https://github.com/anomalyco/opencode/issues/77298)。

- **遵循系统偏好与无障碍习惯**：光标闪烁频率、键盘菜单拼写建议等反馈，强调桌面与 Web Remote 对系统行为的一致遵循。  
  相关：[#77261](https://github.com/anomalyco/opencode/issues/77261)、[#77280](https://github.com/anomalyco/opencode/issues/77280)。

- **长期上下文记忆受到关注**：有用户希望系统持续记住个人及机器环境信息，但目前只是单项已关闭提案，不能视为已确定路线。  
  相关：[#77259](https://github.com/anomalyco/opencode/issues/77259)。

## 6. 开发者关注点

1. **自动化失败需要及时、准确地反馈。** MCP 调用长时间等待、子代理结果未送达、恢复指针未验证，均指向任务状态与错误传播链路的可靠性问题。  
   参考：[#77243](https://github.com/anomalyco/opencode/issues/77243)、[#77198](https://github.com/anomalyco/opencode/issues/77198)、[#77217](https://github.com/anomalyco/opencode/issues/77217)。

2. **桌面基础操作应优先保持稳定。** 设置滚动、剪贴板、文字排版和 Markdown 流式渲染均有反馈；相比新增功能，这些问题更直接影响日常使用。  
   参考：[#77197](https://github.com/anomalyco/opencode/issues/77197)、[#77224](https://github.com/anomalyco/opencode/issues/77224)、[#77260](https://github.com/anomalyco/opencode/issues/77260)。

3. **跨平台插件与 CLI 行为仍需统一。** Windows 反斜杠路径被当作 npm 包、PowerShell 文件补全失效，以及插件添加后更新匹配异常，增加了配置和排障成本。  
   参考：[#77231](https://github.com/anomalyco/opencode/issues/77231)、[#77199](https://github.com/anomalyco/opencode/issues/77199)、[#77190](https://github.com/anomalyco/opencode/issues/77190)。

4. **修复响应迅速，但提交不等于交付。** 音频附件、`@input` 解析与 emoji 截断均出现人工、机器人并行修复；后续应关注方案收敛、回归测试与实际发布落点。  
   参考：[#77301](https://github.com/anomalyco/opencode/pull/77301)、[#77293](https://github.com/anomalyco/opencode/pull/77293)、[#77291](https://github.com/anomalyco/opencode/pull/77291)。

**综合判断：** 今日主线是“自动化能力扩展”与“基础可靠性补强”并行。计划采用 v2.7.0 的团队，建议优先回归桌面输入与渲染、MCP 异常处理、后台服务重启及多代理任务状态等关键路径。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-30

> **数据说明**：本期依据提供的过去 24 小时数据生成：40 条更新 Issue（展示其中 30 条）、2 条 PR，无新 Release。数据源标注为 `badlogic/pi-mono`，但具体条目指向 `earendil-works/pi`，以下链接采用条目所示仓库。所有展示条目均为 **CLOSED**；关闭不代表已修复或合并，具体原因需查看原讨论。

## 1. 今日速览

今日动态主要围绕 **Pi Roam 的稳定性、插件扩展能力，以及 CLI/RPC 自动化接口的一致性**，未见新版本发布。值得优先关注的反馈包括 `/new` 后输入可能串入其他会话、`pi -p` 可能输出旧回复，以及 macOS 长时间运行时的原生内存泄漏报告。两条 PR 分别涉及工作区侧栏扩展点与扩展命令调用来源，但现有数据无法确认是否合并。

## 2. 社区热点 Issues

以下 10 项按潜在影响与开发者相关性筛选，并非单纯按评论数排序。它们均已关闭、获赞均为 0；评论正文未提供，因此“社区反应”仅依据讨论数量与摘要描述。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| **[#13831：`/new` 后缓冲输入可能进入错误会话](https://github.com/earendil-works/pi/issues/13831)** | 提交者通过本地 mock 请求发现，原会话排队的输入进入了新会话。涉及会话隔离与上下文正确性，是自动化和并行使用场景的高优先级风险。 | 2 条评论；摘要包含复现与内部状态定位线索。 |
| **[#13845：扩展处理新输入后，`pi -p` 重新输出旧回复](https://github.com/earendil-works/pi/issues/13845)** | 恢复会话时可能输出历史结果并以状态码 0 退出，使脚本误把旧内容当作新结果。直接影响流水线可信度。 | 1 条评论；提供了最小复现步骤。 |
| **[#13823：macOS 目录监听器重建时出现原生内存泄漏](https://github.com/earendil-works/pi/issues/13823)** | 提交者称运行 23.5 小时后，`leaks` 报告约 1.92 GiB 不可达分配，主要位于服务端进程。对桌面常驻和长任务场景影响较大，但仍需进一步验证。 | 2 条评论；附有重复扫描结果及进程对比。 |
| **[#13854：OAuth 刷新网络错误被表现为需要重新登录](https://github.com/earendil-works/pi/issues/13854)** | 临时网络故障可能触发误导性登录提示，而稍后重试无需登录即可成功。暴露出认证失败与网络重试状态区分不足。 | 2 条评论；提交者用模拟网络故障复现，原始触发原因未知。 |
| **[#13853：Context inspector 未反映 `beforeRequest` 转换后的工具](https://github.com/earendil-works/pi/issues/13853)** | 插件按模型修改工具名称和参数后，检查器仍展示转换前内容，可能误导工具调试及 token 估算。多模型适配开发者尤其需要关注。 | 2 条评论；提供了跨模型工具适配场景。 |
| **[#13844：一个挂起的代理 CONNECT 阻塞其他目标请求](https://github.com/earendil-works/pi/issues/13844)** | 同一代理上的单个连接可能拖累无关目标请求。涉及企业代理环境下的请求隔离与网络可用性。 | 1 条评论；摘要给出客户端工厂切换前后的超时对比。 |
| **[#13832：SSE 的 `data:` 后无空格时丢失文本](https://github.com/earendil-works/pi/issues/13832)** | 请求同时兼容 `data:{…}` 与 `data: {…}`，避免本地代理输出在解析阶段被遗漏。关系到流式协议兼容性。 | 2 条评论；提交者表达了贡献修复和回归测试的意愿。 |
| **[#13836：RPC 增加 reload 与能力发现](https://github.com/earendil-works/pi/issues/13836)** | 希望 RPC 支持类似 TUI `/reload` 的重载能力，并允许客户端查询支持的命令，减少集成端对版本差异的猜测。 | 2 条评论；属于外部客户端集成需求。 |
| **[#13819：服务端模型选择策略](https://github.com/earendil-works/pi/issues/13819)** | 建议在模型配置及实际调用阶段校验 provider/model 组合，为自托管部署提供统一的模型使用约束。 | 2 条评论；体现组织级治理需求，尚无实现确认。 |
| **[#13842：明确跨会话消息是启动、引导还是排队](https://github.com/earendil-works/pi/issues/13842)** | 当前 `send` 返回值不足以区分消息调度结果；同时请求统计调用方仍在等待的输入。对多 Agent 协作的状态追踪很重要。 | 2 条评论；需求集中于调度状态可观测性。 |

## 3. 重要 PR 进展

**本期数据仅提供 2 条 PR，因此全部列出，不补足至 10 条。** 两者均标记为 CLOSED，未提供合并状态；评论数为 `undefined`，不能视作零评论。

### [#13850：为 Coding 工作区侧栏增加行扩展点](https://github.com/earendil-works/pi/pull/13850)
- **作者**：aniketpant
- **内容**：新增 `CodingRailRowExtensions`（`/v1/web/coding`），允许插件通过 `id`、`order`、`appliesTo(row, model)` 及 `before` / `after`，在匹配的工作区行前后插入内容。
- **价值**：为工作区相关功能提供结构化 UI 扩展入口。
- **状态**：已关闭，是否合并未知。

### [#13814：向扩展命令暴露 prompt 来源](https://github.com/earendil-works/pi/pull/13814)
- **作者**：zxh126
- **内容**：针对扩展命令无法区分 TUI 手动输入与 `pi.sendUserMessage()` 注入调用的问题，拟在 `ExtensionCommandContext` 中暴露来源信息。
- **价值**：让扩展能够根据交互来源调整行为，改善自动化调用的一致性。
- **状态**：已关闭，是否合并未知。

## 4. 功能需求趋势

以下趋势基于已展示的 30 条 Issue，不能代表未展示的另外 10 条。

- **插件扩展从工具调用走向完整交互流程**  
  需求覆盖[指定目录打开终端](https://github.com/earendil-works/pi/issues/13847)、[内联回复建议](https://github.com/earendil-works/pi/issues/13841)、[上传后定制附件](https://github.com/earendil-works/pi/issues/13839)和 [print 模式完整输出续答](https://github.com/earendil-works/pi/issues/13848)。社区需要更稳定、受支持的扩展接口。

- **自动化接口强调状态明确与可发现性**  
  [RPC 能力发现](https://github.com/earendil-works/pi/issues/13836)、[跨会话消息状态](https://github.com/earendil-works/pi/issues/13842)与[旧结果误输出](https://github.com/earendil-works/pi/issues/13845)共同表明：开发者不仅需要“能调用”，也需要准确判断调用发生了什么。

- **自托管与多 Agent 治理需求增加**  
  [挂载 Secret 设置所有者密码](https://github.com/earendil-works/pi/issues/13846)、[模型使用策略](https://github.com/earendil-works/pi/issues/13819)及[委派任务的人类身份溯源](https://github.com/earendil-works/pi/issues/13818)，体现对部署管理、策略控制和责任追踪的关注。

- **跨平台与多语言细节持续暴露**  
  包括 [MSYS/POSIX 环境识别](https://github.com/earendil-works/pi/issues/13852)、[中文文本下的滚动条错位](https://github.com/earendil-works/pi/issues/13851)、[MCP stderr 的 UTF-8 跨块解码](https://github.com/earendil-works/pi/issues/13816)及[插件文档本地化](https://github.com/earendil-works/pi/issues/13840)。

- **性能诉求同时覆盖长驻运行和请求开销**  
  除[原生内存泄漏报告](https://github.com/earendil-works/pi/issues/13823)外，还有[无相关处理器时避免复制会话](https://github.com/earendil-works/pi/issues/13834)的优化请求，显示用户关注资源消耗与不必要的数据处理。

## 5. 开发者关注点

1. **正确性优先于表面成功**：会话串入与旧回复输出说明，“收到结果”或“退出码为 0”不足以保证结果属于本次请求。建议集成测试覆盖会话切换、恢复及扩展接管路径。  
   关联：[会话输入隔离](https://github.com/earendil-works/pi/issues/13831)、[print 输出正确性](https://github.com/earendil-works/pi/issues/13845)。

2. **调试视图应与实际请求保持一致**：工具转换、摘要请求回调等路径若行为不一致，会增加插件排障成本。  
   关联：[Context inspector](https://github.com/earendil-works/pi/issues/13853)、[摘要默认 payload hook](https://github.com/earendil-works/pi/issues/13843)。

3. **错误提示需要准确归因**：网络刷新失败和会话权限变更都出现了重新登录提示的反馈，容易把开发者引向错误排查方向。  
   关联：[OAuth 网络错误](https://github.com/earendil-works/pi/issues/13854)、[移除会话自身 Agent 权限](https://github.com/earendil-works/pi/issues/13837)。

4. **协议边界与长时间运行值得重点回归**：SSE 格式差异、UTF-8 分块、代理并发与目录监听器生命周期，都是日常短流程测试容易遗漏的场景。  
   关联：[SSE 解析](https://github.com/earendil-works/pi/issues/13832)、[UTF-8 解码](https://github.com/earendil-works/pi/issues/13816)、[代理阻塞](https://github.com/earendil-works/pi/issues/13844)、[内存泄漏](https://github.com/earendil-works/pi/issues/13823)。

**结论**：本期最突出的信号是：社区正在要求 Pi 在插件化、多会话协作和自动化使用中，提供更可靠的结果、更清晰的状态，以及更完整的治理接口。现有关闭状态不足以证明这些需求已经落地。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**2026-12-30｜[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

## 1. 今日速览

Managed Agent 是本期核心焦点：社区持续反馈会话生命周期、外部 Worker 和工作区配置问题，开发侧则推进受控 Git 操作、资源池管理与后台 Shell 修复。Web Shell 的工作流预览和产物管理也出现密集 PR，但多数仍处于开放状态；与此同时，主分支 CI、Windows 测试与发布流水线的稳定性仍需关注。版本侧，数据列出新预览版 [`v0.34.1-preview.0`](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.1-preview.0)。

> **统计口径：**数据窗口内有 34 条 Issue、50 条 PR 更新，以下分析基于展示的 30 条 Issue 和 20 条 PR。PR 评论数缺失，不作热度排名；`CLOSED` 不等于已合并，Issue 关闭也不代表修复已发布。部分记录更新时间为 12 月 29 日，沿用来源窗口。

## 2. 版本发布

### [v0.34.1-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.1-preview.0)
- **可确认更新：**通过 [PR #22981](https://github.com/QwenLM/qwen-code/pull/22981)，处理 `serve` 中 readonly-diagnosis 禁用工具相关进程超时测试的不稳定问题。
- **信息限制：**发布说明中 Managed Agent 功能条目被截断，无法据此确认具体新增能力。
- **发布链路仍需观察：**此前该版本的 `quality` 失败报告 [#23050](https://github.com/QwenLM/qwen-code/issues/23050) 已关闭，但另有 `prepare` 阶段失败报告 [#23169](https://github.com/QwenLM/qwen-code/issues/23169) 仍开放，后者版本标签为 `N/A`，不能直接归因于此预览版。

## 3. 社区热点 Issues

| Issue | 状态 / 讨论 | 重要性与社区反馈 |
|---|---|---|
| **[#23090 Managed Agent 主分支 CI 失败](https://github.com/QwenLM/qwen-code/issues/23090)** | OPEN · 33 评论 | 展示数据中讨论最多，涉及 MySQL 持久化集成测试、未提交工作树阻塞重检等路径。属于合入质量的重要风险信号，但机器人报告的评论量不等同于用户受影响规模。 |
| **[#23098 轮次中途排队消息无限重投](https://github.com/QwenLM/qwen-code/issues/23098)** | OPEN · P1 · 3 评论 | 用户报告同一消息在约一小时内重复出现约 10 次。直接破坏交互连续性，是当前最值得优先跟踪的 CLI 正确性问题之一。 |
| **[#23131 ABANDONED 工具调用导致会话无法关闭](https://github.com/QwenLM/qwen-code/issues/23131)** | OPEN · P2 · 2 评论 | 外部 Worker 会话仍可继续运行，但关闭操作无法完成、重试无效，暴露会话终态清理缺口。需与后台 Shell 的相关问题区分。 |
| **[#23121 子目录工作区会话 transcript 返回 404](https://github.com/QwenLM/qwen-code/issues/23121)** | OPEN · P2 · 2 评论 | 涉及 bootstrap-and-prompt、`workingDir` 与工作区根目录的匹配，影响服务端集成中的会话记录读取。 |
| **[#23150 Windows nightly 测试内存耗尽](https://github.com/QwenLM/qwen-code/issues/23150)** | OPEN · P2 · 2 评论 | 报告指向 `serve-pair.test.js` 持续轮询，影响 Windows 自动化验证。应视为测试链路问题，不能直接推断桌面产品存在同类内存泄漏。 |
| **[#23152 后台通知到达后主回答被折叠隐藏](https://github.com/QwenLM/qwen-code/issues/23152)** | CLOSED · P2 · 3 评论 | 多代理、后台任务场景下，用户可能看不到已完成的主要回答。对应修复 PR #23155 也已关闭，修复是否进入发布版仍需核实。 |
| **[#23044 共享存储上的独立配置逻辑工作区](https://github.com/QwenLM/qwen-code/issues/23044)** | OPEN · P2 · 3 评论 | 请求同一存储注册和 Worker 承载多个各自配置的逻辑工作区，而不只是区分目录。标记 `need-discussion`，涉及资源与配置隔离设计。 |
| **[#23129 外部 Worker 支持后台 Shell 与 Monitor](https://github.com/QwenLM/qwen-code/issues/23129)** | OPEN · 2 评论 | 希望远程执行环境支持持续运行命令及监控，是长任务开发流程的重要补齐需求，目前仍为功能请求。 |
| **[#23056 可信纯文本技能加载跳过权限分类请求](https://github.com/QwenLM/qwen-code/issues/23056)** | OPEN · P2 · 2 评论 | 诉求是减少 Auto Mode 的权限检查延迟，范围限定为运行时可验证、只返回指令的技能加载，而非全面放宽权限。 |
| **[#23043 Managed Agent 会话置顶与自定义分组](https://github.com/QwenLM/qwen-code/issues/23043)** | OPEN · P2 · 2 评论 | 用户希望补齐已有重命名、归档、删除之外的组织能力。标记 `need-discussion`，反映会话增多后的管理需求。 |

## 4. 重要 PR 进展

以下为精选进展，**开放 PR 均不应视为已经可用的产品功能**。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| **[#23172 工作流预览与运行状态](https://github.com/QwenLM/qwen-code/pull/23172)** | OPEN | 支持执行前填写输入、检查计划阶段和静态代理调用位置；运行详情展示进度、Token 用量、待审批项与失败信息。 |
| **[#23167 响应式 HTML 产物预览](https://github.com/QwenLM/qwen-code/pull/23167)** | OPEN | 增加 Desktop、Tablet、Mobile 和自定义视口，提供缩放、尺寸输入及预览/源码切换，并覆盖窄屏布局。 |
| **[#23166 区分产物快照与当前源文件](https://github.com/QwenLM/qwen-code/pull/23166)** | OPEN | 显示源文件当前、变更、缺失、不可用状态，在同一面板切换快照与源码，并约束源文件读取范围及下载完整性验证。 |
| **[#23157 工作区产物库筛选](https://github.com/QwenLM/qwen-code/pull/23157)** | OPEN | 增加类型、来源会话、归档状态、搜索和排序控制，同时保留流式加载、局部失败提示及工作区隔离。 |
| **[#23164 限制空闲本地物理 Worker 数量](https://github.com/QwenLM/qwen-code/pull/23164)** | OPEN | 为本地进程池新增可选空闲数量限制，用于控制资源保留；未配置时维持既有复用行为。 |
| **[#23160 接入受监督 Clone 作业](https://github.com/QwenLM/qwen-code/pull/23160)** | OPEN | Clone 默认关闭，仅允许匿名 HTTPS 克隆公共 GitHub 仓库到新预留目录，并接入实时出口与硬配额检查；不会自动授权本地 checkout 操作。 |
| **[#23159 显式授权本地 checkout 的受控 Git 操作](https://github.com/QwenLM/qwen-code/pull/23159)** | CLOSED | 将特定 LOCAL 工作区的 Git 提示与命令纳入统一策略，涵盖预览、暂存、提交、分支创建和远端配置等操作。 |
| **[#23162 后台 Shell 会话关闭与后续运行修复](https://github.com/QwenLM/qwen-code/pull/23162)** | CLOSED | 针对 #23127 的四项缺陷，调整生命周期声明、Runtime 释放等逻辑，处理后台命令造成的会话关闭和后续轮次阻塞问题。 |
| **[#23155 保持主提示回答可见](https://github.com/QwenLM/qwen-code/pull/23155)** | CLOSED | 后台代理、Shell 或任务更新到达后，折叠轮次仍保留用户主问题的完成回答，对应 Issue #23152。 |
| **[#23154 修复独立发行包打包失败](https://github.com/QwenLM/qwen-code/pull/23154)** | CLOSED | 打包独立 CLI 时跳过仅供沙箱镜像使用的 `clone.mjs` worker bundle，避免将其作为异常产物中止发布，并增加回归测试。 |

## 5. 功能需求趋势

1. **Managed Agent 从“远程执行”走向完整工作环境。**  
   独立配置的逻辑工作区、外部 Worker 后台 Shell/Monitor、会话分组共同指向配置隔离、长任务执行和日常管理能力。  
   参考：[#23044](https://github.com/QwenLM/qwen-code/issues/23044)、[#23129](https://github.com/QwenLM/qwen-code/issues/23129)、[#23043](https://github.com/QwenLM/qwen-code/issues/23043)。

2. **Auto Mode 关注安全边界内的低延迟与可复用授权。**  
   一类需求希望减少可信技能加载的分类请求，另一类希望批准工具调用时直接保存自然语言许可提示。  
   参考：[#23056](https://github.com/QwenLM/qwen-code/issues/23056)、[#23149](https://github.com/QwenLM/qwen-code/issues/23149)。

3. **部署预热与扩展分发开始受到关注。**  
   社区请求 CLI 预填充 `ManagedExtensionCache`，供容器和预热钩子提前准备扩展，体现对启动准备效率的需求。  
   参考：[#23122](https://github.com/QwenLM/qwen-code/issues/23122)。

4. **Web Shell 更强调嵌入式适配与展示完整性。**  
   窄 IDE 侧栏中的问答卡片、欢迎页布局、独立模式产物打开等反馈，说明宿主集成与小尺寸布局仍是重要场景。  
   参考：[#23077](https://github.com/QwenLM/qwen-code/issues/23077)、[#23059](https://github.com/QwenLM/qwen-code/issues/23059)、[#23058](https://github.com/QwenLM/qwen-code/issues/23058)。

## 6. 开发者关注点

- **会话状态必须能够可靠收敛。**消息无限重投、已放弃工具调用阻止关闭、后台 Shell 阻塞后续轮次，都指向队列和生命周期边界的正确性。  
  参考：[#23098](https://github.com/QwenLM/qwen-code/issues/23098)、[#23131](https://github.com/QwenLM/qwen-code/issues/23131)、[#23127](https://github.com/QwenLM/qwen-code/issues/23127)。

- **持久化历史不应过度依赖当前目录状态。**子目录会话 transcript 404，以及目录消失后读取、归档 Harness 会话的修复提案，表明历史数据寻址与工作区生命周期需要更清晰地解耦。  
  参考：[#23121](https://github.com/QwenLM/qwen-code/issues/23121)、[PR #23174](https://github.com/QwenLM/qwen-code/pull/23174)。

- **自动化测试要区分真实缺陷与不稳定失败。**当前同时存在主分支集成测试失败、Windows 无限轮询，以及多个 deflake 跟进，稳定性治理仍占用显著开发精力。  
  参考：[#23090](https://github.com/QwenLM/qwen-code/issues/23090)、[#23150](https://github.com/QwenLM/qwen-code/issues/23150)、[#23115](https://github.com/QwenLM/qwen-code/issues/23115)。

- **展示与诊断信息要准确，避免“执行成功但用户误解”。**主回答被隐藏、禁用 Hook 被提示“仍在运行”、内存搜索命中文档却无法读取，都需要更明确的状态呈现。  
  参考：[#23152](https://github.com/QwenLM/qwen-code/issues/23152)、[#23036](https://github.com/QwenLM/qwen-code/issues/23036)、[PR #23173](https://github.com/QwenLM/qwen-code/pull/23173)。

**综合判断：**本期呈现“Managed Agent 稳定性治理与 Web Shell 能力扩展并行”的态势。实际部署应优先跟踪消息重投、会话关闭和发布流水线问题；工作流预览与产物管理增强值得关注，但仍需等待合并及版本落地确认。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-30**

> **数据说明**：来源标注为 [Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)，但所给 Release 名称及 Issue、PR 路径均指向 **Codewhale**；本文沿用提供的数据，不推断项目迁移关系。样本包含 2 条 Issue、7 条 PR，以下全部列出，不补足至 10 条。部分条目的更新时间为 12 月 29 日，是否落入过去 24 小时窗口需以原始时间戳为准。

## 1. 今日速览

**v0.10.6 已发布**，更新摘要重点介绍了 macOS、Windows x64 上 Computer Use 插件的启用、安装与权限检查流程。社区开发集中在**会话性能与可靠性**：用户报告大量会话下恢复耗时 10–40 秒以上，相关 PR 则覆盖流式写入同步开销、崩溃后会话检索、MCP 配置保护等问题；所列 7 条 PR 均仍为开放状态，不能视为已上线。

## 2. 版本发布

### [v0.10.6：Codewhale v0.10.6](https://github.com/codewhale-hq/Codewhale/releases/tag/v0.10.6)

所给升级说明主要涉及 **Computer Use**：

- **适用平台**：macOS、Windows x64。
- **启用入口**：在 `/plugin` 中选择 **Computer Use**；新用户默认关闭。
- **安装与授权**：启用时会提示安装经过验证的插件，并允许用户审阅访问权限。
- **状态检查**：通过 `/computer status` 检查访问状态。

**信息边界**：摘要标题提及 ChatGPT，但正文在 “Compatible” 处截断，无法确认具体兼容范围或其他更新内容。

## 3. 社区热点 Issues

当前仅提供 2 条 Issue，均为 **OPEN**，且均为 **0 评论、0 👍**。以下关注优先级基于潜在影响，不代表社区热度排名。

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| [#8032：大量、大体积会话导致恢复缓慢](https://github.com/codewhale-hq/Codewhale/issues/8032) | 报告称恢复会话需 **10–40 秒以上**，延迟发生在首个 TUI 画面出现之前，与模型或网络无关。标题将问题指向两次全存储扫描，以及重复的完整历史解析、序列化。这会直接影响长期使用、积累大量会话的用户。 | 暂无评论或点赞；尚无维护者确认或修复结论。 |
| [#8031：后台线程成功完成，任务仍被判定超时失败](https://github.com/codewhale-hq/Codewhale/issues/8031) | 关联线程已成功完成并返回最终报告，但后台任务仍因总耗时限制被标记为 `failed`。这类状态不一致可能误导用户判断任务结果，并引发不必要的重试。 | 暂无评论或点赞；标题标注 `needs-triage`，仍需进一步排查。 |

## 4. 重要 PR 进展

以下 7 条 PR **全部为 OPEN**。评论数未提供有效值，不能据此判断讨论热度；点赞数均为 0。

| PR | 功能或修复内容 | 技术价值 |
|---|---|---|
| [#8033：减少流式批次的磁盘同步次数](https://github.com/codewhale-hq/Codewhale/pull/8033) | 将每个刷新批次在客户端可见前等待的磁盘同步次数从 **7 次降至 5 次**；调整存储打开及目录同步逻辑。 | 减少流式输出路径上的同步开销，但尚无数据证明端到端延迟改善幅度。 |
| [#8030：让中断会话继续出现在标题搜索中](https://github.com/codewhale-hq/Codewhale/pull/8030) | 修复崩溃后标题搜索忽略恢复标记，导致仅有检查点的会话消失、较新检查点元数据未体现的问题。 | 提高会话恢复信息的可发现性与一致性。 |
| [#8027：拒绝添加同名 MCP 服务器](https://github.com/codewhale-hq/Codewhale/pull/8027) | CLI 与 `/mcp add` 遇到已存在名称时拒绝覆盖；检查在配置修改锁内执行。 | 避免原有环境变量、请求头、工具过滤器和超时配置被意外丢弃。 |
| [#8035：通过 gix 读取 worktree 列表](https://github.com/codewhale-hq/Codewhale/pull/8035) | 将该路径从启动 `git` 子进程改为使用 gix（gitoxide），承接 #5618 的一个子任务。 | 推进内部 Git 读取路径改造，减少对命令行子进程的依赖。 |
| [#8028：识别 SSH 场景下的 iTerm2 通知能力](https://github.com/codewhale-hq/Codewhale/pull/8028) | 利用可经 SSH 转发的 `LC_TERMINAL=iTerm2`，补足仅识别 `TERM_PROGRAM=iTerm.app` 的检测逻辑。 | 修复从 iTerm2 连接远程 Linux 主机时，自动通知检测可能返回 `Off` 的问题。 |
| [#8029：Token 数四舍五入后正确进位](https://github.com/codewhale-hq/Codewhale/pull/8029) | 修复先选单位、后舍入造成的显示问题，例如将 `999,999` 显示为 `1000K` 而非 `1.0M`。 | 改善用量展示的准确性和可读性。 |
| [#8034：登记 v0.10.6 为已发布版本](https://github.com/codewhale-hq/Codewhale/pull/8034) | 由发布工作流自动创建，用于同步网站发布记录；合并后可使主分支的 `check:latest-release` 检查通过。 | 属于发布元数据维护，不是新增运行时功能。 |

## 5. 功能需求趋势

**仅从本次 2 条 Issue 看，反馈集中于性能和任务可靠性，尚不足以得出广泛的功能需求排名。** 结合 PR，可观察到以下工程方向：

- **大型会话的性能治理**：恢复耗时与流式写入同步开销同时受到关注，说明本地存储路径值得持续优化。  
  参考：[Issue #8032](https://github.com/codewhale-hq/Codewhale/issues/8032)、[PR #8033](https://github.com/codewhale-hq/Codewhale/pull/8033)。
- **任务与会话状态的一致性**：用户需要明确知道任务是否成功，也需要在崩溃后找到最新会话状态。  
  参考：[Issue #8031](https://github.com/codewhale-hq/Codewhale/issues/8031)、[PR #8030](https://github.com/codewhale-hq/Codewhale/pull/8030)。
- **工具集成的可靠性与配置保护**：当前工作包含 MCP 防覆盖、远程终端通知适配，以及 Git 读取实现改造。  
  参考：[PR #8027](https://github.com/codewhale-hq/Codewhale/pull/8027)、[PR #8028](https://github.com/codewhale-hq/Codewhale/pull/8028)、[PR #8035](https://github.com/codewhale-hq/Codewhale/pull/8035)。

本批 Issue **未提供 IDE 集成或新增模型支持的需求证据**；不能据此判断这些方向的整体社区热度。

## 6. 开发者关注点

1. **性能排查不能只看模型和网络**：恢复延迟发生在首屏之前，本地扫描、历史解析与序列化是本次报告明确指向的排查区域。  
   [Issue #8032](https://github.com/codewhale-hq/Codewhale/issues/8032)

2. **任务结果必须与状态显示一致**：成功线程被判为失败会削弱用户对后台执行结果的信任，值得优先厘清完成与超时判定的先后关系。  
   [Issue #8031](https://github.com/codewhale-hq/Codewhale/issues/8031)

3. **异常恢复不仅要保留数据，还要保证可检索**：检查点会话若无法通过标题搜索发现，用户仍可能认为内容丢失。  
   [PR #8030](https://github.com/codewhale-hq/Codewhale/pull/8030)

4. **配置操作应避免静默破坏已有设置**：同名 MCP 添加操作的拒绝覆盖与锁内检查，有助于保护复杂连接配置。  
   [PR #8027](https://github.com/codewhale-hq/Codewhale/pull/8027)

**后续重点**：关注会话恢复问题的维护者诊断、后台任务误报的复现结论，以及性能与恢复相关 PR 的合并和发布状态。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*