# AI CLI 工具社区动态日报 2026-12-16

> 生成时间: 2026-12-15 17:00 UTC | 覆盖工具: 9 个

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
**日期：2026-12-16｜基于所提供的社区动态快照**

> **口径说明：**下文活跃度指统计窗口内“更新的条目”，不等同于当天新增数量。各仓库样本覆盖、时间戳及开放程度不同，不能直接用 Issue、PR 数量衡量产品质量；`CLOSED` 不代表已合并、已修复或已发布。

## 1. 生态全景

AI CLI 工具的竞争重点正在从“支持多少模型、能调用多少工具”，转向**长任务能否可靠完成、跨会话状态是否隔离，以及失败后能否恢复**。MCP 已从接入能力演变为基础设施治理问题，发现超时、权限策略、认证复用、进程回收和缓存影响同时进入社区视野。产品形态也在超出终端本身，向桌面端、Web Shell、移动审批和托管 Agent 平台延伸。与此同时，上下文压缩、缓存命中和后台活动引发的成本问题表明，**可解释、可控的资源消耗**正成为自动化落地的重要门槛。

## 2. 各工具活跃度对比

| 工具 | 更新 Issues 数 | 更新 PR 数 | Release 情况 | 数据解读 |
|---|---:|---:|---|---|
| **Claude Code** | 50，展示30 | 0 | 1：`v2.1.347` | 新增审查评估功能；反馈集中于权限、会话路由与恢复 |
| **OpenAI Codex** | 展示30 | 展示20 | 7个 Alpha，覆盖 `0.178.0`、`0.179.0` | 预发布节奏密集，但缺少具体变更说明 |
| **Gemini CLI** | 4 | 15 | 2：nightly、preview 补丁 | 可见工作偏向基础可靠性和 MCP 修复 |
| **GitHub Copilot CLI** | 5 | 0 | 本批列出4个 `v1.0.127` 系列版本；另有近期 `v1.0.126` | 部分说明截断，不能确认所有条目均在24小时内发布 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所给窗口无活动 |
| **OpenCode** | 50 | 50 | 无 | Issue、PR 更新量均高，覆盖多会话与执行边界 |
| **Pi** | 29 | 19 | 无 | Issue 全部关闭；PR 18关闭、1开放，合并情况不明 |
| **Qwen Code** | 32，展示30 | 50，展示20 | 6：CLI、SDK、Desktop及nightly | 多产品形态并行迭代，重点投入托管与多会话能力 |
| **DeepSeek TUI** | 0条可确认；另有1条跨仓库异常记录 | 0 | 无 | 异常记录不计入目标仓库活跃度 |

**读表结论：**OpenCode、Qwen Code 的可见代码协作活动较突出；Codex 的预发布频率最高；Claude Code 的 Issue 更新量较大，但当前数据没有对应 PR 可供观察。这里的差异也可能受到仓库职能和开发流程影响，不宜据此直接排名研发投入。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与横向判断 |
|---|---|---|
| **长任务恢复与状态可见性** | Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code | 离线或限额重置后继续执行、区分等待与停滞、保留恢复产物、实时显示后台事件、持久化子任务。共同目标是让“会话能打开”升级为“任务能接着完成”。 |
| **多会话与执行目标隔离** | Claude Code、OpenCode、Qwen Code、Codex | 涉及跨项目提示错投、模型状态串用、共享 diff 的撤销风险、错误 checkout 恢复，以及跨 executor 附件路径解析。隔离必须覆盖文件、模型、消息和权限。 |
| **权限一致性与安全边界** | Claude Code、Codex、Gemini CLI、Copilot CLI、Qwen Code、Pi | 减少重复审批、解释阻断原因、准确匹配 MCP 策略、隔离托管凭据、防止信任标志绕过、保持禁用工具状态。需求不是简单放宽权限，而是使权限行为可预测。 |
| **上下文与成本治理** | Claude Code、Codex、Copilot CLI、OpenCode、Pi、Qwen Code | 记忆失效、缓存命中下降、指令重复、空闲压缩消耗、压缩并发冲突及摘要复用。优化目标已从“容纳更多内容”扩展为“减少无效计算并解释消耗”。 |
| **MCP 生命周期管理** | Claude Code、Gemini CLI、Copilot CLI、Pi、Qwen Code | 大型工具列表兼容、发现失败快速返回、策略刷新不阻塞、OAuth复用、闲置进程回收和信任边界治理。MCP 接入后的运维质量成为差异点。 |
| **结构化结果与可验证交付** | Claude Code、Codex、Gemini CLI、Qwen Code | 历史PR审查评估、经验证结果卡片、准确报告 Shell 失败、Goal反馈保留及修复后审计。共同方向是减少“模型声称完成”与实际结果之间的落差。 |

另一个值得观察的交集是 **WebMCP**：Gemini CLI 与 Copilot CLI 均出现“优先调用网页工具、再回退UI点击”的建议。不过目前只是低互动需求信号，尚不能视为已形成广泛采用趋势。

## 4. 差异化定位分析

以下为依据本期功能与反馈推断的侧重，**不等同于官方定位或完整能力比较**。

| 工具 | 功能侧重与技术路线 | 更相关的用户场景 |
|---|---|---|
| **Claude Code** | 在CLI、桌面和移动审批之间整合工作流；通过 `REVIEW.md` 与 `/eval-builder` 增强审查规则的可验证性 | 重视代码审查、项目上下文和多端连续性的开发团队 |
| **Codex** | 强调 Guardian 审查、沙箱和 executor 边界；围绕 CLI/TUI 与云端执行持续调整 | 需要受控执行、子代理协作及云端任务的用户 |
| **Gemini CLI** | 本期以可组合CLI基础能力为重：退出码、结构化输出、回滚、Shell环境与MCP策略 | CI、脚本、外部编排和跨平台终端工作流 |
| **Copilot CLI** | 围绕 GitHub 托管模型、组织MCP策略、ACP及无头认证展开；自动选模兼容性仍需关注 | 已采用GitHub体系、希望接入企业代理执行环境的团队 |
| **OpenCode** | Desktop/TUI多会话体验与模型接入灵活性并进，Code Mode增强可编程执行能力 | 多模型、多会话用户及需要定制执行方式的开发者 |
| **Pi** | 底层重视扩展API、SDK宿主和提供商适配；上层探索版本化Markdown文档协作 | 构建自定义Agent产品、扩展系统和嵌入式工作台的开发者 |
| **Qwen Code** | daemon、Managed Agent、Web Shell、SDK和Desktop联动，突出宿主集成与多会话编排 | 托管Agent平台、远程执行及多租户集成场景 |
| **Kimi Code CLI / DeepSeek TUI** | 本期有效活动不足 | 不据单日静默判断定位、成熟度或维护状况 |

**关键差异：**Gemini CLI 本期更突出“自动化接口是否准确”；Pi 更突出“宿主与扩展能否稳定组合”；Qwen Code 更突出“平台能否持续管理多Agent任务”；Claude Code、Codex和Copilot CLI则各自围绕已有产品与服务体系强化工作流。

## 5. 社区热度与成熟度

### 活跃度：代码活动与讨论热度需要分开看

- **OpenCode、Qwen Code：可见工程活动突出。**两者各有50条更新PR，但展示并不完整。OpenCode热点Issue最高约6条评论；Qwen Code个别机器人CI条目达到27条评论，不能当作用户需求热度。
- **Codex：快速预发布阶段。**窗口内7个Alpha显示密集迭代，但发行说明不足，使外部用户难以追踪具体改进和回归范围。
- **Claude Code：反馈覆盖广，独立验证仍少。**展示的30条Issue均开放、最高2条评论、全部0赞；部分权限反馈来自同一作者，不能视为多用户交叉验证。
- **Gemini CLI、Pi：存在较具体的工程问题与提案。**前者有CRLF回滚等明确Issue—PR关联；后者集中处理压缩、扩展生命周期和文档协作，但大量关闭状态不足以证明交付完成。
- **Copilot CLI：发布活跃，公开讨论信号有限。**5条Issue均无评论和点赞，难以判断影响范围。
- **Kimi、DeepSeek TUI：证据不足。**单日无有效活动不等于项目不活跃或不成熟。

### 成熟度：应看“交付闭环”，而不只看版本数量

本期各工具普遍暴露的是复杂工作流边界，而非单纯缺少功能。判断成熟度更有价值的指标是：

1. 是否能准确报告失败、等待和完成状态；
2. 是否能在重启、断网、额度重置后保持任务与产物一致；
3. 权限、配置和执行目标是否贯穿主代理、子代理与工具链；
4. 是否具有可追踪的“报告—复现—合并—发布—回归验证”链路。

**当前快照不足以给出可靠的总体成熟度排名。**尤其不能将高关闭率视为高修复率，或将高发版率视为高稳定性。

## 6. 值得关注的趋势信号

### ① AI CLI 正成为可嵌入的 Agent 运行时
无头认证、daemon健康指标、租约、远程回合持久化和会话只读接口，说明CLI越来越多地被平台调用，而不只是由人操作。

**开发者参考：**选型时除终端体验外，应评估API稳定性、凭据隔离、任务持久化、幂等与取消语义。

### ② 并发隔离正在成为文件安全与成本控制的基础
Claude Code的跨项目投递、OpenCode的跨会话撤销风险、Qwen Code的checkout恢复提案，分别涉及消息、文件和执行目录的归属。

**开发者参考：**多Agent并行宜优先采用独立worktree或明确的文件所有权机制；恢复、撤销、提交前再次核验目标目录，不能仅依赖会话标签。

### ③ “隐藏开销”需要进入资源预算
Codex的额度与缓存报告、OpenCode的空闲压缩讨论、Pi的MCP缓存失效、Qwen Code的摘要复用，显示后台机制也会影响成本。

**开发者参考：**同时记录模型请求、缓存比例、压缩次数、后台任务和额度更新时间；为自动摘要、预热与后台脚本设置显式开关及运行上限。

### ④ 工具协议的准确性比“请求成功”更重要
HTTP 200后的流式错误、Shell非零退出码、工具结果配对、模型思考内容回传等问题，都可能让上层编排作出错误判断。

**开发者参考：**验收测试应覆盖错误、流式中断、重试和恢复路径，而非只测试正常响应。优先选择能保留结构化错误和明确执行状态的集成方式。

### ⑤ 可验证产物正在取代口头完成声明
Claude Code的审查评估、Qwen Code的Goal反馈与修复后审计、Pi的版本化文档及基准版本写入，体现出对结果证据和人机协作安全的投入。

**开发者参考：**将测试结果、产物版本、变更范围和验收证据作为完成条件；避免让同一Agent的自述成为唯一验收依据。

---

**决策结论：**本期最重要的选型维度不是功能清单长度，而是**执行是否可控、状态是否可信、故障是否可恢复、成本是否可解释**。建议用真实仓库开展小规模验证，优先覆盖多会话并发、长任务中断恢复、MCP异常及权限继承，再根据团队的托管、扩展或交互需求选择工具。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-16｜基于所提供的 PR 与 Issue 样本**

> **数据说明：**PR 评论数均为 `undefined`、👍 均为 0，无法核实实际热度排名。以下沿用所给列表顺序选取前 8 项作为“热门观察榜”，不代表已验证的关注度排名；社区讨论强度主要参考 Issues。展示的 PR 全部为 **OPEN**，没有已合并或明确标为 Draft 的条目。

## 1. 热门 Skills 排行：8 项重点观察

