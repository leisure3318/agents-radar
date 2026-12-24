# Hugging Face 热门模型日报 2026-12-24

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 4 个模型 | 生成时间: 2026-12-24 02:10 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-24**

> 本报基于所提供的 4 个模型条目整理，未独立核验模型卡、许可证及性能。原始列表标注“按周点赞数排序”，但展示点赞数并非降序；以下按用途分类，不另作排名。

## 今日速览

今日样本覆盖通用语言、多模态、智能体编码及生物医学嵌入，显示关注点正从通用对话扩展至专业任务与部署效率。**GLM-5.4** 以 574 次点赞居样本首位，但下载量较低，关注度尚不能直接等同于实际采用。**Muse-Glimmer-1.5-30B-NVFP4** 下载量达 22,615，明显高于其余条目，低精度多模态部署值得关注。与此同时，**sabi-noema-1.5** 的工具调用标签与 **embeddinggemma-biomed** 的医疗领域定位，体现了模型应用的进一步细分。

## 热门模型

*按主要用途归类；跨类别属性在说明中标注，避免重复收录。*

### 🧠 语言模型（LLM、对话模型、指令微调）

#### [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)
- **作者：** zai-org
- **点赞：** 574 ｜ **下载：** 328
- **一句话说明：** 面向文本生成与对话的 GLM 模型，在本次样本中点赞最多，体现较高社区关注；具体能力与热度来源仍需结合模型卡判断。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

#### [meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)
- **作者：** meta-models
- **点赞：** 328 ｜ **下载：** 22,615
- **一句话说明：** 图文输入、文本输出的多模态模型，名称与标签显示采用 NVFP4 并涉及量化感知训练，样本领先的下载量使其部署表现值得重点观察。
- **交叉属性：** 低精度量化；不应仅凭多模态分类认定其具备图像生成功能。

### 🔧 专用模型（代码、数学、医疗、嵌入）

#### [sabicap/sabi-noema-1.5](https://huggingface.co/sabicap/sabi-noema-1.5)
- **作者：** sabicap
- **点赞：** 384 ｜ **下载：** 2,245
- **一句话说明：** 带有 `qwen3_5`、`agentic`、`coding` 和 `tool-use` 标签的文本生成模型，其编码与工具调用定位使其成为智能体工作流方向的关注对象。

#### [google/embeddinggemma-biomed](https://huggingface.co/google/embeddinggemma-biomed)
- **作者：** google
- **点赞：** 364 ｜ **下载：** 2,017
- **一句话说明：** 从名称与嵌入标签看，这是面向生物医学领域的向量表示模型，适合优先考察专业检索与 RAG 场景，但领域效果仍需评测验证。

### 📦 微调与量化（社区微调、GGUF、AWQ）

本次无额外独立条目。**Muse-Glimmer-1.5-30B-NVFP4** 已在多模态类别收录，是最明确的量化信号；**sabi-noema-1.5** 带有 `qwen3_5` 标签，但仅凭标签不足以确认其基座版本、微调方法或训练数据。

## 生态信号

在这 4 个样本中，GLM 获得最高点赞，Qwen 相关标签、Gemma 嵌入方向及 Muse 多模态也获得关注，但不足以推断全站家族走势。条目普遍带有 safetensors 标签，说明权重分发值得关注；是否属于严格开源，仍取决于许可证，亦无法据此判断闭源模型份额变化。NVFP4 与量化感知训练是最明确的效率信号，编码工具调用和医疗嵌入则体现专业化需求。

## 值得探索

1. **[Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)**  
   适合研究低精度多模态部署。优先核查硬件与推理框架兼容性，再测试显存占用、吞吐和任务质量。

2. **[sabicap/sabi-noema-1.5](https://huggingface.co/sabicap/sabi-noema-1.5)**  
   适合探索编码智能体与工具调用。建议重点评估工具调用成功率、多步任务稳定性及代码测试通过率。

3. **[google/embeddinggemma-biomed](https://huggingface.co/google/embeddinggemma-biomed)**  
   适合生物医学文献检索与专业 RAG 实验。建议与通用嵌入模型比较召回率、术语匹配效果，并确认语言覆盖范围。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*