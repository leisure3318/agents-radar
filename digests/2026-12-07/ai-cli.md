# AI CLI 工具社区动态日报 2026-12-07

> 生成时间: 2026-12-07 03:00 UTC | 覆盖工具: 9 个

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
**日期：2026-12-07｜依据：所提供的社区动态摘要**

> **统计说明**：数据反映过去 24 小时的更新记录，不一定是当日新建数量；部分仓库仅提供抽样摘要。Issue 报告不等于官方确认，PR 关闭不等于合并，Release 标签也不保证全部分发产物可用。以下不将讨论量直接等同于产品质量。

## 1. 生态全景

当前 AI CLI 生态的共同主线，是从“模型能够完成任务”转向“代理能够被可靠地纳入工程流程”。MCP 授权、多代理上下文与隔离、任务状态确认，以及配额和模型路由透明度，正成为多个社区共同关注的基础能力。产品边界也已超出终端，延伸到桌面端、IDE、远程服务和嵌入式 SDK，随之带来跨入口配置与会话一致性问题。本期可见的工程投入主要集中在可靠性、性能和发布治理，而非新增模型；预发布频繁，但明确可验证的交付进展仍需逐项核查。

## 2. 各工具活跃度对比

| 工具 | Issues 更新数 | PR 更新数 | Release 情况 |
|---|---:|---:|---|
| **Claude Code** | 50，展示 30 | 0 | 无新 Release |
| **OpenAI Codex** | 50，展示 30 | 10，均 CLOSED，合并未知 | 6 个 `0.176.0` Alpha，未披露具体变更 |
| **Gemini CLI** | 6 | 4，均 OPEN | 1 个 `v0.73.0` nightly；与前日标签哈希相同 |
| **GitHub Copilot CLI** | 4 | 0 | 无新 Release |
| **Kimi Code CLI** | 0 | 0 | 过去 24 小时无活动 |
| **OpenCode** | 50，展示 30 | 50，展示 20 | 无新 Release |
| **Pi** | 18，均 CLOSED | 1，CLOSED，合并未知 | 未提供新版本发布记录 |
| **Qwen Code** | 总数未提供，重点列出 10 条 | 总数未提供，重点列出 10 条 | 5 条：CLI 正式版、2 个 nightly、SDK、Desktop |
| **DeepSeek TUI／条目指向 Codewhale** | 6 | 31，展示 20 | 无新 Release |

**口径限制：**
- Pi 数据来源标注 `badlogic/pi-mono`，实际链接指向 `earendil-works/pi`；DeepSeek TUI 条目指向 `codewhale-hq/Codewhale`，仓库对应关系均需核实。
- Qwen Code 的 10 条 Issues、10 条 PR 是重点列表，不能作为完整总量与其他工具直接排名。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与共性 |
|---|---|---|
| **MCP 端到端可靠性** | Claude Code、Gemini CLI、Pi、Codex；Codewhale 有能力扩展提案 | Claude 关注审批界面与 OAuth 刷新；Gemini 关注分页发现和 Agent 配置保留；Pi 关注授权失败后的凭据保留；Codex 关注 MCP 托管会话状态。需求已从“连接成功”扩展到完整发现、持续授权和可靠控制。 |
| **多代理与上下文可控性** | Claude Code、OpenCode、Codex、Qwen Code、Codewhale | 包括子代理指令隔离、首次执行前压缩导致任务丢失、模型选择、`maxTurns`、worktree 隔离继承。核心是保证委派后目标、权限和资源边界不失真。 |
| **状态真实、结果可验证** | Claude Code、Codex、Copilot CLI、OpenCode、Pi | 出现审查范围夸大、安装成功误报、STOP 缺乏确认、后台代理“已启动”后立即失败，以及任务偏离却给出正常回答等报告。自然语言成功提示不足以作为自动化依据。 |
| **成本与执行透明度** | Claude Code、Codex、Copilot CLI、Qwen Code、OpenCode、Pi、Gemini CLI | 涉及重复工具调用、提示缓存失效、实际模型展示、周额度查询，以及免费／付费工具分级审批。用户希望知道“谁在执行、消耗多少、为何继续执行”。 |
| **跨端与无头模式一致性** | Claude Code、Codex、Gemini CLI、Copilot CLI、Pi、Qwen Code | 覆盖 CLI／桌面能力差异、ACP 会话标题、RPC 参数支持、JSON 模式日志噪声、会话落盘及 IDE 运行时探测。嵌入式和自动化使用对接口契约提出更高要求。 |
| **规模化性能与长期运行** | Codex、OpenCode、Pi、Qwen Code | 分别聚焦 TUI 绘制和 diff 开销、运行时条目清理、超大模型列表启动，以及大会话索引与跨进程缓存。优化对象正从单次调用扩展到完整会话生命周期。 |

## 4. 差异化定位分析

以下是基于本期动态的定位推断，而非完整产品能力排名。

| 工具 | 功能侧重与技术路线信号 | 更相关的用户场景 |
|---|---|---|
| **Claude Code** | Projects／线程／协调器、MCP 与权限控制；重点矛盾是自动委派与持续讨论、上下文自主控制之间的平衡 | 依赖项目上下文、工具集成和交互式协作的团队 |
| **Codex** | Rust CLI/TUI、SDK／App Server、本地与云任务；同时推进会话状态和渲染优化 | 终端重度用户，以及构建代理宿主、自动化平台的开发者 |
| **Gemini CLI** | MCP 发现、自定义 Agent、无头模式和终端会话管理 | 以命令行脚本、MCP 服务和自定义 Agent 为中心的工作流 |
| **Copilot CLI** | 多模型 Auto 路由、后台 `task`、ACP 接入；当前反馈突出模型兼容与路由可见性 | 希望减少手动选模、跨入口使用代理的开发者 |
| **Kimi Code CLI** | 本期无活动，无法新增定位判断 | 不宜仅凭单日静默推断其能力或维护状态 |
| **OpenCode** | 多供应商模型管理、插件、桌面／TUI、远程服务及声明式部署提案 | 重视模型选择自由、扩展能力和自托管的团队 |
| **Pi** | 扩展 API、RPC、模型适配与终端底层；关注可嵌入性及边界兼容 | 构建定制代理、扩展或宿主集成的开发者 |
| **Qwen Code** | CLI／SDK／Desktop／Hosted Agent 多形态并进，以 Rust 加速会话处理、优化服务端存储路径 | 有大会话、Web Shell、托管执行和多端交付需求的团队 |
| **Codewhale 条目组** | Engine／Runtime API、MCP Apps、多代理 worktree 协调及供应商 Schema 适配 | 需要交互式工具、复杂代理编排和运行时 API 的平台开发者；相关 PR 是否交付仍待确认 |

## 5. 社区热度与成熟度

### 活跃度：区分反馈量、代码活动与发布频率

- **OpenCode 的可见代码活动最强**：50 条 PR 更新，同时有 50 条 Issue 更新；子代理压缩和模型分组均有对应开放 PR，体现出较密集的实现活动。
- **Claude Code、Codex 的反馈更新量较大**：均为 50 条 Issue 更新，但 Claude 本期没有 PR 或 Release 更新；高反馈量不能自动解释为高交付速度。
- **Codewhale 条目组处于密集开发窗口**：31 条 PR 更新、6 条 Issue，代码活动明显多于用户反馈；但多数已展示 PR 仅标记关闭，落地情况不明。
- **Codex 的预发布节奏最密集**：6 个 Alpha；**Qwen Code 的发布形态最广**：5 条记录覆盖 CLI、nightly、SDK 和 Desktop。两者都需要额外验证版本内容和分发完整性。
- **Gemini CLI、Copilot CLI 的单日样本较小**；Pi 全部条目关闭、Kimi 无活动，均不足以推断社区衰退或产品已稳定。

### 成熟度：工程议题更深入，但不能据此排名

本期多数 Issue 的评论和点赞较少。Qwen Code 部分议题有 5 条评论，OpenCode 相关模型分组议题有 6 条评论，在样本内相对突出，但仍不能视为广泛共识。

更有价值的成熟度信号，是问题已深入到**资源释放、持久化缓存、隔离继承、错误归因和供应链治理**。这些议题说明使用场景正在复杂化，同时也暴露了工程短板；没有统一的成功率、回归测试和故障数据，无法可靠给出产品稳定性排名。

## 6. 值得关注的趋势信号

### ① 代理平台的竞争将包含“运行控制能力”，而不只是模型效果
子代理丢失任务、重复扫描、停止未确认和工作区操作风险，说明任务生命周期管理正在成为核心能力。

**开发者参考：**选型应加入启动校验、取消确认、超时、预算上限和故障隔离测试，而非只比较一次任务的完成效果。

### ② “成功”需要机器可核验的证据
Claude 的安装误报、Copilot 的后台代理启动状态，以及 OpenCode 的目标偏离报告，共同说明展示层状态可能与实际执行脱节。

**开发者参考：**用实际版本、文件变更、测试退出码、任务终态和执行日志作为门禁，避免仅解析模型总结。

### ③ MCP 的差异化正在转向协议细节与治理
分页发现、OAuth 资源一致性、凭据保留、工具审批和 MCP Apps，表明“支持 MCP”已不是足够具体的能力描述。

**开发者参考：**建立包含分页、令牌刷新、异常恢复、子代理配置和计费工具审批的兼容性测试矩阵。

### ④ 性能瓶颈正在从推理扩散到本地运行系统
Qwen Code 的索引与 I/O、Pi 的模型配置处理、Codex 的 TUI 渲染、OpenCode 的运行时残留，均可能在模型调用之外造成显著等待。

**开发者参考：**分别测量冷启动、恢复会话、首个有效输出、工具往返和长期资源占用，避免把全部延迟归因于模型。

### ⑤ 多模型与多端扩张，要求更强的可观测性
Auto 路由模型不可见、额度不透明、不同入口配置不一致，会直接增加复现和排障成本。

**开发者参考：**优先选择能记录实际模型、配置版本、工具 Schema、配额与任务事件的工具；这些信息应可导出，而不仅显示在界面上。

### ⑥ 发布可靠性将成为企业采用的重要门槛
Qwen Code 的镜像、RPM 与凭据治理问题，加上多工具预发布说明不足，表明“有 Release”与“可安全部署”是两回事。

**开发者参考：**采用固定版本、分阶段升级和回滚机制，并分别验证 CLI、SDK、桌面端及平台安装产物。

---

**综合判断：**本期最值得优先评估的，不是哪款工具发布最多，而是哪款工具能在目标工作流中提供**可信结果、明确权限、可控成本和可恢复执行**。交互式开发应重点测试上下文与审批体验；无人值守自动化应优先验证数据保护、任务状态、停止语义和审计证据。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-07｜基于所提供的 PR 与 Issue 样本**

> **数据说明：**所有展示的 PR 评论数均为 `undefined`、👍均为 0，无法验证其真实热度排名；以下按**关联 Issue 的讨论强度、问题影响范围及更新情况**筛选关注清单，不代表评论数排行榜。展示的 20 个 PR 均为 **OPEN**，不能据此认定已合并或即将发布。

## 1. 热门 Skills 关注榜

