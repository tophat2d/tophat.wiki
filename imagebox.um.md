# imagebox.um

```
```

## struct Image*
```go
type Image* = struct {
	g: ui.Generic
	image: image.Image
	stretch: bool
}

```

An element containing an image


## fn mk*
`fn mk*(i: image.Image, stretch: bool = false): Image {`



## fn get*
`fn (i: ^Image) get*(): ^ui.Generic {`



## fn handle*
`fn (i: ^Image) handle*() {`



## fn draw*
`fn (i: ^Image) draw*() {`




