![CTTS glyph: three different model discs feed a merge box, whose answer is scored by a pair of overlapping reward-model boxes; a return arrow asks for one more answer until the score stops rising.](images/glyph.svg)

# Collective Test-Time Scaling, *pooled*

*Cliff notes on Song, Tang, Ye, et al., "CTTS: Collective Test-Time Scaling" (arXiv 2508.03333, v2, September 2025, marked "Under Review"), which asks whether extra inference compute is better spent on more models, more critics, or both. For harebrain, it is evidence about where a multi-model cage gets its accuracy: mostly from the pool of brains, less from the critics that choose among them.*

---

## The question: more brains or more critics?

Best-of-N samples one model several times and lets one reward model pick the winner. The paper calls that *single* test-time scaling and points out two ceilings: one model has one biased answer distribution, and one reward model has one set of preferences. It then varies the two independently.

| Setting | Agents | Reward models | Best row | Mean of MBPP, MATH-500, GPQA |
|---|---|---|---|---|
| SA-SR | one, sampled repeatedly | one | Qwen2.5-72B + AceCodeRM-32B | 69.27 |
| SA-MR | one, sampled repeatedly | mixture | Qwen2.5-72B + MoR | 70.71 |
| MA-SR | ten different LLMs | one | pool + AceCodeRM-32B | 78.21 |
| MA-MR | ten different LLMs | mixture | pool + MoR (the proposed CTTS-MM) | 80.11 |

*Best rows of the paper's Table 1. MoR is the paper's Mixture of Reward Models.*

![Two-by-two grid of average accuracy. One agent and one reward model 69.27; one agent and mixed reward models 70.71; ten agents and one reward model 78.21; ten agents and mixed reward models 80.11. Adding agents gains 8.94 to 9.40 points; adding reward models gains 1.44 to 1.90. An inset gives a stronger single agent: 73.10 alone, 72.96 with one reward model, 73.80 with mixed reward models.](images/fig-01-grid.svg)
*The two axes are not equal. Going from one agent to ten is worth about nine points; going from one critic to a mixture is worth less than two.*

The paper's headline is that MA-MR wins. The more useful reading is the size of each step. The agent axis carries most of the gain, and the critic axis adds a smaller increment on top.

> **The baseline moves in the appendix.** The paper reports a 10.84-point gain over "the best performance in the SA-SR setting." That holds for Table 1's three base models. Table G adds DeepSeek-R1-Distill-Llama-70B, which scores 73.10 with no reward model at all and 72.96 in its best SA-SR row. Against that row, the gain is 7.15 points and the agent axis alone is worth 5.25. The ordering survives, but the size depends on how strong a single model you start from. For this model, adding one critic bought nothing.

## How it picks: critics first, then answers

CTTS-MM makes two selections for every question.

![CTTS-MM pipeline. The top row picks critics: a labeled question pool, the 100 nearest questions, then the best critic or blend. The bottom rows pick answers: ten models answer, the top two are merged, and the search adds one more answer at a time while the reward score rises, followed by a residual merge that is kept only if it scores higher.](images/fig-02-pipeline.svg)
*Critic selection runs on past evidence; answer selection runs on the chosen critics' scores.*

**Choosing the critics (MoR, by PRES).** The authors build a question pool from benchmark validation sets and grade every model's answer to every question in it. A reward model's *pairwise accuracy* on a question is the share of (right answer, wrong answer) pairs in which it scores the right one higher. They widen the pool of eight reward models with blends of two or three, weighted by softmax, linearly, or as a plain sum. At run time, they embed the new question, retrieve the 100 most similar pool questions, and take the single reward model or blend with the best similarity-weighted pairwise accuracy.

Selection matters more than blending. A fixed blend of the code and math reward models moved Qwen2.5-72B from 69.27 to 69.50, and the authors note that fixed blends sometimes do worse than one critic. Choosing per question reached 70.71.

**Choosing the answers (ACS).** Ten LLMs each answer once. The top two answers by reward go to an aggregator, Llama-3.3-70B-Instruct, which writes a merged answer. The search then tries adding each remaining answer, re-merges, re-scores, and keeps an addition only if the score rises. When nothing helps, it stops. A final *residual* merge combines the best answer with all ten originals and is kept only if it scores higher.

So "selecting agents" is a slight misnomer. All ten models run on every question; the search selects which *answers* to merge. It saves no generation cost, unlike a router.

## What it gains, and over what

On seven benchmarks (Table 2), CTTS-MM averages 78.84.

| Compared with | Average | CTTS-MM's lead |
|---|---|---|
| Best-of-N (N = 8, GLM-Z1-32B, Qwen2.5-Math-RM-72B) | 74.01 | +4.82 as printed |
| GLM-Z1-32B, the best single open model | 73.49 | +5.34 as printed |
| Symbolic-MoE | 72.82 | +6.02 |
| GPT-4.1 | 71.78 | +7.06 |
| Mixture-of-Agents (15 models) | 71.75 | +7.09 |
| Self-consistency (8 samples, best model per benchmark) | 71.16 | +7.68 |
| Multi-Agent Verification | 70.11 | +8.73 |
| Majority voting (15 models) | 65.50 | +13.34 |

