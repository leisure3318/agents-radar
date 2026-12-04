# Hugging Face 热门模型日报 2026-12-04

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 5 个模型 | 生成时间: 2026-12-04 11:39 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-04｜观察范围：所提供的 5 个热门模型**

## 今日速览

Qwen4 是本次榜单的关注中心：原版、官方 FP8 版与社区 GGUF 版占据三个席位，显示模型发布与部署适配正在同步推进。五个模型中有四个标注为 `image-text-to-text`，视觉与文本融合是这份样本的主要方向。MedGemma 将关注点引向医疗场景，H3 风格迁移 LoRA 则体现了视频生成社区的活跃度。值得注意的是，Qwen4 系列点赞较高但下载较低，而 H3 LoRA 已有 12,919 次下载，说明关注热度与实际获取行为并不总是同步。

## 热门模型

*以下按主要用途归类，不重复收录；点赞与下载均沿用所提供的数据。*

### 🧠 语言模型
本次没有单独归入此类的纯文本模型；具备视觉输入能力的 Qwen4 原版列入多模态类别。

### 🎨 多模态与生成

#### [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- **作者：** Qwen
- **点赞：** 2,899｜**下载：** 12
- **一句话说明：** 标注为 `qwen4_moe` 的图文输入、文本输出模型，以本组最高点赞及同步出现的量化衍生版本，成为最受关注的模型底座。
- **许可信息：** 标签明确标注 Apache-2.0。

### 🔧 专用模型

#### [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)
- **作者：** google
- **点赞：** 190｜**下载：** 1
- **一句话说明：** 面向医疗方向的图文交互模型，凭借垂直领域定位受到关注，但当前数据不足以判断实际采用程度或临床能力。

### 📦 微调与量化

#### [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
- **作者：** unsloth
- **点赞：** 842｜**下载：** 0
- **一句话说明：** Qwen4 的社区 GGUF 版本，面向本地推理与量化部署需求，是榜单中最显著的社区适配信号；具体量化档位与运行支持仍需查看模型卡。

#### [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)
- **作者：** Qwen
- **点赞：** 211｜**下载：** 10
- **一句话说明：** 官方提供的 Qwen4 FP8 版本，体现降低权重存储与部署资源开销的方向，实际收益取决于硬件和推理框架支持。

#### [Ashmotv/H3-Style-Transfer-LoRA](https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA)
- **作者：** Ashmotv
- **点赞：** 239｜**下载：** 12,919
- **一句话说明：** 面向 H3 视频工作流的风格迁移 LoRA，带有图生视频与视频到视频标签，并以本组最高下载量呈现出较强的获取需求。

## 生态信号

Qwen4 在五个席位中占据三个，呈现“原版发布—官方 FP8—社区 GGUF”的协同扩散路径，是本组最强的家族信号。Qwen 原版明确标注 Apache-2.0，说明可获取权重及宽松许可仍具吸引力，但本样本不足以判断开源相对闭源的整体走势。量化与轻量微调两条路线并行：前者服务部署效率，后者服务视频风格定制。下载差异提示，发布热度、工具适配与实际使用应分开观察。

## 值得探索

1. **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**  
   适合作为本轮多模态能力评估的起点，并为后续比较量化版本提供基线。

2. **[Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**  
   适合关注本地部署的开发者，重点考察显存占用、推理速度、视觉输入支持及量化后的质量变化。

3. **[H3-Style-Transfer-LoRA](https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA)**  
   适合视频创作者与微调研究者，值得测试风格可控性、跨帧一致性以及与基础模型的兼容性。

> **数据说明：** 本报仅依据所提供的快照整理，未独立核验模型卡或评测结果；下载数不等同于独立用户数，也不能单独代表生产采用规模。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*