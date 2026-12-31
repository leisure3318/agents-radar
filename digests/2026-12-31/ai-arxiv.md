# ArXiv AI 研究日报 2026-12-31

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-31 02:05 UTC

---

# ArXiv AI 研究日报
**2026 年 12 月 31 日｜基于所提供的 50 篇论文条目**

> **阅读说明**：所列论文发布日期均为 2026 年 12 月 29 日。以下依据提供的标题与截断摘要筛选，未核验全文、实验结果及代码；性能与突破性主张应以原文验证为准。

## 一、今日速览

今日最鲜明的主线，是从“模型能否完成任务”转向“系统能否可靠、经济地持续运行”：研究同时关注智能体交互延迟、长期记忆风险，以及更贴近实际决策的评估方式。长上下文推理效率依然活跃，投机解码与受限显存部署分别尝试缓解计算、缓存及模型存储瓶颈。基础研究方面，输入几何感知优化、无关信息干扰和评估意识的测量有效性，分别触及训练效率、推理可靠性与安全评估。多模态方向则进一步强调物理一致性和运动证据，而非仅追求视觉真实感。

## 二、重点论文

### 🧠 大语言模型：训练、推理可靠性与评估

#### 1. [Toner: Improving Muon and AdamW with Input Geometry](http://arxiv.org/abs/2612.47176v1)
**作者**：M. A. Mohamadi、K. Wen、T. Wang 等  
**核心贡献与关注点**：针对 Transformer 层输入的强各向异性提出轻量预条件规则，为改进 Muon、AdamW 等预训练优化器提供了直接利用输入几何信息的路径。

#### 2. [False Witnesses: When Irrelevant Facts Change Transformer Answers](http://arxiv.org/abs/2612.47085v1)
**作者**：X. Yan、K. Liu、H. Akgün 等  
**核心贡献与关注点**：通过受控两步推理任务研究“关于错误实体的真实事实”如何诱导错误答案，有助于区分知识正确性与证据关联能力，尤其值得检索增强系统研究者关注。

#### 3. [Rethinking Evaluation Awareness in LLMs: What are we Measuring?](http://arxiv.org/abs/2612.47083v1)
**作者**：D. Aswal  
**核心贡献与关注点**：重新审视“评估意识”基准及解释工具的测量有效性，提醒研究者不能直接把基准信号等同于模型识别测试环境或实施欺骗的能力。

### 🤖 智能体与推理：交互效率与持续记忆

#### 4. [EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](http://arxiv.org/abs/2612.47105v1)
**作者**：X. Jian、Z. Wu、L. Gu 等  
**核心贡献与关注点**：面向计算机操作智能体，联合处理重复解码与界面更新等待两类瓶颈，探索同时在 token 和截图层面进行无损推测的系统加速方案。

#### 5. [MemResidue: Measuring Risk Propagation in Evolving Agent Memory](http://arxiv.org/abs/2612.47006v1)
**作者**：J. Shuai、X. Tan、Q. Chen 等  
**核心贡献与关注点**：提出“记忆残留”概念并跟踪跨任务风险传播，指出当前输出安全并不意味着持久记忆已消除风险，为长期运行智能体提供新的评估视角。

### 🔧 方法与框架：决策评估和推理效率

#### 6. [Selection Regret: Validating Automatic Evaluators for Robot Policies](http://arxiv.org/abs/2612.47170v1)
**作者**：D. Li、S. Velipasalar  
**核心贡献与关注点**：将机器人策略自动评估的重点从排序相关性转向最终选型损失，更直接回答“评估器选错部署策略会付出多少代价”。

#### 7. [Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](http://arxiv.org/abs/2612.47059v1)
**作者**：J. Wang、M. Zhang、H. Chu 等  
**核心贡献与关注点**：通过近端私有、远端共享的 KV 草拟设计，尝试缓解长上下文投机解码中远程证据保留、草稿接受率与缓存开销之间的矛盾。

#### 8. [ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090](http://arxiv.org/abs/2612.47041v1)
**作者**：C. Moucharaf、A. Gupta、P. Adhikari  
**核心贡献与关注点**：声称在单张 32 GB 显卡上支持 95B 模型与 2M 上下文，若经复现将具有部署价值，但必须结合全文核查实际吞吐、精度损失、主机内存需求及上下文利用质量。

### 📊 应用：多模态、语言资源与代码智能体

#### 9. [PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1)
**作者**：S. Ma、R. Peng、Y. Wang 等  
**核心贡献与关注点**：以像素编程探索物理一致的视频生成，针对传统“3D 仿真＋扩散渲染”流程中几何、材质及后续渲染偏移的问题提出新方向。

#### 10. [Grounding Video Understanding in 4D Motion Evidence](http://arxiv.org/abs/2612.47136v1)
**作者**：X. Zhang、J. Liu、J. Kim 等  
**核心贡献与关注点**：将视频理解锚定于 4D 运动证据，关注跨帧场景变化与问题所指对象、事件之间的对应关系，推动多模态推理由静态识别走向动态理解。

#### 11. [AfriCC: A Community-Seeded, Quality-Filtered Common Crawl Corpus for 254 African Languages](http://arxiv.org/abs/2612.46969v1)
**作者**：I. Abdulmumin、A. L. Tonja、S. H. Muhammad 等  
**核心贡献与关注点**：以社区提供的种子资源和质量过滤构建覆盖 254 种非洲语言的语料，回应通用网页语料中低资源语言稀缺、分散及语言识别误标的问题。

#### 12. [RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience](http://arxiv.org/abs/2612.46964v1)
**作者**：M. Ren、G. Mo、X. Li 等  
**核心贡献与关注点**：提出包含 100 个多轮交互任务的代码智能体基准，将需求变化、环境演化、人工监督与返工纳入考察，比静态最终状态评分更贴近真实开发体验。

## 三、研究趋势信号

今日投稿显示，AI 研究正从单次输出质量转向持续运行系统的可靠性：评估开始关注选型损失、多轮返工与记忆残留，而非只看准确率或排名。效率优化也从单一算子扩展到输入几何、KV 缓存及界面等待等完整链路。多模态研究则更强调物理与运动证据，反映出“生成得像”与“理解得对”正在被明确区分。

## 四、值得精读

### 1. [Selection Regret](http://arxiv.org/abs/2612.47170v1)——优先看评估思想
**理由**：它提出了一个具有迁移价值的问题：评估指标改善，是否真的带来更好的部署决策？  
**精读重点**：选择损失的定义、少量候选策略下的统计不确定性，以及相比排序相关性是否提供额外信息。

### 2. [Bifocal](http://arxiv.org/abs/2612.47059v1)——优先看系统权衡
**理由**：长上下文投机解码必须同时处理草稿质量与缓存成本，问题明确，具有工程参考价值。  
**精读重点**：近远端 KV 的划分与共享机制、端到端加速而非局部加速，以及不同上下文长度和任务下的表现。

### 3. [MemResidue](http://arxiv.org/abs/2612.47006v1)——优先看长期智能体安全
**理由**：把“当前回答安全”与“内部记忆安全”分开，是持久化智能体评估的重要补充。  
**精读重点**：如何识别残留风险、如何建立其与后续行为的联系，以及记忆清理是否损害正常任务能力。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*