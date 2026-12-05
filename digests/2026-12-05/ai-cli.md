# AI CLI 工具社区动态日报 2026-12-05

> 生成时间: 2026-12-05 03:22 UTC | 覆盖工具: 9 个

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
**日期：2026-12-05｜依据所提供的社区动态快照**

> **口径说明：**“活跃度”指统计窗口内更新的记录数，不等于新增数量；各仓库样本覆盖率不同，不宜直接据此排名产品质量。Issue 为用户反馈，PR 的 CLOSED 不等于已合并或已发布；下文将已发布能力与开发中方向分开讨论。

## 1. 生态全景

AI CLI 正从单轮代码助手，扩展为连接终端、桌面、远程环境与多代理的开发执行平台，竞争重点也从“能否生成代码”转向“能否可靠完成任务”。MCP、插件与 ACP 持续扩张工具边界，但同时带来了上下文膨胀、认证兼容、断线恢复和权限一致性问题。多会话与子代理应用越深入，模型选择、资源限额、状态持久化和失败恢复就越成为核心能力。当前多个项目呈现明显的**可靠性补强与企业治理**取向，但多数 Issue 互动较少，不能将方向性信号理解为已形成广泛社区共识。

## 2. 各工具活跃度对比

| 工具 | Issues 更新数 | PR 更新数 | Release 情况 | 本期主要焦点 |
|---|---:|---:|---|---|
| **Claude Code** | 50；展示30 | 0 | 1个：v2.1.337 | Git 地址安装插件、mod 交互；会话生命周期与桌面集成 |
| **OpenAI Codex** | 提供30 | 提供20 | 4个：0.176.0 Alpha 系列 | 成本与容量、远程可靠性、模型状态与请求追踪 |
| **Gemini CLI** | 2 | 10 | 1个：v0.73.0 Nightly | Docker 运行时、MCP 兼容、删除安全与工具超时 |
| **GitHub Copilot CLI** | 8 | 1 | 3个：v1.0.121、v1.0.122-0/-1 | 企业沙箱策略、跨工作区 MCP、浏览器自动化 |
| **Kimi Code CLI** | 0 | 0 | 无 | 所给窗口内无活动 |
| **OpenCode** | 44；展示30 | 50；提供20 | 1个：v2.4.5 | MCP 断线恢复、子代理限流、Provider 与运行时兼容 |
| **Pi** | 13 | 3 | 无 | 输入安全、终端兼容、启动与长会话性能 |
| **Qwen Code** | 7 | 24；提供20 | 无；有 nightly 发布失败报告 | Hosted Harness 调度、会话恢复、CI 与发布质量 |
| **DeepSeek TUI** | 1 | 7 | 无 | Termux 持久化故障、服务商接入与依赖维护 |

**阅读提示：**
- OpenCode、Claude Code 的 Issue 更新量，以及 OpenCode、Qwen Code 的 PR 更新量较突出；但“提供数量”不能当作仓库完整总量。
- Copilot CLI 的 Issue/PR 实际更新日期为 12 月 4 日，纳入本次日报窗口。
- Pi 条目实际指向 `earendil-works/pi`，DeepSeek TUI 条目指向 `codewhale-hq/Codewhale`；两者与来源标签的关系未确认。
- Kimi 的单日无活动，不代表长期不活跃或项目停滞。

## 3. 共同关注的功能方向

| 共同方向 | 涉及工具 | 具体诉求与进展 |
|---|---|---|
| **会话连续性与状态隔离** | Claude Code、Codex、OpenCode、Copilot CLI、Qwen Code、DeepSeek TUI | 恢复后保留工具与历史、避免隐式分叉、隔离侧聊状态、支持跨端/worktree 会话，以及确保子代理正常退出 |
| **MCP 接入与工具发现可靠性** | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode | 配置存在不等于调用可用；需处理结构化结果、OAuth、变量展开、缓存目录与断线恢复。OpenCode 已发布重连相关能力，Gemini 两项兼容修复仍为开放 PR |
| **上下文与执行成本治理** | Codex、Copilot CLI、Qwen Code、OpenCode、Pi | 控制工具目录占用、避免重复压缩与长历史处理开销，明确子代理模型和并发；Codex、Qwen Code 均出现精简工具目录的 PR |
| **权限与安全的可预测性** | Claude Code、Codex、Copilot CLI、Gemini CLI、Pi | 合法任务被拦截后的诊断与恢复、显式目录/Docker 授权、沙箱策略，以及删除和粘贴操作的安全边界 |
| **跨平台与受限环境兼容** | Codex、Copilot CLI、OpenCode、Pi、DeepSeek TUI | 覆盖 LXC 沙箱、受管 Windows、Nix、嵌套终端、Android/Termux，而非只验证标准桌面终端 |
| **可观测性与结果可信度** | Codex、OpenCode、Qwen Code、Copilot CLI | 展示实际模型、追踪轮次与请求、输出可读日志、区分审批与执行结果，并管理遥测文件增长 |

这些方向共同说明：**集成广度正在转化为工程复杂度，工具的失败行为与正常路径同样重要。**

## 4. 差异化定位分析

以下为本期动态呈现的侧重，并非对产品完整能力的定论。

| 工具 | 功能与技术路线侧重 | 更值得哪些用户评估 |
|---|---|---|
| **Claude Code** | 插件、MCP、hooks 与项目级多会话协作；强调终端和桌面入口衔接 | 已有本地工具链、需要项目编排与插件扩展的团队；重点验证恢复和跨端一致性 |
| **Codex** | app-server、线程生命周期、远程协作及策略管理；代码侧加强模型状态和请求追踪 | 需要嵌入式客户端、远程执行和企业策略集成的团队；重点验证成本与失败恢复 |
| **Gemini CLI** | Docker/沙箱交付、MCP 协议兼容和编辑工具正确性 | 容器化部署与自建 MCP 集成用户；Nightly 需单独验证，破坏性操作应谨慎 |
| **Copilot CLI** | 组织安全策略、ACP/SDK、BYOK 和浏览器自动化 | 企业受管环境与复杂集成场景；应在真实安全策略和大型工具目录下验收 |
| **OpenCode** | 多 Provider、ACP 后端、插件扩展与多运行时；兼顾 TUI/桌面和代理资源治理 | 重视模型选择与可扩展性的开发者；需承担 V2 迁移和跨 Provider 回归成本 |
| **Pi** | 终端交互、模型配置一致性及低开销；开发中增加管理员托管配置 | 重视终端体验、可配置性和性能的用户；输入完整性问题应优先核验 |
| **Qwen Code** | Hosted Harness、daemon、WebShell 与会话调度，优化托管执行链路 | 构建托管 Agent 或多工作区执行服务的团队；关注调度测量、恢复与发布质量 |
| **DeepSeek TUI** | 本期实际条目侧重 Rust 依赖、多服务商接入与 Termux 适配 | 移动终端及 OpenAI 兼容服务商用户；仓库身份和受限环境表现需先确认 |
| **Kimi Code CLI** | 本窗口缺乏证据 | 无法仅凭本期数据判断定位变化或技术进展 |

## 5. 社区热度与成熟度

### 活跃度：OpenCode 的可见开发活动最突出

- **OpenCode：44 条 Issue、50 条 PR 更新**，体现较高的开发与维护吞吐；样本中最高单条 Issue 为 **7 条评论**，在本批材料里相对突出。
- **Claude Code：50 条 Issue 更新**，说明反馈入口活跃；但没有提供同期 PR 更新，无法观察对应修复吞吐，不能解读为“无开发进展”。
- **Qwen Code：7 条 Issue、24 条 PR 更新**，活动更偏工程实施、调度优化和质量保障。
- **Codex、Copilot CLI** 分别发布 **4 个 Alpha、3 个版本**，显示较密集的交付节奏；但版本数不等于功能增量。
- **Gemini CLI、Pi、DeepSeek TUI** 本期主要体现专项维护，小样本不足以支持长期活跃度结论。

### 成熟度：应看工程治理，而非只看发布频率

本期可见的成熟度信号包括：

1. **企业控制明确化**：Copilot CLI 已发布“强制沙箱下允许 allow-all、外部工具独立授权”的策略；Codex 和 Pi 的相关 PR 则体现治理方向。
2. **异常恢复产品化**：OpenCode 已发布 MCP 断线后保留工具并在调用时重连的能力，不再只把断线当作一次性错误。
3. **可观测性与质量门禁加强**：Codex 的轮次追踪、Qwen Code 的安装包验收与 flaky 分诊、Gemini 的发布权限检查，均是工程治理信号，但部分仍在开发中。

**总体判断：**多个项目正快速迭代平台级能力，但都仍暴露会话、权限或环境边界问题。仅凭本期数据，无法给出可信的“最成熟工具”总排名；多数 Issue 只有 **0–2 条评论、0 个点赞**，也不支持广泛故障率比较。

## 6. 值得关注的趋势信号

### ① 多代理进入“资源治理”阶段
Codex 出现子代理模型与额度消耗反馈，OpenCode 提出并发上限，Qwen Code 推进 Session 驻留限制。  
**开发者参考：**评测应加入模型继承、最大并发、预算上限和取消清理，而不只比较任务完成速度。

### ② 工具目录成为上下文基础设施
Copilot CLI 的大型目录压缩循环，与 Codex、Qwen Code 精简工具描述的 PR，说明“注册更多工具”并非零成本。  
**开发者参考：**同时测试上下文占用与工具选择准确率，避免只优化 token 数而损害发现能力。

### ③ “已连接、已授权、已成功”必须分开验证
Claude Code 的连接器反馈、OpenCode 的缓存工具清单，以及 Qwen Code 成功执行却显示失败的报告，都揭示了状态表达问题。  
**开发者参考：**将配置、连接、发现、授权、执行、持久化拆成可观测阶段，避免盲目重试引发重复操作。

### ④ 安全竞争从“是否拦截”转向“能否诊断和恢复”
Claude Code、Codex 均有合法任务被拦截的用户报告，Copilot CLI 则在强化细粒度组织策略。  
**开发者参考：**选型时检查拒绝原因、历史保留、申诉诊断与权限收敛能力，而不是单纯追求更少确认。

### ⑤ 输入与历史记录正在成为安全边界
Pi 的粘贴命令触发和内容替换、OpenCode 的剪贴板误粘贴、Gemini 的会话误删报告，涉及的已不只是交互体验。  
**开发者参考：**将输入保真、删除目标校验、历史媒体兼容和恢复能力纳入安全回归。

### ⑥ CLI 选型将更依赖部署环境，而非单一模型榜单
企业 PowerShell、LXC、Nix、嵌套终端、Termux 的反馈说明，同一工具在不同环境下可能有显著不同的可用性。  
**开发者参考：**优先在真实权限、网络、容器和工具目录规模下完成验收。

---

**决策结论：**本期最重要的变化不是某个模型或新命令，而是 AI CLI 正从“功能可用”走向“执行可控”。技术选型宜优先比较 **任务完成率、成本可预测性、权限一致性、异常可恢复性与目标环境兼容性**；Issue 数、PR 数和发布频率更适合作为后续跟踪指标，而非质量评分。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告
**数据截止：2026-12-05｜基于所提供的 PR 与 Issue 样本**

> **数据口径：**所有展示的 PR 评论数均为 `undefined`、👍均为 0，因此无法验证真实热度排名或“评论活跃度”。下文按 **Issue 讨论信号、问题影响及功能价值**筛选重点 PR，不代表严格人气榜。所列 PR 均标记为 **OPEN**，未提供是否为 Draft 的信息；提交内容不等于官方已发布能力。

## 1. 热门 Skills 排行：七项重点关注

