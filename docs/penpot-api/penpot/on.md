# penpot.on

```
on<T>(type, callback, props?): symbol
```

Registers an event listener.

Permissions: content:read (for most events)

Event types
- `pagechange`: callback receives the new Page
- `shapechange`: requires `props.shapeId`; callback receives the changed Shape
- `selectionchange`: callback receives the new selection ids: string[]
- `themechange`: callback receives the new theme: "dark" | "light"
- `documentsaved`: callback receives a void event after save

Parameters
- type: string — event type (see above)
- callback: (event) => void — handler invoked on event
- props?: { [key: string]: unknown } — extra props for specific events (e.g., `{ shapeId }`)

Returns
- symbol — listener id to be passed to `penpot.off`

Examples
```js
// Log when the page changes
const id = penpot.on('pagechange', page => {
  console.log('New page:', page.name);
});

// Observe the first selected shape for changes
if (penpot.selection && penpot.selection[0]) {
  const sid = penpot.on('shapechange', shape => {
    console.log('Shape changed:', shape.id, shape.name);
  }, { shapeId: penpot.selection[0].id });
}
```
