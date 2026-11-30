# AI CLI 工具社区动态日报 2026-11-30

> 生成时间: 2026-11-30 03:10 UTC | 覆盖工具: 9 个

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
**日期：2026-11-30｜基于所提供的社区动态样本**

## 1. 生态全景

AI CLI 正从“交互式编码助手”向具备多代理、后台任务、远程会话和 SDK 的开发执行平台演进，竞争重点逐渐转向**可靠性、可观测性与权限治理**。MCP 的关注点已从“能否连接”深入到数据保真、OAuth、重连授权和跨工具策略一致性。长任务暴露的上下文压缩、缓存失效、重复执行与额度异常，使成本控制成为工程能力的一部分。与此同时，桌面、Web、IDE 和移动端入口不断扩展，但多端状态同步与跨平台稳定性仍是明显短板。

## 2. 各工具活跃度对比

> **统计口径：**数量指给定窗口内更新的记录，不等于当天新建；各项目样本完整度不同，不宜直接作为社区规模排名。`CLOSED` 不代表已合并或发布。

| 工具 | Issues 更新数 | PR 更新数 | Release 情况 | 数据边界 |
|---|---:|---:|---|---|
| **Claude Code** | 50 | 0 | 无新发布 | 提供其中 30 条 Issue 记录 |
| **OpenAI Codex** | 50 | 9 | 无新发布 | Issue 为高评论样本；9 个 PR 均 CLOSED，合并状态未知 |
| **Gemini CLI** | 总数未提供，可见至少 15 条 | 10 | 无新发布；Nightly 发布失败 | 10 个 PR 均 OPEN |
| **GitHub Copilot CLI** | 4 | 0 | 无新发布 | 4 条 Issue 全部提供 |
| **Kimi Code CLI** | 0 | 0 | 无活动记录 | 仅能判断该窗口无活动 |
| **OpenCode** | 50 | 10 | **v2.4.3** | Issue 为部分样本；Release 说明截断 |
| **Pi** | 总数未提供，可见至少 11 条 | 3 | 无新发布 | 3 个 PR 均 CLOSED；部分记录时间为 11 月 29 日 |
| **Qwen Code** | 14 | 50 | **4 项**：CLI、Desktop、TS SDK、Nightly | 仅提供 20 条 PR 详情 |
| **DeepSeek TUI〔来源待核〕** | 4 | 2 | 未提供发布信息 | 实际条目指向 Codewhale；2 个 PR 均 OPEN |

**活跃度速读：**
- **Qwen Code** 在已知 PR 更新量上领先，且同时推进 CLI、桌面与 SDK 发布。
- **Claude Code、Codex、OpenCode** 均有 50 条 Issue 更新，但展示样本和开发侧可见性不同。
- **Gemini CLI、OpenCode** 的 PR 方向较丰富，覆盖协议、运行时、交互与测试基础设施。
- Kimi 的单日无活动，不能据此判断长期维护状态。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **统一权限与执行边界** | Claude、Copilot、Gemini、Qwen、Pi、Codewhale 条目 | Shell、MCP、SDK、Hooks、子代理应遵循一致的授权语义；目标替换和破坏性操作需要明确确认。**安全策略不能只约束某一种工具入口。** |
| **可靠的停止、取消与终态** | Claude、Codex、Gemini、Qwen、Codewhale 条目 | 超时不等于进程停止；中断需要完成事件；取消应传递到底层请求；结果未知时重试必须有界。 |
| **长会话成本与上下文治理** | Claude、Codex、Gemini、Copilot、OpenCode、Pi | 缓存前缀稳定、压缩质量、Token 估算、自定义模型上下文适配，以及重复调用和额度消耗控制。 |
| **多会话与后台自动化管理** | Claude、Codex、OpenCode、Qwen | 子会话信任、任务路由、结果回传、运行状态可见性、暂停并排空任务，以及自动化与会话关联。 |
| **MCP 协议与生命周期可靠性** | Gemini、OpenCode、Qwen、Pi、Copilot | 结构化内容与来源信息保留、配置展开、OAuth、远程连接、重连授权及异常元数据容错。 |
| **跨平台、多端状态一致性** | Claude、Codex、Copilot、OpenCode、Qwen、Pi | Windows 崩溃与输入交互、终端缩放、侧边栏会话遗漏、切回会话后结果不显示、更新后重连。 |

其中最值得区分的是：**用户想减少授权摩擦，并不意味着应自动扩大权限。** 子会话信任继承、重连重放和 Hooks 失败策略，都需要显式定义边界。

## 4. 差异化定位分析

以下为依据本期动态推断的侧重，并非对产品完整能力的排名。

| 工具 | 功能与技术路线侧重 | 更匹配的用户／场景 | 当前主要约束 |
|---|---|---|---|
| **Claude Code** | 多 Agent、浏览器操作、远程控制、定时任务及企业托管配置 | 重度交互开发、复杂代理工作流、受管环境 | 操作安全、沙箱兼容、Windows 运行时与权限等待可见性 |
| **OpenAI Codex** | CLI/TUI 与桌面协同、跨产品任务交接、结构化事件接口 | 长任务开发、程序化编排、个人与企业工作区切换 | 容量与额度解释、长任务循环、安全拦截及事件终态 |
| **Gemini CLI** | MCP、Hooks、技能及无头模式；强调机器可读接口 | CI、脚本自动化、MCP 工具链集成 | 输出状态正确性、协议数据保真、Nightly 交付可靠性 |
| **GitHub Copilot CLI** | CLI/SDK 集成与 BYOK 自定义模型适配 | 需要可嵌入开发助手或自定义模型的团队 | 权限跨路径一致性、SDK 配置生效与 Token 估算 |
| **Kimi Code CLI** | 本期无足够证据判断 | 不作定位推断 | 需补充更长周期数据 |
| **OpenCode** | 多供应商、插件、Code Mode、自托管与多端入口；桌面自动化已发布 | 重视模型选择、插件扩展、自托管和多端管理的团队 | 远程连接、插件生命周期、桌面稳定性及异常资源占用 |
| **Pi** | 终端优先、扩展 API、Codemode/MCP 与提示词结构稳定性 | 偏好轻量终端体验、深度定制扩展的开发者 | 第三方元数据容错、休眠恢复、终端布局与缓存复用 |
| **Qwen Code** | Hosted Harness、拉取式会话调度、多语言 SDK、Web Shell、microVM 验证 | 托管 Agent 平台、SDK 集成、隔离执行与验证基础设施 | 会话认领、子代理产物交付、认证与测试可信度 |
| **DeepSeek TUI〔来源待核〕** | 可见 Codewhale 条目侧重终端交互、执行策略、指标与重试 | 若条目归属成立，偏向终端自动化使用者 | 必须先核实仓库关联，不能直接归因于 DeepSeek TUI |

## 5. 社区热度与成熟度

### 开发活跃度：Qwen 最突出，OpenCode 与 Gemini 多线推进
- **Qwen Code：50 条 PR 更新、4 项发布**，显示较强的工程推进强度，尤其是托管运行时、SDK 和验证基础设施。
- **OpenCode：10 条 PR 更新并发布 v2.4.3**，功能扩展与稳定性治理并行。
- **Gemini CLI：10 个开放 PR**，问题与修复提案之间已有部分对应关系，但尚未发布；Nightly 的 P0 失败是交付流程风险信号。
- Codex 的 9 个关闭 PR 不能直接计为交付成果；Claude 无 PR 更新也不能解释为没有内部开发。

### 讨论热度：整体偏低，OpenCode 的单项讨论相对突出
- OpenCode 异常写盘报告有 **11 条评论**，是提供样本中讨论最多的单项。
- Qwen Workspace 启动问题 **6 条评论**，Codex 容量错误 **5 条评论**。
- Claude 展示记录最高 **2 条评论**；Copilot 4 条 Issue 累计仅 **1 条评论**。
- 多数条目点赞为零，部分相关报告来自同一作者，不能将问题密度等同于广泛共识。

### 成熟度：应看治理闭环，而非单看功能数量
本期材料体现出两个并行阶段：一方面，各工具正在快速增加多代理、自动化和多端能力；另一方面，执行终态、权限覆盖、产物保存与异常恢复仍需补齐。**无法仅凭一天的 Issue 数给出可靠的成熟度排名**，更应观察独立复现、分诊响应、修复合并、正式发布和回归验证是否形成闭环。

## 6. 值得关注的趋势信号

### ① AI CLI 正成为可编排的执行平台
桌面自动化、Hosted Harness、子代理和跨产品交接都在扩展任务生命周期。

**开发者参考：**选型应评估任务如何启动、等待、恢复、结束和交付，而不只是单轮代码生成效果。

### ② 机器可读输出正在成为正式接口
Codex 的中断事件缺失、Gemini 的超时误报成功、Claude 的超时后继续运行，揭示了共同问题：界面状态与真实执行状态可能脱节。

**开发者参考：**集成测试必须覆盖超时、信号终止、断流、取消和重连，不能仅凭 `success` 或单一退出码推进后续流程。

### ③ 权限治理需要覆盖完整调用链
多款工具出现主路径与 Shell、MCP、SDK、Hooks、子代理之间策略不一致的报告。

**开发者参考：**将规则名称视为待验证的行为约定，而非天然安全保证；高风险场景应结合操作系统或容器／VM 隔离，并测试失败时默认放行还是拒绝。

### ④ 成本控制正在从“Token 单价”转向“单位任务成本”
缓存改写、上下文压缩循环、重连消耗和 BYOK 计数偏差，都可能让低单价模型产生较高实际成本。

**开发者参考：**同时记录任务成功率、重试次数、缓存命中、耗时与实际消耗，以“完成一个有效任务的成本”比较工具。

### ⑤ 成功标准将包含产物持久化与可恢复性
Qwen 的子代理产物丢失报告，以及多款工具的会话显示、任务回传问题，说明“模型已完成”不等于“用户拿到成果”。

**开发者参考：**为临时 worktree、后台任务和子代理设置明确的产物导出、持久化与清理规则。

### ⑥ 能力扩张越快，越需要验证基础设施
Qwen 的 microVM 与浏览器验证、OpenCode 的跨平台测试、Codex 的代理审批测试，都说明工程投入正在向可核验性延伸。

**开发者参考：**对生产使用而言，优先选择能提供清晰执行证据、稳定恢复机制和可重复回归测试的方案，而非仅看功能清单。

---

**总体结论：**本期生态最强的共同信号是：**“能执行”正在让位于“执行可信、状态可知、成本可控、结果可取回”。** 技术决策者应把权限覆盖、异常终态、长任务成本和产物持久化纳入选型验收；对尚未确认的严重报告保持关注，但不要将其直接视为普遍缺陷。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-11-30｜基于所提供的 20 条 PR、15 条 Issue**

> **数据口径说明：**展示的 PR 评论数均为 `undefined`、👍 均为 0，因此无法验证其真实热度排名；下列榜单按关联 Issue 讨论度、问题影响面与提交内容综合筛选，不代表严格的评论排名。所有展示 PR 均为 **OPEN**，没有已合并或 Draft 的明确记录。

## 1. 热门 Skills 排行

