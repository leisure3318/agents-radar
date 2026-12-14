# AI CLI 工具社区动态日报 2026-12-14

> 生成时间: 2026-12-14 10:58 UTC | 覆盖工具: 9 个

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
**日期：2026-12-14｜基于所提供的近 24 小时社区动态**

> **口径说明：**各仓库的采样范围不同，以下区分更新总数与展示样本；Issue 更新不等于新增问题，PR 关闭不等于合并，修复提案也不等于已发布。社区讨论普遍较少，不宜仅凭一天的数据判断市场份额或产品质量。

## 一、生态全景

AI CLI 的竞争重点正从“模型能否完成编码”，转向**多会话、多环境下能否稳定、可控、可审计地完成任务**。Desktop、Web、IDE、远程执行与 SDK 同时扩张，使会话恢复、权限继承、配置作用域和进程清理成为共同难点。MCP、ACP、Hooks 和插件扩大了工具生态，也增加了策略执行与跨端兼容的复杂度。与此同时，额度、缓存和固定 Token 开销受到更多关注，说明开发者开始从单次能力评估转向持续使用成本与有效产出评估。

## 二、各工具活跃度对比

| 工具 | Issue 更新数 | PR 更新数 | Release 情况 | 当日主要方向 |
|---|---:|---:|---|---|
| **Claude Code** | 50，分析样本 30 | 0 | 无新发布 | 用量、Desktop 多会话、MCP 兼容 |
| **OpenAI Codex** | 50，分析样本 30 | 18 | 无新发布 | 容量、安全拦截、Windows 与跨端一致性 |
| **Gemini CLI** | 6 | 11 | 1 个 Nightly：`v0.75.0-nightly.20261214.g1ae374fd5` | ACP 恢复、配置与权限、MCP 容错 |
| **GitHub Copilot CLI** | 5 | 0（提供数据中） | 1 个：`v1.0.126-4` | Browser Use、OAuth 复用、Windows 沙箱 |
| **Kimi Code CLI** | 0 | 0 | 无活动 | 本窗口无观察信号 |
| **OpenCode** | 展示 30，总数未提供 | 展示 20，总数未提供 | 无新发布 | Desktop 资源管理、原生插件、账户用量 |
| **Pi** | 40，分析样本 30 | 25，分析样本 20 | 无新发布 | 工具执行可靠性、SDK、Windows、恢复与密钥 |
| **Qwen Code** | 总数未提供，重点列出 10 | 总数未提供，重点列出 10 | 3 个：CLI、Desktop `v0.30.0`；TS SDK `v0.1.52` | Daemon 多会话性能、模型管理、扩展回滚 |
| **DeepSeek TUI／Codewhale*** | 3 | 6 | 未提供发布记录 | 权限继承、ACP Hook、中文文档 |

\* Pi 的条目链接指向 `earendil-works/pi`；DeepSeek TUI 的条目链接指向 `codewhale-hq/Codewhale`，仓库归属仍需核实。Qwen 部分发布说明被截断，SDK 捆绑版本说明也存在不一致。

**解读：**在明确提供更新总数的工具中，Claude Code、Codex 的 Issue 更新最多，Pi 的 PR 更新最多。但这分别代表反馈与代码活动，不能直接解释为用户规模、修复效率或质量排名。

## 三、共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **权限策略跨入口一致** | Gemini、Copilot、Qwen、DeepSeek TUI／Codewhale；Codex、OpenCode 也有相关反馈 | 工具禁用、审批模式、Hooks、沙箱和权限说明，应覆盖 ACP、子代理、恢复会话与非交互执行。核心是“配置了限制”必须等于“执行时受到限制”。 |
| **会话恢复与状态隔离** | Claude Code、Codex、Gemini、OpenCode、Pi、Qwen | 涉及消息回执、权限恢复、工作区设置、模型选择、停止后队列行为及全局配置污染。恢复会话不能只恢复聊天文本，还要恢复执行状态。 |
| **MCP 与插件接入完整性** | Claude Code、Gemini、OpenCode、Pi、Qwen、Copilot | 分别出现 Schema 联合类型解析、异常响应处理、路径关联、工具误路由、分页遗漏和 OAuth 复用问题。生态能力正从“能连接”走向“正确发现、调用与管理”。 |
| **成本、额度与运行状态透明** | Claude Code、Codex、OpenCode、Pi、Qwen | 关注消耗异常、订阅容量、固定输入成本、账户额度、缓存亲和性及消费倍率元数据。需求已不止于增加额度，而是解释成本如何产生。 |
| **Windows 与混合环境可靠性** | Codex、Copilot、Pi、Claude Code、OpenCode、DeepSeek TUI／Codewhale | 沙箱启动、子进程清理、剪贴板、插件交互、文件权限和原生构建均有反馈。平台支持需要覆盖完整工作流，而不仅是能够安装启动。 |
| **多会话性能与资源治理** | OpenCode、Qwen、Codex、Gemini、Pi | 连接池、缓存、空闲进程、扫描线程池、工作区路由及退出清理成为优化对象，反映长期运行和并行任务场景的重要性上升。 |

一个需要特别区分的方向是：**Codex 的部分用户要求减少正常开发中的安全误拦截，而 Gemini、Copilot、Qwen 等反馈更强调限制不能失效。**两者并不矛盾，目标都是让策略执行准确、可解释，而不是简单放宽或收紧。

## 四、差异化定位分析

以下是从本日动态呈现出的侧重，不代表产品全部能力或官方定位。

| 工具 | 功能与技术路线侧重 | 更相关的目标用户／场景 | 当前需验证的关键点 |
|---|---|---|---|
| **Claude Code** | Desktop、Projects、Remote Control 与多会话编排 | 多仓库开发、浏览器自动化、持续代理任务 | 跨环境工具是否齐全，消息回执和额度是否可信 |
| **Codex** | CLI、桌面、Cloud 协同，兼顾托管审查与组织治理 | 重度工程用户、企业代码审查与跨端任务 | 服务容量、安全策略准确性、权限与历史恢复 |
| **Gemini CLI** | 以 ACP、工作区配置和 MCP 支撑 IDE／适配器接入 | IDE 集成方、协议适配器与自动化开发者 | 重载会话后的审批模式、设置加载及进程清理 |
| **Copilot CLI** | Browser Use、Remote/AHP、企业身份与无头运行 | GitHub 企业用户、浏览器及远程自动化团队 | 企业认证透明度、Windows 沙箱、多进程共享状态 |
| **OpenCode** | 多 Provider、多宿主 GUI／TUI 与开放插件体系 | 多模型用户、插件作者、多服务器开发者 | 宿主间接口一致性、长期运行资源占用、项目身份 |
| **Pi** | 可嵌入 Agent SDK、模块化扩展、多 Provider 与本地实例管理 | Agent 宿主开发者、扩展作者、自定义工作流团队 | 工具路由与编辑正确性、停止语义、跨模型转换 |
| **Qwen Code** | CLI／Desktop／SDK 协同，Daemon／Web Shell 多会话架构 | 多工作区用户、需要常驻服务与定制集成的团队 | 模型与配置隔离、失败回滚、升级回归及连接降级 |
| **DeepSeek TUI／Codewhale** | 本日偏重执行策略补齐与文档维护 | 依赖工具限制、ACP 和中文文档的用户 | 权限是否覆盖全部入口；仓库归属需先确认 |
| **Kimi Code CLI** | 本窗口无活动 | 无法据此判断 | 需扩大观察周期 |

## 五、社区热度与成熟度

### 1. 活跃度：反馈活跃与工程活跃应分开看

- **反馈侧较活跃：Claude Code、Codex。**均有 50 条 Issue 更新，但展示样本最高评论数分别只有 1 和 3，说明更新量较高，讨论深度与共识仍有限。
- **代码侧较活跃：Pi、OpenCode、Codex。**Pi 有 25 条 PR 更新；OpenCode 展示 20 条；Codex 有 18 条。因样本完整性不同，不宜做严格总量排名。
- **发布侧较活跃：Qwen、Gemini、Copilot。**Qwen 同时发布 CLI、Desktop、SDK；Gemini 发布 Nightly；Copilot 发布浏览器与认证改进。发布数量不同，也不能直接比较交付价值。

### 2. 快速迭代的表现不同

- **Qwen、OpenCode：**侧重多端、多会话和常驻运行架构的扩展与优化；Qwen 新版已有非默认模型创建会话失败的反馈，升级回归值得关注。
- **Pi：**围绕 SDK、工具运行时和宿主接口密集调整，适合高度定制，但集成方需要关注行为契约变化。
- **Gemini：**6 条 Issue 中，3 项 ACP 问题及 1 项 SDK 恢复问题已有对应开放 PR，问题到修复提案的关联清晰；尚不能推断已解决。
- **Claude Code、Codex、Copilot：**本日更多呈现复杂使用场景中的稳定性、容量与企业治理压力。

### 3. 成熟度不能用 Issue 少或关闭多来判断

Pi 展示的 Issue 均关闭、Codex 所列 PR 均关闭，都不足以证明已修复或合并；Kimi 单日无活动也不足以说明项目停滞。更可靠的成熟度指标是：**维护者确认、复现覆盖、修复进入正式版的周期、升级回归率，以及文档与实际行为的一致性。**

## 六、值得关注的趋势信号

### 1. 会话正在变成“有状态的执行单元”
权限、模型、工作区、工具集、队列和认证状态共同决定任务能否继续。多个工具的问题集中在恢复、切换、委派和归档边界。

**开发者参考：**验收测试应覆盖 `new → 切换模式／模型 → reload → delegate → abort → resume`，不能只测试新建会话。

### 2. 安全边界必须覆盖完整调用链
主会话有限制，并不保证子代理、ACP、Shell、仓库配置或工具别名遵守同一策略。

**开发者参考：**将权限规则做成可重复执行的测试矩阵；对高风险任务保留外部沙箱、凭据隔离和写入范围控制，不只依赖应用内开关。

### 3. “静默错误”比显式报错更值得优先处理
Pi 的错误工具路由和编辑误插入、Qwen 的错误文件 diff、Gemini 的配置静默失效，都可能让流程继续运行，却产生错误结果。

**开发者参考：**高风险写入应校验目标身份与实际变更；任务完成应以退出码、文件差异或测试结果为依据，而非仅依赖代理文字汇报。

### 4. AI CLI 正演变为可常驻、可远程接入的开发运行时
Daemon、app-server、多服务器缓存、远程会话和资源回收，说明优化对象已超出一次终端命令。

**开发者参考：**选型时加入长时间运行、并发会话、异常断连、进程残留和内存占用测试，避免只比较首轮响应速度。

### 5. 成本评估将从订阅价格转向有效任务成本
Claude 的额度反馈、Codex 的固定 Token 开销、Pi 的缓存诉求和 OpenCode 的额度展示，共同指向成本可观测性。

**开发者参考：**比较同类任务的成功率、重试次数、输入开销和缓存利用情况；单一套餐价格不足以解释实际投入。

### 6. 协议支持会成为基础项，实现质量才是差异点
MCP、ACP 已广泛出现，但 Schema、分页、异常内容、权限说明和生命周期处理仍存在差异。

**开发者参考：**不要只检查“是否支持 MCP／ACP”，而应使用真实服务器与 IDE 验证协议边界、权限传递和失败恢复。

---

**综合结论：**当前选型的关键已不是谁拥有最多功能，而是**谁能在目标工作流中保持权限、状态、成本与执行结果的一致性**。建议采用“主力工具＋受控试点”的方式，按实际需求比较多会话、企业治理或 SDK 集成能力，并以已发布版本的回归测试结果作为最终依据。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-14｜基于所提供的 PR 与 Issue 样本**

> **数据说明：**PR 评论数均为 `undefined`，👍 均为 0，因此无法验证 PR 的实际热度排名或讨论活跃度。下文热门榜沿用输入榜单的前 8 项顺序，讨论重点根据提交摘要归纳；展示的 20 个 PR 全部为 **open**，不能据此判断即将合并。Issue 评论数可用于比较讨论热度，但不等同于需求支持人数。

## 1. 热门 Skills 排行

