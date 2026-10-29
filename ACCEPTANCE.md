# Acceptance

Run these checks against a clean Python environment and record the Python version, exact package source commit, dependency versions, inputs, outputs, and exit status. The examples use deterministic nodes and require no model provider.

## Core graph and state reducer

Define a state with `steps: Annotated[list[str], operator.add]`. Connect `START -> prepare -> finish -> END`; have each node return one new list item. Invoking with `{"steps": ["input"]}` must return `{"steps": ["input", "prepare", "finish"]}`.

## Update streaming

Run the same graph with `stream_mode="updates"`. It must emit, in order:

```json
[
  {"prepare": {"steps": ["prepare"]}},
  {"finish": {"steps": ["finish"]}}
]
```

The event stream contains node updates, while the final invocation result contains the merged state.

## Interrupt and resume

Create a one-node review graph whose node calls `interrupt({"question": "Approve item?", "item": state["item"]})` and returns the resumed answer. Compile with an in-memory checkpointer and invoke using `{"configurable": {"thread_id": "sample-1"}}`.

- Initial input: `{"item": "frame-17", "approved": null}`.
- First call exposes an interrupt with the review payload and leaves `get_state(config).next == ("review",)`.
- Resume with `Command(resume=True)` on the same thread.
- Final state: `{"item": "frame-17", "approved": true}`; the thread has no next node.

## Additional required behavior

These are reconstruction acceptance requirements derived from the pinned public API and upstream tests. They have not all been exercised by the recorded smoke sample; see `COVERAGE.md`.

- Conditional routing chooses the declared branch for each tested state, and invalid destinations fail visibly.
- Reducers receive parallel and repeated writes in the defined order; conflicting writes without a reducer produce an explicit error.
- `ainvoke` and `astream` preserve the same state and event contracts as their synchronous forms.
- `Command` routing, dynamic `Send` fan-out, subgraphs, checkpoint state/history, and `RetryPolicy` preserve the pinned API behavior.
- A run that exceeds its recursion limit fails visibly and does not report an incomplete result as successful.
- A persistent checkpointer can resume a thread after creating a new graph process; this is a separate check from in-memory resume.
- Core graph construction and execution succeed with no LLM credentials or network service.

## Package delivery

- `recipkg check` accepts the recipe directory and its complete recursive dependency.
- A packed archive passes `recipkg check`, contains only UTF-8 Markdown payload files, and `recipkg build` includes the complete `quality` dependency context.
