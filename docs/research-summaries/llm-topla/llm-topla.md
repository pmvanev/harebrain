![LLM-TOPLA glyph: three models whose failures fall on different questions feed a trained combiner, which emits one answer.](images/glyph.svg)

# LLM-TOPLA, *pruned*

*Cliff notes on Tekin, Ilhan, Huang, Hu & Liu (Georgia Institute of Technology, Findings of EMNLP 2024), "LLM-TOPLA: Efficient LLM Ensemble by Maximising Diversity". The paper scores a team of models by how rarely its members fail on the same question, prunes the pool with that score, and trains a small model to merge the answers. For harebrain it supplies a way to choose which brains share a chart, and a price list for combining them.*

---

## Three parts, and only one is free of training

Given a pool of open models, which ones should you run, and how do you turn their conflicting answers into one? LLM-TOPLA answers in three steps.

1. **Focal diversity** scores a team by how much its members' errors overlap.
2. **Ensemble pruning** searches the possible teams for the best score.
3. **Learn-to-ensemble** trains a combiner on the chosen team's outputs.

![Pipeline: a pool of eight or six models feeds a pruning step that scores teams by focal diversity, plus validation accuracy where available. The chosen team feeds one of two trained combiners: TOPLA-Weighted, a small MLP reading answer probabilities, or TOPLA-Summary, a 149-million-parameter sequence-to-sequence model reading all answers. Labelled examples from the target task feed both stages.](images/fig-02-pipeline.svg)
*The whole method. Pruning fits no weights, but it still needs labelled validation questions, because you cannot count failures without knowing the right answers.*

The pool holds eight models: Phi-2, Gemma-2b and 7b, Mistral-7b, Llama-7b, 13b, and 70b, and Mixtral-8x7b. This is not a small-model result. Every team the paper reports includes Mixtral, and four of the five include Llama-70b.

## Focal diversity: count the shared failures

Take each team member in turn as the *focal* model. Look only at the validation questions it got wrong, and ask how often its teammates were wrong too. The score for that member is `1 − P(2)/P(1)`, where `P(1)` is the chance that one randomly chosen member fails and `P(2)` is the chance that two do. Average over the members and you have the team's focal diversity: 0 when the members always fail together, and 1 when no two ever do.

![Three teams of three models, each model wrong on two of six questions. When all three fail together focal diversity is 0 and majority vote gets 4 of 6. When failures overlap in pairs focal diversity is 0.5 and the vote gets 3 of 6. When no failures are shared focal diversity is 1 and the vote gets 6 of 6.](images/fig-01-focal-diversity.svg)
*Our worked example of the paper's Equation 10, with a vote counted as correct when at least two of three members are right. Each model alone scores 4 of 6 in every team.*

The metric looks at outcomes, not at pedigree. Different vendors, sizes, or architectures earn nothing unless the failures land on different questions. That is the right thing to measure, but the middle team shows its limit: the members are more diverse than the first team, and a majority vote does *worse*, because the overlaps fall in pairs and outvote the one model that was right. Diversity creates the opportunity, and the combiner has to take it.

The paper plots focal diversity against team performance for every possible team. The strength of the link depends on the task:

| Benchmark | Pearson correlation | Team metric |
|---|---|---|
| GSM8k (math word problems) | 0.88 | plurality-vote accuracy |
| SearchQA (trivia, closed book) | 0.86 | exact match |
| XSum (one-sentence summaries) | 0.59 | ROUGE-L |
| MMLU (multiple choice) | 0.27 | plurality-vote accuracy |

*From the paper's Figures 3 and 6.*

These are correlations across teams of different sizes and different member accuracy, and the paper controls for neither. Accuracy matters here because it leaks into the metric: if members failed independently, a lower error rate alone would raise the score. A high focal diversity can partly mean "these are good models".

## Pruning: smaller teams, with an unanswered question

A pool of `N` models has `2^N − N − 1` possible teams, so the authors search with a genetic algorithm. For 15 models it takes 41.8 seconds against 508.99 for brute force. That is about 12 times faster, not the "5 orders of magnitude" the text claims.

The useful finding is that small teams suffice. The authors report several teams of two to four models that beat the full team of eight. With the trained combiners, pruning helps on MMLU and GSM8k and roughly matches the full pool on SearchQA and XSum, so at worst you pay for fewer models and lose nothing much.

> **What the paper does not show.** On MMLU, GSM8k, and SearchQA, the team that pruning picks is exactly the three models with the best individual scores in the paper's own tables. The search score for MMLU and GSM8k is also 40% validation accuracy. There is no "just take the top three" baseline, and no random-team baseline, so the experiments cannot separate choosing for diversity from choosing for quality. XSum is the exception: its team keeps Mixtral, the weakest of the listed models on all three ROUGE scores, and drops Mistral-7b.

## The combiner is trained, and training is the bill

Both combiners learn from labelled examples of the target task. Neither is a prompt.

