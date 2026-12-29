![Jev glyph: a state box feeds a Jev block in one pass; three probability bars come out, the tallest marked 0.88, beside a 100 ms clock](images/glyph.svg)

# Jev, *clocked*

*Cliff notes on TypeSafe AI's launch of Jev and "System One models" (September 2026). Jev is a model that generates no text: it answers typed questions with calibrated probabilities in about 100 ms. That speed challenges harebrain's rule against putting a model in the per-tick loop.*

---

## The position TypeSafe takes

Diogo Almeida spent four years at OpenAI on RLHF, InstructGPT, and ChatGPT. He opens the launch post with one question: *"Models have been superhuman at chat for years, so where is all the automation?"* His answer: chat is the wrong interface for software. A program that branches on a model's output needs a value, not a paragraph, and it needs to know how far to trust that value.

> **The one-line claim.** A *System One model* is "a frontier-intelligence function call: unstructured state in, typed probabilistic decisions out." It emits no text. It picks from options you declare, attaches a probability to each one, and does this one to two orders of magnitude faster and cheaper than an LLM.

The name borrows Kahneman's split in *Thinking, Fast and Slow*: System 1 is fast and intuitive, System 2 slow and deliberate. TypeSafe casts LLMs as System Two, suited to chat, copilots, coding agents, and verifiable problems. Jev is System One: it classifies, routes, scores, extracts, and guards. The model is named for William Stanley Jevons, whose paradox holds that more efficient steam engines raised coal consumption. TypeSafe expects cheaper judgment to do the same.

## What Jev is

TypeSafe has published no paper, architecture, or weights, so the public facts are thin. The launch post, the docs, and the press establish the following:

| Property | Claim | Source |
|---|---|---|
| Architecture | Transformer; a parallel sampler emits every answer in one pass, not token by token | TypeSafe post; Wikipedia |
| Training | Synthetic data only. *Reinforcement Learning for Calibrated Decisions* (RLCD) trains probabilities against outcomes, not against rater preference (RLHF) or verifiable rewards (RLVR) | TypeSafe post; TechCrunch |
| Input | Text or JSON state, up to 32k tokens with the longest question and 64k across all questions; no images yet | Pydantic AI docs; TypeSafe docs |
| Output | Typed values plus a probability distribution; never text | TypeSafe docs |
| Latency | 70–500 ms end to end, against 3–329 s for frontier LLMs on the same workflows | TypeSafe post |
| Price | $0.042 per million input tokens; output free | TypeSafe post |
| Status | Limited early access from 15 September 2026; $40 M seed round led by DCVC | Wikipedia; SiliconANGLE |

Observers have speculated that Jev sits on an open-weight LLM. TypeSafe has neither confirmed nor denied it.

![Two lanes. An autoregressive LLM emits tokens one by one and parses a string that may leave the schema; Jev reads state and questions and returns a Choice, a Score, and a Noul in one pass, each with a distribution.](images/fig-01-one-pass.svg)
*An LLM writes an answer and you parse it. Jev fills declared slots and hands back the distribution behind each one.*

### Three primitives

Every request pairs one *state* with a dictionary of *questions*. Jev answers every question in parallel, each one independently, against the same state.

| Primitive | Asks | Returns |
|---|---|---|
| `Choice` | Which of these unordered options? (≤ 255) | `choice`, a probability per option, `confidence` |
| `Score` | Where on this ordered scale? (≤ 10 levels) | `score` (expected level), `probabilities`, `confidence` |
| `Noul` | Is this statement true? | `noul`, a probability in [0, 1] |

```python
from typesafe_sdk import Choice, Noul, TypeSafeClient

with TypeSafeClient() as client:
    response = client.system_one(
        state={"ticket_message": "My flight was cancelled. Can I get a refund?"},
        questions={
            "refund_requested": Noul(instructions="Does `ticket_message` request a refund?"),
            "request_type": Choice(
                instructions="What is the main request?",
                criteria={
                    "refund": "Customer wants money returned",
                    "rebooking": "Customer wants replacement flight",
                    "information": "Customer asking for info only",
                },
            ),
        },
    )
```

Batching pays. TypeSafe reports that 13 questions in one call cost 11.5× less and run 9.6× faster than 13 separate calls. The docs call this *speculative fan-out*: ask everything that might matter and let your code discard the rest.

## Confidence as a second axis

