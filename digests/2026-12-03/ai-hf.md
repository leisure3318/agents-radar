# Hugging Face 热门模型日报 2026-12-03

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 3 个模型 | 生成时间: 2026-12-02 17:16 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-03｜范围：所提供的 3 个热门模型，按周点赞数排序**

## 今日速览

Amazon-FMR 的 **Ergo** 以 1,337 次点赞领跑本次榜单，成为最受关注的对话生成模型。Google 的 **cellgemma-e4b** 带有生物学标签，显示领域化语言模型获得关注。**caveling-2-mini** 则以图文输入、文本输出的多模态定位进入前三。整体呈现“对话生成、领域专业化、多模态”三条关注方向，但该样本不足以代表全站趋势，也不能据此确认模型均为今日发布。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

#### [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
- **作者：** Amazon-FMR
- **点赞数：** 1,337｜**下载数：** 3,035
- **一句话说明：** 带有 `conversational` 标签的文本生成模型，点赞与下载均居本次样本首位，是最值得优先关注的对话模型。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

#### [caveman-so/caveling-2-mini](https://huggingface.co/caveman-so/caveling-2-mini)
- **作者：** caveman-so
- **点赞数：** 126｜**下载数：** 867
- **一句话说明：** 面向图文输入、文本输出的多模态模型，以区别于纯文本模型的任务定位进入本次热门榜单；具体能力仍需实测。

### 🔧 专用模型（代码、数学、医疗、嵌入）

#### [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)
- **作者：** google
- **点赞数：** 255｜**下载数：** 1,544
- **一句话说明：** 带有 `biology` 和 `gemma4_text` 标签的文本生成模型，体现生物学领域模型的关注度，在本次样本中热度排名第二。

### 📦 微调与量化（社区微调、GGUF、AWQ）

本次样本**未出现明确标注为社区微调、GGUF 或 AWQ 的模型**。`safetensors` 是权重存储格式，不能据此判断模型已经量化，也不能认定其为微调版本。

## 生态信号

本次样本中，Ergo 热度领先，带有 `gemma4_text` 标签的 cellgemma 获得领域关注，caveling 则补充了多模态方向；尚不足以判断整个模型家族的增长势头。三者均标注 Transformers 与 safetensors，体现可下载权重的分发生态，但是否符合开源定义仍需核查许可证。榜单未见明确量化或微调版本，也无法据此推断开放权重相对闭源的市场变化。

## 值得探索

1. **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**  
   适合优先开展对话质量、指令遵循与推理成本评测，检验领先关注度是否转化为实际使用价值。

2. **[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)**  
   适合研究生物学领域适配；建议先确认模型卡中的训练范围、评测方法与使用限制，再设计专业任务测试。

3. **[caveman-so/caveling-2-mini](https://huggingface.co/caveman-so/caveling-2-mini)**  
   适合探索图文理解与视觉问答，重点核查视觉输入要求、资源消耗及任务表现，避免仅凭“mini”名称推断部署成本。

---
*说明：以上依据所提供的榜单元数据整理；点赞和下载的统计窗口未完整说明，不作为能力排名或今日新增量解读。*

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*