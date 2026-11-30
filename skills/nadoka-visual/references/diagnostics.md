# Read visual diagnostics honestly

A `prepare_graphics` draft preview can report `status:"failed"` alongside a returned PNG. Use the diagnostic remedy and relative file/line when available. Keep the same authored files and Space revision for a retry unless the failed call shows a reason to change them. Preview is read-only.

`render_space.rendering.diagnostics` is a bounded examination of the current reference viewport. Read both its `issues` and Custom UI `frames`. Lower slices still need separate renders.

- `TEXT_CLIPPED`: measured text extends beyond a hidden/clip ancestor. Inspect and improve fit or accessible disclosure.
- `SCROLLABLE_CONTENT`: informational; content continues in an intentionally scrollable region. Inspect useful internal slices.
- `LOW_TEXT_CONTRAST`: computed text/background ratio below 4.5, or 3 for large text. Solid backgrounds only; images, gradients, filters, shadows and transparent unresolved composites are not certified.
- `SMALL_TEXT`: measured size below 12 px. A readability heuristic, not a universal accessibility rule.
- `FONT_FALLBACK_POSSIBLE`: a named font has identical sample metrics to all tested generic fallbacks. A heuristic, not proof of the actual font or glyph coverage. Inspect actual wrapping and symbols.
- `CUSTOM_UI_RUNTIME_ERROR`: an existing bounded runtime error state. Read its diagnostic, correct the source and render again.

`coverage` reports sampling limits, truncation and cases not checked. Canvas/image/PDF pixels, interaction, persistence and screen-reader behavior are not established by this text scan. Do not replace missing measurements with a score or declare quality from zero warnings.

Use `diagramViewport` for a native Diagram and `visualViewport` for a native Visual. For Custom UI draft preview, use `scrollY` to inspect lower content when available. Open the actual saved card and inspect the expanded view if a preview cannot show the needed area.
