# AI CLI 工具社区动态日报 2026-11-30

> 生成时间: 2026-11-30 04:30 UTC | 覆盖工具: 9 个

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
**日期：2026-11-30｜范围：所提供的过去 24 小时社区记录**

> **统计口径：** Issues、PR 数量为本批数据中的更新条目数，不等同于当日新增数或仓库总量；分析包含仓库覆盖的 CLI、桌面端及 Web 工作流。PR 关闭不代表已合并，单条问题反馈不代表普遍缺陷。

## 一、生态全景

本批 9 个工具共记录 **27 条 Issue、9 条 PR，无新 Release**，工作重点明显偏向可靠性、交互体验与执行基础设施，而非新增模型支持。Claude Code、Codex 与 OpenCode 的反馈共同表明，用户关心的不只是代理能否执行任务，还包括能否持续运行、及时取消、恢复会话和控制资源消耗。工具的使用边界也在从终端扩展到桌面、Web 与移动端，跨入口状态和配置一致性随之成为挑战。与此同时，多会话编排、Hooks、上下文指标和跨项目自动化需求，显示部分用户正将 AI CLI 从个人助手嵌入更复杂的开发工作流。

## 二、各工具活跃度对比

| 工具 | Issues | PR | Release 情况 | 今日主要动态 |
|---|---:|---:|---|---|
| **Claude Code** | 12 | 0 | 无新发布 | 凭据处理、Windows 并发性能、多会话与配置需求 |
| **OpenAI Codex** | 9 | 1 | 无新发布 | 桌面执行可靠性、模型行为、会话恢复与 Hooks |
| **Gemini CLI** | 0 | 1 | 无新发布 | 共享引用序列化与遥测兼容性修复 |
| **GitHub Copilot CLI** | 0 | 0 | 无活动记录 | — |
| **Kimi Code CLI** | 0 | 0 | 无活动记录 | — |
| **OpenCode** | 5 | 4 | 无新发布 | 会话停滞、资源占用、跨平台兼容与测试 |
| **Pi** | 1 | 1 | 无新发布 | TUI 预填输入光标修复 |
| **Qwen Code** | 0 | 2 | 无新发布 | 移动端 Web Shell、Managed Agent 执行链路 |
| **DeepSeek TUI** | 0 | 0 | 无活动记录 | — |
| **合计** | **27** | **9** | **无新发布** | **6 个工具有更新记录** |

**读数要点：**
- Claude Code 的 Issue 最多，占本批总量约 **44%**；OpenCode 的 PR 最多，占约 **44%**。
- Claude Code、Codex、OpenCode 合计贡献 **26/27 条 Issue**，是今日可见用户反馈的主要来源。
- “无活动记录”仅反映本次窗口，不能据此判断项目停止维护或长期活跃度较低。

## 三、共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与技术信号 |
|---|---|---|
| **长任务可靠性与生命周期管理** | Codex、OpenCode、Qwen Code | Codex 出现遗留 helper 阻塞、终端环境未就绪；OpenCode 会话停滞且无法终止；Qwen 调整 Turn 执行与取消信号路径。共同关注启动、执行、取消和资源回收的完整链路。 |
| **多会话与自动化编排** | Claude Code、Codex、OpenCode | Claude 希望按介入优先级调整分屏、跨入口回答交互问题；Codex 请求完善提示来源和恢复 Hooks；OpenCode 希望跨项目统一查看自动化任务。 |
| **状态透明度与可观测性** | Claude Code、Codex、Gemini CLI | Claude 请求暴露实际自动压缩窗口；Codex 报告 helper 状态与实际可用性不一致；Gemini 修复遥测对象序列化。分别对应上下文、运行状态和遥测数据的可信度。 |
| **跨平台与交互可用性** | Claude Code、Codex、OpenCode、Pi、Qwen Code | 覆盖 Windows 输入延迟、macOS 辅助进程超时、Safari 兼容、TUI 光标和移动端软键盘遮挡。问题横跨不同交互层，不能仅靠模型升级解决。 |
| **安全边界与执行效率的平衡** | Claude Code、Codex | Claude 出现敏感配置输出进入会话的报告；两者均有安全限制准确性相关反馈，Codex 另有减少过度防御与过度设计的诉求。目标应是更准确、可解释的边界，而非取消安全检查。 |

需要区分：上述方向混合了**用户需求、故障报告和开发中改动**，不代表所有工具都已交付对应能力。

## 四、差异化定位分析

以下定位依据今日样本中的工作重心，不代表产品完整能力或官方战略。

| 工具 | 功能侧重 | 对应用户场景 | 技术路线信号 |
|---|---|---|---|
| **Claude Code** | 多会话协作、配置复用、上下文管理 | 多项目开发、需要 agents/skills 与团队规范一致生效的用户 | 强调本地配置与多个产品入口的衔接，同时暴露权限、实时鉴权和凭据处理边界 |
| **Codex** | 桌面执行、Computer Use、终端与云端衔接 | 混合使用本地项目、桌面上下文与云任务的开发者 | helper 进程、环境初始化、会话 Hooks 和 MCP 集成形成较长执行链路 |
| **OpenCode** | 本地模型工具调用、跨项目自动化、跨平台运行 | 使用 Ollama 等本地模型、需要灵活工作流的开发者 | 样本体现多模型适配与多平台维护并行，可靠性依赖消息处理、超时策略和原生模块测试 |
| **Gemini CLI** | 基础工具正确性、遥测兼容性 | 依赖遥测观测和企业集成的场景 | 今日仅见底层序列化修复，无法推断更广泛功能重心 |
| **Pi** | 键盘优先的 TUI 交互 | 高频使用命令与选择器的终端用户 | 从通用输入组件修正上层体验，关注交互一致性 |
| **Qwen Code** | 移动端 Web 入口、Managed Agent 执行基础设施 | 移动访问及托管代理执行场景 | 一端改善浏览器交互，一端解耦 Turn 与事件流；后者尚未改变现有部署行为 |

**Copilot CLI、Kimi Code CLI、DeepSeek TUI：** 本日无活动样本，不宜据此推断差异化定位或技术路线。

## 五、社区热度与成熟度

### 1. 活跃度：反馈量与代码更新呈现不同分布

- **Claude Code：需求与问题输入最密集。** 12 条 Issue 包含 7 条 Bug、5 条功能需求，但没有同期 PR 更新，无法据此评估响应速度。
- **Codex：反馈覆盖面广。** 9 条 Issue 涉及桌面执行、模型行为和 CLI 集成；唯一 PR 已关闭，但未确认合并。
- **OpenCode：问题与代码更新同时较多。** 5 条 Issue、4 条 PR，覆盖会话、兼容性、模型等待策略与 UI，是本窗口中代码更新条目最多的工具。
- **Gemini CLI、Pi、Qwen Code：更新较聚焦。** 分别体现基础可靠性修复、单点交互修复，以及两项开发中改造，不宜简单解释为迭代较慢。