Three conditions belong next to that table.

- **A tuned Best-of-N closes much of the gap.** When the authors pick the best model and reward model per benchmark (Table H, five benchmarks), the lead shrinks from 4.44 points over the untuned baseline (79.21 against 74.77; the table prints 4.82, the seven-benchmark figure) to 2.76. On MBPP, it is one point.
- **It does not win everywhere.** On GPQA-Diamond, it scores 64.14, behind GPT-4.1 (67.17), Qwen3-32B alone (65.15), and self-consistency (65.15). It ties self-consistency on AIME at 70.00.
- **There are no error bars.** The paper reports no repeated runs or significance tests, and sampling temperature is 0.7. The 1.90-point step from MA-SR to MA-MR is one point on MBPP's 500 test questions, or five questions.

The largest gain is on LiveCodeBench: 52.28, against 44.98 for Best-of-N and 44.70 for the best single open model. That is also where the critic machinery earns the most. In the ablation (Table 3), adding MoR to the full search lifts LiveCodeBench from 44.38 to 52.28, but MATH-500 only from 91.80 to 93.00. The paper does not say how candidates are scored when MoR is switched off, so treat those deltas as indicative.

## The critic that could not rank

The appendix holds a result the paper does not discuss. Table I gives each reward model's pairwise accuracy on validation data. Table G gives the ten-agent accuracy when each of four is the *only* critic. Put side by side, they barely track each other.

![Paired bars for four reward models. Pairwise ranking accuracy: Qwen2.5-Math-RM 82.95, AceCodeRM 79.51, Skywork-Reward-V2 74.50, LDL-Reward-Gemma-2 49.95. Final accuracy with ten agents: 77.84, 78.21, 75.97, and 77.48. A dashed line marks coin-flip ranking at 50.](images/fig-03-critic-quality.svg)
*Our juxtaposition of Tables I and G. The two averages cover different benchmark sets, so this is suggestive, not a controlled test.*

LDL-Reward-Gemma-2-27B ranks right answers over wrong ones 49.95% of the time, which is a coin flip. With it as sole critic, the pool still reaches 77.48, within a point of the best single critic. On MATH, where the mismatch in benchmarks is smallest, it ranks at 47.69% on the validation split and the system still scores 91.00.

Our reading is that much of the MA gain comes from ten different answers plus a 70B aggregator that reads them, and would largely survive a poor critic. The paper supplies neither the control that would settle it (ten agents and the same search with random scores) nor any measure of how correlated the ten models' errors are.

## What it costs

The paper reports time and dollars, but not tokens or FLOPs.

| Method | MATH-500 time | LiveCodeBench time |
|---|---|---|
| Best-of-N | 13.12 s | 16.17 s |
| Symbolic-MoE | 15.05 s | 17.76 s |
| Mixture-of-Agents | 19.54 s | 21.97 s |
| **CTTS-MM** | **20.14 s** | **22.04 s** |
| Multi-Agent Verification | 22.45 s | 24.52 s |

*Average seconds per response, from Table 4.*

That is about 1.5 and 1.4 times Best-of-N, but it is *wall-clock time with the parallel calls run in parallel*, on ten LLMs "each deployed on a server with eight A800 GPUs." It measures latency on a large cluster, not compute. The authors say plainly that multi-agent systems need more forward passes and more resources; they do not count them.

We can sketch the count from their algorithm. After the first merge, the first expansion tests eight remaining answers, the next tests seven, and so on. A question that expands three times would need ten generations, up to 22 aggregator calls, and one residual merge, with every candidate and merge scored by up to three reward models. The implementation may cap this lower: the paper sets "the number of aggregating" to 8 without defining it.

The cost plot (Figure E) puts the full system at roughly $8.50 for 93.00 on MATH-500 and a medium variant at roughly $5.20 for about 92. Those are our readings off the chart. The paper does not define the variants, the pricing, or what the dollar figure covers. The last point of accuracy is the expensive one.

## "Small" is relative

The pool is mid-sized open models: ten LLMs from 20B (InternLM2.5) to 72B (Qwen2.5), with five of them at 32B. The reward models run from 7B to 72B, and the aggregator is 70B. By our sum of Tables E and F, that is about 441B parameters of agents and 275B of critics. The case studies also quote answers from models outside the listed ten (Gemma-3, TeleChat2, and Qwen3), so the exact pool is not certain. Nothing here tests pools of 1B to 14B models. The result says *several open models can beat a flagship proprietary model on average*; it does not say *several laptop-sized models can*.

## Where this sits in the harebrain hypothesis

The harebrain thesis is `harebrain = fast LLM brain × structured game-AI cage`. CTTS is what that looks like with several brains and a bank of soft critics. The control flow is already a small chart: parallel answers, a guarded loop, an exit condition, and a merge leaf.

