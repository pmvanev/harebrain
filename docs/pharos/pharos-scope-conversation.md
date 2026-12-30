# PHAROS, its rivals, and Jev: what we discussed

*Summary of the later part of a ChatGPT design conversation, December 2026, from "could PHAROS invoke Codex and Claude Code?" onward. It records ideas and proposals, not settled design. Notes marked **Repo check** compare a claim with what this repo has measured or decided. The earlier parts are in [PHAROS](pharos-conversation.md) and [MPL and LangGraph](mpl-langgraph-conversation.md).*

## The short version

PHAROS should not be another desktop assistant. Skills, hooks, subagents, approvals, and scripted workflows already exist elsewhere. **The case for PHAROS is authority: a chart, not a model or a host app, decides what may happen next.** The conversation proposed testing that case against existing tools before investing heavily.

## Running Codex and Claude Code inside a chart

A state could launch a whole agent harness, wait for its result, and let guards pick the next state. Both tools run headless (`codex exec`, `claude -p`), so a first adapter could be a subprocess.

How firmly PHAROS can hold such an agent depends on the mechanism:

| Level | Mechanism | Strength |
|---|---|---|
| Instruction | Tell the agent what it may do | Weak |
| Harness configuration | Tool permissions, hooks, approval callbacks | Stronger, varies by harness |
| Isolation | Sandbox, read-only mounts, network and credential limits | Strongest, if built correctly |

An adapter that cannot provide a guarantee the chart requires should be rejected, not quietly accepted.

## Guards and permissions are different jobs

- **Transition guards** decide when a state may be entered or left. Entry and exit conditions need no new syntax: they are guards on incoming and outgoing transitions.
- **State-scoped permissions** decide what the agent may do inside a state. These need enforcement outside the chart: hooks, a tool gateway, or a sandbox.

The example was test-driven development: during `Red` the agent may write tests but not source. The conversation proposed generating both the workflow and the hooks from one chart.

## What nWave's change suggests

By ChatGPT's reading of the documentation, nWave 3 enforced its delivery sequence at run time through hooks; nWave 4 removed that runtime, lets the host assistant direct the work, and uses `nwdes` to construct valid artifacts. ChatGPT found no maintainer's account of the main reason and had not read the retired source.

Two lessons were drawn:

- PHAROS should be opinionated about enforcement and neutral about methodology. TDD belongs in a chart, not in the runtime.
- Hooks should enforce decisions, not own the workflow.

## Build PHAROS, or extend an existing app?

| Option | Best when |
|---|---|
| A. Extend Claude Code or OpenCode | The goal is a more productive assistant |
| **B. Build a supervisor over existing harnesses** (recommended) | The goal is reusable, governed execution |
| C. Build a complete standalone agent app | Existing harnesses cannot meet the need |

Under B, existing apps could call PHAROS through an MCP server. The claimed advantages are analysis before running, permissions that follow the active state, and one chart across several harnesses and backends. Reusable workflows alone are not an advantage.

**The proposed test.** Build one workflow three ways: Claude Code with hooks, Python with LangGraph, and MPL with PHAROS. Compare maintainability, errors caught before running, resistance to deliberate violations, portability, and performance. If PHAROS shows no meaningful advantage, use the existing tools.

> **Repo check.**
> - **Option B differs from [#2](https://github.com/pmvanev/harebrain/issues/2)**, which ships a terminal agent written in MPL. Neither this note nor the conversation settles which comes first.
> - **The proposed MVP starts with a LangGraph compiler.** We decided on 28 December 2026 to start on MPL's own engine, and the conversation gives no reason to reverse that.
> - **Safety and accuracy are separate claims.** Our [verify gate](../../terminal-bench/mpl_harness/findings.md) was sound and changed accuracy by zero on two models. Terminal-Bench can test accuracy; resistance to violations needs its own test.

## Language and scope

- **Python**, since MPL is already built in it and model calls will dominate run time. MPL itself should not depend on arbitrary Python expressions.
- **MPL stays independent.** PHAROS depends on MPL, never the reverse.
- **Next step proposed:** a gap analysis of the MPL code, sorting what exists, what needs extending, and what belongs in PHAROS.
- **Later ideas:** a standard library of charts, workflow packages, a registry, and a visual editor.

## Where Jev could fit

[Jev](../research-summaries/jev/jev.md) returns typed probabilities instead of text. The conversation mapped its three question types onto MPL:

| Jev | Use in a chart |
|---|---|
| `Noul` | A fuzzy guard: "are the requirements clear enough?" |
| `Choice` | Picking among declared transitions |
| `Score` | Quality gates and transition weights |

Fuzzy guards would sit beside deterministic ones, not replace them: tests pass **and** Jev's probability clears a threshold. MPL would call a provider-neutral decision interface, so Jev could be swapped out. A verifier could then treat the judge as able to answer anything and prove that no answer skips an approval.

> **Repo check.**
> - **Transition weights do not work as assumed.** ChatGPT suggested connecting Jev to MPL's "existing dynamic transition-weight mechanism". Our [spike](../../terminal-bench/mpl_harness/spike-findings.md) found that `choose(1){@weight}` ignores weights and seed. A random draw must come from a seeded host function.
> - **Two safeguards were missing.** Our Jev summary also calls for recording each verdict so runs can be replayed, and for an exit on low confidence from every Jev-decided state. The conversation mentions the second only as a property to prove.
> - **Offline use is unproven.** ChatGPT had not established that Jev can run offline, and no weights are public. Disconnected work needs another provider.

## Suggested next tests

*These come from our review of the conversation, not from ChatGPT, and are not yet decided.*

1. **Accuracy.** Add a stuck-detector to the existing harness and compare three versions: none, a simple repeated-command rule, and Jev. If the simple rule does as well, Jev is not needed there.
2. **Safety.** Write one small chart with an approval step and a checker that proves no path skips it. Have an agent try to get around it, and compare with Claude Code plus hooks.

## Related

- [PHAROS: what we discussed](pharos-conversation.md)
- [MPL and LangGraph: what we discussed](mpl-langgraph-conversation.md)
- Cards: [#1 Extend MPL to compile to LangGraph](https://github.com/pmvanev/harebrain/issues/1) and [#2 Build PHAROS and run it on Terminal-Bench](https://github.com/pmvanev/harebrain/issues/2)
