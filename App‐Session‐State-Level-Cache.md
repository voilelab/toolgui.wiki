# Cache

Benefits:

* Faster access: Frequently used data can be retrieved from the cache much faster than
recalculating it or fetching it from an external source every time. This improves the
application's overall performance.

* Reduced resource usage: By avoiding redundant calculations and external data fetching,
the app can conserve resources like CPU and network bandwidth.

## App Level Cache

Concept: An app-level cache stores data for the entire duration of the application's execution, from launch to termination.
This cache is not provided by ToolGUI framework and needs to be implemented by the developer.

For example:

```go
type App1 struct {
	sync.Map data
}

func (app *App) QueryData(key string) {
	if v, ok := data.Load(key); ok{
		return v
	}

	// ...
	v, _ := data.LoadOrStore(key, calVal)
	return v
}

func (app *App) Page1(...) {
	tccontent.text(app.QueryData(...))
}
```

Additional Considerations:

* Cache Invalidation: As the application runs, the underlying data sources might change.
It's crucial to have a strategy to invalidate cached data when necessary to ensure consistency.
This could involve periodically refreshing the cache or implementing mechanisms to detect changes in the source data.

* Memory Usage: App-level caches can consume memory. It's essential to choose appropriate data structures and
cache eviction policies to balance performance gains with memory constraints.

## Session Level Cache

Concept: Session-level cache stores data specific to a user session within a web application.
The data persists until the user session ends (browser closure, timeout, or explicit logout).
ToolGUI currently doesn't provide built-in APIs for session-level cache management.

## State Level Cache

Concept: State-level cache stores data specific to the current view or "page" displayed to the user.
This data lost when the user navigates away from the page or refreshes it.

Example:

```go
func Main(p *framework.Params) error {
	tccontent.Title(p.Main, "Example for Todo App")

	var todos []string
	err := p.State.GetObject("todos", &todos)
	if err != nil {
		return err
	}

	inp := tcinput.Textbox(p.State, p.Main, "Add todo")
	if tcinput.Button(p.State, p.Main, "Add") {
		todos = append(todos, inp)
		p.State.Set("todos", todos)
	}

	for i, todo := range todos {
		tccontent.TextWithID(p.Main,
			fmt.Sprintf("%d: %s", i, todo),
			fmt.Sprintf("todo_%d", i))
	}

	return nil
}
```
