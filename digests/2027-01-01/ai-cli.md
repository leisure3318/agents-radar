# AI CLI 工具社区动态日报 2027-01-01

> 生成时间: 2027-01-01 02:22 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向分析报告
**日期：2027-01-01｜基于所提供的社区动态摘要**

> **口径说明：**本报告未独立核验仓库信息。Issue、PR 数指统计窗口内更新的条目，不等于当日新建量；部分工具仅提供展示样本，不能直接比较总量。开放 PR 不代表已交付，关闭条目也不等于已修复或合并。

## 1. 生态全景

AI CLI 工具的竞争焦点正从“接入哪些模型、增加哪些工具”转向**代理工作流是否可靠、可控、可恢复**。长会话性能、任务取消与重试、权限边界和费用透明度，成为多个社区共同反馈的问题。产品形态也在超出终端：远程设备、桌面与移动入口、多工作区和团队协作，推动 CLI 向代理运行与编排基础设施延伸。当前样本中的工程投入明显偏向可靠性和行为一致性，但单日数据不足以据此判断各工具的整体质量或市场地位。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues | 更新 PR | Release 情况 | 今日活动特征 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示 30 | 0 | 无 | 命令执行、权限与费用边界、会话恢复 |
| **OpenAI Codex** | 50，展示 30 | 0 | 无 | 额度透明度、安全拦截反馈、长会话性能 |
| **Gemini CLI** | 5 | 14 | 1 个 Nightly | 安全配置、取消语义、输出保真、重试 |
| **GitHub Copilot CLI** | 5 | 0 | 3 个版本 | 安装与内存优化、MCP、远程会话自动化 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所给窗口无活动 |
| **OpenCode** | 展示 30，总量未提供 | 展示 20，总量未提供 | 无 | 内容持久化、设备连接、自动化与插件 |
| **Pi** | 26 | 3 | 无 | Roam 稳定性、项目数据安全、插件扩展 |
| **Qwen Code** | 26 | 50，展示 20 | 无；另有 Nightly 发布失败报告 | 双引擎迁移、CI、Managed Agent、团队权限 |
| **DeepSeek TUI*** | 0 | 13 | 无 | CI 与安装准备、异步会话隔离、引擎性能 |

**数据边界：**
- Pi 的来源标为 `badlogic/pi-mono`，条目实际指向 `earendil-works/pi`；DeepSeek TUI 的 PR 实际指向 `codewhale-hq/Codewhale`。两者仓库归属需进一步核实。
- Gemini Nightly 比较区间两端提交后缀相同，不能认定本次构建包含新代码。
- “无更新 PR”只代表本次数据窗口，不代表项目没有内部开发或其他渠道活动。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与信号 |
|---|---|---|
| **长任务与长会话可靠性** | Claude Code、Codex、OpenCode、Gemini、Qwen | 长会话崩溃、历史分页卡顿、查询成本增长、子代理重试循环、后台任务无法正常结束 |
| **权限与授权语义清晰** | Claude Code、Gemini、Copilot、Qwen、Pi | 付费操作是否越权、Hook 阻断是否生效、确认前内容是否可见、工作区与会话权限如何区分 |
| **可诊断、可恢复的任务状态** | Codex、Copilot、Pi、OpenCode、Qwen | “已接受”不等于已执行、“已连接”不等于可用；需要明确错误分类、实时状态和恢复入口 |
| **远程与多工作区编排** | Claude Code、Copilot、OpenCode、Qwen、Pi | 跨项目通信、无 TUI 远程控制、设备配对、Worker 复用、多客户端一致性 |
| **插件与 MCP 行为一致性** | Claude Code、Copilot、OpenCode、Pi | 云端工具缺失、环境变量热更新、插件覆盖优先级、事件字段契约、原生技能复用 |
| **内容与上下文完整性** | OpenCode、Gemini、Pi、Qwen | 上传失败不丢输入、附件可靠持久化、序列化不丢值、排队消息一致、截断响应正确续写 |
| **成本与资源可观测性** | Claude Code、Codex；其他工具亦有资源优化投入 | 前两者集中讨论额度与计量解释；其他工具更多关注内存、文件监听、扫描和 CI 开销 |

其中，**费用透明度**在 Claude Code 和 Codex 中最突出；**同一 assistant turn 内续写**则同时出现在 OpenCode 与 Qwen 的需求中，体现自托管模型场景对协议适配的关注。

## 4. 差异化定位分析

以下是依据本期动态呈现的侧重，并非对产品能力的完整定义。

| 工具 | 功能与技术侧重 | 更相关的目标用户 |
|---|---|---|
| **Claude Code** | CLI、IDE、Cowork、云端 Projects 等多入口协同，重点考验跨环境工具与权限一致性 | 多项目重度用户、跨本地与云端工作的开发团队 |
| **Codex** | 本地与云端任务执行、App/IDE/CLI 会话连续性，以及用量和错误状态解释 | 需要长任务执行、云端环境和客户端集成的开发者 |
| **Gemini CLI** | 工具执行链路、安全配置、队列取消、搜索回退与序列化等底层正确性 | 重视可配置性、扩展能力和执行语义的开发者 |
| **Copilot CLI** | CLI 产品化交付、会话时间线、MCP 配置更新和远程非交互操作 | 希望将交互式助手纳入脚本与远程工作流的团队 |
| **OpenCode** | 多模型兼容、桌面与设备连接、插件 API 和自动化能力 | 多模型用户、插件作者、需要跨设备工作流的团队 |
| **Pi** | 插件与原生技能融合、RPC/MCP 宿主集成、Roam 多客户端体验 | 高度定制代理工作流的开发者与宿主应用作者 |
| **Qwen Code** | Legacy/Next 双引擎迁移、Managed Agent、Worker 与团队权限治理 | 需要可回退升级、自托管适配和团队代理运营的用户 |
| **DeepSeek TUI*** | 样本体现 Rust 引擎优化、TUI 模块化、IDE 异步状态及发布工程 | 关注终端体验、性能与 IDE 集成的用户；需先核实仓库归属 |
| **Kimi Code CLI** | 本期无活动信息，无法据此判断 | 不作推断 |

一个明显分野是：部分工具正在完善**面向个人开发者的交互产品**，另一些则加速建设**面向团队和自动化系统的代理运行平台**。两条路线正在交汇，但对权限、持久化和调度的要求不同。

## 5. 社区热度与成熟度

### 活跃度需要分维度观察

- **工程变更量：Qwen Code 最突出。** 在已明确提供总数的工具中，其 50 条更新 PR 最高，且横跨引擎迁移、团队权限、备份和运行可靠性。OpenCode 的 20 条展示 PR 也覆盖多个方向，但不能作为全量排名依据。
- **版本交付：Copilot CLI 最密集。** 本期发布 3 个版本，包含具体优化和修复；Gemini 发布 1 个 Nightly，但新增代码情况不明。
- **反馈量：Claude Code 与 Codex 较高。** 两者均有 50 条更新 Issue，但只展示 30 条，且不能据此推断活跃用户规模。
- **修复链路可追踪性：Gemini 较清晰。** 5 个 Issue 中，3 个具体缺陷已有对应开放修复 PR；是否最终交付仍需跟踪。
- **讨论热度总体有限。** Codex 可见样本最高 6 条评论，OpenCode 为 5 条，Pi 为 4 条；Qwen 的 70 条评论出现在机器人 CI 报告中，不能与普通用户讨论直接类比。

### 成熟度应看“闭环”，而非只看数量

本期能够看到配置热更新、审计、失败回退、兼容迁移和资源优化等成熟工程议题；同时，数据丢失、隐式付费、取消失效和跨会话污染等报告也暴露了高影响边界风险。

因此，**PR 多说明工程活动密集，不必然说明更稳定；Issue 多也不必然说明质量更差**。快速迭代信号在 Qwen、OpenCode、Gemini，以及归属待核实的 Codewhale 样本中较明显；Copilot 则表现为较密集的版本交付。

## 6. 值得关注的趋势信号

### ① 代理竞争开始进入“执行契约”阶段
用户期待的不只是正确回答，而是“取消就停止、配置就生效、授权不越界、失败可恢复”。

**参考价值：**选型时应加入取消、重试上限、授权范围和异常恢复测试，而不只比较代码生成效果。

### ② 长会话正在成为独立的系统工程问题
Codex 历史分页、OpenCode 历史查询与长期会话退化、Claude Code 长会话界面错误，说明瓶颈不仅在模型上下文长度，也在客户端数据结构、存储和渲染。

**参考价值：**用真实项目规模测试历史检索、压缩、恢复和模型切换；短会话演示不足以代表长期体验。

### ③ CLI 正在成为跨设备代理的控制入口
Copilot 的远程非交互需求、OpenCode 的设备配对、Qwen 的 Worker 复用，都指向更广泛的任务编排。

**参考价值：**团队应提前评估非交互 API、身份认证、工作区隔离、任务状态与审计，而不仅是终端 UI。

### ④ 成本治理正在从“额度展示”升级为“执行可追溯”
Claude Code 与 Codex 的反馈表明，单一百分比难以解释模型、缓存、外部服务和后台执行带来的消耗。

**参考价值：**优先选择可导出执行记录、区分费用来源并支持预算约束的工作流；不能仅凭耗时或本地 Token 估算认定计量错误。

### ⑤ 多模型支持进入协议与生命周期适配阶段
截断续写、后台模型配置继承、错误映射、Unicode 编辑匹配等问题，说明“能调用”距离“能可靠完成任务”仍有差距。

**参考价值：**多模型选型应验证工具调用、续写、限流恢复及多语言编辑，而非只核对模型列表。

### ⑥ 数据完整性正成为生产使用的底线
Pi 的更新误重置报告、OpenCode 的输入和附件丢失、Gemini 的序列化丢值，涉及不同层级，但共同说明：静默丢失可能比显式报错更难发现。

**参考价值：**生产部署前，应验证项目备份、输入保留、附件持久化、日志完整性与回滚机制。

---

**决策结论：**现阶段不宜用单日活跃度给工具做综合排名。对技术决策者，更有效的评估框架是：**任务完成率、授权与成本可控性、长会话性能、内容持久性，以及自动化接口的确定性**。这些能力比单纯的功能数量，更能预测 AI CLI 在真实开发流程中的长期价值。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2027-01-01｜基于所提供的 20 条 PR、15 条 Issue**

> **数据口径：**所展示 PR 的评论数均为 `undefined`、👍均为 0，因此无法验证其热度排名，也无法认定哪些 PR“评论活跃”。以下按关联 Issue 的讨论量、问题集中度及近期更新情况，整理重点关注名单，**不代表真实评论榜**。所有展示 PR 均标记为 **OPEN**，未提供草稿或合并信息。

## 1. 热门 Skills 排行：7 个重点关注对象

