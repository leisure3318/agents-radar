# AI CLI 工具社区动态日报 2026-12-29

> 生成时间: 2026-12-29 04:06 UTC | 覆盖工具: 9 个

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
**2026-12-29｜基于所提供的社区动态快照**

> **口径说明：**Issues、PR 数量指统计窗口内的**更新条目数**，不等于当日新增数；部分仓库仅提供明细子集。社区报告不代表官方确认，PR 关闭不等于合并或发布。以下定位与趋势为样本分析，不构成产品能力排名。

## 1. 生态全景

AI CLI 工具的竞争正从“能否生成代码”扩展到**长期任务是否可靠、权限是否可控、执行结果是否可验证**。CLI 也不再是孤立终端工具，而是逐步成为桌面端、编辑器、SDK 和无头自动化共享的 Agent 执行入口，跨端配置与会话状态一致性因此成为共同难题。多 Agent、后台任务和长上下文能力持续扩展，但取消、恢复、结果回注和授权撤销等生命周期环节仍需补齐。本期样本显示，工程可靠性与治理能力比单纯增加功能更受关注；不过多数 Issue 互动量较低，尚不能据此推断整体用户满意度或故障普遍性。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues 数 | 更新 PR 数 | Release 情况 | 今日主要焦点 |
|---|---:|---:|---|---|
| **Claude Code** | 50（展示30） | 0 | 无 | 企业网关、Hooks、无人值守任务、多会话 |
| **OpenAI Codex** | 50（展示30） | 2 | 2 个 alpha：0.181.0-alpha.33 / .34 | 额度透明度、长上下文、会话恢复 |
| **Gemini CLI** | 7 | 18 | 无；Nightly 发布失败标记 P0 | 文件上传边界、审批策略、MCP 配置 |
| **GitHub Copilot CLI** | 5 | 0 | 2 个：v1.0.130-14 / -15 | ACP/SDK 一致性、连接恢复、Skills 回归 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所给窗口无活动 |
| **OpenCode** | 50（展示30） | 50（展示20） | 无 | 权限、worktree、后台任务、桌面与插件 |
| **Pi** | 36（展示30） | 9 | 无 | 多模型兼容、Roam、扩展容错与组合 |
| **Qwen Code** | 37（展示30） | 50（展示20） | 6 个发布条目，覆盖 CLI、SDK、Desktop、Nightly、Bun AOT | 托管会话、启动性能、多 Agent、架构重构 |
| **DeepSeek TUI*** | 2 | 9 | 无 | Provider 契约、Hook 会话标识、日志性能 |

\* DeepSeek TUI 的条目实际指向 `codewhale-hq/Codewhale`；Pi 的条目指向 `earendil-works/pi`。应核验仓库映射后再用于长期统计。Qwen 的发布说明存在截断，6 个发布条目不能等同于6次核心功能升级。

**数据解读：**OpenCode、Qwen Code 的可见代码协作活动最突出；Claude Code、Codex 的反馈更新量较大。但不同仓库的代码开放范围、机器人活动和分诊方式不同，不能直接用 PR 数衡量完整研发投入。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **后台任务可靠性与可观测性** | Claude Code、OpenCode、Qwen Code、Gemini CLI、Pi | Hook 超时无记录、取消后脚本仍运行、后台结果未交付、任务更新丢失、请求收尾挂起。共同要求是让“成功、失败、取消”对应真实执行状态。 |
| **会话生命周期与追踪** | Claude Code、Codex、DeepSeek TUI 对应条目、OpenCode、Pi | 新旧会话 ID 关联、工具调用前后标识统一、恢复后清理配置、重连后消息与草稿一致。会话 ID 正成为外部自动化与审计的关键接口。 |
| **权限与企业治理** | Claude Code、Gemini CLI、OpenCode、Qwen Code | 网关配置是否覆盖实际出站、无头模式是否意外放宽审批、授权撤销是否完整、系统配置能否约束个人设置。治理开始覆盖整个执行链，而非只控制模型请求。 |
| **跨入口能力一致性** | Copilot CLI、Claude Code、Codex、OpenCode | ACP/SDK 与 CLI 的模型、连接器和配置是否一致；桌面、Web、终端的会话和工具状态是否对齐。“设置已连接”不能代替实际调用验证。 |
| **成本、性能与推理资源控制** | Codex、Qwen Code、Gemini CLI、Copilot CLI、Pi | 额度警告与余额一致性、模型调用前延迟、按轮次或子会话选择推理强度、订阅计费语义。资源控制从“选模型”走向“控制每次任务的开销”。 |
| **Skills、插件与工具配置可靠性** | Copilot CLI、OpenCode、Pi、Gemini CLI、Qwen Code | Skills 升级兼容、元数据校验、扩展加载容错、Schema 适配、MCP 参数无损保存。生态规模扩大后，扩展契约与兼容性成为基础设施问题。 |

其中，Claude Code 与 Codex 同时出现“提供前序会话 ID”的需求，是较明确的跨产品信号；但来源独立性不足以确认，不宜直接视为广泛共识。

## 4. 差异化定位分析

**以下为本期动态体现的侧重点，不代表完整产品能力清单。**

| 工具 | 功能与技术路线侧重 | 更相关的目标用户／场景 |
|---|---|---|
| **Claude Code** | Hooks、子代理、例程与跨端会话；本期突出企业网络边界和自动化可追踪性 | 深度自动化开发者、企业接入团队、多会话使用者 |
| **Codex** | CLI/TUI 与桌面、项目、长会话工作流结合；额度和上下文管理是主要反馈点 | 长周期编码任务用户、脚本集成者、成本敏感团队 |
| **Gemini CLI** | 本期代码提案集中于 Shell 策略、无头审批、文件展开与 MCP 配置 | CI/无头自动化使用者、重视执行权限边界的团队 |
| **Copilot CLI** | 通过 ACP、SDK 与编辑器集成；发布明确改善输出可见性与连续请求恢复 | 编辑器内 Agent 用户、GitHub 生态团队、SDK 集成者 |
| **OpenCode** | 桌面、ACP、插件、worktree 和服务端并进，扩展面较广 | 插件开发者、自托管及远程开发用户、多工作树使用者 |
| **Pi** | 多 Provider 适配、可组合扩展、终端定制与 Roam 协同 | 多模型用户、扩展作者、强调工作流可定制性的开发者 |
| **Qwen Code** | 托管 Agent、serve daemon、多子会话编排，以及 CLI/SDK/Desktop 多渠道交付 | Agent 平台集成者、多 Agent 团队、托管部署使用者 |
| **DeepSeek TUI 对应条目** | Runtime API、Provider、Hooks、角色管理及事件日志 | 构建自定义客户端、角色工作流和运行时集成的开发者 |
| **Kimi Code CLI** | 本期无活动，无法据此判断路线变化 | 需结合更长时间窗口与正式文档评估 |

值得区分的是：**Pi 的 Kimi Schema 适配属于下游 Provider 兼容工作，不应计入 Kimi Code CLI 自身的社区活跃度。**

## 5. 社区热度与成熟度

### 活跃度：代码活动、反馈量与讨论深度并不相同

- **代码协作最密集：OpenCode、Qwen Code。**两者各有50条更新 PR；前者涉及权限、插件和接口调整，后者同时推进稳定性、性能、架构与多渠道发布，呈现快速迭代特征。
- **反馈更新量较大：Claude Code、Codex。**两者均有50条更新 Issue，但仅展示30条明细，不能进一步比较完整问题结构。
- **中等规模、主题集中：Gemini CLI、Pi。**前者18条 PR 集中于安全边界与正确性；后者36条 Issue、9条 PR，重点是模型兼容和扩展生态。
- **样本较小：Copilot CLI、DeepSeek TUI 对应条目。**Copilot 有明确修复发布，但5条 Issue 均无互动；后者2条 Issue 对应多份重叠修复，不能把提交数等同于独立成果。
- **Kimi 单日无活动不代表项目停滞。**需要至少结合数周窗口观察。

### 成熟度：更应观察故障如何处理，而不是故障有多少

本期最高可见评论数多在 **1—5条**，不足以形成有说服力的“社区热度榜”。成熟度更适合通过以下指标判断：

1. **修复是否进入可用版本。**Copilot 本期发布明确说明了恢复与交互修复；Codex 两个 alpha 缺少详细说明，暂无法判断修复覆盖。
2. **故障是否隔离、状态是否收敛。**daemon 崩溃、取消无效、任务长期停留运行态等，是生产部署的重要风险。
3. **升级是否可验证、可回退。**Skills 回归、插件 API 调整、接口别名移除，都要求更完善的兼容性测试。
4. **发布链路是否可靠。**Gemini Nightly P0 和 Qwen Windows 测试覆盖、超时问题值得跟踪，但不应直接推断其稳定版整体不可用。

因此，本期可以识别**快速迭代程度**，但不足以给出可信的综合成熟度排名。

## 6. 值得关注的趋势信号

### ① “执行完成”正在让位于“结果可验证”

多个工具出现成功提示与实际状态不一致：MCP 值被截断、配置未保存、任务更新丢失、后台结果缺失。

**开发者参考：**验收自动化时，应同时检查退出状态、目标产物、持久化结果和后续上下文，而非只接受 Agent 的完成声明。

### ② 会话与任务状态管理成为核心竞争力

新旧会话关联、恢复、取消、消息确认与后台任务所有权，正在决定复杂工作流能否持续运行。

**开发者参考：**集成时优先评估会话／任务标识、事件记录、超时与恢复机制，并验证断线、重启、取消场景。

### ③ 权限治理从“批准命令”扩展到全生命周期

本期问题覆盖文件上传、Shell 解析、无头模式、外部目录、符号链接及权限撤销。

**开发者参考：**企业评测应覆盖“申请—批准—执行—恢复—撤销”完整过程；配置了网关或拒绝规则，不等于边界已得到验证。

### ④ 性能优化开始深入模型调用之前与之外

Qwen 报告首个模型请求前存在25—40次串行提交；Codex 报告历史音频请求体达176.8 MB；日志尾读和扩展预热也出现优化提案。

**开发者参考：**将延迟拆分为启动、配置与工具发现、上下文组装、网络传输、模型推理和结果交付，避免把所有慢响应归因于模型。

### ⑤ 开放生态的下一阶段是契约治理

MCP、ACP、Skills、Provider Schema 和插件 API 扩大了接入面，也带来跨端差异、版本回归和状态残留。

**开发者参考：**选型除比较扩展数量外，还应检查版本策略、能力发现、兼容性测试，以及配置变更后能否正确清理旧状态。

---

**综合判断：**本期最值得技术决策者关注的，不是哪个工具新增功能最多，而是哪个工具能在目标环境中做到**权限受控、任务可恢复、成本可解释、结果可验证**。短期选型宜围绕真实项目建立回归测试集，分别验证交互 CLI、SDK/ACP、无头模式和后台任务，避免以单次演示或单日仓库活跃度替代生产适用性判断。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-29｜基于所提供的 PR 与 Issue 快照**

> **口径说明：**PR 评论数均为 `undefined`、👍 均为 0，无法验证其真实热度排名；以下结合关联 Issue 的讨论量、问题影响及近期更新进行观察排序，**不代表实际评论榜**。所展示的 20 个 PR 均为 **OPEN**，没有已合并或 Draft 的明确信息。

## 1. 热门 Skills 排行：优先关注的 7 个方向

