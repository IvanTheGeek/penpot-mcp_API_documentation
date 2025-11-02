# penpot.alignHorizontal

```
alignHorizontal(shapes, direction): void
```

Aligns the given shapes horizontally relative to one of them.

Permissions: content:read

Parameters
- shapes: Shape[] — shapes to align
- direction: "center" | "left" | "right" — where the shapes will be aligned

Returns
- void

Example
```js
// Align current selection to the left
if (penpot.selection && penpot.selection.length > 1) {
  penpot.alignHorizontal(penpot.selection, "left");
}
```
