# AI CLI 工具社区动态日报 2026-12-04

> 生成时间: 2026-12-03 21:21 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比报告
**日期：2026-12-04｜基于所提供的社区动态**

> **口径说明：**Issue、PR 数指统计窗口内有更新的条目，不等于当日新增；部分项目仅展示部分明细。用户报告不代表官方确认，PR 的 CLOSED 状态不代表已合并，Issue 关闭也不代表已修复。各项目采样规模、自动化活动及发布渠道不同，数量不宜直接作为产品质量排名。

## 1. 生态全景

AI CLI 正从单轮代码生成工具，向覆盖桌面、远程连接、多智能体与计划任务的开发执行环境演进。随着使用场景复杂化，社区关注点明显转向**权限边界、任务生命周期、长会话恢复和无人值守可靠性**。MCP、插件与自定义模型接入持续扩张，但协议兼容、身份认证、工具参数保真和供应链治理成为新的工程成本。竞争也在从“支持多少能力”，转向“能否稳定完成任务，并解释执行状态与资源消耗”。

## 2. 各工具活跃度对比

| 工具 | 更新 Issue 数 | 更新 PR 数 | Release 情况 | 本期主要信号 |
|---|---:|---:|---|---|
| **Claude Code** | 50（展示30） | 0 | **2个**：v2.1.335、v2.1.336 | 企业托管配置、远程 MCP；权限与任务控制反馈集中 |
| **OpenAI Codex** | 50（展示30） | 50（展示20） | **10个 Alpha**：0.175.0-alpha.17—26 | 预发布迭代密集；桌面、多 Provider、远程会话问题突出 |
| **Gemini CLI** | 1 | 7 | **1个 Nightly**：v0.73.0 | 搜索超时与取消修复；上下文压缩、Docker 沙箱改造 |
| **GitHub Copilot CLI** | 19 | 0 | **4个发布记录**：含 v1.0.120 及带后缀版本 | 插件分发、扩展预加载；OTel、长会话与输出可见性 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所给窗口内无活动 |
| **OpenCode** | 50（展示30） | 50（展示20） | **1个**：v2.4.4 | 插件 HTTP Hook；V2 权限、会话与模型兼容性修复 |
| **Pi** | 17 | 3 | **1个**：v1.8.0 | 新版无状态 MCP；模型元数据、扩展生命周期 |
| **Qwen Code** | 32（展示30） | 50（展示20） | **3个**：CLI、SDK、Nightly 各1 | Managed Agent 并发恢复、ACP；CI 与发布阻塞 |
| **DeepSeek TUI / Codewhale** | 18 | 2 | 无 | v0.10.5 Fleet 与动态技能规划；状态持久化 |

**解读边界：**
- Codex、OpenCode、Qwen 的 PR 更新量均达到所给清单的 50 条，无法据此进一步精确排序。
- Release 数包含 Alpha、Nightly、SDK 和重复披露能力的版本，**不能等同于独立功能交付数**。
- Pi 条目实际链接至 `earendil-works/pi`，DeepSeek TUI 条目指向 `codewhale-hq/Codewhale`；后续跟踪应核验仓库对应关系。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **长任务、会话恢复与可靠结束** | Claude、Codex、Copilot、OpenCode、Pi、Qwen、Codewhale | 涵盖父子任务停止传播、会话锁定、历史恢复内存、重启后状态结算、消息队列滞留及完成回执落盘。核心是让任务在中断、失败、重启后仍可解释、可恢复。 |
| **权限一致性与安全审计** | Claude、Codex、Copilot、OpenCode、Qwen | 包括权限继承、命令拒绝规则、审批结果追踪、权限弹窗排队及 Plan 模式审批边界。需求不是单纯减少确认，而是让授权作用域明确、执行结果可核查。 |
| **MCP 与开放扩展** | Claude、Copilot、Gemini、OpenCode、Pi、Codewhale | 从终端添加连接器、OAuth 复用，到协议修订支持、插件拦截请求及外部 Agent 委派。接入能力增长的同时，认证、配置保留与工具命名一致性越来越重要。 |
| **上下文与工具发现效率** | Gemini、Codex、OpenCode、Pi、Qwen、Codewhale | 工具响应折叠、审查输入限额、按需发现工具、动态技能加载、加密推理占用估算及缓存失效诊断。优化对象从提示词长度扩展到完整工具调用链。 |
| **远程与无人值守执行** | Claude、Codex、Copilot、Qwen | 认证续期、远程会话恢复、定时任务漏触发、浏览器直连和运行时接管。评价标准正在从“能连上”升级为“离开机器后仍能持续工作”。 |
| **用量与状态可观测性** | Claude、Codex、Copilot、OpenCode、Pi、Qwen | 额度归因、显示与准入一致性、端到端 trace、价格目录准确性和错误原因保真。需区分本地估算、额度展示、实际计费与执行状态，不能混为一类故障。 |

## 4. 差异化定位分析

以下是基于本期变化推断的侧重点，**不是完整产品能力排名**。

| 工具 | 功能与技术路线侧重 | 更相关的用户／场景 |
|---|---|---|
| **Claude Code** | 企业控制台托管配置、hooks、云端点与连接器协同；强化集中治理 | 需要统一权限、配置和审计策略的企业团队 |
| **Codex** | CLI、桌面、远程、Computer Use 与审查机制协同，向综合执行环境扩展 | 跨设备开发、复杂代理执行、多 Provider 接入 |
| **Gemini CLI** | 终端工具调用可靠性、上下文缓存、容器运行时及外部 CLI 组合 | 重视 CLI 可组合性、容器部署和长会话效率的开发者 |
| **Copilot CLI** | 插件分发、Node.js 扩展初始化、终端交互及遥测集成 | 需要扩展开发、自动化脚本与企业可观测性的团队 |
| **OpenCode** | 插件化 HTTP 请求控制、多模型兼容、Code Mode 动态工具发现 | 自建模型网关、定制工作流和异构模型接入 |
| **Pi** | MCP 协议兼容、SDK 与扩展生命周期、模型目录和运行时管理 | 自建代理宿主、扩展开发、精细控制模型与会话行为 |
| **Qwen Code** | Managed Agent、ACP、Web Shell 与 SDK 并行演进，深入并发和恢复机制 | IDE/宿主集成、托管多会话及浏览器远程访问 |
| **Codewhale** | Fleet 编排、智能体配置复用、运行实例与通信可视化、动态技能 | 希望显式管理多智能体任务与协作关系的用户 |
| **Kimi Code CLI** | 本期无可分析活动 | 无法据此判断定位变化或发展速度 |

**关键差异：**Claude 的本期优势方向是集中治理；OpenCode、Pi 更突出扩展与运行时可定制性；Qwen、Codewhale 则分别从托管运行机制和协作管理界面切入多智能体。Codex 展现出更广的执行界面覆盖，但也面临更多跨端、跨 Provider 的稳定性边界。

## 5. 社区热度与成熟度

### 活跃度：开发吞吐与讨论热度需要分开看

- **开发活动较密集：Codex、OpenCode、Qwen。**三者均有 50 条 PR 更新；Codex 另有 10 个 Alpha 发布记录，预发布节奏最密集，但缺少变更说明，交付内容透明度有限。
- **持续发布与反馈活跃：Claude、Copilot。**分别发布 2、4 个版本，但本期没有更新 PR 数据，不能据此判断内部研发速度。
- **工程议题较聚焦：Gemini、Pi、Codewhale。**活动规模较小，分别集中于沙箱与缓存、协议与扩展、多智能体编排。
- **Kimi 的零活动仅代表当前窗口。**不足以推导项目停滞或社区长期不活跃。

### 讨论量：大多数问题仍处于早期信号阶段

- OpenCode 多个 Issue 有 **3—6 条评论**，单条讨论相对更充分。
- Claude 重点条目最多 **1 条评论**；Codex 重点条目为 **1—3 条**；Copilot 多数为零评论，影响范围仍待验证。
- Qwen 的自动故障报告有 **43 条评论**，但可能包含重复 CI 运行反馈，不宜等同于用户共鸣。
- Copilot 的 6 条 OTel 议题中，**5 条来自同一作者**；Codewhale 的 18 条 Issue 中，**10 条为同一作者提交的贡献型条目**。这说明需求系统性较强，但不代表广泛共识。

### 成熟度：功能覆盖扩大，不代表运行可靠性同步成熟

本期暴露的成熟度短板主要是：跨会话权限与状态一致性、非默认 Provider 路径、长历史资源开销，以及故障后的恢复能力。Pi **16/17 条 Issue 已关闭**、OpenCode 启动崩溃条目已关闭等数据，均缺少处理结论，不能当作修复率。更可靠的判断依据应是：**可复现测试、已合并代码、明确发布记录和升级后的回归结果**。

## 6. 值得关注的趋势信号

### ① AI CLI 正逐步承担任务运行时的职责
停止、取消、排空、租约接管、并行任务终止和状态持久化频繁出现，说明这些产品已不只是模型交互前端。

**开发者参考：**选型测试应覆盖异常路径：中断后能否恢复、重启后能否正确结算、父任务停止是否误伤子任务，而不只测试一次成功生成。

### ② 多智能体的下一阶段是治理，而非数量
Claude 的父子会话边界、Qwen 的锁与租约、Codewhale 的成员关系和消息板，反映出共同问题：谁在运行、属于哪个任务、具有何种权限、结果存在哪里。

**开发者参考：**优先考察任务身份、独立停止、状态追踪与结果归属，避免仅用并发 Agent 数衡量能力。

### ③ 工具与技能将更多采用按需加载
OpenCode 精简工具目录、Codewhale 动态技能、Gemini 保留缓存、Codex 限制审查输入，都在减少预先注入内容。

**开发者参考：**同时测量 token 开销和工具发现成功率。目录变小若导致工具遗漏、重复检索或错误调用，未必降低总成本。

### ④ “兼容 API”不再足以保证可替换性
OpenCode 的 thinking 签名、Pi 的加密推理估算、Codex 的 API-only 设置问题，以及 Codewhale 的 Schema 参数保真，均表明兼容性涉及协议之外的运行语义。

**开发者参考：**建立供应商回归矩阵，覆盖多轮推理、工具调用、流式中断、错误响应与成本元数据，而非仅验证简单文本请求。

### ⑤ 可解释性将成为企业采购与规模化使用的门槛
额度异常、缓存下降、审批结果缺失、错误类型被覆盖等反馈，说明用户需要的不只是“成功／失败”，而是可操作的原因与证据。

**开发者参考：**将模型身份、调用链追踪、权限决策、成本归因和错误保真纳入验收要求；采集参数、文件路径等遥测时同步评估隐私边界。

---

**综合结论：**当前没有足够证据支持单一“最成熟工具”的排名。技术决策者更应按部署模式、治理要求和扩展需求缩小候选范围，再用**真实长任务、非默认接入路径和故障恢复测试**验证选择；相较版本数量或 Issue 关闭率，这些指标更能反映生产可用性。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-04｜依据所提供的 20 条 PR、15 条 Issue**

> **数据口径：**PR 评论数均为 `undefined`、👍 均为 0，因此无法验证真实热度排名，也无法判断哪些 PR“评论活跃”。下文结合所给列表顺序、关联 Issue 和问题影响面筛选关注对象。所有展示的 PR 均标记为 **OPEN**，未提供 Draft、审核或合并计划信息。

## 1. 热门 Skills 排行：7 个重点关注对象

*以下为分析性关注榜，不是可验证的评论数排行榜。*

