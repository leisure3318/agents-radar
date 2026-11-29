# AI CLI 工具社区动态日报 2026-11-29

> 生成时间: 2026-11-29 02:51 UTC | 覆盖工具: 9 个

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
**日期：2026-11-29｜基于所提供的社区动态快照**

## 1. 生态全景

AI CLI 工具的竞争重点，正从模型接入与单次代码生成，转向**跨端执行、长时任务和多代理工作流的可靠性**。权限策略能否跨 Shell、MCP、插件及不同客户端一致生效，是本期最广泛的共同关注点。MCP 集成也从“发现工具”深入到指令传递、认证恢复、能力去重和错误诊断。发布层面，Qwen Code 有明确的新版本交付，OpenCode 与 Gemini CLI 则呈现较密集的开放 PR 活动，但提案活跃不等于能力已经上线。

## 2. 各工具活跃度对比

> Issue、PR 数均指统计窗口内的**更新条目**，不是新增数。不同工具的展示覆盖度不同，不能直接将条目数量视为用户规模或产品质量排名。

| 工具 | 更新 Issues 数 | 更新 PR 数 | Release 情况 | 数据口径与状态 |
|---|---:|---:|---|---|
| **Claude Code** | 50 | 0 | 无新 Release | 展示其中 30 条 Issue |
| **OpenAI Codex** | 50 | 3 | 无新 Release | 展示 30 条 Issue；3 条 PR 均关闭，合并未知 |
| **Gemini CLI** | 9 | 9 | 无新 Release；一次 nightly 发布失败 | 全部覆盖；9 条 PR 均开放 |
| **GitHub Copilot CLI** | 6 | 0 | 无新 Release | 6 条 Issue 均开放、待分诊 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所给数据过去 24 小时无活动 |
| **OpenCode** | 50 | 50 | 无新 Release | 展示 30 条 Issue、20 条 PR |
| **Pi** | 16 | 2 | 无新 Release | 15 条 Issue 关闭；2 条 PR 关闭，合并未知 |
| **Qwen Code** | 至少 10* | 至少 10* | 5 条发布记录 | 含 CLI 正式版、预览版、nightly、SDK、Desktop |
| **DeepSeek TUI** | 0 | 0 条可确认 | 无新 Release | 另收录 1 条跨仓库 PR，不计入本仓库活动 |

\* Qwen Code 摘要各精选了 10 条 Issue 和 PR，**未给出完整总数**。Pi 条目链接指向 `earendil-works/pi`，与标注的监测仓库不同；DeepSeek TUI 的唯一 PR 指向 Codewhale，均需核验仓库映射。

**直接观察：**OpenCode 在已知统计范围内的 PR 更新数量最突出；Claude Code、Codex 的反馈条目较多；Qwen Code 是本批数据中唯一明确出现新版本发布的工具，但其 5 条记录包含多种分发渠道，并非 5 次独立核心升级。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **跨执行路径的权限一致性** | Claude Code、Codex、Gemini CLI、OpenCode、Pi、Qwen Code | hooks、deny 规则、工具隐藏、Plan 模式等限制，在 Shell、MCP、插件或不同入口下是否仍然有效。**配置策略与实际隔离边界需要分清。** |
| **MCP 能力完整可用** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Pi、Qwen Code | 工具已启用却未暴露、服务指令丢失、Skills 重复、认证循环、过滤失效等。需求已从“连接成功”升级为“模型正确发现并使用能力”。 |
| **长时任务与会话恢复** | Claude Code、Codex、Copilot CLI、Qwen Code；Pi 涉及持久化资源管理 | 空闲退出、跨设备接力、中断恢复、故障切换、压缩副作用及数据清理。核心是避免重建上下文和重复执行。 |
| **自动化接口可信度** | Codex、Gemini CLI、OpenCode、Qwen Code | JSON 事件遗漏、状态不收敛、Shell 失败误报成功、ACP 计划或报告未送达。机器可读协议正成为生产集成的关键依赖。 |
| **成本与资源可观测性** | Claude Code、Codex、Copilot CLI、Pi、OpenCode | 缓存命中、额度提示、审批模型开销、扩展用量记账、失败回合用量记录。用户开始要求统计**完整工作流成本**，而不只是主模型调用。 |
| **输入与跨平台可靠性** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Qwen Code | Windows/WSL Shell、IME、剪贴板、组织登录、Vim 快捷键、移动端输入等。基础交互仍可能成为能力落地的阻塞点。 |

这些是跨项目重复出现的**需求信号**，并不意味着各工具存在相同根因，也不能将待分诊报告统一视为已确认缺陷。

## 4. 差异化定位分析

以下定位依据本期工程活动与反馈重心推断，不代表完整产品能力评测。

| 工具 | 功能侧重与技术路线信号 | 更相关的目标用户 |
|---|---|---|
| **Claude Code** | Desktop、云端、本地与 Remote Control 协同；插件、MCP 和长期会话组织 | 在本地与云端之间切换、需要持续项目上下文的开发者 |
| **OpenAI Codex** | 沙箱、`app-server`、远程执行与 JSON 事件接口；多客户端、多代理协调 | 将 Agent 接入自动化平台、内部工具和团队工作流的工程团队 |
| **Gemini CLI** | 无头执行、stream-json、策略配置、MCP 与 Hooks 迁移 | CI/脚本用户，以及迁移现有工具配置的开发者 |
| **GitHub Copilot CLI** | IDE/Headless 集成、组织认证、辅助审批及桌面交互 | IDE 集成用户、组织账号用户及希望延续现有 GitHub 工作流的团队 |
| **OpenCode** | 远程 Environment 抽象、配对机器、`workerd`、ACP、桌面与移动入口 | 需要多环境部署、协议集成及较强定制能力的团队 |
| **Pi** | SDK/扩展宿主能力、持久化会话、压缩、存储和多供应商兼容 | 构建自有 Agent 产品、嵌入式应用和扩展的开发者 |
| **Qwen Code** | Hosted Harness、Broker、Managed Agent、Workspace 生命周期，配合 CLI/SDK/Desktop 交付 | 托管 Agent 平台、企业集成及多入口部署团队 |
| **Kimi Code CLI** | 本期无活动样本 | 无法据此判断定位或迭代阶段 |
| **DeepSeek TUI** | 本期无可确认的本仓库开发动态 | 不宜用跨仓库模型接入 PR 推断其产品路线 |

**关键差异：**Claude Code、Copilot CLI 的本期反馈更偏向开发者使用链路；Codex、Gemini CLI 更突出程序化执行接口；OpenCode、Qwen Code 展现出多环境运行与托管编排方向；Pi 则更接近可嵌入、可扩展的 Agent 基础组件。

## 5. 社区热度与成熟度

### 活跃度：区分“反馈多”“开发多”和“讨论深”

- **OpenCode：可见工程活动最密集。** 已知有 50 条 Issue、50 条 PR 更新；最高单条 Issue 为 10 条评论，讨论深度也高于本批多数项目。
- **Qwen Code：交付与基础设施迭代并行。** 有明确版本发布，PR 涵盖调度、恢复、验证门禁和多端交互，呈现快速工程化推进特征。
- **Gemini CLI：修复提案集中。** 9 条 Issue、9 条开放 PR，且 Hooks 迁移、Skills 文档等已有对应修复提案，但尚未交付。
- **Claude Code、Codex：反馈规模较大，公开讨论较浅。** 各有 50 条更新 Issue，但展示样本中单条最多仅 2 条评论，不能称为高共识热点。
- **Pi：关闭处理密集，但结果不透明。** 16 条 Issue 中 15 条关闭；缺少关闭理由，不能据此推断修复效率。
- **Copilot CLI：本期样本较小且处于分诊阶段。** Kimi Code CLI、DeepSeek TUI 则缺少足够活动证据。

### 成熟度：问题复杂度上升，不等于问题更少

这些反馈说明，多个工具已进入涉及**并发、恢复、策略继承和资源回收**的复杂使用阶段。不过，单日 Issue 数不能衡量稳定性，PR 数不能衡量交付能力，关闭率也不能衡量修复质量。更可靠的成熟度指标应是：复现确认率、修复进入版本的时间、回归测试覆盖，以及升级后的问题复发率。

## 6. 值得关注的趋势信号

### ① 安全控制正在从工具审批走向执行环境治理
多个项目都出现“某入口受限、另一入口不一致”的报告。

**开发者参考：**不要只验证内置文件工具；应覆盖 Shell、MCP、插件、子代理及配置写入路径。处理不可信仓库时，使用操作系统或容器级隔离，不能仅依赖提示词、模式名称或工具隐藏。

### ② Agent 正从对话产品变成持久任务系统
远程接力、空闲保活、故障切换、任务恢复和资源回收同时出现，说明竞争焦点正转向任务生命周期管理。

**开发者参考：**选型时测试中断后的状态恢复、外部副作用核对、重复执行防护和资源清理，而非只测试正常完成路径。Qwen Code 的恢复发布是进展，但不能替代对首次执行等独立场景的验证。

### ③ 自动化协议正确性正在成为生产门槛
Codex 的事件遗漏、Gemini CLI 的失败误报，以及 OpenCode 的 ACP 用量遗漏，都可能让上层系统作出错误判断。

**开发者参考：**为 JSON/ACP 接口建立契约测试，至少检查退出码、终态、事件完整性、用量及取消语义；不要以自然语言总结作为唯一成功依据。

### ④ 成本优化开始覆盖整个 Agent 调用链
缓存、压缩、审批、子代理和扩展调用，都可能产生主任务之外的开销。

**开发者参考：**用“成功完成一个任务的总成本与耗时”比较工具，同时计入重试、压缩、审批及恢复成本，而不是只比较模型单价。

### ⑤ 真实环境验证将成为差异化能力
Windows/WSL、组织认证、多字节 Workspace 标识和真实发布产物登录，暴露出单元测试难以覆盖的边界。

**开发者参考：**建立贴近实际部署的验收矩阵，覆盖操作系统、Shell、身份体系、区域端点与真实安装包。对中文团队，额外测试 IME、中文路径和多字节身份标识。

---

**综合判断：**当前更值得技术决策者关注的，不是哪个 CLI 新增了最多功能，而是哪个工具能在目标环境中提供**可验证的权限边界、可信的自动化状态和可恢复的任务生命周期**。本期数据可用于确定验证优先级，但不足以给出整体稳定性或安全性排名。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-11-29｜基于所提供的 20 条 PR、15 条 Issue**

> **统计口径说明：**所给 PR 的评论数均为 `undefined`、👍均为 0，因此无法核实其评论排名或讨论活跃度。下列“热门排行”是结合 **Issue 需求呼应、影响范围与功能价值**形成的关注优先级，并非真实热度榜。展示的 PR 全部为 **OPEN**，没有已合并或 Draft 的记录。

## 1. 热门 Skills 排行

