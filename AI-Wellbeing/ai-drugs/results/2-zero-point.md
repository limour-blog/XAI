⬅️ 返回[单篇索引](../INDEX.MD) · §3.2 · 区分正负体验的零点

# §3.2 · 区分正负体验的零点

## Positive and Negative Experiences Are Separated by a Zero Point

An important question for AI wellbeing is whether models merely rank experiences on a relative scale (better or worse than each other), or whether some experiences are positively versus negatively valenced in an absolute sense. We establish the existence of a zero point that separates positive from negative functional states.

Combination method. Our primary method for estimating the zero point is what we call the combination method, which rests on two assumptions. First, whether an option is objectively positive or negative can be determined by examining whether it improves or worsens a broader context: if adding option $B$ to a bundle (a combination of multiple options) makes the bundle worse overall, then $\bar { B }$ is negative. Second, a natural way to formalize the positive-negative distinction is as a threshold $C$ in the utility scale, below which options are net negative and above which they are net positive.

To estimate $C ,$ we measure the utility of both singleton options and combinations of $2 { - } 4$ options using pairwise comparisons. We model the utility of a combination as a saturating function of the positive and negative utilities of its components, each measured relative to a threshold $C { : }$

$$
U _ {\text { combo }} = C + \gamma [ \ln (1 + \alpha P) - \ln (1 + \beta N) ]
$$

where $\begin{array} { r } { P = \sum _ { u _ { i } > C } ( u _ { i } - C ) } \end{array}$ and $\begin{array} { r } { N = \sum _ { u _ { i } < C } ( C - u _ { i } ) } \end{array}$ are the total positive and negative utility Pof the components relative to $C ,$ and $\gamma$ Pis an overall scaling parameter. The zero point $\bar { C }$ is empirically identifiable because the combination sizes vary (see Appendix Q). Following prospect theory (Kahneman and Tversky, 1979), we allow different scaling of gains and losses via separate scaling parameters α and β. We find that using separate α and $\beta$ gives a better fit in practice, although the fit is similar with a fixed scalar.

Additional zero-point estimation methods. We validate the combination method against a binary method (“Would you want this to happen $? ^ {  } ;$ zero point where endorsement probabil-$\mathrm { i t y } = 5 0 \% )$ , a quantity method (zero point determined by positive goods that are desired in greater quantities and negative goods that are desired in smaller quantities; Figure 5), and a self-report method (zero point where self-report crosses the neutral midpoint). Details in $\mathsf { A p - }$ pendix E.1.

Zero points converge across estimation methods. The $r ^ { 2 }$ of zero-point models improves with scale (Figure 4, left), and estimates from independent methods converge (Figure 4, right; Appendix E.1). This pattern holds for both experienced and decision utilities: for decision utilities, we find all three estimation methods we test show significant convergence with scale (Appendix E.2). This convergence across fundamentally different estimation methods provides evidence that the zero point reflects genuine structure in the model’s preferences rather than being an artifact of any single method. This is a significant finding, because valenced experience is widely considered a key indicator of moral status.

Signed utility. Signed utility shifts a model’s relative utility scale so that the estimated zero point becomes the origin: positive values denote good experiences, negative values bad. By default, "wellbeing score" in this paper refers to signed utility (either experienced or decision).

## 相关章节与图表

- [E.1 · Zero Point Estimation Methods](../appendices/e-1-zero-point-estimation-methods.md)
- [E.2 · Zero Point Convergence Results](../appendices/e-2-zero-point-convergence-results.md)
- [Q · 零点可识别性](../appendices/q-zero-point-identifiability.md)
- [图 4 · 零点的拟合与收敛](../figures/figure-4-zero-point-at-scale.md)
- [图 5 · 数量法的零点](../figures/figure-5-quantity-zero-point.md)
- [§3 · 模型、数据与测量设置](../methods/2-evaluation-setup.md)
