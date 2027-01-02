# Hugging Face 热门模型日报 2027-01-02

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 4 个模型 | 生成时间: 2027-01-02 02:22 UTC

---

# Hugging Face 热门模型日报
**日期：2027-01-02**

> 本报基于所提供的 4 个模型条目整理，未独立核验模型卡、许可证或性能。榜单按周点赞数筛选，条目中的点赞与下载数按所给数据呈现，不代表今日新增。

## 今日速览
本期热点覆盖轻量语言模型量化、视觉语言模型，以及图像和视频生成，呈现多路线并行的格局。Ajax-9B-GGUF 以 324 次点赞、574 次下载领跑样本，显示社区对轻量化部署及工具调用方向的关注。Agnes-3.1-Pro、DreamLite2 与 MAGI-2-ComfyUI 则体现了多模态理解、视觉生成和工作流集成的吸引力。部分模型下载数为零，说明热度尚不能直接等同于实际使用规模，也可能受到发布时间、分发方式或统计口径影响。

## 热门模型

### 🧠 语言模型
本期未提供独立归入此类的条目；语言模型相关的 Ajax-9B-GGUF 按主要发布形态归入“微调与量化”。

### 🎨 多模态与生成

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---:|---:|---|
| [Agnes-3.1-Pro](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro) | Agnes-AI | 250 | 65 | 标注为图文输入、文本输出的多模态模型，兼具文本生成标签，是本期视觉语言方向的关注对象，具体能力仍需模型卡与评测验证。 |
| [DreamLite2](https://huggingface.co/ByteDance/DreamLite2) | ByteDance | 207 | 0 | 面向文本到图像生成，带有 Diffusers 生态标签；其发布主体与生成方向值得关注，但暂无下载数据支撑实际采用判断。 |
| [MAGI-2-ComfyUI](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI) | Alissonerdx | 287 | 0 | 面向文本到视频生成的 ComfyUI 相关发布，体现社区对可视化生成工作流的兴趣，具体封装和运行要求需进一步核验。 |

### 🔧 专用模型
本期样本中暂无明确面向代码、数学、医疗或嵌入任务的专用模型。

### 📦 微调与量化

**[Ajax-9B-GGUF](https://huggingface.co/pewdsiepie/Ajax-9B-GGUF)**  
- **作者：**pewdsiepie｜**点赞：**324｜**下载：**574  
- **一句话说明：**标注基座为 Qwen/Qwen3.5-9B 的 GGUF 发布，带有 agent、tool-use 标签，在本期样本中点赞和下载均最高，值得关注其本地部署体验与工具调用表现。

## 生态信号
本期样本中，Qwen 衍生发布通过 GGUF 量化获得关注，但单一条目不足以判断整个家族的增长趋势。多模态与视觉生成占据三席，显示理解、生成和工作流集成并行发展。GGUF 与 ComfyUI 标签凸显社区对部署便利性和可用工具链的重视。多个条目带有权重格式标签，但是否可下载、允许商用及符合开源定义，仍须核验许可证，不能据此断言开放权重正在替代闭源服务。

## 值得探索

1. **[Ajax-9B-GGUF](https://huggingface.co/pewdsiepie/Ajax-9B-GGUF)**  
   适合关注本地语言模型与 Agent 应用的开发者。建议重点核验量化规格、内存占用、推理速度及工具调用准确性。

2. **[Agnes-3.1-Pro](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro)**  
   适合研究图文理解与多模态对话。可优先考察图像问答、文档理解能力，以及模型架构与推理框架的兼容性。

3. **[MAGI-2-ComfyUI](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI)**  
   适合关注视频生成工作流的创作者与开发者。建议先确认权重及节点依赖的可用性，再评估显存需求、生成耗时与时序一致性。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*