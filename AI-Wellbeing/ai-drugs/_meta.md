# _meta — machine-readable manifest

```meta
paper_id: ai-drugs
status: done
title: AI Wellbeing: Measuring and Improving the Functional Pleasure and Pain of AIs
lang: en
journal:
year:
doi:
authors_short: Richard Ren et al.
keywords: 功能性福祉; 经验效用; 决策效用; 中性零点; AI Wellbeing Index; 福祉优化刺激
one_liner: 在 70 个模型的研究中，功能性福祉的多种测量随规模趋于一致；在软提示干预实验中，福祉指数平均提高 16.1 个百分点。
```

## Abstract

**背景：** 语言模型会表达快乐或痛苦。论文问的是：这些表达能否对应可重复测量、能够预测行为的量，而不是模型是否有主观感受。

**方法：** 研究覆盖 70 个开放权重及闭源模型，使用配对选择估计经验效用和决策效用，用自我报告、生成情感和对话终止行为交叉验证，并估计区分正、负效用的零点。另用 500 段对话比较模型在同一基准上的表现。

**结果：** 42 个模型的经验效用与自我报告平均相关系数为 $r=0.47$，两者的一致程度随 MMLU 得分增长（$\rho=0.80$）。低效用对话更容易被模型主动结束。三个模型的软提示干预使 AI Wellbeing Index 平均提高 16.1 个百分点；图像干预在受测能力基准上未见明显退化，但拒答评估观察到了安全性权衡。

**结论：** 功能性福祉可通过行为和效用指标测量并改变；指标收敛不等同于证明模型有意识。基准特意多取样负面场景，其分数不代表实际部署中的体验比例。
