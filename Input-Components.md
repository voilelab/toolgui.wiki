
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

## Textarea

This component will create a textarea and return a string of its value.

```go
val := component.Textarea(sess, c, "Input here")
component.Text(c, val)
```

## Checkbox

This component will create a checkbox and return a bool that it's checked or not.

```go
if component.Checked(sess, c, "Say") {
  component.Text(c, "ok")
}
```

## Select

This component will create a select dropdown list and return a string that it's selected.

```go
selValue := component.Select(s, selectCompCol, "Select", []string{"Value1", "Value2"})
```

