# AI Skills 新上榜日报 2026-12-14

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-14 10:58 UTC

---

今日发现（2026-12-14）：本次首次进入日报的 5 个 Skill 分成两条主线：Remotion 的版本升级、地图动画与应用搭建，以及 Google Agent 项目的脚手架和云部署。前者进入 Trending（24 小时趋势），后者进入 Hot（小时爆发）；以下安装量均为给定榜单数据，不代表今日新增。

## [remotion-upgrade](https://www.skills.sh/remotion-dev/skills/remotion-upgrade)
- **它做什么**：为 Remotion 项目执行一致性升级，先识别包管理器、工作区和锁文件，再决定使用 CLI 还是手动更新。目标不仅是升级 `remotion`，还包括统一全部已安装的 `@remotion/*` 版本、对齐相关辅助依赖，并更新项目内的 Remotion Skills。
- **适合谁用**：维护 Remotion 视频项目、工作区或多包仓库的开发者，尤其适合需要避免各 Remotion 包版本不一致的升级场景。
- **为什么现在值得看**：进入 Trending，安装量为 **7,391**。它提供的是包含依赖对齐、锁文件更新和差异审查的升级流程，而不只是修改一个版本号。
- **如何使用**：
  - Skill 安装方式：请在原页面查看安装方式。
  - 先检查项目清单和锁文件；本地已有 `@remotion/cli` 时运行：
    ```bash
    npx remotion upgrade
    ```
    该命令也会更新项目本地的 Remotion Skills，无需再执行手动升级。
  - 没有本地 CLI 时，先查询目标版本与依赖：
    ```bash
    npm view remotion version
    npm view @remotion/studio@<version> dependencies --json
    ```
    将全部 Remotion 依赖更新为同一个精确版本，按 Studio 的依赖版本对齐辅助包，再用项目包管理器更新锁文件，并执行来源列出的 Remotion Skills 更新命令。
  - 最后审查清单和锁文件差异；CLI 可用时追加运行 `npx remotion versions`。
- **注意**：必须保留无关改动、依赖所属分区，以及工作区或 catalog 约定。已安装的 `zod`、`mediabunny`、`@huggingface/transformers` 应按目标 Studio 依赖对齐；已安装的 `@mediabunny/*` 使用对应的 `mediabunny` 版本。

## [remotion-maps](https://www.skills.sh/remotion-dev/skills/remotion-maps)
- **它做什么**：为 Remotion 地图镜头提供技术选型入口，覆盖静态地图、Mapbox、MapLibre、MapTiler 和 CesiumJS。工作流是先根据镜头意图选定一种技术，再只读取该技术目录下的 `TECHNIQUE.md`，用于制作地图叠加动画、地理标注或地形飞越等镜头。
- **适合谁用**：制作地理叙事、地点介绍或地形飞越视频的 Remotion 开发者。使用前应先明确镜头是否需要卫星底图、球形地球、三维建筑或山地飞行视角。
- **为什么现在值得看**：进入 Trending，安装量为 **7,378**。它把地图镜头的视觉需求与技术依赖直接对应起来，适合在动手编码前缩小选型范围。
- **如何使用**：
  - 请在原页面查看安装方式。
  - 静态地图：获取卫星图，放入 `<Img>`，再在其上制作动画。
  - Mapbox：读取 `techniques/mapbox/TECHNIQUE.md`，适合需要默认样式、缩远后的球形地球或三维建筑的镜头。
  - MapLibre：读取对应技术文档，适合不使用 API Key 的方案。
  - MapTiler：用于在边界、河流、标签等地理要素上叠加标注；CesiumJS 则面向地形与山脉飞越、“飞行模拟器”视角。
- **注意**：来源要求**恰好选择一种技术**，只加载它的技术文档。Mapbox 需要 Key；MapLibre 被注明无需 API Key、完全免费，但不包含三维建筑。给定资料未包含各 `TECHNIQUE.md` 正文，具体依赖和实现命令需继续查阅。

## [remotion-saas](https://www.skills.sh/remotion-dev/skills/remotion-saas)
- **它做什么**：指导开发者把 Remotion 接入应用，范围从“填写表单后触发视频渲染”到复杂视频编辑器。它将工作拆为模板或框架选择、通过 `<Player>` 嵌入 React 预览，以及选择客户端或服务端渲染方案。
- **适合谁用**：构建视频生成 SaaS、视频编辑工具或应用内视频预览的开发者。React 项目可关注 `<Player>`；Vue、Angular 和 Svelte 项目则有各自的集成文档入口。
- **为什么现在值得看**：进入 Trending，安装量为 **7,365**。它关注的不只是视频制作，还包括预览嵌入和渲染部署选型，适合从单个视频项目走向应用产品时阅读。
- **如何使用**：
  - 请在原页面查看安装方式。
  - 先读 `framework.md` 选择模板或框架，再读 `player.md` 接入预览。
  - 阅读 `rendering.md` 比较客户端、服务端及 Lambda、Vercel、Node.js、Cloudflare 等渲染选项。
  - 非 React 项目按来源提供的 Vue、Angular 或 Svelte 文档继续集成。
