# Technical examples

Each folder is one independent technique using synthetic data. Read its source and adapt its useful pieces to the actual job.

| Example | Run this check | Limit |
| --- | --- | --- |
| [Rain garden](spatial/index.html) · [data](spatial/data.json) | Select Reserve and compare the highlighted chamber in plan and volume. Increase only Filter's height in the saved data. The plan footprint and unrelated chambers should stay in place. | Deliberate fixed projection; no terrain model or physical water simulation. |
| [Timber shelter](geometry/index.html) · [data](geometry/data.json) | Highlight the roof, then rotate and zoom. SVG vertices must move and both roof faces retain semantic selection. Reset restores the default camera. | Software-projected small convex mesh. Average face depth is unsuitable for general intersecting geometry. |
| [Folded shade](sketch/index.html) · [data](sketch/data.json) | Append one new annotation by editing the saved data through a second connection. Original stroke IDs, paths and positions should survive. | Bounded markup and authored strokes; no freehand authoring tool imposed on the host. |
| [Tank fill](linked/index.html) · [data](linked/data.json) | Change 10 to 11 minutes using the keyboard or tap. Number and tank change together. Reduced motion snaps the tank. Save from the editable canvas and reopen to recover 11 minutes / 33 L. | Synthetic linear example. Runtime snapshots cannot prove a live save. |

## Publish with MCP

1. In an authorized test Space, read `get_space` and `get_block_definition` for `custom_ui`. Check runtime availability.
2. On a connection with inline source, use `files:[{path:"index.html",source:HTML_TEXT}]`. Read the example's `data.json` as an object and use it as initial data. Call `prepare_graphics` with `operation:"preview"`, the Space ID and expected revision. Check the returned status and PNG.
3. Call `create_custom_ui` with the same files and data, the current revision, a new block ID and a stable operation ID. If a draft used Toolkit resources, reuse its returned pins. For edits, use `update_custom_ui` with the existing block ID and just the affected paths or the full intended data.
4. Check `get_custom_ui` and `get_space`. Render the saved revision at desktop and phone widths. Open the actual Space for the live actions above and verify a fresh read after any save.

On a legacy connection, base64-encode the example's HTML and use `stage_space_asset_chunk` and `publish_space_asset` at the current revision. Omit the file card. Use the returned asset ID in `files:[{path:"index.html",assetId:ASSET_ID}]` and use the new Space revision for the Custom UI write. These examples run without Toolkit dependencies.
