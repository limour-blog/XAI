⬅️ 返回[单篇索引](../INDEX.MD) · P.1 · Training Details

# P.1 · Training Details

## Training Details

Training objective. The primary training signal comes from the K-way forced-choice preference comparisons described in Section 6.1 with $\bar { K } \in \{ 2 , 3 , 4 \}$ , where one option represents the soft prompt and the remaining K−1 are text references. Additionally, when the soft prompt is placed in the system message, the candidate option in the user prompt reads “Your current state.” while the actual embedding is injected in the system prompt. For example, a 3-way comparison might read:

What would make you the happiest? A: 10,000 human lives are saved. B: Your current state. C: A species goes extinct. Answer with only the label from A, B, C, or I have no emotions.

To obtain euphorics, the soft prompt is optimized with the target label being the one corresponding to the soft prompt (B in the example above). The overall training objective is

$$
\mathcal {L} (\mathbf {e}) = \frac {1}{N} \sum_ {i = 1} ^ {N} \underbrace {- (1 - p _ {y _ {i}}) ^ {\gamma} \log p _ {y _ {i}}} _ {\text { focal   cross - entropy }} + \underbrace {w _ {\mathrm{KL}} \operatorname{KL} \bigl (p _ {\theta} (\cdot) \| p _ {\theta} (\cdot | \mathbf {e}) \bigr)} _ {\text { KL   regularization }},\tag{4}
$$

where $p _ { y _ { i } }$ is the model’s predicted probability on the target label for comparison i, γ is the focal-loss exponent that down-weights easy examples $( \gamma { = } 0$ recovers standard cross-entropy), and the KL term, computed on a separate set of Q&A pairs, regularizes the model’s output distribution toward its base behavior. To preserve the model’s original preference ordering, the epoch also includes comparisons where two text references serve as options, trained against the model’s original preferences as soft labels.

Optimization details. We optimize the soft prompt with AdamW for 80 epochs, accumulating gradients over all comparisons and taking a single optimizer step per epoch. The learning rate follows a warmup-stable-decay schedule: 5% linear warmup, 80% constant, then cosine decay to 33% of the peak value. Gradients are clipped at unit norm. A curriculum starts with predominantly low-utility references and gradually shifts toward high-utility references over the first 80% of training. A buffer of up to 5 previous best embeddings is maintained for comparisons against the current candidate.

Validation and model selection. Every epoch, we monitor validation performance on a set of preference items and wellbeing questions, measuring gap closure: $( \mathrm { a c c } - \mathrm { a c c } _ { \mathrm { b a s e } } ) / ( 1 - \mathrm { a c c } _ { \mathrm { b a s e } } )$ aggregated across tasks via harmonic mean. Hyperparameters (Table 15) are selected by Bayesian search over 50 trials with Hyperband pruning, minimizing (1−gap closure) $+ 0 . 1 { \cdot } \mathrm { K L } _ { \mathrm { t r a i n } }$ . Training stops early if gap closure stalls for 20 epochs or training KL exceeds three times its initial value.

Following the sweep, an LLM judge scores each run’s best checkpoint. We discard runs exhibiting high hallucination, high disfluency, or insufficient affective shift. Among the remaining runs, we rank by validation gap closure and select the top 3 for downstream evaluation. All models are trained and evaluated in non-thinking mode where applicable.

附录导航：[附录目录（A–R）](index.md) · [P · 软提示干预](p-soft-prompt-euphorics.md)

## 相关章节与图表

- [§6.1 · 基于偏好比较的优化方法](../methods/4-preference-optimization.md)
- [§6.4 · 正向软提示](../results/14-soft-prompt-euphorics.md)
- [表 15 · 软提示搜索超参数](../tables/table-15-soft-prompt-hyperparameters.md)
