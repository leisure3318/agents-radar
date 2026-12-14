# Hugging Face 热门模型日报 2026-12-14

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 13 个模型 | 生成时间: 2026-12-14 10:58 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-14｜样本：13 个热门模型**

> 本报基于所提供的榜单快照整理，未独立核验模型卡与性能。点赞、下载数沿用原始数据；“热门”不等同于当日发布，下载量也不代表独立用户数。

## 今日速览

- **Qwen 衍生生态最为活跃**：13 个模型中，4 个带有 Qwen4 相关标签，覆盖多模态变体与 GGUF 量化版本。
- **音乐生成出现双路线热度**：ACE-Music 面向文本生成音乐，Google Magenta 则聚焦实时音频，两者共同扩大音频模型的关注面。
- **图像编辑与本地推理具有明显下载信号**：Ideogram 的 ComfyUI 相关版本下载约 26.7 万，两个 Qwen4 GGUF 仓库分别达到约 86.4 万和 104.2 万。
- **热门任务正在向通用聊天之外扩散**：脑信号解码、模型嵌入、GUI 智能体及稀疏视角三维重建均进入本次榜单。

## 热门模型

*按主要任务与分发形态归类，每个模型仅列一次；部分社区变体仍归入其主要能力类别。*

### 🧠 语言模型
**[BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base)**  
作者：BILGEM-AI｜👍 426｜下载：4,594  
带有 Qwen3 标签的 9B 级文本生成基础模型，体现出围绕成熟模型家族继续开发基础模型的社区活力。

### 🎨 多模态与生成

**[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)**  
作者：ACE-Music｜👍 648｜下载：3,428  
面向文本到音乐及歌曲生成的模型，较高点赞数显示社区对音乐创作工具的关注，但实际生成速度与质量仍需验证。

**[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)**  
作者：ideogram-ai｜👍 851｜下载：267,159  
面向图生图与图像编辑、提供 ComfyUI 相关分发形态的模型，是本样本中点赞数最高的条目，兼具创作工具链与下载热度。

**[ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B)**  
作者：ukisai｜👍 447｜下载：2,184  
基于 Qwen4 MoE 体系的图文输入、文本输出模型，反映社区正在围绕 Qwen4 探索差异化变体，具体优化方向需查看模型卡。

**[google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3)**  
作者：google｜👍 471｜下载：14,969  
以音频到音频为主要任务，并带有文本到音频及 TFLite 标签，实时音乐交互与部署形态是其值得关注的方向。

**[thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base)**  
作者：thinkingmachines｜👍 317｜下载：3,052  
支持图文输入的多模态基础模型，带有 MoE 与 `inkling2_loop` 标签，为研究不同架构设计提供了新样本。

**[Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2)**  
作者：Cloudflare｜👍 263｜下载：853  
带有 Qwen4 MoE 标签的图文理解模型，说明 Qwen4 衍生开发不仅来自个人社区，也吸引了企业参与。

**[facebook/grog3d](https://huggingface.co/facebook/grog3d)**  
作者：facebook｜👍 294｜下载：572  
面向图像到三维、稀疏视角场景重建的模型，代表生成与感知模型向三维空间任务的延伸。

### 🔧 专用模型

**[facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)**  
作者：facebook｜👍 384｜下载：35,262  
带有脑解码、EEG 与 fMRI 标签的基础模型，体现神经科学数据建模的关注度；具体输入输出能力需以模型卡为准。

**[weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B)**  
作者：weightspacelabs｜👍 446｜下载：4,009  
以基础模型和模型嵌入为标签的专用模型，值得研究模型表征方向的开发者关注，不宜直接视作普通文本嵌入模型。

**[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)**  
作者：SteelmanLabs｜👍 273｜下载：944  
任务标注为 robotics，同时覆盖 computer use、browser use、GUI agents 与 VLA 标签，体现小参数模型向交互执行任务拓展的趋势。

### 📦 微调与量化

**[sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF)**  
作者：sergiogmn｜👍 499｜下载：863,786  
Qwen4 衍生的 GGUF 分发版本，带有 imatrix、gsq 等标签，高下载量是社区量化与本地推理需求的突出信号。

**[nokeepai/Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF)**  
作者：nokeepai｜👍 515｜下载：1,042,437  
带有 llama.cpp 与 abliterated 标签的 Qwen4 GGUF 衍生版本，以本样本最高下载量凸显本地部署热度；行为修改后的可靠性与安全边界需单独评估。

## 生态信号

Qwen 家族势头最强：4 个条目带有 Qwen4 标签，Bilge 则关联 Qwen3，显示基础架构正被持续衍生与再分发。两个 GGUF 仓库下载均超 86 万，本地推理与社区量化是醒目信号。企业发布与个人改造并行，多模态和专用任务共同扩张。不过，Hub 权重格式不等于开放许可证；该榜单也不足以判断开放权重相对闭源服务的整体份额变化。

## 值得探索

1. **[Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)**  
   适合图像创作与工作流开发者优先尝试。重点验证图像编辑效果、ComfyUI 接入成本及显存需求。

2. **[magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3)**  
   适合交互音乐与实时音频应用研究。重点观察端到端延迟、连续生成稳定性，以及 TFLite 部署约束。

3. **[Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF)**  
   适合本地推理与量化评测。可比较不同量化档位的内存占用、吞吐和质量损失，并核实所用运行时对图文能力的支持。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*