- **注意**：给定 SKILL.md 是导航入口，未提供具体初始化命令，也未展开各渲染平台的依赖和限制；不能据此认定不同平台的能力或配置完全一致。

## [google-agents-cli-deploy](https://www.skills.sh/google/agents-cli/google-agents-cli-deploy)
- **它做什么**：将 agents-cli 项目部署到 Agent Runtime、Cloud Run 或 GKE，并组织目标选择、评测、部署审批、基础设施、身份和密钥配置。它还提供 CI/CD、回滚、CMEK、Agent Gateway 与 BigQuery 批量推理的分主题参考入口，但这些主题的细节不在给定正文中。
- **适合谁用**：准备把 Agent 原型推向 Google Cloud 的开发者和平台工程师。需要 `agents-cli`，并应先按项目框架的 Skill 核对部署约束；没有项目或批准的规格时，需先走设计与脚手架流程。
- **为什么现在值得看**：进入 Hot，安装量为 **241**。值得关注的是它把上线前评测、明确审批、Terraform 执行顺序与运行身份纳入同一流程，而非仅提供部署命令。
- **如何使用**：
  - 安装所需 CLI：
    ```bash
    uv tool install google-agents-cli
    ```
  - 先运行 `agents-cli info`，确认语言与部署目标；参数以 `agents-cli <cmd> --help` 为准。
  - 最后一次代码修改后运行 `agents-cli eval run` 及项目单元、集成测试，展示每个用例得分、最终 `RESULT:` 和测试结果，等待用户明确批准。
  - 首次向项目部署前执行只读检查：
    ```bash
    agents-cli deploy --dry-run
    ```
  - 完成必要的基础设施步骤并获批后，才执行：
    ```bash
    agents-cli deploy --project <id>
    ```
- **注意**：
  - **每次部署，包括重新部署，都必须在展示评测结果后获得用户明确同意。** 每次 Terraform apply 或 `--apply` 也须先展示计划摘要并等待批准。
  - Terraform 若要管理身份或可观测性，应先于首次部署应用；Agent Runtime 已先部署时再应用相关 Terraform，可能产生第二个 Agent。GKE 的部署流程另有针对性 Terraform 步骤。
  - `infra cicd` 即使不带 `--apply` 也会创建状态桶等资源并改写后端文件，运行前同样要询问。
  - 密钥应放入 Secret Manager，不应在聊天中接收密钥值；按单个 Secret 授权运行身份。Agent Runtime 的 `--secrets` 会替换已有集合，Cloud Run 则追加。
  - ADK Java、Kotlin、TypeScript 仅部署到 Cloud Run；需要 OAuth 用户同意的 Agent 应使用 Agent Runtime 并注册到 Gemini Enterprise。给定来源末尾已截断，环境变量和密钥清理参数的完整限制需继续查阅。

## [google-agents-cli-scaffold](https://www.skills.sh/google/agents-cli/google-agents-cli-scaffold)
- **它做什么**：从框架模板创建、接管或升级 agents-cli 项目，生成服务入口、A2A、评测文件、manifest 和部署接线。它要求先完成并批准设计规格，再搭脚手架、编写 Agent 代码；已有项目则可补齐项目结构，或合并新版模板。
- **适合谁用**：准备新建 Agent、将手写 Agent 纳入 agents-cli，或更新现有模板的开发者。需安装 `agents-cli`，并根据规格确定语言、框架和模板。
- **为什么现在值得看**：进入 Hot，安装量为 **240**。它与部署 Skill 形成前后衔接：先建立模板约定和可识别的项目结构，再按需补充部署目标与 CI/CD。
- **如何使用**：
  - 安装所需 CLI：
    ```bash
    uv tool install google-agents-cli
    ```
  - 先运行 `agents-cli info`。没有项目且规格已获批时，从父目录创建：
    ```bash
    agents-cli scaffold create <name> --agent <template> --prototype
    ```
    然后进入新目录，并把 `.agents-cli-spec.md` 移到项目根目录。
  - 手写项目使用 `agents-cli scaffold enhance`；可直接运行的 ADK 项目若只缺 manifest，可使用 `--from-adk-project`。
  - 升级模板先预览：
    ```bash
    agents-cli scaffold upgrade --dry-run
    ```
  - 最后用 `agents-cli info` 验证项目及语言；Python 项目还应检查服务导入：
    ```bash
    uv run python -c "import app.fast_api_app"
    ```
- **注意**：ADK Python 推荐模板为 `adk_python`；Java、Kotlin、TypeScript 模板标为实验性。应保留模板生成的 A2A 代码，来源明确提醒手写该接口会破坏 agent card。`--prototype` 跳过 CI/CD；无部署目标时也跳过 Terraform 和部署文件。`--force` 会覆盖脚手架文件并跳过三方合并；`--from-adk-project` 仅写 manifest，且不接受 `--deployment-target` 等模板参数。`--memory-bank` 仅适用于第一方 Claude Agent SDK 模板。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*