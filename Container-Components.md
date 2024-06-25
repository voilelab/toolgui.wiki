The components in this part will return containers which can insert other component.

## Container

TBD

```go
c2 := component.Container(c, "org")
component.Title(c, "1")
component.Title(c2, "2")
```

## Box

TBD

```go
box := component.Box(c, "my_box")
```

## Column

TBD

```go
cols := component.Column(c, "my_col", 4)
```

```go
col1, col2 := component.Column2(c, "my_col")
```

```go
col1, col2, col3 := component.Column3(c, "my_col")
```
