<!--{"layout": "recipe.html", "title": "Start a blog", "description": "A posts folder, a paginated list, and a layout for posts.", "date": "2026-09-14", "tags": ["@start-here", "collections", "pagination"], "skip_templates": true}-->
A blog is a folder of posts and one page that lists them.

Put each post in `content/posts/`, with a title and a date:

```html
<!--{"layout": "post.html", "title": "Hello", "date": "2026-09-14"}-->
My first post.
```

Then make `content/posts/index.html`, which lists the folder ten posts at a time:

```html
<!--{"layout": "base.html", "title": "Posts", "paginate": {"from": "posts", "page_size": 10}}-->
<h1>Posts</h1>
<ul>
{{ range .Paginator.Items }}
<li><a href="{{ (use "std/url").Relative .URL }}">{{ index .Metadata "title" }}</a></li>
{{ end }}
</ul>
```

The pattern `posts` lists the pages directly inside `content/posts`, newest date first.
The list page itself is never an item, because it is an index page.
The later pages are written to `/posts/page/2/` and so on.

For the links between the pages, see [share a pager between lists](share-a-pager.html).
For the details, see [collections](../docs/collections.html) and [pagination](../docs/pagination.html).
