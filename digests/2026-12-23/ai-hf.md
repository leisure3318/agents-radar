# Hugging Face 热门模型日报 2026-12-23

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 20 个模型 | 生成时间: 2026-12-23 05:15 UTC

---

# Hugging Face 热门模型日报
**2026 年 12 月 23 日｜基于所提供的 20 个热门仓库快照**

> **口径说明**：本文未独立核验仓库信息；点赞、下载按输入数据展示，不视为当日新增或独立用户数。原列表并非按所列点赞数严格递减，以下按主要用途归类，同一模型不重复收录。模型能力与定位以任务、标签和名称为线索，不代表实测结论。

## 一、今日速览

NemoChonk 与 Muse-Glimmer 是本期最显眼的两条主线：前者 Nano 版本以 **2,424 次点赞**领跑所给样本，后者形成官方权重、官方 GGUF 与多个社区版本并行的分发生态。  
**量化仓库的下载表现突出**，Unsloth 的 NemoChonk Nano GGUF、AtomicChat 的 Muse-Glimmer GGUF 均超过 200 万次下载，但不能直接等同于用户规模。  
多模态热点已覆盖图文对话、图像转 3D、视频生成与语音合成，Apple FLiTo、caramel-2 等为通用助手之外提供了探索方向。  
低激活参数命名、GGUF、混合精度与 NVFP4 等线索共同表明，**部署成本与硬件适配**正成为模型传播的重要抓手。

## 二、热门模型

### 🧠 语言模型
*以通用文本生成、对话为主要定位。*

- **[Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)**  
  作者：nvidia｜👍 **865**｜⬇️ **11,344**  
  NVIDIA 的文本生成模型，名称标示 30B/A3B 参数配置，适合关注较低激活计算量路线，但实际效率仍需实测。

- **[Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat)**  
  作者：GeneralReasoning｜👍 **437**｜⬇️ **2,840**  
  带有 `qwen3` 标签的 20B 对话模型，当前呈现关注度相对突出、下载规模较小的特征，值得进一步查看模型卡与评测。

- **[SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B)**  
  作者：HuggingFaceSwarms｜👍 **379**｜⬇️ **1,977**  
  以文本生成为主任务的 9B 模型，同时带有图文任务标签，轻量级定位与跨模态线索值得关注，具体能力边界待核实。

### 🎨 多模态与生成
*涵盖图文理解、3D、视频与语音。*

- **[NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)**  
  作者：mistralai｜👍 **2,424**｜⬇️ **29,753**  
  图文对话预览模型，名称标示 95B/A7B 配置，本期样本点赞最高，并已带动多个社区量化仓库出现。

- **[Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)**  
  作者：meta-models｜👍 **1,532**｜⬇️ **36,579**  
  30B 图文对话模型，其周边聚集多个 GGUF 与混合精度版本，是本期衍生活动最活跃的模型家族之一。

- **[NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)**  
  作者：mistralai｜👍 **886**｜⬇️ **7,771**  
  名称标示 422B/A24B 配置的大型图文预览模型，为关注大规模多模态部署的团队提供研究对象，资源需求需单独评估。