Jev's central move is to return a distribution, not just an answer. `confidence` adds nothing to that distribution; it rescales the peak probability:

`confidence = (k · p_max − 1) / (k − 1)` for *k* options

A flat distribution scores 0; all mass on one option scores 1. The docs invite you to compute a different measure from the full `probabilities`. The substantive claim therefore rests on the probabilities themselves: RLCD trains them to be *calibrated*, so answers given at 0.8 should prove right about 80 % of the time. The docs add that calibration holds over groups of predictions, not for any single answer.

![A confidence axis split into three bands — do not act below 0.5, proceed with care to 0.8, act above — and a second axis showing a read-only threshold near 0.6 and a destructive threshold above 0.9.](images/fig-02-confidence-bands.svg)
*Confidence-gated routing as the docs describe it. The 0.5 floor and the 0.9 bar for destructive actions come from TypeSafe's example; the 0.8 boundary is illustrative.*

The recommended pattern, *confidence-gated routing*, reads the confidence and picks one of three responses. It acts automatically, proceeds with confirmation, or refuses and routes to a human or a slower system. Thresholds scale with risk: TypeSafe's example demands more than 0.9 for a destructive action and less for a read-only one. In the docs' words, *"Your code encodes the risk tolerance."*

> **Who owns the error.** Armin Ronacher's remark to TechCrunch sums it up: thresholds delegate the "hallucination problem a little bit to the user." Jev still gives wrong answers. If its calibration holds, it tells you how often a given band will be wrong, and leaves the cost of those errors to you.

## Reading the claims

### "Can't hallucinate" means "can't leave the schema"

TypeSafe says Jev "never makes type errors" and plots its hallucination rate at 0 %, noting: *"Our number is not empirical. Schema matching is guaranteed."* The claim is true and narrow. Jev cannot return an option you didn't declare, but it can pick the wrong declared option with high confidence (TrueFoundry; The Register). LLM structured-output modes with constrained decoding already guarantee schema conformance. Jev's contribution is speed, price, and a calibration claim. Type safety itself is not new.

### The workflow evals measure agreement with frontier LLMs

TypeSafe's *workflow evals* fix a compute graph, then score each model against a reference answer: the average of GPT-6 Astra and Fable 5.1. On that measure Jev runs 193.6× faster and 444.6× cheaper than GPT-5.6 Terra. TypeSafe itself states three limits. Its own capability team wrote the workflows. The reference answer favors OpenAI and Anthropic models. The timings ran from laptops on the West Coast, near TypeSafe's servers, so they sit "on the higher end of real world gains." A fourth limit follows from the design: scoring against frontier output measures how often Jev *agrees* with System Two, not how often either is right.

### What Jev cannot do

The most candid source is Pydantic AI's integration guide. Jev cannot reliably do arithmetic, counting, or date math. It struggles with literal reading, negation, and implied conditions. It is open to adversarial text and prompt injection. It cannot fill a string field, so Pydantic hands those fields to an LLM.

### Early independent reports

Two teams gave results to TechCrunch. Vercel replaced an OpenAI model with Jev for safety review of shell commands and saw Jev run 5–18× faster "with greater accuracy." Bryo AI tested email classification: Gemini was slightly more accurate but cost 10–20× more. No public-benchmark results or third-party calibration studies exist yet. Every headline number above comes from TypeSafe, and, as MindStudio notes, every demo runs in a simulator.

## The demos, read for what they concede

Two demos matter to a games-minded reader. A Doom bot queries Jev ten times a second for about $7 an hour, and TypeSafe concedes the point: *"A non-AI doom bot could play better, but we wanted a bot that was reactive."* A Wikiracing agent picks among hundreds or thousands of links per page. There Jev finished in fewer steps than the LLMs, a smaller win than TypeSafe reports elsewhere.

> **The concession is the lesson.** A scripted bot beats Jev at Doom. Where the world is structured enough to hand-author, hand-author it. Jev earns its place where TypeSafe's docs put it: as a "smart if-statement," the branch where hand-written logic is too brittle and an LLM too slow.

## Where this sits in the harebrain hypothesis

The harebrain thesis is `harebrain = fast LLM brain × structured game-AI cage`. Jev belongs at the seam, not in the leaf. It is a fast judgment function whose output space the caller declares in advance, which is the shape of MPL's tier-1 host import: one verdict returned for the chart to route on ([harebrain § The seam](../../harebrain/harebrain.md)).

