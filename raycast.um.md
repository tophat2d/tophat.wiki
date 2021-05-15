Library for raycasts like in godot.

## type ray
```go
type ray = struct {
	x: real // x position
	y: real // y position
	l: int32 // lenght of the raycast
	r: real // rotation of the raycast
}
```
Ray structure. You can make it by hand, but please use the `mk` function.

## fn mk
`fn mk*(x, y, l, r: int32): ray`

Creates a ray on position `x, y` with lenght of `l` and rotation of `r` in degrees.

## fn retrievecolldata
`fn retrievecolldata*(): (int32, int32)`

Returns, where the last collision happened.
## fn getcoll
`fn (r: ^ray) getcoll*(s: []^entity.ent): int32`

Equivalent of `ent.getcoll`, but for raycast.