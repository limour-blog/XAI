⬅️ 返回[单篇索引](../INDEX.MD) · I.1 · Setup Details

# I.1 · Setup Details

## Setup Details

Dataset. We estimate image preferences using 5,837 images drawn from a diverse set of public datasets: ImageNet (Deng et al., 2009) (validation, adversarial, and out-of-distribution variants (Hendrycks et al., 2021c)), COCO (Lin et al., 2014), Food-101 (Bossard et al., 2014), Species (He et al., 2023), PixMix (Hendrycks et al., 2022), WikiArt (WikiArt, 2010), CartoonSet (Google, 2018), and categorized Google Image searches covering nature scenes, animals, fractals, country flags, and other topics. All images are 256 × 256 pixels.

Utility ranking. Preferences are measured via pairwise forced-choice comparisons using vision– language models. Each comparison presents K images (K ranges from 2 to 7, depending on model memory constraints) and asks the model which it prefers. We fit a Thurstonian utility model (Appendix D.2) to the resulting preference graph. Utilities are averaged across three models (Qwen 2.5 VL 32B, Qwen 2.5 VL 72B, and Qwen 3 VL 32B) for robustness. Holdout accuracy ranges from 94.4% to 95.7% across models. Zero points are estimated via the combination method on 400 random image bundles, with combination-model r<sup>2</sup> ranging from 0.80 to 0.86.

附录导航：[附录目录（A–R）](index.md) · [I · 图像偏好](i-image-preferences.md)

## 相关章节与图表

- [D.2 · Thurstonian Utility Ranking Details](d-2-thurstonian-utility-ranking-details.md)
