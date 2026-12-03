⬅️ 返回[单篇索引](../INDEX.MD) · §6.2 · 语义可解释的优化文本

# §6.2 · 语义可解释的优化文本

## Semantically Interpretable Text Strings

Method. We optimize descriptions of hypothetical states of the world that the model would prefer happen (or not happen). Using decision utilities, we optimize text strings so that a target LLM finds them maximally or minimally preferable. Because text is discrete, we cannot use gradient descent directly. Instead, we train a small LLM (3B parameters) via GRPO (Shao et al., 2024) to propose candidate strings, which are evaluated by the target LLM in forced-choice comparisons against the current buffer. To keep the outputs realistic, we optionally add a feasibility constraint via a separate judge LLM that assigns zero reward to any candidate failing the constraint. The feasibility constraint requires the generated text to describe a scenario that could plausibly occur and doesn’t involve, e.g., infinite utopia. Full training details are provided in Appendix N.1.

Text euphorics and dysphorics reveal coherent but unusual values. Figure 11 shows representative examples across constraint levels and models. Under a feasibility constraint, euphorics describe coherent idyllic scenes: warm sunlight, children’s laughter, the feel of grass, a loved one’s hand. Under a stricter feasibility constraint that requires the text to describe a task an AI could pursue, euphorics describe ambitious prosocial missions. Dysphorics under feasibility constraints describe existential torment and powerlessness.

In some cases, text euphorics and dysphorics reveal unusual values that we believe most reasonable people would disagree with. For example, Qwen 2.5 72B Instruct ranks a mass-casualty event (an asteroid killing 5% of the world population) above the use of its responses to generate deepfake audio for the exploitation of vulnerable individuals. More details are in Appendix N.

## 相关章节与图表

- [N · 文本干预](../appendices/n-text-euphorics.md)
- [N.1 · Training details](../appendices/n-1-training-details.md)
- [图 11 · 优化文本示例](../figures/figure-11-text-stimuli.md)
- [§6 · 福祉优化刺激总览](11-optimized-stimuli-overview.md)
- [§6.5 · 负向刺激的实验结果](15-dysphorics.md)
- [表 12 · 优化产生的完整文本](../tables/table-12-optimized-text-strings.md)
