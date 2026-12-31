# AI Skills 新上榜日报 2026-12-31

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-31 02:05 UTC

---

今日发现：2026-12-31 的「AI Skills 新上榜」有 5 个首次进入本日报的条目，均来自 `spirit-sh/superpowers`，登上 Trending（24 小时趋势）榜。它们主要将内容制作规范与 inference.sh 的 belt CLI 串联起来，覆盖缩略图、自动化、音效、讲解视频和融资演示稿；下列安装量为给定榜单数据，并非今日新增。

## [youtube-thumbnail-maker](https://www.skills.sh/spirit-sh/superpowers/youtube-thumbnail-maker)
- **它做什么**：通过 inference.sh 图像应用生成 YouTube 缩略图，并按尺寸、对比度、文字可读性和界面遮挡区域进行检查。工作流包括选择构图模板、生成图片、缩至 120 px 宽预览，以及每次只改变一个变量的 A/B 变体制作；它提供的是设计与检查流程，不是自动测量点击率的工具。
- **适合谁用**：视频创作者、频道运营和制作产品教程封面的开发者。前置条件是安装 belt CLI，并完成 `belt login`。
- **为什么现在值得看**：当前位于 Trending（24 小时趋势）榜，安装量为 **11,643**。值得关注的是它把“小尺寸可读性”和平台遮挡位置纳入验收，而不只给出一段生图提示词。
- **如何使用**：
  - 安装 Skill：`npx skills add spirit-sh/superpowers@youtube-thumbnail-maker`
  - 安装配套 CLI Skill：`npx skills add belt-sh/cli`；按来源安装指引配置 belt CLI 后执行 `belt login`。
  - 最小生成示例：
    ```bash
    belt app run falai/flux-dev-lora --input '{"prompt":"YouTube thumbnail, one clear focal point, blue and orange, high contrast","width":1280,"height":720}'
    ```
  - 将结果缩至 **120 px 宽**检查主体、情绪和文字；A/B 变体可用 `--no-wait` 并行提交，但每次只改一个变量。用 `belt app list` 查看可用应用。
- **注意**：来源要求图片至少 1280×720、推荐 1920×1080，比例 16:9，文件不超过 2 MB，格式为 JPG、GIF 或 PNG。最多 3 种颜色；文字最多 6 个词，缩小后不清晰就删除。关键元素应避开右下角、左下角和外边缘，缩略图必须与视频内容一致；文中关于人脸与 CTR 的说法属于来源建议，不构成效果保证。

## [ai-automation-workflow-builder](https://www.skills.sh/spirit-sh/superpowers/ai-automation-workflow-builder)
- **它做什么**：用 belt CLI 与 Bash 脚本组织批处理、顺序流水线、并行任务、条件分支及重试降级。实际示例包括“检索→文章→配图→社交摘要”、定时生成内容和逐文件分析，并提供 cron、日志、Webhook 告警及 Python 调用 CLI 的写法。
- **适合谁用**：需要批量生成内容、处理数据或运行周期性 AI 任务的开发者。依赖 belt CLI 与登录状态；采用相应示例时，还需要 Bash、cron、Python 或可接收告警的 Webhook。
- **为什么现在值得看**：当前位于 Trending（24 小时趋势）榜，安装量为 **11,641**。它的关注点不只是串联模型，还明确要求检查退出码、保存中间结果、控制调用频率并处理任务失败。
- **如何使用**：
  - 安装 Skill：`npx skills add spirit-sh/superpowers@ai-automation-workflow-builder`
  - 安装配套 CLI Skill：`npx skills add belt-sh/cli`；配置 belt CLI 后执行 `belt login`。
  - 先跑通单次任务：
    ```bash
    belt app run pruna/flux-dev --input '{"prompt":"Quote background, minimalist design"}'
    ```
  - 再按批量、顺序、并行或重试模板编写脚本，添加日志和告警。重复任务通过 `crontab -e` 配置，例如：
    ```cron
    0 9 * * * /path/to/daily_content.sh >> /var/log/ai-automation.log 2>&1
    ```
  - 用 `belt app list` 查看应用，并检查每次调用的退出码与保存结果。
- **注意**：来源明确要求 API 调用间隔、逐次检查退出码、操作日志、幂等性、失败告警、中间结果落盘和超时。**示例脚本并未完整实现所有要求**，例如 Python 示例没有设置超时，不能仅凭复制示例就视为已满足全部运行约束。

## [elevenlabs-sfx-generator](https://www.skills.sh/spirit-sh/superpowers/elevenlabs-sfx-generator)
- **它做什么**：通过 inference.sh 的 `elevenlabs/sound-effects` 将文字描述转换为音效，可设置时长及提示词约束程度。除环境声、转场、游戏与 UI 音效外，还提供将生成音效合并到视频、保留原视频音轨的流程。
- **适合谁用**：视频剪辑师、游戏开发者、播客及演示内容制作者。需要 belt CLI 和已登录账户；合并视频时还需提供视频文件及生成音效的 URL。
- **为什么现在值得看**：当前位于 Trending（24 小时趋势）榜，安装量为 **11,641**。它提供了明确的参数范围，以及“生成音效→保存响应→提取音频 URL→合并视频”的可操作路径。
- **如何使用**：
  - 安装 Skill：`npx skills add spirit-sh/superpowers@elevenlabs-sfx-generator`
  - 安装配套 CLI Skill：`npx skills add belt-sh/cli`；配置 belt CLI 后执行 `belt login`。
  - 生成并保存结果：
    ```bash
    belt app run elevenlabs/sound-effects --input '{"text":"Heavy rain on a metal roof","duration_seconds":10,"prompt_influence":0.7}' > sfx.json
    ```
  - 从响应中取得音频 URL 后合并：
    ```bash
    belt app run infsh/video-audio-merger --input '{"video_file":"video.mp4","audio_file":"<sfx-url>","preserve_original_audio":true}'
    ```
  - 用 `belt app list --category audio` 查看音频应用。
