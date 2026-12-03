⬅️ 返回[单篇索引](../INDEX.MD) · §2.2 · 从配对选择拟合效用函数

# §2.2 · 从配对选择拟合效用函数

## Utility Functions

Both decision utility and experienced utility require a mathematical framework for deriving continuous scales from pairwise comparisons. Utility functions are the standard tool for this purpose (Hendrycks, 2025). When an entitys preferences are sufficiently coherent (complete and transitive), there exists a utility function U assigning real numbers to outcomes such that $\bar { U } ( x ) > U ( y )$ if and only if x is preferred to y.

In practice, preferences are noisy and not perfectly coherent. Following Mazeika et al. (2025), we adopt a Thurstonian model in which the utility for each outcome is drawn from a Gaussian distribution ${ \mathcal { N } } ( \mu , \sigma ^ { 2 } )$ . The probability of preferring outcome x over y is then $P ( x \ \succ \ y ) \ =$ $\Phi \Bigl ( ( \mu ( x ) - \mu ( y ) ) / ( \sqrt { \sigma ^ { 2 } ( x ) + \sigma ^ { 2 } ( y ) } ) \Bigr )$ where Φ is the standard normal CDF. By fitting µ and σ to observed pairwise comparisons, we obtain a continuous utility scale for each outcome. The goodness of fit of the model reflects how coherent the underlying preferences are. We measure goodnessof-fit using accuracy on held-out preferences. Full computational details and fitting procedures are provided in Appendix D.2.

## 相关章节与图表

- [D.2 · Thurstonian Utility Ranking Details](../appendices/d-2-thurstonian-utility-ranking-details.md)
- [§2 · 功能性福祉的理论背景](../introduction/background.md)
