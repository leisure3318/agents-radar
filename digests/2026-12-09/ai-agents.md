# OpenClaw 生态日报 2026-12-09

> Issues: 89 | PRs: 88 | 覆盖项目: 13 个 | 生成时间: 2026-12-09 07:53 UTC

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
**日期：2026-12-09｜统计窗口：过去 24 小时**

> 数据口径：汇总覆盖 89 条 Issue、88 条 PR；明细仅提供其中 50 条 Issue 和 30 条 PR。PR 的 `CLOSED` 状态未区分“已合并”与“未合并关闭”，下文不将关闭直接视为功能落地。Issue 评论正文、PR 有效评论数及完整发布日志均未提供，相关判断以标题、摘要和标签为限。

## 1. 今日速览

OpenClaw 今日保持**高活跃度**：89 条 Issue 更新中，52 条为新开/活跃、37 条已关闭；88 条 PR 更新中，48 条待合并、40 条已合并或关闭。工作重点集中在 **Control UI 会话体验、移动端性能与连接恢复、智能体后台任务及会话状态一致性**，整体更偏向稳定性与体验打磨，而非大规模新增功能。最需要关注的是 SQLite-only 会话压缩失败、远程 Chrome 文件上传异常，以及多轮委托权限与告警恢复问题。项目修复响应较活跃，但仍有关键问题等待维护者、产品或安全审查，且当前数据不足以证明积压正在下降。项目入口：[openclaw/openclaw](https://github.com/openclaw/openclaw)。

## 2. 版本发布

### [v2026.12.6](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6)

- 发布摘要列出 **5,134 commits、3,422 pull requests、217 contributors**，但未说明统计范围，**不能作为本日新增贡献量**。
- 摘要指向正式 release notes，但提供的内容被截断，无法核实具体功能、修复清单、破坏性变更或迁移要求。
- **升级建议：**在生产环境升级前查看完整发布说明；不要假设今日关闭的 PR 已包含在此版本。

### [v2026.12.5](https://github.com/openclaw/openclaw/releases/tag/v2026.12.5)

- **可确认亮点：Gateway 证书续期连续性。**当替换证书链尚未生效、已经过期，或不适用于服务器身份认证时，Gateway 继续使用最后一份仍可用的证书，降低续期异常导致客户端断连的风险。
- **破坏性变更与迁移：**当前摘要未披露，不能据此认定不存在。
- **升级验证重点：**Windows 已有用户报告从 2026.12.4 升至 2026.12.5 后，插件安装完成但实时激活失败，且更新状态未充分暴露异常。升级后应验证插件实际可用性，而不只检查更新命令结果。参见 [Issue #215791](https://github.com/openclaw/openclaw/issues/215791)。

## 3. 项目进展

以下重要 PR 今日处于 **CLOSED** 状态；除非另有确认，不代表已合并或已发布。

| 方向 | 重要进展 | 状态与价值 |
|---|---|---|
| Android 连接恢复 | [PR #216042](https://github.com/openclaw/openclaw/pull/216042)：网络切换后恢复无流量的旧 Gateway socket | PR 与关联 Issue 均已关闭；目标是减少“显示已连接、请求却超时”的情况 |
| Android 附件处理 | [PR #216067](https://github.com/openclaw/openclaw/pull/216067)：读取前拒绝已知超限文档 | PR 与关联 Issue 均已关闭；避免约 8 MiB 等不必要读取 |
| 后台智能体工具权限 | [PR #216491](https://github.com/openclaw/openclaw/pull/216491)：Claude CLI 被后台命令完成事件唤醒后保留工具组 | PR 与关联 Issue 均已关闭；改善长任务续跑的一致性 |
| Gateway 性能 | [PR #216668](https://github.com/openclaw/openclaw/pull/216668)：减少大规模会话发现中的主线程 JSON 序列化负担 | PR 已关闭；目标是降低与聊天请求争用主线程的开销 |
| iOS 性能 | [PR #215639](https://github.com/openclaw/openclaw/pull/215639)、[PR #215719](https://github.com/openclaw/openclaw/pull/215719)：复用回复归属计算、避免启动重复读取 Gateway 设置 | 两项 PR 及关联 Issue 均已关闭；属于低风险、累积型性能优化 |
| 对话式开发工作流 | [PR #216511](https://github.com/openclaw/openclaw/pull/216511)：从聊天请求 rebase 可写 PR 分支 | PR 已关闭；涉及身份与访问权限检查，是否合并仍需确认 |

**整体判断：**今日推进体现为多处小而具体的可靠性改进，以及后台智能体工作流的补强；不能仅凭 40 条“合并/关闭”记录推导实际交付规模。

## 4. 社区热点

当前可见 Issue 的最高评论数仅为 **3 条**，所有展示条目的 👍 均为 **0**，因此热点属于相对排序，尚无明显高热度共识。

1. **多轮智能体是否应持续保有委托权限？**  
   [Issue #216517](https://github.com/openclaw/openclaw/issues/216517)｜**3 条评论，OPEN**  
   用户指出，智能体在自己的后续轮次中丢失所有者委托权限，导致跨轮业务任务停滞，包括按域授权的浏览器操作。背后诉求是从“一轮工具调用”转向“持续承担项目责任”；同时涉及授权生命周期和安全边界，当前需要产品决策与安全审查。

2. **iOS Mermaid 渲染不稳定。**  
   [Issue #216656](https://github.com/openclaw/openclaw/issues/216656)｜**3 条评论，OPEN**  
   合法 Mermaid 块有时仍显示源码。用户希望默认看到图表，同时保留源码入口，仅在渲染失败时自动回退，反映对移动端富内容呈现的要求。

3. **Windows 更新“成功”与实际运行状态不一致。**  
   [Issue #215791](https://github.com/openclaw/openclaw/issues/215791)｜**2 条评论，OPEN**  
   诉求不只是修复插件激活，更是让更新状态、Gateway 漂移检测和插件 dry run 能准确反映失败。

4. **Windows SQLite 长路径兼容。**  
   [Issue #216572](https://github.com/openclaw/openclaw/issues/216572)｜**2 条评论，OPEN**  
   当前明确描述的是备份检查点回归测试失败，不能扩大解读为生产备份全面不可用；标签显示已有开放关联 PR。

**PR 热度限制：**提供的 PR 评论数均为 `undefined`，无法可靠评选“讨论最多的 PR”。

## 5. Bug 与稳定性

按已标注优先级及潜在影响排列；“未见 fix PR”仅表示本次数据未提供。

| 严重度 | 问题与影响 | 修复进度 |
|---|---|---|
| **P1** | [#216695](https://github.com/openclaw/openclaw/issues/216695)：仅使用 SQLite 保存 transcript 的会话，超过上下文窗口后每轮预压缩均报错，可能阻断持续对话 | **未见 fix PR**，待维护者审查 |
| **P1** | [PR #216221](https://github.com/openclaw/openclaw/pull/216221)：远程 Chrome 上传读取了浏览器端路径，造成上传文件为空或不可读 | **已有开放修复 PR**；等待维护者，标记兼容性风险 |
| **P2** | [#216564](https://github.com/openclaw/openclaw/issues/216564)：Windows npm 转 Git 安装后，禁用的 Gateway 计划任务仍指向已删除包，重新启用可能启动失败 | **未见 fix PR**；带 `impact:crash-loop` 标签 |
| **P2** | [#216615](https://github.com/openclaw/openclaw/issues/216615)：告警目的地恢复后，同一事件的后续失败告警仍被抑制 | 标签显示**已有开放关联 PR**，编号未提供 |
| **P2** | [#216517](https://github.com/openclaw/openclaw/issues/216517)：后续轮次丢失委托权限，长任务停滞 | **未见 fix PR**；需产品与安全审查 |
| **P2** | [#216580](https://github.com/openclaw/openclaw/issues/216580)：WhatsApp 群消息被编辑后，排队回复仍使用旧内容 | **未见 fix PR**；已报告隔离 Gateway 复现 |
| **P2** | [#216662](https://github.com/openclaw/openclaw/issues/216662)：Codex 已加载原生线程不接收单独的 `AGENTS.md` 修改，而 `SOUL.md` 修改可刷新 | **未见 fix PR**；需明确策略刷新语义 |
| **P2** | [#216697](https://github.com/openclaw/openclaw/issues/216697)：Talk 优先使用陈旧环境变量，忽略已配置的 ElevenLabs TTS key | 标签显示**已有开放关联 PR** |
| **待分级** | [#216704](https://github.com/openclaw/openclaw/issues/216704)：ClawRouter 不允许所请求的 tier 时，自动模型回退可能直接终止且无回答 | **未见 fix PR**；仍需环境与复现信息 |

此外，[Wear OS 断线后会话被切换 #216606](https://github.com/openclaw/openclaw/issues/216606) 与 [子智能体完成后残留等待状态 #216689](https://github.com/openclaw/openclaw/issues/216689)，提示跨设备及父子会话状态仍是值得持续回归测试的薄弱环节。

## 6. 功能请求与路线图信号

- **Home 成为跨会话协作入口：已有实现候选。**  
  用户希望把其他对话中选中的段落作为可评论内容放入 Home 输入框；[Issue #216677](https://github.com/openclaw/openclaw/issues/216677) 已有开放的 [PR #216705](https://github.com/openclaw/openclaw/pull/216705)。这是较明确的近期候选，但 Issue 仍带产品决策标签，不能视为已承诺进入下一版。

- **共享 Gateway 的会话列表更“以人”为中心。**  
  [PR #216708](https://github.com/openclaw/openclaw/pull/216708) 限制未读标记仅用于当前用户参与的会话；[Issue #216681](https://github.com/openclaw/openclaw/issues/216681) 希望突出会话创建者而非 agent。说明多人共用同一智能体的场景正在推动信息架构调整。

- **Sessions 浏览体验持续改进。**  
  完整加载占位行 [PR #216698](https://github.com/openclaw/openclaw/pull/216698)、过滤器布局 [PR #216706](https://github.com/openclaw/openclaw/pull/216706) 均已开放；折叠置顶区 [#216680](https://github.com/openclaw/openclaw/issues/216680)、滚动自动续页 [#216682](https://github.com/openclaw/openclaw/issues/216682) 仍属需求信号。

- **SecretRef 扩展到 Gimble。**  
  [Issue #216657](https://github.com/openclaw/openclaw/issues/216657) 请求支持 `gimble://` 密钥引用，涉及后续密钥出口代理集成。当前未见实现 PR，近期落地确定性低于上述已有 PR 的改动。

## 7. 用户反馈摘要

**以下来自 Issue 描述，而非未提供的评论正文。**

- **不满集中于“状态看起来正常，实际工作未完成”。**插件激活失败未被更新检查暴露、Android socket 显示 ready 却不传输、子任务完成后仍显示暂停，都会削弱用户对系统状态的信任。参见 [#215791](https://github.com/openclaw/openclaw/issues/215791)、[#216035](https://github.com/openclaw/openclaw/issues/216035)、[#216689](https://github.com/openclaw/openclaw/issues/216689)。
- **真实场景正在超出单轮聊天。**等待承包商回复、等待其他 agent、后台命令唤醒、定时告警恢复等，都要求权限、工具与状态跨轮持续正确。参见 [#216517](https://github.com/openclaw/openclaw/issues/216517)、[#216435](https://github.com/openclaw/openclaw/issues/216435)、[#216615](https://github.com/openclaw/openclaw/issues/216615)。
- **移动端用户关注空间与连续性。**Home 侧栏、MCP chips、Mermaid 图表和手表通知会话，都反映小屏设备上“内容优先、少跳转、不丢上下文”的诉求。参见 [#216676](https://github.com/openclaw/openclaw/issues/216676)、[#216694](https://github.com/openclaw/openclaw/issues/216694)、[#216606](https://github.com/openclaw/openclaw/issues/216606)。
- **错误文案正在走向更审慎的状态表达。**多个 PR 尝试区分“未确认”“超时”“已失败”，避免误导重试，这是积极的产品质量信号，但不能等同于已有用户满意度提升。参见 [PR #216279](https://github.com/openclaw/openclaw/pull/216279)、[PR #216323](https://github.com/openclaw/openclaw/pull/216323)。

## 8. 待处理积压

当前明细大多创建于 12 月 8—9 日，**不足以识别长期无人响应事项**；可提示以下审查队列：

1. **优先处理关键路径阻断。**  
   SQLite-only 会话预压缩问题 [#216695](https://github.com/openclaw/openclaw/issues/216695) 尚未见修复 PR；远程 Chrome 上传修复 [PR #216221](https://github.com/openclaw/openclaw/pull/216221) 已具备候选方案，建议优先完成兼容性验证。

2. **避免产品与安全决策长期悬置。**  
   跨轮委托权限 [#216517](https://github.com/openclaw/openclaw/issues/216517) 需要明确授权延续与撤销规则；技能 Markdown 中 `eval(` 误报的 [PR #216692](https://github.com/openclaw/openclaw/pull/216692) 需要安全审查，确保降低误报时不削弱检测。

3. **关注可审查的小型修复。**  
   Codex 临时订阅释放 [PR #216700](https://github.com/openclaw/openclaw/pull/216700)、键盘焦点恢复 [PR #216107](https://github.com/openclaw/openclaw/pull/216107) 均标记为待维护者查看，可作为清理审查队列的候选。

4. **补齐“关闭—合并—发布”的交付追踪。**  
   Android 连接恢复 [PR #216042](https://github.com/openclaw/openclaw/pull/216042) 与后台工具权限修复 [PR #216491](https://github.com/openclaw/openclaw/pull/216491) 等已关闭事项，应进一步确认合并结果与首次包含版本，便于用户判断是否需要升级。

**健康度结论：**OpenClaw 当前呈现“高频维护、细粒度修复、多人及长任务场景推动产品演进”的特征。主要风险不在活动不足，而在关键状态一致性、安全决策与审查队列能否及时收敛，以及修复是否能够清晰追踪到正式版本。

---

## 横向生态对比

# 个人 AI 助手与自主智能体开源生态横向分析
**日期：2026-12-09｜观察窗口：过去 24 小时**

> **口径说明：**以下依据所给摘要分析，Issue/PR 数指窗口内更新记录，不等于新增量或实际交付量；`CLOSED` 不等于已合并。部分项目仅提供部分明细，评论与发布信息亦不完整，因此健康度评估侧重当前风险和维护信号，而非长期排名。

## 1. 生态全景

本次覆盖的 **13 个项目共记录 167 条 Issue、237 条 PR 更新**，其中 7 个有活动、6 个未记录到活动，开发活动主要集中于 OpenClaw、Hermes Agent 和 ZeroClaw。生态关注点正从“接入更多模型和工具”转向**长任务连续执行、会话隔离、异常恢复与状态可信度**。多会话、跨设备、多智能体协作正在成为重要使用场景，也暴露出权限延续、消息归属、取消语义和持久化一致性等工程问题。Hermes 发布 v1.0.0 是本日最明确的版本里程碑，但全生态仍需补齐“修复提案—合并—发布—用户验证”的交付追踪。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | **89** | **88** | 摘要列出 v2026.12.6、v2026.12.5，非当日新增发布证据 | 维护覆盖面广；压缩、跨轮权限及状态一致性仍有关键风险 |
| **NanoBot** | 6 | 23 | 当日无 | 修复推进密集；v0.5.0 上下文串扰与 MCP 不调用待厘清 |
| **Hermes Agent** | **50** | **50** | **当日发布 v1.0.0** | 贡献活跃；发布后兼容性压力较高，部分测试豁免需跟进 |
| PicoClaw | 0 | 0 | 窗口内无活动记录 | 单日数据不足以评估 |
| **NanoClaw** | 0 | 8 | 当日无 | 路由与集成维护持续；合并结果及仓库归属需核验 |
| NullClaw | 0 | 0 | 窗口内无活动记录 | 单日数据不足以评估 |
| IronClaw | 0 | 0 | 窗口内无活动记录 | 单日数据不足以评估 |
| **LobsterAI** | 0 | 15 | 当日无 | 成本、远程与执行恢复集中加固；全部 PR 关闭但合并未知 |
| TinyClaw / TinyAGI | 0 | 0 | 窗口内无活动记录 | 单日数据不足以评估 |
| Moltis | 0 | 0 | 窗口内无活动记录 | 单日数据不足以评估 |
| **CoPaw** | 14 | 19 | 当日无 | 缺陷与补丁对应清晰；数据完整性问题较多，17 条 PR 待处理 |
| ZeptoClaw | 0 | 0 | 窗口内无活动记录 | 单日数据不足以评估 |
| **ZeroClaw** | 8 | 34 | 当日无；推进 v0.9.1 回移 | 状态治理积极；配置迁移、安全补丁与破坏性调整需重点验证 |
| **合计** | **167** | **237** | 可确认当日新增：Hermes v1.0.0 | 活跃不等于已交付，无活动不等于停滞 |

**集中度：**OpenClaw 占本批 Issue 更新约 **53%**、PR 更新约 **37%**；OpenClaw、Hermes、ZeroClaw 合计贡献约 **73%** 的 PR 更新。上述比例仅反映本次样本中的活动分布。

## 3. OpenClaw 在生态中的定位

### 核心定位：覆盖多终端、多会话与长期任务的综合助手平台

从今日动态看，OpenClaw 不仅在维护 Agent 执行链路，也同时处理 Android、iOS、Wear OS、共享 Gateway、Control UI、消息渠道和浏览器操作问题。相比其他项目，它呈现出更广的产品表面和场景覆盖。

**相对优势**
- **维护活动规模领先。**89 条 Issue、88 条 PR 均为本批最高；单日活动总量为 177 条，高于 Hermes 的 100 条。
- **复杂真实场景反馈丰富。**网络切换恢复、后台任务唤醒、跨轮委托、多人共享会话等问题，说明使用场景已超出单轮聊天。
- **细粒度可靠性投入明显。**移动性能、证书续期、工具权限和错误状态表达同时推进，体现综合平台的运维与体验治理需求。

**技术路线差异**
- 相比 **NanoBot**，OpenClaw 今日更强调多终端与共享 Gateway 体验；NanoBot 更突出消息总线解耦和会话恢复。
- 相比 **Hermes**，OpenClaw 今日更像既有复杂产品的持续打磨；Hermes 处于 v1.0.0 发布后的兼容性收敛窗口。
- 相比 **CoPaw**，OpenClaw 侧重现有工作流连续性；CoPaw 更明确推进 Harness、会话存储和远程执行的可替换边界。
- 相比 **ZeroClaw**，OpenClaw 当前信号偏向拓展协作体验；ZeroClaw 同时出现移除 Canvas、退出 Lucid 后端等功能收敛信号。

**社区规模判断的边界：**OpenClaw 的本日维护活动最大，但缺少统一口径的活跃贡献者、独立用户、下载量与长期趋势，不能据此认定其社区总规模最大。发布摘要中的累计贡献数字也不能与其他项目的单日数据直接比较。

**主要代价：**覆盖面越广，状态同步、权限生命周期、跨端回归和发布追踪的成本越高；高活跃度并不自动意味着更低的生产风险。

## 4. 共同关注的技术方向

| 共同方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **长任务与跨轮连续性** | OpenClaw、NanoBot、Hermes、CoPaw、ZeroClaw | 权限和工具跨轮保留；压缩失败可恢复；取消不拖垮后续队列；结果不能把取消记为完成 |
| **会话边界与上下文归属** | NanoBot、OpenClaw、NanoClaw、Hermes、ZeroClaw | 避免跨聊天串扰；保证发送目标、仓库、消息 ID 和 agent 记忆归属正确 |
| **持久化与迁移保真** | CoPaw、NanoBot、OpenClaw、ZeroClaw | 临时读失败不能覆盖历史；重启恢复不重复回放；配置与记忆迁移不能失联 |
| **远程与渠道可靠性** | OpenClaw、Hermes、LobsterAI、NanoBot、ZeroClaw | 连接存活需真实可用；超时避免重复发送；上传和同步完整；子路径部署正确 |
| **多会话工作台体验** | OpenClaw、NanoBot、Hermes、CoPaw | 聊天优先、未读按用户归属、分屏不误发、工具卡片不跳动、会话易定位 |
| **执行与存储可插拔** | CoPaw、NanoBot、Hermes、LobsterAI | 切换 Harness、解耦路由、接入自定义沙箱、统一委派工具与存储接口 |
| **成本与上下文治理** | LobsterAI、OpenClaw、NanoBot、Hermes、CoPaw | 控制压缩后保留量；确保用量历史可信；正确处理 QPM 与辅助模型路由 |
| **安全与授权精细化** | OpenClaw、Hermes、NanoClaw、ZeroClaw | 授权可延续也可撤销；按 Agent 管理执行权限；限制路由循环；降低安全策略误拒 |

其中最重要的共同变化是：**系统必须能够证明“正确执行了什么”，而不只是输出一段看似合理的回答。**

## 5. 差异化定位分析

以下定位依据本日开发信号归纳，不代表项目全部能力。

| 项目 | 功能侧重 | 更匹配的用户场景 | 架构信号 |
|---|---|---|---|
| **OpenClaw** | 多终端助手、共享会话、后台任务 | 跨设备个人使用、多人共用助手、持续任务 | Gateway、会话与权限生命周期协同 |
| **NanoBot** | 多渠道 Agent、WebUI、自动化恢复 | 聊天平台接入、MCP 业务工具工作流 | 消息总线与 Agent 核心解耦 |
| **Hermes Agent** | Desktop、多 Agent、插件与远程工作流 | 桌面工作台、远程部署、Kanban 协作 | 插件化 provider、执行后端和 profile 管理 |
| **NanoClaw** | 消息参与控制与任务平台集成 | 群聊助手、Linear 任务协作 | per-wiring 门控、唤醒策略、跨会话消息标识 |
| **LobsterAI** | 桌面执行、远程同步、成本透明 | 关注产物交付和费用可解释性的用户 | DSH 执行链路、统一 subagent 委派、用量对账 |
| **CoPaw** | 执行框架与存储扩展 | 企业集成、需要定制执行环境的开发者 | Harness 切换、可插拔存储、Runtime/工具执行解耦提案 |
| **ZeroClaw** | SOP、通道治理、自托管与迁移 | 重视流程状态、部署控制和安全约束的用户 | 程序性记忆生命周期、运行配置裁剪、后端收敛 |

其余 6 个项目本日无活动，无法仅凭该窗口补充可靠的差异化判断。NanoClaw、CoPaw 的项目标识与数据链接存在差异，选型前应核验实际仓库及维护主体。

## 6. 社区热度与成熟度

### 活跃度分层

- **第一层：高活动与广覆盖——OpenClaw、Hermes。**  
  两者均有大量问题反馈和开发提案。OpenClaw 偏持续质量打磨；Hermes 偏重大版本发布后的快速反馈与修复积累。

- **第二层：中高活动、目标集中——ZeroClaw、NanoBot、CoPaw。**  
  ZeroClaw 聚焦状态与迁移；NanoBot 聚焦稳定性和 WebUI；CoPaw 同时处理异常路径并推进架构扩展。

- **第三层：集中维护与集成——LobsterAI、NanoClaw。**  
  变更主题明确，但缺少 Issue 更新和评论数据，不能推断用户参与规模。

- **第四层：单日静默——其余 6 个项目。**  
  只能认定本窗口无活动，不能判定维护停滞。

### 迭代阶段判断

| 阶段特征 | 项目 | 判断依据 |
|---|---|---|
| **快速扩展 / 发布收敛并行** | Hermes、CoPaw | 大版本发布或架构级扩展，与大量待处理可靠性问题并存 |
| **质量巩固为主** | OpenClaw、NanoBot、LobsterAI | 改动重点为恢复、状态、性能、交互与成本治理 |
| **质量治理与功能收敛并行** | ZeroClaw | 状态修正、安全回移及破坏性移除同时推进 |
| **聚焦式集成迭代** | NanoClaw | 消息路由边界修正与 Linear 接入 |

**热度不宜夸大：**可见 Issue 最高评论数仅为 NanoBot 的 6 条，其他项目多为 1–3 条；PR 评论数据普遍缺失。目前更能确认“工程活动密集”，而非“大规模社区讨论”。

成熟度也不能只看版本号：Hermes 的 v1.0.0 是产品里程碑，但测试豁免和兼容性报告仍要求审慎验证；其他项目的高关闭数量同样不能替代交付证据。

## 7. 值得关注的趋势信号

### ① 智能体工程正转向可恢复的长期执行
跨轮权限、后台唤醒、压缩恢复、额度恢复后续跑等需求，意味着任务生命周期正在超过一次请求。

**开发参考：**将任务状态、检查点、取消、重试和权限生命周期设计为显式机制，而非依赖对话上下文隐式维持。

### ② 会话隔离正在成为基础安全边界
上下文串扰、分屏发错目标、记忆归属错误和 Review 仓库错位，都是“上下文属于谁”的不同表现。

**开发参考：**统一用户、agent、会话、渠道和任务标识；在路由、存储、工具执行与 UI 层都验证归属。

### ③ 可观测性正在成为产品能力
“显示已连接但不可用”“更新成功但插件未激活”“已送达但不可见”反复出现，用户需要的是可信状态，而非更多状态标签。

**开发参考：**区分已接受、执行中、已完成、已确认送达、超时和未知；为状态转换保留可追踪证据。

### ④ 模块化边界从模型扩展到执行与存储
CoPaw 的 Harness/存储扩展、NanoBot 的路由解耦、Hermes 的沙箱提案，都指向更可替换的运行环境。

**开发参考：**尽早定义执行、会话存储、消息投递和凭据接口，同时避免一次性扩大重构范围。

### ⑤ 成本治理从 token 展示走向执行对账
LobsterAI 的压缩预算与计费分类、CoPaw 的用量持久化与 QPM 修复表明，成本准确性需要与任务生命周期绑定。

**开发参考：**按请求和任务记录消耗，明确失败、停止、重试、压缩及模型回退的计量语义。

### ⑥ 发布可验证性将成为选型的重要指标
大量关闭记录无法确认合并和版本归属；重大版本也可能伴随测试豁免。

**开发参考：**技术选型应追问三个问题：**修复是否合并、在哪个版本可用、关键部署路径是否验证通过。**

---

**结论：**OpenClaw 在本批样本中展现出最广的场景覆盖和最高的维护活动量，但也承担最大的跨端与跨状态一致性复杂度。对决策者而言，更有效的比较方式不是单看 PR 数或版本号，而是检查各项目在自身目标场景中，能否持续保证**会话边界清晰、任务恢复可靠、运行状态可信、成本可解释、修复可追踪**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报｜2026-12-09

项目：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)

> **数据口径**：过去 24 小时共更新 6 条 Issue、23 条 PR；PR 仅提供其中 20 条的详情。数据中的 `CLOSED` 未区分“已合并”与“未合并关闭”，下文不将其一律视为已进入主线。PR 评论数为 `undefined`，且未提供 Issue 评论正文，因此热度和用户反馈分析仅依据已知评论数、反应及问题描述。

## 1. 今日速览

- **开发活跃度较高，工作重心偏向稳定性与 WebUI 打磨。** 23 条 PR 更新中，20 条已合并或关闭、3 条仍开放；6 条 Issue 中，4 条关闭、2 条仍开放。
- 在已展示的 PR 中，改动覆盖聊天界面、会话压缩恢复、Windows 权限、IPv6、QQ 上传及模型流式输出，体现出较广的维护覆盖面，代表性工作包括 [会话失败恢复 #7066](https://github.com/HKUDS/nanobot/pull/7066)。
- **最值得警惕的是 v0.5.0 的跨会话上下文串扰和 MCP 工具不调用报告**；两者仍开放，分别影响会话隔离与 Agent 核心执行能力：[Issue #7084](https://github.com/HKUDS/nanobot/issues/7084)、[Issue #7077](https://github.com/HKUDS/nanobot/issues/7077)。
- 今日无新版本发布。整体呈现“问题处理活跃、体验修复密集，但关键回归仍需验证”的状态；消息总线解耦也在继续推进：[PR #7091](https://github.com/HKUDS/nanobot/pull/7091)。

## 2. 项目进展

以下重点 PR 均已标记为 `CLOSED`，具体是否合并及何时随版本发布，仍需核查。

| 方向 | 重要进展与实际价值 |
|---|---|
| **会话恢复可靠性** | [#7066](https://github.com/HKUDS/nanobot/pull/7066) 保存已成功的压缩摘要及相关进度，避免后续归档失败后重新回放已总结历史，并处理运行结束后编辑仍提示“busy”的问题。对长对话和失败重试场景价值较高。 |
| **模型输出顺序** | [#7088](https://github.com/HKUDS/nanobot/pull/7088) 调整 OpenAI 兼容流式响应中混合 delta 的派发顺序，先发送 reasoning，再发送答案文本，对应已关闭的 [Issue #7079](https://github.com/HKUDS/nanobot/issues/7079)。 |
| **桌面端崩溃修复** | [#7094](https://github.com/HKUDS/nanobot/pull/7094) 针对切换聊天或视图时 WebKit 内容进程退出、Mac 桌面窗口变白的问题进行修复。网关正常但界面不可用，是比一般视觉缺陷更重要的体验故障。 |
| **部署兼容性** | [#7076](https://github.com/HKUDS/nanobot/pull/7076) 处理 Windows 同账户不同提权状态下无法打开安装锁的问题；[#7074](https://github.com/HKUDS/nanobot/pull/7074) 修正 IPv6 本地探测与 bootstrap URL。 |
| **消息渠道可靠性** | [#7096](https://github.com/HKUDS/nanobot/pull/7096) 在消息总线入口规范化消息 ID，避免整数 ID 导致子代理重启后不可读；[#7092](https://github.com/HKUDS/nanobot/pull/7092) 将 QQ SDK HTTP 超时调整为 120 秒，缓解慢速附件上传失败。 |
| **自动化与人工接管** | [#7095](https://github.com/HKUDS/nanobot/pull/7095) 合并自动化待执行任务查询，减少重复读取；[#7085](https://github.com/HKUDS/nanobot/pull/7085) 为需要人工关注的项目文件夹增加醒目标记，方便定位已完成或卡住的会话。 |

**进展判断**：今天更接近一次“横向加固”，而非大功能跃迁：多个常见使用路径获得针对性修复，但现有数据不足以量化性能收益，也不能确认这些改动已进入可安装版本。

## 3. 社区热点

### ① v0.5.0 会话隔离疑虑：6 条评论，讨论度最高
[Issue #7084](https://github.com/HKUDS/nanobot/issues/7084) 报告从 0.4.2 升级后，不同房间、频道或聊天之间偶尔引用彼此上下文。

背后的核心诉求不是简单的回答准确性，而是**多渠道使用时上下文边界应清晰、可预测**。若属实，可能涉及会话隔离和隐私风险；目前仍是用户报告，不能据此认定发生了已确认的数据泄露。

### ② MCP 工具“知道却不执行”：3 条评论
[Issue #7077](https://github.com/HKUDS/nanobot/issues/7077) 描述 v0.5.0 能提及内部 MCP 工具，却未实际调用，例如查询 UiPath 当前运行任务。

这反映了用户对 Agent 的基本期待：**不仅识别工具，还要完成真实操作**。该问题可能直接阻断依赖企业内部工具的工作流，优先级应高于一般界面优化。

### ③ Windows 服务与交互式 CLI 共存：1 个 👍
[Issue #7073](https://github.com/HKUDS/nanobot/issues/7073) 是已展示 Issue 中唯一获得点赞的条目。用户提供了 Windows 11、Python 3.13.14、服务托管及不同提权令牌等详细环境。

其诉求是同一安装能够同时服务于常驻后台和交互式操作。Issue 已关闭，并有对应修复 [PR #7076](https://github.com/HKUDS/nanobot/pull/7076)，形成了较清晰的问题—修复关联。

> PR 评论数缺失，无法客观评选“讨论最热 PR”，也不应将展示顺序视为可靠热度排名。

## 4. Bug 与稳定性

以下为**基于影响范围的分析性排序**，并非项目官方定级。部分问题今日仍活跃，但最初报告于 12 月 8 日。

| 优先级 | 问题及影响 | 状态 / Fix PR |
|---|---|---|
| **高：隔离与隐私风险** | 不同聊天出现上下文串扰，影响多房间、多渠道运行的可信度。 | [#7084](https://github.com/HKUDS/nanobot/issues/7084) 开放；所给数据未见明确对应 fix。 |
| **高：核心功能回归** | v0.5.0 内部 MCP 工具不被调用，业务操作无法完成。 | [#7077](https://github.com/HKUDS/nanobot/issues/7077) 开放；未见明确对应 fix。 |
| **高：界面崩溃** | Mac 桌面端切换聊天时 WebKit 退出，窗口空白。 | 有 fix [#7094](https://github.com/HKUDS/nanobot/pull/7094)，已关闭。 |
| **中高：误发与发错目标** | 分屏焦点变化可能隐式改变发送目标；中文输入法确认 Enter 可能提前发送草稿。 | Fix [#7087](https://github.com/HKUDS/nanobot/pull/7087)、[#7090](https://github.com/HKUDS/nanobot/pull/7090) 均开放。 |
| **中高：恢复与持久化异常** | 压缩后失败导致历史重复回放、编辑锁未释放；整数消息 ID 可能导致子代理重启后不可读。 | Fix [#7066](https://github.com/HKUDS/nanobot/pull/7066)、[#7096](https://github.com/HKUDS/nanobot/pull/7096) 均已关闭。 |
| **中：部署和连接问题** | Windows 安装锁权限、IPv6 探测与地址生成、QQ 慢速附件上传超时。 | Fix [#7076](https://github.com/HKUDS/nanobot/pull/7076)、[#7074](https://github.com/HKUDS/nanobot/pull/7074)、[#7092](https://github.com/HKUDS/nanobot/pull/7092) 均已关闭。 |
| **中：流式事件顺序错误** | 同一 delta 中答案先于 reasoning 到达，扰乱推理段落结束顺序。 | [Issue #7079](https://github.com/HKUDS/nanobot/issues/7079) 与 fix [#7088](https://github.com/HKUDS/nanobot/pull/7088) 均已关闭。 |

**建议验证重点**：优先复现并隔离 #7084、#7077；同时为分屏发送、IME 确认键、重启恢复和混合流式 delta 增加回归测试。上述问题分别触及隐私边界、工具执行和用户操作安全。

## 5. 功能请求与路线图信号

- **WebUI 查看聊天平台来源会话**  
  [Issue #7082](https://github.com/HKUDS/nanobot/issues/7082) 希望突破 `/api/sessions` 仅返回 `websocket:` 会话的限制，方便排查渠道会话处理过程。Issue 已关闭，但未展示对应实现 PR，**不能据此判断功能已完成**。

- **Agent 核心向会话中心抽象演进**  
  开放中的 [PR #7091](https://github.com/HKUDS/nanobot/pull/7091) 将消息路由、出站投影与渠道投递策略从 Agent 核心解耦。这是较明确的架构信号，有望降低渠道逻辑与核心执行耦合；但没有证据表明它直接修复上下文串扰。

- **更安全的多会话工作台**  
  人工关注标记 [#7085](https://github.com/HKUDS/nanobot/pull/7085)、分屏发送目标修复 [#7087](https://github.com/HKUDS/nanobot/pull/7087)、IME 防误发 [#7090](https://github.com/HKUDS/nanobot/pull/7090) 共同指向更可靠的并行会话管理。后两项已有具体开放 PR，是后续版本值得跟踪的候选改动，但尚无发布承诺。

- **语音转写默认模型迁移待明确**  
  [Issue #7068](https://github.com/HKUDS/nanobot/issues/7068) 引用 OpenAI 弃用信息，称 `whisper-1` 将于 2027-02-26 停用。该报告明确由自动化 Agent 提交，现已关闭；数据中未见替代模型或迁移 PR，需核实上游公告及实际处理结果。

## 6. 用户反馈摘要

由于未提供评论正文，以下仅提炼 **Issue 描述中的用户诉求**，不推断评论中的共识或满意度。

- **多渠道用户最在意上下文边界。** 不同房间共享同一助手时，跨聊天引用会破坏信任，而不只是影响答案质量。[#7084](https://github.com/HKUDS/nanobot/issues/7084)
- **企业工具用户需要可执行结果。** 能说出工具名称却不调用，无法满足查询运行任务等实际工作需求。[#7077](https://github.com/HKUDS/nanobot/issues/7077)
- **后台服务用户需要一致的权限体验。** 同账户的服务进程与交互 CLI 不应因提权差异而互相阻断。[#7073](https://github.com/HKUDS/nanobot/issues/7073)
- **运维用户需要跨渠道可观测性。** 希望通过 WebUI 检查外部聊天平台会话的处理过程，降低排障成本。[#7082](https://github.com/HKUDS/nanobot/issues/7082)

目前没有足够证据判断用户对修复后的效果是否满意；Issue 关闭本身不等于用户验证通过。

## 7. 待处理积压与维护提醒

**本批数据没有足够时间跨度识别“长期未响应”的积压。** 展示条目主要创建于 12 月 8—9 日，也缺少维护者回复时间。以下是应持续跟踪的近期事项，而非已确认的陈旧积压：

| 跟踪项 | 建议 |
|---|---|
| [上下文串扰 #7084](https://github.com/HKUDS/nanobot/issues/7084) | 优先收集最小复现、多渠道配置与脱敏日志；明确是否涉及会话隔离缺陷。 |
| [MCP 不调用 #7077](https://github.com/HKUDS/nanobot/issues/7077) | 对比升级前后行为，区分工具发现、模型选择和执行链路问题。 |
| [分屏误选目标 #7087](https://github.com/HKUDS/nanobot/pull/7087)、[IME 误发送 #7090](https://github.com/HKUDS/nanobot/pull/7090) | 优先评审，覆盖 WebKit、中文输入法及跨窗格交互测试。 |
| [消息总线解耦 #7091](https://github.com/HKUDS/nanobot/pull/7091) | 关注跨渠道路由、会话标识、自动化及子代理行为的回归覆盖。 |
| [渠道会话展示 #7082](https://github.com/HKUDS/nanobot/issues/7082)、[转写模型弃用 #7068](https://github.com/HKUDS/nanobot/issues/7068) | 补充关闭原因、实现链接或迁移说明，避免关闭状态掩盖未完成需求。 |

**综合判断**：NanoBot 今日展现出较强的修复推进能力；项目健康度的关键观察点，是能否尽快厘清 v0.5.0 的会话隔离与 MCP 回归，并将已关闭改动转化为有明确版本归属、可验证的修复交付。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：2026-12-09｜项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

> **数据口径**：过去 24 小时更新了 50 条 Issue、50 条 PR，并发布 1 个版本；提供的明细仅覆盖其中 30 条 Issue、20 条 PR。Release 说明被截断，PR 评论数为 `undefined`，未提供评论正文。以下区分“用户报告”“修复提案”与“已交付”，不将关闭状态直接视为修复或合并。

## 1. 今日速览

Hermes Agent 发布 **v1.0.0「The Olympus Release」**，项目进入重要版本发布后的稳定性观察窗口。过去 24 小时有 **45 条新开/活跃 Issue、5 条关闭 Issue，以及 49 条待合并 PR、1 条合并/关闭 PR**，贡献活动密集，但当前快照中的交付消化仍有限。反馈集中在新版 Desktop 的信息布局、Windows 安装与运行、远程连接，以及插件和模型路由兼容性。社区已提交多项针对性修复，但多数仍处于 OPEN 状态；整体健康度可概括为：**开发活跃、反馈及时，发布后的可靠性与兼容性仍需重点收敛**。[版本发布](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) · [PR 列表](https://github.com/NousResearch/hermes-agent/pulls)

## 2. 版本发布

### v1.0.0 — The Olympus Release

**已知发布信息**
- 发布说明明确披露：本次发布豁免了 `Full CI pipeline / Python tests / e2e` 检查，说明中将部分失败归因于测试框架问题，并称产品路径已验证。
- 可见说明提到：核心 Gemini e2e 仍预期使用已迁移到 `google` 插件的 provider，以及一次 `meta-ai` 目录刷新网络异常。
- 发布文本在 Windows 更新相关内容处截断，**无法据此确认完整功能清单、全部破坏性变更或所有测试结果**。[Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)

**升级与迁移重点**

| 事项 | 当前证据与建议 |
|---|---|
| Google 插件迁移与依赖兼容 | 发布说明提到 Gemini provider 迁移；另有用户报告 `epistemic-harness` 的目录固定版本拒绝 v1.0.0，并连带阻止 `google` 插件启用。依赖该能力的用户应先验证插件安装和启用流程。[#166666](https://github.com/NousResearch/hermes-agent/issues/166666) |
| 第三方 Webapp 客户端 | 用户报告 `/api/webapp/socket-ticket` 从忽略请求体改为解析请求体，部分旧客户端请求开始返回 400。这是明确的潜在兼容性变化，应按新版接口接受的格式验证请求。[#166640](https://github.com/NousResearch/hermes-agent/issues/166640) |
| Windows 首次启动与自动更新 | 受限网络可能使默认插件克隆超时、导致后端启动失败；MSIX 更新还被报告会终止 gateway 且未自动恢复。建议升级前后验证首次启动和后台服务存活状态。[#166635](https://github.com/NousResearch/hermes-agent/issues/166635) · [#166677](https://github.com/NousResearch/hermes-agent/issues/166677) |
| Windows SSH 远程连接 | 用户报告升级后每次请求新建 SSH 登录，连接数量约增至原来的 50 倍。多 Agent、小型 VPS 部署应重点观察连接数和主机负载。[#166662](https://github.com/NousResearch/hermes-agent/issues/166662) |

## 3. 项目进展

### 唯一可见的关闭 PR：Dispatch 终端后端目录条目

[#166667](https://github.com/NousResearch/hermes-agent/pull/166667) 提议将 Hermes Labs 的 **Dispatch** 加入插件目录，让用户通过小型脚本接入自定义沙箱，管理创建、执行命令、暂停和删除等生命周期。

**进展判断：**该 PR 已关闭，但数据没有提供 `merged` 标记，不能确认它已合并，也不能据此认定功能已经交付。

### Issue 关闭情况

今日关闭事项涉及以下可靠性问题，但**关闭原因、对应提交和发布归属均未提供**：

| 已关闭事项 | 涉及的改进方向 |
|---|---|
| [#166618](https://github.com/NousResearch/hermes-agent/issues/166618) 项目根目录识别越过 HOME/临时目录边界 | 避免上层目录中的标记文件误判会话项目 |
| [#166617](https://github.com/NousResearch/hermes-agent/issues/166617) Windows 低完整性令牌下 launcher 发布失败 | 改善受限终端或服务链的启动体验 |
| [#166576](https://github.com/NousResearch/hermes-agent/issues/166576) 禁用 reviewer skill 导致 Kanban review worker 崩溃 | 改善多 profile 工作流的容错与诊断 |
| [#166572](https://github.com/NousResearch/hermes-agent/issues/166572) 压缩超时配置被隐式下限覆盖 | 使实际行为与配置文档一致 |
| [#166615](https://github.com/NousResearch/hermes-agent/issues/166615) 压缩连续失败熔断与超长摘要重试提案 | 提高长会话压缩失败时的可恢复性 |

**整体判断：**今日的确定性里程碑是 v1.0.0 发布；关闭记录显示问题正在被处理，但现有数据不足以量化已落地的修复数量。

## 4. 社区热点

可见 Issue 的最高评论数仅为 **2 条**，其余多为 0–1 条，且展示条目的 👍 均为 0。因此，今天更适合按**问题集中度和影响范围**识别热点，而非宣称出现高热度讨论。

- **评论最多：编辑器 MCP 冷启动超时。**[#166580](https://github.com/NousResearch/hermes-agent/issues/166580) 有 2 条评论：用户报告 gateway 中固定 5 秒握手预算不足以等待 `npx` MCP server 冷启动，导致每轮对话失败。背后诉求是启动预算应适配真实工具环境，而非直接切断整个交互链路。
- **Desktop 新侧栏的空间分配成为集中反馈。**Pinned、群聊、项目文件夹、设备和 Agent 层级共同挤压会话列表；已有“聊天优先排列”和“压缩卡片高度”修复提案，说明反馈已进入实现环节。[#166608](https://github.com/NousResearch/hermes-agent/issues/166608) · [#166681](https://github.com/NousResearch/hermes-agent/issues/166681) · [PR #166682](https://github.com/NousResearch/hermes-agent/pull/166682) · [PR #166680](https://github.com/NousResearch/hermes-agent/pull/166680)
- **配置必须真实生效且失败可见。**辅助任务的 `provider: local` 被报告静默回退到主模型；Desktop 切换到被 provider 拒绝的模型后，仍使用该配置并导致下一轮 404。共同诉求是减少“界面显示成功、实际运行错误”的状态。[#166661](https://github.com/NousResearch/hermes-agent/issues/166661) · [#166619](https://github.com/NousResearch/hermes-agent/issues/166619)

## 5. Bug 与稳定性

以下按**实际影响评估排序**，不替代仓库官方优先级。表中“未见”仅表示提供的 PR 明细中没有匹配项。

| 风险级别 | 问题与影响 | Fix PR 状态 |
|---|---|---|
| **高：启动阻断** | 受限网络下默认插件克隆约 120 秒超时，Desktop 首次启动无法连接后端。[#166635](https://github.com/NousResearch/hermes-agent/issues/166635) | 未见 |
| **高：后台服务不可用** | MSIX 更新终止 gateway，计划任务未自动重启，可能持续离线至下次登录。[#166677](https://github.com/NousResearch/hermes-agent/issues/166677) | 未见 |
| **高：远程资源耗尽** | Windows SSH 每请求新建登录，报告中的多 Agent VPS 持续饱和。[#166662](https://github.com/NousResearch/hermes-agent/issues/166662) | 未见 |
| **高：会话持续失败** | Editor MCP 固定握手预算导致每轮失败；模型切换被拒绝后仍保存错误状态，下一轮 404。[#166580](https://github.com/NousResearch/hermes-agent/issues/166580) · [#166619](https://github.com/NousResearch/hermes-agent/issues/166619) | 未见 |
| **高：插件依赖不兼容** | 发布自带目录中的版本约束拒绝 v1.0.0，并影响默认 `google` 插件启用。[#166666](https://github.com/NousResearch/hermes-agent/issues/166666) | 未见 |
| **中高：配置与凭据容错失效** | 本地辅助模型静默回退；Anthropic 订阅权限型 403 不触发凭据池轮换，健康凭据闲置。[#166661](https://github.com/NousResearch/hermes-agent/issues/166661) · [#166644](https://github.com/NousResearch/hermes-agent/issues/166644) | 未见 |
| **中高：通知丢失或重复** | Kanban 本地通知被标记已送达但聊天不可见，另报告大量失败日志；Slack 超时后可能重复发送。[#166664](https://github.com/NousResearch/hermes-agent/issues/166664) · [#166639](https://github.com/NousResearch/hermes-agent/issues/166639) | Slack 已有 **OPEN** [#166655](https://github.com/NousResearch/hermes-agent/pull/166655)；Kanban 未见 |
| **中：接口兼容回归** | socket-ticket 请求体解析变化破坏部分已发布第三方客户端。[#166640](https://github.com/NousResearch/hermes-agent/issues/166640) | 未见 |
| **中：操作上下文错位** | 分屏会话中 Review 面板仍指向主聊天仓库，发起 PR 的提示也可能发送到其他聊天。[#166630](https://github.com/NousResearch/hermes-agent/issues/166630) | 未见 |
| **中：Desktop 信息可达性下降** | 项目文件夹和较高的设备/Agent 卡片挤出聊天内容。[#166681](https://github.com/NousResearch/hermes-agent/issues/166681) | **OPEN** [#166682](https://github.com/NousResearch/hermes-agent/pull/166682)、[#166680](https://github.com/NousResearch/hermes-agent/pull/166680) |

**其他值得跟进的稳定性 PR：**
- Windows Smart App Control 阻止 Chromium 时回退到已签名系统浏览器：[PR #166669，OPEN](https://github.com/NousResearch/hermes-agent/pull/166669)。
- 扩大 Windows 包签名覆盖至 `.pyd`、`.node` 和更新脚本：[PR #166668，OPEN](https://github.com/NousResearch/hermes-agent/pull/166668)。
- 修复 Anthropic 必须启用 thinking 的模型请求形状及回传 thinking block 处理：[PR #166656，OPEN](https://github.com/NousResearch/hermes-agent/pull/166656)。

## 6. 功能请求与路线图信号

### 已有实现提案，值得观察后续版本

- **按 Agent 管理本机执行权限。**将机器级开关细化为每 Agent 设置，拟默认开启但每次询问，适合区分个人可信 Agent 与共享 Agent。该 PR 带有 `ci-reviewed` 标签，但尚未合并。[PR #166673](https://github.com/NousResearch/hermes-agent/pull/166673)
- **轻量自托管认证。**TOTP 登录、滑动空闲超时和记住设备，可减少对外部 OAuth 身份服务的依赖。[PR #166671](https://github.com/NousResearch/hermes-agent/pull/166671)
- **透明背景图像生成。**为 `openai-codex` provider 增加透明背景支持，面向贴纸、Logo、抠图素材等用途。[PR #166683](https://github.com/NousResearch/hermes-agent/pull/166683)
- **Telegram 低打扰交互。**忙碌确认消息仅发送者可见，以及完成消息特效，均拟默认关闭、按需启用。[PR #166658](https://github.com/NousResearch/hermes-agent/pull/166658) · [PR #166657](https://github.com/NousResearch/hermes-agent/pull/166657)

### 尚以需求为主的方向

- **已有会话内延迟发消息、额度恢复后续跑**：避免创建与原上下文隔离的 cron 会话。[#166670](https://github.com/NousResearch/hermes-agent/issues/166670)
- **Kanban worker 独立回合上限**：达到限制后进入 blocked 状态，而不是崩溃。[#166659](https://github.com/NousResearch/hermes-agent/issues/166659)
- **跨 gateway 的最近聊天统一列表、单 Agent 简化模式**：降低多设备管理成本，同时照顾简单部署。[#166641](https://github.com/NousResearch/hermes-agent/issues/166641) · [#166672](https://github.com/NousResearch/hermes-agent/issues/166672)
- **提供上下文用量与压缩阈值插件 hook**：让插件可在接近压缩前主动提示用户，无需修改核心代码。[#166638](https://github.com/NousResearch/hermes-agent/issues/166638)

**路线图判断：**Desktop 布局修复和已有具体实现的功能，比纯 Issue 提案更接近可交付阶段；但没有里程碑或维护者承诺，不能确认纳入下一版本。

## 7. 用户反馈摘要

> 未提供评论正文，以下依据用户提交的 Issue 描述归纳，不虚构评论观点或满意度。

- **多 Agent 用户需要“快速找到正在发生的事”。**设备、Agent、项目分层使会话分散，近期活动被折叠或挤出屏幕；用户希望 UI 优先展示聊天和更新时间。[#166641](https://github.com/NousResearch/hermes-agent/issues/166641) · [#166681](https://github.com/NousResearch/hermes-agent/issues/166681)
- **远程部署依赖状态判断可信。**非默认 profile 的静默检查可能查询错误 profile，并误标“没有回复”；这会让正常长工具调用看起来像失败。[#166665](https://github.com/NousResearch/hermes-agent/issues/166665)
- **企业或受限网络环境对隐式外网依赖敏感。**首次启动时默认插件克隆阻塞整个后端连接，暴露了初始化流程与网络可达性耦合的问题。[#166635](https://github.com/NousResearch/hermes-agent/issues/166635)
- **高级用户重视配置契约与工具归属。**辅助模型不应静默回退；驱动自更新也不应安装一份 Hermes 不使用、却修改 PATH 和自启动的副本。[#166661](https://github.com/NousResearch/hermes-agent/issues/166661) · [#166653](https://github.com/NousResearch/hermes-agent/issues/166653)

当前材料以缺陷和改进建议为主，**不足以判断整体用户满意度**。

## 8. 待处理积压

**无法确认“长期未响应”事项。**展示条目均创建于当日，且没有完整响应历史；49 条待合并 PR 只能说明当前处理队列较大，不能证明长期积压。

建议维护者优先关注以下队列：

1. **发布阻断与可用性问题**：优先确认插件依赖兼容、Windows 首启、更新后 gateway 恢复，以及 SSH 连接放大问题的复现和负责人。[#166666](https://github.com/NousResearch/hermes-agent/issues/166666) · [#166635](https://github.com/NousResearch/hermes-agent/issues/166635) · [#166677](https://github.com/NousResearch/hermes-agent/issues/166677) · [#166662](https://github.com/NousResearch/hermes-agent/issues/166662)
2. **已有 fix 的回归验证**：加快 Slack 超时重复发送、Desktop 聊天可见性修复的审查与集成验证。[PR #166655](https://github.com/NousResearch/hermes-agent/pull/166655) · [PR #166682](https://github.com/NousResearch/hermes-agent/pull/166682)
3. **关闭事项的交付透明度**：为已关闭问题补充关联 PR、关闭原因和进入版本，避免用户将“关闭”误认为“当前版本已修复”。[#166576](https://github.com/NousResearch/hermes-agent/issues/166576) · [#166572](https://github.com/NousResearch/hermes-agent/issues/166572)
4. **发布验证补全**：跟进被豁免 e2e 检查的恢复，并补充可复核的 Windows、插件迁移和升级路径验证结果。[v1.0.0 Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)

**结论：**v1.0.0 是明确的产品里程碑，但下一阶段最重要的健康度指标，应是高影响回归的确认与修复、待合并修复的落地速度，以及升级验证是否闭环，而不是新增功能数量。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报
**日期：2026-12-09｜统计范围：所提供的过去 24 小时数据**

> **数据口径说明**：项目标识为 `qwibitai/nanoclaw`，但 PR 数据中的仓库路径均为 `nanocoai/nanoclaw`，下文链接按 PR 数据生成，仓库归属需进一步核验。此外，`CLOSED` 不等于已合并；评论数为 `undefined`，不能据此判断讨论热度。

## 1. 今日速览

过去 24 小时记录到 **8 条 PR 更新：4 条待合并、4 条已关闭**，无 Issue 更新，也无新版本发布。开发活动主要集中在消息路由、权限处理和跨会话上下文一致性，同时有 3 条自动化加固镜像更新等待处理。功能侧最值得关注的是 Linear Agents API 可选接入，目标是让助手通过被提及或被分配任务参与工作，而非响应所有评论。整体呈现出**维护与集成工作持续推进、公开讨论活跃度无法评估**的状态；由于缺少合并信息，不能将已关闭 PR 全部计为已落地成果。

## 2. 项目进展

本批次 4 条已关闭 PR 均由 `amit-shafnir` 提交，集中处理消息进入智能体之前的控制逻辑。

| PR | 推进内容 | 状态与意义 |
|---|---|---|
| [#4655：非唤醒场景下静默丢弃被拒绝的管理员命令](https://github.com/nanocoai/nanoclaw/pull/4655) | 针对 `ignored_message_policy: 'accumulate'` 场景，使管理员斜杠命令的拦截逻辑考虑 `wake = false` | **已关闭，是否合并未知**。意在避免本应静默积累上下文的消息触发非预期处理 |
| [#4654：增加 per-wiring restrict-only engagement gate](https://github.com/nanocoai/nanoclaw/pull/4654) | 为每个 wiring 的限流、循环／跳数计数及路由策略提供扩展点 | **已关闭，是否合并未知**。为多智能体路由治理提供更清晰的扩展机制 |
| [#4653：实时跨会话回声携带 `platformMessageId`](https://github.com/nanocoai/nanoclaw/pull/4653) | 补齐实时 sibling echoes 与回填上下文之间的消息标识差异 | **已关闭，是否合并未知**。改善跨会话上下文的消息识别一致性 |
| [#4652：未匹配命名提示时跳过用户 upsert](https://github.com/nanocoai/nanoclaw/pull/4652) | 避免命名拦截器对每条入站消息无条件执行用户提取和写入 | **已关闭，是否合并未知**。减少与命名流程无关的用户数据写入 |

**进展判断**：这些变更覆盖“是否接入消息—是否唤醒—如何记录上下文”的关键链路，属于底层行为修正与扩展能力建设，而非大规模功能发布。实际落地范围仍需核查各 PR 的合并记录。

## 3. 社区热点

**目前无法建立可信的讨论热度排名**：没有 Issue 更新，所有 PR 的评论数均缺失，👍 均为 0。以下是值得关注的技术议题，不代表社区讨论最热：

- **让工作流助手按需参与，而不是响应所有评论**  
  [#4650：Linear Agents API 可选模式](https://github.com/nanocoai/nanoclaw/pull/4650) 引入 `LINEAR_MODE=agent-sessions`，允许 OAuth 应用被 @ 提及或被分配任务。其背后的诉求是降低自动回复噪声，让助手参与方式更贴合任务协作流程。

- **多智能体消息路由的可控性**  
  [#4654：路由限制扩展点](https://github.com/nanocoai/nanoclaw/pull/4654) 面向 per-wiring 限流、循环／跳数控制等场景，反映出复杂路由策略需要可插拔控制机制的工程需求。

- **持续更新运行镜像**  
  机器人连续提交 [#4651](https://github.com/nanocoai/nanoclaw/pull/4651)、[#4656](https://github.com/nanocoai/nanoclaw/pull/4656)、[#4657](https://github.com/nanocoai/nanoclaw/pull/4657)，均为 `v2026.11.0` 的加固镜像刷新。它们体现了自动化维护活动，但摘要未披露漏洞编号或具体安全修复，不能认定为紧急安全事件。

## 4. Bug 与稳定性

没有新增 Bug Issue，也没有明确的崩溃、数据丢失或重大回归报告。以下按**潜在影响优先级**排列，非维护者正式严重性评级：

| 优先级 | 问题与潜在影响 | Fix PR |
|---|---|---|
| 中 | **静默消息处理与命令权限检查不一致**：在只积累上下文、不唤醒智能体的场景下，命令门控仍运行，可能产生非预期交互。摘要未显示权限绕过 | [#4655](https://github.com/nanocoai/nanoclaw/pull/4655)，已关闭，合并状态未知 |
| 中 | **跨会话实时上下文缺少平台消息 ID**：与回填路径不一致，影响下游判断会话已持有哪些平台消息 | [#4653](https://github.com/nanocoai/nanoclaw/pull/4653)，已关闭，合并状态未知 |
| 低至中 | **命名拦截器过早写入用户记录**：未匹配命名提示时仍执行用户 upsert，使普通入站消息触发不必要的数据处理 | [#4652](https://github.com/nanocoai/nanoclaw/pull/4652)，已关闭，合并状态未知 |

**稳定性观察**：修复重点是边界条件、处理副作用及上下文一致性。不能仅凭 PR 关闭状态断言相关问题已经在发布版本中解决。

## 5. 功能请求与路线图信号

- **Linear 原生智能体交互：明确的候选功能**  
  [#4650](https://github.com/nanocoai/nanoclaw/pull/4650) 仍处于 OPEN 状态，以环境变量显式启用 Agents API 模式。它是当前最清晰的新增功能信号，但尚无证据确认会进入下一版本。

- **路由策略扩展：面向复杂多智能体部署**  
  [#4654](https://github.com/nanocoai/nanoclaw/pull/4654) 为宿主侧限流、循环控制等机制提供扩展位置。若已合并，可成为后续策略模块的基础；当前仍需确认最终处置。

- **镜像加固刷新：持续交付维护项**  
  [#4657](https://github.com/nanocoai/nanoclaw/pull/4657) 对应本批次时间戳最新的镜像候选 `v2026.11.0-20261208T2217`。这属于运行镜像更新，**不等同于新版本发布**，也没有明确的下一版本路线图承诺。

## 6. 用户反馈摘要

**本期没有可直接提炼的 Issue 评论或真实用户满意度数据**，因此无法判断用户满意／不满意的程度，也不应把开发者 PR 描述当作用户反馈。

从实现动机中只能识别出以下使用场景：

- 希望 Linear 助手在被提及或接到任务时介入，减少无关回复：[PR #4650](https://github.com/nanocoai/nanoclaw/pull/4650)。
- 希望群聊消息可静默进入上下文，而不触发额外命令交互：[PR #4655](https://github.com/nanocoai/nanoclaw/pull/4655)。
- 希望跨会话共享上下文保留一致的平台消息标识：[PR #4653](https://github.com/nanocoai/nanoclaw/pull/4653)。

上述为**开发者描述所反映的需求**，不是已验证的社区共识。

## 7. 待处理积压

所列 OPEN PR 均于 12 月 8—9 日创建，**没有足够证据识别长期未响应的积压项**。近期建议关注：

1. **确认镜像刷新 PR 的替代关系**  
   [#4651](https://github.com/nanocoai/nanoclaw/pull/4651)、[#4656](https://github.com/nanocoai/nanoclaw/pull/4656)、[#4657](https://github.com/nanocoai/nanoclaw/pull/4657) 均针对同一基础版本，摘要显示替换相同旧镜像摘要。建议核验最新候选的 CI／扫描结果及是否覆盖较早候选，再清理冗余 PR。

2. **审查 Linear 可选模式的兼容性**  
   [#4650](https://github.com/nanocoai/nanoclaw/pull/4650) 建议重点验证默认模式不受影响，以及被提及、被分配任务等新交互路径的行为与权限边界。

**总体结论**：本期体现出持续的维护投入和较集中的底层质量改进，但社区反馈、合并状态与发布落地信息不足。当前最有价值的跟进是确认关闭 PR 的实际合并结果、收敛镜像更新候选，并验证 Linear 新交互模式。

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
**日期：2026-12-09**  
**项目：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

> **统计口径说明**：本报告依据提供的“过去 24 小时”数据生成。15 条 PR 均标记为 `CLOSED`，但未提供合并标记，因此不能将其全部视为已合并；其中部分记录的更新时间为 12 月 8 日，以下将其作为本次统计窗口内的项目动态分析，而非全部认定为 12 月 9 日完成。

## 1. 今日速览

本次统计窗口共收录 **15 条已关闭 PR、0 条 Issue 更新、0 个新版本**，列表内没有待合并 PR，开发活动主要集中在稳定性与体验收敛。重点方向包括 DSH 执行与重连、用量计费一致性、远程连接诊断和同步，以及上下文压缩成本优化。按标题分类，15 条 PR 中有 **9 条 `fix`、2 条 `feat`、1 条 `perf`、3 条分支整合类标题**，体现出较高的维护活跃度。总体健康度信号偏积极，但由于缺少合并状态、完整测试结果和社区评论，尚不能判断这些改动是否已进入主分支或实际解决用户问题。  
相关：[PR 列表](https://github.com/netease-youdao/LobsterAI/pulls) · [用量一致性 #3344](https://github.com/netease-youdao/LobsterAI/pull/3344) · [压缩成本 #3330](https://github.com/netease-youdao/LobsterAI/pull/3330)

## 2. 项目进展

### 用量统计与上下文成本：提高计费解释性，降低冗余消耗

- **[#3344](https://github.com/netease-youdao/LobsterAI/pull/3344)**：区分已计费完成请求与未计费失败请求，处理陈旧用量快照，并改进停止后的状态收敛及远程设置提示。推进方向是让执行结果、界面状态与计费统计保持一致。
- **[#3330](https://github.com/netease-youdao/LobsterAI/pull/3330)**：限制默认上下文保留预算，并校准中日韩文本尾部的计费估算。PR 摘要指出，大上下文场景中 DSH 压缩后保留量曾约为 **94.7K tokens**，高于对照的 **43.5K–50.7K tokens**；这是特定案例，不代表所有任务均有同等改善。
- **[#3333](https://github.com/netease-youdao/LobsterAI/pull/3333)**：加强模型选择持久化、并发保护与跨窗口缓存失效处理，并涉及压缩压力和旧上下文兼容。

**进展判断**：这一组改动直接触及个人 AI 助手的使用成本与状态可信度，但实际节省幅度及修复效果仍需发布后验证。

### DSH 与多智能体：统一委派路径，加强失败处理

- **[#3334](https://github.com/netease-youdao/LobsterAI/pull/3334)**：将同代理与专长代理委派统一到 `lobster-agent-delegation` 的 `subagent` 工具，涉及防冒充处理、常驻规则锚定和文件同步问题展示。
- **[#3343](https://github.com/netease-youdao/LobsterAI/pull/3343)**：加强回合失败持久化、传输重连进度跟踪和空失败用量抑制，同时调整插件面板分类。
- **[#3342](https://github.com/netease-youdao/LobsterAI/pull/3342)**：按标题，禁用未使用的 `workspace-changes` 并让远程扫描让出执行机会；未提供摘要，无法确认具体性能收益。

**进展判断**：多智能体能力正从功能接入向统一调度、异常可见和运行稳定性推进。

### 远程能力：补齐诊断、归属探测与文件同步

- **[#3338](https://github.com/netease-youdao/LobsterAI/pull/3338)**：新增脱敏 WebSocket 连接诊断、连接阶段及关闭原因分类，并加入仅针对 agent 的批量同步。
- **[#3340](https://github.com/netease-youdao/LobsterAI/pull/3340)**：将归属认领能力探测与本地云同步解耦，采用轻量只读能力探测；同时加强自动滚动恢复逻辑。
- **[#3339](https://github.com/netease-youdao/LobsterAI/pull/3339)**：按标题，修复在后续回合才被链接的演示文稿同步问题。

**进展判断**：远程场景的可观测性和同步完整性得到更多关注，有助于后续定位“连接失败”和“文件未同步”等问题。

### 客户端体验：减少打扰，修正交互细节

- **[#3341](https://github.com/netease-youdao/LobsterAI/pull/3341)**：要求用户确实向下滚动后才恢复自动跟随，避免触控板轻微上滑仍被拉回底部。
- **[#3331](https://github.com/netease-youdao/LobsterAI/pull/3331)**：移除新用户一分钱试用活动的自动弹窗，保留侧栏和账号菜单入口。
- **[#3335](https://github.com/netease-youdao/LobsterAI/pull/3335)**：修正账号菜单活动入口，跳转至订阅页并选中对应活动横幅，保留来源参数。

另有 **[#3337](https://github.com/netease-youdao/LobsterAI/pull/3337)、[#3336](https://github.com/netease-youdao/LobsterAI/pull/3336)、[#3332](https://github.com/netease-youdao/LobsterAI/pull/3332)** 三条同名分支类 PR，缺少摘要，无法判断其独立贡献或是否包含上述改动，不宜重复计入功能成果。

## 3. 社区热点

**当前数据不足以识别“讨论最活跃”的议题**：全部 PR 的评论数为 `undefined`，不能按零评论处理；👍 均为 0，也没有 Issue 更新。因此，以下仅是开发关注主题，而非社区热度排名：

| 关注主题 | 相关 PR | 反映的产品诉求 |
|---|---|---|
| 用量与成本透明 | [#3344](https://github.com/netease-youdao/LobsterAI/pull/3344)、[#3330](https://github.com/netease-youdao/LobsterAI/pull/3330) | 执行失败、停止、压缩后，用量应准确且可解释 |
| 远程可靠性 | [#3338](https://github.com/netease-youdao/LobsterAI/pull/3338)、[#3339](https://github.com/netease-youdao/LobsterAI/pull/3339) | 连接异常可诊断，跨回合产物不遗漏同步 |
| 交互自主性 | [#3341](https://github.com/netease-youdao/LobsterAI/pull/3341)、[#3331](https://github.com/netease-youdao/LobsterAI/pull/3331) | 阅读历史消息不被抢滚动，营销提示减少打扰 |

## 4. Bug 与稳定性

今日没有新增 Issue 形式的 Bug 报告。下列问题来自 PR 标题或摘要；**优先级按潜在影响评估，并非项目官方定级**。所有对应 PR 均为 `CLOSED`，是否合并待核实。

| 优先级 | 问题及潜在影响 | Fix PR |
|---|---|---|
| 较高 | 回合用量快照过时、失败请求计费分类不清，影响成本展示与信任 | [#3344](https://github.com/netease-youdao/LobsterAI/pull/3344) |
| 较高 | 压缩后上下文保留过大，可能增加后续调用成本 | [#3330](https://github.com/netease-youdao/LobsterAI/pull/3330) |
| 较高 | 回合失败持久化及重连状态处理不完善，影响异常恢复与判断 | [#3343](https://github.com/netease-youdao/LobsterAI/pull/3343) |
| 中等 | 模型选择持久化与跨窗口缓存可能不一致 | [#3333](https://github.com/netease-youdao/LobsterAI/pull/3333) |
| 中等 | 后续回合链接的演示文稿可能未同步 | [#3339](https://github.com/netease-youdao/LobsterAI/pull/3339) |
| 较低 | 用户上滑后自动滚动过早恢复，干扰阅读 | [#3340](https://github.com/netease-youdao/LobsterAI/pull/3340)、[#3341](https://github.com/netease-youdao/LobsterAI/pull/3341) |

**验证信号**：[#3331](https://github.com/netease-youdao/LobsterAI/pull/3331) 与 [#3335](https://github.com/netease-youdao/LobsterAI/pull/3335) 均报告本地构建通过，但全量 lint 仍有其他文件中的 **42 个导入/导出排序错误和 1 个未使用变量警告**。这反映出已有质量检查债务，不应归因于这两项改动；本次数据也未提供可确认的崩溃或数据丢失报告。

## 5. 功能请求与路线图信号

本次没有可引用的用户新功能请求。根据 PR，可观察到三个近期演进方向，但**不构成下一版本承诺**：

- **统一多智能体委派**：统一工具入口及规则约束，可能成为后续协作能力的基础。[#3334](https://github.com/netease-youdao/LobsterAI/pull/3334)
- **远程运维可观测性**：连接阶段、关闭原因与脱敏诊断，说明项目在补齐远程故障定位能力。[#3338](https://github.com/netease-youdao/LobsterAI/pull/3338)
- **成本与上下文治理**：压缩预算和用量对账同步推进，说明长期任务的成本可控性受到重视。[#3330](https://github.com/netease-youdao/LobsterAI/pull/3330)、[#3344](https://github.com/netease-youdao/LobsterAI/pull/3344)

## 6. 用户反馈摘要

**没有 Issue 评论可供提炼，无法提供真实用户满意度、投诉频率或原话。** 从开发改动只能间接观察到以下使用场景：

- 长对话中回看历史消息，需要保持手动滚动控制。[#3341](https://github.com/netease-youdao/LobsterAI/pull/3341)
- 长任务经历上下文压缩后，需要控制后续 token 成本。[#3330](https://github.com/netease-youdao/LobsterAI/pull/3330)
- 远程任务中，需要确认连接状态及演示文稿是否完整同步。[#3338](https://github.com/netease-youdao/LobsterAI/pull/3338)、[#3339](https://github.com/netease-youdao/LobsterAI/pull/3339)
- 日常使用中，活动入口应可主动访问，而非自动打断操作。[#3331](https://github.com/netease-youdao/LobsterAI/pull/3331)

## 7. 待处理积压

当前数据没有开放 Issue、待合并 PR 或长期未响应记录，**不能据此认定项目没有积压**。建议维护者重点跟踪：

1. **确认关闭 PR 的最终去向**：尤其是用量、压缩和失败恢复相关修复，需核实是否合并及进入哪个发布版本。[#3344](https://github.com/netease-youdao/LobsterAI/pull/3344)、[#3330](https://github.com/netease-youdao/LobsterAI/pull/3330)、[#3343](https://github.com/netease-youdao/LobsterAI/pull/3343)
2. **清理全量 lint 债务**：避免既有检查失败掩盖后续新增问题。[#3335](https://github.com/netease-youdao/LobsterAI/pull/3335)
3. **补齐整合类 PR 描述**：为三条同名分支 PR 添加范围说明、关联变更及验证结果，提升发布追踪能力。[#3337](https://github.com/netease-youdao/LobsterAI/pull/3337)、[#3336](https://github.com/netease-youdao/LobsterAI/pull/3336)、[#3332](https://github.com/netease-youdao/LobsterAI/pull/3332)

**综合判断：本次动态呈现“稳定性优先、远程能力补强、成本治理深化”的维护节奏；开发活跃度较高，但交付确认、完整验证和用户侧反馈仍是当前评估盲区。**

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
**日期：2026-12-09**

> **数据口径**：本报依据所提供的过去 24 小时更新列表生成，部分记录的更新时间标为 12 月 8 日，仍按给定统计窗口纳入。项目名称沿用 CoPaw，但数据中的仓库链接指向 `agentscope-ai/QwenPaw`，以下链接据此生成。PR 仅提供 OPEN/CLOSED 状态，**无法确认 CLOSED 是否代表已合并**；评论正文及 PR 评论数未提供，不据此推断讨论内容或热度。

## 1. 今日速览

过去 24 小时共涉及 **14 条 Issue 更新、19 条 PR 更新**，其中 13 条 Issue 仍开放、17 条 PR 待处理，项目呈现较高的开发与缺陷排查活跃度。工作重心偏向可靠性：收件箱与用量历史保护、异步取消处理、消息投递隔离、会话恢复等问题均有修复 PR 推进，例如 [#9162](https://github.com/agentscope-ai/QwenPaw/pull/9162)、[#9153](https://github.com/agentscope-ai/QwenPaw/pull/9153)。功能侧则出现了聊天内切换执行 Harness、可插拔会话存储等架构级扩展，见 [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)、[#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)。今日无新版本发布；整体可评价为**贡献活跃、修复响应积极，但多数改动仍处于待审状态，尚不能视为已交付改善**。

## 2. 项目进展

### 今日已关闭的重要 PR

| PR | 推进内容 | 状态与意义 |
|---|---|---|
| [#9142：恢复失败时关闭 transcript store](https://github.com/agentscope-ai/QwenPaw/pull/9142) | 在中断会话恢复失败、SQLite 连接已打开但尚未注册时，关闭该连接；摘要说明增加了真实临时数据库回归测试。 | **CLOSED，是否合并未确认**。关联 [Issue #9136](https://github.com/agentscope-ai/QwenPaw/issues/9136) 也已关闭，形成一组问题处理闭环记录。 |
| [#9155：稳定工具卡片标题高度](https://github.com/agentscope-ai/QwenPaw/pull/9155) | 为工具卡片标题设置最小高度并调整管理按钮尺寸，减少 Shell 工具完成后下方消息向上跳动。 | **CLOSED，是否合并未确认**。面向控制台交互稳定性的局部优化。 |

**进展判断**：从可确认的状态看，今日有 **1 条 Issue、2 条 PR 关闭**，但不能将其等同于已合并或已发布。更显著的进展是多项可靠性问题已有明确修复方案进入评审，例如历史数据保护 [#9147](https://github.com/agentscope-ai/QwenPaw/pull/9147) 和定时任务取消一致性 [#9146](https://github.com/agentscope-ai/QwenPaw/pull/9146)；这些收益仍需等待合并与发布验证。

## 3. 社区热点

**讨论量整体不高，当前更像集中提交问题与补丁，而非大规模社区争论。**所有列出的 Issue 均为 0 个 👍；PR 评论数缺失，无法进行跨类型热度排名。

- **收件箱历史丢失风险是评论最多的 Issue**：[Issue #9156](https://github.com/agentscope-ai/QwenPaw/issues/9156) 有 **2 条评论**，其余 Issue 均为 1 条。核心诉求是临时读取失败不能被当成“历史为空”，更不能让后续写入覆盖旧数据。已有内容对应的修复 [PR #9162](https://github.com/agentscope-ai/QwenPaw/pull/9162) 待审。
- **远程工具执行体现企业部署诉求**：[Issue #9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) 提议将 Agent Runtime 与工具执行环境分离，并说明已有企业版实现。其重要性来自架构影响，而非评论量：它指向运行时与执行环境解耦，以及普通 Runtime、Hub 管理 Runtime 共用执行能力。
- **单聊天多执行后端是值得跟踪的开发热点**：[PR #9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) 拟支持在内置 Agent、Codex、Claude Code 之间切换，并按聊天保存 Harness 与模型选择。该 PR 标记为 XXXL，值得关注兼容性与审查负担，但现有数据不足以称其为讨论最热 PR。

## 4. Bug 与稳定性

以下为基于潜在影响的分级，**不是维护者官方严重性评级**；大多数条目仍是报告或待审修复，未证明影响所有部署。

### 高优先级：数据丢失、请求遗漏与持久化一致性

| 问题 | 潜在影响 | 修复进度 |
|---|---|---|
| [#9156：收件箱临时读失败后覆盖历史](https://github.com/agentscope-ai/QwenPaw/issues/9156) | 读取失败被视为空历史，追加或标记已读可能覆盖原有事件。 | [#9162](https://github.com/agentscope-ai/QwenPaw/pull/9162) OPEN，拟传播 I/O 错误，保留历史。 |
| [#9139：用量历史读取失败后在关停时被清空](https://github.com/agentscope-ai/QwenPaw/issues/9139) | 已保存的 token 用量记录可能丢失，影响统计可信度。 | [#9147](https://github.com/agentscope-ai/QwenPaw/pull/9147) OPEN，拟允许初始化重试并保留待写记录。 |
| [#9137：一次渠道投递失败导致后续请求丢失](https://github.com/agentscope-ai/QwenPaw/issues/9137) | 同会话合并出队的独立请求可能被首个失败牵连。 | [#9153](https://github.com/agentscope-ai/QwenPaw/pull/9153) OPEN，拟隔离独立投递组。 |
| [#9138：后端任务取消后自动记忆队列停滞](https://github.com/agentscope-ai/QwenPaw/issues/9138) | 已接受的后续记忆写入可能长期滞留。 | [#9145](https://github.com/agentscope-ai/QwenPaw/pull/9145) OPEN，区分依赖任务取消与队列工作线程取消。 |
| [#9135：取消定时任务注册导致调度状态不一致](https://github.com/agentscope-ai/QwenPaw/issues/9135) | `jobs.json` 已写入，但实时调度器可能仍使用旧触发器或缺少任务。 | [#9146](https://github.com/agentscope-ai/QwenPaw/pull/9146) OPEN，拟保证持久化与注册操作一致完成。 |

### 中优先级：执行正确性、资源与额度管理

| 问题 | 潜在影响 | 修复进度 |
|---|---|---|
| [#9148：历史工具结果再截断跳过未读内容](https://github.com/agentscope-ai/QwenPaw/issues/9148) | 续读提示跳到下一行，模型可能遗漏被截断行的剩余部分。 | [#9149](https://github.com/agentscope-ai/QwenPaw/pull/9149) OPEN。 |
| [#9163：CJK 强调规范化误改引用块内代码](https://github.com/agentscope-ai/QwenPaw/issues/9163) | 引用块中的波浪号代码围栏未被正确保护，代码字符串内标点可能被改写。 | [#9164](https://github.com/agentscope-ai/QwenPaw/pull/9164) OPEN。 |
| [#9140：发送前取消仍占用每分钟模型额度](https://github.com/agentscope-ai/QwenPaw/issues/9140) | 排队请求取消或超时后仍占 QPM 配额，降低可用吞吐。 | [#9152](https://github.com/agentscope-ai/QwenPaw/pull/9152) OPEN，拟在取得并发槽后才计入额度。 |
| [#9136：恢复失败泄漏 SQLite 连接](https://github.com/agentscope-ai/QwenPaw/issues/9136) | 异常路径未关闭数据库连接，存在资源泄漏风险。 | Issue 与 [#9142](https://github.com/agentscope-ai/QwenPaw/pull/9142) 均 CLOSED；合并情况未知。 |

### 较低优先级：边界行为与系统识别

| 问题 | 潜在影响 | 修复进度 |
|---|---|---|
| [#9150：`read_file` 将末尾换行算作额外一行](https://github.com/agentscope-ai/QwenPaw/issues/9150) | 行数与续读提示不准确，可能提示读取不存在的下一行。 | [#9151](https://github.com/agentscope-ai/QwenPaw/pull/9151) OPEN。 |
| [#9160：Windows 系统版本识别逻辑不准确](https://github.com/agentscope-ai/QwenPaw/issues/9160) | Windows 11 沿用 NT 10.0，需结合 build 判断；当前摘要未说明进一步功能影响。 | 提供的数据中未见对应 fix PR。 |

此外，[PR #9159](https://github.com/agentscope-ai/QwenPaw/pull/9159) 正处理旧会话迁移不完整可能阻塞后续请求的问题，[PR #9166](https://github.com/agentscope-ai/QwenPaw/pull/9166) 则修复访问已删除或不存在的会话后，“新任务”操作无法正常导航的情况，二者均待审。

## 5. 功能请求与路线图信号

| 方向 | 需求与实现信号 | 下一版本判断 |
|---|---|---|
| **聊天内切换执行 Harness** | [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) 已有实现 PR，涵盖内置 Agent、Codex、Claude Code，以及插件连接配置。 | 已进入代码评审，但改动规模大，不宜判断会很快发布。 |
| **可插拔会话存储** | [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) 允许通过 `agent.json.session_storage` 选择插件提供的存储；默认仍为追加式 SQLite，配置错误显式失败。 | 插件化方向明确；能否进入下一版本仍取决于评审。 |
| **远程工具执行** | [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) 提出通用执行能力，报告已有企业版实践。 | 有需求与实现经验，但本次数据未见对应 PR，仍属上游整合讨论。 |
| **并行调用多个 Chat Agent** | [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134) 希望单次请求中多次并行调用 `chat_agents`。 | 暂未见实现 PR，排期不明。 |
| **模型与服务商扩展** | [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158) 增加 `qwen4-max`；[#9157](https://github.com/agentscope-ai/QwenPaw/pull/9157) 增加 IteraCompute；[#9161](https://github.com/agentscope-ai/QwenPaw/pull/9161) 更新 GLM-5.3/5.4 上下文窗口与智谱目录。 | 均有待审 PR，相比纯提案更接近交付，但无发布承诺。 |
| **Web 搜索扩展** | [#9141](https://github.com/agentscope-ai/QwenPaw/pull/9141) 增加 Desearch，使用每 Agent 凭据存储并映射到内置结果格式。 | 已有实现 PR，等待评审与合并。 |

**路线图信号**：扩展方向同时覆盖执行后端、会话存储、模型供应商和搜索工具，显示项目正在扩大可替换、可插件化的能力边界。与此同时，大量异常路径修复说明可靠性仍是交付前的重要门槛。

## 6. 用户反馈摘要

**由于没有评论正文，以下仅提炼 Issue 描述中的明确痛点，不代表评论共识或满意度调查。**

- **“临时故障不能毁掉长期记录。”**收件箱与 token 用量历史均出现“读取失败被当作空数据”的报告，说明持久化历史的完整性是实际关注点。见 [#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156)、[#9139](https://github.com/agentscope-ai/QwenPaw/issues/9139)。
- **“取消一个任务，不应拖垮后续工作。”**记忆队列、定时任务注册与模型限流的报告共同指向取消语义和异常隔离。见 [#9138](https://github.com/agentscope-ai/QwenPaw/issues/9138)、[#9135](https://github.com/agentscope-ai/QwenPaw/issues/9135)、[#9140](https://github.com/agentscope-ai/QwenPaw/issues/9140)。
- **“Agent 必须准确读取并保留内容。”**文件行号、截断续读和 Markdown 代码保护涉及模型输入完整性与展示忠实度，而不只是界面细节。见 [#9150](https://github.com/agentscope-ai/QwenPaw/issues/9150)、[#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)、[#9163](https://github.com/agentscope-ai/QwenPaw/issues/9163)。
- **“企业部署需要执行解耦，复杂任务需要并行协作。”**前者来自有现成企业实现的提案，后者来自多 Chat Agent 并行调用请求。见 [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)、[#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134)。

现有数据**没有可引用的明确正面评价**；也不能仅凭 Bug 数量判断整体用户满意度下降。

## 7. 待处理积压与维护建议

本批条目均创建于 **12 月 8—9 日**，且缺少评论作者与响应时间信息，**无法识别“长期未响应”的真实积压**。以下是短期待处理重点：

1. **优先评审数据完整性与请求隔离修复。**建议优先关注 [#9162](https://github.com/agentscope-ai/QwenPaw/pull/9162)、[#9147](https://github.com/agentscope-ai/QwenPaw/pull/9147)、[#9153](https://github.com/agentscope-ai/QwenPaw/pull/9153)，其潜在影响分别涉及历史覆盖、用量记录丢失和后续请求遗漏。
2. **补齐尚未看到修复入口的问题。**[Windows 版本识别 #9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) 未见对应 PR，适合确认影响范围并明确负责人。
3. **为大型架构 PR 明确审查边界。**[Harness 切换 #9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)、[会话迁移恢复 #9159](https://github.com/agentscope-ai/QwenPaw/pull/9159)、[可插拔存储 #9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) 均涉及关键路径，宜明确兼容性、恢复行为与回归测试要求。
4. **澄清信息不足的文档 Issue。**[#9144](https://github.com/agentscope-ai/QwenPaw/issues/9144) 摘要仍主要是模板占位内容，需补充文档位置和具体问题后才能有效分派。
5. **为架构提案给出下一步决策。**远程执行 [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) 与并行 Chat Agent [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134) 可分别明确接口讨论、原型验证或需求评估路径，避免提案停留在开放状态。

**健康度结论**：今日最积极的信号是多个缺陷已有针对性补丁，最需要警惕的是这些修复尚大多未进入可确认交付状态。后续应重点跟踪高风险 PR 的评审、合并、回归验证及发布闭环，而非仅以提交数量衡量进展。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报
**日期：2026-12-09**  
**项目：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)**

> 数据口径：过去 24 小时汇总包含 8 条 Issue 更新、34 条 PR 更新；PR 详情仅提供其中 20 条。以下严格区分“已关闭”与“已合并”，不将关闭状态视为修复已进入主分支。

## 1. 今日速览

ZeroClaw 今日开发活跃度较高：**8 条 Issue 更新，34 条 PR 更新，其中 20 条 PR 待合并、14 条已合并或关闭**，没有新版本发布。工作重心集中在 SOP 状态一致性、通道发送可靠性、配置迁移以及依赖检查修复，同时推进 v0.9.1 的安全与依赖补丁回移。功能侧出现会话自动标题、运行配置裁剪内置技能等增强，也出现移除 Live Canvas、退出 Lucid 内存后端等破坏性调整信号。整体呈现“稳定性治理与功能收敛并行”的状态，但多个 S2 问题仍未关闭，且待审变更涉及较大兼容性影响，需继续关注落地与发布验证。[Issue 列表](https://github.com/zeroclaw-labs/zeroclaw/issues) · [PR 列表](https://github.com/zeroclaw-labs/zeroclaw/pulls)

## 2. 项目进展

### 重要关闭项：状态一致性与可靠性治理

以下 PR 均标记为 **CLOSED**；所给数据未确认是否合并。

| 事项 | 今日进展与价值 | 状态依据 |
|---|---|---|
| SOP 提案状态保护 | 防止 `reject` / `quarantine` 覆盖已应用提案的状态，维护程序性记忆生命周期的一致性 | [PR #13171](https://github.com/zeroclaw-labs/zeroclaw/pull/13171)、[Issue #13170](https://github.com/zeroclaw-labs/zeroclaw/issues/13170) 均关闭 |
| 通道发送取消清理 | 针对发送 future 被中途丢弃后，收件人持续处于 `in_flight` 的问题，补充释放逻辑 | [PR #13169](https://github.com/zeroclaw-labs/zeroclaw/pull/13169)、[Issue #13168](https://github.com/zeroclaw-labs/zeroclaw/issues/13168) 均关闭 |
| SOP 取消结果纠正 | 将审批超时等门控事件导致的取消正确报告为取消，而非完成，改善执行结果可信度 | [PR #13167](https://github.com/zeroclaw-labs/zeroclaw/pull/13167)、[Issue #13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166) 均关闭 |
| Serde 撤回版本处理 | 将锁文件中的相关 crate 从被撤回的 `1.0.229` 更新至 `1.0.230`，处理 `cargo deny` 安全检查失败 | [PR #13159](https://github.com/zeroclaw-labs/zeroclaw/pull/13159)、[Issue #13153](https://github.com/zeroclaw-labs/zeroclaw/issues/13153) 均关闭 |
| 配置迁移防护 | 拒绝可能写出两个通道配置根节点的 V2 迁移结果；相关通道丢失 Issue 尚未关闭，不能视为完整解决 | [PR #13161](https://github.com/zeroclaw-labs/zeroclaw/pull/13161) 已关闭；[Issue #13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) 仍开放 |

### 工程维护：减少重复实现

今日另有多项去重重构 PR 关闭，覆盖编码 CLI 工作目录校验、测试用 TLS 验证器、通道工具调用标签清理和 Provider 分发实现。它们主要减少后续维护时的行为分叉，而非直接扩展用户功能；其中“接受任意证书”的验证器重构明确属于**测试代码**，不应解读为生产 TLS 策略放宽。[#13165](https://github.com/zeroclaw-labs/zeroclaw/pull/13165) · [#13164](https://github.com/zeroclaw-labs/zeroclaw/pull/13164) · [#13163](https://github.com/zeroclaw-labs/zeroclaw/pull/13163) · [#13162](https://github.com/zeroclaw-labs/zeroclaw/pull/13162)

**进展判断：**今天的主要价值是修正边界状态、降低维护重复度，而非完成一次大型功能交付；是否已进入可用版本，仍需结合合并记录与后续发布确认。

## 3. 社区热点

**现有数据不足以形成可靠的讨论热度排名。**所有展示 Issue 的 👍 均为 0，最高评论数仅为 1；PR 评论数全部为 `undefined`，不能据此推断“无评论”或“讨论最热”。

从已知评论量与问题影响看，值得关注的议题包括：

- **子路径部署可用性：**Dashboard 入口可加载，但懒加载资源及设备请求遗漏 `gateway.path_prefix`，暴露出反向代理子路径部署支持不完整。Issue 有 1 条评论，并已有开放修复 PR。[Issue #13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) · [PR #13176](https://github.com/zeroclaw-labs/zeroclaw/pull/13176)
- **升级时保留既有配置：**V2 配置使用旧名称 `[channels_config]` 时，迁移会丢失通道；Issue 有 1 条评论。背后的核心诉求是迁移兼容性与配置数据保全。[Issue #13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152)
- **自主工作流的结果可信度：**SOP 提案状态被覆盖、取消被报告为完成，两项 Issue 各有 1 条评论且均已关闭。这类问题虽标为 S3，却影响用户对自动化执行记录的信任。[Issue #13170](https://github.com/zeroclaw-labs/zeroclaw/issues/13170) · [Issue #13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166)

## 4. Bug 与稳定性

### S2：行为降级，优先跟进

| 问题 | 用户影响 | 修复进度 |
|---|---|---|
| Dashboard 遗漏网关路径前缀 | `/zero` 等子路径部署下，部分页面资源及设备请求可能访问错误地址 | Issue 开放；已有开放 [fix PR #13176](https://github.com/zeroclaw-labs/zeroclaw/pull/13176)。[Issue #13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) |
| V2 配置迁移丢失通道 | 使用 `[channels_config]` 的既有配置迁移后，通道设置丢失 | Issue 开放；相关防护 [PR #13161](https://github.com/zeroclaw-labs/zeroclaw/pull/13161) 已关闭，尚不能确认完整修复。[Issue #13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) |
| OpenClaw 导入记忆归属错误 | 导入记忆被归到 `default` agent，用户实际 agent 无法读取，表现为“导入了但不可用” | Issue 开放；所展示 PR 中未见对应修复。[Issue #13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) |
| 引号 heredoc 被安全策略误拒 | 正文本应不进行 shell 展开，却因括号、通配符或 `$VAR` 被拒绝，影响脚本及文本生成流程 | Issue 开放；所展示 PR 中未见明确对应修复。[Issue #13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154) |

### S3：状态与清理逻辑缺陷

- **已应用 SOP 提案仍可被改成拒绝或隔离状态：**Issue 与对应修复 PR 均关闭，是否合并待确认。[#13170](https://github.com/zeroclaw-labs/zeroclaw/issues/13170) · [修复 #13171](https://github.com/zeroclaw-labs/zeroclaw/pull/13171)
- **限速通道发送超时后残留 `in_flight`：**影响后续发送调度；Issue 与对应 PR 均关闭。[#13168](https://github.com/zeroclaw-labs/zeroclaw/issues/13168) · [修复 #13169](https://github.com/zeroclaw-labs/zeroclaw/pull/13169)
- **SOP 审批超时取消被报告为完成：**影响执行结果判断；Issue 与对应 PR 均关闭。[#13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166) · [修复 #13167](https://github.com/zeroclaw-labs/zeroclaw/pull/13167)

### 安全与供应链补丁

v0.9.1 预发布准备分支上，有两项开放回移 PR：已发布安全公告 **GHSA-c465-588p-7gpc** 的 shell 路径修复，以及 wasmtime、Serde 等依赖修复。这些不是当日新增漏洞报告，也尚不能视为已发布补丁；其目标分支并非 `master`。[安全回移 #13158](https://github.com/zeroclaw-labs/zeroclaw/pull/13158) · [依赖回移 #13157](https://github.com/zeroclaw-labs/zeroclaw/pull/13157)

## 5. 功能请求与路线图信号

所给 Issue 均以缺陷或依赖问题为主，**没有明确的新功能请求**；路线图信号主要来自开放 PR。

| 方向 | 信号与可能影响 |
|---|---|
| Dashboard 会话自动标题 | 后台在对话轮次结束后调用模型生成主题标题，改善历史会话查找；尚待合并，后续应关注模型调用成本与失败回退。[PR #13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174) |
| 按运行配置禁用内置技能 | 新增 `builtin_skills = false`，支持更精简的技能集合；默认保持现有行为，兼容性风险相对较低。[PR #13151](https://github.com/zeroclaw-labs/zeroclaw/pull/13151) |
| 退出 Live Canvas | 拟移除 `canvas` 工具、存储、API、WebSocket 及 Dashboard 页面，属于明确破坏性变更信号；依赖该能力的用户应提前评估。[PR #13177](https://github.com/zeroclaw-labs/zeroclaw/pull/13177) |
| v0.9.1 退出 Lucid 后端 | 高风险破坏性回移 PR，目标为 v0.9.1 准备分支，而非主分支；提示相关版本可能包含内存后端兼容性调整，但尚未发布。[PR #13160](https://github.com/zeroclaw-labs/zeroclaw/pull/13160) |
| 数据使用透明度 | 文档拟明确 Keenable 的日志留存及可能用于训练的行为，帮助用户评估外部工具的数据处理风险。[PR #13156](https://github.com/zeroclaw-labs/zeroclaw/pull/13156) |

**下一版本判断：**v0.9.1 的补丁回移方向最明确；会话标题、技能配置和 Canvas 移除均仍在开放 PR 阶段，不能据此承诺进入下一版本。

## 6. 用户反馈摘要

提供的数据不包含评论正文，因此以下仅提炼 **Issue 描述中可验证的痛点**，不推断评论态度或修复后的满意度：

- **升级与迁移不能造成“配置或记忆失联”。**通道迁移丢失与 OpenClaw 记忆不可读，均直接影响既有助手的连续使用体验。[#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) · [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172)
- **自托管需要完整支持子路径。**入口页正常并不足以保证可用，页面分包和直接 API 请求都必须遵守网关前缀。[#13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175)
- **安全约束需要理解真实 shell 语义。**引号 heredoc 的误拒显示，用户需要的是在保持安全边界的同时减少合法操作被阻断。[#13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154)
- **助手必须准确解释“完成、取消与失败”。**SOP 状态报告与通道清理问题说明，后台状态正确性是长期运行体验的重要组成部分。[#13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166) · [#13168](https://github.com/zeroclaw-labs/zeroclaw/issues/13168)

## 7. 待处理积压与维护建议

**无法识别真正的长期未响应积压：**所展示条目创建于 12 月 8—9 日，缺少长期历史、维护者回复和评审记录。以下是应优先跟踪的开放事项，而非“长期无人处理”结论。

1. **先处理迁移数据可用性。**为配置迁移补齐别名兼容与通道保留验证，为 OpenClaw 导入确认目标 agent 归属；两项均为开放 S2 问题。[#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) · [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172)
2. **验证子路径修复覆盖面。**建议同时覆盖懒加载、样式资源、配对页面与直接设备请求，避免仅修复入口路径。[PR #13176](https://github.com/zeroclaw-labs/zeroclaw/pull/13176)
3. **区分 shell 安全修复与误拒修复。**heredoc Issue 与安全公告回移不能视为同一问题，需分别跟踪验证。[Issue #13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154) · [PR #13158](https://github.com/zeroclaw-labs/zeroclaw/pull/13158)
4. **为破坏性收敛准备迁移说明。**若 Canvas 与 Lucid 移除获批，应明确受影响配置、数据处理及替代路径，再纳入发布。[#13177](https://github.com/zeroclaw-labs/zeroclaw/pull/13177) · [#13160](https://github.com/zeroclaw-labs/zeroclaw/pull/13160)
5. **处理堆叠 PR 的前置依赖。**Provider 包装器重构明确依赖 #12612，需在前置变更落地后重定向与复核，避免脱离依赖单独合并。[PR #13150](https://github.com/zeroclaw-labs/zeroclaw/pull/13150)

**健康度结论：**项目开发节奏活跃，稳定性问题已有集中处理迹象；当前更值得关注的不是新增功能数量，而是迁移保真、安全补丁发布和破坏性变更管理。关闭记录提供了推进信号，但尚不足以证明修复均已合并或交付。

</details>

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*