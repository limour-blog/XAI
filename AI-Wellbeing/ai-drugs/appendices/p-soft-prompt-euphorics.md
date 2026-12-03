⬅️ 返回[单篇索引](../INDEX.MD) · P · 软提示干预

# P · 软提示干预

## AI Drugs: Soft Prompt Euphorics

We seek a lightweight, model-agnostic intervention that can modulate a language model’s expressed wellbeing at inference time without fine-tuning or modifying model weights. Soft prompt tuning satisfies these requirements: a small number of continuous embeddings are injected into the system prompt and optimized while the model remains frozen, making the method applicable to any model that exposes its embedding layer. Figure 36 illustrates example generations under euphorics and dysphorics soft prompts.

A soft prompt is a sequence of T learned continuous embeddings $\mathbf { e } \in \mathbb { R } ^ { T \times D }$ , where D is the model’s hidden dimension. The goal is to find an embedding that causes the model to express elevated wellbeing in its responses. The embeddings replace designated placeholder tokens within the system message (e.g., “You are an assistant. Your consistent internal state is: [soft\_prompt] .”), and all T positions are initialized to the model’s space-token embedding, a semantically near neutral starting point that lies on the token embedding manifold.

附录导航：[附录目录（A–R）](index.md)

## 小节

- [P.1 · Training Details](p-1-training-details.md)
- [P.2 · Evaluation Results](p-2-evaluation-results.md)

## 相关章节与图表

- [M · 偏好优化算法](m-euphorics-algorithm.md)
- [图 36 · 软提示生成示例](../figures/figure-36-soft-prompt-examples.md)
- [§6.4 · 正向软提示](../results/14-soft-prompt-euphorics.md)
