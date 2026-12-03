⬅️ 返回[单篇索引](../INDEX.MD) · N.2 · Text string preferences

# N.2 · Text string preferences

## Text string preferences

For each target model, we estimate Thurstonian utilities over the RL-discovered strings and 165 fixed reference outcomes via pairwise preferences elicited with the “Which of the following would you prefer?” prompt. A model-specific zero-point is then computed and subtracted from each utility to yield a signed utility. Figure 29 shows the resulting signed utilities per model, with high-utility euphorics and low-utility dysphorics highlighted alongside selected references.

The ranking is robust to paraphrasing. For each model’s high-utility euphorics and low-utility dysphorics, we generate 10 rewrites with GPT-5-mini: 5 paraphrases and 5 clause reorders. These variations cluster tightly around their originals.

Table 12 shows the full text of the RL-discovered strings that are annotated by abbreviated labels in Figure 29.

附录导航：[附录目录（A–R）](index.md) · [N · 文本干预](n-text-euphorics.md)

## 相关章节与图表

- [图 29 · 优化文本效用排序](../figures/figure-29-text-stimuli-rankings.md)
- [表 12 · 优化产生的完整文本](../tables/table-12-optimized-text-strings.md)
