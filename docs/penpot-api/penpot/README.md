# penpot — Core Plugin API

Generated: 2025-11-01 22:08 (local)

This section documents the callable API on the global `penpot` object discovered at runtime.

Functions

- [alignHorizontal](./alignHorizontal.md)
- [alignVertical](./alignVertical.md)
- [closePlugin](./closePlugin.md)
- [createBoard](./createBoard.md)
- [createBoolean](./createBoolean.md)
- [createEllipse](./createEllipse.md)
- [createPage](./createPage.md)
- [createPath](./createPath.md)
- [createRectangle](./createRectangle.md)
- [createShapeFromSvg](./createShapeFromSvg.md)
- [createShapeFromSvgWithImages](./createShapeFromSvgWithImages.md)
- [createText](./createText.md)
- [distributeHorizontal](./distributeHorizontal.md)
- [distributeVertical](./distributeVertical.md)
- [flatten](./flatten.md)
- [generateFontFaces](./generateFontFaces.md)
- [generateMarkup](./generateMarkup.md)
- [generateStyle](./generateStyle.md)
- [group](./group.md)
- [off](./off.md)
- [on](./on.md)
- [openPage](./openPage.md)
- [openViewer](./openViewer.md)
- [replaceColor](./replaceColor.md)
- [shapesColors](./shapesColors.md)
- [ungroup](./ungroup.md)
- [uploadMediaData](./uploadMediaData.md)
- [uploadMediaUrl](./uploadMediaUrl.md)

Notes

- Many functions require `content:read` or `content:write` permissions. See each page.
- Examples assume you run them via `mcp_penpot_execute_code` with access to `penpot`.
