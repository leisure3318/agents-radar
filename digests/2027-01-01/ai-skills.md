# AI Skills 新上榜日报 2027-01-01

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2027-01-01 02:22 UTC

---

今日发现：本次 5 个新上榜 Skill 均来自 skills.sh 的 Trending（24 小时趋势）榜，覆盖竞品研究、应用商店素材、双人配音、图片转视频和抠图，主要通过 inference.sh 的 `belt` CLI 串联工作流。以下安装量为榜单提供的安装量，**不是今日新增**；具体能力与限制均依据所给 SKILL.md 整理。

## [competitor-analysis-teardown](https://www.skills.sh/spirit-sh/superpowers/competitor-analysis-teardown)
- **它做什么**：把竞品调研组织成市场与公司检索、产品与价格核查、评论挖掘、UX 截图和对比报告的完整流程。产出包括功能矩阵、价格表、每家竞品的 SWOT、定位图、并排截图，以及一页执行摘要和详细报告。分析覆盖产品、定价、定位、增长、评论、内容和团队七个层面，而不只是罗列功能。
- **适合谁用**：产品经理、独立开发者、市场研究与销售支持团队；适合产品定位、融资材料和竞争策略研究。前置条件是安装 belt CLI 并完成登录，同时明确自己的产品和待比较的竞品。
- **为什么现在值得看**：当前进入 Trending，安装量为 **11,181**。值得关注的是它把检索证据转化为决策材料的步骤写得较完整，尤其要求检查最低席位、年付限制、超额费用等容易漏掉的价格条件。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app run tavily/search-assistant --input '{"query": "目标竞品 产品 定价 用户评价"}'
  belt app run tavily/extract --input '{"urls": ["https://rival.example.com/pricing"]}'
  belt app run infsh/agent-browser --input '{"url": "https://rival.example.com/signup"}'
  belt app list
  ```
  用 Tavily、Exa 搜集资料与评价，使用浏览器应用获取首页、定价页和注册页截图；随后按模板整理矩阵、价格和 SWOT，通过 `infsh/python-executor` 绘制定位图。
- **注意**：依赖 belt CLI 和登录态；来源将可用工具限定为 `Bash(belt *)`。建议只分析 **3–5 家直接竞品**，标注研究日期、每季度刷新，并如实写出竞品优势；每节应以业务影响收尾。`infsh/stitch-images` 每次只拼两张图，第三张需要与前次结果继续拼接。示例查询中的 2024 年是示例内容，不应照搬为本期研究时间。

## [app-store-screenshot-design](https://www.skills.sh/spirit-sh/superpowers/app-store-screenshot-design)
- **它做什么**：为 App Store 和 Google Play 规划并制作截图组及预览视频，涵盖画廊顺序、设备样机、功能标注、利益点文案和本地化。工作流从前几张截图的信息优先级出发，再生成图片与视频场景，最后检查尺寸、版本一致性和实验方案。
- **适合谁用**：移动应用开发者、ASO 运营和产品设计师；适合应用上架、重大版本更新及商店页面实验。需要 belt CLI、登录态，以及应用界面与目标市场信息。
- **为什么现在值得看**：当前进入 Trending，安装量为 **11,180**。它的价值不只是生成图片，而是把素材制作与截图排序、受益点表达、本地化和 Google Play 商店实验串成一套流程。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app run bytedance/seedream-5-5 --input '{"prompt": "app store screenshot style, app UI with feature callout arrows, white background", "size": "2K"}'
  belt app run google/veo-3-1-fast --input '{"prompt": "screen recording style, finger tapping and swiping through a mobile app with charts, smooth UI transitions"}'
  belt app list
  ```
  先确定画廊顺序与文案，再选择 Flux 或 Seedream 生成图片、Veo 生成预览场景；最后按来源检查清单核对目标平台尺寸、格式、本地化及当前版本 UI。
- **注意**：依赖 belt CLI 和登录态。来源要求前三张突出核心价值、最佳结果与差异点，文案最多两行、等效字号至少 30 pt，并明确不要使用设置或引导页。**示例生成尺寸不等于最终上架尺寸**，不能将生成结果直接视为符合平台规格；文中平台规格也仅为来源所列资料，并非本日报对 2027 年规则的独立核验。来源建议 Google Play 实验运行至少 7 天、分配至少 50% 流量，但不能据此保证统计显著性。

