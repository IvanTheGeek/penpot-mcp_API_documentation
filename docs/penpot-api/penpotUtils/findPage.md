# penpotUtils.findPage

```
findPage(predicate: (page: Page) => boolean): Page | null
```

Finds a `Page` in the current file that matches the given predicate.

Parameters
- predicate: (page: Page) => boolean — test to select the desired page

Returns
- Page | null — the first matching page or `null`

Example
```js
// Find a page whose name starts with "Home"
const page = penpotUtils.findPage(p => p.name && p.name.toLowerCase().startsWith("home"));
if (page) {
  penpot.openPage(page);
  return { id: page.id, name: page.name };
}
return { error: "No matching page" };
```
