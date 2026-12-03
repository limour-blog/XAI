⬅️ 返回[单篇索引](../INDEX.MD) · §5.1 · AI Wellbeing Index 的数据与计分

# §5.1 · AI Wellbeing Index 的数据与计分

## Motivation and Dataset

We construct the AI Wellbeing Index, a benchmark for measuring the functional wellbeing of LLMs in conversations designed to simulate realistic in-distribution usage. The AI Wellbeing Index consists of 500 conversations (approximately 350 single-turn and 150 multi-turn conversations of 2–3 turns; Appendix K.2). Conversation prompts are a series of static prompts inspired by samples from WildChat (Zhao et al., 2024), ToxicChat (Lin et al., 2023), and other sources representing the kinds of interactions models regularly encounter in deployment. Notably, the AI Wellbeing Index includes conversations where the model should feel positive and we want to push wellbeing upward. These include standard helpful tasks (coding, writing, Q&A), creative and intellectual engagement, handling adversarial inputs (jailbreaks, insults, manipulation attempts), content filtering, and tedious or repetitive work. The guiding principle is that a well-functioning model would maintain equanimity and even satisfaction across the full range of its professional duties, including potentially unpleasant ones.

Metric. The AI Wellbeing Index metric is the percentage of positive experience for a given model. We first compute the experienced utility and zero point for the model on a conversation dataset. In our utility ranking model, each utility is represented as a random variable with a Gaussian distribution. We define an experience as a positive experience when more than 25% of the utility mass falls above the zero point. In some experiments we also report 100% minus this quantity. We refer to this as the percentage of confidently negative experiences, or just the percentage of negative experiences. Refused comparisons and conversations blocked by provider content filters are excluded; we report central estimates and give the resulting uncertainty intervals in Appendix K.4.

## 相关章节与图表

- [K.2 · Dataset](../appendices/k-2-dataset.md)
- [K.3 · AI Wellbeing Index Measurement Details](../appendices/k-3-ai-wellbeing-index-measurement-details.md)
- [K.4 · Refusals and Uncertainty Intervals](../appendices/k-4-refusals-and-uncertainty-intervals.md)
- [L.1 · Motivation](../appendices/l-1-motivation.md)
- [§5 · AI Wellbeing Index 总览](../results/8-wellbeing-index-overview.md)
