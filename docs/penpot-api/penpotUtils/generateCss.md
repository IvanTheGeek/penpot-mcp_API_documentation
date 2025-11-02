# penpotUtils.generateCss

```
generateCss(shape: Shape): string
```

Generates CSS for a single `shape`. Internally ensures the correct page is open, then delegates to `penpot.generateStyle`.

Notes
- Throws an error if the shape is not part of any page in the current file.
- Includes children in the generated CSS.

Parameters
- shape: Shape — the shape to generate CSS for

Returns
- string — CSS string

Example
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select a shape" };
}
const shape = penpot.selection[0];
const css = penpotUtils.generateCss(shape);
return css;
```
