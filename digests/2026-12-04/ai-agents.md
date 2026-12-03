# OpenClaw 生态日报 2026-12-04

> Issues: 10 | PRs: 41 | 覆盖项目: 13 个 | 生成时间: 2026-12-03 22:17 UTC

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
**日期：2026-12-04｜统计窗口：过去 24 小时**

> 数据口径：本报基于提供的 10 条 Issue 和 30 条 PR 明细；PR 更新总量为 41 条，另有 11 条未展示。PR 明细仅标注 `OPEN/CLOSED`，不含合并标记，因此下文不会将“关闭”直接视为“已合并”。评论正文未提供，用户反馈依据 Issue 描述归纳。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **10 条 Issue 更新、41 条 PR 更新**，开发与维护活动密集，工作重点明显偏向稳定性修复，而非大型新功能。Issue 全部仍处于开放状态，PR 中有 **30 条待合并、11 条已合并或关闭**，说明修复供给活跃，但评审与验证压力仍然存在。当前最值得关注的是两个 P1 问题：更新安装流程存在依赖处理风险，以及升级后共享状态 worker 的策略拒绝在重启后仍持续出现（[#211658](https://github.com/openclaw/openclaw/issues/211658)、[#211777](https://github.com/openclaw/openclaw/issues/211777)）。本次 Release 数据未检出新版本；不过发布收尾 PR 称 `2026.12.2` 已发布，二者口径不一致，应进一步核验，不能据此认定当天有新版本发布（[#211761](https://github.com/openclaw/openclaw/pull/211761)）。

## 2. 项目进展

### 已关闭的重要 PR：修复方向明确，合并落地仍需核实

| 方向 | 重要变更及用户价值 | 状态 |
|---|---|---|
| 会话搜索 | 修复 PostgreSQL 会话搜索在大量重复词后漏掉特定短语的问题，提高历史记录检索可靠性。[#211754](https://github.com/openclaw/openclaw/pull/211754) | CLOSED，合并未知 |
| Signal 审批 | 修复通过 `signal-cli-rest-api 0.101` 发送审批提示时丢失消息 ID、导致表情回应无法匹配审批的问题。[#211767](https://github.com/openclaw/openclaw/pull/211767) | CLOSED，合并未知 |
| 工具诊断 | Code Mode 拒绝工具输入时，在警告中明确指出具体工具，改善无人值守任务的排障体验。[#211763](https://github.com/openclaw/openclaw/pull/211763) | CLOSED，合并未知 |
| 模型默认配置 | 为 GLM 5.2 reasoning 使用模型 profile，推进默认配置来源统一；摘要说明通常默认仍为关闭。[#211774](https://github.com/openclaw/openclaw/pull/211774) | CLOSED，合并未知 |
| 语音服务选择 | 针对所选 TTS 服务拒绝请求后，静默切换到用户未配置提供商的问题提交修复。[#211750](https://github.com/openclaw/openclaw/pull/211750) | CLOSED，合并未知 |
| CI 与回归保障 | 更新 Knowledge 文件系统审计规则，并修正两小时任务下的重试隔离测试。[#211766](https://github.com/openclaw/openclaw/pull/211766)、[#211759](https://github.com/openclaw/openclaw/pull/211759) | CLOSED，合并未知 |

**进展判断：** 今日可见成果以搜索准确性、审批链路、诊断信息和测试维护为主，属于面向实际使用问题的渐进式加固。由于缺少合并信息，不能将这些关闭记录全部计为已交付能力，也无法精确计算当天落地修复数。

## 3. 社区热点

### 评论数领先：升级失败与自动化阻塞处理

- **升级失败：3 条评论，并列最高。** 用户报告在 macOS ARM64、Node `26.14.0`、OpenClaw `2026.12.1` 环境中更新失败，目前标注需要补充信息。背后诉求是更新流程的可靠性，以及失败原因能够被明确诊断。[Issue #211234](https://github.com/openclaw/openclaw/issues/211234)
- **自动化阻塞无法人工解除：3 条评论，并列最高。** 任务记录 `blocked` 或 `needs_attention` 后，操作员缺少 Gateway 侧解除入口。核心诉求是让人工介入成为自动化闭环的一部分，而非只能等待后续运行改变状态。对应 PR 已开放，但涉及安全审查和产品决策。[Issue #211410](https://github.com/openclaw/openclaw/issues/211410)、[PR #211769](https://github.com/openclaw/openclaw/pull/211769)

### 其他集中关注方向

- **记忆检索与索引并行运行。** 已索引内容的搜索会被新会话索引拖到超时，直接影响长期助手的历史信息调用能力；已有修复 PR。[Issue #211757](https://github.com/openclaw/openclaw/issues/211757)、[PR #211775](https://github.com/openclaw/openclaw/pull/211775)
- **本地模型的可解释性与成本透明度。** 本地 OOM 的重试、reasoning-only 输出的解释，以及 llama.cpp token 用量恢复，反映本地部署用户更需要准确错误与资源反馈。[Issue #211670](https://github.com/openclaw/openclaw/issues/211670)、[PR #211765](https://github.com/openclaw/openclaw/pull/211765)、[PR #211768](https://github.com/openclaw/openclaw/pull/211768)

**热度限制：** 所有已展示条目的 👍 均为 0，PR 评论数均为 `undefined`，无法建立可靠的 PR 讨论热度榜；上述热点不代表大规模社区共识。

## 4. Bug 与稳定性

按现有优先级标签排序；无优先级的问题单列，避免擅自提升严重等级。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **P1** | **升级后共享状态操作持续失败。** 从 `2026.12.1` 升至 `2026.12.2` 后出现 worker policy 拒绝，干净重启一次仍未恢复，影响后台共享状态操作。[#211777](https://github.com/openclaw/openclaw/issues/211777) | 未见；待维护者审查 |
| **P1** | **npm 更新安装流程风险。** 在解包后的发布目录内执行安装，可能改变 bundled 依赖，造成更新成功但本地 Gateway 发现失效。[#211658](https://github.com/openclaw/openclaw/issues/211658) | 已有开放 PR [#211760](https://github.com/openclaw/openclaw/pull/211760)，仍需现场验证 |
| **P2** | **记忆搜索超时。** 新会话索引期间，已索引结果也可能无法及时返回。[#211757](https://github.com/openclaw/openclaw/issues/211757) | 已有开放 PR [#211775](https://github.com/openclaw/openclaw/pull/211775) |
| **P2** | **自动化注意状态无法人工解除。** 影响运营人员处置阻塞任务。[#211410](https://github.com/openclaw/openclaw/issues/211410) | 已有开放 PR [#211769](https://github.com/openclaw/openclaw/pull/211769)，待作者处理并需安全审查 |
| **P2** | **本地模型 OOM 被反复重试。** HTTP 500 后持续约一分钟，最终只给出泛化服务异常提示。[#211670](https://github.com/openclaw/openclaw/issues/211670) | 展示数据中未见对应 PR |
| **P2** | **更新失败。** 已给出平台与运行时信息，但具体根因尚需补充。[#211234](https://github.com/openclaw/openclaw/issues/211234) | 未见直接对应 PR |
| **P2** | **图片完成回调的沙箱路径/归属检查异常。** 图片生成成功但完成阶段报工作区 owner changed；摘要说明原始图片仍可获取。[#211749](https://github.com/openclaw/openclaw/issues/211749) | 展示数据中未见对应 PR |
| 未标注 | **本地 embedding 失败却返回成功。** `memory index` 显示“0 files indexed”并以退出码 0 结束，可能让脚本误判索引成功。[#211782](https://github.com/openclaw/openclaw/issues/211782) | 展示数据中未见对应 PR |
| 未标注 | **隔离 cron 的 exec 完成唤醒使用错误模型。** 可能偏离任务指定模型，引入冷缓存及额外成本。[#211778](https://github.com/openclaw/openclaw/issues/211778) | 未见；仍需环境信息 |

**稳定性判断：** 当前主要风险集中在升级链路、状态一致性、错误报告与后台自动化行为。数据中未显示广泛崩溃或明确数据丢失事件，但“失败被报告为成功”和“重启后仍无法恢复”值得优先处理。

## 5. 功能请求与路线图信号

- **补齐 MiniMax-M4 模型目录。** 用户希望直接在模型选择器中使用官方已列出的型号，避免手填 ID。Issue 标记已有开放关联 PR，但本次未展示该 PR 明细；属于明确的模型兼容性需求，是否进入下一版仍待确认。[Issue #211747](https://github.com/openclaw/openclaw/issues/211747)
- **增加人工解除自动化阻塞的能力。** 已有完整实现方向，但 PR 为 XL，且涉及权限、安全审查和产品决策，短期落地不确定性高于小型修复。[PR #211769](https://github.com/openclaw/openclaw/pull/211769)
- **统一本地模型用量统计。** 两个开放 PR 均围绕 llama.cpp timings 恢复 token 计数，说明该兼容性需求已有具体实现，但需要先明确两者关系，避免重复合入。[PR #211764](https://github.com/openclaw/openclaw/pull/211764)、[PR #211768](https://github.com/openclaw/openclaw/pull/211768)
- **让模型默认配置贯穿目录发布链路。** 开放 PR 补齐 profile 默认值到发布目录的投影，是模型配置体系一致化的基础工作。[PR #211758](https://github.com/openclaw/openclaw/pull/211758)
- **完善实时语音与会议能力。** Google Meet 音频格式修复已具备实现；Gemini Live 重复 consult 去重仍标记需要证明，成熟度不同。[PR #211771](https://github.com/openclaw/openclaw/pull/211771)、[PR #211070](https://github.com/openclaw/openclaw/pull/211070)

以上均为代码与需求信号，**不是下一版本的发布承诺**。

## 6. 用户反馈摘要

由于未提供评论正文，以下仅归纳报告者描述的痛点，不推断评论区态度或满意度。

- **“失败需要如实告知。”** 索引失败却退出成功、本地 OOM 只显示通用故障，都会误导人工排障或自动化判断。[#211782](https://github.com/openclaw/openclaw/issues/211782)、[#211670](https://github.com/openclaw/openclaw/issues/211670)
- **“后台工作不应阻塞前台已有能力。”** 用户希望新增索引期间仍能搜索已有记忆，体现持续运行型个人助手对读写并发的要求。[#211757](https://github.com/openclaw/openclaw/issues/211757)
- **“自动化需要可控的人工接管。”** 阻塞状态缺少解除入口，导致操作员无法清理已处理的告警。[#211410](https://github.com/openclaw/openclaw/issues/211410)
- **“模型选择应在完整任务生命周期内保持一致。”** cron 后续唤醒切换模型，会影响成本预测与执行可复现性。[#211778](https://github.com/openclaw/openclaw/issues/211778)
- **“更新成功应意味着服务仍可用。”** 更新失败、服务发现回归与共享状态故障共同凸显升级后的健康验证需求。[#211234](https://github.com/openclaw/openclaw/issues/211234)、[#211658](https://github.com/openclaw/openclaw/issues/211658)、[#211777](https://github.com/openclaw/openclaw/issues/211777)

## 7. 待处理积压

**本次数据不足以识别“长期未响应”积压。** 展示记录基本创建于 12 月 3 日，最早的 PR 创建于 12 月 2 日，不能将其定义为长期滞留。建议优先管理以下近期队列：

1. **P1 缺少修复方案：** 尽快核实共享状态 worker 拒绝的复现条件、影响范围及恢复路径。[#211777](https://github.com/openclaw/openclaw/issues/211777)
2. **P1 等待真实环境验证：** 为更新器修复补齐升级前后依赖、本地发现能力的验证证据。[#211658](https://github.com/openclaw/openclaw/issues/211658)、[#211760](https://github.com/openclaw/openclaw/pull/211760)
3. **安全敏感改动等待处理：** 自动化阻塞解除、成员角色一致性、访客移动会话均涉及共享状态或权限边界，需明确责任人与评审顺序。[#211769](https://github.com/openclaw/openclaw/pull/211769)、[#211756](https://github.com/openclaw/openclaw/pull/211756)、[#211669](https://github.com/openclaw/openclaw/pull/211669)
4. **疑似重复方案需要收敛：** llama.cpp 用量统计与 LM Studio 错误模型列表分别存在两条高度相似的开放 PR，建议确认分工、替代或关闭关系。[#211764](https://github.com/openclaw/openclaw/pull/211764)、[#211768](https://github.com/openclaw/openclaw/pull/211768)、[#211755](https://github.com/openclaw/openclaw/pull/211755)、[#211780](https://github.com/openclaw/openclaw/pull/211780)

---

**综合结论：** OpenClaw 今日呈现“修复活跃、交付状态待确认、升级可靠性承压”的维护态势。最优先事项应是关闭 P1 升级风险、纠正误导性的成功/失败反馈，并推动安全敏感及重复修复 PR 的评审收敛。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-04｜观察窗口：过去 24 小时**

> **口径说明：**以下基于所提供摘要，Issue、PR 数均指窗口内更新条目，不代表新增数量或仓库总量；PR 关闭不等于合并。“无活动”仅反映本次采集窗口，不能据此判断项目停滞。技术定位限于本期可见证据，不推断未提供的架构、性能或社区规模。

## 1. 生态全景

本期覆盖的 **13 个项目中，3 个有可见活动**，合计 **19 条 Issue、59 条 PR 更新**，活动主要集中于 OpenClaw 和 Hermes Agent。整体重心不是新增通用 Agent 功能，而是补强持续运行所需的可靠性，包括升级、记忆、会话恢复、后台任务和模型适配。ZeroClaw 的工作进一步表明，模型接入需求正在从“能返回文本”转向“完整保留推理、结构化输出及工具续接语义”。本窗口没有可确认的新版本发布，且关闭 PR 缺少合并证据，因此应区分**开发活跃度、修复完成度与实际交付能力**。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 窗口内健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | **10** | **41** | 未检出新版本；存在 `2026.12.2` 已发布的 PR 描述，待核验 | **高活跃、稳定性承压**：存在两个 P1；修复供给活跃，合并与验证状态不足 |
| **Hermes Agent** | **9** | **16** | 无新版本 | **持续活跃、质量巩固**：会话、浏览器、记忆问题集中；7 条关闭 PR 中 5 条为格式化 |
| **ZeroClaw** | **0** | **2** | 无新版本 | **低量、聚焦开发**：两项 Provider 改动均待合并，缺少交付与评审证据 |
| NanoBot | 0 | 0 | 未报告 | 无活动，无法据此评价长期健康度 |
| PicoClaw | 0 | 0 | 未报告 | 同上 |
| NanoClaw | 0 | 0 | 未报告 | 同上 |
| NullClaw | 0 | 0 | 未报告 | 同上 |
| IronClaw | 0 | 0 | 未报告 | 同上 |
| LobsterAI | 0 | 0 | 未报告 | 同上 |
| TinyClaw | 0 | 0 | 未报告 | 同上 |
| Moltis | 0 | 0 | 未报告 | 同上 |
| CoPaw | 0 | 0 | 未报告 | 同上 |
| ZeptoClaw | 0 | 0 | 未报告 | 同上 |
| **合计** | **19** | **59** | **无可确认的新版本发布** | 活跃度集中，但不足以形成长期健康度排名 |

**解读：**OpenClaw 占本期 PR 更新量约 **69.5%**，是主要工程活动中心；但其仅展示了 30 条 PR 明细，另外 11 条不可逐项分析。不同项目的采样完整度、自动化 PR 比例也不同，数量不能直接等同于有效产出。

## 3. OpenClaw 在生态中的定位

### 优势：面向持续运行助手的工程覆盖更广

本期 OpenClaw 同时涉及升级安装、Gateway、共享状态 worker、记忆搜索、Cron、消息审批、本地模型、语音和会议链路。相较其他活跃项目，**可见维护面更广，更突出长期运行与运维治理需求**。

具体优势体现在：

- **问题与修复关联较明确：**更新器、记忆搜索、人工解除自动化阻塞均已有开放修复 PR。
- **关注运行可控性：**不仅处理任务执行，还处理失败诊断、人工介入、权限边界和资源反馈。
- **部署兼容范围广：**本期涉及本地模型、不同模型提供方、消息渠道及实时音频，体现集成层面的工程投入。

这些是覆盖广度与响应能力的信号，**并不证明稳定性领先**。两个 P1 升级相关问题说明，复杂集成也带来了更大的回归面。

### 技术路线差异

| 对比对象 | OpenClaw 本期侧重 | 对方本期侧重 |
|---|---|---|
| **Hermes Agent** | Gateway 与后台任务治理、升级可靠性、共享状态与权限 | 多轮会话连续性、浏览器状态、记忆归因，以及插件扩展 |
| **ZeroClaw** | 助手完整运行链路与用户可操作性 | Provider 层响应保真、共享解码与工具续接一致性 |

三者并非互斥路线，而是在不同层面补齐可靠性：OpenClaw 偏**运行治理层**，Hermes 偏**交互与上下文层**，ZeroClaw 偏**模型协议适配层**。

### 社区规模：只能比较当日活动，不能比较用户基数

OpenClaw 的当日 PR 更新量约为 Hermes 的 **2.6 倍**，但 Issue 更新量接近，为 **10 对 9**。这说明其本窗口工程活动更密集，不能据此认定用户或贡献者规模同比更大。

现有数据缺少活跃贡献者数、独立报告者数、下载量及长期趋势；点赞、评论也不足以支持“大规模社区共识”的判断。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **会话与任务连续性** | OpenClaw、Hermes Agent、ZeroClaw | OpenClaw 需保持 Cron 唤醒模型一致；Hermes 需避免线程恢复遗漏消息、模型切换破坏历史；ZeroClaw 需保留工具调用续接字段 |
| **记忆可信度** | OpenClaw、Hermes Agent | OpenClaw 关注搜索与索引并行、索引失败准确反馈；Hermes 关注自动任务输出不能被记为用户发言 |
| **模型协议完整性** | 三个活跃项目 | OpenClaw 关注模型默认配置、reasoning-only 输出及用量统计；Hermes 关注 thinking 历史回放兼容；ZeroClaw 关注 reasoning、结构化输出和扩展字段保留 |
| **失败语义与可观测性** | OpenClaw、Hermes Agent；ZeroClaw 有相关工程信号 | 前两者出现“失败却返回成功”“操作未生效但正常返回”；ZeroClaw 则从响应字段保留层面减少信息损失 |
| **人工与自动化协作** | OpenClaw、Hermes Agent | OpenClaw 需要人工解除阻塞；Hermes 需要在等待用户澄清期间保留浏览器现场 |
| **本地与多后端支持** | OpenClaw、ZeroClaw；Hermes 有相关边界场景 | OpenClaw 处理 OOM、token 用量和配置一致性；ZeroClaw 统一 Ollama/Hailo-Ollama 解码；Hermes 处理复杂桌面部署兼容 |

**共同主线：**用户开始要求 Agent 在中断、等待、切换、恢复和失败之后仍保持状态与语义一致，而不只是完成一次演示任务。

## 5. 差异化定位分析

以下为**本期工作所映射的定位**，不是对项目完整产品能力的定论。

| 维度 | OpenClaw | Hermes Agent | ZeroClaw |
|---|---|---|---|
| **功能侧重** | 后台自动化、记忆、渠道交互与运行治理 | 多轮会话、浏览器任务、记忆来源和插件接入 | 模型响应解码、结构化输出、工具续接 |
| **需求映射的目标用户** | 运行常驻助手、需要升级与运维控制的自托管用户或团队 | 依赖长会话、网页操作和插件工作流的用户 | 使用多模型后端、重视协议一致性的开发者 |
| **可见架构着力点** | Gateway、worker、共享状态、Cron、模型 profile | 会话历史、压缩工作池、浏览器生命周期、插件目录 | Provider 适配、共享无状态解码器、统一响应投影 |
| **主要复杂度** | 部署升级、状态协调、权限与集成回归 | 上下文一致性、记忆归属、交互现场保留 | 上游字段兼容、信息保真、调用路径一致性 |
| **选型时优先验证** | 升级后健康检查、后台恢复、人工接管 | 长会话恢复、浏览器等待、记忆来源 | reasoning 与工具续接字段的端到端保留 |

其余十个项目缺少本期技术变化证据，不宜依据项目名称或单日静默推断其功能、架构或目标用户。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活跃：OpenClaw。**41 条 PR 更新，但主线是稳定性加固；两个 P1 使升级验证成为当前优先项。
- **中等活跃：Hermes Agent。**16 条 PR 更新，修复与插件扩展并行；扣除 5 条格式化 PR 后，更应关注实质变更的合并情况。
- **低量聚焦：ZeroClaw。**两项改动集中在 Provider 层，其中 Ollama PR 为 XL，提交量小不代表审查成本低。
- **窗口静默：其余十个项目。**需要至少数周数据才能区分正常开发节奏与维护放缓。

### 阶段判断

**本期没有充分证据证明哪个项目处于“大规模功能爆发期”。**OpenClaw 与 Hermes 更接近“持续迭代中的质量巩固”，ZeroClaw 更接近“底层兼容能力深化”。

讨论热度也有限：OpenClaw 单 Issue 最高仅 3 条评论，Hermes 的 9 条 Issue 合计仅 1 条评论；PR 评论字段不可用。因此，**工程更新密集不等于社区讨论火热**。

成熟度评估应转向修复合并率、回归验证、故障恢复路径和版本交付，而不是只看 PR 数。

## 7. 值得关注的趋势信号

### 1. Agent 质量标准从“能执行”转向“结果可信”

OpenClaw 的索引失败却返回成功，以及 Hermes 的越界点击静默成功，暴露了相同风险：上层规划可能建立在错误的成功信号上。

**开发参考：**工具接口应区分“请求已接收”“动作已执行”“目标已达成”，并为关键步骤提供结果验证。

### 2. 长期记忆需要来源治理，而不只是检索能力

OpenClaw 强调记忆可用性，Hermes 暴露记忆身份归因问题。两者说明，长期助手不仅要“找得到”，还要知道“谁说的、由什么流程产生”。

**开发参考：**在记忆写入时保留作者、来源渠道、任务标识和生成时间，避免自动化内容被沉淀为用户事实。

### 3. 模型适配正在走向完整协议支持

三个活跃项目都涉及 reasoning、历史消息、模型身份或工具调用语义。简单提取文本可能损害多轮推理和工具续接。

**开发参考：**适配层应明确哪些字段可归一化、哪些必须原样保留，并覆盖模型切换、thinking 开关和工具续接测试。

### 4. 人工介入正在成为自动化的基础能力

OpenClaw 的阻塞解除与 Hermes 的浏览器等待问题共同表明，人工不是流程外部的异常因素，而是正常执行路径的一部分。

**开发参考：**将暂停、等待、接管、恢复设计为显式状态，并同时处理权限、资源保留和超时策略。

### 5. 常驻助手需要服务级运维标准

升级后 worker 持续拒绝、Gateway 发现异常、索引阻塞已有搜索，说明助手一旦长期运行，就会遇到服务系统的典型问题。

**开发参考：**优先建设升级后健康检查、可恢复状态迁移、读写隔离和回滚路径；本地模型还应单独处理 OOM、重试上限与用量统计。

---

## 综合判断

**OpenClaw 是本期活动中心，但“最活跃”尚不能等同于“最稳定”；Hermes 的主要考验是会话与记忆连续性；ZeroClaw 则集中深化模型适配层的信息完整性。**

对技术决策者，下一步最值得观察的不是新提交数量，而是三类证据：**OpenClaw 的 P1 是否完成验证并交付、Hermes 的上下文与记忆修复是否闭环、ZeroClaw 的大改动是否具备充分兼容性测试。** 对开发者，共同优先级已较清晰：先保证状态、来源与失败信号可信，再扩展更多模型和工具。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-04**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> 统计口径：基于所提供的过去 24 小时数据；条目创建、更新时间均显示为 2026-12-03。PR 的 `CLOSED` 状态不能直接证明已经合并，下文严格区分“关闭”与“已交付”。

## 1. 今日速览

过去 24 小时共有 **9 条 Issue、16 条 PR 更新**，其中 9 条 PR 待合并，7 条已关闭，**没有新版本发布**，开发活动持续活跃。新增问题集中在浏览器自动化、模型会话兼容性、上下文压缩和记忆归因，表明复杂、多轮和多会话场景仍是稳定性工作的重点。待合并 PR 同时覆盖 Telegram 消息聚合、Cron 消息作者标识、模型切换和压缩资源竞争，修复方向与实际使用痛点较为贴近。社区讨论量较低，且 7 条关闭 PR 中有 5 条为自动格式化，因此不能将 PR 数量直接等同于功能交付量。  
相关入口：[Issues](https://github.com/NousResearch/hermes-agent/issues) · [Pull Requests](https://github.com/NousResearch/hermes-agent/pulls)

## 2. 项目进展

### 已关闭的重要 PR：交付状态仍需核实

| 条目 | 主要内容 | 进展判断 |
|---|---|---|
| [#163728：Laso Finance 目录更新](https://github.com/NousResearch/hermes-agent/pull/163728) | 拟将插件从 v1.1.5 更新至 v1.1.6，并将目录等级从 `community` 调整为 `verified` | 涉及插件版本维护与目录信任标识；已关闭，但是否合并未知 |
| [#163715：桌面端图标修正](https://github.com/NousResearch/hermes-agent/pull/163715) | 将 chat-plus 图标限定在 Agents 标题占位入口，群聊新增按钮保留普通 `+` | 属于界面一致性修正；已关闭，但是否进入主分支未知 |

另外 5 条关闭 PR 均为机器人生成的 JavaScript 格式化任务，不代表新增功能：[#163707](https://github.com/NousResearch/hermes-agent/pull/163707)、[#163717](https://github.com/NousResearch/hermes-agent/pull/163717)、[#163721](https://github.com/NousResearch/hermes-agent/pull/163721)、[#163726](https://github.com/NousResearch/hermes-agent/pull/163726)、[#163729](https://github.com/NousResearch/hermes-agent/pull/163729)。

### 尚待合并的实质性修复

- **对话连续性：**[#163714](https://github.com/NousResearch/hermes-agent/pull/163714) 拟避免 `/model` 切换改写历史已发送内容，解决部分 Claude/Bedrock 会话切换后的请求失败。
- **记忆归因：**[#163716](https://github.com/NousResearch/hermes-agent/pull/163716) 为 Cron 投递到 Bot Chat 的消息标明机器人作者，避免被记忆系统当成人类发言。
- **并发压缩：**[#163713](https://github.com/NousResearch/hermes-agent/pull/163713) 拟将压缩工作池满载视为暂时延后，而非一般失败。
- **Telegram 体验：**[#163720](https://github.com/NousResearch/hermes-agent/pull/163720) 拟将短时间连续转发的多条帖子保留在同一轮处理中。

**整体判断：**本期可见进展以稳定性修复和插件扩展提案为主；已有明确修复动作，但尚不足以确认核心问题已完成交付。

## 3. 社区热点

当前数据不足以形成显著的“高热度”议题：9 条 Issue 合计仅 **1 条评论、0 个点赞**；PR 评论字段为 `undefined`，无法比较其讨论热度。

| 关注主题 | 可见信号 | 背后的诉求 |
|---|---|---|
| [浏览器等待期间被回收 #163710](https://github.com/NousResearch/hermes-agent/issues/163710) | 1 条评论，为本期唯一有评论的 Issue | 人机协作中的等待不应使浏览器表单和页面状态丢失；工具还需明确反馈会话失效 |
| [Cron 消息误归因为用户 #163712](https://github.com/NousResearch/hermes-agent/issues/163712) | 已出现对应修复 [#163716](https://github.com/NousResearch/hermes-agent/pull/163716) | 用户需要长期记忆准确区分“人的表述”和“自动化产物” |
| Anthropic 与会话历史兼容性 | 同一报告者提交 [#163730](https://github.com/NousResearch/hermes-agent/issues/163730)、[#163719](https://github.com/NousResearch/hermes-agent/issues/163719)，另有模型切换 PR [#163714](https://github.com/NousResearch/hermes-agent/pull/163714) | 多轮使用、思考模式切换和模型切换时，历史消息应保持协议兼容；这些是相关主题，不代表同一根因 |

## 4. Bug 与稳定性

本期报告的 9 条 Issue 均为 Bug，其中 **P2 六条、P3 三条**，没有 P0/P1 标签。以下先列 P2，再列 P3；同级排序结合潜在影响，并非新增官方优先级。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **P2** | [#163710 浏览器空闲回收](https://github.com/NousResearch/hermes-agent/issues/163710)：默认 120 秒超时可能在等待 `clarify` 等操作期间关闭浏览器，后续调用遇到空白页，已填写状态丢失，且结果缺少空闲回收提示 | 数据中未见 |
| **P2** | [#163712 Cron 输出身份误归因](https://github.com/NousResearch/hermes-agent/issues/163712)：自动任务输出进入 Bot Chat 后，被记忆提供方视为用户自己的消息，存在记忆内容归属错误风险 | **[#163716](https://github.com/NousResearch/hermes-agent/pull/163716)，待合并** |
| **P2** | [#163730 关闭 thinking 后仍回放历史思考块](https://github.com/NousResearch/hermes-agent/issues/163730)：原生 Anthropic 路由在后续禁用 thinking 时仍重放已完成轮次的签名思考块，存在请求兼容性风险 | 数据中未见 |
| **P2** | [#163727 Codex 线程恢复遗漏新消息](https://github.com/NousResearch/hermes-agent/issues/163727)：已绑定线程通过 `thread/resume` 恢复时，可能未包含后续写入 Hermes 会话的消息，导致上下文不完整 | 数据中未见 |
| **P2** | [#163706 CJK 大文本压缩被退避机制绕过](https://github.com/NousResearch/hermes-agent/issues/163706)：单轮连续读取大段中日韩文本、且无 provider usage 时，早期结构性压缩失败可能让后续超大上下文继续绕过压缩 | 未见直接修复；[#163713](https://github.com/NousResearch/hermes-agent/pull/163713) 修的是工作池满载，**不是同一问题** |
| **P2** | [#163711 Wayland 有头 Chrome 无法连接](https://github.com/NousResearch/hermes-agent/issues/163711)：特定 Hyprland、Xvfb 与 Wayland 环境下，Chrome 不开放 DevTools 端口，出现 CDP 握手失败 | 数据中未见；报告提供 `--ozone-platform=x11` 的可行配置 |
| **P3** | [#163719 空白 thinking 签名触发 HTTP 400](https://github.com/NousResearch/hermes-agent/issues/163719)：仅含空格的签名通过真值检查，回放后导致接口拒绝请求 | 数据中未见 |
| **P3** | [#163718 Kanban PR 验收误判 gh 未登录](https://github.com/NousResearch/hermes-agent/issues/163718)：路由 profile 下 `GH_CONFIG_DIR` 与实际登录目录不一致，阻断验收流程 | 数据中未见 |
| **P3** | [#163709 浏览器越界点击静默成功](https://github.com/NousResearch/hermes-agent/issues/163709)：`click_at_xy` 对视口外坐标仍正常返回，使智能体难以及时发现操作无效 | 数据中未见 |

**稳定性重点：**风险不只在显式报错，也包括“操作返回正常，但实际未生效”以及“消息被错误归属”。这类问题更难由用户立即察觉，应与请求失败类问题一并关注。

## 5. 功能请求与路线图信号

本期 Issue 中没有独立的功能请求；新增能力主要来自待合并 PR。它们反映开发方向，但**不等于已承诺进入下一版本**。

| 方向 | 相关 PR | 路线图信号 |
|---|---|---|
| ChatKit 客户端接入 | [#163725](https://github.com/NousResearch/hermes-agent/pull/163725) | 可选 `hermes chatkit` 插件拟通过现有 Webapp 提供 ChatKit 服务协议，扩展客户端接入方式 |
| 模型元数据工具化 | [#163724](https://github.com/NousResearch/hermes-agent/pull/163724) | 将 `/models` 元数据语法暴露为工具，并提供文档、列表校验能力 |
| 新模型提供方 | [#163722：FriendliAI](https://github.com/NousResearch/hermes-agent/pull/163722) | 采用插件目录方式接入，体现提供方扩展向插件化发展的路径 |
| 营销业务工具 | [#163708：Poptin](https://github.com/NousResearch/hermes-agent/pull/163708) | 扩展邮件营销、弹窗与注册表单分析等业务场景 |
| 插件版本维护 | [#163723：trismegistus v0.3.4](https://github.com/NousResearch/hermes-agent/pull/163723) | 继续维护既有插件版本及披露信息 |

从候选变更看，下一轮更新可能同时包含**插件生态扩展与稳定性修复**；当前缺少评审结论、CI 结果和里程碑信息，无法可靠判断合并时间。

## 6. 用户反馈摘要

> 数据未提供评论正文，因此以下提炼自 Issue 描述，而非对评论内容或用户情绪的推测。

- **浏览器任务需要保留现场。**用户会在填写表单、等待澄清后继续操作；固定空闲回收与这一使用流程存在冲突。[#163710](https://github.com/NousResearch/hermes-agent/issues/163710)
- **个人助手记忆需要明确来源。**定时任务输出不应被沉淀成“用户本人说过的话”，否则会损害后续个性化理解的可信度。[#163712](https://github.com/NousResearch/hermes-agent/issues/163712)
- **恢复会话和切换配置不能破坏连续性。**实际使用包含恢复 Codex 线程、关闭 thinking、切换模型等操作，历史一致性是关键要求。[#163727](https://github.com/NousResearch/hermes-agent/issues/163727) · [#163730](https://github.com/NousResearch/hermes-agent/issues/163730) · [PR #163714](https://github.com/NousResearch/hermes-agent/pull/163714)
- **复杂部署和非英文负载需要可靠支持。**Wayland 桌面、多 profile 网关和 CJK 大文件读取暴露了基础路径之外的边界问题。[#163711](https://github.com/NousResearch/hermes-agent/issues/163711) · [#163718](https://github.com/NousResearch/hermes-agent/issues/163718) · [#163706](https://github.com/NousResearch/hermes-agent/issues/163706)

没有足够数据判断整体满意度；但部分报告给出了明确触发条件和配置线索，有助于维护者复现与定位。

## 7. 待处理积压

**无法确认长期积压。**本次条目均为 2026-12-03 创建，缺少更早历史、维护者响应时间和评审记录，不能将零评论直接认定为“长期无人响应”。

建议优先关注以下当前待办：

1. **浏览器状态丢失与 Codex 上下文遗漏：**均影响任务连续性，且本批数据中没有直接修复 PR。  
   [#163710](https://github.com/NousResearch/hermes-agent/issues/163710) · [#163727](https://github.com/NousResearch/hermes-agent/issues/163727)
2. **尽快评审记忆归因修复：**问题与修复已形成清晰对应，应重点验证各记忆提供方是否保留机器人作者身份。  
   [Issue #163712](https://github.com/NousResearch/hermes-agent/issues/163712) · [PR #163716](https://github.com/NousResearch/hermes-agent/pull/163716)
3. **分别跟踪两类压缩问题：**工作池满载修复不能替代 CJK 工具循环中的退避逻辑修复。  
   [Issue #163706](https://github.com/NousResearch/hermes-agent/issues/163706) · [PR #163713](https://github.com/NousResearch/hermes-agent/pull/163713)
4. **补齐关闭 PR 的合并结论：**尤其是插件目录等级变更和桌面修复，避免将关闭误计为交付。  
   [#163728](https://github.com/NousResearch/hermes-agent/pull/163728) · [#163715](https://github.com/NousResearch/hermes-agent/pull/163715)

**项目健康度结论：**开发与问题报告保持活跃，插件扩展方向明确，部分关键问题已有修复响应；但本期没有可确认的版本交付，且会话连续性、浏览器状态和记忆归因仍有待解决的风险。下一阶段更值得观察的是关键修复是否合并、回归验证是否完成，而非单纯的 PR 数量增长。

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

过去24小时无活动。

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

过去24小时无活动。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报｜2026-12-04

> 统计范围：所提供的过去 24 小时 GitHub 数据。PR 的创建及更新时间均标注为 2026-12-03；以下沿用数据中的统计口径，不另行推断时区。  
> 项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **2 条 PR 更新，均处于待合并状态**，没有 Issue 更新、PR 合并或关闭，也没有新版本发布。开发活动集中在 Provider 层，主要涉及 Ollama/Hailo-Ollama 与 OpenRouter 的响应信息保留和解码一致性。两项 PR 均由同一作者提交，表明当前可见工作聚焦于模型接入能力的完善，而非广泛的社区议题。整体属于**低活跃、方向集中的开发窗口**；尚无已合并交付，现有数据也不足以评价维护响应速度或稳定性趋势。  
相关 PR：[Ollama #12989](https://github.com/zeroclaw-labs/zeroclaw/pull/12989)、[OpenRouter #12988](https://github.com/zeroclaw-labs/zeroclaw/pull/12988)。

## 2. 项目进展

**今日无已合并或关闭的重要 PR，进展仍处于提案与代码审查阶段。**

| 待合并 PR | 核心变化 | 预期价值与当前边界 |
|---|---|---|
| [#12989：共享无损 Ollama 输出观测](https://github.com/zeroclaw-labs/zeroclaw/pull/12989) | 让 Ollama 与 Hailo-Ollama 共享无状态输出解码器；保留原生及内联 thinking 表示、实际服务模型、completion 字段，以及未知响应/消息字段 | 有望减少响应转换过程中的信息损失，并统一两类后端的解码行为。标记为 `size:XL`，需要重点审查兼容性和回归风险；尚未合并 |
| [#12988：保留 OpenRouter 输出与缓存写入观测](https://github.com/zeroclaw-labs/zeroclaw/pull/12988) | 保留结构化输出、reasoning、不透明的工具调用续接字段及原始工具参数；为两种原生工具入口复用同一缓冲响应投影 | 有望改善复杂工具调用链中的信息完整性和入口一致性。标题还涉及缓存写入观测，但摘要未提供具体实现细节；尚未合并 |

**进展判断：** 两项工作共同指向“保留 Provider 原始语义，而非仅提取文本”。这对个人 AI 助手的推理信息处理、工具调用续接及多后端一致性具有实际意义，但目前不能计为已经交付给用户的能力。

## 3. 社区热点

当前数据**无法识别真正的高讨论热点**：两条 PR 的评论数均为 `undefined`，不能视为零评论，也无法据此排序；二者 👍 均为 0。

- **Ollama 与 Hailo-Ollama 的输出保真**：[#12989](https://github.com/zeroclaw-labs/zeroclaw/pull/12989) 关注不同后端输出中的 thinking、模型标识及扩展字段保留。其背后是适配层不应过早丢弃上游信息的工程诉求，不能据此推断已有广泛用户反馈。
- **OpenRouter 的结构化响应与工具续接**：[#12988](https://github.com/zeroclaw-labs/zeroclaw/pull/12988) 关注超出纯文本的响应内容，反映复杂 Agent 工作流对上下文连续性和参数完整性的要求。

## 4. Bug 与稳定性

**本窗口没有报告新的 Bug、崩溃或回归 Issue，因此无法按严重程度建立故障清单。** 两条 PR 涉及潜在的信息保真与兼容性改进，但现有摘要不足以认定其修复了已确认故障。

| 稳定性关注项 | 证据与处理状态 | 建议验证方向 |
|---|---|---|
| Ollama 输出解码中的字段保留与行为一致性 | 已有待合并实现 [#12989](https://github.com/zeroclaw-labs/zeroclaw/pull/12989)，未提供关联 Bug 或严重程度 | 原生/内联 thinking、未知字段、Ollama 与 Hailo-Ollama 行为差异，以及旧调用路径兼容性 |
| OpenRouter 结构化响应与工具续接字段完整性 | 已有待合并实现 [#12988](https://github.com/zeroclaw-labs/zeroclaw/pull/12988)，未提供关联 Bug 或严重程度 | 原始工具参数、不透明续接字段及两种工具入口的行为一致性 |

上述为**审查重点，而非已确认的故障或测试结论**。

## 5. 功能请求与路线图信号

今日没有新增用户功能请求。现有 PR 呈现出两个明确的开发方向：

- **更完整的 Provider 输出表示**：Ollama 与 OpenRouter 两侧都在增强非纯文本字段的保留，说明响应保真度是当前可见的工程重点。相关：[#12989](https://github.com/zeroclaw-labs/zeroclaw/pull/12989)、[#12988](https://github.com/zeroclaw-labs/zeroclaw/pull/12988)。
- **共享解码与一致性处理**：分别通过共享解码器、统一缓冲响应投影，减少相近后端或调用入口之间的行为差异。相关：[Ollama #12989](https://github.com/zeroclaw-labs/zeroclaw/pull/12989)、[OpenRouter #12988](https://github.com/zeroclaw-labs/zeroclaw/pull/12988)。

**下一版本判断：** 两项均以 `master` 为目标分支，可视为后续版本候选；但未提供评审结论、CI 状态或发布里程碑，无法确认是否会进入下一版本。

## 6. 用户反馈摘要

本次数据没有 Issue 或评论正文，**无法提炼真实用户的满意度、不满或具体使用案例**。

仅从开发者提交摘要可归纳出待解决的工程需求：使用 Ollama/Hailo-Ollama 时保留 thinking 及扩展响应信息，以及使用 OpenRouter 运行结构化输出、工具调用续接工作流时避免关键字段丢失。这些是 PR 所表达的目标，不应当作已验证的用户反馈。  
来源：[Ollama #12989](https://github.com/zeroclaw-labs/zeroclaw/pull/12989)、[OpenRouter #12988](https://github.com/zeroclaw-labs/zeroclaw/pull/12988)。

## 7. 待处理积压

**当前样本无法识别长期未响应积压。** 两条 PR 均于 2026-12-03 创建，不能据此认定为长期滞留；本日报中的“2 条待合并”也不代表仓库全部开放 PR 数量。

维护者可优先关注：

- **[#12989](https://github.com/zeroclaw-labs/zeroclaw/pull/12989)**：`size:XL` 且带有多个模块标签，建议明确实际影响边界，重点核查共享解码器的兼容性与测试覆盖。
- **[#12988](https://github.com/zeroclaw-labs/zeroclaw/pull/12988)**：建议核查结构化输出、工具续接和原始参数的端到端测试，并补充缓存写入观测的具体说明。

**健康度结论：** 今日可见开发方向清晰，集中补强模型响应保真与适配一致性；但尚无合并交付，也缺少社区评论、评审与 CI 数据。后续应关注这两项 PR 能否在充分验证后落地，而非仅以提交数量判断项目健康度。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*