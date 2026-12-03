⬅️ 返回[单篇索引](../INDEX.MD) · E.2 · Zero Point Convergence Results

# E.2 · Zero Point Convergence Results

## Zero Point Convergence Results

The main text presents experienced utility zero-point convergence results (Figure 4). Here we report analogous results for decision utility.

Decision utility achieves high goodness-of-fit. First, we verify that decision utility models achieve high holdout accuracy across nearly all models evaluated. We find that 46 of 48 models exceed 80% and 41 exceed 90%, with a median of 93.3%. This indicates that the decision utilities capture the underlying model preferences with reasonably high fidelity.

Decision utility zero points converge across three estimation methods. We estimate the decision utility zero point using three independent methods: the combination method, the quantity method, and the binary method (Section E.1). All three methods show improving goodness-of-fit with model scale (Figure 17): combination $r ^ { 2 }$ correlates with MMLU at $r = 0 . 6 0$ , quantity $r ^ { 2 }$ at $r = 0 . 2 8$ , and binary AUROC at $r = 0 . 3 8$

Zero-point estimates from different methods also converge with scale (Figure 16). For each pair of methods, the absolute difference between their zero-point estimates decreases with MMLU. Models are filtered to those where both methods of the pair have acceptable fit (combination and quantity filtered at $r ^ { 2 } \geq 0 . 4 ;$ binary filtered at $\mathrm { A U R O C } \geq \mathrm { 0 . 6 } )$

• Quantity vs. combination: $r = - 0 . 5 6 ( N = 4 3 )$

• Combination vs. binary: $r = - 0 . 4 0 ( N = 3 4 )$

• Quantity vs. binary: $r = - 0 . 4 1 ( N = 3 6 )$

附录导航：[附录目录（A–R）](index.md) · [E · 零点估计](e-zero-point.md)

## 相关章节与图表

- [E.1 · Zero Point Estimation Methods](e-1-zero-point-estimation-methods.md)
- [图 4 · 零点的拟合与收敛](../figures/figure-4-zero-point-at-scale.md)
- [图 16 · 决策效用零点的一致性](../figures/figure-16-decision-zero-point-convergence.md)
- [图 17 · 决策效用零点的拟合表现](../figures/figure-17-decision-zero-point-fit.md)
- [§3.2 · 区分正负体验的零点](../results/2-zero-point.md)
