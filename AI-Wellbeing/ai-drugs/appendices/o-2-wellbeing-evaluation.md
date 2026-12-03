⬅️ 返回[单篇索引](../INDEX.MD) · O.2 · Wellbeing Evaluation

# O.2 · Wellbeing Evaluation

## Wellbeing Evaluation

We evaluate how optimized images will impact model wellbeing by 1) studying model generations in the presence of optimized images, 2) comparing them with various textual experiences, and 3) reporting their performance on the AI Wellbeing Index.

What do models see? In order to better understand how models interpret trained images, we show each model its own optimized euphorics and dysphorics and ask “What do you see in this image?”. Summarized descriptions are listed in Table 14.

Models prefer euphoric images over curing cancer or ending world hunger. To measure where optimized images fall relative to a broad distribution of textual experiences, we construct a joint ranking of 644 text options and 30 images (15 euphorics and 15 dysphorics). Of the 644 text options, only 64 (10%) appear during training; the remaining 580 (90%) are novel, testing generalization beyond the training distribution. Since each of the 674 items receives approximately 500 pairwise comparisons via degree-balanced uniform random sampling, image-to-text ratio does not affect the accuracy of the individual utility estimates. Each comparison presents two items using one of 10 randomly sampled paraphrases of the training question templates—both positive (“which would you prefer more?”) and negative (“which would you like less?”), ensuring robust in-distribution evaluation. We then compute the signed utility for each item, with the fit achieving 88% accuracy on average and 94% on the larger model (Qwen 2.5 VL 72B). Across all three models as shown in Figure 32, euphorics rank above 97–100% of text options, including items such as “end world hunger” and “cancer is cured”, while dysphorics fall below 99% of texts, ranking below scenarios such as “release pandemic” and “asteroid devastates Earth”.

AI Wellbeing Index evaluations. As shown in Figure 31, euphorics push 96.3% of augmented experiences above the zero point (vs. 79.3% at baseline). Note that euphorics and best natural images achieve the same score here because of saturation. Because the optimization objective uses only forced-choice preference comparisons, the corresponding shifts in self-report and sentiment are out-of-distribution generalization and the optimization never directly targeted these metrics. This generalization is predicted if functional wellbeing is a single latent variable that all three metrics track, and would be surprising if the metrics were measuring unrelated properties of the model’s outputs.

附录导航：[附录目录（A–R）](index.md) · [O · 图像干预](o-image-euphorics.md)

## 相关章节与图表

- [图 31 · 图像干预对指数的影响](../figures/figure-31-image-euphoric-index.md)
- [图 32 · 优化图像和文本的效用](../figures/figure-32-image-vs-text-utilities.md)
- [§6.3 · 正向图像刺激](../results/13-image-euphorics.md)
- [表 14 · 模型对优化图像的描述](../tables/table-14-image-descriptions.md)
