# LangGraph 配方

![LangGraph 官方标识](https://raw.githubusercontent.com/langchain-ai/langgraph/3521f08e21a7d89c28331191374bc85c11ecb6e2/.github/images/logo-light.svg)

将这份配方交给 Agent，可重建 Python LangGraph 的核心合同：状态图、节点与路由、流式更新、检查点，以及可暂停和恢复的工作流。

| 版本 | 来源 | 语言 | 许可 |
| --- | --- | --- | --- |
| 1.2.18 | [固定上游提交](https://github.com/langchain-ai/langgraph/tree/3521f08e21a7d89c28331191374bc85c11ecb6e2) | Python | MIT |

```mermaid
flowchart LR
    I[输入状态] --> G[编译后的图]
    G --> N[节点执行]
    N --> R[状态更新与 Reducer]
    R --> G
    G --> S[updates / values 流]
    G --> C[Checkpointer]
    C --> P[interrupt 暂停]
    P -->|Command resume| G
    G --> O[最终状态]
```

上图概括配方中的核心流程，不代表所有执行模式。首次运行已实际验证状态合并、`updates` 流和内存检查点上的中断恢复；持久化后端、完整 API 覆盖和独立重建仍未验收，详见 [COVERAGE.md](COVERAGE.md)。

## 配方文件

- [RECIPE.md](RECIPE.md)：版本、来源与递归依赖。
- [BUILD_PROMPT.md](BUILD_PROMPT.md)：重建范围、接口和运行合同。
- [ACCEPTANCE.md](ACCEPTANCE.md)：可复现的行为检查。
- [SOURCES.md](SOURCES.md)：来源、许可与固定提交。
- [COVERAGE.md](COVERAGE.md)：已观察、已运行和待验收范围。

此配方依赖 Recipkg 的通用 [软件质量合同](https://github.com/recipkg/recipkg/tree/7f05425ae9843b7e8ce15cb80917977eedb36bdd/recipes/software-quality)。该合同不是 LangGraph 的运行时依赖。
