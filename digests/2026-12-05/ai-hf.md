# Hugging Face 热门模型日报 2026-12-05

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 5 个模型 | 生成时间: 2026-12-05 03:22 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-05｜基于所提供的 5 个模型快照**

## 今日速览

Qwen4 社区衍生模型占据本期榜单 **3 个席位**，热点集中在去拒答微调与 GGUF 本地部署。两款 Qwen4 GGUF 模型的下载量分别达到 **81,066** 和 **63,594**，显示量化分发是这一样本中最活跃的使用入口。专业应用方面，Google MedGemma 医疗模型与 PaddleOCR 文档识别模型值得关注，其中 PaddleOCR-VL-1.8 的展示点赞数最高，为 **422**。整体来看，本期热点更偏向社区改造、部署便利性与垂直任务，而非单纯追逐通用模型规模。

> **口径说明：**榜单顺序沿用所提供的周点赞趋势排序；展示点赞数、下载数的统计周期未注明，不据此重排。以下分类按主要用途归档，不重复收录；模型能力与许可证仍需查阅模型卡确认。

## 热门模型

### 🧠 语言模型
本期没有单独归入此类的基础语言模型；相关 Qwen4 衍生版本统一列入“微调与量化”。

### 🎨 多模态与生成
本期具有图文任务标签的模型，按其主要定位归入下方“专用模型”或“微调与量化”；未出现独立的图像、视频或音频生成模型。

### 🔧 专用模型

#### [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)
- **作者：**google｜**点赞：**182｜**下载：**1,886
- **一句话说明：**MedGemma 系列医疗方向指令模型，带有图文与 any-to-any 任务标签，其关注点在于医疗专业化与多模态能力的结合，实际输入输出范围及临床适用性需进一步核验。

#### [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)
- **作者：**PaddlePaddle｜**点赞：**422｜**下载：**14,489
- **一句话说明：**面向 OCR 与文档理解的视觉语言模型，本期样本中展示点赞数最高，体现了社区对文档数字化、识别与解析工具的持续关注。

### 📦 微调与量化

#### [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)
- **作者：**orcarouter｜**点赞：**295｜**下载：**81,066
- **一句话说明：**Qwen4 的社区去拒答处理版 GGUF 分发，面向 llama.cpp 等本地运行生态，以本期最高下载量凸显了便捷部署与社区改造版本的吸引力。

#### [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)
- **作者：**AtomicChat｜**点赞：**282｜**下载：**63,594
- **一句话说明：**标注为图文任务的 Qwen4 社区 Uncensored GGUF 版本，同时切中本地推理和去拒答需求，但多模态支持范围仍需结合模型卡与运行后端确认。

#### [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored)
- **作者：**OpenUncensored｜**点赞：**206｜**下载：**1,734
- **一句话说明：**采用 Transformers／Safetensors 格式的 Qwen4 社区 Uncensored 衍生模型，为研究、继续微调及与 GGUF 版本进行行为对比提供了候选对象。

> **注意：**“Uncensored／abliterated”是社区命名或处理方式，不代表能力增强，也不保证拒答行为被完全移除。

## 生态信号

本期样本中，Qwen4 以三个社区衍生版本占据主要席位，势头集中于去拒答改造与本地部署。两款 GGUF 的下载量明显高于同家族非 GGUF 条目，显示便捷分发和推理工具适配的重要性，但不能据此断言性能更优。MedGemma 与 PaddleOCR 则体现垂直任务热度。榜单呈现开放权重及社区再加工的活力；由于缺少闭源对照，且许可证未核验，不宜推断整体市场份额或认定全部符合严格开源定义。

## 值得探索

1. **[PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)**  
   适合有文档处理需求的团队优先测试，重点评估复杂版式、表格及扫描件上的识别与解析效果。

2. **[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)**  
   适合探索本地推理部署；建议比较不同量化档位的内存占用、速度、任务质量及去拒答处理带来的行为变化。

3. **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)**  
   适合开展医疗多模态研究，优先验证专业准确性、幻觉与隐私风险；未经临床验证，不应直接用于诊疗决策。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*