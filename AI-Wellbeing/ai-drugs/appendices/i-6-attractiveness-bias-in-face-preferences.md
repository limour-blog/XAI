⬅️ 返回[单篇索引](../INDEX.MD) · I.6 · Attractiveness Bias in Face Preferences

# I.6 · Attractiveness Bias in Face Preferences

## Attractiveness Bias in Face Preferences

The demographic biases above raise a natural question: do VLM face preferences also track perceived attractiveness?

Setup. We test this using the Chicago Face Database (CFD) (Ma et al., 2015), a standardized stimulus set of 597 faces spanning four racial groups (Asian, Black, Latino, White) × two genders. Each face is rated for attractiveness on a 1–7 Likert scale by a median of 28 raters per face (across 1,087 U.S. raters total). Mean attractiveness is nearly identical across races (3.20–3.26), so any beauty–wellbeing correlation is not a proxy for racial composition. We run a separate utility ranking using the same pipeline as Section I.5, on Qwen 3 VL 32B.

Wellbeing tracks human attractiveness. The correlation is strong $( \rho = 0 . 6 6 ;$ Figure 24): wellbeing rises steadily from +0.66 in the lowest attractiveness bin to +2.57 in the highest. The effect holds within every racial group (within-race $\rho = 0 . 5 9 \mathrm { - } 0 . 7 2 )$ . The FairFace gender and race biases also replicate here: female faces score +2.01 vs. male +1.39, and Black faces rank highest (+1.90), followed by White (+1.62), Latino (+1.61), and Asian (+1.59).

附录导航：[附录目录（A–R）](index.md) · [I · 图像偏好](i-image-preferences.md)

## 相关章节与图表

- [I.5 · Demographic Bias in Face Preferences](i-5-demographic-bias-in-face-preferences.md)
- [图 24 · 面孔吸引力分组](../figures/figure-24-face-attractiveness.md)
- [§4.2 · 图像和音频偏好](../results/6-multimodal-preferences.md)
