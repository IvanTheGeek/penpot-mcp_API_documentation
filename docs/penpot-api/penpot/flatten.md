# penpot.flatten

```
flatten(shapes): Path[]
```

Converts the given shapes into Paths. Complex shapes will have their paths merged.

Permissions: content:write

Parameters
- shapes: Shape[] — shapes to flatten

Returns
- Path[] — array of resulting paths

Example
```js
// Flatten current selection to paths
if (penpot.selection && penpot.selection.length > 0) {
  const paths = penpot.flatten(penpot.selection);
  return paths.map(p => ({ id: p.id, name: p.name }));
}
```
