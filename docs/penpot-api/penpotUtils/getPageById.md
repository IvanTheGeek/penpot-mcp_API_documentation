# penpotUtils.getPageById

```
getPageById(id: string): Page | null
```

Returns the `Page` with the given id or `null` if not found.

Parameters
- id: string — page id

Returns
- Page | null

Example
```js
const pages = penpotUtils.getPages();
if (pages.length === 0) return { error: "No pages in file" };
const page = penpotUtils.getPageById(pages[0].id);
return page ? { id: page.id, name: page.name } : null;
```
