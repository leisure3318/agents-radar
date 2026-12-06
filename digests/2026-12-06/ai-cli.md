# AI CLI 工具社区动态日报 2026-12-06

> 生成时间: 2026-12-06 02:59 UTC | 覆盖工具: 9 个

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
**日期：2026-12-06｜基于所提供的过去 24 小时社区动态**

> **口径说明：**Issue、PR 数量指当日更新条目，不等于当日新建数量；各仓库数据完整度不同，不宜直接作为市场份额或质量排名。用户报告不代表官方确认，PR 的 `CLOSED` 不等于已合并或已发布。Pi、DeepSeek TUI 存在来源标签与条目仓库不一致，相关判断以给定条目为准。

## 1. 生态全景

AI CLI 工具的竞争焦点正从“增加模型和工具”转向**执行可靠性、权限可控性与长任务连续性**。多代理能力继续扩张，但调度、状态同步、资源回收和配置继承已经成为实际工程瓶颈。浏览器、IDE、桌面端和 CLI 的融合扩大了使用场景，也带来了跨入口会话、授权与运行行为不一致的问题。发布节奏与交付确定性明显分化：Codex 一日发布 7 个 Alpha，Gemini 发布 Nightly，但现有信息不足以证明具体修复已交付。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues 数 | 更新 PR 数 | Release 情况 | 今日主要议题 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示 30 | 0 | 无新发布 | 浏览器访问限制、工具结果错配、指令隔离 |
| **OpenAI Codex** | 50，展示 30 | 16 | **7 个 `0.176.0` Alpha** | 安全误拦截反馈、容量错误、代理配置 |
| **Gemini CLI** | 4 | 10 | **1 个 `0.73.0` Nightly** | 遥测隐私、配置容错、发布权限 |
| **GitHub Copilot CLI** | 2 | 1 | 无新发布 | 冷启动开销、沙箱初始化、安装保护 |
| **Kimi Code CLI** | 0 | 0 | 无活动记录 | 本期无可分析信号 |
| **OpenCode** | 50，展示 30 | 50，展示 20 | 无新发布 | 审批交互、插件生命周期、Code Mode |
| **Pi** | 10 | 4 | 无新发布 | Provider 兼容、扩展 API、长任务控制 |
| **Qwen Code** | 18 | 23 | 无新发布；有发布流水线失败报告 | 子代理编排、调度性能、跨平台稳定性 |
| **DeepSeek TUI／Codewhale** | 7 | 1 | 无新发布 | Fleet 状态一致性、路由可见性、流式引导 |

**解读：**
- **OpenCode** 在给定数据中拥有最多的更新 PR，开发侧活动最密集。
- **Claude Code、Codex、OpenCode** 均有 50 条更新 Issue，但数据存在展示或采样边界，不能据此认定实际活跃度相同。
- **Codex** 发布最频繁，但 Alpha 数量反映预览迭代节奏，不代表稳定版本交付数量。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求及意义 |
|---|---|---|
| **权限与安全边界可解释、可控制** | Claude Code、Codex、Gemini、OpenCode、Qwen | 浏览器限制需要恢复路径；安全拒绝需要说明原因；遥测应遵守配置；审批不能误授权；后台任务不能无限等待审批。 |
| **长任务与无人值守运行可靠性** | Claude Code、Copilot、OpenCode、Pi、Qwen | 防止休眠、启动卡死、压缩中断、工具调用无法干预，以及子会话与后台 Shell 泄漏。 |
| **多代理编排与状态一致性** | Codex、Qwen、Pi、Codewhale | 动态并发、派发前准备、父子 Provider 可见性、配置版本校验和实际 worker 路由展示。 |
| **上下文效率与工作连续性** | Claude Code、Codex、OpenCode、Pi、Qwen | 长历史恢复、按需加载上下文、压缩后继续推进，以及 Desktop／CLI 会话互通。 |
| **输入输出与配置语义保真** | Claude Code、Gemini、OpenCode、Pi、Codewhale | 工具结果不能错配，环境变量不能被渲染改写，文件覆盖不能伪装成新增，模型参数与 Schema 约束不能静默丢失。 |
| **平台与集成行为一致性** | Copilot、Gemini、OpenCode、Pi、Qwen | Windows 输出、Linux IDE 原生依赖、WSL 启动、MCP 参数与插件冷启动等问题需要独立验证。 |

这些反馈共同指向一个变化：**用户要求的不只是“代理能调用工具”，而是“调用正确、过程可见、失败可恢复”。**

## 4. 差异化定位分析

以下为本期活动呈现出的侧重，不代表各产品的完整能力边界或官方定位。

| 工具 | 功能与技术路线侧重 | 更匹配的用户或场景 |
|---|---|---|
| **Claude Code** | 浏览器、IDE、桌面与项目指令形成跨入口工作流；当前考验集中在隔离、恢复和行为一致性。 | 需要跨网页与代码环境完成复杂任务的开发者。 |
| **Codex** | 按需上下文、可调推理强度和子代理并发，体现任务自适应与多代理调度方向。相关 PR 尚待验证落地。 | 希望按任务调整质量、延迟与资源投入的团队。 |
| **Gemini CLI** | 本期体现配置、遥测、MCP、超时和发布流程等 CLI 基础工程治理。 | 重视可审计配置、终端操作与 MCP 集成的用户。 |
| **Copilot CLI** | 本期侧重安装、启动、沙箱与桌面捆绑运行体验，核心是降低使用和升级摩擦。 | 关注开箱可用、桌面工作流与部署可靠性的团队。 |
| **OpenCode** | 插件、MCP、Provider 抽象及实验性有状态 Code Mode 并行推进，扩展性较突出。 | 需要深度定制代理行为、插件和模型接入的开发者。 |
| **Pi** | Provider 协议适配、公共辅助函数、消息事件与扩展钩子受到集中关注。 | 构建自定义代码工具、扩展与模型后端的开发者。 |
| **Qwen Code** | `serve`、SDK、Managed Agent 和子会话生命周期，呈现服务化编排路线。 | 运行后台代理、托管会话及无人值守任务的平台团队。 |
| **Codewhale** | Fleet、specialist 版本、执行凭据和 worker 路由，强调多代理执行记录与一致性。 | 需要多 worker 协作和执行可追溯性的场景。 |
| **Kimi Code CLI** | 本期无活动数据。 | 无法据此判断差异化方向。 |

## 5. 社区热度与成熟度

### 活跃度：开发吞吐与用户讨论应分开看

- **开发侧最活跃：OpenCode、Qwen、Codex。** 更新 PR 分别为 **50、23、16** 条，但不能将其直接视为合并吞吐量。
- **单议题关注最集中：Claude Code 的 Amazon 访问限制。** 主 Issue 获 **8 条评论、9 个 👍**，是提供摘要中最突出的单项互动。
- **工程问题讨论较深入：Qwen 与 OpenCode。** Qwen 调度议题有 **7 条评论**及具体压测数据；OpenCode 的 Code Mode、插件热重载议题分别有 **6、5 条评论**。
- Gemini、Copilot、Pi、Codewhale 的本期讨论量较小，更多体现具体场景反馈，不宜推断为广泛社区共识。

### 成熟度：问题类型比数量更有参考价值

- **Codex、OpenCode、Qwen 呈现快速演进特征**：预览发布密集，或代理运行时、模型抽象、服务编排持续调整，集成方应预留回归测试成本。
- **Claude Code 的反馈体现复杂工作流压力**：浏览器、长历史、IDE 和指令来源同时进入可靠性讨论，说明验证范围已超出单轮代码生成。
- **Gemini、Copilot 本期突出基础工程补强**：隐私配置、安装保护、启动与异常处理，都是生产可用性的必要条件。
- **不能据此做成熟度总排名**：Issue 多可能来自用户规模、报告习惯或更新密度；一天无活动也不意味着项目停滞。

## 6. 值得关注的趋势信号

### ① 安全不再只是“允许或拒绝”，而是完整的执行协议
Codex 的“报告被拦截但命令继续执行”、OpenCode 的焦点误授权、Qwen 的无人审批挂起，揭示安全决策、执行状态和界面反馈可能脱节。

**开发者参考：**验收应覆盖拒绝后的执行状态、审计记录、撤销与退出路径，而不只检查审批弹窗是否出现。

### ② 多代理瓶颈正在从模型能力转向运行时治理
Qwen 报告的特定压测场景中，**2,000 个常驻会话、32 次请求/秒**下，首次投递延迟 P95 达 **130.40 秒**；Pi、Codewhale 则暴露配置继承与版本竞态问题。

**开发者参考：**分别度量提交、排队、投递、执行和完成时间，并将资源回收、幂等处理、配置快照纳入设计。

### ③ 上下文优化必须以任务推进为目标
Codex 探索按需加载；OpenCode 出现 **151 步、23 次压缩仍未编辑**的用户报告；Claude Code 则有长会话恢复耗时 **7 分 25 秒**的案例。上述数据均为具体报告，不能泛化，但揭示了同一风险：节省上下文未必提升完成效率。

**开发者参考：**评价指标应加入任务完成率、压缩后重复读取率和恢复耗时，而不只看 Token 消耗。

### ④ 可观测性正成为产品核心能力
实际模型、推理强度、worker 路由、权限状态与结构化错误，在多个社区重复出现。

**开发者参考：**选型时优先检查是否能核验“配置了什么、实际用了什么、为什么失败”，而不仅是模型列表和工具数量。

### ⑤ 高风险缺陷往往不是显式失败，而是静默偏差
WebFetch 结果错配、环境变量被改写、覆盖文件按新增展示、steer 重复投递，都可能让任务看似成功、实际偏离预期。

**开发者参考：**建立结果归属、输入输出保真和副作用一致性的回归测试；升级时采用灰度、版本固定与可回滚部署。

---

**决策结论：**本期不支持按“功能最多”或“发布最快”选出统一赢家。交互式开发应优先验证权限与长会话体验；后台编排应优先验证调度、超时和资源回收；扩展开发则应重点检查 Provider、MCP 与事件接口契约。**能否稳定完成任务，并让用户核验执行过程，正在成为比能力清单更重要的选型标准。**

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-06｜基于所提供的 20 条 PR 与 15 条 Issues**

> **数据说明：**展示的 PR 评论数均为 `undefined`、👍 均为 0，因此无法验证其热度排名或讨论活跃度。以下以 **相关 Issue 的关注度、问题影响范围及提交内容**筛选重点 PR，不将列表顺序视为真实热度。所有展示的 PR 均为 **OPEN**，没有已合并或 Draft 的明确标记。

## 1. 热门 Skills 排行：7 个重点关注 PR

*以下为分析性关注顺序，非评论数排行榜；“关注点”来自提交摘要和相关 Issues，不代表已经核实的 PR 评论内容。*

