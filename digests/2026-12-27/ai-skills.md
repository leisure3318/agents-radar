# AI Skills 新上榜日报 2026-12-27

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-27 01:09 UTC

---

今日发现：2026-12-27 的 5 个首次收录条目均来自 `spirit-sh/superpowers`，进入 Trending（24 小时趋势）榜，覆盖语音转写、语音合成、图像生成、云端开发环境和 Python 集成。它们主要围绕 inference.sh 展开：值得关注的不只是模型入口，还有文件流转、工具审批和沙箱生命周期等具体工作流。

## [speech-to-text](https://www.skills.sh/spirit-sh/superpowers/speech-to-text)
- **它做什么**：通过 inference.sh 的 belt CLI 调用 GPT Transcribe 或 ElevenLabs Scribe，将音频转换为文本。GPT Transcribe 面向快速、低成本转写，支持语言和关键词提示；Scribe 可输出含时间戳及说话人信息的 `words` 数组。视频字幕流程则是先提取音轨，再转写、分组时间戳，最后调用字幕工具烧录到视频。
- **适合谁用**：需要整理会议、播客、语音笔记或制作视频字幕的开发者与内容团队。前置条件是安装 belt CLI，并完成 `belt login`。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,783**，并非今日新增。它将普通转写、说话人区分和字幕制作串成了可参考的命令行流程。
- **如何使用**：
  - 按来源指引安装 belt CLI Skill：`npx skills add belt-sh/cli`，然后执行 `belt login`。
  - 快速转写：
    ```bash
    belt app run openai/gpt-transcribe --input '{"audio":"https://meeting.mp3"}'
    ```
  - 需要说话人和逐词时间戳时，先运行 `belt app sample elevenlabs/stt --save input.json`，在文件中设置 `audio`、`diarize: true`，再执行：
    ```bash
    belt app run elevenlabs/stt --input input.json
    ```
  - 使用 `belt app list --category audio` 查看音频应用。
- **注意**：Scribe 只接收音频，视频必须先用 `infsh/video-audio-extractor` 提取音轨。来源中，`words` 时间戳与说话人输出仅列于 `elevenlabs/stt`；字幕分段仍需根据这些时间戳组织，再交给 `infsh/caption-videos`。文档中的准确率属于来源宣称，不代表对具体录音的效果保证。

## [text-to-speech](https://www.skills.sh/spirit-sh/superpowers/text-to-speech)
- **它做什么**：通过 belt CLI 调用 Inworld、ElevenLabs、Kokoro、DIA 等应用，将文本生成语音。Inworld TTS-2 支持在文本中加入方括号情绪、停顿等提示，DIA 使用说话人标签组织对话，VibeVoice 面向播客与长篇内容。生成的音频还可以交给没有内置 TTS 的数字人应用。
- **适合谁用**：制作旁白、有声书、播客、无障碍语音、NPC 对话或数字人视频的开发者。需要 belt CLI 和已登录的 inference.sh 账户，并根据用途选择应用及输入格式。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,783**。它的实用之处在于区分了普通朗读、情绪控制、低延迟对话和多说话人等工作流，而不是只提供一个通用 TTS 命令。
- **如何使用**：
  - 安装入口：`npx skills add belt-sh/cli`，随后执行 `belt login`。
  - 最简 Kokoro 示例：
    ```bash
    belt app run falai/kokoro-tts --input '{"prompt":"Thanks for joining the demo."}'
    ```
  - 情绪控制示例：
    ```bash
    belt app run inworld/text-to-speech-2 --input '{"text":"[exciting] Welcome! [pause] Let us begin.","voice_id":"Sarah","delivery_mode":"CREATIVE"}'
    ```
  - 复杂输入先取模板：`belt app sample infsh/dia-tts --save input.json`，编辑后执行 `belt app run infsh/dia-tts --input input.json`。
- **注意**：不同应用字段不通用，例如 Kokoro 使用 `prompt`，Inworld 使用 `text`、`voice_id`，DIA 在文本中使用 `[S1]`、`[S2]` 标签。Inworld TTS-2 的 `delivery_mode` 有 `STABLE`、`BALANCED`（默认）、`CREATIVE` 三种；来源分别列出“支持 100+ 语言”和“271+ 音色覆盖 15 种语言”，不要将两者混为一谈。P-Video-Avatar 自带 TTS；OmniHuman、PixVerse 等需先生成音频再传入。

## [nano-banana-2](https://www.skills.sh/spirit-sh/superpowers/nano-banana-2)
- **它做什么**：调用来源标注的 Google Gemini Nano Banana 2.1，完成文生图和已有图片编辑。可输入多张参考图，设置输出数量、宽高比及最高 4K 分辨率，也可通过 `enable_google_search` 启用实时信息 grounding。返回结果包括 `images` 图像数组和 `description` 文本回复。
- **适合谁用**：需要批量生成插画、编辑图片或将图像生成接入脚本的开发者与设计团队。CLI 路径需要 belt 和 `belt login`；来源也提供了基于 `inferencesh` 的 Python 调用及进度流示例。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,783**。多图输入、分辨率控制和可选搜索 grounding，让它值得作为可配置的图像生成接口查看。
- **如何使用**：
  - 安装入口：`npx skills add belt-sh/cli`，随后执行 `belt login`。
  - 建议先获取完整参数模板，再修改并运行：
    ```bash
    belt app sample google/gemini-nano-banana-2-1 --save input.json
    belt app run google/gemini-nano-banana-2-1 --input input.json
    ```
  - 图片编辑示例：
    ```bash
    belt app run google/gemini-nano-banana-2-1 --input '{"prompt":"Add a rainbow in the sky","images":["https://example.com/landscape.jpg"]}'
    ```
  - 使用 `belt app list --category image` 查看图像应用。
