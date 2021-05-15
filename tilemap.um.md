Tilemap library. Tilemaps are efficient way of drawing and getting collisions for a big tile based world. They are also easy to create (tilemap editor maybe coming).

## creating tilemap

Tilemaps are parsed from a csv string. Here is an example

```json
tophat tilemap,x position,y position,cell size,scaling option
true,false // this line specifies, what tiles have colision
0,1,1,0 // the data itself. The number means, which image from the ones you pass it will draw. 0 means, that it won't draw anything. Because of that, you have to increment indexes by one.
2,2,2,2
2,2,2,2
0,1,1,0
```

Note, that we don't specify any images. They are passed as an array when initializing.

## fn tmap

Tilemap type. Don't create by hand.

```go
type tmap* = struct {
	tiles: []image.img // array of all images
	x: int // x position
	y: int // y position
	w: int // width
	cells: []int32 // actual content of the tilemap
	collmask: []bool // collision mask.
	cellsize: int // size of one cell in px
	scaletype: int // scale type. 0: stretch, 1: topleft
}
```

## fn mk
`fn mk*(inp: str, images: []image.img): tmap`

Function to make a new tilemap. You pass it csv string and an array of images to be used.

## fn draw
`fn (t: ^tmap) draw*(cam: rectangle.rect)`

Draws the tilemap.

## fn getcoll
`fn (t: ^tmap) getcoll*(e: entity.ent): (int, int, bool)`

Check, if the tilemap collides with an entity. First two values are position of the tile, that collides. Third one is, if a collision happened. If collision didn't happen, first two values will be 0.
