<!--{"layout": "doc.html", "title": "Pagination", "description": "Split a collection over many pages, with links between them.", "sort_key": 7, "tags": ["pagination", "collections"], "skip_templates": true}-->
## Paginate a page

A page paginates with the `paginate` object in its front matter:

```html
<!--{"layout": "base.html", "title": "Posts", "paginate": {"from": "posts", "page_size": 10}}-->
<h1>Posts</h1>
<ul>
{{ range .Paginator.Items }}
<li><a href="{{ (use "std/url").Relative .URL }}">{{ index .Metadata "title" }}</a></li>
{{ end }}
</ul>
```

| Key | What it does |
| --- | --- |
| `from` | The pattern or variable to paginate, the same as in `List`. It is required. |
| `page_size` | How many items go on each page. When it is missing, the `page_size` of qwcconfig.json is used. |
| `collection_size` | The most items to paginate. When it is missing, the `collection_size` of qwcconfig.json is used. 0 means no limit. |

## Where the pages go

A paginated page must be an index file, such as `content/posts/index.html` or `content/posts/index.md`,
because the later pages are written into folders next to it:

| Page | Output | Address |
| --- | --- | --- |
| 1 | `output/posts/index.html` | `/posts/` |
| 2 | `output/posts/page/2/index.html` | `/posts/page/2/` |
| 3 | `output/posts/page/3/index.html` | `/posts/page/3/` |

An empty list still makes page 1, so a link to the list always works.

## The paginator

`.Paginator` holds the current page:

| Field | What it holds |
| --- | --- |
| `.Items` | The items on this page. It is a collection, so `Offset`, `Limit`, `Slice` and `Reverse` work on it. |
| `.PageNumber` | The number of this page, starting at 1. |
| `.TotalPages` | How many pages there are. |
| `.FirstPageURL` | The address of the first page. |
| `.LastPageURL` | The address of the last page. |
| `.PreviousPageURL` | The address of the page before this one. It is empty on the first page. |
| `.NextPageURL` | The address of the page after this one. It is empty on the last page. |
| `.PageURLs` | The address of every page, in order. |

`.Pages` gives numbered links around the current page. Its value is how many pages to show on each side:

```html
{{ $url := use "std/url" }}
<nav>
{{ with .Paginator.PreviousPageURL }}<a href="{{ $url.Relative . }}">Previous</a>{{ end }}
{{ range .Paginator.Pages 2 }}
{{ if .Current }}<strong>{{ .Number }}</strong>{{ else }}<a href="{{ $url.Relative .URL }}">{{ .Number }}</a>{{ end }}
{{ end }}
{{ with .Paginator.NextPageURL }}<a href="{{ $url.Relative . }}">Next</a>{{ end }}
</nav>
```

On page 5 of 9, `.Pages 2` gives pages 3 to 7. On page 1 it gives pages 1 to 3, because the list stops at the first page.
`.Pages` with no value gives only the current page.
To show every page, pass `.Paginator.TotalPages`.

Each link has `.Number`, `.URL` and `.Current`, which is true for the current page.

A shared pager is a good fit for an include. Define it once with `{{ define "pager" }}` and call it with `{{ template "pager" . }}` on every paginated page.
