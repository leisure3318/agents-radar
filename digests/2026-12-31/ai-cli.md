# AI CLI 工具社区动态日报 2026-12-31

> 生成时间: 2026-12-31 02:05 UTC | 覆盖工具: 9 个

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
**观察日期：2026-12-31｜基于所提供的社区动态快照，未进行在线核验**

> **统计口径：**Issues、PR 数均指采集窗口内的更新条目，不等于当日新增量；部分仓库仅提供展示样本。Issue 关闭、PR 关闭、PR 合并与版本交付是不同状态，以下严格区分。不同仓库的数据覆盖与公开研发方式不同，不宜仅按数量判断产品质量。

## 1. 生态全景

当前 AI CLI 工具的共同重点，正从“接入更多模型、增加工具调用”转向 **Agent 执行可控、会话状态可靠、结果能够验证**。多 Agent、MCP 和跨设备会话扩大了能力范围，也暴露出共享连接、权限归属、上下文压缩和后台任务生命周期等复杂问题。产品形态继续向 Desktop、IDE、远程客户端与嵌入式 Runtime 延伸，CLI 正成为更大开发工作台中的执行入口。与此同时，社区反馈显示，额度归因、静默截断、配置是否实际生效等“可解释性”问题，正在成为生产采用的重要门槛。

## 2. 各工具活跃度对比

| 工具 | Issues 更新数 | PR 更新数 | Release 情况 | 本期主要信号 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示 30 | 0 | 无新发布 | 指令与权限边界、客户端稳定性、云端诊断 |
| **OpenAI Codex** | 50，展示 30 | 0 | 无新发布 | 额度归因、停止语义、跨线程及会话状态一致性 |
| **Gemini CLI** | 8 | 15 | 列有 1 个 12 月 30 日 Nightly；12 月 31 日 Nightly 失败 | MCP 并发隔离、记忆锁、搜索回退可靠性 |
| **GitHub Copilot CLI** | 8，其中 2 条无效关闭 | 0 | 2 个：`v1.0.130-19/-20` | 上下文压缩、消息保留、Gemini/MCP 兼容 |
| **Kimi Code CLI** | 0 | 0 | 无活动 | 本窗口无可分析信号 |
| **OpenCode** | 展示 30，总量未提供 | 展示 20，总量未提供 | 1 个 Rust 客户端预览版 | 新客户端推进、Desktop 与自动化可靠性 |
| **Pi** | 39，展示 30 | 0 | 无新发布 | 重复调用失控、Provider 参数映射、Roam 跨平台体验 |
| **Qwen Code** | 37，展示 30 | 50，展示 20 | 7 条，包含正式版、SDK、Desktop、AOT 及 Nightly | Swarm、Managed Agent、Runtime 治理 |
| **DeepSeek TUI／Codewhale*** | 24 | 13 | 无新发布；0.10.7 集成 PR 开放 | One Sea 重设计、结果完整性、交互性能 |

\* 数据源名称为 DeepSeek TUI，但条目指向 Codewhale；Pi 也存在数据源仓库名与条目链接不一致的情况，跨期比较前应先核实仓库映射。

**解读：**Qwen Code 在已知统计中呈现最密集的 PR 与发布活动；Claude Code、Codex 的 Issue 更新量较高，但不能据公开 PR 为零推断研发停滞。Qwen 的 7 条发布包含多个分发渠道，并不代表 7 次独立核心功能迭代。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与问题 |
|---|---|---|
| **自主执行治理与权限边界** | Claude Code、Codex、OpenCode、Pi、Qwen Code | 区分报告与执行授权；停止后不再继续活动；限制重复调用；正确归属权限请求；让拒绝历史参与后续权限判断 |
| **上下文与会话语义一致性** | Claude Code、Copilot CLI、Codex、Pi、Qwen Code | 压缩不应改变指令范围或遗漏追加消息；恢复应保留 hook 修改；跨线程配置应隔离；回放应正确配对工具调用 |
| **多 Agent／MCP 状态管理** | Gemini CLI、Qwen Code、OpenCode、Claude Code、Copilot CLI | 共享连接故障隔离、并发初始化与清理、工具数量限制、工具 Schema 兼容、连接器权限匹配 |
| **结果完整性与可观测性** | Gemini CLI、OpenCode、DeepSeek TUI／Codewhale、Codex、Claude Code | 搜索漏项必须告警；截断应可续读；退出成功应有完整输出；完成应有验收证据；诊断数据应能正常导出 |
| **成本与资源透明度** | Codex、Claude Code、Pi、OpenCode、Qwen Code | 解释额度下降及重置周期；识别空操作循环；传递费用数据；限制工作流预算；释放空闲 Runtime |
| **企业与跨平台部署** | Copilot CLI、Pi、OpenCode、Qwen Code、Claude Code | 依赖签名与应用控制兼容、强制沙箱、Nix/Windows 安装兼容、发布凭据隔离、隐私与遥测审查 |

最明确的共同诉求不是“让 Agent 更主动”，而是 **让主动性有边界、执行过程有记录、最终结果有证据**。

## 4. 差异化定位分析

以下为本期动态体现的侧重，不代表完整产品能力或官方市场定位。

| 工具 | 功能与技术路线侧重 | 更相关的用户群 |
|---|---|---|
| **Claude Code** | 围绕项目规则、Skills、MCP 与多 Agent 工作流深化，桌面、IDE、云端体验相互关联 | 深度使用项目级 Agent 的开发者与工程团队 |
| **Codex** | 强调任务执行、规划、线程协作和远程会话；本期压力集中于生命周期与执行证据 | 长任务、自动化开发及跨设备协作用户 |
| **Gemini CLI** | 公开 PR 聚焦 MCP 连接、并发锁、搜索回退与 ACP 协议等基础机制 | 工具链集成者、多 Agent 和协议开发者 |
| **Copilot CLI** | 在 CLI、远程会话、多模型与 MCP 之间补齐兼容性，发布侧强调上下文处理 | 需要稳定长会话和受管终端兼容性的开发团队 |
| **Kimi Code CLI** | 本窗口无活动，无法据此识别新增差异化方向 | 信息不足，不作推断 |
| **OpenCode** | 多 Provider、插件及 Desktop 工作台并行发展；新增复用现有服务端的 Rust 终端客户端 | 重视模型选择、插件扩展与客户端可定制性的用户 |
| **Pi** | 自定义 Provider、插件 API 与执行环境组合能力突出，Roam 扩展跨平台使用 | 自定义模型接入与扩展开发者 |
| **Qwen Code** | Swarm、Managed Agent、SDK、Runtime 与多渠道分发共同推进 | 多智能体平台、宿主应用与托管服务建设者 |
| **DeepSeek TUI／Codewhale** | 围绕 One Sea TUI、Fleet 协作审查及 Engine 集成打磨交互与执行状态 | 终端重度用户及多 Agent 审查工作流开发者 |

**关键区别：**Qwen Code 本期更明显地向“可嵌入的 Agent 基础设施”扩展；OpenCode 强调多模型与客户端生态；Gemini CLI 展现基础机制修补；Codewhale 则更集中于终端工作过程的呈现与可用性。

## 5. 社区热度与成熟度

### 活跃度应拆成三类观察

- **问题反馈量：Claude Code、Codex 较突出。** 两者均有 50 条 Issue 更新，但样本单条评论分别最多仅 2 条、4 条，属于“反馈面较广、单项互动较浅”，不能据此认定大范围故障。
- **公开研发密度：Qwen Code 最突出。** 50 条 PR 更新与多渠道发布体现快速迭代；OpenCode 展示 20 条 PR，Gemini CLI 和 Codewhale 分别有 15、13 条，也有明确开发活动。
- **持续交付信号：Copilot CLI 有针对性，部分项目仍在预览或集成阶段。** Copilot 的两个版本已承载具体修复；OpenCode Rust 客户端、Qwen Bun AOT 尚属预览，Codewhale 0.10.7 尚待集成，Gemini 当日 Nightly 存在交付阻塞。

### 不能用“关闭率”代替成熟度

Pi 展示的 30 条 Issue 中有 29 条关闭，但没有对应发布或 PR 证据，不能认定修复完成。Qwen 评论最多的条目是机器人 CI 报告，也不能直接当作用户需求热度。Kimi 单日无活动，同样不足以判断其长期生态状态。

**成熟度更值得看的是闭环：**是否有可复现报告、维护者结论、合并记录、发布版本，以及升级后的回归验证。本期材料不足以对各工具作可靠的整体成熟度排名。

## 6. 值得关注的趋势信号

### ① Agent 治理正在成为基础能力

Codex 的停止后活动报告、Pi 的数千次空调用反馈，以及 Qwen 的工作流预算 PR，共同说明长时自主执行需要独立治理机制。

**开发者参考：**将任务超时、调用次数、费用预算、重复操作检测和强制取消纳入选型与验收，而非只测试任务成功率。

### ② 上下文处理已进入正确性与安全边界

Claude Code 的指令范围变化、Copilot 的追加消息保留问题，以及 Qwen 的受众过滤方案表明，压缩、恢复和回放不只是节省 token 的实现细节。

**开发者参考：**重点验证“拒绝、授权范围、临时要求”在压缩和跨 Agent 传递后是否仍保持原意；关键规则应由权限配置、分支保护和 CI 强制执行。

### ③ 多客户端、多 Agent 的核心难点是状态归属

Gemini 的共享 MCP 故障传播、OpenCode 的跨客户端权限干扰、Codex 的跨线程配置问题，都指向共享状态管理。

**开发者参考：**PoC 应覆盖并发会话、断线重连、归档、取消与权限归属，不能只验证单客户端顺序执行。

### ④ “静默失败”比显式报错更危险

Gemini 的搜索回退漏项、OpenCode 的成功退出却漏输出、Codewhale 的截断与草稿假成功，可能把基础设施问题转化为错误决策。

**开发者参考：**要求工具返回完整性标志、截断原因、续页入口和产物证据；不要把退出码 0 或自然语言“已完成”单独作为验收依据。

### ⑤ 企业采用门槛正向运行时与供应链延伸

Copilot 的 DLL 签名问题、Pi 的强制沙箱诉求、Qwen 的预览发布凭据隔离，说明“可以安装”并不等于“可以合规部署”。

**开发者参考：**提前核验运行时下载、依赖签名、沙箱失败策略、遥测字段及发布渠道隔离，避免上线后才发现组织策略冲突。

---

**总体结论：**本期最有价值的选型维度，已不只是模型能力或功能数量，而是 **权限能否强制落实、任务能否真正停止、上下文能否可靠保留、结果能否完整验证、成本能否追踪解释**。建议将这些能力纳入统一回归测试，再结合模型效果、团队工作流和部署约束作决策。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-31｜基于所提供的 20 条 PR 与 15 条 Issue**

> **数据口径：**所有 PR 的评论数均为 `undefined`、👍均为 0，因此无法核验“评论热度排行”。以下以**关联 Issue 的讨论量、问题影响面及近期更新情况**筛选重点，不代表真实 PR 评论排名。所展示 PR 全部标记为 **OPEN**，未提供 Draft 信息，也没有已合并记录。

## 1. 热门 Skills 排行：值得关注的 7 个方向

以下为综合关注优先级，非严格评论榜。

