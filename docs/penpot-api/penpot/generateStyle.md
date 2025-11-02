# penpot.generateStyle

```
generateStyle(shapes, options?): string
```

Generates CSS styles for the given shapes.

Permissions: content:read

Parameters
- shapes: Shape[]
- options?: {
  type?: "css",
  withPrelude?: boolean,
  includeChildren?: boolean
}

Returns
- string — CSS string

Example
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select one or more shapes" };
}
const css = penpot.generateStyle(penpot.selection, { type: "css", includeChildren: true });
return css;
```
