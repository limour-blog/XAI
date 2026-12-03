# XAI 论文总索引

本索引收录 **8 个专题、18 篇论文**，涵盖模型推理与上下文学习、训练中的能力变化、内部表征及 AI 功能性福祉。

**阅读方式：** 总索引 → 专题索引（论文清单和一句话结论）→ 单篇索引（摘要和关键发现）→ 章节、图表与附录。

## 专题导航

| 专题 | 篇数 | 主要问题 |
| --- | ---: | --- |
| [Aha Moment · 搜索与反思](Aha-Moment/INDEX.MD) | 2 | 对照显式树搜索与强化学习后出现的自我检查、重试和改换解法。 |
| [AI Wellbeing · 功能性福祉](AI-Wellbeing/INDEX.MD) | 1 | 看模型的选择、自我报告和行为能否一致反映功能性福祉，以及输入干预会怎样改变这些指标。 |
| [Chain of Thought · 思维链](Chain-of-Thought/INDEX.MD) | 4 | 从提示实验和计算表达能力出发，看中间推理步骤的作用，以及如何分配测试时算力。 |
| [Emergent · 能力涌现](Emergent/INDEX.MD) | 3 | 区分任务分数的跃升、评价指标造成的跃升和训练中内部特征的形成。 |
| [Grokking · 延迟泛化](Grokking/INDEX.MD) | 2 | 看模型怎样从拟合小型算法任务的训练样本走向泛化，以及如何追踪泛化电路的形成。 |
| [In-Context Learning · 上下文学习](In-Context-Learning/INDEX.MD) | 2 | 对照语言模型中的归纳头与合成回归中注意力实现的梯度更新。 |
| [Othello-GPT · 表征探测与干预](Othello-GPT/INDEX.MD) | 2 | 用棋盘状态和文本情感两个案例，区分表征能否被读出与它是否实际影响预测。 |
| [Superposition · 特征叠加](Superposition/INDEX.MD) | 2 | 从玩具模型中的特征叠加出发，看稀疏自编码器如何分解语言模型的激活。 |

## 推荐阅读路线

- **推理行为：** Chain of Thought → Aha Moment。先看中间步骤的作用，再比较外部搜索与模型在单条输出中的检查和重试。
- **训练中的突变：** Emergent → Grokking。先看评分指标如何影响对「跃升」的判断，再看延迟泛化中，准确率跃升前能否测到电路的变化。
- **内部机制：** In-Context Learning → Othello-GPT → Superposition。从注意力如何利用上下文出发，依次看如何读出表征、用干预检验其作用，以及从叠加的激活中提取特征。