| Skills / PR | 功能或改进 | 关注焦点 | 当前状态 |
|---|---|---|---|
| **1. mcp-builder** · [#1742](https://github.com/anthropics/skills/pull/1742) | 修复 MCP ≥2 的客户端导入方式与自定义 HTTP Headers 配置 | **依赖升级兼容性**：避免上游 API 变更使 MCP 连接脚本失效 | **OPEN**；最后更新 10-08 |
| **2. skill-creator** · [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离触发评估、处理 Windows 子进程与运行时故障 | **评估可信度**：避免并发干扰、执行失败被误算成“不触发”；与社区多项触发率问题高度相关 | **OPEN**；最后更新 09-16 |
| **3. notion-spec-to-implementation / quantitative-resume-auditor** · [#1245](https://github.com/anthropics/skills/pull/1245) | 前者把 Notion 产品或技术规格转为实施任务、验收标准与进度跟踪；后者面向量化简历审计，但摘要未展开 | **从需求到执行的闭环**，以及专业岗位辅助；同一 PR 包含两个 Skill | **OPEN**；最后更新 10-15 |
| **4. pyxel** · [#525](https://github.com/anthropics/skills/pull/525) | 支持 Python 复古游戏的开发、调试与试玩，覆盖像素画、动画、地图、音效等 | **垂直开发场景扩展**；3 月提交后仍在 12 月更新，值得持续观察 | **OPEN**；最后更新 12-13 |
| **5. webapp-testing** · [#1980](https://github.com/anthropics/skills/pull/1980) | 改进测试服务器启动方式，避免使用 `shell=True` | **Agent 执行安全**：降低用户或 Agent 命令字符串进入系统 Shell 的注入风险 | **OPEN**；最后更新 11-01 |
| **6. pptx** · [#1975](https://github.com/anthropics/skills/pull/1975) | 为缩略图脚本提前拒绝小于 1 的 `--cols` 参数 | **失败前置、错误可诊断**：避免运行 LibreOffice 后才出现不相关异常 | **OPEN**；最后更新 12-12 |
| **7. docx** · [#1792](https://github.com/anthropics/skills/pull/1792) | 将 LibreOffice 超时报告为错误，并验证修订标记确已移除 | **结果真实性**：不能仅凭进程执行就宣称文档处理成功 | **OPEN**；最后更新 11-01 |
| **8. proofcore-contract-auditor** · [#1771](https://github.com/anthropics/skills/pull/1771) | 对 Solidity、Rust 智能合约执行静态分析，并将审计证明锚定至 TON | **专业审计与可验证证明**；摘要不足以判断其审计覆盖率及实际效果 | **OPEN**；最后更新 09-16 |

**结构性信号：**这 8 项中，5 项是现有 Skill 的修复，而非新增能力。至少在这份样本中，**可靠性、安全与兼容性已成为重要贡献方向**。

## 2. 社区需求趋势

### ① 安全可信的分发与执行，是最强讨论信号
[Issue #492](https://github.com/anthropics/skills/issues/492) 有 **46 条评论、3 个赞**，在展示的 Issues 中讨论量最高：社区担心第三方 Skills 使用 `anthropic/` 命名空间，被误认为官方内容并获得过高信任。

这与 [Agent 治理提案 #412](https://github.com/anthropics/skills/issues/412)（6 条评论，已关闭）及 [评估查看器 XSS 问题 #1394](https://github.com/anthropics/skills/issues/1394) 相呼应。需求既包括**治理型 Skill**，也包括来源标识、权限边界和安全工具链，不能全部归为“新增 Skill”。

### ② 企业工作流需要共享机制，而不只是个人安装
[Issue #228](https://github.com/anthropics/skills/issues/228) 获得 **17 条评论、8 个赞**，要求组织内直接共享 Skills，替代下载文件、聊天工具转发、逐人上传的流程。

**机会方向：**组织知识与标准操作流程复用、团队 Skill 库、集中分发。这里首先暴露的是平台共享能力缺口，而非某个单独 Skill 的缺失。

### ③ Skill 创建与评估，需要可相信的质量闭环
[Issue #556](https://github.com/anthropics/skills/issues/556)（13 条评论、7 个赞）反馈评估始终为 0% 触发率；[Issue #1352](https://github.com/anthropics/skills/issues/1352)（6 条评论、3 个赞）进一步指出并发工作进程导致错误匹配。

结合 [推理质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385)（8 条评论），社区期待的不只是“自动生成 Skill”，而是**触发测试、对抗检查、交付验证**组成的闭环。现有数据对这一方向的支持，比对通用“测试生成 Skill”的支持更直接。

### ④ 长任务需要更轻量的记忆与上下文管理
[compact-memory 提案 #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，探索以紧凑符号表示 Agent 状态；[Issue #1487](https://github.com/anthropics/skills/issues/1487) 则报告 `claude-api` 一次注入约 **156k tokens**。

**机会方向：**紧凑记忆、按需加载、上下文预算管理。核心诉求是让 Skill 长时间运行仍然可控，而非持续堆叠说明文本。

### ⑤ 文档与跨平台工具，要优先保证稳定可用
[Windows 下 xlsx 崩溃问题 #1120](https://github.com/anthropics/skills/issues/1120) 有 **5 条评论**，截至 12 月仍有更新；[重复安装问题 #189](https://github.com/anthropics/skills/issues/189) 有 **6 条评论、9 个赞**，指出两个插件包含相同 Skills，造成上下文重复占用。

**机会方向：**跨平台文档自动化、安装去重、清晰的插件边界，以及可验证的处理结果。

> **范围过滤：**[账户邮箱变更请求 #1143](https://github.com/anthropics/skills/issues/1143) 虽有 22 个赞，但属于账户平台功能，不宜计入 Skills 需求排行。

## 3. 高潜力待合并 Skills

由于缺少 PR 评论、评审和 CI 数据，**无法确认哪些 PR“评论活跃”或即将合并**。以下按“明确痛点、改动边界、最近更新”筛选，作为待合并观察名单，而非上线预测。

| 优先观察项 | 潜力依据 | 判断边界 |
|---|---|---|
| **skill-creator 打包修复** · [#1796](https://github.com/anthropics/skills/pull/1796) | 防止输出压缩包将自身再次打包，直接影响 Skill 分发；**12-12 更新** | 问题明确，但未提供评审进展 |
| **pyxel 新 Skill** · [#525](https://github.com/anthropics/skills/pull/525) | 覆盖开发、调试、试玩，能力链较完整；**12-13 更新** | 长期 OPEN 不等于即将合并 |
| **pptx 参数校验** · [#1975](https://github.com/anthropics/skills/pull/1975) | 修改聚焦，关联明确问题，避免无效渲染；**12-12 更新** | 适合跟踪的小范围可靠性改进 |
| **skill-creator 评估修复** · [#1298](https://github.com/anthropics/skills/pull/1298) | 对应多个高讨论评估问题，影响整个 Skill 优化流程的可信度 | 需求价值高，但最近更新较早 |
| **xlsx 外部链接识别** · [#2019](https://github.com/anthropics/skills/pull/2019) | 补齐工作表级名称及别名的识别，降低外部引用风险漏报 | 属于文档正确性改进，不能据此推断完整风险覆盖 |

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能安装、能演示”走向“来源可信、触发可测、运行可靠、团队可复用”，而不仅是增加更多新 Skill。**——代表信号：[分发信任 #492](https://github.com/anthropics/skills/issues/492)、[触发评估 #556](https://github.com/anthropics/skills/issues/556)、[组织共享 #228](https://github.com/anthropics/skills/issues/228)。

---

# Claude Code 社区动态日报｜2026-12-16

> 数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)。本期基于提供的过去 24 小时数据：1 个新版本、50 条更新 Issues（展示其中 30 条）、0 条更新 PR。以下趋势仅依据已展示样本；Issue 内容为用户报告，不代表官方确认。

## 1. 今日速览

Claude Code 发布 **v2.1.347**，新增面向付费计划的 `/eval-builder` 测试功能，并改善 auto 模式阻止操作后的授权提示。社区反馈主要集中在**权限审批摩擦、跨项目会话路由、后台任务恢复及 MCP 集成可靠性**。

当前讨论尚处早期：展示的 30 条 Issue 均为 OPEN，最高仅 2 条评论、全部为 0 个 👍，因此本期按潜在影响和信息价值筛选，而非以讨论热度判断普遍性。

## 2. 版本发布

### [v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

- **新增 `/eval-builder`**：以 beta 形式向付费 Claude 计划开放，可在历史 Pull Request 上测试 `/code-review`，评估修改 `REVIEW.md` 是否有助于改善审查效果。
- **改善 auto 模式授权衔接**：当 Claude 因某项操作被 auto 模式阻止而停止时，新增允许该操作的提示。
- **信息边界**：提供的发行说明在终端快捷键描述处截断，无法确认完整操作方式及是否还有其他更新。

**分析**：本次可见更新一方面增强代码审查规则的可验证性，另一方面改善自动执行受阻后的恢复体验；后者与本期多条权限相关反馈方向一致，但不能据此认定相关问题已修复。

## 3. 社区热点 Issues

以下 10 项按潜在风险、工作流影响和可复现信息筛选。

| Issue | 核心问题与重要性 | 社区反应与状态 |
|---|---|---|
| [#117550 跨项目提示投递错误](https://github.com/anthropics/claude-code/issues/117550) | 用户称，在一个项目输入的提示被发送到另一目录的旧后台任务。涉及多项目工作流的上下文隔离与操作目标正确性，值得优先排查。 | OPEN；0 评论、0 👍；标记为 `regression`，涉及 macOS、VS Code。 |
| [#117549 worktree 重复请求信任授权](https://github.com/anthropics/claude-code/issues/117549) | 已信任项目中的嵌套仓库启动隔离 Agent 时再次请求批准，且 Agent 将拒绝解读为用户决定。影响子代理执行连续性及权限状态解释。 | OPEN；1 评论、0 👍；报告环境为 macOS 桌面端、auto 模式及 iOS Remote Control。 |
| [#117553 手机审批缺少可读说明](https://github.com/anthropics/claude-code/issues/117553) | 常规 Bash 清理操作升级为手机审批，卡片展示数千字符脚本，却缺少清晰原因或描述。关键痛点不是审批本身，而是用户难以理解授权对象。 | OPEN；0 评论、0 👍；与 #117549、#117555 来自同一作者，不宜视为多位用户的独立验证。 |
| [#117546 后台线程离线后不恢复](https://github.com/anthropics/claude-code/issues/117546) | 用户称设备休眠或离线后任务停止，重新分配工作也不一定唤醒线程，且缺少明确告警。可能造成对任务完成状态的误判。 | OPEN；0 评论、0 👍；涉及 macOS 多设备、多线程项目。 |
| [#117541 限额重置后未自动继续](https://github.com/anthropics/claude-code/issues/117541) | Windows 桌面端的“限额重置后自动继续”未按预期恢复 Code 会话，需点击会话才继续。削弱长时间无人值守运行的可靠性。 | OPEN；0 评论、0 👍；用户同时报告第二个会话无法启用该选项。 |
| [#117539 MCP 大型工具列表加载失败](https://github.com/anthropics/claude-code/issues/117539) | Cowork/Code 共享池连接 Home Assistant MCP 时，报告 `expected str instance, coroutine found`。阻碍相关 MCP 工具发现与接入。 | OPEN；0 评论、0 👍；带 `has repro` 标签，具有进一步诊断价值。 |
| [#117559 compact hook 后回合被终止](https://github.com/anthropics/claude-code/issues/117559) | 插件通过 `session.compact` 裁剪工具结果后，触发 `reasoning_extraction` 防护并终止回合。影响依赖上下文压缩的插件工作流。 | OPEN；0 评论、0 👍；作者称 3 次 CLI 运行均出现，已标记 `duplicate`，需结合原始问题跟踪。 |
| [#117538 自动记忆的召回与失效机制](https://github.com/anthropics/claude-code/issues/117538) | 作者基于 449 条、约 2 MB 的记忆存储审计，提出召回层、失效处理、索引静默截断及规则遵循四方面诉求。反映长期使用中的记忆治理需求。 | OPEN；0 评论、0 👍；为功能请求，审计结论尚无额外社区验证。 |
| [#117556 会话迁移不可撤销、项目类型难辨](https://github.com/anthropics/claude-code/issues/117556) | 同名 Cowork 项目与 Claude Code 项目在迁移选择器中难以区分，误迁移后无法撤销。影响已有会话的可恢复性与项目归属判断。 | OPEN；0 评论、0 👍；涉及 Windows 桌面端。 |
| [#117536 提交署名设置未在子代理链路遵循](https://github.com/anthropics/claude-code/issues/117536) | 用户已将 `attribution.commit` 设为空，但模型仍在子代理任务说明中加入 `Co-Authored-By: Claude`。涉及团队提交规范与设置继承一致性。 | OPEN；1 评论、0 👍；报告环境为 Windows 11、Claude Code 2.1.341。 |

## 4. 重要 PR 进展

**本期没有可列出的 PR。**提供的数据中，过去 24 小时更新的 Pull Request 数量为 **0**，因此无法挑选 10 个重要 PR，也无法据此判断上述问题是否已有修复代码。

跟踪入口：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)。版本发布记录不应替代 PR 进展或修复确认。

## 5. 功能需求趋势

### ① 自动化需要更清晰的授权与状态反馈
用户希望减少重复确认，同时要求审批信息可理解、后台任务状态可见。需求核心是“自动执行可控、可解释”，而不是简单取消权限限制。  
相关：[重复确认 #117555](https://github.com/anthropics/claude-code/issues/117555)、[手机审批 #117553](https://github.com/anthropics/claude-code/issues/117553)、[离线线程 #117546](https://github.com/anthropics/claude-code/issues/117546)。

### ② 桌面端项目管理与浏览器衔接仍有缺口
反馈涵盖项目分类、迁移撤销、系统浏览器打开入口，以及内嵌浏览器中的 `claude://` 深链跳转。  
相关：[项目组织 #117554](https://github.com/anthropics/claude-code/issues/117554)、[迁移问题 #117556](https://github.com/anthropics/claude-code/issues/117556)、[外部浏览器入口 #117547](https://github.com/anthropics/claude-code/issues/117547)、[深链支持 #117544](https://github.com/anthropics/claude-code/issues/117544)。

### ③ MCP 从“能够接入”走向“便于管理”
除兼容性故障外，社区还提出通过设置界面添加、编辑和监控本地 MCP 服务，显示错误，并避免密钥以明文保存。  
相关：[MCP 管理界面 #117540](https://github.com/anthropics/claude-code/issues/117540)、[工具列表加载失败 #117539](https://github.com/anthropics/claude-code/issues/117539)。

### ④ 长会话需要记忆治理与历史可追溯性
需求不仅是保留更多内容，还包括旧记忆失效、召回机制透明，以及 compact 后仍能查看此前消息。  
相关：[自动记忆治理 #117538](https://github.com/anthropics/claude-code/issues/117538)、[保留压缩前消息 #117535](https://github.com/anthropics/claude-code/issues/117535)。

### ⑤ 个性化设置需要贯穿整个执行链路
署名配置、语言偏好及交互控件均出现反馈，说明用户关注设置在主线程、子代理和工具调用过程中的一致性。  
相关：[署名设置 #117536](https://github.com/anthropics/claude-code/issues/117536)、[韩语设置未持续遵循 #117543](https://github.com/anthropics/claude-code/issues/117543)、[effort 滑块请求 #117532](https://github.com/anthropics/claude-code/issues/117532)。

## 6. 开发者关注点

- **多项目并行时核对执行目标**：关注提示投递的会话、工作目录与后台任务是否匹配；本期跨项目路由报告值得重点跟踪。[#117550](https://github.com/anthropics/claude-code/issues/117550)
- **无人值守任务需要完成验证**：设备恢复在线或限额重置后，建议检查实际产物，不仅依赖“自动继续”设置。[#117546](https://github.com/anthropics/claude-code/issues/117546)、[#117541](https://github.com/anthropics/claude-code/issues/117541)
- **插件与 MCP 集成应覆盖边界测试**：重点验证连续 compact、大型 `tools/list` 和共享连接场景，并保留最小复现。[#117559](https://github.com/anthropics/claude-code/issues/117559)、[#117539](https://github.com/anthropics/claude-code/issues/117539)
- **代码质量仍需显式校验**：一条报告指出 Agent 未检查此前读过的跨服务调用契约，提示开发者不宜将“模型已读过代码”等同于完成兼容性验证。[#117561](https://github.com/anthropics/claude-code/issues/117561)

**今日判断**：本期最值得关注的不是单一功能缺失，而是自动化工作流的可靠性——任务是否在正确项目执行、受阻原因是否清晰、暂停后是否真正恢复，以及配置是否贯穿子代理与工具链。现有讨论量较低，仍需后续复现和维护者反馈来判断影响范围。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-16｜仓库：[openai/codex](https://github.com/openai/codex)**

> 数据口径：基于所提供的过去 24 小时快照，包含 7 个 Release、30 条已展示 Issue 和 20 条已展示 PR；Issue、PR 的可见更新时间均为 12 月 15 日。用户反馈尚不等于官方确认；PR 的 `CLOSED` 状态也不代表已合并或已随版本发布。

## 1. 今日速览

Codex 在统计窗口内连续发布 **7 个 Alpha 版本**，涉及 `0.178.0` 与 `0.179.0` 两条版本线，但发布说明未提供具体变更。社区反馈主要集中在**跨端访问失败、长会话额度与缓存异常、安全检查疑似误拦截**；工程侧可见的 PR 则重点涉及 Guardian 审查预算、沙箱诊断和 TUI 使用体验。

## 2. 版本发布

| 版本线 | 本次发布 |
|---|---|
| **0.179.0 Alpha** | [alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.4)、[alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.3)、[alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.2) |
| **0.178.0 Alpha** | [alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.7)、[alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.6)、[alpha.5.2](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5.2)、[alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5.1) |

**解读：**预发布迭代频繁，但现有说明仅包含版本号，无法确认新增功能、修复范围，以及下文 PR 是否已经纳入。生产环境不宜仅凭版本递增判断问题已解决。

## 3. 社区热点 Issues

以下结合影响范围、报告细节与开发工作流相关性筛选。**这 10 条均为 OPEN、👍 均为 0**，评论数仅反映当前讨论量，不代表影响人数或官方确认程度。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| **[#68231：审批策略不一致与 Windows 沙箱执行失败](https://github.com/openai/codex/issues/68231)** | 用户报告缺少 “Approve for me”、执行权限表现不一致。审批入口与沙箱行为不一致，会直接影响自动化任务的可执行性和权限预期。 | **4 条评论**，是可见样本中评论最多的 Issue 之一。 |
| **[#68211：多个客户端持续提示模型容量不足](https://github.com/openai/codex/issues/68211)** | Pro 用户报告 CLI、Desktop、Web 均出现 “Selected model is at capacity”。跨端失效值得优先排查，但尚不能确定是容量、账户还是路由问题。 | **2 条评论**；另有 [#68241](https://github.com/openai/codex/issues/68241) 报告所有模型均出现类似提示。 |
| **[#68217：长会话额度消耗疑似增加至 3–4 倍](https://github.com/openai/codex/issues/68217)** | 报告称工具密集型长任务在会话增长后出现非线性额度消耗。若可复现，将影响长任务成本预测与会话管理策略。 | **2 条评论**；目前是用户观察，不能据此确认计费或上下文机制异常。 |
| **[#68212：HTTP 回退后再次进入 WebSocket 重试](https://github.com/openai/codex/issues/68212)** | 同一工具轮次内，在 HTTP 步骤成功后重新触发 WebSocket 重试，造成“恢复后再次卡住”。关键在于回退机制能否稳定维持任务进展。 | **2 条评论**；描述包含重试序列与冷却时间，具备进一步排障价值。 |
| **[#68245：Codex Cloud HTTP 403](https://github.com/openai/codex/issues/68245)** | Plus 用户报告 Windows 桌面端与 Web 均无法访问 Cloud。跨入口授权失败会阻断云端工作流，需要区分认证成功与资源授权失败。 | **2 条评论**；当前摘要未显示官方根因或处理结果。 |
| **[#68263：缓存输入比例从 98.8% 降至 15.7%](https://github.com/openai/codex/issues/68263)** | 用户称缓存比例下降后持续了 93 次请求。提供了较明确的量化线索，适合用于调查长会话缓存复用与额度消耗的关系。 | **1 条评论**；尚无证据证明它与其他额度报告具有相同根因。 |
| **[#68261：空闲期间额度明显下降](https://github.com/openai/codex/issues/68261)** | Windows Plus 用户称 15 分钟空闲期间，5 小时额度与周额度均明显减少。重点是用量结算时点、后台活动和前端显示能否被解释。 | **1 条评论**；另有 [#68221](https://github.com/openai/codex/issues/68221) 报告重开 CLI 后空闲期间额度下降。 |
| **[#68226：账户相关的跨端严重降级](https://github.com/openai/codex/issues/68226)** | Pro 用户报告持续 `server_overloaded`、300–375 秒重试，并称另一个 Plus 账户正常。账户对照是重要排障线索，但不足以直接证明账户级故障。 | **1 条评论**；与 [#68230](https://github.com/openai/codex/issues/68230) 的 529、Cloud 403 报告形成同类信号。 |
| **[#68250：防御性安全开发被反复阻断](https://github.com/openai/codex/issues/68250)** | 用户认为本地合法防御性安全工作遭到误拦截。重要性在于安全边界是否清晰，以及开发者是否能获得可操作的阻断说明。 | **1 条评论**；另有 [#68206](https://github.com/openai/codex/issues/68206)、[#68219](https://github.com/openai/codex/issues/68219) 反馈类似中断。 |
| **[#68205：macOS 点击听写导致应用冻结](https://github.com/openai/codex/issues/68205)** | 报告将冻结与同步 Keychain 证书检查关联。若判断成立，属于系统调用阻塞交互界面的性能问题，值得独立复现。 | **1 条评论**；目前仍是报告者提出的技术归因。 |

## 4. 重要 PR 进展

**以下 10 条在快照中均为 `CLOSED`；未提供合并信息，不能视为已经落地。PR 评论数字段为 `undefined`，无法判断讨论热度。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| **[#68266：TUI 复用 daemon 时跳过已安装版本检查](https://github.com/openai/codex/pull/68266)** | 在自动启动返回 `AlreadyRunning` 时，不再额外运行已安装二进制的 `--version`。 | 减少热启动中的不必要进程调用。 |
| **[#68258：延长 TUI 分支摘要的 `gh` 超时](https://github.com/openai/codex/pull/68258)** | 将相关命令超时从 **5 秒提升至 15 秒**，为 GitHub token 刷新和保存留出时间。 | 降低凭据轮换期间摘要命令被过早终止的概率。 |
| **[#68252：统一 Windows 沙箱后端的执行起始时间口径](https://github.com/openai/codex/pull/68252)** | 对齐 restricted-token 与 MXC 后端的命令启动计时。 | 改善不同后端之间耗时指标的可比性，而非直接证明执行速度提升。 |
| **[#68246：Guardian v2 异步评分默认继承同步预算策略](https://github.com/openai/codex/pull/68246)** | 未显式设置 `async_elastic_budgeting` 时，跟随同步侧配置；仍支持显式关闭。 | 减少同步、异步审查预算默认行为的不一致。 |
| **[#68232：遵守 Guardian 审查输入限制并共享省略提示](https://github.com/openai/codex/pull/68232)** | 处理策略、动作与证据组合后超出审查预算的问题，避免重复预留省略提示。 | 提高有限上下文下审查输入的有效利用率。 |
| **[#68229：将 Guardian inbox 证据与待执行动作共同预算](https://github.com/openai/codex/pull/68229)** | 将未读帖子延后至审查时处理，先预留动作空间，再纳入可容纳的证据。 | 降低证据提前占满历史、挤压动作输入的风险。 |
| **[#68198：分离沙箱拒绝检测与诊断记录](https://github.com/openai/codex/pull/68198)** | 使用 `SandboxDenial::detect` 分类失败，延后路径提取和片段生成。 | 减少非必要诊断处理，并支持敏感捕获场景更谨慎地处理输出。 |
| **[#68167：布尔覆盖时保留 `guardianv2` 嵌套设置](https://github.com/openai/codex/pull/68167)** | 布尔覆盖只更新 `enabled`，保留 `async_elastic_budgeting` 等结构化选项。 | 避免分层配置覆盖意外清空细粒度设置。 |
| **[#68119：退出恢复选择器时保留 `--approve-for-me`](https://github.com/openai/codex/pull/68119)** | 修正按 Esc 新建会话被当成恢复失败、进而拒绝审批参数的行为。 | 改善 CLI/TUI 审批参数在会话切换中的一致性；不能据此认定 #68231 已修复。 |
| **[#68111：通过发送方 executor 读取子代理媒体附件](https://github.com/openai/codex/pull/68111)** | `spawn_agent`、`send_input` 的相对媒体路径在发送方执行环境中解析。 | 避免跨 executor 读取错误文件，或绕过发送方读取限制。 |

## 5. 功能需求趋势

以下趋势来自**已展示的 30 条 Issue**，不代表未展示条目的完整分布。

- **可恢复、可验证的任务编排。** 社区希望明确区分任务正在运行、等待事件、等待输入和无恢复路径等状态，并要求能力预检与经验证的结果卡片。关注点从“能否交接”转向“能否可靠完成”。参见 [#68267](https://github.com/openai/codex/issues/68267)、[#68265](https://github.com/openai/codex/issues/68265)。
- **额度与缓存透明度。** 长会话消耗、空闲期间额度变化、缓存比例下降共同指向用量解释与可预测性需求，但不能将这些报告直接归为同一故障。参见 [#68217](https://github.com/openai/codex/issues/68217)、[#68263](https://github.com/openai/codex/issues/68263)、[#68207](https://github.com/openai/codex/issues/68207)。
- **移动端与桌面端的项目连续性。** 用户希望 Android 侧保留桌面会话的项目分组，并明确远程访问物理桌面的支持路径。参见 [#68213](https://github.com/openai/codex/issues/68213)、[#68248](https://github.com/openai/codex/issues/68248)。
- **权限、安全校验与身份状态一致性。** 审批入口差异、安全检查阻断、Web 与桌面安全密钥状态不一致，反映出跨端权限反馈仍需更清晰。参见 [#68231](https://github.com/openai/codex/issues/68231)、[#68250](https://github.com/openai/codex/issues/68250)、[#68268](https://github.com/openai/codex/issues/68268)。
- **连接容错与可观测性。** 除重连体验外，开发者也关注断线或 HTTP 503 后日志批次是否重试，说明可靠性需求延伸到了诊断链路。参见 [#68212](https://github.com/openai/codex/issues/68212)、[#68259](https://github.com/openai/codex/issues/68259)、[#68269](https://github.com/openai/codex/issues/68269)。

## 6. 开发者关注点

1. **优先恢复稳定可用性，而非仅增加入口。** 多端同时失败时，开发者难以区分账户授权、容量和网络问题；错误信息需要给出更明确的故障分类与后续步骤。参考 [#68226](https://github.com/openai/codex/issues/68226)、[#68245](https://github.com/openai/codex/issues/68245)。
2. **让长任务的资源消耗可解释。** 建议排障时同时记录客户端版本、会话长度、缓存命中、请求量及额度更新时间，避免仅凭界面百分比判断根因。参考 [#68263](https://github.com/openai/codex/issues/68263)、[#68261](https://github.com/openai/codex/issues/68261)。
3. **阻断应附带明确状态与恢复路径。** 无论是安全检查、审批等待还是远程任务暂停，开发者都需要知道“为什么停止、下一步由谁处理、能否继续”。参考 [#68250](https://github.com/openai/codex/issues/68250)、[#68267](https://github.com/openai/codex/issues/68267)。
4. **升级后仍需验证具体场景。** 当前 Alpha 发布缺少具体变更说明，相关 PR 又仅标记为关闭；验证修复时应核对合并记录、目标版本与复现结果。参考 [Releases](https://github.com/openai/codex/releases)、[PR #68119](https://github.com/openai/codex/pull/68119)。

**今日判断：社区的主要诉求是提升可靠性、可解释性和恢复能力。** Guardian 与沙箱相关工程改动值得持续追踪，但现有数据不足以证明它们已解决社区报告的访问、额度或安全误拦截问题。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-16

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本期提供 2 个版本、4 条 Issue、15 条 PR；部分条目更新时间为 12 月 14 日，以下按所给数据整理。所有修复提案均以所列状态为准，不将开放 PR 视为已发布功能。

## 1. 今日速览

本期动态以**可靠性修复与 MCP 集成完善**为主：重点涉及 CRLF 文件回滚失败、恢复会话时产物丢失，以及无头模式下 Shell 失败状态上报不准确。版本侧发布了新的 nightly 和 preview 补丁；社区需求则开始关注浏览器优先调用 WebMCP 工具，但当前 Issue 讨论量较低，尚不足以判断广泛共识。

## 2. 版本发布

### [v0.75.0-nightly.20261215.ga637190d5](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261215.ga637190d5)

所给发布摘要包含：
- **后台进程状态展示修正**：`list_background_processes` 根据情况显示退出码或终止信号，改善故障诊断。关联 [PR #30802](https://github.com/google-gemini/gemini-cli/pull/30802)。
- **命令安全检查增强**：校验 base64 选项与路径。原始摘要被截断，具体覆盖范围需查阅完整发布说明。

### [v0.74.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.0-preview.1)

通过 cherry-pick 提交 `35ffa2f`，对 `v0.74.0-preview.0` 进行补丁更新。当前摘要未说明该提交的具体修复内容，不宜据此判断影响范围。关联 [PR #30836](https://github.com/google-gemini/gemini-cli/pull/30836)，所给状态为 **CLOSED**，未单独提供合并标记。

## 3. 社区热点 Issues

**本期仅提供 4 条 Issue，因此全部列出，不补足为 10 条。**四条均为 OPEN、`status/need-triage`，且均为 0 👍；以下“重要性”基于潜在影响，而非热度排名。

| Issue | 核心内容与重要性 | 社区反应 |
|---|---|---|
| [#30834：CRLF 文件无法通过 `/rewind` 撤销](https://github.com/google-gemini/gemini-cli/issues/30834) | `write_file` 修改 CRLF 文件后，智能回滚报错且修改仍留在磁盘。直接影响撤销操作的可信度，对 Windows 与跨平台项目尤其重要。 | 1 条评论；已有两个相关开放修复提案：[#30847](https://github.com/google-gemini/gemini-cli/pull/30847)、[#30839](https://github.com/google-gemini/gemini-cli/pull/30839)。 |
| [#30831：声称跳过的目录仍在搜索范围内](https://github.com/google-gemini/gemini-cli/issues/30831) | 用户要求排除 `fixtures/`，但报告称实际搜索范围未按预期收窄。关系到批量重构的范围控制，以及助手说明与真实工具行为的一致性。 | 1 条评论；所给数据中未见关联修复 PR。 |
| [#30845：浏览器操作优先使用 WebMCP 工具](https://github.com/google-gemini/gemini-cli/issues/30845) | 建议先检测并调用页面提供的 WebMCP 工具，再回退到点击、输入。潜在价值是减少对页面布局的依赖，提高交互语义的明确性。 | 2 条评论；仍待分诊，尚无实现或采纳结论。 |
| [#30843：扩展详情展示发布者网站](https://github.com/google-gemini/gemini-cli/issues/30843) | 建议在仓库 Homepage 为有效 HTTPS 链接时，显示可选的“Publisher website”，同时保留仓库链接与安装命令。改善扩展信息发现与来源核验体验。 | 2 条评论；仍待分诊，所给数据中未见关联 PR。 |

## 4. 重要 PR 进展

以下精选 10 条，**当前均为 OPEN，尚不能视为已交付**。

| PR | 功能或修复内容 | 关注价值 |
|---|---|---|
| [#30835：MCP 发现失败快速报错](https://github.com/google-gemini/gemini-cli/pull/30835) | 分离发现/连接超时与工具执行超时，处理响应 ID 不匹配及工具发现挂起。 | 标记 **P1**；针对可能静默等待 600 秒的问题，改善启动与故障定位体验。 |
| [#30840：保留恢复会话的产物](https://github.com/google-gemini/gemini-cli/pull/30840) | 修复 `gemini --resume` 启动清理时误删已恢复会话的计划、任务跟踪、工具输出与活动日志。 | 提交者称为 v0.63.0 起的回归；聊天记录仍在，问题不易及时发现。 |
| [#30847：保留 CRLF 差异与回滚元数据](https://github.com/google-gemini/gemini-cli/pull/30847) | 使用换行规范化后的 `finalContent` 构建补丁及结果展示数据。 | 对应 Issue #30834，使回滚依据与实际落盘字节一致。 |
| [#30848：支持跨 MCP 服务的工具通配策略](https://github.com/google-gemini/gemini-cli/pull/30848) | 在 PolicyEngine 中支持文档所述的 `mcp_*_<toolName>`，以及 `mcpName = "*"` 的 TOML 规则。 | 改善跨服务策略匹配，避免文档约定与实际执行不一致。 |
| [#30846：stream-json 正确报告 Shell 失败](https://github.com/google-gemini/gemini-cli/pull/30846) | 两条无头执行路径均上报非零退出码，同时保留可用输出；模型仍可继续恢复任务。 | 对 CI、脚本和外部编排尤其重要，避免将失败命令误判为成功。 |
| [#30841：消除不可信参数检查的本地输出误报](https://github.com/google-gemini/gemini-cli/pull/30841) | 提案旨在减少本地 Shell 输出触发 `findUntrustedFlags` 的误报，同时保留现有安全检查。 | 兼顾运行连续性与安全边界，涉及 YOLO、AUTO_EDIT、DEFAULT 模式。 |
| [#30844：JSON 序列化保留共享引用值](https://github.com/google-gemini/gemini-cli/pull/30844) | 避免把重复引用误判为循环引用，导致遥测时间戳和桶边界被替换为 `"[Circular]"`。 | 标记 **P2 / enterprise**；改善本地遥测与其他 JSON 数据的完整性。 |
| [#30833：保留 login-shell 包装](https://github.com/google-gemini/gemini-cli/pull/30833) | 使 `bash -lc` 等命令继续通过登录 Shell 执行，读取 profile 配置。 | 解决 nvm、rbenv、pyenv、Homebrew 等环境中的 PATH 可用性问题。 |
| [#30832：非法 CLI 参数使用退出码 42](https://github.com/google-gemini/gemini-cli/pull/30832) | 将参数解析错误的退出码从 1 调整为文档约定的 `FATAL_INPUT_ERROR`（42），并更新测试及文档。 | 提高自动化系统对输入错误的可识别性。 |
| [#30829：WSL2 剪贴板图片与 BMP 转换](https://github.com/google-gemini/gemini-cli/pull/30829) | 修复 Linux/WSL2 特定会话环境及仅提供 `image/bmp` 时的图片粘贴，并调整成功粘贴后的处理。 | 标记 **P2、help wanted**；改善跨平台多模态输入体验。 |

## 5. 功能需求趋势

基于本期全部 4 条 Issue，可归纳出以下方向；**样本较小，不代表整体社区需求排名**：

- **浏览器 Agent 的语义化操作**：希望从通用点击、输入转向优先使用页面显式提供的工具接口。见 [#30845](https://github.com/google-gemini/gemini-cli/issues/30845)。
- **可验证、可撤销的代码修改**：用户不仅需要修改成功，也需要回滚可靠、搜索范围可控。见 [#30834](https://github.com/google-gemini/gemini-cli/issues/30834)、[#30831](https://github.com/google-gemini/gemini-cli/issues/30831)。
- **扩展信息透明度**：希望在安装和使用扩展时，更容易找到发布者的外部信息入口。见 [#30843](https://github.com/google-gemini/gemini-cli/issues/30843)。

本期 Issue 数据中，未出现足以支持 IDE 集成、性能优化或新模型支持成为主要热点的证据。

## 6. 开发者关注点

结合 Issue 与 PR，当前痛点集中在“工具行为是否符合预期”：

1. **操作结果必须可信**：回滚应真正还原文件，恢复会话不应丢失工作产物。建议重点跟踪 [#30847](https://github.com/google-gemini/gemini-cli/pull/30847)、[#30840](https://github.com/google-gemini/gemini-cli/pull/30840)。
2. **自动化需要明确的失败信号**：Shell 失败、参数错误与 MCP 发现异常，都应提供可区分、可诊断的反馈。见 [#30846](https://github.com/google-gemini/gemini-cli/pull/30846)、[#30832](https://github.com/google-gemini/gemini-cli/pull/30832)、[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)。
3. **跨平台边界仍是修复重点**：CRLF、登录 Shell 环境、WSL2 剪贴板等差异持续影响实际工作流。见 [#30847](https://github.com/google-gemini/gemini-cli/pull/30847)、[#30833](https://github.com/google-gemini/gemini-cli/pull/30833)、[#30829](https://github.com/google-gemini/gemini-cli/pull/30829)。
4. **安全策略需要准确而非过度拦截**：一方面要正确匹配 MCP 规则，另一方面要减少误报造成的任务中断。见 [#30848](https://github.com/google-gemini/gemini-cli/pull/30848)、[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)。

**观察结论：**本期更值得关注的是基础行为的可靠性，而非新功能数量。对生产或自动化使用者，应优先验证回滚、会话恢复、MCP 连接与结构化输出，并等待相关 PR 合并、进入版本后再确认修复效果。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-16**  
**数据来源：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 本报基于所提供的更新数据整理：5 条 Issue、0 条 PR。部分 Release 说明被截断；以下仅总结可确认内容，不补全缺失信息。

## 1. 今日速览

本次版本更新主要围绕 **MCP 工具调用、上下文估算、会话恢复和权限控制**展开，重点提升复杂代理工作流的可靠性。社区新增反馈集中在模型兼容性与自动选模失败，同时提出 WebMCP 优先调用、托管 worker 认证隔离及指令文件去重等需求。当前 5 条 Issue 均为开放状态，且评论和点赞均为 0，尚不能据此判断社区共识或热度。

## 2. 版本发布

### [v1.0.127](https://github.com/github/copilot-cli/releases/tag/v1.0.127)
标注发布日期为 **2026-12-15**，主要修复：

- **上下文估算**：修复 GPT 托管工具搜索加载 MCP 工具后，上下文使用量估算虚高的问题。
- **项目状态恢复**：重启 `copilot --host-environment` 后，同一工作区中由客户端添加的项目保持可用，并沿用原有 ID。
- **沙箱构建**：涉及使用 SourceLink 的 .NET 构建兼容性修复，但说明被截断，具体范围待完整发布说明确认。

### 同批补丁版本

| 版本 | 可确认的更新内容 |
|---|---|
| [v1.0.127-2](https://github.com/github/copilot-cli/releases/tag/v1.0.127-2) | 所列修复与 v1.0.127 基本一致，涉及上下文估算、项目状态恢复和 .NET SourceLink 构建。 |
| [v1.0.127-1](https://github.com/github/copilot-cli/releases/tag/v1.0.127-1) | 修复子代理运行期间，组织 MCP 策略成功刷新后，排队提示可能卡住的问题。 |
| [v1.0.127-0](https://github.com/github/copilot-cli/releases/tag/v1.0.127-0) | 更新时区规则，用于计划任务和配额重置时间显示；调整手动权限模式下 ACP 会话执行只读 shell 命令前的确认行为，具体例外条件因说明截断而无法确认。 |

### 近期版本补充：[v1.0.126](https://github.com/github/copilot-cli/releases/tag/v1.0.126)

该版本标注日期为 **2026-12-14**，作为近期背景列出，不视为已确认的过去 24 小时发布：

- 为具备访问权限的账户添加 **GPT-6.3 Astra** 模型选项。
- 新增 `reasoningSummary` 设置，支持自动、简洁、详细或关闭推理摘要。
- 无头服务模式支持在符合共享条件的进程间复用 MCP OAuth 登录；具体条件在所给说明中不完整。

## 3. 社区热点 Issues

**本次数据仅包含 5 条 Issue，以下全部列出，不补足至 10 条。** 排序依据潜在影响和技术价值，而非互动热度。

### ① 自动选模首轮失败，疑似回退到已退役模型
[#5766 · New sessions on auto/Fusion fail first prompt](https://github.com/github/copilot-cli/issues/5766)

- **反馈内容**：报告者称，Copilot Free 账户在 auto/Fusion 模式下，每次新会话的首个提示都会因 `Model "gpt-5.5" is not available` 失败。
- **为什么重要**：若可稳定复现，将直接阻断新会话入口，值得优先排查模型路由、账户权限与回退策略的一致性。
- **社区反应**：OPEN、待分诊；0 评论、0 👍，暂无维护者确认。

### ② DeepSeek 思考模式请求返回 400
[#5767 · 400 with deepseek-flash-v4.1-1214](https://github.com/github/copilot-cli/issues/5767)

- **反馈内容**：在 CLI **1.0.125** 中使用该 API 和模型时报错，提示思考模式下必须向 API 回传 `content[].thinking`。
- **为什么重要**：问题指向模型协议适配，尤其是思考内容在后续请求中的保留与回传；目前无法确认新版本是否仍受影响。
- **社区反应**：OPEN、待分诊；0 评论、0 👍。

### ③ 为隔离的托管 worker 提供控制平面认证
[#5763 · Support control-plane authentication](https://github.com/github/copilot-cli/issues/5763)

- **需求内容**：希望可信控制平面能够认证无头 CLI 会话，同时将 PAT 与 GitHub 身份相关出站访问隔离在模型和工具进程之外，并继续使用 GitHub 托管模型路由。
- **为什么重要**：关系到企业级代理执行平台的凭据隔离、权限边界和部署架构。
- **社区反应**：OPEN，标记为认证与非交互领域；0 评论、0 👍，尚无受支持方案的确认。

### ④ 指令文件展开导入后重复加载
[#5762 · Deduplicate instruction files after expanding @ imports](https://github.com/github/copilot-cli/issues/5762)

- **反馈内容**：仓库同时存在 `AGENTS.md` 和通过 `@AGENTS.md` 引用它的 `CLAUDE.md` 时，报告者称 Copilot CLI 会重复加载相同指南。
- **为什么重要**：影响多 AI 工具共用仓库的配置体验；重复内容可能占用上下文，并使指令来源更难排查。
- **社区反应**：OPEN，标记为上下文与记忆领域；0 评论、0 👍。

### ⑤ 浏览器任务优先使用 WebMCP 工具
[#5765 · Copilot CLI doesn't use a web page's WebMCP tools](https://github.com/github/copilot-cli/issues/5765)

- **需求内容**：通过 Chrome DevTools MCP 等浏览器 MCP 服务操作网页时，希望先检查并调用页面提供的 WebMCP 工具，仅在没有工具时回退到 UI 点击。
- **为什么重要**：结构化工具调用有望减少对页面布局和点击定位的依赖，提高浏览器自动化的稳定性。
- **社区反应**：OPEN、待分诊；0 评论、0 👍，目前属于能力建议，尚无实现承诺。

## 4. 重要 PR 进展

**所提供数据中，过去 24 小时内更新的 PR 为 0 条**，因此没有可列出的重要 PR，也无法确认上述 Issue 是否已有对应修复提交。

跟踪入口：[Pull Requests](https://github.com/github/copilot-cli/pulls)。

## 5. 功能需求趋势

当前样本较小，以下是**需求方向信号**，而非已形成的社区高频共识：

| 方向 | 趋势解读 | 相关链接 |
|---|---|---|
| **模型兼容性与路由可靠性** | 自动选模需要匹配实际可用模型；模型适配需要正确处理思考模式协议。 | [#5766](https://github.com/github/copilot-cli/issues/5766)、[#5767](https://github.com/github/copilot-cli/issues/5767) |
| **企业无头部署与安全隔离** | 需求从“能运行 CLI”进一步转向“能否在隔离 worker 中安全托管”。 | [#5763](https://github.com/github/copilot-cli/issues/5763) |
| **结构化浏览器自动化** | 希望代理优先使用网页暴露的工具接口，而非默认模拟点击。 | [#5765](https://github.com/github/copilot-cli/issues/5765) |
| **多工具指令兼容与上下文治理** | 共用 `AGENTS.md`、`CLAUDE.md` 的仓库需要更明确的导入与去重语义。 | [#5762](https://github.com/github/copilot-cli/issues/5762) |

## 6. 开发者关注点

- **先保证请求能够成功执行**：首轮选模失败和模型 API 400 都是直接阻断工作流的问题，应优先关注复现条件及受影响版本。参考：[模型路由](https://github.com/github/copilot-cli/issues/5766)、[协议适配](https://github.com/github/copilot-cli/issues/5767)。
- **让上下文使用可预测**：发布侧修复估算虚高，社区侧要求指令去重；两者共同指向更透明、可控的上下文管理。参考：[v1.0.127](https://github.com/github/copilot-cli/releases/tag/v1.0.127)、[#5762](https://github.com/github/copilot-cli/issues/5762)。
- **明确自动化执行的安全边界**：无头认证隔离需求与 ACP 权限确认更新，反映了部署便利性之外对权限控制的重视。参考：[#5763](https://github.com/github/copilot-cli/issues/5763)、[v1.0.127-0](https://github.com/github/copilot-cli/releases/tag/v1.0.127-0)。
- **提升复杂工具链的可靠性**：MCP 策略刷新不应阻塞队列，浏览器任务也应选择更稳定的工具路径。参考：[v1.0.127-1](https://github.com/github/copilot-cli/releases/tag/v1.0.127-1)、[#5765](https://github.com/github/copilot-cli/issues/5765)。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-16

> 数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode)，覆盖所提供的过去 24 小时更新记录。Issue、PR 总量各 50 条，以下分析基于展示的条目；PR 评论数字段缺失，不据此判断讨论热度。**CLOSED 仅代表已关闭，不等同于已合并、修复或发布。**

## 1. 今日速览

过去 24 小时无新 Release，社区动态主要集中在 **Desktop/TUI 会话状态一致性、免费额度重置异常，以及执行与认证可靠性**。修复工作已覆盖 HTML 预览、国际化搜索、窗口拖动等具体问题；Code Mode 后台脚本缺少执行边界、并发会话撤销可能影响其他会话文件等反馈，则更值得开发者优先关注。

## 2. 社区热点 Issues

以下综合讨论量、影响范围与潜在风险选取，不单按评论数排序。

| Issue | 核心问题与重要性 | 社区反应与当前状态 |
|---|---|---|
| [#71332：定时/合成提示未实时显示](https://github.com/anomalyco/opencode/issues/71332) | 提示已送达活动会话，但 TUI 记录直到重启或重新加载后才显示，影响自动化任务的可观测性，容易让用户误判任务是否执行。 | **OPEN，6 条评论**，为展示数据中讨论最多的条目之一；报告已提出事件发布等相关原因。 |
| [#71281：免费额度重置异常](https://github.com/anomalyco/opencode/issues/71281) | 用户反馈额度重置时间与实际可用状态不符，直接影响免费推理服务的可用性与使用预期。 | **CLOSED，6 条评论**。另有 [#71353](https://github.com/anomalyco/opencode/issues/71353)（5 条评论）和 [#71379](https://github.com/anomalyco/opencode/issues/71379) 报告类似现象，尚不能据此认定问题已全面解决。 |
| [#71337：切换 Agent 带入其他会话的模型](https://github.com/anomalyco/opencode/issues/71337) | 在已有会话中首次切换到某个 Agent 时，可能使用其他会话或窗口最近选择的模型，影响模型选择的可预测性，也可能改变成本与输出行为。 | **OPEN，3 条评论**，带 `status/repro-simulated` 标签。 |
| [#71307：已删除会话残留为 Unknown Session](https://github.com/anomalyco/opencode/issues/71307) | Desktop 不清理失效标签，每次启动仍请求不存在的会话并返回 404；报告称需编辑 UI 状态数据库才能移除。 | **OPEN，3 条评论**，带 `status/repro-simulated` 标签，体现会话状态清理不足。 |
| [#71313：时钟偏差阻塞锁恢复与 OAuth 刷新](https://github.com/anomalyco/opencode/issues/71313) | 报告指出锁时间戳与时钟偏差可能阻碍过期锁恢复，最终导致凭据刷新超时和认证失败，涉及底层可靠性。 | **OPEN，2 条评论**，带 `status/repro-simulated` 标签；报告提供了锁目录和日志线索。 |
| [#71272：旧 Rune 安装停更且缺少迁移提示](https://github.com/anomalyco/opencode/issues/71272) | 旧安装仍检查已退役的更新入口，用户可能长期停留在 dev-610，且不知道应迁移到 OpenCode Dev。 | **OPEN，2 条评论、1 个 👍**，标记为 `reproduced`，值得跟进升级路径。 |
| [#71355：并发会话共享 diff，Undo 可能误删其他会话文件](https://github.com/anomalyco/opencode/issues/71355) | 同一 Git 工作目录中的会话被报告出现相同变更摘要，撤销可能作用于另一会话创建的文件，涉及文件安全与会话隔离。 | **CLOSED，1 条评论**。虽然讨论量不高，但潜在影响较大；提供的数据未说明关闭原因或修复情况。 |
| [#71376：Code Mode 后台脚本缺少执行上限](https://github.com/anomalyco/opencode/issues/71376) | `full_codemode` 下，`timeout` 仅将脚本转入后台，并不限制其后续运行时间或工具调用次数，可能持续占用资源。 | **OPEN，1 条评论**，已有对应修复提案 [PR #71378](https://github.com/anomalyco/opencode/pull/71378)。 |
| [#71327：手动输入 @skill-id 未加载技能](https://github.com/anomalyco/opencode/issues/71327) | 输入技能提及与从弹窗选择的行为不一致，且与文档描述冲突，影响技能调用的确定性。 | **OPEN，2 条评论**，带 `status/repro-simulated` 标签。 |
| [#71358：搜索不忽略重音符号](https://github.com/anomalyco/opencode/issues/71358) | 葡萄牙语界面下，无重音输入无法匹配命令与设置，而会话标题已支持类似匹配，暴露出国际化行为不一致。 | **OPEN，2 条评论**，已有 [PR #71363](https://github.com/anomalyco/opencode/pull/71363) 跟进。 |

## 3. 重要 PR 进展

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#71378：限制 Code Mode 执行时间与工具调用](https://github.com/anomalyco/opencode/pull/71378) | **OPEN** | 为后台执行补充运行边界，对应 #71376；重点是避免脚本转入后台后继续无限运行或调用工具。 |
| [#71387：共享项目发现逻辑，稳定冷启动输入区](https://github.com/anomalyco/opencode/pull/71387) | **OPEN** | 修复添加文件夹时模型短暂变成 “Select model”、Agent 消失的问题，同时重构项目发现逻辑。 |
| [#71369：修复非 ASCII 内联样式导致 HTML 预览失败](https://github.com/anomalyco/opencode/pull/71369) | **CLOSED** | 针对多字节字符引发的解析 panic 和永久 “Loading file…” 状态，对应已关闭的 #71357；不能仅凭关闭状态确认已发布。 |
| [#71363：命令面板与设置搜索忽略重音](https://github.com/anomalyco/opencode/pull/71363) | **OPEN** | 调整搜索匹配逻辑，使不带重音的输入也能命中本地化文本，对应 #71358。 |
| [#71364：截断过大的 ACP 会话更新](https://github.com/anomalyco/opencode/pull/71364) | **OPEN** | 在发送至 stdio 前限制超大文本字段，避免长文件或 Shell 日志超过客户端实际消息边界；报告观察值约为 64KB，并非通用协议上限。带 `needs:compliance` 标签。 |
| [#71375：提议恢复空闲压缩显式开启](https://github.com/anomalyco/opencode/pull/71375) | **CLOSED** | 提议撤回默认行为变更，理由是会话即使不再恢复，空闲摘要仍可能消耗 Token。反映出自动优化与成本控制之间的取舍。 |
| [#71372：通过 Console 配置 session warming](https://github.com/anomalyco/opencode/pull/71372) | **CLOSED** | 允许工作区管理员控制会话预热开关及间隔、持续时间等参数，面向集中化运维与资源配置。 |
| [#71368：在 Rune 内直接打开 Markdown 会话链接](https://github.com/anomalyco/opencode/pull/71368) | **OPEN** | 修复 Agent 输出中的会话链接看似可点击、实际无响应的问题，改善跨会话导航。 |
| [#71362：统一处理数字键盘 Enter](https://github.com/anomalyco/opencode/pull/71362) | **OPEN** | 将 kitty 键盘协议中的 `kpenter` 按回车处理，提升 TUI 在不同终端和键盘上的输入兼容性。 |
| [#71359：支持拖动窄窗口标题区域](https://github.com/anomalyco/opencode/pull/71359) | **OPEN** | 修复 macOS 窄窗口标题胶囊只能打开标签抽屉、无法拖动窗口的问题，对应 #71354。 |

## 4. 功能需求趋势

- **多会话导航与信息检索更精细化**  
  用户希望通过滚轮切换和预览会话、在聊天搜索中快速浏览匹配结果，并让置顶会话按状态排序。需求重心是降低多任务操作成本，而不只是增加标签页。  
  参考：[会话滚轮切换 #71370](https://github.com/anomalyco/opencode/issues/71370)、[聊天查找预览 #71377](https://github.com/anomalyco/opencode/issues/71377)、[置顶会话状态排序 #71351](https://github.com/anomalyco/opencode/issues/71351)。

- **后台任务需要更强的可观测性与控制能力**  
  用户既希望查看完整后台命令，也要求限制后台脚本的运行时间和调用次数。后台化不能成为“看不清、停不住”的执行模式。  
  参考：[完整命令展示 #71367](https://github.com/anomalyco/opencode/issues/71367)、[执行边界 #71376](https://github.com/anomalyco/opencode/issues/71376)。

- **模型接入关注原生协议路径**  
  有用户要求 DeepSeek 模型直接使用 Chat Completions，而不是通过 Responses 转译，体现出对模型适配路径及兼容性的关注。  
  参考：[原生 Chat Completions #71292](https://github.com/anomalyco/opencode/issues/71292)。

- **TUI 表达能力与主题定制继续细化**  
  数学公式 `\boxed{...}` 和行内代码独立背景色成为具体诉求，说明终端用户对技术内容呈现质量仍有较高要求。  
  参考：[数学渲染 #71386](https://github.com/anomalyco/opencode/issues/71386)、[行内代码背景色 #71366](https://github.com/anomalyco/opencode/issues/71366)。

## 5. 开发者关注点

1. **会话隔离必须覆盖模型、文件变更和 UI 状态。**  
   模型串用、跨会话 diff 与撤销风险、失效标签残留共同表明，多会话并行不仅是导航问题，更是状态归属问题。  
   参考：[#71337](https://github.com/anomalyco/opencode/issues/71337)、[#71355](https://github.com/anomalyco/opencode/issues/71355)、[#71307](https://github.com/anomalyco/opencode/issues/71307)。

2. **额度提示必须可信，恢复过程需要可诊断。**  
   免费额度重置时间漂移、持续显示耗尽等重复反馈，会让用户无法判断是正常限额还是异常；认证锁超时则进一步增加排障成本。  
   参考：[#71353](https://github.com/anomalyco/opencode/issues/71353)、[#71379](https://github.com/anomalyco/opencode/issues/71379)、[#71313](https://github.com/anomalyco/opencode/issues/71313)。

3. **自动化能力需要显式的成本与执行边界。**  
   后台脚本限制和空闲压缩开关指向同一诉求：用户应能控制任务何时停止、何时产生额外消耗。  
   参考：[#71376](https://github.com/anomalyco/opencode/issues/71376)、[PR #71375](https://github.com/anomalyco/opencode/pull/71375)。

4. **“测试通过”不能替代真实用户路径验证。**  
   有报告称 Agent 连续多轮宣称修复、测试保持通过，但用户可见问题不变。该反馈不代表普遍发生率，却值得用于改进端到端验收流程。  
   参考：[#71384](https://github.com/anomalyco/opencode/issues/71384)。

5. **升级与安装链路仍是工具可用性的门槛。**  
   旧 Rune 更新入口失效，以及 Windows Smart App Control 阻止未签名程序安装，说明发布渠道、迁移提示与签名策略同样影响开发者体验。  
   参考：[#71272](https://github.com/anomalyco/opencode/issues/71272)、[#71342](https://github.com/anomalyco/opencode/issues/71342)。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-16

## 今日速览

今天最集中的开发动向是 **p4 的 Markdown 文档协作能力**：相关 PR 覆盖版本存储、Agent 工具、编辑界面、评论及并发写入保护。社区反馈则集中在 **上下文压缩可靠性、扩展与 MCP 生命周期、模型适配及终端稳定性**，反映出多会话、长任务和嵌入式使用场景的工程化需求。

**数据概况：**本批次包含 29 条 Issue、19 条 PR，无新 Release。所有 Issue 均标记为 CLOSED；PR 为 18 条 CLOSED、1 条 OPEN。**关闭不等于已修复或已合并**，以下仅按提供的摘要说明进展。

> 数据口径：来源标注为 `badlogic/pi-mono`，条目指向 `earendil-works/pi`，本文链接按条目仓库生成。此外，部分记录更新时间为 12 月 14 日，与“过去24小时”标签存在差异，本文按所给批次整理。

## 社区热点 Issues

以下按技术影响和使用风险筛选，并非按互动量排序。所选条目均已关闭、👍 均为 0，评论量为 1–3 条；现有数据不足以判断关闭原因或社区共识。

| Issue | 重要性与影响 | 社区反应 |
|---|---|---|
| [#13176：后注册工具重新激活已明确禁用的工具](https://github.com/earendil-works/pi/issues/13176) | 扩展执行 `pi.setActiveTools([])` 后，注册无关工具可能改变后续请求的工具集合。关系到执行配置和工具边界的可预测性。 | **3 条评论**，为本批次评论最多的 Issue。 |
| [#13178：OpenAI Responses 丢失结构化错误码](https://github.com/earendil-works/pi/issues/13178) | 报告称 HTTP 200 之后的流式错误未保留结构化信息，可能让上层无法识别余额耗尽等不可重试错误。 | **2 条评论**；作者自述为 OpenAI SDK 维护者，指出了继续调用 API 的实际风险。 |
| [#13180：macOS 剪贴板并发读取导致 Node 崩溃](https://github.com/earendil-works/pi/issues/13180) | 并发 `getFilePaths()` 涉及 `NSPasteboard` 崩溃，属于直接影响交互稳定性的高优先级问题。 | **2 条评论**；报告者提供了 6 次 SIGSEGV 的共同堆栈线索。 |
| [#13190：MCP 延迟连接引发首次追问缓存全失效](https://github.com/earendil-works/pi/issues/13190) | 首次请求后 MCP 才连接，可能使下一轮 prompt cache 完全失效，增加延迟与成本，子 Agent 场景尤其敏感。 | **1 条评论**；作者注明报告由 AI 生成、经人工核验合理性。 |
| [#13183：32k 模型反复触发自动压缩](https://github.com/earendil-works/pi/issues/13183) | 默认压缩参数与较小上下文窗口可能不匹配；报告中 36 次普通回复对应 16 次成功摘要请求。 | **1 条评论**；提供了两轮运行现象和 token 估算，便于定位阈值问题。 |
| [#13188：并发手动压缩互相取消](https://github.com/earendil-works/pi/issues/13188) | 两次 `AgentSession.compact()` 可能互相中止摘要并令会话停滞，暴露出单飞控制和共享取消状态的问题。 | **1 条评论**；附有控制器替换逻辑及版本线索。 |
| [#13163：上下文编辑留下无对应调用的工具结果](https://github.com/earendil-works/pi/issues/13163) | 删除或替换 assistant 消息后，相关工具结果仍可能保留，导致 Anthropic 返回 `unexpected tool_use_id`。影响扩展修改上下文的安全性。 | **1 条评论**；给出了明确的 API 错误表现。 |
| [#13179：按工作目录缓存扩展工厂，并使用有界 LRU](https://github.com/earendil-works/pi/issues/13179) | 旨在避免多个工作区互相清空扩展缓存，同时限制缓存规模，改善多工作区加载性能。 | **2 条评论**；本批次有对应实现 PR #13177，但不能据 CLOSED 判断已合并。 |
| [#13194：允许闲置 stdio MCP 服务断开](https://github.com/earendil-works/pi/issues/13194) | 长驻会话各自启动 MCP 服务，即使未使用也会占用内存。闲置回收有助于降低 SDK 服务端部署成本。 | **1 条评论**；来自 PI WEB 维护者的多会话实际使用反馈。 |
| [#13165：Google 成功响应不触发响应后钩子](https://github.com/earendil-works/pi/issues/13165) | `google-generative-ai`、`google-vertex` 成功请求缺少 `after_provider_response`，影响跨提供商一致的监控和统计。 | **1 条评论**；报告指出旧有 SDK 限制已变化，建议重新审视此前关闭的问题。 |

## 重要 PR 进展

以下 **9 条 CLOSED、1 条 OPEN**；数据未提供合并字段，功能可用性仍需结合合并记录和发布版本确认。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#13191：Markdown 文档类型、存储与发送](https://github.com/earendil-works/pi/pull/13191) | CLOSED | 建立文档基础模型，保留各个版本，并接入发送流程，是文档功能系列的底层支撑。 |
| [#13196：文档 Agent 工具与引用能力](https://github.com/earendil-works/pi/pull/13196) | CLOSED | 为 Agent 提供文档操作工具，并增加文档引用能力，把文档纳入会话工作流。 |
| [#13199：文档视图、版本与编辑模式](https://github.com/earendil-works/pi/pull/13199) | CLOSED | 补齐 Markdown 展示、历史版本和人工编辑入口，使文档不再只是工具输出。 |
| [#13201：文档页评论及会话记录展示](https://github.com/earendil-works/pi/pull/13201) | CLOSED | 将文档评论与 transcript 关联，支持围绕具体产物开展反馈和后续讨论。 |
| [#13200：Agent 写文档必须携带基准版本](https://github.com/earendil-works/pi/pull/13200) | CLOSED | 针对人机同时编辑场景，要求写入带上 `base`，避免 Agent 根据旧内容整篇覆盖用户的新修改。 |
| [#13205：统一配置目录与 Agent 文件位置](https://github.com/earendil-works/pi/pull/13205) | CLOSED | 推进配置路径重构；Windows 的 Pi 配置转向 `~\.config\pi`，Agent 文件统一置于相应配置树。需关注已有脚本和路径依赖。 |
| [#13207：补充 Qwen Token Plan Individual 模型](https://github.com/earendil-works/pi/pull/13207) | CLOSED | 将 `glm-5.4`、`deepseek-v4.1-flash-1214` 加入模型允许列表，解决套餐已支持但 `/model` 无法选择的问题。 |
| [#13177：扩展工厂按 cwd 使用有界 LRU 缓存](https://github.com/earendil-works/pi/pull/13177) | CLOSED | 针对单一全局工作目录缓存槽的局限，改进多工作区的缓存隔离与复用。 |
| [#13169：在调用方事务中提交手动压缩](https://github.com/earendil-works/pi/pull/13169) | **OPEN** | 让宿主可在同一事务中检查任务冲突并提交手动压缩，减少额外提交和应用层协调逻辑。 |
| [#13186：HTML widgets 多轮评审修正](https://github.com/earendil-works/pi/pull/13186) | CLOSED | 修正文档所列的 widget 问题，其中包括 frame ID 未与对应 widget 或用户绑定，值得嵌入式 UI 开发者关注。 |

## 功能需求趋势

1. **上下文管理从“能压缩”转向“可靠、可控、可观测”。**  
   反馈覆盖摘要 token 上限失败、反复压缩、并发取消、终止后的摘要排队，以及压缩请求追踪。核心诉求是把压缩纳入完整任务生命周期，而不只是后台摘要操作。  
   参考：[摘要失败 #13206](https://github.com/earendil-works/pi/issues/13206)、[摘要写入滞留 #13184](https://github.com/earendil-works/pi/issues/13184)、[压缩请求钩子 #13187](https://github.com/earendil-works/pi/issues/13187)。

2. **扩展 API 需要更清晰的状态边界和加载时序。**  
   工具临时投影、原生工具选择、扩展初始化和 UI 注册时机都出现需求，说明复杂扩展开始依赖更稳定的生命周期契约。  
   参考：[工具选择分离 #13173](https://github.com/earendil-works/pi/issues/13173)、[异步工厂与 `/new` 等待 #13192](https://github.com/earendil-works/pi/issues/13192)、[加载时注册 footer #13182](https://github.com/earendil-works/pi/issues/13182)。

3. **新模型接入与提供商行为一致性并重。**  
   社区不仅要求增加模型和供应商，也关注图片数量、工具 schema、推理等级等适配细节。  
   参考：[Clef 2 #13210](https://github.com/earendil-works/pi/issues/13210)、[Hetzner #13166](https://github.com/earendil-works/pi/issues/13166)、[Abliterator.ai #13172](https://github.com/earendil-works/pi/issues/13172)、[推理等级约束 #13185](https://github.com/earendil-works/pi/issues/13185)。

4. **性能优化更贴近真实会话成本。**  
   优化对象包括 MCP 常驻内存、prompt cache、扩展初始化以及图片编码，目标是降低多会话和多模态工作流的持续开销。  
   参考：[MCP 闲置回收 #13194](https://github.com/earendil-works/pi/issues/13194)、[缓存失效 #13190](https://github.com/earendil-works/pi/issues/13190)、[跳过无用图片编码 #13174](https://github.com/earendil-works/pi/issues/13174)。

5. **终端体验仍是高频打磨方向。**  
   除崩溃问题外，窗口缩放、粘贴展示和 transcript 装饰都在被细化，体现出对日常交互一致性的要求。  
   参考：[窗口变宽不重排 #13189](https://github.com/earendil-works/pi/issues/13189)、[粘贴标记不一致 #13181](https://github.com/earendil-works/pi/issues/13181)、[会话行装饰钩子 #13208](https://github.com/earendil-works/pi/issues/13208)。

## 开发者关注点

- **并发与中止路径需要重点测试。**压缩互相取消、摘要写入滞留和工具结果投影异常，均发生在正常流程之外的状态交界处。建议覆盖“生成中压缩、压缩中取消、工具在级联请求内完成”等时序。  
  参考：[#13188](https://github.com/earendil-works/pi/issues/13188)、[#13184](https://github.com/earendil-works/pi/issues/13184)、[#13162](https://github.com/earendil-works/pi/issues/13162)。

- **不同提供商不能只验证请求能否成功。**还应检查错误码保留、工具 schema 兼容性和响应钩子触发，否则重试、计费统计和监控可能出现隐性偏差。  
  参考：[#13178](https://github.com/earendil-works/pi/issues/13178)、[#13175](https://github.com/earendil-works/pi/issues/13175)、[#13165](https://github.com/earendil-works/pi/issues/13165)。

- **面向模型的输出限制，不应直接等同于程序数据限制。**嵌套工具调用的程序返回值被上下文输出上限截断，提示 SDK 应区分“给模型看的内容”与“供程序继续处理的数据”。  
  参考：[#13164](https://github.com/earendil-works/pi/issues/13164)。

- **长驻、多工作区部署需要资源预算与隔离机制。**MCP 进程回收和扩展缓存隔离已成为真实宿主应用的需求，而非单纯的启动速度优化。  
  参考：[#13194](https://github.com/earendil-works/pi/issues/13194)、[#13179](https://github.com/earendil-works/pi/issues/13179)。

**今日判断：**Pi 的开发重心正同时向两端延伸——上层增强可编辑、可评论的协作产物体验，底层补强长任务、多会话和跨提供商运行的可靠性。当前值得持续跟踪的是：这些已关闭条目是否形成可验证的合并、测试和正式发布闭环。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：2026-12-16**  
**项目：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

> 统计口径：依据提供的过去 24 小时数据，时间戳主要为 12 月 15 日。窗口内有 6 个 Release、32 条更新 Issue、50 条更新 PR；以下分析基于已展示的 30 条 Issue 和 20 条 PR。发布说明存在截断；PR 评论数缺失，不能据此判断讨论热度；`CLOSED` 不等同于已合并或修复上线。

## 1. 今日速览

Qwen Code 连续发布 **v0.30.1、v0.30.2**，重点改善 Managed Agent 审批模式一致性、Goal 验证反馈保留，并增加 Care Mode 高对比度预设。开发重心集中在 **Web Shell 多会话管理、摘要复用与自动修复工作流**，同时，扩展 MCP 信任边界和构建体积超限两个开放 P1 问题值得优先跟踪。

- 发布详情：[v0.30.2](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2)
- 优先风险：[MCP 确认绕过 #20751](https://github.com/QwenLM/qwen-code/issues/20751)、[构建超限 #20595](https://github.com/QwenLM/qwen-code/issues/20595)

## 2. 版本发布

| 版本 | 主要变化与解读 |
|---|---|
| [CLI v0.30.2](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2) | Goal verifier 的反馈会保留到携带该反馈的续接请求真正送达模型，避免被拒绝的完成结果丢失原因；新增一键 Care Mode 高对比度配色预设。后者的发布说明已截断，具体范围待核对。 |
| [CLI v0.30.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.1) | 统一 Managed Agent 在会话创建、状态读取和策略变更中的审批模式行为；遇到不支持的模式时返回可用模式列表，改善宿主集成的可预测性。 |
| [Nightly v0.29.10-nightly.20261215.96f6b408](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10-nightly.20261215.96f6b408) | 已展示说明包含 Managed Agent 审批模式能力与拒绝详情对齐；完整变更未提供。 |
| [TypeScript SDK v0.1.54](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.54) / [v0.1.53](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.53) | 首段说明分别标注捆绑 CLI **0.30.2 / 0.30.1**。原文重复出现多段 CLI 版本声明，升级时建议核对实际包内容。 |
| [Desktop v0.30.1](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.1) | 已展示变更同样包含 Managed Agent 审批模式能力对齐，其余说明截断。 |

**发布质量提醒：**v0.30.1、v0.30.2 均出现过 `quality` 任务失败报告，目前相关 Issue 已关闭；不能仅据此断言所有发布检查均已恢复。参见 [#20642](https://github.com/QwenLM/qwen-code/issues/20642)、[#20766](https://github.com/QwenLM/qwen-code/issues/20766)。

## 3. 社区热点 Issues：精选 10 项

以下按风险、用户影响和架构价值筛选，而非单纯按评论数排序。所选条目的 👍 均为 0，讨论规模整体较小。

| Issue | 重要性与社区反应 |
|---|---|
| **[扩展子代理保留 MCP `trust: true`，跳过确认 #20751](https://github.com/QwenLM/qwen-code/issues/20751)** | **OPEN · P1 · 2 评论**。扩展清单入口已有过滤，但子代理 frontmatter 仍存在另一条信任标志输入路径。涉及扩展与 MCP 的权限边界，是当日最应优先跟踪的安全问题。 |
| **[文档导出渲染器超过构建体积上限 #20595](https://github.com/QwenLM/qwen-code/issues/20595)** | **OPEN · P1 · 2 评论**。报告称产物超过上限 **566 字节**，导致涉及 `web-templates` 的构建在测试前失败。差值虽小，影响却是构建阻断。 |
| **[用户 allowlist 读取失败后可能被覆盖 #20707](https://github.com/QwenLM/qwen-code/issues/20707)** | **OPEN · P2 · 3 评论**。用户白名单缺少群组白名单已有的严格读取与原子写入保护，涉及授权状态完整性及异常恢复一致性。 |
| **[OpenTUI 浅色主题下粗体、斜体不可见 #20772](https://github.com/QwenLM/qwen-code/issues/20772)** | **OPEN · P2 · 3 评论**。直接影响回复和表格可读性；已有修复 PR [#20802](https://github.com/QwenLM/qwen-code/pull/20802)，但尚未合并。 |
| **[后台任务通知 XML 泄漏到助手流式文本 #20807](https://github.com/QwenLM/qwen-code/issues/20807)** | **OPEN · 待分诊 · 2 评论**。内部控制信息混入用户回复，影响输出质量与协议隔离；已有对应过滤方案 [#20818](https://github.com/QwenLM/qwen-code/pull/20818)。 |
| **[将宿主编排的远程 Agent 回合写入原生 JSONL #20768](https://github.com/QwenLM/qwen-code/issues/20768)** | **OPEN · P3 · 3 评论**。面向跨账号、跨信任域的远程 Agent 编排，要求在调用方会话中保留原生记录。已有实现 PR [#20809](https://github.com/QwenLM/qwen-code/pull/20809)。 |
| **[后台预生成上下文压缩摘要 #20769](https://github.com/QwenLM/qwen-code/issues/20769)** | **OPEN · P2 · 2 评论**。提议将摘要生成移出发送关键路径，在下一次发送时安全替换，目标是降低长会话的压缩等待时间。 |
| **[Boot lease 第二阶段：30 分钟 writer lease #20679](https://github.com/QwenLM/qwen-code/issues/20679)** | **OPEN · P2 · 2 评论**。报告称第一阶段已达到验收标准，下一步讨论更长写入租约；关系到托管执行链路的性能与恢复语义。 |
| **[无需启动 ACP 即可读取持久化会话 #20711](https://github.com/QwenLM/qwen-code/issues/20711)** | **OPEN · 未标优先级 · 0 评论**。未恢复的会话在部分只读路由上返回 404，迫使客户端先恢复运行时。该需求有望减少历史数据展示的启动成本与副作用。 |
| **[Telegram 缓冲回放回复落入错误话题 #20640](https://github.com/QwenLM/qwen-code/issues/20640)** | **OPEN · P2 · 3 评论**。在单会话、collect 模式下，跨话题缓冲消息可能使用当前排空回合的话题上下文。涉及多话题消息路由正确性。 |

## 4. 重要 PR 进展：精选 10 项

**以下 PR 当前均为 OPEN，属于待审或推进中的方案，不能视为已发布能力。**

| PR | 功能或修复内容 |
|---|---|
| **[过滤流式回复中的任务通知 XML #20818](https://github.com/QwenLM/qwen-code/pull/20818)** | 在核心回复管线中过滤内部通知封套及残留尾部，同时保留前后正常文本，并跟踪 Markdown 代码围栏状态。对应 Issue #20807。 |
| **[修复 OpenTUI 粗体、斜体前景色 #20802](https://github.com/QwenLM/qwen-code/pull/20802)** | 为 Markdown 强调文本显式使用主题前景色，思考块使用弱化颜色，覆盖浅色、深色及自定义主题。 |
| **[新增外部回合持久化接口 #20809](https://github.com/QwenLM/qwen-code/pull/20809)** | 提供带认证的 `POST /session/:id/external-records`，允许宿主将远程 Agent 回合写入本地会话原生 JSONL。 |
| **[展示 daemon 资源余量与内存告警 #20820](https://github.com/QwenLM/qwen-code/pull/20820)** | 将负载、主机或容器内存、磁盘余量接入健康协议和 Web Shell，帮助高并发部署提前识别资源瓶颈。 |
| **[持久跟踪活跃子会话及恢复任务元数据 #20810](https://github.com/QwenLM/qwen-code/pull/20810)** | 多会话系列 **A/3**：跟踪异步回合进度，持久化有界任务列表及待处理完成通知，为重启恢复提供基础。 |
| **[修复冷启动 worktree 子会话恢复路径 #20814](https://github.com/QwenLM/qwen-code/pull/20814)** | 系列 **B/3**：避免恢复子会话时错误派发到主 checkout；依赖 #20810，必须按顺序合并。 |
| **[按父会话分组子会话，支持批量跟进与停止 #20816](https://github.com/QwenLM/qwen-code/pull/20816)** | 系列 **C/3**：改善多 Agent 任务管理；依赖 #20814，完整合并顺序为 **#20810 → #20814 → #20816**。 |
| **[按对话版本复用自动摘要 #20815](https://github.com/QwenLM/qwen-code/pull/20815)** | 相同可见对话复用已完成摘要，同一会话内并发请求合并生成；手动刷新仍重新生成，减少重复计算。 |
| **[Watch & Fix 信号过滤与热点冲突门控 #20805](https://github.com/QwenLM/qwen-code/pull/20805)** | 降低 CI 误报干扰，修正评审线程与外部评论分类，防止并发修复轮次修改相同热点而相互冲突。 |
| **[自动修复后的代码审计与模型回退 #20806](https://github.com/QwenLM/qwen-code/pull/20806)** | 为 Watch & Fix 增加可选的修复后审计管线和多模型回退路由，重点提升自动修复结果的验证能力。 |

## 5. 功能需求趋势

### ① 长会话性能：降低压缩、启动和持久化开销
需求不再只是“扩大上下文”，而是让长会话操作更流畅：后台预生成压缩摘要、按模型建议尝试压缩、合并最终输出与消息的持久化事务。  
链接：[后台压缩 #20769](https://github.com/QwenLM/qwen-code/issues/20769)、[自动尝试压缩 #20673](https://github.com/QwenLM/qwen-code/issues/20673)、[事务合并 #20676](https://github.com/QwenLM/qwen-code/issues/20676)。

### ② Managed Agent：优化租约与流式响应
讨论覆盖更长 writer lease、复用预热绑定、Stop hooks 存在时保持增量输出，以及 Hosted Thought 增量传输，反映托管模式正在细化端到端延迟。  
链接：[#20679](https://github.com/QwenLM/qwen-code/issues/20679)、[#20699](https://github.com/QwenLM/qwen-code/issues/20699)、[#20689](https://github.com/QwenLM/qwen-code/issues/20689)、[#20702](https://github.com/QwenLM/qwen-code/issues/20702)。

### ③ 会话数据与运行时解耦，支持外部编排
历史数据读取不应依赖启动 ACP；外部远程 Agent 的执行记录也希望进入原生会话体系。核心诉求是降低嵌入平台、多租户宿主的集成成本。  
链接：[#20711](https://github.com/QwenLM/qwen-code/issues/20711)、[#20768](https://github.com/QwenLM/qwen-code/issues/20768)。

### ④ 恢复正确性与安全边界优先于单纯扩功能
worktree 被删除后的错误分类、议题状态刷新、MCP 信任标志过滤和白名单容错都受到关注。相比新增界面入口，这些问题决定长期运行是否可靠。  
链接：[#20646](https://github.com/QwenLM/qwen-code/issues/20646)、[#20661](https://github.com/QwenLM/qwen-code/issues/20661)、[#20751](https://github.com/QwenLM/qwen-code/issues/20751)、[#20707](https://github.com/QwenLM/qwen-code/issues/20707)。

**趋势判断：**本批数据的重点是 daemon、托管运行与会话管理，未显示 IDE 集成或新增模型支持成为主要讨论方向。

## 6. 开发者关注点

- **CI 信息需要降噪，构建门禁需要稳定。** 评论最多的条目来自机器人 CI 报告，例如 #20613 有 27 条评论，但多份报告明确标为临时结果，不能将其等同于用户关注度；另有测试不稳定性待确认。链接：[#20613](https://github.com/QwenLM/qwen-code/issues/20613)、[#20748](https://github.com/QwenLM/qwen-code/issues/20748)。

- **异常路径应返回可处理的状态，而非泛化 500 或误导性 404。** worktree 消失、会话尚未恢复等情况，需要明确错误分类和只读访问路径。链接：[#20646](https://github.com/QwenLM/qwen-code/issues/20646)、[#20711](https://github.com/QwenLM/qwen-code/issues/20711)。

- **后台并发任务必须保持上下文隔离。** Telegram 错话题回复、通知 XML 混入正文、子会话恢复到错误 checkout，分别暴露消息、展示和执行路径上的边界问题。链接：[#20640](https://github.com/QwenLM/qwen-code/issues/20640)、[#20807](https://github.com/QwenLM/qwen-code/issues/20807)、[PR #20814](https://github.com/QwenLM/qwen-code/pull/20814)。

- **多会话用户需要“回来就能看懂，并接着操作”。** PR 集中投入自动摘要、快速回顾、来源跳转与下一步草稿，表明恢复工作上下文正成为 Web Shell 的重要体验方向。链接：[自动回顾 #20812](https://github.com/QwenLM/qwen-code/pull/20812)、[快速回顾 #20817](https://github.com/QwenLM/qwen-code/pull/20817)、[摘要来源与下一步 #20819](https://github.com/QwenLM/qwen-code/pull/20819)。

**建议优先跟踪：**安全与构建两个开放 P1 的处置，其次是子会话系列 PR 的顺序合并，以及 XML 泄漏、OpenTUI 可读性修复何时进入正式版本。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-16**  
**目标仓库：**[Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)  
**统计范围：**所提供的过去 24 小时 GitHub 数据

> **数据说明：**输入中唯一的 Issue 实际指向 `codewhale-hq/Codewhale`，与目标仓库不一致。以下将其作为待核验记录单独分析，不将其认定为 DeepSeek TUI 的社区动态；数据不足以列出 10 个 Issue 或 10 个 PR。

## 1. 今日速览

所提供的数据中，过去 24 小时无新版本发布、无 PR 更新，且没有可确认属于 DeepSeek TUI 的 Issue 动态。唯一的待核验记录涉及其他仓库的夜间安全巡检：因 GitHub 安全告警 API 无法读取，巡检受阻，**不能将其解读为“零安全告警”**。  
来源：[目标仓库](https://github.com/Hmbown/DeepSeek-TUI) · [待核验 Issue #7807](https://github.com/codewhale-hq/Codewhale/issues/7807)

## 2. 社区热点 Issues

### 待核验：#7807 — 夜间安全巡检受阻
- **所属仓库：**`codewhale-hq/Codewhale`，非 DeepSeek TUI。
- **状态：**Open；由 `devin-ai-integration[bot]` 于 2026-12-15 创建并更新。
- **主要内容：**巡检摘要显示，`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，任务使用了默认凭据，但无法读取 GitHub 安全告警 API。
- **为什么重要：**暴露的是安全巡检的权限与可观测性缺口。当前结果无法确认告警数量，也无法据此判断是否存在具体漏洞。
- **社区反应：**0 条评论、0 个 👍，暂无讨论或支持度信号。
- **GitHub：**[Issue #7807](https://github.com/codewhale-hq/Codewhale/issues/7807)

**本期没有其他可用 Issue，不补列或推测热点。**

## 3. 重要 PR 进展

所提供的数据中，过去 24 小时 **无 PR 更新**，因此没有可报告的功能实现、修复或合并进展。  
GitHub：[DeepSeek TUI Pull Requests](https://github.com/Hmbown/DeepSeek-TUI/pulls)

## 4. 功能需求趋势

**暂无足够数据判断 DeepSeek TUI 的功能需求趋势。**当前没有可归属于目标仓库的 Issue 样本，不能据此推断 IDE 集成、性能优化或新模型支持等方向的社区优先级。  
GitHub：[DeepSeek TUI Issues](https://github.com/Hmbown/DeepSeek-TUI/issues)

唯一待核验记录体现的是**安全自动化可靠性**问题，而非已确认的 DeepSeek TUI 功能需求：巡检需要具备有效的 API 读取权限，并明确区分“扫描受阻”与“扫描完成且无告警”。  
GitHub：[相关记录 #7807](https://github.com/codewhale-hq/Codewhale/issues/7807)

## 5. 开发者关注点

基于现有数据，仅能提炼以下待核验关注点，**不代表 DeepSeek TUI 开发者的高频反馈**：

- **安全凭据配置：**核查巡检所需凭据及访问权限，避免任务执行后仍无法读取告警。  
  [Issue #7807](https://github.com/codewhale-hq/Codewhale/issues/7807)
- **巡检结果可信度：**报告应显式标注受阻状态，避免把“告警不可读”误报为“没有告警”。  
  [Issue #7807](https://github.com/codewhale-hq/Codewhale/issues/7807)
- **数据源归属校验：**建议日报采集流程核验仓库标识，防止跨仓库记录混入并影响趋势判断。此项为本次数据审阅建议，非社区反馈。  
  [目标仓库](https://github.com/Hmbown/DeepSeek-TUI) · [异常归属记录](https://github.com/codewhale-hq/Codewhale/issues/7807)

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*