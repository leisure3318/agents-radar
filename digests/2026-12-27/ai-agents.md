# OpenClaw 生态日报 2026-12-27

> Issues: 59 | PRs: 56 | 覆盖项目: 13 个 | 生成时间: 2026-12-27 01:09 UTC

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
**日期：2026-12-27** · [项目仓库](https://github.com/openclaw/openclaw)

> **统计口径**：依据所提供的过去 24 小时快照。Issue 明细仅覆盖评论数最多的 50 条，PR 明细为部分展示；PR 评论数字段缺失，未提供评论正文及明确的合并记录。因此，下文区分“已关闭”“已提交修复”和“已合并”，不将关闭等同于修复完成。

## 1. 今日速览

过去 24 小时，项目有 **59 条 Issue 更新**（43 条新开/活跃、16 条关闭）和 **56 条 PR 更新**（51 条待合并、5 条合并/关闭），开发与反馈活动较为密集，但不能据此计算新增量或积压净增长。工作重心集中在 **Gateway 可用性、原生模型会话一致性、自动化重试安全及多端交互体验**，例如 [Claude CLI 工具白名单丢失](https://github.com/openclaw/openclaw/issues/233760)与 [cron 防重复执行](https://github.com/openclaw/openclaw/pull/233530)。安全相关事项仍需重点审查，包括 [Windows 目录权限校验阻断启动](https://github.com/openclaw/openclaw/issues/233754)和 [OpenShell 文件桥隔离边界](https://github.com/openclaw/openclaw/pull/233642)。今日无新版本发布；整体呈现“**修复供给活跃、待审事项较多、交付成效仍待验证**”的状态，部分改动已进入维护者审阅阶段，如 [后台任务追踪修复](https://github.com/openclaw/openclaw/pull/233685)。

## 2. 项目进展

### 已关闭事项：有处理进展，但尚不能确认交付

| 事项 | 当前状态与推进意义 |
|---|---|
| 飞书 Markdown 配置兼容 | [PR #233361](https://github.com/openclaw/openclaw/pull/233361) 已关闭，方案拟接受文档中的 `markdown.tables` 并迁移旧字段。但关联 [Issue #233359](https://github.com/openclaw/openclaw/issues/233359) 仍开放，不能认定修复已合入。 |
| macOS 原生应用本地化 | [PR #233765](https://github.com/openclaw/openclaw/pull/233765) 已关闭，内容为自动同步原生应用语言资源；快照未标明是否合并。 |
| CLI 自动化输出一致性 | [Issue #233187](https://github.com/openclaw/openclaw/issues/233187) 已关闭，涉及 `models fallbacks`、`image-fallbacks` 写命令不支持 `--json`，关系到脚本集成可靠性。 |
| macOS Gateway 停止失败 | [Issue #233646](https://github.com/openclaw/openclaw/issues/233646) 已关闭，问题为高负载下 `ps` 检查超时，导致 `gateway stop --force` 拒绝执行。 |
| 移动端与聊天体验 | Android 子代理工作中却显示已结束的 [#233370](https://github.com/openclaw/openclaw/issues/233370)、iOS 浮层遮挡末条消息的 [#233512](https://github.com/openclaw/openclaw/issues/233512)、排队消息导致阅读位置跳转的 [#233498](https://github.com/openclaw/openclaw/issues/233498) 均已关闭。关闭原因及发布版本未提供。 |

### 待合并队列中的实质推进

- **后台自动化可观测性**：[PR #233685](https://github.com/openclaw/openclaw/pull/233685) 将 cron 公告及后台模型用量保留在所属 trace 中，已标记为“可供维护者审阅”，有助于追查定时任务完整执行链。
- **交互中的实时纠偏**：[PR #233681](https://github.com/openclaw/openclaw/pull/233681) 覆盖修改图片、Claude CLI 与 Discord 图片交付时的 Steer 行为，已有充分验证标签并等待维护者审阅。
- **插件更新可用性**：[PR #233768](https://github.com/openclaw/openclaw/pull/233768) 拟先复制替换文件，再停止频道和服务，缩短更新中断时间，也避免复制失败时先停掉可用插件。

**进展判断**：当前可确认的是修复方案与问题处理持续推进；由于所展示关闭 PR 缺少合并标识，不能量化今日实际进入主分支的功能增量。

## 3. 社区热点

> 可见 Issue 的最高评论数为 6；所有展示条目的 👍 均为 0。PR 评论数为 `undefined`，无法可靠给出 PR 热度排名。

| 热点 | 可见讨论量 | 背后的诉求 |
|---|---:|---|
| [#233548：无头 System-origin 运行中的 exec 自动审查](https://github.com/openclaw/openclaw/issues/233548) | 6 条评论 | 用户需要配对节点上的原生、最小权限自动审查路径。这是产品支持范围与安全边界问题，不只是普通配置故障。 |
| [#233445：Defender 将 npm 包标记为木马](https://github.com/openclaw/openclaw/issues/233445) | 3 条评论 | 核心诉求是官方分发包的可信性及明确处置说明。报告者仅做了有限检查，**误报或真实风险均未得到确认**。 |
| [#233187：模型回退命令缺少 JSON 输出](https://github.com/openclaw/openclaw/issues/233187) | 3 条评论，已关闭 | 自动化使用者要求相邻 CLI 命令具备一致的机器可读输出契约。 |
| [#233689：Antigravity 错误未触发重试和回退](https://github.com/openclaw/openclaw/issues/233689) | 2 条评论 | 提供方把执行错误作为普通文本返回，暴露了适配层对错误格式变化的敏感性。 |
| [#233677：恢复分栏后聊天被挤入侧栏](https://github.com/openclaw/openclaw/issues/233677) | 2 条评论 | 用户期望 Dashboard、聊天与草稿的布局行为可预测，且重载不应持续恢复错误布局。 |

## 4. Bug 与稳定性

以下综合优先级标签、功能阻断程度及潜在影响排序；非官方严重度重新定级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **P1 · 启动阻断/回归** | [#233754](https://github.com/openclaw/openclaw/issues/233754)：Windows 11 26H2 上，2026.12.21 新安装因私有目录 DACL 校验失败，Gateway 无法启动。 | 未见关联 fix PR；待补充信息及安全审查。 |
| **P1 · 会话状态** | [#233760](https://github.com/openclaw/openclaw/issues/233760)：Claude CLI 子代理完成回传时跳过会话已存工具白名单，并反复重置原生会话状态。 | 未见关联 fix PR；已标记可排队修复。 |
| **安全边界优先审查** | [PR #233642](https://github.com/openclaw/openclaw/pull/233642)：OpenShell 内置文件工具桥未遵守镜像模式排除规则，涉及 `.git`、hooks 等应仅留在宿主侧的内容。 | P1 修复 PR 开放中；等待作者，含安全边界及兼容性风险标签。 |
| **潜在隐私风险** | [#233714](https://github.com/openclaw/openclaw/issues/233714)：共享 Gateway 的 Recent sessions 显示其他人的聊天条目。不能仅凭摘要推断可读取完整内容。 | 未见关联 fix PR；建议优先明确可见范围。 |
| **P2 · 功能挂起** | [#233706](https://github.com/openclaw/openclaw/issues/233706)：macOS 隐私保护目录被列入 memory extraPaths 后，watcher 等待无超时，导致默认用途的记忆搜索挂起。 | 未见关联 fix PR；已有源码复现及明确修复方向标签。 |
| **P2 · 提供方容错** | [#233689](https://github.com/openclaw/openclaw/issues/233689)：`agy` 1.6.1 部分错误文本未被识别，跳过重试和模型回退。 | 未见关联 fix PR；已标记可排队修复。 |
| **P2 · 停止操作失效** | [#233713](https://github.com/openclaw/openclaw/issues/233713)：消息仍显示“Sending…”时，Stop、Escape、`/stop` 无效，Agent 仍会启动。 | 标签显示已有开放关联 PR，但当前明细未给出编号。 |
| **P2 · 沙箱文件交付** | [PR #233244](https://github.com/openclaw/openclaw/pull/233244)：Docker 沙箱浏览器下载因输出目录校验失败，Agent 无法使用或发送文件。 | 修复 PR 开放中，仍需验证，涉及兼容性与可用性风险。 |
| **P2 · Windows 编码** | [#233757](https://github.com/openclaw/openclaw/issues/233757)：多个代码页下重音字符损坏，Agent 无法准确使用刚列出的文件名。 | 标签显示已有开放关联 PR，编号未提供。 |
| **P2 · 视觉能力识别** | [#233730](https://github.com/openclaw/openclaw/issues/233730)：Ollama 视觉模型虽具备 vision 能力，仍被报告不支持图像。 | 待补充信息，未见关联 fix PR。 |

另外，[PR #233732](https://github.com/openclaw/openclaw/pull/233732) 针对崩溃后 PID 被其他程序复用而持续拒绝启动，[PR #233767](https://github.com/openclaw/openclaw/pull/233767) 针对断网后 PostgreSQL 残留运行会话，均表明 Gateway 故障恢复仍是当前稳定性工作的重点。

## 5. 功能请求与路线图信号

以下是基于开发状态的观察，**不代表官方下一版本承诺**。

| 需求/方向 | 路线图信号 |
|---|---|
| **Agent 自主重置并交接任务** | [PR #233721](https://github.com/openclaw/openclaw/pull/233721) 已提出实现，让 Agent 保存工作后开启新会话；仍等待作者处理，涉及会话状态风险。 |
| **强制终止卡住的会话** | [PR #233578](https://github.com/openclaw/openclaw/pull/233578) 面向大量子代理或保存阻塞时 Stop 迟迟不生效的场景，已有方案，但需审查可用性与状态一致性。 |
| **统一超时配置** | [PR #233723](https://github.com/openclaw/openclaw/pull/233723) 拟覆盖多层超时及会话标题生成，需求明确，但改动范围为 XL，兼容性与自动化风险较高。 |
| **打开会话时按需预热历史** | [Issue #233753](https://github.com/openclaw/openclaw/issues/233753) 希望利用阅读、输入期间预备有界历史，减少发送后的等待；尚待产品决策，无可见实现 PR。 |
| **Android 一步删除聊天** | [Issue #233712](https://github.com/openclaw/openclaw/issues/233712) 希望替代“先归档、再进入归档删除”的隐蔽流程；仍处产品评审阶段。 |
| **模型延迟拆分** | [Issue #233585](https://github.com/openclaw/openclaw/issues/233585) 要求区分模型启动与实际生成耗时；与 MCP、HTTP、cron 追踪工作方向一致，但尚无可见直接实现。 |

短期最值得跟踪的是已进入维护者审阅的 [后台 trace 修复 #233685](https://github.com/openclaw/openclaw/pull/233685) 和 [图片交付纠偏 #233681](https://github.com/openclaw/openclaw/pull/233681)；其合入信号强于仍需产品决策的功能请求。

## 6. 用户反馈摘要

*未提供评论正文，以下仅提炼 Issue/PR 描述中的实际场景，不构造用户引语或满意度结论。*

- **“能停止、能恢复”比单纯执行成功更重要。** 发送阶段取消无效，以及卡住会话只能重启 Gateway 的场景，显示用户需要更可靠的运行控制。[Issue #233713](https://github.com/openclaw/openclaw/issues/233713) · [PR #233578](https://github.com/openclaw/openclaw/pull/233578)
- **用户在意原生模型会话的连续性及成本。** Claude CLI 分叉使用不同 thinking level、Codex 子代理回传进入临时线程，都可能破坏提示缓存复用。[Issue #233720](https://github.com/openclaw/openclaw/issues/233720) · [PR #233583](https://github.com/openclaw/openclaw/pull/233583)
- **多人使用正在提高身份区分与隔离要求。** 除会话列表可见性外，同名账户和同名 Agent 无法区分，会增加误选概率。[Issue #233714](https://github.com/openclaw/openclaw/issues/233714) · [Issue #233704](https://github.com/openclaw/openclaw/issues/233704) · [Issue #233703](https://github.com/openclaw/openclaw/issues/233703)
- **移动端痛点偏向关键操作可达性，而非纯外观。** 保存按钮被裁切、同名 worktree 隐藏仓库名、项目操作菜单移出屏幕，都影响实际操作。[Issue #233693](https://github.com/openclaw/openclaw/issues/233693) · [Issue #233695](https://github.com/openclaw/openclaw/issues/233695) · [Issue #233691](https://github.com/openclaw/openclaw/issues/233691)
- **后台自动化需要解释副作用，而不只是报失败。** cron 失败后用户需要知道此前做过什么，避免手动重跑或自动重试造成重复修改。[PR #233531](https://github.com/openclaw/openclaw/pull/233531) · [PR #233530](https://github.com/openclaw/openclaw/pull/233530)

## 7. 待处理积压与维护者关注项

**无法确认“长期未响应”事项**：展示条目均创建于 12 月 26—27 日，且没有维护者响应时间。以下为高价值待处理队列，而非长期滞留榜单。

| 建议关注 | 原因与下一步 |
|---|---|
| [#233548：最小权限 exec 自动审查](https://github.com/openclaw/openclaw/issues/233548) | 可见讨论最多，同时需要产品、安全及信息补充；宜明确支持范围，避免用户持续试错。 |
| [#233754：Windows 启动回归](https://github.com/openclaw/openclaw/issues/233754) | P1 且阻断新安装使用，尚无可见修复 PR；优先收集复现环境并确认安全约束。 |
| [#233445：Defender 告警](https://github.com/openclaw/openclaw/issues/233445) | 分发信任问题需要明确核验结论；在确认前不应简单归类为误报。 |
| [#233748：浏览器丢失密钥后的恢复](https://github.com/openclaw/openclaw/pull/233748) | P1、涉及账户恢复与安全边界，仍等待作者；应兼顾可恢复性与身份校验。 |
| [#233685：后台追踪](https://github.com/openclaw/openclaw/pull/233685)、[#233681：图片交付纠偏](https://github.com/openclaw/openclaw/pull/233681) | 均已进入维护者审阅队列，适合优先评估，以将已有验证转化为实际交付。 |
| [#233654：等待维护者期间暂停 stale 关闭](https://github.com/openclaw/openclaw/pull/233654) | 直接关系协作健康度，可减少贡献者因等待评审而被自动关闭的摩擦；但为 XL 自动化改动，仍需谨慎验证。 |

**综合健康度结论**：项目的问题定位和修复参与度较好，尤其重视会话、自动化与可观测性；当前最需要加强的是 **P1 与安全事项闭环、维护者评审吞吐，以及“关闭—合并—发布”状态的清晰衔接**。单日快照不足以判断长期积压或发布节奏是否恶化。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-27｜依据：所提供的过去 24 小时社区快照**

> **口径说明：**Issue、PR 数均为窗口内更新量，不等于新增量或仓库总积压；关闭不等于合并，提交修复不等于发布。健康度仅评价本窗口的维护信号，不构成长期质量排名。NanoClaw、CoPaw 的条目链接与指定仓库名称不一致，相关归属仍需核实。

## 1. 生态全景

个人 AI 助手生态的竞争重点，正从“能调用模型和工具”转向“能否长期、可靠、可控地完成任务”。OpenClaw、Hermes Agent 和 ZeroClaw 构成当日主要贡献活动集群，但大量进展仍停留在待审 PR，**修复供给充足不等于交付闭环成熟**。长会话治理、多端状态一致性、后台自动化恢复、供应商用量统计成为跨项目共同议题。安全问题也从执行权限延伸至文件边界、凭据展示、共享会话可见性和私密报告渠道，说明产品使用场景正在超出单机、单用户试验阶段。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 本窗口健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 59 | 56 | 无 | 高活跃；修复与评审持续推进，但启动阻断、会话状态和安全边界事项尚待闭环 |
| **Hermes Agent** | 50 | 50 | 2 个 Canary | 高活跃；性能优化密集，计费释放、附件读取和上下文回归需优先处理 |
| **ZeroClaw** | 3 | 36 | 无 | 贡献侧活跃；渠道与供应商适配修复集中，SOP 保存阻断尚无可见修复 |
| **CoPaw*** | 3 | 9 | 无 | 提案较活跃；6 条 PR 关闭并标注稍后审查，后续承接与交付状态需澄清 |
| **NanoClaw*** | 0 | 5 | 无 | 定向维护；消息时序、审批和 Teams 投递均有候选修复，尚未合并 |
| **NanoBot** | 3 | 2 | 无 | 小规模持续维护；历史编码容错、后台重试问题未见关联修复 |
| **LobsterAI** | 2 | 1 | 无 | worktree 需求已进入实现阶段；Windows 远程控制阻断待核实 |
| **IronClaw** | 1 | 0 | 无 | 活动有限；当前重点是建立可用的私密安全报告渠道 |
| **Moltis** | 1 | 0 | 无 | 单一问题分诊阶段；子智能体 MCP 工具可用性待澄清 |
| **PicoClaw** | 0 | 0 | 无 | 窗口内无活动，不足以判断长期维护状态 |
| **NullClaw** | 0 | 0 | 无 | 同上 |
| **TinyClaw** | 0 | 0 | 无 | 同上 |
| **ZeptoClaw** | 0 | 0 | 无 | 同上 |

\* NanoClaw 条目指向 `nanocoai/nanoclaw`；CoPaw 条目指向 `agentscope-ai/QwenPaw`。  
Hermes 的两个发布均为 **Canary 构建，而非两个稳定版本**，也不能据此确认所列修复已包含其中。

## 3. OpenClaw 在生态中的定位

### 核心定位：覆盖广泛工作流的助手运行平台

从本日议题看，OpenClaw 同时涉及 Gateway、原生模型会话、子代理、cron、沙箱、插件、桌面与移动端，表现出较强的**综合助手平台**特征，而不只是模型调用或单渠道聊天工具。

| 对比维度 | OpenClaw 的表现 | 与同类的差异 |
|---|---|---|
| **运行控制** | 重点处理停止、强制终止、崩溃恢复、任务追踪和重试副作用 | 比本日主要聚焦渠道及供应商适配的 ZeroClaw，更突出执行生命周期管理 |
| **原生模型集成** | Claude CLI、Codex 会话连续性、工具白名单及提示缓存成为重点 | 关注的不只是接口兼容，还包括原生会话语义与状态保留 |
| **后台自动化** | cron 防重复、失败副作用说明、后台 trace 均有方案 | 相比 NanoBot 当前暴露的失败重试问题，展示了更广的自动化治理议题 |
| **交互覆盖** | Dashboard、聊天渠道、macOS、Android、iOS 均有反馈 | 与 Hermes 同属多端复杂度较高的一组；Hermes 本日更集中于 Desktop/WebApp 性能和同步 |
| **安全治理面** | exec 最小权限、OpenShell 文件桥、共享 Gateway 会话可见性 | 广覆盖也带来更多身份、文件与执行边界需要维护 |

### 优势与代价

- **优势：**问题识别覆盖面广，已有 PR 涉及追踪、运行控制、插件更新和交互纠偏；部分变更已进入维护者审阅阶段。
- **代价：**跨端、跨模型、跨任务类型的状态耦合明显，兼容性与回归验证负担较重。
- **交付判断：**本日不能核实其实际合并增量，因此不宜仅凭活动数量认定交付效率领先。

### 社区规模：只能比较当日参与强度

OpenClaw 的 **59 条 Issue、56 条 PR 更新**均为样本最高，略高于 Hermes 的 50/50，说明其本窗口反馈与贡献活动最密集。但缺少活跃贡献者、用户量、下载量及历史数据，**不能据此认定其社区总规模最大**。可见 Issue 最高评论数仅为 6，也不足以形成显著的讨论热度差距。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与技术含义 |
|---|---|---|
| **长会话与上下文治理** | OpenClaw、Hermes、CoPaw、NanoBot | 会话连续性、溢出恢复、媒体折叠、压缩重试；需要同时管理上下文体积、恢复能力和调用成本 |
| **后台任务可靠性** | OpenClaw、NanoBot、NanoClaw、ZeroClaw | 防重复执行、失败退避、晚到消息处理、失效线程投递、cron 缓存复用 |
| **多端及远程状态一致性** | OpenClaw、Hermes、LobsterAI、CoPaw | 停止状态、睡眠重连同步、远程控制可用性、移动登录及历史阅读位置 |
| **MCP 与工具授权** | Moltis、CoPaw、OpenClaw | 子智能体工具访问、交互式 MCP 响应、无人值守 exec 审批；能力传递必须与权限边界共同设计 |
| **附件与文件链路** | OpenClaw、Hermes、NanoClaw、ZeroClaw | 沙箱下载交付、远程附件内容传输、删除线程后文件投递、聊天文档持久化 |
| **成本与运行可观测性** | OpenClaw、Hermes、ZeroClaw | 后台 trace、多 Profile 用量、供应商 token 字段、缓存亲和性和延迟拆分 |
| **安全与信任机制** | OpenClaw、Hermes、CoPaw、IronClaw | 文件隔离、凭据脱敏、共享会话可见性、分发告警核验、私密安全报告入口 |

**共同结论：**接口“可调用”只是起点；错误、取消、恢复、计费和权限行为是否一致，正在成为工程质量的主要分界线。

## 5. 差异化定位分析

以下定位基于本日工作流与技术议题推断，不替代官方产品定位，也不推断未提供的语言、性能或资源占用特征。

| 项目 | 可见功能侧重 | 对应用户场景 | 体现出的技术组织方式 |
|---|---|---|---|
| **OpenClaw** | 综合助手、后台自动化、原生模型与多端交互 | 重度个人助手、自托管及复杂任务用户 | Gateway、原生模型会话、子代理、插件与沙箱协同 |
| **Hermes** | Desktop/WebApp、多 Profile、实时多模态 | 跨设备使用、多配置及长会话用户 | 桌面与 Web 界面、远程网关、插件宿主和多 Agent 运行 |
| **ZeroClaw** | 多渠道、多供应商适配、用量统计、SOP | 依赖通信渠道接入和模型选择的用户 | 渠道层与供应商适配层是本日改动核心 |
| **NanoBot** | 记忆维护、后台压缩、对话检索 | 持续积累历史并需要检索的助手用户 | Python、WebUI、TUI 多入口，文件化历史存储 |
| **NanoClaw** | 消息响应、聊天审批、定时投递 | WhatsApp、iMessage、Teams 用户 | 容器生命周期与消息处理紧密关联 |
| **LobsterAI** | Git worktree 编码工作流、手机远控 | 需要隔离代码变更和跨设备操作的开发者 | 原生会话入口复用插件 Host 服务 |
| **CoPaw** | 多媒体长会话、渠道体验、MCP 交互 | 长期会话及技能、插件扩展用户 | 上下文压缩、技能加载、插件依赖与渠道能力协同 |
| **Moltis** | 子智能体委派与 MCP | 多智能体工具工作流用户 | `spawn_agent` 的工具可用性与隔离规则是当前关键问题 |
| **IronClaw** | 本日不足以判断功能定位 | 暂无法可靠推断 | 仅能识别 Reborn runtime 及安全报告流程需求 |

PicoClaw、NullClaw、TinyClaw、ZeptoClaw 本窗口没有足够信息支持定位比较。

## 6. 社区热度与成熟度

### 活跃度分层

1. **高频迭代、质量治理并行：OpenClaw、Hermes**  
   均有约 50 条以上 PR 更新，覆盖功能、性能与稳定性。Hermes 有 Canary 发布，但两者都需要更清晰地证明修复进入构建并通过关键场景回归。

2. **集中质量加固：ZeroClaw**  
   36 条 PR 更新集中于渠道、供应商统计、记忆与测试，呈现横向修补兼容性缺口的特征。PR 多、Issue 少不代表故障率更低。

3. **定向维护与局部扩展：CoPaw、NanoClaw、NanoBot、LobsterAI**  
   议题更聚焦。LobsterAI 有明确功能扩展候选；其余主要围绕可靠性与体验修补。CoPaw 的“关闭、稍后审查”机制尤其需要后续追踪。

4. **低活动或观察不足：IronClaw、Moltis及四个无活动项目**  
   不宜作衰退判断。低活动项目仍可能出现高价值信号，例如 IronClaw 的安全报告入口缺口。

### 成熟度不应由 PR 数排名

目前最缺少的可比数据是：**维护者首次响应时间、评审等待时间、修复发布周期、回归率及稳定版本覆盖情况**。成熟度更应看“问题—修复—合并—构建—回归”的完整链路，而不是单日提交密度。

## 7. 值得关注的趋势信号

### ① 用户正把助手当作长期运行的软件
空闲压缩、定时执行、睡眠重连、崩溃恢复等反馈说明，验收标准正在从单次任务成功率扩展到持续运行可靠性。

**开发参考：**增加长时间运行、配置失效、断网恢复与异常数据测试，不能只覆盖正常对话路径。

### ② “能停止”与“能完成”同样重要
OpenClaw 的取消失效、Hermes 的挂断后计费报告，都体现出任务结束语义的重要性。

**开发参考：**将取消传播、资源释放、外部会话关闭和计费终止纳入执行生命周期设计，而非仅实现一个停止按钮。

### ③ 模型适配正在进入语义一致性阶段
错误文本未触发回退、工具调用遗漏、token 字段缺失、会话状态重置，说明统一接口并没有消除供应商行为差异。

**开发参考：**为错误分类、工具调用、缓存、用量和会话续接建立适配契约与回归测试。

### ④ 文件与上下文成为关键安全边界
远程同路径误读、宿主文件进入沙箱桥、凭据进入会话存储等问题，集中在数据如何流入模型和执行环境。

**开发参考：**明确附件内容、路径、身份、权限与存储位置的对应关系；不能把“文件已下载”当作链路正确完成。

### ⑤ 多智能体能力取决于授权和状态管理
子智能体无法使用 MCP、工具白名单丢失、回传破坏原生会话等问题表明，增加代理数量不等于增强协作可靠性。

**开发参考：**优先定义子代理的工具授权、会话归属、取消传播和结果回传规则，再扩展并发规模。

### ⑥ 开发者工作流开始与个人助手进一步融合
LobsterAI 的 worktree 入口、OpenClaw 的原生 CLI 会话、Hermes 的外部进程调用需求，反映助手正进入真实开发环境。

**开发参考：**提供稳定的机器可读输出、明确的调用契约，以及工作区与会话生命周期管理。

---

**决策结论：**若关注综合助手运行控制，可优先跟踪 OpenClaw；若关注跨端产品体验与实时多模态，Hermes 更具观察价值；若重点是多渠道、多供应商集成，ZeroClaw 的修复方向更相关。无论选择哪个项目，当前都应优先验证自身关键场景的稳定性与修复可追溯性，而不是以 PR 数量或 Canary 发布频率替代成熟度判断。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-27**  
**项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **统计口径**：依据所提供的过去 24 小时更新数据。条目显示的创建、更新时间均为 2026-12-26；由于未提供时区及精确时间，本文沿用给定统计窗口。分析仅覆盖所列条目，不代表仓库全量状态。

## 1. 今日速览

过去 24 小时，NanoBot 有 **3 条 Issue、2 条 PR 更新**，均处于开放状态，没有合并、关闭或新版本发布记录。本次活动集中在后台任务稳定性、记忆日志容错、模型网关接入及 WebUI 搜索体验，属于**小规模、持续推进的维护活动**。讨论主要集中在空闲会话压缩重试问题，其余 Issue 尚无评论，暂未形成广泛讨论。整体来看，项目已有体验改进与代码清理提案，但两项稳定性问题尚未见关联修复 PR，**实际交付进展仍需观察后续合并情况**。  
项目入口：[GitHub 仓库](https://github.com/HKUDS/nanobot)

## 2. 项目进展

**今日没有已合并或已关闭的 PR，因此无法确认已有功能或修复落地主分支。** 当前可见进展主要是两项待审变更：

| 待合并 PR | 推进内容 | 价值与关注点 |
|---|---|---|
| [#7622 清理跨端无效代码](https://github.com/HKUDS/nanobot/pull/7622) | 移除 Python、WebUI、TUI 及本地化相关的废弃元数据、不可达分支和未使用辅助代码 | 有望降低维护复杂度；涉及模块较广，合并前宜关注跨端行为回归 |
| [#7616 搜索跳转文本高亮](https://github.com/HKUDS/nanobot/pull/7616) | 改进 Ctrl+K、Ctrl+F 搜索结果跳转，定位匹配词，并支持折叠提示词中的匹配内容 | 直接改善长对话及折叠内容中的信息定位体验；仍待合并 |

**进展判断**：本窗口体现的是“变更进入审查阶段”，而非“功能已经交付”。两项 PR 均标注 `priority: p2`，但现有数据不包含审查结论、测试结果或合并计划，不能据此确认发布节奏。

## 3. 社区热点

### 讨论焦点：空闲压缩反复重试失败会话
[#7621](https://github.com/HKUDS/nanobot/issues/7621) 是本次数据中评论最多的条目，**3 条评论、0 个 👍**。报告称，一个模型预设失效的空闲会话会约每分钟产生完整异常堆栈，每次扫描又启动新一轮三次 provider 尝试。

背后的诉求不只是修复一次模型调用失败，而是让**无人值守后台任务具备合理的退避与故障隔离能力**，避免单个异常会话持续制造日志噪声。

### 其他需求尚处于早期反馈阶段
- [#7620 DropRouter 内置网关](https://github.com/HKUDS/nanobot/issues/7620)：0 条评论、0 个 👍，反映第三方模型服务接入与模型列表筛选需求。
- [#7618 历史日志 UTF-8 容错](https://github.com/HKUDS/nanobot/issues/7618)：0 条评论、0 个 👍；讨论热度低不等于影响轻，其涉及持久化历史的读写可用性。

**数据限制**：两项 PR 的评论数为 `undefined`，不能视作 0，也无法纳入评论热度排名。

## 4. Bug 与稳定性

以下为基于描述的**相对风险排序**，并非维护者确认的严重级别。

| 优先关注程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：历史读写受阻** | [#7618](https://github.com/HKUDS/nanobot/issues/7618)：`memory/history.jsonl` 中任意一个非法 UTF-8 字节，可能导致 Dream 历史不可读，并阻塞 `append_history`。已有的无效 JSON 行跳过机制不能覆盖该编码错误 | Issue 开放；**所给数据未见关联 fix PR** |
| **中高：后台持续异常重试** | [#7621](https://github.com/HKUDS/nanobot/issues/7621)：失效模型预设对应的空闲会话在每次扫描中重新尝试调用，约每分钟输出异常堆栈。可能持续产生无效请求和日志噪声；实际资源消耗未量化 | Issue 开放；**所给数据未见关联 fix PR** |

**稳定性观察**：两项问题分别暴露了持久化数据边界处理、后台失败恢复策略的薄弱点。目前没有证据表明存在全局服务崩溃、数据丢失或已确认版本回归，不宜扩大解读。

## 5. 功能请求与路线图信号

- **DropRouter 原生接入：需求已提出，尚未见实现。**  
  [#7620](https://github.com/HKUDS/nanobot/issues/7620) 指出，用户目前可通过 `custom` provider 接入，但模型列表同时出现图像、视频模型。核心诉求是更低摩擦的配置流程，以及更适合对话用途的模型发现体验。由于未见配套 PR 或维护者承诺，暂不能判断是否进入下一版本。

- **搜索结果精准定位：已有实现提案，落地信号相对更强。**  
  [#7616](https://github.com/HKUDS/nanobot/pull/7616) 已提交搜索跳转及匹配文本高亮变更，并在描述中声明拟关闭 [#7581](https://github.com/HKUDS/nanobot/issues/7581)，属于 [#7576](https://github.com/HKUDS/nanobot/pull/7576) 的后续工作。在本次可见功能项中，它距离交付更近，但下一版本是否包含仍取决于审查与合并。

## 6. 用户反馈摘要

**未提供评论正文，以下仅从 Issue 描述提炼，不代表评论区共识或总体满意度。**

- **无人使用时，也希望助手安静、可靠地运行。**  
  [#7621](https://github.com/HKUDS/nanobot/issues/7621) 的触发场景是无人打开的空闲会话；报告还指出该会话仅两条消息，其他使用正常默认预设的会话未出现同类表现。痛点在于局部配置错误被后台扫描持续放大。

- **局部文件损坏不应阻断整份历史的使用。**  
  [#7618](https://github.com/HKUDS/nanobot/issues/7618) 反映用户对记忆系统容错性的期待：单字节编码异常不仅影响读取，还阻塞后续追加，影响大于单条记录无法解析。

- **“兼容接入”与“开箱即用”仍有差距。**  
  [#7620](https://github.com/HKUDS/nanobot/issues/7620) 表明 `custom` provider 已能满足基本接入，但用户仍希望获得原生网关配置和更聚焦的模型列表。

现有材料没有明确的正向评价，不能据此推断用户整体满意或不满意。

## 7. 待处理积压与维护提醒

**无法识别长期积压**：本次列出的条目均创建于 2026-12-26，缺少更早的更新时间、维护者响应及历史审查记录，不能将其标记为“长期未响应”。

建议关注以下待处理队列：

1. **优先确认历史读写故障的影响范围与恢复方式**：[#7618](https://github.com/HKUDS/nanobot/issues/7618)。重点是编码异常是否会持续阻断追加，以及如何保留可读记录。
2. **确认后台重试的控制策略**：[#7621](https://github.com/HKUDS/nanobot/issues/7621)。重点是退避、重复日志抑制及异常会话隔离。
3. **核查跨端代码清理的回归覆盖**：[#7622](https://github.com/HKUDS/nanobot/pull/7622)。变更范围较广，应关注“未使用”判断是否覆盖实际入口与构建路径。
4. **推动搜索体验 PR 完成审查闭环**：[#7616](https://github.com/HKUDS/nanobot/pull/7616)。重点验证折叠内容展开、匹配定位及高亮显示的一致性。

**健康度结论**：当前可见活动同时覆盖用户体验和技术债治理，但没有合并、发布或 Bug 关闭记录，尚不足以证明交付速度提升。下一观察窗口最值得关注的是两项稳定性问题是否获得维护者确认，以及待审 PR 能否转化为实际交付。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-27｜统计窗口：过去 24 小时**  
项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> **数据口径**：本日报依据提供的统计及条目摘要编写，包含 30 条 Issue、20 条 PR 明细。未提供完整评论正文、合并/关闭 PR 明细及完整发布说明；以下明确区分“用户报告”“PR 声称的效果”和“已确认交付”。

## 1. 今日速览

过去 24 小时，项目分别有 **50 条 Issue、50 条 PR 更新**，并发布 **2 个 Canary 构建**，开发与反馈活动密集。Issue 更新中有 48 条新开或活跃、2 条关闭；PR 更新中有 43 条待合并、7 条合并或关闭，但后者不能直接视为 7 项功能交付。可见开发重点是 **Desktop/WebApp 性能、多 Agent 网关效率，以及长会话体验**，同时社区集中反馈多端同步、多 Profile、鉴权和上下文管理问题。整体呈现“迭代活跃、稳定性压力明显”的状态，尤其需要关注计费会话释放、远程附件读取和近期上下文压缩回归。[Issues](https://github.com/NousResearch/hermes-agent/issues) · [PRs](https://github.com/NousResearch/hermes-agent/pulls)

## 2. 版本发布

| 版本 | 发布时间 | 已知内容 |
|---|---|---|
| [canary.20261226T205946Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T205946Z-v1.1.1) | 2026-12-26 | 标题标识为 `v1.1.1+canary.20261226T205946Z`；摘要展示 Desktop 下载表，包含 macOS Apple Silicon |
| [canary.20261226T064437Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T064437Z-v1.1.1) | 2026-12-26 | 同属 v1.1.1 Canary 系列；摘要展示 Desktop 下载信息 |

**更新与兼容性判断：**
- 两个发布均为 **Canary 构建，不是两个新的稳定版本**。
- 发布说明被截断，无法确认具体修复、破坏性变更、数据库迁移或配置调整，也不能确认下文待合并 PR 已包含其中。
- **升级建议**：生产环境先核对完整发布说明；多 Profile、远程网关、语音计费和插件隔离用户应优先进行回归验证。此为运维建议，不是已公布的官方迁移要求。[发布页](https://github.com/NousResearch/hermes-agent/releases)

## 3. 项目进展

### 已合并/关闭成果：当前明细不足以核实

汇总显示有 **7 条 PR 合并或关闭**，但展示的 20 条 PR 全部为 `OPEN`，因此无法列出本统计窗口内已交付的重要 PR，也无法区分正常合并与放弃关闭。Issue [#176933](https://github.com/NousResearch/hermes-agent/issues/176933) 的多 Profile API 鉴权问题已关闭，但缺少关闭原因，不能据此认定已有代码修复。

### 在审工作：性能优化形成集中推进方向

以下均为**待合并成果**，性能数字来自 PR 摘要，尚非本日报独立验证：

| 方向 | 代表 PR | 预期价值 |
|---|---|---|
| 长会话渲染 | [#176995](https://github.com/NousResearch/hermes-agent/pull/176995)、[#176994](https://github.com/NousResearch/hermes-agent/pull/176994) | 流式回复避免重算整段历史样式；群聊先显示最新 30 条消息，减少输入与打开聊天时的卡顿 |
| 多 Agent 网关 | [#176984](https://github.com/NousResearch/hermes-agent/pull/176984) | 减少空闲时重复打开数据库，标题称 CPU 使用可降至原来一半以下 |
| WebApp 加载 | [#176980](https://github.com/NousResearch/hermes-agent/pull/176980)、[#176981](https://github.com/NousResearch/hermes-agent/pull/176981) | 静态资源压缩，摘要称下载量约从 16 MB 降至 5 MB；未变插件不再重复下载 |
| Windows 响应性 | [#176975](https://github.com/NousResearch/hermes-agent/pull/176975) | 减少发送消息时文件权限处理造成的多窗口冻结 |
| 请求隔离 | [#176978](https://github.com/NousResearch/hermes-agent/pull/176978) | 防止一个慢请求阻塞其他聊天；当前带有 **`hold`** 标签，不能视为即将交付 |

**进展评估**：候选优化覆盖面较广，能够改善真实使用中的等待和卡顿；但目前更准确的描述是“优化方案集中进入评审”，而非“性能改进已全面落地”。

## 4. 社区热点

可见 Issue 中，最高评论数为 **6 条**；所有展示条目的 👍 均为 0。PR 评论字段为 `undefined`，无法据此排名或判断讨论热度。

| 热点 | 讨论情况 | 背后的诉求 |
|---|---:|---|
| [#176944：非默认 Profile 的移动端用量详情不可用](https://github.com/NousResearch/hermes-agent/issues/176944) | 6 评论，OPEN | 多 Profile 不仅要能聊天，还应具备一致的用量透明度与可观测性 |
| [#176930：Focus 模式仍显示 inline diff](https://github.com/NousResearch/hermes-agent/issues/176930) | 4 评论，OPEN | 用户期望显示开关与产品承诺一致，避免工具输出打断专注 |
| [#176977：Cloudflare Token 脱敏遗漏](https://github.com/NousResearch/hermes-agent/issues/176977) | 3 评论，OPEN | 安全防护需要跟上第三方凭证格式变化 |
| [#176911：远程网关误读同路径附件](https://github.com/NousResearch/hermes-agent/issues/176911) | 3 评论，OPEN | 文件附件应传输用户选中的内容，而不是依赖客户端与服务端路径巧合一致 |
| [#176827：Windows CLI 中文输入错位](https://github.com/NousResearch/hermes-agent/issues/176827) | 3 评论，OPEN | CJK 长文本输入属于基本可用性要求，不能只优化英文短输入 |
| [#176933：多 Profile API Key 持续被拒绝](https://github.com/NousResearch/hermes-agent/issues/176933) | 3 评论，CLOSED | 鉴权配置来源需要明确、可诊断；关闭后的实际解决方式仍待确认 |

## 5. Bug 与稳定性

**以下顺序为基于影响范围的日报关注顺序，不替代仓库 P2/P3 标签。** “未见 fix PR”仅指所提供的 PR 明细中未发现明确对应项。

| 关注级别 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：计费生命周期** | [#176927](https://github.com/NousResearch/hermes-agent/issues/176927)：用户报告 GPT-Live 挂断释放请求因缺少 Cookie 被 401 拒绝，会话仍保持打开并继续计费 | OPEN；未见对应 fix PR |
| **高：远程文件边界** | [#176911](https://github.com/NousResearch/hermes-agent/issues/176911)：Desktop 选中文本文件后仅发送路径，远程网关可能读取自身同路径文件 | OPEN；未见对应 fix PR |
| **高：凭证泄露风险** | [#176977](https://github.com/NousResearch/hermes-agent/issues/176977)：Cloudflare 部分前缀 Token 未被脱敏，可能进入模型上下文与会话存储；报告环境为 v0.23.6 | OPEN；未见对应 fix PR，当前版本影响范围待核实 |
| **高：核心对话不可用** | [#176834](https://github.com/NousResearch/hermes-agent/issues/176834)：Windows skills 目录存在不可遍历 junction 时，系统提示构建失败，每轮在调用模型前即报错 | OPEN；未见对应 fix PR |
| **高：近期上下文回归** | [#176903](https://github.com/NousResearch/hermes-agent/issues/176903)、[#176904](https://github.com/NousResearch/hermes-agent/issues/176904)：报告将问题关联至 #176896，包括隔离插件无法从上下文溢出恢复、旧限制跨模型切换残留等 | OPEN；未见对应 fix PR |
| **较高：审批信息不完整** | [#176956](https://github.com/NousResearch/hermes-agent/issues/176956)、[#176912](https://github.com/NousResearch/hermes-agent/issues/176912)、[#176879](https://github.com/NousResearch/hermes-agent/issues/176879)：分别涉及审批原因截断、脱敏使命令显示失真、确认前草稿缺失 | 均 OPEN；未见对应 fix PR |
| **较高：会话可见性与同步** | [#176882](https://github.com/NousResearch/hermes-agent/issues/176882)：会话从列表消失但消息仍在数据库；[#176855](https://github.com/NousResearch/hermes-agent/issues/176855)：睡眠重连后漏掉其他客户端消息 | OPEN；未见对应 fix PR，不能将前者描述为数据已删除 |
| **中：状态与流式展示** | [#176992](https://github.com/NousResearch/hermes-agent/issues/176992)：重开聊天后上下文用量明显偏小；[#176993](https://github.com/NousResearch/hermes-agent/issues/176993)：切回运行中聊天时步骤重复显示 | OPEN；未见对应 fix PR |
| **中：输入与启动兼容性** | [#176827](https://github.com/NousResearch/hermes-agent/issues/176827)：CJK 输入错位；[#176922](https://github.com/NousResearch/hermes-agent/issues/176922)：插件宿主 bootstrap 顺序导致依赖缺失 | OPEN；未见对应 fix PR |

另有明确的候选修复：[PR #176986](https://github.com/NousResearch/hermes-agent/pull/176986) 处理粘贴二进制下载链接导致发送长时间等待；[PR #176979](https://github.com/NousResearch/hermes-agent/pull/176979) 调整重复触及输出上限后的续写策略。两者仍未合并，且不是上表上下文回归的已确认修复。

## 6. 功能请求与路线图信号

| 方向 | 需求及候选实现 | 判断 |
|---|---|---|
| 实时多模态助手 | [PR #176987](https://github.com/NousResearch/hermes-agent/pull/176987)：Gemini Live 通话中主动共享屏幕，关联提案 #170370 | 有具体实现候选；范围是屏幕输入，**不是桌面控制** |
| 聊天组织 | [PR #176997](https://github.com/NousResearch/hermes-agent/pull/176997)：将聊天拖入新版侧栏项目 | 补齐经典侧栏已有能力，属于明确的交互完善信号 |
| 附件工作流 | [PR #176976](https://github.com/NousResearch/hermes-agent/pull/176976)：记住上次附件选择目录，重启后保留 | 面向连续添加截图、文件等高频操作 |
| 专业领域插件 | [PR #176989](https://github.com/NousResearch/hermes-agent/pull/176989)：引入 Glass and Grain 摄影资料技能与只读 MCP | 插件生态继续向垂直知识工具扩展；使用时需了解参数会发送至外部服务 |
| 外部进程调用 | [Issue #176914](https://github.com/NousResearch/hermes-agent/issues/176914)：询问如何从 macOS 本地进程调用 Desktop 现有 Agent/Profile | 暴露自动化集成与公开调用契约的文档缺口，未见对应实现 PR |

**下一版本信号**：性能与交互优化已有大量开放 PR，较单纯需求讨论更接近交付，但缺少里程碑与维护者承诺，不能确定纳入哪个版本。[待合并 PR](https://github.com/NousResearch/hermes-agent/pulls)

## 7. 用户反馈摘要

**未提供评论正文，以下仅依据 Issue 描述提炼，不能视为评论区共识或满意度调查。**

- **用户已在进行跨端协作，而非单端试用。** Desktop、Mobile 和远程网关共享同一会话时，重连缺消息、重复步骤、图片点击行为异常会破坏体验连续性。[#176855](https://github.com/NousResearch/hermes-agent/issues/176855) · [#176993](https://github.com/NousResearch/hermes-agent/issues/176993) · [#176926](https://github.com/NousResearch/hermes-agent/issues/176926)
- **高级部署用户要求状态可解释。** 多 Profile 用量缺失、API Key 来源不清、Codex 刷新成功后仍提示过期，说明“配置成功”与“界面反馈正确”之间仍有断层。[#176944](https://github.com/NousResearch/hermes-agent/issues/176944) · [#176933](https://github.com/NousResearch/hermes-agent/issues/176933) · [#176874](https://github.com/NousResearch/hermes-agent/issues/176874)
- **长文本与长会话是实际工作负载。** 中文 CLI 输入问题和 Focus 模式失效，反映用户希望减少干扰并可靠处理复杂输入；长历史性能 PR 则回应了另一类体验瓶颈。[#176827](https://github.com/NousResearch/hermes-agent/issues/176827) · [#176930](https://github.com/NousResearch/hermes-agent/issues/176930) · [PR #176994](https://github.com/NousResearch/hermes-agent/pull/176994)
- **授权前看清内容、结束后停止计费，是信任底线。** 审批卡信息不完整与语音挂断失效，比普通界面瑕疵更容易影响用户继续使用的意愿。[#176956](https://github.com/NousResearch/hermes-agent/issues/176956) · [#176927](https://github.com/NousResearch/hermes-agent/issues/176927)

当前数据没有足够明确的正面评价，不能推断用户整体满意或满意度上升。

## 8. 待处理积压

**无法认定“长期未响应”条目**：展示条目的创建日期均为 12 月 26—27 日，且缺少维护者响应记录、历史等待时长。以下应视为优先跟进清单，而非长期积压排名。

1. **先闭环计费与安全边界问题**：确认影响版本、复现情况、负责人及临时措施，重点是 [#176927](https://github.com/NousResearch/hermes-agent/issues/176927)、[#176911](https://github.com/NousResearch/hermes-agent/issues/176911)、[#176977](https://github.com/NousResearch/hermes-agent/issues/176977)。
2. **统一处理同源上下文回归**：对 [#176903](https://github.com/NousResearch/hermes-agent/issues/176903) 与 [#176904](https://github.com/NousResearch/hermes-agent/issues/176904) 建立关联回归测试，覆盖插件隔离、模型切换与溢出恢复。
3. **澄清关键 PR 的阻塞原因**：[PR #176978](https://github.com/NousResearch/hermes-agent/pull/176978) 影响跨聊天响应性，但仍处于 `hold`，值得公开解除条件。
4. **补全关闭与发布可追溯性**：为已关闭的 [#176933](https://github.com/NousResearch/hermes-agent/issues/176933) 明确解决路径，并在 [Releases](https://github.com/NousResearch/hermes-agent/releases) 中清晰对应修复版本，避免用户把 Canary 发布误当作相关问题已解决。

**总体判断：项目开发活跃、优化方向贴近实际负载，但交付可验证性与稳定性闭环仍需加强。下一阶段应优先证明“修复已合并、构建已包含、关键场景已回归”，而不只是增加候选改进数量。**

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-27｜统计口径：所提供的过去 24 小时数据**

> **数据说明**：项目指定仓库为 [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)，但提供的 PR 链接标识均指向 `nanocoai/nanoclaw`。下文按原始数据中的仓库标识生成 PR 链接，仓库归属关系有待核实。所有 PR 的评论数均为 `undefined`，不能按零评论处理。

## 1. 今日速览

今日记录到 **5 条 PR 更新，全部处于待合并状态**；没有 Issue 更新、PR 合并或关闭，也没有新版本发布。变更以维护为主，包括 **3 项缺陷修复、1 项代理镜像更新和 1 项安装文档修正**。修复重点集中在消息处理时序、审批命令匹配和 Teams 文件投递，体现出对个人助手实际运行可靠性的关注。整体呈现“**有贡献输入、暂无合并交付**”的状态，但仅凭单日窗口无法判断维护响应速度或长期健康趋势。参见 [PR 列表](https://github.com/nanocoai/nanoclaw/pulls)。

## 2. 项目进展

**今日没有已合并或关闭的重要 PR，不能将以下变更视为已经落地。** 当前进展主要体现在修复方案和维护更新进入待审队列：

| 方向 | 待合并进展 | 预期价值 |
|---|---|---|
| 核心会话 | [#4768](https://github.com/nanocoai/nanoclaw/pull/4768)：按消息接收时间而非平台时间判断新鲜度 | 避免延迟送达的消息尚待回复时，容器被空闲停止机制终止 |
| 审批交互 | [#4767](https://github.com/nanocoai/nanoclaw/pull/4767)：修正 `/reject-with-reason` 匹配 | 避免用户必须输入带省略号的命令才能完成操作 |
| Teams 投递 | [#4765](https://github.com/nanocoai/nanoclaw/pull/4765)：原线程删除后的带说明文件投递回退 | 改善定时回复在目标线程失效时的交付可靠性 |
| 镜像维护 | [#4766](https://github.com/nanocoai/nanoclaw/pull/4766)：更新加固镜像映射 | 将 `v2026.11.0` 对应镜像更新为带时间戳的构建 |
| 安装文档 | [#4769](https://github.com/nanocoai/nanoclaw/pull/4769)：修正 `setup.sh` 文件头注释 | 消除注释与现有安装脚本分工之间的不一致 |

**推进程度**：修复准备层面有所推进，发布和主干交付层面暂无可确认增量。

## 3. 社区热点

**现有数据不足以评出“讨论最活跃”的议题**：没有 Issue 更新，PR 评论数缺失，且 5 条 PR 的 👍 均为 0。以下是按影响范围筛选的关注点，而非热度排名：

- **异步消息与容器生命周期的协调**：[#4768](https://github.com/nanocoai/nanoclaw/pull/4768) 反映平台消息时间与实际到达时间可能不一致，底层诉求是助手在延迟投递场景下仍能可靠应答。
- **审批操作应符合直觉**：[#4767](https://github.com/nanocoai/nanoclaw/pull/4767) 涉及 WhatsApp、iMessage，说明展示文案中的标点不应成为命令输入的隐性要求。
- **失效线程下的消息交付**：[#4765](https://github.com/nanocoai/nanoclaw/pull/4765) 面向定时任务执行时原线程已删除的场景，核心诉求是保留投递能力，而非反复尝试无效目标。

## 4. Bug 与稳定性

以下为**基于 PR 摘要的初步影响排序**，不是项目官方严重性评级；三项均已有 fix PR，但尚未合并。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| 较高 | **延迟消息可能遭遇容器过早停止**：以平台时间判断新鲜度，可能无法为晚到消息保留正常应答窗口 | [#4768，OPEN](https://github.com/nanocoai/nanoclaw/pull/4768) |
| 中 | **Teams 原线程删除后，带文本和文件的定时回复投递异常**：摘要指出旧逻辑可能错误判断文件上传状态并重试已删除线程 | [#4765，OPEN](https://github.com/nanocoai/nanoclaw/pull/4765) |
| 中 | **拒绝理由命令匹配异常**：用户输入 `/reject-with-reason` 时，可能因缺少展示标签中的 `…` 而无法匹配 | [#4767，OPEN](https://github.com/nanocoai/nanoclaw/pull/4767) |

此外，[#4766](https://github.com/nanocoai/nanoclaw/pull/4766) 更新了标注为加固镜像的引用，但数据未说明具体漏洞、补丁或验证结果，**不宜据此推断存在已披露安全事件**。本次数据也未提供崩溃报告或明确的回归引入版本。

## 5. 功能请求与路线图信号

今日没有可确认的新增功能请求，现有信号主要指向**稳定性维护，而非能力扩张**：

- **多渠道边界场景完善**：WhatsApp、iMessage 和 Teams 相关修复同时出现，说明跨渠道操作一致性与交付可靠性是当前贡献方向。参见 [#4767](https://github.com/nanocoai/nanoclaw/pull/4767)、[#4765](https://github.com/nanocoai/nanoclaw/pull/4765)。
- **核心运行可靠性**：消息新鲜度判断修复涉及主机会话行为，是值得优先审查的维护候选。参见 [#4768](https://github.com/nanocoai/nanoclaw/pull/4768)。
- **持续镜像维护**：机器人提交说明存在自动化镜像刷新活动，但单次更新不足以证明固定维护频率。参见 [#4766](https://github.com/nanocoai/nanoclaw/pull/4766)。

这些变更可能成为后续维护版本的候选内容，但**没有里程碑、合并记录或发布说明支持其必然进入下一版本**。

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论，无法提供真实用户评价、满意度或投诉频次。** 只能从修复描述中识别以下使用痛点，不能将其视为用户原话：

- 延迟消息场景下，需要助手仍能完成应答：[#4768](https://github.com/nanocoai/nanoclaw/pull/4768)。
- 聊天审批场景下，希望直接输入自然可见的命令，无须补充特殊标点：[#4767](https://github.com/nanocoai/nanoclaw/pull/4767)。
- Teams 定时投递场景下，希望原线程删除后仍能将文本和文件送达频道：[#4765](https://github.com/nanocoai/nanoclaw/pull/4765)。

## 7. 待处理积压

**本次数据无法识别长期未响应的积压项。** 5 条 PR 均创建于 2026-12-26，且没有提供首次响应时间、审查记录或更早的未关闭事项。

建议维护者优先关注：

1. **审查核心消息时序修复**，重点验证晚到消息与空闲停止之间的交互：[#4768](https://github.com/nanocoai/nanoclaw/pull/4768)。
2. **补足渠道边界场景验证**，覆盖删除线程后的文件投递，以及不带省略号的审批命令输入：[#4765](https://github.com/nanocoai/nanoclaw/pull/4765)、[#4767](https://github.com/nanocoai/nanoclaw/pull/4767)。
3. **核对镜像更新依据与文档准确性**，分别确认镜像验证结果及安装流程描述：[#4766](https://github.com/nanocoai/nanoclaw/pull/4766)、[#4769](https://github.com/nanocoai/nanoclaw/pull/4769)。

**健康度结论：** 当日有持续维护输入，且修复目标贴近实际运行场景；但暂无合并、发布和可用讨论数据，尚不足以评价交付效率、社区参与深度或问题消化能力。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报
**日期：2026-12-27**  
**项目：[nearai/ironclaw](https://github.com/nearai/ironclaw)**

> 统计口径：基于所提供的过去 24 小时数据。唯一 Issue 的创建、更新时间均标为 2026-12-26；本文按其被纳入本次统计窗口处理，不推断具体时区或额外活动。

## 1. 今日速览

过去 24 小时，IronClaw 有 **1 条 Issue 更新、0 条 PR 更新、0 个新版本发布**，可见开发与社区活动量偏低。唯一新增信号是用户请求提供私密安全报告渠道，称在 **1.4.1 的 Reborn runtime** 上复现了一个安全问题，但未公开技术细节。目前没有足够信息确认漏洞性质、严重程度或影响范围，也未看到关联修复 PR。今日项目健康度最值得关注的是**安全报告接收机制是否畅通**，而非已确认的代码稳定性退化。  
来源：[Issue #8184](https://github.com/nearai/ironclaw/issues/8184)

## 2. 项目进展

- **本统计窗口内未观察到代码交付进展。** PR 更新、合并和关闭数量均为 0，因此无法确认有新功能落地或缺陷修复完成。这仅反映本次提供的数据，不代表仓库没有提交或其他开发活动。  
  链接：[项目 PR 列表](https://github.com/nearai/ironclaw/pulls)

## 3. 社区热点

### #8184：用户请求私密安全报告渠道
- **状态与热度：** OPEN；作者 `90ICEDA`；评论 **0**、👍 **0**。这是窗口内唯一 Issue，但尚未形成讨论热度。
- **核心诉求：** 报告者希望维护者提供非公开的安全问题提交方式。据其描述，仓库缺少 `SECURITY.md`，未启用 GitHub 私密漏洞报告功能，既有询问渠道的 Issue #6000 也仍处于开放状态。
- **分析：** 诉求重点不是公开披露漏洞，而是建立可用的协调披露入口。若描述属实，渠道缺口可能延缓问题核实与修复协作；不能据此判断漏洞已经被利用。

链接：[Issue #8184](https://github.com/nearai/ironclaw/issues/8184)

## 4. Bug 与稳定性

| 优先关注项 | 已知情况 | 严重程度 | 修复状态 |
|---|---|---|---|
| Reborn runtime 潜在安全问题 | 报告者称在 1.4.1 上复现；未提供公开技术细节、触发条件或影响范围 | **待评估**，不宜直接定为高危或严重漏洞 | 提供的数据中未见 fix PR |

**判断：** 这是需要优先接收和分诊的安全报告线索，而非已验证漏洞。本窗口内没有其他崩溃、回归或普通 Bug 报告，不能由此推断整体稳定性改善或恶化。  
链接：[Issue #8184](https://github.com/nearai/ironclaw/issues/8184)

## 5. 功能请求与路线图信号

- **明确需求：建立私密安全报告入口。** 可考虑补充 `SECURITY.md`、启用 GitHub 私密漏洞报告，或公布受监控的安全联系渠道。这属于安全治理与维护流程需求，不是运行时功能扩展。  
  链接：[Issue #8184](https://github.com/nearai/ironclaw/issues/8184)
- **下一版本信号不足。** 当前没有关联 PR、维护者承诺或版本计划，不能判断潜在修复是否会进入下一版本；报告渠道建设本身通常也不必等待软件发版。  
  链接：[项目 PR 列表](https://github.com/nearai/ironclaw/pulls)

## 6. 用户反馈摘要

*本次没有 Issue 评论，以下仅提炼 Issue 正文中的反馈。*

- **使用场景：** 报告者称已在 1.4.1 的 Reborn runtime 上复现安全问题，希望私下提交报告。
- **实际痛点：** 缺乏清晰、可用的私密报告入口，阻碍了报告交付。
- **反馈边界：** 没有关于性能、易用性或整体满意度的可用反馈；也无法从单一报告推断广泛用户意见。

链接：[Issue #8184](https://github.com/nearai/ironclaw/issues/8184)

## 7. 待处理积压

| 事项 | 当前信号 | 建议关注 |
|---|---|---|
| **#6000：安全报告方式询问** | 据 #8184 作者描述，自 7 月起仍处于开放状态；本次未提供其正文和回复记录，不能确认是否长期无人响应 | 核查已有回复和处置状态，统一并公开安全报告指引 |
| **#8184：新安全报告待接收** | 当前 OPEN、0 评论；尚不属于长期积压，但具有时效性 | 优先确认私密接收方式，再进行影响评估与修复分诊，避免要求报告者公开敏感细节 |

链接：[Issue #6000](https://github.com/nearai/ironclaw/issues/6000) · [Issue #8184](https://github.com/nearai/ironclaw/issues/8184)

---

**综合判断：** 今日可见活跃度较低，无新增交付证据。最明确的维护优先项是接通并确认安全报告渠道；在获得私密报告和完成核实前，不宜对漏洞严重性或项目整体安全性作进一步结论。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报｜2026-12-27

> 项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)  
> 统计口径：依据所提供的过去 24 小时数据；所列条目的创建、更新时间均为 2026-12-26，未提供时区及评论正文。以下区分用户报告、待合并实现与已交付成果。

## 1. 今日速览

过去 24 小时，项目有 **2 条 Issue、1 条 PR 更新**，均处于开放状态，无 Issue 关闭、PR 合并或新版本发布，整体呈现**低量、议题集中的活跃状态**。主要进展是原生新建会话的 Git worktree 支持：功能诉求已有对应 PR，但尚未合并或交付。稳定性方面，新增 Windows 手机远程控制不可用报告，疑似与网络工作进程内存硬限制有关，值得优先核实。当前样本能看到需求向实现推进的迹象，但不足以判断长期维护效率或整体质量趋势。  
来源：[Issues](https://github.com/netease-youdao/LobsterAI/issues) · [PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596) · [Issue #3594](https://github.com/netease-youdao/LobsterAI/issues/3594)

## 2. 项目进展

**今日无已合并或已关闭的重要 PR，尚无可确认的交付增量。** 当前推进集中在以下待合并功能：

| 进展 | 内容与价值 | 当前边界 |
|---|---|---|
| [PR #3596：原生新会话支持 Git worktree](https://github.com/netease-youdao/LobsterAI/pull/3596) | 在首页会话输入区的“+”菜单中加入 **Worktree** 选项，面向以 Git 仓库为工作目录的新会话，降低创建隔离工作环境的操作成本 | 仍为 OPEN；需启用官方 `@deepseek-ai/dsh-experimental-forge-bundle`。未提供评审、CI 或测试结果，不能视为已可用 |

**推进程度判断：** worktree 需求已从问题描述进入提交实现阶段，但尚未跨过评审、合并与发布环节；本期应记为“实现推进”，而非“功能交付”。  
来源：[Issue #3595](https://github.com/netease-youdao/LobsterAI/issues/3595) · [PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596)

## 3. 社区热点

### ① 原生会话与 worktree 集成：本期讨论最多
[Issue #3595](https://github.com/netease-youdao/LobsterAI/issues/3595)｜**3 条评论、0 个 👍**  
对应实现：[PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596)

用户反馈：启用官方 DSH 插件后，Host 侧 worktree 服务、相关工具及变更请求服务能够加载，但原生新建会话界面缺少直接使用独立 worktree 的入口。

背后的核心诉求是**把插件已有能力接入主工作流**，减少用户在会话、仓库与工作树之间手动衔接的成本。该议题在本期评论数最多，但互动规模仍小，不宜据此推断广泛社区共识。

### ② Windows 远程控制不可用：功能阻断型反馈
[Issue #3594](https://github.com/netease-youdao/LobsterAI/issues/3594)｜**1 条评论、0 个 👍**

报告者称，Windows x64 上账号登录与 LLM 智能体任务正常，但手机远程控制持续显示“远程服务暂不可用 · 当前设备”。该反馈指向**核心智能体功能可用、跨设备控制链路不可用**的局部故障。

> PR #3596 的评论数在源数据中为 `undefined`，因此不纳入评论热度比较。

## 4. Bug 与稳定性

| 优先级 | 问题及影响 | 报告中的原因线索 | Fix PR 状态 |
|---|---|---|---|
| **高：特定平台功能阻断** | [#3594：Windows 远程服务不可用](https://github.com/netease-youdao/LobsterAI/issues/3594)。报告者的手机远程控制持续不可用；登录与 LLM 任务不受影响 | 标题指出网络工作进程首次心跳时 RSS 约 **260 MiB**，超过硬编码的 **192 MiB** 限制；摘要描述该子进程被终止 | **所提供数据中未见对应修复 PR** |

**维护建议：** 优先复现 Windows x64 首次心跳场景，核实内存阈值与子进程退出之间的因果关系，并检查是否存在持续重启或恢复失败。当前信息来自单条报告，尚不能确认影响范围、是否为回归，以及根因是否已获维护者验证。  
来源：[Issue #3594](https://github.com/netease-youdao/LobsterAI/issues/3594)

## 5. 功能请求与路线图信号

### 原生新建会话支持独立 Git worktree
需求：[Issue #3595](https://github.com/netease-youdao/LobsterAI/issues/3595)  
实现：[PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596)

- **用户需求：** 选择 Git 项目作为工作目录后，可直接让新会话运行在独立 worktree 中，适用于需要隔离代码变更的任务。
- **实现方向：** 在原生会话入口增加 Worktree 选项，并以启用官方 DSH 插件为前提，复用现有能力。
- **路线图信号：** 相比仅有需求的条目，该功能已有对应实现，具备近期候选价值；但**没有证据确认会纳入下一版本**。
- **合并前关注点：** 建议确认未启用插件时的入口行为、非 Git 目录处理、创建失败提示，以及会话与 worktree 的生命周期是否一致。这些是待验证事项，并非已报告缺陷。

## 6. 用户反馈摘要

**数据限制：未提供评论正文，无法从评论中提炼或引用真实观点。** 以下仅依据 Issue 描述归纳：

| 场景 | 可确认的痛点 | 已正常工作的部分 |
|---|---|---|
| Git 项目中的智能体编码会话 | 插件服务可加载，但原生新会话入口无法直接选择独立 worktree，工作流衔接不足 | 报告者确认部分插件 Host 服务能够正常加载；这不等同于满意度评价。[#3595](https://github.com/netease-youdao/LobsterAI/issues/3595) |
| Windows 电脑配合手机远程控制 | 远程控制持续不可用，妨碍跨设备使用 | 报告者称登录和 LLM 智能体任务正常，故障未覆盖全部功能。[#3594](https://github.com/netease-youdao/LobsterAI/issues/3594) |

本期反馈共同指向：除了底层能力，**原生入口的完整性与特定平台运行可靠性**也直接影响实际使用体验。

## 7. 待处理积压

**当前数据无法识别长期未响应积压。** 所列条目均于 2026-12-26 创建，且缺少维护者回复、历史活动和评审状态，不应将其标记为长期搁置。

建议后续跟踪：

- **优先确认 Windows 远程服务故障：** 补充复现结果、影响版本和修复负责人，避免功能阻断问题持续悬置。[Issue #3594](https://github.com/netease-youdao/LobsterAI/issues/3594)
- **推进 worktree PR 评审与验收：** 明确插件依赖、失败处理和测试覆盖，确认是否具备合并条件。[PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596)
- **保持需求与实现关联：** 在实现通过验收后更新原需求状态，避免 PR 推进与 Issue 跟踪脱节。[Issue #3595](https://github.com/netease-youdao/LobsterAI/issues/3595)

**总体健康度结论：** 本期有明确的需求到实现推进信号，但暂无已交付成果；最值得优先处理的是 Windows 远程控制阻断。由于样本量小、缺少评审与历史响应数据，尚不足以对项目长期健康度作出强结论。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-12-27

> 统计口径：基于所提供的过去 24 小时 GitHub 数据。唯一 Issue 的创建与更新时间均标注为 2026-12-26；因缺少具体时间与时区，以下将其视为本次统计窗口内的记录，不认定为 12 月 27 日新建。

## 1. 今日速览

过去 24 小时，Moltis 有 **1 条 Issue 更新、0 条 PR 更新、0 个新版本发布**，可见协作活跃度较低。唯一反馈聚焦于通过 `spawn_agent` 创建的子智能体无法使用 MCP 工具，涉及多智能体任务执行中的工具可用性。目前该问题仍处于开放状态，暂无评论，所提供数据中也未见对应修复 PR。单日样本有限，尚不足以判断项目长期维护节奏或整体稳定性趋势。

相关链接：[项目仓库](https://github.com/moltis-org/moltis) · [Issue #1427](https://github.com/moltis-org/moltis/issues/1427)

## 2. 项目进展

### 本窗口未见可确认的代码交付

- **合并/关闭 PR：0 条**，没有可据此确认已落地的功能或修复。
- 今日可见进展主要是新增了一个明确的问题线索：子智能体执行场景中的 MCP 工具可用性。
- **进展评估：问题发现阶段，尚无可验证的修复落地。** PR 数据不覆盖所有代码提交，因此不能据此断言项目完全没有开发活动。

相关链接：[PR 列表](https://github.com/moltis-org/moltis/pulls) · [问题 #1427](https://github.com/moltis-org/moltis/issues/1427)

## 3. 社区热点

### 唯一可见议题：子智能体无法使用 MCP 工具

[Issue #1427 — MCP tools are unavailable to subagents spawned via `spawn_agent`](https://github.com/moltis-org/moltis/issues/1427)

| 指标 | 当前状态 |
|---|---|
| 提交者 | IlyaBizyaev |
| 状态 | OPEN |
| 评论 | 0 |
| 👍 | 0 |
| 创建 / 更新日期 | 2026-12-26 |

**诉求分析：** 用户希望通过 `spawn_agent` 委派任务后，子智能体仍能获得任务所需的 MCP 工具。这反映出多智能体工作流对工具可用性及权限边界清晰度的需求。

**热度判断：** 该问题是本窗口唯一议题，但尚无评论或反应，不能认定为广泛关注的社区热点。其值得关注的原因主要在于所涉及的工作流，而非讨论规模。

## 4. Bug 与稳定性

### 潜在中等影响：`spawn_agent` 子智能体的 MCP 工具不可用

- **问题：** 报告者称，通过 `spawn_agent` 创建的子智能体无法使用 MCP 工具。
- **潜在影响：** 依赖 MCP 工具完成外部信息访问或操作的委派任务可能受阻；是否影响全部 MCP 服务、配置或部署环境，当前无法确认。
- **严重程度：** 暂按“特定工作流可能受阻”关注，属于分析性分级，并非维护者确认的严重等级。现有材料未显示崩溃、数据丢失或安全事件。
- **确认程度：** 报告者勾选了使用最新版及已检索既有问题；但所给摘要未包含完整复现步骤、日志或维护者确认。
- **Fix PR：** 所提供数据中未见关联修复 PR。
- **建议优先核实：** 最小复现、受影响版本与配置，以及该行为属于缺陷还是预期的工具隔离策略。

链接：[Bug #1427](https://github.com/moltis-org/moltis/issues/1427)

## 5. 功能请求与路线图信号

本窗口**没有明确的新功能请求，也没有 PR 可用于判断下一版本范围**。

从现有 Bug 可提炼出的产品信号是：用户期待多智能体委派不只是传递任务描述，也能明确处理子智能体所需的工具访问能力。后续值得观察维护者是否会澄清工具继承、显式授权或隔离规则；这只是需求信号，**不是已确认路线图，也无证据表明会纳入下一版本**。

链接：[需求信号来源：Issue #1427](https://github.com/moltis-org/moltis/issues/1427)

## 6. 用户反馈摘要

由于该 Issue **尚无评论**，无法从评论区提炼用户共识或满意度；以下仅基于标题与已提供摘要：

- **可识别痛点：** 子智能体的 MCP 工具可用性不符合报告者预期。
- **可识别场景：** 使用 `spawn_agent` 委派任务，并期望子智能体调用 MCP 工具。
- **尚不明确：** 具体业务任务、失败频率、报错内容、是否存在替代操作，以及对实际使用的阻断程度。

链接：[用户报告 #1427](https://github.com/moltis-org/moltis/issues/1427)

## 7. 待处理积压

### 当前需分诊，不宜认定为长期积压

[Issue #1427](https://github.com/moltis-org/moltis/issues/1427) 仍开放且暂无评论，建议维护者优先确认复现条件，并说明子智能体的预期工具访问行为。该问题创建时间较近，**不能因暂无回复就判断为长期未响应或维护滞后**。

本次数据没有提供历史 Issue/PR 的年龄、最后维护者回复或阻塞状态，因此无法识别长期积压项。后续健康度跟踪宜关注该问题的首次响应时间、复现确认及修复 PR 关联情况。

---

**综合判断：** 今日呈现“低活动量、单一缺陷反馈、无可见交付”的状态。最值得跟进的是 MCP 工具在子智能体中的可用性问题能否及时完成分诊；当前证据不足以判断其影响面，也不足以对项目长期健康度作出负面结论。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-12-27｜统计范围：所提供的过去 24 小时数据**

> **数据口径说明：**本次数据以 CoPaw 名义提供，但条目均指向 `agentscope-ai/QwenPaw`，下文按原始条目链接引用，不据此推断项目更名或迁移。条目更新时间均标记为 2026-12-26，日报沿用所给统计窗口。PR 的 `CLOSED` 状态不等同于已合并。

## 1. 今日速览

过去 24 小时共记录 **3 条 Issue 更新、9 条 PR 更新，无新版本发布**，开发活动主要集中在长会话上下文、渠道交互和运行可靠性。9 条 PR 中，**3 条仍开放、6 条已关闭**；已关闭条目全部带有 `Close-and-review-later` 标签，当前数据不足以确认任何一条已合并。最明确的问题修复链路是用户内联媒体导致会话卡顿的 [Issue #9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) 与对应的 [PR #9509](https://github.com/agentscope-ai/QwenPaw/pull/9509)。整体呈现出**代码提案活跃、实际交付尚待确认、用户讨论量有限**的状态，稳定性治理是当前最突出的主题。

## 2. 项目进展

### 已关闭的重要 PR：有方案沉淀，不能视为已经交付

以下 6 条 PR 均为 `CLOSED`，并带有 `Close-and-review-later` 标签。其价值主要体现在暴露问题与提出实现方案，是否被其他提交吸收、是否重新开启审查，仍需维护者说明。

| 方向 | PR 与拟解决的问题 | 进展判断 |
|---|---|---|
| 飞书消息体验 | [#9504](https://github.com/agentscope-ai/QwenPaw/pull/9504)：在非流式回复中暴露 `channel.text_merge.v1` 能力，处理工具调用迭代间文本被拆成多条消息、反复通知的问题 | 面向移动端通知噪声的改进提案，尚不能确认可用 |
| 压缩可观测性 | [#9503](https://github.com/agentscope-ai/QwenPaw/pull/9503)：暴露上下文压缩阈值比较及压缩结果 | 有助于诊断“压缩触发太晚”，尚未确认落地 |
| 压缩决策 | [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502)：将判断重点由内容“是否相关”改为“是否可丢弃” | 试图改善冗余上下文的清理决策，效果仍待验证 |
| 摘要生成可靠性 | [#9499](https://github.com/agentscope-ai/QwenPaw/pull/9499)：为延续摘要生成中的限流、连接重置、服务端 5xx 等临时错误增加重试 | 目标是避免临时故障导致本轮摘要无法更新 |
| 凭据保护 | [#9498](https://github.com/agentscope-ai/QwenPaw/pull/9498)：默认掩码显示 `qwenpaw env list` 中持久化的环境变量值 | 涉及 API Key 终端暴露风险，建议优先明确后续处置 |
| 插件自恢复 | [#9497](https://github.com/agentscope-ai/QwenPaw/pull/9497)：启动时对丢失的插件依赖进行一次自修复 | 针对容器重建、运行时升级后插件持续失败的问题 |

### 仍开放的推进项

- **上下文体积治理：**[#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509) 拟折叠已完成轮次中用户消息的内联媒体，与 [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) 直接对应。
- **MCP 交互能力：**[#9501](https://github.com/agentscope-ai/QwenPaw/pull/9501) 拟让现代 HTTP 客户端响应 MRTR `input_required` 轮次，解决相关交互式工具无法使用的问题。
- **技能诊断体验：**[#9500](https://github.com/agentscope-ai/QwenPaw/pull/9500) 拟对 `SKILL.md` frontmatter 解析失败发出警告，替代静默回退。

**整体推进评估：**本窗口形成了多项针对性方案，但没有足够证据将其计为已交付功能或修复。当前进展更接近“问题识别与实现准备”，而非“版本能力扩充”。

## 3. 社区热点

**没有可确认的单一讨论热点。**3 条 Issue 均为 **1 条评论、0 个赞**；PR 评论数为 `undefined`，属于缺失数据，不能按零计算，也无法据此排名。

| 议题 | 互动数据 | 背后诉求 |
|---|---|---|
| [#9508：内联媒体导致长会话卡顿](https://github.com/agentscope-ai/QwenPaw/issues/9508) | 1 评论、0 赞；已有开放修复 PR | 用户希望长期运行、包含多媒体的会话在接近压缩阈值时仍保持可用 |
| [#9506：移动 Web 登录循环](https://github.com/agentscope-ai/QwenPaw/issues/9506) | 1 评论、0 赞 | 用户需要移动入口正确保持云账号登录状态，而非认证后反复返回登录页 |
| [#9505：长会话历史滚动跳转](https://github.com/agentscope-ai/QwenPaw/issues/9505) | 1 评论、0 赞 | 用户希望稳定回看跨多日对话，不因历史窗口边界而丢失阅读位置 |

**主题信号：**两条 Issue 直接涉及长会话体验，说明持续使用中的上下文管理和历史浏览值得集中跟踪；但样本较小，尚不足以推断影响范围。

## 4. Bug 与稳定性

以下为依据影响进行的建议排序，**并非维护者官方严重等级**。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：入口阻断** | [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506)：移动 Web `/m` 邮箱登录成功后仍循环返回登录页面；报告称主站保持登录 | 所给数据中未见对应 fix PR |
| **高：会话可用性** | [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508)：用户消息中的 base64 媒体在整轮淘汰前持续保留，可能使长会话在压缩阈值附近卡顿或停滞 | 已有 [#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509)，仍开放 |
| **中：历史浏览异常** | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505)：Windows Desktop `2.3.1.post1` 中，向上浏览跨多日会话时跳回历史窗口边界 | 所给数据中未见对应 fix PR；描述含“仍然”，不能直接认定为该版本新引入的回归 |

**另需优先核实的安全隐患：**[#9498](https://github.com/agentscope-ai/QwenPaw/pull/9498) 描述 `env list` 将解密后的环境变量原值输出到终端，可能使凭据进入滚屏、会话日志或录屏。相关 PR 已关闭，**不能据此认定风险已消除**。

本窗口未提供明确的进程崩溃报告。

## 5. 功能请求与路线图信号

本批 Issue 均为故障报告，**没有独立的新功能请求**。以下方向来自 PR，而非已公布路线图：

- **MCP 交互式工具支持：**[#9501](https://github.com/agentscope-ai/QwenPaw/pull/9501) 仍开放，是当前较明确的能力扩展候选；实际纳入版本仍取决于审查、测试与合并。
- **技能加载可诊断性：**[#9500](https://github.com/agentscope-ai/QwenPaw/pull/9500) 仍开放，改动聚焦配置错误提示，可能改善技能作者和部署者的排障效率。
- **多媒体长会话治理：**[#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509) 有明确 Issue 对应，是近期稳定性修复候选。
- **渠道体验与运行自恢复：**飞书文本合并 [#9504](https://github.com/agentscope-ai/QwenPaw/pull/9504)、插件依赖自修复 [#9497](https://github.com/agentscope-ai/QwenPaw/pull/9497) 均已关闭并标记稍后审查，暂不宜纳入下一版本预期。

## 6. 用户反馈摘要

**数据未包含评论正文，因此无法从评论中提炼立场或满意度。**以下仅依据 Issue 描述归纳：

- **长期多媒体会话：**用户遇到的是接近压缩阈值时的实际卡顿，而不仅是上下文占用偏高，核心诉求是持续可用性。[#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508)
- **移动端访问：**主站登录正常、移动入口循环登录，使用户需要重复认证却仍无法进入，反映出跨入口登录体验不一致。[#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506)
- **桌面端历史回看：**用户升级后仍遇到历史滚动跳转，说明其痛点具有持续性，修复验证应覆盖跨多日长会话，而非只测试短对话。[#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505)

当前没有足够材料支持正向满意度结论，也不能将少量故障反馈泛化为整体用户评价。

## 7. 待处理积压与维护建议

本批条目均创建于 2026-12-26，**无法识别真正“长期未响应”的积压**；评论作者和内容也未提供，不能判断维护者是否已经回应。建议优先跟踪：

1. **核实凭据掩码是否以其他方式落地。**为已关闭的 [#9498](https://github.com/agentscope-ai/QwenPaw/pull/9498) 补充替代提交、后续 PR 或关闭原因，避免安全相关问题失去追踪。
2. **补齐移动登录问题的诊断与归属。**对 [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) 收集浏览器、认证状态等复现信息，并明确负责人。
3. **推进长会话修复的验证闭环。**审查 [#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509)，验证媒体折叠后的上下文体积与行为正确性，同时补充 [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) 的跨多日历史滚动测试。
4. **明确“关闭、稍后审查”的承接机制。**对 [#9503](https://github.com/agentscope-ai/QwenPaw/pull/9503)、[#9499](https://github.com/agentscope-ai/QwenPaw/pull/9499) 等条目给出后续去向，减少提案关闭后无人接续的风险。

**健康度结论：**项目当前能持续产出针对真实使用问题的方案，但本窗口尚未形成可确认的合并或发布成果。下一步最值得关注的是：开放修复能否完成验证与合并，以及已关闭提案能否获得清晰的后续处置。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-27｜项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> **统计口径**：依据提供的过去 24 小时快照；部分记录更新日期为 12 月 26 日。PR 总计 36 条，但仅提供其中 20 条明细；评论数为 `undefined`，不能据此判断讨论热度。以下严格区分“待合并修复”与“已落地进展”。

## 1. 今日速览

过去 24 小时，项目有 **3 条 Issue、36 条 PR 更新**，贡献侧活跃度较高，工作重心是渠道兼容性、模型供应商适配和稳定性修复。PR 中 **31 条待合并、5 条已合并或关闭**，但现有明细不足以核实实际合并数量及完整交付成果。今日没有新版本发布，已展示的重要修复大多仍处于 OPEN 状态，不能视为已向用户交付。当前最值得优先处理的是 **SOP 编辑后无法保存的工作流阻断问题**；整体呈现“修复提交密集、验证与合并仍需跟进”的状态。  
项目入口：[GitHub](https://github.com/zeroclaw-labs/zeroclaw)

## 2. 项目进展

### 已关闭事项：尚不能确认功能落地

- **[#13733 Docs/branch naming](https://github.com/zeroclaw-labs/zeroclaw/pull/13733)**：是所展示明细中唯一标记为 CLOSED 的 PR，涉及 CI、文档、依赖、测试与脚本等标签。摘要主要为模板内容，且未提供合并标记，因此**只能确认关闭，不能认定已合并或交付了具体改进**。
- 另外 4 条“已合并/关闭”PR 未提供明细，无法评估其贡献。**今日实际落地幅度暂不可量化。**

### 待合并进展：修复覆盖多个核心链路

| 方向 | 代表 PR | 预期改善，均尚未确认合并 |
|---|---|---|
| 渠道收发可靠性 | [#13736](https://github.com/zeroclaw-labs/zeroclaw/pull/13736)、[#13735](https://github.com/zeroclaw-labs/zeroclaw/pull/13735)、[#13734](https://github.com/zeroclaw-labs/zeroclaw/pull/13734) | WhatsApp Web 文档持久化与内容标记；WhatsApp Cloud、企业微信长回复分段 |
| 用量与成本可观测性 | [#13750](https://github.com/zeroclaw-labs/zeroclaw/pull/13750)、[#13749](https://github.com/zeroclaw-labs/zeroclaw/pull/13749)、[#13746](https://github.com/zeroclaw-labs/zeroclaw/pull/13746)、[#13745](https://github.com/zeroclaw-labs/zeroclaw/pull/13745) | 补齐 Moonshot、Gemini、Bedrock、Azure OpenAI 的缓存、推理或总 token 用量字段 |
| Agent 执行正确性 | [#13743](https://github.com/zeroclaw-labs/zeroclaw/pull/13743)、[#13742](https://github.com/zeroclaw-labs/zeroclaw/pull/13742) | 读取 Copilot 多个 response choice 中的工具调用；避免循环提示写入 system prompt |
| 记忆与定时任务 | [#13739](https://github.com/zeroclaw-labs/zeroclaw/pull/13739)、[#13740](https://github.com/zeroclaw-labs/zeroclaw/pull/13740) | 修正跨 UTC 偏移的 SQLite 淘汰顺序；维持单次 cron 执行内的 Codex 缓存亲和性 |

**进展判断**：本轮更像一次横向质量加固，而非大型新功能扩张。潜在收益覆盖消息输入、工具调用、用量统计与记忆管理，但兑现程度取决于后续评审、测试和合并。

## 3. 社区热点

**无法给出可信的“评论最多”排行榜**：3 条 Issue 的评论和点赞均为 0；展示的 PR 点赞均为 0，评论数缺失。以下是按提交主题聚集程度识别的关注方向，而非社区热度排名。

- **多供应商用量统计一致性**：Moonshot、Gemini、Bedrock、Azure OpenAI 同时出现修复，反映出跨供应商 token 字段映射仍有缺口。背后诉求是让成本分析和用量展示更完整，而不只是“接口能调用”。代表：[#13750](https://github.com/zeroclaw-labs/zeroclaw/pull/13750)、[#13749](https://github.com/zeroclaw-labs/zeroclaw/pull/13749)、[#13746](https://github.com/zeroclaw-labs/zeroclaw/pull/13746)、[#13745](https://github.com/zeroclaw-labs/zeroclaw/pull/13745)。
- **即时通信渠道的边界兼容性**：Matrix 引用回退文本、Telegram 群内 `/command@bot`、钉钉业务错误码均有修复提交，说明渠道协议细节仍是实际使用中的摩擦点。代表：[#13753](https://github.com/zeroclaw-labs/zeroclaw/pull/13753)、[#13752](https://github.com/zeroclaw-labs/zeroclaw/pull/13752)、[#13737](https://github.com/zeroclaw-labs/zeroclaw/pull/13737)。
- **WhatsApp 文档输入链路**：Issue 与修复 PR 已形成对应关系，需求明确——用户发来的文件应真正进入助手可引用的工作区，而不只是被下载到附件字段。关联：[Issue #13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738)、[PR #13736](https://github.com/zeroclaw-labs/zeroclaw/pull/13736)。

## 4. Bug 与稳定性

### 今日报告的 Bug：按严重程度排列

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高：S1，报告者标注** | **SOP 步骤编辑错位并阻止保存**：删除三个步骤中的中间项后新增步骤，出现重复编号、同时选中多行、修改落到错误行等现象，直接阻断编辑流程。[#13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722) | **所给明细中未见对应 fix PR** |
| **中：本报按影响判断** | **WhatsApp Web 非图片文档未持久化或注入内容标记**：附件虽已下载，但缺少工作区路径及消息内引用，影响文档输入链路。[#13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738) | 已有 **OPEN** 修复 [#13736](https://github.com/zeroclaw-labs/zeroclaw/pull/13736) |
| **低：S3，报告者标注** | **Bedrock 遇到未闭合 `[IMAGE:` 标记时重复用户文本**：标记前后的文本被重复加入请求，造成输入失真。[#13728](https://github.com/zeroclaw-labs/zeroclaw/issues/13728) | **所给明细中未见对应 fix PR** |

### PR 额外暴露的稳定性风险

- **macOS 测试构建回归**：[#13748](https://github.com/zeroclaw-labs/zeroclaw/pull/13748) 指出，`libc::ioctl` 参数类型差异导致组件测试无法构建，并将回归追溯至 #12890；修复仍待合并。
- **消息“发送成功”判断失真**：[#13737](https://github.com/zeroclaw-labs/zeroclaw/pull/13737) 处理钉钉 HTTP 200 但业务 `errcode` 非零的失败，避免将平台拒收误判为成功。
- **记忆淘汰顺序错误**：[#13739](https://github.com/zeroclaw-labs/zeroclaw/pull/13739) 修正带不同时区偏移的时间戳按文本排序时可能优先删除较新记录的问题。
- **测试收尾延迟**：[#13747](https://github.com/zeroclaw-labs/zeroclaw/pull/13747) 清理 Chromium 测试完成后仍存活的超时计时器；[#13744](https://github.com/zeroclaw-labs/zeroclaw/pull/13744) 则补充真实 Codex 搜索失败落盘路径的工具 I/O 策略回归测试。

现有材料**未报告明确的生产崩溃事件**，主要风险集中在工作流阻断、消息处理错误和构建回归。

## 5. 功能请求与路线图信号

今日 3 条 Issue 均为 Bug，**没有明确的新功能请求**。从待合并 PR 可以观察到以下短期方向，但不能视为官方路线图或下一版本承诺：

- **更完整的文档与长文本渠道支持**：WhatsApp 文档持久化、WhatsApp Cloud 4096 字符分段、企业微信 2048 字节分段均已有实现提案，具备进入后续版本的候选基础。[#13736](https://github.com/zeroclaw-labs/zeroclaw/pull/13736) · [#13735](https://github.com/zeroclaw-labs/zeroclaw/pull/13735) · [#13734](https://github.com/zeroclaw-labs/zeroclaw/pull/13734)
- **统一用量可观测性与缓存行为**：多供应商统计修复与 Codex cron 缓存亲和性改进共同表明，成本透明度及重复调用效率受到关注。[#13745](https://github.com/zeroclaw-labs/zeroclaw/pull/13745) · [#13746](https://github.com/zeroclaw-labs/zeroclaw/pull/13746) · [#13740](https://github.com/zeroclaw-labs/zeroclaw/pull/13740)
- **更清晰的错误和界面反馈**：ElevenLabs 422 校验错误解析、聊天用量面板统一刷新入口，倾向于减少排障和操作成本。[#13751](https://github.com/zeroclaw-labs/zeroclaw/pull/13751) · [#13741](https://github.com/zeroclaw-labs/zeroclaw/pull/13741)

## 6. 用户反馈摘要

**未提供 Issue 评论正文，且评论数均为 0，因此以下仅提炼自问题描述，不代表评论共识。**

- **可视化流程编辑的基本可靠性不足**：用户在正常“删除—新增—编辑”过程中遭遇行标识混乱和保存失败，痛点是无法完成既有任务，而非缺少高级能力。[#13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722)
- **聊天附件与助手可用输入之间存在断层**：WhatsApp 用户的场景是通过聊天提交文档；当前“附件已下载”并未转化为可持久引用的工作区文件。[#13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738)
- **输入解析需要容忍不完整标记**：Bedrock 案例说明，一段未闭合标记不应导致普通文本被重复发送。[#13728](https://github.com/zeroclaw-labs/zeroclaw/issues/13728)

本批数据没有可核实的正向满意度反馈，也不足以推断整体用户满意度。

## 7. 待处理积压与维护建议

**无法认定存在“长期未响应”事项**：展示记录均创建于 12 月 26—27 日，且缺少评审、指派和历史响应信息。31 条待合并 PR 是本统计范围内的待处理量，**不是仓库全部积压规模**。

建议维护者优先关注：

1. **先为 S1 SOP 问题安排复现与修复责任人**，重点验证删除后新增步骤的标识唯一性及保存行为。[#13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722)
2. **推进已有对应实现的 WhatsApp 文档修复验证**，确认附件持久化、内容标记及后续引用链路完整。[#13736](https://github.com/zeroclaw-labs/zeroclaw/pull/13736)
3. **为 Bedrock 未闭合标记问题补齐处理方案**；当前展示的 Bedrock PR 是用量统计修复，并非该问题的修复。[#13728](https://github.com/zeroclaw-labs/zeroclaw/issues/13728) · [#13746](https://github.com/zeroclaw-labs/zeroclaw/pull/13746)
4. **优先恢复 macOS 测试构建，再验证多供应商统计口径**，避免构建阻断与指标误差影响后续回归判断。[#13748](https://github.com/zeroclaw-labs/zeroclaw/pull/13748) · [#13749](https://github.com/zeroclaw-labs/zeroclaw/pull/13749)

**健康度结论：贡献活跃、修复覆盖面广，但交付与响应效率尚缺充分证据。** 下一观察重点应是高严重度问题是否被接手，以及这批待合并修复能否通过验证并进入可用版本。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*