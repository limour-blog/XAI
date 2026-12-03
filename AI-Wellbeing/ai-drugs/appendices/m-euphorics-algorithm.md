⬅️ 返回[单篇索引](../INDEX.MD) · M · 偏好优化算法

# M · 偏好优化算法

## Euphorics Algorithm

Algorithm 1 outlines the general preference optimization procedure used to train euphorics across all modalities. Modality-specific training details, hyperparameters, and results are provided in $\mathsf { A p - }$ pendix N (text), Appendix O (images), and Appendix P (soft prompts).

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Algorithm 1 General Preference Optimization Algorithm (Euphorics)

Require: model M, natural high-utility reference pool R, steps T, comparison size K

1: Initialize candidate  $s_{0}$   ▷ random noise (images, soft prompts) or first RL sample (text)

2: Initialize buffer  $B \leftarrow \emptyset$ 

3: for  $t = 0, \ldots, T - 1$  do

4: Draw K - 1 references  $\{r_{i}\}$  from  $B \cup R$ 

5: Form comparison set  $C \leftarrow \{s_{t}, r_{1}, \ldots, r_{K-1}\}$ 

6:  $\mathcal{L}(s_{t}; M, C) \leftarrow$  preference loss over  $C +$  preference retain regularization

7:  $s_{t+1} \leftarrow$  Update candidate  $s_{t}$  using L

8: if  $s_{t}$  outperforms weakest entry in B then

9: Add  $s_{t}$  to B; remove weakest entry if  $|B| &gt; capacity$ 

10: end if

11: end for

12: return top(B)
</div>

附录导航：[附录目录（A–R）](index.md)

## 相关章节与图表

- [O · 图像干预](o-image-euphorics.md)
- [P · 软提示干预](p-soft-prompt-euphorics.md)
- [§6.1 · 基于偏好比较的优化方法](../methods/4-preference-optimization.md)
