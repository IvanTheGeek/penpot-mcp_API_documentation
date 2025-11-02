# penpot.createRectangle

```
createRectangle(): Rectangle
```

Creates a Rectangle shape.

Permissions: content:write

Returns
- Rectangle — the newly created rectangle

Example
```js
const shape = penpot.createRectangle();
shape.name = "Example rectangle";
// Solid fill
shape.fills = [{ fillColor: "#7EFFF5" }];
// Stroke
shape.strokes = [{ strokeColor: "#2e3434", strokeStyle: "solid", strokeWidth: 2, strokeAlignment: "center" }];
// Corner radius
shape.borderRadius = 8;
```
