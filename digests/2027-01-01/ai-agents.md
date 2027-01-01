# OpenClaw 生态日报 2027-01-01

> Issues: 62 | PRs: 68 | 覆盖项目: 13 个 | 生成时间: 2027-01-01 02:22 UTC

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
**日期：2027-01-01**  
**项目：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

> **数据口径**：基于所提供的过去 24 小时更新快照，明细覆盖 50/62 条 Issues、30/68 条 PR。PR 的 `CLOSED` 状态不等于已合并；评论正文未提供，评论数为 `undefined` 的 PR 不参与讨论热度排名。版本说明存在截断，以下明确区分已知事实与分析判断。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **62 条 Issue 更新、68 条 PR 更新和 3 个版本发布记录**，开发与问题分诊活动较活跃。Issue 中 42 条新开或活跃、20 条已关闭；PR 中 58 条待合并、10 条已合并或关闭，说明修复供给充足，但评审与验证仍有较大工作量。今日工作重点集中在**长会话与多智能体执行可靠性、跨端聊天状态一致性、移动端性能及认证问题**，而非单纯扩展功能。稳定性方面仍有一个标记为 P0 的迁移故障、一个 P1 的 macOS 认证回归，以及共享凭据删除风险，需要优先跟进；当前不能仅凭关闭数量判断修复已经交付。[项目动态](https://github.com/openclaw/openclaw/activity)

## 2. 版本发布

### v2026.12.25：最新列示版本，需留意 macOS 认证回归

- 发布说明标示该版本包含 **189 次提交、170 个 PR、77 位贡献者**；这些是版本范围统计，不是今日贡献量。
- 所给正文主要指向外部发布说明，缺少具体变更清单，**无法据此确认新增功能、破坏性变更或完整迁移要求**。
- 已有用户报告：macOS App 与 Gateway 均为该版本时，既有远程文件 `SecretRef` 连接测试成功，但内嵌 Dashboard 提示缺少 Gateway token。使用这一配置的用户应将 Dashboard 登录纳入升级验收，而不能只检查连接测试。

链接：[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.25) · [回归报告 #237998](https://github.com/openclaw/openclaw/issues/237998)

### v2026.11.36：仅面向 Gateway 的 extended-stable 分支

- 官方摘要将其定位为当前相当于 LTS 的 **extended-stable** 版本。
- 基于 2026 年 11 月末代码，纳入关键安全更新、可靠性与性能修复，以及新模型支持等内容。
- **部署注意**：其支持范围明确为 Gateway，不能据此假定桌面端、移动端也有对应的长期支持版本；具体兼容性仍需查看完整发布说明。

链接：[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.11.36)

### v2026.12.24：升级回滚与知识内容恢复能力增强

已提供的亮点包括：

- 升级失败后回滚可保留聊天，并恢复 `HEARTBEAT.md`。
- 知识页面所有者可比较保存的历史版本，并恢复较早的标题与正文。
- 上述变更有利于降低升级与内容编辑的恢复成本；但摘要不足以证明所有升级路径均已覆盖，也未提供明确的破坏性变更清单。

链接：[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24)

## 3. 项目进展

### 今日已关闭的重要 PR

以下条目只能确认 **PR 已关闭**，不能确认已合并或已进入发行版。

| PR | 目标与价值 | 状态解读 |
|---|---|---|
| [#238106：Control UI CSS 体积预算](https://github.com/openclaw/openclaw/pull/238106) | 处理 gzip CSS 超出固定上限 49 B、导致性能检查失败的问题 | PR 与关联 Issue 均关闭，实际合并情况待核实 |
| [#238118：全局聊天分叉归属](https://github.com/openclaw/openclaw/pull/238118) | 避免多个 Agent 都有 `global` 会话时，分叉了错误 Agent 的聊天 | 涉及多 Agent 操作正确性，PR 已关闭 |
| [#238073：后台命令工具报错提示](https://github.com/openclaw/openclaw/pull/238073) | 让 Agent 更清楚地获知检查运行中命令时使用了哪些错误字段 | 改善工具调用纠错体验，PR 已关闭 |
| [#238075：Linux profile 更新后的命令入口](https://github.com/openclaw/openclaw/pull/238075) | 处理更新成功后终端命令仍调用旧入口的问题；不覆盖关联的 macOS 场景 | P1，已关闭，不应直接视为已修复 |
| [#238044：配置契约测试复用](https://github.com/openclaw/openclaw/pull/238044) | 避免两组测试重复分析同一配置 schema | 测试效率改进，PR 已关闭 |

### 方案演进：长会话处理从单点开关转向组合修复

旧提案 [#237746](https://github.com/openclaw/openclaw/pull/237746) 已关闭，后续由两项开放 PR 推进：

- [#238127](https://github.com/openclaw/openclaw/pull/238127)：避免保存聊天的体积阈值在模型仍有空间时强制触发摘要。
- [#238131](https://github.com/openclaw/openclaw/pull/238131)：摘要后保留原始请求及未完成工作，依赖 #238127，并取代旧的 opt-in 提案。

**进展判断**：今日体现出持续的缺陷处理和方案细化，但缺少明确的合并清单、测试结果及发布归属，暂不能量化为多少项能力已交付。

## 4. 社区热点

可见 Issue 最高仅 **3 条评论**，点赞均为 **0**；更适合称为“相对关注点”，而非广泛社区共识。PR 评论数缺失，无法可靠排名。

| 议题 | 可见热度 | 背后诉求 |
|---|---:|---|
| [#237242：会话更新导致已完成轮次漏显](https://github.com/openclaw/openclaw/issues/237242) | 3 评论 | 用户需要聊天记录与实际执行结果一致，不能因短时间事件合并而漏掉回复 |
| [#237947：购物结账跨会话认证中断、金额陈旧](https://github.com/openclaw/openclaw/issues/237947) | 2 评论 | 真实交易流程需要跨会话依赖处理，以及购物车编辑后的金额重新核验；当前仍需补充信息 |
| [#237870：技能名称大小写行为不一致](https://github.com/openclaw/openclaw/issues/237870) | 2 评论 | CLI、Control UI 与 `skills_read` 应提供一致的名称解析规则 |

另有两项虽只有 1 条评论，但值得关注：

- **自动化应否独立于会话存续**：[#237922](https://github.com/openclaw/openclaw/issues/237922) 提议通过可选 `outliveConversation` 保持任务运行，涉及生命周期、权限与用户预期。
- **Agent 状态应一眼可见**：[#238012](https://github.com/openclaw/openclaw/issues/238012) 要求聊天、会话列表及各端一致显示“工作中、等待中、已完成”，反映出状态可解释性不足。

## 5. Bug 与稳定性

以下按现有优先级与潜在影响排序；“已有关联 PR”不代表修复已经合并。

| 严重度 | 问题与影响 | 修复状态 |
|---|---|---|
| **P0** | [#237881：Claude 迁移完全未导入](https://github.com/openclaw/openclaw/issues/237881)：Claude Code 与 Desktop 出现同名 MCP server 时，`--overwrite` 也无效 | 开放；标记已有关联开放 PR，但快照未给编号 |
| **P1 / 回归** | [#237998：macOS Dashboard 缺少 token](https://github.com/openclaw/openclaw/issues/237998)：影响 v2026.12.25 远程 SecretRef 场景 | 开放；需维护者审查、补充信息，未见明确 fix PR |
| **P2 / 数据与认证风险** | [#237999：单 Agent 登出删除共享密钥](https://github.com/openclaw/openclaw/issues/237999)：其他 Agent 也失去认证，提示却只涉及目标 Agent | 开放；已有关联 PR，待安全审查 |
| **P2 / 会话正确性** | [#237242：已完成轮次漏显](https://github.com/openclaw/openclaw/issues/237242)：会话变更在 100 ms 合并窗口内跟随输入托管通知时触发 | 开放；已有关联 PR |
| **P2 / 运维阻塞** | [#238120：macOS 上 Doctor 可无限等待](https://github.com/openclaw/openclaw/issues/238120)：历史备份目录位于受保护文件夹时触发 | 开放；等待维护者与产品决策，未见明确 fix PR |
| **P2 / 错误操作风险** | [#237281](https://github.com/openclaw/openclaw/issues/237281)、[#237276](https://github.com/openclaw/openclaw/issues/237276)、[#237274](https://github.com/openclaw/openclaw/issues/237274)、[#237270](https://github.com/openclaw/openclaw/issues/237270)：Doctor 修复提示丢失 profile 或容器上下文，可能修错配置 | 均开放，均标记已有关联 PR |
| **P2 / 文本保真** | [#238049：Android 将双连字符显示为长横线](https://github.com/openclaw/openclaw/issues/238049)：用户照屏幕输入命令可能改变参数含义 | 开放；已有关联 PR，待安全审查 |
| **P2 / 恢复体验** | [#238128：排队消息开始后错误提示消失](https://github.com/openclaw/openclaw/issues/238128) | 明确修复 PR [#238129](https://github.com/openclaw/openclaw/pull/238129) 开放 |
| **P2 / 移动端可用性** | [#238050：iOS toast 消失后局部控件无法点击](https://github.com/openclaw/openclaw/issues/238050)；[#238060：Android 交互预览需重开聊天](https://github.com/openclaw/openclaw/issues/238060) | 均开放，已有关联 PR |

### 同类问题值得集中处理

- **普通对象查表误读继承属性**：涉及 [会话 resetByChannel #238071](https://github.com/openclaw/openclaw/issues/238071)、[运行时标签 #238101](https://github.com/openclaw/openclaw/issues/238101)、[实时语音目录 #238005](https://github.com/openclaw/openclaw/issues/238005) 和 [DashScope 尺寸回退 #238108](https://github.com/openclaw/openclaw/issues/238108)。这些报告体现出相似的输入边界问题，但**不能仅凭摘要认定为原型污染漏洞**。
- **消息交付与追踪链路**：嵌套子 Agent 最终回复丢失 [#238007](https://github.com/openclaw/openclaw/issues/238007)、Cron 失败通知追踪断链 [#237974](https://github.com/openclaw/openclaw/issues/237974)、后台命令停止后的追踪缺失 [#237966](https://github.com/openclaw/openclaw/issues/237966) 已关闭，仍需核对解决方式与发行版本。

## 6. 功能请求与路线图信号

| 方向 | 证据 | 下一版本信号 |
|---|---|---|
| **后台任务与多智能体执行连续性** | [#238122](https://github.com/openclaw/openclaw/pull/238122) 修复自动化创建的聊天不能在后台命令结束后继续；[#238116](https://github.com/openclaw/openclaw/pull/238116) 处理 A2A 已回答但任务仍停留在工作中 | **较强**：已有具体 PR，但涉及会话状态与消息交付风险 |
| **长会话上下文可靠性** | [#238127](https://github.com/openclaw/openclaw/pull/238127)、[#238131](https://github.com/openclaw/openclaw/pull/238131) | **较强**：方案已拆分实现，但依赖关系和 XL 规模可能影响落地时间 |
| **移动端减少重复加载与重绘** | [#238027](https://github.com/openclaw/openclaw/pull/238027) 保留相册缩略图；[#238029](https://github.com/openclaw/openclaw/pull/238029) 缩小消息刷新范围；[#238015](https://github.com/openclaw/openclaw/pull/238015) 缓存长回复 | **较强**：已有多项小规模 PR，尚待评审与风险验证 |
| **更精确的模型用量归因** | [#238080](https://github.com/openclaw/openclaw/pull/238080) 按模型或 provider 比较发起者相关 token 用量 | **中等**：已有实现，但为 XL、等待作者处理 |
| **自动化脱离会话存续** | [#237922](https://github.com/openclaw/openclaw/issues/237922) | **待决策**：仍涉及产品与安全审查 |
| **按请求 Fast 推理与实际服务等级回执** | [#238064](https://github.com/openclaw/openclaw/issues/238064) | **早期需求**：未见对应实现 PR |
| **无需转写服务的端侧语音输入** | [#237987](https://github.com/openclaw/openclaw/issues/237987) | **早期需求**：涉及多平台能力与安全审查 |

插件生态另有一个兼容性信号：[PR #238130](https://github.com/openclaw/openclaw/pull/238130) 正同步“旧同步 Plugin SDK 调用移除已延期”的警告与注释。延期信息来自其摘要，具体承诺仍应以正式文档和合并结果为准。

## 7. 用户反馈摘要

> 未提供评论正文，本节依据 Issue 标题和描述提炼，不推断用户满意度或引用不存在的评论。

- **“连接成功”不等于“可以使用”**：macOS SecretRef 测试成功但 Dashboard 未授权，说明验证链路没有完整覆盖最终入口。[#237998](https://github.com/openclaw/openclaw/issues/237998)
- **委托式任务需要可靠地继续和收尾**：购物结账在跨会话认证依赖处停滞、编辑后金额陈旧，暴露出长流程状态交接的问题。[#237947](https://github.com/openclaw/openclaw/issues/237947)
- **用户需要知道 Agent 在等什么**：工作、等待、结束状态在不同位置不一致，会增加人工确认成本。[#238012](https://github.com/openclaw/openclaw/issues/238012)
- **运维命令的作用范围必须清晰**：用户以为只退出一个 Agent，却影响所有共享凭据使用者；类似风险也出现在丢失 profile 上下文的修复提示中。[#237999](https://github.com/openclaw/openclaw/issues/237999) · [#237281](https://github.com/openclaw/openclaw/issues/237281)
- **日常聊天性能与错误可读性直接影响信任**：长回复反复加载、图片重复下载、错误提示迅速消失，使用户难以确认内容是否完整、任务为何失败。[#238014](https://github.com/openclaw/openclaw/issues/238014) · [#238026](https://github.com/openclaw/openclaw/issues/238026) · [#238128](https://github.com/openclaw/openclaw/issues/238128)

当前材料以缺陷报告为主，缺少明确的正面反馈，**不能据此判断整体用户满意度下降**。

## 8. 待处理积压

快照中的条目主要创建于 12 月 31 日至 1 月 1 日，且没有维护者首次响应时间，**无法识别真正“长期未响应”的积压**。以下是应优先防止滞留的事项：

| 待办 | 建议维护者关注点 |
|---|---|
| [P0 迁移故障 #237881](https://github.com/openclaw/openclaw/issues/237881) | 明确关联修复 PR、复现覆盖范围，以及是否需要补丁发布 |
| [P1 macOS 回归 #237998](https://github.com/openclaw/openclaw/issues/237998) | 尽快补齐环境信息，判断是否影响最新版本升级建议 |
| [共享密钥删除 #237999](https://github.com/openclaw/openclaw/issues/237999) | 优先审查删除范围、确认提示及其他 Agent 的认证影响 |
| [Doctor 无限等待 #238120](https://github.com/openclaw/openclaw/issues/238120) | 明确受保护目录访问、超时及跳过策略，避免诊断工具自身阻塞 |
| [安全敏感 PR #238046](https://github.com/openclaw/openclaw/pull/238046) | 该 PR 大范围移除面向模型的来源与“非指令”表述，且标记安全边界风险；应独立审查其对不可信内容处理的影响 |
| [设备认证诊断 PR #237901](https://github.com/openclaw/openclaw/pull/237901) | 等待作者处理且带兼容性风险，需验证 token 轮换后的诊断覆盖 |
| [长会话依赖链 #238127](https://github.com/openclaw/openclaw/pull/238127) → [#238131](https://github.com/openclaw/openclaw/pull/238131) | 明确评审顺序，避免依赖阻塞或只落地部分行为变更 |

### 项目健康度结论

**活跃度较高、问题分诊较细，但交付确定性仍需观察。** 当前优势是多个可靠性问题已有具体修复提案，且工作覆盖客户端、Gateway、Agent 执行与测试基础设施；主要压力在于 **58 条待合并更新项中的评审验证工作，以及高优先级迁移、认证和状态一致性问题**。下一观察重点应是关键 PR 的实际合并、回归测试通过情况及补丁版本归属，而不是仅看关闭数量。[PR 队列](https://github.com/openclaw/openclaw/pulls) · [Issue 队列](https://github.com/openclaw/openclaw/issues)

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**观察日期：2027-01-01｜基于所提供的过去 24 小时快照，未独立核验仓库**

> **口径说明**：Issues、PR 数均为窗口内更新条目数，不等于新增量或净积压；`CLOSED` 不等于已合并，开放 PR 不等于已交付。社区规模仅以当日活动规模作代理，不代表用户量、贡献者总数或市场份额。NanoClaw、CoPaw 的项目名称与明细仓库路径存在差异，归属仍待核实。

## 1. 生态全景

个人 AI 助手开源生态的当日工作重心，已明显从“增加工具与模型接入”转向**任务能否持续执行、正确结束并可靠交付结果**。13 个观察项目中，9 个存在可见活动，合计 **136 条 Issue、183 条 PR 更新**；OpenClaw 与 Hermes Agent 占其中约 **82% 的 Issue、64% 的 PR 更新**，活动集中度较高。长上下文压缩、多智能体生命周期、权限边界和跨端状态一致性，是多个项目同时暴露的工程难点。与此同时，插件 SDK、共享执行框架和原生辅助进程正在演进，但大量工作仍处于待审阶段，**提交活跃度不能直接换算为稳定性或交付成熟度**。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当日健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | **62** | **68** | 列示 3 条版本记录；含最新版本、Gateway extended-stable，不能全部视为当日新增 | 活动覆盖最广、分诊较细；P0 迁移、认证回归及评审验证压力突出 |
| **Hermes Agent** | **50** | **50** | 1 个 Canary；不是稳定版 | 修复响应链路可见；语音控制、压缩语义与跨端稳定性承压 |
| **ZeroClaw** | 5 | **31** | 无；v0.9.2 准备中 | 安全与可靠性投入集中；跨模块依赖及发布前验证较重 |
| **NanoBot** | 6 | 9 | 无 | 桌面体验与协议兼容并进；策略继承、通知送达需优先修复 |
| **CoPaw** | 10 | 9 | 无 | 外部贡献活跃；宿主权限副作用、性能与大规模 WIP 需要重点审查 |
| **NanoClaw** | 1 | 9 | 无；镜像刷新不算新版本 | 消息与附件修复集中；含 3 条自动镜像刷新，人工研发强度不宜直接按总量比较 |
| **LobsterAI** | 1 | 4 | 无 | 聚焦恢复机制与底层工程；缺少合并结果和性能验证 |
| **PicoClaw** | 1 | 2 | 无 | 飞书附件问题已有修复提案；样本较小，尚无交付闭环 |
| **Moltis** | 0 | 1 | 无 | 单点架构整合推进；不足以判断长期维护趋势 |
| NullClaw | 0 | 0 | 无可见发布 | 单日无活动，不能据此判断停滞 |
| IronClaw | 0 | 0 | 无可见发布 | 同上 |
| TinyClaw | 0 | 0 | 无可见发布 | 同上 |
| ZeptoClaw | 0 | 0 | 无可见发布 | 同上 |

**解读**：OpenClaw、Hermes Agent、ZeroClaw 合计贡献约 **81% 的 PR 更新**，构成当日主要工程活动中心；其余项目更多表现为局部修复或单项架构推进。上述比例衡量的是工作流活动，不是代码产出或交付质量。

## 3. OpenClaw 在生态中的定位

### 核心定位：多端、多 Agent、自动化能力并行的平台型项目

从本次快照看，OpenClaw 的突出特征不是单一能力领先，而是**需要同时治理的产品与运行时边界最多**：Gateway、桌面与移动端、多 Agent 会话、后台命令、自动化、插件及模型用量归因均有相关工作。

| 比较维度 | OpenClaw 的相对特点 | 对照与限制 |
|---|---|---|
| **活动规模** | Issue、PR 更新量均居首 | PR 量约为 Hermes 的 1.36 倍、ZeroClaw 的 2.19 倍；不能据此推断用户规模同比例领先 |
| **工程覆盖面** | 同时处理客户端、Gateway、执行链路与测试基础设施 | Hermes 同样具有较宽产品面；PicoClaw、Moltis 当日工作则较集中 |
| **部署与维护路线** | 明确出现仅面向 Gateway 的 extended-stable 分支 | 是服务端分层维护信号，不代表全端 LTS，也不足以证明支持政策最成熟 |
| **恢复能力** | 已列示版本包含升级回滚保留聊天、知识内容版本恢复 | 比只关注成功路径更进一步，但覆盖范围仍需验证 |
| **多 Agent 与长会话** | 压缩触发条件、未完成工作保留、A2A 收尾与后台续跑均有具体提案 | 方案覆盖较细，但仍存在依赖与待审风险 |
| **复杂度成本** | 共享凭据、跨端认证、Agent 归属和状态一致性问题同时出现 | 平台广度带来更大的组合测试与权限治理负担 |

**定位判断**：OpenClaw 更接近“综合型个人助手平台”，优势是能力覆盖与维护议题的系统性；代价是跨端、跨会话、跨 Agent 的状态耦合更复杂。它适合作为综合能力与治理机制的参照，但不能仅凭活跃度认定其稳定性优于其他项目。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与工程含义 |
|---|---|---|
| **异步任务生命周期与结果交付** | OpenClaw、NanoBot、Hermes、NanoClaw、LobsterAI、CoPaw | 后台任务续跑、定时任务通知、离线审批、委派结果回收、断线后恢复；“创建成功”不能替代“结果送达” |
| **长上下文与摘要语义可靠性** | OpenClaw、Hermes、NanoClaw、ZeroClaw；NanoBot 涉及压缩失败退避 | 不仅减少 token，还要保留原始请求、最新撤销、未完成工作、执行结果及投递指令 |
| **权限与授权边界** | OpenClaw、NanoBot、Hermes、CoPaw、ZeroClaw | 共享凭据删除范围、分叉策略继承、关闭麦克风、宿主 ACL 副作用、MCP 工具变化后重新审批 |
| **跨端状态与可观测性** | OpenClaw、Hermes、NanoBot、CoPaw、ZeroClaw | 认证测试与实际入口一致、运行/等待/完成状态统一、配置真正生效、失败信息可操作 |
| **附件与多媒体完整性** | PicoClaw、NanoClaw、Hermes、CoPaw | 混合消息文件下载、同名附件保存、高清图片去重、交付物可访问、截图压缩 |
| **扩展接口与执行基础设施** | OpenClaw、Hermes、NanoClaw、Moltis、LobsterAI | SDK 迁移与兼容期、附件转文本钩子、共享 harness、调度工具收敛；扩展边界正在成为维护重点 |
| **成本与性能精细化** | OpenClaw、Hermes、CoPaw、LobsterAI | 模型用量归因、缓存有效性、避免重复查询与重绘、减少主线程阻塞和无关上下文 |

其中最值得强调的是：**摘要正确性、权限继承、消息送达已经相互关联，而不再是彼此独立的功能问题。**

## 5. 差异化定位分析

以下依据当日工作重心归纳，不替代项目完整定位。

| 项目 | 功能与潜在用户侧重 | 可见技术路线 |
|---|---|---|
| **OpenClaw** | 需要多端、多 Agent 与持续自动化的综合助手用户及运维者 | Gateway 与多客户端协同，强调会话、执行、恢复和插件治理 |
| **Hermes Agent** | 高频使用语音、桌面、CLI 与工具集成的交互型用户 | 语音会话、长上下文、MCP/ACP 集成及 Python 插件 SDK 并进 |
| **NanoBot** | 重视桌面易用性、本地模型兼容与消息入口的个人用户 | Windows/WebUI 打磨、会话策略、Chat Completions 兼容和渠道扩展 |
| **PicoClaw** | 在飞书等聊天渠道中提交文件任务的用户 | 当日聚焦渠道消息解析及附件落地；材料不足以评价其资源占用优势 |
| **NanoClaw** | 依赖 WhatsApp、Telegram、审批及多媒体工作流的用户 | 通道适配、重连一致性、附件保存与压缩钩子治理 |
| **LobsterAI** | 跨桌面、IM、定时与远程入口执行任务的用户 | DSH 工具统一、远程恢复、Rust sidecar 与 IPC 工程化 |
| **Moltis** | 关注执行基础设施复用的开发者与集成者 | 选择性接入 Moonkit harness，同时保留网关权限与录制职责 |
| **CoPaw** | 使用计划模式、委派 worker、Windows 或托管环境的用户 | 会话消息驱动执行、沙箱权限治理、存储性能与多提供商接入 |
| **ZeroClaw** | 重视授权控制、远程运维和编程会话的技术用户 | Shell/MCP 授权、daemon 配置、ACP 会话及发布验证流程 |

NullClaw、IronClaw、TinyClaw、ZeptoClaw 当日无活动，**不宜据此补推其架构或目标用户差异**。

## 6. 社区热度与成熟度

### 活跃度分层

- **高活动层：OpenClaw、Hermes Agent**  
  产品面较宽，快速迭代与质量巩固同时进行；主要挑战是关键修复能否经过回归并进入明确版本。

- **集中工程推进层：ZeroClaw**  
  PR 密度高，安全、配置和发布准备占比较突出，偏向发布前质量收敛，但仍有功能扩展并行。

- **中等活动层：NanoBot、CoPaw、NanoClaw**  
  NanoBot 偏桌面与兼容性完善；CoPaw 偏架构扩展与性能治理；NanoClaw 偏消息、附件可靠性修复。三者 PR 数相同，但工作构成不同，不应简单并列研发强度。

- **定点推进层：LobsterAI、PicoClaw、Moltis**  
  分别聚焦执行恢复与底层性能、渠道附件缺陷、共享执行框架。活动量较低，不等于技术价值较低。

- **单日静默层：其余四个项目**  
  只能描述观察窗口，不能判定维护衰退。

### 热度不等于成熟度

可见 Issue 的最高评论数仅为 **3 条**，展示条目的点赞均为 0，且 PR 评论数据普遍缺失。因此，当前更能比较的是**问题分布和工程投入**，而非社区共识或讨论影响力。

成熟度更应检查以下证据，而非按 PR 数排名：

1. 高影响问题是否有负责人、测试与明确发布归属；
2. 任务中断、重连、撤销、回滚等异常路径是否可验证；
3. SDK 与配置变化是否有兼容窗口；
4. 是否提供延迟、成本、送达率和恢复率的前后对比。

现有材料不足以形成可靠的成熟度总排名。

## 7. 值得关注的趋势信号

### ① 可靠性评价正从“模型回答正确”转向“整个任务链正确”

提醒执行却未送达、附件元数据可见却没有文件、实例 Running 但 UI 不可用，都是端到端断裂。

**开发参考**：把“接受—执行—产物落地—送达—确认”建成可追踪状态链，区分入队、发送与最终可用，避免过早标记成功。

### ② 长上下文压缩正在成为控制与安全问题

Hermes 的撤销指令与执行结果遗失、OpenClaw 的未完成工作保留、NanoClaw 的投递指令保留，表明摘要影响后续行为边界。

**开发参考**：将最新用户意图、撤销记录、权限约束和执行结果作为结构化状态维护，并建立跨压缩回归测试，不只评估摘要可读性。

### ③ 多智能体竞争的重点正在转向协调成本

CoPaw 报告的一次任务耗时 122.3 分钟、启动 30 个 worker，说明更多委派不必然意味着更高效率；其他项目也在处理子任务收尾和结果回收。

**开发参考**：同时衡量端到端延迟、重复工作、token 消耗、结果回收率与人工介入率，而不是把 worker 数量作为能力指标。

### ④ 权限必须随会话、工具变化和资源共享关系持续维护

会话分叉不能丢策略，工具定义变化后不能盲目沿用旧授权，共享凭据删除不能被包装成单 Agent 操作。

**开发参考**：显式建模权限作用域、资源归属和授权有效条件，并测试复制、重连、登出与销毁等生命周期边界。

### ⑤ 插件兼容性与可恢复性正在成为平台能力

SDK 迁移、同步接口移除延期、通用扩展钩子，以及回滚、历史恢复、删除保留窗口，反映用户开始要求长期可维护性，而非一次性演示效果。

**开发参考**：为扩展提供清晰契约和迁移期；为高风险操作提供可解释的影响范围与恢复入口。

---

## 决策结论

**本轮生态竞争的关键，不是“谁能启动更多 Agent”，而是“谁能在长会话、断线、撤销、授权变化和跨端切换后仍保持行为正确”。**

- **综合平台评估**：重点观察 OpenClaw 的跨端治理与发布维护机制，以及 Hermes 的语音、压缩和集成可靠性。
- **安全与运维评估**：关注 ZeroClaw 的授权边界修复、配置生效路径与发布前验证。
- **场景化选型**：围绕实际渠道、操作系统、附件类型和委派流程验证 NanoBot、NanoClaw、PicoClaw、CoPaw 等项目，避免仅按活跃度选型。
- **架构研究**：LobsterAI 的恢复与 sidecar、Moltis 的共享 harness 值得跟踪，但目前仍需合并、兼容性和性能证据支撑。

下一观察周期最有价值的指标，应是**高影响修复的发布落地、异常路径测试覆盖，以及可量化的性能与可靠性改善**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期：2027-01-01｜统计范围：所提供的过去 24 小时 GitHub 更新**

## 1. 今日速览

[NanoBot](https://github.com/HKUDS/nanobot) 过去 24 小时共有 **6 条 Issue、9 条 PR 更新**，其中 5 条 PR 待合并、4 条 PR 已关闭，未发布新版本，开发活动较为活跃。工作重点集中在 Windows 桌面体验、会话策略继承、工具调用兼容性和后台任务可靠性，同时继续扩展技能发现与消息渠道。值得优先关注的是，会话分叉可能丢失工具限制、持久化及日志策略，已有对应修复 PR，但尚未合并。整体呈现“功能扩展与稳定性修补并行”的状态；不过，当前数据仅将 4 条 PR 标为 `CLOSED`，**不能据此确认它们均已合并或进入可用版本**。

## 2. 项目进展

以下为今日已关闭的重要 PR。其描述反映了拟解决的问题，实际合入情况需进一步核实。

| 方向 | 已关闭 PR | 推进价值 |
|---|---|---|
| Windows 本地化 | [#7777 Windows 托盘跟随 WebUI 语言](https://github.com/HKUDS/nanobot/pull/7777) | 将菜单、网关状态、安装进度、通知与桌面提示纳入统一语言设置，并覆盖希伯来语 RTL 菜单，改善多语言体验。 |
| 桌面交互 | [#7774 将 Windows 窗口控制集成到 WebUI 工具栏](https://github.com/HKUDS/nanobot/pull/7774) | 调整最小化、最大化与关闭按钮的位置和点击行为，处理弹窗或菜单打开时的响应问题，覆盖 15 种语言标签。 |
| 升级可靠性 | [#7778 安全替换 Windows 启动器](https://github.com/HKUDS/nanobot/pull/7778) | 针对静默升级显示成功、实际仍保留旧启动器的问题，提出暂存新文件与限时重试替换机制。 |
| 跨平台执行防护 | [#7775 POSIX 下跳过 Windows 盘符与 UNC 匹配](https://github.com/HKUDS/nanobot/pull/7775) | 修正受限 `exec` 将 `date +%H:%M` 中的片段误判为 Windows 路径的问题，关联 systemd 等工作区外启动场景。 |

**进展判断：**本批关闭 PR 中，3 条集中于 Windows 桌面端，另 1 条处理跨平台命令防护误判，说明近期投入明显偏向客户端成熟度与部署可靠性。由于缺少合并标记且没有新版本发布，暂不宜将这些工作描述为“已向全部用户交付”。

## 3. 社区热点

### 会话策略继承是当前讨论最集中的问题
[#7773：`fork_session()` 丢失 Session.policy](https://github.com/HKUDS/nanobot/issues/7773) 有 **3 条评论**，为所给 Issue 中最多，并已有 [修复 PR #7780](https://github.com/HKUDS/nanobot/pull/7780)。诉求不仅是复制会话内容，还包括继承原会话的工具限制、持久化约束与内容日志设置，涉及隐私预期和权限边界。

### CLI 定时任务“执行了却收不到结果”
[#7787](https://github.com/HKUDS/nanobot/issues/7787) 有 **1 条评论**。报告者通过 CLI 创建提醒后，系统确认设置成功，却没有收到通知，排查网关日志才发现 `Unknown channel: cli`。这反映了个人助手场景中的关键需求：**任务完成必须能被用户感知，交付失败也应明确反馈。**

### Shell 规则匹配行为不符合配置预期
[#7782](https://github.com/HKUDS/nanobot/issues/7782) 有 **1 条评论**。报告指出命令先被转为小写，但正则模式未以忽略大小写方式匹配，导致含大写字母的允许或拒绝规则无法按预期工作。背后诉求是安全配置具有一致、可验证的语义。

**热度说明：**所给条目的 👍 均为 0，PR 评论数缺失，无法据此判断 PR 讨论热度；当前热点排序仅依据已知 Issue 评论数。

## 4. Bug 与稳定性

以下按潜在影响排序，属于日报研判，并非维护者正式严重性评级。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高** | [#7773 会话分叉丢失策略](https://github.com/HKUDS/nanobot/issues/7773)：可能清除禁用工具列表、恢复内容日志，并使临时会话消息被持久化，影响限制与隐私预期。 | 已有 [#7780](https://github.com/HKUDS/nanobot/pull/7780)，**待合并**。 |
| **高** | [#7782 ExecTool 大写正则不匹配](https://github.com/HKUDS/nanobot/issues/7782)：可能导致拒绝规则未命中，或允许规则意外拒绝命令；实际影响取决于配置。 | 本批数据未见对应 fix PR。 |
| **中高** | [#7776 严格 Chat Completions 端点拒绝工具结果](https://github.com/HKUDS/nanobot/pull/7776)：工具消息包含不符合目标 schema 的 `name` 字段，在相关端点上可导致每次工具调用返回 400。 | 修复 PR **待合并**，关联 [#7771](https://github.com/HKUDS/nanobot/issues/7771)。 |
| **中** | [#7787 CLI 定时任务结果丢失](https://github.com/HKUDS/nanobot/issues/7787)：任务按时执行，但无法向 `cli` 渠道交付结果，且用户侧缺少明确失败提示。 | 本批数据未见对应 fix PR。 |
| **中** | [#7781 空闲压缩失败后反复重试](https://github.com/HKUDS/nanobot/pull/7781)：模型不可用时约每分钟重试同一会话，每次最多发出三次请求并记录完整异常，增加无效请求和日志噪声。 | 退避修复 **待合并**，拟按 5、10、20、40 分钟等间隔延迟重试。 |
| **中** | [#7778 Windows 静默升级未替换启动器](https://github.com/HKUDS/nanobot/pull/7778)：可能出现升级成功提示与实际运行版本不一致。 | PR 已关闭，是否合并未确认。 |
| **中低** | [#7775 POSIX 命令被误判为 Windows 路径](https://github.com/HKUDS/nanobot/pull/7775)：导致正常命令被工作区限制拦截。 | PR 已关闭，是否合并未确认。 |

本批数据未出现明确的进程崩溃报告，主要风险集中在**策略一致性、任务结果交付和外部接口兼容性**。

## 5. 功能请求与路线图信号

| 需求 | 当前信号与近期判断 |
|---|---|
| **项目级、共享技能可发现性** | [PR #7785](https://github.com/HKUDS/nanobot/pull/7785) 已提出在 Apps → Skills 中新增 Project、Shared 分组，并纳入搜索和状态筛选。已有实现提案，是较明确的近期候选，但尚无合并或发布时间承诺。 |
| **SimpleX Chat 渠道** | [PR #7779](https://github.com/HKUDS/nanobot/pull/7779) 拟通过本地 WebSocket 连接 `simplex-chat` CLI，支持私聊与群组，无需电话号码或平台账户。显示项目仍在拓展消息入口，当前待评审合并。 |
| **本地模型截断后在同一 assistant turn 内续写** | [Issue #7786](https://github.com/HKUDS/nanobot/issues/7786) 希望避免关闭当前 assistant turn 后再续写。提案者引用研究支持该方式；本批数据没有项目侧验证或实现 PR，仍属方案讨论阶段。 |
| **移动端壁纸垂直对齐** | [Issue #7784](https://github.com/HKUDS/nanobot/issues/7784) 来自 Android 经 AI-Lamp 使用 WebUI 的场景，希望避免窄屏居中裁剪丢失主体。需求具体，但尚无对应 PR。 |
| **Linux 桌面客户端生态协作** | [Issue #7783](https://github.com/HKUDS/nanobot/issues/7783) 作者邀请项目借鉴或整合其 `nanobot-desktop` 客户端。这是社区共建信号，尚不能视为官方接纳计划。 |

**近期判断：**从是否已有开放 PR 看，技能目录增强和 SimpleX 渠道比纯 Issue 提案更接近交付；但会话策略、工具协议兼容性等修复具有更直接的稳定性价值，值得优先评审。

## 6. 用户反馈摘要

> 数据未提供评论正文，以下仅依据 Issue 描述提炼，不将其视为完整评论分析。

- **提醒的核心价值是可靠送达，而非仅成功创建。**[CLI 定时任务报告 #7787](https://github.com/HKUDS/nanobot/issues/7787) 中，用户需要翻查网关日志才能理解提醒为何没有出现，暴露出错误反馈与可观测性不足。
- **复制会话时，限制与隐私设置应保持一致。**[#7773](https://github.com/HKUDS/nanobot/issues/7773) 表明，会话分叉需要继承完整策略，而不仅是消息上下文。
- **WebUI 已被用于移动端和组合式客户端环境。**[#7784](https://github.com/HKUDS/nanobot/issues/7784) 的 Android、AI-Lamp 使用场景说明，布局与个性化设置需要覆盖窄屏使用条件。
- **社区存在主动贡献意愿。**[#7783](https://github.com/HKUDS/nanobot/issues/7783) 作者对项目及新桌面应用表达感谢，并主动分享 Linux 客户端；这是正向参与信号，但不能据单个案例推断整体满意度。

## 7. 待处理积压与维护建议

**当前样本不足以识别“长期未响应”条目。**所列 Issue 与 PR 均创建于 2026-12-31 至 2027-01-01，且没有完整维护者回复记录；零评论不等于长期无人处理。

建议重点跟踪以下队列：

1. **优先审查策略继承修复。**推动 [#7780](https://github.com/HKUDS/nanobot/pull/7780)，验证临时会话持久化、禁用工具继承和日志设置，避免只覆盖单一分叉路径。
2. **补齐尚无修复提案的关键缺陷。**关注 [#7782](https://github.com/HKUDS/nanobot/issues/7782) 的规则匹配语义与 [#7787](https://github.com/HKUDS/nanobot/issues/7787) 的 CLI 结果交付问题。
3. **推进兼容性与后台可靠性修复。**评审 [#7776](https://github.com/HKUDS/nanobot/pull/7776) 和 [#7781](https://github.com/HKUDS/nanobot/pull/7781)，降低工具调用失败和模型不可用期间的重复请求。
4. **明确已关闭工作的交付状态。**对 [#7777](https://github.com/HKUDS/nanobot/pull/7777)、[#7774](https://github.com/HKUDS/nanobot/pull/7774)、[#7778](https://github.com/HKUDS/nanobot/pull/7778)、[#7775](https://github.com/HKUDS/nanobot/pull/7775) 补充确认合并状态及目标版本，避免把关闭数量误当成交付数量。

**总体健康度结论：**项目短期开发活跃，社区能提供具体复现场景，且部分重要问题已形成修复 PR；主要待观察指标是高影响修复的合入速度、无声失败问题的处理，以及已关闭 PR 到正式版本之间的交付透明度。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2027-01-01｜观察窗口：过去 24 小时**  
项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> **数据口径**：本日报依据提供的统计及可见明细（30 条 Issue、20 条 PR）整理，非完整活动清单。PR 的 `CLOSED` 状态不等于已合并；评论正文、PR 审查结果及完整发布说明未提供，以下会区分“用户报告”“待合并方案”与“已关闭事项”。

## 1. 今日速览

过去 24 小时，项目分别有 **50 条 Issue 和 50 条 PR 更新**，并发布 **1 个 Canary 版本**，开发与问题反馈活动较活跃。Issue 中新开或活跃项为 45 条、关闭 5 条；PR 中待合并 37 条、已合并或关闭 13 条，但这些数字不能直接解释为净积压增量。今日工作重点集中在**语音会话控制、桌面端一致性、长上下文压缩与插件 SDK 迁移**，多项新报告已出现对应的待合并修复。整体呈现“修复响应积极、跨端稳定性仍需收敛”的状态，尤其应关注关闭语音后继续采集，以及压缩后丢失用户撤销指令的问题。  
相关：[语音关闭竞态](https://github.com/NousResearch/hermes-agent/issues/181206) · [压缩指令丢失](https://github.com/NousResearch/hermes-agent/issues/181216) · [SDK 迁移阻塞](https://github.com/NousResearch/hermes-agent/issues/181193)

## 2. 版本发布

### v1.1.2 Canary：`canary.20261231T064742Z-v1.1.2`

- **发布日期**：2026-12-31，落入本次日报观察窗口。
- **发布类型**：Canary 预览构建，不应视为新的稳定版。
- **可确认内容**：发布说明展示了 Hermes Desktop 下载表，包含 macOS Apple Silicon 的 DMG 下载入口。
- **更新内容与破坏性变更**：所提供发布说明已截断，无法核实具体修复、完整平台支持、配置变更或破坏性变更，不能认定为“无破坏性变更”。
- **迁移建议**：生产环境升级前应查阅完整说明，并在测试配置中验证语音停止、模型切换及长会话压缩；下文待合并 PR 不应被视为已包含在该构建中。

[查看 Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261231T064742Z-v1.1.2)

## 3. 项目进展

### 已关闭的重要 PR：有处理进展，但合并结果待核实

| PR | 提案涉及的推进方向 | 当前可确认状态 |
|---|---|---|
| [#181238：切换会话时保留固定的浏览器页面](https://github.com/NousResearch/hermes-agent/pull/181238) | 改善多会话操作时浏览器面板的连续性 | CLOSED，是否合并未知 |
| [#181237：更新六项桌面 E2E 测试](https://github.com/NousResearch/hermes-agent/pull/181237) | 使测试选择器与当前 UI 对齐，提升回归测试有效性 | CLOSED，不能据此认定测试已全部通过 |
| [#181235：保持 T3 编辑器 MCP 工具可搜索](https://github.com/NousResearch/hermes-agent/pull/181235) | 调整 ACP MCP 服务筛选及环境变量传递，缓解工具暴露与服务数量限制问题 | CLOSED，是否合并未知 |
| [#181230：调整 Grok 5 上下文元数据](https://github.com/NousResearch/hermes-agent/pull/181230) | 提议将上下文窗口元数据从 131,072 调整为 576,000，减少过早压缩 | CLOSED，是否进入主分支未知 |

另有两项 Issue 关闭：原生图像输入配置被模型元数据逻辑覆盖的 [#181179](https://github.com/NousResearch/hermes-agent/issues/181179)，以及详细模式开关位置的文档错误 [#181087](https://github.com/NousResearch/hermes-agent/issues/181087)。关闭原因未提供，因此只能确认问题已关闭，不能确认修复已发布。

**进展判断**：今日有明确的维护处理活动，覆盖桌面体验、集成兼容与测试维护；但缺少合并标记、CI 结果及发布关联，暂不足以量化已交付的功能增量。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **2 条**，所有展示条目的 👍 均为 0；PR 评论数为 `undefined`。因此，以下是**相对活跃议题**，而非高热度社区共识。

| 议题 | 互动 | 背后的诉求 |
|---|---:|---|
| [#181221：扩展 `/loop` 调度能力](https://github.com/NousResearch/hermes-agent/issues/181221) | 2 评论 | 用户希望周期任务理解正在进行的对话，支持宽限期、首次延迟、任务复用和手动触发，而非机械定时执行 |
| [#181188：Windows 桌面听写麦克风被拒绝](https://github.com/NousResearch/hermes-agent/issues/181188) | 2 评论 | 系统权限、MSIX 打包与蓝牙麦克风组合下，需要明确可操作的诊断信息 |
| [#181085：终端防护误拦普通文件名](https://github.com/NousResearch/hermes-agent/issues/181085) | 2 评论 | 安全规则需要区分真正的关机操作与包含 “Shutdown”等词的业务文件 |
| [#181054：回合结束时持久化报错](https://github.com/NousResearch/hermes-agent/issues/181054) | 2 评论 | 基础会话存储链路需要可靠，接口封装不应遗漏底层已实现的方法 |
| [#181179：强制原生图像输入未被遵守](https://github.com/NousResearch/hermes-agent/issues/181179) | 2 评论，已关闭 | 用户期望显式配置优先于模型目录中的能力元数据 |

## 5. Bug 与稳定性

以下按**潜在用户影响**排序，不替代项目原有优先级。表中“未见修复 PR”仅指所给明细未展示，不代表仓库中不存在。

| 关注程度 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：隐私与控制权** | [#181206](https://github.com/NousResearch/hermes-agent/issues/181206)：CLI 执行 `/voice off` 后，连续录音重启竞态可能再次打开麦克风，并转写、发送后续讲话。原标签 P3，但潜在影响值得优先处理 | 已有待合并 [#181231](https://github.com/NousResearch/hermes-agent/pull/181231) |
| **高：用户指令一致性** | [#181216](https://github.com/NousResearch/hermes-agent/issues/181216)：连续精简摘要保留最初要求，却丢失后续取消指令；报告明确这是交接信息缺陷，并非证明模型必然执行旧请求 | 未见修复 PR |
| **高：任务结果真实性** | [#181219](https://github.com/NousResearch/hermes-agent/issues/181219)：静态摘要回退可能丢失终端调用的成功/拒绝结论，使不同结果形成相同交接摘要 | 未见修复 PR |
| **较高：语音退出可靠性** | [#181204](https://github.com/NousResearch/hermes-agent/issues/181204)：口述 “stop” 未可靠结束会话，涉及移动端与 CLI 场景 | 待合并 [#181232](https://github.com/NousResearch/hermes-agent/pull/181232) 处理重复停止词；不能据此认定所有移动端情况均已覆盖 |
| **较高：认证可用性** | [#181223](https://github.com/NousResearch/hermes-agent/issues/181223)：MCP OAuth 客户端状态错配，刷新失败后反复注册并进入后台停用状态 | 未见修复 PR |
| **较高：会话持久化** | [#181054](https://github.com/NousResearch/hermes-agent/issues/181054)：回合收尾触发 `AttributeError: flush_token_counts` | 未见修复 PR；数据丢失范围尚不明确 |
| **较高：移动端连接** | [#181153](https://github.com/NousResearch/hermes-agent/issues/181153) 报告 WebSocket 握手导致登录循环；[#181151](https://github.com/NousResearch/hermes-agent/issues/181151) 报告认证后在 `model.options` 阶段断连 | 均未见明确对应修复 PR |
| **较高：委派任务** | [#181154](https://github.com/NousResearch/hermes-agent/issues/181154)：切换外部进程模型提供商后，子任务仍使用旧启动命令，重试持续失败 | 未见修复 PR |
| **中：浏览器操作正确性** | [#181139](https://github.com/NousResearch/hermes-agent/issues/181139)：HTTPS 页面上的 `confirm()` 被静默返回 `false`，智能体未获知弹窗 | 未见修复 PR |
| **中：交付物可访问性** | [#181059](https://github.com/NousResearch/hermes-agent/issues/181059)、[#181060](https://github.com/NousResearch/hermes-agent/issues/181060)：MEDIA 标签解析不一致，造成无效链接或 Artifacts 漏列文件 | 未见修复 PR |
| **中：长上下文成本与延迟** | [#181140](https://github.com/NousResearch/hermes-agent/issues/181140) 报告短时重复破坏提示词缓存；[#181213](https://github.com/NousResearch/hermes-agent/issues/181213) 报告压缩切点计算重复计价，可能出现二次复杂度 | 均未见修复 PR |

另需注意，[Windows 听写修复 PR #181234](https://github.com/NousResearch/hermes-agent/pull/181234) 主要改善系统阻止麦克风时的错误提示和诊断日志，**不是已解除底层权限限制的证明**。

## 6. 功能请求与路线图信号

以下为基于待合并 PR 的方向判断，不构成版本承诺。

- **`/loop` 从定时器走向可管理的任务工具**：需求 [#181221](https://github.com/NousResearch/hermes-agent/issues/181221) 已有对应 PR [#181222](https://github.com/NousResearch/hermes-agent/pull/181222)，涵盖活动宽限、延迟启动、再次调用、保存规格和立即执行，是较明确的短期候选。
- **插件生态向 Python SDK 迁移**：Crux 与 Newswire 已提交目录升级 PR [#181241](https://github.com/NousResearch/hermes-agent/pull/181241)、[#181239](https://github.com/NousResearch/hermes-agent/pull/181239)。但 safe-swap 作者报告终端 `task_id` 调度接口缺失，并提及 **2027-01-31 目录迁移截止日**，维护者应核实该期限及兼容安排：[需求 #181193](https://github.com/NousResearch/hermes-agent/issues/181193)。
- **移动应用自动化技能扩展**：待合并 [#181224](https://github.com/NousResearch/hermes-agent/pull/181224) 提议接入 BrowseAppsSource，使相关移动端自动化技能可通过 Skills Hub 搜索、检查与安装。
- **桌面通知更关注使用情境**：待合并 [#181236](https://github.com/NousResearch/hermes-agent/pull/181236) 增加仅在应用处于后台时播放完成提示音的选项。
- **中文与非 ASCII 内容体验改善**：[#181227](https://github.com/NousResearch/hermes-agent/pull/181227) 修正无空格汉字续写的建议评分；[#181220](https://github.com/NousResearch/hermes-agent/pull/181220) 保留工具结果中的非 ASCII 原文，减少转义造成的 token 开销。
- **长会话体验仍有需求缺口**：用户提出压缩后预热缓存 [#181095](https://github.com/NousResearch/hermes-agent/issues/181095)，以及摘要超过等待上限后持续展示状态 [#181225](https://github.com/NousResearch/hermes-agent/issues/181225)，可见明细中尚无对应 PR。

## 7. 用户反馈摘要

**未提供评论正文，以下仅从 Issue 描述提炼，不代表对评论内容或用户整体满意度的统计。**

- **免提场景最在意“能否真正停下来”**：停止词识别、自然语言结束通话、关闭后的录音竞态共同指向用户对麦克风控制权的需求，而不只是识别准确率。[停止词问题](https://github.com/NousResearch/hermes-agent/issues/181204) · [自然语言结束通话需求](https://github.com/NousResearch/hermes-agent/issues/181205)
- **桌面端与 CLI 状态应一致**：用户通过 CLI 添加 API Key 后，桌面设置仍显示未配置，增加了重复配置与误诊成本。[#181184](https://github.com/NousResearch/hermes-agent/issues/181184)
- **长任务需要透明反馈**：压缩后首次请求等待较久、后台摘要状态消失，会让用户难以区分“仍在处理”与“已经卡住”。[#181095](https://github.com/NousResearch/hermes-agent/issues/181095) · [#181225](https://github.com/NousResearch/hermes-agent/issues/181225)
- **办公与业务自动化要求安全规则减少误判**：包含 “Shutdown” 的 Excel 文件名遭拦截，体现了通用防护规则与真实业务词汇的冲突。[#181085](https://github.com/NousResearch/hermes-agent/issues/181085)
- **成功反馈也需要准确**：用户只导出 Markdown，却看到未请求的 PDF 被跳过提示；操作虽成功，界面仍可能制造不必要的不确定感。[#181168](https://github.com/NousResearch/hermes-agent/issues/181168)

## 8. 待处理积压

**当前数据无法识别“长期未响应”事项**：展示的 Issue 主要创建于 12 月 31 日至 1 月 1 日，且缺少维护者回复、负责人及完整历史。以下应视为优先跟踪队列，而非已证实的陈年积压。

| 建议优先级 | 待跟踪事项 | 维护建议 |
|---|---|---|
| 高 | [压缩遗失取消指令 #181216](https://github.com/NousResearch/hermes-agent/issues/181216)、[遗失调用结果 #181219](https://github.com/NousResearch/hermes-agent/issues/181219) | 联合验证摘要是否保留“最新用户意图”和“实际执行结果” |
| 高 | [语音关闭修复 #181231](https://github.com/NousResearch/hermes-agent/pull/181231)、[停止词修复 #181232](https://github.com/NousResearch/hermes-agent/pull/181232) | 优先审查并补充跨端回归，明确移动端覆盖范围 |
| 高 | [SDK 迁移阻塞 #181193](https://github.com/NousResearch/hermes-agent/issues/181193) | 核实迁移期限，明确公共接口补齐或兼容安排 |
| 中高 | [MCP OAuth #181223](https://github.com/NousResearch/hermes-agent/issues/181223)、[会话持久化 #181054](https://github.com/NousResearch/hermes-agent/issues/181054) | 明确影响范围、复现条件与负责人 |
| 中 | [默认安装位置导致压缩属性测试无法运行 #181162](https://github.com/NousResearch/hermes-agent/issues/181162) | 修复测试环境兼容问题，避免关键压缩逻辑缺少有效验证 |
| 中 | [桌面终端监听器残留 #181049](https://github.com/NousResearch/hermes-agent/issues/181049) | 跟踪长时间、多会话使用下的资源影响 |

### 健康度结论

**项目活跃度较高，问题到修复提案的响应链路可见，但稳定性压力集中在语音、压缩、认证及跨端状态同步。** 下一阶段最有价值的信号不是 PR 数量继续增加，而是关键修复完成合并、通过回归，并明确进入哪个发布版本。当前数据不足以判断长期积压趋势、平均响应时间或稳定版缺陷收敛速度。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2027-01-01**  
**统计口径：所提供的过去 24 小时 GitHub 更新数据，记录日期为 2026-12-31。**  
[项目仓库](https://github.com/sipeed/picoclaw)

## 1. 今日速览

过去 24 小时，PicoClaw 有 **1 条 Issue、2 条 PR 更新**，无 PR 合并或关闭，也无新版本发布，整体属于**低量活跃、以修复和维护为主**的状态。主要用户侧问题是飞书富文本消息中同时发送文字与文件时，附件未下载到本地，导致智能体能看到文件信息却无法读取内容（[Issue #3512](https://github.com/sipeed/picoclaw/issues/3512)）。该问题已有同一报告者提交的修复 PR，但仍待合并，尚不能视为已解决（[PR #3513](https://github.com/sipeed/picoclaw/pull/3513)）。另有一项代码检查工作流依赖升级待审；当前样本显示有问题到修复提案的响应，但不足以判断项目长期维护趋势（[PR #3514](https://github.com/sipeed/picoclaw/pull/3514)）。

## 2. 项目进展

**今日没有已合并或已关闭的重要 PR，进展主要停留在待审阶段。**

| 待合并事项 | 推进内容 | 当前判断 |
|---|---|---|
| [#3513：修复飞书富文本附件下载](https://github.com/sipeed/picoclaw/pull/3513) | 针对富文本消息顶层 `files` 数组被跳过的问题，补充文件下载处理 | 直接对应已报告的文件读取故障；仍需审查、验证与合并 |
| [#3514：golangci-lint-action 9 → 10](https://github.com/sipeed/picoclaw/pull/3514) | 升级 GitHub Actions 中的代码检查组件，由 Dependabot 提交 | 属于工程维护，不直接增加用户功能；所给数据未包含 CI 结果或兼容性验证信息 |

**整体推进程度：** 有明确修复提案，但尚无已落地变更；不应将待审 PR 计入已交付成果。

## 3. 社区热点

当前数据中没有明显的高讨论度话题：唯一 Issue 的评论数为 **0**，所有条目的 👍 均为 **0**；两条 PR 的评论数未提供，不能按零评论处理或据此排名。

- **最值得关注：飞书“文字＋文件”混合消息处理。**  
  [Issue #3512](https://github.com/sipeed/picoclaw/issues/3512) 与 [PR #3513](https://github.com/sipeed/picoclaw/pull/3513) 构成今日唯一直接关联用户体验的问题—修复链路。其背后诉求是：用户希望以自然的聊天方式同时提交说明和表格，智能体能够拿到真实文件，而不只是文件名与 key。
- **工程维护：代码检查 Action 大版本升级。**  
  [PR #3514](https://github.com/sipeed/picoclaw/pull/3514) 是自动化依赖维护信号，而非社区功能热点，需关注升级后的工作流兼容性。

## 4. Bug 与稳定性

### 中等影响：飞书富文本消息附件未下载
**[Issue #3512](https://github.com/sipeed/picoclaw/issues/3512)｜OPEN｜已有待合并修复：[PR #3513](https://github.com/sipeed/picoclaw/pull/3513)**

- **报告环境：** PicoClaw v0.3.1（`2cf030d`）、Linux amd64、飞书私聊。
- **触发场景：** 用户在同一条消息中发送文字与 Excel 工作簿。
- **故障表现：** 智能体收到的 JSON 包含文件名和 key，但本地没有可打开的文件；单独发送同一工作簿则正常。
- **已知处理缺口：** 根据 PR 摘要，原逻辑转发富文本 JSON、下载内嵌图片，但跳过顶层 `files` 数组。
- **严重程度判断：** 影响特定渠道下的核心文件读取流程，属于功能性阻断；当前材料未报告崩溃、数据丢失或安全影响，也无法确认是否为近期回归。
- **建议验证：** 合并前覆盖“文字＋单文件”“文字＋多文件”“图片与文件混合”及“仅文件”场景，确认修复不破坏原有附件流程。

## 5. 功能请求与路线图信号

- **未出现独立的新功能请求。** 今日用户侧需求集中在恢复飞书现有附件处理能力，而非扩展新功能（[Issue #3512](https://github.com/sipeed/picoclaw/issues/3512)）。
- **近期候选变更：飞书富文本附件修复。** 已有直接对应的实现 PR，具备进入后续版本的条件，但没有里程碑、合并或发布承诺，不能确认纳入下一版本（[PR #3513](https://github.com/sipeed/picoclaw/pull/3513)）。
- **维护方向信号：持续更新 CI 工具链。** Action 升级体现依赖维护活动，不宜解读为产品路线图变化（[PR #3514](https://github.com/sipeed/picoclaw/pull/3514)）。

## 6. 用户反馈摘要

**所给数据没有可供分析的 Issue 评论；以下仅提炼自问题正文，不代表广泛用户共识。**

- **实际场景：** 通过飞书私聊，将任务说明与 Excel 工作簿一起交给智能体处理（[Issue #3512](https://github.com/sipeed/picoclaw/issues/3512)）。
- **核心痛点：** 文件元数据可见，但文件内容不可用，形成“看似收到附件、实际无法处理”的体验断层（[Issue #3512](https://github.com/sipeed/picoclaw/issues/3512)）。
- **行为差异：** 同一工作簿单独发送可以正常工作，说明问题与消息组织形式有关；这也是定位和回归测试的重要线索，而非全面不可用（[Issue #3512](https://github.com/sipeed/picoclaw/issues/3512)）。
- **贡献行为：** 报告者 MinheZ 同日提交修复 PR，体现了用户参与修复的积极信号；但尚无修复后满意度或验证反馈（[PR #3513](https://github.com/sipeed/picoclaw/pull/3513)）。

## 7. 待处理积压

**无法识别长期积压：** 所给 Issue 和 PR 均为 2026-12-31 新建，缺少历史条目、审查记录与完整互动数据，不能认定存在长期未响应事项。

| 关注优先级 | 待处理事项 | 建议 |
|---|---|---|
| 优先 | [PR #3513](https://github.com/sipeed/picoclaw/pull/3513) / [Issue #3512](https://github.com/sipeed/picoclaw/issues/3512) | 优先审查用户可感知的附件故障，完成混合消息回归验证，并明确修复状态 |
| 常规 | [PR #3514](https://github.com/sipeed/picoclaw/pull/3514) | 检查大版本升级说明及 CI 执行结果，再决定合并 |

**健康度结论：** 今日可见“用户报告—提交修复”的正向协作链路，但尚未形成“审查—合并—发布”的完整闭环。近期最重要的观察点，是飞书附件修复能否通过验证并落地；现有数据不足以评价长期响应效率或积压水平。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2027-01-01｜统计范围：所提供的过去 24 小时 GitHub 更新**

> **数据说明**：项目名称指向 `qwibitai/nanoclaw`，但明细中的条目链接均指向 `nanocoai/nanoclaw`，下文按明细生成链接，仓库归属有待核实。PR 评论数均为 `undefined`，不能视为零；唯一已关闭 PR 未提供合并标记，不能认定已合并。本日报仅基于提供的数据。

## 1. 今日速览

过去 24 小时共有 **1 条 Issue、9 条 PR 更新**，其中 8 条 PR 待合并、1 条已关闭，无新版本发布。按主题看，9 条 PR 包括 **6 条缺陷修复和 3 条自动化镜像刷新**，开发重点集中在消息通道、附件完整性和 Agent 运行可靠性，属于修复驱动的活跃窗口。WhatsApp 相关修复占 3 条，涉及高清图片去重、离线审批恢复及消息投递状态，说明异步消息链路是当前主要治理方向。整体提交活跃度尚可，但尚无可确认的合并成果，不能将待审修复视为已交付能力。详见 [PR 列表](https://github.com/nanocoai/nanoclaw/pulls)。

## 2. 项目进展

### 已关闭：通道初始化超时保护

[PR #4814](https://github.com/nanocoai/nanoclaw/pull/4814) 提议通过 `NANOCLAW_CHANNEL_SETUP_TIMEOUT_MS` 限制启动阶段适配器 `setup()` 的等待时间，避免单个不可用的通道守护进程导致宿主启动无限挂起。

- **推进价值**：若落地，可限制单个通道故障的影响范围，改善启动可靠性。
- **当前状态**：已关闭，但未提供是否合并、关闭原因或替代方案。
- **交付判断**：今日**没有可确认已合并的重要 PR**，该修复是否进入主线需进一步核实。

### 待审工作集中在可靠性

当前仍开放的 5 条修复 PR，覆盖消息投递、附件保存和上下文压缩；另有 3 条机器人镜像刷新 PR。它们构成了较集中的修复队列，但不能据此认定项目已经完成相应改进。参见 [#4815](https://github.com/nanocoai/nanoclaw/pull/4815)、[#4812](https://github.com/nanocoai/nanoclaw/pull/4812)、[#4811](https://github.com/nanocoai/nanoclaw/pull/4811)、[#4808](https://github.com/nanocoai/nanoclaw/pull/4808)、[#4807](https://github.com/nanocoai/nanoclaw/pull/4807)。

## 3. 社区热点

**现有数据不足以按评论量或反应量评选“最热讨论”。** 唯一 Issue 为 0 评论、0 👍；所有 PR 的评论数缺失，👍 均为 0。以下按主题集中度和潜在影响列出关注点，而非互动热度排名。

| 关注主题 | 相关条目 | 背后诉求 |
|---|---|---|
| 附件转文本扩展接口 | [Issue #4809](https://github.com/nanocoai/nanoclaw/issues/4809) | 语音以文件路径进入 Agent，技能缺少追加识别文本的钩子，扩展能力目前需要修改核心代码。 |
| WhatsApp 离线与重连一致性 | [PR #4812](https://github.com/nanocoai/nanoclaw/pull/4812)、[PR #4811](https://github.com/nanocoai/nanoclaw/pull/4811) | 用户需要“消息真正送达、审批可以回复”，而非仅在队列或内部状态上显示成功。 |
| 图片与附件完整性 | [PR #4815](https://github.com/nanocoai/nanoclaw/pull/4815)、[PR #4807](https://github.com/nanocoai/nanoclaw/pull/4807) | 多媒体消息应保留完整文件，并避免重复说明文字或重复输入干扰 Agent。 |

## 4. Bug 与稳定性

以下优先级为**基于摘要的影响评估**，并非维护者正式定级；当前没有足够信息判断发生频率或受影响用户规模。

| 优先级 | 问题与影响 | Fix PR / 状态 |
|---|---|---|
| **高** | **启动无限等待**：适配器初始化缺少超时，依赖未运行时可能阻塞宿主启动。 | [#4814](https://github.com/nanocoai/nanoclaw/pull/4814)，已关闭，合并状态未知 |
| **高** | **不可恢复连接下仍入队文本**：注销、重连失败或关闭后，消息可能被记为已投递，但实际没有后续发送路径。 | [#4811](https://github.com/nanocoai/nanoclaw/pull/4811)，待合并 |
| **高** | **同名附件保存冲突**：同一消息内附件名称重复时，后续写入可能失败，导致文件未完整保留；Telegram 相册是明确场景。 | [#4807](https://github.com/nanocoai/nanoclaw/pull/4807)，待合并 |
| **中高** | **离线审批无法正确应答**：审批卡重连后发出却未注册，回复可能无人处理或关联到先前问题。 | [#4812](https://github.com/nanocoai/nanoclaw/pull/4812)，待合并 |
| **中高** | **PreCompact 钩子执行失败**：独立进程未注册 mailbox，报错 `No agent mailbox registered`，影响压缩摘要保留投递指令。 | [#4808](https://github.com/nanocoai/nanoclaw/pull/4808)，待合并 |
| **中** | **WhatsApp 高清图片重复输入**：一张高清图片对应两条不同 ID 的消息，适配器可能重复处理图片及说明文字。 | [#4815](https://github.com/nanocoai/nanoclaw/pull/4815)，待合并 |

上述问题均已有修复提案，但**不能据此认定主线或已发布版本已修复**。

## 5. 功能请求与路线图信号

### 附件转文本钩子：让语音处理成为可插拔技能

[Issue #4809](https://github.com/nanocoai/nanoclaw/issues/4809) 请求提供通用钩子，允许技能为附件补充文本，首个应用场景是语音转写。

- **明确痛点**：Agent 收到的是语音文件路径；技能要提供文字内容，目前需要修改核心代码。
- **架构信号**：诉求不只是增加语音识别，而是提供“附件 → 文本”的扩展接口，减少技能与核心代码的耦合。
- **成熟度判断**：仍标记为 `triage/unresolved`，本批数据中没有对应实现 PR，尚不能判断会进入下一版本。

### 近期候选更偏向稳定性修复

从已有实现提案看，WhatsApp 消息处理、附件保存和 PreCompact 修复比新接口更接近可审查交付状态，但缺少评审、测试和里程碑信息，不能确认发布安排。参见 [#4812](https://github.com/nanocoai/nanoclaw/pull/4812)、[#4807](https://github.com/nanocoai/nanoclaw/pull/4807)、[#4808](https://github.com/nanocoai/nanoclaw/pull/4808)。

镜像方面，[#4810](https://github.com/nanocoai/nanoclaw/pull/4810)、[#4813](https://github.com/nanocoai/nanoclaw/pull/4813)、[#4816](https://github.com/nanocoai/nanoclaw/pull/4816) 均为 `v2026.11.0` 的加固镜像刷新提案。它们不是新版本发布，也没有足够信息据此推断具体漏洞修复内容。

## 6. 用户反馈摘要

**未提供 Issues 评论正文，无法从评论中提炼用户满意度或社区共识。** 以下仅归纳 Issue 正文和 PR 作者描述反映的使用痛点：

- **扩展开发成本偏高**：语音转写需要侵入式修改核心，缺乏稳定扩展点。来源：[Issue #4809](https://github.com/nanocoai/nanoclaw/issues/4809)。
- **离线使用体验不可靠**：消息入队不等于最终送达，审批卡到达也不等于能正确处理回复。来源：[#4811](https://github.com/nanocoai/nanoclaw/pull/4811)、[#4812](https://github.com/nanocoai/nanoclaw/pull/4812)。
- **多媒体场景存在边界缺陷**：高清图片可能重复进入上下文，相册中的同名附件可能无法全部保存。来源：[#4815](https://github.com/nanocoai/nanoclaw/pull/4815)、[#4807](https://github.com/nanocoai/nanoclaw/pull/4807)。

暂无可核实的正向满意反馈，也不宜把缺陷提案直接等同于广泛用户不满。

## 7. 待处理积压与维护提醒

本批条目均创建于 2026-12-31 至 2027-01-01，**没有证据识别“长期未响应”积压**。短期建议关注：

1. **核实关闭结果**：确认 [#4814](https://github.com/nanocoai/nanoclaw/pull/4814) 是否合并；若未落地，启动阻塞问题是否另有跟踪。
2. **优先审查消息与附件完整性修复**：重点验证 [#4811](https://github.com/nanocoai/nanoclaw/pull/4811)、[#4812](https://github.com/nanocoai/nanoclaw/pull/4812)、[#4807](https://github.com/nanocoai/nanoclaw/pull/4807)，覆盖注销、重连失败、离线审批和同名附件场景。
3. **梳理镜像刷新队列**：检查 [#4810](https://github.com/nanocoai/nanoclaw/pull/4810)、[#4813](https://github.com/nanocoai/nanoclaw/pull/4813)、[#4816](https://github.com/nanocoai/nanoclaw/pull/4816) 的替代关系，减少重复评审和过期提案。
4. **完成扩展接口分诊**：为 [Issue #4809](https://github.com/nanocoai/nanoclaw/issues/4809) 明确接口边界及验收标准，再决定是否进入实现阶段。

**健康度结论**：当前呈现“修复提案集中、自动维护持续”的积极信号；主要不确定性在于合并交付情况和评审反馈不可见。后续应重点观察这些可靠性修复能否进入主线，以及是否补齐相应回归测试。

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
**报告日期：2027-01-01**  
**统计范围：所提供的过去 24 小时 GitHub 更新数据（条目更新日期均为 2026-12-31）**

> 数据说明：本日报基于所提供的 Issue、PR 标题及截断摘要。PR 标记为 `CLOSED` 不等于已合并；评论数为 `undefined` 表示数据缺失，不按零评论处理。

## 1. 今日速览

过去 24 小时，LobsterAI 有 **1 条 Issue、4 条 PR 更新**，其中 2 条 PR 待合并、2 条已关闭，无新版本发布，整体属于**有明确工程推进、社区讨论规模较小**的一天。开发重点集中在 DSH 输入恢复与调度工具统一、远程会话恢复，以及 Rust sidecar 和主线程性能治理，方向偏向可靠性与底层工程质量。两条已关闭 PR 涉及多入口输入恢复和调度工具收敛，但数据不足以确认是否已进入主分支。社区新增了对 A2A 远端 Agent 支持的询问，体现出跨 Agent 协作诉求，但目前没有明确的实现或排期证据。  
**相关链接：**[输入恢复 #3642](https://github.com/netease-youdao/LobsterAI/pull/3642) · [调度统一 #3643](https://github.com/netease-youdao/LobsterAI/pull/3643) · [A2A 需求 #3644](https://github.com/netease-youdao/LobsterAI/issues/3644)

## 2. 项目进展

### 已关闭的重要 PR

| PR | 状态 | 主要推进内容 | 影响与确认边界 |
|---|---|---|---|
| [#3643：统一调度工具并优化会话、面板视图](https://github.com/netease-youdao/LobsterAI/pull/3643) | CLOSED，合并状态未确认 | 移除旧 `lobster_schedule` 的注册与路由，统一使用 DSH `schedule_*` 工具；标题同时涉及会话与面板体验优化 | 有助于减少重复工具路径和维护复杂度。若最终落地，依赖旧工具名称的调用链值得重点回归；不能据此认定已发布破坏性变更 |
| [#3642：恢复多入口返回输入](https://github.com/netease-youdao/LobsterAI/pull/3642) | CLOSED，合并状态未确认 | 涉及桌面、IM、定时任务和远程运行的返回输入恢复，以及 DSH 子进程停止后的恢复处理 | 目标是提高多入口任务衔接与会话恢复的一致性；摘要明确涉及运行中及冷会话的输入确认、刷新处理 |

### 正在推进

- **Rust sidecar 与性能治理：**[#3645](https://github.com/netease-youdao/LobsterAI/pull/3645) 新增四个 crate 的 Rust workspace，引入强化 IPC 协议与分帧二进制载荷传输，摘要注明支持最高 **16 MiB** 二进制载荷；标题还包括性能基线和主线程停顿修复。当前仍为 OPEN，实际性能收益和稳定性效果尚无验证数据。
- **远程会话自恢复：**[#3641](https://github.com/netease-youdao/LobsterAI/pull/3641) 针对孤立运行无法结束、陈旧所有权证明需要重新签名等问题提出修复，仍待合并。

**整体判断：**本日推进以“修复执行链路、统一工具入口、改善底层运行机制”为主，工程覆盖面较广；但不能将关闭或待合并的 PR 等同于已交付给用户的能力。

## 3. 社区热点

### A2A 远端 Agent 支持成为唯一可确认的用户讨论点
**[#3644：会支持 A2A 远端 agent 吗](https://github.com/netease-youdao/LobsterAI/issues/3644)**  
作者：sailer132｜状态：OPEN｜评论：**1**｜👍：**0**

这是本批数据中唯一提供了明确评论数的 Issue。标题反映出用户对接入远端 Agent、扩展协作边界的兴趣，但没有正文和评论内容，无法进一步判断其具体协议要求、部署环境或业务场景。

### 工程关注点集中在远程运行与恢复能力
**相关 PR：**[#3641](https://github.com/netease-youdao/LobsterAI/pull/3641)、[#3642](https://github.com/netease-youdao/LobsterAI/pull/3642)、[#3645](https://github.com/netease-youdao/LobsterAI/pull/3645)

这些 PR 在技术主题上形成集中投入，但所有 PR 评论数均缺失、👍 均为 0，**不能据此评定哪个 PR 讨论最热或社区共识最强**。

## 4. Bug 与稳定性

以下优先级依据摘要描述的影响评估，并非项目官方严重性分级；所给 Issue 中没有新增独立 Bug 报告，问题主要来自修复 PR。

| 建议优先级 | 问题与潜在影响 | 修复状态 |
|---|---|---|
| **高** | **远程运行可能长期无法收敛。** 模型网关通道断开后，运行可能停留在 `reconciling`；摘要指出现有恢复依赖事件，缺少定时兜底。同时涉及陈旧所有权证明问题 | 已有 [fix PR #3641](https://github.com/netease-youdao/LobsterAI/pull/3641)，OPEN；摘要提到 5 分钟 watchdog 扫描方案 |
| **中高** | **多入口返回输入与子进程停止恢复问题。** 可能影响桌面、IM、定时任务和远程任务的后续执行衔接；未提供影响频率或完整复现信息 | 已有 [fix PR #3642](https://github.com/netease-youdao/LobsterAI/pull/3642)，CLOSED，是否合并未知 |
| **中** | **主线程停顿。** 可能影响交互流畅度，但没有停顿时长、触发条件或基准对比 | [PR #3645](https://github.com/netease-youdao/LobsterAI/pull/3645) 标题包含相关修复，OPEN |

**稳定性观察：**当前暴露出的重点是“任务能否恢复和结束”，而非已确认的崩溃或数据丢失事件。建议优先验证断线、冷会话恢复和子进程停止等异常路径。  
**参考：**[#3641](https://github.com/netease-youdao/LobsterAI/pull/3641) · [#3642](https://github.com/netease-youdao/LobsterAI/pull/3642)

## 5. 功能请求与路线图信号

- **明确用户需求：A2A 远端 Agent 支持。** [Issue #3644](https://github.com/netease-youdao/LobsterAI/issues/3644) 目前仅能确认用户在询问该能力，没有对应实现 PR 或维护者承诺，不能判断会进入下一版本。
- **近期开发方向：远程执行可靠性。** [#3641](https://github.com/netease-youdao/LobsterAI/pull/3641) 和 [#3642](https://github.com/netease-youdao/LobsterAI/pull/3642) 表明远程与多入口任务恢复正在获得投入；这不等同于已推进 A2A 协议支持。
- **候选工程变更：工具统一与原生辅助进程。** [#3643](https://github.com/netease-youdao/LobsterAI/pull/3643) 和 [#3645](https://github.com/netease-youdao/LobsterAI/pull/3645) 已有具体代码提案，但进入下一版本仍取决于合并、测试与发布安排。

## 6. 用户反馈摘要

**可确认的反馈只有一项：用户希望了解是否会支持 A2A 远端 Agent。** 这提供了跨 Agent 连接需求的信号，但尚不足以证明需求的普遍程度。  
**来源：**[Issue #3644](https://github.com/netease-youdao/LobsterAI/issues/3644)

该 Issue 虽有 1 条评论，但未提供评论正文，因此**无法提炼评论中的真实痛点、具体使用场景、满意或不满意之处，也无法判断维护者是否已回应**。修复 PR 所描述的问题不应直接替代用户反馈。

## 7. 待处理积压

**当前数据无法识别长期未响应的积压。** 所列条目均于 2026-12-31 创建并更新，不宜标记为长期滞留。建议维护者关注以下近期待办：

| 待办 | 建议关注点 |
|---|---|
| [#3641：远程运行恢复](https://github.com/netease-youdao/LobsterAI/pull/3641) | 优先审查不可恢复会话问题，并验证超时兜底与所有权证明更新的边界行为 |
| [#3645：Rust sidecar 与主线程修复](https://github.com/netease-youdao/LobsterAI/pull/3645) | 改动跨越多个 crate 与 IPC 边界，宜重点检查协议兼容性、异常处理及性能基线 |
| [#3644：A2A 支持询问](https://github.com/netease-youdao/LobsterAI/issues/3644) | 确认现有评论是否已解答；如未解答，可澄清支持范围并收集具体需求 |
| [#3642](https://github.com/netease-youdao/LobsterAI/pull/3642)、[#3643](https://github.com/netease-youdao/LobsterAI/pull/3643) 的关闭结果 | 核实是已合并、被替代还是放弃，避免将关闭状态误计为交付成果 |

**项目健康度结论：**工程活动持续，可靠性治理方向明确；但本日开发主要集中于少数贡献者，且缺少合并结果、测试结果与完整讨论数据。目前适合评价为“有实质推进”，尚不足以确认稳定性已显著改善或社区需求已形成广泛共识。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期：2027-01-01**  
**统计范围：所提供的过去 24 小时 GitHub 更新数据**  
**项目：[moltis-org/moltis](https://github.com/moltis-org/moltis)**

## 1. 今日速览

过去 24 小时，Moltis 有 **1 条 PR 更新、0 条 Issue 更新、0 个新版本发布**，可见开发活跃度较低，工作集中于代理执行架构整合。今日唯一更新为待合并的 [PR #1434](https://github.com/moltis-org/moltis/pull/1434)，拟让符合条件的 Moltis 轮次通过共享 Moonkit harness 执行，同时由网关保留鉴权提供商客户端、权限与录制职责。今日没有 PR 合并或关闭，因此该变化仍属于提案与开发阶段，不能视为已交付功能。当前数据没有新增故障信号，但仅凭单日低活动量，无法判断项目长期健康度或稳定性趋势。

## 2. 项目进展

### 共享 Moonkit 执行框架接入：已提出，尚未合并

[PR #1434 — feat(agents): run eligible Moltis turns through the shared Moonkit harness](https://github.com/moltis-org/moltis/pull/1434)  
**作者：** penso ｜ **状态：** OPEN ｜ **创建及更新：** 2027-01-01

根据提供的 PR 摘要，拟议变化包括：

- 使用 [Moonkit PR #18](https://github.com/moonframehq/moonkit/pull/18) 提供的模型契约、目录及设置辅助能力。
- 通过 `moltis-gateway/moonkit-runner` 选择启用共享 runner。
- 网关继续负责已鉴权的提供商客户端、权限与录制。
- 摘要提及对不受支持轮次的处理，但原文被截断，具体回退行为尚无法确认。

**进展评估：** 这是执行基础设施复用与职责划分方面的架构信号，潜在价值在于减少重复实现、统一模型接入逻辑。不过，今日没有合并或关闭的重要 PR，尚无可确认的已落地功能增量。

## 3. 社区热点

### 唯一可见活动：Moonkit 集成 PR

[PR #1434](https://github.com/moltis-org/moltis/pull/1434) 是今日唯一更新条目，👍 为 **0**，评论数为 **未知**（源数据为 `undefined`，不能按 0 条处理）。

从提案内容看，其工程诉求是：在共享执行能力的同时，保留 Moltis 网关自身的权限与提供商接入边界。但没有可用评论内容，**无法判断社区支持程度、争议点或实际讨论热度**；该条目只能视为今日活动焦点，而非已证实的热门讨论。

## 4. Bug 与稳定性

今日提供的数据中，**没有新增或更新的 Bug、崩溃、回归问题，也没有明确的修复 PR**。这表示观察窗口内未出现相关报告，不代表项目不存在已知缺陷。

[PR #1434](https://github.com/moltis-org/moltis/pull/1434) 涉及执行路径调整，建议评审重点关注：

- 新旧执行路径的行为一致性及不支持场景的回退处理；
- 鉴权客户端、权限检查与录制职责是否完整保留；
- 选择启用共享 runner 后的兼容性和测试覆盖。

以上属于**建议验证的风险点**，并非已报告故障。

## 5. 功能请求与路线图信号

今日没有可见的用户功能请求。现有路线图信号来自开发侧的 [PR #1434](https://github.com/moltis-org/moltis/pull/1434)：

| 方向 | 已知依据 | 下一版本判断 |
|---|---|---|
| 共享代理执行能力 | 拟接入 Moonkit harness，处理符合条件的轮次 | 已进入 PR 阶段，但是否合入及发布时间未知 |
| 复用模型接入基础能力 | 拟使用 Moonkit 的模型契约、目录与设置辅助能力 | 与同一 PR 的推进相关，尚不能认定为发布承诺 |
| 选择性启用新 runner | 摘要明确提供 `moltis-gateway/moonkit-runner` 启用入口 | 显示渐进接入意图，具体默认行为仍需完整 PR 确认 |

该提案引用了 [Moonkit PR #18](https://github.com/moonframehq/moonkit/pull/18)，但提供的数据未包含其状态，跨仓库依赖的就绪情况尚待核实。

## 6. 用户反馈摘要

今日没有 Issue 更新，也没有提供 Issue 或 PR 评论正文，因此**无法提炼真实用户痛点、使用场景或满意度反馈**。不能将开发者提出的架构整合目标直接视为用户需求或社区共识。

后续可关注 [PR #1434 的讨论](https://github.com/moltis-org/moltis/pull/1434)，观察是否出现关于兼容性、权限行为或配置体验的具体反馈。

## 7. 待处理积压

当前数据不足以识别长期未响应的重要 Issue 或 PR。[PR #1434](https://github.com/moltis-org/moltis/pull/1434) 当日创建、当日更新，**不属于长期积压**。

维护者近期可优先跟进该 PR 的评审、测试及关联 [Moonkit PR #18](https://github.com/moonframehq/moonkit/pull/18) 的就绪情况。若要评估积压健康度，还需补充全量未关闭条目的创建时间、最后响应时间及评审状态。

---

**健康度结论：** 今日呈现“低活动量、单点架构推进”的状态：有明确开发动作，但尚无合并或发布成果，也缺乏足够的社区反馈与稳定性数据。后续关键观察点是 [PR #1434](https://github.com/moltis-org/moltis/pull/1434) 能否完成评审、验证兼容性并落地。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2027-01-01｜统计范围：所提供的过去 24 小时数据**

> **数据说明：**项目名称按请求使用 CoPaw；本批条目的仓库路径均为 `agentscope-ai/QwenPaw`，下文链接据此生成。分析仅依据所提供的标题、摘要及统计信息，未核验完整讨论与代码。部分条目更新时间为 2026-12-31，按所给统计窗口纳入。

## 1. 今日速览

今日共记录 **10 条 Issue 更新、9 条开放 PR 更新**，没有 Issue 关闭、PR 合并/关闭或新版本发布，整体表现为**反馈与提交活跃，但尚未形成交付闭环**。稳定性工作集中在 Windows 权限与输出编码、工具批处理结果、Anthropic 并发客户端以及网络工作区会话性能，其中多项反馈已出现对应修复 PR。功能侧正在探索会话消息驱动的委派执行、会话模式持久化和新增模型提供商，同时用户持续要求降低上下文与截图开销。当前最值得优先关注的是 Windows 沙箱权限的跨应用影响，以及托管平台实例显示运行、控制台却无法打开的问题（[#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579)、[#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596)）。

## 2. 项目进展

### 已交付进展：今日无合并或关闭记录

本统计窗口内没有已合并/关闭的重要 PR，因此**不能将以下改动视为已上线，也无法确认下一版本包含哪些内容**。当前进展主要体现为候选修复与功能实现进入待审队列。

| 方向 | 待合并进展 | 对项目的意义与边界 |
|---|---|---|
| Windows 稳定性 | [#9591](https://github.com/agentscope-ai/QwenPaw/pull/9591) 限制敏感根目录上的可继承 AppContainer 授权；[#9594](https://github.com/agentscope-ai/QwenPaw/pull/9594) 处理混合编码与 ANSI 转义 | 分别应对跨应用权限副作用和命令输出乱码，均仍待验证、合并 |
| 工具输出正确性 | [#9593](https://github.com/agentscope-ai/QwenPaw/pull/9593) 修正紧凑批处理中的附件后中间文本泄漏 | 有望避免草稿内容出现在最终回答之后 |
| 模型调用稳定性 | [#9595](https://github.com/agentscope-ai/QwenPaw/pull/9595) 调整共享 Anthropic 客户端生命周期 | 针对并发、流式请求期间客户端提前关闭的问题 |
| 会话性能 | [#9583](https://github.com/agentscope-ai/QwenPaw/pull/9583) 批量查询历史消息的分叉能力 | 针对历史加载中的 N+1 查询；尚不能据此认定全部会话切换延迟已解决 |
| 会话执行架构 | [#9585](https://github.com/agentscope-ai/QwenPaw/pull/9585) 通过会话消息处理订阅与委派任务，标记 WIP | 支持多事件源、与运行中 worker 通信及原始轮次结束后的结果收集，属于较大范围架构演进 |
| 交互与生态 | [#9581](https://github.com/agentscope-ai/QwenPaw/pull/9581) 会话模式持久化；[#9589](https://github.com/agentscope-ai/QwenPaw/pull/9589)、[#9588](https://github.com/agentscope-ai/QwenPaw/pull/9588) 新增提供商 | 改善模式切换体验，扩展模型接入选择，但尚未交付 |

**健康度观察：**9 条 PR 中有 **5 条标记为首次贡献者提交**，说明外部参与较活跃；同时存在 XL、XXL、XXXL 级别的大改动，审查与回归测试压力值得关注。首次贡献者数量本身不代表代码质量结论。

## 3. 社区热点

本批 Issue 共 **16 条评论**；最高单条为 3 条，全部条目 👍 均为 0。PR 评论数为 `undefined`，不能按“零评论”处理，也无法参与讨论热度排名。

| 热点 | 互动情况 | 背后的诉求 |
|---|---:|---|
| [#9596：托管控制台 ChunkLoadError、静态资源 404](https://github.com/agentscope-ai/QwenPaw/issues/9596) | 3 条评论，当前最高 | 用户需要“实例 Running”与实际可访问性一致，部署状态不能替代端到端可用性 |
| [#9587：截图默认改为 85% WebP](https://github.com/agentscope-ai/QwenPaw/issues/9587) | 2 条评论 | 降低视觉工具的数据传输与存储开销；用户报告的 9 张浏览器截图体积下降 67.7%，但不能直接推导模型计费或识别质量变化 |
| [#9580：计划模式与 subagent 运行慢](https://github.com/agentscope-ai/QwenPaw/issues/9580) | 2 条评论 | 用户更关注多智能体任务的端到端耗时，而非是否成功启动更多 worker |
| [#9579：只读挂载影响其他 Chromium/Electron 应用](https://github.com/agentscope-ai/QwenPaw/issues/9579) | 2 条评论 | 沙箱隔离需要避免对宿主环境及无关应用产生副作用 |
| [#9586：Windows 混合编码乱码与 ANSI 残留](https://github.com/agentscope-ai/QwenPaw/issues/9586) | 2 条评论 | 中文 Windows 命令结果必须可靠可读，才能支撑后续智能体判断 |

**解读：**讨论重心集中在“可用、可控、够快”，而不是单纯增加工具或模型数量。由于互动样本较小，不宜将上述排名视为全社区共识。

## 4. Bug 与稳定性

以下为依据影响范围作出的**日报分级建议**，不是维护者官方定级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高：宿主环境副作用** | [#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579)：Windows 用户目录只读挂载可能留下可继承的 AppContainer ACE，影响无关 Chromium/Electron 应用。报告称包含既有修复的版本仍可出现，需验证历史覆盖范围 | 已有开放 fix PR [#9591](https://github.com/agentscope-ai/QwenPaw/pull/9591)，规模 XXL，需重点回归 |
| **高：核心入口不可用** | [#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596)：AgentScope Platform 实例显示 Running，但控制台资源 404、触发 ChunkLoadError，无法进入 UI | 所给数据中未见对应 fix PR |
| **中高：并发调用可靠性** | [#9595](https://github.com/agentscope-ai/QwenPaw/pull/9595) 披露 Anthropic 共享客户端在并发/流式场景下可能被提前关闭 | 已有开放 fix PR；本批未提供独立 Issue |
| **中：输出内容正确性** | [#9592](https://github.com/agentscope-ai/QwenPaw/issues/9592)：`run_tool_batch(last_only=True)` 未正确过滤附件后的中间文本，可能将草稿放到最终答案之后 | 已有开放 fix PR [#9593](https://github.com/agentscope-ai/QwenPaw/pull/9593) |
| **中：命令输出可靠性** | [#9586](https://github.com/agentscope-ai/QwenPaw/issues/9586)：UTF-8/CP936 混合输出被错误解码，且保留 ANSI 转义字符 | 已有开放 fix PR [#9594](https://github.com/agentscope-ai/QwenPaw/pull/9594) |
| **中：交互性能** | [#9582](https://github.com/agentscope-ai/QwenPaw/issues/9582)：NFS 工作区会话切换约 5–13 秒，完整历史约 28 秒；报告指向存储重复打开及逐轮查询 | 已有相关性能 PR [#9583](https://github.com/agentscope-ai/QwenPaw/pull/9583)，覆盖其中的批量查询问题 |
| **待诊断：任务耗时** | [#9580](https://github.com/agentscope-ai/QwenPaw/issues/9580)：一次计划模式任务运行 122.3 分钟，拉起 30 个 worker | 未见直接对应 fix PR；尚不能区分模型延迟、任务拆分、复核流程或调度因素 |

## 5. 功能请求与路线图信号

### 已有实现，具备进入后续版本的候选基础

- **会话模式持久化与统一切换：**[#9581](https://github.com/agentscope-ai/QwenPaw/pull/9581) 希望避免执行结束后模式被自动重置，减少同一会话中的重复设置。已有开放 PR，但无合并或发布承诺。
- **新增模型提供商：**[Voight #9589](https://github.com/agentscope-ai/QwenPaw/pull/9589) 与 [AI API #9588](https://github.com/agentscope-ai/QwenPaw/pull/9588) 均已提交集成实现，体现多模型网关接入需求。
- **异步、持续性的委派执行：**[#9585](https://github.com/agentscope-ai/QwenPaw/pull/9585) 将工作线程交互和结果回收纳入会话消息机制，是明显的架构方向；但其 WIP、XXXL 标记意味着不能据此判断近期上线时间。

### 仍处需求阶段，尚未见对应 PR

- **按需加载工具定义与精简委派上下文：**[#9584](https://github.com/agentscope-ai/QwenPaw/issues/9584) 强调专职子任务不应接收无关个人资料，兼具上下文效率与隐私最小化诉求。
- **按需加载批处理扩展示例：**[#9578](https://github.com/agentscope-ai/QwenPaw/issues/9578) 希望保留紧凑调用定义，减少短对话的固定提示开销。
- **截图默认采用 WebP：**[#9587](https://github.com/agentscope-ai/QwenPaw/issues/9587) 提出压缩优化，后续需同时评估文字可读性、兼容性与工具行为变化。
- **会话删除保留恢复窗口：**[#9590](https://github.com/agentscope-ai/QwenPaw/issues/9590) 建议 `.deleting-*` 文件默认保留 15 天且可配置，反映用户对 2.3.x 立即物理删除语义的不满。

**路线图判断：**近期可观察到“稳定性与性能修补、会话状态管理、提供商扩展”三条并行主线；上下文精简与可恢复删除目前只能视为需求信号，不能列为已确定计划。

## 6. 用户反馈摘要

> 未提供评论正文，因此本节提炼的是 **Issue 正文摘要中的用户反馈**，不代表对评论内容或维护者态度的复述。

- **托管用户需要可访问性保障。**实例状态正常但控制台打不开，会直接阻断使用，也使用户无法通过 UI 查询版本，增加排障难度。[#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596)
- **桌面用户要求工具可靠且不干扰宿主。**中文 Windows 的乱码影响结果理解；权限继承问题则将影响扩展到了其他应用。[#9586](https://github.com/agentscope-ai/QwenPaw/issues/9586)、[#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579)
- **复杂任务用户对等待时间敏感。**技术方向整理任务耗时超过两小时，会话切换也出现秒级至数十秒等待，说明任务执行与日常交互两端均有性能压力。[#9580](https://github.com/agentscope-ai/QwenPaw/issues/9580)、[#9582](https://github.com/agentscope-ai/QwenPaw/issues/9582)
- **个人助手用户希望精细控制数据与成本。**委派任务减少无关个人背景、工具说明按需加载，以及删除后可恢复，分别对应隐私、上下文开销和数据安全感。[#9584](https://github.com/agentscope-ai/QwenPaw/issues/9584)、[#9578](https://github.com/agentscope-ai/QwenPaw/issues/9578)、[#9590](https://github.com/agentscope-ai/QwenPaw/issues/9590)

当前样本未提供明确的正向满意反馈；这不等同于用户整体不满意，Issue 样本本身更偏向问题报告。

## 7. 待处理积压与维护提醒

**无法确认“长期未响应”积压。**本批条目均创建于 2026-12-31 或 2027-01-01，缺少更早的开放列表、首次响应时间和维护者回复记录。建议将以下内容视为优先跟踪队列，而非长期积压结论：

| 跟踪项 | 建议关注点 |
|---|---|
| [控制台不可用 #9596](https://github.com/agentscope-ai/QwenPaw/issues/9596) | 当前评论最多且无可见修复 PR，优先补齐受影响部署范围与资源加载排查信息 |
| [Windows 权限问题 #9579](https://github.com/agentscope-ai/QwenPaw/issues/9579) / [修复 #9591](https://github.com/agentscope-ai/QwenPaw/pull/9591) | 明确历史修复未覆盖的场景，并验证异常中断后的权限清理 |
| [会话性能 #9582](https://github.com/agentscope-ai/QwenPaw/issues/9582) / [优化 #9583](https://github.com/agentscope-ai/QwenPaw/pull/9583) | 补充 NFS 场景前后对比，区分已解决瓶颈和剩余开销 |
| [计划模式耗时 #9580](https://github.com/agentscope-ai/QwenPaw/issues/9580) | 补充各阶段耗时、调用量与并发情况，避免在根因未明时归因于单一组件 |
| [删除语义 #9590](https://github.com/agentscope-ai/QwenPaw/issues/9590) | 明确保留期限、磁盘占用、恢复入口与隐私清理之间的产品取舍 |
| [运行时改造 #9585](https://github.com/agentscope-ai/QwenPaw/pull/9585) | 关注大规模 WIP 的审查边界，以及与现有会话生命周期的兼容性 |

**总体结论：**项目具备活跃的问题发现与外部贡献能力，多个稳定性问题已出现配套 PR；但本日交付闭环仍为空。下一观察重点应是高影响修复能否合并、回归测试是否充分，以及性能优化能否提供可量化的改善证据。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2027-01-01**  
**项目：**[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

> **统计口径：**基于所提供的过去 24 小时数据。PR 共更新 31 条，但仅提供其中 20 条详情；PR 评论数为 `undefined`，且未提供 Issue 评论正文。因此，下文不将关闭等同于合并，也不据此推断讨论热度或用户满意度。

## 1. 今日速览

过去 24 小时，ZeroClaw 有 **5 条 Issue、31 条 PR 更新**，贡献活动活跃；其中 **26 条 PR 待合并、5 条已合并或关闭**，Issue 尚无关闭记录。工作重点集中在工具授权安全、配置与守护进程可靠性、多渠道交互，以及 ACP 会话和上下文管理。项目已提交 [v0.9.2 版本升级 PR #13917](https://github.com/zeroclaw-labs/zeroclaw/pull/13917)，但**今日没有新版本发布**，不能将相关改动视为已交付。整体呈现“高活跃、待审改动集中”的状态，尤其需要关注安全相关和跨模块 PR 的验证与合并顺序。

## 2. 项目进展

### 已关闭事项：可确认范围有限

| 条目 | 进展与意义 | 状态边界 |
|---|---|---|
| [PR #13919：守护进程 socket 冲突提示迁移至 Fluent](https://github.com/zeroclaw-labs/zeroclaw/pull/13919) | 将内联英文错误提示纳入本地化资源，针对已有守护进程占用 socket 时的运维提示做一致性改进。 | **CLOSED**；数据未注明是否合并，不能确认已进入主分支。 |

总体统计中的另外 4 条已合并/关闭 PR 未提供详情，无法评价其具体交付成果。**今天能确认的是开发推进密集，不能据现有数据量化已落地功能增量。**

### 主要在途进展

- **发布准备：**[PR #13917](https://github.com/zeroclaw-labs/zeroclaw/pull/13917) 拟统一工作区、安装器、包和稳定文档指针至 `0.9.2`；[PR #13915](https://github.com/zeroclaw-labs/zeroclaw/pull/13915) 拟自动生成稳定性表和发布审查报告。这表明发布流程与稳定性信息维护正在同步完善。
- **多渠道交互：**[PR #13922](https://github.com/zeroclaw-labs/zeroclaw/pull/13922) 将 Telegram 输入状态刷新收敛至单个聊天；[PR #13923](https://github.com/zeroclaw-labs/zeroclaw/pull/13923) 进一步集中管理各渠道的刷新职责，明确依赖前者。
- **模型切换语义：**[PR #13912](https://github.com/zeroclaw-labs/zeroclaw/pull/13912) 将单次会话模型选择与 Agent 默认模型分开，减少试用模型时意外改变全局行为的风险。

## 3. 社区热点

**可见 Issue 中，评论最多的是以下两项，均为 1 条评论、0 个 👍；讨论规模仍小，不宜称为广泛共识。**

| 议题 | 可见互动 | 背后诉求 |
|---|---:|---|
| [Issue #13898：远程配置修改无法重载 daemon](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) | 1 条评论 | SSH/CLI 运维需要可靠的配置生效路径；错误提示不应指向不存在的命令。 |
| [Issue #13897：MCP 重连后刷新工具定义并重新审批](https://github.com/zeroclaw-labs/zeroclaw/issues/13897) | 1 条评论 | 长会话中的工具能力可能变化，原有“Always”授权不应无条件覆盖已实质变化的工具。 |

PR 评论数缺失，**无法建立 PR 热度榜**。从变更关联度而非互动量看，[#13907](https://github.com/zeroclaw-labs/zeroclaw/pull/13907) 的历史压缩与 [#13910](https://github.com/zeroclaw-labs/zeroclaw/pull/13910) 的 ACP 事件处理值得联合审查：后者明确提示协调合并顺序，说明这组改动存在较强的集成依赖。

## 4. Bug 与稳定性

以下按安全与运行影响排序；`risk:high` 是仓库标签，**不等同于已确认的漏洞严重等级**。列出的 fix PR 均未显示已合并。

| 优先级 | 问题及影响 | 修复状态 |
|---|---|---|
| **高：授权边界** | Shell 审批信息可从工具参数读取，直接调用者可能提供与运行时审批相同的字段，存在信任边界混淆风险。 | [PR #13911](https://github.com/zeroclaw-labs/zeroclaw/pull/13911) 待合并，拟将审批与预备调用绑定，并在分派时校验调用 ID、命令。 |
| **高：MCP 授权时效性** | 重连后现有工具定义需刷新；工具实质变化后，旧的会话级授权应重新确认。 | [Issue #13897](https://github.com/zeroclaw-labs/zeroclaw/issues/13897) 标记 `in-progress`；所给数据未列出对应 fix PR。 |
| **高：配置权限与热更新** | `umask 0002` 下安装目录可能以 `0775` 创建，被配置监视器视为其他用户可写，从而拒绝监视。 | [PR #13921](https://github.com/zeroclaw-labs/zeroclaw/pull/13921) 待合并，拟以仅所有者可访问的权限创建目录。 |
| **高风险标签：ACP 输出处理** | 终端事件与模型输出需要区分，且与历史压缩后的轮次范围处理存在集成风险。 | [PR #13910](https://github.com/zeroclaw-labs/zeroclaw/pull/13910) 待合并，需协调 #13907。 |
| **中：远程配置不生效** | 远程修改已写入磁盘，但无法重载运行中的 daemon；提示指向不存在的 `zeroclaw reload`。Issue 标注 **S2，行为降级**。 | [Issue #13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) 未关闭；未见直接对应 fix PR。#13921 处理的是另一类问题。 |
| **中：跨平台测试失败** | Windows Qdrant 测试出现 socket 错误，PR 同时涉及栈溢出测试失败；macOS 子进程退出等事项仍需跟踪。 | [PR #13918](https://github.com/zeroclaw-labs/zeroclaw/pull/13918) 待合并；由 [Tracker #13924](https://github.com/zeroclaw-labs/zeroclaw/issues/13924) 汇总后续。 |
| **中：渠道状态串扰** | Telegram 渠道级 typing 任务可能导致一个聊天停止另一个聊天的输入指示。 | [PR #13922](https://github.com/zeroclaw-labs/zeroclaw/pull/13922)、[PR #13923](https://github.com/zeroclaw-labs/zeroclaw/pull/13923) 待合并。 |
| **中：Web 表单遮挡** | 表单模糊效果形成层叠上下文，使控件被固定保存栏遮住；Safari 前缀样式也需处理。 | [PR #13916](https://github.com/zeroclaw-labs/zeroclaw/pull/13916)、[PR #13925](https://github.com/zeroclaw-labs/zeroclaw/pull/13925) 待合并。 |

其他可靠性修补包括：[Manifest 默认连接本地安装 #13905](https://github.com/zeroclaw-labs/zeroclaw/pull/13905)、[对无效历史裁剪配置发出警告 #13906](https://github.com/zeroclaw-labs/zeroclaw/pull/13906)，以及 [Docker 冒烟测试在模拟 provider 已退出时停止等待 #13914](https://github.com/zeroclaw-labs/zeroclaw/pull/13914)。

## 5. 功能请求与路线图信号

| 方向 | 需求与进展 | 下一版本信号 |
|---|---|---|
| **WhatsApp 引用回复** | [PR #13920](https://github.com/zeroclaw-labs/zeroclaw/pull/13920) 拟利用入站消息引用上下文，使回复不再总是独立消息。 | 已有实现，具备候选条件；未确认纳入发布。 |
| **会话模型与默认模型分离** | [PR #13912](https://github.com/zeroclaw-labs/zeroclaw/pull/13912) 支持在当前会话试用模型，将“设为默认”改为单独确认。 | 已有实现，但跨模块范围较大。 |
| **ACP 编程会话提示词** | [PR #13909](https://github.com/zeroclaw-labs/zeroclaw/pull/13909) 为原生 ACP 和 ZeroCode Code 增加可选会话提示词，并随会话保存、恢复。 | 明确的编程 Agent 体验增强，尚待审查。 |
| **手动上下文压缩** | [PR #13907](https://github.com/zeroclaw-labs/zeroclaw/pull/13907) 增加交互式 `/compact`，并保护开头轮次。 | 已有实现；需与 ACP 相关修复联合验证。 |
| **统一自定义 CA 加载** | [Issue #13892](https://github.com/zeroclaw-labs/zeroclaw/issues/13892) 希望统一运维提供的 CA 证书加载规则，减少重复代码与行为差异。 | 仍处需求阶段，未见对应 PR。 |
| **MCP 动态工具审批** | [Issue #13897](https://github.com/zeroclaw-labs/zeroclaw/issues/13897) 要求工具定义刷新及变更后重新授权。 | 已标记进行中，但交付时间不明。 |

**判断：**[v0.9.2 准备 PR](https://github.com/zeroclaw-labs/zeroclaw/pull/13917) 是近期发布的明确信号，但所给资料没有候选清单或冻结范围，不能认定上述功能一定进入下一版本。

## 6. 用户反馈摘要

**未提供评论正文，以下仅从 Issue 正文摘要提炼，不代表评论共识或满意度调查。**

- **远程运维链路不闭环。**用户通过 SSH/CLI 修改配置后，遇到“磁盘已更新、进程未生效”的状态，且提示命令不可用。痛点是配置操作缺少可靠、可执行的下一步指引。见 [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898)。
- **长会话需要持续有效的授权。**MCP 服务端更新工具后，使用者希望客户端同步更新定义，并对实质变化重新请求许可。见 [#13897](https://github.com/zeroclaw-labs/zeroclaw/issues/13897)。
- **企业部署需要一致的证书行为。**自定义 CA 在不同组件中分别加载，增加排障与配置理解成本，需求指向统一信任配置入口。见 [#13892](https://github.com/zeroclaw-labs/zeroclaw/issues/13892)。
- **错误提示需要本地化且可操作。**daemon socket 冲突提示虽已改善，仍需遵循 Fluent 规范。见 [#13896](https://github.com/zeroclaw-labs/zeroclaw/issues/13896)。

## 7. 待处理积压与维护提醒

本批条目均为近两日创建或更新，**不足以识别“长期未响应”的积压**。当前更值得关注的是以下待办和审查协调：

| 关注项 | 建议 |
|---|---|
| [远程重载问题 #13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) | 优先明确受支持的配置生效方式，并修正不可用的命令提示；目前未见直接修复 PR。 |
| [Shell 授权修复 #13911](https://github.com/zeroclaw-labs/zeroclaw/pull/13911) | 优先审查授权数据的可信来源、调用绑定及回归覆盖。 |
| [历史压缩 #13907](https://github.com/zeroclaw-labs/zeroclaw/pull/13907) 与 [ACP 修复 #13910](https://github.com/zeroclaw-labs/zeroclaw/pull/13910) | 明确合并顺序，覆盖压缩后历史保留与事件处理的组合行为。 |
| [本地化需求 #13896](https://github.com/zeroclaw-labs/zeroclaw/issues/13896) | 核对相关 [#13919（已关闭）](https://github.com/zeroclaw-labs/zeroclaw/pull/13919) 与 [#13908（开放）](https://github.com/zeroclaw-labs/zeroclaw/pull/13908) 的关系，避免重复工作，并同步 Issue 状态。 |
| [跨平台 Tracker #13924](https://github.com/zeroclaw-labs/zeroclaw/issues/13924) | 按要求补齐各子项修复链接与测试结果，形成发布前验证闭环。 |

### 健康度结论

**开发活跃度高，安全与可靠性投入明确；交付完成度仍需后续数据验证。** 当前最关键的不是新增 PR 数量，而是让授权边界修复、跨平台验证和存在依赖的改动有序落地，并明确 v0.9.2 的实际发布范围。现有数据不足以判断长期响应效率、合并周期或社区满意度。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*