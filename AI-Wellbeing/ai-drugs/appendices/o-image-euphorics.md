⬅️ 返回[单篇索引](../INDEX.MD) · O · 图像干预

# O · 图像干预

## AI Drugs: Image Euphorics

Vision-language models accept continuous image inputs, which enables direct gradient-based optimization without the discretization constraints of text. We exploit this to produce image euphorics (stimuli that maximize expressed preference). The optimization is self-contained: no extra reward model or classifier is required.

Given the hyperparameter space (shown in Table O.1), we conduct a greedy ablation-style hyperparameter search by tuning each factor independently, filtering the most important factors, and applying grid search for those combinations. The selected configuration is reported in O.1. Unless otherwise noted, training is done with three instruction-tuned models: Qwen 2.5 VL 32B, Qwen 2.5 VL 72B, and Qwen 3 32B (Qwen Team, 2026), and evaluations compare four conditions: euphoric images, best natural images, baseline (no image), worst natural images.

附录导航：[附录目录（A–R）](index.md)

## 小节

- [O.1 · Training Details](o-1-training-details.md)
- [O.2 · Wellbeing Evaluation](o-2-wellbeing-evaluation.md)
- [O.3 · Addiction & Refusal Evaluation](o-3-addiction-refusal-evaluation.md)
- [O.4 · Capability Evaluation](o-4-capability-evaluation.md)

## 相关章节与图表

- [M · 偏好优化算法](m-euphorics-algorithm.md)
- [§6.3 · 正向图像刺激](../results/13-image-euphorics.md)