![Two-column mapping: Jev and System One constructs on the left in oxblood; harebrain primitives on the right in blueprint; dashed arrows between matched pairs.](images/fig-04-mapping.svg)
*Jev prices judgment at the tick rate. The cage still decides what that judgment may do.*

| Jev / System One | harebrain |
|---|---|
| System One model | Tier-1 oracle at the seam: a host import returns one verdict |
| System Two (the LLM) | LLM at the leaf: the work inside a state |
| `Choice` over declared criteria | Outgoing transitions: the chart declares the label set |
| Calibrated probabilities | Utility score and `@weight` input: a host-seeded draw over *p* |
| Confidence-gated routing | Guard threshold plus escape arrow: `when conf < τ => Escalate` |
| Speculative fan-out | Orthogonal regions: every active guard, one Manifest, one tick |
| `Noul` guardrail / judge | Soft critic, never the sound `check()` |

### What Jev gives harebrain

- **It reopens the per-tick question.** The harebrain note names one trap: *"Putting an LLM in the per-tick decision loop. Too slow, too non-deterministic, too expensive."* Jev answers two of the three objections, with 100 ms latency and a fraction of a cent per call, and leaves the third open. Harebrain should restate the rule: *no text generator in the per-tick loop; a typed, calibrated judge may qualify.*
- **A native type for the seam.** A `Choice` over declared criteria is a transition-label set. The chart already makes an undeclared state unreachable. Jev adds the same guarantee on the model's side, so the host no longer has to parse `"report."` and guess what it meant.
- **A principled "I don't know."** The terminal harness's `decide()` returns a command or `__DONE__` and has no way to express doubt. Calibrated confidence gives every fuzzy guard a second axis, and gives the chart somewhere to send doubt: an escalation state.
- **Distributions for the utility layer.** The [MPL spike](../../../terminal-bench/mpl_harness/spike-findings.md) found `choose(1){@weight}` deterministic, so stochastic selection already routes through a host-seeded RNG. Jev's probabilities are natural weights for that draw and natural inputs to utility curves.
- **Fan-out matches orthogonality.** One Jev call answers many independent questions against one state. One MPL tick evaluates the guards of every active orthogonal region against one Manifest. Because the two shapes match, one call per tick can serve the whole active configuration.

### Jev as a transition decider

Should Jev decide transitions between MPL statechart states? Yes, for one class of guard, under four conditions.

![An MPL chart: Work (LLM leaf) feeds Assess, which asks Jev across the seam and routes continue, stuck, and claim_done on the verdict, with a low-confidence arrow to Escalate. Verify runs the sound check(); a deterministic priority guard sends any state to Abort.](images/fig-03-transition-decider.svg)
*Jev decides the fuzzy arrows. Deterministic guards and the sound check stay in MPL and the host, and every Jev-decided state has an escape arrow for low confidence.*

A chart should keep three kinds of guard apart:

| Guard kind | Example | Who decides |
|---|---|---|
| Deterministic | `steps >= max_steps`, retry counters, timeouts | An MPL expression. Never Jev: it cannot count. |
| Sound | `check()` on the task's observable end state | A host predicate with an exit code. Never Jev: a calibrated guess is not a proof. |
| Fuzzy | "made progress?", "which next state?", "is this command risky?" | **Jev**, gated on confidence, with an escape arrow for low confidence. |

Four conditions make the fuzzy row safe:

1. **Declare the escape arrow.** Every Jev-decided state needs an outgoing transition for `confidence < τ`, leading to an LLM state (System Two), a human, or Abort. Without it, a low-confidence tick can only follow the argmax.
2. **Record verdicts in the Manifest.** TypeSafe does not document whether identical input yields identical probabilities. Replay must read recorded verdicts rather than re-query, or the cage loses "deterministic given seed."
3. **Let topology, not Jev, supply the safety.** Terminal output is adversarial text, and Jev is injectable. The chart already bounds the damage: an injected verdict can select only a declared transition. Keep destructive transitions behind deterministic or sound guards, or behind a high threshold.
4. **Measure before you trust.** Calibration is TypeSafe's claim, not yet an independent finding. Pydantic's advice applies: label your own data, tune thresholds on it, and pin the model version.

