Library holding all kinds of effects. Currently, it only supports animation, but soon it will also do particle effects and light cones.

## type anim
```go
type anim = struct {
	anim: []image.img // animation frames
	rot: real // rotation of the images
	scale: real // scale of the images
	fps: int // fps of the animation
	
	px: real // x position
	py: real // y position
}
```

## fn mkanim
`fn mkanim*(px, py: int32, anm: []image.img, fps: int): anim`

Makes animation struct

## fn start
`fn (a: ^anim) start*()`

Set's the zerotime of animation. You still have to call the handle function on it.

## fn handle
`fn (a: ^anim) handle*(t: int): bool`

Handle function for animations. You **have to** call this, so the animation works. `t` is time in ms.
