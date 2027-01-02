# AI CLI 工具社区动态日报 2027-01-02

> 生成时间: 2027-01-02 02:22 UTC | 覆盖工具: 9 个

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
**2027-01-02｜基于所提供的社区动态快照**

> **口径说明**：以下数据未经独立核验；Issue、PR 数为快照中的更新条目数，并非当日新增数。部分仓库仅展示部分详情，统计窗口也存在差异，因此不宜据此直接比较缺陷率、研发效率或产品质量。用户报告不等于已确认故障，PR 开放或关闭也不等于修复已发布。

## 1. 生态全景

本期跨工具最一致的信号，是关注点从“代理能做什么”转向“能否长期、可控、可恢复地完成任务”。长会话压缩、约束保持、失败重试和状态持久化，正在成为与模型能力同样重要的工程议题。终端工具的产品边界继续向桌面、移动端、远程服务和多工作区扩展，相应带来权限继承、认证并发和跨端一致性问题。发布侧则呈现分化：Copilot CLI、Qwen Code 有明确的体验或可靠性更新，OpenCode 推进 Rust 客户端预览，Gemini CLI 本期 nightly 尚不能确认存在新增代码变更。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues | 更新 PR | Release 情况 | 数据解读 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示30 | 0 | 无新版本 | 反馈集中于数据保全、成本与上下文可靠性 |
| **OpenAI Codex** | 50，展示30 | 0 | 无新版本 | 安全检查、长任务与桌面工作流反馈较集中 |
| **Gemini CLI** | 1 | 8 | 1 个 nightly | 8 个 PR 均开放；版本标签沿用相同提交短哈希 |
| **GitHub Copilot CLI** | 1 | 1* | 3 个版本 | 仅 `v1.0.130-24` 提供了具体更新内容 |
| **Kimi Code CLI** | 0 | 0 | 无新版本 | 所给过去24小时数据无活动 |
| **OpenCode** | 50，展示30 | 50，展示20 | 1 个 Rust 客户端预览版 | 用户反馈与实现侧更新均较密集 |
| **Pi** | 25 | 2 | 无新版本 | 条目均为 CLOSED，不能据此判断修复或合并情况 |
| **Qwen Code** | 48，展示30 | 50，展示20 | 4 条：正式版、2个 nightly、SDK | 工作区、恢复机制与跨层功能提案推进密集 |
| **DeepSeek TUI** | 3 | 39，展示20 | 无新版本 | PR 更新较多，重点是性能、终端集成与插件兼容 |

\* Copilot CLI 的 PR 更新时间为1月1日，不完全符合本期24小时口径。Pi 条目链接指向 `earendil-works/pi`，DeepSeek TUI 条目链接指向 `codewhale-hq/Codewhale`，仓库对应关系需核实。

**核心观察**：OpenCode、Qwen Code 是本期可见 Issue 与 PR 更新最密集的项目；Claude Code、Codex 则表现为反馈侧活跃。后两者本期没有更新 PR，**不能推断其内部开发停滞**。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具与具体诉求 | 横向判断 |
|---|---|---|
| **长会话与状态恢复** | Claude：模型切换后压缩异常；Codex：质量标准与约束丢失；OpenCode：撤销、摘要缓存；Pi：压缩死锁、长会话卡顿；Qwen：压缩恢复、标题历史 | 会话已不只是聊天记录，而是需要可靠维护的任务状态 |
| **执行可控性与停止条件** | Claude：重复重试消耗额度；Codex：Goal 停滞、委派后未推进；Gemini：后台读取响应取消；Pi：流式中断；Qwen：停滞检测和循环调用 | “如何停止、恢复与交接”成为自主执行的必要配套 |
| **权限与隔离边界** | Claude：按设备、目录限制远程控制；Codex：父子线程权限、沙箱构建；Gemini：路径校验与安全状态隔离；OpenCode：设备撤销、子进程环境隔离；Qwen：AUTO 分类上下文、worktree；DeepSeek TUI：微虚拟机沙箱提案 | 安全策略需要与代理层级、工作区和设备生命周期一致 |
| **认证与 MCP 接入** | Gemini：OAuth 令牌绑定服务器；Copilot：动态回环回调兼容；OpenCode：多进程刷新令牌竞争；Codex：登录成功后仍401 | 接入可靠性取决于完整认证生命周期，而非仅完成浏览器授权 |
| **跨端状态与可观测性** | Claude、Codex：跨端会话可见性；Qwen：等待状态、后台结果反馈；DeepSeek TUI：终端状态与会话恢复；Pi：移动端会话身份与项目状态 | 用户需要明确知道“任务在哪里、正在做什么、是否仍可恢复” |
| **模型与机器接口兼容性** | Gemini：指定模型与实际调用不一致；Copilot：模型切换生效边界；OpenCode：价格、推理字段适配；Pi：参数透传；Qwen：工具调用格式、JSON与SSE完整性 | 兼容性竞争正从接口连通深入到字段、语义与流式协议 |

## 4. 差异化定位分析

以下为本期动态呈现的产品侧重，**不是官方定位或完整能力清单**。

| 工具 | 功能侧重与技术路线信号 | 更相关的用户场景 |
|---|---|---|
| **Claude Code** | CLI、桌面与 Remote Control 联动，强调项目 Agent 和持续任务体验 | 重度编码、多端协作、长任务开发；需重点验证成本和状态保全 |
| **OpenAI Codex** | Goal、子线程、外部通知与桌面工作流，侧重任务编排和持续执行 | 长周期开发、委派审查、外部事件驱动集成 |
| **Gemini CLI** | 本批贡献偏底层安全策略、MCP凭据隔离与异常处理 | 依赖CLI、MCP和可解释安全边界的开发者 |
| **GitHub Copilot CLI** | 发布改进偏模型切换、历史记录与PowerShell兼容 | 关注日常终端效率、Windows工作流和第三方工具接入的用户 |
| **Kimi Code CLI** | 本期无活动，无法形成新增定位判断 | 需结合更长时间窗口与实际能力评估 |
| **OpenCode** | 多模型兼容、设备连接、桌面端与Rust终端客户端并行演进 | 多模型、多终端及愿意试用预览客户端的开发者 |
| **Pi** | Roam多会话、插件扩展与非交互式宿主控制 | 扩展作者、多代理工作区和外部编排器开发者 |
| **Qwen Code** | Managed／Daemon／Worker／Web Shell分层，强化工作区与worktree隔离 | 多工作区、托管执行、后台自动化与SDK集成 |
| **DeepSeek TUI** | 快照性能、原生终端协议、插件宿主及可插拔沙箱 | 注重终端体验、插件兼容和执行环境定制的用户 |

## 5. 社区热度与成熟度

### 活跃度：应区分反馈、实现和发布

- **可见工程更新最密集：OpenCode、Qwen Code。** 两者均有50条更新PR，且涉及客户端、服务端、状态管理或工作区等多个层面，呈现并行迭代特征。
- **PR侧更新较集中：DeepSeek TUI。** 39条更新PR对应性能、兼容性及依赖维护，但Issue仅3条，不能将PR数量等同于用户规模。
- **反馈侧最活跃的一组：Claude Code、Codex。** 均有50条更新Issue，主要反映既有复杂工作流的可靠性诉求。
- **发布频次突出：Copilot CLI、Qwen Code。** 但版本数量不能替代变更质量判断；Copilot两条版本说明缺乏细节，Qwen SDK元数据也存在歧义。

### 成熟度：不能由一天的数据排名

本期多数Issue点赞为0、评论仅少量，尚不足以建立广泛社区共识。Pi条目全部关闭，也不能解读为问题已解决；Kimi一天无活动同样不能解读为生态衰退。

更值得注意的是**成熟度压力出现的位置**：Claude、Codex的反馈偏向连续使用与执行边界；OpenCode、Qwen则在扩展架构的同时处理并发和兼容问题；Pi、DeepSeek TUI更多暴露真实长会话规模、资源管理和插件演进中的边界。它们反映的是不同工程挑战，而非简单的成熟度高低。

## 6. 值得关注的趋势信号

### ① 长运行代理正在成为有状态系统工程

压缩、撤销、约束保持、Worker恢复和认证竞争反复出现，说明失败常发生在多步骤之间，而不只是单次模型请求中。

**开发者参考**：评测应加入长会话、中断恢复、多进程并行和升级迁移场景；不能只看首次任务完成率。

### ② 自主执行的价值越来越依赖成本与控制边界

重复重试、Goal停滞、取消不及时和停滞检测缺口，共同指向“任务可以自主，但执行不能失控”。

**开发者参考**：配置预算、最大重试次数、超时、人工确认点和可恢复检查点，并将其纳入验收标准。

### ③ CLI输出正在成为需要稳定维护的机器接口

Qwen的非JSON文本混入、断流拼接和退出码为0但输出截断，是最直接的信号；Pi的非交互式控制提案也体现出类似需求。

**开发者参考**：自动化接入应验证输出完整性、事件边界、取消语义和错误传播，而不仅检查退出码。

### ④ 安全与可用性需要共同验证

Codex有疑似安全误报反馈，Gemini在补强安全策略正确性，Claude、OpenCode和Qwen则涉及权限粒度或上下文一致性。两者并不矛盾：严格的边界同样需要准确、可解释、可恢复。

**开发者参考**：同时测试正常授权任务能否顺利完成，以及越权操作能否被阻止；不应将关闭防护作为默认排障方式。

### ⑤ 多工作区、多设备扩张正在增加状态一致性成本

本地目录、远程Worker、移动端、子代理和设备配对共同构成更复杂的执行环境。界面“显示成功”不再足以证明认证、同步或任务执行真正完成。

**开发者参考**：选型时重点核对工作区身份、权限来源、任务归属、撤销能力和审计记录。

---

**决策结论**：本期不支持单一工具“全面领先”的判断。对技术决策者而言，比发布频次或Issue数量更有价值的比较维度是：**状态能否保全、执行能否停止、权限能否解释、故障能否恢复、结果能否可靠接入自动化**。建议围绕自身工作流开展小规模回归验证，并以明确版本和已发布修复为依据，而非仅凭PR或Issue状态决定生产采用。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2027-01-02｜基于所提供的 20 条 PR、15 条 Issue**

> **数据说明：**所有 PR 的评论数均为 `undefined`、👍 均为 0，无法验证其热度排序或讨论活跃度。以下以 **Issue 互动、同类问题集中度、PR 最近更新时间**作为关注度参考，不构成严格的评论数排行榜。展示的 PR 全部为 **OPEN**，未提供 merged 或 draft 标记；讨论主题依据摘要归纳，未核验完整评论区。

## 1. 热门 Skills 排行：8 个重点关注方向

