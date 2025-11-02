# penpot.createPath

```
createPath(): Path
```

Creates a Path shape.

Permissions: content:write

Returns
- Path — the newly created path

Example
```js
const path = penpot.createPath();
path.name = "My path";
// Solid fill
path.fills = [{ fillColor: "#7EFFF5" }];
```
