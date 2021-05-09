Image library

## example:
```rust
// we create an entity, which we will tie the image to. that polygon is still created, as it is used to handle collisions.
p := polygon.mk(10, 10, []int32{0, 0, 10, 0, 10, 10, 0, 10})
e := entity.mk(p, tophat.black + 0xff, 0)

// loads an image
img = image.load("image.png")

// setting player's image
e.image = img

// we can use the same image on 2 entities
e2.image = img

// your game

for {
	tophat.cycle(&w, &h, 0x000000ff, cam)

	// we draw the entity as normal
	e.draw(cam)

	// you can also draw an image without binding it to an entity. mostly used for ui, since it doesn't accout for camera
	img.draw(x, y, rotation, scale)
}

fn windowdestroy() {
  // freeing the image
  img.delete()
}
```

## type img

Basic image type. Do not create manually.

## fn load
`fn load*(path: str): img`

Loads image at given path.

## fn delete
`fn (i: ^img) delete*()`

Frees up image. Call this, when you are done with images.

## fn setasicon
`fn (i: ^img) setasicon*()`

Sets image as window icon.

## fn draw
`fn (i: ^img) draw*(x, y, rot: int32, scale: real)`

Draws image onto the screen the same way all `rawdraw.um` functions do (not accounting for camera. Use entities to draw with camera).

## fn validate
`fn (i: ^img) validate*(): bool`

Checks, if the image is loaded correctly. Returns false, if not.

## fn fromdata
`fn fromdata*(data: []uint32, w: int): img`

Creates image from raw data. You need to pass it's width.
