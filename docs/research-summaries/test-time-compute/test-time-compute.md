![Rationing glyph: a difficulty dial routes a fixed budget either down a chain of sequential revisions or across a fan of parallel samples; both end at a verifier.](images/glyph.svg)

# Scaling Test-Time Compute, *rationed*

*Cliff notes on Snell, Lee, Xu & Kumar, "Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters" (UC Berkeley & Google DeepMind, August 2024), the paper usually quoted as "a small model that thinks longer beats one 14× its size." What it measured is narrower and more useful: extra inference pays when the model can already nearly do the task, and the best way to spend it changes with difficulty. For harebrain, that is an argument for a router and a stopping rule, not for more loops.*

---

## Two knobs, one budget

Best-of-N is the default way to spend extra inference: sample N answers, keep the one a verifier likes best. The paper treats it as one point in a larger space with two independent axes. You can change **what gets proposed**, or change **how the verifier is used**.

![Two mechanisms side by side. Left, the proposer: attempt 1 leads to attempt 2 and on to attempt N, each reading up to four earlier attempts; it refines near-misses locally, turns about 38% of correct answers wrong, and needs a model fine-tuned to revise. Right, the verifier: best-of-N scores whole answers, beam search scores every step; it searches globally, can exploit the verifier, and needs a verifier trained on this model's outputs. Both feed a selection step.](images/fig-01-two-knobs.svg)
*Revision is local refinement; parallel sampling and tree search are global exploration. Both still need a selection step at the end.*

**The proposer knob** is sequential revision. A fine-tuned model writes an answer, then rewrites it with up to four earlier attempts in context. Revising N times narrowly beats sampling N times in parallel. But the model was trained only on wrong-then-right sequences, so when a right answer appears in context it often breaks it: around **38%** of correct answers get turned back into wrong ones. The fix is to select the best answer from the whole chain, by verifier or majority vote, instead of trusting the last one.

**The verifier knob** is search against a process reward model (PRM), which scores each step instead of only the finished answer. The paper compares best-of-N, beam search, and beam search with lookahead. Beam search wins clearly at small budgets, and then its lead shrinks and often reverses. Lookahead, the strongest optimiser of the three, generally does worst for its cost.

> **Neither knob comes free with the model.** The authors fine-tuned PaLM 2-S\* separately to revise and to verify, because they say those abilities are absent even in strong proprietary models of the time. Prompting an off-the-shelf model to correct its own reasoning was, in their words, "largely ineffective." If your loop is a prompt that says "check your work," this paper is not evidence for it.

## Spend by difficulty

The central move is to stop using one strategy for every question. The authors sort the 500 MATH test questions into five bins by **the base model's own success rate**, then pick the best strategy per bin and budget, using two-fold cross-validation. They found these model-specific bins predict the value of extra compute better than MATH's hand-labelled difficulty levels.

![A table of five difficulty bins. Revisions: all sequential at the easy end, shifting to a mix of sequential and parallel at the hard end. Search: best-of-N for bins 1 and 2, where beam search over-optimises; beam search for bins 3 and 4; nothing for bin 5. Against the 14× model at R = 0.16 with revisions: ahead in bins 1 to 4, behind in bin 5. The bins come from 2048 samples per question, a cost the paper leaves out.](images/fig-02-difficulty.svg)
*The same budget should buy different things. Difficulty here means "hard for this model," so the bins have to be redrawn when the model changes.*

The payoff is efficiency. With revisions, adaptive allocation beats parallel best-of-N using up to 4× fewer samples (64 against 256). With search it *nearly* beats best-of-N at up to 4× fewer (16 against 64). The abstract rounds this to "more than 4×"; the body says "up to 4×," and the discussion says 2–4×. Quote the body.

## The 14× claim, with its conditions attached

The comparison asks: given a fixed total of FLOPs, should you pretrain a bigger model or let the small one generate more? The answer depends on **R**, the ratio of tokens you will ever generate to tokens you pretrained on. A small R leaves a large pretraining saving to spread over few queries, so each query gets a big budget. A large R leaves almost none.

![Diverging bars showing relative accuracy change for the small model with test-time compute against a 14× larger model at equal FLOPs. Revisions: R 0.16 gives +21.6 easy, +27.8 medium, +11.8 hard; R 0.79 gives +16.7, +3.5, −11.9; R 22 gives +5.4, −24.3, −37.2. PRM search: R 0.16 gives +19.1, −5.6, 0.0; R 0.79 gives +2.2, −35.6, −35.3; R 22 gives +2.0, −30.6, −52.9.](images/fig-03-fourteen-x.svg)
*Values are from the paper's Figure 1, and they are relative changes, not percentage points. The sample counts are ours; they match where the paper's Figure 9 places the larger model on its budget axis (2⁸, 2⁶, and 2⁴).*

Read the headline with all of these attached:

- **The larger model answers once, greedily.** It gets no revisions, no search, and no verifier. This is small-plus-compute against big-without, not a claim about two models given the same treatment.
- **"Larger" means more parameters on the same data.** The authors leave the case where data scales too, the usual recipe for a well-trained large model, to future work.
- **The bill covers pretraining and generation only.** The accounting has no term for fine-tuning the reviser or verifier, for running the verifier, or for estimating difficulty.
- **The bins are oracle bins.** Figure 9 sorts questions using ground-truth correctness.
- **The setting is one model family on one benchmark:** PaLM 2-S\* on high-school competition maths, where answers are short and checkable. The authors expect transfer to similar models but do not test it.
- **The method matters.** Revisions win in all three bands at R = 0.16. Search wins only on easy questions there, ties on hard ones, and loses on medium.

Two readings of our own sharpen this. First, the "easy," "medium," and "hard" bars in Figure 1 match the values we read off Figure 9 for **bins 2, 3, and 4**. The paper does not state this mapping, but if it is right, the hardest fifth of questions is missing from the headline chart, and there the larger model leads at every budget.

Second, **if you download your models, pretraining is somebody else's sunk cost.** Your trade is inference against inference, which is the large-R end: the formula tends to 14 small-model samples for each large-model answer. That is the paper's least favourable column, with revisions at +5.4% on easy questions, −24.3% on medium, and −37.2% on hard. Running small models may still be right for memory, privacy, or price, but the 14× result does not make that case.

## Where more compute doesn't help

**The hardest questions.** On bin 5, no method makes much meaningful progress. In Figure 9 the small model stays within a few points of zero from 1 sample to 256. Search and selection can only find an answer the proposer sometimes produces. The authors say pretraining is the better investment here.

**Against a verifier pushed too hard.** On easy questions, beam search gets *worse* as its budget grows. The authors read this as exploitation of the PRM: more optimisation amplifies whatever spurious features the verifier learned. The outputs show it, with repetitive low-information steps in some and solutions collapsed to one or two steps in others. In their last example, the search pads a finished solution with "And we're done!" lines that score about 0.9.

**With a borrowed verifier.** A PRM trained on the public PRM800k data was easy to exploit even with best-of-N, which the authors attribute to the gap between GPT-4's samples and PaLM 2's. Their own PRM then underperformed on their *own revision model's* outputs, and they had to train another verifier. A learned verifier is calibrated to one generator.

**Once you pay for the difficulty estimate.** Even the deployable version, which replaces ground truth with verifier scores, averages over **2048 samples per question**. That is eight times the largest budget in the exchange comparison. The authors say plainly that they do not count this cost, that it "would be problematic" in production, and that a cheap predictor is future work. The 4× saving is therefore what a free difficulty oracle would be worth, not a saving anyone has banked.

## Where this sits in the harebrain hypothesis

The harebrain thesis is `harebrain = fast LLM brain × structured game-AI cage`. This paper has no cage in the statechart sense, but it measures something the cage must decide: when a leaf should try again, how, and when to stop. Everything in the right-hand column below is our proposal.

![Two-column mapping: test-time compute constructs on the left in oxblood map by dashed lines to harebrain constructs on the right in blueprint.](images/fig-04-mapping.svg)
*The paper supplies the policy table; a chart is a natural place to run it.*

| Snell et al. | harebrain |
|---|---|
| Proposer (LLM, revision model) | LLM call at a leaf state |
| Verifier (PRM or ORM) | a soft critic: it scores, it never proves |
| Verifier-weighted answer selection | a utility scorer over candidates |
| Sequential revision chain | a bounded self-loop that keeps the best answer so far |
| N parallel samples | orthogonal regions running the same leaf task |
| Difficulty bin → strategy | a guard that routes on a typed difficulty slot |
| Generation budget N | a budget slot with a `@priority` HALT |
| Over-optimised verifier | a Director signal: score rising, progress flat |
| Hardest bin: almost no gain | escalation to a bigger brain or a human |

### What the paper gives harebrain

- **A reason to put retry policy in the chart.** The best strategy depends on difficulty and budget, and the wrong one can lose accuracy. That is a routing table over named conditions, which a guard expresses better than a prompt that says "try harder."
- **A rule for revision loops: never return the last attempt by default.** With 38% of correct answers at risk, a self-loop needs a best-so-far slot on the blackboard and a selection step on exit.
- **An independent angle on our own null result.** This repo's [verify-gate ablation](../../../terminal-bench/mpl_harness/findings.md) found that a *sound* gate changed accuracy by zero on two models. The weaker one's false "done" claims were caught, but it could not fix the work. Bin 5 looks like the same wall: checking adds nothing when the proposer cannot produce the answer. The mechanisms differ, since their verifier *selects* among many candidates and our gate only *rejects* one, so this is a parallel and not a replication. It does suggest a test: give the gate several independent candidates to choose from, on tasks the model sometimes solves.

### What harebrain pushes that the paper doesn't

- **Hard critics where they exist.** The over-optimisation result concerns a *learned* scorer. A test suite or simulator offers much less to exploit, though an incomplete check can still be gamed. [LLM-Modulo's](../llm-modulo/llm-modulo.md) hard/soft split tells you how hard you may search: push against a sound critic, and cap the search against a soft one.
- **Difficulty from the run itself.** Nobody will spend 2048 samples to choose a strategy. A chart could start cheap and escalate on observed signals, such as disagreement among the first few samples, repeated failures, or no progress. The authors suggest switching dynamically between assessing and solving; neither they nor we have measured it.
- **Several different small models.** Every parallel sample here comes from one model. Whether a mixed panel does better is a question for work like [CollabEval](../collabeval/collabeval.md), not something this paper supports. It does warn that a verifier tuned to one generator may misjudge another.

> **The trap to mark.** "Small model plus more thinking beats a 14× model" is true in one corner: revisions, few queries per pretraining token, questions the model can already sometimes solve, free difficulty labels, and a large model held to one greedy answer. Step out of that corner and the sign flips. Before adding a retry loop, measure the leaf's single-shot success rate. If it is near zero, the loop buys tokens and not answers.

## What's worth taking away

- Extra inference has two forms: propose better (revise) or select better (search and verify). Easy questions favour revision; harder ones need some breadth.
- Difficulty is relative to the model. Route on it, and expect to recalibrate whenever the model changes.
- The 14× comparison depends on R. For anyone running downloaded weights, the relevant column is the unfavourable one.
- A learned verifier is a budgeted resource. Push search too far and you optimise its mistakes.
- On the hardest questions, stop and escalate. The published gains also exclude the cost of knowing which questions those are.

---

**Sources.** Snell, C., Lee, J., Xu, K., & Kumar, A. "Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters." UC Berkeley & Google DeepMind, 2024. [arXiv:2408.03314](https://arxiv.org/abs/2408.03314) ([raw PDF in this folder](Scaling-LLM-Test-Time-Compute-Optimally-2408.03314.pdf)). Where the numbers live: Figure 1 (exchange-rate bars), Figure 3 (search by difficulty), Figures 4 and 8 (adaptive allocation), §6.1 (the 38% reversal), §7 and Figure 9 (the FLOPs accounting and R values), Appendix C (the cost of difficulty bins), and Appendix J (verifier shift). Background the paper builds on: Lightman et al., "Let's Verify Step by Step" (2023); Wang et al., "Math-Shepherd" (2023); Qu et al., "Recursive Introspection" (2024); Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet" (2023). Related in this repo: [LLM-Modulo](../llm-modulo/llm-modulo.md) (hard and soft critics), [CollabEval](../collabeval/collabeval.md) (a bounded panel with early exit), [Loop Engineering](../loop-engineering/loop-engineering.md) (generator and evaluator loops), the [verify-gate findings](../../../terminal-bench/mpl_harness/findings.md), and the [harebrain thesis](../../harebrain/harebrain.md). All diagrams above are original SVGs drawn for this page.
