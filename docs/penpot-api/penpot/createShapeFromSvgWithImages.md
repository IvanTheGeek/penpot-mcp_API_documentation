# penpot.createShapeFromSvgWithImages

```
createShapeFromSvgWithImages(svgString): Promise<null | Group>
```

Creates a Group from an SVG string that may contain external images. Returns a Promise that resolves after images are uploaded.

Permissions: content:write

Parameters
- svgString: string — SVG markup

Returns
- Promise<null | Group> — resolves to the Group or null if creation failed

Example
```js
const svg = `
<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120">
  <image href="https://example.com/image.jpg" x="10" y="10" width="100" height="100"/>
</svg>`;
const group = await penpot.createShapeFromSvgWithImages(svg);
```
