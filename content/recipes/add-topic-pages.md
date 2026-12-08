<!--{"layout": "recipe.html", "title": "Add topic pages", "description": "Tag your pages, then make one page for each tag and one page that lists the tags.", "date": "2026-10-05", "tags": ["tags", "pagination"], "skip_templates": true}-->
Give each page its tags:

```html
<!--{"title": "Start a blog", "tags": ["@start-here", "pagination"]}-->
```

Make one template page for every tag, such as `content/tags/term.html`:

```html
<!--{"layout": "base.html", "title": "Topic", "paginate": {"from": "%tagentries%", "page_size": 5}}-->
<h1>{{ .Group.Name }}</h1>
<p>{{ .Group.Count }} pages</p>
<ul>
{{ range .Paginator.Items }}
<li><a href="{{ (use "std/url").Relative .URL }}">{{ index .Metadata "title" }}</a></li>
{{ end }}
</ul>
```

It is never written itself. It runs once for each tag, and writes `/tags/pagination/`, `/tags/@start-here/` and so on, next to itself.

Then list the tags in `content/tags/index.html`:

```html
<!--{"layout": "base.html", "title": "Topics", "paginate": {"from": "%tags%", "page_size": 30}}-->
{{ range .Paginator.Items }}
<a href="{{ (use "std/url").Relative .URL }}">{{ index .Metadata "name" }}</a> ({{ index .Metadata "count" }})
{{ end }}
```

To link a page to its own topics, pass each tag to `TermURL` of `std/taxonomy`.
The topics of this site work this way, and they mix docs and recipes.
Index pages are never counted, so a page with a folder address such as `/about/` has no topics.
See [tags and archives](../docs/tags-and-archives.html).
