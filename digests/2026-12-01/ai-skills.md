# AI Skills 新上榜日报 2026-12-01

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-01 10:26 UTC

---

# AI Skills 新上榜日报｜2026-12-01

**今日发现**：本期 5 个首次进入本日报的 Skill 均来自 Hot（小时爆发）榜，覆盖文档质量、浏览器操作、Astrale 开发与运维，以及多 Agent 团队编排。值得关注的是它们对工作流边界的明确约束：文档如何持续验证、开发与运维命令如何分工，以及自主执行前需要哪些配置和授权。

## [perfect-docs](https://www.skills.sh/mattpocock/skills/perfect-docs)
- **它做什么**：为库文档站提供一套可审计的目标结构：每种使用模式有 Quick start，Learn 按概念依赖顺序教学，Guides 处理具体任务，Reference 为每个公共导出提供手写条目。强调“一条事实只有一个归属位置”，其他页面通过链接引用，避免重复维护。实际产出是文档结构调整、缺口清单，以及用于持续验证示例、覆盖率和链接的 CI 检查。
- **适合谁用**：维护 SDK、组件库、CLI 或其他库文档的开发者与技术写作者；适合新建文档站、重构导航、审计 API 覆盖情况。原则适用于不同语言和文档工具，具体检查工具由项目自行选择。
- **为什么现在值得看**：当前进入 Hot 小时爆发榜，所给安装量为 **36**，并非今日新增。它将“文档质量”拆成可执行的结构规则和构建检查，适合正在把文档纳入工程质量门禁的团队。
- **如何使用**：请在原页面查看安装方式。先按任务读取 `learn.md`、`reference.md`、`examples.md`、`links.md` 等对应文件；再梳理使用模式、概念学习图与公共导出。按来源要求在 CI 中设置五类检查：代码示例、导出覆盖、交叉引用、内部链接与锚点、迁移 URL 的重定向；资料未给出具体执行命令。
- **注意**：每个代码块都要求由项目编译器或类型检查器对照当前源码检查；公共导出与 Reference 条目须双向对应。移走的页面或锚点须保留重定向或别名；阅读顺序、问题导向和文风仍需人工评审，不能由这些自动检查代替。

## [ego-browser](https://www.skills.sh/citrolabs/ego-lite/ego-browser)
- **它做什么**：指导 Agent 使用 ego-lite Chromium 浏览器打开网站、填写表单、点击、截图、提取页面数据和登录，也面向 Web 应用测试、QA 与故障调查。它可利用用户已登录的网站会话和个人上下文，并通过浏览器界面与用户协作。该 Skill 的入口不是固定操作手册，而是先获取与本机安装版本匹配的使用指南。
- **适合谁用**：需要执行网站操作、验证 Web 应用或调查界面问题的开发者与 Agent 使用者；前置条件是可运行 `ego-browser`。
- **为什么现在值得看**：当前进入 Hot 小时爆发榜，所给安装量为 **11**。其值得关注的做法是“运行时读取版本匹配指南”，可避免直接套用与本机版本不一致的操作说明。
- **如何使用**：请在原页面查看安装方式。任何浏览器任务开始前先执行：
  ```bash
  ego-browser skill
  ```
  按输出指南操作；执行 `ego-browser upgrade` 后，或输出要求时，重新运行该命令。指南末尾应出现以 `[ego-browser:skill] end of guide` 开头的行；若缺失，将输出保存到文件后分段读取，例如：
  ```bash
  ego-browser skill > "$TMPDIR/ego-browser-skill.md"
  ```
- **注意**：命令不存在或不支持 `skill` 时，先读 `references/install.md`，再按 macOS 或 Windows 指引处理。清理 cookie、缓存或存储前必须读取 `references/clearing-state.md`；来源明确提醒，部分清理操作会影响整个浏览器配置档案。

## [astrale-domain](https://www.skills.sh/site/astrale-os.cli/astrale-domain)
- **它做什么**：覆盖 Astrale Domain 的 Schema、Policies、Action／Workflow、集成、Views、Datasets，以及测试、迁移和部署。新建 Domain 时按“基础检查 → Schema → Callables → Views → 演示数据 → 验收”推进；局部修改则只加载相关参考文件。实际交付不仅包括源码，还要求对公共 callable 的成功与拒绝路径提供可执行验证。
- **适合谁用**：开发或维护 Astrale Domain 的工程师，尤其适合涉及图数据模型、权限、外部系统集成与版本迁移的任务。需要先检查当前仓库或脚手架，并以已安装 SDK 的公共导出和现有源码为 API 依据。
- **为什么现在值得看**：当前进入 Hot 小时爆发榜，所给安装量为 **6**。它把开发步骤、权限边界和验收证据放在同一工作流中，值得已有 Astrale 项目的团队关注。
- **如何使用**：请在原页面查看安装方式。新项目先读 `references/development.md`，随后按阶段加载 Schema、Action、权限、查询与变更等参考；已有 SDK、部署适配器、Domain 定义和 Runtime 的工作区保留现有基础配置。交付前运行测试、类型检查、lint 和 build，并逐一验证公共 callable 的代表性成功及拒绝输入；具体执行参数以项目与参考文件为准。若问题有证据指向 Astrale 且阻塞任务、耗时明显或迫使采用不理想绕行方案，按 `astrale-cli` 指引使用 `astrale issue` 报告。
- **注意**：Domain 源码只能从匹配的 `@astrale-os/sdk/*` 子路径导入 Core／DSL 创作值，不能直接导入 kernel 包或 SDK 根聚合入口。授权由 Kernel 决定，handler 不应重新裁定；写操作通过 Domain callable 以 `executor` 执行，Class 的 `create`／`update`／`delete` slots 保持缺省。Schema 变更须同步维护受影响的 Datasets；声称部署或集成成功前，必须验证已部署、已安装且正在运行的实际路径，不能只凭源码修改判断。