| Skill / PR | 功能与变化 | 社区关注点 | 当前状态 |
|---|---|---|---|
| **1. skill-creator：触发评估可靠性** · [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离并行评估，处理 Windows 子进程兼容及运行时错误，减少错误触发评分。 | 直接关系到 Skill 能否被正确评估和优化。同类问题 [#556](https://github.com/anthropics/skills/issues/556) 有 **13 条评论、7 赞**，[#1352](https://github.com/anthropics/skills/issues/1352) 有 **6 条评论、3 赞**，是较明确的集中需求。 | **OPEN**；最近更新 9/16 |
| **2. webapp-testing：安全启动测试服务** · [#1980](https://github.com/anthropics/skills/pull/1980) | 调整 `with_server.py`，避免使用 `shell=True` 执行服务启动命令。 | 作者指出未经清理的用户／Agent 命令存在命令注入风险；焦点是测试自动化的执行边界，而非新增测试功能。 | **OPEN**；最近更新 11/1 |
| **3. docx：修订接受结果验证** · [#1792](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时明确报错，并检查输出 DOCX 是否仍含修订标记。 | 防止“脚本报告成功，但文档实际未处理完成”。与社区对文档完整性、结果可验证性的反馈一致。 | **OPEN**；最近更新 11/1 |
| **4. mcp-builder：MCP 2.x 兼容** · [#1742](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2` 的 `streamable_http_client` 导入名称及自定义 HTTP Header 配置方式。 | 上游 SDK 变化导致工具不可用，以及认证 Header 的配置兼容性；PR 明确关联问题 #1668。 | **OPEN**；最近更新 10/8 |
| **5. Notion 规格到实施任务** · [#1245](https://github.com/anthropics/skills/pull/1245) | 将产品／技术规格拆成 Notion 任务、验收标准与进度跟踪；同一 PR 还包含简历量化审计 Skill。 | 体现“需求文档 → 可执行计划 → Claude Code 实施”的工作流扩展，但样本没有足够互动数据证明其热度。 | **OPEN**；最近更新 10/15 |
| **6. md2video-audio：Markdown 转配音视频** · [#1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 经幻灯片流程转换为带配音的 MP4 视频。 | 将文档生产延伸到多媒体交付；实际效果、成本及依赖仍需验证，不能仅凭作者描述确认。 | **OPEN**；最近更新 9/15 |
| **7. Pyxel：复古游戏开发** · [#525](https://github.com/anthropics/skills/pull/525) | 指导 Python/Pyxel 游戏创建、调试、无头运行、画面检查与状态验证。 | 价值在于补齐“生成代码后如何验证游戏行为”的闭环，属于较具体的垂直开发场景。 | **OPEN**；最近更新 11/1 |

**核心判断：**样本中更明确的社区讨论信号，集中在已有 Skills 的可靠性与评估基础设施，而非新 Skill 数量。

## 2. 社区需求趋势

### ① 安全、来源可信与权限治理：讨论最集中
[#492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论**居展示 Issue 首位，关注社区 Skills 使用 `anthropic/` 命名空间造成的官方身份混淆与信任边界风险。  
**需求方向：**来源认证、权限提示、审计与 Agent 治理。相关 [agent-governance 提案 #412](https://github.com/anthropics/skills/issues/412) 已关闭，但不能据此推断已实现。

### ② Skill 创建与评估自动化：先解决“能否正确触发”
[#556](https://github.com/anthropics/skills/issues/556) 与 [#1352](https://github.com/anthropics/skills/issues/1352) 分别报告零触发率、并行评估交叉匹配；[#2064](https://github.com/anthropics/skills/issues/2064) 则指出描述只解释功能、未说明使用时机。  
**需求方向：**可靠触发评估、触发条件编写、错误分类与回归验证，而不只是自动生成 `SKILL.md`。

### ③ 企业共享与分发管理：需要团队级 Skill 库
[#228](https://github.com/anthropics/skills/issues/228) 获 **17 条评论、8 赞**，希望组织内直接共享 Skills，替代下载文件后手动转发、上传。  
**需求方向：**组织共享库、统一分发与访问管理。这主要是平台能力诉求，不宜简单归为新增 Skill。

### ④ 长任务记忆与质量把关：从单次能力走向执行闭环
[compact-memory #1329](https://github.com/anthropics/skills/issues/1329) 有 **10 条评论**，提出压缩 Agent 状态；[质量门禁提案 #1385](https://github.com/anthropics/skills/issues/1385) 有 **8 条评论**，覆盖任务前校准、对抗审查与交付验证。  
**需求方向：**长任务状态管理、审查和结果验证；样本尚不足以证明“代码审查／测试生成”本身是最热门独立方向。

### ⑤ 上下文效率与文档保真：减少隐性损耗
[#1487](https://github.com/anthropics/skills/issues/1487) 报告 `claude-api` 一次注入约 156k tokens；[#189](https://github.com/anthropics/skills/issues/189) 反映重复安装占用上下文；[#2018](https://github.com/anthropics/skills/issues/2018) 报告 DOCX 合并后生成无效 XML。  
**需求方向：**渐进加载、去重、文档结构验证，以及避免静默损坏。

## 3. 高潜力待合并 Skills / 改进

**无法依据当前数据确认哪些 PR“评论活跃”或“近期将合并”。**以下是按需求明确度、修复范围和验证价值筛出的优先观察对象，而非合并预测：

| PR | 潜力判断 | 合并前重点验证 |
|---|---|---|
| [skill-creator 评估隔离 #1298](https://github.com/anthropics/skills/pull/1298) | 对应多个有讨论的评估问题，影响整个 Skill 开发链路。 | 并行隔离、Windows 兼容、运行失败是否与未触发正确区分。 |
| [skill-creator 打包执行修复 #1681](https://github.com/anthropics/skills/pull/1681) | 修复直接执行打包脚本时的导入错误；11/19 仍有更新。 | 直接执行与模块执行路径是否均可用。 |
| [skill-creator YAML 解析 #1997](https://github.com/anthropics/skills/pull/1997) | 避免元数据解析偏差污染描述优化和评估输入。 | 引号、转义、多行标量是否按 YAML 语义解析。 |
| [webapp-testing 命令执行加固 #1980](https://github.com/anthropics/skills/pull/1980) | 安全价值明确，但兼容性需要谨慎处理。 | 移除 Shell 后，目录切换、命令链与跨平台启动是否仍符合预期。 |
| [docx 输出验证 #1792](https://github.com/anthropics/skills/pull/1792) | 将“执行完成”升级为“结果验证通过”，适合文档生产场景。 | 超时、残留修订标记及异常文件处理。 |

新增 Skill 方面，[Notion 工作流 #1245](https://github.com/anthropics/skills/pull/1245) 和 [Pyxel #525](https://github.com/anthropics/skills/pull/525) 的端到端场景较清晰，值得持续观察，但没有充分证据判断合并时间。

## 4. Skills 生态洞察

**当前最集中的诉求不是“再增加几个 Skill”，而是让 Skills 来源可信、触发准确、执行安全、结果可验证，并能在团队中稳定复用。**——主要信号来自[信任边界 #492](https://github.com/anthropics/skills/issues/492)、[触发评估 #556](https://github.com/anthropics/skills/issues/556)和[组织共享 #228](https://github.com/anthropics/skills/issues/228)。

---

# Claude Code 社区动态日报
**日期：2026-12-05**  
**数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

> **统计口径**：提供的数据包含过去 24 小时更新的 50 条 Issue，其中展示了 30 条；以下分析基于这 30 条。展示条目均为 OPEN，单条评论数为 0–1，👍 均为 0，因此“热点”按潜在影响、可复现性和主题集中度筛选，不代表已形成广泛社区共识。

## 1. 今日速览

Claude Code 发布 **v2.1.337**，新增通过 Git 地址安装插件的终端入口，并改进 mod 界面的滚动、快捷键和内容交互。社区反馈集中在**会话生命周期、桌面端插件/MCP 一致性、GitHub 仓库访问以及安全策略误判**，其中多项问题带有可复现标签，值得优先验证。过去 24 小时没有提供更新的 PR，暂无法判断相关修复进展。

## 2. 版本发布

### [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)

- **Git 地址安装插件**：终端支持 `/plugin install <git address>`，可输入或粘贴 `git@`、`https://`、`owner/repo` 格式地址。
- **mod 界面增强**：
  - pane 支持 `overflowY="scroll"`。
  - `ui.key` 支持未绑定的组合键。
  - 运行中的 `Progress` 新增加载指示器。
  - mod 的 Markdown 中文件路径可点击。

**开发者意义**：插件安装入口更直接，mod 界面的可操作性有所增强。提供的发布说明第二条存在截断，以上仅归纳可见内容，不能据此推断其他改动或 Issue 已获修复。

## 3. 社区热点 Issues

| Issue | 核心内容与关注理由 | 社区反应与状态 |
|---|---|---|
| [#114125：恢复/后台化会话产生隐式分叉](https://github.com/anthropics/claude-code/issues/114125) | 用户在 WSL2、v2.1.337 上报告：恢复会话并转入后台后，生成新会话 ID 和完整副本。可能影响会话身份、历史追踪及存储管理。 | OPEN；1 条评论，0 👍。提供了操作步骤，尚无已确认修复信息。 |
| [#114136：授权 BAC/IDOR 测试被安全机制拦截](https://github.com/anthropics/claude-code/issues/114136) | 用户称，对自有 staging 应用、测试账号开展内部审计时触发网络安全防护。若属误判，将影响合法安全审计工作流。 | OPEN；0 条评论，0 👍。属于用户报告，尚未确认误判原因。 |
| [#114130：`/goal` 停止检查污染 `/btw` 侧聊](https://github.com/anthropics/claude-code/issues/114130) | 主会话目标被带入侧聊，导致侧聊无法满足目标、每次结束回复都被阻止。暴露主会话与侧聊的状态隔离问题。 | OPEN；带 `has repro` 标签；0 条评论，0 👍。 |
| [#114111：桌面端部分插件斜杠命令不执行](https://github.com/anthropics/claude-code/issues/114111) | Windows 桌面端在 Code 标签页之外，无法执行标记 `disable-model-invocation: true` 的插件技能。影响用户主动调用技能时的跨界面一致性。 | OPEN；1 条评论，0 👍。暂无已确认处理结果。 |
| [#114122：重启后恢复会话缺失桌面扩展](https://github.com/anthropics/claude-code/issues/114122) | macOS 桌面端恢复会话后扩展不可用，报告称重启应用才恢复。值得关注 MCP/扩展配置与会话恢复之间的同步机制。 | OPEN；0 条评论，0 👍。报告未勾选“最新版本”，版本适用范围仍需核实。 |
| [#114113：删除 worktree 会话遭自身进程锁阻止](https://github.com/anthropics/claude-code/issues/114113) | Linux Agent view 中，仍在退出的会话进程持有 worktree 锁，阻止删除。可能影响后台 Agent 的资源清理和自动化管理。 | OPEN；带 `has repro` 标签；0 条评论，0 👍。作者关联了一个历史相似问题，但不能据此确认同源。 |
| [#114116：GitHub 已连接但仓库仍不可访问](https://github.com/anthropics/claude-code/issues/114116) | 用户报告连接器已连接，仓库搜索仍返回权限错误，临时公开仓库也未解决。直接阻断仓库读取工作流。 | OPEN；0 条评论，0 👍。同批数据还有相似访问反馈，但根因未确认一致。 |
| [#114127：Chrome 拒绝操作 claude.ai 设置页](https://github.com/anthropics/claude-code/issues/114127) | 用户称此前可编辑的设置页如今被拒绝，调整权限也无效，而其他站点设置仍可操作。涉及浏览器自动化能力与策略边界。 | OPEN；带 `regression`、`has repro` 标签；0 条评论，0 👍。回归时间为报告者判断。 |
| [#114129：SSH 登录链接无法复制或打开](https://github.com/anthropics/claude-code/issues/114129) | macOS 桌面端 Terminal 面板中，通过 SSH 运行远程 Claude Code 后，`/login` URL 换行且复制快捷键无效。可能阻断远程开发登录流程。 | OPEN；带 `has repro` 标签；0 条评论，0 👍。远程版本为 v2.1.337。 |
| [#114134：Projects 协调器和线程希望本地运行](https://github.com/anthropics/claude-code/issues/114134) | 用户希望 Projects 的协调器与子线程能使用本地 MCP 服务和 hooks。反映项目级多会话编排与本地工具链融合的需求。 | OPEN；功能建议；0 条评论，0 👍。尚不能视为普遍需求或官方路线图。 |

## 4. 重要 PR 进展

**过去 24 小时更新的 PR：0 条。** 因此没有可供筛选的 10 个重要 PR，也无法从现有数据确认上述问题是否已有修复提交或合并计划。

跟踪入口：[仓库 Pull Requests](https://github.com/anthropics/claude-code/pulls)

## 5. 功能需求趋势

以下是可见样本中的主要方向，而非完整 50 条 Issue 的热度排名。

- **项目级编排与本地工具链融合**  
  用户希望 Projects 支持本地协调器、MCP、hooks，并将定时任务纳入项目管理。需求重心从单次对话扩展到持续、结构化的项目工作流。  
  相关：[本地协调器 #114134](https://github.com/anthropics/claude-code/issues/114134)、[项目内定时任务 #114119](https://github.com/anthropics/claude-code/issues/114119)。

- **权限交互更连贯，减少重复确认**  
  一类反馈要求减少频繁授权；另一类希望自动执行计划后恢复此前模式，避免工作流状态变化造成额外操作。  
  相关：[授权次数过多 #114133](https://github.com/anthropics/claude-code/issues/114133)、[执行计划后恢复模式 #114128](https://github.com/anthropics/claude-code/issues/114128)。

- **多会话管理更清晰、可审计**  
  包括更醒目的未读提示，以及在 transcript 中记录 `/feedback` 审批结果，体现对并行工作和操作可追踪性的要求。  
  相关：[未读提示 #114118](https://github.com/anthropics/claude-code/issues/114118)、[反馈审批记录 #114087](https://github.com/anthropics/claude-code/issues/114087)。

- **云端开发环境需要覆盖企业集成场景**  
  有用户请求允许云会话通过 TCP 1433 访问 Microsoft Fabric Warehouse、Azure SQL，以便直接运行数据库集成测试。  
  相关：[云端数据库网络访问 #114110](https://github.com/anthropics/claude-code/issues/114110)。

- **模型指令遵循与可复制输出**  
  同一作者的两条相近反馈指出模型偏向枚举例子，而非提炼通用规则；另有用户希望待复制文本统一使用代码块。前两条不宜作为独立共识重复计数。  
  相关：[规则泛化 #114132](https://github.com/anthropics/claude-code/issues/114132)、[相近报告 #114123](https://github.com/anthropics/claude-code/issues/114123)、[复制体验 #114112](https://github.com/anthropics/claude-code/issues/114112)。

## 6. 开发者关注点

1. **优先验证会话状态与资源清理。** 恢复、后台化、侧聊、退出和删除是本期较集中的故障触发边界。建议在升级回归中覆盖这些状态转换。  
   参考：[会话分叉](https://github.com/anthropics/claude-code/issues/114125)、[侧聊目标继承](https://github.com/anthropics/claude-code/issues/114130)、[worktree 锁](https://github.com/anthropics/claude-code/issues/114113)。

2. **不要把“已连接”视为“可用”。** GitHub 连接器和桌面扩展均出现配置存在、实际调用失败的反馈，集成测试应验证真实读取或调用结果。  
   参考：[GitHub 访问](https://github.com/anthropics/claude-code/issues/114116)、[扩展恢复](https://github.com/anthropics/claude-code/issues/114122)。

3. **安全限制需要更清晰的诊断信息。** 授权安全测试和浏览器操作均有被拒绝的报告；当前材料不足以区分策略预期、误判与产品回归。  
   参考：[安全测试拦截](https://github.com/anthropics/claude-code/issues/114136)、[浏览器设置页限制](https://github.com/anthropics/claude-code/issues/114127)。

4. **基础交互缺陷仍会阻断开发流程。** 登录链接复制失败、TUI 底行点击被吞等问题看似局部，却影响登录及终端操作，应纳入跨平台交互测试。  
   参考：[SSH 登录复制](https://github.com/anthropics/claude-code/issues/114129)、[TUI 点击区域](https://github.com/anthropics/claude-code/issues/114124)。

**今日判断：** 发布侧继续降低插件使用门槛；反馈侧则显示，多会话与多端协作的可靠性是值得优先跟踪的方向。不过当前讨论量有限，尚不宜将个别报告认定为普遍故障。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**2026-12-05｜数据来源：[openai/codex](https://github.com/openai/codex)**

> **数据口径**：本报基于提供的过去 24 小时更新数据，覆盖所展示的 30 条 Issue、20 条 PR。Issue 描述属于用户反馈，尚不能视为官方确认；PR 的 `CLOSED` 状态不等于已合并或已发布，且评论数缺失，不据此判断讨论热度。

## 1. 今日速览

Codex 过去 24 小时发布了 **4 个 `0.176.0` Alpha 版本**，但发布说明未提供具体变更。社区反馈主要集中在**额度消耗与容量报错、安全检查误拦截、跨端及远程工作流可靠性**，当前可见讨论规模较小，尚不足以判断问题的普遍程度。

代码侧值得关注的方向包括：按线程选择搜索后端、提升模型状态与请求追踪的可观测性，以及优化技能目录上下文和 Guardian 审查信息完整性。详见 [Releases](https://github.com/openai/codex/releases) 与下文 PR。

## 2. 版本发布

| 版本 | 发布信息 |
|---|---|
| [rust-v0.176.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.14) | 本批数据中 Alpha 序号最高的版本 |
| [rust-v0.176.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.9) | 同属 `0.176.0` 预发布系列 |
| [rust-v0.176.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.8) | 同属 `0.176.0` 预发布系列 |
| [rust-v0.176.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.7) | 同属 `0.176.0` 预发布系列 |

**更新内容暂不明确**：提供的说明仅包含版本号，无法确认具体修复，也不能把本日报中的 PR 直接归入这些版本。生产环境升级前，建议重点回归额度统计、沙箱执行和会话恢复流程。

## 3. 社区热点 Issues

以下按开发影响与代表性选取，**均处于 OPEN 状态**；互动数据为当前快照。

| Issue | 核心反馈与关注价值 | 社区反应 |
|---|---|---|
| [#65766 子代理意外切换模型并快速耗尽额度](https://github.com/openai/codex/issues/65766) | 用户称主会话使用 GPT-6 Luna MAX，却启动了 3 个 GPT-6.2 Astra HIGH 子代理，4 分钟耗尽 5 小时额度。涉及**委派模型选择、并发控制和成本可预测性**。 | 2 条评论，0 👍 |
| [#65717 恢复会话后单轮记录约 2970 万 tokens](https://github.com/openai/codex/issues/65717) | 用户报告恢复长会话后，约 10 分钟内再次触及限额，记录量主要来自缓存 tokens。需要区分**上下文重放、统计口径与实际额度扣减**，不能直接等同于新增生成量。 | 1 条评论，0 👍 |
| [#65794 额度剩余 99% 仍持续提示容量不足](https://github.com/openai/codex/issues/65794) | 用户称多个模型均进入 300–360 秒重试循环。说明界面需要更清楚地区分**剩余额度、服务容量与账户路由问题**。 | 1 条评论，0 👍；另有类似反馈 [#65771](https://github.com/openai/codex/issues/65771) |
| [#65752 API Key 模式下 app-server 无限重连](https://github.com/openai/codex/issues/65752) | macOS 用户报告退出登录后出现重连循环、CPU 达 100%、UI 冻结及每日约 600 MB 日志。属于影响可用性和本机资源的高优先级稳定性反馈。 | 2 条评论，0 👍 |
| [#65769 固件开发被安全检查拦截](https://github.com/openai/codex/issues/65769) | 用户称自有评估板的测试固件开发被判定为网络安全风险；场景使用非交互式 `codex exec`，拦截可能直接阻断自动化流水线。 | 1 条评论，0 👍 |
| [#65747 安全拦截导致整段会话不可用](https://github.com/openai/codex/issues/65747) | macOS 用户报告长期开发会话持续受限，且无法分享。关注点不仅是判定准确性，还包括**历史资产保留和恢复路径**。 | 2 条评论，0 👍 |
| [#65762 Remote SSH 沙箱在 Ubuntu LXC 中失败](https://github.com/openai/codex/issues/65762) | CLI 0.174.0 在远端 Ubuntu 24.04 LXC VPS 中出现 Bubblewrap／Landlock 相关失败。反映容器化宿主与远程沙箱的兼容边界。 | 2 条评论，0 👍 |
| [#65813 MCP 错误后无法确认远程消息送达](https://github.com/openai/codex/issues/65813) | macOS Work 模式联系另一台 Mac 上的会话时，发现与目标选择流程失败。对远程协作而言，**消息是否送达、能否安全重试**十分关键。 | 1 条评论，0 👍 |
| [#65802 希望恢复 Work 内本地 Codex 与连续历史](https://github.com/openai/codex/issues/65802) | 用户希望从 iPhone 到 Mac 延续同一线程，并保留已选本地权限。体现对跨端连续工作流的需求，而非单纯的入口偏好。 | 1 条评论，0 👍 |
| [#65804 请求可靠、经用户批准的 Docker 访问](https://github.com/openai/codex/issues/65804) | Docker daemon/socket 权限限制被反馈为反复消耗时间、额度和人工干预。需求重点是**明确授权与可信开发环境**，而非默认放开权限。 | 1 条评论，0 👍 |

## 4. 重要 PR 进展

**以下 10 条 PR 在数据中均标记为 CLOSED；是否合并、进入哪个版本，需进一步核验。**

| PR | 功能或修复内容 | 开发者价值 |
|---|---|---|
| [#65815 按线程选择 Web 搜索后端](https://github.com/openai/codex/pull/65815) | 为 `thread/start`、`thread/resume`、`thread/fork` 增加实验性 `useSearchMcp` 参数：`true` 选择 Search MCP，`false` 选择原生搜索，省略则保持既有路由。 | 让 app-server 客户端更精细地控制搜索集成。 |
| [#65816 在 TUI 展示待生效的 Cloud 模型](https://github.com/openai/codex/pull/65816) | 状态栏、终端标题及状态栏 JSON 展示下一轮待使用的模型与推理强度。 | 减少模型切换后界面仍显示旧值的误导。 |
| [#65807 保留客户端 turn ID](https://github.com/openai/codex/pull/65807) | 在轮次开始、完成、中止等生命周期记录及历史中携带可选 `client_turn_id`。 | 改善恢复后的请求关联、日志追踪与故障诊断。 |
| [#65814 允许放行提示词的 Hook 返回消息](https://github.com/openai/codex/pull/65814) | `UserPromptSubmit` Hook 在明确返回 `"continue": true` 时，也能报告消息。 | 为不阻断执行的策略提示和检查结果提供反馈通道。 |
| [#65812 默认省略技能目录描述](https://github.com/openai/codex/pull/65812) | 将 `omit_skill_descriptions` 稳定化并默认启用，保留技能名称和定位信息；可通过配置关闭。 | 缩减模型侧目录内容，但集成方应回归技能发现与选择效果。 |
| [#65811 默认使用精简 Web 搜索指令](https://github.com/openai/codex/pull/65811) | 按当前模型标识选择 `web.run` 描述，对选定模型保留示例和提示，其余使用精简描述。 | 控制工具说明的上下文开销；未提供量化收益。 |
| [#65810 托管网关下允许获批推理提供商](https://github.com/openai/codex/pull/65810) | 保留通过已注册网关获取策略的机制，同时允许管理员批准其他推理提供商。 | 增强企业策略管理与模型供应商选择的灵活性。 |
| [#65798 支持宿主持久化 Apps MCP 目录](https://github.com/openai/codex/pull/65798) | 宿主可提供 `AppsCatalogPersistence`，在 MCP 启动时并行预取已保存目录。 | 连接初始化期间可先展示缓存工具目录；不代表工具调用已就绪。 |
| [#65817 将工具音频转写纳入 Guardian 上下文](https://github.com/openai/codex/pull/65817) | 将工具返回的文件型录音转写内容纳入会话历史，补齐 Guardian 可见信息。 | 提升音频工具结果的审查上下文完整性，不等同于解决误拦截。 |
| [#65786 Windows 插件检出支持长路径](https://github.com/openai/codex/pull/65786) | Windows 插件 Git 操作加入 `-c core.longpaths=true`。 | 缓解 `CODEX_HOME` 下深层目录触及 `MAX_PATH` 导致的检出失败。 |

## 5. 功能需求趋势

基于所展示 Issue，可归纳出五个方向：

- **额度透明化与执行成本控制**：恢复 IDE 状态栏额度入口、明确子代理模型与消耗、解释容量错误与余额的区别。代表：[额度快捷入口 #65765](https://github.com/openai/codex/issues/65765)、[子代理消耗 #65766](https://github.com/openai/codex/issues/65766)。
- **跨端、跨模式的会话连续性**：用户希望移动端、桌面端、本地执行和远程会话共享连续历史与可理解的权限状态。代表：[Work 本地会话 #65802](https://github.com/openai/codex/issues/65802)、[远程消息送达 #65813](https://github.com/openai/codex/issues/65813)。
- **可复现且可授权的开发环境**：诉求从“命令能运行”延伸到 Docker 权限、环境配置、沙箱行为可预测。代表：[Docker 授权 #65804](https://github.com/openai/codex/issues/65804)、[可复现项目环境 #65799](https://github.com/openai/codex/issues/65799)。
- **远程环境资源与工具协同**：希望 Remote SSH 会话使用远端浏览器及登录状态，减少本地与远端能力割裂。代表：[远端浏览器 #65796](https://github.com/openai/codex/issues/65796)。
- **MCP／Widget 的跨端适配能力**：组件作者希望获得有文档、兼顾隐私的查看端渲染能力信息，以实现可靠降级。代表：[渲染能力探测 #65818](https://github.com/openai/codex/issues/65818)。

另有用户反对共享额度和 Chat／Work 体验合并，但目前仅是个别意见，不能据此确认产品政策或社区共识：[已关闭的 #65809](https://github.com/openai/codex/issues/65809)。

## 6. 开发者关注点

1. **先看“能否稳定完成任务”，再看模型能力。** 容量重试、启动卡死和后台重连，会直接阻断开发；建议故障报告同时保留客户端版本、错误码与最小复现。参考：[容量循环 #65771](https://github.com/openai/codex/issues/65771)、[Windows 启动阻塞 #65737](https://github.com/openai/codex/issues/65737)。

2. **安全拦截需要可理解、可恢复的处理路径。** 固件、Vulkan 调试等场景均出现用户自述误拦截；开发者需要知道如何调整任务、保留历史并提交诊断，而不是仅收到终止提示。参考：[固件开发 #65769](https://github.com/openai/codex/issues/65769)、[Vulkan 调试 #65758](https://github.com/openai/codex/issues/65758)。

3. **模型升级应以验证成本衡量收益。** 有用户反馈过度工程化、功能回归与验证不足；团队宜采用小步修改、自动测试与差异审查，而非仅评估生成速度。参考：[模型行为反馈 #65805](https://github.com/openai/codex/issues/65805)。

4. **自动化与远程场景需要更强的可观测性。** 子代理实际使用哪个模型、某条远程消息是否送达、恢复轮次对应哪个请求，都应可追踪。参考：[子代理模型 #65766](https://github.com/openai/codex/issues/65766)、[远程送达 #65813](https://github.com/openai/codex/issues/65813)、[turn ID PR #65807](https://github.com/openai/codex/pull/65807)。

**今日判断：** 在这批可见样本中，开发者的核心诉求不是单纯增加功能，而是让 Codex 的**成本、权限、执行状态和失败恢复更加可预测**。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-12-05

> 数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本次提供的数据包含 1 个 Release、2 个 Issue 和 10 个 PR；以下仅依据该快照分析，PR 的 `CLOSED` 状态不等同于已合并。

## 1. 今日速览

今日发布 **v0.73.0 Nightly**，重点是 Docker 镜像构建与运行时调整，以及依赖和沙箱运行时版本更新。社区反馈集中在两项可靠性风险：不存在的 UUID 可能触发错误会话删除，以及 `web_fetch` 缺少整体超时导致 Agent 长时间阻塞。PR 侧则围绕 MCP 兼容性、编辑工具保真度、发布权限校验与依赖维护推进。[版本发布](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261205.g8ba1fdb29) · [会话删除问题](https://github.com/google-gemini/gemini-cli/issues/30624) · [请求超时问题](https://github.com/google-gemini/gemini-cli/issues/30623)

## 2. 版本发布

### v0.73.0-nightly.20261205.g8ba1fdb29

- **Docker 运行时重构**：采用干净的、多阶段构建的 Node 22 运行时镜像，交付已打包的 CLI，主要影响容器部署与镜像构建链路。[PR #30601](https://github.com/google-gemini/gemini-cli/pull/30601)
- **依赖与沙箱维护**：更新工作区依赖及沙箱运行时固定版本；提供的发布摘要未列出完整版本差异。[Release 详情](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261205.g8ba1fdb29)

**使用建议**：这是 Nightly 版本，容器用户可优先验证启动、沙箱执行及依赖兼容性；不应将下文仍处于 OPEN 状态的修复视为已随该版本交付。

## 3. 社区热点 Issues

> 数据仅包含 **2 个 Issue**，因此全部列出，不补造其余 8 个。两项均为 OPEN、`status/need-triage`，尚待维护者分诊确认。

| Issue | 问题与重要性 | 社区反应 |
|---|---|---|
| [#30624：不存在的 UUID 可能导致删除错误会话](https://github.com/google-gemini/gemini-cli/issues/30624) | 报告称，`gemini --delete-session <uuid>` 在 UUID 未匹配任何已保存会话时，可能删除其他会话。涉及破坏性操作的目标校验，存在会话数据误删风险，建议优先排查。 | 2 条评论、0 个 👍；尚无已确认修复信息。 |
| [#30623：`web_fetch` 缺少整体超时](https://github.com/google-gemini/gemini-cli/issues/30623) | 报告称，当模型与网页均不可达时，一次调用可能等待约 9 分钟，部分主模型场景甚至不返回。直接影响 Agent 响应性和自动化任务的可控性。 | 1 条评论、0 个 👍；报告提及此前 `web_search` 的 60 秒上限改进，希望补齐类似保护。 |

**热度判断**：两项报告来自同一作者，互动量有限，不能据此认定为广泛反馈；其关注价值主要来自潜在影响，而非讨论规模。

## 4. 重要 PR 进展

本次提供的 10 个 PR 全部列出，其中 **7 个 OPEN、3 个 CLOSED**。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#30622：保留 MCP `structuredContent`](https://github.com/google-gemini/gemini-cli/pull/30622) | OPEN | 修复 MCP 响应转换仅处理 `content`、忽略 MCP 2025-06-18 `structuredContent` 的问题，并对仅包含不支持内容块的情况提供反馈。重点在于避免工具结果信息丢失。 |
| [#30619：MCP 环境变量与请求头单次展开](https://github.com/google-gemini/gemini-cli/pull/30619) | OPEN | 避免变量替换后再次扫描替换结果，防止密码、连接串等包含 `$` 的值被二次解释。改善 MCP 配置的正确性。 |
| [#30618：编辑回退匹配时保留换行](https://github.com/google-gemini/gemini-cli/pull/30618) | OPEN | 修复 `replace` 工具在精确匹配失败、转用灵活／正则／模糊匹配后，可能增删空行或留下空行的问题，提升自动编辑保真度。 |
| [#30620：补丁发布前验证评论者权限](https://github.com/google-gemini/gemini-cli/pull/30620) | OPEN | 针对合并 PR 上的 `/patch` 评论触发流程，补充仓库 write／maintain／admin 权限检查，收紧发布工作流的权限边界。 |
| [#30629：为旧沙箱镜像添加生命周期标签](https://github.com/google-gemini/gemini-cli/pull/30629) | OPEN | 新沙箱镜像推送到 Artifact Registry 后，为同一镜像仓库内旧的未标记 digest 添加唯一的 `update-available` 生命周期标签，增强镜像生命周期管理。 |
| [#30628：批量更新 65 项 npm 依赖](https://github.com/google-gemini/gemini-cli/pull/30628) | OPEN | 根目录依赖组更新，涉及 `simple-git`、`@octokit/rest` 等；标记为 `priority/p1`、`size/xl`，值得关注批量升级的回归测试结果。 |
| [#30626：Zod 3 → 4 升级](https://github.com/google-gemini/gemini-cli/pull/30626) | CLOSED | 提议将 `/packages/cli` 中的 Zod 从 3.25.76 升至 4.6.6，属于跨主版本变更。摘要还引用了上游恶意提交相关说明，但不足以判断本项目受影响情况；是否合并亦未提供。 |
| [#30625：更新 Vitest 测试依赖](https://github.com/google-gemini/gemini-cli/pull/30625) | CLOSED | 涉及 `vitest`、`@vitest/coverage-v8` 更新，并移除更新后不再使用的 `tinypool`。主要影响测试与覆盖率工具链；合并情况未知。 |
| [#30627：更新 `@grpc/grpc-js`](https://github.com/google-gemini/gemini-cli/pull/30627) | CLOSED | 将 caretaker-agent 的 Cloud Run ingestion service 依赖从 1.14.4 升至 1.14.7；属于辅助服务依赖维护，合并情况未知。 |
| [#30630：Nightly 版本号更新](https://github.com/google-gemini/gemini-cli/pull/30630) | OPEN | 机器人自动提交，将版本号更新为 `0.73.0-nightly.20261205.g8ba1fdb29`。属于发布维护，不代表新增功能。 |

## 5. 功能需求趋势

仅依据当前两项 Issue，需求信号主要集中在**可靠性与操作安全**，尚不足以推断 IDE 集成、新模型支持等方向的社区热度。

- **破坏性操作应安全失败**：无效会话标识不应误命中其他对象。该反馈指向更严格的目标校验，以及明确的“未找到”错误行为。[Issue #30624](https://github.com/google-gemini/gemini-cli/issues/30624)
- **外部工具调用需要端到端超时**：用户关心的是一次工具调用多久能够结束，而不仅是单个请求是否配置超时。`web_fetch` 报告体现了对整体执行时间上限的需求。[Issue #30623](https://github.com/google-gemini/gemini-cli/issues/30623)

## 6. 开发者关注点

结合 Issue 反馈与 PR 修复方向，当前值得跟踪的痛点包括：

1. **操作结果必须可预测**：会话删除涉及数据安全，应重点验证不存在 UUID 时的行为；问题仍待分诊确认。[#30624](https://github.com/google-gemini/gemini-cli/issues/30624)
2. **Agent 不能被单次工具调用长期拖住**：网络不可达等异常场景需要清晰、有限的失败路径。[#30623](https://github.com/google-gemini/gemini-cli/issues/30623)
3. **MCP 接入要兼顾协议与配置边界**：结构化响应保留、包含 `$` 的变量值处理，均会影响真实服务集成的稳定性。[#30622](https://github.com/google-gemini/gemini-cli/pull/30622) · [#30619](https://github.com/google-gemini/gemini-cli/pull/30619)
4. **自动编辑要避免附带格式变化**：回退匹配不仅要找到目标，还应保持编辑块周边换行结构。[#30618](https://github.com/google-gemini/gemini-cli/pull/30618)
5. **发布与依赖更新需要更强验证**：评论触发发布的权限检查、大规模依赖升级，是维护者侧值得持续跟踪的工程风险点。[#30620](https://github.com/google-gemini/gemini-cli/pull/30620) · [#30628](https://github.com/google-gemini/gemini-cli/pull/30628)

**今日判断**：本批动态以基础设施维护和边界条件修复为主。用户侧优先关注会话删除安全与 `web_fetch` 超时；集成开发者则应跟踪 MCP 两项修复的后续合并与发布情况。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-05**  
**仓库：[github/copilot-cli](https://github.com/github/copilot-cli)**

> 本报基于所提供的过去 24 小时数据：3 个 Release、8 条 Issue、1 条 PR；Issue 与 PR 的更新日期均为 12 月 4 日。部分发布说明被截断，以下仅总结可确认内容。因样本不足，Issues 与 PR 按实际数量列出，不补足 10 条。

## 1. 今日速览

GitHub Copilot CLI 本期更新聚焦**企业安全策略、跨工作区 MCP 工具可用性和浏览器自动化稳定性**，同时补充终端显示、插件安装及本地遥测管理能力。社区反馈主要集中在大型工具目录下的上下文压缩、企业 Windows 环境兼容性，以及 ACP、Azure BYOK、MCP OAuth 等集成边界问题。讨论规模仍小：8 条 Issue 全部处于开放待分诊状态，合计仅 1 条评论、0 个点赞，尚不能据此判断广泛共识。

## 2. 版本发布

### [v1.0.122-1](https://github.com/github/copilot-cli/releases/tag/v1.0.122-1)
- **企业安全策略**：组织可仅在强制启用沙箱的条件下允许 allow-all 模式，同时对外部工具保持独立授权。
- **浏览器自动化**：Browser Use 升级至 0.3.0；提示中加入浏览器配置名称，改善 iframe、截图处理及前进/后退操作。
- **关注价值**：兼顾自动化便利性与组织安全控制，并改善浏览器任务的可靠性。

### [v1.0.122-0](https://github.com/github/copilot-cli/releases/tag/v1.0.122-0)
- **MCP 工具加载**：在 MCP 配置中设置 `workspaceIndependent: true`，可让符合条件的本地 MCP 服务器工具更快地跨工作区可用。
- **遥测文件管理**：通过 `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` 启用本地 OpenTelemetry 导出的按大小轮转。
- **注意**：发布摘要指出归档不会自动删除；启用轮转后仍需自行规划清理机制。

### [v1.0.121](https://github.com/github/copilot-cli/releases/tag/v1.0.121)
- **终端外观**：在 `/settings` 中使用 `transparentBackground`，可在 GitHub 主题下保留终端背景与透明效果。
- **插件分发**：支持从 HTTPS ZIP 归档安装 marketplace 插件，并可选择 SHA-256 校验。
- 其余说明涉及后续问题显示，但原文截断，无法确认完整行为。

## 3. 社区热点 Issues

以下按技术影响与可操作性排序，而非讨论热度；所有条目均为 **OPEN / triage**，报告中的问题尚不等于官方确认。

| Issue | 核心反馈与重要性 | 社区反应 |
|---|---|---|
| [#5675 自动压缩反复触发](https://github.com/github/copilot-cli/issues/5675) | SDK 嵌入场景挂载数百个宿主及 MCP 工具后，静态上下文占据大部分阈值，用户报告从 1.0.86 升至 1.0.108 后出现自动压缩反复触发。值得关注其对大型工具目录和会话效率的影响。 | 1 条评论，0 👍；本期唯一有评论的 Issue。 |
| [#5679 Windows 受限语言模式兼容性](https://github.com/github/copilot-cli/issues/5679) | 用户报告在 WDAC/AppLocker 强制的 PowerShell `ConstrainedLanguage` 模式下，包装脚本可能让成功命令返回退出码 1，或在存在初始化脚本时提前中止。可能阻碍企业受管设备使用。 | 0 评论，0 👍。 |
| [#5678 ACP 模式忽略 `--add-dir` 权限](https://github.com/github/copilot-cli/issues/5678) | 用户报告 `copilot --acp` 未将额外目录纳入可信文件访问范围。直接关系到 ACP 集成中的多目录工作流及权限参数一致性。 | 0 评论，0 👍。 |
| [#5677 Azure BYOK 请求参数不兼容](https://github.com/github/copilot-cli/issues/5677) | 用户报告 Chat Completions 向相关模型发送不受支持的 `max_tokens`，导致 HTTP 400；将 `COPILOT_PROVIDER_WIRE_API=responses` 后可用。提供了可验证的协议差异及临时绕行线索。 | 0 评论，0 👍；绕行方式仍应在自身环境验证。 |
| [#5676 MCP OAuth 自定义回调路径](https://github.com/github/copilot-cli/issues/5676) | 请求允许动态客户端注册使用自定义 redirect path，以兼容限制 loopback 回调 URI 的授权服务器。关系到远程 MCP 接入的认证兼容性。 | 0 评论，0 👍。 |
| [#5683 会话侧栏支持同仓库 worktrees](https://github.com/github/copilot-cli/issues/5683) | 请求恢复并展示同一仓库不同 git worktree 的会话，而非仅启动目录中的会话。可改善多分支并行开发时的会话发现与切换。 | 0 评论，0 👍。 |
| [#5682 对架构设计回答质量的反馈](https://github.com/github/copilot-cli/issues/5682) | 用户认为模型在 Scala 3、Play、Pekko 项目中偏重目录和模块调整，未充分处理领域边界与一致性保证。反映对架构级推理质量的期待，但单条主观反馈不足以证明普遍能力缺陷或 CLI 回归。 | 0 评论，0 👍。 |
| [#5681 信息不足的错误报告](https://github.com/github/copilot-cli/issues/5681) | 未提供版本、复现步骤或具体故障，当前无法判断技术影响。主要提示维护者需要补充信息后再分诊，关注优先级较低。 | 0 评论，0 👍。 |

## 4. 重要 PR 进展

### [#5680 更新容器 Debian 基础镜像引用](https://github.com/github/copilot-cli/pull/5680)
- **作者**：`dependabot[bot]`
- **内容**：将 `/container` 中 Debian 镜像引用从 `a72b443` 更新为 `8aa5a7b`。
- **状态**：**CLOSED**。数据未提供合并标记，不能认定已合并或进入发布版本。
- **影响**：属于容器依赖维护；现有信息未说明具体漏洞修复或运行时变化。
- **互动**：0 👍；评论数未提供有效值。

## 5. 功能需求趋势

本期样本较小，以下代表需求方向，不构成热度排名。

- **企业安全环境下的兼容性**：开发者需要 CLI 在既有安全策略中正常运行，尤其是受限 PowerShell 与明确的文件授权边界。相关：[Windows 受限模式](https://github.com/github/copilot-cli/issues/5679)、[ACP 目录权限](https://github.com/github/copilot-cli/issues/5678)。
- **MCP 接入的规模与认证弹性**：工具目录扩大后，上下文管理成本显现；远程服务器接入则需要更灵活的 OAuth 回调配置。相关：[压缩反复触发](https://github.com/github/copilot-cli/issues/5675)、[OAuth 回调路径](https://github.com/github/copilot-cli/issues/5676)。
- **多工作目录的会话连续性**：希望会话管理理解“同一仓库、多个 worktree”的开发方式，而不只按启动目录划分。相关：[会话侧栏](https://github.com/github/copilot-cli/issues/5683)。
- **模型接入与输出质量**：既关注 BYOK 的参数、协议兼容，也期待模型给出更符合真实项目约束的设计建议；两类问题应分别诊断。相关：[Azure BYOK](https://github.com/github/copilot-cli/issues/5677)、[架构回答质量](https://github.com/github/copilot-cli/issues/5682)。

## 6. 开发者关注点

1. **升级后优先验证复杂工具场景**：SDK 嵌入方和大型 MCP 工具目录用户，应检查压缩触发频率、静态上下文占比与会话推进是否正常。[#5675](https://github.com/github/copilot-cli/issues/5675)
2. **在真实企业策略下测试，而不只测试普通终端**：重点覆盖受限 PowerShell、初始化脚本和命令退出码传播。[#5679](https://github.com/github/copilot-cli/issues/5679)
3. **明确参数在不同运行模式中的行为**：ACP 集成需验证 `--add-dir` 是否按预期授权，避免文件访问流程被意外阻断。[#5678](https://github.com/github/copilot-cli/issues/5678)
4. **区分接入故障与模型质量问题**：BYOK 请求失败应先检查 wire API 和参数；架构回答不佳则需要具体任务、输出与评价标准帮助复现。[#5677](https://github.com/github/copilot-cli/issues/5677)、[#5682](https://github.com/github/copilot-cli/issues/5682)
5. **提高报告可诊断性**：提交问题时附上 CLI 版本、环境、最小复现步骤及脱敏日志，避免缺乏上下文导致分诊停滞。[#5681](https://github.com/github/copilot-cli/issues/5681)

**分析结论**：本期值得持续跟踪的主线，是 CLI 在复杂集成场景中的可靠性——包括企业安全限制、大型工具目录、多工作目录和多模型协议。现有反馈揭示了具体边界问题，但互动量尚低，不宜将其解读为已广泛确认的系统性故障。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-05

> 仓库：[anomalyco/opencode](https://github.com/anomalyco/opencode)  
> 数据口径：过去 24 小时内更新的 Issue 共 44 条、PR 共 50 条；以下分析基于提供的 30 条 Issue 和 20 条 PR 摘要。**关闭不等于已修复或已合并**；PR 评论数缺失，不据此判断讨论热度。

## 1. 今日速览

OpenCode 发布 **v2.4.5**，重点改善 MCP 连接韧性：服务器断线后保留工具，并在下次调用时重连。社区反馈集中在模型调用可靠性、Windows 交互异常和 V2 迁移兼容性；开发侧则推进子代理并发限制、ACP 后端扩展及 Code Mode 运行时修复。值得注意的是，部分已关闭 Issue 仍有后续修复 PR 在处理中，不能仅凭关闭状态判断问题已完全解决。

## 2. 版本发布

### [v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5)：提升 MCP 断线恢复能力

- **断线不移除工具**：MCP 服务器连接中断后，其工具仍保持可用，下次调用时尝试重连。
- **新会话复用工具清单**：启动时加载各服务器已保存的工具列表，无需等待连接完成才发现工具。
- **实际意义**：降低网络抖动对工具发现和会话启动的影响，但不代表断线期间工具调用一定成功。

相关实现：[PR #67926](https://github.com/anomalyco/opencode/pull/67926)。提供的 Release 摘要不完整，以上仅涵盖可确认的更新内容。

## 3. 社区热点 Issues

以下综合讨论量、潜在影响和生态价值选取 10 项。

| Issue | 状态 / 评论 | 核心问题与关注理由 |
|---|---|---|
| [#68314 模型意外切换](https://github.com/anomalyco/opencode/issues/68314) | 已关闭 / 7 | 用户报告无人值守运行时，从 DeepSeek V4.1 Flash 自动切至 GLM-5.3-Flash，并称支持团队日志确认了切换。为样本中讨论最多的议题，涉及长任务的模型一致性、结果可复现性与成本可控性；关闭原因未提供。 |
| [#68312 撤回提示词自动粘贴剪贴板](https://github.com/anomalyco/opencode/issues/68312) | 开放 / 6 | Windows 用户报告，撤回操作会自动粘贴剪贴板内容，甚至重复粘贴。讨论量居前，直接影响编辑可靠性，也有误提交无关或敏感内容的风险。 |
| [#68376 SubQ 工具结果触发 400](https://github.com/anomalyco/opencode/issues/68376) | 已关闭 / 4 | 免费模型 `subq-savant-1.4-free` 在工具结果之后出现输出字段校验错误。关系到工具调用链与 Provider 协议兼容性；现有摘要不足以确认处理方式。 |
| [#68318 GPT-Live 语音授权失败](https://github.com/anomalyco/opencode/issues/68318) | 已关闭 / 4 | 用户报告 Console 连接模式下，语音会话在媒体启动前即返回 503/502。属于功能入口级阻断，影响语音工作流；是否已有可用修复尚不明确。 |
| [#68310 Nix 同版本重建仍使用旧 CLI](https://github.com/anomalyco/opencode/issues/68310) | 开放 / 3 | Desktop 暂存 CLI 仅按版本和架构区分，可能忽略同版本重建产物。已有“复现可信”标签，对 Nix 用户的构建验证和部署一致性尤其重要。 |
| [#68403 主题保存重放过时预览](https://github.com/anomalyco/opencode/issues/68403) | 开放 / 2 | 配置保存虽已串行化，运行中的 TUI 仍可能应用已被后续选择取代的主题。已有模拟复现，并出现两个关联修复 PR，说明界面状态同步仍需完善。 |
| [#68359 MCP PDF MIME 参数导致失败](https://github.com/anomalyco/opencode/issues/68359) | 已关闭 / 2 | `application/pdf;name=Report.PDF` 等带参数 MIME 类型导致执行失败。影响文档工具互操作；后续 PR 明确指出历史会话回放仍有待处理的情况。 |
| [#68346 非视觉模型遇到历史图片后会话卡死](https://github.com/anomalyco/opencode/issues/68346) | 已关闭 / 2 | 图片进入历史记录后，被非视觉模型拒绝，用户报告会话无法恢复。重要性不只是请求失败，更在于错误之后能否继续工作；修复情况未提供。 |
| [#68364 V2 不再接受模型列表 Provider 参数](https://github.com/anomalyco/opencode/issues/68364) | 开放 / 2 | V1 的 `opencode models <provider>` 在 V2 报位置参数错误。暴露命令迁移和文档一致性问题，可能破坏既有脚本。 |
| [#68295 插件注册 LSP 服务器](https://github.com/anomalyco/opencode/issues/68295) | 开放 / 2 | 希望通过 `ctx.lsp.transform` 动态提供 LSP 定义，避免只能修改 `opencode.json`。讨论规模尚小，但对配置桥接插件和语言生态扩展有明显价值。 |

## 4. 重要 PR 进展

以下 **10 项均需区分提案、关闭与发布状态**，不能视为全部已进入 v2.4.5。

| PR | 状态 | 功能或修复内容 |
|---|---|---|
| [#68415 子代理并发上限](https://github.com/anomalyco/opencode/pull/68415) | 开放 | 新增实验性 `experimental.subagent_concurrency`，限制单个会话同时运行的子代理数量；不配置时维持无限制行为，有助于资源与请求压力控制。 |
| [#68406 Antigravity ACP 后端](https://github.com/anomalyco/opencode/pull/68406) | 开放 | 新增 `antigravity` Provider，通过本机安装的 `agy acp` 代理处理交互式会话轮次，扩展可接入的代理运行后端。 |
| [#68420 队列阻塞日志序列化](https://github.com/anomalyco/opencode/pull/68420) | 开放 | 对应 #68417，将阻塞快照直接序列化进日志消息，避免桌面端只显示 `[object Object]`，提升性能问题可诊断性。 |
| [#68405 仅应用最新配置保存](https://github.com/anomalyco/opencode/pull/68405) | 开放 | 对应 #68403，避免排队保存的旧配置重新覆盖当前 UI，处理主题快速切换时的过时预览问题。 |
| [#68397 历史工具 PDF 媒体规范化](https://github.com/anomalyco/opencode/pull/68397) | 开放 | 补齐 #68359 的既有会话场景：新输入路径已有修复，本 PR 继续处理历史工具结果回放，体现“新数据修好、旧数据仍需兼容”的边界。 |
| [#68400 Code Mode 交接与取消清理](https://github.com/anomalyco/opencode/pull/68400) | 已关闭；后续 PR 摘要明确称已合并 | 修复交接拒绝、失败交接收尾和已取消任务清理问题。变更受 `full_codemode` 开关控制，关闭开关时不影响现有行为。 |
| [#68401 Code Mode 运行时修正](https://github.com/anomalyco/opencode/pull/68401) | 已关闭 | 替换代理脚本轮询方式、收紧 fetch 响应跟踪，并避免唤醒已终止 worker。属于运行时稳定性改进，摘要未明确其最终合并状态。 |
| [#68399 从 workerd 包中移除 Bun.gc 引用](https://github.com/anomalyco/opencode/pull/68399) | 已关闭 | 对应 #68398，解决打包产物含 Bun 专属全局变量、导致 SDK 校验失败的问题，关注点是跨运行时打包兼容性。 |
| [#68416 TUI 缩放时卸载屏外内容](https://github.com/anomalyco/opencode/pull/68416) | 开放 | 在窗口尺寸变化时卸载屏幕外的会话记录行，改进长会话渲染生命周期；相关会话切换问题不在本 PR 范围内。 |
| [#68413 展示 OpenCode Go 用量](https://github.com/anomalyco/opencode/pull/68413) | 开放 | 在设置和 TUI `/usage` 展示 Go 配额信息，受 `go_usage` 开关保护，目前面向本地与开发构建，不应视为正式环境已普遍可用。 |

## 5. 功能需求趋势

### ① 插件与代理协议扩展

需求从“增加配置项”走向“允许插件动态提供能力”：包括 LSP 注册、在托管 MCP 连接上执行宿主私有操作，以及让 ACP 客户端获知目标状态变化。共同方向是减少集成方绕过宿主或手动同步状态的负担。  
参考：[#68295](https://github.com/anomalyco/opencode/issues/68295)、[#68365](https://github.com/anomalyco/opencode/issues/68365)、[#68372](https://github.com/anomalyco/opencode/issues/68372)。

### ② 自动化运行与调试能力

无人值守运行中的模型一致性、原生证据驱动 Debug Mode、托管云模式等反馈，反映用户希望 OpenCode 不只是交互助手，也能成为更可控的自动化执行环境。部分需求虽已关闭，但不能据此认为已经实现。  
参考：[#68314](https://github.com/anomalyco/opencode/issues/68314)、[#68362](https://github.com/anomalyco/opencode/issues/68362)、[#68324](https://github.com/anomalyco/opencode/issues/68324)。

### ③ 界面效率与个性化

快速定位提示词、退出后保留会话列表状态、隐藏 Linux 原生菜单栏等需求，主要围绕高频操作的连续性，而非新增模型能力。  
参考：[#68404](https://github.com/anomalyco/opencode/issues/68404)、[#68345](https://github.com/anomalyco/opencode/issues/68345)、[#68358](https://github.com/anomalyco/opencode/issues/68358)。

### ④ V2 迁移与多平台分发一致性

CLI 参数兼容、Nix 重建缓存、Darwin 构建依赖和 AppImage 更新体验均有反馈。当前需求不只是“能安装”，还包括升级后行为可预期、实际运行产物可验证。  
参考：[#68364](https://github.com/anomalyco/opencode/issues/68364)、[#68310](https://github.com/anomalyco/opencode/issues/68310)、[#68311](https://github.com/anomalyco/opencode/issues/68311)、[#68343](https://github.com/anomalyco/opencode/issues/68343)。

## 6. 开发者关注点

- **模型能力与消息格式必须一致。** MIME 大小写、类型参数、历史图片与 Provider 输出校验都可能打断工具链；测试应覆盖输入、存储、回放和模型切换，而不只验证新会话。参考：[#68349](https://github.com/anomalyco/opencode/issues/68349)、[#68359](https://github.com/anomalyco/opencode/issues/68359)、[#68346](https://github.com/anomalyco/opencode/issues/68346)。
- **Windows 的权限处理与编辑安全值得优先回归。** 提示词撤回误粘贴，以及 `glob` / `find` 遇受保护目录报错，分别影响输入可控性和文件工具容错。参考：[#68312](https://github.com/anomalyco/opencode/issues/68312)、[#68418](https://github.com/anomalyco/opencode/issues/68418)。
- **日志质量正在影响排障效率。** 队列快照被打印为 `[object Object]`，良性 ResizeObserver 警告被记为错误，都削弱了生产日志的有效性。参考：[#68417](https://github.com/anomalyco/opencode/issues/68417)、[#68419](https://github.com/anomalyco/opencode/issues/68419)。
- **长任务需要资源约束和正确清理。** V1 无界面运行的 OOM 报告，与当前子代理限流、worker 生命周期修复共同提示：应按版本和实验开关分别验证，避免将新修复误认为覆盖旧版本问题。参考：[#68327](https://github.com/anomalyco/opencode/issues/68327)、[PR #68415](https://github.com/anomalyco/opencode/pull/68415)、[PR #68401](https://github.com/anomalyco/opencode/pull/68401)。

**今日判断：** 当前样本呈现出明确的“可靠性补强”主线：MCP 断线恢复已发布，而媒体兼容、异步状态同步、资源治理和跨平台一致性仍是后续值得持续跟踪的重点。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报｜2026-12-05

> 数据范围：所提供的过去 24 小时更新记录。来源标注为 `badlogic/pi-mono`，但条目指向 `earendil-works/pi`，以下链接按条目所示仓库生成。Issue 关闭不等于问题已修复，当前数据未提供关闭原因或修复验证。

## 1. 今日速览

今日无新版本发布，社区讨论集中在 **输入安全、终端兼容性和性能**：包括 undici 依赖安全报告、粘贴内容被意外解释为命令，以及多平台鼠标和剪贴板异常。提供的数据包含 **13 条 Issue 更新、3 条开放 PR**；PR 方向主要是长会话性能优化、管理员配置管控与备份恢复，目前均未合并。

## 2. 社区热点 Issues

以下选取 10 个独立问题；3 条同主题 undici 报告合并呈现。所有 Issue 均为 **0 👍**，评论数仅为 1–2 条，尚不足以判断社区广泛共识。

| Issue | 核心问题与重要性 | 社区反应 / 状态 |
|---|---|---|
| **undici 固定版本的安全风险** | 报告称 Pi 1.8.0 将 `undici` 精确锁定为 `8.12.4`，而 `8.14.1` 修复了 13 项安全通告，包括高危 TLS 相关问题。若报告属实，精确锁定会使新安装也无法自动获得修复，应优先核验。 | 同一作者提交 3 条同主题报告，共 5 条评论，均已关闭；无法据此确认依赖已升级。[#12835](https://github.com/earendil-works/pi/issues/12835) · [#12834](https://github.com/earendil-works/pi/issues/12834) · [#12836](https://github.com/earendil-works/pi/issues/12836) |
| **粘贴以 `!` 开头的代码触发 Bash** | 用户粘贴 Go 条件表达式时，内容被解释为 Shell 命令而非模型输入。问题涉及编辑输入与命令执行的边界，不只是语法报错。 | 已关闭，1 条评论；摘要未说明修复或防护措施。[#12830](https://github.com/earendil-works/pi/issues/12830) |
| **粘贴标记导致提交内容被静默替换** | 已粘贴文本中的字面量 Pi 粘贴标记，可能在后续粘贴后被展开，改变最终提交内容。报告者通过编辑器回调和本地 mock 模型验证，值得关注输入完整性。 | 已关闭，2 条评论；未提供修复结论。[#12832](https://github.com/earendil-works/pi/issues/12832) |
| **macOS 连续两次 `Ctrl+V` 导致崩溃** | 报告将崩溃指向后台线程调用 `NSPasteboard`，涉及 AppKit 线程约束。高频剪贴板操作触发进程崩溃，对日常稳定性影响直接。 | 已关闭，1 条评论；报告附有调用链线索。[#12824](https://github.com/earendil-works/pi/issues/12824) |
| **启动时先加载完整 4.9 MB bundle，再解析参数** | 报告称连 `pi --version` 都会先编译、执行完整 bundle，形成约 161 ms 的连续阻塞。轻量命令和高频 CLI 调用可能承担不必要的启动成本。 | **开放**，1 条评论；是所给数据中唯一仍开放的 Issue。[#12827](https://github.com/earendil-works/pi/issues/12827) |
| **`/model` 与 `Ctrl+P` 切换后的思考等级不一致** | 使用 `--models a:high,b:low` 时，`/model` 切到模型 b 仍保留 high，而 `Ctrl+P` 能正确使用 low。会削弱配置可预测性，并可能影响延迟与成本。 | 已关闭，1 条评论；报告提供了页脚状态和会话事件差异。[#12833](https://github.com/earendil-works/pi/issues/12833) |
| **`pi auth check` 对裸模型 ID 返回错误状态** | 仅配置 OpenAI 时，`gpt-5.5` 返回 `invalid_state`，但 `openai/gpt-5.5` 返回 `ready`。这会阻断依赖裸模型 ID 的认证检查脚本。 | 已关闭，2 条评论；问题重点是模型解析与自动化接口的一致性。[#12826](https://github.com/earendil-works/pi/issues/12826) |
| **WindTerm 拖选约一个字符后中断** | 报告称 SGR 1006 鼠标移动事件被误判为释放，导致选区提前结束并触发复制；xterm、gnome-terminal 未出现同样问题。 | 已关闭，1 条评论，带 `bug` 标签；提供了终端间对照结果。[#12840](https://github.com/earendil-works/pi/issues/12840) |
| **Windows 的 Neovim `:terminal` 内鼠标上报失效** | 在 Windows、Neovim、WezTerm 组合环境中，滚轮事件无法到达 Pi 全屏记录区。标题将问题指向控制台模式与鼠标模式的初始化顺序。 | 已关闭，1 条评论；反映嵌套终端场景的兼容性缺口。[#12839](https://github.com/earendil-works/pi/issues/12839) |
| **`pi-durable` 文档类型名称碰撞** | 当文档类型分别为 `app.notes` 与其 JSON 引号形式 `"app.notes"` 时，`StoreStorage.open` 据报触发唯一约束错误。涉及存储名称处理和持久化打开流程的正确性。 | 已关闭，2 条评论；摘要未提供数据损坏证据或修复说明。[#12828](https://github.com/earendil-works/pi/issues/12828) |

## 3. 重要 PR 进展

**本次数据仅提供 3 条 PR，以下全部列出，不补足为 10 条。** 三者均为开放状态，评论字段缺失，无法判断评审活跃度。

### ① 减少随会话长度增长的逐轮开销
**[#12837](https://github.com/earendil-works/pi/pull/12837) · OPEN · autopeasant**

针对长会话中每次工具调用后、下一次请求前的重复工作进行优化。摘要指出，`emitBoundary()` 会在处理器前后构建 `event.context`，每次构建又会基于当前分支创建内存 `SessionManager`。

**意义：** 优化方向是减少与分支长度成正比的重复处理，改善长会话响应；实际收益仍需基准测试和合并结果确认。

### ② 增加管理员托管配置
**[#12831](https://github.com/earendil-works/pi/pull/12831) · OPEN / Draft · metrue**

允许管理员配置覆盖用户、项目及 override 值；支持从系统级配置文件读取设置，并在 macOS 上读取 MDM 托管偏好。

**意义：** 为团队统一配置和企业部署提供基础，但目前仍是草稿，不能视为可用能力。

### ③ 在首次引导中从备份恢复新 Pi
**[#12825](https://github.com/earendil-works/pi/pull/12825) · OPEN · cristinaponcela**

将“从备份恢复新 Pi”接入 onboarding 流程，关联任务 ERNDL-1160；摘要还提到需要扩展 things 层。

**意义：** 面向迁移和恢复体验的流程完善。所给摘要不足以确认备份覆盖范围及具体恢复保证。

## 4. 功能需求趋势

- **输入安全与内容保真是最集中的问题簇。** `!` 触发 Shell、粘贴标记替换、macOS 剪贴板崩溃共同表明：粘贴路径需要明确区分文本、内部标记和可执行命令。[#12830](https://github.com/earendil-works/pi/issues/12830) · [#12832](https://github.com/earendil-works/pi/issues/12832) · [#12824](https://github.com/earendil-works/pi/issues/12824)
- **性能需求兼顾“更快”和“可感知”。** 除启动耗时外，还有用户希望在工作指示器或页脚展示实时耗时，尤其适用于本地模型和慢速推理模型；该需求已关闭，1 条评论，未说明是否实现。[#12827](https://github.com/earendil-works/pi/issues/12827) · [#12838](https://github.com/earendil-works/pi/issues/12838)
- **终端兼容性继续向复杂环境延伸。** WindTerm 的事件差异与 Windows 下 Neovim 嵌套终端问题，说明验证范围需要超出常规独立终端。[#12840](https://github.com/earendil-works/pi/issues/12840) · [#12839](https://github.com/earendil-works/pi/issues/12839)
- **模型相关诉求更偏向配置一致性，而非新增模型。** 本次反馈集中在切换模型后思考等级是否正确，以及裸模型 ID 能否稳定用于脚本。[#12833](https://github.com/earendil-works/pi/issues/12833) · [#12826](https://github.com/earendil-works/pi/issues/12826)

## 5. 开发者关注点

1. **安全问题需要可验证的处理结果。** 建议跟踪 undici 的实际解析版本，以及粘贴触发命令问题的修复提交或版本说明，不以关闭状态作为安全结论。[#12835](https://github.com/earendil-works/pi/issues/12835) · [#12830](https://github.com/earendil-works/pi/issues/12830)
2. **相同配置应在不同入口产生相同结果。** `/model`、快捷键和 CLI 模型解析之间的差异，直接影响脚本可靠性和交互预期。[#12833](https://github.com/earendil-works/pi/issues/12833) · [#12826](https://github.com/earendil-works/pi/issues/12826)
3. **性能应分别衡量启动成本和会话增长成本。** 前者影响每次命令调用，后者影响长期交互；两类问题需要不同的基准和回归测试。[#12827](https://github.com/earendil-works/pi/issues/12827) · [PR #12837](https://github.com/earendil-works/pi/pull/12837)
4. **跨平台测试应覆盖快速操作与嵌套终端。** 连续粘贴、鼠标拖选及 Neovim 内运行，都是实际开发工作流中的稳定性边界。[#12824](https://github.com/earendil-works/pi/issues/12824) · [#12840](https://github.com/earendil-works/pi/issues/12840) · [#12839](https://github.com/earendil-works/pi/issues/12839)

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**2026-12-05｜数据来源：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)**

## 一、今日速览

今天的开发重心集中在 **Hosted Harness 并发与延迟优化、会话恢复可靠性，以及工作区文件扫描性能**。稳定性方面，社区报告了 WebShell 审批后错误显示执行失败的问题，同时 nightly 发布与主分支 CI 出现失败，值得优先跟踪。

过去 24 小时无新 Release；共有 **7 条 Issue、24 条 PR 更新**。以下覆盖全部 7 条 Issue，并从提供的 20 条 PR 中精选 10 条；PR 数据仅标注 OPEN/CLOSED，**CLOSED 不代表已确认合并**，评论数缺失也不用于热度判断。

## 二、社区热点 Issues

> 本次仅提供 7 条 Issue，因此不补足为 10 条。所有 Issue 均为 OPEN、👍 均为 0，当前关注度主要参考优先级、影响范围与讨论情况。

### 1. WebShell 将成功执行的命令误标为失败｜P1
审批完成后，工具卡片立即显示“Execution failed”；随后运行时记录成功并返回输出，但界面仍保持失败状态。问题指向审批事件与执行结果之间的时序处理，可能误导用户重复执行命令。

**社区反应：**3 条评论，是本批 Issue 中讨论最多的一条，也是唯一标记 P1 的问题。  
[Issue #19192](https://github.com/QwenLM/qwen-code/issues/19192)

### 2. Hosted Harness 工作拉取路径的并发与延迟优化｜P2
提出 work-pull 链路的一组改进方向，涉及任务领取并发及延迟。若问题得到验证，将直接影响托管 Agent 的调度效率。

**社区反应：**2 条评论。作者明确说明这些问题尚未经测量，其中首项应先通过延迟测试夹具确认，不能据此认定已有性能收益。  
[Issue #19188](https://github.com/QwenLM/qwen-code/issues/19188)

### 3. Nightly 发布失败
`v0.29.4-nightly.20261204.cd7089c4` 发布工作流失败，涉及 `quality` 和 `integration_docker` 两个任务。对依赖 nightly 验证最新修复的开发者而言，这是直接的交付阻塞信号。

**社区反应：**机器人自动创建，暂无评论；标记为 `ready-for-agent`、`autofix/approved`。  
[Issue #19208](https://github.com/QwenLM/qwen-code/issues/19208)

### 4. 主分支 TUI 安装验收失败
`tui-parity` 的 `installed/npm-opentui.test.ts` 失败，关联 Node26、私有 Bun 的已安装 npm 包验收场景。需要排查故障来自打包、运行环境还是 TUI 兼容性，当前不能确定根因。

**社区反应：**机器人上报，暂无评论，状态为 `needs-triage`。  
[Issue #19205](https://github.com/QwenLM/qwen-code/issues/19205)

### 5. 多工作区会话测试存在不稳定迹象
CI 巡检标记了单工作区 daemon 中 rewind 与 shell 行为测试的疑似 flaky 问题。该路径涉及会话调度，错误“稳定化”可能掩盖真实回归。

**社区反应：**2 条评论，已获自动修复授权；Issue 明确要求先看同提交重跑结果，若稳定复现，应按真实缺陷处理。  
[Issue #19184](https://github.com/QwenLM/qwen-code/issues/19184)

### 6. Session Search 内部接口与解析逻辑清理｜P3
跟进已合并的 PR #19167，计划取消七个内部常量/辅助函数的导出，并去重 scanner 解析逻辑。主要价值是缩小模块暴露面、降低维护成本。

**社区反应：**2 条评论，标记为 `ready-for-agent`，属于非阻塞的后续重构。  
[Issue #19200](https://github.com/QwenLM/qwen-code/issues/19200)

### 7. Overload 诊断测试保护范围扩展｜P3
承接 PR #19134 多轮修复与自动审查中延期的六项建议级 guard 扩展事项。体现出项目在审查收敛和测试覆盖之间采用“先收敛、再跟踪”的处理方式。

**社区反应：**2 条评论，属于测试覆盖补强，不是已确认的高优先级故障。  
[Issue #19211](https://github.com/QwenLM/qwen-code/issues/19211)

## 三、重要 PR 进展

| PR | 状态 | 核心内容与开发者价值 |
|---|---|---|
| [#19203 工作区 glob 遍历优化](https://github.com/QwenLM/qwen-code/pull/19203) | OPEN | 在遍历时直接剪枝 `.gitignore`、`.qwenignore` 排除的子树，并对候选路径做有序、有界并发解析，目标是减少大型工作区的无效扫描。 |
| [#19202 任务领取串行化与生命周期 guard 限制](https://github.com/QwenLM/qwen-code/pull/19202) | CLOSED | 每个 Java 实例同一时间仅允许一个 work poll 领取新任务；其他 poll 仍可返回已有重派任务和请求项，领取完成后再次唤醒，协调并发领取行为。 |
| [#19194 避免加载中任务触发立即轮询返回](https://github.com/QwenLM/qwen-code/pull/19194) | CLOSED | Harness 在轮询中报告已开始加载的 claims，控制面不再仅因这些任务的重派而立即返回，目标是减少无效往返。 |
| [#19196 Helm 暴露 Session 驻留上限](https://github.com/QwenLM/qwen-code/pull/19196) | CLOSED | 新增可选配置 `harness.maxSessions`；Pod 达到已驻留或正在打开的 Session 上限后停止领取新任务，同时继续服务已有会话。 |
| [#19199 兼容更多生成长度参数](https://github.com/QwenLM/qwen-code/pull/19199) | OPEN | 在 `generation_config` 中接受 `max_completion_tokens`、`max_new_tokens`，提升不同调用方的参数兼容性。该 PR 基于 #16344 堆叠，评审需区分依赖改动。 |
| [#19198 对齐 Harness 与 Core 输出预算规则](https://github.com/QwenLM/qwen-code/pull/19198) | OPEN | 修复不同 gateway ID 格式下模型系列识别与输出预算规则的一致性问题；同样依赖 #16344。 |
| [#19197 PR 绑定容错与 `/pr` 恢复](https://github.com/QwenLM/qwen-code/pull/19197) | OPEN | 将权威 PR 绑定字段与 daemon 派生的可选快照字段分开校验，避免异常快照破坏绑定，并让 WebShell 支持通过显式 `/pr` 命令恢复。 |
| [#19193 延迟工具目录默认仅列名称](https://github.com/QwenLM/qwen-code/pull/19193) | CLOSED | 默认精简 deferred tool 目录，必要时由工具选择附加短提示；`tool_search` 仍匹配描述并返回完整声明，目标是压缩初始上下文开销。 |
| [#19195 简化工作流与子 Agent 指引](https://github.com/QwenLM/qwen-code/pull/19195) | CLOSED | 移除 headless 提示词中对提问及文本问题输出的一刀切限制，同时保留单轮任务和阻塞处理指引；测试要求更强调实际行为与项目需求。 |
| [#19212 稳定审批交接与日志恢复测试](https://github.com/QwenLM/qwen-code/pull/19212) | OPEN | 在替换 Harness 前同步等待持久化 placement 释放；恢复测试允许独立读取同一已提交事务，同时保留分页与持久化唯一性校验。 |

## 四、功能需求趋势

### 1. 托管 Agent 更重视调度效率与延迟验证
工作领取并发、长轮询行为和会话容量控制形成同一条优化主线。值得注意的是，社区正在强调**先测量、再设计**，而非仅凭代码审阅判断性能瓶颈。  
关联：[Issue #19188](https://github.com/QwenLM/qwen-code/issues/19188)

### 2. 会话与工具状态一致性成为可靠性重点
WebShell 的审批结果与工具执行状态不一致，以及 rewind、shell 会话测试问题，都说明异步事件和会话生命周期边界仍是需要加强的区域。  
关联：[Issue #19192](https://github.com/QwenLM/qwen-code/issues/19192)、[Issue #19184](https://github.com/QwenLM/qwen-code/issues/19184)

### 3. 测试与发布链路治理需求突出
7 条 Issue 中，有 4 条直接涉及测试、CI 或发布：补充诊断测试保护、排查 flaky、修复 nightly 发布及 TUI 验收失败。当前质量保障信号比新功能诉求更集中。  
关联：[Issue #19211](https://github.com/QwenLM/qwen-code/issues/19211)、[Issue #19208](https://github.com/QwenLM/qwen-code/issues/19208)、[Issue #19205](https://github.com/QwenLM/qwen-code/issues/19205)

### 4. 核心模块持续收敛内部接口
Session Search 后续工作侧重减少不必要导出与重复解析逻辑，体现出对模块边界、可维护性和 Agent 可接手任务拆分的重视。  
关联：[Issue #19200](https://github.com/QwenLM/qwen-code/issues/19200)

*本批 Issue 尚未形成 IDE 集成或新模型支持的集中需求信号；模型参数兼容性主要体现在 PR 中。*

## 五、开发者关注点

- **执行结果必须可信。** 工具实际成功却显示失败，会削弱用户对界面的信任；WebShell 需要正确处理审批与结果事件的先后顺序。  
  [#19192](https://github.com/QwenLM/qwen-code/issues/19192)

- **不要用“消除 flaky”掩盖真实缺陷。** 应先确认是否同提交可稳定复现，再决定修业务逻辑还是测试同步条件。  
  [#19184](https://github.com/QwenLM/qwen-code/issues/19184)

- **性能改动需要可复现的基线。** Hosted Harness 的并发优化应配合延迟夹具验证，避免将推测写成收益结论。  
  [#19188](https://github.com/QwenLM/qwen-code/issues/19188)

- **交付质量不仅是源码测试通过。** Nightly 发布、Docker 集成和已安装 npm 包验收均出现失败，说明打包与部署路径仍需重点守护。  
  [#19208](https://github.com/QwenLM/qwen-code/issues/19208)、[#19205](https://github.com/QwenLM/qwen-code/issues/19205)

- **恢复能力与上下文效率同步推进。** PR 绑定恢复、精简工具目录分别面向状态异常后的可恢复性，以及 Agent 初始上下文开销。  
  [#19197](https://github.com/QwenLM/qwen-code/pull/19197)、[#19193](https://github.com/QwenLM/qwen-code/pull/19193)

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-05｜统计窗口：所提供的过去 24 小时数据**

> **数据说明：**来源标注为 `Hmbown/DeepSeek-TUI`，但所列 Issue、PR 均指向 `codewhale-hq/Codewhale`。本文按条目实际指向附上链接，不推断两者关系。窗口内仅有 **1 条 Issue、7 条 PR**，以下全部列出，不补足至 10 条；PR 评论数未提供，不能据此判断讨论热度。

## 1. 今日速览

今日动态集中在 **Android/Termux 稳定性、模型服务商接入与依赖维护**：一条用户报告指出，v0.10.4 在 Termux 中因访问文件系统根目录遭遇权限错误，导致子代理会话关闭中止，值得移动端用户优先关注（[Issue #7680](https://github.com/codewhale-hq/Codewhale/issues/7680)）。功能侧新增 GenMagic OpenAI 兼容服务商的 PR 尚待合入（[PR #7687](https://github.com/codewhale-hq/Codewhale/pull/7687)）；其余 6 条 PR 均为依赖或 GitHub Actions 更新，窗口内无新版本发布。

## 2. 社区热点 Issues

### Android/Termux：持久化存储准入失败，影响子代理会话关闭
**[Issue #7680](https://github.com/codewhale-hq/Codewhale/issues/7680)｜OPEN｜作者：manuti**

- **问题表现：**用户报告，v0.10.4 每次启动 TUI 时，在引擎启动前两次出现 `delegated store admission failed` 警告，底层错误为打开 `/` 时遭遇 `Permission denied (os error 13)`；标题指出该问题会中止子代理会话关闭。
- **为何重要：**问题涉及移动端受限文件系统环境中的存储访问与会话生命周期，而非单纯的日志噪声。对于依赖 Termux 使用多代理工作流的用户，可能影响正常结束会话。
- **社区反应：**目前 **0 评论、0 点赞**，尚无所提供数据中的维护者确认、修复方案或变通方法；暂不能判断影响范围。
- **后续关注：**需确认触发根目录访问的具体路径，以及是否需要针对 Android/Termux 调整持久化目录或权限处理。

## 3. 重要 PR 进展

**以下 7 条 PR 均处于 OPEN 状态，尚不能视为已交付能力。**

| PR | 功能或维护内容 | 重要性与关注点 |
|---|---|---|
| **[ #7687：新增 GenMagic 服务商](https://github.com/codewhale-hq/Codewhale/pull/7687)** | 将 `genmagic` 作为内置 OpenAI 兼容服务商接入，补充描述符、默认配置覆盖、黄金测试与文档。作者：founden-bot。 | 今日唯一直接扩展用户功能的 PR，有望简化 GenMagic 接入；仍需等待评审与合入。 |
| **[#7686：regex 1.13.1 → 1.13.2](https://github.com/codewhale-hq/Codewhale/pull/7686)** | Rust 正则表达式依赖补丁升级，摘要列有上游错误修复。 | 属于基础维护；具体收益与回归风险需结合完整变更和测试结果确认。 |
| **[#7685：jsonwebtoken 11.1.0 → 12.0.0](https://github.com/codewhale-hq/Codewhale/pull/7685)** | JWT 相关依赖跨主版本升级。 | 应重点检查 API 兼容性及令牌处理相关测试；现有信息不足以将其认定为安全修复。 |
| **[#7684：Windows 依赖组升级](https://github.com/codewhale-hq/Codewhale/pull/7684)** | 同时更新 `windows-sys` 与 `windows`，其中 `windows-sys` 从 0.61.2 升至 0.101.0。 | 涉及 Windows 平台底层绑定，值得关注编译兼容性与平台回归测试。 |
| **[#7683：更新 Codewhale Action 引用](https://github.com/codewhale-hq/Codewhale/pull/7683)** | GitHub Actions 中的 `codewhale-hq/Codewhale` 引用更新至新提交。 | 属于 CI 工作流维护，不应解读为客户端功能发布。 |
| **[#7682：action-gh-release 3.0.4 → 3.0.5](https://github.com/codewhale-hq/Codewhale/pull/7682)** | 升级 `softprops/action-gh-release`。 | 主要影响发布自动化流程，需关注工作流运行结果。 |
| **[#7681：更新 publish Action 引用](https://github.com/codewhale-hq/Codewhale/pull/7681)** | 更新 `codewhale-hq/Codewhale/scripts/github-action/publish` 的固定提交引用。 | 属于发布链路维护，需验证发布步骤兼容性。 |

其中 6 条依赖维护 PR 均由 **dependabot[bot]** 提交；所有 PR 点赞数均为 0，评论数缺失，无法据此评估社区支持度。

## 4. 功能需求趋势

**Issue 样本仅 1 条，以下属于方向性信号，不代表已形成广泛共识。**

- **移动端与受限环境兼容性：**Termux 报告凸显了 Android 文件系统权限与桌面环境的差异，提示存储路径选择和权限处理需要更充分的平台适配。关联：[Issue #7680](https://github.com/codewhale-hq/Codewhale/issues/7680)。
- **多代理状态持久化与会话可靠性：**故障出现在 delegated durable store 与子代理会话关闭环节，说明代理工作流的状态管理和正常退出体验值得持续关注。关联：[Issue #7680](https://github.com/codewhale-hq/Codewhale/issues/7680)。
- **补充观察——服务商覆盖扩展：**GenMagic PR 显示开发侧仍在拓展 OpenAI 兼容服务商生态，但这不是本次 Issue 样本直接反映的用户需求。关联：[PR #7687](https://github.com/codewhale-hq/Codewhale/pull/7687)。

## 5. 开发者关注点

1. **优先复现 Termux 权限故障。**应核查访问 `/` 的原因，并验证存储初始化失败是否确实阻断会话关闭；当前尚无已确认解决方案。关联：[Issue #7680](https://github.com/codewhale-hq/Codewhale/issues/7680)。
2. **审查状态存储失败后的处理路径。**日志称将在下一次委派写入时重试，但用户同时报告关闭会话中止，需要确认重试行为与会话退出逻辑是否协调。关联：[Issue #7680](https://github.com/codewhale-hq/Codewhale/issues/7680)。
3. **对高跨度依赖升级加强回归验证。**`jsonwebtoken` 跨主版本升级及 Windows 绑定更新比普通补丁升级更值得重点审查。关联：[PR #7685](https://github.com/codewhale-hq/Codewhale/pull/7685)、[PR #7684](https://github.com/codewhale-hq/Codewhale/pull/7684)。
4. **新服务商接入关注配置、测试与文档的一致性。**GenMagic PR 已覆盖这些方面，后续应确认评审和测试结果，而非仅关注描述符是否加入。关联：[PR #7687](https://github.com/codewhale-hq/Codewhale/pull/7687)。

**总体判断：**今日是“维护为主、接入扩展为辅”的更新窗口。最值得追踪的是 Termux 会话关闭故障；目前证据不足以判断其普遍性，也不足以归纳出其他高频用户需求。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*