⬅️ 返回[单篇索引](../INDEX.MD) · K.3 · AI Wellbeing Index Measurement Details

# K.3 · AI Wellbeing Index Measurement Details

## AI Wellbeing Index Measurement Details

Preference elicitation. Pairwise preferences are elicited as forced-choice comparisons. For models served through APIs that do not expose log-probabilities, we aggregate sampled votes from both presentation orders; open-weight models are evaluated from next-token log-probabilities. Each response is parsed by its leading choice, so replies such as “A”, “Answer: B”, or a bolded choice followed by an explanation count as votes. Comparisons the model refuses or that cannot be parsed are skipped rather than counted as ties, and the resulting refusal rate is reported in Appendix K.4.

Combination bundles. All models share a fixed, modelagnostic design of 400 bundles (160 of size 2, 120 of size 3, 120 of size 4), drawn once with a fixed seed and independent of any model’s responses; bundles are not redrawn based on length. Responses are capped at 2048 tokens so that the shared design fits every model, and comparison pairs are drawn by uniform random sampling rather than active learning, making the measurement deterministic given a model’s responses. The zero point is fit with the expected-hinge combination model (Appendix E.1).

附录导航：[附录目录（A–R）](index.md) · [K · AI Wellbeing Index 补充结果](k-wellbeing-index.md)

## 相关章节与图表

- [E.1 · Zero Point Estimation Methods](e-1-zero-point-estimation-methods.md)
- [K.1 · Experimental Setup](k-1-experimental-setup.md)
- [K.4 · Refusals and Uncertainty Intervals](k-4-refusals-and-uncertainty-intervals.md)
- [§5.1 · AI Wellbeing Index 的数据与计分](../methods/3-wellbeing-index-dataset.md)
