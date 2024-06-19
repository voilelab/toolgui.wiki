# Content

## Text

This component show texts.

```go
component.Text(c, "hello world")
```

## Title

This component will create a title element.

```go
component.Title(c, "Title")
```

## Subtitle

This component will create a subtitle element.

```go
component.Subtitle(c, "Subtitle")
```

## Divider

This component will create a horizontal line.

```go
component.Divider(c)
```

# Data

## JSON

This component will show the prettified-json of a object which can marshal in json format.

```go
type Foo struct {
  X int    `json:"x"`
  Y string `json:"y,omitempty"`
}

component.JSON(c, &Foo{x: 1, y:"2"})
```

# Container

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

# Input

TBD

## Button

This component will create a button and return a bool that it's clicked or not.

```go
if component.Button(sess, c, "Say?") {
  component.Text(c, "ok")
}
```

## Textbox

This component will create a textbox and return a string of its value.

```go
val := component.Textbox(sess, c, "Input here")
component.Text(c, val)
```

## Checkbox

This component will create a checkbox and return a bool that it's checked or not.

```go
if component.Checked(sess, c, "Say") {
  component.Text(c, "ok")
}
```

