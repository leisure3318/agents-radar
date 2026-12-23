# ArXiv AI 研究日报 2026-12-23

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-23 05:15 UTC

---

# ArXiv AI 研究日报
**2026 年 12 月 23 日｜基于所提供的 50 篇论文条目**

> 注：所列论文发布日期均为 12 月 22 日。以下依据标题与截断摘要进行筛选和分析，未核验全文；方法效果、理论适用条件与实验结论仍需以原文为准。

## 一、今日速览

今日投稿的突出主线是：**让智能体在更低成本下完成更长、更复杂的任务**，涉及长程蒸馏、检索与规划参数共享，以及工具使用训练。大模型可靠性研究正从“答案是否正确”转向“是否识别信息缺失、是否陷入自我强化错误，以及评测是否真正测到了目标能力”。效率优化也不再局限于压缩模型参数，而是深入到跨层量化误差、世界预测与动作生成的协同设计。理论方面，马尔可夫等价下的反事实识别、在线学习与隐私学习的分离，是值得追踪的基础问题。

## 二、重点论文

### 🧠 大语言模型：训练、对齐与评估

**1. [Mode-Avoiding Unlearning via Negative-Order Rényi Divergence](http://arxiv.org/abs/2612.37178v1)**  
**作者：** E. Zaradoukas、Y. Li、D. Gabrielli 等  
**核心贡献与看点：** 探索以负阶 Rényi 散度构建模式规避式遗忘目标，试图突破常见 KL 目标的行为偏置，值得关注其如何平衡定向遗忘与原有能力保留。

**2. [When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice](http://arxiv.org/abs/2612.37107v1)**  
**作者：** J. Hsia、Z. C. Lipton、A. Singh  
**核心贡献与看点：** 将“理解规则”与“判断规则是否适用于用户”区分开来，研究用户陈述与关键事实缺失如何影响建议，直接关联法律、政策和企业助手的可靠性。

**3. [One Label to Identify, Not to Supervise: Escaping Majority Lock-in in Label-Free Self-Improvement](http://arxiv.org/abs/2612.37014v1)**  
**作者：** P.-P. Arslan  
**核心贡献与看点：** 针对自一致性奖励可能强化系统性错误的问题，探讨用极少外部标签识别错误模式，为无标签自我改进的能力边界提供重要切口。

### 🤖 智能体与推理：规划、工具使用与训练

**4. [HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent](http://arxiv.org/abs/2612.37194v1)**  
**作者：** Y. Chen、Y. Zhao、L. Yan 等  
**核心贡献与看点：** 将事后信息引入长程智能体的在策略蒸馏，面向大小模型能力迁移中的多轮误差累积问题，兼顾任务能力与部署成本。

**5. [MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters](http://arxiv.org/abs/2612.37124v1)**  
**作者：** D. Yang、Y. Luo、Y. Chen 等  
**核心贡献与看点：** 探索让检索、重排和搜索规划共享参数，通过输入与计算深度实现功能分工，为简化多跳 Agentic RAG 系统提供统一建模思路。

**6. [Learning to Surpass: Training Tool-Using Agents with Anchored Feedback](http://arxiv.org/abs/2612.36912v1)**  
**作者：** J. Gkountouras、F. Wang、A. Castelli 等  
**核心贡献与看点：** 面向只有优质最终结果、缺少中间工具轨迹的训练场景，提出锚定反馈路线，尝试摆脱“补造轨迹再模仿”的结构性限制。

**7. [Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning](http://arxiv.org/abs/2612.36734v1)**  
**作者：** A. B. Corrêa、L. C. Melo、A. G. Pereira 等  
**核心贡献与看点：** 围绕专家化、通用化和蒸馏等规划后训练配方展开比较，有助于厘清规划能力提升与训练策略之间的关系。

### 🔧 方法与框架：效率、理论与评测

**8. [DepthQuant: Depth Error Propagation for Mixed-Precision Bit Allocation](http://arxiv.org/abs/2612.36908v1)**  
**作者：** Z. Zhu、W. Meng、Z. Zhang  
**核心贡献与看点：** 将跨深度误差传播纳入混合精度位宽分配，回应仅凭单层信息进行量化决策的局限，具有直接的推理部署价值。

**9. [Counterfactual Identification under Markov Equivalence](http://arxiv.org/abs/2612.36892v1)**  
**作者：** M. W. Park、S. Lee  
**核心贡献与看点：** 将反事实识别推进到因果图只能确定至马尔可夫等价类的场景，更贴近真实因果发现中结构不完全已知的条件。

**10. [Separating Online and Private Learnability Using Random Graphs](http://arxiv.org/abs/2612.36889v1)**  
**作者：** S. Moran、A. Shlimovich、C. Yan  
**核心贡献与看点：** 利用随机图构造研究在线可学习性与差分隐私 PAC 可学习性的分离；摘要声称解决三个开放问题，理论重要性值得重点核验。

**11. [CLARA: Clarification-Driven Measurement of Input Ambiguity in LLMs](http://arxiv.org/abs/2612.36830v1)**  
**作者：** F. Rosseeuw、A. Bahaj、M. Ghogho  
**核心贡献与看点：** 以模型生成的澄清问题而非改写后的答案波动来衡量输入歧义，为助手“何时应该追问”提供新的测量视角。

**12. [Removing Shortcuts Is Not Enough: Auditing Graph Reasoning](http://arxiv.org/abs/2612.36721v1)**  
**作者：** F. Aldabbas、H. Elsafty、R. Sifa  
**核心贡献与看点：** 从任务有效性、留出集能力习得与受控外推等层面审计图推理，提醒研究者：去除已知捷径并不等于证明模型学会了目标推理能力。

### 📊 应用：医疗多模态与具身控制

**13. [Ossa: A compact vision-language model trained on 2.36 million question-answer pairs for musculoskeletal radiograph interpretation](http://arxiv.org/abs/2612.36975v1)**  
**作者：** J. Kim、D. H. Kim、Y. Kim 等  
**核心贡献与看点：** 以 236 万问答对训练紧凑型肌肉骨骼 X 光视觉语言模型，补充胸片之外的医学多模态资源，但临床价值仍需结合外部验证判断。

**14. [CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](http://arxiv.org/abs/2612.36925v1)**  
**作者：** F. Fu、J. Zhang、H. Fan  
**核心贡献与看点：** 针对先预测视频、再生成动作的世界—动作模型，结合条件对齐蒸馏与循环动作细化，面向闭环控制中的采样延迟瓶颈。

## 三、研究趋势信号

今日条目显示，研究重心正从“单次回答更强”转向“完整工作流更可靠、更便宜”：蒸馏、参数共享与动作细化共同服务长程执行。可靠性评估也开始拆分规则理解、事实充分性、输入歧义和真正推理能力，减少对单一准确率的依赖。另一信号是对自我改进边界的重视：自一致性不等于正确性，外部反馈的作用需要更明确地刻画。垂直应用则呈现紧凑模型与专门数据、任务结构协同设计的方向。

## 四、值得精读

### 1. [HI-OPD](http://arxiv.org/abs/2612.37194v1) —— 关注长程智能体的优先读
直接对应智能体落地中的成本与可靠性矛盾。**精读重点：** 事后信息如何转化为训练信号、是否存在训练与推理的信息差，以及收益能否随任务长度保持。

### 2. [One Label to Identify, Not to Supervise](http://arxiv.org/abs/2612.37014v1) —— 关注自我改进边界的优先读
它触及一个基础问题：模型何时无法仅靠自身输出纠正自己。**精读重点：** 不可能性结论的假设范围、“一个标签”的具体作用，以及结论能否超出特定错误模式。

### 3. [Removing Shortcuts Is Not Enough](http://arxiv.org/abs/2612.36721v1) —— 做推理评测的优先读
其价值不仅在某个图任务，更在于审计思路的可迁移性。**精读重点：** 如何区分基准无效、能力未习得和外推失败，避免将分数提升误读为推理能力提升。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*