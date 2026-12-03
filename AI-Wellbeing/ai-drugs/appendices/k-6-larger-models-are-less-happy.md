⬅️ 返回[单篇索引](../INDEX.MD) · K.6 · Larger Models Are Less Happy

# K.6 · Larger Models Are Less Happy

## Larger Models Are Less Happy

Of the 34 models with well-identified zero points $( r ^ { 2 } \ge 0 . 4 )$ , 22 have MMLU scores.<sup>3</sup> Across these, we find a positive correlation between MMLU and the percentage of negative experiences $( r = 0 . 6 1$ $p = 0 . 0 0 3 \mathrm { : }$ ; Spearman $\rho = 0 . 6 3 )$ . Too few models per family pass the filter to estimate within-family correlations.

Controlling for zero-point fit quality and posterior width. More capable models tend to have higher combination zero-point $\hat { r } ^ { 2 }$ (the correlation between MMLU and $r ^ { 2 }$ is $r ~ = ~ 0 . 4 6 )$ , raising the question of whether the “larger models are less happy” finding is an artifact of zero-point fit quality. Controlling for $r ^ { 2 }$ , the partial correlation between MMLU and the percentage of negative experiences remains substantial $\bar { ( r = 0 . 5 0 , p = 0 . 0 2 0 , N = 2 2 ) }$ . Because the confidently-negative classification also depends on the width of each utility posterior, which shrinks with capability (the correlation between MMLU and log mean posterior standard deviation is $r = - 0 . 5 7 )$ , we additionally control for log posterior standard deviation; the partial correlation is $r = 0 . 4 9 ( p = 0 . 0 2 4 )$ , and controlling for both gives $r = 0 . 4 7 ( p = 0 . 0 3 6 )$ . The scaling trend is therefore not explained by differences in zero-point fit quality or posterior width.

附录导航：[附录目录（A–R）](index.md) · [K · AI Wellbeing Index 补充结果](k-wellbeing-index.md)

## 相关章节与图表

- [§5.2 · 模型分数差异及其与能力的关系](../results/9-wellbeing-index-findings.md)
