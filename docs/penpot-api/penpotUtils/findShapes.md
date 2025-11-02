# penpotUtils.findShapes

```
findShapes(predicate: (shape: Shape) => boolean, root?: Shape): Shape[]
```

Finds all shapes matching `predicate`, searching depth‑first from `root` (defaults to the active page root).

Parameters
- predicate: (shape: Shape) => boolean — test to select a shape
- root?: Shape — optional subtree root; default is `penpot.root`

Returns
- Shape[] — all matching shapes (possibly empty)

Examples
```js
// All shapes whose name contains "button"
const matches = penpotUtils.findShapes(s => s.name && s.name.toLowerCase().includes("button"));
return matches.map(s => ({ id: s.id, name: s.name, type: s.type }));
```

```js
// All Text nodes under the selected group only
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select a container shape" };
}
const root = penpot.selection[0];
const texts = penpotUtils.findShapes(s => s.type === 'Text', root);
return texts.map(s => ({ id: s.id, name: s.name }));
```