| Skill / PR | 功能与本次动态 | 社区关注焦点 | 当前状态 |
|---|---|---|---|
| **1. skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 用于创建、评估和优化 Skills；本次修复评估隔离、Windows 子进程处理和运行时错误分类。 | **评估结果是否可信。**相关 [#556](https://github.com/anthropics/skills/issues/556) 有 13 条评论，反映零触发率；[#1352](https://github.com/anthropics/skills/issues/1352) 有 6 条评论，指出并行评估误判。另有 [#1997](https://github.com/anthropics/skills/pull/1997) 修复 YAML 解析。 | **OPEN** |
| **2. mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742) | 用于构建 MCP 服务及连接工作流；适配 `mcp>=2` 的客户端导入名称和自定义 HTTP headers 配置。 | **依赖升级兼容性与认证连接。**底层 SDK 变化会直接影响 Skill 可执行性；该 PR 明确关联修复 [#1668](https://github.com/anthropics/skills/issues/1668)。 | **OPEN** |
| **3. webapp-testing** · [#1980](https://github.com/anthropics/skills/pull/1980) | 用于 Web 应用测试及测试服务启动；拟移除 `with_server.py` 中的 `shell=True`。 | **Agent 执行命令的安全边界。**PR 指出未经清理的命令字符串存在命令注入风险；另有 [#1976](https://github.com/anthropics/skills/pull/1976) 改进表单元素识别。 | **OPEN** |
| **4. docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 用于 Word 文档处理；将 LibreOffice 超时正确报告为错误，并检查修订标记是否真正清除。 | **避免“报告成功、产物却不正确”。**相关 [#2018](https://github.com/anthropics/skills/issues/2018) 还报告了合并文本片段后 XML 无效的问题。 | **OPEN** |
| **5. notion-spec-to-implementation** · [#1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格拆解为可实施任务、验收标准与进度跟踪；同一 PR 还提交了简历审计 Skill。 | **从需求文档到实施任务的闭环。**这是新增工作流方向，但未提供可核验的讨论量，也未确认两个 Skill 会否一并接纳。 | **OPEN** |
| **6. md2video-audio** · [#1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经由幻灯片生成流程转换为带配音的 MP4 视频。 | **文档内容的多模态复用。**“零成本”“专业级配音”为提交者描述，实际质量、依赖与使用成本尚无法从数据验证。 | **OPEN** |
| **7. pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 支持 Python 复古游戏创建、调试与验证，涵盖无头运行、输入驱动、画面检查和状态检查。 | **生成后如何验证交互式作品。**相比单纯生成代码，更强调运行证据与任务级检查；3 月创建、11 月仍有更新，但不能据此判断即将合并。 | **OPEN** |

## 2. 社区需求趋势

### ① 安全可信与来源治理：最强讨论信号
[#492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论**居所给 Issue 首位，关注社区 Skills 使用 `anthropic/` 命名空间带来的官方身份混淆与权限误授风险。  
**需求指向：**来源标识、权限边界、可信分发与审计；并不只是增加一个安全类 Skill。

### ② 团队级工作流：从个人安装转向组织复用
[#228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个赞**，希望在 Claude.ai 内直接共享组织 Skills，替代文件下载、聊天转发、手动上传。  
**需求指向：**组织共享库、统一分发与版本管理。该诉求属于更广义的 Skills 生态，并非 Claude Code 独有。

### ③ Skill 工程化：正确触发、可靠评估、控制上下文
[#556](https://github.com/anthropics/skills/issues/556) 与 [#1352](https://github.com/anthropics/skills/issues/1352) 集中反映触发评估失真；[#2064](https://github.com/anthropics/skills/issues/2064) 要求描述说明“何时使用”；[#1487](https://github.com/anthropics/skills/issues/1487) 报告单次注入约 156k tokens。  
**需求指向：**先把 Skill 的发现、触发、评测和按需加载做好，而非单纯扩充数量。

### ④ 长任务记忆与质量门禁：较明确的新 Skill 方向
[#1329](https://github.com/anthropics/skills/issues/1329) 的 compact-memory 提案有 **10 条评论**，希望压缩长期 Agent 状态；[#1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，提出任务前校准、对抗审查与交付验证。  
**需求指向：**低上下文开销的持续执行，以及可验证的结果质量。这里的“审查”是通用质量审查，不能直接等同于代码审查需求。

### ⑤ 文档生产：从“能生成”转向“不损坏、可交付”
[#2018](https://github.com/anthropics/skills/issues/2018) 反映 DOCX XML 完整性问题；[#189](https://github.com/anthropics/skills/issues/189) 有 **9 个赞**，反映文档与示例插件重复安装、占用上下文。  
**需求指向：**文档产物正确性、安装去重与使用体验，而不只是新增文档模板。

## 3. 高潜力待合并 Skills

**以下是优先跟踪清单，不是“近期必合并”预测。**数据缺少 PR 评论、审查意见和 CI 状态，不能确认讨论活跃度或落地时间。

| PR | 值得跟踪的原因 | 主要不确定性 |
|---|---|---|
| **[skill-creator #1298](https://github.com/anthropics/skills/pull/1298)** | 与多条高讨论度评估问题方向一致，影响 Skill 开发者对优化结果的判断。 | 不能确认是否完整解决上述 Issue，跨平台行为仍需验证。 |
| **[mcp-builder #1742](https://github.com/anthropics/skills/pull/1742)** | 有明确关联问题，针对 SDK 升级造成的具体兼容性断点。 | 兼容版本范围、回归测试与维护者审核情况未知。 |
| **[webapp-testing #1980](https://github.com/anthropics/skills/pull/1980)** | 涉及命令执行安全，风险优先级高。 | 移除 shell 后，原有命令链与启动工作流的兼容性需确认。 |
| **[docx #1792](https://github.com/anthropics/skills/pull/1792)** | 修复误报成功，并加入输出验证，直接提升文档交付可信度。 | 验证覆盖面及不同 LibreOffice 环境的行为未知。 |
| **[xlsx #2019](https://github.com/anthropics/skills/pull/2019)** | 修复工作表级名称及别名导致的外部链接漏检，关联 [#2013](https://github.com/anthropics/skills/issues/2013)，问题边界较清晰。 | 尚无评审与测试信息，无法判断合并准备程度。 |

**观察结论：**当前更值得优先跟踪的是已有核心 Skills 的安全、兼容与正确性补强；新增方向如 [Notion 规格转实施 #1245](https://github.com/anthropics/skills/pull/1245) 展示了工作流扩展潜力，但现有数据不足以证明其热度或近期落地概率。

## 4. Skills 生态洞察

**社区最集中的诉求，是让 Skills 从“能安装、能演示”升级为“来源可信、触发可靠、团队可复用、结果可验证”的生产级能力——安全信任与评估可靠性是最明确的信号。**参见 [#492](https://github.com/anthropics/skills/issues/492)、[#556](https://github.com/anthropics/skills/issues/556)、[#228](https://github.com/anthropics/skills/issues/228)。

---

# Claude Code 社区动态日报
**日期：2026-12-04｜来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

> 数据口径：本期窗口包含 2 个 Release、50 条更新的 Issue（提供了其中 30 条）和 0 条更新的 PR。以下分析基于已展示数据；Issue 更新时间均标注为 12 月 3 日，版本说明存在截断，用户报告不等同于官方确认。

## 1. 今日速览

Claude Code 连续发布 **v2.1.335、v2.1.336**，重点涉及企业托管配置、终端添加远程 MCP 连接器，以及命令参数补全。社区反馈集中在**执行隔离与权限继承、桌面端稳定性、远程控制可用性和额度透明度**；当前讨论量较低，尚不足以判断问题的普遍程度。

## 2. 版本发布

### [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)
- **企业托管配置增强**：支持应用 Enterprise Admin Console 管理的 hooks 和状态栏配置，包括控制台中已经保存的 hooks。
- **云平台端点配置扩展**：新增 base URL 支持，已展示的平台包括 Amazon Bedrock、Mantle 和 Google Cloud’s Agent Platform；后续名单被截断，无法完整确认。

**开发者价值：**企业团队可进一步集中管理自动化行为与状态展示，但上线前仍应验证 hooks 和现有权限策略的兼容性。

### [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)
- 新增 **`claude mcp add --web`**：付费套餐用户可从终端将远程 MCP 服务添加为 claude.ai 连接器。
- 为 `/model`、`/effort`、`/mcp`、`/advisor`、`/tui`、`/color` 的参数增加 **Tab 补全**。
- 说明还提及相关菜单的 Enter 行为调整，但文本被截断，本期不作进一步解读。

**开发者价值：**降低远程 MCP 配置成本，改善终端交互效率。

## 3. 社区热点 Issues

以下按潜在影响与开发者相关性筛选，而非单纯按评论量排序。

| Issue | 核心反馈与重要性 | 社区反应与状态 |
|---|---|---|
| [#113816：测试未隔离 HOME，真实 systemd 单元被删除](https://github.com/anthropics/claude-code/issues/113816) | 用户报告测试操作触及真实系统环境，并带有 `data-loss` 标签。若属实，涉及执行隔离边界与破坏性操作防护，应优先排查。 | **OPEN；1 评论、0 👍**。尚不能据此确认根因或影响范围。 |
| [#113805：配置覆盖继承的权限模式](https://github.com/anthropics/claude-code/issues/113805) | 据报告，`permissions.defaultMode` 会覆盖 `--inherit-permission-mode`，导致 agent-view 会话未沿用父会话权限。影响多会话策略的一致性。 | **OPEN；1 评论、0 👍**；标记 `has repro`。 |
| [#113840：Cowork 插件 hooks 无法识别用户](https://github.com/anthropics/claude-code/issues/113840) | 用户报告 tool-server 模式缺少 `CLAUDE_CODE_USER_EMAIL`，配置中也无 `oauthAccount`。可能影响依赖用户身份的插件逻辑和审计。报告环境为 2.1.335。 | **OPEN；0 评论、0 👍**；标记为可复现的回归问题。 |
| [#113827：Windows 配置目录重建后 CPU 持续占用](https://github.com/anthropics/claude-code/issues/113827) | 用户报告删除并重建 managed-settings 目录后，每个会话持续占用一个 CPU 核心。对多会话及企业配置部署场景尤其值得关注。 | **OPEN；0 评论、0 👍**；提供可复现触发条件。 |
| [#113828：停止父会话会终止已分离的后代会话](https://github.com/anthropics/claude-code/issues/113828) | Windows 桌面端的停止操作据报会波及 detached 后代会话，关系到并行任务的生命周期边界与长任务可靠性。 | **OPEN；0 评论、0 👍**；标记 `regression`、`has repro`。 |
| [#113839：计划任务无法生成 API trigger token](https://github.com/anthropics/claude-code/issues/113839) | 可能阻断依赖 API 触发的计划任务自动化流程，是无人值守使用场景的重要问题。 | **OPEN；0 评论、1 👍**；标记为可复现的回归问题。 |
| [#113848：Remote Control 登录过期后需本机重新认证](https://github.com/anthropics/claude-code/issues/113848) | 用户离开 Mac 后遇到认证过期，无法远程恢复访问。暴露出远程控制在认证续期与故障恢复方面的体验缺口。 | **OPEN；0 评论、0 👍**；标记为功能增强需求。 |
| [#113831：无主动操作时额度大量消耗且无法追踪](https://github.com/anthropics/claude-code/issues/113831) | 用户称不到四小时消耗约一半周额度，且期间没有主动操作。核心关注点是用量归因与可核查性，消耗原因尚未确认。 | **OPEN；0 评论、0 👍**；当前为单个用户报告。 |
| [#113826：Windows 桌面端 WebView 无响应后无法恢复](https://github.com/anthropics/claude-code/issues/113826) | 用户报告 Code 标签页失去响应，并称此前关闭的问题再次出现。直接影响桌面端持续工作能力。 | **OPEN；0 评论、0 👍**；标记 `regression`。 |
| [#113821：Ctrl+C 同时停止所有后台 Agent，且无法恢复](https://github.com/anthropics/claude-code/issues/113821) | 用户希望避免一次中断终止全部后台任务，并改善恢复能力。对多 Agent 并行开发中的工作保存和操作可预期性很重要。 | **OPEN；0 评论、0 👍**；标记为功能增强需求。 |

**热度判断：**以上条目最多仅有 1 条评论，适合作为风险观察清单，不宜描述为已经形成广泛共识的社区热点。

## 4. 重要 PR 进展

本期提供的数据中，**过去 24 小时更新的 PR 为 0 条**，因此没有可列出的重要 PR，也无法从 PR 层面确认上述问题的修复进展。

跟踪入口：[Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 5. 功能需求趋势

### ① 更明确的权限与文件保护边界
需求不仅是减少确认弹窗，还包括权限继承一致、测试不触及真实环境，以及避免输出重定向覆盖已有文件。  
相关：[权限继承 #113805](https://github.com/anthropics/claude-code/issues/113805) · [文件覆盖保护 #113830](https://github.com/anthropics/claude-code/issues/113830)

### ② 多 Agent 任务的独立控制与恢复
后台 Agent 和 detached 会话需要更清晰的停止范围、确认机制和恢复能力，避免父会话操作意外终止并行工作。  
相关：[后台 Agent 中断 #113821](https://github.com/anthropics/claude-code/issues/113821) · [后代会话停止传播 #113828](https://github.com/anthropics/claude-code/issues/113828)

### ③ 远程与计划任务的无人值守可靠性
远程认证过期、主机休眠后的连接恢复，以及计划任务触发失败，说明“离开机器后仍能可靠运行”是值得关注的需求方向。  
相关：[远程认证 #113848](https://github.com/anthropics/claude-code/issues/113848) · [休眠后不可达 #113838](https://github.com/anthropics/claude-code/issues/113838) · [任务启动失败 #113845](https://github.com/anthropics/claude-code/issues/113845)

### ④ 额度透明度与更高用量空间
反馈同时覆盖异常消耗、账户间消耗差异和更高套餐容量诉求。当前无法确认计量存在缺陷，但用量可解释性是共同痛点。  
相关：[额度追踪 #113831](https://github.com/anthropics/claude-code/issues/113831) · [账户消耗差异 #113832](https://github.com/anthropics/claude-code/issues/113832) · [更高额度需求 #113834](https://github.com/anthropics/claude-code/issues/113834)

### ⑤ 桌面工作区的上下文连续性
用户希望浏览器标签与历史不因开发服务器停止而丢失，项目内也能一致调用已有 skills。  
相关：[Browser 状态保留 #113842](https://github.com/anthropics/claude-code/issues/113842) · [项目 skills 调用 #113829](https://github.com/anthropics/claude-code/issues/113829)

## 6. 开发者关注点

- **高风险任务先验证隔离边界。**涉及系统服务、真实用户目录或重要文件的测试，建议使用隔离环境并保留备份，不应仅依赖提示词约束。[#113816](https://github.com/anthropics/claude-code/issues/113816)
- **企业配置升级要覆盖身份与权限回归测试。**本期新增托管 hooks 能力，而已有报告涉及 hooks 身份缺失和权限继承异常；二者是否相关尚无证据。[#113840](https://github.com/anthropics/claude-code/issues/113840) · [#113805](https://github.com/anthropics/claude-code/issues/113805)
- **长任务要保留可恢复的中间结果。**多 Agent 使用者应特别验证 Ctrl+C、Stop 与 detach 的实际影响范围。[#113821](https://github.com/anthropics/claude-code/issues/113821) · [#113828](https://github.com/anthropics/claude-code/issues/113828)
- **桌面端稳定性与用量可观测性值得持续跟踪。**出现异常时，记录版本、会话时间、后台任务和用量变化，有助于区分环境问题、产品行为与潜在缺陷。[#113826](https://github.com/anthropics/claude-code/issues/113826) · [#113831](https://github.com/anthropics/claude-code/issues/113831)

**本期判断：**产品更新继续强化企业治理与连接能力；从所展示的社区反馈看，开发者更迫切需要的是执行安全、任务可恢复性和资源消耗的可解释性。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-04｜数据来源：[openai/codex](https://github.com/openai/codex)**

> 统计口径：基于所提供的过去 24 小时数据，涵盖 10 个 Release，以及 50 条更新 Issue、50 条更新 PR 中展示的 30 条 Issue 和 20 条 PR。所展示条目的创建、更新日期均为 12 月 3 日。Issue 描述属于用户报告，尚不等于官方确认；PR 标记为 **CLOSED 不代表已合并**，下文不将其视为已发布修复。

## 一、今日速览

Codex 在统计窗口内连续发布 **10 个 `0.175.0` Alpha 版本**，但发布说明未披露具体变更。社区反馈主要集中在桌面端稳定性：自定义 API 配置下打开设置卡顿、额度显示与实际可用性不一致，以及远程会话无法恢复。

开发侧值得关注的方向包括 **权限作用域收敛、Guardian 审查输入控制、连接与鉴权问题可观测性**；不过，现有数据不足以确认这些 PR 已合并或进入上述 Alpha 版本。

## 二、版本发布

### `0.175.0-alpha.17` 至 `0.175.0-alpha.26`

共提供 10 个 Alpha 发布记录，最新为 **`rust-v0.175.0-alpha.26`**。各版本说明仅有版本标题，**无法据此总结新增功能、修复清单或兼容性变化**，也不能直接将下文 PR 对应到发布版本。

- 最新版本：[alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.26)
- 其余版本：[alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.25)、[alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.24)、[alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.23)、[alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.22)、[alpha.21](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.21)、[alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.20)、[alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.19)、[alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.18)、[alpha.17](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.17)

**升级建议：**将其视为预发布版本，在隔离环境验证关键工作流；不要仅凭版本号连续增长判断相关问题已经解决。

## 三、社区热点 Issues：10 项重点关注

以下按潜在影响和技术相关性筛选，而非单纯按评论数排序。**10 项均为 OPEN、👍 均为 0**；评论数仅为 1—3 条，尚不足以判断广泛影响范围。

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| [#65495 自定义 Provider 导致设置页重连风暴](https://github.com/openai/codex/issues/65495) | 用户报告在 `requires_openai_auth = false` 配置下，打开设置触发约 **400 次/秒重连、100% CPU、约 160 MB/小时日志**。若复现，对 API-only 用户有明显资源与可用性影响。数字来自报告，未经独立验证。 | 1 条评论；提供了多个构建版本和配置条件，便于进一步定位。 |
| [#65507 Windows API-only 模式打开设置冻结](https://github.com/openai/codex/issues/65507) | 自定义 API Provider、未登录 ChatGPT 时，设置页冻结。与 #65495 在触发场景上相近，但尚不能认定根因相同。 | **3 条评论，并列所展示 Issue 最高**；值得联合跟踪跨平台表现。 |
| [#65503 Business 额度剩余 100% 仍被限流](https://github.com/openai/codex/issues/65503) | 用户称 Windows 桌面端立即阻止请求，而 Web 端可用。影响付费用户的基本使用，也暴露额度展示与请求准入之间的不一致。 | **3 条评论，并列最高**；另有 macOS 类似报告 [#65525](https://github.com/openai/codex/issues/65525)，但不能据此确认同一故障。 |
| [#65516 命令拒绝规则疑似被绕过](https://github.com/openai/codex/issues/65516) | 用户报告已禁止 `git commit`，仍出现规则绕过。涉及命令执行权限边界，安全敏感度高，应优先验证；目前不能据此认定漏洞成立。 | 1 条评论；尚无已确认修复信息。 |
| [#65579 远程聊天完成后仍被 app-server 锁定](https://github.com/openai/codex/issues/65579) | Android 连接 Ubuntu 主机后，已完成聊天仍提示需关闭其他会话，且两端均无法恢复。直接影响跨设备持续工作。 | 1 条评论；报告称其中一个会话自行恢复，提示问题可能具有间歇性。 |
| [#65508 macOS Computer Use 导致挂起或断流](https://github.com/openai/codex/issues/65508) | 在操控远程 Windows 应用时，操作或后续屏幕检查可能中断 Codex 流。对依赖 GUI 自动化的工作流影响较大。 | 2 条评论；提供了具体远程操作场景。 |
| [#65558 `codex exec -m` 拒绝账号可用模型](https://github.com/openai/codex/issues/65558) | 较旧捆绑 CLI 拒绝显式模型选择，同机同账号在新版 CLI 中可用；默认运行又未清晰显示实际模型。涉及版本兼容与自动化可复现性。 | 2 条评论；报告包含跨版本对照，诊断价值较高。 |
| [#65566 授权代码审查反复触发安全拦截](https://github.com/openai/codex/issues/65566) | 用户称合法代码审查被网络安全检查反复打断。值得关注安全策略与正常审查任务之间的边界，以及拒绝原因是否足够明确。 | 2 条评论；现有摘要不足以判断拦截是否属于误判。 |
| [#65534 目标自动续执行反复出现 `invalid_prompt`](https://github.com/openai/codex/issues/65534) | 桌面端目标续执行失败，会破坏长任务的连续性。需进一步区分客户端、后端请求构造与模型行为问题。 | 1 条评论；尚无明确根因或处理结论。 |
| [#65519 VS Code 审查视图两侧显示相同内容](https://github.com/openai/codex/issues/65519) | 字符串重命名后，Review Changes 两侧展示相同字符串。差异视图可信度是人工审查的基础，异常会增加错误接受修改的风险。 | 1 条评论；来自 Windows / VS Code 扩展使用场景。 |

## 四、重要 PR 进展：10 项值得跟踪

**以下 PR 均标记为 CLOSED；数据未提供合并状态，评论数为 `undefined`，因此无法评估讨论热度。**下表概述提交内容，不代表功能已交付。

| PR | 功能或修复内容 | 技术意义 |
|---|---|---|
| [#65580 自定义状态栏及时刷新与读取重试](https://github.com/openai/codex/pull/65580) | 针对状态栏轮询延迟，以及一次超时或服务错误后停止刷新问题调整刷新与重试逻辑。 | 改善状态信息时效性与故障恢复能力。 |
| [#65578 追踪旧版 CLI 配置覆盖参数使用情况](https://github.com/openai/codex/pull/65578) | 记录显式 `-c` / `--config` 的使用指标，识别旧配置键及其对共享后台服务器使用的影响。 | 为参数迁移提供依据；依赖这些参数的脚本值得持续关注。 |
| [#65577 限制 Guardian 同步审查的 MCP 输入规模](https://github.com/openai/codex/pull/65577) | 为发送给 Guardian 的 planned-action JSON 应用弹性条目上限，参数可容纳时仍使用完整内容。 | 避免大型 MCP 参数耗尽审查输入预算。 |
| [#65572 展示首次 WebSocket 长等待重试提示](https://github.com/openai/codex/pull/65572) | 在服务端要求较长首次重试等待时显示重连提示。 | 减少“无响应”误判，提升连接状态透明度。 |
| [#65570 在轮次分析中区分请求授权拒绝](https://github.com/openai/codex/pull/65570) | 对符合条件的 HTTP 403 响应记录 `RequestAuthorizationDenied` 子原因。 | 便于区分 Provider 明确拒绝授权与其他 403 连接故障。 |
| [#65564 允许按模型覆盖 Code Mode 工具目录格式](https://github.com/openai/codex/pull/65564) | 支持模型选择自身的 `ALL_TOOLS` 格式，未覆盖模型继续采用运行时默认值。 | 增强多模型工具调用适配能力。 |
| [#65563 将 `--approve-for-me` 限定于初始会话](https://github.com/openai/codex/pull/65563) | 调整新启动、恢复和分叉时的权限预设应用范围，避免影响后续会话。 | 收敛权限作用域，减少跨会话副作用。 |
| [#65560 为直接 Apps 工具调用记录轮次里程碑](https://github.com/openai/codex/pull/65560) | 首次符合资源匹配、校验与准入条件的直接 Apps MCP 调用开始时，触发 `DirectAppsToolStart`。 | 为工具启动阶段提供更精确的事件观测点。 |
| [#65551 保留托管多智能体 Skill 指引](https://github.com/openai/codex/pull/65551) | 在覆盖多智能体模式提示时，保留使用工具前读取托管 Skill 的指导。 | 防止自定义提示意外移除必要的多智能体使用说明。 |
| [#65571 为按轮次缓存 Web 搜索元数据打基础](https://github.com/openai/codex/pull/65571) | 定义实验性 v2 搜索记录，并增加测试用途的历史条目提取代码。 | 属于底层准备工作，不能解读为搜索缓存功能已经上线。 |

## 五、功能需求趋势

基于已展示的 Issue，可归纳出以下方向；这些是定性信号，并非完整 50 条 Issue 的频次排名。

1. **桌面端成为统一的本地 AI 工作入口**  
   用户希望在 Codex 内使用常规对话能力，同时访问本地文件、仓库与共享项目记忆；也希望 ChatGPT、Codex、Work、Dots 之间原生双向通信。  
   相关：[本地文件与项目记忆 #65573](https://github.com/openai/codex/issues/65573)、[跨产品通信 #65568](https://github.com/openai/codex/issues/65568)。

2. **远程工作需要保留会话与项目结构**  
   需求已不只是“连接成功”，还包括会话可恢复、项目组织一致，以及远程工具调用有明确结果。  
   相关：[跨 Mac 项目组织 #65539](https://github.com/openai/codex/issues/65539)、[远程线程调用无响应 #65509](https://github.com/openai/codex/issues/65509)。

3. **自定义 Provider 与模型选择需要更可靠**  
   API-only、Azure 等配置下的设置页与鉴权表现，以及 CLI 模型目录兼容性，是非默认接入路径的关键短板。  
   相关：[Azure 设置页鉴权重试 #65530](https://github.com/openai/codex/issues/65530)、[CLI 模型选择 #65558](https://github.com/openai/codex/issues/65558)。

4. **TUI 与桌面交互需要补齐可用性细节**  
   包括从终端打开 Markdown 本地图片、保留服务器原始错误原因，以及修复输入法组合输入问题。  
   相关：[图片打开动作 #65556](https://github.com/openai/codex/issues/65556)、[`/goal` 错误信息 #65567](https://github.com/openai/codex/issues/65567)、[韩文输入法 #65542](https://github.com/openai/codex/issues/65542)。

5. **长任务与计划执行需要更强连续性**  
   用户期待回答插入问题后继续原计划，而不是停止执行；多步骤任务的完成度与工具调用可靠性仍需关注。  
   相关：[Plan Skill 中断 #65548](https://github.com/openai/codex/issues/65548)、[实现任务零工具调用 #65491](https://github.com/openai/codex/issues/65491)。

## 六、开发者关注点

- **先保障可用，再扩展能力。** 设置页冻结、白屏、重连风暴会直接阻断工作，优先级高于交互增强。排查时应记录桌面版本、内置 app-server 版本及 Provider 配置。  
  参考：[设置页重连 #65495](https://github.com/openai/codex/issues/65495)、[Windows 白屏 #65526](https://github.com/openai/codex/issues/65526)。

- **额度与实际执行状态必须可解释。** “显示 100% 可用却被拒绝”和异常额度增长报告，反映出用户需要更一致的状态展示与更清晰的诊断信息。  
  参考：[额度拒绝 #65503](https://github.com/openai/codex/issues/65503)、[额度消耗反馈 #65529](https://github.com/openai/codex/issues/65529)。

- **权限控制需要同时做到有效和精准。** 拒绝规则疑似失效与正常审查被拦截，是不同方向的安全痛点，不能通过简单放宽或收紧策略统一解决。  
  参考：[命令拒绝规则 #65516](https://github.com/openai/codex/issues/65516)、[代码审查拦截 #65566](https://github.com/openai/codex/issues/65566)。

- **自动化依赖可复现性和明确错误。** 开发者需要知道实际模型、失败原因和任务是否仍在推进，而不是只有泛化错误或静默停止。  
  参考：[模型选择与展示 #65558](https://github.com/openai/codex/issues/65558)、[TUI 错误原因丢失 #65567](https://github.com/openai/codex/issues/65567)。

**今日判断：**本期最值得跟踪的不是新增了多少能力，而是桌面端、多 Provider 和远程会话等复杂路径能否稳定运行。建议优先观察高影响问题的复现与官方回应，再根据可核验的合并、发布记录决定升级。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-04

> 数据范围：所提供的过去 24 小时 GitHub 更新，记录日期均为 2026-12-03。窗口内共包含 **1 个 Release、1 条 Issue、7 条 PR**；以下全部列出，不补足至 10 条。PR 的 `CLOSED` 状态不等同于已合并，缺失的评论数据不视为零评论。

## 1. 今日速览

Gemini CLI 发布新 Nightly，为 Web 搜索加入时间限制，并在操作中止后停止重试，改善搜索调用的可控性。开发侧主要围绕长会话上下文压缩、Docker 沙箱运行时及外部 CLI Agent 委派文档展开，目前相关改进仍以开放 PR 为主。Issue 样本仅有一条评测结果核验请求，尚不足以判断广泛的社区需求趋势。

## 2. 版本发布

### [v0.73.0-nightly.20261203.gd2d10b90a](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261203.gd2d10b90a)

- **核心修复**：为 Web 搜索增加时间限制，并在收到中止信号后停止重试，见 [PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415)。
- **开发者价值**：降低搜索调用长时间等待、取消后继续重试的风险。
- **首次贡献**：@sanvisasanapuri 通过该修复完成首次贡献。

**发布链路观察**：自动回补 [PR #30598](https://github.com/google-gemini/gemini-cli/pull/30598) 已关闭，其目标是将同一修复带入 `0.73.0-preview.3`；现有数据不足以确认该预览版本是否已发布。

## 3. 社区热点 Issues

本期仅有 **1 条** Issue 更新，无法选出 10 条，也不宜据此形成热度排名。

### [#30599：核验 Papers with Code 上的评测结果](https://github.com/google-gemini/gemini-cli/issues/30599)

- **状态**：已关闭，带有 `status/need-triage` 标签。
- **内容**：作者 NielsRogge 自述来自 Hugging Face 开源团队，请求核验已收录至 Papers with Code 的论文与评测结果；摘要提及 Gemini 3.8 Flash 和 3.8 Flash Cyber。
- **为何值得关注**：涉及模型评测信息的准确性与可追溯性，但并非直接的 CLI 功能请求，也不能据此推断 Gemini CLI 的模型支持变化。
- **社区反应**：1 条评论、0 个 👍。未提供评论正文及关闭原因，无法判断核验结论。

## 4. 重要 PR 进展

| PR | 状态 | 功能或修复内容及意义 |
|---|---|---|
| [#30597：改进旧工具响应折叠](https://github.com/google-gemini/gemini-cli/pull/30597) | 开放 | 让 `collapseOlderFunctionResponses` 具备幂等性，并以批量可回收字节阈值控制内存压力下的折叠，目标是在长会话中保留跨轮次隐式提示缓存。值得关注上下文压缩与缓存稳定性的平衡。 |
| [#30601：重构 Docker 沙箱运行时](https://github.com/google-gemini/gemini-cli/pull/30601) | 开放 | 提出基于 Node 22 的三阶段构建原型，交付自包含 esbuild `bundle/` 与预构建 `@lydell/node-pty`，替代运行时安装 workspace tarball 和完整 `node_modules` 的方式。关注交付产物一致性与运行时精简，尚无实际体积或性能数据。 |
| [#30603：补充外部 CLI Agent 委派文档](https://github.com/google-gemini/gemini-cli/pull/30603) | 开放 | 说明通过自定义命令中的 `!{...}` 调用外部终端 Agent 的方式及风险，包括交互参数导致阻塞、无界标准输出挤占提示上下文。这是现有机制的文档补充，并非新增专用委派 API。 |
| [#30594：更新工作区依赖和沙箱版本锁定](https://github.com/google-gemini/gemini-cli/pull/30594) | 开放 | 更新 workspace 依赖、根级 `overrides`、沙箱运行时包版本及相关锁文件，涉及 `glob`、`tar`、`ws`、`ajv` 等。重点关注依赖兼容性与构建可复现性；不能据此断言存在特定安全漏洞。 |
| [#30598：将搜索修复回补至 Preview 分支](https://github.com/google-gemini/gemini-cli/pull/30598) | 已关闭 | 自动 cherry-pick 提交 `d2d10b9`，目标是从 `0.73.0-preview.2` 生成 `0.73.0-preview.3`。仅凭关闭状态不能确认已合并或发布。 |
| [#30595：升级 `tar` 至 8.1.0](https://github.com/google-gemini/gemini-cli/pull/30595) | 已关闭 | Dependabot 提议将 `tar` 从 `7.5.22` 升至 `8.1.0`，属于跨主版本依赖更新。数据未说明关闭原因，不能确认升级已落地。 |
| [#30596：Nightly 版本号更新](https://github.com/google-gemini/gemini-cli/pull/30596) | 开放 | 自动将版本号更新为 `0.73.0-nightly.20261203.gd2d10b90a`，属于发布流程维护，不包含独立功能变更。 |

**互动说明**：上述 PR 的评论数均未提供，👍 均为 0，无法据此判断讨论热度或社区共识。

## 5. 功能需求趋势

**仅依据 Issue 样本**，本期唯一明确方向是评测结果核验，不能推导出 IDE 集成、性能优化或新模型支持等需求的热度排序。结合 PR，可观察到以下开发方向，但不应将其等同于高频用户需求：

- **评测信息可信度**：关注公开论文与评测结果是否准确、可核验。见 [Issue #30599](https://github.com/google-gemini/gemini-cli/issues/30599)。
- **长会话稳定性与缓存保留**：尝试减少工具响应压缩对隐式提示缓存的影响。见 [PR #30597](https://github.com/google-gemini/gemini-cli/pull/30597)。
- **外部 Agent 协作**：补齐 CLI 间委派的使用说明和运行边界。见 [PR #30603](https://github.com/google-gemini/gemini-cli/pull/30603)。
- **沙箱交付与依赖维护**：推进容器运行时精简、依赖版本同步及构建一致性。见 [PR #30601](https://github.com/google-gemini/gemini-cli/pull/30601)、[PR #30594](https://github.com/google-gemini/gemini-cli/pull/30594)。

## 6. 开发者关注点

当前数据反映的是具体工程痛点，尚不足以认定为“高频反馈”：

1. **工具调用应可超时、可取消**：Web 搜索需要明确的等待上限，中止后不应继续重试；相关修复已进入本期 Nightly。见 [PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415)。
2. **上下文压缩需兼顾缓存稳定性**：长会话不仅要回收上下文空间，也要避免重复折叠或过早折叠干扰缓存。见 [PR #30597](https://github.com/google-gemini/gemini-cli/pull/30597)。
3. **外部 Agent 调用需要明确边界**：应避免交互模式阻塞，并约束输出规模，防止提示上下文被大量输出占用。见 [PR #30603](https://github.com/google-gemini/gemini-cli/pull/30603)。
4. **容器交付需保持一致、易维护**：构建产物、原生模块和运行时依赖的组织方式，是当前沙箱改造的重要关注点。见 [PR #30601](https://github.com/google-gemini/gemini-cli/pull/30601)、[PR #30594](https://github.com/google-gemini/gemini-cli/pull/30594)。

**后续重点**：跟踪长会话压缩改进和 Docker 重构的评审结果，并确认 Web 搜索修复是否进入已发布的 Preview 版本。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-04**  
**项目：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 本报基于所提供的过去 24 小时数据整理。部分 Release 说明被截断；Issue 内容为用户报告，不代表已获官方确认。数据中个别更新时间落在 12 月 2 日，统计口径以提供的清单为准。

## 1. 今日速览

今日发布清单包含 **4 个版本**，主要围绕插件安装、扩展预加载、设置界面及 MCP/远程模式体验改进。社区反馈集中在 **OpenTelemetry 可观测性、长会话内存占用，以及输出可见性和跨平台稳定性**。

本次提供的 19 条 Issue 中，17 条仍开放、2 条已关闭；评论和点赞整体较少，尚不足以判断广泛共识。**没有提供更新的 PR**，因此本期不列举 PR 进展。

## 2. 版本发布

| 版本 | 已披露的主要更新 | 开发者意义 |
|---|---|---|
| [v1.0.121-0](https://github.com/github/copilot-cli/releases/tag/v1.0.121-0) | 支持从 HTTPS ZIP 安装 marketplace 插件，可选 SHA-256 校验；`/settings` 与 `/config` 共用跨会话设置面板；主题命令打开实时预览选择器 | 扩展插件分发方式，并改善配置入口一致性；来源可信时可结合校验值验证归档完整性 |
| [v1.0.120](https://github.com/github/copilot-cli/releases/tag/v1.0.120) | 增加可重复指定的 `--extension-preload`，在本地会话的扩展启动前加载受信任 Node.js 模块；`--blind` 可配合 `--model` 隐藏终端中的模型选择 | 为扩展初始化和模型盲测提供支持；预加载代码需谨慎信任 |
| [v1.0.120-2](https://github.com/github/copilot-cli/releases/tag/v1.0.120-2) | 修复插件重载与 `/cd` 重叠时出现重复 MCP 策略警告；非交互模式使用 `--remote` 时向 stderr 提示，不改变 stdout | 减少重复告警，并避免远程模式提示干扰脚本标准输出 |
| [v1.0.120-1](https://github.com/github/copilot-cli/releases/tag/v1.0.120-1) | 同样列出 `--extension-preload` 与 `--blind`；另有 MCP 注册表策略相关修复，但说明不完整 | 与正式版存在重叠，不宜视为两组独立新增功能 |

**说明：**时间线交互、扩展授权、会话及记忆导入等条目的说明被截断，本报不推断其完整行为。

## 3. 社区热点 Issues：10 项重点关注

以下按潜在影响和技术代表性选取，**不是按热度排名**。10 项均为开放状态；除特别注明外，均为 **0 评论、0 👍**。

### 1. 长会话恢复可能占用大量原生内存
**[#5654](https://github.com/github/copilot-cli/issues/5654) · `area:sessions`**

- **反馈：**`--resume` 的内存占用随 `events.jsonl` 事件数量增长；报告称百万事件约占 4.4 GB，部分场景可达 13 GB，并附合成复现。
- **重要性：**直接影响长时间代理任务和历史会话复用，值得优先验证内存增长及空闲释放行为。
- **社区反应：**暂无评论或点赞，尚无公开讨论确认影响范围。

### 2. Windows 沙箱内 `rg` 可能无限等待
**[#5662](https://github.com/github/copilot-cli/issues/5662) · `triage`**

- **反馈：**启用 `--sandbox` 后，PowerShell 中未指定路径的 `rg` 命令可能因 stdin 管道保持打开而阻塞，拖延会话完成。
- **重要性：**涉及常见代码搜索操作，同时覆盖 CLI 和 SDK 沙箱场景，可能阻断日常自动化流程。
- **社区反应：**尚处待分诊状态，无新增互动。

### 3. 最终答案可能被归为 reasoning 而不可见
**[#5664](https://github.com/github/copilot-cli/issues/5664) · `triage`**

- **反馈：**用户称部分 `narration` 内容被作为 reasoning 展示，且自 1.0.118 起，`task_complete` 摘要不再重复相关答案。
- **重要性：**可能造成“任务已完成但用户拿不到结果”的交付问题；需区分模型输出结构与终端渲染责任。
- **社区反应：**暂无互动，尚待维护者确认。

### 4. 远程 MCP OAuth 凭据无法稳定复用
**[#5651](https://github.com/github/copilot-cli/issues/5651) · `triage:needs-human`**

- **反馈：**桌面端使用受 OAuth 保护的远程 MCP 服务时反复要求登录；一名用户报告每天至少发生 5 次。
- **重要性：**影响企业身份认证和多 MCP 服务连续使用，值得排查凭据持久化及刷新授权链路。
- **社区反应：****1 条评论、0 👍**，已标记需人工处理；不能据此推断 CLI 全面受影响。

### 5. 同一 MCP 工具在不同 Hook 中名称不一致
**[#5655](https://github.com/github/copilot-cli/issues/5655) · `area:plugins`、`area:mcp`**

- **反馈：**`preToolUse` 使用 `server-tool`，而 `permissionRequest` 使用 `server/tool`，同一匹配规则难以覆盖两者。
- **重要性：**增加权限策略、审计 Hook 和插件集成的复杂度，容易造成规则匹配遗漏。
- **社区反应：****1 条评论、0 👍**，已有明确领域标签。

### 6. OTel 缺少权限模式及逐次审批结果
**[#5657](https://github.com/github/copilot-cli/issues/5657) · `triage`**

- **需求：**记录会话权限模式，以及工具调用是自动批准、人工批准还是拒绝。
- **重要性：**有助于区分人工授权与代理自主执行，是安全审计和自动化治理的重要上下文。
- **社区反应：**暂无互动，属于同一作者集中提出的可观测性需求之一。

### 7. OTel 缺少插件、Hook 等组件的来源信息
**[#5658](https://github.com/github/copilot-cli/issues/5658) · `triage`**

- **需求：**为 Hook、技能、自定义代理、插件及 MCP 配置记录来源、路径和 SHA-256。
- **重要性：**有利于配置追溯、供应链审计和复现运行环境，但需兼顾路径等信息的隐私边界。
- **社区反应：**暂无互动，尚无采纳信号。

### 8. 模型请求未传播 OTel trace context
**[#5653](https://github.com/github/copilot-cli/issues/5653) · `area:non-interactive`**

- **反馈：**CLI 创建了 `chat` span，但出站模型请求未携带对应的 `traceparent` / `tracestate`。
- **重要性：**可能打断 CLI、模型网关与后端推理之间的端到端追踪，增加延迟及错误定位难度。
- **社区反应：**暂无评论或点赞。

### 9. macOS 周期调度可能静默漏触发
**[#5665](https://github.com/github/copilot-cli/issues/5665) · `triage`**

- **反馈：**用户称 `/every` 工作日任务首日成功，次日即使会话运行、设备唤醒且计划有效，也未触发。
- **重要性：**定时代理任务不仅需要执行成功，还需要漏执行检测与可诊断性。
- **社区反应：**暂无互动；报告环境为 CLI 1.0.118，不能直接认定最新版本仍存在问题。

### 10. 恢复会话后开启远程访问发生元数据冲突
**[#5656](https://github.com/github/copilot-cli/issues/5656) · `area:sessions`、`area:platform-windows`**

- **反馈：**在 Windows、CLI 1.0.119 下，`workspace.yaml` 的 `cwd` 与 AHP 目录中的 `working_directory` 不一致，导致 `host.publishSession` 失败。
- **重要性：**涉及会话恢复、工作目录及远程发布之间的一致性，影响本地到远程的工作流衔接。
- **社区反应：**暂无互动，已归入会话及 Windows 领域。

## 4. 重要 PR 进展

**本次数据中，过去 24 小时更新的 PR 为 0 条。**无法选取 10 个重要 PR，也不能将上述 Issue 或发布条目视为已合并的修复。

可后续关注 [仓库 PR 列表](https://github.com/github/copilot-cli/pulls)，确认重点问题是否出现实现、测试或关联修复。

## 5. 功能需求趋势

### 可观测性从“记录调用”走向“可审计、可关联”
6 条 Issue 涉及 OTel：工具参数格式、目标 URL/文件路径、MCP 服务元数据、组件来源、审批结果及 trace context。**其中 5 条来自同一作者**，表明需求具有体系性，但不宜将数量直接解读为广泛社区共识。

相关：[参数 schema #5661](https://github.com/github/copilot-cli/issues/5661)、[目标属性 #5660](https://github.com/github/copilot-cli/issues/5660)、[MCP 元数据 #5659](https://github.com/github/copilot-cli/issues/5659)、[#5658](https://github.com/github/copilot-cli/issues/5658)、[#5657](https://github.com/github/copilot-cli/issues/5657)、[#5653](https://github.com/github/copilot-cli/issues/5653)。

### 长会话需要更高容量和更可靠的状态管理
需求既包括降低恢复会话的资源开销，也包括提高单会话图片容量；另有向 MCP 请求传递 session ID 的诉求，但该 Issue 已关闭，提供的数据未说明原因。

相关：[内存 #5654](https://github.com/github/copilot-cli/issues/5654)、[图片上限 #5669](https://github.com/github/copilot-cli/issues/5669)、[session ID #5652](https://github.com/github/copilot-cli/issues/5652)。

### 输出呈现强调可见、持久和可复制
用户希望恢复更完整、持久的 reasoning 展示，同时反馈最终答案不可见、复制文本丢失行首空格。共同指向终端输出的可读性与可复用性。

相关：[reasoning 展示 #5666](https://github.com/github/copilot-cli/issues/5666)、[答案可见性 #5664](https://github.com/github/copilot-cli/issues/5664)、[复制缩进 #5663](https://github.com/github/copilot-cli/issues/5663)。

### 自动化与远程工作流更关注可靠性
沙箱阻塞、调度漏触发、远程发布失败及反复登录，反映开发者对无人值守执行和跨环境连续工作的稳定性要求。

相关：[#5662](https://github.com/github/copilot-cli/issues/5662)、[#5665](https://github.com/github/copilot-cli/issues/5665)、[#5656](https://github.com/github/copilot-cli/issues/5656)、[#5651](https://github.com/github/copilot-cli/issues/5651)。

## 6. 开发者关注点

- **优先保障任务能完成、结果能拿到。**沙箱挂起、漏调度和答案不可见，比界面细节更可能直接阻断交付。参考：[#5662](https://github.com/github/copilot-cli/issues/5662)、[#5665](https://github.com/github/copilot-cli/issues/5665)、[#5664](https://github.com/github/copilot-cli/issues/5664)。
- **为长期运行建立资源与身份边界。**建议重点回归大历史会话恢复、工作目录变化及远程发布，而非仅验证新会话。参考：[#5654](https://github.com/github/copilot-cli/issues/5654)、[#5656](https://github.com/github/copilot-cli/issues/5656)。
- **权限与审计接口需要一致且明确。**Hook 工具名规范、审批结果和组件来源应能相互关联，减少自建治理系统的适配成本。参考：[#5655](https://github.com/github/copilot-cli/issues/5655)、[#5657](https://github.com/github/copilot-cli/issues/5657)、[#5658](https://github.com/github/copilot-cli/issues/5658)。

**总体判断：**本期最值得跟踪的不是新增模型或 IDE 集成，而是 Copilot CLI 在复杂、长时、可审计工作流中的工程可靠性。当前讨论量有限，后续应以复现结果、维护者确认和关联 PR 为准。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-04

> 仓库：[anomalyco/opencode](https://github.com/anomalyco/opencode)  
> 统计口径：基于提供的过去 24 小时数据，条目时间均显示为 12 月 3 日；Issue、PR 分别展示了 50 条中的 30 条与 20 条。**CLOSED 不等同于已修复或已合并**，PR 评论数缺失，不据此判断讨论热度。

## 1. 今日速览

OpenCode 发布 **v2.4.4**，允许插件通过 HTTP Hook 直接返回模型请求响应，增强自定义网关、模拟测试和请求拦截能力。社区反馈集中在 **V2 会话与权限生命周期、第三方模型兼容性、桌面端稳定性**；对应修复 PR 已陆续提出，但多数仍处于 OPEN 状态。Code Mode 同时出现精简工具目录、限制搜索返回体积的优化提案，重点是减少工具发现阶段的上下文开销。

## 2. 版本发布

### [v2.4.4](https://github.com/anomalyco/opencode/releases/tag/v2.4.4)

- **HTTP Hook 支持自定义模型响应**：使用 `session.http.request` 的插件现在可以设置 `event.response`，直接回答模型 HTTP 请求。
- **开发价值**：便于实现自定义模型网关、Mock 测试和请求拦截逻辑。
- **信息边界**：提供的 Release 内容被截断，以上仅覆盖可确认的亮点，不能视为完整更新清单。相关变更：[PR #67635](https://github.com/anomalyco/opencode/pull/67635)。

## 3. 社区热点 Issues

以下综合讨论量、影响范围和阻断程度选取，不仅按评论数排序。

| Issue | 核心问题与重要性 | 社区反应与进展 |
|---|---|---|
| [#68012：Ubuntu 26.04 启动崩溃](https://github.com/anomalyco/opencode/issues/68012) | 用户报告 v2.4.4 启动后台服务时遭遇 `SIGILL`，容器隔离与直接启动均失败，属于阻断使用的问题。 | **6 条评论，CLOSED**；摘要未提供关闭原因，不能确认修复方式。 |
| [#68057：DeepSeek 用量消耗异常](https://github.com/anomalyco/opencode/issues/68057) | 用户反馈月度额度与 5 小时限额的消耗表现发生变化，关系到订阅成本与额度可解释性。 | **5 条评论，OPEN / pending close**；尚不能据此认定为计费缺陷。 |
| [#68019：Go 订阅重复显示](https://github.com/anomalyco/opencode/issues/68019) | 添加工作区后，同一订阅出现工作区级与非工作区级两个条目，容易混淆订阅归属。 | **5 条评论，OPEN**，是当前讨论较多的 TUI 问题。 |
| [#68060：丢弃无签名 thinking 块](https://github.com/anomalyco/opencode/issues/68060) | 自定义 Anthropic 兼容端点返回空签名 reasoning 时，V2 后续请求不再回传，影响 GLM、DeepSeek 多轮推理连续性。 | **3 条评论，OPEN**，带 `status/repro-simulated`；已有修复提案，见下文 #68071。 |
| [#68056：权限弹窗被新请求替换](https://github.com/anomalyco/opencode/issues/68056) | 用户阅读命令期间，新权限请求会覆盖当前弹窗，而非 FIFO 排队，影响审批的可预期性与安全审阅。 | **3 条评论，OPEN / pending close**；不能将该标签视为已解决。 |
| [#68078：删除或移动会话后权限请求悬空](https://github.com/anomalyco/opencode/issues/68078) | 待处理表单与权限请求留在原 Location，无法回答，暴露会话生命周期清理问题。 | **2 条评论，OPEN，标记 reproduced**；出现两份关联修复 PR：#68080、#68092。 |
| [#68072：重复权限请求 ID 返回 500](https://github.com/anomalyco/opencode/issues/68072) | 调用方重复提交仍在等待的权限 ID 时，服务返回内部错误，而非语义明确的 `409 Conflict`。 | **2 条评论，OPEN，标记 reproduced**；已有 #68073、#68081 两份关联 PR。 |
| [#68076：并行工具拒绝后未停止同伴任务](https://github.com/anomalyco/opencode/issues/68076) | 一个工具被拒绝后，另一个运行中的工具仍继续执行；若命令不退出，会话可能一直等待。 | **1 条评论，OPEN**；虽讨论量低，但影响执行控制，已有 #68077 对应修复。 |
| [#68023：无关事件挤满 RPC 订阅队列](https://github.com/anomalyco/opencode/issues/68023) | 客户端先接收全部事件再过滤，慢消费者即使没有待处理匹配事件，也可能触及 4,096 条队列上限。 | **2 条评论，OPEN**，带 `status/repro-simulated`；值得 SDK 和事件集成开发者关注。 |
| [#68048：Windows 会话标签页持久化失效](https://github.com/anomalyco/opencode/issues/68048) | 启动后标签页列表不再持续保存，重启恢复旧快照，破坏工作区恢复体验。 | **2 条评论，OPEN**，带 `status/repro-simulated`；报告涉及桌面版 2.4.4。 |

## 4. 重要 PR 进展

**以下 10 项在提供的数据中均为 OPEN，尚不能视为已进入正式版本。**

| PR | 功能或修复内容 | 技术意义 |
|---|---|---|
| [#68092：清理被删除或移动会话的交互请求](https://github.com/anomalyco/opencode/pull/68092) | 处理仍驻留内存的表单和权限请求，对应 #68078。 | 避免会话消失后留下无法完成的交互；另有并行提案 #68080。 |
| [#68081：重复权限 ID 返回 409](https://github.com/anomalyco/opencode/pull/68081) | 将重复待处理请求 ID 的响应从内部错误改为冲突错误，对应 #68072。 | 改善 API 错误语义，便于调用方正确处理冲突；另有 #68073。 |
| [#68077：工具失败时停止并行同伴](https://github.com/anomalyco/opencode/pull/68077) | 修复拒绝一个工具后，步骤仍等待其他运行中工具的问题。 | 减少无限等待，使取消与失败行为更一致。 |
| [#68071：回传 GLM、DeepSeek 无签名 thinking](https://github.com/anomalyco/opencode/pull/68071) | 调整兼容性判断，避免将这些模型的空签名 thinking 从后续请求中丢弃。 | 恢复第三方 Anthropic 兼容网关下的推理上下文连续性。 |
| [#68085：运行结束时清除 Esc 中断预备状态](https://github.com/anomalyco/opencode/pull/68085) | 防止上一轮留下的五秒中断状态影响下一轮。 | 避免新任务第一次按 Esc 就被意外中断。 |
| [#68083：服务重启后结算 shell 命令状态](https://github.com/anomalyco/opencode/pull/68083) | 修复重启期间用户 shell 命令永久显示 `running` 的问题。 | 提升故障恢复后的状态准确性。 |
| [#68075：供应商流异常时结束步骤](https://github.com/anomalyco/opencode/pull/68075) | 处理供应商流违反内部约束的情况，例如重复工具调用 ID。 | 防止协议异常使步骤无法正常收尾。 |
| [#68086：精简 Code Mode 初始工具目录](https://github.com/anomalyco/opencode/pull/68086) | 仅列出命名空间与固定工具，未固定工具改由 `search` 发现。 | 减少预先注入的工具描述；实际收益仍需评估。 |
| [#68082：限制 Code Mode 搜索详情与分页体积](https://github.com/anomalyco/opencode/pull/68082) | 仅为前三个搜索结果返回完整详情，分页上限为 16 KiB。 | 控制工具搜索结果对上下文的占用。 |
| [#68067：MCP 断线时保留技能列表](https://github.com/anomalyco/opencode/pull/68067) | 启用实验性 MCP skills 时，服务器离线后继续使用保存的技能列表。 | 避免短暂断连导致技能从可发现目录中消失。 |

## 5. 功能需求趋势

- **权限管理从重复确认转向可控复用**  
  用户希望连续批准相同操作后，系统主动建议扩大权限规则；同时，权限排队与可读性仍是基础要求。方向是减少点击，但保留明确授权边界。  
  相关：[规则扩展建议 #68055](https://github.com/anomalyco/opencode/issues/68055)、[权限弹窗排队 #68056](https://github.com/anomalyco/opencode/issues/68056)。

- **多模态能力需要更清晰的提示与预算管理**  
  需求覆盖模型视觉能力标识、PDF 纳入媒体预算和会话内 MP3 播放，说明关注点已从“能否输入”延伸到“如何发现、限制和消费”。  
  相关：[视觉标识 #68087](https://github.com/anomalyco/opencode/issues/68087)、[PDF 预算 #68069](https://github.com/anomalyco/opencode/issues/68069)、[音频播放 #68066](https://github.com/anomalyco/opencode/issues/68066)。

- **长会话与长推理的可控展示**  
  用户希望限制 reasoning 展开高度，并自主设定上下文上限，核心诉求是避免推理内容挤占界面或失去成本控制。  
  相关：[推理有界展示 #68058](https://github.com/anomalyco/opencode/issues/68058)、[上下文上限 #68050](https://github.com/anomalyco/opencode/issues/68050)。

- **桌面端工作流组织与恢复**  
  固定会话排序、标签页持久化等诉求，反映用户对长期、多任务工作空间的依赖。  
  相关：[固定会话排序 #68065](https://github.com/anomalyco/opencode/issues/68065)、[标签页恢复 #68048](https://github.com/anomalyco/opencode/issues/68048)。

## 6. 开发者关注点

1. **取消、失败、删除和重启后的状态必须一致。** 今日多项修复围绕异步任务如何可靠结束，而非新增界面功能；集成测试应覆盖并行工具拒绝、会话迁移和服务重启。  
   参考：[并行工具阻塞 #68076](https://github.com/anomalyco/opencode/issues/68076)、[重启恢复 PR #68083](https://github.com/anomalyco/opencode/pull/68083)。

2. **兼容 API 不代表行为完全兼容。** thinking 签名、流式工具调用和模型模态差异都可能成为实际接入障碍，需要针对供应商建立回归样例。  
   参考：[thinking 丢失 #68060](https://github.com/anomalyco/opencode/issues/68060)、[流异常处理 PR #68075](https://github.com/anomalyco/opencode/pull/68075)。

3. **跨平台边界仍需重点验证。** Windows 非 ASCII 路径、WSL 截图路径和 Linux 终端环境继承均有反馈，文件与环境变量处理是值得优先覆盖的测试面。  
   参考：[Windows 路径 #68070](https://github.com/anomalyco/opencode/issues/68070)、[WSL 附件 #68001](https://github.com/anomalyco/opencode/issues/68001)、[终端环境继承 #68013](https://github.com/anomalyco/opencode/issues/68013)。

4. **订阅与额度展示需要可解释性。** 重复订阅、缺失用量表和额度消耗疑问共同影响用户判断成本；目前反馈不足以证明底层计费错误，应区分展示、统计与实际扣费。  
   参考：[重复订阅 #68019](https://github.com/anomalyco/opencode/issues/68019)、[用量表缺失 #68063](https://github.com/anomalyco/opencode/issues/68063)、[额度疑问 #68057](https://github.com/anomalyco/opencode/issues/68057)。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-04

## 1. 今日速览

Pi 发布 **v1.8.0**，新增对 **MCP 2026-07-28 无状态协议修订版**的支持，继续扩展 MCP 服务兼容性。社区反馈集中在长会话稳定性、模型目录准确性与扩展生命周期：提供的 17 条 Issue 中，16 条已关闭、1 条仍开放，但关闭状态不代表已修复。当前有 3 条开放 PR，主要涉及 MCP 会话配置保留和扩展 UI 首帧初始化。

> **数据口径：**本文依据所提供的过去 24 小时数据；记录时间均为 2026-12-03。链接采用数据中实际指向的 `earendil-works/pi` 仓库；未提供关闭原因、合并记录或完整发布说明，不推断修复结果。

## 2. 版本发布

### [v1.8.0：支持新版无状态 MCP](https://github.com/earendil-works/pi/releases/tag/v1.8.0)

- **新增 MCP 2026-07-28 支持：**可与拒绝 `initialize` 的服务器使用该无状态协议修订版通信，也可通过配置 `"protocol": "2026-07-28"` 显式启用。
- **开发者价值：**为接入不同初始化行为的 MCP 服务提供了更明确的兼容路径。
- **信息边界：**发布说明在 `mcp.json schema` 条目处截断，无法确认该项完整变更；相关 schema URL 返回 404 的反馈见下文 #12800。

## 3. 社区热点 Issues

以下按潜在影响与技术代表性筛选，而非单纯按互动量排序。整体讨论量较低，不宜把关闭数量视为修复率。

| Issue | 核心问题与关注价值 | 社区反应 / 状态 |
|---|---|---|
| [#12794：DeepSeek 思考循环](https://github.com/earendil-works/pi/issues/12794) | 用户报告从 1.4.0 升至 1.5.0 后，`deepseek-v4.1-flash` 在高思考强度、长代理会话中出现重复思考，单个思考块达到 211,420 字符。值得关注潜在回归及失控生成成本。 | **已关闭**；3 条评论，本批次讨论最多；0 👍。 |
| [#12803：压缩低估加密推理占用](https://github.com/earendil-works/pi/issues/12803) | 据报告，OpenAI Responses 在 `store: false` 时，思考正文可能为空，但后续请求仍携带 `thinkingSignature`；仅按正文估算 token，可能导致压缩后保留内容远超 `keepRecentTokens`。 | **已关闭**；2 条评论；0 👍。未提供修复说明。 |
| [#12804：Codex 上下文窗口元数据缺失](https://github.com/earendil-works/pi/issues/12804) | `openai-codex` 目录条目缺少 `contextWindow`，导致展示值回退至 schema 默认值。影响模型选择、上下文预算和压缩决策的可信度。 | **已关闭**；2 条评论；0 👍。 |
| [#12805：超大历史记录触发 Codex 传输崩溃](https://github.com/earendil-works/pi/issues/12805) | 约 600K-token 历史经 `modelRegistry.streamSimple` 传入时，客户端传输层在请求完成前失败。暴露出大上下文下的数据处理与错误边界问题。 | **已关闭**；1 条评论；0 👍。 |
| [#12806：Gemini Pro 价格目录异常](https://github.com/earendil-works/pi/issues/12806) | 用户报告 v1.8.0 的 `gemini-2.5-pro` 条目使用了 Flash 价格，且缺少长上下文价格档位。可能使本地成本估算偏低，不代表供应商实际账单改变。 | **已关闭**；1 条评论；0 👍。 |
| [#12800：MCP schema URL 返回 404](https://github.com/earendil-works/pi/issues/12800) | v1.8.0 文档引用的 `mcp.json` schema 无法访问，影响配置校验、编辑器补全与新用户接入体验。 | **已关闭**；2 条评论、2 👍，是本批次唯一获得点赞的 Issue。 |
| [#12797：SDK 缺失关闭事件](https://github.com/earendil-works/pi/issues/12797) | 直接使用 `AgentSession` 时，`bindExtensions()` 会触发启动事件，但 `dispose()` 不触发 `session_shutdown`。扩展清理逻辑可能无法执行，示例中的 MCP 服务可能持续运行。 | **已关闭**；2 条评论；0 👍。 |
| [#12807：Provider 注册反复触发全量刷新](https://github.com/earendil-works/pi/issues/12807) | 多种 Provider／虚拟模型注册与注销操作都会触发 model-runtime 刷新。批量注册场景可能产生重复工作，是扩展加载性能的重要观察点。 | **开放**；1 条评论；0 👍，为本批次唯一仍开放的 Issue。 |
| [#12802：Radius 组织 API Key 请求失败](https://github.com/earendil-works/pi/issues/12802) | 用户报告有效的永久、全权限组织密钥调用 `/v1/completions` 时返回组织配置查询错误。涉及组织级接入可用性，值得团队用户关注。 | **已关闭**；2 条评论；0 👍。 |
| [#12793：中止后排队消息滞留](https://github.com/earendil-works/pi/issues/12793) | 中止代理回合后，非 steering 排队消息未继续发送，影响交互连续性。报告给出的临时办法是取消消息后重新入队。 | **已关闭**；1 条评论；0 👍。 |

## 4. 重要 PR 进展

**本次数据仅提供 3 条 PR，以下全部列出，不补足不存在的 10 条。三者均为开放状态，尚不能视为已发布能力。**

### [#12798：保留 MCP 会话级配置](https://github.com/earendil-works/pi/pull/12798)
**作者：** robopipi[bot]｜**状态：** OPEN、inprogress

修复扩展重新注册同名 MCP 服务时，`/mcp` 设置的本会话禁用状态和工具暴露配置可能丢失的问题。核心价值是防止配置重建覆盖用户已经做出的会话级选择。

### [#12796：扩展编辑器与页脚在首帧前注册](https://github.com/earendil-works/pi/pull/12796)
**作者：** muyiyr｜**状态：** OPEN

新增 `registerEditor()` 和 `registerFooter()`，允许扩展在加载阶段声明组件工厂，并在 `ui.start()` 前安装组件，避免先显示默认组件、再替换为自定义组件的首帧问题。

### [#12795：Feat/orchestrator state](https://github.com/earendil-works/pi/pull/12795)
**作者：** zz-air｜**状态：** OPEN

标题指向 orchestrator 状态相关工作，但未提供摘要，无法确认具体接口、功能范围及兼容性影响，需等待说明或代码审阅。

## 5. 功能需求趋势

- **长会话可靠性与上下文预算。** 思考循环、加密推理 token 估算、超大历史传输失败，以及流中断后的已完成项保留，显示社区正在关注长时间代理任务的边界行为。  
  关联：[思考循环 #12794](https://github.com/earendil-works/pi/issues/12794) · [压缩估算 #12803](https://github.com/earendil-works/pi/issues/12803) · [流中断保留 #12799](https://github.com/earendil-works/pi/issues/12799)

- **模型元数据与运行时效率。** 需求不只是“支持更多模型”，还包括上下文窗口、价格档位的准确性，以及 Provider 批量注册时的刷新效率。  
  关联：[上下文目录 #12804](https://github.com/earendil-works/pi/issues/12804) · [价格目录 #12806](https://github.com/earendil-works/pi/issues/12806) · [运行时刷新 #12807](https://github.com/earendil-works/pi/issues/12807)

- **MCP 与工具发现的可预测性。** 除协议兼容外，用户也关注配置 schema 可用性、工具检索排序，以及 codemode 对不可调用工具的清晰解释。  
  关联：[schema #12800](https://github.com/earendil-works/pi/issues/12800) · [检索排序 #12801](https://github.com/earendil-works/pi/issues/12801) · [工具错误提示 #12790](https://github.com/earendil-works/pi/issues/12790)

- **桌面交互与部署可控性。** Windows 全屏黑屏、右键粘贴行为、认证命令按需执行和便携安装诉求，体现了对日常使用细节与受控部署环境的关注。  
  关联：[启动黑屏 #12792](https://github.com/earendil-works/pi/issues/12792) · [右键粘贴 #12791](https://github.com/earendil-works/pi/issues/12791) · [认证懒加载 #12789](https://github.com/earendil-works/pi/issues/12789) · [便携安装 #12788](https://github.com/earendil-works/pi/issues/12788)

## 6. 开发者关注点

1. **升级后验证模型行为与成本显示。** v1.8.0 使用者应重点核对所用模型的价格和上下文配置；DeepSeek 循环报告则指向更早的 1.5.0 升级路径，不宜混为本次发布新增问题。  
   参考：[价格异常 #12806](https://github.com/earendil-works/pi/issues/12806) · [思考循环 #12794](https://github.com/earendil-works/pi/issues/12794)

2. **扩展必须覆盖完整生命周期。** 启动、重注册、关闭和首帧渲染都出现相关反馈；SDK 集成方应验证资源释放和会话配置是否能保持一致。  
   参考：[关闭事件 #12797](https://github.com/earendil-works/pi/issues/12797) · [MCP 配置保留 PR #12798](https://github.com/earendil-works/pi/pull/12798) · [首帧注册 PR #12796](https://github.com/earendil-works/pi/pull/12796)

3. **把“中断恢复”纳入代理测试。** 除正常完成路径外，还应检查流取消后的结果保留，以及中止回合后的消息队列状态。  
   参考：[Responses 项保留 #12799](https://github.com/earendil-works/pi/issues/12799) · [排队消息滞留 #12793](https://github.com/earendil-works/pi/issues/12793)

**今日判断：**Pi 的演进重点正从协议与工具接入，延伸至长会话、扩展状态和运行时元数据的可靠性。短期值得优先跟踪仍开放的 [Provider 刷新问题 #12807](https://github.com/earendil-works/pi/issues/12807)，以及两项直接改善扩展体验的开放修复 PR。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-04｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 统计口径：基于所提供的过去 24 小时数据，明细时间主要为 12 月 3 日。共有 32 条 Issue、50 条 PR 更新，提供的明细分别为 30 条和 20 条。PR 评论数缺失，且 `CLOSED` 不等同于已合并；下文不据此推断合并或发布状态。

## 一、今日速览

Qwen Code 发布 **v0.29.3**，重点改善 Web Shell 流式状态与取消操作体验，TypeScript SDK **v0.1.44** 同步捆绑该 CLI 版本。与此同时，**主分支 CI 与发布可靠性成为突出问题**：E2E 测试环境、单测配置及 v0.29.4 发布流程均有失败报告。功能开发主要围绕 Managed Agent 并发与会话恢复、ACP 未回答问题保留，以及浏览器远程会话访问展开。

## 二、版本发布

| 版本 | 更新摘要 |
|---|---|
| [CLI v0.29.3](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.3) | Web Shell 流式状态栏增加估算提示、可点击停止按钮、更清晰的 Esc 取消提示，并在四种语言中本地化耗时显示。发布说明还提及中文本地化补全，但提供的文本不完整。 |
| [TypeScript SDK v0.1.44](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.44) | 捆绑 CLI **0.29.3**，基于 `v0.29.3` 源码标签构建，已发布至 npm。 |
| [v0.29.2-nightly.20261202.6a8017e8](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2-nightly.20261202.6a8017e8) | 可见说明包含 CI 验证流程取消处理改进：补充强制取消，并关闭遗留 receipt；其余内容被截断。 |

**发布提醒：**[v0.29.3 发布失败报告 #19013](https://github.com/QwenLM/qwen-code/issues/19013) 已关闭，且版本已出现在 Releases 中；[v0.29.4 发布失败报告 #19127](https://github.com/QwenLM/qwen-code/issues/19127) 仍开放，失败任务为 `integration_none` 和 `integration_docker`，不应将其视为已成功发布。

## 三、社区热点 Issues：10 项重点

### 1. P0：主分支 E2E 缺少 `requestAnimationFrame`
[#19118](https://github.com/QwenLM/qwen-code/issues/19118) · **开放｜3 条评论**

报告将 Linux E2E 失败定位到 JSDOM 未开启 `pretendToBeVisual`。这是影响主分支验证的测试环境问题，优先级为 P0。相关自动故障报告 [#19056](https://github.com/QwenLM/qwen-code/issues/19056) 有 **43 条评论**，是展示列表中讨论量最高的条目，但带有“可能已被后续运行覆盖”的临时性说明。

### 2. v0.29.4 发布被集成测试阻断
[#19127](https://github.com/QwenLM/qwen-code/issues/19127) · **开放｜0 条评论**

无沙箱和 Docker 集成任务失败，直接影响下一版本交付。虽然暂无评论，但已标记 `ready-for-agent`、`autofix/approved`，具备进入自动修复流程的条件。

### 3. Managed Agent 锁使用审计
[#19075](https://github.com/QwenLM/qwen-code/issues/19075) · **开放｜4 条评论｜P2**

审计发现超过 **220 处 SQL 锁使用点**及约 **35 个使用 Java 内存锁的类**。这是今日最明确的性能治理议题之一，已有三批相关优化 PR，说明讨论已推进到实现阶段；尚无基准数据证明收益幅度。

### 4. 关闭一个 Session 可能阻塞同 Workspace 的另一 Session
[#19113](https://github.com/QwenLM/qwen-code/issues/19113) · **开放｜3 条评论｜P2**

旧运行时绑定处于正常 `DRAINING` 状态时，新会话可能遭遇 `runtime_placement_recovery_required`。问题影响多会话共存与首轮请求可用性，已有对应开放修复 PR。

### 5. Hosted Harness 停滞后仍续租，阻碍会话接管
[#19114](https://github.com/QwenLM/qwen-code/issues/19114) · **开放｜2 条评论｜P2**

工作轮询看门狗报告停止续租后，writer lease 仍被延长，导致另一 Harness 无法接管。该问题关系到故障恢复与高可用，不只是单次请求失败。

### 6. 扩展上传超限被误报为运行时认证失败
[#19108](https://github.com/QwenLM/qwen-code/issues/19108) · **开放｜3 条评论｜P2**

上游 HTTP 413 被转换为运行时 attestation 错误，掩盖了真正的包体积限制。准确保留错误类型，有助于避免错误排障与无效重试；已有两个相关修复 PR，一个关闭、一个仍开放。

### 7. `generated_ui_show` 缺少循环保护
[#19034](https://github.com/QwenLM/qwen-code/issues/19034) · **开放｜3 条评论｜P2**

用户报告在 Windows ACP 场景中，模型单轮重复调用占位工具 **50 多次**。问题暴露出工具失败后的重试预算、循环检测和退出机制不足，可能放大延迟及调用成本。

### 8. ACP 生命周期中断导致未回答问题丢失
[#19105](https://github.com/QwenLM/qwen-code/issues/19105) · **处理中｜2 条评论**

即使开启 `restoreAskUserQuestion`，正常关闭仍可能将未回答问题持久化为取消结果，重启后无法恢复。对 IDE/宿主重启后的交互连续性影响明显，已有开放修复 PR。

### 9. 为提示缓存命中下降提供原因诊断
[#19129](https://github.com/QwenLM/qwen-code/issues/19129) · **开放｜2 条评论**

提议记录缓存前缀各组成部分的指纹，在 cached input tokens 下降时输出可能原因。需求重点是让缓存失效“可解释”，便于开发者定位成本和延迟波动。

### 10. Plan 模式应尊重此前选择的工具审批策略
[#19035](https://github.com/QwenLM/qwen-code/issues/19035) · **开放｜2 条评论｜待讨论**

用户反馈进入 Plan 模式后，即使此前选择 YOLO 或 Auto，某些 Shell 命令仍反复要求一次性授权。该议题需要明确规划模式安全边界与用户审批偏好之间的关系，不能简单视为减少弹窗。

## 四、重要 PR 进展：10 项重点

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#19128：修复主分支单测阻塞](https://github.com/QwenLM/qwen-code/pull/19128) | **开放** | 修正 Hosted 分片清单重复条目，以及过时的 Code Mode 工具暴露测试，目标是解除影响各 PR 单测通道的失败。 |
| [#19124：允许等待正在排空的运行时绑定](https://github.com/QwenLM/qwen-code/pull/19124) | **开放** | 将 `DRAINING` 绑定导致的硬性拒绝改为可重试拒绝，使同 Workspace 中的新会话有机会等待恢复，对应 #19113。 |
| [#19112：保留扩展上传的 413/5xx 状态](https://github.com/QwenLM/qwen-code/pull/19112) | **开放** | 将包体过大明确报告为 `managed_extension_upload_too_large`、HTTP 413，而非运行时认证错误，并保留上游状态语义。 |
| [#19107：ACP 保留未回答问题](https://github.com/QwenLM/qwen-code/pull/19107) | **开放** | 在启用恢复功能时，保留生命周期中断或 Session disposal 时符合条件的问题；显式 Stop 和用户拒绝仍为终态。 |
| [#19119：远程会话直连与只读 Host 视图](https://github.com/QwenLM/qwen-code/pull/19119) | **开放** | 实现远程会话访问第一阶段：浏览器直接访问普通远程子会话，并在隔离侧栏只读查看隐藏的 Agent Host 会话。 |
| [#19101：引入 TypeScript 7.0.2 原生编译器](https://github.com/QwenLM/qwen-code/pull/19101) | **开放** | 通过双轨依赖别名引入 Go 实现的原生编译器，同时保留 TypeScript 5.8.3 供现有工具使用。尚无提供的性能测试结果。 |
| [#19102：锁优化第一批](https://github.com/QwenLM/qwen-code/pull/19102) | **已关闭** | 调整子 Workspace 生命周期锁顺序，减少只读路径的排他行锁与 Java 锁占用，并补充双语设计文档。 |
| [#19103：锁优化第二批](https://github.com/QwenLM/qwen-code/pull/19103) | **已关闭** | 将对象存储上传、读取和整流 SHA-256 校验移出数据库事务与行锁持有区间，降低发布及 GC 争用。 |
| [#19104：锁优化第三批](https://github.com/QwenLM/qwen-code/pull/19104) | **已关闭** | 在 MySQL 上对适用读取路径采用 `FOR SHARE`，在 H2 上安全回退，同时延后流锁并改造部分 CAS 路径。 |
| [#19130：避免导入文件正文进入共享提示历史](https://github.com/QwenLM/qwen-code/pull/19130) | **开放** | ACP-HTTP 缺少 `_meta.submittedPrompt` 时，仅用首个文本块记录历史，避免将后续导入文件正文拼入共享 Workspace 输入历史。 |

## 五、功能需求趋势

1. **Managed Agent 从功能建设转向并发与恢复治理**  
   SQL/Java 锁削减、会话排空等待、writer lease 接管成为集中议题，表明多会话和混合部署下的正确性与性能正在受到重点审视。  
   参考：[#19075](https://github.com/QwenLM/qwen-code/issues/19075)、[#19113](https://github.com/QwenLM/qwen-code/issues/19113)、[#19114](https://github.com/QwenLM/qwen-code/issues/19114)。

2. **Code Mode 需要更可靠、可组合的工具结果契约**  
   社区反馈涵盖类型化返回值、工具发现、文本与图片截断标识、空文件元数据。共同诉求是让模型能够判断结果是否完整，而不只是“拿到一段输出”。  
   参考：[#19018](https://github.com/QwenLM/qwen-code/issues/19018)、[#19038](https://github.com/QwenLM/qwen-code/issues/19038)、[#19039](https://github.com/QwenLM/qwen-code/issues/19039)、[#19036](https://github.com/QwenLM/qwen-code/issues/19036)。

3. **IDE/ACP 集成更重视交互连续性与可控性**  
   未回答问题恢复、重复工具调用保护、Plan 模式审批策略，均指向跨中断保持状态和明确控制边界。  
   参考：[#19105](https://github.com/QwenLM/qwen-code/issues/19105)、[#19034](https://github.com/QwenLM/qwen-code/issues/19034)、[#19035](https://github.com/QwenLM/qwen-code/issues/19035)。

4. **Web Shell 向运维入口与跨平台协作扩展**  
   PR 注意力信号已有 GitLab/Aone 扩展诉求，同时仍需解决扩展更新后断连、过载诊断与多语言显示细节。  
   参考：[#19065](https://github.com/QwenLM/qwen-code/issues/19065)、[#19010](https://github.com/QwenLM/qwen-code/issues/19010)、[#19110](https://github.com/QwenLM/qwen-code/issues/19110)。

5. **可观测性从“报告失败”转向“解释原因”**  
   缓存失效原因、上传 HTTP 状态保真、工具结果截断标识，体现了开发者对可操作诊断信息的需求。  
   参考：[#19129](https://github.com/QwenLM/qwen-code/issues/19129)、[#19108](https://github.com/QwenLM/qwen-code/issues/19108)、[#19037](https://github.com/QwenLM/qwen-code/issues/19037)。

## 六、开发者关注点

- **先恢复可信的 CI 与发布链路。** 当前自动报告评论量较高，但部分报告可能已被后续运行覆盖；应结合最新运行定位，避免将临时失败全部视为独立回归。参考：[#19056](https://github.com/QwenLM/qwen-code/issues/19056)、[#19118](https://github.com/QwenLM/qwen-code/issues/19118)。
- **避免生命周期操作破坏进行中的工作。** 关闭会话、重启宿主、更新扩展，都不应轻易造成其他会话阻塞、问题丢失或界面不可用。参考：[#19113](https://github.com/QwenLM/qwen-code/issues/19113)、[#19105](https://github.com/QwenLM/qwen-code/issues/19105)、[#19010](https://github.com/QwenLM/qwen-code/issues/19010)。
- **工具边界必须准确且可预测。** 文件搜索范围描述应与实现一致，配置助手应尊重 `QWEN_HOME`，截断结果应有显式标识。参考：[#19042](https://github.com/QwenLM/qwen-code/issues/19042)、[#19024](https://github.com/QwenLM/qwen-code/issues/19024)、[#19038](https://github.com/QwenLM/qwen-code/issues/19038)。
- **降低无效交互与不可解释成本。** 重复调用、重复审批和缓存命中下降都在消耗开发者时间；社区需要明确的重试上限、审批规则和诊断信息。参考：[#19034](https://github.com/QwenLM/qwen-code/issues/19034)、[#19035](https://github.com/QwenLM/qwen-code/issues/19035)、[#19129](https://github.com/QwenLM/qwen-code/issues/19129)。

**分析结论：**今日主线是“稳定性与可解释性”，而非单纯扩充功能。短期最值得跟踪的是主分支 CI 恢复、v0.29.4 发布阻塞解除，以及 Managed Agent 会话恢复和锁优化的实际验证结果。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**2026-12-04｜基于所提供的 GitHub 数据**

> 数据说明：来源标注为 `Hmbown/DeepSeek-TUI`，但条目指向 `codewhale-hq/Codewhale`，下文按条目提供的仓库生成链接。数据集包含 18 个 Issue、2 个 PR，均为 OPEN；未提供合并或验证完成的记录。

## 一、今日速览

今日重点是 **v0.10.5 的多智能体协作与技能系统规划**：Fleet 任务、保存的智能体配置、运行中的子智能体拟进一步分层，配套补齐任务成员与通信可见性。稳定性反馈集中在状态持久化、平台兼容和工具调用链路；过去 24 小时无新版本发布，现有贡献仍需关注后续评审与落地。

## 二、社区热点 Issues

以下按技术影响与使用风险筛选，并非按互动量排名。**所有 Issue 均为 0 👍**；其中 #7666 有 2 条评论、#7668 有 1 条，其余均暂无评论，尚不足以判断广泛社区共识。

| Issue | 核心动态与重要性 | 社区反应 |
|---|---|---|
| [#7668：重整 Fleet 与智能体入口](https://github.com/codewhale-hq/Codewhale/issues/7668) | v0.10.5 提议用 `/fleet` 查看协同任务，`/agents` 或 `/whales` 管理保存的配置，`/subagents` 查看运行中的子智能体。意在降低“配置、任务、执行实例”混用带来的理解成本，并复用同一智能体配置。 | Hmbown 发起，1 条评论。 |
| [#7669：公开 Fleet 成员关系与 Agent Mail](https://github.com/codewhale-hq/Codewhale/issues/7669) | 为 Runtime API 增加任务成员信息与单次运行范围内的消息板，让用户查看协调者和工作智能体之间的消息，并打开工作智能体对应的会话线程。这是 #7668 的 API 依赖。 | Hmbown 发起，暂无评论。 |
| [#7670：精简默认技能，支持动态加载](https://github.com/codewhale-hq/Codewhale/issues/7670) | 提议将内置技能缩减为精简的 `.system` 集合，并引入对标 Codex 的动态技能加载，同时保留技能发现与 `always_load` 保证。关键在于平衡默认轻量化和运行时可用性。 | Hmbown 发起，暂无评论。 |
| [#7666：技能排除策略显示不一致](https://github.com/codewhale-hq/Codewhale/issues/7666) | `render_always_loaded_skills` 只处理 `disabled`，忽略 `selected`，导致同样被排除的技能在不同策略下显示不一致。影响用户对实际加载状态的判断，也是技能系统调整需要覆盖的边界。 | SparkofSpike 提交，2 条评论，为本批讨论最多的 Issue。 |
| [#7671：修正 OpenCode Go 模型原生分发](https://github.com/codewhale-hq/Codewhale/issues/7671) | 已认证目录明确提供聊天端点及工具能力，但原生分发仍可能丢弃该模型；摘要称维护者已验证所公布的 Step 5 路由返回 HTTP 200 工具响应。问题指向目录元数据与实际调度之间的不一致。 | Hmbown 发起，暂无评论。 |
| [#7673：HarmonyOS 子智能体状态仍被拒绝持久化](https://github.com/codewhale-hq/Codewhale/issues/7673) | HarmonyOS PC 的 hmdfs 环境仍出现 delegated durable store 准入失败，尽管此前已有 #7168 相关工作。涉及子智能体会话关闭与状态保存，提示平台存储兼容问题尚未完全解决。 | StarMu007 报告，暂无评论。 |
| [#7672：Windows 出现 Fleet 丢失或不可读错误](https://github.com/codewhale-hq/Codewhale/issues/7672) | 用户持续遇到 “Selected Fleet is missing or unreadable”。已保存选择与实际可读取配置之间的失配会影响启动体验，恢复指引和状态校验值得优先排查。 | paskalissunu 报告，暂无评论。 |
| [#7656：避免工作智能体完成回执因体积超限丢失](https://github.com/codewhale-hq/Codewhale/issues/7656) | 贡献方案针对有效回执因 JSON 缩进超过 16 MiB 存储限制的问题，提出重试紧凑 JSON。直接关系到任务完成结果能否可靠落盘；当前是贡献型 Issue，不能视为已合入修复。 | laozidabo 提交，暂无评论。 |
| [#7657：等待用户回答时不应触发工具超时](https://github.com/codewhale-hq/Codewhale/issues/7657) | 贡献方案拟在用户输入问题已获得事件容量后暂停工具阶段 watchdog，避免用户仍在回答时整轮执行被取消。重要性在于区分“工具卡死”和“合理等待人工输入”。 | laozidabo 提交，暂无评论。 |
| [#7660：Schema 规范化应保留合法参数名](https://github.com/codewhale-hq/Codewhale/issues/7660) | 工具参数可以合法命名为 `properties`、`oneOf` 或 `dependentSchemas`；若误将参数名称映射当作 Schema 处理，可能移除参数。该贡献针对工具调用兼容性与参数完整性。 | laozidabo 提交，暂无评论。 |

## 三、重要 PR 进展

**本批数据仅有 2 个 PR，因此全部列出，不补足至 10 个。**两者均为 OPEN、0 👍；评论数未提供，不能按 0 条解读。

### 1. [#7674：纠正快捷键配置文档](https://github.com/codewhale-hq/Codewhale/pull/7674)
- **作者**：kevinWangSheng
- **内容**：修订英文及简体中文 `KEYBINDINGS.md`，移除关于尚待接入的 `TuiPrefs` 加载器、未来独立 `tui.toml` 覆盖机制的过时描述。
- **实际行为**：当前运行时会将旧版 `~/.codewhale/tui.toml` 合并到 `settings.toml`。
- **价值**：减少用户按过时文档配置快捷键、定位错误配置入口的问题。

### 2. [#7655：补充 Rapid-MLX 本地模型接入说明](https://github.com/codewhale-hq/Codewhale/pull/7655)
- **作者**：raullenchai
- **内容**：在中英文 Providers 文档中加入 Rapid-MLX（Apple Silicon）小节，介绍通过 OpenAI 兼容接口连接本地 MLX 推理服务。
- **价值**：扩展 Apple Silicon 用户的本地模型接入指引；这是文档补充，不代表新增原生推理后端。
- **时间提示**：该 PR 虽列入本次数据集，但标注更新时间为 **12 月 2 日**，与“过去 24 小时”口径不一致，应作为补充进展阅读。

## 四、功能需求趋势

### 1. 多智能体协作从“可执行”走向“可观察、可管理”
Fleet 入口、成员关系、消息板和工作线程查看形成连续需求。重点不仅是启动更多智能体，还包括解释它们属于哪个任务、如何协作、结果保存在哪里。  
关联：[ #7668](https://github.com/codewhale-hq/Codewhale/issues/7668) · [#7669](https://github.com/codewhale-hq/Codewhale/issues/7669) · [#7656](https://github.com/codewhale-hq/Codewhale/issues/7656)

### 2. 技能加载追求轻量化，但必须保持策略一致
精简默认技能、动态加载与 `always_load` 状态准确性同时出现，说明加载优化不能牺牲可发现性和可解释性。  
关联：[#7670](https://github.com/codewhale-hq/Codewhale/issues/7670) · [#7666](https://github.com/codewhale-hq/Codewhale/issues/7666)

### 3. 状态恢复与用户控制权是主要可靠性方向
除存储兼容问题外，贡献还覆盖飞书重启后恢复已保存轮次及待发送回复，以及取消编辑后避免被暂缓的后续输入自动派发。共同目标是防止重启、失败和取消操作改变用户原意。  
关联：[#7663](https://github.com/codewhale-hq/Codewhale/issues/7663) · [#7664](https://github.com/codewhale-hq/Codewhale/issues/7664)

### 4. 模型接入关注端到端能力，而非仅能列出模型
OpenCode Go 的端点解析、工具能力分发，以及工具 Schema 保真，表明兼容性需要覆盖“发现—路由—参数处理—调用”整条链路。  
关联：[#7671](https://github.com/codewhale-hq/Codewhale/issues/7671) · [#7660](https://github.com/codewhale-hq/Codewhale/issues/7660)

### 5. 发布链路与安全检查强调可信失败
目录发现失败应中止刷新；发布验证应检查暂存目录及校验签名，避免部分上传绕过检查。安全扫描还明确报告：由于无法读取告警列表，**未关闭告警数量未知，而非零**。  
关联：[#7659](https://github.com/codewhale-hq/Codewhale/issues/7659) · [#7658](https://github.com/codewhale-hq/Codewhale/issues/7658) · [#7667](https://github.com/codewhale-hq/Codewhale/issues/7667)

## 五、开发者关注点

- **失败后需要明确的恢复路径**：超长会话被拒绝时，应给出可执行的完整历史导出命令，而不只是告知限制。见 [#7665](https://github.com/codewhale-hq/Codewhale/issues/7665)。
- **诊断必须区分“没有配置”和“配置无法使用”**：Claude 导入报告需区分缺失来源、空 JSON、无效 JSON及超大文件，避免误导排查。见 [#7662](https://github.com/codewhale-hq/Codewhale/issues/7662)。
- **统计查询应先限定范围，再计算开销**：delegated receipts 的指标读取不应在时间过滤前，就将整个文件计入累计检查预算。见 [#7661](https://github.com/codewhale-hq/Codewhale/issues/7661)。
- **评估质量不能只看 Issue 数量**：本批 18 个 Issue 中，laozidabo 提交了 10 个贡献型条目，体现集中补齐边界行为的投入，但这些仍是开放 Issue，不能当作 10 项已交付修复。代表条目见 [#7656](https://github.com/codewhale-hq/Codewhale/issues/7656)、[#7658](https://github.com/codewhale-hq/Codewhale/issues/7658)。

**分析判断：**当前值得重点跟踪的是 v0.10.5 的 Fleet／技能系统设计能否与状态可靠性改进同步落地。短期内，优先观察相关贡献是否进入 PR、完成验证并合并，而非仅依据议题数量判断版本成熟度。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*