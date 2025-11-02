# penpot.distributeVertical

```
distributeVertical(shapes): void
```

Distribute shapes vertically with equal gaps between them.

Permissions: content:read

Parameters
- shapes: Shape[] — shapes to distribute

Returns
- void

Example
```js
// Distribute current selection vertically
if (penpot.selection && penpot.selection.length > 2) {
  penpot.distributeVertical(penpot.selection);
}
```
