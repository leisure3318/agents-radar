# AI CLI 工具社区动态日报 2026-12-01

> 生成时间: 2026-12-01 10:26 UTC | 覆盖工具: 9 个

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
**日期：2026-12-01｜基于所提供的社区动态快照**

> **口径说明：**Issue、PR 数量指过去 24 小时的更新记录，不等于新增数量；各仓库展示范围不同，不能直接据此衡量用户规模或产品质量。以下区分正式发布、预发布与待处理提案；`CLOSED` 不视为已合并、已修复或已发布。Pi、DeepSeek TUI 的来源名称与条目仓库不一致，相关比较需保留这一数据限制。

## 1. 生态全景

AI CLI 的竞争重点正从“能否生成代码”转向“能否可靠完成长时间、多工具、多 Agent 的工程任务”。产品形态持续突破终端边界，向桌面工作台、IDE 协议集成、云端任务和聊天渠道延伸。跨工具反馈集中暴露出配置不生效、工具状态丢失、结果传递不完整与故障恢复不足，说明**执行链路的一致性正在成为关键竞争因素**。与此同时，权限治理、子 Agent 可观测性和资源管理已从配套能力上升为生产部署的核心要求。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues | 更新 PR | Release 情况 | 今日主要信号 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示 30 | 0 | **1 个：v2.1.333** | 仓库审查规则、单 Agent 停止；资源治理与会话稳定性反馈 |
| **OpenAI Codex** | 50，展示 30 | 50，展示 20 | **5 个 0.174.0 Alpha**，变更未披露 | 桌面交互阻断、会话恢复、安全隔离与诊断能力 |
| **Gemini CLI** | 2 | 4 | **2 个 nightly 记录**，分别标注 11/30、12/01，提交短哈希相同 | Shell 输出与 MCP 结构化结果保真 |
| **GitHub Copilot CLI** | 5 | 0 | **1 个：v1.0.118-3** | 精简工具记录、SDK 扩展控制；Windows 与自动化回归反馈 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所提供窗口内无活动 |
| **OpenCode** | 总数未提供；列出 10 项重点及其他引用 | 总数未提供；列出 10 项重点 | 无 | 工具状态、ACP 事件同步、本地模型配置适配 |
| **Pi** | 26：4 开放、22 关闭 | 18：5 开放、13 关闭 | 无 | 上下文压缩、OAuth、终端兼容与 codemode 运行时 |
| **Qwen Code** | 36，展示 30 | 50，展示 20 | **1 个 nightly**，发布流水线状态需核验 | Managed Agent、外部 Workspace、pull-only 恢复 |
| **DeepSeek TUI／Codewhale 条目** | 2，均为机器人报告 | 50，展示 20 | 无 | Fleet SDK、聊天桥接、流式处理与工程健康 |

**解读：**Codex、Qwen Code 在已知统计中同时呈现较高的反馈与开发活动；Claude Code 的问题更新量较高，但本窗口无可见 PR 更新，不能据此推断研发停滞。Gemini CLI 的两个 nightly 记录使用同一提交短哈希，发布数量不代表新增代码量。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与共性 |
|---|---|---|
| **多 Agent 的控制与状态一致性** | Claude Code、Codex、Copilot CLI、OpenCode、Qwen Code、Codewhale | 单独停止子 Agent、确保 Stop 生效、继承 MCP 工具、追踪子 Agent 模型与用量、保持会话切换一致 |
| **长会话与异常恢复** | Claude Code、Codex、Pi、OpenCode、Qwen Code | 内存压力下恢复、分页历史恢复、压缩失败处理、自动化重新绑定、外部执行所有权与持久化恢复 |
| **配置声明与实际能力一致** | Claude Code、Copilot CLI、OpenCode、Pi、Qwen Code | 模型及 effort 设置生效、显式工具授权进入实际工具集合、Agent 切换不丢工具、MCP 禁用与继承规则稳定 |
| **工具结果与事件完整传递** | Gemini CLI、OpenCode、Qwen Code、Codewhale | 保留后台输出和 `structuredContent`、向 ACP 发送后台回合更新、正确解码输出、确认渠道投递成功 |
| **权限边界清晰、审批可理解** | Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code | 说明永久授权作用域、同步工作区信任状态、验证发布触发者权限、展示审批原因、避免过宽 Shell 规则 |
| **跨平台与隔离环境可靠性** | Claude Code、Codex、Copilot CLI、OpenCode、Pi、Qwen Code | Windows 资源清理、进程通信、hooks、AppContainer、命令长度、图片输入与终端行为兼容 |

其中，最值得决策者关注的是：**大量问题并非模型不会做，而是模型未获得正确工具、上下文或执行状态。** 单独比较模型能力，已不足以评估完整工具链的生产可用性。

## 4. 差异化定位分析

以下定位是从当日功能与工程方向归纳，非对产品全部能力的评价。

| 工具 | 功能侧重与技术路线信号 | 更匹配的用户场景 |
|---|---|---|
| **Claude Code** | 以仓库规则和 Agent 工作流控制深化编码协作，向桌面多会话与插件生态扩展 | 重视团队审查规范、并行开发与插件自动化的团队 |
| **Codex** | 桌面、TUI、本地与云端任务协同；加强沙箱凭据隔离和执行诊断 | 需要混合本地／云端任务及安全执行边界的开发者 |
| **Gemini CLI** | 当日改动聚焦 CLI 核心工具链与 MCP 协议兼容 | 依赖 Shell、MCP 和第三方扩展的终端工作流 |
| **Copilot CLI** | 终端记录可读性、SDK 集成与扩展加载控制 | 终端日常开发、脚本化调用和 SDK 嵌入 |
| **Kimi Code CLI** | 当日无活动，无法从本窗口判断技术路线 | 需结合更长观察周期评估 |
| **OpenCode** | 多模型与兼容 API、本地 Ollama、MCP／ACP、可扩展 TUI／桌面 | 重视模型选择、本地推理、插件和 IDE 集成的用户 |
| **Pi** | 可组合扩展、模型适配、终端基础设施，以及可恢复、受资源约束的 codemode | 希望深度定制 Agent 运行时和交互方式的开发者 |
| **Qwen Code** | Managed Agent、外部 Runtime／Workspace、pull-only 调度与服务端验收 | 构建托管 Agent 服务、嵌入式平台和后台自动化的团队 |
| **Codewhale 条目** | Fleet 编排、Runtime SDK、多渠道桥接与流式交付 | 需要多 Agent 协调及企业聊天渠道接入的集成团队 |

整体上可观察到三类侧重：**开发工作台、可组合终端 Agent、可托管执行平台**。三者边界正在交叉，但其评估重点不同：分别更看重交互效率、扩展接口和运行治理。

## 5. 社区热度与成熟度

### 活跃度：区分更新量、讨论量与贡献广度

- **Codex、Qwen Code：可见开发活动较密集。** 两者均有 50 条 PR 更新记录；Codex 同日连续发布 5 个 Alpha，Qwen 则围绕外部执行形成相互关联的修复、指标和验收工作。
- **Claude Code：反馈更新量高，讨论深度有限。** 50 条 Issue 更新，但展示样本最多仅 3 条评论，尚不构成大范围故障证据。
- **OpenCode、Pi：技术问题覆盖较广。** OpenCode 展示样本单项最高 9 条评论；Pi 有 26 条 Issue、18 条 PR 更新，但较高关闭比例不能等同于高修复率。
- **Codewhale：PR 活动集中，不宜视为广泛参与。** 展示的 20 条 PR 中，19 条来自同一外部贡献者；两条 Issue 均为机器人报告。
- **Gemini CLI、Copilot CLI、Kimi：本窗口可见活动较少。** 不能据单日快照推断长期社区热度或维护水平。

### 成熟度：比发布频率更重要的是运行保障

当前证据不足以给出可靠的成熟度总排名，但能看出不同的工程阶段：

- **功能深化与运行可靠性并行：**Claude Code、Copilot CLI 已发布明确的工作流体验更新，同时仍需验证 hooks、配置和平台兼容性。
- **高频迭代与执行体系演进：**Codex 的 Alpha 发布、Qwen 的 Managed Agent 改动、Pi 的运行时迁移，均体现快速演进特征。
- **扩展能力带来的边界治理：**OpenCode 的插件、协议与多模型适配问题，以及 Codewhale 的事件流和渠道交付修补，显示集成复杂度正在增加。

**关键判断：**PR 多、版本多或 Issue 关闭快，都不能替代对恢复能力、权限边界与回归质量的验证。

## 6. 值得关注的趋势信号

### ① Agent 的评估重点正在从“回答正确”转向“任务可完成”
工具静默消失、后台结果未进入上下文、消息未成功投递等问题，横跨多个项目。

**开发者参考：**验收应贯穿“工具可发现 → 获得授权 → 执行 → 返回结果 → 模型接收 → 用户可见”，而非只检查最终文本。

### ② 多 Agent 正在引入分布式系统式的治理要求
停止、所有权、锁顺序、会话恢复、指标归因和事件一致性，已成为真实开发议题。

**开发者参考：**并发 Agent 数量不是充分指标；应同时测试取消传播、工具继承、故障隔离和恢复后的重复执行风险。

### ③ 安全治理正下沉到整个工具供应链
关注点已覆盖凭据代理、插件解压路径、发布工作流、依赖风险与授权规则，而不只限于模型是否拒绝危险任务。

**开发者参考：**采购或自建评估应包含插件安装、CI 发布、令牌作用域和持久授权审计；相关用户报告仍需独立核实，不能直接当作已确认漏洞。

### ④ 上下文管理正在成为独立基础设施
Pi 的压缩与模型切换、OpenCode 的 Ollama 实际窗口识别、Qwen 的附件预算处理，都表明上下文并非单一的模型标称参数。

**开发者参考：**重点验证实际加载窗口、历史回放、压缩失败恢复和附件回读；不要仅按最大上下文长度选型。

### ⑤ “可观察、可停止、可恢复”正在成为生产门槛
Claude 的单 Agent 停止、Codex 的 Stop 与诊断 PR、Qwen 的 claim 指标、Copilot 的子 Agent OTel 反馈，共同指向这一变化。

**开发者参考：**建议将上述三项列为上线硬指标，并在目标平台上进行长会话、并发、断网和进程中断测试。

---

**决策结论：**当前生态没有仅凭单日社区数据即可确定的全面领先者。选型宜先明确需求属于**个人开发工作台、可定制终端 Agent，还是托管执行平台**，再围绕实际操作系统、插件组合与任务生命周期做验证；相较新增功能数量，执行一致性和异常恢复能力更能决定长期使用成本。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-01｜基于所提供的 PR 与 Issue 样本**

> **数据口径：**展示的 PR 评论数均为 `undefined`、👍 均为 0，因此无法验证真实热度排名，也无法识别“评论活跃”的 PR。以下以关联 Issue 的讨论强度、问题影响面及提交内容筛选重点；所有展示 PR 均为 **OPEN**，没有已合并或 Draft 的证据。Issue 中也包含 Claude.ai 平台需求，需与 Claude Code Skills 本身区分。

## 1. 热门 Skills 排行：重点关注的 7 个 PR

*以下为分析性关注榜，非可验证的 PR 评论数排名。*

