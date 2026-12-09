# ArXiv AI 研究日报 2026-12-09

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-09 07:53 UTC

---

# ArXiv AI 研究日报
**2026 年 12 月 9 日｜覆盖所提供的 50 篇论文，发布日期均为 12 月 8 日**

> **阅读说明**：以下分析基于所提供的标题与摘要节选，未核验全文、实验结果或开源状态；“值得关注”代表研究选题与潜在价值判断，不等同于结论已获验证。

## 一、今日速览

今日最突出的主线是：**智能体研究正从“完成任务”转向“从执行经验中持续改进”**，探索调度、失败回放、技能积累和可验证任务合成形成了一组互补方向。语言模型方面，参数扩展与分块扩散展示了效率优化的新路径，也提示架构选择可能重新引入既有能力缺陷。评估研究进一步强调测量的可信度：毒性评分的可复现性、科学任务的端到端完成度，比单一榜单分数更值得审视。多模态系统则继续走向实时交互与结构化控制，全双工语音、可编程视频和可审计科学智能体尤其值得跟踪。

## 二、重点论文

### 🧠 大语言模型：架构、训练与评估

**1. [Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings](http://arxiv.org/abs/2612.13575v1)**  
**作者**：D. Tarjan  
**核心贡献与关注点**：探索逐层 N-gram 嵌入的参数扩展路径，值得关注其能否借助可卸载参数缓解加速器显存对模型容量的限制。

**2. [The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse](http://arxiv.org/abs/2612.13531v1)**  
**作者**：Z. Zheng、C. Zhang、S. Yu 等  
**核心贡献与关注点**：指出分块扩散模型的跨块自回归结构会重新引入反转诅咒，为理解 KV 缓存、生成效率与双向建模能力之间的取舍提供切口。

**3. [Recovery, Transfer and Forgetting with On-Policy Distillation](http://arxiv.org/abs/2612.13544v1)**  
**作者**：A. Adhikari、F. Strub、T. Hosking  
**核心贡献与关注点**：研究在策略蒸馏中学生模型如何恢复、迁移或遗忘教师能力，对多专家融合与小模型后训练具有直接实践价值。

**4. [The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated](http://arxiv.org/abs/2612.13623v1)**  
**作者**：D. Hartmann、A. R. Luther、L. Seiling 等  
**核心贡献与关注点**：审视毒性评分中工具、版本与配置记录不足的问题，提醒研究者先确认评估量可追溯、可复现，再比较模型安全性。

### 🤖 智能体与推理：探索、学习与修复

**5. [Training Language Models to Orchestrate Their Own Exploration](http://arxiv.org/abs/2612.13552v1)**  
**作者**：I. Wu、Y. Qu、A. Setlur 等  
**核心贡献与关注点**：针对长思维链中探索资源分配低效的问题，研究让模型自行组织探索，关注点从“生成更多推理”转向“更有效地使用推理预算”。

**6. [AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents](http://arxiv.org/abs/2612.13437v1)**  
**作者**：G. Zhao、J. Liu、T. Yu 等  
**核心贡献与关注点**：将失败执行转化为经回放验证的反事实监督，通过诊断、可执行修复与重启回放，尝试让智能体调试建立在可检验的证据之上。

**7. [Reference-Free Skill-Based Self-Evolution for Professional Work](http://arxiv.org/abs/2612.13587v1)**  
**作者**：Z. Chen、R. S. Boppana、L. Song 等  
**核心贡献与关注点**：面向缺乏明确标准答案和外部验证器的专业任务探索技能式自进化，直面开放式工作中“如何判断经验是否值得学习”的难题。

**8. [OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](http://arxiv.org/abs/2612.13448v1)**  
**作者**：M. Li、J. Zhou、L. Zhang 等  
**核心贡献与关注点**：以可验证任务合成训练办公编辑智能体，为文档、表格与演示文稿操作提供更可扩展的训练任务来源。

### 🔧 方法与框架：基准、生成建模与持续学习

**9. [AI4Sci-Bench: End-To-End Science Tasks for AI Agents](http://arxiv.org/abs/2612.13502v1)**  
**作者**：G. Luo、W. Luo、Y. Wang 等  
**核心贡献与关注点**：汇集来自十余家科研机构的 100 项端到端科学分析任务，将科学智能体评估从孤立问答推进到真实研究工作流。

**10. [Noise Schedule Tuning for Flow Matching](http://arxiv.org/abs/2612.13634v1)**  
**作者**：M.-F. Balcan、N. M. Boffi、A. Kalavas 等  
**核心贡献与关注点**：聚焦 Flow Matching 的噪声调度选择，值得检查这一基础设计如何影响生成过程，以及结论能否迁移到不同数据和模型规模。

**11. [What Memory Do World Models Need?](http://arxiv.org/abs/2612.13504v1)**  
**作者**：M. Cui、S. Zhang、H. Lu 等  
**核心贡献与关注点**：围绕交互式视频世界模型的场景重访一致性，研究长期视觉信息的保留与压缩，切中世界模型“记得住且用得起”的关键矛盾。

**12. [Safe Deployment-Time Learning from Untrusted Users](http://arxiv.org/abs/2612.13633v1)**  
**作者**：D. Kaymak、B. Liu  
**核心贡献与关注点**：讨论部署后从不可信用户获取新类别标签的安全问题，涉及视觉语言模型、分类器与同义词检查组成的学习流程，凸显持续学习的数据入口风险。

### 📊 应用：实时交互、可控生成与科学发现

**13. [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](http://arxiv.org/abs/2612.13684v1)**  
**作者**：J. Li、Y. Bian、Y. Zhang 等  
**核心贡献与关注点**：提出常在线语音前端与异步 LLM 后端协作的全双工智能体，并宣称开放数据、模型与运行框架，为实时语音交互提供系统级研究入口。

**14. [Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](http://arxiv.org/abs/2612.13678v1)**  
**作者**：N. S. Dutt、H. Jeong、N. J. Mitra 等  
**核心贡献与关注点**：以视觉程序统一表达视频生成控制，试图弥补文本与图像提示对布局、运动和时序约束表达不足的问题。

**15. [Open-ended and auditable chemical discovery with AI agents](http://arxiv.org/abs/2612.13505v1)**  
**作者**：N. T. Runcie、A. S. Hackett、J. Robertson 等  
**核心贡献与关注点**：提出面向化学分析的 SpecDeck 智能体框架，将开放式探索与可审计性并置，值得考察其如何把分析信号、推断过程与结论连接起来。

## 三、研究趋势信号

今日投稿呈现三条相互关联的信号：一是智能体训练从结果奖励转向过程资产，失败回放、技能沉淀与可验证任务合成成为学习来源；二是效率优化开始接受能力边界审查，分块扩散、记忆压缩和参数卸载都需回答“节省了什么、牺牲了什么”；三是评估转向可追溯的真实工作流，科学分析、办公编辑和安全测量强调证据链，而非仅依赖模型裁判或单一准确率。

## 四、值得精读

### 1. [AgentBlackBox](http://arxiv.org/abs/2612.13437v1)
**理由**：把失败诊断、反事实修复和验证回放连成闭环，兼具训练价值与工程价值。精读时重点检查：回放如何保证有效、修复能否跨任务泛化，以及验证成本是否可控。

### 2. [The Block Boundary Curse](http://arxiv.org/abs/2612.13531v1)
**理由**：直接触及扩散语言模型走向高效部署时的架构代价。重点检查反转失败与块边界的因果联系、对照实验，以及问题能否通过训练或分块策略缓解。

### 3. [AI4Sci-Bench](http://arxiv.org/abs/2612.13502v1)
**理由**：真实科研任务可能揭示通用智能体榜单遗漏的能力短板。精读时重点关注任务真实性、数据与工具可获得性、评分可靠性，以及失败能否被定位到具体工作流环节。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*