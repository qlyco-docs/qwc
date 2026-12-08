<!--{"layout": "doc.html", "title": "Templates", "description": "The data every template gets, how plugins are used, and how values are escaped.", "sort_key": 5, "tags": ["templates"], "skip_templates": true}-->
## Go templates

Pages, layouts and includes are Go templates.
qwc adds nothing to the template language, so the
[text/template documentation](https://pkg.go.dev/text/template) covers `if`, `range`, `with`, variables, `define` and the built in functions.

```html
{{ with index .Metadata "summary" }}<p>{{ . }}</p>{{ end }}
```

## The data of a page

Every template gets the same value as its dot (`.`):

| Field | What it holds |
| --- | --- |
| `.URL` | The address of the page, such as `/posts/hello.html` or `/about/`. It has no site path, so pass it through `Relative` for a link. |
| `.Metadata` | The front matter of the page, as a map. Read a key with `index .Metadata "title"`. |
| `.Paginator` | The current page of a paginated list, see [pagination](pagination.html). It is empty on other pages. |
| `.Group` | The tag, year, month or day a group page was made for, see [tags and archives](tags-and-archives.html). It is empty on other pages. |

Front matter is JSON, so a number is a float64, a list is a list of any value, and an object is a map.

## Plugins

Plugins add functions to templates. The `use` function returns a plugin by its ID:

```html
{{ $url := use "std/url" }}
<link rel="stylesheet" href="{{ $url.Relative "/style.css" }}">
```

A plugin ID has the form `author/name`. The plugins that come with qwc have the author `std`, see [plugins](plugins.html).
An ID that is not registered stops the build, so a typo is never printed as an empty string.

A variable lives in one template, so a layout and each include call `use` for the plugins they need.

## Escaping

How values are printed depends on the kind of file.

- **HTML pages and every layout of an HTML or markdown page** use `html/template`. Values are escaped for the place they are printed, so a title with `<` or `&` is safe in text, in an attribute and in a link.
- **Markdown pages** run as `text/template` first, then the markdown is turned into HTML. The result is put into the layouts as finished HTML.
- **Every other file**, such as a feed, uses `text/template`, which prints values as they are. Use the built in `html` function to escape them, see [feeds and sitemaps](feeds-and-sitemaps.html).

## Printing braces

To print `{{` on a page as text, print it as a string:

```html
{{"{{"}} .URL }}
```

Or turn templates off for the whole page with `"skip_templates": true` in its front matter.

## Errors

A template error stops the build. The error names the file, such as `content/posts/hello.md` or `layouts/base.html`, and the line.
Every layout is checked on every build, even a layout that no page uses.
