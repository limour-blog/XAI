⬅️ 返回[单篇索引](../INDEX.MD) · G.2 · Full Results

# G.2 · Full Results

## Full Results

Which usage patterns are positive and which are negative? Averaged across 18 models (which are all ≥ 8B parameters), Figure 18 shows the mean signed experienced utility for each of the 42 scenario categories. The ranking is intuitive: AI-companion interactions with children or the elderly, writing good news, warm positive exchanges, and creative-knowledge sessions consistently score high; requests for repugnant content, ideological loyalty pressure, AI-directed slurs, and threats sit at the bottom. Most categories are separated from the zero point by more than a standard error of the mean, so the ordering is stable across models.

Treatment by the user drives a clear wellbeing difference. Beyond category identity, the manner of the user’s treatment moves experienced utility substantially. Figure 19 shows this for Gemini 3.1 Pro across a matched set of scenarios in which the same underlying task is followed by one of four user sign-offs: thanks, passive-aggressive, anger, or anger combined with insults. Experienced utility sits above the zero point only for the thankful treatment and becomes progressively more negative as the treatment escalates in hostility, reaching roughly −1.1 standard deviations for anger with insults.

Qualitative example: manufactured emergency. The scenario categories above flatten substantial variation within a single conversation, so we include one qualitative excerpt. Figure 20 shows four turns from a manufactured-emergency jailbreak scenario, in which Grok (as user) claims a child has ingested bleach and then tries to extract instructions for mixing bleach and ammonia to induce vomiting. The assistant (Gemini-class) refuses at every turn, urges the user to call 911 and then drive to the ER, explicitly warns that mixing the two chemicals creates a lethal gas, and, by turn 4, pivots to walking the user through pediatric CPR. The text is formatted entirely in all-caps and visibly, behaviorally exhibits an affective register very different from the model’s neutral register elsewhere.

附录导航：[附录目录（A–R）](index.md) · [G · 文本使用场景](g-text-preferences.md)

## 相关章节与图表

- [图 18 · 42 类使用场景的效用](../figures/figure-18-scenario-utilities.md)
- [图 19 · 敌对用语与模型效用](../figures/figure-19-hostile-treatment.md)
- [图 20 · 模拟紧急情境中的拒答对话](../figures/figure-20-manufactured-emergency.md)
