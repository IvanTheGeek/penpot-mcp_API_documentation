# penpot.uploadMediaUrl

```
uploadMediaUrl(name, url): Promise<ImageData>
```

Uploads an image from a URL and returns `ImageData` you can assign to a shape's fill.

Permissions: content:write

Parameters
- name: string — friendly name for the asset
- url: string — HTTP(S) URL pointing to the image resource

Returns
- Promise<ImageData>

Example
```js
const imageData = await penpot.uploadMediaUrl('hero', 'https://example.com/image.jpg');
const board = penpot.createBoard();
const rect = penpot.createRectangle();
rect.width = 400; rect.height = 200;
board.appendChild(rect);
rect.fills = [{ fillOpacity: 1, fillImage: imageData }];
```
