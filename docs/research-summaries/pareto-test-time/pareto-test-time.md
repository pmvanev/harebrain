![Glyph: three parallel proposer discs feed one aggregator, and an arrow leads to a small accuracy-versus-budget plot whose upper edge is the Pareto front.](images/glyph.svg)

# Pareto-Optimal Test-Time Scaling, *budgeted*

*Cliff notes on Wunderlich, Kaesberg, Wahle, Ruas & Gipp (University of Göttingen, ACL 2026 Student Research Workshop), "Multi-Agent Reasoning Improves Compute Efficiency: Pareto-Optimal Test-Time Scaling". The paper puts four ways of spending extra inference on one cost axis. For harebrain it prices the question every panel raises: when is a second, third, or fifth model call worth making?*

---

## Four ways to spend a call

Most papers on multi-agent reasoning compare a panel of calls with a single call, and the panel wins. That shows only that more compute helps. This paper compares the panels with each other at similar cost, using one model family, Llama 3.1, at 70B and 8B.

![Four panels. Self-consistency: parallel samples then a vote. Self-refinement: draft, critique, revise in sequence. Multi-agent debate: agents exchange answers over rounds, then vote. Mixture-of-agents: parallel proposers feed a synthesizing aggregator.](images/fig-01-four-strategies.svg)
*The four strategies differ in where the extra calls go: side by side, end to end, or both. Debate and mixture-of-agents use both axes, but debate carries its transcript forward and mixture-of-agents does not.*

- **Self-consistency** samples several chain-of-thought (CoT) answers and votes.
- **Self-refinement** drafts, critiques its own draft, and revises.
- **Debate** has agents revise after reading each other's answers, then takes a majority vote.
- **Mixture-of-agents (MoA)** has proposers answer in parallel. Later layers synthesize the previous layer's answers, and a single aggregator writes the last one.

"Agents" and "models" are generous words here. Outside the mixed-size experiment, every role in a pipeline is the same LLM sampled at temperature 0.7.

## What a budget means here

The budget is **estimated GPU time per question**, not measured latency and not price. The authors count input and output tokens, convert them to arithmetic time and weight-transfer time, take the slower of the two for prefill and for decode, and add the stages. The estimate assumes eight A100 40GB cards, a batch of 16, and 4-bit weights.

