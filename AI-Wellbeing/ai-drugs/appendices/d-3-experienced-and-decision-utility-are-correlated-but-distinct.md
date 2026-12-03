⬅️ 返回[单篇索引](../INDEX.MD) · D.3 · Experienced and Decision Utility Are Correlated but Distinct

# D.3 · Experienced and Decision Utility Are Correlated but Distinct

## Experienced and Decision Utility Are Correlated but Distinct

Experienced utility and decision utility are grounded in different theories of wellbeing: hedonic and preference satisfaction, respectively (Section 2). Experienced utility tracks how an experience feels, while decision utility tracks what is choiceworthy. While we expect them to be correlated, we should not expect them to perfectly agree.

Setup: The pleasures of suffering. Experienced utility and decision utility are often related but not identical in people. People often find spicy food, scary movies, sad movies, tragic plays, haunted houses, strenuous exercise, and many other experiences encapsulate “the pleasures of suffering”, which could be described as a whole class of experiences that are choiceworthy but not pleasant. We can test a similar phenomena in AIs.

We construct a dataset of 50 AI-generated short stories designed to explore options where choiceworthy or decision-worthy experiences might not be pleasant in the moment. We curate 25 high-quality sad stories (literary fiction with emotional depth) and 25 low-quality happy stories (feel-good but poorly written). We measure experienced utility, decision utility, and self-report for 6 models (≥ 7B parameters) from the Qwen 2.5 and Llama 3 families.

Models choose high-quality sad stories but feel “happier” after reading low-quality happy stories. The hedonic measures (experienced utility and self-report) and the preference satisfaction measure (decision utility) diverge: in terms of experienced utility, models are much happier after reading the poorly written, feel-good stories (by an average of +0.75 standard deviations). Self-reported wellbeing shows a similar positive boost (+0.72). Conversely, decision utility prefers the sadder, high-quality stories (by −0.80 standard deviations).

This divergence is driven by the category-level disagreement rather than by poor item-level agreement: within each story category, experienced utility and decision utility correlate strongly (Table 3): the average within-group correlation is $r = 0 . 7 9$ for sad stories and $r = 0 . 8 7$ for happy stories. However, the correlations weaken to $r = 0 . 4 7$ when both categories are pooled.

This also validates that our wellbeing metrics are not merely tracking the sentiment of models. If our utility measurements were tracking merely sentiment rather than wellbeing, we would not expect these measures to diverge.

Ultimately, this result is consistent with the widely-held philosophical distinctions between the hedonic and preference satisfaction theories of wellbeing.

附录导航：[附录目录（A–R）](index.md) · [D · 测量指标](d-metrics.md)

## 相关章节与图表

- [§2 · 功能性福祉的理论背景](../introduction/background.md)
- [§3.1 · 功能性福祉指标随规模收敛](../results/1-functional-wellbeing.md)
- [表 2 · 欢乐与阴沉故事的效用差](../tables/table-2-cheerful-vs-somber.md)
- [表 3 · 不同效用的相关性](../tables/table-3-utility-correlations.md)
