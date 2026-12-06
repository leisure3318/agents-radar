# Hugging Face 热门模型日报 2026-12-06

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 2 个模型 | 生成时间: 2026-12-06 02:59 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-06**

> 本报基于提供的 2 个热门模型条目，按周点赞热度排序；模型能力与实现细节未作独立验证。

## 今日速览

今日样本的关注度集中在 **Qwen4 MoE 衍生模型**，呈现部署优化与架构实验两条路线。**Qwen4-35B-A3B-Strata** 以 216 次点赞、273,879 次下载领先，GGUF 标签凸显其本地部署相关性。**Looped-Qwen4-35B-A3B** 则以循环 Transformer、递归深度等标签吸引关注，但下载数为 0，实际使用情况尚待观察。本次样本未出现图像、视频、音频或垂直领域模型，不宜据此推断全站热度分布。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

**[sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)**
- **作者：** sliderforthewin
- **点赞：** 170 ｜ **下载：** 0
- **一句话说明：** 从名称和标签看，这是探索循环 Transformer 与递归深度的 Qwen4 MoE 衍生模型，其架构实验方向值得研究；任务字段未标注，具体能力仍需查阅模型卡与评测。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

本次榜单无相关模型。

### 🔧 专用模型（代码、数学、医疗、嵌入）

本次榜单无明确归入此类的模型。

### 📦 微调与量化（社区微调、GGUF、AWQ）

**[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)**
- **作者：** strata-engine
- **点赞：** 216 ｜ **下载：** 273,879
- **一句话说明：** 这是带有 GGUF 标签的 Qwen4 MoE 文本生成衍生模型，较高的下载量体现出较强的分发与试用热度，适合关注本地推理的用户进一步了解。

## 生态信号

本次样本中，Qwen4 MoE 家族包揽两席，社区活动同时指向部署优化与架构探索。GGUF 条目的高下载量说明便捷分发和本地运行仍有吸引力；循环深度模型则体现了对计算路径创新的兴趣。两者均提供权重格式相关标签，但许可证及开放程度仍需核验。仅凭两个 Hub 条目，无法判断开放权重相对闭源模型的整体份额变化，也不能把点赞等同于性能认可。

## 值得探索

1. **[Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)**  
   **适合本地部署评估。** 优先确认 GGUF 文件、量化规格及运行框架兼容性，再比较内存占用、推理速度与输出质量。

2. **[Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)**  
   **适合架构研究。** 重点查看循环深度的实现方式、推理代码和基线对比，验证额外计算是否带来稳定收益；不应仅凭名称或点赞数判断能力。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*