Two consequences follow from the formulas (our reading, not the paper's):

- **Output dominates.** With those constants, one output token costs about 12 times as much as one input token. Cost therefore tracks the number of generations: MoA with 3 proposers and 2 layers makes 4 calls and lands at 3.8× CoT, and 5 proposers with 4 layers makes 16 and lands at 15.4×.
- **Depth looks free.** The estimate sums work, so it does not show that layers and rounds must wait for one another. It also omits moving the key-value cache, which grows with context. Both omissions flatter the strategies that chain calls and read long inputs.

## Who wins at which budget

![Scatter plot of accuracy against estimated compute on MMLU-Pro with the 70B model. The Pareto front runs from one chain-of-thought answer at 64.3% through three-sample self-consistency, then only mixture-of-agents points: 70.1% at about 4 times and 71.4% at about 15 times. Self-refinement points all sit below the single answer.](images/fig-02-pareto.svg)
*All 35 plotted points from the paper's Figure 2. The dashed line is the Pareto front: no other tested setup is both cheaper and more accurate. We recovered positions from the PDF's vector graphics, because the paper does not tabulate them.*

| Budget (× one CoT answer) | MMLU-Pro, 70B | BBH, 70B | MMLU-Pro, 8B |
|---|---|---|---|
| 1× | CoT, 64.3% | CoT, 84.8% | CoT, 45.5% |
| 3× | self-consistency (3), 66.1% | self-consistency (3), 85.6% | self-consistency (3), 47.6% |
| about 4× | MoA 3/2, **70.1%** | MoA 3/2, **86.8%** | MoA 3/2, **49.1%** |
| about 8–9× | MoA 4/3, 70.7% | no gain over 4× | MoA 4/3, 51.8% |
| best tested | MoA 5/4 at 15×, 71.4% | MoA 5/4 at 16×, 87.1% | MoA 5/5 at 20×, 52.5% |

*MoA p/l means p proposers and l layers. Values not quoted in the paper's text are read from Figures 2, 6, and 7.*

**Up to 3×, vote.** MoA needs at least a couple of proposers and an aggregator, so the authors recommend self-consistency below that budget. **At about 4×, switch to MoA.** Three proposers and one aggregator capture 5.8 of the 7.1 points available on MMLU-Pro. **Beyond that, returns thin fast:** four times the calls buy 1.3 more points.

Self-consistency goes flat at about 10 samples (68.7%, then 68.6% at 20). Debate peaks at 70.0% with 4 agents and 2 rounds. **Self-refinement is the clear loser.** On MMLU-Pro it stays below a single CoT answer with both models, and with 8B each added iteration makes it worse. On BBH, five iterations only draw level with CoT, at about 15 times the cost.

> **Read "20×" with care.** The abstract attaches the +7.1-point gain to a 20× budget. In Figure 2 the 71.4% point sits near 15×, and the MoA setup that does sit near 20× scores 70.6%. Likewise, the 2.7-point lead over self-consistency compares MoA at 15× with voting at 10×. The ordering survives, since voting at 20× is no better, but "equal budget" is loose.

## Go wide, then aggregate once more

The paper's design rule is **one more proposer than layers**: 3/2, 4/3, 5/4. All three lie on the MMLU-Pro front for the 70B model, and two of the three lie on it in each robustness check. The broader lesson is that parallel generation supplies the gain, while sequential aggregation helps only in proportion.

The authors' explanation is context. An MoA layer sees only the previous layer's answers, so depth does not lengthen the input. A debating agent keeps every earlier exchange. That is plausible, and they offer it as a likely cause, not as a tested one.

The rule is a good starting point and a poor law:

- With 8B, the best setup is 5/5, and 2/4 also reaches the front with more layers than proposers.
- The front also holds setups with proposers to spare, such as 4/2 on MMLU-Pro.
- The companion rule for debate, *add agents and not rounds*, does not carry over to BBH. At two rounds, 2 agents score 86.3% and 3, 4, or 5 agents all score lower. A third round helps each of those larger groups.

## Strong proposers, or no panel

The most useful experiment for anyone running small models is the mixed-size one. The authors fix MoA at five proposers and four layers, then swap model sizes by role.

![Bar chart of mixture-of-agents accuracy as large 70B proposers replace small 8B ones: 52.9, 60.6, 65.7, 67.5, 70.8, and 71.4 percent for zero to five large proposers. A dashed line marks one 70B answer at 64.3 percent; panels with zero or one large proposer fall below it.](images/fig-03-proposers.svg)
*Accuracy rises with every small proposer replaced. The dashed line is our addition: a panel with four small proposers of five, plus a 70B aggregator, scores below one 70B call.*

Shrinking the aggregator to 8B costs 1.8 points (71.4% to 69.6%). Shrinking the proposers costs 18.5 (to 52.9%). In the authors' account, a strong aggregator cannot recover quality that nobody generated. Weak members can also do harm: three 70B proposers in two layers score 70.1%, while a larger panel with those three plus two 8B models scores 67.5%.

Nor does scaling rescue the small model. No 8B setup reaches 53%, and at the cost of one 70B answer the best 8B setup trails it by about 13 points. **If the larger model fits, use it before building a panel.** The authors attach two caveats: the finding may not hold where GPU memory is limited, and quantization may have hurt the 8B model more.

## How far to trust it

- **Many gaps are inside the noise.** Each score comes from 1,000 questions, with a 95% interval of about ±3 points on MMLU-Pro. MoA's gain over CoT clears that. Its 2.7-point lead over self-consistency does not on overlapping intervals, and neither does the entire 2.3-point spread from CoT to the best setup on BBH. The authors concede the overlap and argue from the consistent pattern. They report no paired test or repeated runs, either of which would settle more.
- **The tasks are narrow.** The answer comes from choosing the likeliest listed option. There is no tool use, code, or multi-step action, and the authors flag interactive environments as unexplored.
- **One model family, no reasoning models.** The 8B model was not run on BBH. How the results transfer to models trained to reason at length is open.
- **The difficulty result needs a second look.** Hard questions gain 9.0 points at 15–20× and easy ones 2.2. But difficulty was assigned from the model's own CoT success rate. If the CoT baseline reuses those runs, regression to the mean would inflate the hard gain; the paper does not say. The hard-task curve is also uneven: 13.6%, 14.7%, 14.2%, then 17.4%.

## Where this sits in the harebrain hypothesis

The thesis is `harebrain = fast LLM brain × structured game-AI cage`. This paper has almost no cage: no external verifier, no state, and no guard. What it offers is a price list for **redundancy inside one leaf**. The mapping below is our inference; nothing in the paper tests a chart.

![Two-column mapping: paper constructs on the left in oxblood map by dashed arrows to harebrain constructs on the right in blueprint.](images/fig-04-mapping.svg)
*The paper tunes the panel. The chart decides whether to convene it.*

| Pareto test-time scaling | harebrain |
|---|---|
| Proposers answering in parallel | orthogonal regions, one LLM leaf each |
| Aggregator synthesizes proposals | a join state that reads the blackboard |
| Layers forward answers, not transcripts | typed slots, not a rolling transcript |
| Self-refinement scores below CoT | no loop without an outside signal |
| Compute budget in multiples of CoT | a budget guard on every transition |
| Hard tasks gain most, easy ones least | utility scoring picks the panel size |
| Weak proposers cap the panel | audition each brain before seating it |

### What the paper gives harebrain

- **A default panel shape.** For a judgment-heavy leaf with no sound check, start with three parallel proposers and one aggregator. In MPL terms that is three regions and a join, and it costs about four calls. Add depth only if an ablation on your own task pays for it.
- **Evidence for the blackboard.** Debate and MoA both chain calls. The one that passes forward only the last answers scales further. That fits harebrain's preference for named slots over transcripts, though the two strategies differ in other ways too.
- **An entry test for small models.** A chart can run several small models cheaply, but it should not assume that they add up to a large one. Measure each model alone on the leaf's task, and drop any that pull the panel down.

### Where it meets this repo's own evidence

Our [verify-gate ablation](../../../terminal-bench/mpl_harness/findings.md) found that a sound gate changed accuracy by zero on two models. The stronger model rarely claimed success falsely. The weaker one did, and the gate caught it, but the model could not fix the work. The proposer result is a cousin of that second case: a strong aggregator over weak proposers cannot supply what they lack. The tasks and mechanisms differ, so this is a shared pattern and not a replication. In both cases, **capability has to enter at generation.**

The paper also qualifies a claim in our [CollabEval](../collabeval/collabeval.md) notes, that the same model sampled *n* times gives a panel nothing to cross-validate. Here one model, sampled in parallel and synthesized, gains 7.1 points. Diverse models may still do better, but this paper did not test them against each other at equal size.

### What harebrain pushes that the paper doesn't

- **Spend on a guard's say-so.** The authors suggest routing hard questions to bigger budgets but do not build a router. A chart can: take one answer, check it, and convene the panel only when the check fails or confidence is low.
- **Put a hard critic at the join.** Every aggregator here is an LLM. Where a test, simulator, or solver exists, let it choose among the proposals. That is [LLM-Modulo](../llm-modulo/llm-modulo.md)'s division of labor, and it makes parallel generation worth more, since one correct proposal is enough.

> **The trap to mark.** A Pareto front ranks the setups someone tested, on their tasks, under their cost model. It does not say that a panel is worth having on yours. Copy the method before the numbers: plot your own leaf's accuracy against its own cost, include a single call to the best model you can run, and make the panel beat that.

## What's worth taking away

- At up to 3× the cost of one answer, sample and vote. At about 4×, use three proposers and one aggregator. Past that, expect little.
- Widen before you deepen, and keep proposers slightly ahead of layers. Treat "one more than" as a starting point.
- Do not ask a model to refine its own answer without an outside signal. It cost more and usually scored lower than answering once.
- Proposer quality sets the ceiling. One 70B call beat a five-proposer panel with four 8B members.
- The large effects are solid for these benchmarks. The ranking of nearby setups is suggestive.

---

**Sources.** Wunderlich, F. V., Kaesberg, L. B., Wahle, J. P., Ruas, T., & Gipp, B. "Multi-Agent Reasoning Improves Compute Efficiency: Pareto-Optimal Test-Time Scaling." *Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 4: Student Research Workshop)*, pages 1–14, 2026. [ACL Anthology 2026.acl-srw.1](https://aclanthology.org/2026.acl-srw.1/), [arXiv:2605.01566](https://arxiv.org/abs/2605.01566) ([raw PDF in this folder](Multi-Agent-Reasoning-Improves-Compute-Efficiency-2605.01566.pdf)). Benchmarks: MMLU-Pro (Wang et al., 2024) and BIG-Bench Hard, or BBH (Suzgun et al., 2022). Strategies: self-consistency (Wang et al., 2023), Self-Refine (Madaan et al., 2023), multi-agent debate (Du et al., 2023), and mixture-of-agents (Wang et al., 2024). Related in this repo: [CollabEval](../collabeval/collabeval.md) (a judging panel with early exit), [Multi-Agent Debate for LLM Judges](../judge-debate/judge-debate.md), [LLM-Modulo](../llm-modulo/llm-modulo.md) (hard and soft critics), and the [harebrain thesis](../../harebrain/harebrain.md). All diagrams above are original SVGs drawn for this page.
