# Hugging Face 热门模型日报 2026-12-01

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 7 个模型 | 生成时间: 2026-12-01 10:26 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-01｜观察范围：所提供的 7 个热门模型**

> 本报基于给定的模型名称、标签和统计数据整理，未核验模型卡、许可证及性能。榜单称按周点赞排序，但所列“点赞”字段未注明统计周期，因此不据此重新排序；下载为 0 也不直接代表无人使用。

## 一、今日速览

多模态正在从通用对话走向具体工作流：百度的 **Unlimited-SVG**、IBM 的 **granite-docling-v2-2b** 和 Mistral 的多模态嵌入模型，分别指向 SVG、文档处理与跨模态检索。**Xing4.1-Preview-NVFP4** 在本组数据中拥有最高的点赞数与下载数，是部署侧最值得跟踪的条目。社区侧，Inkling 的两个适配版本与 Looped-Qwen 展示了轻量微调、强化学习训练和架构实验的活跃度。整体信号是：**专用能力与部署效率，正与通用模型能力共同争夺关注。**

## 二、热门模型

### 🧠 语言模型
*LLM、对话模型、指令微调*

#### [sliderforthewin/Looped-Qwen3.8-27B](https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B)
- **作者：** sliderforthewin ｜ **点赞：** 104 ｜ **下载：** 0
- **一句话说明：** 从名称及 `looped-transformer` 标签看，这是围绕 Qwen 的循环式 Transformer 实验；同时出现 MLX、vLLM、Apple Silicon 与 CUDA 标签，使其架构设计和部署兼容性值得研究，具体支持程度仍需核验。

### 🎨 多模态与生成
*图像、视频、音频、文本到 X*

#### [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
- **作者：** baidu ｜ **点赞：** 355 ｜ **下载：** 0
- **一句话说明：** 从名称及视觉语言模型标签判断，这是面向 SVG 相关任务的多模态模型，关注点在于将视觉理解连接到结构化矢量表达；具体生成能力需以模型卡为准。

#### [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)
- **作者：** ibm-granite ｜ **点赞：** 171 ｜ **下载：** 4
- **一句话说明：** 这是 Granite/Docling 系列的约 2B 级视觉语言模型，指向文档理解与转换场景，小规模模型服务专业文档工作流是其主要看点。

### 🔧 专用模型
*代码、数学、医疗、嵌入等*

#### [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)
- **作者：** mistralai ｜ **点赞：** 150 ｜ **下载：** 28
- **一句话说明：** 这是约 1B 级多模态嵌入模型，视频—文本双向检索标签表明其关注点是跨模态表示与检索，而非内容生成，适合跟踪多模态搜索基础设施的发展。

### 📦 微调与量化
*社区适配、低精度部署与训练实验*

#### [XingChen-AGI/Xing4.1-Preview-NVFP4](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-NVFP4)
- **作者：** XingChen-AGI ｜ **点赞：** 511 ｜ **下载：** 1,592
- **一句话说明：** 这是 Xing4.1-Preview 的 NVFP4 低精度版本，面向文本生成与对话；本组最高的点赞和下载数据，使其成为观察低精度部署需求的重点样本。

#### [poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5)
- **作者：** poseljacob ｜ **点赞：** 111 ｜ **下载：** 0
- **一句话说明：** 从 `lora`、`twitter` 和 `ai-detection` 标签看，这是围绕 Inkling-2-Mini 的社交文本相关适配，体现社区对细分文本任务的持续探索，但具体目标尚不明确。

#### [harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted)
- **作者：** harness-hub ｜ **点赞：** 132 ｜ **下载：** 0
- **一句话说明：** 这是标注为图文到文本任务的 Inkling-2-Mini 适配版本，PEFT、TRL、GRPO 与 async-GRPO 标签使其参数高效适配和强化学习训练路径值得关注。

## 三、生态信号

本样本中，Inkling 以两个适配版本形成社区活跃信号，Granite、Mistral 则凸显文档与多模态检索等专业方向。NVFP4、LoRA、PEFT 和 GRPO 同时出现，说明低精度部署与低成本定制仍受关注。Hub 权重及适配产物的发布体现了开放分发活力，但权重可获取不等于许可证开放；仅凭这七项，也无法判断开源相对闭源的整体份额变化。

## 四、值得探索

1. **[Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)**  
   优先验证视频—文本检索质量、索引成本与推理延迟，适合多模态搜索或素材库检索项目。

2. **[granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)**  
   适合研究小规模视觉语言模型在文档工作流中的实用性，重点测试复杂版面、表格及扫描件的处理表现。

3. **[Xing4.1-Preview-NVFP4](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-NVFP4)**  
   适合研究低精度部署的收益与代价；建议先确认硬件和推理框架支持，再对比显存、吞吐与质量损失。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*