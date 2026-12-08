<!--{"layout": "doc.html", "title": "Tags and archives", "description": "Tag pages, date archives, and the variables that list them.", "sort_key": 8, "tags": ["tags", "archives", "collections"], "skip_templates": true}-->
## Tags

A page lists its tags in its front matter, as one text or as a list:

```html
<!--{"title": "Hello", "date": "2026-12-01", "tags": ["Go", "static-sites"]}-->
```

A tag is one word. It can hold letters, digits and the symbols `-` `_` `+` `@`, and it must start with a letter, a digit or `@`.
So `go`, `c++`, `static-sites` and `@beta` are tags, and `c#`, `v4.0` and `two words` are not.
A tag that breaks these rules stops the build, with an error that names the page.

Tags are not case sensitive. `Go` and `go` are the same tag, and its key is always lowercase.
Its name, the text to show, is taken as written from the first page in collection order.

These rules keep every tag safe to use as a folder name and as part of an address.

## Dates

A page with a `date` belongs to a year, a month and a day. A page without a date, or with a date that cannot be read, is in no date group.
See [pages](pages.html) for the date forms.

## The list variables

A variable is a name that can be used in place of a pattern, in `List`, `Total` and the `from` of `paginate`.
These give a list with one item for each group:

| Variable | One item for each |
| --- | --- |
| `%tags%` | tag, sorted by key |
| `%years%` | year that has pages, newest first |
| `%months%` | month that has pages, newest first |
| `%days%` | day that has pages, newest first |

Each item has the address of its group page as `.URL`, and these keys in `.Metadata`:

| Key | What it holds |
| --- | --- |
| `name` | The text to show, such as `Go` or `2026-12`. |
| `slug` | The key of the group, such as `go` or `2026/12`. |
| `count` | How many pages are in the group. |
| `date` | The newest date among the pages of the group, in the form `2026-12-01T09:30:00`. |
| `year`, `month`, `day` | The parts of the date, on the date groups that have them. |

```html
{{ $url := use "std/url" }}
<ul>
{{ range (use "std/collections").List "%tags%" 0 }}
<li><a href="{{ $url.Relative .URL }}">{{ index .Metadata "name" }}</a> ({{ index .Metadata "count" }})</li>
{{ end }}
</ul>
```

Only pages are counted, which means `.md` and `.html` files that are not drafts and not index pages.

## Group pages

The entries variables make one page for each group. A page that paginates on one of them is a template page:

| Variable | Makes a page for each | Example key | Example address |
| --- | --- | --- | --- |
| `%tagentries%` | tag, with its pages | `go` | `/tags/go/` |
| `%yearentries%` | year, with its pages | `2026` | `/archive/2026/` |
| `%monthentries%` | month, with its pages | `2026/12` | `/archive/2026/12/` |
| `%dayentries%` | day, with its pages | `2026/12/01` | `/archive/2026/12/01/` |
| `%monthsbyyear%` | year, with its months | `2026/months` | `/archive/2026/months/` |
| `%daysbymonth%` | month, with its days | `2026/12/days` | `/archive/2026/12/days/` |

The template page is never written itself. Each group page is written into a folder named after its key, next to the template page.
So `content/tags/term.md` with `"paginate": {"from": "%tagentries%"}` writes `/tags/go/`, `/tags/static-sites/` and so on.
Each group page is paginated on its own, so a tag with many pages also gets `/tags/go/page/2/`.

`content/tags/term.md`:

```html
<!--{"layout": "base.html", "title": "Tag", "paginate": {"from": "%tagentries%", "page_size": 10}}-->
<h1>Tag: {{ .Group.Name }}</h1>
<p>{{ .Group.Count }} pages</p>
<ul>
{{ range .Paginator.Items }}
<li><a href="{{ (use "std/url").Relative .URL }}">{{ index .Metadata "title" }}</a></li>
{{ end }}
</ul>
```

Only one page can paginate on each entries variable.

On a group page, `.Group` holds the group:

| Field | What it holds |
| --- | --- |
| `.Group.Name` | The text to show, such as `Go` or `2026-12`. |
| `.Group.Key` | The key, such as `go` or `2026/12`. |
| `.Group.URL` | The address of the group page. |
| `.Group.Date` | The newest date among the entries. |
| `.Group.Year`, `.Group.Month`, `.Group.Day` | The parts of the date. They are 0 when the group does not have them. |
| `.Group.Count` | How many entries the group has, never cut by `collection_size`. |
| `.Group.Entries` | The entries, cut to `collection_size`. |

For `%monthsbyyear%` and `%daysbymonth%` the entries are the months or days, as items like the ones of `%months%` and `%days%`.
So a year page can link to each of its months.

## Groups in a list

`List` on an entries variable gives every group at once, as a map from key to group:

```html
{{ range $key, $group := (use "std/collections").List "%yearentries%" }}
<h2>{{ $group.Name }}</h2>
<p>{{ $group.Count }} pages</p>
{{ end }}
```

The keys come in alphabetical order. A `collection_size` limit cuts the entries of each group, and never drops a group.

## Links to a tag or a date

The [taxonomy](plugins.html#taxonomy) and [archive](plugins.html#archive) plugins find the page of a tag or a date,
so a post can link to its own tags and archive pages:

```html
{{ $url := use "std/url" }}
{{ $taxonomy := use "std/taxonomy" }}
{{ range $tag := index .Metadata "tags" }}
{{ with $taxonomy.TermURL $tag }}<a href="{{ $url.Relative . }}">{{ $tag }}</a>{{ end }}
{{ end }}
```

This example needs the tags written as a list, because `range` cannot loop over a single text.
The address is empty when the site has no template page for that variable, so `with` leaves the link out.
