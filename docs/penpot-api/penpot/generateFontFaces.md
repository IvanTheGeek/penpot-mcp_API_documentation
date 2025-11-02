# penpot.generateFontFaces

```
generateFontFaces(shapes): Promise<string>
```

Generates `@font-face` CSS needed to render the given shapes.

Permissions: content:read

Parameters
- shapes: Shape[]

Returns
- Promise<string> — CSS containing `@font-face` declarations

Example
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select one or more shapes" };
}
const css = await penpot.generateFontFaces(penpot.selection);
return css;
```
