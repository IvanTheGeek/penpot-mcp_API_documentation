# penpot.createEllipse

```
createEllipse(): Ellipse
```

Creates an Ellipse shape.

Permissions: content:write

Returns
- Ellipse — the newly created ellipse shape

Example
```js
const shape = penpot.createEllipse();
shape.name = "Example ellipse";
// Solid fill
shape.fills = [{ fillColor: "#7EFFF5" }];
// Gradient fill
shape.fills = [{
  fillColorGradient: {
    type: "linear",
    startX: 0.5, startY: 0, endX: 0.5, endY: 1, width: 1,
    stops: [
      { color: "#003ae9", opacity: 1, offset: 0 },
      { color: "#003ae9", opacity: 0, offset: 1 }
    ]
  }
}];
```
