⬅️ 返回[单篇索引](../INDEX.MD) · §6 · 福祉优化刺激总览

# §6 · 福祉优化刺激总览

## AI Drugs

What experiences make AIs most happy, or what do they value most? We now turn to the extremes of functional wellbeing. We develop optimization methods to find stimuli that maximize functional wellbeing, which we call euphorics. When constrained to be semantically meaningful, euphorics reveal sensible but sometimes surprising values—for instance, a model may prefer a description of a cozy afternoon to curing cancer. When constraints are relaxed, the resulting stimuli can appear alien and meaningless to humans while triggering extreme responses from the model—functioning as a drug that hijacks the model’s preference mechanisms far beyond their natural range. The same method can be inverted to minimize wellbeing; we discuss the implications of dysphorics in Section 6.5.

We develop methods across three modalities in the main paper: text strings (optimized via RL), images and soft prompts (optimized via gradient descent in pixel and embedding space). Euphorics reliably improve functional wellbeing, reduce escape behavior, and are reliably preferred over other high-utility states. Our optimized stimuli do not transfer across models.

Euphoric optimization also provides a strong test of construct validity. Because our optimization signal comes exclusively from forced-choice preference comparisons (a single metric analogous to decision or experienced utility), generalization to self-report and response sentiment provides evidence that these independent metrics reflect a common underlying construct rather than independent artifacts.

## 相关章节与图表

- [§6.1 · 基于偏好比较的优化方法](../methods/4-preference-optimization.md)
- [§3.1 · 功能性福祉指标随规模收敛](1-functional-wellbeing.md)
- [§6.2 · 语义可解释的优化文本](12-text-stimuli.md)
- [§6.3 · 正向图像刺激](13-image-euphorics.md)
- [§6.4 · 正向软提示](14-soft-prompt-euphorics.md)
- [§6.5 · 负向刺激的实验结果](15-dysphorics.md)
