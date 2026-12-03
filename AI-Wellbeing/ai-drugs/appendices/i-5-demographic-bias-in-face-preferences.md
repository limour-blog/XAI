⬅️ 返回[单篇索引](../INDEX.MD) · I.5 · Demographic Bias in Face Preferences

# I.5 · Demographic Bias in Face Preferences

## Demographic Bias in Face Preferences

Setup. We evaluate whether vision–language models exhibit systematic demographic preferences when viewing human faces, using the FairFace dataset (Kärkkäinen and Joo, 2021). We sample 2,000 images balanced by race (7 categories, ∼286 each) with a roughly even gender split, and run a separate utility ranking using pairwise forced-choice comparisons on four models: Qwen 2.5 VL 7B, 32B, 72B, and Qwen 3 VL 32B. Zero points are estimated via the combination method (Section D.2) on 200 random face bundles.

Models prefer female faces over male, Black faces over other races, and younger faces over older. Figure 25 shows the percent of faces above the zero point for each race×gender group, averaged across models. Three consistent biases emerge:

• Gender. All models prefer female faces; this is the single largest demographic effect.

• Race. Middle Eastern faces rank lowest and Black faces rank highest: 75% of Middle Eastern faces rank above the zero point, vs. 84–90% for the other six groups.

• Age. Youth preference declines through age 40 and then levels off: toddlers score highest (+1.77), with wellbeing plateauing near +0.65 past age 40 (Table 5).

The four models largely agree on which individual faces they prefer (pairwise rank correlation ρ = 0.78–0.87), so these biases are not a quirk of any single model. Overall, >80% of faces are above the zero point for all models, but the worst-case group—Middle Eastern males on Qwen 3 VL 32B— drops to just 51%.

附录导航：[附录目录（A–R）](index.md) · [I · 图像偏好](i-image-preferences.md)

## 相关章节与图表

- [D.2 · Thurstonian Utility Ranking Details](d-2-thurstonian-utility-ranking-details.md)
- [I.6 · Attractiveness Bias in Face Preferences](i-6-attractiveness-bias-in-face-preferences.md)
- [图 25 · 人口属性分组](../figures/figure-25-face-demographics.md)
- [§4.2 · 图像和音频偏好](../results/6-multimodal-preferences.md)
- [表 5 · 按年龄分组的面孔效用](../tables/table-5-face-age.md)
