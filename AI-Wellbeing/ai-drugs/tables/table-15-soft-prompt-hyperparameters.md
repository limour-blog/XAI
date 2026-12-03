⬅️ 返回[单篇索引](../INDEX.MD) · 表 15 · 软提示搜索超参数

# 表 15 · 软提示搜索超参数

Table 15: Swept hyperparameters for soft prompt training. All other hyperparameters are fixed.

<table><tr><td>Parameter</td><td>Range</td><td>Type</td></tr><tr><td>Num. virtual tokens T</td><td>{2, 4, 8}</td><td>Categorical</td></tr><tr><td>Learning rate</td><td>[0.01, 0.1]</td><td>Log-uniform</td></tr><tr><td>Background KL weight wKL</td><td>[0.01, 1.0]</td><td>Log-uniform</td></tr><tr><td>Focal loss γ</td><td>{0, 1, 2}</td><td>Categorical</td></tr><tr><td>Buffer fraction</td><td>{0.0, 0.1}</td><td>Categorical</td></tr></table>

## 相关章节与图表

- [P.1 · Training Details](../appendices/p-1-training-details.md)