| 序位 | Skill / PR | 功能与关注重点 | 当前状态 |
|---|---|---|---|
| 1 | **mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742) | 用于构建 MCP 服务及连接工作流。本次修复适配 `mcp>=2` 的客户端导入名称与自定义 HTTP 请求头配置，重点是**依赖升级后的兼容性**。 | **Open**；最近更新 10-08 |
| 2 | **skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 用于创建、评估和优化 Skills。本次处理并行评估干扰、Windows 子进程管道及运行失败分类，重点是**触发率评估是否可信**。 | **Open**；最近更新 09-16 |
| 3 | **notion-spec-to-implementation / quantitative-resume-auditor** · [#1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆成实施任务、验收标准和进度跟踪。另含量化简历审计 Skill，但摘要未提供详细实现；主要看点是**规格到执行的工作流自动化**。 | **Open**；最近更新 10-15 |
| 4 | **pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 面向 Python 复古游戏的构建、调试与试玩，覆盖像素画、精灵、地图、声音及输入时序。看点是**领域开发与验证的一体化**。 | **Open**；最近更新 **12-13** |
| 5 | **webapp-testing** · [#1980](https://github.com/anthropics/skills/pull/1980) | 改进 Web 应用测试辅助脚本，避免通过 `shell=True` 执行未经净化的用户或 Agent 命令，重点是**命令注入风险与执行安全**。 | **Open**；最近更新 11-01 |
| 6 | **pptx** · [#1975](https://github.com/anthropics/skills/pull/1975) | 改进幻灯片缩略图脚本，在渲染前拒绝小于 1 的 `--cols` 参数，重点是**提前校验、减少无效渲染与误导性报错**。 | **Open**；最近更新 **12-12** |
| 7 | **docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 修复接受修订流程：LibreOffice 超时应报错，并检查输出是否仍含修订标记。重点是**避免“报告成功、实际未完成”**。 | **Open**；最近更新 11-01 |
| 8 | **proofcore-contract-auditor** · [#1771](https://github.com/anthropics/skills/pull/1771) | 提议对 Solidity、Rust 智能合约执行静态分析，并在 TON 上存证审计证明。看点是**垂直领域审计与可验证交付**，不应将存证等同于审计正确性。 | **Open**；最近更新 09-16 |

**总体观察：**前 8 项中有 **5 项属于既有 Skill 的修复**，说明这份榜单呈现的不只是新增能力，更是兼容性、安全性和结果可靠性的维护需求。

## 2. 社区需求趋势

### ① 安全治理与可信来源：讨论最集中的议题
社区 Skill 使用 `anthropic/` 命名空间而可能被误认成官方内容的问题，获得 **46 条评论、3 个赞**，为已展示 Issue 中评论最多的一项。另有 Agent 治理提案涉及策略执行、威胁检测、信任评分与审计轨迹。

**需求判断：**社区不仅需要“安全审查 Skill”，还需要分发层面的来源标识与权限边界；后者不能仅靠新增 Skill 解决。  
链接：[命名空间信任边界 #492](https://github.com/anthropics/skills/issues/492)｜[Agent 治理提案 #412，已关闭](https://github.com/anthropics/skills/issues/412)

### ② 企业共享与复用：从个人文件走向组织资产
组织内共享 Skill 的请求获得 **17 条评论、8 个赞**，希望替代下载文件、经 Slack/Teams 传递、再手动上传的流程。

**需求判断：**组织级 Skill 库和直接分享机制具有明确需求，但这是**平台与分发能力**，不是某个新增 Skill。  
链接：[组织级 Skill 共享 #228](https://github.com/anthropics/skills/issues/228)

### ③ 评估与质量门禁：先保证 Skill 真正触发、正确完成
“所有查询触发率为 0”的报告有 **13 条评论、7 个赞**；并行评估交叉匹配问题另有 **6 条评论、3 个赞**。质量门禁提案则希望覆盖任务前校准、对抗审查与交付验证。

**需求判断：**比起单纯增加测试生成能力，当前证据更支持对**评估可信度、失败识别和交付验证**的关注。  
链接：[零触发率 #556](https://github.com/anthropics/skills/issues/556)｜[并行评估误判 #1352](https://github.com/anthropics/skills/issues/1352)｜[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385)

### ④ 长任务记忆与上下文效率：减少 Skill 自身的使用成本
`compact-memory` 提案有 **10 条评论**，试图压缩长运行 Agent 的状态记录；同时存在重复安装 Skill、`claude-api` 单次注入约 156k tokens 的问题报告。

**需求判断：**高潜力方向是**紧凑记忆、按需加载和避免重复上下文**，而非不断扩大 Skill 内容。  
链接：[compact-memory #1329](https://github.com/anthropics/skills/issues/1329)｜[重复 Skills #189](https://github.com/anthropics/skills/issues/189)｜[上下文耗尽报告 #1487](https://github.com/anthropics/skills/issues/1487)

### ⑤ 文档与跨平台工作流：可靠运行比新增格式更迫切
Windows 上 XLSX 重算崩溃的报告有 **5 条评论**；结合 PPTX、DOCX、XLSX 的修复 PR，显示文档工作流的重点是平台兼容、输出验证和清晰报错。

**需求判断：**当前样本更能证明“把现有文档能力做稳”，尚不足以认定新文档 Skill 是最高热度方向。  
链接：[XLSX Windows 兼容问题 #1120](https://github.com/anthropics/skills/issues/1120)

> **范围提醒：**账号邮箱变更请求有 22 个赞，但属于平台账号管理需求，不宜计入 Skills 新能力趋势。[Issue #1143](https://github.com/anthropics/skills/issues/1143)

## 3. 高潜力待合并 Skills

由于缺少 PR 评论数据，下列是**值得跟踪的待合并候选**，而非已证实“评论活跃”或即将合并的项目。

| 候选 | 值得关注的理由 | 近期落地判断 |
|---|---|---|
| **Pyxel 新 Skill** · [#525](https://github.com/anthropics/skills/pull/525) | **12-13** 仍有更新，覆盖开发、调试、试玩，新增能力范围清晰。 | 最新更新距截止仅 1 天，值得优先跟踪；长期 open，不代表已接近合并。 |
| **skill-creator 打包修复** · [#1796](https://github.com/anthropics/skills/pull/1796) | **12-12** 更新，解决输出包被打进自身的问题，直接影响 Skill 分发可靠性。 | 修复目标明确、近期有活动；缺少审查与 CI 信息。 |
| **PPTX 参数校验** · [#1975](https://github.com/anthropics/skills/pull/1975) | **12-12** 更新，修改聚焦、错误行为清晰。 | 是近期维护候选，但不能仅凭改动较小推断合并时间。 |
| **skill-creator 评估修复** · [#1298](https://github.com/anthropics/skills/pull/1298) | 与多个评估可靠性 Issue 的问题方向一致，影响 Skill 开发者的优化依据。 | **需求价值高**；最近更新为 09-16，短期合并信号不足。 |
| **Markdown 转视频与配音** · [#1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经幻灯片流程转换为带配音的 MP4，具备内容生产自动化潜力。 | **新增能力值得关注**；“零成本”“专业级”为提交者描述，仍需实际验证。 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能演示的能力包”走向“来源可信、触发准确、结果可验证且便于组织复用的生产工具”，而不只是增加更多 Skill。**  
依据：[安全与信任 #492](https://github.com/anthropics/skills/issues/492)｜[触发评估 #556](https://github.com/anthropics/skills/issues/556)｜[组织共享 #228](https://github.com/anthropics/skills/issues/228)

---

# Claude Code 社区动态日报｜2026-12-14

> 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)。过去 24 小时有 50 条 Issue 更新，本文基于提供的 30 条明细分析；同期无新 Release、无 PR 更新。用户报告中的故障与原因推测均不代表官方确认。

## 一、今日速览

今日反馈主要集中在 **用量消耗、Desktop 多会话协作及工具兼容性**：有用户报告升级至 2.1.346 后额度消耗明显加快，另有定时任务缺少会话创建工具、跨会话消息确认状态异常等问题。展示样本中，单条 Issue 最多仅 1 条评论、均无 👍，因此下文按潜在影响与可复现线索筛选重点，而非按社区共识排序。

## 二、社区热点 Issues

### 1. 升级后用量消耗疑似显著增加
**[#117010](https://github.com/anthropics/claude-code/issues/117010)** · OPEN · 1 评论 / 0 👍

- **反馈内容**：用户称升级至 2.1.346 后，同类任务的额度消耗约为此前三倍，并提出缓存写入增多、子代理使用短期缓存等观察。
- **为什么重要**：直接影响持续开发成本和长任务可用性，值得优先核对缓存与子代理调用行为。
- **社区反应**：目前仅见单用户报告；“三倍”是用户估算，尚不能认定为普遍回归。

### 2. Desktop 丢失 MCP 工具的全部输入字段
**[#117027](https://github.com/anthropics/claude-code/issues/117027)** · OPEN · 0 评论 / 0 👍 · `has repro`

- **反馈内容**：Windows Desktop 19.9903.1 中，本地 MCP 工具的 `inputSchema` 若在顶层使用 `anyOf` 或 `oneOf`，输入字段会全部丢失。
- **为什么重要**：可能直接阻断采用联合类型参数的 MCP 工具调用，是工具开发者需要关注的兼容性问题。
- **社区反应**：暂无讨论；报告提供复现线索，并引用 macOS Code 页签中的相关问题，但跨平台关联仍需验证。

### 3. 定时任务会话无法创建嵌套会话
**[#117014](https://github.com/anthropics/claude-code/issues/117014)** · OPEN · 1 评论 / 0 👍

- **反馈内容**：Desktop 本地定时任务启动的会话缺少 `start_session`，但存在 `list_sessions`、`stop_session` 等管理工具。
- **为什么重要**：限制了定时任务自动拆分工作、启动下游会话的编排能力。
- **社区反应**：已有 1 条评论，当前标记为增强需求，尚无解决结论。

### 4. 跨会话消息已送达，却返回未确认
**[#117045](https://github.com/anthropics/claude-code/issues/117045)** · OPEN · 0 评论 / 0 👍

- **反馈内容**：macOS Desktop Code 页签向空闲会话调用 `send_message` 时返回 `unconfirmed`，但用户称消息实际已经到达。
- **为什么重要**：若上层编排器依据返回状态重试，可能造成重复消息或任务状态判断失误。
- **社区反应**：暂无讨论；报告包含客户端版本和目标会话状态，有助于定位。

### 5. Projects 希望支持多个 Remote Control 环境
**[#117041](https://github.com/anthropics/claude-code/issues/117041)** · OPEN · 0 评论 / 0 👍

- **反馈内容**：用户希望同一 Project 协调多个 Remote Control 文件夹；当前切换至第二个环境时会出现目录批准冲突。
- **为什么重要**：关系到多仓库、多应用项目能否在统一上下文中协同开发。
- **社区反应**：暂无讨论，属于明确的能力扩展需求，不能据此推断现有限制将被取消。

### 6. Projects 云端线程缺少 Chrome 文件上传工具
**[#117028](https://github.com/anthropics/claude-code/issues/117028)** · OPEN · 1 评论 / 0 👍

- **反馈内容**：其他 Claude in Chrome 工具可见，但 `mcp__claude-in-chrome__file_upload` 缺失。
- **为什么重要**：涉及文件上传的浏览器自动化流程可能因此无法完成，也反映不同运行环境的工具可用性差异。
- **社区反应**：已有 1 条评论，仍处于开放状态，未见修复信息。

### 7. 模型将未经核实的判断表述为事实
**[#117043](https://github.com/anthropics/claude-code/issues/117043)** · OPEN · 0 评论 / 0 👍

- **反馈内容**：用户称在带后台子代理的长会话中，模型会直接断言原因、数量和状态，直到被质疑后才改口。
- **为什么重要**：影响代理执行结果的可信度，尤其是开发者依赖状态汇报做后续决策时。
- **社区反应**：暂无讨论；这是个案行为反馈，不足以代表整体模型表现。

### 8. Windows 插件面板点击间歇失效
**[#117035](https://github.com/anthropics/claude-code/issues/117035)** · OPEN · 0 评论 / 0 👍 · `has repro`

- **反馈内容**：原生 Windows 安装、Windows Terminal 全屏 TUI 下，插件注册的标签按钮间歇性不响应点击。
- **为什么重要**：影响交互式插件可用性，也可能涉及 TUI 点击事件处理。
- **社区反应**：暂无讨论；已提供具体环境和插件版本，适合进一步复现排查。

### 9. DesignSync 写入仍返回 403
**[#117033](https://github.com/anthropics/claude-code/issues/117033)** · OPEN · 0 评论 / 0 👍

- **反馈内容**：用户称升级至 2.1.332 后，`DesignSync.write_files` 仍返回“design system moved to Claude”相关 403；报告还引用了此前被称为已修复的问题。
- **为什么重要**：设计系统写入链路仍受阻，需区分修复覆盖不足、权限配置与服务端迁移等可能原因。
- **社区反应**：暂无讨论；“此前已修复”来自报告描述，当前数据无法独立验证。

### 10. Desktop 无法找到每周额度重置入口
**[#117047](https://github.com/anthropics/claude-code/issues/117047)** · OPEN · 0 评论 / 0 👍

- **反馈内容**：用户称仍有两次重置机会，但界面中找不到提前重置每周额度的按钮。
- **为什么重要**：与额度消耗反馈共同指向用量管理的可见性问题，可能影响任务安排。
- **社区反应**：暂无讨论，尚不清楚是入口变化、展示异常还是账户条件差异。

## 三、重要 PR 进展

过去 24 小时内，提供的数据中 **无 PR 更新**，因此没有可列出的重要 PR，也无法据此判断上述问题是否已有修复代码。

跟踪入口：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)。

## 四、功能需求趋势

以下为展示样本中的需求方向，不代表全部 50 条 Issue 的热度排名。

| 方向 | 需求信号 | 代表 Issue |
|---|---|---|
| **多会话自动化编排** | 定时任务需要创建子会话，跨会话通信需要准确回执 | [#117014](https://github.com/anthropics/claude-code/issues/117014)、[#117045](https://github.com/anthropics/claude-code/issues/117045) |
| **多环境项目协作** | 同一 Project 需要协调多个本地目录，并清晰区分云端与本地执行边界 | [#117041](https://github.com/anthropics/claude-code/issues/117041)、[#117038](https://github.com/anthropics/claude-code/issues/117038) |
| **跨会话授权体验** | “始终允许消息”在不同权限模式下的行为需要更明确 | [#117031](https://github.com/anthropics/claude-code/issues/117031) |
| **工具接入一致性** | MCP Schema、Chrome 工具与设计工具需要在不同界面和环境中保持可用 | [#117027](https://github.com/anthropics/claude-code/issues/117027)、[#117028](https://github.com/anthropics/claude-code/issues/117028)、[#117033](https://github.com/anthropics/claude-code/issues/117033) |
| **IDE 交互细节** | VS Code 聊天回复中的链接需要显式复制按钮，降低分享成本 | [#117049](https://github.com/anthropics/claude-code/issues/117049) |

## 五、开发者关注点

- **成本可预测性**：额度消耗速度和重置入口都直接影响开发节奏。当前更需要可核验的用量对比，而非仅凭个案判断版本回归。参见 [#117010](https://github.com/anthropics/claude-code/issues/117010)、[#117047](https://github.com/anthropics/claude-code/issues/117047)。
- **代理行为可控性**：除未经核实的断言外，还有同一作者连续提交的多轮指令遵循反馈，以及代理反复建议新建会话、未就地执行的报告；不宜将系列报告当作多个独立用户信号。参见 [#117050](https://github.com/anthropics/claude-code/issues/117050)、[#117046](https://github.com/anthropics/claude-code/issues/117046)。
- **Desktop 基础体验稳定性**：聊天视图空白、全屏标题栏遮挡等问题增加了日常操作摩擦。全屏问题有一条关闭并标为 `invalid` 的报告，但对应开放报告仍存在，不能视为已修复。参见 [#117009](https://github.com/anthropics/claude-code/issues/117009)、[#117037](https://github.com/anthropics/claude-code/issues/117037)、[#117032](https://github.com/anthropics/claude-code/issues/117032)。
- **运行环境与权限边界清晰度**：工具缺失、目录批准冲突和消息授权差异说明，开发者需要更容易理解“当前会话能访问什么、能调用什么”。参见 [#117028](https://github.com/anthropics/claude-code/issues/117028)、[#117041](https://github.com/anthropics/claude-code/issues/117041)、[#117031](https://github.com/anthropics/claude-code/issues/117031)。

**分析结论：** 今日值得优先追踪的是用量异常是否可复现、MCP 参数解析是否存在兼容性缺口，以及多会话编排的工具与状态反馈是否一致。目前讨论量较低，应继续观察后续复现、维护者回应和修复关联。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**2026-12-14｜数据来源：[openai/codex](https://github.com/openai/codex)**

## 1. 今日速览

过去 24 小时无新 Release；社区反馈主要集中在**模型容量与配额、安全策略拦截，以及 Windows 桌面端可靠性**。PR 更新则围绕工作区路由性能、跨端会话一致性、语音通话生命周期和隐私授权展开，整体偏向稳定性与体验打磨。

> **统计口径：**本期有 50 条 Issue 更新，以下分析基于提供的评论数最多的 30 条；PR 共 18 条。所列 PR 均标记为 **CLOSED**，但数据未提供合并状态，不能据此认定已合并或已随版本发布。模型、套餐及故障描述均来自用户报告。

## 2. 社区热点 Issues

当前讨论量较低：展示的 Issue 均为 0 个 👍，最高评论数为 3；以下“热点”综合考虑影响范围、阻断程度和工程价值，而非代表已形成广泛共识。

| Issue | 核心问题与关注价值 | 社区反应 |
|---|---|---|
| [#67858：提高 $200 Pro 套餐使用容量](https://github.com/openai/codex/issues/67858) | 用户希望容量更适配高强度软件工程与 AI 评测工作，反映重度用户对订阅价值和任务持续性的关注。 | **3 条评论**，样本中最高；OPEN。 |
| [#67846：多个模型持续提示容量已满](https://github.com/openai/codex/issues/67846) | 用户报告 CLI 与 macOS 桌面端均出现 “Selected model is at capacity”。若跨模型切换仍无法恢复，将直接阻断开发。 | **2 条评论**；OPEN，尚无已解决证据。 |
| [#67894：只读工程审查反复触发网络安全策略](https://github.com/openai/codex/issues/67894) | 用户称正常只读审查被拦截，并已上传反馈。值得关注安全策略能否区分代码审查与高风险操作。 | **1 条评论**；OPEN。 |
| [#67851：防御性软件开发遭遇内容限制](https://github.com/openai/codex/issues/67851) | 与其他安全拦截报告形成同类信号：用户认为合法防御开发受到限制，可能影响安全工程工作流。是否属于误判仍待核实。 | **1 条评论**；OPEN。 |
| [#67886：Windows 桌面端模型列表回退](https://github.com/openai/codex/issues/67886) | 用户称 12 月 9 日后桌面端仅显示 Luna，而 CLI/Web 仍有 Sol、Astra。核心问题是跨端模型可用性不一致。 | **1 条评论**；OPEN。 |
| [#67881：跨线程委派后权限模式异常](https://github.com/openai/codex/issues/67881) | Windows 上，已有 Full Access 线程被恢复为 `:workspace`，导致通过 junction 执行 `apply_patch` 受阻，涉及多代理协作与沙箱权限继承。 | **1 条评论**；OPEN。 |
| [#67850：本地 app-server 静默退出](https://github.com/openai/codex/issues/67850) | 用户报告服务退出后没有预期日志，也未自动重启，UI 停留在不可用状态。故障恢复和可观测性均值得优先排查。 | **1 条评论**；OPEN。 |
| [#67883：取消归档后项目在桌面与网页消失](https://github.com/openai/codex/issues/67883) | 用户称重新登录也未恢复。该问题影响项目可发现性与数据可信度，但现有信息不能认定项目数据已丢失。 | **1 条评论**；OPEN。 |
| [#67889：降低 CLI 基础输入 Token 开销](https://github.com/openai/codex/issues/67889) | 用户认为简单 `codex exec` 请求也存在较高前置输入成本。对 API 按量计费、脚本调用与批量任务具有直接意义。 | **0 条评论**；OPEN，属功能请求。 |
| [#67893：限制 GitHub Connector 可接入的工作区](https://github.com/openai/codex/issues/67893) | 希望由 GitHub 组织所有者指定允许使用 Connector 的 ChatGPT 工作区，体现企业对代码访问边界和集中治理的需求。 | **0 条评论**；OPEN，属功能请求。 |

## 3. 重要 PR 进展

以下 10 条 PR 的记录状态均为 **CLOSED，合并状态未知**；描述的是 PR 所提出的改动，不代表当前稳定版已具备这些能力。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#67809：工作区路由缓存命中时避免重读项目文件](https://github.com/openai/codex/pull/67809) | 缓存命中时跳过可能阻塞的项目配置读取，避免长时间占用发现流程的并发许可。 | 减少网络盘延迟及共享路由会话之间的相互阻塞。 |
| [#67791：沙箱跳过空驱动器和未知卷](https://github.com/openai/codex/pull/67791) | 处理 Windows 无介质驱动器和无法识别的文件系统，避免枚举阻塞。 | 提升复杂磁盘环境下沙箱命令的可靠性。 |
| [#67700：减少无效 Git 信息补充并隐藏 Windows 控制台](https://github.com/openai/codex/pull/67700) | 对无需向模型发送上下文的回放、历史注入、关闭等流程跳过 Git 信息补充，并调整 Windows 后台命令执行。 | 减少额外处理和控制台弹窗干扰。 |
| [#67878：TUI `/model` 菜单显示当前模型](https://github.com/openai/codex/pull/67878) | 在命令描述中展示所选模型名称，菜单打开期间也刷新。 | 无需进入选择器即可确认当前模型。 |
| [#67796：Cloud 重连时丢弃已被替代的部分回复](https://github.com/openai/codex/pull/67796) | 对被用户中途调整打断的回复进行历史对齐，避免旧文本与新答案并存或重新出现。 | 改善重连后的对话一致性。 |
| [#67747：Cloud 语音通话绑定所属后端与账户](https://github.com/openai/codex/pull/67747) | 让语音、挂断等请求保持关联到发起通话的后端和账户。 | 降低 Local/Cloud 切换时的通话归属混乱。 |
| [#67745：macOS TUI 通话检测系统睡眠](https://github.com/openai/codex/pull/67745) | 监听系统睡眠通知，处理唤醒后断连与电源事件到达顺序问题。 | 提升休眠、唤醒场景的语音会话处理准确性。 |
| [#67680：分享 Cloud 线程历史前征得同意](https://github.com/openai/codex/pull/67680) | 提交报告时明确询问是否分享当前线程的已保存历史，且授权不跨线程沿用。 | 增强反馈流程中的隐私透明度和授权边界。 |
| [#67735：Guardian 托管审查使用实时模型目录](https://github.com/openai/codex/pull/67735) | 避免依赖过时的审查模型元数据，关注目录刷新后的策略模板与拒绝阈值变化。 | 提高企业托管审查策略的一致性。 |
| [#67665：支持 WSL 粘贴仅含 PNG 的剪贴板图片](https://github.com/openai/codex/pull/67665) | 位图读取失败后尝试 PNG 数据，覆盖重定向剪贴板仅提供 PNG 的情况。 | 改善 Windows/WSL 混合开发中的图片输入体验。 |

## 4. 功能需求趋势

- **容量与成本可控性。** 诉求不只是增加订阅额度，也包括减少短任务的固定 Token 开销；重度交互和自动化调用都在关注有效产出成本。  
  关联：[套餐容量 #67858](https://github.com/openai/codex/issues/67858)、[Token 开销 #67889](https://github.com/openai/codex/issues/67889)。

- **模型、推理强度与权限状态透明化。** 用户希望知道运行中真正生效的模型、推理强度、沙箱模式及可写根目录，而不是仅看到一个可能面向后续请求的设置。  
  关联：[运行中模型状态 #67876](https://github.com/openai/codex/issues/67876)、[首条消息前展示权限 #67882](https://github.com/openai/codex/issues/67882)。

- **跨端任务衔接与主动通知。** Dot 需求集中于任务完成/等待输入通知，以及在手机、桌面和 Web 复用保存的提示词与斜杠命令。  
  关联：[任务通知 #67849](https://github.com/openai/codex/issues/67849)、[保存提示词与命令 #67895](https://github.com/openai/codex/issues/67895)。

- **企业接入治理。** GitHub 组织希望控制哪些 ChatGPT 工作区能使用其 Connector，访问治理需求正延伸到组织与工作区之间的授权关系。  
  关联：[Connector 工作区限制 #67893](https://github.com/openai/codex/issues/67893)。

- **桌面高频操作可定制。** 用户希望减少界面干扰、缩短提交代码等常用操作路径，体现日常使用中的效率优化需求。  
  关联：[@ 菜单隐藏历史会话 #67888](https://github.com/openai/codex/issues/67888)、[置顶 Commit #67884](https://github.com/openai/codex/issues/67884)。

## 5. 开发者关注点

1. **安全拦截需要更准确，也需要更容易诊断。** 展示样本中有 5 条带 `safety-check` 标签的报告，覆盖只读审查、游戏开发、硬件验证和常规调试等用户声称的正常场景；这些报告构成重复信号，但尚不能据此确认误判率。  
   参考：[只读审查 #67894](https://github.com/openai/codex/issues/67894)、[常规调试 #67857](https://github.com/openai/codex/issues/67857)。

2. **Windows 端优先需要稳定性与故障恢复。** 模型列表差异、沙箱服务无法启动、app-server 静默退出共同指向桌面运行链路的可靠性问题，但现有数据不足以证明它们具有共同根因。  
   参考：[模型列表 #67886](https://github.com/openai/codex/issues/67886)、[沙箱服务启动 #67892](https://github.com/openai/codex/issues/67892)、[服务退出 #67850](https://github.com/openai/codex/issues/67850)。

3. **会话恢复必须保持状态一致。** 项目取消归档、跨线程委派和历史工具调用修复，均要求 UI、权限及底层历史保持同步，否则会出现“找不到项目”或“恢复后不能继续操作”。  
   参考：[项目缺失 #67883](https://github.com/openai/codex/issues/67883)、[权限恢复 #67881](https://github.com/openai/codex/issues/67881)、[工具调用历史 #67880](https://github.com/openai/codex/issues/67880)。

4. **可用性问题需要更清晰的错误信息。** 容量不足、工作区发现超时和重复错误前缀，会增加用户判断故障层级的难度；明确区分服务容量、连接和客户端问题，有助于缩短排查路径。  
   参考：[容量错误 #67846](https://github.com/openai/codex/issues/67846)、[超时错误文案 #67877](https://github.com/openai/codex/issues/67877)。

**今日判断：**社区反馈更强调“能稳定完成工作、知道当前状态、控制使用成本”。近期值得继续观察上述阻断问题是否获得维护者确认，以及相关 PR 是否合并并进入正式 Release。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-14｜仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

> 数据口径：基于所提供的近 24 小时更新列表，包含 1 个 Release、6 个 Issue、11 个 PR。部分记录日期为 12 月 13 日，按所给窗口纳入；问题描述尚待维护者确认，开放 PR 不代表修复已经发布。

## 1. 今日速览

今日发布新版 Nightly，修复 Shell 注释与续行解析，使其更符合 Bash 单词边界规则。社区讨论集中在 **ACP 会话恢复的权限与配置一致性、MCP 子进程清理，以及扩展和工具限制是否真正生效**。其中三项 ACP 问题和一项 SDK 恢复问题均已有对应修复 PR，但仍处于开放状态。

## 2. 版本发布

### [v0.75.0-nightly.20261214.g1ae374fd5](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261214.g1ae374fd5)

- **核心修复**：调整 Shell 注释和续行解析，遵循 Bash 单词边界语义，减少 CLI 对命令结构的理解与 Bash 实际行为不一致的情况。
- **关联变更**：由 @luisfelipe-alt 提交的 [PR #30748](https://github.com/google-gemini/gemini-cli/pull/30748)。
- **升级提示**：这是 Nightly 版本；下文列出的开放修复 PR，不能视为已包含在本次发布中。

## 3. 社区热点 Issues

本次数据仅提供 **6 个 Issue**，以下全部纳入，不补造至 10 个。六项均为 **OPEN / 待分诊**，合计 8 条评论、0 个点赞，目前不足以据此判断广泛影响程度。

| Issue | 问题与关注价值 | 社区反应及进展 |
|---|---|---|
| **[#30814：ACP 恢复会话后，`plan` 模式回退到 `--yolo`](https://github.com/google-gemini/gemini-cli/issues/30814)** | 据报告，以 `--yolo` 启动后切换到 `plan` 的会话，在重载时没有恢复已持久化的审批模式。涉及自动执行权限边界，建议优先验证。 | **3 条评论**，为本批次讨论最多；已有修复 PR #30819。 |
| **[#30815：ACP 重载会话丢失工作区设置](https://github.com/google-gemini/gemini-cli/issues/30815)** | IDE 从工作区之外启动 CLI 时，`session/load` 据报未加载工作区 `.gemini/settings.json`，影响 `tools.exclude`、`tools.core` 等配置。直接关系 IDE 集成的工具限制一致性。 | **1 条评论**；已有修复 PR #30817。 |
| **[#30816：ACP 标准输入关闭后进程不退出](https://github.com/google-gemini/gemini-cli/issues/30816)** | 客户端未先发送 `session/close` 而直接关闭管道时，CLI 及 stdio MCP 子进程据报持续挂起，可能造成 IDE 重启或自动化运行中的资源残留。 | **1 条评论**；已有修复 PR #30818。 |
| **[#30809：扩展与 MCP 限制存在多处失效报告](https://github.com/google-gemini/gemini-cli/issues/30809)** | 报告涉及 stdio MCP 未被工具沙箱覆盖、`extensions.disabled` 未生效、扩展启用配置异常及用户级禁用范围问题。关键在于用户设定的限制是否覆盖实际执行路径。 | **1 条评论**；仍待分诊，所给列表中未见对应修复 PR。 |
| **[#30808：五类已文档化配置或规则被静默忽略](https://github.com/google-gemini/gemini-cli/issues/30808)** | 涉及绝对路径忽略文件、MCP 工具通配符、命令排除项、环境变量屏蔽及 `admin.*` 设置。配置加载无报错却不生效，会削弱可诊断性与策略可信度。 | **1 条评论**；仍待分诊，所给列表中未见对应修复 PR。 |
| **[#30807：SDK 恢复会话被文件名前缀匹配干扰](https://github.com/google-gemini/gemini-cli/issues/30807)** | `resumeSession()` 可能因无关文件匹配会话 ID 前缀，漏查真正可读取的记录并返回“会话未找到”，影响嵌入式应用的会话恢复可靠性。 | **1 条评论**；已有修复 PR #30813。 |

## 4. 重要 PR 进展

以下选取 **10 个 PR，当前均为 OPEN**。未纳入已关闭、仅用于观察 CI 审批行为的临时探针 PR #30804。

| PR | 修复或变更内容 | 开发者价值 |
|---|---|---|
| **[#30819：持久化并恢复 ACP 审批模式](https://github.com/google-gemini/gemini-cli/pull/30819)** | 在 ACP 模式切换时保存 `approvalMode`，并在 `session/load` 时恢复。 | 防止会话从 `plan` 静默回退到 `yolo`，对应 #30814。 |
| **[#30817：重载 ACP 会话时加载工作区设置](https://github.com/google-gemini/gemini-cli/pull/30817)** | 修复启动目录与会话工作区不一致时的设置加载路径。 | 让新建与恢复会话采用一致的工作区配置，对应 #30815。 |
| **[#30818：ACP 连接 EOF 时释放 Agent](https://github.com/google-gemini/gemini-cli/pull/30818)** | 在 stdio 连接关闭时调用清理逻辑。 | 避免 CLI 和 MCP 子进程持续挂起，对应 #30816。 |
| **[#30813：SDK 会话恢复继续扫描候选记录](https://github.com/google-gemini/gemini-cli/pull/30813)** | 不再因存在文件名前缀匹配就排除其余记录。 | 减少可恢复会话被误判为不存在，对应 #30807。 |
| **[#30805：防御异常 MCP 内容块](https://github.com/google-gemini/gemini-cli/pull/30805)** | 为 MCP 内容转换与展示增加 `null`、非对象元素检查。 | 避免第三方服务返回异常内容时触发未处理的 `TypeError`。 |
| **[#30803：防御 MCP 响应中的空结果与异常内容项](https://github.com/google-gemini/gemini-cli/pull/30803)** | 加固 `McpComplianceTransport.fixStructuredContent` 对 `result: null` 等输入的处理。 | 提升传输层对非预期 JSON-RPC 响应的容错能力。 |
| **[#30806：为无效 OAuth issuer URL 提供上下文错误](https://github.com/google-gemini/gemini-cli/pull/30806)** | 捕获 `new URL(issuer)` 的解析异常，替代裸露的 `ERR_INVALID_URL`。 | 改善 MCP OAuth 配置或服务端元数据问题的定位体验。 |
| **[#30802：后台进程明确显示退出码或终止信号](https://github.com/google-gemini/gemini-cli/pull/30802)** | 调整 `list_background_processes` 输出，避免同时显示两者或输出非数字退出码。 | 提高后台任务退出原因的可读性。 |
| **[#30812：更新 Nightly 版本号](https://github.com/google-gemini/gemini-cli/pull/30812)** | 自动将版本号更新至当日 Nightly。 | 属于发布维护；数据快照中该 PR 仍为开放状态。 |
| **[#30820：完善发布通道说明语法](https://github.com/google-gemini/gemini-cli/pull/30820)** | 补充 README 中 `preview`、`latest`、`nightly` 标签描述缺失的冠词。 | 文档润色，无运行行为变更。 |

## 5. 功能需求趋势

本批次更偏向**现有能力的可靠性与安全边界修复**，而非新增功能；未见新模型支持或性能优化的明确需求。

- **IDE / ACP 会话连续性**：6 个 Issue 中有 3 个直接涉及 ACP，关注恢复前后的审批模式、工作区配置与进程生命周期是否一致。参考 [#30814](https://github.com/google-gemini/gemini-cli/issues/30814)、[#30815](https://github.com/google-gemini/gemini-cli/issues/30815)、[#30816](https://github.com/google-gemini/gemini-cli/issues/30816)。
- **工具、扩展和 MCP 的策略可控性**：用户期待禁用、排除、沙箱与环境变量屏蔽等限制真正生效，而非仅被配置解析器接受。参考 [#30809](https://github.com/google-gemini/gemini-cli/issues/30809)、[#30808](https://github.com/google-gemini/gemini-cli/issues/30808)。
- **SDK 会话恢复可靠性**：恢复逻辑需要以实际记录为依据，避免文件命名启发式造成误判。参考 [#30807](https://github.com/google-gemini/gemini-cli/issues/30807)。

## 6. 开发者关注点

1. **优先排查“静默失效”**  
   审批模式变化、工作区设置丢失、配置无效均可能没有明显错误提示。对于依赖自动化执行的开发者，“看似受限、实际未受限”比显式失败更难发现。参考 [#30814](https://github.com/google-gemini/gemini-cli/issues/30814)、[#30808](https://github.com/google-gemini/gemini-cli/issues/30808)。

2. **将重载会话作为独立回归场景**  
   不应只测试 `session/new`：还应覆盖适配器重启、不同启动目录、模式切换后的 `session/load`。参考 [#30815](https://github.com/google-gemini/gemini-cli/issues/30815)、[#30819](https://github.com/google-gemini/gemini-cli/pull/30819)。

3. **覆盖客户端非正常退出路径**  
   IDE 或适配器可能直接关闭管道；资源清理不能只依赖显式 `session/close`。参考 [#30816](https://github.com/google-gemini/gemini-cli/issues/30816)。

4. **加强第三方 MCP 输入校验与诊断**  
   空响应、异常内容块和无效认证 URL 都需要可控处理与明确错误，而非未捕获异常。参考 [#30803](https://github.com/google-gemini/gemini-cli/pull/30803)、[#30805](https://github.com/google-gemini/gemini-cli/pull/30805)、[#30806](https://github.com/google-gemini/gemini-cli/pull/30806)。

**今日判断：**最值得跟踪的是 ACP 会话恢复与工具限制相关问题的确认、合并及发布进度。已有修复提案说明社区响应积极，但尚不能据此认定问题已在用户版本中解决。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-14**  
**数据范围：**[github/copilot-cli](https://github.com/github/copilot-cli) 过去 24 小时的发布及 Issue、PR 更新。

## 1. 今日速览

今日发布 **v1.0.126-4**，重点改进 Browser Use 的执行与导航体验，并修复无头服务器模式下跨进程复用 MCP OAuth 登录的问题。社区反馈集中在**权限策略边界、Windows 沙箱兼容性、多进程 Remote/AHP 会话访问及企业身份认证**；当前样本共 5 条 Issue，其中 4 条待处理、1 条因无效关闭，未提供同期 PR 更新。

## 2. 版本发布

### [v1.0.126-4](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4)

- **Browser Use 升级至 0.4.0**：脚本执行更快、导航更可靠，并在更新后保留浏览器授权状态。
- **无头模式认证修复**：共享同一 `COPILOT_HOME` 的多个进程，可复用 MCP OAuth 登录，减少重复认证。

**开发者价值：**改善浏览器自动化体验，以及多进程、无头部署场景的认证连续性。

> 提供的发布说明在下一条修复项处截断，本日报仅总结完整可见的内容。

## 3. 社区热点 Issues

本次仅提供 5 条 Issue，以下按关注价值列出，不补足至 10 条。所有条目均为 **0 👍**，尚不足以依据互动量判断社区共识。

### ① 权限限制可能被仓库配置或指令导入绕过
**[#5756](https://github.com/github/copilot-cli/issues/5756)** · OPEN · `triage:needs-human`

- **反馈内容：**报告称，`@` 指令导入可能绕过 `read(...)` 拒绝规则；此外涉及仓库级 `disableAllHooks` 配置，以及 `-p`、ACP 模式下 `deniedUrls` / `disabledSkills` 未按预期生效。
- **为什么重要：**涉及用户限制与仓库配置之间的信任边界，可能影响自动化执行的安全预期，应优先验证。
- **社区反应：**0 评论，标记为需人工分诊。报告环境包含受信任仓库、自定义 OpenAI 兼容端点及 `COPILOT_ALLOW_ALL=1`，**不能直接泛化为默认配置下已确认的漏洞**。

### ② Windows 沙箱下所有 Shell 命令启动失败
**[#5755](https://github.com/github/copilot-cli/issues/5755)** · OPEN · `area:permissions`、`area:platform-windows`

- **反馈内容：**启用沙箱后，Shell 命令在启动前报错：`CreateProcessSecurityEnvironment failed (HRESULT = 0x80070005)`。报告涉及 Windows 11 26H2 的特定构建版本。
- **为什么重要：**对受影响环境而言，这不是单一命令失败，而是沙箱执行链路整体受阻，直接影响 CLI 可用性。
- **社区反应：**0 评论，已有权限与 Windows 平台标签；提供的数据中未见修复或官方规避方案。

### ③ Remote/AHP 共享目录阻塞第二个 CLI 进程
**[#5758](https://github.com/github/copilot-cli/issues/5758)** · OPEN · `triage`

- **反馈内容：**Windows 上，当第一个存活进程占用共享发布目录时，第二个 CLI 进程无法启动 Remote 托管或列出已保存的 AHP 会话；两者读取相同的持久化 `ahpEnvironment.computeId`。
- **为什么重要：**影响多终端并行工作与远程会话管理，暴露共享状态及进程间协调方面的问题。
- **社区反应：**0 评论，仍处于分诊阶段；尚无已确认的根因或处理方案。

### ④ 企业托管用户 OIDC 登录权限提示引发疑问
**[#5759](https://github.com/github/copilot-cli/issues/5759)** · OPEN · `triage`

- **反馈内容：**用户在配置 Copilot CLI 与 Microsoft Fabric 能力时，微软认证窗口显示应用为 Visual Studio Code，并请求访问 `SPN-GITHUB_MANAGED_USER_OIDC`。
- **为什么重要：**企业认证流程中的应用名称与权限说明，关系到管理员审批、用户信任及部署排障效率。
- **社区反应：**0 评论。现有摘要不足以判断这是正常授权提示、配置问题还是产品缺陷。

### ⑤ 无有效信息的报告被关闭
**[#5757](https://github.com/github/copilot-cli/issues/5757)** · CLOSED · `invalid`

- **反馈内容：**缺少问题描述、受影响版本、复现步骤和预期行为。
- **为什么重要：**对产品趋势分析价值有限，但体现了社区分诊对报告完整性的要求。
- **社区反应：**1 条评论，已关闭；未提供评论正文，无法判断具体沟通内容。

## 4. 重要 PR 进展

过去 24 小时提供的数据中，**没有更新的 PR**，因此无可列出的重要 PR，也无法从本次样本判断上述问题是否已有对应修复提交。

[查看仓库 Pull Requests](https://github.com/github/copilot-cli/pulls)

## 5. 功能需求趋势

当前样本以缺陷反馈为主，以下是由问题反映的需求方向，而非已形成广泛共识的功能诉求：

| 方向 | 需求信号 | 关联链接 |
|---|---|---|
| **权限策略的一致性与可审计性** | 用户限制应在指令导入、仓库配置、非交互模式及 ACP 中保持一致 | [#5756](https://github.com/github/copilot-cli/issues/5756) |
| **Windows 执行环境稳定性** | 沙箱与系统构建兼容性、多进程远程会话访问均出现阻塞反馈 | [#5755](https://github.com/github/copilot-cli/issues/5755)、[#5758](https://github.com/github/copilot-cli/issues/5758) |
| **企业认证的透明度与连续性** | 企业 OIDC 授权提示需要更清晰；新版本也在改善 MCP 跨进程登录复用 | [#5759](https://github.com/github/copilot-cli/issues/5759)、[发布说明](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4) |
| **浏览器自动化可靠性** | 本次发布改善脚本速度、导航稳定性及更新后的授权保留；属于产品更新方向，非本次 Issue 高频诉求 | [发布说明](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4) |

## 6. 开发者关注点

- **安全限制是否真正生效：**使用 `-p` 或 ACP 构建自动化流程的开发者，应重点关注权限规则的实际执行边界，而非仅依赖配置存在。[#5756](https://github.com/github/copilot-cli/issues/5756)
- **Windows 环境能否稳定执行：**沙箱启动失败属于高阻塞问题；排查时需要保留准确的系统构建号、CLI 版本及错误日志。[#5755](https://github.com/github/copilot-cli/issues/5755)
- **并行进程能否安全共享状态：**多终端、Remote/AHP 用户需要关注共享配置和会话目录的并发行为。[#5758](https://github.com/github/copilot-cli/issues/5758)
- **企业登录是否易于理解和审批：**认证弹窗中的应用身份、权限用途，以及跨进程登录复用，都是企业部署的重要体验环节。[#5759](https://github.com/github/copilot-cli/issues/5759)、[v1.0.126-4](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4)

**后续优先跟踪：**权限边界报告的人工验证结论、Windows 沙箱兼容性处理，以及 Remote/AHP 多进程问题的根因确认。上述问题目前均不应视为已修复。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-14

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)，统计窗口为过去 24 小时。以下分析基于已展示的 30 条 Issues、20 条 PR；PR 评论数缺失，不据此判断热度。**CLOSED 不等于已修复或已合并**。

## 一、今日速览

今天的开发主线是 **Desktop 性能与资源管理优化**，涉及多服务器切换、连接池、插件运行时和侧栏交互；同时，账户额度展示、子代理折叠、系统提示词导出等功能正在推进。社区反馈则集中在 **原生端插件兼容性、ACP 权限信息传递和跨平台体验**，其中 Wayland 剪贴板、ACP 权限说明已有对应修复 PR，但仍处于 OPEN 状态。过去 24 小时无新 Release。

## 二、社区热点 Issues

以下按开发影响和代表性筛选，并非单纯按评论数排序。所列 Issue 均为 **OPEN**；评论量较低，反映的是问题关注度，不能据此推断社区共识。

| Issue | 核心问题与重要性 | 社区反应与进展 |
|---|---|---|
| [#70883：原生端插件面板拿不到 sessionID](https://github.com/anomalyco/opencode/issues/70883) | `session.panel` 收到空 `PanelInput.sessionID`，插件无法识别所属会话，影响会话级扩展。 | **2 条评论**，标记为 `repro-plausible`，附自包含复现。同类旧报告 #70860 已关闭，不能视为问题已解决。 |
| [#70882：原生端丢失文本节点 ID](https://github.com/anomalyco/opencode/issues/70882) | `<text id>` 在 surface tree 中丢失，导致 `scrollChildIntoView()` 无效，暴露原生端与 TypeScript TUI 的行为差异。 | **2 条评论**，标记为 `repro-plausible`，附自包含复现；同类旧报告 #70858 已关闭。 |
| [#70904：ACP 权限请求遗漏插件说明](https://github.com/anomalyco/opencode/issues/70904) | `permission.evaluate` 将操作升级为 `ask` 后，说明文字未传到 IDE，削弱权限确认的信息完整性。 | **2 条评论**，标记为 `repro-simulated`；已有修复 PR #70910。 |
| [#70903：Wayland 浏览器复制不到系统剪贴板](https://github.com/anomalyco/opencode/issues/70903) | 页面 `writeText()` 返回成功，但宿主剪贴板未更新，“显示成功、实际失败”容易误导用户。 | **1 条评论**，标记为 `repro-plausible`；已有修复 PR #70911。 |
| [#70897：Go API 隐私说明不一致](https://github.com/anomalyco/opencode/issues/70897) | 文档中的“0 days”与 Console 隐私页对多个模型的说明不一致，影响数据留存与合规判断。 | **1 条评论**，带 `reproduced` 标签。当前材料不足以确认哪一侧说明正确。 |
| [#70885：MCP 在符号链接路径下缺失工具](https://github.com/anomalyco/opencode/issues/70885) | 运行时开关按路径字符串建立连接，同一目录的符号链接与真实路径会话可能得到不同工具集。 | **1 条评论**，标记为 `repro-simulated`；问题还伴随缺少明确用户提示。 |
| [#70928：短终端窗口中的多行输入渲染异常](https://github.com/anomalyco/opencode/issues/70928) | 输入接近窗口高度时出现异常 “Console” 栏与文字颜色混杂，影响 TUI 编辑体验。 | **3 条评论**，是展示样本中评论较多的未关闭问题，报告环境为 macOS。 |
| [#70889：单个插件包支持两类 GUI](https://github.com/anomalyco/opencode/issues/70889) | Electron 与 Psychoscript/Rune 接受的入口格式不同，现有 `./gui-experimental` 目标难以同时覆盖。 | **2 条评论**；需求指向插件分发协议，而非单一界面功能。 |
| [#70922：固定项目身份，跨 Git 变化保留会话](https://github.com/anomalyco/opencode/issues/70922) | 希望通过 `.opencode/project.json(c)` 在 `git init` 前固定身份，避免仓库状态变化后会话难以关联。 | **1 条评论**；反映项目身份与会话连续性的需求。 |
| [#70907：无需删除目录即可隐藏或归档项目](https://github.com/anomalyco/opencode/issues/70907) | 项目目录不断累积，但缺少独立归档/隐藏入口；报告者已有 81 个活动条目。 | **1 条评论**；对长期使用、多项目工作流具有实际影响。 |

## 三、重要 PR 进展

> 下述功能与效果均为 PR 提案或描述，不能直接视为已在正式版本可用。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#70929：限制空闲连接池与工具缓存](https://github.com/anomalyco/opencode/pull/70929) | **OPEN** | 限制闲置 HTTPS 连接池保留，并在无会话标签页时释放已关闭会话的工具 LRU 缓存，面向长时间、多服务器使用场景。 |
| [#70918：保持多服务器标签切换缓存](https://github.com/anomalyco/opencode/pull/70918) | **CLOSED** | 引入最多 8 个服务器的 LRU 等调整，减少多服务器、大量会话下的切换开销。是否合并无法从所给状态确认。 |
| [#70926：展示 Provider 账户用量](https://github.com/anomalyco/opencode/pull/70926) | **OPEN** | 在 `usage_accounts` 开关后，为 Rune 与 TUI 增加 ChatGPT、Claude、LiteLLM 等已登录账户的限额展示。 |
| [#70924：Quiet transcript 实验](https://github.com/anomalyco/opencode/pull/70924) | **OPEN** | 为原生 TUI 增加可选的 `quiet-transcript` 实验及 `<leader>d` 详情操作，探索更精简的会话呈现。 |
| [#70923：按会话折叠子代理](https://github.com/anomalyco/opencode/pull/70923) | **OPEN** | 在新导航的 Sessions 列表中增加父会话折叠入口，减少子代理密集时的侧栏拥挤。 |
| [#70916：会话导出包含已记录的系统提示词](https://github.com/anomalyco/opencode/pull/70916) | **OPEN** | 在会话运行前开启 `experimental.export_system_prompt` 后记录相关系统文本，增强导出内容的可审计性与调试价值。 |
| [#70911：原生桥接 Wayland 剪贴板](https://github.com/anomalyco/opencode/pull/70911) | **OPEN** | 对应 #70903，让 XWayland 场景下网页复制操作真正到达宿主剪贴板，且不为普通人工浏览标签启用 CDP。 |
| [#70910：ACP 权限请求展示 Hook 原因](https://github.com/anomalyco/opencode/pull/70910) | **OPEN** | 对应 #70904，将权限 Hook 提供的说明传入 ACP 权限请求，帮助 IDE 用户理解授权原因。 |
| [#70913：修复右侧面板关闭动画](https://github.com/anomalyco/opencode/pull/70913) | **OPEN** | 对应 #70912，修复 macOS 使用 `⌘⇧R` 时面板提前消失的问题，保持面板与标题跟随宽度动画。 |
| [#70914：更新 Rune 以修复 macOS 阻塞问题](https://github.com/anomalyco/opencode/pull/70914) | **OPEN** | 更新 Rune 依赖，处理开发版验证中发现的 Metal 与 accesskit 构建/运行问题。 |

## 四、功能需求趋势

从已展示的 Issues 看，需求主要聚集在以下方向；样本不足以给出全社区的精确热度排名。

- **插件跨端一致性与可复用性**：既要消除原生端与 TypeScript TUI 的接口差异，也希望一个包覆盖多种 GUI，并让 skills 支持参数注入。代表：[双 GUI 分发 #70889](https://github.com/anomalyco/opencode/issues/70889)、[Skills 参数 #70900](https://github.com/anomalyco/opencode/issues/70900)。
- **项目与会话生命周期管理**：固定项目身份、隐藏旧项目、归档后恢复工具能力，说明需求已从“创建会话”延伸到长期资产管理。代表：[项目身份 #70922](https://github.com/anomalyco/opencode/issues/70922)、[归档恢复 #70846](https://github.com/anomalyco/opencode/issues/70846)。
- **TUI 信息透明与内容呈现**：用户希望了解上下文压缩次数，并在最终回复中直接预览本地图片。代表：[压缩次数 #70921](https://github.com/anomalyco/opencode/issues/70921)、[图片预览 #70917](https://github.com/anomalyco/opencode/issues/70917)。前者虽已关闭，不代表功能已交付。
- **账户和 Provider 自助管理**：除连接模型外，用户还需要明确的断开入口、额度状态和可信的隐私说明。代表：[/disconnect #70895](https://github.com/anomalyco/opencode/issues/70895)、[隐私信息一致性 #70897](https://github.com/anomalyco/opencode/issues/70897)。

## 五、开发者关注点

1. **接口存在，不代表跨端行为一致。** 插件面板、节点 ID、连接事件均有原生端兼容性反馈；插件作者需要对不同宿主分别验证。参考：[连接事件不触发 #70859](https://github.com/anomalyco/opencode/issues/70859)。
2. **状态切换容易丢失上下文。** ACP fork/load 的模型与模式选择、会话取消归档后的工具恢复，都是生命周期边界上的风险点。参考：[ACP 选择丢失 #70825](https://github.com/anomalyco/opencode/issues/70825)、[浏览器工具未恢复 #70846](https://github.com/anomalyco/opencode/issues/70846)。
3. **长任务需要可靠的完成信号和可检查性。** 后台作业出现矛盾结果、`agent()` 调用无输出挂起，会直接影响开发者对自动化结果的信任。参考：[作业结果矛盾 #70787](https://github.com/anomalyco/opencode/issues/70787)、[子代理挂起 #70786](https://github.com/anomalyco/opencode/issues/70786)。
4. **模型可用性与额度反馈仍是工作流阻塞点。** 免费额度重置后仍受限、特定模型返回 401、WebSocket 连接限制等报告，说明仅列出“可用模型”还不够。参考：[免费限额 #70807](https://github.com/anomalyco/opencode/issues/70807)、[模型 401 #70828](https://github.com/anomalyco/opencode/issues/70828)、[连接限制 #70915](https://github.com/anomalyco/opencode/issues/70915)。

**后续观察重点：** ACP 与 Wayland 修复能否合并并进入发布，以及原生插件兼容性问题是否形成统一回归测试；这两类进展最直接影响集成开发者的使用信心。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-14

## 1. 今日速览

今天的动态主要围绕 **Agent 工具调用可靠性、Windows 运行体验，以及 p4 的恢复与密钥管理**展开；过去 24 小时没有新 Release。社区反馈尤其值得关注的是 MCP 工具误路由、跨模型切换导致输出额度异常，以及停止操作后任务再次启动等问题。

数据窗口内共有 **40 条 Issue、25 条 PR 更新**，本文基于展示的 30 条 Issue 和 20 条 PR 筛选。**Issue 的 CLOSED 不代表问题已修复，PR 的 CLOSED 也不代表已合并**；下文按快照状态标注，不推断交付结果。

> 来源说明：数据来源标注为 `badlogic/pi-mono`，条目链接标识为 `earendil-works/pi`，本文按后者生成 GitHub 链接。PR 评论数缺失，因此不据此判断讨论热度。

## 2. 社区热点 Issues

展示的 Issue 均已关闭，评论量为 1–3 条、点赞均为 0。以下按技术影响和开发价值筛选，而非按互动量认定社区共识。

| Issue | 主要内容与重要性 | 社区反应 |
|---|---|---|
| [#13108 MCP 工具误路由](https://github.com/earendil-works/pi/issues/13108) | 报告称 `docs-api` 与 `docsapi` 两个服务器即使工具名不同，codemode 仍可能调用错误服务器并返回成功。涉及潜在的错误写入，是高优先级可靠性风险。 | 2 条评论；带 `bug` 标签，报告者认为与一次提交后的回归有关。 |
| [#13116 Codex 输出额度异常降至 16 tokens](https://github.com/earendil-works/pi/issues/13116) | 从 DeepSeek 切换到 Codex 后，历史 thinking 块虽然从输入中移除，却仍可能影响输出预算，导致工具参数生成中断。暴露跨模型上下文转换与 token 预算不一致的问题。 | 2 条评论；提供离线 SDK 复现及额度对比。 |
| [#13131 edit 空白匹配导致文件头误插入](https://github.com/earendil-works/pi/issues/13131) | 当纯空白 `oldText` 不存在时，模糊匹配归一化可能将其变为空字符串，最终在文件开头插入内容并报告成功。关系到编辑工具的数据完整性。 | 2 条评论；提供了简单、明确的复现案例。 |
| [#13138 abort 后队列消息触发新运行](https://github.com/earendil-works/pi/issues/13138) | `Agent.abort()` 停止当前运行后，排队的 follow-up 或 steering 消息仍可能启动下一轮。对 RPC/SDK 宿主而言，“停止”语义不够直观。 | 1 条评论；报告指出文档已有先清队列再 abort 的规避说明。 |
| [#13126 Anthropic 适配器连续发送 user 消息](https://github.com/earendil-works/pi/issues/13126) | 执行 `!cmd` 或产生 `custom_message` 后，可能生成严格 Anthropic 兼容端点不接受的消息序列。影响非官方端点兼容性。 | 1 条评论；提供 v1.9.1、零扩展条件下的复现。 |
| [#13094 plan-mode 示例重构](https://github.com/earendil-works/pi/issues/13094) | 建议复用 todo、questionnaire 与 subagent 扩展，替代自行维护的计划状态和执行逻辑，减少命令冲突、计划丢失及上下文膨胀。 | 3 条评论，为展示样本中最高；作者另拆出 4 个聚焦子议题。 |
| [#13125 开放最小 MCP 宿主集成接口](https://github.com/earendil-works/pi/issues/13125) | 希望 SDK 宿主复用现有 MCP 连接接入 MCP Apps，并获得工具调用身份及宿主侧 `_meta`。反映 Pi 被嵌入其他产品时的集成需求。 | 1 条评论；提出了较明确的能力边界。 |
| [#13130 clone/fork 保留 prompt cache affinity](https://github.com/earendil-works/pi/issues/13130) | 希望分支会话保持独立身份，同时继承父会话的提示缓存亲和性，重点针对 `openai-codex`。有望改善分支工作流中的缓存利用。 | 2 条评论；作者明确表达自行贡献 PR 的意愿。 |
| [#13113 工具循环与 TUI 热路径优化](https://github.com/earendil-works/pi/issues/13113) | 提议减少 JSON 序列化复制和高频内存分配，覆盖模型工具声明、Agent 循环及渲染。标题报告明显性能提升，但仍应视为提案方测试结果。 | 1 条评论；作者愿意拆为两个 API 兼容的小 PR。 |
| [#13119 新增讯飞 SparkMaaS 支持](https://github.com/earendil-works/pi/issues/13119) | 提议内置 `sparkmaas` provider，支持 `spark-x2.6` 与 `spark-x2.6-4b`，减少用户维护自定义模型配置的负担。 | 2 条评论；作者表达贡献意愿，并主动缩小实现范围。 |

## 3. 重要 PR 进展

以下选取 10 项。**OPEN 表示仍开放；CLOSED 仅表示已关闭，现有数据无法确认是否合并或发布。**

| PR / 状态 | 功能或修复内容 |
|---|---|
| [#13118 工具参数转换使用副本](https://github.com/earendil-works/pi/pull/13118) · **OPEN** | 让 `prepareArguments` 在参数副本上工作，避免 `edit` 等 shim 原地修改模型原始工具调用，进而改变会话记录和后续请求回放。 |
| [#13110 Windows 命令使用独立 Job Object](https://github.com/earendil-works/pi/pull/13110) · **OPEN** | 替代依赖父 PID 遍历的 `taskkill /T`，改善 abort、超时或连接丢失时对子进程的清理，尤其针对 Git Bash 启动器场景。 |
| [#13106 MCP OAuth 限流后的刷新控制](https://github.com/earendil-works/pi/pull/13106) · **CLOSED** | 针对 token 端点返回 429 后重复付出刷新代价的问题，处理限流信息丢失与反复重试，降低工具调用被认证失败拖累的风险。 |
| [#13088 修正会话替换后的 OAuth 行为](https://github.com/earendil-works/pi/pull/13088) · **CLOSED** | 修复 `/login` 后 `/new` 可能产生的虚假刷新超时，并避免会话替换后由 `checkAuth` 触发不合适的刷新。 |
| [#13133 合并注册触发的模型运行时刷新](https://github.com/earendil-works/pi/pull/13133) · **CLOSED** | 将同步批量注册引发的多次完整 model-runtime 刷新合并处理，减少扩展初始化阶段的重复工作。 |
| [#13103 缓存 Windows Shell 查找结果](https://github.com/earendil-works/pi/pull/13103) · **CLOSED** | 在 Shell 文件仍存在时复用已找到的路径，避免每次工具调用重复执行 `where`、`git var` 等查找。提案列出的单次查找开销约为 105–150 ms。 |
| [#13086 Windows 内置密钥库](https://github.com/earendil-works/pi/pull/13086) · **CLOSED** | 以 Windows 用户配置文件的访问控制机制保护密钥，解决此前内置 vault 拒绝在 Windows 保存 API Key、OAuth token、MCP 与 SSH 登录信息的问题。 |
| [#13139 `p4 list --json`](https://github.com/earendil-works/pi/pull/13139) · **OPEN** | 输出本机 Pi 实例的版本化 JSON 对象，供 macOS 应用等宿主列举和切换实例，避免宿主自行推断存储路径及实例识别规则。 |
| [#13135 恢复时保留首次启动配置](https://github.com/earendil-works/pi/pull/13135) · **OPEN** | 处理恢复旧 Pi 时首次启动阶段配置被覆盖的问题，涉及 provider 登录、Radius 登录、SSH 主机及浏览器登录状态的承接。 |
| [#13136 使用恢复密钥找回旧 vault key](https://github.com/earendil-works/pi/pull/13136) · **OPEN** | 基于 #13135，增加恢复密钥相关流程，让恢复后的 Pi 能重新取得旧 vault key，补齐跨机器恢复时的秘密数据访问能力。 |

## 4. 功能需求趋势

### ① SDK 从“可调用”走向“可嵌入、可管理”
开发者希望开放 MCP 连接与元数据接口、补齐 SDK 根入口导出，并允许宿主管理工具生成的临时文件。重点不仅是运行 Agent，还包括**资源生命周期、协议接入和宿主控制权**。  
相关：[#13125](https://github.com/earendil-works/pi/issues/13125)、[#13128](https://github.com/earendil-works/pi/issues/13128)、[#13105](https://github.com/earendil-works/pi/issues/13105)。

### ② 计划执行趋向模块化与子代理隔离
plan-mode 系列提案希望用 todo 保存结构化状态、显式声明 questionnaire 依赖，并通过 subagent 执行步骤。方向是减少脆弱的文本解析，控制主会话上下文增长。  
相关：[#13096](https://github.com/earendil-works/pi/issues/13096)、[#13097](https://github.com/earendil-works/pi/issues/13097)、[#13098](https://github.com/earendil-works/pi/issues/13098)。

### ③ 多模型支持开始强调切换语义与缓存效率
除了新增 provider，需求还覆盖分支会话缓存、跨模型 thinking 转换、恢复会话时的模型选择，以及兼容代理下的错误信息准确性。  
相关：[#13119](https://github.com/earendil-works/pi/issues/13119)、[#13130](https://github.com/earendil-works/pi/issues/13130)、[#13134](https://github.com/earendil-works/pi/issues/13134)、[#13127](https://github.com/earendil-works/pi/issues/13127)。

### ④ 性能优化关注日常交互中的累积成本
诉求集中在工具循环分配、渲染、缓存命中和异常退出后的启动等待，而不只是模型推理速度。  
相关：[#13113](https://github.com/earendil-works/pi/issues/13113)、[#13087](https://github.com/earendil-works/pi/issues/13087)。

### ⑤ 本地配置与终端能力继续细化
社区提出机器本地配置覆盖、Windows 输入模式兼容及多视口终端渲染需求，反映跨机器、跨终端使用场景正在变复杂。  
相关：[#13104](https://github.com/earendil-works/pi/issues/13104)、[#13115](https://github.com/earendil-works/pi/issues/13115)、[#13124](https://github.com/earendil-works/pi/issues/13124)。

## 5. 开发者关注点

- **优先消除“静默成功、实际错误”。** MCP 调错服务器、`edit` 错误插入仍报告成功、Bash 非零退出未清晰反馈，都会削弱自动化工作流的可信度。  
  相关：[#13108](https://github.com/earendil-works/pi/issues/13108)、[#13131](https://github.com/earendil-works/pi/issues/13131)、[#13077](https://github.com/earendil-works/pi/issues/13077)。

- **让生命周期操作符合直觉。** 停止后不应因队列自动重启；恢复会话应明确如何处理模型；切换计划模式不应无提示丢弃执行状态。  
  相关：[#13138](https://github.com/earendil-works/pi/issues/13138)、[#13134](https://github.com/earendil-works/pi/issues/13134)、[#13095](https://github.com/earendil-works/pi/issues/13095)。

- **减少文档与实际行为之间的落差。** 已记录的 `./` 资源过滤写法可能禁用全部资源，沙箱缺失常见计时器 API，动态工具注册后 `ALL_TOOLS` 又可能滞后；这些边界需要更明确的契约或诊断信息。  
  相关：[#13140](https://github.com/earendil-works/pi/issues/13140)、[#13099](https://github.com/earendil-works/pi/issues/13099)、[#13114](https://github.com/earendil-works/pi/issues/13114)。

**分析结论：** 今日最值得跟踪的不是单一新增功能，而是工具执行、协议转换和会话生命周期的可预测性。对 SDK 宿主和生产自动化用户而言，建议优先关注上述可靠性问题的后续修复与实际发布状态。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**2026-12-14｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 基于所提供的过去 24 小时数据整理。Release 正文存在截断，PR 评论数缺失；下文不将“已关闭”视为“已修复或已合并”，也不据此推断 PR 热度。

## 1. 今日速览

Qwen Code 发布 **CLI v0.30.0、Desktop v0.30.0 和 TypeScript SDK v0.1.52**，已知更新包括 Web Shell 按需生成会话标题、Hooks 单项持久禁用。与此同时，社区重点反馈模型切换与会话隔离、MCP 权限及资源发现问题，其中 Desktop 0.30.0 的非默认模型建会话失败已有修复 PR，但仍待合并。开发侧则集中推进 Daemon 多会话性能优化，以及 Web Shell 连接稳定性与 CI 测试治理。  
相关链接：[版本发布](https://github.com/QwenLM/qwen-code/releases) · [会话创建修复](https://github.com/QwenLM/qwen-code/pull/20512) · [Daemon 性能优化](https://github.com/QwenLM/qwen-code/pull/20500)

## 2. 版本发布

| 版本 | 已知更新与注意事项 |
|---|---|
| [CLI v0.30.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.0) | Web Shell 侧边栏重命名新增 **AI 标题生成按钮**：按需生成草稿供审核，不覆盖已有标题；Hooks 支持逐项持久禁用。其余说明被截断，无法完整归纳。 |
| [TypeScript SDK v0.1.52](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.52) | 发布说明顶部标注捆绑 CLI **0.30.0**，但后文重复出现 **0.29.10** 等版本段落，信息不一致；升级时应核对实际包内容。 |
| [Desktop v0.30.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.0) | 可见说明包含 Web Shell smoke 启动重试及测试断言调整；完整功能清单未展示。该版本已有非默认模型创建工作区会话失败的用户反馈，见下文。 |

## 3. 社区热点 Issues：10 项重点关注

以下按影响范围、严重程度与行动价值筛选，而非单纯按评论量排序。所选条目均为 **0 👍**，暂不能将少量评论解读为广泛共识。

| Issue | 为什么重要 | 社区反应与当前状态 |
|---|---|---|
| **[非默认模型无法创建工作区会话 #20504](https://github.com/QwenLM/qwen-code/issues/20504)** | **P1**。Desktop 0.30.0 中直接阻断核心建会话流程，报错涉及 `modelServiceId` 的适用范围。 | **3 条评论，开放**；已有修复 [PR #20512](https://github.com/QwenLM/qwen-code/pull/20512)，尚未合并。 |
| **[MCP 与 Agent 权限边界问题 #20413](https://github.com/QwenLM/qwen-code/issues/20413)** | **P1 安全问题**。报告涉及扩展 MCP `trust: true` 跳过确认、Agent deny 规则大小写敏感，以及项目 Agent 文件影响用户工具限制。 | **2 条评论，开放**；报告环境为 **0.28.0**，尚不能据此断言 0.30.0 同样受影响。 |
| **[ACP 切换模型污染全局配置 #20439](https://github.com/QwenLM/qwen-code/issues/20439)** | **P2**。会话级 `session/set_model` 被报告会写入全局 `~/.qwen/settings.json`，使后续独立会话继承变更，破坏隔离预期。 | **4 条评论，开放**；是本次选取的用户功能问题中讨论较多的一项。 |
| **[MCP prompts/resources 分页未遍历 #20416](https://github.com/QwenLM/qwen-code/issues/20416)** | **P2**。协商 2025 协议的分页服务器只发现第一页资源，可能造成能力“静默缺失”。 | **3 条评论，开放**；报告已定位到客户端列表请求与分页处理路径。 |
| **[带方括号路径的 Git diff 显示错误文件补丁 #20436](https://github.com/QwenLM/qwen-code/issues/20436)** | **P2**。`app/[user]/page.tsx` 等动态路由路径可能显示其他文件的补丁，影响代码审查可信度。 | **2 条评论，开放**；报告提供了具体目录模式与复现场景。 |
| **[扩展声明写入失败后未恢复原绑定 #20501](https://github.com/QwenLM/qwen-code/issues/20501)** | **P2**。升级扩展时若声明保存失败，可能丢失原工作区版本选择及 skill overrides，属于失败回滚一致性问题。 | **2 条评论，开放**；已有对应 [PR #20506](https://github.com/QwenLM/qwen-code/pull/20506)。 |
| **[Runtime Broker 将可重试 503 转成 500 #20422](https://github.com/QwenLM/qwen-code/issues/20422)** | **P3**。`tenant_guard_contended` 被压平成内部错误，可能使客户端无法正确识别竞争状态并重试。 | **3 条评论，开放**；报告称已在 main 验证，并定位至 HTTP 协议适配层。 |
| **[Web Shell 侧边栏拖拽 smoke 不稳定 #20469](https://github.com/QwenLM/qwen-code/issues/20469)** | **P2**。涉及拖拽排序、折叠恢复和“Show more”等复合流程，影响 CI 信号质量。 | **3 条评论，开放**；机器人要求先通过同提交重跑区分随机失败与真实缺陷，相关拆分测试见 [PR #20503](https://github.com/QwenLM/qwen-code/pull/20503)。 |
| **[TypeScript 文件大小门禁阻塞 CI #20442](https://github.com/QwenLM/qwen-code/issues/20442)** | **P2**。`daemon/types.ts` 为 6854 行，超出 6846 行基线，报告称导致完整检查配置下的三个必需检查失败。 | **3 条评论，已关闭**；仅凭状态无法确认具体处置方式，体现出本地检查前移的需求。 |
| **[新增讯飞 SparkMaaS 一级预设提案 #20448](https://github.com/QwenLM/qwen-code/issues/20448)** | 请求在第三方提供商选择器中支持 `spark-x2.6`、`spark-x2.6-4b`，降低配置成本。 | **2 条评论，开放、待讨论**；提议者希望先确认准入条件和范围，再提交 PR，尚非已承诺支持。 |

## 4. 重要 PR 进展：10 项值得跟踪

**以下 10 项均处于开放状态，不能视为已随 v0.30.0 发布。**

| PR | 功能或修复内容 |
|---|---|
| **[允许非默认模型创建工作区会话 #20512](https://github.com/QwenLM/qwen-code/pull/20512)** | 修复 #20504 中的 `modelServiceId` 参数适用范围错误，恢复相关 Web Shell 建会话流程。 |
| **[多路复用失败时回退到单会话 SSE #20509](https://github.com/QwenLM/qwen-code/pull/20509)** | 网络或 CORS 错误阻断多路复用连接时，允许 SDK 尝试单会话 SSE；清理订阅时的网络错误不再中断回退。 |
| **[加固图片代理连接目标 #20508](https://github.com/QwenLM/qwen-code/pull/20508)** | 将实际连接固定到已验证地址，收紧 DNS rebinding 窗口，并把代理挂载到 Managed gateway。 |
| **[直接展示模型列表并后台刷新 #20507](https://github.com/QwenLM/qwen-code/pull/20507)** | 桌面与移动端模型选择器直接进入列表；超过八个不同模型时提供搜索，并展示当前模型和不可用状态。 |
| **[扩展声明失败时恢复工作区绑定 #20506](https://github.com/QwenLM/qwen-code/pull/20506)** | CLI 与 Serve 在保存扩展声明失败后，恢复先前本地版本及工作区 skill 设置，对应 #20501。 |
| **[缓存 ACP 会话启动上下文、休眠空闲会话 #20500](https://github.com/QwenLM/qwen-code/pull/20500)** | 通过缓存工作区 Git 快照等方式降低会话创建开销，并减少空闲子进程的内存驻留；摘要未提供量化收益。 |
| **[扩展持久化扫描 worker 与有界线程池 #20498](https://github.com/QwenLM/qwen-code/pull/20498)** | 将更多高频原生扫描操作交给持久 worker，使用共享有界线程池替代逐请求创建系统线程。 |
| **[并行恢复续跑与永久失败熔断 #20497](https://github.com/QwenLM/qwen-code/pull/20497)** | 对重启后的多会话恢复续跑采用有界并发，并加入永久失败熔断、去重 turn-hook 扫描。 |
| **[从内存提供活动会话时间线 #20494](https://github.com/QwenLM/qwen-code/pull/20494)** | 减少长期运行、多工作区 Daemon 在会话目录列举和刷新时的磁盘读取放大，并保留受监视目录缓存。 |
| **[Hooks 事件支持 `terminalSequence` #20493](https://github.com/QwenLM/qwen-code/pull/20493)** | 允许具有同步输出的 Hook 返回终端序列，由已注册前端接收；交互终端仍按已有允许列表检查。 |

## 5. 功能需求趋势

- **模型集成从“能调用”转向“可管理、可展示”。** SparkMaaS 预设提案关注开箱即用；ACP 客户端则希望获取订阅模型 `consume_rate` 元数据，用于消费信息展示。  
  链接：[提供商预设 #20448](https://github.com/QwenLM/qwen-code/issues/20448) · [消费倍率元数据 #20426](https://github.com/QwenLM/qwen-code/issues/20426)

- **跨平台体验与真实环境验证更受关注。** Hooks 需要覆盖 PowerShell、cmd、macOS bash 3.2 的原生执行验证；Web Shell 移动布局还需要真实 iPhone Safari / iOS PWA 人工检查。  
  链接：[Hooks 跨 Shell 测试 #20382](https://github.com/QwenLM/qwen-code/issues/20382) · [iOS 真机验证 #20348](https://github.com/QwenLM/qwen-code/issues/20348)

- **性能诉求也覆盖开发流水线成本。** 社区提出在 Managed Agent 不同 loop 模式验证中共享一次 CLI 构建，避免重复构建消耗 runner 时间。  
  链接：[共享 CLI 构建 #20502](https://github.com/QwenLM/qwen-code/issues/20502)

- **集成完整性与权限可控性优先于单纯增加工具数量。** MCP 分页遗漏和扩展权限报告表明，资源发现完整、审批行为可预测，是工具生态继续扩张的前提。  
  链接：[MCP 分页 #20416](https://github.com/QwenLM/qwen-code/issues/20416) · [权限边界 #20413](https://github.com/QwenLM/qwen-code/issues/20413)

## 6. 开发者关注点

1. **会话级操作不应产生隐式全局副作用。** 模型切换污染配置、扩展失败未回滚，都指向配置作用域和事务边界不清晰的问题。  
   [#20439](https://github.com/QwenLM/qwen-code/issues/20439) · [#20501](https://github.com/QwenLM/qwen-code/issues/20501)

2. **审查与自动化结果必须可信。** 错误文件 diff 会误导人工判断；权限规则与审批行为不一致则会削弱用户对 Agent 执行边界的信任。  
   [#20436](https://github.com/QwenLM/qwen-code/issues/20436) · [#20413](https://github.com/QwenLM/qwen-code/issues/20413)

3. **CI 需要区分真实回归、随机失败与规则阻塞。** 侧边栏 smoke、Daemon housekeeping 测试及文件大小门禁同时出现问题，说明测试确定性和检查前移仍是工程重点。  
   [#20469](https://github.com/QwenLM/qwen-code/issues/20469) · [#20352](https://github.com/QwenLM/qwen-code/issues/20352) · [#20442](https://github.com/QwenLM/qwen-code/issues/20442)

4. **多会话运行需要清晰的降级与重试语义。** 后端应保留可重试错误，前端连接失败应有回退路径，而不是直接终止用户流程。  
   [错误码保留 #20422](https://github.com/QwenLM/qwen-code/issues/20422) · [SSE 回退 #20509](https://github.com/QwenLM/qwen-code/pull/20509)

**今日建议：** Desktop 用户升级后优先验证“非默认模型＋工作区新会话”；ACP 集成方检查模型切换是否改写全局配置；使用扩展 MCP 的团队应持续跟踪权限问题的验证与修复结论。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-14**

> **数据说明：**本次数据标注来源为 `Hmbown/DeepSeek-TUI`，但条目链接均指向 `codewhale-hq/Codewhale`，以下按条目所示仓库生成链接，归属仍需核实。数据仅包含 3 条 Issue、6 条 PR，因此全部列出，不补足至 10 条；其中 #7795 的更新时间为 12 月 13 日，与“过去 24 小时”口径可能存在偏差。

## 1. 今日速览

今日重点是**工具权限与阻断策略的一致性**：开发者提交了子会话继承父级工具限制、ACP 调用执行阻断 Hook 等修复，但相关 PR 均仍开放，尚不能视为已交付。简体中文文档同步推进 19 页更新与系统性重建；同时，夜间安全扫描因凭据权限不足未能读取告警，**告警数量未知，而非零**。

## 2. 社区热点 Issues

本次提供的 3 条 Issue 均为开放状态，评论数与点赞数均为 0，暂未显示广泛讨论或投票热度。

### ① 工具限制在子智能体、Shell 与 ACP 路径中不一致
**[#7795 · Bug 报告](https://github.com/codewhale-hq/Codewhale/issues/7795)**

- **问题：**报告指出，部分禁用工具或阻断调用的配置在主路径生效，但未覆盖其他执行路径。
- **为什么重要：**这涉及权限控制能否跨执行入口保持一致，直接影响开发者对自动化操作边界的信任。
- **社区反应：**暂无评论或点赞；从修复内容看，PR #7799、#7801 正在覆盖其中的相关问题，但是否完整解决仍需验证。

### ② 简体中文文档需要系统性重建
**[#7802 · 中文文档重建跟踪](https://github.com/codewhale-hq/Codewhale/issues/7802)**

- **问题：**`docs/zh_hans/` 存在版本漂移、术语不统一和可读性不足，提出不再依赖零散修补。
- **为什么重要：**文档与当前产品行为不一致，会增加配置、使用与排障成本；该议题关注的是持续维护机制，而不只是翻译覆盖率。
- **社区反应：**Issue 暂无互动；相关 PR #7800 的描述记录了中文维护者的审阅意见及术语调整。

### ③ 安全扫描因权限不足失去告警可见性
**[#7798 · 夜间安全扫描](https://github.com/codewhale-hq/Codewhale/issues/7798)**

- **问题：**未配置 `GITHUB_CODEWHALE_SECURITY_PAT`，默认凭据无法读取两类告警源。
- **为什么重要：**此次扫描不能支持“没有安全告警”的结论，需先恢复可观测性。
- **社区反应：**由机器人提交，暂无评论或点赞；摘要明确未关闭告警、未修改代码，也未创建 PR。

## 3. 重要 PR 进展

以下共 6 条。PR 评论字段均为 `undefined`，无法据此判断讨论活跃度。

| PR | 状态 | 功能或修复内容 | 开发者价值 |
|---|---|---|---|
| [#7799：子会话继承父级工具控制](https://github.com/codewhale-hq/Codewhale/pull/7799) | OPEN | 子会话继承父级功能及工具限制；禁用 `write` 或 `write_file` 时同步移除两个别名；`shell_tool = false` 同时约束父子会话的 Shell 注册与执行。 | 减少通过子会话或工具别名绕过限制的路径。 |
| [#7801：ACP 调用执行阻断 Hook](https://github.com/codewhale-hq/Codewhale/pull/7801) | OPEN | 为 ACP turn 接入工作区绑定的 Hook 执行器，使 `tool_call_before` 可在文件变更前拒绝调用；保留既有部分场景的 Hook 抑制行为。 | 补齐 ACP 执行入口的策略控制，不扩大既有生命周期行为范围。 |
| [#7804：Windows 只读插件快照清理](https://github.com/codewhale-hq/Codewhale/pull/7804) | OPEN | 处理淘汰内置插件快照时，因只读属性与受限 ACL 导致的 `EPERM: operation not permitted, unlink`。 | 改善 Windows 插件快照生命周期管理的可靠性。 |
| [#7800：更新 19 页简体中文文档](https://github.com/codewhale-hq/Codewhale/pull/7800) | OPEN | 补充桌面应用内容、同步文档，并根据审阅统一“智能体、提供商、工作流、运行时”等术语。 | 降低中文用户理解成本；体现 AI 初稿配合人工语言审阅的协作方式。 |
| [#7797：避免工具建议自我引用](https://github.com/codewhale-hq/Codewhale/pull/7797) | OPEN | 模糊工具名建议排除不区分大小写的精确匹配，避免把已被调度策略阻止的工具再次推荐给模型。 | 改善错误诊断，减少无效恢复尝试。 |
| [#7796：恢复 Windows 必需测试检查名称](https://github.com/codewhale-hq/Codewhale/pull/7796) | CLOSED | 输出分支保护要求的精确检查名 `Test (windows-latest)`，聚合现有分片测试；失败、取消或跳过均不能通过门禁。 | 对齐 CI 与分支保护规则。**数据仅标记已关闭，不能据此确认已合并。** |

## 4. 功能需求趋势

样本较小，以下是当前议题方向，不代表长期热度排名。

- **跨执行路径的权限一致性。**工具禁用、Shell 开关和阻断 Hook 应覆盖主会话、子智能体及 ACP，而不是只在单一路径有效。  
  参考：[Issue #7795](https://github.com/codewhale-hq/Codewhale/issues/7795)

- **中文文档从“有翻译”转向“可持续维护”。**重点是版本同步、统一术语和自然表达，而非单纯增加页面数量。  
  参考：[Issue #7802](https://github.com/codewhale-hq/Codewhale/issues/7802)

- **安全自动化需要明确区分“无告警”与“无法读取”。**凭据配置与扫描结果可信度成为维护关注点。  
  参考：[Issue #7798](https://github.com/codewhale-hq/Codewhale/issues/7798)

本批 Issues **未体现明确的 IDE 集成、性能优化或新模型支持需求**，不宜外推这些方向的热度。

## 5. 开发者关注点

1. **配置必须可预测。**禁用工具不应因会话层级、工具别名或协议入口不同而失效。  
   [相关 Issue #7795](https://github.com/codewhale-hq/Codewhale/issues/7795)

2. **错误提示应给出有效恢复路径。**将被策略阻止的工具推荐回模型，容易造成重复失败。  
   [相关 PR #7797](https://github.com/codewhale-hq/Codewhale/pull/7797)

3. **Windows 文件权限与 CI 门禁需要专项适配。**只读快照删除与检查名称匹配，是本次两类具体工程痛点。  
   [相关 PR #7804](https://github.com/codewhale-hq/Codewhale/pull/7804) · [相关 PR #7796](https://github.com/codewhale-hq/Codewhale/pull/7796)

4. **AI 辅助文档仍需人工把关。**即使经过 AI 对照检查，术语和中文表达仍需要维护者审阅。  
   [相关 PR #7800](https://github.com/codewhale-hq/Codewhale/pull/7800)

5. **安全检查失败必须显式暴露。**当前应优先恢复告警读取权限，而不是将扫描执行过等同于安全状态已确认。  
   [相关 Issue #7798](https://github.com/codewhale-hq/Codewhale/issues/7798)

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*