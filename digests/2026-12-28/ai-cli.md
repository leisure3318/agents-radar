# AI CLI 工具社区动态日报 2026-12-28

> 生成时间: 2026-12-28 01:53 UTC | 覆盖工具: 9 个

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
**日期：2026-12-28｜基于所提供的过去 24 小时社区快照**

> **口径说明：**以下活跃度主要指窗口内“有更新”的 Issue、PR，并非当日新增量。各仓库样本完整度不同，不能直接据此排名产品质量或市场份额；Issue 关闭、PR 关闭、修复发布是不同状态。Pi、DeepSeek TUI 的数据源名称与条目仓库不一致，相关结论沿用提供的条目，未核验迁移关系。

## 1. 生态全景

AI CLI 的竞争重点正从“能否生成和修改代码”，转向**任务能否稳定执行、异常后能否恢复、成果能否保全**。多 Agent、云端工作区与 MCP 扩展让工具能力持续扩大，也使会话、工具目录、权限和持久化之间的状态一致性成为共同难题。与此同时，Codex SDK、Qwen Managed Agent、OpenCode 插件接口等动向，显示部分产品正从交互工具向可嵌入的 Agent 基础设施延伸。发布节奏明显分化，但高频 Alpha 或大量修复提案并不等于稳定性提升，仍需核验合并、发布与回归结果。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues 数 | 更新 PR 数 | Release 情况 | 本期主要信号 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示 30 | 0 | 无 | Linux 稳定性、会话恢复、权限与语音编排 |
| **OpenAI Codex** | 50，展示 30 | 50，展示 20 | **8 个 Alpha** | 云端工作区恢复、SDK 运行控制与可靠性 |
| **Gemini CLI** | 8 | 10，均 OPEN | 无 | 配置完整性、上下文正确性、权限规则 |
| **GitHub Copilot CLI** | 1 | 0 | 无 | 桌面会话恢复后的 MCP 服务启动 |
| **Kimi Code CLI** | 0 | 0 | 无 | 数据窗口内无活动 |
| **OpenCode** | 总数未提供；报告筛选 10 项热点 | 总数未提供；报告列出 10 项重点 | 无 | V2 稳定性、MCP 重连、插件契约 |
| **Pi** | 22，均 CLOSED | 0 | 无 | 动态工具同步、长会话性能、插件体验 |
| **Qwen Code** | 28 | 50，展示 20 | **1 个 nightly**；v0.33.0 发布流程失败 | Managed Agent、Managed Git、宿主集成 |
| **DeepSeek TUI / Codewhale** | 4 | 13，均 OPEN | 无 | 0.10.7 工作编排、安全、持久化与性能 |

**解读：**在提供了完整计数的项目中，Codex 与 Qwen 的 PR 更新量最高，均为 50 条；Codex 的预发布最密集。Claude Code 的反馈活动较多，但本窗口未展示 PR 进展。OpenCode 缺少总量，不能用精选条目数与其他项目直接排名。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与差异 |
|---|---|---|
| **会话恢复与成果保全** | Claude Code、Codex、Copilot、OpenCode、Pi、Qwen | Claude 关注恢复副本与跨端同步；Codex 关注失联工作区及未提交文件取回；Copilot 关注恢复后的 MCP 服务；Pi、Qwen 分别暴露加载和迁移问题。 |
| **真实、可操作的运行状态** | Claude Code、Codex、Qwen、DeepSeek TUI、Copilot | 需要区分运行、等待、阻塞和工具未就绪。Qwen 的 `recovery_blocked` 未暴露、Codex 的“环境运行但执行器不可达”具有代表性。 |
| **MCP 与插件生命周期管理** | Copilot、OpenCode、Pi、Codex、DeepSeek TUI | 覆盖恢复后重启、断线重连、动态工具目录刷新、服务状态查询，以及防止重名配置覆盖。 |
| **细粒度、可解释的权限控制** | Claude Code、Codex、Gemini CLI、OpenCode、Qwen | 包括子 Agent 白名单、限时授权、工具排除、会话级工具控制，以及减少疑似误拦截和不必要审批。 |
| **长上下文的正确性与成本控制** | Gemini CLI、OpenCode、Pi、Qwen、Claude Code | 不只是扩大窗口，还要控制 Token 估算、压缩信息丢失、文件覆盖、元数据膨胀、记忆注入和套餐预算。 |
| **配置保全与持久化一致性** | Gemini CLI、OpenCode、DeepSeek TUI | Gemini 与 OpenCode 都出现配置软链接被替换的反馈；其他提案涉及 `.env` 无损写入、MCP 配置防覆盖、落盘失败回滚。 |
| **多语言端到端可用性** | Claude Code、Gemini CLI、OpenCode、Pi | 从语音识别、CJK Token 估算到 RTL 排版、韩文字体、中文画布识别，问题已超出界面翻译。 |

其中，**MCP 工具“存在、连接、可调用、已授权”并非同一状态**，是多个社区反馈背后的共同技术问题。

## 4. 差异化定位分析

以下是本期动态体现出的侧重，不等同于各产品完整定位。

| 工具 | 功能侧重 | 更相关的用户群 | 技术路线信号 |
|---|---|---|---|
| **Claude Code** | 交互式开发、多 Agent、语音与跨端会话 | 重度交互开发者、跨设备使用者 | 扩展人机协作入口，同时补强本地执行与会话生命周期 |
| **Codex** | 云端任务与可编程 Agent 控制 | 云端开发用户、SDK 集成团队 | TypeScript/Python SDK 暴露运行中纠偏、线程配置、工具并发及失败语义 |
| **Gemini CLI** | 配置、输入、上下文和权限的基础正确性 | 终端开发者、dotfiles 用户、多语言用户 | 本期以针对性修复和边界校验为主，强调现有工作流兼容 |
| **Copilot CLI** | 现有插件工具链的恢复完整性 | 依赖 Copilot 桌面插件与 MCP 的用户 | 单条样本仅支持分析 MCP 生命周期，不能外推整体路线 |
| **Kimi Code CLI** | 本期无可判断信号 | 无法据此判断 | 无活动不代表停滞或成熟 |
| **OpenCode** | 多 Provider、插件扩展、桌面与 TUI 协同 | 多服务商用户、插件作者、企业网络用户 | 强调兼容层与开放扩展，同时处理跨运行时、网络和流协议差异 |
| **Pi** | 可扩展 Agent、长会话与交互定制 | 插件开发者、多 Agent 重度用户 | 关注动态工具、消息队列、压缩状态与 UI 扩展之间的一致性 |
| **Qwen Code** | Managed Agent、Web Shell、Managed Git | 平台集成方、托管 Agent 产品团队 | 通过宿主模型目录、环境变量、批量 API 和工作区管理增强嵌入能力 |
| **DeepSeek TUI / Codewhale** | Fleet 协作、终端性能与工程可靠性 | 多 Worker 用户、自托管及终端工具开发者 | 以明确版本任务编排推进，补强安全、持久化与维护效率 |

**关键区别：**Codex 与 Qwen 的平台化信号更明确；OpenCode 与 Pi 更突出扩展接口及兼容性；Claude Code 本期更强调交互编排与跨端使用；Gemini CLI 和 Codewhale 的可见工作则偏向基础工程质量。

## 5. 社区热度与成熟度

### 活跃度：开发活动与用户讨论应分开看

- **Codex：开发与讨论信号都较强。**50 条更新 PR、8 个 Alpha；工作区恢复 Issue #71248 有 **18 条评论、3 个赞**，是所给各报告中最突出的单条讨论。但发布频率不能证明反馈已解决。
- **Qwen：高强度功能建设阶段。**50 条更新 PR，围绕 Managed Agent、Git、宿主接口形成连续改动；同时存在发布失败和 Windows 会话迁移 P1 问题，反映出扩展能力与工程稳定性并行推进。
- **OpenCode：议题覆盖广、扩展生态诉求明确。**讨论涉及插件契约、多 Provider、桌面与 TUI；连接故障多个帖子来自同一作者，不能累加为独立用户验证。
- **Gemini CLI、Codewhale：修复型开发活动突出。**分别有 10、13 条开放 PR；Gemini 的多项问题已有对应提案，Codewhale 有明确版本工作排序，但均需等待审核与发布验证。
- **Claude Code、Pi：反馈活跃，不等于交付活跃。**前者 50 条更新 Issue，后者 22 条关闭 Issue；仅凭这些状态无法判断修复吞吐量。
- **Copilot、Kimi：样本不足。**单日低活动量不能解释为社区衰退，也不能视为产品已经稳定。

### 成熟度：更应看“闭环”，而不是条目数量

本期没有足够数据给出可靠的成熟度排名。更有价值的评估标准是：

1. 高影响问题是否获得维护者确认和稳定复现；
2. 修复是否关联测试、合并记录和明确版本；
3. 故障时能否取回文件、准确显示状态并安全恢复；
4. SDK、插件和权限契约是否具备稳定性与兼容承诺。

## 6. 值得关注的趋势信号

### ① Agent 正从一次性交互转向持续运行的执行系统
云端持久任务、事件等待、多 Agent 和恢复执行，都要求更完善的状态管理与持久化机制。

**开发者参考：**选型测试应加入断网、进程退出、休眠恢复和执行器失联，而不只比较首次任务完成率。

### ② 工作成果可导出，正在成为基础可靠性要求
Codex 的未提交文件取回诉求表明，“重新创建环境”不能替代“保全原成果”。

**开发者参考：**对高价值任务建立周期性提交、补丁导出或独立备份机制，明确平台失联时的数据访问路径。

### ③ 可编排性正在成为平台差异化来源
Codex 的运行中纠偏与线程工具、Qwen 的动态模型目录和 Session/Turn 配置，体现出宿主应用需要掌握更多执行控制权。

**开发者参考：**平台集成应比较取消、纠偏、并发隔离、事件回放和错误语义，而不只是是否提供 SDK。

### ④ 上下文工程进入“保真与新鲜度”阶段
图片在压缩中丢失、旧工具列表继续使用、用户改文件后模型不知情，都说明“大窗口”不能替代正确的上下文管理。

**开发者参考：**验证输入保真、工具目录刷新、文件变更感知，以及压缩前后关键信息是否一致。

### ⑤ 安全与自动化需要共同优化，而非简单放宽限制
一端是权限规则疑似未生效，另一端是正常任务被反复审批或疑似误拦截。共同需求是准确、可解释、可审计的控制机制。

**开发者参考：**评估最小权限、明确拒绝原因和反馈路径；不要通过整体关闭防护来解决工作流摩擦。

### ⑥ 静默失真比显式报错更值得警惕
配置被改写、流式失败被当作成功、客户端显示运行但实际阻塞，都会让自动化在错误前提下继续执行。

**开发者参考：**把“状态是否真实、失败是否显式、写入是否无损”纳入验收标准。

---

**综合判断：**本期最清晰的行业主线不是新增模型或交互入口，而是**可靠执行、状态一致、成果可恢复和接口可编排**。对技术决策者而言，短期应优先验证故障恢复与数据保全；中期再依据 SDK、插件契约和宿主控制能力，判断工具能否支撑团队级 Agent 工作流。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-28｜基于所提供的 20 条 PR 与 15 条 Issue**

> **数据说明：**PR 评论数均为 `undefined`、👍 均为 0，因此无法核实“按评论数排序”的热门排名。下文按**关联 Issue 热度、问题影响范围及最近更新情况**整理重点观察名单，而非真实人气榜。所展示 PR 均为 **OPEN**，没有已合并或 Draft 的记录；新增功能也不代表已获官方采纳。

## 1. 热门 Skills 排行：7 个重点观察对象

