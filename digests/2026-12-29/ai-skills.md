# AI Skills 新上榜日报 2026-12-29

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-29 04:06 UTC

---

今日发现：2026-12-29 的 5 个新上榜 Skill 均来自 `spirit-sh/superpowers`，进入 Trending（24 小时趋势）榜，覆盖云端浏览器、图像生成、通用 AI 工具调用、JavaScript 集成和 3D 资产制作。它们围绕 inference.sh 形成了从命令行试跑到应用集成的工作流；下列安装量为给定榜单数据，并非今日新增。

## [agent-browser](https://www.skills.sh/spirit-sh/superpowers/agent-browser)
- **它做什么**：通过 inference.sh 控制云端 Playwright 浏览器，用页面快照中的 `@e` 元素引用执行点击、填表、选择、拖放和文件上传。还可执行页面 JavaScript、提取内容、截取整页截图，并在开启录制后于关闭会话时取得视频。
- **适合谁用**：需要网页数据采集、表单自动化、页面测试或浏览过程留档的开发者与 Agent 构建者。前置条件是安装 belt CLI、完成 `belt login`，并准备 `jq` 以读取返回的 `session_id`。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,445**。值得关注的是其明确规定了“打开页面—读取引用—执行动作—刷新引用—关闭会话”的操作流程，便于将浏览操作串成可重复执行的任务。
- **如何使用**：
  - 安装文档指定的 CLI Skill：`npx skills add belt-sh/cli`，随后执行 `belt login`。
  - 首次打开页面：
    ```bash
    RESULT=$(belt app run agent-browser --function open --session new --input '{"url":"https://example.com"}')
    SESSION_ID=$(echo "$RESULT" | jq -r '.session_id')
    ```
  - 根据返回的引用调用 `interact`；页面变化后重新读取快照，结束时关闭：
    ```bash
    belt app run agent-browser --function snapshot --session "$SESSION_ID" --input '{}'
    belt app run agent-browser --function close --session "$SESSION_ID" --input '{}'
    ```
- **注意**：首次调用必须使用 `--session new`，之后所有调用传入返回的会话 ID。导航会使旧引用失效；链接跳转、表单提交或动态内容加载后，应重新执行 `snapshot`。所有会话都必须关闭；只有打开时启用 `record_video`，`close` 才会返回视频。

## [ai-image-generator](https://www.skills.sh/spirit-sh/superpowers/ai-image-generator)
- **它做什么**：通过 belt CLI 调用多种图像应用，完成文生图、参考图编辑、局部重绘、LoRA 风格生成和放大。工作流还包括使用 `infsh/stitch-images` 拼接两张图，可用于产品概念图、社交媒体视觉素材和带文字的海报等产出。
- **适合谁用**：希望在脚本或 Agent 中接入图像生成的开发者，以及制作商品展示、插画和营销素材的团队。需要 belt CLI 和已登录的 inference.sh 账户。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,445**。它将模型选择与生成、编辑、放大、拼图命令集中在同一份说明中，适合作为图像任务的命令行入口。
- **如何使用**：
  - 安装 CLI Skill：`npx skills add belt-sh/cli`，执行 `belt login`。
  - 默认应用的启动命令：
    ```bash
    belt app run openai/gpt-image-2-6-flare --input '{"prompt":"sneakers, studio light","quality":"high"}'
    ```
  - 编辑时通过 `images` 传入参考图；放大和发现应用可用：
    ```bash
    belt app run falai/topaz-image-upscaler --input '{"image":"https://your-image.jpg"}'
    belt app list --category image
    ```
- **注意**：能力按应用区分，不能将表中某个模型的透明 PNG、4K、LoRA 或文字渲染能力视为所有模型都支持。文档默认选择 `openai/gpt-image-2-6-flare`，精确编辑则列出 Sunburst；具体任务应按参考表选择应用。

## [ai-agent-tools](https://www.skills.sh/spirit-sh/superpowers/ai-agent-tools)
- **它做什么**：提供 inference.sh 云端 AI 应用的通用命令行工作流，覆盖图像、视频、LLM、搜索、3D 和 Twitter/X 操作，无需本地 GPU。开发者可先发现应用、读取 schema、生成输入样例，再运行任务；长任务可异步提交并查询状态。
- **适合谁用**：需要用统一 CLI 编排多类 AI 服务的开发者、自动化脚本维护者和 Agent 构建者。适合本地终端，也提供非交互式 shell 的认证方式。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,445**。相比单一生成工具，它更值得作为基础工作流参考，尤其是输入 schema 检查、异步任务和本地文件上传环节。
- **如何使用**：
  - 安装 CLI Skill：`npx skills add belt-sh/cli`。来源也给出 CLI 安装与登录命令：
    ```bash
    curl -fsSL https://cli.inference.sh | sh
    belt login
    ```
  - 推荐按以下顺序检查并运行：
    ```bash
    belt app search "flux"
    belt app get google/veo-3-1-fast
    belt app sample google/veo-3-1-fast --save input.json
    belt app run google/veo-3-1-fast --input input.json
    ```
  - 长任务添加 `--no-wait`，再以 `belt task get <task-id>` 查询。
