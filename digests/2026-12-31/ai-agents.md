# OpenClaw 生态日报 2026-12-31

> Issues: 46 | PRs: 45 | 覆盖项目: 13 个 | 生成时间: 2026-12-31 02:05 UTC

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
**日期：2026-12-31**  
**项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> 数据口径：基于所提供的过去 24 小时更新快照；PR 仅展示 45 条中的 30 条。`CLOSED` 不等于已合并，以下不将关闭条目直接认定为已交付修复。未提供评论正文，用户反馈依据 Issue 描述提炼。

## 1. 今日速览

今日 OpenClaw 保持较高开发活跃度：**46 条 Issue 更新、45 条 PR 更新**，其中 Issue 新开或活跃 39 条、关闭 7 条，PR 待合并 38 条、合并或关闭 7 条。工作重心集中在**消息可靠交付、移动端弱网体验、会话状态一致性及升级兼容性**，更接近稳定性收敛，而非集中发布新功能。今日无新版本发布，多个修复仍停留在开放 PR 阶段，尚不能视为发布版问题已解决。最值得关注的是 main 构建回退发布版的数据库兼容问题，以及涉及外部内容信任处理的两项大范围安全敏感变更。  
相关：[升级回退 PR #236485](https://github.com/openclaw/openclaw/pull/236485) · [外部内容处理 PR #236742](https://github.com/openclaw/openclaw/pull/236742)

## 2. 项目进展

### 今日关闭的重要 PR

| 条目 | 推进内容 | 状态与交付判断 |
|---|---|---|
| [#236711：清理 OpenAI baseUrl 首尾空白](https://github.com/openclaw/openclaw/pull/236711) | 修正“校验使用 trim、返回却使用原始字符串”的不一致，降低接口地址配置失败风险 | PR 已关闭，对应 [Issue #236709](https://github.com/openclaw/openclaw/issues/236709) 也已关闭；是否合并需进一步核验 |
| [#236727：兼容带 `v` 前缀的版本号](https://github.com/openclaw/openclaw/pull/236727) | npm 不可用、更新器直接查询公共 registry 时，避免 `v2026.12.21` 一类输入触发 404 | 已关闭，未提供合并信息 |
| [#236725：提升 iOS 截图测试稳定性](https://github.com/openclaw/openclaw/pull/236725) | 等待键盘真正可用，减少键盘已出现但测试操作仍超时的问题 | 已关闭，属于测试可靠性方向 |

### 已关闭 Issue 所反映的收敛

- **长 PDF 输出中断却宣称完成**：[Issue #236109](https://github.com/openclaw/openclaw/issues/236109) 已关闭，涉及翻译、转录和表格提取等长输出任务；快照未展示关闭原因或对应修复。
- **cron 任务认领后未启动、状态长期停留 running**：[Issue #236569](https://github.com/openclaw/openclaw/issues/236569) 已关闭；原报告明确为代码阅读发现、尚未复现，不宜直接视为已确认线上故障。
- **可观测性与测试问题**：[追踪上下文归属 #236539](https://github.com/openclaw/openclaw/issues/236539)、[Doctor 工具检查测试 #236728](https://github.com/openclaw/openclaw/issues/236728) 已关闭，但缺少交付细节。

**进展判断：**可见进展以小范围修复和测试治理为主。项目存在明确的缺陷处理活动，但缺少合并记录及新版本，当前更适合评价为“持续收敛”，而不是“已完成一轮稳定性升级”。

## 3. 社区热点

### 讨论量最高：Windows 重启期间回复丢失

[Issue #236174](https://github.com/openclaw/openclaw/issues/236174) 有 **3 条评论**，为提供的 Issue 中最高。用户在 Telegram 等待回答时执行 Windows Gateway restart，回复既未送达，也没有失败提示。

背后诉求不是单纯避免进程中断，而是：**重启不能静默吞掉正在生成的结果，至少应恢复交付或明确告知失败。**

### 次高讨论：弱网恢复、只读检查与重启后顺序

以下条目各有 **2 条评论**：

- [Android 静默断连后等待 30–60 秒 #236730](https://github.com/openclaw/openclaw/issues/236730)：希望更快识别失效连接，同时不误伤正常慢回复。
- [只读更新检查修改 SQLite 文件 #236086](https://github.com/openclaw/openclaw/issues/236086)：运维用户期望“预览、检查、发现”操作真正无副作用。
- [重启后保留命令结果与追问顺序 #236431](https://github.com/openclaw/openclaw/issues/236431)：用户希望助手先兑现已承诺的后台结果，再处理排队追问。
- [cron 认领后未启动 #236569](https://github.com/openclaw/openclaw/issues/236569)：体现对无人值守自动化状态可信度的关注，条目现已关闭。

### 高影响但不能按热度排名：外部内容处理变更

[PR #236720](https://github.com/openclaw/openclaw/pull/236720) 拟移除读取外部内容后的部分回合差异化处理；[PR #236742](https://github.com/openclaw/openclaw/pull/236742) 拟取消网页、搜索结果等外部内容的模型上下文警告包装。两者均为 XL 级开放变更，涉及安全或安全边界，值得重点审查其兼容性及信任边界影响。

**热度限制：**所有可见条目 👍 均为 0，PR 评论数为 `undefined`，因此无法可靠判断“反应最多的 PR”，也不能把展示顺序视为讨论热度排名。

## 4. Bug 与稳定性

以下按潜在影响排列；除明确标注外，不代表项目官方优先级调整。

| 优先关注程度 | 问题与影响 | 修复进展 |
|---|---|---|
| **高：升级与回退可用性** | main 将共享状态数据库从 schema 42 升至 43，已发布版本最高仅支持 42，运行 main 后可能无法回退启动 | [PR #236485](https://github.com/openclaw/openclaw/pull/236485) 开放，官方 P1，带会话状态及数据损失影响标签 |
| **高：消息静默丢失** | Windows Gateway stop/restart 丢失生成中的回答 | [Issue #236174](https://github.com/openclaw/openclaw/issues/236174) 开放，标签显示已关联开放 PR，但快照未给出编号 |
| **高：已完成回复未送达渠道** | 会话压缩与追问交错时，历史中已有答案却未发送至 WhatsApp | [Issue #236650](https://github.com/openclaw/openclaw/issues/236650) 开放，标记修复路径明确；未见具体 fix PR |
| **中高：移动端连接恢复** | Android 静默断连等待较久；Apple 客户端可能在网络恢复后仍使用失效连接，或在网络切换时误断开正常慢连接 | [#236730](https://github.com/openclaw/openclaw/issues/236730)、[#236700](https://github.com/openclaw/openclaw/issues/236700)、[#236637](https://github.com/openclaw/openclaw/issues/236637) 均开放；后两类部分仍需现场复现或进一步验证 |
| **中高：供应商故障隔离** | ClawRouter 上游额度耗尽可能导致共享 key 冷却，连带影响其他仍有额度的供应商 | [Issue #236639](https://github.com/openclaw/openclaw/issues/236639) 待补充信息，未见 fix PR |
| **中：只读操作改变数据库** | 更新预览可能创建或改变离线 agent 的 WAL、共享内存文件 | [Issue #236086](https://github.com/openclaw/openclaw/issues/236086)；已有开放 [PR #236723](https://github.com/openclaw/openclaw/pull/236723)，待维护者查看 |
| **中：CLI 错误报告成功** | suspend、secrets reload、link-email 未充分校验 RPC 返回，可能产生误导性成功输出 | [#236735](https://github.com/openclaw/openclaw/issues/236735)、[#236681](https://github.com/openclaw/openclaw/issues/236681)、[#236629](https://github.com/openclaw/openclaw/issues/236629)；suspend 已有 [PR #236736](https://github.com/openclaw/openclaw/pull/236736)，另两项标签显示有关联开放 PR |
| **中：权限状态不透明** | ACP 权限被拒后仅保留工具执行前文本；配对 Mac 将策略读取失败误报为拒绝 | [#236689](https://github.com/openclaw/openclaw/issues/236689)、[#236676](https://github.com/openclaw/openclaw/issues/236676) 开放；后者标签显示有关联开放 PR |
| **中：会话与多媒体一致性** | 回复期间收到的照片重复显示、带内部附件说明；Talk 问答可能倒序写入历史 | 照片问题 [#236643](https://github.com/openclaw/openclaw/issues/236643) 已有 [PR #236691](https://github.com/openclaw/openclaw/pull/236691)；Talk [#236684](https://github.com/openclaw/openclaw/issues/236684) 标签显示有关联开放 PR |

其他值得跟进的稳定性条目包括：忙碌 Gateway 上热更新仍无法激活的 [#236719](https://github.com/openclaw/openclaw/issues/236719)，以及 Responses 流式错误丢失供应商重试等待时间的 [#236671](https://github.com/openclaw/openclaw/issues/236671)。

## 5. 功能请求与路线图信号

### 已有实现 PR，交付路径较清晰

- **从验证过的检查点恢复指定子代理**：[PR #236023](https://github.com/openclaw/openclaw/pull/236023)。旨在减少失败后重复执行已有工作，但涉及会话状态、可用性和兼容性风险，目前仍待作者处理，不能视为即将发布。
- **iOS 弱网下保留近期聊天可读性**：[PR #236624](https://github.com/openclaw/openclaw/pull/236624)。从“连接后才能阅读”走向本地可用，符合今日集中出现的移动端弱网诉求；仍需审查缓存与安全边界。
- **Control UI 管理访客邀请**：[PR #236007](https://github.com/openclaw/openclaw/pull/236007)。补齐管理员查看、邀请和撤销授权的可视化操作。
- **独立的呼入电话并发限制**：[PR #236497](https://github.com/openclaw/openclaw/pull/236497)。让运营者不必通过调整呼出配置来约束呼入负载。

### 仍处产品或安全决策阶段

- **宿主进程执行的外部授权策略**：[Issue #236694](https://github.com/openclaw/openclaw/issues/236694)。拟落实已接受的 RFC 0038，引入 `observe`、`restrict`、`authorize` 三类角色；方向明确，但仍需安全审查，未见具体实现 PR。
- **面向受管机器群批准特定 Codex 插件版本**：[Issue #236635](https://github.com/openclaw/openclaw/issues/236635)。来自约 30 台开发机器的部署场景，体现版本审批、批量分发与验证需求。
- **自动化运行的无路径标识符**：[Issue #236692](https://github.com/openclaw/openclaw/issues/236692)。已有开放关联 PR 标签，但仍等待产品决策。
- **HIPS 外部供应商插件入目录**：[Issue #236655](https://github.com/openclaw/openclaw/issues/236655)。需要产品及安全审查。

**下一版本判断：**小范围、已有明确修复和维护者待审状态的变更，比 XL 级恢复能力或安全机制调整更接近交付，例如 [照片预览缓存 PR #236732](https://github.com/openclaw/openclaw/pull/236732) 和 [只读数据库检查 PR #236723](https://github.com/openclaw/openclaw/pull/236723)。但当前没有发布计划，不能确认纳入版本。

## 6. 用户反馈摘要

*以下为问题描述所体现的诉求，不是评论原文引用。*

- **“助手不能悄悄失败。”** 重启丢答案、权限拒绝后无说明、长 PDF 中断却称完成，均会削弱用户对任务完成状态的信任。相关：[重启丢回复](https://github.com/openclaw/openclaw/issues/236174) · [ACP 拒绝反馈](https://github.com/openclaw/openclaw/issues/236689) · [PDF 输出中断](https://github.com/openclaw/openclaw/issues/236109)。
- **“弱网时至少保留已经看到的内容。”** Android 已加载照片在断连后消失，以及 iOS 近期聊天缺少本地消息，说明离线可读性已成为移动端核心需求。相关：[Issue #236658](https://github.com/openclaw/openclaw/issues/236658) · [PR #236624](https://github.com/openclaw/openclaw/pull/236624)。
- **“跨渠道应保持同一人的身份与完整消息。”** Shared Owner 将自己的 WhatsApp 消息显示成他人消息，照片相册又可能被拆成多次输入，影响个人助手的上下文连续性。相关：[Issue #236665](https://github.com/openclaw/openclaw/issues/236665) · [Issue #236652](https://github.com/openclaw/openclaw/issues/236652)。
- **“成本和配置必须可信。”** 缓存写入被估算为零成本、所选缓存生命周期未生效，暴露出路由供应商与直接供应商之间的行为差异。相关：[Issue #236651](https://github.com/openclaw/openclaw/issues/236651) · [Issue #236631](https://github.com/openclaw/openclaw/issues/236631)。

当前样本以缺陷报告为主，**没有足够材料评价整体满意度，也没有可引用的明确正面反馈**。

## 7. 待处理积压与维护建议

当前快照中的条目主要创建于 12 月 30–31 日，**不足以认定任何条目“长期未响应”**。更值得关注的是待决策和待审查队列：

| 建议关注队列 | 条目 | 维护重点 |
|---|---|---|
| **升级兼容性** | [PR #236485](https://github.com/openclaw/openclaw/pull/236485) | 明确 main 数据库迁移的回退边界、备份要求与验证方法 |
| **大范围安全变更** | [PR #236720](https://github.com/openclaw/openclaw/pull/236720)、[PR #236742](https://github.com/openclaw/openclaw/pull/236742) | 对行为调整与信任边界变化分别审查，避免仅以功能可用性判定完成 |
| **等待维护者或产品决策** | [Android 断连 #236730](https://github.com/openclaw/openclaw/issues/236730)、[热更新阻塞 #236719](https://github.com/openclaw/openclaw/issues/236719)、[WhatsApp 相册 #236652](https://github.com/openclaw/openclaw/issues/236652) | 明确预期行为、复现标准及修复归属 |
| **可优先复核的小范围修复** | [只读检查 #236723](https://github.com/openclaw/openclaw/pull/236723)、[照片预览缓存 #236732](https://github.com/openclaw/openclaw/pull/236732)、[提示词固定测试 #236740](https://github.com/openclaw/openclaw/pull/236740) | 验证回归覆盖，推动明确的小修复完成闭环 |

### 项目健康度结论

**开发活动活跃、问题分类较细、修复响应可见，但稳定性风险尚未充分出清。** 当前主要压力不是缺少功能提案，而是确保消息交付、会话恢复、弱网连接与升级回退具备一致、可解释的行为。后续日报应优先追踪上述关键 PR 的真实合并状态、发布覆盖范围和回归验证结果，而非仅依据关闭数量判断质量改善。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2026-12-31｜依据所提供的过去 24 小时快照**

> **口径说明：**Issue、PR 数均为窗口内更新量，不等于新增量；`CLOSED` 不等于已合并或已发布。部分项目明细不完整，以下健康度评价仅针对当前窗口，不代表长期维护能力。CoPaw、NanoClaw 的项目入口与条目仓库存在差异，仓库归属需另行核验。

## 1. 生态全景

本次覆盖 **13 个项目，9 个有可见活动，合计 123 条 Issue、164 条 PR 更新**，仅 Hermes Agent 提供了 1 条 Canary 发布记录。生态关注点正从“增加工具和渠道”延伸到“任务能否可靠完成、结果能否送达、权限能否持续有效”。OpenClaw 与 Hermes Agent 构成当日活动量第一梯队，但中小项目也在多执行后端、细粒度权限和桌面工作流上形成差异化。整体呈现 **修复提案活跃、可验证交付不足** 的特征，技术选型应重视回归覆盖、版本落点和恢复能力，而非仅看 PR 数量。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | Release 情况 | 当前窗口健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 46 | 45 | 无新版本 | 高活跃、稳定性收敛；消息交付、升级回退及信任边界仍有关键待审项 |
| **Hermes Agent** | 50 | 50 | 1 条 Canary 记录，发布于 12/30 | 活动量最高；插件权限、多 Profile 资源隔离与跨端恢复承压 |
| **ZeroClaw** | 6 | 24 | 无新版本 | 贡献活跃；窗口内无合并或关闭，安全扫描与渠道修复待闭环 |
| **CoPaw** | 3 | 15 | 无新版本 | 安全修复密集；14 条 PR 开放，并发任务与仓库绑定问题未见修复 |
| **NanoClaw** | 8 | 12 | 无新版本 | 问题到修复提案链路较短；记忆保护、凭据处理及消息重试待验证 |
| **LobsterAI** | 0 | 11 | 无新版本 | DSH 集成集中推进；9 条 PR 已关闭但合并未知，Windows 启动修复待处理 |
| **NanoBot** | 8 | 6 | 无新版本 | 持续小步维护；上下文保真、任务调度和网关兼容性是主要压力 |
| **Moltis** | 1 | 1 | 无新版本 | 低活动维护窗口；Cron 超时与记忆检索各有待办 |
| **PicoClaw** | 1 | 0 | 无新版本 | 活动少但风险重要；exec 工作区边界报告待确认 |
| NullClaw | 0 | 0 | 未见发布记录 | 无可见活动，无法判断长期健康度 |
| IronClaw | 0 | 0 | 未见发布记录 | 无可见活动，无法判断长期健康度 |
| TinyClaw | 0 | 0 | 未见发布记录 | 无可见活动，无法判断长期健康度 |
| ZeptoClaw | 0 | 0 | 未见发布记录 | 无可见活动，无法判断长期健康度 |

**解读：**OpenClaw 与 Hermes Agent 合计贡献 **96 条 Issue、95 条 PR 更新**，分别约占样本的 **78% 和 58%**。这说明问题反馈与开发活动较集中，但不能据此推断用户规模、市场份额或代码质量。

## 3. OpenClaw 在生态中的定位

### 核心定位：面向多渠道、多终端与持续运行的综合型个人助手

**相对优势**

- **场景覆盖广。**同一窗口涉及 Telegram、WhatsApp、Android、Apple 客户端、CLI、Control UI、电话与定时任务，体现出较广的集成面和真实部署需求。
- **运维治理需求较具体。**数据库回退、只读检查无副作用、访客授权、外部执行授权，以及约 30 台机器的插件版本审批需求，显示其使用场景已延伸至受管部署。
- **问题分诊较细。**可见优先级、风险标签、修复关联与待决策状态，有利于维护者组织评审；但不等于修复已完成。

**技术路线差异**

- 相比 **NanoBot、Moltis** 当前聚焦 SDK 上下文、检索与调度等基础能力，OpenClaw 更突出跨渠道服务与跨端状态协调。
- 相比 **NanoClaw、CoPaw** 的多执行后端与权限扩展，OpenClaw 当前更强调已有复杂工作流的连续性、兼容性和运行可靠性。
- 相比 **LobsterAI** 的原生桌面、Computer Use 与移动审批，OpenClaw 的本窗口信号更偏向网关、消息渠道和后台任务。
- **Hermes Agent 是本窗口最接近的综合型参照。**两者都承受移动端、多端状态和网关稳定性压力；Hermes 的插件宿主隔离、Profile 管理及桌面工作流信号更突出。

**社区规模与主要短板**

OpenClaw 当日活动量处于第一梯队，略低于 Hermes Agent 的 50/50；但缺少贡献者数、活跃用户数和长期响应数据，**只能比较活动规模，不能比较真实社区规模**。其主要挑战是集成面扩大后的状态协调成本：答案已经生成却未送达、重启打断交付、迁移后无法回退，都会直接损害助手可信度。两项外部内容处理的大范围开放变更，也需要独立于功能测试进行信任边界审查。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **任务与结果交付可靠性** | OpenClaw、NanoBot、NanoClaw、ZeroClaw、CoPaw | 避免重启或重试导致消息丢失；拒绝无法执行的任务；防止通知遗漏和渠道静默丢弃 |
| **会话与子代理状态一致性** | OpenClaw、NanoBot、Hermes、NanoClaw、CoPaw、LobsterAI、ZeroClaw | 正确恢复压缩上下文、待回答问题和已完成结果；保护记忆；隔离并行会话并继承正确仓库 |
| **权限与信任边界** | OpenClaw、Hermes、PicoClaw、NanoClaw、CoPaw、LobsterAI | 外部内容与所有者指令分离；插件崩溃时保留守卫；沙箱规则真实生效；远程审批不放宽敏感边界 |
| **移动端与弱网连续性** | OpenClaw、Hermes、NanoBot、ZeroClaw、LobsterAI | 离线可读、重连恢复、旧 WebView 兼容、输入框可见、长时语音及手机审批可用 |
| **工具与模型生态扩展** | NanoBot、NanoClaw、CoPaw、ZeroClaw | 中日文工具发现；跨后端 hooks；Claude/ACP 执行后端；认证与私有 CA 支持 |
| **部署与升级可控性** | OpenClaw、Hermes、LobsterAI、ZeroClaw、CoPaw | 数据迁移可回退、安装替换容错、启动资源阈值合理、稳定性分层、备份恢复完整 |
| **成本可观测性** | OpenClaw、Hermes | 自定义模型和缓存成本正确计价，避免“显示零费用”误导预算判断 |

这些方向共同表明：竞争焦点已不只是模型能力，而是**模型之外的执行、状态、权限与运维系统**。

## 5. 差异化定位分析

*以下根据本窗口工程信号归纳，并非完整产品架构评审；目标用户为场景推断。*

| 项目 | 功能侧重 | 主要适配人群 | 可见技术架构信号 |
|---|---|---|---|
| **OpenClaw** | 多渠道个人助手、持续自动化、跨端使用 | 重度个人用户、自托管及受管部署团队 | Gateway、共享状态数据库、渠道适配、移动客户端与权限策略 |
| **Hermes Agent** | 插件化助手、桌面与移动协同、多 Profile | 自托管用户、插件开发者、家庭多助手场景 | 插件宿主隔离、Profile 管理、桌面端与远程网关 |
| **NanoBot** | SDK 嵌入、上下文处理、MCP 工具使用 | 开发者、嵌入式集成者、存量设备部署者 | 会话压缩检查点、运行时上下文、工具检索与 WebUI |
| **NanoClaw** | 渠道任务、代理组控制、跨后端插件 | 团队渠道用户、多运行后端开发者 | 代理组级策略、技能挂载、hooks、独立记忆文件 |
| **CoPaw** | 多 Agent 并行与项目级委派 | 多仓库开发者、自动化工作流构建者 | fork/worktree、聊天仓库绑定、可切换执行后端、系统沙箱 |
| **ZeroClaw** | 广泛渠道接入、Web 控制台、模型与记忆服务 | 多平台接入者、自托管集成者 | 多渠道适配、Rust 依赖生态、外部 reranker、Dashboard |
| **LobsterAI** | 原生桌面、Computer Use、移动审批 | 桌面自动化与远程办公用户 | Electron、DSH、LobsterScheduler、受监督 worker |
| **Moltis** | 记忆检索与定时任务 | 重视笔记记忆及周期自动化的用户 | SQLite 检索、共享 Rust crate、Cron 执行控制 |
| **PicoClaw** | 本窗口仅能确认本地执行边界议题 | 需助手执行本地命令的部署者 | exec 工具与工作区路径校验；不足以判断整体架构 |

NullClaw、IronClaw、TinyClaw、ZeptoClaw 本窗口没有足够信息支持差异化判断。

## 6. 社区热度与成熟度

### 活跃度分层

- **第一梯队：OpenClaw、Hermes Agent。**Issue 与 PR 双高，反馈场景广；同时也是状态复杂性与集成风险最集中的项目。
- **活跃迭代梯队：ZeroClaw、CoPaw、NanoClaw、LobsterAI、NanoBot。**分别围绕渠道、多 Agent、插件后端、桌面集成和 SDK 基础能力持续推进。
- **低活动窗口：Moltis、PicoClaw。**样本少，不宜推断停滞；尤其 PicoClaw 的单条安全边界报告，其重要性不能按数量衡量。
- **无可见活动：其余四项目。**不能仅凭一天无更新评判维护状态。

### 快速扩展与质量巩固并存

| 阶段信号 | 项目 | 判断依据 |
|---|---|---|
| **质量巩固较突出** | OpenClaw、NanoBot、Moltis | 消息交付、恢复语义、兼容性、超时与检索正确性占主导 |
| **扩展与加固并行** | Hermes、NanoClaw、CoPaw、ZeroClaw | 新接口、新后端与渠道能力继续扩展，同时修补权限和状态边界 |
| **集成收敛较突出** | LobsterAI | 11 条 PR 中 7 条涉及 DSH，体现集中式集成与回归治理 |
| **安全问题待确认** | PicoClaw | 缺少更多交付活动，当前重点是核实工作区边界 |

**讨论热度仍有限。**可见单条 Issue 最高评论数仅为 3，已展示点赞均为 0，PR 评论普遍缺失。因此，上述“活跃”主要指开发与问题更新，不能等同于广泛社区讨论。Hermes 还包含多条自动格式化 PR，进一步说明原始数量需要结合内容解释。

## 7. 值得关注的趋势信号

### ① “任务完成”正在被重新定义为“结果可靠送达”

OpenClaw、NanoBot、NanoClaw、ZeroClaw 都出现静默失败或消息遗漏。对用户而言，内部执行成功但没有通知，仍然等同于失败。

**开发参考：**将执行状态与投递状态分开管理，设计持久化重试、幂等投递、明确失败通知和重启恢复测试。

### ② 安全边界必须经受整个生命周期，而不只是首次授权

Hermes 的插件崩溃守卫、CoPaw 的沙箱限制、PicoClaw 的路径语义问题，以及 NanoClaw 的分组策略需求，都指向同一问题：配置存在，不代表执行时持续有效。

**开发参考：**重点覆盖崩溃、重载、路径规范化、代理部署与后台任务场景；安全组件不可用时应保持拒绝，而不是隐式放行。

### ③ 多 Agent 的关键瓶颈转向状态隔离和上下文归属

CoPaw 的跨会话失效、错误 worktree，OpenClaw 的检查点恢复，以及 NanoBot 的压缩上下文重复，说明“增加子代理”容易，“正确管理其生命周期”更难。

**开发参考：**明确会话、任务、子代理与项目的标识和所有权，保证恢复、取消、合并与归档语义一致。

### ④ 移动端正在从通知入口变成任务续接终端

离线阅读、clarify 恢复、手机审批、语音连续性等需求，表明用户希望离开电脑后仍能完成流程。

**开发参考：**优先保证待办状态持久化、跨端一致性、弱网可读性和安全审批闭环，而不只是适配聊天界面。

### ⑤ 多后端和自托管兼容性成为生态竞争点

NanoClaw 的 OpenCode/Codex/Cursor hooks、CoPaw 的 Claude/ACP，以及 ZeroClaw 的认证与私有 CA 配置，显示执行后端和部署环境正在多样化。

**开发参考：**插件接口需要明确能力声明、版本兼容和安全约束；“API 格式兼容”不足以保证真实部署可用。

### ⑥ 可验证交付将比提交速度更有区分度

本次 **164 条 PR 更新**对应的确定性交付信息有限，唯一发布记录还是 Canary，且说明不完整。这不是“没有交付”的证明，而是说明当前材料难以建立修复到版本的追踪关系。

**决策建议：**选型与升级时，优先核查四项证据：**是否合并、是否有回归测试、首个包含修复的版本、是否有实际验证反馈**。

---

## 综合结论

**OpenClaw 是本窗口综合集成面较广、活动量领先的核心参照，Hermes Agent 是最接近的横向比较对象；其他项目则在多 Agent 开发、插件后端、渠道覆盖和桌面自动化上形成专长。**

对技术决策者，下一阶段最值得比较的不是“谁支持更多功能”，而是：**任务中断后能否恢复、结果能否可靠交付、权限是否持续有效，以及修复能否追踪到可用版本。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2026-12-31**  
**项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)**

> **数据口径**：本报告基于所提供的过去 24 小时更新列表，部分记录的更新时间为 12 月 30 日。PR 仅提供 `OPEN/CLOSED` 状态，无法确认已关闭 PR 是否已合并；下文不将“关闭”等同于“修复已进入主分支”。未提供评论正文，用户反馈仅依据 Issue 描述提炼。

## 1. 今日速览

NanoBot 在统计窗口内有 **8 条 Issue、6 条 PR 更新**，其中 6 条 Issue 仍开放、2 条已关闭，3 条 PR 开放、3 条已关闭，呈现持续的维护活跃度。工作重点集中在 **SDK 上下文与会话恢复、子智能体定时任务、MCP 多语言工具检索及 WebUI 体验**，整体以稳定性修补为主。会话恢复和代码缩进问题均出现了对应的已关闭 PR，而子智能体调度与中日文工具检索已有开放修复 PR，说明部分问题形成了较短的反馈—修复链路。目前未提供新版本发布记录；严格网关兼容性、执行工具误拦截等问题仍需关注，已有修复是否进入可用版本尚待确认。

## 2. 项目进展

### 已关闭的重要 PR

| PR | 主要变化 | 推进价值与状态 |
|---|---|---|
| [#7762：恢复会话时排除已压缩轮次](https://github.com/HKUDS/nanobot/pull/7762) | 当快照含摘要时，利用已有压缩检查点恢复模型历史，避免原始消息与摘要同时进入下一轮请求；描述称兼容既有导出数据。 | 针对会话恢复后的上下文重复问题；关联 [Issue #7758](https://github.com/HKUDS/nanobot/issues/7758) 已关闭。**PR 已关闭，合并状态未知。** |
| [#7761：保留运行时上下文缩进](https://github.com/HKUDS/nanobot/pull/7761) | 跳过纯空白块，但不裁剪非空内容，保留首行缩进及末尾换行。 | 改善 Python 等缩进敏感代码的上下文保真度；关联 [Issue #7757](https://github.com/HKUDS/nanobot/issues/7757) 已关闭。**PR 已关闭，合并状态未知。** |
| [#7770：调整 Typer 依赖与选项边界参数](https://github.com/HKUDS/nanobot/pull/7770) | 提议要求 Typer ≥ 0.33.0，并使用 `ge` 等包含边界的参数，处理 Python 3.14 CI 中的 6 个 BasedPyright 错误。 | 指向既有 CLI/依赖兼容问题，而非 MCP 改动本身；有助于恢复 CI 验证能力。**PR 已关闭，合并状态未知。** |

**整体判断**：本期属于“小步稳定性迭代”，重点是保护上下文语义、会话状态和验证流程，而非扩展核心功能。相关问题已有明确处理路径，但不能据关闭状态认定修复已经交付。

## 3. 社区热点

可见讨论量整体较低：Issue 最高 **2 条评论**，全部 👍 为 **0**；PR 评论数缺失，无法进行可靠的跨类型热度排名。

- **旧 Android 设备的 WebUI 可用性**：[#7765](https://github.com/HKUDS/nanobot/issues/7765)，**2 条评论**。用户在 AI-Lamp 的 Android 移植场景中，希望提供面向旧 WebView 的可选构建目标。背后诉求是延长仍可承担助手宿主任务的旧设备寿命，而非简单要求所有用户降低前端构建标准。
- **代码上下文格式保真**：[#7757](https://github.com/HKUDS/nanobot/issues/7757)，**2 条评论，已关闭**。代码首行缩进丢失直接影响开发者向助手传递 Python 片段的可靠性，对 SDK 嵌入式使用场景尤为敏感。
- **压缩会话的导出与恢复一致性**：[#7758](https://github.com/HKUDS/nanobot/issues/7758)，**1 条评论，已关闭**。用户希望恢复后延续压缩后的有效上下文，而不是重新引入已被压缩的消息，反映出对会话持久化语义的明确要求。

## 4. Bug 与稳定性

以下为依据影响范围、失败方式和可见症状给出的**分析优先级**，不等同于维护者官方定级。

| 优先级 | 问题与影响 | 状态及 fix PR |
|---|---|---|
| **高** | **子智能体创建的定时任务被接受，却无法执行**：到期时报 `you cannot create subagents`，一次性提醒可能在失败后被删除，用户不获通知。具有静默任务丢失风险。[#7769](https://github.com/HKUDS/nanobot/issues/7769) | Issue 开放；已有 **开放 PR [#7772](https://github.com/HKUDS/nanobot/pull/7772)**，方向是在创建时拒绝无法执行的任务，并覆盖类似的 `local_trigger` 场景；不是放开子智能体调度权限。 |
| **高，特定网关场景** | **Chat Completions 工具消息兼容性失败**：报告称适配器向 `role: "tool"` 消息添加 `name` 字段，严格网关在流式工具结果回合返回 400，阻断工具调用链。[#7771](https://github.com/HKUDS/nanobot/issues/7771) | Issue 开放；**提供的数据中无对应 fix PR**。影响范围仍需结合不同网关验证。 |
| **中高** | **恢复会话后重放已压缩消息**：原始轮次可能与摘要同时发送，增加上下文冗余，并可能影响后续回答。[#7758](https://github.com/HKUDS/nanobot/issues/7758) | Issue 已关闭；对应 **PR [#7762](https://github.com/HKUDS/nanobot/pull/7762) 已关闭**，是否合并、发布未知。 |
| **中** | **中文 MCP 工具检索失效**：中文描述与查询难以匹配，导致已接入工具无法被发现。[#7763](https://github.com/HKUDS/nanobot/issues/7763) | Issue 开放；已有 **开放 PR [#7766](https://github.com/HKUDS/nanobot/pull/7766)**，通过汉字与假名重叠字符对改善中日文匹配，也覆盖中英文混排示例。 |
| **中** | **Linux 执行工具误拦截**：启用 `restrictToWorkspace` 时，`date +%H:%M` 被判为工作区外路径。[#7767](https://github.com/HKUDS/nanobot/issues/7767) | Issue 开放；**未见对应 fix PR**。应修正路径识别误报，而非建议关闭安全限制。 |
| **中** | **上下文代码片段首行缩进丢失**：影响 Python 等依赖缩进的代码含义。[#7757](https://github.com/HKUDS/nanobot/issues/7757) | Issue 已关闭；对应 **PR [#7761](https://github.com/HKUDS/nanobot/pull/7761) 已关闭**，是否合并、发布未知。 |
| **中，开发流程** | **Python 3.14 CI 类型检查失败**：Typer 参数兼容问题导致测试运行前出现 6 个 BasedPyright 错误。[#7770](https://github.com/HKUDS/nanobot/pull/7770) | 有对应修复 PR，现已关闭；实际落地主分支情况未知。 |
| **低** | **WebUI 最近项目切换时列表闪烁**：未缓存目录会短暂显示加载占位内容，即使本地读取很快也可能出现单帧闪烁。[#7768](https://github.com/HKUDS/nanobot/pull/7768) | **修复 PR 开放**，拟在查找过程中保留原列表以减少视觉跳变。 |

本批数据未见明确的进程崩溃报告；主要风险是**任务静默失败、工具链中断与上下文状态失真**。

## 5. 功能请求与路线图信号

- **旧 Android WebView 可选构建目标**：[#7765](https://github.com/HKUDS/nanobot/issues/7765)。体现轻量助手向存量移动设备部署的需求。当前未见配套 PR，构建维护成本与支持范围仍待讨论，**暂不能判断会进入下一版本**。
- **新增 Automatio 可选搜索提供方**：[#7759](https://github.com/HKUDS/nanobot/issues/7759)。提交者称已有实现分支，并因 PR 提交权限限制先发 Issue 征询意见。该需求指向搜索后端可插拔，但**尚无所列仓库 PR，不能视为已进入合并流程**。
- **中日文工具发现能力**：已有开放实现 [#7766](https://github.com/HKUDS/nanobot/pull/7766)，比仅有需求的事项更接近集成阶段；仍需验证检索准确性及 CI。
- **WebUI 交互细节完善**：开放 PR [#7768](https://github.com/HKUDS/nanobot/pull/7768) 表明前端体验持续得到维护，但是否随下一版本发布尚无依据。

## 6. 用户反馈摘要

*以下为 Issue 描述所体现的痛点，不是对未提供评论正文的转述。*

- **自动化必须“能执行，或明确失败”**：定时任务返回创建成功却到期失败且无通知，破坏用户对提醒系统的信任。[#7769](https://github.com/HKUDS/nanobot/issues/7769)
- **多语言支持需要覆盖工具发现层**：即便工具描述与查询均为中文，用户仍可能完全找不到工具，影响非英语环境中的实际可用性。[#7763](https://github.com/HKUDS/nanobot/issues/7763)
- **SDK 用户重视数据与格式不失真**：会话恢复应保留压缩语义，代码上下文应保持原始缩进。[#7758](https://github.com/HKUDS/nanobot/issues/7758)、[#7757](https://github.com/HKUDS/nanobot/issues/7757)
- **真实部署环境存在平台差异**：旧 Android WebView、Linux systemd 与严格 API 网关暴露出不同的兼容性边界。[#7765](https://github.com/HKUDS/nanobot/issues/7765)、[#7767](https://github.com/HKUDS/nanobot/issues/7767)、[#7771](https://github.com/HKUDS/nanobot/issues/7771)

现有材料中没有明确的满意度评价，不能将 Issue 关闭或 PR 提交解释为用户已确认满意。

## 7. 待处理积压与维护提醒

**本批记录均创建于 12 月 30—31 日，无法识别“长期未响应”的积压。** 同时，0 条评论不代表维护者完全未处理，PR 评论数缺失也不能按 0 计算。建议优先关注：

1. **优先审查静默调度失败修复**：核实拒绝创建的错误提示是否可见，并覆盖一次性任务与 `local_trigger` 测试。[#7769](https://github.com/HKUDS/nanobot/issues/7769)、[#7772](https://github.com/HKUDS/nanobot/pull/7772)
2. **补齐尚无可见 fix PR 的兼容性问题**：优先复现严格网关 400 与 Linux 命令误拦截，明确受影响范围。[#7771](https://github.com/HKUDS/nanobot/issues/7771)、[#7767](https://github.com/HKUDS/nanobot/issues/7767)
3. **核实已关闭 PR 的交付状态**：确认 SDK 两项修复及 Typer 调整是否已合并，并在后续发布说明中标注用户可用版本。[#7761](https://github.com/HKUDS/nanobot/pull/7761)、[#7762](https://github.com/HKUDS/nanobot/pull/7762)、[#7770](https://github.com/HKUDS/nanobot/pull/7770)
4. **为新需求提供明确分流结论**：就旧 WebView 的支持边界、Automatio 集成的接收条件给出反馈，减少贡献者等待与重复投入。[#7765](https://github.com/HKUDS/nanobot/issues/7765)、[#7759](https://github.com/HKUDS/nanobot/issues/7759)

**健康度结论**：项目呈现持续修补、部分反馈快速转化为 PR 的积极信号；当前主要短板是若干关键失败路径尚未闭环，以及修复交付状态缺乏可验证信息。后续应优先观察开放修复的合并、回归测试与版本发布，而非仅以关闭数量衡量稳定性改善。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-31** · [GitHub 仓库](https://github.com/NousResearch/hermes-agent)

> **统计口径**：基于所提供的过去 24 小时数据，共 50 条 Issue 更新、50 条 PR 更新及 1 个版本发布记录；详情仅覆盖其中 30 条 Issue、20 条 PR。`CLOSED` 不等于已合并或已修复；PR 评论数为 `undefined`，不能据此判断讨论热度。以下不将未展示的信息视为已确认事实。

## 1. 今日速览

Hermes Agent 今日保持**较高开发活跃度**：50 条 Issue 更新中，42 条处于新开／活跃状态、8 条已关闭；50 条 PR 更新中，27 条待合并、23 条已合并或关闭。工作重点集中在**多端状态一致性、插件隔离与权限保护、网关稳定性**，同时出现多项面向自托管和个人助手工作流的需求。已展示的待合并改动涉及[插件崩溃期间保留安全守卫](https://github.com/NousResearch/hermes-agent/pull/180479)、[定时任务实时进度](https://github.com/NousResearch/hermes-agent/pull/180474)和 [Windows 终端历史恢复](https://github.com/NousResearch/hermes-agent/pull/180472)。整体呈现积极维护态势，但移动端、多 Profile 和远程连接场景仍暴露稳定性压力，且现有数据不足以确认修复交付速度。

## 2. 版本发布

### [v1.1.2 Canary：canary.20261230T064714Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2)

- **版本标识**：`v1.1.2+canary.20261230T064714Z`。
- **发布日期**：2026-12-30；该记录出现在本次日报的发布数据中，并非标注为 12 月 31 日发布。
- **已知分发信息**：发布说明包含 Hermes Desktop 下载表，已展示 macOS Apple Silicon 的 DMG 下载项。
- **更新内容与破坏性变更**：提供的说明在下载表处截断，**无法确认具体功能、修复清单或是否存在破坏性变更**。
- **升级与迁移注意事项**：应按 Canary 通道进行验证，不宜视作新的稳定版承诺；升级前建议备份配置与会话，并验证插件、远程网关和多端会话流程。下文 12 月 31 日的 PR **不能据此认定已包含在该构建中**。

## 3. 项目进展

### 重要已关闭 PR：改动方向明确，合并状态待确认

| PR | 推进内容 | 价值与状态 |
|---|---|---|
| [#180464 安装器替换 uv 存储目录](https://github.com/NousResearch/hermes-agent/pull/180464) | 将“先删除旧目录”调整为替换流程，避免移动失败或中断时丢失唯一可用的 uv | 改善安装与更新容错；**已关闭，未提供合并标记** |
| [#180461 受管 Worker 启动校验](https://github.com/NousResearch/hermes-agent/pull/180461) | 将损坏的 `request_json` 识别为受控启动失败，避免解码或类型异常直接泄出 | 改善故障定位与启动错误处理；**已关闭，是否落地主干待确认** |
| [#180460 插件标签页覆盖冲突](https://github.com/NousResearch/hermes-agent/pull/180460) | 对齐“首个插件优先”的文档约定，避免后加载插件静默覆盖 | 提升插件行为可预测性；**已关闭，是否合并待确认** |

**进展判断**：可见工作主要是可靠性和一致性的增量改进，而非大型能力发布。展示的 20 条 PR 中，有 **8 条已关闭的自动格式化 PR**，例如 [#180484](https://github.com/NousResearch/hermes-agent/pull/180484)；因此不能把关闭数量直接等同于功能交付量。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **2**，其余多为 0—1 条，所有展示条目的 👍 均为 0。当前更适合称为“值得关注的诉求”，而非已形成广泛共识的热点。

| 议题 | 可见讨论量 | 背后诉求 |
|---|---:|---|
| [#180195 通用 OIDC 与可信代理身份头](https://github.com/NousResearch/hermes-agent/issues/180195) | 2 条评论，当前最高 | 自托管用户希望接入 Tailscale、Authentik、Authelia 等现有身份体系，而非额外维护账户 |
| [#180450 浏览器重连显示 ready 但实际未登录](https://github.com/NousResearch/hermes-agent/issues/180450)、[#180449 启动报错但 CDP 已可用](https://github.com/NousResearch/hermes-agent/issues/180449) | 各 1 条评论 | 浏览器自动化需要可信的“可用／已登录”状态，避免界面判断与真实状态脱节 |
| [#180384 iPhone 通知配置触发网关 OOM](https://github.com/NousResearch/hermes-agent/issues/180384) | 1 条评论 | 多 Profile 个人助手部署需要资源隔离，不能因配置通知影响整个网关 |
| [#180258 自定义模型价格显示为 $0](https://github.com/NousResearch/hermes-agent/issues/180258) | 1 条评论 | 接入第三方兼容端点后，用户仍需要准确的成本可观测性 |

**PR 热度限制**：评论数据缺失，不能可靠评选“讨论最多的 PR”；[插件安全守卫 PR #180479](https://github.com/NousResearch/hermes-agent/pull/180479)的重要性来自影响范围，而非已知社区反应。

## 5. Bug 与稳定性

以下按潜在影响排序，属于日报分析优先级，不替代仓库标签。**“未见 fix PR”仅表示给定数据未展示关联修复。**

| 优先级 | 问题与影响 | 当前状态／fix PR |
|---|---|---|
| **高：工具权限保护** | 插件宿主崩溃、重载间隙可能缺失 `pre_tool_call` 守卫，使工具调用未经插件判断执行 | [PR #180479](https://github.com/NousResearch/hermes-agent/pull/180479) 待合并，拟在恢复前继续保持守卫约束 |
| **高：服务可用性** | iPhone 通知配置为多个次级 Profile 保留插件宿主，报告两次触发 Linux OOM Kill | [Issue #180384](https://github.com/NousResearch/hermes-agent/issues/180384) 开放；未见 fix PR |
| **高：认证边界，待核实暴露范围** | OAuth 网关的 `/dashboard-plugins/` 公共前缀被报告可暴露 `.html/.json` 资源；实际敏感程度取决于资源内容 | [Issue #180392](https://github.com/NousResearch/hermes-agent/issues/180392) 开放，原标签 P3；未见 fix PR |
| **中高：审批与凭据保护** | 版本化 `pip3.12 uninstall` 未触发预期审批；进程列表中的复合密码参数未被完整遮蔽 | [PR #180478](https://github.com/NousResearch/hermes-agent/pull/180478)、[PR #180469](https://github.com/NousResearch/hermes-agent/pull/180469) 均待合并 |
| **中高：浏览器自动化可靠性** | Windows Chrome 实际可连接却被判定启动失败；重连时可能显示 ready 但未登录 | [#180449](https://github.com/NousResearch/hermes-agent/issues/180449)、[#180450](https://github.com/NousResearch/hermes-agent/issues/180450) 开放；未见 fix PR |
| **中高：长时语音交互** | iOS 语音通话下行播放延迟持续累积，报告约 5 分钟后达到 20 秒 | [Issue #180467](https://github.com/NousResearch/hermes-agent/issues/180467) 开放；未见 fix PR |
| **中：网关退出性能** | 逐个读取本地会话导致退出超过 launchd 的 60 秒限制并被强杀；报告基于旧稳定版 `v0.23.5` | [Issue #180415](https://github.com/NousResearch/hermes-agent/issues/180415) 开放；需先核实当前版本是否仍存在 |
| **中：跨端状态与连接** | iOS 重新连接后缺失待回答的 clarify；macOS Desktop 部分远程连接操作遗漏已保存认证头 | [#180421](https://github.com/NousResearch/hermes-agent/issues/180421)、[#180399](https://github.com/NousResearch/hermes-agent/issues/180399) 开放；未见 fix PR |
| **中：脱敏与计费准确性** | 脱敏误改代码中的认证方案字符串；自定义端点的价格字段未识别，费用显示为零 | [#180445](https://github.com/NousResearch/hermes-agent/issues/180445)、[#180258](https://github.com/NousResearch/hermes-agent/issues/180258) 开放；未见对应 fix PR |
| **较低：错误提示与展示** | ACP 超过 10 张图片仅报内部错误；Telegram 审批展示原始 Markdown；Android diff 增删行缺少样式 | [#180265](https://github.com/NousResearch/hermes-agent/issues/180265)、[#180424](https://github.com/NousResearch/hermes-agent/issues/180424)、[#180463](https://github.com/NousResearch/hermes-agent/issues/180463) 开放；未见 fix PR |

**已关闭但仍需核验修复落点**：配置备份大文件读取、列表保存及变量展开的二次复杂度、`SOUL.md` 为命名管道时启动挂起，分别见 [#180420](https://github.com/NousResearch/hermes-agent/issues/180420)、[#180419](https://github.com/NousResearch/hermes-agent/issues/180419)、[#180418](https://github.com/NousResearch/hermes-agent/issues/180418)、[#180417](https://github.com/NousResearch/hermes-agent/issues/180417)。这些关闭记录是积极信号，但不能直接当作已发布修复。

## 6. 功能请求与路线图信号

| 方向 | 需求／已有动作 | 近期落地信号 |
|---|---|---|
| **定时任务体验** | 用户希望任务会话归入项目；另有 PR 提供运行步骤实时展示、重连恢复并减少静默结果干扰 | [Issue #180282](https://github.com/NousResearch/hermes-agent/issues/180282) 已关闭；[PR #180474](https://github.com/NousResearch/hermes-agent/pull/180474) 待合并。**已有实现活动，但两者不是同一需求** |
| **插件 SDK 迁移** | 插件作者提出多模态工具返回、委派信息及辅助补全接口缺口 | [Issue #180408](https://github.com/NousResearch/hermes-agent/issues/180408) 提及 1 月 31 日目录 CI 截止时间；存在排期压力，未见配套 PR |
| **飞书交互增强** | 插件目录拟升级 `feishu-card2` 至 0.2.3，涉及内联 clarify、过程消息折叠与 Markdown 清理 | [PR #180480](https://github.com/NousResearch/hermes-agent/pull/180480) 待合并；属于插件目录更新，不等于核心版本承诺 |
| **可逆操作与项目配置** | 桌面一键回退至指定对话轮次并恢复文件；项目本地 Markdown 斜杠命令 | [#180476](https://github.com/NousResearch/hermes-agent/issues/180476)、[#180475](https://github.com/NousResearch/hermes-agent/issues/180475)；未见实现 PR，近期交付不确定 |
| **身份与信任分层** | 通用 OIDC／代理身份；邮件中区分所有者指令和外部来信 | [#180195](https://github.com/NousResearch/hermes-agent/issues/180195)、[#180436](https://github.com/NousResearch/hermes-agent/issues/180436)；体现自托管与家庭助手场景对权限模型的要求 |
| **语音本地化** | Edge TTS 动态语音目录并按语言地区分组，替代有限的硬编码选项 | [Issue #180462](https://github.com/NousResearch/hermes-agent/issues/180462)；未见实现 PR |

**判断**：已有待合并实现的定时任务体验、插件安全和桌面恢复类改动，比纯需求阶段的回退、OIDC、项目命令更接近交付；仍不能据此承诺进入下一版本。

## 7. 用户反馈摘要

> 未提供评论正文，以下仅提炼 Issue 描述中的使用场景，不虚构评论内容或满意度。

- **家庭助手需要更细的权限层级**：有用户为家庭运行五个独立助手，希望接收外部邮件与附件，但不让外部发件人获得所有者同等权限。核心诉求是“允许输入信息”与“允许下达指令”分离。见 [#180436](https://github.com/NousResearch/hermes-agent/issues/180436)。
- **多端使用要求待办状态可恢复**：从 Webapp 发起任务、收到推送后在 iPhone 继续，是明确的真实流程；clarify 丢失会直接阻断处理。见 [#180421](https://github.com/NousResearch/hermes-agent/issues/180421)。
- **日常自动化需要融入项目组织**：用户将求职等定时任务放在项目工作目录中，却发现会话没有归档到项目，反映工作目录与会话归属的体验不一致。见 [#180282](https://github.com/NousResearch/hermes-agent/issues/180282)。
- **状态提示必须可信**：浏览器“ready”与登录态不符、桌面“Reachable”与实际重连失败，会增加排障成本。见 [#180450](https://github.com/NousResearch/hermes-agent/issues/180450)、[#180399](https://github.com/NousResearch/hermes-agent/issues/180399)。
- **满意度证据不足**：现有数据以问题报告和需求为主，没有足够正向反馈或评论正文，不能据此认定整体用户满意或不满意。

## 8. 待处理积压与维护提醒

**无法识别长期未响应项**：展示的 Issue 均创建于 12 月 30—31 日，且缺少维护者最后响应时间。以下是建议优先跟踪的队列，而非已证实的长期积压。

| 跟踪项 | 建议 |
|---|---|
| [插件宿主安全守卫 #180479](https://github.com/NousResearch/hermes-agent/pull/180479) | 优先审查崩溃、重载及并发调用下的权限保护，并明确修复发布版本 |
| [多 Profile 通知 OOM #180384](https://github.com/NousResearch/hermes-agent/issues/180384) | 补充内存增长、宿主进程数量与 Profile 数量的关系，确认资源释放路径 |
| [SDK 迁移阻塞 #180408](https://github.com/NousResearch/hermes-agent/issues/180408) | 在报告提及的目录 CI 截止前明确支持范围、迁移方案或时间安排 |
| [CI API 预算耗尽导致 PR 卡住 #180470](https://github.com/NousResearch/hermes-agent/pull/180470) | 优先恢复检查自动重试能力，避免审批基础设施拖慢整个合并队列 |
| [网关退出超时 #180415](https://github.com/NousResearch/hermes-agent/issues/180415) | 先在当前版本复现，区分旧版遗留问题与持续性缺陷 |
| [配置与启动类已关闭问题 #180417](https://github.com/NousResearch/hermes-agent/issues/180417)及相关条目 | 补充关联修复与首个包含修复的版本，降低用户验证成本 |

### 项目健康度结论

**开发活跃、修复方向明确，但交付确定性与多端稳定性仍需重点观察。** 当前最值得跟踪的不是关闭条目总数，而是安全与 OOM 问题能否获得明确修复、待合并改动能否进入可追踪的发布版本，以及跨端状态恢复是否形成持续回归测试。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**报告日期：2026-12-31**  
**项目：[sipeed/picoclaw](https://github.com/sipeed/picoclaw)**

> **统计口径：**本报告仅依据提供的过去 24 小时数据，不代表仓库全量状态。唯一 Issue 的创建、更新时间均标注为 2026-12-30；因未提供具体时间与时区，按其已被纳入统计窗口处理。

## 1. 今日速览

过去 24 小时，PicoClaw 有 **1 条 Issue 更新、0 条 PR 更新、0 个新版本发布**，可见开发与社区活跃度偏低。今日唯一议题是 exec 工具的工作区沙箱校验问题：报告称，安全检查与 Shell 实际路径展开之间存在差异，可能导致工作区边界被绕过。该问题仍处于开放状态，有 1 条评论、0 个点赞，所给数据中未见关联修复 PR。整体来看，今日没有可确认的功能交付或修复落地，维护重点应放在核实这一安全边界问题，而非据单日低活动量判断项目长期健康度。  
来源：[仓库](https://github.com/sipeed/picoclaw) · [Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)

## 2. 项目进展

- **未观察到 PR 层面的交付进展。**统计窗口内无 PR 更新，也无已合并或关闭的 PR，因此无法确认新增功能、缺陷修复或重构成果。今日可确认的变化仅是新增了一个待核实的安全问题线索，尚不能视为修复完成。  
  链接：[项目 PR 列表](https://github.com/sipeed/picoclaw/pulls) · [Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)

## 3. 社区热点

### 唯一可见讨论：exec 安全检查与 Shell 路径展开不一致

- **议题：**[#3511 — exec safety guard: tilde expansion bypasses workspace sandbox](https://github.com/sipeed/picoclaw/issues/3511)
- **作者与状态：**b3hu；OPEN；1 条评论，0 个点赞。
- **核心诉求：**报告指出，exec 安全检查能够拦截工作区之外的绝对路径及 `..` 路径穿越，但未在模式匹配前处理 `~` 或 `$HOME`，而 Shell 会在执行阶段进行相应展开。
- **分析：**背后的需求不是新增执行能力，而是让既有“限制在工作区内执行”的安全承诺与实际行为一致。这对允许 AI 助手调用本地命令的场景尤其重要。
- **热度判断：**它是本次数据中唯一、也是评论最多的议题，但仅 1 条评论，不宜据此描述为广泛社区讨论。

## 4. Bug 与稳定性

| 优先级 | 问题 | 潜在影响与证据边界 | 状态 | 是否已有 fix PR |
|---|---|---|---|---|
| **高优先级核实：潜在安全边界绕过** | [#3511：exec 工作区沙箱校验可能被路径展开绕过](https://github.com/sipeed/picoclaw/issues/3511) | 按报告描述，检查时的路径语义与执行时不一致，可能使工作区外路径通过校验。实际可访问范围仍取决于进程权限、执行配置等条件；当前摘要不足以确认完整影响范围。 | OPEN，尚无已验证修复信息 | **所给数据中未见** |

**稳定性结论：**当前风险集中在工具执行权限边界，而非崩溃或性能退化。所给数据没有其他崩溃、回归或服务不可用报告，但样本仅 1 条，不能据此认定不存在其他问题。建议维护者优先确认受影响版本、默认配置下的可触发性及修复验证结果。  
链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)

## 5. 功能请求与路线图信号

- **未出现独立的新功能请求。**唯一 Issue 属于已有安全机制的缺陷报告，不能将其归类为已确认的新功能计划。  
  链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)
- **潜在方向是执行工具的安全加固。**若问题得到确认，统一路径校验与实际执行语义、补充相关回归测试，是合理的后续工程方向；但当前没有关联 PR、里程碑或维护者承诺，**无法判断是否会进入下一版本**。  
  链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)

## 6. 用户反馈摘要

> 数据仅包含 Issue 摘要和评论数量，未提供评论正文；以下为报告内容体现的诉求，不代表对评论的直接提炼。

- **真实痛点：**用户依赖工作区沙箱约束 exec 行为，但报告认为当前检查未覆盖 Shell 路径展开，导致预期安全边界与实际执行可能不一致。  
  链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)
- **相关使用场景：**AI 助手执行本地命令，同时需要将访问范围限制在指定工作区。该场景由问题涉及的机制推断，并非用户明确陈述的部署环境。  
  链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)
- **满意度信息不足：**未提供对产品整体体验的评价，也无法判断唯一一条评论是否来自维护者、是否确认问题或提出解决方案。  
  链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)

## 7. 待处理积压

- **无法识别长期未响应的积压。**本次未提供历史 Issue/PR 列表、首次响应时间或长期未更新记录；#3511 创建于 2026-12-30，不应标记为长期积压。  
  链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)
- **近期重点跟踪：#3511 的确认与修复闭环。**建议关注维护者是否完成问题分级、明确影响范围、关联修复 PR，并在修复落地后给出验证及发布信息。目前这是一项待处理风险，而非已完成成果。  
  链接：[Issue #3511](https://github.com/sipeed/picoclaw/issues/3511)

---

**项目健康度小结：**今日呈现“**活动量低、可见问题涉及安全边界、修复状态尚不明确**”的特征。单日数据不足以评价长期维护能力；后续更有价值的健康度指标，是 #3511 的首次有效响应、问题确认及修复交付情况。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**报告日期：2026-12-31｜统计范围：所提供的过去 24 小时更新**

> **数据说明**：明细中的创建、更新时间均为 2026-12-30，本文沿用所给统计窗口，不另行推断时区。项目入口标注为 `qwibitai/nanoclaw`，条目链接则指向 `nanocoai/nanoclaw`；下文按条目来源生成链接，仓库归属或重定向关系需另行核验。

## 1. 今日速览

过去 24 小时共更新 **8 条 Issue、12 条 PR**，其中 **7 条 Issue、11 条 PR 仍开放**，未提供新版本发布记录，开发活动较为活跃。工作重点集中在**消息交付可靠性、Slack 接入体验、安全加固及跨代理插件 hooks 支持**，例如 [任务回复重试修复 #4805](https://github.com/nanocoai/nanoclaw/pull/4805) 和 [Cursor hooks 支持 #4789](https://github.com/nanocoai/nanoclaw/pull/4789)。部分新报问题已有对应修复 PR，体现出较快的响应，但多数改动尚未合并，不能视为已向用户交付。社区互动热度暂无法判断：Issue 评论均为 0、所有条目 👍 均为 0，PR 评论字段缺失。

## 2. 项目进展

### 已关闭事项：认证测试隔离问题出现配套处理

| 事项 | 进展及意义 | 状态边界 |
|---|---|---|
| [PR #4798：隔离 Iron Proxy 认证测试中的开发者令牌](https://github.com/nanocoai/nanoclaw/pull/4798) | 旨在避免测试读取并打印开发者环境中的 Claude OAuth Token，改善测试可重复性和凭据处理安全性 | 数据仅标记 **CLOSED**，无法确认是否合并 |
| [Issue #4795：认证测试使用并打印真实令牌](https://github.com/nanocoai/nanoclaw/issues/4795) | 与上述 PR 对应的问题已关闭 | 关闭原因、验证结果及修复是否进入主分支均未提供 |

**整体推进判断**：本窗口可确认的是一组问题与修复提案已关闭，以及多项修复进入待审队列；**无法据此确认任何 PR 已合并，也不能认定相关问题已在发布版本中修复**。

### 待合并的重要进展

- **恢复异步交互的完整性**：[PR #4805](https://github.com/nanocoai/nanoclaw/pull/4805) 拟避免一次性任务会话提前关闭导致回复无法重试；[PR #4797](https://github.com/nanocoai/nanoclaw/pull/4797) 拟将问题超时后的迟到回答交给代理，减少交互丢失和无效唤醒。
- **保护长期使用中的代理记忆**：[PR #4790](https://github.com/nanocoai/nanoclaw/pull/4790) 拟避免更新模板时覆盖已有代理的 `memory/` 文件，对个人助手的上下文连续性尤其重要。
- **完善 Slack 首次使用体验**：[PR #4806](https://github.com/nanocoai/nanoclaw/pull/4806)、[#4800](https://github.com/nanocoai/nanoclaw/pull/4800)、[#4801](https://github.com/nanocoai/nanoclaw/pull/4801) 分别处理建议提示重新展示、欢迎语与实际按钮不一致、手动配置文档遗漏等问题。

## 3. 社区热点

**本日无法按评论数或反应数评出“讨论最热”条目。** 以下按相关条目集中度及影响范围归纳，不代表实际互动排名。

| 集中议题 | 相关条目 | 背后的诉求 |
|---|---|---|
| Slack 接入体验 | [Issue #4802](https://github.com/nanocoai/nanoclaw/issues/4802)、[#4799](https://github.com/nanocoai/nanoclaw/issues/4799)；[PR #4806](https://github.com/nanocoai/nanoclaw/pull/4806)、[#4800](https://github.com/nanocoai/nanoclaw/pull/4800)、[#4801](https://github.com/nanocoai/nanoclaw/pull/4801) | 不同客户端在线状态、应用权限及创建方式下，欢迎体验应保持准确、可用 |
| 代理权限与信任边界 | [Issue #4791](https://github.com/nanocoai/nanoclaw/issues/4791)、[#4792](https://github.com/nanocoai/nanoclaw/issues/4792)、[#4793](https://github.com/nanocoai/nanoclaw/issues/4793)、[#4794](https://github.com/nanocoai/nanoclaw/issues/4794) | 让外部内容、技能、网络访问和自动任务具有更明确的隔离与审批边界 |
| 多运行后端插件能力 | [PR #4787](https://github.com/nanocoai/nanoclaw/pull/4787)、[#4788](https://github.com/nanocoai/nanoclaw/pull/4788)、[#4789](https://github.com/nanocoai/nanoclaw/pull/4789) | 将插件 hooks 支持扩展至 OpenCode、Codex、Cursor，减少不同后端之间的能力差异 |

## 4. Bug 与稳定性

以下为**基于摘要的影响优先级评估**，并非项目官方严重性定级；同时纳入本日 PR 揭示、但未附独立 Issue 的问题。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：凭据暴露风险** | [Issue #4795](https://github.com/nanocoai/nanoclaw/issues/4795)：认证测试可能使用并打印开发者真实 OAuth Token | 有 [PR #4798](https://github.com/nanocoai/nanoclaw/pull/4798)，两者均关闭，是否合并未知 |
| **高：代理记忆覆盖** | [PR #4790](https://github.com/nanocoai/nanoclaw/pull/4790)：对已有代理执行模板更新可能重置模板附带的上下文文件，包括 `memory/` | 修复 PR 开放 |
| **高：日志泄露敏感参数风险** | [PR #4796](https://github.com/nanocoai/nanoclaw/pull/4796)：Webhook 异常日志记录完整 URL，可能包含 OAuth `code`、`state` 或验证令牌 | 修复 PR 开放，拟仅记录请求路径 |
| **中高：一次性任务回复丢失** | [Issue #4804](https://github.com/nanocoai/nanoclaw/issues/4804)：首次投递失败后，会话若在重试前关闭，后续扫描无法发送回复；报告涉及 main、v2026.11.0 和 v2026.12.0-beta.1 | 有开放的 [PR #4805](https://github.com/nanocoai/nanoclaw/pull/4805) |
| **中：迟到回答无法到达代理** | [PR #4797](https://github.com/nanocoai/nanoclaw/pull/4797)：`ask_user_question` 超时后的回答未被消费，还可能导致宿主持续唤醒 | 修复 PR 开放 |
| **低至中：Slack 建议提示缺失** | [Issue #4802](https://github.com/nanocoai/nanoclaw/issues/4802)：欢迎消息发送时 Slack 未运行，稍后打开 DM 看不到建议提示 | 有开放的 [PR #4806](https://github.com/nanocoai/nanoclaw/pull/4806) |
| **低：Slack 欢迎语误导** | [Issue #4799](https://github.com/nanocoai/nanoclaw/issues/4799)：缺少 `assistant:write` 权限的应用不显示按钮，但欢迎语仍引用按钮 | 有开放的 [PR #4800](https://github.com/nanocoai/nanoclaw/pull/4800)，另有文档 [PR #4801](https://github.com/nanocoai/nanoclaw/pull/4801) |

本批数据未提供明确的进程崩溃报告，也不足以判断上述问题是否属于近期回归。

## 5. 功能请求与路线图信号

### 新增安全加固诉求

- **按代理组限制技能可见范围**：[Issue #4794](https://github.com/nanocoai/nanoclaw/issues/4794) 指出，配置技能选择后，完整技能目录仍被只读挂载；希望只挂载所选技能，并支持通过 `ncl` 配置。
- **按代理组配置出站网络策略**：[Issue #4793](https://github.com/nanocoai/nanoclaw/issues/4793) 希望从全局开关细化到代理组，并为 OneCLI 增加主机允许列表。
- **为自动化任务变更增加可选审批**：[Issue #4792](https://github.com/nanocoai/nanoclaw/issues/4792) 关注代理创建或修改脚本任务、周期任务时的授权边界。
- **标记不可信内容**：[Issue #4791](https://github.com/nanocoai/nanoclaw/issues/4791) 希望明确标识引用消息及工具获取内容，降低模型将外部文本误当作指令的风险。

这些条目均自述为公开讨论的加固建议，**不应据此认定存在已证实、可利用的漏洞**。本批数据也未显示对应实现 PR，不能视为已进入下一版本计划。

### 较明确的实现方向

- **跨后端插件 hooks**：OpenCode、Codex、Cursor 均已有开放 PR，分别为 [#4787](https://github.com/nanocoai/nanoclaw/pull/4787)、[#4788](https://github.com/nanocoai/nanoclaw/pull/4788)、[#4789](https://github.com/nanocoai/nanoclaw/pull/4789)。这是比纯需求更强的近期路线图信号，但 PR 存在堆叠依赖，应分层审查，不能将各自 Files 页的全部改动重复计为新增工作。
- **加固镜像刷新**：[PR #4803](https://github.com/nanocoai/nanoclaw/pull/4803) 拟将 v2026.11.0 对应镜像更新至 `v2026.11.0-20261230T1613`。这是镜像映射更新提案，**不等于发布了新的 NanoClaw 版本**；摘要未披露具体加固内容。

## 6. 用户反馈摘要

**未提供可供分析的 Issue 评论正文，且全部 Issue 评论数为 0。** 以下仅从报告者提交的问题描述中归纳，不代表社区普遍意见：

- **“任务执行完，也必须把结果送达。”** [Issue #4804](https://github.com/nanocoai/nanoclaw/issues/4804) 反映短暂离线后的自动恢复需求，用户不应因投递重试与会话生命周期冲突而收不到结果。
- **“按照接入步骤操作，界面和引导应一致。”** [Issue #4799](https://github.com/nanocoai/nanoclaw/issues/4799)、[#4802](https://github.com/nanocoai/nanoclaw/issues/4802) 显示，Slack 应用配置差异和客户端状态会影响首次使用体验。
- **“自主代理需要更细的控制边界。”** [Issue #4792](https://github.com/nanocoai/nanoclaw/issues/4792)、[#4793](https://github.com/nanocoai/nanoclaw/issues/4793)、[#4794](https://github.com/nanocoai/nanoclaw/issues/4794) 体现了对任务审批、分组网络限制及最小技能暴露的需求。
- **满意度暂无直接证据。** 当前材料以缺陷和加固建议为主，不能据此推断整体用户满意度下降。

## 7. 待处理积压与维护建议

**无法识别“长期未响应”条目**：本批条目均显示当日创建、更新，且没有历史等待时长或评审记录。建议重点跟踪以下待处理队列，而非将其认定为陈年积压：

1. **核实凭据问题的关闭结果**：确认 [#4798](https://github.com/nanocoai/nanoclaw/pull/4798) 是否已合并，以及 [#4795](https://github.com/nanocoai/nanoclaw/issues/4795) 是否有明确的验证与处置说明。
2. **优先审查高影响修复**：包括记忆保护 [#4790](https://github.com/nanocoai/nanoclaw/pull/4790)、日志脱敏 [#4796](https://github.com/nanocoai/nanoclaw/pull/4796) 和任务回复重试 [#4805](https://github.com/nanocoai/nanoclaw/pull/4805)。
3. **为加固提案给出初步分流结果**：对 [#4791](https://github.com/nanocoai/nanoclaw/issues/4791)–[#4794](https://github.com/nanocoai/nanoclaw/issues/4794) 明确接受、拆分或暂缓，避免安全边界需求长期停留在提案阶段。
4. **控制堆叠 PR 的评审风险**：对 hooks 扩展 [#4787](https://github.com/nanocoai/nanoclaw/pull/4787)–[#4789](https://github.com/nanocoai/nanoclaw/pull/4789) 按依赖顺序验证，区分基础改动与各后端增量。

**健康度结论**：NanoClaw 本窗口表现出较好的问题响应和持续开发活跃度，但“已有修复提案”明显多于“可确认交付”。近期最值得关注的是高影响修复的合并、验证及版本落地，而不是单纯增加 PR 数量。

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
**日期：2026-12-31** · [GitHub 仓库](https://github.com/netease-youdao/LobsterAI)

> **统计口径说明**：本报依据提供的更新清单编写。概览统计为过去 24 小时，但部分 PR 的更新时间标注为 12 月 30 日，存在时间窗口或时区口径待核对的问题；以下统一称为“本批更新”。此外，`CLOSED` 不能单独证明 PR 已合并，本文不将其等同于功能已进入主分支。

## 1. 今日速览

本批更新包含 **11 条 PR：2 条开放、9 条已关闭**，无 Issue 更新，也无新版本发布，呈现出以工程交付和稳定性收敛为主的活跃状态。开发重点集中在 DSH 集成：11 条 PR 中有 **7 条属于 DSH 相关变更**，覆盖原生桌面聊天、上下文面板、定时任务、依赖升级与 Windows 回归测试。移动审批链路也得到集中修复，但 Windows 网络工作进程启动和 PTC 重置恢复仍有开放修复待处理。整体看，项目工程活动较活跃，但缺少合并状态、完整测试结果及社区评论数据，尚不能据此认定发布质量或用户满意度已经改善。  
[PR 更新列表](https://github.com/netease-youdao/LobsterAI/pulls?q=is%3Apr)

## 2. 项目进展

以下均为本批清单中 **已关闭、但未提供合并确认** 的重要 PR。

| 方向 | 关键进展及意义 | PR |
|---|---|---|
| 原生桌面交互 | 默认保留 Electron 原生聊天界面，提供实时画面与按需插件面板，并保留 `LOBSTERAI_DSH_CHAT=webui` 回退入口；体现出减少对完整 DSH WebUI 接管依赖的方向。 | [#3636](https://github.com/netease-youdao/LobsterAI/pull/3636) |
| 上下文与 Computer Use | 预热限定范围的上下文视图，完善 `trajectory`、`context`、`fleet` 切换，以及 Computer Use 实时预览的传输固定与诊断。 | [#3638](https://github.com/netease-youdao/LobsterAI/pull/3638) |
| 定时任务接入 | 将 DSH 原生定时工具适配到 `LobsterScheduler`，覆盖列表、查看、创建与编辑，并加入后续编辑防护。 | [#3640](https://github.com/netease-youdao/LobsterAI/pull/3640) |
| DSH 依赖维护 | 内置 DSH 升级到 **0.4.0-rc.2**，移除两份工作区快照相关补丁，补丁数由 **49 降至 47**，并补充回归检查。此为内置依赖升级，不是 LobsterAI 新版本发布。 | [#3630](https://github.com/netease-youdao/LobsterAI/pull/3630) |
| 移动审批 | 修复工作区外操作、PPT 任务及远控状态切换相关的手机审批问题，同时保留敏感内容在电脑端处理的边界。 | [#3633](https://github.com/netease-youdao/LobsterAI/pull/3633)、[#3635](https://github.com/netease-youdao/LobsterAI/pull/3635) |
| 运行与测试可靠性 | 规范受管 bundle 的真实路径、细分 host 启动失败，并调整 Windows 工作台历史与面板测试。 | [#3639](https://github.com/netease-youdao/LobsterAI/pull/3639)、[#3631](https://github.com/netease-youdao/LobsterAI/pull/3631) |
| 多端分析 | 通过现有、考虑用户同意状态的 rlog 上报机制，补充桌面及 Android、iOS、HarmonyOS 的广告曝光与点击统计。 | [#3634](https://github.com/netease-youdao/LobsterAI/pull/3634) |

**进展判断**：本批工作同时覆盖交互入口、任务执行、远程审批和运行可靠性，属于较成体系的集成收敛，而非单点功能堆叠。不过，实际进入主分支及最终发布的范围仍需核对上述 PR 的合并记录。

## 3. 社区热点

**无法按讨论热度排名**：所有 PR 的评论字段均为 `undefined`，不能视为零评论；提供的 👍 均为 0，且没有 Issue 更新。因此，下列仅是开发关注主题，不代表社区讨论最热。

- **原生聊天与实时可视化**：连续变更围绕原生聊天、上下文切换和 Computer Use 预览展开，反映维护者正在统一桌面交互体验，降低多界面切换带来的复杂度。  
  [#3636](https://github.com/netease-youdao/LobsterAI/pull/3636)、[#3638](https://github.com/netease-youdao/LobsterAI/pull/3638)
- **手机端审批可用性与安全边界**：两条修复集中处理“手机可见任务但无法完成审批”、切换远控后能力更新不及时、过期审批卡片干扰操作等问题，诉求是让远程使用真正形成闭环，同时避免放宽敏感操作限制。  
  [#3633](https://github.com/netease-youdao/LobsterAI/pull/3633)、[#3635](https://github.com/netease-youdao/LobsterAI/pull/3635)

## 4. Bug 与稳定性

以下按**潜在使用影响**排序，并非维护者正式严重性分级；清单没有新增 Issue，主要依据修复 PR 描述整理。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| 高 | **Windows 网络工作进程启动被误杀**：实际启动 RSS 为 260.5 MiB，首个心跳超过 192 MiB 限制，健康进程尚未就绪就被 supervisor 终止，可能阻断相关网络能力。 | 已有 fix PR，**开放待处理**：[ #3632](https://github.com/netease-youdao/LobsterAI/pull/3632)；关联 [#3594](https://github.com/netease-youdao/LobsterAI/issues/3594) |
| 中高 | **PTC 重置后的已完成结果恢复**：当前桌面启动周期内发生重置后，需要允许重新核验已完成的本地 turn，同时检查派发归属与待处理输入，避免错误接受结果。 | 已有 fix PR，**开放待处理**：[ #3637](https://github.com/netease-youdao/LobsterAI/pull/3637)；关联 [#3457](https://github.com/netease-youdao/LobsterAI/issues/3457) |
| 中 | **手机审批链路不完整**：工作区外操作、PPT 长内容审批或远控切换后可能要求回电脑处理；旧审批卡片也可能干扰当前操作。 | fix PR 均已关闭，合并待核实：[ #3633](https://github.com/netease-youdao/LobsterAI/pull/3633)、[#3635](https://github.com/netease-youdao/LobsterAI/pull/3635) |
| 中 | **DSH 受管路径与启动诊断问题**：路径规范化及 junction 目标比较存在修正需求；启动失败分类也需改善。 | fix PR 已关闭，合并待核实：[ #3639](https://github.com/netease-youdao/LobsterAI/pull/3639) |
| 低／测试可靠性 | **Windows 工作台回归测试不稳定**：涉及冷启动、历史跳转、面板截图和输入检查。测试调整不能直接等同于产品缺陷已修复。 | test PR 已关闭：[ #3631](https://github.com/netease-youdao/LobsterAI/pull/3631) |

## 5. 功能请求与路线图信号

本批没有可核实的新增用户功能请求。根据 PR，可观察到以下后续版本候选方向，但**不构成发布承诺**：

- **原生桌面工作台成为主要交互路径**：默认原生聊天、按需面板和上下文预热形成连续改动，可能继续围绕切换流畅度、预览稳定性与回退能力打磨。  
  [#3636](https://github.com/netease-youdao/LobsterAI/pull/3636)、[#3638](https://github.com/netease-youdao/LobsterAI/pull/3638)
- **定时任务统一接入现有调度器**：原生 schedule 工具适配显示，定时任务正在与 LobsterAI 自身执行体系整合。  
  [#3640](https://github.com/netease-youdao/LobsterAI/pull/3640)
- **移动远控从“可查看”走向可完成更多审批**：当前方向是在既有校验和敏感内容限制下扩展手机端可处理范围，而非全面开放远程操作权限。  
  [#3633](https://github.com/netease-youdao/LobsterAI/pull/3633)、[#3635](https://github.com/netease-youdao/LobsterAI/pull/3635)

## 6. 用户反馈摘要

**本批无 Issue 正文或评论，无法提炼真实用户评价、满意度或需求频次。** 以下仅是 PR 描述反映的使用痛点，不应当作用户原话：

- **离开电脑后仍需完成审批**：仅查看会话中的工作区外操作、PPT 任务，以及远控刚开启时的首笔审批，是本批明确覆盖的场景。PR 描述提供了 macOS 与 iPhone 14 Plus 的开发环境验证记录，但不能替代广泛用户验证。  
  [#3633](https://github.com/netease-youdao/LobsterAI/pull/3633)、[#3635](https://github.com/netease-youdao/LobsterAI/pull/3635)
- **Windows 启动可靠性**：网络进程可能因内存阈值被误判为异常，属于用户难以自行定位、却可能直接影响可用性的底层问题。  
  [#3632](https://github.com/netease-youdao/LobsterAI/pull/3632)

## 7. 待处理积压

目前只能确认以下两条开放 PR；二者均创建于 12 月 30 日，**不能称为长期积压**。由于缺少完整历史、评论和维护者响应记录，也无法识别长期未响应的重要事项。

| 待关注事项 | 建议关注点 | 链接 |
|---|---|---|
| Windows 网络 worker 启动修复 | 优先核实启动内存阈值调整是否消除误杀，并兼顾运行期资源保护。 | [#3632](https://github.com/netease-youdao/LobsterAI/pull/3632) |
| PTC 重置恢复 | 重点审查同一 turn 的验证、派发归属与待处理输入检查，防止恢复结果错配。 | [#3637](https://github.com/netease-youdao/LobsterAI/pull/3637) |

**健康度结论**：项目当前体现出较强的工程推进与稳定性治理投入，尤其是 DSH 集成和移动审批链路；下一步最值得关注的是两条开放修复的落地，以及已关闭 PR 的实际合并、CI 和发布验证结果。现有数据不足以评价长期积压健康度或社区满意度。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期：2026-12-31**  
**项目：[moltis-org/moltis](https://github.com/moltis-org/moltis)**

> 数据口径：依据所提供的过去 24 小时更新清单。清单中的 Issue、PR 创建及更新时间均标为 2026-12-30；由于缺少具体时间与时区，本报沿用给定统计窗口，不将其视为 12 月 31 日当天新建。

## 1. 今日速览

过去 24 小时，Moltis 有 **1 条 Issue、1 条 PR 更新**，无 Issue 关闭、无 PR 合并或关闭，也无新版本发布，整体属于**低活跃度的维护窗口**。新增问题聚焦 Cron 定时任务未遵守超时配置，反映后台任务执行控制的可靠性诉求。待合并 PR 则着力统一记忆搜索实现，并修复含标点查询的检索行为。当前样本不足以判断项目长期健康度，但可确认本窗口的工作重点是稳定性与基础能力维护，尚无已交付变更。[项目仓库](https://github.com/moltis-org/moltis) · [Issue #1433](https://github.com/moltis-org/moltis/issues/1433) · [PR #1432](https://github.com/moltis-org/moltis/pull/1432)

## 2. 项目进展

### 暂无已合并成果，记忆搜索修复等待审查
本窗口没有已合并或已关闭的重要 PR，**不能将待审改动计为已落地成果**。目前主要推进项为：

- **[PR #1432：使用共享 `moonkit-memory` crate 搜索笔记](https://github.com/moltis-org/moltis/pull/1432)**  
  作者：`penso`；状态：**OPEN**。
  - 以共享库替换 Moltis 自有的关键词查询构建与排名融合实现，使用项目已固定的 moonkit 修订版本。
  - SQLite 后端关键词搜索改用 `moonkit_memory::Query`，由标点分隔词项；摘要明确举例，查询 `37.759` 现在能够找到包含该内容的笔记。
  - **价值判断：**有望改善包含标点的文本检索，并减少重复维护搜索逻辑的成本。
  - **交付边界：**尚未合并；当前资料未提供测试结果、完整影响范围或发布安排。

## 3. 社区热点

本窗口仅有两项更新，尚未形成可确认的高热度讨论，不能据此建立有意义的热度排名。

| 议题 | 已知互动 | 背后的诉求 |
|---|---|---|
| [Issue #1433：Cron jobs ignore `payload.timeout_secs`](https://github.com/moltis-org/moltis/issues/1433) | 0 评论、0 👍 | 定时任务应遵守配置的超时限制，使自动化执行时长更可预测。 |
| [PR #1432：共享记忆搜索实现](https://github.com/moltis-org/moltis/pull/1432) | 评论数未提供、0 👍 | 改善笔记检索准确性，并统一搜索底层实现。 |

**观察：**Issue 暂无公开讨论；PR 评论字段为 `undefined`，不能等同于零评论，也无法据此判断审查参与程度。

## 4. Bug 与稳定性

以下按潜在影响排序，**并非维护者已确认的严重级别**。

| 优先级判断 | 问题与潜在影响 | 当前状态 | 是否已有 fix PR |
|---|---|---|---|
| **优先排查：任务执行控制** | [Issue #1433](https://github.com/moltis-org/moltis/issues/1433)：Cron 任务忽略 `payload.timeout_secs`。若属实，可能导致任务超过预期运行时长，增加资源占用或任务重叠风险；实际影响尚未确认。 | OPEN；报告者勾选正在使用最新版；无评论。摘要未包含完整复现步骤及日志。 | **所给数据中未见关联修复 PR。** |
| **一般功能正确性：记忆检索** | [PR #1432](https://github.com/moltis-org/moltis/pull/1432) 涉及含标点查询的笔记匹配问题，可能影响用户找回相关记忆的成功率。 | 修复方案已提出，待合并。 | **有：#1432，但尚未交付。** |

资料中没有明确报告崩溃、数据丢失或安全事件；这仅代表当前样本未涉及，并非证明不存在。

## 5. 功能请求与路线图信号

- **没有独立的新功能请求。**[Issue #1433](https://github.com/moltis-org/moltis/issues/1433) 属于既有超时参数的行为修复诉求，不宜归类为新增功能。
- **短期候选方向：记忆搜索一致性与实现复用。**[PR #1432](https://github.com/moltis-org/moltis/pull/1432) 已有具体改动，是当前最明确的潜在后续版本内容，但没有合并或发布承诺。
- **需要维护者确认的优先级：Cron 超时语义。**[Issue #1433](https://github.com/moltis-org/moltis/issues/1433) 若被复现，值得明确超时是否覆盖整个任务执行链，以及超时后的取消行为；这些是排查建议，不是已公布路线图。

## 6. 用户反馈摘要

**当前没有可用于提炼的 Issue 评论**：唯一 Issue 评论数为 0。因此，以下仅来自报告标题与提交摘要，不代表多位用户共识。

- **配置与执行行为不一致：**[Issue #1433](https://github.com/moltis-org/moltis/issues/1433) 反映用户希望通过 `payload.timeout_secs` 控制定时任务时长，但报告称配置未生效。缺少具体任务类型与超时表现，暂不能进一步归纳实际使用场景。
- **笔记应能按原有内容检索：**[PR #1432](https://github.com/moltis-org/moltis/pull/1432) 展示了含标点文本的检索边界问题。这是提交者提供的修复背景，不能直接视作用户满意度反馈。
- **暂无满意度结论：**没有提供用户对修复效果的确认、赞扬或后续投诉。[相关 Issue](https://github.com/moltis-org/moltis/issues/1433)

## 7. 待处理积压

**无法确认存在长期未响应积压。**两项记录均于 2026-12-30 创建并更新，距日报日期较近；当前清单也未包含更早的未处理事项。

建议维护者优先关注：

| 待办 | 建议动作 | 当前判断 |
|---|---|---|
| [Issue #1433](https://github.com/moltis-org/moltis/issues/1433) | 首次分诊，补充复现步骤、预期超时与实际运行时长，核查 `payload.timeout_secs` 的生效路径。 | 新报告，尚无评论，不应标记为长期滞留。 |
| [PR #1432](https://github.com/moltis-org/moltis/pull/1432) | 审查共享搜索实现的行为变化，重点核对含标点查询及排名融合替换后的回归测试。 | 待合并；审查状态与测试结果未知。 |

**健康度结论：**本窗口有明确的问题报告与修复提案，但暂无关闭、合并或发布成果。后续应重点观察 **Cron 问题的首次响应与复现进展**，以及 **记忆搜索 PR 的验证和合并情况**，而不宜仅凭单日低更新量判断项目停滞。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-12-31**

> **统计口径说明**：本日报依据所提供的数据快照编写，未实时核验 GitHub。项目名称为 CoPaw，但明细均指向 `agentscope-ai/QwenPaw`，下文链接按明细仓库生成，不据此推断项目已更名。部分记录更新时间为 12 月 30 日，因缺少具体时间与时区，沿用给定的“过去 24 小时”统计口径；PR 评论字段为 `undefined`，不视为零评论。

## 1. 今日速览

过去 24 小时共收录 **3 条 Issue 更新、15 条 PR 更新**，其中 **14 条 PR 待合并、1 条已关闭**，无新版本发布，开发提交活跃，但尚无可确认的合并成果。PR 主题以修复为主：按标题统计，**11 条为修复、4 条为功能新增**，其中 7 条涉及安全边界加固。当前最值得关注的是 macOS 沙箱限制失效，以及同一 Agent 多会话下的子任务隔离与仓库绑定问题，分别涉及安全性与核心任务可靠性。与此同时，多 Agent 执行后端、搜索能力和实时语音仍在扩展，但主要功能 PR 尚未合并，项目呈现“**修复集中提交、能力继续扩展、审查验证待推进**”的状态。  
相关链接：[PR 列表](https://github.com/agentscope-ai/QwenPaw/pulls) · [Issue 列表](https://github.com/agentscope-ai/QwenPaw/issues)

## 2. 项目进展

### 唯一已关闭 PR：备份恢复补齐 checkpoint Git 目录

[PR #9562](https://github.com/agentscope-ai/QwenPaw/pull/9562) 针对文件型备份恢复后的 checkpoint 仓库结构提出修复：在 `HEAD`、`config` 存在时，重新创建 ZIP 未保存的空目录 `objects/` 与 `refs/`，以保持有效的 Git 仓库结构。

- **预期价值**：减少恢复后 checkpoint 仓库结构不完整的问题。
- **状态限制**：数据仅标记为 `CLOSED`，未提供合并信息，**不能认定修复已进入主分支**。

### 整体推进判断

本批数据反映出较多修复方案已经提交，但 **14 条 PR 仍处于 OPEN 状态**，且没有新版本发布。因此，今日更明确的进展是“问题定位与候选方案增加”，而非“修复已交付”。维护重点应从提交数量转向安全审查、回归测试与合并落地。  
相关链接：[待合并 PR](https://github.com/agentscope-ai/QwenPaw/pulls?q=is%3Apr+is%3Aopen)

## 3. 社区热点

现有 Issue 均为 **0 个 👍**；PR 评论数据缺失，无法比较 PR 讨论热度。以下仅按已知 Issue 评论数排序：

| 热点 | 已知互动 | 背后的诉求 |
|---|---:|---|
| [#9574：另一会话启动任务后，原会话运行中的 fork 被作废](https://github.com/agentscope-ai/QwenPaw/issues/9574) | 3 条评论 | 用户需要同一 Agent 的多个会话能够独立并行执行，避免任务实际完成却被判失败。 |
| [#9575：fork 子 Agent 使用默认仓库，而非聊天绑定仓库](https://github.com/agentscope-ai/QwenPaw/issues/9575) | 2 条评论 | 用户期望项目上下文完整传递到子 Agent，确保修改与合并都发生在正确仓库。 |
| [#9573：macOS Seatbelt 的 `deny_paths` 约束失效](https://github.com/agentscope-ai/QwenPaw/issues/9573) | 1 条评论 | 用户依赖沙箱提供真实的文件访问隔离，而不只是配置层面的限制。 |

**观察**：评论量总体不高，不能据此判断为大规模社区共识；但两个并发执行问题来自同一报告者、同一主干版本环境，提示多项目、多会话工作流值得专项回归。

## 4. Bug 与稳定性

以下按**潜在影响**排序，属于基于摘要的初步分级，不等同于官方漏洞评级。

### 高优先级：沙箱文件访问边界

- **问题**：macOS `deny_paths` 可能被可写挂载允许规则覆盖，且未充分处理符号链接目标。
- **影响**：配置为禁止访问的路径仍可能可写或可达，影响用户对隔离边界的信任。
- **修复状态**：已有 **OPEN** 的 [PR #9576](https://github.com/agentscope-ai/QwenPaw/pull/9576)，摘要还覆盖路径规范化和祖先目录重命名等场景；尚不能视为修复完成。
- **来源**：[Issue #9573](https://github.com/agentscope-ai/QwenPaw/issues/9573)。

### 高优先级：跨会话任务生命周期冲突

- **问题**：同一 Agent 的第二个会话启动 `/ultrawork`、`/team` 或 `/autopilot` 后，第一个会话的运行中 fork 被标记为 superseded。
- **影响**：子任务可能已经完成工作，但系统仍报告失败，损害并发执行可靠性。
- **修复状态**：所提供列表中**未见对应 fix PR**。
- **来源**：[Issue #9574](https://github.com/agentscope-ai/QwenPaw/issues/9574)。

### 高优先级：子 Agent 仓库上下文错误

- **问题**：聊天绑定项目 X、Agent 默认项目为 Y 时，fork 子 Agent 获得 Y 的 worktree。
- **影响**：目标文件缺失，产出分支无法合并回 X，多项目委派工作流受阻。
- **修复状态**：所提供列表中**未见对应 fix PR**。
- **来源**：[Issue #9575](https://github.com/agentscope-ai/QwenPaw/issues/9575)。

### 其他待审安全与稳定性修复

以下问题来自 PR 描述，尚无独立验证结果，且全部仍为 OPEN：

| 类别 | 修复方向 | PR |
|---|---|---|
| 认证边界 | 直接连接方为受信代理时，不再沿用回环地址免认证逻辑 | [#9572](https://github.com/agentscope-ai/QwenPaw/pull/9572) |
| 认证失败处理 | 认证文件加载异常时保持拒绝访问，避免误判为未注册用户 | [#9567](https://github.com/agentscope-ai/QwenPaw/pull/9567) |
| 备份恢复 | 校验归档中的 `agent_id`，防止路径穿越 | [#9571](https://github.com/agentscope-ai/QwenPaw/pull/9571) |
| Git 参数边界 | 拒绝类似命令选项的 URL、分支和引用输入 | [#9570](https://github.com/agentscope-ai/QwenPaw/pull/9570) |
| 运行环境隔离 | 在托管运行时过滤 `GIT_*`、`NODE_OPTIONS` | [#9569](https://github.com/agentscope-ai/QwenPaw/pull/9569) |
| 动态代码校验 | 限制协程、栈帧等对象的内省属性访问 | [#9568](https://github.com/agentscope-ai/QwenPaw/pull/9568) |
| 路由兼容性 | 修复 `PawApp.route` 请求上下文依赖的签名绑定 | [#9566](https://github.com/agentscope-ai/QwenPaw/pull/9566) |
| 通知可靠性 | 扩大待通知记录扫描范围，避免旧记录持续遗漏 | [#9560](https://github.com/agentscope-ai/QwenPaw/pull/9560) |

安全修复的集中出现说明相关边界正在接受关注，但仅凭提交数量，不能判断漏洞已经验证、修复已生效，或整体安全性已经提升。

## 5. 功能请求与路线图信号

本批 Issue 均为 Bug，**没有直接的新功能请求**。路线图信号主要来自待合并 PR，不代表官方版本承诺。

| 方向 | 候选进展 | 下一版本判断 |
|---|---|---|
| 多执行后端 | [#9565](https://github.com/agentscope-ai/QwenPaw/pull/9565)：可选 Claude Agent 与可配置 ACP 插件，支持在同一聊天中切换执行后端 | 是明确的扩展方向；但标记为 `XXXL`，集成与兼容性审查可能较重。 |
| 搜索与证据获取 | [#9563](https://github.com/agentscope-ai/QwenPaw/pull/9563)：内置 You.com provider；[#9564](https://github.com/agentscope-ai/QwenPaw/pull/9564)：独立搜索及网页/PDF 提取插件 | 两条接入路径并行推进，显示搜索生态扩展意图；需明确定位与配置关系。 |
| 实时语音与桌面自动化 | [#9559](https://github.com/agentscope-ai/QwenPaw/pull/9559)：PawLive 实时语音路由与桌面自动化改进 | 目前主要依据标题，正文仍含模板占位，无法判断实际完成度和交付时间。 |
| 自托管模型易用性 | [#9561](https://github.com/agentscope-ai/QwenPaw/pull/9561)：澄清 SystemOne 自托管配置及决策模型适配 | 属于较聚焦的配置体验修复，可作为近期候选，但仍待评审。 |

**综合判断**：安全与正确性修复具备优先交付理由；大型功能扩展是否进入下一版本，仍取决于评审、测试与维护者决策。

## 6. 用户反馈摘要

**数据限制：未提供评论正文。** 以下仅从 Issue 描述提炼使用痛点，不冒充评论内容，也不推断用户满意度。

- **“并行任务不能互相干扰”**：用户会在同一 Agent 下同时运行多个会话，期望任务状态和子 Agent 生命周期以会话为边界隔离。[#9574](https://github.com/agentscope-ai/QwenPaw/issues/9574)
- **“子 Agent 必须继承当前项目”**：用户在多个仓库间切换，要求聊天绑定、worktree 创建与结果合并保持一致。[#9575](https://github.com/agentscope-ai/QwenPaw/issues/9575)
- **“安全配置必须按实际文件路径生效”**：macOS 用户期待禁止路径规则在可写挂载、符号链接等场景下仍可靠执行。[#9573](https://github.com/agentscope-ai/QwenPaw/issues/9573)

目前可确认的是这些具体工作流存在受阻反馈；没有足够材料总结正向评价或整体满意度。

## 7. 待处理积压

本批条目主要创建于 **12 月 30—31 日**，缺少维护者响应时间与更早历史，**无法识别长期未响应积压**。建议优先关注以下近期审查队列：

1. **尽快分诊并发执行与仓库绑定问题**：两者均未见对应修复 PR，应确认影响范围、复现条件及负责人。  
   [#9574](https://github.com/agentscope-ai/QwenPaw/issues/9574) · [#9575](https://github.com/agentscope-ai/QwenPaw/issues/9575)

2. **优先审查认证与沙箱修复**：验证修复有效性，并检查是否影响正常代理部署和文件访问。  
   [#9576](https://github.com/agentscope-ai/QwenPaw/pull/9576) · [#9572](https://github.com/agentscope-ai/QwenPaw/pull/9572) · [#9567](https://github.com/agentscope-ai/QwenPaw/pull/9567)

3. **为大型功能 PR 降低审查不确定性**：Claude/ACP 与 PawLive 均为 `XXXL`；PawLive 尤其需要补齐变更说明、测试范围与安全考量。  
   [#9565](https://github.com/agentscope-ai/QwenPaw/pull/9565) · [#9559](https://github.com/agentscope-ai/QwenPaw/pull/9559)

4. **澄清唯一关闭 PR 的处置结果**：确认 checkpoint 恢复修复是否合并、被替代或不予采纳，避免状态与用户预期脱节。  
   [#9562](https://github.com/agentscope-ai/QwenPaw/pull/9562)

---

**健康度结论**：开发活动活跃，安全与稳定性问题已有较密集的候选修复；但当前快照不足以证明修复已落地。下一观察重点应是 **安全 PR 的验证和合并、两项核心 Agent 工作流问题的响应，以及修复何时进入可用版本**。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-31**  
项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

> **统计口径**：依据所提供的过去 24 小时数据；明细包含 12 月 30—31 日的更新。24 条 PR 中仅展示了 20 条，因此具体议题分析限于已展示内容。所有功能和修复均以当前状态为准，**待合并不代表已交付**。

## 1. 今日速览

ZeroClaw 今日记录 **6 条 Issue 更新、24 条 PR 更新**，贡献端较活跃，但本统计窗口内 **没有 Issue 关闭、PR 合并或关闭，也没有新版本发布**。工作重点集中在多渠道消息接入正确性、Web 控制台体验，以及外部记忆重排服务的部署兼容性。多个新问题已出现对应修复 PR，说明贡献者响应积极，但修复效果仍需经过评审、测试和合并验证。项目当前最值得关注的是一项标记为高风险的安全公告扫描失败，以及尚未完成交付闭环的渠道可靠性问题。  
相关：[PR 队列](https://github.com/zeroclaw-labs/zeroclaw/pulls) · [安全扫描 Issue #13863](https://github.com/zeroclaw-labs/zeroclaw/issues/13863)

## 2. 项目进展

### 已交付进展：本窗口内暂无

统计中合并或关闭的 PR 为 **0 条**，因此不能将下列工作计为已落地主干的能力。今日更准确的状态是：**修复与功能候选供给活跃，实际交付进度尚未体现**。  
相关：[项目 PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)

### 重点待合并工作

| 方向 | 主要进展与价值 | 当前状态 |
|---|---|---|
| 消息顺序正确性 | Bluesky、Reddit 拟将未读消息按从旧到新分发，避免多条连续消息以逆序进入对话 | 待合并：[Bluesky #13885](https://github.com/zeroclaw-labs/zeroclaw/pull/13885)、[Reddit #13887](https://github.com/zeroclaw-labs/zeroclaw/pull/13887) |
| Telegram 接入完整性 | 拟处理广播频道的 `channel_post` 更新，解决帖子被静默丢弃的问题 | 待合并：[#13871](https://github.com/zeroclaw-labs/zeroclaw/pull/13871) |
| 跨入口会话一致性 | 拟修复渠道和 CLI 对话后，Dashboard 会话同步相关问题 | 待合并：[#13870](https://github.com/zeroclaw-labs/zeroclaw/pull/13870) |
| 登录与运行时可靠性 | ZeroCode 拟改善 OIDC 重新登录流程、保留相关会话，并强化守护进程子进程回收 | 待合并；`size:XL`，需充分回归：[#13884](https://github.com/zeroclaw-labs/zeroclaw/pull/13884) |
| 中文界面覆盖 | 拟新增 1,258 个简体中文词条，将所述字典覆盖从 364/1,622 补齐至全部英文键 | 待合并：[#13872](https://github.com/zeroclaw-labs/zeroclaw/pull/13872) |
| 稳定性治理 | 补充稳定性分层文档，回应 v1.0.0 检查清单要求 | 待合并：[#13882](https://github.com/zeroclaw-labs/zeroclaw/pull/13882) |

## 3. 社区热点

**无法据现有数据建立真实热度排名**：6 条 Issue 均为 **0 评论、0 点赞**；已展示 PR 的评论字段均为 `undefined`，不能视作 0，也无法据此判断哪条讨论最活跃。以下按议题重要性与关联贡献归纳，而非按互动量排序。

- **多渠道消息语义与上下文完整性**：Bluesky 的消息逆序问题已有对应修复，Reddit 也出现同类修复。其背后诉求不是单纯“收到消息”，而是让智能体按正确时间顺序理解用户意图。  
  链接：[Issue #13883](https://github.com/zeroclaw-labs/zeroclaw/issues/13883) · [PR #13885](https://github.com/zeroclaw-labs/zeroclaw/pull/13885) · [PR #13887](https://github.com/zeroclaw-labs/zeroclaw/pull/13887)

- **受控部署环境的兼容性**：外部 reranker 需要 API Key 和私有 CA 支持，反映用户希望连接需要身份认证的托管服务，以及使用私有证书体系的内部服务。  
  链接：[Issue #13878](https://github.com/zeroclaw-labs/zeroclaw/issues/13878) · [PR #13879](https://github.com/zeroclaw-labs/zeroclaw/pull/13879)

- **升级安全性的可判断性**：稳定性分层文档需求表明，使用者需要清晰理解组件成熟度和升级风险，而非自行拼接多处说明。  
  链接：[Issue #13881](https://github.com/zeroclaw-labs/zeroclaw/issues/13881) · [PR #13882](https://github.com/zeroclaw-labs/zeroclaw/pull/13882)

## 4. Bug 与稳定性

### 新报告问题：按已知风险排序

| 优先级 / 严重程度 | 问题与影响 | 是否已有 fix PR |
|---|---|---|
| **高风险标签，实际影响待核实** | 安全公告扫描失败，涉及 `RUSTSEC-2026-0724`、`0740`、`0741`；摘要不足以确认受影响依赖、可利用条件和运行时暴露范围 | 所给明细中未见明确对应修复。[Issue #13863](https://github.com/zeroclaw-labs/zeroclaw/issues/13863) |
| **S2：功能降级** | Telegram 广播频道帖子被静默丢弃，消息无法到达 Agent，且缺少明显日志提示 | **有，待合并**。[Issue #13865](https://github.com/zeroclaw-labs/zeroclaw/issues/13865) → [PR #13871](https://github.com/zeroclaw-labs/zeroclaw/pull/13871) |
| **S2：行为异常** | Bluesky 未读线程消息按从新到旧分发；同一发送者、同一线程合并后可能影响上下文顺序 | **有，待合并**。[Issue #13883](https://github.com/zeroclaw-labs/zeroclaw/issues/13883) → [PR #13885](https://github.com/zeroclaw-labs/zeroclaw/pull/13885) |
| **S3：轻微界面问题** | SOP Runs `/runs` 页面缺少内边距，内容紧贴侧栏及视口边缘 | **有，待合并**。[Issue #13867](https://github.com/zeroclaw-labs/zeroclaw/issues/13867) → [PR #13868](https://github.com/zeroclaw-labs/zeroclaw/pull/13868) |

### 其他稳定性修复候选

- **渠道内容保真**：微信引用文本保留、钉钉语音转写读取、Nextcloud Talk 富对象占位符填充，均旨在减少进入 Agent 的上下文信息损失。  
  链接：[#13873](https://github.com/zeroclaw-labs/zeroclaw/pull/13873) · [#13869](https://github.com/zeroclaw-labs/zeroclaw/pull/13869) · [#13864](https://github.com/zeroclaw-labs/zeroclaw/pull/13864)

- **渠道格式与 API 限制适配**：Telegram 星号误判为斜体、WhatsApp 交互列表总行数限制已有修复提案。  
  链接：[#13877](https://github.com/zeroclaw-labs/zeroclaw/pull/13877) · [#13876](https://github.com/zeroclaw-labs/zeroclaw/pull/13876)

- **移动端可用性**：拟避免软件键盘遮挡已聚焦的聊天输入区。  
  链接：[#13875](https://github.com/zeroclaw-labs/zeroclaw/pull/13875)

另有 `js-yaml` 开发依赖升级 PR，摘要包含安全更新信息，但**不能据此认定其修复了上述 Rust 安全公告**。  
链接：[PR #13889](https://github.com/zeroclaw-labs/zeroclaw/pull/13889)

## 5. 功能请求与路线图信号

| 信号 | 用户价值 | 纳入后续版本的观察判断 |
|---|---|---|
| 外部 reranker 支持 `api_key` 和 `tls_ca_cert_path` | 接入需要 Bearer 认证或私有 CA 的重排服务 | 已有实现候选，但带 `risk:high`、`needs-author-action` 标签，仍有待处理事项，不能判断即将发布。[#13878](https://github.com/zeroclaw-labs/zeroclaw/issues/13878) / [#13879](https://github.com/zeroclaw-labs/zeroclaw/pull/13879) |
| 新增 AI API 模型提供商 | 扩展 OpenAI 兼容模型服务接入选择 | 已提交 PR，尚无合并或版本承诺。[#13886](https://github.com/zeroclaw-labs/zeroclaw/pull/13886) |
| Dashboard 代码块复制按钮 | 减少复制代码片段时的手工清理 | 属于已有实现候选的易用性增强。[#13874](https://github.com/zeroclaw-labs/zeroclaw/pull/13874) |
| 稳定性分层与维护技能目录调整 | 改善升级预期管理，降低维护流程对特定工具目录的耦合 | 体现发布治理与工具中立化方向，不代表 v1.0.0 发布时间已确定。[#13882](https://github.com/zeroclaw-labs/zeroclaw/pull/13882) / [#13880](https://github.com/zeroclaw-labs/zeroclaw/pull/13880) |

## 6. 用户反馈摘要

**未提供 Issue 评论正文，且所列 Issue 评论数均为 0，因此不能提炼“评论共识”或满意度。** 以下仅总结 Issue 描述中的实际痛点：

- **“消息发了，但 Agent 没收到，也看不到错误。”** Telegram 广播频道的静默丢弃问题影响故障定位和接入信任度。  
  来源：[Issue #13865](https://github.com/zeroclaw-labs/zeroclaw/issues/13865)

- **“连续消息需要按真实顺序理解。”** Bluesky 用户场景涉及同一线程多条未读消息，倒序处理会破坏对话语义。  
  来源：[Issue #13883](https://github.com/zeroclaw-labs/zeroclaw/issues/13883)

- **“接口格式兼容，不等于部署可用。”** reranker 缺少认证和私有 CA 支持，成为连接实际服务的障碍。  
  来源：[Issue #13878](https://github.com/zeroclaw-labs/zeroclaw/issues/13878)

- **“升级前需要更明确的稳定性说明。”** 现有信息分散，增加判断更新是否安全的成本。  
  来源：[Issue #13881](https://github.com/zeroclaw-labs/zeroclaw/issues/13881)

## 7. 待处理积压与维护建议

现有明细均为近期创建或更新，**不足以识别长期未响应的积压**；新 Issue 暂无评论也不能直接认定维护者响应迟缓。建议优先跟进以下队列：

1. **核实安全扫描失败的具体影响与处置路径**：明确受影响依赖、修复版本及是否阻断发布。  
   [Issue #13863](https://github.com/zeroclaw-labs/zeroclaw/issues/13863)

2. **优先闭环 S2 消息可靠性问题**：审查 Telegram 和 Bluesky 修复，并验证正常消息路径未受回归影响。  
   [PR #13871](https://github.com/zeroclaw-labs/zeroclaw/pull/13871) · [PR #13885](https://github.com/zeroclaw-labs/zeroclaw/pull/13885)

3. **处理高风险且需作者行动的功能 PR**：澄清 reranker 认证、证书信任相关的待办，防止候选功能停留在不可合并状态。  
   [PR #13879](https://github.com/zeroclaw-labs/zeroclaw/pull/13879)

4. **为大体量运行时变更安排专项回归**：重点覆盖重新登录、会话保持和子进程清理场景。  
   [PR #13884](https://github.com/zeroclaw-labs/zeroclaw/pull/13884)

**健康度结论：贡献活跃、问题到修复提案的响应积极，但当日交付闭环不足。下一步最有价值的不是继续增加 PR 数量，而是完成安全分诊、关键修复评审及合并验证。**

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*