# grid.um

```
```

## struct Grid*
```go
type Grid* = struct {
	g: ui.Generic
	w, h: th.uu
	border: th.fu
	elements: []ui.Element
}

```

A Grid container. The grid size is fixed, not dynamic like in Tk.


## fn mk*
`fn mk*(w, h: th.uu, border: th.fu = 0): Grid {`

Grid's constructor


## fn get*
`fn (g: ^Grid) get*(): ^ui.Generic {`



## fn handle*
`fn (g: ^Grid) handle*() {`



## fn draw*
`fn (g: ^Grid) draw*() {`




