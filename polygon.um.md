Library holding stuff around polygons.

## type poly
```go
type poly = struct {
  x: int32 // x position
  y: int32 // y position
  v: []int32 // list of vertices in form [x, y, x, y]
  vc: int32 // count of vertices
}
```
Basic polygon type. Don't create by hand. Use the mk function.

## fn mk
`fn mk*(x, y: int32, v: []int32): poly`

Function, that creates a new poolygon.