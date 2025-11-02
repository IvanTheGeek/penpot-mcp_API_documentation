# penpotUtils.findShapeById

```
findShapeById(id: string): Shape | null
```

Finds a shape anywhere in the active page by its `id`.

Parameters
- id: string — the shape id to search for

Returns
- Shape | null — the matching shape or `null` if not found

Example
```js
// Get a shape id from current selection and look it up again
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select a shape" };
}
const id = penpot.selection[0].id;
const shape = penpotUtils.findShapeById(id);
return shape ? penpotUtils.shapeStructure(shape, 1) : { error: "Shape not found" };
```
