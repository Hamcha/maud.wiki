Maud keeps in its database the raw content of each post, and uses several modules to properly convert it when serving pages.

Typically, the raw content will contain HTML as well as BBCodes, Markdown and any other markup format you may wish to implement. For each of these markups, a module will exist to parse a post's raw (or partially formatted) content and convert it to HTML.

These modules are divided into 2 categories:

1. Formatters
2. PostMutators

The Formatters expose the simplest interface which just converts a `string` into another `string`:
```go
type Formatter interface {
        Format(string) string
}
```

The BBCode module and the Markdown module are examples of Formatters, because they don't require any external context to do their job.

The PostMutators, on the other hand, have a slightly more complex structure:
```go
type PostMutator struct {
        Condition func(*http.Request) bool
        Mutator   func(post PostMutatorData)
}
```
where PostMutatorData is a `struct` defined as:
```go
type PostMutatorData struct {
        Request *http.Request
        Content *string
}
```

The meaning of this is that PostMutators are more general modifiers which do something to the content they're passed based on some condition, which can depend on the specific HTTP Request they're serving.

For example, the `maudtext` module requires some context (more specifically the URL of the thread being served) to correctly insert links to other posts. Another module, `lightify`, needs to know whether it's serving the "light mode" of the site or not (which is a condition on the current http.Request).

Implementing modules
---------------------
To implement a Formatter, just create a new module under `src/modules/formatters`, define a struct with a method `Format(content string) string` and add it to the formatters in `src/modules.go`, for example via a `Provide()` method.

To implement a PostMutator, do basically the same, except the object you return from `Provide()` must be a concrete `modules.PostMutator` struct. You can also wrap a `PostMutator` struct around a Formatter or something else if you want a conditional formatter (like the lightifier module).