- **[FLiTo](https://huggingface.co/apple/FLiTo)**  
  作者：apple｜👍 **884**｜⬇️ **68,196**  
  面向图像转 3D，带有 Gaussian Splatting 与 MLX 标签，是本期区别于通用聊天模型的鲜明热点。

- **[caramel-2](https://huggingface.co/naklecha/caramel-2)**  
  作者：naklecha｜👍 **466**｜⬇️ **6,879**  
  带有 MLX 标签的文本转语音模型，为语音合成及 Apple 平台相关部署提供了值得检查的候选。

- **[Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3)**  
  作者：DataifyResearch｜👍 **305**｜⬇️ **387,899**  
  以图像转视频为主任务，兼有参考图生视频和音视频标签，在本期视频生成条目中拥有较显著的下载规模。

- **[dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b)**  
  作者：Sandflow｜👍 **522**｜⬇️ **4,215**  
  9B 级图文模型，同时带有 `qwen3_5` 与 `image-to-3d` 标签，跨任务定位引人关注，但不能仅凭标签确认完整 3D 生成能力。

### 🔧 专用模型
*按名称或标签体现的专用方向归类，部分条目亦包含量化属性。*

- **[NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)**  
  作者：nvidia｜👍 **529**｜⬇️ **4,466**  
  名称指向 Decision 定位、采用 NVFP4 标识的 8B 模型，低精度部署值得关注；输入未提供任务字段，具体用途需查模型卡。

- **[Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF)**  
  作者：banyohavlusu23｜👍 **673**｜⬇️ **791,937**  
  名称标示代码蒸馏方向的 Qwen4 系 GGUF 模型，将代码专用化与本地分发结合，下载量在本期样本中较突出。

### 📦 微调与量化
*涵盖 GGUF、低比特权重、社区改造与工作流适配。*

- **[Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)**  
  作者：unsloth｜👍 **751**｜⬇️ **2,018,639**  
  Muse-Glimmer 的社区 GGUF 版本，超过 200 万次下载，显示围绕该家族的本地部署分发相当活跃。

- **[loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb)**  
  作者：LoyalAI｜👍 **847**｜⬇️ **340,642**  
  带有 GGUF、三值权重及工具使用标签的对话模型，低内存定位具有吸引力，但名称中的“6gb”不应直接视为运行内存保证。

- **[Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF)**  
  作者：AtomicChat｜👍 **833**｜⬇️ **2,160,199**  
  以“Uncensored”命名的社区 GGUF 版本，兼有 GSQ、RCO 和混合精度标签，体现行为定制与量化组合的热度；名称不构成能力或安全性保证。

- **[NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF)**  
  作者：unsloth｜👍 **473**｜⬇️ **2,649,940**  
  NemoChonk Nano 的社区 GGUF 版本，是本期下载最高的单个仓库，突出体现量化分发层的传播能力。

- **[Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)**  
  作者：meta-models｜👍 **398**｜⬇️ **1,193,847**  
  与原模型同作者发布的 GGUF 仓库，说明原作者也在直接覆盖本地推理分发，而非完全依靠社区转换。

- **[Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF)**  
  作者：ISTA-DASLab｜👍 **258**｜⬇️ **38,854**  
  强调 GSQ、RCO 与混合精度的量化版本，适合作为同一家族不同量化方案之间的对照对象。

- **[Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt)**  
  作者：jesdga｜👍 **373**｜⬇️ **734,675**  
  标签明确关联 NemoChonk Nano 的社区量化衍生仓库，下载表现显示该底座已形成多条分发路径，具体改造方式需进一步核验。

- **[Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami)**  
  作者：Comfy-Org｜👍 **364**｜⬇️ **597,470**  
  基于 Qwen-Image-Edit-2509 的图像编辑微调仓库，结合 ComfyUI 与单文件扩散格式，体现工作流适配型模型的传播优势。

## 三、生态信号

本期样本中，NemoChonk 与 Muse-Glimmer 势头最强，既有原始仓库热度，也形成多条社区分发支线。GGUF、混合精度、三值权重和 NVFP4 同时出现，表明部署成本与硬件适配是重要竞争点。公开权重周边协作活跃，但不能据此判断其对闭源服务的份额变化；仓库可下载也不等于许可证符合开源定义。量化、行为定制与工作流适配，正成为基础模型之外的重要生态层。

## 四、值得探索

1. **[NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)**  
   **适合研究多模态模型的部署取舍。** 原始仓库关注度高、量化衍生丰富，可围绕同一底座比较精度、内存与吞吐；注意预览状态及总权重带来的存储需求。

2. **[Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)**  
   **适合建立量化评测基线。** 同作者 GGUF 与多个社区版本并存，便于对照量化质量；测试前应确认推理后端是否支持其视觉组件。

3. **[FLiTo](https://huggingface.co/apple/FLiTo)**  
   **适合探索聊天之外的生成应用。** 图像转 3D 与 Gaussian Splatting 定位明确，可重点评估重建质量、处理时延及输出与下游工具的兼容性。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*