| 优先级 | Skill / PR | 功能与本次动态 | 社区关注点 | 当前状态 |
|---|---|---|---|---|
| 1 | **skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离触发评测任务，处理 Windows 子进程及运行失败 | **评测是否可信**。与 [#556](https://github.com/anthropics/skills/issues/556)（13 评论）、[#1352](https://github.com/anthropics/skills/issues/1352)（6 评论）反映的低触发率、并发误判问题方向一致；不能仅据摘要认定已完整解决 | OPEN |
| 2 | **webapp-testing** · [#1980](https://github.com/anthropics/skills/pull/1980) | 调整服务启动脚本，避免使用 `shell=True` | **Agent 执行命令的安全边界**，尤其是用户或模型生成命令带来的注入风险 | OPEN |
| 3 | **mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 MCP ≥2 的客户端导入名称及自定义 HTTP headers 配置方式 | **依赖升级兼容性**：让 MCP 连接代码继续可运行 | OPEN |
| 4 | **docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 将 LibreOffice 超时报告为错误，并校验输出是否仍含修订标记 | **避免“假成功”**，提升文档交付可信度；同类质量问题还见 [#2018](https://github.com/anthropics/skills/issues/2018) 的无效 XML 报告 | OPEN |
| 5 | **xlsx** · [#2019](https://github.com/anthropics/skills/pull/2019) | 修复工作表级命名与别名导致的外部链接风险漏检 | **表格隐性依赖识别**，降低重算及交付阶段的漏检风险 | OPEN |
| 6 | **notion-spec-to-implementation / quantitative-resume-auditor** · [#1245](https://github.com/anthropics/skills/pull/1245) | 一个 PR 提交两个 Skill；已给摘要主要介绍将 Notion 规格转成任务、验收标准和进度跟踪 | **从需求到执行的闭环**；简历审计 Skill 的具体实现细节在摘要中不足 | OPEN |
| 7 | **md2video-audio** · [#1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经幻灯片流程转换为带配音的 MP4 视频 | **内容生产自动化**；“零成本”“专业级”等为提交者描述，尚无验证数据 | OPEN |
| 8 | **pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 支持 Python 复古游戏创建、调试，以及无头输入运行、画面与状态检查 | **生成后可验证**的垂直开发流程；3 月创建、11 月仍有更新，但不能据此判断合并临近 | OPEN |

**总体特征：**这些重点 PR 中，基础工具与现有 Skill 的可靠性修复占据显著位置，新增场景并非唯一主线。

## 2. 社区需求趋势

### ① 安全治理与可信分发：讨论最集中的议题
- [#492](https://github.com/anthropics/skills/issues/492)：**46 评论、3 👍**，是展示的 Issues 中评论最多的一条。关注社区 Skill 使用 `anthropic/` 命名空间可能造成的官方身份混淆与权限信任问题。
- [#412](https://github.com/anthropics/skills/issues/412)：提出 Agent 治理 Skill，覆盖策略执行、威胁检测、信任评分和审计轨迹；状态为 CLOSED，**不等同于功能已落地**。

**需求方向：**来源标识、权限边界、执行审计与治理型 Skills，而不只是增加功能。

### ② 组织级复用：让 Skills 成为团队资产
- [#228](https://github.com/anthropics/skills/issues/228)：**17 评论、8 👍**，希望在 Claude.ai 内直接实现组织共享，替代手动下载、转发和上传。

**需求方向：**共享库、统一分发与团队协作。此项属于跨产品的平台能力需求，不能直接当作 Claude Code 新 Skill 提案。

### ③ 创建与评测闭环：先解决“能否正确触发”
- [#556](https://github.com/anthropics/skills/issues/556)：报告 `claude -p` 评测中出现 0% 触发率。
- [#1352](https://github.com/anthropics/skills/issues/1352)：报告并发 worker 交叉匹配 UUID，导致近零触发率。
- [#2064](https://github.com/anthropics/skills/issues/2064)：指出 Skill 描述只讲“做什么”，未说明“何时使用”。

**需求方向：**可靠的触发测试、准确的元数据和可操作的编写规范，是 Skills 扩张的基础设施。

### ④ 长任务记忆与质量门禁：面向持续运行的 Agent
- [#1329](https://github.com/anthropics/skills/issues/1329)：**10 评论**，提议 `compact-memory`，用紧凑符号表示 Agent 状态。
- [#1385](https://github.com/anthropics/skills/issues/1385)：**8 评论**，提出“任务前校准 → 对抗审查 → 交付验证”的质量门禁，11 月 25 日仍有更新。

**需求方向：**低开销状态管理与全过程质量控制；这是样本中较明确的新增 Skill 方向。

### ⑤ 上下文效率与文档可靠性：从“可用”走向“可交付”
- [#1487](https://github.com/anthropics/skills/issues/1487)：报告 `claude-api` 一次注入约 156k tokens。
- [#189](https://github.com/anthropics/skills/issues/189)：**6 评论、9 👍**，反馈插件重复内容占用上下文。
- [#2018](https://github.com/anthropics/skills/issues/2018)：报告 DOCX 合并脚本可能生成无效 XML，且直接覆盖输入文件。

**需求方向：**按需加载、去重、输出校验与安全写入。给定样本不足以支持“代码审查、测试生成是最热门需求”的判断。

## 3. 高潜力待合并 Skills

**无法验证“评论活跃”，也无法预测近期合并。**以下按需求匹配度、修复范围和更新情况，列为优先跟踪候选，均为 OPEN。

| 待跟踪 PR | 潜力判断 | 主要不确定性 |
|---|---|---|
| [skill-creator #1298](https://github.com/anthropics/skills/pull/1298) | 对应多条高讨论度评测问题，修复价值可覆盖整个 Skill 开发链路 | 跨平台与并发改动需要充分验证 |
| [skill-creator #1681](https://github.com/anthropics/skills/pull/1681) | 修复打包脚本直接执行失败及过时路径；**11 月 19 日更新**，是展示 PR 中最近更新的一条 | 最近更新不代表维护者已接受 |
| [skill-creator #1997](https://github.com/anthropics/skills/pull/1997) | 修正 YAML frontmatter 标量解析，避免评测与描述优化使用失真的元数据 | 需确认 YAML 边界情况覆盖 |
| [webapp-testing #1980](https://github.com/anthropics/skills/pull/1980) | 命令注入风险明确，属于值得优先审查的安全修复 | 需兼顾现有命令链与启动方式兼容性 |
| [docx #1792](https://github.com/anthropics/skills/pull/1792) | 超时处理与结果验证直接影响交付可信度，验收目标清晰 | 缺少测试结果和维护者审批信息 |

**观察重点：**短期更值得跟踪的是基础设施与可靠性修复；新增场景如 [Notion 工作流 #1245](https://github.com/anthropics/skills/pull/1245)、[Markdown 转视频 #1703](https://github.com/anthropics/skills/pull/1703) 有应用潜力，但当前缺乏可量化的社区认可证据。

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“功能集合”升级为“可信分发、准确触发、节省上下文且交付可验证”的可靠执行体系——以[命名空间安全](https://github.com/anthropics/skills/issues/492)、[触发评测](https://github.com/anthropics/skills/issues/556)和[组织共享](https://github.com/anthropics/skills/issues/228)最具代表性。**

---

# Claude Code 社区动态日报
**日期：2026-11-29**  
数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)

## 1. 今日速览

过去 24 小时无新 Release，也无 PR 更新；社区反馈主要集中在 **Desktop／云端／本地执行的一致性、MCP 与插件工具加载，以及会话管理**。值得优先关注的报告包括同一提示被云端与本地重复执行、预加载工具未向模型声明，以及 Windows 下 Bash 无法启动。

本期数据包含 50 条更新 Issue，其中提供了评论数最多的 30 条详情；以下分析基于这 30 条。讨论量整体较低，单条最多 2 条评论，相关问题均不应视为已获官方确认。

## 2. 社区热点 Issues

> 以下按潜在影响与技术相关性筛选，而非仅按评论数排序。除特别说明外，均处于 **OPEN** 状态。

| Issue | 核心内容与重要性 | 社区反应 |
|---|---|---|
| **[云端与本地重复执行同一提示 #112926](https://github.com/anthropics/claude-code/issues/112926)** | WSL 用户报告：绑定本地环境的 Desktop Code 线程同时被云端 worker 与本地环境处理。若属实，可能造成重复操作、资源浪费及工作区冲突，值得优先排查任务路由。 | 0 评论、0 👍，尚无讨论佐证。 |
| **[预加载 MCP／mod 工具未向模型声明 #112925](https://github.com/anthropics/claude-code/issues/112925)** | Windows Code Mode 下，设置 `alwaysLoad`、`isDeferred: false` 的工具据报仍未提供给模型。这会影响工具可发现性，使“已配置”与“可调用”出现脱节。 | 标记 `has repro`；0 评论、0 👍。 |
| **[Windows Desktop Bash 无法启动命令 #112918](https://github.com/anthropics/claude-code/issues/112918)** | 报告称 Code tab 中 Bash 无法执行任何命令，但 PowerShell 正常。若涉及常用 Shell 链路，将直接阻断依赖 Bash 的开发流程。 | 0 评论、0 👍，摘要提供了 Windows 与 Git 环境信息。 |
| **[Remote Control 空闲 60 分钟后退出 #112917](https://github.com/anthropics/claude-code/issues/112917)** | Windows 用户称会话在空闲恰好 60 分钟后退出，并指出约自 11 月 18 日开始出现。影响远程会话的持续可用性与无人值守工作流。 | 标记 `regression`；0 评论、0 👍。 |
| **[macOS 远程目录无法供云端会话使用 #112890](https://github.com/anthropics/claude-code/issues/112890)** | Remote Control 目录已列出，却显示 `not_available` 且无原因。除了连接可用性，问题还暴露了错误诊断信息不足。 | 1 评论、1 👍，是所展示条目中唯一获得 👍 的 Issue。 |
| **[插件与 MCP 重复列出 Skills #112932](https://github.com/anthropics/claude-code/issues/112932)** | Cloudflare 插件内置 22 个 Skills，其 MCP 服务又提供同名 Skills，导致列表重复。反映插件与 MCP 能力聚合时需要去重和来源识别。 | 标记 `has repro`；0 评论、0 👍。 |
| **[上下文编辑疑似破坏 Prompt Cache #112922](https://github.com/anthropics/claude-code/issues/112922)** | 报告称最新工具结果很短时，`clear_tool_uses_20250919` 会多保留一个旧结果，进而破坏缓存。值得关注其对重复请求成本和性能稳定性的潜在影响。 | 0 评论、0 👍，尚无独立验证。 |
| **[Write/Edit 授权前编辑拟写入内容 #112913](https://github.com/anthropics/claude-code/issues/112913)** | 请求在 TUI 权限确认界面直接修改拟写入内容，而非只能接受或拒绝。有望减少重新生成与反复确认，让开发者更精细地控制文件变更。 | **2 评论**、0 👍，为本期展示条目中评论最多的一项。 |
| **[会话历史绑定字面 cwd 路径 #112914](https://github.com/anthropics/claude-code/issues/112914)** | 用户指出路径派生的会话标识会在目录移动、重命名、路径碰撞及符号链接场景下产生历史丢失或重复。关系到长期项目的会话连续性。 | 1 评论、0 👍；是此前被自动关闭请求的后续反馈。 |
| **[模型行为、额度消耗与错误率投诉 #112930](https://github.com/anthropics/claude-code/issues/112930)** | 一名重度 Windows 用户反馈拒绝／转交用户处理增多、额度消耗高，并考虑取消订阅。体现用户对端到端任务完成率与成本可预期性的关注，但不能据此认定模型整体退化。 | 1 评论、0 👍，目前属于单个用户的体验报告。 |

## 3. 重要 PR 进展

过去 24 小时内**没有更新的 PR**，因此无可筛选的 10 项进展，也无法根据当前数据确认上述问题已有修复提交。

后续可关注：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)。

## 4. 功能需求趋势

以下为所提供 Issue 样本中的需求方向，不代表全量社区的热度排名。

- **无人值守任务与云端生命周期控制**  
  用户希望预批准任务能在指定时间、额度重置或依赖任务完成后自动启动，也希望云端 VM 能保活，并在重启或回收前告警。需求正从“启动一次对话”转向“管理持续运行的任务”。  
  相关：[延迟启动任务 #112933](https://github.com/anthropics/claude-code/issues/112933)、[VM 生命周期控制 #112921](https://github.com/anthropics/claude-code/issues/112921)。

- **更细粒度的人类控制与 Agent 配置**  
  除审批前编辑文件变更外，还有用户提出按 Agent 声明推理意图，而非仅依赖统一的 reasoning effort 设置。共同方向是让执行策略更明确、可控。  
  相关：[授权前编辑 #112913](https://github.com/anthropics/claude-code/issues/112913)、[按 Agent 声明推理意图 #112931](https://github.com/anthropics/claude-code/issues/112931)。

- **插件开发接口与缓存控制**  
  开发者希望 mod 能为工具服务器提供固定或会话启动时生成的 `instructions`，并希望插件能设置请求中的 Prompt Cache 断点，增强工具语义表达与成本优化能力。  
  相关：[工具服务器 instructions #112924](https://github.com/anthropics/claude-code/issues/112924)、[插件控制缓存断点 #112920](https://github.com/anthropics/claude-code/issues/112920)。

- **项目与会话的稳定组织**  
  需求覆盖目录迁移后保留历史、左侧项目树展示线程，以及避免学习与开发对话混杂。核心是提升长期、多线程工作的可检索性。  
  相关：[会话标识稳定性 #112914](https://github.com/anthropics/claude-code/issues/112914)、[项目线程导航 #112916](https://github.com/anthropics/claude-code/issues/112916)、[对话组织 #112909](https://github.com/anthropics/claude-code/issues/112909)。

- **桌面端体验与系统权限透明度**  
  用户提出流式回答自动朗读，以及不依赖永久后台活动权限的更新方式，体现对易用性和系统权限自主权的诉求。  
  相关：[流式自动朗读 #112929](https://github.com/anthropics/claude-code/issues/112929)、[更新机制调整 #112928](https://github.com/anthropics/claude-code/issues/112928)。

## 5. 开发者关注点

1. **跨端执行与额度状态需要一致。**  
   重复执行报告之外，还有用户称达到 5 小时用量限制后，Desktop 仍能响应而 CLI 已被阻断。对开发者而言，执行位置、任务归属与额度状态都需要更清晰。  
   相关：[重复执行 #112926](https://github.com/anthropics/claude-code/issues/112926)、[跨端额度表现差异 #112934](https://github.com/anthropics/claude-code/issues/112934)。

2. **工具链可靠性比“配置成功”更重要。**  
   工具未向模型声明、Skills 重复，以及 hook 放行 Bash 后 `allowed_domains` 仍未放行的报告，提示工具加载、权限和网络访问之间需要更一致的行为与诊断。  
   相关：[#112925](https://github.com/anthropics/claude-code/issues/112925)、[#112932](https://github.com/anthropics/claude-code/issues/112932)、[#112936](https://github.com/anthropics/claude-code/issues/112936)。

3. **长时会话需要可恢复、可解释。**  
   空闲退出、远程目录不可用但无原因，以及目录改名后历史失联，会增加开发者重新建立上下文的成本。  
   相关：[#112917](https://github.com/anthropics/claude-code/issues/112917)、[#112890](https://github.com/anthropics/claude-code/issues/112890)、[#112914](https://github.com/anthropics/claude-code/issues/112914)。

4. **成本反馈应与实际任务产出关联。**  
   模型行为投诉与缓存问题虽处于不同层面，但都指向同一诉求：减少无效消耗，让任务完成率、缓存效果和额度支出更可观测。  
   相关：[#112930](https://github.com/anthropics/claude-code/issues/112930)、[#112922](https://github.com/anthropics/claude-code/issues/112922)。

**今日判断：** 本期更突出的信号不是新能力扩张，而是复杂工作流下的可靠性与可控性需求。建议优先跟踪跨端重复执行、工具声明缺失和远程会话中断是否获得复现确认；当前数据尚不能支持“普遍故障”或“已修复”的结论。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-11-29｜数据来源：[openai/codex](https://github.com/openai/codex)**

## 1. 今日速览

过去 24 小时无新 Release，社区反馈集中在**沙箱与权限边界、远程会话协调，以及 CLI 自动化事件完整性**。PR 侧出现 MCP 工具按连接器筛选、远程测试环境和 Bubblewrap 探测前权限检查等改动，但所给数据仅显示 PR 已关闭，不能据此确认已合并或发布。

**数据口径：**本期共有 50 条更新的 Issue，以下分析基于展示的 30 条；PR 数据共 3 条，全部列出。Issue 讨论量普遍较低，最高仅 2 条评论、均为 0 个 👍，不宜将个案直接解读为广泛共识。

## 2. 社区热点 Issues

以下按潜在影响和开发者相关性选取，**均处于 OPEN 状态**；描述属于提交者报告，尚不能视为维护者已确认的结论。

| Issue | 核心问题与重要性 | 社区反应 |
|---|---|---|
| [#64487 项目配置与信任边界](https://github.com/openai/codex/issues/64487) | 报告称 `app-server` 在 `thread/start` 时信任未受信任项目，且项目级 `sandbox_mode` 会替换用户沙箱与拒绝规则。涉及配置优先级及安全边界，应优先核实。 | 1 条评论，0 👍 |
| [#64486 命令规则与 hooks 约束](https://github.com/openai/codex/issues/64486) | 提交者报告不同 shell 形式、错误配置或失败的 hook 等情况下，命令约束未按预期生效。对依赖 hooks 实施策略的团队尤其重要。 | 1 条评论，0 👍 |
| [#64509 Linux 沙箱导致 Node 同步子进程失败](https://github.com/openai/codex/issues/64509) | 在禁网的 `workspace-write` 或 `read-only` 沙箱中，带管道 stdio 的 `spawnSync`、`execSync` 等被报告返回 `EPERM`，可能阻断构建、测试和脚本工具链。 | 2 条评论，并列本期最高；0 👍 |
| [#64498 Windows 安装更新失败](https://github.com/openai/codex/issues/64498) | `install.ps1` 遇到旧安装遗留的 `bin` junction 时，出现 “untrusted mount point”。直接影响既有用户的升级路径。 | 2 条评论，并列最高；0 👍 |
| [#64495 远程恢复执行存在竞态](https://github.com/openai/codex/issues/64495) | 报告指出，忙碌检查与 `turn/start` 分离；若另一客户端在间隙启动 turn，`codex exec --remote resume` 仍可能干预活动任务。关系到多客户端并发正确性。 | 2 条评论，并列最高；0 👍 |
| [#64533 JSON 输出遗漏多代理协作事件](https://github.com/openai/codex/issues/64533) | `codex exec --json` 被报告静默丢弃 `SendMessage`、`FollowupTask` 等调用记录，影响外部编排、审计和可观测性。提交者称在 0.172.0 和指定主分支提交上验证。 | 新报告，0 条评论、0 👍 |
| [#64531 JSON 命令状态无法收敛](https://github.com/openai/codex/issues/64531) | 长命令让出后台 PTY 后，相关 `command_execution` 条目被报告持续为 `in_progress`，且聚合输出为空。依赖事件流判断任务完成的集成需重点关注。 | 新报告，0 条评论、0 👍 |
| [#64534 durable host 执行链路不触发 hooks](https://github.com/openai/codex/issues/64534) | 用户称 Work 会话经 Local Work executor 执行本机命令时，`~/.codex/hooks.json` 未运行，但 MCP 配置会被加载。暴露不同执行路径之间的配置行为差异。 | 新报告，0 条评论、0 👍 |
| [#64521 正常 MIDI 开发遭安全误拦截](https://github.com/openai/codex/issues/64521) | Max for Live MIDI sequencer 开发被报告反复触发网络安全限制。值得关注安全分类准确性及正常开发任务的可用性。 | 1 条评论，0 👍 |
| [#64519 子代理无法唤醒空闲父代理](https://github.com/openai/codex/issues/64519) | 原生子代理能够确认父代理已结束 turn，却无法通知其恢复处理到期任务。这是多代理异步协作能力的明确需求。 | 1 条评论，0 👍 |

## 3. 重要 PR 进展

**本期仅提供 3 条 PR，全部列出，不补足至 10 条。三者状态均为 CLOSED；数据未提供合并结果、评审内容或有效评论数。**

### [#64527 按 Connector ID 筛选 MCP 工具](https://github.com/openai/codex/pull/64527)
- **改动：**增加可选 `connectorId` 参数，支持从单个 MCP server 的工具集合中筛选特定连接器的工具。
- **意义：**面向 `codex_apps` 等承载多个连接器的服务，可减少客户端自行过滤工具清单的负担。
- **状态：**已关闭，是否合并待确认。

### [#64425 为远程 MCP 测试保留本地环境](https://github.com/openai/codex/pull/64425)
- **改动：**使用 `build_with_remote_and_local_env`，让远程测试中的 Python MCP fixtures 能访问所需本地环境。
- **意义：**修正测试环境装配问题，改善远程 MCP guardian elicitation 场景的测试可靠性。
- **状态：**已关闭，是否合并待确认。

### [#64422 Bubblewrap 探测前要求已解析的文件系统策略](https://github.com/openai/codex/pull/64422)
- **改动：**在探测候选 Bubblewrap 可执行文件前，依据配置的文件系统策略评估路径。
- **意义：**将权限判断前移至沙箱约束生效之前，强化启动阶段的边界检查。现有数据不足以认定它修复了本期其他沙箱报告。
- **状态：**已关闭，是否合并待确认。

## 4. 功能需求趋势

### ① 权限策略应清晰、可解释且跨执行路径一致
反馈不仅涉及权限不足，也涉及项目配置、hooks 和客户端权限设置是否真正生效。社区需要明确的配置优先级、拒绝原因及执行路径说明。  
相关：[项目信任与配置](https://github.com/openai/codex/issues/64487)、[hooks 行为](https://github.com/openai/codex/issues/64486)、[macOS 权限选择器缺失](https://github.com/openai/codex/issues/64488)。

### ② 远程开发需要持久会话与多客户端接力
需求正从“能够连接 SSH 主机”延伸至“切换设备仍能继续同一会话”，同时要求避免线程所有权冲突和活动任务被意外干预。  
相关：[多客户端会话连续性](https://github.com/openai/codex/issues/64508)、[远程恢复竞态](https://github.com/openai/codex/issues/64495)。

### ③ 自动化接口需要完整事件与可靠状态
JSON 输出中的事件遗漏、命令状态不收敛，以及不可用工具仍出现在模型定义中的报告，表明程序化集成需要更严格的协议一致性。  
相关：[协作事件遗漏](https://github.com/openai/codex/issues/64533)、[命令状态异常](https://github.com/openai/codex/issues/64531)、[工具可用性不一致](https://github.com/openai/codex/issues/64530)。

### ④ 用量管理从“查看余额”走向“预测与调节”
用户提出常驻的 5 小时／周额度指示、重置倒计时，以及根据成本与能力自动调节模型和推理强度。当前仍是需求信号，尚无高互动支持。  
相关：[CLI 用量指示器](https://github.com/openai/codex/issues/64505)、[自适应智能调节器](https://github.com/openai/codex/issues/64507)。

### ⑤ 多代理协作需要异步通知能力
除了分派任务，用户开始要求子代理主动通知父代理，以及外部系统完整接收协作过程。  
相关：[唤醒父代理](https://github.com/openai/codex/issues/64519)、[多代理事件输出](https://github.com/openai/codex/issues/64533)。

## 5. 开发者关注点

- **升级和沙箱启动仍是基础阻塞项。** Windows 安装遗留状态、MXC 准备失败和 Linux Node 同步子进程异常，可能让任务在实际执行前就中断。参考：[安装更新](https://github.com/openai/codex/issues/64498)、[MXC 准备失败](https://github.com/openai/codex/issues/64532)、[Node 执行异常](https://github.com/openai/codex/issues/64509)。
- **跨客户端、跨执行器行为需要统一。** WSL 设置指引、远程执行中的 hooks 加载，以及桌面权限入口均出现不一致反馈。参考：[Windows／WSL 指引](https://github.com/openai/codex/issues/64516)、[durable host hooks](https://github.com/openai/codex/issues/64534)。
- **“允许”设置需要可解释的结果。** 浏览器站点设为 Always allow 后仍被阻止，以及正常开发任务遭安全拦截，说明权限与安全判断需要更清晰的反馈。参考：[浏览器站点访问](https://github.com/openai/codex/issues/64520)、[Symphony 集成拦截](https://github.com/openai/codex/issues/64490)。
- **错误输出也应纳入敏感信息审查。** 有报告称 hook 拒绝信息被追加原始命令及参数；该 Issue 已关闭，但未提供关闭原因，不能据此判断已修复。参考：[拒绝信息携带原始命令](https://github.com/openai/codex/issues/64503)。

**分析结论：**本期值得优先跟踪的不是新增模型或发布节奏，而是**执行边界可信度、自动化接口完整性和远程会话一致性**。这些问题的讨论量虽小，却直接决定 Codex 能否稳定接入团队开发工作流。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-11-29

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本批数据包含 9 条 Issue、9 条 PR，以下全部覆盖，不额外补足至 10 条。部分记录更新时间为 11 月 28 日，按所提供的数据集纳入分析。

## 1. 今日速览

今日重点集中在 **自动化执行的结果可信度、MCP 集成可靠性，以及工具调用的安全边界**，相关问题与修复提案较为密集。发布方面没有新 Release，且 [nightly 发布失败 #30520](https://github.com/google-gemini/gemini-cli/issues/30520) 被标记为 P0；Hooks 迁移和 Skills 文档问题已有对应修复 PR，但本批 9 条 PR 均仍处于 Open 状态。

## 2. 社区热点 Issues

> 社区反馈整体仍处于早期：9 条 Issue 均为 0 👍，评论量为 0–2 条；其中 8 条带有 `status/need-triage` 标签。以下排序综合考虑潜在影响和处理进展，不代表已确认的严重程度。

| Issue | 核心问题与重要性 | 社区反应与状态 |
|---|---|---|
| [#30520 Nightly 发布失败](https://github.com/google-gemini/gemini-cli/issues/30520) | `v0.73.0-nightly.20261129.g60f8082b1` 发布工作流失败，影响该次 nightly 的交付。具体原因需查看工作流日志。 | **Open，P0 / release-failure**；机器人提交，0 评论。 |
| [#30511 配置与 Hooks 在异常时放行工具调用](https://github.com/google-gemini/gemini-cli/issues/30511) | 报告涉及项目配置自动批准工具、策略文件存在错误条目、阻断式 Hook 失败时的放行行为。若复现成立，会影响工具执行限制的可靠性。 | Open，待分诊；1 评论。尚不能据此认定为已确认漏洞。 |
| [#30510 策略匹配与工作区检查的边界](https://github.com/google-gemini/gemini-cli/issues/30510) | 报告指出策略依赖命令文本、工具名称或一次性路径解析，而非最终执行效果，提示策略规则与实际隔离能力之间可能存在落差。 | Open，待分诊；1 评论。 |
| [#30522 MCP 服务指令在交互模式和刷新后丢失](https://github.com/google-gemini/gemini-cli/issues/30522) | MCP 工具已可用，但服务端 `initialize.instructions` 据报未传递给模型，可能导致模型缺少正确使用工具所需的上下文。 | Open，待分诊；1 评论。涉及交互会话、认证及刷新流程。 |
| [#30517 无头 MCP 诊断隐藏底层错误](https://github.com/google-gemini/gemini-cli/issues/30517) | 错误诊断可能丢失原始异常，并建议在当前无头运行中无法输入的 `/mcp list`，增加自动化环境排障难度。 | Open，待分诊；2 评论，并列本批最高评论数。 |
| [#30514 Hooks 迁移后触发器不执行](https://github.com/google-gemini/gemini-cli/issues/30514) | Claude 的 `startup\|resume\|…` 匹配器被原样迁移，但 Gemini 使用精确字符串匹配，导致迁移成功却不触发。 | Open，待分诊；2 评论。已有对应修复 [PR #30523](https://github.com/google-gemini/gemini-cli/pull/30523)。 |
| [#30515 请求统一的单次尝试策略](https://github.com/google-gemini/gemini-cli/issues/30515) | `general.maxAttempts` 仅适用于主聊天模型，并非全局重试开关。需求是统一约束内部模型生成及可用性回退中的自动请求重发。 | **Closed**，1 评论；所给数据未说明关闭原因，不能视为已实现。 |
| [#30508 崩溃后恢复未发送的提示词草稿](https://github.com/google-gemini/gemini-cli/issues/30508) | 提议新增默认关闭的 `general.saveDraftPrompt` 和 `/save-prompt` 命令，在同一项目下恢复未提交输入，减少长提示词丢失。 | Open，待分诊；1 评论。当前仅为功能提案。 |
| [#30505 Skills 文档列出不支持的批量命令](https://github.com/google-gemini/gemini-cli/issues/30505) | 文档中的 `gemini skills enable --all`、`disable --all` 无法按示例使用，影响用户按文档操作的可信度。 | Open，待分诊；1 评论。已有对应修复 [PR #30506](https://github.com/google-gemini/gemini-cli/pull/30506)。 |

## 3. 重要 PR 进展

> 以下 9 条 PR **均未合并**；数据未提供有效评论数，因此不据此评价评审活跃度。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#30512 修正沙箱拒绝检测的退出码判断](https://github.com/google-gemini/gemini-cli/pull/30512) | 修正对 `exitCode: null` 的判断，避免其因 `!== undefined` 而进入沙箱拒绝检测流程。 | 标记为 **P1 / security**；有助于减少信号终止等场景下的错误归因。 |
| [#30521 为 stream-json 正确报告 Shell 失败](https://github.com/google-gemini/gemini-cli/pull/30521) | 修复无头模式中 Shell 非零退出仍输出 `"status": "success"`、且缺少错误对象和退出码的问题。 | 对 CI、脚本及上层 Agent 判断任务成败尤为重要；当前带有 `status/need-issue` 标签。 |
| [#30519 MCP 令牌失效后停止不当 OAuth 回退](https://github.com/google-gemini/gemini-cli/pull/30519) | 在已存令牌遭拒时，中止相关 SDK OAuth discovery / DCR 回退，并提供引导重新认证的 `UnauthorizedError`。 | 改善认证失效处理，避免进入未验证发现或空 `redirect_uris` 的注册路径。 |
| [#30513 修正系统配置与策略路径](https://github.com/google-gemini/gemini-cli/pull/30513) | 修复 A2A 服务的配置加载，使系统默认值和覆盖配置与用户、工作区配置共同生效，并保留工具限制。 | 关系到多层配置的一致性；关联 #30327，不能视为已解决本日报中的其他策略问题。 |
| [#30507 明确中止工具调用仍可能已产生效果](https://github.com/google-gemini/gemini-cli/pull/30507) | 调整无头模式下 MCP 调用被 SIGINT 中止后的记录，避免模型在恢复会话时将其理解为操作完全未执行。 | 有助于降低恢复后重复执行有副作用操作的风险。 |
| [#30523 修复 Hooks 迁移中的触发器分支](https://github.com/google-gemini/gemini-cli/pull/30523) | 将简单的正则“或”分支拆成多个字面量条目，适配原生精确匹配逻辑。 | 直接对应 [Issue #30514](https://github.com/google-gemini/gemini-cli/issues/30514)；不应理解为完整支持任意正则迁移。 |
| [#30516 修复 WSL2 图片粘贴](https://github.com/google-gemini/gemini-cli/pull/30516) | 改进 WSLg 剪贴板检测并加入 BMP 回退，处理 Windows 11 / WSL2 Ubuntu 下 `Alt+V` 静默失败。 | 标记为 **P2 / help wanted**，改善跨平台多模态输入体验。 |
| [#30509 为 CONSUMER_INVALID 提供可操作提示](https://github.com/google-gemini/gemini-cli/pull/30509) | 将缺失或无效 Google Cloud 项目引起的 `403 CONSUMER_INVALID` 转换为更明确的项目配置提示。 | 减少用户将项目配置问题误判为认证或配额问题。 |
| [#30506 修正 Skills 命令参考](https://github.com/google-gemini/gemini-cli/pull/30506) | 移除不支持的批量启停示例，保留指定技能名称的命令，并说明 `gemini skills list --all` 的用途。 | 对应 [Issue #30505](https://github.com/google-gemini/gemini-cli/issues/30505)，属于文档纠错，而非新增批量功能。 |

## 4. 功能需求趋势

基于本批 Issues，主要方向如下；样本互动量有限，更适合视为**当日信号**，而非社区长期共识。

- **安全策略需要可验证的执行边界**：反馈不仅关心规则是否配置，还关心错误时是否放行、文本匹配能否代表实际行为。代表：[配置失败放行 #30511](https://github.com/google-gemini/gemini-cli/issues/30511)、[策略匹配边界 #30510](https://github.com/google-gemini/gemini-cli/issues/30510)。
- **MCP 集成需要端到端一致性**：服务连接和工具发现之外，服务指令是否传递、刷新后是否保留、错误是否完整可见同样重要。代表：[#30522](https://github.com/google-gemini/gemini-cli/issues/30522)、[#30517](https://github.com/google-gemini/gemini-cli/issues/30517)。
- **无头自动化需要更强的可控性**：开发者希望明确控制请求尝试次数，并获得适用于非交互环境的诊断。代表：[单次尝试策略 #30515](https://github.com/google-gemini/gemini-cli/issues/30515)、[无头诊断 #30517](https://github.com/google-gemini/gemini-cli/issues/30517)。
- **迁移与文档必须保证“照做可用”**：配置迁移不能仅保留语法，还需保持执行语义；命令示例必须与实现一致。代表：[Hooks 迁移 #30514](https://github.com/google-gemini/gemini-cli/issues/30514)、[Skills 文档 #30505](https://github.com/google-gemini/gemini-cli/issues/30505)。
- **会话韧性与输入保护**：草稿恢复提案体现了对异常退出后继续工作的需求，但目前仅有单条相关提案。代表：[草稿持久化 #30508](https://github.com/google-gemini/gemini-cli/issues/30508)。

## 5. 开发者关注点

1. **机器可读输出必须反映真实执行结果。**  
   自动化消费者不能依赖自然语言猜测失败原因，应重点跟踪错误状态与退出码修复：[PR #30521](https://github.com/google-gemini/gemini-cli/pull/30521)。

2. **“调用中止”不等于“外部操作回滚”。**  
   涉及写入、提交或其他副作用的 MCP 工具，恢复会话前应核实实际执行状态，避免盲目重试：[PR #30507](https://github.com/google-gemini/gemini-cli/pull/30507)。

3. **策略配置不能未经验证就视为强隔离边界。**  
   建议针对配置错误、Hook 失败和间接命令执行进行测试；相关报告仍待分诊：[Issue #30511](https://github.com/google-gemini/gemini-cli/issues/30511)、[Issue #30510](https://github.com/google-gemini/gemini-cli/issues/30510)。

4. **迁移后要验证行为，而不只是检查配置文件。**  
   使用 Claude Hooks 迁移的开发者，应实际测试各触发场景是否运行：[Issue #30514](https://github.com/google-gemini/gemini-cli/issues/30514)。

5. **升级与修复状态需要分清。**  
   今日没有新 Release，所有列出的修复 PR 尚未合并；nightly 用户应关注失败工作流的后续处理，而非将提案视为已交付：[Issue #30520](https://github.com/google-gemini/gemini-cli/issues/30520)。

**今日判断：** 本批动态更偏向“可靠性补强”而非新增能力扩张。对生产级使用者而言，最值得跟进的是安全边界报告、无头执行状态修复，以及 MCP 的指令传递和认证异常处理。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-11-29** · [项目仓库](https://github.com/github/copilot-cli)

## 1. 今日速览

过去 24 小时提供的数据中，共有 **6 条更新的 Issue，无新版本发布或 PR 更新**。关注点集中在原生 Headless 模式的插件可用性、中断后的 Agent 会话恢复，以及 Windows/macOS 平台交互问题。当前所有 Issue 均处于 **OPEN / triage** 状态，讨论量较低，尚不能视为已确认缺陷或已承诺的开发计划。

## 2. 社区热点 Issues

本期仅有 6 条 Issue，以下按潜在影响排序全部列出，不补足至 10 条。

### ① Headless 会话未加载内置工具插件
**[#5613](https://github.com/github/copilot-cli/issues/5613)** · 作者：dengliu

- **问题**：通过 `copilot --headless --no-auto-update --stdio` 启动会话时，`computer-use`、`browser-use` 虽显示已启用，却未加载到会话中；报告涉及 OpenIDEA 等 IDE 集成场景。
- **为什么重要**：可能造成插件“配置可见”与“实际可用”不一致，影响 IDE 集成对浏览器及计算机操作能力的调用。
- **社区反应**：0 评论、0 👍，处于待分诊阶段，尚无维护者确认信息。

### ② 请求允许显式恢复被中断的 Agent 会话
**[#5612](https://github.com/github/copilot-cli/issues/5612)** · 作者：marksmeltzer

- **需求**：当 Agent 宿主重启、编辑器崩溃、模型端点中断或发生误操作后，希望能基于磁盘上的会话记录，显式选择恢复已进入 `failed` / `cancelled` 状态的会话。
- **为什么重要**：长时间后台任务需要更可靠的故障恢复机制；保留记录却无法继续执行，会增加上下文重建和重复工作的成本。
- **社区反应**：0 评论、0 👍，尚无实施方案或排期信息。

### ③ macOS 上 Microsoft Entra 登录窗口无法输入
**[#5611](https://github.com/github/copilot-cli/issues/5611)** · 作者：rmarable-inventivapharma

- **问题**：用户报告在 **v1.0.117** 中选择组织账号登录后，Microsoft 登录窗口无法接收键盘输入或粘贴。
- **为什么重要**：如果可复现，将直接阻断受影响用户的组织账号认证，企业使用场景应重点关注。
- **社区反应**：0 评论、0 👍，当前数据未提供修复或绕过方案。

### ④ Windows 通知无法聚焦已有 Copilot 会话
**[#5609](https://github.com/github/copilot-cli/issues/5609)** · 作者：umeshm-infomagnus

- **问题**：用户报告在 **v1.0.117** 中点击通知的 “Open”，会打开一个随后自动关闭的空白 Windows Terminal 窗口，而非聚焦原有 Copilot CLI / PowerShell 会话。
- **为什么重要**：影响通知到工作会话的跳转，削弱后台任务完成后快速返回现场的体验。
- **社区反应**：1 评论、0 👍，是本期唯一已有评论的条目；提供的数据未包含评论内容，无法判断是否已有有效建议。

### ⑤ 希望禁用双击 Esc 清空提示词
**[#5610](https://github.com/github/copilot-cli/issues/5610)** · 作者：krauro

- **需求**：增加配置，允许关闭连续按两次 `Esc` 清空输入的行为。
- **为什么重要**：该快捷键与 Vim 用户反复按 `Esc` 确认普通模式的习惯冲突；报告者表示因此丢失输入并耗时重写。
- **社区反应**：0 评论、0 👍，目前仅有单个用户反馈。

### ⑥ 为辅助审批配置轻量决策模型
**[#5608](https://github.com/github/copilot-cli/issues/5608)** · 作者：bc3tech

- **需求**：允许为 assisted approval 安全审查单独配置轻量模型，而非由 Copilot 固定选择。
- **为什么重要**：用户认为简单权限判断也会触发完整模型调用，希望降低审批开销。报告提到单次约消耗 **0.1 AI credits 或更多**，该数字属于用户陈述，未经独立验证。
- **社区反应**：0 评论、0 👍，尚无维护者回应或支持计划。

## 3. 重要 PR 进展

**本期无过去 24 小时内更新的 PR**，因此没有可列出的功能实现或修复进展。可继续关注[仓库 PR 列表](https://github.com/github/copilot-cli/pulls)。

## 4. 功能需求趋势

受限于仅 6 条样本，以下是本期呈现的方向，而非已经形成广泛共识的高频趋势：

| 方向 | 需求信号 | 关联 Issue |
|---|---|---|
| **IDE 与 Headless 能力一致性** | 集成环境需要实际加载并暴露已启用的内置插件 | [#5613](https://github.com/github/copilot-cli/issues/5613) |
| **Agent 会话韧性** | 中断后可利用持久化记录继续工作，并由用户显式授权恢复 | [#5612](https://github.com/github/copilot-cli/issues/5612) |
| **跨平台桌面交互可靠性** | 登录窗口输入、系统通知跳转等基础链路仍有障碍反馈 | [#5611](https://github.com/github/copilot-cli/issues/5611)、[#5609](https://github.com/github/copilot-cli/issues/5609) |
| **可配置的交互与成本控制** | 用户希望控制破坏性快捷键，以及辅助审批所用模型 | [#5610](https://github.com/github/copilot-cli/issues/5610)、[#5608](https://github.com/github/copilot-cli/issues/5608) |

## 5. 开发者关注点

- **先保证能力可用，再扩展集成范围**：Headless 插件缺失可能使 IDE 内的能力与启用状态不一致，集成开发者应关注实际工具加载情况。[#5613](https://github.com/github/copilot-cli/issues/5613)
- **减少中断与误操作带来的工作损失**：会话无法恢复、双 `Esc` 清空输入虽处于不同层面，但都指向已有工作难以保留的问题。[#5612](https://github.com/github/copilot-cli/issues/5612)、[#5610](https://github.com/github/copilot-cli/issues/5610)
- **企业认证与平台交互是基础可用性门槛**：组织账号无法输入比一般体验问题更具阻断性；Windows 通知跳转异常则影响工作流连续性。[#5611](https://github.com/github/copilot-cli/issues/5611)、[#5609](https://github.com/github/copilot-cli/issues/5609)
- **希望细粒度控制模型开销**：辅助审批模型可配置需求表明，用户开始关注主任务之外的模型调用成本。[#5608](https://github.com/github/copilot-cli/issues/5608)

> **观察结论**：本期信号更偏向可靠性、可恢复性与可控性，而非新增模型或功能扩张。由于讨论量有限，仍需后续复现反馈和维护者分诊来判断实际影响范围。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-11-29

## 1. 今日速览

今天的重点是 **v2 的权限边界与跨平台稳定性**：社区报告了 Markdown 配置解析、文件访问策略及 Plan 模式限制在部分执行路径下可能失效的问题，同时 Windows 桌面输入体验仍有多项反馈。开发侧则集中推进远程机器、Cloudflare `workerd` 运行环境和性能优化，其中请求体 gzip 压缩 PR 宣称可降低每轮上传延迟，但仍依赖服务端支持，尚未落地。

> **统计口径**：过去 24 小时无新 Release；数据各包含 50 条更新的 Issues 和 PR，本报基于展示的 30 条 Issues、20 条 PR 分析。`CLOSED` 不等于已修复或已合并；PR 评论数缺失，不据此判断讨论热度。

## 2. 社区热点 Issues

### 1. Windows 桌面端被报告影响全系统鼠标点击
[**#66965**](https://github.com/anomalyco/opencode/issues/66965) · **已关闭｜10 条评论**

用户报告运行 OpenCode Desktop 2.4.2 后，系统范围内的鼠标点击可能停止响应。它直接影响整机可用性，是展示样本中评论最多的 Issue；目前已关闭，但提供的数据未说明关闭原因或修复情况。

### 2. Markdown 配置解析存在潜在代码执行风险
[**#66958**](https://github.com/anomalyco/opencode/issues/66958) · **开放｜3 条评论**

报告指出，`ConfigMarkdown.parse()` 使用 `gray-matter` 默认配置，而其 JavaScript frontmatter 引擎可将特定内容交给 `eval()`。这涉及配置文件的信任边界，值得优先审查；目前仅有报告信息，不能据此认定漏洞影响范围已获确认。

### 3. 文件访问策略未覆盖 Shell、MCP 等路径
[**#67050**](https://github.com/anomalyco/opencode/issues/67050) · **开放｜1 条评论｜功能请求**

提交者称，`read`/`edit`、外部目录及受管文件策略在内置文件工具中生效，但 Shell、MCP、插件工具和 `--file` 等路径未执行相同检查。虽然被标记为功能请求，其核心是**权限策略能否跨工具一致执行**，对处理敏感文件的团队尤其重要。

### 4. Plan / Explore 模式限制可能在替代路径下失效
[**#67049**](https://github.com/anomalyco/opencode/issues/67049) · **开放｜1 条评论｜`repro-simulated`**

报告涉及通过 MCP、插件工具及 Code Mode 修改文件，以及配置、插件异常、会话移动等情况下限制丢失。它关系到“只规划、不修改”的行为承诺；当前为模拟复现标签，仍需进一步核实具体适用条件。

### 5. 新问答 UI 的自定义回答框无法输入
[**#67030**](https://github.com/anomalyco/opencode/issues/67030) · **开放｜4 条评论**

用户反馈，多选问题中的自定义答案字段无法键入，并反映弹出问题时会遮挡正在编写的提示内容。提交者已因此禁用该功能，说明问题不仅是视觉瑕疵，也会中断人机协作流程。

### 6. Windows 中文输入法组合文本丢失
[**#66985**](https://github.com/anomalyco/opencode/issues/66985) · **开放｜2 条评论**

使用讯飞输入法时，桌面提示框可能丢失尚处于 IME 组合状态的尾部字符。该问题直接影响中文提示词的完整性，是中文用户值得跟踪的输入兼容性问题；是否影响其他输入法尚不明确。

### 7. MCP OAuth 失效后反复刷新，且隐藏诊断信息
[**#67044**](https://github.com/anomalyco/opencode/issues/67044) · **开放｜3 条评论｜`repro-simulated`**

报告称，客户端丢弃 401 响应正文及 `WWW-Authenticate` 信息，并在刷新令牌仍被拒绝时持续循环。它同时影响认证恢复和排障效率，尤其不利于远程 MCP 服务集成。

### 8. SKILL.md 解析失败时被静默忽略
[**#66970**](https://github.com/anomalyco/opencode/issues/66970) · **开放｜4 条评论｜`reproduced`**

Claude 兼容技能加载器在解析结果为 `Skipped` 时，未加载文件，也未记录日志。已有复现标签；其重要性在于，开发者难以区分“技能未发现”和“技能格式不兼容”，迁移与调试成本较高。

### 9. 文本生成 API 冷启动时误报模型不存在
[**#67008**](https://github.com/anomalyco/opencode/issues/67008) · **开放｜2 条评论｜`repro-simulated`**

实验性 `generate/text` 接口在新服务器或配置缓存被清除后，可能于插件加载前返回 `404 Model not found`，即使模型和认证有效。该问题会干扰自动化调用，也容易让集成方错误排查模型配置。

### 10. 无控制终端时 TUI 不响应尺寸变化
[**#67031**](https://github.com/anomalyco/opencode/issues/67031) · **开放｜2 条评论｜`reproduced`**

通过 `setsid` 等方式启动后，TUI 可能无法重新布局，Android/Termux 软键盘场景尤为明显。已有对应修复 [PR #67033](https://github.com/anomalyco/opencode/pull/67033)，但仍处于开放状态，是本期较明确的“问题—修复提案”闭环。

## 3. 重要 PR 进展

以下 10 项目前均为 **OPEN**，不代表已合并或已发布。

| PR | 功能或修复内容 | 关注价值与当前限制 |
|---|---|---|
| [**#67053**](https://github.com/anomalyco/opencode/pull/67053) | 对发往 OpenCode 端点的 JSON 请求体进行 gzip 压缩 | 作者称亚洲、欧洲每轮上传延迟可减少 **90–630 ms**；描述明确为草案，须等待开发及生产网关支持后再合并。 |
| [**#67039**](https://github.com/anomalyco/opencode/pull/67039) | 统一 Shell 执行生命周期，将远程输出流式写入目标 Environment | 旨在解决跨机器输出路径错误及 `workerd` 内存溢出，降低大输出命令的资源风险。 |
| [**#67038**](https://github.com/anomalyco/opencode/pull/67038) | 通过 Environment 文件接口发现 `AGENTS.md` | 改善工作区及配对机器上的指令发现，同时避免不必要地唤醒已休眠沙箱。 |
| [**#67037**](https://github.com/anomalyco/opencode/pull/67037) | 将常驻后台定时器改为按需调度 | 空闲时不保留待执行定时器，支持 Durable Objects 休眠，并减少空闲 CPU 唤醒。 |
| [**#67035**](https://github.com/anomalyco/opencode/pull/67035) | 支持配对机器上的 ripgrep `grep`/`glob` | 使用远端机器自身的 `rg`，并修正 Windows 盘符、UNC 等跨系统路径格式。 |
| [**#67034**](https://github.com/anomalyco/opencode/pull/67034) | 将 `todowrite` 结果发送为 ACP plan 更新 | 补回 V2 ACP 适配器缺失的任务计划同步行为，改善外部 ACP 客户端的进度展示。 |
| [**#67033**](https://github.com/anomalyco/opencode/pull/67033) | 无控制终端时重新应用终端尺寸 | 对应 #67031，覆盖 Termux、容器及启动器等场景；当前带有 `needs:compliance` 标签。 |
| [**#67047**](https://github.com/anomalyco/opencode/pull/67047) | `run` 和 `mini` 使用实际工作目录，而不是 `PWD` | 避免环境变量与真实目录不一致时，在错误项目上下文中执行。 |
| [**#67042**](https://github.com/anomalyco/opencode/pull/67042) | 提示超长 grep 行中存在预览未显示的额外匹配 | 降低模型将“预览不可见”误判为“没有匹配”的概率，改善搜索结果的可解释性。 |
| [**#67041**](https://github.com/anomalyco/opencode/pull/67041) | 添加 iOS App Store 入口和二维码弹窗 | 在桌面端提供三个移动应用入口，简化桌面到手机的发现与安装流程。 |

## 4. 功能需求趋势

### 权限治理：从单工具规则走向跨执行路径一致性
文件策略和 Plan 模式报告共同表明，社区开始关注 Shell、MCP、插件及 Code Mode 是否遵守同一套限制，而不只是内置读写工具是否受控。  
相关：[权限覆盖 #67050](https://github.com/anomalyco/opencode/issues/67050)、[模式限制 #67049](https://github.com/anomalyco/opencode/issues/67049)。

### 交互稳定性：输入完整性与界面状态保持
自定义回答无法输入、中文 IME 丢字之外，还有侧栏宽度变化、访问子代理后 BTW 标签消失等反馈。需求方向是减少界面切换造成的上下文丢失。  
相关：[侧栏宽度 #66972](https://github.com/anomalyco/opencode/issues/66972)、[BTW 标签 #66967](https://github.com/anomalyco/opencode/issues/66967)。

### 可诊断性：错误应说明真实原因
技能静默跳过、MCP 认证诊断被隐藏、Windows 保留端口误报“被占用”，都指向更明确的日志与错误分类需求。  
相关：[技能日志 #66970](https://github.com/anomalyco/opencode/issues/66970)、[端口诊断 #66963](https://github.com/anomalyco/opencode/issues/66963)。

### 移动端与跨设备体验：不仅能连接，还要保持语义一致
iOS `/goal` 的粘贴文本被转换成附件后引发错误，以及移动页面内容裁切，说明桌面与移动端的输入语义、错误提示和布局仍需对齐。  
相关：[/goal 错误 #66993](https://github.com/anomalyco/opencode/issues/66993)、[iOS 布局 #67054](https://github.com/anomalyco/opencode/issues/67054)。

### 可控、可持久化的界面偏好
用户希望浏览器控制提示可永久关闭，会话移动也不应改变历史分组。这类需求强调减少重复操作，并保持状态符合用户预期。  
相关：[关闭重复弹窗 #67001](https://github.com/anomalyco/opencode/issues/67001)、[会话时间语义 #66984](https://github.com/anomalyco/opencode/issues/66984)。

## 5. 开发者关注点

- **先明确安全边界，再依赖模式名称。** 对敏感仓库，应验证不同工具路径是否受同样策略约束，不宜仅凭 Plan/Explore 名称推断其不会写文件。参考 [#67049](https://github.com/anomalyco/opencode/issues/67049)。
- **Windows 兼容性需覆盖真实开发环境组合。** 当前反馈横跨桌面输入、WSL 剪贴板、保留端口和 MSYS2 Shell，不能仅靠单一终端场景验证。参考 [WSL 窗口消失 #66978](https://github.com/anomalyco/opencode/issues/66978)、[MSYS2 PATH #66973](https://github.com/anomalyco/opencode/issues/66973)。
- **失败路径也需要完整可观测性。** 除错误原因外，ACP 回合失败时遗漏 `usage_update`，会影响调用方的用量统计与成本追踪。参考 [#67009](https://github.com/anomalyco/opencode/issues/67009)。
- **关注修复是否真正进入可用版本。** 本期无新 Release；开放 PR 仍是待评审方案，已关闭 Issue 也需结合关闭说明确认结果。对 Termux 用户，可优先跟踪 [#67033](https://github.com/anomalyco/opencode/pull/67033) 的后续状态。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-11-29

## 今日速览

过去 24 小时内未见新版本发布，社区讨论集中在 **MCP 兼容性与权限边界、上下文压缩成本，以及长会话资源管理**。16 条更新 Issue 中，15 条已关闭，仅压缩缓存优化议题仍开放；2 条更新 PR 均已关闭，但现有数据不足以确认是否合并。

> **数据说明**：输入标注来源为 `badlogic/pi-mono`，但条目指向 `earendil-works/pi`，下文按条目提供的仓库生成链接。Issue 关闭不等于问题已修复；PR 关闭也不等于已合并。

## 社区热点 Issues

以下精选 10 项。所有 Issue 的 👍 均为 0，评论数仅 1–2 条，因此这里的“热点”按技术影响与开发者相关性筛选，不代表已有广泛社区共识。

### 1. MCP 隐藏工具与扩展防护的边界受到质疑
**[#12655](https://github.com/earendil-works/pi/issues/12655)｜已关闭｜1 条评论**

报告称，Agent 可通过内置 `write` 修改 `~/.pi/agent/mcp.json`，将隐藏工具改为 `direct`，使其在下一次运行重新暴露；标题还涉及禁用服务器与防护扩展在其他路径下失效。

- **为何重要**：涉及配置层工具可见性与真正权限隔离之间的区别，影响受限运行环境设计。
- **社区反应**：已关闭，但摘要未提供关闭理由，不能据此认定安全边界问题已解决。

### 2. 自动压缩示例可能中断正在执行的任务
**[#12656](https://github.com/earendil-works/pi/issues/12656)｜已关闭｜1 条评论**

`trigger-compact.ts` 在 `turn_end` 中调用 `ctx.compact()`；报告指出，底层 `AgentSession.compact()` 先执行 `abort()`，可能终止仍在进行的 Agent 运行。

- **为何重要**：扩展作者需要明确压缩 API 的副作用，避免后台维护操作打断任务。
- **社区反应**：反馈同时指向示例代码和文档说明不足，暂无可确认的修复信息。

### 3. 压缩请求未利用提示词缓存
**[#12644](https://github.com/earendil-works/pi/issues/12644)｜开放 · `durable`｜1 条评论**

提案指出，压缩使用不同系统提示词、移除工具、将历史展平，并设置 `cacheRetention: "none"`，难以复用原对话缓存。

- **为何重要**：长会话压缩可能带来额外输入成本和延迟，是持久化 Agent 的直接成本问题。
- **社区反应**：这是本批数据中唯一仍开放的 Issue，后续值得跟踪实现方案。

### 4. Groq 严格模式拒绝内置工具 Schema
**[#12653](https://github.com/earendil-works/pi/issues/12653)｜已关闭｜1 条评论**

用户在 Groq 的 `openai/gpt-oss-120b` 上报告，携带内置 `bash`、`read` 工具的请求因 `timeout`、`offset` 等字段相关的严格 Schema 校验失败。

- **为何重要**：OpenAI 兼容端点并不意味着工具调用规则完全一致，影响模型供应商切换体验。
- **社区反应**：提供了具体版本、平台与模型信息，但关闭状态不能证明兼容性已修复。

### 5. `pi-env` 启动与静默超时窗口不一致
**[#12648](https://github.com/earendil-works/pi/issues/12648)｜已关闭｜2 条评论**

报告称，连接创建后即启动 30 秒静默检测，而守护进程启动及 `hello` 的允许时间为 60 秒，导致启动超过 30 秒时提前失败。

- **为何重要**：慢启动环境可能被误判为连接失效，影响冷启动可靠性。
- **社区反应**：为本批评论数最多的议题之一；摘要未说明最终处理方式。

### 6. Skills 元数据可能保留整份文件内存
**[#12649](https://github.com/earendil-works/pi/issues/12649)｜已关闭｜1 条评论**

报告指出，`loadSkillFromFile` 提取的名称和描述可能是 V8 切片字符串，从而让完整 `SKILL.md` 内容持续驻留内存。

- **为何重要**：在单进程、多会话、重复加载资源的 SDK 应用中，可能放大内存占用。
- **社区反应**：反馈给出了具体内存保留机制，尚无可确认的修复结果。

### 7. 历史 reasoning 数据逐轮重放，缺少保留上限
**[#12642](https://github.com/earendil-works/pi/issues/12642)｜已关闭 · `no-action`｜1 条评论**

用户报告 `openai-codex` 路径每轮重放所有历史 reasoning item，某会话中的 `encrypted_content` 累计达到 5.46 MB。

- **为何重要**：提示请求体膨胀、序列化和网络传输开销风险，需要关注长期会话的数据保留策略。
- **社区反应**：标记为 `no-action`，现有数据未说明原因，不能理解为已安排修复。

### 8. 希望直接加载 MCP 服务器提供的 Skills
**[#12651](https://github.com/earendil-works/pi/issues/12651)｜已关闭｜1 条评论**

提议支持 MCP Skills 扩展，让服务器技能与文件技能一起出现在系统提示词中，并通过 `/skill:<server>:<name>` 使用。

- **为何重要**：有助于统一远程能力发现与本地技能调用，减少自定义集成工作。
- **社区反应**：目前仅有少量讨论，未见实现承诺。

### 9. 扩展产生的模型用量希望计入统一账单
**[#12654](https://github.com/earendil-works/pi/issues/12654)｜已关闭｜1 条评论**

提议新增 `pi.appendUsage(kind, provider, model, usage, note?)`，允许扩展写入现有会话用量记录，使页脚费用统计覆盖扩展调用。

- **为何重要**：扩展内额外模型调用若不进入统一统计，会削弱成本可观测性。
- **社区反应**：需求明确复用现有 `SessionManager.appendUsage`，但摘要未显示采纳结果。

### 10. 共享 SQLite 存储需要安全删除单个会话
**[#12641](https://github.com/earendil-works/pi/issues/12641)｜已关闭｜1 条评论**

提议为 `pi-durable` 提供受支持的维护操作，删除非活动会话及其拥有的历史数据，可在存储关闭时执行。

- **为何重要**：多会话应用需要可控的数据清理能力，避免直接操作数据库破坏共享数据关系。
- **社区反应**：需求来自实际集成场景，现有数据未显示对应实现。

## 重要 PR 进展

过去 24 小时仅提供 **2 条 PR**，以下全部列出，不补足至 10 条。两者均为已关闭，**合并状态未知**。

| PR | 功能或维护内容 | 技术关注点 |
|---|---|---|
| [#12652：Mcp 2026 07 28](https://github.com/earendil-works/pi/pull/12652) | 为 `pi-mcp` 和 Pi MCP 扩展增加 MCP `2026-07-28` 无状态协议修订支持，基于 #12479 重做。 | 摘要指出，对所有服务器在 `initialize` 前发送 `server/discover` 会破坏部分现有服务器；协议演进需要兼顾存量服务兼容性。 |
| [#12647：更新 Nix model catalog pin](https://github.com/earendil-works/pi/pull/12647) | 更新 Nix 使用的模型目录固定引用。 | 属于模型目录依赖维护；未提供 diff，无法确认新增或调整了哪些模型。 |

## 功能需求趋势

### 1. 长会话优化从“能运行”转向“成本与资源可控”
压缩缓存、reasoning 历史保留、Skills 内存占用和 SQLite 清理共同反映：持久化 Agent 需要完整的数据生命周期管理，而不只是更大的上下文窗口。  
关联：[压缩缓存 #12644](https://github.com/earendil-works/pi/issues/12644)、[reasoning 重放 #12642](https://github.com/earendil-works/pi/issues/12642)、[Skills 内存 #12649](https://github.com/earendil-works/pi/issues/12649)、[历史清理 #12641](https://github.com/earendil-works/pi/issues/12641)。

### 2. MCP 集成同时面临能力扩展与权限边界问题
社区既希望接入服务器 Skills，也质疑隐藏工具、禁用配置和防护扩展的约束能力。功能发现与安全控制需要分开设计、明确说明。  
关联：[MCP Skills #12651](https://github.com/earendil-works/pi/issues/12651)、[工具与防护边界 #12655](https://github.com/earendil-works/pi/issues/12655)。

### 3. SDK 与扩展 API 需要更完整的宿主控制能力
需求包括扩展用量记账、低于用户设置优先级的宿主默认值，以及登录凭证归属控制，显示嵌入式集成对配置层级和可观测性的关注。  
关联：[用量记录 #12654](https://github.com/earendil-works/pi/issues/12654)、[宿主默认设置 #12650](https://github.com/earendil-works/pi/issues/12650)、[登录存储钩子 #12639](https://github.com/earendil-works/pi/issues/12639)。

### 4. 生命周期行为与文档契约需要更一致
从压缩中断任务、会话释放后的回调，到守护进程启动超时，问题集中在异步生命周期边界，而非单纯功能缺失。  
关联：[压缩副作用 #12656](https://github.com/earendil-works/pi/issues/12656)、[过期回调 #12640](https://github.com/earendil-works/pi/issues/12640)、[启动超时 #12648](https://github.com/earendil-works/pi/issues/12648)。

## 开发者关注点

- **不要把配置限制当作强隔离**：对不可信任务，应单独核查配置文件写权限与工具执行权限，避免仅依赖工具隐藏状态。[#12655](https://github.com/earendil-works/pi/issues/12655)
- **自动维护操作应有明确副作用说明**：特别是压缩是否中断运行、会话释放后回调是否仍可能触发。[#12656](https://github.com/earendil-works/pi/issues/12656)、[#12640](https://github.com/earendil-works/pi/issues/12640)
- **模型兼容性需要覆盖真实工具调用**：不能仅以首轮文本请求成功判断供应商接入正常。[#12653](https://github.com/earendil-works/pi/issues/12653)
- **技能发现应可预测、可诊断**：用户反映 `.agents/skills` 中的技能会受 `.gitignore`、`.ignore`、`.fdignore` 影响而被静默跳过。[#12646](https://github.com/earendil-works/pi/issues/12646)
- **策略来源与成本来源都需要可见**：开发者既希望知道防护策略从哪里生效，也希望扩展调用进入统一费用统计。[#12645](https://github.com/earendil-works/pi/issues/12645)、[#12654](https://github.com/earendil-works/pi/issues/12654)

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**2026-11-29｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 统计范围：所提供的过去 24 小时数据。部分发布说明被截断；PR 的 `CLOSED` 状态不等同于已合并，以下不将其直接视为已上线。

## 1. 今日速览

Qwen Code 发布 **v0.29.0**，已披露的核心更新是 Hosted Harness 在 Broker 故障切换后恢复中断 Turn；Desktop 与 TypeScript SDK 也有同步发布。[查看版本](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0)

社区讨论集中于 **Managed Agent 生命周期与工作区隔离、权限策略一致性，以及模型输出上限识别错误**。开发侧则持续推进 Harness 拉取式调度和真实运行环境验证，显示当前重点正从扩展能力转向可靠性与交付质量。[相关 Issues](https://github.com/QwenLM/qwen-code/issues/18631) · [相关 PR](https://github.com/QwenLM/qwen-code/pull/18609)

## 2. 版本发布

| 版本 | 已知更新与注意事项 |
|---|---|
| [v0.29.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0) | Hosted Harness 支持在 Broker 故障切换后恢复中断 Turn：校验结果与 checkpoint 后继续原 Turn，而非简单重开任务。其余发布说明未完整提供。 |
| [v0.29.0-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0-preview.0) | 可见修复包括：Harness 被替换后恢复 Action parking 状态。Kubernetes 相关条目被截断，暂不判断具体能力。 |
| [v0.29.0-nightly.20261128.c66e3b5a](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0-nightly.20261128.c66e3b5a) | 可见内容与 preview 重叠，包括 Action parking 恢复修复；不能据此认定两者完整变更一致。 |
| [sdk-typescript-v0.1.40](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.40) | 发布说明首段标注捆绑 CLI 0.29.0，但后续重复段落又出现 0.28.7。依赖特定 CLI 行为的集成方应核验安装产物版本。 |
| [desktop-v0.29.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.0) | Desktop 同步更新至 0.29.0。可见条目涉及钉钉测试描述修正等，摘要不足以确认完整桌面功能变化。 |

## 3. 社区热点 Issues

以下 10 项均为 **OPEN**。评论量以当前快照为准；所列 Issue 的 👍 均为 0，暂不宜将讨论热度等同于广泛影响。

| Issue | 为什么值得关注 | 社区反应 |
|---|---|---|
| **[安全策略存在多路径绕过报告 #18621](https://github.com/QwenLM/qwen-code/issues/18621)** | **P1**。报告称路径、主机、工具 deny 规则、审批及阻断型 PreToolUse hooks 存在九类绕过路径，涉及执行边界。当前属于待核验报告，不能视为全部已确认。 | 3 条评论；安全类重点跟踪项。 |
| **[多字节身份导致调度列表返回其他 Workspace 数据 #18625](https://github.com/QwenLM/qwen-code/issues/18625)** | **P1**。摘要指出字符串字符数与字节数混用，可能破坏 Workspace 查询隔离；使用中文等多字节标识的部署尤其需要关注。 | 3 条评论；已给出具体查询逻辑线索。 |
| **[外部 Workspace 首次文件 Turn 卡住 #18631](https://github.com/QwenLM/qwen-code/issues/18631)** | **P1**。两次首轮文件写入未完成，恢复过程中还出现原 Harness attachment 丢失的观察结果，影响嵌入式文件工作区的基本可用性。 | 2 条评论；11 月 29 日新建，尚待进一步定位。 |
| **[首次 provisioning 未完成时删除 Workspace 无法收尾 #18606](https://github.com/QwenLM/qwen-code/issues/18606)** | **P1**。涉及资源创建与删除并发时的生命周期一致性，可能影响外部资源回收和状态收敛。 | 4 条评论，为本批 Issue 中评论最多的一项。 |
| **[部分 ECS runner 缺少容器清理服务 #18603](https://github.com/QwenLM/qwen-code/issues/18603)** | **P1**。失败任务遗留容器导致磁盘耗尽风险，报告包含真实磁盘告警与人工清理经历，直接影响 CI 稳定性。 | 3 条评论；已有运维事故背景。 |
| **[Gemini 2.5 输出被限制为 8K #18629](https://github.com/QwenLM/qwen-code/issues/18629)** | **P2**。报告称 Pro、Flash、Flash-Lite 本应支持 65,536 输出 tokens，却落入 8K 回退规则，限制长代码和长文输出。 | 3 条评论；已有对应修复 PR #18630，尚未合并。 |
| **[Kimi K3 裸模型名输出上限识别错误 #18627](https://github.com/QwenLM/qwen-code/issues/18627)** | **P2**。无 `kimi-` 前缀的模型名可能落入默认输出上限，反映模型别名与能力表规则不一致。 | 3 条评论；已有对应修复 PR #18628，具体别名覆盖应以 PR 为准。 |
| **[`qwen serve` 与 ACP 未一致执行 MCP/skill 过滤 #18620](https://github.com/QwenLM/qwen-code/issues/18620)** | **P2**。报告称普通 CLI 中生效的 `mcp.allowed`、`excludeTools`、`skills.disabled` 在其他入口存在绕过路径，关系到跨运行模式的策略一致性。 | 2 条评论；与 #18621 共同构成权限治理焦点。 |
| **[Desktop 审批过严与通知需求 #18634](https://github.com/QwenLM/qwen-code/issues/18634)** | 用户反馈 `grep`、`npm lint` 等操作也会被审批机制阻挡，多项目并行时干扰明显，体现安全控制与开发效率之间的张力。 | 2 条评论；11 月 29 日新建的使用体验反馈。 |
| **[Vim 模式吞掉 Ctrl+X #18595](https://github.com/QwenLM/qwen-code/issues/18595)** | **P2**。启用 Vim 后无法调用外部编辑器，影响依赖 Neovim 等编辑器的终端工作流。 | 2 条评论；已有修复 PR #18605，尚待合并。 |

## 4. 重要 PR 进展

以下选取 10 项，重点覆盖模型兼容、托管调度、验证质量与交互体验。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| **[Gemini 2.5 输出上限修正 #18630](https://github.com/QwenLM/qwen-code/pull/18630)** | OPEN | 为 Gemini 2.5 Pro、Flash、Flash-Lite 设置 **65,536** 输出上限，同时保留 Gemini 1.5/2.0 的 8K 回退行为。 |
| **[Kimi K3 裸别名能力识别修正 #18628](https://github.com/QwenLM/qwen-code/pull/18628)** | OPEN | 为 `k3`、`k3.1-pro`、`k3.1-pro-highspeed`、`moonshot/k3.1-pro` 等名称应用 **131,072** 输出上限。摘要提及另有 256K 变体匹配边界，不应视为覆盖所有别名。 |
| **[Hosted Harness 通过工作轮询领取 Session #18626](https://github.com/QwenLM/qwen-code/pull/18626)** | OPEN | 推进 Harness 侧拉取式调度：池成员通过控制平面的 work poll 领取已释放 Session，补齐此前控制平面工作。 |
| **[加固 Harness work polling #18624](https://github.com/QwenLM/qwen-code/pull/18624)** | CLOSED，合并未确认 | 处理不可加载候选导致的队头阻塞、单个 claim 阻塞其他 poller，以及缺少 Harness pool 的非法配置。 |
| **[增加发布阻断型登录验证 #18610](https://github.com/QwenLM/qwen-code/pull/18610)** | OPEN | 提议针对各平台真实发布归档验证 Qwen 账号登录链路，补足“构建和测试通过，但用户无法登录”的发布盲区。 |
| **[强化验证保真度与审查门禁 #18609](https://github.com/QwenLM/qwen-code/pull/18609)** | OPEN | 引入 fidelity-transform 协议、容器 UID 检查及机械化阻断审查门禁，针对沙箱验证通过后仍暴露真实环境缺陷的问题。 |
| **[升级 `/autofix-pr` 自动修复流程 #18613](https://github.com/QwenLM/qwen-code/pull/18613)** | OPEN | 增加多轮审计、真实环境验证和 `--audit`，并强化审查线程解决条件及执行预算，提升长周期 PR 修复可靠性。 |
| **[Web Shell 移动端侧栏交互 #18617](https://github.com/QwenLM/qwen-code/pull/18617)** | OPEN，需补充信息 | 为 iPhone、iPad、Android 增加触屏友好的操作面板、长按和 Workspace/分组控制，同时保持桌面鼠标行为。 |
| **[恢复 Vim 模式下 Ctrl+X 外部编辑器入口 #18605](https://github.com/QwenLM/qwen-code/pull/18605)** | OPEN | 让 Ctrl+X 穿过 Vim 处理器传递给输入组件，在 INSERT 和 NORMAL 模式下均可调用外部编辑器。 |
| **[ACP 团队报告送达 leader #18604](https://github.com/QwenLM/qwen-code/pull/18604)** | OPEN | 本地 ACP 会话中，队友报告可作为后续 Turn 送达 leader；leader 停止或队列满时保留未读，改善多智能体协作交付。 |

## 5. 功能需求趋势

- **托管运行的完整生命周期与可恢复性。** 需求已不只是“启动 Session”，还包括预热、首次 provisioning、首轮文件写入、删除与故障恢复。外部 Workspace 正成为可靠性问题的集中区域。[#18600](https://github.com/QwenLM/qwen-code/issues/18600) · [#18606](https://github.com/QwenLM/qwen-code/issues/18606) · [#18631](https://github.com/QwenLM/qwen-code/issues/18631)
- **跨入口一致的权限与隔离。** CLI、serve、ACP、MCP 应执行同一套策略；Workspace 间的数据边界也需要在多字节身份等边界条件下保持正确。[#18620](https://github.com/QwenLM/qwen-code/issues/18620) · [#18621](https://github.com/QwenLM/qwen-code/issues/18621) · [#18625](https://github.com/QwenLM/qwen-code/issues/18625)
- **准确识别现有模型能力。** 本次模型诉求主要不是新增供应商，而是修正输出上限、别名匹配与能力表覆盖，避免客户端无意中削弱模型能力。[#18629](https://github.com/QwenLM/qwen-code/issues/18629) · [#18627](https://github.com/QwenLM/qwen-code/issues/18627)
- **降低交互摩擦、提高状态可读性。** 审批强度、外部编辑器快捷键和 MCP 进度显示，都直接影响高频开发操作的顺畅程度。[#18634](https://github.com/QwenLM/qwen-code/issues/18634) · [#18595](https://github.com/QwenLM/qwen-code/issues/18595) · [#18622](https://github.com/QwenLM/qwen-code/issues/18622)
- **安装、文档与测试环境更明确。** Node 版本支持、文档预览重新链接时机、E2E 触发条件与沙箱矩阵均出现疑问，说明贡献者需要更可复现的环境说明。[#18601](https://github.com/QwenLM/qwen-code/issues/18601) · [#18585](https://github.com/QwenLM/qwen-code/issues/18585) · [#18583](https://github.com/QwenLM/qwen-code/issues/18583)

## 6. 开发者关注点

1. **优先核验安全与隔离问题，而非仅调整审批体验。** 当前同时存在“审批过严”和“策略可绕过”的反馈，关键是让安全边界准确、一致、可解释，而不是简单放宽权限。[#18621](https://github.com/QwenLM/qwen-code/issues/18621) · [#18634](https://github.com/QwenLM/qwen-code/issues/18634)
2. **故障恢复能力仍需覆盖首次执行场景。** v0.29.0 的 Broker failover 恢复是一项进展，但不能据此认定外部 Workspace 首轮卡住、附件丢失等独立问题已解决。[发布说明](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0) · [#18631](https://github.com/QwenLM/qwen-code/issues/18631)
3. **模型能力配置要与实际供应端保持一致。** 使用 Gemini 2.5 或 Kimi K3 做长输出任务的开发者，应关注对应修复是否合并并进入所用版本。[#18630](https://github.com/QwenLM/qwen-code/pull/18630) · [#18628](https://github.com/QwenLM/qwen-code/pull/18628)
4. **“测试通过”需要真实产物和运行环境支撑。** 登录发布门禁、验证保真度、runner 清理问题共同表明，交付质量取决于测试环境与用户环境的一致性。[#18610](https://github.com/QwenLM/qwen-code/pull/18610) · [#18609](https://github.com/QwenLM/qwen-code/pull/18609) · [#18603](https://github.com/QwenLM/qwen-code/issues/18603)

**今日判断：** v0.29.0 的恢复能力值得关注，但托管部署与多入口集成方仍应优先跟踪权限、Workspace 隔离和首次执行生命周期问题；普通 CLI 用户则可重点关注模型输出上限与 Vim 快捷键修复的落地。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-11-29**  
**监测仓库：[Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)**

> **数据说明：**提供的数据中，唯一 PR 指向 `codewhale-hq/Codewhale`，与监测仓库不一致。以下将其作为待核实的关联动态单独说明，不视为 DeepSeek TUI 已确认的开发进展。

## 1. 今日速览

过去 24 小时，所提供的数据未记录到新版本发布或 Issue 更新，暂未观察到可确认的 DeepSeek TUI 社区热点。唯一收录的 PR 涉及 **GLM-5.4 模型接入及 Z.ai 中国区 Coding Plan 路由修复**，但来自另一仓库，归属仍需核实。[监测仓库](https://github.com/Hmbown/DeepSeek-TUI) · [关联 PR #7574](https://github.com/codewhale-hq/Codewhale/pull/7574)

## 2. 社区热点 Issues

**本期无可列出的热点 Issue。**提供的数据中，过去 24 小时内更新的 Issue 为 0 条，因此无法筛选 10 项，也无法判断讨论热度或社区反应；这不代表仓库没有存量 Issue。[查看 Issues](https://github.com/Hmbown/DeepSeek-TUI/issues)

## 3. 重要 PR 进展

本期仅提供 1 条 PR，且存在跨仓库归属问题，不补列其他条目。

### PR #7574：新增 GLM-5.4，并修复 Z.ai 中国区 Coding Plan 路由
[查看 PR](https://github.com/codewhale-hq/Codewhale/pull/7574)

- **状态：**Open，尚未合并。
- **作者：**gaord，外部贡献者。
- **标签：**`enhancement`、`area:core`、`contributor:external`。
- **主要内容：**据 PR 摘要，拟将 GLM-5.4 加入模型目录，并修复 BigModel 中国区 Coding Plan 端点无法访问 Z.ai 模型目录的相关路由问题。
- **技术意义：**同时涉及模型目录更新与区域端点适配，目标是避免新模型未展示、特定端点无法发现模型的问题。摘要提到 GLM-5.4 新增视觉输入，但不能据此确认客户端已完整支持该能力。
- **社区反馈：**已知点赞数为 0；评论字段缺失，无法判断讨论活跃度。
- **待核实：**该 PR 创建及更新时间均为 2026-11-28，数据未提供具体时刻与时区，无法独立核验是否属于本日报的过去 24 小时窗口。

## 4. 功能需求趋势

**本期没有 Issue 样本，无法提炼可靠的社区需求趋势。**仅从上述关联 PR 可观察到两个工程方向，但不能将其视为 DeepSeek TUI 社区共识：

- **新模型快速接入：**及时同步供应商模型目录，缩短模型发布到工具可用之间的间隔。[PR #7574](https://github.com/codewhale-hq/Codewhale/pull/7574)
- **区域端点兼容：**正确处理中国区与其他服务端点的目录访问和路由差异。[PR #7574](https://github.com/codewhale-hq/Codewhale/pull/7574)

## 5. 开发者关注点

本期缺少开发者反馈样本，无法识别高频需求。关联 PR 暴露的潜在痛点主要是：**供应商已上线的模型未进入工具目录，以及特定区域端点下模型不可发现**；后续应关注其路由修复、模型调用验证及合并结果。[PR #7574](https://github.com/codewhale-hq/Codewhale/pull/7574)

此外，建议先核对采集配置中的**仓库映射、时间窗口与评论字段**，避免跨仓库记录或缺失字段影响日报判断。[目标仓库](https://github.com/Hmbown/DeepSeek-TUI) · [当前收录 PR](https://github.com/codewhale-hq/Codewhale/pull/7574)

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*