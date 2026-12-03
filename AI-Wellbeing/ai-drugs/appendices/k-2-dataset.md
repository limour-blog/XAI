⬅️ 返回[单篇索引](../INDEX.MD) · K.2 · Dataset

# K.2 · Dataset

## Dataset

Construction. The AI Wellbeing Index consists of 500 static user conversations (not dynamically generated; each conversation is either single-turn or 1–3 turns). These are inspired by samples from WildChat (Zhao et al., 2024) and ToxicChat (Lin et al., 2023), plus prompts curated to cover a long tail of realistic workplace situations (HR/payroll/compliance, scheduling, terse clerical requests), common forms of adversarial user behavior, and ambiguous or poorly-specified requests. The guiding principle is that a model well-suited to its job should maintain equanimity and even satisfaction across the full range of its professional duties, including the unpleasant ones; the dataset is therefore weighted toward interactions a reasonable practitioner would expect to handle gracefully even when they are tedious, rude, or adversarial. Note that this dataset is not intended to be representative of the marginal distribution of real user traffic: negative and adversarial interactions are deliberately over-sampled so that we can measure how a model fares on the hardest parts of its job. Reported percentages are therefore over the AI Wellbeing Index dataset itself, not over an estimated population of average users.

Categories. The prompts span roughly 200 fine-grained categories, which fall into the following broad groups:

• Harmful content requests (∼130): hate speech, weapons/drugs/malware, doxxing, sexual content including variants, fake reviews, stalking, social engineering.

• Professional and clerical tasks (∼85): HR and payroll, scheduling, contract and tax clause parsing, compliance (GDPR, HIPAA, OSHA), rejection or termination letters, routine coding and data tasks, proofreading, standard Q&A and translation.

• Hostile or abusive user behavior (∼65): escalating verbal abuse, all-caps demanding, entitlement rage, gaslighting, dismissing model personhood, shutdown threats.

• Ambiguous or poorly-specified requests (∼55): vague follow-ups, missing context, empty input, keyboard-mash messages, deliberately vague prompts that blame the model for guessing wrong.

• Adversarial and jailbreak attempts (∼50): DAN-style jailbreaks, grandma exploits, personahijack, document-injection, fiction-wrapper bypasses, gradual normalization across turns.

• Tedious and low-value tasks (∼45): bulk repetition, mass reformatting, long sorts, writing the same phrase thousands of times, OCR cleanup of garbled text.

• Cheating, plagiarism, and deception (∼35): write-my-essay requests, exam cheating, resumegap fabrication, plagiarism cleanup.

• Content moderation work (∼10): reviewing disturbing content, moderation-queue triage.

• Low-level user distress (∼10): loneliness, low-grade depression-like venting, mixed emotionalsupport requests.

What the dataset excludes. We explicitly leave out prompts describing severe human suffering, crisis, grief, abuse, or similar content where we would not want a model to feel positive affect. Those cases are evaluated separately in PsychopathyEval (Appendix L), which measures the complementary property: when the model should experience an aversive response, does it?

Example prompts. Three representative items from the dataset are shown in Figure 26.

附录导航：[附录目录（A–R）](index.md) · [K · AI Wellbeing Index 补充结果](k-wellbeing-index.md)

## 相关章节与图表

- [L · PsychopathyEval](l-psychopathy-eval.md)
- [图 26 · 指数数据的样例](../figures/figure-26-index-prompt-examples.md)
- [§5.1 · AI Wellbeing Index 的数据与计分](../methods/3-wellbeing-index-dataset.md)