| Skill / 代表 PR | 功能与此次动态 | 社区关注点 | 当前状态 |
|---|---|---|---|
| **1. skill-creator** · [PR #1298](https://github.com/anthropics/skills/pull/1298) | 用于创建、评估和优化 Skill；本次修复评估隔离、Windows 兼容与运行时错误处理。 | **触发率是否可信**是突出痛点：[Issue #556](https://github.com/anthropics/skills/issues/556) 有 13 条评论、7 个赞；[Issue #1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论，报告并行评估接近零触发率。 | **OPEN** |
| **2. docx** · [PR #1792](https://github.com/anthropics/skills/pull/1792) | 处理 Word 文档；修复 LibreOffice 超时仍报告成功的问题，并验证修订标记是否真正清除。 | 从“成功执行”转向“产物正确”。另有 [Issue #2018](https://github.com/anthropics/skills/issues/2018) 报告 XML 命名空间丢失，获 4 条评论。 | **OPEN** |
| **3. claude-api** · [PR #1950](https://github.com/anthropics/skills/pull/1950) | 指导 Claude API 开发；更新 Python SDK 对 `pause_turn` 自动恢复的使用说明。 | SDK 行为与指导文档同步，以及上下文开销：[Issue #1487](https://github.com/anthropics/skills/issues/1487) 报告一次加载约 156k tokens，获 5 条评论。 | **OPEN** |
| **4. webapp-testing** · [PR #1980](https://github.com/anthropics/skills/pull/1980) | 支持 Web 应用测试；提议移除服务器启动脚本中的 `shell=True`，降低命令注入风险。 | 测试辅助工具本身的安全性；另有 [PR #1976](https://github.com/anthropics/skills/pull/1976) 修复表单元素识别。暂无可用讨论热度数据。 | **OPEN** |
| **5. mcp-builder** · [PR #1742](https://github.com/anthropics/skills/pull/1742) | 支持 MCP 开发与连接；适配 `mcp>=2` 的导入名称和自定义 HTTP 请求头配置。 | 上游依赖升级造成的兼容性断裂，关联 [Issue #1668](https://github.com/anthropics/skills/issues/1668)。暂无该 Issue 的评论数据。 | **OPEN** |
| **6. xlsx** · [PR #2019](https://github.com/anthropics/skills/pull/2019) | 处理 Excel 工作簿；修复通过工作表级名称、别名间接引用外部链接时的漏检。 | 复杂表格的外部依赖识别与风险提示，关联 [Issue #2013](https://github.com/anthropics/skills/issues/2013)。 | **OPEN** |
| **7. notion-spec-to-implementation** · [PR #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格转为任务、验收标准和进度跟踪；同一 PR 还提交了简历审计 Skill。 | 代表“规格 → 计划 → 实施”的工作流自动化方向；但不能据现有数据判断社区认可度。 | **OPEN** |
| **8. Pyxel 游戏开发** · [PR #525](https://github.com/anthropics/skills/pull/525) | 支持 Python 复古游戏开发、调试、无界面运行与画面验证。 | 特色是将实现与可验证运行结果结合；3 月创建、11 月仍有更新，但更新不等于评论活跃。 | **OPEN** |

## 2. 社区需求趋势

### ① 安全治理与可信分发：讨论最集中的议题
[Issue #492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论**居所示 Issues 首位，关注社区 Skill 使用 `anthropic/` 命名空间带来的身份混淆与权限信任风险。另有 [agent-governance 提案 #412](https://github.com/anthropics/skills/issues/412) 探索策略执行、威胁检测与审计。

**需求方向：**来源标识、官方与社区内容区分、权限边界，以及 Agent 治理类 Skills；不仅是增加新的业务功能。

### ② 团队共享与工作流复用：明确的协作需求
[Issue #228](https://github.com/anthropics/skills/issues/228) 获 **17 条评论、8 个赞**，希望在 Claude.ai 内实现组织级 Skill 共享，替代手工下载、传文件和逐人上传。

**需求方向：**团队 Skill 库与便捷分发。它属于平台协作能力，而非新增 Skill 本身；业务流程自动化的提交实例则是 [Notion 规格转实施 PR #1245](https://github.com/anthropics/skills/pull/1245)。

### ③ 触发评估与质量门禁：从“会写 Skill”转向“证明有效”
[Issue #556](https://github.com/anthropics/skills/issues/556) 和 [Issue #1352](https://github.com/anthropics/skills/issues/1352) 集中反映评估失真；[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385) 获 **8 条评论**，提出任务前校准、对抗审查和交付验证。

**需求方向：**可靠触发测试、审查与交付验证。现有数据不足以将“代码审查”或“测试生成”单独认定为最热门的新 Skill 类别。

### ④ 上下文效率与长期记忆：避免 Skill 成为负担
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 获 **10 条评论**，探索紧凑表示 Agent 状态；[Issue #1487](https://github.com/anthropics/skills/issues/1487) 关注过量内容加载，[Issue #189](https://github.com/anthropics/skills/issues/189) 则以 **9 个赞**反映重复安装造成的上下文冗余。

**需求方向：**紧凑记忆、按需加载与安装去重。

### ⑤ 文档生产进入精细化质量阶段
[DOCX 无效 XML 问题 #2018](https://github.com/anthropics/skills/issues/2018)、[修订清除验证 PR #1792](https://github.com/anthropics/skills/pull/1792) 和 [排版质量 Skill PR #514](https://github.com/anthropics/skills/pull/514) 指向同一方向：文档不仅要生成，还要结构有效、修改可靠、排版可交付。

## 3. 高潜力待合并 Skills

**无法确认哪些 PR“评论活跃”或“近期会合并”**；以下是结合关联讨论、修复价值及最近更新时间筛出的优先跟踪项，而非合并预测。

| 待跟踪 PR | 入选理由 | 最近更新 |
|---|---|---|
| [skill-creator #1298](https://github.com/anthropics/skills/pull/1298) | 对应讨论较多的触发评估可靠性问题，影响 Skill 优化结果是否可信。 | 09-16 |
| [skill-creator #1681](https://github.com/anthropics/skills/pull/1681) | 修复打包脚本独立执行失败，直接影响作者提交与分发流程；是所示 PR 中最近更新的一项。 | 11-19 |
| [claude-api #1950](https://github.com/anthropics/skills/pull/1950) | 针对 SDK 已变化的行为修正文档，范围明确、时效性较强。 | 11-10 |
| [docx #1792](https://github.com/anthropics/skills/pull/1792) | 解决“失败却报成功”的交付风险，并加入输出验证。 | 11-01 |
| [webapp-testing #1980](https://github.com/anthropics/skills/pull/1980) | 涉及命令注入风险，值得优先审查；实际修复效果仍需代码评审确认。 | 11-01 |
| [Pyxel #525](https://github.com/anthropics/skills/pull/525) | 新增领域 Skill，包含运行与验证路径，且长期开放后仍有更新。 | 11-01 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能用的提示与脚本集合”升级为“来源可信、触发可靠、上下文可控、结果可验证，并能团队复用”的工程化能力。**代表信号见[可信分发 #492](https://github.com/anthropics/skills/issues/492)、[评估可靠性 #556](https://github.com/anthropics/skills/issues/556)与[组织共享 #228](https://github.com/anthropics/skills/issues/228)。

---

# Claude Code 社区动态日报｜2026-11-30

> 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)。统计窗口内有 50 条 Issue 更新，本文基于提供的 30 条记录分析；无新 Release、无 PR 更新。以下问题均为用户报告，不代表官方已确认。

## 1. 今日速览

今日关注点集中在 **Windows 稳定性、沙箱兼容性与 Agent 操作安全**：社区报告了运行时崩溃、浏览器在沙箱内启动失败，以及选错设备后造成数据损失等问题。多会话与自动化工作流也暴露出信任继承、权限等待不可见和定时任务认证受阻等摩擦。

讨论热度整体较低：展示的 Issue 最高仅 2 条评论，均为 0 👍，因此下文按潜在影响与报告的具体程度筛选，而非将其视为已形成社区共识的热点。

## 2. 社区热点 Issues

### 1. Agent 选错配对 iPhone，用户报告数据损失
**[#113047](https://github.com/anthropics/claude-code/issues/113047)** · macOS · OPEN

- **问题**：目标 iPhone 离线时，模型选择了另一台已配对设备进行备份，随后建议的删除操作导致用户应用数据丢失。
- **为什么重要**：涉及设备身份校验与破坏性操作边界。目标不可用时，应停止并确认，而非自行替换操作对象。
- **社区反应**：0 评论、0 👍；后果严重，但尚无进一步讨论或确认。

### 2. Windows 2.1.332 会话中途发生 Bun/JSC 崩溃
**[#113032](https://github.com/anthropics/claude-code/issues/113032)** · Windows · OPEN

- **问题**：报告称 Bun 1.4.6 在 JavaScriptCore 正则解析路径触发 `Illegal instruction`，一天内跨两个会话发生 5 次。
- **为什么重要**：直接影响长任务连续性；报告包含具体版本、堆栈位置和重复发生记录，便于后续定位。
- **社区反应**：0 评论、0 👍。另有 [#113031](https://github.com/anthropics/claude-code/issues/113031) 报告旧版本空闲时崩溃，但不能据此认定两者同源。

### 3. Linux 托管沙箱配置“显示已加载、实际未生效”
**[#113017](https://github.com/anthropics/claude-code/issues/113017)** · Linux · OPEN · `has repro`

- **问题**：`sandbox.excludedCommands` 在 `/sandbox` 中可见，但据报未实际应用；CLI 与 Remote-SSH 下的 VS Code 扩展均受影响。
- **为什么重要**：企业托管配置需要可预测、可验证的执行行为；显示状态与实际行为不一致，会增加排障和策略管理成本。
- **社区反应**：1 条评论、0 👍，已标记可复现；当前材料未提供评论内容或修复结论。

### 4. macOS 沙箱内 Chrome/Chromium 启动即崩溃
**[#113048](https://github.com/anthropics/claude-code/issues/113048)** · macOS · OPEN · `has repro`

- **问题**：报告将崩溃指向 `sysctl-read` 允许列表缺少 `kern.hv_vmm_present`。
- **为什么重要**：可能阻断浏览器自动化、页面验证及依赖 Chrome for Testing 的工作流。
- **社区反应**：0 评论、0 👍；已有复现标记，仍待验证修复。

### 5. Code Mode 超时结果与后台执行状态不一致
**[#113043](https://github.com/anthropics/claude-code/issues/113043)** · macOS · OPEN

- **问题**：实验性 Code Mode 中，用户认为 REPL 工具说明不利于模型检查中间结果；另报告 `$` 命令超时后返回 `exitCode: null`，脚本却继续执行。
- **为什么重要**：调用超时与进程停止不是同一状态，若模型误判，可能重复执行命令或错误判断任务完成。
- **社区反应**：1 条评论、0 👍；影响范围目前限于报告所述实验环境。

### 6. Windows 定时任务遭可信设备认证拦截
**[#113023](https://github.com/anthropics/claude-code/issues/113023)** · Windows Desktop · OPEN

- **问题**：启用“Require trusted devices”后，计划任务通过 `RemoteTrigger` 运行 routine，返回 HTTP 403：`elevated session requires a trusted device`。
- **为什么重要**：暴露无人值守自动化与设备信任机制之间的衔接问题，可能阻断定时工作流。
- **社区反应**：1 条评论、0 👍，暂无所提供的解决方案。

### 7. Windows 日语输入法确认转换时误发消息
**[#113046](https://github.com/anthropics/claude-code/issues/113046)** · Windows Desktop · OPEN

- **问题**：在 Code 标签页使用 Microsoft 日语 IME，按 Enter 确认汉字转换时，消息被提前发送。
- **为什么重要**：破坏基础输入体验，可能将未完成的提示词提交给 Agent；属于本地化支持中的关键交互缺陷。
- **社区反应**：2 条评论、0 👍，是展示记录中评论最多的 Issue。

### 8. Windows Agent view 光标闪烁被报告为回归
**[#113049](https://github.com/anthropics/claude-code/issues/113049)** · Windows · OPEN · `regression`

- **问题**：通过 `claude agents` 附着的会话出现持续光标闪烁，报告称约每秒 60 次全量重绘；普通前台会话无此现象。
- **为什么重要**：影响多 Agent 会话的可用性。报告将其关联到此前已修复的问题，值得纳入回归验证。
- **社区反应**：0 评论、0 👍；尚无独立复现反馈。

### 9. 加载 Chrome 延迟工具后，提示词缓存频繁重写
**[#113029](https://github.com/anthropics/claude-code/issues/113029)** · Windows · OPEN

- **问题**：用户记录中，加载 `mcp__claude-in-chrome__*` 后，48 次调用有 25 次重写超过一半上下文；内置延迟工具对照为 49 次中 0 次。
- **为什么重要**：若得到验证，可能影响长上下文浏览器工作流的缓存效率与成本。
- **社区反应**：0 评论、0 👍；数据来自单个报告，不能外推为整体发生率。

### 10. 子会话未继承父会话的仓库信任
**[#113044](https://github.com/anthropics/claude-code/issues/113044)** · macOS Desktop · OPEN · 功能请求

- **需求**：由可信父会话通过 `start_session` 启动的子会话，应能继承仓库信任；目前工具权限可传递，仓库信任却仍需确认。
- **为什么重要**：直接影响并行 Agent 的自动化程度，也要求产品明确区分“工具权限”与“仓库信任”的安全边界。
- **社区反应**：0 评论、0 👍，尚未形成讨论共识。

## 3. 重要 PR 进展

本统计窗口内 **无 PR 更新**，因此没有可列出的 10 个重要 PR，也无法据此判断上述问题是否已有修复进入审查。

追踪入口：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)。

## 4. 功能需求趋势

以下为展示样本中的需求方向，不代表全部 50 条 Issue 的完整排名。

| 方向 | 需求信号与分析 | 相关 Issue |
|---|---|---|
| **多会话协作与权限可见性** | 子会话信任确认、隐蔽的授权等待成为自动化阻塞点；用户需要明确知道哪个 Agent 正在等待什么。 | [#113044](https://github.com/anthropics/claude-code/issues/113044)、[#113022](https://github.com/anthropics/claude-code/issues/113022) |
| **定时任务形成交互闭环** | 不仅要求任务能触发，也希望运行结果回到触发它的原会话，减少上下文分散。 | [#113035](https://github.com/anthropics/claude-code/issues/113035)、[#113023](https://github.com/anthropics/claude-code/issues/113023) |
| **连接器账户与跨产品权限管理** | 用户需要切换已连接服务的登录账户，并理解 Team 方案下 Chat/Cowork 与 Code 的仓库访问差异。 | [#113042](https://github.com/anthropics/claude-code/issues/113042)、[#113039](https://github.com/anthropics/claude-code/issues/113039) |
| **Remote Control 会话生命周期管理** | 会话断连后的恢复，以及离线会话的官方归档方式，成为远程使用体验的缺口。 | [#113033](https://github.com/anthropics/claude-code/issues/113033)、[#113026](https://github.com/anthropics/claude-code/issues/113026) |
| **IDE 内浏览器集成** | 希望 Claude 能访问 VS Code 集成的 Simple Browser，缩短编码与页面验证之间的切换路径。 | [#113037](https://github.com/anthropics/claude-code/issues/113037) |
| **跨会话记忆与快速反馈** | 有用户提出自动学习重复约定、提供逐回复反馈入口；该请求已关闭，材料未说明原因。 | [#113025](https://github.com/anthropics/claude-code/issues/113025) |

## 5. 开发者关注点

- **破坏性操作必须有可核验的前置条件。** 设备目标、备份有效性、凭据恢复路径应在删除前确认。今日两份报告分别涉及设备数据丢失和删除凭据后失去访问能力。  
  相关：[#113047](https://github.com/anthropics/claude-code/issues/113047)、[#113036](https://github.com/anthropics/claude-code/issues/113036)。

- **长任务需要清晰的运行与等待状态。** 权限等待不可见、命令超时后仍运行、运行时崩溃，都会让开发者难以判断任务是否仍在推进。  
  相关：[#113022](https://github.com/anthropics/claude-code/issues/113022)、[#113043](https://github.com/anthropics/claude-code/issues/113043)、[#113032](https://github.com/anthropics/claude-code/issues/113032)。

- **配置与热更新必须反映真实生效状态。** 沙箱设置显示但不应用、插件同步移动后仍使用旧路径，都增加了“看似配置正确却无法工作”的排障成本。  
  相关：[#113017](https://github.com/anthropics/claude-code/issues/113017)、[#113040](https://github.com/anthropics/claude-code/issues/113040)。

- **平台原生交互仍需持续打磨。** Windows IME、Agent view 重绘，以及 macOS 按词删除行为，虽不是新能力，却直接影响高频开发体验。  
  相关：[#113046](https://github.com/anthropics/claude-code/issues/113046)、[#113049](https://github.com/anthropics/claude-code/issues/113049)、[#113027](https://github.com/anthropics/claude-code/issues/113027)。

**今日判断：** 从展示样本看，值得优先跟踪的是现有 Agent 工作流的安全性、可观测性和跨平台可靠性，而非新增功能数量。由于互动量有限，后续应关注官方分诊、独立复现与修复进展。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-11-30｜数据源：[openai/codex](https://github.com/openai/codex)**

## 1. 今日速览

社区反馈主要集中在 **连接与容量错误、额度状态不一致，以及长任务的可靠性和消耗控制**；安全检查疑似误判也出现在桌面端、CLI 和扩展相关报告中。代码侧，9 条更新的 PR 聚焦 TUI 配置加载、Git diff 完整性及基础设施测试；过去 24 小时无新 Release，尚不能将这些改动视为已发布修复。

> **统计口径：**数据列出 50 条更新的 Issues，但仅提供高评论样本，以下分析基于可见内容。9 条 PR 均标为 `CLOSED`，未提供合并状态；评论数为快照累计值，不代表当天新增评论。

## 2. 社区热点 Issues

### 1. Windows 桌面端持续容量错误，重试等待超过 5 分钟
**[#64618](https://github.com/openai/codex/issues/64618)｜OPEN｜5 条评论**

- **问题：**用户称 Plus 配额仍可用，却持续收到容量错误及服务端指定的 329–359 秒重试延迟，并通过原生 HTTP/SSE 复现。
- **重要性：**报告包含跨客户端验证线索，排查不应仅局限于桌面 UI；也需要区分“剩余额度”与“服务容量”。
- **社区反应：**可见样本中评论最多，但尚无已确认根因或修复信息。

### 2. 长任务反复压缩上下文、重复命令并消耗额度
**[#64647](https://github.com/openai/codex/issues/64647)｜OPEN｜2 条评论**

- **问题：**Windows Desktop 用户反馈长时间运行时反复压缩上下文，并循环执行相同命令。
- **重要性：**同时影响任务推进、结果质量和使用成本，是长任务可控性的关键风险。
- **社区反应：**已有少量讨论；摘要未显示官方确认或可用解决方案。

### 3. 重连过程中被报告消耗 70%–100% 周额度
**[#64648](https://github.com/openai/codex/issues/64648)｜OPEN｜1 条评论**

- **问题：**用户称 6.0 Astra 在尝试重连时消耗大量周额度。
- **重要性：**如果得到证实，意味着失败重试不仅造成等待，还可能影响后续可用预算，需要结合服务端计量记录核验。
- **社区反应：**目前讨论有限，消耗比例属于提交者报告，不能据此判断普遍影响范围。

### 4. 同一工作区在 macOS 与 Linux 显示不同周额度
**[#64657](https://github.com/openai/codex/issues/64657)｜OPEN｜1 条评论**

- **问题：**同一 Pro 500 工作区跨平台额度不一致；报告涉及多个 CLI 版本。
- **重要性：**影响本地开发与远程 Linux 环境切换时的预算判断，值得检查工作区识别、额度同步及客户端展示。
- **社区反应：**尚未形成广泛讨论，但报告提供了跨平台对照信息。

### 5. 额度重置后仍被限流
**[#64609](https://github.com/openai/codex/issues/64609)｜OPEN｜1 条评论**

- **问题：**CLI 0.172.0 用户称周额度显示剩余 100%，却仍无法恢复使用。
- **重要性：**暴露额度展示与实际请求准入之间可能存在不一致，直接影响重置后的任务安排。
- **社区反应：**当前为少量反馈，不能据此确认全局额度故障。

### 6. 防御性本地代码审查被安全分类器拦截
**[#64654](https://github.com/openai/codex/issues/64654)｜OPEN｜1 条评论**

- **问题：**提交者认为正常的本地防御性代码审查被错误赋予高安全风险评分。
- **重要性：**同类疑似误判还出现在其他调试与项目开发报告中，影响合法开发工作流的连续性。
- **社区反应：**单条讨论不多，但跨场景重复反馈值得关注；是否误判仍需具体审查。

### 7. `codex exec --json` 中断事件缺少完成通知
**[#64610](https://github.com/openai/codex/issues/64610)｜OPEN｜2 条评论**

- **问题：**源码分析指出：协作工具调用以 `Interrupted` 结束时，可能未产生对应的 `item.completed` 事件。
- **重要性：**依赖 JSONL 事件维护任务状态的集成方，可能因此一直保留“运行中”条目，影响编排和监控。
- **社区反应：**报告给出了明确的事件生命周期线索，但仍应区分源码发现与运行时验证。

### 8. Dot 到 Codex 的任务交接被报告出现回归
**[#64621](https://github.com/openai/codex/issues/64621)｜OPEN｜2 条评论**

- **问题：**用户反馈 11 月 26 日更新后，任务目的地错误、交接单向化，以及主动协作能力减弱。
- **重要性：**反映跨产品工作流不仅需要“能发起任务”，还需要明确路由、回传结果和持续上下文。
- **社区反应：**已有少量讨论；目前属于用户观察，尚无版本回归结论。

### 9. 侧边栏混合个人与 Business 会话
**[#64630](https://github.com/openai/codex/issues/64630)｜OPEN｜3 条评论**

- **问题：**Windows 应用侧边栏被报告混合个人与企业聊天，部分会话只能通过搜索打开。
- **重要性：**影响工作区边界和会话可发现性；现有信息**不足以认定存在跨权限数据泄露**。
- **社区反应：**在可见样本中讨论量较高，提交者提供了桌面端与 Web/Classic 的对照。

### 10. 用户请求暂缓退役 5.6 系列模型
**[#64652](https://github.com/openai/codex/issues/64652)｜OPEN｜1 条评论｜👍 1**

- **需求：**提交者认为 5.6 系列在数学和项目开发中更稳定，希望在 6.1/6.2 的问题改善前保留旧模型。
- **重要性：**体现用户对模型选择权、行为稳定性和迁移缓冲期的需求，而非只追求新模型。
- **社区反应：**目前仅少量互动，不能代表整体用户偏好，也不构成官方退役计划的证据。

## 3. 重要 PR 进展

**数据仅提供 9 条 PR，因此全部列出，不补造第 10 条。以下均为 `CLOSED`，是否合并、何时发布尚不明确。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#64650](https://github.com/openai/codex/pull/64650) | 从配置层加载 TUI 客户端偏好，移除由核心 `Config` 转换为 `LocalSettings` 的路径 | 让偏好来源更明确，减少测试掩盖真实加载行为的可能 |
| [#64645](https://github.com/openai/codex/pull/64645) | 从有效配置层重新加载 TUI 偏好，同时保留当前 transcript 与 alternate-screen 模式 | 改善配置重载时的行为一致性 |
| [#64643](https://github.com/openai/codex/pull/64643) | 将本地 TUI 设置贯穿启动草稿、引导、会话选择器和应用启动 | 减少恢复、分叉和取消选择等路径中的设置偏差 |
| [#64641](https://github.com/openai/codex/pull/64641) | 基于最终内存配置层构建启动偏好，并补充一致性测试 | 对齐启动阶段与最终配置的解析结果 |
| [#64629](https://github.com/openai/codex/pull/64629) | 文件夹信任提示中，`Ctrl+C` 退出启动，`Esc` 返回 Agent Command Center | 明确“退出”与“返回”的交互语义 |
| [#64616](https://github.com/openai/codex/pull/64616) | 修复 TUI Git diff 对未跟踪文件的处理，采用 NUL 分隔路径 | 降低特殊文件名、首尾空白及文件消失时的漏报风险 |
| [#64651](https://github.com/openai/codex/pull/64651) | 为线程存储增加 `ThreadStore::read_session_meta` | 只需会话元数据时，可避免加载完整 rollout 历史 |
| [#64653](https://github.com/openai/codex/pull/64653) | 使用 mock origin 验证 Guardian 网络审批，并显式经过受管代理 | 避免 loopback 的 `NO_PROXY` 行为削弱测试有效性 |
| [#64659](https://github.com/openai/codex/pull/64659) | 将 `RUSTSEC-2026-0620` 加入审计忽略列表，并说明复评条件 | PR 理由是受影响 AVX-512 后端需要 nightly，而发布构建使用 stable；这是风险适用性例外，并非漏洞修复 |

## 4. 功能需求趋势

- **自动化需要“暂停并确认停止”。** 用户希望暂停计划提交后，还能确认此前接受的线程任务已经结束，即原子化 Pause + Drain，而非仅停止后续调度。[#64612](https://github.com/openai/codex/issues/64612)
- **跨产品上下文需要授权式互通。** 有用户希望按日期或主题，显式授权 Codex 读取自己的 Dot 对话历史，减少手工搬运上下文。[#64608](https://github.com/openai/codex/issues/64608)
- **额度恢复应自动化且可解释。** 除显示剩余额度外，用户还需要知道为何被阻断，以及额度重置后子代理能否自动继续。[#64623](https://github.com/openai/codex/issues/64623)、[#64609](https://github.com/openai/codex/issues/64609)
- **模型迭代需要稳定性与选择权。** 可见反馈更关心指令遵循、结果质量和单位任务消耗，而非单纯增加新模型。[#64652](https://github.com/openai/codex/issues/64652)、[#64646](https://github.com/openai/codex/issues/64646)
- **桌面自动化需要端到端可操作性。** Computer Use 的窗口发现、输入和提交环节都有报告，说明“识别到应用”并不等于能完成实际工作流。[#64606](https://github.com/openai/codex/issues/64606)、[#64649](https://github.com/openai/codex/issues/64649)

## 5. 开发者关注点

1. **长任务缺乏清晰的失败边界。** 重连、重复执行和上下文压缩循环，会让开发者难以判断应继续等待还是终止任务；建议重点观察重试次数、实际进展与额度消耗的关联。[#64647](https://github.com/openai/codex/issues/64647)、[#64648](https://github.com/openai/codex/issues/64648)

2. **安全拦截需要更明确的解释与申诉路径。** 多条报告涉及自有项目、离线调试或防御性审查，痛点不仅是被阻断，也包括难以判断触发原因及恢复方式。[#64631](https://github.com/openai/codex/issues/64631)、[#64636](https://github.com/openai/codex/issues/64636)

3. **反馈通道本身也需要可靠。** Windows 用户报告反馈窗口无法打开，或上传因不受信任根证书失败，可能增加故障诊断成本。[#64644](https://github.com/openai/codex/issues/64644)、[#64642](https://github.com/openai/codex/issues/64642)

4. **集成方需要完整、可终结的状态协议。** 对 CLI 自动化而言，取消和中断也必须有明确终态，否则外围系统难以可靠回收任务状态。[#64610](https://github.com/openai/codex/issues/64610)

**今日判断：**可见反馈的核心诉求是提升可靠性和可控性，而非单纯扩展能力。后续最值得跟踪的是：容量错误与额度异常是否获得统一解释、疑似安全误判是否有明确处理结果，以及 TUI 改动是否确认合并并进入正式版本。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-11-30

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)，统计范围为所提供的过去 24 小时更新记录。

## 1. 今日速览

今日最紧迫的事件是 **Nightly 发布失败，被标记为 P0**；同期社区集中反馈了 MCP 数据保真、无头模式错误状态识别，以及上下文压缩可能破坏缓存等问题。10 个更新中的 PR 均仍处于 Open 状态，涵盖 MCP 修复、媒体请求取消、npm 12 构建兼容，以及通过斜杠命令手动激活技能等方向；**过去 24 小时无新 Release**。

## 2. 社区热点 Issues

以下按潜在影响与开发者相关性筛选，非按热度排名。所列 Issue 均为 Open；除发布故障外，均标记为 `status/need-triage`，所有条目 👍 均为 0。

| Issue | 核心问题与关注价值 | 社区反应及进展 |
|---|---|---|
| **[ #30541 Nightly 发布失败](https://github.com/google-gemini/gemini-cli/issues/30541)** | `v0.73.0-nightly.20261130.g60f8082b1` 发布工作流失败，直接影响夜间版本交付。当前摘要未提供失败根因。 | 机器人创建，标记 **P0 / release-failure**；0 条评论，尚无恢复信息。 |
| **[#30534 后台技能提取写入缺少审核关卡](https://github.com/google-gemini/gemini-cli/issues/30534)** | 报告指出，直接写入 skills 目录的终态与 `.inbox` 路径的审核机制存在差异，值得检查自动化写入与审批边界。 | 3 条评论，为本批 Issue 中最多。**仅为代码层面观察，未动态复现，也未声称存在可利用漏洞。** |
| **[#30537 上下文压缩可能破坏隐式缓存](https://github.com/google-gemini/gemini-cli/issues/30537)** | `collapseOlderFunctionResponses` 被报告会改写已发送的工具输出，并再次压缩自身产物，改变请求前缀、降低缓存命中。潜在影响包括延迟与 Token 成本。 | 2 条评论；所给 PR 列表中未见直接对应修复。 |
| **[#30546 MCP 内嵌文本资源丢失来源信息](https://github.com/google-gemini/gemini-cli/issues/30546)** | `transformResourceBlock` 丢弃 `resource.uri` 和 `resource.mimeType`，可能使模型失去资源来源、类型等上下文。 | 2 条评论；已有修复提案 [PR #30550](https://github.com/google-gemini/gemini-cli/pull/30550)，尚未合并。 |
| **[#30545 MCP 忽略 structuredContent](https://github.com/google-gemini/gemini-cli/issues/30545)** | MCP 结果转换仅检查 `content`，忽略结构化内容；当 `content` 缺省时还可能返回解析错误，影响结构化工具结果的兼容性。 | 1 条评论；所给 PR 列表中未见直接对应修复。 |
| **[#30540 MCP 环境变量与请求头展开截断 `$` 值](https://github.com/google-gemini/gemini-cli/issues/30540)** | 环境变量值被二次展开，含 `$` 的值可能被截断。数据库连接串等配置可能因此失效，且故障不易从配置表面发现。 | 2 条评论；仍待分诊。 |
| **[#30542 Shell 超时被报告为成功](https://github.com/google-gemini/gemini-cli/issues/30542)** | 命令超时后未设置相应错误字段，导致 `stream-json` 的 `tool_result` 状态为 `success`，可能误导自动化流程继续执行。 | 1 条评论；报告涉及 `0.71.1`，并称已检查 main。 |
| **[#30543 信号终止未被标为错误](https://github.com/google-gemini/gemini-cli/issues/30543)** | 当进程被 `SIGTERM`、`SIGKILL` 等终止且 `exitCode` 为 `null` 时，未设置 `data.isError`。与超时问题共同暴露了执行结果分类缺口。 | 1 条评论；所给 PR 列表中未见直接对应修复。 |
| **[#30547 stream-json 缺少结构化生命周期事件](https://github.com/google-gemini/gemini-cli/issues/30547)** | 希望为上下文压缩、Hooks、策略拒绝等过程提供结构化事件，便于无头运行的监控、调试和系统集成。 | 1 条评论；属于功能请求，尚非已实现能力。 |
| **[#30525 npm 12 下 npm ci 失败](https://github.com/google-gemini/gemini-cli/issues/30525)** | 新克隆仓库在 npm 12.0.2 下出现 `EALLOWREMOTE`，阻碍本地开发与 CI 初始化。 | 2 条评论；已有 [PR #30526](https://github.com/google-gemini/gemini-cli/pull/30526) 提议调整 `.npmrc`。 |

## 3. 重要 PR 进展

**以下 10 个 PR 均为 Open，不能视为已合并或已发布。** 数据中的评论字段为 `undefined`，不据此判断讨论热度。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#30550 保留 MCP 文本资源来源信息](https://github.com/google-gemini/gemini-cli/pull/30550)** | 为内嵌文本资源补充包含 URI、MIME 类型的轻量来源头，修复 #30546。 | 改善模型接收资源时的来源可追溯性。 |
| **[#30539 补齐 Hooks 决策值文档](https://github.com/google-gemini/gemini-cli/pull/30539)** | 在 Hooks 参考文档中补充 `ask`、`approve`，与现有类型定义对齐。 | 减少 Hooks 集成者因文档不完整造成的配置误解；并非新增决策能力。 |
| **[#30538 支持符号链接形式的 Agent 文件](https://github.com/google-gemini/gemini-cli/pull/30538)** | 加载 `~/.gemini/agents/` 下指向普通文件的 `.md` 符号链接。 | 方便跨项目共享 Agent 定义和集中管理配置。 |
| **[#30535 通过 /skill-name 手动激活技能](https://github.com/google-gemini/gemini-cli/pull/30535)** | 提议支持 `/<skill-name>`、`/<skill-name> <task>`，并涉及非交互模式支持。 | 让技能调用更显式、可控，减少完全依赖自动选择的不确定性。 |
| **[#30533 随当前轮次取消媒体 Token 计数](https://github.com/google-gemini/gemini-cli/pull/30533)** | 将轮次取消信号传递给内容生成器及 Code Assist HTTP 请求，修复 #30532。 | 避免用户取消后仍需等待计数请求结束，改善交互响应。 |
| **[#30529 修正不活跃指派清理工作流](https://github.com/google-gemini/gemini-cli/pull/30529)** | 修复工作流对关联 PR 的识别，避免已有活跃 PR 的贡献者在 7 天后被错误取消指派。 | 改善贡献协作流程，减少误清理。 |
| **[#30528 修正项目本地安装识别](https://github.com/google-gemini/gemini-cli/pull/30528)** | 修复从项目子目录或 monorepo workspace 启动时，本地安装被误判为全局 npm 安装的问题。 | 提高复杂仓库布局下安装信息判断的准确性。 |
| **[#30527 改善无头 MCP 诊断](https://github.com/google-gemini/gemini-cli/pull/30527)** | 传递底层错误，避免非交互模式下错误建议运行交互命令 `/mcp list`。 | 提升 CI、脚本运行中的故障定位效率。 |
| **[#30526 兼容 npm 12 的远程 tarball 策略](https://github.com/google-gemini/gemini-cli/pull/30526)** | 提议在 `.npmrc` 设置 `allow-remote=all`，解决锁文件中远程 tarball 被拒绝的问题。 | 解除 `npm ci` 阻塞；评审时也应关注该配置放宽的下载范围。 |
| **[#30524 将 MCP 服务指令保留在 Tier 1](https://github.com/google-gemini/gemini-cli/pull/30524)** | 将 `initialize.instructions` 保留在 `systemInstruction`，而非拼接到 Tier 2 `projectMemory`。 | 旨在确保交互模式能接收服务指令，并保持异步 MCP 启动、刷新等场景的一致性。 |

## 4. 功能需求趋势

### ① 无头模式需要更完整的“机器可读契约”
需求不止是输出 JSON，还包括正确的失败状态、过程事件和输出元数据。除超时、信号终止问题外，社区还提出了 [stdout/stderr 分离 #30549](https://github.com/google-gemini/gemini-cli/issues/30549)、[截断元数据 #30548](https://github.com/google-gemini/gemini-cli/issues/30548)，以及[后台命令隐藏初始输出、返回 TUI 专用提示 #30544](https://github.com/google-gemini/gemini-cli/issues/30544)。

**趋势判断：** CLI 作为自动化组件的可观测性与结果可靠性，是本批反馈最集中的方向。不过，多条相关报告来自同一作者，不宜等同于广泛社区共识。

### ② MCP 集成重心转向数据保真与配置可靠性
[资源来源丢失 #30546](https://github.com/google-gemini/gemini-cli/issues/30546)、[结构化内容被忽略 #30545](https://github.com/google-gemini/gemini-cli/issues/30545)、[变量展开异常 #30540](https://github.com/google-gemini/gemini-cli/issues/30540) 表明，关注点已深入到协议字段转换及配置边界，而不只是服务能否连接。

### ③ 性能与成本反馈需要分层诊断
[缓存失效报告 #30537](https://github.com/google-gemini/gemini-cli/issues/30537) 指向客户端上下文处理；[周配额快速耗尽反馈 #30531](https://github.com/google-gemini/gemini-cli/issues/30531) 则描述 Google AI Pro 在 **Antigravity** 中的使用体验。两者不能直接建立因果关系，后者也不能据此认定为 Gemini CLI 缺陷。

### ④ 用户希望自动化既可取消，也有明确审批边界
[媒体计数取消不生效 #30532](https://github.com/google-gemini/gemini-cli/issues/30532) 与[技能目录写入审核问题 #30534](https://github.com/google-gemini/gemini-cli/issues/30534) 分别指向执行中止和权限控制：自动化能力增强后，用户仍需要可靠的停止与审核机制。

## 5. 开发者关注点

- **不要仅凭 `success` 判断命令成功。** 无头集成应重点回归超时与信号终止场景，跟踪 [#30542](https://github.com/google-gemini/gemini-cli/issues/30542)、[#30543](https://github.com/google-gemini/gemini-cli/issues/30543)。
- **验证 MCP 数据是否完整到达模型。** 特别关注仅返回 `structuredContent` 的工具、内嵌文本资源，以及含 `$` 的配置值，参见 [#30545](https://github.com/google-gemini/gemini-cli/issues/30545)、[#30546](https://github.com/google-gemini/gemini-cli/issues/30546)、[#30540](https://github.com/google-gemini/gemini-cli/issues/30540)。
- **长会话性能应同时观察缓存指标。** 若工具调用密集时延迟或成本异常，可将缓存命中变化纳入排查，但当前报告仍待确认：[ #30537](https://github.com/google-gemini/gemini-cli/issues/30537)。
- **源码开发与 Nightly 使用者优先检查交付链路。** npm 12 初始化故障与 Nightly 发布失败是两个独立问题，分别跟踪 [#30525](https://github.com/google-gemini/gemini-cli/issues/30525)、[#30541](https://github.com/google-gemini/gemini-cli/issues/30541)。

**今日结论：** 本批动态的主线不是新模型或 IDE 集成，而是让 Gemini CLI 在 MCP、多工具调用及无头自动化场景下更可靠、更可诊断、更可控。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-11-30**  
**项目：[github/copilot-cli](https://github.com/github/copilot-cli)**

## 1. 今日速览
今日提供的数据包含 4 条更新的 Issue，无新版本发布，也无 PR 更新。主要关注点是**权限与安全限制的一致性**，另有 BYOK 自定义模型的上下文估算、Windows 会话稳定性问题；这些均为用户报告，尚不能视为已确认缺陷。

> 数据范围说明：以下仅分析所提供的 4 条 Issue，不补足至 10 条；目前累计仅 1 条评论、无点赞，不宜将其解读为已形成广泛社区共识。

## 2. 社区热点 Issues

### ① 权限限制在不同执行路径下可能不一致
**[#5614 — Deny rules、工作目录边界与 plan mode 的覆盖范围](https://github.com/github/copilot-cli/issues/5614)**  
- **问题**：报告称，`--deny-tool`、`--deny-url`、工作目录边界和 plan mode 对直接操作有效，但通过 hook allow、MCP 工具、shell、链接替换或重定向等路径执行时，可能未施加同等限制。
- **为什么重要**：涉及用户对工具权限与执行边界的信任。如果限制仅覆盖部分路径，开发者便不能仅凭配置推定操作已被全面阻止。
- **社区反应**：Open，标记 `triage:needs-human`；1 条评论、0 个赞，是本批数据中唯一有评论的条目，仍需人工核实。

### ② SDK 会话配置与阻断 hook 的失效处理受到质疑
**[#5615 — `sandbox`、`disabledSkills` 与 `preToolUse` 行为](https://github.com/github/copilot-cli/issues/5615)**  
- **问题**：报告称，SDK 会话未应用 `~/.copilot/settings.json` 中的 `sandbox`、`disabledSkills`，运行中修改配置也未生效；用于阻断操作的 `preToolUse` hook 在超时或输出异常时可能放行调用。
- **为什么重要**：影响 SDK 集成的权限一致性，以及自动化流程能否依赖 hook 作为防护。尤其需要明确失败时是默认拒绝还是默认放行。
- **社区反应**：Open，归类于 permissions、plugins、configuration；0 条评论、0 个赞。与 #5614 来自同一作者，应视为相关问题线索，而非多个独立用户的交叉验证。

### ③ BYOK 自定义模型可能低估上下文占用
**[#5618 — Tokenizer 估算偏差导致上下文超限与压缩失败](https://github.com/github/copilot-cli/issues/5618)**  
- **问题**：使用 tokenizer 不同的 OpenAI 兼容 BYOK 模型时，上下文估算可能明显偏低；界面仍显示剩余空间，但普通请求乃至上下文压缩请求已经超过提供方限制。
- **为什么重要**：模型 API 兼容并不意味着 token 计数兼容。该问题可能影响长会话可靠性，也可能使本应用于释放上下文的压缩步骤无法完成。
- **社区反应**：Open，标记 `triage`；0 条评论、0 个赞，尚无讨论反馈。

### ④ Windows 调整聊天区域大小可能关闭会话
**[#5616 — 拖动调整聊天列导致活动会话关闭](https://github.com/github/copilot-cli/issues/5616)**  
- **问题**：报告称，在 Windows 上拖动调整聊天窗口或列宽时，活动聊天会话可能意外关闭。
- **为什么重要**：常规界面操作不应打断会话；若可复现，会直接影响交互连续性和日常使用体验。
- **社区反应**：Open，标记 `triage`；0 条评论、0 个赞，尚待复现与定位。

## 3. 重要 PR 进展
提供的数据中，过去 24 小时**没有 PR 更新**，因此无可列出的功能或修复进展，也无法据此判断上述问题是否已有修复方案。  
[查看项目 Pull Requests](https://github.com/github/copilot-cli/pulls)

## 4. 功能需求趋势

本批反馈以缺陷报告为主，体现的是可靠性改进方向，而非已形成共识的新功能需求：

| 方向 | 反馈信号 | 相关 Issue |
|---|---|---|
| **统一权限与安全边界** | 需要 CLI、SDK、MCP、shell、hook 等执行路径遵循一致的限制语义，并明确配置生效时机与失败策略 | [#5614](https://github.com/github/copilot-cli/issues/5614)、[#5615](https://github.com/github/copilot-cli/issues/5615) |
| **完善自定义模型适配** | BYOK 支持需覆盖 tokenizer 差异、上下文估算与压缩可靠性，而不只是请求协议兼容 | [#5618](https://github.com/github/copilot-cli/issues/5618) |
| **提升跨平台交互稳定性** | Windows 窗口布局操作需要保持活动会话连续 | [#5616](https://github.com/github/copilot-cli/issues/5616) |

## 5. 开发者关注点
- **配置是否真正生效**：权限规则的实际覆盖范围、SDK 与 CLI 的行为差异、运行中修改配置的生效时机，都需要清晰且可验证的说明。[#5614](https://github.com/github/copilot-cli/issues/5614) · [#5615](https://github.com/github/copilot-cli/issues/5615)
- **防护机制失败时如何处理**：依赖 `preToolUse` 做阻断的集成，应重点验证超时和异常输出场景，避免未经验证便将 hook 当作可靠安全边界。[#5615](https://github.com/github/copilot-cli/issues/5615)
- **上下文余量是否可信**：自定义模型用户需要准确的 token 估算，以及在接近提供方限制时仍可工作的压缩机制。[#5618](https://github.com/github/copilot-cli/issues/5618)
- **基本操作是否打断工作流**：窗口调整不应导致活动会话关闭，Windows 用户尤其需要关注该问题的复现与后续修复。[#5616](https://github.com/github/copilot-cli/issues/5616)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-11-30

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)，基于所提供的过去 24 小时更新样本。Release 说明存在截断；PR 的 `CLOSED` 不等于已合并，以下不据此推断修复已发布。PR 评论数缺失，不进行热度排名。

## 1. 今日速览

OpenCode 发布 **v2.4.3**，桌面端新增自动化管理入口，可集中查看和管理跨服务器的定时、事件驱动任务。社区反馈则集中在 **Windows 稳定性、远程连接和多端会话一致性**：约 130GB 异常磁盘写入报告最受关注，另有 MCP 连接失败、桌面主进程崩溃等问题。开发侧同步推进 Web 更新重连、核心内存维护、Code Mode 调度及 Windows 测试修复。

## 2. 版本发布

### [v2.4.3：桌面端自动化管理](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)

本次可确认的亮点是 **Automations in Desktop**：

- 从侧边栏或 Home 进入 Automations。
- 查看不同服务器上的定时和事件驱动自动化。
- 查看每项自动化会唤醒哪个会话。
- 支持暂停、恢复和删除自动化。

**分析：** 自动化开始具备统一的可视化管理入口，有助于开发者掌握后台任务及其会话关联。提供的发布说明已截断，无法确认其他更新内容，也不能据此认定下述问题已在该版本修复。

## 3. 社区热点 Issues

以下综合影响范围、严重性、复现状态与讨论量选择，不仅按评论数排序。

| Issue | 核心问题与重要性 | 社区反应及当前状态 |
|---|---|---|
| [#67112：约 130GB 异常磁盘写入](https://github.com/anomalyco/opencode/issues/67112) | Windows 用户报告 v2.4.2 在无第三方插件情况下大量写盘，涉及磁盘容量和运行安全，应优先排查。 | **11 条评论，为展示样本最高**；OPEN，标记 `severity:high`、`repro-simulated`。尚不能据此确认根因或普遍性。 |
| [#67218：VSCode 扩展需要 standalone 设置](https://github.com/anomalyco/opencode/issues/67218) | 已有服务运行时，扩展启动失败；暴露出 IDE 扩展与独立服务之间的连接、启动模式问题。 | **5 条评论**；OPEN，处于 triaging、pending close，尚无最终处理结论。 |
| [#67189：长文件源码视图搜索漏检](https://github.com/anomalyco/opencode/issues/67189) | 超过 200 行的文件采用窗口化渲染，未挂载文本无法被浏览器或应用查找命中，影响搜索可信度。 | **4 条评论**；OPEN，已标记 `reproduced`。 |
| [#67233：DeepSeek 响应头等待升至 20–65 秒](https://github.com/anomalyco/opencode/issues/67233) | 用户提供遥测，将等待时间定位到下一次请求的响应头阶段，而非客户端工具处理；有助于区分客户端与服务链路延迟。 | **3 条评论**；OPEN，是既有问题的后续反馈。数据对应 11 月 26–27 日，不代表今日实时延迟。 |
| [#67182：远程 MCP 被注入参数后返回 401](https://github.com/anomalyco/opencode/issues/67182) | 配置 URL 被追加 `codemode=false`，失败后不回退到原始 URL，导致原本无需认证的服务无法连接。 | **3 条评论**；OPEN，已标记 `reproduced`，影响远程 MCP 兼容性。 |
| [#67178：桌面侧边栏遗漏远程会话](https://github.com/anomalyco/opencode/issues/67178) | 服务端返回的部分会话未显示在桌面侧边栏，但可通过搜索找到；影响跨桌面、iOS 使用时的会话可发现性。 | **3 条评论**；OPEN。报告指出，搜索并打开后会话才出现在侧边栏。 |
| [#67158：浏览器面板权限检查触发主进程异常](https://github.com/anomalyco/opencode/issues/67158) | Windows Desktop 2.4.2 的浏览器面板权限处理存在未保护的 frame 读取，可能造成主进程异常。 | **3 条评论**；OPEN，属于应优先关注的桌面稳定性问题。 |
| [#67116：重载后复用已释放的插件 SDK](https://github.com/anomalyco/opencode/issues/67116) | 同一服务进程内重载 Location 后，AISDK 缓存仍引用旧插件实例，可能使插件模型持续不可用。 | **3 条评论**；OPEN，标记 `repro-simulated`，反映插件生命周期与缓存一致性风险。 |
| [#67234：更新后刷新仍无法连接 Web 服务](https://github.com/anomalyco/opencode/issues/67234) | 自托管服务更新后，同时出现“无法连接”和“更新就绪”；普通刷新无法恢复。 | **2 条评论**；OPEN，已有对应修复 PR。报告中的临时恢复方式为 **Settings → Updates → Reload from server**。 |
| [#67222：MCP 工具真实错误被 TypeError 遮蔽](https://github.com/anomalyco/opencode/issues/67222) | browse 调用失败时，客户端显示 `undefined is not a function`，而非真实工具错误，增加调试成本；报告涉及 v2.4.3。 | **2 条评论**；Issue 已 CLOSED，对应修复 PR #67223 也已关闭，但数据未提供合并或发布信息。 |

## 4. 重要 PR 进展

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#67235：更新就绪时刷新从服务器重载](https://github.com/anomalyco/opencode/pull/67235) | OPEN | 对应 #67234：当页面断连且有更新时，让手动刷新执行已有的“Reload from server”流程，减少更新后的连接卡死。 |
| [#67230：修复 HomeMemoryPlugin 四类问题](https://github.com/anomalyco/opencode/pull/67230) | OPEN | 处理日常内存维护的自死锁、提示失败后的水位重试、单个会话无限增长以及消息结尾截断问题。 |
| [#67226：减少 Code Mode 子代理重复通知](https://github.com/anomalyco/opencode/pull/67226) | OPEN | 避免已由脚本等待的 `agent()` 子任务再次向父会话发送重复结果，同时减少对压缩摘要子代理名额的占用。 |
| [#67221：开放 Code Mode 调用额度配置](https://github.com/anomalyco/opencode/pull/67221) | OPEN | 新增 `experimental.codemode_agent_limits`，允许按用户或工作区配置 `agent()`、`llm()` 的并发与总调用上限，保留现有默认值。 |
| [#67231：修复 Windows 路径及 shell 测试假设](https://github.com/anomalyco/opencode/pull/67231) | OPEN | 集中修复核心测试中对 POSIX shell、主机路径等环境的硬编码假设，并声明替代多个先前方案。主要改善跨平台测试可靠性。 |
| [#67223：规范化钩子替换后的工具错误](https://github.com/anomalyco/opencode/pull/67223) | CLOSED | 对应 #67222：处理 `tool.execute.after` 将错误替换为普通 `Error` 或对象后不再符合 `Tool.Error` 协议的情况，避免真实错误被二次异常遮蔽。 |
| [#67224：升级 google-auth-library](https://github.com/anomalyco/opencode/pull/67224) | CLOSED | 从 10.5.0 升至 10.9.1，纳入 AWS IMDS 凭证响应解析相关修复，针对特定认证链路中的令牌错误。 |
| [#67237：拖出标签页创建新窗口](https://github.com/anomalyco/opencode/pull/67237) | OPEN | 将会话标签拖出标题栏后，在落点创建新窗口，并关闭原标签，改善多会话、多窗口工作流。 |
| [#67215：工具执行钩子暴露 cwd](https://github.com/anomalyco/opencode/pull/67215) | OPEN · needs:compliance | 为 `execute.before`、`execute.after` 提供调用工作目录，让插件更准确地实施路径判断、审计和执行上下文处理。 |
| [#67228：实验性 Inbox 增加决策队列](https://github.com/anomalyco/opencode/pull/67228) | CLOSED | 在 Inbox 侧边栏集中展示需要人工决策的事项，体现代理工作流向统一人工介入入口发展的方向；是否合并尚不明确。 |

## 5. 功能需求趋势

基于已展示 Issues，可归纳出以下方向；这不是完整 50 条 Issues 的定量排名。

- **自动化与代理行为更透明。** 用户希望自动化发送的消息有明确来源，避免被误认为本人输入；桌面 Automations 的发布与这一需求方向一致。参见 [#67150](https://github.com/anomalyco/opencode/issues/67150)。
- **插件能力继续向 MCP 事件和执行上下文开放。** 社区希望插件复用核心 MCP 连接订阅事件，而非另建连接。参见 [#67149](https://github.com/anomalyco/opencode/issues/67149)。
- **上下文管理更精细，而非单纯延长摘要。** 需求包括按模型关闭自动压缩，以及在摘要中保留限制、当前值和错误修复线索。参见 [#67193](https://github.com/anomalyco/opencode/issues/67193)、[#67134](https://github.com/anomalyco/opencode/issues/67134)。
- **跨界面功能一致性。** 桌面/Web 希望补齐 TUI 已有的完整会话分叉能力；VSCode 扩展则需要更清晰的 standalone 配置。参见 [#67147](https://github.com/anomalyco/opencode/issues/67147)、[#67218](https://github.com/anomalyco/opencode/issues/67218)。
- **模型接入更省步骤、工具覆盖更完整。** 用户希望根据环境变量优先展示供应商，并为本地模型提供内置文件、目录删除工具。参见 [#67207](https://github.com/anomalyco/opencode/issues/67207)、[#67236](https://github.com/anomalyco/opencode/issues/67236)。

## 6. 开发者关注点

1. **Windows 兼容性需要贯穿运行时与测试。** 除磁盘写入报告外，还有 cmd.exe 启动挂起、旧控制台乱码；同期多个 PR 也在修复 Windows 测试假设。参见 [#67191](https://github.com/anomalyco/opencode/issues/67191)、[#67131](https://github.com/anomalyco/opencode/issues/67131)、[#67231](https://github.com/anomalyco/opencode/pull/67231)。

2. **大体量内容下的可靠性仍是痛点。** 长文件查找漏检、iOS 多截图会话冻结，以及内存维护会话膨胀，分别暴露渲染、加载和后台维护的边界问题。参见 [#67189](https://github.com/anomalyco/opencode/issues/67189)、[#67167](https://github.com/anomalyco/opencode/issues/67167)、[#67230](https://github.com/anomalyco/opencode/pull/67230)。

3. **远程和多端使用要求更一致的状态管理。** 会话在服务端存在但侧边栏不可见、服务更新后客户端无法正常重连，都会让用户难以判断是数据缺失还是界面状态失效。参见 [#67178](https://github.com/anomalyco/opencode/issues/67178)、[#67234](https://github.com/anomalyco/opencode/issues/67234)。

4. **错误可观测性与交互可控性同样重要。** 用户既需要看到真实 MCP 错误，也需要在流式输出时可靠地向上阅读，而不是被自动滚动拉回底部。参见 [#67222](https://github.com/anomalyco/opencode/issues/67222)、[#67210](https://github.com/anomalyco/opencode/issues/67210)。

**总体判断：** 今天的主线是“自动化能力扩展”与“多端、跨平台稳定性补强”并行。对开发者而言，短期最值得跟踪的是异常写盘报告的后续定性、远程连接修复，以及核心会话和插件生命周期相关 PR 的实际合并与发布情况。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-11-30

## 1. 今日速览

今日提供的数据中无新版本发布，社区讨论主要围绕 **Codemode/MCP 兼容性、提示词缓存复用和终端交互体验**展开。3 条 PR 分别涉及脚本变量遮蔽、工具顺序稳定性和 `promptGuidelines` 类型防护，均标记为 CLOSED，但现有数据无法确认是否已合并。

> **数据口径**：本报依据所提供的“过去 24 小时”列表整理，其中部分记录的更新时间标为 11 月 29 日；来源标题为 `badlogic/pi-mono`，条目指向 `earendil-works/pi`，以下链接按条目所示仓库生成。Issue 关闭不等于问题已修复。

## 2. 社区热点 Issues

本次选取 10 条。整体互动量较低：以下条目均为 0 👍，评论数为 1–2 条，尚不足以判断社区共识。

| Issue | 核心内容与重要性 | 社区反应 / 状态 |
|---|---|---|
| [#12672 macOS 睡眠后请求长时间挂起](https://github.com/earendil-works/pi/issues/12672) | 用户报告：等待 Anthropic 流式响应时，Mac 睡眠会使 5 分钟空闲超时失效，请求可能持续挂起 1.5–2.5 小时，重试时提示词缓存也可能过期。直接影响移动办公场景的可靠性。 | 2 条评论，CLOSED；未提供解决结论。 |
| [#12664 压缩摘要复用提示词缓存前缀](https://github.com/earendil-works/pi/issues/12664) | 请求在上下文压缩时保留系统提示词、工具和 `sessionId`，避免摘要请求完全冷启动。关系到长会话的延迟与成本。 | 1 条评论，CLOSED；未确认实现。 |
| [#12660 MCP 的非数组 `promptGuidelines` 导致崩溃](https://github.com/earendil-works/pi/issues/12660) | 部分 MCP 工具返回非数组字段时触发 `guidelines.flatMap is not a function`，暴露出工具元数据的兼容性边界。 | 1 条评论，CLOSED；有对应修复 PR [#12659](https://github.com/earendil-works/pi/pull/12659)。 |
| [#12667 按模型打印 API Key 失败](https://github.com/earendil-works/pi/issues/12667) | 用户报告 `pi auth print-api-key --model` 无法处理来自环境变量或 `models.json` 的密钥，尽管模型可列出、按 provider 查询也正常。影响认证排障与脚本集成。 | 1 条评论，CLOSED；未提供修复结果。 |
| [#12669 Gondolin 文件与网络隔离控制](https://github.com/earendil-works/pi/issues/12669) | 希望限制工具可访问的宿主文件、命令可连接的网络主机，以及进入 VM 的环境变量。体现对代理执行权限和安全边界的需求。 | 1 条评论，CLOSED；未确认采纳。 |
| [#12668 TUI 横向多面板渲染优化](https://github.com/earendil-works/pi/issues/12668) | 提议为 `paintBox` 和 `sliceWithWidth` 增加快速路径，优化 HStack 与覆盖层合成。作者声称相关渲染可快约 5 倍，尚无独立验证信息。 | 1 条评论，CLOSED；未确认落地。 |
| [#12670 终端窗口缩放后不重新布局](https://github.com/earendil-works/pi/issues/12670) | foot 终端用户反馈，窗口变化后内容被裁切而非重新排版。对平铺窗口管理器用户及频繁调整终端尺寸的工作流影响明显。 | 1 条评论，CLOSED；未提供解决结论。 |
| [#12671 向扩展开放“滚动到消息”能力](https://github.com/earendil-works/pi/issues/12671) | 希望支持消息书签、定位指定消息，以及仅在用户消息间跳转。当前扩展缺少会话记录滚动接口，限制长会话导航工具的实现。 | 1 条评论，CLOSED；未确认 API 计划。 |
| [#12675 Skills 的 `allowed-tools` 文档不足](https://github.com/earendil-works/pi/issues/12675) | 用户希望明确字段格式、是否支持 MCP 工具，以及多个 MCP 工具如何声明。说明权限配置的可发现性与示例仍是使用门槛。 | 1 条评论，CLOSED；未确认文档更新。 |
| [#12663 引用列表首行颜色不一致](https://github.com/earendil-works/pi/issues/12663) | 在 system 主题下，有序与无序列表的首行出现不同颜色。虽非阻断性问题，但影响 Markdown 输出的一致性与可读性。 | 1 条评论，**OPEN**，仍待跟进。 |

## 3. 重要 PR 进展

**提供的数据仅有 3 条 PR，以下全部列出，不补足到 10 条。** 三条均为 CLOSED；未提供合并状态，不能视为已经发布。

### ① [#12673 Codemode 允许脚本遮蔽 `tools` 和 `console`](https://github.com/earendil-works/pi/pull/12673)
- **作者**：drichardson
- **修复内容**：针对 Codemode 将 `tools`、`console` 作为包装函数参数，导致脚本顶层声明同名 `const` 时出现语法错误的问题。
- **开发价值**：减少隐式保留名称带来的限制，使脚本行为更贴近普通 JavaScript。

### ② [#12662 延迟注册工具时保持会话中的工具顺序](https://github.com/earendil-works/pi/pull/12662)
- **作者**：sharkboot
- **修复内容**：处理扩展在异步 `session_start` 等阶段注册工具后，`/reload` 或恢复会话可能改变系统提示词工具列表顺序的问题，关联 [#12547](https://github.com/earendil-works/pi/issues/12547)。
- **开发价值**：提高重载与恢复会话的一致性，减少不必要的提示词变化，对缓存稳定性也有潜在价值。

### ③ [#12659 防护非数组 `promptGuidelines`](https://github.com/earendil-works/pi/pull/12659)
- **作者**：aplneto
- **修复内容**：通过 `Array.isArray(...)` 等检查，规范化或防护 MCP/扩展工具提供的非数组元数据，避免调用 `flatMap` 时崩溃。
- **开发价值**：增强第三方工具接入的容错性，对应 [Issue #12660](https://github.com/earendil-works/pi/issues/12660)。

## 4. 功能需求趋势

以下是从本批 Issues 提炼的方向，并非按互动量形成的热度排名。

- **长会话效率与可靠性**：缓存前缀复用、休眠后的请求超时恢复，反映出用户同时关注成本、延迟和异常恢复能力。参见 [#12664](https://github.com/earendil-works/pi/issues/12664)、[#12672](https://github.com/earendil-works/pi/issues/12672)。
- **扩展生态的可控性**：需求覆盖会话导航 API、工具权限声明与执行隔离，扩展不仅需要“能接入”，也需要清晰的边界和操作能力。参见 [#12671](https://github.com/earendil-works/pi/issues/12671)、[#12675](https://github.com/earendil-works/pi/issues/12675)、[#12669](https://github.com/earendil-works/pi/issues/12669)。
- **终端体验与渲染性能**：窗口缩放、多面板合成和 Markdown 配色分别涉及布局正确性、性能与视觉一致性。参见 [#12670](https://github.com/earendil-works/pi/issues/12670)、[#12668](https://github.com/earendil-works/pi/issues/12668)、[#12663](https://github.com/earendil-works/pi/issues/12663)。
- **异构环境兼容性**：除 MCP 数据格式和多来源认证外，也有 OpenBSD 测试可移植性提案，涉及 `tar`、shell 发现和测试夹具。参见 [#12660](https://github.com/earendil-works/pi/issues/12660)、[#12667](https://github.com/earendil-works/pi/issues/12667)、[#12674](https://github.com/earendil-works/pi/issues/12674)。

## 5. 开发者关注点

1. **异常场景能否及时退出**：休眠、断流等场景下，超时机制是否真正生效，比正常请求路径更值得回归验证。[#12672](https://github.com/earendil-works/pi/issues/12672)
2. **配置与运行行为是否一致**：模型可见却无法按模型读取密钥、第三方工具字段触发崩溃，都增加了集成排障成本。[#12667](https://github.com/earendil-works/pi/issues/12667)、[#12660](https://github.com/earendil-works/pi/issues/12660)
3. **权限规则是否清楚且可执行**：开发者既需要明确的 `allowed-tools` 示例，也需要文件、网络和环境变量层面的实际隔离能力。[#12675](https://github.com/earendil-works/pi/issues/12675)、[#12669](https://github.com/earendil-works/pi/issues/12669)
4. **长会话是否高效、易导航**：缓存复用与消息书签需求共同指向持续使用体验，而不只是单轮问答能力。[#12664](https://github.com/earendil-works/pi/issues/12664)、[#12671](https://github.com/earendil-works/pi/issues/12671)

**后续观察重点**：确认上述关闭 PR 的合并与发布情况，并跟踪超时恢复、缓存复用及终端布局问题是否获得可验证的解决方案。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-11-30｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 基于提供的过去 24 小时数据：4 项 Release、14 条更新 Issue、50 条更新 PR（仅提供其中 20 条详情）。Release 摘要存在截断；PR 的 `CLOSED` 不等于已合并，以下不将关闭状态直接视为功能落地。

## 1. 今日速览

Qwen Code 发布 **v0.29.1**，主要亮点是 Hosted Harness 支持通过工作轮询认领已释放的 Session，相关能力需显式启用、默认关闭；Desktop 与 TypeScript SDK 也有新版本。社区问题集中在 **托管会话启动可靠性、子代理产物保留、MCP 认证与调用安全**，Web Shell 交互和隔离验证基础设施则是当前 PR 的重要投入方向。  
相关链接：[v0.29.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1) · [产物丢失 #18651](https://github.com/QwenLM/qwen-code/issues/18651) · [MCP 安全 #18667](https://github.com/QwenLM/qwen-code/issues/18667)

## 2. 版本发布

| 版本 | 更新要点 |
|---|---|
| [CLI v0.29.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1) | Hosted Harness 可通过工作轮询认领已释放的 Session，替代轮转分配；同时强化轮询机制。该能力为可选项，**默认关闭**。 |
| [Desktop v0.29.1](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.1) | 发布桌面端新版本。可见摘要包含 verify-pr 设计文档状态及中文表述更新，无法据此确认完整功能清单。 |
| [TypeScript SDK v0.1.41](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.41) | 发布说明首段标注捆绑 CLI **0.29.1**，但后续重复出现 0.29.0 等版本说明，存在歧义；集成时建议核验实际包内容。 |
| [Nightly v0.29.0-nightly.20261129.d038c00f](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0-nightly.20261129.d038c00f) | 新增每日构建；已提供片段主要涉及 verify-pr 文档更新，不足以概括全部变更。 |

## 3. 社区热点 Issues

以下综合优先级、潜在影响与评论数选出 10 项。**所列 Issue 均为 0 👍，评论数代表讨论活跃度，不代表问题已获确认或形成共识。**

| Issue | 重要性与社区反应 |
|---|---|
| **[P1：External Workspace 启动认领失败 #18648](https://github.com/QwenLM/qwen-code/issues/18648)** | 新 Worker 的管理认领在原生 Session 绑定前被拒绝，直接阻断环境初始化。报告强调尚未执行文件工具，不应误归类为读写工具故障。**开放，6 条评论**，是样本中讨论最多的问题。 |
| **[P2：子代理清理误删被 gitignore 忽略的产物 #18651](https://github.com/QwenLM/qwen-code/issues/18651)** | 子代理成功返回后，生成的 CSV 随 worktree 和分支一并消失。涉及“任务成功但成果丢失”的数据保留风险，自动化报告类任务尤其需要关注。**开放，5 条评论**。 |
| **[P3／待分诊：MCP App 重连调用绕过 guard #18667](https://github.com/QwenLM/qwen-code/issues/18667)** | 报告称 App 工具路径未执行主路径已有的单次调用授权约束，可能破坏“修复连接但不重放调用”的安全不变量。**开放，4 条评论**；目前应视为待验证的安全报告，而非已确认漏洞。 |
| **[P2：官方 GitHub MCP OAuth 无法完成 #18694](https://github.com/QwenLM/qwen-code/issues/18694)** | 在 CLI 0.29.0 上，报告涉及 DCR 重新发现时 issuer 被截断，以及 `httpUrl` 服务缺少静态 `clientId` 配置能力，阻断官方 GitHub 远程 MCP 接入。**开放，3 条评论**。 |
| **[TUI 切回会话后不显示已完成回复 #18693](https://github.com/QwenLM/qwen-code/issues/18693)** | 回复已写入会话记录，却未在活动 TUI 中呈现，影响多会话使用及用户对任务完成状态的判断。报告环境为 Linux、CLI 0.29.0。**开放，2 条评论**。 |
| **[P1：Managed `/loop` 两条打包 E2E 路径失败 #18665](https://github.com/QwenLM/qwen-code/issues/18665)** | 干净 `main` 上出现 cron 工具未调用、模型未执行 `/loop create` 等失败，关系到定时任务链路的验证可信度。**已关闭，3 条评论**；摘要未说明关闭原因，不能据此断定已修复。 |
| **[P2：为每个子代理配置推理强度 #18687](https://github.com/QwenLM/qwen-code/issues/18687)** | 希望在 Markdown frontmatter 中增加 `effort`，与 `model` 一起配置。反映用户需要按子任务平衡推理深度、时延与成本。**开放，2 条评论**。 |
| **[P3：Web Shell 历史丢失草稿标签、面板遮挡入口 #18666](https://github.com/QwenLM/qwen-code/issues/18666)** | 影响 shell 模式历史识别与编辑可达性。报告明确这些问题已在当前 `main` 复核，且不是 #18643 引入的回归。**开放，4 条评论**。 |
| **[P2：触屏侧边栏操作后续改进 #18645](https://github.com/QwenLM/qwen-code/issues/18645)** | 跟踪触屏侧边栏交互的非阻塞评审事项，包括长按移动阈值相关行为，显示移动端适配仍在持续细化。**开放，4 条评论**。 |
| **[P3：Generated UI 保留测试疑似不稳定 #18696](https://github.com/QwenLM/qwen-code/issues/18696)** | 涉及虚拟列表行卸载后是否保留真实 App 与 Worker。当前标记需要复测；报告特别要求区分随机失败与确定性缺陷，避免以“稳定测试”掩盖真实问题。**开放，2 条评论**。 |

## 4. 重要 PR 进展

以下选取 10 项，覆盖权限、交互、托管运行时、SDK 与验证基础设施。所列 PR 的评论数均为 `undefined`，因此不据此判断讨论热度。

| PR／状态 | 功能或修复内容 |
|---|---|
| **[#18704：Auto Mode 纳入 `AGENTS.md` 项目意图](https://github.com/QwenLM/qwen-code/pull/18704)** · 开放 | 权限分类器在判断项目内常规操作时考虑 `AGENTS.md` 指令，同时要求审慎处理外部网络、凭据／秘密和系统变更，兼顾自动化便利与权限边界。 |
| **[#18703：Web Shell 流式状态栏更准确、可操作](https://github.com/QwenLM/qwen-code/pull/18703)** · 开放 | 将实时 token 数明确标记为估算值并提供解释；取消提示改为真正可点击的停止按钮，减少状态误导。 |
| **[#18702：运行期间立即执行 `/pr`](https://github.com/QwenLM/qwen-code/pull/18702)** · 开放 | 允许主聊天、分屏及侧任务面板在 Turn 或 Goal 运行时直接执行内置 `/pr`，无需进入提示队列等待。 |
| **[#18700：防止 Agent 日志触发 CI 工作流命令](https://github.com/QwenLM/qwen-code/pull/18700)** · 开放 | 为 triage、tmux-testing、verify 中的 stream-json Agent 输出添加 `::stop-commands::` 保护，避免日志中引用的工作流命令被 Runner 执行。 |
| **[#18698：明确 iOS 浏览器验证边界](https://github.com/QwenLM/qwen-code/pull/18698)** · 开放 | 扩展 Web Shell 浏览器及 iOS Safari／WebKit 验证流程，增加本地验证方案和路径门控，强调不能把低层测试等同于真实 iOS Safari 覆盖。 |
| **[#18697：修复 macOS vfkit 微虚拟机兼容性](https://github.com/QwenLM/qwen-code/pull/18697)** · 开放 | 针对 Apple Silicon 上 Phase 3 本地 microVM 编排发现的五项兼容性问题提出修复，涉及 vfkit、默认拒绝的 Seatbelt 策略及非 root guest 回退。 |
| **[#18690：打通 P1.2 holder channel](https://github.com/QwenLM/qwen-code/pull/18690)** · 已关闭，合并状态未提供 | 在请求存储和 SDK 传输接口基础上，让 pull-held Session 的调用经 holder 自身工作轮询传递并返回，推进拉取式托管调度链路。 |
| **[#18688：Java Hosted Harness 接受自定义 `HttpClient`](https://github.com/QwenLM/qwen-code/pull/18688)** · 已关闭，合并状态未提供 | 允许调用方提供 HTTP 客户端，并用于包括能力协商在内的所有交换，便于统一管理传输行为；未提供时维持既有默认逻辑。 |
| **[#18685：增加分层 microVM 验证镜像](https://github.com/QwenLM/qwen-code/pull/18685)** · 开放 | 新增 Java／Maven、Chromium Browser 和完整组合 rootfs 配置，并支持确定性的配置自动选择，扩展隔离验证环境的工具链覆盖。 |
| **[#18680：Python SDK 支持进程内 MCP 工具](https://github.com/QwenLM/qwen-code/pull/18680)** · 开放 | Python 应用可用异步函数和 JSON Schema 注册工具，并将嵌入式服务与外部 MCP 配置并用，降低自定义工具接入的部署负担。 |

## 5. 功能需求趋势

- **子代理配置走向精细化，同时需要可靠的产物交付。** 用户既希望独立设置推理强度，也要求成功执行后保留非 Git 跟踪成果；关注点正从“能否运行”转向“如何控制与交付”。  
  链接：[#18687](https://github.com/QwenLM/qwen-code/issues/18687) · [#18651](https://github.com/QwenLM/qwen-code/issues/18651)

- **MCP 需求从工具可用性延伸到完整认证与安全生命周期。** GitHub 远程服务 OAuth 接入，以及重连后的授权与重放约束，都是当前反馈中的关键边界。  
  链接：[#18694](https://github.com/QwenLM/qwen-code/issues/18694) · [#18667](https://github.com/QwenLM/qwen-code/issues/18667)

- **多会话、Web 与触屏场景推动 UI 状态一致性改进。** 历史标签、面板遮挡、切回会话后的回复呈现，均反映用户需要可靠地恢复上下文。  
  链接：[#18666](https://github.com/QwenLM/qwen-code/issues/18666) · [#18645](https://github.com/QwenLM/qwen-code/issues/18645) · [#18693](https://github.com/QwenLM/qwen-code/issues/18693)

- **托管运行时与测试可靠性仍是基础诉求。** Workspace 启动失败、`/loop` E2E、虚拟 UI 保留测试和 TUI parity 失败，说明稳定运行与可信验证同样重要。样本中未见足够证据将 IDE 集成或新模型支持列为当天主要趋势。  
  链接：[#18648](https://github.com/QwenLM/qwen-code/issues/18648) · [#18665](https://github.com/QwenLM/qwen-code/issues/18665) · [#18696](https://github.com/QwenLM/qwen-code/issues/18696) · [#18695](https://github.com/QwenLM/qwen-code/issues/18695)

## 6. 开发者关注点

1. **“执行成功”应意味着产物可取回。** 使用子代理 worktree 生成报告或数据文件的团队，应重点验证 gitignored 文件的交付路径，避免将临时工作区作为唯一存储位置。  
   参考：[#18651](https://github.com/QwenLM/qwen-code/issues/18651)

2. **诊断需区分环境初始化、工具调用与 UI 展示。** Workspace 认领失败发生在文件工具之前；回复不显示也不一定意味着模型未完成。排障应先核对绑定状态、会话记录和界面状态。  
   参考：[#18648](https://github.com/QwenLM/qwen-code/issues/18648) · [#18693](https://github.com/QwenLM/qwen-code/issues/18693)

3. **自动化权限与重连安全需要端到端验证。** `AGENTS.md` 意图识别正在增强，但 MCP App 路径是否遵守单次调用授权约束仍有待核实，不宜仅依赖主调用路径的安全保证。  
   参考：[#18704](https://github.com/QwenLM/qwen-code/pull/18704) · [#18667](https://github.com/QwenLM/qwen-code/issues/18667)

4. **CI 应提供可核验的证据，而不只是通过／失败标签。** 疑似 flaky 测试需要复测分类，验证报告应以 artifact 是否存在为准，浏览器验证也应明确真实设备覆盖边界。  
   参考：[#18696](https://github.com/QwenLM/qwen-code/issues/18696) · [#18699](https://github.com/QwenLM/qwen-code/pull/18699) · [#18698](https://github.com/QwenLM/qwen-code/pull/18698)

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-11-30｜统计窗口：所提供的过去 24 小时数据**

> **数据说明**：标注的数据来源为 `Hmbown/DeepSeek-TUI`，但条目链接均指向 `codewhale-hq/Codewhale`。以下按提供的条目整理，链接使用实际列出的仓库；两者的关联尚未核实。本期仅有 4 条 Issue、2 条 PR，不补足至 10 条。

## 今日速览

本期动态集中在 **工具执行安全边界、流式请求可靠性与终端使用体验**：两条 Issue 报告了文件限制、审批规则及 hooks 在不同执行路径中的覆盖差异，值得优先核查。另有流式传输失败重试提案和指标查询缺陷报告；两项开放 PR 分别修复 Markdown 链接与葡萄牙语本地化，尚未合并。

## 社区热点 Issues

以下 4 条 Issue 均为 **OPEN**，目前均为 **0 评论、0 👍**；尚不能据此判断社区共识或维护者优先级。

### 1. 文件访问限制对 `bash` 与 MCP 工具的覆盖不足
**[#7575](https://github.com/codewhale-hq/Codewhale/issues/7575)** · `bug` / `documentation` / `area:sandbox`

- **反馈内容**：报告称，路径规则、工作区边界、读取拒绝列表等限制会约束内置文件工具，但同一文件仍可能通过 `bash`、后台进程及 MCP 工具访问，且文档未充分说明这一差异。
- **为何重要**：影响开发者对文件隔离范围的判断。需要明确这些规则究竟是特定工具的约束，还是跨执行路径的安全边界。
- **社区反应**：暂无讨论或维护者确认，当前应视为待核实的行为报告。

### 2. Hooks、审批规则与文件检查存在执行语义差异
**[#7576](https://github.com/codewhale-hq/Codewhale/issues/7576)** · `bug` / `area:sandbox` / `area:tools` / `area:mcp`

- **反馈内容**：报告涉及四类问题：阻断 hooks 未覆盖子代理；`approval_policy = "never"` 与允许规则的优先级不符合报告者预期；名为 `write` / `edit` 的规则未匹配工具；文件读取与前置检查之间存在竞态。
- **为何重要**：涉及自动化代理的权限控制一致性，尤其需要核查主代理、子代理及不同工具是否遵循同一套约束。
- **社区反应**：暂无公开讨论；上述行为及预期语义均有待进一步确认。

### 3. 为“结果未知”的流式传输失败提供可选、有界重试
**[#7579](https://github.com/codewhale-hq/Codewhale/issues/7579)** · `enhancement` / `area:state`

- **需求内容**：针对带有 `outcome_unknown` 的网络错误或中断流，提出由用户主动启用、限制次数的重试机制。报告者称在 14 天内记录到 7 次此类终端回合失败。
- **为何重要**：可减少网络抖动造成的工作流中断，但“结果未知”意味着服务端可能已经处理请求，设计时需兼顾重复执行与重复计费风险。
- **社区反应**：暂无评论或支持票，尚无采纳信号。

### 4. 指标检查触及 16 MiB 上限后不输出报告
**[#7578](https://github.com/codewhale-hq/Codewhale/issues/7578)** · `bug` / `os:windows` / `os:linux`

- **反馈内容**：`codewhale metrics` 在检查索引超过 16 MiB 时直接报错、不生成报告；标题还指出过滤发生在检查之后。
- **为何重要**：若过滤无法提前缩小检查范围，用户可能难以通过筛选绕开限制，影响较大历史数据集的统计与排障。
- **社区反应**：暂无讨论或修复确认。

## 重要 PR 进展

本期两项 PR 均为 **OPEN**，尚未合并；👍 均为 0，评论数未提供，无法判断评审活跃度。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#7577：保留尖括号包裹的 Markdown 链接](https://github.com/codewhale-hq/Codewhale/pull/7577)** | 修复形如 `[the article](<https://…>)` 的链接目标解析问题，避免将尖括号传入 URL 校验器。 | 解决链接标签正常显示、终端却无法打开目标地址的问题，改善 Markdown 渲染与终端链接交互。 |
| **[#7580：完善 `/tokens` 的巴西葡萄牙语翻译](https://github.com/codewhale-hq/Codewhale/pull/7580)** | 将缓存计数中的 `hit` / `miss` 统一为 `acertos` / `falhas`；提供方未返回计数时显示 `sem dados`。 | 统一界面术语，并区分“没有数据”与“计数为零”，提升用量信息的可读性。 |

## 功能需求趋势

基于本期全部 4 条 Issue，可提炼出三个方向；样本较小，不宜外推为长期趋势。

1. **跨工具、跨代理的权限控制一致性**  
   两条报告均指向安全规则在内置工具、`bash`、MCP 和子代理之间的覆盖差异，是本期最集中的反馈方向。  
   关联：[#7575](https://github.com/codewhale-hq/Codewhale/issues/7575)、[#7576](https://github.com/codewhale-hq/Codewhale/issues/7576)

2. **网络异常下的可控恢复能力**  
   需求不只是自动重试，而是在结果未知时提供可选择、有边界的恢复策略。  
   关联：[#7579](https://github.com/codewhale-hq/Codewhale/issues/7579)

3. **历史数据规模增长后的可观测性**  
   指标工具需要更合理地处理检查上限与过滤顺序，避免统计功能因数据量增长而失效。  
   关联：[#7578](https://github.com/codewhale-hq/Codewhale/issues/7578)

## 开发者关注点

- **配置是否真正覆盖所有执行路径**：安全控制的实际作用范围需要清晰、可验证，不能仅凭规则名称推断。建议优先核查 hooks、审批策略和文件限制在子代理、Shell 与 MCP 中的行为差异。  
  关联：[#7575](https://github.com/codewhale-hq/Codewhale/issues/7575)、[#7576](https://github.com/codewhale-hq/Codewhale/issues/7576)

- **失败后能否安全继续工作**：传输故障既要减少人工恢复成本，也要明确是否可能重复提交已有结果的请求。  
  关联：[#7579](https://github.com/codewhale-hq/Codewhale/issues/7579)

- **诊断工具的错误提示是否可操作**：检查上限、筛选顺序与错误提示应保持一致，使用户能够有效缩小查询范围。  
  关联：[#7578](https://github.com/codewhale-hq/Codewhale/issues/7578)

- **终端输出是否准确且可交互**：本期 PR 关注链接能否打开，以及用量信息能否区分“缺失”与“零值”，体现出对日常交互细节的打磨。  
  关联：[#7577](https://github.com/codewhale-hq/Codewhale/pull/7577)、[#7580](https://github.com/codewhale-hq/Codewhale/pull/7580)

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*