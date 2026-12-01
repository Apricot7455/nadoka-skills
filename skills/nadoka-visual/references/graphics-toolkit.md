# Graphics Toolkit

Use built-in resources when they help communicate the subject or make a meaningful edit easier. Native SVG, CSS and registered blocks remain suitable for straightforward geometry and labels.

## Discover, preview and save

1. Read the target Space and the live Custom UI definition. When offered, call `get_graphics_toolkit({id:"roughjs"})` or request the relevant category. An exact ID returns the version, limits and a runnable example. Use its `authoring.files` and `authoring.toolkit` for guest resources.
2. On a write connection, call `prepare_graphics` with `operation:"preview"`, the Space ID and current `expectedRevision`. For a new card provide `files` including `index.html`. Use `{path,source}` for authored text and `{path,assetId}` for already published files. For an existing card pass `blockId` and any `setFiles` or `removeFiles`. Omitted data and Toolkit resources retain the saved values for that draft.
3. Inspect the PNG and `status`. If it fails, use its bounded `diagnostics` to address the specific issue. Use a 390 px view and lower slices when the work needs them. No file, block or revision is created by preview.
4. Save the same authored files, data and returned `toolkit` pins through `create_custom_ui` or `update_custom_ui` with the current revision and a stable operation ID. Leave unchanged paths and Toolkit pins out of updates. An explicit empty Toolkit clears the selection. After the receipt, read the snapshot again, inspect the saved card and try any promised interactions.

For an older connection, use supported native markup and the [legacy asset instructions](../examples/technical/README.md#publish-with-mcp). Consult the inputs advertised by the connection before submitting a manifest.

## Choose a tool by the behavior you need

| Need | Built-in resource | Guest API or use |
| --- | --- | --- |
| Stable hand-drawn edges, sketch texture or hatch | `roughjs` | `nadokaGraphics.roughjs.generator()` with shape methods and `toPaths()`. Use a constant seed per object. |
| Tapered or variable-width marks | `perfect-freehand` | `nadokaGraphics["perfect-freehand"].getStroke(points, options)`. Supply a pressure profile when needed. |
| Curves, area and data-driven geometry | `d3-shape`, `d3-scale` | `nadokaGraphics[id]` exposes the supported geometry or scale functions. Retain source values and meaningful units. |
| Coherent motion | `d3-ease`, `d3-interpolate` | Use easing and number/color interpolation inside bounded `ui.frame` callbacks. Handle reduced motion and cancel the callback when settled. |
| Nested or densely connected diagrams | `elk` | See [layout](#compute-elk-layout) for validated geometry and local edits. |
| Icons, type and material | `icon`, `font` and `material` catalog categories | Declare selected exact IDs in `toolkit.icons`, `toolkit.fonts` or `toolkit.materials`. Use the returned examples for SVG, CSS family and material definitions. |

Use `search_icons` with an advertised family and, for Phosphor, a weight to find namespaced Toolkit IDs. The default Phosphor search still serves the native icon fields. Within authored SVG, give material fragment IDs a local name and use icons with a visible or accessible label where appropriate.

The guest runs classic JavaScript in QuickJS. Generate data with Toolkit functions and draw through the bridge. DOM, CDN scripts, modules, network and native canvas contexts are unavailable in guest code.

## Keep geometry editable

Keep semantic IDs, points, topology and style options as data. Generate only the affected path, transform or layer on a local edit. For example, declare `toolkit:{dependencies:["roughjs"]}` with markup containing an SVG path `id="panel-outline"` and use this classic script.

```js
const g = nadokaGraphics.roughjs.generator();
const panel = g.path("M8 38 L34 12 L78 18 L100 40 Z", {seed: 73, roughness: 0.8});
ui.attr("panel-outline", "d", g.toPaths(panel)[0].d);
```

Use `getStroke()` output as a closed polygon while retaining its input points. For changing paths, D3 Shape can emit a bounded `d` from named anchor points. Use the current definition for runtime budgets. For a long SVG attribute, round coordinates to a precision appropriate for the view or draw independent groups while keeping closed fills intact. Inspect the frame after changing precision or splitting paths.

### Fit a Rough.js hatch through the SVG attribute limit

Declare `roughjs` in `toolkit.dependencies`. Give the hatch and outline separate paths so each `ui.attr()` update has its own 4,096-character budget. This example rounds the generated path coordinates to 0.1 SVG unit without changing the editable points or the seed.

```html
<svg viewBox="0 0 152 98" role="img" aria-label="Hatched polygon study">
  <path id="surface-hatch" fill="none" stroke="#ad6849" stroke-width="1"/>
  <path id="surface-outline" fill="none" stroke="#34352b" stroke-width="1.25"/>
</svg>
```

```js
const generator = nadokaGraphics.roughjs.generator();
const points = [[10, 64], [30, 12], [113, 18], [140, 50], [100, 86], [23, 82]];
const shape = generator.polygon(points, {
  seed: 73, roughness: 0.8, fill: "#ad6849", fillStyle: "hachure", hachureGap: 4,
});
const [hatch, outline] = generator.toPaths(shape);
const compact = d => d.replace(/-?(?:\d+(?:\.\d*)?|\.\d+)(?:e[+-]?\d+)?/gi,
  token => String(Number(Number(token).toFixed(1))));
ui.attr("surface-hatch", "d", compact(hatch.d));
ui.attr("surface-outline", "d", compact(outline.d));
```

With the built-in Rough.js 4.6.6, the sample hatch goes from 8,106 to 2,353 characters. Check each compact path's length and inspect the hatch at the intended display sizes. If a layer remains too long, lower the hatch density or split independent strokes at subpath boundaries. Keep closed fills intact.

## Compute ELK layout

Use the ordinary Diagram block if its existing layout fits the task. For authored diagrams that benefit from grouping, orthogonal routes or stable local changes, read `get_graphics_toolkit({id:"elk"})` for the input example. Send `prepare_graphics({operation:"layout",algorithm:"layered",direction:"right",graph})` with graph version 1. Use stable IDs for the nodes, edges, groups and ports. `direction:"down"` is also available.

Use the returned node and group boxes, port points, routed segments and edge label bounds when composing your own SVG or Custom UI. Keep the graph and visual styling separate from the calculated geometry. With `mode:"local"` and `previousGeometry`, the tool can preserve unaffected positions while updating a connection or moving and pinning a node. Resolve an explicit conflict before saving changes. At phone width, keep the overview navigable and provide a legible focus on the selected group or a vertical reading path for the main relationships.
