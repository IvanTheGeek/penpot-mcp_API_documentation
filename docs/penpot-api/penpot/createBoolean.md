# penpot.createBoolean

```
createBoolean(boolType, shapes): null | Boolean
```

Creates a Boolean shape from the given shapes using the specified operation.

Permissions: content:write

Parameters
- boolType: "union" | "difference" | "exclude" | "intersection"
- shapes: Shape[] — input shapes the operation will be applied to

Returns
- null | Boolean — the resulting Boolean shape, or null if it could not be created

Example
```js
// Union two rectangles
const a = penpot.createRectangle();
const b = penpot.createRectangle();
a.x = 0; a.y = 0; a.width = 100; a.height = 100;
b.x = 50; b.y = 50; b.width = 100; b.height = 100;

const result = penpot.createBoolean('union', [a, b]);
```