![Two-column mapping: CTTS-MM constructs on the left in oxblood map by dashed lines to harebrain constructs on the right in blueprint.](images/fig-04-mapping.svg)
*The search is a guarded loop over a blackboard of candidate answers.*

| CTTS-MM | harebrain |
|---|---|
| Ten LLMs answer independently | parallel regions, one brain per region |
| Mixture of reward models | a bank of soft critics |
| Per-question critic selection (PRES) | utility scoring over critics |
| Labeled question pool | each critic's track record on the blackboard |
| Add an answer only if the score rises | a guarded self-transition |
| Stop at no improvement; step cap | an exit guard plus a budget HALT |
| Llama-3.3-70B aggregator | one LLM call at a Merge leaf |
| Reward score as final authority | *replace:* a hard check first, where one exists |

### What the paper gives harebrain

- **A build order for multi-model charts.** Add different brains before adding critics. In this grid the first step is worth several times the second.
- **Critic choice as a utility score.** A critic's record on similar past questions is a concrete, inspectable input to the utility scorer. A fixed blend of critics is the weaker default.
- **A reason our own verify gate did nothing.** This repo's [MPL harness ablation](../../../terminal-bench/mpl_harness/findings.md) found that a sound verify gate changed accuracy by zero on two models: a gate rejects, but it cannot fix. CTTS never sends a rejected answer back to the same model. It turns to a *different* model's answer, or merges several. That suggests pairing a gate with an alternative brain to route to. It is a hypothesis: CTTS tests question answering and short programs, not long terminal tasks.

### What harebrain pushes that the paper doesn't

- **Run the hard check when there is one.** In the paper's MBPP example (Figure H), the prompt contains the exact assertion the code must satisfy. The search ranks candidates by reward score, and its first two winning merges fail when executed. The figure shows no sign that execution guides the search. A chart would run the assertion as a guard and use the reward models only to rank what passes. That is the [LLM-Modulo](../llm-modulo/llm-modulo.md) line: soundness comes from hard critics.
- **Escalate instead of always pooling.** CTTS runs all ten models on every question. [CollabEval's](../collabeval/collabeval.md) consensus gate is the obvious companion: ask two or three models, exit if they agree, and pay for the full pool only when they split. The paper does not test this.
- **Log the search.** Each step has a candidate set, a chosen critic, and a score. As ledger events, those would show which models and critics ever change the outcome, and which can be dropped.

> **The trap to mark.** A rising reward score is not a rising chance of being right. The loop optimizes the critic's opinion, and each extra merge is another chance to find an answer the critic likes for the wrong reason. In the paper's own AIME example (Figure F), the winning text reaches 113 by citing "the approach provided in the rationale," not by deriving it. The answer is correct, but it appears to be copied from a candidate that had solved the problem. With no correct candidate in the pool, the score alone would not tell you.

## What's worth taking away

- Diversity of models carried most of the gain: about nine points for ten agents against less than two for a mixture of critics, in the paper's main table.
- The advantage shrinks against stronger baselines: 10.84 points becomes 7.15 with a better single agent, and 4.44 becomes 2.76 on five benchmarks against a tuned Best-of-N.
- Pick critics per question from their track record. Blending a fixed set adds little.
- The reported time, about 1.5 times Best-of-N, hides the compute: it assumes a GPU cluster running everything in parallel, and the paper gives no token count.
- The evidence covers 20B to 72B models with a labeled validation pool from the same benchmarks. Swapping the combined pool for a single out-of-domain one cost 1.2 to 3.3 points (Table J). Smaller models and unlabeled domains remain open.

---

**Sources.** Song, Z., Tang, S., Ye, P., Fan, J., Bai, L., Chen, T., & Ouyang, W. "CTTS: Collective Test-Time Scaling." Fudan University, Shanghai AI Laboratory, and The Chinese University of Hong Kong. arXiv preprint, v2, 28 September 2025. [arXiv:2508.03333](https://arxiv.org/abs/2508.03333) ([raw PDF in this folder](CTTS-Collective-Test-Time-Scaling-2508.03333.pdf)). The numbers above are the paper's as printed; its tables contain small inconsistencies (for example, the Skywork MA-SR row averages 76.44, not the printed 75.97, and the printed Best-of-N leads of 4.82 and 4.83 both appear). Related in this repo: [CollabEval](../collabeval/collabeval.md) (consensus-gated panel of different models), [Multi-Agent Debate for LLM Judges](../judge-debate/judge-debate.md) (when collaboration beats voting), [Assessing LLM-as-a-Judge (Sage)](../assessing-judges/assessing-judges.md) (validating a critic without labels), [LLM-Modulo](../llm-modulo/llm-modulo.md) (hard and soft critics), the [harebrain thesis](../../harebrain/harebrain.md), and the [MPL harness findings](../../../terminal-bench/mpl_harness/findings.md). All diagrams above are original SVGs drawn for this page.
