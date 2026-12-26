# ArXiv AI 研究日报 2026-12-26

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-26 01:58 UTC

---

# ArXiv AI 研究日报
**2026-12-26｜基于所提供的 50 篇论文条目**

> **阅读说明**：所列论文发布日期均为 2026-12-24。本日报依据提供的标题与摘要节选整理，未核验全文及实验结果；涉及性能优势的表述应视为作者主张。文末保留其余论文链接，便于完整追踪。

## 一、今日速览

1. **智能体自我改进成为最密集的研究主线**：RSIBench、RSI-Galaxy 与临床安全门控工作，分别关注如何评估、实现和约束智能体运行框架的持续演化。
2. **世界模型从内容生成走向决策基础设施**：机器人、金融与社会模拟等方向共同探索“先预测环境，再选择行动”的价值，其中 WAM 与 VLA 的受控比较尤其值得关注。
3. **推理效率优化呈现多路线并进**：连续扩散语言模型、稀疏注意力、低比特量化以及 GPU/NPU 数值一致性，分别切入生成步骤、计算量、存储与部署可靠性。
4. **评测正在从单次得分转向真实工作流与失效机制**：专业 CAD、多轮代码修改、中英等语言混用指令，以及跨组件安全问题，都在推动更贴近实际部署的评价方式。

## 二、重点论文

### 🧠 大语言模型：架构、生成与指令遵循

#### 1. [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1)
**作者**：A. Elsayed、A. Heakl、A. Shaker 等  
**核心贡献与看点**：让 LLM 将算法的单步操作写入 Transformer 模块权重，再通过循环执行扩展计算长度，探索将“会解释算法”转化为“可执行算法”的新路径。

#### 2. [CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps](http://arxiv.org/abs/2612.41338v1)
**作者**：M. Zhang、W. Luo、T. Hu 等  
**核心贡献与看点**：针对连续扩散语言模型的推理采样问题提出求解方法，并以“16 步生成千 token”为核心主张，值得进一步检查其生成质量、实际延迟与计算成本之间的权衡。

#### 3. [Drift Is Easy, Parsing Is Hard: Diagnosing and Fixing Instruction Following Under Code-Switching](http://arxiv.org/abs/2612.41238v1)
**作者**：R. Kumar、C.-J. Hsieh  
**核心贡献与看点**：构建覆盖 10 个语言对、5,977 段对话且带有英文配对版本的 CS-IF 基准，将混合语言指令遵循问题推进到可对照的失效诊断层面。

### 🤖 智能体与推理：自我改进与系统安全

#### 4. [RSIBench: Can AI Agents Improve Their Own Harnesses?](http://arxiv.org/abs/2612.41450v1)
**作者**：Y. Zhang、H. Cao、W. Gu 等  
**核心贡献与看点**：将智能体能否改进自身运行框架作为评测对象，为递归自我改进提供比单次任务成功率更直接的研究入口。

#### 5. [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](http://arxiv.org/abs/2612.41368v1)
**作者**：Y. Li、M. Liu、K. Jiang 等  
**核心贡献与看点**：围绕提示、规划、工具、记忆与上下文工程开展运行框架的演化、扩展和内化研究，将智能体优化对象从模型本身扩大到完整执行系统。

#### 6. [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1)
**作者**：M. Deng、X. Zhang、S. Wang 等  
**核心贡献与看点**：揭示技能、记忆和 MCP 工具等不同组件载体组合后的攻击面，提示单组件防护不能直接等同于系统级安全。

### 🔧 方法与框架：效率与部署可靠性

#### 7. [NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale](http://arxiv.org/abs/2612.41334v1)
**作者**：X. Xie、Z. Yu、R. Zhang 等  
**核心贡献与看点**：针对 GPU/NPU 软件栈迁移中的预测与参数更新差异开展诊断和缓解工作，直接对应异构算力部署中的复现与维护难题。

#### 8. [A Progressively Compensated Linear Indexer for Sparse Attention](http://arxiv.org/abs/2612.41318v1)
**作者**：G. Li、H. Xu、L. Yang 等  
**核心贡献与看点**：利用少量索引头筛出值得完整打分的键，并引入渐进补偿机制，探索“候选筛选不必等于最终注意力选择”的稀疏计算设计。

