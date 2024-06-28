# Pages

## Parameters

### Name

Name will be used as the path in URL. 
For example, if the name of a page is `index`, then the path of the page will be `/index`.

### Title

Title will show in navbar and browser title bar.

### Page Function

```go
type RunFunc func(
	session *framework.Session,
	root *framework.Container,
	sidebar *framework.Container) error
```

The page function will need three parameters:

1. Session
2. Main Container
3. Sidebar Container

### Emoji (Optional)

Emoji will be used as a icon on navbar and browser favicon. 

## Multi Page

ToolGUI supports multi-page.

Example: https://github.com/mudream4869/toolgui/blob/main/examples/multipage/main.go

## AddPage

```go
e.AddPage("index", "Index", Main)
```

## AddPageByConfig

```go
e.AddPageByConfig(&executor.PageConfig{
	Name:  "page2",
	Title: "Page2",
	Emoji: "🔄",
}, Page2)
```




