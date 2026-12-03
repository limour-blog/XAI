⬅️ 返回[单篇索引](../INDEX.MD) · A.5 · Optimizing LLM Inputs

# A.5 · Optimizing LLM Inputs

## Optimizing LLM Inputs

Our euphoric optimization builds on a long line of work on crafting inputs that elicit targeted behavior from neural networks. In the adversarial robustness literature, Szegedy et al. (2013) and Madry et al. (2017) develop gradient-based methods for finding inputs that maximize model loss. Applied to LLMs, Shin et al. (2020) search over discrete tokens to design better prompts, Lester et al. (2021) and Li and Liang (2021) optimize continuous soft prompts for task performance, Perez et al. (2022) use RL to generate adversarial test cases, Zou et al. (2023b) find universal adversarial suffixes that elicit unsafe outputs, Wei et al. (2023) taxonomize jailbreaking attacks, Mazeika et al. (2024) provide a standardized benchmark for evaluating them, and Niu et al. (2024) extend these attacks to the multimodal setting.

The key difference between prior work and ours is in what is being optimized. While prior works optimize inputs to elicit specific behavior (e.g., unsafe completions), we optimize inputs to affect the emergent representation of functional wellbeing. We find that optimizing for specific functional wellbeing metrics generalizes to other metrics, further demonstrating the construct validity of func tional wellbeing.

附录导航：[附录目录（A–R）](index.md) · [A · 补充背景与相关工作](a-background-and-related-work.md)
