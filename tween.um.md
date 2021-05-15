Linear interpolation similar to godot's tweens.

## type twn
```go
type twn* = struct {
	val: ^real
	lenght: int
	endval: real
	starttime: int
	startval: real
}
```

## fn mk
`fn mk*(val: ^real, endval: real, lenght: int): twn`

Makes a new tween. First value is a pointer to the value, you want to be affected. You can pass null though, sine `twn.get` will return the correct value for you.

## fn start
`fn (t: ^twn) start*(time: int)`

Starts the tween. The `get` method still needs to be called though.

## fn get
`fn (t: ^twn) get*(time: int): (bool, real)`

Updates the tween's information. Returns, if the tween ended and the value, that is passed to the pointer.

