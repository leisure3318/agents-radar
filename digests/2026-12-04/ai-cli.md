# AI CLI 工具社区动态日报 2026-12-04

> 生成时间: 2026-12-04 11:39 UTC | 覆盖工具: 9 个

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
**日期：2026-12-04｜基于所提供的社区动态摘要**

> **口径说明：**以下分析未独立核验仓库。部分工具提供全天更新总量，部分仅提供样本数量，不能直接视为统一口径排名；PR 的 CLOSED 状态不等于已合并，Issue 关闭也不代表修复已发布。Pi、DeepSeek TUI 的来源名称与条目目标仓库不一致，相关归属需进一步核实。

## 一、生态全景

AI CLI 正从单一终端助手，扩展为连接 **IDE、桌面端、云环境和多代理任务的开发入口**。功能竞争仍在继续，但今日社区反馈更集中于可靠性：任务能否启动、状态是否可信、权限是否生效，以及失败后能否恢复。MCP、ACP、SDK 与结构化事件成为重要集成层，竞争焦点逐渐从“支持多少工具”转向“接口契约是否完整一致”。与此同时，模型退役、上下文压缩和多会话持久化暴露出新的维护负担，企业采用需要更重视版本验证、权限治理和数据恢复能力。

## 二、各工具活跃度对比

| 工具 | 今日 Issue 更新数 | 今日 PR 更新数 | Release 情况 | 今日主要方向 |
|---|---:|---:|---|---|
| **Claude Code** | 50；提供30条摘要 | 0 | 无 | 数据安全、多会话归属、跨端环境及更新兼容 |
| **OpenAI Codex** | 50；提供30条摘要 | 29；提供20条摘要 | **9个**：0.174.0正式版及8个预览版 | Cloud入口、任务连续性、MCP与事件契约 |
| **Gemini CLI** | 5 | 8 | **1个nightly** | 模型识别、退役模型替换、编辑与压缩正确性 |
| **GitHub Copilot CLI** | 5 | 0 | **2个补丁版** | 终端显示、模型兼容、沙箱错误反馈 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所给窗口内无活动 |
| **OpenCode** | 35；提供30条摘要 | 50；提供20条摘要 | 无 | AI SDK、原生交互、ACP、数据与权限可靠性 |
| **Pi** | 9* | 5* | 无 | 本地模型预算、重试、工具类型与状态一致性 |
| **Qwen Code** | 14 | 33；提供20条记录 | **3个**：正式版、nightly、TS SDK各1个 | Managed Agent权限、TLS/mTLS、Rust检索与索引 |
| **DeepSeek TUI／Codewhale*** | 1 | 3 | 无 | 多角色成本统计、记忆文档、搜索后端 |

\* Pi与DeepSeek TUI为所提供条目数量；Pi部分条目的更新时间为12月3日，严格24小时归属仍需核验。  
**不宜仅以发版数比较迭代强度：**Codex包含密集预览版本，Gemini nightly与前一天使用相同哈希后缀，Qwen则包含独立SDK制品。

## 三、共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **多会话、多代理的状态管理** | Claude Code、Codex、OpenCode、Qwen Code、Codewhale | 从会话定位、任务归属，到历史搜索、子代理审批和角色成本归因。并行能力扩大后，组织与追踪成为必要配套。 |
| **失败恢复与长期运行可靠性** | Codex、OpenCode、Pi、Copilot CLI、Gemini CLI | 流断开、调度器停摆、上游错误不重试、认证循环及重复压缩，说明“能执行一次”不足以满足长期任务。 |
| **MCP／ACP与工具契约完整性** | Claude Code、Codex、Copilot CLI、OpenCode、Qwen Code、Pi | 覆盖MCP配置和目录刷新、OAuth请求头、Schema必填项、ACP能力委托、模型目录与类型声明。集成故障往往发生在协议边界，而非模型推理本身。 |
| **权限策略与安全边界** | Claude Code、Codex、OpenCode、Qwen Code、Copilot CLI、Gemini CLI | 既要防止危险文件操作、权限配置失效，也要减少正常开发被误拦截。方向是更准确、可解释、可撤销的授权，而非简单增加确认次数。 |
| **模型生命周期与上下文管理** | Gemini CLI、Copilot CLI、Pi、OpenCode | 新模型能力识别、旧模型退役后的恢复、输出预算裁剪和压缩后模型保持，正在成为工具层的长期维护责任。 |

**最值得优先处理的交集是数据与状态完整性。**Claude Code的数据覆盖报告、OpenCode的危险删除与撤销恢复报告，潜在影响明显高于其评论数量；这些仍是用户报告，不能据此认定存在普遍缺陷。

## 四、差异化定位分析

以下为基于当日开发重点的判断，不代表各产品的完整定位。

| 工具 | 功能侧重与技术路线信号 | 更匹配的用户／场景 |
|---|---|---|
| **Claude Code** | 围绕Desktop、VS Code、移动远程入口整合工作流；当前重点是跨端配置与会话状态一致性 | 重度多会话、跨设备和IDE协作用户 |
| **Codex** | 正式版明确强化终端到Cloud的启动与恢复；PR同时推进TUI连续性、SDK事件和管理策略 | 本地与云端任务混合使用、需要自动化集成的团队 |
| **Gemini CLI** | 当日改动集中于模型能力识别、编辑算法、diff解析和压缩收敛 | 更关注核心CLI行为正确性及模型适配的用户 |
| **Copilot CLI** | 补丁式改善终端交互与模型兼容，同时面临企业MCP认证和第三方提供商契约问题 | 关注终端体验、企业认证及多提供商接入的用户 |
| **OpenCode** | 同时推进`@opencode/ai`底层SDK、Provider抽象、原生客户端及ACP协同 | 需要可扩展SDK、自定义Provider、IDE深度集成的开发者 |
| **Pi** | 强调可组合SDK、Code Mode、工具类型及本地模型预算控制 | 本地模型用户、扩展作者和需要细粒度控制的工程师 |
| **Qwen Code** | Managed Agent、权限控制面、TLS/mTLS与Rust会话处理并行推进 | 企业托管、嵌入式宿主和受策略管理的多代理场景 |
| **DeepSeek TUI／Codewhale** | 样本呈现Fleet多角色度量、记忆架构及可选搜索后端方向 | 关注多角色编排和执行成本归因的用户；归属需核实 |
| **Kimi Code CLI** | 本日无活动证据 | 不宜据单日静默推断定位或发展状态 |

## 五、社区热度与成熟度

### 1. 活跃度呈现不同类型

- **问题反馈最集中：Claude Code、Codex。**两者均有50条Issue更新，但不能将其等同于50个新增缺陷或更高故障率，用户规模与反馈习惯均未知。
- **代码侧更新最密集：OpenCode、Qwen Code。**分别有50和33条PR更新，Codex为29条；反映出较强工程活动，但不等于相应数量的合并或交付。
- **发布节奏最显著：Codex。**1个正式版和8个预览版体现活跃发布流程；Qwen同时交付CLI与SDK，Copilot则以补丁修整为主。

### 2. 互动热度总体有限

展示样本中，Codex容量问题最高为**7条评论**，OpenCode撤销问题为**5条**；Claude Code展示Issue最高仅**2条**。当前更适合按潜在影响和复现质量筛选问题，而非用评论、点赞形成“社区共识”排名。

### 3. 成熟度应拆分评估

- **能力扩张信号：**Codex的Cloud工作流、OpenCode的SDK、Qwen的Managed Agent较突出。
- **治理需求增强：**更新策略、权限撤销、凭证隔离、TLS和管理限制进入日常议题，说明工具正在被用于更复杂的组织环境。
- **生产可靠性仍需逐项验证：**数据恢复、后台任务存活、状态持久化和协议一致性均存在反馈，不能从发版频率直接推导成熟度。

## 六、值得关注的趋势信号

### 1. 并行Agent的瓶颈正在从执行能力转向状态可信度
会话错位、归档不可见、任务停止却仍显示active，都意味着用户可能基于错误状态做决策。  
**参考价值：**选型测试应加入多任务切换、断线重连、后台异常和会话归属验证，而不只评估单任务编码成绩。

### 2. 模型升级已成为工具链兼容性工程
Gemini CLI的新模型识别、Copilot的退役模型压缩失败、Pi的上下文预算问题，说明模型更换可能影响辅助流程，而不仅是主对话。  
**参考价值：**升级测试需覆盖压缩、重试、工具Schema和会话恢复；新模型“可选择”不代表已完整适配。

### 3. 权限管理正走向完整生命周期
Qwen的Skill白名单、子代理审批和暂存规则清理，与OpenCode的权限配置反馈共同表明，授权需要覆盖继承、生效、重连及撤销。  
**参考价值：**企业应验证实际执行边界，而非只审查配置文件；默认采用最小权限与隔离工作区。

### 4. SDK与协议契约将影响生态竞争力
Codex的JSON事件、OpenCode的工具流、Pi的类型声明和Copilot的Schema反馈，反映下游应用越来越依赖机器可读的稳定语义。  
**参考价值：**集成团队应建立契约测试，检查文件移动、取消状态、最终答案和错误退出码，避免“界面正常、自动化失真”。

### 5. 成本治理开始下沉到角色与会话层
Codewhale的角色级成本统计、Claude的effort配置反馈，以及Pi的输出预算问题，体现资源控制正在变得更细。  
**参考价值：**评估Agent系统时，应追踪每任务、每角色的成本、延迟和失败重试，而不只比较Token单价。

---

**决策结论：**今日最强的共同信号不是“谁新增功能最多”，而是AI CLI正在承担更完整、更长期的开发流程。技术选型宜分两层：先按云端协同、SDK扩展或企业托管等场景筛选，再以**数据安全、权限实效、失败恢复和接口稳定性**作为生产准入条件。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-04｜基于所提供的 20 条 PR 与 15 条 Issue**

> **数据说明：**所有展示的 PR 评论数均为 `undefined`、👍 均为 0，因此无法验证其热度排名或“评论活跃”程度。下文按**关联 Issue 的讨论信号、影响范围及功能价值**筛选重点，而非严格按 PR 评论数排名。展示的 PR 均为 **OPEN**，没有已合并或明确标记为 Draft 的记录。

## 1. 热门 Skills 排行

以下为值得重点关注的 8 个 Skill/PR：