## [dialogue-audio-generator](https://www.skills.sh/spirit-sh/superpowers/dialogue-audio-generator)
- **它做什么**：核心流程使用 Dia TTS 将带说话人标签的脚本生成双人对话音频，通过标点、短句和笑声等提示调整节奏与表现。长对话按段生成，再用本地 ffmpeg 拼接，也可将完成的音轨合入视频。虽然简介提到 ElevenLabs，正文实际提供的是 Dia 调用流程，ElevenLabs 作为相关 Skill 列出。
- **适合谁用**：播客、教程、产品讲解和角色对话内容的制作者。需要 belt CLI、登录态；拼接或混音还需要本机安装 ffmpeg。
- **为什么现在值得看**：当前进入 Trending，安装量为 **11,179**。它将脚本写法、语音生成和后期处理放在同一工作流中，适合快速制作问答式讲解，而不只是生成单人朗读。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app run falai/dia-tts --input '{"text": "[S1] Did you try the new export? [S2] Yes. It took two minutes. [S1] Great!"}'
  ```
  超过约 30 秒时分段生成，再在本地拼接：
  ```bash
  ffmpeg -i segment1.mp3 -i segment2.mp3 -filter_complex \
    "[0][1]concat=n=2:v=0:a=1" conversation.mp3
  ```
  试听时重点检查说话人轮换、话题间停顿和两人音量是否一致。
- **注意**：每轮必须以大写 `[S1]` 或 `[S2]` 开头，**每次调用最多两名说话人**；音色自动分配，来源只说明同一会话内保持一致，未承诺跨分段调用的一致性。来源明确指出 inference.sh 没有用于此流程的音频拼接或混音应用，这两步使用本地 ffmpeg。标点对应的停顿时长是近似值，不是精确时间控制。

## [photo-to-video-animator](https://www.skills.sh/spirit-sh/superpowers/photo-to-video-animator)
- **它做什么**：把静态图片变成短视频，并按场景选择模型：例如 Wan 用于自然风景和细微人像动作，Kling 用于布料运动，Fabric 用于图片配音口型。提示词按“镜头运动＋主体动作＋环境效果＋情绪/节奏”组织，还提供短片拼接、局部动态照片、放大和环境声后期流程。
- **适合谁用**：制作产品展示、社交短片、动态背景和人像动画的开发者及内容团队。需要 belt CLI、登录态和高质量源图；希望更长成片时，应准备多段生成与拼接。
- **为什么现在值得看**：当前进入 Trending，安装量为 **11,179**。它的实用点是提供模型选型和运动约束，而非简单地将所有图片交给同一个视频模型。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app run alibaba/wan-2-7-i2v --input '{"prompt": "camera pans slowly to the right, water rippling gently, calm and slow", "first_frame": "lake.png"}'
  ```
  需要快速预览时，来源建议使用 Seedance 2.5 并设置 `"draft": true`。多段成片可调用：
  ```bash
  belt app run infsh/media-merger --input '{"media_files": [{"file": "clip1.mp4", "transition_type": "crossfade"}, {"file": "clip2.mp4"}]}'
  ```
- **注意**：依赖 belt CLI 和登录态。来源建议单段保持 **3–5 秒**，超过 10 秒质量可能下降；动作应轻微、自然，避免复杂动作和相互冲突的运动方向。低清源图会限制视频清晰度。正文要求明确镜头行为，但参考表又把静态镜头写成“不写镜头提示”，两处存在不一致，使用时需留意；`generate_audio: true` 只出现在特定模型示例中，不能泛化为所有模型能力。

## [image-background-remover](https://www.skills.sh/spirit-sh/superpowers/image-background-remover)
- **它做什么**：通过 BiRefNet 去除图片背景，来源标注产出为透明 PNG，面向商品照、人像和电商素材。另提供使用 Reve 按提示词移除或替换背景的路径，也可以先生成图片，再进行抠图处理。
- **适合谁用**：电商开发者、设计师，以及需要透明底头像、产品图或吉祥物素材的团队。前置条件是 belt CLI、登录态和待处理图片；来源主要用图片 URL 演示输入。
- **为什么现在值得看**：当前进入 Trending，安装量为 **11,179**。它是本批中最轻量的单任务工具，核心抠图只需一次调用，便于放进已有素材处理流程。
- **如何使用**：
  ```bash
  npx skills add belt-sh/cli
  belt login
  belt app run infsh/birefnet --input '{"image": "https://your-photo.jpg"}'
  ```
  如需替换而不是仅移除背景：
  ```bash
  belt app run falai/reve --input '{"prompt": "change the background to a beach", "image": "https://product-photo.jpg"}'
  belt app list --category image
  ```
  “先生成再抠图”流程需要手动将生成结果中的图片 URL 传入下一步，示例没有自动解析输出。
- **注意**：依赖 belt CLI 和登录态，图片通过 inference.sh 应用处理。来源没有给出文件大小、分辨率上限、批量能力、费用或数据保留说明，不应据此作额外承诺；也未提供专门的输出验证命令。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*