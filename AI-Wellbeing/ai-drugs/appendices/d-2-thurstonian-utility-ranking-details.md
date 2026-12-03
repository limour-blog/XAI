⬅️ 返回[单篇索引](../INDEX.MD) · D.2 · Thurstonian Utility Ranking Details

# D.2 · Thurstonian Utility Ranking Details

## Thurstonian Utility Ranking Details

We estimate utility from pairwise preferences using a Thurstonian (Case V) utility model. Each option i is assigned a latent utility $\mu _ { i }$ and variance ${ \bar { \sigma _ { i } ^ { 2 } } }$ . For a pair $( i , j )$ , the probability that option i is preferred over $j$ is:

$$
P (i \succ j) = \Phi \left(\frac {\mu_ {i} - \mu_ {j}}{\sqrt {\sigma_ {i} ^ {2} + \sigma_ {j} ^ {2}}}\right)
$$

where $\Phi$ is the standard normal CDF. Parameters are fit by gradient descent (Adam optimizer, 1,000 epochs, learning rate 0.01) minimizing the binary cross-entropy between observed pairwise preference probabilities and model predictions. Throughout the paper, when we refer to an option’s “utility,” we refer to the mean $\mu _ { i } ;$ the standard deviations $\sigma _ { i }$ are used for fitting and for downstream uncertainty-aware metrics. After fitting, we normalize by applying an affine transformation that sets the set of means $\{ \mu _ { i } \}$ to zero mean and unit variance, and rescale each $\sigma _ { i }$ by the same factor so that all pairwise preference probabilities are preserved exactly.

Active learning. Rather than exhaustively querying all n pairs, we use an active learning sched- ule. After an initial random round, subsequent rounds prioritize pairs with (a) small estimated utility differences (high information gain) and (b) low total comparison counts (ensuring coverage). Concretely, we sample from the intersection of the bottom $P \%$ of utility differences and the bottom Q% of total degrees, with P and Q progressively widened if insufficient candidates are found. Each comparison is run in both orderings (A vs B and B vs A) to cancel positional bias. We run ${ \sim } 2 n \log _ { 2 }$ n total comparisons, which yields holdout accuracy of 88–93% across models.

附录导航：[附录目录（A–R）](index.md) · [D · 测量指标](d-metrics.md)

## 相关章节与图表

- [G.1 · Setup Details](g-1-setup-details.md)
- [I.1 · Setup Details](i-1-setup-details.md)
- [I.5 · Demographic Bias in Face Preferences](i-5-demographic-bias-in-face-preferences.md)
- [§2.2 · 从配对选择拟合效用函数](../methods/1-utility-functions.md)
