<!--{"layout": "recipe.html", "title": "Add a stylesheet to some pages", "description": "Use a block in the outer layout, and fill it from a layout further in.", "date": "2026-11-02T02:00:00+08:00", "tags": ["layouts"], "skip_templates": true}-->
Sometimes only some pages need an extra line in the `<head>`. Mark the place in the outer layout with a `block`:

`layouts/base.html`:

```html
<head>
<title>{{ index .Metadata "title" }}</title>
{{ block "head-extra" . }}{{ end }}
</head>
```

Fill it in a layout that wraps those pages:

`layouts/post.html`:

```html
<!--{"layout": "base.html"}-->
{{ define "head-extra" }}<link rel="stylesheet" href="{{ (use "std/url").Relative "/post.css" }}">{{ end }}
<article>{{ template "content" . }}</article>
```

Pages that use `post.html` get the stylesheet. Pages that use `base.html` on their own get nothing.

On this site, the recipe layout fills the block with the date of the recipe, and its chain is three layouts long: `recipe.html`, then `article.html`, then `base.html`.
See [layouts and includes](../docs/layouts-and-includes.html).
