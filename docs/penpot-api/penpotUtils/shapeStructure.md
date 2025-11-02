# penpotUtils.shapeStructure

```
shapeStructure(shape: Shape, maxDepth?: number): {
  id: string;
  name?: string;
  type: string;
  children?: any[];
}
```

Returns a concise, recursive structure of a shape subtree: `id`, `name`, `type`, and (optionally) `children` up to `maxDepth` levels.

Parameters
- shape: Shape — the root shape to describe
- maxDepth?: number — how many levels of children to include; if omitted, includes full depth

Returns
- Object — plain JSON‑serializable object with `id`, `name`, `type`, and optional `children`

Examples
```js
// Get a shallow structure of the active page root (2 levels)
const root = penpot.root;
return penpotUtils.shapeStructure(root, 2);
```

```js
// Inspect a selected shape subtree up to 3 levels
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select a shape" };
}
return penpotUtils.shapeStructure(penpot.selection[0], 3);
```
