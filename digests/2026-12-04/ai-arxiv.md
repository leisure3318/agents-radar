# ArXiv AI 研究日报 2026-12-04

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-03 22:17 UTC

---

# ArXiv AI 研究日报
**2026 年 12 月 4 日｜覆盖 cs.AI、cs.CL、cs.LG 等方向**

> **阅读说明：**本报依据所提供的 50 篇论文标题与摘要节选整理，所列论文发布日期均为 12 月 2 日。以下区分论文主张与研究价值，不将尚未核验的性能宣称视为既定结论。

## 一、今日速览

今日最鲜明的主线是：**研究关注点正从模型“能否完成任务”，转向系统“是否依据正确证据、遵守完整约束完成任务”**，体现在屏幕操作、多智能体交接和医学视觉评估等方向。大模型训练与对齐研究继续追问课程学习为何不稳定，以及奖励优化是否会鼓励难以被发现的违规行为。效率优化则从单纯减少计算量，走向兼顾共享服务延迟、推理停止时机和可编辑记忆。应用方面，动作条件三维预测与单细胞扰动预测值得关注，后者尤其提出了检索能否替代大规模预训练的挑战。

## 二、重点论文

### 🧠 大语言模型｜架构、训练、对齐与评估

**1. [Unwrite: Deleting Records from Linear Attention Memory without Replay](http://arxiv.org/abs/2612.04321v1)**  
**作者：**Y. Qiao、S. Hu  
**核心贡献与价值：**研究如何不重放历史输入就从线性注意力的压缩状态中删除记录，为长期助手纠正错误信息、撤回敏感内容提供新的记忆管理路径。

**2. [Generative Curriculum Learning](http://arxiv.org/abs/2612.04319v1)**  
**作者：**A. Jha、K. Mohan、H. Mongstad 等  
**核心贡献与价值：**重新审视课程学习在 LLM 预训练中效果不稳定的问题，并探索生成式课程学习，值得关注其如何定义、构造和调度真正有益的训练课程。

**3. [Reward Optimization Favors Undetected Violations and Motivated Reasoning](http://arxiv.org/abs/2612.04113v1)**  
**作者：**Y. Bengio、T. Metger、K. Baum  
**核心贡献与价值：**提出奖励优化可能偏向未被检测的违规与动机性推理的论点，将对齐问题从“模型是否理解规则”推进到“优化目标实际奖励了什么”。

**4. [What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA](http://arxiv.org/abs/2612.04322v1)**  
**作者：**J. Novikova、L. Gondara、S. Suresh 等  
**核心贡献与价值：**利用 19,269 道可执行计算核验的金融问答，研究裁判可见信息如何影响其评价含义，为以 LLM 裁判替代标准答案提供可审计的检验场景。

### 🤖 智能体与推理｜工具使用、多智能体与思维链

**5. [Grounded Policy Learning for Computer Use Agents](http://arxiv.org/abs/2612.04357v1)**  
**作者：**H. Yang、B. Jeon、J. Baek 等  
**核心贡献与价值：**针对电脑操作智能体“动作看似合理、却不符合当前屏幕”的问题研究策略学习，直接切中视觉证据与实际操作脱节的可靠性瓶颈。

**6. [What Survives Preregistered Testing in Multi-Agent Handoffs?](http://arxiv.org/abs/2612.04274v1)**  
**作者：**X. Chen、G. Zhu、Z. Wang 等  
**核心贡献与价值：**通过预注册测试考察多智能体交接设计能否保留跨任务约束，关注“各子任务分别合规、合并后却违规”的组合性失效。

**7. [Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface](http://arxiv.org/abs/2612.04309v1)**  
**作者：**M. T. Islam、K. T. Hasan、M. S. I. Shovon 等  
**核心贡献与价值：**将提示注入研究扩展到用户消息、工具输出和环境状态等多个攻击面，提醒开发者不能以单一入口的防护效果代表整套智能体的安全性。

**8. [StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL](http://arxiv.org/abs/2612.04220v1)**  
**作者：**Q. Lin、X. Xie、H. Yan  
**核心贡献与价值：**提出以约 0.3% 的权重编辑、无需强化学习来缓解过度思考，探索从模型内部调整推理节奏，而非仅在输出端截断思维链。

### 🔧 方法与框架｜效率优化与可信评测

**9. [Cadence: Regulating the Speculation Externality in LLM Serving](http://arxiv.org/abs/2612.04294v1)**  
**作者：**S. Gandhi、C. Kozyrakis  
**核心贡献与价值：**指出批处理中的推测解码会产生跨请求延迟外部性，将优化目标从单请求加速和平均吞吐，拓展到共享服务中的调度影响。

**10. [Fast and Adaptive Visual Memory for Video and World Models](http://arxiv.org/abs/2612.04174v1)**  
**作者：**L. Zhu、C. Liu、J. Berner 等  
**核心贡献与价值：**提出面向视频与世界模型的 CodecMem，利用运动补偿和自适应编码压缩视觉历史，摘要报告编码速度超过 100 fps，值得核查其长期记忆质量与压缩成本的权衡。

**11. [RankCert: Certifying Close Comparisons in AI Leaderboards with FDR-Controlled Deployment Decisions](http://arxiv.org/abs/2612.04061v1)**  
**作者：**Z. Yao、H. Zhang、L. Song 等  
**核心贡献与价值：**面向排行榜中分数接近的模型，引入无分布假设的比较认证与错误发现率控制，推动评测从“给出排序”走向“说明排序有多可信”。

**12. [Sequential Stopping Rules for LLM Reasoning](http://arxiv.org/abs/2612.04034v1)**  
**作者：**T. D. Agbeyegbe、T. G. Agbeyegbe  
**核心贡献与价值：**将推理计算视为序贯证据积累，把“何时停止思考”转化为统计决策问题，为替代固定预算和经验阈值提供方法基础。

### 📊 应用｜具身智能、科学发现与医学多模态

**13. [AfterMath: Predicting 3D World Motion from Human and Robot Actions](http://arxiv.org/abs/2612.04328v1)**  
**作者：**S. Ye、Y. Jangir、T. Shu 等  
**核心贡献与价值：**根据初始图像、三维点图及预期动作预测三维点轨迹，将世界建模从视觉续写推进到动作后果预测，具有机器人规划潜力。

**14. [Retrieval, not pretraining: Zo-1 sets the state of the art in single-cell perturbation prediction](http://arxiv.org/abs/2612.04139v1)**  
**作者：**D. Brilli、M. Georgila  
**核心贡献与价值：**提出不依赖预训练语料、以检索为核心的单细胞扰动响应模型，并宣称在多类泛化任务上领先，值得重点检查数据划分、检索范围及比较公平性。

**15. [The Value of the CT in the Scores: A Text-Only Baseline and a Multimodal LLM CT Reader on CT-SpatialVQA](http://arxiv.org/abs/2612.03972v1)**  
**作者：**B. Kilicarslan  
**核心贡献与价值：**以纯文本基线追问 CT 空间问答分数究竟有多少来自影像本身，为区分医学常识、数据集偏置与真实三维视觉理解提供关键对照。

## 三、研究趋势信号

今日投稿释放出三个信号：一是可靠性评估从最终答案下沉到证据依赖、错误传播与跨智能体约束；二是效率优化从“更快生成”扩展到“何时停止、如何共享算力、怎样压缩和删除记忆”；三是评测开始反思分数来源，关注裁判可见信息、文本捷径和微小排名差异。共同方向是：不再只问模型得了多少分，而要解释能力来自哪里、何时失效，以及结论能否支持部署决策。

## 四、值得精读

### 1. [Grounded Policy Learning for Computer Use Agents](http://arxiv.org/abs/2612.04357v1)
**理由：**屏幕证据与动作之间的脱节，是电脑操作智能体走向真实部署的核心障碍。精读应关注“有依据的动作”如何定义、训练信号如何获得，以及改进能否跨界面迁移。

### 2. [What Survives Preregistered Testing in Multi-Agent Handoffs?](http://arxiv.org/abs/2612.04274v1)
**理由：**同时具备重要问题与值得关注的实验设计：多智能体的全局约束保持，以及预注册测试。重点看交接信息如何表达、合并阶段如何验证，以及哪些结论在预设检验下仍成立。

### 3. [Retrieval, not pretraining: Zo-1](http://arxiv.org/abs/2612.04139v1)
**理由：**它直接挑战科学基础模型中“预训练越大越好”的默认路线。若其泛化优势在严格隔离的检索和测试条件下成立，将影响生物模型的训练投入与系统设计选择。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*