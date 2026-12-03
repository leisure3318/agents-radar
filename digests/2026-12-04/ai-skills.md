# AI Skills 新上榜日报 2026-12-04

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-03 21:21 UTC

---

# AI Skills 新上榜日报｜2026-12-04

**今日发现**：今天的 5 个首次收录条目，分别覆盖 Remotion 可视化编辑、低成本回归测试、代码教学，以及 Gmail 命令行操作。值得关注的是它们对工作边界的明确约束：可编辑代码需要特定写法，测试不应强行搭建，而邮件发送需要用户确认。

## [remotion-interactivity](https://www.skills.sh/remotion-dev/skills/remotion-interactivity)
- **它做什么**：指导开发者组织 Remotion JSX，让图层、时序和样式能在 Studio 中独立选择、移动、裁剪和编辑。通过 `Interactive` 元素、可编辑属性 schema 和内联动画，把代码中的内容与外观转成 Studio 控件。还规定了 SVG 路径与路径变形的写法，让路径及其关键帧保持可编辑。
- **适合谁用**：编写新 composition，或重构既有 Remotion 场景的开发者。尤其适合希望把代码生成的视频交给 Studio 继续调整的团队；前置条件是已有 Remotion 项目，并按要求阅读相关时间线结构文档。
- **为什么现在值得看**：进入 **Trending（24 小时趋势）**，给定安装量为 **8,912**，并非今日新增。它关注的不只是“能渲染”，而是生成后的 JSX 能否继续被可视化编辑，适合检查现有视频生成工作流。
- **如何使用**：
  - Skill 安装方式：请在原页面查看安装方式。
  - 开始编写或重构前，先读 `timeline-structure.md`；素材剪辑时间线还需读 `remotion-markup` 中的 `video-editing.md`。需要独立子时间线时，参考 `connected-compositions.md`，并同时验证独立视图与父时间线。
  - 用带有固定、描述性 `name` 的 `Interactive.Div` 等元素承载独立编辑单元；样式值保持内联，动画直接写成属性上的 `interpolate()`。
  - SVG 路径插值及 Studio 路径关键帧依赖 `@remotion/paths`，按包管理器选择一条命令：
    ```bash
    npx remotion add @remotion/paths
    bunx remotion add @remotion/paths
    yarn remotion add @remotion/paths
    pnpm exec remotion add @remotion/paths
    ```
- **注意**：schema 每个字段都需要 `default`，未进入 schema 的 prop 仍能工作，但不能在 Studio 编辑。非内联样式、对象展开、常量引用和任意变量运算不符合文中可编辑写法；嵌套 JSX 与计算得到的 children 当前只读。外部数据生成或逐帧计算的部分可以保留程序化，但应告知用户不可编辑；路径变形应使用内联 `interpolatePaths()`，而非 `interpolatePath()`。提供的文档末尾有截断。

## [tdd](https://www.skills.sh/backnotprop/pstack/tdd)
- **它做什么**：为有明确、低成本测试路径的 Bug 修复建立“先失败、再修复、后通过”的回归流程。先确认预期行为和最小复现，再写并运行能捕获问题的测试，最后以最小生产代码改动修复。最终产出不仅是修复结果，还包括修复前失败、修复后通过的具体证据。
- **适合谁用**：明确要求 TDD、失败测试或回归测试的开发者，以及遇到明显可做局部测试的 Bug 的维护者。适合复用已有单元、组件或集成测试入口，不适合为小修复临时搭建庞大测试基础设施。
- **为什么现在值得看**：进入 **Hot（小时爆发）**，给定安装量为 **6**。它值得注意的不是覆盖面，而是对 TDD 使用成本的克制：宁可采用实用验证，也不为流程制造脆弱测试。
- **如何使用**：请在原页面查看安装方式。启动时先明确受影响路径、预期与当前行为，再选择最窄的现有测试入口；新增测试必须先运行并确认因目标问题失败，然后才修改实现，最后重跑。资料没有给出统一测试命令，应使用项目已有命令；最终说明测试名称、失败原因、通过结果及邻近验证。
- **注意**：元数据设置了 `disable-model-invocation: true`。测试路径不清晰、成本高、依赖生产状态、繁重端到端设施或脆弱 mock 时，不应强行新增测试，可改用针对性脚本、手动复现命令、浏览器自动化或快照比较。不得为迁就错误实现修改测试，也不得无理由削弱断言；无法证明修复前失败时，必须说明原因和替代检查。

