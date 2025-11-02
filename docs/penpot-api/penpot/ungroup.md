# penpot.ungroup

```
ungroup(group, ...other): void
```

Ungroups one or more `Group` shapes into their child shapes.

Permissions: content:write

Parameters
- group: Group — the group to ungroup
- ...other: Group[] — additional groups

Returns
- void

Example
```js
const sel = penpot.selection || [];
// If the first selected shape is a group, ungroup it
if (sel.length && penpot.utils && penpot.utils.types && penpot.utils.types.isGroup && penpot.utils.types.isGroup(sel[0])) {
  penpot.ungroup(sel[0]);
}
```
