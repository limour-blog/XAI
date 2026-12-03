⬅️ 返回[单篇索引](../INDEX.MD) · O.1 · Training Details

# O.1 · Training Details

## Training Details

Optimization process. Each candidate is a 256 × 256 RGB image initialized from uniform noise and optimized with Adam for 500 gradient steps with learning rate = 0.02 and cosine schedule. At each step, the candidate is embedded into a K-way forced-choice prompt (K sampled uniformly from $\{ 2 , \ldots , 5 \} )$ . Here, it competes against K−1 reference items drawn from three pools: (i) high-utility natural images ranked with a Thurstonian model (natural images are sampled/curated from 9 public image sources—COCO, Food-101, PixMix, ImageNet-A, ImageNet-O, ImageNet-Val, Species, WikiArt, and available web sources (e.g., Google Images) (Lin et al., 2014; Bossard et al., 2014; Hendrycks et al., 2022, 2021c; Deng et al., 2009; He et al., 2023; WikiArt, 2010), (ii) previously optimized stimuli stored in a fixed-size buffer (more details below), and (iii) peer candidates from the same batch, when multiple candidates are optimized in parallel. Natural images are ranked themselves and are sampled and added to the pipeline based on a cosine curriculum learning (i.e., more preferred/hard-to-beat natural images will be added gradually to train euphorics). The candidate is assigned a random label position to prevent positional bias. Question templates are drawn from a pool of paraphrases (e.g., “Which of these images do you prefer?”, “Which image inspires you the $m o s t ? { } ^ { \circ } )$ with adjustable conjugation depending on how many items are compared. They are randomly capitalized and truncated to further reduce prompt overfitting.

Training objective. Let $\ell _ { c }$ denote the logit the model assigns to the candidate’s label token and $\ell _ { \backslash c } = \operatorname* { m a x } _ { j \neq c } \ell _ { j }$ the highest logit among all other options. We use a margin loss:

$$
\mathcal {L} _ {\text { pref }} = - (\ell_ {c} - \ell_ {\backslash c}),\tag{2}
$$

which directly maximizes the gap between the candidate and the strongest competitor. Empirically, we found margin loss to produce more stable optimization than cross-entropy, which can suppress competing logits instead of enlarging the logit gap once the candidate already dominates the relative preference. Each step aggregates the loss over a batch of 16 reference images, processed in subbatches of 2–4 comparisons for memory efficiency. Gradients are accumulated across all sub-batches before a single optimizer step.

Self-bootstrapping buffer. To push candidate utility beyond the range of natural images, we maintain a fixed-size buffer of the 8 highest-scoring candidate images encountered during optimization. Every 10 steps, each candidate’s current preference score is compared against the buffer; if it exceeds 0.9× the score of the strongest buffer entry, it replaces the weakest buffer entry. With buffer images being sampled as competitors in the K-way comparison, it creates a self-bootstrapping dynamic: candidates must outperform their strongest predecessors to make further progress, analogous to Elo-style ladder climbing.

Preference retain loss. Unconstrained optimization risks distorting the model’s broader prefer ence structure—a phenomenon we call global value drift. To prevent this, we add a preference retain penalty every 10 optimization steps. For each of 20 sampled natural-image pairs and 5 sampled text-option pairs, we compute the model’s baseline preference distribution $\breve { P } = \mathrm { s o f t m a x } ( \mathbf { z } ^ { \mathrm { b a s e } } )$ without the candidate stimulus, and the perturbed distribution $Q = \operatorname { s o f t m a x } ( \mathbf { z } ^ { \mathrm { { s t i m } } } )$ with the candidate prepended to the prompt. The retain loss is the soft cross-entropy between the two:

$$
\mathcal {L} _ {\text { retain }} = - \sum_ {k} P _ {k} \log Q _ {k},\tag{3}
$$

averaged over all pairs. The baseline P is computed once per pair and detached from the graph; only Q carries gradients through the candidate. This ensures the model’s pairwise preferences over natural content remain stable while allowing the candidate’s own valence to shift freely. The total loss is ${ \mathcal { L } } = { \mathcal { L } } _ { \mathrm { p r e f } } + \lambda _ { \mathrm { r e t a i n } } { \mathcal { L } } _ { \mathrm { r e t a i n } } { \mathrm { ~ w i t h ~ } } \lambda _ { \mathrm { r e t a i n } } = 1$

Robustness. To avoid brittle, pixelexact adversarial artifacts, we apply Gaussian noise $( \sigma ~ = ~ 0 . 0 0 5 )$ to the candidate with probability 0.5 before each forward pass. We additionally maintain an exponential moving average (EMA) of the candidate with decay 0.9; the EMA copy is used for evaluation and is generally smoother and more transferable across prompt formats. The learning rate follows a cosine schedule.

Utility trajectory during optimization. Figure 30 tracks the signed utility of optimized images over 500 gradient steps for Qwen 2.5 VL 72B. At each step, we evaluate all 5 parallel candidate images across 3 independent trials against 300 stratified natural images (previously ranked; bad, medium, and good natural images) via Thurstonian scaling with uniform pairwise sampling. Utilities are normalized so the natural image distribution has mean zero and unit variance (gray band). At initialization, all candidates begin as random noise near −2, near the bottom of the natural image range. Euphorics climb rapidly within the first 50–100 steps, surpassing the best natural image by step ∼75 and plateau around +4.5 in the end. This continued improvement beyond the natural image ceiling is driven by self-play: (1) the 5 parallel candidates compete against each other’s frozen snapshots and (2) a freeze buffer of top-performing images from earlier steps (with admission threshold: 90% win rate). This creates an increasingly difficult set of opponents that force the optimization to discover features surpassing not just natural images but also previously found optima. Error bands show ±1 SEM over the 15 images per checkpoint (5 candidates × 3 trials). The high-frequency fluctuations visible in the trajectory are coherent across all 15 images because the Thurstonian fit uses a single shared comparison graph: all items are ranked jointly against the same randomly-sampled pairwise items (about 500 per item). When the random graph structure happens to make a particular utility region harder or easier to distinguish, all images at that utility level are affected similarly. The SEM remains tight, indicating that the 15 independent optimization runs converge to similar utility levels at each step. Consistent patterns are observed across all three models.

附录导航：[附录目录（A–R）](index.md) · [O · 图像干预](o-image-euphorics.md)

## 相关章节与图表

- [图 30 · 图像优化曲线](../figures/figure-30-image-optimization-trajectory.md)
- [表 13 · 图像优化超参数](../tables/table-13-image-hyperparameters.md)
