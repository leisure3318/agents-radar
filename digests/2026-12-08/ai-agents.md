# OpenClaw 生态日报 2026-12-08

> Issues: 86 | PRs: 88 | 覆盖项目: 13 个 | 生成时间: 2026-12-08 07:26 UTC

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
**日期：2026-12-08｜观察窗口：过去 24 小时**

> 数据口径：Issues 更新 86 条，PR 更新 88 条，发布版本 1 个；明细仅覆盖所提供的 50 条 Issues 和 30 条 PR。PR 的 `CLOSED` 状态无法单独证明已合并，评论数为 `undefined` 也不代表零评论。以下区分“已发布”“已关闭”和“待审修复”，避免将提案视为已交付。

## 1. 今日速览

OpenClaw 今日保持**高活跃度，以可靠性修复和权限边界治理为主线**：86 条 Issue 中，52 条新开或活跃、34 条关闭；88 条 PR 中，66 条待合并、22 条已合并或关闭。新版 [v2026.12.6-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.2) 聚焦重启后的对话续接、子智能体结果保留，以及恢复工作的请求者权限约束。开发侧继续补齐会话检索、Claude CLI 分支、历史迁移和跨平台安装等边缘场景，但大量修复仍停留在审阅阶段。健康度呈现“**修复响应积极、待审队列较大、跨平台稳定性仍需关注**”的特征，尤其是 Android 数据库锁、Windows Gateway 异常退出和自动化权限问题。

## 2. 版本发布

### [v2026.12.6-beta.2：重启后继续工作，同时保持权限边界](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.2)

本次发布的核心不是新增交互入口，而是改善个人助手长期运行时的连续性：

- **保留已确认的后续任务**：降低 Gateway 重启后，已经接收的工作丢失的风险。
- **保留子智能体结果**：避免子任务完成后，其结果因重启而无法继续交付。
- **恢复工作不扩大权限**：恢复执行仍受原始请求者的访问权限约束，而非默认使用 Gateway 所有者权限。