#### 9. [DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization](http://arxiv.org/abs/2612.41241v1)
**作者**：Z. Gu、Z. Yang、G. Wang 等  
**核心贡献与看点**：联合优化码本与量化分配，针对极低比特训练后量化中的质量损失提出方法，具有明确的低成本部署价值。

### 📊 应用：机器人、专业生产力与医疗

#### 10. [WAM Beats VLA on Most Tasks in a Controlled Comparison](http://arxiv.org/abs/2612.41454v1)
**作者**：Y. Wu、B. Dong、H. Li 等  
**核心贡献与看点**：以规模相近的预训练骨干进行 WAM 与 VLA 的受控比较，尝试减少既有比较中的混杂因素，是判断机器人模型路线的重要证据入口，但不宜将标题结论外推到所有任务。

#### 11. [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](http://arxiv.org/abs/2612.41332v1)
**作者**：Y. Wang、X. Fang、R. Fang 等  
**核心贡献与看点**：以专业 CAD 工作流检验多模态智能体，推动评测从孤立视觉理解与工具调用转向完整生产力任务。

#### 12. [Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](http://arxiv.org/abs/2612.41292v1)
**作者**：S. Xi、S. Hu、S. Wang 等  
**核心贡献与看点**：将安全门控引入临床智能体递归自我改进，关注“修复当前决策却破坏其他行为”的回归风险，凸显高风险领域不能只优化目标分数。

## 三、研究趋势信号

今日投稿呈现三条相互关联的信号：一是优化单位从模型权重扩展到提示、记忆、工具与执行框架，智能体系统本身开始成为学习对象；二是评测从静态准确率转向长期工作流、回归风险与有限预算监督；三是世界模型与高效推理同步向真实部署靠拢。接下来值得关注的，不只是“能否自我改进”，而是改进能否跨任务迁移、在统一成本口径下成立，并保持可审计与可回滚。

## 四、值得精读

### 1. [RSIBench](http://arxiv.org/abs/2612.41450v1) —— 判断“自我改进”是否真实发生
**理由**：这一方向很容易将提示调优或测试集适配误当成能力增长。精读时应重点检查训练与评测隔离、迭代预算控制，以及改进能否迁移至未见任务。

### 2. [WAM Beats VLA on Most Tasks in a Controlled Comparison](http://arxiv.org/abs/2612.41454v1) —— 审视机器人路线比较的证据质量
**理由**：受控比较比孤立榜单成绩更有决策价值。重点核查骨干预训练差异、训练数据与计算预算是否可比，以及优势集中在哪些任务类型。

### 3. [Looped Weight-Space Programming](http://arxiv.org/abs/2612.41432v1) —— 探索语言推理与算法执行之间的新接口
**理由**：将算法步骤落实到可循环执行的模块，具有较强的方法启发性。重点关注权重生成的正确性验证、长度外推，以及适用算法范围。

## 附录：其余 38 篇论文索引

*按原始编号排列；与重点论文合计保留全部 50 个 ArXiv 链接。*

