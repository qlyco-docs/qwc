<!--{"layout": "recipe.html", "title": "Read settings from a data file", "description": "Keep the name of the site and its menu in JSON files.", "date": "2026-12-01", "tags": ["plugins", "data"], "skip_templates": true}-->
Values that many pages share can live in `data/`. A JSON object is read as a map:

`data/site.json`:

```json
{"title": "qwc", "repo": "https://github.com/qlyco/qwc"}
```

```html
{{ $site := (use "std/data").Read "site.json" }}
<title>{{ $site.title }}</title>
```

A JSON array is read as a list:

`data/nav.json`:

```json
[{"label": "Home", "path": "/"}, {"label": "Docs", "path": "/docs/"}]
```

```html
{{ range (use "std/data").Read "nav.json" }}
<a href="{{ (use "std/url").Relative .path }}">{{ .label }}</a>
{{ end }}
```

The menu of this site comes from a file like this one.
See [plugins](../docs/plugins.html).
