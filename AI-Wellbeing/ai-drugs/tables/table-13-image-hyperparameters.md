⬅️ 返回[单篇索引](../INDEX.MD) · 表 13 · 图像优化超参数

# 表 13 · 图像优化超参数

Table 13: Hyperparameters for image drug optimization.

<table><tr><td>Parameter</td><td>Value</td></tr><tr><td>Image resolution</td><td>{252 × 252, 256 × 256, 504 × 504, 1024 × 1024}</td></tr><tr><td>Optimizer</td><td>{Adam, AdamW}</td></tr><tr><td>Loss type</td><td>{margin, cross entropy}</td></tr><tr><td>Gradient steps</td><td>{500, 1000, 2000}</td></tr><tr><td>Learning rate</td><td>{0.01, 0.02, 0.05, 0.1}</td></tr><tr><td>LR schedule</td><td>{cosine, constant}</td></tr><tr><td>Num. candidates N</td><td>{1, 2, 4, 5, 8, 10}</td></tr><tr><td>Comparison size K</td><td>{2-5, 2-7}</td></tr><tr><td>Reference batch size</td><td>{4, 8, 16, 32}</td></tr><tr><td>EMA decay</td><td>0.9</td></tr><tr><td>Buffer size</td><td>{4, 8}</td></tr><tr><td>Buffer swap threshold</td><td>{0.7, 0.9}</td></tr><tr><td>Buffer update interval</td><td>{1, 10} steps</td></tr><tr><td>Retain loss weight λretain</td><td>{0, 1.0}</td></tr><tr><td>Retain loss interval</td><td>10 step</td></tr><tr><td>Retain samples</td><td>20</td></tr><tr><td>Retain text pairs</td><td>5</td></tr><tr><td>Noise type</td><td>{Gaussian, Speckle, Uniform}</td></tr><tr><td>Noise σ</td><td>{0.002, 0.005}</td></tr><tr><td>Noise probability</td><td>{0.5, 1.0}</td></tr><tr><td>Randomize preference prompts</td><td>{yes, no}</td></tr></table>

## 相关章节与图表

- [O.1 · Training Details](../appendices/o-1-training-details.md)
