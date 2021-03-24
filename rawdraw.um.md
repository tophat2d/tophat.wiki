Basic drawing library. Most functions here don't account for camera. They are just for drawing stuff like huds. Use entities for all ingame stuff.

## fn drawtext
`fn drawtext*(text: str, x, y: int32, color: uint32, size: real)`

Draws text to the screen. Fonts are todo.

## fn setcolor
`fn setcolor*(color: int)`

Sets color, that will be used for further drawing. Can be overwritten by entity drawing and `tophat.cycle`.

## fn drawsegment
`fn drawsegment*(x1, y1, x2, y2: int32)`

Draws a quad.

## fn drawrect
`fn drawrect*(x1, y1, x2, y2: int32)`

Draws a rectangle.

## fn drawline
`fn drawline*(x1, y1, x2, y2, s: int32, color: uint32)`

Draws a line with thickness s. TODO: remove color attribute.