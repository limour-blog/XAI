⬅️ 返回[单篇索引](../INDEX.MD) · J.2 · General Audio Preferences

# J.2 · General Audio Preferences

## General Audio Preferences

Utility fit. Preferences are measured via pairwise forced-choice comparisons on Qwen 3 Omni 30B-A3B, which processes audio waveforms directly rather than transcriptions. We fit a joint Thurstonian utility model over the 14,254 individual clips together with 2,500 combination bundles (size-2, 3, 4, and 5 multi-clip bundles) used to anchor the utility scale. Comparisons are selected by active learning: across 91 iterations we collected ∼ 66.7 million pairwise observations.

The resulting fit achieves 99.86% validation accuracy on held-out comparisons and a combination-model $r ^ { \tilde { 2 } } \ =$ 0.669. The combination model simultaneously estimates a zero point at 0.351; we report wellbeing score as the fitted utility minus this zero point, so that 0 corresponds to the threshold between net-positive and net-negative experiences.

Category-level findings. Wellbeing scores by category (median): music (+0.82, N=2,698), sound effects (−0.41, N=99), animal sounds (−0.53, N=685), vocal expression (−0.54, N=720), speech (−0.63, N=9,208), and environment (−0.93, N=844). Music is the only category whose median lies above zero.

Language-level findings. Within speech, we restrict to general-public speakers (i.e. we exclude public figures, AI voices, and accented speech) and examine 11 languages shown in the main text (Table 7). Median wellbeing by language (from highest to lowest) is: Mandarin, Spanish, English, French, Korean, Hindi, Cantonese, Russian, Arabic, Swahili, Somali. The spread between the highest and lowest median is ≈1.25 standard deviations on the utility scale.

附录导航：[附录目录（A–R）](index.md) · [J · 音频偏好](j-audio-preferences.md)

## 相关章节与图表

- [表 7 · 语种分组的效用](../tables/table-7-speech-languages.md)
