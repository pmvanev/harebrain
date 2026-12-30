# PHAROS: what we discussed

*Summary of a ChatGPT design conversation, December 2026. It records ideas and proposals, not settled design. Notes marked **Repo check** compare a claim with what this repo has measured.*

## The idea

**PHAROS** stands for **Policy-Hardened Agentic Runtime Orchestration Supervisor**. It is a standalone, general-purpose agent harness whose behavior is defined by an MPL chart. The name also belongs to the lighthouse of Alexandria: agents steer themselves, within marked limits.

Three parts, three jobs:

| Part | Job |
|---|---|
| MPL | The language: states, guards, permissions, budgets |
| PHAROS | The harness: runs the chart, supervises the agent, enforces the policy |
| Execution backend | The engine underneath: MPL's own, LangGraph, or another |

The central rule is that **the agent proposes and the policy decides**. We cannot make a model's output deterministic, but we can make the limits on it deterministic. A tool that the current state does not grant should be absent, not merely discouraged by a prompt.

## What makes it different

In an ordinary harness, the model largely chooses the next action. In PHAROS, the chart defines which actions are possible in each state. A policy could cover:

- tools and their permitted arguments
- data the agent may see
- legal transitions, with entry and exit conditions
- human approvals
- token, time, and retry budgets
- recovery and escalation

Other harnesses can do many of these one at a time. PHAROS would put them in one readable file. The agent is not hardcoded: swap the `.mpl` file and the same harness becomes a different agent.

**The hard requirement.** Every side effect must pass through a boundary that PHAROS controls. Running a chart does not by itself stop an agent from going around it, so tool mediation, sandboxing, and credential isolation matter as much as the chart.

## How it would be used

A headless command for automation and benchmarks, with an interactive REPL later (proposed interface):

```bash
pharos run --policy terminal-agent.mpl --task "Fix the failing unit tests" --workspace ./repo --headless
pharos --policy coding-agent.mpl
```

## Terminal-Bench as the test

The conversation settled on Terminal-Bench as the outside measure: write the terminal agent in MPL, connect it through an adapter, and let the benchmark's tests judge the result. It proposed holding the model and tools fixed and varying the harness:

| Run | Harness |
|---|---|
| A | Plain agent loop |
| B | Conventional LangGraph workflow |
| C | PHAROS, basic chart |
| D | PHAROS, hierarchical chart |
| E | PHAROS, with verification and recovery |
| F | PHAROS, with probabilistic transitions |

Measures: tasks completed, tokens, time, cost, tool calls, recovery rate, and run-to-run consistency. Terminal-Bench does not test whether a policy holds, so proving that PHAROS blocks forbidden actions needs a separate benchmark.

> **Repo check.** Run E has a precedent. Our [verify gate](../../terminal-bench/mpl_harness/findings.md) was sound and changed accuracy by zero on two models. Those findings recommend a stuck-detector as the next region to test.

## A second use: ensembles of small models

The conversation also asked whether PHAROS could run several small local models on one prompt, judge their answers, and return the best or a combination. It fits: parallel regions generate, a join state judges or merges, and guards hold the compute budget. Best-of-N, mixture-of-agents, debate, and "add models only when the first answer falls short" could each be a chart on the same runtime.

Three cautions came with it:

- Five logical agents do not need five copies of the weights; they can share one loaded model.
- Copies of one model tend to share the same mistakes, so their errors are not independent.
- Judging answers may matter as much as generating them.

The conversation cited four papers, now summarized here: [test-time compute](../research-summaries/test-time-compute/test-time-compute.md), [LLM-TOPLA](../research-summaries/llm-topla/llm-topla.md), [CTTS](../research-summaries/ctts/ctts.md), and [Pareto-optimal test-time scaling](../research-summaries/pareto-test-time/pareto-test-time.md).

> **Repo check.** The last paper tempers the idea. On MMLU-Pro, five 8B proposers feeding a 70B aggregator scored 52.9%, against 64.3% for one 70B answer.

It also suggested treating a single model call as its own kind of step, beside deterministic functions, full agents, nested charts, parallel regions, and human input, so that a state need not contain an autonomous agent.

## Suggested order of work

The conversation proposed: MPL-to-LangGraph compiler, runtime and supervisor, headless CLI, terminal agent in MPL, Terminal-Bench baseline, REPL, more backends, and formal verification.

**Decided since (28 December 2026):** PHAROS starts without LangGraph, on MPL's own engine, and starts with a small Terminal-Bench task set. The LangGraph backend is a separate, later card.

## Still open

- Where PHAROS lives: this repo or its own.
- The package name; `pharos` is taken on PyPI.
- How to test policy compliance, including under attack.

## Related

- [MPL and LangGraph: what we discussed](mpl-langgraph-conversation.md)
- [PHAROS, its rivals, and Jev: what we discussed](pharos-scope-conversation.md)
- Cards: [#2 Build PHAROS and run it on Terminal-Bench](https://github.com/pmvanev/harebrain/issues/2) and [#1 Extend MPL to compile to LangGraph](https://github.com/pmvanev/harebrain/issues/1)
