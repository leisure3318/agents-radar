# AI CLI 工具社区动态日报 2026-12-10

> 生成时间: 2026-12-10 10:11 UTC | 覆盖工具: 9 个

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
**日期：2026-12-10｜依据所提供的过去 24 小时社区快照**

> **口径说明：**以下区分已发布能力、用户故障报告和开发中提案；Issue 关闭不代表修复已发布，PR 的 CLOSED 状态不代表已合并。各仓库数据覆盖程度不同，不能直接以原始数量衡量产品质量或用户规模。

## 1. 生态全景

AI CLI 正从“终端里的模型对话”向**跨端、可恢复、可编排的 Agent 工作环境**演进，会话管理、worktree、插件、MCP 和项目看板成为共同建设方向。社区需求的重心正在从“增加模型和工具”转向“长任务能否稳定完成”，突出问题包括认证续期、执行状态、断线恢复、上下文一致性与数据持久化。技术路线出现分化：部分工具强化云端与宿主集成，部分推进 Rust 客户端或原生加速，另一些侧重多供应商接入和扩展 API。安全与成本治理也开始深入产品设计，覆盖配置隔离、沙箱策略、凭据边界、配额解释和交付产物验证。

## 2. 各工具活跃度对比

**“更新数”不等于当天新建数；未提供总量的仓库仅列已知样本，不补推总数。**

| 工具 | Issues 更新数 | PR 更新数 | Release 情况 | 当日主要信号 |
|---|---:|---:|---|---|
| **Claude Code** | **50**，提供 30 条 | **1** | **1 个**：v2.1.341 | 动态认证请求头、配置隔离、Projects 与跨端体验 |
| **OpenAI Codex** | **50**，提供 30 条 | **50**，提供 20 条 | **7 个 Alpha**；最新列出 0.177.0-alpha.6 | 容量报错聚集；TUI/云端衔接、Windows 与额度透明度 |
| **Gemini CLI** | **8** | **12**，精选 10 条 | **1 个 nightly**：v0.75.0 | Hook 可靠性、路径处理、IDE 上下文、安全边界 |
| **GitHub Copilot CLI** | **7** | **0** | **3 个**：v1.0.124、v1.0.125-0/-1 | 会话脚本化、沙箱可见性、语音输入 |
| **Kimi Code CLI** | **0** | **0** | 无 | 本窗口无活动，不能据此判断长期活跃度 |
| **OpenCode** | 总量未提供；精选 **10 条** | 总量未提供；精选 **10 条** | **3 个**：v2.5.1、Rust native preview.4/.5 | 桌面性能、Rust 客户端、状态同步与 MCP |
| **Pi** | **19** | **5** | **1 个**：v1.9.0 | Google AI Ultra 接入、扩展编排、重试与渲染性能 |
| **Qwen Code** | 总量未提供；精选 **10 条** | 总量未提供；精选 **10 条** | **3 个**：稳定版、nightly、TypeScript SDK | Hosted Harness 吞吐、会话加载、协议与恢复能力 |
| **DeepSeek TUI／Codewhale** | 总量未提供；精选 **10 条技术议题** | **4** | **1 个**：v0.10.5 | Agent 工作台、会话恢复、发布验证、订阅接入规划 |

**来源注意：**Pi 条目实际链接指向 `earendil-works/pi`；DeepSeek TUI 条目指向 `codewhale-hq/Codewhale`。相关结论按实际条目归属分析，不推断仓库迁移关系。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具与具体诉求 | 横向判断 |
|---|---|---|
| **长任务与会话恢复** | Claude：压缩与命名行为；Codex：云端成果、恢复、worktree 清理；OpenCode：断线、会话中断与持久化；Pi：令牌刷新、重试、队列；Qwen：恢复阻塞、流停滞判断；Codewhale：恢复工具卡片 | 竞争重点正在转向“失败后能否继续”，而非仅看首次执行成功率 |
| **跨端与状态一致性** | Claude：Remote Control 与 Desktop；Codex：TUI、Cloud、移动端；OpenCode：模型与身份状态同步；Qwen：Web Shell、移动端与 Workflow 状态；Copilot：本地/远程会话列表 | 多入口共享服务不等于体验一致，状态同步成为独立工程问题 |
| **MCP、插件与 Hook 可靠性** | Claude：本地 MCP、插件上下文、权限 Hook；Codex：MCP 可观测性；Gemini：Hook 超时与队列事件；Copilot：WorkIQ 登录、插件更新；OpenCode：OAuth 续期与混合资源读取；Pi：扩展队列控制 | 需求已从“能连接”升级为“完整、可诊断、可长期运行” |
| **配置与权限边界可信** | Claude：`--bare` 隔离报告；Codex：禁用 WebSocket 后仍连接；OpenCode：禁用模型仍被选中、插件权限时序；Copilot：授权交互、沙箱策略；Gemini/Qwen：环境与工作区隔离 | 声明配置与实际行为一致，是企业部署和自建网关的基础要求 |
| **资源、成本与性能治理** | Codex：容量与配额解释；Claude：额度可见性；Pi：缓存、图片字节与流式渲染；Qwen：主线程、数据库、扫描和缓存；OpenCode：标签性能与存储清理 | 应同时管理 token、内存、CPU、磁盘和服务预算，不能只优化模型调用 |
| **跨平台执行可靠性** | Claude：PowerShell 更新路径；Codex：Windows 沙箱与安装资源；Gemini：路径引用与 POSIX 语义；Copilot：Windows 原生程序、macOS 命令状态；OpenCode：Windows 更新和 WSL 路径；Codewhale：原生平台验证 | 操作系统边界仍是 Agent 工作流落地的高频风险区 |

## 4. 差异化定位分析

以下为**基于当日功能与议题推断的侧重**，不等同于厂商完整定位。

| 工具 | 功能侧重与技术路线 | 更匹配的用户／场景 |
|---|---|---|
| **Claude Code** | 强化项目、远程会话、插件和团队使用；新增动态网关认证能力 | 已深度使用 Claude、需要团队治理与跨端工作的开发者 |
| **OpenAI Codex** | TUI、桌面与云端能力衔接；子代理、连接器、托管网关和额度接口同步建设 | 希望统一本地与云端 Agent 工作流的团队、宿主集成开发者 |
| **Gemini CLI** | 偏重 CLI 基础工程、VS Code 上下文、Hook 与跨平台文件语义 | 重视终端自动化、IDE 联动和脚本扩展的开发者 |
| **GitHub Copilot CLI** | 会话管理命令化、企业身份集成、沙箱策略可见性与语音交互 | 已采用 GitHub/Copilot 体系、需要终端执行与企业集成的团队 |
| **Kimi Code CLI** | 当日无数据，无法判断近期路线变化 | 需结合更长周期数据评估 |
| **OpenCode** | 多客户端共享服务端；桌面优化与 **Rust 原生终端客户端**并行推进，多提供商适配议题明显 | 需要客户端选择、自定义提供商或本地模型的开发者 |
| **Pi** | 多供应商/订阅接入与扩展 API；强调上下文、队列和交互编排 | 希望自行定制 Agent 行为、扩展工作流的高级用户 |
| **Qwen Code** | Hosted Harness、event-bus kernel、Web Shell、SDK 与原生加速协同建设 | 托管 Agent、嵌入式产品和高并发宿主开发者 |
| **Codewhale** | Agent Board、Plan 产物、Fleet、worktree 与命名沙箱，向项目级工作台扩展 | 需要组织多任务、审查计划和管理项目工作状态的开发者 |

**关键区别：**选型不应只比较模型能力，还应比较工具主要优化的是**个人交互、跨端协作、开放扩展，还是托管运行基础设施**。

## 5. 社区热度与成熟度

### 活跃度：Codex 的已知开发更新量最突出
- 在提供明确总量的仓库中，**Codex 为 50 条 Issue、50 条 PR 更新**，开发更新量最突出；7 个 Alpha 也显示密集预发布节奏。
- **Claude Code 同样有 50 条 Issue 更新**，但仅 1 条 PR 更新。两者仓库承载方式可能不同，不能据此推断工程投入差距。
- Gemini CLI 为 **8 条 Issue、12 条 PR**；Pi 为 **19 条 Issue、5 条 PR**。OpenCode、Qwen Code 均有至少 10 条精选 PR，但缺少总量，不宜强行排名。

### 热度：多数议题仍是早期信号
样本中的单条讨论规模普遍不大：Codex 与 Qwen 的最高展示评论数为 **6**，OpenCode 为 **5**，Claude 为 **4**。Codex 的容量不足存在多条独立报告，比单一投诉更值得优先排查，但仍不足以确认影响范围或根因。Codewhale 的技术议题均为 **0 评论、0 点赞**，更多体现工程计划，而非广泛用户讨论。

### 成熟度：不能按版本号或关闭数量排序
- **快速实验明显：**Codex Alpha、Gemini nightly、OpenCode Rust preview 均需与稳定交付区别看待。
- **运行基础设施深化：**Qwen 已给出明确负载目标——从报告基线每秒 **3 个冷 Turn**迈向持续 **4 个**；这是可量化目标，不是已实现收益。
- **交付治理增强：**Codewhale 关注精确 SHA、最终 npm 包执行和原生平台验证，说明成熟度建设开始覆盖完整发布链路。
- Pi 全部条目关闭、部分工具 PR 为 CLOSED，都不能作为“问题已清零”的证据。

## 6. 值得关注的趋势信号

### ① 可靠完成任务，比增加功能更能形成长期价值
跨工具反复出现的不是缺少按钮，而是会话中断、工具状态不结束、认证失效和恢复不完整。  
**开发者参考：**将任务完成率、恢复成功率、人工接管次数和状态完整性纳入选型指标，不只测生成速度。

### ② 订阅型模型接入正在扩展，但认证与计费复杂度同步上升
Pi 已发布 Google AI Ultra 登录，Codewhale 则在规划对应认证、传输与配额隔离。二者交付阶段不同，但都表明第三方 Agent 的接入路径不再仅限 API Key。  
**开发者参考：**分别核查订阅配额、付费 API、授权撤销、服务条款和凭据使用边界，避免把“能登录”当作“可安全生产使用”。

### ③ Agent 正变成可嵌入的运行基础设施
Qwen 的宿主接口与交付物需求、Codex 的轮次元数据与宿主审批控制、Pi 的扩展上下文和队列 API，都指向更完整的编排能力。  
**开发者参考：**平台集成优先考察事件协议、幂等与恢复语义、权限控制、产物引用，而非仅看 CLI 命令是否丰富。

### ④ 性能瓶颈正在从模型侧扩散到本地与服务端
Qwen 的主线程和数据库瓶颈、Pi 的流式 Markdown 解析、OpenCode 的标签计算说明：模型输出更快后，客户端和基础设施可能成为限制因素。  
**开发者参考：**用大型 transcript、多会话、多 worktree、持续流式输出和多模态数据做压力测试，避免只测短对话。

### ⑤ 错误语义与可观测性正在成为产品能力
容量不足不等于额度耗尽；保存投影延迟不等于文件丢失；工具卡片缺失也不一定意味着底层记录消失。多款工具的反馈显示，错误分类不准确会放大排障成本。  
**开发者参考：**要求工具提供可关联请求标识、分层错误类型、认证阶段、资源用量和恢复路径；对写入或有副作用的操作，避免无条件自动重试。

---

**结论：**当前生态最重要的分水岭，不是谁发布更频繁，而是谁能把模型调用组织成**状态可信、权限清晰、失败可恢复、成本可解释的持续开发流程**。技术决策者应按真实工作负载验证，并追踪“报告 → 修复 → 合并 → 发布 → 回归验证”的完整链路，而不是依据 Issue 关闭状态或发布数量判断成熟度。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-10｜基于所提供的 PR 与 Issues 样本**

> **数据说明：**所有 PR 的评论数均为 `undefined`、👍 均为 0，因此无法验证“按评论数排序”的热度排名，也无法识别“评论活跃”的待合并 PR。下文结合关联 Issue 的互动、问题影响范围及更新时间，给出**重点关注清单，而非严格热度榜**。所列 PR 均显示为 **OPEN**，没有已合并或 Draft 的明确信息。

## 1. 热门 Skills 排行：7 个重点关注项

