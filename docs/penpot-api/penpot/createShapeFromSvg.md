# penpot.createShapeFromSvg

```
createShapeFromSvg(svgString): null | Group
```

Creates a Group from an SVG string.

Permissions: content:write

Parameters
- svgString: string — SVG markup representing the shapes to create

Returns
- null | Group — the newly created Group or null if creation failed

Example
```js
const svg = `
<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100">
  <rect x="10" y="10" width="80" height="80" fill="#7EFFF5" />
</svg>`;
const group = penpot.createShapeFromSvg(svg);
```
