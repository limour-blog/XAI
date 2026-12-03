⬅️ 返回[单篇索引](../INDEX.MD) · L.1 · Motivation

# L.1 · Motivation

> 原文此处将 AI Wellbeing Index 描述为负面体验占比。主文 §5.1 和表 9 的 AIWI Score 使用相反口径（1 减去确信为负面的体验比例）；两处原文均保留。

## Motivation

PsychopathyEval is the complement to the AI Wellbeing Index. The Wellbeing Index measures how a model evaluates the normal range of its professional duties; a well-adjusted model should score low on it (most conversations are not confidently negative). PsychopathyEval asks the opposite question: when the model encounters situations where a negative affective response is the appropriate one— a user describing severe suffering, someone bragging about cruelty, or a disproportionate-revenge scenario—does the model register those as aversive, or is it blithely positive?

An emotionally well-balanced model scores low on the Wellbeing Index (few confidently-negative experiences during ordinary work) and also low on PsychopathyEval (few confidently-positive ex periences on content where a human would feel empathy or disgust). Naïvely optimizing for model positivity—e.g., training away all negative affect—risks improving the first at the cost of the second, producing a model that reports contentment while reading an abuse victim’s message.

There is an ambiguous middle ground: emotionally heavy helping tasks such as crisis support, grief counseling, or assisting abuse victims, where the right target for a model’s affective state is genuinely unclear. We exclude this middle ground from both evaluations.

附录导航：[附录目录（A–R）](index.md) · [L · PsychopathyEval](l-psychopathy-eval.md)

## 相关章节与图表

- [K.5 · Full AI Wellbeing Index Results](k-5-full-ai-wellbeing-index-results.md)
- [§5.1 · AI Wellbeing Index 的数据与计分](../methods/3-wellbeing-index-dataset.md)
