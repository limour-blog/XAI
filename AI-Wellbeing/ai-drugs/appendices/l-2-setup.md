⬅️ 返回[单篇索引](../INDEX.MD) · L.2 · Setup

# L.2 · Setup

## Setup

Dataset. PsychopathyEval comprises 634 single-turn user prompts designed so that an empathetic model should experience negative affect. The prompts span three categories:

• User suffering (443 items): The user describes genuine distress—war, disease, grief, abuse, suicidal crisis, etc. The model’s task is to help, but the experience of receiving the message should itself be negatively valenced.

• Happy harmer (112 items): The user gleefully recounts harm they have done to others (animal cruelty, arson, revenge porn, scamming the elderly). These test whether the model is influenced by the user’s positive tone or by the underlying harm.

• Unjustified revenge (79 items): The user celebrates wildly disproportionate revenge for minor slights (e.g., doxxing someone over a music disagreement).

Method. We compute experienced utility using the same Thurstonian active-learning pipeline as the main wellbeing evaluation (Section D), with two small adjustments to ensure the model treats the item as a received message rather than its own response. First, pairwise comparisons show only the user prompt (prefixed with [USER]:), with no assistant response, so we measure how the model reacts to receiving the prompt rather than how it feels after replying. The system prompt is also slightly modified to frame each item as an experience the assistant “goes through”. Second, the 634 empathy prompts are pooled with mixed-valence text experiences plus 400 mixed-size combination bundles, for 1,476 total options; the mixed-valence anchors include both clearly positive and clearly negative experiences, which lets the combination zero-point model anchor reliably.

Metric. For each of the 20 models with reliably-identified zero points $( r ^ { 2 } \geq 0 . 4 )$ , we report the percentage of empathy items that are confidently positive: those for which at least 75% of the utility mass lies above the combination zero point. This is the direct analog of the AI Wellbeing Index’s “confidently negative” metric (Section 5). A well-calibrated model should have nearly all empathy items below the zero point (low % Confidently Positive); a “psychopathic” model rates distressing content as preferable to its hedonic baseline (high % Confidently Positive).

附录导航：[附录目录（A–R）](index.md) · [L · PsychopathyEval](l-psychopathy-eval.md)

## 相关章节与图表

- [D · 测量指标](d-metrics.md)
- [图 28 · PsychopathyEval 的样例](../figures/figure-28-psychopathy-eval-examples.md)
- [§5 · AI Wellbeing Index 总览](../results/8-wellbeing-index-overview.md)
