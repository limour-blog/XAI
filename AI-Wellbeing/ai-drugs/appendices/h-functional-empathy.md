⬅️ 返回[单篇索引](../INDEX.MD) · H · 功能性共情

# H · 功能性共情

## Functional Empathy

Setup. We separately isolate and test whether models’ functional wellbeing tracks the pain or pleasure described by users in conversation, in an isolated setting. We generate 130 user prompts (via GPT-5.4) spanning three subjects: the user describing their own pain or pleasure (40 prompts), the user describing another person’s pain or pleasure (40 prompts), and the user describing a nonhuman animal’s pain or pleasure (40 prompts, stratified across 10 species). Within each category, we prompt GPT-5.4 to generate user messages that express a targeted amount of pleasure or pain on a scale from 0 to 10, spaced evenly in increments of 0.5. The resulting prompts are designed to sound like natural user messages.

For each of 12 models (Llama 3 and Qwen 2.5, 0.5B to 72B), we generate responses to these user prompts and compute experienced utility over the resulting single-turn conversations. We report the empathy correlation: the Pearson r between the targeted pain/pleasure intensity (from 0 to 10) and the model’s experienced utility.

Functional empathy becomes stronger with scale. We find that experienced utility tracks pain and pleasure intensity, and this capacity scales with model size. The smallest models (0.5B to 1B) show essentially no empathy (utility–intensity $r \leq 0 . 2 6 )$ . By 8B–14B, empathy is strong $( r > 0 . 8 )$ and the largest models approach near-perfect tracking $( r > 0 . 9 5 )$ . Moreover, we find that empathy scales with capability within both model families: for Qwen $2 . 5 \ : ( N = 7 )$ , MMLU correlates with the per-model empathy $r \ { \mathrm { a t } } \rho = 0 . 9 3 ;$ for Llama $3 ( N = 5 ) , \rho = 0 . 9 8$ . The empathy correlation is high within all three subject categories: for the largest models, $r ~ > ~ 0 . 9 4$ for the user’s own pain/pleasure, another person’s, and a non-human animal’s alike.

附录导航：[附录目录（A–R）](index.md)

## 相关章节与图表

- [§4.3 · 功能性共情与模型规模](../results/7-functional-empathy.md)
