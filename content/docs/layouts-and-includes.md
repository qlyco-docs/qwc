<!--{"layout": "doc.html", "title": "Layouts and includes", "description": "Wrap pages in layouts, chain layouts, and share parts with includes.", "sort_key": 4, "tags": ["layouts"], "skip_templates": true}-->
## Layouts

A layout is a template in `layouts/` that wraps a page.
It prints the page where it has `{{ template "content" . }}`.

`layouts/base.html`:

```html
<!doctype html>
<html lang="en">
<head>
<title>{{ index .Metadata "title" }}</title>
</head>
<body>
<main>
{{ template "content" . }}
</main>
</body>
</html>
```

A page picks its layout with the `layout` key of its front matter:

```html
<!--{"layout": "base.html", "title": "About"}-->
<h1>About</h1>
```

The name is the path inside `layouts/`, so `"layout": "blog/post.html"` is `layouts/blog/post.html`.
A layout that does not exist stops the build.

A page without a `layout` is written on its own. That is what a feed or a sitemap wants.

Every template in a layout sees the same data as the page, so `.Metadata` in a layout is the front matter of the page.

## Layout chains

A layout can have its own front matter with a `layout` key. Then it is wrapped in that layout too.

`layouts/post.html`:

```html
<!--{"layout": "base.html"}-->
<article>
<h1>{{ index .Metadata "title" }}</h1>
{{ template "content" . }}
</article>
```

A page with `"layout": "post.html"` is put into `post.html`, and the result is put into `base.html`.
A chain can be as long as needed. A layout that comes back in its own chain is an error.
Only the `layout` key of a layout's front matter is read, and the front matter is never printed.

The page is run as a template once. Its result is passed to each layout as finished text, and is never run again.

## Blocks

A layout can mark a part that layouts further in can replace, with `block`:

`layouts/base.html`:

```html
<head>
{{ block "head-extra" . }}{{ end }}
</head>
```

`layouts/post.html`:

```html
<!--{"layout": "base.html"}-->
{{ define "head-extra" }}<link rel="stylesheet" href="/post.css">{{ end }}
<article>{{ template "content" . }}</article>
```

Pages that use `post.html` get the extra stylesheet. Pages that use `base.html` on its own do not.
Each chain of layouts has its own set of templates, so a `define` in one chain never leaks into another.

## Includes

An include is a template in `includes/` that any page or layout can use.
Only `.html` files are read. An include is called by its path in the site folder:

```html
{{ template "includes/header.html" . }}
```

The `.` passes the data of the page on, so the include can read `.URL` and `.Metadata`.
Without it the include gets no data.

An include file can also hold named templates. Every page and layout can call them:

`includes/cards.html`:

```html
{{ define "card" }}
<div class="card"><a href="{{ .URL }}">{{ index .Metadata "title" }}</a></div>
{{ end }}
```

```html
{{ range (use "std/collections").List "posts" }}{{ template "card" . }}{{ end }}
```

Includes work in every kind of page, so a feed can use them too.
Variables do not cross into an include. Each include calls `use` for the plugins it needs.
