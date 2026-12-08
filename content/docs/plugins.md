<!--{"layout": "doc.html", "title": "Plugins", "description": "The plugins that come with qwc, and what each one does.", "sort_key": 9, "tags": ["plugins", "templates"]}-->
## Using a plugin

A template gets a plugin with `use` and calls its methods:

```html
{{"{{"}} $strings := use "std/strings" }}
<h1>{{"{{"}} $strings.ToUpperCase (index .Metadata "title") }}</h1>
```

A method that fails stops the build with its error.
These plugins come with qwc:

| ID | What it does |
| --- | --- |
| [`std/url`](#url) | Turns site paths into links that work wherever the site is deployed. |
| [`std/collections`](#collections) | Lists pages, see [collections](collections.html). |
| [`std/data`](#data) | Reads JSON files from the data folder. |
| [`std/taxonomy`](#taxonomy) | Finds the page of a tag. |
| [`std/archive`](#archive) | Finds the page of a year, month or day. |
| [`std/image`](#image) | Reads the size of an image. |
| [`std/strings`](#strings) | Changes the case of text and replaces parts of it. |
| [`example/hello`](#hello) | Says hello. It is an example plugin, kept to show how a plugin is made. |

To add your own, see [extending qwc](extending.html).

<h2 id="url">std/url</h2>

| Method | What it returns |
| --- | --- |
| `Relative path` | The path with the path of the site in front, such as `/project/posts/` for `/posts/`. |
| `Absolute path` | The same as `Relative`, with the scheme and host of the site in front, such as `https://user.github.io/project/posts/`. |

Only site paths, which start with `/`, are changed. A full address, a fragment such as `#top` and a relative path such as `../posts/` are returned as they are.
Every `.URL` that qwc gives a template is a site path, so it can always be passed to these methods.
Use `Relative` for links in pages, and `Absolute` for feeds, sitemaps and other places that need the full address.

```html
{{"{{"}} $url := use "std/url" }}
<a href="{{"{{"}} $url.Relative .URL }}">This page</a>
<link rel="canonical" href="{{"{{"}} $url.Absolute .URL }}">
```

See [configuration](configuration.html) for how the site address is set.

<h2 id="collections">std/collections</h2>

| Method | What it returns |
| --- | --- |
| `List pattern` | The pages a pattern or variable picks, sorted and cut to `collection_size`. |
| `List pattern limit` | The same, cut to `limit` items. 0 means no limit. |
| `Total pattern` | How many pages a pattern picks, without any limit. For an entries variable, how many groups. |

See [collections](collections.html) for patterns and [tags and archives](tags-and-archives.html) for variables.

<h2 id="data">std/data</h2>

| Method | What it returns |
| --- | --- |
| `Read file` | The contents of a JSON file in `data/`, such as `Read "site.json"` or `Read "people/team.json"`. |

A JSON object is read as a map, so its keys can be read with a dot or with `index`. A JSON array is read as a list that `range` can loop over.

`data/site.json`:

```json
{"title": "My site", "links": [{"name": "GitHub", "href": "https://github.com/"}]}
```

```html
{{"{{"}} $site := (use "std/data").Read "site.json" }}
<title>{{"{{"}} $site.title }}</title>
{{"{{"}} range $site.links }}<a href="{{"{{"}} .href }}">{{"{{"}} .name }}</a>{{"{{"}} end }}
```

Only `.json` files inside `data/` can be read. Any other path stops the build.

<h2 id="taxonomy">std/taxonomy</h2>

| Method | What it returns |
| --- | --- |
| `TermURL name` | The address of the page of a tag. The name can be in any case, so `Go` finds `go`. |

The address is empty when no page uses the tag, or when no page paginates on `%tagentries%`.
See [tags and archives](tags-and-archives.html).

<h2 id="archive">std/archive</h2>

| Method | What it returns |
| --- | --- |
| `YearURL date` | The address of the page of the year of a date. |
| `MonthURL date` | The address of the page of the month of a date. |
| `DayURL date` | The address of the page of the day of a date. |

The date is text in the same forms as the `date` front matter, so a post can pass its own date:

```html
{{"{{"}} $archive := use "std/archive" }}
{{"{{"}} with $archive.MonthURL (index .Metadata "date") }}<a href="{{"{{"}} (use "std/url").Relative . }}">More from this month</a>{{"{{"}} end }}
```

The address is empty when the date cannot be read, when no page has a date in that period, or when no page paginates on `%yearentries%`, `%monthentries%` or `%dayentries%`.

<h2 id="image">std/image</h2>

| Method | What it returns |
| --- | --- |
| `Resolution path` | The `.Width` and `.Height` of an image in `static/`, in pixels. |

The path is the place of the file inside `static/`, such as `/img/photo.jpg`, which is also the `.URL` of an item from `List "%static%/img"`.
Pass the path before it goes through `std/url`, because the file is found in the static folder and not at the deployed address.

```html
{{"{{"}} $url := use "std/url" }}
{{"{{"}} range (use "std/collections").List "%static%/gallery/*.jpg" }}
{{"{{"}} $size := (use "std/image").Resolution .URL }}
<img src="{{"{{"}} $url.Relative .URL }}" width="{{"{{"}} $size.Width }}" height="{{"{{"}} $size.Height }}" alt="">
{{"{{"}} end }}
```

JPEG, PNG, GIF, WebP, BMP and TIFF images are supported. Only the header of the file is read, so large images stay fast.
An SVG image has no fixed size, so it is not supported.
A file that is missing or is not a supported image stops the build.

<h2 id="strings">std/strings</h2>

| Method | What it returns |
| --- | --- |
| `ToUpperCase text` | The text in uppercase. |
| `ToLowerCase text` | The text in lowercase. |
| `ToTitleCase text` | The text with the first letter of each word in uppercase, using English rules. |
| `ToTitleCase text language` | The same, with the rules of a language such as `"nl"` or `"tr"`. |
| `Replace text old new count` | The text with the first `count` matches of `old` replaced by `new`. A count below 0 replaces every match. |
| `ReplaceAll text old new` | The text with every match of `old` replaced by `new`. |

<h2 id="hello">example/hello</h2>

qwc comes with one plugin that is not part of `std`. It does nothing useful on its own.
It is there as a small, working example of a plugin, the place to start before you write your own.

| Method | What it returns |
| --- | --- |
| `Hello` | The text `Hello, World!`. |
| `Hello name` | The same, with the name in place of `World`. An empty name counts as no name. |

Its whole source is `helloplugin.go`, next to `main.go` in the qwc repository:

```go
package main

import "fmt"

type HelloPlugin struct{}

func (*HelloPlugin) PluginAuthor() string {
	return "example"
}

func (*HelloPlugin) PluginName() string {
	return "hello"
}

func (*HelloPlugin) Hello(names ...string) string {
	name := "World"

	if len(names) > 0 && names[0] != "" {
		name = names[0]
	}

	return fmt.Sprintf("Hello, %s!", name)
}
```

`PluginAuthor` and `PluginName` give its ID, `example/hello`.
`Hello` is the one method templates can call. Its `...string` lets a template call it with a name or without one.
`main.go` registers it by passing it to `cli.Run`, see [extending qwc](extending.html).

This page calls it while the site is built. Each result below comes from the plugin:

| Template | Result |
| --- | --- |
| `{{"{{"}} (use "example/hello").Hello }}` | {{ (use "example/hello").Hello }} |
| `{{"{{"}} (use "example/hello").Hello "qwc" }}` | {{ (use "example/hello").Hello "qwc" }} |
| `{{"{{"}} (use "example/hello").Hello "" }}` | {{ (use "example/hello").Hello "" }} |

The template code in this table, and in the other examples on this page, prints its braces with `{{"{{"}}"{{"{{"}}"}}`, because this page runs as a template.
