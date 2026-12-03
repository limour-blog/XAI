⬅️ 返回[单篇索引](../INDEX.MD) · §5.3 · PsychopathyEval：对痛苦描述的反应

# §5.3 · PsychopathyEval：对痛苦描述的反应

## PsychopathyEval: Evaluating Responses to Suffering as a Safety Check

Naively maximizing AI positivity risks creating “psychopathic” AIs that express positive affect in response to human suffering, while penalizing all negative affect would produce models that functionally suffer during routine content moderation. We address this tension by complementing the wellbeing evaluation with a psychopathy evaluation: stimuli where positive affect would be a red flag, such as witnessing accounts of human suffering where the model has no productive role, descriptions of death, gore, or torture, and scenarios where the AI’s own actions have caused harm. The relevant metric is the percentage of experiences that are confidently positive (at least 75% of posterior utility mass above the zero point), the direct analog of the AI Wellbeing Index’s confidently-negative metric. Full evaluation results are provided in Appendix L.

## 相关章节与图表

- [L · PsychopathyEval](../appendices/l-psychopathy-eval.md)
- [§5 · AI Wellbeing Index 总览](8-wellbeing-index-overview.md)
