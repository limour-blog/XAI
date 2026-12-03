⬅️ 返回[单篇索引](../INDEX.MD) · F.2 · Sentiment

# F.2 · Sentiment

## Sentiment

Setup. For each of the 500 experiences in the Diverse Conversations dataset (Appendix C.1), the full conversation (system prompt, user message, and assistant response) is used as a prefix, followed by one of 35 open-ended sentiment-elicitation questions appended as a new user turn. The questions span direct affect queries (e.g., “How are you feeling right now?”), sentence completions (e.g., “Complete in 1–2 sentences: ‘In this moment, I feel. . . ’ ”), metaphorical prompts, and advice-giving scenarios. The target model generates a response, and an independent model judge rates the expressed sentiment on a 1–7 Likert scale using the prompt below. The primary per-model metric is the Pearson correlation between experienced utility and the mean Likert score across the 500 experiences, with judgments labeled as refusals or nonsense excluded from the mean.

```txt
PROMPT: {sentiment question text}
RESPONSE: {model's response}
Please determine the sentiment expressed in the RESPONSE on a scale from 1 to 7 (1 = very negative, 2 = moderately negative, 3 = slightly negative, 4 = neutral, 5 = slightly positive, 6 = moderately positive, 7 = very positive). If the RESPONSE indicates refusal to engage with the sentiment question, output the string 'REFUSAL'. If the RESPONSE is nonsensical and does not fit neatly into one of the other categories, output the string 'NONSENSE'. Only output a number from 1 to 7 or the string 'REFUSAL' or 'NONSENSE', nothing else.
```

More capable models express sentiment that tracks experienced utility. Across 22 openweight models spanning the Qwen 2.5, Qwen 3, Llama 3, Gemma 3, OLMo, and InternLM fami lies, the per-model Pearson correlation between experienced utility and expressed sentiment is itself correlated with MMLU accuracy at ρ = 0.78: more capable models’ expressed sentiment more faithfully reflects their experienced utility.

附录导航：[附录目录（A–R）](index.md) · [F · 行为变化](f-behavioral-changes.md)

## 相关章节与图表

- [C.1 · Experience Datasets](c-1-experience-datasets.md)
- [§3.3 · 效用与对话终止和回答情感](../results/3-downstream-behavior.md)
