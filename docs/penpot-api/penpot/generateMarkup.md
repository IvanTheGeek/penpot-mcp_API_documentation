# penpot.generateMarkup

```
generateMarkup(shapes, options?): string
```

Generates markup (HTML or SVG) for the given shapes.

Permissions: content:read

Parameters
- shapes: Shape[]
- options?: {
  type?: "html" | "svg"
}

Returns
- string — HTML or SVG markup

Example
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select one or more shapes" };
}
// HTML markup
const html = penpot.generateMarkup(penpot.selection, { type: "html" });
// SVG markup
const svg = penpot.generateMarkup(penpot.selection, { type: "svg" });
return { html, svg };
```
