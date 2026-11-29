# Technical examples

Each folder is one independent technique using synthetic data. Read its source and adapt its useful pieces to the actual job.

| Example | Run this check | Limit |
| --- | --- | --- |
| [Rain garden](spatial/index.html) · [data](spatial/data.json) | Select Reserve and compare the highlighted chamber in plan and volume. Increase only Filter's height in the saved data. The plan footprint and unrelated chambers should stay in place. | Deliberate fixed projection; no terrain model or physical water simulation. |
| [Timber shelter](geometry/index.html) · [data](geometry/data.json) | Highlight the roof, then rotate and zoom. SVG vertices must move and both roof faces retain semantic selection. Reset restores the default camera. | Software-projected small convex mesh. Average face depth is unsuitable for general intersecting geometry. |
| [Folded shade](sketch/index.html) · [data](sketch/data.json) | Append one new annotation by editing the saved data through a second connection. Original stroke IDs, paths and positions should survive. | Bounded markup and authored strokes; no freehand authoring tool imposed on the host. |
| [Tank fill](linked/index.html) · [data](linked/data.json) | Change 10 to 11 minutes using the keyboard or tap. Number and tank change together. Reduced motion snaps the tank. Save from the editable canvas and reopen to recover 11 minutes / 33 L. | Synthetic linear example. Runtime snapshots cannot prove a live save. |

## Publish with the existing MCP tools

1. In an authorized test Space, read `get_space` and `get_block_definition` for `custom_ui`. Use its actual capabilities and revision.
2. Base64-encode the bytes of this example's `index.html` as an asset. Use `stage_space_asset_chunk` and then `publish_space_asset` with the returned chunk hash. Use a stable operation ID on the publish and read the new asset ID and revision. Omit the file card. The JSON example supplies initial state and does not need to be published as a file.
3. Call `create_custom_ui` with the current revision, a stable new block/operation ID, optional supported placement, `files: [{ "path": "index.html", "assetId": "the-returned-id" }]` and the object in `data.json`. Use an existing block ID with `update_custom_ui` for edits, and provide complete intended data only when changing it.
4. Check `get_custom_ui` and `get_space`. Render the saved revision at desktop and phone widths. Open the actual Space for the live actions above and verify a fresh read after any save.

These HTML sources are for the nadoka. QuickJS bridge, where `ui` is supplied by the runtime. To use them, publish the source into a supported Custom UI block.
