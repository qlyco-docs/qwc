<!--{"layout": "doc.html", "title": "Collections", "description": "List pages with patterns, then sort, cut and chain the lists.", "sort_key": 6, "tags": ["collections"], "skip_templates": true}-->
## What a collection is

A collection is a list of pages picked by a pattern.
Templates read collections with the [collections plugin](plugins.html#collections):

```html
{{ $collections := use "std/collections" }}
<ul>
{{ range $collections.List "posts" }}
<li><a href="{{ (use "std/url").Relative .URL }}">{{ index .Metadata "title" }}</a></li>
{{ end }}
</ul>
```

Each item has two fields:

| Field | What it holds |
| --- | --- |
| `.URL` | The address of the page. |
| `.Metadata` | The front matter of the page. |

Drafts are never items. The `index.md` and `index.html` files are never items either, because they are the pages that list a folder.

## Patterns

A pattern is a path inside `content/`, written with forward slashes. It cannot leave the content folder.

| Pattern | What it lists |
| --- | --- |
| `posts` | The pages directly inside `content/posts`. The same as `posts/*`. |
| `posts/*.md` | The markdown files directly inside `content/posts`. |
| `posts/2026-*` | The files directly inside `content/posts` whose name starts with `2026-`. |
| `blogs/*/posts/*` | The pages in the `posts` folder of each folder directly inside `blogs`. |
| `blogs/**` | Every page below `blogs`, at any depth. |
| `blogs/**/*.md` | Every markdown file below `blogs`, including `blogs/a.md`. |
| `projects/` | The folders directly inside `projects`. |
| `projects/**/` | The folders at any depth below `projects`. |

`*` matches any text inside one folder, and `**` matches any text across folders.
When the last part of the pattern is only stars, the items are pages (`.md` and `.html`).
Otherwise the pattern alone decides, so `feeds/*.xml` lists XML files.

A pattern that looks in a folder that does not exist stops the build, so a typo is never an empty list.

## Folders

A pattern with a slash at the end lists folders instead of files.
Each folder is listed through its index page, so its `.URL` is the folder address and its `.Metadata` is the front matter of its `index.md` or `index.html`.
A folder without an index page is not listed. When a folder has both, `index.md` is used.

The sitemap of this site works this way. It lists the sections of the site, such as `/docs/` and `/recipes/`, with `List "**/"`.

## Static files

A pattern that starts with `%static%` lists files in `static/` instead.

```html
{{ range (use "std/collections").List "%static%/gallery/*.jpg" }}
<img src="{{ (use "std/url").Relative .URL }}" alt="">
{{ end }}
```

Each item has only its `.URL`, which is where the file is served, and an empty `.Metadata`.
`%static%` on its own lists the files directly inside `static/`.
Static files are not pages, so a pattern with only stars lists every type of file.

## Sorting

Every collection is sorted the same way:

1. Pages with a `sort_key` come first, smallest key first. Keys are compared in natural order, so `2` comes before `10`.
2. Then the newest `date` comes first.
3. Then the URL, so every build has the same order.

Static files are sorted by URL.

## Size and chaining

`List` gives at most `collection_size` items, which is 320 unless [qwcconfig.json](configuration.html) says otherwise.
A second value sets the limit for one call. 0 means no limit:

```html
{{/* The newest 5 posts */}}
{{ range $collections.List "posts" 5 }}...{{ end }}

{{/* Every post */}}
{{ range $collections.List "posts" 0 }}...{{ end }}
```

A collection can be cut further. These return a new list and never change the original:

| Method | What it returns |
| --- | --- |
| `.Offset 3` | Every item after the first 3. |
| `.Limit 3` | The first 3 items. |
| `.Slice 2 5` | The items from index 2 up to, but not including, index 5. |
| `.Reverse` | The items in reverse order. |

```html
{{ range ($collections.List "posts").Offset 1 }}...{{ end }}
```

Values past the end of the list are moved to the end, so a short list never causes an error.
`len` gives the number of items.

`Total` gives the number of pages a pattern matches, without any limit:

```html
<p>{{ $collections.Total "posts" }} posts</p>
```

## Lists and groups

Most patterns give a list. The group variables, such as `%tagentries%`, give groups instead.
`.Type` tells them apart. It is `slice` for a list and `map` for groups.
See [tags and archives](tags-and-archives.html).

Printing a collection, such as `{{ $collections.List "posts" }}`, shows it as JSON. This helps when a list is not what you expect.