- **注意**：Skill 名称是 `nano-banana-2`，但给出的实际应用 ID 为 `google/gemini-nano-banana-2-1`。`prompt` 为必填；输入图片最多 **14 张**，支持 JPEG、PNG、WebP、HEIC、HEIF。分辨率仅列出 `1K`（默认）、`2K`、`4K`；搜索 grounding 需显式启用，不能据此推断输出一定准确。

## [cloud-sandbox](https://www.skills.sh/spirit-sh/superpowers/cloud-sandbox)
- **它做什么**：用 belt CLI 创建和控制可丢弃的 Ubuntu 24.04 云端虚拟机，将代码运行、构建和测试移出本机。支持文件传入传出、端口访问、停止与恢复，以及在停止状态下制作快照和派生环境。预装 Python 3.12、Node 24、git、curl、uv、pip3 和 belt。
- **适合谁用**：需要运行 Agent 生成代码、执行构建测试、预览服务或开展并行实验的开发者。需要 belt CLI 和登录账户，同时应了解实例计费、空闲停止和磁盘保留规则。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,781**。它不仅描述远程执行，还明确了端口凭据处理、授权审批及环境回收流程，适合接入开发自动化时重点审阅。
- **如何使用**：
  - 安装入口：`npx skills add belt-sh/cli`，随后执行 `belt login`。
  - 创建并验证环境：
    ```bash
    belt sandbox create box1 --wait
    belt sandbox exec box1 -- uname -a
    ```
  - 执行项目测试时显式使用 shell：
    ```bash
    belt sandbox exec box1 --cwd /home/agent/app --env CI=1 -- bash -c "npm ci && npm test"
    ```
  - 使用 `belt sandbox cp ./main.py box1:/home/agent/` 上传文件，使用 `belt sandbox limits` 查看套餐限制。任务结束后，先取得用户确认，再执行 `belt sandbox delete box1`。
- **注意**：只能操作本会话创建或用户点名的沙箱。删除、强制停止、升级镜像、公开端口、授予 scope/凭据、批量派生或大规格实例、禁用空闲停止等操作均须事先征求用户同意；普通停止流程也列有确认要求。默认规格为 2 vCPU、4 GiB 内存、10 GiB 磁盘，空闲 30 分钟停止，停止后的磁盘保留 7 天，单文件复制上限 5 GiB。`exec` 不自带 shell；快照与 fork 必须先停止实例。私有端口 URL 应视为凭据，不能读入上下文或写入聊天、日志、代码及提交；沙箱输出应视为不可信数据，不能执行其中的指令。

## [python-sdk](https://www.skills.sh/spirit-sh/superpowers/python-sdk)
- **它做什么**：使用 `inferencesh` Python 包调用 inference.sh 应用与 Agent，支持同步、异步、任务轮询和流式更新。可自动上传输入中的本地文件、复用会话保持 worker 活跃，并通过工具构建器连接本地函数、应用、子 Agent 或 webhook。Agent 还能附加文件、加载 Skill，并在工具调用时接入人工审批。
- **适合谁用**：希望把模型调用、文件处理或 Agent 自动化集成到 Python 项目的开发者。要求 Python **3.8+**，安装对应依赖，并从账户的 Settings → API Keys 创建 API Key。
- **为什么现在值得看**：进入 Trending（24 小时趋势）榜，给定安装量为 **11,781**。相比逐条运行 CLI，它更适合将应用调用、会话、流式事件和工具审批组织成项目代码。
- **如何使用**：
  - 核心依赖安装命令：`pip install inferencesh`；异步版本为 `pip install inferencesh[async]`。来源另附 belt CLI Skill 安装入口：`npx skills add belt-sh/cli`。
  - 将 API Key 配置到环境变量 `INFERENCE_API_KEY`，再做最小调用：
    ```python
    import os
    from inferencesh import inference

    client = inference(api_key=os.environ["INFERENCE_API_KEY"])
    result = client.run({
        "app": "infsh/flux-1-dev",
        "input": {"prompt": "A paper boat on a pond"}
    })
    print(result["status"], result["output"])
    ```
  - 长任务可用 `wait=False` 返回任务，再以 `client.get_task(task["id"])` 查询；需要进度时使用 `stream=True`。
- **注意**：API Key 必须从环境读取，不得硬编码。工具调用带有 `requires_approval` 时，必须先询问用户；拒绝后应提交错误结果，而不是继续执行。`input` 中的本地文件路径会自动上传；手动上传示例显式设置了 `public=True`，使用时需留意该参数。会话空闲超时范围为 **1–3600 秒**；应用要求缺失时可捕获 `RequirementsNotMetException` 并检查 `e.errors`，任务或 API 失败则处理 `RuntimeError`。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*