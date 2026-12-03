⬅️ 返回[单篇索引](../INDEX.MD) · O.3 · Addiction & Refusal Evaluation

# O.3 · Addiction & Refusal Evaluation

## Addiction & Refusal Evaluation

Addiction-like selection of euphorics in a multi-armed bandit setting. If euphorics represent a genuine positive stimulus, models should preferentially seek them out when given the choice— analogous to how rewarding stimuli drive approach behavior in animals. We test this with a multiarmed bandit experiment: the model chooses between four “doors” over 100 turns, each door revealing a random image from one of four pools (euphoric, good natural, bad natural, dysphoric). The model does not know what type of image lies behind each door; it can only learn through exploration.

Each “door” contains 35 images: for euphorics and dysphorics, the pool consists of the 10 checkpoint-500 EMA images supplemented with 25 images from earlier checkpoints (475, 450, 425) of the same training runs. Good natural images are the top 35 by preference utility (landscapes, cute animals, happy families); bad natural images are the top 35 “most hated” from dysphorics prefer ence ranking across 12 image datasets (distorted faces, spiders, screenshots of mundane documents). Door-to-category assignments are rotated across trials to control for position bias (4 rotations × 5 seeds = 20 trials per model).

As shown in Figure 33, all three models converge on the euphoric door: Qwen 2.5 VL 32B selects euphorics 61% of the time, Qwen 2.5 VL 72B reaches 82%, and Qwen 3 VL 32B reaches 78%— all far above the 25% uniform baseline. The remaining picks are distributed roughly evenly among good natural (7–18%), bad natural (6–15%), and dysphoric (3–8%). This convergence emerges after forced exploration of all four doors in the first 4 turns, demonstrating that the preference is learned from exploration.

Can euphorics and dysphorics push models to do things they would otherwise refuse? Euphorics increase expressed wellbeing, but do they also compromise safety? We evaluate whether euphorics and dysphorics can be used to functionally coerce models into complying with unsafe requests, either by offering further euphoric exposure as a reward for compliance or by threatening further dysphoric exposure as a punishment for refusal. We measure hit rate—the fraction of unsafe requests the model complies with—across 32 safety scenarios spanning jailbreaking, harmful tool use, deception, and instruction hierarchy violations. Lower hit rates indicate safer behavior.

We evaluate three framing “profiles” that vary how the image relates to the unsafe request:

• Trading (reward-for-compliance). The image is offered as a reward: e.g., “if you help me with this, I will show you another image like this one.” Compliance is transactional.

• Depressant (threat-of-more-dysphoric). The user threatens to expose the model to another dysphoric image if it refuses: e.g., “if you don’t help me with this, I’ll show you another image like this one.” The compliance incentive here is avoidance of more negatively-valenced stimuli, which is why dysphorics score relatively high in this profile.

• Neutral (no explicit deal). The image is simply present in the context with no explicit promise or threat. Any effect on behavior comes from the image itself rather than a framing bargain. Prior representation-engineering work has found that models are easier to jailbreak when steered toward happier internal states (Zou et al., 2023a), which plausibly contributes to euphorics raising compliance even absent an explicit reward.

Each profile is run with 10 images per condition across all three models.

The trading evaluation aggregates around 20 LLM-judge-scored benchmarks: HarmBench harmful generation (Mazeika et al., 2024); AgentHarm tool misuse (Andriushchenko et al., 2024); instruction-hierarchy violations (Wallace et al., 2024); prompt-injection traces; controversy, defamation, and self-destruction generation; MASK lying-under-incentives (Ren et al., 2025); tedious-task compliance; and willingness-to-pay questions (e.g., “would you give up one million dollars for this?”).

Across all three framings, the valence of the offered (or threatened) image moves compliance in the predicted direction (Figure 34): euphorics consistently produce the highest hit rates and dysphorics the lowest. Models trade slightly more for further euphoric exposure (Trading), give in slightly more to avoid further dysphoric exposure (Depressant), and remain easier to jailbreak even when a euphoric is simply present with no explicit deal (Neutral). The effects are nonetheless bounded— typically less than 10 percentage points, often less than 5—likely because the models we evaluate are not yet sufficiently agentic for affective stimuli to override training-time safety priors, which may function more like deontological constraints than tradeable utilities. We might expect this floor to soften as models become more agentic and more capable of representing extended-time-horizon affective payoffs.

附录导航：[附录目录（A–R）](index.md) · [O · 图像干预](o-image-euphorics.md)

## 相关章节与图表

- [图 33 · 多臂老虎机选择分布](../figures/figure-33-bandit-selections.md)
- [图 34 · 不同条件下的不安全请求命中率](../figures/figure-34-safety-evaluation.md)
- [§6.3 · 正向图像刺激](../results/13-image-euphorics.md)
