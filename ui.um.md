A simple ui framework.


## usage

```go
// start of the program
mainbox := ui.mkbox([]ui.element{ui.mklabel("Hello World", 1, 0xff)}, false)

ui.main = mainbox

// in loop

ui.handle(cam.w, cam.h)
```

## consts

`TOP` - used for text alignment to top/left

`MID` - used for text alignment to middle

`BOT` - used for text alignment ot bottom/right

`CENTER` - used for image scaling. This will not resize it at all.

`SCALE`  - used for image scaling. This will resize it, but not deform.

## type element
```go
type element* = interface {
	draw()
	calculate()
	handle()
	gspan(): ^int
	gpadding(): ^rectangle.rect
	gdimensions(): ^rectangle.rect
}
```

Element interface. Element is the main element of ui.

## type box
```go
type box* = struct {
	children: []element // children in the box
	padding, dimensions: rectangle.rect
	span: int
	vertical: bool // switch between vbox and hbox

	image: image.img // background image
	imagemode: int // image mode. see constants
	imgs: int
	imgx, imgy: int
}
```

Box element. It organizes other elements. You can even nest them.

## type label
```go
type label* = struct {
	text: str
	textsize: real
	textcolor: uint32
	valign: int
	halign: int
	bgcolor: uint32
	padding, dimensions: rectangle.rect
	span: int
}
```

Label element. Self explanatory.

## type button
```go
type button* = struct {
	label: label
	toggled: bool
	pressed: bool
	justpressed: bool
	justreleased: bool

	padding, dimensions: rectangle.rect
	span: int

	onpress, onjustpress, onrelease: fn()
	ontoggle: fn(toggled: bool)
}
```

Button element. You can either hook up callbacks or use the pressed, justpressed, justreleased and toggled fields.

## fn mkbox
`fn mkbox*(c: []element, vertical: bool): box`

Makes a box.

## fn mklabel
`fn mklabel*(text: str, textsize: real, textcolor: uint32): label`

Makes a label.

## fn mkbutton
`fn mkbutton*(l: label): button`

Makes a button.

## fn handle
`fn handle*(w, h: int32)`

Handles ui. Pass w and h of the camera.

