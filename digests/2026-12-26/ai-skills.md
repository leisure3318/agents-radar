# AI Skills 新上榜日报 2026-12-26

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-26 01:58 UTC

---

**今日发现**：2026-12-26，本期 5 个首次收录的 Skill 均来自 `spirit-sh/superpowers`，进入 skills.sh Trending（24 小时趋势）榜，核心是通过 inference.sh 的 `belt` CLI 调用云端 AI 应用。它们覆盖通用调用、视频、语言模型和图像工作流；其中 `agent-tools` 与 `infsh-cli` 的文档内容高度重合，选型时不必将其视为两套不同平台。

## [agent-tools](https://www.skills.sh/spirit-sh/superpowers/agent-tools)
- **它做什么**：为 Agent 提供 inference.sh 云端应用的统一命令行工作流，覆盖图像、视频、LLM、搜索、3D 和 Twitter/X 自动化。核心步骤是发现应用、读取输入 schema、生成输入文件、执行任务，再查询长任务状态；无需本地 GPU。
- **适合谁用**：需要把多类 AI 服务接入终端、脚本或 Agent 的开发者，例如串联搜索、模型分析和内容生成。前置条件是安装 `belt` CLI 并完成认证。
- **为什么现在值得看**：当前位于 Trending（24 小时趋势）榜，给定安装量为 **11,622**，是本期安装量最高的条目。值得关注的是其完整的应用发现与执行流程，而非把这一数字理解为今日新增。
- **如何使用**：
  ```bash
  # 安装文档推荐的 CLI Skill
  npx skills add belt-sh/cli

  # 安装 CLI 并登录
  curl -fsSL https://cli.inference.sh | sh
  belt login

  # 查找应用、检查 schema、生成输入并运行
  belt app search "flux"
  belt app get google/veo-3-1-fast
  belt app sample google/veo-3-1-fast --save input.json
  belt app run google/veo-3-1-fast --input input.json
  ```
  长任务可添加 `--no-wait`，随后用 `belt task get <task-id>` 查询。
- **注意**：非交互环境可用 `printf %s "$KEY" | belt login --key-stdin`，或设置 `INFERENCE_API_KEY`；旧变量 `INFSH_API_KEY` 已弃用。无 TTY 时的认领码须在 **5 分钟内、同一机器上**提交。接受 URL 的字段也接受本地路径，但 CLI 会上传文件。文档称安装器会校验 SHA-256，安装了 `cosign` 时还会验证 Sigstore 签名；这些是来源说明，不代表独立安全审计结论。

