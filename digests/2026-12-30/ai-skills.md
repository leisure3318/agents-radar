# AI Skills 新上榜日报 2026-12-30

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-30 02:22 UTC

---

今日发现：2026-12-30 的「AI Skills 新上榜」聚焦视觉内容生产，5 个首次进入本日报的条目均来自 `spirit-sh/superpowers`，覆盖视频提示词、社媒轮播、Logo、分镜与角色设定。它们均进入 Trending（24 小时趋势）榜；下列安装量是给定榜单数据，不代表今日新增安装。

## [video-prompt-guide](https://www.skills.sh/spirit-sh/superpowers/video-prompt-guide)
- **它做什么**：将视频创意组织成“景别＋主体＋动作＋场景＋灯光＋风格＋技术参数”的结构化提示词，并通过 inference.sh 的视频应用运行。提供景别、运镜、灯光与风格词表，以及 Veo、Seedance、Wan、Grok 等应用的使用说明；核心产出是可迭代的单场景提示词及生成视频。
- **适合谁用**：需要制作产品演示、自然场景、城市纪实等视频的开发者和内容团队。前提是安装 belt CLI，并完成 inference.sh 登录。
- **为什么现在值得看**：进入 Trending（24 小时趋势），安装量为 **11,523**。值得关注的是它把提示词词表与实际调用命令放在同一流程中，便于从文字设计直接进入生成和迭代。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app list --category video
  belt app run google/veo-3-1-fast --input '{"prompt": "Cinematic tracking shot of a red sports car in Tokyo at night, neon reflections on wet streets, rain, 4K, shallow depth of field"}'
  ```
  先写基础场景，再补充主体细节，最后加入灯光、风格与技术词；每轮检查结果后继续调整。
- **注意**：依赖 belt CLI 和登录状态；来源另给出 CLI 安装说明地址：`https://raw.githubusercontent.com/spirit-sh/superpowers/refs/heads/main/cli-install.md`。每条提示词只写一个场景，必须包含运镜或主体动作、明确灯光，避免混合冲突美学。应用参数不能通用套用：来源注明 Seedance 时长为 4–30 秒，Grok 为 1–15 秒。

## [carousel-post-design](https://www.skills.sh/spirit-sh/superpowers/carousel-post-design)
- **它做什么**：规划社媒多页轮播，并使用 `infsh/html-to-image` 将每页 HTML 渲染为图片。默认采用 7 页结构：首屏吸引注意、第 2 页交代背景、第 3–6 页提供价值、第 7 页引导行动，同时统一字体、配色、边距和编号。
- **适合谁用**：将教程、工具清单、案例或产品知识制作成 Instagram、LinkedIn、Twitter/X 图文内容的开发者与运营团队。适合能调整 HTML/CSS、希望复用页面模板的工作流；需要 belt CLI 和登录。
- **为什么现在值得看**：进入 Trending（24 小时趋势），安装量为 **11,520**。它不仅提供文案结构，还包含页面字号、可读性要求与批量渲染方式，适合把内容生产做成可重复执行的流程。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app list
  ```
  先选结构，再依次制作首屏、内容页和 CTA 页。核心调用方式为：
  ```bash
  belt app run infsh/html-to-image --input '{"html_content":"<div style=\"width:1080px;height:1350px;background:#1e1b4b;color:white;padding:80px;box-sizing:border-box\"><h1>5 个 CSS 技巧</h1><p>Swipe →</p></div>"}'
  ```
  批量提交时可在各次调用后添加 `--no-wait`；需要插图时，来源使用 `falai/flux-dev-lora` 生成后放入页面。
- **注意**：依赖 belt CLI 和登录状态；这是图片生成流程，资料没有给出自动发布步骤。每页只讲一个要点，正文最多 30–40 个词、4–5 行；首屏需滑动提示，末页需 CTA。来源建议 Instagram、LinkedIn 使用 **1080×1350（4:5）**，正文对比度至少 **4.5:1**；Twitter/X 的参考上限为 4 页，不能直接照搬默认 7 页结构。

## [logo-design-generator](https://www.skills.sh/spirit-sh/superpowers/logo-design-generator)
- **它做什么**：用图像生成应用制作 Logo 概念，流程是选择标志类型、生成 5–10 个方向、精修最佳方案，再高分辨率输出并放大。它同时提供单色、缩小识别度、明暗背景测试和交付格式检查表；生成主体以图形标志为主，品牌文字需另行排版。
- **适合谁用**：需要探索初创品牌标志、应用图标、favicon 的开发者和设计师。需要 belt CLI、登录状态，以及后续处理文字或矢量文件的设计工具。
- **为什么现在值得看**：进入 Trending（24 小时趋势），安装量为 **11,520**。它明确区分“生成概念图”和“完成可交付 Logo”，对 PNG 输出、文字失真和矢量化环节都有具体提醒。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app run falai/flux-dev-lora --input '{"prompt": "flat vector logo of a compass rose, minimal geometric, single color, white background"}'
  ```
  用同类调用生成多个方向，选定后细化提示词。来源的最终高分辨率生成与放大命令为：
  ```bash
  belt app run bytedance/seedream-5-5 --input '{"prompt": "flat vector logo of a geometric compass rose, minimal clean design, navy blue single color, pure white background", "size": "2K"}'
  belt app run falai/topaz-image-upscaler --input '{"image": "path/to/best-logo.png", "upscale_factor": 4}'
  ```
  最后检查 16 px 下是否可辨、黑白反转是否成立，以及细线和小细节是否消失。
