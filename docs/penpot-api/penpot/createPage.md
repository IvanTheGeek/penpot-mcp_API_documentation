# penpot.createPage

```
createPage(): Page
```

Creates a new Page in the current file.

Permissions: content:write

Returns
- Page — the newly created page

Example
```js
const page = penpot.createPage();
page.name = "New Page";
// Switch to the new page
penpot.openPage(page);
```