### 2. 热度：有活动，但没有明显的广泛讨论证据

本批互动整体偏低。Codex [#64666](https://github.com/openai/codex/issues/64666) 有 **1 条评论、1 个赞**；Claude Code 全部 Issue 均为零评论、零赞；OpenCode 每条 Issue 有 1–2 条评论，但均无赞。

因此，当前更适合比较**议题分布和可见更新量**，不适合据此排名用户规模、社区共识或产品口碑。

### 3. 成熟度：已有工程化信号，但缺少交付证据

- OpenCode 提议恢复 Windows 单元测试发布门禁，是质量保障方面的积极信号，但 PR 尚未合并。
- Pi 同日报告问题并提出修复，体现较短的提案链路，尚不等于修复已经交付。
- Qwen Code 仍在进行执行基础设施改造，但当前部署行为不变。
- 全部工具均无新 Release，且缺少测试结果、合并时间和修复周期数据，**不足以可靠判断谁最成熟或迭代最快**。

## 六、值得关注的趋势信号

### 1. 竞争维度正从“能执行”转向“执行过程可控”

会话卡死、无法取消、helper 遗留和环境等待，说明代理运行时本身已成为关键工程层。

**开发者参考：** 选型测试应加入长任务、取消重试、终端重启恢复及异常后的资源释放，而不只比较短任务完成率。

### 2. 多代理工作流需要管理人的注意力

Claude 的优先级分屏需求、跨入口交互，以及 Codex 的提示来源 Hooks，表明用户开始关心“哪个任务需要我介入”，而非单纯增加并发会话。

**开发者参考：** 编排系统应明确区分运行中、等待授权、等待回答和已完成状态，并保留消息来源。

### 3. 集成契约正变得与模型能力同样重要

配置继承、上下文指标、会话恢复事件、MCP 环境变量及跨项目任务列表，都是围绕工具集成边界的需求。

**开发者参考：** 团队级采用应评估配置优先级、API/Hook 语义和鉴权机制的稳定性，避免自动化依赖不明确的行为。

### 4. 多入口扩张正在放大一致性成本

桌面、Web、移动端与终端带来更多使用方式，也增加进程、权限、环境及 UI 兼容问题。

**开发者参考：** 按团队实际使用的“操作系统 × 入口 × 模型后端”建立验证矩阵，不应将某一入口可用视为整体可用。

### 5. 安全质量需要同时衡量泄密风险与误拦截成本

敏感配置进入会话与安全限制准确性反馈，分别代表边界不足和边界过宽的风险。

**开发者参考：** 在代理工作流中加入敏感输出最小化、脱敏和授权控制，同时保存可复现任务样本，以便区分策略限制、模型行为与工具故障。

---

**综合判断：** 今日最值得关注的不是模型扩容，而是 **代理运行时可靠性、多会话编排和集成契约**。技术选型宜优先验证工具在真实平台上能否稳定执行、可靠退出、恢复状态，并提供足够的诊断信息；单日 Issue 或 PR 数只能作为跟踪线索，不能替代这些验证。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-11-30｜基于所提供的 PR、Issue 样本**

> **口径说明：**PR 评论数均为 `undefined`，👍均为 0，因此无法验证其真实热度排名或“评论活跃度”。以下以 **Issue 讨论强度、同类改进的集中程度及近期更新**判断关注方向，不将列表顺序视为热度排名。所展示的 20 个 PR 均为 **OPEN**，未见已合并或 Draft 标记。

## 1. 热门 Skills 排行：8 个重点关注方向

以下为关注优先级参考，而非按 PR 评论数得出的严格榜单。“讨论热点”综合相关 Issue 与 PR 内容归纳。

| Skill / 代表 PR | 功能与本次变化 | 社区关注点 | 当前状态 |
|---|---|---|---|
| **skill-creator**：[PR #1298](https://github.com/anthropics/skills/pull/1298) | 创建、评估和优化 Skill；修复评估隔离、Windows 兼容及运行时错误处理 | **触发率评估是否可信**。相关 [Issue #556](https://github.com/anthropics/skills/issues/556) 有 13 条评论、7 👍，[#1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论，均反馈异常低触发率；另有打包和 YAML 解析修复 | **OPEN**；更新于 9 月 16 日 |
| **docx**：[PR #1792](https://github.com/anthropics/skills/pull/1792) | Word 文档处理；将 LibreOffice 超时报告为错误，并检查修订标记是否真正清除 | **避免“报告成功、文件却有问题”**。另有孤立批注检测提案，以及 [Issue #2018](https://github.com/anthropics/skills/issues/2018) 报告 XML 损坏风险 | **OPEN**；更新于 11 月 1 日 |
| **webapp-testing**：[PR #1980](https://github.com/anthropics/skills/pull/1980) | Web 应用测试辅助；提议避免通过 `shell=True` 启动服务 | **测试执行安全性与元素识别准确性**。该 PR 针对命令注入风险；另有 [PR #1976](https://github.com/anthropics/skills/pull/1976) 修正 textarea、select 的识别结果 | **OPEN**；更新于 11 月 1 日 |
| **mcp-builder**：[PR #1742](https://github.com/anthropics/skills/pull/1742) | MCP 服务构建与连接；适配 MCP ≥2 的客户端导入和自定义 HTTP 请求头 | **上游 SDK 变化带来的兼容性断裂**，尤其是连接脚本与鉴权配置 | **OPEN**；更新于 10 月 8 日 |
| **claude-api**：[PR #1950](https://github.com/anthropics/skills/pull/1950) | Claude API 使用指导；更新 Python SDK 对 `pause_turn` 自动恢复的说明 | **文档与 SDK 行为同步、控制上下文成本**。[Issue #1487](https://github.com/anthropics/skills/issues/1487) 另报告一次注入约 156k tokens 的问题，获 5 条评论 | **OPEN**；更新于 11 月 10 日 |
| **xlsx**：[PR #2019](https://github.com/anthropics/skills/pull/2019) | Excel 重算与外部链接风险检查；识别工作表级名称和间接别名引用 | **减少风险检测漏报**，提高复杂工作簿处理的可靠性 | **OPEN**；更新于 11 月 3 日 |
| **notion-spec-to-implementation**：[PR #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆解为实施任务、验收标准及进度跟踪；同一 PR 还提交了简历审计 Skill | **从规格到执行的工作流自动化**。功能方向明确，但缺少可量化讨论热度 | **OPEN**；更新于 10 月 15 日 |
| **md2video-audio**：[PR #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经幻灯片流程转换为带配音的 MP4 视频 | **文档内容多模态再利用**，扩展 Skills 在内容生产中的应用；“零成本”等描述属于提交者主张 | **OPEN**；更新于 9 月 15 日 |

**整体信号：**当前可见贡献不只是新增 Skill，更集中于修复现有 Skills 的评估、兼容性、安全与输出正确性问题。

## 2. 社区需求趋势

### ① 可信分发与 Agent 治理：讨论最集中的议题
[Issue #492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论、3 👍**居所展示 Issues 首位，关注社区 Skill 使用 `anthropic/` 命名空间可能造成的官方身份混淆。

这首先是**生态治理需求**，而非单纯的新 Skill 需求；相关能力方向包括来源验证、权限边界、策略执行与审计。[agent-governance 提案 #412](https://github.com/anthropics/skills/issues/412) 也涉及威胁检测、信任评分和审计轨迹，但该 Issue 已关闭，不能据此认定功能已落地。

### ② 企业级共享：从个人工具走向团队资产
[Issue #228](https://github.com/anthropics/skills/issues/228) 获 **17 条评论、8 👍**，要求组织内直接共享 Skills，替代下载文件、通过聊天工具发送、再手动上传的流程。

核心诉求是**共享技能库与便捷分发**，属于平台能力需求，而非某一个业务 Skill。

### ③ Skill 质量工程：先解决“能否正确触发和评估”
[Issue #556](https://github.com/anthropics/skills/issues/556) 与 [#1352](https://github.com/anthropics/skills/issues/1352) 分别反馈零触发率、并行评估串扰；[theme-factory Issue #2064](https://github.com/anthropics/skills/issues/2064) 则指出描述只讲“做什么”，没有说明“何时使用”。

社区需要的不只是生成 Skill，而是**可验证的触发条件、可信评测和可执行的描述规范**。

### ④ 长程 Agent 工作流：压缩记忆与交付质量门禁
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，希望压缩长期任务中的状态记录；[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，提出任务前校准、对抗式审查与交付验证，最近更新于 **11 月 25 日**。

这是样本中较明确的新 Skill 方向：**让 Agent 在长任务中更省上下文、更可控，并对最终交付负责**。

### ⑤ 文档与上下文可靠性：从“能生成”走向“可放心使用”
[docx Issue #2018](https://github.com/anthropics/skills/issues/2018) 报告无效 XML；[重复安装 Issue #189](https://github.com/anthropics/skills/issues/189) 获 **9 👍**，指出重复 Skills 占用上下文；[claude-api Issue #1487](https://github.com/anthropics/skills/issues/1487) 则报告超大上下文注入。

共同诉求是：**输出文件有效、加载内容适量、安装结果不重复**。

> 本样本不足以支持“代码审查或测试生成是最热门新方向”的判断；更强的证据指向治理、团队共享、评估可靠性与长程 Agent 质量控制。账号邮箱变更请求虽有 20 👍，但与 Skills 本身关联较弱，不纳入核心趋势。

## 3. 高潜力待合并 Skills / 改进

**无法确认哪些 PR“评论活跃”或即将合并。**以下按需求明确度、修改范围和最近更新筛选为重点观察项，不代表合并预测。

| 待合并项 | 值得关注的原因 | 判断边界 |
|---|---|---|
| [skill-creator 打包修复 #1681](https://github.com/anthropics/skills/pull/1681) | 修复独立运行打包脚本的导入错误，直接影响 Skill 发布流程；**11 月 19 日更新** | 更新较近，但无审核或合并承诺数据 |
| [skill-creator 评估修复 #1298](https://github.com/anthropics/skills/pull/1298) | 对应多个评估可信度痛点，具有基础设施层面的价值 | 跨平台与并发修改通常需要较充分验证 |
| [docx 输出验证 #1792](https://github.com/anthropics/skills/pull/1792) | 针对“超时仍报成功”和输出未验证问题，可靠性收益清晰 | 是否通过回归测试未知 |
| [xlsx 外部链接检测 #2019](https://github.com/anthropics/skills/pull/2019) | 修复具体漏报场景，修改目标明确；**11 月 3 日更新** | 缺少评审状态与测试结果 |
| [Pyxel 游戏开发 Skill #525](https://github.com/anthropics/skills/pull/525) | 覆盖创建、调试、无头运行、画面检查和状态验证；**11 月 1 日仍有更新**，是较完整的新能力提案 | 自 3 月开放至今，不能仅凭更新推断近期合并 |

## 4. Skills 生态洞察

**社区最集中的诉求，正从“增加更多 Skills”转向“让 Skills 来源可信、触发可测、执行可靠，并能在团队中安全复用”。**——主要依据：[可信分发 #492](https://github.com/anthropics/skills/issues/492)、[团队共享 #228](https://github.com/anthropics/skills/issues/228)、[评估可靠性 #556](https://github.com/anthropics/skills/issues/556)。

---

# Claude Code 社区动态日报
**日期：2026-11-30**  
数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)｜统计范围：所提供的过去 24 小时数据

## 一、今日速览

今日共收录 **12 条 Issue，其中 7 条 Bug、5 条功能需求**；无新 Release，也无更新的 PR。重点反馈涉及敏感凭据进入会话、Windows 多会话性能，以及跨组织 Artifact 实时监听失败；功能需求则集中于多会话协作、配置继承与上下文可观测性。

全部 Issue 均为 OPEN，且评论、👍 均为 0，以下按潜在影响与开发者相关性筛选，**不代表已形成社区热度或官方确认**。

## 二、社区热点 Issues

### 1. 敏感凭据可能随网络配置输出进入会话
**[#113060](https://github.com/anthropics/claude-code/issues/113060)**｜`bug` `linux` `security`

- **反馈内容**：用户称，按照 Claude 建议执行 `sudo cat /etc/netplan/*.yaml` 并粘贴输出后，配置中的密码进入了会话。
- **为何重要**：暴露出诊断命令建议与敏感输出脱敏之间的安全边界问题。读取系统配置前的风险提示、最小化输出和凭据过滤值得优先关注。
- **社区反应**：0 评论、0 👍；暂无处理结论，不能据此认定存在平台级凭据泄露。

### 2. Windows 并行会话导致输入延迟和系统变慢
**[#113054](https://github.com/anthropics/claude-code/issues/113054)**｜`bug` `windows` `tui` `performance`

- **反馈内容**：用户在 Windows Terminal 中运行多个 Claude Code 会话时，出现明显输入延迟和整机变慢，并提到使用 Fable 的场景。
- **为何重要**：多会话是并行开发的重要工作流，严重输入卡顿会直接削弱其可用性；仍需进一步定位终端、资源占用及运行环境的影响。
- **社区反应**：0 评论、0 👍，尚无其他用户复现信息。

### 3. 跨组织 Artifact 有编辑权限仍无法实时监听
**[#113062](https://github.com/anthropics/claude-code/issues/113062)**｜`bug` `has repro` `linux`

- **反馈内容**：用户可以发布、读取其他组织拥有的 Artifact，但实时 watch 失败，提示 `no live-channel credential`。
- **为何重要**：基础读写权限与实时通道鉴权表现不一致，可能阻碍跨组织协作。Issue 已标注提供复现步骤，但尚无修复结论。
- **社区反应**：0 评论、0 👍。

### 4. Desktop 希望按会话优先级分配分屏空间
**[#113061](https://github.com/anthropics/claude-code/issues/113061)**｜`enhancement` `desktop`

- **需求内容**：同一项目的多个 agent 会话不再始终等分窗口，而是为等待回复、权限确认或已完成的会话分配更多空间，同时保持所有窗格可输入。
- **为何重要**：反映多 agent 使用中的注意力管理需求：用户需要快速找到“当前需要我介入”的会话，而不只是增加可见窗口数量。
- **社区反应**：0 评论、0 👍，暂无实现讨论。

### 5. Projects 默认继承本地配置、agents 和 skills
**[#113053](https://github.com/anthropics/claude-code/issues/113053)**｜`enhancement`

- **需求内容**：希望 Projects 默认继承本地 `CLAUDE.md`、agents 和 skills，与日常会话保持一致。
- **为何重要**：配置复用直接影响项目切换成本，也关系到团队规范与个人工作流能否在不同入口中一致生效。
- **社区反应**：0 评论、0 👍。

### 6. 向 mods 暴露实际自动压缩窗口
**[#113056](https://github.com/anthropics/claude-code/issues/113056)**｜`enhancement`

- **需求内容**：建议在 `$.session.usage()` 中提供实际自动压缩窗口，例如 `context.autoCompactWindow`，与现有 token、窗口及百分比信息并列。
- **为何重要**：可帮助扩展状态栏更准确地展示上下文使用情况，让开发者判断何时可能触发压缩。
- **社区反应**：0 评论、0 👍；字段名称属于提案，并非已上线 API。

### 7. 允许 Claude Duet 处理待答交互问题
**[#113055](https://github.com/anthropics/claude-code/issues/113055)**｜`enhancement` `tui`

- **需求内容**：希望通过 Claude Duet 解决 Claude Code 中尚待回答的交互式问题。
- **为何重要**：若交互只能在原终端完成，工作流仍可能因等待输入而暂停；该提案关注跨入口交互闭环。
- **社区反应**：0 评论、0 👍，具体支持范围仍待讨论。

### 8. 塔防游戏开发提示被安全策略拦截
**[#113057](https://github.com/anthropics/claude-code/issues/113057)**｜`bug` `macos` `model`

- **反馈内容**：用户称塔防游戏开发请求被 `general_harms` 策略标记，并报告在其使用的两个模型上遇到类似情况。
- **为何重要**：游戏开发中的攻击、防御等术语可能需要更准确的语境识别。当前材料不足以判断具体触发原因或是否确属误判。
- **社区反应**：0 评论、0 👍，暂无验证结论。

### 9. macOS 下 `/feedback` 无法提交
**[#113059](https://github.com/anthropics/claude-code/issues/113059)**｜`bug` `macos` `tui`

- **反馈内容**：用户在 Ghostty、Claude Code `2.1.332` 环境下执行 `/feedback`，反馈停留在聊天中，未正常提交。
- **为何重要**：反馈入口异常会提高问题上报成本，也可能减少维护者获得诊断信息的机会。
- **社区反应**：0 评论、0 👍，尚无复现补充。

### 10. Web 端 GitHub 集成连接或切换仓库无响应
**[#113051](https://github.com/anthropics/claude-code/issues/113051)**｜`bug` `claude-code-web` `github-integration` `needs-info`

- **反馈内容**：用户在 GitHub 集成设置中尝试更换仓库，但界面无响应，并描述连接异常。
- **为何重要**：仓库接入是 Web 开发工作流的基础环节。不过当前描述较少，无法判断是授权、连接还是界面状态问题。
- **社区反应**：0 评论、0 👍；标记为 `needs-info`，需补充诊断信息。

## 三、重要 PR 进展

过去 24 小时提供的数据中，**无更新的 PR**，因此没有可列出的功能或修复进展，也无法据此判断上述 Issue 是否已有对应修复。

跟踪入口：[Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 四、功能需求趋势

今日 5 条功能需求呈现以下方向；由于均无互动，以下是**需求信号**，而非热度排名。

| 方向 | 需求信号与意义 | 相关 Issue |
|---|---|---|
| 多会话编排与交互闭环 | 从“同时运行多个会话”转向“优先呈现需要介入的会话，并能跨入口处理交互” | [#113061](https://github.com/anthropics/claude-code/issues/113061)、[#113055](https://github.com/anthropics/claude-code/issues/113055) |
| 配置一致性 | 希望 Projects 复用本地指令、agents 与 skills，减少重复配置 | [#113053](https://github.com/anthropics/claude-code/issues/113053) |
| 上下文可观测性 | 扩展开发者希望获得更贴近实际压缩行为的上下文指标 | [#113056](https://github.com/anthropics/claude-code/issues/113056) |
| 语音体验个性化 | 希望为不同对话配置不同朗读声音 | [#113058](https://github.com/anthropics/claude-code/issues/113058) |

## 五、开发者关注点

- **安全诊断不能忽视输出中的秘密**：涉及系统网络配置时，建议先筛选、脱敏再分享输出；若凭据已暴露，应优先轮换相关凭据。[#113060](https://github.com/anthropics/claude-code/issues/113060)
- **并行能力需要性能与界面共同支撑**：Windows 输入卡顿和 Desktop 分屏需求分别指向“运行得动”与“管理得好”两个层面。[#113054](https://github.com/anthropics/claude-code/issues/113054)、[#113061](https://github.com/anthropics/claude-code/issues/113061)
- **跨入口行为一致性值得关注**：Artifact 读写与监听、Projects 与普通会话配置之间的差异，会增加排障和迁移成本。[#113062](https://github.com/anthropics/claude-code/issues/113062)、[#113053](https://github.com/anthropics/claude-code/issues/113053)
- **错误与反馈链路需要更强可诊断性**：今日还有一条 Windows 请求报错仅提供请求 ID、缺乏细节的报告；结合反馈提交失败、GitHub 集成无响应，可见错误信息完整性值得持续跟踪。[#113052](https://github.com/anthropics/claude-code/issues/113052)、[#113059](https://github.com/anthropics/claude-code/issues/113059)、[#113051](https://github.com/anthropics/claude-code/issues/113051)

**今日判断：** 本批反馈的核心不是新增模型支持，而是让既有工作流更安全、更流畅、更一致。建议优先跟踪凭据处理风险、Windows 并发性能与跨组织实时鉴权问题的后续确认。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-11-30**  
**数据范围：** `openai/codex` 过去 24 小时更新记录：9 条 Issue、1 条 PR，全部 Issue 当前均为 OPEN。

## 1. 今日速览

今日反馈主要集中在桌面端可靠性与模型行为：macOS 出现截图辅助进程超时、Computer Use 进程占用及集成终端等待环境等问题，Windows 则有选择本地项目后云端准备失败的报告。CLI 侧需求聚焦会话恢复和 Hooks 事件完整性；唯一更新的 PR 涉及向本地 MCP HTTP header helper 传递指定环境变量，但目前仅能确认已关闭，不能确认已合并。

## 2. 社区热点 Issues

*本次数据仅有 9 条 Issue，以下全部列出，不补足至 10 条。整体互动较少，暂不足以判断社区广泛共识；其中 #64666 是唯一获得点赞的条目。*

| Issue | 主要反馈与关注价值 | 社区反应 |
|---|---|---|
| [#64666 模型过度防御、过度设计与责任回避](https://github.com/openai/codex/issues/64666) | 用户希望代理对已授权任务承担更多执行责任，减少不必要的防御性回应与过度设计。这直接关系到任务完成率、Token 成本和人工介入频率。 | **1 评论、1 👍**，为本批数据中唯一获赞的 Issue。 |
| [#64674 macOS Appshot 等待 115 秒后失败](https://github.com/openai/codex/issues/64674) | 据报告，截图 helper 长时间未确认启动，最终返回 `-1712`，既未得到截图，也未得到辅助功能文本；快捷键和 Add Context 两条入口均受影响。值得关注上下文采集链路的超时处理。 | 0 评论、0 👍，尚无公开讨论。 |
| [#64671 Computer Use 被遗留 helper 阻塞](https://github.com/openai/codex/issues/64671) | 用户称旧的 `SkyComputerUseService` 仍占用 `computeruse.sock`，而桌面日志显示受管 helper 可用，实际调用却超时。暴露出进程生命周期管理与状态检测不一致的风险。 | 0 评论、0 👍；与 #64674 为同一作者提交，不能视为多位用户交叉验证。 |
| [#64669 Windows 选择本地项目后云端准备失败](https://github.com/openai/codex/issues/64669) | 用户报告在 Windows 上选择任意本地项目文件夹后，ChatGPT Work 无法完成云端准备。若能复现，将影响本地项目到云端任务的核心启动流程。 | 0 评论、0 👍，影响范围待验证。 |
| [#64668 macOS 集成终端卡在 “Waiting for environment”](https://github.com/openai/codex/issues/64668) | 同一场景下，云桌面终端可用，但应用内集成终端无法就绪。这一区别有助于定位环境连接或初始化链路问题。 | 0 评论、0 👍，尚无修复反馈。 |
| [#64673 生物相关请求触发内容不可显示提示](https://github.com/openai/codex/issues/64673) | 用户认为部分生物相关问题触发了过于宽泛的安全限制。关注点在于安全边界的准确性与提示可解释性；现有摘要不足以判断具体请求是否被误拦截。 | 1 评论、0 👍。 |
| [#64670 CLI 对突然提出的问题回答质量不佳](https://github.com/openai/codex/issues/64670) | 用户反馈临时提出问题时难以获得满意答案，但摘要缺少具体复现案例。可作为上下文理解与交互质量的早期信号，暂不宜归因为特定模型缺陷。 | 1 评论、0 👍。 |
| [#64667 支持 OSC 7577，终端重启后恢复线程](https://github.com/openai/codex/issues/64667) | 希望在 Rex 服务重启后，在原窗格重新打开同一 Codex 线程。体现了终端工作流对会话持久化和自动恢复的需求，报告测试版本为 CLI `0.172.0`。 | 0 评论、0 👍。 |
| [#64665 完善提示来源与会话恢复 Hooks](https://github.com/openai/codex/issues/64665) | 请求在 `UserPromptSubmit` 中标明提示来源，并在线程恢复时触发 `SessionStart`。对多代理消息路由、自动化编排和生命周期管理具有直接价值。 | 0 评论、0 👍。 |

## 3. 重要 PR 进展

*本次仅有 1 条 PR 更新。*

### [#64672 允许本地 MCP HTTP header helper 接收指定环境变量](https://github.com/openai/codex/pull/64672)

- **状态：CLOSED**；数据未提供合并信息，不能视为已合并或已上线。
- **改动目标：** 本地 MCP HTTP header helper 运行在受限环境中，该提案允许其接收选定的宿主环境变量，例如 `HTTPS_PROXY`，同时继续限制其余环境变量。
- **开发价值：** 有望改善企业代理等网络环境下的 MCP 兼容性，并保留环境隔离边界。
- **讨论情况：** 评论数未提供，0 👍。

## 4. 功能需求趋势

1. **桌面端执行链路的可靠性优先级突出**  
   4 条故障报告覆盖截图、Computer Use、云端准备和集成终端，说明本批反馈的重心是“让现有能力稳定运行”，而非新增入口。  
   相关：[截图超时 #64674](https://github.com/openai/codex/issues/64674)、[helper 占用 #64671](https://github.com/openai/codex/issues/64671)、[Windows 云端准备 #64669](https://github.com/openai/codex/issues/64669)、[终端环境等待 #64668](https://github.com/openai/codex/issues/64668)。

2. **模型体验诉求偏向更直接、可完成的任务执行**  
   用户关心回答质量、减少过度设计，以及安全提示是否准确，而非明确要求新增模型支持。  
   相关：[#64666](https://github.com/openai/codex/issues/64666)、[#64670](https://github.com/openai/codex/issues/64670)、[#64673](https://github.com/openai/codex/issues/64673)。

3. **CLI 会话连续性与自动化可观测性同步增强**  
   终端重启后恢复线程、恢复时触发生命周期 Hook、区分提示来源，都指向更可靠的长时间运行及多代理工作流。  
   相关：[#64667](https://github.com/openai/codex/issues/64667)、[#64665](https://github.com/openai/codex/issues/64665)。

## 5. 开发者关注点

- **减少长时间无结果等待。** 截图与 Computer Use 报告涉及数十秒至近两分钟超时；更明确的失败原因、健康检查与恢复路径值得优先关注。相关：[#64674](https://github.com/openai/codex/issues/64674)、[#64671](https://github.com/openai/codex/issues/64671)。
- **保证不同执行入口的状态一致。** 云桌面终端可用但集成终端未就绪、helper 显示可用却无法响应，都会增加排障成本。相关：[#64668](https://github.com/openai/codex/issues/64668)、[#64671](https://github.com/openai/codex/issues/64671)。
- **让代理执行与安全提示更可预期。** 反馈希望减少不必要的工作停滞，同时获得清晰、准确的安全边界说明；并不意味着应取消安全检查。相关：[#64666](https://github.com/openai/codex/issues/64666)、[#64673](https://github.com/openai/codex/issues/64673)。
- **提供稳定的会话与集成契约。** 对依赖终端和 Hooks 构建工具的开发者而言，会话恢复语义、提示来源字段与恢复事件是自动化可靠性的基础。相关：[#64667](https://github.com/openai/codex/issues/64667)、[#64665](https://github.com/openai/codex/issues/64665)。

> **判断边界：** 本日报基于所给 GitHub 摘要。用户填写的版本和模型名称不代表官方发布信息；单条报告尚不能证明普遍性，也不能据此确认根因或修复状态。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-11-30**  
**仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

> 数据范围：过去 24 小时内的 Releases，以及同期更新的 Issues 和 PR。今日提供的数据包含 1 条 PR、0 条 Issue，无新版本发布；以下仅基于这些记录分析，不补足至 10 条。

## 1. 今日速览

今日唯一可见动态是修复 `safeJsonStringify` 引用判断逻辑的 [PR #30551](https://github.com/google-gemini/gemini-cli/pull/30551)：此前，共享但不构成循环的对象引用可能被误判为循环引用，涉及 OpenTelemetry 指标中的复用数据结构。该 PR 目前仍处于 **Open** 状态，尚未合并；过去 24 小时没有新版本，也没有更新的 Issue。

## 2. 社区热点 Issues

今日数据中没有过去 24 小时内更新的 Issue，无法筛选热点或评估社区讨论热度。

- **关联问题：[Issue #29406](https://github.com/google-gemini/gemini-cli/issues/29406)**  
  PR #30551 声明用于修复该问题，涉及 `safeJsonStringify` 对共享非循环引用的处理。其重要性在于序列化结果的正确性，尤其是包含复用对象的遥测数据。**未提供该 Issue 的正文、评论或互动数据，无法判断社区反应，也不将其计入今日更新列表。**

## 3. 重要 PR 进展

### [#30551：修复 `safeJsonStringify` 对共享非循环引用的误判](https://github.com/google-gemini/gemini-cli/pull/30551)

| 项目 | 信息 |
|---|---|
| 状态 | **Open，尚未合并** |
| 作者 | `bitwizard25` |
| 创建／更新 | 2026-11-30 |
| 标签 | `priority/p2`、`area/enterprise`、`size/s` |
| 社区反馈 | 👍 0；评论数量未提供 |

- **问题根因**：原实现通过全局 `WeakSet` 记录访问过的对象，但在遍历回溯时不移除记录，因而无法正确区分“重复引用同一对象”与“真正的循环引用”。
- **修复目标**：保留共享但非循环的引用，避免将合法的数据结构误判为循环。
- **涉及场景**：PR 摘要明确提及 OpenTelemetry 在多个指标数据点间复用的 `endTime` 数组，以及共享的直方图 `boundaries`。
- **关注价值**：改善遥测相关对象序列化的正确性。后续值得关注其是否覆盖共享引用与真实循环引用的区分测试；当前数据未提供完整补丁及测试结果。

*今日仅有这一条 PR 记录，不扩展为 10 条。*

## 4. 功能需求趋势

**没有 Issue 样本，无法提炼社区整体功能需求趋势。** 从唯一的 [PR #30551](https://github.com/google-gemini/gemini-cli/pull/30551) 中，仅能观察到一个局部信号：

- **核心可靠性与遥测兼容性**：本次工作聚焦基础序列化工具对复杂对象结构的正确处理，属于稳定性修复，而非新增用户功能。`area/enterprise` 标签表明其归入企业相关领域，但不足以推断企业需求正在升温。

当前数据不支持判断 IDE 集成、性能优化或新模型支持等方向的热度。

## 5. 开发者关注点

基于 [PR #30551](https://github.com/google-gemini/gemini-cli/pull/30551)，可识别以下技术关注点，**但不能将其视为高频社区反馈**：

- **引用判断的准确性**：重复使用同一对象不等于循环引用，安全序列化逻辑需要区分两者。
- **遥测数据结构的兼容性**：OpenTelemetry 指标中存在对象复用，序列化工具应正确处理这类结构。
- **修复的回归验证**：值得检查修复能否同时保留共享引用处理能力和原有循环引用保护能力。

**后续跟踪重点：** PR #30551 的评审、测试与合并进展，以及关联 [Issue #29406](https://github.com/google-gemini/gemini-cli/issues/29406) 的解决情况。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-11-30

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)，统计范围为过去 24 小时内更新的条目。本次数据包含 5 个 Issue、4 个 PR，以下全部列出，不补足至 10 条。过去 24 小时无新版本发布。

## 1. 今日速览

今天的主要反馈集中在**会话稳定性与资源消耗**：既有 Ollama／Qwen 工具调用后会话停滞，也有会话长期处于 Working 状态且无法终止的问题。PR 侧重点是 Safari 16 兼容性、Windows 测试崩溃、模型响应等待策略和 UI 标签布局；其中两个 PR 已关闭，但数据未提供合并状态，不能据此认定修复已进入主分支。

## 2. 社区热点 Issues

当前 5 个 Issue 均为 0 👍，各有 1–2 条评论，讨论规模仍小；以下优先级主要依据潜在影响，而非社区热度。

### ① Ollama／Qwen 工具调用后会话停滞
**[Issue #67246](https://github.com/anomalyco/opencode/issues/67246)** · OPEN · 2 条评论

- **问题**：macOS 上使用 Ollama 托管 `qwen3.8:27b` 时，长时间、多工具调用会话间歇出现 `no user query found in messages`，并伴随 `Failed to drain Session`。
- **为什么重要**：直接阻断本地模型的多步骤 Agent 工作流。报告者称其类似此前关闭为“不计划处理”的 #47273，值得核查是否为问题复现或尚未覆盖的边界条件。
- **社区反应**：本批 Issue 中评论最多，但尚不足以判断影响范围。

### ② 会话卡在 Working 状态，无法终止
**[Issue #67245](https://github.com/anomalyco/opencode/issues/67245)** · OPEN · 1 条评论 · 待分诊

- **问题**：部分会话持续处于 Working 状态，无法终止，并占用大量系统资源。
- **为什么重要**：不仅影响任务完成，还涉及取消机制、会话生命周期管理与资源释放。对长时间运行或并行使用多个会话的开发者尤其关键。
- **社区反应**：目前仅有少量讨论，尚需复现条件和诊断信息。

### ③ 会话搜索逐字触发，导致严重卡顿
**[Issue #67247](https://github.com/anomalyco/opencode/issues/67247)** · OPEN · 1 条评论 · 待分诊

- **问题**：用户反馈 Ctrl+F 搜索随每次输入动态执行，可能造成严重卡顿，建议改为按 Enter 后再搜索。
- **为什么重要**：暴露会话搜索的交互与性能问题。按键触发、搜索防抖或取消过期查询均可作为评估方向，但当前并无已确定方案。
- **社区反应**：目前是单个报告者提出的明确交互诉求，不能视为社区共识。

### ④ 希望跨项目统一查看自动化任务
**[Issue #67248](https://github.com/anomalyco/opencode/issues/67248)** · OPEN · 1 条评论

- **需求**：`automation.list` 工具与 API 仅返回当前项目目录下的自动化任务，缺少跨项目全局视图。
- **为什么重要**：当用户在多个仓库中配置自动化后，项目级列表不足以支持统一发现和管理。这是本批数据中最明确的新增功能需求。
- **社区反应**：讨论尚处早期，暂无广泛支持信号。

### ⑤ Windows 桌面端退出码标签出现纵向换行
**[Issue #67241](https://github.com/anomalyco/opencode/issues/67241)** · CLOSED · 1 条评论

- **问题**：新时间线中，较长 shell 命令挤压退出码标签，导致中文“退出代码 1”逐字换行并溢出。
- **为什么重要**：影响命令执行结果的可读性，也揭示固定高度标签在多语言界面中的布局边界问题。
- **社区反应与进展**：关联 [PR #67242](https://github.com/anomalyco/opencode/pull/67242) 同样已关闭；是否已合并、何时发布仍需确认。

## 3. 重要 PR 进展

> **状态说明：CLOSED 不等同于 MERGED。** 以下关闭的 PR 均未提供合并信息。

| PR | 状态 | 功能或修复内容 | 开发者价值 |
|---|---|---|---|
| [#67249：为 Safari 16 补充 `URL.canParse` 兼容实现](https://github.com/anomalyco/opencode/pull/67249) | OPEN | 处理 Safari 16 缺少 `URL.canParse`、而 Web 应用在为 Markdown 外链添加 favicon 时调用该 API 的兼容性问题；关联 #52345。 | 降低旧版 Safari 环境中的运行错误风险。 |
| [#67244：修复 Windows watcher 崩溃并恢复发布门禁](https://github.com/anomalyco/opencode/pull/67244) | OPEN | 修复 Windows 上 `packages/core` 单元测试期间发生的 `@parcel/watcher`／`watcher.node` 段错误，并恢复发布门禁中的 Windows 单元测试。 | 同时关注底层稳定性和跨平台发布质量，避免长期依赖跳过测试。 |
| [#67243：延长 Gemini、DeepSeek 响应头等待时间](https://github.com/anomalyco/opencode/pull/67243) | CLOSED，合并未确认 | 提议根据模型目录的 `family`，将 Gemini、DeepSeek 模型的响应头等待上限从 5 分钟延长至 10 分钟；其他模型保持默认值。 | 有助于容忍较慢的响应头返回，但也会延长失败前的等待时间。该策略面向模型家族，而非仅限单一供应商。 |
| [#67242：保持标签文字单行显示](https://github.com/anomalyco/opencode/pull/67242) | CLOSED，合并未确认 | 针对固定高度 `Badge` 仍允许换行和 flex 收缩的问题调整布局，关联 #67241。 | 改善长命令行场景下标签的可读性，尤其是中文退出码文本。 |

本批 PR 的评论数字段缺失，无法据此比较讨论热度。

## 4. 功能需求趋势

基于当前 5 个 Issue，可归纳出以下方向；这只是当日样本信号，不代表长期趋势排名。

- **长会话的可靠执行与可控退出**：工具调用后停滞、Working 状态无法结束，均指向更可靠的会话状态管理和取消能力。两者症状相关，但没有证据证明根因相同。  
  关联：[ #67246](https://github.com/anomalyco/opencode/issues/67246)、[#67245](https://github.com/anomalyco/opencode/issues/67245)

- **性能优先的搜索交互**：用户希望避免每次按键都触发高成本搜索，体现对可预测响应速度的需求。  
  关联：[#67247](https://github.com/anomalyco/opencode/issues/67247)

- **跨项目自动化管理**：自动化需求开始超出单一目录边界，全局任务发现与统一列表成为明确诉求。  
  关联：[#67248](https://github.com/anomalyco/opencode/issues/67248)

- **多语言桌面体验完善**：中文标签暴露出的换行问题表明，紧凑型 UI 组件需要覆盖不同语言的文本长度与布局表现。  
  关联：[#67241](https://github.com/anomalyco/opencode/issues/67241)

## 5. 开发者关注点

1. **任务卡住后必须能够止损。** 相比单次报错，无法终止且持续占用资源的会话影响更大。排查时应重点收集会话状态变化、取消操作结果与资源占用信息。  
   参考：[#67245](https://github.com/anomalyco/opencode/issues/67245)

2. **本地模型需要验证完整工具调用链。** 仅验证基础对话不足以覆盖长会话、多轮工具调用中的消息处理问题。  
   参考：[#67246](https://github.com/anomalyco/opencode/issues/67246)

3. **兼容性修复需要测试门禁支撑。** Safari API 缺失与 Windows 原生模块崩溃体现了不同平台的运行风险，恢复 Windows 发布测试尤其值得跟踪。  
   参考：[#67249](https://github.com/anomalyco/opencode/pull/67249)、[#67244](https://github.com/anomalyco/opencode/pull/67244)

4. **区分“条目关闭”与“修复可用”。** 当前没有新版本发布；对已关闭的 UI 和模型超时相关 PR，仍应确认合并状态及后续版本归属，再判断是否可以依赖。  
   参考：[#67242](https://github.com/anomalyco/opencode/pull/67242)、[#67243](https://github.com/anomalyco/opencode/pull/67243)

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-11-30

## 今日速览

过去 24 小时内，提供的数据包含 **1 条更新的 Issue 和 1 条更新的 PR**，均聚焦 TUI 预填输入框的光标位置问题：使用 `/model son` 打开模型选择器后，继续输入 `net` 会得到 `netson`，而非预期的 `sonnet`。问题报告者已提交对应修复 PR，目前仍处于开放状态，尚未合并；同期无新版本发布。

> 数据说明：本日报仅依据所提供的记录，不补足至 10 条。数据来源标注为 `badlogic/pi-mono`，条目链接则指向 `earendil-works/pi`；下文按条目标注生成链接。

## 社区热点 Issues

### [#12676：预填搜索与重命名字段的光标位于文本开头](https://github.com/earendil-works/pi/issues/12676)

- **状态**：OPEN，尚未分诊（`untriaged`）
- **报告者**：acmerfight
- **问题表现**：执行 `/model son` 后，模型选择器搜索框显示为 `|son`。此时输入 `net` 会得到 `netson`，刚打开时按 Backspace 也无法删除已有文本。
- **为什么重要**：这会打断“先输入部分命令参数，再在选择器中补全”的键盘操作流程。Issue 标题还涉及重命名字段，提示问题可能不局限于模型选择器。
- **社区反应**：当前 **0 条评论、0 个 👍**，尚无广泛讨论，但报告者已提交关联修复 [PR #12677](https://github.com/earendil-works/pi/pull/12677)。

## 重要 PR 进展

### [#12677：修复 TUI 预填输入字段的光标位置](https://github.com/earendil-works/pi/pull/12677)

- **状态**：OPEN，尚未合并
- **作者**：acmerfight
- **关联问题**：[Issue #12676](https://github.com/earendil-works/pi/issues/12676)
- **根因说明**：根据 PR 摘要，`Input.setValue` 原先保留当前光标位置，仅将其限制在新文本长度以内。新建 `Input` 的光标初始位置为 `0`，因此设置预填文本后，光标仍停留在开头。
- **修复方向**：让预填输入字段的光标落在文本末尾，符合继续输入和退格编辑的预期。
- **进展与影响**：从问题报告到提出修复发生在同一天，但尚不能视为已交付。由于涉及通用输入组件，后续值得关注其他输入场景的兼容性验证。当前 **0 个 👍**，评论数未提供有效值。

## 功能需求趋势

今日仅有一条 Issue，**不足以判断社区整体需求趋势或高频方向**。现有信号主要集中在：

- **TUI 交互一致性与细节打磨**：预填文本后的光标位置、续写行为及 Backspace 行为应符合用户直觉，而不是增加新的模型或集成功能。参见 [#12676](https://github.com/earendil-works/pi/issues/12676)。
- **命令到选择器的无缝衔接**：`/model` 携带的部分搜索词进入选择器后，应支持自然续写，减少额外移动光标和纠错操作。参见 [#12676](https://github.com/earendil-works/pi/issues/12676)。

## 开发者关注点

- **键盘操作流被打断**：用户已输入的前缀不能直接续写，导致搜索词顺序错误，是本次反馈的核心痛点。参见 [#12676](https://github.com/earendil-works/pi/issues/12676)。
- **通用组件默认行为影响上层体验**：问题指向 `Input.setValue` 的光标处理逻辑，排查与修复应关注组件层行为，而非仅调整模型选择器。参见 [#12677](https://github.com/earendil-works/pi/pull/12677)。
- **后续跟踪重点**：关注修复是否合并，以及是否验证模型搜索、重命名和其他预填输入场景；提供的数据尚未包含测试或评审结果。参见 [#12677](https://github.com/earendil-works/pi/pull/12677)。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-11-30**  
**项目：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

## 1. 今日速览

过去 24 小时未有新版本发布，也没有 Issue 更新；新增并更新的 2 个 PR 均处于 **Open** 状态，尚未合并。今日开发重点是 **Web Shell 移动端适配**与 **Managed Agent 执行链路改造**，分别涉及软键盘场景下的弹窗可用性，以及 pull-held Session 中 Turn 的无事件流执行。

## 2. 社区热点 Issues

今日数据中没有过去 24 小时内更新的 Issue，因此不列出热点条目，也无法判断社区讨论热度或反馈倾向。

> 数据范围仅覆盖本次提供的更新记录，不代表仓库没有其他活跃议题。  
> [查看仓库 Issues](https://github.com/QwenLM/qwen-code/issues)

## 3. 重要 PR 进展

今日共有 2 个 PR，以下全部列出，不补足至 10 项。

### ① Web Shell：改善移动端弹窗与 iOS 主屏幕入口
**[PR #18706](https://github.com/QwenLM/qwen-code/pull/18706)** · 作者：wenshao · **Open**

- **修复内容**：改善 iOS、Android 浏览器中软键盘弹出时的弹窗布局，覆盖展开后的移动编辑器、标准对话框和确认对话框，使其保持可见、可交互。
- **配套调整**：补充 iOS“添加到主屏幕”相关元数据。
- **为什么重要**：直接针对移动端输入时弹窗被遮挡、操作区域难以触达的可用性问题，有助于改善手机端 Web Shell 使用体验。
- **社区反馈**：当前 👍 为 0；评论数未提供，无法判断讨论情况。

### ② Managed Agent：让 pull-held Turn 脱离 Harness 事件流
**[PR #18705](https://github.com/QwenLM/qwen-code/pull/18705)** · 作者：doudouOUC · **Open**

- **改动内容**：让 pull-held Session 中的每个 Turn 无需 Harness event stream 即可运行，并通过 holder channel 传递取消信号。
- **计划定位**：属于 [#18514](https://github.com/QwenLM/qwen-code/issues/18514) 所述 P1.2 第 3 步的前半部分。
- **当前影响**：摘要明确说明，目前尚无 claim 将 placement 标记为 pull-held，因此**现有部署行为不变**；该 PR 主要是后续能力的基础改造。
- **为什么重要**：涉及执行链路与取消机制的调整，后续值得关注 pull-held 模式启用及取消行为的一致性。
- **社区反馈**：当前 👍 为 0；评论数未提供，无法判断讨论情况。

## 4. 功能需求趋势

**今日没有 Issue 样本，无法据此提炼社区需求趋势。** 从两项 PR 只能观察到以下开发方向，不能将其视为已验证的社区共识：

| 开发方向 | 今日信号 | 参考 |
|---|---|---|
| 移动端 Web 使用体验 | 改善软键盘下的弹窗可见性与交互，补充 iOS 主屏幕相关元数据 | [#18706](https://github.com/QwenLM/qwen-code/pull/18706) |
| Managed Agent 执行机制 | 为 pull-held Turn 移除 Harness 事件流依赖，调整取消信号路径 | [#18705](https://github.com/QwenLM/qwen-code/pull/18705) |

## 5. 开发者关注点

基于 PR 内容，当前值得跟进的技术问题包括：

- **移动端键盘与弹窗协同**：建议关注不同浏览器、屏幕尺寸及弹窗类型下的可见性和可操作性回归验证。相关：[PR #18706](https://github.com/QwenLM/qwen-code/pull/18706)。
- **取消信号传递的可靠性**：通过 holder channel 处理取消后，需要关注其与 Turn 生命周期的协同表现。相关：[PR #18705](https://github.com/QwenLM/qwen-code/pull/18705)。
- **基础改造与实际启用的边界**：pull-held 改造当前不改变部署行为，评估实际收益仍需跟踪后续启用步骤。相关：[PR #18705](https://github.com/QwenLM/qwen-code/pull/18705)。

*今日缺少 Issue 与评论数据，以上为代码改动所体现的技术关注点，并非已确认的高频用户反馈。*

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

过去24小时无活动。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*