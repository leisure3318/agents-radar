# Hugging Face 热门模型日报 2026-11-30

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 2 个模型 | 生成时间: 2026-11-30 03:10 UTC

---

# Hugging Face 热门模型日报
**日期：2026-11-30｜按周点赞数排序**

> 本报基于所提供的 2 个模型条目整理；热度反映周榜表现，不等同于当日新发布或全站趋势。

## 今日速览

本期关注点集中在图像生成与语音识别，未出现语言模型或社区量化模型。**Ming-Image-0.2-Design** 以 290 次点赞领先，是样本中社区关注度最高的模型。**GigaAM-v4** 获得 3,352 次下载，超过前者，显示出更活跃的下载使用信号，但下载量不等同于实际部署量。两者分别带有 Diffusers 与 Transformers 标签，体现了主流工具链在不同模态中的覆盖。

## 热门模型

### 🧠 语言模型
本期样本暂无 LLM、对话模型或指令微调模型。

### 🎨 多模态与生成

#### [inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)
- **作者：** inclusionAI
- **点赞数：** 290｜**下载数：** 923
- **一句话说明：** 文本到图像生成模型，名称指向设计应用方向；本期周榜点赞领先，值得关注其设计生成能力与工具链接入体验。
- **技术标签：** `custom`、`diffusers`、`safetensors`、`bailingmm_moe_v2_lite`、`text-to-image`

### 🔧 专用模型

#### [ai-sage/GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4)
- **作者：** ai-sage
- **点赞数：** 92｜**下载数：** 3,352
- **一句话说明：** 面向自动语音识别的专用模型，同时带有特征提取标签；本期下载量领先，提示其具有较强的试用或集成关注度。
- **技术标签：** `transformers`、`safetensors`、`gigaam`、`feature-extraction`、`automatic-speech-recognition`

### 📦 微调与量化
本期样本暂无明确标注的社区微调、GGUF 或 AWQ 模型；**Safetensors 是权重存储格式，不能据此判断模型已量化。**

## 生态信号

本期样本中，Ming-Image 获得更多点赞，GigaAM 获得更多下载，分别呈现图像生成的关注热度与语音识别的使用兴趣；仅凭两个条目尚不能判断家族整体增长。两者均带有 Safetensors 标签，体现权重分发与工具链集成信号，但开放许可及商用条件仍需核查模型卡，亦不足以推断开源权重相对闭源的变化。本期未见明确量化或社区微调活动。

## 值得探索

1. **[Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)**  
   适合研究设计向文生图工作流。建议重点测试提示词遵循、版式控制与图中文字表现；这些是评估方向，并非现有条目已证实的能力。

2. **[GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4)**  
   适合语音识别应用选型及语音特征研究。建议先核查支持语言、许可证和推理要求，再评估识别准确率、噪声鲁棒性与时延。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*