| 编号 | 论文链接 | 关注方向 |
|---|---|---|
| 1 | [WorldShop](http://arxiv.org/abs/2612.41455v1) | 交互式世界模型的免训练场景编辑 |
| 4 | [Strongly Language-Centric Causal World Models](http://arxiv.org/abs/2612.41447v1) | 语言中心化世界建模 |
| 5 | [RUA-R1](http://arxiv.org/abs/2612.41437v1) | 跨异构模拟器的机器人强化学习 |
| 6 | [Ramulus](http://arxiv.org/abs/2612.41435v1) | 面向持续研究的多智能体系统 |
| 8 | [Auditing LLM-as-a-Judge Biases in Decision Models](http://arxiv.org/abs/2612.41429v1) | 决策式 LLM 裁判偏差 |
| 9 | [MO-GEPA](http://arxiv.org/abs/2612.41428v1) | 帕累托感知的多目标提示优化 |
| 10 | [At the Edge of Medical Understanding](http://arxiv.org/abs/2612.41423v1) | 异常临床病例预测与洞察评测 |
| 11 | [Learning to Trade Efficiently with Financial World Models](http://arxiv.org/abs/2612.41421v1) | 固定计算预算下的金融世界模型 |
| 12 | [Optimal Last-Iterate Rates for Strongly Convex SGD](http://arxiv.org/abs/2612.41420v1) | 强凸随机优化的最后迭代收敛率 |
| 13 | [Finite Groups have no Nontrivial Periodic Automorphism Towers](http://arxiv.org/abs/2612.41408v1) | 有限群自同构塔理论 |
| 14 | [Memory in the Last Place](http://arxiv.org/abs/2612.41406v1) | 编码智能体记忆的负迁移控制 |
| 15 | [Distance based feature selection for microRNA-cancer classification](http://arxiv.org/abs/2612.41404v1) | 癌症分类的几何驱动特征选择 |
| 16 | [Improved Analysis of Stein Variational Gradient Descent](http://arxiv.org/abs/2612.41400v1) | SVGD 收敛分析 |
| 18 | [Waterproof River](http://arxiv.org/abs/2612.41392v1) | 受控自然语言证明辅导 |
| 19 | [CoreCalc](http://arxiv.org/abs/2612.41391v1) | 基于 Isabelle 的逻辑教学工具 |
| 21 | [DemenCare](http://arxiv.org/abs/2612.41344v1) | 痴呆照护者支持与评价指标 |
| 25 | [eCREAM-medCorpus-v1.1](http://arxiv.org/abs/2612.41323v1) | 930 万条意大利急诊临床记录数据集 |
| 26 | [Patch-Conditioned Regression Recovery from Partial Success in Coding Agents](http://arxiv.org/abs/2612.41320v1) | 编码补丁引入回归后的恢复 |
| 28 | [When Can a Disconnected Agent Act?](http://arxiv.org/abs/2612.41317v1) | 过期策略状态下的授权与安全弃权 |
| 29 | [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](http://arxiv.org/abs/2612.41316v1) | 血液肿瘤药物警戒信号调查 |
| 30 | [cinnamon](http://arxiv.org/abs/2612.41309v1) | 机器学习配置空间声明与校验 |
| 31 | [Fisher-Informed Neural Operators for PDE-Constrained Inversion](http://arxiv.org/abs/2612.41307v1) | 面向 PDE 反问题的神经算子 |
| 32 | [MurdokuBench](http://arxiv.org/abs/2612.41301v1) | 可验证的交互式多模态逻辑推理 |
| 33 | [Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline RL](http://arxiv.org/abs/2612.41298v1) | 分布鲁棒离线强化学习 |
| 34 | [A Polynomial-Time Proportional and Committee-Monotone Rule for Ranked Ballots with Ties and General Constraints](http://arxiv.org/abs/2612.41297v1) | 约束条件下的比例代表投票规则 |
| 36 | [3DGameAgentBench](http://arxiv.org/abs/2612.41291v1) | 需求变化下的游戏编码智能体评测 |
| 37 | [HyLin](http://arxiv.org/abs/2612.41283v1) | 模态感知的长上下文混合注意力 |
| 38 | [RL4BEM](http://arxiv.org/abs/2612.41278v1) | 建筑能源管理强化学习框架 |
| 39 | [Audit Starvation](http://arxiv.org/abs/2612.41276v1) | 有限审计预算下的违规类型遗漏 |
| 40 | [Self-Evolving Agentic Verification of Driving VLAs](http://arxiv.org/abs/2612.41273v1) | 驾驶 VLA 的预算约束验证 |
| 41 | [Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference](http://arxiv.org/abs/2612.41272v1) | 知识图谱增强的零样本交通推断 |
| 42 | [Beyond Full Rank](http://arxiv.org/abs/2612.41268v1) | 高斯化 JEPA 的雅可比与密度关系 |
| 43 | [SocietyFold](http://arxiv.org/abs/2612.41259v1) | 自适应多尺度社会模拟 |
| 44 | [Bandwidth Overshoot in Quantum Feature Maps Under Distribution Shift](http://arxiv.org/abs/2612.41253v1) | 分布偏移下的量子特征映射 |
| 45 | [Dual-Contrastive Sparse Autoencoders Reveal Features of Musical Interpretation](http://arxiv.org/abs/2612.41246v1) | 音乐作品身份与演绎风格的表示分析 |
| 46 | [Reversing the Matthew Split in KV Retention](http://arxiv.org/abs/2612.41245v1) | KV 缓存保留策略的质量分化 |
| 49 | [Do LLM Reviewers Favor LLM-Rewritten Papers?](http://arxiv.org/abs/2612.41229v1) | LLM 审稿对改写文本的偏好 |
| 50 | [Parrot](http://arxiv.org/abs/2612.41227v1) | 帕累托引导的组合扰动鲁棒性测试 |

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*