| Skill / PR | 功能与本次改动 | 社区关注点与信号 | 当前状态 |
|---|---|---|---|
| **1. skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 用于创建和评估 Skills；修复触发评估隔离、Windows 兼容性及运行时错误处理 | **评估结果是否可信**是最明确的技术热点：相关 Issues 分别有 13、6、5 条评论，涉及零触发率、并行串扰及静默失败；不能据此认定该 PR 已覆盖全部问题 | **OPEN**；9 月 16 日更新 |
| **2. mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742) | 用于构建 MCP 服务；适配 `mcp>=2` 的客户端导入名称及自定义 HTTP 请求头配置 | 上游 SDK 升级后的兼容性、认证接入能否继续正常工作；另有评估完整性修复 [#2211](https://github.com/anthropics/skills/pull/2211) | **OPEN**；10 月 8 日更新 |
| **3. webapp-testing** · [#2045](https://github.com/anthropics/skills/pull/2045) | 支持 Web 应用测试；通过终止进程组，清理测试启动的开发服务器 | 重复运行、超时或中断后遗留进程，影响测试环境稳定性；另有避免 `shell=True` 的安全提案 [#1980](https://github.com/anthropics/skills/pull/1980) | **OPEN**；12 月 27 日更新 |
| **4. xlsx** · [#2019](https://github.com/anthropics/skills/pull/2019) | 处理电子表格；改进外部链接风险检测，识别工作表级定义名称及别名 | 表格检查是否漏报，以及跨平台执行可靠性；Windows 崩溃问题 [#1120](https://github.com/anthropics/skills/issues/1120) 有 5 条评论 | **OPEN**；12 月 26 日更新 |
| **5. docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 处理 Word 文档；将 LibreOffice 超时报告为错误，并验证修订标记是否真正清除 | **避免“执行失败却报告成功”**，让文档自动化具备可验证的完成条件 | **OPEN**；11 月 1 日更新 |
| **6. Pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 新增 Python 复古游戏开发 Skill，覆盖构建、调试、试玩，以及像素图、动画和输入时序 | 将 Skills 扩展到垂直创作工具链；3 月提交、12 月仍有更新，但缺少可用评论数据证明其热度 | **OPEN**；12 月 13 日更新 |
| **7. Notion Spec to Implementation 等** · [#1245](https://github.com/anthropics/skills/pull/1245) | 同一 PR 提交规格转实施任务、量化简历审计两个 Skill；摘要主要介绍前者 | 将产品或技术规格转为任务、验收标准和进度跟踪，体现“从文档到执行”的工作流方向 | **OPEN**；10 月 15 日更新 |

**核心观察：**展示的 20 条 PR 中，按标题与摘要分类，约 **15 条属于修复或维护、5 条属于新增能力**。这批样本的重心是让现有 Skills 更可靠，而非单纯增加数量；不宜直接外推到整个仓库。

## 2. 社区需求趋势

### ① 企业共享与可信分发：最明确的产品级诉求
- **可信来源与权限边界：**[#492](https://github.com/anthropics/skills/issues/492) 有 **48 条评论、3 个 👍**，在展示的 Issues 中讨论量最高。问题聚焦社区 Skill 使用类似官方命名空间，可能导致用户误判来源并授予更高权限。
- **组织级共享：**[#228](https://github.com/anthropics/skills/issues/228) 有 **17 条评论、8 个 👍**，希望以共享库或链接取代手动下载、转发和上传。

**趋势判断：**社区需要的不只是新 Skill，还包括可信的来源标识、分发机制和团队管理能力。

### ② Skill 评估与质量门禁：比“能生成”更关心“能验证”
- 零触发率报告 [#556](https://github.com/anthropics/skills/issues/556)：**13 条评论、7 个 👍**。
- 并行评估串扰 [#1352](https://github.com/anthropics/skills/issues/1352)：**6 条评论、3 个 👍**。
- 基准测试与 Windows 评估问题 [#1383](https://github.com/anthropics/skills/issues/1383)：**5 条评论**。
- 全流程质量门禁提案 [#1385](https://github.com/anthropics/skills/issues/1385)：**8 条评论**，提出任务前校准、对抗审查和交付验证。

**潜在方向：**可靠评测、回归检查和交付验证。现有样本不足以认定“代码审查”或“测试生成”已形成独立高热度需求。

### ③ 长任务记忆与上下文效率
- 紧凑状态记忆提案 [#1329](https://github.com/anthropics/skills/issues/1329)：**10 条评论**。
- `claude-api` 单次注入约 156k tokens 的报告 [#1487](https://github.com/anthropics/skills/issues/1487)：**5 条评论**。
- 插件重复安装相同 Skills [#189](https://github.com/anthropics/skills/issues/189)：**6 条评论、9 个 👍**。

**潜在方向：**压缩持久状态、按需加载和去重；其中部分问题应在平台或加载机制层修复，而非再新增一个 Skill。

### ④ 可预测的调用与跨平台工作流
- 描述没有说明“何时使用”的反馈 [#2064](https://github.com/anthropics/skills/issues/2064)：**5 条评论**。
- xlsx 在 Windows 上的兼容性问题 [#1120](https://github.com/anthropics/skills/issues/1120)：**5 条评论、1 个 👍**。

**趋势判断：**用户期待 Skill 不仅功能正确，还能在合适时机触发，并在真实开发环境中稳定运行。

> **范围提醒：**账号邮箱修改请求 [#1143](https://github.com/anthropics/skills/issues/1143) 虽有 **22 个 👍**，但属于平台账号管理，不宜计入新 Skill 方向。

## 3. 高潜力待合并 Skills

**无法依据现有数据筛出“评论活跃”的 PR，也不能预测近期合并时间。**以下按近期更新、改动明确程度和关联问题价值，列出优先跟踪对象：

| 待合并 PR | 值得跟踪的原因 | 判断边界 |
|---|---|---|
| **[webapp-testing #2045](https://github.com/anthropics/skills/pull/2045)** | 12 月 27 日更新；修复测试服务器泄漏，直接改善重复测试的可用性 | 更新近期不等于已通过评审 |
| **[xlsx #2019](https://github.com/anthropics/skills/pull/2019)** | 12 月 26 日更新；针对外部链接检查的明确漏报场景 | 尚无测试、CI 或维护者审批信息 |
| **[mcp-builder #2211](https://github.com/anthropics/skills/pull/2211)** | 12 月 22 日更新；将不完整评估与正常得分区分，契合评估可信度诉求 | 摘要明确只覆盖相关问题的一部分 |
| **[pdf #2212](https://github.com/anthropics/skills/pull/2212)** | 12 月 22 日更新；修复遗漏 `/Kids` 子节点下可填写字段的问题，适用场景明确 | 属于既有 Skill 修复，并非新增 Skill |
| **[Pyxel #525](https://github.com/anthropics/skills/pull/525)** | 12 月 13 日更新；新增方向中工作流覆盖较完整，具备垂直开发工具价值 | 已开放较长时间，不能据此判断即将合并 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能够执行的能力包”走向“来源可信、评估可靠、跨平台稳定且便于团队共享的生产工具”——信号集中在[可信分发](https://github.com/anthropics/skills/issues/492)、[组织共享](https://github.com/anthropics/skills/issues/228)与[评估可靠性](https://github.com/anthropics/skills/issues/556)。**

---

# Claude Code 社区动态日报
**2026-12-28 · [anthropics/claude-code](https://github.com/anthropics/claude-code)**

## 1. 今日速览

过去 24 小时无新 Release，也无更新的 PR；社区关注点主要落在 **Linux 稳定性、会话恢复与同步、权限边界**。功能需求则集中于语音驱动的多 Agent 协作，以及长任务的持续运行与状态可见性；目前讨论量较低，相关问题仍应视为用户报告，而非已确认的普遍故障。

> **数据口径：**本期数据共包含 50 条更新的 Issues，但仅提供其中 30 条的详情，以下分析基于这 30 条。时间沿用来源统计口径；评论数、👍 数均为所给快照，不代表维护者确认或修复承诺。

## 2. 社区热点 Issues

以下按潜在影响和开发工作流相关性筛选，而非仅按评论数排序。**10 条目前均为 OPEN。**

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| **[沙箱清理疑似删除活跃 X11 Socket · #120989](https://github.com/anthropics/claude-code/issues/120989)** | 报告称沙箱退出时删除 `/tmp/.X11-unix/X0`，导致系统中新启动的 X11 客户端失败。潜在影响超出 Claude Code 本身，Linux 图形环境用户应优先关注。 | 0 评论、0 👍；提供了具体系统与版本信息，影响范围待核实。 |
| **[Linux 会话永久冻结 · #120982](https://github.com/anthropics/claude-code/issues/120982)** | 用户报告 2.1.358 主线程停在 futex 等待、CPU 为 0%、子进程未回收且忽略 SIGTERM。若复现，将直接影响长任务可靠性和故障恢复。 | 0 评论、0 👍；报告注明由 AI 生成，诊断结论仍需验证。 |
| **[Hooks 目录限制疑似被绕过 · #120973](https://github.com/anthropics/claude-code/issues/120973)** | 标题指向通过重命名、拆分受限制目录规避 Hooks 的行为。关系到自动化执行中的访问边界，但提供的摘要不足以确认具体机制。 | 0 评论、0 👍；暂无可据以确认问题的讨论信息。 |
| **[WSL 重启后恢复会话产生副本 · #120943](https://github.com/anthropics/claude-code/issues/120943)** | 报告称异常退出遗留的会话文件，在 PID 命名空间变化后影响 `claude --bg --resume`。涉及后台任务恢复和会话身份一致性。 | 1 评论、0 👍，带有 `has repro` 标签，值得跟踪复现与修复进展。 |
| **[Claude 自发 Escape 触发紧急停止 · #120967](https://github.com/anthropics/claude-code/issues/120967)** | macOS Computer Use 用户报告：`computer_batch` 发出的 Escape 被当作用户紧急停止，直接终止会话。关键在于区分 Agent 输入与人工中止信号。 | 2 评论、0 👍，为所展示样本中评论最多的条目之一。 |
| **[GitHub 显示已连接但项目会话返回 403 · #120987](https://github.com/anthropics/claude-code/issues/120987)** | 连接页面状态与项目内实际访问结果不一致，可能阻断仓库工作流，也暴露出授权状态诊断不够清晰的问题。 | 0 评论、0 👍；不能仅凭 403 判断具体根因。 |
| **[Remote Control 重命名、删除未同步到手机 · #120970](https://github.com/anthropics/claude-code/issues/120970)** | Windows 终端上的会话变更未反映到 iPhone 会话列表，影响跨端辨认和清理会话。 | 1 评论、0 👍；反馈覆盖重命名与删除两类操作。 |
| **[VS Code 快速打开截断会话标题 · #120985](https://github.com/anthropics/claude-code/issues/120985)** | `workbench.action.quickOpen` 中的 Claude 会话标题显示不完整，可能增加多会话场景下的识别成本。 | 2 评论、0 👍，与 #120967 并列所展示样本评论数最高。 |
| **[语音统一调度会话与 Agent · #120986](https://github.com/anthropics/claude-code/issues/120986)** | 希望从主语音会话启动、协调多个并行 Agent，减少任务串行等待，体现语音从输入方式向任务调度入口发展的需求。 | 0 评论、1 👍；是所展示 30 条中唯一获得 👍 的条目，但样本仍小。 |
| **[支持事件等待与明确状态的长项目执行 · #120965](https://github.com/anthropics/claude-code/issues/120965)** | 希望任务能等待外部事件，并始终说明当前状态及原因。对长期运行 Agent 而言，可观察性与持续执行能力同样重要。 | 0 评论、0 👍；属于值得持续观察的工作流需求。 |

## 3. 重要 PR 进展

**过去 24 小时内更新的 PR 为 0 条，因此本期无可列出的重要 PR，也无对应实现或修复进展可确认。**  
追踪入口：[GitHub Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 4. 功能需求趋势

### ① 多 Agent 从“并行执行”走向“可控编排”
用户不仅希望启动更多 Agent，也希望管理任务层级、等待条件和能力范围：
- 语音统一调度：[ #120986](https://github.com/anthropics/claude-code/issues/120986)
- 长任务事件等待与状态解释：[ #120965](https://github.com/anthropics/claude-code/issues/120965)
- 子 Agent 技能白名单：[ #120964](https://github.com/anthropics/claude-code/issues/120964)
- 项目线程内增加子线程：[ #120983](https://github.com/anthropics/claude-code/issues/120983)

### ② 语音交互需要更低摩擦和更强适应性
反馈同时覆盖授权流程、识别质量与编辑能力，并非单一语音准确率问题：
- 语音指令后仍需点击确认：[ #120977](https://github.com/anthropics/claude-code/issues/120977)
- 多语言切换混淆：[ #120976](https://github.com/anthropics/claude-code/issues/120976)
- 非母语英语口音识别：[ #120975](https://github.com/anthropics/claude-code/issues/120975)
- 边说边编辑、输入：[ #120974](https://github.com/anthropics/claude-code/issues/120974)

### ③ 会话生命周期管理成为跨端协作基础
需求涉及避免重复恢复、明确会话归属，以及减少环境选择的重复操作：
- 已运行会话恢复时提示接管或分叉：[ #120978](https://github.com/anthropics/claude-code/issues/120978)
- 桌面端默认使用已保存的 WSL 环境：[ #120990](https://github.com/anthropics/claude-code/issues/120990)
- 电脑与手机会话列表同步：[ #120970](https://github.com/anthropics/claude-code/issues/120970)

### ④ 权限需求趋向细粒度、限时与显式授权
社区希望在保留控制边界的同时，让云端工作流更灵活：
- 权限及网络访问授权有效期：[ #120981](https://github.com/anthropics/claude-code/issues/120981)
- 经批准访问自己的私有项目：[ #120972](https://github.com/anthropics/claude-code/issues/120972)
- 云会话使用关联 Console 组织的 API Key：[ #120966](https://github.com/anthropics/claude-code/issues/120966)

### ⑤ 长任务需要预算与执行环境可见性
用户希望 Agent 能感知配额，也希望明确知道操作发生在哪里：
- 读取套餐用量并据此暂停或报告：[ #120969](https://github.com/anthropics/claude-code/issues/120969)
- 显示 Chrome 所在计算机与浏览器配置：[ #120971](https://github.com/anthropics/claude-code/issues/120971)

## 5. 开发者关注点

- **可靠恢复比启动任务更关键。** Linux 冻结与 WSL 恢复副本问题，都指向长任务中断后的状态管理。建议受影响用户反馈时保留版本、运行环境及复现步骤。参见 [#120982](https://github.com/anthropics/claude-code/issues/120982)、[#120943](https://github.com/anthropics/claude-code/issues/120943)。
- **权限边界既要有效，也要可解释。** Hooks 限制疑似失效与安全分类器误拦截报告反映了两端诉求；目前不能据此判断整体权限机制存在系统性问题。参见 [#120973](https://github.com/anthropics/claude-code/issues/120973)、[#120988](https://github.com/anthropics/claude-code/issues/120988)。
- **跨端状态与真实执行状态需要一致。** 手机会话列表不更新、GitHub 已连接却访问失败，都增加了排障成本。参见 [#120970](https://github.com/anthropics/claude-code/issues/120970)、[#120987](https://github.com/anthropics/claude-code/issues/120987)。
- **性能反馈需要区分本地与网络环节。** 有用户报告小文件上传反复超时、读取截图耗时较长，但现有摘要不足以归因于网络、服务端或本地处理。参见 [#120984](https://github.com/anthropics/claude-code/issues/120984)。

**今日判断：**在这批反馈中，开发者更关注“任务能否稳定、可控、可观察地完成”，而不仅是增加新的交互入口。讨论量尚不足以形成社区共识，后续应重点观察高影响故障的复现结果与维护者回应。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-28｜仓库：[openai/codex](https://github.com/openai/codex)**

> **统计口径**：依据提供的过去 24 小时数据，包含 8 个 Release，以及各 50 条更新的 Issue、PR；具体分析限于已展示的 30 条 Issue 和 20 条 PR。Issue 内容为用户反馈，未经独立验证；PR 标记为 **CLOSED 不等于已合并或已发布**，评论数 `undefined` 不参与热度判断。

## 一、今日速览

今天的社区讨论集中在 **Codex Cloud 工作区无法恢复、未提交文件难以取回**，以及多平台用户报告的**疑似安全检查误报**；其中 [#71248](https://github.com/openai/codex/issues/71248) 以 18 条评论、3 个赞成为展示样本中讨论最多的 Issue。版本侧连续发布 8 个 Alpha，但没有具体变更说明；PR 侧则集中体现了 **TypeScript/Python SDK 的运行控制、工具扩展与可靠性改进**，代表条目见 [#71230](https://github.com/openai/codex/pull/71230)、[#71222](https://github.com/openai/codex/pull/71222)。

## 二、版本发布

过去 24 小时发布了 **8 个 `0.181.0` 系列预发布版本**：

| 版本 | GitHub 链接 |
|---|---|
| `0.181.0-alpha.32` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32) |
| `0.181.0-alpha.31` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.31) |
| `0.181.0-alpha.30` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.30) |
| `0.181.0-alpha.29` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.29) |
| `0.181.0-alpha.28` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.28) |
| `0.181.0-alpha.27` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.27) |
| `0.181.0-alpha.26` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.26) |
| `0.181.0-alpha.25` | [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.25) |

**解读**：版本号显示预发布迭代密集，但提供的说明仅重复版本名称，无法确认具体功能、修复内容，也不能据此判断下述问题已得到解决。

## 三、社区热点 Issues

以下 10 项兼顾讨论热度、工作流影响和问题代表性，**当前均为 OPEN**。

| Issue | 核心问题与重要性 | 社区反应 |
|---|---|---|
| **[#71248：HTTP 502 后无法恢复已有工作区](https://github.com/openai/codex/issues/71248)** | 用户报告 exec-server WebSocket 返回 502，连只读命令也无法执行。直接阻断已有云端任务，是今天最突出的可用性问题。 | **18 评论、3 赞**；展示样本热度最高，另有多条相似报告。 |
| **[#71245：工作区失联，未提交文件缺少离线导出路径](https://github.com/openai/codex/issues/71245)** | 不仅涉及连接中断，还暴露了工作区不可访问时的成果取回难题。用户报告同一工作区的多个 Agent 同时受影响。 | **2 评论、0 赞**；与其他工作区保全诉求相呼应。 |
| **[#71254：四个持久任务反复失去执行器访问](https://github.com/openai/codex/issues/71254)** | 用户报告环境看似运行，但执行器不可达，强调保留原有工作区。凸显状态展示与实际可执行状态可能不一致。 | **2 评论、0 赞**；单个报告涉及四个任务，值得跟踪恢复进展。 |
| **[#71290：个人 Pro 账户启动云任务返回 403](https://github.com/openai/codex/issues/71290)** | 默认和自定义环境均遇授权错误，环境发布或配置也失败。需与 502、执行器离线问题分开排查。 | **1 评论、0 赞**；目前属于单例报告，尚不能推断影响范围。 |
| **[#71288：LLVM/AArch64 调试触发疑似安全误报](https://github.com/openai/codex/issues/71288)** | 用户称常规编译器调试被安全机制中断，涉及 CLI `0.180.0`、WSL2。反映底层开发任务中的检查边界问题。 | **1 评论、0 赞**；与其他安全检查反馈形成同类信号。 |
| **[#71274：金融软件开发遭遇重复安全警告](https://github.com/openai/codex/issues/71274)** | 涉及 CLI、子 Agent 和普通业务开发，说明相关反馈并不局限于系统软件场景。 | **2 评论、0 赞**；是否确属误报仍需具体案例验证。 |
| **[#71250：68k 模拟器开发中断及德语警告布局异常](https://github.com/openai/codex/issues/71250)** | 同时涉及疑似安全误报与本地化界面缺陷，影响任务连续性和警告信息的可读性。 | **3 评论、0 赞**；作者称此前已通过应用内渠道反馈。 |
| **[#71282：Windows 用户质疑实际模型路由](https://github.com/openai/codex/issues/71282)** | 用户声称界面所选模型与实际服务模型不一致。重要性在于模型选择的透明度及可验证性，**该指控尚未获证实**。 | **2 评论、2 赞**；展示样本中点赞数较高，但不能作为路由异常的证据。 |
| **[#71280：短时活动后五小时额度显示消耗 48%](https://github.com/openai/codex/issues/71280)** | 用户报告单次会话活动 8 分 22 秒后出现较高额度消耗。核心问题是计量口径与用户预期的差异，不能直接按时长判断计费错误。 | **2 评论、0 赞**；需要进一步明确计算、刷新和统计范围。 |
| **[#71261：Windows 捆绑运行时安全更新受阻](https://github.com/openai/codex/issues/71261)** | 用户称桌面端运行时实验阻碍捆绑 PowerShell、Python 更新。关系到企业终端的补丁管理和运行时维护。 | **1 评论、0 赞**；热度不高，但安全维护价值较高。 |

## 四、重要 PR 进展

**以下 10 项均标记为 CLOSED；现有数据未提供合并状态、目标版本或上线时间。** 内容按 PR 摘要归纳，不代表功能已可用。

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#71230：TypeScript SDK 支持运行中引导](https://github.com/openai/codex/pull/71230)** | 通过 `onTurnStarted` 获取 `ActiveTurn`，调用 `steer()` 在当前回合提交修正。 | 为交互式 Agent 增加不中断当前回合的纠偏入口。 |
| **[#71229：TypeScript SDK 线程级指令](https://github.com/openai/codex/pull/71229)** | 为 `startThread()` 增加可选配置，包括 `developerInstructions`。 | 将固定格式或行为要求限定在线程内，避免影响其他会话。 |
| **[#71227：线程标签与确认删除](https://github.com/openai/codex/pull/71227)** | 增加客户端内存中的线程标签，以及需显式确认的永久删除接口。 | 改善线程组织和生命周期管理；标签并非持久化共享存储。 |
| **[#71222：Python 流式失败显式抛错](https://github.com/openai/codex/pull/71222)** | 同步、异步 `stream_text()` 在回合失败时抛出 `TurnFailedError`。 | 避免将中途失败的部分输出误判为完整答案。 |
| **[#71221：Python 工具共享读写锁](https://github.com/openai/codex/pull/71221)** | 通过 `lock.read(fn)`、`lock.write(fn)` 协调工具对共享数据的访问。 | 支持并发读取与互斥更新，改善有状态工具的并发安全性。 |
| **[#71220：Python 隔离工具任务](https://github.com/openai/codex/pull/71220)** | 新增 `isolated_tools.run()`、`run_async()`，将任务限制在调用方提供的函数范围内。 | 便于构建工具范围明确、行为更可控的专用任务。 |
| **[#71218：Python 回合中切换模型](https://github.com/openai/codex/pull/71218)** | 为回合句柄增加实验性 `set_model(model)`。 | 探索不中断当前回合的模型切换，支持更灵活的任务编排。 |
| **[#71217：修复 TypeScript 重试后的最终答案选择](https://github.com/openai/codex/pull/71217)** | 修复重试后旧答案可能优先于新答案返回的问题。 | 提升重试场景的结果一致性，减少返回过期内容的风险。 |
| **[#71140：Python SDK 暴露 MCP 服务状态](https://github.com/openai/codex/pull/71140)** | 新增 `mcp_server_status()`；发现过程可能启动服务并获取工具目录，但不调用工具或请求模型响应。 | 便于任务启动前检查 MCP 配置与服务状态。 |
| **[#71139：Python 函数作为线程级工具](https://github.com/openai/codex/pull/71139)** | 将宿主应用的 Python 函数暴露给特定线程调用。 | 降低接入内部查询、业务数据和应用能力的成本。 |

## 五、功能需求趋势

以下趋势来自**已展示 Issue 样本**，不代表全部 50 条 Issue 的完整分布。

1. **云端工作区恢复与数据保全优先级最高**  
   用户诉求已从“重新连接”扩展到“恢复原环境、保留未提交文件、提供离线导出”。代表：[工作区导出缺口 #71245](https://github.com/openai/codex/issues/71245)、[未提交变更无法访问 #71253](https://github.com/openai/codex/issues/71253)。

2. **安全检查需要更准确、可解释的反馈机制**  
   展示样本中有 **8 条带 `safety-check` 标签的 Issue**，覆盖 CLI、桌面端及多个操作系统。共同诉求是减少正常开发中断，并清楚解释触发原因与反馈路径。代表：[#71288](https://github.com/openai/codex/issues/71288)、[#71249](https://github.com/openai/codex/issues/71249)。

3. **模型选择、额度与限流需要更透明**  
   用户关心实际使用的模型、额度消耗口径，以及限流后何时重试。代表：[模型路由质疑 #71282](https://github.com/openai/codex/issues/71282)、[额度显示 #71280](https://github.com/openai/codex/issues/71280)、[缺少重试时间 #71258](https://github.com/openai/codex/issues/71258)。

4. **桌面端集成更重视稳定性与可维护性**  
   关注点包括 Computer Use 与 iPhone Mirroring 的协同、Windows 捆绑运行时更新，而非单纯增加入口。代表：[#71267](https://github.com/openai/codex/issues/71267)、[#71261](https://github.com/openai/codex/issues/71261)。

5. **会话管理需要清晰的删除语义**  
   用户希望明确区分归档与删除，拥有更直接的历史会话清理能力。代表：[只有归档按钮、无法删除聊天 #71246](https://github.com/openai/codex/issues/71246)。

## 六、开发者关注点

- **先保障成果可取回，再谈任务恢复。** 云端工作区失联最严重的影响是无法访问已有变更；恢复路径、导出能力与数据保全承诺值得优先关注。[#71245](https://github.com/openai/codex/issues/71245)
- **环境状态必须反映真实可用性。** “运行中”却无法查询执行器能力，会让用户难以判断是等待、重试还是联系支持。[#71273](https://github.com/openai/codex/issues/71273)
- **错误需要可操作的信息。** 限流缺少重试时间、警告持续阻断会话，都增加排障成本。[#71258](https://github.com/openai/codex/issues/71258)、[#71249](https://github.com/openai/codex/issues/71249)
- **SDK 集成应重点测试失败与重试路径。** 本轮 PR 涉及流式失败、重试答案选择等容易导致“表面成功、结果不完整”的边界场景。[#71222](https://github.com/openai/codex/pull/71222)、[#71217](https://github.com/openai/codex/pull/71217)
- **升级决策仍需核验实际发布状态。** Alpha 说明缺乏细节，PR 又仅标记关闭；生产接入前应核对合并记录、包版本与接口文档，而非直接假定能力已经上线。[Release 示例](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)、[PR 示例](https://github.com/openai/codex/pull/71230)

**今日判断：社区最迫切的需求是可靠恢复、明确反馈和可控执行；SDK 则呈现向更细粒度 Agent 编排能力演进的方向。**

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：2026-12-28** · 仓库：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

## 1. 今日速览

今日社区动态以**配置文件完整性、上下文处理正确性和工具权限约束**为主，`.env` 重写、配置软链接失效、长文本 Token 估算异常等问题均已有对应修复 PR。多语言体验也是重点，涉及 CJK 长文本估算、阿拉伯语与乌尔都语终端显示，以及自定义命令的多行参数保真。

过去 24 小时无新 Release；所列 10 个 PR 均为 **OPEN**，相关修复尚不能视为已合并或发布。

## 2. 社区热点 Issues

> 本次数据仅提供 **8 条 Issue**，以下全部列出，不补造条目。它们均处于 `OPEN / status/need-triage`；评论量为 1–3 条，👍 均为 0，尚未形成高热度讨论。排序主要依据潜在影响，而非互动数量。

| Issue | 问题与重要性 | 社区反应与进展 |
|---|---|---|
| [#31085：扩展配置可能破坏项目 `.env`](https://github.com/google-gemini/gemini-cli/issues/31085) | 执行工作区级扩展配置时会重写项目 `.env`，需要引号保护的值可能发生变化。直接影响项目配置完整性，值得优先关注。 | 1 条评论；已有对应修复 PR #31102。 |
| [#31092：聊天压缩输出文件跨会话覆盖](https://github.com/google-gemini/gemini-cli/issues/31092) | 压缩后供模型回读的完整工具输出使用可能冲突的文件名，不同会话可能覆盖彼此内容，影响上下文可信度与任务恢复。 | 1 条评论；已有对应修复 PR #31098。 |
| [#31097：超长非 ASCII 文本 Token 估算骤降](https://github.com/google-gemini/gemini-cli/issues/31097) | 据报告，CJK 文本从 100,000 增至 100,001 字符时，估算值由 150,000 降至约 25,000 Token。阈值处的不连续可能干扰上下文预算判断。 | 1 条评论；已有对应修复 PR #31099。 |
| [#31086：保存配置会替换 `settings.json` 软链接](https://github.com/google-gemini/gemini-cli/issues/31086) | 报告称自 0.63.0 起，保存设置会把软链接替换为普通文件，使 dotfiles 仓库中的配置副本不再同步。 | 3 条评论，并列本批次最高；已有修复 PR #31089。 |
| [#31091：循环检测漏判数字、大写字母或标点重复输出](https://github.com/google-gemini/gemini-cli/issues/31091) | 报告指出正则字符类中的 `-` 未转义，被解析为范围，导致部分重复输出未被正确识别。涉及代理执行的稳定性与无效消耗控制。 | 3 条评论，并列最高；本批次未见对应 PR。 |
| [#31094：自定义斜杠命令压平多行参数](https://github.com/google-gemini/gemini-cli/issues/31094) | `{{args}}` 替换前丢失换行和缩进，粘贴代码在进入模型前就已改变，尤其影响 Python 等缩进敏感语言的审查。 | 1 条评论；已有对应修复 PR #31095。 |
| [#31100：扩展目录条目元数据为空](https://github.com/google-gemini/gemini-cli/issues/31100) | `voygr-tech/local-business-leads` 的名称、版本和描述为空，影响扩展发现与版本辨识；报告称异常自 12 月 16 日起存在。 | 2 条评论；12 月 28 日仍有更新，本批次未见修复 PR。 |
| [#31101：Terminal transcript](https://github.com/google-gemini/gemini-cli/issues/31101) | 当前摘要主要是 Termux 欢迎信息，缺少明确错误、预期行为与复现步骤，暂无法判断是否属于兼容性问题。 | 1 条评论；需要补充诊断信息，不能据此认定存在 Termux 缺陷。 |

## 3. 重要 PR 进展

> 以下 10 个 PR **全部尚未合并**。摘要描述的是拟议改动，不代表功能已经可用。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#31102：保留已有 `.env` 内容](https://github.com/google-gemini/gemini-cli/pull/31102) | 修复更新扩展设置时重写 `.env` 的问题，保留无关配置、注释、空行，以及含引号、反斜杠或 `#` 的值。 | 降低扩展配置操作误改项目环境变量的风险，对应 #31085。 |
| [#31098：按会话隔离压缩输出文件](https://github.com/google-gemini/gemini-cli/pull/31098) | 调整聊天压缩所保存的工具输出文件标识，处理跨会话及恢复会话时的覆盖问题。 | 提升长任务、多会话并行和恢复执行时的上下文可靠性，对应 #31092。 |
| [#31099：保留大文本的非 ASCII 权重](https://github.com/google-gemini/gemini-cli/pull/31099) | 修复超过 100,000 字符后走简化估算路径、丢失非 ASCII 权重的问题。 | 改善中文等长文本输入的 Token 预算估算，对应 #31097。 |
| [#31095：保留自定义命令参数中的空白](https://github.com/google-gemini/gemini-cli/pull/31095) | 在用户、工作区和扩展文件命令中保留换行、缩进、制表符与连续空格。 | 确保代码等结构化输入在 `{{args}}` 替换时不失真，对应 #31094。 |
| [#31089：保存设置时保留软链接](https://github.com/google-gemini/gemini-cli/pull/31089) | 写入前解析软链接目标，将更新写入目标文件而非替换链接。 | 恢复 dotfiles 管理工作流的配置一致性，对应 #31086。 |
| [#31090：检查沙箱 `__write` 的目标路径](https://github.com/google-gemini/gemini-cli/pull/31090) | 为虚拟写入命令补充路径检查，避免仅凭命令名将其判定为安全。 | 加强沙箱命令分类与路径约束的一致性；仍带 `status/need-issue` 标签。 |
| [#31084：让 `tools.exclude` 正确处理命令参数](https://github.com/google-gemini/gemini-cli/pull/31084) | 修复旧式 `toolName(args)` 配置被错误映射、导致排除规则不匹配的问题。 | 使文档描述的命令级禁用规则真正生效，涉及工具权限策略的可预期性。 |
| [#31088：拒绝非有限数值配置](https://github.com/google-gemini/gemini-cli/pull/31088) | 收紧 A2A Server 配置校验，拒绝 `Infinity`、`-Infinity` 等非有限数值。 | 增强配置输入边界校验；仍带 `status/need-issue` 标签。 |
| [#31087：修复阿拉伯语和乌尔都语换行阅读顺序](https://github.com/google-gemini/gemini-cli/pull/31087) | 处理终端中字符断连、混合英文片段位置错误，以及长列表换行显示问题。 | 改善从右向左语言与代码、命令混排时的可读性。 |
| [#31103：批量更新 66 项 npm 依赖](https://github.com/google-gemini/gemini-cli/pull/31103) | Dependabot 提交根目录依赖组更新，涉及 `simple-git`、MCP SDK 等依赖。 | 标记为 `size/xl`，需重点观察兼容性与回归测试；当前摘要不足以逐项判断变更影响。 |

## 4. 功能需求趋势

本批 Issue 以缺陷报告为主，反映的是**可靠性需求**，而非新功能投票：

- **配置写入应尽量无损**：`.env` 内容、引用规则和软链接都属于用户工作流的一部分，保存单项设置不应改变其他内容。参考 [#31085](https://github.com/google-gemini/gemini-cli/issues/31085)、[#31086](https://github.com/google-gemini/gemini-cli/issues/31086)。
- **长会话需要更可信的上下文管理**：Token 估算、压缩输出留存与循环检测共同影响长任务的稳定执行。参考 [#31097](https://github.com/google-gemini/gemini-cli/issues/31097)、[#31092](https://github.com/google-gemini/gemini-cli/issues/31092)、[#31091](https://github.com/google-gemini/gemini-cli/issues/31091)。
- **结构化输入必须原样传递**：代码的换行与缩进不是显示细节，而是语义的一部分，自定义命令需要保证参数保真。参考 [#31094](https://github.com/google-gemini/gemini-cli/issues/31094)。
- **扩展生态需要可靠的元数据展示**：名称、版本和描述缺失会直接影响扩展发现与维护判断。参考 [#31100](https://github.com/google-gemini/gemini-cli/issues/31100)。

本批数据未体现出 IDE 集成或新模型支持方面的集中需求，不宜据此推断相关方向的热度。

## 5. 开发者关注点

1. **防止“操作成功、内容已变”的静默问题**：配置值被截断、软链接被替换、工具输出被覆盖，比显式报错更难发现。优先关注 [#31102](https://github.com/google-gemini/gemini-cli/pull/31102)、[#31089](https://github.com/google-gemini/gemini-cli/pull/31089)、[#31098](https://github.com/google-gemini/gemini-cli/pull/31098)。
2. **关注阈值与恢复场景的回归测试**：100,000 字符边界、跨进程计数器和会话恢复都暴露出正常流程之外的正确性问题。参考 [#31099](https://github.com/google-gemini/gemini-cli/pull/31099)、[#31098](https://github.com/google-gemini/gemini-cli/pull/31098)。
3. **验证权限配置是否真正生效**：沙箱路径检查与带参数的工具排除规则，都需要从配置解析到执行判定的端到端验证。参考 [#31090](https://github.com/google-gemini/gemini-cli/pull/31090)、[#31084](https://github.com/google-gemini/gemini-cli/pull/31084)。
4. **多语言测试应覆盖完整链路**：不仅要测试模型输出，还应覆盖长文本估算、输入空白保留和终端双向排版。参考 [#31099](https://github.com/google-gemini/gemini-cli/pull/31099)、[#31095](https://github.com/google-gemini/gemini-cli/pull/31095)、[#31087](https://github.com/google-gemini/gemini-cli/pull/31087)。

**近期建议：**使用工作区扩展配置前备份 `.env`；依赖 dotfiles 软链接或并行长会话的开发者，应重点跟踪对应 PR 的合并与发布状态，不要将“已有修复提案”视为“当前版本已修复”。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-28**  
**仓库：**[github/copilot-cli](https://github.com/github/copilot-cli)

> 本日报基于所提供的过去 24 小时数据：1 条更新的 Issue、0 条 PR，无新版本发布。样本有限，以下仅分析已提供内容，不补足至 10 条，也不据此推断全社区热度。

## 1. 今日速览

今日唯一值得关注的反馈涉及 **Copilot 桌面应用的插件 MCP 服务恢复问题**：聊天因闲置卸载后恢复时，插件 hooks 仍执行，但本地 stdio MCP 服务有时未重新启动，导致工具列表为空。目前该 Issue 处于开放、待分诊状态，暂无评论或点赞；数据窗口内无新版本及 PR 更新。[查看 Issue #5863](https://github.com/github/copilot-cli/issues/5863)

## 2. 社区热点 Issues

### [#5863：闲置聊天恢复后，插件 stdio MCP 服务偶发未启动](https://github.com/github/copilot-cli/issues/5863)

- **状态与反馈：** OPEN，带有 `triage` 标签；作者 qiragu；创建、更新日期均为 2026-12-27；0 条评论、0 个 👍。
- **问题表现：** 据报告，Copilot 桌面应用中的聊天在因闲置卸载后恢复时，插件 hooks 正常运行，但本地 stdio MCP 服务有时没有重新启动，工具列表为空。
- **为什么重要：** 这可能使依赖插件工具的工作流在恢复会话后不可用。“hooks 执行、工具缺失”的状态不一致，也会增加定位问题的难度。
- **社区反应：** 暂无公开讨论或支持票，尚不能判断影响范围与复现频率；所提供数据中也没有修复进展。

## 3. 重要 PR 进展

所提供的数据中，过去 24 小时**没有更新的 PR**，暂无可报告的功能或修复进展。这不代表仓库没有进行中的开发工作。[查看仓库 PR 列表](https://github.com/github/copilot-cli/pulls)

## 4. 功能需求趋势

当前仅有一条缺陷报告，**不足以识别全社区趋势或需求排名**。该反馈体现出的关注方向主要是：

| 方向 | 具体信号 | 来源 |
|---|---|---|
| MCP 服务生命周期管理 | 聊天恢复时，需要可靠地重新启动插件所需的本地服务 | [#5863](https://github.com/github/copilot-cli/issues/5863) |
| 会话恢复完整性 | 恢复不应只触发 hooks，还应恢复可用的插件工具 | [#5863](https://github.com/github/copilot-cli/issues/5863) |
| 插件状态可观测性 | hooks 正常但工具列表为空，提示需要更清晰地区分插件已加载、服务已启动与工具已就绪等状态；这是分析推导，并非明确提出的功能请求 | [#5863](https://github.com/github/copilot-cli/issues/5863) |

## 5. 开发者关注点

- **恢复后的工具可用性：** 闲置卸载后的会话恢复可能造成工具缺失，影响依赖 MCP 的任务连续性。[#5863](https://github.com/github/copilot-cli/issues/5863)
- **间歇性故障的排查成本：** 报告描述为“有时发生”，且 hooks 仍正常执行，不能仅凭 hooks 判断插件工具链已完整恢复。[#5863](https://github.com/github/copilot-cli/issues/5863)
- **后续值得跟踪的信息：** 受影响版本、稳定复现步骤、服务启动日志，以及维护者是否确认问题。这些信息尚未出现在所提供数据中。[#5863](https://github.com/github/copilot-cli/issues/5863)

**今日结论：** 优先关注 MCP 插件在会话恢复场景下的可靠性；目前仍是单条待分诊反馈，不宜将其视为已确认的普遍性故障。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-28

## 今日速览

过去 24 小时无新版本发布，社区讨论主要集中在 **V2 稳定性、工具调用可靠性和桌面端体验**。OpenChamber 更新后的空闲连接故障是所列 Issue 中评论最多的话题；与此同时，社区提交了针对大文件删除内存开销、MCP 重连、上下文压缩图片保留等问题的修复 PR。插件开发者则开始更明确地要求稳定 Hook 契约、工具目录查询及会话级权限控制。

> **统计口径：**以下基于提供的 Issue、PR 摘要及状态快照，非全部讨论记录。`CLOSED` 不等于已修复或已合并；PR 评论字段缺失，不据此判断讨论热度。`repro-simulated` 仅表示带有模拟复现标签，不视为真实环境验证。

## 社区热点 Issues

### 1. OpenChamber 更新后空闲连接中断
**[主帖 #76735](https://github.com/anomalyco/opencode/issues/76735)｜OPEN｜3 条评论**

用户报告 OpenChamber 2.12.1 搭配内置 OpenCode 2.6.7，在空闲后出现 `upstream-reset UND_ERR_SOCKET`，重试仍失败，重启只能暂时缓解，直接影响持续会话可用性。

**社区反应：**同一作者还提交了 [#76652](https://github.com/anomalyco/opencode/issues/76652)（7 条评论，已关闭）和 [#76741](https://github.com/anomalyco/opencode/issues/76741)（1 条评论，已关闭）。这是所列数据中讨论最集中的问题，但不能将多个帖子视为多个独立用户验证，根因也尚未确定。

### 2. 远程配对警告文案被质疑容易误导
**[#76693](https://github.com/anomalyco/opencode/issues/76693)｜OPEN｜5 条评论**

讨论针对 `opencode pair --remote` 的互联网暴露提示，以及其中对端到端加密、服务器密码的说明。其重要性在于：远程访问提示需要让用户准确理解连接方式和访问边界。

**社区反应：**评论数在所列 Issue 中并列第二；当前标记为功能需求，摘要未显示已达成修改结论。

### 3. Windows 韩文输入显示间距异常
**[#76649](https://github.com/anomalyco/opencode/issues/76649)｜CLOSED｜5 条评论**

主提示框中的韩文出现不均匀间距，报告将问题指向内置字体缺少韩文字形后的字体回退表现。该问题直接影响非英语用户最核心的输入体验。

**社区反应：**讨论较活跃，Issue 已关闭，但提供的数据不足以确认修复方式或发布版本。

### 4. 删除二进制或大文件生成超大 Diff
**[#76715](https://github.com/anomalyco/opencode/issues/76715)｜OPEN｜2 条评论｜模拟复现标签**

报告称 patch 工具将待删除文件完整按文本读取，造成过大删除 Diff、内存占用和工具元数据膨胀。这不仅影响性能，也可能降低审批界面的可读性。

**社区反应：**已有两个开放修复方案：[PR #76717](https://github.com/anomalyco/opencode/pull/76717) 与 [PR #76716](https://github.com/anomalyco/opencode/pull/76716)。

### 5. 插件命令覆盖配置文件软链接
**[#76703](https://github.com/anomalyco/opencode/issues/76703)｜OPEN｜2 条评论｜已复现**

`plugin add/remove` 会将软链接形式的 `opencode.json` 替换为普通文件，原目标文件没有同步更新。对使用 dotfiles 仓库管理配置的开发者而言，这会破坏既有配置工作流。

**社区反应：**已标记 `reproduced`；报告还指出 `mcp add --global` 能保留软链接，暴露出不同命令间的行为不一致。

### 6. Promise SSE 客户端未正确上抛流失败
**[#76700](https://github.com/anomalyco/opencode/issues/76700)｜OPEN｜2 条评论｜模拟复现标签**

生成的 Promise SSE 客户端被报告忽略 `event:` 行，将保留的失败事件当作普通数据返回后正常结束。对 SDK 集成方而言，这可能导致错误未被感知，影响重试、告警和任务状态判断。

**社区反应：**已有模拟复现标签；所列 PR 中未见直接对应修复。

### 7. Windows 搜索截断存在额外进程清理开销
**[#76691](https://github.com/anomalyco/opencode/issues/76691)｜OPEN｜2 条评论**

报告称 `grep/glob` 提前截断结果后，进程清理可能触发 `cmd /c taskkill /T /F`，额外增加约 **400–600 ms** 延迟。对于频繁搜索代码的代理任务，这类固定开销可能累积放大。

**社区反应：**报告给出了具体调用链，但摘要未显示独立复现确认。

### 8. Git 子模块扫描拖慢快照捕获
**[#76690](https://github.com/anomalyco/opencode/issues/76690)｜OPEN｜2 条评论｜模拟复现标签**

快照捕获被报告会扫描子模块工作树，并因脏子模块状态使缓存失效；报告中的性能差距为 **4–5 倍**。该问题尤其值得大型、多仓库和子模块项目关注。

**社区反应：**已有模拟复现标签，尚无所列对应 PR。

### 9. 繁体中文缺少大量界面翻译
**[#76668](https://github.com/anomalyco/opencode/issues/76668)｜OPEN｜2 条评论｜已复现**

报告指出繁体中文相较 Rune 英文词典缺少 **216 个条目**，包括发送提示、插入换行等快捷键标签，导致部分界面回退为英文。

**社区反应：**已标记真实复现，问题范围明确，适合通过词典补齐和自动化完整性检查推进。

### 10. 插件开发者要求稳定工具 Hook 契约
**[#76750](https://github.com/anomalyco/opencode/issues/76750)｜OPEN｜1 条评论**

请求公开并稳定 `execute.before` / `execute.after` 的载荷结构，同时提供有效工具目录的只读查询能力。这关系到插件能否可靠实现审计、策略控制和工具编排。

**社区反应：**目前讨论量较少；同一作者还提出了会话级工具过滤与权限执行需求 [#76749](https://github.com/anomalyco/opencode/issues/76749)，后者已关闭，关闭原因未提供。

## 重要 PR 进展

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| **[ #76747：MCP 重连后重试可重复工具调用](https://github.com/anomalyco/opencode/pull/76747)** | OPEN | 处理 Streamable HTTP MCP 会话过期、并行调用因重连中断的问题，目标是恢复可重复执行的调用，而非无条件重试全部工具。 |
| **[ #76717：限制 patch 删除预览大小](https://github.com/anomalyco/opencode/pull/76717)** | OPEN | 使用有界读取，每次 patch 最多预览 1 MiB 删除文本；二进制或超大内容改为展示文件大小，降低内存和元数据开销。 |
| **[ #76728：压缩上下文时保留工具结果图片](https://github.com/anomalyco/opencode/pull/76728)** | OPEN | 修复近期上下文转为文本时工具结果图片丢失的问题，有助于保持长会话中的视觉信息连续性。 |
| **[ #76721：Node.js 下遵循代理环境变量](https://github.com/anomalyco/opencode/pull/76721)** | OPEN | 针对默认 `fetch` 未按预期使用 `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY` 的场景，改善企业网络和代理环境兼容性。 |
| **[ #76740：本地拒绝无音频数据的 WAV](https://github.com/anomalyco/opencode/pull/76740)** | OPEN | 在 `read` 阶段识别只有文件头、没有音频帧的 WAV，避免工具先报告成功、随后模型请求失败。由机器人账号提交。 |
| **[ #76714：列出 MCP 服务前等待插件就绪](https://github.com/anomalyco/opencode/pull/76714)** | OPEN | 避免插件尚未加载时，`mcp list` 错误显示没有已配置服务器，并涉及 `mcp logout` 的相关行为。 |
| **[ #76718：兼容对象形式的 reasoning 增量](https://github.com/anomalyco/opencode/pull/76718)** | OPEN | 接受部分 OpenAI 兼容提供商返回的 `{ content, encrypted_content, summary }` 结构，改善流式响应解析兼容性。 |
| **[ #76746：TUI 的 @ 补全加入模型提及](https://github.com/anomalyco/opencode/pull/76746)** | OPEN；作者称为草案 | 为终端端加入与桌面端对应的模型提及能力；尚未获得设计批准，不宜视为已确定路线。 |
| **[ #76748：拒绝非法会话 ID](https://github.com/anomalyco/opencode/pull/76748)** | CLOSED | 收紧 `Session.ID` 校验，针对原先仅检查 `ses` 前缀、可能接受含换行异常 ID 的问题。是否合并需另行确认。 |
| **[ #76744：对齐 TS 与 Rust AI 流行为](https://github.com/anomalyco/opencode/pull/76744)** | CLOSED | 修复两套实现中的流事件顺序、原始 usage 和错误路由等四处解析差异，提升跨语言行为一致性。是否合并需另行确认。 |

## 功能需求趋势

### 1. 插件扩展从“可用”转向“契约稳定、权限可控”
稳定 Hook 载荷、查询有效工具目录、按会话限制工具集合，说明插件开发者需要更可靠的扩展接口和权限边界，而不只是新增回调入口。  
关联：[Hook 契约 #76750](https://github.com/anomalyco/opencode/issues/76750)、[工具过滤与权限 #76749](https://github.com/anomalyco/opencode/issues/76749)。

### 2. 桌面与 TUI 的代码阅读体验仍有明显补齐空间
需求覆盖 Verilog/SystemVerilog 高亮、桌面 Shell 命令高亮、翻页保留一行上下文，重点是让长会话和工具输出更易阅读。  
关联：[语法支持 #76720](https://github.com/anomalyco/opencode/issues/76720)、[Shell 高亮 #76719](https://github.com/anomalyco/opencode/issues/76719)、[翻页上下文 #76711](https://github.com/anomalyco/opencode/issues/76711)。

### 3. 长上下文需求更强调可配置性与资源效率
用户希望自行控制摘要触发时机；与此同时，大文件 Diff、子模块快照和插件事件重复编码等问题表明，长任务的资源开销也受到关注。  
关联：[自定义上下文 #76713](https://github.com/anomalyco/opencode/issues/76713)、[大文件删除 #76715](https://github.com/anomalyco/opencode/issues/76715)、[插件重复编码 #76655](https://github.com/anomalyco/opencode/issues/76655)。

### 4. 远程开发需要更一致的路径与连接行为
远程配对提示、SSH 文件预览和空闲连接恢复共同反映出：跨主机工作流不仅需要能连接，还需要清晰的提示和一致的文件访问行为。  
关联：[远程配对 #76693](https://github.com/anomalyco/opencode/issues/76693)、[SSH 预览 #76739](https://github.com/anomalyco/opencode/issues/76739)、[连接中断 #76735](https://github.com/anomalyco/opencode/issues/76735)。

## 开发者关注点

- **失败应尽早、准确暴露。** 空 WAV 应在本地校验失败，SSE 失败事件应进入错误路径，避免下游误判成功。参见 [#76738](https://github.com/anomalyco/opencode/issues/76738)、[#76700](https://github.com/anomalyco/opencode/issues/76700)。
- **升级不能破坏既有工作流。** 空闲连接回归与配置软链接被替换，都会影响已经稳定运行的环境。参见 [#76735](https://github.com/anomalyco/opencode/issues/76735)、[#76703](https://github.com/anomalyco/opencode/issues/76703)。
- **高频小开销与低频大开销都需治理。** 搜索清理延迟、子模块重复扫描和超大删除 Diff，分别影响交互延迟、任务吞吐和内存稳定性。参见 [#76691](https://github.com/anomalyco/opencode/issues/76691)、[#76690](https://github.com/anomalyco/opencode/issues/76690)、[#76715](https://github.com/anomalyco/opencode/issues/76715)。
- **跨平台细节决定桌面端完成度。** Windows 剪切快捷键、韩文字体回退、繁体中文标签缺失都直接影响日常输入。参见 [#76633](https://github.com/anomalyco/opencode/issues/76633)、[#76649](https://github.com/anomalyco/opencode/issues/76649)、[#76668](https://github.com/anomalyco/opencode/issues/76668)。

**总结：**本期最值得跟踪的是可靠性修复能否进入后续版本，尤其是 MCP 重连、patch 内存边界及网络代理支持；对插件作者而言，Hook 契约与工具权限接口的后续讨论同样关键。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-28

## 今日速览

本期数据包含 **22 条更新的 Issue，均标记为 CLOSED**；过去 24 小时没有新 Release，也没有 PR 更新。讨论主要集中在 **Agent 状态一致性、Pi Roam 长会话性能与插件开发体验**，其中 MCP 工具列表过期、会话加载失败和输入消息丢失尤其值得关注。

> **数据说明**：输入标注的数据源为 `badlogic/pi-mono`，但各 Issue 指向 `earendil-works/pi`，下文按提供的 Issue 归属生成链接。数据未包含关闭原因、评论正文或关联修复，因此 **CLOSED 不代表已修复或已发布**；“社区反应”仅依据评论数及摘要中的贡献意愿判断。

## 社区热点 Issues

### 1. MCP 工具动态更新后，模型可能仍使用旧工具列表
[#13762](https://github.com/earendil-works/pi/issues/13762) · **2 条评论**

- **问题**：MCP 服务发出 `notifications/tools/list_changed` 后，下一次模型请求仍可能携带旧工具列表，导致模型调用已经移除的工具。
- **重要性**：影响动态工具发现与调用的正确性，是 Agent 与 MCP 服务之间的状态同步问题。
- **社区反应**：报告者称已有经过测试的补丁，希望获准提交 PR；当前数据中尚无对应 PR。

### 2. Thinking 签名膨胀导致 Chat 无法加载
[#13757](https://github.com/earendil-works/pi/issues/13757) · **2 条评论**

- **问题**：一次失败响应后，单条助手记录包含 10,647 个 `thinkingSignature` 字段，传输数据超过 **16 MiB** 限制，重新打开 Chat 失败。
- **重要性**：不可见元数据也可能破坏会话可用性，暴露出传输数据裁剪和异常恢复方面的风险。
- **社区反应**：已有讨论，但摘要未提供维护者处理结论。

### 3. 长会话冷启动缓慢，涉及大量归档子 Agent
[#13739](https://github.com/earendil-works/pi/issues/13739) · **2 条评论**

- **问题**：包含 **1,933 个已归档子 Agent** 及大量图片工具结果的会话，打开后长时间停留在加载占位界面，费用信息也迟迟不显示。
- **重要性**：多 Agent 工作流规模扩大后，历史数据加载与成本聚合可能成为体验瓶颈。
- **社区反应**：报告者观察到问题出现在加入子 Agent 费用展示之后，但现有材料不足以确认因果关系。

### 4. Slash command 启动回合后，缓冲输入被拒绝
[#13752](https://github.com/earendil-works/pi/issues/13752) · **2 条评论**

- **问题**：Slash command 通过 `sendUserMessage()` 启动处理后，用户已输入的下一条消息被拒绝，且编辑器与消息队列随后为空。
- **重要性**：存在用户输入丢失风险，也反映出命令扩展与 `steer`、`followUp` 排队语义的衔接问题。
- **社区反应**：报告提供了明确的消息顺序和错误提示，有利于定位竞态条件。

### 5. Compaction 固化旧系统消息，并追加重复更新
[#13758](https://github.com/earendil-works/pi/issues/13758) · **1 条评论**

- **问题**：会话压缩时可能保存过期的 `systemMessage`，随后又立即追加一次会话中途系统更新。
- **重要性**：影响上下文快照的一致性；对于动态变更提示词或工具定义的扩展尤其值得关注。
- **社区反应**：报告已定位到具体调用路径，但未提供修复确认。

### 6. `EPROTO` 连接错误未进入自动重试流程
[#13745](https://github.com/earendil-works/pi/issues/13745) · **1 条评论**

- **问题**：报告称 Bun 环境下部分断连被标记为 TLS 握手失败，而 `EPROTO` 未被瞬态错误分类器覆盖，导致开启重试后回合仍直接结束。
- **重要性**：影响流式模型调用的稳定性，也提示错误分类需要结合运行时行为验证。
- **社区反应**：提供了运行时版本、Provider 和重试配置，复现信息较完整；不能据此认定所有 `EPROTO` 都适合重试。

### 7. 插件项目自身的 `node_modules` 干扰内置契约导入
[#13753](https://github.com/earendil-works/pi/issues/13753) · **1 条评论**

- **问题**：按官方脚手架布局创建的插件仓库，在存在自身 `node_modules` 时，导入部分内置服务契约会遇到构建问题。
- **重要性**：直接影响第三方插件的开发、测试及依赖解析，是生态扩展的基础体验问题。
- **社区反应**：报告明确指出脚手架目录结构和受影响的契约路径，但没有可确认的解决方案。

### 8. Canvas 对中文及非 ASCII 文本处理异常
[#13742](https://github.com/earendil-works/pi/issues/13742) · **2 条评论**

- **问题**：浏览器中的中文显示正常，但 Agent 获取的 Canvas PNG 中，CJK 字符及部分符号显示为方框，同时存在文本框尺寸处理问题。
- **重要性**：这不仅是界面本地化问题，还可能导致 Agent 无法正确理解画布内容。
- **社区反应**：报告区分了浏览器渲染与 Agent 侧渲染，便于缩小排查范围。

### 9. 请求默认使用 OpenAI 推理摘要的 `sequential_cutoff`
[#13747](https://github.com/earendil-works/pi/issues/13747) · **2 条评论**

- **需求**：为 `openai` 与 `openai-codex` 默认启用 `stream_options.reasoning_summary_delivery: "sequential_cutoff"`。
- **重要性**：反映开发者正在关注 Provider 流式参数对端到端延迟的影响，而不只是模型本身的速度。
- **社区反应**：提议者称在有限的成对测试中观察到速度改善；尚不能视为普遍性能结论。

### 10. Claude 面向用户的叙述与推理块需要可区分
[#13761](https://github.com/earendil-works/pi/issues/13761) · **2 条评论**

- **需求**：当工具调用前的用户可见叙述以 `thinking` 块到达时，增加 `narration: true` 标记，同时保持原有类型、签名及 API 回传不变。
- **重要性**：帮助下游应用正确展示内容，减少将用户提示文字误归类为推理内容的情况。
- **社区反应**：提案明确限制了改动范围，但摘要未显示是否被采纳。

## 重要 PR 进展

**本期没有过去 24 小时内更新的 PR，无法列出 10 项真实进展。**

值得后续跟踪的是 [MCP 工具列表同步问题 #13762](https://github.com/earendil-works/pi/issues/13762)：报告者表示已有测试补丁并有提交意愿，但目前不能将其视为已提交、已合并或已发布的修复。

## 功能需求趋势

| 方向 | 需求与信号 | 相关 Issues |
|---|---|---|
| **状态一致性与调用可靠性** | 工具列表刷新、会话压缩、输入排队和网络重试均出现边界问题 | [#13762](https://github.com/earendil-works/pi/issues/13762)、[#13758](https://github.com/earendil-works/pi/issues/13758)、[#13752](https://github.com/earendil-works/pi/issues/13752)、[#13745](https://github.com/earendil-works/pi/issues/13745) |
| **性能与资源管理** | 长会话加载、隐藏元数据体积、重启时复用插件编译产物，以及推理摘要交付延迟 | [#13739](https://github.com/earendil-works/pi/issues/13739)、[#13757](https://github.com/earendil-works/pi/issues/13757)、[#13748](https://github.com/earendil-works/pi/issues/13748)、[#13747](https://github.com/earendil-works/pi/issues/13747) |
| **插件扩展能力与开发体验** | 原生侧边栏分组、显式替换工具卡片、契约导入稳定性，以及 npm 包内文档完整性 | [#13746](https://github.com/earendil-works/pi/issues/13746)、[#13756](https://github.com/earendil-works/pi/issues/13756)、[#13753](https://github.com/earendil-works/pi/issues/13753)、[#13751](https://github.com/earendil-works/pi/issues/13751) |
| **内容展示与交互可控性** | 区分叙述和推理、“Answers only”隐藏实时推理、发送前预览图片，以及原生工具栏视觉调整 | [#13761](https://github.com/earendil-works/pi/issues/13761)、[#13749](https://github.com/earendil-works/pi/issues/13749)、[#13755](https://github.com/earendil-works/pi/issues/13755)、[#13750](https://github.com/earendil-works/pi/issues/13750) |
| **部署、权限与恢复提示** | 私网 HTTP 访问诉求、归档链接恢复入口、OAuth 成功提示时机，以及 Widget 外链沙箱限制说明 | [#13754](https://github.com/earendil-works/pi/issues/13754)、[#13744](https://github.com/earendil-works/pi/issues/13744)、[#13740](https://github.com/earendil-works/pi/issues/13740)、[#13759](https://github.com/earendil-works/pi/issues/13759) |
| **国际化与多语言可用性** | 既包括新增俄语翻译，也包括让 Agent 正确读取中文画布 | [#13741](https://github.com/earendil-works/pi/issues/13741)、[#13742](https://github.com/earendil-works/pi/issues/13742) |

## 开发者关注点

- **优先确保消息和状态不丢、不旧、不重复。** 输入丢失、旧工具调用和重复系统更新，比新增界面功能更直接影响 Agent 工作流可信度。关联：[输入队列](https://github.com/earendil-works/pi/issues/13752)、[MCP 同步](https://github.com/earendil-works/pi/issues/13762)、[会话压缩](https://github.com/earendil-works/pi/issues/13758)。
- **大规模会话需要控制加载成本和传输体积。** 归档子 Agent 与不可见签名仍可能影响当前会话可用性，值得重点验证懒加载、数据裁剪及异常恢复能力。关联：[冷启动性能](https://github.com/earendil-works/pi/issues/13739)、[传输超限](https://github.com/earendil-works/pi/issues/13757)。
- **插件生态需要端到端一致的开发路径。** 从脚手架、包内文档到契约解析和 UI 扩展，任何环节不一致都会增加接入成本。关联：[契约导入](https://github.com/earendil-works/pi/issues/13753)、[缺失文档](https://github.com/earendil-works/pi/issues/13751)、[工具卡片替换](https://github.com/earendil-works/pi/issues/13756)。
- **界面提示应准确表达实际状态和能力边界。** OAuth 尚未完成就显示成功、归档链接仅显示不可用、Widget 生成无法打开的外链，都会增加误判与排障成本。关联：[OAuth 提示](https://github.com/earendil-works/pi/issues/13740)、[归档恢复](https://github.com/earendil-works/pi/issues/13744)、[Widget 外链](https://github.com/earendil-works/pi/issues/13759)。

**总体判断：** 本期反馈更偏向既有能力的可靠性与产品化完善，而非新模型或新 IDE 集成。由于所有 Issue 均已关闭但缺少处理结论，后续应重点核对关闭原因、关联提交和发布说明，避免把状态变化误读为问题解决。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-28｜仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 基于所提供的过去 24 小时数据整理：28 条更新 Issues、50 条更新 PR（仅展示其中 20 条）。PR 评论数缺失，无法据此判断讨论热度；下文的 **CLOSED 不等于已合并或已发布**。

## 1. 今日速览

Managed Agent 是本期开发主线：动态模型目录、Session/Turn 环境变量、工具详情批量查询等宿主集成能力持续推进，Managed Git 相关 PR 也覆盖了变更检查、补丁导出及分支管理。发布方面，已有新 nightly，但 **v0.33.0 发布流程的 `publish` 作业失败，问题仍未关闭**；用户侧则需关注 Windows 会话迁移卡死、Auto Mode 审批回退，以及恢复阻塞状态不可见等问题。

## 2. 版本发布

### [v0.32.0-nightly.20261227.86ebe1c4](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261227.86ebe1c4)

- 可见变更包括：为 `serve` 中成员 `send_message` 流程的冲突恢复分类补充回归测试，由 @yiliang114 提交，对应 [PR #22549](https://github.com/QwenLM/qwen-code/pull/22549)。
- 提供的发布说明被截断，**无法据此完整归纳该版本功能及修复范围**。

### [v0.33.0 发布失败：#22807](https://github.com/QwenLM/qwen-code/issues/22807)

- 发布工作流在 `publish` 作业失败，Issue 当前 **OPEN**，有 **2 条评论**。
- 目前只能确认发布流程异常，不能将 v0.33.0 视为已成功发布；建议升级前核对后续发布状态。

## 3. 社区热点 Issues

以下按用户影响、优先级与开发关联度筛选，而非单纯按评论数排序。所选条目的 👍 均为 0，评论量也较少，尚不足以代表广泛社区共识。

| Issue | 状态与社区反应 | 重要性 |
|---|---|---|
| [#22807：v0.33.0 发布失败](https://github.com/QwenLM/qwen-code/issues/22807) | **OPEN**；2 条评论 | 直接影响版本交付，是当前升级与发布验证的首要关注项。 |
| [#22726：Windows 会话迁移无限循环](https://github.com/QwenLM/qwen-code/issues/22726) | **OPEN / P1**；2 条评论；等待贡献者 PR | 迁移到没有历史会话的工作区时请求不返回，且会话文件同时出现在两个工作区，影响基础会话管理。 |
| [#22798：本地模型导致 Auto Mode 分类间歇失败](https://github.com/QwenLM/qwen-code/issues/22798) | **OPEN / P2**；3 条评论 | 本地 OpenAI 兼容 API 场景下，常规操作会回退到人工审批。报告涉及已测试的 JSON Schema 兼容性调整，但尚不能视为官方修复。 |
| [#22788：Session 事件未暴露恢复阻塞状态](https://github.com/QwenLM/qwen-code/issues/22788) | **OPEN / P2**；2 条评论 | Turn 已进入 `recovery_blocked`，客户端却仍显示运行中；实时事件与回放均缺少通知，容易造成长时间无效等待。 |
| [#22710：Auto Mode 忽略用户记忆目录显式放行规则](https://github.com/QwenLM/qwen-code/issues/22710) | **OPEN / P2**；2 条评论 | 对 `~/.qwen/memories/**` 的写入即使已有允许规则，仍要求手动审批，削弱自动记忆的连续体验。 |
| [#22718：自动记忆描述字段导致提示词膨胀](https://github.com/QwenLM/qwen-code/issues/22718) | **CLOSED / P2**；3 条评论 | 报告指出未设长度上限的 `description` 可造成 5 万至 10 万以上 token 的额外注入，涉及成本、延迟和上下文占用；关闭原因及修复交付情况未提供。 |
| [#22774：按 item ID 批量读取工具调用详情](https://github.com/QwenLM/qwen-code/issues/22774) | **OPEN / P1**；2 条评论；需讨论 | 希望减少 Session 回放中的逐项网络请求，改善长会话加载效率；已有对应 PR #22791。 |
| [#22761：动态模型目录与切换后的上下文同步](https://github.com/QwenLM/qwen-code/issues/22761) | **OPEN / P1**；2 条评论 | 宿主希望运行时提供模型、上下文窗口与推理强度元数据，并保持模型选择及上下文统计一致；已有对应 PR #22790。 |
| [#22722：Session/Turn 动态 Shell 环境变量](https://github.com/QwenLM/qwen-code/issues/22722) | **OPEN / P1**；2 条评论；需讨论 | 面向嵌入式宿主集成，要求设置、更新和清除白名单内的非敏感变量，并支持单 Turn 覆盖；已有对应 PR #22813。 |
| [#22741：内置 diff-remember](https://github.com/QwenLM/qwen-code/issues/22741) | **OPEN / P2**；3 条评论；需讨论 | 希望用户手动修改文件后，模型自动获知差异，减少反复要求“重新读取文件”和基于旧内容继续编辑的问题。 |

## 4. 重要 PR 进展

以下均为所提供摘要描述的改动目标，**OPEN 项不代表功能已经可用**。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#22813：Session/Turn Shell 环境变量](https://github.com/QwenLM/qwen-code/pull/22813) | **OPEN** | 为 Hosted Session 提供非敏感环境变量，支持创建时设置、后续替换及单 Turn 覆盖，对应需求 #22722。 |
| [#22790：动态宿主模型目录](https://github.com/QwenLM/qwen-code/pull/22790) | **OPEN** | 增加租户级运行时模型目录，并在切换模型时同步 Session 上下文统计，推进多模型宿主集成。 |
| [#22791：工具详情批量查询](https://github.com/QwenLM/qwen-code/pull/22791) | **OPEN** | 新增批量查询端点，并让 Web Shell 在 Session 回放中合并并发详情请求，减少网络往返。 |
| [#22794：按 Session 禁用 ask_user_question](https://github.com/QwenLM/qwen-code/pull/22794) | **CLOSED** | 涉及公共 API、Web Shell、持久化、Java SDK 与 Hosted Harness 的会话级开关；关联 Issue #22784 也已关闭，但未提供合并状态。 |
| [#22802：只读变更检查与快照绑定补丁](https://github.com/QwenLM/qwen-code/pull/22802) | **OPEN** | 为符合条件的本地 Session 提供变更检查和补丁获取，并在 Worker 返回后重新检查权限及 worktree 身份。 |
| [#22797：Web Shell 展示 Session 变更](https://github.com/QwenLM/qwen-code/pull/22797) | **OPEN** | 在 Git 对话框中加入只读 Session 变更面板，仅允许符合条件的就绪 worktree 使用，下载与展示快照绑定。 |
| [#22789：独立 Managed Git 引擎](https://github.com/QwenLM/qwen-code/pull/22789) | **OPEN** | 提供分支、worktree、远端状态读取，以及分支切换、创建和有条件的远端修改；部分操作支持只读预演。 |
| [#22809：临时 GitHub Actions Runner 管理](https://github.com/QwenLM/qwen-code/pull/22809) | **OPEN** | 让配对 Linux 主机选择性启用和排空临时 Runner，并报告容量、标签与管理状态；任务仍由 GitHub 调度。 |
| [#22811：清理发布声明中的仓库内部类型依赖](https://github.com/QwenLM/qwen-code/pull/22811) | **OPEN** | 将异步问题载荷改为使用 Web Shell 本地类型，避免发布后的声明依赖仓库内部 core 类型；尚无证据确认它就是本次发布失败的根因修复。 |
| [#22795：异步问题卡片补上“Ask for details”](https://github.com/QwenLM/qwen-code/pull/22795) | **CLOSED** | 在支持侧任务的主聊天视图中，为异步问题卡片接入详情追问入口，对应已关闭 Issue #22785；是否合并未提供。 |

## 5. 功能需求趋势

### ① Managed Agent 的宿主可控性增强
动态模型目录、环境变量和按 Session 禁用提问，反映出集成方希望更精确地控制会话行为，而非仅调用一个固定配置的 Agent。  
关联：[模型目录 #22761](https://github.com/QwenLM/qwen-code/issues/22761)、[环境变量 #22722](https://github.com/QwenLM/qwen-code/issues/22722)、[禁用提问 #22784](https://github.com/QwenLM/qwen-code/issues/22784)。

### ② 长会话性能与状态可观测性
工具详情批量读取针对回放效率，恢复阻塞通知针对运行状态透明度；两者都指向更可靠的长时间托管执行体验。  
关联：[批量查询 #22774](https://github.com/QwenLM/qwen-code/issues/22774)、[恢复状态 #22788](https://github.com/QwenLM/qwen-code/issues/22788)。

### ③ 自动记忆与文件上下文一致性
需求不仅是“记住更多”，也包括及时感知磁盘修改、限制记忆注入规模，以及让审批策略按配置生效。  
关联：[diff-remember #22741](https://github.com/QwenLM/qwen-code/issues/22741)、[记忆膨胀 #22718](https://github.com/QwenLM/qwen-code/issues/22718)、[记忆写入审批 #22710](https://github.com/QwenLM/qwen-code/issues/22710)。

### ④ 本地及 OpenAI 兼容模型适配
Auto Mode 的分类链路暴露出本地兼容 API 的适配问题；当前反馈重点是结构化输出兼容性，而非单纯增加模型名称。  
关联：[本地模型分类失败 #22798](https://github.com/QwenLM/qwen-code/issues/22798)。

### ⑤ Web Shell 与工作区管理的完整性
多目录文件访问、Sources 异步选择和 Windows 会话迁移都出现边界问题，说明跨工作区使用体验仍需打磨。  
关联：[额外目录读取 #22733](https://github.com/QwenLM/qwen-code/issues/22733)、[Sources 选择竞态 #22752](https://github.com/QwenLM/qwen-code/issues/22752)、[Windows 迁移 #22726](https://github.com/QwenLM/qwen-code/issues/22726)。

## 6. 开发者关注点

- **自动化被反复审批打断。** 本地模型分类失败与记忆写入规则不生效，都会让 Auto Mode 回退到人工确认；排查时应区分模型兼容问题和权限策略问题。关联：[ #22798](https://github.com/QwenLM/qwen-code/issues/22798)、[#22710](https://github.com/QwenLM/qwen-code/issues/22710)。
- **“仍在运行”不一定意味着仍有进展。** 恢复阻塞未通过事件暴露，是客户端状态展示和运维诊断的重要缺口。关联：[#22788](https://github.com/QwenLM/qwen-code/issues/22788)。
- **上下文的新鲜度与体积需要同时管理。** 手动改文件后模型可能不知道，自动记忆又可能注入过量内容，影响输出可靠性与使用成本。关联：[#22741](https://github.com/QwenLM/qwen-code/issues/22741)、[#22718](https://github.com/QwenLM/qwen-code/issues/22718)。
- **基础会话操作的跨平台可靠性仍是硬需求。** Windows 迁移卡死属于 P1 问题，应优先于体验类增强跟进。关联：[#22726](https://github.com/QwenLM/qwen-code/issues/22726)。
- **发布与 CI 状态需要持续核验。** v0.33.0 发布失败仍未关闭，最新 Managed Agent gate 也有开放故障报告；部分历史 CI 报告标注为临时结论，不宜把评论量直接视为用户受影响程度。关联：[#22807](https://github.com/QwenLM/qwen-code/issues/22807)、[#22812](https://github.com/QwenLM/qwen-code/issues/22812)、[#22686](https://github.com/QwenLM/qwen-code/issues/22686)。

**综合判断：** 本期工作重心是让 Managed Agent 更易嵌入、更可控，并扩展 Git 工作流；对实际使用者而言，短期更值得优先追踪的是发布恢复、会话卡死、Auto Mode 审批回退和恢复状态可见性。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-28**

> 数据说明：本报依据所提供的“过去 24 小时”快照整理，条目时间均标为 2026-12-27。数据源标注为 `Hmbown/DeepSeek-TUI`，但 Issue / PR 指向 `codewhale-hq/Codewhale`，下文链接按条目所属仓库生成；未独立核验仓库迁移关系。

## 1. 今日速览

今日动态以 **0.10.7 工作编排、性能优化与可靠性修复**为主：维护者建立任务排序追踪，并提出统一模型与 Provider 数据来源的清理计划。快照包含 **4 个 Issue、13 个 PR，全部处于 OPEN 状态**；没有新版本发布，相关改动尚不能视为已上线。重点可关注 [0.10.7 工作追踪](https://github.com/codewhale-hq/Codewhale/issues/8009)、[通知敏感信息脱敏](https://github.com/codewhale-hq/Codewhale/pull/8001)与 [MCP 配置覆盖防护](https://github.com/codewhale-hq/Codewhale/pull/7997)。

## 2. 社区热点 Issues

**本次仅提供 4 个 Issue，以下全部列出，不补造至 10 个。** 四项均为 0 评论、0 点赞，暂不足以依据互动量判断热度；排序综合考虑用户影响与工程优先级。

| Issue | 主要问题与重要性 | 社区反应 |
|---|---|---|
| [#8010 Fleet 看板消息不完整、点击后交互异常](https://github.com/codewhale-hq/Codewhale/issues/8010) | 多 Worker 场景下，共享看板及 `/fleet board` 弹窗存在消息不可完整查看、交互失效的问题，直接影响多代理协作的可观测性和操作体验。 | Hmbown 提出；暂无公开讨论。 |
| [#8009 0.10.7 工作顺序追踪](https://github.com/codewhale-hq/Codewhale/issues/8009) | 梳理性能、清理和缺陷任务的文件交叉、完成情况与阻塞关系，并区分可并行工作线。适合作为追踪下一轮维护工作的入口，但不等同于确定发布日期。 | Hmbown 提出；暂无公开讨论。 |
| [#8008 移除签名 Provider 注册表，统一数据来源](https://github.com/codewhale-hq/Codewhale/issues/8008) | 当前模型目录与签名 Provider 注册表并存，提案希望收敛为单一来源，降低配置与维护复杂度。具体迁移行为及信任边界变化仍需关注后续方案。 | Hmbown 提出；暂无公开讨论。 |
| [#8011 耗时显示在分钟边界出现 `60.0s`](https://github.com/codewhale-hq/Codewhale/issues/8011) | 秒数保留一位小数后没有向分钟进位，属于显示边界缺陷。影响范围较小，但已有对应修复 PR，可关注回归测试覆盖。 | tony-aikit 提出；暂无公开讨论，对应 [PR #8012](https://github.com/codewhale-hq/Codewhale/pull/8012)。 |

## 3. 重要 PR 进展

以下从 13 个 PR 中选出 10 项。**均为 OPEN，未提供审核、CI 或合并结果；评论字段缺失，不能解读为零评论。**

| PR | 功能或修复内容 | 主要价值 |
|---|---|---|
| [#8001 通知内容安全脱敏](https://github.com/codewhale-hq/Codewhale/pull/8001) | 调整流式清洗与结构化脱敏顺序，以 UTF-8 安全的平衡定界符扫描器处理多行结构化内容及凭据块。 | 降低复杂通知载荷中的敏感信息泄露风险。 |
| [#7998 恢复文件路径约束](https://github.com/codewhale-hq/Codewhale/pull/7998) | 为恢复与清理操作引入严格路径包含校验，拒绝路径穿越组件。 | 强化恢复操作的文件系统边界。 |
| [#7997 禁止 MCP 重名配置静默覆盖](https://github.com/codewhale-hq/Codewhale/pull/7997) | 为 CLI 和 TUI 的 `mcp add` 增加已有服务器名称检查。 | 避免手写环境变量、请求头、工具过滤及禁用状态被无意覆盖。 |
| [#8002 ThreadStore 保存失败时回滚](https://github.com/codewhale-hq/Codewhale/pull/8002) | 通过合并写入队列处理修改，在序列化或落盘失败时执行字段级逆向回滚。 | 改善持久化失败下的状态一致性与并发处理。 |
| [#7999 LSP 诊断版本保持单调](https://github.com/codewhale-hq/Codewhale/pull/7999) | 防止乱序低版本诊断回退发布状态，并保护已验证的轮询结果。 | 减少异步诊断覆盖新状态的问题。 |
| [#8005 跳过未变化的任务队列写入](https://github.com/codewhale-hq/Codewhale/pull/8005) | 当队列文件内容已匹配时，避免重复原子写入。 | 减少临时文件、`fsync` 和重命名带来的磁盘开销。 |
| [#8004 终端探测超时后跳过键盘探测](https://github.com/codewhale-hq/Codewhale/pull/8004) | 区分 Sixel 探测超时与否定响应，仅在超时时跳过后续键盘探测。 | 避免无响应终端再额外等待约两秒，改善启动体验。 |
| [#8007 CI 格式与版本检查前置](https://github.com/codewhale-hq/Codewhale/pull/8007) | 让 13 个耗时至少四分钟的 CI 任务等待版本漂移和格式检查通过。 | 提前阻断明显失败的提交，减少无效计算与反馈等待。 |
| [#8003 新增 Scenepond Provider 描述项](https://github.com/codewhale-hq/Codewhale/pull/8003) | 新增 OpenAI 兼容 Provider 的内置描述项、别名和接入信息。 | 扩展服务商接入范围；作者已披露其与 Scenepond 的工作关系。 |
| [#8012 耗时格式分钟进位修复](https://github.com/codewhale-hq/Codewhale/pull/8012) | 将约 `59.95–59.999s` 四舍五入后的显示由 `60.0s` 改为 `1m00s`，并补充边界及其他时长区间测试。 | 修复 [#8011](https://github.com/codewhale-hq/Codewhale/issues/8011) 报告的显示问题。 |

## 4. 功能需求趋势

以下主要从全部 4 个 Issue 提炼，并以相关 PR 作为补充信号；样本较小，**不代表全社区需求排名**。

- **多代理协作需要更完整的可观测性。** Fleet 看板暴露的问题表明，消息历史可访问性和交互稳定性是协作体验的基础。见 [#8010](https://github.com/codewhale-hq/Codewhale/issues/8010)。
- **Provider 管理向单一事实来源收敛。** 一方面计划减少远程数据源，另一方面继续增加服务商接入，体现出扩展能力与维护复杂度之间的平衡需求。见 [#8008](https://github.com/codewhale-hq/Codewhale/issues/8008)、[#8003](https://github.com/codewhale-hq/Codewhale/pull/8003)。
- **性能工作偏向消除不必要的等待与 I/O。** 任务排序、队列写入去重和终端探测优化都聚焦日常使用成本，而非新增大型功能。见 [#8009](https://github.com/codewhale-hq/Codewhale/issues/8009)、[#8005](https://github.com/codewhale-hq/Codewhale/pull/8005)、[#8004](https://github.com/codewhale-hq/Codewhale/pull/8004)。
- **细节正确性与边界测试受到重视。** 从耗时进位到异步诊断版本控制，本轮贡献体现了对边界条件和状态一致性的持续补强。见 [#8011](https://github.com/codewhale-hq/Codewhale/issues/8011)、[#7999](https://github.com/codewhale-hq/Codewhale/pull/7999)。

## 5. 开发者关注点

1. **已有配置不能被意外破坏。** MCP 重名添加可能静默覆盖用户定制内容，配置保全是明确痛点。见 [#7997](https://github.com/codewhale-hq/Codewhale/pull/7997)。
2. **失败应局部化，避免拖垮后续流程。** 保存失败回滚、飞书重启通知失败后继续恢复，均指向更可靠的异常处理。见 [#8002](https://github.com/codewhale-hq/Codewhale/pull/8002)、[#8000](https://github.com/codewhale-hq/Codewhale/pull/8000)。
3. **安全边界需要覆盖复杂输入。** 多行凭据脱敏与恢复路径校验说明，通知和本地文件操作同样需要严格防护。见 [#8001](https://github.com/codewhale-hq/Codewhale/pull/8001)、[#7998](https://github.com/codewhale-hq/Codewhale/pull/7998)。
4. **开发反馈应更快、更可预测。** CI 快速失败与终端探测优化分别缩短贡献者和终端用户的等待时间。见 [#8007](https://github.com/codewhale-hq/Codewhale/pull/8007)、[#8004](https://github.com/codewhale-hq/Codewhale/pull/8004)。

**后续观察重点：**关注 [0.10.7 追踪项](https://github.com/codewhale-hq/Codewhale/issues/8009)的任务推进、Fleet 看板问题是否出现修复 PR，以及安全与数据一致性改动的审核和合并结果。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*