Image library

## example:
```
// we create an entity, which we will tie the image to. note, that polygon is still created, as it serves a a way to handle collisions.
p := polygon.mk(10, 10, []int32{0, 0, 10, 0, 10, 10, 0, 10})
e := entity.mk(p, tophat.black + 0xff, 0)

// loads an image
img = image.load("image.png")

// setting player's image
e.image = img

// we can use the same image on 2 entities
e2.image = img

// your game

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
