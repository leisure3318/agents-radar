# OpenClaw 生态日报 2026-11-29

> Issues: 7 | PRs: 45 | 覆盖项目: 13 个 | 生成时间: 2026-11-29 03:55 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报
**日期：2026-11-29｜统计窗口：过去 24 小时**

> 数据口径：Issues 共 7 条；PR 更新共 45 条，仅提供其中 30 条详情。PR 的 `CLOSED` 状态无法区分“已合并”与“未合并关闭”；PR 评论数为 `undefined`，不能据此做热度排名。以下判断仅基于所给标题、摘要和标签，不将提案视为已上线功能。

## 1. 今日速览

今日共更新 **7 条 Issue、45 条 PR**，其中 4 条 Issue 仍开放、3 条已关闭，37 条 PR 仍开放、8 条已合并或关闭，开发活动较活跃。可见变更主要集中于 **Web UI 交互打磨、测试维护、Gateway 运维与执行可靠性**，更偏向质量收敛，而非大型功能扩张。稳定性方面，两条 P1 问题值得优先关注：发布分支缺少启动修复，以及 Docker 沙箱在特定目录权限下所有命令执行失败（[Issue #207930](https://github.com/openclaw/openclaw/issues/207930)、[Issue #207919](https://github.com/openclaw/openclaw/issues/207919)）。今日无新版本发布；目前只能确认修复与优化持续进入评审流程，尚不能确认这些变更已交付给用户。

## 2. 项目进展

### 重要关闭 PR：涉及集成边界、执行效率与测试可靠性

以下 PR 均标记为 **CLOSED，是否合并需进一步核验**。

| PR | 变更目标与意义 | 状态解读 |
|---|---|---|
| [#207924：移除内置 GBrain 适配器](https://github.com/openclaw/openclaw/pull/207924) | 提议撤下外部服务专用的内置适配器及相关部署、文档维护，收缩核心仓库责任边界 | 关联 Issue 同样关闭，但不能据此断言已移除；带有兼容性风险标签 |
| [#207927：降低并发命令内存采样开销](https://github.com/openclaw/openclaw/pull/207927) | 减少 Linux 下多个进程树采样完成时重复构建 PID 映射及用量记录的开销 | 面向高并发执行场景的效率优化，摘要未提供量化收益 |
| [#207822：更新回滚测试与已发布 worker 保持一致](https://github.com/openclaw/openclaw/pull/207822) | 修正 16 个数据库回滚用例中 7 个失败所涉及的测试夹具问题 | 主要增强测试可信度，不应描述为生产回滚逻辑已修复 |
| [#207732：修正 provider 请求头过滤测试](https://github.com/openclaw/openclaw/pull/207732) | 让 `__proto__` 真正进入过滤测试，补足原有夹具未覆盖的路径 | 属于防护行为的测试覆盖改进，并非已证实的生产漏洞修复 |
| [#207700：保留 SearXNG 搜索结果发布日期](https://github.com/openclaw/openclaw/pull/207700) | 避免 `publishedDate` 在结果转换中丢失，改善新闻等时效性检索信息 | 是否已进入主干或发布版本尚不明确 |

**整体判断：**今日推进以局部可靠性与维护性改进为主。关闭状态本身不足以衡量实际交付量，不能将统计中的 8 条“已合并/关闭”全部计为已落地成果。

## 3. 社区热点

### 消息被主动抑制，却被 Gateway 报为发送失败
[Issue #207546](https://github.com/openclaw/openclaw/issues/207546) 有 **4 条评论**，是所给 Issue 中讨论最多的一条，其余均为 1 条评论。问题指向 `send` RPC 未处理 `suppressed` 状态，使 `message_sending` hook 主动阻止发送后仍出现 `No delivery result / UNAVAILABLE`。背后诉求是：**区分“策略上不发送”和“投递失败”，让上层自动化获得准确状态。**

### 发布分支与修复同步
[Issue #207930](https://github.com/openclaw/openclaw/issues/207930) 指出 `release/2026.12.1` 缺少两项启动修复，并报告主干版本号落后于已发布版本。虽然仅有 1 条评论，但其 P1、`impact:crash-loop` 标签使其风险高于一般 UI 反馈，反映出发布一致性与回归验证方面的压力。

### Claude CLI 调用来源标识
[Issue #207925](https://github.com/openclaw/openclaw/issues/207925) 关注 Claude Code 进程统一报告为 `sdk-cli`，且定时任务无法按配置标记；已有开放修复提案 [PR #207938](https://github.com/openclaw/openclaw/pull/207938)。用户需要更清晰地区分 OpenClaw 启动的任务来源，但现有材料不足以推断其对订阅额度或计费的实际影响。

**热度限制：**所有展示条目的 👍 均为 0；PR 评论数缺失，因此不能据此判断最受欢迎的 PR。

## 4. Bug 与稳定性

按优先级及潜在影响排列：

| 严重度 | 问题与用户影响 | 当前状态 / Fix PR |
|---|---|---|
| **P1** | [#207930](https://github.com/openclaw/openclaw/issues/207930)：发布分支缺少启动修复，带有崩溃循环标签；报告来自大数据库启动、更新测试场景 | **开放**。提及已有 #207500、#207502，但未提供其详情或发布分支补入记录 |
| **P1** | [#207919](https://github.com/openclaw/openclaw/issues/207919)：从 2026.11.5 升级到 2026.11.10 后，沙箱用户无法写入工作区 `.openclaw` 时，TMPDIR 创建前置步骤导致所有命令执行失败 | **开放**。所给数据未见关联 fix PR |
| **P2** | [#207941](https://github.com/openclaw/openclaw/issues/207941)：飞书回复将内部 UUID 当作 `open_message_id`，触发 400/99992354 并使出站消息进入死信 | **已关闭**。未提供关联 fix PR，关闭不代表已确认修复 |
| **P2** | [#207546](https://github.com/openclaw/openclaw/issues/207546)：hook 抑制发送时，Gateway 错误返回不可用状态 | **开放**。所给数据未见关联 fix PR |
| **P2** | [#207925](https://github.com/openclaw/openclaw/issues/207925)：Claude CLI 与定时任务来源标识不符合配置预期 | **开放**。已有 [#207938](https://github.com/openclaw/openclaw/pull/207938)，仍待证明与评审 |

另有值得跟进的可用性修复：[PR #207926](https://github.com/openclaw/openclaw/pull/207926) 试图解决离线创建 agent 已保存成功，却退出码为 13、标准输出为空的问题，避免自动化把“已创建”误判为失败。

## 5. 功能请求与路线图信号

今日显性需求更偏向**产品边界收敛与可用性补强**，而非新增大型能力。

- **缩减服务专属内置集成。**[Issue #207922](https://github.com/openclaw/openclaw/issues/207922) 请求退役 GBrain 专用适配器，同时保留通用 MCP 集成及既有用户配置。关联 [PR #207924](https://github.com/openclaw/openclaw/pull/207924) 已关闭，但实际是否采纳仍需核验。
- **提高定时智能体的可观测性与可操作性。**除 Claude 来源标识修复 [#207938](https://github.com/openclaw/openclaw/pull/207938) 外，[PR #207864](https://github.com/openclaw/openclaw/pull/207864) 还拟调整任务模板，避免沙箱中的定时助手依赖不可用的宿主机 CLI 来更新任务笔记；后者仍等待作者处理。
- **降低维护操作的停机时间。**[PR #207292](https://github.com/openclaw/openclaw/pull/207292) 拟将 Doctor 的只读检查前移到停止 Gateway 之前。作者测量显示，这部分检查在 4 GiB、20 GiB 数据库下分别耗时约 4.3 秒、12.1 秒；这些数字是现有停机窗口内的检查耗时，**不是已实现的收益**。
- **让界面更及时反馈用户操作。**Workboard 卡片归档、恢复和拖动后的即时更新分别见 [#207790](https://github.com/openclaw/openclaw/pull/207790)、[#207787](https://github.com/openclaw/openclaw/pull/207787)；已发送消息保留技能标识见 [#207828](https://github.com/openclaw/openclaw/pull/207828)。

上述开放 PR 是近期版本的候选，但当前数据没有版本归属或合并承诺。

## 6. 用户反馈摘要

> 未提供评论正文，以下从 Issue 描述提炼，不作为评论情绪或用户满意度统计。

- **升级不应破坏基本执行能力。**沙箱回归报告来自明确的版本升级路径，说明工作区权限组合需要纳入回归测试（[#207919](https://github.com/openclaw/openclaw/issues/207919)）。
- **大数据量部署需要更可靠的启动与维护流程。**发布分支启动问题与 Doctor 停机优化共同表明，数据库规模增长后，启动与运维成本已成为实际痛点（[#207930](https://github.com/openclaw/openclaw/issues/207930)、[#207292](https://github.com/openclaw/openclaw/pull/207292)）。
- **消息通道需要准确表达投递结果。**飞书死信和 hook 抑制状态误报分别影响“能否送达”和“如何判断结果”，都直接关系到个人助手及自动化工作流的可信度（[#207941](https://github.com/openclaw/openclaw/issues/207941)、[#207546](https://github.com/openclaw/openclaw/issues/207546)）。
- **暂无可验证的正向满意度信号。**所给数据以问题和修复提案为主，未包含修复后用户确认，不能据此判断满意度改善。

## 7. 待处理积压与维护建议

当前可见条目均在 **11 月 28—29 日创建或更新**，不足以识别“长期未响应”积压。以下应视为优先跟进队列，而非长期搁置项目：

1. **优先核验发布分支完整性。**确认启动修复是否已补入，并补充大数据库场景验证结果（[#207930](https://github.com/openclaw/openclaw/issues/207930)）。
2. **推动沙箱权限回归进入修复阶段。**当前尚未展示 fix PR，建议覆盖非可写工作区与不同沙箱用户的组合（[#207919](https://github.com/openclaw/openclaw/issues/207919)）。
3. **明确已关闭消息丢失问题的处置结论。**飞书问题仍缺少可见的修复关联或关闭原因，用户无法判断是否需要升级、配置调整或继续排查（[#207941](https://github.com/openclaw/openclaw/issues/207941)）。
4. **补齐需要证明或产品决策的 PR。**Claude 来源标识涉及配置行为，且关联 Issue 标记需要维护者评审与产品决策，应明确预期语义及验证方式（[#207925](https://github.com/openclaw/openclaw/issues/207925)、[#207938](https://github.com/openclaw/openclaw/pull/207938)）。
5. **关注兼容性变更的最终结论。**内置插件展示规则和 GBrain 集成退役均带有兼容性风险信号，若采纳，应提供明确说明（[#207935](https://github.com/openclaw/openclaw/pull/207935)、[#207924](https://github.com/openclaw/openclaw/pull/207924)）。

**健康度结论：开发与评审活动活跃，但稳定性交付仍需验证。**短期重点应是关闭启动、沙箱执行与消息投递的可靠性缺口，并让“问题关闭—修复合并—版本发布”的关联更加清晰。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-11-29｜观察窗口：过去 24 小时**

> **口径说明：**以下仅依据所给摘要。Issue/PR 数量为当日更新量，不代表仓库总量；`CLOSED` 不等于已合并，开放 PR 不等于已上线功能。单日活动不能用于判断长期维护趋势，也不能替代社区规模、代码质量或安全性的完整评估。

## 1. 生态全景

本次覆盖的 **13 个项目共出现 17 条 Issue、64 条 PR 更新**，活动集中于 OpenClaw、Hermes Agent 和 ZeroClaw，三者贡献了全部可见 PR 更新。今日主线不是扩展智能体能力，而是补齐**执行控制、配置一致性、跨平台兼容与长期运行可靠性**。定时任务正从简单提醒演化为多步骤自动化，用户开始要求手动验证、明确授权和准确的执行反馈。所有项目均未见新版本发布，当前更应关注“修复提交—验证—合并—发布”的闭环，而非单纯比较提交数量。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当日健康度与主要观察 |
|---|---:|---:|---|---|
| **OpenClaw** | 7 | **45** | 无新版本 | 活动量最高；质量收敛明显，但启动、沙箱执行两项 P1 风险仍开放 |
| **Hermes Agent** | 7 | **13** | 无新版本 | 修复覆盖面广；工具过滤、Hook 控制、备份与终端可靠性需优先验证 |
| **ZeroClaw** | 0 | **6** | 无新版本 | 安全加固集中；全部 PR 开放，且 4 条为 L/XL，审查压力较大 |
| **NanoBot** | 1 | 0 | 无新版本 | 低活动量；复杂 cron 任务验证需求清晰，尚无实现进展 |
| **NullClaw** | 1 | 0 | 无新版本 | 低活动量但风险关注度高；安全边界报告待确认，未见修复 PR |
| **CoPaw*** | 1 | 0 | 无新版本 | 桌面端模型加载问题可能阻断使用；根因与影响范围未明 |
| PicoClaw | 0 | 0 | 未见发布活动 | 窗口内无活动，健康度信息不足 |
| NanoClaw | 0 | 0 | 未见发布活动 | 同上 |
| IronClaw | 0 | 0 | 未见发布活动 | 同上 |
| LobsterAI | 0 | 0 | 未见发布活动 | 同上 |
| TinyClaw | 0 | 0 | 未见发布活动 | 同上 |
| Moltis | 0 | 0 | 未见发布活动 | 同上 |
| ZeptoClaw | 0 | 0 | 未见发布活动 | 同上 |
| **合计** | **17** | **64** | **均未见新发布** | **6 个项目有更新，7 个项目窗口内无活动** |

\* CoPaw 摘要中的唯一 Issue 实际指向 `agentscope-ai/QwenPaw`，不能据此认定两者已更名或迁移。

**数据边界：**OpenClaw 的 45 条 PR 仅提供 30 条详情，因此其活动方向判断并不覆盖全部更新。

## 3. OpenClaw 在生态中的定位

### 优势：当日工程活动最密集，维护议题覆盖最广

OpenClaw 占本次生态 **70.3% 的 PR 更新量（45/64）**，约为 Hermes 的 3.5 倍。可见议题同时覆盖 Web UI、Gateway、命令执行、消息通道、数据库运维、测试与集成维护，体现出较广的产品和工程维护面。

与 Hermes、ZeroClaw 相比，其当日特色不仅是执行安全，还包括**升级连续性、交互反馈、运维停机时间和自动化状态语义**，更接近综合助手平台的质量治理。

### 技术路线：出现“核心边界收敛”的信号

[GBrain 专用适配器退役提案](https://github.com/openclaw/openclaw/pull/207924)提出减少服务专属内置集成、保留通用 MCP 接入。这提示一种可能方向：**核心维护通用能力，将服务差异留在扩展边界**。但 PR 仅标为关闭，尚不能认为该路线已正式落地。

对比而言：

- **Hermes**：今日更强调 Desktop/Gateway、多 Profile、插件和真实浏览器工作流的一致性。
- **ZeroClaw**：今日更强调 daemon 权威控制、工具拒绝策略和 capability-scoped 文件访问等执行约束。
- **NanoBot**：当前反馈集中于个人助手定时任务的可操作性，材料不足以比较其整体架构。

### 社区规模：只能确认活动领先，不能确认规模领先

OpenClaw 与 Hermes 的 Issue 更新量相同，均为 7 条；OpenClaw 的单条 Issue 最高评论数为 4，Hermes 为 1。由此只能说 **OpenClaw 当日开发活动最强、存在相对更多的局部讨论**；缺少贡献者数、活跃用户、Star 和长期数据，无法判断社区规模排名。

其主要约束是：活动量虽高，但启动、沙箱执行和消息投递仍存在可靠性缺口，尚不能把高更新量直接解读为高成熟度。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与信号 |
|---|---|---|
| **权限配置必须真实生效** | Hermes、NullClaw、ZeroClaw | MCP include/exclude、工作区限制、子代理沙箱、`deny_all_tools` 等配置不能只被保存或展示，而应在执行路径强制落实 |
| **智能体必须可停止、可约束** | Hermes、ZeroClaw；NullClaw 相关 | Hook 的停止指令、daemon 紧急停止、子智能体超时和命令风险门控，需要可靠阻断实际执行 |
| **定时任务走向可调试、可治理** | NanoBot、Hermes、OpenClaw、ZeroClaw | 分别涉及手动触发验证、cron 内调度授权、任务来源标识与沙箱工具可用性，以及 cron 策略加固 |
| **配置状态与运行状态分离** | OpenClaw、Hermes | “主动抑制发送”不能等同发送失败；“配置启用 MCP”不能等同服务正常运行 |
| **真实部署环境成为测试重点** | OpenClaw、Hermes | Docker 权限、共享文件系统、Windows Profile 锁、Linux 管道与容器资源限制暴露兼容性边界 |
| **长期运行需要运维治理** | OpenClaw、Hermes、ZeroClaw | 大数据库启动与维护、备份归档、core dump 清理、日志临时文件恢复等问题进入日常维护范围 |
| **扩展边界与用户控制权** | OpenClaw、Hermes | 前者讨论服务专属集成退役，后者要求默认插件可退出、安装行为透明；共同指向更明确的核心/扩展责任边界 |

其中，**“权限声明与实际执行不一致”是跨项目最值得优先关注的信号**。它出现在工具过滤、委派、工作区限制和停止控制等不同环节，说明仅验证配置解析和界面展示远远不够。

## 5. 差异化定位分析

以下是基于当日议题推导的侧重，**不是完整产品能力或架构评级**。

| 项目 | 可见功能侧重 | 主要用户画像/场景 | 可见架构与工程特征 |
|---|---|---|---|
| **OpenClaw** | 综合助手工作流、消息通道、任务管理及运维 | 多渠道自动化用户、需要持续部署和升级的维护者 | Gateway、Docker 沙箱、Web UI 与数据库运维形成较广维护面；存在集成边界收敛提案 |
| **Hermes Agent** | 桌面与 Gateway 协作、工具生态、个人工作环境 | 多 Profile、插件、浏览器登录态等复杂本地工作流用户 | Desktop/Gateway 状态同步、共享后端与 Profile 隔离是突出工程议题 |
| **ZeroClaw** | 自主运行的控制能力与安全约束 | 无人值守任务、多渠道接入及重视执行边界的部署者 | daemon 管理紧急停止、委派策略、capability-scoped 文件句柄是今日核心方向 |
| **NanoBot** | 个人助手的周期任务操作体验 | 维护多个跨聊天、多步骤 cron 流程的个人用户 | 希望把手动执行能力暴露给 agent 工具；整体架构信息不足 |
| **NullClaw** | 当前关注点是既有安全机制的正确性 | 使用子代理、Shell、MCP 并依赖工作区限制的用户 | 报告质疑不同执行路径的隔离一致性，尚待确认 |
| **CoPaw / QwenPaw 来源条目** | 桌面端模型配置与会话可用性 | 通过图形界面选择模型、进行对话的用户 | 当前故障涉及模型列表加载链路，不能据此推断完整架构 |

其余七个项目缺少当日技术信息，不宜依据名称推断轻量化程度、硬件定位、实现语言或安全优势。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活动量、质量巩固型：OpenClaw。**  
  UI、测试、运维与执行可靠性并行推进，表现为较大维护面的质量收敛，而非明显的大功能扩张。

- **较高活动量、稳定性修补型：Hermes Agent。**  
  13 条 PR 中 12 条开放，覆盖多个真实部署边界；修复候选丰富，但交付尚待确认。

- **中等活动量、安全集中迭代型：ZeroClaw。**  
  6 条新 PR 全部开放，涉及多项关键安全控制；快速提交不等于完成安全治理，尤其需要控制大 PR 的审查风险。

- **低活动量、需求或故障驱动型：NanoBot、NullClaw、CoPaw。**  
  分别体现复杂任务验证需求、安全报告和核心可用性问题，不能简单归为“成熟稳定”或“维护不足”。

- **窗口内静默：其余七个项目。**  
  无法判断其处于稳定维护、阶段休整还是活动下降。

### 热度与成熟度应分开看

本批 Issue 评论合计仅 **7 条**，展示条目的点赞均为 0，PR 评论数据缺失，因此没有充分证据支持“广泛社区热议”的判断。成熟度更应通过以下指标检验：

1. 高风险问题是否有可复现测试；
2. 安全和授权规则是否在所有执行路径一致生效；
3. 修复是否明确关联到合并记录和发布版本；
4. 是否获得修复后的用户确认。

**目前材料能证明维护活动存在，但不足以给出可靠的项目成熟度排名。**

## 7. 值得关注的趋势信号

### ① 竞争重点从“会调用工具”转向“能否可信地调用工具”

Hermes、NullClaw、ZeroClaw 的共同问题说明，工具数量并非唯一核心指标，**拒绝策略、隔离边界与停止能力**正成为基础要求。

**开发者参考：**把拒绝路径、子代理继承权限、异常中断纳入端到端测试，而不只测试成功调用。

### ② 定时助手正在成为持续运行的工作流系统

NanoBot 用户维护二十多个周期任务，任务涉及读取表格、计算和格式化发送；其他项目也出现授权、来源标识和策略治理需求。

**开发者参考：**任务系统应逐步提供手动触发、执行记录、结果反馈、重复执行防护和明确的调度语义。这些是工程建议，并非各项目已确认路线图。

### ③ 可观测性正从界面体验上升为自动化正确性

OpenClaw 的发送抑制误报、Hermes 的 MCP 状态展示问题表明，上层流程需要准确区分**已配置、运行中、被策略阻止、失败和完成**。

**开发者参考：**设计机器可读的状态模型，避免用单一布尔值或通用错误覆盖不同结果。

### ④ 成熟使用场景的成本集中在模型之外

备份、权限、Profile 锁、日志、磁盘和升级分支同步，正在成为影响助手可用性的实际瓶颈。

**技术决策参考：**评估项目时，应同时验证升级回滚、备份恢复、资源清理、权限兼容及故障诊断，而不是只比较模型支持和工具清单。

### ⑤ 安全治理需要包含披露与交付流程

NullClaw 的报告还涉及私密报告渠道与文档可能不一致；多个项目存在修复提案但尚无发布确认。

**维护者参考：**建立清晰的漏洞接收渠道，并让用户能追踪“报告—确认—修复—发布”的完整链路。

---

## 综合判断

**OpenClaw 是当日工程活动的中心，Hermes 是多环境稳定性修补的重要观察对象，ZeroClaw 则呈现最集中的安全加固行动。**但三者都尚未展示本窗口内明确的发布闭环，不能据 PR 数量判断实际交付领先。

对于技术决策者，下一阶段最值得比较的不是“谁新增了更多能力”，而是：**谁能将执行边界、核心可靠性和运维能力转化为经过验证、可追踪、已发布的成果。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-11-29

> 项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)  
> 统计范围：所提供的过去 24 小时 GitHub 更新数据；不代表仓库全部历史状态。

## 1. 今日速览

过去 24 小时，NanoBot 有 **1 条 Issue 更新**，为当日新建的功能请求；无 PR 更新，也无新版本发布，整体可见活跃度偏低。今日唯一新增议题是将定时任务的**手动执行能力暴露给 agent 工具**，反映出个人助手用户对复杂周期任务调试与验证的需求。该 Issue 暂无评论或点赞，尚不能视为社区共识，也没有关联 PR 可确认实现进度。当前数据未出现新增 Bug 或回归报告，但不足以据此判断项目整体稳定性或长期健康趋势。  
来源：[项目仓库](https://github.com/HKUDS/nanobot) · [Issue #6829](https://github.com/HKUDS/nanobot/issues/6829)

## 2. 项目进展

- **今日无可确认的代码交付。** 提供的数据中没有 PR 更新，也没有合并或关闭记录，因此无法确认有功能落地或修复完成。今日的可见进展主要是新增了一项定时任务使用体验需求，而非代码层面的推进。  
  链接：[Pull Requests](https://github.com/HKUDS/nanobot/pulls) · [Issue #6829](https://github.com/HKUDS/nanobot/issues/6829)

## 3. 社区热点

### #6829：通过 agent 工具手动执行定时任务

- **状态与热度：** OPEN；作者 `zhang-li-cs`；当日创建并更新；**0 条评论、0 个 👍**。
- **核心诉求：** 用户希望通过 agent 工具手动触发 cron 任务，便于在调整任务文案、执行时间或升级后进行验证。
- **使用背景：** 作者将 NanoBot 作为个人助手使用，维护约二十多个周期任务，分布在多个聊天中；任务涉及读取表格、计算并发送格式化消息，并非简单的一次性提醒。
- **分析：** 该需求体现出周期任务从“按时执行”走向“可调试、可验证”的使用诉求。不过它只是今日唯一的讨论入口，尚无社区互动，不能据此认定为高热度议题。

链接：[Issue #6829](https://github.com/HKUDS/nanobot/issues/6829)

## 4. Bug 与稳定性

- **今日未见明确的 Bug、崩溃或回归报告，也无对应 fix PR。** 唯一新增 Issue 被标记为功能增强；其中提到修改配置或升级后的任务验证场景，但现有摘要并未报告升级导致故障，不应将其归类为回归问题。由于缺少测试、运行及其他历史问题数据，今日稳定性只能评价为“未出现新增故障信号”。  
  链接：[Issue #6829](https://github.com/HKUDS/nanobot/issues/6829) · [Issues](https://github.com/HKUDS/nanobot/issues)

## 5. 功能请求与路线图信号

| 需求 | 用户价值 | 当前进度 | 下一版本判断 |
|---|---|---|---|
| 将 cron 手动执行能力暴露给 agent 工具 | 便于验证复杂周期任务，减少等待下一次调度才能检查效果的成本 | 新建 Issue；暂无评论，提供的数据中无关联 PR | **无法判断是否会纳入下一版本**，尚缺维护者确认与实现证据 |

**路线图信号：** 这项反馈提示，定时任务的可操作性与验证体验可能值得关注。若维护者推进实现，建议先明确手动执行是否影响下一次调度、如何处理重复执行，以及执行结果如何反馈；这些是评估建议，并非已确认的开发计划。  
链接：[Issue #6829](https://github.com/HKUDS/nanobot/issues/6829)

## 6. 用户反馈摘要

今日没有 Issue 评论可供提炼；以下仅来自作者提交的正文摘要：

- **真实场景：** 以 NanoBot 运行约二十多个跨聊天的周期任务，包括日报、提醒，以及读取表格、计算和格式化发送等多步骤流程。
- **主要痛点：** 修改任务内容、时间或升级后，需要更便捷地主动验证任务执行效果。
- **反馈边界：** 该案例说明至少有用户在较复杂的个人助手场景中持续使用 NanoBot，但没有明确的满意度评价，也不能据单个案例推断整体用户口碑。

链接：[Issue #6829](https://github.com/HKUDS/nanobot/issues/6829)

## 7. 待处理积压

- **无法识别长期未响应的重要积压。** 本次仅提供过去 24 小时的数据，唯一 Issue 也创建于当日，不能将其认定为长期未响应事项。建议维护者首先对 #6829 做需求分流，确认现有能力能否覆盖该场景，以及是否需要新增 agent 工具接口。  
  链接：[Issue #6829](https://github.com/HKUDS/nanobot/issues/6829)

---

**健康度结论：** 今日呈现出“低活动量、无可见交付、新增一项具体使用需求”的状态。需求场景清晰，但尚未进入可确认的实现阶段；后续最值得观察的是维护者响应及关联 PR 的出现，而非据单日数据判断项目活跃度正在下降。  
链接：[项目仓库](https://github.com/HKUDS/nanobot) · [Issue #6829](https://github.com/HKUDS/nanobot/issues/6829)

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-11-29**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

## 1. 今日速览

过去 24 小时共更新 **7 条 Issue、13 条 PR**，其中 12 条 PR 仍开放、1 条 PR 已关闭，未发布新版本。开发活动集中在备份可靠性、工具执行边界、多 Profile 配置一致性，以及 Desktop/Gateway 使用体验，整体呈现**活跃的稳定性修补态势**。值得优先关注的是 MCP 工具过滤未生效的报告，以及 Shell Hook 停止指令被忽略的待修复问题，二者均涉及工具执行控制。社区讨论量仍较低：Issue 评论合计仅 2 条、点赞均为 0，PR 评论数据缺失，尚不足以判断广泛共识；同时，唯一关闭的 PR 未提供合并标记，不能据此认定修复已进入主线。

## 2. 项目进展

### 已关闭：平台插件热启用状态提示修正

- **[PR #161354](https://github.com/NousResearch/hermes-agent/pull/161354)**：针对 Docker/Desktop 启动时，平台插件后台安装完成后已被运行中的 Gateway 启用、提示却仍称需“下次启动”的问题，拟修正状态说明。
- **价值**：减少用户因提示与实际状态不一致而重复重启或排查配置。
- **状态边界**：数据仅标注 `CLOSED`，未确认是否合并，因而不能将其计为已交付修复。

### 待合并：稳定性与可观测性改进构成主要进展

- **工具调用错误反馈**：[PR #161359](https://github.com/NousResearch/hermes-agent/pull/161359) 拟明确提示模型参数中的 JSON 语法错误，避免将其误报为参数结构问题，帮助智能体更准确地纠错。
- **MCP 运行状态可视化**：[PR #161351](https://github.com/NousResearch/hermes-agent/pull/161351) 将 `hermes mcp list` 的配置状态与 Gateway 实际状态分开显示，避免失败服务仍呈现绿色“enabled”。
- **Hosted Rooms 性能**：[PR #161353](https://github.com/NousResearch/hermes-agent/pull/161353) 拟按文件身份缓存数据库 schema 就绪状态，减少房间读取中的重复检查。
- **Linux Desktop 视觉体验**：[PR #161370](https://github.com/NousResearch/hermes-agent/pull/161370) 针对透明模式连带降低文字不透明度的问题调整窗口背景方案。

**整体判断**：今日形成了较丰富的修复候选，但尚无可确认的合并成果或版本发布，推进主要体现在待评审代码，而非已交付能力。

## 3. 社区热点

现有数据无法支持“高热度讨论”的判断。以下两条 Issue 各有 **1 条评论**，是本批 Issue 中讨论相对最多的条目；其余 Issue 均无评论，所有条目点赞均为 0。

| 议题 | 讨论信号 | 背后的用户诉求 |
|---|---:|---|
| [#161360：真实浏览器 Profile 的默认浏览器识别](https://github.com/NousResearch/hermes-agent/issues/161360) | 1 条评论 | 希望通过探测而非硬编码名单识别 Chromium 系浏览器，保留已有登录态，避免退回全新、未登录会话。 |
| [#161352：Cron 内无法使用调度工具](https://github.com/NousResearch/hermes-agent/issues/161352) | 1 条评论 | 用户期望 `cron.allow_agent_scheduling: true` 能真正授权定时任务中的智能体使用 `cronjob_manage`，使配置与实际能力一致。 |

PR 评论字段为 `undefined`，不等于零评论，因此不对 PR 讨论热度排序。

## 4. Bug 与稳定性

以下按潜在影响排序，**不替代仓库原有优先级标签**。所有开放 PR 均应视为待验证、待合并方案。

### 高关注：执行权限与安全控制

1. **MCP 工具白名单/黑名单未实际执行**  
   [Issue #161356](https://github.com/NousResearch/hermes-agent/issues/161356)（原标签 P3，报告版本 0.23.1）称，`tools.include` / `tools.exclude` 虽被接受、保存并显示为已选择，范围外工具仍可被搜索和调用。这会造成配置层限制与真实执行能力不一致。  
   **Fix 状态：本批数据未见对应修复 PR。** 不应将 [PR #161351](https://github.com/NousResearch/hermes-agent/pull/161351) 的状态展示改进误认为过滤问题的修复。

2. **Shell Hook 的停止指令被忽略**  
   [PR #161362](https://github.com/NousResearch/hermes-agent/pull/161362)（P3）指出，兼容 Claude Code 风格的 Hook 返回 `{"continue": false}` 时，原逻辑仍可能继续执行工具调用。  
   **Fix 状态：已有开放 PR**，拟让停止指令真正阻断执行，建议优先审查与回归验证。

### 较高关注：备份失败与核心流程阻塞

3. **Docker Desktop 共享目录中的备份失败**  
   [Issue #161358](https://github.com/NousResearch/hermes-agent/issues/161358)（P2，0.23.2）报告，嵌套 staging 回收可能删除正在生成的归档，最终出现 `archive.partial` 不存在错误。  
   **Fix 状态：已有开放 [PR #161361](https://github.com/NousResearch/hermes-agent/pull/161361)**。当前证据指向备份产物生成失败，不应扩大解读为源数据丢失。

4. **前台终端在 Shell 启动前挂起**  
   [PR #161368](https://github.com/NousResearch/hermes-agent/pull/161368)（P2）拟修复恢复 secret 声明时同步写入管道的阻塞：不能假定所有 POSIX 管道都能容纳不超过 4096 字节的未读取数据。  
   **Fix 状态：开放 PR。**

5. **Cron 调度授权配置不生效**  
   [Issue #161352](https://github.com/NousResearch/hermes-agent/issues/161352)（P2，0.23.1）报告，两次一次性 Cron 测试均无法访问 `cronjob_manage`。  
   **Fix 状态：本批数据未见对应 PR。**

### 中等关注：配置一致性、兼容性与资源问题

| 问题 | 影响 | Fix 状态 |
|---|---|---|
| [Windows Profile 锁持有过久，#161369](https://github.com/NousResearch/hermes-agent/issues/161369) | 加载插件目录时持有共享 Profile 锁；报告中健康检查仍快速返回，提示服务存活不代表相关操作可用。 | 未见对应 PR |
| [会话恢复使用错误 Profile 的消息上限，#161367](https://github.com/NousResearch/hermes-agent/pull/161367) | 共享 Desktop 后端可能错误应用启动 Profile 的限制。 | 开放修复 PR |
| [Kimi 风格上下文超限错误解析不足，#161364](https://github.com/NousResearch/hermes-agent/pull/161364) | 无法提取真实上下文窗口大小，影响溢出恢复。 | 开放修复 PR |
| [包管理环境识别边界问题，#161357](https://github.com/NousResearch/hermes-agent/pull/161357) | 涉及 launcher 命名目录、解释器环境选择与包保留。 | 开放修复 PR |
| [调试技能示例未展开 `~`，#161363](https://github.com/NousResearch/hermes-agent/pull/161363) | Node 文件写入示例可能因路径解析出现 `ENOENT`。 | 开放修复 PR |
| [外链插件更新/移除提示误导，#161365](https://github.com/NousResearch/hermes-agent/pull/161365) | Dashboard 将外部 checkout 链接误报为插件缺失。 | 开放修复 PR |
| [浏览器崩溃后的 core dump 堆积，#161366](https://github.com/NousResearch/hermes-agent/issues/161366) | 报告称容器任务数限制引发浏览器崩溃，323 个转储文件占用 7.4 GiB。 | 未见对应 PR；清理需求不等于崩溃根因修复 |

## 5. 功能请求与路线图信号

- **更开放的真实浏览器 Profile 支持**  
  [Issue #161360](https://github.com/NousResearch/hermes-agent/issues/161360) 请求动态探测默认浏览器，而非依赖支持名单。信号是用户正在将 Hermes 接入个人已有的浏览器工作流，而不只是使用隔离会话。**暂无对应 PR，不能判断版本安排。**

- **可选的 Linux core dump 清理目录**  
  [Issue #161366](https://github.com/NousResearch/hermes-agent/issues/161366) 希望 `disk-cleanup` 支持清理显式授权目录中的过期转储文件，体现长期运行容器对磁盘治理的需求。**暂无对应 PR。**

- **默认插件独立退出机制与安装告知**  
  [Issue #161355](https://github.com/NousResearch/hermes-agent/issues/161355) 希望用户能独立关闭默认插件安装，并明确知道安装了什么。与之相关的 [PR #161354](https://github.com/NousResearch/hermes-agent/pull/161354) 仅处理启用状态提示，**并未证明已覆盖退出机制或安装清单通知**。

**下一版本判断**：已有代码的备份、Hook、终端及 MCP 状态展示修复，比尚无实现的新功能更具近期落地条件；但数据未提供里程碑、合并结果或发布计划，不能承诺进入下一版本。

## 6. 用户反馈摘要

**资料边界：未提供评论正文，以下来自 Issue 描述，不是对评论内容的转述。**

- **“配置显示已生效，实际却没有”是突出痛点。** Cron 授权与 MCP 工具过滤均出现配置和运行行为不一致，削弱用户对自动化边界的信任。见 [#161352](https://github.com/NousResearch/hermes-agent/issues/161352)、[#161356](https://github.com/NousResearch/hermes-agent/issues/161356)。
- **真实使用环境暴露跨平台边界。** Docker Desktop 共享文件系统、Windows Desktop/Gateway、Linux 容器并行浏览器都出现问题，说明测试需要覆盖本地文件系统以外的部署组合。见 [#161358](https://github.com/NousResearch/hermes-agent/issues/161358)、[#161369](https://github.com/NousResearch/hermes-agent/issues/161369)、[#161366](https://github.com/NousResearch/hermes-agent/issues/161366)。
- **用户希望保留控制权与既有工作流。** 默认插件安装的可见性、退出选项，以及真实浏览器登录态兼容，是两类明确诉求。见 [#161355](https://github.com/NousResearch/hermes-agent/issues/161355)、[#161360](https://github.com/NousResearch/hermes-agent/issues/161360)。

本批材料以故障和需求报告为主，**没有足够证据评价用户满意度或整体口碑变化**。

## 7. 待处理积压与维护提醒

本批所有条目均于当天创建，**无法识别长期未响应的 Issue 或 PR**；PR 评论数据也不完整，不宜将其称为“无人处理”。建议优先追踪：

1. **确认 MCP 过滤边界并补充回归测试**：[Issue #161356](https://github.com/NousResearch/hermes-agent/issues/161356) 尚无对应修复，应优先核实工具发现与执行两个环节。
2. **评审已有安全与可靠性修复**：[Hook 停止指令 #161362](https://github.com/NousResearch/hermes-agent/pull/161362)、[备份 #161361](https://github.com/NousResearch/hermes-agent/pull/161361)、[终端阻塞 #161368](https://github.com/NousResearch/hermes-agent/pull/161368) 均直接影响可信执行或核心流程。
3. **为未配对修复的问题建立复现与责任归属**：[Cron 授权 #161352](https://github.com/NousResearch/hermes-agent/issues/161352)、[Windows Profile 锁 #161369](https://github.com/NousResearch/hermes-agent/issues/161369) 值得持续跟进。

**健康度结论：开发活跃、修复覆盖面较广，但交付状态仍待确认。当前最重要的是将安全边界与核心可靠性修复转化为经过验证、可明确追踪的主线成果。**

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报
**日期：2026-11-29**  
**项目：[nullclaw/nullclaw](https://github.com/nullclaw/nullclaw)**

## 1. 今日速览

过去 24 小时，NullClaw 有 **1 条 Issue 新开并更新、0 条 PR 更新、0 个新版本发布**，可见开发与社区活动处于低活跃水平。今日唯一新增事项是涉及子代理 Shell、命令风险检查和工作区限制的[安全相关 Bug 报告 #1096](https://github.com/nullclaw/nullclaw/issues/1096)。该 Issue 目前仍为 Open，评论和点赞均为 0，所给数据中未见修复 PR 或维护者回应。项目今日未体现可确认的功能交付进展，健康度观察重点是安全问题的验证、分级与响应；不能仅凭一天的数据判断长期维护状态。

## 2. 项目进展

- **无可确认的合并或关闭成果。** 过去 24 小时未记录 PR 更新，因此没有可据此归纳的功能推进或修复交付。今日变化主要是新增了一项安全风险反馈，而非代码层面的已完成进展。  
  链接：[PR 列表](https://github.com/nullclaw/nullclaw/pulls)

## 3. 社区热点

### 唯一活跃议题：配置的安全边界是否真正生效
**[#1096：子代理 Shell、命令门控与工作区限制问题](https://github.com/nullclaw/nullclaw/issues/1096)**  
作者：Android-Login-Analysis｜状态：Open｜评论：0｜👍：0

报告者称，`v2026.5.29` 中存在三类限制未按预期生效的情况，涉及子代理 Shell 沙箱、medium-risk 命令检查及 `workspace_only` 的覆盖范围。其核心诉求是：**安全配置应在不同代理执行路径和工具调用中保持一致，而不能仅在部分路径上生效。**

该 Issue 是今日唯一活跃条目，但尚未形成讨论热度。报告者还称，`SECURITY.md` 要求私下报告漏洞，而仓库未启用相应的私密漏洞报告功能，因此选择公开提交；这一流程问题值得维护者核查。

## 4. Bug 与稳定性

以下均来自同一份报告，**尚未见维护者确认**。由于提供的正文摘要不完整，以下为排查优先级建议，不等同于正式漏洞评级。

| 排查优先级 | 报告问题 | 潜在影响 | 状态与 Fix PR |
|---|---|---|---|
| 高 | 通过 `spawn` 启动的子代理执行 Shell 时跳过沙箱 | 若属实，子代理执行路径可能突破预期隔离边界 | Open；所给数据中未见 Fix PR。[#1096](https://github.com/nullclaw/nullclaw/issues/1096) |
| 高 | `workspace_only` 未覆盖 Shell 或 MCP 工具 | 若属实，启用工作区限制后，相关工具仍可能不受同等范围约束 | Open；所给数据中未见 Fix PR。[#1096](https://github.com/nullclaw/nullclaw/issues/1096) |
| 高 | medium-risk 命令门控只检查命令的第一个词 | 若属实，风险判断可能不足以覆盖完整命令语义 | Open；所给数据中未见 Fix PR。[#1096](https://github.com/nullclaw/nullclaw/issues/1096) |

**影响范围说明：**报告者将问题指向 `v2026.5.29`，并称其截至当日仍为最新版本；本次 Releases 数据未提供版本记录，无法独立核实版本状态及其他版本是否受影响。今日也未记录崩溃、性能退化或明确的回归报告。  
来源：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)

## 5. 功能请求与路线图信号

- **无独立的新功能请求，也无可关联的实现 PR。** 目前不能判断哪些变更会进入下一版本。今日反馈更接近已有安全能力的正确性修复，而不是新增功能。  
  链接：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)

- **潜在工程方向：统一执行路径的安全约束。** 若报告得到确认，后续工作可能需要检查主代理、子代理、Shell 与 MCP 工具是否一致落实沙箱和工作区限制，并补充相应测试。这是基于报告的分析，并非维护者已公布的路线图。  
  链接：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)

## 6. 用户反馈摘要

今日 Issue **没有评论**，无法从评论中提炼多位用户的体验或满意度；以下仅反映报告者的反馈：

- **安全预期落差：**报告者认为，已配置的限制未覆盖所有执行路径，影响其对自动化工具调用边界的信任。  
  链接：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)
- **涉及的使用场景：**通过 `spawn` 启动子代理，以及在启用安全限制时调用 Shell、MCP 工具；现有材料不足以判断部署规模或是否造成实际损失。  
  链接：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)
- **漏洞反馈渠道存在障碍：**报告者称文档要求与仓库可用的私密报告渠道不一致，增加了负责任披露的摩擦。  
  链接：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)

## 7. 待处理积压

- **无法识别长期积压。** 本次仅提供过去 24 小时的更新数据；唯一 Issue 于今日创建，不能将其归类为长期未响应事项。其当前 Open、0 评论状态，也不足以说明维护者响应迟缓。  
  链接：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)

- **建议优先跟进 #1096。** 维护者可先确认报告、核查受影响版本和安全边界，再明确修复或临时缓解方案；同时核对私密漏洞报告渠道与 `SECURITY.md` 是否一致。  
  链接：[#1096](https://github.com/nullclaw/nullclaw/issues/1096)

---

**综合判断：**今日呈现“低活动量、单项高优先级风险反馈”的状态。短期最值得观察的是 #1096 是否得到确认、是否出现修复 PR，以及维护者能否清晰说明影响范围与处置进度。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-11-29｜统计窗口：过去 24 小时**

> **数据口径说明**：本日报以提供的 GitHub 数据为准。项目标识为 [CoPaw](https://github.com/agentscope-ai/CoPaw)，但唯一 Issue 的来源标注为 **agentscope-ai/QwenPaw**，正文亦提及 QwenPaw Desktop；下文保留该来源，不据此推断项目更名或仓库迁移。

## 1. 今日速览

过去 24 小时共更新 **1 条 Issue**，无 PR 更新、无新版本发布，可见开发与社区活动处于低位。唯一新增问题是桌面端无法加载模型，涉及会话页面和设置页面，可能阻断受影响用户的核心使用流程。今日未观察到可确认的合并交付或修复进展，但单日数据不足以判断项目长期维护状态。当前最值得关注的是模型加载故障的复现范围与修复响应。  
**相关链接：**[项目仓库](https://github.com/agentscope-ai/CoPaw) · [问题 #8971](https://github.com/agentscope-ai/QwenPaw/issues/8971)

## 2. 项目进展

- **无可确认的代码交付进展。** 今日 PR 更新为 0，未提供已合并或关闭的重要 PR，因此无法确认有功能上线、缺陷修复或技术债清理落地。
- 今日可见变化主要是新增了一项模型加载故障反馈，而非已验证的产品改进。后续应关注是否出现复现说明、定位结果及关联修复 PR。

**跟踪入口：**[CoPaw Pull Requests](https://github.com/agentscope-ai/CoPaw/pulls) · [问题 #8971](https://github.com/agentscope-ai/QwenPaw/issues/8971)

## 3. 社区热点

### [#8971 — Failed fetch Models](https://github.com/agentscope-ai/QwenPaw/issues/8971)
- **状态：** Open
- **作者：** stepjacky
- **创建及更新日期：** 2026-11-29
- **互动：** 1 条评论、0 个 👍

这是今日唯一可见的讨论项，因此也是相对最活跃的话题，但互动规模不足以说明存在广泛社区共识。用户的核心诉求是恢复模型列表加载与选择能力：不仅新会话无模型可选，以前配置的模型也无法找到。该反馈更偏向**核心流程可用性与配置连续性**，而非新增功能需求。

## 4. Bug 与稳定性

| 优先级评估 | 问题与影响 | 当前状态 | Fix PR |
|---|---|---|---|
| **高：对受影响用户具有阻断性** | 用户报告 QwenPaw Desktop **2.3.0-post1** 无法加载模型；会话页、设置页均受影响，新会话无模型可选，既有配置模型不可见 | Open；仅有单个报告，影响范围与根因尚未确认 | 提供的数据中未见关联修复 PR |

**问题链接：**[#8971](https://github.com/agentscope-ai/QwenPaw/issues/8971)

**稳定性判断：**
- 该问题可能阻断模型选择及后续对话流程，值得优先排查。
- “既有模型不可见”**不等于配置已丢失**；现有信息无法区分接口请求失败、列表展示异常或其他原因。
- 虽然反馈提到以前配置的模型，但缺少升级前后对照，**暂不能确认为版本回归**。
- 建议维护者补充收集操作系统、升级路径、模型供应商配置、请求错误及应用日志，以缩小定位范围。

## 5. 功能请求与路线图信号

今日数据中**没有明确的新功能请求，也没有可用于判断下一版本范围的 PR**。模型加载问题体现出的直接需求是恢复已有能力，不宜将其描述为新功能路线图。若维护者确认问题，错误提示与诊断信息完善可作为后续改进方向，但目前没有纳入版本计划的证据。  
**需求来源：**[#8971](https://github.com/agentscope-ai/QwenPaw/issues/8971)

## 6. 用户反馈摘要

根据 [#8971 的问题正文](https://github.com/agentscope-ai/QwenPaw/issues/8971)，可提炼出以下使用痛点：

- **新会话受阻：** 创建会话后没有模型可选。
- **配置连续性受损：** 用户无法找到此前配置的模型，对已有配置能否继续使用产生疑问。
- **缺少可用替代入口：** 会话页与设置页均无法加载模型，切换入口未能解决问题。

该 Issue 虽有 **1 条评论**，但提供的数据未包含评论正文，因此不能确认其中是否已有维护者回应、临时解决方案或进一步诊断。当前也没有可供归纳的正向满意度反馈。

## 7. 待处理积压

现有数据仅包含当天新建的问题，**无法识别长期未响应的重要 Issue 或 PR，也无法评估整体积压规模与响应时效**。

当前可见待处理项为 [#8971](https://github.com/agentscope-ai/QwenPaw/issues/8971)。建议维护者优先确认其是否可复现、是否与特定环境或升级路径相关，并在确认后关联修复 PR。由于评论内容缺失，不应将该问题直接标记为“尚未响应”。

---

**项目健康度结论：** 今日呈现“**低活跃度、无可见代码交付、出现一项核心可用性风险**”的状态。最重要的后续信号是模型加载问题的影响范围、维护者响应及修复闭环；当前证据不足以判断其为普遍故障或项目长期维护退化。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-11-29**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **6 条 PR 更新，全部为当日新建且仍待合并**；没有 Issue 更新，也没有新版本发布。开发工作集中在安全加固与运行可靠性，涵盖紧急停止、工具权限、附件访问、敏感文件写入及 UI 安全边界。按所给标签统计，6 条 PR 中有 4 条为 L/XL 规模，说明提交活跃，但审查负担较高，且今日尚无合并成果。整体呈现“**修复提案密集、交付效果待验证**”的状态；评论数据缺失，无法据此评估社区讨论热度。  
相关记录：[今日 PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls?q=is%3Apr+created%3A2026-11-29)

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR。** 因此，下列进展均属于待审查的修复方案，不能视为主分支或已发布版本已经具备的能力。

| 方向 | 今日推进 | 状态与意义 |
|---|---|---|
| 紧急停止机制 | 将运行中的 daemon 设为紧急停止状态的权威管理方，推进关联任务 #9390 的第一阶段 | OPEN；目标是让紧急停止从状态文件记录走向实际执行约束。[PR #12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) |
| 运行时与工具策略 | 修正 delegate 的拒绝全部工具语义，加固 cron 策略、浏览文件访问和子智能体超时 | OPEN；重点降低权限配置失效与任务失控风险。[PR #12793](https://github.com/zeroclaw-labs/zeroclaw/pull/12793) |
| 多渠道安全 | Telegram/QQ 附件读取改用 capability-scoped 文件句柄，并约束 Slack `block_actions` 白名单 | OPEN；加强外部消息进入工具执行链路时的访问边界。[PR #12795](https://github.com/zeroclaw-labs/zeroclaw/pull/12795) |
| 配置、认证与审计 | 处理运行中代理环境变量修改、敏感文件权限、OTP 重放、审计降级及敏感度计算问题 | OPEN；修复面较广，需要跨配置与运行时回归验证。[PR #12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794) |
| UI 与日志可靠性 | 加固编辑器调用、剪贴板临时文件、Canvas CSP 和升级链接；清理日志裁剪/迁移遗留临时文件 | 均 OPEN；分别改善桌面/Web 安全与异常恢复能力。[PR #12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798)、[PR #12796](https://github.com/zeroclaw-labs/zeroclaw/pull/12796) |

**推进程度判断：** 今日主要完成了风险识别后的修复提交，尚未完成审查、合并与发布闭环。

## 3. 社区热点

所有 PR 的评论字段均为 `undefined`，👍 均为 0，**无法可靠选出“讨论最多”或“反应最热”的条目**。按影响范围而非社区热度，建议关注：

- **紧急停止是否真正生效。** PR 摘要指出，早期 `zeroclaw estop` 写入的状态文件没有被读取，后续 #12491 又因此禁止相关命令运行。本次尝试让 daemon 执行紧急停止，体现出自主运行系统对“可随时中断”的基础诉求。[PR #12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)
- **权限声明与实际行为是否一致。** delegate 对 `deny_all_tools: true` 和旧版 `__none__` 标记的处理，涉及“明确禁止”是否会被错误解释为“不限制”，是多智能体委派的重要安全边界。[PR #12793](https://github.com/zeroclaw-labs/zeroclaw/pull/12793)
- **个人助手的多入口安全。** 附件读取、Slack 交互、编辑器启动和浏览器侧策略同步加固，反映修复工作覆盖消息渠道、桌面工具与 Web 界面，而非局限于模型执行核心。[PR #12795](https://github.com/zeroclaw-labs/zeroclaw/pull/12795)、[PR #12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798)

## 4. Bug 与稳定性

以下为**依据 PR 标题与摘要做出的风险优先级判断**，不是官方漏洞评级；所给数据未包含完整触发条件、受影响版本或利用验证。今日没有新增 Bug Issue，相关问题均来自修复 PR 描述。

| 优先级 | 问题与潜在影响 | Fix 状态 |
|---|---|---|
| 高 | **紧急停止执行缺口**：历史实现仅写状态文件而无人读取，影响操作者对运行中代理的控制能力 | 已有 fix PR，待合并：[ #12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) |
| 高 | **工具拒绝策略可能失效**：拒绝全部工具的配置被解析为不受限；另包含 cron、浏览访问及子智能体超时加固 | 已有 fix PR，待合并：[ #12793](https://github.com/zeroclaw-labs/zeroclaw/pull/12793) |
| 高 | **编辑器 shell 注入风险**：拟移除 `sh -c`，改为直接 argv 执行；同时加固临时文件、CSP 与 URL | 已有 fix PR，待合并：[ #12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798) |
| 高 | **运行时、认证与敏感数据风险**：涉及多线程环境变量修改的未定义行为、0600 文件权限、OTP 重放及审计降级 | 已有 fix PR，待合并：[ #12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794) |
| 高 | **渠道访问边界不足**：附件读取与 Slack 交互白名单需要加强约束 | 已有 fix PR，待合并：[ #12795](https://github.com/zeroclaw-labs/zeroclaw/pull/12795) |
| 中 | **日志临时文件残留**：裁剪或旧日志迁移中断后可能留下孤立文件，拟在 writer 启动时清理 | 已有 fix PR，待合并：[ #12796](https://github.com/zeroclaw-labs/zeroclaw/pull/12796) |

当前数据没有提供崩溃次数、故障率或受影响用户规模，不能量化这些问题的实际发生频率。

## 5. 功能请求与路线图信号

今日无新 Issue，**没有可直接确认的用户新功能请求**。从待合并 PR 可观察到以下近期方向，但不能确认其进入下一版本：

- **安全可控的长期运行代理。** 紧急停止明确标为 #9390 的“第一阶段”，表明该方向可能仍需后续工作；本次不应被视为完整方案落地。[PR #12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)
- **更严格的委派与定时任务约束。** 工具拒绝策略、cron 策略及子智能体超时一起修复，显示近期更偏向收紧执行边界，而非扩展代理权限。[PR #12793](https://github.com/zeroclaw-labs/zeroclaw/pull/12793)
- **统一文件访问安全方式。** 浏览能力与渠道附件均采用 capability-scoped 句柄，体现出减少对路径字符串校验依赖的共同方向。[PR #12793](https://github.com/zeroclaw-labs/zeroclaw/pull/12793)、[PR #12795](https://github.com/zeroclaw-labs/zeroclaw/pull/12795)

## 6. 用户反馈摘要

**今日没有可供提炼的 Issue 评论，无法判断真实用户满意度或引用直接反馈。** 从修复内容只能识别以下潜在使用场景，不能将其当作已验证的用户投诉：

- **无人值守与定时运行：** 需要可靠的停止入口、权限约束和执行超时，避免任务持续运行或超出授权。[PR #12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)、[PR #12793](https://github.com/zeroclaw-labs/zeroclaw/pull/12793)
- **聊天渠道驱动的个人助手：** 接收 Telegram/QQ 附件、处理 Slack 交互时，需要严格区分可信工作区与外部输入。[PR #12795](https://github.com/zeroclaw-labs/zeroclaw/pull/12795)
- **本地编辑与跨平台使用：** 编辑器命令解析需兼顾安全和兼容性，包括保留带空格的 Windows 路径。[PR #12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798)

## 7. 待处理积压

所给数据仅覆盖过去 24 小时，且 6 条 PR 均为当日创建，**无法识别长期未响应的 Issue 或 PR，也不能将这些新提交认定为陈旧积压**。维护者可优先关注以下审查队列：

1. **优先验证紧急停止与工具拒绝策略。** 两者直接涉及操作者控制权和权限边界，应重点验证拒绝路径及异常状态下的行为。[PR #12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)、[PR #12793](https://github.com/zeroclaw-labs/zeroclaw/pull/12793)
2. **对跨域安全修复逐项验收。** #12794 同时涉及配置、运行时、认证和审计，不宜仅凭整体 CI 结果判断全部风险已经消除。[PR #12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794)
3. **关注大体量修复的审查吞吐。** 两条 XL PR 分别覆盖紧急停止和日志恢复，需要充分验证，也可能形成短期评审压力。[PR #12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)、[PR #12796](https://github.com/zeroclaw-labs/zeroclaw/pull/12796)

**健康度结论：** 今日安全维护投入明显，修复覆盖面较广；但所有成果仍停留在待合并阶段。下一观察重点应是高优先级修复能否完成有效审查、回归测试与发布，而不只是 PR 数量增长。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*