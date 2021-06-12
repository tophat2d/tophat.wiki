Library comprising of stuff around entities: main type of the engine. Entities allow for rendering and collisions.

# entity type
```go
type ent* = struct {
  p: polygon.poly // polygon. it is used for collision and for drawing, if there is no image
  image: image.img
  color: uint32 // color used for rendering if there is no image
  id: int32 // id, that is used for collisions
}
```
Main engine object

## fn mk
`fn mk(p: polygon.poly, color: uint32, id: int32): ent`

Entity constructor. If you set id to zero, it will be assigned randomly.

## fn draw
`fn (e: ^ent) draw*(c: rectangle.rect)`

Draws the entity. Takes a rectangle as an argument, this should be your camera.

## fn getcoll
`fn (e: ^ent) getcoll*(s: []^ent): int32`

Checks, if entity `e` collides with any of those in `s`. `e` can be part of `s`, since it will be skipped. The function returns id of the entity `e` collides with. If there is no collision, 0 will be returned. **Never set id to 0 or you won't be able to use collisions on that entity**

## fn animate
`fn (e: ^ent) animate*(t, fps: int, anim ^[]image.img)`

Most basic sorts of animation. `t` is time in ms. It is recommended for looping animations. If you want to make a single fire animation, see effects.um.

## fn retrievecolldata
`fn retrievecolldata*(): (int32, int32)`

Returns the position, where last collision occurred.

## fn ysort
`fn ysort*(ents: ^[]entity.ent)`

Runs a ysort on array of entities.