## [ai-video-generation](https://www.skills.sh/spirit-sh/superpowers/ai-video-generation)
- **它做什么**：通过 `belt` 调用文档所列的 40 多个视频应用，覆盖文生视频、图生视频、参考图生成、视频编辑、口型同步及数字人动画。还可接续视频放大、拟音和转场拼接，形成从生成到后处理的工作流。
- **适合谁用**：制作社交媒体短片、营销素材、产品演示和讲解视频的开发者与内容团队。需要安装并登录 `belt`，图生视频、数字人和口型同步任务还需准备对应图片、音频或视频素材。
- **为什么现在值得看**：当前进入 Trending（24 小时趋势）榜，给定安装量为 **11,621**。它的实用价值在于按任务整理应用入口，并列出不同模型的时长、分辨率和输入限制，便于初步选型。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app list --category video

  # 文生视频
  belt app run google/veo-3-1-fast --input '{"prompt": "time-lapse of a flower opening in a garden"}'

  # 图生视频
  belt app run alibaba/wan-2-7-i2v --input '{"first_frame": "https://your-image.jpg", "prompt": "slow camera push-in"}'

  # 为已有无声视频生成拟音
  belt app run infsh/mmaudio --input '{"video_input": "https://silent-video.mp4", "prompt": "footsteps on gravel"}'
  ```
  CLI 安装入口为来源文档给出的 [cli-install.md](https://raw.githubusercontent.com/spirit-sh/superpowers/refs/heads/main/cli-install.md)。后处理可选 `falai/topaz-video-upscaler` 或 `infsh/media-merger`。
- **注意**：不同应用的限制不可混用：文档列出 Seedance 2.5 为 **4–30 秒、最高 1080p**，Runway Gen-4.5 为 **2–10 秒**，HappyHorse T2V 最长 **15 秒**。`falai/pixverse-lipsync` 必须提供视频输入；其内置 TTS 可用 `text` 替代 `audio`，并可选传 `voice_id`。

## [llm-models](https://www.skills.sh/spirit-sh/superpowers/llm-models)
- **它做什么**：通过 inference.sh 应用调用语言模型，文档列出 Claude、Gemini、Kimi 和 GLM 等入口。各应用采用统一输入字段，可用于问答、代码生成、写作、分析和 Agent 工作流，并可通过输入文件配置系统提示词等选项。
- **适合谁用**：希望通过同一 CLI 调用多个模型应用的开发者，适合脚本化文本处理、编码助手和多步骤任务。前置条件是安装 `belt` 并登录。
- **为什么现在值得看**：当前进入 Trending（24 小时趋势）榜，给定安装量为 **11,621**。值得看的是统一的输入方式，有助于减少切换应用时修改命令结构的工作；来源未提供模型实测对比。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login

  belt app run anthropic/claude-sonnet-5-5 --input '{"text": "Explain how DNS resolution works"}'

  # 生成样例，编辑后执行
  belt app sample anthropic/claude-sonnet-5-5 --save input.json
  belt app run anthropic/claude-sonnet-5-5 --input input.json

  # 发现其他应用
  belt app search "claude"
  belt app search "gemini"
  ```
  CLI 安装说明见来源提供的 [cli-install.md](https://raw.githubusercontent.com/spirit-sh/superpowers/refs/heads/main/cli-install.md)。
- **注意**：文档明确将 `text` 列为必填项，其余字段包括 `system_prompt`、`temperature`、`max_tokens`、`images` 和 `tools`。所给资料没有提供上下文长度、速率限制或完整计费信息；模型名称与能力定位均为来源列示，不代表独立验证。

## [ai-image-generation](https://www.skills.sh/spirit-sh/superpowers/ai-image-generation)
- **它做什么**：通过 `belt` 生成、编辑和放大图像，文档列出 GPT-Image、FLUX、Gemini、Grok、Seedream、Reve 等应用。工作流包括提示词生成图片、传入参考图进行编辑，以及调用独立工具放大或拼接图片，可用于产品效果图、插画和营销视觉素材。
- **适合谁用**：需要将图像制作接入开发流程的设计工具开发者、内容团队和自动化工程师。需安装并登录 `belt`；图像编辑需提供参考图片。
- **为什么现在值得看**：当前进入 Trending（24 小时趋势）榜，给定安装量为 **11,621**。其价值在于区分生成、精确编辑、LoRA 风格、文字渲染与后处理入口，而不是仅给出一个通用生图命令。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app list --category image

  # 文档默认的文生图应用
  belt app run openai/gpt-image-2-6-flare --input '{"prompt": "sneakers, studio light", "quality": "high"}'

  # 参考图编辑
  belt app run openai/gpt-image-2-6-sunburst --input '{"prompt": "change the background to a beach at sunset", "images": ["https://your-image.jpg"]}'

  # 放大图片
  belt app run falai/topaz-image-upscaler --input '{"image": "https://your-image.jpg"}'
  ```
  CLI 安装说明见来源提供的 [cli-install.md](https://raw.githubusercontent.com/spirit-sh/superpowers/refs/heads/main/cli-install.md)；两图拼接入口为 `infsh/stitch-images`。
- **注意**：参数随应用变化：示例中编辑使用 `images` 数组，放大使用单个 `image` 字段，不能直接混用。透明 PNG、LoRA、4K 或文字渲染等能力只在对应应用条目中列出，并非所有图像应用均支持；来源也未给出统一的尺寸或批量限制。

## [infsh-cli](https://www.skills.sh/spirit-sh/superpowers/infsh-cli)
- **它做什么**：提供 inference.sh 的通用云端应用调用指南，涵盖图像、视频、LLM、搜索、3D、Twitter/X 和媒体工具。它与本期 `agent-tools` 的核心流程基本一致，重点是应用发现、输入 schema、文件上传和异步任务查询。
- **适合谁用**：希望把 inference.sh 作为统一命令行应用入口的开发者，尤其适合脚本和非交互 Agent 环境。需要安装 CLI、配置认证，无需本地 GPU。
- **为什么现在值得看**：当前进入 Trending（24 小时趋势）榜，给定安装量为 **11,621**。作为通用入口值得收藏，但与 `agent-tools` 高度重合；两者的安装量不应被解读为不同技术栈的独立采用人数。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  curl -fsSL https://cli.inference.sh | sh
  belt login

  belt app list
  belt app get google/veo-3-1-fast
  belt app sample google/veo-3-1-fast --save input.json
  belt app run google/veo-3-1-fast --input input.json --no-wait
  belt task get <task-id>
  ```
  自动化环境可设置 `INFERENCE_API_KEY`，或使用 `printf %s "$KEY" | belt login --key-stdin` 完成认证。
- **注意**：`INFSH_API_KEY` 是已弃用的旧环境变量。无 TTY 登录的认领码须在 **5 分钟内于同一机器**提交；本地路径作为 URL 字段输入时会触发上传。来源另提供不使用管道执行脚本的手动安装步骤，包括下载清单与压缩包、校验 SHA-256、解压和移动二进制文件；没有列出额外审批要求。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*