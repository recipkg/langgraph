# Coverage and evidence

**Status: extraction in progress.** These checks describe the upstream package at a fixed source revision. They do not establish complete API coverage or an independent reconstruction.

## Source and sample environment

- Upstream: `langchain-ai/langgraph`, tag `1.2.18`, commit `3521f08e21a7d89c28331191374bc85c11ecb6e2`.
- Package: `libs/langgraph`; license: MIT.
- Runtime sample: CPython `3.13.16`, building the core package and its sibling `checkpoint`, `prebuilt`, and `sdk-py` packages from the same source commit.
- Resolved distributions: `langgraph 1.2.18`, `langgraph-checkpoint 4.3.1`, `langgraph-prebuilt 1.1.1`, `langgraph-sdk 0.4.9`, `langchain-core 1.7.1`, `pydantic 2.14.1`, `xxhash 4.0.2`.

## Executed smoke observations

Three deterministic examples passed against that source build:

1. A sequential graph with an `operator.add` state reducer returned `{"steps": ["input", "prepare", "finish"]}`.
2. `stream_mode="updates"` emitted, in order, `{"prepare": {"steps": ["prepare"]}}` and `{"finish": {"steps": ["finish"]}}`.
3. A graph using `InMemorySaver` exposed the interrupt payload, kept `get_state(config).next == ("review",)`, resumed with `Command(resume=True)`, and returned `{"item": "frame-17", "approved": true}`.

The examples used no model API or remote service. They were run from a temporary environment and were not added to the Markdown package as executable files.

## Recipkg delivery check

Because the recipe declares a Git dependency, offline `recipkg check <source-directory>` correctly refused to fetch it. Explicit `recipkg pack` resolved the pinned `quality` recipe; `recipkg check <archive>` passed, and the rendered build prompt included `.deps/quality/BUILD_PROMPT.md`. The temporary archive was 11,722 bytes and was removed after inspection. This verifies dependency delivery, not the completeness of either software recipe.

## Reviewed but not run here

The pinned source includes contracts and tests for conditional branches, parallel writes and reducers, dynamic sends, asynchronous execution, retry policies, subgraphs, state history/time travel, and additional streaming modes. The corresponding acceptance requirements are in `ACCEPTANCE.md`; this extraction did not run the upstream test suite or validate those behaviors at runtime.

Not verified: persistent checkpoint recovery across process restarts, SQLite/PostgreSQL/Redis adapters, remote graph or server APIs, model-provider integrations, load/performance targets, and complete compatibility with the upstream test suite. No independent implementation has been built from this recipe.

## Recipkg dependencies

`recipkg search langgraph` returned no existing LangGraph recipe. The `quality` dependency is pinned in `RECIPE.md` because its cross-language software-quality contract applies to any reconstruction. The packed archive lock recorded the full commit `7f05425ae9843b7e8ce15cb80917977eedb36bdd`, and the rendered prompt included the recursive quality contract. The design recipes and OpenHands Agent SDK were reviewed and are not LangGraph runtime components. Python distribution dependencies remain external prerequisites.
