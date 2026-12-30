# Hugging Face 热门模型日报 2026-12-30

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 3 个模型 | 生成时间: 2026-12-30 02:22 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-30｜样本：3 个热门模型**

> **数据口径：**本报依据所提供的榜单与标签整理，未独立核验模型卡。原榜单按周点赞数排序，但未提供周增量；以下点赞数不作为本周新增点赞解读，下载数亦不代表独立用户数。

## 今日速览
本期样本呈现出**全模态交互、视觉 Agent 与成熟语言模型并行受关注**的格局。MiniCPM-o-5_5 以 any-to-any 定位进入榜单，但下载量较低，实际采用情况仍需观察。Agent-Venus-35BA3B 同时带有视觉理解与 Agent 标签，是值得跟踪的任务型多模态方向。Meta-Llama-3-8B-Instruct 在样本中拥有最高的点赞与下载规模，体现成熟模型的持续使用价值；不过，仅凭本榜单无法判断哪些属于当日新发布。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

**[meta-llama/Meta-Llama-3-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct)**
- **作者：**meta-llama
- **点赞：**8,456｜**下载：**416,951
- **一句话说明：**Llama 3 家族的 8B 指令模型，面向文本生成与对话；在本期样本中使用规模领先，其上榜更适合视为成熟模型持续受到关注的信号，而非新品发布信号。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

**[openbmb/MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5)**
- **作者：**openbmb
- **点赞：**317｜**下载：**43
- **一句话说明：**标注为 any-to-any 的多模态模型，跨模态定位是其关注点；当前呈现“关注多、下载少”的特征，具体输入输出能力与部署要求需查阅模型卡。

**[inclusionAI/Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B)**
- **作者：**inclusionAI
- **点赞：**341｜**下载：**7,776
- **一句话说明：**带有 `agent` 与 `qwen4_moe` 标签的图文输入、文本输出模型，其视觉理解与 Agent 定位契合任务型多模态热点，但实际工具调用能力仍需验证。

### 🔧 专用模型（代码、数学、医疗、嵌入）
本期没有可明确归入此类的独立模型。MiniCPM-o-5_5 虽带有 `feature-extraction` 标签，但仅凭标签不足以将其认定为专用嵌入模型。

### 📦 微调与量化（社区微调、GGUF、AWQ）
本期没有明确标注的社区微调版或 GGUF、AWQ 量化模型。MiniCPM-o-5_5 的 `onnx` 标签值得部署研究者关注，但 **ONNX 不等同于量化**；Llama 的 `Instruct` 表示指令调优定位，也不等同于社区衍生微调。

## 生态信号
本期样本中，MiniCPM 的全模态方向与带有 qwen4_moe 标签的视觉 Agent 路线更具新方向信号；Llama 则以较高下载量体现成熟生态的使用基础。榜单集中于可在 Hub 分发的模型，不能据此判断开放权重相对闭源服务的份额变化，许可与权重可用性仍需逐项确认。部署方面出现 ONNX 标签，但暂无明确 GGUF、AWQ 或社区微调条目，不宜推断量化热度上升。

## 值得探索

1. **[Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B)**  
   适合研究视觉理解与 Agent 工作流的结合。建议优先验证多步骤任务完成率、工具接口支持及推理资源需求。

2. **[MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5)**  
   适合关注多模态交互与部署适配的团队。建议先确认实际支持的模态、ONNX 文件覆盖范围，以及推理延迟和显存需求。

3. **[Meta-Llama-3-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct)**  
   适合作为文本任务的成熟基线，用于对照评估指令遵循、应用适配与部署成本；选型时应同时审查许可条件。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*