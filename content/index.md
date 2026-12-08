<!--{"layout": "base.html", "markdown": {"smart_typography": true}}-->
# qwc

qwc (said like "quick") is a small static site generator written in Go.
It reads a folder of markdown, HTML and other text files, and writes a plain static site that any web server can host.

It does a few things, and tries to do them well:

- **Markdown and HTML pages**, with JSON front matter.
- **Layouts and includes**, using Go templates.
- **Collections** of pages, picked with simple patterns such as `posts` or `blogs/**`.
- **Pagination** of any collection.
- **Tags and date archives**, with one page for each tag, year, month or day.
- **Plugins**, which are plain Go values that templates call.

## Quick start

Install qwc with Go:

```sh
go install github.com/qlyco/qwc@latest
```

Make a site, add a first page, and look at it:

```sh
mkdir my-site
cd my-site
qwc init
echo "# Hello" > content/index.md
qwc serve
```

Then open <http://localhost:8080/>. The [getting started guide](docs/getting-started.html) walks through the rest.

## Read the docs

- [Getting started](docs/getting-started.html) shows how to install qwc and build a first site.
- [Pages](docs/pages.html) and [templates](docs/templates.html) cover how a site is written.
- [Collections](docs/collections.html), [pagination](docs/pagination.html) and [tags and archives](docs/tags-and-archives.html) cover lists of pages.
- [Deploying](docs/deploying.html) shows how to publish a site on GitHub Pages.
- [Extending qwc](docs/extending.html) shows how to write a plugin.

Or see [every doc](docs/).

## Latest recipes


{{ $collections := use "std/collections" -}}
{{ $url := use "std/url" -}}
{{ range $collections.List "recipes" 3 -}}
- [{{ index .Metadata "title" }}]({{ $url.Relative .URL }}): {{ index .Metadata "description" }}
{{ end }}
There are {{ $collections.Total "docs" }} docs and {{ $collections.Total "recipes" }} [recipes](recipes/), on {{ $collections.Total "%tags%" }} [topics](tags/).
