# MPL and LangGraph: what we discussed

*Summary of a ChatGPT design conversation, December 2026. It records ideas and proposals, not settled design. ChatGPT said it had not inspected the MPL code, so notes marked **Repo check** correct its claims where this repo knows better.*

## The short version

MPL can compile to LangGraph without becoming a LangGraph wrapper. **LangGraph answers "how do I run this workflow?" MPL answers "what may this agent do, when, and what can I guarantee about it?"** LangGraph would be one backend among several, and the chart would stay the source of truth.

## How LangGraph works

- You define a `StateGraph` of nodes and edges in Python, call `.compile()`, and invoke the result. Compiling validates the graph and returns a Python object; it generates no machine code.
- A node can be any callable: a function, a model call, a whole agent, or another compiled graph.
- It needs neither LangChain nor a model nor a server. A checkpointer adds saved state, pause and resume, and recovery.
- Orchestrating agents with it already amounts to building a harness, or at least the orchestration part. Security, permissions, and context are left to the developer.

**Can an agent jump to a state nobody intended?** Not by its text output: fixed edges are followed whatever the model says. But a node or tool can return `Command(goto=...)`, and LangGraph does not check that destination against a per-state allowlist. If an agent is given such a tool, it can steer the graph. In MPL the agent reports an outcome and the machine picks the transition.

## What MPL would add

A declarative syntax over the same nodes and edges would not be worth building. The case rests on what LangGraph lacks or leaves to custom code:

| Capability | LangGraph | MPL's contribution |
|---|---|---|
| Conditional edges, loops, parallel nodes, subgraphs | Native | None needed |
| Checkpoints, interrupts, streaming | Native | None needed |
| Being in a child state means being in its parents | No | Harel hierarchy |
| One transition on a parent covers every child | No | Harel hierarchy |
| Priority between competing transitions | No | Defined conflict resolution |
| Tools and data limited by state | Custom code | Declared in the chart (proposed) |
| Children inherit a parent's restrictions | No | Policy inheritance (proposed) |
| Analysis before running | Hard, since nodes are arbitrary Python | Feasible in a restricted language |

Nesting graphs is **composition**, which LangGraph has. It is not **hierarchy**, where a parent's rules and exits govern everything inside it, nor **inheritance**, where one machine specializes another. LangGraph has neither of those natively.

> **Repo check.** The conversation called several features native to MPL that are not there today:
> - **Weighted random transitions.** Our [spike](../../terminal-bench/mpl_harness/spike-findings.md) found that `choose(1){@weight}` ignores both the weights and the seed. A seeded random function supplied by the host works instead.
> - **History states.** [MPLv2, read against Harel's *Statecharts*](../mpl/mpl.md) lists them as missing; they must be emulated.
> - **Tool permissions, data permissions, and guardrails.** The examples used invented syntax. Whether these need new syntax or fit host imports is an open question on [#1](https://github.com/pmvanev/harebrain/issues/1).

## How the compiler would work

1. Parse and check the chart.
2. Lower it to an **intermediate representation (IR)** that knows nothing about LangGraph.
3. Build LangGraph objects from the IR by calling its Python API. Generating Python source adds files to maintain and gains little.
4. Insert calls to a small runtime library that checks guards, permissions, budgets, and transition choices.

| MPL | LangGraph |
|---|---|
| Machine | `StateGraph` |
| State | Node, or a subgraph holding an agent loop |
| Transition | Edge or conditional edge |
| Initial and terminal states | `START` and `END` |
| Guards, tool limits, weighted choice | Runtime library, called from routing functions |
| Human approval | `interrupt()` |
| Saved state | Checkpointer |

Two levels of control follow. The outer graph is the chart, which the agent cannot change. The inner graph is the agent's own loop within one state, where it is free to find its way.

A backend that cannot honor a construct must emulate it or refuse to compile. It must never quietly weaken the guarantee. A shared conformance test suite would hold every backend to the same behavior.

## One specification, several targets

The conversation compared MPL with Executable UML: a model precise enough to run. It also drew the lesson from UML's history that a model kept beside a separate implementation becomes a burden. MPL avoids that only if the chart is the program and the LangGraph objects are build output.

Other possible targets were MPL's own engine, TypeScript, Rust, simulation with stand-in agents, and model checkers. To keep that open, a chart should name abstract capabilities, which each backend binds to its own implementation, and never Python functions.

## What could be proved

Treat the agent as an actor that may do anything, then prove that the chart still holds: no unauthorized tool runs, no path skips an approval, no state is a dead end, and retries are bounded. None of that needs a model call. The conversation suggested TLA+ for safety and liveness, and PRISM for probabilities.

The limits matter:

- Proving the chart does not prove the compiled program. That needs a trusted compiler, or tests that the backend preserves the chart's behavior.
- The guarantee reaches only as far as the boundary. Forbidding one tool means little if another can do the same thing.
- Probabilistic results are only as good as the probabilities assumed.

## Guardrails by construction

A guardrail in a prompt can be disobeyed; a capability that the agent never receives cannot be used. The proposal was to make guardrails part of the chart, inherited from parent states, with children able to tighten a restriction and never loosen it. Open design work: how guardrails combine across hierarchical and parallel states.

## Where this leaves us

- The LangGraph backend is worth having eventually for its checkpoints, interrupts, and streaming. It is **not** a prerequisite for PHAROS, which starts on MPL's own engine.
- The first design steps are the IR and a map from each Harel construct to native, emulated, or unsupported.
- LangGraph runs the chart; it does not replace it. [*Harebrain, sketched*](../harebrain/harebrain.md) explains why a LangGraph graph cannot be the cage by itself.

## Related

- [PHAROS: what we discussed](pharos-conversation.md)
- [PHAROS, its rivals, and Jev: what we discussed](pharos-scope-conversation.md)
- Cards: [#1 Extend MPL to compile to LangGraph](https://github.com/pmvanev/harebrain/issues/1) and [#2 Build PHAROS and run it on Terminal-Bench](https://github.com/pmvanev/harebrain/issues/2)