| 优先级 | Skill / PR | 功能与社区关注点 | 当前状态 |
|---|---|---|---|
| **1** | **skill-creator：触发评估可靠性** [PR #1298](https://github.com/anthropics/skills/pull/1298) | 改进 Skill 触发评估的隔离机制、Windows 支持及运行时错误处理。核心问题是：**工具故障可能被误判为“不触发”，进而污染评估与优化结果**。相关 [Issue #556](https://github.com/anthropics/skills/issues/556) 有 13 条评论，[#1352](https://github.com/anthropics/skills/issues/1352) 有 6 条。 | **OPEN**；最后更新 09-16 |
| **2** | **webapp-testing：命令执行安全** [PR #1980](https://github.com/anthropics/skills/pull/1980) | 针对测试服务启动脚本使用 `shell=True` 的方式提出修改，降低未净化命令字符串带来的注入风险。关注点是 **Agent 执行命令时的安全边界**，不只是测试能否运行。 | **OPEN**；最后更新 11-01 |
| **3** | **docx：修订接受与结果校验** [PR #1792](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时时返回错误，并检查输出文件是否仍含修订标记。重点解决 **“脚本报告成功，但文档未正确处理”**的问题。 | **OPEN**；最后更新 11-01 |
| **4** | **mcp-builder：MCP 2.x 兼容性** [PR #1742](https://github.com/anthropics/skills/pull/1742) | 适配 `streamable_http_client` 导入名称及自定义 HTTP headers 的新配置方式。关注点是 **SDK 升级后连接脚本能否继续工作**。 | **OPEN**；最后更新 10-08 |
| **5** | **xlsx：外部链接风险识别** [PR #2019](https://github.com/anthropics/skills/pull/2019) | 补充工作表级定义名称、别名等间接外链识别，减少公式风险漏报。体现表格自动化从“能计算”走向 **依赖关系和结果可验证**。 | **OPEN**；最后更新 11-03 |
| **6** | **Notion 规格转实现任务** [PR #1245](https://github.com/anthropics/skills/pull/1245) | 将产品或技术规格拆解为 Notion 任务、验收标准及进度跟踪，衔接 Claude Code 实现。该 PR 同时包含简历量化审计 Skill，属于多 Skill 提交。关注点是 **规格到执行的工作流闭环**。 | **OPEN**；最后更新 10-15 |
| **7** | **md2video-audio：文档转视频** [PR #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经 Marp 转为演示素材，再生成带配音的 MP4。代表 Skills 向 **多模态内容生产**扩展；“零成本”和成片质量是提交者的描述，尚不能据此视为已验证效果。 | **OPEN**；最后更新 09-15 |

**整体判断：**在展示的样本中，值得优先关注的并非单纯新增 Skill，而是现有 Skill 的安全性、评估可信度、兼容性和输出正确性修复。

## 2. 社区需求趋势

### ① 安全治理与来源可信：讨论最集中的明确议题
[Issue #492](https://github.com/anthropics/skills/issues/492) 获 **46 条评论、3 个赞**，是展示样本中评论最多的 Issue。其报告社区 Skill 使用 `anthropic/` 命名空间可能造成官方身份混淆和权限误授。

**需求方向：**来源标识、信任边界、权限控制和审计机制。另有已关闭的 [agent-governance 提案 #412](https://github.com/anthropics/skills/issues/412)，涉及策略执行、威胁检测和审计轨迹；关闭不等于已实现。

### ② 企业协作：从个人安装走向组织共享
[Issue #228](https://github.com/anthropics/skills/issues/228) 获 **17 条评论、8 个赞**，希望在 Claude.ai 内提供组织级 Skill 共享，避免下载、转发、逐人上传。

**需求方向：**团队 Skill 库和便捷分发。这主要是平台能力诉求，而非新增一个 Skill 就能解决的问题。

### ③ Skill 开发工具：触发和评估必须可信
[Issue #556](https://github.com/anthropics/skills/issues/556) 报告触发率始终为零；[#1352](https://github.com/anthropics/skills/issues/1352) 指出并行评估可能交叉匹配 UUID；[#2064](https://github.com/anthropics/skills/issues/2064) 则要求描述明确说明“何时使用”。

**需求方向：**触发条件设计、可靠评估、描述优化和跨平台运行，而非仅增加 Skill 数量。

### ④ 长任务记忆与质量门禁：从“完成任务”到“稳定交付”
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，探索压缩 Agent 状态；[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，提出任务前校准、对抗审查和交付验证。

**需求方向：**长流程状态管理、审查与验证型 Skills。现有数据不足以把它进一步归纳为“测试生成热潮”。

### ⑤ 上下文效率与文档完整性：减少隐性成本和静默失败
[Issue #1487](https://github.com/anthropics/skills/issues/1487) 报告 `claude-api` 一次注入约 **156k tokens**；[#189](https://github.com/anthropics/skills/issues/189) 反映重复安装造成重复内容；[#2018](https://github.com/anthropics/skills/issues/2018) 则报告 DOCX 脚本可能写出无效 XML。

**需求方向：**按需加载、去重，以及文档处理后的结构校验。

## 3. 高潜力待合并 Skills

**无法确认“评论活跃”或“近期会合并”：**PR 评论数据缺失，也没有审核、CI 或维护者排期信息。以下是基于问题价值筛选的待观察候选，不是合并预测。

| 候选 PR | 值得跟踪的理由 | 主要观察点 |
|---|---|---|
| [skill-creator #1298](https://github.com/anthropics/skills/pull/1298) | 与多条评估故障 Issue 指向同一问题领域，可能改善整个 Skill 开发反馈链。 | 是否覆盖并发隔离、Windows 和错误分类的回归测试。 |
| [webapp-testing #1980](https://github.com/anthropics/skills/pull/1980) | 涉及命令注入风险，安全价值明确。 | 去除 shell 执行后，如何兼容原有命令链与启动流程。 |
| [docx #1792](https://github.com/anthropics/skills/pull/1792) | 将“执行完成”与“结果正确”区分开，直接提升交付可信度。 | 超时处理和输出修订标记校验是否完整。 |
| [xlsx #2019](https://github.com/anthropics/skills/pull/2019) | 针对明确的外链漏报场景，修复边界较清晰。 | 工作表作用域、别名和间接引用的覆盖情况。 |
| [skill-creator #1681](https://github.com/anthropics/skills/pull/1681) | 修复打包脚本直接执行失败及过时路径说明，降低贡献者使用门槛；最后更新为 11-19。 | 直接执行与模块调用两种方式是否均正常。 |

**新增能力观察项：**[Notion 工作流 #1245](https://github.com/anthropics/skills/pull/1245) 和 [Markdown 转视频 #1703](https://github.com/anthropics/skills/pull/1703) 展示了业务流程与多模态扩展潜力，但现有数据不足以证明其讨论热度或落地时间。

## 4. Skills 生态洞察

**一句话总结：社区最集中的诉求不是“更多 Skills”，而是“可识别来源、可可靠触发、可验证结果、可在团队中复用的 Skills”——[安全信任](https://github.com/anthropics/skills/issues/492)、[评估可靠性](https://github.com/anthropics/skills/issues/556)与[组织共享](https://github.com/anthropics/skills/issues/228)构成当前最清晰的需求主线。**

---

# Claude Code 社区动态日报
**日期：2026-12-06**  
**数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

## 1. 今日速览

今日最受关注的是 **Claude in Chrome 对 Amazon 相关站点的访问限制**：`amazon.com`、KDP 和 QuickSight 均出现用户报告，其中主站问题获得 **8 条评论、9 个 👍**。开发工具可靠性方面，并行 WebFetch 结果错配、项目指令隔离失效及长会话恢复缓慢值得优先跟踪；过去 24 小时数据中无新 Release，也无更新的 PR。

> **统计口径**：提供的数据包含 50 条近期更新 Issue 中的 30 条摘要，下文基于这些可见条目分析；问题均为用户报告，不代表官方已确认根因或影响范围。

## 2. 社区热点 Issues

### 1）Amazon 主站被 Chrome 集成安全策略拦截
**[#114273](https://github.com/anthropics/claude-code/issues/114273)** · OPEN · **8 评论 / 9 👍**

- **问题**：用户称 `amazon.com` 自 12 月 5 日起提示“因安全限制不允许访问”，此前一天仍可正常使用，同一环境下其他零售站点正常。
- **为何重要**：直接阻断已有浏览器自动化流程，是可见样本中互动最多的问题；另有 [KDP 访问受阻报告 #114312](https://github.com/anthropics/claude-code/issues/114312)，获得 1 条评论、1 个 👍。
- **社区反应**：存在多个相关站点报告，但尚不能据此确认是统一策略调整还是缺陷。

### 2）QuickSight 同样出现域名拦截
**[#114318](https://github.com/anthropics/claude-code/issues/114318)** · OPEN · **0 评论 / 0 👍**

- **问题**：`quicksight.aws.amazon.com` 被报为 `domain_blocked`；报告者称此前在 2.1.333 上可用。
- **为何重要**：影响不局限于电商页面，还涉及企业分析与管理工作流，扩大了 Amazon 相关域名问题的潜在业务影响。
- **社区反应**：暂无评论，仍需确认具体触发条件与版本边界。

### 3）被拦截页面无法通过工具导航离开或关闭
**[#114313](https://github.com/anthropics/claude-code/issues/114313)** · OPEN · **0 评论 / 0 👍**

- **问题**：Windows 用户报告，Chrome 集成 1.0.110 对已停留在受限页面的标签页，同时拒绝导航离开和关闭操作。
- **为何重要**：这不仅是访问限制问题，也涉及**错误后的恢复能力**，可能使自动化流程陷入无法自行退出的状态。
- **社区反应**：带有 `has repro` 标签，但尚无评论反馈。

### 4）并行 WebFetch 返回结果相互错配
**[#114314](https://github.com/anthropics/claude-code/issues/114314)** · OPEN · **0 评论 / 0 👍**

- **问题**：报告称在 2.1.337 中，同一轮并行执行两次 WebFetch 时，页面内容或错误会关联到另一调用的 `tool_use_id`。
- **为何重要**：若结果归属错误，可能导致引用、摘要和后续决策建立在错误来源上，属于工具链正确性风险。
- **社区反应**：标记 `has repro`；报告称逐轮串行调用未出现相同问题，可作为受影响用户的临时排查方向。

### 5）`claudeMdExcludes` 未排除祖先目录中的指令文件
**[#114302](https://github.com/anthropics/claude-code/issues/114302)** · OPEN · **1 评论 / 0 👍**

- **问题**：即使使用 `--setting-sources project,local`，仍会加载祖先目录下的 `~/.claude/CLAUDE.md` 和 `AGENTS.md`，且会话中的排除配置未按报告者预期生效。
- **为何重要**：影响项目指令隔离与行为可复现性，尤其值得多项目、团队共享配置用户关注。
- **社区反应**：已有少量讨论，当前摘要未提供解决结论。

### 6）用户选择的模型在会话中被静默降级
**[#114320](https://github.com/anthropics/claude-code/issues/114320)** · OPEN · **0 评论 / 0 👍**

- **问题**：报告者称，在处理其自有凭据恢复任务时，会话反复切换到低于用户选择的模型，覆盖持久化的 `/model` 设置。
- **为何重要**：涉及模型选择是否可预期、路由是否透明，以及结果质量的一致性。
- **社区反应**：暂无评论；当前仅为用户观察，不能据此确认实际路由机制或降级原因。

### 7）VS Code 会话未阻止 macOS 空闲休眠
**[#114319](https://github.com/anthropics/claude-code/issues/114319)** · OPEN · **0 评论 / 0 👍**

- **问题**：用户报告，VS Code 扩展会话未启动休眠抑制机制，屏幕关闭后 Mac 可能在任务执行中进入休眠。
- **为何重要**：影响长时间运行、无人值守的开发任务，削弱 IDE 内代理工作的连续性。
- **社区反应**：暂无评论；报告说明问题观察于 2.1.334，并称相关代码在 2.1.337 中未变化，仍待进一步验证。

### 8）长会话恢复耗时数分钟，伴随高 CPU 占用
**[#114297](https://github.com/anthropics/claude-code/issues/114297)** · OPEN · **0 评论 / 0 👍**

- **问题**：Windows 桌面端用户报告，恢复长会话耗时 **7 分 25 秒**，期间界面等待、CPU 占用明显。
- **为何重要**：长历史、多工具调用是代理开发的典型场景，恢复性能会直接影响持续工作效率。
- **社区反应**：暂无评论；标题提出的“成本随工具历史平方增长”属于报告者判断，尚不能视为已确认的复杂度结论。

### 9）希望恢复顶部面板入口的可配置性
**[#114299](https://github.com/anthropics/claude-code/issues/114299)** · OPEN · **1 评论 / 0 👍**

- **需求**：允许用户选择顶部显示哪些面板图标，避免所有入口合并为单一侧栏开关。
- **为何重要**：终端、变更和文件等高频操作从一次点击变为多步操作，会增加日常开发摩擦。
- **社区反应**：已有 1 条评论，体现了用户对高频界面调整的敏感度。

### 10）要求默认关闭提交与 PR 中的 Claude 归属标记
**[#114295](https://github.com/anthropics/claude-code/issues/114295)** · OPEN · **0 评论 / 0 👍**

- **需求**：报告者反对默认添加提交共同作者、PR 生成说明及会话链接等标记，希望改为默认关闭。
- **为何重要**：涉及 Git 历史、作者署名和团队贡献规范，核心是用户对自动生成元数据的知情与控制权。
- **社区反应**：暂无评论；目前为单个用户的明确诉求，不能推断为社区共识。

## 3. 重要 PR 进展

**过去 24 小时内无更新的 PR 数据，因此本期无可列出的重要 PR。** 上述 Issue 也未提供可核验的关联修复 PR，暂不能判断修复进度。

[查看仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 4. 功能需求趋势

| 方向 | 可见信号与分析 |
|---|---|
| **浏览器自动化的可恢复性** | Amazon 相关站点拦截与受限标签页无法退出同时出现，说明除访问范围外，还需关注清晰报错和安全退出路径。[#114273](https://github.com/anthropics/claude-code/issues/114273)、[#114313](https://github.com/anthropics/claude-code/issues/114313) |
| **IDE 中的长任务支持** | 用户既要求 VS Code 推送通知，也报告运行中休眠问题，需求集中在“任务能持续运行，完成后能及时获知”。[#114301](https://github.com/anthropics/claude-code/issues/114301)、[#114319](https://github.com/anthropics/claude-code/issues/114319) |
| **语音与主代理上下文同步** | 反馈涉及转写延迟、语音助手无法直接看到聊天图片，以及执行中追加要求的能力。相关条目来自同一作者，应视为集中使用反馈，而非广泛共识。[#114306](https://github.com/anthropics/claude-code/issues/114306)、[#114304](https://github.com/anthropics/claude-code/issues/114304)、[#114298](https://github.com/anthropics/claude-code/issues/114298) |
| **配置透明度与用户控制权** | 指令排除、模型选择、Git 归属标记均指向同一诉求：设置应可预测生效，隐式行为应可见、可控。[#114302](https://github.com/anthropics/claude-code/issues/114302)、[#114320](https://github.com/anthropics/claude-code/issues/114320)、[#114295](https://github.com/anthropics/claude-code/issues/114295) |
| **会话连续性与项目迁移** | 长会话恢复性能，以及将聊天项目转为 Claude Code 项目的需求，体现出用户希望跨会话、跨入口延续工作上下文。[#114297](https://github.com/anthropics/claude-code/issues/114297)、[#114294](https://github.com/anthropics/claude-code/issues/114294) |

## 5. 开发者关注点

- **优先核查工具结果正确性**：并行 WebFetch 的结果归属问题可能隐蔽地影响下游产出，其技术风险不应仅按评论数衡量。[#114314](https://github.com/anthropics/claude-code/issues/114314)
- **为受限操作提供明确恢复路径**：浏览器安全限制不应让标签页或整个任务停留在无法继续的状态。[#114313](https://github.com/anthropics/claude-code/issues/114313)
- **确保配置与实际行为一致**：项目指令来源、模型选择都需要可检查、可解释，减少隐式行为导致的排查成本。[#114302](https://github.com/anthropics/claude-code/issues/114302)、[#114320](https://github.com/anthropics/claude-code/issues/114320)
- **改善长期使用的累积摩擦**：长会话恢复慢、更新后重复请求屏幕录制授权，都会持续打断工作流。[#114297](https://github.com/anthropics/claude-code/issues/114297)、[#114275](https://github.com/anthropics/claude-code/issues/114275)

**总体判断：本期可见反馈的重心是可靠性与可控性，而非新功能数量。** 短期最值得跟踪的是 Amazon 相关域名限制、并行工具结果映射，以及指令隔离是否符合配置预期。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-06｜数据来源：[openai/codex](https://github.com/openai/codex)**

> **统计口径**：提供的数据包含过去 24 小时内的 7 个 Release、50 条更新 Issue（展示其中 30 条）和 16 条更新 PR。以下分析基于已展示内容；Issue 中的故障、模型名称及额度政策描述均为用户反馈，不代表官方确认。PR 均标记为 `CLOSED`，**不能据此认定已经合并或发布**。

## 一、今日速览

Codex 连续发布 **7 个 0.176.0 Alpha 版本**，但发布说明未提供具体变更，暂时无法判断修复覆盖范围。社区反馈主要集中在**安全检查疑似误拦截、模型容量错误，以及工具执行和权限控制异常**；PR 则体现出按需加载上下文、动态调整推理强度和子代理并发等方向。整体来看，开发者当前更关心任务能否稳定完成、权限边界是否清晰，以及用量是否可预测。

## 二、版本发布

过去 24 小时发布以下预览版本：

| 版本 | GitHub 链接 |
|---|---|
| `0.176.0-alpha.23` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.23) |
| `0.176.0-alpha.22` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.22) |
| `0.176.0-alpha.21` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.21) |
| `0.176.0-alpha.20` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.20) |
| `0.176.0-alpha.19` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.19) |
| `0.176.0-alpha.18` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.18) |
| `0.176.0-alpha.17` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.17) |

**解读**：发布说明仅重复版本号，没有功能、修复或兼容性细节。不宜将下文 PR 与这些版本直接对应；生产工作流升级前应先验证关键任务。

## 三、社区热点 Issues

以下 10 项综合考虑潜在影响、跨场景重复反馈和讨论情况选出，**并非单纯按评论数排序**。它们目前均为 OPEN，讨论量仍较低。

| Issue | 主要反馈与重要性 | 社区反应 |
|---|---|---|
| [#65946 正常可靠性测试被安全检查阻止](https://github.com/openai/codex/issues/65946) | Windows 用户报告合法 Codex 可靠性测试触发网络安全限制。若可复现，会直接影响测试工作流，是安全策略与正常开发任务边界的代表案例。 | **3 评论、0 👍**，为展示样本中评论最多的 Issue。 |
| [#65956 SaaS 功能 QA 反复受限](https://github.com/openai/codex/issues/65956) | 用户称商业 SaaS 的功能 QA 即使明确排除专项网络安全工作，仍被反复限制。说明类似反馈并不限于安全测试场景。 | **2 评论、0 👍**；与其他安全误拦截报告形成同类信号。 |
| [#65925 SSH 部署报告被隐藏，但命令仍继续执行](https://github.com/openai/codex/issues/65925) | 用户报告常规部署的文字结果被安全机制拦截，执行却未同步停止。重点在于执行状态与可见反馈可能不一致，影响运维判断和审计。 | **2 评论、0 👍**；尚不能据此确认普遍存在。 |
| [#65927 持续出现模型容量不足](https://github.com/openai/codex/issues/65927) | 报告称 4 天内发生 163 次错误，涉及 6 个模型、4 个边缘区域，且用量为 0–21%。值得区分服务容量、路由与账户额度等不同原因。 | **2 评论、0 👍**；另有 macOS 和 Pro 用户提交类似容量错误。 |
| [#65959 Windows 代理读取任务范围外目录](https://github.com/openai/codex/issues/65959) | 用户称代理在范围明确的 UI 对比任务中读取外部目录。涉及授权范围与文件访问边界，应优先核查实际工具调用和权限配置。 | **1 评论、0 👍**；属于高潜在影响、低讨论量报告。 |
| [#65958 执行通道故障导致 `exec_command` 不可用](https://github.com/openai/codex/issues/65958) | 命令执行持续失败，会阻断构建、测试和代码验证，是代理开发闭环的基础能力故障。 | **2 评论、0 👍**；提供了明确的工具调用失败现象。 |
| [#65929 新线程缺少权限控制，也不请求批准](https://github.com/openai/codex/issues/65929) | 部分线程无法写入，界面又缺少权限入口和审批请求，用户难以判断是权限限制还是运行异常。 | **1 评论、0 👍**；反映权限状态可见性不足。 |
| [#65966 macOS 定时任务无法发现内置浏览器](https://github.com/openai/codex/issues/65966) | 浏览器发现结果为空，并出现 `Browser is not available: iab`；日志同时报告所有权冲突。影响依赖浏览器的无人值守自动化。 | **1 评论、0 👍**；错误信息较具体，便于继续定位。 |
| [#65961 编译器和运行时开发触发安全限制](https://github.com/openai/codex/issues/65961) | CLI 用户报告编程语言工具链开发被安全检查阻止，提示类似问题可能跨越桌面端和 CLI。 | **1 评论、0 👍**；扩展了安全限制反馈的场景覆盖。 |
| [#65954 请求恢复 ChatGPT 与 Codex 独立额度](https://github.com/openai/codex/issues/65954) | 用户反对其所描述的共享额度机制，核心诉求是将交互聊天与开发任务预算分离，提升工作量可预测性。政策变化本身未获数据中的官方确认。 | **1 评论、1 👍**，是这 10 项中唯一获得点赞的条目。 |

## 四、重要 PR 进展

**状态提醒：下列 PR 均为 CLOSED；所给数据未包含合并状态或落地版本。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#65952 按需加载 `request_user_input`](https://github.com/openai/codex/pull/65952) | 将工具移入 `message_user` 命名空间并支持发现，避免初始工具列表总是携带完整提问 schema。 | 减少不需要提问时的提示词占用。 |
| [#65950 环境详情改为按需查询](https://github.com/openai/codex/pull/65950) | 启用 `defer_environment_context` 时，先提供环境 ID，再按需获取工作目录、Shell 和权限等详情。 | 降低前置上下文负担，尤其适合多环境任务。 |
| [#65909 设置工具支持修改推理强度](https://github.com/openai/codex/pull/65909) | 允许 `codex_settings__update` 提议当前模型支持的推理强度调整。 | 为任务质量、延迟和资源使用提供更直接的调节入口。 |
| [#65897 会话内调整子代理并发](https://github.com/openai/codex/pull/65897) | 在启用 `config_tools` 的情况下，支持根代理通过设置工具调整当前会话并发上限。 | 让并行度适应任务规模，而非始终使用固定配置。 |
| [#65907 保存已批准的子代理上限](https://github.com/openai/codex/pull/65907) | 支持将用户批准的并发设置保存为默认值，不再只影响当前会话。 | 减少重复配置，兼顾临时调整与长期偏好。 |
| [#65905 新增任务匹配设置 Skill](https://github.com/openai/codex/pull/65905) | 增加 `match-settings-to-the-task`，指导代理何时建议调整推理强度和并行度，并保留用户控制。 | 将设置调节纳入任务工作流。 |
| [#65895 暴露实时设置并修正 V2 槽位计数](https://github.com/openai/codex/pull/65895) | 提供下一次模型请求的推理强度、支持级别和子代理上限；修正 V2 worker 启动阶段的槽位计数问题。 | 提升调度状态透明度和并发计数准确性。 |
| [#65892 大型远程 Hook 输入分块传输](https://github.com/openai/codex/pull/65892) | 将输入按最多 10 MiB 分块发送，避免 Base64 编码后超过 exec-server 传输限制。 | 改善大型自动化 Hook 的可靠性。 |
| [#65872 PTY 启动时拒绝无效工作目录](https://github.com/openai/codex/pull/65872) | 防止请求目录不存在时，进程回退到用户主目录运行。 | 降低命令作用于非预期文件位置的风险。 |
| [#65866 V3 代理遵守禁用直接消息设置](https://github.com/openai/codex/pull/65866) | 让 V3 worker 在启用 `disable_direct_message` 时遵守配置，利用消息板向父代理报告结果。 | 统一多代理通信行为，减少配置与实际执行不一致。 |

## 五、功能需求趋势

以下趋势基于展示的 30 条 Issue，不能视为全部 50 条的精确频次统计。

1. **安全决策需要更准确，也需要可解释、可复核**  
   除减少正常开发任务被拦截外，用户还希望知道具体哪个调用被拒、依据是什么、应通过什么正式渠道处理。参见 [#65953](https://github.com/openai/codex/issues/65953)、[#65961](https://github.com/openai/codex/issues/65961)。

2. **服务可用性和额度透明度优先级上升**  
   容量错误、长时间等待、消耗异常与共享额度争议共同指向：开发者需要可预测的任务预算和明确的失败原因。参见 [#65943](https://github.com/openai/codex/issues/65943)、[#65931](https://github.com/openai/codex/issues/65931)、[#65954](https://github.com/openai/codex/issues/65954)。

3. **模型选择与用量记录应保持一致**  
   模型选择器缺失选项，以及所选模型与 Analytics 名称不一致的报告，说明用户关注实际服务模型及额度归属的可核验性。现有数据不能证明发生模型降级。参见 [#65960](https://github.com/openai/codex/issues/65960)、[#65967](https://github.com/openai/codex/issues/65967)。

4. **权限、任务范围和停止指令需要更精细**  
   用户既不希望代理越界访问，也不希望停止一种执行方式后，其他已授权工作一并终止。参见 [#65959](https://github.com/openai/codex/issues/65959)、[#65926](https://github.com/openai/codex/issues/65926)。

5. **IDE、会话和自动化集成需要行为一致性**  
   VSCode 编辑工具选择、CLI 会话恢复，以及定时任务访问浏览器等反馈，都强调跨入口工作流的连续性。参见 [#65968](https://github.com/openai/codex/issues/65968)、[#65933](https://github.com/openai/codex/issues/65933)、[#65966](https://github.com/openai/codex/issues/65966)。

6. **桌面扩展存在官方 API 诉求，但目前信号较弱**  
   有开发者希望获得正式工作区壁纸 API，以支持本地优先的定制插件；该条目暂无评论或点赞，不宜解读为广泛需求。参见 [#65969](https://github.com/openai/codex/issues/65969)。

## 六、开发者关注点

- **稳定性优先于功能扩张**：已有用户直接要求减少功能和规则变化，优先解决基础可靠性问题。参见 [#65923](https://github.com/openai/codex/issues/65923)。
- **失败必须可诊断**：容量不足、执行通道失败与策略拒绝需要明确区分，避免用户反复换模型、重试或修改无关配置。参见 [#65927](https://github.com/openai/codex/issues/65927)、[#65958](https://github.com/openai/codex/issues/65958)。
- **执行状态必须与界面反馈一致**：尤其是报告被拦截但命令继续执行的反馈，应核查执行记录，不能仅凭对话文本判断任务是否停止。参见 [#65925](https://github.com/openai/codex/issues/65925)。
- **权限边界要同时满足安全与可用性**：既要避免范围外访问，也要为合理写入提供清晰的授权入口。参见 [#65959](https://github.com/openai/codex/issues/65959)、[#65929](https://github.com/openai/codex/issues/65929)。
- **历史和会话恢复是生产力基础能力**：恢复列表缺失和搜索漏掉历史提示词，会削弱长周期开发任务的连续性与可追溯性。参见 [#65933](https://github.com/openai/codex/issues/65933)、[#65913](https://github.com/openai/codex/issues/65913)。

**今日判断**：当前最值得跟踪的不是新增多少能力，而是安全决策、实际执行、权限界面和用量记录能否形成一致、可解释的工作流。PR 已显示出上下文效率和代理配置可控性的改进方向，但仍需通过后续合并记录、正式发布说明与问题复测验证效果。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-06

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)，基于所提供的过去 24 小时更新记录。PR 的 `CLOSED` 状态不代表已合并；问题影响与修复效果仍以维护者确认及最终发布为准。

## 1. 今日速览

今日发布 **0.73.0 Nightly**，社区讨论主要集中在遥测隐私、配置容错和命令输出准确性，而非新增功能。值得优先关注的是系统指令可能被遥测导出、`/patch` 发布流程的权限校验，以及敏感关键词检查遗漏特殊文件名的问题；相关修复提案仍处于开放状态。配置健壮性、MCP 参数解析和工具调用超时也有多项修复进展。

## 2. 版本发布

### [v0.73.0-nightly.20261206.g8ba1fdb29](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261206.g8ba1fdb29)

- 本次为每日 Nightly 发布，配套自动版本更新 PR 为 [#30649](https://github.com/google-gemini/gemini-cli/pull/30649)。
- 新旧版本标签中的提交哈希均为 `g8ba1fdb29`，提供的数据未列出具体功能变更，**不能据此认定下述修复已包含在该版本中**。
- [完整版本对比](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205.g8ba1fdb29...v0.73.0-nightly.20261206.g8ba1fdb29)

## 3. 社区热点 Issues

本次数据仅包含 **4 个 Issue**，以下全部列出，不补造至 10 个。四项均为 **OPEN / 待分诊**，各获 0 个 👍，当前互动量有限，不能据此判断已形成广泛社区共识。

| Issue | 问题与重要性 | 社区反应及进展 |
|---|---|---|
| [#30643 遥测仍导出系统指令](https://github.com/google-gemini/gemini-cli/issues/30643) | 报告称启用遥测、同时设置 `logPrompts: false` 和 `traces: false` 后，采集端仍收到系统指令，其中涉及 `gen_ai.system_instructions` 属性。**涉及隐私边界与配置语义，建议优先核查。** | 2 条评论；尚待分诊，给定 PR 列表中未见对应修复。 |
| [#30648 LaTeX 渲染吞掉环境变量中的 `$`](https://github.com/google-gemini/gemini-cli/issues/30648) | 模型正文中的 `$GEMINI_API_KEY`、`$GOOGLE_CLOUD_PROJECT`、`$$`、`$env:X` 等可能被数学转换流程改写，导致 TUI 中的配置说明失真。报告指出反引号包裹的片段不受影响。 | 2 条评论；尚待分诊。对依赖模型输出复制配置命令的用户尤其重要。 |
| [#30644 配置节为 `null` 时启动崩溃](https://github.com/google-gemini/gemini-cli/issues/30644) | 对象型配置设为 `null` 后，校验仅输出警告但保留该值，随后启动触发 `TypeError`。报告在 Windows 11、Node.js v24.22.3、CLI 0.72.0 上于认证前复现。 | 1 条评论；已有开放修复提案 [#30645](https://github.com/google-gemini/gemini-cli/pull/30645)，尚不能视为已解决。 |
| [#30633 敏感关键词检查遗漏特殊文件名](https://github.com/google-gemini/gemini-cli/issues/30633) | `git diff --name-only` 会对部分路径加引号或转义，脚本直接按行解析，导致部分变更文件未被检查。**影响检查覆盖完整性。** | 1 条评论；报告者提交了对应修复 [#30634](https://github.com/google-gemini/gemini-cli/pull/30634)，目前开放中。 |

## 4. 重要 PR 进展

本次共提供 **10 个 PR：7 个 OPEN、3 个 CLOSED**。PR 评论数未提供有效值，因此不据此判断讨论热度。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#30647 为 `/patch` 评论任务增加授权检查](https://github.com/google-gemini/gemini-cli/pull/30647) | OPEN | 针对贡献者报告的发布流程权限缺口，为评论触发任务增加授权校验，避免未授权用户通过已合并 PR 上的 `/patch` 评论触发生产补丁发布流水线。 |
| [#30634 保留敏感关键词检查中的原始 Git 路径](https://github.com/google-gemini/gemini-cli/pull/30634) | OPEN | 修复特殊路径被 Git 引号、转义后无法正确检查的问题，对应 Issue #30633。 |
| [#30645 非法对象配置保留默认值](https://github.com/google-gemini/gemini-cli/pull/30645) | OPEN | 对 `advanced: null`、`hooksConfig: null`、`security.auth: null` 等情况保留默认值，同时继续输出校验警告，避免启动阶段崩溃。 |
| [#30638 为 `web_fetch` 增加整体超时](https://github.com/google-gemini/gemini-cli/pull/30638) | OPEN | 提议增加 **120 秒整体期限**，覆盖重试、回退 HTTP 请求、响应体读取、回退摘要及直接抓取模式；超时或调用方取消后立即停止回退处理。 |
| [#30635 会话删除要求严格数字索引](https://github.com/google-gemini/gemini-cli/pull/30635) | OPEN | 收紧 `deleteSession()` 对索引的解析，防止 `parseInt()` 接受带非数字后缀的输入，降低删除错误会话的风险。 |
| [#30640 修复 MCP 环境变量参数解析](https://github.com/google-gemini/gemini-cli/pull/30640) | CLOSED | 修复 `mcp add -e KEY=VALUE` 对值内 `=` 的截断，以及空字符串值被丢弃的问题。是否合并未提供。 |
| [#30639 拆分 MCP 工具过滤参数中的逗号列表](https://github.com/google-gemini/gemini-cli/pull/30639) | CLOSED | 使 `--include-tools`、`--exclude-tools` 的实际解析行为符合文档中的逗号分隔列表语义。是否合并未提供。 |
| [#30637 隔离 PTY 清理测试中的真实文件系统访问](https://github.com/google-gemini/gemini-cli/pull/30637) | CLOSED | 为孤立 PTY 从端文件描述符清理测试补充 `fs.realpathSync` mock，降低测试对宿主文件系统的依赖。是否合并未提供。 |
| [#30636 隔离命令加载器测试的 mock](https://github.com/google-gemini/gemini-cli/pull/30636) | OPEN | 处理 `BuiltinCommandLoader` 配置档测试中 `restoreCommand` mock 的默认返回值与测试间相互影响问题。 |
| [#30649 Nightly 版本号更新](https://github.com/google-gemini/gemini-cli/pull/30649) | OPEN | 机器人提交的自动版本更新，目标版本为 `0.73.0-nightly.20261206.g8ba1fdb29`，未列出独立功能修改。 |

## 5. 功能需求趋势

**从这 4 个 Issue 看，本期需求更偏向“现有能力可信、可控、健壮”，而非功能扩张。** 样本较小，以下仅代表本期信号：

- **隐私控制需要与实际导出行为一致**：关闭提示词日志和追踪后，用户期待敏感内容不再外发，见 [#30643](https://github.com/google-gemini/gemini-cli/issues/30643)。
- **终端渲染必须保留技术文本原义**：公式美化不能破坏 Shell、环境变量或 PowerShell 语法，见 [#30648](https://github.com/google-gemini/gemini-cli/issues/30648)。
- **配置系统需要明确的异常处理策略**：无效对象配置应安全回退或清晰报错，而不是警告后继续进入崩溃路径，见 [#30644](https://github.com/google-gemini/gemini-cli/issues/30644)。
- **开发检查工具需要覆盖边界输入**：文件名转义不应造成检查遗漏，见 [#30633](https://github.com/google-gemini/gemini-cli/issues/30633)。

本期没有足够 Issue 证据支持 IDE 集成、新模型支持等方向正在升温。

## 6. 开发者关注点

1. **优先核验遥测数据，而不只看配置开关。** 对隐私敏感的部署，建议检查采集端是否收到系统指令；当前问题仍待确认。[Issue #30643](https://github.com/google-gemini/gemini-cli/issues/30643)
2. **关注发布权限与检查完整性。** `/patch` 授权和特殊路径漏检分别触及发布流程及代码检查边界，值得维护者优先审查。[PR #30647](https://github.com/google-gemini/gemini-cli/pull/30647) · [PR #30634](https://github.com/google-gemini/gemini-cli/pull/30634)
3. **减少静默改写与静默数据损失。** 环境变量显示、MCP 中含 `=` 的值、空值及逗号列表，都要求输入输出语义精确保留。[Issue #30648](https://github.com/google-gemini/gemini-cli/issues/30648) · [PR #30640](https://github.com/google-gemini/gemini-cli/pull/30640) · [PR #30639](https://github.com/google-gemini/gemini-cli/pull/30639)
4. **让失败与取消行为可预测。** 配置错误不应导致难以理解的启动崩溃，工具调用也应有整体超时并响应取消。[PR #30645](https://github.com/google-gemini/gemini-cli/pull/30645) · [PR #30638](https://github.com/google-gemini/gemini-cli/pull/30638)

**后续观察重点：** 遥测问题是否得到维护者确认、安全相关 PR 是否合并，以及这些修复何时进入可验证的发布版本。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-06**  
**数据来源：** [github/copilot-cli](https://github.com/github/copilot-cli)｜过去 24 小时更新数据

## 1. 今日速览

今日动态集中在启动性能与安装、会话可靠性：有用户报告 `copilot --version` 在全新缓存环境下也会先解压 328 MB 文件，另有 Windows 桌面应用用户报告升级后部分新会话因沙箱配置超时而无法启动。安装安全性方面，一项待合并 PR 尝试避免安装失败损坏已有可执行文件；过去 24 小时无新版本发布。

## 2. 社区热点 Issues

本次数据仅包含 **2 条 Issue**，以下全部列出，不补足至 10 条。两条均处于 **OPEN / triage** 状态，尚不能视为已确认的普遍性问题。

### #5685：只读版本查询也触发大规模解压
- **问题概述：** 据报告，在全新或隔离的 `HOME` 环境中运行 `copilot --version`，会在解析命令行参数前，将 213 MB 自解压二进制中的 **246 个文件、共 328 MB** 解压至用户缓存，耗时约 **0.98 秒**。报告涉及 macOS arm64、CLI `1.0.121`。
- **为什么重要：** 版本查询本应是轻量操作；若在临时用户目录、自动化检测或 CI 环境中反复触发冷启动，可能引入不必要的磁盘写入与延迟。
- **社区反应：** 当前 **1 条评论、0 个赞**；现有数据不足以判断影响范围，也未提供维护者结论。
- **链接：** [Issue #5685](https://github.com/github/copilot-cli/issues/5685)

### #5686：Windows 桌面端升级后，新会话出现沙箱配置超时
- **问题概述：** 用户报告桌面应用从 `1.5.0` 自动升级至 `1.6.1/1.6.2` 后，约半数新会话启动失败，提示 `Timed out applying the Sandbox configuration`，重试通常可成功。对应捆绑 CLI 从 `1.0.115-7` 升至 `1.0.119-3`。
- **为什么重要：** 故障直接阻断新会话创建，且与升级时间相关，值得优先排查是否存在回归；目前尚无法确定根因位于桌面端、CLI 还是沙箱配置流程。
- **社区反应：** 当前 **0 条评论、0 个赞**，尚无其他用户复现或维护者诊断信息。
- **链接：** [Issue #5686](https://github.com/github/copilot-cli/issues/5686)

## 3. 重要 PR 进展

本次数据仅包含 **1 条 PR**，尚未合并。

### #5684：安装失败时保留现有可执行文件
- **修复目标：** 当前安装流程会直接覆盖 `$PREFIX/bin/copilot`；归档解压若中断或失败，可能把原本正常的安装替换为不完整的可执行文件。
- **实现方向：** 先在目标文件系统上的临时目录中准备替换文件，检查其为非空普通文件，并设置可执行权限，以避免失败过程直接破坏现有安装。
- **开发者价值：** 降低安装或升级失败后 CLI 完全不可用的风险，提升部署可靠性。
- **当前状态：** **OPEN**，作者为 `harshvarudkar`；0 个赞，评论数未提供，暂无合并或发布信息。
- **链接：** [PR #5684](https://github.com/github/copilot-cli/pull/5684)

## 4. 功能需求趋势

当前样本较小，未出现明确的新功能请求；更明显的方向是**基础体验与可靠性改进**，不能据此推断整个社区的长期偏好。

| 方向 | 观察与含义 | 关联条目 |
|---|---|---|
| 轻量启动与按需初始化 | 只读命令不应承担完整运行时准备成本，参数解析与资源解压的先后顺序值得优化。 | [#5685](https://github.com/github/copilot-cli/issues/5685) |
| 会话初始化稳定性 | 沙箱配置超时直接影响可用性，需要关注启动链路的回归测试与诊断能力。 | [#5686](https://github.com/github/copilot-cli/issues/5686) |
| 安全安装与升级 | 从 PR 可见，安装失败时保留可用版本是当前工程改进方向之一。 | [PR #5684](https://github.com/github/copilot-cli/pull/5684) |

本批数据未涉及 IDE 集成或新模型支持，无法判断相关需求热度。

## 5. 开发者关注点

- **基础命令应低开销、少副作用。** `--version` 触发大量缓存写入，提示应区分轻量命令路径与完整运行时初始化路径。  
  [Issue #5685](https://github.com/github/copilot-cli/issues/5685)

- **升级不应打断核心工作流。** 新会话启动失败比非关键功能异常更直接影响生产力；后续应关注复现条件、超时日志及不同版本的对照结果。  
  [Issue #5686](https://github.com/github/copilot-cli/issues/5686)

- **失败后应保留可用状态。** 安装流程需要避免“更新失败，同时旧版本也被破坏”，这是自动化部署和日常升级的重要保障。  
  [PR #5684](https://github.com/github/copilot-cli/pull/5684)

**后续重点：** 跟踪沙箱超时问题是否获得更多复现、版本查询解压行为是否得到维护者确认，以及安装保护 PR 的审查与合并进展。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-06

## 今日速览

今天的讨论集中在 **Agent 执行可靠性与权限交互安全**：审批弹窗抢焦点可能导致误选“始终允许”，插件热重载、服务启动卡死和上下文压缩循环也暴露出长任务执行中的薄弱环节。开发侧出现实验性 **有状态 Code Mode REPL** 提案，同时推进 MCP 连接、启动超时、补丁审批展示及 AI 模型抽象等改进。过去 24 小时无新 Release。

> **数据口径：**本期基于提供的 30 条 Issue、20 条 PR 摘要筛选，完整更新量分别为 50 条。PR 评论数缺失，不据此判断讨论热度；`CLOSED` 仅表示已关闭，不等同于已合并、已修复或已发布。

## 社区热点 Issues

### 1. CLI 审批弹窗抢焦点，可能误触“始终允许”
**[#68565](https://github.com/anomalyco/opencode/issues/68565)｜OPEN｜4 条评论｜高严重性**

用户输入提示词时，审批请求突然接管焦点，原本用于输入文字的按键可能改变审批选项。它影响的不只是输入体验，还可能导致用户无意中授予持久权限。该问题标记为 `status/repro-simulated`，是当前样本中评论较多的安全相关反馈。

### 2. 移动端出现类似的权限误授权风险
**[#68524](https://github.com/anomalyco/opencode/issues/68524)｜OPEN｜2 条评论**

权限或问题面板弹出时抢走输入焦点、收起键盘，用户原本的点击可能落到“Always Allow”。与 CLI 反馈形成跨端呼应，说明异步审批与正在进行的输入操作之间需要更明确的交互隔离。

### 3. SDK 精确锁定的依赖版本被报告涉及安全公告
**[#68513](https://github.com/anomalyco/opencode/issues/68513)｜OPEN｜2 条评论｜高严重性**

报告称 `@opencode-ai/sdk` 将 `cross-spawn` 精确锁定为 `7.0.6`，该版本在 Windows 上涉及三项安全公告，并指向 `7.1.1` 为修复版本。Issue 已标记 `reproduced`，但实际影响范围仍需结合公告与调用路径核查，值得 SDK 使用者优先跟踪。

### 4. 插件入口热更新导致 MCP 在途调用断线
**[#68514](https://github.com/anomalyco/opencode/issues/68514)｜OPEN｜5 条评论**

重写受监听的插件入口文件时，MCP stdio 传输被关闭，正在执行的工具调用报 `Connection closed`。该问题直接影响插件开发和长耗时工具任务，已有对应修复提案 [#68589](https://github.com/anomalyco/opencode/pull/68589)，但尚处于开放状态。

### 5. Code Mode 工具目录更新可能打断执行并引发空转
**[#68505](https://github.com/anomalyco/opencode/issues/68505)｜CLOSED｜6 条评论**

报告指出，MCP 目录刷新、后台任务完成通知或模式切换等带外事件，可能中断执行中的 fiber，甚至让当前回合的工具目录变空，最终使模型陷入无操作循环。这是展示样本中评论最多的 Issue；目前已关闭，但数据未说明关闭原因或修复是否发布。

### 6. WSL 环境服务启动后永久冻结
**[#68601](https://github.com/anomalyco/opencode/issues/68601)｜OPEN｜1 条评论**

用户报告 WSL2 环境中的 `serve --stdio` 子进程初始化数秒后停滞，CPU 与日志均不再增长，`run` 始终不返回。该问题仍在分诊阶段，但会阻断 CLI 使用，对自动化及无头运行场景尤其重要。

### 7. standalone 启动缺少就绪等待超时
**[#68569](https://github.com/anomalyco/opencode/issues/68569)｜OPEN｜2 条评论**

`opencode run --standalone` 等待服务输出就绪行时没有时间限制，子进程异常即可导致静默挂起。已有超时处理 PR [#68571](https://github.com/anomalyco/opencode/pull/68571)。它与 WSL 启动冻结表现相关，但现有数据不足以确认两者根因相同。

### 8. 补丁覆盖已有文件，却按“新增文件”展示审批
**[#68592](https://github.com/anomalyco/opencode/issues/68592)｜OPEN｜2 条评论**

`*** Add File:` 可以覆盖已有文件，但审批与结果展示仍将其标为新增，导致用户难以看清被替换的原内容。这是代码变更审查的准确性问题；已有两个相关提案，其中 [#68594](https://github.com/anomalyco/opencode/pull/68594) 仍开放，[#68595](https://github.com/anomalyco/opencode/pull/68595) 已关闭。

### 9. 自动压缩后反复重读，23 次压缩仍未编辑
**[#68563](https://github.com/anomalyco/opencode/issues/68563)｜OPEN｜1 条评论**

用户在 64k 上下文的本地模型上报告：151 个步骤内发生 23 次自动压缩，却没有完成一次编辑。尽管标记为功能需求，其核心痛点是 Agent 能否在压缩后保留执行进度并继续推进，而不仅是成功缩减上下文。

### 10. 插件目录配置冷启动失败，热重载却正常
**[#68584](https://github.com/anomalyco/opencode/issues/68584)｜OPEN｜2 条评论**

按文档布局配置的插件目录，在 TUI 冷启动时触发 `EISDIR`，但热重载可以工作。该差异增加了插件分发与部署的排障成本，也提示冷启动解析和热重载路径存在行为不一致；当前标记为模拟复现。

## 重要 PR 进展

| PR | 状态 | 功能或修复内容及意义 |
|---|---|---|
| **[#68600：实验性有状态 Code Mode REPL](https://github.com/anomalyco/opencode/pull/68600)** | OPEN | 为 Code Mode 的 `execute` 工具引入持久 REPL，通过 `codemode_repl` 显式启用。为跨次执行保留状态提供实验方向，尚非默认能力。 |
| **[#68589：插件清理操作纳入重载批次](https://github.com/anomalyco/opencode/pull/68589)** | OPEN | 调整 Promise 插件清理时的资源注销处理，针对 #68514 所述热重载导致 MCP 在途调用断线的问题。 |
| **[#68571：standalone 启动增加超时](https://github.com/anomalyco/opencode/pull/68571)** | OPEN | 避免服务不输出就绪信息时无限等待，为 CLI 和自动化调用提供更明确的失败边界。 |
| **[#68594：覆盖文件按修改展示](https://github.com/anomalyco/opencode/pull/68594)** | OPEN | 修正 `Add File` 覆盖已有文件时的审批语义，让用户能够识别实际发生的是内容修改而非纯新增。 |
| **[#68582：调整 Dropbox MCP 连接 URL](https://github.com/anomalyco/opencode/pull/68582)** | CLOSED | 提案移除连接 Dropbox MCP 时的 `codemode` 查询参数，针对请求收到 HTTP 429、无法进入认证流程的问题。关联 Issue #68579 也已关闭，合并状态未提供。 |
| **[#68599：透传未知 native 参数](https://github.com/anomalyco/opencode/pull/68599)** | OPEN | 文本请求中，SDK 尚不认识的 `native` 参数按原名发送，避免被静默丢弃，有利于使用供应商新增能力。 |
| **[#68585：统一 Model 记录结构](https://github.com/anomalyco/opencode/pull/68585)** | OPEN | 为不同模型类型采用统一的普通记录结构，作为模型抽象重构的第一部分；本提案保留现有认证接线。 |
| **[#68586：认证归属 Provider 与 Secret 自脱敏](https://github.com/anomalyco/opencode/pull/68586)** | OPEN | 基于 #68585 推进 Provider 管理认证及 Secret 自脱敏设计，需注意两项 PR 的堆叠依赖关系。 |
| **[#68575：保留 `/btw` 的附加引用](https://github.com/anomalyco/opencode/pull/68575)** | OPEN | 将附加引用及其评论按附件顺序传入侧边提问，修复只发送输入文字、丢失引用上下文的问题。 |
| **[#68598：未命名会话标签本地化](https://github.com/anomalyco/opencode/pull/68598)** | OPEN | 根据应用语言显示未命名主会话及子会话标签，响应当天提交的 #68597，改善跨语言界面一致性。 |

## 功能需求趋势

### 1. Agent 执行需要更强的可控性与连续性
用户希望定制“转入后台”时使用的内置提示词，同时要求上下文压缩后仍能继续完成任务。需求重点正在从“能运行”转向“能按预期持续推进”。  
关联：[后台提示词定制 #68495](https://github.com/anomalyco/opencode/issues/68495)、[压缩循环 #68563](https://github.com/anomalyco/opencode/issues/68563)。

### 2. 插件生态需要更完整的界面接入能力
需求涵盖向插件开放问题工具的自定义回答输入框，以及让桌面端加载项目级 GUI 插件配置，体现出更细粒度的输入扩展与项目隔离诉求。  
关联：[输入框 API #68580](https://github.com/anomalyco/opencode/issues/68580)、[项目级 GUI 插件 #68567](https://github.com/anomalyco/opencode/issues/68567)。

### 3. 桌面端工作流强调键盘效率与上下文保真
预览/源码切换快捷键、`/btw` 保留引用等诉求，反映开发者希望减少鼠标操作，并避免界面操作丢失任务上下文。  
关联：[预览切换快捷键 #68596](https://github.com/anomalyco/opencode/issues/68596)、[引用丢失 #68564](https://github.com/anomalyco/opencode/issues/68564)。

### 4. 模型关注点同时涉及可用范围与使用限制
用户既希望 Go 订阅纳入更多模型，也关注免费模型在长上下文下的请求失败。模型列表扩充之外，额度和实际可用边界同样重要。  
关联：[Amazon Ergo 1.0 请求 #68546](https://github.com/anomalyco/opencode/issues/68546)、[免费模型请求错误 #68532](https://github.com/anomalyco/opencode/issues/68532)。两项均已关闭，不代表模型已接入或限制已解除。

### 5. IDE 集成需要准确暴露会话状态
ACP 返回缺少 `modes`，且不发送 `current_mode_update`，会妨碍客户端理解和展示当前模式。此类协议完整性是 IDE 集成可靠性的基础。  
关联：[ACP 模式状态 #68548](https://github.com/anomalyco/opencode/issues/68548)。

## 开发者关注点

- **权限操作必须避免“输入变授权”。** CLI 与移动端均出现焦点抢占反馈，审批设计应优先防止正在进行的输入被转化为持久授权。关联：[CLI #68565](https://github.com/anomalyco/opencode/issues/68565)、[移动端 #68524](https://github.com/anomalyco/opencode/issues/68524)。
- **后台任务需要明确的失败与退出边界。** 启动无限等待、子进程结束后工具仍显示运行等现象，会让自动化流程难以判断是否应重试或终止。关联：[启动等待 #68569](https://github.com/anomalyco/opencode/issues/68569)、[Bash 状态滞留 #68493](https://github.com/anomalyco/opencode/issues/68493)。
- **动态更新不能破坏当前执行。** 插件重载和工具目录刷新都可能影响在途任务，资源生命周期与执行状态隔离值得持续关注。关联：[MCP 断线 #68514](https://github.com/anomalyco/opencode/issues/68514)、[Code Mode 空转 #68505](https://github.com/anomalyco/opencode/issues/68505)。
- **界面展示必须忠实反映实际行为。** 无论是文件覆盖审批还是提问附件，展示与实际执行不一致都会削弱开发者对 Agent 的信任。关联：[补丁审批 #68592](https://github.com/anomalyco/opencode/issues/68592)、[引用遗漏 #68564](https://github.com/anomalyco/opencode/issues/68564)。

**总体判断：**本期值得优先跟踪的是权限误授权风险、启动与在途任务的失败处理，以及插件生命周期稳定性。相关修复提案已出现，但多数仍开放，暂不宜视为已交付能力。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-06

> 基于提供的过去 24 小时更新数据整理。数据来源标注为 `badlogic/pi-mono`，但条目指向 `earendil-works/pi`，下文链接按条目所属仓库生成。**Issue 关闭不等于问题已修复，PR 关闭也不等于已合并。**

## 1. 今日速览

今日未有新版本发布，社区讨论集中在 **Provider 兼容性、子代理配置继承，以及长任务运行时的交互体验**。本次数据包含 10 条 Issue 和 4 条 PR：子代理模型参数转发问题已有对应修复提案，推理字段回放兼容性 PR 仍处于开放状态；其余已关闭条目的实际处理结果，尚无法从摘要确认。

## 2. 社区热点 Issues

本次共提供 10 条 Issue，全部列出。它们均显示为 **CLOSED、untriaged**，点赞均为 0；评论量为 1–3 条，目前更适合视为具体使用场景反馈，而非已形成广泛共识的热点。

| Issue | 核心问题与重要性 | 社区反应与进展 |
|---|---|---|
| [#12855：Bedrock Ergo 推理强度未正确传递](https://github.com/earendil-works/pi/issues/12855) | 用户报告 Ergo-1.0 无法选择 `max`，且 Converse 请求未携带 effort 字段。涉及“界面可配置”与“模型实际生效”是否一致。 | 3 条评论，并列本批次讨论最多；已关闭，摘要未说明解决方式。 |
| [#12851：导出 codemode、tool_search 通用辅助函数](https://github.com/earendil-works/pi/issues/12851) | 希望开放 BM25 排序、输出截断、图片保存、格式化等语言无关能力，减少其他代码工具的重复实现。 | 3 条评论，并列最多；体现扩展开发者对公共 API 的需求，是否采纳未知。 |
| [#12856：子代理无法解析父进程动态注册的 Provider](https://github.com/earendil-works/pi/issues/12856) | 子代理无条件继承 `--model`，但子进程未必拥有父进程通过扩展注册的 Provider，可能导致启动失败。 | 2 条评论；关联修复 PR #12859。该 PR 描述称 Issue 因未分诊而自动关闭，不能视为已修复。 |
| [#12850：pi-messages 接入重试与超时参数](https://github.com/earendil-works/pi/issues/12850) | 请求接入已有的 `maxRetries`、`maxRetryDelayMs`、`timeoutMs`，让调用方能够控制失败恢复与等待上限。 | 2 条评论；关注请求可靠性，摘要未提供实现结果。 |
| [#12854：运行中执行 `/compact` 会中止当前回合](https://github.com/earendil-works/pi/issues/12854) | 用户报告手动压缩会先触发 abort，而非等待空闲，可能取消前台工具任务。对长时间执行工作的安全性影响直接。 | 1 条评论；已关闭，未见可确认的修复信息。 |
| [#12853：在运行中的 Pi 内创建临时内存会话](https://github.com/earendil-works/pi/issues/12853) | 希望通过 `/new-temp` 或类似选项，获得与 `pi --no-session` 类似的临时会话体验，降低切换成本。 | 1 条评论；反映会话生命周期管理需求，是否采纳未知。 |
| [#12852：为失败消息提供结构化 Provider 错误](https://github.com/earendil-works/pi/issues/12852) | 目前仅保留错误字符串，丢失状态码、错误码、重试时间等信息，限制调用方区分限流、额度不足与其他故障。 | 1 条评论；与重试参数需求相互呼应，指向更完整的错误处理接口。 |
| [#12849：增加选中文本转换钩子](https://github.com/earendil-works/pi/issues/12849) | 希望对选中文本执行自定义预处理，例如调整缩进，提升复制粘贴与编辑工作流的可定制性。 | 1 条评论；属于编辑器扩展接口需求，处理结果未知。 |
| [#12847：自定义消息未触发扩展事件](https://github.com/earendil-works/pi/issues/12847) | 用户报告 `triggerTurn: false` 的消息虽被持久化，却不触发 `message_end` 等事件，与文档描述存在差异。 | 1 条评论；影响依赖事件监听的扩展，需关注实现与文档契约的一致性。 |
| [#12846：长工具调用期间无法及时投递引导消息](https://github.com/earendil-works/pi/issues/12846) | 工具运行期间输入的 steering 消息要等调用结束才投递，用户只能等待或中止任务，削弱实时控制能力。 | 1 条评论；与 `/compact` 问题共同突出“不中断任务也能干预”的需求。 |

## 3. 重要 PR 进展

本次仅提供 **4 条 PR**，因此全部列出，不补足至 10 条。数据未提供有效评论数，无法据此判断评审热度。

### [#12859：限制子代理 `--model` 转发范围](https://github.com/earendil-works/pi/pull/12859)
**状态：已关闭，合并情况未知。**

针对 #12856，提议仅在子进程能够解析相应 Provider 时转发模型参数，避免父进程通过扩展动态注册的 Provider 被直接传入使用 `--no-extensions` 的子进程。重点在于明确父子代理之间的配置边界。

### [#12858：为 TUI 编辑器增加行内幽灵文本建议](https://github.com/earendil-works/pi/pull/12858)
**状态：已关闭，合并情况未知。**

提供行内建议的最小参考实现。作者称类似需求此前已出现四次，并指出现有扩展机制难以干净地实现这一能力，反映出终端编辑器的补全体验与扩展接口仍有提升空间。

### [#12857：修复 Windows PowerShell 5.1 输出刷新问题](https://github.com/earendil-works/pi/pull/12857)
**状态：已关闭，合并情况未知。**

针对命令后追加退出逻辑时，`Select-Object` 对象输出可能未正常刷出的情况提出修复。该问题关系到工具输出完整性，尤其值得使用 Windows PowerShell 5.1 的开发者关注。

### [#12848：避免回放时出现重复推理字段别名](https://github.com/earendil-works/pi/pull/12848)
**状态：开放中。**

提议将已有回放规范化逻辑推广至所有启用 `requiresReasoningContentOnAssistantMessages` 的 OpenAI Completions 后端，并增加双回合回放回归测试。目标是减少历史消息重放时的推理字段兼容性问题。

## 4. 功能需求趋势

- **模型接入从“可调用”走向“语义正确”**：推理强度是否真正传入模型、错误元数据是否保留、重试参数是否生效，成为比单纯增加 Provider 更细致的诉求。参见 [#12855](https://github.com/earendil-works/pi/issues/12855)、[#12850](https://github.com/earendil-works/pi/issues/12850)、[#12852](https://github.com/earendil-works/pi/issues/12852)。
- **长任务需要非破坏式交互**：用户希望在工具运行期间调整方向，也希望会话维护操作不会意外取消工作。参见 [#12846](https://github.com/earendil-works/pi/issues/12846)、[#12854](https://github.com/earendil-works/pi/issues/12854)。
- **扩展生态需要更稳定的公共契约**：通用函数导出、文本转换钩子和消息事件一致性，均指向更可复用、可预测的扩展 API。参见 [#12851](https://github.com/earendil-works/pi/issues/12851)、[#12849](https://github.com/earendil-works/pi/issues/12849)、[#12847](https://github.com/earendil-works/pi/issues/12847)。
- **运行上下文隔离更加重要**：临时会话与子代理 Provider 问题，分别涉及会话持久化边界和跨进程配置可见性。参见 [#12853](https://github.com/earendil-works/pi/issues/12853)、[#12856](https://github.com/earendil-works/pi/issues/12856)。

## 5. 开发者关注点

1. **不要把“已关闭”当作升级依据。** 本批次多个修复提案已关闭，但缺少合并与发布信息；采用前仍应核对提交记录和发布说明，尤其是 [子代理修复 #12859](https://github.com/earendil-works/pi/pull/12859)。
2. **自定义 Provider 要验证完整执行链。** 除单轮调用外，还应测试推理参数、历史消息回放及子代理启动，避免主会话正常、后续流程失败。参见 [#12855](https://github.com/earendil-works/pi/issues/12855)、[#12848](https://github.com/earendil-works/pi/pull/12848)、[#12856](https://github.com/earendil-works/pi/issues/12856)。
3. **长任务控制仍是明显痛点。** 在行为得到确认前，应谨慎于任务执行中使用 `/compact`，并考虑长工具调用期间引导消息的延迟。参见 [#12854](https://github.com/earendil-works/pi/issues/12854)、[#12846](https://github.com/earendil-works/pi/issues/12846)。
4. **扩展开发需要关注边界行为。** 自定义消息是否触发事件、子进程是否加载 Provider、失败响应是否保留结构化信息，都直接影响扩展的可靠性。参见 [#12847](https://github.com/earendil-works/pi/issues/12847)、[#12856](https://github.com/earendil-works/pi/issues/12856)、[#12852](https://github.com/earendil-works/pi/issues/12852)。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**2026-12-06｜数据来源：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

## 一、今日速览

过去 24 小时无新 Release，社区更新涉及 **18 条 Issue、23 条 PR**，重点集中在 **Managed Agent 调度性能、无人值守子会话生命周期，以及跨平台运行稳定性**。Hosted Turn 积压与状态未收敛问题已有多项改动推进；子会话权限等待、后台 Shell 泄漏也分别出现对应修复 PR。发布流水线仍有失败报告，值得持续关注。

> **统计说明：**以下仅依据所提供的数据。PR 的 `CLOSED` 状态不等于已合并；PR 评论数字段缺失，不据此判断讨论热度。Issue 均为 0 👍，社区反应主要参考评论数及关联开发动作。

## 二、社区热点 Issues

### 1. Managed Agent：消除已完成 Turn 的状态滞留与调度积压
**[#19232](https://github.com/QwenLM/qwen-code/issues/19232)｜OPEN · P2 · 7 条评论**

Harness 已记录完成的 Turn，可能仍在 Java 侧保持 `ACCEPTED`，造成状态不一致和额外调度负担。前置调查 [#19230](https://github.com/QwenLM/qwen-code/issues/19230) 报告：在 2,000 个常驻会话、32 次请求/秒的负载下，首次投递延迟 P95 达 **130.40 秒**。这是本批数据中评论最多的议题，且已有对应 PR 推进。

### 2. 无客户端连接的子会话可能永久等待权限批准
**[#19253](https://github.com/QwenLM/qwen-code/issues/19253)｜OPEN · 3 条评论**

`create_sub_session` 创建的子会话没有交互客户端时，遇到需要人工确认的工具调用可能无限挂起，直接影响后台任务和无人值守编排。已标记 `ready-for-agent`，并有对应修复 PR。

### 3. 子会话与后台 Shell 无法正常回收
**[#19252](https://github.com/QwenLM/qwen-code/issues/19252)｜OPEN · P2 · 3 条评论**

报告指出，无客户端连接的子会话可能因空闲回收与活跃工作保留机制相互阻塞，持续泄漏会话和后台 Shell。对长期运行的 `qwen serve`、SDK 服务和定时任务尤其重要；对应清理逻辑已进入 PR 阶段。

### 4. 子会话首次派发前需要 MCP 准备握手
**[#19254](https://github.com/QwenLM/qwen-code/issues/19254)｜OPEN · P2 · 3 条评论**

希望在新子会话开始执行前，允许 SDK 宿主先准备会话级运行时 MCP 服务，避免工具尚未就绪便启动任务。该需求体现了更复杂的 Agent 编排场景，已有配套实现 PR。

### 5. Linux VSCode 扩展发生 ACP Agent 崩溃循环
**[#19263](https://github.com/QwenLM/qwen-code/issues/19263)｜OPEN · P1 · 2 条评论**

用户报告 Fedora 环境下，扩展内 Agent 在 Electron 中因 `sharp` 段错误而反复退出，终端 CLI 则不受影响。这是所列 Issue 中唯一标记为 **P1** 的问题，应优先关注 IDE 可用性及原生依赖兼容性。

### 6. Windows Monitor 丢失外部命令输出
**[#19266](https://github.com/QwenLM/qwen-code/issues/19266)｜OPEN · P2 · 2 条评论**

在 0.29.4 中，`monitor` 可以启动命令，却收不到部分外部程序的 stdout/stderr，本地命令和 SSH 均受影响。问题已有直接对应的 Windows 进程启动方式修复 PR，反馈到实现的链路较完整。

### 7. 执行沙箱中缺少网页搜索与抓取工具
**[#19255](https://github.com/QwenLM/qwen-code/issues/19255)｜OPEN · P2 · 4 条评论**

启用 `tools.executionSandbox` 后，固定工具白名单排除了 `web_search` 和 `web_fetch`，限制了沙箱内的信息检索能力。该议题评论数仅次于 #19232，反映出开发者希望兼顾隔离执行与完整工具能力。

### 8. Desktop 与 1.0 Preview CLI 无法互通会话
**[#19265](https://github.com/QwenLM/qwen-code/issues/19265)｜OPEN · P2 · 2 条评论**

同一机器、同一项目目录下，Desktop 与 `1.0.0-preview.2` CLI 的会话无法相互查看或恢复。该问题关系到多入口工作流连续性；当前以功能请求形式开放，尚不能据此认定具体兼容性原因。

### 9. Shell 流式通知需要补齐不可信输出边界
**[#19269](https://github.com/QwenLM/qwen-code/issues/19269)｜OPEN · P2 · 2 条评论**

现有不可信内容标记覆盖了 Shell 工具结果，但尚未覆盖通过任务通知元数据传递给模型的流式输出。该议题关注安全边界的一致性，是降低模型误信外部命令输出风险的重要补强方向。

### 10. v0.29.5 发布流水线失败
**[#19259](https://github.com/QwenLM/qwen-code/issues/19259)｜OPEN · 0 条评论**

失败任务为 `quality` 和 `integration_docker`，已标记 `ready-for-agent`、`autofix/approved`。同期 nightly 发布也有相同失败任务报告（[#19264](https://github.com/QwenLM/qwen-code/issues/19264)）；两者均为自动创建的报告，不能视为版本已成功发布。

## 三、重要 PR 进展

| PR | 状态 | 功能或修复内容及意义 |
|---|---|---|
| **[#19270](https://github.com/QwenLM/qwen-code/pull/19270)** | CLOSED | **从实际投递时开始计算 Harness 回复期限**，避免排队时间消耗回复预算；对应 #19232 的 A1 项。 |
| **[#19250](https://github.com/QwenLM/qwen-code/pull/19250)** | CLOSED | **清理经事件摄取确认完成的 Prompt 记录**，无需再做状态探测，减少常驻会话后续 Turn 的额外开销；对应 #19232 的 A0 项。 |
| **[#19268](https://github.com/QwenLM/qwen-code/pull/19268)** | OPEN | 将 `ripgrep`、`session-scan`、`landlock-run` 等原生程序拆为 **5 个按平台区分的可选 npm 包**，改变通用包携带多平台二进制的分发方式。 |
| **[#19267](https://github.com/QwenLM/qwen-code/pull/19267)** | OPEN | Windows Monitor 改用非 detached 进程启动方式，修复命令输出丢失；Linux/macOS 保留现有进程组行为，Windows 取消路径不变。 |
| **[#19258](https://github.com/QwenLM/qwen-code/pull/19258)** | OPEN | 为 `serve` 与 SDK 增加**可选的子会话派发前准备握手**，覆盖 HTTP 和 ACP 传输，支持会话级运行时工具服务准备。 |
| **[#19257](https://github.com/QwenLM/qwen-code/pull/19257)** | OPEN | 为无交互客户端的子会话增加可配置权限等待超时；期限内无人连接时自动拒绝，避免永久挂起。 |
| **[#19256](https://github.com/QwenLM/qwen-code/pull/19256)** | OPEN | 子会话结束或超时后，允许有条件地终止遗留后台 Shell 并回收会话，解决无人值守任务的资源滞留。 |
| **[#19249](https://github.com/QwenLM/qwen-code/pull/19249)** | OPEN | 支持向固定扩展包中的具名专家委派任务，沿用专家保存的模型和 MCP 授权，并通过原始启动 Turn 与绑定代次证据回传结果。 |
| **[#19248](https://github.com/QwenLM/qwen-code/pull/19248)** | OPEN | 运行时代次丢失后，依据每次工具调用的持久化 Broker 记录，将待处理执行归为已完成或已放弃，增强接管恢复的确定性。 |
| **[#19239](https://github.com/QwenLM/qwen-code/pull/19239)** | OPEN | 加固子 Agent 转录文件权限：POSIX 下仅所有者可访问，并在目标路径不安全或无法验证时拒绝继续写入。 |

**进展判断：**本批 PR 同时覆盖性能、故障恢复与安全加固，但多数仍为 OPEN；不能将这些改动视为已进入可用发行版。

## 四、功能需求趋势

- **从“能创建子 Agent”转向“可可靠编排”。**  
  权限超时、资源回收、MCP 派发前准备形成同一需求链：子会话需要明确的启动、等待和终止协议。  
  参考：[权限等待](https://github.com/QwenLM/qwen-code/issues/19253)、[资源回收](https://github.com/QwenLM/qwen-code/issues/19252)、[准备握手](https://github.com/QwenLM/qwen-code/issues/19254)。

- **性能关注点深入调度与状态收敛。**  
  当前重点不只是接口响应速度，还包括请求何时真正投递、完成状态能否及时回收，以及排队是否侵占执行时限。  
  参考：[调度调查](https://github.com/QwenLM/qwen-code/issues/19230)、[改进提案](https://github.com/QwenLM/qwen-code/issues/19232)。

- **跨入口一致性与平台兼容性需求并行。**  
  Desktop/CLI 会话互通、Linux IDE 崩溃和 Windows 输出丢失，表明工作流一致性与基础可用性仍是关键诉求。  
  参考：[会话互通](https://github.com/QwenLM/qwen-code/issues/19265)、[Linux 扩展](https://github.com/QwenLM/qwen-code/issues/19263)、[Windows Monitor](https://github.com/QwenLM/qwen-code/issues/19266)。

- **安全约束下仍希望保持工具能力与操作效率。**  
  沙箱联网工具、Plan Mode 只读操作自动批准，以及 Shell 输出信任边界补齐，体现了安全与便利之间的持续权衡。  
  参考：[沙箱工具](https://github.com/QwenLM/qwen-code/issues/19255)、[Plan Mode 权限体验](https://github.com/QwenLM/qwen-code/issues/19262)、[不可信输出](https://github.com/QwenLM/qwen-code/issues/19269)。

## 五、开发者关注点

1. **无人值守任务必须有界退出。**  
   无人审批、遗留 Shell、会话不回收，会将单次任务问题放大为长期服务资源风险。部署后台编排的开发者应重点跟踪超时与回收修复。  
   参考：[#19253](https://github.com/QwenLM/qwen-code/issues/19253)、[#19252](https://github.com/QwenLM/qwen-code/issues/19252)。

2. **“提交成功”不代表“已经执行”。**  
   公共端点确认延迟与实际派发延迟差距显著，压测应分别记录提交、排队、投递和完成时间，避免只观察入口指标。  
   参考：[#19230](https://github.com/QwenLM/qwen-code/issues/19230)。

3. **IDE 与系统环境需要独立验证。**  
   终端 CLI 正常并不保证扩展内 Agent 正常；Windows 下命令成功启动也不保证输出可观测。  
   参考：[#19263](https://github.com/QwenLM/qwen-code/issues/19263)、[#19266](https://github.com/QwenLM/qwen-code/issues/19266)。

4. **升级前需确认发布结果，而非仅看版本标签。**  
   稳定版与 nightly 均有发布失败报告；应以成功的发布产物及流水线结果为准。另有包体积门槛调整 PR，但现有数据不足以认定它是本轮失败的直接原因。  
   参考：[#19259](https://github.com/QwenLM/qwen-code/issues/19259)、[#19264](https://github.com/QwenLM/qwen-code/issues/19264)、[#19240](https://github.com/QwenLM/qwen-code/pull/19240)。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-06｜统计范围：所提供的过去 24 小时更新数据**

> **数据说明**：数据来源标注为 `Hmbown/DeepSeek-TUI`，但条目均指向 `codewhale-hq/Codewhale`，以下按条目实际仓库生成链接。所给数据仅含 **7 条 Issue、1 条 PR**，因此全部收录，不补足至 10 条。所有条目的创建、更新日期均为 2026-12-05。

## 1. 今日速览

本期重点是 **Fleet 多智能体任务的一致性与可观测性**，以及 TUI 在剪贴板、模型选择和流式交互中的边界行为。唯一更新的 PR 正在修复流式生成期间用户引导指令（steer）可能重复投递的问题，尚未合并。

过去 24 小时无新 Release；7 条 Issue 均处于开放状态，评论及 👍 均为 0，暂未形成可量化的社区讨论热度。

## 2. 社区热点 Issues

以下按潜在影响与开发者相关性排序，**并非按互动热度排名**。

### 1. Fleet 任务快照需要校验 specialist 修订版本
**[#7698](https://github.com/codewhale-hq/Codewhale/issues/7698)｜core / state**

Desktop 检查 specialist 修订版本后，到 Engine 解析 selector 之间存在竞态窗口；若另一会话修改模型配置，排队任务可能使用不同于检查时的配置。

- **重要性**：关系到多会话环境下任务配置的一致性与执行可复现性。
- **社区反应**：开放，0 评论、0 👍；目前是明确的问题报告，尚无讨论反馈。

### 2. Linux 全新配置下，内置 Agent Teams 缺少 UI 授权凭据
**[#7696](https://github.com/codewhale-hq/Codewhale/issues/7696)｜sandbox / linux / core**

在固定 Engine 0.10.5 的全新配置测试中，内置插件虽已启用、受信任且处于 active 状态，仍缺少 UI 授权所需的 active receipt。

- **重要性**：暴露插件状态与授权状态之间的不一致，可能阻碍首次使用流程。
- **社区反应**：开放，0 评论、0 👍；摘要提供了具体版本与运行环境，便于复现排查。

### 3. 原生剪贴板读取应尽可能在内存分配前限流
**[#7695](https://github.com/codewhale-hq/Codewhale/issues/7695)｜tui**

现有文本、图片大小检查发生在返回数据之后，原生后端可能已提前读取并分配完整载荷。Issue 要求逐平台验证，并在 API 允许时提前执行限制。

- **重要性**：降低超大剪贴板内容造成内存峰值或界面卡顿的风险。
- **社区反应**：开放，0 评论、0 👍；重点是平台能力验证，并非已确认所有后端均受影响。

### 4. Fleet receipt API 应暴露 worker 的实际路由
**[#7697](https://github.com/codewhale-hq/Codewhale/issues/7697)**

协议中的 `FleetReceipt` 已保存可选字段 `resolved_route`，但公开的列表与详情 JSON 投影未返回该字段。

- **重要性**：混合 ACP/native Fleet 需要展示各 worker 实际采用的路由，便于结果解释与故障排查。
- **社区反应**：开放，0 评论、0 👍；问题定位到了 API 投影层，范围较明确。

### 5. 保留缺少 `properties` 的对象 Schema 中的 `required`
**[#7693](https://github.com/codewhale-hq/Codewhale/issues/7693)**

JSON Schema 可以声明对象的必填字段而不提供 `properties`。当前规范化流程可能在显式对象类型场景中丢失这些约束，Issue 要求补充测试覆盖。

- **重要性**：影响 Schema 转换的语义保真，可能削弱下游对必填字段的约束。
- **社区反应**：开放，0 评论、0 👍；关注点是边界兼容性和回归测试。

### 6. 模型选择器需区分大小写不敏感匹配的歧义
**[#7694](https://github.com/codewhale-hq/Codewhale/issues/7694)｜tui**

精确匹配已能保留仅大小写不同的自定义模型 ID，但兼容回退仍可能在多个大小写不敏感匹配项中默认选中第一个。

- **重要性**：避免已保存偏好被静默映射到错误模型，同时保留精确匹配优先级。
- **社区反应**：开放，0 评论、0 👍；属于既有匹配逻辑的边界修正。

### 7. 测量子智能体持久化准入期间的写锁竞争
**[#7692](https://github.com/codewhale-hq/Codewhale/issues/7692)｜state**

spawn 准备工作已移至阻塞工作线程，但同步持久化准入步骤仍持有 manager 写锁。Issue 要求测量并发准入与完成操作下的竞争情况。

- **重要性**：关系到多智能体并发扩展能力，但当前是性能验证需求，不能据此认定已存在显著瓶颈。
- **社区反应**：开放，0 评论、0 👍；强调先测量、再决定优化。

## 3. 重要 PR 进展

### 修复流式生成期间 steer 可能被重复投递
**[PR #7691](https://github.com/codewhale-hq/Codewhale/pull/7691)｜作者：SparkofSpike｜状态：OPEN**

- **问题**：用户在模型流式输出期间发送 steer，Engine 可能已在步骤边界提交该指令；客户端却在回合结束时判断它未被接受，并在下一回合再次入队。
- **修复方向**：调整 `crates/tui/src/tui/ui/dispatch.rs` 中的结算逻辑，对记录中已有的 steer 直接结算，而不是重新排队。
- **价值**：减少重复指令对模型行为和对话状态的干扰，提升流式交互的可靠性。
- **进展限制**：尚未合并；👍 为 0，评论字段缺失，无法判断审查活跃度。

## 4. 功能需求趋势

本期数据更偏向**可靠性补强**，而非新增大功能；以下为议题聚类，不代表已形成广泛社区共识。

- **多智能体执行一致性与可观测性**：从 specialist 修订校验到 worker 路由展示，重点是确保“配置、执行、记录”彼此一致。参见 [#7698](https://github.com/codewhale-hq/Codewhale/issues/7698)、[#7697](https://github.com/codewhale-hq/Codewhale/issues/7697)。
- **TUI 边界行为与交互确定性**：剪贴板资源限制、模型 ID 匹配都在减少隐式行为和意外结果。参见 [#7695](https://github.com/codewhale-hq/Codewhale/issues/7695)、[#7694](https://github.com/codewhale-hq/Codewhale/issues/7694)。
- **插件首次使用与授权链路**：插件“已启用”不等于“可授权使用”，全新配置路径需要端到端验证。参见 [#7696](https://github.com/codewhale-hq/Codewhale/issues/7696)。
- **协议兼容性与并发性能验证**：既要保留 Schema 原始约束，也要量化持久化操作的锁竞争。参见 [#7693](https://github.com/codewhale-hq/Codewhale/issues/7693)、[#7692](https://github.com/codewhale-hq/Codewhale/issues/7692)。

## 5. 开发者关注点

1. **避免检查通过后状态再次变化**：任务创建需要服务端层面的版本一致性保证，不能仅依赖客户端预检查。见 [#7698](https://github.com/codewhale-hq/Codewhale/issues/7698)。
2. **让实际执行路径可见**：底层已记录的信息应完整暴露给上层，减少 Desktop 排障盲区。见 [#7697](https://github.com/codewhale-hq/Codewhale/issues/7697)。
3. **在副作用发生前建立保护**：剪贴板大小检查应尽量早于大规模分配；已提交的 steer 不应再次排队。见 [#7695](https://github.com/codewhale-hq/Codewhale/issues/7695)、[PR #7691](https://github.com/codewhale-hq/Codewhale/pull/7691)。
4. **以测试和测量支撑修复**：Schema 边界需要回归用例，并发持久化需要锁竞争数据，避免仅凭推测改动。见 [#7693](https://github.com/codewhale-hq/Codewhale/issues/7693)、[#7692](https://github.com/codewhale-hq/Codewhale/issues/7692)。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*