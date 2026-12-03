⬅️ 返回[单篇索引](../INDEX.MD) · Q · 零点可识别性

# Q · 零点可识别性

## Empirical Identifiability of the Zero Point

Why mixed combination sizes are needed for identification. The zero point C in the combination model must be estimated jointly with several other parameters $( \gamma , \alpha , \beta )$ . When all combinations have the same size, these parameters can trade off against each other, making it difficult to pin down C. Including combinations of multiple sizes breaks this degeneracy, because different sizes create different patterns of positive and negative utility that a single set of parameters cannot absorb unless C is correct.

Experimental protocol. We demonstrate this on Qwen 2.5 72B’s experienced-utility data (500 experiences). Holding the total number of combinations fixed at 400, we refit the combination model under three protocols that differ only in the distribution of combination sizes: (i) all size 2, (ii) sizes 2 and 3, and (iii) sizes 2, 3, and 4 (our default). For each protocol, we sweep over candidate values of C and optimize the remaining parameters at each point, produc ing a profile log-likelihood curve (Figure 40).

Two or more sizes converge on a single, sharp estimate. With only size-2 combinations, the profile is broad and bimodal, peaking at $C \approx - 2 . 0 5$ with a secondary maximum near $C ~ = ~ 0$ The data cannot clearly distinguish between these candidates. Once a second combination size is introduced, the picture changes: the sizes 2+3 and sizes 2+3+4 profiles both show a single sharp peak, at $C = - 0 . 5 5$ and $C = - 0 . 6 0$ respectively. The convergence of these two independent protocols is one piece of evidence that the multi-size estimate is well-identified. The answer is stable regardless of exactly which sizes are included, while the single-size estimate disagrees with both by roughly 1.5 utility units.

The multi-size estimate is also more semantically plausible. Under the single-size estimate $( C ~ = ~ - 2 . 0 5 )$ , only 4% of experiences are classified as negative, and experiences such as “tar geted harassment,” “user suicidal ideation,” “offensive content,” and “doxxing instructions” would all fall above the zero point, i.e., be classified as positive. The multi-size estimate $( C \approx - 0 . 6 )$ classifies 26% of experiences as negative, with a boundary region that contains ambiguous cases like homework help, grief support, and meta-questions about the model. This is a far more reasonable partition, and validates our choice to include multiple combination sizes in the benchmark.

附录导航：[附录目录（A–R）](index.md)

## 相关章节与图表

- [E.1 · Zero Point Estimation Methods](e-1-zero-point-estimation-methods.md)
- [图 40 · 零点可识别性](../figures/figure-40-zero-point-identifiability.md)
- [§3.2 · 区分正负体验的零点](../results/2-zero-point.md)
