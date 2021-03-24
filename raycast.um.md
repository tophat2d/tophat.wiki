Library for raycasts like in godot. Still **very experimental** and not well tested. Please report bugs.

## type ray

Ray structure. You can make it by hand, but please use the `mk` function.

## fn mk
`fn mk*(x, y, l, r: int32): ray`

Creates a ray on position `x, y` with lenght of `l` and rotation of `r` in degrees.

## fn getcoll
`fn (r: ^ray) getcoll*(s: []^entity.ent): int32`

Equivalent of `ent.getcoll`, but for raycast.