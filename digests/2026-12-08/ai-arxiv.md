# ArXiv AI 研究日报 2026-12-08

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-08 07:26 UTC

---

# ArXiv AI 研究日报
**2026 年 12 月 08 日｜覆盖所给 50 篇论文，投稿日期均为 12 月 07 日**

> **说明：**以下基于提供的标题与截断摘要筛选，未核验全文；“值得关注”指研究问题与潜在影响，不代表实验结论已获独立验证。

## 一、今日速览

今日最鲜明的主线是：**让模型与智能体在持续变化、长时程任务中真正学会适应**，相关研究覆盖优化器陈旧动量、经验记忆、多智能体通信与递归自改进。LLM 强化学习开始重新审视价值模型和信用分配，尝试解决多轮工具使用中的训练效率问题。效率优化进一步深入数值精度与结构设计，出现面向强化学习的 FP8 训练、扩散模型模块循环复用等方案。安全方面，GPT-2 参数提取研究值得警惕，但其特殊访问接口与数值精度假设，不应等同于普通聊天 API 的现实攻击能力。AI for Science 则继续向**预算约束、长序列和预训练表征复用**推进。

## 二、重点论文

### 🧠 大语言模型｜训练、评估与安全

**1. [Proximal Actor-Critic](http://arxiv.org/abs/2612.10857v1)**  
**作者：**Z. Shan、H. Zhong、X. Chen 等  
**核心贡献与关注点：**面向长时程、多轮工具调用中的信用分配，重新探索 actor-critic 路线；值得关注其能否改善 LLM 强化学习中价值模型的成本与收益平衡。

**2. [When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches](http://arxiv.org/abs/2612.10927v1)**  
**作者：**Y. Xu、G.-M. Jiang  
**核心贡献与关注点：**研究分阶段预训练切换数据源后，Muon 的历史动量如何持续影响更新与遗忘，将数据配方之外的“优化器状态管理”推到前台。

**3. [JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets](http://arxiv.org/abs/2612.10937v1)**  
**作者：**C. Li、Y. Guan、Y. Yu 等  
**核心贡献与关注点：**将多 LLM 评审器加权建模为投资组合问题，为有限人工标注预算下如何组合评审器提供新视角，而非简单平均或只看单体准确率。

**4. [Full-parameter Extraction of GPT-2](http://arxiv.org/abs/2612.10948v1)**  
**作者：**S. Tang、S. Wang  
**核心贡献与关注点：**摘要报告以约 \(7.5\times10^8\) 次查询、单张 A100 约 15 小时提取 GPT-2 small 的全部参数，展示函数访问下的权重泄露风险；但其允许选择嵌入层后的输入并获取 float64 输出，现实适用性必须结合威胁模型判断。

### 🤖 智能体与推理｜经验学习、协作与自改进

**5. [DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](http://arxiv.org/abs/2612.10884v1)**  
**作者：**D. Fan、A. Gronskiy、J. P. Vasseur 等  
**核心贡献与关注点：**以六类超长时程任务评估智能体经验迁移与记忆，覆盖数据科学、金融/API 工作流及软件工程等场景，直指“有记忆是否真的会进步”。

**6. [How to Train Your Swarm: Counterfactual Credit for Scalable Communication](http://arxiv.org/abs/2612.10834v1)**  
**作者：**X. J. Wang、Y. Yue  
**核心贡献与关注点：**探索通过反事实信用分配训练智能体通信，把多智能体协作从提示编排推进到可学习的通信行为，值得关注其性能收益是否足以抵消通信与训练开销。

**7. [RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science](http://arxiv.org/abs/2612.10785v1)**  
**作者：**M. Ning、Y. Niu、H. Li 等  
**核心贡献与关注点：**将科学智能体评测从“改进解答”扩展到“改进产生解答的程序乃至自改进器”，为区分真正递归改进与普通迭代搜索提供测试入口。

### 🔧 方法与框架｜效率、迁移与安全适应

**8. [CoSR: Memory-Efficient FP8 Training for Multitask Reinforcement Learning](http://arxiv.org/abs/2612.10972v1)**  
**作者：**Y. Cai、Q. Zhou、Y. Wu 等  
**核心贡献与关注点：**针对强化学习中自举、非平稳目标与闭环反馈带来的低精度敏感性，探索多任务 RL 的 FP8 训练，关注点在于节省显存的同时能否维持稳定学习。

**9. [GUAVA: GUiding Adaptation to Virtually Any Modality](http://arxiv.org/abs/2612.10961v1)**  
**作者：**M. Li、M. Ganai、M. Pavone  
**核心贡献与关注点：**面向互联网预训练数据中缺失的现实世界模态，研究基础模型的少样本适配，触及通用模型向专业传感数据迁移的关键瓶颈。

**10. [TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs](http://arxiv.org/abs/2612.10823v1)**  
**作者：**B. Zhang、P.-T. Jiang、C. Liu 等  
**核心贡献与关注点：**以选择性 Transformer 模块循环复用压缩扩散模型，为直接删层之外提供替代路径；需注意参数量降低不必然意味着推理计算量或延迟同步下降。

**11. [Online Conformal Shielding: Safe Adaptation under Coupled Distribution Shifts](http://arxiv.org/abs/2612.10763v1)**  
**作者：**J. Choi、Y. Jung、M. Lee 等  
**核心贡献与关注点：**面向耦合分布漂移下的在线适应，研究执行阶段风险控制与探索之间的平衡，强调安全机制也会随环境变化而“过期”。

### 📊 应用｜药物、蛋白质与材料科学

**12. [BDRL: Budget-Aware Dual-Fidelity Reinforcement Learning for De Novo Drug Design](http://arxiv.org/abs/2612.10870v1)**  
**作者：**G. Sun、X. Hu、G. Liu 等  
**核心贡献与关注点：**围绕结合亲和力评估的成本—精度矛盾，提出预算感知的双精度评估强化学习框架，贴近药物设计中昂贵评估资源受限的实际需求。

**13. [HyProt: A Long-Context Hybrid Attention-SSM Protein Language Model and a Matched Comparison with Transformers](http://arxiv.org/abs/2612.10718v1)**  
**作者：**L. Bellahmidi、G. Jebali、A. Fiorellini-Bernardis 等  
**核心贡献与关注点：**结合注意力与状态空间模型处理长蛋白序列，并强调与 Transformer 的匹配比较，适合检验混合架构的收益究竟来自结构还是训练配置差异。

**14. [Frozen foundation interatomic potentials enable fast and data-efficient electron density prediction](http://arxiv.org/abs/2612.10687v1)**  
**作者：**Y. Chae、S. E. Jerng、J.-H. Lee 等  
**核心贡献与关注点：**探索复用冻结的基础原子间势模型进行电子密度预测，将材料基础模型的表征迁移到新物理目标，值得关注其数据效率及跨体系泛化能力。

## 三、研究趋势信号

今日投稿显示，研究正从静态任务得分转向动态环境中的持续能力：优化器动量、经验记忆、模型可塑性与安全阈值都被视为需要维护的状态。多智能体通信和科学自改进也开始强调可训练机制与专门评测，而非仅靠提示编排。另一条主线是受约束的能力复用：以低精度、模块共享、冻结表征和多保真评估降低成本。后续判断应重点看等预算比较、长期稳定性及真实部署假设。

## 四、值得精读

### 1. [Proximal Actor-Critic](http://arxiv.org/abs/2612.10857v1)
**理由：**直接切中 LLM 长时程强化学习的信用分配问题，方法影响面较广。  
**精读重点：**价值模型如何训练、额外计算开销多大，以及在相同采样预算下相对无 critic 方法的收益。

### 2. [DejaVuBench](http://arxiv.org/abs/2612.10884v1)
**理由：**“智能体是否能从经验中持续获益”比单次任务成功率更接近长期部署需求。  
**精读重点：**任务重复与知识迁移如何区分，是否控制记忆检索和上下文成本，以及负迁移是否被充分衡量。

### 3. [Full-parameter Extraction of GPT-2](http://arxiv.org/abs/2612.10948v1)
**理由：**完整参数恢复具有较强安全研究价值，但也最容易因忽略访问条件而被过度解读。  
**精读重点：**可访问接口、输出精度、参数恢复的等价性，以及降低精度或限制查询后攻击是否仍成立。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*