| Skill / 相关 PR | 功能与社区关注点 | 当前状态 |
|---|---|---|
| **1. skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298)、[#1681](https://github.com/anthropics/skills/pull/1681) | 用于创建、评估和打包 Skills。核心关注是**触发率是否可信**：并行评估相互干扰、Windows 不兼容、运行失败被误判为“不触发”，可能让优化方向失真。相关 Issue [#556](https://github.com/anthropics/skills/issues/556) 有 **13 条评论**，[#1352](https://github.com/anthropics/skills/issues/1352) 有 **6 条**。 | **OPEN**；另有直接执行打包脚本的修复 |
| **2. mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742)、[#2211](https://github.com/anthropics/skills/pull/2211) | 面向 MCP 服务构建与评估。焦点是 **MCP 2.x API 兼容、自定义 HTTP 请求头，以及不完整评估不能被当成有效分数**。代表基础工具链的兼容性与可观测性需求。 | **OPEN**；#2211 最近更新于 **12-22** |
| **3. webapp-testing** · [#2045](https://github.com/anthropics/skills/pull/2045)、[#1980](https://github.com/anthropics/skills/pull/1980) | 支持 Web 应用测试。两项提交分别处理**测试结束后开发服务器残留**及 `shell=True` 引入的命令注入风险，关注自动化执行的稳定性和安全边界。 | **OPEN**；#2045 最近更新于 **12-27** |
| **4. xlsx** · [#2019](https://github.com/anthropics/skills/pull/2019) | 处理电子表格重算与外链风险识别。此次修复针对工作表级定义名称、别名造成的外链漏检；另有 Windows 重算崩溃反馈 [#1120](https://github.com/anthropics/skills/issues/1120)，**5 条评论**。 | **OPEN**；最近更新于 **12-26** |
| **5. docx** · [#1792](https://github.com/anthropics/skills/pull/1792)、[#1734](https://github.com/anthropics/skills/pull/1734) | 处理 Word 修订与批注。重点从“执行了转换”转向**验证输出真的正确**：LibreOffice 超时不能报告成功，接受修订后要检查残留标记，并识别孤立批注。 | **OPEN**；#1792 最近更新于 **11-01** |
| **6. pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 新增 Python 复古游戏开发 Skill，覆盖开发、调试、试玩，以及像素美术、精灵、地图、音效和输入时序。是样本中较完整的**垂直开发工作流扩展**。 | **OPEN**；3 月创建，最近更新于 **12-13** |
| **7. notion-spec-to-implementation** · [#1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆成可执行任务，包含验收标准与进度跟踪，体现“**规格 → 计划 → 实施**”自动化方向。同一 PR 还包含简历审计 Skill，不能视为单一 Skill 提交。 | **OPEN**；最近更新于 **10-15** |

**整体观察：**按所展示的 PR 标题作粗略分类，约 **15/20 为修复或维护，5/20 为新增能力**。这批样本更明显的主线是“让现有 Skills 可靠运行”，而不是单纯扩充数量。

## 2. 社区需求趋势

### ① 可信分发与企业级共享：讨论最集中的平台诉求
- **来源与权限可辨识：**[#492](https://github.com/anthropics/skills/issues/492) 以 **48 条评论**居所列 Issues 首位，质疑社区 Skills 使用 `anthropic/` 命名空间可能导致官方身份混淆。对应需求是明确来源标识、权限边界和审计机制。
- **组织内复用：**[#228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个 👍**，要求组织级共享库或直接分享链接，减少手动传递、上传 `.skill` 文件的成本。

**判断：**这主要是分发与治理基础设施需求，不能简单归为“新增一个 Skill”即可解决。

### ② 可验证的评估与质量门禁
- [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) 集中反映触发评估、并发隔离、Windows 支持和基准统计问题。
- [#1385](https://github.com/anthropics/skills/issues/1385) 提出“任务前校准 → 对抗性审查 → 交付验证”流程，获得 **8 条评论**。

**期待方向：**可靠的测试评估、输出审查和交付验收型 Skills，而不只是生成内容。

### ③ 长任务记忆与上下文效率
- [#1329](https://github.com/anthropics/skills/issues/1329) 提议 **compact-memory**，通过紧凑表示降低长期代理状态的上下文开销，获得 **10 条评论**。
- [#1487](https://github.com/anthropics/skills/issues/1487) 报告 `claude-api` 一次注入约 **156k tokens**；[#189](https://github.com/anthropics/skills/issues/189) 反馈重复安装导致上下文重复。

**期待方向：**紧凑记忆、按需加载和技能去重。后两项也需要加载机制改进，不能只靠增加 Skill 解决。

### ④ 文档生产向“质量保障”升级
- [#1120](https://github.com/anthropics/skills/issues/1120) 反映表格工具跨平台稳定性问题。
- 对应供给侧已有 [document-typography #514](https://github.com/anthropics/skills/pull/514)，聚焦孤行、标题分页和编号对齐，以及上述 DOCX/XLSX 修复。

**期待方向：**不仅生成文档，还能检查版式、验证结果并可靠交付；但新增排版 Skill 的真实需求热度仍缺少评论数据支撑。

## 3. 高潜力待合并 Skills / 改进

**无法据此确认哪些 PR“评论活跃”，也无法预测近期合并。**以下按近期更新、修复范围和使用价值筛选为观察名单：

| PR | 入选理由 | 合并前值得关注 |
|---|---|---|
| [webapp-testing #2045](https://github.com/anthropics/skills/pull/2045) | **12-27 更新**；解决重复测试后服务器进程堆积，直接影响持续自动化运行 | 进程组清理的跨平台行为及超时、中断场景 |
| [xlsx #2019](https://github.com/anthropics/skills/pull/2019) | **12-26 更新**；减少外部引用风险漏检 | 工作表作用域、别名及间接引用的测试覆盖 |
| [pdf #2212](https://github.com/anthropics/skills/pull/2212) | **12-22 更新**；修复 `/Kids` 子节点中的可填写字段被遗漏 | 文本、选择及按钮字段的兼容性 |
| [mcp-builder #2211](https://github.com/anthropics/skills/pull/2211) | **12-22 更新**；避免把未完成运行计入评估结果 | 与其他并行工具调用修复的覆盖边界 |
| [web-artifacts-builder #2214](https://github.com/anthropics/skills/pull/2214) | **12-22 更新**；固定依赖主版本，避免上游 API 变化破坏现有组件 | 锁定版本后的兼容性与后续升级策略 |
| [pyxel #525](https://github.com/anthropics/skills/pull/525) | **12-13 更新**；新增能力中工作流覆盖较完整 | 长期保持开放，仍需观察维护者反馈，不能据活跃更新推断即将合并 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是把 Skills 从“能安装、能演示的能力包”，升级为“来源可信、评估准确、执行可靠、可组织化复用的生产工具”。**——最直接的信号来自[信任边界讨论 #492](https://github.com/anthropics/skills/issues/492)、[组织共享 #228](https://github.com/anthropics/skills/issues/228)与[评估可靠性 #556](https://github.com/anthropics/skills/issues/556)。

---

# Claude Code 社区动态日报｜2026-12-29

> 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)。本期窗口收录 50 条更新的 Issue，以下分析基于提供的 30 条明细；问题描述均为社区报告，不代表官方已确认。

## 1. 今日速览

过去 24 小时无新 Release，也无 PR 更新；社区讨论主要围绕**网络连接与网关边界、无人值守任务可靠性，以及多会话工作流**展开。值得优先跟踪的是自定义网关下仍存在直连请求的报告，以及异步 Hook 超时、后台任务失败和权限阻塞缺乏清晰反馈的问题；整体讨论量仍低，尚不能据此判断影响范围。

## 2. 社区热点 Issues

以下按潜在影响与开发者相关性筛选，不单纯按评论数排序。所选 Issue 当前均为 OPEN。

| Issue | 核心问题与重要性 | 社区反应 |
|---|---|---|
| [#121208 自定义网关下仍直连 Anthropic](https://github.com/anthropics/claude-code/issues/121208) | 报告称，Claude Code `2.1.358` 在设置 `ANTHROPIC_BASE_URL` 后，事件日志和 GrowthBook 请求仍直连，部分设备、目录及 Git 元数据无法禁用。关系到企业代理、出站控制和数据治理，需优先核实。 | 1 条评论，0 👍；标记 `has repro`，但不等于官方确认。 |
| [#121213 基辅地区 TLS 握手失败](https://github.com/anthropics/claude-code/issues/121213) | 用户报告 Claude Desktop 与 `claude.ai` 无法连接，Cloudflare KBP 边缘节点在握手阶段返回错误且未发送证书。属于直接阻断使用的连接问题，尚不能推断为全局故障。 | 3 条评论，1 👍，是所给样本中评论最多的条目。 |
| [#121228 asyncRewake Hook 超时后无记录](https://github.com/anthropics/claude-code/issues/121228) | 报告称异步 Hook 达到超时后被终止，却未留下可见痕迹。对依赖 Hook 的自动化流程而言，失败不可见会增加排障难度。 | 0 条评论，0 👍；标记 `has repro`。 |
| [#121227 无人值守例程长期静默失败](https://github.com/anthropics/claude-code/issues/121227) | 用户称由 Claude 构建的定时例程持续失败，直到主动投诉才被发现。暴露出“创建任务”之外，对执行结果验证、失败告警和持续监测的需求。 | 0 条评论，0 👍；目前为单个用户报告。 |
| [#121207 子代理权限提示缺少阻塞原因](https://github.com/anthropics/claude-code/issues/121207) | 桌面语音会话中，后台子代理停在权限提示，但未说明具体命令或命中的规则。影响远离键盘时的任务恢复，也降低权限决策的可解释性。 | 0 条评论，0 👍；涉及 agents、permissions 和 desktop。 |
| [#121209 将推测或历史生成内容当作事实](https://github.com/anthropics/claude-code/issues/121209) | 报告列出四类未充分核验便作出确定性结论的情况，即使已有“先查文档、先验证”的指令。对代码审查和自动修改流程的可信度有直接影响。 | 0 条评论，0 👍；尚不足以判断是否为普遍性回归。 |
| [#121229 SessionStart 缺少前序会话标识](https://github.com/anthropics/claude-code/issues/121229) | 请求在 `/clear`、`/background` 产生新会话 ID 时，将旧会话 ID 传给 Hook，方便关联日志、追踪上下文和串联外部自动化。 | 1 条评论，0 👍；属于明确的 Hook 接口增强需求。 |
| [#121232 CLI `/btw` 向桌面侧聊能力看齐](https://github.com/anthropics/claude-code/issues/121232) | 希望 CLI 侧聊支持文件编辑、子代理和后续多轮交互。反映终端用户希望并行处理任务，而不必切换到桌面端。 | 0 条评论，0 👍；当前为功能提案。 |
| [#121216 Projects beta 缺少共享能力](https://github.com/anthropics/claude-code/issues/121216) | 用户认可新版 Projects 的线程体验，但因无法与组织成员共享而退回经典 Projects。协作能力缺口可能阻碍团队采用新版工作流。 | 1 条评论，0 👍；尚无所提供数据中的落地信息。 |
| [#121211 GitHub 显示已连接，但聊天不可用](https://github.com/anthropics/claude-code/issues/121211) | iOS 用户报告设置页已连接 GitHub，聊天却提示未关联账户。提示需要检查“连接状态”与实际工具可用性的一致性。 | 0 条评论，0 👍；另有语音场景的相似反馈 [#121212](https://github.com/anthropics/claude-code/issues/121212)，是否同源未知。 |

## 3. 重要 PR 进展

**本期提供的数据中，过去 24 小时更新的 PR 为 0 条**，因此没有可列出的重要 PR，也无法据此确认上述问题已有修复或进入合并阶段。

跟踪入口：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)。

## 4. 功能需求趋势

### 多线程工作流：从“能并行”走向“便于组织和协作”
需求覆盖 Projects 共享、线程并排展示，以及按 Active／Resolved 分组。用户关注的不只是启动多个会话，还包括团队共享、状态管理和减少窗口切换。  
相关：[#121216](https://github.com/anthropics/claude-code/issues/121216)、[#121231](https://github.com/anthropics/claude-code/issues/121231)、[#121197](https://github.com/anthropics/claude-code/issues/121197)。

### Hooks：需要更完整的生命周期信息与文档
前序会话关联、异步超时可见性，以及 `rewakeSummary`、`rewakeMessage` 文档缺失集中出现，说明自动化开发者需要更容易追踪和排障的 Hook 接口。相关条目来自同一作者，不宜直接视为广泛共识。  
相关：[#121229](https://github.com/anthropics/claude-code/issues/121229)、[#121228](https://github.com/anthropics/claude-code/issues/121228)、[#121230](https://github.com/anthropics/claude-code/issues/121230)。

### 跨端一致性：能力、状态与上下文需要对齐
CLI 与桌面侧聊能力差异、桌面会话在 Web 端显示为“No folder”、GitHub 连接状态与实际调用不一致，均指向跨端体验割裂。  
相关：[#121232](https://github.com/anthropics/claude-code/issues/121232)、[#121190](https://github.com/anthropics/claude-code/issues/121190)、[#121211](https://github.com/anthropics/claude-code/issues/121211)。

### 交互反馈：减少无效打扰，同时保留必要信息
用户希望弱化代理可自行处理的非零退出码提示，让侧聊关闭通知自动消失，并增加 Claude 与 Claude Code 的切换快捷键。方向是提升操作效率，而非增加更多提示。  
相关：[#121215](https://github.com/anthropics/claude-code/issues/121215)、[#121214](https://github.com/anthropics/claude-code/issues/121214)、[#121224](https://github.com/anthropics/claude-code/issues/121224)。

## 5. 开发者关注点

- **自动化必须能证明执行成功。** 建议在关键定时任务和异步 Hook 外增加独立的退出状态记录、产物校验及失败通知，不应只依赖代理的完成声明。参考：[#121227](https://github.com/anthropics/claude-code/issues/121227)、[#121228](https://github.com/anthropics/claude-code/issues/121228)。
- **企业网关配置需要配合实际出站审计。** 自定义 API 地址是否覆盖其他请求，不能仅凭配置项推断；敏感环境应核验实际网络行为。参考：[#121208](https://github.com/anthropics/claude-code/issues/121208)。
- **“已连接”不应等同于“工具可用”。** 集成测试需要覆盖具体客户端、会话和语音场景，而不只检查设置页状态。参考：[#121211](https://github.com/anthropics/claude-code/issues/121211)、[#121212](https://github.com/anthropics/claude-code/issues/121212)。
- **反馈应区分可自动恢复的异常与需要人工处理的阻塞。** 一方面减少终端噪声，另一方面明确权限阻塞的命令和规则，避免真正的问题被忽略。参考：[#121215](https://github.com/anthropics/claude-code/issues/121215)、[#121207](https://github.com/anthropics/claude-code/issues/121207)。

**今日判断：** 这批反馈更值得关注的不是新增能力数量，而是现有能力能否在长期运行、跨端切换及企业环境中做到**可验证、可追踪、可恢复**。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**2026-12-29｜数据来源：[openai/codex](https://github.com/openai/codex)**

> 统计口径：依据所提供的过去 24 小时数据，包括 2 个 Release、50 条更新 Issues 中展示的 30 条，以及 2 条 PR。以下问题均为用户报告，不代表官方已确认；模型名称、订阅及环境信息沿用报告描述。

## 1. 今日速览

Codex 发布 **0.181.0-alpha.33 和 alpha.34** 两个预发布版本，但提供的说明未披露具体改动。社区讨论主要集中在**额度消耗与提示透明度、长上下文及音频请求开销、桌面端会话可靠性**；PR 则聚焦 TUI 复制快捷键与重命名交互。当前可见 Issue 的最高评论数仅为 3，尚不足以判断问题的普遍程度。

## 2. 版本发布

| 版本 | 已知更新信息 | 开发者关注 |
|---|---|---|
| [rust-v0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34) | 说明仅为版本号，未列出功能或修复 | 无法确认是否覆盖本日报中的问题 |
| [rust-v0.181.0-alpha.33](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.33) | 同样未提供详细变更说明 | 属于 alpha 版本，升级前宜验证关键工作流 |

**解读：**本次只能确认预发布版本更新，不能据此推断新增能力、修复范围或稳定性改善。

## 3. 社区热点 Issues

以下按潜在影响、报告具体程度与开发工作流相关性筛选，而非单纯按评论排序。**10 条均为 OPEN，👍 均为 0。**

| Issue | 核心问题与重要性 | 社区反应 |
|---|---|---|
| [#71446 购买额度消耗缺少常规警告](https://github.com/openai/codex/issues/71446) | 用户称 CLI 0.174.0 在未显示惯常用量限制提示的情况下消耗购买额度。涉及付费使用的可预期性与成本控制。 | **3 条评论**，为展示样本中最高 |
| [#71480 音频历史在后续请求中重复发送](https://github.com/openai/codex/issues/71480) | 报告称使用 `turn/start`、`turn/steer` 时重复携带约 23 分钟历史音频，请求 JSON 达 **176.8 MB**。对实时交互、带宽和上下文管理有直接影响。 | **2 条评论**；提供了请求体积和调用路径 |
| [#71479 优化后仍感到用量消耗过高](https://github.com/openai/codex/issues/71479) | CLI 0.179.0 用户反馈，即使进行了优化，用量消耗仍高于其使用其他工具的体验。提示需要更清晰的用量解释与诊断能力，但不能据此认定客观效率差异。 | **2 条评论**；目前是用户侧比较 |
| [#71487 周额度余额反复跳变](https://github.com/openai/codex/issues/71487) | 用户报告剩余额度在 **48% 与 100%** 间变化，重置时间也回退，并提供直接 RPC 遥测。影响长任务规划与额度界面的可信度。 | **1 条评论**；报告含遥测线索 |
| [#71467 远程上下文压缩持续返回 404](https://github.com/openai/codex/issues/71467) | 同一 reasoning item 的压缩失败反复出现，导致会话被阻塞。长会话的恢复机制与错误处理值得优先关注。 | **1 条评论**；包含版本与构建信息 |
| [#71470 安全检查误报影响后续无关消息](https://github.com/openai/codex/issues/71470) | 用户称一次网络安全相关误判后，同会话中无关消息也持续被阻断。关注点在于会话是否能从误报状态恢复，而非仅是单次拒绝。 | **1 条评论**；误报主题另见多条报告 |
| [#71472 重新添加本地目录后项目会话为空](https://github.com/openai/codex/issues/71472) | macOS 用户称移除再添加同一目录后，项目内不显示聊天，但聊天仍在 Recents。涉及项目与会话的关联一致性，**尚不能认定数据丢失**。 | **1 条评论** |
| [#71468 macOS Cloud 模式无法发送或选模型](https://github.com/openai/codex/issues/71468) | 用户无法通过桌面端启动新的 Cloud 对话，属于核心入口阻断。报告尚未提供精确构建版本，仍需补充定位信息。 | **1 条评论** |
| [#71453 `exec` 调用静默丢弃前置提示](https://github.com/openai/codex/issues/71453) | `codex "prompt" exec "other"` 被报告会丢弃首段提示。对脚本封装和自动化尤其重要：静默忽略输入比显式报错更难排查。 | **1 条评论**；称无需登录即可复现 |
| [#71489 为 hooks 提供被替换的会话 ID](https://github.com/openai/codex/issues/71489) | 希望 `/new`、`/clear` 后通过如 `previous_session_id` 的字段关联新旧线程，便于外部工具维护会话映射与生命周期记录。 | **0 条评论**；属于集成能力需求 |

## 4. 重要 PR 进展

**数据中仅有 2 条 PR，以下全部列出，不补足为 10 条。**两条 PR 的评论数字段均为 `undefined`，无法判断讨论热度。

### [#71421 支持按基础键位识别 `Command+C` 复制](https://github.com/openai/codex/pull/71421)
- **状态：OPEN**
- **内容：**修复非拉丁键盘布局下，终端上报字符与基础 `c` 键不一致时，TUI 可能无法识别复制快捷键的问题。
- **价值：**改善多语言键盘用户的选区复制体验；当前不能视为已合入或发布。

### [#71323 延迟到达的 `/rename` 建议不应移动光标](https://github.com/openai/codex/pull/71323)
- **状态：CLOSED，数据未说明是否合并**
- **内容：**调整自动命名建议的应用条件，避免用户已经移动光标准备编辑时，迟到的建议覆盖名称并改变光标位置。
- **价值：**减少异步建议与手动编辑之间的交互冲突；不能将 CLOSED 直接解读为修复已上线。

## 5. 功能需求趋势

以下趋势来自**已展示的 30 条 Issues**，不代表未展示的其余 20 条。

| 方向 | 趋势判断 | 代表链接 |
|---|---|---|
| **额度透明度与可控性** | 用户不仅关心额度大小，也关心消耗警告、余额一致性，以及 ChatGPT 与 Codex 额度是否独立。 | [#71446](https://github.com/openai/codex/issues/71446)、[#71487](https://github.com/openai/codex/issues/71487)、[#71476](https://github.com/openai/codex/issues/71476) |
| **长会话性能与恢复能力** | 音频历史重复传输、压缩失败等报告，凸显上下文管理对可用性和资源开销的影响。 | [#71480](https://github.com/openai/codex/issues/71480)、[#71467](https://github.com/openai/codex/issues/71467) |
| **项目与会话管理** | 需求从保存聊天扩展到项目组织、跨产品关联，以及新旧线程的可追踪性。 | [#71456](https://github.com/openai/codex/issues/71456)、[#71472](https://github.com/openai/codex/issues/71472)、[#71489](https://github.com/openai/codex/issues/71489) |
| **Hooks 与 MCP 集成一致性** | 集成开发者希望提交前检查、附件传递和生命周期事件具有明确、可靠的行为。 | [#71458](https://github.com/openai/codex/issues/71458)、[#71451](https://github.com/openai/codex/issues/71451) |
| **桌面端与 TUI 交互完善** | 关注点覆盖 Windows Markdown 预览、分支聊天并排查看，以及 macOS 原生文本翻译。 | [#71477](https://github.com/openai/codex/issues/71477)、[#71486](https://github.com/openai/codex/issues/71486)、[#71441](https://github.com/openai/codex/issues/71441) |
| **模型配置可见性与行为一致性** | 用户希望能明确选择推理配置，并理解跨会话、跨账户的行为差异；相关能力回退与路由猜测尚未得到证实。 | [#71490](https://github.com/openai/codex/issues/71490)、[#71440](https://github.com/openai/codex/issues/71440)、[#71447](https://github.com/openai/codex/issues/71447) |

## 6. 开发者关注点

- **成本必须可解释。**额度消耗提示、余额刷新和请求体积应能帮助用户理解开销；音频传输体积异常与用量偏高目前是不同报告，不能直接认定存在因果关系。  
  参考：[#71446](https://github.com/openai/codex/issues/71446)、[#71479](https://github.com/openai/codex/issues/71479)、[#71480](https://github.com/openai/codex/issues/71480)。

- **会话故障需要明确恢复路径。**压缩失败、误报后持续阻断、项目会话关联异常，都可能中断长期开发任务。  
  参考：[#71467](https://github.com/openai/codex/issues/71467)、[#71470](https://github.com/openai/codex/issues/71470)、[#71472](https://github.com/openai/codex/issues/71472)。

- **自动化接口应避免静默失败。**参数被忽略、hooks 缺少关联字段、排队提交检查时机不清晰，会增加脚本与外部集成的维护成本。  
  参考：[#71453](https://github.com/openai/codex/issues/71453)、[#71489](https://github.com/openai/codex/issues/71489)、[#71458](https://github.com/openai/codex/issues/71458)。

- **跨端能力应有清晰边界。**部分报告涉及 ChatGPT 桌面端、浏览器集成或 iOS 文件打开，而不一定直接属于 Codex CLI；排障时需要准确区分客户端、版本与功能入口。  
  参考：[#71451](https://github.com/openai/codex/issues/71451)、[#71455](https://github.com/openai/codex/issues/71455)、[#71448](https://github.com/openai/codex/issues/71448)。

**今日判断：**可见样本的重点更偏向“现有工作流是否稳定、可控、可诊断”，而非新增功能数量；不过当前讨论量较低，仍应等待复现、维护者确认及后续修复记录。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-29｜仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

> 数据口径：依据提供的快照整理，包含 7 条 Issue、18 条 PR，均为 OPEN 状态；部分记录的更新时间为 12 月 28 日，沿用来源统计窗口。Issue 不足 10 条，以下完整列出 7 条，不额外补充。PR 评论数未提供，不据此判断讨论热度。

## 一、今日速览

今日重点是**发布链路异常与安全边界修复**：Nightly 发布失败被标记为 P0，多项开放 PR 涉及文件意外上传、无头模式权限升级及 Shell 审批策略。社区同时提出按轮次动态选择推理强度的需求；MCP 配置、任务追踪一致性和撤销提示准确性，也暴露出自动化工作流中的可靠性痛点。过去 24 小时无新 Release，相关修复尚不能视为已发布。

## 二、社区热点 Issues

### 1. Nightly 发布失败：当前最高优先级事件
[#31129](https://github.com/google-gemini/gemini-cli/issues/31129) · `priority/p0` · `release-failure`

- **内容**：自动化机器人报告 2026-12-29 的 Nightly 发布工作流失败。
- **重要性**：直接影响夜间构建交付，是当前最值得跟进的发布阻塞项；摘要未提供失败根因。
- **社区反应**：0 条评论、0 个 👍，已标记 P0。[查看失败工作流](https://github.com/google-gemini/gemini-cli/actions/runs/52416112370)。

### 2. 路由器支持动态选择推理强度
[#31130](https://github.com/google-gemini/gemini-cli/issues/31130) · `status/need-triage`

- **内容**：希望模型路由除选择模型外，还能按轮次选择 thinking level / reasoning effort。
- **重要性**：为按任务复杂度平衡推理质量、延迟和成本提供更细粒度的控制。
- **社区反应**：2 条评论、0 个 👍，仍待分诊；当前数据不足以认定为广泛共识。

### 3. 同一轮任务追踪操作可能丢失更新
[#31115](https://github.com/google-gemini/gemini-cli/issues/31115) · `status/need-triage`

- **内容**：启用 `experimental.taskTracker` 后，同一轮对同一任务调用多个 tracker 工具，可能出现双方均报告成功、但部分修改丢失的情况。
- **重要性**：影响任务状态与依赖关系的可信度，对多工具协作流程尤其关键。
- **社区反应**：2 条评论、0 个 👍，尚待分诊。

### 4. MCP 环境变量中的 `=` 被静默截断
[#31113](https://github.com/google-gemini/gemini-cli/issues/31113) · `status/need-triage`

- **内容**：`gemini mcp add --env` 保存包含额外 `=` 的值时发生截断，但命令仍成功退出。
- **重要性**：可能破坏令牌、Base64 值或查询参数，且“成功提示与实际配置不一致”增加排查难度。
- **社区反应**：2 条评论、0 个 👍；已有对应修复 [PR #31114](https://github.com/google-gemini/gemini-cli/pull/31114)，尚未合并。

### 5. `/rewind` 对同名文件的提示低估撤销范围
[#31125](https://github.com/google-gemini/gemini-cli/issues/31125) · `status/need-triage`

- **内容**：修改 `client/index.ts` 与 `server/index.ts` 后，确认界面只显示 `index.ts`，实际撤销却作用于两个文件。
- **重要性**：用户难以准确判断操作影响范围，削弱撤销确认的可靠性。
- **社区反应**：1 条评论、0 个 👍，尚待分诊。

### 6. 会话导出破坏并行工具调用的 Markdown
[#31124](https://github.com/google-gemini/gemini-cli/issues/31124) · `status/need-triage`

- **内容**：`/chat share` 等导出路径中，连续工具调用与响应的标题、代码围栏发生粘连。
- **重要性**：影响会话分享、问题复现和工具执行记录的可读性。
- **社区反应**：1 条评论、0 个 👍，尚待分诊。

### 7. 字节格式化在单位边界显示异常
[#31105](https://github.com/google-gemini/gemini-cli/issues/31105) · `status/need-triage`

- **内容**：先选择单位、再四舍五入，可能显示 `1024.0 MB`，而不是提升为 GB。
- **重要性**：属于影响 CLI 与 core 的共同展示一致性问题。
- **社区反应**：1 条评论、0 个 👍；已有对应修复 [PR #31106](https://github.com/google-gemini/gemini-cli/pull/31106)，尚未合并。

## 三、重要 PR 进展

以下按安全影响、运行可靠性与自动化使用价值选取 10 项，**当前均为 OPEN，不代表已合并或已发布**。

| PR | 主要功能或修复 | 值得关注的原因 |
|---|---|---|
| [#31118](https://github.com/google-gemini/gemini-cli/pull/31118) · P1 | 防止粘贴文本和 Shell 提示符意外触发 `@path` 文件展开与上传 | 涉及本地敏感文件外传风险，强调显式确认边界 |
| [#31123](https://github.com/google-gemini/gemini-cli/pull/31123) | 防止无头会话经 `exit_plan_mode` 将审批模式升级为 YOLO | 避免非交互自动化流程意外获得更宽松的执行权限 |
| [#31116](https://github.com/google-gemini/gemini-cli/pull/31116) | Shell 解析失败时，在 YOLO 模式下保留显式 `ASK_USER` 决策 | 防止解析异常将“需要确认”静默转成允许 |
| [#31126](https://github.com/google-gemini/gemini-cli/pull/31126) | 改进 ANSI-C 引号及命令、进程替换的 Shell 策略检查 | 提升复杂 Bash 语法下策略判断的一致性 |
| [#31127](https://github.com/google-gemini/gemini-cli/pull/31127) · P2 | 修正路径、引号、变量赋值、制表符及重定向下的命令授权匹配 | 让会话级、持久化审批更准确地保存并匹配命令边界 |
| [#31121](https://github.com/google-gemini/gemini-cli/pull/31121) | 在 `sanitizeHostname` 中规范化尾随点与大小写 | 减少等价主机名不同写法导致的过滤判断不一致 |
| [#31119](https://github.com/google-gemini/gemini-cli/pull/31119) · P1 | 修复分隔线导致的循环误判、恢复后的残留状态，以及 SSE 终止时的未处理异常 | 同时改善长会话恢复能力与流式传输稳定性 |
| [#31114](https://github.com/google-gemini/gemini-cli/pull/31114) | 完整保留 `gemini mcp add --env` 中包含 `=` 的值 | 直接对应 Issue #31113，避免认证配置静默损坏 |
| [#31112](https://github.com/google-gemini/gemini-cli/pull/31112) · P2 | 识别同时包含函数调用与 thought/text 部分的模型轮次 | 避免合法的混合输出被错误判定为非函数调用 |
| [#31131](https://github.com/google-gemini/gemini-cli/pull/31131) | 在无头模式下跳过终端兼容性警告 | 减少重定向、脚本和 CI 场景中的无关 stderr 噪声 |

## 四、功能需求趋势

从本次全部 Issues 看，**可靠性与可解释性问题多于新增功能请求**；不能仅凭这一小批样本推断长期社区热度。

- **更精细的推理资源调度**：路由决策从“选模型”扩展到“选推理强度”，是本批次最明确的新能力方向。参见 [#31130](https://github.com/google-gemini/gemini-cli/issues/31130)。
- **多工具操作的一致性保障**：同轮任务更新丢失，反映任务编排需要更可靠的状态更新机制。参见 [#31115](https://github.com/google-gemini/gemini-cli/issues/31115)。
- **配置输入无损保存**：MCP 参数应忠实保留用户输入，避免命令成功但配置错误。参见 [#31113](https://github.com/google-gemini/gemini-cli/issues/31113)。
- **操作范围与执行记录更透明**：撤销提示应准确表达涉及文件，导出内容应完整保留工具调用结构。参见 [#31125](https://github.com/google-gemini/gemini-cli/issues/31125)、[#31124](https://github.com/google-gemini/gemini-cli/issues/31124)。
- **基础交付与展示质量**：发布失败和单位边界显示问题，分别涉及版本可获得性与日常使用一致性。参见 [#31129](https://github.com/google-gemini/gemini-cli/issues/31129)、[#31105](https://github.com/google-gemini/gemini-cli/issues/31105)。

## 五、开发者关注点

1. **“报告成功”必须与实际结果一致。** 任务更新丢失和 MCP 值截断都可能在成功反馈后留下错误状态，比显式失败更难定位。关联：[#31115](https://github.com/google-gemini/gemini-cli/issues/31115)、[#31113](https://github.com/google-gemini/gemini-cli/issues/31113)。

2. **权限边界不能因运行模式或解析异常而放宽。** 无头模式、YOLO、Shell 解析失败与复杂引用语法，是本批 PR 集中的风险交界点。关联：[#31123](https://github.com/google-gemini/gemini-cli/pull/31123)、[#31116](https://github.com/google-gemini/gemini-cli/pull/31116)、[#31126](https://github.com/google-gemini/gemini-cli/pull/31126)。

3. **自动化场景需要可预测、可取消的行为。** 除无头模式警告治理外，后台输出读取也有尊重取消信号的修复提案。关联：[#31131](https://github.com/google-gemini/gemini-cli/pull/31131)、[#31110](https://github.com/google-gemini/gemini-cli/pull/31110)。

4. **长会话与代码仓库扫描的边界情况仍需打磨。** 循环检测误判、扫描中目录消失，以及 `.gitignore` 匹配语义，均有修复提案。关联：[#31119](https://github.com/google-gemini/gemini-cli/pull/31119)、[#31111](https://github.com/google-gemini/gemini-cli/pull/31111)、[#31109](https://github.com/google-gemini/gemini-cli/pull/31109)、[#31107](https://github.com/google-gemini/gemini-cli/pull/31107)。

**后续优先跟踪：** Nightly 发布失败的根因与恢复状态，以及文件上传、审批模式和 Shell 策略相关 PR 的审查、合并与实际发布情况。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-29**  
**数据来源：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 本报基于所提供的过去 24 小时数据：2 个版本发布、5 条更新的 Issue、0 条更新的 PR。Issue 时间字段均为 2026-12-28；以下仅分析现有样本，不补充未提供的动态。

## 1. 今日速览

今日发布集中修复可靠性与交互体验问题，包括 WebSocket 模型后续请求恢复、ACP 客户端内联展示终端输出，以及等待过的提示词恢复编辑。社区反馈则集中在 **ACP/SDK 与交互式 CLI 的能力一致性、模型配置状态、连接器配置持久化和 Skills 加载回归**；5 条 Issue 均待分诊，暂无评论或点赞，尚不能据此判断社区共识或热度。

## 2. 版本发布

### [v1.0.130-15](https://github.com/github/copilot-cli/releases/tag/v1.0.130-15)
- **修复 WebSocket 模型后续请求失败**：当服务端不再识别上一条响应时，后续请求能够恢复，而非直接报 400 错误。
- **开发者价值**：改善连续对话的容错能力，减少因服务端响应状态失效导致的任务中断。

### [v1.0.130-14](https://github.com/github/copilot-cli/releases/tag/v1.0.130-14)
- **ACP 终端输出内联展示**：在 Zed 及其他支持终端输出的 ACP 客户端中，直接显示 shell 命令输出。
- **恢复待编辑提示词**：即使提示词曾因托管策略刷新等原因等待执行，连续按两次 `Esc` 仍可恢复尚未获得回答的提示词进行编辑。
- **开发者价值**：提升编辑器内的执行可见性，以及等待场景下的输入可恢复性。

## 3. 社区热点 Issues

本期仅有 **5 条** Issue，以下全部列出，按潜在影响范围与排查价值整理，并非按互动热度排名。它们目前均为 **OPEN / triage，0 评论、0 👍**，属于待核实的用户反馈。

| Issue | 核心反馈 | 为什么值得关注 |
|---|---|---|
| [#5869：ACP `session/new` 缺少模型选项](https://github.com/github/copilot-cli/issues/5869) | 用户报告 1.0.129 在 T3 Code Beta 中只显示 `Default`，并直接对 ACP 服务端复现模型列表缺失。 | 可能影响依赖 ACP 的客户端模型选择能力；直接协议层复现有助于区分客户端与服务端问题。 |
| [#5868：原生 SDK 会话未加载托管 Slack 连接器](https://github.com/github/copilot-cli/issues/5868) | 交互式 CLI 的 `/mcp` 中 Slack 已启用并连接，但新建无头 SDK 会话未加载该连接器。 | 关系到交互模式与程序化调用的配置一致性，可能影响依赖 Slack 上下文的自动化工作流。 |
| [#5867：Skills 加载回归仍未完全修复](https://github.com/github/copilot-cli/issues/5867) | 用户称 1.0.127 可用的 Skills，在 1.0.128 出现加载问题后，升级至 1.0.129 仍无法加载。 | 提示此前修复可能未覆盖全部场景；Skills 兼容性会直接影响升级后的既有工作流。 |
| [#5871：切换模型后推理强度被限制为 High](https://github.com/github/copilot-cli/issues/5871) | 用户报告，在 Windows 的 1.0.129 中，从不在账户目录内的模型切换后，`/model` 的推理强度选择出现上限异常。 | 涉及模型切换时的能力元数据与配置状态刷新，值得检查边界场景下的状态一致性。 |
| [#5872：WorkIQ“为用户禁用”显示成功但未保存](https://github.com/github/copilot-cli/issues/5872) | 对账户提供的 WorkIQ MCP 服务执行禁用后显示成功，但未保存配置；由于默认关闭，前后显示状态相同。 | 核心问题是操作反馈与持久化结果不一致，而非已经证明服务被错误启用；这会降低配置管理的可信度。 |

## 4. 重要 PR 进展

本期提供的数据中，**过去 24 小时无更新的 PR**，因此没有可列出的重要 PR，也无法据此追踪上述版本修复的具体合并过程。

入口：[Pull Requests](https://github.com/github/copilot-cli/pulls)

## 5. 功能需求趋势

当前样本全部是缺陷反馈，以下更适合视为**稳定性与能力完善方向**，而非已经形成共识的新功能需求。

- **ACP 与 SDK 集成完整性**：ACP 模型列表缺失、SDK 会话未加载连接器，反映开发者希望编辑器、交互 CLI 和无头会话具备一致的能力。  
  相关：[ #5869](https://github.com/github/copilot-cli/issues/5869) · [#5868](https://github.com/github/copilot-cli/issues/5868)

- **模型配置与能力展示准确性**：关注点不仅是可选模型数量，还包括模型切换后推理强度等配置是否正确刷新。  
  相关：[#5871](https://github.com/github/copilot-cli/issues/5871) · [#5869](https://github.com/github/copilot-cli/issues/5869)

- **连接器状态与配置持久化一致性**：用户需要“已启用／已禁用”“操作成功”等界面反馈与实际保存、加载结果一致。  
  相关：[#5872](https://github.com/github/copilot-cli/issues/5872) · [#5868](https://github.com/github/copilot-cli/issues/5868)

- **升级兼容性与回归修复完整性**：Skills 跨版本加载失败提示，修复验证需要覆盖真实项目配置，而不只是单一报错场景。  
  相关：[#5867](https://github.com/github/copilot-cli/issues/5867)

## 6. 开发者关注点

1. **升级后既有工作流是否仍然可用**  
   使用自定义 Skills 的团队，应在升级前后验证相同技能集的加载情况，重点关注已报告的版本回归。  
   参考：[#5867](https://github.com/github/copilot-cli/issues/5867)

2. **集成端是否具备与 CLI 相同的能力**  
   ACP/SDK 使用者需要分别验证模型列表和连接器加载，不能仅凭交互式 CLI 正常就认定集成会话也正常。  
   参考：[#5869](https://github.com/github/copilot-cli/issues/5869) · [#5868](https://github.com/github/copilot-cli/issues/5868)

3. **配置操作是否真正生效**  
   对 MCP 开关及模型参数，值得同时检查界面反馈、实际保存结果和新会话行为。  
   参考：[#5872](https://github.com/github/copilot-cli/issues/5872) · [#5871](https://github.com/github/copilot-cli/issues/5871)

4. **最新发布是否解决自身遇到的问题**  
   本期发布说明明确覆盖 WebSocket 请求恢复、ACP 终端输出和提示词恢复编辑，**未明确宣告修复上述 5 条 Issue**；不宜将两者直接等同。  
   参考：[v1.0.130-15](https://github.com/github/copilot-cli/releases/tag/v1.0.130-15) · [v1.0.130-14](https://github.com/github/copilot-cli/releases/tag/v1.0.130-14)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**2026-12-29｜[anomalyco/opencode](https://github.com/anomalyco/opencode)**

> 数据口径：基于提供的过去 24 小时更新记录，覆盖 50 条 Issues 中展示的 30 条、50 条 PR 中展示的 20 条。PR 评论数缺失，不据此判断讨论热度；**CLOSED 仅表示已关闭，不代表已合并或已发布修复**。

## 一、今日速览

今日动态主要集中在 **权限边界、后台任务生命周期与桌面端可靠性**：社区报告了权限拒绝传播、目录授权撤销不完整，以及 worktree 后台完成可能覆盖编辑等问题。PR 侧出现多项权限检查补强、全文搜索修复和插件渲染修复，同时推进浏览器自动化入口统一与设备登录体验优化。过去 24 小时无新版本发布，相关改动是否进入可用版本仍需跟踪。

## 二、社区热点 Issues

以下按潜在影响与开发者相关性筛选，不仅依据评论数量排序。

| Issue | 状态 / 讨论 | 核心问题与关注价值 |
|---|---|---|
| [#77031：worktree 后台完成可能清除编辑](https://github.com/anomalyco/opencode/issues/77031) | **已关闭**；1 条评论；`severity:high`、模拟复现 | 据报告，`worktree_create` 超时转入后台后，代理可能在初始化完成前开始编辑，随后完成操作重置工作树，存在丢失修改风险。需特别关注工作树“可见”与“可安全使用”之间的状态差异；关闭原因未提供。 |
| [#76974：patch 宽松匹配改写未修改行的缩进](https://github.com/anomalyco/opencode/issues/76974) | **开放**；2 条评论；模拟复现 | 报告称，没有新增或删除内容的补丁也可能改变 Python 缩进，进而改变程序行为。问题涉及编辑工具的语义保真，不能只依赖工具返回 `completed` 判断修改正确。 |
| [#77018：权限拒绝级联与空资源列表处理异常](https://github.com/anomalyco/opencode/issues/77018) | **开放**；2 条评论；已复现标签 | 拒绝一个无来源请求可能影响其他无关请求；空 `resources: []` 则被判为允许。两者分别涉及请求隔离与授权默认行为，值得优先核查。 |
| [#77002：撤销符号链接目录授权后仍残留允许规则](https://github.com/anomalyco/opencode/issues/77002) | **开放**；2 条评论；已复现标签 | ACP 授权同时记录原始路径和解析路径，但撤销流程未完整清理。对依赖 `additionalDirectories` 控制访问范围的 IDE 集成尤为重要。 |
| [#77003：ACP 恢复会话未注销已移除 MCP 服务](https://github.com/anomalyco/opencode/issues/77003) | **开放**；2 条评论；已复现标签 | `session/load`、`session/resume` 被报告只新增或覆盖 MCP 条目，未删除不再配置的服务。影响恢复后的工具集是否与客户端配置一致。 |
| [#76989：后台脚本在中断后持续运行](https://github.com/anomalyco/opencode/issues/76989) | **开放**；**5 条评论，为展示样本最高** | 最新调查将服务进程替换列为可能触发因素；取消请求返回 HTTP 204，却未清理任务。对长时间运行及共享服务场景，任务所有权和取消语义是关键。 |
| [#76955：Windows 目录监听权限错误导致服务静默退出](https://github.com/anomalyco/opencode/issues/76955) | **开放**；3 条评论 | 不可访问路径反复触发 `EPERM` 时，服务可能无日志、无转储地退出。除可用性外，诊断信息不足也会显著增加排障成本。 |
| [#76973：Windows 连接丢失与服务无响应](https://github.com/anomalyco/opencode/issues/76973) | **开放**；3 条评论 | v2.6.7 用户报告服务挂起、`ECONNREFUSED` 和 “Connection lost”。涉及桌面端与 CLI 的基础可用性，但现有摘要不足以认定与其他 Windows 服务故障同源。 |
| [#77040：插件文件查看器调用 ui.codeView 时崩溃](https://github.com/anomalyco/opencode/issues/77040) | **开放**；2 条评论；复现可能性标签 | 开发者为实现 Git diff 标记、行内 blame 而替换内置查看器时遇到问题，反映插件扩展路径的稳定性限制。已有对应修复 PR，尚未完成验证闭环。 |
| [#77026：会话搜索遗漏消息前 400 字节之后的匹配](https://github.com/anomalyco/opencode/issues/77026) | **已关闭**；2 条评论；模拟复现 | 长回复、长提示词中的关键词可能无法检索，影响历史会话复用。对应 PR #77034 同样已关闭，但数据未提供合并与发布信息。 |

## 三、重要 PR 进展

### 权限与核心正确性

1. **[#77048：为修改类 session 工具补充权限断言](https://github.com/anomalyco/opencode/pull/77048)｜已关闭**  
   为 5 个会修改状态的 `opencode.session.*` 工具添加 `permission.assert`，使 `ask` 和资源级 `deny` 规则得到执行，避免被静默按允许处理。

2. **[#77050：创建会话时检查外部目录权限](https://github.com/anomalyco/opencode/pull/77050)｜已关闭**  
   在 `session.create` 检查目录前先授权 `external_directory`，并将相对路径解析基准固定在调用方本地环境，补齐目录访问边界。

3. **[#77044：worktree_create 要求 edit 权限](https://github.com/anomalyco/opencode/pull/77044)｜已关闭**  
   将创建 worktree 纳入 `edit` 权限控制，与删除操作对齐。**该 PR 针对授权，不应视为已解决 #77031 的后台重置问题。**

4. **[#77052：缺少按 token 文本定价的模型按“未定价”处理](https://github.com/anomalyco/opencode/pull/77052)｜开放**  
   调整模型定价判定，关联图像生成模型选择及凭据失败问题。关注点是避免将“没有文本 token 价格”错误等同于可免费使用。

### 桌面端与插件体验

5. **[#77034：保留匹配位置超出摘要范围的全文搜索结果](https://github.com/anomalyco/opencode/pull/77034)｜已关闭**  
   对应 #77026，修复全文索引已命中、却因存储摘要仅包含前 400 字节而丢弃结果的问题。

6. **[#77042：阻止插件文件查看器递归进入自身渲染](https://github.com/anomalyco/opencode/pull/77042)｜开放**  
   对应 #77040，针对 `ui.codeView` 引发的渲染重入提出修复。作者明确说明：**未在沙箱中实际复现，判断来自代码阅读**，仍需真实环境验证。

7. **[#77060：为 Code Mode 网页搜索显示 Sources](https://github.com/anomalyco/opencode/pull/77060)｜开放**  
   修复 `execute` 内嵌网页搜索、抓取结果未出现在 Sources 按钮及侧栏的问题，改善回答来源的可追溯性。

8. **[#77037：移除旧浏览器 RPC 与 Rune 浏览器 MCP 工具](https://github.com/anomalyco/opencode/pull/77037)｜开放**  
   拟删除旧 `tools.browser.*` 路径和 12 个 `tools.rune.browser_*` 工具，统一到 `tools.browse.*`。依赖旧接口的插件和自动化脚本应关注迁移影响。

9. **[#77046：通过 Console 设备码聚焦对应桌面窗口](https://github.com/anomalyco/opencode/pull/77046)｜开放**  
   支持设备审批返回链接携带 `user_code`，由桌面端定位关联窗口，改善多窗口登录与授权回跳体验。

### 开发接口调整

10. **[#77053：整理 TypeScript AI 循环结果与 Options 命名](https://github.com/anomalyco/opencode/pull/77053)｜已关闭**  
    将 `collect` 移至循环流侧，并统一 `LoopResponse`、`Options` 等命名。摘要说明不改变运行时行为，但不保留废弃别名，直接使用相关 API 的开发者需检查调用兼容性。

## 四、功能需求趋势

以下为已展示样本中的需求信号，不代表全部 50 条 Issues 的完整排序。

- **桌面工作流需要更多布局选择。** 用户希望在 Tabs、Sidebar 之外恢复可选 Inbox，体现不同任务管理习惯对界面可配置性的需求。[#76959](https://github.com/anomalyco/opencode/issues/76959)
- **Skills 从“能创建”走向“默认合规”。** 社区提出内置创建器与校验，避免 `SKILL.md` 缺少 `description` 等元数据导致技能无法被模型发现。[#77035](https://github.com/anomalyco/opencode/issues/77035)
- **插件需要更完整的 IDE 扩展能力。** Git 标记、行内 blame、自定义文件查看器和透明辅助窗口等场景，对渲染可组合性、点击穿透提出更高要求。[#77040](https://github.com/anomalyco/opencode/issues/77040) · [#76945](https://github.com/anomalyco/opencode/issues/76945)
- **自托管远程开发需要适配非标准网络环境。** `pair --remote` 被要求保留中继端口，以支持非 443 端口部署。[#77043](https://github.com/anomalyco/opencode/issues/77043)
- **工具输出需要兼顾简洁与完整。** 用户希望 `grep` 可按需返回完整匹配行，而非只能使用预览；该需求已关闭，处理结论未提供。[#77039](https://github.com/anomalyco/opencode/issues/77039)

## 五、开发者关注点

1. **任务状态必须可信，失败应明确收敛。**  
   后台任务取消后仍运行、数据库写满后自动化仍未标记失败，都说明“运行中／完成／失败”的状态与实际执行之间存在反馈缺口。[#76989](https://github.com/anomalyco/opencode/issues/76989) · [#77032](https://github.com/anomalyco/opencode/issues/77032)

2. **自动编辑应优先保证内容与语义不变。**  
   patch 缩进变化、worktree 后台重置，以及 ACP 删除 diff 丢失前导空格，分别影响执行结果、修改安全和审阅可信度。[#76974](https://github.com/anomalyco/opencode/issues/76974) · [#77031](https://github.com/anomalyco/opencode/issues/77031) · [#76975](https://github.com/anomalyco/opencode/issues/76975)

3. **会话恢复与授权撤销需要完整清理历史状态。**  
   ACP 的目录规则和 MCP 注册残留表明，恢复流程不能只处理新增配置，还应同步删除已撤回内容。[#77002](https://github.com/anomalyco/opencode/issues/77002) · [#77003](https://github.com/anomalyco/opencode/issues/77003)

4. **Windows 稳定性与可观测性值得持续跟踪。**  
   服务断连、静默退出、持久终端缺少标签或可见提示，分别暴露运行可靠性和状态呈现方面的痛点。[#76973](https://github.com/anomalyco/opencode/issues/76973) · [#76955](https://github.com/anomalyco/opencode/issues/76955) · [#76956](https://github.com/anomalyco/opencode/issues/76956)

5. **技能选择和账户连接应减少隐性失效。**  
   代码块中的 `@skill` 被误识别、旧技能标签压制新输入，以及账户需每日重连，都会打断开发者工作流。[#76997](https://github.com/anomalyco/opencode/issues/76997) · [#76996](https://github.com/anomalyco/opencode/issues/76996) · [#77049](https://github.com/anomalyco/opencode/issues/77049)

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-29

## 今日速览

过去 24 小时的数据包含 **36 条更新的 Issue、9 条更新的 PR，无新版本发布**；讨论主要围绕模型提供商兼容性、Pi Roam 稳定性及插件扩展能力展开。代码提案侧重点是 Kimi 工具 Schema 适配、扩展加载容错，以及 TUI 编辑体验改进。

> **数据说明**：本日报基于提供的 30 条 Issue 摘要及全部 9 条 PR，不推断其余 6 条 Issue 的内容。展示条目均标记为 **CLOSED**，但关闭不等于已修复或已合并；PR 未提供合并状态及有效评论数。数据源标注为 `badlogic/pi-mono`，条目指向 `earendil-works/pi`，以下链接按条目所示仓库构造。

## 社区热点 Issues

以下按潜在影响与开发者相关性筛选，评论数仅反映所给快照，不能代表完整社区共识。

| Issue | 核心问题与关注价值 | 社区反应 |
|---|---|---|
| [#13791 Kimi Coding 工具 Schema 导致 400](https://github.com/earendil-works/pi/issues/13791) | 扩展工具的枚举属性未显式声明 `type` 时，`kimi-coding` 会拒绝请求，导致会话无法启动。属于直接阻断模型使用的兼容性问题。 | **3 条评论**，为展示列表中评论最多的条目之一；另有两条同题修复 PR，形成明确的代码响应。 |
| [#13778 Roam 组件替换支持调用默认实现](https://github.com/earendil-works/pi/issues/13778) | 插件希望包装默认组件、调整参数，而不是完全重写实现。这关系到扩展之间的可组合性及后续维护成本。 | **3 条评论**，并列最高；与跨插件视图扩展需求相呼应。 |
| [#13797 Codex 读取超时与取消收尾](https://github.com/earendil-works/pi/issues/13797) | 提议约束 SSE、HTTP 错误体及 WebSocket 的空闲读取，并避免终止事件或调用方取消后仍等待清理完成。重点是防止请求长期挂起。 | **2 条评论**；摘要包含复现场景和 `timeoutMs` 行为建议，问题定位较具体。 |
| [#13795 MCP 服务器的用户级默认暴露策略](https://github.com/earendil-works/pi/issues/13795) | 希望在用户配置中一次设置 `defaultExposure: "deferred"`，让未单独配置的服务器继承。可减少逐服务器配置，并改善工具发现流程。 | **2 条评论**；需求针对多个 MCP 服务器的日常管理。 |
| [#13807 Roam 插件移除类型后遗留 seeded thing](https://github.com/earendil-works/pi/issues/13807) | 插件升级删除 thing kind 后，预置对象仍存在且无法移除，暴露出插件数据迁移和生命周期清理问题。 | **2 条评论**；提供了插件版本变化与残留对象场景。 |
| [#13777 Windows Roam 插件安装失败](https://github.com/earendil-works/pi/issues/13777) | 捆绑运行时缺少 npm，安装 Git 来源插件的依赖时出现 `spawn npm ENOENT`。直接影响 Windows 用户接入插件生态。 | **2 条评论**；给出了具体版本、构建号及服务端日志。 |
| [#13811 分支摘要未跳过部分消息](https://github.com/earendil-works/pi/issues/13811) | 报告称 `prepareBranchEntries()` 未排除 system 消息和标记为 `excludeFromContext` 的 `!!` Bash 消息。值得关注上下文筛选语义是否一致。 | **1 条评论**；反馈定位到具体源码路径和处理函数。 |
| [#13794 重连后已送达消息重新进入草稿](https://github.com/earendil-works/pi/issues/13794) | 服务端已收到消息、但确认前发生重启时，客户端可能恢复旧草稿，造成发送状态混淆及重复发送风险。 | **1 条评论**；来自上下文压缩期间的崩溃恢复测试。 |
| [#13813 WebP 方向读取应遵守 RIFF/EXIF 边界](https://github.com/earendil-works/pi/issues/13813) | 方向解析可能读取到容器或元数据边界之外的数据，影响图片方向判断的正确性与解析健壮性。 | **2 条评论**；提交者明确表示愿意提供小型 PR 和回归测试。 |
| [#13786 `idleMs: Infinity` 导致 WASM 实例快速释放](https://github.com/earendil-works/pi/issues/13786) | Node 定时器溢出后将延迟设为 1ms，使“无限保留”的配置产生相反效果，影响图像运行时的资源生命周期。 | **1 条评论**；包含明确配置、警告信息及行为描述。 |

**热度判断**：上述条目的点赞均为 0，评论也只有 1–3 条，更适合视为一组具体工程反馈，而非已经形成广泛共识的路线图信号。

## 重要 PR 进展

本期仅提供 **9 条 PR**，以下全部列出，不补足不存在的第 10 条。**所有条目均为 CLOSED，是否合并及关闭原因未知**；下述内容描述的是 PR 提案，而非确认上线的功能。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#13789 Kimi Coding 的 Moonshot 风格工具 Schema 适配](https://github.com/earendil-works/pi/pull/13789) | 调整 `kimi-coding` 的工具 Schema 处理，针对缺失类型声明引发的 400 错误。 | 对应 Issue #13791，聚焦恢复带扩展工具的会话启动能力。 |
| [#13788 Kimi Coding Schema 适配：同题提交](https://github.com/earendil-works/pi/pull/13788) | 标题与摘要和 #13789 相同。 | 数据未说明两者关系，不应计为两项独立修复，也无法判断哪个是最终方案。 |
| [#13783 TUI 编辑器全选操作](https://github.com/earendil-works/pi/pull/13783) | 新增 `tui.editor.selectAll`，默认 `super+a`，并提供 `ctrl+shift+a` 后备按键；支持选中后清空、替换和取消选择。 | 改善长提示词编辑体验，并补充测试与终端配置文档。 |
| [#13782 可配置光标样式与颜色](https://github.com/earendil-works/pi/pull/13782) | 提议增加 `cursorStyle`、`cursorColor`，支持终端原生光标及 OSC 12 颜色设置。 | 提升终端显示适配与个性化能力。 |
| [#13774 修正模型可用性刷新发布顺序](https://github.com/earendil-works/pi/pull/13774) | 调整并发可用性检查的结果发布规则，避免较旧快照覆盖有效结果。 | 防止启动时配置的默认模型被错误替换为回退模型。 |
| [#13773 API Key 认证声明订阅计费](https://github.com/earendil-works/pi/pull/13773) | 为 `ApiKeyAuth` 引入可选 `isSubscription`，并让运行时及状态栏识别订阅计费。 | 将计费语义从提供商名称特判转为显式声明，覆盖 Kimi Coding 等场景。 |
| [#13772 扩展加载失败时继续运行](https://github.com/earendil-works/pi/pull/13772) | 跳过加载失败的可选扩展，启动时仍报告诊断；提供 `--strict-extensions` 恢复失败即退出行为。 | 降低单个扩展故障阻断整个 CLI 的影响，同时保留严格模式。 |
| [#13771 限制 Chord splice 展开参数数量](https://github.com/earendil-works/pi/pull/13771) | 将大数组 splice 的展开参数分块限制为 4096，避开 V8 参数数量限制。 | 处理 macOS / Node 22 下的大规模数组操作报错。 |
| [#13769 从早期系统提示中同步隐藏工具声明](https://github.com/earendil-works/pi/pull/13769) | 修正隐藏工具后，初始系统消息仍保留相关 tools、rules、skills 文本的问题。 | 让模型看到的工具说明与实际 loadout 配置保持一致。 |

## 功能需求趋势

### 1. 插件扩展从“可替换”走向“可组合”

需求不再局限于注册独立组件，而是希望包装默认实现、为其他插件的数据类型增加视图，并在升级后可靠清理数据。插件 API 的组合能力和生命周期约定值得持续关注。

关联：[默认组件包装 #13778](https://github.com/earendil-works/pi/issues/13778) · [跨插件视图扩展 #13805](https://github.com/earendil-works/pi/issues/13805) · [残留对象清理 #13807](https://github.com/earendil-works/pi/issues/13807)

### 2. 多模型接入关注点转向接口细节与计费语义

反馈涉及 Schema 方言、代理返回费用、账户级认证等，说明“接口兼容”之外，工具调用、费用显示与认证抽象同样影响实际使用。

关联：[Kimi Schema #13791](https://github.com/earendil-works/pi/issues/13791) · [OpenRouter 代理费用 #13809](https://github.com/earendil-works/pi/issues/13809) · [账户级认证 #13798](https://github.com/earendil-works/pi/issues/13798)

### 3. Roam 弱网与恢复体验受到关注

慢速连接下的同步压缩，以及重连后消息、草稿状态的一致性，体现出移动端和不稳定网络环境中的真实使用需求。

关联：[Chord 压缩 #13793](https://github.com/earendil-works/pi/issues/13793) · [重连草稿恢复 #13794](https://github.com/earendil-works/pi/issues/13794)

### 4. 高频交互需要更细致的打磨

粘贴内容预览、嵌套目录选择、标记未读和代码块复制等需求，集中于减少操作步骤、提高发送前可见性与会话管理效率。

关联：[粘贴预览 #13806](https://github.com/earendil-works/pi/issues/13806) · [目录选择 #13803](https://github.com/earendil-works/pi/issues/13803) · [标记未读 #13802](https://github.com/earendil-works/pi/issues/13802) · [复制按钮 #13799](https://github.com/earendil-works/pi/issues/13799)

### 5. 配置能力向用户级默认值和可定制行为延伸

MCP 默认暴露方式、Markdown 自定义 URI scheme，以及后台任务的终端进度状态，都反映出开发者希望 Pi 更好地嵌入既有工作流。

关联：[MCP 默认策略 #13795](https://github.com/earendil-works/pi/issues/13795) · [URI scheme 配置 #13792](https://github.com/earendil-works/pi/issues/13792) · [后台进度状态 #13800](https://github.com/earendil-works/pi/issues/13800)

## 开发者关注点

- **优先消除阻断性故障**：模型会话无法启动、插件无法安装、请求不能及时结束，比新增交互功能更直接影响工作连续性。建议优先验证 [#13791](https://github.com/earendil-works/pi/issues/13791)、[#13777](https://github.com/earendil-works/pi/issues/13777)、[#13797](https://github.com/earendil-works/pi/issues/13797) 的后续处理结果。
- **补齐平台与 Shell 边界测试**：Windows 密钥命令中的引号、文件名中的空格，以及 macOS widget 焦点下的快捷键，均暴露出环境边界上的适配问题。参见 [#13808](https://github.com/earendil-works/pi/issues/13808)、[#13801](https://github.com/earendil-works/pi/issues/13801)、[#13780](https://github.com/earendil-works/pi/issues/13780)。
- **明确扩展与宿主的职责边界**：会话切换时扩展 stdout 与 TUI 渲染交错，提示扩展生命周期和输出机制仍需要更清晰的协调约定。参见 [#13804](https://github.com/earendil-works/pi/issues/13804)。
- **重视数据与上下文的一致性**：重连草稿、插件残留对象和分支摘要过滤，分别涉及消息、持久化数据与模型上下文三个层面的状态正确性。参见 [#13794](https://github.com/earendil-works/pi/issues/13794)、[#13807](https://github.com/earendil-works/pi/issues/13807)、[#13811](https://github.com/earendil-works/pi/issues/13811)。

**今日判断**：本期更值得关注的是“可靠性与扩展生态的工程化”，而非单一新功能。由于没有新版本、也缺少 PR 合并信息，相关提案暂不应视为已交付能力。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-29｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 基于所提供的过去 24 小时数据：共 37 条更新 Issue、50 条更新 PR，当前分别展示其中 30 条和 20 条。发布说明存在截断；PR 的 `CLOSED` 状态不等同于已合并，以下不将其直接视为已上线。

## 一、今日速览

Qwen Code 发布 **CLI v0.34.0**，可见新增能力包括为子会话创建指定推理强度；TypeScript SDK、Desktop 和 Bun AOT 预览渠道也有更新。社区讨论集中在 **Managed Agent 会话阻塞、首轮延迟和服务稳定性**，其中外部工作区后台命令被拒后阻塞后续轮次的问题被标为 P0。开发侧同步推进 IPC 崩溃修复、核心循环依赖拆解，以及多子会话调度与可观测性增强。

## 二、版本发布

| 版本 | 更新要点 |
|---|---|
| [CLI v0.34.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.0) | 可见变更包括：`create_sub_session` 支持指定 reasoning effort，关联 [#22558](https://github.com/QwenLM/qwen-code/pull/22558)。发布说明标注“无已知破坏性变更”，但完整清单未提供。 |
| [TypeScript SDK v0.1.64](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.64) / [v0.1.63](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.63) | 最新说明顶部对应的内置 CLI 分别为 **0.34.0、0.33.1**。原始说明同时出现多段旧版本信息且被截断，集成时建议核验实际包内 CLI 版本。 |
| [Desktop v0.33.1](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.33.1) | 可见清单涉及成员 `send_message` 通道冲突恢复分类测试；现有片段不足以概括完整桌面端变化。 |
| [Nightly v0.32.0-nightly.20261228.ee82e1d0](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261228.ee82e1d0) | 可见内容包括 Broker 重启场景下 held-Runtime 回填测试，以及 serve 相关功能变更。 |
| [Bun AOT Preview v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.32.0) | 提供 Linux x64/arm64（glibc）及 macOS arm64 预览包，后者已签名、公证。采用独立预览标签，不替代 npm 或传统 Node.js 安装渠道。 |

## 三、社区热点 Issues

以下按影响范围、优先级与工程价值筛选，而非单纯按评论数排序。**所选条目均为 OPEN，点赞均为 0；评论数量仅反映当前讨论规模。**

| Issue | 为什么重要 | 社区反馈与进展 |
|---|---|---|
| **[ #22942：后台 Shell 启动前被拒后阻塞会话](https://github.com/QwenLM/qwen-code/issues/22942)** | **P0**。外部工作区已确认命令未启动，但 Hosted Session 仍停留在运行态，影响后续轮次，属于核心可用性问题。 | 2 条评论；报告中等待 78 秒、经历四次恢复检查仍未解锁。 |
| **[ #22996：IPC EPIPE 导致 serve 守护进程崩溃](https://github.com/QwenLM/qwen-code/issues/22996)** | **P1**。用户在 v0.34.0 报告，大量会话断开时 IPC 写入异常可导致整个 daemon 退出。 | 2 条评论；已有修复 PR [#23018](https://github.com/QwenLM/qwen-code/pull/23018)，尚未合并确认。 |
| **[ #22879：首个模型请求前存在 25–40 次串行提交](https://github.com/QwenLM/qwen-code/issues/22879)** | **P1、评审中**。模型调用前的串行状态提交形成明显延迟，网络往返较高时影响更大。 | 3 条评论；提议合并相邻状态转换，减少请求次数。 |
| **[ #22914：扩展预热后，新会话初始化仍耗时约 2.1–2.45 秒](https://github.com/QwenLM/qwen-code/issues/22914)** | **P2**。说明仅缓存扩展包不足以解决冷启动，仍需优化挂载和 worker 初始化路径。 | 2 条评论；提出工作区级不可变扩展快照，以及不超过 500ms 的模型调用前延迟目标，尚非已实现结果。 |
| **[ #22978：Windows nightly 测试覆盖与超时问题](https://github.com/QwenLM/qwen-code/issues/22978)** | **P2**。CLI 测试因首错退出仅运行 1,215 个文件中的 61 个，可能掩盖其他回归；任务还持续触及 120 分钟上限。 | 3 条评论；标记为需要人工处理，报告称自 12 月 25 日起每晚超时。 |
| **[ #22876：拆解 Core 的 214 文件循环依赖](https://github.com/QwenLM/qwen-code/issues/22876)** | **P2**。大型运行时强连通分量妨碍分层、独立测试和持续重构。 | 4 条评论，为展示样本中讨论较多的非机器人议题；相关拆解工作仍在推进。 |
| **[ #22859：OpenTUI 无法交付后台任务结果](https://github.com/QwenLM/qwen-code/issues/22859)** | **P2**。涉及后台 Agent、Shell 和 Monitor，结果既不显示，也未进入后续上下文，影响任务闭环。 | 3 条评论；目前仍开放，值得依赖后台工作流的用户重点跟踪。 |
| **[ #22928：用户配置覆盖系统级模型配置](https://github.com/QwenLM/qwen-code/issues/22928)** | **P2、待讨论**。个人设置优先级与管理员集中治理发生冲突，影响模型、Provider 和认证配置的统一管理。 | 3 条评论；需求重点是明确配置权责和覆盖边界。 |
| **[ #23017：历史图片回放遗漏或顺序错误](https://github.com/QwenLM/qwen-code/issues/23017)** | **P2**。重复读取同一图片后，按首次出现位置排序可能破坏最近图片的选择和顺序，影响多模态上下文正确性。 | 2 条评论；已有修复 PR [#23023](https://github.com/QwenLM/qwen-code/pull/23023)。 |
| **[ #23008：测试与 CI 默认发送产品使用统计](https://github.com/QwenLM/qwen-code/issues/23008)** | **P3、待分诊**。自动化测试可能发送带生产标记的遥测请求，影响统计质量及测试环境的外联控制。 | 3 条评论；已有 PR [#23015](https://github.com/QwenLM/qwen-code/pull/23015) 覆盖多个测试和 CI 入口。 |

## 四、重要 PR 进展

> PR 评论数字段均为 `undefined`，无法据此判断讨论热度或评审共识。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| **[#23018：防止 channel worker IPC 错误击穿 daemon](https://github.com/QwenLM/qwen-code/pull/23018)** | OPEN | 跳过向已断开 worker 写入，将异步写入失败交给回调处理，并改进子进程错误与流关闭期间的监听，针对 #22996。 |
| **[#23023：按最后一次出现位置回放历史图片](https://github.com/QwenLM/qwen-code/pull/23023)** | OPEN | 选取最近的不同图片并按时间顺序回放，保持当前消息内图片及显式引用的既有优先级，针对 #23017。 |
| **[#23022：减少托管会话初始化中的扩展状态探测](https://github.com/QwenLM/qwen-code/pull/23022)** | OPEN | 复用已返回的运行时身份和能力元数据，减少初始化、恢复及恢复续接过程中的冗余请求。 |
| **[#23014：继续拆解 Config 与子系统运行时循环依赖](https://github.com/QwenLM/qwen-code/pull/23014)** | OPEN | 针对剩余 37 模块循环提取共享辅助逻辑，并收紧强连通分量上限，延续 Core 分层重构。 |
| **[#23015：测试与 CI 默认关闭使用统计](https://github.com/QwenLM/qwen-code/pull/23015)** | OPEN | 覆盖集成/E2E 测试、隔离子进程、容器沙箱环境转发及 CI 工作流，减少测试流量污染产品遥测。 |
| **[#23027：限制子会话跟进并展示实时投递进度](https://github.com/QwenLM/qwen-code/pull/23027)** | OPEN | 每批最多四个并发跟进，展示计数和有序投递状态；停止排队发送时不取消活跃轮次、不丢弃在途回复。 |
| **[#23019：单次 CLI 运行输出每轮回复](https://github.com/QwenLM/qwen-code/pull/23019)** | OPEN | 文本输出模式在每轮结束时立即打印回复，而非等待全部结束仅打印最后一次，改善后台任务和 Goal 工作流的可见性。 |
| **[#23007：跨进程重新检查旧版 OAuth 凭据](https://github.com/QwenLM/qwen-code/pull/23007)** | OPEN | 让其他进程的退出登录在下一次常规检查时生效，并处理切换账户但文件时间戳未变的情况。 |
| **[#23013：清理显式 remember 提示中的冲突规则](https://github.com/QwenLM/qwen-code/pull/23013)** | CLOSED | 移除自动提取场景的拒绝规则和不适用的主会话指引，针对显式记忆保存被错误拒绝的问题；关联 Issue #23011 也已关闭，但合并状态未提供。 |
| **[#23004：首轮启动与初始化优化组合](https://github.com/QwenLM/qwen-code/pull/23004)** | CLOSED | 涉及首轮 yield gate、异步 JSONL 初始化、schema 编译缓存和待命预热。描述称旨在将此前未进入 main 的变更移植过来，是否已合并仍需核验。 |

## 五、功能需求趋势

1. **性能优化下沉到模型调用前的基础设施路径。**  
   社区不再只关注模型响应速度，而是细分串行状态提交、扩展上传、快照挂载和会话初始化成本。扩展冷上传议题已关闭，但其他初始化开销仍在跟进。  
   相关：[串行提交 #22879](https://github.com/QwenLM/qwen-code/issues/22879) · [冷扩展上传 #22878](https://github.com/QwenLM/qwen-code/issues/22878) · [快照与初始化 #22914](https://github.com/QwenLM/qwen-code/issues/22914)

2. **多 Agent 协作需要更强的实时控制和跨工作区能力。**  
   需求包括运行中立即发送跟进消息、跨工作区委派并继续追问，以及外部工作区和自定义 Agent 的会话级模型、推理强度选择。  
   相关：[Send now #22947](https://github.com/QwenLM/qwen-code/issues/22947) · [跨工作区委派 #22906](https://github.com/QwenLM/qwen-code/issues/22906) · [模型与推理选择 #22945](https://github.com/QwenLM/qwen-code/issues/22945)

3. **任务状态与上下文变化需要可见、可解释。**  
   用户希望明确知道消息是否送达、后台任务结果在哪里，以及何时发生上下文压缩、模型切换或思考强度变化。  
   相关：[移动端发送反馈 #22932](https://github.com/QwenLM/qwen-code/issues/22932) · [后台结果交付 #22859](https://github.com/QwenLM/qwen-code/issues/22859) · [会话分隔标记 #22893](https://github.com/QwenLM/qwen-code/issues/22893)

4. **平台治理与可维护性需求持续增加。**  
   系统配置边界、测试遥测隔离和 Core 依赖分层，反映项目在托管部署与复杂工程场景下的治理需求。  
   相关：[配置优先级 #22928](https://github.com/QwenLM/qwen-code/issues/22928) · [遥测隔离 #23008](https://github.com/QwenLM/qwen-code/issues/23008) · [依赖重构 #22876](https://github.com/QwenLM/qwen-code/issues/22876)

## 六、开发者关注点

- **失败后必须能够恢复，而不是一直“运行中”。** 优先关注后台 Shell 未启动后的会话解锁，以及 IPC 断连时 daemon 的存活能力。  
  [#22942](https://github.com/QwenLM/qwen-code/issues/22942) · [#22996](https://github.com/QwenLM/qwen-code/issues/22996)

- **Windows 的安装更新与测试可靠性仍需补强。** 独立安装版更新器被报告存在管道挂起；该 Issue 因重复而关闭，不代表已修复。nightly 的首错退出和持续超时也削弱了回归保障。  
  [#22987](https://github.com/QwenLM/qwen-code/issues/22987) · [#22978](https://github.com/QwenLM/qwen-code/issues/22978)

- **常见 Shell 与技能目录布局应稳定支持。** `case` 语句解析异常可能累积到挂起；符号链接技能目录中的配套文件读取也存在权限判定问题。  
  [#22874](https://github.com/QwenLM/qwen-code/issues/22874) · [#22977](https://github.com/QwenLM/qwen-code/issues/22977)

- **上下文正确性比“是否有输出”更关键。** 历史图片顺序、后台结果回注和显式记忆保存都直接影响 Agent 后续判断，应纳入升级回归检查。  
  [#23017](https://github.com/QwenLM/qwen-code/issues/23017) · [#22859](https://github.com/QwenLM/qwen-code/issues/22859) · [#23011](https://github.com/QwenLM/qwen-code/issues/23011)

**建议关注顺序：** 托管部署优先跟踪 P0 会话阻塞与 P1 daemon 崩溃；性能敏感团队关注首轮初始化链路；CLI 和多模态用户重点验证后台结果交付、Shell 解析及图片回放。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-29**

> **数据说明**：本日报仅依据所提供的过去 24 小时数据整理。标注的数据源为 `Hmbown/DeepSeek-TUI`，但具体条目均指向 `codewhale-hq/Codewhale`，以下按条目实际仓库生成链接，不推断两者关系。本期仅有 2 条 Issue、9 条 PR，全部列出，不补足至 10 条；PR 的 `CLOSED` 状态不等同于已合并。

## 一、今日速览

今日重点集中在**会话标识一致性与服务可用性**：Command Code Provider 因缺少请求头导致推理失败，Runtime API 工具钩子则出现前后会话 ID 不一致，两类问题均已有修复 PR。其他进展包括事件日志读取优化、可选 SerpApi 搜索后端，以及会话角色管理 API；本期无新版本发布，相关改动尚不能视为已发布功能。

## 二、社区热点 Issues

### 1. Command Code Provider 每轮推理均返回 400
**[Issue #8019](https://github.com/codewhale-hq/Codewhale/issues/8019) · OPEN · 1 条评论 · 👍 0**

- **问题**：内置 `command-code` Provider 缺少 `CommandCode-Session-Id` 请求头，触发 `session_id_required` 错误。
- **重要性**：属于阻断性兼容问题，影响该 Provider 的正常推理；相关修复说明还提到已保存会话的恢复受影响。
- **社区反应**：已有两份修复 PR（[#8022](https://github.com/codewhale-hq/Codewhale/pull/8022)、[#8023](https://github.com/codewhale-hq/Codewhale/pull/8023)）。讨论量有限，但修复响应较集中，尚无合并确认。

### 2. Runtime API 工具调用前后钩子报告不同会话 ID
**[Issue #8016](https://github.com/codewhale-hq/Codewhale/issues/8016) · OPEN · 0 条评论 · 👍 0**

- **问题**：桌面端及 `codewhale web` 的 Runtime API 线程中，`tool_call_before` 与 `tool_call_after` 返回不同的会话标识。
- **重要性**：可能破坏按会话聚合工具事件、追踪执行链路及自动化钩子的可靠性。
- **社区反应**：已有两份相关修复 PR；[#8018](https://github.com/codewhale-hq/Codewhale/pull/8018) 仍开放，[#8020](https://github.com/codewhale-hq/Codewhale/pull/8020) 已关闭，但无法据此确认修复已落地。

## 三、重要 PR 进展

| PR | 状态 | 内容与影响 |
|---|---|---|
| [#8026：优化事件日志尾部读取](https://github.com/codewhale-hq/Codewhale/pull/8026) | OPEN | 重连时仅读取客户端最后已见事件之后的日志；回合结束时，检查已有 `turn.completed` 的读取范围收窄至该回合创建位置。旨在减少长会话日志读取开销，暂无性能测试数据。 |
| [#8025：增加可选 SerpApi Google 搜索后端](https://github.com/codewhale-hq/Codewhale/pull/8025) | OPEN | 根据标题，为 Web 搜索增加显式启用的 SerpApi 后端。提供的摘要未包含配置与实现细节。 |
| [#8024：清理未使用依赖与辅助代码](https://github.com/codewhale-hq/Codewhale/pull/8024) | OPEN | 清理 TUI、插件、技能相关的无用依赖和死代码，包括 TUI 中未使用的 macOS `objc2`、`objc2-foundation` 依赖，降低维护负担。 |
| [#8023：引擎发送 Command Code 会话头](https://github.com/codewhale-hq/Codewhale/pull/8023) | OPEN | 为 `command-code` 推理请求补充 `CommandCode-Session-Id`，并保持同一会话内标识稳定，处理 #8019 所述故障。 |
| [#8022：修复 Provider 推理请求头](https://github.com/codewhale-hq/Codewhale/pull/8022) | OPEN | 明确关联 #8019，同样补齐 Command Code 必需会话头；与 #8023 目标重叠，需关注维护者最终采用的方案。 |
| [#8021：同步 Fleet 文档与代码引用](https://github.com/codewhale-hq/Codewhale/pull/8021) | OPEN | 补齐简体中文 Fleet 文档同步，并修正过时的脚本、crate 引用及角色说明，减少文档与实现偏差。 |
| [#8020：统一 Runtime 工具钩子线程 ID](https://github.com/codewhale-hq/Codewhale/pull/8020) | CLOSED | 旨在让 Runtime 线程上的工具钩子统一报告线程 ID，解决调用前后标识不一致。关闭原因及是否合并未提供。 |
| [#8018：将 HookExecutor 绑定到线程 ID](https://github.com/codewhale-hq/Codewhale/pull/8018) | OPEN | 修复 #8016：避免线程级 `HookExecutor` 沿用服务端共享对象的进程级会话 ID，使钩子身份与实际线程一致。 |
| [#8017：新增会话角色发现与管理 API](https://github.com/codewhale-hq/Codewhale/pull/8017) | OPEN | 为客户端提供工作区角色发现及角色文件管理能力；已披露 `GET /v1/roles` 接口，便于客户端接入角色配置。 |

**状态汇总**：9 条 PR 中，8 条开放、1 条关闭；评论字段均未提供有效数值，不能据此判断讨论活跃度。

## 四、功能需求趋势

本期仅有两条 Issue，且均为缺陷报告，**不足以判断长期功能需求或热度排名**。结合相关 PR，可观察到以下方向：

- **会话标识成为跨组件可靠性的关键**：Provider 请求头、Runtime 线程和工具钩子均依赖正确且稳定的会话 ID，是本期最明确的共同主题。关联：[Issue #8019](https://github.com/codewhale-hq/Codewhale/issues/8019)、[Issue #8016](https://github.com/codewhale-hq/Codewhale/issues/8016)。
- **长会话性能优化进入增量推进阶段**：通过缩小日志扫描范围改善重连及回合结束处理，体现对会话数据增长开销的关注。关联：[PR #8026](https://github.com/codewhale-hq/Codewhale/pull/8026)。
- **客户端能力继续扩展**：可选搜索后端与角色管理 API 分别拓展检索选择和角色配置能力；这是 PR 层面的方向，尚不能视为社区高频诉求。关联：[PR #8025](https://github.com/codewhale-hq/Codewhale/pull/8025)、[PR #8017](https://github.com/codewhale-hq/Codewhale/pull/8017)。

## 五、开发者关注点

1. **外部 API 契约变化会直接影响可用性**  
   Command Code 新增必需会话头后，现有接入出现全回合失败。接入方值得关注请求头兼容性，以及新建、连续推理和恢复会话的回归验证。关联：[Issue #8019](https://github.com/codewhale-hq/Codewhale/issues/8019)。

2. **线程级与进程级标识需要清晰隔离**  
   Runtime 钩子问题暴露了共享执行器上下文与线程身份之间的边界风险，影响依赖钩子的追踪和自动化集成。关联：[Issue #8016](https://github.com/codewhale-hq/Codewhale/issues/8016)、[PR #8018](https://github.com/codewhale-hq/Codewhale/pull/8018)。

3. **重叠修复需要关注最终落地与验证结果**  
   两个问题各出现两份修复 PR。后续重点不是提交数量，而是最终采用哪一方案、是否覆盖相关路径，以及何时进入可用版本。关联：[PR #8022](https://github.com/codewhale-hq/Codewhale/pull/8022)、[PR #8023](https://github.com/codewhale-hq/Codewhale/pull/8023)、[PR #8018](https://github.com/codewhale-hq/Codewhale/pull/8018)、[PR #8020](https://github.com/codewhale-hq/Codewhale/pull/8020)。

4. **维护性工作持续推进**  
   依赖清理与中英文文档同步有助于降低贡献者理解代码和配置的成本，但本期数据未显示它们属于高频用户反馈。关联：[PR #8024](https://github.com/codewhale-hq/Codewhale/pull/8024)、[PR #8021](https://github.com/codewhale-hq/Codewhale/pull/8021)。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*