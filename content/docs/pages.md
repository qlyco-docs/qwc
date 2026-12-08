<!--{"layout": "doc.html", "title": "Pages", "description": "Content files, front matter, markdown, and where each page is written.", "sort_key": 3, "tags": ["@start-here", "front-matter"], "skip_templates": true}-->
## The content folder

Every file in `content/` is a page. Its place in the folder decides its place in the site:

| Source | Output | Address |
| --- | --- | --- |
| `content/index.md` | `output/index.html` | `/` |
| `content/about.md` | `output/about.html` | `/about.html` |
| `content/about/index.md` | `output/about/index.html` | `/about/` |
| `content/posts/hello.html` | `output/posts/hello.html` | `/posts/hello.html` |
| `content/feed.xml` | `output/feed.xml` | `/feed.xml` |

A markdown file gets the `.html` extension. Every other file keeps its name.
For clean addresses such as `/about/`, put the page in a folder as `index.md` or `index.html`.

Files and folders whose name starts with a dot, such as `.draft.md` or `.notes/`, are skipped.

Content files must be text. Images and other binary files belong in `static/`.

## Three kinds of page

- **Markdown** (`.md`) is turned into HTML. It supports GitHub Flavored Markdown, so tables, task lists, strikethrough and bare links work. Raw HTML inside markdown is kept as it is.
- **HTML** (`.html`) is written as it is, after its templates run.
- **Any other text file**, such as `.xml`, `.txt` or `.json`, is written with its own name. This is how a site has a feed or a sitemap, see [feeds and sitemaps](feeds-and-sitemaps.html).

Every page is a Go template, see [templates](templates.html).

## Markdown

On top of GitHub Flavored Markdown, every markdown page can use:

| Feature | Write | Result |
| --- | --- | --- |
| Your own id and class | `## Install {#setup .note}` | The heading gets `id="setup"` and `class="note"`. |
| Footnotes | `Text[^1]` and, below it, `[^1]: The note.` | A numbered link, and the notes in a list at the end of the page. |
| Definition lists | `Layout` on one line, `: The template that wraps a page.` on the next | A `<dl>` with the term and its meaning. |

These only act when you write them, so they are always on.

### Markdown settings

Two settings change text you did not mark up, so they are off unless you turn them on:

| Setting | When it is true |
| --- | --- |
| `heading_ids` | Every heading gets an id made from its text, so `## Front matter` can be linked as `#front-matter`. |
| `smart_typography` | Straight quotes become curly quotes, `--` becomes a dash and `...` becomes an ellipsis. Code is never changed. |

Set them for the whole site in [qwcconfig.json](configuration.html):

```json
"markdown": {"heading_ids": true, "smart_typography": false}
```

A page can change them in its front matter. It only lists the settings it changes, and the rest come from qwcconfig.json:

```html
<!--{"title": "An essay", "markdown": {"smart_typography": true}}-->
```

A key that is not one of the two, or a value that is not `true` or `false`, stops the build with an error that names the file.
This site turns on `heading_ids` for every page, and its home page also turns on `smart_typography`.

## Front matter

A page can start with front matter. It is a JSON object inside an HTML comment:

```html
<!--{"layout": "base.html", "title": "Hello", "date": "2026-12-01", "tags": ["go"]}-->
<p>The page starts here.</p>
```

The comment must be at the very start of the file, before anything but white space.
It is removed from the output, and the line breaks right after it are removed too.
Front matter that is not valid JSON stops the build with an error that names the file.

Every key is available to templates through `.Metadata`, so a page can hold any value it needs, such as a title or a summary.
A few keys change how qwc builds the page:

| Key | Type | What it does |
| --- | --- | --- |
| `layout` | text | The layout that wraps the page, see [layouts and includes](layouts-and-includes.html). |
| `draft` | true or false | Leaves the page out of every collection. |
| `skip_templates` | true or false | Writes the page without running it as a template. |
| `paginate` | object | Splits a collection over many pages, see [pagination](pagination.html). |
| `tags` | text or list of text | The tags of the page, see [tags and archives](tags-and-archives.html). |
| `date` | text | The date of the page, used for sorting and date archives. |
| `sort_key` | text or number | Puts the page before pages without one, in the order of the keys. |
| `markdown` | object | Changes the markdown settings for this page, see [markdown settings](#markdown-settings). |

The keys match exactly, so `"Layout"` is not `"layout"`.
A key with the wrong type is ignored, so `"draft": "yes"` does not make a draft. `markdown` is the one exception, and a mistake in it stops the build.

### Drafts

A page with `"draft": true` is still built, so it can be checked at its address.
It is never listed by a collection, so no list, feed or tag page links to it.

### Dates

A `date` can be written in any of these forms:

```text
2026-12-01
2026-12-01T09:30:00Z
2026-12-01T09:30:00+08:00
2026-12-01 09:30:00
2026-12-01T09:30:00
```

The date is used as the author wrote it. A time zone, when there is one, does not move the page to another day.

### Skip templates

A page with `"skip_templates": true` is not run as a template.
This is useful for a page that shows template code, like this one.
Its layouts still run.

## Static files

Files in `static/` are copied into `output/` as they are, at the same path.
`static/style.css` becomes `/style.css`, and `static/img/logo.png` becomes `/img/logo.png`.
Hidden files are copied too, so a folder such as `.well-known` works.

When a page and a static file have the same output path, the page wins.

Two pages may not write to the same output path. That stops the build with an error that names both pages.