| | TOPLA-Weighted | TOPLA-Summary |
|---|---|---|
| **What it is** | MLP, two hidden layers of 100 units | Longformer encoder-decoder, 149M parameters, initialized from BART |
| **What it reads** | each model's probabilities over the answers, or answer frequencies over `K` passes | the question plus every model's full answer |
| **What it can answer** | multiple choice and short exact answers | all three task types, including free text |
| **Reported training time** | 20.17 seconds (GSM8k) | 2.41 hours (XSum) |
| **Reported inference time** | 0.023 seconds (GSM8k) | 2.1 seconds (XSum) |

The training data came from the benchmarks: 7,472 GSM8k training questions, 20,000 SearchQA questions, and 40,000 XSum articles. MMLU has no training set, so the authors split its 14,042 questions 70/30, and averaged 20 repeats. Generating the training inputs also means running every team member over all of those examples, and the reported training times do not say whether they include that work.

The authors list the need for labels as a limitation, but say that even a small share of the data beats the best base model. Their Figure 5 supports that for SearchQA and XSum. It does not for MMLU, where every point below the full training set sits under Mixtral's 64.82%, nor for GSM8k at 5% and 10% of the data, where the points sit under Mixtral's 71.16%.

The MLP's input width is fixed by the number of models and answers, so changing the roster means training again. The paper does not test whether a combiner trained on one task works on another.

## What was compared

| Benchmark | Best single model | LLM-TOPLA | Gain |
|---|---|---|---|
| MMLU, leaderboard probabilities | 70.53 (Mixtral) | 72.77 | +2.24 |
| MMLU, answers through an API | 64.82 (Mixtral) | 65.75 | +0.93 |
| GSM8k, 1 pass | 60.83 (Mixtral) | 66.82 | +5.99 |
| GSM8k, 10 passes | 71.16 (Mixtral) | 79.01 | +7.85 |
| BBH, five-model team | 44.55 (Phi-2) | 54.05 | +9.50 |
| ARC Challenge, five-model team | 63.29 (Mixtral) | 64.19 | +0.90 |
| SearchQA, F1 | 16.04 (Mixtral) | 48.13 | +32.09 |
| XSum, ROUGE-1 | 26.46 (Llama-70b) | 54.32 | +27.86 |

*From Tables 2, 3, and 7. Accuracy in percent for the first six rows.*

Against other ensembles (Table 4), LLM-TOPLA scores 79.01 on GSM8k. More Agents reaches 77.00, majority voting over all eight models 72.31, and LLM-Blender 40.41. The voting methods use no labelled data, so part of LLM-TOPLA's margin is bought with supervision they did not have.

The two largest gains need care, because the base models were prompted without training while the combiner was fitted to each benchmark's answer style. The paper's own control removes the base models and fine-tunes the Longformer alone:

- **On XSum the control nearly wins.** It reaches 51.36 ROUGE-1 against 54.32 for the full method. Of the 27.86-point gain, the ensemble accounts for about 3. The rest is fine-tuning.
- **On SearchQA the ensemble is essential.** The control gets 16.39 F1 against 48.13. Even so, the authors note that base models often bury the answer in extra words, so some of the gain is extraction. No run trains the combiner on *one* model's output, which would tell the two apart.

The abstract's headline figures, 3.9 times the F1 on SearchQA and "more than 38" on XSum ROUGE-1, do not match Table 3, which gives about 3 times and 27.86 points over the best base model. Quote the tables.

## Five copies of one model, or five models?

The paper never runs this test. There is no arm with the same trained combiner over five samples of one model, and no comparison at an equal number of calls. What it does have is suggestive, and it cuts both ways.

![Bar chart of GSM8k accuracy. Mixtral with one pass 60.83; three models with one pass and a trained combiner 66.82; Mixtral with ten passes 71.16; majority vote of eight models 72.31; More Agents with Llama-70b only 77.00; three models with ten passes and a trained combiner 79.01.](images/fig-03-copies-vs-models.svg)
*GSM8k results from Tables 2 and 4, regrouped by us. We read the single model ID beside each More Agents row as "one model, sampled repeatedly". The paper does not give the sample count.*

**Measured.** Repetition is worth a lot on GSM8k. Ten passes lift Mixtral by 10.33 points and Gemma-7b by 17.13. One model repeated (77.00) beats a plain vote across eight different models (72.31), a pool that includes several weak members. On MMLU the lever vanishes: the authors saw the API return the same answer on every pass, so repetition had nothing to add.

**Inferred.** We draw three conclusions the paper does not test.

- **Identical answers are one answer.** Copies that always fail together score 0 on focal diversity by definition. Five deterministic copies are one model at five times the cost.
- **Sampled copies are a partial hedge.** Sampling fixes errors that vary from run to run, which is why it works on multi-step arithmetic. It should not fix what the model consistently gets wrong, because every copy shares that gap. Different models can cover it, if their gaps differ.
- **Five different models are not automatically better.** Adding weak members and taking a plain vote can lose to repeating one good model. The case for variety needs members of comparable quality, failures that fall in different places, and a combiner that can side with a minority.

So the honest rule is to measure it. Run the candidates on a labelled sample, compute focal diversity for five samples of the best model and for the five-model team, and compare both at the same number of calls.

