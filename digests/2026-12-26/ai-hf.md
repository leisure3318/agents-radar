# Hugging Face 热门模型日报 2026-12-26

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 7 个模型 | 生成时间: 2026-12-26 01:58 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-26**

> **数据说明**：本报基于所提供的 7 个模型快照整理，未独立核验模型卡或发布时间；“热门”不等于“今日发布”。原始列表标注按周点赞排序，但所列点赞数并非降序，以下按类别呈现，不推定周榜名次。

## 一、今日速览

本期热点覆盖推理语言模型、视觉语言模型、端侧语音和动态三维生成，模型生态持续向多模态扩展。**FermionResearch/Neutrino-2** 以 434 个点赞领跑所列模型，其推理与循环计算标签值得关注。部署侧，**DeepSeek-V4.1-Flash 的 GSQ-RCO-GGUF 版本**下载量约 122 万，显著高于其余样本，凸显量化分发的活跃度。腾讯与 inclusionAI 的多模态 Flash 模型，以及 Neuphonic 的端侧语音模型，共同体现出对低延迟、低资源使用场景的关注，但具体性能仍需实测。

## 二、热门模型

### 🧠 语言模型
*LLM、对话模型、指令微调*

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---:|---:|---|
| [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 434 | 5,666 | 面向文本生成，带有 reasoning、looped 标签；在本样本中点赞最高，推理与循环计算方向是其主要关注点。 |

### 🎨 多模态与生成
*图像、视频、音频、文本到 X*

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---:|---:|---|
| [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 357 | 2,967 | 混元家族的图文输入、文本输出模型，Flash 定位与多模态能力使其成为值得评估的交互模型。 |
| [ActionMeshV2](https://huggingface.co/facebook/ActionMeshV2) | facebook | 295 | 2,361 | 任务标注为图像到 3D，并带有 video-to-4D、animation 标签，关注点延伸至动态三维内容生成。 |
| [neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 269 | 5,655 | 带有多语言、声音克隆和端侧运行标签的语音合成模型，契合本地化语音应用需求。 |
| [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | inclusionAI | 214 | 0 | 面向图文对话，架构标签指向视觉语言 MoE；已有点赞关注，但下载数为 0，尚不能据此判断实际使用情况。 |

### 🔧 专用模型
*代码、数学、医疗、嵌入*

本期样本中，**暂无明确归入上述专用任务的模型**。推理标签本身不足以将 Neutrino-2 判定为数学专用模型。

### 📦 微调与量化
*社区微调、GGUF、AWQ*

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---:|---:|---|
| [NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 328 | 58,433 | Nemotron Labs 家族的 4B GGUF 文本生成版本，带有 llama.cpp 标签，适合关注轻量本地推理的开发者。 |
| [DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 262 | 1,224,316 | DeepSeek 衍生的 GGUF 量化版本，突出 GSQ、RCO 与混合精度标签，下载量在本样本中遥遥领先。 |

*分类按主要观察角度划分，不重复收录；GGUF 格式不自动代表所有硬件或运行时均可直接使用。*

## 三、生态信号

本样本中，DeepSeek 衍生量化版本下载领先，Nemotron GGUF 也呈现部署关注度；混元、Ling 则体现多模态 Flash 路线的活跃。GGUF 同时出现在语言与语音模型中，说明本地推理工具链正向更多模态延伸。开放分发与量化适配是可见热点，但仅凭上榜及文件标签，无法确认许可证开放程度，也不能推断开源权重相对闭源的整体份额变化。

## 四、值得探索

1. **[Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)**  
   适合研究推理与循环计算机制。建议重点核验模型卡中的实现方式，并测试推理质量、延迟和计算成本之间的权衡。

2. **[DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF)**  
   适合研究量化部署与混合精度策略。高下载量是关注信号，但仍需比较不同量化配置的质量损失、内存占用和运行时兼容性。

3. **[neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1)**  
   适合探索端侧、多语言语音交互。建议实测目标设备上的实时率与语音质量；涉及声音克隆时，应确认声音授权与使用许可。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*