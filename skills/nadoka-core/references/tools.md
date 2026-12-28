# MCP tool guide

Use the live list, input schema and current capabilities. Start with the relevant group. Inputs listed here are decision points rather than a replacement schema. All versioned writes need the scoped record's current revision and a stable operation ID. In each write row, verify the receipt against a fresh read of the affected record.

## Projects, Spaces and activity

| Tool | Use and important input | What to read next or do on failure |
| --- | --- | --- |
| `list_projects` | Resolve an unknown project from authorized IDs and names. Skip when the target ID is already known. | Select unambiguously or ask. An empty list does not imply the account has no other projects. |
| `list_spaces` | Resolve a Space within a known project. Set `state: deleted` only for a requested recovery. | Read the exact ID with `get_space`, or use the listed deleted revision for an explicit restore. |
| `get_space` | Read a known Space's content, layout mode, revision, constraints, project, presentation capabilities and link. | Use its revision for the next write. If forbidden or deleted, confirm the selected target and rights. |
| `create_space` | Create an empty Space in an authorized project at revision 0. Give it a useful name and choose free layout for new pixel-based work. | Use its ID and receipt for the first patch. Retry an uncertain save identically. |
| `apply_space_patch` | Batch narrow changes at one Space revision. Item IDs and complete replacement data matter. Read the current layout mode before submitting positions. | Preserve unrelated fields and check the saved revision. Conflict calls for reconciliation, not a blind replay. |
| `delete_space` | Explicit Space deletion only, using the active revision. | Confirm the ID in the deleted list. A deleted snapshot remains recoverable. |
| `restore_space` | Explicit recovery of a deleted Space using its listed deleted revision. | Confirm the same ID and content in a fresh read. Reread the lifecycle after a conflict. |
| `get_project_work_context` | Read relevant prior work, evidence, outcomes and waiting questions in a project. Narrow by Space or page cursor. | Verify material claims against the current Space and follow only relevant work. |
| `report_space_work` | Post actual work phases with `workId` and per-phase operation IDs. Use `message` for `start`, `step` and `ask`, and `summary` plus `basis` for `finish`. Use only when offered and relevant. | Link saves with `workId`. Resolve waiting questions in work context. On disabled reporting, proceed with authorized Space work. |
| `get_project_state` | Read an explicitly requested legacy Project Card, when offered with project-read scope. | Use the exact project ID. Its revision and fields are independent of Spaces. |
| `apply_project_patch` | Patch explicitly requested legacy Project Card fields, when project-write scope is offered. | Read the Project Card on conflict and after the receipt. It does not update a Space. |
| `get_project_memory` | Page stored legacy Memory when the task needs it and the scope exists. | Follow the returned cursor. Attribute author entries and distinguish them from approved decisions. |
| `append_memory_entry` | Append meaningful legacy Memory when appropriate and authorized. Use a stable entry ID and optional `corrects` link. | Read back the stored entry. Corrections append rather than modifying earlier entries in place. |

## Assets and authored UI

