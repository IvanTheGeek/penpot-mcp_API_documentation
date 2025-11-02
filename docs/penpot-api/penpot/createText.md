# penpot.createText

```
createText(text): null | Text
```

Creates a Text shape with the specified content.

Permissions: content:write

Parameters
- text: string — the text content for the Text shape

Returns
- null | Text — the new Text shape, or null if it could not be created

Example
```js
const board = penpot.createBoard();
let text = penpot.createText("Hello Penpot");
if (!text) {
  // If called without argument some environments return null; create empty first
  text = penpot.createText();
}
if (text) {
  text.growType = 'auto-height';
  text.fontFamily = 'Work Sans';
  text.fontSize = 12;
  text.fills = [{ fillColor: '#9f05ff', fillOpacity: 1 }];
  text.strokes = [{ strokeOpacity: 1, strokeStyle: 'solid', strokeWidth: 2, strokeColor: '#deabff', strokeAlignment: 'outer' }];
  board.appendChild(text);
}
```