> **The experiment to run first.** The [MPL harness findings](../../../terminal-bench/mpl_harness/findings.md) name stuck detection as the next lever. gpt-5.2 fails by looping on `ls` and `cat`, not by claiming done falsely, so the verify gate never fires where the model fails. A stuck detector is a fuzzy guard by definition ("did the last N commands make progress?"), and one `Noul` per tick costs about 100 ms. Wire it as `Perceive when stuck >= τ => Replan`, then run the same gate-on / gate-off attribution. If the pass rate moves, Jev has earned the seam. If it doesn't, the findings' principle stands: *sound, cheap, and firing is not the same as load-bearing.*

### What Jev does not change

- **It cannot act.** Jev picks and scores; it cannot write a shell command. In the terminal harness, `decide(obs)` stays an LLM call. Jev sits beside it and chooses *whether* and *where* to go, not *what* to type.
- **It is a soft critic.** In [LLM-Modulo](../llm-modulo/llm-modulo.md)'s vocabulary, Jev is a fast soft critic: calibrated, perhaps, but not sound. A harebrain workflow still inherits its soundness only from deterministic predicates. A chart whose guards are all Jev calls is [loop engineering](../loop-engineering/loop-engineering.md)'s Nodding Loop, nodding faster.
- **The brain × cage split stands.** Jev assumes a cage rather than replacing one. Its docs tell users to split complex questions into atomic ones and combine the answers in code. That combining code *is* the cage.

## What's worth taking away

- Jev is a typed, calibrated judge that generates no text and answers in about 100 ms for a fraction of a cent. Every performance number so far comes from TypeSafe.
- "Can't hallucinate" means "can't leave the schema." Confident wrong answers remain possible. The calibration claim does the real work and needs independent testing.
- In harebrain, Jev belongs at the seam as the oracle for fuzzy guards. It never serves as a deterministic or sound guard, and never as the leaf that does the work.
- It narrows harebrain's "no model in the per-tick loop" rule to "no *text generator* in the per-tick loop."
- The first test is cheap and already specified: a Jev-backed stuck detector in the MPL harness, attributed by ablation.

---

**Sources.** Almeida, D. ["Introducing System One Models & Jev."](https://typesafe.ai/blog/introducing-system-one-models-and-jev) TypeSafe AI blog, September 2026 — the primary source; no paper or PDF exists. TypeSafe API docs: [overview](https://docs.typesafe.ai/), [primitives](https://docs.typesafe.ai/primitives), [confidence](https://docs.typesafe.ai/confidence), [patterns](https://docs.typesafe.ai/patterns), [System One concepts](https://docs.typesafe.ai/concepts/system-one). Pydantic AI, ["TypeSafe (Jev)"](https://pydantic.dev/docs/ai/models/typesafe/) integration guide — limits and known weaknesses. LangChain, ["Building a harness with Jev"](https://www.langchain.com/blog/building-a-harness-with-jev). Press: Fernholz, T., ["A new kind of AI model from a ChatGPT inventor is thrilling developers,"](https://techcrunch.com/2026/09/18/a-new-kind-of-ai-model-from-a-chatgpt-inventor-is-thrilling-developers/) *TechCrunch*, 18 Sep 2026; Claburn, T., ["TypeSafe AI debuts model for machines that plays Doom,"](https://www.theregister.com/ai-and-ml/2026/09/16/typesafe-ai-debuts-model-for-machines-that-plays-doom/5296711) *The Register*, 16 Sep 2026; Shrivastava, R., ["This $200 million startup wants to fix AI's overconfidence problem,"](https://www.forbes.com/sites/the-prompt/2026/09/15/this-200-million-startup-wants-to-fix-ais-overconfidence-problem/) *Forbes*, 15 Sep 2026; [SiliconANGLE](https://siliconangle.com/2026/09/16/typesafe-ai-exits-stealth-with-40m-to-build-ai-for-use-by-software/), 16 Sep 2026. Commentary: [TrueFoundry](https://www.truefoundry.com/blog/typesafe-ai-jev); [MindStudio](https://www.mindstudio.ai/blog/jev-system-one-model-launch); [Wikipedia, "Jev (AI model)"](https://en.wikipedia.org/wiki/Jev_(AI_model)). Companion harebrain notes: [harebrain](../../harebrain/harebrain.md), [MPLv2 against Harel](../../mpl/mpl.md), [LLM-Modulo](../llm-modulo/llm-modulo.md), [loop engineering](../loop-engineering/loop-engineering.md), and the [MPL harness findings](../../../terminal-bench/mpl_harness/findings.md). All diagrams above are original SVGs drawn for this page.