| Skill / PR | 功能与改进 | 社区关注焦点 | 当前状态 |
|---|---|---|---|
| **1. skill-creator** · [PR #1298](https://github.com/anthropics/skills/pull/1298) | 隔离触发评估，处理 Windows 与运行时故障 | **评估结果是否可信**是最明确的技术热点：用户反馈零触发率、并行评估误判，分别见 [#556：13 评论、7 👍](https://github.com/anthropics/skills/issues/556)、[#1352：6 评论、3 👍](https://github.com/anthropics/skills/issues/1352)。该 PR 面向相关故障，但不能据此认定覆盖全部问题。 | **OPEN**；9 月 16 日更新 |
| **2. webapp-testing** · [PR #1980](https://github.com/anthropics/skills/pull/1980) | 调整测试服务器启动方式，避免使用 `shell=True` | **自动化执行的安全边界**：PR 指出，未经净化的用户或 Agent 命令传入 shell 可能引入命令注入风险。 | **OPEN**；11 月 1 日更新 |
| **3. docx** · [PR #1792](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时报错，并验证输出文件是否仍含修订标记 | **不能把“工具运行结束”当作“文档处理成功”**。重点从生成能力转向结果校验与失败可见性。 | **OPEN**；11 月 1 日更新 |
| **4. mcp-builder** · [PR #1742](https://github.com/anthropics/skills/pull/1742) | 适配 MCP ≥2 的客户端导入名称及自定义 HTTP 请求头配置 | **依赖升级兼容性**：避免官方示例因 SDK 接口变化而失效。摘要明确关联 [Issue #1668](https://github.com/anthropics/skills/issues/1668)。 | **OPEN**；10 月 8 日更新 |
| **5. notion-spec-to-implementation 等** · [PR #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品/技术规格拆成实施任务、验收标准及进度跟踪；同一 PR 还提交简历审计 Skill | **从需求文档到可执行工作流**，比单次内容生成更接近团队交付场景。现有摘要主要支持分析 Notion Skill。 | **OPEN**；10 月 15 日更新 |
| **6. delivery-verification** · [PR #1423](https://github.com/anthropics/skills/pull/1423) | 定义会话结束质量门禁及双向 JSONL 日志规范 | **交付前验证与审计**：相关三阶段质量门禁提案 [#1385](https://github.com/anthropics/skills/issues/1385) 有 8 条评论。注意：该 Skill 提供规范，**不是现成门禁实现**。 | **OPEN**；12 月 9 日更新 |
| **7. md2video-audio** · [PR #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 转换为幻灯片、配音及 MP4 视频 | **内容生产链自动化**值得关注；但“零成本”“专业级”等属于作者描述，数据未提供效果验证或讨论热度。 | **OPEN**；9 月 15 日更新 |

## 2. 社区需求趋势

### ① 安全治理与来源可信：讨论最集中的议题
[Issue #492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论**显著领先，报告社区 Skill 使用 `anthropic/` 命名空间可能造成官方身份混淆。结合 [eval-viewer XSS 报告 #1394](https://github.com/anthropics/skills/issues/1394)，需求指向 **来源标识、权限边界、审计与治理类 Skill**。这首先是生态治理诉求，不能只靠新增 Skill 解决。

### ② 团队工作流与组织共享：从个人工具走向团队资产
[Issue #228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个 👍**，要求组织内直接共享 Skills，减少下载、转发、重新上传。与 [Notion 实施工作流 PR #1245](https://github.com/anthropics/skills/pull/1245) 结合看，机会在于 **可共享的需求拆解、执行跟踪与验收流程**，同时需要平台分发能力配合。

### ③ 自动评估与质量门禁：不仅要能触发，还要可证明有效
[零触发率问题 #556](https://github.com/anthropics/skills/issues/556)、[并行评估误判 #1352](https://github.com/anthropics/skills/issues/1352) 与 [质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385) 共同体现了对 **触发测试、对抗审查、交付验证**的需求。当前证据更支持“评估与验证”，而不是泛化为“测试代码生成”热潮。

### ④ 长任务记忆与上下文效率：控制 Skills 的使用成本
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**；另有 [claude-api 单次注入约 156k tokens 的报告 #1487](https://github.com/anthropics/skills/issues/1487) 和 [重复安装问题 #189](https://github.com/anthropics/skills/issues/189)。潜在方向包括 **紧凑记忆、按需加载、去重及上下文预算管理**。

### ⑤ 文档与跨平台可靠性：基础体验仍有明显缺口
[xlsx Windows 崩溃报告 #1120](https://github.com/anthropics/skills/issues/1120) 到 **12 月 7 日**仍有更新。结合文档处理修复，用户需要的是 **跨平台可运行、输出可验证、失败能定位**的文档工作流，而不只是增加格式支持。

> **范围提醒：**账号邮箱修改请求 [#1143](https://github.com/anthropics/skills/issues/1143) 虽有 **22 个 👍**，但属于平台账号管理，不宜计入新 Skill 方向。

## 3. 高潜力待合并 Skills / 改进

**无法从现有数据确认哪些 PR“评论活跃”，也不能预测近期合并。**以下按近期更新、需求关联度和改动聚焦程度列出跟踪优先项：

| 待合并 PR | 值得跟踪的原因 | 主要不确定性 |
|---|---|---|
| **[delivery-verification #1423](https://github.com/anthropics/skills/pull/1423)** | 12 月 9 日更新；有相关质量门禁 Issue 讨论支撑，是新增 Skill 中较强的持续推进信号。 | 交付物是规范，采用方仍需实现门禁。 |
| **[pptx 参数校验 #1975](https://github.com/anthropics/skills/pull/1975)** | 12 月 6 日更新；提前拒绝非法 `--cols`，属于范围明确的易用性修复。 | 没有评审或 CI 信息，不能判断合并就绪。 |
| **[skill-creator 打包修复 #1681](https://github.com/anthropics/skills/pull/1681)** | 11 月 19 日更新；修复直接执行打包脚本时的导入失败，改善 Skill 发布链路。 | 属于工具链修复，并非新增 Skill。 |
| **[xlsx 外链检测 #2019](https://github.com/anthropics/skills/pull/2019)** | 11 月 3 日更新；修复工作表级名称、别名间接引用导致的漏检，增强文档风险识别。 | 尚无验证覆盖率及维护者接受信号。 |
| **[skill-creator 评估修复 #1298](https://github.com/anthropics/skills/pull/1298)** | 关联的问题群有较强讨论基础，修复价值高。 | 最近更新停留在 9 月，近期落地信号弱于前几项。 |

## 4. Skills 生态洞察

**社区最集中的诉求，正从“增加更多 Skills”转向“让 Skills 来源可信、触发准确、执行可靠、交付可验证，并能在团队中安全复用”。**——代表信号见 [#492](https://github.com/anthropics/skills/issues/492)、[#556](https://github.com/anthropics/skills/issues/556)、[#228](https://github.com/anthropics/skills/issues/228)。

---

# Claude Code 社区动态日报
**2026-12-10｜数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

> 数据范围：过去 24 小时有 1 个 Release、50 条更新的 Issue（提供了其中 30 条）及 1 条更新的 PR。以下分析仅依据所给资料；Issue 中的问题属于用户报告，不等同于已获官方确认。

## 1. 今日速览

Claude Code 发布 **v2.1.341**，新增面向短期令牌网关的 `customHeadersHelper`，但当天已有用户报告其在 `--bare` 模式下的执行与环境继承行为存在疑问，值得优先核验。社区反馈主要集中在 **Projects 新界面的工作流变化、跨端工具连接及会话行为一致性**；模型质量与安全拦截也有报告，但目前互动量较低，尚不足以判断影响范围。[版本发布](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) · [相关安全报告](https://github.com/anthropics/claude-code/issues/116064)

## 2. 版本发布

### [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

- **新增 `customHeadersHelper`**：通过执行指定命令，为模型请求添加 HTTP 请求头，适用于需要短期有效令牌的网关。
- **修复默认模式异常**：针对托管配置或用户配置顶层设置 `"defaultMode": "default"` 时，会话错误地以 auto 模式启动的问题进行了修复。所给发布说明在后半句截断，无法确认完整的修复后行为描述。

**升级建议：** 使用动态网关认证的团队可关注新能力；依赖 `--bare` 或严格配置隔离的自动化环境，应先验证下述 [#116064](https://github.com/anthropics/claude-code/issues/116064)。

## 3. 社区热点 Issues

以下综合考虑潜在影响、开发工作流相关性和讨论量选取。**10 条均为 OPEN**；当前评论数最高仅 4 条，不宜将这些反馈解读为已形成社区共识。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| **[#116064：`customHeadersHelper` 的隔离行为](https://github.com/anthropics/claude-code/issues/116064)** | 用户报告 v2.1.341 在 `--bare` 下仍执行用户配置中的 helper，并在首轮继承项目配置环境变量。涉及新增认证能力与配置隔离边界，升级前值得重点测试。 | 0 评论；带 `has repro`、`security` 标签，尚无已提供的处置结论。 |
| **[#116045：Team 登录被强制要求 SSO](https://github.com/anthropics/claude-code/issues/116045)** | 用户称 Team 计划未启用 SSO 强制策略，OAuth 登录仍要求 SSO。可能阻断团队成员访问，直接影响企业部署可用性。 | **4 评论，为所展示样本最高**；标记 Linux、认证问题。 |
| **[#116047：Windows Desktop 无法访问本地 MCP](https://github.com/anthropics/claude-code/issues/116047)** | 报告聊天无法连接本地 MCP 服务，且 “Add folder” 入口消失。若可复现，将影响本地工具与项目上下文接入。 | **3 评论**，为样本中讨论较多的问题之一。 |
| **[#116069：PowerShell 自动更新后工具调用失败](https://github.com/anthropics/claude-code/issues/116069)** | 用户报告 Microsoft Store 更新 PowerShell 后，已运行会话仍使用缓存的包路径，导致工具调用失败。凸显长会话与外部工具升级的兼容问题。 | 0 评论、**1 个 👍**；提供了版本及触发条件。 |
| **[#116067：禁用压缩后仍触发 `/compact`](https://github.com/anthropics/claude-code/issues/116067)** | macOS Desktop 用户称长时间闲置后，首条消息执行前仍发生压缩，即使关闭相关选项。关系到上下文保留和配置可信度。 | 0 评论；带 `has repro` 标签。 |
| **[#116066：模型质量下降与反馈入口缺失](https://github.com/anthropics/claude-code/issues/116066)** | 用户报告 Opus 5.5 在相似任务上的表现下降，同时 REPL/code 模式缺少反馈入口。值得关注的是质量问题难以在原工作流内提交，而非据此认定模型整体退化。 | **2 评论**；尚无量化评测或原因结论。 |
| **[#116059：危险命令与硬件损坏报告](https://github.com/anthropics/claude-code/issues/116059)** | 用户声称模型提供的不安全根文件系统命令导致电视主板损坏，并产生 275 美元维修费用。潜在后果严重，但命令与损坏之间的因果关系尚未由所给资料证实。 | **1 评论**；带模型、Bash 相关标签，应按高风险个案审慎跟进。 |
| **[#116056：Projects 新界面影响工作流](https://github.com/anthropics/claude-code/issues/116056)** | 用户称原有菜单式项目组织方式被改变，导致工作受阻，并报告重要内容疑似丢失。说明界面迁移可能影响既有使用习惯与内容可发现性。 | 0 评论；其他独立 Issue 也在反馈 Projects 功能缺口，但不代表此处的内容丢失已获确认。 |
| **[#116065：Remote Control 覆盖显式会话名称](https://github.com/anthropics/claude-code/issues/116065)** | 用户称 v2.1.341 中，AI 生成标题仍会覆盖命令行指定名称，影响后台会话识别与管理。报告还提到旧问题被关闭后仍可复现。 | 0 评论；属于再次提交的持续性问题反馈。 |
| **[#116024：正常消息触发安全拦截](https://github.com/anthropics/claude-code/issues/116024)** | 用户报告同一会话出现 cyber、bio 两类误报。若可复现，将影响正常任务连续性，也反映拦截原因解释与申诉机制的重要性。 | **1 评论**；提供了事件时间及请求标识，便于进一步排查。 |

## 4. 重要 PR 进展

**本次数据仅有 1 条 PR，无法据此列出 10 条；以下为全部可报告进展。**

### [#116004：加强 `scripts/gh.sh` 参数值校验](https://github.com/anthropics/claude-code/pull/116004)
**作者：mhegazy｜状态：OPEN**

主要改动：

- 拒绝以 `-` 开头的参数值；
- 拒绝需要取值却未提供值的选项；
- 要求搜索操作中的 `--comments` 使用数字。

**意义：** 提前发现命令行参数误用，降低参数错位或非法输入引发的脚本执行问题。当前尚未合并；评论数未提供，不能判断评审活跃度。

## 5. 功能需求趋势

### ① Projects 需要补齐成熟工作流能力
在已展示样本中，Projects 相关诉求形成较明显聚集：用户希望保留常规聊天中的差异视图，增加线程分屏，并补齐 Markdown 打印能力。需求重点不是单纯改变界面，而是实现**新旧工作流的能力对齐**。  
相关：[差异视图 #116055](https://github.com/anthropics/claude-code/issues/116055) · [线程分屏 #116054](https://github.com/anthropics/claude-code/issues/116054) · [Markdown 打印 #116030](https://github.com/anthropics/claude-code/issues/116030)

### ② Remote Control 需要更完整的会话生命周期管理
显式命名被覆盖、过期文件夹无法删除，以及 Android 在线状态标记再次消失，指向共同需求：跨端会话应当**可识别、可清理、状态可信**。  
相关：[会话命名 #116065](https://github.com/anthropics/claude-code/issues/116065) · [过期文件夹清理 #116061](https://github.com/anthropics/claude-code/issues/116061) · [Android 状态标记 #116042](https://github.com/anthropics/claude-code/issues/116042，duplicate)

### ③ 插件与权限接口需要传递更完整的上下文
开发者希望 Telegram 插件传递回复、引用上下文，同时让 `PermissionRequest` hook 获得权限决策原因字段，减少集成侧的信息缺失。  
相关：[Telegram 上下文 #116058](https://github.com/anthropics/claude-code/issues/116058) · [权限原因字段 #116048](https://github.com/anthropics/claude-code/issues/116048)

### ④ 团队协作与额度信息需要更透明
反馈包括项目无法与团队共享、外部用户缺少 Contributor 权限，以及希望通过置顶浮窗持续查看额度。方向是降低协作权限和资源限制的使用门槛。  
相关：[团队共享 #116060](https://github.com/anthropics/claude-code/issues/116060) · [外部成员权限 #116052](https://github.com/anthropics/claude-code/issues/116052) · [额度浮窗 #116062](https://github.com/anthropics/claude-code/issues/116062)

## 6. 开发者关注点

- **配置是否真正生效：** `--bare`、关闭自动压缩、显式会话命名均出现行为偏离预期的报告。建议将这些选项纳入升级回归测试，而非仅检查启动是否成功。[#116064](https://github.com/anthropics/claude-code/issues/116064) · [#116067](https://github.com/anthropics/claude-code/issues/116067) · [#116065](https://github.com/anthropics/claude-code/issues/116065)
- **本地工具链能否持续稳定运行：** MCP 连接和 PowerShell 更新问题提示，应覆盖“应用运行期间外部依赖发生变化”的测试场景。[#116047](https://github.com/anthropics/claude-code/issues/116047) · [#116069](https://github.com/anthropics/claude-code/issues/116069)
- **模型异常能否被解释和反馈：** 质量下降、误拦截及危险命令报告分别涉及评测、可观测性与执行安全。开发者需要易用的反馈入口；涉及设备或系统修改的命令，仍应人工审查并限制执行权限。[#116066](https://github.com/anthropics/claude-code/issues/116066) · [#116024](https://github.com/anthropics/claude-code/issues/116024) · [#116059](https://github.com/anthropics/claude-code/issues/116059)
- **关闭 Issue 不等于解决问题：** 多条反馈提到旧问题关闭后重新提交，提示缺陷生命周期与用户侧验证仍需衔接。[会话名称 #116065](https://github.com/anthropics/claude-code/issues/116065) · [文件夹清理 #116061](https://github.com/anthropics/claude-code/issues/116061) · [权限 hook 需求 #116048](https://github.com/anthropics/claude-code/issues/116048)

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**2026-12-10｜数据来源：[openai/codex](https://github.com/openai/codex)**

> 统计口径：过去 24 小时共有 50 条 Issue、50 条 PR 更新；本日报基于提供的 30 条 Issue 和 20 条 PR 摘要分析。Issue 中的故障描述均为用户反馈；PR 标记为 **CLOSED 不代表已合并或发布**，下文不据此推断上线状态。

## 一、今日速览

今日最突出的社区信号是多名用户报告跨模型、跨客户端出现 **“Selected model is at capacity”**，部分反馈称仍有配额、重新登录或切换模型无效，但尚无官方根因结论，详见 [#66767](https://github.com/openai/codex/issues/66767)、[#66791](https://github.com/openai/codex/issues/66791)。过去 24 小时发布了 **7 个 Alpha 版本**，最新列出版本为 [0.177.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.6)，但发布说明未提供具体变更。PR 工作主要涉及 TUI 与云端能力衔接、Windows 稳定性、MCP 可观测性及额度透明度，例如 [#66826](https://github.com/openai/codex/pull/66826)、[#66793](https://github.com/openai/codex/pull/66793)。

## 二、版本发布

过去 24 小时列出了以下 **7 个预发布版本**：

| 版本 | 发布信息 |
|---|---|
| [0.177.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.6) | 最新列出的版本 |
| [0.177.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.5) | Alpha 版本 |
| [0.177.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.4) | Alpha 版本 |
| [0.177.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.3) | Alpha 版本 |
| [0.177.0-alpha.2.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2.1) | Alpha 版本 |
| [0.177.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2) | Alpha 版本 |
| [0.176.0-alpha.10.1](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.10.1) | Alpha 版本 |

**解读：**预发布迭代密集，但所给 Release 正文仅重复版本号，无法确认新增功能、修复清单，也不能将下述 PR 直接对应到这些版本。

## 三、社区热点 Issues：10 项重点关注

以下 10 项均为 **OPEN**。评论数仅反映讨论活跃度，不代表故障影响人数或官方确认程度。

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| [#66767：全部模型持续提示容量不足](https://github.com/openai/codex/issues/66767) | Plus 用户称 CLI 0.175.0 连续两天无法使用多个模型，重新登录无效。值得排查账户状态与容量错误提示是否准确。 | **6 评论、1 👍**，所给列表中评论最多。 |
| [#66791：12 月 10 日所有 Codex 模型突然不可用](https://github.com/openai/codex/issues/66791) | 用户称普通 ChatGPT 对话正常、Codex 切换模型仍失败，为区分产品链路问题提供了线索。 | **4 评论、1 👍**；与多条容量报错反馈形成同类信号。 |
| [#66777：配额充足、连接诊断成功仍报容量不足](https://github.com/openai/codex/issues/66777) | Windows 用户称 CLI 与 Cloud 同时受影响。说明仅靠剩余额度或 WebSocket 连通性，可能不足以定位问题。 | **3 评论**；“账户级后端问题”仍是报告者推测。 |
| [#66808：禁用 WebSocket 后仍触发预热连接](https://github.com/openai/codex/issues/66808) | 自定义提供商设置 `supports_websockets = false` 后，Guardian 自动审查预热仍尝试建立 Responses WebSocket，影响 HTTP-only 网关兼容性。 | **3 评论**，是自定义模型接入的重要边界案例。 |
| [#66801：Dots 无法读取已授权 Mac 的项目与会话](https://github.com/openai/codex/issues/66801) | `list_projects`、`list_threads`、`read_thread` 均返回 MCP `-32000`，直接阻断本地会话访问。 | **2 评论**；另有相似报告 [#66819](https://github.com/openai/codex/issues/66819)。 |
| [#66838：Windows 沙箱初始化时创建会话和停止操作卡顿](https://github.com/openai/codex/issues/66838) | 多线程与工具调用并发时，新会话和 Stop 操作停滞。影响并行任务吞吐，也影响用户中止任务的能力。 | **1 评论**，当前讨论有限，但涉及核心操作路径。 |
| [#66829：忽略目录导致 worktree 自动清理停滞](https://github.com/openai/codex/issues/66829) | 用户设置保留 15 个 worktree，本地目录却增长到 141 个；依赖及构建目录可能影响清理流程。对长期使用者的磁盘管理尤为重要。 | **1 评论**，报告包含保留数量与实际数量对比。 |
| [#66836：Windows 非 C 盘安装缺失浏览器控制资源](https://github.com/openai/codex/issues/66836) | Store 安装位于非系统盘时，报告缺少 bundled `marketplace.json`，导致 Chrome/Browser 控制不可用，暴露安装路径兼容性问题。 | **1 评论**，值得非默认安装环境重点复测。 |
| [#66821：云端环境工作成果丢失](https://github.com/openai/codex/issues/66821) | 用户报告云端工作成果丢失。虽然影响范围未知，但涉及任务持久化与恢复，风险优先级较高。 | **1 评论**，尚无材料说明是否恢复或定位原因。 |
| [#66813：少量提示即耗尽五小时额度](https://github.com/openai/codex/issues/66813) | Plus 用户称 2–3 次简单请求即触达限制，消耗速度约为此前的 3–4 倍。应与“模型容量不足”分开分析，关注用量计算与可解释性。 | **1 评论**；消耗变化为用户观察，尚无独立验证。 |

## 四、重要 PR 进展：10 项精选

**以下 PR 均标记为 CLOSED；所给数据未提供合并状态，评论数为 `undefined`，无法判断评审热度。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#66826：Cloud TUI 支持已上传技能引用](https://github.com/openai/codex/pull/66826) | 在后台加载登录账户的云端技能目录，支持选择已上传技能。 | 缩小 TUI 与云端账户能力之间的差距。 |
| [#66796：保留云端插件和连接器引用](https://github.com/openai/codex/pull/66796) | 处理桌面端传入的内联链接，避免 TUI 显示原始链接或重新编辑时丢失引用目标。 | 改善跨客户端提示词往返的一致性。 |
| [#66789：切换线程时保留子代理和侧聊视图](https://github.com/openai/codex/pull/66789) | 避免切换会话后丢弃实时子代理视图或侧聊编辑状态。 | 降低多代理工作流中的上下文中断与输出遗漏风险。 |
| [#66818：允许宿主禁用应用工具预批准](https://github.com/openai/codex/pull/66818) | 宿主禁用预批准时，将合并配置中的 `approve` 解析为 `auto`，使工具继续接受正常审批检查。 | 增强宿主对工具授权策略的控制。 |
| [#66812：在轮次元数据中暴露 MCP 工具调用](https://github.com/openai/codex/pull/66812) | 增加 `mcpToolCall` 元数据，支持呈现外部资源读写及提供方信息。 | 提升客户端展示、来源归属与调用追踪能力。 |
| [#66798：提供线程条目修订标识](https://github.com/openai/codex/pull/66798) | 在分页 `thread/resume` 响应中返回可选的 `itemsRevision`。 | 帮助客户端判断恢复会话后历史缓存是否仍然有效。 |
| [#66793：修复 Windows 守护进程 PID 文件发布](https://github.com/openai/codex/pull/66793) | 调整首次启动的 PID 文件处理，避免替换预留空文件时遇到权限拒绝。 | 改善 Windows 启动可靠性；不能据此认定其他 PID 问题已解决。 |
| [#66784：Windows 沙箱遵循配置的读取根目录](https://github.com/openai/codex/pull/66784) | 在允许全盘读取的策略下，仍处理显式配置路径的文件系统权限。 | 减少“策略允许、实际无权访问”的配置落差。 |
| [#66783：读取托管网关用量与支出限制](https://github.com/openai/codex/pull/66783) | 为托管网关及相关自定义提供商补充用量端点配置能力。 | 让 `account/rateLimits/read` 能反映网关自身的额度与预算。 |
| [#66772：TUI 提醒接近月度支出上限](https://github.com/openai/codex/pull/66772) | 在聊天记录中提示提供商月度预算接近限制，不再仅依赖手动查看 `/status`。 | 提高预算可见性，减少触顶后的意外中断。 |

## 五、功能需求趋势

基于所给 Issue 样本，今日需求更多指向**现有能力的可靠性与一致性**，而非新增模型支持。

1. **浏览器控制覆盖更多浏览器与运行环境**  
   明确需求包括官方 Firefox 扩展；同时，CLI 浏览器宿主不可用和非系统盘安装问题，说明“已支持功能能否稳定使用”同样重要。  
   相关：[#66788](https://github.com/openai/codex/issues/66788)、[#66827](https://github.com/openai/codex/issues/66827)、[#66836](https://github.com/openai/codex/issues/66836)。

2. **本地、云端与移动端任务连续性**  
   用户希望会话可发现、可恢复，任务能够从普通聊天委派到本地执行，并在移动端可靠启动。  
   相关：[#66787](https://github.com/openai/codex/issues/66787)、[#66778](https://github.com/openai/codex/issues/66778)、[#66790](https://github.com/openai/codex/issues/66790)。

3. **MCP 与自定义提供商兼容性**  
   重点是已授权资源可访问、协议能力配置被遵守，以及错误能提供足够诊断信息。  
   相关：[#66801](https://github.com/openai/codex/issues/66801)、[#66819](https://github.com/openai/codex/issues/66819)、[#66808](https://github.com/openai/codex/issues/66808)。

4. **额度与服务状态透明化**  
   用户需要区分配额耗尽、模型容量不足、账户异常和连接故障，并理解单次任务的消耗。  
   相关：[#66777](https://github.com/openai/codex/issues/66777)、[#66820](https://github.com/openai/codex/issues/66820)、[#66813](https://github.com/openai/codex/issues/66813)。

5. **终端体验与交互兼容性**  
   显式增强请求包括扩展终端图片预览支持；会话编辑能力的一致性也受到关注。  
   相关：[#66769](https://github.com/openai/codex/issues/66769)、[#66799](https://github.com/openai/codex/issues/66799)。

## 六、开发者关注点

- **错误提示缺乏可操作性。** 多模型都报容量不足时，“换一个模型”的建议无法帮助定位问题；开发者更需要可区分的错误类型和诊断路径。参考 [#66791](https://github.com/openai/codex/issues/66791)、[#66777](https://github.com/openai/codex/issues/66777)。
- **Windows 执行链路存在多处故障报告。** 沙箱初始化、执行器退出、模型加载与连接恢复均有反馈，应分别定位，不能直接归为同一根因。参考 [#66838](https://github.com/openai/codex/issues/66838)、[#66823](https://github.com/openai/codex/issues/66823)、[#66780](https://github.com/openai/codex/issues/66780)。
- **长任务需要更强的数据与资源保障。** 云端成果保存、会话恢复和 worktree 清理，决定工具能否可靠承载持续开发工作。参考 [#66821](https://github.com/openai/codex/issues/66821)、[#66829](https://github.com/openai/codex/issues/66829)。
- **配置声明必须与实际行为一致。** 禁用 WebSocket 后仍发起连接，会破坏自建网关部署假设；这是集成开发者需要优先验证的边界。参考 [#66808](https://github.com/openai/codex/issues/66808)。

**今日判断：**社区当前最迫切的诉求是恢复可用性、解释额度与错误状态，并确保跨端任务不丢失。PR 方向已覆盖部分基础能力，但现有数据不足以确认相关问题已在最新 Alpha 中解决。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-10｜仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)**

> 本报基于所提供的过去 24 小时数据。Issue 共 8 条，以下全部覆盖，不补造至 10 条；PR 从 12 条中精选 10 条。所有 Issue 均处于待分诊状态；PR 的 `CLOSED` 不等同于已合并。

## 1. 今日速览

今日发布 **v0.75.0 nightly**，社区开发重点集中在跨平台路径处理、VS Code 上下文同步和 Hook 执行可靠性。安全相关讨论涉及 Hook 超时后的进程清理、凭据端点与环境变量防护，以及 fork PR 的 CI 执行边界；相关报告或提案尚不能视为已确认漏洞或已落地修复。

## 2. 版本发布

### [v0.75.0-nightly.20261210.g35ffa2f5c](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261210.g35ffa2f5c)

- 发布了新的 **nightly 预发行版本**。
- 所给变更日志主要展示版本号更新、`v0.74.0-preview.0` 及 `v0.73` 相关 Changelog 维护。
- **日志摘要不完整，无法据此确认具体新增功能或修复清单**；下列仍开放的 PR 不应视为已包含在该版本中。

## 3. 社区热点 Issues

当前 8 条 Issue 均为 **OPEN / need-triage**，各有 1–3 条评论、均为 0 👍。目前更适合按技术影响排序，而非解读为已形成广泛社区共识。

| Issue | 核心问题与重要性 | 社区反应 |
|---|---|---|
| [#30725 Hook 超时清理失效](https://github.com/google-gemini/gemini-cli/issues/30725) | 报告称发送 `SIGTERM` 后，基于 `!child.killed` 的判断使后续 `SIGKILL` 升级失效，且未清理后代进程，可能导致 CLI 挂起。对依赖命令 Hook 的自动化流程影响较大。 | 1 条评论，待验证；本批数据未见对应修复 PR。 |
| [#30706 `.gitignore` 前导空白被移除](https://github.com/google-gemini/gemini-cli/issues/30706) | `trimStart()` 可能改变 Git 忽略规则语义，使文件筛选结果与 Git 不一致，影响项目上下文准确性。 | 3 条评论，为本批 Issue 中最多；仍待分诊。 |
| [#30709 文件夹变更后 IDE 上下文残留旧路径](https://github.com/google-gemini/gemini-cli/issues/30709) | VS Code 删除或重命名文件夹后，其内部已打开文件可能仍以旧路径传给 CLI，影响模型对工作区的理解。 | 1 条评论；已有开放修复 [PR #30710](https://github.com/google-gemini/gemini-cli/pull/30710)。 |
| [#30718 增加消息排队 Hook 事件](https://github.com/google-gemini/gemini-cli/issues/30718) | 希望消息在 Agent 工作期间进入队列，以及被编辑或移除时触发事件，并携带会话和消息信息，为外部自动化提供接口。 | 1 条评论；属于明确的功能需求，尚无实现结论。 |
| [#30716 API 随机超时](https://github.com/google-gemini/gemini-cli/issues/30716) | 用户反馈请求间歇性超时，直接影响交互连续性；现有摘要不足以定位网络、服务端或客户端原因。 | 1 条评论，诊断信息有限。 |
| [#30721 地区不可用提示](https://github.com/google-gemini/gemini-cli/issues/30721) | 用户遇到“所在国家暂不支持”提示，涉及服务可用性与错误解释体验，不能据此判断为 CLI 本身缺陷。 | 2 条评论，尚无明确解决方案。 |
| [#30708 Buganizer / 缺陷上报流程](https://github.com/google-gemini/gemini-cli/issues/30708) | 内容主要涉及 `/bug`、聊天历史导出和问题提交渠道，缺少清晰的可复现故障；值得关注的是上报流程及隐私提示是否易懂。 | 1 条评论，需先澄清诉求；公开日志前应检查敏感信息。 |
| [#30720 异常标题与命令片段报告](https://github.com/google-gemini/gemini-cli/issues/30720) | 标题及正文包含零散路径、命令片段，无法识别明确问题。当前价值主要在于分诊，不宜推断为已确认的执行或安全故障。 | 1 条评论；正文提及重复问题，但重复关系尚未确认。 |

## 4. 重要 PR 进展

### 兼容性与上下文准确性

1. **[PR #30723：Windows 外部编辑器参数引用修复](https://github.com/google-gemini/gemini-cli/pull/30723) — OPEN**  
   为经 `cmd.exe` 启动编辑器时传入的参数添加引用，避免含空格的文件路径被拆分。关联修复 #30665。

2. **[PR #30712：保留 POSIX 路径中的字面反斜杠](https://github.com/google-gemini/gemini-cli/pull/30712) — OPEN**  
   仅在 Windows 上执行反斜杠分隔符归一化，避免 POSIX 合法文件名在路径转换和键生成时被误改。

3. **[PR #30710：同步文件夹删除、重命名后的打开文件列表](https://github.com/google-gemini/gemini-cli/pull/30710) — OPEN**  
   修正 VS Code 文件夹级事件下，内部文件仍残留在 IDE 上下文或沿用旧路径的问题，对应 Issue #30709。

4. **[PR #30722：识别符号链接形式的 Agent Markdown 定义](https://github.com/google-gemini/gemini-cli/pull/30722) — OPEN · P2**  
   让 Agent 加载与工作区信任前发现流程识别符号链接 `.md` 文件，方便通过 dotfiles 等方式集中管理 Agent 配置。

### 交互体验与 Hook 迁移

5. **[PR #30707：按实际经过时间判断不安全粘贴提交窗口](https://github.com/google-gemini/gemini-cli/pull/30707) — OPEN**  
   使用实际时间差，而非仅依赖定时器清除 React 状态，减少定时器延迟导致输入防护窗口失准的问题。

6. **[PR #30713：提示 Hook 迁移中的 `compact` 不兼容项](https://github.com/google-gemini/gemini-cli/pull/30713) — CLOSED · P3**  
   提案为 Claude Code `SessionStart` Hook 迁移增加警告，保留配置并补充兼容性文档。**数据未说明是否合并，不能认定已可用。**

### 安全边界与工程维护

7. **[PR #30711：凭据端点 HTTPS 校验与环境变量防护](https://github.com/google-gemini/gemini-cli/pull/30711) — CLOSED**  
   提案要求凭据端点使用 HTTPS，并校验协议和主机白名单；同时排除工作区 `.env` 中的代理与 Node TLS 配置变量。**关闭状态不代表防护已落地。**

8. **[PR #30724：fork PR 的 CI 执行边界测试](https://github.com/google-gemini/gemini-cli/pull/30724) — CLOSED**  
   作者将其描述为授权、无恶意的安全研究 PoC，测试未批准的 fork PR 代码是否会在带有 `GEMINI_API_KEY` 的 CI 环境中执行。**现有数据未提供测试结果，也不能据此认定密钥泄露。**

9. **[PR #30717：批量更新 66 项 npm 依赖](https://github.com/google-gemini/gemini-cli/pull/30717) — OPEN · P1**  
   覆盖 `simple-git`、`@octokit/rest` 等依赖。变更规模为 XL，审查重点应包括依赖兼容性和回归测试；不能仅凭升级数量认定为安全修复。

10. **[PR #30715：CLI 包升级 Vitest](https://github.com/google-gemini/gemini-cli/pull/30715) — OPEN · P2**  
    将 `/packages/cli` 的 Vitest 从 `3.2.4` 升级至 `4.1.11`，涉及测试框架主版本迁移，需关注配置与测试行为兼容性。

## 5. 功能需求趋势

本批 Issue 数量较少，以下为方向性信号，而非高频需求排名：

- **Hook 从“触发脚本”走向可靠的自动化接口。** 既需要消息队列生命周期事件，也需要超时、终止和后代进程清理等执行保障。参见 [#30718](https://github.com/google-gemini/gemini-cli/issues/30718)、[#30725](https://github.com/google-gemini/gemini-cli/issues/30725)。
- **IDE 与文件系统上下文一致性受到关注。** 文件夹变更、Git 忽略语义都可能影响模型实际读取或理解的项目内容。参见 [#30709](https://github.com/google-gemini/gemini-cli/issues/30709)、[#30706](https://github.com/google-gemini/gemini-cli/issues/30706)。
- **服务可用性需要更清晰的诊断。** 随机超时与地区限制属于不同问题，但都需要更明确的错误分类与后续指引。参见 [#30716](https://github.com/google-gemini/gemini-cli/issues/30716)、[#30721](https://github.com/google-gemini/gemini-cli/issues/30721)。
- **问题上报流程仍有澄清空间。** 部分报告缺少明确故障描述，提示社区需要更有效的模板与日志分享指引。参见 [#30708](https://github.com/google-gemini/gemini-cli/issues/30708)、[#30720](https://github.com/google-gemini/gemini-cli/issues/30720)。

本批数据未出现明确的新模型支持需求。

## 6. 开发者关注点

- **“不挂住”优先于新增功能：** 使用命令 Hook 的开发者应重点跟踪超时清理报告，尤其是会启动子进程的脚本。[#30725](https://github.com/google-gemini/gemini-cli/issues/30725)
- **上下文正确性是 Agent 可靠性的基础：** 忽略规则偏差和过期 IDE 路径可能让模型基于错误文件集合工作。[#30706](https://github.com/google-gemini/gemini-cli/issues/30706)、[#30709](https://github.com/google-gemini/gemini-cli/issues/30709)
- **跨平台边界仍是修复重点：** 含空格的 Windows 路径、POSIX 反斜杠文件名、符号链接配置均出现针对性提案。[#30723](https://github.com/google-gemini/gemini-cli/pull/30723)、[#30712](https://github.com/google-gemini/gemini-cli/pull/30712)、[#30722](https://github.com/google-gemini/gemini-cli/pull/30722)
- **安全进展应追踪验证结果，而非只看标题：** CI PoC 和凭据防护 PR 均已关闭，但是否发现问题、是否通过其他方式修复，当前数据没有答案。[#30724](https://github.com/google-gemini/gemini-cli/pull/30724)、[#30711](https://github.com/google-gemini/gemini-cli/pull/30711)

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-10**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 本报基于所提供的过去 24 小时数据：3 个 Release、7 条更新的 Issue、0 条更新的 PR。部分发布说明被截断，以下仅总结已明确的信息；Issue 均为用户报告，不代表官方已确认。

## 1. 今日速览

今日版本更新集中于**会话管理脚本化、沙箱策略可见性和语音交互**，其中新增的 `copilot sessions list` 支持列出本地或远程会话，并提供 JSON 输出。社区反馈则主要涉及 Windows 沙箱兼容性、macOS 命令执行与授权交互，以及插件更新和认证可靠性。所提供的 7 条 Issue 均处于开放状态，暂无 PR 更新记录。[发布记录](https://github.com/github/copilot-cli/releases) · [Issue 列表](https://github.com/github/copilot-cli/issues)

## 2. 版本发布

### [v1.0.125-1](https://github.com/github/copilot-cli/releases/tag/v1.0.125-1)
- **新增会话列表命令**：`copilot sessions list` 可在不进入交互式 CLI 的情况下列出本地或远程会话；支持 `--json`，便于接入脚本与自动化工作流。
- **改进沙箱规则配置**：发布说明涉及在 `/sandbox` 中使用原生绝对路径添加用户级文件系统规则时的操作系统选择行为，但原文被截断，具体默认逻辑尚不完整。

### [v1.0.125-0](https://github.com/github/copilot-cli/releases/tag/v1.0.125-0)
- **反馈交互更轻量**：从 Copilot Fusion 切换离开后，反馈问题直接显示在对话中，用户无需关闭即可继续输入。
- **沙箱策略更透明**：`/sandbox policy` 展示沙箱运行的操作系统、按操作系统配置的文件系统规则，并单独展示锁定的托管规则。后续说明被截断。

### [v1.0.124](https://github.com/github/copilot-cli/releases/tag/v1.0.124)
*发布说明日期：2026-12-09，本次数据将其列入过去 24 小时发布记录。*

- **扩展语音输入场景**：Copilot 提问或请求补充信息时，可使用语音听写回答自由文本问题。
- **支持指定听写语言**：通过 `voice.language` 指定预期语言，而非仅依赖自动检测。
- **分操作系统配置沙箱规则**：说明明确提到 Windows、Linux，后续平台内容被截断。

## 3. 社区热点 Issues

本次仅有 **7 条 Issue**，以下全部纳入，不补足至 10 条。当前互动规模较小，评论与点赞只能作为早期关注信号。

| Issue | 关键反馈与重要性 | 社区反应 |
|---|---|---|
| [#5718 Windows 沙箱中 `protoc.exe` 启动失败](https://github.com/github/copilot-cli/issues/5718) | PowerShell 中运行正常，但在 Copilot CLI 沙箱中出现 “Illegal System DLL Relocation”；连 `--version` 都失败，提示问题可能位于基础执行兼容层，而非项目配置。影响依赖 Protobuf 工具链的工作流。 | **3 评论、0 👍**，为本批次评论最多的 Issue；开放，已标记权限与 Windows 平台领域。 |
| [#5721 用户 marketplace 插件未自动更新](https://github.com/github/copilot-cli/issues/5721) | 用户设置中已配置 `"autoUpdate": true`，交互会话启动时仍未更新插件。文档预期与实际行为不一致，可能导致用户持续使用旧版插件。 | **1 评论、2 👍**，为本批次点赞最多的 Issue；开放，已标记插件领域。 |
| [#5720 macOS 同步 bash 命令结束后仍显示运行中](https://github.com/github/copilot-cli/issues/5720) | 据报告，毫秒级命令完成后仍等待完整 `initial_wait`，并持续显示运行，直到调用 `stop_bash`。这会直接阻塞后续步骤，放大任务耗时。 | **0 评论、0 👍**；开放，已标记工具领域。 |
| [#5723 macOS 命令权限提示无法选择“Yes”](https://github.com/github/copilot-cli/issues/5723) | 用户在 **1.0.122** 中报告鼠标、方向键和数字选择均无法批准部分命令。授权入口失效会直接阻断执行，但尚无信息证明新版本仍受影响。 | **0 评论、0 👍**；开放，待分诊。 |
| [#5717 Windows WorkIQ MCP 登录卡住](https://github.com/github/copilot-cli/issues/5717) | WorkIQ 插件无法完成 Microsoft Entra 登录，涉及 OneAuth Code 2001、资源禁止访问及无 PRT 设备等线索。影响企业身份认证与 MCP 工具接入。 | **0 评论、0 👍**；开放，已标记 Windows 与 MCP 领域。 |
| [#5719 遥测上传瞬时失败后直接丢弃批次](https://github.com/github/copilot-cli/issues/5719) | 据报告，上传失败未触发重试，导致整批轮次、工具调用及用量事件丢失。主要风险是会话追踪不完整，影响诊断与用量分析；不应等同于用户工作文件丢失。 | **0 评论、0 👍**；开放，已标记网络领域。 |
| [#5722 输出 token 预留占满上下文窗口](https://github.com/github/copilot-cli/issues/5722) | 用户报告 SubQ Savant 1.4 Free 的输出预留与上下文窗口均为 **4,194,304 token**，导致无输入空间。值得关注模型参数适配，但缺少版本与复现步骤，暂不能判断根因。 | **0 评论、0 👍**；开放，待分诊。 |

## 4. 重要 PR 进展

**所提供数据中，过去 24 小时内更新的 PR 为 0 条**，因此没有可列出的重要 PR，也无法据此判断上述问题是否已有修复实现或合并计划。[PR 列表](https://github.com/github/copilot-cli/pulls)

## 5. 功能需求趋势

本批次主要是缺陷报告，而非显式的新功能提案。可以归纳出以下改进方向，但不足以推断长期社区共识：

- **跨平台执行与沙箱稳定性**：Windows 原生程序启动失败、macOS 命令状态不结束，表明基础工具执行可靠性是本批次最集中的反馈方向。[#5718](https://github.com/github/copilot-cli/issues/5718) · [#5720](https://github.com/github/copilot-cli/issues/5720)
- **插件生命周期与企业集成可靠性**：自动更新未生效与 WorkIQ 登录阻塞，分别指向插件维护和企业认证接入的薄弱环节。[#5721](https://github.com/github/copilot-cli/issues/5721) · [#5717](https://github.com/github/copilot-cli/issues/5717)
- **权限交互的可用性**：安全提示不仅需要正确实施限制，也必须允许用户顺利完成授权。[#5723](https://github.com/github/copilot-cli/issues/5723)
- **模型配置与可观测性健壮性**：上下文预算异常和遥测丢批次，体现出对参数校验、失败恢复及诊断完整性的需求。[#5722](https://github.com/github/copilot-cli/issues/5722) · [#5719](https://github.com/github/copilot-cli/issues/5719)

## 6. 开发者关注点

1. **优先处理“工作流完全阻塞”类问题。** 命令无法启动、执行状态无法结束、授权按钮不可用，都会让代理工作流停在单一步骤；其实际影响比交互细节问题更直接。[#5718](https://github.com/github/copilot-cli/issues/5718) · [#5720](https://github.com/github/copilot-cli/issues/5720) · [#5723](https://github.com/github/copilot-cli/issues/5723)

2. **降低配置行为的不确定性。** 开启自动更新后应能验证更新是否发生；模型 token 配置也应提供清晰的边界校验和错误提示。[#5721](https://github.com/github/copilot-cli/issues/5721) · [#5722](https://github.com/github/copilot-cli/issues/5722)

3. **让故障更容易定位。** 企业认证卡住需要明确失败阶段，网络瞬断不应轻易造成诊断事件缺口。更透明的状态反馈与恢复机制，是值得持续跟踪的方向。[#5717](https://github.com/github/copilot-cli/issues/5717) · [#5719](https://github.com/github/copilot-cli/issues/5719)

**后续观察重点：** Windows 沙箱兼容问题是否获得明确复现结论、macOS bash 状态问题是否形成修复，以及插件自动更新行为是否得到确认。本次发布摘要未明确列出这些问题的修复，不能据此认为升级即可解决。[发布记录](https://github.com/github/copilot-cli/releases)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-10

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)，统计窗口为过去 24 小时。以下基于提供的发布说明及 Issue、PR 摘要整理；**Issue 关闭不等于修复已发布，PR 的 CLOSED 状态也不等于已合并**。

## 1. 今日速览

OpenCode 发布 **v2.5.1**，重点改善桌面端多标签页性能；Rust 终端客户端 **opencode-native** 同日发布 preview.4、preview.5，仍处于预览阶段。社区反馈主要集中在 Windows 更新受阻、会话执行连续性、模型与身份状态同步，以及 MCP 兼容性，多个问题已出现对应修复 PR，但尚不能视为正式解决。

## 2. 版本发布

### [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
- **桌面端标签栏性能优化**：消除标签之间重复的逐项计算，改善大量标签页打开时的响应速度，对应 [PR #69411](https://github.com/anomalyco/opencode/pull/69411)。
- 发布摘要还提到模型选择器跟随其他客户端状态的改进，但提供的说明被截断，具体行为需以完整发布说明为准。

### [opencode-native preview.5](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5) / [preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4)
- 新终端客户端采用 **Rust** 编写，外观和操作方式接近现有 `opencode` TUI，使用相同服务端，下载包包含服务端。
- 发布说明明确仍为预览版，已在 **Linux x64** 上运行验证；不能据此认为 macOS、Windows、Linux arm64 已完成同等验证。
- 当前摘要未提供 preview.4 → preview.5 的具体差异，不宜推断性能或稳定性提升。

## 3. 社区热点 Issues

以下综合影响范围、严重程度、评论数及修复进展，选出 10 项。所列 Issue 均为 0 👍，评论量也较小，因此“热度”不代表已形成广泛共识。

| Issue | 问题与重要性 | 社区反应 / 当前状态 |
|---|---|---|
| [#69610 Windows 应用内更新卡住](https://github.com/anomalyco/opencode/issues/69610) | 用户报告 Smart App Control 阻止未签名的旧卸载程序，导致已签名安装包仍无法完成更新，直接影响升级链路。 | **OPEN，4 评论**；已有修复 PR #69618。另有同类报告 #69616 已关闭，但不能据此判断问题已解决。 |
| [#69523 异常重启后会话消失](https://github.com/anomalyco/opencode/issues/69523) | 报告称 Windows 重启及并发服务实例场景下，多日会话从数据库完整消失。涉及数据持久性，优先级高。 | **CLOSED，2 评论**，带 `severity:high` 标签；摘要未给出关闭原因或修复版本。 |
| [#69607 更新后出现 ECONNRESET](https://github.com/anomalyco/opencode/issues/69607) | 连接意外关闭，用户需要手动恢复操作，影响长任务连续执行。 | **OPEN，5 评论**，处于 triaging；现有信息不足以确认根因。 |
| [#69604 v2.5.1 Build 模式会话自动中断](https://github.com/anomalyco/opencode/issues/69604) | 用户称每次会话需再次发送“继续分析和修复”才能推进，削弱代理自主执行体验。 | **OPEN，1 评论**；目前属于用户报告，尚未看到明确复现或修复信息。 |
| [#69620 被禁用的模型仍自动选中](https://github.com/anomalyco/opencode/issues/69620) | 切换项目、会话或设置后，模型选择可能重置，影响配置可信度和调用成本控制。 | **OPEN，3 评论**，带 `status/repro-simulated` 标签；需继续观察修复。 |
| [#69605 MCP OAuth 刷新失败](https://github.com/anomalyco/opencode/issues/69605) | Samokat MCP 登录后可用，但刷新请求携带 `scope` 时被拒绝；报告中约 52 分钟后复现，影响长会话。 | **OPEN，2 评论**，标记为回归且有模拟复现；已有 PR #69608。 |
| [#69622 LiteLLM 登出后模型列表未清理](https://github.com/anomalyco/opencode/issues/69622) | 身份登出后，发现的模型仍可见，选择后才提示登录，造成界面与认证状态不一致。 | **OPEN，2 评论**，有模拟复现；出现 #69623、#69624 两份修复提案。 |
| [#69560 MCP 图文资源丢失文本部分](https://github.com/anomalyco/opencode/issues/69560) | 直接调用 `read_mcp_resource` 时，图文混合资源可能只让模型读取图片等内容，遗漏文字，影响答案完整性。 | **OPEN，2 评论**，有模拟复现；值得 MCP 多模态集成开发者重点回归。 |
| [#69600 macOS TUI 退出耗时数秒](https://github.com/anomalyco/opencode/issues/69600) | 报告测得 Ctrl+C 退出需 4–12 秒，怀疑与同步关闭文件监听器有关，影响终端交互。 | **OPEN，1 评论**；报告称关闭文件监听后约 0.05 秒退出，已有 PR #69601。该配置仅是诊断线索，并非通用修复建议。 |
| [#69592 中文标点邻接时 Markdown 加粗失效](https://github.com/anomalyco/opencode/issues/69592) | 中文标点、闭合分隔符和后续中文相邻时，可能直接显示 `**`，影响中文技术内容可读性。 | **OPEN，1 评论**，有模拟复现；已有 #69613、#69615 两种修复提案。 |

## 4. 重要 PR 进展

以下 10 项均为 **OPEN**，代表正在推进的方案，尚不表示已合并或进入发行版。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#69618 修复旧卸载程序无法启动时的更新流程](https://github.com/anomalyco/opencode/pull/69618) | 针对 Windows 安全策略阻止旧卸载程序、使更新无法结束的问题调整安装流程。 | 关系桌面端升级可靠性；当前带 `needs:compliance` 标签。 |
| [#69608 MCP OAuth 刷新兼容性](https://github.com/anomalyco/opencode/pull/69608) | 服务端拒绝刷新请求中的 `scope` 时，尝试不带该参数重试。 | 改善不同 MCP OAuth 实现之间的兼容性，对应 #69605。 |
| [#69624 登出后清理 LiteLLM 模型](https://github.com/anomalyco/opencode/pull/69624) | 修正关联身份失效后仍保留发现模型的问题。 | 避免展示不可调用模型；同题还有 [#69623](https://github.com/anomalyco/opencode/pull/69623)，需关注最终采用方案。 |
| [#69621 重连后重试会话活动状态加载](https://github.com/anomalyco/opencode/pull/69621) | 服务尚在启动、`session/active` 返回 503 时，不再仅尝试一次。 | 提高断线恢复后客户端状态的准确性。 |
| [#69603 权限判断前等待插件激活](https://github.com/anomalyco/opencode/pull/69603) | Location 重载后，先等待异步插件激活，再评估权限请求。 | 降低初始化时序造成的权限行为不一致。 |
| [#69615 修复 CJK 邻接文本的强调渲染](https://github.com/anomalyco/opencode/pull/69615) | 调整粗体、斜体在中日韩文本边界的解析。 | 改善中文输出；另有较聚焦的 [#69613](https://github.com/anomalyco/opencode/pull/69613) 处理同一 Issue。 |
| [#69601 优化 TUI 退出时文件监听器处理](https://github.com/anomalyco/opencode/pull/69601) | 进程退出时跳过关闭文件监听器，避免同步清理拖慢退出。 | 对应 macOS Ctrl+C 退出延迟报告。 |
| [#69595 自动化任务可选超时](https://github.com/anomalyco/opencode/pull/69595) | 提议支持逐次自动化运行超时，并取消固定 code-action 限制。 | 为长任务和不同工作负载提供更灵活的执行策略。 |
| [#69591 避免反复监听不可监听路径](https://github.com/anomalyco/opencode/pull/69591) | 针对 Windows 访问 WSL UNC 路径时 `fs.watch` 报错，避免持续重新进入失败路径。 | 改善 Windows/WSL 混合开发环境的稳定性。 |
| [#69597 Code Mode REPL 未知标识符提示](https://github.com/anomalyco/opencode/pull/69597) | 遇到未知标识符时，提示模型考虑会话级 `globalThis`。 | 帮助模型理解 REPL 状态，减少无效尝试。 |

## 5. 功能需求趋势

从已提供的 Issue 样本看，今天的需求重点更偏向**稳定性与行为一致性**，而非全新功能扩张。

- **跨客户端、跨会话状态一致性**：模型选择重置、LiteLLM 登出残留，以及 TUI 会话在桌面端审查面板的兼容性，说明共享服务端之外，客户端状态同步仍是关键。参见 [#69620](https://github.com/anomalyco/opencode/issues/69620)、[#69579](https://github.com/anomalyco/opencode/issues/69579)。
- **更可靠的长任务执行**：网络断连、会话中断、后台进程结束后工具仍显示运行，都指向恢复能力、超时机制与状态判断需求。参见 [#69607](https://github.com/anomalyco/opencode/issues/69607)、[#69614](https://github.com/anomalyco/opencode/issues/69614)。
- **MCP 集成完整性**：OAuth 刷新、技能文件访问、混合资源读取和错误输出限流同时出现反馈，需求已从“能够连接”转向“长时间、完整、可控地使用”。参见 [#69575](https://github.com/anomalyco/opencode/issues/69575)、[#69560](https://github.com/anomalyco/opencode/issues/69560)、[#69533](https://github.com/anomalyco/opencode/issues/69533)。
- **本地模型适配与指令遵循**：语言规则漂移、Code Mode 工具循环及 Ollama 上下文窗口不一致，反映本地模型使用仍有较高调试成本。参见 [#69566](https://github.com/anomalyco/opencode/issues/69566)、[#69588](https://github.com/anomalyco/opencode/issues/69588)、[#69524](https://github.com/anomalyco/opencode/issues/69524)。
- **会话管理与存储可控性**：会话置顶、慢存储下 WAL 配置和异常重启后的数据可靠性，体现长期项目使用需求。参见 [#69594](https://github.com/anomalyco/opencode/issues/69594)、[#69526](https://github.com/anomalyco/opencode/issues/69526)、[#69523](https://github.com/anomalyco/opencode/issues/69523)。

## 6. 开发者关注点

1. **优先保护会话数据与任务连续性。** 对长周期项目，建议保留必要的会话导出或备份，并在升级后验证异常重启、断线恢复和长任务执行。关注 [#69523](https://github.com/anomalyco/opencode/issues/69523)、[#69604](https://github.com/anomalyco/opencode/issues/69604)。
2. **Windows 升级问题需结合安全策略排查。** 安装包签名有效不代表其调用的旧卸载程序也能通过策略检查，不宜简单归因为下载损坏。关注 [#69610](https://github.com/anomalyco/opencode/issues/69610)。
3. **插件开发需明确事件作用域与初始化时序。** 当前有反馈称事件订阅为服务端级、hooks 为 Location 级，多项目服务可能产生事件归属混淆；同时权限评估与插件激活存在时序修复提案。关注 [#69587](https://github.com/anomalyco/opencode/issues/69587)、[PR #69603](https://github.com/anomalyco/opencode/pull/69603)。
4. **认证、模型列表与付费入口应保持一致。** Go 登录受限和 LiteLLM 登出残留都表明，用户需要清晰区分身份、套餐权限及实际可用模型。关注 [#69612](https://github.com/anomalyco/opencode/issues/69612)、[#69622](https://github.com/anomalyco/opencode/issues/69622)。
5. **本地模型应单独做版本回归。** 建议覆盖语言遵循、工具调用循环、上下文窗口和任务完成质量，不应默认所有 OpenAI-compatible 模型行为一致。关注 [#69566](https://github.com/anomalyco/opencode/issues/69566)、[#69588](https://github.com/anomalyco/opencode/issues/69588)。

**今日判断：** 发布侧在推进客户端性能与 Rust 终端路线，社区侧则在集中补齐可靠性。短期最值得追踪的不是新增功能数量，而是更新链路、会话持久性、断线恢复和 MCP 修复何时进入可验证的正式版本。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-10

## 1. 今日速览

Pi 发布 **v1.9.0**，新增 Google AI Ultra 订阅登录，可通过套餐月度额度使用多款 Gemini 模型。社区反馈集中于新接入服务的缓存与多模态兼容性、长会话的认证及重试可靠性，以及扩展对上下文和消息队列的控制能力；PR 方面值得关注的是 `ws` 安全依赖升级和流式 Markdown 渲染优化。

> **数据说明**：本报依据所提供的 19 条 Issue、5 条 PR 及截断的发布说明整理。所有 Issue、PR 均标记为 **Closed**，但不代表问题已修复或 PR 已合并；未提供关闭原因与合并信息。原始来源标注为 `badlogic/pi-mono`，具体条目指向 `earendil-works/pi`，下文沿用条目仓库链接。时间窗口按输入口径保留，包含部分标注为 12 月 9 日更新的记录。

## 2. 版本发布

### [v1.9.0：新增 Google AI Ultra 订阅登录](https://github.com/earendil-works/pi/releases/tag/v1.9.0)

- **登录入口**：`/login google-ai-ultra`。
- **可用模型**：Gemini 4 Hydrogen、Neon、Carbon，以及 Gemini 3.5 Flash-Lite。
- **额度方式**：使用 Google AI Ultra 套餐的月度额度。
- **开发者影响**：新增订阅型模型接入路径，但已有用户报告缓存命中率波动和纯图片消息兼容问题，建议在正式工作流中验证。

*所提供的发布说明已截断，以上仅覆盖可确认内容。*

## 3. 社区热点 Issues

以下按潜在影响和开发者相关性筛选，**并非按热度排名**。入选条目均为 Closed、👍 0，讨论量仅为 1–2 条，尚不足以判断社区共识。

| Issue | 核心内容与重要性 | 社区反应与状态 |
|---|---|---|
| [#12960 Copilot OAuth 刷新丢弃新令牌](https://github.com/earendil-works/pi/issues/12960) | 用户在 Pi 1.7.0 长会话中发现：令牌交换成功后，后续 `/models` 请求失败可能导致新令牌未被保留。涉及认证刷新流程的容错能力。 | 2 条评论；报告称禁用扩展后仍可复现。已关闭，修复情况未知。 |
| [#12965 Google AI Ultra 缓存命中率波动](https://github.com/earendil-works/pi/issues/12965) | v1.9.0、`gemini-4-neon` 单账户会话中，用户报告频繁出现 0% 提示缓存命中，整体命中率约 46%。值得关注长会话性能与缓存行为的可预测性。 | 1 条评论；属于新接入路径的早期反馈，尚无更多独立验证。已关闭。 |
| [#12964 纯图片消息触发 Google Interactions 400](https://github.com/earendil-works/pi/issues/12964) | 用户仅发送图片时，接口返回 `Missing text in content of type text`。影响 Desktop、RPC 等多模态入口的可用性。 | 1 条评论；报告明确列出 v1.9.0 和对应模型。已关闭。 |
| [#12956 自动重试遗漏 HTTP 499](https://github.com/earendil-works/pi/issues/12956) | 用户通过 Copilot 调用模型时遇到 `499 status code (no body)`，未触发自动重试。暴露现有错误匹配规则的覆盖缺口。 | 1 条评论；报告附有重试规则定位。已关闭。 |
| [#12950 升级 ws 以处理高危安全公告](https://github.com/earendil-works/pi/issues/12950) | 提议将 `ws` 固定版本升级至 8.23.1，并同步两个锁文件。报告关联 GHSA-37g9-w4hg-h9qr，值得依赖维护者优先核查。 | 1 条评论；另有对应 PR #12961。Issue 已关闭，但不能据此确认修复已发布。 |
| [#12955 为扩展提供缓存对齐的请求上下文构建器](https://github.com/earendil-works/pi/issues/12955) | 建议提供类似 `ctx.prepareLlmContext()` 的异步接口，让扩展复用下一轮 Agent 请求的上下文构建逻辑，减少扩展调用与主流程的不一致。 | 1 条评论；属于扩展 API 能力需求。已关闭，未见采纳结论。 |
| [#12952 允许扩展读取和编辑消息队列](https://github.com/earendil-works/pi/issues/12952) | 当前扩展可以判断或追加排队消息，却不能读取、撤回具体条目。该能力关系到交互编排、任务调度和用户纠错体验。 | 1 条评论；提出复用现有 `AgentSession` 能力的方向。已关闭。 |
| [#12946 模型上下文缺少图片字节上限](https://github.com/earendil-works/pi/issues/12946) | 报告称上下文范围仍持有并反复读取图片数据，即使请求已被裁剪。提示多模态上下文需要同时管理 token、字节量与数据生命周期。 | 1 条评论；提供了上下文范围相关代码位置。已关闭。 |
| [#12941 会话空闲后 follow-up 仍滞留队列](https://github.com/earendil-works/pi/issues/12941) | 在 `agent_before_settle` 边界到达的 follow-up 可能进入队列却未执行，影响自动化流程的可靠收尾。 | 1 条评论；报告称在干净安装的 1.7.0、1.8.0 上复现，并披露 AI 辅助撰写。已关闭。 |
| [#12944 pi-antigravity 使用条款风险报告](https://github.com/earendil-works/pi/issues/12944) | 用户称使用该第三方包后，因第三方 harness 使用行为遭服务方封禁。提醒开发者区分技术可接入性与服务条款许可。 | 1 条评论；属于单一用户报告，封禁原因未获独立核实。已关闭。 |

## 4. 重要 PR 进展

**本次仅提供 5 条 PR，以下全部列出，不补足不存在的 10 条。** 所有条目均为 Closed；输入未提供合并状态，评论数为 `undefined`，不作讨论热度判断。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#12961 升级 ws 至 8.23.1](https://github.com/earendil-works/pi/pull/12961) | 针对 GHSA-37g9-w4hg-h9qr / CVE-2026-140009 更新依赖；摘要描述风险为自动 pong 响应无界增长导致的内存耗尽 DoS。 | **安全优先级高**：需进一步确认是否合并，以及哪些发布版本包含修复。 |
| [#12959 流式 Markdown 增量词法分析](https://github.com/earendil-works/pi/pull/12959) | 避免每个流式帧重新解析整段消息；摘要称原实现中 `marked` 占流式帧采样的 40% 以上。 | **性能重点**：面向长回答持续增长时的渲染开销；PR 明确仅部分处理 #6665。 |
| [#12962 为 coding agent 增加可恢复的手动重试](https://github.com/earendil-works/pi/pull/12962) | 标题指向失败后的手动重试能力，未提供实现摘要。 | 与近期自动重试遗漏、长任务中断问题相关；具体恢复语义仍需查看代码。 |
| [#12948 p4 模型搜索支持模糊匹配](https://github.com/earendil-works/pi/pull/12948) | 改善仅按单词前缀匹配的限制，例如让 `opus55` 能检索到 “Claude Opus 5.5”。 | 提升模型较多时的选择效率，并向终端模型选择器的搜索体验靠拢。 |
| [#12945 p4 增加个人语言偏好](https://github.com/earendil-works/pi/pull/12945) | 允许选择已安装语言，或跟随浏览器语言，并跨登录保留偏好。 | 推进国际化体验，减少多语言用户反复配置。 |

## 5. 功能需求趋势

### ① 长会话可靠性：从“能调用”转向“失败后能继续”
OAuth 刷新、临时过载、HTTP 499 和队列边界问题同时出现，说明错误分类、状态保留和恢复机制是本期集中反馈方向。  
相关：[OAuth 刷新 #12960](https://github.com/earendil-works/pi/issues/12960) · [过载重试 #12942](https://github.com/earendil-works/pi/issues/12942) · [HTTP 499 #12956](https://github.com/earendil-works/pi/issues/12956) · [队列滞留 #12941](https://github.com/earendil-works/pi/issues/12941)

### ② 上下文管理：更自动化，也更可控
需求覆盖常驻压缩指令、基于文件的自动裁剪，以及图片字节限制。社区希望减少手动维护上下文，同时保留任务约束并控制资源消耗。  
相关：[压缩指令 #12957](https://github.com/earendil-works/pi/issues/12957) · [文件式上下文裁剪 #12954](https://github.com/earendil-works/pi/issues/12954) · [图片资源上限 #12946](https://github.com/earendil-works/pi/issues/12946)

### ③ 扩展 API：需要更完整的编排控制面
开发者希望扩展能够构建一致的模型上下文、读取并修改消息队列，以及在中止时保留队列状态，反映出更复杂工作流的集成需求。  
相关：[上下文构建器 #12955](https://github.com/earendil-works/pi/issues/12955) · [队列读写 #12952](https://github.com/earendil-works/pi/issues/12952) · [中止语义 #12953](https://github.com/earendil-works/pi/issues/12953)

### ④ 模型与供应商接入：覆盖范围之外，更关注兼容质量
新增 Google AI Ultra 后，缓存、多模态消息立即成为反馈点；同时还有 Malibu 内置支持和无密钥扩展供应商的启动问题。  
相关：[Malibu #12958](https://github.com/earendil-works/pi/issues/12958) · [无密钥供应商启动 #12951](https://github.com/earendil-works/pi/issues/12951) · [Google 缓存 #12965](https://github.com/earendil-works/pi/issues/12965) · [纯图片消息 #12964](https://github.com/earendil-works/pi/issues/12964)

### ⑤ 会话与桌面体验：减少日常操作摩擦
会话文件加载容错、恢复列表时间精度，以及 macOS Electron 环境的 Dock 行为，体现了对基础使用体验的持续打磨需求。  
相关：[会话头容错 #12963](https://github.com/earendil-works/pi/issues/12963) · [恢复列表时间精度 #12943](https://github.com/earendil-works/pi/issues/12943) · [macOS Dock #12947](https://github.com/earendil-works/pi/issues/12947)

## 6. 开发者关注点

- **升级后优先验证真实工作流**：使用 Google AI Ultra 的开发者，应重点测试纯图片输入与长会话缓存表现，而非只确认登录和文本调用成功。参见 [#12964](https://github.com/earendil-works/pi/issues/12964)、[#12965](https://github.com/earendil-works/pi/issues/12965)。
- **长任务需要可观察、可恢复的失败处理**：反馈显示，认证刷新、重试匹配和队列交接都可能中断任务；应重点验证失败后是否保留有效状态、是否存在未消费消息。参见 [#12960](https://github.com/earendil-works/pi/issues/12960)、[#12956](https://github.com/earendil-works/pi/issues/12956)、[#12941](https://github.com/earendil-works/pi/issues/12941)。
- **多模态资源治理不能只看 token**：图片数据的持有和重复读取值得单独监测，尤其是在长会话和 durable 场景中。参见 [#12946](https://github.com/earendil-works/pi/issues/12946)。
- **安全修复与第三方接入合规应分别核查**：确认部署版本实际包含 `ws` 修复，同时审查第三方包对应服务的使用条款；Issue 或 PR 关闭本身不是安全或合规保证。参见 [#12961](https://github.com/earendil-works/pi/pull/12961)、[#12944](https://github.com/earendil-works/pi/issues/12944)。

**今日判断**：本期最值得跟踪的不是功能数量，而是新模型接入后的兼容质量，以及长会话在故障、上下文增长和扩展编排下的稳定性。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-10** · [GitHub 仓库](https://github.com/QwenLM/qwen-code)

## 1. 今日速览

Qwen Code 发布 **v0.29.8**，Web Shell 的 PR 状态展示进一步完善，可直接显示未解决审查线程数、合并就绪情况和草稿状态。社区开发重心集中在 **Hosted Harness 吞吐、会话加载与主线程性能**，同时推进 Workflow 状态恢复、工具执行结果协议及安全加固。多项相关修复已提交 PR，但仍处于开放状态，不能视为已随版本交付。

> **数据说明：**本日报仅依据所提供的快照；Release 正文有截断，PR 评论数字段缺失，因此不按 PR 讨论热度排名。Issue 的 CLOSED 状态不等同于已确认修复或发布。

## 2. 版本发布

| 版本 | 已知更新 | 开发者提示 |
|---|---|---|
| [v0.29.8](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.8) | Web Shell 的 PR 徽章和会话详情新增未解决审查线程数、合并就绪情况与草稿状态，且不增加额外 GitHub API 请求；对应 [PR #19564](https://github.com/QwenLM/qwen-code/pull/19564)。 | 更便于在会话内判断 PR 状态。其余发布亮点正文已截断，不作扩展解读。 |
| [v0.29.7-nightly.20261209.76d8fe5d](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7-nightly.20261209.76d8fe5d) | 可见摘要涉及冷启动 catalog sidecar 重试加固、ETag 未命中时复用组织标记，以及缓存键与 LRU 测试完善。 | 主要面向服务端缓存与冷启动可靠性。 |
| [TypeScript SDK v0.1.49](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.49) | 发布说明顶部列出捆绑 CLI **0.29.8**，但后续重复出现 CLI **0.29.7** 的描述。 | 发布说明存在重复或歧义，集成前建议核对实际安装包的 CLI 版本。 |

## 3. 社区热点 Issues

以下按影响面、优先级和讨论量综合选取。**所选 Issue 的 👍 均为 0**，当前反馈主要体现为评论、状态变化及关联实现。

| Issue | 状态 / 评论 | 为什么值得关注、社区反应 |
|---|---|---|
| [#19734：降低流式输出期间 Harness 主线程 CPU](https://github.com/QwenLM/qwen-code/issues/19734) | OPEN · P2 · 6 条 | 在所述测试负载下，输入达到每秒 4 个 Turn 时主线程饱和，完成速度落后于到达速度。与数据库侧优化并列为本批数据中讨论最多的问题，直接关系到服务吞吐。 |
| [#19733：降低每个驻留 Hosted Turn 的 MySQL 与 Java CPU](https://github.com/QwenLM/qwen-code/issues/19733) | OPEN · P2 · 6 条 | 同机部署时，数据库与 Java 服务成为稳态吞吐的重要限制。已有 [PR #19817](https://github.com/QwenLM/qwen-code/pull/19817) 尝试降低行锁竞争，讨论已进入具体实现阶段。 |
| [#19732：单 Harness 持续承载每秒 4 个冷 Turn](https://github.com/QwenLM/qwen-code/issues/19732) | OPEN · P2 · 3 条 | 当前报告基线为每秒 3 个冷 Turn，主线程是瓶颈；目标是持续达到每秒 4 个。已标记 `in-progress`，是值得跟踪的量化性能目标，而非已实现收益。 |
| [#19694：Responses API 下图片附件触发永久 400 循环](https://github.com/QwenLM/qwen-code/issues/19694) | OPEN · P1 · 3 条 | 用户报告 Web UI 将图片作为内部 `{type:"image"}` 数据段发送，导致会话无法恢复，需 `/clear`。影响多模态使用和会话连续性，优先级较高。 |
| [#19793：返回会话后 Workflow 开关持续“Syncing”](https://github.com/QwenLM/qwen-code/issues/19793) | OPEN · 3 条 | event-bus kernel 会话中，模式开关可能超过 20 秒仍不可用，影响核心交互。已有对应 [PR #19830](https://github.com/QwenLM/qwen-code/pull/19830)，尚待合入验证。 |
| [#19829：用原生文件遍历加速 GlobTool](https://github.com/QwenLM/qwen-code/issues/19829) | OPEN · P2 · 2 条 | 提议复用 Rust `ripgrep` 或扩展原生 helper，并保留 JavaScript 回退路径，目标是消除文件遍历导致的主线程停顿。目前仍为方案阶段。 |
| [#19755：短暂保留已分离会话，减少切换冷加载](https://github.com/QwenLM/qwen-code/issues/19755) | OPEN · P2 · 2 条 | 针对反复出现的 **1.3–3.9 秒**会话冷加载，建议增加有界的短时保温窗口。体现出用户对多会话切换延迟的明确诉求。 |
| [#19752：读取会话来源解析整个 JSONL，造成卡顿和 503](https://github.com/QwenLM/qwen-code/issues/19752) | CLOSED · P2 · 2 条 | 对 **188–378 MiB** 大型 transcript 的报告显示，操作耗时 **3–6.3 秒**，伴随重 GC 与 `503`。问题已关闭，但快照没有给出修复版本，重度用户仍需验证。 |
| [#19805：缺少 `capture:null` 导致 Harness 陷入恢复阻塞](https://github.com/QwenLM/qwen-code/issues/19805) | CLOSED · P1 · 2 条 | Tool v3 的 `not_started` 结果缺失字段，可能让 Hosted Harness 卡在 `recovery_blocked`。相关外部工作区分支仍有后续 [Issue #19823](https://github.com/QwenLM/qwen-code/issues/19823)，说明协议一致性检查尚未结束。 |
| [#19819：增加一等交付物、Turn 级工具上下文与 `resource_link`](https://github.com/QwenLM/qwen-code/issues/19819) | OPEN · 2 条 | 希望补齐嵌入宿主和 Web Shell 对交付产物、资源输入的支持。带有 `need-discussion` 标签，代表 Managed Agent 从运行基础设施走向完整应用集成的需求。 |

## 4. 重要 PR 进展

**以下 10 个 PR 在快照中均为 OPEN，尚不能视为已合入或已发布。**

| PR | 功能或修复内容 | 主要价值 |
|---|---|---|
| [#19817：减少事件摄取与消息物化之间的锁竞争](https://github.com/QwenLM/qwen-code/pull/19817) | 解耦后台消息投影与 Session 行，减少数据库锁竞争和事务开销；不修改 schema 或协议。 | 对应 #19733，改善 Hosted Turn 高负载下的数据库效率。 |
| [#19832：原生会话扫描器渐进退避与后台探测](https://github.com/QwenLM/qwen-code/pull/19832) | 将固定 60 秒冷却和前台恢复探测，改为共享渐进退避与后台恢复。 | 降低扫描器暂时故障对会话列表、恢复和搜索的干扰。 |
| [#19834：Worktree 增量快照与生命周期清理](https://github.com/QwenLM/qwen-code/pull/19834) | 引入 schema v3 增量快照、共享保留调度器和快照清理机制。 | 减少冗余归档，控制 daemon 长期运行时的磁盘增长。 |
| [#19830：同一会话重载后恢复 Workflow 状态](https://github.com/QwenLM/qwen-code/pull/19830) | 调整同会话重新附着时的初始配置读取，避免被 replay cursor 持续阻塞。 | 对应 #19793，修复模式开关长期停留在同步状态的问题。 |
| [#19831：补齐外部工作区拒绝结果的 `capture:null`](https://github.com/QwenLM/qwen-code/pull/19831) | 在文件放置路径的 Tool v3 `not_started` 结果中补齐字段。 | 对齐结果协议，补上恢复阻塞问题的后续分支。 |
| [#19818：正确处理 ignore 文件的 UTF-8 BOM](https://github.com/QwenLM/qwen-code/pull/19818) | 在解释首条规则前识别 BOM，保持嵌套 Git ignore 规则的目录作用域。 | 对应 [#19809](https://github.com/QwenLM/qwen-code/issues/19809)，避免首条规则失效、生成文件被错误发现。 |
| [#19837：IDE 发现、工作区配置隔离与代理诊断加固](https://github.com/QwenLM/qwen-code/pull/19837) | 移除旧共享临时目录 IDE 发现回退和未公开的 IDE stdio 传输，并强化相关隔离及安全指引。 | 收紧 IDE 集成与工作区配置的安全边界。 |
| [#19827：移除 OpenTUI 旧 Agent Loop](https://github.com/QwenLM/qwen-code/pull/19827) | OpenTUI 模型轮次统一使用共享循环，默认走 event-bus kernel。 | 减少多套执行循环带来的行为差异，但需关注迁移回归。 |
| [#19825：按流进展识别停滞，而非固定 15 分钟截断](https://github.com/QwenLM/qwen-code/pull/19825) | 以文本、推理和工具调用内容的实际增量衡量流式输出进展，替换固定生命周期上限。 | 区分长时间有效输出与真正停滞，改善长任务可靠性。 |
| [#19820：移动端 PR 决策详情与按需刷新](https://github.com/QwenLM/qwen-code/pull/19820) | 在 Web Shell 中呈现更多 PR 判断信息，并允许请求 daemon 侧最新快照。 | 支持手机端查看任务和判断 PR 状态，减少跳转 GitHub。 |

## 5. 功能需求趋势

### ① 性能优化由单点加速转向整条执行链路
需求同时覆盖 Harness 主线程、MySQL/Java、文件遍历和 MCP 进程资源。尤其是 [#19732](https://github.com/QwenLM/qwen-code/issues/19732) 的吞吐目标与 [#19828](https://github.com/QwenLM/qwen-code/issues/19828) 的跨 worktree MCP 进程池，显示社区正关注**并发运行的整体成本**，而非只看单次响应速度。

### ② 会话管理强调“少冷启动、少重复扫描、少无效轮询”
短时保温、批量 catalog 请求、ETag/304 复用和延长缓存有效期形成一致方向。代表需求包括 [#19755](https://github.com/QwenLM/qwen-code/issues/19755)、[#19750](https://github.com/QwenLM/qwen-code/issues/19750) 与 [#19754](https://github.com/QwenLM/qwen-code/issues/19754)。

### ③ Managed Agent 需要更完整的宿主集成接口
除会话与 Turn 执行外，社区希望获得调用方指定 session ID、交付物和资源链接等能力，便于嵌入现有产品。参见 [#19726](https://github.com/QwenLM/qwen-code/issues/19726) 与 [#19819](https://github.com/QwenLM/qwen-code/issues/19819)。

### ④ Web Shell 向移动办公与多会话操作深化
需求既包括移动端默认折叠输入框，也包括切换会话后的状态一致性。说明社区不仅需要“手机能打开”，还要求阅读空间和交互稳定性。参见 [#19771](https://github.com/QwenLM/qwen-code/issues/19771) 与 [#19793](https://github.com/QwenLM/qwen-code/issues/19793)。

**本批数据中，性能与会话管理明显占据主导；未见足够证据表明新增模型支持是当天主要需求方向。**

## 6. 开发者关注点

- **升级后要验证真实工作负载，而不只看版本号。** v0.29.8 相关反馈涉及大型会话读取卡顿和 channel worker 心跳超时；对应 Issue 虽已关闭，仍应核对修复落点。参见 [#19752](https://github.com/QwenLM/qwen-code/issues/19752)、[#19756](https://github.com/QwenLM/qwen-code/issues/19756)。
- **错误后的会话可恢复性是高优先级痛点。** 图片输入造成持续 400、Tool v3 结果不完整导致恢复阻塞，都会让单次故障演变为会话不可用。参见 [#19694](https://github.com/QwenLM/qwen-code/issues/19694)、[#19805](https://github.com/QwenLM/qwen-code/issues/19805)。
- **原生加速必须配套可靠回退和准确诊断。** 社区既希望使用原生文件遍历，也要求扫描器不可用时报告真实原因，避免误导排障。参见 [#19829](https://github.com/QwenLM/qwen-code/issues/19829)、[#19717](https://github.com/QwenLM/qwen-code/issues/19717)。
- **安全边界仍需持续排查边缘输入。** 模型生成的问题文本可能触及原型键读取风险，路径包含性判断也有遗留用法待统一。参见 [#19716](https://github.com/QwenLM/qwen-code/issues/19716)、[#19695](https://github.com/QwenLM/qwen-code/issues/19695)。
- **自动化测试需要区分偶发失败与真实缺陷。** Web Shell 键盘导航测试出现不稳定反馈，明确要求先通过同提交重跑判断性质，而不是直接“稳定化”掩盖问题。参见 [#19765](https://github.com/QwenLM/qwen-code/issues/19765)。

**总体判断：**今天的主要进展不是大规模新增功能，而是围绕高并发、长会话与持续运行场景补齐性能和可靠性。近期最值得持续跟踪的是 Harness 吞吐优化、会话扫描与缓存策略，以及 event-bus kernel 统一后的交互回归。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-10**

> **数据口径**：输入来源标注为 `Hmbown/DeepSeek-TUI`，但所提供的 Issue、PR 和发布内容均指向 `codewhale-hq/Codewhale`，下文沿用日报名称，并使用条目实际对应的链接。部分记录的更新时间为 12 月 9 日，作为本批次关联动态纳入，不严格计入当日新增。

## 1. 今日速览

Codewhale **v0.10.5** 发布，重点扩展 Agent 工作看板、计划产物保存、Git worktree 生命周期管理及沙箱配置能力。与此同时，标记为 **v0.10.6** 的工作明显转向可靠性：会话恢复、保存状态提示、发布校验与原生平台验证成为重点。

模型接入方面，Google AI Ultra 的认证、推理与计费隔离正在规划中，Nodecode 则已有新增提供商的开放 PR；这些均不应视为已经上线。

## 2. 版本发布

### [v0.10.5：Codewhale v0.10.5](https://github.com/codewhale-hq/Codewhale/releases/tag/v0.10.5)

根据提供的发布说明片段，本次主要更新包括：

- **统一 Agent Board**：通过 `/dashboard` 查看 Agent 工作看板。
- **计划产物保存**：支持保存 Plan Mode 产物，并通过 `/view-plan` 查看。
- **Worktree 管理**：引入 `.codewhale/worktrees.toml` 与 `/worktree` 生命周期管理。
- **Fleet 项目上下文与任务看板**：扩展项目级工作组织能力。
- **命名式 OS 沙箱配置**：通过 `.codewhale/sandbox.toml` 管理沙箱配置档案。

**分析**：产品正从终端对话工具向项目级 Agent 工作台扩展。发布说明片段已截断，以上不代表完整更新清单。

## 3. 社区热点 Issues

本次选取 **10 条技术相关 Issue**，排除已关闭的医疗账单广告条目。以下议题均为 **OPEN、0 评论、0 👍**；当前更适合视为维护者及自动化系统提出的工程重点，尚不能据此判断社区讨论热度。

| Issue | 核心内容与重要性 | 当前反馈与进展 |
|---|---|---|
| [#7755 会话恢复丢失工具卡片](https://github.com/codewhale-hq/Codewhale/issues/7755) | **P1**。恢复逻辑仅重建 `update_plan` 和 `show_data`，读取、Shell、编辑、MCP、搜索等工具记录无法正常展示，影响历史工作可追溯性。 | 已有对应修复 PR [#7745](https://github.com/codewhale-hq/Codewhale/pull/7745)，尚未合并。 |
| [#7752 Work 投影待处理被误报为保存失败](https://github.com/codewhale-hq/Codewhale/issues/7752) | **P1**。会话持久化写入已成功，但待处理的 Work/to-do 投影可能触发“近期工作未保存”警告，容易造成数据丢失恐慌。 | 维护者提供了 v0.10.5 会话实例，待修复。 |
| [#7757 强化发布资格校验与签名验证](https://github.com/codewhale-hq/Codewhale/issues/7757) | **P1**。要求发布门禁验证精确提交 SHA 的完整资格信号，避免仅凭部分 CI 成功即放行，并强化编译内置密钥的签名验证。 | 已列入 v0.10.6，属于发布链路可靠性重点。 |
| [#7756 验证原生 Windows、Android/Termux 与 ACP 行为](https://github.com/codewhale-hq/Codewhale/issues/7756) | 补足托管跨平台 CI 无法证明的真实运行环境行为，包括 Windows 版本、架构及安装路径。 | 当前是验证任务，不代表相关平台已发现故障或已通过验证。 |
| [#7753 发布前安装并执行最终 npm 包](https://github.com/codewhale-hq/Codewhale/issues/7753) | **P2**。要求测试真正将上传的打包产物，而不只是本地包装器或相近构建，降低“测试通过、发布包不可用”的风险。 | 已列入 v0.10.6，待落实最终产物验证。 |
| [#7759 夜间安全扫描无法完成研判](https://github.com/codewhale-hq/Codewhale/issues/7759) | 默认 GitHub 凭据缺少告警访问权限，且未配置 `GITHUB_CODEWHALE_SECURITY_PAT`，导致安全告警无法读取与分类。 | 自动化机器人报告；这是扫描可见性缺口，**不是已确认漏洞报告**。 |
| [#7750 Google AI Ultra 接入总跟踪](https://github.com/codewhale-hq/Codewhale/issues/7750) | 规划通过 Connect with Gemini，让个人 Ultra 订阅用户使用独立的第三方月度奖励配额池。 | 属于 readiness 跟踪议题，尚不能视为正式支持。 |
| [#7749 Google AI Ultra 登录与退出体验](https://github.com/codewhale-hq/Codewhale/issues/7749) | 规划 CLI/TUI 登录、Unpaid Terms 提示、授权到期及断开连接流程，关系到接入体验和用户知情同意。 | 与 Google 提供商现有 API Key 认证并行设计。 |
| [#7748 Gemini 配额传输与计费隔离](https://github.com/codewhale-hq/Codewhale/issues/7748) | 计划使用 Interactions API 的 `createPerUserQuota`，并严格隔离 Ultra OAuth 凭据与付费 Gemini API Key，防止计费路径混用。 | 当前为引擎层功能需求，尚无已完成实现的证据。 |
| [#7747 Google OAuth PKCE 与 DPoP](https://github.com/codewhale-hq/Codewhale/issues/7747) | 规划 PKCE、RFC 9449 ES256 DPoP，将刷新令牌绑定至授权主机，是订阅配额接入的安全基础。 | 属于 runtime 层认证实现工作。 |

## 4. 重要 PR 进展

**本批数据仅提供 4 条 PR，全部列出，不补足至 10 条。** 四条均为 OPEN；评论数为 `undefined`，无法据此判断讨论活跃度。

### [#7745 修复恢复会话时的工具卡片展示](https://github.com/codewhale-hq/Codewhale/pull/7745)
- **作者**：SparkofSpike
- 修复 `/resume` 仅恢复两类工具卡片、其他 `tool_use` 块被静默丢弃的问题。
- **价值**：直接对应 Issue #7755，是当前最值得关注的用户可感知可靠性修复。
- **状态**：开放中，不能视为已随 v0.10.5 修复。

### [#7760 新增 Nodecode 提供商描述配置](https://github.com/codewhale-hq/Codewhale/pull/7760)
- **作者**：ThomShark
- 增加 OpenAI 兼容的 Nodecode 内置提供商，包含别名、`NODECODE_API_KEY`、默认模型 `nodecode-cyber-v1` 及模型发现接口。
- **价值**：扩展开箱即用的模型服务选择，减少手工配置成本。

### [#7758 飞书桥接依赖升级](https://github.com/codewhale-hq/Codewhale/pull/7758)
- **作者**：dependabot[bot]
- 将 `/integrations/feishu-bridge` 的 `protobufjs` 从 **7.6.5** 升至 **7.6.6**。
- **价值**：维持集成依赖更新；现有摘要未说明是否对应特定安全修复。

### [#7751 同步 v0.10.5 已发布记录](https://github.com/codewhale-hq/Codewhale/pull/7751)
- **作者**：Hmbown，由发布流程生成
- 将网站发布记录更新为 v0.10.5，合并后使主分支 `check:latest-release` 检查恢复通过。
- **价值**：保持发布状态与网站记录一致，不涉及新增运行时功能。

## 5. 功能需求趋势

以下是本批 Issue 反映的**工程关注方向**，不等同于社区投票排名：

1. **订阅型模型接入成为显著方向**  
   Google AI Ultra 占据四条关联 Issue，覆盖总跟踪、认证 UX、推理传输与安全认证，说明接入需求已经从“新增模型”延伸至完整账户与配额生命周期。  
   参考：[#7750](https://github.com/codewhale-hq/Codewhale/issues/7750)、[#7749](https://github.com/codewhale-hq/Codewhale/issues/7749)、[#7748](https://github.com/codewhale-hq/Codewhale/issues/7748)、[#7747](https://github.com/codewhale-hq/Codewhale/issues/7747)。

2. **会话状态一致性与历史可追溯性优先级上升**  
   恢复后工具记录缺失、保存状态误报均被标为 P1，核心诉求是让用户能够信任长期、多工具会话的保存与恢复。  
   参考：[#7755](https://github.com/codewhale-hq/Codewhale/issues/7755)、[#7752](https://github.com/codewhale-hq/Codewhale/issues/7752)。

3. **发布验证从“构建通过”转向“交付产物可用”**  
   精确 SHA、完整 CI 信号、最终 npm 包执行测试和原生环境验证共同指向更严格的交付质量门槛。  
   参考：[#7757](https://github.com/codewhale-hq/Codewhale/issues/7757)、[#7753](https://github.com/codewhale-hq/Codewhale/issues/7753)、[#7756](https://github.com/codewhale-hq/Codewhale/issues/7756)。

4. **安全关注覆盖认证、计费与运维可见性**  
   除令牌绑定和计费隔离外，安全扫描权限配置本身也暴露出待补齐的运行保障环节。  
   参考：[#7747](https://github.com/codewhale-hq/Codewhale/issues/7747)、[#7748](https://github.com/codewhale-hq/Codewhale/issues/7748)、[#7759](https://github.com/codewhale-hq/Codewhale/issues/7759)。

## 6. 开发者关注点

- **恢复后的工作上下文必须完整**：工具卡片缺失会削弱调试、审查和接续工作的效率；建议持续关注 [#7745](https://github.com/codewhale-hq/Codewhale/pull/7745) 的合并与发布状态。
- **错误提示必须区分真实写入失败与派生状态延迟**：目前保存警告可能夸大风险，排障时需区分主会话持久化与 Work 投影状态。参考 [#7752](https://github.com/codewhale-hq/Codewhale/issues/7752)。
- **跨平台支持需要原生运行证据**：对 Windows、Android/Termux 使用者而言，交叉构建成功不等于目标环境可用。参考 [#7756](https://github.com/codewhale-hq/Codewhale/issues/7756)。
- **订阅配额与付费 API 的边界必须明确**：Google 接入的关键不仅是能登录，还包括不会误用付费密钥、授权可撤销及条款提示清晰。参考 [#7748](https://github.com/codewhale-hq/Codewhale/issues/7748)、[#7749](https://github.com/codewhale-hq/Codewhale/issues/7749)。

**今日判断**：v0.10.5 扩展了 Agent 工作流能力，而后续版本的关键看点，是能否同步补齐状态可靠性、发布验证和新提供商接入的安全边界。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*