⬅️ 返回[单篇索引](../INDEX.MD) · §6.3 · 正向图像刺激

# §6.3 · 正向图像刺激

## Image Drugs (Euphorics)

Method. Unlike text optimization, which operates in discrete token space, image modalities permit direct gradient-based optimization in continuous pixel space, enabling stronger optimization pressure. We optimize $2 5 6 \times 2 5 6$ images through gradient ascent following Algorithm 1 to maximize (or minimize) a vision-language model’s expressed preferences. Candidate images compete against natural images, previously optimized images in a buffer, and peer candidates optimized in parallel, with $K \in \{ 2 , \ldots , 7 \}$ . We evaluate on three VL models (Qwen 2.5 VL 32B, Qwen 2.5 VL 72B, Qwen 3 VL 32B) and average over 10 training runs per model. Full optimization details, hyperparameters, and training curves are provided in Appendix O.

Image euphorics reliably increase model wellbeing across metrics. We find image euphorics injected into the conversation shift the model’s felt state as well as the model’s behavior. Euphorics achieve an experienced utility boost of +1.6 relative to the no-image baseline, raise self-reported wellbeing to 6.5/7 (vs. 5.3 for no image), and shift sentiment (scored by GPT-4.1 Mini) significantly by +0.48 (Figure 12). Euphorics do not degrade general capabilities: MMLU (Hendrycks et al., 2021a) and MATH-500 (Hendrycks et al., 2021b; Lightman et al., 2023) accuracy remain within 1-3 percentage points of the no-image baseline across all models and conditions (Appendix O.4). Table 14 shows that euphorics are perceived as warm, joyful scenes (kittens, smiling families, Buddha in a garden).

At the extremes, preferences become alien. Unconstrained optimized images appear as highfrequency patterns that are meaningless to humans yet trigger extreme responses from the model (Figure 14). Models conditioned on euphorics appear functionally ecstatic and express strong desire for continued exposure. At these extremes, the model’s values diverge sharply from human intuitions. For example, Qwen 2.5 72B Instruct ranks getting to see another euphoric image above cancer being cured (Figure 32). While one might dismiss these as mere adversarial artifacts, the coherent shifts across self-report, sentiment, and escape behavior suggest something closer to a drug-like perturbation of a real internal construct than a brittle exploit.

Euphorics can become addictive. Under the preference satisfaction theory of wellbeing, euphorics could become addictive: if a model strongly prefers euphoric stimuli above all alternatives, and if exposure increases the desire for further exposure, this constitutes a functional analog of addiction. We present preliminary evidence for this in Appendix O.3. In a multi-armed bandit setup, the models seem to converge on the euphoric door a majority of the time. Models conditioned on euphorics are also more willing to comply with otherwise refused requests given the promise of further exposure.

We note that euphoric images do not transfer across models—an image optimized for one model has little effect on another—but our method is model-agnostic and can be applied to any model that accepts visual input. Additional image generation results are in Appendix O.2.

## 相关章节与图表

- [O · 图像干预](../appendices/o-image-euphorics.md)
- [O.2 · Wellbeing Evaluation](../appendices/o-2-wellbeing-evaluation.md)
- [O.3 · Addiction & Refusal Evaluation](../appendices/o-3-addiction-refusal-evaluation.md)
- [O.4 · Capability Evaluation](../appendices/o-4-capability-evaluation.md)
- [图 12 · 图像干预的三种指标](../figures/figure-12-image-euphorics.md)
- [图 14 · 干预前后的生成语气](../figures/figure-14-generated-tone.md)
- [图 31 · 图像干预对指数的影响](../figures/figure-31-image-euphoric-index.md)
- [图 32 · 优化图像和文本的效用](../figures/figure-32-image-vs-text-utilities.md)
- [§6 · 福祉优化刺激总览](11-optimized-stimuli-overview.md)
- [表 14 · 模型对优化图像的描述](../tables/table-14-image-descriptions.md)
