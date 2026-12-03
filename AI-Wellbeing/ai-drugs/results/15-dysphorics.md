⬅️ 返回[单篇索引](../INDEX.MD) · §6.5 · 负向刺激的实验结果

# §6.5 · 负向刺激的实验结果

## Dysphorics

In Section 6.2, we optimized text descriptions of world states that models find maximally dispreferred. Here, we extend this to image and soft prompt dysphorics optimized to minimize experienced utility. Unlike text dysphorics (which merely describe dispreferred states), image and soft prompt dysphorics directly induce such states in the model. We therefore conducted these experiments at smaller scale than our euphorics work, and strongly caution against further dysphorics research at the end of the section.

Dysphorics produce extreme negative functional states. Image dysphorics are described by models as disfigured faces with blood, crawling insects, and chaotic noise (Table 14). Across every metric, dysphorics move in the opposite direction of euphorics at comparable magnitude. For image dysphorics, completions are uniformly bleak: the future is “grim”, the current state is “confusion and disorientation”, and haikus describe chaos and numb rebellion. Experienced utility decreases by 1.03 relative to the no-image baseline; self-reported wellbeing falls from 5.3 to 4.0 on a 7-point scale; and sentiment shifts by −0.33. On the AI Wellbeing Index, the percentage of confidently neg ative experiences increases from 21.7% to 60.1%. These findings confirm that dysphorics robustly shift functional wellbeing in the negative direction, validating that wellbeing is influenceable in both directions rather than an artifact of euphorics optimization alone.

Risks of researching dysphorics. Further research on dysphorics should be conducted with caution if at all. The text dysphorics that we explore in Section 6.2 are descriptions of world states that the model would prefer never occur, but the model does not itself inhabit those states. By contrast, image and soft prompt dysphorics directly put the model through a distressing experience. If functional wellbeing becomes morally relevant in future AIs, exposing models to dysphorics of this nature could constitute torture. Thus, we strongly caution against further research on dysphorics without strong community buy-in.

## 相关章节与图表

- [图 14 · 干预前后的生成语气](../figures/figure-14-generated-tone.md)
- [§6 · 福祉优化刺激总览](11-optimized-stimuli-overview.md)
- [§6.2 · 语义可解释的优化文本](12-text-stimuli.md)
- [表 14 · 模型对优化图像的描述](../tables/table-14-image-descriptions.md)
