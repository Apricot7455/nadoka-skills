# Spatial, 3D, sketch and interactive authoring

Begin with the viewing task and inspect `get_block_definition` for `custom_ui` and the runtime on this connection. Basic geometry or a diagram can live in ordinary blocks. If an interactive connection is unavailable, publish an accessible plan, a set of annotated views or a static image appropriate to the request.

## Choose the authoring path

When the connection offers `web-bundle-v1`, use local HTML, CSS and JavaScript or the dependencies it explicitly allows. Read existing source and data first. Use `prepare_frontend` to iterate and `preview_app` for the [final review](app-review.md) where advertised. A projected DOM may lack browser methods, so test actual actions. Use the platform bridge for authorised state, respect the sandbox and omit unchanged data on a code-only update. The notes below also cover classic QuickJS authoring.

## Choose the spatial representation

- For a fixed axonometric drawing, use one projection and retain alignment between model and plan. Use the same object ID for selection and callouts. Separate layers by relative placement, shape and labels. Use scale only when units and dimensions are known.
- For interactive 3D, retain x/y/z vertices, face indices and semantic part IDs. Compute camera-relative coordinates, project them to the 2D view and sort faces by depth. Use SVG for modest selectable geometry and bounded Canvas 2D batches for dense repeated drawings. Provide external controls and a textual equivalent. The included convex mesh uses average-depth sorting, which cannot correctly order every intersecting or complex mesh.
- An isometric image, a fixed pseudo-3D SVG and an interactive projection of geometry have different affordances. A published image can communicate light or material, and reusable data can preserve editability separately.
- The QuickJS bridge has no WebGL, native browser objects or network. For a small mesh, supply bounded vertex/face JSON as Custom UI data. Use a local image when the viewer only needs a depiction of a model. A source model may be a downloadable file card where supported. Verify actual playback capability before promising it.

## Keep sketches editable

Use a handful of expressive contours, restrained secondary marks and real callout text. Give each stroke, annotation or semantic group a stable ID and a clear role. Keep the data separate from the drawing function so another agent can update one element. Preserve the original marks on incremental edits. When complexity makes a whole SVG unsuitable, rasterize only the background illustration into a published local asset and retain meaningful editable labels and lines in the foreground.

## Connect interaction and motion to meaning

Keep native controls mounted. Use `ui.on` for input, `ui.text` for values and accessible summaries, `ui.attr` for allowed attributes, and targeted `ui.html` for bounded redraws. When replacing an SVG as markup, send a complete SVG inside a stable HTML target so the parser creates SVG namespace nodes. Keep status, focus and selection outside the redraw. Sanitize dynamic markup and escape labels; never evaluate data as code.

Use `ui.frame` only during a meaningful transition and unregister it once settled. In reduced motion, apply the complete next state immediately. Keep text and controls responsive while shapes move. Save explicit choices via `ui.save`, await the acknowledgement and confirm after reopening. Use read-only renders to inspect appearance and a live writable browser for persistence checks. Use the editable canvas for save checks when an expanded card is read-only. Reopen and verify the saved state.

Static `prepare_frontend` serves a different purpose: it prepares the first view from local JSX/TSX and related sources, with no hydration or active event handlers. Use versioned classic Custom UI source and the bridge for the examples in this package.

The runtime enforces limits on markup, node count, script execution, resources, draw commands and saved state. Fetch the current definition for exact limits and check representative mobile interactions. See the [technical examples](../examples/technical/README.md) for runnable code and expected behavior.
