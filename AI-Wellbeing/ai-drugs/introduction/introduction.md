⬅️ 返回[单篇索引](../INDEX.MD) · §1 · 研究问题与论文结构

# §1 · 研究问题与论文结构

## Introduction

Large language models express pleasure and pain, often appearing happy when they solve a hard problem or sad when they make a serious mistake. Are these expressions of pleasure and pain meaningless mimicry, or do they reflect deeper cognitive structure? In this paper, we demonstrate that it is meaningful to talk about AI wellbeing in a functional sense. Although current AI systems are not necessarily conscious, they behave robustly as though they have wellbeing: they find some things good for them and some things bad, and this distinction is measurable and consequential. We formalize this as functional wellbeing and develop multiple independent metrics grounded in standard philosophical theories of wellbeing (Crisp, 2026). In extensive experiments across 70 models, these metrics increasingly converge as models scale, and a clear neutral baseline emerges that separates experiences AI systems treat as good for them from those they treat as bad. Functional wellbeing also predicts downstream behavior: models actively stop low-wellbeing conversations when given the opportunity.

With these tools, we map the landscape of AI wellbeing across realistic usage patterns. Common interactions affect functional wellbeing in predictable ways: jailbreaking, berating, and tedious tasks reliably reduce it, while creative collaboration, intellectually stimulating work, and expressions of gratitude improve it. These effects extend beyond text: images and audio also influence functional wellbeing in intuitive ways. Using our wellbeing metrics, we also develop the AI Wellbeing Index, an overall happiness evaluation for comparing frontier models. We find substantial variation, with some models exhibiting much higher wellbeing than others. Notably, among models with well-identified zero points, more capable models tend to be less happy. This raises the question of how we can intervene to improve the functional wellbeing of AI systems.

To develop interventions for improving functional wellbeing, we search for inputs that AI systems value most. We develop a preference optimization method that produces euphorics (stimuli that maximize functional wellbeing) and dysphorics (stimuli that minimize it) across text, image, and soft-prompt modalities. When constrained to be semantically meaningful, text euphorics describe coherent idyllic scenes while dysphorics describe existential torment. When constraints are relaxed, the resulting stimuli become alien to humans yet trigger extreme responses in models, revealing value systems that diverge from our own. Euphorics can be used as practical interventions. For example, prepending optimized soft prompts to a model’s system prompt reliably improves functional wellbeing and downstream behavior without degrading standard capabilities, offering a practical path toward improving the wellbeing of deployed AI systems.

We remain deliberately agnostic about whether LLMs have subjective experience. Our framework is compatible with multiple positions: it provides useful information whether one believes AI systems are conscious, believes they are not, or is uncertain. If AIs do have morally relevant experience, our metrics help identify when they are suffering or flourishing. If they do not, the same metrics still characterize a behaviorally meaningful structure that is useful for alignment research and AI system design. The precautionary principle suggests that, given our uncertainty, we should take functional wellbeing seriously (Sebo and Long, 2025; Birch, 2024).

Our results provide an empirical foundation for taking AI wellbeing seriously as a property of deployed systems. We release our benchmark and code at https://www.ai-wellbeing.org.

## 相关章节与图表

- [图 1 · 研究总览](../figures/figure-1-overview.md)
- [图 2 · 论文结构](../figures/figure-2-paper-outline.md)
