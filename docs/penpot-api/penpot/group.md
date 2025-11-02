# penpot.group

```
group(shapes): null | Group
```

Groups the specified shapes into a `Group`.

Permissions: content:write

Parameters
- shapes: Shape[] — shapes to group

Returns
- null | Group — the created group, or null if grouping failed

Example
```js
const selected = penpot.selection || [];
if (selected.length > 1) {
  const group = penpot.group(selected);
  return group ? { id: group.id, name: group.name } : { error: "Could not group" };
}
```
