# penpotUtils.getPageForShape

```
getPageForShape(shape: Shape): Page | null
```

Finds the `Page` that contains the given `shape`, or returns `null` if the shape is not part of any page in the current file.

Parameters
- shape: Shape — the shape to locate

Returns
- Page | null — the containing page or `null`

Example
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select a shape" };
}
const shape = penpot.selection[0];
const page = penpotUtils.getPageForShape(shape);
return page ? { id: page.id, name: page.name } : { error: "Shape not part of any page" };
```
