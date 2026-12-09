# Hugging Face 热门模型日报 2026-12-09

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 3 个模型 | 生成时间: 2026-12-09 07:53 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-09**

> 数据范围：所提供的 3 个热门模型快照。榜单按周点赞数排序，但未单独提供周新增点赞；以下点赞、下载均按原始数据展示，不据此重排周榜。

## 今日速览

今天的样本呈现两条主线：**轻量语音识别**与 **Qwen4 社区衍生模型**。CohereLabs 的 transcribe-2.0-nano 聚焦自动语音识别，是本次榜单中唯一的非 Qwen4 模型。两款 Qwen4-35B-A3B 衍生模型则体现了社区对微调、GGUF 格式与模型行为改造的持续关注。其中 Basalt 以约 **232 万次下载**领先，但下载量不等同于独立用户数，也不能直接证明模型质量。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

本次语言模型相关条目均为社区衍生版本，统一归入“微调与量化”，避免重复列示；没有单独提供的基础语言模型条目。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

#### [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
- **作者：** CohereLabs
- **点赞：** 288 ｜ **下载：** 2,871
- **一句话说明：** 一款自动语音识别模型，名称中的“nano”传达轻量化定位，其榜单关注点在于小型语音转写方案；实际体积、速度与精度仍需查阅模型卡或测试。
- **技术线索：** `transformers`、`safetensors`、`cohere_asr_v2`。

### 🔧 专用模型（代码、数学、医疗、嵌入）

本次样本未提供明确属于代码、数学、医疗或嵌入方向的模型。

### 📦 微调与量化（社区微调、GGUF、AWQ）

#### [SC117/Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata)
- **作者：** SC117
- **点赞：** 379 ｜ **下载：** 331,329
- **一句话说明：** 一款带有 GGUF、`q4-lite` 和 `abliterated` 标签的 Qwen4 社区衍生模型，值得关注的是其量化部署与行为改造路线，而非已被验证的性能提升。
- **任务标注：** `image-text-to-text`；实际视觉能力及运行工具兼容性需进一步核实。

#### [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)
- **作者：** jesdga
- **点赞：** 401 ｜ **下载：** 2,322,382
- **一句话说明：** 一款标注为基于 Qwen4-35B-A3B 微调的 MoE 衍生模型，以本次样本最高下载量体现出较强的传播热度，但具体训练目标与能力变化尚不明确。
- **信息缺口：** 任务字段为 N/A，不能仅凭名称判断其对话、推理或多模态表现。

## 生态信号

本次样本中，Qwen4 家族占据三席中的两席，且下载量明显领先，显示社区衍生版本具有较强吸引力。GGUF、q4-lite 与微调标签表明，部署便利性和模型定制仍是活跃方向；abliterated 则反映了行为改造需求，但不代表能力提升。榜单体现的是可分发模型产物的活跃度，缺少许可证与闭源服务对照数据，尚不足以判断开源权重相对闭源的整体消长。

## 值得探索

1. **[cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)**  
   适合研究轻量语音转写。建议重点测试中文、噪声环境与长音频表现，并记录延迟、显存和识别错误率。

2. **[Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata)**  
   适合探索 GGUF 部署与行为改造的取舍。建议对照基础模型评估量化损失、拒答行为及安全边界，不将“更少拒答”等同于“更强能力”。

3. **[Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)**  
   适合追踪高下载社区微调版本。优先核查模型卡、许可证、训练说明与评测结果，再判断其热度是否对应实际使用价值。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*