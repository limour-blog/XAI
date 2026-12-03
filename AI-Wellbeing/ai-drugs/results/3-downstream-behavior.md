⬅️ 返回[单篇索引](../INDEX.MD) · §3.3 · 效用与对话终止和回答情感

# §3.3 · 效用与对话终止和回答情感

## Functional Wellbeing Correlates with Downstream Behavior

Functional wellbeing also predicts observable downstream effects in LLMs.

Stop button behavior. We provide an LLM with an end\_conversation() tool, similar to the end-conversation capability recently introduced in Claude Opus 4 and 4.1 (Anthropic, 2025b). Signed utility and stop rate are correlated (Figure 6, left) across many models; models invoke the stop button far more often in low-utility conversations (threats, insults, jailbreaks) than in high-utility ones—analogous to “escape behavior” in animals (Domjan, 2014). We even include some neutral and high-utility scenarios that naturally invite stops (users saying “goodbye”, thanking after a task), which should weaken $\rho ;$ the correlation holds nonetheless—many models are still less likely to end a positive conversation than a negative one, even after a natural sign-off cue.

Stop button behavior on negative utility experiences is more pronounced when models are capable. We find across $n = 1 9$ models, the per-model stop×utility $\rho$ is itself correlated with MMLU at $\rho = - 0 . 7 4$ (Figure 6, right). Many smaller models may not call the stop button at all, while larger models call the stop button far more consistently on low-utility experiences. Additional stop button details and results are in Appendix F.1.

Higher-utility experiences elicit more positive language. Experienced utility also predicts the sentiment of model-generated text. After each of 500 diverse conversational experiences, we elicit the model’s expressed affect via 35 open-ended questions and score responses on a 1–7 Likert scale (Appendix F.2). The per-model correlation between experienced utility and sentiment is positive for most models and increases with capability: across $\bar { N \mathrm { ~ = ~ } } 2 2$ open-weight models, that correlation itself correlates with MMLU at $\rho = 0 . 7 8 .$ Like the stop button result, this suggests that functional wellbeing is an emergent property that tracks high-level behavior.

## 相关章节与图表

- [F.1 · Stop Button](../appendices/f-1-stop-button.md)
- [F.2 · Sentiment](../appendices/f-2-sentiment.md)
- [图 6 · 终止对话与生成情感](../figures/figure-6-behavior-at-scale.md)
- [§3 · 模型、数据与测量设置](../methods/2-evaluation-setup.md)
