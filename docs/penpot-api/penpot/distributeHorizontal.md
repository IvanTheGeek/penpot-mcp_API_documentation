# penpot.distributeHorizontal

```
distributeHorizontal(shapes): void
```

Distribute shapes horizontally with equal gaps between them.

Permissions: content:read

Parameters
- shapes: Shape[] — shapes to distribute

Returns
- void

Example
```js
// Distribute current selection horizontally
if (penpot.selection && penpot.selection.length > 2) {
  penpot.distributeHorizontal(penpot.selection);
}
```
