## JSON

This component will show the prettified-json of a object which can marshal in json format.

```go
type Foo struct {
  X int    `json:"x"`
  Y string `json:"y,omitempty"`
}

component.JSON(c, &Foo{x: 1, y:"2"})
```