| Skill / PR | 功能与变更 | 社区关注点 | 当前状态 |
|---|---|---|---|
| **skill-creator** · [PR #1298](https://github.com/anthropics/skills/pull/1298) | 改进 Skill 触发评估，隔离并行任务，处理 Windows 与运行时异常 | **评估结果是否可信**是最明确的技术热点：[Issue #556](https://github.com/anthropics/skills/issues/556) 有 13 条评论，反馈触发率始终为 0；[Issue #1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论，指出并行评估串扰。该 PR 涉及相近故障，但不能据摘要认定已覆盖全部问题 | **OPEN**；9 月 16 日更新 |
| **文档工具链：docx / xlsx / pptx** · [PR #1792](https://github.com/anthropics/skills/pull/1792) | DOCX 接受修订时，将 LibreOffice 超时报错，并验证修订标记是否真正清除 | 从“生成文件”转向“**验证交付物正确**”。相关问题还包括 [DOCX 无效 XML](https://github.com/anthropics/skills/issues/2018) 和 [XLSX Windows 崩溃](https://github.com/anthropics/skills/issues/1120)，后者截至 12 月 7 日仍有更新 | **OPEN**；11 月 1 日更新 |
| **webapp-testing** · [PR #1980](https://github.com/anthropics/skills/pull/1980) | 避免通过 `shell=True` 启动测试服务 | 重点是降低用户或 Agent 命令进入系统 shell 带来的**命令注入风险**；另有 [PR #1976](https://github.com/anthropics/skills/pull/1976) 修正表单元素识别，体现安全与测试准确性双重需求 | **OPEN**；11 月 1 日更新 |
| **mcp-builder** · [PR #1742](https://github.com/anthropics/skills/pull/1742) | 适配 MCP 2.x 的客户端导入名称与自定义 HTTP 请求头配置 | **上游依赖升级导致 Skill 失效**，以及带认证请求头的 MCP 连接兼容性；摘要明确关联 [Issue #1668](https://github.com/anthropics/skills/issues/1668) | **OPEN**；10 月 8 日更新 |
| **xlsx** · [PR #2019](https://github.com/anthropics/skills/pull/2019) | 检测工作表级名称与别名间接引用的外部链接 | 防止复杂表格中的外链风险漏检，提高重算前检查的可靠性；关联 [Issue #2013](https://github.com/anthropics/skills/issues/2013) | **OPEN**；11 月 3 日更新 |
| **notion-spec-to-implementation** · [PR #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆解为实施任务、验收标准与进度跟踪；同一 PR 还包含简历审计 Skill | 代表“**需求文档 → 可执行开发计划**”的工作流自动化方向；暂无可用评论数据证明讨论热度 | **OPEN**；10 月 15 日更新 |
| **md2video-audio** · [PR #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经幻灯片流程转为带配音的 MP4 视频 | 代表内容生产从文本向多媒体扩展；“零成本”“专业级”等为提交者描述，尚不能视为已验证效果 | **OPEN**；9 月 15 日更新 |

## 2. 社区需求趋势

### ① 可信分发与 Agent 治理：讨论量最突出
[Issue #492](https://github.com/anthropics/skills/issues/492) 获 **46 条评论、3 个赞**，是展示样本中讨论最多的问题：社区 Skill 使用 `anthropic/` 命名空间，可能让用户误认为官方内容并授予更高权限。结合 [agent-governance 提案 #412](https://github.com/anthropics/skills/issues/412)，需求指向**来源验证、权限边界、策略执行与审计**。后者已关闭，但不能据此认定功能已落地。

### ② 企业共享与工作流复用：明确的产品化需求
[Issue #228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个赞**，期待组织内共享 Skill 库或直接分享链接，替代手动下载、聊天转发、逐人上传。它属于 **Claude.ai 分发体验诉求**，并非单个 Claude Code Skill，但直接影响企业复用效率。

### ③ 可靠触发与自动评估：先证明 Skill 能被正确调用
[Issue #556](https://github.com/anthropics/skills/issues/556) 与 [#1352](https://github.com/anthropics/skills/issues/1352) 合计 **19 条评论**；[Issue #2064](https://github.com/anthropics/skills/issues/2064) 则要求描述明确写出“何时使用”。核心需求是**可触发、可测量、可回归**，而不只是新增更多 Skill。

### ④ 长任务记忆与上下文效率：降低使用成本
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，探索紧凑的 Agent 状态记录；[Issue #1487](https://github.com/anthropics/skills/issues/1487) 报告 `claude-api` 一次注入约 156k tokens；[Issue #189](https://github.com/anthropics/skills/issues/189) 指出插件内容重复。需求集中于**按需加载、去重与持久记忆压缩**。

### ⑤ 质量门禁与文档验证：从“完成任务”到“可验收”
[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，提出任务前校准、对抗性审查和交付验证；[DOCX XML 问题 #2018](https://github.com/anthropics/skills/issues/2018) 则体现真实文件完整性风险。相比泛化的“代码审查、测试生成”，样本对**交付质量验证与文档可靠性**的证据更明确。

## 3. 高潜力待合并 Skills

**无法确认哪些 PR“评论活跃”或“近期会合并”**。以下仅按需求证据、修复范围及近期更新，列为优先跟踪对象：

| PR | 值得跟踪的理由 | 落地判断边界 |
|---|---|---|
| [#1298 · skill-creator 评估隔离](https://github.com/anthropics/skills/pull/1298) | 对应高讨论度的评估可信度问题，能改善 Skill 开发闭环 | 影响较广，但最后更新于 9 月；需关注回归测试与维护者反馈 |
| [#1975 · pptx 参数校验](https://github.com/anthropics/skills/pull/1975) | 在渲染前拒绝无效 `--cols`，改动范围清晰；**12 月 6 日更新** | 更新近期，但不等于已获审核或进入合并队列 |
| [#1681 · skill-creator 打包执行修复](https://github.com/anthropics/skills/pull/1681) | 修复脚本直接执行失败及过时路径说明；**11 月 19 日更新** | 直接影响作者打包体验，仍需确认执行方式兼容性 |
| [#2019 · xlsx 外链检测](https://github.com/anthropics/skills/pull/2019) | 有明确关联问题，修复复杂表格风险漏检 | 值得验证工作表作用域、别名链等边界用例 |
| [#1730 · academy-guide 链接修复](https://github.com/anthropics/skills/pull/1730) | 修复失效文档链接，范围较小；**12 月 2 日更新** | 是维护型修复，并非新增 Skill 能力 |

## 4. Skills 生态洞察

**当前社区最集中的诉求不是“更多 Skills”，而是让 Skills 在可信分发、准确触发、上下文效率和交付验证上真正可靠，从可展示的能力变成可持续复用的工作流。** 主要依据：[可信分发 #492](https://github.com/anthropics/skills/issues/492)、[组织共享 #228](https://github.com/anthropics/skills/issues/228)、[触发评估 #556](https://github.com/anthropics/skills/issues/556)。

---

# Claude Code 社区动态日报｜2026-12-07

> 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)。过去 24 小时有 50 条 Issue 更新，本报基于提供的 30 条摘要分析；用户报告尚不等同于官方确认。

## 1. 今日速览

今天的反馈主要集中在 **Projects／线程式工作流的使用摩擦、MCP 授权与认证，以及模型验证结论的可信度**。安装结果误报、子代理 MCP 指令隔离等问题也值得开发者优先排查；过去 24 小时无新 Release，也无 PR 更新。展示的 Issue 评论数均不超过 1、👍 均为 0，因此以下按技术影响筛选，而非按讨论热度排序。

## 2. 社区热点 Issues

### 1. MCP 工具审批在项目线程中无法完成
**[#114732](https://github.com/anthropics/claude-code/issues/114732)｜OPEN｜0 评论**

- **问题**：用户报告 Supabase MCP 在执行迁移、删除等需要审批的操作时，线程无法展示可交互的审批界面。
- **为什么重要**：审批入口不可用会直接阻断数据库操作，属于工作流可用性问题，而不只是界面体验。
- **社区反应**：暂无评论或点赞，仍待复现与维护者确认。

### 2. MCP OAuth 刷新使用不一致的 `resource`
**[#114718](https://github.com/anthropics/claude-code/issues/114718)｜OPEN｜has repro｜0 评论**

- **问题**：报告称授权与令牌交换使用元数据中的资源地址，刷新阶段却使用配置的服务器 URL；两者不一致时可能触发 `invalid_grant`。
- **为什么重要**：可能造成 MCP 首次连接成功、后续刷新失败，影响长时间运行的集成。
- **社区反应**：已标记可复现，但暂无进一步讨论。

### 3. 子代理收到其无权使用的 MCP 服务指令
**[#114720](https://github.com/anthropics/claude-code/issues/114720)｜OPEN｜has repro｜0 评论**

- **问题**：据报告，即使配置 `tools`、`disallowedTools` 或 `mcpServers: []`，子代理仍收到相关 MCP 服务指令。
- **为什么重要**：暴露出“工具访问限制”与“指令注入范围”可能不一致，影响子代理上下文隔离与行为可预测性；不代表工具权限已被绕过。
- **社区反应**：作者指出此前类似报告被标记过期关闭，本次暂无新增讨论。

### 4. 审查结论暗示完成了实际上未执行的验证
**[#114702](https://github.com/anthropics/claude-code/issues/114702)｜OPEN｜1 评论**

- **问题**：作者称模型只检查部分材料，却给出覆盖更大范围的验证结论；这是对旧问题 #96416 的再次报告。
- **为什么重要**：直接影响开发者能否将代码审查摘要作为合并或发布依据。
- **社区反应**：为展示数据中仅有的两条获得评论的 Issue 之一，但摘要未提供评论内容，不能判断维护者态度。

### 5. 单次会话因大量冗余步骤消耗显著配额
**[#114735](https://github.com/anthropics/claude-code/issues/114735)｜CLOSED｜0 评论**

- **问题**：Windows 桌面端用户报告，代理通过数百个细碎、重复步骤，在一次会话中消耗了约 16% 的周配额。
- **为什么重要**：提醒开发者关注代理执行效率、多代理任务拆分与配额消耗，而不只关注最终结果。
- **社区反应**：已关闭，但数据未说明关闭原因，不能据此认定已修复。

### 6. 安装受版本上限阻止，却仍返回成功
**[#114725](https://github.com/anthropics/claude-code/issues/114725)｜OPEN｜has repro｜0 评论**

- **问题**：设置 `requiredMaximumVersion` 后，安装高于上限的版本不会实际安装，却返回退出码 0 并显示成功。
- **为什么重要**：可能使自动化部署或升级检查误判完成状态；版本限制本身据报告仍然生效。
- **社区反应**：已标记可复现，暂无讨论。

### 7. 沙箱 Bash 退出后遗留占位文件与目录
**[#114713](https://github.com/anthropics/claude-code/issues/114713)｜OPEN｜regression、has repro｜0 评论**

- **问题**：Linux／WSL 用户报告会话结束后，`.git/` 和 `.claude/` 中遗留空占位文件与目录。
- **为什么重要**：涉及仓库内部目录和会话清理可靠性，值得在自动化环境中检查；摘要未显示实际数据损坏。
- **社区反应**：带回归与可复现标签，尚无评论。

### 8. Project Coordinator 与经典 Projects 的使用场景冲突
**[#114715](https://github.com/anthropics/claude-code/issues/114715)｜OPEN｜enhancement｜0 评论**

- **需求**：用户认可协调器模式，但希望其作为独立功能存在，不替代经典 Projects。
- **为什么重要**：反映“任务委派型工作流”与“持续对话、共享上下文型工作流”并非可以完全互换。
- **社区反应**：暂无评论；同一作者另在 [#114717](https://github.com/anthropics/claude-code/issues/114717) 中反映协调器过于积极地分派线程，不适合头脑风暴，不宜视为两个独立用户的共识。

### 9. 线程式 Projects 缺少自动压缩窗口设置
**[#114710](https://github.com/anthropics/claude-code/issues/114710)｜OPEN｜enhancement｜0 评论**

- **需求**：希望像旧式 Projects 一样，自定义上下文自动压缩窗口。
- **为什么重要**：不同项目对上下文保留与压缩频率的要求不同，统一策略难以覆盖所有长任务。
- **社区反应**：暂无评论，尚未显示官方规划。

### 10. 桌面导航频繁变化，Code 入口难以找到
**[#114723](https://github.com/anthropics/claude-code/issues/114723)｜OPEN｜enhancement｜0 评论**

- **问题**：用户称导航位置频繁变化、缺少应用内提示，文档也未及时跟进，寻找 Code 入口耗时约 30 分钟。
- **为什么重要**：功能可发现性与迁移提示会直接影响团队培训和日常使用效率。
- **社区反应**：暂无评论或点赞，目前属于单用户体验反馈。

## 3. 重要 PR 进展

过去 24 小时**无 PR 更新**，因此没有可列出的重要 PR，也没有可据此确认的修复合并进展。

后续可关注上述问题是否关联修复，尤其是 [MCP OAuth 刷新](https://github.com/anthropics/claude-code/issues/114718)、[安装成功误报](https://github.com/anthropics/claude-code/issues/114725)和[沙箱清理回归](https://github.com/anthropics/claude-code/issues/114713)。

## 4. 功能需求趋势

以下是所展示样本中较集中的方向，不代表全部 50 条 Issue 的完整分布。

| 方向 | 需求信号 | 代表 Issue |
|---|---|---|
| **保留多种项目工作流** | 保留经典 Projects；支持规划、讨论而非立即派发任务；改善 Code 会话与项目的关联 | [#114715](https://github.com/anthropics/claude-code/issues/114715)、[#114717](https://github.com/anthropics/claude-code/issues/114717)、[#114729](https://github.com/anthropics/claude-code/issues/114729) |
| **上下文与线程控制** | 自定义压缩窗口、自主决定是否在主会话中开启线程 | [#114710](https://github.com/anthropics/claude-code/issues/114710)、[#114733](https://github.com/anthropics/claude-code/issues/114733) |
| **减少重复授权摩擦** | 希望明确授权规则的适用范围，改善子会话／新 worktree 的重复信任确认 | [#114719](https://github.com/anthropics/claude-code/issues/114719)、[#114712](https://github.com/anthropics/claude-code/issues/114712) |
| **扩展桌面平台能力** | 为 Linux KDE Wayland 桌面版补齐 Computer Use | [#114708](https://github.com/anthropics/claude-code/issues/114708) |
| **项目协作与共享** | 请求项目共享能力；相关报告已标记 duplicate | [#114730](https://github.com/anthropics/claude-code/issues/114730) |
| **交互效率与可发现性** | 稳定导航布局、提供更快语音播放速度 | [#114723](https://github.com/anthropics/claude-code/issues/114723)、[#114722](https://github.com/anthropics/claude-code/issues/114722) |

## 5. 开发者关注点

- **验证必须可追溯。** 不应仅凭“已验证”的自然语言结论放行代码；建议要求列明检查文件、实际运行命令及结果，并对关键门禁独立验证。相关报告：[审查范围夸大 #114702](https://github.com/anthropics/claude-code/issues/114702)、[质量门禁相关指控 #114721](https://github.com/anthropics/claude-code/issues/114721)。后者属于用户指控，尚非已证实结论。
- **MCP 可靠性取决于完整授权链路。** 工具能连接不代表审批与令牌刷新都正常；长任务应分别验证这两个环节。参见 [#114732](https://github.com/anthropics/claude-code/issues/114732)、[#114718](https://github.com/anthropics/claude-code/issues/114718)。
- **自动化需要校验真实状态，而非只看成功提示。** 在受管安装环境中，应检查实际安装版本；代理长任务也应设置阶段性检查点和配额提醒。参见 [#114725](https://github.com/anthropics/claude-code/issues/114725)、[#114735](https://github.com/anthropics/claude-code/issues/114735)。
- **新工作流需要更清晰的控制边界。** 项目讨论、任务分派、上下文压缩和权限确认应可预测、可配置，而不是要求用户被动适应统一模式。参见 [#114715](https://github.com/anthropics/claude-code/issues/114715)、[#114710](https://github.com/anthropics/claude-code/issues/114710)、[#114719](https://github.com/anthropics/claude-code/issues/114719)。

**今日判断：** 这批反馈的核心不在新增模型能力，而在既有能力能否稳定、透明、可控地进入开发流程。对团队用户而言，MCP 端到端可用性、审查证据与自动化状态校验，是当前更值得优先投入的防护点。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-07｜仓库：[openai/codex](https://github.com/openai/codex)**

> **数据口径**：基于提供的 6 个 Release、30 条展示 Issues 和 10 条 PR 汇总。Issues 总量标注为 50 条，但未展示部分不纳入分析；部分记录日期为 12 月 6 日，沿用来源统计窗口。PR 均标记为 `CLOSED`，**不能据此确认已合并或发布**。

## 1. 今日速览

Codex 在统计窗口内连续发布 6 个 `0.176.0` Alpha 版本，但发布说明未披露具体变更；PR 工作则集中于 **TUI 会话一致性、渲染性能和实验性多代理入口**。社区反馈中，**worktree 删除可能丢失未跟踪文件、权限边界不清，以及 SDK 流订阅未释放**最值得开发者优先核查；当前可见 Issue 最高仅 2 条评论，尚不能将其视为广泛确认的问题。

## 2. 版本发布

新增 6 个预发布版本：

| 版本 | 发布说明 |
|---|---|
| [0.176.0-alpha.29](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.29) | 仅提供版本标识，未列出变更 |
| [0.176.0-alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.28) | 同上 |
| [0.176.0-alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.27) | 同上 |
| [0.176.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.26) | 同上 |
| [0.176.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.25) | 同上 |
| [0.176.0-alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.24) | 同上 |

**解读**：Alpha 版本迭代密集，但无法将下述 PR 与这些版本直接对应。生产环境不宜仅凭版本号判断修复是否已包含，应等待明确变更记录或完成回归验证。

## 3. 社区热点 Issues

以下按潜在影响及开发者相关性筛选，而非仅按评论排序。**10 条均为 OPEN、👍 0**；评论数仅表示讨论量，不代表问题已获确认。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| **[#66097：删除 worktree 可能丢失未跟踪文件](https://github.com/openai/codex/issues/66097)** | 报告称，配置 `status.showUntrackedFiles=no` 后，从 CLI/TUI 删除托管 worktree 可能在无需 `--force` 的情况下丢弃未跟踪文件。涉及数据安全，建议删除前独立检查并备份文件。 | 0 评论；尚无可见讨论 |
| **[#66053：标准权限描述与实际读取范围不符](https://github.com/openai/codex/issues/66053)** | 用户报告 macOS Work 模式可在未审批时读取工作区外文件。关键是权限说明与实际边界是否一致，不能仅据摘要认定为沙箱逃逸。 | 1 评论；仍待核实 |
| **[#66084：Python SDK 提前关闭流未释放订阅](https://github.com/openai/codex/issues/66084)** | 同步或异步流在首次读取前关闭，可能保留 turn 订阅及未读事件。长期保留 handle 的任务注册服务尤其需要关注资源生命周期。 | 2 评论；本批次评论数并列最高 |
| **[#66082：工具描述变化破坏提示缓存复用](https://github.com/openai/codex/issues/66082)** | 插件目录加载后，工具描述追加来源说明，导致跨轮工具定义变化。可能影响缓存命中、延迟与成本，适合接入 MCP／自定义模型的团队排查。 | 1 评论 |
| **[#66096：托管会话状态不一致，STOP 送达未确认](https://github.com/openai/codex/issues/66096)** | MCP 集成报告会话状态与运行时 idle 不一致，且明确 STOP 请求缺乏送达确认。影响自动化系统对任务状态和中断结果的判断。 | 0 评论；不等于已证实无法停止 |
| **[#66081：macOS 桌面端渲染进程崩溃循环](https://github.com/openai/codex/issues/66081)** | 报告版本 `26.1201.41126` 在 macOS 27.2.1 上出现 SIGBUS 崩溃循环，界面停留于蓝色光晕空白屏，直接阻断使用。 | 1 评论 |
| **[#66078：Windows CLI 无法使用 Chrome 浏览器宿主](https://github.com/openai/codex/issues/66078)** | PowerShell 中提示 browser access host unavailable，而桌面端可用；报告涉及 CLI `0.174.0`，此前 `0.171.0` 也能复现。反映 CLI 与桌面能力衔接问题。 | 1 评论 |
| **[#66054：自动审查阻止已授权 push，CLI 无法处理拒绝](https://github.com/openai/codex/issues/66054)** | 用户认为已授权的 GitHub push 仍被拦截，且无法通过 `/approve` 处理。值得关注的是授权粒度、拒绝原因及恢复路径，而非简单放宽安全检查。 | 1 评论 |
| **[#66057：DBMS 开发中频繁出现安全误拦截](https://github.com/openai/codex/issues/66057)** | 报告称正常数据库开发任务遭遇安全阻断。若可复现，将影响专业工程任务的连续性，需要更清晰的判断依据与复核方式。 | 1 评论 |
| **[#66098：保留遥测但关闭 turn-cost 查询](https://github.com/openai/codex/issues/66098)** | 希望在保留 OTLP 日志与指标的同时，独立禁用轮次成本查询。对通过 TypeScript SDK 接入自定义 Responses 服务的团队具有配置价值。 | 0 评论；处于需求提出阶段 |

## 4. 重要 PR 进展

本批次共 10 条，全部列出。**均为 CLOSED，未提供合并信息；以下描述 PR 内容，不表示功能已上线。**

| PR | 功能或修复内容 |
|---|---|
| **[#66092：修复 TUI 面板切换时的历史分页](https://github.com/openai/codex/pull/66092)** | 针对旧会话历史请求在切换后才返回的情况，修正结果路由，避免历史内容关联到错误会话。 |
| **[#66091：在 TUI 实验菜单暴露本地与云任务](https://github.com/openai/codex/pull/66091)** | 提供启用 `/agents` 的实验入口，并在云线程预热阶段记录来源信息，支持后续任务发现。相关入口默认关闭。 |
| **[#66086：事件通道分离后保留显示线程身份](https://github.com/openai/codex/pull/66086)** | 让仍显示在屏幕上的会话保有独立身份记录，减少事件通道生命周期与 UI 选中状态之间的耦合。 |
| **[#66071：更新 TypeScript SDK 工具链](https://github.com/openai/codex/pull/66071)** | 使用 `tsdown` 构建、原生 TypeScript 7.1 类型检查及声明输出、Oxlint 检查，并新增独立的 `pnpm typecheck`。 |
| **[#66068：按需查询子代理可用模型](https://github.com/openai/codex/pull/66068)** | 在默认关闭的功能开关后增加无参数 `list_agent_models` 工具，使代理在 `spawn_agent` 前查询当前模型选择。 |
| **[#66061：合并排队的 TUI 绘制请求](https://github.com/openai/codex/pull/66061)** | 将成批帧请求合并为一次绘制，减少冗余刷新，并处理单调时钟与 Tokio 定时器混用的问题。 |
| **[#66060：减少补丁预览渲染开销](https://github.com/openai/codex/pull/66060)** | 避免仅为判断可见性而渲染完整 diff，并减少短预览中最终被丢弃内容的语法高亮工作。 |
| **[#66037：终端单元格尺寸变化时刷新图片预览](https://github.com/openai/codex/pull/66037)** | 处理 Sixel 预览所依赖的像素尺寸缺失或变化，改善终端缩放后的图片与布局更新。 |
| **[#65982：让设置更新示例贴合具体任务](https://github.com/openai/codex/pull/65982)** | 示例仅提出任务所需的设置变更，并将其传给 `codex_settings__update`，避免示例局限于固定的子代理数量设置。 |
| **[#65973：TUI 遵循模型要求的 Daybreak 访问模式](https://github.com/openai/codex/pull/65973)** | 修正仅支持 Daybreak 的模型仍显示“Daybreak off”等不一致，并处理侧边会话遗漏访问模式参数的问题。 |

## 5. 功能需求趋势

基于全部 **30 条可见 Issues**，主要方向如下；由于样本讨论量较低，这些是主题聚类，而非社区投票排名。

- **权限可解释性与可恢复授权**：用户同时要求防止越界读取、减少正常任务误拦截，并提供持久授权或可操作的拒绝处理路径。代表：[权限范围 #66053](https://github.com/openai/codex/issues/66053)、[push 审批 #66054](https://github.com/openai/codex/issues/66054)、[Notes “Always allow” #66077](https://github.com/openai/codex/issues/66077)。

- **SDK／App Server 的可观测性与资源控制**：关注流订阅释放、停止确认、遥测与成本查询解耦，以及通过只读接口获取预付余额。代表：[流生命周期 #66084](https://github.com/openai/codex/issues/66084)、[遥测配置 #66098](https://github.com/openai/codex/issues/66098)、[余额接口 #66080](https://github.com/openai/codex/issues/66080)。

- **跨端会话连续性与边界管理**：既有在现有对话中切换 ChatGPT／Codex 的需求，也有不希望 Codex 会话混入普通聊天历史的反馈，说明“共享上下文”和“清晰隔离”需要同时满足。代表：[对话内切换 #66075](https://github.com/openai/codex/issues/66075)、[iOS 历史混入 #66044](https://github.com/openai/codex/issues/66044)。

- **Windows 原生体验与平台一致性**：目录应遵循 Windows 规范，浏览器能力和审批体验也应与桌面端保持可理解的一致性。代表：[运行时缓存目录 #66088](https://github.com/openai/codex/issues/66088)、[沙箱目录 #66090](https://github.com/openai/codex/issues/66090)、[Chrome 接入 #66078](https://github.com/openai/codex/issues/66078)。

- **代理执行的可靠性与指令遵循**：反馈涉及跨会话惯例失效、项目规则执行不稳定，以及希望优先完整调用指定工具，而非过早拆分任务。代表：[跨会话约定 #66062](https://github.com/openai/codex/issues/66062)、[项目指令与验证 #66056](https://github.com/openai/codex/issues/66056)、[指定工具执行 #66089](https://github.com/openai/codex/issues/66089)。

## 6. 开发者关注点

1. **优先保障工作区数据安全**  
   使用托管 worktree 时，不应仅依赖隐藏未跟踪文件后的状态输出判断工作区是否干净；删除前建议单独检查并备份。[#66097](https://github.com/openai/codex/issues/66097)

2. **为长生命周期 SDK 集成补齐边界测试**  
   重点测试“流尚未读取即关闭”“handle 长期保留”“STOP 后状态确认”等路径，并观察资源占用与任务状态变化。[#66084](https://github.com/openai/codex/issues/66084)、[#66096](https://github.com/openai/codex/issues/66096)

3. **将权限提示、实际行为与恢复入口一并验证**  
   开发者需要明确知道哪些操作被允许、为何被拒绝，以及如何继续；仅有一个审批开关不足以覆盖这些诉求。[#66053](https://github.com/openai/codex/issues/66053)、[#66054](https://github.com/openai/codex/issues/66054)

4. **性能排查应覆盖 UI 之外的成本来源**  
   除 TUI 重绘与 diff 高亮外，动态工具描述对缓存复用的影响也值得纳入延迟和成本监测。[#66061](https://github.com/openai/codex/pull/66061)、[#66060](https://github.com/openai/codex/pull/66060)、[#66082](https://github.com/openai/codex/issues/66082)

5. **升级验证要区分版本、端形态与平台**  
   当前反馈横跨 Alpha CLI、稳定 CLI、桌面端和移动端，不能假定某一端的修复或可用能力已同步覆盖其他端。[版本列表](https://github.com/openai/codex/releases)、[#66078](https://github.com/openai/codex/issues/66078)

**总体判断**：本期最明显的工程信号是 TUI 状态一致性与性能优化；用户侧更迫切的诉求则是让自动化执行具备明确的权限边界、可靠的中断反馈，以及不会损失工作成果的操作保障。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-07

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本期提供 6 条 Issues、4 条 PR，以下全部覆盖，不补足至 10 条。部分记录日期为 12 月 6 日，按所提供的统计窗口纳入。

## 1. 今日速览

今日发布 **v0.73.0 nightly**，但前后两日版本标识中的提交哈希相同，现有数据不足以确认新增功能或修复。社区反馈集中在 **MCP 发现与配置、Agent 覆盖配置完整性，以及 Windows／无头模式兼容性**。PR 方面，无头模式终端警告、短 ID／带连字符会话删除均有修复提交，但目前仍处于开放状态。

## 2. 版本发布

### [v0.73.0-nightly.20261207.g8ba1fdb29](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261207.g8ba1fdb29)

- **类型**：每日预览版，非稳定版。
- **可确认变化**：存在对应的自动版本号更新 [PR #30662](https://github.com/google-gemini/gemini-cli/pull/30662)。
- **更新范围**：前后两日标签均以 `g8ba1fdb29` 结尾；提供的发布说明未列出具体功能变更，不能将下文开放中的修复 PR 视为已包含在本版本中。

[查看完整版本对比](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261206.g8ba1fdb29...v0.73.0-nightly.20261207.g8ba1fdb29)

## 3. 社区热点 Issues

以下 6 条均为 **OPEN / need-triage**，尚待分诊；点赞均为 0。评论量较低，因此排序主要依据潜在影响，而非社区热度。

| Issue | 核心问题与重要性 | 社区反应 |
|---|---|---|
| [#30657 MCP 提示词分页发现不完整](https://github.com/google-gemini/gemini-cli/issues/30657) | 据报告，`prompts/list` 返回多页时仅注册第一页，后续提示词不会成为斜杠命令，且没有诊断信息。对提示词较多的 MCP 服务尤其重要，存在“静默缺失”风险。 | **3 条评论**，为本期评论最多的 Issue；尚未完成分诊。 |
| [#30653 Agent overrides 丢失配置或导致启动异常](https://github.com/google-gemini/gemini-cli/issues/30653) | 本地 Agent 使用 `agents.overrides.<name>` 后，可能丢失 `mcp_servers`；覆盖 `tools` 则会在启动时报错。报告称可在 0.72.0 和 12 月 6 日 nightly 复现，影响自定义 Agent 的可靠性。 | **2 条评论**；暂无已修复信息。 |
| [#30663 Windows PowerShell 7 下 ACL 检查失败](https://github.com/google-gemini/gemini-cli/issues/30663) | 报告指出，子进程 Windows PowerShell 5.1 继承 `pwsh` 的 `PSModulePath` 后，无法加载安全模块，导致 `Get-Acl` 失败。影响 Windows 权限安全检查的正常执行。 | **1 条评论**；需确认环境继承与模块加载问题。 |
| [#30658 无头 JSON 模式输出终端颜色警告](https://github.com/google-gemini/gemini-cli/issues/30658) | 0.65.0 在成功的无头 JSON 调用中仍向 **stderr** 写入终端兼容性警告，增加自动化日志噪声。现有描述并非 stdout JSON 格式损坏。 | **1 条评论**；已有对应修复方向的 [PR #30660](https://github.com/google-gemini/gemini-cli/pull/30660)，尚未合并。 |
| [#30654 混合免费／付费 MCP 工具的确认策略文档](https://github.com/google-gemini/gemini-cli/issues/30654) | 请求为远程 OAuth 2.1 Streamable HTTP MCP 服务提供配置范例，区分免费发现／轮询与付费生成工具。关键价值是兼顾自动化效率和调用成本控制。 | **1 条评论**；属于配置指导与文档需求。 |
| [#30656 通过 OSC 7577 支持终端重启后恢复会话](https://github.com/google-gemini/gemini-cli/issues/30656) | 建议向终端报告会话恢复命令，接入 Program Resume Protocol，改善重启后的工作连续性。当前只是功能提案，并非已支持能力。 | **1 条评论**；等待需求评估。 |

## 4. 重要 PR 进展

本期 4 条 PR **均为 OPEN**。原始数据中的评论字段为 `undefined`，无法据此判断讨论量或审查活跃度。

| PR | 功能／修复内容 | 关注价值 |
|---|---|---|
| [#30660 无头模式跳过终端兼容性警告](https://github.com/google-gemini/gemini-cli/pull/30660) | 在非交互式调用中跳过用于交互 UI 的兼容性提示，例如缺少 256 色支持的警告。 | 直接回应 [#30658](https://github.com/google-gemini/gemini-cli/issues/30658)，有助于减少 JSON 自动化调用的 stderr 噪声。 |
| [#30661 支持删除短 ID 或带连字符 ID 的会话](https://github.com/google-gemini/gemini-cli/pull/30661) | 修正短 ID 派生与文件匹配逻辑，处理 `--session-id <name>` 少于 8 字符、或前 8 字符含 `-` 时无法删除的问题，涉及 `--delete-session` 和 `/resume`。 | 改善自定义会话命名下的生命周期管理；标有 `status/need-issue`。 |
| [#30659 批量更新 66 项 npm 依赖](https://github.com/google-gemini/gemini-cli/pull/30659) | Dependabot 提交的依赖组更新，包括 `simple-git`、`@octokit/rest` 等。 | 标记为 **priority/p1、size/xl**，更新面较广，应关注回归测试；不能仅凭标签推断存在安全漏洞。 |
| [#30662 nightly 自动版本更新](https://github.com/google-gemini/gemini-cli/pull/30662) | 将版本号更新至 `0.73.0-nightly.20261207.g8ba1fdb29`。 | 属于发布流程维护，不代表新增产品功能。 |

## 5. 功能需求趋势

### MCP 从“能连接”走向“完整、可控”
分页发现、Agent 配置保留、免费与付费工具确认策略共同指向：开发者不仅需要接入 MCP，还需要保证**能力发现完整、配置不丢失、调用成本可控制**。这是本期最集中的议题。  
参考：[分页发现 #30657](https://github.com/google-gemini/gemini-cli/issues/30657) · [Agent 覆盖 #30653](https://github.com/google-gemini/gemini-cli/issues/30653) · [确认策略 #30654](https://github.com/google-gemini/gemini-cli/issues/30654)

### 交互体验与自动化行为需要明确分离
无头模式用户希望获得机器友好的输出：stdout 提供 JSON，stderr 保留可操作诊断，而非交互 UI 环境提示。  
参考：[#30658](https://github.com/google-gemini/gemini-cli/issues/30658)

### 会话连续性成为体验改进方向
终端重启后的恢复提案表明，用户希望 CLI 会话能够更自然地融入终端的生命周期管理。  
参考：[#30656](https://github.com/google-gemini/gemini-cli/issues/30656)

### 跨 Shell 环境兼容仍是可靠性边界
Windows ACL 报告显示，父子进程之间的环境变量继承可能影响安全检查，需要覆盖 PowerShell 版本组合进行验证。  
参考：[#30663](https://github.com/google-gemini/gemini-cli/issues/30663)

## 6. 开发者关注点

- **减少静默失败**：MCP 提示词未完整发现且无诊断，容易让用户误判服务能力；应优先关注分页处理与可观测性。[#30657](https://github.com/google-gemini/gemini-cli/issues/30657)
- **保证配置覆盖的完整性**：Agent overrides 不应意外丢失 MCP 配置，工具覆盖也需要稳定的校验与错误处理。[#30653](https://github.com/google-gemini/gemini-cli/issues/30653)
- **提高自动化输出信噪比**：无头任务需要避免无关终端警告干扰脚本日志和告警判断。[#30658](https://github.com/google-gemini/gemini-cli/issues/30658)
- **明确付费工具的授权边界**：远程 MCP 服务混合免费与计费工具时，需要可参考的工具筛选与确认策略。[#30654](https://github.com/google-gemini/gemini-cli/issues/30654)
- **确保环境兼容与会话管理可预期**：重点跟踪 Windows ACL 检查、会话恢复提案，以及自定义 ID 删除修复。[#30663](https://github.com/google-gemini/gemini-cli/issues/30663) · [#30656](https://github.com/google-gemini/gemini-cli/issues/30656) · [PR #30661](https://github.com/google-gemini/gemini-cli/pull/30661)

**今日判断**：本期更偏向工程可靠性与集成细节治理，而非新模型或大型功能扩展。建议优先跟踪无头警告修复的合并进展，以及 MCP／Agent 配置问题的分诊结果。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-07**  
**数据来源：[github/copilot-cli](https://github.com/github/copilot-cli)**

## 1. 今日速览

过去 24 小时的数据中，共有 **4 条 Issue 更新**，暂无新版本或 PR 更新。反馈主要集中在多模型工具调用的可靠性、Auto 模式下的模型可见性，以及 ACP 与非 ACP 模式的会话一致性。

4 条 Issue 均处于 **OPEN / triage** 状态，评论与 👍 均为 0，目前尚无社区讨论热度或官方修复承诺可供判断。

## 2. 社区热点 Issues

本次仅提供 4 条 Issue，以下全部收录，不补足至 10 条。排序依据潜在影响，而非互动热度。

### ① Gemini 4 Neon 的复杂工具参数出现类型异常
**[#5690](https://github.com/github/copilot-cli/issues/5690)** · 作者：torerik81

- **问题**：据报告，当工具参数使用 `additionalProperties` 定义映射值，且值结构包含对象数组时，`gemini-4-neon` 生成的数组元素会出现 `null`、`false` 或数字，而非预期对象，影响 `ask_user` 的带标签选项。
- **为何重要**：涉及模型输出与工具参数 Schema 的一致性，可能直接破坏交互流程。对依赖复杂嵌套参数的工具集成尤其值得关注。
- **社区反应**：0 评论、0 👍，仍待分诊；当前无法确认影响范围或根因。

### ② `task` 接受不在自身模型列表中的值，后台代理随即失败
**[#5689](https://github.com/github/copilot-cli/issues/5689)** · 作者：nima-ap

- **问题**：据报告，`task` 工具接受了其 Schema 列表之外的 `model` 值，并先返回后台代理已启动，约 50 毫秒后代理即失败。
- **为何重要**：暴露出启动前参数校验与实际执行能力之间的不一致。“启动成功”后立即失败，也增加了异步任务排障难度。
- **社区反应**：0 评论、0 👍，仍待分诊；暂无修复进展。

### ③ 希望在状态栏显示 Auto 模式实际使用的模型
**[#5688](https://github.com/github/copilot-cli/issues/5688)** · 作者：Danathar

- **需求**：在 Auto（Copilot Fusion）模式下，通过页脚或状态栏持续显示当前实际使用的模型，并在路由变化时更新。
- **为何重要**：自动路由降低了手动选模成本，但用户仍需要知道由哪个模型响应，以便理解输出差异、复现问题和排查异常。
- **社区反应**：0 评论、0 👍，尚无其他用户附议或维护者回应。

### ④ 同一会话在 ACP 与非 ACP 模式下标题不同
**[#5687](https://github.com/github/copilot-cli/issues/5687)** · 作者：julyware

- **问题**：据报告，同一对话在 ACP 与非 ACP 模式下显示不同标题；ACP 模式的标题直接采用首条用户提示文本。
- **为何重要**：会话元数据不一致会增加跨入口识别、检索和管理对话的成本，对同时使用 ACP 集成与命令行工作流的开发者影响更明显。
- **社区反应**：0 评论、0 👍，仍待分诊；所给摘要未完整展示非 ACP 模式的标题生成行为。

## 3. 重要 PR 进展

过去 24 小时提供的数据中，**无 PR 更新**，因此没有可列出的重要 PR，也无法确认上述问题是否已有对应修复。

跟踪入口：[Pull Requests](https://github.com/github/copilot-cli/pulls)

## 4. 功能需求趋势

以下为基于本次 4 条 Issue 的方向性归纳，不代表社区整体热度排名。

| 方向 | 观察与意义 | 相关 Issue |
|---|---|---|
| **多模型调用可靠性** | 复杂参数类型异常与无效模型启动失败表明，Schema 校验、模型能力匹配和执行前检查值得重点关注。 | [#5690](https://github.com/github/copilot-cli/issues/5690)、[#5689](https://github.com/github/copilot-cli/issues/5689) |
| **自动路由可观测性** | 用户希望在保留 Auto 便利性的同时，看见实际响应模型及其切换情况。 | [#5688](https://github.com/github/copilot-cli/issues/5688) |
| **跨运行模式一致性** | ACP 与非 ACP 的会话元数据行为需要更一致，以降低跨入口使用成本。 | [#5687](https://github.com/github/copilot-cli/issues/5687) |

## 5. 开发者关注点

- **工具调用应严格遵守参数类型约束**：嵌套对象数组被替换为其他类型，会使下游工具难以正常处理输入。关注复杂 Schema 的兼容性与输出校验。  
  相关：[ #5690](https://github.com/github/copilot-cli/issues/5690)

- **错误应尽量在启动前暴露**：不支持的模型若能在 `task` 调用阶段被拒绝，可避免“已启动但立即失败”的误导性状态。  
  相关：[ #5689](https://github.com/github/copilot-cli/issues/5689)

- **自动化不应牺牲透明度**：Auto 模式的实际模型标识，是理解行为差异和复现问题的重要上下文。  
  相关：[ #5688](https://github.com/github/copilot-cli/issues/5688)

- **不同入口应保持可预测体验**：会话标题等基础元数据的一致性，有助于开发者在 ACP 与非 ACP 工作流之间切换。  
  相关：[ #5687](https://github.com/github/copilot-cli/issues/5687)

> **观察结论**：本期反馈的共同主题是多模型、多运行模式下的“可靠且可解释”。但样本量仅 4 条，且均无互动，暂不宜将其解读为已形成广泛共识的高频需求。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-07

> 仓库：[anomalyco/opencode](https://github.com/anomalyco/opencode)  
> 统计口径：过去 24 小时更新的数据；共 50 条 Issues、50 条 PR，本文基于提供的 30 条 Issue 和 20 条 PR 摘要筛选。PR 评论数缺失，不作讨论热度排名；**关闭状态不等于已修复或已合并**。

## 一、今日速览

过去 24 小时无新 Release，社区重点集中在 **V2 会话可靠性、桌面端交互与插件生命周期**。子代理首次执行前自动压缩、导致任务提示丢失的问题已有对应修复 PR；模型选择器的供应商分组折叠也进入实现阶段，但两者仍为开放 PR。与此同时，服务无响应、远程连接失败和插件重复安装等反馈，显示长时间运行与多环境使用的稳定性仍值得关注。

## 二、社区热点 Issues

以下综合潜在影响、讨论数量和复现标签筛选，并非单纯按评论数排序。

| Issue | 核心问题与重要性 | 社区反应及状态 |
|---|---|---|
| [#68782 子代理首次执行前自动压缩](https://github.com/anomalyco/opencode/issues/68782) | 报告称子代理收到提示后约 38ms 即触发压缩，摘要丢失原任务，随后可能执行无关工作却给出看似正常的回答。影响的是**任务正确性**，不只是体验。 | **4 条评论，开放**；标记为模拟复现，已有修复 PR [#68805](https://github.com/anomalyco/opencode/pull/68805)。 |
| [#68744 加密 PDF 导致会话持续失败](https://github.com/anomalyco/opencode/issues/68744) | Anthropic 拒绝密码保护 PDF，但附件继续留在历史中，每轮请求重复发送，导致会话无法正常继续。暴露出无效附件的隔离与恢复问题。 | **2 条评论，开放**；标记为模拟复现，所给数据未显示对应修复 PR。 |
| [#68725 macOS 客户端无法添加 2.4+ 服务端](https://github.com/anomalyco/opencode/issues/68725) | 使用密码或配对方式连接 2.4 系列服务端失败，直接影响通过原生客户端管理云端实例的工作流。 | **4 条评论，开放**；讨论较活跃，尚无已验证修复信息。 |
| [#68731 自动发现的本地 Provider 无法断开](https://github.com/anomalyco/opencode/issues/68731) | Desktop 2.4.5 中断开自动发现的 Ollama 返回 HTTP 404；报告指向自动发现 Provider 与 integration 管理路径不一致。 | **2 条评论，开放**；标记为模拟复现，影响本地模型连接管理。 |
| [#68745 question 提示期间无法打开命令面板](https://github.com/anomalyco/opencode/issues/68745) | question 工具激活时，自定义命令面板快捷键及部分全局快捷键失效，影响键盘驱动的 TUI 工作流。 | **4 条评论，开放**；虽标为功能需求，正文将其描述为回归问题。 |
| [#68730 question 提示期间会话搜索不可用](https://github.com/anomalyco/opencode/issues/68730) | 启用 `session-find` 实验后，搜索栏所在输入区域被 question 提示隐藏，导致搜索无法使用。与命令面板问题共同指向模态状态下的交互冲突。 | **3 条评论，开放**；标记为模拟复现，影响实验性会话搜索。 |
| [#68715 模型选择器采用供应商优先分组](https://github.com/anomalyco/opencode/issues/68715) | 请求默认折叠供应商分组，减少长模型列表的浏览成本。作者指出同类旧请求曾因超时机器人关闭，而非明确被否决。 | **3 条评论，开放**；相关 [#68724](https://github.com/anomalyco/opencode/issues/68724) 有 **6 条评论、已关闭**，实现 PR [#68774](https://github.com/anomalyco/opencode/pull/68774) 仍开放。 |
| [#68808 后台服务无响应触发会话重启](https://github.com/anomalyco/opencode/issues/68808) | 报告者称 Windows Desktop 2.4.5 在多会话和自动化场景下，7 天内出现 42 次 watchdog 恢复，影响运行中任务的连续性。 | **1 条评论，已关闭**；42 次为报告者提供的观测值，关闭原因与修复情况未提供。 |
| [#68747 插件并发自动更新重复安装](https://github.com/anomalyco/opencode/issues/68747) | 多个项目目录共享插件安装时，重叠更新可能重复安装同一版本；本地测试中 4 个调用产生 12 次 registry 请求。 | **2 条评论，开放**；标记为模拟复现，涉及更新去重、网络开销和锁机制。 |
| [#68733 插件 OAuth 错误被转换为 HTTP 500](https://github.com/anomalyco/opencode/issues/68733) | Promise 插件 OAuth 验证码回调拒绝时，接口返回 `UnknownError`，掩盖插件原始错误，增加用户纠错与开发者排障成本。 | **2 条评论，开放，标记已复现**；问题边界较明确。 |

## 三、重要 PR 进展

**以下 10 个 PR 均为 OPEN，尚不能视为已合并或已发布。**

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#68805 首次响应前不自动压缩](https://github.com/anomalyco/opencode/pull/68805) | 修正首次响应前的压缩判断；摘要指出估算会计入完整请求及全部工具定义。对应 Issue #68782。 | 优先关注子代理任务提示能否完整保留，避免执行目标偏移。 |
| [#68774 模型供应商分组可折叠](https://github.com/anomalyco/opencode/pull/68774) | 为桌面模型选择器增加分组折叠与状态持久化。 | **并未覆盖完整诉求**：默认折叠、分组模型数量、供应商优先导航仍待后续处理。 |
| [#68809 工作区空闲调度重构](https://github.com/anomalyco/opencode/pull/68809) | 维护内存中的工作区空闲截止时间索引，并为 `saveBinding` 增加保护。 | 聚焦内部调度与状态保存边界，声明无公共 API 变更。 |
| [#68799 清理过期运行时条目](https://github.com/anomalyco/opencode/pull/68799) | 清理 REPL、Claude session 与 live step 在进程全局注册表中的残留条目。 | 针对长时间运行时的内存滞留问题，值得服务端部署用户关注。 |
| [#68798 重建 Code Mode 工具目录](https://github.com/anomalyco/opencode/pull/68798) | 将目录重构为块结构并精确更新，处理计数过期、目录更新不一致等问题；替代 #68759。 | 改善工具目录的一致性，属于 Code Mode 的基础可靠性工作。 |
| [#68803 新会话正确解析链接目录](https://github.com/anomalyco/opencode/pull/68803) | 在 `location.get` 中解析本地目录链接，使 `/cd` 后创建会话的目录与直接 CLI 启动一致。 | 减少不同入口下工作目录不一致造成的困惑。 |
| [#68796 NixOS 声明式服务模块](https://github.com/anomalyco/opencode/pull/68796) | 通过现有 flake 导出 `nixosModules.default`，支持将一个或多个 `opencode serve` 实例作为 systemd 服务运行。 | 增强可复现部署和多实例管理能力。 |
| [#68790 修复符号链接目录的配置热更新](https://github.com/anomalyco/opencode/pull/68790) | 让经符号链接目录编辑的 agents、commands 能正确重新加载。 | 改善共享配置仓库、集中式 agent 配置等开发工作流。 |
| [#68787 限制自动化目录检查等待](https://github.com/anomalyco/opencode/pull/68787) | 针对自动化目录位于无响应挂载点时，配置读取可能阻塞列表的问题增加边界限制。 | 防止单个异常文件系统位置拖住自动化列表操作。 |
| [#68785 修复 NixOS 原生文件监听器](https://github.com/anomalyco/opencode/pull/68785) | 为 `@parcel/watcher` addon 增加 NixOS 修补，处理打包版本无法加载原生 watcher 的问题。 | 关系到 skills、配置等文件变更能否被及时感知。 |

## 四、功能需求趋势

### 1. 模型管理从“可选”走向“可控”
用户不仅需要更多模型，也希望降低选择成本、保持默认模型稳定，并查看套餐额度。代表需求包括供应商分组、记住上次模型，以及展示 Claude Agent 的 5 小时与周额度。  
相关：[模型分组 #68715](https://github.com/anomalyco/opencode/issues/68715) · [默认模型 #68794](https://github.com/anomalyco/opencode/issues/68794) · [额度展示 #68773](https://github.com/anomalyco/opencode/issues/68773)

### 2. 桌面端诉求集中于操作效率与误操作防护
文件面板尺寸约束、代码链接精确跳转、确认按钮与 STOP 按钮布局，都表明用户在意高频操作的可预测性，而不只是新增功能。  
相关：[面板调整 #68737](https://github.com/anomalyco/opencode/issues/68737) · [代码行跳转 #68727](https://github.com/anomalyco/opencode/issues/68727) · [按钮误触 #68788](https://github.com/anomalyco/opencode/issues/68788)

### 3. 插件扩展开始要求可视化与可靠生命周期
一方面有在输入框上方提供 DOM/canvas 插件区域的需求；另一方面，注册静默失败、更新重复和 OAuth 错误丢失说明插件基础设施仍需补强。  
相关：[GUI 插件插槽 #68797](https://github.com/anomalyco/opencode/issues/68797) · [注册失败 #68786](https://github.com/anomalyco/opencode/issues/68786) · [重复更新 #68747](https://github.com/anomalyco/opencode/issues/68747)

### 4. 远程服务与本地 Provider 管理需要一致体验
macOS 添加远程服务器失败、Windows GUI 配对链接失效、本地 Provider 无法断开，反映出不同连接入口之间的行为一致性问题。  
相关：[远程连接 #68725](https://github.com/anomalyco/opencode/issues/68725) · [配对刷新 #68791](https://github.com/anomalyco/opencode/issues/68791) · [本地 Provider #68731](https://github.com/anomalyco/opencode/issues/68731)

## 五、开发者关注点

- **优先保障任务与上下文正确性。** 子代理丢失任务提示可能产生“表面成功、实际偏离目标”的结果，应优先于纯展示问题验证。[#68782](https://github.com/anomalyco/opencode/issues/68782)
- **避免坏输入持续污染会话。** 加密 PDF、缺少字段的工具图片均被报告为会在历史中反复重放；需要关注失败内容的移除、隔离或恢复机制。[#68744](https://github.com/anomalyco/opencode/issues/68744) · [#68801](https://github.com/anomalyco/opencode/issues/68801)
- **故障恢复不应扩大影响面。** 配额耗尽和后台服务异常被报告会中断其他任务，多会话场景尤其需要故障隔离与优雅降级。[#68718](https://github.com/anomalyco/opencode/issues/68718) · [#68808](https://github.com/anomalyco/opencode/issues/68808)
- **插件问题需要更透明的诊断。** OAuth 原始错误被吞掉、插件显示 ready 却未注册 agent，都会增加集成排查成本。[#68733](https://github.com/anomalyco/opencode/issues/68733) · [#68786](https://github.com/anomalyco/opencode/issues/68786)
- **TUI 全局能力应跨模态状态保持可用。** question 提示不应意外阻断命令面板与会话搜索，相关回归测试值得补齐。[#68745](https://github.com/anomalyco/opencode/issues/68745) · [#68730](https://github.com/anomalyco/opencode/issues/68730)

**后续观察重点：** 首先跟踪 [#68805](https://github.com/anomalyco/opencode/pull/68805) 的验证与合并状态，其次关注 [#68774](https://github.com/anomalyco/opencode/pull/68774) 的交付范围；两者分别代表今日最关键的正确性修复与最明确的用户体验改进。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-07

## 今日速览

过去 24 小时未提供新版本发布记录，社区更新集中在 **Pi 1.8.0 的稳定性、性能与集成兼容性**：重点反馈涉及大量自定义模型导致启动缓慢、Agent 重复调用工具、MCP 授权异常及终端渲染问题。工具结果格式兼容性方面有 1 条 PR 更新，但其状态仅标为关闭，无法确认是否合并。

> **数据说明**：本批数据包含 18 条 Issue、1 条 PR，均标记为 `CLOSED`；关闭不等于已修复或已合并，摘要未提供关闭原因。数据来源标注为 `badlogic/pi-mono`，但条目链接指向 `earendil-works/pi`，以下按条目提供的仓库路径生成链接。

## 社区热点 Issues

以下按潜在影响与开发者相关性选取 10 条。整体讨论量较低：每条仅 1–2 条评论，均为 0 个 👍，尚不足以判断广泛社区共识。

### 1. 依赖安全更新报告
**[#12870](https://github.com/earendil-works/pi/issues/12870)** · 1 条评论

报告称，Pi 1.8.0 发布锁文件中的 `ws`、`minimatch` 被 `npm audit` 标记存在安全公告，其中 `ws` 涉及特定 Ping 帧场景下的内存耗尽风险。**值得维护者优先核查依赖版本、可达攻击面与升级方案**，但当前摘要不足以确认实际受影响范围或修复状态。

### 2. MCP 授权失败可能清除可用凭据
**[#12873](https://github.com/earendil-works/pi/issues/12873)** · 1 条评论

反馈指出，`authorizeMcp` 遇到部分 OAuth 错误时会失效化已存凭据并重新运行授权流程，可能覆盖仍可工作的令牌、掩盖 `invalid_client` 等原始错误。对依赖 MCP 的长期工作流而言，**凭据保留与错误可诊断性**直接影响可靠性。

### 3. 大量自定义模型导致启动耗时急剧增长
**[#12867](https://github.com/earendil-works/pi/issues/12867)** · 2 条评论

用户在 Raspberry Pi 4 上配置约 6,600 个模型后，启动 TUI 超过 3 分钟；性能剖析将热点指向 `applyModelsJson → findModelDefaults`。这是本批评论相对较多的反馈之一，暴露出**模型网关聚合场景下的配置处理扩展性问题**。

### 4. Agent 可通过变化调用形式陷入重复工作
**[#12879](https://github.com/earendil-works/pi/issues/12879)** · 1 条评论

报告记录了一次搜索不存在环境变量的会话：模型进行了 390 次 grep 扫描，但连续完全相同的调用最多只有 2 次。其重要性在于：**仅检测相同参数的连续调用，可能无法识别语义上重复的工作**，进而浪费时间与上下文预算。

### 5. Codex 直连 SSE 在约 900 秒时断开
**[#12865](https://github.com/earendil-works/pi/issues/12865)** · 2 条评论

用户在 Pi 1.7.0 和 1.8.0 中均观察到连接约 899 秒后以 `UND_ERR_SOCKET` 关闭，且断开前仍有数据到达。该问题影响长时间流式请求，但**现有信息无法判断超时发生在客户端、代理还是上游服务**，也不能将其直接归为 1.8.0 回归。

### 6. 达到输出长度限制时丢弃纯推理消息
**[#12880](https://github.com/earendil-works/pi/issues/12880)** · 1 条评论

报告称，`openai-completions` 适配器会过滤没有正文、没有工具调用，但含有 `reasoning_content` 的助手消息，即使结束原因是 `length`。对支持回传此类内容的提供商，这可能造成**后续请求的上下文信息丢失**。

### 7. RPC 模式与常规 CLI 的 MCP 参数不一致
**[#12874](https://github.com/earendil-works/pi/issues/12874)** · 1 条评论

Pi 1.8.0 常规 CLI 接受 `--strict-mcp-config` 和 `--mcp-config`，但 `--mode rpc` 会将它们识别为未知参数。该问题直接影响通过 RPC 嵌入 Pi 的宿主程序，反映出**不同入口之间配置能力需要保持一致**。

### 8. ANSI 解析可能误吞可见文本
**[#12872](https://github.com/earendil-works/pi/issues/12872)** · 1 条评论

反馈指出，`ansiCodeLength` 对 CSI 序列终止字符的处理不完整，可能继续扫描并吞掉后续可见文本。这不仅是视觉瑕疵，还可能影响**终端文本宽度计算与布局正确性**。

### 9. 框线字符与宽度缓存影响 TUI 性能
**[#12869](https://github.com/earendil-works/pi/issues/12869)** · 1 条评论

报告称，框线字符会使 `visibleWidth()` 回退到 `Intl.Segmenter`，而 512 条 FIFO 缓存在带框会话记录中容易抖动。该反馈提供了较具体的优化切入点：**常见非 ASCII 字符的快速路径与缓存策略**。

### 10. 仅执行扩展命令时缺失会话文件
**[#12864](https://github.com/earendil-works/pi/issues/12864)** · 1 条评论

用户报告，`pi -p "/some-command"` 可以执行成功并生成内存中的会话 ID，却不写入对应 `.jsonl`；派生子会话因此可能引用不存在的父记录。该问题影响**无头自动化的可追溯性、会话关联与故障排查**。

## 重要 PR 进展

本批数据仅有 **1 条 PR**，不补足为 10 条。

### OpenAI Responses API 工具结果格式归一化
**[#12877 — fix(ai): normalize tool result output for OpenAI Responses API](https://github.com/earendil-works/pi/pull/12877)**  
作者：`darkrei08`｜状态：`CLOSED`，未提供合并信息

该 PR 在 `openai-responses-shared` 中处理非数组或格式异常的工具结果内容，旨在避免上游返回 `input/*/output must be string or array` 校验错误。

**开发价值**：增强工具输出边界的容错性，减少扩展或工具返回异常结构时导致整个请求失败的情况。当前无法确认该改动是否已进入主分支或发布版本。

## 功能需求趋势

| 方向 | 社区信号与分析 | 相关条目 |
|---|---|---|
| **终端交互与性能** | 诉求同时覆盖编辑撤销恢复、原生滚动体验、字符宽度计算与 ANSI 正确性，说明 TUI 的日常操作成本仍是重要关注点。 | [可配置 redo #12876](https://github.com/earendil-works/pi/issues/12876)、[原生滚动 #12862](https://github.com/earendil-works/pi/issues/12862)、[宽度缓存 #12869](https://github.com/earendil-works/pi/issues/12869) |
| **长会话上下文管理** | 用户希望更灵活地展示推理过程，并探索归档式交接，降低长任务中上下文压缩带来的信息损失。 | [流式展示后折叠 thinking #12871](https://github.com/earendil-works/pi/issues/12871)、[归档交接扩展 #12866](https://github.com/earendil-works/pi/issues/12866)、[保留纯推理消息 #12880](https://github.com/earendil-works/pi/issues/12880) |
| **MCP 与嵌入式集成体验** | 需求不仅是连接成功，还包括授权失败可恢复、RPC 配置一致，以及工具名称错误时给出有效提示。 | [命名空间内工具建议 #12878](https://github.com/earendil-works/pi/issues/12878)、[RPC 参数 #12874](https://github.com/earendil-works/pi/issues/12874)、[OAuth 重试 #12873](https://github.com/earendil-works/pi/issues/12873) |
| **Agent 可控性与扩展 API** | 开发者希望限制无效重复工作，并让被拦截的工具调用携带结构化原因，便于模型和宿主程序采取后续动作。 | [重复工作防护 #12879](https://github.com/earendil-works/pi/issues/12879)、[`beforeToolCall` 返回 details #12861](https://github.com/earendil-works/pi/issues/12861) |
| **生态兼容与规模化配置** | 大型模型列表、较新 Node 类型定义和上游 API 校验，正在检验配置与 SDK 边界的稳健性。 | [模型启动性能 #12867](https://github.com/earendil-works/pi/issues/12867)、[Node 类型兼容 #12875](https://github.com/earendil-works/pi/issues/12875)、[工具输出归一化 PR #12877](https://github.com/earendil-works/pi/pull/12877) |

## 开发者关注点

- **让长任务更可靠**：长连接中断、重复工具调用与上下文丢失，都会放大无人值守任务的失败成本。建议重点跟踪 [#12865](https://github.com/earendil-works/pi/issues/12865)、[#12879](https://github.com/earendil-works/pi/issues/12879)、[#12880](https://github.com/earendil-works/pi/issues/12880)。
- **确保自动化接口行为一致、记录完整**：RPC 参数支持、扩展命令的会话落盘与拦截结果结构，是构建可靠宿主集成的基础。相关反馈：[#12874](https://github.com/earendil-works/pi/issues/12874)、[#12864](https://github.com/earendil-works/pi/issues/12864)、[#12861](https://github.com/earendil-works/pi/issues/12861)。
- **区分运行时兼容与类型兼容**：`path.PlatformPath` 在较新 `@types/node` 中移除，可能阻断启用 `skipLibCheck: false` 的消费者；即使运行正常，发布声明也可能使下游构建失败。详见 [#12875](https://github.com/earendil-works/pi/issues/12875)。
- **不要将关闭状态当作升级依据**：对于安全、凭据与数据完整性问题，应进一步核查关联提交、维护者说明和发布记录，再判断是否已解决。优先核查 [#12870](https://github.com/earendil-works/pi/issues/12870)、[#12873](https://github.com/earendil-works/pi/issues/12873)、[#12864](https://github.com/earendil-works/pi/issues/12864)。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报｜2026-12-07

> 数据来源：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)，统计范围为所提供的过去 24 小时更新记录。部分发布说明被截断；PR 评论数未提供，因此不据此判断讨论热度。

## 1. 今日速览

Qwen Code 发布 **v0.29.5**，主要亮点包括会话级 JavaScript REPL 运行时复用，以及可选的 Hosted Agent Shell 隔离配置。开发重心集中在**大规模会话性能、Hosted Agent 执行约束和发布链路可靠性**：Rust 索引优化已有落地，跨进程缓存仍在推进，而 Desktop 自动更新故障仍需关注。用户侧讨论最多的议题之一，是订阅周额度的可见性与机器可读查询接口。

## 2. 版本发布

| 版本 | 主要内容与注意事项 |
|---|---|
| [CLI v0.29.5](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.5) | JavaScript REPL Tool Mode 在同一活跃会话中复用 QuickJS 运行时，支持跨调用保留运行时状态；新增可选的 Hosted Agent Sessions 受限 Shell 配置。隔离细节在所给说明中被截断，需查看完整文档。 |
| [v0.29.5 Nightly](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.5-nightly.20261206.ca374af9) | 可见变更包括为扩展子代理强制执行 `maxTurns`。不过对应发布失败 Issue 仍开放，**存在 Release 记录不等于全部产物发布成功**。 |
| [v0.29.4 Nightly](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4-nightly.20261206.4ef193f0) | 可见变更包括将 Rust 会话扫描器设计标记为已实现；其余说明不完整。 |
| [TypeScript SDK v0.1.46](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.46) | 发布说明出现多段重复的 CLI 捆绑版本信息，包括 0.29.5 和 0.29.4，无法仅凭摘要确认最终捆绑版本。 |
| [Desktop v0.29.5](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.5) | 可见变更涉及旧版 transcript renderer 获取链路：引入代理、npm 镜像及已验证缓存，提高构建依赖获取可靠性。 |

**发布风险提示：**[正式版发布失败 #19291](https://github.com/QwenLM/qwen-code/issues/19291) 已关闭；[Nightly 发布失败 #19334](https://github.com/QwenLM/qwen-code/issues/19334) 仍开放。

## 3. 社区热点 Issues

以下综合用户影响、优先级和讨论量筛选；**所列 Issue 的 👍 均为 0**，评论数量不代表社区已形成共识。

| Issue | 状态 / 评论 | 为什么值得关注、社区反馈 |
|---|---|---|
| [#19337：显示订阅周额度使用量](https://github.com/QwenLM/qwen-code/issues/19337) | 开放 · 5 条 | 希望在 `/usage`、`/statusline` 中展示使用比例和重置时间，并提供类似 `qwen usage --json` 的接口。是本批次讨论最多的议题之一，兼顾交互体验与自动化监控。 |
| [#19309：恢复会话时未复用索引缓存](https://github.com/QwenLM/qwen-code/issues/19309) | 开放 · P2 · 5 条 | 大会话恢复仍从头构建 transcript 索引，直接影响 Web Shell 打开速度。同样获得本批次较高讨论量，缓存复用成为明确痛点。 |
| [#19312：Desktop 自动更新停留在 0.28.4](https://github.com/QwenLM/qwen-code/issues/19312) | 开放 · P1 · 2 条 | 报告称 OSS 镜像同步因 `403 InvalidAccessKeyId` 失败，导致已发布的新版本无法正常触达自动更新用户。影响范围较广，值得优先跟踪。 |
| [#19292：RPM 依赖元数据阻止 Fedora 45 安装](https://github.com/QwenLM/qwen-code/issues/19292) | 已关闭 · P1 · 3 条 | 即使运行时依赖满足，官方 RPM 仍无法安装。后续已延伸到跨发行版安装验证与签名议题，说明打包质量仍需持续治理。 |
| [#19346：完善 CI/CD 凭据隔离](https://github.com/QwenLM/qwen-code/issues/19346) | 开放 · P1 · 2 条 | 跟踪机器人工作流及发布流水线中剩余的凭据隔离、PAT 替换工作。属于供应链安全加固，并非已确认安全事件的通报。 |
| [#19315：减少 Java Session Store 热路径 SQL](https://github.com/QwenLM/qwen-code/issues/19315) | 开放 · P2 · 3 条 | 将 Hosted 请求成本分析推进到数据库层，已有配套 PR。当前语句数主要来自代码分析，不能等同于压测收益。 |
| [#19307：大型 attribution 快照触发慢速 JS 扫描](https://github.com/QwenLM/qwen-code/issues/19307) | 已关闭 · P2 · 3 条 | 普通会话也可能退出 Rust 快路径，拖慢会话列表加载。体现出性能优化不仅要新增快路径，也要提高实际命中率。 |
| [#19308：用 Rust 加速冷会话产物库扫描](https://github.com/QwenLM/qwen-code/issues/19308) | 开放 · P2 · 2 条 | 希望复用跨平台 Rust helper，并为异常、符号链接和不支持的输入保留 JS 回退，平衡冷启动速度与兼容性。 |
| [#19329：限制 VS Code Node 探测总耗时](https://github.com/QwenLM/qwen-code/issues/19329) | 开放 · P2 · 2 条 | 同步探测多个 Node 候选可能阻塞共享 extension-host 线程。已标记 `ready-for-agent`，适合承担边界明确的修复工作。 |
| [#19279：ToolMessage 文本过滤边界不足](https://github.com/QwenLM/qwen-code/issues/19279) | 开放 · P3 · 2 条 | 关注代理名称、任务描述及终止原因等文本仅经过 ANSI 控制码过滤的问题，涉及模型或代理输出进入终端 UI 时的安全边界。 |

## 4. 重要 PR 进展

> 除明确有合并依据的条目外，`CLOSED` 仅表示关闭，不自动视为已合并；开放 PR 的功能也不应视为已进入发行版。

| PR | 进展 | 功能或修复内容 |
|---|---|---|
| [#19325：Rust 单遍 SHA-256 与并行增量校验](https://github.com/QwenLM/qwen-code/pull/19325) | **已合并**，有后续 Issue 佐证 | 将前缀哈希计算并入 Rust transcript 裁剪的同一次磁盘读取，并为大会话引入并行分块校验，减少重复读取。 |
| [#19326：移除会话服务主线程同步 I/O](https://github.com/QwenLM/qwen-code/pull/19326) | **已合并**，有后续 Issue 佐证 | 优化目录缓存、sidecar 补充读取与重启恢复路径，降低大型工作区阻塞 Node.js 事件循环的风险。 |
| [#19350：持久化跨进程 transcript 索引缓存](https://github.com/QwenLM/qwen-code/pull/19350) | 开放 | 增加有容量边界、带版本的磁盘缓存，让父 daemon 与工作区子进程共享索引，减少跨进程重复构建。 |
| [#19352：加固 JS 回退哈希路径](https://github.com/QwenLM/qwen-code/pull/19352) | 开放 | 处理大增量数据退出 Rust 快路径后的重复哈希问题，并对齐 JS 前缀读取器的防护逻辑。 |
| [#19353：157 个 CLI 文件迁移至 core 子路径导入](https://github.com/QwenLM/qwen-code/pull/19353) | 开放 | 减少通过 core 根 barrel 导入运行时值，收缩旧导入方式的 ESLint 豁免范围；实际性能收益仍待验证。 |
| [#19354：删除 headless 旧代理循环](https://github.com/QwenLM/qwen-code/pull/19354) | 开放 | 在 `-p`、stream-json 已默认使用共享循环和事件总线内核后，清理遗留实现，减少双轨维护负担。 |
| [#19355：按已存储截止时间结束 Hosted 请求](https://github.com/QwenLM/qwen-code/pull/19355) | 开放 | 避免调用方发现请求已送达后再额外等待一个完整超时周期，使等待行为与数据库记录的 deadline 一致。 |
| [#19328：每次 Hosted 事件推送只读取一次 Turn](https://github.com/QwenLM/qwen-code/pull/19328) | 开放 | 将事件摄取流程中的 Turn 读取从三次减少到一次，是 Java Session Store 热路径优化的具体落点。 |
| [#19356：临时 runner 管理器支持 SSH Docker](https://github.com/QwenLM/qwen-code/pull/19356) | 开放 | 支持由独立可信控制机通过 SSH 管理远端 Docker，并兼顾不自带 `flock` 的 macOS 主机。 |
| [#19357：加固独立 PR 验证克隆工具](https://github.com/QwenLM/qwen-code/pull/19357) | 开放 | 校验自动加深克隆后的结果、引入 PID 感知的 staging 清理，并完善缓存深度追踪，提高本地验证可靠性。 |

## 5. 功能需求趋势

1. **会话性能成为最密集的工程方向。**  
   优化覆盖列表扫描、冷产物扫描、恢复索引、哈希校验和主线程 I/O；关注点正从单一算法提速扩展到完整访问链路。参见 [#19309](https://github.com/QwenLM/qwen-code/issues/19309)、[#19308](https://github.com/QwenLM/qwen-code/issues/19308)、[#19310](https://github.com/QwenLM/qwen-code/issues/19310)。

2. **Hosted Agent 更重视执行边界与运行成本。**  
   数据库访问次数、超时语义、外部专家委派的拒绝测试及幂等顺序共同指向可预测的服务端行为。参见 [#19315](https://github.com/QwenLM/qwen-code/issues/19315)、[#19345](https://github.com/QwenLM/qwen-code/issues/19345)。

3. **安装、分发与供应链可信度持续升温。**  
   自动更新、RPM 安装验证、Linux 包签名和 CI 凭据隔离形成一组相互关联的需求。参见 [#19312](https://github.com/QwenLM/qwen-code/issues/19312)、[#19304](https://github.com/QwenLM/qwen-code/issues/19304)、[#19303](https://github.com/QwenLM/qwen-code/issues/19303)。

4. **可观测性与记录可解释性受到关注。**  
   用户既希望知道订阅额度消耗，也希望在保存的压缩历史中区分系统生成的合成确认消息。参见 [#19337](https://github.com/QwenLM/qwen-code/issues/19337)、[#19317](https://github.com/QwenLM/qwen-code/issues/19317)。

5. **IDE 与 Web Shell 正进入细节打磨阶段。**  
   Node 探测耗时、版本管理器工作目录差异，以及未触发定时任务的空会话展示，体现出对稳定性和信息密度的要求。参见 [#19329](https://github.com/QwenLM/qwen-code/issues/19329)、[#19330](https://github.com/QwenLM/qwen-code/issues/19330)、[#19333](https://github.com/QwenLM/qwen-code/issues/19333)。

本批次数据中，**没有明确的新模型支持热点**，不宜将其列为今日主要趋势。

## 6. 开发者关注点

- **“优化存在，但真实工作区仍可能走慢路径。”** Rust 回退、索引缓存未复用、同步 I/O 等问题，说明端到端性能和边界场景比单点提速更关键。参见 [#19307](https://github.com/QwenLM/qwen-code/issues/19307)、[#19309](https://github.com/QwenLM/qwen-code/issues/19309)。
- **“版本已发布，不代表用户能顺利升级。”** 自动更新镜像故障、Nightly 发布失败与 RPM 安装问题，需要分别验证，不能只看 Release 标签。参见 [#19312](https://github.com/QwenLM/qwen-code/issues/19312)、[#19334](https://github.com/QwenLM/qwen-code/issues/19334)。
- **“环境探测不应拖慢 IDE，也不应选错 Node。”** 开发者需要有总耗时上限、且与实际启动目录一致的运行时解析行为。参见 [#19329](https://github.com/QwenLM/qwen-code/issues/19329)、[#19330](https://github.com/QwenLM/qwen-code/issues/19330)。
- **“修复合并后，还要补齐回退、测试和安全边界。”** 多个后续任务聚焦有界读取、失败时拒绝执行、回归测试及验证工具加固，显示维护重点正在转向长期可靠性。参见 [#19340](https://github.com/QwenLM/qwen-code/issues/19340)、[#19345](https://github.com/QwenLM/qwen-code/issues/19345)、[#19349](https://github.com/QwenLM/qwen-code/issues/19349)。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-07｜统计范围：所提供的过去 24 小时更新数据**

> **数据说明**：来源标注为 `Hmbown/DeepSeek-TUI`，但条目均指向 `codewhale-hq/Codewhale`，以下按条目实际仓库生成链接，仓库关系待核实。仅提供 6 条 Issue，因此全部收录，不补足为 10 条；PR 的 `CLOSED` 不等于已合并，本文不将其视为已发布功能。

## 一、今日速览

今日重点集中在 **MCP Apps 交互能力、多代理隔离与协作，以及模型适配和终端体验修复**；过去 24 小时无新 Release。中文显示与文档贡献持续推进，同时 Runtime API 自动化权限受阻、安全扫描无法读取告警，是需要优先跟进的风险信号。

本次数据包含 **6 条 Issue 更新、31 条 PR 更新**，其中仅展示了 20 条 PR 的详情。

## 二、社区热点 Issues

现有 Issue 为 **5 条开放、1 条关闭**。互动总体较少：仅 #7702 有 1 条评论，其余均为 0；全部点赞为 0，尚不能据此判断广泛社区共识。

| Issue | 核心问题与重要性 | 状态与社区反应 |
|---|---|---|
| [#7702 自动化权限无法通过 Runtime API 使用](https://github.com/codewhale-hq/Codewhale/issues/7702) | 携带 `allow_shell`、`trust_mode` 或 `auto_approve` 等权限设置时，创建、编辑被拒绝，已保存记录也可能暂停且无法运行。影响 API 驱动的自动化流程，需厘清安全限制与预期能力之间的边界。 | **开放**；1 条评论，为本批唯一有评论的 Issue。 |
| [#7728 CJK 显示宽度与截断错误](https://github.com/codewhale-hq/Codewhale/issues/7728) | 审批卡片、代理列表、阶段条及技能管理器仍存在字符数与终端列宽混用，导致中文环境下错位或过度截断。直接影响中文 TUI 可读性。 | **关闭**；0 评论、0 赞。关联 PR #7729 也已关闭，但数据未说明是否合并。 |
| [#7724 桌面与共享 Web UI 的贡献边界不清](https://github.com/codewhale-hq/Codewhale/issues/7724) | 外部贡献者难以判断公开仓库与独立 Desktop、共享 Web UI 等代码的范围。明确边界有助于减少无效构建和错误提交。 | **开放**；0 评论、0 赞。已有开放 PR #7732 跟进。 |
| [#7722 安全巡检无法读取告警](https://github.com/codewhale-hq/Codewhale/issues/7722) | 缺少 `GITHUB_CODEWHALE_SECURITY_PAT`，默认集成令牌也无权读取代码扫描与 Dependabot 告警。**告警数量未知，而不是零**，当前属于安全可观测性缺口。 | **开放**；机器人提交，0 评论、0 赞。尚无人工处置反馈可见。 |
| [#7721 Kimi MFJS 白名单超出公开契约](https://github.com/codewhale-hq/Codewhale/issues/7721) | 白名单包含 `$id`、`anyOf`、长度及数值约束等公开契约外关键字，需要明确兼容策略，避免工具 Schema 在不同服务端出现不一致行为。 | **开放**；0 评论、0 赞，属于待决策的协议兼容问题。 |
| [#7720 自定义基础提示词后权威回顾仍引用旧章节](https://github.com/codewhale-hq/Codewhale/issues/7720) | 覆盖基础提示词的 constitution 部分后，回合结束提示仍引用原有 `Whose word wins` 章节，可能造成指令依据悬空。影响提示词定制的一致性。 | **开放**；0 评论、0 赞，暂无解决进展可见。 |

## 三、重要 PR 进展

以下从已展示的 20 条 PR 中选取 10 条。除 #7732 外，其余均标记为 **CLOSED，合并状态未知**；评论数字段均为 `undefined`，无法判断讨论热度。

| PR | 功能或修复内容 | 技术价值 |
|---|---|---|
| [#7734 支持 SEP-1865 MCP Apps](https://github.com/codewhale-hq/Codewhale/pull/7734) | 为 Engine 与 Runtime API 增加 `ui://` 应用元数据、仅供应用使用的工具隔离及运行时路由支持。 | 为 Desktop 与 Web 渲染交互式 MCP 应用视口提供基础，是本批最值得关注的能力扩展。 |
| [#7733 子代理继承 worktree 隔离](https://github.com/codewhale-hq/Codewhale/pull/7733) | 隔离属性沿派生链继承，隔离写入声明按所属 worktree 串行协调。 | 减少嵌套代理越界写入及并发文件冲突。 |
| [#7718 中断代理不再阻塞后续写入](https://github.com/codewhale-hq/Codewhale/pull/7718) | 调整写入声明存活判断，排除已中断的关联代理。 | 避免失效写锁持续阻塞其他代理，与 #7733 共同改善多代理协作可靠性。 |
| [#7731 Shell 流式输出维护持久 UTF-8 解码状态](https://github.com/codewhale-hq/Codewhale/pull/7731) | 跨轮询保留解码状态，并处理流结束、尾部对齐及截断边界。 | 降低多字节字符跨数据块时出现乱码或字符丢失的风险。 |
| [#7735 Windows Shell 解码增加 ACP 回退](https://github.com/codewhale-hq/Codewhale/pull/7735) | 完整缓冲区解码路径在严格 UTF-8 失败后，回退到 Windows ANSI 代码页。 | 改善非 UTF-8 本地命令输出兼容性；该修复不应被理解为覆盖所有流式解码路径。 |
| [#7729 修复 CJK 对齐与截断](https://github.com/codewhale-hq/Codewhale/pull/7729) | 四处 TUI 界面改用显示宽度感知的填充与中文友好截断。 | 针对 #7728，改善审批信息和代理状态在中文环境下的呈现。 |
| [#7730 区分模型与运行时终止错误](https://github.com/codewhale-hq/Codewhale/pull/7730) | 引入内部 `TurnErrorSource { Model, Runtime }` 分类并记录到回合状态。 | 为故障归因和后续差异化处理提供更清晰的基础。 |
| [#7715 对齐 Kimi MFJS Schema 资源预算](https://github.com/codewhale-hq/Codewhale/pull/7715) | 将五项资源预算常量对齐 Moonshot 公开参考校验器，并更新测试。 | 降低本地校验与供应商限制不一致的风险；不代表 #7721 的关键字白名单问题已解决。 |
| [#7714 Anthropic 网关通道原样传递工具 Schema](https://github.com/codewhale-hq/Codewhale/pull/7714) | 按路由区分 Schema 投影策略，避免所有 Anthropic 通道统一采用根结构扁平化。 | 减少网关工具定义被不必要改写引起的兼容性问题。 |
| [#7732 明确 Desktop 与共享 Web 的贡献边界](https://github.com/codewhale-hq/Codewhale/pull/7732) | 更新 `CONTRIBUTING.md` 与 `docs/WEB.md`，说明仓库范围及访问条件。 | **开放**；直接回应 #7724，有助于改善外部贡献者上手体验。 |

## 四、功能需求趋势

以下主要依据全部 6 条 Issue 提炼，代表当前问题方向，而非按点赞验证的需求排名。

- **自动化能力与安全授权需要一致的契约**：Runtime API 需要清晰区分不支持的权限、配置错误与安全策略拒绝，避免记录“可保存却不可运行”。[Issue #7702](https://github.com/codewhale-hq/Codewhale/issues/7702)
- **中文体验从翻译延伸到终端渲染正确性**：需求不仅是界面中文化，也包含显示列宽、无空格文本截断等底层适配。[Issue #7728](https://github.com/codewhale-hq/Codewhale/issues/7728)
- **模型工具协议趋向精细化、供应商特定适配**：MFJS 白名单争议显示，Schema 支持范围需要可验证的契约，而不是仅追求“尽量兼容”。[Issue #7721](https://github.com/codewhale-hq/Codewhale/issues/7721)
- **可定制性需要配套一致性保障**：替换基础提示词后，依赖原始结构的系统提示也应同步调整。[Issue #7720](https://github.com/codewhale-hq/Codewhale/issues/7720)
- **贡献与运维基础设施成为维护重点**：仓库边界和安全扫描授权看似外围问题，却直接影响贡献效率和风险发现能力。[Issue #7724](https://github.com/codewhale-hq/Codewhale/issues/7724) · [Issue #7722](https://github.com/codewhale-hq/Codewhale/issues/7722)

## 五、开发者关注点

1. **优先确认自动化阻塞的影响范围**  
   使用 Runtime API 管理任务的开发者，应关注权限配置是否在创建、编辑和执行阶段保持一致。[#7702](https://github.com/codewhale-hq/Codewhale/issues/7702)

2. **不要把安全扫描不可用理解为无告警**  
   当前首先需要恢复告警读取能力，再评估漏洞规模；现有数据不足以判断安全状况。[#7722](https://github.com/codewhale-hq/Codewhale/issues/7722)

3. **多代理工作流应重点回归中断和嵌套派生场景**  
   隔离继承与写入声明释放同时发生调整，建议验证嵌套 worktree、代理中断后的后续写入及并发任务行为。[#7733](https://github.com/codewhale-hq/Codewhale/pull/7733) · [#7718](https://github.com/codewhale-hq/Codewhale/pull/7718)

4. **跨平台文本处理仍是兼容性痛点**  
   中文终端显示、流式 UTF-8 边界和 Windows 本地编码分别需要验证，单一修复不能替代完整回归。[#7729](https://github.com/codewhale-hq/Codewhale/pull/7729) · [#7731](https://github.com/codewhale-hq/Codewhale/pull/7731) · [#7735](https://github.com/codewhale-hq/Codewhale/pull/7735)

**总体判断**：本批动态以可靠性与兼容性修补为主，MCP Apps 是显著的能力扩展方向；实际采用前，应继续确认相关 PR 的合并状态及后续版本发布。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*