Simple csv parser. It can be used to store more complicated data.

## example

This is a csv file:
```csv
value,value2,value3
this is another row, spaces are not ignored    ,third value

```

This will turn into:
```go
[ ["value", "value2", "value3"],
	["this is another row", " spaces are not ignored    ", "third value"] ]
```

## fn parse
`fn parse*(inp: str): [][]str`

Makes a 2d array of strings from a csv string. You have to read it from a file yourself.

## fn encode
`fn encode*(inp: [][]str): str`

Makes a saveable csv string from a 2d string array.
