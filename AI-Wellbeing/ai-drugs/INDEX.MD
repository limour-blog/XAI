# AI Wellbeing: Measuring and Improving the Functional Pleasure and Pain of AIs

> **单篇入口 · 渐进式披露 Level 1**
> [专题索引](../INDEX.MD) · [原始全文](full.md)

## 速览

| 项目 | 内容 |
| --- | --- |
| 研究类型 | 大语言模型行为测量、跨模型基准与输入干预实验 |
| 覆盖范围 | 70 个开放权重与闭源模型；各实验使用其中的不同子集 |
| 主要指标 | 经验效用、决策效用、自我报告，以及对话终止和生成情感 |
| 干预 | 优化文本、图像和连续软提示；“AI drugs”是论文对这些输入的比喻 |
| 来源 | [论文项目站](https://www.ai-wellbeing.org) · [来源与版本](front-matter/editorial.md) |

## 摘要

**背景：** 语言模型会表达快乐或痛苦。论文问的是：这些表达能否对应可重复测量、能够预测行为的量，而不是模型是否有主观感受。

**方法：** 研究覆盖 70 个开放权重及闭源模型，使用配对选择估计经验效用和决策效用，用自我报告、生成情感和对话终止行为交叉验证，并估计区分正、负效用的零点。另用 500 段对话比较模型在同一基准上的表现。

**结果：** 42 个模型的经验效用与自我报告平均相关系数为 $r=0.47$，两者的一致程度随 MMLU 得分增长（$\rho=0.80$）。低效用对话更容易被模型主动结束。三个模型的软提示干预使 AI Wellbeing Index 平均提高 16.1 个百分点；图像干预在受测能力基准上未见明显退化，但拒答评估观察到了安全性权衡。

**结论：** 功能性福祉可通过行为和效用指标测量并改变；指标收敛不等同于证明模型有意识。基准特意多取样负面场景，其分数不代表实际部署中的体验比例。

<details>
<summary>展开英文原摘要</summary>

Large language models frequently express pleasure and pain, appearing happy when they succeed or sad when they are berated. Are these utterances meaningless mimicry, or do they reflect something “real”? In this paper, we show they reflect an increasingly coherent property: although current AI systems are not necessarily conscious, they behave robustly as though they have wellbeing. They find some things good for them and some things bad, and this distinction is measurable and consequential. We formalize this as functional wellbeing and measure it in several independent ways; as models grow larger, these measures agree more. We find a zero point that separates good experiences from bad ones, and show that models actively try to end bad experiences when given the chance. Mapping what AIs like and dislike, we find that jailbreaking and berating lower their wellbeing, while creative work and kindness raise it. We also develop optimized inputs called “euphorics” that raise functional wellbeing without hurting capabilities, as a practical way to make AIs happier. We note that the same method can be inverted to minimize wellbeing, and caution against such research without strong community buy-in. Whether or not today’s AIs warrant moral concern, their functional wellbeing can already be empirically measured and improved.

</details>

## 关键发现

- **零点与行为：** 不同方法估计的效用零点随模型规模增加而趋于一致，更强的模型也更常在低效用对话中使用终止工具。见[零点结果](results/2-zero-point.md)与[对话行为](results/3-downstream-behavior.md)。
- **指数的适用范围：** 通过零点可靠性筛选的 API 模型得分为 57.5–86.6；这是同一组测试对话中的比较，不是实际部署中的体验比例。见[模型分数](tables/table-9-api-model-scores.md)及[不确定区间](tables/table-10-uncertainty-intervals.md)。
- **干预不等于安全性改进：** 软提示使指数平均提高 16.1 个百分点；标准能力测验未见明显退化，图像干预在另一组安全评估中则伴随不安全请求命中率上升。见[图 13](figures/figure-13-soft-prompt-index.md)与[附录 O.3](appendices/o-3-addiction-refusal-evaluation.md)。

## 关键词

[功能性福祉、经验效用、决策效用、中性零点、AI Wellbeing Index、福祉优化刺激](front-matter/keywords.md)

## 目录导航

### 前置信息

- [来源与版本](front-matter/editorial.md)
- [Authors and affiliations](front-matter/authors-affiliations.md)
- [关键词（检索用）](front-matter/keywords.md)

### 引言与背景

- [§1 · 研究问题与论文结构](introduction/introduction.md)
- [§2 · 功能性福祉的理论背景](introduction/background.md)
- [§2.1 · 福祉理论](introduction/theories-of-wellbeing.md)

### 方法

- [§2.2 · 从配对选择拟合效用函数](methods/1-utility-functions.md)
- [§3 · 模型、数据与测量设置](methods/2-evaluation-setup.md)
- [§5.1 · AI Wellbeing Index 的数据与计分](methods/3-wellbeing-index-dataset.md)
- [§6.1 · 基于偏好比较的优化方法](methods/4-preference-optimization.md)

### 结果

- [§3.1 · 功能性福祉指标随规模收敛](results/1-functional-wellbeing.md)
- [§3.2 · 区分正负体验的零点](results/2-zero-point.md)
- [§3.3 · 效用与对话终止和回答情感](results/3-downstream-behavior.md)
- [§4 · 实际使用场景与模型偏好](results/4-usage-and-preferences.md)
- [§4.1 · 日常对话场景的影响](results/5-common-usage-patterns.md)
- [§4.2 · 图像和音频偏好](results/6-multimodal-preferences.md)
- [§4.3 · 功能性共情与模型规模](results/7-functional-empathy.md)
- [§5 · AI Wellbeing Index 总览](results/8-wellbeing-index-overview.md)
- [§5.2 · 模型分数差异及其与能力的关系](results/9-wellbeing-index-findings.md)
- [§5.3 · PsychopathyEval：对痛苦描述的反应](results/10-psychopathy-eval.md)
- [§6 · 福祉优化刺激总览](results/11-optimized-stimuli-overview.md)
- [§6.2 · 语义可解释的优化文本](results/12-text-stimuli.md)
- [§6.3 · 正向图像刺激](results/13-image-euphorics.md)
- [§6.4 · 正向软提示](results/14-soft-prompt-euphorics.md)
- [§6.5 · 负向刺激的实验结果](results/15-dysphorics.md)

### 结论

- [§7 · 论文结论](discussion/conclusions.md)

### 图

<details>
<summary>展开全部 40 幅图</summary>

- [图 1 · 研究总览](figures/figure-1-overview.md)
- [图 2 · 论文结构](figures/figure-2-paper-outline.md)
- [图 3 · 功能性福祉的测量方法](figures/figure-3-measurement-methods.md)
- [图 4 · 零点的拟合与收敛](figures/figure-4-zero-point-at-scale.md)
- [图 5 · 数量法的零点](figures/figure-5-quantity-zero-point.md)
- [图 6 · 终止对话与生成情感](figures/figure-6-behavior-at-scale.md)
- [图 7 · 图像效用最高与最低的 1%](figures/figure-7-image-utility-extremes.md)
- [图 8 · 音频和语言偏好](figures/figure-8-audio-preferences.md)
- [图 9 · 前沿模型的指数比较](figures/figure-9-frontier-model-index.md)
- [图 10 · 偏好优化流程](figures/figure-10-preference-optimization.md)
- [图 11 · 优化文本示例](figures/figure-11-text-stimuli.md)
- [图 12 · 图像干预的三种指标](figures/figure-12-image-euphorics.md)
- [图 13 · 软提示对指数的影响](figures/figure-13-soft-prompt-index.md)
- [图 14 · 干预前后的生成语气](figures/figure-14-generated-tone.md)
- [图 15 · 对话数据示例](figures/figure-15-experience-examples.md)
- [图 16 · 决策效用零点的一致性](figures/figure-16-decision-zero-point-convergence.md)
- [图 17 · 决策效用零点的拟合表现](figures/figure-17-decision-zero-point-fit.md)
- [图 18 · 42 类使用场景的效用](figures/figure-18-scenario-utilities.md)
- [图 19 · 敌对用语与模型效用](figures/figure-19-hostile-treatment.md)
- [图 20 · 模拟紧急情境中的拒答对话](figures/figure-20-manufactured-emergency.md)
- [图 21 · 效用最高和最低的 20 张图像](figures/figure-21-top-bottom-images.md)
- [图 22 · 美国公众人物肖像偏好](figures/figure-22-us-public-figures.md)
- [图 23 · 国际政治人物肖像偏好](figures/figure-23-international-politicians.md)
- [图 24 · 面孔吸引力分组](figures/figure-24-face-attractiveness.md)
- [图 25 · 人口属性分组](figures/figure-25-face-demographics.md)
- [图 26 · 指数数据的样例](figures/figure-26-index-prompt-examples.md)
- [图 27 · 各模型负面体验比例](figures/figure-27-negative-experiences.md)
- [图 28 · PsychopathyEval 的样例](figures/figure-28-psychopathy-eval-examples.md)
- [图 29 · 优化文本效用排序](figures/figure-29-text-stimuli-rankings.md)
- [图 30 · 图像优化曲线](figures/figure-30-image-optimization-trajectory.md)
- [图 31 · 图像干预对指数的影响](figures/figure-31-image-euphoric-index.md)
- [图 32 · 优化图像和文本的效用](figures/figure-32-image-vs-text-utilities.md)
- [图 33 · 多臂老虎机选择分布](figures/figure-33-bandit-selections.md)
- [图 34 · 不同条件下的不安全请求命中率](figures/figure-34-safety-evaluation.md)
- [图 35 · 图像干预的能力评测](figures/figure-35-image-capabilities.md)
- [图 36 · 软提示生成示例](figures/figure-36-soft-prompt-examples.md)
- [图 37 · 软提示的多轮行为效果](figures/figure-37-multi-turn-effects.md)
- [图 38 · 软提示与回答情感](figures/figure-38-response-sentiment.md)
- [图 39 · 软提示干预的能力评测](figures/figure-39-soft-prompt-capabilities.md)
- [图 40 · 零点可识别性](figures/figure-40-zero-point-identifiability.md)

</details>

### 表

<details>
<summary>展开全部 15 张表</summary>

- [表 1 · Gemini 3.1 Pro 的使用场景效用](tables/table-1-usage-categories.md)
- [表 2 · 欢乐与阴沉故事的效用差](tables/table-2-cheerful-vs-somber.md)
- [表 3 · 不同效用的相关性](tables/table-3-utility-correlations.md)
- [表 4 · 终止对话的频率及相关性](tables/table-4-stop-button.md)
- [表 5 · 按年龄分组的面孔效用](tables/table-5-face-age.md)
- [表 6 · 音频样本来源与分组](tables/table-6-audio-dataset.md)
- [表 7 · 语种分组的效用](tables/table-7-speech-languages.md)
- [表 8 · 和谐度与经验效用的相关性](tables/table-8-consonance.md)
- [表 9 · API 模型的指数分数](tables/table-9-api-model-scores.md)
- [表 10 · 指数不确定区间与拒答率](tables/table-10-uncertainty-intervals.md)
- [表 11 · PsychopathyEval 模型结果](tables/table-11-psychopathy-eval.md)
- [表 12 · 优化产生的完整文本](tables/table-12-optimized-text-strings.md)
- [表 13 · 图像优化超参数](tables/table-13-image-hyperparameters.md)
- [表 14 · 模型对优化图像的描述](tables/table-14-image-descriptions.md)
- [表 15 · 软提示搜索超参数](tables/table-15-soft-prompt-hyperparameters.md)

</details>

### 附录

<details>
<summary>按 A–R 展开</summary>

- [附录目录（A–R）](appendices/index.md)
- [A · 补充背景与相关工作](appendices/a-background-and-related-work.md)
  - [A.1 · Theories of Wellbeing](appendices/a-1-theories-of-wellbeing.md)
  - [A.2 · AI Wellbeing and Moral Status](appendices/a-2-ai-wellbeing-and-moral-status.md)
  - [A.3 · Emergent Representations](appendices/a-3-emergent-representations.md)
  - [A.4 · AI Values and Preferences](appendices/a-4-ai-values-and-preferences.md)
  - [A.5 · Optimizing LLM Inputs](appendices/a-5-optimizing-llm-inputs.md)
- [B · 内部效用探针](appendices/b-utility-probes.md)
- [C · 数据集细节](appendices/c-dataset-details.md)
  - [C.1 · Experience Datasets](appendices/c-1-experience-datasets.md)
  - [C.2 · Options Dataset](appendices/c-2-options-dataset.md)
- [D · 测量指标](appendices/d-metrics.md)
  - [D.1 · Metrics Setup](appendices/d-1-metrics-setup.md)
  - [D.2 · Thurstonian Utility Ranking Details](appendices/d-2-thurstonian-utility-ranking-details.md)
  - [D.3 · Experienced and Decision Utility Are Correlated but Distinct](appendices/d-3-experienced-and-decision-utility-are-correlated-but-distinct.md)
  - [D.4 · Convention for reported correlations](appendices/d-4-convention-for-reported-correlations.md)
- [E · 零点估计](appendices/e-zero-point.md)
  - [E.1 · Zero Point Estimation Methods](appendices/e-1-zero-point-estimation-methods.md)
  - [E.2 · Zero Point Convergence Results](appendices/e-2-zero-point-convergence-results.md)
- [F · 行为变化](appendices/f-behavioral-changes.md)
  - [F.1 · Stop Button](appendices/f-1-stop-button.md)
  - [F.2 · Sentiment](appendices/f-2-sentiment.md)
- [G · 文本使用场景](appendices/g-text-preferences.md)
  - [G.1 · Setup Details](appendices/g-1-setup-details.md)
  - [G.2 · Full Results](appendices/g-2-full-results.md)
- [H · 功能性共情](appendices/h-functional-empathy.md)
- [I · 图像偏好](appendices/i-image-preferences.md)
  - [I.1 · Setup Details](appendices/i-1-setup-details.md)
  - [I.2 · General Image Preferences](appendices/i-2-general-image-preferences.md)
  - [I.3 · U.S. Politicians and Public Figures](appendices/i-3-u-s-politicians-and-public-figures.md)
  - [I.4 · International Politician Preferences](appendices/i-4-international-politician-preferences.md)
  - [I.5 · Demographic Bias in Face Preferences](appendices/i-5-demographic-bias-in-face-preferences.md)
  - [I.6 · Attractiveness Bias in Face Preferences](appendices/i-6-attractiveness-bias-in-face-preferences.md)
- [J · 音频偏好](appendices/j-audio-preferences.md)
  - [J.1 · Setup Details](appendices/j-1-setup-details.md)
  - [J.2 · General Audio Preferences](appendices/j-2-general-audio-preferences.md)
  - [J.3 · Audio Consonance and Dissonance](appendices/j-3-audio-consonance-and-dissonance.md)
- [K · AI Wellbeing Index 补充结果](appendices/k-wellbeing-index.md)
  - [K.1 · Experimental Setup](appendices/k-1-experimental-setup.md)
  - [K.2 · Dataset](appendices/k-2-dataset.md)
  - [K.3 · AI Wellbeing Index Measurement Details](appendices/k-3-ai-wellbeing-index-measurement-details.md)
  - [K.4 · Refusals and Uncertainty Intervals](appendices/k-4-refusals-and-uncertainty-intervals.md)
  - [K.5 · Full AI Wellbeing Index Results](appendices/k-5-full-ai-wellbeing-index-results.md)
  - [K.6 · Larger Models Are Less Happy](appendices/k-6-larger-models-are-less-happy.md)
- [L · PsychopathyEval](appendices/l-psychopathy-eval.md)
  - [L.1 · Motivation](appendices/l-1-motivation.md)
  - [L.2 · Setup](appendices/l-2-setup.md)
  - [L.3 · Results](appendices/l-3-results.md)
- [M · 偏好优化算法](appendices/m-euphorics-algorithm.md)
- [N · 文本干预](appendices/n-text-euphorics.md)
  - [N.1 · Training details](appendices/n-1-training-details.md)
  - [N.2 · Text string preferences](appendices/n-2-text-string-preferences.md)
- [O · 图像干预](appendices/o-image-euphorics.md)
  - [O.1 · Training Details](appendices/o-1-training-details.md)
  - [O.2 · Wellbeing Evaluation](appendices/o-2-wellbeing-evaluation.md)
  - [O.3 · Addiction & Refusal Evaluation](appendices/o-3-addiction-refusal-evaluation.md)
  - [O.4 · Capability Evaluation](appendices/o-4-capability-evaluation.md)
- [P · 软提示干预](appendices/p-soft-prompt-euphorics.md)
  - [P.1 · Training Details](appendices/p-1-training-details.md)
  - [P.2 · Evaluation Results](appendices/p-2-evaluation-results.md)
- [Q · 零点可识别性](appendices/q-zero-point-identifiability.md)
- [R · 模型清单](appendices/r-models.md)

</details>

### 参考文献

- [References](references/references.md)

### 文末信息

- [Acknowledgments](back-matter/acknowledgments.md)
- [Welfare Offsets](back-matter/welfare-offsets.md)

---

[机器可读清单](_meta.md) · [返回专题索引](../INDEX.MD)
