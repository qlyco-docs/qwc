<!--{"layout": "recipe.html", "title": "Share a pager between lists", "description": "Write the page links once in an include, and use them on every list.", "date": "2026-09-28", "tags": ["pagination", "layouts"], "skip_templates": true}-->
Every paginated page needs the same links to the pages around it.
Write them once as a named template in an include, such as `includes/lists.html`:

```html
{{ define "pager" }}
{{ $url := use "std/url" }}
{{ with .Paginator }}{{ if gt .TotalPages 1 }}
<nav>
{{ with .PreviousPageURL }}<a href="{{ $url.Relative . }}">Previous</a>{{ end }}
{{ range .Pages 1 }}
{{ if .Current }}<strong>{{ .Number }}</strong>{{ else }}<a href="{{ $url.Relative .URL }}">{{ .Number }}</a>{{ end }}
{{ end }}
{{ with .NextPageURL }}<a href="{{ $url.Relative . }}">Next</a>{{ end }}
</nav>
{{ end }}{{ end }}
{{ end }}
```

Then call it on each list, and pass the page on with the dot:

```html
{{ template "pager" . }}
```

The `if gt .TotalPages 1` hides the links when the list fits on one page.
`.Pages 1` shows one page on each side of the current one.

The recipes, topics and archive pages of this site all use one pager like this.
See [layouts and includes](../docs/layouts-and-includes.html) and [pagination](../docs/pagination.html).