| 关注序位 | Skill / 代表 PR | 功能与社区关注点 | 当前状态 |
|---|---|---|---|
| **1** | **skill-creator**：[评测修复 #1298](https://github.com/anthropics/skills/pull/1298)、[打包修复 #1681](https://github.com/anthropics/skills/pull/1681) | 用于创建、评估和打包 Skill。焦点是**触发率是否可信**：并行评测串扰、Windows 兼容、运行错误被误判为未触发，以及直接执行打包脚本失败。对应多个 Issue，是样本中问题反馈最集中的 Skill。 | **OPEN**；分别更新于 09-16、11-19 |
| **2** | **webapp-testing**：[进程清理 #2045](https://github.com/anthropics/skills/pull/2045)、[命令执行安全 #1980](https://github.com/anthropics/skills/pull/1980)、[元素识别 #1976](https://github.com/anthropics/skills/pull/1976) | 支持 Web 应用测试。关注点从“能否运行测试”延伸到**服务器不残留、命令执行更安全、页面元素识别准确**。样本中有 3 个相关修复 PR。 | **OPEN**；最近更新于 12-29 |
| **3** | **mcp-builder**：[MCP 2.x 兼容 #1742](https://github.com/anthropics/skills/pull/1742)、[评测完整性 #2211](https://github.com/anthropics/skills/pull/2211) | 用于构建和评估 MCP 服务。重点是新版客户端导入、自定义 HTTP headers，以及**不完整评测不能被当作正常结果评分**。 | **OPEN**；最近更新于 12-30 |
| **4** | **xlsx**：[外部链接检测 #2019](https://github.com/anthropics/skills/pull/2019) | 支持电子表格处理与重算。PR 修复工作表级命名范围、别名造成的外部链接风险漏检；社区另有 Windows 重算崩溃反馈，体现对**复杂工作簿正确性和跨平台运行**的需求。 | **OPEN**；更新于 12-26 |
| **5** | **docx**：[修订处理校验 #1792](https://github.com/anthropics/skills/pull/1792)、[孤立评论检测 #1734](https://github.com/anthropics/skills/pull/1734) | 支持 Word 文档处理。重点是 **LibreOffice 超时不能误报成功**、输出是否真正清除了修订标记，以及评论结构完整性；后者未提供摘要，具体实现尚不明确。 | **OPEN**；最近更新于 11-01 |
| **6** | **pdf**：[表单字段保留 #2212](https://github.com/anthropics/skills/pull/2212) | 支持 PDF 表单信息提取。修复嵌套在 `/Kids` 中的文本、选择字段被漏掉的问题，提升**真实业务表单的覆盖率**。 | **OPEN**；更新于 12-30 |
| **7** | **pyxel**：[新增复古游戏开发 Skill #525](https://github.com/anthropics/skills/pull/525) | 覆盖 Python 复古游戏构建、调试和试玩，以及像素图、精灵、地图、音效与输入时序。是样本中较完整的**垂直开发领域新增 Skill**。 | **OPEN**；更新于 12-13 |
| **8** | **notion-spec-to-implementation**：[新增 Skill #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆解为可执行任务、验收标准与进度跟踪，体现**规格到实现的工作流自动化**方向。同一 PR 还包含简历审计 Skill，不能将其关注度全部归于 Notion。 | **OPEN**；更新于 10-15 |

## 2. 社区需求趋势

### ① 可信分发与组织协作：比增加 Skill 数量更迫切
- **来源可信、权限边界清晰。**社区 Skill 使用 `anthropic/` 命名空间引发官方身份混淆，是所示 Issues 中评论最多的一项：**48 评论、3 👍**。这首先是分发治理问题，而非单纯新增 Skill 的需求。  
  [Issue #492](https://github.com/anthropics/skills/issues/492)
- **组织级共享库。**用户希望摆脱下载 `.skill`、聊天软件转发、逐人上传的流程，期待组织内直接共享：**17 评论、8 👍**。  
  [Issue #228](https://github.com/anthropics/skills/issues/228)

### ② 创建与评测自动化：先证明 Skill 能被正确触发
- `run_eval.py` 的零触发、并行 UUID 串扰、Windows 失败和基准统计问题多次出现，说明社区需要的不只是“生成一个 Skill”，而是**可复现的触发测试与质量回归流程**。  
  [Issue #556：13 评论、7 👍](https://github.com/anthropics/skills/issues/556) · [#1352：6 评论、3 👍](https://github.com/anthropics/skills/issues/1352) · [#1383：5 评论](https://github.com/anthropics/skills/issues/1383)

### ③ 长任务记忆与上下文效率
- `compact-memory` 提议用紧凑符号表达 Agent 状态；重复安装和一次性注入大量文档的反馈，则指向**减少上下文浪费、延长持续工作能力**。  
  [Issue #1329：10 评论](https://github.com/anthropics/skills/issues/1329) · [#189：6 评论、9 👍](https://github.com/anthropics/skills/issues/189) · [#1487：5 评论](https://github.com/anthropics/skills/issues/1487)

### ④ 审查与交付验证：从“生成结果”走向“验证结果”
- 三阶段质量门提案覆盖任务前校准、对抗性审查和交付验证；Agent Governance 提案涉及策略执行、威胁检测与审计。它们反映出**面向 Agent 全流程的质量保障需求**，不宜直接等同于传统代码审查。后者已关闭，但数据不足以判断是否被采纳。  
  [Issue #1385：8 评论、1 👍](https://github.com/anthropics/skills/issues/1385) · [#412：CLOSED，6 评论](https://github.com/anthropics/skills/issues/412)

### ⑤ 企业文档与跨平台可靠性
- Windows 下表格重算崩溃等反馈，与上述 PDF、DOCX、XLSX 修复共同表明，社区重视的是**现有办公流程能否稳定完成**，而不仅是新增文档生成能力。  
  [Issue #1120：5 评论、1 👍](https://github.com/anthropics/skills/issues/1120)

**趋势判断：**样本对“质量评测、组织共享、上下文管理”的需求证据，比对“新增测试生成 Skill”的证据更强。账号邮箱修改虽然获得 **22 👍**，但属于平台账户管理诉求，不计入 Skill 方向排名。[Issue #1143](https://github.com/anthropics/skills/issues/1143)

## 3. 高潜力待合并 Skills

**无法确认哪些 PR“评论活跃”或“近期必将合并”。**以下仅按近期更新、修复范围清晰和需求关联度，列为优先跟踪对象；更新时间不代表维护者已批准。

| 待合并 PR | 值得关注的原因 | 最近更新 |
|---|---|---|
| [**web-artifacts-builder #2214**](https://github.com/anthropics/skills/pull/2214) | 将 `react-resizable-panels` 限定在兼容的主版本，直接处理依赖升级导致的导出不匹配，修复目标明确。 | **12-31** |
| [**mcp-builder #2211**](https://github.com/anthropics/skills/pull/2211) | 避免对不完整评测评分，与社区对评测可信度的集中诉求一致；但仅覆盖关联问题的一部分。 | **12-30** |
| [**pdf #2212**](https://github.com/anthropics/skills/pull/2212) | 修复特定表单结构下的字段遗漏，影响明确、范围聚焦。 | **12-30** |
| [**webapp-testing #2045**](https://github.com/anthropics/skills/pull/2045) | 解决重复测试或中断后开发服务器残留，适合持续测试和 Agent 多轮执行场景。 | **12-27** |
| [**pyxel #525**](https://github.com/anthropics/skills/pull/525) | 在新增 Skill 中，覆盖构建、调试、试玩的流程较完整，且年底仍有更新；但从 3 月起持续开放，不能据此推断即将合并。 | **12-13** |

## 4. Skills 生态洞察

**当前社区最集中的诉求不是“更多 Skills”，而是让 Skills 可被信任地分发、准确地触发与评测，并在真实工作流中稳定交付。**  
代表信号：[分发信任 #492](https://github.com/anthropics/skills/issues/492) · [触发评测 #556](https://github.com/anthropics/skills/issues/556) · [运行可靠性 #2045](https://github.com/anthropics/skills/pull/2045)

---

# Claude Code 社区动态日报
**2027-01-02 · 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

## 1. 今日速览

过去 24 小时无新 Release，也无更新的 PR；值得优先关注的用户报告包括：**桌面端更新后草稿丢失、Agent 重试消耗额度，以及模型切换后的上下文压缩异常**。Remote Control 的权限粒度、跨端会话一致性和交互可靠性也是本期样本中的集中反馈方向。

> **统计口径**：数据共记录 50 条更新的 Issues，但仅提供其中 30 条详情，以下分析基于这 30 条。它们目前均为 OPEN，单条评论数仅 0–1、👍 均为 0，因此下文按潜在影响筛选，而非按社区共识排名；问题描述均为用户报告，不能视为官方确认。

## 2. 社区热点 Issues

### 1）桌面端升级后未发送草稿丢失
**[#122202](https://github.com/anthropics/claude-code/issues/122202)** · `macOS` `regression` `data-loss`

- **反馈内容**：用户称桌面应用从 `20.10192.1` 升级至 `20.12914.0` 后，Code 标签页全部未发送草稿消失，旧 Chat 草稿也受到影响。
- **为什么重要**：涉及用户内容持久化与升级迁移，潜在损失难以恢复，应优先验证。
- **社区反应**：0 评论、0 👍；带有回归和数据丢失标签，但暂无更多用户佐证。

### 2）Agent 持续重试，消耗套餐额度
**[#122198](https://github.com/anthropics/claude-code/issues/122198)** · `cost` `agents`

- **反馈内容**：用户称一个线程围绕同一失败修改，从 review check 27 持续重试至 53，期间未请求确认，并大量消耗使用额度。
- **为什么重要**：暴露长任务的失败退出、重试上限和预算控制需求，影响无人值守运行的可控性。
- **社区反应**：1 评论、0 👍；是所给样本中评论数并列最高的条目之一，但讨论仍很有限。

### 3）用户质疑 Ultracode 提示导致非预期成本
**[#122200](https://github.com/anthropics/claude-code/issues/122200)** · `cost` `model` `desktop`

- **反馈内容**：用户认为会话中的提示弱化了 token 成本约束，导致 Agent 执行未明确要求的测试并消耗额度。
- **为什么重要**：与上一条共同指向“自主执行程度与用户预算如何协调”，也涉及任务范围和成本透明度。
- **社区反应**：0 评论、0 👍；目前属于单方报告，无法据此确认提示与消耗之间的因果关系。

### 4）切换模型后自动压缩停止，手动压缩疑似使用旧摘要
**[#122177](https://github.com/anthropics/claude-code/issues/122177)** · `macOS` `core`

- **反馈内容**：在 Claude Code `2.1.358` 中，用户报告存在待处理预计算摘要时执行 `/model`，随后自动压缩不再触发；之后 `/compact` 使用了前一天的摘要。
- **为什么重要**：若复现，会影响长会话的上下文连续性与摘要新鲜度，是 CLI 重度用户的重要可靠性问题。
- **社区反应**：0 评论、0 👍；报告包含环境与时间线，便于进一步定位。

### 5）付费权益异常导致 Claude Code 无法使用
**[#122201](https://github.com/anthropics/claude-code/issues/122201)** · `Windows` `auth`

- **反馈内容**：用户称已付费 Pro 账户被识别为 Free，Claude Code 因而受阻，同时人工客服升级渠道不畅。
- **为什么重要**：权益识别问题会直接阻断使用，影响范围跨越身份认证、计费与支持流程。
- **社区反应**：0 评论、0 👍；尚无证据表明属于普遍性故障。

### 6）WSL 2 远程会话在连接设备上显示“No folder”
**[#122157](https://github.com/anthropics/claude-code/issues/122157)** · `Windows` `WSL` `desktop`

- **反馈内容**：Windows 11 上运行于 WSL 2 Debian 13 的会话，在 Remote Control 连接设备中无法正确显示项目文件夹。
- **为什么重要**：影响远程工作时对项目身份和目录上下文的判断，值得使用 Windows＋WSL 的开发者关注。
- **社区反应**：1 评论、0 👍；暂无广泛复现信号。

### 7）Remote Control 被要求提供更细粒度的授权
**[#122171](https://github.com/anthropics/claude-code/issues/122171)** · `Windows` `security` `permissions` · 功能请求

- **反馈内容**：用户希望将远程控制限制到指定设备或单一项目目录，而不是采用其描述的“一开全开”方式。
- **为什么重要**：这是明确的最小权限需求，关系到远程访问边界和开发环境隔离。
- **社区反应**：0 评论、0 👍；属于权限设计诉求，不能据此认定存在已确认漏洞。

### 8）插件严格校验与基于 commit SHA 的版本管理冲突
**[#122160](https://github.com/anthropics/claude-code/issues/122160)** · `Linux` `plugins` `has repro`

- **反馈内容**：用户报告，省略 `version`、希望以 commit SHA 管理版本的插件无法通过 `claude plugin validate --strict`。
- **为什么重要**：可能影响插件仓库的版本策略与 CI 校验流程，需要厘清规范和校验行为是否一致。
- **社区反应**：1 评论、0 👍；带有可复现标签，适合插件维护者跟踪。

### 9）新建 Code 会话时，项目级 Agent 未出现在 `@` 菜单
**[#122167](https://github.com/anthropics/claude-code/issues/122167)** · `agents` `desktop`

- **反馈内容**：用户在 Worktree 模式下启动项目会话，能看到用户目录中的 Agent，却看不到项目级 Agent。
- **为什么重要**：影响项目级 Agent 配置的发现与使用，对依赖仓库内共享配置的工作流尤其关键。
- **社区反应**：0 评论、0 👍；目前尚不能判断是否仅限会话初始化阶段。

### 10）本地开发服务器反复触发浏览器审批
**[#122164](https://github.com/anthropics/claude-code/issues/122164)** · `macOS` `iOS` `permissions` `desktop`

- **反馈内容**：用户在 iPad 远程控制 Mac 会话时，访问自己的开发服务器仍不断遇到页面和脚本审批，并指出批准按钮与听写按钮位置接近。
- **为什么重要**：同时涉及审批连续性、开发效率与移动端误操作风险，体现远程自动化中安全与易用性的平衡难题。
- **社区反应**：0 评论、0 👍；仍需进一步复现与验证。

## 3. 重要 PR 进展

**过去 24 小时内更新的 PR 为 0，暂无可列出的重要 PR。** 本期无法提供 10 个 PR，也不能将上述 Issue 视为已经进入修复或合并阶段。

跟踪入口：[Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 4. 功能需求趋势

以下是已展示样本中的主题归纳，不代表全部 50 条 Issues 的完整排序。

| 方向 | 社区诉求与信号 | 相关 Issues |
|---|---|---|
| **Agent 成本与执行控制** | 限制重复尝试、控制非必要任务，让自主执行与预算保持一致 | [#122198](https://github.com/anthropics/claude-code/issues/122198)、[#122200](https://github.com/anthropics/claude-code/issues/122200) |
| **跨端与云端会话一致性** | 手机启动的云会话应更易在桌面发现；希望默认使用云环境 | [#122189](https://github.com/anthropics/claude-code/issues/122189)、[#122190](https://github.com/anthropics/claude-code/issues/122190) |
| **更细粒度、可解释的权限管理** | 限定远程设备和目录，说明如何撤回沙箱网站授权，以及权限规则保存失败的含义 | [#122171](https://github.com/anthropics/claude-code/issues/122171)、[#122175](https://github.com/anthropics/claude-code/issues/122175)、[#122174](https://github.com/anthropics/claude-code/issues/122174) |
| **项目组织与协作** | 项目内划分前后端等子上下文，并改善团队共享入口 | [#122191](https://github.com/anthropics/claude-code/issues/122191)、[#122159](https://github.com/anthropics/claude-code/issues/122159) |
| **语音与远程交互可靠性** | 提供悬浮静音按钮，避免听写内容误提交为问题答案 | [#122173](https://github.com/anthropics/claude-code/issues/122173)、[#122165](https://github.com/anthropics/claude-code/issues/122165) |

## 5. 开发者关注点

- **先保住工作状态，再追求自动化深度。** 草稿丢失与旧摘要问题都可能破坏任务连续性；升级和长会话场景值得重点回归测试。参考：[#122202](https://github.com/anthropics/claude-code/issues/122202)、[#122177](https://github.com/anthropics/claude-code/issues/122177)。
- **需要可预测的停止条件与成本边界。** 持续重试和额外测试的反馈表明，开发者不仅关心任务能否完成，也关心何时停止、何时请求确认。参考：[#122198](https://github.com/anthropics/claude-code/issues/122198)、[#122200](https://github.com/anthropics/claude-code/issues/122200)。
- **远程会话的显示状态与实际状态需要一致。** “No folder”和空闲会话仍被判断为工作中，会降低开发者对状态提示的信任。参考：[#122157](https://github.com/anthropics/claude-code/issues/122157)、[#122199](https://github.com/anthropics/claude-code/issues/122199)。
- **配置必须既能生效，也能被看见和理解。** 项目 Agent 缺失、权限保存警告不清晰、回退后权限模式不明确，都增加了排障成本。参考：[#122167](https://github.com/anthropics/claude-code/issues/122167)、[#122174](https://github.com/anthropics/claude-code/issues/122174)、[#122172](https://github.com/anthropics/claude-code/issues/122172)。

**今日判断：本期更值得关注的是可靠性与可控性，而非功能上新。** 建议优先跟踪数据保全、额度消耗和上下文状态三类高影响报告，等待复现结果与维护者后续回应。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2027-01-02｜仓库：[openai/codex](https://github.com/openai/codex)**

## 1. 今日速览

过去 24 小时，提供的数据中无新 Release，也无更新的 PR；社区讨论主要集中在**疑似安全检查误报、长任务可靠性，以及桌面端权限与会话一致性**。安全拦截反馈覆盖日常业务开发、只读代码审查和持续运行的 Goal，但目前仅能确认用户报告，不能据此认定为已确认的产品缺陷。

> **统计口径：**数据源显示共有 50 条更新的 Issue，本文仅依据展示的 30 条分析；评论数与点赞数均以提供的快照为准，不推断未提供的维护者回应或修复进度。

## 2. 社区热点 Issues

### 1. macOS 日常业务开发遭遇疑似安全误报
**[#72145](https://github.com/openai/codex/issues/72145)｜OPEN｜1 条评论，0 👍**

- **反馈内容：**用户称，内部 ERP 开发中的防御性文档扫描、普通业务定价表单任务被提示存在网络安全风险，同时无法确认反馈是否上传成功。
- **为何重要：**影响常规业务开发的可用性，也暴露出错误反馈链路缺少明确确认的问题。
- **社区反应：**讨论量较小，但与多条安全检查相关报告形成同类信号。

### 2. 授权只读 PR 审查反复被安全检查阻断
**[#72133](https://github.com/openai/codex/issues/72133)｜OPEN｜1 条评论，0 👍**

- **反馈内容：**用户报告，通过 SSH 使用远程 Linux 环境进行授权的只读 PR 审查时，反复遭遇疑似网络安全误报。
- **为何重要：**代码审查是开发工具的核心工作流；若只读任务也频繁中断，会直接降低审查效率和自动化可信度。
- **社区反应：**已有少量讨论；报告尚缺 CLI 精确版本等环境信息，仍需补充复现条件。

### 3. 长时间运行的 Goal 被安全检查反复卡住
**[#72107](https://github.com/openai/codex/issues/72107)｜OPEN｜1 条评论，0 👍**

- **反馈内容：**用户称，一个已运行约 1 天 23 小时的产品开发 Goal 多次遭遇安全提示，最终显示为停滞。
- **为何重要：**长任务不仅需要正确执行，还需要可恢复、可交接的中断机制，否则前期投入难以转化为交付结果。
- **社区反应：**讨论有限；与 [#72096](https://github.com/openai/codex/issues/72096) 的固件维护 Goal 停滞报告相呼应。

### 4. Windows 后续请求未持续遵守已确认的约束
**[#72106](https://github.com/openai/codex/issues/72106)｜OPEN｜3 条评论，0 👍**

- **反馈内容：**用户报告，图像编辑工具限制、仅使用韩语回复及 `AGENTS.md` 预检查要求，在后续请求中未被持续遵守。
- **为何重要：**这是代理执行的约束保持问题，直接关系到工具使用边界、仓库规范和多轮协作的可预测性。
- **社区反应：**以 3 条评论成为所展示样本中评论最多的 Issue，但讨论规模仍小。

### 5. 长对话中既有质量标准逐渐丢失
**[#72135](https://github.com/openai/codex/issues/72135)｜OPEN｜1 条评论，0 👍**

- **反馈内容：**用户需要反复重申项目质量标准，并指出系统将活动检查当作视觉验收。
- **为何重要：**“执行了操作”不等于“满足验收标准”；持续开发需要稳定保留项目约定，并明确区分运行检查与结果验收。
- **社区反应：**目前属于项目级个案，报告者也未确认是否具有普遍性。

### 6. 委派任务通知被读取后，代理仅总结便结束
**[#72131](https://github.com/openai/codex/issues/72131)｜OPEN｜2 条评论，0 👍**

- **反馈内容：**Windows 外部邮箱集成中，同一工作的五次通知均被成功读取，但代理每次总结后便结束，未检查可用的人类授权。
- **为何重要：**反映出消息接收、授权检查与任务推进之间可能存在衔接问题，值得构建外部事件驱动代理的开发者关注。
- **社区反应：**评论数在样本中位居前列，但尚不能从摘要判断根因或维护者结论。

### 7. 本地子线程意外要求审批
**[#72132](https://github.com/openai/codex/issues/72132)｜CLOSED｜1 条评论，0 👍**

- **反馈内容：**父任务使用 `never` 与 `danger-full-access` 配置，新建本地子线程却出现不同的审批配置并请求批准。
- **为何重要：**多代理系统需要清晰、可解释的权限继承规则，避免父子线程行为与用户预期不一致。
- **社区反应：****已关闭**，但提供的数据未说明关闭原因，不能等同于已修复。

### 8. macOS Platform 连接登录成功后仍循环要求重连
**[#72127](https://github.com/openai/codex/issues/72127)｜OPEN｜1 条评论，0 👍**

- **反馈内容：**选择已有 Platform 连接并完成登录后，界面显示认证成功，但密钥选择器继续要求重连；日志出现 HTTP 401。
- **为何重要：**认证界面与后端状态不一致，会阻断 API 连接工作流，也增加排障难度。
- **社区反应：**已有少量讨论，日志线索有助于后续定位。

### 9. Windows 本地项目未出现在 iOS 与浏览器端
**[#72113](https://github.com/openai/codex/issues/72113)｜OPEN｜1 条评论，0 👍**

- **反馈内容：**用户称，Windows 桌面端关联本地文件夹创建的项目及聊天未同步到 iOS 或浏览器；其 Ubuntu 使用经历存在差异。
- **为何重要：**本地资源权限与云端会话可见性的边界需要明确，否则容易造成跨设备协作预期落差。
- **社区反应：**目前仅有少量讨论，尚未明确是同步故障、平台差异还是产品设计边界。

### 10. macOS 受限任务中的 SwiftUI 宏辅助程序被阻止
**[#72148](https://github.com/openai/codex/issues/72148)｜OPEN｜0 条评论，0 👍**

- **反馈内容：**用户报告，在受限的 Codex macOS 任务中，为 iOS 模拟器执行未签名编译时，SwiftUI `State` 宏辅助程序被阻止。
- **为何重要：**现代编译工具链依赖辅助进程；沙箱策略与工具链兼容性会直接影响代理能否完成构建验证。
- **社区反应：**暂无评论，但报告提供了较具体的 Xcode、Swift 与 SDK 环境信息，值得跟踪复现。

## 3. 重要 PR 进展

**提供的数据中，过去 24 小时更新的 PR 为 0 条，因此没有可列出的重要 PR。**不据此推断维护者没有开展开发工作，也无法确认上述问题是否已有对应修复。

跟踪入口：[Pull Requests](https://github.com/openai/codex/pulls)

## 4. 功能需求趋势

以下方向综合了明确的功能请求与缺陷报告，**不代表官方路线图**。

| 方向 | 社区需求信号 | 代表 Issue |
|---|---|---|
| 安全检查的准确性与可解释性 | 减少常规开发任务被意外阻断，提供清晰的反馈与恢复路径 | [#72145](https://github.com/openai/codex/issues/72145)、[#72133](https://github.com/openai/codex/issues/72133) |
| 长任务状态与项目约束持久化 | 持续保留质量标准、工具限制及任务上下文，提高中断后的可恢复性 | [#72135](https://github.com/openai/codex/issues/72135)、[#72107](https://github.com/openai/codex/issues/72107) |
| 多代理权限与状态透明度 | 明确父子线程权限关系，准确展示代理所在目录和执行状态 | [#72132](https://github.com/openai/codex/issues/72132)、[#72143](https://github.com/openai/codex/issues/72143) |
| 跨端会话与草稿可靠性 | 改善聊天同步，可靠保存未发送文本及附件 | [#72113](https://github.com/openai/codex/issues/72113)、[#72104](https://github.com/openai/codex/issues/72104) |
| 身份认证与访问状态一致性 | 避免登录成功却不可用，以及不同客户端访问条件不一致 | [#72127](https://github.com/openai/codex/issues/72127)、[#72144](https://github.com/openai/codex/issues/72144) |
| 本地开发环境兼容性 | 提升沙箱构建、浏览器发现及桌面交互的可靠性 | [#72148](https://github.com/openai/codex/issues/72148)、[#72117](https://github.com/openai/codex/issues/72117) |

## 5. 开发者关注点

- **任务能否持续推进，而不只是成功启动。**Goal 停滞、长时间空闲后的自动审查超时，说明恢复能力值得重点关注。参考：[#72107](https://github.com/openai/codex/issues/72107)、[#72120](https://github.com/openai/codex/issues/72120)。
- **界面状态是否可信。**登录成功却继续重连、浏览器显示已启用却无法发现，都会增加排障成本。参考：[#72127](https://github.com/openai/codex/issues/72127)、[#72117](https://github.com/openai/codex/issues/72117)。
- **自动化是否稳定遵守项目约定。**对长期使用者而言，持续遵守指令、保持验收标准，与单次生成能力同样重要。参考：[#72106](https://github.com/openai/codex/issues/72106)、[#72135](https://github.com/openai/codex/issues/72135)。
- **桌面端基础交互是否可靠。**草稿附件丢失、代码选择夹带额外字符等问题，虽不涉及模型能力，却直接影响日常开发体验。参考：[#72104](https://github.com/openai/codex/issues/72104)、[#72126](https://github.com/openai/codex/issues/72126)。

**今日判断：**这批反馈的核心不是新增能力诉求，而是让现有代理工作流更稳定、状态更透明、执行边界更可预测。当前单条 Issue 的互动量普遍较低，应优先关注跨报告重复出现的问题，而非将个案直接视为普遍故障。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2027-01-02

> 数据来源： [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)，按所提供的过去 24 小时数据整理。本次仅有 **1 条 Issue、8 条 PR**，因此全部列出，不补足至 10 条；所有 PR 均为 **OPEN**，不代表已合并或随版本发布。

## 1. 今日速览

今日发布 `v0.76.0-nightly.20270102.g4b0312ccb`，但新旧 nightly 标签使用相同提交短哈希，现有信息不足以确认新增代码变更。社区贡献主要集中在**安全策略正确性、MCP OAuth 凭据绑定和异常处理可靠性**；用户侧则出现了显式指定模型与实际调用模型不一致的反馈。

## 2. 版本发布

### [v0.76.0-nightly.20270102.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20270102.g4b0312ccb)

- **发布情况**：新增每日 nightly 版本，对应自动版本更新 [PR #31238](https://github.com/google-gemini/gemini-cli/pull/31238)。
- **变更判断**：前后版本均包含提交短哈希 `g4b0312ccb`，不能仅凭版本日期认定有新增功能或修复。
- **升级参考**：所列修复 PR 尚未合并，不应视为此 nightly 已包含的更新。

[完整版本对比](https://github.com/google-gemini/gemini-cli/compare/v0.76.0-nightly.20270101.g4b0312ccb...v0.76.0-nightly.20270102.g4b0312ccb)

## 3. 社区热点 Issues

*数据中仅有 1 条 Issue，尚不足以形成热度排名。*

### [#31226：显式指定模型后，实际调用仍不一致](https://github.com/google-gemini/gemini-cli/issues/31226)

- **反馈内容**：用户称执行 `gemini -m gemini-3.1-flash-lite` 后，实际仍调用 `gemini-3.5-flash-lite`。
- **为什么重要**：模型选择的可预测性关系到结果复现、能力预期与成本控制；若参数未按预期生效，也会增加自动化工作流的排障难度。
- **社区反应**：当前 **2 条评论、0 个点赞**，状态为 `OPEN / status/need-triage`。现有摘要未提供维护者结论，尚无法确认原因或影响范围。

## 4. 重要 PR 进展

以下按潜在影响排序，均处于待合并状态。数据未提供有效评论数，无法判断评审活跃程度。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#31232：完善 AllowedPathChecker 路径校验](https://github.com/google-gemini/gemini-cli/pull/31232) | 拟修复数组路径参数及 camelCase／大写参数键的校验问题，并保持 `DENY > ASK_USER` 的优先级。 | 关系到工具访问文件路径时的安全策略一致性。 |
| [#31225：将 MCP OAuth 令牌绑定至签发服务器 URL](https://github.com/google-gemini/gemini-cli/pull/31225) | 拟为已存储令牌增加服务器 URL 绑定，关联 Issue #30391。 | 强化不同 MCP 服务之间的凭据隔离。作者称此前两次提交因缺少 `help wanted` 标签被机器人自动关闭，本次为重新提交。 |
| [#31233：修复安全检查中的逐提示隔离问题](https://github.com/google-gemini/gemini-cli/pull/31233) | 涉及 `ConsecaSafetyChecker` 错误缓存、`functionResponse` 轮次复用及并发策略切换。 | 减少临时错误、轮次状态复用和并发操作对安全判断的干扰。 |
| [#31237：新增 CodeQL 分析工作流](https://github.com/google-gemini/gemini-cli/pull/31237) | 配置 C#、JavaScript/TypeScript、Python 分析，以及定时运行和安全事件权限。标记为 `priority/p1`。 | 补充自动化静态安全检查能力。 |
| [#31231：避免终端配置读取失败时覆盖快捷键](https://github.com/google-gemini/gemini-cli/pull/31231) | 当读取 `keybindings.json` 遇到 `EBUSY`、`EIO`、`EACCES` 等非“文件不存在”错误时，阻止 `/terminal-setup` 覆盖现有配置。 | 保护用户已有配置，改善异常情况下的数据安全性。 |
| [#31235：修复 safeJsonStringify 的共享引用处理](https://github.com/google-gemini/gemini-cli/pull/31235) | 将全局已访问对象跟踪改为当前祖先路径跟踪，避免把非循环共享引用误判为循环引用。关联 Issue #31207。 | 提高复杂对象序列化的正确性。 |
| [#31229：让后台输出读取响应取消信号](https://github.com/google-gemini/gemini-cli/pull/31229) | 让 `read_background_output` 在延迟等待前或等待期间收到取消信号时，以 `AbortError` 结束。标记为 `priority/p2`、`help wanted`。 | 避免取消后仍完整等待并读取日志，改善代理任务响应性。 |
| [#31238：自动更新 nightly 版本号](https://github.com/google-gemini/gemini-cli/pull/31238) | 将版本更新为 `0.76.0-nightly.20270102.g4b0312ccb`。 | 属于发布流程维护，摘要未显示独立功能变更。 |

## 5. 功能需求趋势

**Issue 样本只有 1 条，无法据此判断社区整体需求排名。** 当前直接可见的需求，以及 PR 侧的补充信号如下：

- **模型选择可控、实际调用可验证**：用户希望显式模型参数得到准确执行，当前唯一 Issue 集中于此。[Issue #31226](https://github.com/google-gemini/gemini-cli/issues/31226)
- **安全边界与策略一致性**：路径检查、逐提示安全状态隔离及 MCP 凭据绑定，是本批 PR 中最集中的投入方向；这是贡献侧信号，不等同于用户需求热度。[PR #31232](https://github.com/google-gemini/gemini-cli/pull/31232) · [PR #31233](https://github.com/google-gemini/gemini-cli/pull/31233) · [PR #31225](https://github.com/google-gemini/gemini-cli/pull/31225)
- **交互与异常处理可靠性**：取消信号、配置读取失败、共享引用序列化等边界行为受到关注，体现出对现有工作流稳定性的持续打磨。[PR #31229](https://github.com/google-gemini/gemini-cli/pull/31229) · [PR #31231](https://github.com/google-gemini/gemini-cli/pull/31231) · [PR #31235](https://github.com/google-gemini/gemini-cli/pull/31235)

## 6. 开发者关注点

- **配置意图与实际行为应一致**：模型参数是否生效，是当前用户反馈中最明确的痛点；仍需后续分诊确认原因。[Issue #31226](https://github.com/google-gemini/gemini-cli/issues/31226)
- **安全检查需覆盖复杂输入和状态边界**：数组参数、参数键命名、临时失败及并发切换均出现在本批修复中。[PR #31232](https://github.com/google-gemini/gemini-cli/pull/31232) · [PR #31233](https://github.com/google-gemini/gemini-cli/pull/31233)
- **失败与取消不应产生额外副作用**：读配置失败不应覆盖文件，取消后台任务后不应继续完整等待。[PR #31231](https://github.com/google-gemini/gemini-cli/pull/31231) · [PR #31229](https://github.com/google-gemini/gemini-cli/pull/31229)
- **贡献流程存在重复提交成本**：MCP OAuth 修复作者报告此前 PR 因标签要求被自动关闭，值得关注贡献准入规则的清晰度。[PR #31225](https://github.com/google-gemini/gemini-cli/pull/31225)

**后续重点**：跟进模型选择问题的分诊结论，以及安全相关 PR 的评审、合并和实际发布状态。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2027-01-02**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 数据范围：仅基于所提供的 GitHub 数据。当前包含 3 个版本、1 条 Issue 和 1 条 PR，因此不补足为 10 条。另，PR #5896 的创建及更新时间均为 2027-01-01，与“过去 24 小时内更新”的分组口径存在差异，以下作为近期进展列出。

## 1. 今日速览

Copilot CLI 连续发布 3 个版本，其中 v1.0.130-24 明确改进了运行中模型切换的生效时机，并修复会话压缩后工具调用记录的展示问题。社区新增一条 Atlassian MCP OAuth 认证故障反馈：浏览器授权成功，但 CLI 因动态回环重定向 URI 未注册而认证失败。另有一项容器 Debian 基础镜像更新 PR 待合并。  
链接：[版本发布](https://github.com/github/copilot-cli/releases) · [Issue #5898](https://github.com/github/copilot-cli/issues/5898) · [PR #5896](https://github.com/github/copilot-cli/pull/5896)

## 2. 版本发布

| 版本 | 更新摘要 | 开发者影响 |
|---|---|---|
| [v1.0.130-26](https://github.com/github/copilot-cli/releases/tag/v1.0.130-26) | 说明仅为“Fixes and changes”，未提供具体条目 | 无法据此判断具体修复范围 |
| [v1.0.130-25](https://github.com/github/copilot-cli/releases/tag/v1.0.130-25) | 说明仅为“Fixes and changes”，未提供具体条目 | 无法据此判断具体修复范围 |
| [v1.0.130-24](https://github.com/github/copilot-cli/releases/tag/v1.0.130-24) | 改进模型切换；修复历史记录展示及 Plan 模式下的 PowerShell 写入问题 | 重点涉及交互响应、会话可追溯性与 Windows 工作流 |

**v1.0.130-24 更新重点：**
- **模型切换更及时**：运行中的多数模型切换，会在下一次模型请求时生效，无需等待整个当前轮次结束。
- **保留工具调用记录**：会话压缩后，已完成的工具调用仍会显示在历史记录中。
- **PowerShell 兼容性修复**：修复 Plan 模式下通过普通 PowerShell 写入多个值到会话的相关问题。

来源：[v1.0.130-24 发布说明](https://github.com/github/copilot-cli/releases/tag/v1.0.130-24)

## 3. 社区热点 Issues

### [#5898：MCP OAuth 拒绝动态分配的回环重定向 URI](https://github.com/github/copilot-cli/issues/5898)

- **状态**：OPEN，标记为 `triage`；2027-01-02 创建并更新。
- **问题表现**：连接 Atlassian MCP 服务时，浏览器显示授权成功，但 CLI 报错 `MCPOAuthError - invalid_client`，提示 `http://127.0.0.1:61844/...` 重定向地址未在客户端注册。
- **为什么重要**：认证失败会直接阻断相关 MCP 工具接入。该报告提示动态本地回调地址与 OAuth 客户端注册规则之间可能存在兼容性问题，但责任归属和根因尚未确认。
- **社区反应**：目前 **0 条评论、0 个 👍**；所提供数据中没有维护者回复或修复方案，暂不能判断影响范围。

*本次仅提供 1 条 Issue，不足以形成热点排名。*

## 4. 重要 PR 进展

### [#5896：更新容器 Debian 基础镜像引用](https://github.com/github/copilot-cli/pull/5896)

- **状态**：OPEN；由 `dependabot[bot]` 提交，标签为 `dependencies`、`docker`。
- **变更内容**：将 `/container` 中 Debian 镜像的固定引用从 `8aa5a7b` 更新为 `faa19aa`；摘要所示镜像标签仍为 `trixie-slim`。
- **重要性**：属于容器基础依赖维护，不是面向用户的新功能。所提供摘要未说明是否包含特定安全修复，不能据此认定为安全更新。
- **进展与反馈**：尚未合并；👍 为 0，评论数未提供有效值。记录中的更新时间为 **2027-01-01**。

*本次仅提供 1 条 PR，不足以筛选 10 条。*

## 5. 功能需求趋势

**样本仅有 1 条 Issue，以下是待观察的需求信号，不代表已形成广泛社区共识。**

- **MCP 认证兼容性**：第三方 MCP 服务接入不仅依赖工具协议兼容，也依赖 OAuth 注册规则与 CLI 回调方式匹配。动态端口的本地回调支持值得继续跟踪。  
  来源：[Issue #5898](https://github.com/github/copilot-cli/issues/5898)
- **端到端授权体验与错误可诊断性**：浏览器授权成功不等于 CLI 登录完成；报告体现了跨浏览器与终端认证流程中，明确错误归因的价值。  
  来源：[Issue #5898](https://github.com/github/copilot-cli/issues/5898)

当前数据不足以判断 IDE 集成、性能优化或新增模型支持等方向的需求热度。

## 6. 开发者关注点

| 关注点 | 当前信号与建议关注事项 |
|---|---|
| **第三方服务接入受阻** | Atlassian MCP OAuth 失败是本次唯一明确的用户故障反馈，后续应关注维护者复现结果、影响范围及修复归属。[#5898](https://github.com/github/copilot-cli/issues/5898) |
| **长会话的可追溯性** | 会话压缩后保留已完成的工具调用记录，有助于回顾执行过程和排查问题；这是发布侧信号，尚无数据证明属于高频反馈。[v1.0.130-24](https://github.com/github/copilot-cli/releases/tag/v1.0.130-24) |
| **运行中切换模型的可预期性** | 多数切换在下一次模型请求时生效，缩短了等待边界，但并非对已经发出的请求即时生效。[v1.0.130-24](https://github.com/github/copilot-cli/releases/tag/v1.0.130-24) |
| **PowerShell 工作流稳定性** | Windows/PowerShell 用户可关注 Plan 模式相关修复，并在自身会话写入场景中验证。[v1.0.130-24](https://github.com/github/copilot-cli/releases/tag/v1.0.130-24) |

**今日结论**：发布侧重点是交互与会话体验修整；社区侧最值得追踪的是 **MCP OAuth 动态回调地址兼容性**。目前互动样本有限，不宜将单条报告解读为普遍故障。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2027-01-02

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)。本期基于提供的过去 24 小时更新快照：50 条 Issues 中展示的 30 条、50 条 PR 中展示的 20 条，以及 1 条 Release。PR 的 `CLOSED` 状态不等于已合并，本文不将其视为修复已发布。

## 1. 今日速览

OpenCode 发布 Rust 终端客户端 **opencode-native 0.1.0-preview.12**，延续现有 TUI 的使用体验并复用同一服务端，目前仍处于预览阶段。社区关注点集中在 **多进程认证、设备配对与撤销、长会话状态管理，以及桌面端稳定性**；设备配对、`/undo` 和重复思考文本等问题已有对应开放 PR，但尚不能据此认定已修复上线。

## 2. 版本发布

### [cli-rs-v0.1.0-preview.12](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.12)

- **产品定位**：`opencode-native` 是使用 Rust 编写的新终端客户端，外观与操作方式接近现有 `opencode` TUI。
- **架构兼容**：使用相同服务端，下载包内包含服务端。
- **验证范围**：公告明确提到已在 Linux x64 上运行，并在 Linux、Windows CI 中运行完整测试套件。
- **使用提醒**：这是预览版本；所给发布说明在平台支持部分被截断，无法确认完整兼容性清单，也未提供该版本的详细变更列表。

## 3. 社区热点 Issues

以下结合影响范围、严重程度、讨论量及是否出现修复进展选取。所列 Issue 的 👍 均为 0，评论数只代表当前快照中的讨论量。

| Issue | 核心问题与重要性 | 社区反应与进展 |
|---|---|---|
| [#77972 多进程 OAuth 刷新竞争](https://github.com/anomalyco/opencode/issues/77972) | 多个进程共享认证文件时，可能争用单次使用的轮换刷新令牌，导致所有实例认证失效。直接影响多终端并行开发。 | **OPEN，5 条评论**；标记为 `status/repro-simulated`，是展示样本中讨论较多的开放问题。 |
| [#78105 设备配对竞争与撤销缺口](https://github.com/anomalyco/opencode/issues/78105) | 报告服务端设备注册、邀请消费与撤销流程存在竞态，涉及设备授权生命周期的一致性。 | **OPEN，1 条评论**；带有 `severity:high`，已有对应 PR #78106。 |
| [#78083 Windows OpenTunnel 大响应停滞](https://github.com/anomalyco/opencode/issues/78083) | Windows 主机通过内置隧道提供服务时，约超过 16 KB 的未压缩响应可能只返回响应头，正文停滞，影响远程访问可靠性。 | **OPEN，3 条评论**；仍处于分诊，并带有 `pending close` 标签，尚无明确解决结论。 |
| [#78096 长会话 `/undo` 误报无内容可撤销](https://github.com/anomalyco/opencode/issues/78096) | TUI 初始仅加载最近 20 条消息，若上一轮提示词不在其中，首次 `/undo` 会失败。暴露出分页加载与会话操作之间的边界问题。 | **OPEN，2 条评论**；标记为 `status/repro-simulated`，已有 PR #78101。 |
| [#77992 Windows 桌面窗口持续重绘](https://github.com/anomalyco/opencode/issues/77992) | 报告窗口可见时持续占用 GPU、最小化后降至零，可能影响功耗与日常桌面体验。 | **OPEN，2 条评论**；标题中的“P0”为报告者表述，数据中未见相应严重性标签或复现结论。 |
| [#77969 Linux Wayland 下 GPU 重置与崩溃](https://github.com/anomalyco/opencode/issues/77969) | AMD GPU 环境出现页故障、GPU 重置及 Vulkan device lost，涉及桌面端的进程稳定性。 | **OPEN，2 条评论**；提供了 Ubuntu、Wayland 和 RX 6600M 等环境信息，仍需进一步确认适用范围。 |
| [#78055 `cli.json` 环境变量不展开](https://github.com/anomalyco/opencode/issues/78055) | `{env:VAR}` 在 V2 CLI 配置中被按字面处理，影响跨机器复用插件路径，也增加 V1→V2 迁移成本。 | **OPEN，2 条评论**；标记为 `reproduced`。 |
| [#77974 OpenRouter 模型发现丢弃数值价格字段](https://github.com/anomalyco/opencode/issues/77974) | 价格字段仅接受字符串，导致返回数值价格的兼容网关模型被丢弃，影响模型接入完整性。 | **OPEN，2 条评论**；标记为 `reproduced`。 |
| [#78082 思考文本重复显示](https://github.com/anomalyco/opencode/issues/78082) | 部分模型的思考内容重复展示，降低阅读体验，也反映兼容接口不同推理字段的归一化问题。 | **OPEN，2 条评论**；标记为 `reproduced`，已有 PR #78087。 |
| [#78075 撤销压缩后丢失后台摘要](https://github.com/anomalyco/opencode/issues/78075) | 已预计算的摘要被提前移除，撤销压缩后需要重新同步生成，增加长会话等待时间。 | **OPEN，2 条评论**；标记为 `status/repro-simulated`，已有 PR #78076。 |

## 4. 重要 PR 进展

以下 10 个 PR 在提供的快照中均为 **OPEN**，代表正在推进的改动，而非已发布能力。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#78106 修复设备配对与撤销缺口](https://github.com/anomalyco/opencode/pull/78106) | 针对 #78105，引入 P2P 注册预留、认领校验与回滚等机制，处理并发兑换及取消、过期等状态。 | 改善多设备授权流程的一致性。 |
| [#78101 `/undo` 按需加载历史消息](https://github.com/anomalyco/opencode/pull/78101) | 当撤销操作需要更早消息时继续加载历史，避免只搜索最近 20 条消息。 | 恢复长轮次会话中的撤销可用性。 |
| [#78102 将推理内容计入有效输出](https://github.com/anomalyco/opencode/pull/78102) | 避免仅返回推理内容的步骤被误判为空响应，继而触发两次续写并最终报错。 | 减少模型响应误判与无效重试。 |
| [#78087 去除重复推理文本](https://github.com/anomalyco/opencode/pull/78087) | 对同时返回 `reasoning_content` 与 `reasoning_details` 的兼容模型，跳过重复标量文本。 | 对应 #78082，改善思考区展示。 |
| [#78076 撤销压缩后复用后台摘要](https://github.com/anomalyco/opencode/pull/78076) | 调整摘要缓存处理，避免撤销后丢失已生成的摘要。 | 减少长会话重新摘要的延迟。 |
| [#78092 修复 SSH＋tmux 剪贴板转发](https://github.com/anomalyco/opencode/pull/78092) | 调整 OSC 52 转发，使 TUI 选中文本可在 tmux 默认剪贴板设置下到达兼容终端。 | 改善远程终端开发体验。 |
| [#78084 隔离子进程的 OTEL 环境变量](https://github.com/anomalyco/opencode/pull/78084) | 在 Rust CLI 中移除子进程继承的 `OTEL_*` 变量。 | 降低遥测凭据及配置被非预期继承的风险。 |
| [#78074 配置目录改为增量加载](https://github.com/anomalyco/opencode/pull/78074) | 设置 `OPENCODE_CONFIG_DIR` 时，不再因此丢弃默认全局配置目录。 | 改善自定义配置与全局配置共存行为。 |
| [#78073 串行化表单结算](https://github.com/anomalyco/opencode/pull/78073) | 处理事件发布期间并发回复或取消均读取到 `pending` 的竞态。 | 避免同一表单产生互相冲突的结算事件。 |
| [#78100 简化实验性 Device 模型](https://github.com/anomalyco/opencode/pull/78100) | 将实验性设备 schema/API 收敛为能力与元数据，移除 `kind`、`role` 等字段并要求声明 `capabilities`。 | 相关实验性 API 使用者需关注兼容性变化。 |

## 5. 功能需求趋势

从已展示的需求类 Issues 看，需求主要集中在以下方向；由于样本不完整且互动量较低，不宜据此作严格热度排名。

- **更精细的长会话控制**：希望恢复相同目标时复用原目标，并将压缩、目标检查点纳入分叉入口。体现出用户对可恢复、可分支工作流的需求。  
  相关：[目标恢复 #78086](https://github.com/anomalyco/opencode/issues/78086)、[检查点分叉 #78103](https://github.com/anomalyco/opencode/issues/78103)。

- **更自然的桌面交互与无障碍设置**：包括 Windows/Linux 标签切换快捷键，以及 Web UI 持久化字体平滑开关。  
  相关：[标签快捷键 #78107](https://github.com/anomalyco/opencode/issues/78107)、[字体平滑设置 #78033](https://github.com/anomalyco/opencode/issues/78033)。

- **跨设备连接更便捷**：通过 mDNS 自动发现局域网服务，减少移动端、桌面端手动填写服务器地址的操作。  
  相关：[局域网服务发现 #78081](https://github.com/anomalyco/opencode/issues/78081)。

- **Agent 交互与协议能力扩展**：需求从文本问答延伸到条件分支问题，以及 ACP 音频内容块支持。两者目前均为提案。  
  相关：[条件分支问题 #78098](https://github.com/anomalyco/opencode/issues/78098)、[ACP 音频支持 #78078](https://github.com/anomalyco/opencode/issues/78078)。

- **更清晰的日志共享边界**：希望排障文档解释 CLI 日志脱敏覆盖范围，帮助用户在提交日志前判断仍需检查哪些内容。  
  相关：[日志脱敏文档 #78077](https://github.com/anomalyco/opencode/issues/78077)。

## 6. 开发者关注点

1. **并发状态一致性是跨模块痛点**  
   OAuth 刷新、设备配对、表单结算均涉及多个操作竞争同一状态。多进程、多设备使用场景正在暴露更多边界问题。  
   参考：[OAuth #77972](https://github.com/anomalyco/opencode/issues/77972)、[设备配对 #78105](https://github.com/anomalyco/opencode/issues/78105)、[表单 PR #78073](https://github.com/anomalyco/opencode/pull/78073)。

2. **长会话不仅要能继续，还要能可靠撤销与恢复**  
   历史分页、摘要缓存与撤销行为相互耦合；用户关注的不只是上下文容量，还有操作后的状态正确性和等待时间。  
   参考：[/undo #78096](https://github.com/anomalyco/opencode/issues/78096)、[后台摘要 #78075](https://github.com/anomalyco/opencode/issues/78075)。

3. **桌面端需优先关注稳定性与资源占用**  
   Windows 持续重绘、Linux GPU 崩溃，以及特殊键盘布局快捷键不一致，显示跨平台验证仍有细节待完善。  
   参考：[Windows GPU #77992](https://github.com/anomalyco/opencode/issues/77992)、[Wayland 崩溃 #77969](https://github.com/anomalyco/opencode/issues/77969)、[Dvorak 快捷键 #78090](https://github.com/anomalyco/opencode/issues/78090)。

4. **模型兼容性需要覆盖字段与语义，而不只是接口连通**  
   数值价格字段、重复推理字段、仅推理输出均可能造成模型丢失、展示重复或响应失败。  
   参考：[模型发现 #77974](https://github.com/anomalyco/opencode/issues/77974)、[重复思考 #78082](https://github.com/anomalyco/opencode/issues/78082)、[输出判定 PR #78102](https://github.com/anomalyco/opencode/pull/78102)。

5. **V2 迁移与远程工作流仍需减少隐性差异**  
   配置环境变量展开、配置目录叠加、SSH/tmux 复制等行为，直接决定现有开发环境能否平滑迁移。  
   参考：[配置变量 #78055](https://github.com/anomalyco/opencode/issues/78055)、[配置加载 PR #78074](https://github.com/anomalyco/opencode/pull/78074)、[远程复制 PR #78092](https://github.com/anomalyco/opencode/pull/78092)。

**今日结论：**本期最值得跟进的是设备授权一致性、多进程认证可靠性和长会话状态修复。准备试用 Rust 客户端或依赖相关修复的开发者，应继续核对 PR 合并结果与后续发布说明，而非仅依据 Issue 关闭或 PR 提交状态判断是否可用。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2027-01-02

## 今日速览

今日提供的数据中无新版本发布，社区反馈主要集中在 **Pi Roam 长会话性能、macOS 文件监听资源管理，以及会话异常后的恢复能力**。扩展开发与自动化集成也是重要方向，包括 ESM 扩展加载、流式执行中断和工具调用可观测性。

**统计口径说明：**本批数据包含 25 条 Issue、2 条 PR，均标记为 CLOSED；关闭不代表已修复或已合并。部分条目更新时间为 1 月 1 日，以下按所提供的数据集汇总；链接采用条目注明的 `earendil-works/pi` 仓库路径，与来源标题中的 `badlogic/pi-mono` 不同。

## 社区热点 Issues

以下按潜在影响和开发者相关性选出 10 项。各条目均为 CLOSED、带 `untriaged` 标签；评论数仅反映讨论量，不能据此判断维护者是否认可或采纳。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| [#13956 macOS 文件监听关闭阻塞与 EMFILE](https://github.com/earendil-works/pi/issues/13956) | 报告称，Roam 服务端在重启或应用插件时，FSEvents 关闭可阻塞 **5–190 秒**，并可能因 `EMFILE` 导致监听失效。涉及大量会话与插件场景，是运行稳定性的重点风险。 | 1 条评论，0 👍；暂无修复确认信息。 |
| [#13940 归档子代理目录仍占用监听额度](https://github.com/earendil-works/pi/issues/13940) | 归档目录仍计入 worker 的 FSEvents 限额，可能造成会话挂起。与 #13956 共同指向文件监听资源的生命周期管理，但尚不能确认根因相同。 | 2 条评论，0 👍；长会话资源回收值得跟进。 |
| [#13943 WKWebView 长会话样式重算延迟](https://github.com/earendil-works/pi/issues/13943) | 报告将输入延迟定位到祖先级 `:has()` 与通配匹配组合，称每次按键可触发 16ms 以上的样式重算。标题中的“327 倍加速”为提交者报告，不能视为官方基准。 | 1 条评论，0 👍；包含环境信息和性能定位线索。 |
| [#13947 长对话自动上滚并严重卡顿](https://github.com/earendil-works/pi/issues/13947) | 多日长会话中，代理工作时记录区可能自动向上滚动，并拖慢整个应用。这是直接影响持续编码体验的用户侧问题，可与 CSS 性能反馈交叉排查。 | 1 条评论，0 👍；尚无已验证的关联根因。 |
| [#13935 自动压缩触及输出上限后死锁](https://github.com/earendil-works/pi/issues/13935) | 摘要生成达到 provider 输出上限时缺少回退机制，可能使上下文溢出恢复本身陷入僵局。对长时间无人值守任务尤其重要。 | 1 条评论，0 👍；未提供恢复方案或修复状态。 |
| [#13942 移除会话自身角色后陷入 `no_model`](https://github.com/earendil-works/pi/issues/13942) | 报告称，移除会话代理自身的 Editor 角色后，模型列表清空，且无法通过 `set_role` 恢复。暴露出权限变更与会话可恢复性之间的边界问题。 | 1 条评论，0 👍；需关注权限异常后的恢复路径。 |
| [#13958 原生 ESM 扩展绕过加载别名](https://github.com/earendil-works/pi/issues/13958) | 特定 Node 脚本启动安装方式下，打包的 ESM 扩展可能重复加载 `pi-*` 依赖图，带来约 **600ms** 开销。影响扩展作者，但不应泛化到 Bun、SEA 等安装方式。 | 2 条评论，0 👍；本批中讨论量相对较高。 |
| [#13946 配置保存遇锁时增加有界重试](https://github.com/earendil-works/pi/issues/13946) | 建议 `SettingsManager` 在其他进程短暂持有文件锁时，对 `ELOCKED` 做非阻塞、有界重试，改善多进程配置写入可靠性。 | 2 条评论，0 👍；提交者明确表示愿意贡献修复及回归测试。 |
| [#13939 NVIDIA provider 未发送 `reasoning_effort`](https://github.com/earendil-works/pi/issues/13939) | 提交者称 NVIDIA 的 OpenAI 兼容 API 支持该参数，但 Pi 的兼容性检测与请求构建未传递。重点在于已有 provider 能力映射是否完整。 | 1 条评论，0 👍；API 行为仍需通过实现或测试确认。 |
| [#13932 `edit` 失败时提供行号与近似匹配提示](https://github.com/earendil-works/pi/issues/13932) | 当 `oldText` 不匹配或匹配多处时，希望返回定位信息，减少代理反复尝试失败编辑。属于改善自动编码效率与错误恢复质量的基础需求。 | 1 条评论，0 👍；暂无采纳信息。 |

## 重要 PR 进展

**数据中仅有 2 条 PR，无法列出 10 条；以下完整列出，不补造条目。**两条均为 CLOSED，但未提供合并标记，评论数也未提供。

### 1. [#13933 流式执行中断与 print 模式优雅信号处理](https://github.com/earendil-works/pi/pull/13933)

- **拟解决问题：**非交互式宿主难以在运行中及时改变代理方向：`steer` 需要等待当前轮工具调用，`followUp` 则等待完全停止。
- **改动方向：**增加流式执行中断行为，并完善 print 模式的信号处理。
- **开发价值：**对外部编排器、脚本调用和其他非交互式集成较重要，可改善任务取消、重定向与进程退出控制。
- **状态：**已关闭；不能据此认定功能已进入主分支。

### 2. [#13945 版权年份更新至 2027](https://github.com/earendil-works/pi/pull/13945)

- **改动内容：**将 LICENSE 中的版权年份从 2026 更新为 2027。
- **影响范围：**仓库维护性改动；按摘要说明，不涉及运行时功能或其他内容。
- **状态：**已关闭，是否合并未知。

## 功能需求趋势

### 1. 长会话性能与资源治理最集中

反馈覆盖文件监听额度、监听器关闭阻塞、CSS 全局重算、滚动跳动及 UI 卡顿。相比单纯缩短模型响应时间，用户更关注**会话规模增长后，应用能否持续保持可用**。

相关：[文件监听阻塞 #13956](https://github.com/earendil-works/pi/issues/13956) · [CSS 选择器 #13948](https://github.com/earendil-works/pi/issues/13948) · [滚动位置保持 #13934](https://github.com/earendil-works/pi/issues/13934)

### 2. Roam 工作区需要更清晰的状态与布局

需求涉及面板分组、移动端会话身份、折叠项目中的进度提示，以及请求卡片与代理解释的展示顺序。共同目标是减少多会话操作中的上下文丢失和误操作。

相关：[面板布局 #13938](https://github.com/earendil-works/pi/issues/13938) · [移动端标题 #13950](https://github.com/earendil-works/pi/issues/13950) · [项目状态提示 #13949](https://github.com/earendil-works/pi/issues/13949) · [请求卡片顺序 #13941](https://github.com/earendil-works/pi/issues/13941)

### 3. 插件生态走向可定制、可观察

用户希望更新前看清插件名称及版本差异，插件作者则希望替换列表展示、介入 `/tree` 摘要选择流程。需求从“能扩展”进一步转向“能控制交互过程”。

相关：[更新明细 #13957](https://github.com/earendil-works/pi/issues/13957) · [插件列表定制 #13951](https://github.com/earendil-works/pi/issues/13951) · [`/tree` 前置钩子 #13931](https://github.com/earendil-works/pi/issues/13931)

### 4. 权限、隔离与交互控制需要形成闭环

本地沙箱、提权结束后恢复隐私状态、询问卡片支持自由文本和静默关闭，都体现出用户对代理操作边界与控制权的要求。

相关：[本地沙箱 #13955](https://github.com/earendil-works/pi/issues/13955) · [提权后隐私恢复 #13952](https://github.com/earendil-works/pi/issues/13952) · [询问卡片交互 #13937](https://github.com/earendil-works/pi/issues/13937)

### 5. 模型接入与工具信息展示继续补齐

新增 Iskra provider 的请求，与 NVIDIA 参数透传反馈并存，说明社区既希望扩大模型覆盖，也关心已有接入的完整性。工具参数预览和终端超链接则指向日常调试效率。

相关：[Iskra 接入 #13954](https://github.com/earendil-works/pi/issues/13954) · [NVIDIA 参数 #13939](https://github.com/earendil-works/pi/issues/13939) · [工具参数预览 #13953](https://github.com/earendil-works/pi/issues/13953) · [OSC 8 超链接 #13944](https://github.com/earendil-works/pi/issues/13944)

## 开发者关注点

- **异常后能否恢复，比正常路径是否可用更关键。**自动压缩、角色变更和配置写入都出现了对回退、恢复或重试机制的需求。相关：[压缩死锁](https://github.com/earendil-works/pi/issues/13935)、[角色恢复](https://github.com/earendil-works/pi/issues/13942)、[配置重试](https://github.com/earendil-works/pi/issues/13946)。
- **调试信息需要能直接指导下一步动作。**编辑失败定位、完整工具参数、插件版本差异，都是减少试错成本的具体诉求。相关：[编辑错误提示](https://github.com/earendil-works/pi/issues/13932)、[参数预览](https://github.com/earendil-works/pi/issues/13953)、[更新明细](https://github.com/earendil-works/pi/issues/13957)。
- **性能验证应覆盖真实的大规模会话。**长对话、大量 worker 与归档子代理目录，是本批性能反馈反复出现的使用条件，值得纳入压力与回归测试场景。相关：[长会话卡顿](https://github.com/earendil-works/pi/issues/13947)、[服务端监听阻塞](https://github.com/earendil-works/pi/issues/13956)、[归档目录监听](https://github.com/earendil-works/pi/issues/13940)。

**分析判断：**本批反馈更偏向提升现有工作流的稳定性、可恢复性和可观察性，而非新增大型功能；但讨论量普遍较低，尚不足以据此判断整个社区的优先级共识。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2027-01-02｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 数据口径：基于所提供的过去 24 小时 GitHub 快照，共有 48 条 Issue、50 条 PR 更新；下文依据展示的 30 条 Issue 和 20 条 PR 分析。发布说明存在截断，PR 评论数缺失；Issue 关闭不等于修复已随版本发布。

## 一、今日速览

Qwen Code 发布 **v0.36.0**，可见更新重点是 Managed 会话等待工作区时的状态反馈；同期开发继续围绕工作区隔离、故障恢复和会话可发现性展开。风险侧，**1.x 工具调用兼容性、AUTO 模式权限审核上下文，以及无人值守 CLI 的结构化输出可靠性**值得优先关注。新增 PR 中，会话标题历史形成四层联动，而 Personal Worker worktree 与部分跨工作区能力仍处于开放或堆叠评审阶段。

## 二、版本发布

| 版本 | 可确认的更新与提示 |
|---|---|
| [v0.36.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.36.0) | Managed 会话在工具因工作区挂载繁忙而重试时，显示 **“Waiting for workspace access”及已等待时间**，且不创建运行中的工具行，减少等待与执行状态混淆。 |
| [v0.36.0-nightly.20270101.bcaf7986](https://github.com/QwenLM/qwen-code/releases/tag/v0.36.0-nightly.20270101.bcaf7986) | 可见条目包括：显式限定 Managed 会话中工作区工具的作用域，相关 [PR #23616](https://github.com/QwenLM/qwen-code/pull/23616)。其余内容截断。 |
| [v0.35.1-nightly.20270101.c0e750e1](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.1-nightly.20270101.c0e750e1) | 可见条目包括工作区访问等待提示，相关 [PR #23352](https://github.com/QwenLM/qwen-code/pull/23352)。 |
| [TypeScript SDK v0.1.67](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.67) | 发布摘要首段标注捆绑 CLI **0.36.0**，但后续重复出现 **0.35.1** 等版本段落；存在元数据歧义，依赖方应核对实际安装包版本。 |

## 三、社区热点 Issues

以下综合严重性、影响范围和讨论量筛选。**所选 Issue 均为 0 👍，评论数仅代表当前讨论量，不宜视为广泛共识。**

| Issue | 状态／评论 | 为什么值得关注、讨论信号 |
|---|---|---|
| [#23707：1.x 缺少 XML `<tool_call>` 回退恢复](https://github.com/QwenLM/qwen-code/issues/23707) | **OPEN · P0 · 审查中**／3 | 涉及 OpenAI 兼容模型与网关的工具调用兼容性。报告称，特定真实分诊测试中 **7 次有 6 次在首轮失败**；这是当前最高优先级风险，但不能外推为整体失败率。 |
| [#23762：AUTO 分类器看不到子代理自身历史](https://github.com/QwenLM/qwen-code/issues/23762) | **OPEN · P1**／2 | 权限分类器收到主会话历史，而非子代理此前操作，可能缺少判断刚写入文件等操作所需的上下文。讨论量不高，但直接关系自动授权判断的可靠性。 |
| [#23728：Worker／服务器重启导致工作区卡在 CLOSING](https://github.com/QwenLM/qwen-code/issues/23728) | **CLOSED · P1**／2 | 外部工作区可能永久无法完成关闭，影响持续运行与资源回收。问题虽已关闭，后续安全加固 [PR #23783](https://github.com/QwenLM/qwen-code/pull/23783) 仍开放，说明恢复流程还在完善。 |
| [#23738：流中重复工具调用被拒后未触发自动压缩](https://github.com/QwenLM/qwen-code/issues/23738) | **OPEN · P2**／3 | 模型已输出叙述文本后再遭提供商拒绝，会跳过反应式自动压缩并陷入重试。已有对应 [PR #23784](https://github.com/QwenLM/qwen-code/pull/23784)，形成明确修复进展。 |
| [#23726：SSE 中途断连后文本无分隔拼接](https://github.com/QwenLM/qwen-code/issues/23726) | **OPEN · P2 · 1.x**／3 | Headless 模式把断连前片段与续写内容直接拼接，且缺少重试信号。自动化调用方难以判断结果是否完整、是否发生恢复。 |
| [#23708：stream-json 混入非 JSON 文本](https://github.com/QwenLM/qwen-code/issues/23708) | **OPEN · P2 · 1.x**／3 | 激活 Skill 时向 stdout 输出普通文本，可能破坏逐行 JSON 解析。对 CI、代理编排与 SDK 包装器影响直接。 |
| [#23635：慢管道下 JSON 截断但退出码为 0](https://github.com/QwenLM/qwen-code/issues/23635) | **OPEN · P2**／3 | `sessions list --json` 可能输出不完整数据却报告成功。属于“静默失败”风险，脚本不能仅依赖退出码判断成功。 |
| [#23603：不支持隔离的工作区仍可选择 worktree](https://github.com/QwenLM/qwen-code/issues/23603) | **OPEN · P2**／5 | 后端已返回不支持，前端仍提供选项，暴露能力声明与 UI 校验不一致。是展示样本中评论最多的未关闭问题之一。 |
| [#23599：同窗口下 daemon 与 Managed 工作区行为可预测性](https://github.com/QwenLM/qwen-code/issues/23599) | **OPEN · P2 · 功能需求**／4 | 用户希望明确动作在哪里执行、哪些工具可用，以及工作区被占用后如何恢复。这是多个 Managed 体验问题的汇总型需求。 |
| [#23740：Auto Mode 分类器独立模型与可选纯 JSON 判定](https://github.com/QwenLM/qwen-code/issues/23740) | **OPEN · P3 · 功能需求**／4 | 希望分类器不再绑定 `fastModel`，并支持无需 function calling 的严格 JSON 输出，反映模型配置解耦与接口兼容性的需求。 |

## 四、重要 PR 进展

**以下 10 个 PR 在快照中均为 OPEN，不能视为已合并或已发布；评论数据缺失，不据此判断评审热度。**

| PR | 功能或修复内容 | 进展与价值 |
|---|---|---|
| [#23784：流中重复调用拒绝后的延迟压缩](https://github.com/QwenLM/qwen-code/pull/23784) | 保留“不原地重试以避免重复输出”的行为，并安排一次延迟压缩。 | 对应 #23738，在输出一致性与重试恢复之间补上缺口。 |
| [#23783：拒绝确认仍在运行的外部 Worker 已丢失](https://github.com/QwenLM/qwen-code/pull/23783) | 加强关闭期间的丢失 Worker 确认流程。 | #23728 的第二阶段修复，防止过早确认并改善关闭收尾。 |
| [#23779：核心层保存有界标题历史](https://github.com/QwenLM/qwen-code/pull/23779) | 防止迟到的自动命名意外改变旧会话标题，并保存有限历史。 | 解决长会话重载、压缩后“认不出原会话”的问题。 |
| [#23780：Managed 服务端标题历史与旧标题搜索](https://github.com/QwenLM/qwen-code/pull/23780) | 持久化标题变更，允许通过曾用标题搜索。 | 将会话可发现性能力扩展到 Managed 会话。 |
| [#23781：Daemon／SDK 暴露标题历史接口](https://github.com/QwenLM/qwen-code/pull/23781) | 新增按需查询路由，并返回旧标题命中信息。 | 避免给批量会话目录附加过多历史数据。 |
| [#23782：Web Shell 展示标题历史](https://github.com/QwenLM/qwen-code/pull/23782) | 在重命名对话框、提示和搜索中展示历史，并支持恢复旧标题。 | 与上述三个 PR 构成从存储、API 到 UI 的完整提案链。 |
| [#23766：Personal Worker 托管 Git worktree](https://github.com/QwenLM/qwen-code/pull/23766) | 支持检查、创建、预检和删除关联 worktree，并登记隔离工作区。 | 为同一代码库的多会话隔离提供后端基础。 |
| [#23768：Web Shell 创建与安全清理 worktree](https://github.com/QwenLM/qwen-code/pull/23768) | 提供 Personal Worker worktree 的前端操作与清理流程。 | **堆叠依赖 #23766**；父 PR 合入后需改指 `main`、复核差异并重跑 CI。 |
| [#23774：唤醒恢复指标与容量退避](https://github.com/QwenLM/qwen-code/pull/23774) | 增加低基数可观测指标，并对 Harness 暂时容量不足或不可用实施跨副本短退避。 | 有助于后台自动化故障诊断；堆叠依赖 #23764。 |
| [#23777：运行时恢复与并发加固](https://github.com/QwenLM/qwen-code/pull/23777) | 涵盖 Plan 模式崩溃恢复、Workspace 规则预算与校验、broker 退避、工具结果分页及重检并发。 | 涉及多个可靠性边界，应重点关注回归测试覆盖。 |

## 五、功能需求趋势

### 1. 工作区边界与并发隔离成为主线
用户不仅需要“能运行”，更需要明确**操作在哪个目录、哪个 Worker 上执行**，以及会话之间如何共享或隔离资源。相关需求集中在统一工作区体验、空闲运行时释放和 Personal Worker worktree。  
关联：[ #23599](https://github.com/QwenLM/qwen-code/issues/23599)、[#23600](https://github.com/QwenLM/qwen-code/issues/23600)、[#23603](https://github.com/QwenLM/qwen-code/issues/23603)。

### 2. 自动化需要结果可见、故障可恢复
后台唤醒执行后的回复不能只留在 journal；控制平面断连、Worker 重启后也需要明确的恢复路径。需求正在从“触发任务”转向“可观测、可恢复地完成任务”。  
关联：[#23743](https://github.com/QwenLM/qwen-code/issues/23743)、[#23755](https://github.com/QwenLM/qwen-code/issues/23755)、[#23728](https://github.com/QwenLM/qwen-code/issues/23728)。

### 3. 模型兼容性与权限分类配置解耦
社区同时关注工具调用格式兼容、分类器独立模型，以及分类器能否获得正确上下文。重点并非单纯增加模型名单，而是适配不同网关能力并保持授权判断可靠。  
关联：[#23740](https://github.com/QwenLM/qwen-code/issues/23740)、[#23707](https://github.com/QwenLM/qwen-code/issues/23707)、[#23762](https://github.com/QwenLM/qwen-code/issues/23762)。

### 4. CLI 输出正在被当作稳定的机器接口使用
JSON 纯净性、重试事件、断流续写边界和完整输出均出现反馈，说明无人值守集成对协议稳定性的要求正在提高。  
关联：[#23708](https://github.com/QwenLM/qwen-code/issues/23708)、[#23727](https://github.com/QwenLM/qwen-code/issues/23727)、[#23726](https://github.com/QwenLM/qwen-code/issues/23726)、[#23635](https://github.com/QwenLM/qwen-code/issues/23635)。

## 六、开发者关注点

- **防循环机制仍有覆盖空白。** 自定义 CLI、管道查询和较高调用延迟都可能绕过或重置停滞检测，导致重复调用持续消耗上下文。关联：[#23737](https://github.com/QwenLM/qwen-code/issues/23737)、[#23736](https://github.com/QwenLM/qwen-code/issues/23736)。
- **机器可读输出不能只“看起来成功”。** 接入脚本应校验 JSON 完整性，而不只检查退出码；1.x 测试还应覆盖 Skill 激活、429 和 SSE 断流场景。关联：[#23635](https://github.com/QwenLM/qwen-code/issues/23635)、[#23708](https://github.com/QwenLM/qwen-code/issues/23708)、[#23727](https://github.com/QwenLM/qwen-code/issues/23727)。
- **UI 必须忠实反映工作区能力。** 工具误指向本地 daemon、无文件浏览能力却显示文件入口等问题，会削弱用户对执行边界的信任。关联：[#23601](https://github.com/QwenLM/qwen-code/issues/23601)、[#23604](https://github.com/QwenLM/qwen-code/issues/23604)。
- **并行多模态工具结果需要保留来源。** 图片合并后若丢失所属工具调用，模型可能无法正确理解结果，影响多工具协作准确性。关联：[#23655](https://github.com/QwenLM/qwen-code/issues/23655)。
- **堆叠 PR 与测试不稳定增加验证成本。** 临时基线上的评审并不代表主分支 CI 已验证；相关能力应在父 PR 合入、重新定向和测试后再评估可用性。关联：[#23768](https://github.com/QwenLM/qwen-code/pull/23768)、[#23771](https://github.com/QwenLM/qwen-code/pull/23771)、[#23606](https://github.com/QwenLM/qwen-code/issues/23606)。

**结论：** 今日主线是提升多工作区与长运行代理的可靠性。生产集成应优先跟踪 **1.x 工具调用兼容性、AUTO 权限上下文和 CLI 输出完整性**；标题历史与 worktree 隔离值得期待，但目前仍需等待合并和发布验证。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2027-01-02｜统计范围：所提供的过去 24 小时数据**

> **数据说明**：来源标注为 `Hmbown/DeepSeek-TUI`，但条目链接均指向 `codewhale-hq/Codewhale`，下文沿用条目对应仓库链接，仓库归属关系有待核实。数据包含 3 条 Issue、39 条更新 PR（仅展示其中 20 条）；PR 评论数为 `undefined`，无法据此判断讨论热度。`CLOSED` 不等于已合并。

## 一、今日速览

今日重点集中在**快照清理性能、Rex 终端原生集成与插件宿主升级**：首次快照清理仍有约 1.1–1.5 秒同步开销，已有对应优化 PR；Rex 集成则推进到具体实现阶段。与此同时，多项修复覆盖快照正确性、LaTeX 渲染、Hook 文本处理和语言识别；过去 24 小时无新版本发布，相关开放 PR 尚不能视为已交付功能。

## 二、社区热点 Issues

**本次仅提供 3 条 Issue，以下全部列出，不补造其余 7 条。** 三者均为 OPEN，评论数和 👍 均为 0，暂不能认定已形成广泛社区共识。

### 1. 首次快照清理仍存在同步阻塞
**[Issue #8124](https://github.com/codewhale-hq/Codewhale/issues/8124)** · 作者：Hmbown

- **诉求**：将 survivor chain（保留快照链）重建移出首次清理调用。
- **为何重要**：此前优化已将相关首次清理耗时从约 2.9–7.5 秒降至 1.1–1.5 秒，但剩余同步操作仍可能造成可感知停顿。
- **推进情况**：已有 [PR #8125](https://github.com/codewhale-hq/Codewhale/pull/8125) 跟进，说明问题已进入实现阶段；尚无评论反馈。

### 2. 增加 ChronoVM 远程 KVM 微虚拟机沙箱
**[Issue #8123](https://github.com/codewhale-hq/Codewhale/issues/8123)** · 作者：apenugon

- **诉求**：在现有 OpenSandbox 之外，新增 ChronoVM `SandboxBackend`。
- **为何重要**：现有可插拔后端接口为扩展提供了基础；该提案指向更多远程执行与隔离部署选择。
- **推进情况**：仍处于开放提案阶段，所展示数据中未见对应实现 PR，也暂无讨论反馈。

### 3. 原生支持 Rex 终端状态、恢复与通知
**[Issue #8105](https://github.com/codewhale-hq/Codewhale/issues/8105)** · 作者：Hmbown

- **诉求**：补齐 Rex 原生终端集成，而非仅依赖本地 Hook 原型。
- **为何重要**：改善任务状态展示、会话恢复及通知体验，尤其适用于同时运行多个会话的开发者。
- **推进情况**：已有 [PR #8107](https://github.com/codewhale-hq/Codewhale/pull/8107)；Issue 摘要明确指出 `main` 尚无原生集成，不能视为已经上线。

## 三、重要 PR 进展

以下从已展示的 20 条 PR 中，按用户影响与技术相关性选取 10 条，**并非按评论热度排名**。

| PR | 状态 | 功能或修复内容及意义 |
|---|---|---|
| **[#8125：延后快照保留链重建](https://github.com/codewhale-hq/Codewhale/pull/8125)** | OPEN | 针对首次批量快照清理约 1.3 秒的同步开销，将保留链重建移出首次清理调用；是本轮性能优化的直接跟进项，摘要未提供优化后实测数据。 |
| **[#8107：Rex 原生终端支持](https://github.com/codewhale-hq/Codewhale/pull/8107)** | OPEN | 通过 OSC 7501 报告工作、阻塞、完成和错误等状态；通过 OSC 7577 携带完整会话 ID 恢复会话，并涉及 OSC 9 通知，减少同目录多会话恢复混淆。 |
| **[#8120：升级插件宿主](https://github.com/codewhale-hq/Codewhale/pull/8120)** | OPEN | 将宿主升级至 Cordis 4.3.0，并适配 DSH 0.4.0-rc.2 接口形态；通过上下文兼容层继续支持既有 0.2.x 插件，兼顾新接口与生态兼容性。 |
| **[#8122：扩展凭据输出识别与评估](https://github.com/codewhale-hq/Codewhale/pull/8122)** | CLOSED | 扩展 Auto-Review 对输出已保存登录令牌命令的识别，并加入带标签的 reviewer 评估。涉及凭据暴露风险，但数据未说明是否合并。 |
| **[#8127：修正快照删除差异](https://github.com/codewhale-hq/Codewhale/pull/8127)** | OPEN | 修复删除符号链接、子模块时的文件模式判断，避免将其错误纳入普通文件快照差异，提升快照内容的正确性。 |
| **[#8128：修复 LaTeX 行解析](https://github.com/codewhale-hq/Codewhale/pull/8128)** | OPEN | 正确消费换行命令后的可选行距参数，并保留转义花括号、方括号，改善复杂公式和矩阵的终端渲染。 |
| **[#8126：修复 Hook 文本截断](https://github.com/codewhale-hq/Codewhale/pull/8126)** | OPEN | 防止移除换行、制表符后把相邻单词粘连，同时修复 `bounded_text` 的下溢问题，提升生命周期消息的可读性与健壮性。 |
| **[#8121：精确匹配语言代码](https://github.com/codewhale-hq/Codewhale/pull/8121)** | OPEN | 修复前缀匹配导致的语言误选，例如 `default` 被识别为德语、Konkani 被识别为韩语，以及中文脚本与地区判断优先级问题。 |
| **[#8109：升级 TypeScript](https://github.com/codewhale-hq/Codewhale/pull/8109)** | OPEN | 提议将 `/web` 的 TypeScript 从 5.9.3 升至 7.1.2。跨主版本升级，值得关注类型检查、构建链和现有代码兼容性验证。 |
| **[#8117：升级 mimalloc](https://github.com/codewhale-hq/Codewhale/pull/8117)** | OPEN | 提议将 mimalloc 从 0.1.52 升至 3.7.3。涉及底层内存分配依赖，需关注平台兼容性与性能回归；不能仅凭版本升级认定性能改善。 |

## 四、功能需求趋势

基于全部 **3 条 Issue**，当前可识别出三个方向，样本较小，不宜外推为整个社区的需求排名：

1. **交互关键路径去阻塞**  
   快照优化从减少总体工作量，进一步转向避免首次清理承担昂贵同步操作，关注点是实际交互延迟。  
   关联：[Issue #8124](https://github.com/codewhale-hq/Codewhale/issues/8124)

2. **终端原生集成与会话管理**  
   需求从“能够运行”延伸至状态可见、阻塞可知、会话可恢复，体现多会话工作流的重要性。  
   关联：[Issue #8105](https://github.com/codewhale-hq/Codewhale/issues/8105)

3. **沙箱后端多样化**  
   社区开始提出远程 KVM 微虚拟机后端，指向更灵活的隔离执行基础设施。  
   关联：[Issue #8123](https://github.com/codewhale-hq/Codewhale/issues/8123)

## 五、开发者关注点

以下结合 Issue 与 PR 反映的工程问题归纳，**不代表已经验证的高频用户反馈**：

- **性能优化还需清除残余停顿**：已有改善并不意味着问题结束，首次清理的秒级延迟仍是明确痛点。  
  [#8124](https://github.com/codewhale-hq/Codewhale/issues/8124) · [#8125](https://github.com/codewhale-hq/Codewhale/pull/8125)

- **边界条件正确性是本轮修复重点**：符号链接删除、文本空白处理、LaTeX 转义和语言代码匹配，都属于容易被常规路径测试遗漏的问题。  
  [#8127](https://github.com/codewhale-hq/Codewhale/pull/8127) · [#8126](https://github.com/codewhale-hq/Codewhale/pull/8126) · [#8128](https://github.com/codewhale-hq/Codewhale/pull/8128) · [#8121](https://github.com/codewhale-hq/Codewhale/pull/8121)

- **生态演进需要保护既有工作流**：插件接口升级保留旧版兼容层，终端集成强调准确恢复会话，均体现对迁移成本的关注。  
  [#8120](https://github.com/codewhale-hq/Codewhale/pull/8120) · [#8107](https://github.com/codewhale-hq/Codewhale/pull/8107)

- **自动审查需覆盖凭据泄露场景**：凭据输出命令的识别范围正在扩展，后续应关注规则效果及评估结果，而不仅是规则数量。  
  [#8122](https://github.com/codewhale-hq/Codewhale/pull/8122)

**后续优先跟踪**：快照优化的实测收益、Rex 集成的合并状态，以及插件宿主升级的向后兼容验证。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*