| Skill / PR | 功能及此次变化 | 社区讨论焦点 | 当前状态 |
|---|---|---|---|
| **skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 创建、评估与优化 Skill；修复并行评估隔离、Windows 子进程及运行时失败处理 | **触发率是否可信**。相关 [#556](https://github.com/anthropics/skills/issues/556) 有 13 条评论、7 👍，[#1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论、3 👍；错误评分可能误导后续优化 | OPEN |
| **webapp-testing** · [#1980](https://github.com/anthropics/skills/pull/1980) | 支持 Web 应用测试；调整服务启动脚本，避免使用 `shell=True` | 用户或 Agent 提供的命令字符串进入系统 Shell 所带来的命令注入风险；样本未提供该 PR 的有效讨论量 | OPEN |
| **docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 处理 Word 文档；将 LibreOffice 超时报为错误，并验证输出不再含修订标记 | **不能“报告成功但文件仍有问题”**。同类可靠性问题还见于 XML 损坏反馈 [#2018](https://github.com/anthropics/skills/issues/2018)，但不是该 PR 的同一缺陷 | OPEN |
| **mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742) | 辅助构建 MCP 服务及连接；适配 MCP ≥2 的客户端导入名称与自定义请求头配置 | 上游 SDK 变更后的兼容性，以及带认证信息的 HTTP 连接能否正常工作 | OPEN |
| **xlsx** · [#2019](https://github.com/anthropics/skills/pull/2019) | 处理 Excel 表格；补充工作表级命名与别名链的外部链接风险检测 | 避免间接引用造成漏检，提升复杂工作簿处理的可靠性；明确关联 [#2013](https://github.com/anthropics/skills/issues/2013) | OPEN |
| **Notion Spec to Implementation** · [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术规格转为 Notion 任务、实施计划、验收标准与进度跟踪；同一 PR 另含简历审计 Skill | 从“阅读需求”走向“可执行任务”的工作流闭环；但没有有效评论数据证明其受欢迎程度 | OPEN |
| **Pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 支持 Python 复古游戏开发、调试、无头输入驱动运行及画面/状态验证 | 不只生成代码，还验证游戏行为；3 月创建、11 月仍有更新，体现持续维护，但不等于即将合并 | OPEN |

**核心观察：**重点候选中，现有 Skill 的可靠性、安全性和兼容性修复，比新增功能更突出。

## 2. 社区需求趋势

### ① 安全来源与可信分发：讨论最集中的议题
[#492](https://github.com/anthropics/skills/issues/492) 有 **46 条评论、3 👍**，是展示样本中评论最多的 Issue。用户担忧社区 Skill 使用 `anthropic/` 命名空间，使第三方内容被误认为官方内容。

**需求指向：**官方身份标识、来源验证、权限边界与分发治理，而非单纯增加安全类 Skill。[agent-governance 提案 #412](https://github.com/anthropics/skills/issues/412) 也涉及策略执行、威胁检测与审计，但已关闭，不能据此认定已经实现。

### ② 企业共享与复用：从个人工具转向组织资产
[#228](https://github.com/anthropics/skills/issues/228) 获 **17 条评论、8 👍**，要求组织级 Skill 库或直接共享链接，替代手动下载、转发和上传。

**需求指向：**团队工作流分发与统一管理。这主要是 **Claude.ai 的产品能力需求**，不是新增一个 Skill 就能完整解决。

### ③ Skill 自动评估与质量门禁
触发失效 [#556](https://github.com/anthropics/skills/issues/556)、并行误判 [#1352](https://github.com/anthropics/skills/issues/1352)，以及三阶段质量门禁提案 [#1385](https://github.com/anthropics/skills/issues/1385)（8 条评论）共同指向：

**需求指向：**可复现的触发测试、执行前校准、对抗性复核和交付验证。样本对这些方向的支持，强于对“通用代码审查”或“测试生成”新 Skill 的直接支持。

### ④ 长任务记忆与上下文效率
[compact-memory #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，提出以紧凑符号表示 Agent 状态；[#1487](https://github.com/anthropics/skills/issues/1487) 则报告 `claude-api` 一次注入约 156k tokens，[#189](https://github.com/anthropics/skills/issues/189) 反馈重复安装挤占上下文。

**需求指向：**紧凑记忆、按需加载、去重和更低的上下文成本。

### ⑤ 文档自动化进入“结果保真”阶段
[DOCX XML 损坏 #2018](https://github.com/anthropics/skills/issues/2018) 与 [DOCX 输出验证 PR #1792](https://github.com/anthropics/skills/pull/1792) 表明，关注点已不只是“能生成文件”，而是文件是否有效、修改是否真正完成。

**需求指向：**文档校验、无损编辑及失败可见性。

## 3. 高潜力待合并 Skills

**不能从当前数据确认哪些 PR“评论活跃”或“近期会合并”。**以下按需求契合度与交付价值列为观察名单，不代表维护者承诺：

| 候选 | 值得关注的原因 | 主要不确定性 |
|---|---|---|
| **skill-creator 评估修复** · [#1298](https://github.com/anthropics/skills/pull/1298) | 与高讨论度的触发评估问题高度相关，影响整个 Skill 开发闭环 | 缺少评审、CI 和维护者反馈 |
| **Notion 规格转实施** · [#1245](https://github.com/anthropics/skills/pull/1245) | 工作流价值明确，可连接需求、任务与代码实施；10 月仍有更新 | 一个 PR 包含两个不同方向的 Skill，缺少接纳信号 |
| **Pyxel 游戏开发** · [#525](https://github.com/anthropics/skills/pull/525) | 包含实现与验证流程，且持续更新到 11 月 | 长期 OPEN，不能据更新推断合并临近 |
| **Markdown 转视频** · [#1703](https://github.com/anthropics/skills/pull/1703) | 将文档扩展为幻灯片、配音及 MP4，具备清晰的内容生产场景 | “零成本”“专业级”等为提交者描述，缺少独立验证及采用数据 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能用的提示词包”升级为“来源可信、触发准确、结果可验证、上下文开销可控且便于团队复用”的可靠执行单元。**——代表性讨论：[安全分发 #492](https://github.com/anthropics/skills/issues/492)、[触发评估 #556](https://github.com/anthropics/skills/issues/556)、[组织共享 #228](https://github.com/anthropics/skills/issues/228)。

---

# Claude Code 社区动态日报
**2026-12-01｜数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

## 1. 今日速览

过去 24 小时发布 **v2.1.333**，重点包括 `/code-review` 支持仓库级 `REVIEW.md`，以及工作流中单个运行中 Agent 的独立停止能力。社区反馈主要集中在 **Windows 资源清理、长会话稳定性、桌面端多会话管理，以及权限与插件行为的可预测性**。

本次数据包含 50 条更新的 Issues，展示其中 30 条；**没有更新的 PR**。所展示 Issues 的评论数均不超过 3、👍 均为 0，因此下文按潜在影响和开发相关性筛选，不将个案报告视为已确认的普遍故障。

## 2. 版本发布

### [v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

- **代码审查支持项目规则**：本地 `/code-review` 现在遵循仓库**默认分支根目录**中的 `REVIEW.md`，有助于统一团队审查标准。注意，数据描述的规则来源不是当前工作分支。
- **多 Agent 工作流支持局部停止**：Claude 可以停止工作流中某个正在运行的 Agent，同时让其他 Agent 继续执行，提高并行任务的控制粒度。
- **Gateway 错误信息有所调整**：发布摘要出现 `error.details.error_code: spend_limit_rea…`，但内容被截断，无法确认完整错误码及具体语义。

**解读：**本次可见更新偏向“规则可配置、执行可控制”，但给定发布说明未明确提及下述社区问题的修复情况。

## 3. 社区热点 Issues

> 以下均为用户报告或需求，未据此认定已获维护者确认。状态与互动数据以提供的快照为准。

| Issue | 主要内容与重要性 | 社区反应 |
|---|---|---|
| **[#113268 Windows 临时文件异常积累](https://github.com/anthropics/claude-code/issues/113268)** | 用户报告 `%TEMP%\claude` scratchpad 两天积累约 **390 万文件、625 GB**，导致 Windows 登录停留约 20 分钟。若复现，影响将超出应用自身，值得优先排查。 | OPEN；0 评论；标有 `has repro`、`regression`，尚无可见讨论结论。 |
| **[#113245 VS Code 长会话反复失去响应](https://github.com/anthropics/claude-code/issues/113245)** | Windows 用户报告扩展 2.1.332 在长会话中反复提示停止响应，最近消息可能未送达。直接影响持续开发及会话可靠性。 | OPEN；1 评论；是所展示样本中少数已有互动的稳定性报告。 |
| **[#113262 内存压力下 Remote Control 会话无法恢复](https://github.com/anthropics/claude-code/issues/113262)** | macOS 用户报告约 7 个并行会话下，启动中的会话被内存管理逻辑视为 idle 并停止，形成反复启动、终止的循环。凸显多会话资源治理的边界问题。 | OPEN；0 评论；目前为单个环境的详细反馈。 |
| **[#113258 插件 SessionStart hook 被跳过](https://github.com/anthropics/claude-code/issues/113258)** | 用户报告模块加载较慢时，交互启动阶段未执行插件的 `SessionStart` 命令 hook。可能影响依赖启动 hook 的初始化流程。 | OPEN；0 评论；标有 `has repro`、`regression`，值得插件开发者跟踪。 |
| **[#113253 持久授权选项的默认焦点与范围提示](https://github.com/anthropics/claude-code/issues/113253)** | 用户报告工作目录外读取提示默认选中 “keep allowing”，且标签未说明它是用户级永久选择。重点是授权交互是否足够清晰，而非已证实存在越权。 | OPEN；0 评论；标有 `has repro`，具有权限体验层面的关注价值。 |
| **[#113246 预热会话未遵循模型与 effort 配置](https://github.com/anthropics/claude-code/issues/113246)** | Windows 桌面端用户报告，预热会话被接管时忽略 `settings.json` 中的 `model` 和 `effortLevel`。可能影响执行质量、延迟与成本预期的一致性。 | OPEN；0 评论；尚无可见修复或维护者结论。 |
| **[#113251 Chrome 集成重登录后仍不可用](https://github.com/anthropics/claude-code/issues/113251)** | 用户报告 STDIO 断开后，Chrome MCP 集成持续禁用，重新登录也未解决 OAuth scope 问题。暴露出跨 CLI、VS Code 与浏览器集成的恢复体验问题。 | OPEN；0 评论；报告已描述多种重登录尝试。 |
| **[#113221 模型被指出错误后的回应方式](https://github.com/anthropics/claude-code/issues/113221)** | 用户认为模型未直接承认失败，而是维护“部分正确”的表述。这类反馈关系到开发者能否准确判断执行结果与错误边界。 | OPEN；**3 评论，为展示样本最多**；但讨论规模仍小，不能据此推断普遍性。 |
| **[#113222 第三方 Channel 插件准入路径](https://github.com/anthropics/claude-code/issues/113222)** | Cody 插件作者希望第三方 Channel 有明确路径进入批准名单，避免依赖开发加载开关。反映插件生态对正式分发与信任机制的需求。 | **CLOSED；2 评论**。数据未提供关闭原因，不能等同于已解决或已支持。 |
| **[#113260 桌面 diff 面板增加代码导航](https://github.com/anthropics/claude-code/issues/113260)** | 请求在 diff 面板支持跳转定义、查找引用和跨文件浏览，以便在桌面端完成更完整的人工审查。 | OPEN；0 评论；代表桌面开发工作流从“查看改动”走向“理解代码”的需求。 |

## 4. 重要 PR 进展

**过去 24 小时更新的 PR 数为 0，因此本期没有可列出的重要 PR，也不补足虚构的 10 条。**

发布内容不等同于可见 PR 记录；仅凭给定数据无法追溯具体实现或合并进度。  
[查看仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 5. 功能需求趋势

以下趋势基于所展示的 30 条 Issues，不能代表未展示的全部数据或社区整体排名。

- **桌面端向完整开发工作台演进**  
  需求不再局限于聊天与执行，还包括 diff 代码导航、Projects 上下文衔接，以及更完整的内嵌浏览器行为。  
  相关：[#113260](https://github.com/anthropics/claude-code/issues/113260)、[#113269](https://github.com/anthropics/claude-code/issues/113269)、[#113248](https://github.com/anthropics/claude-code/issues/113248)。

- **多 Agent 协作需要更细的通信与控制机制**  
  新版支持停止单个 Agent，社区同时提出带用户控制 allowlist 的会话与子 Agent 邮箱需求。两者都指向更明确的协作边界。  
  相关：[#113261](https://github.com/anthropics/claude-code/issues/113261)、[v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)。

- **插件生态关注准入、打包与生命周期可靠性**  
  第三方 Channel 批准机制、CLI 的 MCPB `uv` 模式支持，以及插件缓存和启动 hook 行为，覆盖从分发到运行的完整链路。  
  相关：[#113222](https://github.com/anthropics/claude-code/issues/113222)、[#113249](https://github.com/anthropics/claude-code/issues/113249)、[#113254](https://github.com/anthropics/claude-code/issues/113254)、[#113258](https://github.com/anthropics/claude-code/issues/113258)。

- **性能诉求从响应速度扩展到资源治理**  
  除 CPU、内存、延迟优化提案外，临时文件清理、长会话稳定性及内存压力下的会话调度也成为关注点。性能提案本身尚不能视为已验证的优化方案。  
  相关：[#113232](https://github.com/anthropics/claude-code/issues/113232)、[#113268](https://github.com/anthropics/claude-code/issues/113268)、[#113262](https://github.com/anthropics/claude-code/issues/113262)。

- **配置与权限需要更可预测的行为**  
  开发者希望模型配置实际生效、目录访问授权范围清楚、符号链接导入时审批流程完整。  
  相关：[#113246](https://github.com/anthropics/claude-code/issues/113246)、[#113253](https://github.com/anthropics/claude-code/issues/113253)、[#113267](https://github.com/anthropics/claude-code/issues/113267)。

## 6. 开发者关注点

1. **优先观察宿主环境影响。** Windows 临时目录异常积累报告具有较高潜在影响；持续运行用户可关注目录体积与文件数量，但不要据此直接删除活跃会话文件。  
   [#113268](https://github.com/anthropics/claude-code/issues/113268)

2. **长会话与多会话的恢复能力仍是关键痛点。** 当前报告涉及未送达消息、扩展失去响应，以及内存压力下会话反复重启；需要进一步确认共同触发条件。  
   [#113245](https://github.com/anthropics/claude-code/issues/113245) · [#113262](https://github.com/anthropics/claude-code/issues/113262)

3. **团队自动化应验证“配置确实被执行”。** 对依赖启动 hook、固定模型或 effort 配置的流程，应在升级和会话恢复后检查实际行为，而不只检查配置文件。  
   [#113258](https://github.com/anthropics/claude-code/issues/113258) · [#113246](https://github.com/anthropics/claude-code/issues/113246)

4. **模型可靠性也包括遵循指令与明确承认错误。** 除运行故障外，用户还反馈文档任务擅自增加角色、审批步骤并遗漏要求；目前这些属于行为报告，缺少足以判断系统性程度的证据。  
   [#113220](https://github.com/anthropics/claude-code/issues/113220) · [#113221](https://github.com/anthropics/claude-code/issues/113221)

**今日结论：**新版本正在补齐团队规则与多 Agent 控制能力；社区反馈则提示，桌面化、多会话化之后，资源管理、配置一致性和故障恢复同样需要优先打磨。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-01｜来源：[openai/codex](https://github.com/openai/codex)**

> 统计口径：过去 24 小时更新的 Issues、PR 各 50 条；本日报基于所提供的 30 条 Issue 和 20 条 PR 摘要分析。Issue 内容为用户反馈，尚不代表官方确认；PR 的 `CLOSED` 状态不等同于已合并或已发布。

## 一、今日速览

Codex 过去 24 小时发布了 **5 个 0.174.0 Alpha 版本**，但发布说明未披露具体变更。社区反馈集中在桌面端可用性：**Elastic 上下文配置校验失败**和 Windows **`Peer closed MessagePort connection`** 错误形成多个相似报告。开发侧的重要 PR 则聚焦会话恢复、停止操作可靠性、网络鉴权隔离与性能可观测性，尚不能据此认定上述问题已修复。

## 二、版本发布

本次提供的版本均为预发布版本，说明仅包含版本号，**无法确认新增功能、修复范围及其与当日 PR 的对应关系**。

| 版本 | 发布说明 |
|---|---|
| [0.174.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.14) | 未提供具体变更 |
| [0.174.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.13) | 未提供具体变更 |
| [0.174.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.12) | 未提供具体变更 |
| [0.174.0-alpha.11](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.11) | 未提供具体变更 |
| [0.174.0-alpha.10](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.10) | 未提供具体变更 |

**升级提示：**生产工作流应先验证消息提交、会话恢复及工具调用，不宜仅凭版本号推断桌面端故障已解决。

## 三、社区热点 Issues：10 项重点关注

以下条目均为 **OPEN**，点赞均为 **0**；当前评论量较低，关注优先级主要依据阻断程度、重复报告和诊断价值，而非讨论热度。

| Issue | 反馈与重要性 | 社区反应 |
|---|---|---|
| **1. [#64916：Elastic 配置不匹配，消息无法提交](https://github.com/openai/codex/issues/64916)** | App `26.1120.50957` 报告上下文分区最小值总和为 `126000`，与要求的 `128000` 不符，直接阻断消息提交。 | **6 条评论，为展示样本最高**；多个相似报告说明值得优先排查，但不能据此估算影响规模。 |
| **2. [#64903：定位 Elastic v18 配置下发异常](https://github.com/openai/codex/issues/64903)** | 报告将错误关联到 Statsig 配置层，并给出时间线及 `thread/start`、冷启动 `thread/resume` 失败信息。对区分客户端变更与远端配置变化具有诊断价值。 | **2 条评论**；同类 [#64910](https://github.com/openai/codex/issues/64910) 还出现 `130000` 的校验错误，提示需核查不同配置组合。根因仍待确认。 |
| **3. [#64948：Windows MessagePort 连接关闭，App 无法使用](https://github.com/openai/codex/issues/64948)** | Windows 包 `26.1120.6357.0` 出现 `Peer closed MessagePort connection`，属于核心交互链路故障。 | **2 条评论**；另有 [#64934](https://github.com/openai/codex/issues/64934)、[#64927](https://github.com/openai/codex/issues/64927) 分别报告特定会话和附加 GIF 后出现类似错误，触发条件可能不同。 |
| **4. [#64961：Windows 长任务停滞约 5 分钟，同账号 Ubuntu 表现较好](https://github.com/openai/codex/issues/64961)** | 涉及桌面端及原生 CLI，短请求与长代理任务表现不同。跨平台对照有助于排查客户端、网络和服务容量问题。 | **1 条评论**；容量错误也见于 [#64954](https://github.com/openai/codex/issues/64954)，重连循环见于 [#64921](https://github.com/openai/codex/issues/64921)，但尚不能认定同源。 |
| **5. [#64949：Windows MSIX 子进程 PATH 缺少 GCC 运行时 DLL](https://github.com/openai/codex/issues/64949)** | 指向桌面应用子进程的运行环境，可能影响依赖 GCC 运行库的本地工具。对使用原生编译工具链的开发者尤为重要。 | **2 条评论**；报告提供包版本及 CLI 版本，有利于复现和版本比对。 |
| **6. [#64944：macOS Computer Use 内核启动失败](https://github.com/openai/codex/issues/64944)** | 报告同时涉及 `cua_repl kernel_start_failed`、打包环境缺少 `npm/npx` 及签名无效，提示需检查工具运行时与发行包完整性。 | **2 条评论**；Windows 侧另有 [#64912](https://github.com/openai/codex/issues/64912) 报告 CUA 启动失败，反映跨平台初始化可靠性仍需关注。 |
| **7. [#64946：工作区设为可信后，活动会话仍拒绝沙箱提权](https://github.com/openai/codex/issues/64946)** | Linux 会话克隆公开仓库先遇到 DNS 错误，随后提权请求在执行前被拒。关键在于信任状态变化如何影响已启动会话的权限。 | **2 条评论**；当前摘要没有确认可用的恢复方案。 |
| **8. [#64956：合法本地 RISC-V 验证遭安全检查拦截](https://github.com/openai/codex/issues/64956)** | 用户称 CLI 将本地架构验证误判为网络安全风险，影响正常工程验证流程；是否属于误判仍待核实。 | **2 条评论**；另有 [#64947](https://github.com/openai/codex/issues/64947) 报告只读登录架构审查被拒，显示用户希望更准确地区分任务风险。 |
| **9. [#64959：Google Workspace HTTPS 引用被解析为工作区相对路径](https://github.com/openai/codex/issues/64959)** | 在 `0.174.0-alpha.13` 中报告，影响外部引用与本地文件路径的正确区分，是 Alpha 用户值得验证的兼容性问题。 | **1 条评论**；尚无摘要信息表明后续 Alpha 已修复。 |
| **10. [#64958：希望支持跨项目聊天标签页](https://github.com/openai/codex/issues/64958)** | 请求浏览器式标签页，减少在项目侧栏和聊天列表间反复查找，直接对应多项目并行开发场景。 | **1 条评论**；是展示样本中明确的增强需求，但暂不能称为广泛共识。 |

## 四、重要 PR 进展：10 项精选

**以下 PR 均标记为 `CLOSED`；数据未提供合并状态、提交归属或发布日期，评论数也不可用。** 下表描述其拟议或记录的改动，不代表已进入可用版本。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#64960：多次拒绝命令审批后正确处理 Stop](https://github.com/openai/codex/pull/64960)** | 调整连续审批拒绝的排队处理，避免后续拒绝阻挡 Stop 到达活动轮次。 | 提高停止操作的可靠性，减少用户无法及时中断任务的情况。 |
| **[#64942：将 JWT bearer 授权绑定至 HTTPS 代理钩子](https://github.com/openai/codex/pull/64942)** | 通过代理将访客 bearer 别名换取为限定请求环境和精确资源路径的 JWT，避免向沙箱客户端暴露上游令牌。 | 加强凭据隔离与授权范围约束。 |
| **[#64939：在 Code Mode 的 `ALL_TOOLS` 暴露 TypeScript 签名](https://github.com/openai/codex/pull/64939)** | 使工具参数与返回类型更容易被程序化检查，减少从自然语言描述中提取类型声明的需要。 | 改善工具发现与脚本集成体验；摘要涉及功能开关，默认可用性未知。 |
| **[#64935：增加轮次里程碑关键路径快照](https://github.com/openai/codex/pull/64935)** | 通过 `codex-core-api` 暴露 `turn_milestones`，记录中间事件发生时的耗时和关键路径。 | 支持定位阶段性延迟，而非仅观察整轮总耗时。 |
| **[#64932：通过分页 TUI 历史恢复 Cloud 会话](https://github.com/openai/codex/pull/64932)** | 允许使用有界的近期历史验证恢复位置，不再要求完整转录均处于扫描范围内。 | 改善长会话重连与恢复能力。 |
| **[#64930：在 agents 总览统一发现本地与云端任务](https://github.com/openai/codex/pull/64930)** | 打开总览时刷新已连接后端任务，避免从本地会话进入时遗漏云端任务。 | 增强混合本地／云端工作流的任务可见性。 |
| **[#64923：记录 WebSocket 回退 HTTP 的原因](https://github.com/openai/codex/pull/64923)** | 在回退诊断信息中补充触发错误类型及可用的 HTTP 状态码。 | 帮助区分传输错误、服务响应与回退行为。 |
| **[#64893：拒绝 Windows 插件归档中的含冒号路径](https://github.com/openai/codex/pull/64893)** | 阻止 tar 条目利用嵌套盘符前缀将解压位置重定向至插件暂存目录之外，并增加 Windows 测试。 | 加固插件安装路径边界，具有安全相关价值。 |
| **[#64882：按视口大小调整转录布局缓存](https://github.com/openai/codex/pull/64882)** | 解决高终端窗口及分页测量可能超出固定 64 项缓存、导致可见文本重复布局的问题。 | 面向长对话和大终端优化 TUI 渲染开销。 |
| **[#64833：修复 unified exec 启动取消时的清理](https://github.com/openai/codex/pull/64833)** | 避免远程命令在早期退出宽限期被取消时绕过 exec server 的启动清理。 | 提升命令取消及遗留会话处理的一致性。 |

## 五、功能需求趋势

从可见样本看，今天的主线是**“让现有能力稳定完成任务”**，而不是新增模型或 IDE 集成。

1. **桌面端基础链路与配置一致性**  
   消息提交前即失败，是最直接的阻断点；跨平台相似的 Elastic 错误值得统一排查。参考：[#64916](https://github.com/openai/codex/issues/64916)、[#64911](https://github.com/openai/codex/issues/64911)。

2. **多项目、多设备的会话连续性**  
   标签页需求与 iOS 深链打开后显示“No tasks yet”的反馈，共同指向更低成本的任务切换和状态恢复。参考：[#64958](https://github.com/openai/codex/issues/64958)、[#64937](https://github.com/openai/codex/issues/64937)。

3. **权限与审批行为可预测**  
   用户希望信任设置、目录授权和显式批准能够一致生效，同时明确说明权限边界。参考：[#64946](https://github.com/openai/codex/issues/64946)、[#64943](https://github.com/openai/codex/issues/64943)、[#64931](https://github.com/openai/codex/issues/64931)。

4. **Computer Use 工具生命周期稳定**  
   需求不仅是“能够启动”，还包括已有会话中工具不会突然消失，以及打包运行时完整。参考：[#64944](https://github.com/openai/codex/issues/64944)、[#64908](https://github.com/openai/codex/issues/64908)。

5. **安全判断更准确、规则执行更可靠**  
   一方面有合法任务被拦截的报告，另一方面有 `AGENTS.md` 启动指令未被遵循的反馈。两者不是同一机制，但均体现开发者对可预测执行的要求。参考：[#64956](https://github.com/openai/codex/issues/64956)、[#64953](https://github.com/openai/codex/issues/64953)。

## 六、开发者关注点

- **优先解决“不能开始工作”的故障。** 配置校验失败、应用启动失败和进程通信断开，比界面体验问题更直接影响生产力。参考：[#64916](https://github.com/openai/codex/issues/64916)、[#64948](https://github.com/openai/codex/issues/64948)、[#64926](https://github.com/openai/codex/issues/64926)。
- **容量与连接错误需要更清晰的诊断。** 相同账号跨平台表现不同、短请求成功而长任务停滞，使用户难以判断是容量、网络还是客户端问题。参考：[#64961](https://github.com/openai/codex/issues/64961)、[#64921](https://github.com/openai/codex/issues/64921)。
- **GUI 与 CLI 的行为差异值得保留为排障线索。** 有报告称桌面 GUI 遇到 Elastic 错误而 CLI 正常，但这只是个案，不能视为通用替代方案。参考：[#64911](https://github.com/openai/codex/issues/64911)。
- **反馈质量比当前讨论量更有价值。** 今天多数 Issue 仅有 1–2 条评论；准确记录应用包版本、内置 CLI 版本、平台、发生时间和最小复现，有助于缩小定位范围。参考：[#64903](https://github.com/openai/codex/issues/64903)、[#64949](https://github.com/openai/codex/issues/64949)。

**后续观察重点：**Elastic 配置是否得到确认与修正、Windows MessagePort 重复报告是否被归并定位，以及上述 `CLOSED` PR 是否合并并进入具体版本。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-01

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本次提供的数据包含 2 个 Release、2 个 Issue、4 个 PR；以下全部列出，不补足至 10 条。部分 PR 时间标注为 11 月 30 日，仍按所提供的数据窗口纳入。

## 1. 今日速览

今日重点集中在工具调用结果的完整性：两项待合并修复分别针对 Shell 后台任务的初始输出缺失，以及 MCP 工具返回的 `structuredContent` 丢失或解析异常。社区新增反馈涉及发布工作流权限校验和扩展 Gallery 收录；新版 nightly 已发布，但与前一版使用相同提交短哈希，现有信息未显示新增代码变更。

## 2. 版本发布

### [v0.73.0-nightly.20261201.g60f8082b1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261201.g60f8082b1)

- **发布内容**：提供了与前一 nightly 的[对比链接](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1)，未列出独立功能说明。
- **更新判断**：与 `20261130` 版本均标记为 `g60f8082b1`，不能据此宣称存在新功能或修复。

### [v0.73.0-nightly.20261130.g60f8082b1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261130.g60f8082b1)

- 可见发布说明包含 v0.71.0 更新日志维护、nightly 版本号调整，以及一条 IDE CLI 命令引用相关的 core 修复。
- **信息限制**：该版本说明被截断，无法确认 IDE 修复的完整范围及其他变更。

## 3. 社区热点 Issues

本次仅有 2 条 Issue，均为 **OPEN / 待分诊**，尚未显示维护者确认结论。

### ① [#30560：补丁发布工作流缺少维护者权限校验](https://github.com/google-gemini/gemini-cli/issues/30560)

- **问题**：报告称，`release-patch-0-from-comment.yml` 通过 `issue_comment` 触发下游发布工作流时，没有验证评论者是否拥有仓库 write/maintain 权限。
- **为什么重要**：涉及发布自动化的权限边界，值得优先核查。当前摘要不足以判断下游是否另有保护措施，不能直接认定存在可利用漏洞。
- **社区反应**：1 条评论、0 个 👍；仍待分诊，尚无已确认的修复方案。

### ② [#30558：mCRM、mBooking 扩展未被 Gallery 收录](https://github.com/google-gemini/gemini-cli/issues/30558)

- **问题**：作者反馈，两个公开扩展在具备 topic、根目录 manifest 并完成验证后，仍未出现在 `extensions.json` 中。
- **为什么重要**：影响第三方扩展的可发现性，也反映出开发者对 Gallery 收录条件和排查路径的困惑。
- **社区反应**：1 条评论、0 个 👍；仍待分诊，现有数据未说明未收录的具体原因。

## 4. 重要 PR 进展

本次仅有 4 个 PR，**全部处于 OPEN 状态**；评论数未提供，不能据此判断讨论热度。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#30557：后台 Shell 返回有界初始输出与工具提示](https://github.com/google-gemini/gemini-cli/pull/30557) | 修复 Shell 命令转入后台后，`llmContent` 仅告知 PID、输出隐藏及快捷键，却未包含已捕获输出的问题；关联 [#30544](https://github.com/google-gemini/gemini-cli/issues/30544)。 | 让模型在后台任务启动后仍能获得必要上下文；有界输出也有助于控制上下文体积。 |
| [#30554：保留 MCP 工具结果中的 `structuredContent`](https://github.com/google-gemini/gemini-cli/pull/30554) | 在内容转换和展示处理中保留 MCP 2025-06-18 的结构化载荷，避免其被丢弃，或在省略 `content` 时发生解析错误。 | 改善结构化工具返回值的兼容性，减少有效数据在转换链路中丢失。 |
| [#30556：更新至 20261201 nightly 版本号](https://github.com/google-gemini/gemini-cli/pull/30556) | 自动更新版本为 `0.73.0-nightly.20261201.g60f8082b1`。 | 属于发布维护，不代表独立功能变更。 |
| [#30555：更新至 20261130 nightly 版本号](https://github.com/google-gemini/gemini-cli/pull/30555) | 自动更新版本为 `0.73.0-nightly.20261130.g60f8082b1`。 | 同为发布维护 PR；虽已列出对应 Release，数据中该 PR 仍标记为 OPEN。 |

## 5. 功能需求趋势

由于 Issue 样本仅有 2 条，以下是**方向性信号**，不宜解读为全社区的高频需求排名。

- **发布自动化的权限治理**：社区开始关注评论触发发布流程中的调用者身份检查，而不仅是流程能否运行。依据：[Issue #30560](https://github.com/google-gemini/gemini-cli/issues/30560)。
- **扩展生态的可发现性与收录透明度**：第三方开发者需要明确的 Gallery 收录标准，以及未收录时可操作的诊断路径。依据：[Issue #30558](https://github.com/google-gemini/gemini-cli/issues/30558)。

作为补充，PR 侧显示出**工具结果保真**这一工程方向：无论是 Shell 文本输出还是 MCP 结构化数据，都需要完整进入模型和展示链路。依据：[PR #30557](https://github.com/google-gemini/gemini-cli/pull/30557)、[PR #30554](https://github.com/google-gemini/gemini-cli/pull/30554)。

## 6. 开发者关注点

- **“工具执行了，但模型没拿到结果”**：后台 Shell 已捕获的输出未进入模型上下文，可能影响后续判断和任务衔接。关注 [PR #30557](https://github.com/google-gemini/gemini-cli/pull/30557)。
- **“协议有效数据不应在转换中丢失”**：MCP 的结构化结果以及缺省 `content` 的情况，需要被正确处理。关注 [PR #30554](https://github.com/google-gemini/gemini-cli/pull/30554)。
- **“扩展符合要求，为何仍不可见”**：Gallery 收录过程需要更清晰的反馈与排查机制。关注 [Issue #30558](https://github.com/google-gemini/gemini-cli/issues/30558)。
- **“发布入口是否有明确权限边界”**：评论触发的发布流程需要核实权限检查及下游防护。关注 [Issue #30560](https://github.com/google-gemini/gemini-cli/issues/30560)。

**后续观察重点**：两项 core 修复是否合并，以及发布权限问题的分诊结论。当前不应将这些待处理事项视为已随 nightly 发布解决。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-01**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 数据范围：所提供的过去 24 小时发布及更新记录。当前仅有 5 条 Issue、无 PR 更新，因此不补足至 10 条；Issue 中的问题均为用户报告，不代表已获官方确认。

## 1. 今日速览

GitHub Copilot CLI 发布 **v1.0.118-3**，默认采用更精简的工具调用记录展示，并新增 SDK 会话扩展筛选选项。社区反馈集中在 **Windows 兼容性与版本回归、非交互模式工具可用性，以及子代理可观测性**；5 条 Issue 均处于开放状态，讨论量尚低，暂无 PR 进展可供跟踪。

## 2. 版本发布

### [v1.0.118-3](https://github.com/github/copilot-cli/releases/tag/v1.0.118-3)

- **默认精简执行记录**：每轮工具调用折叠为一行；通过 `Ctrl+O` 在折叠、分组、详细视图间切换，也可使用 `/settings timelineExpansion` 设置展示方式。
  - **开发者价值**：减少长会话中的输出噪声，同时保留展开排查执行细节的入口。
- **SDK 会话扩展控制**：新增会话选项，可排除会话自身拥有的扩展，同时保留其他来源的扩展。
  - **开发者价值**：为 SDK 集成提供更细粒度的扩展加载控制。

**注意**：所提供的发布说明未提及下列 Issue 的修复，不能据此认定相关问题已解决。

## 3. 社区热点 Issues

本期共 5 条，全部列出；排序依据潜在工作流影响，而非社区热度。

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| **[#5621：Windows 插件 hooks 疑似版本回归](https://github.com/github/copilot-cli/issues/5621)** | 报告称 marketplace 插件的 `sessionStart`、`preToolUse`、`Stop` hooks 在 **1.0.112 可运行，1.0.114、1.0.115、1.0.117 不运行**。这可能使依赖生命周期钩子的上下文注入与自动化流程失效，版本对比为回归排查提供了线索。 | OPEN；0 评论、0 👍。尚无讨论支持其影响范围。 |
| **[#5620：非交互模式缺失 `edit` 工具](https://github.com/github/copilot-cli/issues/5620)** | 在 1.0.117 中，即使通过 `--available-tools` 显式允许 `edit`，用户报告模型请求仍只包含 `view`、`rg`、`glob`。若复现，将直接阻断脚本化任务中的文件修改能力。 | OPEN；0 评论、0 👍。暂无修复信息。 |
| **[#5623：Windows AppContainer 内 shell/git 访问被拒](https://github.com/github/copilot-cli/issues/5623)** | 用户在 Windows 11 的 AppContainer 沙箱中运行 1.0.117 时，遇到 `Access is denied. (os error 5)`，并将问题指向全局命名空间中的命名管道。对隔离式编码代理、受限执行环境的集成具有参考价值。 | OPEN；0 评论、0 👍。目前属于特定环境报告，不能泛化为普通 Windows 场景故障。 |
| **[#5622：子代理 OTel 用量与模型归属异常](https://github.com/github/copilot-cli/issues/5622)** | 报告称后台子代理在 `write_agent` 后，其 chat spans 丢失 `gen_ai.usage.*` 属性，并错误显示父代理模型名称。可能影响多代理系统的 token 用量统计、成本归因和链路分析。 | OPEN；1 评论、0 👍。是本期唯一有评论的条目，但讨论规模仍小。 |
| **[#5624：会话列表分隔条阻挡文本选择](https://github.com/github/copilot-cli/issues/5624)** | 会话列表展开时，选择正文最左侧字符会误触宽度调整分隔条。报告称此前可正常操作，反映终端 UI 拖拽与文本选择的交互冲突，影响复制输出等日常操作。 | OPEN；0 评论、0 👍。暂无更多用户确认。 |

## 4. 重要 PR 进展

所提供的过去 24 小时数据中，**没有更新的 PR**，因此暂无可分析的功能实现、修复提交或合并进展。这不代表仓库不存在其他进行中的 PR。

跟踪入口：[Pull Requests](https://github.com/github/copilot-cli/pulls)

## 5. 功能需求趋势

本期样本主要是缺陷反馈，以下属于从问题中归纳的能力诉求，而非已形成共识的功能投票：

- **Windows 与隔离环境可靠性**：插件 hooks 回归和 AppContainer 执行失败，体现出对跨版本兼容性、受限环境支持的需求。  
  关联：[插件 hooks](https://github.com/github/copilot-cli/issues/5621) · [AppContainer](https://github.com/github/copilot-cli/issues/5623)
- **自动化执行的一致性**：显式允许的工具需要真正进入模型工具目录，才能保障无人值守任务的可预测性。  
  关联：[非交互模式 `edit` 缺失](https://github.com/github/copilot-cli/issues/5620)
- **多代理可观测性完整度**：社区开始关注子代理级别的模型归属、用量指标及调用链连续性。  
  关联：[子代理 OTel 异常](https://github.com/github/copilot-cli/issues/5622)
- **终端交互效率**：默认精简记录有助于降低阅读负担，但面板布局仍需避免干扰文本选择。  
  关联：[精简记录发布](https://github.com/github/copilot-cli/releases/tag/v1.0.118-3) · [文本选择问题](https://github.com/github/copilot-cli/issues/5624)

## 6. 开发者关注点

1. **升级后的工作流稳定性**：插件 hooks 的跨版本差异提示，依赖插件自动化的团队应在升级前后验证关键生命周期事件。  
   [Issue #5621](https://github.com/github/copilot-cli/issues/5621)

2. **配置声明与实际执行是否一致**：非交互场景不能仅确认 `--available-tools` 参数，还需验证模型实际获得的工具集合。  
   [Issue #5620](https://github.com/github/copilot-cli/issues/5620)

3. **沙箱部署的兼容边界**：在 AppContainer 等受限环境部署前，应单独验证 shell、git 及进程间通信能力。  
   [Issue #5623](https://github.com/github/copilot-cli/issues/5623)

4. **监控数据是否可信**：使用多模型子代理做成本统计时，应检查后续 spans 的用量字段和模型名称，避免归因偏差。  
   [Issue #5622](https://github.com/github/copilot-cli/issues/5622)

**总体判断**：本期信号更偏向“已有能力的可靠性”，而非新功能扩张；但样本仅 5 条、互动量有限，尚不足以判断这些问题的普遍程度。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-01

## 1. 今日速览

今日社区讨论集中在 **工具调用可靠性、Agent 切换后的权限与工具状态，以及 ACP/TUI 的信息可见性**；部分反馈涉及静默失败、界面卡死和进程崩溃，值得优先排查。PR 侧重点是 Ollama 上下文识别、模型列表适配、AI 工具调用类型约束与底层性能优化，过去 24 小时无新 Release。

> **统计口径：**基于提供的 Issue、PR 展示列表筛选，不代表全部社区活动。`CLOSED` 不等于已修复或已合并；PR 评论数为 `undefined`，无法据此衡量讨论热度。

## 2. 社区热点 Issues

### 1. MCP 显示连接成功，但会话无法调用工具
**[#67415](https://github.com/anomalyco/opencode/issues/67415)｜已关闭｜9 条评论**

Windows 11、OpenCode 2.4.3 与 Unreal Engine MCP 集成中，服务显示已连接并发现 3 个工具，但会话调用时报 `Unknown tool`。这暴露了“连接成功”与“工具实际可用”之间的诊断缺口，也是展示列表中评论最多的问题；已关闭，但摘要未说明解决方式。

### 2. 切换 Agent 后工具静默消失
**[#67388](https://github.com/anomalyco/opencode/issues/67388)｜开放｜4 条评论**

用户报告会话中切换 Agent 后，原有 `shell/write/edit` 工具被移除，模型仍继续调用，却没有结果、错误或日志。虽然标记为功能需求，本质上关系到会话状态一致性与故障可观测性，是自动化工作流的重要风险点。

### 3. Code Mode 脱敏误改 Slack 时间戳
**[#67486](https://github.com/anomalyco/opencode/issues/67486)｜开放、待分诊｜3 条评论**

Slack 时间戳字面量在执行前被替换为 `[PHONE]`，导致线程读取及草稿操作失败。该反馈提示：隐私脱敏如果直接改写可执行代码，可能破坏业务参数；报告者称运行时推导时间戳可绕开问题，但这不等于正式修复。

### 4. TUI 权限弹窗不展示插件提供的说明
**[#67437](https://github.com/anomalyco/opencode/issues/67437)｜开放、模拟复现｜3 条评论**

插件通过 `permission.evaluate` 设置的 `event.message` 已进入服务端权限请求，却没有在 TUI 中显示。用户因此可能在缺少上下文时批准操作，影响权限审批质量与插件扩展能力。

### 5. OpenAI 兼容流异常导致整步工具调用丢弃
**[#67471](https://github.com/anomalyco/opencode/issues/67471)｜开放｜2 条评论**

当兼容服务在 `finish_reason` 之后继续发送并行工具调用时，OpenCode 会使整步失败，连此前已完整接收的工具调用也一并丢弃。问题兼具上游协议兼容与客户端容错价值，值得兼容 API 服务使用者关注。

### 6. MCP 事件唤醒的回合在 ACP 客户端不可见
**[#67465](https://github.com/anomalyco/opencode/issues/67465)｜开放、模拟复现｜2 条评论**

MCP 长任务完成事件能够唤醒 Agent，但被唤醒的回合没有发出 `session/update`。这可能造成后端继续执行、IDE 端却看不到进展的状态分裂，直接影响事件驱动自动化与 ACP 集成。

### 7. 插件监听焦点事件可能触发 TUI 卡死
**[#67418](https://github.com/anomalyco/opencode/issues/67418)｜开放、模拟复现｜2 条评论**

特定 `focused_editor` 监听器读写 Solid signal 的组合，被报告可导致 CPU 占满、内存持续增长。其重要性不在评论数量，而在于插件事件与响应式计算之间可能存在稳定性边界问题。

### 8. macOS 粘贴图片可能令 TUI 崩溃
**[#67489](https://github.com/anomalyco/opencode/issues/67489)｜开放｜1 条评论**

报告指向原生剪贴板读取函数 `ot_clipboard_macos_read`，在解析 TIFF 图片时触发 `SIGBUS`。虽然讨论仍少，但故障会直接终止进程，使用多模态输入的 macOS 开发者应关注后续复现和修复。

### 9. 图片密集会话引发服务端内存膨胀
**[#67500](https://github.com/anomalyco/opencode/issues/67500)｜已关闭｜1 条评论**

报告称，打开约 47MB 的图片密集会话后，服务 RSS 增长至约 5GB，并出现服务停顿。反馈环境为 **2.1.4**，不能直接视作当前版本普遍问题，但它提示了消息全量加载、JSON/base64 处理的性能风险；关闭原因未知。

### 10. 删除创建会话后，自动化任务静默暂停
**[#67492](https://github.com/anomalyco/opencode/issues/67492)｜开放｜1 条评论**

自动化依赖其创建会话；该会话删除后，后续运行失败并自动暂停，用户缺少通知，也没有受支持的重新绑定路径。问题体现了自动化生命周期与聊天会话耦合过紧，以及恢复能力不足。

## 3. 重要 PR 进展

以下为拟议改动或关闭状态记录，**不代表已进入发布版本**。

| PR | 状态 | 主要内容与价值 |
|---|---|---|
| [#67502](https://github.com/anomalyco/opencode/pull/67502) | 开放 | **减少远程文件访问开销**：复用已解析的环境信息，跳过远程工作目录内多余的 `stat` RPC，并简化环境、工作区内部实现。 |
| [#67501](https://github.com/anomalyco/opencode/pull/67501) | 开放 | **简化运行时基础设施**：调整 workerd SDK host、Durable Object SQLite adapter 和构建 externals；摘要声明保持公共 SDK 入口向后兼容。 |
| [#67482](https://github.com/anomalyco/opencode/pull/67482) | 开放 | **修正 Ollama 上下文上限识别**：使用 Modelfile 的 `num_ctx`，避免直接将模型训练时的最大上下文视为运行配置。 |
| [#67485](https://github.com/anomalyco/opencode/pull/67485) | 开放 | **进一步适配 Ollama 实际加载窗口**：拟使用模型加载时的上下文窗口；依赖 #67482，属于叠加提交。 |
| [#67483](https://github.com/anomalyco/opencode/pull/67483) | 开放 | **保持 Code Mode 更新与目录选择一致**：避免更新阶段生成未被存储目录选中的签名，并处理超大固定条目可能被遗漏的问题。 |
| [#67479](https://github.com/anomalyco/opencode/pull/67479) | 开放 | **强化 ToolChoice 类型约束**：改为带标签联合类型，避免强制选工具时缺少名称，也防止名为 `auto`、`none` 的工具被误判成模式。 |
| [#67474](https://github.com/anomalyco/opencode/pull/67474) | 开放 | **清理结构化回答旁未获响应的工具调用**：处理 `ai.loop` 因隐藏 answer 工具结束时的调用残留，改善消息序列一致性。 |
| [#67476](https://github.com/anomalyco/opencode/pull/67476) | 开放、待合规检查 | **抑制 Windows 控制台闪窗**：让后代进程继承隐藏控制台，覆盖仅隐藏直接子进程仍无法解决的闪窗场景。 |
| [#67469](https://github.com/anomalyco/opencode/pull/67469) | 开放 | **按 ChatGPT 套餐账户适配模型与速度选项**：拟以账户返回的模型列表作为可用能力依据，减少固定配置与实际账户权限不一致。 |
| [#67470](https://github.com/anomalyco/opencode/pull/67470) | 已关闭 | **修正 Code Mode 精确搜索偏移行为**：针对 `offset > 0` 时已找到精确工具却返回空结果的问题。数据未提供是否合并的信息。 |

## 4. 功能需求趋势

### ① IDE 与后台任务需要完整的事件反馈
社区不仅希望任务能够执行，也希望 IDE 能观察到启动、后台运行、唤醒和完成等状态。ACP 后台 shell 生命周期通知需求，与 MCP 唤醒回合不可见的问题形成呼应。  
参考：[后台 shell 结构化通知 #67491](https://github.com/anomalyco/opencode/issues/67491)、[MCP 唤醒更新缺失 #67465](https://github.com/anomalyco/opencode/issues/67465)。

### ② 自动化需要轻量启动、独立生命周期与恢复能力
一次性 `opencode run` 被报告会继承完整 MCP/插件配置，带来进程开销；自动化任务则需要摆脱对创建会话的脆弱依赖。需求方向正从“能运行”转向“可规模化、可恢复”。  
参考：[最小化单次运行模式 #67389](https://github.com/anomalyco/opencode/issues/67389)、[自动化重新绑定与恢复 #67492](https://github.com/anomalyco/opencode/issues/67492)。

### ③ 权限审批强调信息完整与键盘可操作性
权限提示不仅要显示，还要让用户读懂原因、检查完整 diff。插件说明缺失与 diff 无法键盘滚动，说明审批体验仍有关键缺口。  
参考：[权限说明展示 #67437](https://github.com/anomalyco/opencode/issues/67437)、[权限 diff 键盘滚动 #67490](https://github.com/anomalyco/opencode/issues/67490)。

### ④ 桌面端更需要 IDE 式导航与一致的响应体验
需求涵盖定位当前文件、完整展示文本与工具调用，以及缩小桌面端与 TUI 的响应差异。  
参考：[侧栏定位当前文件 #67444](https://github.com/anomalyco/opencode/issues/67444)、[混合消息文本缺失 #67423](https://github.com/anomalyco/opencode/issues/67423)、[桌面流式响应滞后 #67487](https://github.com/anomalyco/opencode/issues/67487)。

### ⑤ 网络与通知配置需要更高可控性
代理设置和额外通知中继的需求，反映出用户希望工具适应不同网络条件及移动端通知架构。  
参考：[代理设置 #67495](https://github.com/anomalyco/opencode/issues/67495)、[自定义通知中继 #67493](https://github.com/anomalyco/opencode/issues/67493)。

## 5. 开发者关注点

- **优先消除“静默失败”。** 工具消失、任务暂停、ACP 无更新，比明确报错更难定位；需要可追踪日志、状态事件和用户通知。[#67388](https://github.com/anomalyco/opencode/issues/67388) · [#67492](https://github.com/anomalyco/opencode/issues/67492)
- **验证模式与权限边界，而不只检查界面状态。** 用户分别报告无法从 Plan 切到 Build，以及切回 Plan 后仍写文件；相关 Issue 虽已关闭，摘要不足以确认处理结果。[#67453](https://github.com/anomalyco/opencode/issues/67453) · [#67438](https://github.com/anomalyco/opencode/issues/67438)
- **插件和多模态输入需要更强隔离。** 插件响应式事件可拖垮 TUI，原生图片读取可终止进程，都是扩展能力中的高影响故障点。[#67418](https://github.com/anomalyco/opencode/issues/67418) · [#67489](https://github.com/anomalyco/opencode/issues/67489)
- **恢复逻辑必须尊重用户生命周期操作。** 已归档会话被报告会在服务重启恢复时重新运行，应重点核验归档状态与恢复调度的边界。[#67372](https://github.com/anomalyco/opencode/issues/67372)

**分析结论：**今日最值得关注的不是单一新功能，而是工具执行、状态同步和故障反馈之间的一致性。对依赖 MCP、ACP 或无人值守自动化的开发者，建议优先回归测试 Agent 切换、事件唤醒、权限审批和会话删除等状态转换场景。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-01

## 今日速览

今日动态集中在**会话可靠性、终端交互和跨平台兼容性**：上下文压缩、OAuth 重试、Windows 命令执行等问题持续受到关注，输入框按键与文件补全已有对应修复 PR。功能演进方面，MCP 配置 Schema 和 codemode 迁移至 djs 值得跟踪；另有用户提交 Windows 下 `cross-spawn` 命令注入风险报告，建议优先核查依赖。

**数据概览：**提供的数据包含 26 条 Issue（4 条开放、22 条关闭）、18 条 PR（5 条开放、13 条关闭），无新版本发布。

> **阅读说明：**数据来源标注为 `badlogic/pi-mono`，但条目均指向 `earendil-works/pi`，下文按条目仓库生成链接。`CLOSED` 仅表示已关闭，不能据此认定 Issue 已修复或 PR 已合并；PR 评论数缺失，不据此判断讨论热度。

## 社区热点 Issues

本批 Issue 的讨论量较低，均无 👍。以下主要按影响范围、风险与技术价值筛选，而非按互动热度排序。

| Issue | 核心问题与重要性 | 社区反应及状态 |
|---|---|---|
| **[安全依赖升级 #12722](https://github.com/earendil-works/pi/issues/12722)** | 报告称 `cross-spawn` 7.0.x 涉及 Windows 批处理命令注入，关联 `GHSA-ghv9-86vm-4v8m`，请求升级至 7.1.x。若确认受影响，应优先处理。 | 已关闭，1 条评论；数据未提供漏洞核验或升级结果。 |
| **[切换模型后压缩判断沿用旧用量 #12723](https://github.com/earendil-works/pi/issues/12723)** | 用户切换至 1M 上下文模型后遭请求拒绝，此前界面却显示约 44% 使用率。暴露出跨模型切换时，用量状态与真实上下文容量不一致的风险。 | 已关闭，1 条评论；未提供修复结论。 |
| **[压缩摘要本身超出上下文 #12686](https://github.com/earendil-works/pi/issues/12686)** | 输入估算偏低导致自动压缩请求返回 400，随后新提示反复失败。压缩作为长会话恢复机制，其失败可能直接阻塞工作流。 | 已关闭，1 条评论；尚不能确认恢复策略是否完善。 |
| **[输入弹窗与 `/tree` 丢失部分字符 #12727](https://github.com/earendil-works/pi/issues/12727)** | 在启用 `modifyOtherKeys` 等协议的终端中，大写字母及部分符号可在主编辑器输入，却在弹窗和搜索框中丢失，影响常用终端环境。 | 开放，1 条评论；已有对应修复 [PR #12728](https://github.com/earendil-works/pi/pull/12728)。 |
| **[OAuth 重试出现 State mismatch #12724](https://github.com/earendil-works/pi/issues/12724)** | 固定回调端口的登录流程可能因残留浏览器连接，在同一进程重试时失败，涉及多个登录提供商。 | 开放，0 条评论；已有对应修复 [PR #12725](https://github.com/earendil-works/pi/pull/12725)。 |
| **[扩展使用相对 `.js` 导入加载约慢 6 倍 #12690](https://github.com/earendil-works/pi/issues/12690)** | 报告指出，NodeNext 风格导入触发 jiti 多次失败解析后才回退至 `.ts`，放大扩展启动成本。对 TypeScript 扩展作者尤其相关。 | 开放，1 条评论；性能倍数来自报告者测试。 |
| **[MCP 会话级禁用设置被重注册覆盖 #12713](https://github.com/earendil-works/pi/issues/12713)** | 扩展因 OAuth token 更新而重注册服务器时，可能覆盖用户在 `/mcp` 中的禁用选择，反映动态配置与用户会话状态的优先级冲突。 | 已关闭，1 条评论；未提供最终处理方式。 |
| **[代理返回空 thinking 块触发 Anthropic 400 #12718](https://github.com/earendil-works/pi/issues/12718)** | 第三方代理保留签名但清空 thinking 文本，历史消息转换仍原样发送，导致下一轮请求失败。体现兼容代理场景下的消息规范化需求。 | 已关闭，1 条评论；未提供验证结果。 |
| **[Windows Git Bash 长命令被截断 #12704](https://github.com/earendil-works/pi/issues/12704)** | env daemon 使用 `bash -c` 传递超过约 8 KB 的命令时可能只执行一部分，且退出码仍为成功，对自动化任务具有隐蔽风险。 | 已关闭，0 条评论；对应 [PR #12707](https://github.com/earendil-works/pi/pull/12707) 也已关闭，合并状态未知。 |
| **[OpenCode Go 模型目录漂移 #12717](https://github.com/earendil-works/pi/issues/12717)** | Pi 模型目录落后于上游，且报告称刷新目录也无法移除旧模型。问题不仅是更新频率，还涉及目录删除与同步语义。 | 已关闭，2 条评论，是本批互动相对较多的条目之一。 |

## 重要 PR 进展

### 开放中：近期值得跟踪

1. **[PR #12728：补齐输入框与 `/tree` 的可打印按键解码](https://github.com/earendil-works/pi/pull/12728)**  
   将已有的 `decodePrintableKey()` 处理覆盖到遗漏的输入路径，修复 shifted/CSI-u 字符在主编辑器之外无法输入的问题。

2. **[PR #12725：关闭 OAuth 回调服务器残留连接](https://github.com/earendil-works/pi/pull/12725)**  
   针对浏览器预连接 socket 未随服务器关闭而释放的问题进行清理，避免后续登录请求被旧回调状态干扰。

3. **[PR #12720：为 `fd` 文件补全查询添加 `--`](https://github.com/earendil-works/pi/pull/12720)**  
   防止 `@-test`、`@src/-config` 等查询被解释为命令行选项，修复以连字符开头的文件名或后缀无法补全的问题。

4. **[PR #12706：发布 `mcp.json` JSON Schema](https://github.com/earendil-works/pi/pull/12706)**  
   拟提供 `https://pi.dev/schemas/mcp.schema.json`，并导出共享配置 Schema，为编辑器补全、配置校验及工具集成提供基础。

5. **[PR #12694：codemode 从 QuickJS 迁移至 djs](https://github.com/earendil-works/pi/pull/12694)**  
   目标包括保存等待工具调用中的脚本状态、对长时间内建调用实施 CPU 预算，以及简化 WASM 分发。其价值在于增强执行可恢复性与资源约束能力。

### 已关闭：需进一步确认合并与发布状态

6. **[PR #12707：通过环境变量传递 Windows Bash 命令](https://github.com/earendil-works/pi/pull/12707)**  
   避开 `bash -c <command>` 路径中的长参数截断及换行拆分问题，针对 Windows 远端执行可靠性提出修复。

7. **[PR #12701：终端断开时清理会话并解释退出原因](https://github.com/earendil-works/pi/pull/12701)**  
   改善直接 `process.exit(129)` 跳过清理的行为，关注中断轮次保存、扩展关闭通知及子代理生命周期。

8. **[PR #12708：修复并发 `prompt()` 启动竞争](https://github.com/earendil-works/pi/pull/12708)**  
   处理两个提示在同一事件循环周期进入空闲会话时同时启动运行的问题，让后到提示能够按预期进入已有运行的队列。

9. **[PR #12685：新增 `FileSystem.flushDir` 持久化能力](https://github.com/earendil-works/pi/pull/12685)**  
   为目录项提供显式刷盘机制，提升新文件及重命名操作在断电后的持久性。摘要明确指出这是 **Durable 接口的破坏性变更**，相关实现方需关注迁移。

10. **[PR #12689：保留 URL-safe Base64 的 Google thinking 签名](https://github.com/earendil-works/pi/pull/12689)**  
    修复历史回放时仅接受标准 Base64、误丢包含 `-` 和 `_` 的签名问题，改善 Gemini 兼容服务的多轮消息兼容性。

## 功能需求趋势

- **模型接入从“增加提供商”走向“同步目录与支持新类型”。**  
  社区既请求新增 [Verda Inference #12692](https://github.com/earendil-works/pi/issues/12692)，也关注 [Baseten decision models #12712](https://github.com/earendil-works/pi/issues/12712) 与 [OpenCode Go 决策模型 #12698](https://github.com/earendil-works/pi/issues/12698)。模型类型和目录生命周期成为新的集成重点。

- **扩展 API 需要更深的界面控制能力。**  
  [TUI 可扩展性 RFC #12699](https://github.com/earendil-works/pi/issues/12699) 与 [全文转录读取、选择 API #12710](https://github.com/earendil-works/pi/issues/12710) 都指向减少对内部实现的依赖，让扩展通过稳定接口组合界面和操作文本。

- **性能优化覆盖网络链路与扩展加载。**  
  [请求体 gzip #12687](https://github.com/earendil-works/pi/issues/12687)、[HTTP keep-alive 调整 #12695](https://github.com/earendil-works/pi/issues/12695) 和 [扩展解析性能 #12690](https://github.com/earendil-works/pi/issues/12690) 表明，用户关注的不只是模型响应速度，也包括上传、连接复用和启动成本。

- **本地推理与隔离执行强调低配置门槛。**  
  [自动检测 GPU 并启动 llama server #12711](https://github.com/earendil-works/pi/issues/12711) 和 [Windows OpenShell 沙箱支持 #12715](https://github.com/earendil-works/pi/issues/12715) 反映出对自动部署、权限控制和跨平台运行的一体化诉求。

## 开发者关注点

1. **长会话必须具备可靠的恢复路径。**  
   模型切换后的用量失真、压缩请求超限，以及[同一片段重复压缩 #12716](https://github.com/earendil-works/pi/issues/12716)，共同指向估算准确性、并发保护和失败恢复三个薄弱点。

2. **用户配置的作用域与优先级需要稳定、可预测。**  
   [MCP 禁用状态被覆盖 #12713](https://github.com/earendil-works/pi/issues/12713) 和 [`autoload: false` 引发额外克隆 #12714](https://github.com/earendil-works/pi/issues/12714) 都显示，过滤配置、安装配置和运行状态之间的边界仍会造成意外行为。

3. **平台差异会直接影响工具执行正确性。**  
   Windows 的[反斜杠转义 #12709](https://github.com/earendil-works/pi/issues/12709)、[长命令截断 #12704](https://github.com/earendil-works/pi/issues/12704)，以及 macOS 的[文件读取权限预检查 #12696](https://github.com/earendil-works/pi/issues/12696)，说明跨平台验证需覆盖真实 shell 与权限环境。

4. **消息历史回放是多模型兼容性的关键边界。**  
   [空 thinking 块 #12718](https://github.com/earendil-works/pi/issues/12718) 与[会话中关闭 thinking 后签名失效 #12703](https://github.com/earendil-works/pi/issues/12703) 表明，单轮请求可用并不代表多轮状态转换可靠。

5. **终端体验要求输入一致、重绘克制。**  
   除[弹窗按键丢失 #12727](https://github.com/earendil-works/pi/issues/12727) 外，[`ctrl+o` 全量重绘清除滚动历史并重传图片 #12693](https://github.com/earendil-works/pi/issues/12693) 也影响日常交互，尤其是长转录与图像场景。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-01** ｜ **仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 数据口径：所提供的近 24 小时数据包含 36 条更新 Issues、50 条更新 PR，正文基于展示的 30 条 Issues 和 20 条 PR 分析。PR 评论数缺失，不作热度排名；`CLOSED` 不等于已合并或已修复。

## 1. 今日速览

今日开发主线集中在 **Managed Agent 的外部 Workspace、多轮会话及 pull-only 运行可靠性**，相关修复、恢复机制与验收测试密集推进。Web Shell 则围绕子任务停止、会话迁移和大附件上下文管理改善日常体验。与此同时，CI 故障、Shell 授权边界、MCP 工具继承和终端渲染回归仍值得重点关注。

## 2. 版本发布

### [v0.29.1-nightly.20261201.1948bd1f](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.1948bd1f)

- **可见更新**：调整旧版 transcript renderer 的 CI 下载路径，使用代理、npm registry 镜像及经过校验的缓存，重点改善构建依赖获取的可靠性。
- **发布状态需核验**：同一版本曾触发发布失败报告，失败任务为 `quality`；对应 [Issue #18823](https://github.com/QwenLM/qwen-code/issues/18823) 已关闭，但摘要未说明关闭原因，不能仅据此确认发布流水线完全恢复。

*注：提供的 Release notes 已截断，以上不代表完整变更清单。*

## 3. 社区热点 Issues

以下按影响与技术价值筛选；评论数反映当前讨论量，不代表问题已得到独立验证。

| Issue | 核心问题与重要性 | 社区反应与状态 |
|---|---|---|
| [#18781 Managed Agent 主分支 CI 失败](https://github.com/QwenLM/qwen-code/issues/18781) | 涉及会话恢复、持久化 journal 等测试，影响对主分支可靠性的判断。 | **11 条评论，OPEN**，是展示数据中讨论最多的 Issue，仍待分诊。 |
| [#18826 外部 Shell 多轮会话受阻](https://github.com/QwenLM/qwen-code/issues/18826) | Hosted Harness 能力校验及后续轮次执行存在缺陷，阻塞真实外部 Runtime 的端到端使用。 | **2 条评论，P1、OPEN**；已有对应修复 PR #18829，但 Issue 尚未关闭。 |
| [#18752 “Always allow” 保存过宽解释器规则](https://github.com/QwenLM/qwen-code/issues/18752) | `curl … \| sh` 可能生成裸 `Bash(sh)` 规则，随后匹配其他 `sh <script>`，存在授权范围扩大风险。 | **3 条评论，P2、OPEN**；安全敏感度高，值得优先核查。 |
| [#18793 同租户并发 Session 导致 MySQL 死锁](https://github.com/QwenLM/qwen-code/issues/18793) | 多会话同时处理用户消息时发生 InnoDB 死锁，且直接暴露为失败而非重试，影响服务端并发稳定性。 | **2 条评论，P2、OPEN**；报告给出了 MySQL 8.4 下四个并发 Session 的场景。 |
| [#18795 Agent-Team 队友未获得 MCP 工具](https://github.com/QwenLM/qwen-code/issues/18795) | 进程内 teammate 未继承 agent 定义或会话级 MCP 配置，导致多 Agent 分工无法调用所需外部工具。 | **3 条评论，P2、OPEN**；属于功能链路缺失，而非单纯交互问题。 |
| [#18770 Shell 首段非 UTF-8 输出锁定解码器](https://github.com/QwenLM/qwen-code/issues/18770) | 编码由首个输出块决定后被锁定，可能破坏后续正常 UTF-8 输出，影响日志读取与工具结果理解。 | **3 条评论，P2、OPEN**；报告覆盖多个 UTF-8 locale 平台。 |
| [#18769 v0.29.x 终端重复行与空行](https://github.com/QwenLM/qwen-code/issues/18769) | 工具调用附近出现重复行及多余空行，但会话历史正常，线索指向渲染层回归。 | **3 条评论，P2、OPEN**；对终端可读性和用户信任有直接影响。 |
| [#18782 Windows JetBrains ACP 图片丢失](https://github.com/QwenLM/qwen-code/issues/18782) | 用户上传的图片未传到模型，且 IDE 与 CLI 均未报告异常，形成静默的多模态能力缺失。 | **2 条评论，P2、OPEN**；需要跨 IDE、ACP 与模型请求链路排查。 |
| [#18821 Web Shell 子任务面板增加停止按钮](https://github.com/QwenLM/qwen-code/issues/18821) | 希望在固定可见的位置取消正在执行的子会话，提高长任务和等待输入场景的可控性。 | **2 条评论，P2、OPEN**；已标记 `ready-for-agent`，并出现对应 PR #18832。 |
| [#18842 定时任务支持多个 Channel 投递目标](https://github.com/QwenLM/qwen-code/issues/18842) | 一次定时运行后向多个已配置 Channel 分发相同结果，扩展后台自动化的通知能力。 | **2 条评论，P2、OPEN**；目前为功能提案，尚不能视为已支持。 |

## 4. 重要 PR 进展

以下 10 项中，除明确标注外均为 **OPEN**，不代表已进入发布版本。

1. **[#18829 外部 Shell 能力准入与多轮所有权修复](https://github.com/QwenLM/qwen-code/pull/18829)** — **CLOSED**  
   针对外部 foreground-Shell 的能力解析、后续轮次与 drained shutdown 补齐执行链路，对应 Issue #18826。数据未提供合并标记，仍需核验最终落地状态。

2. **[#18847 外部扩展 Worker 支持固定 Agent 定义与 MCP 关闭恢复](https://github.com/QwenLM/qwen-code/pull/18847)**  
   覆盖预注册 Agent 定义、共享 Workspace 隔离及 MCP 关闭恢复，面向携带 skills、extensions 和 MCP servers 的宿主集成场景。

3. **[#18850 收紧外部所有权检查并统一锁顺序](https://github.com/QwenLM/qwen-code/pull/18850)**  
   继续修正 #18829 引入的外部 Workspace 存储所有权检查，限制历史 Turn 确认条件，并扩展回归测试。

4. **[#18845 pull-only 模式支持会话生命周期 claim](https://github.com/QwenLM/qwen-code/pull/18845)**  
   在没有活跃 pull holder 时，让关闭、归档、删除操作记录 claim 需求并等待处理，避免直接失败。

5. **[#18839 缩短 pull holder 停滞或排空后的恢复时间](https://github.com/QwenLM/qwen-code/pull/18839)** — **草稿**  
   推进 zero-Push 设计的恢复机制。作者明确表示真实进程诊断仍在进行，当前不宜视为已完成验证。

6. **[#18837 暴露 Harness claim 需求指标](https://github.com/QwenLM/qwen-code/pull/18837)**  
   以 gauge 指标报告等待 Hosted Harness 领取的 Session 需求，为部署端容量判断和 Pod 扩缩容提供依据。

7. **[#18851 Spring Boot 消费端验收示例与 E2E 套件](https://github.com/QwenLM/qwen-code/pull/18851)**  
   新增独立 starter 消费示例、Docker Compose 端到端验证及中英文设计文档，降低服务端集成与验收成本。

8. **[#18832 Web Shell 子会话任务停止控制](https://github.com/QwenLM/qwen-code/pull/18832)**  
   对应 Issue #18821，在运行中或等待输入的子任务面板提供 Stop 按钮，复用现有取消 API，无需新增 daemon 路由。

9. **[#18835 从会话菜单迁移到其他 Workspace](https://github.com/QwenLM/qwen-code/pull/18835)**  
   在侧边栏和触屏操作菜单加入 “Move to workspace…”，支持选择其他可信本地 Workspace，改善多项目会话整理体验。

10. **[#18848 超预算文本附件改为文件引用](https://github.com/QwenLM/qwen-code/pull/18848)**  
    当完整附件超出模型上下文预算时，发送简短文件引用，让 Agent 按需读取原文范围；压缩历史后仍能容纳的附件继续内联。

## 5. 功能需求趋势

- **多 Agent 协作需要“可见、可停、工具齐全”**  
  用户不仅希望启动远程 Agent，也希望统一查看远程任务状态、随时停止子任务，并确保 teammate 正确继承 MCP 工具。相关：[远程会话指示器 #18776](https://github.com/QwenLM/qwen-code/issues/18776)、[停止按钮 #18821](https://github.com/QwenLM/qwen-code/issues/18821)、[MCP 继承 #18795](https://github.com/QwenLM/qwen-code/issues/18795)。

- **嵌入式服务端集成走向可运营化**  
  关注点延伸至外部 Workspace 预热、持久化生命周期、并发可靠性及恢复能力。相关：[无会话预热 #18759](https://github.com/QwenLM/qwen-code/issues/18759)、[外部扩展执行缺口 #18833](https://github.com/QwenLM/qwen-code/issues/18833)。

- **后台自动化强调结果分发能力**  
  定时任务需求开始从“能运行”转向“能将结果送达多个目标”。相关：[多 Channel 投递 #18842](https://github.com/QwenLM/qwen-code/issues/18842)。

- **上下文成本控制需要独立配置**  
  本地模型用户希望压缩任务具有独立 reasoning budget，并尽量保留前缀缓存复用，而非完全沿用主编码模型配置。相关：[压缩推理预算 #18802](https://github.com/QwenLM/qwen-code/issues/18802)。

- **IDE 集成更关注能力完整性**  
  图片附件和结构化问答选项是否完整穿透 ACP，正在成为实际使用门槛。相关：[Windows 图片传递 #18782](https://github.com/QwenLM/qwen-code/issues/18782)、[JetBrains 问答选项渲染 #18794](https://github.com/QwenLM/qwen-code/issues/18794，已关闭，原因未提供)。

## 6. 开发者关注点

1. **先保证生命周期与数据一致性，再扩展执行模式。**  
   多轮所有权、journal 恢复和数据库死锁集中出现，说明真实并发与异常恢复仍是 Managed Agent 的核心验证面。参见 [#18826](https://github.com/QwenLM/qwen-code/issues/18826)、[#18793](https://github.com/QwenLM/qwen-code/issues/18793)、[#18781](https://github.com/QwenLM/qwen-code/issues/18781)。

2. **权限提示必须与实际授权范围一致。**  
   “始终允许”若产生超出用户直觉的解释器规则，会削弱审批机制的安全边界。参见 [#18752](https://github.com/QwenLM/qwen-code/issues/18752)。

3. **工具结果的准确呈现与执行成功同样重要。**  
   编码污染、终端重复行，以及中文紧邻 URL 时的错误链接解析，都会增加调试成本。参见 [#18770](https://github.com/QwenLM/qwen-code/issues/18770)、[#18769](https://github.com/QwenLM/qwen-code/issues/18769)、[#18841](https://github.com/QwenLM/qwen-code/issues/18841)。

4. **CI 需要区分真实回归与测试不稳定。**  
   进程清理、超时和 zombie-process 覆盖持续受到关注；现有巡检描述也明确要求先判断确定性失败，避免将真实缺陷当作 flaky test 处理。参见 [#18805](https://github.com/QwenLM/qwen-code/issues/18805)、[#18840](https://github.com/QwenLM/qwen-code/issues/18840)。

**总体判断：** 今天的核心信号不是单一新功能发布，而是 Qwen Code 在向更复杂的多 Agent、外部执行与后台自动化场景推进时，集中补齐可靠性、可观测性和用户控制能力。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-01**

> **数据说明**：本次数据标注来源为 `Hmbown/DeepSeek-TUI`，但条目链接均指向 `codewhale-hq/Codewhale`，以下按所提供条目分析。仅提供 2 条 Issue，因此不补足为 10 条；PR 共 50 条，仅展示其中 20 条。PR 的 `CLOSED` 状态不等于已合并，评论数 `undefined` 也不视为零。

## 1. 今日速览

今日提供的 PR 样本以稳定性和交互细节修复为主，集中在聊天桥接、Fleet 事件流 SDK，以及 TUI 模型搜索的粘贴支持。安全巡检因缺少专用令牌、接口返回 403，无法确认告警情况；仓库健康摘要还将 `main` 分支持续出现的 Rust 失败列为优先处理事项。过去 24 小时无新版本发布。

## 2. 社区热点 Issues

仅有以下 **2 条 Issue** 可供分析，且均由机器人提交，暂未见人工讨论。

| Issue | 重要性与影响 | 社区反应 |
|---|---|---|
| [#7626 安全巡检无法读取告警清单](https://github.com/codewhale-hq/Codewhale/issues/7626) | `GITHUB_CODEWHALE_SECURITY_PAT` 未配置，默认集成令牌访问两个告警端点均返回 HTTP 403。**当前应判断为安全状态未知，而非没有漏洞**；需要恢复告警可见性。 | OPEN，0 评论、0 👍，暂无人工反馈。 |
| [#7583 仓库健康周报](https://github.com/codewhale-hq/Codewhale/issues/7583) | 覆盖 11 月 23—30 日，首要建议是修复 `main` 上持续存在的 Rust 失败，值得维护者优先核查。该巡检为只读运行，未修改分支或提交代码。 | OPEN，0 评论、0 👍。所给更新时间为 11 月 30 日，与“过去 24 小时更新”口径存在边界差异。 |

## 3. 重要 PR 进展

以下选取 **10 个 PR**，兼顾会话一致性、SDK 可靠性和用户交互。修复内容均来自 PR 摘要，是否已合并、发布仍需进一步核实。

| PR | 状态 | 功能或修复内容及价值 |
|---|---|---|
| [#7617 修复状态目录迁移后的子代理存储切换](https://github.com/codewhale-hq/Codewhale/pull/7617) | OPEN | 针对用户通过链接迁移状态根目录后，子代理存储切换失败、会话切换中止及 UI/Engine 会话不一致的问题。对自定义状态目录用户尤为重要。 |
| [#7631 支持取消空闲中的 Fleet 事件流](https://github.com/codewhale-hq/Codewhale/pull/7631) | CLOSED | 为 `fleetEvents` 增加可选 `AbortSignal`，使调用方等待事件时也能主动取消请求，改善长连接的生命周期管理。 |
| [#7622 修复 Fleet 事件路径的参数合并](https://github.com/codewhale-hq/Codewhale/pull/7622) | CLOSED | 显式选项覆盖路径中已有的 `after`、`limit`，保留其他查询参数，避免重复参数造成请求歧义。 |
| [#7619 修复 SSE 分隔符跨传输块时的帧大小判定](https://github.com/codewhale-hq/Codewhale/pull/7619) | CLOSED | 避免事件末尾空行被拆分传输时，合法事件被误判超限，同时保持原有正文大小限制。 |
| [#7630 已保存 Fleet 的模型筛选支持粘贴](https://github.com/codewhale-hq/Codewhale/pull/7630) | CLOSED | 协调者和成员模型筛选框接受 bracketed paste，统一单行处理，并将选择重置为首个匹配项。 |
| [#7620 飞书桥接确认消息投递结果](https://github.com/codewhale-hq/Codewhale/pull/7620) | CLOSED | 检查 API 返回码后才计为发送成功；失败时尝试既有回退路径，若仍失败则报告错误，减少“看似发送、实际未达”。 |
| [#7615 企业微信超长流式回复分段发送](https://github.com/codewhale-hq/Codewhale/pull/7615) | CLOSED | 超过单条消息容量后保留运行中预览，待回答完成再拆分发送，提升长回答的完整交付能力。 |
| [#7632 多选回答支持选项名称](https://github.com/codewhale-hq/Codewhale/pull/7632) | CLOSED | 共享解析器接受逗号分隔的选项名称，避免用户按提示用文字作答后仍被重复提问。 |
| [#7627 群聊指令支持换行与制表符](https://github.com/codewhale-hq/Codewhale/pull/7627) | CLOSED | 允许精确指令前缀后使用空白字符，并保留多行提示词及缩进，修复 `/ds` 单独成行时消息被丢弃的问题。 |
| [#7633 文档搜索兼容旧版 Abort API](https://github.com/codewhale-hq/Codewhale/pull/7633) | OPEN | 不再依赖 `AbortSignal.any`、`AbortSignal.timeout`，使用请求控制器处理取消与八秒超时，改善旧浏览器的文档搜索兼容性。 |

## 4. 功能需求趋势

**Issue 样本仅有 2 条，且都属于自动化运维报告，不能据此认定广泛的用户功能偏好。** 当前可以确认的方向是：

- **安全可观测性与权限配置**：告警读取失败暴露了巡检对令牌配置和访问权限的依赖，需要先保证检查结果可信。[#7626](https://github.com/codewhale-hq/Codewhale/issues/7626)
- **主干工程健康**：健康摘要把持续 Rust 失败列为首要事项，显示基础可靠性仍是维护重点。[#7583](https://github.com/codewhale-hq/Codewhale/issues/7583)

结合 PR 样本，可补充观察到以下开发方向，但不宜将其等同于社区需求投票：

- **多渠道聊天桥接的可靠交付**：关注长回答分段、发送结果校验和多行指令解析。[#7615](https://github.com/codewhale-hq/Codewhale/pull/7615)、[#7620](https://github.com/codewhale-hq/Codewhale/pull/7620)、[#7627](https://github.com/codewhale-hq/Codewhale/pull/7627)
- **Fleet/Runtime SDK 边界行为完善**：事件流取消、查询参数合并与 SSE 边界处理成为集中修复点。[#7631](https://github.com/codewhale-hq/Codewhale/pull/7631)、[#7622](https://github.com/codewhale-hq/Codewhale/pull/7622)、[#7619](https://github.com/codewhale-hq/Codewhale/pull/7619)
- **TUI 输入一致性**：新建 Fleet 和已保存 Fleet 的模型筛选均出现粘贴支持修复，反映输入行为需要统一。[#7616](https://github.com/codewhale-hq/Codewhale/pull/7616)、[#7630](https://github.com/codewhale-hq/Codewhale/pull/7630)

## 5. 开发者关注点

1. **避免静默失败与错误成功状态**  
   安全巡检无法读取告警、飞书消息未成功投递却可能被计为已发送，都提示应强化失败反馈与结果校验。[#7626](https://github.com/codewhale-hq/Codewhale/issues/7626)、[#7620](https://github.com/codewhale-hq/Codewhale/pull/7620)

2. **保持流式输出完整、可控**  
   空闲连接取消、SSE 帧边界和渠道消息长度限制，是当前流式交互的主要工程边界。[#7631](https://github.com/codewhale-hq/Codewhale/pull/7631)、[#7619](https://github.com/codewhale-hq/Codewhale/pull/7619)、[#7615](https://github.com/codewhale-hq/Codewhale/pull/7615)

3. **降低终端与聊天输入的使用摩擦**  
   粘贴、换行和按选项名称作答都应符合用户直觉，避免用户为了适配解析器反复修改输入。[#7630](https://github.com/codewhale-hq/Codewhale/pull/7630)、[#7627](https://github.com/codewhale-hq/Codewhale/pull/7627)、[#7632](https://github.com/codewhale-hq/Codewhale/pull/7632)

4. **保障自定义环境下的兼容性**  
   状态目录迁移与旧浏览器 API 差异说明，非默认部署路径和运行环境仍需要重点回归。[#7617](https://github.com/codewhale-hq/Codewhale/pull/7617)、[#7633](https://github.com/codewhale-hq/Codewhale/pull/7633)

**总体判断**：今日更像是一次围绕可靠性和交互边界的集中修补，而非大型功能扩张。展示的 20 条 PR 中，19 条来自同一位外部贡献者 NieZhuZhu；这体现了集中的贡献活动，但由于评论数缺失，不能据此判断社区讨论热度或修复采纳程度。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*