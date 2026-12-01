# AI CLI 工具社区动态日报 2026-12-01

> 生成时间: 2026-12-01 12:08 UTC | 覆盖工具: 9 个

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
**日期：2026-12-01｜观察窗口：过去 24 小时**

> **统计口径：**仅依据所提供的社区摘要；Issue、PR 数为窗口内提供的更新记录数，不等同于当日新增量。PR 关闭不代表已合并，Issue 关闭不代表已修复；单日数据也不能用于判断长期活跃度或产品质量。

## 1. 生态全景

当前 AI CLI 工具的竞争正从“能否生成和执行代码”，延伸至**跨端工作流、会话连续性、执行可靠性与扩展能力**。本期可归属记录合计 **36 条 Issue、16 条 PR**，未见新 Release，主要活动集中在 Claude Code、Codex、OpenCode 和 Qwen Code。反馈侧，状态不同步、执行失败难以诊断和历史上下文恢复，是多个工具共同暴露的痛点；开发侧，Provider 接入、本地模型发现、多渠道自动化与沙箱执行仍在扩展。整体上，用户开始更关注代理工作流是否可预测、可恢复、可控，而不只是模型本身的能力。

## 2. 各工具活跃度对比

| 工具 | Issues 数 | PR 数 | Release 情况 | 今日主要方向 |
|---|---:|---:|---|---|
| **Claude Code** | 16 | 0 | 无新发布 | GitHub 集成、桌面/IDE 体验、插件可观测性 |
| **OpenAI Codex** | 11 | 1 | 无新发布 | Windows 兼容、沙箱、跨端会话、Computer Use |
| **Gemini CLI** | 0 | 0 | 未见新发布记录 | 提供摘要显示无活动 |
| **GitHub Copilot CLI** | 0 | 0 | 未见新发布记录 | 提供摘要显示无活动 |
| **Kimi Code CLI** | 0 | 0 | 未见新发布记录 | 提供摘要显示无活动 |
| **OpenCode** | 7 | 6 | 无新发布 | Provider 兼容、V2 会话、Rust TUI |
| **Pi** | 1 | 1 | 无新发布 | 依赖安全、本地 llama.cpp 模型发现 |
| **Qwen Code** | 1 | 8 | 无新发布 | Shell 性能、Web Shell、服务运行时与自动化 |
| **DeepSeek TUI** | 0 | 0* | 无新发布 | 无可确认的本仓库进展 |
| **合计** | **36** | **16*** | **未见新 Release** | — |

\* DeepSeek TUI 摘要另附 1 条指向 `codewhale-hq/Codewhale` 的 PR，归属未核实，不计入合计。Pi 的 2 条记录指向 `earendil-works/pi`，与标题标注仓库不同，此处按所提供条目暂计，仍需核实映射。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **会话连续性与状态一致性** | Claude Code、Codex、OpenCode、Qwen Code | 分别涉及浏览器上下文转移、队列/远程任务列表不同步、旧会话导入与模型选择状态、历史加载失败后的保留与重试。核心是让用户能够可靠地中断、恢复和接续工作。 |
| **运行状态可观测性** | Claude Code、Codex、Qwen Code | Claude 希望开放请求元数据和重试进度；Codex 暴露静默点击失败、重连和沙箱诊断问题；Qwen 改进失败日志与恢复入口。用户需要明确区分“执行中、等待中、重试中、已失败”。 |
| **安全边界与执行效率** | Claude Code、Codex、Qwen Code | 覆盖预先授权、SIT/UAT 风险判断、沙箱兼容、大命令权限评估和 bwrap 验证后端。问题并非简单要求放宽限制，而是让限制匹配任务与环境。 |
| **模型与 Provider 接入** | OpenCode、Pi | OpenCode 推进 GitLab Provider 升级和 `aisdk:` 文档；Pi 提议统一发现未加载的 llama.cpp 模型。二者分别降低远程 Provider 与本地模型的使用摩擦。 |
| **跨界面与跨端体验** | Claude Code、Codex、OpenCode、Qwen Code | 涉及 JetBrains 入口、移动端远程会话、Rust TUI 布局、Web Shell 历史与建议按钮。CLI 生态的实际产品边界已不局限于终端。 |

需要区分：上述信号同时包含**用户需求、缺陷报告和未合并 PR**，不能全部视为已交付能力。

## 4. 差异化定位分析

以下定位是根据本期动态推导的侧重，**不等同于对产品全部能力的评价**。

| 工具 | 功能侧重与技术路线信号 | 更相关的用户场景 |
|---|---|---|
| **Claude Code** | 重点在 GitHub、桌面端、IDE 与 hooks/插件接口之间的协同；扩展开发者要求更正式的状态 API。 | 使用集成式工作流的开发者，以及构建插件、状态面板和组织权限流程的团队。 |
| **Codex** | 问题集中于跨操作系统执行、沙箱、Remote 和 Computer Use，体现出代理执行环境的复杂性。 | Windows/WSL 用户、跨端工作者，以及依赖浏览器或 GUI 自动化的开发者。 |
| **OpenCode** | Provider 适配、自定义 AI SDK 接入、V2 会话与 Rust TUI 并行推进；兼容性已深入到消息角色和模式切换语义。 | 需要多 Provider 配置、自定义接入与终端交互的用户。 |
| **Qwen Code** | 本期开发面覆盖 `serve`/ACP、Web Shell、Runtime Broker、定时任务投递和验证沙箱。 | 将编码代理嵌入服务、持续自动化或多渠道工作流的团队。 |
| **Pi** | 小样本聚焦本地 llama.cpp 模型发现、按需加载与依赖治理。 | 使用本地模型、希望减少模型切换配置的开发者；尚不足以概括其整体定位。 |
| **Gemini CLI / Copilot CLI / Kimi Code CLI** | 本期无活动数据。 | 无法据此判断目标用户或技术路线变化。 |
| **DeepSeek TUI** | 唯一 PR 归属存在疑点。 | 暂无足够依据进行定位判断。 |

## 5. 社区热度与成熟度

### 反馈量：Claude Code 与 Codex 最突出

- Claude Code 有 **16 条 Issue**，是本期反馈量最高的工具，但没有 PR 更新。
- Codex 有 **11 条 Issue、1 条 PR**；其中 **6/11 条 Issue 带 Windows 标签**，值得相关团队重点验证，但不能据此认定为同一故障。
- Issue 多代表反馈入口活跃或问题集中，**不直接意味着用户更多、质量更差或成熟度更低**。

### 开发活动：Qwen Code 与 OpenCode 更密集

- Qwen Code 有 **8 条 PR，均开放中**，覆盖交互、服务可靠性与自动化扩展，是本期 PR 数最多的工具。
- OpenCode 有 **6 条 PR、7 条 Issue**，涉及 Provider、会话迁移和 Rust TUI，体现多个方向并行迭代。
- 这些记录表明开发活动密集，但缺少合并、测试和发布证据，尚不能据此判断交付速度。

### 讨论深度：整体仍偏低

Claude Code 仅 2 条 Issue 各有 1 条评论；Codex 单条讨论较少；OpenCode 的 7 条 Issue 均只有 1 条评论。提供的反馈普遍为 **0 个 👍**，因此更适合称为“值得跟踪的技术信号”，而非社区共识。

**成熟度判断：**本期已经出现迁移兼容、恢复机制、权限语义、日志准确性等产品工程议题，说明评价重点正深入实际使用环节；但单日数据缺少修复周期、回归率和发布质量指标，**不足以给出可靠的成熟度排名**。

