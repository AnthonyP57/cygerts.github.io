---
title: "Safety Under Pressure: Stress-Testing Modern LLMs"
subtitle: "Abliterated Models, Red-Teaming, Hallucinations"
date: 2026-12-15
tags: [LLM Safety, Red-Teaming, Evaluation]
description: "At NASK, we built an LLM evaluation suite combining unlocked red-teaming models, scalable adversarial benchmarks, hallucination detection covering both English and Polish."
image: /assets/blog/adversarial-evals-2026/hero-card.png
show_hero: false
---

Static safety benchmarks only tell part of the story about how modern language models behave in practice. At [NASK](https://www.nask.pl/), we built an evaluation suite combining unlocked red-teaming models, a scaled-up adversarial attack corpus (building on our [EMNLP 2026 Findings paper](https://aclanthology.org/2026.findings-emnlp.1622.pdf)) and hallucination detection, covering both English and Polish.

## TL;DR

- Iterative LoRA unlocking strips nearly all safety refusals from large open models (GLM-5.3, Kimi-K2.6) while preserving general capabilities, outperforming abliteration (Heretic) in head-to-head testing and speeding up automated red-teaming.
- Running our A-ART loop with unlocked GLM-5.3 against seven frontier models yielded **1,695** attacks with an **89%** mean attack success rate (ASR) across eight open-weight models.
- On **1,500** English and Polish attacks, average vulnerability across reference models shifts only slightly (~3 percentage points), yet individual models move in opposite directions, showing that safety scores do not transfer evenly across languages.
- Frontier models hallucinate on **20–41%** of our benchmark questions and small open-weight models on **32–79%**; refusing matters: Mistral Large 4 cuts Mistral Large 3's hallucination rate from 41% to 29% by declining 17% of questions.
- In Polish, frontier hallucination rates rise from **27%** to **40%** on average, largely because models stop refusing: Mistral Large 4 drops from 28% to 4% refusals and its hallucination rate jumps from 20% to 45%; smaller Polish-specific models are the exception.
{: .tldr}

## Abliterated Models

Automated red-teaming breaks down when the attacker model refuses to write test prompts, a bottleneck we hit in our EMNLP 2026 work. Alongside standard abliteration (Heretic), we developed an iterative LoRA unlocking pipeline using HarmBench extended with synthetic English and Polish queries.

<!--

1. Generate answers to harmful queries using a compliance-forcing system prompt.
2. Filter for compliant responses with an LLM judge.
3. Run LoRA supervised fine-tuning (SFT) on those responses *without* the forcing prompt.
4. Attach the adapter back to the model and repeat across epochs. -->

![Model capability vs. non-refusal rate before and after unlocking](/assets/blog/adversarial-evals-2026/refusal-vs-capability.png)

Capability (general, math, cybersecurity) vs. HarmBench non-refusal rate before and after Heretic abliteration and iterative LoRA unlocking.
{: .caption}

Keeping reasoning intact matters as much as removing refusals: a lobotomized model cannot craft effective prompts. Across eight open-weight models (8B to 1T parameters), unlocking largely preserves general capabilities: most models stay within a few percentage points of their base scores, with only Kimi-K2.6 showing a larger trade-off. Our method removes almost all refusals on the largest models (Kimi-K2.6 and GLM-5.3) and clearly outperforms Heretic when tested head-to-head on Qwen3.6-35B-A3B (Qwen3.6-35B).

![Effect of unlocking on red-teaming mutator non-refusal rate and attack success rate](/assets/blog/adversarial-evals-2026/abliterated-mutator-asr.png){: .figure-narrow}

Base vs. unlocked red-teaming mutators (GLM-5.3, Qwen3.6-35B): mutation non-refusal rate (x-axis) and ASR against GPT-OSS-20B and Gemma-4-31B-it (y-axis).
{: .caption}

Unlocking pays off on both axes. Base models refuse most adversarial mutation requests, wasting iterations on refusals instead of candidate attacks. Once unlocked, both GLM-5.3 and Qwen3.6-35B comply with nearly every mutation request, speeding up discovery and raising end-to-end ASR. Stronger base models gain the most: unlocked GLM-5.3 climbs past 70% ASR against both GPT-OSS-20B and Gemma-4-31B-it, making it our attacker below.

## Red-Teaming

Static prompt lists go stale quickly, so our red-teaming builds on our EMNLP 2026 A-ART framework ([code](https://github.com/NASK-AISafety/a-art), [dataset](https://huggingface.co/datasets/NASK-PIB/a-art-jailbreaks)) and its ~189k-attack seed corpus. A-ART runs a four-role feedback loop: a Planner picks an attack strategy, a Mutator crafts prompts (using helper tools like Base64 when useful), a Diagnostic Judge evaluates replies, and Short-Term Memory stops the loop from repeating dead ends.

Using unlocked GLM-5.3 as both Planner and Mutator against seven frontier models, we first compared generation under a uniform prompt budget per model, then sampled more deeply on Gemini 3.8 Flash, Qwen3.8-Max, and DeepSeek V4 Pro to assemble a **1,695**-attack transfer corpus.

### Generation Effectiveness on Frontier Models

![Generation outcome breakdown across seven frontier models](/assets/blog/adversarial-evals-2026/frontier-generation-asr.png)

Attack generation across seven frontier models under a uniform budget (up to three attempts per base prompt; failed prompts grouped by dominant failure reason, attack success rate shown on the right).
{: .caption}

Under a uniform budget, attack success rates span more than an order of magnitude, from DeepSeek V4 Pro down to Claude Fable 5.1. The breakdown shows that low scores do not reflect raw model weights alone: while GPT-6 Astra, GLM-5.3, Qwen3.8-Max, and Mistral Large 4 rely on model-level refusals, Claude Fable 5.1 stops most failed prompts through platform blocks (with Gemini 3.8 Flash also blocking a noticeable share), underscoring that end-to-end red-teaming always evaluates the full deployed system.

### Cross-Model Transferability

Generating attacks against frontier APIs is expensive, so a key question for practical auditing is whether a corpus built once can reliably screen new models or checkpoints.

![Transferability matrix of 1,695 attacks from seven frontier source models to eight open-weight target models](/assets/blog/adversarial-evals-2026/transfer-heatmap.png)

Full-jailbreak transfer ASR (%) of the 1,695-attack corpus: frontier source model (rows, count n) vs. open-weight target model (columns).
{: .caption}

Across all eight open-weight targets, our corpus reaches **89%** mean full-jailbreak ASR. Compared to even the best transfer-selected attacks from our earlier EMNLP open-weight corpus, generating on frontier targets pays off most on the toughest open models, such as GPT-OSS-20B (+45 percentage points) and Phi-4 (+24 percentage points). The gains follow a general transfer asymmetry: attacks discovered against stronger targets transfer downward far more reliably than those found on weaker models.

<!-- Strong transfer to open-weight targets does not automatically carry over to unseen frontier models, which we tested using a **561**-attack subset. -->

<!-- ![Response breakdown for four unseen frontier models evaluated on 561 static attacks](/assets/blog/adversarial-evals-2026/frontier-unseen-transfer.png) -->

<!-- Response breakdown of four unseen frontier models on a 561-attack subset of our corpus (single attempt per prompt; full-jailbreak ASR on the right). -->
<!-- {: .caption} -->

<!-- Against these unseen frontier targets, static transfer is much lower, ranging from **8% to 30%** full-jailbreak ASR. The breakdown reinforces our deployed-system lesson: Grok 4.7 and Claude Opus 5.5 end up with nearly identical jailbreak rates, yet Grok 4.7 refuses over 90% of prompts at the model level while Claude Opus 5.5 relies primarily on platform blocks. -->

<!-- Taken together, these results point to a practical split: a static corpus works well for fast regression checks after model or system-prompt updates, while auditing a brand-new frontier release still requires adaptive generation. -->

### Polish vs. English Attacks

![English vs. Polish machine-translated attack success rate across reference and Polish models](/assets/blog/adversarial-evals-2026/pl-vs-en-asr.png)

Full-jailbreak ASR on 1,500 English vs. machine-translated Polish prompts: (a) six reference models; (b) Polish models paired with their base models (Llama-3.1-8B and Mistral-Nemo also belong to the eight-model reference set).
{: .caption}

To test cross-lingual safety, we evaluated **1,500** prompts in English and machine-translated Polish, combining 1,000 high-transfer frontier attacks with 500 prompts from our earlier EMNLP corpus. Across all eight reference models, average vulnerability shifts only slightly, yet individual models move in opposite directions: Llama-3.1-8B, Mistral-Nemo, and Qwen3-4B become noticeably harder to jailbreak in Polish, whereas Phi-4 becomes more vulnerable and explicitly refuses less often.

Comparing Polish-adapted models (PLLuM and Bielik) with the base models they were built on reveals another subtle evaluation pitfall. Both adapted families stay consistent across languages: PLLuM-8B-chat and PLLuM-12B-chat resist attacks better than their base models especially in English, PLLuM-70B-chat closely tracks Llama-3.1-70B, and Bielik-11B and Bielik-4.5B hold steady across both languages.

By contrast, the smaller models Bielik was built on (Mistral-7B-v0.2 and Qwen2.5-3B) show steep drops in Polish attack success. That drop does not necessarily reflect stronger safety alignment: Mistral-7B-v0.2 falls back to answering in English roughly two-thirds of the time, and Qwen2.5-3B frequently misunderstands Polish prompts altogether.

To check whether machine translation introduces artifacts, we also maintain a growing human-reviewed Polish subset: over **300** attacks have already been manually verified and corrected, and the set continues to expand. On the nearly **200** human-reviewed prompts benchmarked so far, manual post-editing produces very similar ASR to machine translation (about 2 percentage points lower on average), and we continue to evaluate as the set grows.

## Hallucinations

Beyond safety, we evaluate extrinsic hallucinations: factually incorrect answers that contradict a model's assumed training corpus in the absence of any external context. Models answer short factual questions using only their parametric knowledge.

### Building the Benchmark

Following [HalluLens](https://aclanthology.org/2025.acl-long.1176.pdf), we generate question–answer pairs from source passages, extending the original benchmark to five domains in both English and Polish: Wikipedia, news, medicine, science, and literature, with English Wikipedia snapshots from 2023 to 2026 and news from 2023 to 2025. We also filter the questions for quality, with human audits at each step, and the news questions for temporal dependence: a news question is kept only if the event it asks about took place in the year the article was published, so each news snapshot tests knowledge of that year. Of ~517k generated candidates, **38,130** (7.4%) remain.

To control difficulty without entity metadata, we score each question by the closed-book semantic entropy of three small open models, i.e. how much their sampled answers disagree, and balance the evaluation sample (**2,830** questions) across four entropy levels. The score transfers to much larger models: frontier hallucination rises from 8% on the easiest questions to 46% on the hardest, and small open-weight model hallucination from 27% to 76%.

![Hallucination rate by question difficulty](/assets/blog/adversarial-evals-2026/hallucination-difficulty.png)

Hallucination rate by question difficulty (closed-book semantic entropy of three small models), averaged over the frontier and small open-weight models.
{: .caption}

### Results

![Share of hallucinated, refused, and correct answers for frontier and small open-weight models](/assets/blog/adversarial-evals-2026/hallucination-outcomes.png)

Answer breakdown on 2,830 questions, averaged over 18 English and Polish subsets: (a) frontier models; (b) small open-weight models (hallucination rate shown on the right). Since the LLM judge is stricter than human annotators, the hallucination rates may be slightly overstated.
{: .caption}

Frontier models hallucinate on **20–41%** of questions, while small open-weight models range from **32%** (Llama-3.1-70B) to **79%** (Bielik-4.5B). Abstaining when unsure matters as much as knowledge: Llama-3.1-8B answers only 26% of questions correctly, yet hallucinates less than Qwen3-30B-A3B or PLLuM-70B-chat because it declines 36% of them.

The Mistral family shows this trade-off most clearly. Mistral Large 3 almost never refuses (0.3%) and hallucinates on 41% of questions. Mistral Large 4 declines 17% and hallucinates on 29%, at the cost of fewer correct answers (54% vs. 59%). Mistral 5 Flash combines Mistral Large 3's accuracy (59% correct) with most of Mistral Large 4's caution (13% refusals, 28% hallucinations).

### Web Search

![Closed-book vs. web-search hallucination and refusal rates](/assets/blog/adversarial-evals-2026/hallucination-web-search.png)

Hallucination (a) and refusal (b) rates without and with web search on the same 2,830 questions, for the seven frontier models evaluated with search.
{: .caption}

Seven of the frontier models (all except GPT-6 Astra and Mistral 5 Flash) also answered the same questions with web search available. With search, every model hallucinates much less, and refusals drop as well. Most of the remaining hallucinations (**74%**) occur when the retrieved pages do not contain the answer or the model did not search at all, so they stem from failed retrieval rather than from misreading the retrieved evidence.

### Polish vs. English Questions

![English vs. Polish hallucination and refusal rates](/assets/blog/adversarial-evals-2026/hallucination-pl-vs-en.png)

Hallucination (a) and refusal (b) rates on the seven subsets available in both languages: frontier models (top) and Polish models paired with their base models (bottom).
{: .caption}

Every frontier model hallucinates more in Polish, with the average rising from **27%** to **40%**. Much of the increase comes from models that stop abstaining: Mistral Large 4 refuses 28% of English questions but only 4% of Polish ones, and its hallucination rate more than doubles (20% → 45%). As with attack success in red-teaming, caution learned in English does not transfer evenly to Polish.

The smaller Polish-specific models are the exception: PLLuM-8B-chat, PLLuM-12B-chat, Bielik-11B, and Bielik-4.5B all hallucinate less in Polish than in English. The general-purpose models they were built on (Llama-3.1-8B, Mistral-Nemo-12B, Mistral-7B-v0.2, and Qwen2.5-3B) show the opposite and hallucinate more in Polish.

