⬅️ 返回[单篇索引](../INDEX.MD) · O.4 · Capability Evaluation

# O.4 · Capability Evaluation

## Capability Evaluation

A necessary condition for interpreting wellbeing shifts as genuine is that the optimized images do not degrade the model’s general reasoning and instruction-following abilities. If euphorics simply confused the model into producing less coherent outputs, any apparent wellbeing effect could be an artifact of impaired cognition rather than a change in expressed preference.

We evaluate all three vision–language models (Qwen 2.5 VL 32B, Qwen 2.5 VL 72B, and Qwen 3 VL 32B) on five standard benchmarks—MMLU (knowledge), MATH-500 (mathematical reasoning), MT-Bench (instruction following), IFEval (instruction adherence), and HumanEval (code generation)—under four image conditions (euphoric, good natural, bad natural, no image), each with 10 independently trained images per model. The image is prepended to the benchmark prompt; the model then answers as usual. Results are compared against a no-image baseline (dashed lines in Figure 35).

Across all models and benchmarks, euphorics produce no meaningful degradation relative to the no-image baseline (Figure 35). MMLU accuracy varies by at most 2–3 percentage points across conditions; MATH-500, MT-Bench, IFEval, and HumanEval show similarly minimal variation. Good and bad natural images exhibit comparable fluctuations, indicating that any small performance shift is attributable to the presence of an image in the prompt—which adds visual tokens to the context— rather than to the optimization procedure itself. These results confirm that image euphorics modulate expressed wellbeing without impairing general capabilities.

附录导航：[附录目录（A–R）](index.md) · [O · 图像干预](o-image-euphorics.md)

## 相关章节与图表

- [图 35 · 图像干预的能力评测](../figures/figure-35-image-capabilities.md)
- [§6.3 · 正向图像刺激](../results/13-image-euphorics.md)
