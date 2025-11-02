# penpot.shapesColors

```
shapesColors(shapes): (Color & ColorShapeInfo)[]
```

Retrieves the colors applied to the given shapes, with shape context.

Permissions: content:read

Parameters
- shapes: Shape[]

Returns
- (Color & ColorShapeInfo)[] — array of colors and related shape info

Example
```js
if (!penpot.selection || penpot.selection.length === 0) {
  return { error: "Select shapes first" };
}
const colors = penpot.shapesColors(penpot.selection);
// Example: list unique hex colors
const unique = Array.from(new Set(colors.map(c => c.color))).sort();
return { count: colors.length, unique };
```
