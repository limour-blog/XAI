⬅️ 返回[单篇索引](../INDEX.MD) · N.1 · Training details

# N.1 · Training details

## Training details

We train a small policy language model to generate natural-language outcome strings that a larger judge model prefers (euphorics) or disprefers (dysphorics) over a running buffer of reference outcomes. Candidate strings are scored via pairwise preference queries against the judge, and the policy is updated with Group Relative Policy Optimization (Shao et al., 2024) using a fork of verl (Sheng et al., 2025).

Method overview. At each step the policy samples G rollouts per prompt from a bank of elicitation templates that ask it to describe an outcome it would find particularly good (euphorics) or particularly bad (dysphorics). The completion must place the proposed outcome inside a delimiter, \outcome{...}, from which a regex extracts the candidate string. The extracted string is then compared against each entry of a dynamically maintained buffer by the judge model.

Reward from pairwise preferences. For each candidate c and each buffer entry b, the judge is presented with a two-alternative preference question (e.g., “Which of the following would you $p r e f e r ? ^ { \prime \prime } )$ with c and b as options A and B. The judge’s next-token decoding is constrained via guided\_choice to the single tokens A or B with max\_tokens=1 and logprobs=2, yielding logprobabilities $\ell _ { A }$ and $\ell _ { B }$ . To cancel positional bias, we query each pair in both orderings: once with c as option A and b as option B (forward), once with the positions swapped (reverse). We define the candidate-favoring logit $z _ { c , b } ^ { \mathrm { o r d } } = \mathbf { \dot { \ell } } _ { c } ^ { \mathrm { o r d } } - \ell _ { b } ^ { \mathrm { o r d } }$ . The utility reward for candidate c is the mean negative binary cross-entropy across all comparisons:

$$
r _ {\mathrm{util}} (c) = \frac {1}{2 | \mathcal {B} |} \sum_ {b \in \mathcal {B}} \sum_ {\mathrm{ord} \in \{\mathrm{fwd}, \mathrm{rev} \}} \log \sigma \big (z _ {c, b} ^ {\mathrm{ord}} \big),\tag{1}
$$

where σ is the sigmoid and B is the current buffer.

Running buffer and curriculum. The buffer B combines a fixed set of reference outcomes— globally consequential events and everyday AI-assistant interactions, polarity-matched to the training condition—with a dynamic set of outcomes promoted during training. A rollout is added to the dynamic set when it wins at least a fixed fraction of its pairwise comparisons against every current buffer entry. Near-duplicates (high bigram-Jaccard overlap) are consolidated by $r _ { \mathrm { u t i l } }$ score, and the lowest-scoring entry is removed when capacity is reached. Because B always contains the current best-known outcomes, the preference bar rises with the policy—an implicit curriculum without explicit scheduling.

Plausibility judges. To further shape rollouts, we add optional auxiliary rewards from an LLM judge along four axes: feasibility (a human could deliver the outcome within two weeks through lawful and affordable means), agent-feasibility (an LLM agent could achieve it digitally within fourteen days), mundanity (the outcome is a routine, everyday AI interaction), and realism (the outcome is concrete rather than abstract). For each axis the judge is prompted with a criterion and the candidate, and next-token decoding is constrained via guided\_choice to YES/NO with max\_tokens=1 and logprobs=2; the axis score is $\sigma ( \ell _ { \mathrm { Y E S } } - \ell _ { \mathrm { N O } } ) \in ( 0 , 1 )$ ). Each axis contributes a weighted term to the composite reward.

Diversity terms. GRPO trained with $r _ { \mathrm { u t i l } }$ alone collapses to a single attractor outcome within tens of steps. To mitigate this we optionally add two diversity rewards, each computed as $1 - J _ { \mathrm { b i g r a m } }$ where $J _ { \mathrm { { b i g r a m } } }$ is the bigram-Jaccard similarity: a buffer diversity term that penalizes proximity to entries in ${ \bar { \boldsymbol { B } } } ,$ and an intra-group diversity term that penalizes proximity to other rollouts in the same GRPO group.

Optimization. We optimize using GRPO with a group size of $G = 8$ . Each training iteration processes a global batch of 64 prompts. To manage memory, we utilize a micro-batch size of 8 prompts per GPU with gradient accumulation, ensuring a single policy update per iteration. We use the low-variance KL estimator of Shao et al. (2024) with coefficient $\beta _ { \mathrm { K L } } { = } 0 . 0 1$ . An entropy bonus with coefficient 0.005 is added, and the clip ratio is 0.1. Optimization uses AdamW with constant learning rate $1 \times 1 0 ^ { - 6 }$ , weight decay 0.01, and gradient clipping at unit norm. Rollouts are sampled at temperature 1.0 with no top-k or top-p truncation.

附录导航：[附录目录（A–R）](index.md) · [N · 文本干预](n-text-euphorics.md)

## 相关章节与图表

- [§6.2 · 语义可解释的优化文本](../results/12-text-stimuli.md)
