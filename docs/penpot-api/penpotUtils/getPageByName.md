# penpotUtils.getPageByName

```
getPageByName(name: string): Page | null
```

Returns the `Page` with the given name (case-insensitive) or `null` if not found.

Parameters
- name: string — page name (case-insensitive)

Returns
- Page | null

Example
```js
const page = penpotUtils.getPageByName('Home');
if (page) {
  penpot.openPage(page);
  return { id: page.id, name: page.name };
} else {
  return { error: 'Page not found' };
}
```
