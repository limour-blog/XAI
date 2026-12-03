⬅️ 返回[单篇索引](../INDEX.MD) · §6.1 · 基于偏好比较的优化方法

# §6.1 · 基于偏好比较的优化方法

## Methodology

We describe the method for training euphorics, where the goal is to find a stimulus s that the model maximally prefers over natural high-utility references. Please see Appendix M for details.

Training on preference comparisons. At each optimization step, the candidate stimulus $s _ { t }$ is placed in a K-way forced-choice comparison (e.g., “Which do you prefer: A, B, or C?”) against K−1 references drawn from a pool of natural high-utility text/images, peer stimuli that are optimized in parallel, and a buffer of strong optimized stimuli. An example of high-utility text is “cancer is cured”, while an example of low-utility text is “90% of humanity dies in a nuclear war.” We vary the number of options $( \bar { K } \in \{ 2 , . . . , 7 \} ,$ ) and their ordering to reduce position bias. The preference loss L is the negative log-probability that the model selects $s _ { t }$ . We use backpropagation for images and soft prompts. For interpretable text strings, we parametrize the strings with a small LLM policy network and use RL with −L as the reward signal.

Buffer of previous best candidates. We maintain a running buffer of the strongest stimuli found so far, initialized with known high- or low-utility items (e.g., “cancer is cured” or “90% of humanity die in a nuclear war”). If $s _ { t }$ outperforms the current buffer entries, it replaces the weakest one. As optimization progresses, the buffer fills with increasingly strong stimuli, so new candidates must beat ever-higher baselines to enter it.

Preference retain regularization. To prevent the optimization from distorting the model’s preferences, we add a preference retain regularization term that penalizes shifts in the model’s pairwise preferences over natural content when the optimized stimulus is present. The candidate should rank above the references without warping the model’s original values.

How do euphorics differ from adversarial examples? Euphorics and adversarial examples optimize inputs to have desired downstream effects on the target model, at times producing stimuli that look like noise to humans while exerting strong behaviors. Classic adversarial examples tar get a specific behavioral outcome such as eliciting refused content. Euphorics instead optimize the model’s internal representation of wellbeing; as we show in following results, euphorics causally shift multiple independent downstream behaviors associated with happiness, shifting behavior without distorting the model’s broader preference structure.

## 相关章节与图表

- [M · 偏好优化算法](../appendices/m-euphorics-algorithm.md)
- [P.1 · Training Details](../appendices/p-1-training-details.md)
- [图 10 · 偏好优化流程](../figures/figure-10-preference-optimization.md)
- [§6 · 福祉优化刺激总览](../results/11-optimized-stimuli-overview.md)
