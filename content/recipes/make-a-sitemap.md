<!--{"layout": "recipe.html", "title": "Make a sitemap of every page", "description": "List every page of the site in sitemap.xml, including the topic and archive pages.", "date": "2026-12-05", "tags": ["text-files", "collections"], "skip_templates": true}-->
A sitemap tells search engines which pages a site has. In qwc it is a text file in `content/`, so it is a template like any page.

## Start with the pages

Make `content/sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
{{- $collections := use "std/collections" -}}
{{- $url := use "std/url" }}
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
<url><loc>{{ $url.Absolute "/" | html }}</loc></url>
{{- range $collections.List "**/" 0 }}
<url><loc>{{ $url.Absolute .URL | html }}</loc></url>
{{- end }}
{{- range $collections.List "**" 0 }}
<url><loc>{{ $url.Absolute .URL | html }}</loc></url>
{{- end }}
</urlset>
```

- `**/` lists every folder that has an index page, such as `/docs/` and `/recipes/`.
- `**` lists every other page, such as `/docs/pages.html`.
- The home page is the index page of `content/` itself, so no pattern lists it, and it is added by hand.
- The `0` turns off the `collection_size` limit, so a large site never loses pages.
- `Absolute` gives the full address that a sitemap needs, such as `https://qlyco.github.io/qwc/docs/`.
- A text file prints values as they are, so `| html` escapes each address and the XML stays valid.
- The `{{-` before each action removes the line break before it, so `<?xml ?>` stays on the first line.

Drafts are never listed, so an unlisted page stays out of the sitemap too.

## Leave a page out

Some pages are not worth listing, such as the page for a missing address. Skip it with `if`:

```xml
{{- range $collections.List "**" 0 }}{{ if ne .URL "/404.html" }}
<url><loc>{{ $url.Absolute .URL | html }}</loc></url>
{{- end }}{{ end }}
```

## Add the topic and archive pages

Group pages are made from template pages, which no pattern lists. The list variables give their addresses:

```xml
{{- range $collections.List "%tags%" 0 }}
<url><loc>{{ $url.Absolute .URL | html }}</loc></url>
{{- end }}
```

`%years%`, `%months%` and `%days%` work the same way.
`%monthsbyyear%` and `%daysbymonth%` give maps of groups instead of lists, so range over the key and the group:

```xml
{{- range $key, $group := $collections.List "%monthsbyyear%" 0 }}
<url><loc>{{ $url.Absolute $group.URL | html }}</loc></url>
{{- end }}
```

The [sitemap of this site](../sitemap.xml) is made this way, with all eight sources.
See [feeds and sitemaps](../docs/feeds-and-sitemaps.html) and [tags and archives](../docs/tags-and-archives.html).
