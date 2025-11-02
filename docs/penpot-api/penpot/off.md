# penpot.off

```
off(listenerId): void
```

Removes a previously registered event listener.

Permissions: none (paired with `on`)

Parameters
- listenerId: symbol — id returned by `penpot.on`

Returns
- void

Example
```js
// Listen to selection changes, then unsubscribe
const id = penpot.on('selectionchange', ids => {
  console.log('Selection changed to ids:', ids);
});
// Later
penpot.off(id);
```
