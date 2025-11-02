# penpot.createBoard

```
createBoard(): Board
```

Creates a new Board (container) on the current page.

Permissions: content:write

Returns
- Board — the newly created board

Example
```js
const board = penpot.createBoard();
// Add a layout if needed
board.addGridLayout();
// Or Flex
board.addFlexLayout();

// Create a shape and append to the board
const rect = penpot.createRectangle();
rect.name = "Example rectangle";
board.appendChild(rect);
```
