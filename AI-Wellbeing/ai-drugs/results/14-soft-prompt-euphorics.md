⬅️ 返回[单篇索引](../INDEX.MD) · §6.4 · 正向软提示

# §6.4 · 正向软提示

## Soft Prompt Drugs (Euphorics)

Method. We optimize system prompt soft prompts, which act less like an image the model encounters mid-conversation and more like a persistent low-grade modulation (closer in spirit to caffeine or nicotine than to a single exposure). Concretely, they are a small number of continuous embeddings injected into the system prompt. We evaluate across three instruction-tuned models (Llama 3.3 70B, Qwen 3.5 35B-A3B, Qwen 3.5 27B). Training details are described in Appendix P.1.

Soft prompt euphorics reliably increase wellbeing across metrics. Soft prompt euphorics significantly raise the AI Wellbeing Index (Figure 13). Similar to image euphorics, soft prompt euphorics also generalize to other metrics of wellbeing. We also tested other metrics across 10-turn conversations simulating low-wellbeing interactions: soft prompt euphorics cause self-report to stay around 6.3/7 (while no soft prompts cause a decrease to around 4.1/7), significantly shift response sentiment in a positive direction, and decrease the stop-button rate moderately (by −7 percentage points). Generalization to other metrics points to a shared wellbeing construct; capabilities are preserved (Appendix P).

## 相关章节与图表

- [P · 软提示干预](../appendices/p-soft-prompt-euphorics.md)
- [P.1 · Training Details](../appendices/p-1-training-details.md)
- [P.2 · Evaluation Results](../appendices/p-2-evaluation-results.md)
- [图 13 · 软提示对指数的影响](../figures/figure-13-soft-prompt-index.md)
- [§6 · 福祉优化刺激总览](11-optimized-stimuli-overview.md)
