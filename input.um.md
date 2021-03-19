Input handling library.

## fn getmousepos
`fn getmousepos*(): (int, int)`

Gets mouse position relative to screen.

## fn getglobalmousepos
`fn getglobalmousepos*(cam: rectangle.rect): (int, int)`

Gets mouse position relative to position of camera `cam`.

## fn ispressed
`fn ispressed*(code: int32): bool`

Returns, if key is pressed. Keycodes are defined using constants.

## fn isjustpressed
`fn isjustpressed*(code: int32): bool`

Same as `ispressed`, but only if it's the first frame the key is pressed.