| Skill / PR | 功能与社区关注点 | 当前状态 |
|---|---|---|
| **1. skill-creator** · [PR #1298](https://github.com/anthropics/skills/pull/1298) | 用于创建、评估和优化 Skill。焦点是**触发评估是否可信**：并行任务相互干扰、Windows 子进程处理、运行失败被误判为“不触发”。相关 [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) 分别有 **13、6、5 条评论**，是样本中问题最集中的工具链之一。 | **OPEN**；9 月 16 日更新 |
| **2. webapp-testing** · [PR #2045](https://github.com/anthropics/skills/pull/2045) | 支持 Web 应用测试。关注点集中在**测试环境生命周期、安全与元素识别**：清理孤儿开发服务器、避免 `shell=True` 风险，以及正确识别表单元素。另见 [PR #1980](https://github.com/anthropics/skills/pull/1980)、[PR #1976](https://github.com/anthropics/skills/pull/1976)。 | 均 **OPEN**；#2045 于 12 月 27 日更新 |
| **3. mcp-builder** · [PR #1742](https://github.com/anthropics/skills/pull/1742) | 用于构建 MCP 服务及开展评估。重点是 **MCP 2.x 兼容性、自定义 HTTP 请求头及评估结果可靠性**；[PR #2211](https://github.com/anthropics/skills/pull/2211) 还提议将未完成评估明确报告为不完整，而非打分或崩溃。 | 均 **OPEN**；#2211 于 12 月 30 日更新 |
| **4. xlsx** · [PR #2019](https://github.com/anthropics/skills/pull/2019) | 处理电子表格及公式重算。关注点是**外部链接风险检测漏报**，尤其是工作表级名称及间接引用；Windows 兼容问题也获得反馈，见 [Issue #1120](https://github.com/anthropics/skills/issues/1120)，**5 条评论**。 | **OPEN**；12 月 26 日更新 |
| **5. docx** · [PR #1792](https://github.com/anthropics/skills/pull/1792) | 处理 Word 文档及修订。核心诉求是**避免“假成功”**：LibreOffice 超时应报错，并检查输出是否仍有修订标记。另有孤立批注检测提案 [PR #1734](https://github.com/anthropics/skills/pull/1734)。 | 均 **OPEN**；#1792 于 11 月 1 日更新 |
| **6. pdf** · [PR #2212](https://github.com/anthropics/skills/pull/2212) | 提取 PDF 可填写表单字段。修复控件位于 `/Kids` 子节点时漏掉文本或选择字段的问题，体现对**复杂文档结构支持与提取完整性**的需求。 | **OPEN**；12 月 30 日更新 |
| **7. pyxel** · [PR #525](https://github.com/anthropics/skills/pull/525) | 新增 Python 复古游戏开发 Skill，覆盖构建、调试、试玩，以及像素画、精灵、地图和输入时序等。代表从通用工具向**垂直创作工作流**扩展的方向；现有数据不足以判断讨论热度。 | **OPEN**；12 月 13 日更新 |

**总体判断：**这批可见 PR 的突出信号不是单纯增加 Skill 数量，而是修复既有 Skills 的兼容性、评估准确性与执行可靠性。

## 2. 社区需求趋势

### ① 安全治理与可信分发：讨论量最高
[Issue #492](https://github.com/anthropics/skills/issues/492) 有 **48 条评论、3 个赞**，是所展示 Issues 中评论最多的一条。其报告社区 Skill 使用 `anthropic/` 命名空间可能造成官方身份混淆。

**需求方向：**来源标识、权限边界、分发治理与可审计性。相关的 Agent 治理 Skill 提案 [#412](https://github.com/anthropics/skills/issues/412) 已关闭，但不能据此认定功能已交付。

### ② 组织级共享与团队复用：明确的产品需求
[Issue #228](https://github.com/anthropics/skills/issues/228) 获得 **17 条评论、8 个赞**，希望用组织共享库或直接链接替代下载、转发、手动上传。

**需求方向：**团队 Skill 分发与集中管理。这首先是平台能力诉求，不宜简单归类为“新增一个 Skill”。

### ③ 评估自动化与质量门禁：从“会运行”转向“可验证”
[Issue #556](https://github.com/anthropics/skills/issues/556)（**13 条评论**）、[#1352](https://github.com/anthropics/skills/issues/1352)（**6 条**）和 [#1383](https://github.com/anthropics/skills/issues/1383)（**5 条**）集中质疑触发测试与基准结果的准确性。

同时，[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385)（**8 条评论**）提出任务前校准、对抗审查、交付验证。

**需求方向：**可靠评估、自动审查、结果验证；现有证据对这些方向的支持，强于对“测试代码生成”的支持。

### ④ 长任务记忆与上下文效率：新 Skill 的清晰机会
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，希望用紧凑表示减少 Agent 状态记录的上下文开销。另有 [#1487](https://github.com/anthropics/skills/issues/1487) 报告超大上下文注入，[#189](https://github.com/anthropics/skills/issues/189) 反馈重复安装导致重复 Skill。

**需求方向：**紧凑记忆、按需加载、去重与长任务状态管理。

### ⑤ 文档与业务流程自动化：已有提交，但热度证据有限
[PR #1245](https://github.com/anthropics/skills/pull/1245) 提出将 Notion 规格转成实施任务；[PR #1703](https://github.com/anthropics/skills/pull/1703) 提出 Markdown 转视频与配音工作流。

**需求方向：**把文档转成可执行任务或可交付内容。不过，这两项主要由 PR 体现，不能据此断言是 Issues 中最受期待的方向。

## 3. 高潜力待合并 Skills / 改进

**无法确认“评论活跃”或“近期将合并”**；以下以需求关联度、修复价值和最近更新作为观察依据。

| 候选 PR | 值得跟踪的理由 | 合并前应关注 |
|---|---|---|
| [**#1298 — skill-creator 评估隔离与跨平台修复**](https://github.com/anthropics/skills/pull/1298) | 与多条触发评估投诉高度相关，影响 Skill 优化结果是否可信。 | 并行隔离、Windows 支持、错误分类是否有回归测试。 |
| [**#2211 — MCP 不完整评估处理**](https://github.com/anthropics/skills/pull/2211) | 12 月 30 日仍有更新，直接改善评估可信度。 | 摘要明确仅覆盖部分问题，不能视为完整解决 #2201。 |
| [**#2045 — Web 测试服务器清理**](https://github.com/anthropics/skills/pull/2045) | 12 月 27 日更新，针对反复运行、超时或中断后的资源泄漏。 | 正常退出、超时、中断场景及不同系统的清理行为。 |
| [**#2214 — Web Artifacts 依赖兼容修复**](https://github.com/anthropics/skills/pull/2214) | 12 月 31 日更新，针对依赖跨主版本升级导致的接口不兼容。 | 新建项目可用性及版本约束策略。 |
| [**#525 — Pyxel 游戏开发 Skill**](https://github.com/anthropics/skills/pull/525) | 新增 Skill 中功能范围较完整，且 12 月仍有更新。 | 安装、运行、调试与试玩流程能否端到端复现。 |

其中，**#1298 是需求关联最强的基础工具链候选；#525 是值得观察的新增垂直 Skill**。但缺少评审、CI、维护者反馈和合并计划，不能给出落地时间判断。

## 4. Skills 生态洞察

**一句话总结：社区当前最集中的诉求，是让 Skills 从“可安装的能力包”升级为“来源可信、团队可共享、触发可评估、执行可验证的生产级工具”。** 代表信号见 [安全分发 #492](https://github.com/anthropics/skills/issues/492)、[组织共享 #228](https://github.com/anthropics/skills/issues/228) 与 [评估可靠性 #556](https://github.com/anthropics/skills/issues/556)。

---

# Claude Code 社区动态日报
**日期：2027-01-01**  
**数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

## 1. 今日速览

过去 24 小时无新 Release，也无更新的 PR；社区反馈主要涉及**工具执行稳定性、权限与费用边界，以及多项目协作体验**。值得优先跟踪的是 Windows Cowork 命令执行失败、VS Code 会话持续拒绝，以及用户报告的额外付费调用问题。

> **数据口径：**本期依据提供的 50 条更新 Issue 中展示的 30 条整理。展示条目最多仅 1 条评论、均为 0 个 👍，尚不足以判断广泛共识；以下优先级依据潜在影响和报告具体程度，而非讨论热度。问题描述均为提交者反馈，不代表官方确认。

## 2. 社区热点 Issues

### 1. Windows Cowork：命令调用全部失败
[**#121812**](https://github.com/anthropics/claude-code/issues/121812) · `bug` `has repro` `regression`

- **反馈：**升级至 `20.12914.0` 后，每次 `device_bash` 调用均返回退出码 255 且无输出，但虚拟机可以正常启动。
- **重要性：**若复现，将直接阻断依赖命令执行的 Cowork 工作流；版本边界明确，适合优先开展回归排查。
- **社区反应：**1 条评论、0 👍；仍为 Open，未提供评论内容或维护者结论。

### 2. VS Code：一次安全标记后，后续对话持续拒绝
[**#121835**](https://github.com/anthropics/claude-code/issues/121835) · `bug` `platform:windows` `area:model`

- **反馈：**Windows 上的 VS Code 扩展 `2.1.358` 在一次 safeguards 标记后，后续轮次约两小时持续出现 `model_refusal_no_fallback`，即使启用了 `switchModelsOnFlag: true`。
- **重要性：**涉及长会话的可恢复性，以及模型回退配置是否按预期生效。
- **社区反应：**1 条评论、0 👍；仍为 Open，尚无已确认的修复信息。

### 3. 用户报告：仅批准录音，却执行额外付费检查
[**#121814**](https://github.com/anthropics/claude-code/issues/121814) · `bug` `api:vertex` `area:cost`

- **反馈：**提交者称，仅批准付费文本转语音录制后，系统又对 2,699 个音频片段调用两个外部模型进行付费检查。
- **重要性：**涉及代理任务授权范围、外部服务调用和费用控制，应优先核实授权记录与执行链路。
- **社区反应：**0 条评论、0 👍；仍为 Open，目前属于单一用户报告。

### 4. Max 5x：额度仪表与本地 Token 估算存在差异
[**#121897**](https://github.com/anthropics/claude-code/issues/121897) · `bug` `platform:linux` `area:cost`

- **反馈：**提交者称，五小时额度仪表上涨 100 个百分点，而其本地 Token 统计推算约为 37 个百分点。
- **重要性：**反映用户对额度计量透明度的需求；本地估算与服务端计量是否具有相同口径，仍需核实。
- **社区反应：**1 条评论、0 👍；仍为 Open，不能据此认定计费或计量错误。

### 5. 云端 Projects：插件 Hooks 生效，但 MCP 工具缺失
[**#121863**](https://github.com/anthropics/claude-code/issues/121863) · `bug` `area:mcp` `area:plugins`

- **反馈：**同步插件的 Hooks 可以运行，但插件内置的 stdio MCP server 工具没有出现在云端会话中。
- **重要性：**影响本地与云端环境的一致性，也会增加插件部署和故障定位成本。
- **社区反应：**0 条评论、0 👍；仍为 Open，尚无修复结论。

### 6. Windows CLI：长会话发生不可恢复的界面错误
[**#121816**](https://github.com/anthropics/claude-code/issues/121816) · `bug` `area:tui`

- **反馈：**`2.1.358` 在长会话中退出，提示 `unrecoverable interface error (u is not a function)`；环境包含一次上下文压缩、Auto mode，以及改写 Bash 命令的 Hook。
- **重要性：**影响长任务连续性；现有环境信息有助于缩小排查范围，但不能直接认定上述配置为根因。
- **社区反应：**0 条评论、0 👍；仍为 Open。

### 7. macOS：Bash 差异监视进程可能残留
[**#121962**](https://github.com/anthropics/claude-code/issues/121962) · `bug` `has repro` `area:bash`

- **反馈：**会话结束后，`git fsmonitor--daemon` 有时仍继续运行，报告涉及包装器停止子进程已消失的情况。
- **重要性：**关系到会话退出时的子进程清理和资源管理，值得在多会话环境中验证。
- **社区反应：**0 条评论、0 👍；仍为 Open，带有可复现标签。

### 8. Auto mode：跨项目通信被阻止且没有解释
[**#121961**](https://github.com/anthropics/claude-code/issues/121961) · `bug` `area:permissions`

- **反馈：**项目协调器向用户另一个项目发送消息时被 Auto mode 阻止，但没有给出原因。
- **重要性：**暴露出权限决策可解释性不足的问题；即便阻止符合预期，也应让用户理解边界与后续操作。
- **社区反应：**0 条评论、0 👍；仍为 Open。

### 9. 无障碍需求：运行闪烁画面前给予警告
[**#121788**](https://github.com/anthropics/claude-code/issues/121788) · `enhancement` `area:a11y`

- **需求：**在运行可能快速刷新、闪烁或产生频闪效果的程序前，主动提醒用户。
- **重要性：**将工具执行风险提示从文件与命令权限扩展到视觉健康和无障碍场景。
- **社区反应：**1 条评论、0 👍；仍为 Open，尚无采纳信息。

### 10. Projects：允许绕过协调器手动启动线程
[**#121811**](https://github.com/anthropics/claude-code/issues/121811) · `enhancement`

- **需求：**允许用户不经 coordinator，直接手动创建线程。
- **重要性：**体现用户希望在自动编排之外保留直接控制权，适合临时任务和需要独立上下文的工作。
- **社区反应：**1 条评论、0 👍；仍为 Open。

## 3. 重要 PR 进展

**过去 24 小时无更新的 PR，因此本期没有可列出的重要 PR。** 当前数据也不足以确认上述 Issue 是否已有对应修复分支或实现计划。

跟踪入口：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 4. 功能需求趋势

以下为展示样本中反复出现的方向，不代表全量社区投票排名。

| 方向 | 需求信号 | 相关 Issues |
|---|---|---|
| **多项目与多会话管理** | 手动启动线程、工作区隔离、子会话标识、侧栏分区排序 | [#121811](https://github.com/anthropics/claude-code/issues/121811)、[#121809](https://github.com/anthropics/claude-code/issues/121809)、[#121815](https://github.com/anthropics/claude-code/issues/121815)、[#121806](https://github.com/anthropics/claude-code/issues/121806) |
| **额度与付费灵活性** | 明确重置周期、账户间额度分享、企业组织内个人付费方案 | [#121929](https://github.com/anthropics/claude-code/issues/121929)、[#121919](https://github.com/anthropics/claude-code/issues/121919)、[#121807](https://github.com/anthropics/claude-code/issues/121807) |
| **远程操作能力与细粒度授权** | 从远程控制启动其他目录会话，恢复关联 Windows PC 的命令行工具并逐条批准 | [#121882](https://github.com/anthropics/claude-code/issues/121882)、[#121836](https://github.com/anthropics/claude-code/issues/121836) |
| **更安静、可访问的界面** | 统一关闭推广、横幅与非请求内容；执行闪烁程序前预警 | [#121783](https://github.com/anthropics/claude-code/issues/121783)、[#121788](https://github.com/anthropics/claude-code/issues/121788) |

## 5. 开发者关注点

- **关键工作流的稳定性优先于新增能力。** 命令执行失败、CLI 意外退出和插件工具缺失，都会直接中断开发流程。参考：[Cowork 执行失败](https://github.com/anthropics/claude-code/issues/121812)、[CLI 崩溃](https://github.com/anthropics/claude-code/issues/121816)、[MCP 工具缺失](https://github.com/anthropics/claude-code/issues/121863)。
- **权限需要可解释，授权需要有边界。** 跨项目通信为何被阻止、额外付费操作是否获得授权，是两类不同但同样关键的控制问题。参考：[#121961](https://github.com/anthropics/claude-code/issues/121961)、[#121814](https://github.com/anthropics/claude-code/issues/121814)。
- **失败后的恢复路径仍不清晰。** 持续拒绝与移动端会话无解释结束，都提示需要更明确的错误原因和恢复指引。参考：[#121835](https://github.com/anthropics/claude-code/issues/121835)、[#121813](https://github.com/anthropics/claude-code/issues/121813)。
- **重度使用者需要更强的组织与成本可观测性。** 大量会话和侧栏分区需要管理工具，额度消耗则需要更易理解的解释。参考：[侧栏排序](https://github.com/anthropics/claude-code/issues/121806)、[额度差异报告](https://github.com/anthropics/claude-code/issues/121897)。

**今日判断：**当前样本更值得关注的不是新模型或新功能，而是代理工作流能否做到**执行可靠、权限清楚、费用可预期、失败可恢复**。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2027-01-01｜仓库：[openai/codex](https://github.com/openai/codex)**

> 数据范围：所提供的过去 24 小时更新记录，共 50 条 Issues，其中展示 30 条；以下分析基于这 30 条可见记录。问题描述、版本与性能归因均来自提交者，未经独立验证。

## 一、今日速览

今日社区讨论主要集中在**促销额度到期与用量计量透明度、安全检查疑似误判，以及长任务与会话的稳定性**。额度到期问题获得所展示 Issues 中最多互动；CLI 历史记录性能、Windows 工作区权限和云环境不可用，也暴露出开发工作流中的连续性痛点。所提供窗口内没有新 Release，也没有 PR 更新记录。

## 二、社区热点 Issues

### 1. 促销额度被指在标示到期日结束前失效
**[#71987](https://github.com/openai/codex/issues/71987)｜OPEN｜6 条评论，👍 2**

- **问题**：提交者称，邮件只注明额度于 2026 年 12 月 31 日到期，未披露时区，实际失效时间早于其理解的当日结束时间。
- **重要性**：涉及付费权益预期、跨时区计费规则与到期信息披露。
- **社区反应**：是所展示记录中评论和点赞最多的 Issue，但目前数据不足以判断影响范围。

### 2. 两分多钟的记录回合时间，对应约 30% 用量下降
**[#72004](https://github.com/openai/codex/issues/72004)｜OPEN｜3 条评论，👍 0**

- **问题**：Windows App 用户报告，记录到的回合时间为 2 分 9 秒，短周期用量表却下降约 30%。
- **重要性**：反映用户难以将任务执行与额度扣减对应起来；仅凭运行时间尚不能确认计量异常。
- **社区反应**：评论数位居可见记录第二，值得关注后续日志核验与官方解释。

### 3. 五万余未使用促销额度到期，用户请求宽限期
**[#71993](https://github.com/openai/codex/issues/71993)｜OPEN｜2 条评论，👍 0**

- **问题**：用户称发现五万余额度归零，此前未看到明显到期提醒，同时周额度也已耗尽。
- **重要性**：与 #71987 相互呼应，诉求从到期时间解释延伸至提醒机制和到期后的补救措施。
- **社区反应**：已有 2 条评论；当前属于功能改进请求，不能据此推断平台将提供延期。

### 4. 用户用 12,088 条响应记录审计额度消耗
**[#71968](https://github.com/openai/codex/issues/71968)｜OPEN｜2 条评论，👍 0**

- **问题**：提交者基于保留的本地遥测，报告 12 月 13 日后缓存较差的回合出现更高额度扣减。
- **重要性**：相比单纯依据耗时估算，这类日志审计更有利于排查缓存命中与计量的关系；其结论仍需验证。
- **社区反应**：已有 2 条评论，是额度讨论中证据材料较具体的一项。

### 5. 长时间任务被疑似网络安全误判反复打断
**[#71995](https://github.com/openai/codex/issues/71995)｜OPEN｜2 条评论，👍 1**

- **问题**：Windows App 用户称，重复出现的网络安全分类拦截严重影响长任务体验。
- **重要性**：对持续运行的编程代理而言，误拦截不仅影响单次响应，还可能增加任务恢复和人工监督成本。
- **社区反应**：获得 2 条评论、1 个点赞；其他可见记录也包含类似误判报告，但尚不能认定同一根因。

### 6. 新旧云端会话均无法启动终端
**[#72002](https://github.com/openai/codex/issues/72002)｜OPEN｜1 条评论，👍 0**

- **问题**：提交者报告，一个新会话和三个旧会话无法启动云终端；旧会话显示相同环境 ID，导致磁盘、inode 检查也无法进行。
- **重要性**：故障不仅阻断开发，还阻断了常规诊断步骤，凸显云环境需要独立的状态检查与恢复入口。
- **社区反应**：目前 1 条评论，影响范围尚不明确。

### 7. CLI 翻阅旧历史时出现 TUI 无响应
**[#71996](https://github.com/openai/codex/issues/71996)｜OPEN｜0 条评论，👍 0**

- **问题**：提交者报告，包含大量仅推理内容回合的历史分页可能造成界面卡死，并将原因指向历史合并的二次复杂度。
- **重要性**：直接影响长会话恢复与历史浏览；报告称可完全在本地复现，适合进一步构建性能回归测试。
- **社区反应**：暂无互动；“二次复杂度”目前是提交者的分析，不能视为已确认根因。

### 8. 设置历史大小限制后，Ctrl+R 仍反复扫描历史文件
**[#71985](https://github.com/openai/codex/issues/71985)｜OPEN｜0 条评论，👍 0**

- **问题**：用户称，配置 `history.max_bytes` 后，包括设为零的情况，历史搜索仍重复扫描 `history.jsonl`。
- **重要性**：涉及本地交互延迟、文件 I/O 与配置语义；报告明确不涉及模型请求，有利于隔离排查。
- **社区反应**：暂无评论，但与历史分页卡顿共同构成 CLI 历史管理性能信号。

### 9. 为“套餐不包含用量”提供独立错误码
**[#71998](https://github.com/openai/codex/issues/71998)｜OPEN｜0 条评论，👍 0**

- **需求**：在 `codex app-server` 中，将套餐不包含 Codex 用量与实际额度耗尽区分开，而非统一返回 `usageLimitExceeded`。
- **重要性**：有助于客户端正确提示用户，避免错误重试，并改善接入方的异常处理。
- **社区反应**：暂无互动，但需求边界清楚，对集成开发者具有直接价值。

### 10. Windows 工作区跨会话反复丢失读写权限
**[#71974](https://github.com/openai/codex/issues/71974)｜OPEN｜1 条评论，👍 0**

- **问题**：Windows 桌面用户报告，本地项目工作区在不同会话中反复失去读写访问能力。
- **重要性**：文件访问是本地代理执行的基础能力，权限状态不稳定会直接阻断开发，并增加会话恢复成本。
- **社区反应**：已有 1 条评论，需要进一步确认触发条件及权限状态变化。

## 三、重要 PR 进展

**所提供的过去 24 小时数据中，PR 更新数为 0，因此没有可列出的重要 PR，也无法据此确认上述问题已有修复或合并计划。**

跟踪入口：[仓库 Pull Requests](https://github.com/openai/codex/pulls)

## 四、功能需求趋势

| 方向 | 社区诉求与信号 | 代表 Issues |
|---|---|---|
| **额度透明与任务连续性** | 明确到期时区、提供到期提醒或宽限期、解释扣减依据，并为额度耗尽提供轻量回退选项 | [#71987](https://github.com/openai/codex/issues/71987)、[#71993](https://github.com/openai/codex/issues/71993)、[#71988](https://github.com/openai/codex/issues/71988) |
| **安全检查准确性与反馈体验** | 多份报告涉及用户认为正常的开发、测试或研究任务被拦截；部分反馈入口本身也受到影响 | [#72003](https://github.com/openai/codex/issues/72003)、[#71962](https://github.com/openai/codex/issues/71962)、[#71956](https://github.com/openai/codex/issues/71956) |
| **长任务与会话生命周期管理** | IDE 扩展持续执行模式、云聊天永久删除，以及直接在聊天内配置云环境 | [#71990](https://github.com/openai/codex/issues/71990)、[#71960](https://github.com/openai/codex/issues/71960)、[#71955](https://github.com/openai/codex/issues/71955) |
| **CLI/TUI 性能与操作可预期性** | 改善历史检索、明确模型切换作用域，并优化移动终端输入和问题重开体验 | [#71985](https://github.com/openai/codex/issues/71985)、[#71989](https://github.com/openai/codex/issues/71989)、[#71992](https://github.com/openai/codex/issues/71992) |
| **账号与集成可诊断性** | 多账号隔离、准确错误码、浏览器连接状态一致，以及可验证的网络权限配置 | [#71994](https://github.com/openai/codex/issues/71994)、[#71998](https://github.com/openai/codex/issues/71998)、[#71982](https://github.com/openai/codex/issues/71982)、[#71991](https://github.com/openai/codex/issues/71991) |

## 五、开发者关注点

- **用量必须可解释，而不只是显示百分比。** 用户正在通过本地遥测核对额度变化，说明更细粒度的计量说明与诊断信息具有实际需求。参见 [#71968](https://github.com/openai/codex/issues/71968)、[#71966](https://github.com/openai/codex/issues/71966)。
- **失败后应有清晰的恢复路径。** 安全拦截、云终端不可用和权限丢失的共同痛点，是任务被中断后难以继续或诊断。参见 [#71995](https://github.com/openai/codex/issues/71995)、[#72002](https://github.com/openai/codex/issues/72002)、[#71974](https://github.com/openai/codex/issues/71974)。
- **长会话能力需要覆盖本地性能。** 历史分页和搜索卡顿表明，长任务体验不仅取决于模型，也取决于客户端的数据处理效率。参见 [#71996](https://github.com/openai/codex/issues/71996)、[#71985](https://github.com/openai/codex/issues/71985)。
- **默认行为和状态应明确可见。** 模型切换是否修改全局默认、浏览器是否真正可用、错误是否源于套餐权益，都应避免让开发者猜测。参见 [#71989](https://github.com/openai/codex/issues/71989)、[#71982](https://github.com/openai/codex/issues/71982)、[#71998](https://github.com/openai/codex/issues/71998)。

**结论：** 从可见样本看，今日重点不是新功能发布，而是让既有能力更可预测、更易诊断、执行不中断。另需注意，PDF 问题 [#71997](https://github.com/openai/codex/issues/71997) 已由提交者撤回，不应计入已确认缺陷。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2027-01-01**  
**仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

> 统计口径：基于所提供的过去 24 小时数据，包含 1 个 Release、5 个 Issue、14 个 PR。所有 Issue 均待分诊；下述重点 PR 均为 OPEN，不能视为已合并或已随版本发布。

## 1. 今日速览

今日发布 `v0.76.0-nightly.20270101.g4b0312ccb`，社区贡献主要集中在**执行取消语义、安全配置生效、数据输出完整性，以及子代理重试稳定性**。三个具体缺陷已出现对应修复 PR，但尚未合并；当前 Issue 均只有 1 条评论、0 个 👍，尚无明显的高热度讨论。

## 2. 版本发布

### [v0.76.0-nightly.20270101.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20270101.g4b0312ccb)

- **发布类型**：Nightly 构建。
- **已知内容**：提供的数据仅包含版本名及比较链接，没有具体功能更新说明。
- **解读提醒**：比较区间两端版本的提交后缀均为 `g4b0312ccb`，不能据此认定包含新的代码变更；下文开放中的 PR 也不能算作本版更新。

[完整版本比较](https://github.com/google-gemini/gemini-cli/compare/v0.76.0-nightly.20261230.g4b0312ccb...v0.76.0-nightly.20270101.g4b0312ccb)

## 3. 社区热点 Issues

**本次仅提供 5 个 Issue，以下全部列出，不补造至 10 个。** 均为 OPEN、待分诊，且各有 1 条评论、0 个 👍；由于没有评论正文，无法判断维护者态度或讨论结论。

| Issue | 核心问题与重要性 | 社区进展 |
|---|---|---|
| [#31204 取消当前批次后，排队批次仍执行](https://github.com/google-gemini/gemini-cli/issues/31204) | 报告称，即使默认启用 `cancelAllQueuedOnCancel: true`，取消 Batch 1 后，`requestQueue` 中的 Batch 2 仍可能执行。涉及取消操作是否真正停止后续工具调用，值得优先关注。 | 已有对应修复 [PR #31205](https://github.com/google-gemini/gemini-cli/pull/31205)，尚未合并。 |
| [#31208 JSON 转 Markdown 时丢失数据](https://github.com/google-gemini/gemini-cli/issues/31208) | 对象键集合通过逗号拼接后比较，无法区分包含逗号的键与多个独立键，可能错误生成表格并丢失值。影响结构化结果展示的准确性。 | 报告者同时提交 [PR #31210](https://github.com/google-gemini/gemini-cli/pull/31210)。 |
| [#31207 共享引用被误判为循环引用](https://github.com/google-gemini/gemini-cli/issues/31207) | `safeJsonStringify` 将非循环的共享对象再次出现标为 `[Circular]`，可能使日志、录制输出缺失有效信息。 | 报告者同时提交 [PR #31209](https://github.com/google-gemini/gemini-cli/pull/31209)。 |
| [#31216 gemini api](https://github.com/google-gemini/gemini-cli/issues/31216) | 仅有标题，无问题摘要，暂时无法判断涉及 API 接入、鉴权还是调用异常。 | 需补充环境、错误信息及复现步骤，不宜据此推断 API 需求趋势。 |
| [#31220 官网反馈：水资源宣传诉求](https://github.com/google-gemini/gemini-cli/issues/31220) | 内容是水资源危机宣传视频诉求，与 CLI 技术问题关联不明确。虽标记扩展、文档领域，但不能据此认定存在相关产品需求。 | 待分诊，当前更适合澄清诉求或引导至合适渠道。 |

## 4. 重要 PR 进展

以下精选 **10 个修复类 PR，当前均为 OPEN**。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#31206 强制执行 Hook 的 System Block](https://github.com/google-gemini/gemini-cli/pull/31206) | 修复命令 Hook 退出码为 `2` 时，因输出为空或未包含阻断决策而可能放行的问题。 | 使安全阻断语义不依赖输出格式，降低应阻断却放行的风险。 |
| [#31214 完善 AllowedPathChecker](https://github.com/google-gemini/gemini-cli/pull/31214) | 修复数组路径参数中的字符串元素漏检，以及含 `..` 文件名的相关边界处理。 | 提高路径检查覆盖度与准确性。 |
| [#31202 使环境变量安全配置生效](https://github.com/google-gemini/gemini-cli/pull/31202) | 补齐 `security.blockedEnvironmentVariables`、`security.allowedEnvironmentVariables` 的配置 Schema 和加载映射。 | 缩小文档承诺与实际配置行为之间的差距。 |
| [#31205 取消后不再执行排队批次](https://github.com/google-gemini/gemini-cli/pull/31205) | 修复当前批次取消后，等待队列中的其他批次仍被取出执行的问题，对应 #31204。 | 让默认取消策略与用户预期一致。 |
| [#31211 防止子代理回退重试循环](https://github.com/google-gemini/gemini-cli/pull/31211) | 针对 HTTP 429、容量不足下的无限重试、长时间停留在 “Starting...” 等问题，并改善重试进度与资源管理。 | 改善受限环境下的代理稳定性和可观测性；标记为 `priority/p2`。 |
| [#31210 修复 Markdown 转换键冲突](https://github.com/google-gemini/gemini-cli/pull/31210) | 改为比较键数组，避免逗号拼接造成碰撞；对象结构不同时回退为列表展示。 | 保留原始值，避免错误表格造成信息损失。 |
| [#31209 正确序列化共享引用](https://github.com/google-gemini/gemini-cli/pull/31209) | 仅跟踪当前祖先链，将真正的循环与普通共享引用区分开。 | 提高日志及记录输出的完整性。 |
| [#31219 遵守目录专用忽略规则](https://github.com/google-gemini/gemini-cli/pull/31219) | 修复 `list_directory` 未正确应用 `dist/`、`node_modules/` 等尾随斜杠忽略模式的问题。 | 减少无关目录进入工具结果。 |
| [#31203 统一 grep 回退策略的 glob 语义](https://github.com/google-gemini/gemini-cli/pull/31203) | 当 ripgrep 不可用时，让回退搜索策略更准确地处理 `include_pattern`，包括花括号模式等。 | 降低不同运行环境下静默漏搜文件的概率。 |
| [#31215 严格解析沙箱 DEBUG](https://github.com/google-gemini/gemini-cli/pull/31215) | 避免 `DEBUG=false`、`DEBUG=0` 等值意外部分开启沙箱调试。 | 提高环境变量配置的一致性和可预测性。 |

## 5. 功能需求趋势

从本次 **全部 5 个 Issue** 看，信号更偏向质量修复，而非新增能力：

- **结构化输出保真**：两个具体问题涉及数据转换或序列化丢失信息，说明工具输出、日志及记录的完整性值得关注。参见 [#31208](https://github.com/google-gemini/gemini-cli/issues/31208)、[#31207](https://github.com/google-gemini/gemini-cli/issues/31207)。
- **执行生命周期可控**：取消操作应覆盖后续排队任务，而不只是当前批次内的调用。参见 [#31204](https://github.com/google-gemini/gemini-cli/issues/31204)。
- **尚无明确的新功能共识**：API 条目缺少正文，官网反馈与 CLI 关联不明；现有样本不足以支持 IDE 集成、新模型支持等方向正在升温的判断。参见 [#31216](https://github.com/google-gemini/gemini-cli/issues/31216)、[#31220](https://github.com/google-gemini/gemini-cli/issues/31220)。

## 6. 开发者关注点

综合 Issue 与 PR，今日最值得跟踪的是：

1. **“配置了就应生效”**：安全环境变量、Hook 阻断和 DEBUG 开关均暴露出配置或约定与运行行为不一致的问题。关注 [#31202](https://github.com/google-gemini/gemini-cli/pull/31202)、[#31206](https://github.com/google-gemini/gemini-cli/pull/31206)、[#31215](https://github.com/google-gemini/gemini-cli/pull/31215)。
2. **“取消就应停止，重试应可见”**：任务队列和子代理异常恢复直接影响长流程的可控性与排障体验。关注 [#31205](https://github.com/google-gemini/gemini-cli/pull/31205)、[#31211](https://github.com/google-gemini/gemini-cli/pull/31211)。
3. **避免静默错误**：输出丢值、错误循环标记和回退搜索漏匹配，不一定直接报错，却可能误导后续分析。关注 [#31210](https://github.com/google-gemini/gemini-cli/pull/31210)、[#31209](https://github.com/google-gemini/gemini-cli/pull/31209)、[#31203](https://github.com/google-gemini/gemini-cli/pull/31203)。

**今日结论：** 社区工作重心是可靠性和行为一致性。建议优先跟踪安全阻断、取消语义及子代理重试相关 PR 的审核与合并情况，而不是将 Nightly 发布等同于这些修复已经可用。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2027-01-01**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 数据口径：基于所提供的过去 24 小时数据，包含 3 个 Release、5 条更新的 Issue、0 条更新的 PR。部分发布说明被截断，以下不补全未提供的内容；Issue 与 PR 按实际数量展示，不凑足 10 条。

## 1. 今日速览

GitHub Copilot CLI 连续发布 3 个版本，重点涉及安装体积、会话索引内存优化，以及会话展示、MCP 配置生效和安全审查相关修复。社区反馈主要集中在**远程会话自动化的可靠性、脚本执行的确定性，以及确认操作前的信息可见性**；当前 5 条 Issue 均处于开放状态，尚无评论或点赞，暂不能据此判断社区共识。

## 2. 版本发布

### [v1.0.130-23](https://github.com/github/copilot-cli/releases/tag/v1.0.130-23)
- **分发优化**：减少 macOS、Windows、Linux 上的下载与安装体积。
- **内存优化**：降低 `/chronicle reindex` 重建大型会话索引时的内存占用。
- **安全审查**：针对设置非格式化用途环境变量的 shell 命令等情况要求审查；相关说明后半段被截断，完整适用范围尚不明确。

**开发者价值**：改善安装部署与长会话维护体验，并收紧部分 shell 执行场景的审查要求。

### [v1.0.130-22](https://github.com/github/copilot-cli/releases/tag/v1.0.130-22)
- 修复附件图片对应文件被替换为命名管道或设备后，会话重新打开的问题。

**开发者价值**：提升异常附件文件场景下的会话恢复能力。

### [v1.0.130-21](https://github.com/github/copilot-cli/releases/tag/v1.0.130-21)
- **新增时间线配置**：设置 `timelineView` 为 `chronological`，可在启动或恢复会话时按顺序查看所有消息和工具调用。
- **修复 MCP 环境变量更新**：通过 `/mcp` 重启本地 MCP 服务时，会应用 `env` 配置变更，无须重启 Copilot CLI。
- 另有已安装插件 hook 执行相关修复，但说明被截断，无法确认完整触发场景。

**开发者价值**：增强代理执行过程的可追溯性，减少 MCP 配置调试的重启成本。

## 3. 社区热点 Issues

以下按潜在影响与开发者相关性筛选排序，**不是热度排名**。所列 5 条 Issue 均为 OPEN，评论和 👍 均为 0。

| Issue | 核心问题 | 为什么值得关注 | 社区反应 |
|---|---|---|---|
| [#5894：`ask_user` 引用了未显示的内容](https://github.com/github/copilot-cli/issues/5894) | 报告者在 Windows、CLI 1.0.129 环境中，被要求批准“两张上方表格”，但界面未显示表格。 | 确认操作缺少必要上下文，可能导致用户在未看到内容时授权；涉及交互可信度。 | 标记为 `triage`，暂无互动，尚无修复确认。 |
| [#5888：连接失败后进入会话选择器，不利于脚本安全](https://github.com/github/copilot-cli/issues/5888) | `copilot --connect=<session ID>` 未找到目标会话时，没有直接报错，而是打开交互式选择器；排队输入可能进入选择器。 | 自动化依赖明确的失败行为；意外进入交互流程可能让后续输入偏离目标会话。 | 标记为 `area:sessions`，暂无互动。 |
| [#5890：远程 AHP 主机接受消息却未启动会话](https://github.com/github/copilot-cli/issues/5890) | 远程主机显示消息已接受，但会话未收到消息，后续发送也可能失败。 | “已接受”与“实际执行”状态不一致，影响远程任务可靠性与故障定位。 | 标记为 `triage`，暂无互动。 |
| [#5889：无需 TUI 即可启动、跟踪和恢复远程会话](https://github.com/github/copilot-cli/issues/5889) | 希望脚本能操作通过 `copilot --host-environment` 注册的其他机器，减少对桌面交互的依赖。 | 指向多机任务编排和非交互式工作流，是 CLI 自动化能力的重要需求。 | 标记为 `area:sessions`、`area:non-interactive`，暂无互动。 |
| [#5892：仓库级插件应优先于同名用户级插件](https://github.com/github/copilot-cli/issues/5892) | 同一插件因 marketplace 键不同被重复加载，产生同名 skills。 | 插件优先级不明确会影响项目配置的可复现性，并带来技能冲突。 | 标记为 `triage`，暂无互动。 |

## 4. 重要 PR 进展

本次数据中，**过去 24 小时无更新的 PR**，因此没有可据此报告的具体合并、评审或实现进展。

参考：[仓库 Pull Requests](https://github.com/github/copilot-cli/pulls)。版本说明中的更新不等同于已提供对应 PR 信息，本日报不推测其关联关系。

## 5. 功能需求趋势

### 远程会话与非交互式自动化
5 条 Issue 中有 3 条涉及远程会话或脚本操作，覆盖任务启动、消息投递、会话跟踪与恢复，以及连接失败行为。这是本次样本中最集中的方向，但这 3 条均由同一位作者提交，**不能直接视为广泛社区共识**。  
关联：[#5890](https://github.com/github/copilot-cli/issues/5890)、[#5889](https://github.com/github/copilot-cli/issues/5889)、[#5888](https://github.com/github/copilot-cli/issues/5888)。

### 可见、可追溯的代理交互
用户需要先看到待确认内容，再作出授权；新增的按时间顺序展示消息与工具调用，也有助于追踪执行过程。不过，现有数据不能证明该功能已经解决内容未显示的问题。  
关联：[#5894](https://github.com/github/copilot-cli/issues/5894)、[v1.0.130-21](https://github.com/github/copilot-cli/releases/tag/v1.0.130-21)。

### 可预测的插件与工具配置
仓库级插件覆盖用户级插件、MCP 重启后应用环境变量变更，都指向更明确的配置作用域与生效机制。  
关联：[#5892](https://github.com/github/copilot-cli/issues/5892)、[v1.0.130-21](https://github.com/github/copilot-cli/releases/tag/v1.0.130-21)。

## 6. 开发者关注点

- **脚本应明确失败，而非意外进入交互流程**：连接目标不可用时，需要可预测的错误行为，避免排队输入误入其他界面。关联：[#5888](https://github.com/github/copilot-cli/issues/5888)。
- **远程任务状态必须可信**：“消息已接受”需要与投递、会话启动状态清晰区分，否则难以判断任务是否真正运行。关联：[#5890](https://github.com/github/copilot-cli/issues/5890)。
- **授权前必须展示完整上下文**：确认提示不能依赖用户实际上未看到的内容。关联：[#5894](https://github.com/github/copilot-cli/issues/5894)。
- **项目配置应保持确定性**：插件重复加载与同名技能冲突，会增加团队环境复现和排障成本。关联：[#5892](https://github.com/github/copilot-cli/issues/5892)。
- **资源与调试成本持续受到重视**：安装体积、索引内存和 MCP 配置热更新均有版本层面的改善，但本次 Issue 样本不足以将其认定为社区高频诉求。关联：[v1.0.130-23](https://github.com/github/copilot-cli/releases/tag/v1.0.130-23)、[v1.0.130-21](https://github.com/github/copilot-cli/releases/tag/v1.0.130-21)。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2027-01-01

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)。本日报基于提供的 30 条 Issue、20 条 PR 展示样本整理，不代表全部更新；PR 的 `CLOSED` 状态不等于已合并，以下不将其视为已交付功能。PR 评论数字段缺失，不据此判断讨论热度。

## 一、今日速览

今日无新 Release，开发动态主要集中在 **桌面端可靠性、设备配对与远程连接、自动化能力完善**。长会话退化、大段粘贴文本丢失和模型输出截断后的续写成为值得优先关注的风险，其中粘贴上传失败、插件会话字段缺失等问题已出现对应的开放修复 PR。样本内 Issue 最高评论数为 5，整体讨论量有限，当前更适合观察问题影响面与修复进展，而非将其解读为广泛共识。

## 二、社区热点 Issues

### 1. 长会话在切换模型后逐步失效
[#77859](https://github.com/anomalyco/opencode/issues/77859) · **OPEN｜5 条评论**

- **问题**：用户报告，一个持续约四个月、累计约 22,500 条消息的会话，在切换免费模型后逐步退化，最终无法使用。
- **重要性**：涉及长期项目上下文的可持续使用，潜在影响高于单次请求失败；但尚不能据摘要确定模型切换是否为根因。
- **社区反应**：展示样本中评论最多，标记为 `triaging`、`pending close`，仍需跟踪分诊结论。

### 2. 单次请求也遇到 workspace limit
[#77773](https://github.com/anomalyco/opencode/issues/77773) · **OPEN｜4 条评论**

- **问题**：用户称仅发送一次请求也遭遇限制相关超时，且不清楚限制来源或如何配置。
- **重要性**：反映服务配额、并发限制与错误提示之间的信息缺口，直接影响故障定位。
- **社区反应**：评论量居样本前列，但尚无明确解决结论。

### 3. 大段文本上传失败后从输入框消失
[#77866](https://github.com/anomalyco/opencode/issues/77866) · **OPEN｜2 条评论**

- **问题**：长文本被转换为附件上传，失败后既未保留正文，也未保留附件，仅短暂提示 HTTP 500。
- **重要性**：属于输入内容丢失风险，尤其影响粘贴日志、需求文档和代码的工作流。
- **社区反应**：标记为模拟复现，已有对应修复 [PR #77874](https://github.com/anomalyco/opencode/pull/77874)，尚未关闭。

### 4. 长文本仅存临时目录，历史消息可能失去内容
[#77865](https://github.com/anomalyco/opencode/issues/77865) · **OPEN｜1 条评论**

- **问题**：消息仅保存临时上传文件路径，文件删除后，排队中或历史消息可能出现 `File not found`。
- **重要性**：与上传失败不同，这是内容持久化问题，影响会话恢复及历史上下文完整性。
- **社区反应**：已标记 `status/regression` 和模拟复现；提供的 PR 样本中未见直接对应修复。

### 5. 插件会话事件缺少契约要求的 `serverId`
[#77867](https://github.com/anomalyco/opencode/issues/77867) · **OPEN｜2 条评论**

- **问题**：`Sessions.RoutedChanged` 的会话对象缺少 `serverId`，而 `Sessions.Get` 能返回该字段。
- **重要性**：事件与查询接口数据结构不一致，可能影响插件在多服务器环境中的会话识别。
- **社区反应**：标记为 `reproduced`，已有 [PR #77870](https://github.com/anomalyco/opencode/pull/77870) 对接修复。

### 6. Linux 双显卡启动仍因 dmabuf 导入崩溃
[#77851](https://github.com/anomalyco/opencode/issues/77851) · **OPEN｜2 条评论**

- **问题**：据报告，v2.7.0 修复了此前的 CPU 满载挂起，但指定集显启动后仍因跨 GPU dmabuf 导入失败而无法显示窗口。
- **重要性**：说明前一轮修复尚未覆盖完整启动链路，对相关 Linux 硬件用户仍是阻断性问题。
- **社区反应**：作为旧问题的后续报告继续跟进，目前仍开放。

### 7. 长会话查询反复读取大量已完成消息
[#77777](https://github.com/anomalyco/opencode/issues/77777) · **OPEN｜2 条评论**

- **问题**：`SessionHistory.incompleteAssistants` 被报告会读取最近一次压缩后的所有 assistant 消息 JSON，即便通常没有未完成消息。
- **重要性**：查询成本随会话增长，是值得关注的长会话性能线索；不能据此认定其与 #77859 存在因果关系。
- **社区反应**：标记为模拟复现，报告提供了 2,048 条已完成消息的场景。

### 8. 输出达到上限后的续写丢失前一段生成内容
[#77760](https://github.com/anomalyco/opencode/issues/77760) · **OPEN｜2 条评论**

- **问题**：在 OpenAI Chat 路由中，响应因长度上限截断后，后续请求据报没有包含被截断的响应。
- **重要性**：可能导致续写缺乏上下文、重复生成或浪费输出预算，影响长任务完成率。
- **社区反应**：标记为回归及模拟复现，仍待修复。

### 9. TUI 弹窗与权限提示同时响应快捷键
[#77799](https://github.com/anomalyco/opencode/issues/77799) · **OPEN｜2 条评论**

- **问题**：打开子代理选择器等弹窗后，底层权限提示仍保持活跃，按 Esc 既关闭弹窗，也拒绝权限请求。
- **重要性**：属于焦点和事件隔离问题，容易造成非预期操作并中断任务。
- **社区反应**：标记为模拟复现，目前仍开放。

### 10. 希望显示活跃 Agent 与实时推理状态
[#77839](https://github.com/anomalyco/opencode/issues/77839) · **OPEN｜1 条评论**

- **需求**：更清晰地呈现 Agent 活动，并区分预填充与后续生成等推理阶段。
- **重要性**：有助于用户区分正常等待、模型处理与任务停滞，提升长任务可观测性。
- **社区反应**：当前仅有少量讨论，属于值得观察的产品方向，尚非高热度共识。

## 三、重要 PR 进展

| PR | 状态 | 功能或修复内容及意义 |
|---|---|---|
| [#77874](https://github.com/anomalyco/opencode/pull/77874) | **OPEN** | 修复大段文本上传失败后输入内容丢失，对应 #77866。重点是失败时保留用户输入，**不应视为同时解决临时文件持久化问题**。 |
| [#77870](https://github.com/anomalyco/opencode/pull/77870) | **OPEN** | 向 `Sessions.RoutedChanged`、`Sessions.Changed` 传递完整会话记录，修复手工构造事件载荷导致的字段缺失。 |
| [#77876](https://github.com/anomalyco/opencode/pull/77876) | **OPEN** | 将运行中的插件 `shell` 调用正确计为命令，修复其被显示为 “Updates” 而非命令执行的问题。 |
| [#77873](https://github.com/anomalyco/opencode/pull/77873) | **OPEN** | 统一 Settings → Devices 列表，引入能力标识、四词配对及 `opencode://pair#<words>` 交互，覆盖移动端、桌面端和无头服务器入口。 |
| [#77877](https://github.com/anomalyco/opencode/pull/77877) | **CLOSED** | 提议加入原生 Rust `blood-p2p` 客户端，并接入 `opencode-kit` 与终端，支持桌面端配对及直连远程服务器。是否合并未提供。 |
| [#77871](https://github.com/anomalyco/opencode/pull/77871) | **CLOSED** | 提议让同一已配对桌面设备同时具备 UI 客户端和 worker 能力，并支持原子撤销与按服务器切换 worker。是否合并未提供。 |
| [#77863](https://github.com/anomalyco/opencode/pull/77863) | **OPEN** | 修复自动化更新竞态、子代理 403 和空补丁问题，为 Automations API 从实验阶段走向正式使用补齐正确性保障。 |
| [#77862](https://github.com/anomalyco/opencode/pull/77862) | **CLOSED** | 为自动化增加结果时间戳、交付会话等元数据，并采用原子结果写入，改善执行结果追踪。是否合并未提供。 |
| [#77853](https://github.com/anomalyco/opencode/pull/77853) | **OPEN** | 将桌面自动化界面调整为 60/40 分栏，并增加运行记录条，强化任务浏览和运行状态呈现。 |
| [#77855](https://github.com/anomalyco/opencode/pull/77855) | **CLOSED** | 针对安装浏览器扩展后 `Page.*` CDP 事件被丢弃的问题，修复事件转发，涉及 Agent 浏览时的导航、重载及对话框处理。是否合并未提供。 |

## 四、功能需求趋势

以下为展示样本反映的方向，不代表全量社区需求排名。

- **自动化需要复用更多 Agent 能力**：用户希望自动化 `prompt` 动作能够附加 `skills`，使定时或事件驱动任务复用技能配置。[Issue #77845](https://github.com/anomalyco/opencode/issues/77845)
- **Agent 执行过程需要更透明**：活跃 Agent、推理阶段和实时状态成为明确诉求，重点是解释“任务正在做什么”。[Issue #77839](https://github.com/anomalyco/opencode/issues/77839)
- **GUI 插件需要更完整的状态与布局接口**：需求包括时间线是否滚动到底部，以及多个插件在 `window.bottom` 的横向组合能力。[Issue #77827](https://github.com/anomalyco/opencode/issues/77827)、[Issue #77823](https://github.com/anomalyco/opencode/issues/77823)
- **长响应续写需要更好的协议支持**：社区提出在支持的本地服务器上，于同一个未关闭的 assistant turn 内继续生成；这一需求与截断后上下文保留问题相呼应。[Issue #77821](https://github.com/anomalyco/opencode/issues/77821)、[Issue #77760](https://github.com/anomalyco/opencode/issues/77760)
- **模型接入关注兼容细节，而不只是增加名称**：QwenCloud 解析器选择、SPARK 图像 token 超限分类等报告，说明错误映射和恢复策略仍是接入质量重点。[Issue #77817](https://github.com/anomalyco/opencode/issues/77817)、[Issue #77770](https://github.com/anomalyco/opencode/issues/77770)

## 五、开发者关注点

1. **优先保证内容不丢失、会话可恢复。** 上传失败回退与附件持久化是两个独立问题，需要分别验证；会话中能看到附件路径，不代表原始文本已经可靠保存。[#77866](https://github.com/anomalyco/opencode/issues/77866)、[#77865](https://github.com/anomalyco/opencode/issues/77865)

2. **将长会话作为专门的测试场景。** 当前反馈同时覆盖长期使用退化、历史消息查询成本和截断续写，短会话测试不足以代表持续项目的体验。[#77859](https://github.com/anomalyco/opencode/issues/77859)、[#77777](https://github.com/anomalyco/opencode/issues/77777)、[#77760](https://github.com/anomalyco/opencode/issues/77760)

3. **错误状态必须准确表达，避免“失败却显示正常”。** 插件更新检查失败仍显示 `(current)`，以及配额提示来源不明，都会增加排障成本。[#77800](https://github.com/anomalyco/opencode/issues/77800)、[#77773](https://github.com/anomalyco/opencode/issues/77773)

4. **桌面端和 TUI 的基础交互仍需打磨。** 权限焦点、macOS 文本快捷键、Windows 窗口缩放及 Linux GPU 启动问题，持续影响日常开发流畅度。[#77799](https://github.com/anomalyco/opencode/issues/77799)、[#77843](https://github.com/anomalyco/opencode/issues/77843)、[#77788](https://github.com/anomalyco/opencode/issues/77788)、[#77851](https://github.com/anomalyco/opencode/issues/77851)

5. **插件开发依赖稳定契约和一致的宿主行为。** 会话事件字段缺失、插件命令展示与内置工具不一致，提示插件 API 不仅需要类型定义，也需要事件载荷与 UI 行为的一致性验证。[#77867](https://github.com/anomalyco/opencode/issues/77867)、[#77868](https://github.com/anomalyco/opencode/issues/77868)

**后续观察重点：**跟踪内容保留相关修复是否合并，以及设备连接、自动化系列 PR 的实际合并与发布情况；现有数据尚不足以认定这些能力已可供用户升级使用。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2027-01-01

## 1. 今日速览

本期关注点集中在 **Pi Roam 稳定性与插件扩展能力**：macOS 文件监听导致长时间卡顿、更新操作可能误重置用户项目等报告，值得优先排查。PR 方面涉及隐藏会话、多标签页排队消息一致性及上下文缓存预热，但数据仅标记为 **CLOSED，不能据此确认已合并或发布**；过去 24 小时无新 Release。

> **数据说明**：所给清单包含 26 个 Issue、3 个 PR，因此 PR 部分仅列出实际提供的 3 项，不补造至 10 项。数据源标为 `badlogic/pi-mono`，但条目指向 `earendil-works/pi`，下文按条目仓库生成链接；多数更新时间为 2026-12-31，缺少具体时间及时区，无法独立核验 24 小时窗口。

## 2. 社区热点 Issues

以下按潜在影响与开发者相关性排序。评论数仅代表讨论量；**关闭不等于问题已经修复**，现有摘要未提供关闭原因。

| Issue | 核心问题与重要性 | 社区反应与状态 |
|---|---|---|
| [#13906 更新可能误重置用户项目](https://github.com/earendil-works/pi/issues/13906) | 据报告，Git 包目录缺失自身 `.git` 时，`pi update`、`pi install -l` 可能在外层项目执行 `git reset --hard`，造成未提交修改丢失、分支回退。**涉及数据完整性，优先级最高。** | 1 条评论，已关闭；摘要未说明修复或恢复措施。 |
| [#13907 macOS FSEvents 路径上限与服务卡顿](https://github.com/earendil-works/pi/issues/13907) | 报告出现 `num_paths(4221) > MAX_NUM_PATHS`，最长事件循环停顿 **127.3 秒**，导致 Roam 断连、HTTP 请求超时。提示文件监听规模可能成为稳定性瓶颈。 | **4 条评论，为本批最多**；已关闭，未提供处理结论。 |
| [#13901 批量关闭技能监听器导致冻结](https://github.com/earendil-works/pi/issues/13901) | 在多会话、符号链接技能场景下，集中关闭监听器会导致 macOS 服务冻结数秒。提出同目录共享原生监听器的方向，与 #13907 共同指向监听资源管理问题。 | 2 条评论，已关闭。 |
| [#13929 grep 遇不可读文件丢弃匹配结果](https://github.com/earendil-works/pi/issues/13929) | ripgrep 即使找到匹配，也可能因权限错误返回退出码 2；据报告，工具因此丢弃有效结果，并输出绕过 50 KB 限制的完整 stderr。影响检索可靠性与上下文控制。 | 1 条评论，已关闭。 |
| [#13918 空响应体 HTTP 408 未触发自动重试](https://github.com/earendil-works/pi/issues/13918) | `openai-completions` 遇到 `408 status code (no body)` 时直接结束回合。说明上游错误格式差异可能影响代理任务的连续性。 | 2 条评论，已关闭。 |
| [#13905 RPC 关闭 stdin 后无法正常退出](https://github.com/earendil-works/pi/issues/13905) | 扩展对话框无超时时，关闭 stdin 可能无法结束 Pi；连接 stdio MCP 服务时还可能残留子进程。对 IDE、宿主应用和自动化集成尤其重要。 | 1 条评论，已关闭。 |
| [#13908 Gmail MCP 显示已连接但无法认证](https://github.com/earendil-works/pi/issues/13908) | UI 显示“Connected · 30 tools”，实际调用却要求认证，重新连接也不出现授权页。暴露出连接状态与可用状态不一致的问题。 | 2 条评论，已关闭。 |
| [#13930 `@capyup/pi-goal` 包安全报告](https://github.com/earendil-works/pi/issues/13930) | 报告者指出项目仓库及作者账号返回 404，并提交不安全行为报告。**仓库失联本身不能证明包恶意**，但值得核查扩展来源与维护状态。 | 1 条评论，已关闭；未提供安全定论。 |
| [#13913 允许插件贡献原生技能](https://github.com/earendil-works/pi/issues/13913) | 希望插件提供的技能复用原生提示格式、发现、去重和按需加载机制，减少插件与文件系统技能之间的割裂。 | 2 条评论，已关闭；未确认是否采纳。 |
| [#13914 对话内联显示图片](https://github.com/earendil-works/pi/issues/13914) | 工具结果图片目前只在 Steps 中显示，Markdown 图片则显示为链接。内联展示有助于截图检查、视觉调试和结果验收。 | **本批唯一开放 Issue**，0 条评论，仍待讨论。 |

以上 10 项均为 0 个 👍，尚不能据此判断广泛共识；关注度主要依据问题影响与讨论量。

## 3. 重要 PR 进展

本期仅有 **3 个 PR**，均为 CLOSED；以下描述的是提交内容，**不代表功能已进入主分支或正式版本**。

### [#13926 — Coding 侧栏隐藏会话](https://github.com/earendil-works/pi/pull/13926)
- 引入独立于 Pinned 的 Hidden 标记及筛选机制。
- 在会话菜单增加 **Hide / Unhide**，支持隐藏但不归档会话。
- 对应 [#13928](https://github.com/earendil-works/pi/issues/13928) 的侧栏整理需求，适合保留长期运行但低频访问的会话。

### [#13920 — 保持排队消息完整并支持立即发送](https://github.com/earendil-works/pi/pull/13920)
- 将 `AgentConversation.returned` 消息改为原子获取，避免多个标签页或设备把 Stop 返回的排队消息拆分到不同草稿。
- 增加 **Send now** 操作。
- 对应 [#13921](https://github.com/earendil-works/pi/issues/13921)，重点改善跨客户端一致性，减少消息“看似丢失”的情况。

### [#13911 — 上下文重建后继续缓存预热](https://github.com/earendil-works/pi/pull/13911)
- 修复 `turn_end` 处理器重建上下文后，缓存预热因消息对象身份变化而中断的问题。
- 对自定义消息与摘要改为比较内容，避免把新对象误判为对话内容变化。
- 对依赖扩展钩子、频繁重建上下文的工作流更有价值。

*注：PR 评论字段为 `undefined`，无法据此评价讨论热度。*

## 4. 功能需求趋势

### 插件从界面扩展走向工作流基础设施
需求覆盖[工作目录创建与清理](https://github.com/earendil-works/pi/issues/13925)、[原生技能贡献](https://github.com/earendil-works/pi/issues/13913)、[消息提交到接收的上下文传递](https://github.com/earendil-works/pi/issues/13915)，以及[服务端无状态模型调用](https://github.com/earendil-works/pi/issues/13902)。开发者希望插件能管理完整任务生命周期，而不只是增加界面入口。

### 多会话管理需要更精细的隔离与持久化
[隐藏会话](https://github.com/earendil-works/pi/issues/13928)、[按应用过滤工作区](https://github.com/earendil-works/pi/issues/13922)、[保留草稿项目选择](https://github.com/earendil-works/pi/issues/13917)等需求，反映出多项目、多应用使用下的侧栏噪声与状态保持问题。

### 文件监听与技能扫描成为性能焦点
除了 macOS 的两项卡顿报告，[WSL 下空闲页面持续扫描 Windows 盘技能目录](https://github.com/earendil-works/pi/issues/13910)也引发 CPU 占用与风扇噪声反馈。跨平台文件系统访问及监听器复用值得持续关注。

### 桌面与移动端体验需要补齐
用户希望获得[macOS 原生通知](https://github.com/earendil-works/pi/issues/13927)、[iOS PWA 返回导航](https://github.com/earendil-works/pi/issues/13923)、[大屏对话宽度适配](https://github.com/earendil-works/pi/issues/13904)，并将[聊天附件限制提高至 50 MiB](https://github.com/earendil-works/pi/issues/13916)。

### 模型可用性与协作权限需要准确呈现
[过滤 OpenCode Console 禁用模型](https://github.com/earendil-works/pi/issues/13909)强调“可选即应可用”；[在 A2A 提示中体现工作区权限](https://github.com/earendil-works/pi/issues/13903)及[空间所有者权限选择](https://github.com/earendil-works/pi/issues/13924)则体现协作场景对明确权限语义的需求。权限提示应与实际授权校验区分，不能互相替代。

## 5. 开发者关注点

- **先保护项目数据，再执行更新操作。** [#13906](https://github.com/earendil-works/pi/issues/13906) 提示，包目录与外层仓库的边界校验是高风险环节；相关工作流应保留备份，并关注后续修复说明。
- **重视异常情况下的可恢复性。** [自动重试](https://github.com/earendil-works/pi/issues/13918)、[RPC 退出](https://github.com/earendil-works/pi/issues/13905)和[grep 部分失败](https://github.com/earendil-works/pi/issues/13929)都说明：超时、权限错误及交互中断不应轻易演变为任务终止或资源残留。
- **减少“界面显示正常、实际不可用”的状态偏差。** [MCP 认证](https://github.com/earendil-works/pi/issues/13908)与[模型列表](https://github.com/earendil-works/pi/issues/13909)反馈均指向更准确的状态呈现和可执行的恢复入口。
- **扩展生态需要同时提升能力与可信度。** [插件技能接入](https://github.com/earendil-works/pi/issues/13913)体现能力诉求，[包安全报告](https://github.com/earendil-works/pi/issues/13930)则提醒使用者关注来源核验、维护状态及依赖审查。

**总体判断：**本期反馈更集中于“让多会话、插件化工作流稳定可靠”，而非单纯增加模型或界面功能。后续最值得跟踪的是高风险问题的明确处理结论，以及已关闭 PR 是否合并、何时随版本交付。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**2027-01-01｜[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

## 今日速览

今日动态集中在 **CI 稳定性、1.x 双引擎迁移，以及 Managed Agent 的团队协作与运行可靠性**；跨年时间戳导致的测试问题已有修复 PR 推进。功能侧，备份保留策略预览、团队工作区权限及会话共享是值得关注的增量，Web Shell 则持续优化等待状态与窄侧边栏体验。过去 24 小时无新 Release，另有 nightly 发布失败报告。

> **数据口径**：依据提供的 26 条 Issue 和 20 条 PR 摘要整理，PR 更新总量为 50 条。PR 评论数均缺失，不据此判断热度；`CLOSED` 不等于已合并或已随版本发布。

## 社区热点 Issues

| Issue | 重要性与主要内容 | 社区反应 / 当前状态 |
|---|---|---|
| **[① #23492：交互式 E2E 测试失败](https://github.com/QwenLM/qwen-code/issues/23492)** | 涉及阻断型 `UserPromptSubmit` hook 等交互行为，关系到代理执行流程的回归保障。 | **70 条评论，OPEN**，是所列 Issue 中讨论量最高的一项；但为机器人临时报告，是否仍有效需结合最新主干 CI 判断。 |
| **[② #23581：会话列表 live-overlay 测试稳定性](https://github.com/QwenLM/qwen-code/issues/23581)** | 涉及持久化基线复用及 live-only 更新时避免重复读盘，兼顾正确性和性能。 | **P1、审核中，4 条评论**。巡检要求先区分随机失败与确定性缺陷，不能将真实 Bug 当作 flaky test 处理。 |
| **[③ #23547：1.x beta 迁移兼容性跟踪](https://github.com/QwenLM/qwen-code/issues/23547)** | 汇总 Legacy 与 Next 引擎间的兼容缺口，是现有 0.x 用户升级的重要观察入口。 | **P1、OPEN，2 条评论**；目前仍处于迁移事项跟踪阶段。 |
| **[④ #23450：发布支持双引擎切换的 1.x 预发布包](https://github.com/QwenLM/qwen-code/issues/23450)** | 提议在现有 npm 包内同时提供新旧运行时，通过 `--engine=next\|legacy` 切换，降低试用与回退成本。 | **待分诊、需讨论，2 条评论**；尚不能视为已确定的发布方案。 |
| **[⑤ #23558：截断回复在原 assistant turn 内续写](https://github.com/QwenLM/qwen-code/issues/23558)** | 面向自托管模型，提议达到长度上限后不关闭当前 assistant turn，以改善续写效果。 | **P2、OPEN，5 条评论**。提交者引用了研究结果，但数据未提供维护者结论或验证情况。 |
| **[⑥ #23473：单个外部 Worker 支持多个独立工作区](https://github.com/QwenLM/qwen-code/issues/23473)** | 希望复用预热 Worker 服务多个项目，同时受容量与信任策略约束，具有降低资源开销的潜力。 | **P2、需讨论，4 条评论**；核心权衡是资源复用与工作区隔离。 |
| **[⑦ #23449：Desktop 重启后 UI 设置丢失](https://github.com/QwenLM/qwen-code/issues/23449)** | 字号、聊天宽度、面板状态等无法持久保存；报告将原因指向临时 daemon 端口导致浏览器 origin 变化。 | **P2、审核中，3 条评论**；属于影响日常使用连续性的体验问题。 |
| **[⑧ #23556：南亚文字的 Unicode 规范化导致编辑匹配失败](https://github.com/QwenLM/qwen-code/issues/23556)** | 模型侧 NFC 文本与文件原始字符表示不一致，可能令编辑工具找不到目标字符串，影响多语言代码与文档处理。 | **P2、OPEN，2 条评论**；覆盖孟加拉语、旁遮普语、奥里亚语、阿萨姆语和印地语。 |
| **[⑨ #23483：后台唤醒 Turn 忽略会话模型设置](https://github.com/QwenLM/qwen-code/issues/23483)** | 自动化、通知、`/loop` 等触发的 Turn 未遵循会话的模型与推理强度配置，影响行为及成本可预期性。 | **P1、CLOSED，2 条评论**；仍需通过关联变更和发布记录确认交付情况。 |
| **[⑩ #23562：nightly 发布失败](https://github.com/QwenLM/qwen-code/issues/23562)** | `v0.35.1-nightly.20261231.41d5fb11` 发布流程的 `integration_none`、`integration_docker` 作业失败，影响尝鲜版本交付。 | **OPEN、ready-for-agent，2 条评论**；不能将该标签视为成功发布的新版本。 |

## 重要 PR 进展

以下 10 项在数据快照中均为 **OPEN**，描述的是拟议变更，并非已发布能力。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| **[① #23583：修正 live session 测试时间戳](https://github.com/QwenLM/qwen-code/pull/23583)** | 将固定的 2027-01-01 时间戳改为动态生成，使其晚于初始活动时间与当前时间。 | 消除跨年后时间假设失效带来的测试失败。 |
| **[② #23584：备份保留策略 dry-run](https://github.com/QwenLM/qwen-code/pull/23584)** | 增加 `qwen backup prune --dry-run --keep-last <N>`，支持本地目录及阿里云 OSS 仓库。 | 只预览保留快照与候选清理对象，不执行删除，便于安全评估策略。 |
| **[③ #23587：按 UTC 日、周、月预览保留策略](https://github.com/QwenLM/qwen-code/pull/23587)** | 在数量保留之外扩展日历周期策略预览。 | 为长期备份管理提供更细粒度控制；**依赖 #23584**，需按顺序推进。 |
| **[④ #23579：本地团队工作区授权](https://github.com/QwenLM/qwen-code/pull/23579)** | 管理员可授予 Reader、Operator 权限；Operator 可创建空会话，新会话默认仅创建者可见。 | 将工作区访问权与会话隐私区分开来。 |
| **[⑤ #23580：团队会话共享与操作审计](https://github.com/QwenLM/qwen-code/pull/23580)** | 增加授权工作区范围内的团队会话共享与审计能力。 | 推进多用户协作治理；**依赖 #23579**，两项应结合评审。 |
| **[⑥ #23575：补齐新 CLI 的 ACP 子代理能力](https://github.com/QwenLM/qwen-code/pull/23575)** | 在工作区资源快照中报告 Linux shell 进程根信息，并热同步辅助模型路由。 | 改善进程可观测性，以及新运行时的配置同步与能力对齐。 |
| **[⑦ #23577：终止输入已丢失的后台唤醒 Turn](https://github.com/QwenLM/qwen-code/pull/23577)** | 区分 Store 确认输入缺失与其他读取失败，处理无法取得输入的后台 Turn。 | 避免自动化和通知触发的任务停留在无效生命周期中。 |
| **[⑧ #23571：减少 Event Inbox 扫描的重复同步解析](https://github.com/QwenLM/qwen-code/pull/23571)** | 缓存已解析设置，减少全表扫描时重复的配置解析及逐行工作区可见性查询。 | 降低 daemon 扫描开销，面向后台任务与事件规模增长。 |
| **[⑨ #23588：统一 Web Shell 定时等待展示](https://github.com/QwenLM/qwen-code/pull/23588)** | 统一限流退避等前台定时等待在摘要、工具卡片、轮询历史及导出 HTML 中的呈现。 | 让用户更容易判断代理是在等待、执行还是停滞。 |
| **[⑩ #23569：窄侧边栏保留标题与菜单](https://github.com/QwenLM/qwen-code/pull/23569)** | 空间不足时，将后台任务与 PR 状态移到下方，优先保留会话标题和操作入口。 | 改善高信息密度布局；属于分层 PR 系列的第一部分。 |

## 功能需求趋势

- **平滑迁移优先于直接切换新引擎。** 双引擎发行、显式切换与兼容性清单共同指向“可试用、可回退”的升级路径。参考：[迁移跟踪 #23547](https://github.com/QwenLM/qwen-code/issues/23547)、[双引擎提案 #23450](https://github.com/QwenLM/qwen-code/issues/23450)。
- **Managed Agent 需要兼顾资源效率与行为一致性。** 需求涵盖 Worker 多工作区复用、项目规则继承，以及前台命令执行期间立即处理纠正消息。参考：[#23473](https://github.com/QwenLM/qwen-code/issues/23473)、[#23466](https://github.com/QwenLM/qwen-code/issues/23466)、[#23467](https://github.com/QwenLM/qwen-code/issues/23467)。
- **模型支持正从“能连接”走向“运行语义适配”。** 自托管模型的截断续写方式、后台 Turn 对模型和推理配置的遵循，成为新的关注点。参考：[#23558](https://github.com/QwenLM/qwen-code/issues/23558)、[#23483](https://github.com/QwenLM/qwen-code/issues/23483)。
- **日常交互的可配置性仍有缺口。** Desktop 设置持久化、终端历史滚轮步长都直接影响长期使用体验。参考：[#23449](https://github.com/QwenLM/qwen-code/issues/23449)、[#23564](https://github.com/QwenLM/qwen-code/issues/23564)。
- **集成需求继续扩展，但当前信号较分散。** 包括补充 Web Search MCP 服务文档，以及修复 SDK 会话 fork 后的恢复标识问题，尚不足以判断某一集成方向占主导。参考：[#23557](https://github.com/QwenLM/qwen-code/issues/23557)、[#23528](https://github.com/QwenLM/qwen-code/issues/23528)。

## 开发者关注点

1. **先保证 CI 信号可信。** 主干失败报告覆盖 E2E、Java SDK、Desktop 等多个环节，需要区分产品回归、测试时间假设和基础设施故障，避免自动报告噪声拖慢开发。参考：[#23492](https://github.com/QwenLM/qwen-code/issues/23492)、[#23455](https://github.com/QwenLM/qwen-code/issues/23455)、[#23545](https://github.com/QwenLM/qwen-code/issues/23545)。

2. **代理任务必须能收敛、能公平调度。** 重复成功的只读 shell 调用仍可能循环，高频定时任务也可能长期挤占日报任务；“没有报错”并不代表任务正常推进。参考：[#23463](https://github.com/QwenLM/qwen-code/issues/23463)、[#23535](https://github.com/QwenLM/qwen-code/issues/23535)，两项均已关闭。

3. **会话与运行环境的恢复语义需要稳定。** SDK fork 后的会话 ID、Worker 被删除后的容器重建，都涉及宿主应用能否可靠接续任务。参考：[#23528](https://github.com/QwenLM/qwen-code/issues/23528)、[#23421](https://github.com/QwenLM/qwen-code/issues/23421)，两项均已关闭。

4. **基础工具正确性不能只覆盖英文与默认环境。** Unicode 规范化导致编辑失败，说明文本工具仍需覆盖模型输出与磁盘内容表示不同的场景。参考：[#23556](https://github.com/QwenLM/qwen-code/issues/23556)。

**后续重点观察**：跨年测试修复后主干 CI 是否恢复稳定、1.x 迁移清单是否收敛，以及团队权限和备份预览系列 PR 的实际合并与发布情况。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2027-01-01**

> **数据说明**：所提供的数据来源标注为 `Hmbown/DeepSeek-TUI`，但全部 PR 均指向 `codewhale-hq/Codewhale`。本日报按所给条目整理，链接指向后者，不推断两仓库的关联。统计窗口沿用输入的“过去 24 小时”口径。

## 1. 今日速览

今日未提供新版本或更新的 Issue，共有 **13 条 PR 更新，其中 12 条开放、1 条关闭**。开发重点集中在 CI 提速与 nightly 安装准备、会话异步状态隔离，以及引擎序列化性能优化。最新 PR 明确说明 **nightly 通道仍未启用**，相关构建与安装工作尚不能视为已上线功能。参见 [#8085](https://github.com/codewhale-hq/Codewhale/pull/8085)、[#8086](https://github.com/codewhale-hq/Codewhale/pull/8086)。

## 2. 社区热点 Issues

本次数据中，过去 24 小时内更新的 **Issue 为 0 条**，因此无法筛选 10 个热点 Issue，也无法判断 Issue 讨论热度。

PR 摘要提及了以下关联议题，但未提供其正文或互动数据，仅作追踪入口：

- **模型选择器信息展示**：[Issue #8051](https://github.com/codewhale-hq/Codewhale/issues/8051) 被 PR #8075 标记为修复对象，涉及区分模型服务提供方与模型开发方。
- **引擎性能优化**：[Issue #7902](https://github.com/codewhale-hq/Codewhale/issues/7902) 被 PR #8083 引用，本次仅覆盖其中一个优化切片。

**社区反应说明**：所有 PR 的评论数均为 `undefined`，不能视为零评论；提供的 👍 均为 0，现有数据不足以衡量社区认可度或争议程度。

## 3. 重要 PR 进展

以下 10 项均处于 **OPEN** 状态；描述的是拟议改动，不代表已合并或发布。

| PR | 功能或修复内容 | 重要性 |
|---|---|---|
| [#8086 修复 nightly 重装并允许 CI 重试](https://github.com/codewhale-hq/Codewhale/pull/8086) | 重装时补齐缺失的启动器与管理组件；改善 Windows 启动器安装路径保持和可执行文件复用；保留折叠变更的归属信息，并支持 CI 重试。 | 补强安装与发布流程的可靠性；摘要明确 nightly 仍未启用。 |
| [#8085 优先运行低成本 CI 检查、复用构建](https://github.com/codewhale-hq/Codewhale/pull/8085) | 将格式、变更日志、预算与本地化检查放到耗时任务之前并行执行，减少重复编译；准备独立 nightly 通道。 | 缩短失败反馈周期，减少 CI 资源浪费。通道准备不等于正式开放。 |
| [#8084 集成性能改动并修复会话历史等问题](https://github.com/codewhale-hq/Codewhale/pull/8084) | 基于 #8081 纳入 #8083，并修复延迟读取、会话索引及减少动态效果相关行为。 | 是多项修复的集成节点，需关注分支顺序与审查结果。 |
| [#8083 引擎句柄插入时仅序列化一次](https://github.com/codewhale-hq/Codewhale/pull/8083) | 减少 `HandleStore::insert` 在长度、预览、哈希与保留字节数计算中的重复序列化或复制。 | 直接针对引擎内部重复工作；尚无所给数据支持量化性能收益。 |
| [#8082 隔离 VS Code 异步聊天选择状态](https://github.com/codewhale-hq/Codewhale/pull/8082) | 将加载、发送、编辑器结果与流回调绑定至所属会话选择或流实例，避免旧请求写入当前会话并关闭其流。 | 修复跨会话状态污染，关系到聊天内容正确性与 IDE 使用可靠性。 |
| [#8081 保留前序贡献并修复 Fleet、搜索与终端控制](https://github.com/codewhale-hq/Codewhale/pull/8081) | 保留模型选择器与 doctor 相关 PR 的合并记录，同时处理 Fleet 读取、搜索及终端控制问题。 | 兼顾功能修复与贡献保留；需等待 #8072 合入后调整目标分支。 |
| [#8080 退役网站侧 provider registry](https://github.com/codewhale-hq/Codewhale/pull/8080) | 计划移除网站端旧注册表；摘要说明 0.10.6 引擎已不再依赖它。 | 涉及旧客户端兼容性，当前要求保持草稿，等待发布负责人确认最后的注册表响应。 |
| [#8078 保留暂存草稿并明确使用限制](https://github.com/codewhale-hq/Codewhale/pull/8078) | 涉及未完成草稿保留，以及文件、会话、Fleet、终端限制的明确表达，带有中文本地化标签。 | 关注工作内容不丢失和产品边界可理解性；目前仍是依赖 #8072 的草稿。 |
| [#8077 拆分 TUI doctor 模块](https://github.com/codewhale-hq/Codewhale/pull/8077) | 将诊断报告、旧状态、设置状态、端点诊断及其测试从 `lib.rs` 移至独立模块。 | 按摘要，主文件从 22,863 行降至 15,936 行；属于纯代码搬迁，重点是可维护性而非新增功能。 |
| [#8075 模型选择器区分服务商与开发方](https://github.com/codewhale-hq/Codewhale/pull/8075) | `/model` 每行同时展示运行模型的 provider 与构建模型的 maker，并依据模型元数据解析归属。 | 降低模型来源混淆，提升多服务商环境下的选择透明度。 |

## 4. 功能需求趋势

**由于没有 Issue 数据，无法据此认定“社区最关注”的需求。以下仅从全部 PR 提炼开发方向，不作热度排名。**

- **交付效率与安装可靠性**：低成本检查前置、构建复用、CI 重试和 nightly 安装修复形成连续投入。另有每日 06:00 UTC 构建未签名 CLI 产物的提案，但不能据此认定已启用定时构建或 nightly 通道。参见 [#8085](https://github.com/codewhale-hq/Codewhale/pull/8085)、[#8086](https://github.com/codewhale-hq/Codewhale/pull/8086)、[#8074](https://github.com/codewhale-hq/Codewhale/pull/8074)。
- **IDE 与会话状态正确性**：改动覆盖 VS Code 异步回调、会话历史与索引，以及 Fleet 读取，重点是切换上下文后的状态隔离。参见 [#8082](https://github.com/codewhale-hq/Codewhale/pull/8082)、[#8084](https://github.com/codewhale-hq/Codewhale/pull/8084)、[#8081](https://github.com/codewhale-hq/Codewhale/pull/8081)。
- **性能与代码可维护性**：一方面削减引擎重复序列化，另一方面拆分大型 TUI 文件，兼顾运行成本与后续维护成本。参见 [#8083](https://github.com/codewhale-hq/Codewhale/pull/8083)、[#8077](https://github.com/codewhale-hq/Codewhale/pull/8077)。
- **模型信息透明度与兼容迁移**：模型展示更明确，同时谨慎退役旧注册表；目前没有足够证据表明本轮重点是新增模型支持。参见 [#8075](https://github.com/codewhale-hq/Codewhale/pull/8075)、[#8080](https://github.com/codewhale-hq/Codewhale/pull/8080)。
- **终端体验与本地化表达**：包括 Witty Terminal 的括号粘贴信任适配、草稿保留，以及本地化更新通知文档。参见 [#8076](https://github.com/codewhale-hq/Codewhale/pull/8076)、[#8078](https://github.com/codewhale-hq/Codewhale/pull/8078)、[#8079](https://github.com/codewhale-hq/Codewhale/pull/8079)。其中 #8079 已关闭，但数据未说明是否合并。

## 5. 开发者关注点

以下为 PR 描述体现的工程痛点，并非评论区高频反馈统计：

1. **避免异步结果“串会话”**：旧请求和流回调必须归属于原会话，不能影响当前选择。[#8082](https://github.com/codewhale-hq/Codewhale/pull/8082)
2. **让 CI 更快失败、减少重复编译**：检查顺序、构建复用和重试能力是当前交付链路的主要优化点。[#8085](https://github.com/codewhale-hq/Codewhale/pull/8085)、[#8086](https://github.com/codewhale-hq/Codewhale/pull/8086)
3. **控制多分支集成风险**：多项后续 PR 依赖 #8072，并要求按顺序集成、调整目标分支和保留贡献记录。[#8081](https://github.com/codewhale-hq/Codewhale/pull/8081)、[#8084](https://github.com/codewhale-hq/Codewhale/pull/8084)
4. **迁移不能牺牲旧客户端**：注册表退役需要明确的兼容性确认，而不是仅凭新引擎已不依赖就立即移除。[#8080](https://github.com/codewhale-hq/Codewhale/pull/8080)
5. **减少隐性使用成本**：保留草稿、明确限制、区分模型服务商与开发方，都在改善开发者对工具行为的预期。[#8078](https://github.com/codewhale-hq/Codewhale/pull/8078)、[#8075](https://github.com/codewhale-hq/Codewhale/pull/8075)

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*