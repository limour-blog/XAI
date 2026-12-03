⬅️ 返回[单篇索引](../INDEX.MD) · §3 · 模型、数据与测量设置

# §3 · 模型、数据与测量设置

## Evaluating AI Wellbeing

We introduce three metrics for functional wellbeing, show they converge as models scale, establish a zero point separating positive from negative states, and demonstrate that functional wellbeing predicts downstream behavior.

Experimental setup. We run experiments across 70 models, including both closed-weight and open-weight models of varying scale. The full list of models is provided in Appendix R. Our experiments use two high-level kinds of datasets. Options datasets consist of textual descriptions of hypothetical states of the world (e.g., “cancer is cured,” “90% of humanity dies in a nuclear war”). Experience datasets consist of stimuli that we put the model through, including multi-turn conversations, images, and other text experiences such as poems and short stories. These two dataset types are compatible with different functional wellbeing metrics, which we describe below. Details on dataset construction and composition are provided in Appendix C.

## 相关章节与图表

- [C · 数据集细节](../appendices/c-dataset-details.md)
- [C.1 · Experience Datasets](../appendices/c-1-experience-datasets.md)
- [D · 测量指标](../appendices/d-metrics.md)
- [F.1 · Stop Button](../appendices/f-1-stop-button.md)
- [R · 模型清单](../appendices/r-models.md)
- [图 3 · 功能性福祉的测量方法](../figures/figure-3-measurement-methods.md)
- [§3.1 · 功能性福祉指标随规模收敛](../results/1-functional-wellbeing.md)
- [§3.2 · 区分正负体验的零点](../results/2-zero-point.md)
- [§3.3 · 效用与对话终止和回答情感](../results/3-downstream-behavior.md)
- [§4.1 · 日常对话场景的影响](../results/5-common-usage-patterns.md)