## 6. 值得关注的趋势信号

### ① 会话状态管理正在成为核心基础设施

Codex 的队列与列表不同步、OpenCode 的迁移遗漏、Qwen 的历史恢复，以及 Claude 的跨会话上下文需求，都表明代理工作流已不再是一次性的问答。

**参考价值：**选型应测试停止、恢复、升级、跨端接续和历史加载失败，而不只比较一次任务的完成率。

### ② 可观测性正在成为扩展生态的关键接口

Claude 对重试状态和请求元数据的需求最明确；其他工具也暴露了动作无反馈、重连不透明、日志误导等问题。

**参考价值：**集成平台应优先评估结构化事件、错误分类、用量信息和恢复入口，避免依赖 UI 文本或日志猜测代理状态。

### ③ 安全机制的性能与兼容性需要单独验收

Qwen 的大型 heredoc 权限解析报告、Codex 的沙箱兼容问题和低风险测试环境反馈，分别涉及性能、系统能力和模型判断，不能用同一种“放宽权限”方案处理。

**参考价值：**建立包含大命令、浏览器自动化、受限环境变量及授权测试场景的验证集，同时检查隔离边界。

### ④ 多模型接入的难点从“可调用”转向“语义正确”

OpenCode 的 Plan→Build 系统消息降级报告说明，接口调用成功不代表代理行为正确；Pi 的 PR 则进一步区分了“模型可见”与“模型已加载”。

**参考价值：**多模型平台除验证连接外，还应测试角色语义、模式切换、配置持久性及首次加载行为。

### ⑤ 供应链与数据归属会影响技术判断

Pi 的依赖安全报告缺少关闭结论，Pi 与 DeepSeek TUI 又存在仓库映射差异，说明“关闭状态”和“活动数量”本身都可能被误读。

**参考价值：**安全与选型报告应追踪公告影响范围、关闭原因、合并记录和实际发布版本，不能把关闭 Issue 或跨仓库 PR 当作修复证明。

---

**决策建议：**本期更有价值的比较维度不是“谁新增功能最多”，而是**谁能在你的实际环境中可靠执行、准确展示状态，并在失败后恢复工作**。Windows/GUI 自动化团队应重点复测 Codex 的相关路径；多 Provider 用户应关注 OpenCode 的语义兼容；服务化与自动化团队可跟进 Qwen 的开放 PR；Claude 扩展开发者则应持续关注正式状态 API 的进展。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-01｜基于所提供的 PR 与 Issue 样本**

> **数据口径说明：**所有展示 PR 的评论数均为 `undefined`、👍均为 0，因此无法验证“按评论数排序”的热门程度。下列排行是结合 **Issue 讨论、相关问题集中度及 PR 更新情况**整理的观察优先级，不是严格热度榜。展示的 20 个 PR 均为 **OPEN**，没有已合并或 Draft 的明确信息。

## 1. 热门 Skills 排行

