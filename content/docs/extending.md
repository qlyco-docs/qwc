<!--{"layout": "doc.html", "title": "Extending qwc", "description": "Write a plugin in Go, and build qwc with it.", "sort_key": 12, "tags": ["plugins", "go"], "skip_templates": true}-->
## What a plugin is

A plugin is a Go value with two methods that name it:

```go
type Plugin interface {
	PluginAuthor() string
	PluginName() string
}
```

Its ID is `author/name` in lowercase, and templates get it with `use`.
Every other exported method can be called from a template.

A plugin works with plain Go values. Templates can use strings, numbers, booleans, maps, slices and structs.
To print HTML that should not be escaped, return `template.HTML` from `html/template`.

A method can return one value, or one value and an error. An error stops the build, and the error text is shown.

## An example

This plugin reads a list of books. It could read a database or an API in the same way.

```go
package main

import "strings"

type BooksPlugin struct {
	books []map[string]any
}

func (*BooksPlugin) PluginAuthor() string {
	return "example"
}

func (*BooksPlugin) PluginName() string {
	return "books"
}

// All returns every book.
func (plugin *BooksPlugin) All() []map[string]any {
	return plugin.books
}

// ByAuthor returns the books of one author.
func (plugin *BooksPlugin) ByAuthor(author string) []map[string]any {
	found := []map[string]any{}

	for _, book := range plugin.books {
		name, _ := book["author"].(string)

		if strings.EqualFold(name, author) {
			found = append(found, book)
		}
	}

	return found
}
```

A template uses it like any other plugin:

```html
{{ range (use "example/books").ByAuthor "Ursula K. Le Guin" }}
<li>{{ .title }} ({{ .year }})</li>
{{ end }}
```

qwc itself comes with one plugin like this, [`example/hello`](plugins.html#hello). Its source is a good place to start.

The author `std` is kept for the plugins that come with qwc, so a plugin cannot use it.
The author cannot hold a `/`, and two plugins cannot have the same ID.

## Build qwc with your plugins

The qwc command line registers the plugins that its `main.go` passes in.
To keep `init`, `build` and `serve` and add your own plugins, clone qwc and add them in `main.go`:

```go
func main() {
	books := &BooksPlugin{books: loadBooks()}
	err := cli.Run(os.Args[1:], Version, books)

	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

Then build it with `go build`. Every site built with that program can use `example/books`.

## Use qwc as a library

A program can also drive a build itself with the `core` package:

```go
package main

import (
	"fmt"
	"os"

	"github.com/qlyco/qwc/core"
)

func main() {
	site, err := core.New(".", nil)

	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}

	err = site.RegisterPlugin(&BooksPlugin{})

	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}

	written, err := site.BuildSite()

	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}

	fmt.Printf("Built %d files.\n", len(written))
}
```

| Function | What it does |
| --- | --- |
| `core.Init(folder)` | Makes a new site in a folder. It is an error when the folder is already a site. |
| `core.New(folder, address)` | Opens the site in a folder. A nil address uses the `url` of `qwcconfig.json`. It never creates or changes files. |
| `core.ParseSiteURL(text)` | Reads a site address, such as one from a command line flag. It must be a full http or https address. |
| `site.RegisterPlugin(plugin)` | Adds one plugin. `RegisterPlugins` adds many. |
| `site.Address()` | The address the site is built for. |
| `site.BuildSite()` | Builds the whole site and returns the paths it wrote. The site is built in `.output.temp` and only replaces `output/` when every page worked, so a failed build leaves `output/` as it was. |
| `site.BuildPage(path)` | Builds one content file, such as `content/posts/hello.md`, and returns the paths it wrote. The rest of `output/` is left as it is. |

## Versions

`qwc version` prints the version of qwc. A copy installed with `go install` gets its version from Go, such as `v1.0.0`.
A build can also set it with `go build -ldflags "-X main.Version=v1.0.0"`, which is what `make build` does.
