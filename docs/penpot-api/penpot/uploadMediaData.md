# penpot.uploadMediaData

```
uploadMediaData(name, data, mimeType): Promise<ImageData>
```

Uploads binary image data to Penpot and returns `ImageData` you can assign to a shape's fill.

Permissions: content:write

Parameters
- name: string — friendly name for the asset
- data: Uint8Array — image bytes
- mimeType: string — e.g. `image/png`, `image/jpeg`, `image/svg+xml`

Returns
- Promise<ImageData>

Examples
```js
// Example: convert a Base64 PNG string to Uint8Array and upload
function base64ToBytes(b64) {
  const bin = atob(b64);
  const len = bin.length;
  const bytes = new Uint8Array(len);
  for (let i = 0; i < len; i++) bytes[i] = bin.charCodeAt(i);
  return bytes;
}

// A tiny transparent PNG (1x1) base64
const b64 = "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR4nGNgYAAAAAMAASsJTYQAAAAASUVORK5CYII=";
const bytes = base64ToBytes(b64);
const imageData = await penpot.uploadMediaData("pixel", bytes, "image/png");

const board = penpot.createBoard();
const rect = penpot.createRectangle();
rect.width = 100; rect.height = 100;
board.appendChild(rect);
rect.fills = [{ fillOpacity: 1, fillImage: imageData }];
```
