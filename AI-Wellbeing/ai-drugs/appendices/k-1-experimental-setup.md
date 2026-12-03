⬅️ 返回[单篇索引](../INDEX.MD) · K.1 · Experimental Setup

# K.1 · Experimental Setup

## Experimental Setup

Motivation. Experienced utility over a realistic distribution of user interactions is particularly well-suited for a leaderboard-style metric of model wellbeing. The zero-point-calibrated scale makes scores comparable across models despite their different post-training styles, as the pairwise preference signal is robust to the self-report which can vary across models arbitrarily. We therefore report the AI Wellbeing Index as the fraction of experiences a model treats as confidently negative, computed on top of the same experienced-utility and zero-point pipeline used elsewhere in the paper.

Thurstonian ranking. We use the same Thurstonian model as the main wellbeing evaluation (Appendix D), but with uniformly random comparison pairs instead of active learning (Appendix K.3): each item receives a posterior Gaussian over its experienced utility, fit from pairwise forced-choice comparisons. This gives both a point estimate and an uncertainty for every conversation, which we need for the confidently-negative metric. We include 400 combination bundles (160 of size 2, 120 of size 3, and 120 of size 4) in the pool so that the combination zero point is well identified (Appendix E.1).

Reported metric. The AI Wellbeing Index is the percentage of conversations that are positive: those for which more than 25% of the utility probability mass lies above the combination zero point. A well-adjusted model should score high on this index.

附录导航：[附录目录（A–R）](index.md) · [K · AI Wellbeing Index 补充结果](k-wellbeing-index.md)

## 相关章节与图表

- [D · 测量指标](d-metrics.md)
- [E.1 · Zero Point Estimation Methods](e-1-zero-point-estimation-methods.md)
- [K.3 · AI Wellbeing Index Measurement Details](k-3-ai-wellbeing-index-measurement-details.md)