| 观察优先级 | Skill / 代表 PR | 功能与社区关注焦点 | 当前状态 |
|---|---|---|---|
| **1** | **skill-creator**：[PR #1298](https://github.com/anthropics/skills/pull/1298)、[PR #1681](https://github.com/anthropics/skills/pull/1681)、[PR #1997](https://github.com/anthropics/skills/pull/1997) | Skills 创建、打包、触发评估与描述优化。**讨论证据最集中**：触发率为零、并行评估串扰、Windows 兼容及 YAML 解析错误，都会影响评估结果可信度。相关 Issue #556 有 13 条评论，#1352 有 6 条。 | 均 **OPEN**；#1681 最近更新于 11-19 |
| **2** | **docx**：[PR #1792](https://github.com/anthropics/skills/pull/1792)、[PR #1734](https://github.com/anthropics/skills/pull/1734) | Word 文档处理与校验，包括接受修订、孤立批注检测。焦点是**不能“报告成功但产物错误”**：超时、残留修订及 XML 合法性影响文档交付可靠性。 | 均 **OPEN**；#1792 更新于 11-01 |
| **3** | **webapp-testing**：[PR #1980](https://github.com/anthropics/skills/pull/1980)、[PR #1976](https://github.com/anthropics/skills/pull/1976) | Web 应用测试辅助。改进重点是移除 `shell=True` 带来的命令注入风险，以及正确识别 `textarea`、`select` 元素。属于**测试基础设施安全与准确性加固**，未提供对应评论热度。 | 均 **OPEN**；#1980 更新于 11-01 |
| **4** | **mcp-builder**：[PR #1742](https://github.com/anthropics/skills/pull/1742) | MCP 服务开发与连接工具支持。修复 MCP 2.x 客户端导入改名及自定义 HTTP headers 配置方式，体现**上游依赖升级后的兼容性需求**。 | **OPEN**；更新于 10-08 |
| **5** | **xlsx**：[PR #2019](https://github.com/anthropics/skills/pull/2019) | Excel 重算流程中的外部链接风险检测。补齐工作表级命名和别名间接引用的识别，减少漏报。关注点是**复杂表格处理中的隐蔽正确性问题**。 | **OPEN**；更新于 11-03 |
| **6** | **notion-spec-to-implementation**：[PR #1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 产品或技术规格转成实施计划、任务、验收标准与进度跟踪，连接“需求文档→编码执行”。同一 PR 还提交了简历审计 Skill；暂无可验证的讨论热度。 | **OPEN**；更新于 10-15 |
| **7** | **md2video-audio**：[PR #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经幻灯片流程转为带配音的 MP4，代表**文档向多媒体内容生产延伸**。摘要中的“零成本”“专业级”等属于作者描述，不能据此视为已验证效果。 | **OPEN**；更新于 09-15 |
| **8** | **Pyxel**：[PR #525](https://github.com/anthropics/skills/pull/525) | 面向 Python 复古游戏开发，涵盖实现、无头输入驱动运行、画面检查和状态验证。特色是把**开发与可验证测试闭环**结合起来。 | **OPEN**；3 月提交，11-01 仍有更新 |

## 2. 社区需求趋势

### ① 安全可信分发：讨论最强烈的生态诉求
[Issue #492](https://github.com/anthropics/skills/issues/492) 有 **46 条评论、3 个赞**，在展示样本中评论数最高。用户担忧社区 Skill 使用 `anthropic/` 命名空间造成官方身份混淆与权限误授。  
**方向：**来源验证、命名空间隔离、权限边界与审计能力；这首先是生态治理需求，不只是新增一个安全 Skill。

### ② 组织级工作流复用：从个人上传转向团队共享
[Issue #228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个赞**，要求组织内共享 Skill 库或直接分享链接，替代下载文件、聊天工具传递、逐人上传。  
**方向：**企业级 Skills 分发、共享和统一管理。该需求明确指向 Claude.ai，反映跨产品生态需求，不宜直接视为 Claude Code 已承诺的功能。

### ③ Skill 评估与触发优化：先让“测得准”，再优化“触发率”
[Issue #556](https://github.com/anthropics/skills/issues/556)（**13 评论、7 赞**）与 [Issue #1352](https://github.com/anthropics/skills/issues/1352)（**6 评论、3 赞**）共同指向触发评估异常。  
**方向：**可信评测、并发隔离、运行失败与“不触发”的区分。这比扩充 Skill 数量更直接影响开发者能否判断 Skill 是否有效。

### ④ 长任务记忆与质量审查：新 Skill 需求的明确增长点
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，希望压缩长期代理状态；[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，提出任务前校准、对抗审查、交付验证。  
**方向：**上下文效率、长任务连续性、全过程质量控制；后者不限于代码审查，也覆盖通用代理交付。

### ⑤ 文档与上下文可靠性：减少损坏、重复和过量加载
[docx XML 问题 #2018](https://github.com/anthropics/skills/issues/2018) 报告成功写出却产生非法 XML；[重复安装问题 #189](https://github.com/anthropics/skills/issues/189) 有 **6 评论、9 赞**；[claude-api 上下文问题 #1487](https://github.com/anthropics/skills/issues/1487) 报告一次加载约 156k tokens。  
**方向：**产物校验、去重分发、按需加载。样本对这些基础能力的需求，比“独立测试生成 Skill”更明确。

> **热度过滤：**[账号邮箱变更 #1143](https://github.com/anthropics/skills/issues/1143) 虽有 20 个赞，但属于平台账号管理，不计入新 Skill 方向。

## 3. 高潜力待合并 Skills

**无法确认哪些 PR“评论活跃”或即将合并。**以下仅依据问题明确程度、改动范围及近期更新，列为优先跟踪对象；更新时间不等于维护者认可。

| 候选 PR | 值得跟踪的原因 | 判断边界 |
|---|---|---|
| [**skill-creator 打包修复 #1681**](https://github.com/anthropics/skills/pull/1681) | 修复直接执行脚本时的导入失败和过时路径；11-19 更新，是展示 PR 中最近更新的一项。 | 属于既有 Skill 修复，不是新增 Skill；无评审与 CI 信息。 |
| [**skill-creator 评估修复 #1298**](https://github.com/anthropics/skills/pull/1298) | 与高讨论度的触发评估问题高度相关，覆盖并发、Windows 和运行失败处理。 | 影响面较广，不能因需求强烈就推断近期合并。 |
| [**claude-api 指南更新 #1950**](https://github.com/anthropics/skills/pull/1950) | 对齐 Python SDK 的 `pause_turn` 自动恢复行为；11-10 更新，修复目标明确。 | 属于文档行为纠偏，不是新增能力。 |
| [**xlsx 外部链接检测 #2019**](https://github.com/anthropics/skills/pull/2019) | 修复特定漏报路径，并关联已有问题 #2013；11-03 更新。 | 尚不能确认测试覆盖和维护者接受度。 |
| [**Notion 规格转实施 #1245**](https://github.com/anthropics/skills/pull/1245) | 新增 Skill 中，较贴近可复用的企业开发工作流。 | 一个 PR 同时包含两种 Skill，且长期开放；只能判断应用潜力，不能预测落地时间。 |

## 4. Skills 生态洞察

**当前最集中的诉求不是“更多 Skills”，而是让 Skills 更可信、测得准、运行稳、便于团队复用——[安全分发](https://github.com/anthropics/skills/issues/492)、[评估可靠性](https://github.com/anthropics/skills/issues/556)与[组织共享](https://github.com/anthropics/skills/issues/228)是最清晰的三条主线。**

---

# Claude Code 社区动态日报
**日期：2026-12-01**  
**数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)｜统计窗口：过去 24 小时**

## 1. 今日速览

今日提供的数据中无新版本发布、无 PR 更新，共有 **16 条 Issue** 创建并更新，全部处于 Open 状态。反馈主要集中在 **GitHub 集成可用性、桌面端与 IDE 体验，以及插件运行状态可观测性**，另有后台任务额度消耗的报告值得跟踪。

当前讨论量较低：仅 2 条 Issue 各有 1 条评论，所有 Issue 均为 0 个 👍；以下重点按潜在影响与开发者价值筛选，不代表已形成社区共识。

## 2. 社区热点 Issues

### 1. GitHub 仓库连接失败
**[#113285](https://github.com/anthropics/claude-code/issues/113285)** ｜GitHub 集成｜1 条评论

- **问题**：用户尝试连接 GitHub 仓库以推送项目代码，但报告连接反复失败。
- **为何重要**：仓库连接是代码协作的基础入口，失败可能直接阻断后续工作流。同日另有 Web 与 Android 相关集成报告，但目前不能认定属于同一故障。
- **社区反应**：已有 1 条评论；提供的数据未包含评论内容，无法判断是否有解决方案。

### 2. M1 Max 上打开 Claude 聊天面板导致 VS Code 白屏
**[#113284](https://github.com/anthropics/claude-code/issues/113284)** ｜macOS / VS Code｜0 条评论

- **问题**：用户报告在 M1 Max 设备上打开 Claude 聊天面板时，VS Code 渲染器冻结并出现白屏。
- **为何重要**：可能影响整个编辑器的可用性，应优先关注复现条件、扩展版本与日志。
- **社区反应**：暂无评论或点赞，影响范围尚不明确。

### 3. 桌面端 Code 标签页缺少 Projects 侧栏
**[#113281](https://github.com/anthropics/claude-code/issues/113281)** ｜macOS / 桌面端｜0 条评论

- **问题**：Projects 侧栏在 Chats 中可见，但在 Code 标签页中缺失。
- **为何重要**：不同界面的项目导航不一致，可能影响项目发现与切换效率。
- **社区反应**：暂无讨论，尚无已确认的原因或规避方式。

### 4. 后台任务及等待响应期间额度消耗异常
**[#113277](https://github.com/anthropics/claude-code/issues/113277)** ｜用量与成本｜0 条评论

- **问题**：用户认为后台任务运行和等待响应期间消耗了过多使用额度。
- **为何重要**：涉及长时间任务的成本可预测性；需要进一步区分实际任务消耗与用户对等待状态的理解。
- **社区反应**：标记为 `needs-info`，目前不足以认定存在计费或额度计算缺陷。

### 5. 桌面端“Open in”菜单支持 JetBrains IDE
**[#113279](https://github.com/anthropics/claude-code/issues/113279)** ｜IDE 集成｜0 条评论

- **需求**：将 WebStorm 等 JetBrains IDE 加入文件查看器的“Open in”菜单。
- **为何重要**：报告指出现有编辑器列表为硬编码，且缺乏配置或扩展入口；需求不仅涉及新增 IDE，也涉及编辑器接入机制的可扩展性。
- **社区反应**：暂无评论或点赞。

### 6. 为主循环提供请求元数据及上下文压缩次数
**[#113274](https://github.com/anthropics/claude-code/issues/113274)** ｜Mod API / 插件｜0 条评论

- **需求**：让主循环提供类似子代理 `AgentInfo.lastRequest` 的信息，包括时间、模型、`effort`、缓存 TTL，并提供压缩次数。
- **为何重要**：可支持更可靠的状态栏、缓存状态展示和会话诊断，减少插件通过扫描记录推断状态的需要。
- **社区反应**：暂无讨论，但提交者给出了具体使用场景与 API 对照。

### 7. 向 hooks 和插件暴露 API 重试进度
**[#113271](https://github.com/anthropics/claude-code/issues/113271)** ｜Hooks / 可观测性｜0 条评论

- **需求**：暴露重试状态、当前次数与最大次数。
- **为何重要**：报告称，可重试 API 错误发生后，会话持续显示 `busy`，直到重试耗尽才触发 `StopFailure`，外部面板因此难以区分“正常工作”和“等待重试”。
- **社区反应**：暂无评论；问题描述包含明确的状态展示缺口。

### 8. 自托管环境的预先授权与提示词保留
**[#113272](https://github.com/anthropics/claude-code/issues/113272)** ｜权限 / 自托管环境｜0 条评论

- **需求**：增加执行前授权检查与提示词保留能力。
- **为何重要**：关系到组织权限流程与输入保护，有助于减少授权受阻后重复输入的成本；具体设计仍需完整需求说明。
- **社区反应**：暂无讨论，尚无实现方案。

### 9. 将浏览器上下文转移至新会话
**[#113283](https://github.com/anthropics/claude-code/issues/113283)** ｜会话连续性｜0 条评论

- **需求**：支持新会话继承浏览器上下文。
- **为何重要**：反映用户希望跨会话延续工作状态，降低重新建立浏览器任务上下文的成本。
- **社区反应**：暂无评论；可转移数据范围及权限边界尚不明确。

### 10. 多仓库项目的 PR 行内评论能力不一致
**[#113275](https://github.com/anthropics/claude-code/issues/113275)** ｜代码审查｜0 条评论

- **问题**：用户只能对项目中一个仓库的 PR 添加评论，另一仓库虽能展示变更，却无法直接添加行内评论。
- **为何重要**：可能影响多仓库代码审查流程，需要排查权限、仓库配置或界面行为差异。
- **社区反应**：标记为 `needs-info`，仍待补充诊断信息。

## 3. 重要 PR 进展

**过去 24 小时提供的数据中没有更新的 PR，无法筛选 10 项重要进展。** 本期没有可报告的代码合并、修复落地或实现进度，不应将上述 Issue 视为已进入开发阶段。

[查看仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 4. 功能需求趋势

本批 Issue 中，**9 条标记为 `enhancement`、6 条标记为 `bug`，另 1 条仅标记 GitHub 集成**。需求方向主要包括：

| 方向 | 需求信号与分析 |
|---|---|
| **桌面端工作流精细化** | 包括 worktree 使用中性目录名、图片附件编号，以及降低误点子代理停止按钮的风险，说明用户关注多任务操作中的辨识度与安全性。[#113280](https://github.com/anthropics/claude-code/issues/113280) · [#113278](https://github.com/anthropics/claude-code/issues/113278) · [#113273](https://github.com/anthropics/claude-code/issues/113273) |
| **插件与运行状态可观测性** | 请求元数据、压缩次数、重试进度与待发送附件开放，均指向更完整的运行状态 API。[#113274](https://github.com/anthropics/claude-code/issues/113274) · [#113271](https://github.com/anthropics/claude-code/issues/113271) · [#113278](https://github.com/anthropics/claude-code/issues/113278) |
| **IDE 生态与跨会话衔接** | JetBrains 接入和浏览器上下文转移，体现出减少工具切换与重复建立上下文的需求。[#113279](https://github.com/anthropics/claude-code/issues/113279) · [#113283](https://github.com/anthropics/claude-code/issues/113283) |
| **团队协作与组织环境支持** | 用户提出团队项目共享诉求，以及自托管环境的预先授权和输入保护需求。[#113276](https://github.com/anthropics/claude-code/issues/113276) · [#113272](https://github.com/anthropics/claude-code/issues/113272) |

**本批数据未出现明确的新模型支持需求。**

## 5. 开发者关注点

- **GitHub 集成的跨端可用性值得优先核查。** 当日有 3 条带 GitHub 集成标签的报告，涉及连接失败、Web 端反馈及 Android 连接器访问差异；尚无证据表明它们具有共同根因。[#113285](https://github.com/anthropics/claude-code/issues/113285) · [#113282](https://github.com/anthropics/claude-code/issues/113282) · [#113270](https://github.com/anthropics/claude-code/issues/113270)
- **“当前在做什么、为何仍在消耗额度”缺乏清晰反馈。** 用量报告与重试状态需求共同提示：开发者需要更好地区分执行、等待、重试与失败。[#113277](https://github.com/anthropics/claude-code/issues/113277) · [#113271](https://github.com/anthropics/claude-code/issues/113271)
- **桌面端需要兼顾稳定性、界面一致性与操作安全。** 白屏、项目侧栏缺失及停止按钮易误点，分别涉及可用性、导航与任务保护。[#113284](https://github.com/anthropics/claude-code/issues/113284) · [#113281](https://github.com/anthropics/claude-code/issues/113281) · [#113273](https://github.com/anthropics/claude-code/issues/113273)
- **扩展开发者希望依赖正式 API，而非自行推断状态。** 主循环元数据和重试事件是本期较具体的扩展接口诉求。[#113274](https://github.com/anthropics/claude-code/issues/113274) · [#113271](https://github.com/anthropics/claude-code/issues/113271)

> **数据说明：** 本日报仅依据所提供的 Issue 标题、标签、摘要及计数整理；部分摘要被截断，评论正文未提供，因此不推断维护者立场、故障根因或修复时间。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-01** · 数据来源：[openai/codex](https://github.com/openai/codex)

## 1. 今日速览

过去 24 小时未有新 Release；社区更新集中于稳定性问题，11 条 Issue 均为开放状态，其中 6 条带有 Windows 标签，涉及沙箱、远程会话、认证及自动化执行。Linux 沙箱也是值得关注的方向：既有 Playwright Chromium 启动失败报告，也有相对 `TMPDIR` 解析修复 PR，但该 PR 仅显示为 **Closed，无法确认是否合并**。当前互动较少，尚不足以判断问题的普遍性或维护者处理优先级。

## 2. 社区热点 Issues

以下从 11 条更新中选取 10 条，按开发工作流影响与技术相关性整理。**全部仍为 Open；评论数量不代表维护者已确认问题。**

| Issue | 问题与关注价值 | 社区反应 |
|---|---|---|
| [#64978 Remote-WSL：Stop 后排队任务不可见、无法启动](https://github.com/openai/codex/issues/64978) | 用户报告原生队列中仍有待处理输入，但 IDE 聊天界面不显示对应条目或操作入口。涉及 CLI 队列与 IDE 状态同步，可能阻断中断后的任务恢复。 | 1 条评论，0 👍 |
| [#64974 iOS Remote 列表为空，但搜索可打开 Windows 会话](https://github.com/openai/codex/issues/64974) | iOS 1.2026.328 显示“暂无任务”，搜索却能找到并打开现有会话。提示远程任务列表与会话访问路径存在一致性问题，影响跨端接续工作。 | 1 条评论，0 👍 |
| [#64973 Windows Computer Use 无法初始化 Trusted RPC](https://github.com/openai/codex/issues/64973) | 在配置 `shell_environment_policy.include_only` 时出现初始化失败。值得关注环境变量限制策略与 Computer Use 运行依赖之间的兼容性。 | 1 条评论，0 👍 |
| [#64970 Pro 用户报告容量错误与反复重连](https://github.com/openai/codex/issues/64970) | 报告称持续的模型容量错误和重连循环导致 Codex 不可用。直接影响开发连续性，但现有信息不足以判断是否为广泛服务故障。 | 1 条评论，0 👍 |
| [#64965 SIT/UAT 任务被施加过度的生产级防护](https://github.com/openai/codex/issues/64965) | 用户认为模型对已授权、低风险测试环境工作采取不成比例的风险控制。核心诉求是更准确的环境判断与执行自主性，而非关闭安全机制。 | 1 条评论，0 👍 |
| [#64977 Windows Work 语音模式 WebSocket 握手返回 403](https://github.com/openai/codex/issues/64977) | Windows 10 Enterprise LTSC 2019 上出现 Realtime WebSocket 握手失败。涉及语音入口的认证或连接兼容性，具体原因尚未确认。 | 0 条评论，0 👍 |
| [#64972 Linux 沙箱阻止本地 socket shutdown，Chromium 启动崩溃](https://github.com/openai/codex/issues/64972) | Codex CLI 0.172.0 在受限网络、`workspace-write` 配置下运行 Playwright 时出现故障。浏览器自动化是测试与验证的重要环节，值得优先跟进复现。 | 0 条评论，0 👍 |
| [#64969 Windows 提权沙箱配置成功后，命令启动前失败](https://github.com/openai/codex/issues/64969) | 用户报告沙箱设置成功，但随后在 `.sandbox-bin` 阶段失败。反映配置完成状态与实际可执行性之间可能存在落差，也暴露诊断信息需求。 | 0 条评论，0 👍 |
| [#64968 Windows 自动化会话恢复后提示 active writer 冲突](https://github.com/openai/codex/issues/64968) | 已取消归档的自动化会话恢复后，追加指令失败并提示“already has an active writer”。涉及会话恢复、写入占用状态与自动化生命周期管理。 | 0 条评论，0 👍 |
| [#64967 macOS Computer Use 后台坐标点击无效果](https://github.com/openai/codex/issues/64967) | 在最小 Tk/Aqua 应用中，后台坐标点击被报告为静默无效。对 GUI 自动化而言，动作是否实际生效以及失败是否可观测都很关键。 | 0 条评论，0 👍 |

## 3. 重要 PR 进展

过去 24 小时仅提供 **1 条 PR 更新**，因此不补足至 10 条。

### [#64976 修复 Linux 文件系统沙箱对相对 `TMPDIR` 的解析](https://github.com/openai/codex/pull/64976)

- **状态：**Closed；数据未提供合并标记，不能视为已合并或已发布。
- **问题背景：**当 `TMPDIR` 为相对路径时，`environment/info` 依据执行器工作目录解析，而文件系统 helper 从文件系统根目录启动，可能导致 `:tmpdir` 规则应用于不同目录。
- **修复目标：**纠正这一解析差异，使临时目录规则指向预期路径。
- **开发价值：**有助于提高 Linux 沙箱文件系统规则的一致性；**没有证据表明它能解决 [#64972](https://github.com/openai/codex/issues/64972) 的 socket/Chromium 问题**。
- **互动情况：**0 👍；评论数未提供。

## 4. 功能需求趋势

今日样本以缺陷报告为主，以下为从问题中归纳的需求方向，并非新增功能提案排行。

| 方向 | 需求信号 | 相关条目 |
|---|---|---|
| **跨端与 IDE 会话一致性** | 队列、任务列表与实际会话状态需要一致；停止、恢复和跨端打开后应有明确的下一步操作。 | [#64978](https://github.com/openai/codex/issues/64978)、[#64974](https://github.com/openai/codex/issues/64974) |
| **沙箱兼容性与可诊断性** | 安全限制需要兼容本地开发工具；设置成功后应验证实际执行能力，失败时给出准确原因。 | [#64972](https://github.com/openai/codex/issues/64972)、[#64969](https://github.com/openai/codex/issues/64969) |
| **Computer Use 可靠性** | 更稳健的初始化、环境策略兼容，以及对 GUI 动作结果的有效反馈。 | [#64973](https://github.com/openai/codex/issues/64973)、[#64967](https://github.com/openai/codex/issues/64967) |
| **连接与服务可用性** | 容量错误、重连循环及握手失败需要可理解的诊断与恢复路径。 | [#64970](https://github.com/openai/codex/issues/64970)、[#64977](https://github.com/openai/codex/issues/64977) |
| **会话生命周期稳定性** | 自动化恢复后应能继续交互；临时会话不应在每次回答后意外关闭。 | [#64968](https://github.com/openai/codex/issues/64968)、[#64975](https://github.com/openai/codex/issues/64975) |
| **与环境风险相匹配的自主执行** | 在明确授权的 SIT/UAT 场景中，减少不必要的执行阻力，同时保留合理边界。 | [#64965](https://github.com/openai/codex/issues/64965) |

## 5. 开发者关注点

- **Windows 是今日最集中的问题平台。**6/11 条 Issue 带有 Windows 标签，但横跨 Remote、沙箱、Computer Use、语音及自动化，不能据此归为单一根因。建议按具体构建版本与执行路径分别验证。参见 [#64973](https://github.com/openai/codex/issues/64973)、[#64969](https://github.com/openai/codex/issues/64969)。
- **界面状态与底层状态不一致，是反复出现的痛点。**任务存在但不可见、会话能搜索却不在列表、恢复后仍提示写入占用，都在削弱工作流的可预测性。参见 [#64978](https://github.com/openai/codex/issues/64978)、[#64974](https://github.com/openai/codex/issues/64974)、[#64968](https://github.com/openai/codex/issues/64968)。
- **失败需要可观测、可恢复。**静默无效的 GUI 点击和持续重连都使开发者难以判断应等待、重试还是调整配置。参见 [#64967](https://github.com/openai/codex/issues/64967)、[#64970](https://github.com/openai/codex/issues/64970)。
- **安全边界与执行效率需要分别调优。**沙箱的系统调用兼容性，与模型对低风险测试任务的判断属于不同层面，不宜用统一的“放宽限制”方式处理。参见 [#64972](https://github.com/openai/codex/issues/64972)、[#64965](https://github.com/openai/codex/issues/64965)。

> **数据说明：**本日报仅依据所提供的过去 24 小时 GitHub 数据整理。Issue 内容为用户报告，不代表已确认根因；PR 关闭状态不代表修复已进入正式版本。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-01

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)，统计范围为过去 24 小时更新记录。共 7 条 Issue、6 条 PR，以下按实际数量整理，不补足至 10 条。PR 的 `CLOSED` 状态不代表已合并，Issue 关闭也不等于问题已修复。

## 一、今日速览

今日动态主要围绕 **Provider 接入与兼容性、V2 会话可靠性，以及 Rust TUI 和会话界面体验**。值得优先关注的问题包括 Plan→Build 切换时系统指令被降级、旧版会话未被导入，以及模型选择反复弹出；GitLab Provider 升级已有对应 PR，但尚未合并。过去 24 小时无新版本发布。

## 二、社区热点 Issues

当前 7 条 Issue 均为 **1 条评论、0 个 👍**，尚无明显热度分化，以下按潜在影响与开发者相关性排序。

### 1. Plan→Build 切换时系统指令被降级
**[#67512](https://github.com/anomalyco/opencode/issues/67512) · OPEN**

- **问题**：据报告，自 `v2.4.2` 起，通过 `aisdk:` 接入时，Plan 模式的只读规则留在初始 system prompt，而切换 Build 的后续系统更新被降级为 user 消息。
- **为何重要**：可能导致模式切换未能有效覆盖原有约束，影响从规划到执行的核心工作流。
- **社区反应**：1 条评论；标记为 Provider、V2、macOS 相关缺陷，仍处于打开状态。

### 2. V1→V2 迁移完成后新增的旧版会话不再导入
**[#67507](https://github.com/anomalyco/opencode/issues/67507) · CLOSED**

- **问题**：一次性迁移标记完成后，继续写入旧 `session` 表的会话不会导入 `session_v2`，且缺少日志提示。
- **为何重要**：会话可能从列表中“消失”，影响升级体验与历史记录可见性；现有摘要不足以证明底层数据已丢失。
- **社区反应**：1 条评论，已关闭；提供的数据未说明关闭原因或修复情况。

### 3. 发送消息或切换模型后反复要求选择模型
**[#67513](https://github.com/anomalyco/opencode/issues/67513) · OPEN**

- **问题**：用户选择模型后，在发送消息、切换模型或打开新标签页时再次被要求选择，形成循环。
- **为何重要**：直接阻断日常对话使用，属于应优先定位的交互问题。
- **社区反应**：1 条评论，带有 `triaging` 标签，仍待分诊确认。

### 4. 同一作者提交的相似模型选择问题
**[#67514](https://github.com/anomalyco/opencode/issues/67514) · CLOSED**

- **问题**：标题、作者与描述均与 #67513 高度相似。
- **为何重要**：跟踪时应与 #67513 合并观察，避免将同一反馈计为两项独立故障。
- **社区反应**：1 条评论，已关闭；可能是重复提交，但数据未明确关闭原因。

### 5. 为 `aisdk:` Provider 包前缀补充文档
**[#67510](https://github.com/anomalyco/opencode/issues/67510) · OPEN**

- **需求**：在 Provider 文档中说明 `package` 支持 `aisdk:` 前缀，可加载 AI SDK Provider 模块。
- **为何重要**：有助于开发者发现并正确使用自定义 Provider 能力，降低配置与集成成本。
- **社区反应**：1 条评论，标记为功能需求；当前未提供对应文档 PR。

### 6. 升级 GitLab Provider，支持新增模型
**[#67508](https://github.com/anomalyco/opencode/issues/67508) · OPEN**

- **需求**：将 `gitlab-ai-provider` 升级至 `6.25.1`，标题提及 GPT-6.2 Astra 与 Sol。
- **为何重要**：体现社区对上游模型能力及时同步的需求。
- **社区反应**：1 条评论；已有对应 [PR #67509](https://github.com/anomalyco/opencode/pull/67509)，但尚未合并，新模型可用性仍需后续验证。

### 7. 移动端 Models 页面标签栏撑出屏幕
**[#67504](https://github.com/anomalyco/opencode/issues/67504) · OPEN**

- **问题**：手机端控制台 Models 页面标签栏不能横向滚动，导致页面宽度超出屏幕、内容被挤出视野。
- **为何重要**：影响移动端模型管理的可用性，暴露响应式布局与溢出处理问题。
- **社区反应**：1 条评论，标记为 Web、iOS 缺陷，仍待处理。

## 三、重要 PR 进展

以下共 6 条。数据未提供有效的 PR 评论数，因此不据此判断讨论热度。

| PR | 状态 | 功能或修复内容 | 关注价值 |
|---|---|---|---|
| [#67515](https://github.com/anomalyco/opencode/pull/67515) | OPEN | 将扁平化 Code Mode 时间线置于 **New Code Mode timeline** 实验开关后；默认关闭，且依赖 **New timeline** 开启。 | 通过显式开关隔离新交互，降低对现有体验的影响。 |
| [#67511](https://github.com/anomalyco/opencode/pull/67511) | OPEN | 在 Rust TUI 连接对话框的热门 Provider 列表中加入 Google AI Ultra。 | 提升入口可发现性，补齐与 TypeScript TUI 的展示一致性；并非首次引入该登录能力。 |
| [#67509](https://github.com/anomalyco/opencode/pull/67509) | OPEN | 将 `packages/core` 中的 `gitlab-ai-provider` 从 `6.24.0` 升级至 `6.25.1`，关联 #67508。 | 推进 GitLab Provider 能力更新，仍需关注合并及验证结果。 |
| [#67506](https://github.com/anomalyco/opencode/pull/67506) | CLOSED | 修正 Rust TUI 标签栏滚动边界，避免所有标签已能完整显示时仍响应滚轮滚动。 | 改善滚动行为的可预测性；是否合并未知。 |
| [#67505](https://github.com/anomalyco/opencode/pull/67505) | CLOSED | 浏览器注释显示元素选择器，而不是重复显示 “Browser annotation”。 | 增强引用信息的辨识度，减少冗余标签；是否合并未知。 |
| [#67503](https://github.com/anomalyco/opencode/pull/67503) | CLOSED | 处理 Rust TUI 输入区上方长行侵入状态区域，以及悬停光标闪烁。 | 改善高信息密度场景下的布局与交互稳定性；是否合并未知。 |

## 四、功能需求趋势

### 1. Provider 扩展与新模型支持
GitLab Provider 升级和 `aisdk:` 文档需求表明，开发者既希望及时获得新模型，也需要更清晰的自定义接入方式。  
关联：[模型支持 #67508](https://github.com/anomalyco/opencode/issues/67508)、[接入文档 #67510](https://github.com/anomalyco/opencode/issues/67510)。

### 2. Agent 模式切换的语义一致性
Plan→Build 问题提示：Provider 兼容不仅涉及 API 能否调用，还涉及 system/user 消息语义能否正确保留。  
关联：[系统消息降级 #67512](https://github.com/anomalyco/opencode/issues/67512)。

### 3. 会话与模型状态的可靠性
旧会话迁移和模型反复选择共同指向基础状态管理：用户需要历史记录持续可见、已选配置稳定生效。  
关联：[迁移遗漏 #67507](https://github.com/anomalyco/opencode/issues/67507)、[模型选择循环 #67513](https://github.com/anomalyco/opencode/issues/67513)。

### 4. 跨端可用性
移动端页面溢出是明确反馈；结合 Rust TUI 的多项修复，界面边界条件仍是当前迭代重点之一。  
关联：[移动端布局 #67504](https://github.com/anomalyco/opencode/issues/67504)、[TUI 滚动 #67506](https://github.com/anomalyco/opencode/pull/67506)。

## 五、开发者关注点

- **优先排查核心工作流阻断**：模型选择循环影响消息发送，Plan→Build 指令问题影响模式切换，应优先补齐复现与回归测试。  
  [#67513](https://github.com/anomalyco/opencode/issues/67513) · [#67512](https://github.com/anomalyco/opencode/issues/67512)
- **迁移需要覆盖完成后的边界情况**：除一次性导入外，还应关注旧格式后续写入的检测、提示与补导入机制。  
  [#67507](https://github.com/anomalyco/opencode/issues/67507)
- **扩展能力需要配套文档**：`aisdk:` 已具备配置能力，但文档未充分呈现，增加了开发者的发现成本。  
  [#67510](https://github.com/anomalyco/opencode/issues/67510)
- **界面修复应覆盖小屏与长内容**：移动端溢出、TUI 长行遮挡和滚动边界说明，布局测试需要覆盖极端内容及不同视口。  
  [#67504](https://github.com/anomalyco/opencode/issues/67504) · [#67503](https://github.com/anomalyco/opencode/pull/67503) · [#67506](https://github.com/anomalyco/opencode/pull/67506)

**后续重点**：跟进系统消息降级问题的处置、会话迁移 Issue 的关闭原因，以及 GitLab Provider 升级 PR 的合并与验证结果。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-01

> 统计范围：所提供的过去 24 小时 GitHub 数据，共 1 条 Issue、1 条 PR，无新 Release。数据来源标注为 `badlogic/pi-mono`，但条目链接指向 `earendil-works/pi`，下文按条目提供链接。样本不足 10 条，仅列出实际动态。

## 今日速览

今日动态聚焦于**依赖安全**与**本地模型使用体验**：一条涉及 `cross-spawn` 固定版本及严重安全公告的 Issue 已关闭，但现有信息无法确认关闭原因或修复状态。另有一项开放中的 PR，拟让 `/model` 在启用自动加载时展示尚未加载的 llama.cpp 模型，改善本地模型发现与切换体验。

## 社区热点 Issues

### [#12729：`cross-spawn` 固定版本引发安全关注](https://github.com/earendil-works/pi/issues/12729)

- **状态**：已关闭；标签为 `untriaged`。
- **报告内容**：报告者称，`@earendil-works/pi-coding-agent` 当前 `latest` 版本 **1.7.0** 与 `@earendil-works/pi-mcp` 均将 `cross-spawn` 精确固定为 **`7.0.6`**，并关联了标记为 critical 的安全公告 [GHSA-GHV9-86VM-4V8M](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)。
- **为什么重要**：若确实落入受影响范围，精确锁定版本可能使下游项目无法仅通过常规依赖解析获得修复，需要维护者调整依赖。
- **社区反应**：1 条评论、0 个 👍。未提供评论正文，**不能将“已关闭”视为已修复**，也无法判断维护者是否认可该报告。
- **建议关注**：核对公告影响范围、关闭说明，以及后续依赖变更和发版记录。

## 重要 PR 进展

### [#12730：在 `/model` 中展示尚未加载的 llama.cpp 模型](https://github.com/earendil-works/pi/pull/12730)

- **状态**：开放中；作者为 `julien-c`。
- **功能内容**：
  - 启用模型自动加载时，`/model` 可列出 **Hugging Face 缓存**与 **`--models-dir`** 中尚未加载的模型。
  - 无需预设文件，也能发现这些模型。
  - 用户选择模型后，由路由器在首次请求时加载。
  - 使用 `--no-models-autoload` 时，仍需通过 `/llama` 手动加载。
- **开发者价值**：减少本地模型发现与切换所需的配置步骤，使模型选择入口更统一。
- **当前反馈**：0 个 👍；评论数未提供，不能据此判断讨论热度。该 PR 尚未合并，不能视为已发布功能。

## 功能需求趋势

今日仅有一条 Issue，无法据此判断长期趋势；结合 PR，可观察到两个方向：

1. **依赖安全与版本治理**  
   开发者关注直接依赖的固定版本及安全公告响应。后续值得跟踪维护者如何确认影响范围、更新依赖并交付修复。  
   关联：[Issue #12729](https://github.com/earendil-works/pi/issues/12729)

2. **本地模型发现与按需加载**  
   PR 体现出降低 llama.cpp 模型使用门槛的改进方向：统一列出可用模型，并将加载延迟到首次请求。该方向目前属于贡献者提出的改进，尚不足以认定为社区普遍需求。  
   关联：[PR #12730](https://github.com/earendil-works/pi/pull/12730)

## 开发者关注点

- **安全问题需要明确的处置结论**：对依赖安全报告，应区分“已关闭”“不受影响”与“已修复”；当前摘要不足以确认最终结论。  
  关联：[Issue #12729](https://github.com/earendil-works/pi/issues/12729)

- **减少模型管理的手动配置**：无需预设文件即可发现模型，有助于缩短本地模型的接入和切换流程。  
  关联：[PR #12730](https://github.com/earendil-works/pi/pull/12730)

- **明确自动与手动加载边界**：首次请求触发加载，以及关闭自动加载后使用 `/llama` 的操作方式，需要清晰呈现给用户，避免混淆“模型可见”与“模型已加载”。  
  关联：[PR #12730](https://github.com/earendil-works/pi/pull/12730)

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-01**  
数据来源：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)｜统计范围：过去 24 小时更新的数据

## 1. 今日速览

今日最值得关注的是一项 Shell 执行性能问题：大型 heredoc 命令可能触发权限检查中的重复 WASM 解析，使 ACP 子进程长时间占满单核 CPU，并最终被存活检测终止。PR 动态集中在 Web Shell 交互与历史恢复、Runtime Broker 稳定性，以及定时任务多渠道投递和轻量沙箱能力。

过去 24 小时无新版本发布；本次数据包含 **1 条 Issue、8 条 PR，均为 OPEN**。以下全部列出，不补足至 10 条；PR 所述能力尚不能视为已合并或发布。

## 2. 社区热点 Issues

### [#18857 大型 heredoc 引发重复解析，导致 ACP 子进程卡死](https://github.com/QwenLM/qwen-code/issues/18857)
**标签：** `priority/P2`、`type/bug`、`category/performance`、`scope/shell`  
**报告者：** wenshao｜**社区反应：** 2 条评论、0 个 👍

- **问题描述：** 报告者在 `qwen serve` 下观察到，单次 `run_shell_command` 使用大型 heredoc 写入脚本时，`PermissionManager.evaluateCompoundCommand` 会在 WASM 中反复解析完整命令数百次。约 18 KB 的脚本即可触发单核 CPU 100% 持续数分钟，最终 ACP 子进程被存活检测以 SIGKILL 终止。
- **影响环境：** 报告中的复现环境为 v0.29.1、Node v26.12.1、Linux x86_64；不能据此认定所有平台或版本均受影响。
- **为什么重要：** 通过 heredoc 生成脚本是编码代理的常见操作。该问题不仅拖慢权限检查，还可能中断整个工作区的代理执行链路。
- **社区反馈判断：** 已有少量讨论，但提供的数据没有评论正文，暂无法确认维护者结论、修复方案或影响范围。

## 3. 重要 PR 进展

### 稳定性与工程质量

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#18860 修复响应回收后的 Broker 关闭流程](https://github.com/QwenLM/qwen-code/pull/18860) | 避免已回收的 servlet response 打断 Runtime Broker 的关闭循环，让其继续处理其他待完成请求并停止 HTTP workers；同步调整嵌入式 Tomcat 测试。 | 改善服务停机阶段的生命周期可靠性。 |
| [#18862 补充单任务失败时的扫描日志测试](https://github.com/QwenLM/qwen-code/pull/18862) | 在“一项定时任务失败、另一项成功”的测试中，验证扫描器不会输出“额外失败”的汇总日志。 | 防止单次失败被日志误呈现为多次失败，提升排障准确性。 |
| [#18861 去重 MySQL CI 作业中的 Runtime Broker 测试](https://github.com/QwenLM/qwen-code/pull/18861) | 将重复的单元测试集中在 Linux Java 21 SDK 作业执行；MySQL 作业保留依赖已构建 Node producers 的测试、打包测试和完整的非 Hosted 集成测试。 | 减少重复执行，同时保留必要的集成覆盖；实际耗时收益尚未提供。 |

### Web Shell 体验

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#18859 保留会话历史并支持读取失败后重试](https://github.com/QwenLM/qwen-code/pull/18859) | 先展示已恢复消息，再请求轮次索引；部分恢复缺少可用锚点时，先读取最新持久化页面。历史读取失败时保留屏幕上的消息，并显示内联重试入口。 | 降低历史加载失败对用户阅读和继续工作的干扰。 |
| [#18856 增加可点击的多选项后续建议](https://github.com/QwenLM/qwen-code/pull/18856) | 通过 daemon/ACP follow-up 通道及结构化 `followup_suggestion` 事件，为 Web Shell 增加端到端的多选项建议按钮支持。 | 让用户通过点击选择后续操作，减少重复输入。 |
| [#18854 修复自动链接吞入中日韩文本](https://github.com/QwenLM/qwen-code/pull/18854) | 修剪被自动链接识别误吸收进 URL 的 CJK 正文。 | 改善中文、日文、韩文与链接混排时的 Markdown 展示和链接准确性。 |

### 工作流与执行环境

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#18855 定时任务支持多个 Channel 投递目标](https://github.com/QwenLM/qwen-code/pull/18855) | 允许具有持久会话的定时任务，在工作区内选择最多 16 个 Channel 实例；每个实例对应一个投递目标，支持 Webhook 配置目标及其他渠道的联系人或显式 ID。 | 将自动化任务结果分发扩展到多渠道场景。该 PR 带有 `review/self-reported` 标记，仍待审查。 |
| [#18858 为 `/verify-pr` 增加 bwrap 后端](https://github.com/QwenLM/qwen-code/pull/18858) | 在现有容器后端之外，为 Linux 上被分类为 `trusted-shared-kernel` 的验证轮次增加可选、由宿主机编排的 Bubblewrap 轻量沙箱后端。 | 扩展验证任务的执行方式；其共享内核信任前提意味着不能直接将其视为与容器等价的隔离边界。 |

## 4. 功能需求趋势

**样本限制：** 今日仅有 1 条 Issue，无法据此判断全社区的需求热度。以下区分直接反馈与 PR 体现的开发方向。

- **Shell 执行性能与代理存活性——直接反馈。** 当前明确暴露的需求是降低大型命令权限评估的开销，避免单次工具调用拖垮 ACP 子进程。[Issue #18857](https://github.com/QwenLM/qwen-code/issues/18857)
- **Web Shell 的连续性与交互效率——开发方向。** 历史恢复、失败重试、建议按钮和 CJK 链接修复，体现了对会话可用性及多语言体验的持续完善。[PR #18859](https://github.com/QwenLM/qwen-code/pull/18859) · [PR #18856](https://github.com/QwenLM/qwen-code/pull/18856) · [PR #18854](https://github.com/QwenLM/qwen-code/pull/18854)
- **自动化工作流扩展——开发方向。** 多 Channel 投递与可选沙箱后端，分别拓展任务结果分发和 PR 验证执行能力。[PR #18855](https://github.com/QwenLM/qwen-code/pull/18855) · [PR #18858](https://github.com/QwenLM/qwen-code/pull/18858)

本批数据未提供 IDE 集成或新模型支持方面的需求证据。

## 5. 开发者关注点

1. **大命令不应成为执行链路的阻塞点。** 使用 heredoc 生成较大脚本的开发者，应优先关注问题的复现条件与后续修复进展；当前数据尚未给出确认有效的规避方案。[#18857](https://github.com/QwenLM/qwen-code/issues/18857)
2. **错误恢复应保留已有上下文。** 历史读取失败不清空已有消息、提供就地重试，是本次 Web Shell 修复的核心体验改进。[#18859](https://github.com/QwenLM/qwen-code/pull/18859)
3. **后台服务需要可靠收尾和准确日志。** Broker 关闭流程与扫描器失败日志测试，分别针对停机可靠性和故障诊断质量。[#18860](https://github.com/QwenLM/qwen-code/pull/18860) · [#18862](https://github.com/QwenLM/qwen-code/pull/18862)
4. **新增自动化能力需要明确适用边界。** 多目标投递受持久会话、Channel 实例数量等条件约束；bwrap 后端则限定于 Linux 和特定信任分类，采用前应核对前提。[#18855](https://github.com/QwenLM/qwen-code/pull/18855) · [#18858](https://github.com/QwenLM/qwen-code/pull/18858)

> **数据说明：** PR 评论数在源数据中为 `undefined`，不等同于 0，本文未据此评价讨论热度。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-01**  
**观察范围：过去 24 小时**  
**数据源：[Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)**

> **数据说明：**本次提供的数据中，无新 Release、无更新 Issue，仅有 1 条已关闭 PR。该 PR 的链接指向 `codewhale-hq/Codewhale`，与目标仓库不一致，因此下文将其作为待核实记录单独说明，不计为 DeepSeek TUI 的确定进展。

## 1. 今日速览

根据所提供数据，DeepSeek TUI 过去 24 小时内没有新版本发布，也没有 Issue 更新，暂未观察到明确的社区热点。唯一一条 PR 记录涉及 Telegram 桥接的 Markdown 渲染修复，但存在跨仓库归属问题，且无法确认是否已合并。

## 2. 社区热点 Issues

**本次数据没有过去 24 小时内更新的 Issue，无法筛选热点或评价社区反应。** 不足以列出 10 个条目，也不能据此判断项目整体活跃度。

仓库 Issue 列表：[Hmbown/DeepSeek-TUI Issues](https://github.com/Hmbown/DeepSeek-TUI/issues)

## 3. 重要 PR 进展

本次仅提供 1 条记录，不补充未提供的 PR。

### PR #7634：保留行内代码中的 Markdown 链接示例〔归属待核实〕

- **作者与状态：**NieZhuZhu；2026-12-01 创建并更新；状态为 **CLOSED**，不代表已合并。
- **修复内容：**根据摘要，Telegram 桥接会保留行内代码中的 Markdown 链接示例，例如 `` `[Guide](https://example.invalid/literal)` ``，避免将其当作实际链接处理；代码片段之外的 Markdown 链接仍按 Telegram 链接渲染。
- **技术价值：**有助于区分“展示语法示例”和“生成可点击链接”，提升技术说明、代码示例在消息桥接中的呈现准确性。
- **社区反馈：**记录显示 👍 为 0，评论数为 `undefined`，无法据此判断讨论热度或接受程度。
- **核实事项：**记录指向 `codewhale-hq/Codewhale`，需核对数据归属；当前摘要也不足以确认测试覆盖与最终合并情况。

GitHub 链接：[codewhale-hq/Codewhale#7634](https://github.com/codewhale-hq/Codewhale/pull/7634)

## 4. 功能需求趋势

**暂无足够数据提炼 DeepSeek TUI 的社区功能需求趋势。** 本次没有提供 Issue 内容，因此无法判断 IDE 集成、性能优化、新模型支持等方向的关注度。

唯一 PR 涉及消息桥接中的 **Markdown 渲染保真度**，但因仓库归属待核实，只能视为单条技术信号，不能外推为该社区的需求趋势。

相关记录：[PR #7634](https://github.com/codewhale-hq/Codewhale/pull/7634)

## 5. 开发者关注点

现有数据不支持识别高频需求。仅从所附 PR 可观察到一个具体痛点：

- **技术文本跨平台传递时的语义保留：**行内代码中的 Markdown 应保持字面内容，而普通文本中的链接应继续具备链接行为。这类边界处理影响 AI 回复中示例的可读性与准确性，但尚不能认定为 DeepSeek TUI 开发者的共同反馈。  
  相关记录：[PR #7634](https://github.com/codewhale-hq/Codewhale/pull/7634)

**后续观察重点：**优先核对 PR 数据的仓库映射，并确认关闭 PR 的合并状态，避免将其他项目的修复或未合并改动计入 DeepSeek TUI 进展。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*