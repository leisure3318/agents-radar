# AI CLI 工具社区动态日报 2026-12-03

> 生成时间: 2026-12-02 17:16 UTC | 覆盖工具: 9 个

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
**日期：2026-12-03｜依据所提供的社区动态快照**

> **口径说明：**各仓库采集范围和时间窗口不完全一致，Issue、PR 数指窗口内“更新记录”，不等于新增数量；部分数据仅展示子集。用户报告不代表官方确认，PR 的 `CLOSED` 不等于已合并或已发布。本报告据此比较发展方向与风险，不以原始数量直接评判产品质量。

## 1. 生态全景

AI CLI 正从单轮编码助手，向支持**长时运行、多代理协作、跨客户端会话和组织治理**的开发平台演进。功能扩张之外，社区关注点明显转向“能否可靠完成任务”：循环终止、资源回收、状态持久化和认证续期成为共同议题。MCP、ACP 等集成能力正在从“可连接”进入“可运维”阶段，配额、取消、关闭和认证生命周期逐渐成为接口要求。与此同时，成本透明度、安全策略一致性和错误可诊断性，正在成为与模型能力同样重要的选型维度。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues | 更新 PR | Release 情况 | 活动重点 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示 30 | 0 | 1 个：**v2.1.334** | 模型搜索、桌面入口；长时自动化与插件治理反馈 |
| **OpenAI Codex** | 50，展示 30 | 50，展示 20 | 10 个：**0.173.0**，以及 9 个 **0.175.0 Alpha** | Guardian 审批、多代理隔离、终端体验 |
| **Gemini CLI** | 提供 5 | 至少 10，未给总数 | 列出 4 条：**v0.72.0**、预览版及 Nightly | 沙箱、凭据清理、ACP、工具执行边界 |
| **GitHub Copilot CLI** | 15 | 提供 1，但更新时间在窗口外 | 6 个：**v1.0.119** 及 `-0` 至 `-4` | 会话恢复、Windows 沙箱、企业权限 |
| **Kimi Code CLI** | 0 | 0 | 无活动 | 本窗口无可分析动态 |
| **OpenCode** | 50，展示 30 | 50，展示 20 | 无新版本 | V2 会话可靠性、桌面体验、跨平台兼容 |
| **Pi** | 27 | 19 | 无新版本 | 扩展生命周期、Provider 适配、工具正确性 |
| **Qwen Code** | 36，展示 30 | 50，展示 20 | 4 个：**v0.29.2**、SDK、预览版、Nightly | Managed Agent 多副本、持久 REPL、CI |
| **DeepSeek TUI／Codewhale*** | 4 | 9 | 无新版本 | 会话持久化、Linux 沙箱、Skills 与指标 |

\* DeepSeek TUI 的来源名称与实际条目仓库不一致；Pi 的标注仓库与条目链接也存在差异，相关结论应以具体条目为准。Gemini、Pi、Copilot 等样本还存在时间窗口或完整性限制。

**解读：**Codex、OpenCode、Qwen Code 在已提供数据中呈现最密集的 PR 活动；Claude Code 的 Issue 更新量较高，但本窗口没有 PR 数据。发布数量反映交付节奏，不直接代表功能增量——尤其 Codex 的九个 Alpha 未提供具体变更说明。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具与具体诉求 | 对开发者的意义 |
|---|---|---|
| **长时任务的停止、取消与恢复** | Claude Code：`/goal` 失败后持续循环；OpenCode：`fanout` 递归派生、调度停摆；Gemini：工具超时、MCP 分页边界；Qwen：取消旧工具后再接受下一轮提示 | 无人值守任务必须具备预算、超时、递归深度及取消完成确认 |
| **会话与执行结果成为持久资产** | Copilot：终端重启恢复；Codex：备份、检索与项目归属；Qwen：大 transcript 预览、回收后的产物状态；DeepSeek TUI／Codewhale：历史与子代理状态超限 | 不能只验证“任务执行成功”，还要验证结果可保存、可恢复、可迁移 |
| **认证与协议集成产品化** | Claude：无终端 MCP 登录及认证通知；Codex：OAuth 回调兼容；Copilot：令牌刷新、client secret；Pi：Provider 与 OAuth 提示一致；Gemini：ACP 配额与会话关闭 | 集成测试需要覆盖令牌到期、无终端环境和客户端重连，而不只是首次登录 |
| **权限策略准确且可解释** | Gemini：损坏策略不应放宽权限；Copilot：企业审批、插件可信路径；Codex：Guardian 证据与会话所有权；Qwen：Hook 失败阻断；DeepSeek TUI／Codewhale：沙箱探测失败即拒绝 | 安全不仅要防误放行，也要避免误拦截、静默拒绝和界面策略不一致 |
| **用量、成本与状态可观测** | Codex：配额与服务档位；Claude：循环用量、压缩窗口、命令来源；Pi：导出统计一致；Gemini：ACP 配额透传；OpenCode：上下文用量 Schema；Codewhale：模型级缓存指标 | 应区分服务容量、账户额度、实际 token、缓存读取和最终费用 |
| **跨平台基础可靠性** | Codex：Windows 内存、安装及沙箱；Claude：Linux 检索崩溃、Projects 内存；OpenCode：Shell 环境与目录锁；Pi：路径解析、MCP 子进程；Copilot：Windows 构建工具兼容 | 桌面端、IDE、终端与服务部署不能共用一套简单验收结果 |

这些议题的共同点是：**竞争正在从“支持多少工具”，转向“执行语义是否可靠、状态是否可信”。**

## 4. 差异化定位分析

以下定位是从本期活动推导的侧重，并非完整产品能力排名。

| 工具 | 功能与技术侧重 | 更匹配的用户或场景 |
|---|---|---|
| **Claude Code** | 桌面、CLI、SDK、插件与 MCP 的跨入口协同；Hooks 与多会话自动化持续深化 | 深度定制开发流程、嵌入式产品集成及复杂会话协作团队 |
| **OpenAI Codex** | Guardian 自动审批、会话所有权隔离和多代理控制；同时持续优化 TUI | 希望扩大代理自主执行范围，同时保留审批和审计能力的团队 |
| **Gemini CLI** | ACP／MCP 协议集成、云项目配置及工具生命周期管理 | 构建外部客户端、协议集成和 Google Cloud 相关工作流的开发者 |
| **GitHub Copilot CLI** | 企业策略、托管配置、终端会话连续性及本地开发兼容 | 已采用 GitHub／Copilot、重视集中治理和日常终端体验的组织 |
| **OpenCode** | V2 会话架构、Code Mode、插件钩子，以及桌面、浏览器和移动端交互 | 重视可定制性、多入口体验和工作流实验的开发者 |
| **Pi** | Provider 抽象、扩展运行时、模型适配和底层工具行为 | 构建自定义代理、接入多种模型或本地模型的工程开发者 |
| **Qwen Code** | Managed Agent 控制面、多副本与外部 Runtime、会话级持久 REPL | 自托管代理服务、远程执行和规模化运营团队 |
| **DeepSeek TUI／Codewhale** | Plan／Work 模式边界、Linux 隔离、长会话与子代理状态 | 关注终端工作流、安全执行和长期任务的用户；需先核实仓库归属 |
| **Kimi Code CLI** | 本窗口无数据 | 不宜据此判断技术路线或产品成熟度 |

最明显的分化是：**Codex 偏重自主执行的审批与隔离，Qwen Code 偏重代理服务的分布式运行，Pi 偏重可嵌入的模型与扩展基础；Claude、Copilot、OpenCode 则呈现较强的多入口工作台演进特征。**

## 5. 社区热度与成熟度

### 活跃度：区分开发密度与讨论热度

- **开发更新密集：Codex、OpenCode、Qwen Code。**三者均提供 50 条 PR 更新记录，但数据存在采样或上限迹象，无法进一步精确排序。
- **发布节奏密集：Codex、Copilot CLI。**前者同时推进稳定版和 Alpha，后者连续发布带后缀版本；应结合变更内容，而非仅看次数。
- **Issue 活跃、公开实现可见性有限：Claude Code。**本窗口有 50 条 Issue 更新、0 条 PR，不能据此推断其实际研发投入。
- **小样本但问题具体：Gemini、Pi、DeepSeek TUI／Codewhale。**不少反馈直接指向配置解析、资源释放或统计口径，技术可操作性较强。
- **Kimi 无活动仅代表该窗口。**不能外推为社区长期不活跃。

**讨论热度整体并不高。**多数 Issue 为 0 👍、0—2 条评论；OpenCode 样本中最高也仅为 5 条评论。因此，本期更适合判断“暴露了哪些工程问题”，不适合判断用户规模或广泛共识。

### 成熟度：正在解决生产化问题，但缺少闭环证据

企业托管策略、跨副本接管、会话所有权、审查证据管理等议题，说明这些工具已进入更复杂的生产使用阶段。不过，多项高影响反馈仍待确认，修复 PR 也尚未形成明确发布证据。

因此，**“正在处理成熟系统的问题”不等于“已经达到成熟系统的可靠性”**。更有价值的成熟度指标应是：复现是否确认、修复是否发布、回归测试是否覆盖，以及失败是否可恢复；当前快照不足以给出可靠的综合排名。

## 6. 值得关注的趋势信号

### ① 多代理系统开始暴露控制与隔离问题
Claude 的循环报告、OpenCode 的递归派生、Pi 的共享运行时生命周期，以及 Codex 的会话所有权检查，分别触及不同层面的执行边界。

**决策参考：**评估多代理能力时，应检查最大派生数、父子会话所有权、全局停止、预算继承和资源回收，而不是只比较并行代理数量。

### ② “执行完成”与“结果可靠交付”正在分离
Codewhale 子代理结果无法持久化、Qwen 长会话无法预览，以及多个工具的恢复与项目归属问题，说明模型完成计算只是任务链路的一部分。

**决策参考：**对重要任务建立检查点、产物独立存储和恢复演练；不要将聊天历史视为唯一成果载体。

### ③ 安全治理从增加审批转向端到端一致
沙箱配置异常、审批界面与企业策略冲突、模式中暴露不可用工具，以及遥测退出设置不一致，都说明“存在配置项”并不等于策略真正生效。

**决策参考：**采购和部署验收应加入异常配置、策略冲突、凭据清理和遥测退出测试；安全机制本身也需要可观测性。

### ④ MCP／ACP 的竞争进入生命周期管理阶段
首次连接之外，认证续期、配额透传、取消、关闭和资源释放正在成为共同需求。

**决策参考：**集成方应优先验证长连接和故障恢复能力，并明确区分稳定版、Nightly 和开放 PR 中的能力，避免按提案设计生产依赖。

### ⑤ 成本管理将从 token 展示走向任务级约束
循环、重复构建、统计遗漏和配额异常反馈说明，单纯显示 token 数不足以支持预算决策。

**决策参考：**建立任务级时间与成本上限，分别记录缓存读取、模型调用、工具重试和子代理消耗；缓存读取量不能直接换算为实际费用。

---

**综合结论：**本期最重要的变化不是某个工具增加了多少功能，而是整个生态正在补齐代理系统的可靠性与治理能力。技术选型应从“模型与工具覆盖率”扩展到 **执行可控性、状态可恢复性、权限一致性和成本可解释性**；正式扩大无人值守部署前，应先验证这些边界。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-03｜基于所提供的 20 条 PR、15 条 Issue**

> **数据说明：**所有 PR 的评论数均为 `undefined`、👍 均为 0，因此无法验证“热门 PR”的真实排序。下文以**关联 Issue 热度、同类改进密度和使用影响**筛选重点，不将列表顺序视为热度排名。展示的 PR 全部标记为 **OPEN**，没有已合并或 Draft 的证据。

## 1. 热门 Skills 排行：7 个重点关注对象

以下为分析性排序，并非按 PR 评论数排名；“讨论焦点”来自关联 Issues 或 PR 所述问题，不代表已核实的 PR 评论内容。