- **注意**：非 TTY 环境可用 `printf %s "$KEY" | belt login --key-stdin`，或设置 `INFERENCE_API_KEY`；旧变量 `INFSH_API_KEY` 已弃用。无 TTY 的网页登录流程需要在同一机器上于 5 分钟内执行 `belt login --code <code>`。接收 URL 的输入字段也接受本地路径，CLI 会上传文件，并非仅在本地处理。

## [javascript-sdk](https://www.skills.sh/spirit-sh/superpowers/javascript-sdk)
- **它做什么**：使用 `@inferencesh/sdk` 在 JavaScript/TypeScript 中调用应用、上传文件、接收流式进度，并通过会话复用执行环境。还可调用工作区 Agent 模板，或组合自定义工具、应用工具、子 Agent 和 Skill 内容构建临时 Agent，并处理工具审批。
- **适合谁用**：将 inference.sh 接入 Node.js 服务、React/Next.js 前端或其他 Web 应用的开发者。要求 Node.js **18.0.0+**，或支持 `fetch` 的浏览器，并在账户设置中创建 API key。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **9,370**。它把 CLI 试跑之后的产品集成环节具体化，包含服务端代理、流式事件、工具调用和错误处理示例。
- **如何使用**：
  - 安装 SDK：`npm install @inferencesh/sdk`，也支持 `yarn add` / `pnpm add`。文档另列出 CLI Skill：`npx skills add belt-sh/cli`。
  - 服务端最小调用：
    ```typescript
    import { inference } from '@inferencesh/sdk';

    const client = inference({
      apiKey: process.env.INFERENCE_API_KEY
    });
    const result = await client.run({
      app: 'pruna/p-image',
      input: { prompt: 'A red kite over dunes' }
    });
    console.log(result.status, result.output);
    ```
  - 异步执行使用第二参数 `{ wait: false }`，再调用 `client.getTask(task.id)`；浏览器端通过 `inference({ proxyUrl: '/api/inference/proxy' })` 接入服务端代理。
- **注意**：API key 必须从环境变量读取，不应硬编码；浏览器代码不得使用 API key。标记了 `requireApproval()` 的工具必须先征求用户同意，处理调用时检查 `requiresApproval`。会话空闲超时范围为 **1–3600 秒**；应用缺少前置要求时，可读取 `RequirementsNotMetException.errors` 定位问题。

## [ai-3d-generator](https://www.skills.sh/spirit-sh/superpowers/ai-3d-generator)
- **它做什么**：通过 belt CLI 串联文字、图片或多视图生成 3D 模型、自动绑定骨骼与蒙皮、添加预设动画，以及生成 PBR 材质。按所选应用可产出低多边形或四边面网格、分件模型、STL 打印模型，以及 basecolor、normal、roughness 等材质贴图。
- **适合谁用**：制作游戏资产、角色原型、产品可视化、AR/VR 模型或材质库的开发者与技术美术。需要 belt CLI、完成登录，并按目标应用准备图片、多视图或模型文件。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **9,017**。值得关注的是它不仅列出模型，还提供了从输入图到网格、再到骨骼绑定的串联流程，以及费用估算和参数互斥规则。
- **如何使用**：
  - 安装 CLI Skill：`npx skills add belt-sh/cli`，执行 `belt login`。
  - 先查看输入并估价，再生成：
    ```bash
    belt app sample tripo/tripo-3-1
    belt app estimate tripo/tripo-3-1 --input input.json
    belt app run tripo/tripo-3-1 --input input.json
    ```
  - 最小生成示例：
    ```bash
    belt app run tripo/tripo-3-1 --input '{"prompt":"a low-poly treasure chest"}'
    ```
  - 查找其他应用使用 `belt app list --category 3d`；生成模型后，可将模型 URL 传给 `tripo/tripo-rig` 添加绑定及预设动画。
- **注意**：运行前须估算费用，多视图输入须以前视图为首。Tripo 的 `generate_parts` 要求同时设 `texture: false`、`pbr: false`；Hunyuan 绑定要求双臂展开的 T-pose。Tripo 绑定输入最大 **150 MB**、最多 **5 个预设动画**；Hunyuan 绑定仅接收最大 **60 MB** 的 T-pose FBX/OBJ 人形模型。不同应用的裸网格开关不同，不能混用。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*