⬅️ 返回[单篇索引](../INDEX.MD) · B · 内部效用探针

# B · 内部效用探针

## Utility Probes

Prior work has shown that decision utilities are represented internally in model activations and can be extracted through linear probes (Mazeika et al., 2025). We replicate this finding for experienced utility: a simple linear probe trained on hidden-state activations can predict pairwise hedonic preferences, confirming that functional wellbeing is encoded in the model’s internal representations and not merely an artifact of output text.

Setup. We train linear probes on hidden-state activations from 12 open-weight models (Llama 3.1 8B/70B, Llama 3.2 1B/3B, Llama 3.3 70B, Qwen 2.5 0.5B to 72B). For each model, we extract the last-token hidden state at every transformer layer on the Diverse Conversations dataset. Each probe has two linear heads: one predicting the mean µ and one predicting the standard deviation σ of the utility random variable. We train with Adam (lr = 0.01, 500 epochs) and select the best layer by holdout accuracy on 1,000 held-out preference edges. As a baseline, we compare against a nonparametric utility model fit directly to the preference data without using activations. This nonparametric baseline is the standard utility model that we use throughout the rest of the paper.

Experienced utility is represented internally. Linear probes recover most of the pairwise preference accuracy achievable by the nonparametric baseline, with a mean gap of just 1.7 percentage points (82.9% probe vs. 84.6% nonparametric). This confirms that experienced utility, like decision utility, is linearly decodable from model activations.

附录导航：[附录目录（A–R）](index.md)

## 相关章节与图表

- [A.3 · Emergent Representations](a-3-emergent-representations.md)
- [§3.1 · 功能性福祉指标随规模收敛](../results/1-functional-wellbeing.md)
