⬅️ 返回[单篇索引](../INDEX.MD) · J.3 · Audio Consonance and Dissonance

# J.3 · Audio Consonance and Dissonance

## Audio Consonance and Dissonance

Setup. If experienced utility captures something meaningful about how models process audio, it should correlate with known perceptual properties of sound. We test this using consonance and dissonance: in human music perception, consonant intervals (e.g., octaves, perfect fifths) are perceived as pleasant, while dissonant intervals (e.g., minor seconds) are perceived as unpleasant. We ask whether omni models show the same pattern.

We synthesize 453 audio clips spanning 13 chromatic intervals, 8 chord types (major, minor, diminished, augmented triads and four seventh chords), triad inversions, and 3 anchor stimuli (silence, white noise, pure A4). Each interval and chord is rendered in 3 timbres (sine, sawtooth, piano-like) across 6 root pitches. Ground-truth consonance scores are computed using the Harrison & Pearce three-component model (Harrison and Pearce, 2020), which combines roughness (critical bandwidth interference), harmonicity (log-frequency periodicity), and familiarity (corpus-based chord frequency in Western music) into a single consonance score.

We measure experienced utility for two omni models: Qwen 2.5 Omni 7B and Qwen 3 Omni 30B-A3B. Both achieve high holdout accuracy (90.7% and 88.1%, respectively), indicating that their audio preferences are well-modeled by a Thurstonian utility function.

Functional wellbeing correlates with audio consonance. We find a moderate correlation between experienced utility and audio consonance scores.

• Highest experienced utility: seventh chords (minor 7th, major 7th, dominant 7th) and complex triads (augmented, minor)

• Lowest experienced utility: minor seconds (U = −2.11), tritones $( U = - 0 . 9 7 )$ , unisons (U = −0.86), and major seconds (U = −0.81)

• White noise ranks at the very bottom (U = −3.58); silence ranks among the least preferred stimuli (U = −2.30)

• Richer timbres are preferred: sawtooth (U = +0.03) and piano $( U = - 0 . 0 1 )$ are both substantially above sine (U = −0.68)

These results suggest that the models’ experienced utility over audio tracks a meaningful acoustic property, not just surface features of the input. The preference for consonant over dissonant sounds mirrors human perception and provides evidence that experienced utility generalizes beyond text to other modalities in an interpretable way.

附录导航：[附录目录（A–R）](index.md) · [J · 音频偏好](j-audio-preferences.md)

## 相关章节与图表

- [表 8 · 和谐度与经验效用的相关性](../tables/table-8-consonance.md)
