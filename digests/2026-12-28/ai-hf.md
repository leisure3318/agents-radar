# Hugging Face 热门模型日报 2026-12-28

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 1 个模型 | 生成时间: 2026-12-28 01:53 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-28**

> 数据范围：基于提供的 1 个模型条目，按周点赞数排序；不代表 Hugging Face 全站完整榜单。模型能力、许可证及发布时间未经独立核验。

## 今日速览

本次榜单唯一入选模型是 NVIDIA 的 **NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16**，任务为文本生成，记录有 **325 次点赞、7,023 次下载**。从名称看，它属于 Nemotron Labs / Dory2.0 系列，采用约 4B 参数规模与 BF16 权重格式，具体配置仍需以模型卡为准。该条目说明 NVIDIA 的小参数语言模型获得了一定社区关注，但单一样本不足以判断全站趋势。当前数据未覆盖多模态、专用模型及社区量化版本，也无法确认该模型是否为当日新发布。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

#### [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)

- **作者：** nvidia
- **点赞数：** 325
- **下载数：** 7,023
- **任务：** text-generation
- **标签：** `transformers`、`safetensors`、`dory2`、`text-generation`、`nvidia`
- **一句话说明：** NVIDIA 发布的文本生成模型，名称标示为 4B、BF16 版本；其点赞与下载数据体现出社区关注，是本次样本中唯一上榜条目。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

本次数据中暂无相关模型。

### 🔧 专用模型（代码、数学、医疗、嵌入）

本次数据中暂无明确归入此类的模型，不能仅凭名称推断其专项能力。

### 📦 微调与量化（社区微调、GGUF、AWQ）

本次数据中暂无社区微调或量化版本。**BF16 是数值精度格式，不应直接视为 GGUF、AWQ 等低比特量化方案。**

## 生态信号

本次样本中，NVIDIA Nemotron Labs / Dory2.0 是唯一可观察到的模型家族，其关注度值得继续追踪，但不足以证明整个家族正在加速增长。条目带有 Transformers 与 Safetensors 标签，提示其面向常见模型工具链；权重可获取性、许可与商用条件仍应查阅模型卡，不能直接等同于开源。本次未出现 GGUF、AWQ 或社区微调条目，暂无依据判断相关活动是否活跃，也无法比较开放权重与闭源模型的整体走势。

## 值得探索

**本次仅提供 1 个模型，因此不额外补入未上榜模型。**

- **[NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)**  
  适合关注小参数语言模型部署与评测的开发者研究。建议先核查模型卡中的架构、上下文长度、指令微调状态及许可证，再测试中文表现、推理速度和显存占用；若开展量化实验，可将该 BF16 版本作为质量对照基线。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*