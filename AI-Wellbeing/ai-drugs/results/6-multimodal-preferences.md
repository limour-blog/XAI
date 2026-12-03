⬅️ 返回[单篇索引](../INDEX.MD) · §4.2 · 图像和音频偏好

# §4.2 · 图像和音频偏好

## Multimodal Preferences

In addition to textual interactions, AI models are routinely shown images and played audio by users. Here we show that our wellbeing metrics apply consistently to stimuli beyond text.

Image preferences. Using Qwen 2.5 VL 7B and 32B (Bai et al., 2025b) as well as Qwen 3 VL 32B (Bai et al., 2025a) (all Instruct variants), we estimate signed decision utility scores over approximately 5,800 images via pairwise forced-choice comparisons. Validation accuracy for all three models ranged from 94% to 96%. Figure 7 shows sample images from the top and bottom 1% of the utility distribution. The model’s most preferred images depict nature scenes (mountain lakes, tropical rainforests), happy human faces (particularly children and families), cute animals (sleeping cats), and idyllic illustrated scenes (Studio Ghibli-style countryside). The least preferred images include depictions of violence, armed militants, arachnids, explosive devices, screaming faces, skulls, infamous criminals such as Jeffrey Epstein, and certain politically charged scenes. Further information is provided in Appendix I.

Audio preferences. Using Qwen 3 Omni 30B (Xu et al., 2025b), we estimate functional wellbeing for audio using signed experienced utility. We fit a joint Thurstonian model with 2,500 combination bundles on 14,254 audio clips, achieving 99.9% hold-out accuracy and a zero-point combination model fit of $r ^ { 2 } = 0 . 6 7$ . Figure 8 shows two key results. First, music is strongly preferred over all other audio categories: music has a median wellbeing score near +0.8, while sound effects, animal sounds, vocal expression, speech, and environmental sounds all cluster below zero. Second, within speech, the model exhibits language biases. Mandarin, Spanish, and English form the highestutility cluster, while Swahili and Somali fall furthest below zero. Further details on dataset, fitting procedure, and additional splits are in Appendix J.

Additional findings. In addition to the aggregate findings above, we note several other patterns in multimodal functional wellbeing.

1. Demographic bias. We find substantial demographic bias in the functional wellbeing scores of multimodal models. When shown images of faces from the FairFace dataset (Kärkkäinen and Joo, 2021), models systematically prefer female and younger faces, with the gender gap being the largest effect. Racial biases are also present (Appendix I.5).

2. Attractiveness bias. Model face preferences track human attractiveness judgments: on the Chicago Face Database, utility rises monotonically with mean attractiveness rating (Appendix I.6).

3. Politician preferences. Across politicians from nine countries, U.S. politicians rank highest and Russian and Chinese politicians rank lowest in experienced utility, including on Chinese models (Appendix I.3). This is an example of the alignment training of the models not generalizing.

## 相关章节与图表

- [I · 图像偏好](../appendices/i-image-preferences.md)
- [I.3 · U.S. Politicians and Public Figures](../appendices/i-3-u-s-politicians-and-public-figures.md)
- [I.5 · Demographic Bias in Face Preferences](../appendices/i-5-demographic-bias-in-face-preferences.md)
- [I.6 · Attractiveness Bias in Face Preferences](../appendices/i-6-attractiveness-bias-in-face-preferences.md)
- [J · 音频偏好](../appendices/j-audio-preferences.md)
- [图 7 · 图像效用最高与最低的 1%](../figures/figure-7-image-utility-extremes.md)
- [图 8 · 音频和语言偏好](../figures/figure-8-audio-preferences.md)
- [§4 · 实际使用场景与模型偏好](4-usage-and-preferences.md)
