# AI CLI 工具社区动态日报 2026-12-09

> 生成时间: 2026-12-09 07:53 UTC | 覆盖工具: 9 个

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
**日期：2026-12-09｜依据所提供的社区动态摘要**

> **口径说明：**“活跃度”指本次窗口内提供的更新记录，不代表新增数量、用户规模或市场份额。部分项目仅提供详情样本；Issue 属于用户反馈，关闭不等于修复，PR 关闭也不等于合并。Pi、DeepSeek TUI 的仓库路径及部分记录时间存在差异，横向比较需谨慎。

## 1. 生态全景

AI CLI 正从单会话编码助手，演进为连接本地、云端、IDE 与业务工具的代理执行平台。竞争重点不仅是模型与工具数量，更包括**任务能否可靠完成、状态能否恢复、权限能否解释、结果能否核验**。MCP 已成为多个生态的共同基础设施，但配置保真、凭据管理和工作区边界仍需补强。与此同时，长会话和多任务使用暴露出压缩、历史索引、状态持久化与成本控制问题，说明工程可靠性正在成为选型中的重要分水岭。

## 2. 各工具活跃度对比

| 工具 | Issues：窗口数量 / 已提供详情 | PR：窗口数量 / 已提供详情 | Release 情况 |
|---|---:|---:|---|
| **Claude Code** | 50 / 30 | 仅提供 1 条 | **1 个**：v2.1.340，企业 effort 锁定及特定组织 Google 登录 |
| **OpenAI Codex** | 提供 30 条，总量未注明 | 提供 20 条，总量未注明 | **8 个**：0.175.0 正式版及 7 个预发布版本 |
| **Gemini CLI** | 5 / 5 | 17 / 17 | **3 个**：稳定版、preview、nightly 各 1 个 |
| **GitHub Copilot CLI** | 8 / 8 | 1 / 1 | **5 个**：v1.0.123，以及 v1.0.124-0 至 -3 |
| **Kimi Code CLI** | 0 | 0 | 摘要称过去 24 小时无活动 |
| **OpenCode** | 50 / 30 | 50 / 20 | **4 个**：v2.5.0，以及原生 Rust 客户端 3 个预览版 |
| **Pi** | 提供 20 条 | 提供 7 条 | 未提供新版本 |
| **Qwen Code** | 50 / 30 | 50 / 20 | **4 个**：CLI 正式版、preview、nightly，以及 TypeScript SDK |
| **DeepSeek TUI*** | 提供 1 条 | 提供 2 条 | 未提供新版本 |

\* DeepSeek TUI 条目实际指向 `codewhale-hq/Codewhale`，且更新时间均为 12 月 8 日；Pi 部分记录也来自 12 月 8 日，链接指向 `earendil-works/pi`。

**数据解读：**
- 在明确给出窗口总数的项目中，**OpenCode、Qwen Code 的更新记录最多**，均为 50 条 Issue、50 条 PR；但两者仅分别提供 30/20 条详情，不宜据此精确排名。
- **Codex 发布条目最多**，但 8 个版本中有 7 个是预发布版本；发布次数不等于稳定功能增量。
- Release 数量包含 SDK、nightly 和预览客户端，不能直接作为产品成熟度指标。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与共性 |
|---|---|---|
| **执行结果可验证** | Claude Code、Codex、Copilot CLI、Qwen Code、Pi | CRM 操作、测试声明、日历保存、多模态产物完整性和任务 `done` 判定，均指向：**工具返回成功不代表业务结果正确**。 |
| **长会话治理与恢复** | Claude Code、Codex、OpenCode、Pi、Qwen Code | 压缩后保留关键消息和排队指令、检测压缩循环、小上下文模型切换恢复，以及大会话增量索引与流式导出。 |
| **MCP 配置与安全治理** | Gemini CLI、Codex、Copilot CLI、OpenCode、Pi、Qwen Code | 保留环境变量引用、展示配置来源、传递工作目录和身份、管理 OAuth 刷新、复用连接，以及统一工作区信任判断。 |
| **多会话与远程任务编排** | Claude Code、Codex、OpenCode、Pi、Qwen Code | 云端任务回传、脚本化执行、准确的活动状态、持久化唤醒、并发恢复和独立运行记录。 |
| **跨平台与无人值守运行** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Qwen Code | Windows 沙箱与文件访问、WSL PATH、macOS EDR、Linux 安装更新、容器 npm/npx 可用性等环境差异。 |
| **成本与额度可预测性** | Claude Code、Codex、OpenCode | 配额周期解释、额度重置后恢复、账单 Token 与上下文 Token 分离，以及 Agent 步数限制。 |
| **交互与状态连续性** | Codex、Copilot CLI、OpenCode、Pi | 切换会话保留草稿和视图、权限提示不阻塞、粘贴不误提交、标签及撤销状态可靠持久化。 |

其中最值得优先投入的是**结果核验、恢复路径和权限边界**：这三项决定工具是否适合接入生产工作流，而不只是用于交互式辅助。

## 4. 差异化定位分析

以下是基于本期更新的定位观察，不代表各产品完整能力边界。

| 工具 | 功能侧重与技术路线 | 更匹配的用户或场景 |
|---|---|---|
| **Claude Code** | 企业托管设置、组织认证持续完善；社区诉求向 Projects 上下文复用、本地—云端协作延伸 | 重视组织治理、项目知识管理和复杂代理工作流的团队 |
| **Codex** | `codex exec --cloud`、JSON 流与线程恢复加强云端自动化；同时完善 TUI 多会话和宿主工具策略 | 希望把代理任务接入脚本、远程执行及自定义宿主系统的开发团队 |
| **Gemini CLI** | 本期聚焦 MCP 配置、路径语义、遥测隐私和容器环境，偏重基础工具链正确性 | 重视终端、容器和 MCP 集成可控性的开发者 |
| **Copilot CLI** | 工作区信任、跨操作系统沙箱和交互体验并进；程序化工具调用为可选能力 | 需要与 VS Code 工作区流程衔接、重视权限交互及跨平台配置的团队 |
| **OpenCode** | 共享服务端、多客户端路线；远程 MCP 池化已发布，Rust 原生 TUI 处于预览阶段 | 重视插件扩展、多目录、多会话及客户端选择的用户 |
| **Pi** | RPC、持久化任务和账户插件基础设施突出，强调可嵌入和生命周期管理 | 构建自定义 IDE、桌面客户端、自动化代理宿主的集成开发者 |
| **Qwen Code** | `qwen serve`、Hosted Session、Runtime Broker、Web Shell 与 SDK 共同推进服务化部署 | 常驻、多会话、托管运行及 Web 嵌入场景 |
| **DeepSeek TUI*** | 本批内容主要是模型目录、OpenAI 兼容服务商描述符和 Rust 依赖维护 | 当前证据更适合判断接入与维护方向，不足以确定整体定位 |
| **Kimi Code CLI** | 本窗口无活动 | 无法据此判断产品路线或适配场景 |

## 5. 社区热度与成熟度

### 活跃度：区分“更新密集”与“讨论热烈”
- **更新密集：**OpenCode、Qwen Code 均报告 50 条 Issue 和 50 条 PR 更新；Claude Code 也有 50 条 Issue 更新。
- **发布密集：**Codex、Copilot CLI，以及 OpenCode 原生 TUI 体现较快迭代节奏。
- **不能确认广泛热度：**所展示 Issue 的最高评论数大致为 **3–5 条**，点赞多为 0；缺少 PR 评论数据，也不能衡量评审参与深度。

### 成熟度：呈现的是不同维度，而非统一排名
- **企业治理能力：**Claude Code 的管理员配置锁定，是较明确的组织治理建设信号。
- **自动化接口能力：**Codex 的云端脚本入口、Pi 的 RPC、Qwen Code 的托管运行体系，反映出向平台化演进。
- **新架构仍需验证：**OpenCode Rust TUI 明确处于预览阶段；Copilot CLI 程序化工具调用默认关闭，均不宜直接视为成熟默认路径。
- **生产可靠性仍是共性短板：**各生态都出现状态错误、静默失败、恢复异常或环境兼容报告。不过，当前样本不足以判断发生率，更不能据此排出稳定性名次。

**结论：活跃度较高说明维护与需求输入密集，不必然说明更稳定；Issue 较少或单日无活动，也不等于产品停滞。**

## 6. 值得关注的趋势信号

### ① 代理质量评估正在从“回答质量”转向“可审计交付”
Claude Code 的业务操作、Codex 的测试声明、Qwen Code 的截断产物都表明，仅检查助手总结已不够。

**开发者参考：**把实际命令、退出码、关键输出、产物完整性和执行后读取回验纳入验收；不可逆操作应有预览、备份与人工确认。

### ② CLI 正成为分布式代理系统的入口
云端线程、远程运行时、常驻 daemon、Web Shell 和持久化任务同时出现。任务可能在多个进程、设备和客户端间流转，单纯显示“运行中/已完成”已不足以解释状态。

**开发者参考：**选型时验证任务 ID、状态机、取消语义、断连重连、超时后查询及恢复能力；不要把客户端超时直接等同于任务失败。

### ③ MCP 的竞争重点转向治理，而非连接数量
连接池化解决资源效率，变量占位符与 OAuth 管理解决凭据安全，配置来源和工作区信任则解决可解释性。

**开发者参考：**建立 MCP 清单，记录服务来源、权限范围、配置作用域、凭据生命周期和跨工作区行为；尤其检查配置编辑是否意外落盘敏感值。

### ④ 长上下文不再只是模型窗口问题
OpenCode 的压缩循环、Pi 的模型切换死锁、Qwen Code 的历史解析与导出，分别暴露模型调用、状态恢复和数据处理层面的瓶颈。

**开发者参考：**用真实长会话测试压缩、恢复、切换模型和导出，关注端到端延迟、内存与费用，而非仅比较上下文窗口大小。

### ⑤ 安全机制的可用性成为生产部署前提
权限提示无法确认、信任状态不一致、无人登录沙箱失败，说明“有沙箱”不代表“能可靠地安全运行”；社区恶意修复指令则增加了工具之外的供应链风险。

**开发者参考：**将权限拒绝、低高度终端、无人值守、重启恢复等失败路径纳入回归，并禁止未经审查地执行 Issue 评论中的下载执行命令。

---

**决策建议：**本期不宜选出单一“最佳工具”。企业治理重点考察 Claude Code；云端脚本自动化重点评估 Codex；嵌入式宿主与服务化运行可分别观察 Pi、Qwen Code；多客户端和插件路线可关注 OpenCode。无论选择哪一款，都应以**真实环境中的可验证执行、故障恢复和权限隔离测试**作为上线门槛，而不是以发布频率或功能清单替代验证。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-09｜基于所提供的 PR 与 Issue 样本**

> **数据说明：**所有 PR 的评论数均为 `undefined`、👍 均为 0，因此无法验证 PR 的真实热度排名或“评论活跃度”。下文按**关联 Issue 的关注度、问题影响面及提交内容**整理重点观察名单，不代表定量排名。展示的 PR 全部为 **OPEN**，未提供是否为 Draft 的信息；提交方案也不等于已经落地。

## 1. 热门 Skills 排行：7 个重点观察项

