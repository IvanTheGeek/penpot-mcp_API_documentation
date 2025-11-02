1. Enumerate API surface via MCP and list callable members for `penpot` and `penpotUtils`.
2. Create docs scaffold in `docs/penpot-api/` with indexes for `penpot` and `penpotUtils`.
3. Generate per‑function Markdown for all `penpot` methods (signatures, params, returns, permissions, examples).
4. Generate per‑function Markdown for all `penpotUtils` helpers (inferred signatures, behavior, runnable examples).
5. Verify completeness against enumerated keys, finalize, and provide regeneration instructions.


### What I delivered
- Enumerated the live Penpot API via the MCP connection and generated detailed Markdown docs for every available API call on both `penpot` (core) and `penpotUtils` (helpers).
- Included signatures, parameters, return types, required permissions, and runnable example snippets for each call.
- Added clear index pages and regeneration notes.

### Where to find the docs
- Index: `docs/penpot-api/README.md`
- Core API index: `docs/penpot-api/penpot/README.md`
- Helper API index: `docs/penpot-api/penpotUtils/README.md`
- Per‑API call pages (examples):
    - `docs/penpot-api/penpot/alignHorizontal.md`, `alignVertical.md`, `closePlugin.md`, `createBoard.md`, `createBoolean.md`, `createEllipse.md`, `createPage.md`, `createPath.md`, `createRectangle.md`, `createShapeFromSvg.md`, `createShapeFromSvgWithImages.md`, `createText.md`, `distributeHorizontal.md`, `distributeVertical.md`, `flatten.md`, `generateFontFaces.md`, `generateMarkup.md`, `generateStyle.md`, `group.md`, `off.md`, `on.md`, `openPage.md`, `openViewer.md`, `replaceColor.md`, `shapesColors.md`, `ungroup.md`, `uploadMediaData.md`, `uploadMediaUrl.md`.
    - `docs/penpot-api/penpotUtils/getPages.md`, `getPageById.md`, `getPageByName.md`, `findPage.md`, `getPageForShape.md`, `findShape.md`, `findShapes.md`, `findShapeById.md`, `shapeStructure.md`, `generateCss.md`.

### Notes
- Examples are written to be run via `mcp_penpot_execute_code` with a connected Penpot file (selection‑aware where applicable).
- Permission requirements are surfaced per call (`content:read` or `content:write`).
- The content was generated against your current live API surface; if the plugin/API changes, re‑generate to update.

### How to regenerate
Ask: “Regenerate Penpot API docs” and ensure the Penpot MCP Plugin is online. I will:
1) Re‑enumerate `penpot` and `penpotUtils` members
2) Fetch structured docs where available
3) Rebuild `docs/penpot-api/` files with updated examples and details.


