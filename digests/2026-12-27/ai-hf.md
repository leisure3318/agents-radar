# Hugging Face 热门模型日报 2026-12-27

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 4 个模型 | 生成时间: 2026-12-27 01:09 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-27｜基于所提供的 4 个模型快照**

> **数据口径**：以下未独立核验模型卡与榜单。原始列表标注按周点赞排序，但所列点赞数并非降序，可能采用不同统计口径；本文按类别整理，不重新判定排名。模型能力与热度原因仅依据名称、任务和标签概括。

## 今日速览

本期热点集中在轻量语音识别、多模态音频生成，以及大模型量化部署三个方向。**NemoChonk 的 GGUF 量化版本**以 325,572 次下载居样本首位，显示部署型产物受到关注。**TelegramMessenger/TinyASR**所列点赞数最高，但下载数为 0，尚不能据此判断实际采用情况。与此同时，**daughter-eim1**将字符级建模、诗歌与可解释性结合，体现小众研究路线仍能获得社区关注。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

**[Sauers/daughter-eim1](https://huggingface.co/Sauers/daughter-eim1)**  
- **作者**：Sauers｜**点赞**：228｜**下载**：2,374
- **一句话说明**：定位于文本生成，标签聚焦字符级建模、诗歌与可解释性，其差异化研究方向是值得关注的亮点，而非已获验证的通用能力优势。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

**[Zyphra/ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small)**  
- **作者**：Zyphra｜**点赞**：233｜**下载**：69,373
- **一句话说明**：任务标为 any-to-any，并带有 text-to-audio 标签，音频生成定位与 safetensors、GGUF 格式支持构成主要看点，具体输入输出能力仍需查阅模型卡。

### 🔧 专用模型（代码、数学、医疗、嵌入等）

**[TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)**  
- **作者**：TelegramMessenger｜**点赞**：285｜**下载**：0
- **一句话说明**：这是面向自动语音识别的模型，名称突出轻量化定位，发布方背景与较高点赞使其值得关注，但模型规模、识别表现及下载统计状态尚待确认。

### 📦 微调与量化（社区微调、GGUF、AWQ）

**[ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF)**  
- **作者**：ISTA-DASLab｜**点赞**：243｜**下载**：325,572
- **一句话说明**：这是任务标为图文到文本的 GGUF 量化版本，GSQ、RCO 与混合精度标签突出部署优化方向，样本中最高的下载量是其最显著的热度信号。

## 生态信号

本期样本中，NemoChonk 量化版本与 ZONOS3-Small 的下载表现较突出，但仅凭四个条目不足以认定整个模型家族持续走强。GGUF 同时出现在多模态与音频模型中，表明便捷部署、混合精度及推理成本仍是关注重点。多个条目提供权重格式标签，但开放程度与商用权限须以许可证为准，不能等同于完全开源；样本也不足以判断其相对闭源模型的份额变化。

## 值得探索

1. **[NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF)**  
   适合关注本地多模态部署的开发者。建议优先核查运行时兼容性、显存需求，以及不同量化配置的质量与速度取舍。

2. **[TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)**  
   适合语音转写场景调研。重点验证支持语言、噪声鲁棒性和端侧延迟，同时确认权重可用性，避免将高点赞直接视为成熟度证明。

3. **[Sauers/daughter-eim1](https://huggingface.co/Sauers/daughter-eim1)**  
   适合字符级语言建模与可解释性研究。其主题集中，值得检查是否提供可复现实验、分析工具及清晰的评估方法。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*