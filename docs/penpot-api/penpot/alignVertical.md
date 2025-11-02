# penpot.alignVertical

```
alignVertical(shapes, direction): void
```

Aligns the given shapes vertically relative to one of them.

Permissions: content:read

Parameters
- shapes: Shape[] — shapes to align
- direction: "center" | "top" | "bottom" — where the shapes will be aligned

Returns
- void

Example
```js
// Align current selection to the top
if (penpot.selection && penpot.selection.length > 1) {
  penpot.alignVertical(penpot.selection, "top");
}
```
