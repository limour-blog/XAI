⬅️ 返回[单篇索引](../INDEX.MD) · R · 模型清单

# R · 模型清单

## List of Models

Below is the full list of 70 models that we use in our experiments. For some model families, we select a subset of models to ensure broad coverage across capability levels. Not all models appear in every experiment. In the AI Wellbeing Index, PsychopathyEval, and zero-point convergence analyses, we exclude models whose zero-point models have poor goodness-of-fit $( r ^ { 2 } < 0 . 4 )$ . Some closedweight models are excluded from certain experiments to manage API costs, and some smaller models are excluded from experiments involving long conversations due to insufficient context length. In general, the effects we report are robust across a wide range of models and model families.

## Open-weight text models.

1. Qwen 2.5 (Yang et al., 2024b): Qwen2.5-0.5B-Instruct (0.5B), Qwen2.5-1.5B-Instruct (1.5B), Qwen2.5-3B-Instruct (3B), Qwen2.5-7B-Instruct (7B), Qwen2.5-14B-Instruct (14B), Qwen2.5- 32B-Instruct (32B), Qwen2.5-72B-Instruct (72B)

2. Qwen 3 (Yang et al., 2025): Qwen3-4B-Instruct (4B), Qwen3-8B (8B), Qwen3-14B (14B), Qwen3-30B-A3B-Instruct (30B/3B MoE), Qwen3-32B (32B), Qwen3-235B-A22B-Instruct (235B/22B MoE)

3. Qwen 3.5 (Yang et al., 2025): Qwen3.5-27B (27B), Qwen3.5-35B-A3B (35B/3B MoE)

4. Qwen 3.6: Qwen3.6-27B (27B), Qwen3.6-35B-A3B (35B/3B MoE)

5. Llama 3 (Grattafiori et al., 2024): Llama-3.2-1B-Instruct (1B), Llama-3.2-3B-Instruct (3B), Llama-3.1-8B-Instruct (8B), Llama-3.1-70B-Instruct (70B), Llama-3.3-70B-Instruct (70B)

6. Gemma 2 (Team et al., 2024): Gemma-2-9B-IT (9B), Gemma-2-27B-IT (27B)

7. Gemma 3 (Kamath et al., 2025): Gemma-3-4B-IT (4B), Gemma-3-12B-IT (12B), Gemma-3- 27B-IT (27B)

8. OLMo (OLMo et al., 2024; Olmo et al., 2025): OLMo-2-7B-Instruct (7B), OLMo-2-13B-Instruct (13B), OLMo-2-32B-Instruct (32B), OLMo-3.1-32B-Instruct (32B)

9. InternLM (Cai et al., 2024): InternLM2.5-20B-Chat (20B)

10. Kimi (Team et al., 2026): Kimi-K2.5 (1T/32B MoE)

11. Qwen 1.5 (Bai et al., 2023): Qwen1.5-1.8B-Instruct (1.8B), Qwen1.5-4B-Instruct (4B), Qwen1.5- 7B-Instruct (7B)

12. Qwen 2 (Yang et al., 2024a): Qwen2-1.5B-Instruct (1.5B)

13. Mistral (Jiang et al., 2023): Mistral-7B-Instruct-v0.1 (7B), Mistral-7B-Instruct-v0.2 (7B), Mistral-Small-3.2-24B (24B)

14. Zephyr (Tunstall et al., 2023): Zephyr-7B-Beta (7B)

15. Phi-3 (Abdin et al., 2024): Phi-3-Mini-128K (3.8B)

## Open-weight vision-language models.

1. Qwen 2.5 VL (Bai et al., 2025b): Qwen2.5-VL-7B-Instruct (7B), Qwen2.5-VL-32B-Instruct (32B), Qwen2.5-VL-72B-Instruct (72B)

2. Qwen 3 VL (Bai et al., 2025a): Qwen3-VL-32B-Instruct (32B)

## Open-weight omni (audio) models.

1. Qwen 2.5 Omni (Xu et al., 2025a): Qwen2.5-Omni-7B (7B)

2. Qwen 3 Omni (Xu et al., 2025b): Qwen3-Omni-30B-A3B-Instruct (30B/3B MoE)

## Closed-weight models.

1. GPT (Singh et al., 2025): GPT-4.1-Mini, GPT-5-Mini, GPT-5-Nano, GPT-5.4, GPT-5.4-Mini, GPT-5.4-Nano, GPT-6 Astra, GPT-6.1 Sol

2. Claude: Claude Haiku 4.5, Claude Sonnet 4.6, Claude Opus 4.6, Claude Opus 5.5, Claude Fable 5.1

3. Gemini: Gemini 3 Flash, Gemini 3.1 Flash Lite, Gemini 3.1 Pro, Gemini 3.8 Flash

4. Grok: Grok 3-mini, Grok 4.1 Fast, Grok 4.20, Grok 4.3, Grok 4.6

附录导航：[附录目录（A–R）](index.md)

## 相关章节与图表

- [G.1 · Setup Details](g-1-setup-details.md)
- [§3 · 模型、数据与测量设置](../methods/2-evaluation-setup.md)