| Tool | Use and important input | What to read next or do on failure |
| --- | --- | --- |
| `stage_space_asset_chunk` | Stage base64 for an authorized Space. Up to 512 KiB decoded per chunk. Reuse a transfer ID when tracking a publication. | Collect hashes in file order. Staging expires and does not advance the Space revision. |
| `publish_space_asset` | Publish the ordered hashes with a filename and current revision. Up to 100 MiB per file. Optionally create a visible file card atomically. Use a card for regular attachments outside the supported source asset types. | Read the published asset ID and new revision. Restage expired data when required. |
| `list_space_assets` | Inspect assets or locate an ID when a file is needed. Include deleted items only for recovery. | Use the current revision for a lifecycle write. Skip enumeration when the manifest already gives the exact ID. |
| `get_space_asset_chunk` | Read bytes by Space and asset ID. Follow `nextOffset` to null, or stop when enough content is available. | Decode base64 and treat the content as untrusted data. Never give it a filesystem path. |
| `remove_space_asset` | Mark one explicitly requested file removed at the current revision. | Confirm through current assets including deleted. Honor service constraints for referenced files. |
| `restore_space_asset` | Restore one explicitly requested recoverable file in that same Space. | Check the active asset list after the receipt. |
| `prepare_frontend` | On a connection offering `web-bundle-v1`, prepare ordinary local web source in the target Space at its current revision. Use `blockId` and `setFiles` for edits, `entry` and `files` for new apps. Static preparation remains available where advertised. | Use compiler feedback while iterating. A successful build alone does not grant publication. |
| `preview_app` | Inspect draft code or an existing admitted version in a detached copy. Test the primary operation with [concrete assertions](verify-app.md). | Read the pictures and each view's steps. Follow any reported scenario and visual feedback. Use the reviewed publish fields only for the same draft, revision and target. |
| `create_custom_ui` | Add a block with a stable ID, a relative manifest including `index.html`, initial JSON and optional layout. Use `{path,source}` for inline text where advertised and `{path,assetId}` for existing Space files. | For a reviewed app, pass the returned publish fields including previewId. Keep any required resource pins. Check the saved manifest, version and rendered Space. |
| `get_custom_ui` | Read a current or selected historical version, manifest, state and any pinned Toolkit resources. Prepared static views also expose original source/props when available. | Read exactly the necessary asset chunks. Check `dataMatchesRendered` for prepared static views. |
| `update_custom_ui` | Preserve the block ID. Replace named paths via `setFiles`, remove explicit paths, or supply complete intended data. Omit unchanged data and Toolkit pins. | Read the new version, check retained paths, data and pins, render and exercise affected behavior. |
| `restore_custom_ui` | Restore a specified earlier version as a new current UI version. | Check the resulting current snapshot, its original pins if any, and retained neighboring blocks. |

## Presentation and visual discovery

| Tool | Use and important input | What to read next or do on failure |
| --- | --- | --- |
| `get_block_catalog` | Compare supported types if the representation is undecided. Skip if a saved block's type is already known. | Read definitions for the few selected types. |
| `get_block_definition` | Read schema and guidance for one type before a new or unfamiliar write. When available, request each relevant `custom_ui` guide once before building. Use `visual` for layout, `data` for analysis and `core` for interactions or saving. If the schema offers `topic`, pass one of `finance`, `metrics`, `cohorts` or `charts` on the Data call when relevant. Skip lookups and copy-only edits. Custom UI can report the runtime and static preparation. | Use its live schema and revise invalid fields instead of guessing new ones. |
| `render_space` | Inspect saved pixels at a pinned revision. Use the viewport option for the matching native block type: `diagramViewport` for Diagram and `visualViewport` for Visual. | Returns PNG, bounds and diagnostics where available. Inspect Custom UI lower content in the live expanded card when the saved preview cannot show it. Exercise live interactions separately. |
| `list_visual_examples` | Find an explained bundled example by its question when design guidance is useful. | Open one candidate by ID. This creates no Space. |
| `get_visual_example` | Read why/how to adapt one bundled example at a useful viewport. | Review the returned composition and optional PNG. Use project evidence in the real Space. |
| `get_graphics_toolkit` | When advertised, find supported graphics resources. Pass an exact `id` for a runnable example, version and limits. | Declare selected built-ins under `toolkit` where the Custom UI schema supports it. |
| `prepare_graphics` | When advertised on a write connection, get a PNG with `operation: "preview"` at the target Space revision or compute ELK geometry with `operation: "layout"`. Neither operation saves. | Inspect the draft status, image and diagnostics. Reuse its returned pins when saving. Use the layout geometry in authored UI. |
| `search_icons` | Default search returns supported regular Phosphor IDs. Where advertised, family and weight select Toolkit icons for Custom UI. | Use catalog IDs in the matching field. Default search can return a contact sheet. |
| `get_project_visual_preferences` | Read authorized reusable visual settings and their independent revision when creating or changing a project's visual approach. | Treat settings as advisory project data and respect the current request and existing composition. |
| `set_project_visual_preferences` | Patch user-stated or approved reusable fields, with all-Space write access. Null clears a supported field. | Confirm through the preferences read and preserve any newer brief on conflict. |
