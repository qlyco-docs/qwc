<!--{"layout": "doc.html", "title": "Feeds and sitemaps", "description": "Write RSS feeds, sitemaps and other text files with templates.", "sort_key": 10, "tags": ["text-files", "templates"], "skip_templates": true}-->
## Text files

Any file in `content/` that is not markdown or HTML is a text file.
It keeps its name, so `content/feed.xml` becomes `/feed.xml`.
It is a template like every other page, which makes it a good fit for feeds, sitemaps and JSON files.

Text files use `text/template`, which prints every value as it is.
That keeps the file exactly as written, but a value with `&` or `<` would break the XML.
So pass every value through the built in `html` function, which escapes `&`, `<`, `>` and quotes.

Text files usually have no layout, so they are written as they are.

## An RSS feed

`content/feed.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
{{- $collections := use "std/collections" }}
{{- $url := use "std/url" }}
{{- $site := (use "std/data").Read "site.json" }}
<rss version="2.0">
<channel>
<title>{{ $site.title | html }}</title>
<link>{{ $url.Absolute "/" | html }}</link>
<description>{{ $site.description | html }}</description>
{{- range $collections.List "posts" 10 }}
<item>
<title>{{ index .Metadata "title" | html }}</title>
<link>{{ $url.Absolute .URL | html }}</link>
<guid>{{ $url.Absolute .URL | html }}</guid>
</item>
{{- end }}
</channel>
</rss>
```

`List "posts" 10` gives the newest 10 posts, and `Absolute` gives full addresses, which a feed needs.
The `-` in `{{-` removes the white space before the action, so the XML declaration stays on the first line.

## A sitemap

`content/sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
{{- $collections := use "std/collections" }}
{{- $url := use "std/url" }}
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
<url><loc>{{ $url.Absolute "/" | html }}</loc></url>
{{- range $collections.List "**" 0 }}
<url><loc>{{ $url.Absolute .URL | html }}</loc></url>
{{- end }}
</urlset>
```

`**` lists every page of the site, and the `0` turns off the limit.
Index pages are never items, so the home page is added by hand. Add other index pages the same way, or list folders with a pattern such as `**/`.
This site has its own [sitemap](../sitemap.xml).
