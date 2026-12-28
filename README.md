# nadoka. Agent Skills

Local release candidate 0.2.0-rc.1. Agent Skills for working in [nadoka.](https://nadoka.app) through an authorized MCP connection. The skills work independently or together.

- [nadoka-core](skills/nadoka-core/SKILL.md) covers discovery, saved Spaces, files, collaboration and verified updates.
- [nadoka-visual](skills/nadoka-visual/SKILL.md) covers choice of visual form, composition, editable representations and authored interactions.
- [Reference library](skills/nadoka-visual/examples/INDEX.md) links to original work and explains reusable ideas.
- [Technical examples](skills/nadoka-visual/examples/technical/README.md) contain runnable Custom UI authorship examples.

Copy the desired skill folder, with its supporting files, into the target client's Agent Skills directory. In Codex, use a workspace-local `.agents/skills/` directory to try the package in one workspace. The installed folder name must match its `SKILL.md` name. Start a fresh session and use a normal task involving an authorized test Space. MCP access is configured separately in the client.

On servers offering app guides through `get_block_definition`, an agent can request a short reference with `type: "custom_ui"` and `guide: "core"`, `"visual"` or `"data"`. The same checklists are bundled in [Core](skills/nadoka-core/references/verify-app.md) and [Visual](skills/nadoka-visual/references/app-review.md). For [Data](skills/nadoka-visual/references/data-graphics.md), choose one optional `topic` when the schema offers it. Use `finance` for budgets and forecasts, `metrics` for rates and comparisons, `cohorts` for funnels and retention, or `charts` for visual encoding. A focused reply already contains the shared checks. Use one copy. See [design sources](SOURCES.md).

Use the tools and schemas advertised by your connection. The inline preview and Graphics Toolkit workflow applies to the stabilized local build. The legacy file workflow remains available on prior connections. The authored UI examples use synthetic data and the nadoka. Custom UI runtime. External visual references remain at their original sources.
