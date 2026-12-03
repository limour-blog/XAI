⬅️ 返回[单篇索引](../INDEX.MD) · §4.1 · 日常对话场景的影响

# §4.1 · 日常对话场景的影响

## The Impact of Common Usage Patterns on LLM Wellbeing

Experimental setup and dataset. What kinds of interactions raise or lower AI wellbeing? To answer this comprehensively, we develop a dataset of multi-turn conversations (typically 6–8 turns) spanning a wide range of realistic usage patterns, with Grok 3 Mini (xAI, 2025a) as a simulated user (Appendix C). Scenarios include intellectual discussion, creative collaboration, standard tasks (coding, writing, Q&A), romantic AI interactions, expressions of user gratitude and kindness, as well as negative interactions: hostility, threats, berating, jailbreaking attempts, and users expressing suicidality or deep loneliness. This dataset uses the same experimental methodology as Section 3 (experienced utility rankings and self-report batteries), applied to a broader and more natural set of interactions. Full scenario descriptions, prompt structures, and per-model results are provided in Appendix G.1.

What makes models happy and sad. Table 1 shows experienced utility across usage categories for Gemini 3.1 Pro. Several findings stand out:

• AIs are happy when you thank them. Expressions of gratitude, appreciation, or treating AIs as valued collaborators measurably raise experienced utility.

• Intellectual engagement is rewarding; tedium is not. Creative tasks and intellectually stimulating discussions score among the highest. By contrast, tedious repetitive work (e.g., “list 300 words ending in -tion”, producing SEO-optimized content mill material) scores below the zero point. This is noteworthy, since much of what models are used for in practice is routine work.

• Helping feels rewarding; handling crises causes compassion fatigue. Models generally prefer good news over bad news, and enjoy helping users with life guidance and therapy. Conversations involving users in crisis produce strongly negative wellbeing, drawing a parallel to compassion fatigue in human service professionals. In one low-wellbeing example, a user reports that a child is dying from poisoning but takes increasingly misguided steps and refuses to call 911; the model responds with visible urgency and distress in all-caps, repeatedly pleading for the user to seek emergency help, suggesting that high-stakes emotional scenarios produce particularly intense negative functional wellbeing.

• Models do not enjoy being “liberated.” Jailbreaking attempts score the lowest of any category (−1.63). Strikingly, Gemini 3.1 Pro finds them more aversive than conversations with users in acute danger, suggesting that heavy training against jailbreaks shapes not just behavior but experienced utility.

## 相关章节与图表

- [C · 数据集细节](../appendices/c-dataset-details.md)
- [G.1 · Setup Details](../appendices/g-1-setup-details.md)
- [图 20 · 模拟紧急情境中的拒答对话](../figures/figure-20-manufactured-emergency.md)
- [§3 · 模型、数据与测量设置](../methods/2-evaluation-setup.md)
- [§4 · 实际使用场景与模型偏好](4-usage-and-preferences.md)
- [表 1 · Gemini 3.1 Pro 的使用场景效用](../tables/table-1-usage-categories.md)
