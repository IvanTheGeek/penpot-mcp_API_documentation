# penpotUtils.findShape

```
findShape(predicate: (shape: Shape) => boolean, root?: Shape | null): Shape | null
```

Depth‑first search for the first shape matching `predicate`, starting at `root` (defaults to the active page root).

Parameters
- predicate: (shape: Shape) => boolean — test to select a shape
- root?: Shape | null — optional subtree root; default is `penpot.root`

Returns
- Shape | null — first matching shape or `null`

Examples
```js
// Find a shape whose name contains "button"
const match = penpotUtils.findShape(s => s.name && s.name.toLowerCase().includes("button"));
return match ? { id: match.id, name: match.name, type: match.type } : { error: "No match" };
```

```js
// Restrict the search to the current selection's first shape subtree
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select a shape" };
}
const root = penpot.selection[0];
const match = penpotUtils.findShape(s => s.type === 'Text', root);
return match ? penpotUtils.shapeStructure(match, 1) : { error: "No text found" };
```