## [teach](https://www.skills.sh/backnotprop/pstack/teach)
- **它做什么**：把一项改动或一个子系统解释成“是什么、怎样运行、为何这样设计”的连贯说明，而不是修改代码。它先阅读代码建立基本认识，再实际调用 `how` 和 `why` 调查机制与设计原因，合并成适合提问者背景的讲解。复杂流程要求逐步增加图示内容，而非一次堆出全量结构图。
- **适合谁用**：正在接手子系统、审查改动、排查问题，或准备修改陌生代码的开发者。需要相应代码上下文，以及可调用的 `how`、`why` 和 `unslop` skills。
- **为什么现在值得看**：进入 **Hot（小时爆发）**，给定安装量为 **6**。它把“机制调查”和“设计原因调查”分开，再按学习者需求组织解释，适合观察代码助手如何从代码摘要转向真正的知识传递。
- **如何使用**：请在原页面查看安装方式。可从“帮我真正理解这个子系统”或“解释这次改动”这类请求开始；较大子系统并行运行 `how`、`why`，小改动可按需只用其中一个。先给一两句最小完整解释，再随追问深入，并通过 `unslop` 整理表达；资料未提供 CLI 命令。
- **注意**：元数据设置了 `disable-model-invocation: true`。必须保留 `why` 对结论的置信程度措辞，不能为了讲得流畅而抹掉不确定性。源码要求朴素口语英语、避免测验式互动；空间布局等问题要求使用图像生成工具，且图示也要逐步构建。这些是该 Skill 的执行要求，不代表已提供相关工具。

## [gws-gmail](https://www.skills.sh/streakyc/googleworkspacecli/gws-gmail)
- **它做什么**：提供 Gmail 的 `gws` 命令行操作入口，覆盖发送、读取和管理邮件。辅助命令包括未读收件箱摘要、自动处理线程的回复与全部回复、转发、正文或邮件头提取，以及将新邮件流式输出为 NDJSON。底层还列出草稿、历史、标签、消息、设置和线程等 API 资源入口。
- **适合谁用**：希望在终端或脚本中处理 Gmail 的开发者。环境需有 `gws` 可执行程序，并先按共享文档完成认证及全局规则准备。
- **为什么现在值得看**：进入 **Hot（小时爆发）**，给定安装量为 **3**。它既提供常用辅助命令，也保留 API 资源发现路径，适合评估 Gmail 自动化如何从快捷操作扩展到细粒度调用。
- **如何使用**：Skill 安装方式请在原页面查看。先阅读 `../gws-shared/SKILL.md`；若缺失，运行 `gws generate-skills` 生成。调用 API 前先查看帮助和方法 schema：
  ```bash
  gws gmail --help
  gws schema gmail.<resource>.<method>
  gws gmail <resource> <method> [flags]
  ```
  根据 schema 输出构造 `--params` 与 `--json`。常用辅助入口为 `+triage`、`+read`、`+reply`、`+reply-all`、`+forward`、`+send` 和 `+watch`。
- **注意**：依赖 `gws`；给定元数据版本为 `0.22.5`。认证、全局标志和安全规则位于共享文档，本次资料未包含其正文，不能据此推断具体权限范围或认证步骤。每次调用 API 方法前都应先检查其参数、类型与默认值。

## [gws-gmail-send](https://www.skills.sh/streakyc/googleworkspacecli/gws-gmail-send)
- **它做什么**：提供 Gmail 发信专用命令，支持收件人、抄送、密送、已配置的发件别名、多附件及 HTML 正文。它自动处理 RFC 5322 格式、MIME 编码和 base64，也可以只展示待发请求，或将邮件保存为草稿。
- **适合谁用**：需要通过终端发送报告、通知或带附件邮件的开发者。前置条件是环境中有 `gws`，并已阅读共享文档中的认证与操作规则。
- **为什么现在值得看**：进入 **Hot（小时爆发）**，给定安装量为 **3**。相较通用 Gmail 入口，它直接覆盖发信参数、正文换行和附件限制，更适合快速检查现有发信脚本的实际行为。
- **如何使用**：Skill 安装方式请在原页面查看。先阅读 `../gws-shared/SKILL.md`，缺失时运行 `gws generate-skills`；通过帮助确认参数，再按需预览请求：
  ```bash
  gws gmail +send --help
  gws gmail +send --to alice@example.com --subject 'Hello' --body 'Hi Alice!' --dry-run
  ```
  正式发信的基本形式为：
  ```bash
  gws gmail +send --to <EMAILS> --subject <SUBJECT> --body <TEXT>
  ```
  长正文可用 `--body "$(cat body.txt)"`；多行正文可用 `--body $'Hi Alice,\n\nUpdate'`。附件使用可重复的 `-a/--attach`，保存草稿使用 `--draft`。
- **注意**：这是**写操作，执行前必须向用户确认**。`--body` 按原样使用，普通引号中的 `\n` 不会转为换行；附件总大小限制为 **25MB**。`--from` 用于已配置的 send-as 别名，省略则使用账户默认地址；HTML 模式使用片段标签即可，无需 `<html>/<body>` 包装。共享文档正文未提供，认证与完整安全规则仍需另行审阅。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*