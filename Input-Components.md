
TBD

## Button

This component will create a button and return a bool that it's clicked or not.

```go
if tcinput.Button(sess, c, "Say?") {
  tccontent.Text(c, "ok")
}
```

## Textbox

This component will create a textbox and return a string of its value.

```go
val := tcinput.Textbox(sess, c, "Input here")
tccontent.Text(c, val)
```

## Textarea

This component will create a textarea and return a string of its value.

```go
val := tcinput.Textarea(sess, c, "Input here")
tccontent.Text(c, val)
```

## Checkbox

This component will create a checkbox and return a bool that it's checked or not.

```go
if tcinput.Checked(sess, c, "Say") {
  tccontent.Text(c, "ok")
}
```

## Select

This component will create a select dropdown list and return a string that it's selected.

```go
selValue := tcinput.Select(s, c, "Select", []string{"Value1", "Value2"})
```