## [astrale-cli](https://www.skills.sh/site/astrale-os.cli/astrale-cli)
- **它做什么**：为独立 `astrale` CLI 提供操作参考，面向已有 Kernel 执行实例与身份选择、图查询和变更、文件传输、callable 调用、Domain 安装、日志与认证 View 操作。另包含 React、Tailwind CSS v4 UI 项目的初始化、组件检索、源码添加和诊断流程。它明确区分“操作现有 Kernel”与“构建、部署 Domain”两类职责。
- **适合谁用**：Astrale 应用开发者、实例运维人员，以及使用其 UI 工具链的前端开发者。独立可执行文件内嵌 Bun，无需安装 Node、npm 或 Bun，也没有 npm 分发；源码开发则使用仓库固定的工具链。
- **为什么现在值得看**：当前进入 Hot 小时爆发榜，所给安装量为 **6**。可与 `astrale-domain` 配套阅读：前者处理运行中的实例和调用，后者指导 Domain 的开发与验收，避免混用工具职责。
- **如何使用**：请在原页面查看安装方式。先确认环境、身份和命令参数：
  ```bash
  astrale --help
  astrale status
  astrale whoami
  astrale <command> --help
  ```
  调用前可用 `astrale introspect <origin-or-path>` 查看契约，再用 `astrale call <path> [key=value...]` 执行。UI 项目的典型入口为：
  ```bash
  astrale ui init --preset astrale
  astrale ui search "editable chart with export"
  astrale ui add pattern/date-picker/range
  astrale ui doctor
  ```
- **注意**：`build`、`deploy`、`publish`、`lint`、`package` 和测试等属于 SDK 的 `astrale-domain` 二进制，不属于独立 `astrale`。参数与默认值以 CLI 帮助为准；脚本应显式传 `-i` 选择实例。`--anonymous` 与 `--as`、`--creds` 互斥，且会被要求认证或授权的 callable 拒绝；UI `add` 默认拒绝覆盖本地修改文件，只有有意替换时才使用 `--overwrite --yes`。问题上报需要具备 Admin 访问权的账户，且须脱敏凭据、令牌、密钥与客户数据。所给来源在实例创建章节末尾截断，不应据此补全后续行为。

## [agentix-ceo](https://www.skills.sh/agentix-cloud/skills/agentix-ceo)
- **它做什么**：通过 Agentix API 管理 AI 工作团队，包括创建角色、分派任务、启动或恢复 worker，以及查看进度与事件。worker 在 Modal 上临时运行，完成任务后退出。团队行为由每次会话开始时读取的 playbook 控制，区分需用户批准新工作的 supervised 模式与可持续规划执行的 autopilot 模式。
- **适合谁用**：需要把工作拆给多个 AI worker、设置角色职责并持续跟踪任务的团队。SaaS 使用需要注册、Agentix API key、团队 ID，以及启动 worker 所需的 Anthropic API key；也支持配置自托管实例地址。
- **为什么现在值得看**：当前进入 Hot 小时爆发榜，所给安装量为 **5**。它不仅列出任务和 worker API，还明确规定团队跨会话复用、运行模式选择与用户叫停优先，适合评估多 Agent 编排流程时参考。
- **如何使用**：请在原页面查看安装方式。先从 `AGENTIX_API_URL` 解析服务地址，未设置时默认 `https://agentix.cloud`；每次会话检查 `~/.agentix/credentials`，已有凭据则静默加载。SaaS 首次使用按“注册 → 用户浏览器确认 → 轮询取得 key → 创建团队 → 配置 Anthropic key”执行，然后读取：
  ```text
  GET $AGENTIX_API/teams/$TEAM_ID/playbook
  ```
  根据模式和审批要求创建角色、任务，并通过以下接口启动和监控：
  ```text
  POST $AGENTIX_API/tasks/TASK_ID/run
  GET  $AGENTIX_API/workers?teamId=$TEAM_ID
  GET  $AGENTIX_API/events?teamId=$TEAM_ID&limit=20
  ```
- **注意**：用户的停止、暂停或改向指令优先；行动前必须读取 playbook。首次无 playbook 时需询问运行模式；supervised 模式不得未经批准规划新工作或创建任务，首次设置说明也要求启动 worker 前征求确认。不得猜测注册姓名与邮箱，不得在聊天中展示密钥、令牌或秘密；注册确认令牌 15 分钟过期，返回的 API key 应立即保存，丢失不可恢复。来源说明自托管路径无需注册、API key 或认证，API 在本地网络开放；这是其部署前提，不代表可据此推断其他安全保障。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*