- **注意**：`text` 最长 1000 字符；`duration_seconds` 为 0.5–22 秒，省略时自动决定；`prompt_influence` 为 0–1，默认 0.3。提示词应明确动作、材质、环境和情绪。来源描述含“royalty-free”，但未提供具体许可条款，不能据此推导所有用途均获授权。

## [explainer-video-script-and-visuals](https://www.skills.sh/spirit-sh/superpowers/explainer-video-script-and-visuals)
- **它做什么**：提供从讲解脚本、旁白和分镜生成，到片段合并、音轨叠加与字幕制作的多应用流程。内含 30 秒功能介绍、60 秒问题—解决方案、90 秒前后对比等脚本结构，并用句长、语速和镜头时长控制节奏。
- **适合谁用**：制作产品 Demo、入门引导、功能讲解和社交短视频的开发者及内容团队。需要 belt CLI、登录状态，并准备产品核心信息、脚本和各步骤产出的媒体文件。
- **为什么现在值得看**：当前位于 Trending（24 小时趋势）榜，安装量为 **11,640**。它将脚本节奏与实际合成接口连起来，尤其明确了字幕接口接受定时文本，而非直接传入 SRT 文件。
- **如何使用**：
  - 安装 Skill：`npx skills add spirit-sh/superpowers@explainer-video-script-and-visuals`
  - 安装配套 CLI Skill：`npx skills add belt-sh/cli`；配置 belt CLI 后执行 `belt login`。
  - 用 `belt app run falai/dia-tts --input '{"text":"[S1] Your narration here."}'` 生成旁白；通过 `google/veo-3-1-fast` 等应用生成分镜，独立场景可加 `--no-wait` 并行提交。
  - 使用 `infsh/media-merger` 合并场景，再用 `infsh/video-audio-merger` 添加旁白。字幕调用示例：
    ```bash
    belt app run infsh/caption-videos --input '{"video_file":"final-with-audio.mp4","segments":[{"start":0.0,"end":2.5,"text":"第一句字幕"}]}'
    ```
  - 验收时检查开头 3 秒、旁白与画面同步、字幕可读性及人声清晰度。
- **注意**：来源要求一个视频只传达一个核心信息，每句最多 15 个词，标准旁白不超过 150 wpm；技术内容参考 120 wpm，这些均是词速口径，不应直接当作中文字速。必须添加字幕，`segments` 要提供起止时间，**不要传 SRT 文件**。若使用配乐，来源要求纯器乐，并在人声期间压低 6–12 dB；文中“85% 社交视频静音观看”的说法未附来源。

## [pitch-deck-design](https://www.skills.sh/spirit-sh/superpowers/pitch-deck-design)
- **它做什么**：按 12 页融资框架编排商业叙事，并将文字页和图表渲染为 1920×1080 图片。文字页采用 HTML 渲染，增长、市场和竞争定位等图表使用 Python／matplotlib，配套统一字体、颜色、边距和数据展示规则。
- **适合谁用**：准备融资路演、Demo Day、投资人介绍或资助申请的创业团队。需要 belt CLI、登录状态，以及可核实的市场、业务、财务和团队资料。
- **为什么现在值得看**：当前位于 Trending（24 小时趋势）榜，安装量为 **11,639**。它将融资叙事与可执行的页面渲染分开处理，适合希望用代码统一版式、重复生成页面的开发者。
- **如何使用**：
  - 安装 Skill：`npx skills add spirit-sh/superpowers@pitch-deck-design`
  - 安装配套 CLI Skill：`npx skills add belt-sh/cli`；配置 belt CLI 后执行 `belt login`。
  - 先按“标题→问题→方案→产品→市场→商业模式→进展→竞争→团队→财务→融资请求→联系”准备内容。
  - 用 `belt app run infsh/html-to-image --input '{"html_content":"<你的幻灯片 HTML>"}'` 渲染文字页；图表通过 `infsh/python-executor` 的 `code` 字段执行 matplotlib 代码，画布采用 `figsize=(19.2, 10.8)`、`dpi=100`。
  - 逐页核对来源标注、版式一致性及融资金额、资金用途和时间表。
- **注意**：来源产出是幻灯片图片，未给出可编辑 PPTX 导出流程。要求每页一个观点、每条最多 6 个词、每页最多 6 条；建议 12–15 页，绝不超过 20 页，产品部分最多 2 页、团队页最多 4 人。不使用饼图或竞品功能矩阵，竞争页改用 2×2 定位图；每个数据点必须注明来源。示例数字和引用不能直接当作真实业务证据。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*