| Skill / 代表 PR | 功能与改进 | 社区关注焦点 | 当前状态 |
|---|---|---|---|
| **1. skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | 用于创建、评估和优化 Skills；本次修复评估隔离、Windows 子进程及运行时错误处理。 | **评估结果是否可信**最突出：[Issue #556](https://github.com/anthropics/skills/issues/556) 有 13 条评论，报告零触发率；[Issue #1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论，报告并行评估误判。 | **OPEN**；另有 [打包执行修复 #1681](https://github.com/anthropics/skills/pull/1681)、[YAML 解析修复 #1997](https://github.com/anthropics/skills/pull/1997)。 |
| **2. docx** — [PR #1792](https://github.com/anthropics/skills/pull/1792) | 处理 Word 文档；将 LibreOffice 超时明确报告为错误，并验证修订标记是否真正移除。 | 从“脚本执行完毕”转向**输出文件确实有效**。[Issue #2018](https://github.com/anthropics/skills/issues/2018) 另报告合并文本片段可能写出无效 XML。 | **OPEN**；还有 [孤立批注检测 #1734](https://github.com/anthropics/skills/pull/1734)。 |
| **3. webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | 辅助启动服务、发现页面元素并执行 Web 测试；拟避免通过 `shell=True` 启动服务。 | **Agent 执行命令的安全边界**，尤其是未净化命令字符串带来的注入风险；另有页面元素识别准确性问题。 | **OPEN**；相关 [元素识别修复 #1976](https://github.com/anthropics/skills/pull/1976) 亦待合并。 |
| **4. mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | 辅助构建 MCP 服务与连接；适配 `mcp>=2` 的客户端导入变化和自定义 HTTP 请求头配置。 | **依赖升级兼容性与鉴权接入**，避免 SDK API 变化导致现有连接脚本失效。 | **OPEN**；关联 [Issue #1668](https://github.com/anthropics/skills/issues/1668)。 |
| **5. xlsx** — [PR #2019](https://github.com/anthropics/skills/pull/2019) | 处理 Excel 工作簿；补充工作表级命名和别名解析，识别间接引用的外部链接。 | **复杂表格的风险检测完整性**，减少漏报，而不只是完成重算。 | **OPEN**；关联 [Issue #2013](https://github.com/anthropics/skills/issues/2013)。 |
| **6. notion-spec-to-implementation** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆成实施任务、验收标准与进度跟踪；同一 PR 还提交简历审计 Skill。 | 体现从**需求文档到可执行开发计划**的工作流自动化方向，但未提供可验证的讨论热度。 | **OPEN**；多 Skill 打包提交，落地范围尚不确定。 |
| **7. md2video-audio** — [PR #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经演示文稿流程转换为带配音的 MP4 视频。 | 体现**文档内容多模态再利用**方向；“零成本”“专业级”等属于提交者描述，尚不能据此认定效果。 | **OPEN**；缺少评审与合并时间信息。 |

## 2. 社区需求趋势

### ① 安全与治理：最明确的讨论热点
[Issue #492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论**居展示 Issues 首位，关注社区 Skills 使用 `anthropic/` 命名空间造成的官方身份混淆和权限信任问题。结合 [Agent Governance 提案 #412](https://github.com/anthropics/skills/issues/412)，需求指向**来源识别、权限边界、策略执行和审计**。后者已关闭，但不能据此判断功能已交付。

### ② 团队共享与分发：从个人工具转向组织资产
[Issue #228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个赞**，希望直接在组织内共享 Skills，替代文件下载、聊天转发和手工上传。[插件重复问题 #189](https://github.com/anthropics/skills/issues/189) 则反映安装去重与上下文管理需求。**这是平台能力诉求，不一定适合单靠新增 Skill 解决。**

### ③ Skill 评测与触发优化：需要可信的开发工具链
[零触发率 #556](https://github.com/anthropics/skills/issues/556)、[并行评估误判 #1352](https://github.com/anthropics/skills/issues/1352) 和 [theme-factory 触发描述问题 #2064](https://github.com/anthropics/skills/issues/2064) 共同表明：社区不仅需要“会做什么”，更需要**何时调用、如何验证调用正确**。

### ④ 长任务记忆与上下文效率：有明确的新 Skill 提案
[compact-memory #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，提出用紧凑符号表示 Agent 状态；[claude-api 上下文膨胀问题 #1487](https://github.com/anthropics/skills/issues/1487) 则报告单次加载约 156k tokens。需求集中在**状态压缩、按需加载和减少上下文浪费**。

### ⑤ 质量门禁与交付验证：比单纯生成更进一步
[Reasoning Quality Gate #1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，提出“任务前校准—对抗性审查—交付验证”三阶段流程；[DOCX XML 损坏问题 #2018](https://github.com/anthropics/skills/issues/2018) 则体现文档场景的验证需求。可见机会在于**审查与验证型 Skills**；现有样本不足以证明“测试生成”是独立高热方向。

## 3. 高潜力待合并 Skills

**无法确认哪些 PR“评论活跃”或“近期会合并”**：缺少评论数、评审意见、CI 和维护者排期。以下是按需求明确度与修复价值筛出的观察名单，而非合并预测。

| 待合并项目 | 值得关注的原因 | 判断边界 |
|---|---|---|
| **[skill-creator #1298](https://github.com/anthropics/skills/pull/1298)** | 对应多条高讨论度评估故障，影响 Skill 作者的验证与优化链路。 | 优先观察价值最高，但跨平台、并发及错误分类修复需要充分回归测试。 |
| **[webapp-testing #1980](https://github.com/anthropics/skills/pull/1980)** | 针对明确的命令执行安全风险，使用影响直接。 | 需验证替代方案是否兼容现有服务启动命令。 |
| **[docx #1792](https://github.com/anthropics/skills/pull/1792)** | 避免超时后“假成功”，并增加输出验证，交付收益清晰。 | 未提供评审进展，不能推断合并窗口。 |
| **[mcp-builder #1742](https://github.com/anthropics/skills/pull/1742)** | 解决 SDK 版本升级带来的具体兼容性问题。 | 需确认目标版本范围及兼容策略。 |
| **[notion-spec-to-implementation #1245](https://github.com/anthropics/skills/pull/1245)** | 在新增 Skill 中，较贴近需求拆解到开发执行的完整流程。 | 同一 PR 包含两个不同方向的 Skill，且缺少评审信号，落地不确定性较高。 |

**整体判断：**这批样本中，既有 Skills 的可靠性、安全性与兼容性修复，比新增垂直领域 Skill 呈现出更明确的需求证据。

## 4. Skills 生态洞察

**社区最集中的诉求，已不只是“增加更多 Skills”，而是让 Skills 来源可信、触发准确、执行安全、交付可验证，并能在团队中稳定共享——[安全信任 #492](https://github.com/anthropics/skills/issues/492)、[组织共享 #228](https://github.com/anthropics/skills/issues/228)、[触发评估 #556](https://github.com/anthropics/skills/issues/556) 是最清晰的信号。**

---

# Claude Code 社区动态日报
**日期：2026-12-03**  
**数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

> 数据口径：输入包含过去 24 小时更新的 50 条 Issue，其中展示 30 条；下文分析基于这 30 条可见记录。其创建、更新日期均标为 12 月 2 日，日报沿用所给统计窗口；Issue 中的故障及影响均为用户报告，不代表官方已确认。

## 1. 今日速览

最新发布记录为 **v2.1.334**，可确认的更新包括大模型列表搜索，以及 Windows Arm 的桌面启动入口。社区反馈中，最值得优先排查的是 **`/goal` 无人值守循环带来的用量风险、安全审查插件可能漏判，以及 Projects 内存异常**。功能诉求则集中在 MCP 无终端认证、桌面插件扩展与自动化过程的可观测性；本次窗口未提供任何 PR 更新。

## 2. 版本发布

### [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

- **模型列表支持搜索**：当 `/model` 列表超过 25 个模型时显示搜索框，可按模型名称和模型 ID 匹配，方便多模型环境中的选择。
- **Windows Arm 支持桌面启动入口**：新增 `/desktop` 与 `claude --desktop`。
- **发布说明不完整**：输入在“Added an Auto-”处截断，无法确认后续更新，也无法据此判断下述问题是否已修复。

## 3. 社区热点 Issues

**筛选依据为潜在影响、开发工作流覆盖面及可操作性，而非单纯评论数。** 以下 10 项均为 OPEN；其中仅两项有 1 条评论，其余为 0 条，全部为 0 个 👍，目前尚不能据此认定存在广泛社区共识。

| Issue | 核心反馈与关注价值 | 社区反应 |
|---|---|---|
| **[`#113559`：`/goal` 遇外部失败仍持续循环](https://github.com/anthropics/claude-code/issues/113559)** | 用户报告 Stop hook 反复触发约 **570 次**，产生约 **2.74 亿 cache-read tokens**。凸显长时自动化对停止条件、重试上限和预算保护的需求；缓存读取量不应直接等同于实际费用。 | 0 评论；尚无可见官方确认。 |
| **[`#113549`：安全审查自反驳阶段疑似因 diff 截断而漏判](https://github.com/anthropics/claude-code/issues/113549)** | 报告称 `security-guidance` 的自反驳阶段仅获得 diff 前 **8,000 字符**，可能将后续文件中的发现误判为既有问题。若成立，会影响大型变更的安全审查可靠性。 | 0 评论；带 `has repro` 标签。 |
| **[`#113556`：Linux 内置 grep 间歇性段错误](https://github.com/anthropics/claude-code/issues/113556)** | 用户报告 2.1.333 的内嵌 ugrep 偶发崩溃，直接影响代码检索这一基础能力。报告者尚未测试 2.1.334，不能推断新版仍受影响或已修复。 | 0 评论；标记为 `regression`。 |
| **[`#113532`：Beta Projects 内存异常增长](https://github.com/anthropics/claude-code/issues/113532)** | 用户在 8 GB Mac 上报告约 12 GB 内存占用，其中约 8 GB 为 swap，并出现明显卡顿。值得关注任务资源隔离与低内存设备体验。 | 1 评论；尚缺更多复现样本。 |
| **[`#113564`：派生会话无法修改项目配置文件](https://github.com/anthropics/claude-code/issues/113564)** | Windows 用户称桌面端 18.19841 更新后，由其他会话启动的会话无法编辑 `.claude` 和 `CLAUDE.md`。影响交接、fork 等多会话协作流程，也涉及权限边界的解释。 | 0 评论；当前分类为 `enhancement`，并非已确认回归。 |
| **[`#113563`：Agent SDK 的 MCP 认证能力与文档不足](https://github.com/anthropics/claude-code/issues/113563)** | 请求补充 `mcpAuthenticate` 文档、认证结束通知，并允许 `claude mcp login` 无终端运行。对将 Claude Code 嵌入桌面产品的开发者尤其重要。 | 1 评论；涉及 SDK、认证、MCP 与文档。 |
| **[`#113550`：云端会话能 push，但不能创建 PR](https://github.com/anthropics/claude-code/issues/113550)** | 用户称连接状态正常，云端会话仍缺少创建 PR 的工具。该问题若可复现，会使“修改—推送—提交评审”的自动化链路中断。 | 0 评论；尚不能确定是权限、工具暴露还是其他原因。 |
| **[`#113558`：Projects 消息无响应且无错误提示](https://github.com/anthropics/claude-code/issues/113558)** | 用户报告附加本地目录后，消息既未启动线程，也没有回复或错误。相比显式失败，静默失败更难定位，会削弱项目工作流的可用性。 | 1 评论；尚无可见解决结论。 |
| **[`#113545`：向 hooks 暴露实际自动压缩窗口](https://github.com/anthropics/claude-code/issues/113545)** | 请求在 hook 输入中提供有效上下文压缩窗口及触发点，帮助扩展根据真实上下文状态决策，减少对固定阈值的依赖。 | 0 评论；属于自动化可观测性需求。 |
| **[`#113547`：区分插件执行与用户输入的斜杠命令](https://github.com/anthropics/claude-code/issues/113547)** | 当前插件通过 `$.command.run` 执行的命令，在记录中与手动输入相同。来源标识有助于审计、排障，并解释后台 MCP 重连行为。 | 0 评论；来自插件自动恢复场景。 |

## 4. 重要 PR 进展

**本次数据窗口内更新的 PR 数量为 0，因此没有可列出的 10 个重要 PR。** 不以 Issue 或发布说明中的引用代替 PR 进展，也不据此推断仓库没有开发活动。

关注入口：[Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 5. 功能需求趋势

### ① 桌面端扩展：从工具调用走向可定制工作台
可见样本中，多项请求围绕桌面插件 UI：扩展项目与会话侧栏、允许面板渲染 HTML、注册跨会话复用的侧面板。方向较集中，但其中三项来自同一作者，不能简单等同于广泛需求。

相关：[侧栏扩展 #113541](https://github.com/anthropics/claude-code/issues/113541) · [HTML 面板 #113539](https://github.com/anthropics/claude-code/issues/113539) · [复用侧面板 #113537](https://github.com/anthropics/claude-code/issues/113537)

### ② MCP 与连接器：降低认证和组织分发摩擦
需求从“能够连接”转向产品化集成：无终端 OAuth、明确的认证生命周期、1Password 多账户，以及让组织同步插件具备 channel 能力。

相关：[SDK 认证 #113563](https://github.com/anthropics/claude-code/issues/113563) · [1Password 多账户 #113554](https://github.com/anthropics/claude-code/issues/113554) · [同步插件支持 channel #113546](https://github.com/anthropics/claude-code/issues/113546)

### ③ 自动化可观测性：需要知道“谁执行、何时压缩、为何不停”
命令来源、上下文压缩触发点和循环终止行为成为重要议题。这些需求共同指向：自动化不能只有执行能力，还需要可解释、可审计和可约束。

相关：[命令来源 #113547](https://github.com/anthropics/claude-code/issues/113547) · [压缩窗口 #113545](https://github.com/anthropics/claude-code/issues/113545) · [循环失控报告 #113559](https://github.com/anthropics/claude-code/issues/113559)

### ④ 跨产品上下文复用与交互一致性
用户希望 routines 可读取 claude.ai 项目知识，也希望终端具备 VS Code 已有的提示词固定能力。重点是减少不同入口之间的功能与上下文断层。

相关：[项目知识复用 #113543](https://github.com/anthropics/claude-code/issues/113543) · [终端固定提示词 #113544](https://github.com/anthropics/claude-code/issues/113544)

## 6. 开发者关注点

- **无人值守任务需要硬性边界。** `/goal` 循环报告提示，重试次数、运行时长、用量预算和外部故障退出条件应成为自动化设计重点。[#113559](https://github.com/anthropics/claude-code/issues/113559)
- **失败必须可见、可定位。** Projects 无响应，以及 WARP 环境下自动更新返回 403，都说明明确的错误状态和诊断路径对开发体验至关重要。[#113558](https://github.com/anthropics/claude-code/issues/113558) · [#113548](https://github.com/anthropics/claude-code/issues/113548)
- **基础工具与资源稳定性优先于扩展体验。** 检索崩溃和内存异常会直接阻断开发；升级后宜针对自身环境做回归验证。[#113556](https://github.com/anthropics/claude-code/issues/113556) · [#113532](https://github.com/anthropics/claude-code/issues/113532)
- **权限与安全机制需要明确解释。** 派生会话编辑限制、安全审查上下文不足，以及 MCP 工具调用被报告误拦，分别涉及授权边界、审查完整性和策略可解释性，不能混为同一种故障。[#113564](https://github.com/anthropics/claude-code/issues/113564) · [#113549](https://github.com/anthropics/claude-code/issues/113549) · [#113562（已标记 duplicate）](https://github.com/anthropics/claude-code/issues/113562)

**分析结论：** 本期值得关注的不是讨论热度，而是少量反馈所揭示的高影响风险：当 Claude Code 被用于长时运行、嵌入式集成和多会话协作时，成本约束、错误可见性与权限解释正成为与功能覆盖同样重要的工程要求。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-03｜仓库：[openai/codex](https://github.com/openai/codex)**

> **数据口径**：基于所提供的过去 24 小时数据；Issues、PR 各有 50 条更新，本日报仅能分析其中展示的 30 条 Issues 和 20 条 PR。用户报告不等于官方确认；PR 的 `CLOSED` 状态不代表已合并或已随版本发布。

## 1. 今日速览

Codex 发布 **0.173.0**，主要增强终端状态栏布局和 Markdown 渲染，同时密集发布 **0.175.0-alpha.1–alpha.9**，但未提供具体变更说明。社区反馈集中在容量限制、吞吐下降、配额消耗异常，以及 Windows 桌面端资源占用；代码侧则重点推进 Guardian 审批、多代理会话隔离、终端体验与网络兼容性。

## 2. 版本发布

### [0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0)
- **自定义状态栏布局**：支持左对齐、居中、右对齐，以及横向分散排列。
- **终端 Markdown 渲染增强**：支持 Mermaid 流程图箭头的多行标签、展示公式中的带标签下括号，以及单字符 `\widetilde`。
- **开发者价值**：改善宽终端的信息组织，以及技术文档、图表和数学表达式的可读性；提供的发布说明未涉及性能或容量问题修复。

### [0.175.0-alpha.9 及此前八个 Alpha](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.9)
过去 24 小时列出 alpha.1 至 alpha.9 共九个预发布版本。说明仅包含版本号，**无法据此判断新增功能或修复范围**。

## 3. 社区热点 Issues

> 当前样本互动量较低，以下按潜在影响与技术价值筛选，而非按热度排名。“评论数”不代表其他用户已复现。

| Issue | 主要问题与关注价值 | 社区反应 |
|---|---|---|
| [#65266：CLI 持续提示模型容量不足](https://github.com/openai/codex/issues/65266) | 用户称 0.173.0、Plus 账户在多个模型上均出现容量错误，直接阻断编码任务；值得核查服务容量与账户限额是否被清晰区分。 | OPEN；1 条评论，0 👍 |
| [#65228：Pro 500 吞吐下降](https://github.com/openai/codex/issues/65228) | 报告称吞吐自 11 月 29 日起减半，周额度重置后未恢复，且 Fast/Ultrafast 请求显示 `service_tier: default`。涉及付费服务档位的可验证性。 | OPEN；1 条评论，0 👍 |
| [#65278：五小时用量五分钟升至 99%](https://github.com/openai/codex/issues/65278) | 用户提供重置后用量由 0% 快速升至 99% 的时间记录。需要区分实际消耗、后台任务、统计延迟或展示问题，尚无定论。 | OPEN；1 条评论，0 👍 |
| [#65283：Windows app-server 私有提交量达 150 GiB](https://github.com/openai/codex/issues/65283) | 报告涉及巨量内存提交及系统冻结，影响范围可能超出 Codex 本身，属于高优先级稳定性排查对象。 | OPEN；0 条评论，0 👍 |
| [#65247：Windows 安装流程疑似无限循环与内核池泄漏](https://github.com/openai/codex/issues/65247) | 报告将问题定位到 MSIX 虚拟化返回 `ERROR_ALREADY_EXISTS` 后的 `fs.mkdtemp()` 循环。诊断细节较具体，但根因仍需维护者验证。 | OPEN；1 条评论，0 👍 |
| [#65269：Windows VS Code 本地命令挂起](https://github.com/openai/codex/issues/65269) | 非提权沙箱下工具调用挂起或超时，而桌面应用可用；另出现 Git `STATUS_INVALID_HANDLE`。对比线索有助于定位 IDE 与桌面端执行环境差异。 | OPEN；1 条评论，0 👍 |
| [#65291：推理质量与所选 effort 不匹配](https://github.com/openai/codex/issues/65291) | 用户认为推理及问题解决能力下降。对模型体验重要，但目前摘要缺少可复现实例和对照评测，不能直接判定整体能力退化。 | OPEN；1 条评论，0 👍 |
| [#65286：共享目录的项目出现聊天归属错误](https://github.com/openai/codex/issues/65286) | 两个桌面项目使用同一目录时，App Server 新建聊天可能归入错误项目，关系到项目身份映射和工作流可靠性。 | OPEN；1 条评论，0 👍 |
| [#65270：IDE MCP OAuth 回调 URI 被追加后缀](https://github.com/openai/codex/issues/65270) | 报告称回调 URI 被加入编码后的 `windowId` 后缀，可能破坏 OAuth 重定向地址精确匹配，阻碍 MCP 集成授权。 | OPEN；0 条评论，0 👍 |
| [#65281：可视化多代理研发团队](https://github.com/openai/codex/issues/65281) | 希望提供持久角色、项目归属和记忆，体现用户期待从临时子代理调用走向长期、可管理的研发协作。 | OPEN；1 条评论，0 👍 |

## 4. 重要 PR 进展

**以下 10 个 PR 均标记为 CLOSED；提供的数据未说明是否合并，也不能确认对应功能已上线。**

| PR | 功能或修复内容 | 技术意义 |
|---|---|---|
| [#65287：强化 V1 多代理工具的会话所有权检查](https://github.com/openai/codex/pull/65287) | 在跨代理操作前验证 session 所有权，处理线程卸载、重载后 runtime 变化的情况。 | 加强多代理隔离，避免仅凭 thread ID 触达其他会话中的代理。 |
| [#65299：转录配置变化时重建 Guardian 历史](https://github.com/openai/codex/pull/65299) | 分类器目录刷新、证据计数规则改变时，不再沿用旧游标。 | 避免新配置需要的历史证据被跳过。 |
| [#65276：关联 Guardian 失败报告与审查、响应 ID](https://github.com/openai/codex/pull/65276) | 将失败记录定位到具体 review 和 provider response。 | 改善单轮多次审查及拒绝复议场景的可追踪性。 |
| [#65244：Guardian v2 根据实际 token 用量软重置](https://github.com/openai/codex/pull/65244) | 保存评分会话返回的上下文 token 计数，减少保守图像估算的影响。 | 降低上下文仍有余量时过早重置的可能。 |
| [#65236：符合条件的会话默认自动审批审查](https://github.com/openai/codex/pull/65236) | 在 OpenAI provider、Guardian 开关、权限及审批策略等条件满足且未显式配置时，默认选择 `auto_review`。 | 推进自动审批，但并非对所有会话无条件启用。 |
| [#65241：线程启动时预取 Git 归属策略](https://github.com/openai/codex/pull/65241) | 将策略请求提前，与 MCP 初始化重叠执行。 | 针对首轮可能出现的最长约五秒等待，减少串行初始化开销。 |
| [#65238：主题变化和重新聚焦时刷新 TUI 颜色](https://github.com/openai/codex/pull/65238) | 在支持的 Unix 终端跟踪颜色变化并更新界面。 | 减少深浅主题切换后输入区域仍使用旧颜色的问题。 |
| [#65216：支持配置 TUI 对话最大宽度](https://github.com/openai/codex/pull/65216) | 通过 `tui.max_conversation_width` 限制对话记录与输入框宽度。 | 改善宽屏终端的阅读和编辑体验。 |
| [#65212：OAuth SSH 隧道增加 WebSocket 回退](https://github.com/openai/codex/pull/65212) | 为 HTTP/3、HTTP/2 `CONNECT` 受限网络增加回退路径。 | 提升代理、企业网络等环境下的隧道连接兼容性。 |
| [#65211：`/diff` 展示暂存区变更](https://github.com/openai/codex/pull/65211) | 分别比较 index 与 `HEAD`、工作区与 index，并标注暂存补丁。 | 避免开发者在提交前审查时遗漏已暂存修改。 |

## 5. 功能需求趋势

以下趋势来自所展示样本，不代表完整仓库的需求占比。

- **用量与服务状态更透明**  
  用户不仅关心剩余额度，也希望区分容量不足、请求限流、实际消耗与服务档位。恢复 IDE 状态栏用量入口是明确诉求。  
  相关：[用量指示器 #65289](https://github.com/openai/codex/issues/65289)、[服务档位 #65228](https://github.com/openai/codex/issues/65228)。

- **长期多代理协作与记忆**  
  需求开始强调固定角色、持续记忆和项目所有权，而不只是并行启动多个代理。  
  相关：[多代理研发团队 #65281](https://github.com/openai/codex/issues/65281)。

- **会话资产的备份、恢复与检索**  
  备份迁移、远程搜索、快捷切换与项目归属问题共同表明：会话正成为需要可靠管理的开发资产。  
  相关：[备份恢复中心 #65232](https://github.com/openai/codex/issues/65232)、[远程搜索失效 #65264](https://github.com/openai/codex/issues/65264)、[聊天列表遗漏 #65277](https://github.com/openai/codex/issues/65277)。

- **IDE、MCP 与本地执行的一致性**  
  开发者期待同一工作流在桌面端和 IDE 中具有一致的命令执行、授权及状态展示行为。  
  相关：[沙箱命令挂起 #65269](https://github.com/openai/codex/issues/65269)、[MCP OAuth #65270](https://github.com/openai/codex/issues/65270)。

- **更高效、可解释的代理行为**  
  用户要求减少重复构建和测试，同时希望安全拒绝提供可诊断依据。部分报告来自 ChatGPT 或 Remote MCP 边界，不应全部归因于 Codex CLI。  
  相关：[重复工具调用 #65231](https://github.com/openai/codex/issues/65231)、[安全检查诊断 #65284](https://github.com/openai/codex/issues/65284)。

## 6. 开发者关注点

1. **任务能否稳定完成，优先于界面增强。** 容量错误、响应缓慢和断连直接中断工作流；反馈应同时记录版本、时间、模型、错误码与账户额度，以帮助区分客户端和服务端问题。  
   参考：[#65285](https://github.com/openai/codex/issues/65285)、[#65250](https://github.com/openai/codex/issues/65250)。

2. **Windows 的系统级稳定性值得优先排查。** 内存提交量异常、安装循环和沙箱挂起是不同故障路径，目前没有证据说明它们同源。  
   参考：[#65283](https://github.com/openai/codex/issues/65283)、[#65247](https://github.com/openai/codex/issues/65247)、[#65269](https://github.com/openai/codex/issues/65269)。

3. **成本需要可解释，工具调用需要有收益。** 快速消耗额度与反复构建测试叠加，会降低开发者对任务成本和完成时间的可预测性。  
   参考：[#65278](https://github.com/openai/codex/issues/65278)、[#65231](https://github.com/openai/codex/issues/65231)。

4. **自动审批的推进需要配套诊断能力。** Guardian 相关 PR 正加强证据管理与失败关联，但不能据此认定社区报告的误拒绝已获修复。  
   参考：[#65276](https://github.com/openai/codex/pull/65276)、[#65275](https://github.com/openai/codex/issues/65275)。

**今日判断：** 当前最值得跟踪的不是 Alpha 发布数量，而是容量与性能反馈能否获得可复现诊断、Windows 严重稳定性问题是否得到确认，以及 Guardian 与多代理隔离改动何时进入明确可验证的发布版本。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-03**  
**项目：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

> 本日报基于提供的 GitHub 数据快照。部分发布说明被截断；Issue 仅提供 5 条，因此全部收录，不补造至 10 条。PR 的 `CLOSED` 状态不等同于已合并，涉及版本收录情况以发布说明为依据。

## 1. 今日速览

Gemini CLI 发布 **v0.72.0 稳定版**及多个预览、Nightly 版本，其中最新 Nightly 明确包含 **ACP 会话关闭能力**和 Google Cloud 项目 ID 环境变量兼容修复。社区反馈集中在安全边界与状态可信度：沙箱策略损坏后权限放宽、退出登录未清除 API Key、会话删除失败却报告成功，均值得优先关注。开发侧则持续推进工具调用超时、MCP 分页约束和 ACP 配额透传，但相关 PR 多数仍处于开放状态。

## 2. 版本发布

| 版本 | 已知更新 | 开发者关注点 |
|---|---|---|
| [v0.72.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0) | 修复 `dir/**` 模式下嵌套 `.gitignore` 否定规则的处理问题 | 有助于改善复杂仓库中的文件忽略行为；其余说明被截断，无法完整评估 |
| [v0.73.0-preview.2](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-preview.2) | 可见记录包括版本维护及 IDE CLI 命令引用相关修复条目 | 修复说明不完整，建议升级前核对完整发布记录 |
| [v0.73.0-nightly.20261202.ge98c23e8a](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261202.ge98c23e8a) | 一致支持 `GOOGLE_CLOUD_PROJECT_ID` 回退；实现 ACP `session/close` 并声明能力 | 适合需要验证云项目配置兼容性、ACP 会话资源释放的开发者 |
| [v0.72.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0-preview.1) | 通过 cherry-pick 对前一预览版进行补丁更新 | 数据未提供补丁的具体行为变更，不宜推断修复范围 |

## 3. 社区热点 Issues

以下 5 条均为 **OPEN、待分诊**。当前每条仅有 1–2 条评论、均为 0 个 👍，尚不足以判断广泛社区热度；排序主要依据潜在影响。

### ① 沙箱配置损坏后回退到宽松默认策略
[Issue #30581](https://github.com/google-gemini/gemini-cli/issues/30581) · 1 条评论

- **问题**：`sandbox.toml` 格式错误或被截断时，据报告会静默回退到默认配置，可能丢失只读限制，并将 `allowOverrides` 恢复为 `true`。
- **重要性**：配置异常不应意外扩大权限，这是本批反馈中最值得优先核查的安全边界问题。
- **社区进展**：已有对应修复 PR [#30579](https://github.com/google-gemini/gemini-cli/pull/30579)，仍待审查。

### ② `/auth signout` 未清除 CLI 保存的 Gemini API Key
[Issue #30582](https://github.com/google-gemini/gemini-cli/issues/30582) · 1 条评论

- **问题**：命令宣称清除所有缓存凭据，但报告指出实现仅清理 OAuth 凭据，未清除 CLI 保存的 API Key。
- **重要性**：影响共享环境中的凭据管理，也让用户对“已退出登录”的理解与实际状态不一致。
- **社区进展**：已有修复 PR [#30585](https://github.com/google-gemini/gemini-cli/pull/30585)，尚未显示落地。

### ③ 会话文件删除失败，界面仍报告成功
[Issue #30583](https://github.com/google-gemini/gemini-cli/issues/30583) · 2 条评论

- **问题**：报告指出，删除主会话文件或清理附件发生非 `ENOENT` 错误时，错误被记录但未向上传播，CLI 仍显示删除完成。
- **重要性**：用户可能误以为本地会话数据已清理，实际文件仍留在磁盘。
- **社区进展**：当前数据中未见对应修复 PR，需继续关注错误传播与界面状态一致性。

### ④ 不可信命令参数检测出现误报
[Issue #30573](https://github.com/google-gemini/gemini-cli/issues/30573) · 2 条评论

- **问题**：反馈涉及 `/dev/null`、`/bin/ls`、`grep -e` 等常见用法，安全检测可能覆盖用户策略中的 `ALLOW` 决策。
- **重要性**：误报会阻断正常工作流，并削弱用户对安全提示和策略系统的信任。
- **社区进展**：尚处待分诊状态；报告正文也提及 `--yolo`，具体模式范围仍需复现确认。

### ⑤ ACP 已获取账户配额，但客户端无法读取
[Issue #30574](https://github.com/google-gemini/gemini-cli/issues/30574) · 2 条评论

- **需求**：在认证和提示响应的 `_meta` 中传递 Code Assist 账户配额桶信息。
- **重要性**：让 ACP 客户端能够展示剩余额度，而不必仅依赖 token 计数推测。
- **社区进展**：作者已提交实现 PR [#30584](https://github.com/google-gemini/gemini-cli/pull/30584)，形成明确的需求—实现链路。

## 4. 重要 PR 进展

以下精选 10 项，优先覆盖安全性、工具执行可靠性和协议集成。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#30579：损坏沙箱策略的安全处理](https://github.com/google-gemini/gemini-cli/pull/30579) | OPEN | 防止策略文件读取或解析失败时丢失只读、禁止覆盖等限制，对应 #30581。 |
| [#30585：退出登录清理 API Key](https://github.com/google-gemini/gemini-cli/pull/30585) | OPEN | 补齐 `/auth signout` 对 CLI 保存的 Gemini API Key 的清理，对应 #30582。 |
| [#30591：保留多模态历史中的确认轮次](https://github.com/google-gemini/gemini-cli/pull/30591) | OPEN · P1 | 音视频通过二进制注入路径读取时，将合成确认轮次保留为普通文本，避免其在剥离 thought 内容时被移除。 |
| [#30590：单次工具调用超时](https://github.com/google-gemini/gemini-cli/pull/30590) | OPEN · P3 | 新增 `tools.callTimeout`，单位为秒，默认 `0` 即禁用；超时触发取消信号，并返回可恢复的 `TOOL_CALL_TIMEOUT` 错误。标注 `help wanted`。 |
| [#30587：超长单行后台日志读取](https://github.com/google-gemini/gemini-cli/pull/30587) | OPEN · P2 | 修复单行超过 64 KB 时日志尾部读取为空的问题，同时处理窗口边界上的 UTF-8 损坏和不必要的丢行。标注 `help wanted`。 |
| [#30584：向 ACP 客户端透传配额](https://github.com/google-gemini/gemini-cli/pull/30584) | OPEN | 将已获取的 Code Assist 配额传给 ACP 客户端，补齐认证和模型响应中的配额可见性。 |
| [#30572：约束 MCP 资源分页](https://github.com/google-gemini/gemini-cli/pull/30572) | OPEN | 增加分页边界、重复及循环游标检测，并传播 `AbortSignal`，降低异常服务端导致资源发现持续运行的风险。 |
| [#30571：修正 A2A 任务归档目录](https://github.com/google-gemini/gemini-cli/pull/30571) | OPEN | 修复 `GCSTaskStore.save()` 使用 `process.cwd()` 而非任务已验证工作目录的问题，提升归档内容准确性。 |
| [#30568：ACP 会话关闭能力](https://github.com/google-gemini/gemini-cli/pull/30568) | CLOSED；Nightly 已列入 | 实现 `session/close`，在初始化时声明关闭能力，并在客户端请求后释放会话资源。 |
| [#30567：遥测兼容性与日志降噪](https://github.com/google-gemini/gemini-cli/pull/30567) | OPEN | 使用 `metricReaders` 替代弃用配置，并将内存监控日志限制在 debug 模式，减少正常运行时的警告与噪声。 |

## 5. 功能需求趋势

基于全部 5 条 Issue，本期主要体现以下方向，而非新模型或 IDE 功能扩张：

- **安全策略既要可靠，也要减少误报**：一方面要求配置损坏时不放宽权限，另一方面希望合法命令不被安全检测误拦截。见 [#30581](https://github.com/google-gemini/gemini-cli/issues/30581)、[#30573](https://github.com/google-gemini/gemini-cli/issues/30573)。
- **操作结果必须与真实状态一致**：删除会话、退出登录不仅需要成功提示，更需要实际完成文件及凭据清理。见 [#30583](https://github.com/google-gemini/gemini-cli/issues/30583)、[#30582](https://github.com/google-gemini/gemini-cli/issues/30582)。
- **ACP 客户端需要更完整的账户状态**：需求从“能够调用”延伸到“能够了解额度和使用状态”，提升集成应用的可观测性。见 [#30574](https://github.com/google-gemini/gemini-cli/issues/30574)。

## 6. 开发者关注点

1. **不要仅依赖成功提示判断清理完成。** 对会话删除和退出登录，敏感环境应额外验证实际文件或凭据状态。相关反馈：[会话删除](https://github.com/google-gemini/gemini-cli/issues/30583)、[凭据清理](https://github.com/google-gemini/gemini-cli/issues/30582)。
2. **将异常配置路径纳入安全测试。** 除有效策略外，还应测试截断、语法错误和读取失败等情况，确认不会意外放宽权限。相关反馈：[沙箱策略回退](https://github.com/google-gemini/gemini-cli/issues/30581)。
3. **长时间运行的工具链需要明确的取消与边界机制。** 单次工具超时、MCP 分页约束和后台日志边界处理正在补齐，但目前仍是开放 PR，不能视为已发布能力。参见 [#30590](https://github.com/google-gemini/gemini-cli/pull/30590)、[#30572](https://github.com/google-gemini/gemini-cli/pull/30572)、[#30587](https://github.com/google-gemini/gemini-cli/pull/30587)。
4. **ACP 集成需区分已发布与待实现能力。** 会话关闭已列入本次 Nightly；配额透传仍待审查，客户端接入时不应假定两者均已可用。参见 [#30568](https://github.com/google-gemini/gemini-cli/pull/30568)、[#30584](https://github.com/google-gemini/gemini-cli/pull/30584)。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-03** · [项目仓库](https://github.com/github/copilot-cli)

> 数据说明：本报依据所提供的数据整理，活动主要发生于 12 月 2 日；部分发布说明被截断。PR 列表仅有 1 条，且更新时间为 12 月 1 日，与“过去 24 小时”口径不完全一致，下文单独注明。

## 1. 今日速览

Copilot CLI 发布 **v1.0.119 及多个带后缀版本**，重点涉及会话目录切换、终端重启后的会话恢复，以及 Windows 沙箱、后台代理和交互状态修复。社区反馈主要集中在**权限与企业策略、MCP OAuth 稳定性、时间线渲染**；15 条更新 Issue 中，14 条仍开放、1 条已关闭，但评论和点赞较少，暂不宜据此判断广泛共识。

## 2. 版本发布

| 版本 | 主要变化 |
|---|---|
| [v1.0.119](https://github.com/github/copilot-cli/releases/tag/v1.0.119) | 可在 Settings 中启用 **Change session directory** 工具，让代理在会话中将工具工作目录切换至另一已有目录，且不重新加载项目配置；加入兼容终端的本地会话自动恢复。 |
| [v1.0.119-4](https://github.com/github/copilot-cli/releases/tag/v1.0.119-4) | 同样列出会话目录切换功能；改进插件更新结果反馈，区分发生变化和已是最新的插件。后续说明被截断。 |
| [v1.0.119-3](https://github.com/github/copilot-cli/releases/tag/v1.0.119-3) | 修正先执行 `cd` 的 Shell 命令读取 `~-`、`$_` 和前一目录时的语义；涉及 `/clear`、`/reset` 关闭会话时未发送提示词的恢复。 |
| [v1.0.119-2](https://github.com/github/copilot-cli/releases/tag/v1.0.119-2) | Ctrl+C 中断的子代理和工具调用显示为“取消”而非“失败”；修正模型不可用或提示词钩子阻止请求后的排版；包含工作区 MCP 加载可靠性修复，但触发条件不完整。 |
| [v1.0.119-1](https://github.com/github/copilot-cli/releases/tag/v1.0.119-1) | 修复 Windows 沙箱中的 pnpm 12、`uv tool` 和 .NET 构建问题；后台代理失败后，等待中的会话可自动恢复，无须另发提示词。 |
| [v1.0.119-0](https://github.com/github/copilot-cli/releases/tag/v1.0.119-0) | 支持 **Program Resume Protocol（OSC 7577）**，在兼容终端重启后恢复已保存的本地会话；优化符合条件的本地 Git 提交的 Assisted Permissions 确认流程，具体限制需查看完整说明。 |

**升级提示：**会话恢复能力已经出现在发布说明中，但相关需求 [#5637](https://github.com/github/copilot-cli/issues/5637) 仍为开放状态；不能仅凭功能名称认定该 Issue 已全部解决。

## 3. 社区热点 Issues

以下按潜在影响和技术价值筛选，并非按热度排序。除特别注明外，均为 **OPEN、0 评论、0 👍**。

| Issue | 核心问题与关注价值 | 社区反应 / 状态 |
|---|---|---|
| [#5645：Plan mode 缺少临时工作空间](https://github.com/github/copilot-cli/issues/5645) | 只读调查也可能需要解包、下载或生成临时文件；当前限制使依赖制品检查的规划任务无法推进，暴露“只读规划”与实际分析流程之间的边界问题。 | 尚无讨论。 |
| [#5644：命令授权判断异常](https://github.com/github/copilot-cli/issues/5644) | 用户报告复合 Shell 命令的授权判断有误。关系到权限提示的准确性与信任，但现有摘要不足以确定是误拦截还是误放行。 | 尚无讨论，需进一步复现。 |
| [#5639：限制 `--plugin-dir`](https://github.com/github/copilot-cli/issues/5639) | 希望通过托管配置禁用该参数或限定可信路径，避免本地插件加载入口削弱企业批准的插件来源策略。 | 尚无讨论；属于重要的治理边界诉求，不能据此认定已确认安全漏洞。 |
| [#5631：企业写入审批被静默拒绝后挂起](https://github.com/github/copilot-cli/issues/5631) | Copilot app 在要求逐次审批的策略下仍展示“Allow for session”，选择后被拒绝且代理挂起。说明界面选项与有效策略之间可能不一致。 | 尚无讨论；报告环境为 macOS app 1.5.0、内置 CLI 1.0.115，并非最新 CLI。 |
| [#5636：远程 MCP 在 OAuth 令牌到期后断连](https://github.com/github/copilot-cli/issues/5636) | 报告称订阅恢复在令牌刷新完成前放弃，导致工具丢失。对长时间运行、依赖短期访问令牌的代理任务影响较大。 | 尚无讨论。 |
| [#5632：Google Workspace MCP 缺少 OAuth client secret 配置](https://github.com/github/copilot-cli/issues/5632) | 授权已能到达 Google 同意页面，但令牌交换因缺少 `client_secret` 失败，表明 OAuth 兼容性仍有缺口。 | 尚无讨论；报告基于 1.0.118。 |
| [#5643：Kitty 图形协议内联图片不显示](https://github.com/github/copilot-cli/issues/5643) | 用户在 1.0.119、Ghostty/Rex 中开启 `inlineImages` 后只看到文本占位符，值得在升级后验证图像展示链路。 | 尚无讨论；属于用户报告的回归现象。 |
| [#5637：支持终端重启恢复会话](https://github.com/github/copilot-cli/issues/5637) | 请求通过 OSC 7577 恢复对话，与本次发布方向直接对应，有助于减少终端重启造成的上下文中断。 | **1 👍、0 评论，仍开放**；功能已见发布说明，实际覆盖范围待验证。 |
| [#5642：集中配置 OTLP 指标 temporality](https://github.com/github/copilot-cli/issues/5642) | 希望管理员通过 managed settings 强制使用 delta 等指标时序方式，改善企业遥测管道适配。 | **1 👍、0 评论**，是本批次少数有点赞的需求之一。 |
| [#5640：ACP `session/new` 被扩展启动审批阻塞](https://github.com/github/copilot-cli/issues/5640) | 外部客户端通过 ACP 启动会话时，扩展审批可能使请求一直不返回，影响工具集成和自动化启动。 | **已关闭，1 评论、0 👍**；数据未提供关闭原因，不能确认修复版本。 |

## 4. 重要 PR 进展

本次数据仅提供 **1 条 PR**，不补足或推测其余 9 条。

### [#5634：更新 LICENSE.md，增加法语版本](https://github.com/github/copilot-cli/pull/5634)
- **状态：**OPEN；作者：`nkasuku`。
- **内容：**加入法语许可证及补充说明，PR 描述称用于满足魁北克法律相关要求。
- **意义：**属于许可文本与本地化合规工作，不涉及 CLI 功能或运行时修复。
- **数据限制：**更新时间为 **2026-12-01**，不作为过去 24 小时内新增进展；评论数缺失，不能判断讨论活跃度。

## 5. 功能需求趋势

### 权限管理从“可审批”走向“策略一致、边界清晰”
命令授权、插件路径限制、扩展跨目录授权，以及企业策略下的审批挂起，反映开发者需要的不只是更多授权选项，而是**准确且可解释的权限行为**。  
相关：[授权判断 #5644](https://github.com/github/copilot-cli/issues/5644)、[插件路径 #5639](https://github.com/github/copilot-cli/issues/5639)、[扩展全局审批 #5635](https://github.com/github/copilot-cli/issues/5635)、[企业审批 #5631](https://github.com/github/copilot-cli/issues/5631)。

### MCP 关注点转向长会话认证稳定性
反馈已不仅是“能否连接”，还包括令牌刷新、订阅恢复和 confidential OAuth client 支持。  
相关：[令牌到期断连 #5636](https://github.com/github/copilot-cli/issues/5636)、[Google OAuth #5632](https://github.com/github/copilot-cli/issues/5632)。

### 会话连续性与集成体验成为产品主线
终端恢复、ACP 启动与 BYOK 稳定会话标识，都指向跨进程、跨客户端保留会话上下文及关联能力。  
相关：[终端恢复 #5637](https://github.com/github/copilot-cli/issues/5637)、[ACP 启动 #5640](https://github.com/github/copilot-cli/issues/5640)、[BYOK 会话标识 #5630](https://github.com/github/copilot-cli/issues/5630)。

### 终端交互需要更稳定、更低噪声
图片不显示、思考行反复展开，以及 `groups` 模式展开单个工具调用，集中体现时间线可读性问题。  
相关：[内联图片 #5643](https://github.com/github/copilot-cli/issues/5643)、[思考行抖动 #5641](https://github.com/github/copilot-cli/issues/5641)、[分组展开 #5638](https://github.com/github/copilot-cli/issues/5638)。

### 企业运维与实际工作流适配需求增加
集中遥测配置、规划模式临时空间和 Shell 多行输入，分别反映组织部署与日常开发流程的适配需求。  
相关：[OTLP 配置 #5642](https://github.com/github/copilot-cli/issues/5642)、[规划临时空间 #5645](https://github.com/github/copilot-cli/issues/5645)、[反斜杠输入 #5633](https://github.com/github/copilot-cli/issues/5633)。

## 6. 开发者关注点

- **优先避免“无响应、需人工唤醒”。**ACP 启动阻塞、策略审批挂起和 MCP 工具断连，均会直接中断代理工作流。关注 [#5640](https://github.com/github/copilot-cli/issues/5640)、[#5631](https://github.com/github/copilot-cli/issues/5631)、[#5636](https://github.com/github/copilot-cli/issues/5636)。
- **升级验证不能只测正常文本对话。**建议补测 Kitty 图片、时间线展开及手动多行 Shell 输入。关注 [#5643](https://github.com/github/copilot-cli/issues/5643)、[#5638](https://github.com/github/copilot-cli/issues/5638)、[#5633](https://github.com/github/copilot-cli/issues/5633)。
- **企业策略需要端到端一致。**插件入口、审批范围和界面选项应与实际强制策略保持一致，而非仅依赖配置项存在。关注 [#5639](https://github.com/github/copilot-cli/issues/5639)、[#5635](https://github.com/github/copilot-cli/issues/5635)、[#5631](https://github.com/github/copilot-cli/issues/5631)。
- **规划模式需要受控的临时写入能力。**为制品调查提供明确边界的 scratch space，可能比简单放宽只读限制更符合用户意图。关注 [#5645](https://github.com/github/copilot-cli/issues/5645)。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**2026-12-03｜仓库：[anomalyco/opencode](https://github.com/anomalyco/opencode)**

> 统计口径：过去 24 小时更新的数据，共 50 条 Issues、50 条 PR；本报基于提供的 30 条 Issue 与 20 条 PR 摘要筛选分析，记录日期均为 12 月 2 日。PR 评论数缺失，不据此判断热度；**CLOSED 不等于已合并或已发布**。

## 一、今日速览

过去 24 小时没有新版本发布，社区动态集中在 **V2 会话可靠性、桌面端交互和跨平台兼容性**。风险上最值得关注的是用户报告的 `fanout` 子会话递归派生，以及自动化调度在 Durable Object 被驱逐后停摆；修复侧则已出现重试钩子、Code Mode 压缩构建和桌面 Shell 环境探测等针对性 PR。功能诉求主要指向更清晰的会话导航、浏览器状态隔离和移动端输入体验。

## 二、社区热点 Issues

以下按技术影响和开发者相关性筛选，并非单纯按评论数排序；当前样本讨论量整体较低。

| Issue | 核心问题与重要性 | 社区反应 / 当前状态 |
|---|---|---|
| **[① #67820：fanout 子会话无限递归派生](https://github.com/anomalyco/opencode/issues/67820)** | 用户报告子会话重复调用 `fanout`、使用相同提示继续生成子会话，持续约 19 小时且跨服务重启。涉及多代理执行边界、资源消耗及任务终止可靠性，应优先核实。 | **OPEN / triaging，1 条评论**；所给 PR 中未见对应修复。 |
| **[② #67737：Workerd 自动化在对象被驱逐后不运行](https://github.com/anomalyco/opencode/issues/67737)** | 调度器依赖内存循环，未设置 Durable Object alarm；新 isolate 还可能等待旧调度租约最多 60 秒。影响嵌入式、无人值守自动化的可靠性。 | **OPEN，1 条评论**，标记为模拟复现。 |
| **[③ #67818：会话生成绕过重试钩子](https://github.com/anomalyco/opencode/issues/67818)** | `session.generate` 未使用已准备的会话级重试回调，导致插件 `session.retry` 钩子及内置 provider 重试策略不执行。影响插件对重试行为的控制。 | **OPEN，1 条评论**；已有对应修复 PR **#67821**。 |
| **[④ #67798：Code Mode 压缩构建运行失败](https://github.com/anomalyco/opencode/issues/67798)** | `0.0.0-dev-1384` 的打包、压缩构建中，返回 Effect 的宿主函数出现运行时类型错误，涉及 `Bun.write`、`agent`、`llm` 等调用。 | **CLOSED，2 条评论**；对应 PR **#67799 仍为 OPEN**，不能据此认定已交付修复。 |
| **[⑤ #67766：撤销或分叉重新引入已移除图片](https://github.com/anomalyco/opencode/issues/67766)** | 超过 25 MiB 图片预算后，图片裁剪决策会随当前消息列表重新计算；撤销或分叉可能恢复旧图片，并从较早位置改写提示缓存。影响长多模态会话的缓存稳定性。 | **OPEN，1 条评论**，标记为模拟复现。 |
| **[⑥ #67735：最大步数强制总结提示影响推理模型](https://github.com/anomalyco/opencode/issues/67735)** | 最后一步移除工具并注入强硬的文本总结指令，用户反馈其损害长上下文推理表现。暴露出代理执行预算与模型收尾策略之间的张力。 | **CLOSED，4 条评论**，为所展示 Issue 中评论数第二多；关闭原因未提供。 |
| **[⑦ #67777：Shell 欢迎信息污染桌面环境变量](https://github.com/anomalyco/opencode/issues/67777)** | 登录 Shell 在 `env -0` 前输出 MOTD，解析器可能将其中含 `=` 的内容误识别为环境变量。影响 Linux 桌面环境初始化的可靠性。 | **OPEN，2 条评论**，标记为模拟复现；已有 PR **#67780**。 |
| **[⑧ #67803：内置浏览器跨项目共享登录状态](https://github.com/anomalyco/opencode/issues/67803)** | 历史、Cookie 与登录状态在所有会话和项目间共享。对多账号测试及项目隔离场景重要，但目前不能据此认定存在安全漏洞。 | **OPEN，1 条评论**，归类为功能需求；所给 PR 中未见隔离方案。 |
| **[⑨ #67740：Windows 会话结束后工作目录仍被锁定](https://github.com/anomalyco/opencode/issues/67740)** | 会话使用独立 Git worktree 的服务工作流中，结束后目录仍被占用，可能阻碍清理和后续任务。值得依赖临时工作区的开发者关注。 | **OPEN，1 条评论**；所给数据未显示修复 PR。 |
| **[⑩ #67809：停止后提示词回填延迟约一秒](https://github.com/anomalyco/opencode/issues/67809)** | macOS 桌面开发版中，停止尚未回答的会话后，提示词不能立即回到输入框。影响“停止—修改—重试”的高频操作。 | **OPEN，5 条评论**，是所展示 Issue 中讨论最多的一项。 |

## 三、重要 PR 进展

以下 10 项均为 **OPEN**，代表正在推进的变更，尚不能视为已合并或发布。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[① #67821：生成流程遵循重试钩子](https://github.com/anomalyco/opencode/pull/67821)** | 修正 `SessionGenerate` 绕过会话级重试逻辑的问题，对应 #67818。 | 让插件重试控制和 provider 重试策略在生成路径上生效。 |
| **[② #67799：修复 Code Mode 压缩构建识别](https://github.com/anomalyco/opencode/pull/67799)** | 不再依赖类名识别 psychoscript `HostWork`，针对 #67798 的开发版回归。 | 避免压缩改名导致返回 Effect 的宿主函数失效。 |
| **[③ #67780：过滤登录 Shell 启动输出](https://github.com/anomalyco/opencode/pull/67780)** | 调整桌面环境探测，避免将 MOTD 等启动输出当作环境变量解析。 | 提升 Linux 桌面端对定制 Shell 环境的兼容性。 |
| **[④ #67828：修复数据站服务端构建](https://github.com/anomalyco/opencode/pull/67828)** | 将排名辅助函数移出 `lib/benchmarks`，处理 Nitro 构建中的 `"ssr_exports" is not declared` 错误。 | 针对阻断数据站部署流水线的构建问题。 |
| **[⑤ #67776：Linux 平台包声明 libc](https://github.com/anomalyco/opencode/pull/67776)** | 为 Linux 平台包清单补充 `libc` 元数据，使 npm 能跳过不匹配的二进制包。 | 改善 glibc、musl 环境下的安装选择。 |
| **[⑥ #67815：统一上下文 Token 用量字段](https://github.com/anomalyco/opencode/pull/67815)** | 将顶层 `contextTokens` 移入 `TokenUsage.Info`，表示为可选的 `tokens.context`。 | SDK、事件消费和用量统计集成方应关注字段结构变化。 |
| **[⑦ #67795：扩展 New navigation 实验](https://github.com/anomalyco/opencode/pull/67795)** | 为新导航实验继续加入高级设置、归档和行布局，仍由实验开关控制。 | 推进会话组织与导航体验调整，尚非默认稳定功能。 |
| **[⑧ #67826：模型选择器优先列出新版本](https://github.com/anomalyco/opencode/pull/67826)** | 调整模型名称排序，解决同系列版本按普通字符串比较时旧版本在前的问题。 | 降低选择较新模型版本的操作成本。 |
| **[⑨ #67811：跳过 macOS Bash 3.2 不支持的测试](https://github.com/anomalyco/opencode/pull/67811)** | 对系统 Bash 3.2 无法运行的两类测试作条件跳过，对应 #67810。 | 减少平台测试误报；这是测试兼容性调整，不是产品运行时修复。 |
| **[⑩ #67823：卸载时清理安装器 PATH 配置](https://github.com/anomalyco/opencode/pull/67823)** | 修正 `~/.opencode/bin` 中存在其他文件时，卸载跳过 Shell 配置清理的问题。 | 改善 CLI 卸载完整性，减少环境配置残留。 |

## 四、功能需求趋势

从已展示的功能类 Issues 看，诉求主要聚焦以下方向；由于仅有部分样本，不能据此推断全社区需求排名。

- **会话列表成为信息与管理中心**：用户希望在侧栏直接看到模型供应商标识、代码增删量和文件变更数，减少切换会话确认状态的成本。  
  相关：[供应商 Logo #67745](https://github.com/anomalyco/opencode/issues/67745)、[会话变更统计 #67804](https://github.com/anomalyco/opencode/issues/67804)。

- **桌面端更紧凑、控制更一致**：小窗口布局和不依赖输入框焦点的停止快捷键，反映出用户对高频操作效率的要求。  
  相关：[压缩顶部栏 #67794](https://github.com/anomalyco/opencode/issues/67794)、[全局停止快捷键 #67808](https://github.com/anomalyco/opencode/issues/67808)。

- **项目与会话隔离更明确**：内置浏览器共享历史与登录状态的反馈，表明多项目、多账号工作流需要更明确的隔离选项。  
  相关：[浏览器状态共享 #67803](https://github.com/anomalyco/opencode/issues/67803)。

- **移动端输入需要多语言与连续编辑支持**：Android 用户要求指定语音识别语言，并希望滚动历史时保留键盘。  
  相关：[听写语言选择 #67819](https://github.com/anomalyco/opencode/issues/67819)、[滚动关闭键盘 #67738](https://github.com/anomalyco/opencode/issues/67738)。

- **TUI 定制与反馈闭环继续深化**：需求从视觉主题延伸到交互语义，例如独立设置光标颜色、在主会话拒绝操作时补充原因。  
  相关：[光标颜色 #67786](https://github.com/anomalyco/opencode/issues/67786)、[主会话拒绝原因 #67749](https://github.com/anomalyco/opencode/issues/67749)。

## 五、开发者关注点

1. **优先核实无人值守任务的可控性。** `fanout` 递归派生与自动化调度停摆，分别触及“能否停下”和“能否按时运行”两个基础边界；两者目前仍为开放问题。  
   参考：[#67820](https://github.com/anomalyco/opencode/issues/67820)、[#67737](https://github.com/anomalyco/opencode/issues/67737)。

2. **插件与 SDK 使用方应关注执行语义和 Schema 变化。** 重试钩子是否覆盖所有生成路径、Token 用量字段如何组织，都会影响扩展行为与下游数据消费。  
   参考：[#67818](https://github.com/anomalyco/opencode/issues/67818)、[PR #67815](https://github.com/anomalyco/opencode/pull/67815)。

3. **长会话成本控制需要兼顾模型行为。** 图片预算、提示缓存和步数上限不只是容量问题，也会改变恢复会话、分叉及最终总结的表现。  
   参考：[#67766](https://github.com/anomalyco/opencode/issues/67766)、[#67735](https://github.com/anomalyco/opencode/issues/67735)。

4. **跨平台细节仍是稳定性的重要来源。** Linux Shell 输出、macOS 老版本 Bash、Windows 工作目录锁与设备配对错误，说明桌面和服务工作流需要分别验证。  
   参考：[#67777](https://github.com/anomalyco/opencode/issues/67777)、[#67810](https://github.com/anomalyco/opencode/issues/67810)、[#67740](https://github.com/anomalyco/opencode/issues/67740)、[#67767](https://github.com/anomalyco/opencode/issues/67767)。

**总体判断：** 当前样本显示，OpenCode V2 的关注点正在从功能覆盖转向执行可靠性和日常操作打磨。短期最值得追踪的是高影响会话问题的复现结论，以及已有修复 PR 的合并、发布状态。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-03

## 1. 今日速览

今日关注点集中在 **认证一致性、扩展生命周期与基础工具可靠性**：共享 `ModelRuntime` 的子会话可能破坏虚拟模型，`@types/` 路径解析和会话导出计费也出现了具体问题，其中后两项已有开放中的修复 PR。PR 侧还出现了 Windows 依赖安全升级、Groq 工具调用兼容性及终端输入处理等修复提案，但本批数据未提供合并信息，不能将“已关闭”视为“已修复上线”。

> **统计口径**：所给数据包含 27 条 Issue（5 条开放、22 条关闭）和 19 条 PR（4 条开放、15 条关闭），无新 Release。记录日期覆盖 12 月 1—2 日，以下按所提供的采集批次整理；项目链接按条目指向 `earendil-works/pi`。所有 Issue 均为 0 👍、0—2 条评论，因此“热点”依据技术影响筛选，而非讨论热度。

## 2. 社区热点 Issues

| Issue | 核心问题与重要性 | 社区反应与当前状态 |
|---|---|---|
| [#12770 共享 ModelRuntime 导致虚拟模型失效](https://github.com/earendil-works/pi/issues/12770) | 子代理重复注册虚拟模型后，子会话销毁可能使父会话路由指向过期扩展上下文。影响多代理架构及模型别名扩展的可靠性。 | **开放，2 条评论**；本批数据未见对应修复 PR。 |
| [#12758 文件工具丢失目录名前的 `@`](https://github.com/earendil-works/pi/issues/12758) | `read`、`edit`、`ls` 无法访问现有 `@types/`，`write` 还可能写入错误的 `types/` 目录。对 TypeScript 项目有直接影响。 | **开放，0 条评论**；作者已提交修复 PR #12759。 |
| [#12762 导出会话低估 token 和成本](https://github.com/earendil-works/pi/issues/12762) | 导出页未完整计入缓存预热、压缩、工具结果等用量，与 `/session` 不一致，影响成本复盘和审计。 | **开放，0 条评论**；已有修复 PR #12763。 |
| [#12756 `/mcp` 对 provider 认证显示 OAuth 提示](https://github.com/earendil-works/pi/issues/12756) | 使用 `auth.provider` 的服务仍显示 OAuth “Sign in”和 MCP 登录提示，与 CLI 行为不一致，容易误导配置。 | **开放，0 条评论**；已有修复 PR #12757。 |
| [#12779 Pi-Durable 缺少凭据时错误信息不准确](https://github.com/earendil-works/pi/issues/12779) | 缺少 API key 却提示 `Provider is not configured: radius`，将认证问题表现为 provider 配置问题，增加排障成本。 | **开放，2 条评论**；带有 `bug`、`durable` 标签。 |
| [#12749 Windows 强制关闭后 MCP 子进程残留](https://github.com/earendil-works/pi/issues/12749) | 主进程被强制关闭后，stdio MCP 服务及孙进程可能继续运行，涉及资源回收和长时间运行环境的稳定性。 | **已关闭，2 条评论**；摘要未说明关闭原因，不能确认已修复。 |
| [#12760 恢复会话后 npm 扩展工具消失](https://github.com/earendil-works/pi/issues/12760) | `agent_browser` 在恢复会话后无法调用或被搜索发现，而新进程注册正常，暴露工具注册与会话恢复的一致性问题。 | **已关闭，1 条评论**；报告者称 `/reload` 可恢复工具。 |
| [#12738 将上下文压缩切分改为线性扫描](https://github.com/earendil-works/pi/issues/12738) | 报告中的合成测试显示，历史条目从 4,000 翻倍到 8,000 时，选择耗时由 185 ms 升至 743 ms，提示长会话性能瓶颈。 | **已关闭，1 条评论**；提出单次前向扫描方案，未提供落地信息。 |
| [#12737 降低流式工具调用的 flush 成本](https://github.com/earendil-works/pi/issues/12737) | 大型嵌套参数追加 64 字节时，合成测试中一次 flush 约耗时 40 ms；建议避免复制未变化状态，改善流式响应效率。 | **已关闭，1 条评论**；测试结果来自报告者，非通用性能结论。 |
| [#12769 Google AI Studio 迁移至 Interactions API](https://github.com/earendil-works/pi/issues/12769) | 请求内置 provider 采用新 API，同时保留旧配置兼容性，主要诉求是改善报告中提到的隐式缓存不稳定问题。 | **已关闭，1 条评论**；本批数据未见对应实现 PR。 |

## 3. 重要 PR 进展

> 以下“已关闭”仅表示 PR 状态；数据未提供 `merged`、合并提交或发布记录。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#12780 升级 cross-spawn 至 7.1.2](https://github.com/earendil-works/pi/pull/12780) | 已关闭 | 针对摘要所述 **GHSA-ghv9-86vm-4v8m** Windows 批处理命令注入风险，拟更新 coding-agent 与 MCP 的精确依赖版本。Windows 使用者应优先核查实际安装依赖及修复落地情况。 |
| [#12759 保留现有 `@` 前缀目录路径](https://github.com/earendil-works/pi/pull/12759) | **开放** | 修复路径解析无条件剥离前导 `@` 的行为，兼顾模型生成的 `@file` 引用与真实 `@types/` 目录。对应 Issue #12758。 |
| [#12763 导出会话统计完整用量](https://github.com/earendil-works/pi/pull/12763) | **开放** | 补计缓存预热、工具结果、压缩与分支摘要等 usage，使导出页头部与会话统计口径一致。对应 Issue #12762。 |
| [#12757 统一 `/mcp` 的 provider 登录提示](https://github.com/earendil-works/pi/pull/12757) | **开放** | 对 `auth.provider` 服务调整交互界面的登录入口及提示，避免继续引导用户走 MCP OAuth。对应 Issue #12756。 |
| [#12750 丢弃缺失起始部分的终端颜色响应](https://github.com/earendil-works/pi/pull/12750) | **开放** | 处理启动时 OSC 颜色查询响应迟到或不完整的问题；方案强调不暂存、不延迟正常输入，并关联多条历史终端问题。 |
| [#12782 向 Groq 发送非 strict 工具定义](https://github.com/earendil-works/pi/pull/12782) | 已关闭 | 调整内置 Groq 模型的 strict-mode 能力声明，避免向其发送不兼容的严格工具 schema，涉及 `bash`、`read`、`edit`、`write` 等核心工具。 |
| [#12783 修复 `auth print --model` 的凭据解析](https://github.com/earendil-works/pi/pull/12783) | 已关闭 | 当未指定 provider 时，将环境变量和 `models.json` 中的 key 纳入模型所属 provider 的查找范围，不再只考虑 `auth.json`。 |
| [#12781 避免技能元数据保留完整 SKILL.md](https://github.com/earendil-works/pi/pull/12781) | 已关闭 | 复制技能名称和描述，避免 V8 子字符串引用使完整文档继续驻留内存，面向大量技能加载场景降低内存占用。 |
| [#12744 关闭回环服务器遗留浏览器连接](https://github.com/earendil-works/pi/pull/12744) | 已关闭 | 处理浏览器预连接或空闲 keep-alive socket 在 loopback HTTP 服务关闭后仍未释放的问题，覆盖 AI、MCP 等相关模块。 |
| [#12736 使用 llama.cpp 未加载模型的 context_length](https://github.com/earendil-works/pi/pull/12736) | 已关闭 | 修正未加载模型缺少运行时元数据时回退为 128,000 token 窗口的行为，改善本地模型上下文容量识别。 |

## 4. 功能需求趋势

### ① Provider 接入需要更一致、可注入的运行时接口
需求不只在“支持更多模型”，也在统一请求层能力：跨 API 的请求变换钩子、Bedrock 自定义网络请求，以及 llama.cpp 客户端导出和地址配置。这反映出嵌入式使用、代理网络和自托管部署的需求。  
相关：[请求变换钩子 #12748](https://github.com/earendil-works/pi/issues/12748) · [Bedrock fetch #12746](https://github.com/earendil-works/pi/issues/12746) · [llama.cpp 客户端 #12747](https://github.com/earendil-works/pi/issues/12747)

### ② 认证体验从“可用”走向“可诊断、可配置”
错误信息准确性、CLI/TUI 指引一致性、外部凭据命令超时均有反馈。开发者希望区分“未配置 provider”“缺少凭据”和“凭据解析超时”，而非依赖猜测排障。  
相关：[Durable 认证错误 #12779](https://github.com/earendil-works/pi/issues/12779) · [MCP 登录提示 #12756](https://github.com/earendil-works/pi/issues/12756) · [凭据命令超时 #12755](https://github.com/earendil-works/pi/issues/12755)

### ③ 扩展、会话和配置的生命周期管理成为重点
共享运行时中的注册所有权、恢复会话后的工具可见性，以及配置文件半写入时的 provider 丢失，说明社区需要更稳定的动态配置与扩展管理机制。  
相关：[虚拟模型生命周期 #12770](https://github.com/earendil-works/pi/issues/12770) · [工具恢复 #12760](https://github.com/earendil-works/pi/issues/12760) · [内存模型配置 #12745](https://github.com/earendil-works/pi/issues/12745)

### ④ 性能优化同时关注延迟与 token 效率
上下文压缩、流式参数更新及 grep 输出去重分别针对计算成本、交互延迟和上下文消耗。grep 提案中的样本输出从 2,534 降至 1,251 tokens，但属于特定搜索与分词器下的结果。  
相关：[压缩切分 #12738](https://github.com/earendil-works/pi/issues/12738) · [流式 flush #12737](https://github.com/earendil-works/pi/issues/12737) · [grep 分组 #12742](https://github.com/earendil-works/pi/issues/12742)

### ⑤ 多模型会话要求更清晰的内容与状态语义
跨模型切换后的工具调用排序、只有 thinking 的响应如何展示，以及 Google 新 API 迁移，体现出适配器不能只处理协议连接，还需保持会话语义一致。  
相关：[DeepSeek 工具调用排序 #12776](https://github.com/earendil-works/pi/issues/12776) · [thinking-only 展示 #12765](https://github.com/earendil-works/pi/issues/12765) · [Google API 迁移 #12769](https://github.com/earendil-works/pi/issues/12769)

## 5. 开发者关注点

- **避免静默失败。** 无效 `keybindings.json` 被忽略、thinking-only 回合结束却无提示，都让用户难以区分配置错误、模型行为和程序故障。键位问题有两条相近报告，不宜视为两个独立趋势。  
  参考：[键位配置 #12739](https://github.com/earendil-works/pi/issues/12739) · [相近报告 #12735](https://github.com/earendil-works/pi/issues/12735) · [空答复体验 #12765](https://github.com/earendil-works/pi/issues/12765)

- **核心工具必须优先保证正确性。** 路径自动纠正常导致真实目录不可访问甚至写错位置；会话恢复后工具消失则会直接打断自动化流程。  
  参考：[路径解析 #12758](https://github.com/earendil-works/pi/issues/12758) · [工具注册 #12760](https://github.com/earendil-works/pi/issues/12760)

- **生产部署需要可靠的资源回收与安全边界。** Windows MCP 孤儿进程和批处理依赖风险值得专项检查；同时，技能文档中的 `allowed-tools` 不应被误认为有效的工具权限限制。  
  参考：[进程回收 #12749](https://github.com/earendil-works/pi/issues/12749) · [依赖安全 PR #12780](https://github.com/earendil-works/pi/pull/12780) · [allowed-tools 文档澄清 PR #12784](https://github.com/earendil-works/pi/pull/12784)

- **成本与性能需要可复核的数据。** 导出账单应与运行时统计一致；性能提案已有明确测量，但仍需真实工作负载验证。当前最值得跟进的是开放中的统计、路径和 MCP 登录修复，而非仅依据关闭状态安排升级。  
  参考：[用量统计 PR #12763](https://github.com/earendil-works/pi/pull/12763) · [路径修复 PR #12759](https://github.com/earendil-works/pi/pull/12759) · [MCP 登录 PR #12757](https://github.com/earendil-works/pi/pull/12757)

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-03｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 统计口径：依据所提供的过去 24 小时数据，包含 4 条 Release、36 条更新 Issue、50 条更新 PR；分析基于展示的 30 条 Issue 和 20 条 PR。部分发布说明被截断，PR 评论数缺失；下文不将“已关闭”等同于“已合并”。

## 一、今日速览

Qwen Code 发布 **v0.29.2**，TypeScript SDK 同步更新至 **v0.1.43** 并捆绑该 CLI；已明确的新能力是查询会话内用户可调用的 Skills。开发重点集中在 **Managed Agent 多副本与滚动升级可靠性、会话级 JavaScript REPL，以及 CI 提速**；用户侧则需要重点关注遥测退出设置、独立安装版更新失败，以及 Web Shell 长会话和文件访问问题。

## 二、版本发布

| 版本 | 更新摘要 |
|---|---|
| [v0.29.2](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2) | 新增只读 API `GET /v1/agents/sessions/{sessionId}/skills`，返回有序的、用户可调用 Session Skills 名称与描述，相关实现见 [#18674](https://github.com/QwenLM/qwen-code/pull/18674)。发布说明另提及 Models 设置的逐模型能力，但原文截断，无法确认完整内容。 |
| [sdk-typescript-v0.1.43](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.43) | 捆绑 npm 最新稳定 CLI **0.29.2**；所给说明未列出 SDK 自身的具体接口变更。 |
| [v0.29.2-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2-preview.0) | 可见变更包括：旧版 transcript 渲染器依赖拉取改走代理、npm 镜像与校验缓存，见 [#18678](https://github.com/QwenLM/qwen-code/pull/18678)。其余说明截断。 |
| [v0.29.1-nightly.20261201.f074366e](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.f074366e) | 出现在本次发布窗口数据中；可见摘要同样涉及上述 CI 依赖拉取修复，无法据此还原完整变更集。 |

**升级提醒：**正式版发布不意味着所有分发渠道均可正常更新，独立安装版 OSS 镜像问题仍处于开放状态，见 [#18985](https://github.com/QwenLM/qwen-code/issues/18985)。

## 三、社区热点 Issues：10 项重点关注

以下条目均为 **OPEN**。展示的 Issue 点赞数均为 0，评论量也较低，因此排序主要依据影响范围与严重性，而非热度投票。

| Issue | 核心问题与重要性 | 社区反馈 |
|---|---|---|
| **[#18985：独立安装版更新镜像缺失](https://github.com/QwenLM/qwen-code/issues/18985)** | **P1**。报告称 OSS 镜像缺少 v0.28.4 之后的发布资产并返回 `403 AccessDenied`；无法访问 GitHub 回退源的用户可能无法自动升级。 | 2 条评论，标记 `ready-for-human`，需要优先核查分发链路。 |
| **[#18965：Harness 未遵守遥测退出设置](https://github.com/QwenLM/qwen-code/issues/18965)** | **P1**。报告称主 CLI 遵守 `QWEN_USAGE_STATISTICS_ENABLED=false`，但默认 Harness 启动遥测未一致遵守，涉及隐私承诺与配置一致性。 | 2 条评论；目前是问题报告，尚不能视为已修复。 |
| **[#18966：Mobile MCP 错误解析遥测开关](https://github.com/QwenLM/qwen-code/issues/18966)** | **P2**。环境变量值为 `0` 或 `false` 时仍因字符串非空而启用 PostHog，说明布尔配置解析可能违背用户预期。 | 2 条评论，与 Harness 问题共同暴露跨组件遥测语义不一致。 |
| **[#18945：Managed Agent 多副本状态缺口](https://github.com/QwenLM/qwen-code/issues/18945)** | 多个副本虽共享 MySQL，但部分状态仍驻留进程内，导致外部 Runtime 场景下行为退化；直接关系横向扩容可靠性。 | 3 条评论，已有多项相关修复 PR，但跟踪项仍开放。 |
| **[#18982：混合 Harness 版本导致 Pull 领取停滞](https://github.com/QwenLM/qwen-code/issues/18982)** | 升级后 Harness 已 Ready、轮询返回 HTTP 200，却不再领取新会话，体现出“服务健康”与“业务可用”脱节的运维风险。 | 1 条评论；已有对应开放 PR [#19001](https://github.com/QwenLM/qwen-code/pull/19001)。 |
| **[#18921：worktree 文件链接无法解析](https://github.com/QwenLM/qwen-code/issues/18921)** | **P2**。Web Shell 能列出 worktree，但点击其中的相对文件路径出现 `GET /stat: ENOENT`，影响代理产物查看与审阅。 | 4 条评论，是展示数据中讨论较多的用户体验问题。 |
| **[#18911：Runtime 回收后保留失效产物标签页](https://github.com/QwenLM/qwen-code/issues/18911)** | **P2**。报告基于 v0.28.4：会话空闲卸载后，Artifacts 面板未与 daemon 状态同步，点击残留标签页直接报错。 | 4 条评论，反映长会话生命周期与前端状态协调不足。 |
| **[#18913：超过 256 MiB 的会话无法预览](https://github.com/QwenLM/qwen-code/issues/18913)** | transcript 超限后分页读取返回 `413 transcript_too_large`，“Retry preview”持续失败，影响重度用户恢复会话上下文。 | 3 条评论；重点不仅是容量限制，也包括不可恢复的重试体验。 |
| **[#18999：代理调用不存在的 `edit_file`](https://github.com/QwenLM/qwen-code/issues/18999)** | **P2**。实际工具名为 `edit`；报告者统计错误名称占工具调用约 **0.2%**，且全部失败，值得排查提示、文档与命名一致性。 | 2 条评论；该比例来自单份报告，不能外推为全局故障率。 |
| **[#18998：端到端 CI 提速跟踪](https://github.com/QwenLM/qwen-code/issues/18998)** | **P2 功能请求**。目标将必需 PR CI 从 **45–50 分钟降至 12–15 分钟**，覆盖测试结构、缓存与合并门禁。 | 2 条评论；已有测试拆分、lint 优化提案，目标尚未被证明达成。 |

## 四、重要 PR 进展：10 项精选

| PR / 状态 | 功能或修复内容 | 技术意义 |
|---|---|---|
| **[#19004：远程会话访问设计](https://github.com/QwenLM/qwen-code/pull/19004)** · OPEN | 提出委派任务的统一远程会话访问契约，包含中英文设计文档。 | 为远程协作和多代理委派建立接口约定；**仅为设计稿，不改变运行时行为**。 |
| **[#19001：混合 Harness 版本兼容](https://github.com/QwenLM/qwen-code/pull/19001)** · OPEN | 让不同版本 Harness 在纯 Pull 部署中并行领取和持有会话，无须重启 Managed Agent。 | 对应滚动升级后停止领取工作的故障，降低升级中断风险。 |
| **[#19002：显式允许内网 HTTP 来源](https://github.com/QwenLM/qwen-code/pull/19002)** · OPEN | 允许主动启用非 loopback 内网 HTTP 控制面轮询，并接受同一经校验来源的 HTTP Session Store 描述符。 | 适配特定内网部署；默认仍要求非 loopback 轮询使用 HTTPS，并非全面放宽传输安全。 |
| **[#18997：会话级 JavaScript REPL](https://github.com/QwenLM/qwen-code/pull/18997)** · OPEN | 新增 `repl` Tool Mode，在同一存活会话内跨调用共享 QuickJS Runtime；区别于每次使用新沙箱的 `code_mode`。 | 为需要复用变量和中间计算状态的多步工具工作流提供基础。 |
| **[#18981：跨 Broker 副本接管外部 Runtime](https://github.com/QwenLM/qwen-code/pull/18981)** · CLOSED | 将常规冷接管从 external-files 扩展至所有获准的外部 Runtime placement，并覆盖相关后续端点。 | 针对多副本部署中的 Runtime 绑定可达性问题；数据未提供合并状态。 |
| **[#18994：未初始化绑定的生命周期处理](https://github.com/QwenLM/qwen-code/pull/18994)** · CLOSED | 对已预热但 Harness 从未启动、且零 Runtime 活动的专用绑定，允许生命周期 v2 的关闭与删除以 `neverInitialized` 结算。 | 补齐预热但未真正使用的资源清理路径；数据未提供合并状态。 |
| **[#18991：Oxlint / ESLint 双轨优化](https://github.com/QwenLM/qwen-code/pull/18991)** · OPEN | 通用规则交由 Oxlint，保留 ESLint 的架构、文件命名与包边界约束，并引入并发和 CI 缓存。 | 在保留项目专属约束的同时，缩短静态检查耗时。 |
| **[#18992：测试去重与慢套件拆分](https://github.com/QwenLM/qwen-code/pull/18992)** · OPEN | 删除确认重复的覆盖，将 ACP Session、Web Shell App、autofix 热点分别拆成 18、13、7 个文件。 | 改善测试并行调度，是 CI 提速目标的重要配套。 |
| **[#18975：Hook 失败阻断策略](https://github.com/QwenLM/qwen-code/pull/18975)** · OPEN | 为命令和 HTTP Hook 增加 `onFailure: "block"`；默认仍为 `"continue"`，例如 `PreToolUse` 失败可拒绝工具调用。 | 将 Hook 从通知机制进一步扩展为可执行的策略门禁。 |
| **[#18977：取消工具后再接受下一轮 ACP 提示](https://github.com/QwenLM/qwen-code/pull/18977)** · OPEN | 在事件总线内核中，等待已取消轮次启动的工具停止后再完成响应，使下一轮不会与旧工具重叠。 | 改善取消语义，降低跨轮次并发执行的意外影响。 |

## 五、功能需求趋势

1. **多副本、滚动升级与资源生命周期成为基础设施主线**  
   诉求已从单实例可用转向跨副本一致性、混合版本兼容和外部 Runtime 预热、接管与释放。代表：[多副本跟踪 #18945](https://github.com/QwenLM/qwen-code/issues/18945)、[外部工作区预热 #18927](https://github.com/QwenLM/qwen-code/issues/18927)。

2. **长会话管理需要更完整的状态感知与恢复能力**  
   大 transcript、Runtime 回收后的失效产物、归档时误导性的 busy 错误，指向同一需求：前端展示、持久化数据与实际执行状态应保持一致。代表：[预览容量 #18913](https://github.com/QwenLM/qwen-code/issues/18913)、[归档状态 #18918](https://github.com/QwenLM/qwen-code/issues/18918)。

3. **多代理任务的可观测性正在补齐**  
   用户希望默认 `first-turn` 子会话启动也能出现在 composer 的会话标记中，避免后台委派工作不可见。代表：[需求 #18943](https://github.com/QwenLM/qwen-code/issues/18943)、[实现提案 #18974](https://github.com/QwenLM/qwen-code/pull/18974)。

4. **开发效率优化同时覆盖 CI 与运行时资源**  
   CI 需求已有明确时间目标，测试拆分和 lint 优化正在推进；运行时侧也出现降低 Managed Session 常驻堆内存的提案。代表：[CI 跟踪 #18998](https://github.com/QwenLM/qwen-code/issues/18998)、[内存优化 #18979](https://github.com/QwenLM/qwen-code/pull/18979)。

5. **扩展能力更强调工作区隔离与并发可用性**  
   关注点包括 pinned turn 期间跨工作区激活扩展，以及共享 Store 下的策略修订隔离和写冲突恢复。代表：[扩展激活 #18935](https://github.com/QwenLM/qwen-code/issues/18935)、[后续隔离需求 #18937](https://github.com/QwenLM/qwen-code/issues/18937)。

## 六、开发者关注点

- **升级链路必须端到端可用。** 除镜像资产缺失外，还出现 Windows 延迟替换等待循环，以及启动后立即 `/update` 的锁竞争误报。建议分别验证自动、手动及延迟更新路径。见 [#18984](https://github.com/QwenLM/qwen-code/issues/18984)、[#18925](https://github.com/QwenLM/qwen-code/issues/18925)。
- **隐私开关应在各组件保持同一语义。** CLI、Harness、Mobile MCP 对退出遥测和布尔字符串的解析不能各自为政。见 [#18965](https://github.com/QwenLM/qwen-code/issues/18965)、[#18966](https://github.com/QwenLM/qwen-code/issues/18966)。
- **错误应说明状态与恢复路径。** 裸露的 `ENOENT`、必然失败的 Retry，以及误导性的 busy 提示，都会增加排障成本。见 [#18911](https://github.com/QwenLM/qwen-code/issues/18911)、[#18913](https://github.com/QwenLM/qwen-code/issues/18913)、[#18918](https://github.com/QwenLM/qwen-code/issues/18918)。
- **工具契约和文档需要精确对齐。** 不存在的工具名会直接消耗调用预算；`web_fetch` 是否需要第二次模型调用的说明，也关系成本与行为预期。见 [#18999](https://github.com/QwenLM/qwen-code/issues/18999)、[#18961](https://github.com/QwenLM/qwen-code/issues/18961)。
- **CI 提速不能以掩盖失败为代价。** 当前仍有主分支与 E2E 失败报告，其中部分明确标为暂定、可能已被后续提交覆盖，应结合最新运行判断，而非直接认定为持续回归。见 [#18995](https://github.com/QwenLM/qwen-code/issues/18995)、[#18993](https://github.com/QwenLM/qwen-code/issues/18993)。

**综合判断：**今日动态呈现出从“增加能力”向“规模化运行与工程治理”并行推进的趋势。近期最值得追踪的是遥测与升级两类用户信任问题，以及多副本修复和 CI 优化能否形成可验证的落地结果。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-03**

> **数据说明**：本日报仅依据所提供的数据。来源标注为 `Hmbown/DeepSeek-TUI`，但条目链接均指向 `codewhale-hq/Codewhale`，下文保留条目指向，仓库归属需进一步核实。列表中部分更新时间为 12 月 1 日，无法确认均在过去 24 小时内；本期按给定样本汇总。仅有 4 条 Issue、9 条 PR，因此全部纳入，不补足至 10 条。

## 1. 今日速览

本期重点集中在**长会话与子代理状态持久化、Linux 沙箱安全，以及 Plan 模式下的工具可见性**：两项容量限制问题可能导致历史会话无法打开或子代理结果未保存，相关安全与模式修复 PR 仍处于开放状态。功能侧，社区提出指定 Skill 稳定加载的需求，并有 PR 补齐按模型展示的缓存与推理指标；所给数据中无新版本发布。

## 2. 社区热点 Issues

以下排序依据潜在影响，而非讨论热度；目前 4 条 Issue 均为 **OPEN**、点赞均为 0。

### ① 长会话超过 8 MiB 后无法重新打开
**[Issue #7653](https://github.com/codewhale-hq/Codewhale/issues/7653)** · 作者：7jrxt42BxFZo4iAnN4CX · 评论：0

- **问题**：用户报告，重启后保存的会话无法打开。报错显示会话为 20.7 MiB，超过 8.0 MiB 的完整历史传输上限；标题指出，线性会话主干超限时缺少可用的恢复指引。
- **为什么重要**：直接影响长时间编码任务的连续性，也暴露出容量限制与会话恢复机制之间的缺口。
- **社区反应**：暂无评论；给定数据未显示维护者确认或修复方案。

### ② 子代理状态文件触及 16 MiB 上限，已完成结果未能持久化
**[Issue #7641](https://github.com/codewhale-hq/Codewhale/issues/7641)** · 作者：7jrxt42BxFZo4iAnN4CX · 评论：0

- **问题**：报告称 `subagents.v3.json` 达到 16 MiB 限制后，已完成子代理的检查点写入失败，结果未被提交；父代理仅报告可重试警告。
- **为什么重要**：涉及多代理执行结果的可靠性。任务已完成但结果未保存，与普通执行失败不同，需要更明确的错误反馈和恢复路径。
- **社区反应**：暂无评论；尚无已修复证据。

### ③ 按需加载后，缺少让指定 Skill 稳定可用的机制
**[Issue #7648](https://github.com/codewhale-hq/Codewhale/issues/7648)** · 作者：SparkofSpike · 评论：2

- **需求**：用户希望在 Skills 转为按需加载后，仍能让某个指定 Skill 可靠地出现在工作流程中。
- **为什么重要**：按需加载有助于控制上下文开销，但关键技能的可发现性和可用性也需要保障；该需求指向更明确的固定加载或优先加载配置。
- **社区反应**：是本期唯一有评论的 Issue，但未提供评论内容，无法判断是否已达成方案共识。

### ④ 夜间安全巡检持续受权限配置阻塞
**[Issue #7651](https://github.com/codewhale-hq/Codewhale/issues/7651)** · 作者：devin-ai-integration[bot] · 评论：0

- **问题**：未配置 `GITHUB_CODEWHALE_SECURITY_PAT`，默认集成令牌访问两个安全告警端点均返回 HTTP 403。
- **为什么重要**：阻碍自动化安全巡检读取告警清单，形成监控可见性缺口；**不能据此判断存在或不存在漏洞**。
- **社区反应**：暂无评论。机器人指出该阻塞与此前 #7626、#7581 相同，说明问题重复出现。

## 3. 重要 PR 进展

本期共 **9 条 PR：7 条 OPEN、2 条 CLOSED**。`CLOSED` 不等于已合并；提供的数据未包含合并状态。所有 PR 的评论数均缺失，无法评估讨论热度。

| PR | 状态 | 功能或修复内容及意义 |
|---|---|---|
| **[③ Linux 沙箱探测失败时拒绝写入命令 #7649](https://github.com/codewhale-hq/Codewhale/pull/7649)** | OPEN | 当 bubblewrap 启动探测失败时，拒绝 `workspace-write` 命令，避免进入无沙箱执行路径。核心价值是让安全策略在隔离不可用时“失败即拒绝”。 |
| **[① Plan 模式隐藏 Shell 工具 #7652](https://github.com/codewhale-hq/Codewhale/pull/7652)** | OPEN | 修复模型在 Plan 模式仍能看到并选择 `bash`、但执行时被拒绝的不一致。将模式约束应用到请求和工具发现，同时保留工具目录与激活状态，便于切回 Work 模式。 |
| **[② 按模型补充缓存与推理指标 #7650](https://github.com/codewhale-hq/Codewhale/pull/7650)** | OPEN | 为文本版 metrics 报告增加每个模型的缓存读取量、缓存命中率和推理用量，使文本输出更接近已有 JSON 指标，方便排查成本与缓存效果。 |
| **[fenix 更新 #7647](https://github.com/codewhale-hq/Codewhale/pull/7647)** | OPEN | 将 Nix 的 fenix 输入从 `cf57f89` 更新至 `609e134`，涉及 Rust 工具链及相关工具更新。 |
| **[nixpkgs 更新 #7646](https://github.com/codewhale-hq/Codewhale/pull/7646)** | OPEN | 将 nixpkgs 从 `31ecbac` 更新至 `78cc855`，属于构建环境与依赖维护；摘要未显示具体产品行为变化。 |
| **[Web 开发依赖 wrangler 更新 #7645](https://github.com/codewhale-hq/Codewhale/pull/7645)** | OPEN | `/web` 中 wrangler 从 4.161.0 升至 4.169.0，更新 Cloudflare 开发与部署工具链。 |
| **[Web 开发依赖 gt 更新 #7644](https://github.com/codewhale-hq/Codewhale/pull/7644)** | OPEN | `/web` 中 gt 从 2.22.4 升至 2.28.5，属于翻译工具链维护，不能据此推断新增语言支持。 |
| **[Web 分组依赖更新 #7643](https://github.com/codewhale-hq/Codewhale/pull/7643)** | CLOSED | 更新 `/web` 中的 cross-spawn 与 glob，其中 cross-spawn 从 7.0.6 升至 7.1.2；是否合并未知。 |
| **[扩展宿主 cross-spawn 更新 #7642](https://github.com/codewhale-hq/Codewhale/pull/7642)** | CLOSED | 更新 `/crates/engine/extension-host` 中的 cross-spawn，从 7.0.6 升至 7.1.2；是否合并未知。 |

## 4. 功能需求趋势

基于仅有的 4 条 Issue，本期更明显的是**可靠性与可控性需求**，不足以推断社区整体偏好。

- **长任务状态管理是最集中的问题方向**：2 条 Issue 分别涉及会话历史与子代理状态的容量上限，反映出对大体量状态处理、持久化和恢复能力的需求。  
  相关：[会话恢复 #7653](https://github.com/codewhale-hq/Codewhale/issues/7653)、[子代理持久化 #7641](https://github.com/codewhale-hq/Codewhale/issues/7641)。

- **Skill 加载需要兼顾节省上下文与确定性**：用户并非只关心按需加载，也希望关键 Skill 可以被明确指定、稳定使用。  
  相关：[Skills 可用性 #7648](https://github.com/codewhale-hq/Codewhale/issues/7648)。

- **安全自动化的运行保障仍需完善**：重复出现的令牌权限阻塞表明，巡检机制还依赖凭证配置与权限治理。  
  相关：[安全巡检 #7651](https://github.com/codewhale-hq/Codewhale/issues/7651)。

本期 Issue 样本未体现 IDE 集成或新模型支持的明确需求。

## 5. 开发者关注点

1. **容量上限之外，需要可执行的恢复指引。**  
   对长会话而言，仅报出大小限制不足以帮助用户恢复工作；应优先关注错误信息是否说明安全的后续操作。  
   关联：[Issue #7653](https://github.com/codewhale-hq/Codewhale/issues/7653)。

2. **“执行完成”与“结果已保存”应明确区分。**  
   子代理持久化失败若只表现为可重试警告，可能让父代理或用户误判任务状态。  
   关联：[Issue #7641](https://github.com/codewhale-hq/Codewhale/issues/7641)。

3. **工具可见性应与实际权限一致。**  
   Plan 模式暴露不可执行的 Shell 工具，会造成无效调用；沙箱不可用时也应明确拒绝，而非静默降级。  
   关联：[PR #7652](https://github.com/codewhale-hq/Codewhale/pull/7652)、[PR #7649](https://github.com/codewhale-hq/Codewhale/pull/7649)。

4. **成本分析需要更细的模型级指标。**  
   缓存读取、命中率与推理用量有助于解释费用构成，但对应文本报告增强目前仍待合入。  
   关联：[PR #7650](https://github.com/codewhale-hq/Codewhale/pull/7650)。

**后续优先观察**：沙箱修复是否合入、两项状态容量问题是否获得维护者确认，以及 Skills 稳定加载需求是否形成明确方案。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*