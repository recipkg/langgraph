# Sources and attribution

## Fixed upstream

- Repository: [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)
- Release tag: [`1.2.18`](https://github.com/langchain-ai/langgraph/releases/tag/1.2.18)
- Commit: [`3521f08e21a7d89c28331191374bc85c11ecb6e2`](https://github.com/langchain-ai/langgraph/tree/3521f08e21a7d89c28331191374bc85c11ecb6e2)
- Target package: `libs/langgraph`
- Version and dependency ranges: [`libs/langgraph/pyproject.toml`](https://github.com/langchain-ai/langgraph/blob/3521f08e21a7d89c28331191374bc85c11ecb6e2/libs/langgraph/pyproject.toml)
- License: MIT, copyright LangChain, Inc.; see the repository [`LICENSE`](https://github.com/langchain-ai/langgraph/blob/3521f08e21a7d89c28331191374bc85c11ecb6e2/LICENSE).

The repository README describes LangGraph as a low-level framework for stateful agents and lists durable execution, streaming, human-in-the-loop, and persistence as product capabilities. The package manifest defines the Python minimum and runtime dependency ranges. Relevant source and upstream test locations include `libs/langgraph/langgraph/graph/`, `libs/langgraph/langgraph/types.py`, `libs/langgraph/tests/test_state.py`, `test_pregel.py`, `test_interruption.py`, `test_retry.py`, and `test_time_travel.py` at the fixed commit.

## Discovery and Recipkg dependency review

On 2026-10-29, GitHub's repository API reported 44,072 stars and 7,577 forks. This is a time-stamped discovery signal only; it is not evidence of software quality or recipe completeness.

`recipkg search langgraph` returned no matching recipe repository. The standard-library catalog was reviewed: `software-quality` applies as a reusable code-quality contract and is pinned as the `quality` dependency. The design foundations/directions and OpenHands Agent SDK recipes do not describe LangGraph runtime components, so they are not added as software dependencies. The Python packages declared by LangGraph remain external distribution prerequisites.
