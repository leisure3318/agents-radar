# Hugging Face 热门模型日报 2026-12-04

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 5 个模型 | 生成时间: 2026-12-03 21:21 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-04**

> **数据口径**：基于所提供的 5 个周热榜模型快照，非全站统计。榜单按周点赞排序，但所列点赞数未注明是否为周增量，因此保留原榜顺序，不据此重新排名；模型能力与开放范围仍需查阅模型卡确认。

## 今日速览

今天最值得关注的方向是 **MoE 语言模型、视觉交互智能体与循环 Transformer 实验**。MiniCPM5-15B-A2.5B 的命名与标签指向稀疏激活架构，体现对推理效率的关注；Lumine2 则以游戏智能体、键鼠操作标签展示多模态模型向交互执行延伸的方向。社区侧，Looped-Qwen3.8-Flash-Next 与 Ergo-Uncensored 分别体现架构改造和“无审查”定位的差异化探索。部分模型点赞较高但下载极低，提示**话题关注度尚不等于实际采用度**。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

#### [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)
- **作者**：openbmb ｜ **点赞**：265 ｜ **下载**：15
- **一句话说明**：MiniCPM 系列文本生成模型，名称与 `minicpm5_moe` 标签指向 MoE 架构，稀疏激活与效率定位是其值得关注的看点，但具体参数含义和性能仍需模型卡验证。

#### [RecursiveSI/flint-v1.1](https://huggingface.co/RecursiveSI/flint-v1.1)
- **作者**：RecursiveSI ｜ **点赞**：133 ｜ **下载**：693
- **一句话说明**：带有 `conversational` 标签的文本生成模型，以对话用途和版本迭代进入关注视野，现有信息不足以判断其相对其他对话模型的能力优势。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

#### [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)
- **作者**：LumineResearch ｜ **点赞**：283 ｜ **下载**：1,208
- **一句话说明**：图文输入、文本输出模型，结合 `game-agent`、`generalist-agent` 和键鼠操作标签，展示从视觉理解走向交互智能体的方向，是本组中多模态应用信号最鲜明的项目。

### 🔧 专用模型（代码、数学、医疗、嵌入）

**本次样本暂无明确归入这些专用方向的模型。** Lumine2 虽具有游戏与操作场景标签，但以多模态模型归类，不重复列入。

### 📦 微调与量化（社区微调、GGUF、AWQ）

> 以下按社区改造或部署格式线索归类；标签不足以证明已提供可用量化文件或完整微调说明。

#### [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)
- **作者**：alesha-pro ｜ **点赞**：249 ｜ **下载**：0
- **一句话说明**：名称指向 Qwen 相关社区实验，`looped-transformer`、`vllm`、`cuda`、`gguf` 标签体现循环架构与部署探索，但任务未标注、下载为零，实际可用性需要优先核查。

#### [OpenUncensored/Ergo-Uncensored](https://huggingface.co/OpenUncensored/Ergo-Uncensored)
- **作者**：OpenUncensored ｜ **点赞**：234 ｜ **下载**：1,637
- **一句话说明**：以“Uncensored”为定位的文本生成项目，在本组中下载最高，显示对差异化回答风格的兴趣，但其微调来源、拒答行为和安全边界不能仅凭名称确认。

## 生态信号

这份小样本中，MiniCPM 的 MoE 路线，以及带有 Qwen 相关命名或标签的项目较受关注，焦点兼顾推理效率与智能体交互。多个项目带有 safetensors 标签，显示权重分发仍是社区活动的重要载体，但不能据此认定均为开源许可，也无法推断其相对闭源模型的份额变化。Looped 项目的 GGUF 标签值得跟踪，不过零下载且任务未标注，尚不能视为成熟量化部署成果；“Uncensored”路线则体现行为定制需求。

## 值得探索

1. **[Lumine2](https://huggingface.co/LumineResearch/Lumine2)**  
   适合研究视觉理解如何衔接游戏与桌面操作；建议重点核查其动作接口、交互演示及跨环境泛化能力。

2. **[MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)**  
   适合关注 MoE 效率的开发者；建议验证激活参数定义、显存占用和实际吞吐，而非仅按模型名称估算部署成本。

3. **[Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)**  
   适合架构研究与推理框架实验；建议先确认权重、循环机制说明及 vLLM/GGUF 支持状态，再评估复现投入。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*