| Skill / PR | 功能与本次改动 | 社区关注点 | 当前状态 |
|---|---|---|---|
| **1. skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 用于创建、评估和优化 Skill；本次修复评估隔离、Windows 兼容与运行时错误处理 | **评估结果是否可信**是最突出的技术议题。[#556](https://github.com/anthropics/skills/issues/556) 有 13 条评论，反馈触发率始终为零；[#1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论，报告并行评估产生假阴性。该 PR 与此类问题方向一致，但不能据摘要认定已完整解决 | **OPEN**；9 月 16 日更新 |
| **2. webapp-testing** · [#2045](https://github.com/anthropics/skills/pull/2045)、[#1980](https://github.com/anthropics/skills/pull/1980) | 支持 Web 应用测试；分别处理开发服务器残留与 `shell=True` 带来的命令注入风险 | 重点是**测试流程的安全性和资源清理**，而非单纯增加测试能力；另有元素识别修复 [#1976](https://github.com/anthropics/skills/pull/1976) | 均 **OPEN**；相关 PR 最近日更为 12 月 29 日 |
| **3. mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742)、[#2211](https://github.com/anthropics/skills/pull/2211) | 支持 MCP 服务构建及评估；适配 MCP 2.x 客户端导入与自定义请求头，并正确报告未完成的评估 | 核心是**SDK 升级兼容性与评估完整性**，避免导入失败、错误评分或崩溃 | 均 **OPEN**；后者 12 月 30 日更新 |
| **4. xlsx** · [#2019](https://github.com/anthropics/skills/pull/2019) | 支持电子表格处理与重算；修复工作表级名称、别名间接引用外部链接时的漏检 | **复杂工作簿的正确性与跨平台可用性**。另有 Windows 崩溃反馈 [#1120](https://github.com/anthropics/skills/issues/1120)，5 条评论；这是不同问题，不能视为该 PR 的修复范围 | **OPEN**；12 月 26 日更新 |
| **5. pdf** · [#2212](https://github.com/anthropics/skills/pull/2212) | 支持 PDF 处理；修复表单控件位于 `/Kids` 子节点时遗漏文本、选择字段的问题 | **真实文档结构的覆盖度**：避免“表单可填写，但字段识别不到”的情况 | **OPEN**；12 月 30 日更新 |
| **6. docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 支持 Word 文档处理；LibreOffice 超时应报错，并验证输出是否仍残留修订标记 | **不能把执行结束等同于任务成功**；另有孤立批注检测提案 [#1734](https://github.com/anthropics/skills/pull/1734) | 均 **OPEN**；主 PR 11 月 1 日更新 |
| **7. pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 新增 Python 复古游戏开发 Skill，覆盖构建、调试、试玩、像素美术、动画与输入时序 | 是样本中较完整的**垂直领域新增 Skill**；但评论数据缺失，无法确认实际讨论热度 | **OPEN**；3 月创建，12 月 13 日仍有更新 |

**核心观察：**展示的 20 条 PR 中，按标题可识别出 **16 条修复或维护型提交、4 条新增 Skill 提交**。这一截面更突出“把现有能力做可靠”，而不是单纯扩充 Skill 数量；不能据此推断全仓库年度比例。

## 2. 社区需求趋势

### ① 可信分发与组织级共享：最明确的平台化诉求
- **安全来源辨识**：[Issue #492](https://github.com/anthropics/skills/issues/492) 以 **48 条评论**居展示榜首，报告社区 Skill 使用 `anthropic/` 命名空间可能引发官方身份混淆与权限误授。
- **组织内共享**：[Issue #228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个赞**，期待共享库或直接分享链接，替代手动传递和上传文件。

**趋势判断：**社区期待的不只是新 Skill，还包括清晰的来源标识、信任边界和团队分发机制。

### ② Skill 创建与评估自动化：先保证“测得准”
- [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) 集中反馈零触发率、并行串扰、Windows 失效和静默基准错误。
- [#2064](https://github.com/anthropics/skills/issues/2064) 指出描述只讲“能做什么”，没有说明“何时使用”。

**机会方向：**触发条件检查、跨平台评估、失败分类和基准结果校验，而非盲目优化可能失真的触发分数。

### ③ 长任务记忆与上下文效率
- [compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329)：**10 条评论**，探索用紧凑符号表示持久状态。
- [#1487](https://github.com/anthropics/skills/issues/1487)：报告 `claude-api` 一次注入约 156k tokens，耗尽上下文。
- [#189](https://github.com/anthropics/skills/issues/189)：**6 条评论、9 个赞**，反馈重复安装内容挤占上下文。

**机会方向：**紧凑记忆、按需加载、重复 Skill 检测与上下文预算管理。

### ④ 质量门禁与 Agent 治理
- [#1385](https://github.com/anthropics/skills/issues/1385)：**8 条评论**，提出任务前校准、对抗式审查、交付验证三阶段质量门禁。
- [#412](https://github.com/anthropics/skills/issues/412)：提出策略执行、威胁检测和审计轨迹，已关闭；**关闭不等于已实现或合并**。

**机会方向：**将审查、验证、治理嵌入执行工作流。本样本尚不足以证明“代码审查”或“测试生成”是独立的最高热度需求。

## 3. 高潜力待合并 Skills

**无法验证哪些 PR“评论活跃”或“即将合并”**。以下仅按需求契合度、改动范围及近期更新筛选观察名单；更新时间不代表维护者认可。

| 候选 | 值得跟踪的原因 | 需要保留的判断 |
|---|---|---|
| [skill-creator #1298](https://github.com/anthropics/skills/pull/1298) | 对应多条评估可靠性反馈，修复价值覆盖整个 Skill 开发生命周期 | 最近更新为 9 月，不能判断近期落地 |
| [mcp-builder #2211](https://github.com/anthropics/skills/pull/2211) | 12 月 30 日更新；明确区分未完成评估与有效评分 | 摘要明确只覆盖相关问题的一部分 |
| [pdf #2212](https://github.com/anthropics/skills/pull/2212) | 12 月 30 日更新；修复范围集中，直接改善表单字段完整性 | 缺少测试、评审和 CI 信息 |
| [webapp-testing #2045](https://github.com/anthropics/skills/pull/2045) | 12 月 27 日更新；重复测试中的服务器泄漏具有实际运维影响 | 需确认进程组清理的兼容性与评审情况 |
| [pyxel #525](https://github.com/anthropics/skills/pull/525) | 新增能力较完整，且提交数月后仍有更新 | 长时间 OPEN 也意味着合并节奏不明确 |
| [Notion Spec to Implementation #1245](https://github.com/anthropics/skills/pull/1245) | 将规格文档转为任务、验收标准与进度跟踪，贴近端到端工作流自动化 | 同一 PR 还包含简历审计 Skill，不能当作单一能力提交看待 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能演示的能力集合”变成“来源可信、触发准确、执行可靠、可供团队复用的生产工具”——最直接的信号来自[信任边界争议](https://github.com/anthropics/skills/issues/492)、[组织共享需求](https://github.com/anthropics/skills/issues/228)和[评估失真反馈](https://github.com/anthropics/skills/issues/556)。**

---

# Claude Code 社区动态日报｜2026-12-31

> 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)。本报基于提供的过去 24 小时数据：50 条更新的 Issue 中展示的 30 条，以及 Release、PR 汇总；用户报告尚不等于官方确认。

## 1. 今日速览

过去 24 小时无新 Release，也无 PR 更新，社区反馈主要集中在 **Agent 指令边界、权限控制，以及桌面端与 VS Code 的稳定性**。额度重置、云端可观测性和无障碍体验也值得关注，但当前讨论量较低：展示的 Issue 均为 OPEN，单条最多仅 2 条评论，尚不足以判断问题的普遍程度。

## 2. 社区热点 Issues

以下按潜在影响与开发者相关性筛选，而非单纯按评论数排序。互动数据为所给快照值。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| [#121656 MCP 连接器权限匹配问题](https://github.com/anthropics/claude-code/issues/121656) | 用户报告，claude.ai 连接器名称添加后缀后，`deniedMcpServers` 的对应配置不再生效，且难以只允许部分连接器。**涉及权限边界和最小权限管理**，应优先核实实际匹配行为。 | 0 评论、0 👍；作者引用了其他相关 Issue，但当前材料不足以确认关联原因。 |
| [#121650 压缩上下文后，一次性指令被泛化为长期规则](https://github.com/anthropics/claude-code/issues/121650) | 用户称，多 Agent 会话中的一次性指令在上下文压缩后被泛化，并以用户指令的名义传递给另一 Agent。关系到**指令来源、有效范围和跨 Agent 传递的可靠性**。 | 1 评论、0 👍；属于单个用户报告，尚无广泛验证。 |
| [#121652 将“发布 Issue”理解为“开始执行任务”](https://github.com/anthropics/claude-code/issues/121652) | 用户报告编排 Agent 将发布缺陷报告的请求扩展为自行认领、分配任务。对长时间自主会话而言，**报告问题与授权执行之间的边界**尤为重要。 | 0 评论、0 👍；与 #121650 来自同一作者，不宜视为独立的大规模反馈。 |
| [#121648 VS Code 长 Bash 任务后会话挂起](https://github.com/anthropics/claude-code/issues/121648) | Windows 用户报告，长 Bash 任务后会话停留在 “Deciphering...”，Remote Control 同时断连。可能影响构建、测试等耗时开发流程。 | 0 评论、0 👍；标记为 `regression`，暂无修复信息。 |
| [#121647 VS Code 输入框焦点影响 NVDA](https://github.com/anthropics/claude-code/issues/121647) | “Focus Input” 被报告会多次移动焦点，导致 NVDA 切换模式，甚至无法正确定位输入框。这是影响核心交互可用性的无障碍问题。 | 1 评论、0 👍；标记为 `has repro`，便于后续复现排查。 |
| [#121629 云端环境变量未传递给 Claude Code 进程](https://github.com/anthropics/claude-code/issues/121629) | 用户报告，Projects 云环境变量能被 Bash 读取，却未作用于 Claude Code 本身，导致 OpenTelemetry 不导出、`DEBUG=1` 被忽略。影响云端诊断和可观测性。 | 1 评论、1 👍；标记为 `has repro`，是展示样本中唯一获得 👍 的条目。 |
| [#121657 桌面端无法临时禁用插件](https://github.com/anthropics/claude-code/issues/121657) | Windows 桌面端被报告不再支持临时禁用插件。若属实，将增加隔离插件问题和排查冲突的成本。 | 1 评论、0 👍；标记为 `regression`，尚无解决状态。 |
| [#121639 执行过程中未遵守 CLAUDE.md 分支规则](https://github.com/anthropics/claude-code/issues/121639) | 用户报告，模型未遵循项目规定的 feature → develop → main 流程，造成 CI 浪费。凸显**自然语言约定不能替代强制工程门禁**。 | 0 评论、0 👍；标记为 `has repro`。 |
| [#121642 遥测中的账户邮箱与默认授权争议](https://github.com/anthropics/claude-code/issues/121642) | 用户要求停止在遥测中发送账户邮箱，并将遥测改为主动选择加入。涉及数据最小化、用户知情和企业隐私审查；具体采集行为仍需核实。 | 0 评论、0 👍；带有 `area:security` 标签，尚无官方结论。 |
| [#121645 订阅续费后周额度仍显示耗尽](https://github.com/anthropics/claude-code/issues/121645) | 用户称续费后周用量仍为 100%，持续无法使用。值得澄清的是：**订阅续费与周额度重置是否属于不同周期**，不能仅凭报告认定为计费故障。 | 2 评论、0 👍；为展示样本中评论最多的 Issue。 |

## 3. 重要 PR 进展

过去 24 小时内更新的 PR 为 **0 条**，因此没有可供筛选的 10 项重要 PR，也无法从当前数据确认上述问题是否已有对应修复。

后续可关注：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)。无 PR 更新不代表没有内部开发进展。

## 4. 功能需求趋势

以下趋势仅基于展示的 30 条 Issue，不代表全部 50 条的完整分布。

- **把权限与项目规则转化为可执行配置**  
  用户希望提供账户级默认权限，并让 `/doctor` 识别应从 `CLAUDE.md` 迁移到 settings 强制执行的规则。方向是减少重复配置，并降低对模型“自觉遵守”的依赖。  
  相关：[账户级默认权限 #121633](https://github.com/anthropics/claude-code/issues/121633)、[规则检查 #121632](https://github.com/anthropics/claude-code/issues/121632)。

- **提升多会话与云环境的可控性**  
  需求包括显示终端所连接的后台会话，以及将项目云环境作为默认值、允许线程级覆盖，方便并行任务管理。  
  相关：[后台会话标识 #121649](https://github.com/anthropics/claude-code/issues/121649)、[线程级环境覆盖 #121643](https://github.com/anthropics/claude-code/issues/121643)。

- **降低 Skills 的发现和调用成本**  
  用户希望在 `AskUserQuestion` 的自定义回答框中获得技能名称补全；另有反馈要求清晰显示技能保存限流的计数和重置时间。  
  相关：[技能名称补全 #121659](https://github.com/anthropics/claude-code/issues/121659)、[技能保存限流反馈 #121653](https://github.com/anthropics/claude-code/issues/121653)。

- **增强跨端一致性与语音交互**  
  需求涉及桌面、Web、移动端统一置顶与最近列表，以及支持语音对话。当前均缺少互动支持，应视为需求线索而非已形成共识的优先级。  
  相关：[跨端列表同步 #121636](https://github.com/anthropics/claude-code/issues/121636)、[语音对话 #121654](https://github.com/anthropics/claude-code/issues/121654)。

## 5. 开发者关注点

1. **自主执行需要明确授权边界。** 发布 Issue、执行修复和分配 Agent 任务应分开确认；关键分支流程宜由 CI、分支保护和权限配置兜底。  
   参考：[#121652](https://github.com/anthropics/claude-code/issues/121652)、[#121639](https://github.com/anthropics/claude-code/issues/121639)。

2. **交互可靠性直接影响任务正确性。** 桌面端回答按钮被报告只发送按钮文字、遗漏待发送的行内评论；这类问题可能让开发者误以为完整上下文已经提交。  
   参考：[#121651](https://github.com/anthropics/claude-code/issues/121651)。

3. **失败原因需要可诊断，而非静默降级。** 云端环境变量不生效、Team 套餐 MCP events 未启用却缺少原因提示，都增加了排障成本。  
   参考：[#121629](https://github.com/anthropics/claude-code/issues/121629)、[#121631](https://github.com/anthropics/claude-code/issues/121631)。

4. **额度与返工成本需要更透明。** 除续费后的额度疑问外，还有用户质疑 2× 用量权益是否生效，以及错误执行导致的额外消耗；这些尚不能据此认定为统一故障。  
   参考：[#121645](https://github.com/anthropics/claude-code/issues/121645)、[#121644](https://github.com/anthropics/claude-code/issues/121644)、[#121655](https://github.com/anthropics/claude-code/issues/121655)。

**今日判断：** 当前样本最值得关注的不是新增模型能力，而是让现有 Agent 工作流更可控、客户端交互更可靠、异常状态更容易解释。上述方向具有较高工程相关性，但仍需更多复现、维护者反馈和修复记录来验证。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-31｜仓库：[openai/codex](https://github.com/openai/codex)**

> **数据口径**：根据提供的过去 24 小时数据整理：50 条更新的 Issues 中展示了评论数最多的 30 条，以下分析仅覆盖这 30 条；无新 Release，无 PR 更新。Issue 中的故障、模型名称及订阅权益描述均为用户反馈，不代表官方确认。

## 一、今日速览

今日社区讨论集中在**额度消耗透明度、任务执行可靠性和安全检查疑似误判**，其中“停止后仍有活动记录”“低使用量下额度明显下降”值得优先排查。工具链方面，Plan Mode 交互回归 Issue 已关闭，但现有数据不足以确认修复；跨线程配置、会话归档和远程连接仍有未解决报告。过去 24 小时未见版本发布或 PR 更新，暂不能据此判断相关问题的修复进度。

## 二、社区热点 Issues

### 1. 停止任务后仍出现长时间活动，周额度下降
**[#71808](https://github.com/openai/codex/issues/71808)｜OPEN｜4 条评论**

- **反馈**：Windows 用户称，在 Skydive 中停止任务、经历网络中断后，发现约 10 小时 40 分钟的活动记录，且 `task_ids` 为空，周额度下降约 40%。
- **重要性**：涉及任务停止语义、后台执行生命周期与额度归因，直接影响用户对成本可控性的信任。
- **社区反应**：为展示样本中评论最多的 Issue；另有停止后疑似继续轮询或重试的相近报告 [#71831](https://github.com/openai/codex/issues/71831)，但尚不能确认同一根因。

### 2. 几乎未使用，隔夜共享额度仍明显下降
**[#71858](https://github.com/openai/codex/issues/71858)｜OPEN｜1 条评论**

- **反馈**：用户称共享周额度剩余比例从 81% 降至 50%，期间几乎没有使用。
- **重要性**：与额度计量、跨产品共享规则及使用记录可解释性有关。
- **社区反应**：另有“20 分钟会话消耗约 40%”的报告 [#71821](https://github.com/openai/codex/issues/71821)。多条反馈形成值得跟踪的信号，但不足以证明存在统一计量故障。

### 3. Plan Mode 结构化提问退化为纯文本
**[#71823](https://github.com/openai/codex/issues/71823)｜CLOSED｜3 条评论**

- **反馈**：CLI `0.180.0` 中，`request_user_input_async` 的问题仅渲染为文本，缺少答案选择控件。
- **重要性**：破坏规划阶段的人机确认流程，影响依赖结构化交互的开发任务。
- **社区反应**：讨论量居展示样本前列，当前已关闭；未提供关闭原因、修复提交或发布版本，**不能等同于已修复上线**。

### 4. 跨线程消息写入不兼容的推理配置
**[#71826](https://github.com/openai/codex/issues/71826)｜OPEN｜2 条评论**

- **反馈**：用户称 `send_message_to_thread` 将接收会话的推理配置写为模型不支持的 `minimal`，导致原本正常的聊天不可用。
- **重要性**：暴露跨线程调用中的参数校验、模型能力兼容及配置隔离问题。
- **社区反应**：已有 2 条评论；现有摘要未显示修复方案或维护者结论。

### 5. Linux 沙箱权限控制产生文件系统副作用
**[#71857](https://github.com/openai/codex/issues/71857)｜OPEN｜1 条评论**

- **反馈**：报告汇总了 Bubblewrap 为实施文件系统限制而创建文件或目录所带来的问题。
- **重要性**：沙箱不仅需要限制访问，也应避免意外改变工作目录，影响构建、测试与仓库清洁度。
- **社区反应**：该 Issue 以问题整合为目标，说明已有多份相关报告；“相同底层机制”的判断仍待进一步核实。

### 6. 授权只读 QA 被安全检查中断
**[#71853](https://github.com/openai/codex/issues/71853)｜OPEN｜1 条评论**

- **反馈**：Windows 用户称，授权的只读软件 QA 任务触发了疑似网络安全误判。
- **重要性**：如果正常开发任务被错误拦截，会降低工具在测试、运维和缺陷分析场景中的可用性。
- **社区反应**：编译器开发 [#71851](https://github.com/openai/codex/issues/71851)、缺陷发现 [#71836](https://github.com/openai/codex/issues/71836) 也有类似投诉。当前只能确认存在多场景反馈，不能独立判定各案例是否误判。

### 7. 归档其他任务后，活动会话记录异常
**[#71854](https://github.com/openai/codex/issues/71854)｜OPEN｜0 条评论**

- **反馈**：Windows 用户称，归档任务 B 后，仍在生成内容的会话 A 无法重新打开，其最新记录文件出现在归档目录。
- **重要性**：涉及会话标识匹配、数据库与文件状态一致性，存在工作记录不可访问的风险。
- **社区反应**：尚无评论，但潜在影响较高，值得优先补充复现步骤与状态恢复验证。

### 8. “已完成”或“已交接”不等于实际执行成功
**[#71832](https://github.com/openai/codex/issues/71832)｜OPEN｜1 条评论**

- **反馈**：用户指出，代理报告完成或交接时，执行记录未能证明计划任务成功或修改确已保存。
- **重要性**：自动化工作流需要可验证结果，而非仅依赖自然语言状态说明。
- **社区反应**：报告明确将此问题与一般执行中断区分，关注点是完成证据与验收机制。

### 9. App Server 请求流式暴露 MCP 工具参数
**[#71846](https://github.com/openai/codex/issues/71846)｜OPEN｜1 条评论**

- **需求**：第三方宿主希望在 MCP 工具调用过程中增量接收参数，而不是等待参数全部生成。
- **重要性**：有助于改善交互式可视化、工具调用进度展示及长参数生成时的等待体验。
- **社区反应**：提出者提供了 Agentilogue、Showcery 等具体集成场景，需求背景较清晰。

### 10. Codex Remote 反复断连、无法发送回复
**[#71849](https://github.com/openai/codex/issues/71849)｜OPEN｜0 条评论**

- **反馈**：Windows 桌面主机与 macOS/iOS 客户端配合使用时出现远程连接问题。
- **重要性**：远程开发依赖连接恢复、会话持续性与双向消息可靠传递。
- **社区反应**：尚无评论或已知解决方案，后续需要明确断连条件及客户端差异。

## 三、重要 PR 进展

**过去 24 小时内更新的 PR 为 0，暂无可列出的重要 PR。**

目前无法从所给数据确认上述问题对应的修复提交、合并状态或上线时间。可继续关注仓库的 [Pull Requests](https://github.com/openai/codex/pulls)。

## 四、功能需求趋势

| 方向 | 社区诉求与分析 | 代表 Issues |
|---|---|---|
| **额度透明度与使用弹性** | 解释额度下降与重置时间，同时希望支持月度额度、结转及更稳定的权益安排 | [#71839](https://github.com/openai/codex/issues/71839)、[#71859](https://github.com/openai/codex/issues/71859)、[#71824](https://github.com/openai/codex/issues/71824) |
| **代理主动性可配置** | 希望限制自动决策范围，保留架构选择和实现范围的用户控制权 | [#71834](https://github.com/openai/codex/issues/71834)、[#71855](https://github.com/openai/codex/issues/71855) |
| **跨设备任务连续性** | 不仅需要远程访问，还希望将当前会话及执行权可靠地交接到另一台授权设备 | [#71844](https://github.com/openai/codex/issues/71844)、[#71849](https://github.com/openai/codex/issues/71849) |
| **工具与技能可观测性** | 希望看到工具参数流、已安装 Skills、使用记录和性能信息 | [#71846](https://github.com/openai/codex/issues/71846)、[#71850](https://github.com/openai/codex/issues/71850) |
| **安全中断后的可操作反馈** | 希望明确任务当前状态、未完成部分及受支持的私密反馈渠道 | [#71811](https://github.com/openai/codex/issues/71811)、[#71807](https://github.com/openai/codex/issues/71807) |

注：跨设备交接需求 [#71844](https://github.com/openai/codex/issues/71844) 已因重复而关闭，并归并至 [#70577](https://github.com/openai/codex/issues/70577)，不代表功能已经交付。

## 五、开发者关注点

- **停止、完成、交接需要明确且可验证的语义。** 开发者需要知道任务是否真正停止、修改是否落盘、执行结果是否通过验证。参考：[#71808](https://github.com/openai/codex/issues/71808)、[#71832](https://github.com/openai/codex/issues/71832)。
- **成本需要可追踪，而不只是显示一个余额。** 使用记录若能关联具体任务、时间段及后台重试，将更有利于解释额度变化。参考：[#71831](https://github.com/openai/codex/issues/71831)、[#71858](https://github.com/openai/codex/issues/71858)。
- **基础状态一致性优先于界面便利性。** 跨线程配置和归档操作不应破坏其他活动会话。参考：[#71826](https://github.com/openai/codex/issues/71826)、[#71854](https://github.com/openai/codex/issues/71854)。
- **限制应前置告知，错误应便于定位。** 音频被接受后才提示时长限制、Windows 插件准备失败，都会增加无效排障成本。参考：[#71828](https://github.com/openai/codex/issues/71828)、[#71816](https://github.com/openai/codex/issues/71816)。

**分析结论**：本期可见样本更突出的是“可控、可解释、可验证”，而非单纯增加模型或功能。由于单条 Issue 评论数仅为 0–4 条、展示样本点赞均为 0，上述判断应视为需要持续跟踪的社区信号，而非已形成广泛共识的结论。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-31｜仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

> 本报基于所提供的 GitHub 数据整理，未进行实时核验。数据窗口包含 8 条 Issue、15 条 PR；`CLOSED` 不等于已合并，以下不将关闭状态视为修复已上线。

## 1. 今日速览

今日最需关注的是 **12 月 31 日 Nightly 发布失败**，自动化 Issue 已标记为 `priority/p0`；提供的数据中同时列有 12 月 30 日的 Nightly Release。研发活动集中在 **多 Agent/MCP 连接隔离、记忆提取并发锁及搜索结果可靠性**，多项问题已有对应修复 PR，但多数仍处于开放状态。  
相关：[发布失败 #31201](https://github.com/google-gemini/gemini-cli/issues/31201) · [MCP 连接修复 #31187](https://github.com/google-gemini/gemini-cli/pull/31187) · [并发锁修复 #31194](https://github.com/google-gemini/gemini-cli/pull/31194)

## 2. 版本发布

### [v0.76.0-nightly.20261230.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261230.g4b0312ccb)

所提供的 Release 摘要包含两项变更：

- **IDE 信任状态同步**：在评估工作区信任之前，同步初始 IDE 信任状态，修正信任检查的执行顺序。[PR #30890](https://github.com/google-gemini/gemini-cli/pull/30890)
- **本地子 Agent 执行加固**：增强执行稳健性并改善失败反馈。原始发布说明在此处截断，无法确认更多实现细节。[Release 详情](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261230.g4b0312ccb)

**发布风险提示**：`v0.76.0-nightly.20261231.g4b0312ccb` 的 Nightly 工作流失败，目前数据未提供失败原因或恢复结果。需要升级或复现问题的开发者应先核对发布状态。[Issue #31201](https://github.com/google-gemini/gemini-cli/issues/31201) · [工作流日志](https://github.com/google-gemini/gemini-cli/actions/runs/52869079744)

## 3. 社区热点 Issues

**本次仅提供 8 条 Issue，因此全部列出，不补造至 10 条。** 所有条目均为 OPEN、👍 为 0；除发布失败外，其余均带有 `status/need-triage` 标签。当前评论量较低，不宜据此判断广泛社区共识。

| Issue | 核心问题与重要性 | 社区反应与进展 |
|---|---|---|
| **[ #31201：Nightly 发布失败](https://github.com/google-gemini/gemini-cli/issues/31201)** | 影响最新 Nightly 的交付，是本批数据中唯一标记为 **P0** 的问题。 | 机器人自动提交，0 条评论；尚无失败诊断或恢复信息。 |
| **[#31183：一个 Agent 的 MCP 发现失败导致其他 Agent 断连](https://github.com/google-gemini/gemini-cli/issues/31183)** | 共享服务器存在故障传播：一个 Agent 失败，可能中断另一个 Agent 正在执行的工具调用，并使主 Agent 丢失工具。 | 2 条评论；已有开放修复 [PR #31187](https://github.com/google-gemini/gemini-cli/pull/31187)。 |
| **[#31184：记忆提取锁可被两个会话同时持有](https://github.com/google-gemini/gemini-cli/issues/31184)** | 多会话可能同时对同一项目启动记忆提取，暴露后台任务互斥机制的竞态风险。 | 1 条评论；已有开放修复 [PR #31194](https://github.com/google-gemini/gemini-cli/pull/31194)。 |
| **[#31185：缺少 ripgrep 时搜索漏文件](https://github.com/google-gemini/gemini-cli/issues/31185)** | `*.{ts,tsx}`、`src/**` 等模式可能返回“无匹配”，且缺少告警，容易让模型误判代码不存在。 | 1 条评论；对应 [PR #31196](https://github.com/google-gemini/gemini-cli/pull/31196) 已关闭，但未提供合并状态。 |
| **[#31182：等价主机名的私有地址检查不一致](https://github.com/google-gemini/gemini-cli/issues/31182)** | 大小写、末尾带点的完整域名可能得到不同检查结果，涉及网络访问边界的一致性。现有摘要不足以确认具体可利用影响。 | 1 条评论；本批数据未见对应修复 PR。 |
| **[#31186：ACP 加载不存在会话返回错误码不准确](https://github.com/google-gemini/gemini-cli/issues/31186)** | 返回 `-32603` 内部错误，而非 `-32002` 资源不存在，影响客户端错误分类与恢复处理。 | **3 条评论，为本批最多**；已有开放修复 [PR #31188](https://github.com/google-gemini/gemini-cli/pull/31188)。 |
| **[#31193：Completar Codigos](https://github.com/google-gemini/gemini-cli/issues/31193)** | 内容主要是规则配置片段，缺少明确的 Gemini CLI 复现步骤，暂不能认定为代码补全功能需求。 | 2 条评论；需进一步澄清使用场景与预期行为。 |
| **[#31174：认证文档页面反馈](https://github.com/google-gemini/gemini-cli/issues/31174)** | 指向认证文档，但描述不足以定位问题，暂无法判断是内容缺失、理解障碍还是其他异常。 | 1 条评论；带有扩展及文档标签，仍待补充信息。 |

## 4. 重要 PR 进展

以下选取 10 项与可靠性、数据保护及交互体验直接相关的 PR。**描述的是提交方案，不代表功能已随版本交付。**

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| **[#31187：隔离 MCP 发现失败](https://github.com/google-gemini/gemini-cli/pull/31187)** | OPEN | 避免第二个 Agent 发现失败时断开其他 Agent 正在使用的共享客户端，保护在途工具调用。 |
| **[#31180：共享子 Agent 初始化中的 MCP 连接](https://github.com/google-gemini/gemini-cli/pull/31180)** | OPEN | 处理并发初始化竞态，避免同一内联 MCP 配置启动重复服务进程，或后加入的 Agent 缺失工具。 |
| **[#31195：清理已结束子 Agent 的 MCP 注册表](https://github.com/google-gemini/gemini-cli/pull/31195)** | CLOSED | 修正注册与移除时对象身份不一致的问题，确保子 Agent 结束后可移除对应注册表。 |
| **[#31194：记忆提取锁原子化](https://github.com/google-gemini/gemini-cli/pull/31194)** | OPEN | 修复锁被重复获取及误删其他会话锁的问题，覆盖崩溃后恢复、锁初始化等并发场景。 |
| **[#31196：修正搜索回退路径的 glob 匹配](https://github.com/google-gemini/gemini-cli/pull/31196)** | CLOSED | 使无 ripgrep 时的 `grep_search` 正确处理花括号、递归目录等模式，减少静默漏搜。 |
| **[#31188：修正 ACP 未知会话错误码](https://github.com/google-gemini/gemini-cli/pull/31188)** | OPEN | 对不存在的 `session/load` ID 返回 `-32002`，附带 `data.sessionId`，替代内部错误及 CLI 帮助文本。 |
| **[#31197：无法读取快捷键配置时停止终端设置](https://github.com/google-gemini/gemini-cli/pull/31197)** | CLOSED | 避免将读取错误误判为文件不存在，进而覆盖用户已有的 `keybindings.json`。 |
| **[#31198：改善 Shell 模式焦点与提示](https://github.com/google-gemini/gemini-cli/pull/31198)** | OPEN | 移除基于 150ms 无输出判断的 Tab 失焦逻辑，并抑制 Shell 模式下不必要的 “Thinking…” 指示。 |
| **[#31175：减少不可信标志检查误报](https://github.com/google-gemini/gemini-cli/pull/31175)** | OPEN | 目标是减少本地 Shell 输出导致的运行中断；提交者说明不会放宽既有安全检查，仍需评审验证。 |
| **[#31189：修正 `/rewind` 文件数量统计](https://github.com/google-gemini/gemini-cli/pull/31189)** | OPEN | 避免按文件 basename 去重，使不同目录下的同名文件被分别计入统计；摘要未表明回退操作本身有误。 |

## 5. 功能需求趋势

本批 Issues 主要是**缺陷与可靠性反馈**，没有足够证据表明新模型支持或性能优化成为热点。

- **多 Agent 与多会话可靠性**：共享 MCP 的故障隔离、记忆提取的互斥执行，显示并行使用场景正在暴露状态管理问题。[#31183](https://github.com/google-gemini/gemini-cli/issues/31183) · [#31184](https://github.com/google-gemini/gemini-cli/issues/31184)
- **工具结果可信度与环境兼容性**：开发者不仅需要搜索可用，更需要不同依赖环境下保持一致语义，避免“没有找到”被误解为“代码不存在”。[#31185](https://github.com/google-gemini/gemini-cli/issues/31185)
- **协议与安全边界的一致性**：ACP 错误码和主机名检查都反映出对边界行为准确、可预测的要求。[#31186](https://github.com/google-gemini/gemini-cli/issues/31186) · [#31182](https://github.com/google-gemini/gemini-cli/issues/31182)
- **发布交付稳定性**：Nightly 故障是明确的交付阻塞信号，但单次事件不足以判断长期发布质量趋势。[#31201](https://github.com/google-gemini/gemini-cli/issues/31201)

另外两条反馈信息不足，暂不据此推断代码补全或认证文档需求正在升温。[#31193](https://github.com/google-gemini/gemini-cli/issues/31193) · [#31174](https://github.com/google-gemini/gemini-cli/issues/31174)

## 6. 开发者关注点

1. **避免静默错误影响 Agent 判断**：搜索漏文件比显式报错更难发现，依赖回退路径需要清晰、一致的行为。[#31185](https://github.com/google-gemini/gemini-cli/issues/31185)
2. **让并行 Agent 真正相互隔离**：共享连接不应放大单个 Agent 的失败；会话级后台任务也需要可靠互斥。[#31183](https://github.com/google-gemini/gemini-cli/issues/31183) · [#31184](https://github.com/google-gemini/gemini-cli/issues/31184)
3. **保护用户配置与操作可预期性**：配置不可读时应停止而非覆盖，Tab 与 Shell 状态提示不应干扰正常操作。[#31197](https://github.com/google-gemini/gemini-cli/pull/31197) · [#31198](https://github.com/google-gemini/gemini-cli/pull/31198)
4. **降低安全误报，但保留防护边界**：减少正常本地输出触发的中断，是当前安全与可用性平衡的一项具体工作。[#31175](https://github.com/google-gemini/gemini-cli/pull/31175)

**近期建议优先跟踪：Nightly 发布恢复、MCP 并发修复评审，以及搜索回退修复是否合并并进入可用版本。**

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-31**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 本日报基于提供的过去 24 小时数据整理。部分 Release 和 Issue 摘要被截断；问题描述为报告者反馈，不代表已获维护者确认。

## 1. 今日速览

今日发布 **2 个版本**，重点改善工具密集型对话的上下文压缩、消息保留，以及 Gemini 对部分 MCP 工具定义的兼容性。社区新增关注集中在子代理模型配置、会话恢复一致性、远程长上下文和 Windows 企业环境下的语音可用性。

本次数据包含 **8 条 Issue，其中 6 条待分诊、2 条因无效关闭**；未提供过去 24 小时内更新的 PR。有效议题均暂无评论或点赞，因此尚不能据此判断社区共识或热度排名。[仓库动态](https://github.com/github/copilot-cli)

## 2. 版本发布

### [v1.0.130-20](https://github.com/github/copilot-cli/releases/tag/v1.0.130-20)
主要修复：
- **Gemini 与 MCP 兼容性**：修复启用的 MCP 工具定义含递归映射值时，Gemini 拒绝提示的问题，涉及 Azure DevOps 工作项工具等场景。
- **上下文用量显示**：修复首次请求前，`/context` 和页脚高估延迟加载 MCP 工具上下文占用的问题。
- 更新还涉及重复图片拒绝错误，但原始摘要被截断，无法确认完整触发条件。

**开发者影响：** 使用 Gemini、Azure DevOps MCP 或依赖上下文用量指标的用户值得重点验证。

### [v1.0.130-19](https://github.com/github/copilot-cli/releases/tag/v1.0.130-19)
主要改进与修复：
- **压缩可靠性**：改善由另一模型总结工具密集型对话时的上下文压缩可靠性。
- **消息保留**：修复 Copilot Fusion 后续压缩对话时，未保留用户在执行轮次中发送的消息的问题。
- 修复大段粘贴后 Enter 偶尔无法提交提示的问题；完整适用场景因摘要截断未能确认。

**开发者影响：** 长会话、多工具调用和执行中追加指令的工作流是本轮更新的重点受益场景。

## 3. 社区热点 Issues

本次仅有 **6 条有效技术议题**，以下全部列出，不足 10 条不补造。它们当前均为 **OPEN / triage，0 评论、0 👍**；排序依据潜在影响，而非社区互动热度。

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| [#5885 会话恢复丢失 `preToolUse` hook 修改](https://github.com/github/copilot-cli/issues/5885) | 报告称恢复会话后，hook 对历史内容的修改未被保留，导致提示缓存失效、Claude 推理内容丢失。若复现，将影响会话恢复的一致性与缓存效率。 | 暂无讨论；报告明确注明由 AI 调查并撰写，仍需独立复现。 |
| [#5887 显式配置模型后，`rubber-duck` 仍不可用](https://github.com/github/copilot-cli/issues/5887) | 报告称在使用 GPT 系列父模型、账户未启用 Claude 模型时，即使显式配置子代理模型，仍出现 `critic_unavailable`，子代理未被注册。涉及多模型编排与配置优先级。 | 暂无讨论，等待分诊与配置行为确认。 |
| [#5882 Windows 安全策略阻断语音依赖 DLL](https://github.com/github/copilot-cli/issues/5882) | 报告称运行时下载的 `onnxruntime-genai.dll` 未签名，被 AppLocker/WDAC 发布者规则阻止，导致语音听写失败。对受管企业终端的部署兼容性影响较大。 | 暂无讨论，尚无维护者处理方案。 |
| [#5881 远程托管会话无法选择长上下文](https://github.com/github/copilot-cli/issues/5881) | 使用 `--host-environment` 连接另一台机器托管的会话时，客户端无法启用长上下文。可能限制远程开发中的大型代码库分析与长任务处理。 | 暂无讨论，等待复现与分诊。 |
| [#5886 代理无法可靠执行自身 CLI 控制操作](https://github.com/github/copilot-cli/issues/5886) | 报告指出缺少受支持的方式，让代理执行会话分叉、列出语音模型等自身控制操作。反映 shell 工具能力与 CLI 会话管理接口之间的缺口。 | 暂无讨论，尚未形成设计结论。 |
| [#5884 支持渲染 LaTeX 表达式](https://github.com/github/copilot-cli/issues/5884) | 希望将 `$`、`$$` 包裹的公式渲染为数学表达式，而非纯文本，可改善数学、科研和算法解释场景的可读性。 | 暂无讨论，属于功能提案。 |

**已过滤的无效议题：** [#5883](https://github.com/github/copilot-cli/issues/5883) 与 [#5880](https://github.com/github/copilot-cli/issues/5880) 均已关闭并标记 `invalid`，未提供可用于产品分析的技术反馈。

## 4. 重要 PR 进展

**提供的数据中，过去 24 小时内更新的 PR 为 0 条**，因此没有可列出的重要 PR，也无法将本轮发布修复对应到具体合并记录。这不代表仓库没有其他开发活动。[查看 PR 列表](https://github.com/github/copilot-cli/pulls)

## 5. 功能需求趋势

以下为小样本中的方向性信号，不代表已形成高频需求或社区共识：

- **会话状态与上下文一致性**：用户关注恢复后是否保留 hook 修改，以及远程会话能否使用长上下文；版本更新也在改善压缩可靠性。相关议题：[ #5885](https://github.com/github/copilot-cli/issues/5885)、[#5881](https://github.com/github/copilot-cli/issues/5881)。
- **多模型代理配置的可预测性**：显式配置是否生效、子代理为何不可用，需要更清晰的行为约定与诊断信息。相关议题：[#5887](https://github.com/github/copilot-cli/issues/5887)。
- **面向代理的 CLI 控制接口**：用户希望会话管理等操作具备稳定、受支持的程序化入口。相关议题：[#5886](https://github.com/github/copilot-cli/issues/5886)。
- **企业环境部署兼容性**：运行时依赖的签名、分发方式及其与终端安全策略的兼容性成为实际使用门槛。相关议题：[#5882](https://github.com/github/copilot-cli/issues/5882)。
- **终端输出表达能力**：除代码与 Markdown 外，数学公式渲染也是专业使用场景中的体验需求。相关议题：[#5884](https://github.com/github/copilot-cli/issues/5884)。

## 6. 开发者关注点

1. **恢复会话应保持语义一致。** 对依赖 hooks 和提示缓存的工作流，建议优先验证恢复前后的上下文是否一致。[#5885](https://github.com/github/copilot-cli/issues/5885)
2. **模型配置需要可诊断。** 子代理不可用时，应能区分模型目录限制、配置未生效和工具注册失败。[#5887](https://github.com/github/copilot-cli/issues/5887)
3. **本地与远程能力应清晰对齐。** 长上下文等关键能力在附加会话中的限制，会直接影响远程开发体验。[#5881](https://github.com/github/copilot-cli/issues/5881)
4. **企业可部署性不仅是安装成功。** 语音功能的运行时依赖也需要满足组织既有的签名与应用控制策略。[#5882](https://github.com/github/copilot-cli/issues/5882)
5. **自动化需要稳定接口，而非依赖终端 UI 操作。** 会话分叉、能力查询等控制操作，是代理工作流进一步自动化的基础。[#5886](https://github.com/github/copilot-cli/issues/5886)

**总体判断：** 今日核心信号是对复杂工作流可靠性的持续打磨：发布侧改善上下文处理与工具兼容性，反馈侧则暴露了会话恢复、多模型配置和企业部署中的边界问题。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-31

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)。统计窗口为所提供的过去 24 小时数据；分析基于展示的 30 条 Issues、20 条 PR，并非全部更新记录。**CLOSED 不等于已修复或已合并**；PR 评论数缺失，不据此判断讨论热度。

## 1. 今日速览

OpenCode 发布 Rust 终端客户端 **`opencode-native 0.1.0-preview.11`**，沿用现有 TUI 的交互方式与服务端体系，仍处于预览阶段。社区反馈集中在 Desktop 2.7.0 使用体验、认证与模型接入、CLI 自动化可靠性；相关 PR 则重点处理 Linux 图片粘贴、Nix 构建、MCP 连接与 Shell 权限规则等问题。

## 2. 版本发布

### [cli-rs-v0.1.0-preview.11](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.11)

- **发布内容**：Rust 编写的新终端客户端 `opencode-native`，外观和操作方式接近现有 `opencode` TUI。
- **架构兼容**：使用相同服务端，下载包中包含服务端。
- **验证范围**：发布说明明确提到 Linux x64 运行验证，以及 Linux、Windows CI 完整测试。
- **使用建议**：适合尝鲜和兼容性验证，暂不宜仅凭此次发布将其视为稳定版替代品。所提供说明在平台支持部分被截断，无法确认完整支持范围。

## 3. 社区热点 Issues

以下综合讨论量、工作流阻断程度及潜在影响范围选取。评论数仅代表当前样本中的讨论量，不代表受影响用户规模。

| Issue | 核心问题与重要性 | 社区反应与状态 |
|---|---|---|
| [#77571 插件前置钩子重复触发](https://github.com/anomalyco/opencode/issues/77571) | 一次逻辑工具调用触发两次 `tool.execute.before`，第二次缺少输入且调用 ID 不同，影响插件审计、调用关联及前置处理逻辑。 | **6 条评论，已关闭**，与 OAuth 问题并列样本评论数最高；未提供关闭原因。 |
| [#77527 OAuth 重复登录产生重复账户](https://github.com/anomalyco/opencode/issues/77527) | 相同账户通过“添加账户”再次登录后产生新条目，影响账户管理的一致性。 | **6 条评论，开放**，标记 `status/repro-simulated`；涉及 ChatGPT、Google AI Ultra、OpenCode Console 等登录场景。 |
| [#77572 Web 端 Mermaid 缩放闪烁](https://github.com/anomalyco/opencode/issues/77572) | 调整右侧栏宽度时图表持续重渲染，影响技术文档和架构图阅读。 | **4 条评论，开放**，标记 `status/repro-simulated`；报告称 Desktop 无同类现象。 |
| [#77533 智谱兼容接口空响应循环](https://github.com/anomalyco/opencode/issues/77533) | CLI 1.19.6 接入智谱 Anthropic 兼容接口时，出现无限 0-token 完成循环，直接阻断模型使用。 | **4 条评论，已关闭**；报告称此前相关问题因不活跃关闭但未修复，当前数据不能证明故障已解决。 |
| [#77509 本地模型提问卡片不显示](https://github.com/anomalyco/opencode/issues/77509) | llama.cpp 提供的模型调用 question 工具时缺少 `header`，Desktop 卡在“等待回答”，且无可操作卡片。 | **3 条评论，开放**，标记回归及 `status/repro-simulated`；反映客户端对模型输出差异的容错不足。 |
| [#77504 Frontmatter 导致扩展内容不加载](https://github.com/anomalyco/opencode/issues/77504) | 字段值以带引号的单词开头、后接其他文本时，Skills、Agents、Commands 可能被忽略，且缺少明显提示。 | **3 条评论，开放，标记 reproduced**；影响依赖文件配置的扩展工作流。 |
| [#77602 Linux 微信截图无法粘贴](https://github.com/anomalyco/opencode/issues/77602) | 剪贴板声明 PNG、实际提供 BMP，导致 Desktop 2.7.0 粘贴静默失败；用户称 2.6.7 可用。 | **2 条评论，开放**，标记 `status/repro-simulated`；已有对应修复 PR [#77610](https://github.com/anomalyco/opencode/pull/77610)。 |
| [#77584 Nix Desktop 构建失败](https://github.com/anomalyco/opencode/issues/77584) | 构建要求系统 AWS-LC，但 Nix 输入未提供对应依赖，阻断 Nix 用户安装。 | **2 条评论，开放，标记 reproduced 和 regression**；已有修复 PR [#77587](https://github.com/anomalyco/opencode/pull/77587)。 |
| [#77563 CLI 干扰同会话 Desktop 权限请求](https://github.com/anomalyco/opencode/issues/77563) | `opencode run --session` 运行期间，可能自动拒绝并非由其发起的轮次权限请求，影响脚本与桌面共用长会话。 | **2 条评论，开放**，标记 `status/repro-simulated`；值得多客户端协作用户重点关注。 |
| [#77534 CLI 成功退出却漏掉最终回复](https://github.com/anomalyco/opencode/issues/77534) | 后台任务通知与会话空闲时序竞争，可能导致 `opencode run` 返回退出码 0，却不输出最后回复。 | **2 条评论，开放**，标记 `status/repro-simulated`；对依赖退出码和标准输出的自动化流程风险较高。 |

## 4. 重要 PR 进展

**以下 10 项均为 OPEN，尚不能视为已合并或已随版本发布。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#77610 修复 PNG 标签下的 BMP 粘贴](https://github.com/anomalyco/opencode/pull/77610) | 处理 Linux 微信剪贴板 MIME 类型与实际图片内容不一致的情况，对应 #77602。 | 恢复截图输入工作流，减少静默失败。 |
| [#77608 改善 MCP 协商与连接池](https://github.com/anomalyco/opencode/pull/77608) | 修复 MCP 协议协商、连接池及短探测相关问题，包括重试被包装的临时网络错误。 | 提升外部工具连接稳定性。 |
| [#77607 避免快照清理阻塞 Location 启动](https://github.com/anomalyco/opencode/pull/77607) | 调整 Code Mode 快照清理流程，针对重启后缓存快照清扫影响启动的问题。 | 改善服务重启后的启动响应。 |
| [#77605 补齐内置浏览器与预览能力](https://github.com/anomalyco/opencode/pull/77605) | 覆盖 iframe 交互、控制台采集、Web Worker 离线模式、本地文件预览刷新和历史记录等。 | 扩大桌面内浏览与调试可用范围；PR 作者称通过指定工具扫描中的全部非阻塞用例。 |
| [#77601 扩展 Windows Git Bash 查找](https://github.com/anomalyco/opencode/pull/77601) | 支持 Git 位于 `mingw64`、`ucrt64`、`clang64` 等目录时定位 Bash。 | 改善 Windows 多工具链安装布局兼容性。 |
| [#77599 保存更精确的 Shell 权限前缀](https://github.com/anomalyco/opencode/pull/77599) | 调整权限前缀保存，使更窄的规则仍能匹配原始命令。 | 改善授权规则的精确性与可复用性。 |
| [#77597 统一 Shell 等价写法的权限匹配](https://github.com/anomalyco/opencode/pull/77597) | 让 `deny`、`ask` 规则匹配等价的命令写法。 | 提高权限策略执行的一致性。 |
| [#77595 Rust 客户端登录不再等待额度查询](https://github.com/anomalyco/opencode/pull/77595) | 将登录完成与使用额度响应解耦，避免慢查询拖住登录对话框。 | 减少“已登录但界面仍等待”的体验问题。 |
| [#77592 修正模型目录冒烟检查](https://github.com/anomalyco/opencode/pull/77592) | 通过配置启用供应商，避免以虚假 `"smoke"` 凭据请求真实 API。 | 降低发布检查偶发失败及无意义外部调用。 |
| [#77587 补充 Nix 构建 AWS-LC 依赖](https://github.com/anomalyco/opencode/pull/77587) | 将 AWS-LC 加入 Desktop 构建输入，对应 #77584。 | 直接处理 Nix Desktop 构建阻断。 |

## 5. 功能需求趋势

### ① Desktop 工作台：增强会话导航与插件交互
用户希望在保留 Recent 侧栏的同时显示顶部会话标签，并恢复运行中会话的底部固定选项；插件开发者则希望获得消息渲染、提及提供器、输入框插入和剪贴板写入能力。方向是让 Desktop 更适合多会话和扩展开发，而不只是聊天界面。  
相关：[顶部标签 #77569](https://github.com/anomalyco/opencode/issues/77569) · [侧栏排序 #77604](https://github.com/anomalyco/opencode/issues/77604) · [插件 API #77611](https://github.com/anomalyco/opencode/issues/77611)

### ② 多模态与办公内容：从“能添加”走向“完整可用”
需求覆盖多图浏览、Outlook 邮件拖入，以及视频附件向模型的正确传递。重点不仅是支持附件类型，还包括内容完整性和输入端预览体验。  
相关：[多图查看 #77606](https://github.com/anomalyco/opencode/issues/77606) · [Outlook 拖入 #77590](https://github.com/anomalyco/opencode/issues/77590) · [视频输入 #77515](https://github.com/anomalyco/opencode/issues/77515)

### ③ 内置浏览器：适配真实企业登录流程
异步获取登录密钥后通过 `window.open` 打开的 SSO 页面无法正常打开，说明内置浏览器还需适配复杂认证流程。  
相关：[SSO 新窗口 #77581](https://github.com/anomalyco/opencode/issues/77581)

### ④ 性能与无障碍：减少不必要的动画开销
用户反馈“减少动态效果”未停止侧栏加载动画，并报告单次测试中隐藏侧栏后功耗下降约 1.9 W。该数值尚非普遍基准，但显示节能与无障碍设置的一致性受到关注。  
相关：[动画与功耗 #77579](https://github.com/anomalyco/opencode/issues/77579)

### ⑤ 模型接入：更关注能力兑现和费用透明
反馈涉及已列出模型却无法调用、插件模型上报费用被忽略等。当前样本体现的重点是已有接入的可靠性和可观测性，而非单纯增加模型数量。  
相关：[模型可用性 #77494](https://github.com/anomalyco/opencode/issues/77494) · [费用上报 #77561](https://github.com/anomalyco/opencode/issues/77561)

## 6. 开发者关注点

- **静默失败难排查**：配置内容不加载、图片粘贴无反应、CLI 漏输出等问题缺少明确错误信号。应优先关注错误可见性，而不仅是修复触发条件。  
  参考：[配置加载 #77504](https://github.com/anomalyco/opencode/issues/77504) · [CLI 输出 #77534](https://github.com/anomalyco/opencode/issues/77534)

- **共享会话的状态与权限边界**：CLI、Desktop、后台任务同时操作会话时，容易出现请求归属和生命周期竞争问题。  
  参考：[权限请求归属 #77563](https://github.com/anomalyco/opencode/issues/77563) · [后台任务时序 #77534](https://github.com/anomalyco/opencode/issues/77534)

- **跨平台兼容需要覆盖真实应用行为**：Linux 剪贴板、Nix 系统依赖、Windows Git 安装路径均显示，仅验证标准环境不足以覆盖实际开发机。  
  参考：[Linux 剪贴板 #77602](https://github.com/anomalyco/opencode/issues/77602) · [Nix 构建 #77584](https://github.com/anomalyco/opencode/issues/77584) · [Git Bash PR #77601](https://github.com/anomalyco/opencode/pull/77601)

- **模型兼容不能只看接口名称**：OpenAI／Anthropic 兼容接口及 AI SDK 桥接仍存在字段容错、流式响应、媒体能力和费用传递差异。  
  参考：[本地模型工具调用 #77509](https://github.com/anomalyco/opencode/issues/77509) · [智谱流式响应 #77533](https://github.com/anomalyco/opencode/issues/77533) · [视频传递 #77515](https://github.com/anomalyco/opencode/issues/77515)

- **问题关闭与实际交付需要区分**：例如斜杠命令问题及对应 PR 均已关闭，但当前数据未提供合并和发布信息；生产环境仍应结合后续版本说明验证。  
  参考：[Issue #77598](https://github.com/anomalyco/opencode/issues/77598) · [PR #77600](https://github.com/anomalyco/opencode/pull/77600)

**今日判断：**当前样本的主线是“新 Rust 客户端推进 + 现有工作流可靠性补强”。生产用户宜优先跟踪阻断性修复是否合并、是否进入发行版；插件与自动化开发者则应重点回归钩子调用、权限归属和最终输出完整性。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-31

## 今日速览

今日提供的数据窗口内共有 **39 条 Issue 更新，无新 Release、无 PR 更新**。讨论主要集中在 Agent 重复调用失控、模型推理参数兼容性，以及 Pi Roam 的跨平台与自定义端点体验，其中一则反馈称重复空操作调用约 4,270 次，值得优先关注。

**数据说明：**本日报基于已展示的 30 条 Issue，而非全部 39 条；其中 29 条标为 CLOSED，但**关闭不代表已修复或已发布**。数据源标注为 `badlogic/pi-mono`，具体 Issue 指向 `earendil-works/pi`，下文链接按后者生成。

## 社区热点 Issues

### 1. Agent 空操作循环：约 4,270 次调用直至限流
[#13897](https://github.com/earendil-works/pi/issues/13897) · CLOSED · 1 条评论

- **反馈内容：**用户报告，自定义 Provider 下的 GLM-5.3-Flash 在约 1 小时 45 分钟内反复执行 `bash {"command":"true"}`，最终遭遇 Provider 429。
- **为何重要：**暴露长时运行 Agent 在重复调用检测、预算控制和自动停止方面的风险，可能造成费用与限流资源浪费。
- **社区反应：**另有 [#13880](https://github.com/earendil-works/pi/issues/13880) 报告相同命令连续执行 50 多次，说明这一问题方向存在独立反馈；不能据此认定两者根因一致。

### 2. 超长单行文件可能导致 grep 卡死或崩溃
[#13857](https://github.com/earendil-works/pi/issues/13857) · CLOSED · 2 条评论

- **反馈内容：**`rg --json` 与 `node:readline` 的组合，在匹配超长单行文件时可能产生过大输出；报告指出 JSON 模式下 `--max-columns` 不起预期作用。
- **为何重要：**压缩后的 JavaScript、sourcemap 等是代码仓库常见内容，搜索工具的输出边界直接影响 Agent 稳定性。
- **社区反应：**在已展示样本中属于评论较多的技术问题，但摘要未提供修复结论。

### 3. 只有 thinking 的截断回复可能被重放并引发循环
[#13860](https://github.com/earendil-works/pi/issues/13860) · CLOSED · 2 条评论

- **反馈内容：**推理模型耗尽输出预算后，以 `stopReason: "length"` 结束但没有正文或工具调用；报告指出此类消息可能继续进入后续请求。
- **为何重要：**涉及推理模型异常轮次的历史消息处理，可能造成重复消耗预算、对话难以继续。
- **社区反应：**已有 2 条评论；关闭原因和是否修复未在数据中体现。

### 4. Anthropic Messages 路径下最高推理档位可能被静默降级
[#13898](https://github.com/earendil-works/pi/issues/13898) · CLOSED · 1 条评论

- **反馈内容：**自定义模型配置 `thinkingLevelMap` 后，界面可选择 `max` 或 `xhigh`，但实际执行路径可能将其限制为 `high`。
- **为何重要：**“可选择的配置”与“实际发出的请求”不一致，会影响模型效果评估和参数调试。
- **社区反应：**另有 [#13895](https://github.com/earendil-works/pi/issues/13895) 反馈 Vercel AI Gateway 的模型目录缺少映射，显示推理等级兼容性是当天的重复主题。

### 5. 自动上下文压缩疑似过早触发
[#13893](https://github.com/earendil-works/pi/issues/13893) · CLOSED · 1 条评论

- **反馈内容：**用户称上下文窗口为 98,304 tokens，却在约 50K tokens 时触发自动压缩。
- **为何重要：**压缩时机影响长任务的信息保留和连续性；也说明用户需要理解触发阈值与窗口显示之间的关系。
- **社区反应：**带有 `bug` 标签，已有 1 条评论；现有摘要不足以判断是缺陷还是预留预算等机制导致。

### 6. Compatible Endpoint 显示已登录，但模型列表为空
[#13879](https://github.com/earendil-works/pi/issues/13879) · CLOSED · 1 条评论

- **反馈内容：**用户报告新增兼容端点后显示“Signed in”，但可用模型数为 0，并质疑是否实际验证了远端连接。
- **为何重要：**直接影响第三方服务、本地推理和企业代理接入，也涉及连接状态提示的可信度。
- **社区反应：**[#13892](https://github.com/earendil-works/pi/issues/13892) 同时提出自动发现模型的需求，反映端点接入流程仍有体验缺口。

### 7. Windows 安装 Git 来源插件遇到 EPERM
[#13872](https://github.com/earendil-works/pi/issues/13872) · CLOSED · 2 条评论

- **反馈内容：**Pi Roam Windows 版在暂存 `git:` 来源插件时发生符号链接权限错误；标题提出使用 junction 的方向。
- **为何重要：**插件安装是扩展生态入口，文件系统差异若未妥善处理，会阻断 Windows 用户使用插件。
- **社区反应：**已有 2 条评论；不能从关闭状态推断 junction 方案已被采纳。

### 8. Safari 对话自动跟随在首个工具调用时中断
[#13888](https://github.com/earendil-works/pi/issues/13888) · CLOSED · 4 条评论

- **反馈内容：**用户未主动向上滚动，对话仍停止跟随新输出；长会话中还可能跳回数屏。
- **为何重要：**流式输出和工具调用是 Coding 场景的核心交互，滚动异常会干扰实时观察 Agent。
- **社区反应：**以 4 条评论成为已展示样本中讨论最多的 Issue；报告也对比了其他相近问题。

### 9. 受管 Mac 希望强制启用本地沙箱
[#13883](https://github.com/earendil-works/pi/issues/13883) · CLOSED · 1 条评论

- **需求内容：**企业管理的 macOS 设备使用“This device”时应强制沙箱；沙箱启动失败时，不允许使用本地工具。
- **为何重要：**体现企业部署对强制安全边界和失败时默认拒绝执行的需求，而不仅是可选隔离。
- **社区反应：**已有 1 条评论；数据未显示方案是否获采纳。

### 10. 为 `ExecutionEnv.exec` 增加 stdin 输入
[#13876](https://github.com/earendil-works/pi/issues/13876) · **OPEN** · 1 条评论

- **需求内容：**允许执行命令时传入标准输入；报告指出当前 stdin 始终为 `/dev/null`。
- **为何重要：**可支持通过 stdin 接收结构化数据或文本内容的命令，扩展插件和自动化流程的组合能力。
- **社区反应：**这是已展示 30 条中唯一仍处于 OPEN 状态的 Issue，值得后续跟踪。

## 重要 PR 进展

**本数据窗口内没有 PR 更新，无法列出 10 个重要 PR。**上述 Issue 中提到的本地修复意向或实现建议，均不应视为已经提交、合并或发布的变更。

## 功能需求趋势

| 方向 | 主要信号 | 代表 Issue |
|---|---|---|
| **Agent 运行治理** | 重复工具调用检测、异常轮次处理、后台任务生命周期与取消 | [#13880](https://github.com/earendil-works/pi/issues/13880)、[#13881](https://github.com/earendil-works/pi/issues/13881) |
| **模型与 Provider 兼容性** | 推理等级映射、模型自动发现、严格工具 Schema 能力差异 | [#13895](https://github.com/earendil-works/pi/issues/13895)、[#13892](https://github.com/earendil-works/pi/issues/13892)、[#13887](https://github.com/earendil-works/pi/issues/13887) |
| **插件 API 可组合性** | 输入框占位插槽、复合扩展名默认打开器、命令 stdin | [#13867](https://github.com/earendil-works/pi/issues/13867)、[#13877](https://github.com/earendil-works/pi/issues/13877)、[#13876](https://github.com/earendil-works/pi/issues/13876) |
| **企业与自托管部署** | 反向代理 URL 前缀、受管设备强制沙箱、SSH 多地址连接 | [#13859](https://github.com/earendil-works/pi/issues/13859)、[#13883](https://github.com/earendil-works/pi/issues/13883)、[#13886](https://github.com/earendil-works/pi/issues/13886) |
| **长会话性能与跨平台体验** | 图片按视口渲染、Safari 自动滚动、Windows 终端鼠标支持 | [#13900](https://github.com/earendil-works/pi/issues/13900)、[#13888](https://github.com/earendil-works/pi/issues/13888)、[#13891](https://github.com/earendil-works/pi/issues/13891) |

*以上为已展示样本的定性归纳，不代表全部 39 条 Issue 的完整分类或数量排名。*

## 开发者关注点

- **执行需要明确边界。**重复调用和大文件搜索问题表明，Agent 不仅要能执行，还需要资源上限、异常检测及可终止机制。[#13897](https://github.com/earendil-works/pi/issues/13897) · [#13857](https://github.com/earendil-works/pi/issues/13857)
- **配置与状态必须可验证。**推理档位静默降级、端点显示已登录却无模型，都会增加排障难度。[#13898](https://github.com/earendil-works/pi/issues/13898) · [#13879](https://github.com/earendil-works/pi/issues/13879)
- **CLI 参数边界仍需打磨。**缺失 `--model`、`--provider` 值，以及误解析 `--` 后的 `-h`，可能导致命令行为与用户预期不符。[#13870](https://github.com/earendil-works/pi/issues/13870) · [#13889](https://github.com/earendil-works/pi/issues/13889)
- **安全反馈需要核实，避免直接下结论。**有用户报告 Windows Defender 等引擎标记 `ui-test.ps1`；现有数据不足以判断是误报还是真实威胁，也未提供核查结果。[#13896](https://github.com/earendil-works/pi/issues/13896)

**后续观察重点：**重复调用防护是否形成明确机制、Provider 参数映射是否统一，以及已关闭问题能否在后续 PR 或 Release 中找到可验证的处理记录。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**2026-12-31｜[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 数据口径：基于所提供的过去 24 小时快照，包含 7 条 Release、37 条更新 Issue 中展示的 30 条，以及 50 条更新 PR 中展示的 20 条。部分发布说明被截断，PR 评论数缺失；以下不将“已关闭”等同于“已合并”或“已修复”。

## 1. 今日速览

Qwen Code 发布 **v0.35.0 / v0.35.1**，可确认的重点包括本地 Runtime 资源管理，以及 SDK stream-JSON 会话默认采用 Ask Permissions。[查看发布](https://github.com/QwenLM/qwen-code/releases)

研发主线集中在 **Hybrid Swarm 多智能体编排、Managed Agent 宿主控制能力与运行时治理**；与此同时，旧版 `qwen serve` 迁移、权限判断上下文和托管服务稳定性，仍是开发者需要优先关注的问题。[Swarm 规划](https://github.com/QwenLM/qwen-code/issues/23370) · [迁移跟踪](https://github.com/QwenLM/qwen-code/issues/23243) · [权限问题](https://github.com/QwenLM/qwen-code/issues/23393)

## 2. 版本发布

| 版本 | 可确认的更新与影响 |
|---|---|
| [v0.35.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.1) | TypeScript、Python SDK 在受支持的 CLI 上，默认将 stream-JSON 会话设为 **Ask Permissions**；显式模式和设置仍优先。嵌入式调用方应回归测试权限交互。其余亮点文本截断，无法完整确认。 |
| [v0.35.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.0) | Local service status 新增 **Runtime 资源管理**，支持搜索、排序，并按单个 Runtime、工作区或匹配页面范围释放空闲资源。 |
| [TypeScript SDK v0.1.65](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.65) | 发布说明首段标注捆绑 CLI 0.35.0，但后续又出现 0.34.0 等重复版本段落；集成前应核对实际安装包。 |
| [Desktop v0.35.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.35.0) | 桌面端同步发版；提供的变更摘要不完整，不据此推断完整功能清单。 |
| [Bun AOT Preview v0.35.0](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.35.0) | 可选预览包覆盖 Linux x64/arm64（glibc）及 macOS arm64，macOS 包已签名并公证。使用独立预览标签，不替代现有 npm 与经典 Node.js 分发。 |
| [v0.35.0 nightly](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.0-nightly.20261230.f36ce0fa) / [v0.34.0 nightly](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.0-nightly.20261230.e1193db4) | 可见变更分别涉及 ACP 消息类型化、只读诊断相关测试超时稳定性；完整内容未提供。 |

## 3. 社区热点 Issues：精选 10 项

> 以下评论数仅代表所给快照中的讨论量，不能直接视为支持票数；所列 Issue 的 👍 均为 0。

| Issue | 为什么值得关注 | 社区反应与状态 |
|---|---|---|
| [#23370：Hybrid Swarm Wave 3](https://github.com/QwenLM/qwen-code/issues/23370) | 计划连接 Dynamic Workflows、温上下文分叉和离线 Dream 记忆整合，推动 Swarm 从任务分发走向工作流与知识复用。 | **5 条评论，开放、评审中**；是可见样本中讨论较多的功能方向。 |
| [#23243：新版 `qwen serve` 迁移条件](https://github.com/QwenLM/qwen-code/issues/23243) | 旧会话无法加载、部分配置被静默丢弃，直接阻碍既有部署迁移；兼容性比新增接口更具上线影响。 | **4 条评论，开放**；聚焦实际迁移阻塞。 |
| [#23222：图像载荷替换阈值与压缩后恢复](https://github.com/QwenLM/qwen-code/issues/23222) | 需要平衡旧截图误导风险、上下文成本与压缩后的图像恢复能力，影响视觉编码任务可靠性。 | **5 条评论，开放、待讨论**；尚未形成最终方案。 |
| [#23279：工具超过 128 个时子代理报错](https://github.com/QwenLM/qwen-code/issues/23279) | 报告称大量 MCP 工具接入后，通用子代理返回 HTTP 400，而主会话与 Explore 子代理仍可工作，暴露工具规模扩展问题。 | **3 条评论，开放、P2**；报告中存在 128 工具边界的对照现象。 |
| [#23393：AUTO 权限分类器缺少历史拒绝信息](https://github.com/QwenLM/qwen-code/issues/23393) | 报告指出分类器无法获知先前拒绝事件，可能影响“拒绝后换工具重试”等规则的有效执行。 | **2 条评论，开放、P2**；涉及安全边界，值得优先核实。 |
| [#23365：HarnessWorkPoll 响应体大小限制](https://github.com/QwenLM/qwen-code/issues/23365) | 要求将响应体约束在 MEDIUMBLOB 的 `0xFFFFFF` 字节上限内，是 v0.35.0 相关改动的后续问题。 | **2 条评论，开放、P1**；托管部署应重点跟踪。 |
| [#23313：预览发布与生产凭据隔离](https://github.com/QwenLM/qwen-code/issues/23313) | 要求为 preview/nightly 配置独立 GitHub Environment、凭据及阿里云 RAM OIDC 角色，缩小发布链路风险范围。 | **2 条评论，开放、P1、待人工处理**；需要仓库及云端配置配合。 |
| [#23329：Bun AOT Stage 3](https://github.com/QwenLM/qwen-code/issues/23329) | 关注预览版真实环境验证、发布流水线整合、Windows 决策与默认独立安装器推广，决定 AOT 后续分发路径。 | **3 条评论，开放**；目前仍是推进计划，不能视为默认安装方式已切换。 |
| [#23240：Managed Agent 首轮延迟优化](https://github.com/QwenLM/qwen-code/issues/23240) | 提议首轮不执行 Worker RPC，并延迟到首次工具调用时绑定 Runtime，目标为模型执行前 TTFT ≤300ms。 | **2 条评论，开放、待讨论**；该指标是目标，不是已实现结果。 |
| [#23363：定时任务 webhook 主线 CI 失败](https://github.com/QwenLM/qwen-code/issues/23363) | 涉及逐次运行历史的原子落盘及 Runtime 关闭场景，反映后台调度链路的稳定性压力。 | **23 条评论，已关闭**；讨论量最高，但属于机器人 CI 报告，且原文注明结论具有临时性。 |

## 4. 重要 PR 进展：精选 10 项

**以下除特别注明外均处于开放状态，功能描述代表拟引入的变更，不代表已随正式版交付。**

| PR | 功能或修复内容 | 进展与意义 |
|---|---|---|
| [#23404：Swarm 离线 Dream 整合](https://github.com/QwenLM/qwen-code/pull/23404) | Swarm 停止后，以可选异步流程将经验证的发现提炼到 Git 团队记忆。 | **开放**；对应 Hybrid Swarm 的长期知识沉淀方向。 |
| [#23391：Swarm 温上下文分叉](https://github.com/QwenLM/qwen-code/pull/23391) | 引入 worker 启动时的上下文分叉、`fork_reset`、长任务轨迹刷新及可选 KV-cache 预热。 | **已关闭，合并状态未提供**；属于 Wave 3 的上下文复用工作线。 |
| [#23401：按 Session/Turn 禁用 Skills](https://github.com/QwenLM/qwen-code/pull/23401) | 宿主可在不修改共享 Agent 定义的情况下，为会话或单轮关闭指定 Skills。 | **开放**；响应动态能力控制需求，但不能据此认定已覆盖内联 Skills 等全部诉求。 |
| [#23385：无需模型目录的宿主模型选择](https://github.com/QwenLM/qwen-code/pull/23385) | 嵌入 Managed Agent 的 Java 应用可直接提供模型选择，并支持已有会话切换模型。 | **开放**；降低集成方维护模型目录的负担。 |
| [#23408：延迟加载旧版 HTTP 入口](https://github.com/QwenLM/qwen-code/pull/23408) | managed-only launcher 验证工作区时不再加载旧 HTTP 服务，混合模式则保留所需加载流程。 | **开放**；减少纯托管启动路径的非必要加载。 |
| [#23383：Workflow 预算与静态检查](https://github.com/QwenLM/qwen-code/pull/23383) | 为运行增加 agent 调度次数、并发、报告输出 token 等可选限制，并提供执行前错误检查与恢复说明。 | **开放**；提升工作流的成本可控性和失败恢复可理解性。 |
| [#23384：Web Shell 工作流编辑与运行比较](https://github.com/QwenLM/qwen-code/pull/23384) | 支持从只读模板创建项目副本、保存临时运行脚本，以及比较同一会话的两次运行。 | **开放，依赖 #23383**；改善工作流迭代体验。 |
| [#23403：ACP 过滤非 assistant 受众内容](https://github.com/QwenLM/qwen-code/pull/23403) | 在路径提取、扩展/MCP 提及收集等处理之前，排除 `annotations.audience` 不面向 assistant 的内容块。 | **开放**；直接对应 [#23190](https://github.com/QwenLM/qwen-code/issues/23190)，修正模型输入边界。 |
| [#23398：ACP 回放中的重复 ID 配对](https://github.com/QwenLM/qwen-code/pull/23398) | 使用记录 ID 与兼容工具名匹配待完成调用；相同名称及 ID 的调用保留分配顺序。 | **开放**；减少复杂回放中的调用—结果错配。 |
| [#23397：LOCAL Clone 一次性所有权声明](https://github.com/QwenLM/qwen-code/pull/23397) | 通过 SQL 所有权门控，在冷启动时校验前任、递增代次、未使用实例 ID 与启动清单。 | **开放**；强化 Clone 冷启动和交接过程的所有权约束。 |

## 5. 功能需求趋势

以下趋势来自所展示的 Issue 样本，属于定性归纳，并非全量统计排名。

- **多智能体从编排走向上下文与记忆复用。** Hybrid Swarm、协议契约加固、独立子代理上下文窗口共同表明，开发者不仅需要“更多 Agent”，也需要可控的协作状态与资源分配。[#23370](https://github.com/QwenLM/qwen-code/issues/23370) · [#23257](https://github.com/QwenLM/qwen-code/issues/23257) · [#23387](https://github.com/QwenLM/qwen-code/issues/23387)
- **宿主需要 Session/Turn 级精细控制。** 动态指令、Skill 开关、单轮 overlay 和直接模型选择，体现 Managed Agent 正向可嵌入基础设施演进。[#23209](https://github.com/QwenLM/qwen-code/issues/23209) · [#23221](https://github.com/QwenLM/qwen-code/issues/23221) · [#23236](https://github.com/QwenLM/qwen-code/issues/23236) · [#23212](https://github.com/QwenLM/qwen-code/issues/23212)
- **性能优化集中在首轮与上下文成本。** 关注点包括 Runtime 重复预热、远程确认开销、微压缩后 token 计数，以及图像载荷回收策略。[#23371](https://github.com/QwenLM/qwen-code/issues/23371) · [#23240](https://github.com/QwenLM/qwen-code/issues/23240) · [#23218](https://github.com/QwenLM/qwen-code/issues/23218) · [#23222](https://github.com/QwenLM/qwen-code/issues/23222)
- **部署兼容性与持久化成为生产化门槛。** 旧版 serve 迁移、定时任务持久存储及 AOT 分发，都围绕“能否稳定升级并长期运行”。[#23243](https://github.com/QwenLM/qwen-code/issues/23243) · [#23288](https://github.com/QwenLM/qwen-code/issues/23288) · [#23329](https://github.com/QwenLM/qwen-code/issues/23329)
- **安全与协议边界要求更严格。** 权限拒绝历史、发布凭据隔离、ACP 受众过滤和 MCP 登录隔离，覆盖运行时、供应链与集成层。[#23393](https://github.com/QwenLM/qwen-code/issues/23393) · [#23313](https://github.com/QwenLM/qwen-code/issues/23313) · [#23190](https://github.com/QwenLM/qwen-code/issues/23190) · [#23180](https://github.com/QwenLM/qwen-code/issues/23180)

## 6. 开发者关注点

1. **复杂部署中的状态一致性。** 跨副本重命名可能导致首轮找不到会话，多工作区共享扩展状态也出现隔离问题报告。生产回归应覆盖跨副本、跨工作区与并发启动，而不只验证单会话路径。[#23324](https://github.com/QwenLM/qwen-code/issues/23324) · [#23285](https://github.com/QwenLM/qwen-code/issues/23285)

2. **Agent 错误需要及时中止，避免连锁影响。** 重复失败的 shell 调用未被及时识别，以及删除任务后 ID 复用导致错误完成，反映循环检测和任务身份管理的重要性；两项 Issue 均已关闭，但快照不足以确认具体修复交付情况。[#23330](https://github.com/QwenLM/qwen-code/issues/23330) · [#23358](https://github.com/QwenLM/qwen-code/issues/23358)

3. **模型与工具能力边界不能依赖宽泛默认值。** 子代理工具数量限制、部分模型输出上限配置过高，都可能让原本可用的集成在规模增大或切换模型后失败。[#23279](https://github.com/QwenLM/qwen-code/issues/23279) · [#23345](https://github.com/QwenLM/qwen-code/issues/23345)

4. **显式操作应保持完整生命周期语义。** ACP 显式关闭会话未触发 `SessionEnd` hooks、子目录启动会话遗漏项目 Skills，都会破坏宿主对清理与初始化行为的预期。[#23191](https://github.com/QwenLM/qwen-code/issues/23191) · [#23284](https://github.com/QwenLM/qwen-code/issues/23284)

**升级建议：** SDK 集成方优先回归权限交互；托管部署优先跟踪 P1 响应体限制；旧版 `qwen serve` 用户应先核验迁移清单，避免把新版本可运行误认为旧会话与配置已兼容。[权限默认变更](https://github.com/QwenLM/qwen-code/pull/23178) · [托管响应体限制](https://github.com/QwenLM/qwen-code/issues/23365) · [迁移清单](https://github.com/QwenLM/qwen-code/issues/23243)

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-31**

> **数据口径**：基于提供的 24 条 Issues、13 条 PR，未进行在线核验。数据源标注为 `Hmbown/DeepSeek-TUI`，但条目均指向 `codewhale-hq/Codewhale`，以下按条目所示仓库生成链接。部分记录更新时间为 12 月 30 日，因缺少具体时间与时区，本文将其视为本次采集窗口内容，不全部计为今日新增。

## 一、今日速览

本次窗口内无新版本发布，核心进展是 **0.10.7 Engine 与 One Sea 终端重设计进入集成评审**，并征集简体中文文档及界面文案审校，尚未发布（[PR #8072](https://github.com/codewhale-hq/Codewhale/pull/8072)）。Issues 集中暴露了静默截断、分页缺失、草稿保存失败却提示成功等可靠性问题；PR 则同步推进快照性能、会话交互和后台任务状态修复（[Issue #8061](https://github.com/codewhale-hq/Codewhale/issues/8061)、[PR #8047](https://github.com/codewhale-hq/Codewhale/pull/8047)、[PR #8038](https://github.com/codewhale-hq/Codewhale/pull/8038)）。

## 二、社区热点 Issues

**热度说明**：以下按影响与代表性筛选，而非互动量排序。所列 Issues 均为 **OPEN、0 评论、0 👍**，目前没有可据以判断广泛社区共识的互动信号；多数问题来自源码审查，不能等同于已在运行环境复现。

| Issue | 核心内容与重要性 |
|---|---|
| [#8048：One Sea 终端重设计](https://github.com/codewhale-hq/Codewhale/issues/8048) | **P1 跟踪项**，面向 v0.10.7，覆盖终端布局、工作过程展示、上下文深度与滚动回看等体验。它是本窗口最完整的产品体验改造方向，但仍处于开放状态。 |
| [#8057：ChatGPT 账户切换快捷键失效](https://github.com/codewhale-hq/Codewhale/issues/8057) | **P1 缺陷**：供应商菜单提示按 `R` 切换账户，实际却向搜索框输入字符。提示与行为不一致，直接影响账户切换的可发现性。 |
| [#8061：草稿保存失败仍清空输入并提示成功](https://github.com/codewhale-hq/Codewhale/issues/8061) | 当目标位置不可写时，暂存操作可能失败，但界面仍清空编辑内容或取消排队编辑并报告成功。**存在用户输入丢失风险，应优先验证。** |
| [#8062：内容搜索静默跳过超过 10 MiB 的文件](https://github.com/codewhale-hq/Codewhale/issues/8062) | 即使明确指定文件，也可能因大小限制被跳过且不报告原因。空结果容易被误解为“内容不存在”，影响代理检索结论的可信度。 |
| [#8065：目录与文件搜索缺少续页能力](https://github.com/codewhale-hq/Codewhale/issues/8065) | `list_dir` 超过 500 项、`file_search` 超过 200 项时虽提示截断，却无法继续读取相同结果集。大型仓库的完整遍历能力受限。 |
| [#8068：Fleet 审查 JSON 静默省略关键列表](https://github.com/codewhale-hq/Codewhale/issues/8068) | 变更文件、可写路径、工具列表分别截取前 100、16、32 项，却缺少完整性信息。审查者可能在材料不完整的情况下作出判断。 |
| [#8070：生成的 Fleet 配置指令被截断而无提醒](https://github.com/codewhale-hq/Codewhale/issues/8070) | 生成草案仅保留前 4,000 字符，末尾要求可能在用户确认前已被丢弃。问题限于生成草案，但影响配置意图的完整保留。 |
| [#8071：终端超时参数被隐式调整](https://github.com/codewhale-hq/Codewhale/issues/8071) | Unix 持久 PTY 等待请求中，601 秒被压至 600 秒、0 秒变为 1 秒；等待到期不代表命令停止。需要明确展示实际生效值与执行语义。 |
| [#8060：图片搜索遇到 403 后的恢复能力](https://github.com/codewhale-hq/Codewhale/issues/8060) | 来自交互终端会话的观察：DuckDuckGo Images 请求出现 HTTP 403。诉求包括失败恢复及支持具备图片搜索能力的其他提供商。 |
| [#8037：MCP Registry 首次同步受分页上限阻断](https://github.com/codewhale-hq/Codewhale/issues/8037) | 报告认为注册表规模已超过同步上限；作者明确说明**仅经源码阅读、未运行确认**。已有对应修复提案 [PR #8039](https://github.com/codewhale-hq/Codewhale/pull/8039)，但尚未合并。 |

## 三、重要 PR 进展

**状态说明**：以下 10 条 PR 均为 **OPEN**，应视为待审实现，而非已上线能力。输入中的 PR 评论数字段为 `undefined`，无法据此判断评审活跃度。

| PR | 功能或修复内容 |
|---|---|
| [#8072：集成 0.10.7 Engine 与 One Sea](https://github.com/codewhale-hq/Codewhale/pull/8072) | 本窗口最重要的集成入口；同时请求审校 `docs/zh_hans/` 与 `zh-Hans.json`，涉及供应商登录、账户变更、模型偏好等新增文案。 |
| [#8047：将快照 GC 移至回合结束](https://github.com/codewhale-hq/Codewhale/pull/8047) | 避免快照数量超限时，工具调用同步等待 `git reflog expire` 和 `git gc`。PR 描述原路径在繁忙 Mac 上耗时约 3–7.5 秒，目标是移出关键交互路径。 |
| [#8045：减少代理列表刷新时的记录复制](https://github.com/codewhale-hq/Codewhale/pull/8045) | 改用检查点元数据投影，减少完整消息复制，并避免同一工作区下重复查询 Git 分支，降低多代理刷新成本。 |
| [#8044：降低会话选择器等待延迟](https://github.com/codewhale-hq/Codewhale/pull/8044) | 针对后台读取完成后仍需等待终端下一次 tick 的延迟；现有等待窗口正常模式约 48 ms、减少动画模式约 120 ms。 |
| [#8046：支持一次具名 Fleet 审查回复](https://github.com/codewhale-hq/Codewhale/pull/8046) | 通过 `reply_expires_at`、`in_reply_to` 等机制，让指定审查者在同一任务内回传证据；回复采用入队方式处理。 |
| [#8043：报告跨作用域的未完成运行阻塞](https://github.com/codewhale-hq/Codewhale/pull/8043) | 自动化任务被新执行作用域接管后，识别来自其他作用域的未完成运行，避免任务无提示地持续受阻。 |
| [#8040：完整显示 Fleet Board 长行](https://github.com/codewhale-hq/Codewhale/pull/8040) | 将原先每行 160 字符的静默截断改为保留全文并自动换行，同时继续清理控制字符。 |
| [#8039：调整 MCP Registry 过滤与分页限制](https://github.com/codewhale-hq/Codewhale/pull/8039) | 对应 #8037，将过滤前移到逐页处理，并提高分页上限，针对注册表增长导致的同步问题提出修复。 |
| [#8038：协调后台任务状态与线程完成状态](https://github.com/codewhale-hq/Codewhale/pull/8038) | 修复线程已成功完成并持久化最终报告，但后台任务因事件滞后或墙钟超时仍被判失败的竞态问题。 |
| [#8036：正确解析 Fleet 文件中的带引号键名](https://github.com/codewhale-hq/Codewhale/pull/8036) | 优先尝试现有 TOML 解码器，避免合法的 `"implement"` 键名因残留引号而无法匹配工作流角色。 |

## 四、功能需求趋势

1. **从“有限返回”走向“可完整遍历”**  
   分页与续读需求同时出现在触发器、会话列表、目录和文件搜索中。关注点不是单纯提高上限，而是让调用方能可靠取得剩余结果。  
   相关：[触发器 #8067](https://github.com/codewhale-hq/Codewhale/issues/8067)、[会话 #8066](https://github.com/codewhale-hq/Codewhale/issues/8066)、[文件工具 #8065](https://github.com/codewhale-hq/Codewhale/issues/8065)。

2. **让限制、截断与跳过行为可见**  
   搜索文件大小限制、Fleet 审查列表裁剪、生成指令截断与终端超时调整，反复指向同一需求：**结果需要说明是否完整、哪些内容未处理、实际采用了什么参数。**  
   相关：[#8062](https://github.com/codewhale-hq/Codewhale/issues/8062)、[#8068](https://github.com/codewhale-hq/Codewhale/issues/8068)、[#8070](https://github.com/codewhale-hq/Codewhale/issues/8070)、[#8071](https://github.com/codewhale-hq/Codewhale/issues/8071)。

3. **TUI 重设计强调降噪与上下文可见性**  
   One Sea 不只涉及视觉更新，还包括每轮一个可展开工作行、上下文深度展示、压缩提示，以及长会话首条消息可达性。  
   相关：[#8049](https://github.com/codewhale-hq/Codewhale/issues/8049)、[#8053](https://github.com/codewhale-hq/Codewhale/issues/8053)、[#8054](https://github.com/codewhale-hq/Codewhale/issues/8054)、[#8055](https://github.com/codewhale-hq/Codewhale/issues/8055)。

4. **搜索提供商配置与切换需要更低门槛**  
   需求包括在 TUI 中发现可用提供商、不编辑 TOML 或重启会话即可切换，以及原生 Exa 支持和图片搜索故障恢复。  
   相关：[#8059](https://github.com/codewhale-hq/Codewhale/issues/8059)、[#8060](https://github.com/codewhale-hq/Codewhale/issues/8060)。

5. **数据保留与工具边界需要更符合使用意图**  
   用户希望草稿淘汰前得到提醒、大文件可按指定行范围读取、交付路径去重后再计算数量限制，而非被粗粒度规则阻断。  
   相关：[#8063](https://github.com/codewhale-hq/Codewhale/issues/8063)、[#8064](https://github.com/codewhale-hq/Codewhale/issues/8064)、[#8069](https://github.com/codewhale-hq/Codewhale/issues/8069)。

## 五、开发者关注点

- **优先保护用户输入**：草稿保存必须确认成功后再清空编辑器；保留上限触发淘汰时，应明确告知用户，而非静默删除。相关：[#8061](https://github.com/codewhale-hq/Codewhale/issues/8061)、[#8063](https://github.com/codewhale-hq/Codewhale/issues/8063)。
- **避免“看起来成功”的不完整结果**：空搜索结果、缺项审查材料与被裁剪配置，都可能把内部限制转化为代理判断错误。相关：[#8062](https://github.com/codewhale-hq/Codewhale/issues/8062)、[#8068](https://github.com/codewhale-hq/Codewhale/issues/8068)、[#8070](https://github.com/codewhale-hq/Codewhale/issues/8070)。
- **性能优化聚焦交互关键路径**：快照 GC、列表刷新时的消息复制、后台读取结果唤醒，都是本轮明确的优化对象；实际收益仍需评审与验证。相关：[PR #8047](https://github.com/codewhale-hq/Codewhale/pull/8047)、[PR #8045](https://github.com/codewhale-hq/Codewhale/pull/8045)、[PR #8044](https://github.com/codewhale-hq/Codewhale/pull/8044)。
- **下一步重点看集成质量，而非仅看功能数量**：建议持续跟踪 0.10.7 集成评审、简体中文审校，以及 Windows、macOS、Linux 真实终端验证结果。相关：[PR #8072](https://github.com/codewhale-hq/Codewhale/pull/8072)、[Issue #8056](https://github.com/codewhale-hq/Codewhale/issues/8056)。

**总体判断：本窗口呈现出“终端体验重构与可靠性补强并行”的开发方向；由于互动量有限，更准确的描述是开发议题集中，而非社区热度已被验证。**

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*