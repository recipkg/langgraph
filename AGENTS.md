# LangGraph recipe maintenance

- Keep the recipe payload to UTF-8 Markdown. Never copy upstream source, generated code, binaries, or test scripts into this package.
- Preserve the upstream tag, full commit, package subdirectory, license, and the distinction between source observations, runtime samples, and pending checks.
- Read `RECIPE.md`, `BUILD_PROMPT.md`, `ACCEPTANCE.md`, `COVERAGE.md`, and the pinned `quality` dependency before changing the reconstruction contract.
- Update `COVERAGE.md` whenever evidence changes. A successful `recipkg check` or a small smoke sample is not full parity or independent reconstruction.
- Keep external Python distributions separate from Recipkg recipe dependencies. Add a Recipkg dependency only when the referenced recipe supplies a component or contract actually needed by the target.
- Run `recipkg check`, pack and check the archive, then verify the recursive build prompt before publishing updates.
