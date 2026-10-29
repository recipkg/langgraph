# LangGraph reconstruction recipe

```toml
format = "recipkg/1"

[package]
name = "langgraph"
version = "0.1.0"
kind = "software"
description = "Python framework for constructing, executing, streaming, and checkpointing stateful graph workflows."
entry = "BUILD_PROMPT.md"

[dependencies.quality]
git = "https://github.com/recipkg/recipkg.git"
rev = "7f05425ae9843b7e8ce15cb80917977eedb36bdd"
subdir = "recipes/software-quality"
```

This recipe targets the Python `langgraph` distribution in `libs/langgraph` from upstream release `1.2.18`, commit `3521f08e21a7d89c28331191374bc85c11ecb6e2`, under the MIT license. It describes the framework library, not LangGraph Server, LangSmith, hosted deployment, or the separate JavaScript package.

The `quality` dependency supplies the shared software quality contract. Python packages required at runtime are external distribution prerequisites described in `BUILD_PROMPT.md`; they are not Recipkg recipe dependencies.