发布说明关联：[ #211352](https://github.com/openclaw/openclaw/pull/211352)、[#212145](https://github.com/openclaw/openclaw/pull/212145)、[#212137](https://github.com/openclaw/openclaw/pull/212137)，以及相关 [#211337](https://github.com/openclaw/openclaw/issues/211337)。

**破坏性变更与迁移注意事项：**
- 所提供的发布说明**未列出破坏性变更、配置调整或强制迁移步骤**，不能据此推断所有升级路径均无风险。
- 这是 **Beta 版本**。建议使用自动化和多用户部署的团队，升级前备份状态及配置，并验证“接收任务→重启→恢复→结果投递”的完整流程。
- 老版本升级另有历史会话导入被阻塞的报告，相关修复仍待审，不能视为本版已解决：[Issue #215409](https://github.com/openclaw/openclaw/issues/215409)、[PR #215549](https://github.com/openclaw/openclaw/pull/215549)。

## 3. 项目进展

### 今日关闭的重要 PR

| PR | 推进内容与用户价值 | 可确认状态 |
|---|---|---|
| [#215386](https://github.com/openclaw/openclaw/pull/215386) | 停机时不再等待阻塞的更新遥测请求，目标是缩短 Gateway 重启等待 | CLOSED，是否合并未知 |
| [#215523](https://github.com/openclaw/openclaw/pull/215523) | 让 node-service 测试不受继承的 XDG 路径干扰，减少环境污染引起的错误测试结果 | CLOSED，是否合并未知 |

### 问题闭环信号

今日关闭的 Issue 涉及以下重要场景，但**关闭原因和对应发布版本未提供**：

- **消息交付**：Codex 图片在非 WebChat 渠道重复发送、一次性任务重试跨重启后丢失通知。见 [#215412](https://github.com/openclaw/openclaw/issues/215412)、[#215450](https://github.com/openclaw/openclaw/issues/215450)。
- **会话与并发**：Claude CLI 分支因检查点被压缩而失败、多个会话同时使用同一项目克隆时启动失败。见 [#215138](https://github.com/openclaw/openclaw/issues/215138)、[#215325](https://github.com/openclaw/openclaw/issues/215325)。
- **安装运维**：Bun 同版本重装失败、Linux 升级时误报旧 Gateway 未停止。见 [#214704](https://github.com/openclaw/openclaw/issues/214704)、[#215389](https://github.com/openclaw/openclaw/issues/215389)。

**进展判断：**已发布成果主要体现在重启恢复链路；今日关闭项则覆盖交付、会话和安装维护。整体属于**可靠性增量推进**，尚无证据表明出现大规模新功能交付。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **4 条**，所有展示项均为 **0 个 👍**。因此，今日热点更接近工程协作议题，而非高热度社区争论；PR 因缺少有效评论数，无法进行讨论热度排名。

| 议题 | 互动 | 背后的诉求 |
|---|---:|---|
| [#215404 本地模型超时应说明由哪个计时器触发](https://github.com/openclaw/openclaw/issues/215404) | 4 评论 | 本地模型、代理和 OpenClaw 自身均可能超时，用户需要明确故障归属，而不只是调整等待时长 |
| [#215202 Telemetry CLI 测试与管道输入行为不一致](https://github.com/openclaw/openclaw/issues/215202) | 4 评论 | CLI 的 TTY、stderr 和动画行为需要有稳定契约，避免测试与真实运行脱节 |
| [#215412 Codex 图表重复发送](https://github.com/openclaw/openclaw/issues/215412) | 3 评论，已关闭 | 图片查看与图片附件交付需要去重，避免个人助手向联系人重复发消息 |
| [#215418 WhatsApp 未调用入口前置钩子](https://github.com/openclaw/openclaw/issues/215418) | 2 评论 | 各渠道应一致执行插件入口策略；目前仍需产品决策与安全审阅，不能直接认定为已证实的安全漏洞 |

## 5. Bug 与稳定性

以下按优先级及潜在影响排序；“未见 PR”仅指本次提供的数据中未见。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **P1／权限** | 自动化从旧提醒转换为智能体任务后，可能重新获得 Gateway 所有者权限 | [PR #215545](https://github.com/openclaw/openclaw/pull/215545) OPEN，待审；属于对请求者权限边界的进一步补强 |
| **P1／可用性回归** | Android 15 / Termux 状态数据库锁未释放，阻塞 `channels add`，Gateway 无法启动 | [Issue #215546](https://github.com/openclaw/openclaw/issues/215546)，未见 fix PR，需维护者审查 |
| **P1／崩溃循环** | Windows 插件依赖健康扫描导致主线程停顿后，Gateway 子进程以退出码 1 静默退出 | [Issue #215215](https://github.com/openclaw/openclaw/issues/215215)，未见 fix PR，仍需信息 |
| **P2／指令一致性** | Claude CLI 插件分支丢失 `before_prompt_build` 注入的系统指令 | [Issue #215379](https://github.com/openclaw/openclaw/issues/215379) → [PR #215460](https://github.com/openclaw/openclaw/pull/215460)，待审 |
| **P2／会话迁移** | 旧 cron 条目缺少 `sessionId`，导致历史会话导入持续延后 | [Issue #215409](https://github.com/openclaw/openclaw/issues/215409) → [PR #215549](https://github.com/openclaw/openclaw/pull/215549)，待审 |
| **P2／检索完整性** | PostgreSQL 会话搜索期间有新消息写入，返回结果少于应有数量 | [Issue #215537](https://github.com/openclaw/openclaw/issues/215537) → [PR #215557](https://github.com/openclaw/openclaw/pull/215557)，待审 |
| **P2／消息上下文缺失** | Slack 首次在线程中提及助手时，遗漏此前回复的图片 | [Issue #215555](https://github.com/openclaw/openclaw/issues/215555)，未见 fix PR |
| **P2／消息触发遗漏** | WhatsApp 群消息通过编辑补加 @mention 后，助手不响应 | [Issue #215394](https://github.com/openclaw/openclaw/issues/215394)，未见 fix PR |
| **P2／附件状态** | 切换模型后，Antigravity 无法获取此前已上传并确认的截图 | [Issue #215438](https://github.com/openclaw/openclaw/issues/215438)，未见 fix PR |
| **P2／凭证兼容** | Talk Voice 无法读取仅保存在凭证库中的 ElevenLabs 密钥 | [Issue #215506](https://github.com/openclaw/openclaw/issues/215506)，标签显示已有开放关联 PR，但明细未提供 |

**工程质量风险同样值得关注：**
- 夜间运行时对比测试完成核心扫描后，可能因后续重启检查超时而丢失报告；已有 [PR #215544](https://github.com/openclaw/openclaw/pull/215544) 对应 [Issue #215505](https://github.com/openclaw/openclaw/issues/215505)。
- Token 效率报告可能对功能失败的任务进行成本评分，干扰性能判断：[Issue #215509](https://github.com/openclaw/openclaw/issues/215509)。
- macOS Swift 冷构建耗尽预算、缓存未保存，以及测试清理超时，会削弱 CI 反馈效率：[#215512](https://github.com/openclaw/openclaw/issues/215512)、[#215511](https://github.com/openclaw/openclaw/issues/215511)。

## 6. 功能请求与路线图信号

| 方向 | 需求与当前证据 | 近期落地判断 |
|---|---|---|
| **可追溯的长期记忆** | 从用户要求记住的会话中回查原始消息，补足已存事实遗漏的细节：[PR #215232](https://github.com/openclaw/openclaw/pull/215232) | 已有实现提案，但涉及会话状态及安全敏感改动，不能确认下一版交付 |
| **外部知识接入** | Knowledge 学习 Notion 页面：[PR #214877](https://github.com/openclaw/openclaw/pull/214877) | XL 变更且标记 `needs proof`，成熟度低于小范围修复 |
| **本地推理可观测性** | 明确首事件、空闲、传输或中继超时的责任来源：[Issue #215404](https://github.com/openclaw/openclaw/issues/215404) | 尚需产品决策，短期交付不确定 |
| **Buzz 身份授权** | 支持 NIP-FA 智能体授权，以连接要求 NIP-FI 的中继：[Issue #215492](https://github.com/openclaw/openclaw/issues/215492) | 标签显示已有开放关联 PR，但仍需产品决策 |
| **语音代理兼容** | Deepgram 兼容代理仅凭 bearer 即可转写，并保持凭证与端点绑定：[PR #215314](https://github.com/openclaw/openclaw/pull/215314) | 已有具体实现，仍待审阅 |

**更可能先进入后续版本的内容**是已有小型、待维护者审阅的修复，例如 PostgreSQL 检索完整性 [#215557](https://github.com/openclaw/openclaw/pull/215557)、Linux IPv6 SSH Gateway [#215522](https://github.com/openclaw/openclaw/pull/215522)，而非仍需产品决策的大功能。此判断是基于当前审阅状态的推测，不是发布承诺。

## 7. 用户反馈摘要

> 未提供评论正文，以下仅从 Issue 作者描述提炼使用痛点，不将其包装为评论共识，也不虚构满意度评价。

- **“确认收到”应意味着可靠保存。** 图片上传已确认，却在切换模型后不可用，暴露出用户对“会话中可见”和“模型实际可访问”之间差异的困惑：[Issue #215438](https://github.com/openclaw/openclaw/issues/215438)。
- **升级不能让旧记忆消失。** 老用户跨多个版本升级后，历史记录虽然仍在磁盘上，却无法正常导入，直接影响个人助手的长期价值：[Issue #215409](https://github.com/openclaw/openclaw/issues/215409)。
- **聊天平台使用习惯需要被尊重。** 忘记 @ 助手后编辑补上、在线程后续回复中贴图，都是自然操作；当前渠道适配仍存在遗漏：[WhatsApp #215394](https://github.com/openclaw/openclaw/issues/215394)、[Slack #215555](https://github.com/openclaw/openclaw/issues/215555)。
- **慢响应不一定来自模型。** 用户报告空闲后重新发消息，在调用模型前额外等待约 3.6 秒，说明本地工作线程生命周期也影响体验：[Issue #215528](https://github.com/openclaw/openclaw/issues/215528)。
- **错误提示需要指向真实根因。** 终端 WASM 编译错误被后续 404 覆盖、本地模型超时无法定位责任组件，都提高了自助排障成本：[Issue #215503](https://github.com/openclaw/openclaw/issues/215503)、[Issue #215404](https://github.com/openclaw/openclaw/issues/215404)。

## 8. 待处理积压

**无法据本批数据确认“长期未响应”项目**：可见条目主要创建于 12 月 7—8 日，且均在今日更新。以下应视为优先跟进队列，而非已证实的长期积压。

| 建议优先级 | 待处理项 | 维护者关注点 |
|---|---|---|
| **最高** | [PR #215545 自动化请求者权限](https://github.com/openclaw/openclaw/pull/215545) | P1 安全影响且带兼容风险，应优先审查权限来源及旧任务转换路径 |
| **最高** | [Issue #215546 Android 数据库锁](https://github.com/openclaw/openclaw/issues/215546)、[Issue #215215 Windows Gateway 退出](https://github.com/openclaw/openclaw/issues/215215) | 都可能阻断运行；目前未见修复 PR，需先完成复现与诊断信息收集 |
| **高** | [PR #215464 Claude CLI 等待后消息接续](https://github.com/openclaw/openclaw/pull/215464) | 涉及消息丢失，并明确要求安全审阅，不能仅按普通投递修复处理 |
| **高** | [PR #215081 插件完成通知去重](https://github.com/openclaw/openclaw/pull/215081) | 涉及重试、确认丢失和插件交付所有权，需关注兼容性与重复提交边界 |
| **中** | [PR #215380 Windows 重装保留禁用任务](https://github.com/openclaw/openclaw/pull/215380)、[PR #215340 启动期间完成 shell 升级](https://github.com/openclaw/openclaw/pull/215340) | 均等待作者，分别带可用性、兼容风险，适合明确阻塞条件与验收标准 |
| **中** | [PR #214877 Notion 知识接入](https://github.com/openclaw/openclaw/pull/214877) | 大型变更仍需证明材料，建议先补齐端到端使用证据 |

### 总结

今日最明确的交付是**重启恢复可靠性与请求者权限约束**；最值得警惕的是**平台级启动故障、自动化权限边界，以及消息/附件在复杂状态切换中的完整性**。项目修复活跃，但判断下一阶段健康度，应重点看高影响待审 PR 能否形成“合并、发布、回归验证”的完整闭环，而不只是关闭数量增长。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2026-12-08｜范围：13 个项目，过去约 24 小时**

> **口径说明：**本文仅依据所提供的社区快照，不作独立核验。Issue/PR 数为窗口内更新条目数，并非新增数或仓库总量；`CLOSED` 不等于已合并，更不等于已发布。部分项目明细覆盖不完整，因此健康度评估侧重工作方向和风险，不作绝对排名。

## 1. 生态全景

个人 AI 助手开源生态的工作重心，正从“增加入口和工具”转向“长期运行不丢任务、跨会话状态一致、执行权限可控”。OpenClaw 与 NanoBot 当日分别发布 Beta 和正式版本，其余活跃项目主要处于候选修复、功能审阅或发布收尾阶段。重启恢复、长会话资源管理、渠道投递和安全边界成为跨项目共同议题，表明产品竞争已深入实际运行质量。与此同时，ACP、插件目录、远程 Agent 管理与团队 Runtime 提案，显示助手正在从独立聊天应用向可组合的执行基础设施发展；但现有互动数据不足以证明这些方向已形成广泛用户共识。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 健康度评估与主要关注点 |
|---|---:|---:|---|---|
| **OpenClaw** | **86** | **88** | **v2026.12.6-beta.2** | 活动量最高，已发布重启恢复改进；66 条 PR 待合并，权限及跨平台启动问题需优先闭环 |
| **Hermes Agent** | **50** | **50** | 无 | Desktop 收尾与插件化并行；异常恢复、跨 Profile 故障扩散仍有压力 |
| **NanoBot** | **3** | **16** | **v0.5.0** | 多会话产品升级明确；长历史内存、压缩截断和子代理恢复待验证 |
| **LobsterAI** | **1** | **17** | 无 | 资源、同步与投递治理密集；15 条 PR 已关闭，实际交付范围未知 |
| **CoPaw / QwenPaw** | **12** | **12** | 无 | 反馈已转化为多个补丁；密钥输出、流中断和页面崩溃是关键风险 |
| **Moltis** | **0** | **10** | 无 | 安全与部署维护集中；全部 PR 已关闭，合并状态未知，作者集中 |
| **ZeroClaw** | **4** | **8** | 无 | 推理控制与上下文功能积极推进；依赖安全修复需覆盖独立固件工作区 |
| **NanoClaw** | **1** | **3** | 无 | 聚焦 iMessage 故障，已有后端替换与迁移方案；均待审 |
| PicoClaw | 0 | 0 | 无 | 窗口内无活动，不足以判断维护状态 |
| NullClaw | 0 | 0 | 无 | 同上 |
| IronClaw | 0 | 0 | 无 | 同上 |
| TinyClaw / TinyAGI | 0 | 0 | 无 | 同上 |
| ZeptoClaw | 0 | 0 | 无 | 同上 |

**数据解读：**
- OpenClaw 与 Hermes 合计 **136 条 Issue、138 条 PR 更新**，约占本批项目更新量的 **87% 和 68%**，工程活动明显集中。
- 这反映的是**当日活动规模**，不能替代贡献者数量、用户规模、Stars 或长期增长率。
- NanoClaw 条目链接指向 `nanocoai/nanoclaw`，CoPaw 条目指向 `agentscope-ai/QwenPaw`；仓库归属或更名关系仍需核实。Moltis 部分条目是否处于精确 24 小时窗口内也存在不确定性。

## 3. OpenClaw 在生态中的定位

### 核心定位：面向长期运行的多渠道个人助手底座

OpenClaw 今日最明确的优势，不是新增功能数量，而是已经通过版本发布推进了**任务接收、重启恢复、子智能体结果保留及原请求者权限约束**。相较不少项目仍停留在开放或已关闭 PR 阶段，这提供了更强的交付证据；但它仍是 Beta，不能据此认定整体稳定性领先。

| 对比维度 | OpenClaw 的相对特点 |
|---|---|
| **工作流覆盖** | 同时涉及 Gateway、自动化、多渠道、子智能体、历史迁移及检索，体现较广的运行时治理范围 |
| **安全路线** | 重点是任务恢复、旧提醒转换和多用户场景中的权限继承，强调“恢复工作不扩大授权” |
| **产品路线差异** | NanoBot 更突出多会话交互与编辑器接入；Hermes 更突出 Desktop 与插件生态；LobsterAI 更突出桌面协作及 IM 一致体验 |
| **社区活动规模** | 当日 Issue/PR 更新量均居首，约为 Hermes 的 1.7 倍；但缺少独立贡献者、活跃用户等数据，无法确认总体社区规模排名 |
| **主要代价** | 多入口、多平台和存量数据使状态组合更复杂，Android、Windows、附件和会话迁移问题同时出现 |

**判断：**OpenClaw 更适合作为评估“综合个人助手运行时”的核心参照，而非仅比较聊天界面或单项工具能力。其下一阶段关键，是将较大的待审队列转化为可验证的稳定版本，而不是继续扩大能力覆盖面。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求及技术含义 |
|---|---|---|
| **故障恢复与任务连续性** | OpenClaw、Hermes、NanoBot、LobsterAI、CoPaw | 重启后保留工作、恢复子代理状态、重试 worker、查询提交回执、流中断后续接；恢复对象正从“连接”升级为“工作状态” |
| **长会话与资源边界** | NanoBot、LobsterAI、OpenClaw、ZeroClaw、Hermes | 完整历史加载的 RSS、按需读取与缓存回收、历史检索、摘要压缩、插件提示词预算；持久化、内存和上下文窗口需要分别治理 |
| **安全与权限边界** | OpenClaw、CoPaw、Moltis、Hermes、ZeroClaw | 请求者权限保留、密钥输出脱敏、宿主执行隔离、消息身份校验、依赖安全覆盖；安全问题已贯穿输入、执行、输出和存储 |
| **渠道语义与投递一致性** | OpenClaw、NanoClaw、NanoBot、LobsterAI、ZeroClaw | 编辑补 @、线程图片、重复历史、iMessage/SMS 选择、统一命令及图文关联；“接入渠道”不等于“完整支持渠道行为” |
| **模型路由与成本控制** | ZeroClaw、CoPaw、Hermes、Moltis、NanoBot | 动态 reasoning effort、指定模型生效、额度 fallback、子代理 provider 切换、按需加载 MCP 说明；配置必须与实际调用保持一致 |
| **开放集成与模块化** | NanoBot、CoPaw、Hermes | ACP 编辑器入口、外部 runner 模型选择、官方插件目录；执行后端与交互入口进一步解耦 |
| **升级与存量兼容** | OpenClaw、NanoBot、NanoClaw、Hermes、Moltis、ZeroClaw | 历史导入、JSONL/SQLite 迁移、旧安装升级、安装器一致性、语音模型或 ID 到期替换；升级路径成为可靠性的一部分 |

## 5. 差异化定位分析

以下定位根据本日工作反映的侧重点归纳，**不是完整产品能力清单**。

| 项目 | 功能侧重 | 更相关的目标用户/场景 | 技术架构信号 |
|---|---|---|---|
| **OpenClaw** | 多渠道助手、自动化与子智能体连续执行 | 需要长期驻留和复杂自动化的用户、自托管团队 | Gateway 与持久化状态协同，强调请求者权限 |
| **NanoBot** | 多会话管理、历史定位、编辑器工作流 | 在多个任务间切换的个人用户与开发者 | SQLite 存储收敛提案、ACP stdio、MCP 按需说明 |
| **Hermes** | Desktop、Profile、后台任务与插件生态 | 多角色、多 Profile 的长期助手用户 | Unified Gateway、官方插件目录、worker 恢复机制 |
| **LobsterAI** | 桌面协作、产物、审批与多 IM 交互 | 桌面办公及跨端协作用户 | Cowork/DSH 生命周期、IPC 回执与幂等、远程同步 |
| **CoPaw / QwenPaw** | Web Console、外部 Agent 与远程管理 | 多 Agent 编排、自托管及团队协作探索者 | 插件 Host SDK、ACP runner；团队 Runtime 尚属提案 |
| **Moltis** | 安全执行、部署兼容与沙箱工具 | 关注隔离执行和多环境部署的用户 | 多种容器/RestrictedHost 后端，宿主执行约束 |
| **ZeroClaw** | 推理强度、上下文预算与多构建目标 | 需要细粒度控制推理行为和运行环境的开发者 | Rust/Cargo 依赖体系、独立固件工作区、可选压缩 |
| **NanoClaw** | 本地 iMessage 通信可靠性 | macOS 本地消息助手用户 | 通道后端替换与安装迁移；仅能据此判断本日侧重 |

其余五个无活动项目没有足够当日证据，不能仅凭名称推断其架构、定位或维护成熟度。

## 6. 社区热度与成熟度

### 活跃度分层

- **高强度、广覆盖：OpenClaw、Hermes。**  
  同时处理多个运行时与产品组件，审查和回归协调成本较高。OpenClaw 已有 Beta 发布，Hermes 有 Desktop 1.0.0 收尾信号，但不能视为已发布。

- **快速产品迭代：NanoBot、CoPaw、LobsterAI。**  
  新工作流和基础可靠性同步推进。NanoBot 正式发布证据最清晰；CoPaw 与 LobsterAI 的不少进展仍需确认合并与版本归属。

- **聚焦工程推进：Moltis、ZeroClaw、NanoClaw。**  
  分别偏向安全与部署巩固、推理及上下文能力扩展、单一通信故障修复。

- **窗口内静默：PicoClaw、NullClaw、IronClaw、TinyClaw、ZeptoClaw。**  
  一天无活动既不能证明项目停滞，也不能证明已经稳定，应补充 30—90 天趋势再判断。

### 热度不等于成熟度

可见 Issue 最高评论数仅 **4 条**，展示条目点赞均为 0，PR 评论数普遍缺失。因此，本日更适合判断**工程注意力分布**，不适合评选“最受欢迎项目”。

成熟度应看四项证据：**发布可追溯性、恢复行为可验证性、升级兼容性、故障影响范围**。高更新量体现响应与开发投入，也可能反映较大的回归压力；低 Issue 数则不自动意味着质量更好。

## 7. 值得关注的趋势信号

### ① 智能体开始被当作常驻服务，而非一次性对话工具
重启恢复、cron 补跑、子代理重载和提交回执反复出现。开发者应将任务状态持久化、幂等请求、交付确认及恢复测试作为基础设计，而非后期补丁。

### ② “长期记忆”正在从保存内容走向可检索、可追溯
OpenClaw 的原始消息回查、NanoBot 的持久化全文搜索，以及多个项目的历史迁移问题共同说明：**存下来了，不等于找得到、读得动或升级后仍可用。** 决策时应分别验证存储、检索、摘要与原文关联能力。

### ③ 安全单位从单次工具调用扩展到整条任务生命周期
恢复时的身份继承、工具输出中的密钥、guest 消息身份和沙箱约束，不能仅靠工具白名单解决。权限与操作者身份需要随任务流转；输出脱敏也不能替代访问控制或已暴露密钥的轮换。

### ④ 成本控制进入运行时，而不再只是选择便宜模型
动态思考级别、按需注入工具说明、减少重复图像和历史上传、限流与配额 fallback，都是执行策略问题。评估指标应以**成功完成任务的成本与耗时**为主，避免对失败任务的低 Token 消耗作正向评分。

### ⑤ 渠道适配与插件化正在形成新的兼容性负担
ACP 和插件目录有利于复用，但同时增加版本、模型选择、取消操作、权限和事件协议的组合。需要建立契约测试与兼容矩阵，而不只是验证“能够连接”。

### ⑥ 社区透明度将成为选型的重要变量
大量条目缺少合并状态、关闭原因和发布归属。对于生产部署，最有价值的信号不是关闭数量，而是能否追溯到：

**问题 → 修复 → 测试 → 发布版本 → 用户验证。**

## 结论

本日生态最清晰的变化是：**个人 AI 助手的竞争重点正转向“可靠地持续工作”。** OpenClaw 在活动覆盖和已发布恢复能力上具有较强参照价值，NanoBot 的多会话产品升级、Hermes 的桌面与插件化收尾，以及其他项目的安全、资源和渠道治理也各有侧重。技术选型应围绕真实工作流做故障注入、长会话资源及升级迁移测试，而不宜依据单日活跃度或候选功能清单直接判断成熟度。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-08｜项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **数据口径**：基于所提供的过去 24 小时更新记录。PR 的 `CLOSED` 状态无法区分“已合并”和“未合并关闭”，下文不将其直接视为功能已落地；Release 正文被截断，版本说明仅覆盖可核实内容。PR 评论数缺失，Issue 评论正文未提供。

## 1. 今日速览

NanoBot 今日处于**新版本发布与发布后迭代并行**的高活跃阶段：发布 [v0.5.0「Brand New Day」](https://github.com/HKUDS/nanobot/releases/tag/v0.5.0)，同时有 3 条 Issue、16 条 PR 更新，其中 4 条 PR 待合并、12 条已关闭。产品方向继续强化多会话工作流，并向历史消息检索和本地编辑器集成延伸，代表提案包括 [会话全文搜索 #7044](https://github.com/HKUDS/nanobot/pull/7044) 与 [ACP 接入 #7050](https://github.com/HKUDS/nanobot/pull/7050)。稳定性工作集中在长会话内存、上下文压缩和子代理状态恢复，说明持久化个人助手的长期运行质量仍是重点。整体开发节奏积极，但关闭 PR 的合并结果、待修复问题的影响范围和实际用户反馈仍需补充验证，暂不宜据此认定稳定性问题已全面解决。

## 2. 版本发布

### [v0.5.0：Brand New Day](https://github.com/HKUDS/nanobot/releases/tag/v0.5.0)

**可确认的更新主线**
- 发布说明强调**多个对话并行推进、随时回到原会话继续工作**：用户可让 NanoBot 审查补丁，同时切换到另一会话规划发布，之后从 Chats 返回查看结果。它体现了从单次问答向持续、多线程个人助手工作流的演进。
- 配套发布准备 PR 为 [#7055](https://github.com/HKUDS/nanobot/pull/7055)，README 版本链接更新见 [#7059](https://github.com/HKUDS/nanobot/pull/7059)，两者均已关闭。

**破坏性变更与迁移注意事项**
- 当前 Release 摘要不完整，**无法确认 v0.5.0 的完整功能清单、破坏性变更及升级步骤**，应以完整发布说明为准。
- 后续存储重构提案 [#7052](https://github.com/HKUDS/nanobot/pull/7052) 明确称，v0.5.0 保留了历史记录和代理配置迁移机制；该 PR 面向 **0.5.1**，提出模型与 WebUI 会话仅使用 SQLite，并停止启动时扫描、搬移或删除旧 JSONL 文件。
- **不要将上述 0.5.1 提案视为 v0.5.0 的既成变更。** 由于 #7052 仅显示已关闭，无法确认是否合并；依赖旧 JSONL 历史的用户，应在后续升级前备份并确认迁移路径。

## 3. 项目进展

以下为今日更新记录中值得关注的**已关闭 PR**，其最终是否合并仍待核实。

| 方向 | 重要 PR 与推进内容 | 预期价值 |
|---|---|---|
| 长会话压缩 | [#7057](https://github.com/HKUDS/nanobot/pull/7057)：空闲压缩使用已保存的上下文用量作为基线 | 避免重新估算完整提示词时，长会话在摘要请求发出前就因预算超限被拒绝 |
| 上下文可观测性 | [#7056](https://github.com/HKUDS/nanobot/pull/7056)：手动及空闲压缩后刷新上下文估算 | 减少界面显示滞后，帮助用户判断剩余上下文空间 |
| MCP 效率 | [#7051](https://github.com/HKUDS/nanobot/pull/7051)：搜索工具时一并返回服务器使用说明 | 减少初始提示词中与当前任务无关的 MCP 指导内容 |
| MCP 管理体验 | [#7048](https://github.com/HKUDS/nanobot/pull/7048)：优化工具列表布局并展示工具说明 | 提升大量工具场景下的可读性与管理效率 |
| Slack 会话 | [#7046](https://github.com/HKUDS/nanobot/pull/7046)：跳过已从起点处理的线程的冗余历史拉取 | 避免根消息与机器人回复再次发送给模型 |
| WebUI 细节 | [#7049](https://github.com/HKUDS/nanobot/pull/7049)：调整上下文环位置；[#7047](https://github.com/HKUDS/nanobot/pull/7047)：修复相邻按钮提示框悬停干扰 | 改善较窄布局与顶部按钮交互 |
| 存储架构 | [#7052](https://github.com/HKUDS/nanobot/pull/7052)：提出 0.5.1 SQLite-only 与旧迁移逻辑退役 | 简化持久化路径，但需要明确兼容与迁移边界 |

**进展判断**：本轮不只是界面打磨，也触及提示词成本、长期会话维护和持久化架构。若相关修复已合并，项目将进一步增强持续运行能力；但现有数据不足以量化已交付范围或性能改善幅度。

## 4. 社区热点

**可用互动数据较少，尚未形成高热度讨论。** 3 条 Issue 均为 0 个 👍；其中两条各有 1 条评论，PR 评论数据缺失，因此不能可靠评选“最热 PR”。

- **执行等待策略：[Issue #7058](https://github.com/HKUDS/nanobot/issues/7058)，1 条评论。**  
  用户希望配置 `exec` 默认的 `yield_time_ms`。诉求背后是交互式防阻塞与后台任务执行效率之间的权衡：默认最多等待 1000ms 后转为 session，不一定适合非交互式自动化。
- **子代理恢复兼容性：[Issue #7053](https://github.com/HKUDS/nanobot/issues/7053)，1 条评论。**  
  Telegram 输出文本 ID 的修复没有覆盖所有输入来源，NapCat 和旧 cron 数据仍可能携带整数 ID。讨论指向核心层统一类型约束，而非继续按渠道逐个修补。
- **长会话资源成本：[Issue #7062](https://github.com/HKUDS/nanobot/issues/7062)，0 条评论。**  
  报告认为会话加载会物化完整历史，使网关 RSS 随历史总量增长。虽然尚无讨论热度，但对长期运行实例的技术影响值得优先评估。

## 5. Bug 与稳定性

以下按**潜在影响**排序；除明确标注的 P1 外，均为分析性排序，不代表维护者正式定级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：P1** | 推理模型可能耗尽输出预算，导致归档检查点被长度截断，影响自动上下文压缩的可靠性 | 已有开放修复 [PR #7063](https://github.com/HKUDS/nanobot/pull/7063)，尚未合并 |
| **高：资源风险** | 长会话加载完整历史，RSS 随历史体积增长；当前未提供实际 OOM 或崩溃证据 | [Issue #7062](https://github.com/HKUDS/nanobot/issues/7062) 开放，所给数据中无对应 fix PR |
| **中高：恢复失败** | 整数 `message_id` 仍可进入 `SubagentStatus.origin_message_id`，影响 NapCat 与旧 cron 任务的子代理重载 | [Issue #7053](https://github.com/HKUDS/nanobot/issues/7053) 开放；既有 #6882 被报告未覆盖全部路径，无新的对应 fix PR |
| **中：压缩受阻** | 空闲压缩可能因完整提示词估算超预算，在摘要请求前失败 | 修复提案 [#7057](https://github.com/HKUDS/nanobot/pull/7057) 已关闭，合并结果未明 |
| **中低：状态显示与重复上下文** | 压缩后上下文估算滞后、Slack 首次跟进重复注入历史 | [#7056](https://github.com/HKUDS/nanobot/pull/7056)、[#7046](https://github.com/HKUDS/nanobot/pull/7046) 已关闭，合并结果未明 |

**维护重点**：应分别验证“会话历史加载”“上下文压缩”“子代理恢复”三条路径，不能将压缩修复等同于解决完整历史加载的内存问题。

## 6. 功能请求与路线图信号

| 需求或方向 | 当前证据 | 后续判断 |
|---|---|---|
| **本地编辑器接入** | [PR #7050](https://github.com/HKUDS/nanobot/pull/7050) 开放：通过 stdio 启动 `nanobot acp --workspace <project>`，支持流式响应、工具状态、取消和继续会话，包含 Zed 配置示例 | 已有具体实现，是近期较强的功能信号，但无发布日期承诺 |
| **持久化消息全文搜索** | [PR #7044](https://github.com/HKUDS/nanobot/pull/7044) 开放：检索已保存但尚未加载的消息，展示摘录并跳转匹配位置 | 补齐“历史已保存却搜不到”的体验缺口，与多会话定位直接相关 |
| **活跃会话分组与筛选** | [PR #7061](https://github.com/HKUDS/nanobot/pull/7061) 开放：新增紧凑分组和筛选工具栏 | 延续 v0.5.0 的多会话管理方向 |
| **可配置执行等待时间** | [Issue #7058](https://github.com/HKUDS/nanobot/issues/7058) 开放，未见对应 PR | 需求清晰，但实现确定性低于已有开放 PR 的功能 |
| **存储路径简化** | [PR #7052](https://github.com/HKUDS/nanobot/pull/7052) 明确提及 0.5.1 SQLite-only | 版本目标明确，但须先确认关闭原因及合并状态 |

## 7. 用户反馈摘要

> 未提供评论正文，以下仅提炼 Issue 描述中的反馈，不虚构用户评价或满意度。

- **后台自动化需要不同于聊天交互的执行策略。** [#7058](https://github.com/HKUDS/nanobot/issues/7058) 的报告者理解避免工具调用长期阻塞的设计，但指出默认短等待给后台、非交互任务带来成本，希望提供配置权。
- **升级修复必须覆盖存量数据和多渠道来源。** [#7053](https://github.com/HKUDS/nanobot/issues/7053) 显示，单个渠道修复不等于核心数据契约已统一；旧 cron 和 NapCat 是明确的实际使用场景。
- **长期运行实例关心真实内存，而不仅是上下文窗口。** [#7062](https://github.com/HKUDS/nanobot/issues/7062) 反映运营者期望历史持久化不会导致常驻内存持续随历史增长。该报告明确披露由 AI 助手代实例运营者提交，仍需通过复现与内存测量验证。

## 8. 待处理积压

**本批记录创建时间集中在 12 月 7—8 日，无法识别“长期未响应”的积压，也不能把更新日期当作维护者响应证据。** 当前更适合建立短期跟踪清单：

1. **优先审查归档截断恢复**：[PR #7063](https://github.com/HKUDS/nanobot/pull/7063)。重点验证高推理预算、输出被截断和重试恢复场景。
2. **补齐长会话内存复现数据**：[Issue #7062](https://github.com/HKUDS/nanobot/issues/7062)。建议记录历史规模、加载前后 RSS、并发会话数量，确定资源增长边界。
3. **统一消息 ID 的兼容处理**：[Issue #7053](https://github.com/HKUDS/nanobot/issues/7053)。应覆盖核心入口及旧持久化状态，而不只修正 Telegram 输出。
4. **明确存储重构结论及升级文档**：[PR #7052](https://github.com/HKUDS/nanobot/pull/7052)。尤其需要确认旧 JSONL 数据在后续版本中的处理方式。
5. **跟进产品功能审查**：[全文搜索 #7044](https://github.com/HKUDS/nanobot/pull/7044)、[ACP #7050](https://github.com/HKUDS/nanobot/pull/7050)、[分组筛选 #7061](https://github.com/HKUDS/nanobot/pull/7061)，避免将开放提案提前作为已发布能力宣传。

**总体结论**：NanoBot 展现出较强的交付活跃度，产品重心正向“多会话、可恢复、可长期运行”的个人 AI 助手演进。下一阶段健康度的关键，不只是新增入口和界面能力，更在于验证长会话的内存边界、压缩恢复可靠性与存量数据兼容性。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-08**  
**项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：过去 24 小时共记录 50 条 Issue 更新、50 条 PR 更新；本日报基于其中展示的 30 条 Issue、20 条 PR 明细分析。PR 的 `CLOSED` 状态无法单独证明已合并；PR 评论数为 `undefined`，不能据此评估讨论热度。用户反馈来自 Issue 正文摘要，而非未提供的评论内容。

## 1. 今日速览

过去 24 小时项目活动密集：Issue 更新中有 **46 条新开/活跃、4 条关闭**，PR 更新中有 **24 条待合并、26 条已合并或关闭**。开发重点集中在 **Desktop 交互与断线恢复、Gateway 会话可靠性，以及插件目录建设**，多个关闭 PR 涉及桌面端重复回复、附件恢复和菜单行为。稳定性压力主要来自长驻运行场景：非正常重启恢复、跨 Profile 定时任务故障和工作会话持久化重试均出现新报告。整体呈现“持续推进功能与界面收尾，同时补强可靠性”的状态，但不能将关闭数量直接视为有效交付量；**当日无新版本发布**。

## 2. 项目进展

### Desktop：修复方向集中在恢复一致性与基础体验

以下重要 PR 均显示为 **CLOSED，是否已合并仍需核实**：

| PR | 主要推进内容 | 意义 |
|---|---|---|
| [#166048](https://github.com/NousResearch/hermes-agent/pull/166048) | 修复工具调用后答案流式输出期间断线重连导致的重复气泡 | 作者将其描述为“最后一个 1.0.0 发布阻塞项”，是发布收尾信号，但不代表已具备发布条件 |
| [#166030](https://github.com/NousResearch/hermes-agent/pull/166030) | 处理重连后重复回复、Gateway 崩溃后 Stop 按钮残留，并保留过期 running 状态修复 | 改善前后端运行状态一致性 |
| [#166027](https://github.com/NousResearch/hermes-agent/pull/166027) | 恢复重新打开聊天后的图片缩略图、视频播放和文件打开能力 | 提升历史会话与多模态附件可用性 |
| [#166040](https://github.com/NousResearch/hermes-agent/pull/166040)、[#166045](https://github.com/NousResearch/hermes-agent/pull/166045) | 连续调整左侧导航右键行为，移除分屏菜单及残留通用菜单 | 减少桌面导航中的意外交互 |

**进展判断**：可见工作更偏向产品收尾和质量修整，而非大规模新增能力。尤其是断线恢复相关 PR 连续出现，说明该路径受到集中关注，但仍应通过合并记录、回归测试和后续版本确认交付效果。

另有多条自动格式化 PR 关闭，例如 [#166051](https://github.com/NousResearch/hermes-agent/pull/166051)、[#166050](https://github.com/NousResearch/hermes-agent/pull/166050)。其工作流可能自动合并，也可能因 CI 失败或主分支变动自动关闭，因此不宜计作独立功能成果。

## 3. 社区热点

**整体讨论量不高，热点主要体现为问题主题聚集，而非高评论争论。** 可见 Issue 最高仅 3 条评论，所列条目点赞均为 0。

- **插件技能发现不完整：3 条评论，为可见最高。**  
  插件调用 `register_skill(name, path)` 未显式提供描述时，技能索引出现空描述。诉求是让插件注册接口具备合理默认行为，避免技能虽已注册却难以被模型理解和选用。  
  [Issue #165898](https://github.com/NousResearch/hermes-agent/issues/165898)

- **会话恢复与暂停保护之间的矛盾：相关条目各 1 条评论。**  
  用户报告异常停机后任务丢失或被暂停门控阻挡，并提出移除或默认禁用 `unknown_execution` 门控的 RFC。前者仍开放，RFC 已关闭，但关闭原因未提供，不能推断方案已被采纳。核心诉求是兼顾“避免不安全重放”与“恢复工作不中断”。  
  [Bug #166028](https://github.com/NousResearch/hermes-agent/issues/166028) · [RFC #166029](https://github.com/NousResearch/hermes-agent/issues/166029)

- **运行中的指令不应只能等待或中断。**  
  Desktop `/goal` 无法在活跃回合中排队被报告为回归；另一提案称有 72 个斜杠命令会在处理中被拒绝，希望统一支持排队。两者共同指向长任务中的交互连续性。  
  [Issue #165903，1 条评论](https://github.com/NousResearch/hermes-agent/issues/165903) · [Issue #166011](https://github.com/NousResearch/hermes-agent/issues/166011)

- **长期运行助手需要即时更新行为规则。**  
  `/reload prompt` 请求希望编辑 `SOUL.md`、`MEMORY.md` 后无需重启 Gateway 即可重建提示词。该 Issue 已关闭，但缺少解决说明。  
  [Issue #166017，1 条评论](https://github.com/NousResearch/hermes-agent/issues/166017)

## 4. Bug 与稳定性

以下按**潜在影响范围和工作中断风险**排序，非重新定义项目官方优先级。除特别说明外，可见数据中未发现对应 fix PR；这不代表仓库中一定不存在修复。

| 关注级别 | 问题与影响 | 官方标签 / 修复状态 |
|---|---|---|
| **高：跨任务故障扩散** | 单个 Profile 配置不可写导致依赖发布恢复失败，继而每个 cron worker 启动失败，可能影响所有 Profile 的定时任务。[#166016](https://github.com/NousResearch/hermes-agent/issues/166016) | P2；未见 fix PR |
| **高：工作丢失风险** | 断电、内核崩溃等异常停机后，进行中的会话无法可靠恢复，可能静默丢失或被暂停门控阻挡。[#166028](https://github.com/NousResearch/hermes-agent/issues/166028) | P2；未见 fix PR |
| **高：安装与环境受损** | macOS 更新入口被报告仍指向旧安装器，触发 Node 版本错误并损坏 checkout 虚拟环境。[#166032](https://github.com/NousResearch/hermes-agent/issues/166032) | P2；未见 fix PR |
| **高：安全边界待核查** | Telegram `guest_message` 被核心文本/媒体处理器当作普通消息处理；是否造成越权或实际安全影响尚未证实。[#166041](https://github.com/NousResearch/hermes-agent/issues/166041) | type/security、P3；未见 fix PR |
| **中高：Worker 恢复失效** | Kanban 恢复回合未调用 `retry_pending()`，暂时性 `owner_unavailable` 持续存在并导致 worker 退出。[#166035](https://github.com/NousResearch/hermes-agent/issues/166035) | P2；**已有开放修复 [#166036](https://github.com/NousResearch/hermes-agent/pull/166036)** |
| **中高：入口静默丢消息** | 多 Profile Gateway 的裸 webhook 路径在特定环境变量配置下触发 `UnscopedSecretError`。[#166023](https://github.com/NousResearch/hermes-agent/issues/166023) | P3；未见 fix PR |
| **中：核心工具不可用** | memory 工具 `patch` 操作始终报 `content is required`，但 add/remove 可用。[#166005](https://github.com/NousResearch/hermes-agent/issues/166005) | P2；未见 fix PR |
| **中：调度交互回归** | Unified Gateway 迁移后，Desktop `/goal` 在活跃回合中不再排队，报告还指出现有测试 mock 掩盖拒绝路径。[#165903](https://github.com/NousResearch/hermes-agent/issues/165903) | P2；未见 fix PR |
| **中：连接与媒体可用性** | 远程 Gateway 的 `/api/status` 返回代理 404 时设置页无法继续登录；Telegram 原始 HEIC 文件被静默丢弃。[#165998](https://github.com/NousResearch/hermes-agent/issues/165998) · [#165981](https://github.com/NousResearch/hermes-agent/issues/165981) | 均 P2；未见 fix PR |

其他值得跟进的问题包括：Raft bridge 缺少必需的 agent ID 配置、Webapp 音频请求未按当前聊天 Profile 隔离，以及本地 llama.cpp 模型输出上限被误读为价格。  
[ #166024](https://github.com/NousResearch/hermes-agent/issues/166024) · [#166007](https://github.com/NousResearch/hermes-agent/issues/166007) · [#166037](https://github.com/NousResearch/hermes-agent/issues/166037)

## 5. 功能请求与路线图信号

### 已有 PR 支撑，推进信号较明确

- **Google 模型提供方从核心迁移到官方插件目录。**  
  重构 PR 与独立目录 PR 均开放，目标明确关联 v1.0.0，体现核心与插件解耦方向。尚无正式发布说明，不能认定迁移已经生效。  
  [PR #166039](https://github.com/NousResearch/hermes-agent/pull/166039) · [PR #166046](https://github.com/NousResearch/hermes-agent/pull/166046)

- **插件生态持续扩充，但不等同于核心版本新增能力。**  
  `sae-trace` 提议提供本地模型逐回合 SAE 特征追踪；`hermes-workflows` 更新至 2.3.1，`hermes-jev-routing` 更新至 1.1.4，均处于待合并状态。  
  [PR #166052](https://github.com/NousResearch/hermes-agent/pull/166052) · [#166049](https://github.com/NousResearch/hermes-agent/pull/166049) · [#166047](https://github.com/NousResearch/hermes-agent/pull/166047)

- **改善修复验证与错误引导。**  
  Docker 预览镜像 PR 希望让带标签的变更在合并前即可部署验证；Nous `data_policy_denied` 修复 PR 希望提供准确解决路径，不再误导用户执行 `/compress`。  
  [PR #166033](https://github.com/NousResearch/hermes-agent/pull/166033) · [PR #166043](https://github.com/NousResearch/hermes-agent/pull/166043)

### 需求明确，但暂无可见实现承诺

- **服务商周/月配额耗尽时允许主动启用 fallback**，避免订阅额度耗尽后长时间无法工作。  
  [Issue #166022](https://github.com/NousResearch/hermes-agent/issues/166022)
- **`hermes cron rerun <id>`**：补跑终态或错过的任务，而不重新启用其调度。  
  [Issue #166018](https://github.com/NousResearch/hermes-agent/issues/166018)
- **会话创建前暴露 Profile 支持的 reasoning levels**，便于委派任务前完成模型与推理强度选择。  
  [Issue #166013](https://github.com/NousResearch/hermes-agent/issues/166013)
- **插件提示词预算按占用大小淘汰，并告知用户哪些段落被跳过**，减少隐式上下文缺失。  
  [Issue #165919](https://github.com/NousResearch/hermes-agent/issues/165919)

**下一版本判断**：Google 插件迁移及已有开放修复具备更强的实现信号；排队、补跑和额度 fallback 仍主要停留在需求阶段，不宜列为确定交付项。

## 6. 用户反馈摘要

- **助手正被用于长期运行的实际工作流。** Telegram 多话题、多 Profile 用户希望修正规则后立即生效，而不是重启服务，说明提示词维护已成为日常运维需求。  
  [#166017](https://github.com/NousResearch/hermes-agent/issues/166017)

- **用户更在意故障后能否接着做，而非仅恢复连接。** 异常重启、Kanban worker 重试和漏跑任务补执行三个方向都指向工作连续性。  
  [#166028](https://github.com/NousResearch/hermes-agent/issues/166028) · [#166035](https://github.com/NousResearch/hermes-agent/issues/166035) · [#166018](https://github.com/NousResearch/hermes-agent/issues/166018)

- **多 Profile 隔离已延伸到语音体验。** 西班牙语学习场景要求当前聊天使用专属听写语言与 TTS 声线，不能沿用页面级 Profile 配置。  
  [#166007](https://github.com/NousResearch/hermes-agent/issues/166007)

- **自托管用户需要更贴近部署现实的连接策略。** 私有 LAN 的 RoomLink HTTP 地址被拒绝、反向代理下健康检查不一致，都增加了跨机器使用门槛。  
  [#165985](https://github.com/NousResearch/hermes-agent/issues/165985) · [#165998](https://github.com/NousResearch/hermes-agent/issues/165998)

现有样本偏向故障和改进请求，**没有足够明确的正向评价可用于判断用户满意度**。

## 7. 待处理积压

**无法确认“长期未响应”清单**：展示条目均为当日创建，缺少历史响应时间及完整讨论记录。建议维护者重点追踪以下持续性风险与闭环事项：

1. **旧安装器分发问题疑似持续存在。** 今日报告引用已于 12 月 1 日关闭、标记为不计划处理的历史 Issue #134047，以及仍开放的 #123737。应核对下载入口、更新提示和实际安装器是否一致，而不只处理单次安装失败。  
   [今日报告 #166032](https://github.com/NousResearch/hermes-agent/issues/166032) · [历史 #134047](https://github.com/NousResearch/hermes-agent/issues/134047) · [#123737](https://github.com/NousResearch/hermes-agent/issues/123737)

2. **恢复机制需跨组件验收。** 将 Gateway 异常恢复、Kanban 持久化重试和 Desktop 重连作为端到端场景验证，避免局部修复后仍出现工作丢失或状态残留。  
   [#166028](https://github.com/NousResearch/hermes-agent/issues/166028) · [修复 PR #166036](https://github.com/NousResearch/hermes-agent/pull/166036) · [PR #166030](https://github.com/NousResearch/hermes-agent/pull/166030)

3. **已关闭需求应补充可追溯结论。** `/reload prompt` 与暂停门控 RFC 均已关闭，但当前数据未说明是已支持、重复、拒绝还是另有替代方案，建议明确关联实现或文档。  
   [#166017](https://github.com/NousResearch/hermes-agent/issues/166017) · [#166029](https://github.com/NousResearch/hermes-agent/issues/166029)

**健康度结论**：项目开发与修复活动活跃，桌面端收尾及插件化方向清晰；当前最需要优先保障的是**故障恢复不丢工作、单一配置错误不扩大影响、安全入口边界明确**。判断发布成熟度应以合并记录、端到端测试和正式发布说明为准，而非仅看 PR 关闭数量。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-08｜统计范围：所提供的过去 24 小时数据**

> 数据口径：项目标识为 `qwibitai/nanoclaw`，但所提供的 Issue/PR 链接均指向 `nanocoai/nanoclaw`；下文按条目给定仓库生成链接，归属关系需进一步核实。部分摘要被截断，分析仅基于可见内容。

## 1. 今日速览

过去 24 小时，NanoClaw 有 **1 条 Issue、3 条 PR 更新**，未见 Issue 关闭、PR 合并或关闭，也没有新版本发布。活动主要集中在 **macOS 本地 iMessage 后端的消息投递可靠性及旧安装迁移**，问题报告后已有两个关联修复 PR，但均尚未合并。另有机器人提交代理运行镜像更新 PR，属于运行环境维护。整体呈现**低量、聚焦型活跃**：问题到候选修复的响应链路已经形成，但修复交付、测试验证及社区反馈仍待观察。  
关联：[问题 #4647](https://github.com/nanocoai/nanoclaw/issues/4647) · [后端修复 #4648](https://github.com/nanocoai/nanoclaw/pull/4648) · [安装迁移 #4649](https://github.com/nanocoai/nanoclaw/pull/4649) · [镜像更新 #4646](https://github.com/nanocoai/nanoclaw/pull/4646)

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR；以下均为待合并进展，不能视为已交付。**

| PR | 主要推进 | 当前状态与意义 |
|---|---|---|
| [#4648：本地 iMessage 后端原生化](https://github.com/nanocoai/nanoclaw/pull/4648) | 将本地后端切换到 `@spectrum-ts/imessage-local` | OPEN；拟解决联系人消息无法可靠送达、误走 SMS 等问题，是本次修复链路的核心 |
| [#4649：更新 `/add-imessage` 并迁移旧安装](https://github.com/nanocoai/nanoclaw/pull/4649) | 配套安装新本地后端，并迁移已有本地安装 | OPEN；明确依赖 #4648，补齐存量用户升级路径 |
| [#4646：代理镜像刷新](https://github.com/nanocoai/nanoclaw/pull/4646) | 为 `v2026.11.0` 更新 hardened image 至 `v2026.11.0-20261207T0638` | OPEN；属于镜像引用更新，摘要未说明具体安全修复，不宜推断修复了特定漏洞 |

**整体推进程度：**已从缺陷报告推进到“后端替换＋安装迁移”的候选方案，但尚无合并或发布证据，实际改善仍需等待落地验证。

## 3. 社区热点

### iMessage 本地后端成为唯一明确的讨论焦点
[Issue #4647](https://github.com/nanocoai/nanoclaw/issues/4647) 与 [PR #4648](https://github.com/nanocoai/nanoclaw/pull/4648)、[PR #4649](https://github.com/nanocoai/nanoclaw/pull/4649) 形成完整关联，均由 `amarcin-ai` 提交。背后的诉求不仅是“能发消息”，还包括：

- 正确选择 iMessage 服务，避免意外回落到 SMS；
- 保证给部分联系人及所有者本人私聊的消息能够可靠送达；
- 让旧安装具备可执行的升级路径，而非仅解决新装场景。

**热度限制：**Issue 评论为 0，所有条目均为 0 个 👍；PR 评论数缺失，不能按 0 处理。因此只能判定其为**工作集中点**，不能称为已有广泛社区讨论的热点。

## 4. Bug 与稳定性

以下严重程度为基于可见影响的分析判断，并非维护者官方评级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：核心消息投递可靠性** | macOS 本地后端使用 `chat-adapter-imessage@0.1.1`，报告称通过 bare buddy 发送时可能选错服务；部分联系人收不到消息，或收到 SMS 而非 iMessage，涉及所有者本人私聊。报告环境包括 `v2026.11.0`（`7189cc58`）及 `channels` 分支相关提交 | 已有 [fix PR #4648](https://github.com/nanocoai/nanoclaw/pull/4648)，尚未合并；原始报告：[Issue #4647](https://github.com/nanocoai/nanoclaw/issues/4647) |
| **中：旧安装升级路径缺失** | 问题报告指出现有适配器缺少升级路径；如果仅替换后端而不处理存量安装，可能留下配置或依赖迁移负担 | 已有 [fix PR #4649](https://github.com/nanocoai/nanoclaw/pull/4649)，依赖 #4648，尚未合并 |

本批数据**没有独立的崩溃报告，也不足以确认上述问题属于近期回归**。

## 5. 功能请求与路线图信号

- **本地 iMessage 原生后端与迁移配套具有较强近期落地信号。**两项需求均已对应具体 PR，而非停留在建议阶段；若进入后续版本，应重点核对新装、旧安装迁移及正确服务投递是否一并完成。但目前没有合并记录、里程碑或发布日期，不能承诺进入下一版本。  
  链接：[后端 #4648](https://github.com/nanocoai/nanoclaw/pull/4648) · [迁移 #4649](https://github.com/nanocoai/nanoclaw/pull/4649)
- **运行镜像维护持续推进。**机器人发起的 hardened image 更新显示项目仍在维护现有版本的运行环境，但这不是新的功能发布。  
  链接：[镜像更新 #4646](https://github.com/nanocoai/nanoclaw/pull/4646)

本批数据未出现独立的新功能请求，路线图信号以稳定性和可维护性改进为主。

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论内容**；以下仅来自问题正文及 PR 摘要，不代表多位用户的共识。

- **核心痛点：发送结果不可信。**对个人 AI 助手而言，消息没有送达或走错服务，会直接影响用户对通信执行结果的信任。报告具体涉及部分联系人及所有者本人私聊。  
  链接：[Issue #4647](https://github.com/nanocoai/nanoclaw/issues/4647) · [PR #4648](https://github.com/nanocoai/nanoclaw/pull/4648)
- **使用场景：macOS 本地 iMessage 接入及已有部署升级。**用户需要的不只是替换底层依赖，还包括已有安装继续工作的迁移方案。  
  链接：[Issue #4647](https://github.com/nanocoai/nanoclaw/issues/4647) · [PR #4649](https://github.com/nanocoai/nanoclaw/pull/4649)

目前没有明确的满意评价，也没有修复后验证反馈。

## 7. 待处理积压

所列条目均创建于 **2026-12-07**，**无法据此识别长期未响应的积压**。当前应优先关注以下待办，而不是将其标记为陈旧条目：

1. **优先审查核心后端修复。**建议验证部分联系人、所有者本人私聊，以及 iMessage/SMS 服务选择行为。  
   链接：[PR #4648](https://github.com/nanocoai/nanoclaw/pull/4648)
2. **协调依赖 PR 与迁移验证。**建议联合检查后端切换和旧安装迁移，避免只完成新安装链路。  
   链接：[PR #4649](https://github.com/nanocoai/nanoclaw/pull/4649)
3. **补齐问题确认与闭环反馈。**当前 Issue 尚无评论，可优先确认复现范围，并在修复落地后记录验证结果。  
   链接：[Issue #4647](https://github.com/nanocoai/nanoclaw/issues/4647)
4. **核验镜像更新依据。**建议在合并前确认镜像来源、测试结果及 hardened image 的具体变更。  
   链接：[PR #4646](https://github.com/nanocoai/nanoclaw/pull/4646)

**健康度结论：**项目对具体通信故障已形成候选修复与迁移配套，这是积极信号；但当前尚未完成审查、合并和用户验证，不能据此认定 iMessage 稳定性问题已经解决。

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

# LobsterAI 项目动态日报
**日期：2026-12-08**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> 数据口径：以下基于所提供的过去 24 小时更新记录。PR 的 `CLOSED` 状态不等于已合并，本文统一称为“已关闭”，不将其直接视为已进入主分支；PR 评论数缺失，无法据此判断讨论热度。

## 1. 今日速览

过去 24 小时共更新 **17 条 PR、1 条 Issue**，其中 15 条 PR 已关闭、2 条仍开放，开发活动较活跃，但实际合并数量无法从现有数据确认。工作重点集中在 **长会话资源管理、Cowork/DSH 会话一致性、远程同步和 IM 交互能力**，整体更偏向可靠性建设，而非单纯扩展功能。新增能力主要包括跨平台 IM 斜杠命令、内联工具审批，以及仍在开放中的自定义动画桌面伙伴。社区侧仅记录到一条账号禁用申诉，尚不足以判断是否存在普遍性问题；今日无新版本发布。[PR 动态](https://github.com/netease-youdao/LobsterAI/pulls) · [账号申诉 #3314](https://github.com/netease-youdao/LobsterAI/issues/3314)

## 2. 项目进展

### 可靠性主线：减少长时间运行与跨端状态异常

| 方向 | 重要 PR 与状态 | 进展及价值 |
|---|---|---|
| 长会话资源管理 | [#3319](https://github.com/netease-youdao/LobsterAI/pull/3319) · 已关闭 | 历史文件改为按需读取，产物缓存最多保留 4 个会话，非当前会话内容上限为 16 MiB；回收空闲 DSH 会话和后台页面资源，同时保护执行中的任务。针对桌面助手持续使用时的资源累积。 |
| 监控开销控制 | [#3321](https://github.com/netease-youdao/LobsterAI/pull/3321) · 已关闭 | 针对新增内存遥测带来的远端事件量、冷却机制及空闲轮询问题进行节流。PR 给出的全量上报预测为每日新增约 126 万至 350 万以上事件，属于容量估算，而非已发生的实际增量。 |
| 追问投递与同步 | [#3327](https://github.com/netease-youdao/LobsterAI/pull/3327) · 已关闭 | 引入追问乐观提交状态、确定性请求 ID、模糊 IPC 失败后的提交回执查询和幂等重试去重，改善“是否发送成功”的不确定性。 |
| 历史同步与恢复 | [#3323](https://github.com/netease-youdao/LobsterAI/pull/3323) · 已关闭 | 细分历史记录的可同步性、归属和跳过原因，并改进文件重试，让同步失败更可解释。 |
| 会话删除一致性 | [#3317](https://github.com/netease-youdao/LobsterAI/pull/3317)、[#3311](https://github.com/netease-youdao/LobsterAI/pull/3311) · 已关闭 | 统一删除回执及清理路径，防止已分离的旧日志重新出现为空会话，同时保留包含用户内容的记录。 |

### 交互能力：审批与 IM 使用链路进一步完善

- **内联工具审批**：[PR #3316](https://github.com/netease-youdao/LobsterAI/pull/3316) 已关闭。将会话级工具审批移至输入框上方的可折叠区域，特殊请求仍保留弹窗，并加入同步恢复界面和 DSH 清理逻辑。方向是降低任务执行过程中的交互打断。
- **跨平台 IM 命令**：[PR #3313](https://github.com/netease-youdao/LobsterAI/pull/3313) 已关闭。将原先微信专用的硬编码斜杠命令替换为覆盖飞书、微信、钉钉、企业微信、QQ、Telegram、Discord、POPO 的统一命令子系统。
- **飞书上下文修复**：[PR #3324](https://github.com/netease-youdao/LobsterAI/pull/3324) 已关闭。补充引用文本、富文本链接目标和连接前历史消息读取能力，并按接收机器人的凭据与当前上下文限定历史访问。
- **重复图片读取优化**：[PR #3320](https://github.com/netease-youdao/LobsterAI/pull/3320) 已关闭。复用当前请求中已可见的相同图片，减少重复像素发送和对可缓存提示前缀的干扰。
- **界面细节修正**：[PR #3328](https://github.com/netease-youdao/LobsterAI/pull/3328) 已关闭，调整产物部署按钮图标与文字的居中显示。

**总体判断：**今日推进覆盖资源生命周期、消息投递、同步恢复和多平台交互等基础链路，属于较扎实的稳定性迭代。但缺少合并标记、完整验证结果和新版本，尚不能量化为“已交付给用户”的改进。

## 3. 社区热点

### 唯一可确认的用户讨论：账号禁用申诉
[Issue #3314：申诉：账号被禁用，申请解封](https://github.com/netease-youdao/LobsterAI/issues/3314)  
**状态：开放｜评论：1｜👍：0**

用户称桌面端登录时提示账号被禁用，无法进入应用，并推测与此前通过 DSH 签到插件调用内置模型接口有关；其表示已停止相关服务并清理凭据。

背后的诉求不仅是恢复账号访问，也包括明确第三方插件、接口调用方式与风控规则之间的边界。**触发原因目前仅为用户推测，不能认定为风控误判或产品缺陷。**

### 开发侧关注点：可靠性与个性化并行

- **长会话内存与遥测开销**形成连续改进链路，体现维护者同时关注客户端资源和服务端监控成本。[#3319](https://github.com/netease-youdao/LobsterAI/pull/3319) · [#3321](https://github.com/netease-youdao/LobsterAI/pull/3321)
- **自定义动画桌面伙伴**体现个人助手的形象定制方向，但仍处于开放 PR 阶段。[#3312](https://github.com/netease-youdao/LobsterAI/pull/3312)

由于所有 PR 评论数均缺失、已提供记录的点赞数均为 0，无法可靠评选“讨论最多”或“反应最多”的 PR。以上为主题关注点，不是热度排名。

## 4. Bug 与稳定性

以下按潜在用户影响排序，**不是项目官方严重等级**；多数问题来自修复 PR 描述，并非今日新增用户报障。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| 高：访问受阻 | 用户账号被禁用，无法登录使用；原因未核实，属于账号处理事项。[#3314](https://github.com/netease-youdao/LobsterAI/issues/3314) | 未见关联 fix PR，需支持或风控核查。 |
| 高：资源持续占用 | 长会话、历史预读、后台页面及 DSH 会话资源保留可能影响持续使用。[#3319](https://github.com/netease-youdao/LobsterAI/pull/3319) | 已有修复 PR，已关闭；合并及发布情况未知。 |
| 中高：消息投递不确定 | IPC 模糊失败下，追问提交结果可能不明确；需要回执查询与重试去重。[#3327](https://github.com/netease-youdao/LobsterAI/pull/3327) | 已有修复 PR，已关闭。 |
| 中高：IM 生图链路失效 | 首次消息或 `/new` 重置后的媒体偏好绑定、图片结果返回和交付链路需要修复。[#3326](https://github.com/netease-youdao/LobsterAI/pull/3326) | **fix PR 开放中**，是当前明确未完成的功能修复项。 |
| 中：历史上下文缺失 | 飞书引用文本、链接目标及历史读取不足，影响模型理解上下文。[#3324](https://github.com/netease-youdao/LobsterAI/pull/3324) | 已有修复 PR，已关闭。 |
| 中：会话与同步异常 | 空会话重新出现、删除清理路径重复，以及历史同步跳过原因不清晰。[#3311](https://github.com/netease-youdao/LobsterAI/pull/3311) · [#3317](https://github.com/netease-youdao/LobsterAI/pull/3317) · [#3323](https://github.com/netease-youdao/LobsterAI/pull/3323) | 均已有对应 PR，已关闭。 |
| 中：监控额外负担 | 内存采样上报与空闲轮询存在潜在容量和开销问题。[#3321](https://github.com/netease-youdao/LobsterAI/pull/3321) | 已有节流修复 PR，已关闭。 |

**未见明确的崩溃报告。**稳定性工作的覆盖面较广，但需继续用发布后指标验证内存占用、投递成功率和同步恢复效果。

## 5. 功能请求与路线图信号

当前唯一 Issue 是账号申诉，**没有直接的用户新功能请求**。以下仅根据开发 PR 判断方向，不构成官方版本承诺。

- **自定义动画桌面伙伴：个性化方向最明确。**  
  开放中的 [PR #3312](https://github.com/netease-youdao/LobsterAI/pull/3312) 包含角色设定图确认、动作图生成、九组动画、自建形象管理及本地素材保存，并复用生图工具和模型偏好。它是后续版本的候选功能，但尚不能确认交付时间。

- **跨平台 IM 统一操作：从渠道接入走向一致体验。**  
  [PR #3313](https://github.com/netease-youdao/LobsterAI/pull/3313) 与开放中的 [PR #3326](https://github.com/netease-youdao/LobsterAI/pull/3326) 表明，命令体系和重置后的媒体能力是近期连续建设方向。

- **可恢复、可解释的任务执行：强化个人助手底座。**  
  内联审批、提交回执、同步跳过原因和文件重试共同指向更清晰的任务状态与异常恢复体验。[#3316](https://github.com/netease-youdao/LobsterAI/pull/3316) · [#3327](https://github.com/netease-youdao/LobsterAI/pull/3327) · [#3323](https://github.com/netease-youdao/LobsterAI/pull/3323)

## 6. 用户反馈摘要

**反馈来源仅限 [Issue #3314](https://github.com/netease-youdao/LobsterAI/issues/3314) 正文。**虽然记录显示有 1 条评论，但未提供评论内容，因此不能推断维护者是否回应，也无法提炼评论中的态度或处理结果。

- **真实痛点：**账号禁用直接阻断桌面端访问，用户寻求申诉和恢复使用。
- **使用场景：**用户曾借助插件进行自动签到，主要动机是减少账号切换等重复操作，体现了对自动化便利性的需求。
- **整改意愿：**用户表示已停止相关服务、清理登录凭据，反映其愿意调整使用方式。
- **信息缺口：**现有材料没有官方原因说明、申诉处理时效或恢复结果，也没有可确认的满意反馈。

## 7. 待处理积压与维护提醒

**所给数据仅覆盖近期记录，无法识别长期未响应的积压。**以下是当前需跟进事项，不应视为长期滞留。

| 待跟进项 | 当前情况 | 建议关注 |
|---|---|---|
| [账号申诉 #3314](https://github.com/netease-youdao/LobsterAI/issues/3314) | 12 月 7 日创建，仍开放，1 条评论 | 核实原因并提供明确申诉路径；涉及账号信息的材料宜通过私密渠道处理。 |
| [IM 生图修复 #3326](https://github.com/netease-youdao/LobsterAI/pull/3326) | 12 月 8 日创建，开放中 | 优先验证首次对话、`/new` 重置和图片交付链路，避免能力恢复不完整。 |
| [自定义桌面伙伴 #3312](https://github.com/netease-youdao/LobsterAI/pull/3312) | 12 月 7 日创建，12 月 8 日仍有更新 | 重点审查素材校验、本地存储、动画资源占用及模型偏好兼容性。 |
| [同名 PR #3325](https://github.com/netease-youdao/LobsterAI/pull/3325)、[#3322](https://github.com/netease-youdao/LobsterAI/pull/3322)、[#3318](https://github.com/netease-youdao/LobsterAI/pull/3318)、[#3315](https://github.com/netease-youdao/LobsterAI/pull/3315) | 均已关闭，标题为 `Liuzhq/2026.12.4`，摘要为空 | 不属于开放积压，但缺少内容说明，建议补充变更摘要及关闭原因，提高可追溯性。 |

**健康度结论：**项目呈现出较活跃、以稳定性修复为主的开发节奏，尤其重视长期运行和多端协作的边界问题。当前主要不确定性在于已关闭 PR 的实际合并与交付状态、修复后的验证结果，以及账号申诉的处理进展；暂无证据表明存在大范围故障或长期积压。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期：2026-12-08** · [项目仓库](https://github.com/moltis-org/moltis)

> **数据口径**：本日报依据提供的更新列表生成。10 条 PR 均标记为 `CLOSED`，未提供 `merged` 字段，因此下文仅确认“已关闭”，不将其等同于“已合并或已发布”。其中 #1351、#1348 的更新时间为 12 月 7 日，是否属于报告的精确 24 小时窗口仍需核验。

## 1. 今日速览

Moltis 本批次记录包含 **10 条已关闭 PR、0 条 Issue 更新、0 个新版本**，工作集中在安全加固、运行时修复和部署兼容性，而非大规模新增功能。安全相关改动最突出，覆盖本地模型模板边界、Webhook、宿主机执行约束、CodeQL 告警与依赖漏洞。工具与智能体运行方面，沙箱 PDF 读取、子智能体提供商故障切换、心跳配置执行等方向均有修复 PR。整体呈现**维护活跃、稳定性导向明显**的状态，但本批次 PR 作者均为 `penso`，且缺少评论及合并信息，尚不足以判断社区讨论热度和实际交付完成度。  
相关：[安全加固 #1355](https://github.com/moltis-org/moltis/pull/1355) · [工具修复 #1349](https://github.com/moltis-org/moltis/pull/1349) · [依赖治理 #1346](https://github.com/moltis-org/moltis/pull/1346)

## 2. 项目进展

以下 PR 均为**已关闭，合并状态待核验**。

| 方向 | 重要进展及意义 | PR |
|---|---|---|
| 安全边界 | 加固本地 LLM 聊天模板角色分隔符处理、未认证 Webhook 入口，以及无容器 `exec` / `restricted-host` 沙箱约束。面向模型输入与工具执行之间的高风险边界。 | [#1355](https://github.com/moltis-org/moltis/pull/1355) |
| 静态安全扫描 | 针对路径处理、DOM 渲染、子进程参数、Webhook 反序列化、加密 nonce 初始化和凭证传输处理可操作的 CodeQL 告警。 | [#1353](https://github.com/moltis-org/moltis/pull/1353) |
| 依赖安全 | 升级 zip 至 9.9，移除旧版 rustls 0.22 / rustls-webpki 0.102；摘要称处理剩余 11 项 Dependabot 告警中的 10 项。 | [#1346](https://github.com/moltis-org/moltis/pull/1346) |
| 打包与部署 | 修复 Nix flake、Docker 更新提示、Windows hooks，以及 Apple Container 的代理/DNS 问题，覆盖多平台安装和运行链路。 | [#1354](https://github.com/moltis-org/moltis/pull/1354) |
| 心跳与工具控制 | 让 `CronService` 执行心跳 `active_hours` 配置，并接入 `tool_controls`，改善配置与实际行为不一致的问题。 | [#1352](https://github.com/moltis-org/moltis/pull/1352) |
| 执行与模型适配 | 调整配对节点 `exec` 工具 schema 与非 shell 校验，同时修复 DeepSeek Flash reasoning 和桌面端模型选择器问题。 | [#1351](https://github.com/moltis-org/moltis/pull/1351) |
| 运行时与生命周期 | 修复日期时间注入、`web_fetch` User-Agent、技能 YAML 引号和生命周期 hook 分发。 | [#1350](https://github.com/moltis-org/moltis/pull/1350) |
| 子智能体可靠性 | 将空 `active_tools: []` 视为不覆盖默认配置，并为 `spawn_agent` 增加提供商故障切换。 | [#1349](https://github.com/moltis-org/moltis/pull/1349) |
| 沙箱文档读取 | 为 Docker、Podman、Apple Container、RestrictedHost 中的 `Read` 工具增加 PDF 文本提取支持，并统一有界字节读取路径。 | [#1347](https://github.com/moltis-org/moltis/pull/1347) |
| 语音服务连续性 | 替换 19 个计划于 2026-12-31 到期的 ElevenLabs Default voice ID，改用官方非到期 Infinity 替代项。 | [#1348](https://github.com/moltis-org/moltis/pull/1348) |

**整体推进判断**：这是一批覆盖面较广的“可靠性收敛”工作，主要价值在于降低安全风险、消除跨环境差异，以及提高智能体任务执行成功率。由于缺少 diff、测试结果与合并记录，不能进一步量化完成度，也不能确认这些改动已进入可用版本。

## 3. 社区热点

**无法形成可信的讨论热度排名**：本批次没有 Issue 更新；所有 PR 的评论数均为 `undefined`，不能按 0 条处理；所有 PR 的 👍 均为 0。

从议题重要性而非互动量看，值得关注的是：

- **智能体执行权限与输入边界**：模板角色分隔符、Webhook 和宿主机执行约束被集中处理，体现安全边界治理的重要性；不能据此认定已有公开利用或事故。[#1355](https://github.com/moltis-org/moltis/pull/1355)
- **多环境部署一致性**：Nix、Windows、Docker、Apple Container 同批修复，显示维护范围已覆盖多种部署路径。[#1354](https://github.com/moltis-org/moltis/pull/1354)
- **模型兼容与任务容错**：部分模型自动填写空可选字段会影响子智能体工具配置，相关 PR 同时引入提供商故障切换，指向“任务不中断”的工程诉求。[#1349](https://github.com/moltis-org/moltis/pull/1349)

## 4. Bug 与稳定性

**本窗口没有新增 Bug Issue 记录**。下表为 PR 摘要中反映的既有问题，按潜在影响排序；这不是官方漏洞评级。各项均已有 fix PR，但合并及发布状态未确认。

| 优先级 | 问题与潜在影响 | 修复记录 |
|---|---|---|
| 高：安全边界 | 本地模型模板、Webhook 入口、无容器宿主执行及沙箱约束需要加固。 | [#1355](https://github.com/moltis-org/moltis/pull/1355) |
| 高：代码与依赖安全 | 路径、DOM、凭证传输等扫描告警，以及旧依赖安全告警需要处理；具体可利用条件未提供。 | [#1353](https://github.com/moltis-org/moltis/pull/1353)、[#1346](https://github.com/moltis-org/moltis/pull/1346) |
| 中：执行与调度可靠性 | 配对节点执行校验、心跳活跃时段和工具控制存在行为不一致风险。 | [#1351](https://github.com/moltis-org/moltis/pull/1351)、[#1352](https://github.com/moltis-org/moltis/pull/1352) |
| 中：子智能体任务可用性 | 空 `active_tools` 处理不当可能影响工具可用性；提供商故障切换用于提升调用韧性。 | [#1349](https://github.com/moltis-org/moltis/pull/1349) |
| 中：构建与部署 | Nix 构建、Windows hooks、容器网络等问题可能阻碍安装或运行。 | [#1354](https://github.com/moltis-org/moltis/pull/1354) |
| 中：外部服务兼容期限 | 19 个语音 ID 面临年底到期，需关注替换项的实际发布情况。 | [#1348](https://github.com/moltis-org/moltis/pull/1348) |
| 一般：工具功能与运行时 | 沙箱 PDF 读取原先返回 `unsupported_in_sandbox`；日期时间、抓取请求及 hooks 等行为也有修复。 | [#1347](https://github.com/moltis-org/moltis/pull/1347)、[#1350](https://github.com/moltis-org/moltis/pull/1350) |

## 5. 功能请求与路线图信号

今日没有可核验的新增功能请求。已有 PR 指向以下近期候选方向，**不构成下一版本承诺**：

- **补齐沙箱内的文档处理能力**：PDF 文本读取从宿主环境扩展到多种沙箱后，文档分析任务将更少依赖退出隔离环境。关联需求：[Issue #1328](https://github.com/moltis-org/moltis/issues/1328)；实现候选：[PR #1347](https://github.com/moltis-org/moltis/pull/1347)。
- **提升多智能体任务容错能力**：`spawn_agent` 的工具参数兼容与提供商故障切换，表明子智能体调用可靠性是近期改进方向。[PR #1349](https://github.com/moltis-org/moltis/pull/1349)
- **强化后台自动化可控性**：心跳活跃时段和工具控制修复，指向更准确的调度约束，而非新增调度产品能力。[PR #1352](https://github.com/moltis-org/moltis/pull/1352)

## 6. 用户反馈摘要

**没有提供 Issue 评论正文，因此无法提炼真实用户原话、满意度或不满意评价。** 从修复记录只能识别以下待核验的使用痛点：

- 隔离会话中无法读取 PDF 文本，影响沙箱内文档处理流程。[#1347](https://github.com/moltis-org/moltis/pull/1347)
- 部分模型自动生成空可选参数，导致子智能体工具配置与预期不符。[#1349](https://github.com/moltis-org/moltis/pull/1349)
- 心跳配置存在“已配置但未按预期执行”的问题。[#1352](https://github.com/moltis-org/moltis/pull/1352)
- 不同平台的构建、hooks 和容器网络差异增加部署摩擦。[#1354](https://github.com/moltis-org/moltis/pull/1354)

以上是根据工程修复反推的场景，不应当作用户评论或社区共识。

## 7. 待处理积压

现有数据不含开放 Issue/PR 的等待时长，**无法识别长期未响应的积压项**。建议维护者重点核验：

1. **剩余依赖告警的处置说明**：#1346 提到仍有一项未参与编译的传递依赖 `rsa 0.9.10` 告警，应保留不受影响的依据及后续跟踪计划。[PR #1346](https://github.com/moltis-org/moltis/pull/1346)
2. **安全修复的合并与发布闭环**：确认安全 PR 是已合并、被替代还是仅关闭，避免将关闭状态误认为用户已获得修复。[PR #1355](https://github.com/moltis-org/moltis/pull/1355) · [PR #1353](https://github.com/moltis-org/moltis/pull/1353)
3. **语音 ID 到期前的交付安排**：距 12 月 31 日还有 23 天，建议确认替换改动的发布版本及现有配置是否需要用户操作。[PR #1348](https://github.com/moltis-org/moltis/pull/1348)

**健康度结论**：本批次显示出积极的维护与安全治理投入，但“PR 已关闭”到“修复已交付”之间仍有信息缺口。后续最值得关注的是合并状态、测试验证与发布说明，而不是仅凭关闭数量判断问题已解决。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-12-08**

> **数据口径**：本报依据所提供的 GitHub 快照生成。项目名称沿用 CoPaw，但条目链接均指向 `agentscope-ai/QwenPaw`，下文按数据中的仓库地址引用。PR 的 `CLOSED` 状态不等同于已合并；部分条目最后更新于 12 月 7 日，仍纳入本次观察，但不视为确定的当日变更。当前没有新版本发布。

## 1. 今日速览

过去 24 小时汇总记录 **12 条 Issue 更新、12 条 PR 更新**，其中开放 Issue 10 条、开放 PR 8 条，项目开发与问题反馈较为活跃。工作重心集中在**密钥泄露防护、模型流中断恢复、聊天界面稳定性，以及外部 Agent 的模型选择**，多项用户反馈已出现对应修复或功能 PR。社区讨论深度仍有限：Issue 最高评论数为 3，全部点赞数为 0，PR 评论数据缺失，尚不能据此判断广泛共识。整体来看，项目反馈到代码的响应较快，但关键修复仍待合并验证，且本次没有发布可供用户升级的新版本。

## 2. 项目进展

### 已关闭的重要 PR：方向明确，落地状态仍需核验

| PR | 推进方向 | 状态与判断 |
|---|---|---|
| [#9118 插件包求值等待共享 Host SDK 安装](https://github.com/agentscope-ai/QwenPaw/pull/9118) | 针对直接冷启动进入 `/mcp` 导致整页崩溃的问题，调整插件加载时序。 | 当日关闭；涉及核心入口可用性，但**未提供合并证据**，不能认定修复已进入主线。 |
| [#9111 通过 SSH 接入选定远程 Agent](https://github.com/agentscope-ai/QwenPaw/pull/9111) | 允许 Web Console 连接另一台机器上的 QwenPaw 服务，并选择加入远程 Agent。 | 当日关闭；代表跨机器 Agent 管理方向，是否已交付需核实。 |
| [#9112 从 Agent 设置打开官方 Harness 插件](https://github.com/agentscope-ai/QwenPaw/pull/9112) | 改善 Agent 配置与插件入口的衔接。 | 当日关闭；摘要主要为模板，无法确认具体实现范围。 |
| [#9114 读取时规范化旧版无时区时间戳](https://github.com/agentscope-ai/QwenPaw/pull/9114) | 避免旧 `chats.json` 记录与带时区时间比较时触发 `TypeError`。 | 快照显示最后更新于 12 月 7 日，且带有 `Close-and-review-later` 标签；**不应视为今日已完成修复**。 |

**进展评估**：本次活动覆盖插件加载、远程管理和历史数据兼容性，但由于缺少合并记录，无法量化实际进入主线的成果。更明确的积极信号是：流恢复、凭据脱敏、ACP 模型选择均已有开放 PR，说明相关反馈正在转化为实现。

## 3. 社区热点

> 当前热点主要依据 Issue 评论数与关联开发活动判断；PR 评论数为 `undefined`，不作热度排名。

- **模型选择覆盖不生效：评论最多，3 条。**  
  [Issue #9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) 报告 `qwenpaw task --model` 被配置重载静默覆盖。背后诉求是模型路由的可预测性：用户需要确信一次任务实际使用了指定模型，而不是全局默认模型。

- **消息队列与长任务迭代语义：各 2 条评论，但均按 invalid 关闭。**  
  [#9127](https://github.com/agentscope-ai/QwenPaw/issues/9127) 关注运行中提交的消息直接进入当前回合；[#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) 关注 steer 续接与工具调用共享迭代预算。两者共同反映用户对“插话、排队、继续执行、任务结束”边界的困惑。**关闭不代表已修复**，也不能仅凭摘要判断关闭原因。

- **密钥明文输出：讨论量不高，但风险突出。**  
  [Issue #9122](https://github.com/agentscope-ai/QwenPaw/issues/9122) 指出 API Key 出现在对话与工具回显中，已有 [PR #9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) 尝试统一脱敏。诉求已从文件访问控制延伸至输出、事件和记录留存层面的防泄露。

- **外部 ACP Agent 模型选择：需求与实现同步出现。**  
  [Issue #9128](https://github.com/agentscope-ai/QwenPaw/issues/9128) 与 [PR #9129](https://github.com/agentscope-ai/QwenPaw/pull/9129) 对应，说明用户希望按 runner 固定模型，而非完全依赖外部 Agent 默认配置。

## 4. Bug 与稳定性

以下优先级为本报依据潜在影响所作评估，并非官方定级。

| 优先级 | 问题与影响 | 修复进度 |
|---|---|---|
| **高：凭据泄露** | [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)：API Key 明文进入对话与工具输出，可能随记录、截图或转发扩散。 | **有开放 PR**：[#9132](https://github.com/agentscope-ai/QwenPaw/pull/9132)，覆盖助手文本、推理、工具输出及新写入记录等出口；不能据此认定历史泄露已被清理。 |
| **高：回合中断** | [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)：已输出部分内容后，上游流空闲 30 秒导致回合终止，现有逻辑不重试。 | **有对应方向的开放 PR**：[#9133](https://github.com/agentscope-ai/QwenPaw/pull/9133)，为已输出内容后的可恢复中断引入重试与退避。 |
| **高：整页崩溃** | [PR #9118](https://github.com/agentscope-ai/QwenPaw/pull/9118) 披露直接加载 `/mcp` 时插件初始化顺序引发崩溃。 | 修复 PR 已关闭，**合并与发布状态未知**。 |
| **中高：渠道错误波及运行时** | [PR #9109](https://github.com/agentscope-ai/QwenPaw/pull/9109) 针对消息投递、流式输出及清理失败可能干扰 Agent 运行、会话持久化与用量提交的问题。 | **开放中**，拟将渠道交付失败与 Agent 执行隔离。 |
| **中：模型覆盖失效** | [#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)：CLI `--model` 被忽略，影响模型选择的可靠性。 | 本批数据中**未见对应 fix PR**。 |
| **中：平台终端不可用** | [#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)：托管实例提示设置用户无法控制的环境变量，另有插件 `/terminal` 路径报错。 | **未见对应 fix PR**；需厘清平台认证与自部署前置条件。 |
| **中：重复提交与流式阅读体验** | [#9123](https://github.com/agentscope-ai/QwenPaw/pull/9123) 防止快速点击重复提交；[#9124](https://github.com/agentscope-ai/QwenPaw/pull/9124) 保留流式消息与阅读位置。 | 两个 PR 均开放；后者标记 `size/XXXL`，需重点验证历史切换、多标签页和滚动行为。 |
| **中：特定平台性能异常** | [#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116)：UOS 20、ARM64 麒麟设备使用 Chrome 访问 Console 时明显卡顿。 | **未见对应 fix PR**，需要可复现环境与性能分析。 |
| **待确认：Nightly 回归** | [PR #9131](https://github.com/agentscope-ai/QwenPaw/pull/9131) 标题指向 Nightly 203 回归修复。 | **开放中**，但摘要未提供实际变更，无法评估受影响范围。 |

另外，[#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) 与 [#9127](https://github.com/agentscope-ai/QwenPaw/issues/9127) 已按 invalid 关闭，应与仍待确认的有效 Bug 分开统计。

## 5. 功能请求与路线图信号

- **较强近期信号：外部 ACP runner 按模型运行。**  
  [#9128](https://github.com/agentscope-ai/QwenPaw/issues/9128) 已有 [PR #9129](https://github.com/agentscope-ai/QwenPaw/pull/9129)，拟增加可选的 per-runner `model` 设置，并利用 ACP 模型选择能力。已有实现候选，但下一版本是否纳入仍取决于评审。

- **中期架构信号：团队拥有的 Runtime。**  
  [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) 提议将共享空间能力迁移为 Hub 团队 Runtime，支持成员使用各自账号访问共享 Agent、会话与文件，并保留操作者身份。提案方称已有运行实现，但本批数据未见对应上游 PR，不能视为官方承诺。

- **成本与带宽优化：Responses API 服务端续传。**  
  [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117) 希望开放 `previous_response_id` 与 `store`，减少多轮图像任务重复上传历史内容。暂无对应 PR，仍处需求阶段。

- **执行可控性与免费渠道适配。**  
  [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) 请求“直接执行／禁止预探索”模式；[#9120](https://github.com/agentscope-ai/QwenPaw/issues/9120) 建议供应商 QPM 预设及更合理的 429 暂停策略。两者共同指向**请求预算感知与可预测执行**，但暂无实现候选。

- **开发基础设施方向：官网静态站迁移。**  
  [PR #9110](https://github.com/agentscope-ai/QwenPaw/pull/9110) 拟由 Vite SPA 迁至 Next.js 静态导出，构建目录从 `website/dist` 改为 `website/out`。仍为开放 PR，属于网站工程变更，不应解读为 Agent 核心运行时迁移。

## 6. 用户反馈摘要

**说明：数据未提供评论正文，以下仅依据 Issue 描述归纳，不能视为对评论内容或整体满意度的统计。**

| 使用场景 | 真实痛点 |
|---|---|
| 免费模型完成简单 CLI 任务 | 用户报告 Agent 在执行前探索约 25 步，叠加限流与重试后任务未完成，并影响后续定时任务；强调“少调用、直接做、可约束”。见 [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)、[#9120](https://github.com/agentscope-ai/QwenPaw/issues/9120)。 |
| 桌面端长时间流式任务 | 已收到部分结果并不代表任务能可靠完成；超时中断和迭代预算行为削弱用户对长任务持续执行的信心。见 [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)、[#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)。 |
| 托管平台使用内置终端 | 用户无法修改宿主进程环境变量，部署提示与实际权限不匹配；同时反馈插件独立入口可用，但整页路径报错。见 [#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)。 |
| 处理包含密钥的配置与工具结果 | 文件读取防护不足以阻止密钥被再次输出，用户需要默认脱敏，而不是事后轮换止损。见 [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)。 |

本批反馈以问题报告为主，**没有足够明确的正向评价可用于判断满意度提升**。

## 7. 待处理积压与维护建议

本次数据仅覆盖约两天，**无法识别真正长期未响应的积压**；以下是值得继续跟踪的开放事项，而非“长期无人处理”结论：

1. **优先收敛安全与中断修复**：评审 [#9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) 和 [#9133](https://github.com/agentscope-ai/QwenPaw/pull/9133)，重点验证分片流中的密钥脱敏、正常文本误判，以及重试后的输出一致性。
2. **明确无对应 PR 的关键问题归属**：[模型覆盖失效 #9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)、[平台终端 #9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)、[ARM64 性能 #9116](https://github.com/agentscope-ai/QwenPaw/issues/9116) 均值得明确复现与负责人。
3. **补齐关闭原因与合并状态**：[插件崩溃修复 #9118](https://github.com/agentscope-ai/QwenPaw/pull/9118) 和 [旧时间戳兼容 #9114](https://github.com/agentscope-ai/QwenPaw/pull/9114) 应说明是否被替代、延期或已落地，避免用户把“关闭”误认为“已解决”。
4. **加强大体量 PR 的验证与拆分评估**：[聊天流式状态 #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124)、[官网迁移 #9110](https://github.com/agentscope-ai/QwenPaw/pull/9110)、[渠道故障隔离 #9109](https://github.com/agentscope-ai/QwenPaw/pull/9109) 均涉及较大变更，需关注评审成本与回归覆盖。

**健康度结论**：项目呈现“活跃反馈、快速提出补丁”的积极状态；当前主要短板不是缺少开发动作，而是关键修复的合并、验证、发布闭环尚不清晰。下一观察重点应是安全脱敏与流恢复能否进入可用版本，以及高风险关闭事项是否得到明确说明。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-08** · [GitHub 仓库](https://github.com/zeroclaw-labs/zeroclaw)

> 统计基于提供的近 24 小时更新快照。PR 的 `CLOSED` 状态不等于已合并；数据未提供 PR 评论数及 Issue 评论正文，因此不据此推断讨论热度或用户态度。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **4 条 Issue、8 条 PR 更新**，其中 7 条 PR 仍开放、1 条已关闭，整体呈现持续活跃、以功能开发和稳定性治理并行为主的状态。今日首要风险是 `serde_json` 安全公告及其对 CI 的影响：根目录依赖修复 PR 已关闭，但是否合并尚待确认，固件锁文件仍有升级诉求。功能侧重点集中在按请求难度选择思考级别、向模型传递推理强度，以及回合结束后的上下文摘要压缩，均尚未落地为已确认的合并成果。今日无新版本发布；从项目健康度看，问题发现后已有对应修复提交是积极信号，但安全修复覆盖面与运行时改动的验证仍需关注。  
相关：[安全扫描 #13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) · [依赖修复 #13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) · [思考级别 #13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)

## 2. 项目进展

### 安全依赖修复进入关闭状态，实际落地仍需核实
[PR #13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) 将根目录 `Cargo.lock` 中的 `serde_json` 从 **1.0.154 升至 1.0.157**，目标是修复 `RUSTSEC-2026-0649` 和 `RUSTSEC-2026-0650`。

- **推进价值**：处理依赖漏洞，并消除导致 `Security` 和 `CI Required Gate` 失败的已知原因。
- **状态边界**：提供的数据仅标为 `CLOSED`，不能据此认定已合并或 CI 已恢复。
- **剩余工作**：固件使用独立工作区锁文件，不能依赖根目录更新自动覆盖，见 [Issue #13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127)。

**整体判断：**今日可确认的关闭项集中于依赖安全治理；主要功能增量仍在审查队列中，尚无可确认的功能合并或版本交付。

## 3. 社区热点

当前样本中，评论最多的两条 Issue 均为 **1 条评论**，所有条目 👍 均为 0；PR 评论数缺失，因此以下是关注焦点，而非可量化的“高热讨论”。

| 议题 | 可见互动 | 背后诉求 |
|---|---:|---|
| [安全扫描失败 #13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) | 1 条评论 | 恢复依赖安全合规与 CI 可用性，避免阻塞其他贡献。 |
| [工具迭代达上限后污染会话记录 #13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) | 1 条评论 | 确保内部控制提示不会进入持久化对话，保持长期会话语义准确。 |
| [按请求难度选择思考级别 #13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)、[传递推理强度 #13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125) | 评论数未知 | 让思考配置与实际模型行为一致，并按任务复杂度分配推理资源。 |

## 4. Bug 与稳定性

以下按当前风险与影响排序；安全告警单独作为高优先级稳定性事项纳入。

### 高优先级：依赖安全告警及修复覆盖不足
- **问题**：[Issue #13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) 标记 `security`、`risk:high`，扫描报告 `RUSTSEC-2026-0649`。
- **影响**：相关依赖告警可导致安全检查及必需 CI 门禁失败；现有摘要不足以判断具体部署的可利用性。
- **修复状态**：[PR #13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) 已关闭，是否合并未知；[Issue #13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) 指出两个固件锁文件仍需更新，当前列表未见对应修复 PR。

### 中优先级：工具迭代上限后的会话记录污染
- **问题**：[Issue #13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130)，报告严重程度为 **S2：行为退化**。
- **表现**：达到 `max_tool_iterations` 后，合成的 user-role 总结提示可能被写入频道会话记录，伴随 `[turn-context]` 前导内容和重复用户行。
- **影响**：可能干扰后续上下文理解及会话记录的准确性；未见崩溃报告。
- **修复状态**：已有开放的 [PR #13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131)，拟将内部总结提示排除在频道记录之外。

### 当前低优先级、具有明确期限：OpenAI TTS 默认回退模型将停用
- **问题**：[Issue #13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) 报告 TTS provider 会回退至 `tts-1`；据报告，该模型将于 **2027-01-06** 停用，距日报日期约 29 天。
- **影响**：TTS 默认关闭，当前影响范围有限；依赖该回退行为的配置届时可能直接失败。
- **修复状态**：当前列表未见对应 fix PR。建议在停用前确认替代默认值及配置迁移说明。

## 5. 功能请求与路线图信号

以下均为**开放 PR 所体现的开发方向**，不代表已获维护者承诺或确定进入下一版本。

| 方向 | 当前提案 | 对用户的潜在价值与待观察点 |
|---|---|---|
| 自适应思考级别 | [PR #13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)：可选启用 `thinking.auto`，按请求难度选择 low/medium/high | 有望减少简单请求的额外开销，同时为复杂任务分配更多推理资源；需验证难度判断质量。 |
| 思考配置传递到模型 | [PR #13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125)：将回合思考级别作为 reasoning effort 发送 | 补齐 OpenAI 风格 provider 当前偏静态的推理强度配置，与自动思考提案形成互补。 |
| 长会话上下文管理 | [PR #13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123)：可选启用回合结束摘要压缩 | 面向上下文预算压力；该 PR 标记 `size:XL`，应重点验证摘要信息保留与历史回合边界。 |
| 媒体消息体验 | [PR #13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121)：将文本并入首个支持 caption 的媒体标记 | 减少图文被拆成两条消息的割裂感，涉及 Telegram、WhatsApp 等频道。 |
| Provider 扩展 | [PR #13129](https://github.com/zeroclaw-labs/zeroclaw/pull/13129)：新增可选的 LowRefusal 接入 | 扩充 OpenAI-compatible provider 选择，支持公开模型目录与所选 profile 的凭据。 |
| Docker 清理职责边界 | [PR #13128](https://github.com/zeroclaw-labs/zeroclaw/pull/13128)：提出有界的运行时文档例外 | 属于架构与治理提案，涉及 shell 清理所有权及沙箱清理权限，不能视为行为修复已完成。 |

**下一版本观察：**迭代上限记录修复、安全依赖更新和 TTS 兼容性处理具有更明确的问题驱动；思考级别、摘要压缩等能力虽已有实现提案，但是否进入下一版本仍取决于审查、测试及合并结果。

## 6. 用户反馈摘要

**未提供 Issue 评论正文，无法从评论中提炼满意度。**以下仅归纳报告者描述与 PR 的问题陈述：

- **长期会话需要“干净”的历史记录**：工具调用达到上限后，用户不应在持久化历史中看到内部提示或重复输入。对应 [Issue #13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130)。
- **默认配置应能平稳跨越服务商弃用周期**：TTS 用户可能依赖隐式回退值，模型停用会将兼容性问题变为运行失败。对应 [Issue #13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132)。
- **固件场景需要独立的依赖维护覆盖**：根目录修复不足以覆盖独立工作区，反映多构建目标下的维护一致性诉求。对应 [Issue #13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127)。
- **频道输出应保持图文关联**：媒体与说明文字分开发送影响阅读体验；这是 PR 作者提出的改进动机，不代表已形成广泛用户共识。对应 [PR #13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121)。

## 7. 待处理积压与维护提醒

**本批条目均创建于 2026-12-07，无法识别长期未响应积压，也无法判断维护者响应速度。**建议优先跟踪以下短期待办：

1. **确认安全修复闭环**：核实 [PR #13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) 是否合并、CI 是否恢复，并为 [固件锁文件 #13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) 落实修复。
2. **验证会话污染修复**：审查 [PR #13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131)，重点检查迭代上限路径的持久化记录与重复用户行回归测试。
3. **为 TTS 停用设置交付期限**：跟进 [Issue #13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132)，避免兼容性问题拖至服务停用时才暴露。
4. **协调运行时相关提案的验证**：对 [摘要压缩 #13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123)、[自动思考 #13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124) 和 [推理强度传递 #13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125) 进行组合测试，关注上下文预算、逐回合配置与 provider 行为的一致性。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*