| Skill / PR | 功能与改进 | 社区关注焦点 | 当前状态 |
|---|---|---|---|
| **1. skill-creator：触发评测可靠性** [PR #1298](https://github.com/anthropics/skills/pull/1298) | 隔离评测任务，处理 Windows 子进程管道及运行时异常，避免错误评分。 | **最有明确讨论支撑的工具链议题**：触发率为零的 [Issue #556](https://github.com/anthropics/skills/issues/556) 有 13 条评论；并发 UUID 串扰的 [Issue #1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论。核心是“评测失败不能被当作 Skill 不触发”。 | OPEN |
| **2. webapp-testing：安全启动测试服务** [PR #1980](https://github.com/anthropics/skills/pull/1980) | 调整 `with_server.py` 的服务启动方式，避免使用 `shell=True`。 | PR 指向用户或 Agent 命令进入系统 Shell 的命令注入风险；需要兼顾安全性与原有命令链的兼容性。 | OPEN |
| **3. docx：修订接受与输出验证** [PR #1792](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时返回错误，并检查输出文件是否仍含修订标记。 | 从“脚本运行结束”升级为“结果确实正确”。另有 [Issue #2018](https://github.com/anthropics/skills/issues/2018) 报告 XML 损坏，说明文档完整性值得重点关注。 | OPEN |
| **4. mcp-builder：MCP 2.x 兼容** [PR #1742](https://github.com/anthropics/skills/pull/1742) | 适配 `streamable_http_client` 新名称及自定义 HTTP Header 配置方式。 | MCP SDK 升级后的接口兼容与认证请求头配置，直接影响连接脚本能否运行。 | OPEN |
| **5. xlsx：外部链接风险识别** [PR #2019](https://github.com/anthropics/skills/pull/2019) | 识别工作表作用域命名及别名间接引用的外部链接。 | 修复风险检查的漏报，增强复杂工作簿重算前的检查可靠性。 | OPEN |
| **6. Notion 规格转实施 / 简历量化审计** [PR #1245](https://github.com/anthropics/skills/pull/1245) | 一次提交两个 Skill；摘要重点介绍将 Notion 产品或技术规格拆成任务、验收标准和进度计划。 | 代表从“生成内容”走向“连接需求与执行”的工作流方向；简历审计部分缺少足够摘要，暂不展开判断。 | OPEN |
| **7. md2video-audio：文档转有声视频** [PR #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经 Marp 等工具转为演示内容及带配音的 MP4。 | 打通文档、幻灯片、配音和视频的内容生产链；“零成本”和成片质量仍需实际验证。 | OPEN |
| **8. Pyxel：复古游戏开发** [PR #525](https://github.com/anthropics/skills/pull/525) | 支持 Python 复古游戏创建、调试，以及无界面输入驱动运行和画面检查。 | 特色是同时覆盖开发与验证，而非仅生成游戏代码；PR 自 3 月开放，11 月仍有更新。 | OPEN |

## 2. 社区需求趋势

### ① 信任与治理是讨论最集中的问题
[Issue #492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论、3 个 👍** 居展示列表首位，关注社区 Skill 使用 `anthropic/` 命名空间可能造成的官方身份混淆。

**需求指向：**来源标识、官方与社区内容区分、权限边界和审计能力。治理型 Skill 提案 [Issue #412](https://github.com/anthropics/skills/issues/412) 也体现这一方向，但其状态为 CLOSED，**不能据此推断已经落地**。

### ② 企业需要共享、分发与生命周期管理
[Issue #228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个 👍**，要求组织内直接共享 Skill，替代手动下载、聊天传文件和逐人上传。

这首先是**平台分发能力需求**，并非新增一个 Skill 就能解决。重复安装问题 [Issue #189](https://github.com/anthropics/skills/issues/189)（6 条评论、9 个 👍）进一步说明，去重与安装一致性同样重要。

### ③ Skill 创建与触发需要可验证，而不是“看起来可用”
零触发率的 [Issue #556](https://github.com/anthropics/skills/issues/556)、并发误判的 [Issue #1352](https://github.com/anthropics/skills/issues/1352)，以及描述缺少“何时使用”的 [Issue #2064](https://github.com/anthropics/skills/issues/2064)，共同指向：

**更可靠的触发评测、可操作的描述规范，以及明确区分运行错误与真实未触发。**

### ④ 长任务需要紧凑记忆与质量关卡
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，尝试压缩长期 Agent 状态；[质量关卡提案 #1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，提出任务前校准、对抗审查和交付验证。

这是展示数据中较明确的**新 Skill 方向**：让 Agent 更持续、更节省上下文，也更能自查交付质量。[Issue #1487](https://github.com/anthropics/skills/issues/1487) 报告单次注入约 156k tokens，则反映了上下文成本问题。

### ⑤ 文档需求从“能生成”转向“不会破坏、可以验收”
[DOCX XML 损坏问题 #2018](https://github.com/anthropics/skills/issues/2018) 与 [修订验证 PR #1792](https://github.com/anthropics/skills/pull/1792) 表明，文档自动化的重点正在落到文件完整性、错误报告和结果验证。

**边界判断：**当前展示的 Issues 对“代码审查”“测试生成”没有足够直接的讨论证据，不宜将其列为已证实的主要热点。

## 3. 高潜力待合并 Skills

由于缺失 PR 评论数据，以下是**优先观察清单**，不代表已确认评论活跃，也不能预测近期一定合并。

| 待合并 PR | 潜力依据 | 主要不确定性 |
|---|---|---|
| **[skill-creator 评测修复 #1298](https://github.com/anthropics/skills/pull/1298)** | 对应多条高讨论度评测问题，影响所有依赖触发评估与描述优化的 Skill 作者。 | 最后更新为 9 月；缺少维护者审核及测试结果信息。 |
| **[webapp-testing 安全修复 #1980](https://github.com/anthropics/skills/pull/1980)** | 安全影响明确，修改目标集中。 | 需要验证替换 Shell 执行后，现有启动命令是否仍兼容。 |
| **[docx 结果验证 #1792](https://github.com/anthropics/skills/pull/1792)** | 针对“失败却报告成功”的实际交付风险，价值直接。 | LibreOffice 超时及不同修订标记场景仍需回归验证。 |
| **[Notion 规格转实施 #1245](https://github.com/anthropics/skills/pull/1245)** | 新增 Skill 中业务闭环较清晰，将需求文档连接到执行任务。 | 一个 PR 包含两个不同领域 Skill，且没有审核进展证据。 |
| **[Pyxel 游戏开发 #525](https://github.com/anthropics/skills/pull/525)** | 创建、调试、运行和验证链路完整，11 月仍有更新。 | 已开放较长时间，不能把持续更新等同于即将合并。 |

## 4. Skills 生态洞察

**当前社区最集中的诉求不是“再多几个 Skill”，而是让 Skills 来源可信、触发可测、团队可共享、交付可验证——从功能集合升级为可靠的执行基础设施。**（代表议题：[信任边界 #492](https://github.com/anthropics/skills/issues/492)、[组织共享 #228](https://github.com/anthropics/skills/issues/228)、[触发评测 #556](https://github.com/anthropics/skills/issues/556)）

---

# Claude Code 社区动态日报｜2026-12-04

> 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)。过去 24 小时共有 50 条 Issue 更新，本文依据提供的 30 条摘要分析；用户报告不代表官方已确认的问题。

## 一、今日速览

今日无新 Release，也无更新的 PR，社区反馈主要集中在**数据安全、桌面端多会话管理与跨平台集成可靠性**。其中，一起用户报告的 300GB 以上数据覆盖事件值得优先核查；Windows MCP 配置失败、macOS 登录循环及桌面端更新受阻，也可能直接阻断开发流程。整体讨论量仍低，所展示 Issue 最高仅 2 条评论，尚不足以判断问题的普遍程度。

## 二、社区热点 Issues

以下按潜在影响与开发工作流相关性筛选，并非单纯按评论数排序。**10 条均处于 OPEN 状态**；现有数据未提供评论正文，无法判断维护者是否已确认或开始处理。

| Issue | 核心问题与重要性 | 社区反应 |
|---|---|---|
| **[ #113960：同步操作疑似覆盖 300GB+ 数据](https://github.com/anthropics/claude-code/issues/113960)** | 用户称执行同步操作时，疑似因路径错误导致跨盘数据覆盖。涉及不可逆数据损失，应优先核查实际命令、路径解析和覆盖保护；目前不能据摘要确认根因。 | **2 评论，0 👍**，为展示样本中评论最多的条目之一。 |
| **[ #113957：macOS `/login` 流程陷入循环](https://github.com/anthropics/claude-code/issues/113957)** | 邮件、验证码页面与终端提示的措辞和操作预期不一致，用户无法完成登录。认证入口故障会直接阻断工具使用。 | **2 评论，0 👍**，与数据覆盖报告并列评论数最高。 |
| **[ #113964：Windows VS Code 添加 MCP 服务失败](https://github.com/anthropics/claude-code/issues/113964)** | 扩展 `/mcp` 对话框报 `unknown option '--scope'`。值得检查扩展调用参数与实际 CLI 的兼容性，影响外部工具接入。 | **1 评论，0 👍**，尚无足够信息确认影响版本范围。 |
| **[ #113976：终端标题无法对应实际会话](https://github.com/anthropics/claude-code/issues/113976)** | Windows 多会话场景下，Agent 视图提示会话“运行在另一个终端”，却无法定位具体标签页。削弱并行任务的可追踪性。 | **1 评论，0 👍**，当前仍是少量反馈。 |
| **[ #113940：Windows 新会话 effort 总被保存为 high](https://github.com/anthropics/claude-code/issues/113940)** | 用户报告 Desktop 中 Opus 5.5 的新会话预设无法按预期保留 effort 配置。关系到会话行为一致性及推理资源控制。 | **1 评论，0 👍**；模型与配置行为均来自用户报告。 |
| **[ #113989：后台任务显示在错误会话中](https://github.com/anthropics/claude-code/issues/113989)** | macOS Desktop 多会话下，任务出现在非发起会话的面板中。影响任务归属判断，尤其不利于多 worktree 并行开发；尚不能据此认定存在执行隔离问题。 | **0 评论，0 👍**，待复现与进一步核实。 |
| **[ #113987：移动端发起远程会话缺失环境变量](https://github.com/anthropics/claude-code/issues/113987)** | 用户报告 Remote Control 会话未加载桌面端保存的环境。可能导致依赖环境变量的构建、认证或工具调用失败。 | **0 评论，0 👍**，跨设备复现范围待确认。 |
| **[ #113968：用户目录为跨盘符号链接时更新受阻](https://github.com/anthropics/claude-code/issues/113968)** | Windows Desktop 的内置 Claude Code 更新被 `PLANT_DETECTED` 阻断。对迁移用户目录或使用特殊磁盘布局的环境有实际影响。 | **0 评论，0 👍**；标记为 `has repro`、`regression`，值得跟进复现细节。 |
| **[ #113971：禁用更新后仍出现服务端界面切换](https://github.com/anthropics/claude-code/issues/113971)** | 用户称 macOS Desktop 在策略禁用更新后，Code 标签页仍被服务端切换为新版。涉及企业变更控制、策略边界与文档一致性。 | **0 评论，0 👍**；带 `regression` 标签，尚无官方结论。 |
| **[ #113980：项目迁移后失去浏览器访问能力](https://github.com/anthropics/claude-code/issues/113980)** | 用户称升级项目格式后，原有 Chrome 工作流不可用且无法回退。虽标记为功能请求，但反映出迁移兼容性和能力保留问题。 | **0 评论，0 👍**，迁移范围及替代路径尚不明确。 |

## 三、重要 PR 进展

过去 24 小时内，提供的数据中**没有更新的 Pull Request**，因此没有可列出的 10 项重要 PR，也无法据此判断上述问题的修复进度。

跟踪入口：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)。

## 四、功能需求趋势

以下为所提供样本中的主题归纳，不代表全部 50 条 Issue 的完整统计或投票排名。

- **多会话组织与可观测性**  
  用户需要更清晰的会话层级、任务归属和长对话导航，而不只是增加并行会话数量。代表需求包括[移动侧会话归属 #113979](https://github.com/anthropics/claude-code/issues/113979)、[项目线程分栏 #113972](https://github.com/anthropics/claude-code/issues/113972)和[长对话导航器 #113970](https://github.com/anthropics/claude-code/issues/113970)。

- **远程开发的资源与环境管理**  
  需求同时指向“空闲时少占资源”和“跨端启动保持环境一致”：包括[挂起空闲 SSH 会话以释放内存 #113986](https://github.com/anthropics/claude-code/issues/113986)，以及[远程会话环境变量缺失 #113987](https://github.com/anthropics/claude-code/issues/113987)。

- **IDE 内完整的工具与视觉反馈闭环**  
  除了 MCP 接入可靠性，用户也希望直接在 VS Code 对话中查看截图和工具输出图片，减少界面开发时的上下文切换。参见[内联图片渲染 #113983](https://github.com/anthropics/claude-code/issues/113983)与[MCP 配置失败 #113964](https://github.com/anthropics/claude-code/issues/113964)。

- **浏览器权限的细粒度控制**  
  用户希望减少重复审批，同时保持明确的授权边界，例如为内置浏览器增加[“本会话允许”选项 #113967](https://github.com/anthropics/claude-code/issues/113967)。[迁移后浏览器能力丢失 #113980](https://github.com/anthropics/claude-code/issues/113980)则提示能力连续性同样重要。

- **国际化输入与界面可读性**  
  反馈覆盖[乌尔都语听写 #113978](https://github.com/anthropics/claude-code/issues/113978)、[韩语首字输入异常 #113975](https://github.com/anthropics/claude-code/issues/113975)和[反引号内容高亮 #113988](https://github.com/anthropics/claude-code/issues/113988)。其中乌尔都语需求获得 **1 个 👍**，但样本互动量不足以形成热度排名。

## 五、开发者关注点

1. **高风险文件操作需要更强的防误写保障。**  
   数据覆盖报告提示开发者：对同步、覆盖及跨盘操作，应核对最终路径并保留备份；工具侧则值得评估预览与二次确认机制。这是风险建议，并非已确认的修复方案。  
   关联：[ #113960](https://github.com/anthropics/claude-code/issues/113960)

2. **并行 Agent 的瓶颈正在显现为“状态是否可信”。**  
   会话定位困难与任务显示错位，都会增加误判操作对象的风险。会话标识、终端定位和任务归属需要一致呈现。  
   关联：[ #113976](https://github.com/anthropics/claude-code/issues/113976)、[ #113989](https://github.com/anthropics/claude-code/issues/113989)

3. **跨端环境与配置应具有可预测性。**  
   远程会话缺失环境变量、effort 预设未按预期保留，反映出开发者对“同一配置、稳定生效”的依赖。  
   关联：[ #113987](https://github.com/anthropics/claude-code/issues/113987)、[ #113940](https://github.com/anthropics/claude-code/issues/113940)

4. **企业部署需要明确的更新和迁移边界。**  
   本地更新策略、服务端功能开关、目录符号链接及项目格式迁移，都可能改变工作环境。开发者需要清晰的兼容说明与回退路径。  
   关联：[ #113971](https://github.com/anthropics/claude-code/issues/113971)、[ #113968](https://github.com/anthropics/claude-code/issues/113968)、[ #113980](https://github.com/anthropics/claude-code/issues/113980)

5. **自动化失败必须能被机器正确识别。**  
   有报告指出，两个仓库维护脚本通过 `.catch(console.error)` 记录异常后仍以状态码 0 退出，可能使 CI 将失败误判为成功。该问题标记为 `has repro`，适合维护者优先验证。  
   关联：[ #113984](https://github.com/anthropics/claude-code/issues/113984)

**今日判断：** 当前样本更值得关注的是可靠性与工作流完整性，而非新功能发布；优先跟踪数据安全、会话状态归属及更新兼容性问题的复现与官方回应。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**2026-12-04｜数据来源：[openai/codex](https://github.com/openai/codex)**

## 1. 今日速览

Codex 发布 **0.174.0 正式版**，重点是从终端启动、恢复 Cloud 对话，并按项目记住云环境选择；与此同时，0.176.0 系列预览版密集更新。社区反馈集中在**模型容量报错、Windows 桌面工作流阻塞，以及工具调用与长任务稳定性**。PR 动向则覆盖远程环境状态感知、TUI 流式回复、CLI/SDK 事件完整性和 MCP 扩展能力。

> **统计口径：**过去 24 小时共有 50 条 Issue、29 条 PR 更新，本报依据提供的 30 条 Issue 和 20 条 PR 摘要筛选。所展示 Issue 均为 OPEN；PR 均标记为 CLOSED，但未提供合并状态，**不能据此认定已合并或发布**。PR 评论数缺失，不作热度比较。

## 2. 版本发布

### [0.174.0 正式版](https://github.com/openai/codex/releases/tag/rust-v0.174.0)

已明确披露的新增能力：

- 使用 `codex --cloud` 启动 Cloud 对话。
- 使用 `codex resume --cloud` 恢复 Cloud 对话。
- 使用 `--env <ENV_ID>` 为新对话选择环境，终端会记住各项目的环境选择。

**开发者意义：**减少本地终端与云端任务之间的切换成本，让项目与执行环境的关联更持久。发布摘要还提及联合浏览本地与 Cloud 任务，但原文被截断，具体范围有待完整说明确认。

### 预览版更新

- **0.176.0-alpha.1～alpha.6**：共 6 个版本；所给说明仅包含版本号，无法判断具体功能变化。[最新 alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.6)
- **0.175.0-alpha.27、alpha.28**：同样未提供详细变更说明。[alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.27) · [alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.28)

## 3. 社区热点 Issues：10 项重点关注

以下按讨论热度与开发影响综合选取；评论数不等同于受影响用户规模。

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| [#65639 模型持续提示容量不足](https://github.com/openai/codex/issues/65639) | Windows 11 Pro 用户报告 “Selected model is at capacity”。直接影响基础可用性，需要区分容量、配额和连接问题。 | **7 评论、0 👍**，是展示样本中讨论最多的一项；另有多条同类报告。 |
| [#65653 Windows 桌面端严重性能下降](https://github.com/openai/codex/issues/65653) | 报告环境包含 Clash Verge、系统代理与 VPN。值得关注代理链路与客户端性能之间的关系，但尚不能确认因果。 | **3 评论、1 👍**；展示样本中少数获得点赞的反馈。 |
| [#65632 新建 Work 对话无法发送](https://github.com/openai/codex/issues/65632) | 新会话发送按钮禁用、Enter 无效，已有 Work 对话正常。阻断新任务入口，也为问题定位提供了明确对照。 | **2 评论、0 👍**；另有相似报告，显示并非单条孤立反馈。 |
| [#65677 Linux 启动时 SIGILL 崩溃](https://github.com/openai/codex/issues/65677) | 报告称显式设置 `CODEX_SQLITE_HOME` 后可避免退出码 132。包含可复现诊断线索，对定位启动故障有价值。 | **2 评论、0 👍**；绕过方式来自报告者，尚非已确认的通用修复。 |
| [#65625 正常质量验证触发安全拦截](https://github.com/openai/codex/issues/65625) | Windows＋WSL2 本地开发中的软件质量与契约验证被报告为网络安全防护误判，影响常规工程流程。 | **2 评论、0 👍**；CLI 和 VS Code 中也出现相关误判反馈。 |
| [#65658 Windows MSIX 沙箱启动失败](https://github.com/openai/codex/issues/65658) | 涉及 `CreateProcessWithLogonW` 错误 1920，以及报告者称 `windows.sandbox = "unelevated"` 未被遵循。关联执行可靠性与配置一致性。 | **1 评论、0 👍**；报告提供了桌面包与内置 CLI 版本信息。 |
| [#65666 MCP 工具目录未刷新](https://github.com/openai/codex/issues/65666) | 服务端新增第七个工具后，当前对话仍不可用。影响动态扩展工具的发现与使用，提示会话内缓存失效值得检查。 | **1 评论、0 👍**；当前仍待进一步验证影响范围。 |
| [#65652 CLI 工具操作反复失败](https://github.com/openai/codex/issues/65652) | CLI 0.173.0 用户报告确定性工具操作失败，并怀疑模型可靠性回退。对自动化开发任务的可预测性影响较大。 | **1 评论、0 👍**；“回退”属于报告者判断，尚无结论。 |
| [#65623 Plan 模式写计划时断流](https://github.com/openai/codex/issues/65623) | macOS 用户称仓库分析完成、开始输出计划时稳定断连。故障阶段明确，适合针对流式输出生命周期排查。 | **1 评论、0 👍**；报告称连续两天复现。 |
| [#65676 JSON 文件移动事件缺少目标路径](https://github.com/openai/codex/issues/65676) | `apply_patch` 移动文件后，`codex exec --json` 仅报告旧路径更新，SDK 消费方无法区分移动与原地修改。 | **0 评论、0 👍**；讨论尚少，但对 IDE、文件同步及 SDK 集成具有直接影响。 |

## 4. 重要 PR 进展：10 项值得跟踪

**以下 PR 均显示 CLOSED，是否合并、进入哪个版本，所给数据无法确认。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#65679 向模型报告远程环境中断](https://github.com/openai/codex/pull/65679) | 依据实际连接状态判断远程环境是否可用，避免把“已选中”当成“已就绪”。 | 减少模型在失联环境上继续规划或等待的风险。 |
| [#65646 TUI 切换线程时保持回复流](https://github.com/openai/codex/pull/65646) | 导航期间保持运行中线程的订阅，避免返回时缺失部分回复。 | 改善多线程任务切换的连续性。 |
| [#65665 切换任务后释放闲置启动会话](https://github.com/openai/codex/pull/65665) | 成功打开已有任务后，隐藏并卸载未使用的空白启动会话。 | 减少 Agents 列表噪声及无用会话驻留。 |
| [#65659 在 Agent Center 查找并恢复归档任务](https://github.com/openai/codex/pull/65659) | 非 Cloud 历史搜索纳入归档任务，包括空查询场景。 | 提升任务历史的可发现性与恢复能力。 |
| [#65606 JSON 事件保留消息阶段](https://github.com/openai/codex/pull/65606) | 在模型提供阶段信息时，为已完成的 `agent_message` 输出可选 `phase` 字段。 | 帮助消费者区分过程说明、部分答案与最终答案。 |
| [#65650 拒绝 review 中无效的输出 schema 参数](https://github.com/openai/codex/pull/65650) | 对 `codex exec review --output-schema` 明确报错，并引导使用受支持的调用方式。 | 避免参数被接受却静默忽略，降低流水线误判。 |
| [#65608 为扩展服务器加入出站 MCP 请求钩子](https://github.com/openai/codex/pull/65608) | 允许扩展为 MCP 请求附加上下文，包括协议协商阶段，同时保留 Codex 管理的元数据与认证信息。 | 扩展 MCP 集成能力与请求级上下文传递。 |
| [#65600 保留 MCP 表单整数精度](https://github.com/openai/codex/pull/65600) | 避免整数边界和默认值转成 `f64` 后发生舍入。 | 防止大整数输入被错误接受或拒绝。 |
| [#65609 初始化会话时执行 `allow_local` 限制](https://github.com/openai/codex/pull/65609) | 当 `allow_local = false` 时拒绝设备上的会话初始化，包括使用远程环境的会话。 | 强化管理策略与实际执行行为的一致性。 |
| [#65680 延迟工具命名空间支持仅名称提示](https://github.com/openai/codex/pull/65680) | 增加可选 `omit_tool_namespace_descriptions`，缩减提示中的工具命名空间说明，同时保留完整目录供工具搜索使用。 | 降低工具提示占用的上下文空间。 |

## 5. 功能需求趋势

### ① 可用性与长任务稳定性优先于新增能力
容量错误出现在多个报告中，也有用户称界面显示仍有充足额度。这说明社区需要的不只是重试，而是**更明确的容量、配额、连接状态区分**；但当前证据不足以认定这些报告有同一根因。  
参考：[#65626](https://github.com/openai/codex/issues/65626)、[#65629](https://github.com/openai/codex/issues/65629)、[#65655](https://github.com/openai/codex/issues/65655)。

### ② Windows 工作流完整性
需求集中在发送入口、附件读取、沙箱启动和本地项目工具连续性，而非单一界面缺陷。用户期待新建会话后仍能可靠访问原有工程环境。  
参考：[#65661](https://github.com/openai/codex/issues/65661)、[#65656](https://github.com/openai/codex/issues/65656)、[#65668](https://github.com/openai/codex/issues/65668)。

### ③ 安全检查需要更准确、更可解释
本地验证、正常开发和只读代码审查均出现被报告为误判的案例，覆盖桌面端、CLI 和 VS Code。核心方向是减少正常任务误拦截，并改善解释和反馈路径，而不是削弱安全机制。  
参考：[#65625](https://github.com/openai/codex/issues/65625)、[#65673](https://github.com/openai/codex/issues/65673)、[#65654](https://github.com/openai/codex/issues/65654)。

### ④ 工具生态需要实时同步与完整事件语义
MCP 工具目录更新不及时、文件移动事件信息不足，都表明集成方越来越依赖稳定的缓存刷新和事件契约。  
参考：[#65666](https://github.com/openai/codex/issues/65666)、[#65676](https://github.com/openai/codex/issues/65676)。

### ⑤ 会话与修改结果需要更可控
用户希望逐轮查看 diff、按轮撤销，同时减少项目继承意外、归档操作失败及跨设备项目不一致。  
参考：[#65648](https://github.com/openai/codex/issues/65648)、[#65681](https://github.com/openai/codex/issues/65681)、[#65642](https://github.com/openai/codex/issues/65642)、[#65628](https://github.com/openai/codex/issues/65628)。

## 6. 开发者关注点

- **故障诊断信息不足：**容量报错、停顿和流断开难以自行区分。提交反馈时应优先保留客户端/运行时版本、任务阶段、网络配置及额度显示，便于定位。[#65629](https://github.com/openai/codex/issues/65629)、[#65649](https://github.com/openai/codex/issues/65649)
- **长任务的执行与资源清理可靠性：**除工具操作失败外，还有衍生 Node.js 进程未及时终止、内存占用过高的报告，值得持续观察。[#65652](https://github.com/openai/codex/issues/65652)、[#65678](https://github.com/openai/codex/issues/65678)
- **系统安全告警应独立核查：**Windows Defender 对生成的 PowerShell 命令发出检测告警；仅凭 Issue 不能认定是误报或真实恶意行为，不宜直接关闭防护绕过。[#65670](https://github.com/openai/codex/issues/65670)
- **自动化集成要验证事件契约：**依赖文件移动、消息阶段或结构化 review 输出的应用，应分别测试字段完整性与参数支持情况，不要假设 CLI 各子命令语义一致。[#65676](https://github.com/openai/codex/issues/65676)、[PR #65606](https://github.com/openai/codex/pull/65606)、[PR #65650](https://github.com/openai/codex/pull/65650)

**今日判断：**Cloud 工作流入口正在增强，但社区当前更迫切的诉求仍是“任务能稳定开始、持续执行、正确结束”。对生产使用者而言，版本验证、故障可观测性和集成契约测试，应优先于追逐预览版能力。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-04

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本次样本包含 1 个 Release、5 条 Issue、8 条 PR；不足 10 条的栏目按实际数量列出，不补充未提供的信息。**Closed 不等于已合并或已修复**，下文严格区分状态。

## 1. 今日速览

今日重点是**模型兼容性与核心工具可靠性**：社区报告 Gemini 4 模型被识别为旧模型、内部工具仍引用已退役模型，并分别提交了修复 PR。其他改进集中在编辑空行异常、差异统计、自动压缩收敛、会话删除错误传播及命令安全误报；同时发布了新的 nightly，但现有发布信息不足以确认具体修复已进入该版本。

## 2. 版本发布

### [v0.73.0-nightly.20261204.gd2d10b90a](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261204.gd2d10b90a)

- **类型**：nightly 预发布版本。
- **更新内容**：提供的数据仅包含版本发布及自动版本号更新，未列出具体功能或修复。
- **值得注意**：与前一天 nightly 的版本名相比，提交哈希后缀均为 `gd2d10b90a`，不能仅凭日期更新判断存在代码变化。

相关链接：[完整版本对比](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261203.gd2d10b90a...v0.73.0-nightly.20261204.gd2d10b90a) · [版本更新 PR #30605](https://github.com/google-gemini/gemini-cli/pull/30605)

## 3. 社区热点 Issues

当前仅提供 5 条 Issue，其中 4 条有实质性技术内容。所有条目均带有 `status/need-triage` 标签，互动量较低，尚不能据此判断为广泛共识。

| Issue | 重要性与影响 | 社区反应及状态 |
|---|---|---|
| **[#30606：编辑工具回退策略改变空行](https://github.com/google-gemini/gemini-cli/issues/30606)** | 当 `old_string` 以换行结尾且精确匹配失败时，flexible、regex、fuzzy 回退策略可能增删编辑块周围的空行。影响自动修改的可预测性，并可能产生额外 diff。 | **Open**；2 条评论、0 👍，是本批 Issue 中评论最多的一条；提供的数据中未见对应 PR。 |
| **[#30613：Gemini 4 被当作旧模型处理](https://github.com/google-gemini/gemini-cli/issues/30613)** | 报告称多个模型能力检查将 `gemini-4-*` 识别为 Gemini 2.5 之前的旧模型。核心问题是模型识别逻辑可能导致能力配置降级，而非单纯的名称显示错误。 | **Open**；1 条评论、0 👍；已有对应修复 [PR #30614](https://github.com/google-gemini/gemini-cli/pull/30614)。 |
| **[#30615：内部工具仍引用退役模型](https://github.com/google-gemini/gemini-cli/issues/30615)** | 内部 Pro 工具别名及重复 Issue 分诊组件仍硬编码 `gemini-3-pro-preview`。模型生命周期变化可能影响循环检测、聊天压缩等辅助流程。 | **Open**；1 条评论、0 👍；已有替换模型引用的 [PR #30616](https://github.com/google-gemini/gemini-cli/pull/30616)。 |
| **[#30611：diff 统计漏计自增、自减代码](https://github.com/google-gemini/gemini-cli/issues/30611)** | `getDiffStatFromPatch()` 可能把涉及 `++counter;`、`--counter;` 的合法代码变更误认作补丁头，导致增删行统计不准确。 | **Closed**；1 条评论、0 👍；关联 [PR #30612](https://github.com/google-gemini/gemini-cli/pull/30612) 也已关闭，但数据未说明是否合并。 |
| **[#30604：teste](https://github.com/google-gemini/gemini-cli/issues/30604)** | 无摘要，无法判断具体诉求，不作为技术热点依据。 | **Open**；1 条评论、0 👍。原始创建和更新日期均为 12 月 3 日，是否属于严格的过去 24 小时窗口需进一步核验。 |

## 4. 重要 PR 进展

本次共 8 条 PR，其中 6 条 Open、2 条 Closed；未提供合并状态及有效评论数，因此不评价审查热度。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| **[#30614：识别 Gemini 4 模型](https://github.com/google-gemini/gemini-cli/pull/30614)** | Open | 新增 `isGemini4Model`，更新能力检查，使 `gemini-4-*`、`gemini-4.*` 等模型按现代模型处理。是今日新模型兼容性的核心改动。 |
| **[#30616：替换已退役的内部模型引用](https://github.com/google-gemini/gemini-cli/pull/30616)** | Open | 将循环检测复核、聊天压缩别名及 `TriageDuplicates` 中的 `gemini-3-pro-preview` 替换为 `gemini-3.1-pro-preview`。 |
| **[#30610：为低收益自动压缩增加收敛保护](https://github.com/google-gemini/gemini-cli/pull/30610)** | Open | 针对压缩后上下文几乎没有减少、却可能重复触发压缩的问题，引入收敛兜底机制，改善长会话稳定性。 |
| **[#30609：传播会话删除中的非 ENOENT 错误](https://github.com/google-gemini/gemini-cli/pull/30609)** | Open | 避免会话文件及附属产物删除时，仅记录而不向上传播 `EACCES`、`EPERM` 等错误，让上层能够感知删除失败。 |
| **[#30608：降低命令安全检测误报](https://github.com/google-gemini/gemini-cli/pull/30608)** | Open | 调整不可信上下文标记检查，减少 `/dev/null`、只读系统二进制及 `grep -e` 等正常命令触发警告的情况。 |
| **[#30612：增强 diff 分块解析](https://github.com/google-gemini/gemini-cli/pull/30612)** | Closed | 通过更稳健的 hunk 跟踪区分补丁头与代码内容，针对 `++`、`--` 相关变更漏计问题；是否合并未知。 |
| **[#30617：升级 fast-xml-parser](https://github.com/google-gemini/gemini-cli/pull/30617)** | Closed | Dependabot 提议将依赖从 `5.8.0` 升至 `5.12.1`。当前数据未说明关闭原因、是否合并，也未提供足够信息认定为安全修复。 |
| **[#30605：更新 nightly 版本号](https://github.com/google-gemini/gemini-cli/pull/30605)** | Open | 自动将版本号更新为 `0.73.0-nightly.20261204.gd2d10b90a`，属于发布流程维护。 |

## 5. 功能需求趋势

基于全部 5 条 Issue，今日更明显的是**兼容性与正确性修复需求**，而非新增交互功能：

1. **新模型支持与模型生命周期管理**  
   4 条实质性 Issue 中有 2 条涉及模型：既要正确识别新一代模型，也要及时清理已退役模型引用。模型适配需要覆盖内部辅助调用，而不只是主对话入口。  
   相关：[模型识别 #30613](https://github.com/google-gemini/gemini-cli/issues/30613) · [退役模型引用 #30615](https://github.com/google-gemini/gemini-cli/issues/30615)

2. **自动编辑的确定性与最小改动**  
   编辑回退策略不应顺带改变无关空行。这类需求直接关系到生成补丁是否易审查、是否产生格式噪声。  
   相关：[编辑空行异常 #30606](https://github.com/google-gemini/gemini-cli/issues/30606)

3. **代码变更统计的准确性**  
   diff 解析需要区分补丁语法与真实代码，避免合法的自增、自减语句影响统计结果。  
   相关：[diff 统计异常 #30611](https://github.com/google-gemini/gemini-cli/issues/30611)

本批 Issue **未体现 IDE 集成等方向的明确需求**；样本较小，不宜外推为整个社区的长期偏好。

## 6. 开发者关注点

- **升级模型后，能力识别不能静默降级。** 应关注模型家族识别、能力检查及内部工具默认模型是否同步更新。  
  [Issue #30613](https://github.com/google-gemini/gemini-cli/issues/30613) · [PR #30616](https://github.com/google-gemini/gemini-cli/pull/30616)

- **自动编辑应只修改目标内容。** 对尾随换行、缩进不匹配及回退匹配策略的边界测试尤为重要。  
  [Issue #30606](https://github.com/google-gemini/gemini-cli/issues/30606)

- **长会话需要明确的收敛机制。** 低收益压缩不能仅以“token 没有增加”作为成功标准，避免反复执行却无法有效缩减上下文。  
  [PR #30610](https://github.com/google-gemini/gemini-cli/pull/30610)

- **失败必须可感知，警告必须可信。** 会话删除不应吞掉权限错误；安全检测也应减少对正常命令的重复误报。  
  [PR #30609](https://github.com/google-gemini/gemini-cli/pull/30609) · [PR #30608](https://github.com/google-gemini/gemini-cli/pull/30608)

**后续重点观察**：模型兼容性 PR 是否合并、编辑空行问题是否出现修复，以及上述改动何时明确进入发布版本。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-04**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**  
*范围：所提供的过去 24 小时数据。Release 说明存在截断，以下仅总结可确认内容。*

## 1. 今日速览

过去 24 小时发布了 **2 个补丁版本**，重点涉及终端透明背景、模型追问展示、限流时间显示及沙箱错误反馈。社区新增或更新的 **5 条 Issue 中，4 条仍开放、1 条已关闭**，主要关注会话恢复、MCP 认证兼容性、内存异常和工具 Schema 一致性；同期没有 PR 更新记录。  
来源：[版本发布](https://github.com/github/copilot-cli/releases) · [Issues](https://github.com/github/copilot-cli/issues)

## 2. 版本发布

### [v1.0.121-2](https://github.com/github/copilot-cli/releases/tag/v1.0.121-2)
- **模型兼容性**：修复 Gemini 等模型使用大写字段类型时，后续追问无法显示的问题。
- **限流提示**：距当前时间至少 24 小时的限流重置时间改为按本地时区显示，而非 UTC。
- **后台子代理**：包含 `/restart` 后保留后台子代理可用性的修复，但原始说明被截断，具体适用条件尚不完整。

### [v1.0.121-1](https://github.com/github/copilot-cli/releases/tag/v1.0.121-1)
- **新增透明背景设置**：在 `/settings` 中启用 `transparentBackground`，可在使用 GitHub 主题时保留终端背景与透明效果。
- **沙箱错误反馈**：路径批准流程会立即报告沙箱启动失败，并保持当前会话的沙箱策略不变。
- 原始说明中另有插件相关条目，但内容不完整，暂不展开。

## 3. 社区热点 Issues

*本次数据仅有 5 条 Issue，全部列出，不补足至 10 条。当前互动量较低，下列排序依据潜在影响，而非讨论热度。*

| Issue | 核心问题与重要性 | 社区反应与状态 |
|---|---|---|
| [#5673 模型退役后会话卡死](https://github.com/github/copilot-cli/issues/5673) | 长会话切换到新模型时触发 `model_switch` 上下文压缩，但压缩仍调用已退役模型，返回 `400 model_not_supported`。涉及模型生命周期变化下的会话恢复能力。 | **已关闭**；1 条评论、0 👍。所给数据未说明关闭原因，不能据此确认已发布修复。 |
| [#5672 AHP 会话内存增长与认证循环](https://github.com/github/copilot-cli/issues/5672) | 用户报告 Windows x64、v1.0.120 打开 AHP 托管会话后，内存在 2–3 秒内从约 500 MB 增至超过 800 MB，并出现大量 `auth_change`／遥测同意相关日志。可能影响远程会话可用性。 | **开放，待分诊**；0 条评论、0 👍。这是对已关闭 #5577 的继续反馈，说明报告者仍可复现。 |
| [#5674 MCP OAuth 发现忽略配置请求头](https://github.com/github/copilot-cli/issues/5674) | `mcp-config.json` 中的请求头用于普通 MCP 请求，却未用于 OAuth 发现请求。在要求每次请求携带密钥头的 API 网关后，认证发现可能失败。 | **开放，待分诊**；0 条评论、1 👍，是本批唯一获得点赞的 Issue。 |
| [#5670 内置 edit 工具 Schema 缺少必填参数](https://github.com/github/copilot-cli/issues/5670) | v1.0.120 向 OpenAI 兼容提供商声明的 `edit` Schema 仅要求 `path`，实际执行却要求 `old_str` 和 `new_str`。接口声明与运行时校验不一致，可能导致工具调用失败。 | **开放**；0 条评论、0 👍。尚无维护者反馈信息。 |
| [#5671 推理展示控制失效](https://github.com/github/copilot-cli/issues/5671) | 用户报告 `showReasoning`／Ctrl+T 无法在 `collapsed`、`groups` 层级展开已完成的推理；必须切至 `details`，同时展开所有工具调用。影响终端输出的可读性与信息筛选。 | **开放**；0 条评论、0 👍。带有配置和终端渲染标签。 |

## 4. 重要 PR 进展

过去 24 小时提供的数据中，**没有更新的 PR**，因此无可列出的重要进展，也无法将本次发布修复对应到具体代码变更。  
链接：[仓库 Pull Requests](https://github.com/github/copilot-cli/pulls)

## 5. 功能需求趋势

本批样本以缺陷反馈为主，以下是反映出的改进方向，**不代表已形成广泛社区共识**：

- **会话生命周期与恢复能力**：模型退役、上下文压缩和远程会话连接都可能成为会话不可用的触发点，值得优先关注失败后的恢复路径。参考：[#5673](https://github.com/github/copilot-cli/issues/5673)、[#5672](https://github.com/github/copilot-cli/issues/5672)。
- **企业集成与协议兼容性**：MCP OAuth 请求头传递，以及 OpenAI 兼容接口的工具 Schema，需要与实际运行行为保持一致。参考：[#5674](https://github.com/github/copilot-cli/issues/5674)、[#5670](https://github.com/github/copilot-cli/issues/5670)。
- **终端显示的精细控制**：透明背景设置已经落地，但推理内容与工具详情的独立展示仍存在反馈，说明用户需要更细粒度的信息密度控制。参考：[v1.0.121-1](https://github.com/github/copilot-cli/releases/tag/v1.0.121-1)、[#5671](https://github.com/github/copilot-cli/issues/5671)。

## 6. 开发者关注点

- **升级后仍需验证具体复现场景**：AHP 内存与认证循环问题被报告在 v1.0.120 仍存在；本次已提供的发布说明未明确提及该问题，不能假定新补丁已解决。参考：[#5672](https://github.com/github/copilot-cli/issues/5672)。
- **配置与接口契约必须可信**：配置了请求头却未覆盖认证发现、符合 Schema 的参数却被执行层拒绝，会增加集成与排障成本。参考：[#5674](https://github.com/github/copilot-cli/issues/5674)、[#5670](https://github.com/github/copilot-cli/issues/5670)。
- **错误应及时暴露，且避免破坏会话状态**：沙箱启动失败的即时反馈是积极改进；模型退役后的会话卡死则提示仍需加强异常恢复。参考：[v1.0.121-1](https://github.com/github/copilot-cli/releases/tag/v1.0.121-1)、[#5673](https://github.com/github/copilot-cli/issues/5673)。
- **可观察性不应以输出噪声为代价**：查看推理内容不应强制展开所有命令、读文件和编辑记录。参考：[#5671](https://github.com/github/copilot-cli/issues/5671)。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-04

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)。统计窗口内有 35 条 Issue、50 条 PR 更新；本文基于所提供的 30 条 Issue 和 20 条 PR 摘要筛选。**PR 的 CLOSED 状态不等于已合并，Issue 关闭也不代表修复已发布。**

## 1. 今日速览

过去 24 小时无新 Release，开发动态集中在 **`@opencode/ai` 能力完善、原生 CLI/TUI 交互修正和 Desktop 可访问性**。用户侧最值得警惕的是会话撤销可能导致消息不可恢复、自动化调度器异常后停止运行，以及权限配置未按预期生效等报告；这些问题的重要性高于当前讨论热度。

## 2. 社区热点 Issues

以下按潜在影响与开发者相关性筛选，而非单纯按评论数排序。

| Issue | 核心问题与重要性 | 社区反应与状态 |
|---|---|---|
| **[#68216：TUI 撤回可能不可逆删除消息](https://github.com/anomalyco/opencode/issues/68216)** | 报告称 v2.4.4 中，双击 Esc 撤回及暂存撤销的两条路径可能物理删除会话消息，使 `/redo` 无法恢复。涉及会话数据完整性，应优先关注。 | **OPEN，5 条评论**，为展示样本中评论最多的 Issue；标记为高严重性、模拟复现。 |
| **[#68140：SQLite 瞬时错误使自动化调度器停止](https://github.com/anomalyco/opencode/issues/68140)** | 调度器可能在一次数据库错误后永久停止工作，而错过的任务仍显示 active、`runCount 0`，缺少明确错误提示，影响无人值守任务可靠性。 | **OPEN，3 条评论**，标记已复现；报告环境为 v2.4.3、macOS。 |
| **[#68218：含工具调用的步骤未保存回答正文](https://github.com/anomalyco/opencode/issues/68218)** | 工具调用和 reasoning 被保存，但正文缺失，最终以空 `stop` 结束；所有读取存储记录的客户端都可能看不到答案。 | **OPEN，2 条评论**，处于分诊阶段；需区分生成问题与持久化问题。 |
| **[#68156：防止危险磁盘删除](https://github.com/anomalyco/opencode/issues/68156)** | 用户报告代理执行删除操作时发生严重数据损失，提出加强保护。潜在影响极高，但提供的摘要不足以确认根因和影响范围。 | **CLOSED，2 条评论**；仍带分诊标签，关闭原因未提供，不能据此认定风险已解除。 |
| **[#68214：`run --auto` 忽略当前 agents 权限配置](https://github.com/anomalyco/opencode/issues/68214)** | 报告称 `agents.<id>.permission` 被忽略，而已弃用的 `agent.<id>` 生效。涉及自动执行场景的权限边界与配置迁移一致性。 | **CLOSED，1 条评论**；未提供修复版本，建议依赖该配置的开发者验证实际行为。 |
| **[#68181：自动压缩后意外切换会话模型](https://github.com/anomalyco/opencode/issues/68181)** | 轮次前的自动压缩使用 `opencode/big-pickle`，且后续会话继续使用该模型，可能改变输出质量、模型选择预期及工作流一致性。 | **CLOSED，2 条评论**；摘要未说明关闭原因或交付版本。 |
| **[#68234：附件图片预览无法通过键盘打开](https://github.com/anomalyco/opencode/issues/68234)** | 图片缺少可聚焦预览控件，键盘用户无法用 Tab、Enter 或 Space 操作；共享 composer 意味着修复可能同时影响 Desktop 与 Web。 | **OPEN，3 条评论**，标记模拟复现；已有对应修复 [PR #68238](https://github.com/anomalyco/opencode/pull/68238)。 |
| **[#68191：标签页按当前目录过滤](https://github.com/anomalyco/opencode/issues/68191)** | 请求新增 `tabs.scope: "location"`，仅展示当前目录的会话，减少多项目并行开发时的标签噪声。 | **OPEN，3 条评论、1 个 👍**；是展示样本中获得点赞的功能请求。 |
| **[#68166：归档会话挤占 Inbox 的最近列表](https://github.com/anomalyco/opencode/issues/68166)** | 列表先取最新 50 条根会话但未过滤归档状态，可能使未归档会话消失，影响高频使用者的会话发现与管理。 | **OPEN，2 条评论**，标记已复现；报告指出了具体查询路径。 |
| **[#68223：ACP 委托客户端文件与终端能力](https://github.com/anomalyco/opencode/issues/68223)** | 请求在客户端声明能力时，将文件读写和 shell 操作交给 ACP 客户端，而不是私有 core server 执行，关系到 IDE 集成的一致性。 | **OPEN，1 条评论**；与同日多项 ACP 体验请求共同构成明确的集成需求。 |

## 3. 重要 PR 进展

> PR 评论数字段均为 `undefined`，无法据此判断讨论热度。以下重点呈现变更内容及当前状态。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| **[#68242：Provider 内置 models.dev 数据](https://github.com/anomalyco/opencode/pull/68242)** | OPEN | 为 `openai()`、`anthropic()`、`opencode()` 携带 models.dev 聊天模型目录，推动 SDK 的模型发现与配置能力。 |
| **[#68233：OpenCode Provider 扩展 API 格式覆盖](https://github.com/anomalyco/opencode/pull/68233)** | CLOSED | 将 `@opencode/ai` 中的 `opencode()` 从仅服务 decisions，扩展到网关提供且 SDK 已支持的其他 API 格式。 |
| **[#68231：自定义 API、托管工具与结构化输出完善](https://github.com/anomalyco/opencode/pull/68231)** | CLOSED | 涉及自定义 Provider、循环中的托管工具、结构化输出流及 `AI.layer`，反映 SDK 发布前的真实程序验证正在推进。 |
| **[#68230：工具参数流与循环工具答案修正](https://github.com/anomalyco/opencode/pull/68230)** | CLOSED | 针对公开的 `ai.stream` / `ai.loop` 路径，改进工具参数流处理，并补全循环中的工具答案。 |
| **[#68232：结构化输出与其他工具同轮运行时正确结束](https://github.com/anomalyco/opencode/pull/68232)** | CLOSED | 修正隐藏的 `generate_object` 与其他工具在同一步执行时，schema loop 的答案收尾行为。 |
| **[#68239：`ai.loop` 类型接受托管工具](https://github.com/anomalyco/opencode/pull/68239)** | CLOSED | 放宽此前要求工具必须有 `execute` 的类型约束，使 Provider 托管工具能被正确表达。 |
| **[#68238：键盘打开附件图片预览](https://github.com/anomalyco/opencode/pull/68238)** | OPEN | 对应 Issue #68234，为原本仅支持点击的图片缩略图补齐键盘交互，是明确的可访问性修复。 |
| **[#68250：权限命令列表显示滚动条](https://github.com/anomalyco/opencode/pull/68250)** | CLOSED | 对应 [Issue #68235](https://github.com/anomalyco/opencode/issues/68235)，让用户能识别权限提示中还有更多命令，改善授权信息的可见性。 |
| **[#68247：原生客户端保留服务端模型顺序](https://github.com/anomalyco/opencode/pull/68247)** | CLOSED | mini picker 与 ACP 不再按标题重新排序，保留服务端“新模型优先”的顺序，减少模型发现偏差。 |
| **[#68240：优先打开运行中子代理的输入区](https://github.com/anomalyco/opencode/pull/68240)** | CLOSED | 调整从提示框按 Down 或点击运行计数后的交互，提升并行子代理场景中的导航效率。 |

## 4. 功能需求趋势

### IDE / ACP：从“能连接”走向客户端能力协同
请求集中在文件与终端操作委托、技能与命令区分，以及模型名称展示优化。社区希望 ACP 不只是协议入口，而是充分利用宿主 IDE 的交互与执行能力。  
相关：[客户端能力委托 #68223](https://github.com/anomalyco/opencode/issues/68223) · [技能命名空间 #68215](https://github.com/anomalyco/opencode/issues/68215) · [模型标签优化 #68211](https://github.com/anomalyco/opencode/issues/68211)

### 多项目、多代理工作流：需要更精细的组织与追踪
目录级标签过滤、在输入框引用项目，以及按会话归因提交和 PR，都指向并行工作规模扩大后的管理需求。提交归因请求中还明确提到超过 30 个代理并行运行的场景。  
相关：[目录级标签 #68191](https://github.com/anomalyco/opencode/issues/68191) · [引用项目创建会话 #68253](https://github.com/anomalyco/opencode/issues/68253) · [代理提交归因 #68169](https://github.com/anomalyco/opencode/issues/68169)

### 插件 API：需要更深入地接入编辑与输入过程
开发者希望在 composer 中直接展示本地诊断，并获得文件移动后的解析路径、格式化后快照身份等信息，以构建可靠的提示检查和编辑后处理插件。  
相关：[输入区诊断 API #68224](https://github.com/anomalyco/opencode/issues/68224) · [工具钩子路径与快照信息 #68196](https://github.com/anomalyco/opencode/issues/68196)

### 企业与受限环境：配置控制需求增加
受限网络中的重复更新检查、实验室 HTTPS 端点的证书兼容需求，表明 Desktop 正进入更多受管理环境。其中证书放宽仍只是功能请求，不能视为已有能力。  
相关：[关闭周期更新检查 #68202](https://github.com/anomalyco/opencode/issues/68202) · [按来源选择证书例外 #68226](https://github.com/anomalyco/opencode/issues/68226)

## 5. 开发者关注点

- **数据安全与恢复能力优先于界面优化。** 撤销后无法恢复消息、回答正文未落盘，以及危险删除报告，都提示需要明确的数据保留、回滚和验证机制。相关：[撤销风险 #68216](https://github.com/anomalyco/opencode/issues/68216) · [存储缺失 #68218](https://github.com/anomalyco/opencode/issues/68218)
- **后台任务不能静默失效。** 自动化调度器停止却仍显示 active，暴露了状态观测与故障反馈不足；macOS 移动接入服务反复重启的报告也值得持续追踪。相关：[调度器 #68140](https://github.com/anomalyco/opencode/issues/68140) · [服务重启 #68143](https://github.com/anomalyco/opencode/issues/68143)
- **权限与快捷键需要可预测。** 除权限配置被忽略外，Windows Web UI 报告 Caps Lock 会使 `Ctrl+A` 误触发自动接受权限，说明输入处理问题也可能影响授权行为。相关：[权限配置 #68214](https://github.com/anomalyco/opencode/issues/68214) · [快捷键误触发 #68237](https://github.com/anomalyco/opencode/issues/68237)
- **工具执行过程需要更透明。** `claude-agent` 的工具卡片直到完整参数生成后才出现，使大型编辑期间缺少进度反馈；这与 SDK 层持续改进流式工具处理形成呼应，但不能据此认定该问题已修复。相关：[工具调用流式展示 #68208](https://github.com/anomalyco/opencode/issues/68208) · [SDK 流处理 PR #68230](https://github.com/anomalyco/opencode/pull/68230)

**今日判断：** OpenCode 正同时推进底层 AI SDK 与多客户端体验，但对生产工作流而言，最应优先验证的仍是**权限是否真正生效、会话能否可靠恢复，以及自动化失败是否可被及时发现**。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-04

## 今日速览

今天的讨论集中在 **模型调用可靠性、上下文预算管理与工具调用正确性**：32k 本地模型输出被压缩到单 token、上游错误未触发重试等问题值得优先关注。PR 侧主要涉及配置诊断、包管理与类型检查修复，另有一项仍开放的 Code Mode PR，旨在改善 MCP 工具类型声明的完整性。过去 24 小时无新版本发布。

> **数据说明**：本次提供 9 条 Issue、5 条 PR，以下全部覆盖，不补造至 10 条。来源标注为 `badlogic/pi-mono`，但条目指向 `earendil-works/pi`，链接按条目目标生成；其中 3 条 Issue 的更新时间标为 12 月 3 日。**CLOSED 不代表已修复或已合并**，现有数据不足以确认处理结果。

## 社区热点 Issues

### 1. 32k 本地模型输出预算被压至 1 token
**[#12820](https://github.com/earendil-works/pi/issues/12820) · [#12821](https://github.com/earendil-works/pi/issues/12821)｜均已关闭**

- **问题**：两条高度重叠的反馈指出，`clampMaxTokensToContext` 的固定 4096 token 安全余量及比例余量，会在输入约超过 28.7k 时将 `max_tokens` 压到 1。
- **为什么重要**：直接影响长上下文本地模型的可用性；用户还报告在禁用扩展的 `pi -ne` 下复现，提示问题不依赖扩展。
- **社区反应**：同一作者提交两条反馈，各 1 条评论、0 赞；尚无法确认是否已调整预算算法。

### 2. Durable 未重试裸文本上游错误
**[#12815](https://github.com/earendil-works/pi/issues/12815)｜已关闭**

- **问题**：提供商仅返回 `no healthy upstream`、未附 HTTP 状态码时，Durable 将其视为终止错误，即使仍有重试预算也不重试。
- **为什么重要**：影响自动化任务面对短暂上游故障时的恢复能力；报告通过直接调用 `pi-ai` 导出函数复现。
- **社区反应**：3 条评论，为本批 Issue 中评论最多的一项；0 赞，关闭原因未提供。

### 3. 手动压缩后保留决策引用的 SDK 示例
**[#12823](https://github.com/earendil-works/pi/issues/12823)｜已关闭**

- **需求**：贡献一个可选 SDK 示例，在手动上下文压缩后保留决策引用；作者称已有测试和合成回放，不涉及核心行为或默认值变更。
- **为什么重要**：反映长会话不仅需要“缩短上下文”，还需要保留决策依据及其引用关系。
- **社区反应**：2 条评论、0 赞；是否接受示例尚不明确。

### 4. 桌面版启动白屏、UI 加载失败
**[#12816](https://github.com/earendil-works/pi/issues/12816)｜已关闭，`no-action`**

- **问题**：默认启动报 `Could not load the UI`，堆栈涉及缺失的 `pi-telemetry/dist/index.js`；报告称加上 `--conditions=source` 后可启动。
- **为什么重要**：阻断桌面端使用入口，涉及构建产物或模块解析路径。
- **社区反应**：2 条评论、0 赞；标记为 `no-action`，不能据此认定已修复。

### 5. Radius 流式文本约每 200ms 批量到达
**[#12813](https://github.com/earendil-works/pi/issues/12813)｜已关闭**

- **问题**：用户观察到响应以约 200ms 的批次到达，而非预期的连续流式体验。
- **为什么重要**：影响交互延迟感知；仍需区分模型输出节奏、服务端缓冲与传输链路因素。
- **社区反应**：1 条评论、0 赞；暂无定位结论。

### 6. GitHub Copilot 请求头版本更新诉求
**[#12812](https://github.com/earendil-works/pi/issues/12812)｜已关闭**

- **需求**：更新 provider 中的 VS Code 与 Copilot Chat 版本标识；用户指出当前标识较旧，并提及 GitHub 文档中的使用量指标最低版本要求。
- **为什么重要**：体现第三方集成除 API 调用外，还需要维护客户端元数据兼容性。
- **社区反应**：1 条评论、0 赞；最后更新时间为 12 月 3 日。

### 7. Code Mode 取消状态记录不一致
**[#12811](https://github.com/earendil-works/pi/issues/12811)｜已关闭，`bug`**

- **问题**：脚本异常后，工具调用在提示及 `details.calls` 中显示为已取消，但在 `nestedCalls` 中仍保存为 `unfinished`。
- **为什么重要**：可能干扰日志消费、执行回放及下游对工具调用状态的判断。
- **社区反应**：1 条评论、0 赞；最后更新时间为 12 月 3 日，未提供修复确认。

### 8. MiniMax M4 模型支持
**[#12810](https://github.com/earendil-works/pi/issues/12810)｜已关闭，`bug`**

- **需求**：用户报告配置 MiniMax API Key 后，仍无法在模型列表中选择 M4。
- **为什么重要**：新模型接入及时性影响用户能否直接在既有工作流中评估和使用新模型。
- **社区反应**：1 条评论、0 赞；最后更新时间为 12 月 3 日，是否已支持未知。

## 重要 PR 进展

本批共 5 条 PR；评论字段均未提供，无法据此判断评审热度。

| PR | 状态 | 内容与价值 |
|---|---|---|
| [#12822](https://github.com/earendil-works/pi/pull/12822) | 已关闭，合并未知 | **Bedrock 显式拒绝自定义 `fetch`**：避免 AWS SDK 实际使用自身请求处理器时，静默忽略调用方的路由或追踪设置。该变更不是新增自定义 `fetch` 支持。 |
| [#12819](https://github.com/earendil-works/pi/pull/12819) | 已关闭，合并未知 | **补齐示例工程类型路径映射**：在 examples 的 `tsconfig` 中映射 `pi-mcp/config-schema`，解决 `npm run check` 的子路径解析失败。 |
| [#12818](https://github.com/earendil-works/pi/pull/12818) | 已关闭，合并未知 | **快捷键配置解析失败时告警**：针对 `keybindings.json` 非法 JSON，不再静默回退默认快捷键，提升配置问题可诊断性。 |
| [#12817](https://github.com/earendil-works/pi/pull/12817) | 已关闭，合并未知 | **修正 `autoload: false` 项目的包管理行为**：避免将仅用于过滤全局包的项目配置，当成独立项目包安装或检查更新。 |
| [#12814](https://github.com/earendil-works/pi/pull/12814) | **开放中** | **完善 Code Mode 的 MCP 类型声明生成**：保留组合器或 `$ref` 旁的同级属性，并在适当情况下回退使用 `$ref` 的描述，减少字段及说明丢失，帮助模型正确构造工具调用。 |

## 功能需求趋势

- **可靠性与状态一致性**：从上游错误分类到嵌套调用取消记录，社区关注的不只是“能否执行”，还有失败后能否正确恢复、解释和追踪。参见 [#12815](https://github.com/earendil-works/pi/issues/12815)、[#12811](https://github.com/earendil-works/pi/issues/12811)。
- **长上下文的有效利用**：本地模型需要更适配窗口大小的输出预算，长会话也需要在压缩后保留关键决策引用。参见 [#12820](https://github.com/earendil-works/pi/issues/12820)、[#12823](https://github.com/earendil-works/pi/issues/12823)。
- **模型与提供商适配持续维护**：需求覆盖新模型上架、客户端标识更新和流式体验，而不只是新增 API 接口。参见 [#12810](https://github.com/earendil-works/pi/issues/12810)、[#12812](https://github.com/earendil-works/pi/issues/12812)、[#12813](https://github.com/earendil-works/pi/issues/12813)。
- **桌面端启动稳定性**：构建和模块解析问题会直接阻断使用，需与模型层问题分别排查。参见 [#12816](https://github.com/earendil-works/pi/issues/12816)。

## 开发者关注点

1. **避免静默失败**：未触发重试、配置被忽略、自定义网络设置不生效，都增加排查成本；显式报错和启动告警是本批改动的重要方向。参见 [#12815](https://github.com/earendil-works/pi/issues/12815)、[#12818](https://github.com/earendil-works/pi/pull/12818)、[#12822](https://github.com/earendil-works/pi/pull/12822)。
2. **优先检查接近上下文上限的真实行为**：模型标称支持 32k，并不代表实际仍有合理的输出空间；本地模型用户应关注预算裁剪结果。参见 [#12821](https://github.com/earendil-works/pi/issues/12821)。
3. **工具元数据正确性同样关键**：声明缺失字段和执行状态不一致，都会影响 Agent 的调用质量与可观测性。参见 [#12814](https://github.com/earendil-works/pi/pull/12814)、[#12811](https://github.com/earendil-works/pi/issues/12811)。

**总体判断**：本批数据更偏向可靠性与开发体验修整，而非大型功能扩张。所有 Issue 均为 0 赞，且部分主题重复，因此以上趋势代表本批反馈方向，不宜外推为整个社区的热度排名。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-04** · [GitHub 仓库](https://github.com/QwenLM/qwen-code)

> 数据口径：过去 24 小时内有 3 条 Release、14 条 Issue 更新、33 条 PR 更新；PR 分析基于提供的 20 条记录。部分发布说明被截断，PR 评论数缺失，以下不据此判断讨论热度，也不将 CLOSED 等同于已合并。

## 1. 今日速览

Qwen Code 发布 **v0.29.4**，可确认的重点是 Managed Agent 内部监听器支持原生 TLS、可选双向 TLS，以及原地证书轮换。社区开发集中在 **Managed Agent 扩展权限与配置兼容性**，同时推进 Rust 会话搜索与索引加速；Web Shell 交互、模型发现和 CI 发布可靠性仍是主要反馈点。

## 2. 版本发布

- **[v0.29.4](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4)**  
  Managed Agent 内部监听器支持通过命名 SSL bundle 配置原生 TLS 和可选 mTLS，支持原地证书轮换，并采用验证失败即拒绝连接的安全策略。相关实现见 [#19009](https://github.com/QwenLM/qwen-code/pull/19009)。Web Shell 的另一项亮点在输入中被截断，暂不展开。

- **[v0.29.4-nightly.20261204.dc0f3308](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4-nightly.20261204.dc0f3308)**  
  可见记录包括将 Rust 会话扫描器设计文档标记为“已实现”，关联 [#19117](https://github.com/QwenLM/qwen-code/pull/19117)。其余变更说明不完整，不宜据此推断完整功能范围。

- **[TypeScript SDK v0.1.45](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.45)**  
  发布说明对捆绑 CLI 版本同时出现 **0.29.4** 和 **0.29.3** 两种表述。建议集成方核对实际安装包中的 CLI 版本，不要仅依赖本次发布文案。

## 3. 社区热点 Issues

以下按技术影响与开发关联度筛选，**不是按热度排名**。所选 Issue 均为 0 👍；除特别注明外，各有 2 条评论，讨论规模仍较小。

| Issue | 核心问题与重要性 | 社区反馈及进展 |
|---|---|---|
| **[#19175 扩展 Shell 无法接收获准的宿主端点配置](https://github.com/QwenLM/qwen-code/issues/19175)** | Skill 虽加载成功，但扩展 Shell 因缺少 `BFF_ENDPOINT` 无法执行只读 SQL 探测，暴露配置传递边界问题。 | **OPEN**；提供了实际场景和最小复现，值得企业集成方关注。 |
| **[#19166 扩展导入未遵守调用方截止时间](https://github.com/QwenLM/qwen-code/issues/19166)** | Harness 准备阶段可能突破调用预算，并延长会话操作锁占用，影响延迟可控性。 | **CLOSED**；关联 PR [#19168](https://github.com/QwenLM/qwen-code/pull/19168) 也已关闭，但数据未明确合并状态。 |
| **[#19165 扩展子代理支持 `approvalMode`](https://github.com/QwenLM/qwen-code/issues/19165)** | 要求子代理审批模式与父会话、工作区策略共同决定，并在重连后保持一致。 | **OPEN**；已有对应开放 PR [#19176](https://github.com/QwenLM/qwen-code/pull/19176)。 |
| **[#19164 扩展支持更多 MCP 服务选项](https://github.com/QwenLM/qwen-code/issues/19164)** | 需要兼容 `description`、`discoveryTimeoutMs` 和 `trust`，减少扩展迁移到 Managed Agent 时的能力差异。 | **OPEN**；实现拆为配置兼容与策略约束下的信任授权两部分。 |
| **[#19157 Skill 支持 `allowedTools`](https://github.com/QwenLM/qwen-code/issues/19157)** | 希望已授权 Skill 对会话中现有工具的匹配调用，可在工作区策略允许时自动获批。 | **OPEN**；已有权限策略基础 PR [#19169](https://github.com/QwenLM/qwen-code/pull/19169)。 |
| **[#19162 ACP 只暴露当前模型](https://github.com/QwenLM/qwen-code/issues/19162)** | 在 `1.0.0-preview.2` 中，CLI 能列出多个模型，但 ACP 会话只返回当前模型，影响客户端模型发现与切换体验。 | **OPEN**；提示问题可能位于 ACP 能力暴露路径，而非模型目录本身。 |
| **[#19180 Web Shell 配置弹窗出现双滚动条](https://github.com/QwenLM/qwen-code/issues/19180)** | 表单与弹窗整体分别滚动，标题也可能移动，影响短窗口下的配置操作。 | **OPEN**；已有修复 PR [#19181](https://github.com/QwenLM/qwen-code/pull/19181)。 |
| **[#19141 嵌入宿主选择可展示的渠道入口](https://github.com/QwenLM/qwen-code/issues/19141)** | 希望宿主通过配置限定可新增的渠道类型，满足不同集成场景的产品边界。 | **CLOSED**；仅凭状态尚不能确认已随版本交付。 |
| **[#19151 ECS Runner 更新失败、版本滞后](https://github.com/QwenLM/qwen-code/issues/19151)** | 至少部分 ECS 主机未更新至目标 CLI 0.29.3，可能造成执行环境不一致。 | **OPEN，1 条评论**；机器人报告，已有相关修复 PR [#19153](https://github.com/QwenLM/qwen-code/pull/19153)。 |
| **[#19160 Fork 评审凭证隔离后续验证](https://github.com/QwenLM/qwen-code/issues/19160)** | 跟踪已发布凭证隔离工作的非阻塞后续项，包括真实临时 Fork PR 的端到端验证。 | **OPEN、待分诊**；重点是补足安全验证，而非报告已确认的新增漏洞。 |

## 4. 重要 PR 进展

**以下 10 个 PR 当前均为 OPEN，尚不应视为已发布能力。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#19169 Skill 工具白名单与权限策略](https://github.com/QwenLM/qwen-code/pull/19169)** | 为扩展 Skill 的 `allowedTools` 引入端到端支持，配套可插拔控制面权限策略和持久化会话激活记录。 | 是本轮扩展权限工作的基础，兼顾自动审批与策略约束。 |
| **[#19176 扩展子代理审批模式](https://github.com/QwenLM/qwen-code/pull/19176)** | 基于 #19169 支持子代理 frontmatter 中的 `approvalMode`。 | 改善多代理工作流的权限表达，仍需关注基础 PR 的集成进度。 |
| **[#19173 策略约束下的 MCP `trust`](https://github.com/QwenLM/qwen-code/pull/19173)** | 允许扩展包声明 MCP `trust`，并通过权限策略控制其生效。 | 避免将包内信任声明直接等同于无条件授权。 |
| **[#19178 MCP 描述与发现超时配置](https://github.com/QwenLM/qwen-code/pull/19178)** | 支持扩展 MCP 服务的 `description` 和 `discoveryTimeoutMs`。 | 提升与 daemon 配置的兼容性，并允许按服务调整发现等待时间。 |
| **[#19167 Rust 跨会话内容搜索](https://github.com/QwenLM/qwen-code/pull/19167)** | 复用原生会话扫描辅助程序，新增流式子命令，构建 Rust 加速的双轨搜索路径。 | 面向大量历史会话的检索性能，同时保留项目归属等权威检查。 |
| **[#19163 Rust 多线程转录索引优化](https://github.com/QwenLM/qwen-code/pull/19163)** | 使用多线程 JSONL 投影裁剪，并将前缀 SHA-256 哈希移至后台线程。 | 针对大型会话记录的冷启动和增量索引；尚无可引用的量化收益。 |
| **[#19179 清理 AUTO 模式暂存允许规则](https://github.com/QwenLM/qwen-code/pull/19179)** | 删除持久化允许规则时，同步处理 AUTO 模式暂存的危险通配符规则。 | 减少“用户已撤销，但暂存权限仍残留”的状态不一致。 |
| **[#19177 重试流建立阶段的空响应体 400](https://github.com/QwenLM/qwen-code/pull/19177)** | 将特定 400 错误的重试判断扩展到诊断为可重试的情况。 | 改善流建立可靠性，并非无差别重试全部 400 错误。 |
| **[#19153 ECS 更新等待 tarball 可下载](https://github.com/QwenLM/qwen-code/pull/19153)** | 不再仅依据 npm 元数据判断版本可用，而是验证包文件能够实际下载。 | 缓解发布传播时序导致的 Runner 更新失败。 |
| **[#19181 修复渠道编辑器滚动区域](https://github.com/QwenLM/qwen-code/pull/19181)** | 将滚动限制在表单内部，保持标题与操作区固定，并调整隐藏选择控件定位。 | 直接对应双滚动条问题，改善小窗口下的操作稳定性。 |

## 5. 功能需求趋势

1. **Managed Agent 扩展能力对齐是最密集方向**  
   需求同时覆盖 Skill 工具白名单、子代理审批模式、MCP 配置及宿主配置传递，显示关注点正从“扩展能加载”转向“按预期运行且权限可控”。  
   参考：[#19157](https://github.com/QwenLM/qwen-code/issues/19157)、[#19165](https://github.com/QwenLM/qwen-code/issues/19165)、[#19164](https://github.com/QwenLM/qwen-code/issues/19164)、[#19175](https://github.com/QwenLM/qwen-code/issues/19175)。

2. **性能诉求强调可预测延迟，而非单纯提速**  
   扩展导入需要遵守调用预算；CI 则继续追踪 Lint & Static 的测试、格式化和增量执行优化。  
   参考：[#19166](https://github.com/QwenLM/qwen-code/issues/19166)、[#19159](https://github.com/QwenLM/qwen-code/issues/19159)。

3. **嵌入式 Web Shell 需要更细的宿主控制与交互打磨**  
   渠道入口可配置和弹窗滚动问题，分别对应集成可定制性与日常可用性。  
   参考：[#19141](https://github.com/QwenLM/qwen-code/issues/19141)、[#19180](https://github.com/QwenLM/qwen-code/issues/19180)。

4. **模型能力一致性与工程安全持续受关注**  
   ACP 模型目录需要与 CLI 保持一致；CI 侧则关注 Fork 凭证隔离、工作流并发和 Runner 版本一致性。  
   参考：[#19162](https://github.com/QwenLM/qwen-code/issues/19162)、[#19160](https://github.com/QwenLM/qwen-code/issues/19160)、[#19161](https://github.com/QwenLM/qwen-code/issues/19161)、[#19151](https://github.com/QwenLM/qwen-code/issues/19151)。

## 6. 开发者关注点

- **权限配置必须既可表达、又可撤销、还能跨重连保持一致。** 扩展权限系列需求与 AUTO 暂存规则修复共同说明，授权状态的完整生命周期是重点。  
  [#19165](https://github.com/QwenLM/qwen-code/issues/19165) · [#19179](https://github.com/QwenLM/qwen-code/pull/19179)

- **“加载成功”不代表“集成可用”。** 宿主端点缺失、MCP 字段不兼容和 ACP 模型列表不完整，均体现不同运行入口之间的能力差异。  
  [#19175](https://github.com/QwenLM/qwen-code/issues/19175) · [#19164](https://github.com/QwenLM/qwen-code/issues/19164) · [#19162](https://github.com/QwenLM/qwen-code/issues/19162)

- **超时预算与大规模会话性能值得联合验证。** 扩展准备耗时、转录索引和跨会话搜索分别影响请求尾延迟与历史数据使用体验。  
  [#19166](https://github.com/QwenLM/qwen-code/issues/19166) · [#19163](https://github.com/QwenLM/qwen-code/pull/19163) · [#19167](https://github.com/QwenLM/qwen-code/pull/19167)

- **升级时要核对真实制品，而非只看版本标签。** Runner 更新失败与 SDK 捆绑版本文案冲突，都提示团队应确认实际 CLI 版本和制品可下载性。  
  [#19151](https://github.com/QwenLM/qwen-code/issues/19151) · [SDK v0.1.45](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.45)

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-04｜统计窗口：过去 24 小时**

> **数据说明**：所给数据源标为 `Hmbown/DeepSeek-TUI`，但全部条目均指向 `codewhale-hq/Codewhale`。本文按条目所示仓库生成链接，仓库归属仍需核实。本期仅有 **1 条 Issue、3 条 PR**，因此全部列出，不补足至 10 条。

## 1. 今日速览

今日动态主要集中在 **Fleet 角色级用量与成本统计、记忆系统文档校准，以及新增可选搜索后端**，相关 PR 均处于开放状态，尚不能视为已交付功能。安全巡检另暴露出权限配置缺口：自动化任务无法读取代码扫描与 Dependabot 告警，**当前开放告警数量未知，不代表零告警**。过去 24 小时无新版本发布。

## 2. 社区热点 Issues

### [#7679：安全巡检无法读取告警列表](https://github.com/codewhale-hq/Codewhale/issues/7679)
**状态：OPEN｜作者：devin-ai-integration[bot]｜评论：0｜👍：0**

- **问题概述**：`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，默认集成令牌又缺少代码扫描与 Dependabot 告警读取权限，导致夜间巡检无法读取两类告警列表。
- **为什么重要**：这是安全监控的可见性缺口，而非已确认的漏洞报告。在恢复读取权限前，不能据此判断仓库是否存在开放告警。
- **社区反应**：当前暂无评论或点赞，尚无可见讨论。后续值得关注权限配置是否修复，以及巡检是否重新产出有效结果。

## 3. 重要 PR 进展

### [#7678：为 Fleet 角色补充用量与成本统计](https://github.com/codewhale-hq/Codewhale/pull/7678)
**状态：OPEN｜作者：ruanchaves**

- **改动内容**：通过任务回执，将角色关联到 worker 保存的会话，为 `codewhale metrics --roles N` 填充角色级用量与成本数据。
- **解决痛点**：现有角色统计虽有相关字段，却一直显示来源关联的成本、用量及恢复率不可用，限制了多角色任务的成本分析。
- **关注价值**：有望改善 Fleet 多角色执行的可观测性。摘要不足以确认恢复率是否也已补齐，需以完整实现为准。

### [#7677：校准记忆系统文档，明确权威存储](https://github.com/codewhale-hq/Codewhale/pull/7677)
**状态：OPEN｜作者：kevinWangSheng**

- **改动内容**：更新 `docs/MEMORY.md` 及简体中文版本，描述权威存储 `store.sqlite3` 与候选记忆捕获机制。
- **解决痛点**：现有文档仍以 `global/MEMORY.md`、工作区 Markdown 文件和可丢弃的 `index.sqlite3` 描述存储方式，可能误导用户理解记忆读写流程。
- **关注价值**：这是文档与实际架构对齐的工作，不应解读为该 PR 新增了存储迁移功能。

### [#7676：新增可选的 SpecStream 网页搜索后端](https://github.com/codewhale-hq/Codewhale/pull/7676)
**状态：OPEN｜作者：Specstreamai**

- **改动内容**：为 Web 工具增加 SpecStream 搜索提供商，通过 `[search]` 中的 `provider = "specstream"` 显式启用。
- **兼容性**：按摘要描述，未选择该提供商的用户不受影响。
- **关注价值**：扩展搜索服务选择。作者已披露与 SpecStream 的供应商利益关系，评审时宜关注配置、错误处理及现有后端兼容性。

**互动数据说明**：以上 PR 均为 0 个点赞；评论数在原始数据中为 `undefined`，不能认定为零评论，也不足以判断讨论热度。

## 4. 功能需求趋势

本期唯一 Issue 聚焦安全巡检权限，**不足以提炼稳定的社区功能需求排行**。结合 PR，可观察到以下开发方向，但不能据此认定为高频需求：

| 方向 | 本期信号 | 关联条目 |
|---|---|---|
| 安全自动化可观测性 | 区分“无告警”与“无法读取告警”，避免巡检盲区 | [#7679](https://github.com/codewhale-hq/Codewhale/issues/7679) |
| 多角色成本透明化 | 从汇总统计进一步走向角色与来源会话关联 | [#7678](https://github.com/codewhale-hq/Codewhale/pull/7678) |
| 记忆系统行为清晰化 | 明确权威数据源，修正文档中的旧存储模型 | [#7677](https://github.com/codewhale-hq/Codewhale/pull/7677) |
| 搜索后端可扩展性 | 以显式启用方式增加第三方搜索选择 | [#7676](https://github.com/codewhale-hq/Codewhale/pull/7676) |

## 5. 开发者关注点

- **巡检失败不能被误读为安全通过**：需优先恢复告警读取能力，再判断实际风险状态。关联：[安全巡检 Issue #7679](https://github.com/codewhale-hq/Codewhale/issues/7679)。
- **统计字段需要可追溯的数据来源**：角色级成本与用量若长期显示不可用，会削弱多角色执行的评估价值。关联：[PR #7678](https://github.com/codewhale-hq/Codewhale/pull/7678)。
- **文档应与数据存储架构同步**：过时的文件路径与命令语义可能导致错误操作或调试判断。关联：[PR #7677](https://github.com/codewhale-hq/Codewhale/pull/7677)。
- **第三方集成应保持可选与透明**：新增提供商不影响既有配置，并明确披露贡献者的供应商关系。关联：[PR #7676](https://github.com/codewhale-hq/Codewhale/pull/7676)。

*本期样本量较小，且缺少有效讨论数据；上述关注点代表本日条目反映的问题，不代表社区共识或高频反馈。*

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*