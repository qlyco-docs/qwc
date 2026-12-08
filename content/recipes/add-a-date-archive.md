<!--{"layout": "recipe.html", "title": "Add a date archive", "description": "Pages for every year, month and day that has posts.", "date": "2026-10-05 18:00:00", "tags": ["archives", "pagination"], "skip_templates": true}-->
Pages with a `date` are grouped by year, month and day. Each group needs one template page.

| Template page | Variable | Writes |
| --- | --- | --- |
| `content/archive/year.html` | `%yearentries%` | `/archive/2026/` |
| `content/archive/month.html` | `%monthentries%` | `/archive/2026/10/` |
| `content/archive/day.html` | `%dayentries%` | `/archive/2026/10/05/` |
| `content/archive/months.html` | `%monthsbyyear%` | `/archive/2026/months/` |
| `content/archive/days.html` | `%daysbymonth%` | `/archive/2026/10/days/` |

A year page is the same as a topic page, with another variable:

```html
<!--{"layout": "base.html", "title": "Year", "paginate": {"from": "%yearentries%"}}-->
<h1>{{ .Group.Name }}</h1>
{{ range .Paginator.Items }}<p>{{ index .Metadata "title" }}</p>{{ end }}
```

The `months` and `days` pages list the smaller groups instead of posts, so a year can link to each of its months.

For links from a post to its own day, month and year, pass its date to `std/archive`:

```html
{{ $archive := use "std/archive" }}
{{ with $archive.MonthURL (index .Metadata "date") }}<a href="{{ (use "std/url").Relative . }}">This month</a>{{ end }}
```

This recipe has a date with a time, and still sits on the right day. The [archive](../archive/) of this site uses all five template pages.
