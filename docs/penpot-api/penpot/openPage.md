# penpot.openPage

```
openPage(page): void
```

Opens the given Page in the editor.

Permissions: content:read

Parameters
- page: Page — the page to open

Returns
- void

Example
```js
// Create a page and switch to it
const page = penpot.createPage();
page.name = "Docs Demo";
penpot.openPage(page);
```
