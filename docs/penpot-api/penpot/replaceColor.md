# penpot.replaceColor

```
replaceColor(shapes, oldColor, newColor): void
```

Replaces a color used in the given shapes with a new color.

Permissions: content:write

Parameters
- shapes: Shape[]
- oldColor: Color — color to search for
- newColor: Color — color to apply

Returns
- void

Examples
```js
// Replace the first detected color in the selection with black
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select shapes first" };
}
const colors = penpot.shapesColors(penpot.selection);
if (colors.length === 0) {
  return { error: "No colors found in selection" };
}
const oldColor = colors[0];
const newColor = { color: "#000000" }; // Example target color
penpot.replaceColor(penpot.selection, oldColor, newColor);
```

```js
// Replace a specific color code throughout selection
const oldColor = { color: "#FF0000" };
const newColor = { color: "#00FF00" };
penpot.replaceColor(penpot.selection, oldColor, newColor);
```
