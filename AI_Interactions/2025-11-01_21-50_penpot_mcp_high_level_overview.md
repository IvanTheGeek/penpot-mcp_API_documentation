### Penpot MCP High‑Level Overview

#### What this is
This document summarizes how to interact with a connected Penpot design project through the MCP (Model Context Protocol) tools available in this environment. It highlights the core Penpot concepts, the primary API objects, and the MCP tools you can invoke, with ready‑to‑run code examples.

---

### Prerequisites
- The Penpot design project must be connected to the MCP server via the Penpot MCP Plugin.
- You have access to the following MCP tools in this environment:
  - `mcp_penpot_execute_code` — run JavaScript against the Penpot Plugin API.
  - `mcp_penpot_penpot_api_info` — fetch Penpot API documentation for types/members.
  - `mcp_penpot_export_shape` — export a shape (by id or current selection) to PNG/SVG.
  - `mcp_penpot_high_level_overview` — returns this high‑level overview text (for quick reference).

Notes and guardrails:
- When transferring styles from design to code, strictly adhere to the design. Do not invent missing values (avoid “creative” colors).
- Do not log information you also return from `execute_code` — otherwise you will receive duplicated data.

---

### Core Penpot Concepts
- Pages and root:
  - A Penpot project contains one or more `Page` objects.
  - Each `Page` has a tree of shapes, with the root accessible via `page.root`.
- Shapes hierarchy:
  - Shapes are organized hierarchically. The `Shape` type is a union of container shapes and low‑level shapes.
  - Common containers: `Board` (high‑level grouping), `Group` (lower‑level grouping).
  - Low‑level shapes: `Rectangle`, `Path`, `Text`, `Ellipse`, `Image`, `Boolean`, `SvgRaw`.
  - Each shape exposes its concrete kind via the `type` field; most share `ShapeBase` properties.

---

### Key API Objects
- `penpot` (Penpot Plugin API root):
  - `penpot.selection` — array of currently selected shapes in the UI.
  - `penpot.root` — root shape of the active page.
  - `penpot.generateStyle(shapes, options)` — generate CSS for shapes.
  - `penpot.generateMarkup(shapes, options)` — generate HTML/SVG markup for shapes.
- `penpotUtils` (helper utilities, not official API but provided in this environment):
  - `getPages(): { id: string; name: string }[]`
  - `getPageById(id: string): Page | null`
  - `getPageByName(name: string): Page | null`
  - `shapeStructure(shape: Shape, maxDepth?: number): object` — returns a concise, recursive structure (id, name, type, children).
  - `findShapeById(id: string): Shape | null`
  - `findShape(predicate: (shape: Shape) => boolean, root?: Shape | null): Shape | null`
  - `findShapes(predicate: (shape: Shape) => boolean, root?: Shape | null): Shape[]`

---

### MCP Tools You Can Call
- Execute code in the plugin context:
  - Tool: `mcp_penpot_execute_code`
  - Purpose: run JavaScript that can access `penpot`/`penpotUtils` and return results.
- Fetch API docs:
  - Tool: `mcp_penpot_penpot_api_info`
  - Purpose: retrieve documentation for a specific type/member.
- Export shape:
  - Tool: `mcp_penpot_export_shape`
  - Purpose: export a shape (by id or the current selection) as PNG or SVG.
- Quick overview:
  - Tool: `mcp_penpot_high_level_overview`
  - Purpose: return a textual, high‑level summary of the API and tools.

---

### Ready‑to‑Run Examples (execute_code)
All examples below are intended for `mcp_penpot_execute_code`. They should contain only a `return` statement for the data you want; avoid logging the same data.

1) List pages
```js
return penpotUtils.getPages();
```

2) Get the active page root structure (shallow)
```js
const root = penpot.root; // root of the active page
return penpotUtils.shapeStructure(root, 2); // adjust depth as needed
```

3) Generate CSS for the current selection (including children)
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "No selection. Please select one or more shapes." };
}
return penpot.generateStyle(penpot.selection, { type: "css", withChildren: true });
```

4) Generate HTML/SVG markup for the current selection
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "No selection. Please select one or more shapes." };
}
return penpot.generateMarkup(penpot.selection, { withChildren: true });
```

5) Find shapes by name (anywhere)
```js
const matches = penpotUtils.findShapes(s => s.name && s.name.toLowerCase().includes("button"));
return matches.map(s => ({ id: s.id, name: s.name, type: s.type }));
```

6) Find a shape by id and inspect its subtree
```js
const targetId = "REPLACE_WITH_SHAPE_ID"; // e.g. from a previous query
const node = penpotUtils.findShapeById(targetId);
return node ? penpotUtils.shapeStructure(node, 3) : { error: "Shape not found" };
```

---

### Exporting Shapes
Use `mcp_penpot_export_shape` to export a shape to PNG or SVG.

- Export the currently selected shape as PNG (returned directly):
  - `shapeId`: `selection`
  - `format`: `png`

- Export a specific shape id as SVG and save to a file:
  - `shapeId`: your shape id (string)
  - `format`: `svg`
  - `filePath`: e.g. `/tmp/hero.svg`

Example call parameters (conceptual):
```json
{
  "shapeId": "selection",
  "format": "png"
}
```

---

### Fetching API Docs
Use `mcp_penpot_penpot_api_info` to inspect the API. For example:
- Type docs:
  - `type`: `Text`
- Member docs:
  - `type`: `Text`, `member`: `content` (if applicable)

This returns structured documentation for the requested type/member.

---

### Best Practices & Tips
- Be precise with generated code:
  - Always mirror the design exactly; don’t guess styles or colors.
  - Prefer `withChildren: true` when you need full subtree CSS/markup.
- Selection handling:
  - Many operations target the current selection; if empty, instruct the user to select elements first.
- Error handling in snippets:
  - Return clear error objects (e.g., `{ error: "..." }`) instead of throwing, for easier UI handling.
- Performance:
  - Limit `shapeStructure` depth; large pages can be expensive to traverse.
- Fonts and assets:
  - When exporting or generating markup, ensure required fonts/assets are available.

---

### Troubleshooting
- Connection timeouts:
  - Ensure the Penpot MCP Plugin is running and the design is connected to the MCP server.
  - Re‑open the design or restart the MCP plugin if repeated timeouts occur.
- Empty selection warnings:
  - Ask the user to select the intended shapes in the Penpot UI.
- Missing permissions:
  - Verify your user has access to the target Penpot file and pages.

---

### Next Steps
- If you want us to run one of the example snippets on your current design selection, say which snippet and we’ll execute it.
- To export assets, specify the `shapeId` (or ask us to use `selection`) and the desired format (`png` or `svg`).
- To target a specific page or shape, provide the page name/id or shape id.