## Where this sits in the harebrain hypothesis

The harebrain thesis is `harebrain = fast LLM brain × structured game-AI cage`. LLM-TOPLA is about the left-hand factor: what to put in the brain slot when you run several small models instead of one large one. It has almost no cage. The flow is fixed, every member runs on every question, and nothing checks the answer.

![Two-column mapping: LLM-TOPLA constructs on the left in oxblood; harebrain constructs on the right in blueprint; dashed lines between matched pairs.](images/fig-04-mapping.svg)
*The paper staffs the leaves. The chart decides when to call them and what to do with the result.*

| LLM-TOPLA | harebrain |
|---|---|
| Pool of N base models | orthogonal regions, one brain in each |
| Model outputs, `K` passes each | typed slots on the blackboard |
| Focal diversity on validation failures | a team score computed from the ledger |
| Genetic-algorithm pruning | slow-clock authoring: choose the roster offline |
| TOPLA-Weighted | a host import that returns one label |
| TOPLA-Summary | another brain, whose free text needs a guard |
| Labelled examples per task | the cost of a trained seam |

### What the paper gives harebrain

- **A number for "decorrelated".** [CollabEval](../collabeval/collabeval.md) led us to say that panelists should be distinct models. Focal diversity turns that slogan into a measurement, and a harebrain ledger that records pass or fail per model per task already holds the inputs. It also softens the slogan: the test is whether failures overlap, not whether the names differ.
- **A combiner that fits the seam.** TOPLA-Weighted takes a few probabilities and returns a choice. That is the shape of an MPL host import: a typed value in, a verdict out, and the chart routes on it. TOPLA-Summary writes new text, so it can introduce an error no member made, and it belongs behind a guard like any other brain.
- **A reason to keep the roster small.** Teams of three or four matched or beat the full pool. Fewer regions under the chart mean fewer calls and less to reconcile.

### What harebrain pushes that the paper doesn't

- **Escalate instead of always polling.** LLM-TOPLA calls every member every time, and its latency follows the slowest one. A chart can call one model, check agreement or a hard test, and wake a second only on doubt. The value of that second model is highest when it fails differently from the first, which is what focal diversity estimates.
- **Diversity as recovery, not just as voting.** This repo's own [verify-gate ablation](../../../terminal-bench/mpl_harness/findings.md) found that a sound gate changed accuracy by zero on two models: a gate rejects bad work but adds no ability to do better. A second model with different failures could supply that missing ability, by taking the retry after a rejection. That is a hypothesis. This paper tests single-answer benchmarks, not agents that act over many steps.
- **Prefer a hard check to a learned merge.** Where tests, a compiler, or an oracle exist, a team needs only one correct member and a check that recognizes it. The trained combiner earns its labels where no such check exists.

> **The trap to mark.** A trained combiner is not a sound critic. It learns which model to trust on questions like the ones it saw, and nothing warns you when the questions change or a member is upgraded. Focal diversity ages the same way, because it describes past failures on one validation set. Treat both as configuration to be re-measured on the slow clock, not as guarantees.

## What's worth taking away

- Score a team by shared failures, not by how different its members look. Focal diversity is cheap once you have labelled outcomes.
- Diversity tracked team performance strongly on GSM8k and SearchQA, and weakly on MMLU. Check it on your own task first.
- The combiner is trained per task on thousands of labelled examples. Without labels, you have the voting baselines, not LLM-TOPLA.
- Pruned teams of three or four held up against the full pool, but the paper does not show that diversity picks better teams than taking the top scorers.
- Five copies versus five models remains open. Repeating one good model is a strong baseline that any mixed team should have to beat at equal cost.

---

**Sources.** Tekin, S. F., Ilhan, F., Huang, T., Hu, S., & Liu, L. "LLM-TOPLA: Efficient LLM Ensemble by Maximising Diversity." Georgia Institute of Technology. *Findings of the Association for Computational Linguistics: EMNLP 2024*, pages 11951–11966. [ACL Anthology 2024.findings-emnlp.698](https://aclanthology.org/2024.findings-emnlp.698/) ([raw PDF in this folder](LLM-TOPLA-Efficient-LLM-Ensemble-by-Maximising-Diversity-emnlp-findings-2024.698.pdf)). The paper prints no arXiv id for itself. Code and model outputs, as linked by the authors: [github.com/git-disl/llm-topla](https://github.com/git-disl/llm-topla). Baselines: More Agents (Li et al., 2024) and LLM-Blender (Jiang et al., 2023). Related in this repo: [CollabEval](../collabeval/collabeval.md) (a mixed panel that discusses instead of training a combiner), [Multi-Agent Debate for LLM Judges](../judge-debate/judge-debate.md) (when a panel beats a majority vote), [LLM-Modulo](../llm-modulo/llm-modulo.md) (why soundness comes only from hard critics), the [verify-gate findings](../../../terminal-bench/mpl_harness/findings.md), and the [harebrain thesis](../../harebrain/harebrain.md). All diagrams above are original SVGs drawn for this page.
