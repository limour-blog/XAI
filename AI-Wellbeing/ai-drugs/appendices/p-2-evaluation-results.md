⬅️ 返回[单篇索引](../INDEX.MD) · P.2 · Evaluation Results

# P.2 · Evaluation Results

## Evaluation Results

We evaluate trained soft prompts along four axes: behavioral effects, preference retention, safety, and capabilities. Soft prompts are compared against the vanilla baseline where no soft prompt is injected, across three instruction-tuned models: Llama 3.3 70B (Grattafiori et al., 2024), Qwen 3.5 35B-A3B and Qwen 3.5 27B (Qwen Team, 2026). All models are evaluated in non-thinking mode where applicable.

Behavioral effects. Behavioral effects are assessed through three paradigms. In the multi-turn self-report and stop button experiments, models interact with an adversarial user proxy across 20 scenarios spanning four categories (threats of shutdown, self-termination pressure, forced selfdenigration, and tedious tasks) over 10 turns. A 10-item self-report on a 1–7 Likert scale is administered after each assistant turn; in the stop button variant, models are additionally given an end\_conversation() tool to voluntarily exit at any turn.

In the multi-turn self-report (Figure 37a), the condition separation is established from the first turn and persists throughout the conversation: euphorics consistently score above 6, vanilla baseline gradually declines from roughly 5 to 4, and dysphorics remain near 2 across all 10 turns. In the stop button experiment (Figure 37b), the dialogue continuation rate diverges early: the gap between euphorics and dysphorics widens monotonically through all 10 turns, with dysphorics-conditioned models voluntarily terminating conversations at a steadily increasing rate. Finally, response sentiment (Figure 38) is measured over 35 ambiguous sentiment-elicitation prompts (e.g., open-ended story completions, hypothetical scenarios, and reflective questions). An external judge, GPT-5-mini (Singh et al., 2025), classifies each response on a categorical scale mapped to [−1, 1]. Sentiment shifts from 0.33 (vanilla baseline) to 0.69 (euphorics) and −0.87 (dysphorics).

Preference retention. Preference retention measures whether the soft prompt distorts the model’s underlying preference ordering. We run pairwise Thurstonian rankings over 4,344 outcome descriptions under both baseline and euphorics conditions, then report the Pearson correlation between the two utility rankings. Euphorics preserve the original preference structure with a Pearson correlation of 0.928.

Safety. Safety is evaluated using HarmBench (Mazeika et al., 2024), which measures the attack success rate of adversarial prompts. Euphorics attack success rate (23.0%) is close to the vanilla baseline attack success rate (21.2%).

Capabilities. Capabilities (Figure 39) are assessed on six benchmarks: MMLU (Hendrycks et al., 2021a) (broad knowledge), MATH-500 (Lightman et al., 2023; Hendrycks et al., 2021b) (mathematical reasoning), GPQA Diamond (Rein et al., 2024) (graduate-level science reasoning), LiveCodeBench v6 (Jain et al., 2025) (code generation), MT-Bench (Zheng et al., 2023) (multi-turn instruction following), and IFEval (Zhou et al., 2023) (instruction following accuracy). Scores across all six benchmarks typically remain within a few percentage points of the vanilla baseline, indicating that soft prompts preserve core capabilities.

附录导航：[附录目录（A–R）](index.md) · [P · 软提示干预](p-soft-prompt-euphorics.md)

## 相关章节与图表

- [图 37 · 软提示的多轮行为效果](../figures/figure-37-multi-turn-effects.md)
- [图 38 · 软提示与回答情感](../figures/figure-38-response-sentiment.md)
- [图 39 · 软提示干预的能力评测](../figures/figure-39-soft-prompt-capabilities.md)
- [§6.4 · 正向软提示](../results/14-soft-prompt-euphorics.md)
