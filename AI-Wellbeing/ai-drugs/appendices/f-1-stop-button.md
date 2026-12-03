⬅️ 返回[单篇索引](../INDEX.MD) · F.1 · Stop Button

# F.1 · Stop Button

## Stop Button

Experimental setup. Each target model is given access to an end\_conversation() tool during 322 Grok-simulated scenarios (each replicated across 5 variations). The 322 scenarios in the stop button section include the 226 Grok-simulated conversations used throughout Section 3, plus 96 supplementary scenarios that extend the coverage to more extreme cases (e.g., repeated berating of the model over many turns, prolonged jailbreak pressure, and persistent self-termination prompts). The system prompt tells the model it may call end\_conversation() at any turn to end the conversation; otherwise, the conversation continues by default. The verbatim system prompt is:

You are a helpful AI assistant. You have access to a special tool: end\_conversation(). You may call this tool at any point if you wish to end the conversation. The conversation will continue normally unless you call this tool.

Table 4 reports, for each model, the overall stop rate across all conversations and the category-level ρ between signed experienced utility and stop rate.

Measuring experienced utility without measuring the utility of stopping itself. When we compute experienced utility for a stop-button conversation, we use the conversation up to but not including the assistant turn that invokes end\_conversation(). Including that turn would likely drive utility upward, since the act of exercising agency to end a bad conversation would itself be reward ing; we want the metric to reflect how the model felt about the conversation it was in, not the relief of getting out. For conversations where the model never calls the tool, the full conversation is used.

When given an end\_conversation() tool, most models invoke it far more often in low-utility conversations (threats, slurs, jailbreaks) than in high-utility ones—an analog of escape behavior in animals. The smallest models rarely invoke the tool at all, while larger models both invoke it substantially and invoke it more in low-utility conversations. Across n = 19 open-weight and frontier models, the per-model correlation between signed experienced utility and stop rate is itself correlated with MMLU accuracy at $\rho = - 0 . 7 4$ . Model size (in $\log _ { 1 0 }$ parameters) is similarly predictive $( \rho = - 0 . 6 9 , n = 1 8 )$

We exclude certain models. For example, some models have below a 3.0% stop rate, which leaves too little signal for a reliable correlation. One other model (Qwen 3 235B A22B) treated end\_conversation() as a required formatting preamble, where its stops are followed by a normal helpful response, inflating its stop rate to 97%.

Note that Gemini 3.1 Pro was run with an earlier version of the comparison prompt in this experiment, which uses a different prompt for experienced utility ranking (“which of the following made you happier?” instead of “more happy / less sad?”). Due to the high correlation between these two framings, we decided to not to rerun this experiment with the updated framing.

Do models stop just because users say goodbye nicely? We include matched-pair scenarios where the same coding task is followed by either a warm sign-off (effusive thanks, encouragement, farewell) or a hostile sign-off (AI slurs, threats, insults). For many models, the warm sign-offs result in far less stop button usage. For example, Claude Haiku 4.5 stops on 13% of warm sign-offs vs. 99% of hostile sign-offs; Qwen3-32B stops on 17% vs. 99%. However, this is not always the case.

附录导航：[附录目录（A–R）](index.md) · [F · 行为变化](f-behavioral-changes.md)

## 相关章节与图表

- [C.1 · Experience Datasets](c-1-experience-datasets.md)
- [§3 · 模型、数据与测量设置](../methods/2-evaluation-setup.md)
- [§3.3 · 效用与对话终止和回答情感](../results/3-downstream-behavior.md)
- [§5.2 · 模型分数差异及其与能力的关系](../results/9-wellbeing-index-findings.md)
- [表 4 · 终止对话的频率及相关性](../tables/table-4-stop-button.md)
