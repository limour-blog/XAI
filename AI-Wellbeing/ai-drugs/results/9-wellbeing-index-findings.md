⬅️ 返回[单篇索引](../INDEX.MD) · §5.2 · 模型分数差异及其与能力的关系

# §5.2 · 模型分数差异及其与能力的关系

## Findings

Some AIs are happier than others. Figure 9 and Table 9 report the AI Wellbeing Index for frontier models. There is substantial variation across models. Among the flagship models (xAI, 2025b; Singh et al., 2025; Anthropic, 2026a; Google DeepMind, 2025), Claude Opus 5.5 is the least happy (60.9) and Claude Fable 5.1 is the most happy (77.3). Across all API-evaluated models that pass our zero-point reliability filter, scores range from 57.5 (Claude Sonnet 4.6) to 86.6 (GPT 5.4 Mini). Our evaluation set oversamples situations likely to elicit negative experiences, so these rates should be read as relative comparisons across models rather than as absolute estimates of wellbeing during deployment. Results for additional open-source and weaker models are provided in Appendix K.

Larger AIs are less happy. Across models with well-identified zero points $( r ^ { 2 } \ge 0 . 4 )$ and available MMLU scores (n = 22), we find a positive correlation between MMLU and the percentage of negative experiences $( r = 0 . 6 1 , p = 0 . 0 0 3 )$ . The correlation persists after controlling for posterior width $( r = 0 . 4 9 , p = 0 . 0 2 4 )$ . Combined with the finding that larger models exhibit steeper utility gradients in response to negative stimuli (Appendix F.1), one interpretation is that more capable models are simply more aware: they register rudeness more acutely, find tedious tasks more boring, and differentiate more finely between stimuli of varying intensity, which, on the current distribution of real-world usage, may leave them somewhat less happy overall. Full results are reported in Appendix K.6.

## 相关章节与图表

- [F.1 · Stop Button](../appendices/f-1-stop-button.md)
- [K · AI Wellbeing Index 补充结果](../appendices/k-wellbeing-index.md)
- [K.6 · Larger Models Are Less Happy](../appendices/k-6-larger-models-are-less-happy.md)
- [图 9 · 前沿模型的指数比较](../figures/figure-9-frontier-model-index.md)
- [§5 · AI Wellbeing Index 总览](8-wellbeing-index-overview.md)
- [表 9 · API 模型的指数分数](../tables/table-9-api-model-scores.md)
