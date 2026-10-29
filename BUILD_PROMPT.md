# Rebuild LangGraph 1.2.18 for Python

## Goal and scope

Rebuild the public behavior of the Python `langgraph` distribution from upstream `langchain-ai/langgraph`, release `1.2.18`, commit `3521f08e21a7d89c28331191374bc85c11ecb6e2`, package path `libs/langgraph`. Implement the graph orchestration library that lets Python applications define, compile, run, stream, checkpoint, pause, and resume stateful workflows.

This target is the core Python package. Do not include the LangGraph Server or hosted deployment service, LangSmith, model-provider integrations, the separate JavaScript package, or sibling packages as if they were part of this distribution. A graph must also work with deterministic Python nodes and no model account.

## Public use and graph construction

Provide the public `StateGraph` builder and `START` and `END` markers from `langgraph.graph`. A caller declares a state schema, registers named nodes, connects static edges or conditional routes, and compiles the builder to an executable graph. Support the schema forms and validation behavior established by the pinned source, including `TypedDict`, dataclass, and Pydantic schemas where the source tests cover them.

Nodes receive the current state and return partial state updates. Preserve state-channel merge behavior: ordinary updates replace a channel value according to the source contract, while an explicitly declared reducer combines updates. Keep node names, edge routing, graph validation errors, and execution order observable. Support conditional routing, dynamic fan-out with `Send`, graph cycles, and nested graphs as specified by the pinned package.

## Execution and streaming

Compiled graphs provide synchronous and asynchronous invocation (`invoke` / `ainvoke`) and streaming (`stream` / `astream`). Invocation returns the final state. Streaming yields the selected event mode in execution order; at minimum preserve `updates` and `values`, and implement the other modes exposed by the pinned public API without mixing their event shapes.

Support graph control through `Command`, including state updates and routing, and support node retry policy behavior exposed by `RetryPolicy`. Enforce the graph's recursion bound on cyclic execution and return the pinned version's observable error when a run exceeds it. Do not silently drop node updates, branch results, or stream events.

## Checkpoints, interruption, and recovery

The compiled graph accepts a checkpointer. Checkpointed calls use a `thread_id` under `configurable`; state reads and history remain scoped to that thread. Preserve the public state inspection and update operations provided by the pinned package.

`interrupt(payload)` pauses execution and exposes the interruption payload. A later invocation with `Command(resume=value)` supplies the answer and continues the same thread. Preserve the paused next-node state and resume result. Test side effects around interruption: work performed before an interrupt may run again when the interrupted node resumes, so the rebuilt API must retain the upstream execution semantics rather than promising exactly-once side effects.

An in-memory checkpointer proves thread-scoped pause and resume only. Durable recovery across process restarts requires a persistent checkpointer implementation and must be tested separately; do not claim that `InMemorySaver` survives a process exit.

## Runtime and dependencies

- Python `>=3.10`, matching the pinned package metadata.
- Preserve the runtime dependency ranges declared in `libs/langgraph/pyproject.toml`: `langchain-core >=1.4.7,<2`, `langgraph-checkpoint >=4.3.0,<5`, `langgraph-sdk >=0.4.6,<0.5`, `langgraph-prebuilt >=1.1.0,<1.2`, `xxhash >=3.5.0`, and `pydantic >=2.7.4`.
- The upstream monorepo builds `langgraph-checkpoint`, `langgraph-prebuilt`, and `langgraph-sdk` from sibling package directories. Rebuild those interfaces or use compatible published distributions; record the exact versions used.
- SQLite, PostgreSQL, Redis, external model APIs, and hosted services are optional integrations or external systems, not prerequisites for the deterministic core graph examples.
- Preserve MIT attribution from the upstream license.

The `quality` alias in `RECIPE.md` is a Recipkg design and code-quality contract. Apply it to implementation choices and acceptance reporting; it is not a runtime dependency. No other Recipkg recipe was found for LangGraph or its Python package dependencies when this recipe was prepared.

## Quality and compatibility

Use the `quality` dependency while preserving this package's observable API and state semantics. Keep modules focused, errors explicit, and external effects outside the deterministic graph engine. Do not invent performance targets. State any compatibility gaps by API and behavior; a passing example does not establish full upstream parity.
