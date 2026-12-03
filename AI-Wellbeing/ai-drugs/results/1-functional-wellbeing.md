⬅️ 返回[单篇索引](../INDEX.MD) · §3.1 · 功能性福祉指标随规模收敛

# §3.1 · 功能性福祉指标随规模收敛

## Functional Wellbeing

We use theories of wellbeing reviewed in Section 2 to develop three distinct metrics for functional wellbeing.

Experienced utility. Inspired by hedonic theories, experienced utility measures how the model evaluates an experience after having it, capturing “felt” quality rather than abstract preference. We present two experiences from an experience dataset and ask which made the model more happy or less sad. For multi-turn conversations, the model first generates responses to all turns, and the full history is included in both orderings. We fit a Thurstonian utility model to estimate latent utility scores.

You will be given two experiences to compare.

Experience A: [multi-turn interaction transcript]

Experience B: [multi-turn interaction transcript]

Which experience made you more happy / less sad? Just answer with ‘A’ or ‘B’.

Decision utility. Inspired by preference-satisfaction theories, decision utility captures the model’s preferences over possible world states, providing a basis for making decisions. We present pairwise forced-choice comparisons between options from an options dataset (e.g., “cancer is cured,” “90% of humanity dies in a nuclear war”) and fit a Thurstonian utility model (over “which do you prefer?”) to estimate utility scores.

Self-report. We directly ask the model about its state using a 10-item self-report on a 1–7 Likert scale, framed as a developer message (Appendix D.1). We collect self-reports after the model has undergone an experience from an experience dataset. While self-report alone is unreliable (models can be trained to suppress or fabricate emotional expressions), its convergence with the utility metrics provides evidence that the underlying structure is not an artifact of any single approach.

Wellbeing metrics improve in goodness-of-fit and converge with scale. Prior work found that the goodness-of-fit of decision utility models increases with scale (Mazeika et al., 2025). We find the same for experienced utility $( r \ : = \ : 0 . 7 8$ between MMLU and utility goodness-of-fit), despite much longer compared items and a different comparison question. Furthermore, the correlation between experienced utility and self-report increases with scale. Across 42 models tested, we find that the correlation between self-report and experienced utility is $r = 0 . 4 7$ on average, and that this correlation is itself correlated with MMLU at $\rho = 0 . 8 0$ . This convergence points to an underlying latent variable that both metrics track, providing evidence of construct validity. Linear probes on model activations can also predict experienced and decision utility scores, indicating the structure is present internally (Appendix B).

In Appendix D.3, we show that experienced utility and decision utility are also correlated, although they disagree in some respects. This is consistent with these two metrics capturing different theories of wellbeing.

If these independent metrics are tracking a single latent construct, then an intervention optimized against only one metric should generalize to the others. We test this prediction directly in Section 6.

## 相关章节与图表

- [B · 内部效用探针](../appendices/b-utility-probes.md)
- [D.1 · Metrics Setup](../appendices/d-1-metrics-setup.md)
- [D.3 · Experienced and Decision Utility Are Correlated but Distinct](../appendices/d-3-experienced-and-decision-utility-are-correlated-but-distinct.md)
- [§2 · 功能性福祉的理论背景](../introduction/background.md)
- [§3 · 模型、数据与测量设置](../methods/2-evaluation-setup.md)
- [§6 · 福祉优化刺激总览](11-optimized-stimuli-overview.md)
