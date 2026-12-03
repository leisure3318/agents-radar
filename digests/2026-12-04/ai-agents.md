# OpenClaw 生态日报 2026-12-04

> Issues: 35 | PRs: 83 | 覆盖项目: 13 个 | 生成时间: 2026-12-03 21:21 UTC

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
**日期：2026-12-04｜统计口径：所提供的过去 24 小时 GitHub 快照**

> **数据说明**：明细更新时间均为 12 月 3 日；83 条 PR 仅展示其中 30 条，且评论数字段为 `undefined`，因此无法核实 PR 热度排名。PR 的 `CLOSED` 不等同于“已合并”；发布说明也存在截断。下文据此区分已确认事实与待核实进展。

## 1. 今日速览

过去 24 小时，OpenClaw 有 **35 条 Issue 更新**（23 条新开/活跃、12 条关闭）、**83 条 PR 更新**（47 条待合并、36 条已合并/关闭），并发布 **v2026.12.2**，整体开发活跃度高。新版重点改善升级流程在磁盘空间紧张和服务账户安装场景下的可靠性，但同时仍有 npm 升级后插件依赖缺失的 P1 报告需要跟踪。工作重心集中于**本地模型兼容性、会话状态恢复、权限边界和跨端交互稳定性**，而非单纯扩充功能。健康度判断为“**迭代积极、稳定性压力仍在**”：多个问题已配套修复 PR，但多数仍未合并，不能据此认为用户侧故障已经消除。  
来源：[项目仓库](https://github.com/openclaw/openclaw) · [版本发布](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2)

## 2. 版本发布

### [v2026.12.2：强化升级完成率与服务安装可靠性](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2)

所提供的 Highlights 可确认三项变化：

- **降低原地升级的空间要求**：升级不再要求完整复制用户状态，改善紧张磁盘环境下的升级可用性。
- **避免插件提示阻塞升级收尾**：插件 advisories 不再卡住更新最终完成阶段。
- **完善服务账户安装指引**：为此类安装提供安全的文件所有权处理指导。

**破坏性变更与迁移注意事项：**

- 当前发布摘要被截断，**无法确认是否存在破坏性变更、数据库迁移或其他配置调整**，不应将“摘要未提及”理解为“没有”。
- npm 安装用户应重点验证升级后的本地 Gateway 发现能力及 Bonjour 插件加载；[#211373](https://github.com/openclaw/openclaw/issues/211373) 报告升级显示成功后仍出现 `ERR_MODULE_NOT_FOUND`，但尚不能确认该问题是否适用于 v2026.12.2。
- Windows 用户另有备份过程遇到 `EPERM` 且缺乏恢复指引的报告；生产升级前建议先确认备份可用性，而非只依赖更新命令的成功提示。[#211686](https://github.com/openclaw/openclaw/issues/211686)

## 3. 项目进展

以下重要 PR 在快照中已关闭，**合并情况及是否进入发行版仍需核实**：

| 方向 | 已关闭 PR 与推进内容 | 影响判断 |
|---|---|---|
| 模型访问恢复 | [#211631](https://github.com/openclaw/openclaw/pull/211631)：拒绝运行前刷新 Daybreak 访问状态 | 针对“账号实际有权限、首次请求却失败”的体验问题 |
| 模型默认值治理 | [#211732](https://github.com/openclaw/openclaw/pull/211732)：将 MiniMax M3.1 Flash 默认值迁入 profile | 推动默认推理行为配置的一致性 |
| 归档读取效率 | [#211719](https://github.com/openclaw/openclaw/pull/211719)：读取归档统计时利用已有元数据，避免扫描保留事件 | 改善长会话检查和导出准备的成本 |
| 渠道安全边界 | [#211697](https://github.com/openclaw/openclaw/pull/211697)：Discord 组件及群组私信通过 host ingress 构造运行 | 针对入口准入决策无法绑定到执行回合的问题 |
| CI 与 QA 可信度 | [#211717](https://github.com/openclaw/openclaw/pull/211717)、[#211725](https://github.com/openclaw/openclaw/pull/211725)、[#211345](https://github.com/openclaw/openclaw/pull/211345)：处理假超时、错误会话断言及 cron QA 计数问题 | 减少测试误报，改善交付信号质量 |

**整体推进幅度**：可见进展以可靠性和工程质量建设为主，属于持续加固，而非大型功能跃迁。36 条“已合并/关闭”体现较高处理吞吐，但不能直接换算为已交付的功能数量。[PR 列表](https://github.com/openclaw/openclaw/pulls)

## 4. 社区热点

可见 Issue 最高仅 **2 条评论**，所有条目 👍 均为 **0**，没有足够证据认定出现广泛社区热议。相对更值得关注的是：

- **升级成功是否代表系统仍可用**：[#211373](https://github.com/openclaw/openclaw/issues/211373)，2 条评论。诉求是保证更新后的依赖完整性和 Gateway 发现能力，而不仅是安装命令返回成功。
- **模型路由失败不应被静默回退掩盖**：[#211534](https://github.com/openclaw/openclaw/issues/211534)，2 条评论。OpenRouter 上 Anthropic 路由拒绝 assistant-last 请求，暴露出兼容性与故障可观测性的双重需求。
- **浏览器自动化不应打断日常操作**：[#211392](https://github.com/openclaw/openclaw/issues/211392)，2 条评论，已关闭。截图、打开标签页导致 Chrome 抢占前台，说明个人助手需要与用户桌面操作和平共处。
- **运行状态需要可验证**：[#211739](https://github.com/openclaw/openclaw/issues/211739)，2 条评论。请求通过认证、只读接口证明当前 Gateway 启动时选用的配置和持有的状态根目录，主要服务 Windows 托管维护。

## 5. Bug 与稳定性

按现有优先级及潜在影响排列；“有 PR”只表示候选修复存在，不代表已经交付。

| 严重程度 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **P0 标签，待补充信息** | Windows 上 Google provider 显示模型不可用、测试访问返回 Invalid response；报告基于 2026.11.12，表单同时写明“非 beta blocker”，严重性与适用范围需复核。[#211687](https://github.com/openclaw/openclaw/issues/211687) | 所给明细未见 |
| **P1** | npm 升级后丢失随包修复，Bonjour 依赖缺失，破坏本地 Gateway 发现。[#211373](https://github.com/openclaw/openclaw/issues/211373) | 所给明细未见 |
| **P1，Issue 已关闭** | Chrome 扩展 relay 的截图及新标签操作抢占用户窗口。[#211392](https://github.com/openclaw/openclaw/issues/211392) | 未提供关联修复 PR |
| **P2：状态修复中断** | 一个损坏的 completion outcome 可终止后续 pending input 修复。[#211350](https://github.com/openclaw/openclaw/issues/211350) | [#211635](https://github.com/openclaw/openclaw/pull/211635) 开放，等待作者 |
| **P2：本地执行受阻** | `agent --local` 的 exec 错误要求 Gateway 凭据；Ctrl-C 后可能遗留进程持有状态库。[#211700](https://github.com/openclaw/openclaw/issues/211700)、[#211701](https://github.com/openclaw/openclaw/issues/211701) | 未见；分别待信息、待现场复现 |
| **P2：模型目录丢失** | vLLM 一次模型列表请求失败后，缓存变为空列表。[#211582](https://github.com/openclaw/openclaw/issues/211582) | [#211693](https://github.com/openclaw/openclaw/pull/211693) 开放，覆盖 vLLM/SGLang，待证明 |
| **P2：错误模型路由** | 裸模型 ID 被保存为 OpenAI 路由，即使只有本地 provider 提供该模型。[#211722](https://github.com/openclaw/openclaw/issues/211722) | [#211734](https://github.com/openclaw/openclaw/pull/211734) 开放，待维护者审阅 |
| **P2：兼容响应处理失败** | 工具参数以 JSON 对象而非字符串返回时触发 TypeError，并重复请求。[#211695](https://github.com/openclaw/openclaw/issues/211695) | 所给明细未见 |
| **P2：失败恢复与诊断不足** | 本地服务停止后连接拒绝仍重试约 107 秒；llama.cpp 缺模型文件时仅返回泛化错误；中断下载遗留 partial 文件。[#211702](https://github.com/openclaw/openclaw/issues/211702)、[#211680](https://github.com/openclaw/openclaw/issues/211680)、[#211692](https://github.com/openclaw/openclaw/issues/211692) | 所给明细未见 |
| **P2：会话及跨端可用性** | ACP 大段粘贴后无法重开短会话；Wear OS 重试静默回复后阻塞下一条消息。[#211723](https://github.com/openclaw/openclaw/issues/211723)、[#211726](https://github.com/openclaw/openclaw/issues/211726) | [#211736](https://github.com/openclaw/openclaw/pull/211736)、[#211733](https://github.com/openclaw/openclaw/pull/211733) 均开放 |

此外，Signal 容器接口返回数组导致消息 ID 无法识别、审批反应无法登记，涉及实际授权工作流，值得渠道维护者优先验证。[#211721](https://github.com/openclaw/openclaw/issues/211721)

## 6. 功能请求与路线图信号

### 较明确的近期候选
- **MiniMax-M4 支持**：开放 PR 新增模型目录条目，拟配置文本/图像输入、100 万 token 上下文及定价信息；目前只是候选能力，尚未交付。[#211748](https://github.com/openclaw/openclaw/pull/211748)
- **插件与技能目录滚动加载**：改善分页浏览及过滤后页面空位问题，属于范围较清晰的 UI 增量。[#211744](https://github.com/openclaw/openclaw/pull/211744)
- **定时任务结果来源标识**：为公告结果添加每任务前缀，减少用户不知道“哪个任务发来消息”的困惑；仍等待作者处理。[#211616](https://github.com/openclaw/openclaw/pull/211616)

### 中期架构与权限治理信号
- **按 agent 设置会话工具可见性**：为协调 agent 提供跨 agent 视野，同时保留专用 agent 的隔离；PR 标有安全审查和证明要求，短期交付不确定性较高。[#211667](https://github.com/openclaw/openclaw/pull/211667)
- **第三方 agent harness 轨迹接入**：补齐第三方运行事件进入轨迹存储的通道，体现宿主平台化方向。[#211666](https://github.com/openclaw/openclaw/pull/211666)
- **Gateway 运行配置证明接口**：需求已提出，但需要维护者及产品决策，尚无可见实现 PR。[#211739](https://github.com/openclaw/openclaw/issues/211739)

## 7. 用户反馈摘要

**未提供评论正文，以下仅依据 Issue 摘要归纳，不能视作评论原文或整体满意度调查。**

- **“失败可以接受，但要告诉我为什么、下一步做什么。”** 本地服务未启动、模型文件缺失及仅输出 reasoning 时，都存在错误提示不准确或缺少恢复动作的问题。[#211702](https://github.com/openclaw/openclaw/issues/211702)、[#211680](https://github.com/openclaw/openclaw/issues/211680)、[#211741](https://github.com/openclaw/openclaw/issues/211741)
- **“助手不能打断我当前正在做的事。”** 编辑排队消息导致阅读位置跳转、浏览器自动化抢焦点，反映真实桌面伴随使用场景对低干扰交互的要求。[#211737](https://github.com/openclaw/openclaw/issues/211737)、[#211392](https://github.com/openclaw/openclaw/issues/211392)
- **“历史内容存在，就应该能重新打开和检索。”** ACP 会话恢复失败、PostgreSQL 对重复词后内容漏搜，削弱用户对长期会话存储的信任。[#211723](https://github.com/openclaw/openclaw/issues/211723)、[#211729](https://github.com/openclaw/openclaw/issues/211729)
- **“无人值守运行需要机器可读诊断。”** Code Mode 校验警告缺少被拒工具和字段，直接阻碍自动补救。[#211735](https://github.com/openclaw/openclaw/issues/211735)

当前材料未包含足够的明确好评；Issue 关闭本身也不能视为用户满意或问题解决的证明。

## 8. 待处理积压

**无法识别“长期未响应”事项**：可见条目均创建于 12 月 3 日，且缺少维护者响应时间。以下应视为高价值待办观察清单，而非已证实的陈年积压。

| 建议维护者关注 | 原因 |
|---|---|
| [#211373](https://github.com/openclaw/openclaw/issues/211373) 升级后依赖缺失 | P1 且触及发布可信度，应尽快明确受影响版本与验证结果 |
| [#211740](https://github.com/openclaw/openclaw/pull/211740) 私有仓库访问校验 | P1 安全敏感候选修复，需确认项目授权与 GitHub 实际访问权的边界 |
| [#211728](https://github.com/openclaw/openclaw/pull/211728) 恢复入站语音通话的准入检查 | 涉及 Gateway 重启后是否继续遵守入站策略 |
| [#211635](https://github.com/openclaw/openclaw/pull/211635) 损坏结果不应阻塞其他会话修复 | 已有候选方案但等待作者，关系到状态恢复的隔离性 |
| [#211701](https://github.com/openclaw/openclaw/issues/211701) 本地进程遗留并占用状态库 | 需要现场复现，直接影响后续本地运行 |
| [#211653](https://github.com/openclaw/openclaw/pull/211653) 统一状态库 reader floor 所有权 | 涉及 SQLite/PostgreSQL 兼容边界，需谨慎评估迁移与读取兼容性 |

**结论**：OpenClaw 当前并不缺开发活动，关键在于将高频候选修复转化为可验证的发行成果。下一阶段最值得跟踪的指标是：升级完整性问题是否澄清、本地模型错误诊断是否改善，以及安全与状态修复 PR 是否完成审查并进入正式版本。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-04｜依据：所提供的 GitHub 更新快照**

> **口径说明**：Issue、PR 数均为更新条目数，并非新增数或独立贡献者数；`CLOSED` 不等于已合并，候选修复不等于已发布。部分项目明细不完整、时间窗口存在偏差，因此以下比较主要反映当期工程重心，不构成长期质量排名。

## 1. 生态全景

本期覆盖的 **13 个项目共记录 109 条 Issue、245 条 PR 更新，8 个项目有可见活动**；仅 OpenClaw 和 CoPaw 有版本发布，其中 CoPaw 为 Beta 版本。生态的主要投入正从“增加模型和工具接入”转向**会话连续性、权限边界、失败恢复与交付可靠性**。多设备、群聊、桌面操作和无人值守任务扩大了使用场景，也暴露出重复消息、审批路由、上下文串扰和任务外副作用等系统问题。整体呈现“**开发活跃、可靠性建设加速，但可验证交付仍不足**”的状态；低评论量则意味着工程活动不能直接等同于社区热度。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 当期健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 35 | **83** | **v2026.12.2** | 更新吞吐领先；升级完整性、本地模型和状态恢复仍有压力 |
| **Hermes Agent** | **50** | 50 | 无 | 反馈与开发密集；43 条 PR 待合并，安全、桌面回归和评审压力较高 |
| **ZeroClaw** | 8 | 38 | 无 | 架构投入集中；32 条 PR 待合并，配置迁移及堆叠依赖需控制 |
| **NanoBot** | 3 | 33 | 无 | 体验收敛明显；异常用量数据导致回复丢失是核心质量关口 |
| **CoPaw** | 8 | 22 | **v2.3.1-beta.2** | 修复与发布活动积极；Beta 验收、资源治理和桌面安全待闭环 |
| **LobsterAI** | 2 | 13 | 无 | 远程执行、连接器及打包持续加固；用户入口和交付可追踪性待改善 |
| **NanoClaw** | 1 | 6 | 无 | 维护、安全加固持续；拒答后会话恢复及镜像修复状态待确认 |
| **Moltis** | 2* | 0 | 无 | 有明确缺陷反馈，无可见修复 PR；不足以判断长期维护效率 |
| PicoClaw | 0 | 0 | 无 | 本窗口无活动，不据此判断停滞 |
| NullClaw | 0 | 0 | 无 | 同上 |
| IronClaw | 0 | 0 | 无 | 同上 |
| TinyClaw | 0 | 0 | 无 | 同上 |
| ZeptoClaw | 0 | 0 | 无 | 同上 |
| **合计** | **109** | **245** | **2 个项目发布版本** | 更新高度集中于少数项目 |

\* Moltis 部分条目时间超出严格的 24 小时窗口。NanoClaw 明细链接指向 `nanocoai/nanoclaw`，CoPaw 明细指向 `agentscope-ai/QwenPaw`，仓库标识关系需另行核实。

## 3. OpenClaw 在生态中的定位

### 优势：工程覆盖面与当期交付节奏突出

- **PR 更新量最高**：83 条，占本期总量约 **34%**；Issue 更新量仅次于 Hermes Agent。
- **已有正式版本输出**：相较多数项目仍在提交候选修复，OpenClaw 本期明确交付了升级流程与服务账户安装方面的改进。
- **系统覆盖面广**：可见工作横跨本地模型、Gateway、会话存储、渠道准入、浏览器扩展及跨端交互，体现出综合型个人助手宿主的工程特征。

### 技术路线：综合宿主，而非单点工具

以当期工作重心看，OpenClaw 更强调 **Gateway、持久状态、多渠道入口和权限治理的协同**：

| 对比对象 | OpenClaw 的相对差异 |
|---|---|
| NanoBot | 更关注运行基础设施与入口边界；NanoBot 更集中于 WebUI、会话组织和工具结果可读性 |
| Hermes Agent | 同样覆盖复杂智能体工作流；Hermes 本期更突出 Portal、多代理审批、MCP 与文件编辑保真 |
| ZeroClaw | OpenClaw 偏现有系统的持续加固；ZeroClaw 的可见贡献更集中于持久执行内核及统一输出结构改造 |
| CoPaw、LobsterAI | OpenClaw 本期更突出 Gateway、本地模型和渠道治理；后两者更突出桌面自动化及办公、连接器工作流 |

### 社区规模：只能确认活动规模，不能确认用户规模

OpenClaw 的 PR 活动领先，但 Hermes 的 Issue 更新更多，说明两者面临不同的贡献与反馈结构。**缺少活跃贡献者、安装量、下载量和长期响应数据，无法据此认定 OpenClaw 拥有最大社区。** 同时，OpenClaw 仍有 47 条 PR 待合并及升级后依赖缺失报告，高活动量并不代表稳定性风险更低。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求与含义 |
|---|---|---|
| **会话持久化与故障恢复** | OpenClaw、NanoBot、Hermes、NanoClaw、LobsterAI、ZeroClaw | 恢复历史会话、保留回合结果、防止重复投递、避免拒答破坏后续对话；长期状态成为核心基础设施 |
| **权限与交互能力一致性** | OpenClaw、Hermes、Moltis、ZeroClaw | 准入决策绑定执行、子代理继承审批、正确识别私聊权限、完善紧急停止；授权必须贯穿完整执行链 |
| **模型协议兼容与输出保真** | OpenClaw、NanoBot、Hermes、ZeroClaw、LobsterAI | 容忍异常 usage、工具参数和流式分段，保留结构化输出，避免错误路由与模型限制污染全局配置 |
| **低干扰桌面自动化** | OpenClaw、CoPaw | 避免浏览器抢焦点、关闭非目标文档；任务成功之外，还必须控制对用户环境的副作用 |
| **常驻部署资源治理** | OpenClaw、NanoBot、Hermes、CoPaw、Moltis | 降低归档、扫描和导入成本，清理缓存与截图，提高提示词缓存命中；资源成本直接影响长期可用性 |
| **可观测性与结果可信度** | OpenClaw、NanoBot、Hermes、NanoClaw、LobsterAI、ZeroClaw | 区分执行成功、状态写入成功、界面展示成功和消息实际送达，提供可机器处理的诊断信息 |
| **接入与交付闭环** | NanoBot、Hermes、NanoClaw、LobsterAI、CoPaw、OpenClaw | 改善 MCP 重连、授权恢复、镜像重建、安装验证和升级依赖完整性，减少“配置成功但不可用” |

## 5. 差异化定位分析

以下是**基于当期动态推断的侧重**，不代表项目全部能力或官方定位。

| 项目 | 功能侧重 | 更匹配的用户场景 | 可见架构关注点 |
|---|---|---|---|
| **OpenClaw** | 综合个人助手、多渠道与本地模型 | 多端、自托管、长期在线助手 | Gateway、状态库、插件及入口权限 |
| **NanoBot** | 易用的会话与工具工作台 | 重视 WebUI、跨设备连续性的用户 | 网关管理会话状态、MCP、前后端逻辑复用 |
| **Hermes Agent** | 多代理、开发工具及桌面 Portal | 复杂委派、代码修改和自动化工作流 | 审批路由、MCP runtime、checkpoint、文件保真 |
| **ZeroClaw** | 持久执行与供应商适配底层 | 需要可恢复执行、深度集成的开发者 | 执行内核、类型化流事件、统一输出块 |
| **NanoClaw** | 群聊、线程上下文及容器 Agent | 消息平台助手与隔离运行场景 | 宿主—容器边界、启动流程、镜像供应链 |
| **LobsterAI** | 远程执行、业务连接器及提醒 | 办公协作、企业 IM 和业务自动化 | 远程 Worker、授权配置、消息投递、桌面打包 |
| **CoPaw** | 桌面操作、多渠道与自托管 | 办公自动化、NAS 和局域网部署 | 桌面壳、流式工具解析、渠道 worker、资源生命周期 |
| **Moltis** | 渠道工具权限与模型调用效率 | Matrix 工具助手、连续模型调用 | 会话分类、provider 请求参数及缓存适配 |

PicoClaw、NullClaw、IronClaw、TinyClaw、ZeptoClaw 本期无活动，不能仅凭名称推断其功能、资源占用或架构差异。

## 6. 社区热度与成熟度

### 活跃度分层

- **高更新量：OpenClaw、Hermes、ZeroClaw、NanoBot。**  
  其中 OpenClaw 和 NanoBot 更明显地打磨既有链路；Hermes 同时承受界面迭代与核心安全压力；ZeroClaw 则处于较集中的底层架构推进阶段。
- **中等更新量：CoPaw、LobsterAI、NanoClaw。**  
  分别突出 Beta 稳定化、业务链路完善和维护加固。
- **反馈为主：Moltis。**  
  有问题输入，但无可见代码响应，需继续观察。
- **本窗口静默：其余五个项目。**  
  单日静默不足以支持维护状态结论。

### 成熟度：更应看问题闭环，而非数量

本期各项目可见 Issue 的最高评论数仅为 **2**，点赞均为 0，PR 评论数据又不完整，尚无证据形成可靠的社区热度排名。

成熟度的积极信号包括发布验证、回归测试、配置证明、机器可读诊断和权限审查；共同短板则是**从报告、候选修复到正式版本和用户复测的追踪链不完整**。此外，修复数量多可能源于使用场景更广或变更更频繁，不能直接解释为质量更差。

## 7. 值得关注的趋势信号

### ① 竞争重点转向“失败后仍可继续工作”

NanoClaw 的拒答后会话异常、OpenClaw 的状态修复中断、ZeroClaw 的状态滞留，都说明恢复能力正在成为产品核心。

**开发者参考**：把取消、中断、重启、拒答和部分状态损坏纳入正式测试矩阵，而非仅测试正常流程。

### ② 权限模型必须理解执行来源和交互通道

Hermes 的子代理审批与 Webhook 澄清阻塞、Moltis 的私聊分类、OpenClaw 的入口准入问题共同表明，统一的“允许/拒绝”开关已经不够。

**开发者参考**：显式建模用户身份、调用来源、交互能力、审批路径和授权范围，并跨委派链传递。

### ③ 辅助功能不能破坏核心结果

NanoBot 因统计异常丢失答案，Hermes 的 checkpoint 扫描报告高延迟，说明计费、诊断和保护机制也可能成为故障源。

**开发者参考**：将统计、展示和非关键维护任务与核心执行隔离；异常时优先保留已生成结果。

### ④ 智能体可信度取决于端到端确认

LobsterAI 的提醒“创建成功却未投递”、NanoBot 的重试成功仍显示失败，以及会话状态写入问题，揭示了不同层面的“成功”并不等价。

**开发者参考**：区分任务接受、执行完成、状态持久化、结果送达和界面确认，并提供可追踪标识。

### ⑤ 长期运行成本成为产品能力的一部分

归档压缩、截图 TTL、历史加载、提示词缓存等需求表明，用户正从短期试用转向常驻部署。

**开发者参考**：尽早设计配额、保留策略、后台清理和成本指标，避免功能增长持续侵蚀资源受限设备的体验。

### ⑥ 开源选型将更重视交付证据

本期大量变更停留在开放或已关闭 PR，用户难以确认实际安装版本是否包含修复。

**技术决策建议**：评估项目时，应优先检查 **关键场景测试、修复进入版本的记录、升级回滚能力和真实环境复测**，而不是只比较 PR 数或接入数量。

---

**结论**：OpenClaw 在本期体现出领先的工程活动规模和综合宿主覆盖面；Hermes、ZeroClaw 展现了较强的多代理与底层架构演进信号；NanoBot、CoPaw、LobsterAI 则在交互、桌面和业务流程中持续收敛。对选型者而言，最重要的分界不再只是“能做什么”，而是**能否在明确权限、可控资源和可恢复状态下，把任务可靠地交付给用户**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-04

> 项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)  
> 统计口径：所提供的过去 24 小时数据，条目时间均标注为 2026-12-03。33 条 PR 中仅展示了 20 条详情；`CLOSED` 不等于确认已合并，以下统一按“已关闭”描述，不将其视为已交付功能。

## 1. 今日速览

过去 24 小时，NanoBot 有 **3 条 Issue、33 条 PR 更新**，其中 2 条 Issue 已关闭，PR 中 1 条待合并、32 条已合并或关闭，开发活动较密集。可见工作主要集中在 **WebUI 交互打磨、会话管理、MCP 连接体验和后端复用**，呈现持续收敛产品体验的趋势。当前最值得关注的是：上游返回异常 token 用量数据时，系统可能丢弃已经生成的回复；对应修复 [PR #6964](https://github.com/HKUDS/nanobot/pull/6964) 仍处于开放状态。今日无新版本发布，整体可评价为“**开发活跃，但交付状态和回归质量仍需跟进**”。

## 2. 项目进展

### 会话管理：兼顾存储效率与跨设备连续性

- **归档历史压缩：[PR #6960](https://github.com/HKUDS/nanobot/pull/6960)，已关闭。**  
  提议在网关空闲时压缩归档会话中的模型消息、展示历史及 provider 状态，同时保留归档即时移出活跃列表、可撤销的行为。方向上有助于降低长期使用产生的历史数据存储负担，暂无量化收益。
- **跨设备保持活跃会话顺序：[PR #6950](https://github.com/HKUDS/nanobot/pull/6950)，已关闭。**  
  将活跃面板顺序与访问期限等状态交由网关维护，减少刷新、重连和多设备切换导致的列表重排，面向个人助手的持续使用场景。

### 工具执行结果：从“逐次调用”走向“最终成果”

- **每轮每个文件展示一份净差异：[PR #6949](https://github.com/HKUDS/nanobot/pull/6949)、[#6954](https://github.com/HKUDS/nanobot/pull/6954)，均已关闭。**  
  将同一轮内对同一文件的多次修改汇总展示，并移除冗余的逐次尝试入口，降低工具调用噪声。
- **正确显示 CLI 重试成功：[PR #6961](https://github.com/HKUDS/nanobot/pull/6961)，已关闭。**  
  改为按调用 ID 保留执行状态，避免相同命令先失败、后成功时，界面仍只呈现失败结果。

### MCP 与 WebUI：减少配置摩擦和界面干扰

- **MCP 代理修改自动生效：[PR #6956](https://github.com/HKUDS/nanobot/pull/6956)，已关闭。**  
  已有连接切换代理选项后，保存并后台重连；首次配置仍等待用户点击连接。
- **菜单定位与裁切修复：[PR #6963](https://github.com/HKUDS/nanobot/pull/6963)、[#6943](https://github.com/HKUDS/nanobot/pull/6943)，均已关闭。**  
  分别处理玻璃效果弹窗中的选择菜单错位，以及项目悬停子菜单被父容器裁切的问题。
- **聊天图片加载稳定性：[PR #6955](https://github.com/HKUDS/nanobot/pull/6955)，已关闭。**  
  为本地托管图片提前提供真实尺寸，减少慢加载导致的阅读位置跳动。

### 工程质量：复用逻辑，同时补齐测试有效性

- **前后端去重重构：[PR #6933](https://github.com/HKUDS/nanobot/pull/6933)、[#6959](https://github.com/HKUDS/nanobot/pull/6959)，均已关闭。**  
  涉及 provider 请求、会话存储、设置校验，以及聊天输入和凭据控件等重复实现。
- **网关启动路径优化：[PR #6930](https://github.com/HKUDS/nanobot/pull/6930)，已关闭。**  
  将 MCP OAuth SDK 加载推迟到需要时，减少未配置 MCP 场景下的非必要启动工作。
- **归档重试测试修正：[PR #6951](https://github.com/HKUDS/nanobot/pull/6951)，已关闭。**  
  原测试 mock 指向重构后已移除的私有方法，未真正触发预设失败；调整为在传输边界验证重试行为。

**进展判断：** 本轮主要是可靠性、可解释性和易用性的增量提升，而非新增大型智能体能力。由于缺少明确合并记录和发布说明，目前不能将这些已关闭 PR 全部计入实际交付。

## 3. 社区热点

| 话题 | 可见热度 | 背后的诉求 |
|---|---:|---|
| [异常 usage 导致回复丢失 #6929](https://github.com/HKUDS/nanobot/issues/6929) | 2 条评论、0 👍；所列 Issue 中最高 | 用户期望统计信息异常不影响核心回答交付，反映多模型网关兼容性需求。 |
| [通过 MCP 提供云端电脑 #6928](https://github.com/HKUDS/nanobot/issues/6928) | 0 评论、0 👍，已关闭 | 希望智能体具备真实浏览器、桌面和远程命令执行环境，又不直接控制本机。 |
| [远程连接弹窗菜单裁切 #6941](https://github.com/HKUDS/nanobot/issues/6941) | 0 评论、0 👍，已关闭 | 连接配置流程需要清晰可见、可点击，基础交互问题会直接影响接入体验。 |

**热度限制：** 所列 PR 评论数均为 `undefined`，不能据此判断哪些 PR 讨论最多；所有展示条目的点赞均为 0。因此，今天更明显的信号是**开发处理活跃**，而非大规模社区讨论。

## 4. Bug 与稳定性

以下按潜在用户影响排序，不替代项目自身优先级标签。

| 严重程度 | 问题与影响 | 状态及修复 |
|---|---|---|
| **高：核心回复交付受损** | [Issue #6929](https://github.com/HKUDS/nanobot/issues/6929)：缓存 token 数超过输入 token 数时，`LLMUsage.reported()` 抛出 `ValueError`，已生成回答被错误文本替代。 | Issue 开放；已有 **开放修复 [PR #6964](https://github.com/HKUDS/nanobot/pull/6964)**，拟在 Chat Completions 和 Responses 中舍弃不一致的缓存细分数据，保留回复。 |
| **中：测试未覆盖真实失败路径** | [PR #6951](https://github.com/HKUDS/nanobot/pull/6951)：归档重试测试仍 mock 已移除方法，导致预期失败未触发，并出现 CI 断言问题。 | 修复 PR 已关闭，是否合并需核实；不能据此断言生产归档重试本身失效。 |
| **中：执行结果展示误导** | [PR #6961](https://github.com/HKUDS/nanobot/pull/6961)：CLI 同命令重试成功后，聊天活动仍可能只显示失败。 | 修复 PR 已关闭，待确认交付。 |
| **中：连接配置入口可用性** | [Issue #6941](https://github.com/HKUDS/nanobot/issues/6941)：远程连接弹窗的 “Other ways” 下拉菜单被裁切，鼠标移出时跳动。 | Issue 已关闭；所给数据未明确指出直接对应的 fix PR，不能将其他菜单修复视为已验证解决。 |
| **低：布局与阅读体验** | 选择菜单错位、悬停子菜单裁切、图片加载引发位移。 | 相关 [#6963](https://github.com/HKUDS/nanobot/pull/6963)、[#6943](https://github.com/HKUDS/nanobot/pull/6943)、[#6955](https://github.com/HKUDS/nanobot/pull/6955) 均已关闭。 |

## 5. 功能请求与路线图信号

- **云端电脑是明确需求，但尚非确认路线图。**  
  [Issue #6928](https://github.com/HKUDS/nanobot/issues/6928) 描述了网站登录、网页操作、屏幕读取和异地命令执行场景。该 Issue 已关闭，缺少关闭原因及对应实现，不能据此认定项目将提供官方云电脑服务。

- **长期、多设备使用体验可能成为后续更新重点。**  
  [归档压缩 #6960](https://github.com/HKUDS/nanobot/pull/6960) 与 [跨设备会话顺序 #6950](https://github.com/HKUDS/nanobot/pull/6950) 表明，项目正在关注个人助手长期运行后的存储和会话连续性；能否进入下一版本需确认合并及发布安排。

- **工具操作的可读性与配置自动化是持续方向。**  
  [文件净差异 #6949](https://github.com/HKUDS/nanobot/pull/6949) 和 [MCP 代理自动生效 #6956](https://github.com/HKUDS/nanobot/pull/6956) 指向“减少用户理解和管理工具的成本”，比新增工具数量更偏向产品成熟度提升。

## 6. 用户反馈摘要

> 数据未提供评论正文，以下仅依据 Issue 描述提炼，不能视为评论共识。

- **不应让计费统计破坏已完成的任务。** [#6929](https://github.com/HKUDS/nanobot/issues/6929) 的核心痛点不是 token 数字不准，而是答案已经生成，却最终无法交付。
- **需要真实计算机能力，也需要环境隔离。** [#6928](https://github.com/HKUDS/nanobot/issues/6928) 反映了用户对浏览器与桌面操作的需求，以及不愿把本机控制权直接交给智能体的顾虑。
- **基础交互缺陷会阻断接入流程。** [#6941](https://github.com/HKUDS/nanobot/issues/6941) 显示，菜单裁切并非单纯视觉瑕疵，它影响用户发现和选择远程连接方式。

当前没有可验证的正向满意度反馈，也不宜将 Issue 关闭直接解释为用户满意。

## 7. 待处理积压与维护建议

**现有数据无法识别“长期未响应”积压：** 展示条目均为近期创建或更新，且缺少历史等待时长。以下是近期跟进项，而非长期积压判断。

1. **优先跟进回复丢失修复。**  
   [Issue #6929](https://github.com/HKUDS/nanobot/issues/6929) / [PR #6964](https://github.com/HKUDS/nanobot/pull/6964) 是当前唯一可见的开放问题与开放 PR。建议重点验证异常缓存细分被舍弃后，已生成回复仍可正常返回。

2. **核实关闭 PR 的实际落地情况。**  
   特别关注 [后端重构 #6933](https://github.com/HKUDS/nanobot/pull/6933) 与 [测试修正 #6951](https://github.com/HKUDS/nanobot/pull/6951)，确认合并状态、CI 结果及相关重试路径覆盖。

3. **补齐关闭 Issue 的可追踪结论。**  
   对 [菜单问题 #6941](https://github.com/HKUDS/nanobot/issues/6941) 标注修复关联，对 [云电脑需求 #6928](https://github.com/HKUDS/nanobot/issues/6928) 说明关闭原因，有助于区分已解决、重复、暂不计划或外部方案。

**总体健康度：开发活跃、体验收敛明显；当前最重要的质量关口，是确保辅助统计不破坏回答交付，并将密集重构转化为可验证的稳定性收益。**

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-04** ｜ [项目仓库](https://github.com/nousresearch/hermes-agent)

> **统计口径**：依据提供的过去 24 小时更新数据；所展示条目的创建、更新时间均为 2026-12-03。详细分析覆盖展示的 30 条 Issues 与 20 条 PR，而非全部更新记录。PR 的 `CLOSED` 状态不等同于已合并；评论正文及 PR 评论数未提供，以下不推断讨论内容或合并结果。

## 1. 今日速览

过去 24 小时，项目有 **50 条 Issue 更新、50 条 PR 更新**，开发与反馈活动密集；其中 46 条 Issue 处于新开/活跃状态，43 条 PR 待合并，评审与问题分流压力仍然较高。桌面端 Portal 重设计是当前最集中的反馈来源，涉及导航、设置、会话展示及测试适配，例如 [#163617](https://github.com/nousresearch/hermes-agent/issues/163617) 与 [#163649](https://github.com/nousresearch/hermes-agent/issues/163649)。核心运行层面则暴露了子代理审批、无人值守交互、上下文窗口与文件编辑保真问题，影响比单纯 UI 瑕疵更深。已有部分问题获得直接修复 PR，但仍待合并，例如 Telegram 引用上下文 [#163692](https://github.com/nousresearch/hermes-agent/pull/163692) 和定时任务更新 [#163688](https://github.com/nousresearch/hermes-agent/pull/163688)；当日无新版本发布，尚不能将这些变更视为已交付能力。

## 2. 项目进展

### 关闭 PR 所涉及的重要变更

全量概览显示 **7 条 PR 已合并/关闭**，展示样本中有以下 3 条关闭 PR。由于缺少合并标记，只能确认其已关闭：

| PR | 主要变更 | 价值与状态边界 |
|---|---|---|
| [#163684](https://github.com/nousresearch/hermes-agent/pull/163684) | 本地多个 Profile 共用 gateway ticket helper，以 Python runtime 与共享环境作为复用依据 | 面向本地多 Profile 连接链路的修复；标注 Windows，是否已进入主分支待确认 |
| [#163693](https://github.com/nousresearch/hermes-agent/pull/163693) | 为“新建群聊”使用独立聊天气泡加号图标 | 解决其与“新建智能体”入口难以区分的问题 |
| [#163682](https://github.com/nousresearch/hermes-agent/pull/163682) | 将 OpenShell 加入插件目录 | 提供以操作系统级策略限制文件、网站访问的沙箱集成方向；不能据关闭状态确认已上架 |

**进展判断**：可见关闭项以针对性修复和集成补充为主，尚无证据表明今日完成了大规模功能交付。更大范围的协议、安全及语音能力变更仍处于待合并阶段。

### 值得跟踪的在途工程改进

- **MCP 协议与架构升级**：[协议发现与重载改进 #163702](https://github.com/nousresearch/hermes-agent/pull/163702) 拟让 `auto` 优先采用 `server/discover`，保留旧初始化回退，并改进会话过期检测；[认证与运行时重构 #163698](https://github.com/nousresearch/hermes-agent/pull/163698) 则整合 OAuth、状态和运行模块。两者都尚未合并，应关注兼容性回归。
- **测试可维护性**：[共享测试夹具 #163691](https://github.com/nousresearch/hermes-agent/pull/163691) 提供 `fake_llm`、`hermes_home` 和 `fake_clock`，迁移 16 个测试文件并替换 269 处 mock，有望降低测试对内部实现的耦合。

## 3. 社区热点

可见 Issue 中最高评论数仅为 **2**，所有展示条目的 👍 均为 **0**，因此今日热点体现为“问题聚集”，而非高热度争论；PR 评论数缺失，无法进行互动排名。

| 话题 | 可见互动 | 背后诉求 |
|---|---:|---|
| [Telegram 引用消息上下文静默丢失 #163653](https://github.com/nousresearch/hermes-agent/issues/163653) | 2 条评论 | 用户回复“这个”等短语时，模型应知道存在无法恢复的引用，而不是直接猜测；已有待合并修复 [#163692](https://github.com/nousresearch/hermes-agent/pull/163692) |
| [编辑智能体展开高级设置后窗口与头像网格异常放大 #163640](https://github.com/nousresearch/hermes-agent/issues/163640) | 2 条评论 | 希望设置面板保持稳定布局，避免操作过程中界面突变 |
| [checkpoint 大目录扫描耗时 #163581](https://github.com/nousresearch/hermes-agent/issues/163581) | 1 条评论 | 用户需要保护性快照机制不拖慢每一轮工作，尤其是在 Windows/DrvFS 大目录场景 |
| [子代理转录希望在当前窗口打开 #163563](https://github.com/nousresearch/hermes-agent/issues/163563) | 1 条评论 | 多代理使用增加后，用户希望降低窗口碎片化和导航成本 |

## 4. Bug 与稳定性

以下按**潜在影响排序**，不代表官方优先级调整。多数核心条目原标签为 P2；“未见 fix PR”仅指展示样本中未发现对应修复。

### 优先关注：权限边界与执行安全

- **无人值守任务可能绕过敏感操作限制**：待合并的 [#163681](https://github.com/nousresearch/hermes-agent/pull/163681) 针对子进程调用 `hermes chat -q` 被误认作用户直接请求的路径；[#163680](https://github.com/nousresearch/hermes-agent/pull/163680) 针对 `git --git-dir=…/.git push` 的识别绕过，并涉及 release 编辑限制。建议优先评审并验证不同命令写法及嵌套调用。**已有修复 PR，均 OPEN。**
- **子代理无法继承父代理审批路由**：[API server 委派任务 #163701](https://github.com/nousresearch/hermes-agent/issues/163701) 中，父代理可请求手动批准，子代理却被当作无人值守执行而失败。**未见对应 fix PR。**

### 高影响：文件保真、会话一致性与任务阻塞

| 问题 | 影响 | 修复进度 |
|---|---|---|
| [patch 模糊匹配改写未修改的上下文 #163683](https://github.com/nousresearch/hermes-agent/issues/163683) | 非目标内容的原始字节可能丢失，影响代码修改可信度 | 未见 fix PR |
| [远程客户端重复投递排队消息 #163705](https://github.com/nousresearch/hermes-agent/issues/163705) | 同一用户消息在后续回复后反复送达，存在重复执行任务的风险 | 未见 fix PR |
| [聚合器单路由限制被持久化为模型上下文窗口 #163662](https://github.com/nousresearch/hermes-agent/issues/163662) | 报告称窗口由 1M 缩至 100K，随后触发自动重置 | 未见 fix PR |
| [Webhook 暴露无法回答的 clarify 工具 #163690](https://github.com/nousresearch/hermes-agent/issues/163690) | 单向调用进入等待用户回复状态，阻塞自动化流程 | 未见 fix PR |
| [checkpoint 扫描约 5 万项耗时 108 秒 #163581](https://github.com/nousresearch/hermes-agent/issues/163581) | 拒绝快照前仍付出高扫描成本，且可能每轮重复 | 未见 fix PR |
| [更新 cron 时空 prompt 覆盖已有内容 #163663](https://github.com/nousresearch/hermes-agent/issues/163663) | 修改调度时误清空任务提示词并导致校验失败 | [#163688](https://github.com/nousresearch/hermes-agent/pull/163688) 待合并 |

### 兼容性与桌面端回归

- **MCP 交互请求被无条件拒绝**：[Codex runtime #163696](https://github.com/nousresearch/hermes-agent/issues/163696) 即使在 `approvals.mode: off` 下也拒绝外部 MCP elicitation；**未见对应 fix PR**。
- **Linux 智能体聊天无法打开**：[Bot Chat registry 参数错误 #163616](https://github.com/nousresearch/hermes-agent/issues/163616) 报告同类操作在 macOS 正常；**未见对应 fix PR**。
- **桌面会话展示可靠性**：[长时间主进程停顿后已持久化回复从转录中消失 #163678](https://github.com/nousresearch/hermes-agent/issues/163678)、[oneshot 静默 45 秒后误报无回复 #163619](https://github.com/nousresearch/hermes-agent/issues/163619)，均未见对应修复。前者尚不能据此认定底层数据已丢失。
- **测试覆盖落后于默认界面**：[11 个 E2E 用例仍依赖经典 shell 选择器 #163649](https://github.com/nousresearch/hermes-agent/issues/163649)，可能削弱 Portal 默认界面的回归保障；**未见对应 fix PR**。

另有 [patch 混合换行符被统一改写 #163671](https://github.com/nousresearch/hermes-agent/issues/163671) 和 [Nix patchelf 补丁不兼容 #163584](https://github.com/nousresearch/hermes-agent/issues/163584) 已关闭，但未提供关闭原因及关联修复，不能直接认定已解决。

## 5. 功能请求与路线图信号

- **实时语音是较明确的候选方向**：[Grok Voice Agent API #163685](https://github.com/nousresearch/hermes-agent/pull/163685) 已有实现 PR，默认关闭实时模式。具备进入后续版本的基础，但尚无合并或发布时间承诺。
- **模型与插件生态持续扩张**：[Waveformer #163704](https://github.com/nousresearch/hermes-agent/pull/163704)、[Infer #163697](https://github.com/nousresearch/hermes-agent/pull/163697) 提交模型提供商目录接入；这些是集成提案，不应理解为核心已正式支持。
- **多代理界面需要更一致的导航与身份提示**：[子代理转录窗口内打开 #163563](https://github.com/nousresearch/hermes-agent/issues/163563) 与 [详情面板缺少选中标记、标题 #163562](https://github.com/nousresearch/hermes-agent/issues/163562) 指向同一需求：让用户明确“正在查看、控制哪一个子代理”。尚未见直接实现 PR。
- **桌面信息密度与工具管理正在调整**：[更安静、少边框的工具调用样式 #163633](https://github.com/nousresearch/hermes-agent/issues/163633) 是用户需求；[Plugins & skills 双行页头 #163679](https://github.com/nousresearch/hermes-agent/pull/163679) 则是已提交的相关界面改进，但并非该样式请求的直接修复。
- **Portal 订阅经自定义 harness 路由**：[需求 #163655](https://github.com/nousresearch/hermes-agent/issues/163655) 已关闭。缺少关闭解释，无法判断是被拒绝、重复需求还是已有其他实现。

## 6. 用户反馈摘要

**以下来自 Issue 标题与正文摘要，而非评论原文；目前无法提炼可核验的满意度评价或评论共识。**

- **“不要静默猜测，也不要误报失败。”** Telegram 引用丢失和 oneshot 超时提示说明，用户需要系统清楚表达“上下文不可恢复”与“任务仍在运行”的区别。参见 [#163653](https://github.com/nousresearch/hermes-agent/issues/163653)、[#163619](https://github.com/nousresearch/hermes-agent/issues/163619)。
- **“自动化应理解自己是否有交互通道。”** Webhook 等无人值守场景不能等待不可达的澄清回复，交互式子代理又不应失去审批能力。参见 [#163690](https://github.com/nousresearch/hermes-agent/issues/163690)、[#163701](https://github.com/nousresearch/hermes-agent/issues/163701)。
- **“工具只能改我要求改的内容。”** patch 的换行符与模糊匹配报告凸显用户对小范围、可审查 diff 的依赖。参见 [#163671](https://github.com/nousresearch/hermes-agent/issues/163671)、[#163683](https://github.com/nousresearch/hermes-agent/issues/163683)。
- **“重设计不能牺牲基本可达性。”** 能力列表无法滚动、导航缺少返回控制等问题，已超出视觉偏好，影响功能访问。参见 [#163703](https://github.com/nousresearch/hermes-agent/issues/163703)、[#163618](https://github.com/nousresearch/hermes-agent/issues/163618)。

## 7. 待处理积压与维护建议

**当前数据不能识别长期未响应积压**：可见条目均创建于 2026-12-03，也没有首次响应时间和完整评论记录。“0 评论”不能等同于长期无人处理。

建议建立以下短期跟踪队列：

1. **优先完成安全补丁评审与回归验证**：[#163681](https://github.com/nousresearch/hermes-agent/pull/163681)、[#163680](https://github.com/nousresearch/hermes-agent/pull/163680)。
2. **为文件与会话一致性问题指定负责人**：patch 原始字节保留 [#163683](https://github.com/nousresearch/hermes-agent/issues/163683)、重复消息 [#163705](https://github.com/nousresearch/hermes-agent/issues/163705)、上下文窗口误持久化 [#163662](https://github.com/nousresearch/hermes-agent/issues/163662)。
3. **统一交互能力与审批模型**：联合排查子代理审批 [#163701](https://github.com/nousresearch/hermes-agent/issues/163701)、MCP elicitation [#163696](https://github.com/nousresearch/hermes-agent/issues/163696)、Webhook clarify [#163690](https://github.com/nousresearch/hermes-agent/issues/163690)。
4. **补齐 Portal 回归测试再扩大界面变更**：优先处理默认 shell 与 E2E 选择器脱节 [#163649](https://github.com/nousresearch/hermes-agent/issues/163649)。

**健康度结论**：项目呈现“开发活跃、反馈细致、部分修复响应及时，但评审与稳定性收敛压力较高”的状态。下一阶段的关键不是增加更多入口，而是确保权限边界、消息与文件一致性，以及桌面重设计的核心操作链路可靠。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-04｜统计范围：所提供的过去 24 小时数据，条目更新时间均为 2026-12-03**

> **数据说明**：项目标识为 `qwibitai/nanoclaw`，但本批 Issue/PR 均指向 `nanocoai/nanoclaw`，下文链接按条目提供的仓库生成。两条 PR 仅标记为 `CLOSED`，无法确认是否合并；PR 评论数为 `undefined`，不计作零评论。

## 1. 今日速览

过去 24 小时共更新 **1 条 Issue、6 条 PR**，其中 4 条 PR 待处理、2 条已关闭，无新版本发布，属于**中等规模、偏维护型的活跃窗口**。工作重点集中在依赖安全与加固镜像、Agent 启动稳定性，以及多会话上下文和日志可读性，而非新增功能，参见 [#4630](https://github.com/nanocoai/nanoclaw/pull/4630)、[#4628](https://github.com/nanocoai/nanoclaw/pull/4628)、[#4626](https://github.com/nanocoai/nanoclaw/pull/4626)、[#4627](https://github.com/nanocoai/nanoclaw/pull/4627)。新增的 Claude 会话故障值得优先排查：一次安全拒答后，对话据报需通过 `/clear` 才能恢复，且当前仍未完成分诊（[#4625](https://github.com/nanocoai/nanoclaw/issues/4625)）。整体呈现持续维护与自动化镜像更新的积极信号，但尚不能从本批数据确认修复已合入或交付用户。

## 2. 项目进展

### 已关闭的重要 PR

| PR | 主要内容 | 对项目的意义与状态边界 |
|---|---|---|
| [#4630：升级 cross-spawn 7.0.6 → 7.1.2](https://github.com/nanocoai/nanoclaw/pull/4630) | 针对发布镜像扫描报告的 `CVE-2026-137199`，处理宿主项目及容器 Agent 锁文件中的传递依赖 | 覆盖开发依赖与 Agent 容器供应链两个位置。**已关闭，但不能确认已合并或已消除发布镜像中的风险** |
| [#4626：仅在消息引用时使用跨会话上下文](https://github.com/nanocoai/nanoclaw/pull/4626) | 面向 Slack 私信多线程场景，调整 Agent 使用其他会话上下文的规则 | 意在减少无关线程内容干扰当前回答。**已关闭，无法确认最终落地方式** |

### 待合并进展

- **启动可靠性**：[#4628](https://github.com/nanocoai/nanoclaw/pull/4628) 尝试修复 OpenCode 新容器首次连接时，后台插件安装阻塞事件循环、导致首轮交互失败的问题。
- **可观测性**：[#4627](https://github.com/nanocoai/nanoclaw/pull/4627) 为每条宿主日志增加日期，解决跨多日留存日志中“旧错误看起来像刚发生”的问题。
- **镜像加固**：机器人提交了两个基于 `v2026.11.0` 的加固镜像更新，分别为 [#4624：0627 构建](https://github.com/nanocoai/nanoclaw/pull/4624) 和 [#4629：1047 构建](https://github.com/nanocoai/nanoclaw/pull/4629)。二者均仍开放，尚不能认定后者已经替代前者。

**进展判断**：本窗口主要推进运行可靠性与运维质量，未显示可确认交付的新功能；实际推进幅度仍取决于关闭 PR 的合并结果及开放 PR 的后续验证。

## 3. 社区热点

**当前数据不足以形成可信的“讨论热度榜”**：唯一 Issue 为 0 评论、0 点赞；全部 PR 点赞为 0，评论数缺失。以下是值得关注的议题，而非已获高互动验证的社区热点。

| 关注议题 | 对应条目 | 背后的诉求 |
|---|---|---|
| 安全拒答后的会话恢复 | [Issue #4625](https://github.com/nanocoai/nanoclaw/issues/4625) | 用户需要拒答只影响当前请求，而不是让整个聊天持续不可用 |
| 多线程助手的上下文边界 | [PR #4626](https://github.com/nanocoai/nanoclaw/pull/4626) | 既保留跨会话记忆的价值，又避免不相关内容干扰当前线程 |
| 新容器首次交互可靠性 | [PR #4628](https://github.com/nanocoai/nanoclaw/pull/4628) | 用户期望 Agent 启动后即可响应，不应被后台初始化拖垮 |
| 发布镜像安全 | [PR #4630](https://github.com/nanocoai/nanoclaw/pull/4630) | 安全扫描发现的依赖风险需要在锁文件、构建镜像和最终交付之间形成闭环 |

## 4. Bug 与稳定性

以下按**潜在用户影响**排序，属于分析性优先级，并非项目官方严重等级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | **Claude 安全拒答后会话持续异常**：报告环境为 Linux、NanoClaw `v2026.11.0`，场景为 WhatsApp 群聊；一次 Opus 5.5 安全拦截后，聊天需有人发送 `/clear` 才能恢复。影响会话连续性，但根因及影响范围尚未确认。[#4625](https://github.com/nanocoai/nanoclaw/issues/4625) | `OPEN`，标记 `triage/unresolved`；**本批数据未见对应 fix PR** |
| **高，安全影响待核实** | **cross-spawn 依赖漏洞告警**：扫描在两份锁文件对应的依赖链中发现 `7.0.6`；PR 说明修复版本为 `7.1.0` / `6.0.7`。未提供利用条件或实际受影响程度。[#4630](https://github.com/nanocoai/nanoclaw/pull/4630) | **有修复 PR，已关闭**；需确认是否合并及镜像是否重建 |
| **中高** | **OpenCode 新容器首轮交互失败**：`opencode serve 1.18.25` 在客户端连接后安装插件，阻塞事件循环并影响首轮执行。[#4628](https://github.com/nanocoai/nanoclaw/pull/4628) | **有 fix PR，待合并** |
| **中低** | **日志缺少日期导致故障时间误判**：长期留存日志只有时分秒，容易将历史错误误认为当前故障。[#4627](https://github.com/nanocoai/nanoclaw/pull/4627) | **有 fix PR，待合并** |

## 5. 功能请求与路线图信号

本批数据**没有明确的新功能请求**，下一阶段信号更偏向质量改进：

- **会话恢复能力**：[#4625](https://github.com/nanocoai/nanoclaw/issues/4625) 暴露出拒答后的恢复需求，值得关注是否出现自动恢复或更清晰的恢复提示方案；目前尚无实施 PR，不能视为既定路线图。
- **上下文使用更克制**：[#4626](https://github.com/nanocoai/nanoclaw/pull/4626) 表明维护工作关注多线程个人助手的回答相关性，但是否进入下一版本仍需确认合并状态。
- **启动与排障体验优化**：[#4628](https://github.com/nanocoai/nanoclaw/pull/4628)、[#4627](https://github.com/nanocoai/nanoclaw/pull/4627) 已有具体实现提案，较纯需求更接近可交付状态，但尚无发布承诺。
- **基础版本内的镜像维护**：[#4624](https://github.com/nanocoai/nanoclaw/pull/4624)、[#4629](https://github.com/nanocoai/nanoclaw/pull/4629) 显示正在为 `v2026.11.0` 更新加固镜像，**不等同于新的正式版本发布**。

## 6. 用户反馈摘要

**没有可供提炼的 Issue 评论内容**；以下仅来自 Issue 正文与 PR 描述，不代表广泛用户共识。

- **群聊需要故障隔离**：WhatsApp 用户的一次请求触发拒答后，整个聊天需要人工清理才能恢复，核心痛点是会话可用性，而非拒答本身。[#4625](https://github.com/nanocoai/nanoclaw/issues/4625)
- **个人助手需要明确的线程边界**：Slack 私信中的每个线程是独立会话，但其他线程的近期消息会被作为上下文带入，提示存在回答被无关历史干扰的风险。[#4626](https://github.com/nanocoai/nanoclaw/pull/4626)
- **排障信息需要完整时间语义**：日志修复说明中明确提到曾将旧错误误读为当前错误，反映日期缺失会直接增加排查成本。[#4627](https://github.com/nanocoai/nanoclaw/pull/4627)

本批数据未提供明确的满意度反馈，也不足以判断问题是否具有普遍性。

## 7. 待处理积压

**无法确认长期积压**：所列条目均于 2026-12-03 创建并更新，缺少历史数据，不能将其判定为长期未响应。建议优先跟踪：

1. **完成会话故障分诊**：为 [#4625](https://github.com/nanocoai/nanoclaw/issues/4625) 确认复现条件、影响范围与恢复机制；当前无评论且仍未解决。
2. **确认安全修复闭环**：核实 [#4630](https://github.com/nanocoai/nanoclaw/pull/4630) 的关闭原因及是否进入最终镜像，避免将“关闭”误报为“已修复交付”。
3. **明确镜像更新取舍**：核对 [#4624](https://github.com/nanocoai/nanoclaw/pull/4624) 与 [#4629](https://github.com/nanocoai/nanoclaw/pull/4629) 的差异、适用版本及替代关系。
4. **验证首轮交互修复**：优先验证 [#4628](https://github.com/nanocoai/nanoclaw/pull/4628) 对新容器首次请求的改善，再推进交付。

**健康度结论**：项目有持续维护和安全加固活动，但当前最重要的观察点是**会话故障能否及时分诊，以及已有修复能否形成可验证的发布闭环**；现有数据不足以评估长期响应效率或缺陷收敛趋势。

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
**日期：2026-12-04｜统计范围：所提供的过去 24 小时 GitHub 更新**

> **数据口径**：本批记录的创建、更新时间均为 2026-12-03。PR 的 `CLOSED` 状态无法区分“已合并”与“关闭未合并”，以下不将其直接视为已落地主干；PR 评论数缺失，Issue 仅提供正文摘要，未提供评论内容。

## 1. 今日速览

过去 24 小时共有 **2 条 Issue、13 条 PR 更新**，其中 12 条 PR 已关闭、1 条仍开放，工程活动较活跃，但社区讨论量有限。工作重点集中在**远程执行可靠性、连接器授权与消息投递、桌面打包稳定性**，体现出对端到端可用性的持续补强。新增的兼容决策模型 PR 有望降低对固定模型 ID 的依赖，但目前尚待合并。用户侧则暴露出 DSH Web 插件入口缺失和账号禁用后申诉受阻两类可用性问题；本期无新版本发布，尚不能据此确认修复已交付用户。

## 2. 项目进展

### 远程执行：密集处理回合恢复与状态一致性

远程相关 PR 包括：

- [#3286](https://github.com/netease-youdao/LobsterAI/pull/3286)：处理仅有名称的子智能体激活场景下的回合恢复。
- [#3283](https://github.com/netease-youdao/LobsterAI/pull/3283)：针对空闲任务结算后的回合结果保留。
- [#3282](https://github.com/netease-youdao/LobsterAI/pull/3282)：涉及策略提示回合修复与旧输入围栏恢复。

以上均已关闭，但缺少正文与合并信息，具体机制和验证范围无法确认。另有多条远程应用及 DSH 远程连接 PR 关闭，例如 [#3284](https://github.com/netease-youdao/LobsterAI/pull/3284)、[#3276](https://github.com/netease-youdao/LobsterAI/pull/3276)。整体信号是：**远程能力仍处于密集完善阶段，异常恢复和状态一致性是当前重点**，不能仅凭 PR 数量推断新增功能规模。

### 连接器：补齐授权闭环与消息交付

- **企查查授权与市场页签**：[PR #3285](https://github.com/netease-youdao/LobsterAI/pull/3285) 将六项数据服务整合到一个应用内授权窗口，逐服务校验后保存配置，并增加成功页、引擎同步失败提示及“市场/已安装”区分。
- **授权恢复与 IM 图片发送**：[PR #3277](https://github.com/netease-youdao/LobsterAI/pull/3277) 为企微授权过期增加恢复入口，改善连接检查与取消重装流程，同时修复企业微信、飞书、钉钉的本地图片识别及媒体发送。

两项 PR 均已关闭。其价值主要在于减少“已安装但不可用”“授权失败后无从恢复”等使用断点；是否已合并、相关 CI 是否通过，当前数据未说明。

### 定时任务：修复泡泡群提醒的实际投递

[PR #3279](https://github.com/netease-youdao/LobsterAI/pull/3279) 针对“回复已创建，但任务保存为不投递”以及成员标记被当作普通文字发送的问题，补充群、机器人实例与接收成员信息，并使用原生 @ 字段。桌面编辑器也增加群成员配置与详情展示，长消息分段时避免重复提醒。该 PR 已关闭，是本期最直接影响日常自动化可信度的修复之一。

### 桌面交付：解除固定 Worker 数量限制

[PR #3280](https://github.com/netease-youdao/LobsterAI/pull/3280) 通过通配符解包远程 Worker，并按清单验证解包标记与文件大小，移除固定 8 个 Worker 的限制；同时新增文件缺失、截断等 ASAR 打包回归测试。该 PR 已关闭，改进重点是**降低远程能力扩展时的构建与打包回归风险**。

**整体判断**：本期更像一轮“稳定性与可交付性补强”，而非已发布的大功能升级。连接器、定时任务和打包改动较具体；远程功能因摘要不足，进展幅度仍需结合合并记录、测试结果和后续发行说明确认。

## 3. 社区热点

现有数据中，两条 Issue 均为 **1 条评论、0 个 👍**，并列讨论最活跃；PR 评论数未知，无法进行完整热度排名。

| 话题 | 活跃度 | 背后诉求 |
|---|---:|---|
| [#3289：DSH Web 视图入口消失](https://github.com/netease-youdao/LobsterAI/issues/3289) | 1 评论，0 👍 | 插件安装与能力发现应形成闭环，不能只有本地服务而没有桌面入口。 |
| [#3288：账号禁用申诉](https://github.com/netease-youdao/LobsterAI/issues/3288) | 1 评论，0 👍 | 登录被阻断后，仍应提供可操作的申诉路径及身份定位方式。 |

这两项问题都不是“智能体能力不够”，而是**能力和服务能否真正触达用户**的问题。样本量较小，不能据此推断广泛用户趋势。

## 4. Bug 与稳定性

以下按使用阻断程度排序；这是日报建议优先级，并非项目官方定级。

| 优先级 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **高：账户级阻断** | [#3288](https://github.com/netease-youdao/LobsterAI/issues/3288)：用户报告网页端、客户端均无法登录，也无法进入页面获取 UID。是否属于误封尚未核实。 | 未见关联 fix PR；可能需要账号支持或风控核查，而非代码修复。 |
| **高：特定插件不可达** | [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)：DSH Web 服务已有本地启动日志，但桌面无入口，仅 Web 视图插件无法从界面访问。 | 未见明确对应 fix PR；不能将远程连接 PR 视为该问题的修复。 |
| **高：自动化执行失信** | [#3279](https://github.com/netease-youdao/LobsterAI/pull/3279)：泡泡提醒提示创建成功却不投递，旧任务 @ 成员失效。 | 已有修复 PR，状态为 CLOSED；合并及发布情况待核实。 |
| **中高：构建交付阻断** | [#3280](https://github.com/netease-youdao/LobsterAI/pull/3280)：新增远程 Worker 后触发打包校验失败。 | 已有修复 PR，状态为 CLOSED，并包含打包回归测试。 |
| **中：连接器与消息异常** | [#3277](https://github.com/netease-youdao/LobsterAI/pull/3277)：授权过期恢复困难、IM 图片发送异常。 | 已有修复 PR，状态为 CLOSED，摘要提及相关回归用例。 |
| **待确认影响范围** | 远程回合恢复及结果保留问题，见 [#3286](https://github.com/netease-youdao/LobsterAI/pull/3286)、[#3283](https://github.com/netease-youdao/LobsterAI/pull/3283)、[#3282](https://github.com/netease-youdao/LobsterAI/pull/3282)。 | 均有 CLOSED PR，但缺少复现、测试和合并信息。 |

本批数据未出现明确的崩溃报告。稳定性建设的积极信号是部分修复附带回归测试，但这不等于 CI 已通过或用户端问题已消除。

## 5. 功能请求与路线图信号

- **兼容决策模型配置是最明确的待合并增量。**  
  [PR #3287](https://github.com/netease-youdao/LobsterAI/pull/3287) 允许按渠道配置模型 ID 与 API Key，支持模型列表拉取及当前配置草稿测试，解决自定义接口仍固定发送 `jev-latest`、无法使用 Clef 等兼容模型的问题。若合并并完成验证，这是后续版本值得关注的功能，但目前没有发布时间承诺。

- **恢复 DSH Web 入口具备明确用户需求。**  
  [Issue #3289](https://github.com/netease-youdao/LobsterAI/issues/3289) 更接近功能可达性的回归修复，而非全新需求；现有数据未显示已进入开发。

- **远程执行与连接器体验仍是持续投入方向。**  
  [#3286](https://github.com/netease-youdao/LobsterAI/pull/3286)、[#3285](https://github.com/netease-youdao/LobsterAI/pull/3285)、[#3277](https://github.com/netease-youdao/LobsterAI/pull/3277) 表明维护重点不仅是扩展接入，也包括恢复流程和实际交付可靠性。这是工程方向信号，不构成正式路线图承诺。

## 6. 用户反馈摘要

**由于未提供评论正文，以下仅提炼 Issue 发起者的描述，不推断评论中的态度或维护者答复。**

- **“服务已启动，但用户找不到入口。”**  
  [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289) 反映桌面插件场景中的发现性缺口：用户需要直接打开 Web 插件界面，而非自行查找日志地址。

- **“账号受限后，连申诉所需信息也无法获取。”**  
  [#3288](https://github.com/netease-youdao/LobsterAI/issues/3288) 显示登录阻断与 UID 获取路径存在冲突。用户需要一个不依赖成功登录的支持流程。

本期没有明确的正向满意度反馈，也没有足够信息判断问题是否已获回应或解决。

## 7. 待处理积压

**无法识别长期积压**：两条 Issue 和唯一开放 PR 均在 2026-12-03 创建，数据不足以判定长期未响应或维护延迟。建议关注以下短期待办：

1. **确认 DSH Web 入口问题的责任模块与修复计划**：补充受影响插件范围及临时访问指引，避免安装成功后仍不可用。见 [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)。
2. **为账号申诉提供不依赖登录的处理路径**：优先完成身份核验与原因确认，避免在公开 Issue 中索取敏感账户信息。见 [#3288](https://github.com/netease-youdao/LobsterAI/issues/3288)。
3. **评审兼容决策模型 PR**：重点核验渠道默认值、模型发现路径、旧配置兼容性及测试行为。见 [#3287](https://github.com/netease-youdao/LobsterAI/pull/3287)。
4. **补齐关闭 PR 的交付可追踪性**：尤其对提醒投递和打包修复，明确合并状态、测试结果及进入的发行版本。见 [#3279](https://github.com/netease-youdao/LobsterAI/pull/3279)、[#3280](https://github.com/netease-youdao/LobsterAI/pull/3280)。

**健康度结论**：工程活动较活跃，且有针对实际使用断点的修复与回归测试投入；主要观察风险是用户阻断问题的响应闭环，以及“PR 已关闭”到“修复已发布”的交付透明度。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报｜2026-12-04

## 1. 今日速览

Moltis 本期活动以问题反馈为主：数据概览记录过去 24 小时有 **2 条 Issue 更新、0 条 PR 更新、0 个新版本**，整体可见活跃度偏低。两条开放 Issue 分别涉及 **Matrix 一对一私聊中的工具使用**与 **`openai-codex` 提示词缓存命中率**，指向渠道权限体验和模型调用效率。当前未见可关联的修复 PR，也没有可确认的合并交付，问题是否已进入处理阶段尚不明确。需要注意，所列 Issue 的更新时间分别为 12 月 3 日和 12 月 2 日，与“过去 24 小时更新”口径存在差异，以下将其作为本期提供的最新反馈分析，而不全部认定为今日新增。  
[项目仓库](https://github.com/moltis-org/moltis) · [Issues](https://github.com/moltis-org/moltis/issues)

## 2. 项目进展

**本期没有可确认的 PR 交付进展。** 数据中未提供新增、更新、合并或关闭的 PR，因此无法确认今天推进了哪些功能或修复，也不宜据此判断代码开发已经停滞。

当前可见进展主要是暴露了两项具体问题，为后续缺陷分诊提供输入；尚无证据表明它们已进入实现或验证阶段。  
[PR 列表](https://github.com/moltis-org/moltis/pulls) · [#1333](https://github.com/moltis-org/moltis/issues/1333) · [#1332](https://github.com/moltis-org/moltis/issues/1332)

## 3. 社区热点

| 议题 | 互动情况 | 背后诉求 |
|---|---|---|
| [#1333：Matrix 直接聊天分类与私聊工具使用](https://github.com/moltis-org/moltis/issues/1333) | 1 条评论，0 👍；本期相对最活跃 | 用户希望正确保留一对一 DM 的 direct-chat 分类，使操作员能够在私聊中使用工具。核心诉求是渠道上下文与权限判断保持一致。 |
| [#1332：`openai-codex` 缓存几乎不命中](https://github.com/moltis-org/moltis/issues/1332) | 0 条评论，0 👍 | 用户期望同一智能体回合内、前缀相同的连续调用能够利用提示词缓存，关注点是调用效率及潜在成本。 |

**热度判断：** 两条反馈的互动量均较低，尚不足以证明存在大范围共性故障；但它们都触及智能体的实际执行链路，值得优先复现，而非仅按评论数排序处理。

## 4. Bug 与稳定性

以下为基于已提供描述的**初步影响排序**，并非维护者确认的严重等级。

| 优先级 | 问题与影响 | 当前状态 | 是否已有 fix PR |
|---|---|---|---|
| **较高：功能可用性** | [#1333](https://github.com/moltis-org/moltis/issues/1333)：标题指向 Matrix 一对一 DM 分类未被保留，可能影响操作员在该场景下使用工具。需确认复现条件及受影响范围。 | OPEN；1 条评论 | 所提供数据中未见 |
| **中等：性能与成本风险** | [#1332](https://github.com/moltis-org/moltis/issues/1332)：报告称 `openai-codex` 未发送 `prompt_cache_key`，在所述 `gpt-6.2` 模型上缓存几乎不命中；即使同一回合内相隔数秒、请求前缀相同也会出现。缓存失效可能增加延迟和成本，但尚无量化数据。 | OPEN；0 条评论 | 所提供数据中未见 |

本期没有提供崩溃、数据丢失或安全漏洞报告；这仅表示当前样本未涉及，不能据此推断项目不存在此类问题。  
[Bug 列表](https://github.com/moltis-org/moltis/issues?q=is%3Aissue%20is%3Aopen%20label%3Abug)

## 5. 功能请求与路线图信号

本期**没有独立的新功能请求**，两项反馈均以 Bug 形式提出，但透露出两个产品优先方向：

- **Matrix 渠道的上下文与权限一致性。** 用户不仅需要私聊接入，也希望在正确识别的一对一会话中完成工具操作。后续值得关注是否出现分类信息保留、权限判断及相关测试的修复。当前没有证据表明下一版本会包含该修复。  
  [#1333](https://github.com/moltis-org/moltis/issues/1333)
- **Provider 层对模型缓存能力的适配。** 智能体单回合多次调用会放大缓存行为的重要性；该反馈提示需要核对请求参数、缓存命中统计和模型接口约定。由于未见关联 PR，暂无法判断是否会纳入下一版本。  
  [#1332](https://github.com/moltis-org/moltis/issues/1332)

## 6. 用户反馈摘要

> 数据未提供 Issue 评论正文，因此以下仅提炼标题和问题描述中的用户痛点，不代替评论观点，也不推断整体满意度。

- **使用场景：在 Matrix 私聊中直接执行工具任务。** 反馈显示，用户需要的不只是文本对话，还包括操作员在一对一 DM 内使用工具；会话分类问题可能阻碍这一工作流。  
  [#1333](https://github.com/moltis-org/moltis/issues/1333)
- **使用场景：一个智能体回合内连续调用模型。** 缓存问题报告给出了较具体的条件：相同指令、相同且已排序的工具列表、仅追加的历史记录，以及秒级间隔的后续调用。用户的不满集中在“看似满足缓存复用条件，却几乎无法命中”的落差；这些条件也有助于维护者设计复现测试。  
  [#1332](https://github.com/moltis-org/moltis/issues/1332)

## 7. 待处理积压

**现有数据不足以识别长期未响应的重要积压。** 两条 Issue 均为近期创建，且没有提供完整历史、维护者回复或指派信息，不能将其认定为长期无人处理。

建议维护者近期关注：

- **[#1333](https://github.com/moltis-org/moltis/issues/1333)：** 确认唯一评论是否已补充复现信息，明确 direct-chat 分类在哪个环节丢失，以及工具使用受限的具体条件。
- **[#1332](https://github.com/moltis-org/moltis/issues/1332)：** 当前显示 0 条评论，建议先核实 `prompt_cache_key` 的发送情况与缓存命中指标，并索取脱敏请求信息，以区分参数适配问题和服务端缓存行为。

**健康度结论：** 本期呈现“有具体缺陷反馈、缺少可见修复交付”的状态。短期最值得跟踪的是这两项问题能否完成复现、获得维护者确认并关联修复 PR，而非仅观察 Issue 数量变化。  
[开放 Issues](https://github.com/moltis-org/moltis/issues?q=is%3Aissue%20is%3Aopen) · [开放 PR](https://github.com/moltis-org/moltis/pulls?q=is%3Apr%20is%3Aopen)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期：2026-12-04｜统计范围：所提供的过去 24 小时 GitHub 更新**

> **数据口径**：项目名称按 CoPaw 展示；本批数据的 Issue、PR 和 Release 链接均指向 `agentscope-ai/QwenPaw`，下文沿用实际链接，不推断仓库命名关系。事件时间主要标为 2026-12-03。PR 的 `CLOSED` 不等同于已合并；评论正文、完整发布说明及合并记录未提供，因此相关结论均作限定。

## 1. 今日速览

过去 24 小时，项目有 **8 条 Issue 更新、22 条 PR 更新及 1 个 Beta 版本发布**，开发活跃度较高，工作重心集中在稳定性修复、控制台体验和发布链路收尾。[版本与发布验证](https://github.com/agentscope-ai/QwenPaw/issues/9045)是当日重要主线，同时已有[下一轮 `2.3.1b3` 版本准备 PR](https://github.com/agentscope-ai/QwenPaw/pull/9047)。

用户侧暴露出 NAS 运行卡顿、PPT 自动化干扰其他文档、长期运行缓存不清理等问题，表明个人助手在**常驻部署、资源治理和桌面操作边界**上仍有改进空间。[NAS 反馈](https://github.com/agentscope-ai/QwenPaw/issues/9056)是本批数据中评论最多的 Issue，但仅有 2 条评论，尚不能视为广泛共识。

整体健康度可概括为：**修复活动积极，但验证压力仍在**。流式工具调用、飞书连接恢复等关键修复仍待合并，Beta 安装验证 Issue 也仍处于开放状态。[流式调用修复](https://github.com/agentscope-ai/QwenPaw/pull/9052)｜[飞书修复](https://github.com/agentscope-ai/QwenPaw/pull/9048)

## 2. 版本发布

### v2.3.1-beta.2：修复导向的预发布版本
[Release 页面](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2)

**已知更新内容：**
- **插件可观测性**：记录 RPC 请求处理器中未处理的错误，改善故障诊断。[PR #8818](https://github.com/agentscope-ai/QwenPaw/pull/8818)
- **控制台稳定性**：防止工具配置刷新循环。[PR #8862](https://github.com/agentscope-ai/QwenPaw/pull/8862)
- 发布摘要还有一条以 `test: stop leaki…` 开头的变更，但内容被截断，无法可靠说明其完整作用。[完整发布页](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2)

**发布链路与验证：**
- 发布曾停在草稿发布阶段；恢复工作流 PR 已关闭。后续版本准备 PR 的描述称，恢复运行已完成草稿发布、桌面产物提升和公开下载验证。[PR #9041](https://github.com/agentscope-ai/QwenPaw/pull/9041)｜[PR #9047](https://github.com/agentscope-ai/QwenPaw/pull/9047)
- 安装验证 Issue 仍开放，当前材料不足以确认全部平台均已通过验收。[Issue #9045](https://github.com/agentscope-ai/QwenPaw/issues/9045)

**破坏性变更与迁移注意事项：**
- 已提供的发布摘要中**未见明确的破坏性变更或迁移要求**，但摘要不完整，不能据此保证完全兼容。[发布页](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2)
- 使用非回环地址的明文 HTTP 控制台时，应重点验证“任务运行中追加消息”：该版本已有 `crypto.randomUUID` 不可用的报告，对应 Issue 与修复 PR 均已关闭，但无法确认修复进入了哪个安装包。[Issue #9035](https://github.com/agentscope-ai/QwenPaw/issues/9035)｜[PR #9036](https://github.com/agentscope-ai/QwenPaw/pull/9036)

## 3. 项目进展

以下为今日重要的**已关闭 PR**；是否合并及是否随版本交付，仍需核对合并记录。

| 方向 | 已关闭 PR 与推进内容 | 用户价值 |
|---|---|---|
| 会话性能 | [#9034](https://github.com/agentscope-ai/QwenPaw/pull/9034)：减少会话上下文加载中的逐节点往返 | 针对旧状态导入耗时数分钟、网络存储下阻塞通道的问题，改善大型历史会话加载 |
| HTTP 兼容性 | [#9036](https://github.com/agentscope-ai/QwenPaw/pull/9036)：生成消息 ID 时不依赖 `crypto.randomUUID` | 解决特定明文 HTTP 环境中运行期间无法追加消息的问题 |
| 桌面登录 | [#9046](https://github.com/agentscope-ai/QwenPaw/pull/9046)：通过原生外链打开器处理授权链接 | 改善 Tauri、pywebview 桌面壳中的 OAuth 登录流程 |
| 控制台排版 | [#9037](https://github.com/agentscope-ai/QwenPaw/pull/9037)：截断输入区过长的模型名称 | 降低长名称挤压界面的风险 |
| Windows 开发体验 | [#9053](https://github.com/agentscope-ai/QwenPaw/pull/9053)：直接调用不同子进程创建函数 | 尝试修复 Windows `mypy` 类型检查失败；另有方案仍待处理 |
| 发布工程 | [#9041](https://github.com/agentscope-ai/QwenPaw/pull/9041)：恢复 Beta.2 发布 | 补齐已上传安装包后的发布流程 |

**进展判断**：本日主要是“消除使用阻塞点”，而非大规模功能扩张。其中会话加载和消息发送相关改动最贴近核心交互体验，但缺少合并记录、性能复测及用户确认，暂不宜宣称问题已全面解决。

## 4. 社区热点

本批 8 条 Issue 共 **8 条评论、0 个 👍**；PR 评论数为 `undefined`，无法据此建立 PR 热度排名。

- **NAS 性能退化：评论最多，2 条。** 用户明确对比“没有之前的版本流畅”，并怀疑内存占用。其核心诉求是低资源设备上的响应速度与版本回归排查；目前没有测量数据证明根因是内存。[Issue #9056](https://github.com/agentscope-ai/QwenPaw/issues/9056)
- **PPT 自动化操作边界：1 条评论。** 用户反映编辑 PPT 时，其他正在编辑的 PPT 也会退出。关注点不仅是任务成功率，更是自动化是否影响任务之外的工作。[Issue #9043](https://github.com/agentscope-ai/QwenPaw/issues/9043)
- **长期运行的磁盘占用：两条相关需求，各 1 条评论。** 工具结果缓存与浏览器截图缺少及时清理，体现了常驻部署用户对生命周期管理的需求。[Issue #9039](https://github.com/agentscope-ai/QwenPaw/issues/9039)｜[Issue #9038](https://github.com/agentscope-ai/QwenPaw/issues/9038)
- **Windows 贡献门槛：1 条评论，出现两个修复方案。** Linux CI 通过而 Windows 本地检查失败，说明跨平台质量门禁存在覆盖盲区。[Issue #9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)｜[PR #9049](https://github.com/agentscope-ai/QwenPaw/pull/9049)｜[PR #9053](https://github.com/agentscope-ai/QwenPaw/pull/9053)

## 5. Bug 与稳定性

以下按**潜在影响与阻塞程度**排序，属于日报研判，并非项目官方严重等级。

| 优先级 | 问题与影响 | 修复状态 |
|---|---|---|
| **高** | PPT 自动化导致其他正在编辑的 PPT 退出，存在工作中断及未保存内容丢失风险；实际损失未获确认。[#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043) | 所列数据中未见对应 fix PR |
| **高** | 流式 `<tool_call>` 跨 delta 分段时无法恢复解析，可能使工具调用失效。[#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052) | fix PR 开放 |
| **高** | 飞书 WebSocket 握手失败可能中止 worker 启动，异常退出后的清理与重连也可能陷入等待。[#9048](https://github.com/agentscope-ai/QwenPaw/pull/9048) | fix PR 开放 |
| **中高** | 特定明文 HTTP 环境下，任务运行期间无法追加消息。[#9035](https://github.com/agentscope-ai/QwenPaw/issues/9035) | Issue 与 [fix PR #9036](https://github.com/agentscope-ai/QwenPaw/pull/9036) 均关闭；交付状态待核实 |
| **中高** | NAS 操作明显变卡；旧会话导入在高延迟存储下可能长时间阻塞。[#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) | [性能 PR #9034](https://github.com/agentscope-ai/QwenPaw/pull/9034) 已关闭，但不能认定与 NAS 反馈同根因 |
| **中** | 文件修改时间早于 1980 年会导致整个 ZIP 备份失败。[#9050](https://github.com/agentscope-ai/QwenPaw/pull/9050) | fix PR 开放 |
| **中** | 通过 UI/CLI 持久化的 CORS 配置重启后仍不生效，影响跨域控制台及终端访问。[#9054](https://github.com/agentscope-ai/QwenPaw/pull/9054) | fix PR 开放 |
| **中** | 长期运行时过期工具结果未及时清理；浏览器截图缺少自动清理。[#9039](https://github.com/agentscope-ai/QwenPaw/issues/9039)｜[#9038](https://github.com/agentscope-ai/QwenPaw/issues/9038) | 所列数据中未见对应实现 PR |
| **中** | Windows `pre-commit run mypy` 出现 10 个类型错误，阻塞贡献流程。[#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) | [#9049](https://github.com/agentscope-ai/QwenPaw/pull/9049) 开放，[#9053](https://github.com/agentscope-ai/QwenPaw/pull/9053) 关闭 |
| **较低** | 聊天框排版异常；侧栏切换与过期提交也有保护逻辑待完善。[#9030](https://github.com/agentscope-ai/QwenPaw/issues/9030) | 排版 Issue 已关闭；[会话切换 PR #9033](https://github.com/agentscope-ai/QwenPaw/pull/9033) 开放 |

## 6. 功能请求与路线图信号

- **常驻代理资源治理：需求明确，实现尚未出现。** 用户希望周期清理工具结果缓存，并为截图增加可配置目录与 TTL。两者共同指向磁盘配额、保留策略和后台维护能力。[#9039](https://github.com/agentscope-ai/QwenPaw/issues/9039)｜[#9038](https://github.com/agentscope-ai/QwenPaw/issues/9038)
- **Computer Use 能力扩展：已有开放 PR。** 支持批量桌面动作、窗口目标交接，以及可选 Jev 决策模型辅助选择目标，是本日较明确的新增能力方向；尚不能确认进入下一版本。[PR #9040](https://github.com/agentscope-ai/QwenPaw/pull/9040)
- **消息渠道体验优化：已进入实现阶段。** 微信长消息拟按句子边界拆分，减少半句截断；飞书则重点提升连接恢复能力。[PR #9055](https://github.com/agentscope-ai/QwenPaw/pull/9055)｜[PR #9048](https://github.com/agentscope-ai/QwenPaw/pull/9048)
- **下一轮预发布准备已启动。** `2.3.1b3` 版本号调整 PR 已开放，这是明确的发布信号；结合修复型 PR 的占比，短期仍更偏稳定性收敛，但没有正式的入版清单。[PR #9047](https://github.com/agentscope-ai/QwenPaw/pull/9047)

## 7. 用户反馈摘要

> 未提供评论正文，以下仅从 Issue 描述提炼，不将评论数量解释为正负评价。

| 使用场景 | 真实痛点与反馈 |
|---|---|
| NAS 自托管 | 用户感受到相较旧版的流畅度下降，说明资源受限部署对功能增长更敏感。[#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) |
| Windows PPT 办公 | 缺少 LibreOffice 等环境下，自动化操作需要更严格的进程与文档隔离。[#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043) |
| 长期在线助手、UI 验证 | 用户期待“保留天数”在进程持续运行时也生效，并能控制截图存储位置。[#9039](https://github.com/agentscope-ai/QwenPaw/issues/9039)｜[#9038](https://github.com/agentscope-ai/QwenPaw/issues/9038) |
| 局域网 HTTP 访问 | 用户希望在现有部署方式下，任务执行期间仍能继续发消息。[#9035](https://github.com/agentscope-ai/QwenPaw/issues/9035) |
| Windows 开源贡献 | 按贡献文档执行的本地检查失败，而 Linux CI 正常，增加排查成本。[#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) |

当前材料主要是缺陷与需求反馈，**没有足够证据总结用户满意度或满意度变化**。

## 8. 待处理积压

本批条目几乎均在 2026-12-03 创建或更新，**无法识别“长期未响应”的积压**。建议维护者优先跟踪以下未闭环事项：

1. **发布验收闭环**：安装验证 Issue 无评论且仍开放，应补充各平台结果；不能仅凭状态判断验收失败。[#9045](https://github.com/agentscope-ai/QwenPaw/issues/9045)
2. **PPT 操作安全边界**：补齐复现脚本、进程终止范围及未保存文档影响，优先避免任务外副作用。[#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043)
3. **NAS 性能回归证据**：收集前后版本、硬件、内存、存储类型及会话规模，区分前端卡顿、I/O 和历史状态导入问题。[#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056)
4. **核心修复的评审与测试**：优先验证流式工具调用和飞书重连，二者直接影响任务执行与渠道可用性。[#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052)｜[#9048](https://github.com/agentscope-ai/QwenPaw/pull/9048)
5. **Windows 修复方案收敛**：明确两个 PR 的取舍与关闭原因，并增加相应平台检查，避免重复劳动。[#9049](https://github.com/agentscope-ai/QwenPaw/pull/9049)｜[#9053](https://github.com/agentscope-ai/QwenPaw/pull/9053)

**总结：今日 CoPaw 呈现“高修复活跃度、Beta 验证尚待闭环”的状态。下一阶段最值得关注的，不是 PR 数量继续增长，而是关键修复能否完成验证、明确入版，并获得真实部署环境的回归确认。**

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-04**  
项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

> **数据口径**：本报依据提供的近 24 小时更新汇总及明细生成。PR 明细仅覆盖 38 条中的 20 条，且评论数均为 `undefined`；Issue 未提供评论正文，部分更新时间早于统计日期。因此，下文区分“已关闭”“待合并提案”与“分析判断”，不将提交中的功能视为已交付。

## 1. 今日速览

ZeroClaw 本期记录 **8 条 Issue 更新、38 条 PR 更新**，开发活动较活跃，其中 32 条 PR 仍待合并、6 条已合并或关闭，暂无新版本发布。可见 PR 的主要方向是会话持久化执行、模型供应商结构化输出保留与流式调用基础设施，体现出对智能体运行可靠性和可观测性的持续投入。稳定性方面，配置版本推断与迁移是最集中的风险点，另有日志恢复、技能创建残留和会话状态写入问题。整体呈现出“**开发投入活跃，但交付确认不足、依赖链较长**”的状态；相关架构工作仍需等待审查、合并与验证。[项目](https://github.com/zeroclaw-labs/zeroclaw) · [PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)

## 2. 项目进展

### 已确认状态变化

- **无版本号配置的部分 V3 识别问题已关闭**：[#12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) 涉及仅包含 IRC、Twitch 或 WATI 别名的配置被误判为 V1，标记为 S2。关闭状态说明该问题已完成一次处理流程，但数据未提供关闭原因、关联修复 PR 或发布版本，**尚不能确认修复已交付给用户**。
- **6 条已合并/关闭 PR 无法逐项核实**：汇总未区分合并与直接关闭，展示的 20 条 PR 又全部为 OPEN，因此无法据此列出“今日已落地的重要功能”，也不能将 6 条全部计作有效交付。[PR 记录](https://github.com/zeroclaw-labs/zeroclaw/pulls)

### 主要在途进展：架构推进明显，尚未形成交付结论

| 方向 | 可见推进 | 当前判断 |
|---|---|---|
| 持久化会话执行 | [#12966](https://github.com/zeroclaw-labs/zeroclaw/pull/12966) 提议由内核协调准入、流串行化、恢复与订阅；[#12967](https://github.com/zeroclaw-labs/zeroclaw/pull/12967) 增加原生应用会话宿主 | 为可恢复、可持续运行的智能体会话补基础设施 |
| 统一模型输出结构 | [#12970](https://github.com/zeroclaw-labs/zeroclaw/pull/12970)、[#12971](https://github.com/zeroclaw-labs/zeroclaw/pull/12971) 增加有序输出块与流式类型信息 | 有望减少中间层对工具、媒体及协议信息的丢失 |
| 多供应商响应保真 | [#12982](https://github.com/zeroclaw-labs/zeroclaw/pull/12982)、[#12983](https://github.com/zeroclaw-labs/zeroclaw/pull/12983)、[#12985](https://github.com/zeroclaw-labs/zeroclaw/pull/12985)、[#12987](https://github.com/zeroclaw-labs/zeroclaw/pull/12987) 覆盖 OpenAI、Anthropic、Gemini 及兼容接口 | 方向清晰，但属于多层依赖的堆叠贡献，集成风险需要持续跟踪 |

**进展评估**：本期可见的是较大范围的实现提案，而不是同等规模的已完成交付。

## 3. 社区热点

**当前数据不足以建立可靠的讨论热度榜。** Issue 中仅 [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) 有 1 条评论，其余均为 0；展示条目的 👍 均为 0，PR 评论数缺失。

- **配置兼容性是最明确的反馈聚集点**：[#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943)、[#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944)、[#12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) 分别涉及空表、双根节点及别名的版本判断。背后的共同诉求是：历史配置应能可靠识别，迁移不能产生无法加载的结果。
- **模型输出保真是开发侧最集中的主题**：从 [#12970](https://github.com/zeroclaw-labs/zeroclaw/pull/12970) 到 [#12987](https://github.com/zeroclaw-labs/zeroclaw/pull/12987) 的相关提案覆盖类型边界、流式事件、错误分类及多供应商适配。这体现了贡献者的集中投入，**不等于已经获得广泛社区讨论或认可**。
- **会话检索体验出现直接需求**：[#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) 希望在会话选择器展示简短主题，减少逐个打开历史对话的成本，目前尚无可见讨论反馈。

## 4. Bug 与稳定性

以下按已标注严重程度排序；未标注等级的 PR 不作主观定级。

| 严重程度 | 问题及影响 | 状态 / 是否已有 fix PR |
|---|---|---|
| **S2** | 配置迁移保留 `channels` 与 `channels_config` 两个根节点，导致结果无法加载：[Issue #12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | OPEN；已有对应待合并修复 [PR #12981](https://github.com/zeroclaw-labs/zeroclaw/pull/12981)，拟拒绝此类迁移，而非自动消解冲突 |
| **S2** | 无 `schema_version` 且仅有 IRC/Twitch/WATI 别名时，V3 配置被识别为 V1：[Issue #12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) | CLOSED；未提供关联 fix PR 或验证结果 |
| **S3** | 无版本号且频道仅为空表时，配置被误判并生成损坏的默认别名：[Issue #12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) | OPEN；可见数据中未发现明确对应 fix PR |
| **S3** | Live Logs 首次请求失败后不再自动请求，需手动刷新：[Issue #12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | OPEN；未见明确对应 fix PR |
| **S3** | 技能创建中断留下空目录，后续无法复用同名技能：[Issue #12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) | OPEN；未见明确对应 fix PR |

**另外三项待合并修复值得跟踪：**

- **会话状态可能滞留在 `running`**：终态写入失败此前被忽略且没有日志，可能使界面或 API 持续显示会话运行中。[PR #12979](https://github.com/zeroclaw-labs/zeroclaw/pull/12979)
- **GitHub 安装仓库列表不完整**：只获取首个 100 条结果，影响未显式配置仓库且安装授权仓库较多的场景。[PR #12984](https://github.com/zeroclaw-labs/zeroclaw/pull/12984)
- **Goal 的模型回退路径**：拟避免 Anthropic 拒绝请求后破坏成功回退结果；该 PR 为 Draft，依赖前置贡献，不是独立补丁。[PR #12973](https://github.com/zeroclaw-labs/zeroclaw/pull/12973)

本期没有明确的崩溃报告；这不代表不存在崩溃风险。

## 5. 功能请求与路线图信号

- **会话主题摘要**：用户希望无需打开对话即可识别会话。目前未见对应实现 PR，下一版本是否纳入仍不明确。[Issue #12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968)
- **记忆后端显示更准确**：区分“未设置每智能体选择器”与“虽设置但未覆盖全局后端”，并修正提示文案、补齐测试分支。这是配置可解释性改进，尚无可见关联 PR。[Issue #12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969)
- **插件工具名冲突的一致性测试**：要求 CLI 保留名称与工具工厂实际拒绝的名称保持一致，重点是防止行为漂移，而非增加新能力。[Issue #12960](https://github.com/zeroclaw-labs/zeroclaw/issues/12960)
- **OIDC 刷新授权交接**：已有高风险、身份访问主题 PR，但仅涉及基础能力，过期清理尚未接入网关调度，不能视为完整功能即将可用。[PR #12986](https://github.com/zeroclaw-labs/zeroclaw/pull/12986)
- **紧急停止治理**：相关文档提案围绕 daemon 所有的紧急停止权限、恢复 OTP 与调用门禁展开，说明自主执行的控制边界仍在完善；文档 PR 本身不代表运行时能力已交付。[PR #12977](https://github.com/zeroclaw-labs/zeroclaw/pull/12977)

**近期交付判断**：配置迁移、仓库分页和会话状态等边界较清晰、已有修复 PR 的项目，比跨层架构改造更具短期落地条件；但数据中没有发布计划，无法确认下一版本范围。

## 6. 用户反馈摘要

**未提供评论正文，以下仅归纳 Issue 描述中的痛点，不视为评论共识或满意度调查。**

- **升级与迁移信任成本**：已有配置可能因缺少版本号或保留旧字段而误判、迁移失败，影响存量用户升级信心。[#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) · [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944)
- **短暂故障后的自恢复不足**：日志请求失败需人工刷新；技能创建中断后残留目录阻断重试，暴露出失败恢复路径的不足。[#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) · [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956)
- **多会话与多智能体场景的可理解性**：用户希望更快辨认历史对话，也希望明确实际生效的记忆后端。[#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) · [#12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969)

没有足够数据判断整体满意度；不能把评论少或点赞为零解读为用户满意或需求不重要。

## 7. 待处理积压与维护建议

**当前样本主要为 12 月 2—3 日创建的条目，无法确认“长期未响应”积压。** 建议关注以下待办，而非将其标记为长期搁置：

1. **优先处理 S2 配置迁移问题**：推进 [PR #12981](https://github.com/zeroclaw-labs/zeroclaw/pull/12981)，并结合 [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943)、[#12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) 补齐配置推断与迁移回归测试。
2. **为失败恢复类问题明确负责人**：日志首屏失败与技能空目录残留均无可见对应修复，应避免正常路径之外的恢复逻辑持续缺位。[#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) · [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956)
3. **为堆叠 PR 设置分阶段审查与验证点**：会话执行、公共 API、流式处理和供应商适配相互依赖，宜分层验证兼容性，避免仅凭提交数量判断完成度。[#12966](https://github.com/zeroclaw-labs/zeroclaw/pull/12966) · [#12970](https://github.com/zeroclaw-labs/zeroclaw/pull/12970) · [#12987](https://github.com/zeroclaw-labs/zeroclaw/pull/12987)

**健康度结论**：项目贡献活动活跃、技术方向明确；当前最值得关注的是把密集提案转化为可验证交付，并优先收敛配置迁移与故障恢复问题。受合并明细和讨论数据缺失限制，暂不能对维护响应效率或交付吞吐作更强判断。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*