- **注意**：依赖 belt CLI 和登录状态。来源明确指出图像应用不能可靠渲染文字，应只生成图形，再用 Figma、Canva 或 Illustrator 添加名称；图像输出是 PNG，即使提示词写着 `flat vector logo`，也不等于获得 SVG。SVG 需在矢量工具中描摹或另行转换；颜色最多 2–3 种，且必须能以单色使用。

## [storyboard-maker](https://www.skills.sh/spirit-sh/superpowers/storyboard-maker)
- **它做什么**：先编写带场景编号和景别的镜头清单，再生成分镜图，并将图片拼成分镜板。它将 180 度轴线、动作衔接、视线匹配和画面运动方向纳入检查，每格还需标注景别、运镜、动作等信息，适合形成拍摄或生成视频前的视觉方案。
- **适合谁用**：广告、短片、动画等项目的前期策划人员，以及需要把脚本拆成镜头的开发团队。需要 belt CLI 和登录；跨格复用同一角色时，来源要求使用 FLUX LoRA。
- **为什么现在值得看**：进入 Trending（24 小时趋势），安装量为 **11,520**。相较于只生成单张画面，它的重点是镜头之间的连续性、节奏和标注，适合检查“每张都好看、连起来却不通顺”的问题。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app run falai/flux-dev-lora --input '{"prompt":"wide shot of a glass office building exterior, golden morning light, cinematic film still, slightly desaturated, warm color grade, 35mm lens, shallow depth of field","width":1248,"height":832}' --no-wait
  ```
  先完成镜头清单，再用相同风格后缀逐格生成。拼接时先横向成行，再纵向成页：
  ```bash
  belt app run infsh/stitch-images --input '{"image1":"panel_1_1.png","image2":"panel_1_2.png","orientation":"horizontal"}'
  belt app run infsh/stitch-images --input '{"image1":"row1.png","image2":"row2.png","orientation":"vertical"}'
  ```
  最后补齐每格的镜头、运动、时长、动作、对白和声音说明。
- **注意**：依赖 belt CLI 和登录状态；`infsh/stitch-images` 每次只接收两张图片，更多图片需链式调用。每场建议 5–8 个镜头，以 WS/EWS 建立空间，所有分镜保持相同画幅和风格后缀。跨越轴线需有意处理，并通过中性镜头或可见运镜过渡；来源没有给出 LoRA 训练命令或自动标注命令。

## [character-design-reference-sheet](https://www.skills.sh/spirit-sh/superpowers/character-design-reference-sheet)
- **它做什么**：通过固定人物描述、四视图、表情表、精确色值与 LoRA，减少多张生成图中的角色漂移。实际产出包括正面、四分之三侧面、侧面、背面参考图，至少 6 种表情，以及记录外观、色板、性格、风格和 LoRA 信息的角色设定文档。
- **适合谁用**：游戏美术、漫画、动画、视觉小说和系列插画团队。需要 belt CLI 和登录；长项目若采用 LoRA，还需准备训练素材和已训练模型。
- **为什么现在值得看**：进入 Trending（24 小时趋势），安装量为 **11,520**。它把角色一致性落实到描述锚点、色值、视图覆盖和模型参数，而不是只依赖重复同一句提示词，适合多场景角色资产生产。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  ```
  先写至少 50 个词的固定外观描述，后续仅更换动作、姿势或场景；以 **768×1024** 生成四视图，以 **512×512** 生成至少 6 种表情，再用 `infsh/stitch-images` 两两拼接。有已训练 LoRA 时，按来源格式传入：
  ```bash
  belt app run falai/flux-dev-lora --input '{
    "prompt": "maya_chen character, sitting at a cafe reading a book, warm afternoon light, candid photography style",
    "loras": [{"path": "path/to/maya-chen-lora.safetensors", "scale": 0.8}]
  }'
  ```
  并行生成可使用 `--no-wait`。
- **注意**：依赖 belt CLI 和登录状态；相同提示词不保证生成同一个角色。来源要求固定提示词结构、记录精确十六进制色值、明确年龄，并将眼睛颜色前置；背面视图例外，可省略眼睛颜色。项目需要 10 张以上图片时，来源建议训练 LoRA，使用 10–20 张同风格参考图及专用触发词，推荐权重 **0.7–0.9**；资料只提供训练建议和加载示例，没有完整训练命令。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*