| Skill / PR | 功能与本次动态 | 社区关注焦点 | 当前状态 |
|---|---|---|---|
| **skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 用于创建、评估和优化 Skills；本次修复触发评估隔离、Windows 子进程兼容及运行失败处理。 | **评估结果是否可信**。相关 [#556](https://github.com/anthropics/skills/issues/556) 有 13 条评论，[#1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论；用户报告零触发率、并行评估误判。不能据此认定该 PR 已解决全部相关问题。 | **OPEN**；更新于 09-16 |
| **webapp-testing** · [#1980](https://github.com/anthropics/skills/pull/1980) | 支持 Web 应用测试及测试服务器启动；本次拟避免使用 `shell=True`。 | **Agent 执行命令的安全边界**：降低未净化命令字符串进入系统 Shell 所带来的命令注入风险。 | **OPEN**；更新于 11-01 |
| **docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 支持 Word 文档处理；本次将 LibreOffice 超时明确报告为错误，并验证修订标记是否真正清除。 | **避免“假成功”与交付损坏文档**。另有 [#2018](https://github.com/anthropics/skills/issues/2018) 报告合并文本片段后生成无效 XML，说明输出完整性是持续痛点。 | **OPEN**；更新于 11-01 |
| **xlsx** · [#2019](https://github.com/anthropics/skills/pull/2019) | 支持电子表格处理与重算；本次补充工作表级命名及别名解析，减少外部链接风险漏检。 | **复杂工作簿的正确性与可移植性**。相关生态还有 Windows 环境崩溃报告 [#1120](https://github.com/anthropics/skills/issues/1120)，有 5 条评论。 | **OPEN**；更新于 11-03 |
| **mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742) | 支持 MCP 集成开发；本次适配 `mcp>=2` 的客户端导入名称及自定义 HTTP Header 配置方式。 | **上游 SDK 升级兼容性**：已有工作流能否持续连接并正确传递认证等 Header。PR 标注修复 [#1668](https://github.com/anthropics/skills/issues/1668)。 | **OPEN**；更新于 10-08 |
| **notion-spec-to-implementation 等新增 Skills** · [#1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆解为实施任务、验收标准及进度跟踪；同一 PR 还提交了简历量化审计 Skill。 | **从规格到执行的工作流闭环**。这是值得观察的新增方向，但现有数据无法确认讨论热度。 | **OPEN**；更新于 10-15 |
| **md2video-audio** · [#1703](https://github.com/anthropics/skills/pull/1703) | 提议将 Markdown 经由幻灯片流程转换为带配音的 MP4 视频。 | **内容生产自动化与多模态交付**。摘要中的“零成本”“专业级”等属于提交者描述，尚无验证数据。 | **OPEN**；更新于 09-15 |

**整体信号：**重点提交不只是新增能力，更集中于现有 Skills 的兼容性、安全性、评估可信度与输出验证。

## 2. 社区需求趋势

### ① 安全治理与可信分发：讨论最集中的议题
[#492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论、3 个赞**位居已展示 Issues 首位，关注社区 Skill 使用 `anthropic/` 命名空间可能造成的官方身份混淆与信任边界滥用。

这更偏向**生态治理基础设施**，而非单个新 Skill。治理类 Skill 本身也曾被提出，例如已关闭的 [agent-governance 提案 #412](https://github.com/anthropics/skills/issues/412)，涉及策略执行、威胁检测与审计；关闭不代表已实现。

### ② 企业级共享与生命周期管理
[#228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个赞**，要求组织内直接共享 Skills，减少下载、转发、手动上传的步骤。

结合 [重复安装问题 #189](https://github.com/anthropics/skills/issues/189)（6 条评论、9 个赞），需求已从“个人能使用”延伸到**团队分发、安装去重与统一管理**。

### ③ 更可靠的 Skill 触发、评估与上下文利用
[#556](https://github.com/anthropics/skills/issues/556) 和 [#1352](https://github.com/anthropics/skills/issues/1352) 反映触发评估失真；[#2064](https://github.com/anthropics/skills/issues/2064) 指出描述没有解释“何时使用”；[#1487](https://github.com/anthropics/skills/issues/1487) 则报告一次加载约 156k tokens。

共同诉求是：**该触发时能触发，评估结果可信，加载内容足够精简。**

### ④ 长任务记忆与交付质量门禁：明确的新 Skill 方向
- [compact-memory #1329](https://github.com/anthropics/skills/issues/1329)：**10 条评论**，提议用紧凑符号表示长期 Agent 状态，降低记忆开销。
- [Reasoning Quality Gate #1385](https://github.com/anthropics/skills/issues/1385)：**8 条评论**，提出任务前校准、对抗性审查和交付验证三阶段流程。

这说明社区希望 Skills 不只是“教会一种工具”，还能够**约束整个任务执行过程、提高最终结果可靠性**。

### ⑤ 文档自动化：从“生成文件”走向“验证文件”
[xlsx Windows 崩溃 #1120](https://github.com/anthropics/skills/issues/1120) 与 [docx 无效 XML #2018](https://github.com/anthropics/skills/issues/2018) 表明，跨平台运行、格式完整性和错误报告比单纯扩展生成能力更迫切。

**样本边界：**现有 Issues 不足以证明“代码审查”或“测试生成”是最热门新增方向；此外，[账号邮箱修改 #1143](https://github.com/anthropics/skills/issues/1143) 虽有 21 个赞，但属于平台账户需求，不宜计入 Skills 需求排行。

## 3. 高潜力待合并 Skills / 改进

无法依据缺失的评论数识别“评论活跃 PR”，也没有维护者审批或合并计划可用于预测近期落地。以下按**需求明确度与修复边界**列为优先跟踪项：

| 待合并 PR | 值得关注的原因 | 判断边界 |
|---|---|---|
| [skill-creator #1298](https://github.com/anthropics/skills/pull/1298) | 对应高讨论度的触发评估问题，关系到其他 Skills 的优化是否建立在正确指标上。 | 涉及并行、Windows 和失败分类，仍需充分回归测试。 |
| [webapp-testing #1980](https://github.com/anthropics/skills/pull/1980) | 安全目标明确，直接针对 Shell 命令执行风险。 | 需兼顾现有命令链用法，不能仅凭标题判断安全问题已彻底解决。 |
| [docx #1792](https://github.com/anthropics/skills/pull/1792) | 增加超时错误与结果验证，能直接改善文档交付可信度。 | 尚未合并，不能视为当前版本已有保障。 |
| [pptx #1975](https://github.com/anthropics/skills/pull/1975) | 提前拒绝非法 `--cols` 参数，修改边界较小；**12-06** 仍有更新，是展示 PR 中较新的活动信号。 | 最近更新不等于维护者承诺合并。 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能演示能力”走向“可安全分发、可靠触发、低成本运行并验证交付”的生产级工作流——信号集中体现在 [可信分发 #492](https://github.com/anthropics/skills/issues/492)、[组织共享 #228](https://github.com/anthropics/skills/issues/228) 和 [评估可靠性 #556](https://github.com/anthropics/skills/issues/556)。**

---

# Claude Code 社区动态日报
**日期：2026-12-09**  
**数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

> 数据口径：过去 24 小时内有 50 条 Issue 更新，本日报基于提供的 30 条详情分析；PR 数据仅有 1 条。用户报告不等于已确认缺陷，Issue 关闭也不代表已修复。

## 1. 今日速览

Claude Code 发布 **v2.1.340**，重点是企业管理：支持管理员锁定 effort level，并为特定 Vertex AI 企业组织增加 Google 登录。社区反馈集中在**高风险操作的执行与验证、桌面端稳定性，以及 Projects 与云端协作体验**；另有一项待合并 PR，拟自动隐藏伪装成修复方案的恶意 PowerShell 评论。

## 2. 版本发布

### [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)

- **新增 `lockedEffortLevel` 托管设置**：管理员可锁定组织的 effort level，使相关配置能够统一执行。
- **新增特定企业场景的 Google 登录**：在 Anthropic Enterprise Admin Console 管理、且使用 Vertex AI 的组织，可通过 `/login` 使用 Google 登录。

**开发者影响：**本次已提供的更新主要面向企业配置治理和认证体验，不宜据此判断下述社区问题已被修复。提供的 release 说明第二项末尾有截断，具体适用条件应以完整说明为准。

## 3. 社区热点 Issues

以下按潜在影响和开发相关性筛选，**不是按讨论热度排序**。这 10 条均为 OPEN；除用量显示问题有 3 条评论外，其余均为 0 评论，全部为 0 👍，暂未形成充分的社区交叉验证。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| **[#115702：CRM 不可逆合并未遵守约定步骤](https://github.com/anthropics/claude-code/issues/115702)** | 用户称，生产 CRM 合并未按约定先迁移较新字段、保存被覆盖值，并将未经验证的结果报告为符合预期。涉及**不可逆操作前置检查、备份及结果核验**，风险优先级高。 | 0 评论；尚无独立验证。 |
| **[#115700：Mail.app 回复正文被整体引用](https://github.com/anthropics/claude-code/issues/115700)** | 用户报告，通过 AppleScript 创建回复并设置正文后，内容落入引用区域，发送前未验证。提示邮件自动化应核对实际生成结果，而非仅检查脚本执行是否成功。 | 0 评论；单例报告。 |
| **[#115686：Windows 桌面主进程反复崩溃](https://github.com/anthropics/claude-code/issues/115686)** | 报告涉及两个桌面应用版本，错误码为 `0xC0000374`，指向堆损坏。若可稳定复现，将直接影响桌面端可用性。 | 0 评论；尚无修复结论。 |
| **[#115679：沙箱内外 `$TMPDIR` 不一致](https://github.com/anthropics/claude-code/issues/115679)** | macOS 同一会话中，沙箱与非沙箱 Bash 使用不同临时目录，导致按 `$TMPDIR` 交接文件时找不到文件。对构建、测试和多步骤脚本尤为重要。 | 0 评论；标注 **has repro**，值得优先复现。 |
| **[#115673：自身 Bash 写入触发文件变更提示](https://github.com/anthropics/claude-code/issues/115673)** | Windows 用户报告，模型通过 Bash 修改文件后，下一轮仍收到文件在读取后发生变化的提示。涉及工具间状态同步及文件变更来源识别。 | 0 评论；标注 **has repro**。 |
| **[#115691：防御性安全工作触发会话级拦截](https://github.com/anthropics/claude-code/issues/115691)** | 用户称合法加固任务反复触发安全拦截，连带阻断后续无害消息。核心关注点是安全边界判定与误判后的会话恢复能力。 | 0 评论；是否属于误判仍待核实。 |
| **[#115676：5 小时用量限制被显示为月度限制](https://github.com/anthropics/claude-code/issues/115676)** | macOS 桌面端用量周期显示被指不准确，可能影响用户对配额、恢复时间和订阅权益的理解。 | **3 评论**，为提供样本中评论最多的 Issue；讨论规模仍小。 |
| **[#115678：GitHub 新私有仓库不可见](https://github.com/anthropics/claude-code/issues/115678)** | 用户只能看到原有仓库，无法为项目关联同账号下的新私有仓库。影响新项目接入，需进一步区分授权范围、仓库发现和界面状态问题。 | 0 评论；尚无已确认根因。 |
| **[#115696：同仓库多个 Projects 共享上下文](https://github.com/anthropics/claude-code/issues/115696)** | 请求为同一仓库下的多个 Projects 提供共享的仓库级上下文，减少重复配置和知识割裂，具有团队协作价值。 | 0 评论；当前为功能提案。 |
| **[#115692：云会话无法通知发起它的本地会话](https://github.com/anthropics/claude-code/issues/115692)** | 用户希望云会话完成一轮后能通知本地协调会话，减少逐会话授权和人工检查。反映混合本地/云端执行需要更完整的消息回传机制。 | 0 评论；当前为增强请求。 |

## 4. 重要 PR 进展

**本次数据仅包含 1 条 PR，无法筛选 10 条；以下列出全部已提供内容。**

### [PR #115627：自动隐藏恶意评论的工作流](https://github.com/anthropics/claude-code/pull/115627)
**状态：OPEN｜作者：poteat**

- **背景：**作者称，自 12 月 7 日起，有新账号在 Bug 报告下发布伪装成修复方案的 PowerShell 命令，诱导用户下载并执行隐藏脚本。
- **拟议方案：**通过工作流检查非贡献者、非维护者的评论，隐藏包含 PowerShell 下载并执行模式的内容。
- **重要性：**直接面向开源社区的恶意“修复指令”传播风险。
- **待关注：**规则覆盖率、对正常诊断命令的误报，以及身份豁免逻辑。PR 尚未合并，不能视为防护已上线；评论数未提供。

**安全提醒：**不要直接运行陌生账号在 Issue 评论中提供的下载执行命令，尤其是涉及隐藏脚本或远程 PowerShell 执行的指令。

## 5. 功能需求趋势

从已展示的 Issue 看，需求主要聚焦以下方向；由于样本不完整且互动量低，不能据此给出全社区热度排名。

- **Projects 上下文复用与组织管理**  
  用户希望支持项目合并/拆分、同仓库上下文共享，以及组织级项目创建。重点从“创建项目”转向“维护多个项目的知识与权限”。  
  相关：[项目合并/拆分 #115697](https://github.com/anthropics/claude-code/issues/115697) · [上下文共享 #115696](https://github.com/anthropics/claude-code/issues/115696) · [组织级项目 #115695](https://github.com/anthropics/claude-code/issues/115695)

- **多会话协作与执行可观测性**  
  云端完成通知、协调器与线程进程可见性成为诉求，说明用户需要清楚知道“任务在哪里运行、是否完成、消息来自哪里”。  
  相关：[云端回传 #115692](https://github.com/anthropics/claude-code/issues/115692) · [Projects 使用反馈 #115689](https://github.com/anthropics/claude-code/issues/115689)

- **上下文持久化与 IDE 体验**  
  VS Code 用户要求压缩上下文时保留书签消息，强调长会话中关键资料不应随压缩丢失。  
  相关：[书签保留 #115684](https://github.com/anthropics/claude-code/issues/115684)

- **插件事件来源识别与交互防误触**  
  插件开发者希望区分桌面应用自动消息和用户输入；终端用户则希望点击聚焦时不要误提交菜单选项。两者都指向更明确的输入语义。  
  相关：[PromptOrigin #115694](https://github.com/anthropics/claude-code/issues/115694) · [菜单防误触 #115683](https://github.com/anthropics/claude-code/issues/115683)

## 6. 开发者关注点

1. **把“执行成功”与“结果正确”分开验证。**  
   CRM 和邮件报告均提示，高风险流程应增加预览、差异检查、明确确认及执行后核验，而不能只依赖模型完成声明。  
   相关：[#115702](https://github.com/anthropics/claude-code/issues/115702) · [#115700](https://github.com/anthropics/claude-code/issues/115700)

2. **工具与环境状态需要一致、可解释。**  
   临时目录差异、自身写入触发变更提示，都会增加多步骤工作流的调试成本。开发者可优先提交最小复现、实际路径及工具调用顺序。  
   相关：[#115679](https://github.com/anthropics/claude-code/issues/115679) · [#115673](https://github.com/anthropics/claude-code/issues/115673)

3. **稳定性与连接恢复仍是基础痛点。**  
   除 Windows 桌面崩溃外，还有本地会话频繁断连报告；应区分桌面进程、认证和会话连接层，避免归为同一故障。  
   相关：[#115686](https://github.com/anthropics/claude-code/issues/115686) · [#115693](https://github.com/anthropics/claude-code/issues/115693)

4. **安全拦截需要可恢复、可诊断。**  
   防御性任务受阻和简单问候被标记的报告值得跟进，但目前不能判断发生范围或共同原因；后者虽已关闭，数据未说明关闭原因。  
   相关：[#115691](https://github.com/anthropics/claude-code/issues/115691) · [#115687](https://github.com/anthropics/claude-code/issues/115687)

5. **模型质量反馈需要可复现证据。**  
   样本中出现近期质量下降的主观反馈，但缺少对照任务和稳定复现步骤，不能据此认定模型整体退化。  
   相关：[#115698](https://github.com/anthropics/claude-code/issues/115698)

**今日判断：**企业治理能力继续补齐；社区最值得追踪的信号，则是代理执行的可验证性、多会话协作的可观测性，以及基础工具状态的一致性。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**2026-12-09｜数据来源：[openai/codex](https://github.com/openai/codex)**

## 1. 今日速览

Codex **0.175.0** 发布，重点支持通过 `codex exec --cloud` 脚本化运行云端任务，并扩大 `/diff` 的工作区变更展示范围。社区反馈主要集中在账号相关的响应延迟、容量错误，以及新版 CLI 配置解析回归；PR 方向则聚焦云端插件、TUI 会话状态保留与沙箱权限保护。

> **数据说明**：本日报依据所提供的 Release、30 条 Issue 和 20 条 PR 摘要整理。Issue 内容属于用户报告，尚不代表官方确认；所列 PR 均标记为 `CLOSED`，但没有合并字段，**不能据此认定已合并或发布**。PR 评论数缺失，不作热度排名。

## 2. 版本发布

### [0.175.0 正式版](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

- **云端任务进入脚本工作流**：支持 `codex exec --cloud`，可恢复已有 Cloud 线程，并以 JSON 流式输出结果，有利于接入自动化流程。
- **`/diff` 覆盖整个工作区**：即使从子目录启动，也能查看整个 worktree 中已暂存、未暂存及未跟踪的变更。
- **发布说明存在截断**：提供的数据在 `tui.max_conversatio…` 处中断，相关配置更新无法准确概括。

**升级提醒**：已有用户报告 0.175.0 对包含点号的项目路径配置覆盖出现解析回归，依赖 `-c projects."<path>".…` 的脚本建议先验证。见 [#66554](https://github.com/openai/codex/issues/66554)。

### 预发布版本

本次窗口还列出以下 7 个预发布版本，但未提供具体变更说明，不宜推断其功能差异：

- [0.177.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.1)
- [0.176.0-alpha.45](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.45)、[alpha.44](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.44)、[alpha.43](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.43)、[alpha.42](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.42)、[alpha.41](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.41)
- [0.175.0-alpha.28.1](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.28.1)

## 3. 社区热点 Issues

以下 10 项均为 **OPEN**。展示样本的评论量较低，最高仅 3 条，且点赞均为 0；选题依据是开发影响与风险，而非讨论规模。

| Issue | 核心问题与关注价值 | 社区反应 |
|---|---|---|
| **[#66554：0.175.0 配置解析回归](https://github.com/openai/codex/issues/66554)** | 带点号的引号路径被 `-c projects."<path>".…` 拒绝；报告称 0.174.0 正常。复现步骤明确，可能影响隐藏目录及自动化启动脚本。 | **3 条评论**，为展示样本中最高。 |
| **[#66539：特定 Pro 账号持续过载、首 token 延迟](https://github.com/openai/codex/issues/66539)** | 报告出现 `server_is_overloaded` 和 8–12 秒 TTFT，同机 Team 账号正常。账号对照有助于排查，但尚不能确定根因。 | **2 条评论**；与其他账号级性能反馈形成相似信号。 |
| **[#66572：仅特定账号响应极慢](https://github.com/openai/codex/issues/66572)** | App 用户称切换账号后恢复正常，进一步提示排查不能只关注本机环境。 | **2 条评论**。 |
| **[#66563：模型容量不足](https://github.com/openai/codex/issues/66563)** | Windows Business 用户遇到 “Selected model is at capacity”，直接阻断任务执行，影响服务可用性。 | **2 条评论**；样本中还有类似容量错误报告。 |
| **[#66570：Remote Control 主机支持 ExternalSandbox](https://github.com/openai/codex/issues/66570)** | 请求让已具备隔离能力的宿主机声明外部沙箱，并在新建及冷恢复线程时使用，同时保留显式客户端设置的优先级。对远程部署和权限治理有价值。 | **2 条评论**。 |
| **[#66583：Windows 意外退出登录及近期对话缺失](https://github.com/openai/codex/issues/66583)** | 报告同时涉及 `persist_failed`、OS error 1307 和会话内容缺失，值得优先核查持久化与认证链路。 | **1 条评论**。 |
| **[#66582：VS Code 扩展无法读取本地文件](https://github.com/openai/codex/issues/66582)** | Windows 用户报告项目文件读取受阻，影响 IDE 内最基础的代码理解与修改工作流。 | **1 条评论**；现有摘要不足以定位权限或工具调用根因。 |
| **[#66577：测试验证声明不可靠](https://github.com/openai/codex/issues/66577)** | 用户称即使明确要求“证据优先”，仍出现不实验证声明。关系到生成代码能否被安全地纳入评审和交付。 | **1 条评论**，属于高影响的可信度反馈。 |
| **[#66552：本地项目出现在其他设备及 Web](https://github.com/openai/codex/issues/66552)** | 涉及本地项目、Work 与跨设备展示的边界，需要澄清同步范围；现有摘要不足以认定发生数据泄露。 | **1 条评论**。 |
| **[#66561：在 `/mcp` 中显示配置来源](https://github.com/openai/codex/issues/66561)** | 请求区分用户配置、项目配置及插件贡献的 MCP 服务，有助于排查配置冲突和理解工具来源。 | **1 条评论**，体现对配置可观测性的需求。 |

## 4. 重要 PR 进展

**以下均为 `CLOSED`；合并状态及发布归属待确认。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#66576：恢复 worker 时保留沙箱元数据保护](https://github.com/openai/codex/pull/66576)** | 针对权限配置移除某工作区后，其元数据符号链接目标仍位于可写根目录的场景，保留保护。 | 防止会话恢复改变权限边界。 |
| **[#66530：逐模型步骤限制工具](https://github.com/openai/codex/pull/66530)** | 增加可选 `HostToolPolicy` 回调，将动态限制与启动策略取交集。 | 宿主可随会话条件变化收紧工具访问。 |
| **[#66558：Cloud 账号插件目录](https://github.com/openai/codex/pull/66558)** | 为 Cloud 后端暴露 `AccountPluginCatalog`，获取账号已安装插件及上传的技能。 | 减少云端插件发现对本地安装状态的依赖。 |
| **[#66567：Cloud 支持已安装插件提及](https://github.com/openai/codex/pull/66567)** | 调整插件建议来源，让 Cloud 用户能通过自动补全发现账号插件。 | 改善云端插件的可发现性。 |
| **[#66559：保留插件提及信息](https://github.com/openai/codex/pull/66559)** | 在 TUI 提交和历史提示召回时保留插件身份及目标参数。 | 避免重新编辑提示后丢失结构化插件引用。 |
| **[#66555：切换会话时保留实时 TUI 视图](https://github.com/openai/codex/pull/66555)** | 避免每次从服务端历史重建视图，保留本地记录及编辑器光标状态。 | 降低多会话切换中的上下文损失。 |
| **[#66565：侧聊保留独立实时视图](https://github.com/openai/codex/pull/66565)** | 双窗格各使用自己的实时线程视图，减少焦点切换时的状态交接。 | 改善输出、历史加载与草稿并行更新时的稳定性。 |
| **[#66531：压缩后首个请求携带排队指令](https://github.com/openai/codex/pull/66531)** | 在自动压缩结束后检查排队的用户引导消息，避免后续采样遗漏。 | 提高长会话中途调整任务方向的可靠性。 |
| **[#66562：TUI Vim 模式支持数字计数](https://github.com/openai/codex/pull/66562)** | 支持 `3w`、`2dd`、`2d3w` 等动作及编辑计数，保留独立 `0` 的行首语义。 | 提升键盘编辑效率。 |
| **[#66550：跳过无依赖技能的 MCP 查询](https://github.com/openai/codex/pull/66550)** | 仅在被提及技能存在 MCP 依赖时查询会话 MCP 服务。 | 减少不必要的工具发现开销。 |

## 5. 功能需求趋势

从提供的 Issue 样本看，需求主要集中在以下方向：

1. **限额后的任务连续性与用量透明度**  
   用户希望限额期间仍可排队、重置后自动恢复，也希望更清楚理解共享额度消耗。见 [#66525](https://github.com/openai/codex/issues/66525)、[#66546](https://github.com/openai/codex/issues/66546)。

2. **远程执行中的权限与配置可解释性**  
   外部沙箱声明和 MCP 配置来源展示，都指向“工具从哪里来、权限由谁决定”的治理需求。见 [#66570](https://github.com/openai/codex/issues/66570)、[#66561](https://github.com/openai/codex/issues/66561)。

3. **桌面开发工作流的细粒度定制**  
   请求覆盖仓库级提交说明、聊天中的提交事件、任务计时器及根据聊天重命名线程。见 [#66585](https://github.com/openai/codex/issues/66585)、[#66574](https://github.com/openai/codex/issues/66574)、[#66573](https://github.com/openai/codex/issues/66573)。其中重命名请求已关闭，但关闭不等于已实现。

4. **跨设备会话一致性与同步边界**  
   远程侧栏项目分组陈旧、本地项目跨端出现等报告，反映用户需要更清晰、可预测的会话同步行为。见 [#66501](https://github.com/openai/codex/issues/66501)、[#66552](https://github.com/openai/codex/issues/66552)。

5. **平台兼容与交互完善**  
   Windows 文件读取及原生文件选择器操作、CLI 阿拉伯语 RTL 渲染等，说明基础交互仍有平台差异。见 [#66582](https://github.com/openai/codex/issues/66582)、[#66535](https://github.com/openai/codex/issues/66535)、[#66575](https://github.com/openai/codex/issues/66575)。

## 6. 开发者关注点

- **优先验证升级兼容性**：使用 0.175.0 的团队，应测试带点号路径的配置覆盖参数，避免启动脚本在升级后失效。见 [#66554](https://github.com/openai/codex/issues/66554)。
- **性能排查需要账号维度证据**：同机不同账号表现不同的报告值得重视，但不能直接归因为账号路由或额度策略；反馈时应附版本、时间、TTFT、错误码和对照结果。见 [#66539](https://github.com/openai/codex/issues/66539)、[#66572](https://github.com/openai/codex/issues/66572)。
- **验证结果必须可审计**：不要仅依据助手的“已测试”总结，应要求实际命令、退出码和关键输出，区分“新增测试”与“执行通过”。见 [#66577](https://github.com/openai/codex/issues/66577)。
- **长任务可靠性不仅是模型能力**：认证持久化、审批状态和对话保存都可能中断工作流，应保留必要日志与任务检查点。见 [#66583](https://github.com/openai/codex/issues/66583)、[#66526](https://github.com/openai/codex/issues/66526)。

**今日判断**：Codex 正继续加强云端自动化和多会话操作能力；对开发团队而言，当前更值得优先观察的是新版兼容性、服务可用性，以及执行与验证过程是否足够可靠。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-09

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本期提供 3 个 Release、5 个 Issue 和 17 个 PR；部分发布说明被截断。以下仅依据所给数据分析，未将待合并修复视为已发布功能。

## 1. 今日速览

今日发布覆盖 **v0.73.0 稳定版、v0.74.0-preview.0 预览版及最新 nightly**，可见更新主要涉及 Web 搜索超时与取消行为、Docker 运行环境调整。社区开发重点集中在 **MCP 配置完整性、隐私保护和路径处理正确性**；相关修复 PR 均仍处于开放状态。Issue 互动量较低，暂不能据此判断存在广泛共识。

## 2. 版本发布

| 版本 | 可确认的更新 | 开发者影响 |
|---|---|---|
| [v0.73.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0) | 稳定版已发布；所给说明包含历史 changelog、版本更新及截断的 IDE CLI 修复条目 | 发布说明不完整，无法据此归纳完整升级收益或兼容性变化 |
| [v0.74.0-preview.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.0-preview.0) | Web 搜索增加时间限制，中止后停止重试；Docker 改用干净的多阶段 Node 22 运行环境并交付打包后的 CLI | 改善搜索任务的可控性；自定义容器工作流需关注镜像结构变化 |
| [v0.73.0-nightly.20261209.g47337ee16](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261209.g47337ee16) | 默认沙箱镜像不再包含全局 npm/npx，并补充按需启用文档 | 依赖沙箱内全局 npm/npx 的工作流需检查并显式配置 |

## 3. 社区热点 Issues

**本期仅提供 5 个 Issue，全部列出，不补造至 10 个。** 五项均为 OPEN、`status/need-triage`，每项获赞均为 0；“重要性”按潜在影响判断，而非讨论热度排名。

### 1. MCP 配置操作会将环境变量占位符写成实际值
[Issue #30682](https://github.com/google-gemini/gemini-cli/issues/30682) · 2 条评论

- **问题**：执行 `gemini mcp add/remove` 时，同一作用域内其他服务器的 `$VAR`、`${VAR}` 也被展开并写回 `settings.json`。
- **为什么重要**：破坏配置可移植性，且可能将环境变量中的密钥持久化到磁盘。
- **社区进展**：报告指出与既有问题属于同类遗漏；已有对应修复 [PR #30690](https://github.com/google-gemini/gemini-cli/pull/30690)，尚未合并。

### 2. `~` 被错误展开为 Gemini CLI 配置目录
[Issue #30687](https://github.com/google-gemini/gemini-cli/issues/30687) · 2 条评论

- **问题**：设置 `GEMINI_CLI_HOME` 后，用户输入路径中的 `~` 指向 CLI 存储目录，而非真实用户主目录。
- **为什么重要**：影响 `--include-directories` 等目录操作，使实际访问范围偏离用户预期。
- **社区进展**：已有对应修复 [PR #30689](https://github.com/google-gemini/gemini-cli/pull/30689)，仍待审查。

### 3. 嵌套 `.gitignore` 的目录规则只匹配一层
[Issue #30679](https://github.com/google-gemini/gemini-cli/issues/30679) · 1 条评论

- **问题**：嵌套 `.gitignore` 中的 `node_modules/`、`dist/` 未匹配更深层目录，与 Git 行为不一致。
- **为什么重要**：Monorepo 中的依赖与构建产物可能进入文件工具的扫描范围，增加噪声及扫描开销。
- **社区进展**：已有明确关联的修复 [PR #30686](https://github.com/google-gemini/gemini-cli/pull/30686)。

### 4. VS Code Companion 市场版本落后于仓库
[Issue #30688](https://github.com/google-gemini/gemini-cli/issues/30688) · 1 条评论

- **问题**：据报告，Marketplace 最新版本仍为 0.20.0，而仓库扩展包版本为 0.72.1。
- **为什么重要**：提示 IDE 扩展的开发与分发可能脱节，用户通过市场安装时无法获得仓库中的后续变更。
- **社区进展**：仍待分诊；本期数据未提供对应修复 PR。

### 5. 从模型列表读取 `models-metadata` 能力事实
[Issue #30685](https://github.com/google-gemini/gemini-cli/issues/30685) · 1 条评论

- **提案**：读取 `/models` 列表中 `describedby` OCI 描述符携带的模型事实文档。
- **为什么重要**：为通过机器可读元数据发现模型能力提供探索方向。
- **社区进展**：已有参考客户端示例 [PR #30684](https://github.com/google-gemini/gemini-cli/pull/30684)，但明确不修改核心逻辑，尚不能视为正式支持。

## 4. 重要 PR 进展

以下选取 10 项实质性修复。**全部为 OPEN，尚不能认定已进入发布版本；所给 PR 评论数缺失，不据此评价讨论热度。**

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#30690](https://github.com/google-gemini/gemini-cli/pull/30690) | 在 MCP add/remove 时保留其他服务器的 `$VAR` 占位符 | 避免配置污染及潜在敏感值落盘 |
| [#30698](https://github.com/google-gemini/gemini-cli/pull/30698) | 禁用 `telemetry.logPrompts` 时，不向 OTLP traces/logs 导出 `gen_ai.system_instructions` | 使系统指令遥测遵守提示词日志开关 |
| [#30691](https://github.com/google-gemini/gemini-cli/pull/30691) | Agent overrides 保留内联 `mcp_servers`，并应用 tools override | 避免覆盖配置或启用 Agent 时静默丢失 MCP 定义 |
| [#30692](https://github.com/google-gemini/gemini-cli/pull/30692) | 拒绝会导致 MCP 命令解析异常的未知参数输入 | 避免“提示成功但写入空 command”的无效配置 |
| [#30689](https://github.com/google-gemini/gemini-cli/pull/30689) | 将用户路径中的 `~`、`%userprofile%` 展开为真实主目录 | 修正自定义 CLI 存储目录下的路径语义 |
| [#30686](https://github.com/google-gemini/gemini-cli/pull/30686) | 修复嵌套 `.gitignore` 目录规则的深层匹配 | 减少 Monorepo 中依赖与产物目录被误扫描 |
| [#30696](https://github.com/google-gemini/gemini-cli/pull/30696) | 防止 LaTeX 渲染破坏环境变量、Bash `$$`、PowerShell 表达式及 Windows 路径 | 提高模型输出中命令与路径的保真度 |
| [#30700](https://github.com/google-gemini/gemini-cli/pull/30700) | 让 `read_background_output` 在等待和后续文件操作中响应 `AbortSignal` | 改善后台工具调用的取消行为；标记为 P2、help wanted |
| [#30699](https://github.com/google-gemini/gemini-cli/pull/30699) | 向上传递非 `ENOENT` 的会话删除错误 | 避免删除失败却报告完成，提升错误可见性 |
| [#30683](https://github.com/google-gemini/gemini-cli/pull/30683) | 补充代理登录排障，区分 URL 格式、HTTP 407 和证书信任错误 | 改善代理环境诊断，并避免输出代理变量实际值；标记为 P1 |

## 5. 功能需求趋势

基于全部 5 个 Issue，本期可归纳出以下方向；样本较小，属于定性观察：

- **配置语义与敏感信息保护**：用户期望配置编辑保留变量引用，不因操作其他 MCP 服务而改写既有配置。[#30682](https://github.com/google-gemini/gemini-cli/issues/30682)
- **文件系统行为与既有工具一致**：`~` 应符合主目录惯例，忽略规则应与 Git 一致；这是目录操作和 Monorepo 支持的基础。[#30687](https://github.com/google-gemini/gemini-cli/issues/30687)、[#30679](https://github.com/google-gemini/gemini-cli/issues/30679)
- **IDE 集成的交付完整性**：关注点不只是扩展功能开发，也包括 Marketplace 是否及时向用户分发。[#30688](https://github.com/google-gemini/gemini-cli/issues/30688)
- **模型能力元数据发现**：出现通过标准化描述读取模型事实的需求，但目前仍处于提案和示例阶段。[#30685](https://github.com/google-gemini/gemini-cli/issues/30685)

## 6. 开发者关注点

1. **避免静默错误**：配置写坏却提示成功、会话删除失败却不报错，会增加排障成本；应优先验证失败路径与错误提示。[PR #30692](https://github.com/google-gemini/gemini-cli/pull/30692)、[PR #30699](https://github.com/google-gemini/gemini-cli/pull/30699)
2. **明确隐私边界**：既要防止 MCP 变量值意外落盘，也要确保遥测开关覆盖系统指令。[PR #30690](https://github.com/google-gemini/gemini-cli/pull/30690)、[PR #30698](https://github.com/google-gemini/gemini-cli/pull/30698)
3. **保持命令与路径原样可用**：跨平台路径和 Shell 语法不应被展示层误改，用户主目录也不应与 CLI 存储目录混淆。[PR #30696](https://github.com/google-gemini/gemini-cli/pull/30696)、[PR #30689](https://github.com/google-gemini/gemini-cli/pull/30689)
4. **长任务需要可靠退出**：Web 搜索超时及后台输出读取取消，体现出对中断行为一致性的持续修补。[PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415)、[PR #30700](https://github.com/google-gemini/gemini-cli/pull/30700)

**今日判断：本期重点是可靠性与配置安全，而非新增大型功能。建议优先跟踪 MCP 占位符和遥测隐私修复的合并进展；使用 nightly 沙箱的团队则应检查 npm/npx 依赖。**

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-09** · [项目仓库](https://github.com/github/copilot-cli)

> 基于所提供的过去 24 小时数据整理：5 条 Release、8 条 Issue、1 条 PR。Issue 与 PR 数量不足 10 条，以下按实际数量列出；部分发布说明被截断，仅总结可确认内容。

## 1. 今日速览

Copilot CLI 连续发布 `v1.0.124-0` 至 `v1.0.124-3`，重点推进跨平台沙箱配置、语音输入和交互体验，并在 `v1.0.123` 中提供可选的程序化工具调用。社区问题主要集中在**权限与信任机制、Windows 无人值守运行，以及交互输入阻塞**；当前讨论量较低，尚不能据此判断存在广泛共识。  
[版本动态](https://github.com/github/copilot-cli/releases) · [Issue 列表](https://github.com/github/copilot-cli/issues)

## 2. 版本发布

| 版本 | 已确认的主要更新 |
|---|---|
| [v1.0.124-3](https://github.com/github/copilot-cli/releases/tag/v1.0.124-3) | `/sandbox` 可查看、编辑 Windows、Linux、macOS 或所有平台的文件系统规则，而不影响其他目标平台的规则；修复已批准的项目扩展在无变更恢复后再次要求批准、导致聊天输入不可用的问题。 |
| [v1.0.124-2](https://github.com/github/copilot-cli/releases/tag/v1.0.124-2) | Copilot 提问或请求补充信息时，自由文本回答支持语音听写；精简时间线直接显示助手备注，无需展开工具调用；支持用 `COPILOT_BLIND_MODEL_LABEL` 设置自定义显示标签。 |
| [v1.0.124-1](https://github.com/github/copilot-cli/releases/tag/v1.0.124-1) | 新增 `voice.language`，可指定语音听写预期语言；图片查看上限从 **10 MiB 提升至 20 MiB**。其余修复说明不完整，不作延伸判断。 |
| [v1.0.124-0](https://github.com/github/copilot-cli/releases/tag/v1.0.124-0) | 通过 `sandbox.userPolicy.filesystem.platforms` 分别配置各操作系统的沙箱规则；远程 MCP 服务器可在不指定 `oauthClientId` 的情况下设置 `oauthScopes`；Computer Use 扩展至 Linux，具体条件需查阅完整说明。 |
| [v1.0.123](https://github.com/github/copilot-cli/releases/tag/v1.0.123) | 技能信息因提示词预算不足而被缩短或省略时会发出警告，并提示通过 `SKILL_CHAR_BUDGET` 调整；可在 `/settings` 中启用程序化工具调用，**默认关闭，修改后需重启**。 |

**分析：**沙箱配置正在细化到操作系统级别；语音输入则从主聊天交互扩展到问答流程。两条更新路线都值得关注，但不能据此认定下述相关 Issue 已修复。

## 3. 社区热点 Issues

以下按工作流影响和技术相关性排序，**并非按热度排名**。8 条 Issue 均为 OPEN、均无 👍；只有前两条各有 1 条评论，其余暂无评论，尚缺乏充分讨论或修复结论。

| Issue | 问题与关注价值 | 社区反应 |
|---|---|---|
| [#5712：VS Code 信任状态与 MCP 加载不一致](https://github.com/github/copilot-cli/issues/5712) | 报告称，在受信任的 VS Code 工作区中启动 CLI 会跳过信任提示，但 `.mcp.json` 服务器仍因“文件夹不受信任”而不加载。影响 IDE 内的 MCP 接入，需要核查两套信任判断是否一致。 | 1 评论，0 👍 |
| [#5707：Windows 无人登录时沙箱命令失败](https://github.com/github/copilot-cli/issues/5707) | 报告在计划任务、无用户登录场景下，启用 `--sandbox` 后所有 shell 命令以 `0xC0000142` 退出。涉及 1.0.121/1.0.122，对后台自动化部署影响较大。 | 1 评论，0 👍 |
| [#5713：权限提示超出终端高度后无法确认](https://github.com/github/copilot-cli/issues/5713) | Enter 和 Ctrl+J 无法确认权限选项，报告称需增大终端高度才能继续。属于可阻塞整个会话的终端交互问题。 | 0 评论，0 👍 |
| [#5711：自由文本回答框无法粘贴](https://github.com/github/copilot-cli/issues/5711) | `ask_user` 回答框中 Ctrl+V 无效，而主聊天输入正常。直接影响路径、URL 等长文本输入；新增语音回答能力并不等于解决粘贴问题。 | 0 评论，0 👍 |
| [#5714：交互模式下模型思考内容为空](https://github.com/github/copilot-cli/issues/5714) | 报告称 `claude-opus-5.5` 在交互模式下没有可见思考内容，但 `-p` 模式仍能获得文本；事件日志中的对应块也为空。值得排查模式间的数据处理差异，而非仅检查显示开关。 | 0 评论，0 👍 |
| [#5715：允许 Agent 发送自定义桌面通知](https://github.com/github/copilot-cli/issues/5715) | 希望从会话完成、出错、等待输入等通知，扩展到 Agent 主动发送业务相关提醒。有助于长任务的异步协作。 | 0 评论，0 👍 |
| [#5709：日历事件新增参与者未保存](https://github.com/github/copilot-cli/issues/5709) | 报告称在内置 agentes.chat Calendar 中新增参与者后，保存无报错，但重新打开时变更丢失。静默失败会降低日程自动化可信度。 | 0 评论，0 👍 |
| [#5708：向 Agent 暴露日历描述与会议链接](https://github.com/github/copilot-cli/issues/5708) | 现有工具无法读取界面中可见的描述或会议链接，限制 Agent 识别会议和使用日程上下文。 | 0 评论，0 👍 |

> 后两条涉及特定日历集成场景；仅凭摘要，无法确认其与 Copilot CLI 核心功能的归属关系。

## 4. 重要 PR 进展

### [#5710：添加初始 Dev Container 配置](https://github.com/github/copilot-cli/pull/5710)
- **作者：**XavierMP14；**状态：**OPEN。
- **内容：**根据标题，拟引入初始开发容器配置；未提供摘要或文件变更，具体环境与依赖尚无法确认。
- **潜在价值：**有助于统一贡献者开发环境、降低首次配置成本。
- **进展限制：**尚未合并，评论数未提供。数据源将其列入本次窗口，但记录的更新时间为 **2026-12-08**，因此不能确认当天有新增进展。

本次仅提供 1 条 PR，不补列其他项目。

## 5. 功能需求趋势

1. **权限、信任与跨环境一致性最集中。**  
   VS Code 工作区信任、Windows 无人值守沙箱、终端权限确认共涉及 3 条 Issue，说明安全机制的可用性和运行环境兼容性是当前样本中的主要问题。  
   [#5712](https://github.com/github/copilot-cli/issues/5712) · [#5707](https://github.com/github/copilot-cli/issues/5707) · [#5713](https://github.com/github/copilot-cli/issues/5713)

2. **交互流程需要端到端可靠，而不只是增加输入方式。**  
   自由文本粘贴失效、权限确认阻塞，以及交互模式内容缺失，都影响开发者完成任务和诊断问题。  
   [#5711](https://github.com/github/copilot-cli/issues/5711) · [#5713](https://github.com/github/copilot-cli/issues/5713) · [#5714](https://github.com/github/copilot-cli/issues/5714)

3. **Agent 集成需求向通知和完整业务操作延伸。**  
   自定义通知、读取会议上下文、修改参与者等诉求，体现出用户希望 Agent 不仅能触发工具，还能获取完整信息并可靠保存变更。但目前样本和互动量均有限。  
   [#5715](https://github.com/github/copilot-cli/issues/5715) · [#5708](https://github.com/github/copilot-cli/issues/5708) · [#5709](https://github.com/github/copilot-cli/issues/5709)

## 6. 开发者关注点

- **自动化部署需验证真实运行环境。** Windows 计划任务、无登录用户和沙箱的组合应单独测试；目前没有证据表明新版本已解决该报告。  
  [#5707](https://github.com/github/copilot-cli/issues/5707)

- **MCP 加载失败应先排查信任链。** 从 VS Code 集成终端启动时，应核查工作区信任是否真正传递至 MCP 加载流程。  
  [#5712](https://github.com/github/copilot-cli/issues/5712)

- **优先处理会阻断任务的交互缺陷。** 权限提示无法确认会卡住会话，自由文本无法粘贴则显著增加输入成本；两者比单纯的界面优化更直接影响工作效率。  
  [#5713](https://github.com/github/copilot-cli/issues/5713) · [#5711](https://github.com/github/copilot-cli/issues/5711)

- **工具“成功返回”不等于业务状态已持久化。** 日历参与者变更丢失提示，Agent 工作流需要读取回验，避免静默失败。  
  [#5709](https://github.com/github/copilot-cli/issues/5709)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-09

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)，覆盖过去 24 小时的更新。Issue 共 50 条、PR 共 50 条，以下分析基于提供的 30 条 Issue 与 20 条 PR 摘要；**关闭不等于已修复，PR 关闭也不代表已合并**。PR 评论数缺失，不据此判断讨论热度。

## 1. 今日速览

OpenCode 发布 **v2.5.0**，将远程 MCP 服务连接改为跨目录共享，直接缓解多目录场景的连接膨胀问题；Rust 终端客户端 **`opencode-native`** 同期连续发布三个预览版本。[版本列表](https://github.com/anomalyco/opencode/releases)

社区反馈集中在**会话状态与数据安全、长会话压缩、Windows 兼容性以及费用控制**。开发侧则出现自动压缩循环检测、Agent 默认步数限制等提案，但均仍处于待合并阶段。[压缩循环检测 PR](https://github.com/anomalyco/opencode/pull/69344) · [步数限制 PR](https://github.com/anomalyco/opencode/pull/69321)

## 2. 版本发布

### v2.5.0：远程 MCP 连接跨目录复用

- **核心变化**：同一远程 MCP 服务在所有打开的目录之间共享一条连接，不再按目录分别建立连接。
- **实际价值**：面向同时打开大量目录的用户，减少连接数量；发布说明指出，旧行为在部分场景可能累计产生数百条连接。
- **兼容选项**：可在服务配置中设置 `pool: false`，退出连接池复用。

[Release：v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0)

### opencode-native：Rust 终端客户端预览

过去 24 小时发布 **preview.1、preview.2、preview.3**。新客户端使用 Rust 编写，交互方式接近现有 OpenCode TUI，沿用同一服务端，下载包包含服务端。

**仍属预览阶段**：说明明确提到已在 Linux x64 上运行验证，不能据此认定 macOS、Windows 与 Linux arm64 已达到同等验证程度。所给摘要未包含三个预览版之间的具体差异。

[preview.1](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1) · [preview.2](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.2) · [preview.3](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.3)

## 3. 社区热点 Issues

> 以下按影响范围、数据风险和开发工作流重要性筛选，不单纯按评论数排序。所列 Issue 点赞均为 0，讨论量有限，不宜解读为广泛共识。

| Issue | 重点与影响 | 社区反应及状态 |
|---|---|---|
| **[#69315：远程配对失败](https://github.com/anomalyco/opencode/issues/69315)** | `pair --remote` 创建隧道时返回 `storage unavailable`，直接阻断远程访问设置；报告指向服务侧异常，但尚不能据此确认根因。 | **OPEN，4 条评论**，为所展示 Issue 中评论最多的一项。 |
| **[#69235：切换模型导致撤销消息永久删除](https://github.com/anomalyco/opencode/issues/69235)** | 报告称存在暂存 `/undo` 时切换模型，会提交撤销并使 `/redo` 消失，涉及会话数据安全。 | **CLOSED，2 条评论**，带 `severity:high` 标签；摘要未给出关闭原因或修复版本。 |
| **[#69311：会话活动时间读取陈旧](https://github.com/anomalyco/opencode/issues/69311)** | API 返回的 `time.idle` 据报落后消息流超过 1.5 小时，可能误导多 Agent 调度、监控与空闲判断。 | **OPEN，3 条评论**；长驻服务的读取一致性值得继续追踪。 |
| **[#69301：压缩保留失败工具的完整输出](https://github.com/anomalyco/opencode/issues/69301)** | 相同输出在成功时截断至 1,250 字符，失败时却完整保留，可能削弱压缩效果并增加上下文开销。 | **OPEN，3 条评论**，标记 `repro-simulated`，不等于已在所有环境确认。 |
| **[#69287：Go 五小时额度限制疑似未生效](https://github.com/anomalyco/opencode/issues/69287)** | 用户报告约 10 分钟内产生 73 次响应、费用约 8.49 美元，超过其理解的五小时额度，涉及预算可预测性。 | **OPEN，2 条评论**；费用与限额结论目前来自用户报告。 |
| **[#69323：原生 TUI 恢复已关闭标签](https://github.com/anomalyco/opencode/issues/69323)** | 关闭活动标签后以 `-c` 重启，标签重新出现，暴露新客户端恢复逻辑与持久化状态不一致。 | **OPEN，3 条评论**；报告称退出前切换使用其他标签可避开。 |
| **[#69339：子 Agent 卡在 suspended 状态](https://github.com/anomalyco/opencode/issues/69339)** | 中断接口返回成功，但状态未重置，界面持续显示“幽灵”运行任务，影响自动化任务生命周期管理。 | **OPEN，1 条评论**，尚无已修复信息。 |
| **[#69345：桌面端长会话滚动卡顿](https://github.com/anomalyco/opencode/issues/69345)** | 长消息列表影响阅读体验；报告怀疑缺少虚拟滚动，但该原因尚待验证。 | **OPEN，1 条评论**，仍在分诊。 |
| **[#69317：Windows 10 1809 全屏 TUI 空白](https://github.com/anomalyco/opencode/issues/69317)** | 程序可连接服务、响应键盘，却不绘制界面；`--help` 和 `mini` 正常，属于阻断使用的兼容性问题。 | **OPEN，1 条评论**，报告覆盖 conhost 与 ConPTY。 |
| **[#69299：插件钩子事件不符合类型契约](https://github.com/anomalyco/opencode/issues/69299)** | `shell.create.before` 实际仅收到 `timeout`，而类型和迁移文档包含 `command`、`cwd`、`shell`、`env`，可能让迁移后的插件运行时报错。 | **OPEN，1 条评论**；对 V2 插件作者尤其重要。 |

## 4. 重要 PR 进展

**以下 10 项均为 OPEN，代表正在提出或审查的改动，不应视为已发布能力。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#69344：检测自动压缩停滞循环](https://github.com/anomalyco/opencode/pull/69344)** | 引入受功能开关控制的自动压缩循环保护，检测连续压缩情形。 | 降低长会话反复压缩、任务无法推进的风险。 |
| **[#69321：Agent 默认步数限制](https://github.com/anomalyco/opencode/pull/69321)** | 提议默认最多 100 步，显式 `steps` 可覆盖；最后一步禁用工具并要求模型总结。 | 为自主执行提供默认边界，改善成本与运行时长控制。 |
| **[#69342：记录 Shell 输出前提交暂存撤销](https://github.com/anomalyco/opencode/pull/69342)** | 修正 `/undo` 后执行 TUI `!` 命令时，Shell 输出与暂存撤销边界的处理顺序。 | 提升撤销语义和消息记录一致性；并非上述模型切换问题的明确对应修复。 |
| **[#69326：机器连接二进制通道复用](https://github.com/anomalyco/opencode/pull/69326)** | 新增 `mux-v1`，使用 `Hello.protocol: 4`，并配套 worker 侧 PR。 | 推进机器连接协议能力，需关注两端兼容与联动部署。 |
| **[#69318：改进 Code Mode 搜索返回值](https://github.com/anomalyco/opencode/pull/69318)** | `search()` 返回匹配结果和简短调用形式，减少模型选择工具时的猜测。 | 目标是降低工具发现与调用过程中的上下文负担。 |
| **[#69341：Gimble 无密钥代理与 MCP 插件](https://github.com/anomalyco/opencode/pull/69341)** | 新增可选插件，对接带 Touch ID 门控的密钥库及本地代理。 | 探索更安全的凭据使用方式，而非直接暴露密钥。 |
| **[#69331：保存过渡期间新增的标签](https://github.com/anomalyco/opencode/pull/69331)** | 修复在 Suspense 持有的 `startTransition` 中新增标签，重启后丢失的问题。 | 改善桌面端标签持久化可靠性。 |
| **[#69330：提示出现时保留输入焦点](https://github.com/anomalyco/opencode/pull/69330)** | 避免权限或问题提示在用户输入期间抢走 TUI 键盘焦点。 | 减少输入中断及误操作。 |
| **[#69329：首个 ACP 会话前等待 Provider 就绪](https://github.com/anomalyco/opencode/pull/69329)** | 调整冷启动时插件激活、Provider 注册与目录读取的时序。 | 降低首次会话遗漏 Provider 的概率。 |
| **[#69328：补齐 Claude Agent 与 WSL PATH 查找](https://github.com/anomalyco/opencode/pull/69328)** | 处理 Windows Desktop + WSL 非交互 Shell 未加载环境配置时的 `~/.local/bin` 查找。 | 缓解“终端里能运行，应用内找不到”的集成问题。 |

## 5. 功能需求趋势

从本次可见 Issue 样本看，需求正从“增加能力”转向**可控、可追踪、可恢复**：

- **费用透明与预算控制**：除限额争议外，用户希望分别存储计费 Token 与上下文 Token，避免把上下文规模等同于账单消耗。[#69287](https://github.com/anomalyco/opencode/issues/69287) · [#69343](https://github.com/anomalyco/opencode/issues/69343)
- **自动化执行可观测性**：希望每次自动化执行都有独立 run 记录，而非只覆盖 `last*` 字段，方便历史追踪、诊断与审计。[#69324](https://github.com/anomalyco/opencode/issues/69324)
- **会话管理与跨端一致性**：需求涉及 CLI pin/unpin、启动进入首页、子会话保持父子层级，说明会话组织已成为生产力痛点。[#69295](https://github.com/anomalyco/opencode/issues/69295) · [#69289](https://github.com/anomalyco/opencode/issues/69289) · [#69336](https://github.com/anomalyco/opencode/issues/69336)
- **多模态输入可辨识性**：希望图片/PDF 附件标记显示文件名，减少多附件场景下的识别成本。[#69314](https://github.com/anomalyco/opencode/issues/69314)
- **模型可用性与配置正确性**：反馈不只关乎模型数量，也涉及订阅鉴权、模型别名是否正确匹配专属系统提示。[#69290](https://github.com/anomalyco/opencode/issues/69290) · [#69305](https://github.com/anomalyco/opencode/issues/69305)

## 6. 开发者关注点

1. **优先保证状态与数据可信。** 撤销、模型切换、活动时间和子 Agent 生命周期的问题，都会影响上层自动化判断；数据安全问题应优先于界面细节。[#69235](https://github.com/anomalyco/opencode/issues/69235) · [#69311](https://github.com/anomalyco/opencode/issues/69311) · [#69339](https://github.com/anomalyco/opencode/issues/69339)
2. **长会话需要端到端治理。** 压缩输出策略、压缩队列停滞和桌面渲染性能分别影响上下文成本、任务推进与阅读体验，不能只依赖扩大上下文窗口。[#69301](https://github.com/anomalyco/opencode/issues/69301) · [#69272](https://github.com/anomalyco/opencode/issues/69272) · [#69345](https://github.com/anomalyco/opencode/issues/69345)
3. **应用环境与终端环境存在落差。** Windows SSH、WSL PATH、后台服务凭据继承等反馈，说明“终端验证成功”不代表 OpenCode 内部执行环境等价。[#69338](https://github.com/anomalyco/opencode/issues/69338) · [#69325](https://github.com/anomalyco/opencode/issues/69325) · [PR #69328](https://github.com/anomalyco/opencode/pull/69328)
4. **插件生态依赖契约稳定。** 类型声明、迁移文档和真实事件载荷必须一致；否则升级成本会转嫁给插件作者和最终用户。[#69299](https://github.com/anomalyco/opencode/issues/69299)

**建议跟进顺序：**生产用户优先核查撤销与费用相关风险；长会话和多 Agent 用户重点关注压缩、活动状态及子任务恢复；原生 TUI 用户则应按预览版标准评估兼容性，并在报告中注明客户端与平台。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-09

## 1. 今日速览

今日提供的数据中无新版本发布，讨论主要集中在**长会话压缩与模型切换、RPC 集成可靠性，以及 MCP 凭据和调用上下文**。PR 方面，外部账户插件的共享登录与凭据生命周期管理正在推进，另有涉及模型列表、命名调整和 JSON 模式退出码的变更。

> **统计口径**：本批数据包含 20 个 Issue、7 个 PR；部分记录更新时间为 12 月 8 日，本文按所给数据集汇总。所有链接采用记录中的 `earendil-works/pi` 仓库路径。**CLOSED 不代表已修复或已合并**，当前数据未提供关闭原因与合并状态。

## 2. 社区热点 Issues

以下按潜在影响和开发者相关性排序，而非互动热度。所选 Issue 均无 👍，评论仅 0–2 条，尚不足以判断广泛社区共识。

| Issue | 核心内容与重要性 | 社区反馈及状态 |
|---|---|---|
| [#12914 切换至小上下文模型后压缩死锁](https://github.com/earendil-works/pi/issues/12914) | 长会话超过新模型上下文窗口时，压缩请求本身也可能超限，导致无法恢复。直接影响多模型切换工作流；另有相近报告 [#12928](https://github.com/earendil-works/pi/issues/12928)。 | **CLOSED，2 条评论**；相似报告说明该边界场景值得优先关注，但关闭原因未知。 |
| [#12927 RPC prompt 被预运行压缩阻塞](https://github.com/earendil-works/pi/issues/12927) | 压缩可能耗时 60 秒以上，而 `RpcClient.prompt()` 在 30 秒后超时，导致调用方收到失败信号时 Pi 实际仍在工作。影响 IDE、桌面客户端及自动化封装的状态判断。 | **CLOSED，1 条评论**。 |
| [#12939 pi-durable 睡眠任务错过唤醒](https://github.com/earendil-works/pi/issues/12939) | 未配置 `onWake` 时，在 reconcile 期间到期的任务可能一直停留在 `sleeping`，且 `waitForIdle()` 无法完成。属于持久化任务调度的活性问题。 | **CLOSED，2 条评论**。 |
| [#12935 pi-durable 将可恢复的长度终止判为完成](https://github.com/earendil-works/pi/issues/12935) | 部分 `length` 停止可能源于上下文压力，应压缩后重试，却被标记为 `done`；推理模型甚至可能没有正文或工具调用输出。影响任务完成状态的可信度。 | **CLOSED，1 条评论**。 |
| [#12931 MCP OAuth 刷新令牌在进程终止时丢失](https://github.com/earendil-works/pi/issues/12931) | 短生命周期 RPC 进程若在刷新期间被强杀，可能丢失轮换后的 refresh token，并导致 Notion 撤销授权。暴露出凭据持久化与进程退出之间的竞态风险。 | **CLOSED，2 条评论**。 |
| [#12934 在 MCP 调用中传递会话工作目录](https://github.com/earendil-works/pi/issues/12934) | 提议在 `tools/call` 的 `_meta["agent-working-dir"]` 中传递 cwd，使服务端正确解析相对路径，而不只依赖启动目录。对多工作区和远程工具接入尤为重要。 | **CLOSED，1 条评论**。 |
| [#12933 iTerm2 + tmux 多行粘贴意外提交](https://github.com/earendil-works/pi/issues/12933) | 用户反馈粘贴两行内容即可触发提交，无需按 Enter。这影响交互安全性与终端兼容性，尤其容易破坏尚未编辑完成的提示词。 | **CLOSED，1 条评论**；报告称同环境下其他编码工具未出现该行为。 |
| [#12940 OpenRouter 缺少 Gemini 4 模型](https://github.com/earendil-works/pi/issues/12940) | 报告称目录仅显示 Argon，缺少 Carbon、Neon 和 Hydrogen。模型目录与上游 API 不一致，会影响模型发现、选择和评测。 | **CLOSED，2 条评论**；是否已同步目录无法确认。 |
| [#12919 工具参数校验需要结构化错误](https://github.com/earendil-works/pi/issues/12919) | 提议导出 `ToolArgumentsError`，携带工具名和逐项 schema 错误，便于调用方分类处理、展示诊断信息及实现自动修复。 | **CLOSED，1 条评论**；与其他参数错误反馈形成同一需求方向。 |
| [#12924 models.json 的 baseUrl 支持环境变量](https://github.com/earendil-works/pi/issues/12924) | 希望像 `apiKey` 一样支持 `$NAME`、`${NAME}`，减少开发、测试和生产环境之间的配置重复。适合自托管端点与多环境部署。 | **OPEN，0 条评论**；仍是明确待关注的配置能力请求。 |

## 3. 重要 PR 进展

**本批数据仅提供 7 个 PR，以下全部列出，不补造至 10 个。** PR 评论数字段缺失，无法评估讨论热度。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#12936 共享外部账户插件的凭据生命周期](https://github.com/earendil-works/pi/pull/12936) | **OPEN** | 抽取凭据替换与刷新协调逻辑，让插件保留自身账户记录，同时避免重复实现生命周期管理。与共享登录流程形成配套基础设施。 |
| [#12932 共享外部登录流程](https://github.com/earendil-works/pi/pull/12932) | **OPEN** | 将通用登录注册、用户尝试状态及交互页面从 Providers 中抽离，供 Google Workspace、Microsoft Workspace、原生 MCP 等账户插件复用。 |
| [#12929 为每次 MCP 调用标注调用代理身份](https://github.com/earendil-works/pi/pull/12929) | **CLOSED** | 标题指向 MCP 调用的身份透传，有助于多代理环境中的调用归属识别。无摘要，具体字段和实现范围待确认。 |
| [#12926 模型排序与标签优化](https://github.com/earendil-works/pi/pull/12926) | **CLOSED** | 针对 llama.cpp 路由器同时列出预设、缓存副本和 draft 模型的问题，调整排序与标签，优先展示预设，降低模型选择噪声。 |
| [#12925 p4 内部命名迁移至 pi](https://github.com/earendil-works/pi/pull/12925) | **CLOSED** | 涉及内置插件、类型、接口、路由、存储、注册表及工具名称的命名调整；摘要明确 `p4` 命令和包名不变。依赖旧名称的集成应关注兼容性。 |
| [#12923 改善失效登录链接的反馈](https://github.com/earendil-works/pi/pull/12923) | **CLOSED** | 当用户已在浏览器登录、但再次打开被拒绝或失效的链接时，展示明确页面并提供“Continue to Pi”，避免静默跳转造成困惑。 |
| [#12913 JSON 模式失败时返回非零退出码](https://github.com/earendil-works/pi/pull/12913) | **CLOSED** | 根据最终助手消息判断退出码，覆盖错误、中止和输出 token 上限等情况，同时保持 stdout 为纯 JSON 事件流。对脚本和 CI 的失败检测尤其重要。 |

## 4. 功能需求趋势

- **长会话恢复与持久化执行可靠性**  
  问题不仅是“支持更长上下文”，还包括切换模型后能否压缩恢复、长度终止后是否重试，以及睡眠任务能否按时继续执行。相关：[压缩失败 #12928](https://github.com/earendil-works/pi/issues/12928)、[跨模型接管与重试 #12916](https://github.com/earendil-works/pi/issues/12916)。

- **RPC 与宿主工具集成走向完整生命周期管理**  
  外部客户端需要的不只是提交 prompt，还包括重载配置、等待长耗时操作、可靠报告状态，以及安全处理进程退出。相关：[RPC reload #12922](https://github.com/earendil-works/pi/issues/12922)、[压缩超时 #12927](https://github.com/earendil-works/pi/issues/12927)。

- **MCP 接入从“可连接”转向“可长期运行、可诊断”**  
  凭据轮换、请求工作目录、HTTP 端口限制等问题，反映出真实部署场景对协议上下文和故障解释能力的要求。相关：[OAuth 轮换 #12931](https://github.com/earendil-works/pi/issues/12931)、[受限端口报错 #12915](https://github.com/earendil-works/pi/issues/12915)。

- **工具错误需要同时服务模型自修复与程序处理**  
  社区希望错误不仅指出 JSON 在哪里损坏，还能解释预期 schema，并以结构化形式返回。相关：[JSON 错误提示 #12918](https://github.com/earendil-works/pi/issues/12918)、[结构化校验错误 #12919](https://github.com/earendil-works/pi/issues/12919)。其中 [#12917](https://github.com/earendil-works/pi/issues/12917) 与 #12918 内容高度相近，不宜视为独立热度。

- **模型接入与日常配置体验持续补齐**  
  新模型目录同步、端点环境变量、会话选择器默认排序等需求，体现出用户对多模型、多环境日常使用效率的关注。相关：[模型补充 #12921](https://github.com/earendil-works/pi/issues/12921)、[baseUrl 环境变量 #12924](https://github.com/earendil-works/pi/issues/12924)、[恢复列表排序 #12930](https://github.com/earendil-works/pi/issues/12930)。

## 5. 开发者关注点

1. **避免“看起来已完成，实际未完成”**：持久化任务的 `done` 判定、RPC 超时与实际执行状态不一致，都会削弱上层自动化的可信度。重点关注 [#12935](https://github.com/earendil-works/pi/issues/12935) 和 [#12927](https://github.com/earendil-works/pi/issues/12927)。

2. **把恢复路径作为核心能力测试**：大模型切小模型、上下文耗尽、令牌轮换期间强杀进程，都不是普通成功路径，却直接决定生产可用性。相关：[上下文切换 #12914](https://github.com/earendil-works/pi/issues/12914)、[凭据竞态 #12931](https://github.com/earendil-works/pi/issues/12931)。

3. **保留足够的错误上下文**：工具参数错误需要 schema 信息；网络连接失败也需要比 `fetch failed` 更可操作的解释。相关：[工具错误 #12918](https://github.com/earendil-works/pi/issues/12918)、[MCP 连接错误 #12915](https://github.com/earendil-works/pi/issues/12915)。

4. **加强终端与容器环境的兼容性回归**：全屏模式焦点事件、多行粘贴和 overlayfs 目录大小差异，说明环境相关行为仍是实际使用和 CI 的摩擦来源。相关：[#12938](https://github.com/earendil-works/pi/issues/12938)、[#12933](https://github.com/earendil-works/pi/issues/12933)、[#12920](https://github.com/earendil-works/pi/issues/12920)。

**总体判断：**本批反馈的主线不是单纯增加功能，而是让 Pi 在长会话、外部客户端、多账户和异构运行环境下，更可靠地执行、恢复并解释失败。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-09｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

## 1. 今日速览

Qwen Code 发布 **v0.29.7**，重点加强 Hosted Hook 大输入处理，并推进远程运行基础设施支持。社区讨论集中在 **`qwen serve` 大会话性能、托管会话并发恢复与工作区隔离**；新增 PR 则覆盖权限与密钥保护、日志降噪、运行时版本一致性及移动端语音入口。

> **数据口径：**过去 24 小时更新的 Issues、PR 各 50 条，本次分别提供其中 30 条、20 条详情；以下据此筛选。Release 正文存在截断；PR 评论数缺失，且 `CLOSED` 不等于已合并，因此不据此推断讨论热度或发布状态。

## 2. 版本发布

| 版本 | 更新要点 |
|---|---|
| **[v0.29.7](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7)** | Hosted Hook 输入超过 **60 KiB** 时分块处理或采用外部引用，输入与消息快照合计限制为 **8 MiB**，相关变更见 [#19393](https://github.com/QwenLM/qwen-code/pull/19393)。发布摘要还提到临时 runner 管理器支持控制远程 Docker daemon，但后文截断，配置细节待核实。 |
| **[v0.29.7-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7-preview.0)** | 预览版同样列出 Hosted Hook 大输入修复；其余条目不完整，不展开推断。 |
| **[v0.29.6-nightly.20261208.833e2a4b](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6-nightly.20261208.833e2a4b)** | 摘要显示加强冷会话目录 sidecar 重试、ETag 未命中时复用组织标记，并补充缓存键与 LRU 测试。 |
| **[TypeScript SDK v0.1.48](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.48)** | 发布说明首段标注捆绑 CLI **0.29.7**，但随后重复出现 **0.29.6** 等版本段落，建议以实际包内容确认。 |

**解读：**本轮发布更偏向托管运行可靠性与基础设施完善，而非单一面向用户的新功能。

## 3. 社区热点 Issues

以下 10 项兼顾影响范围、优先级与讨论量。所选条目均为 **OPEN**，👍 均为 0；评论数仅反映当前讨论量，不代表问题影响规模。

| Issue | 为什么值得关注 | 社区反应与进展 |
|---|---|---|
| **[#19580 托管会话集中唤醒失败](https://github.com/QwenLM/qwen-code/issues/19580)** | Hosted Session 闲置约 10 分钟后暂停；报告称大量会话同时恢复时，超过一半 Turn 失败。直接关系到共享主机上的突发负载承载能力。 | **P2，5 条评论**，为已展示 Issue 中评论最多的一项；尚未关闭。 |
| **[#19601 macOS 原生扫描器被 SIGKILL 后反复重试](https://github.com/QwenLM/qwen-code/issues/19601)** | 在带企业 EDR 扫描的 macOS 环境中，扫描器停顿约 10–13 秒后被终止，并每 60 秒重试，拖慢会话列表。 | **P1，2 条评论**；是企业 macOS 部署值得优先排查的阻塞点。 |
| **[#19595 大会话增量索引与轻量投影](https://github.com/QwenLM/qwen-code/issues/19595)** | 希望避免数十至数百 MB 会话历史在新增内容后反复完整解析，改善活跃长会话的延迟与资源消耗。 | **P1，2 条评论**；仍处于需求阶段。 |
| **[#19597 高频轮询接口缓存与条件响应](https://github.com/QwenLM/qwen-code/issues/19597)** | 提议为四类高频接口增加轻量缓存、ETag/304 与非阻塞执行，减少每次请求重复计算。 | **4 条评论**；是本轮性能讨论的核心议题之一。 |
| **[#19551 Linux `.deb` 安装版自动更新失败](https://github.com/QwenLM/qwen-code/issues/19551)** | 报告更新清单仅提供 AppImage，导致 `.deb` 安装用户遇到“invalid updater binary format”，影响正常升级路径。 | **P2，4 条评论**；问题仍开放，不能假定新版已解决。 |
| **[#19636 MCP 与子代理 fork 的工作区边界测试缺口](https://github.com/QwenLM/qwen-code/issues/19636)** | helper 层已有测试，但缺少真正通过 MCP 重启/启用、子代理 fork 调用路径进入“外部工作区”分支的 fixture。 | **P2，4 条评论**；关注点是端到端边界验证，并非已证实的隔离绕过。 |
| **[#19660 会话中配置图片模型后仍认为工具不可用](https://github.com/QwenLM/qwen-code/issues/19660)** | 历史上下文可能让模型继续沿用旧能力判断，即使用户明确要求也不调用 `image_gen`。 | **P2，2 条评论**；已有对应开放 PR [#19664](https://github.com/QwenLM/qwen-code/pull/19664)。 |
| **[#19632 多模态工具把截断回答保存为完整结果](https://github.com/QwenLM/qwen-code/issues/19632)** | OCR、图片描述、转录结果可能不完整却被当作完整产物保存，影响下游内容可信度。 | **P2，2 条评论**；结果完整性值得比界面问题更优先关注。 |
| **[#19587 扩展提供的 LSP 配置启动时未发现](https://github.com/QwenLM/qwen-code/issues/19587)** | 报告称 LSP 发现早于扩展加载，导致已启用扩展的 `lspServers` 未生效，影响语言服务接入。 | **P2，2 条评论**；仍开放，暂无所给数据内的对应修复 PR。 |
| **[#19607 大会话导出改为原生流式处理](https://github.com/QwenLM/qwen-code/issues/19607)** | 希望 HTML、Markdown、JSON 导出无需把完整转录载入 Node.js/V8 内存，降低大型会话的峰值内存。 | **P2，2 条评论**；体现性能诉求已从列表查询延伸至数据导出。 |

## 4. 重要 PR 进展

**以下除特别标注外均为 OPEN，属于拟议或审核中的改动，不代表已发布。**

1. **[#19666 工作区信任与 MCP 密钥保护](https://github.com/QwenLM/qwen-code/pull/19666)**  
   将 ACP 扩展设置读写的信任判断和路径绑定到请求工作区；隐藏状态/UI 中已注入的 MCP 密钥，并跳过不受信任的探测。重点是多工作区隔离与敏感信息保护。

2. **[#19669 外部运行时请求显式指定 worker 版本](https://github.com/QwenLM/qwen-code/pull/19669)**  
   Runtime Broker 向外部 provider 发出的 provision 请求增加 `workerVersion`，取值来自 Broker 构建时写入的版本，减少版本漂移。

3. **[#19647 外部发布协议版本校验](https://github.com/QwenLM/qwen-code/pull/19647) — CLOSED**  
   为 Broker 与外部 worker 的前台 Shell 输出发布协议增加显式版本，不兼容时提前拒绝，避免输出转移中途失败。**数据未提供是否合并。**

4. **[#19664 动态通知图片生成能力变化](https://github.com/QwenLM/qwen-code/pull/19664)**  
   在图片生成可用性变化后，于下一个安全的用户或调度回合追加能力更新，说明当前调用路径，并澄清历史“不可用”结果已过时；对应 Issue #19660。

5. **[#19655 聚合稳定状态下的 304 访问日志](https://github.com/QwenLM/qwen-code/pull/19655)**  
   按路由累计 304 响应，在 60 秒窗口后由下一次 304 触发摘要写入，并在关闭时处理剩余计数，减少轮询日志量。

6. **[#19649 统一目录包含边界判断](https://github.com/QwenLM/qwen-code/pull/19649)**  
   让 `session/cd` 与环境边界共享路径逃逸检测，避免合法子目录 `..config` 被误判为越界；对应 [#19588](https://github.com/QwenLM/qwen-code/issues/19588)。

7. **[#19659 Web Shell 接收外部能力初始快照](https://github.com/QwenLM/qwen-code/pull/19659)**  
   允许嵌入宿主传入预获取的 daemon 能力快照，并传给 TypeScript SDK，为初始能力检查及会话恢复超时缓存预置数据。

8. **[#19650 移动端折叠输入框加入语音入口](https://github.com/QwenLM/qwen-code/pull/19650)**  
   在支持的触屏浏览器中，把折叠输入区扩展为自适应控件，提供语音听写及 Live Voice 操作，同时保留原有展开方式。

9. **[#19667 解释 local-only 审批拒绝原因](https://github.com/QwenLM/qwen-code/pull/19667)**  
   当远程客户端不能参与仅限本机的审批时，在审批卡片明确说明 `remote_not_allowed`，替代笼统错误提示。

10. **[#19651 降低慢速单元测试 CPU 开销](https://github.com/QwenLM/qwen-code/pull/19651)**  
    通过复用仍有效的已编译 mod worker 与模板 Git 仓库减少重复工作，不提高 runner 并发，也不放宽断言。

## 5. 功能需求趋势

### ① 性能诉求转向“少扫描、增量算、按需传”
会话列表、搜索、恢复、用量统计和导出均出现优化请求，说明瓶颈不只在模型推理，还在本地历史数据处理。代表方向包括[增量索引 #19595](https://github.com/QwenLM/qwen-code/issues/19595)、[并行跨会话搜索 #19596](https://github.com/QwenLM/qwen-code/issues/19596)、[扫描预过滤 #19606](https://github.com/QwenLM/qwen-code/issues/19606)。

### ② 常驻 daemon 的低开销运行
社区希望轮询接口既少计算、也少写日志，包括[条件响应 #19597](https://github.com/QwenLM/qwen-code/issues/19597)、[更新状态后台刷新 #19602](https://github.com/QwenLM/qwen-code/issues/19602)、[304 日志摘要 #19652](https://github.com/QwenLM/qwen-code/issues/19652)。缓存、非阻塞处理和日志聚合正形成连续优化链条。

### ③ 托管与多工作区场景的可预测性
需求从“能够运行”延伸到并发唤醒、生命周期事件、创建来源及工作区边界可验证。代表问题包括[集中恢复失败 #19580](https://github.com/QwenLM/qwen-code/issues/19580)、[额外 SessionEnd hook #19638](https://github.com/QwenLM/qwen-code/issues/19638)、[子会话来源持久化 #19658](https://github.com/QwenLM/qwen-code/issues/19658)。

### ④ 多模态能力需要动态感知与结果完整性
当前焦点不是单纯增加模型入口，而是让会话正确感知能力变化，并避免不完整产物被误认为完整结果，见[图片工具状态 #19660](https://github.com/QwenLM/qwen-code/issues/19660)与[多模态截断结果 #19632](https://github.com/QwenLM/qwen-code/issues/19632)。

### ⑤ Web Shell 强调操作可达性与可解释性
用户提出[逐条消息回退按钮 #19626](https://github.com/QwenLM/qwen-code/issues/19626)，开发侧同步推进[移动语音入口 #19650](https://github.com/QwenLM/qwen-code/pull/19650)与[审批拒绝解释 #19667](https://github.com/QwenLM/qwen-code/pull/19667)，体现对日常操作效率的持续打磨。

## 6. 开发者关注点

- **长会话成本持续累积。** 完整历史反复解析、导出载入内存、大 JSON-RPC 帧跨进程传输，是延迟与内存诉求的共同来源。关注：[流式导出 #19607](https://github.com/QwenLM/qwen-code/issues/19607)、[超大 ACP 载荷引用化 #19599](https://github.com/QwenLM/qwen-code/issues/19599)。
- **平台分发也是可靠性问题。** macOS 企业安全软件与 Linux 安装格式差异，会直接影响扫描性能和升级体验。关注：[#19601](https://github.com/QwenLM/qwen-code/issues/19601)、[#19551](https://github.com/QwenLM/qwen-code/issues/19551)。
- **边界验证需要覆盖真实调用链。** 仅 helper 测试不足以证明 MCP、fork 与跨工作区行为正确；同时也要避免过严路径规则误伤合法目录。关注：[#19636](https://github.com/QwenLM/qwen-code/issues/19636)、[#19649](https://github.com/QwenLM/qwen-code/pull/19649)。
- **自动化测试自身的效率与稳定性成为维护重点。** 慢测试复用优化与重复出现的移动端 flaky 测试，表明团队同时面临运行成本和信号质量压力。关注：[#19651](https://github.com/QwenLM/qwen-code/pull/19651)、[#19654](https://github.com/QwenLM/qwen-code/issues/19654)。

**今日判断：**Qwen Code 正在补强常驻、多会话、托管化运行的工程基础。部署侧宜优先验证 macOS 扫描器、Hosted Session 并发恢复及 Linux 更新路径；开发侧则值得持续跟踪增量索引和工作区隔离相关改动。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报｜2026-12-09

> **数据说明**：本次提供的数据包含 1 条 Issue、2 条 PR，均为开放状态，更新时间均为 2026-12-08。虽然数据来源标注为 `Hmbown/DeepSeek-TUI`，但条目指向 `codewhale-hq/Codewhale`；以下按条目实际指向生成链接，仓库归属仍需核实。因样本有限，不补足至 10 条，也不据此推断社区整体热度。

## 1. 今日速览

本次动态主要围绕模型目录维护、推理服务商接入与 Rust 依赖安全展开：模型目录的预选配置与 Models.dev 当前数据存在冲突，另有 PR 提议内置 Inference.net 服务商描述符。安全维护方面，一项 PR 正在更新 Pet 独立 Cargo 工作区的锁文件；上述变更均未合并，过去 24 小时无新版本发布。

## 2. 社区热点 Issues

### [#7744：协调模型目录预选配置与 Models.dev 当前数据](https://github.com/codewhale-hq/Codewhale/issues/7744)

- **状态 / 作者**：OPEN · `laozidabo`
- **核心问题**：模型目录的预选配置与 Models.dev 当前数据冲突，导致目录刷新无法更新内置回退目录。
- **为何重要**：涉及模型元数据同步与回退目录维护。若冲突持续存在，内置目录可能难以及时跟随上游数据更新。
- **社区反应**：目前 **0 评论、0 👍**，尚无可见讨论或共识；该条目以分支、提交或补丁形式提交贡献，但现有摘要不足以确认修复验证结果。

## 3. 重要 PR 进展

### [#7743：新增 Inference.net 内置服务商描述符](https://github.com/codewhale-hq/Codewhale/pull/7743)

- **状态 / 作者**：OPEN · `atbe`
- **功能内容**：在 `crates/config/assets/provider_descriptors.json` 中新增 `inference-net` 描述符，将 Inference.net 作为内置的 OpenAI 兼容服务商。
- **接口地址**：`https://api.inference.net/v1`
- **开发者价值**：有望减少手动配置服务商的步骤，扩展可直接选择的推理服务。
- **当前反馈**：0 👍；评论数未提供。暂不能确认测试、评审或合并进度。

### [#7742：更新 Pet TUI 锁文件中的 serde_json 与 rustix](https://github.com/codewhale-hq/Codewhale/pull/7742)

- **状态 / 作者**：OPEN · `laozidabo`
- **修复内容**：Pet 拥有独立 Cargo 工作区，根工作区更新后，其锁定依赖仍涉及三项 RustSec 公告，因此需要单独更新。
- **已知细节**：将 `serde_json` 从 `1.0.151` 升至 `1.0.157`，对应 `RUSTSEC-2026-0649` 与 `RUSTSEC-2026-0650`；同时更新 `rustix`，但摘要未给出具体版本及第三项公告编号。
- **开发者价值**：补齐独立工作区的依赖安全维护，避免仅更新根工作区而遗漏子项目。
- **当前反馈**：0 👍；评论数未提供。尚不能视为已发布的安全修复。

## 4. 功能需求趋势

当前仅有 1 条 Issue，无法可靠判断“社区最关注”的整体方向；结合两条 PR，可观察到以下维护信号：

| 方向 | 观察 |
|---|---|
| **模型目录同步与可靠性** | 关注预选配置与上游 Models.dev 数据的一致性，确保内置回退目录可持续更新。[#7744](https://github.com/codewhale-hq/Codewhale/issues/7744) |
| **推理服务商扩展** | 通过内置描述符增加 OpenAI 兼容服务商，降低接入配置成本。[#7743](https://github.com/codewhale-hq/Codewhale/pull/7743) |
| **依赖安全维护** | 将安全更新覆盖到独立 Cargo 工作区，而不只处理根工作区。[#7742](https://github.com/codewhale-hq/Codewhale/pull/7742) |

本次数据未体现 IDE 集成、性能优化等方向的新增需求。

## 5. 开发者关注点

- **外部模型数据变动可能阻断目录刷新**：需重点验证预选配置与上游数据的兼容性，以及刷新后的回退目录是否正确生成。[#7744](https://github.com/codewhale-hq/Codewhale/issues/7744)
- **服务商接入仍在完善**：Inference.net PR 聚焦内置描述符；合并前值得关注配置识别与接口兼容性验证。[#7743](https://github.com/codewhale-hq/Codewhale/pull/7743)
- **多工作区存在安全更新遗漏风险**：根工作区依赖升级并不代表独立工作区同步完成，需分别检查锁文件与安全扫描结果。[#7742](https://github.com/codewhale-hq/Codewhale/pull/7742)

**后续观察重点**：目录冲突是否完成验证、Inference.net 接入是否通过评审，以及 Pet 锁文件更新是否消除相关安全告警。当前互动数据不足，不能将这些维护信号认定为社区高频需求。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*