# Hugging Face 热门模型日报 2026-12-07

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 3 个模型 | 生成时间: 2026-12-07 03:00 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-07**

> 数据范围：所提供的 3 个热门模型，按周点赞热度排序。以下分析基于榜单元数据，未核验模型卡、性能评测与许可证；点赞、下载统计周期未明确，不视为当日新增量。

## 今日速览

本次榜单全部围绕 **Qwen4-35B-A3B** 展开，热点集中于社区量化与衍生微调，而非不同基座模型之间的竞争。ISTA-DASLab 的 GSQ-RCO-GGUF 版本以 **565 次点赞**居首，但下载数为 0，其实际采用情况仍需观察。两款以去拒答为定位的衍生版本同时上榜，其中 SC117 版本下载量达 **777,324**，显示相关 GGUF 分发受到关注。两款模型标注为图文任务，但具体视觉能力及部署兼容性仍需查阅模型卡确认。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）
本次未提供独立归入此类的模型；相关语言模型衍生版本统一列入“微调与量化”，避免重复统计。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）
OBLITERATUS 与 SC117 两款模型均标注为 `image-text-to-text`，但主要榜单特征是社区改造及 GGUF 分发，详见下节。任务标签本身不代表视觉能力已经过验证。

### 🔧 专用模型（代码、数学、医疗、嵌入）
本次榜单暂无明确属于此类的模型。

### 📦 微调与量化（社区微调、GGUF、AWQ）

#### 1. [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)
- **作者：** ISTA-DASLab
- **点赞：** 565 ｜ **下载：** 0
- **一句话说明：** Qwen4-35B-A3B 的 GGUF 量化衍生版本，以 GSQ、RCO 和混合精度为标签，是本次周点赞榜首，值得关注其量化质量与部署成本表现。

#### 2. [OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED)
- **作者：** OBLITERATUS
- **点赞：** 347 ｜ **下载：** 88,533
- **一句话说明：** 从命名看，这是以去拒答改造为定位的 Qwen4 衍生版本，同时带有多模态、Transformers、Safetensors 与 GGUF 标签，兼具行为微调和多格式分发的关注点。

#### 3. [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)
- **作者：** SC117
- **点赞：** 251 ｜ **下载：** 777,324
- **一句话说明：** 标注 `abliterated`、`uncensored` 的 GGUF 衍生版本，面向 llama.cpp 相关部署，其下载量在本次样本中最高，但不等同于独立用户数或质量领先。

## 生态信号

在这份三模型样本中，Qwen4 家族占据全部席位，热度主要来自基座之上的社区再加工。GGUF、混合精度量化与去拒答改造并行，反映出降低部署门槛和调整模型行为两类需求。榜单体现了可获取权重模型的衍生生态活力，但不足以判断其相对闭源模型的整体份额变化，开放许可也需单独核验。后续应重点比较量化后的质量损失，以及行为改造对可靠性和安全性的影响。

## 值得探索

- **量化研究首选：[ISTA-DASLab GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**  
  适合研究混合精度量化的质量—体积—速度权衡；先确认文件可用性、量化规格及后端支持，不宜仅凭点赞判断效果。

- **本地部署观察：[SC117 abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)**  
  下载量突出且带有 llama.cpp 标签，适合评估本地推理体验；若要测试图文输入，还需核验视觉组件与运行时支持。

- **行为对照研究：[OBLITERATUS OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED)**  
  适合与原始基座比较拒答率、任务完成率和可靠性；**更少拒答不代表更高准确率或更强能力**，建议在隔离评测环境中测试。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*