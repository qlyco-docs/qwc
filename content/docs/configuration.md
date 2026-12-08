<!--{"layout": "doc.html", "title": "Configuration", "description": "The settings in qwcconfig.json, and the address a site is built for.", "sort_key": 2, "tags": ["@start-here", "deploying"], "skip_templates": true}-->
## qwcconfig.json

Every site has a `qwcconfig.json` in its folder. `qwc init` writes this one:

```json
{
	"url": "http://localhost:8080/",
	"page_size": 32,
	"collection_size": 320,
	"markdown": {
		"heading_ids": false,
		"smart_typography": false
	}
}
```

| Key | What it does | Default |
| --- | --- | --- |
| `url` | The address the site is served from. | `http://localhost:8080/` |
| `page_size` | How many items go on each page of a paginated list. | 32 |
| `collection_size` | The most items a collection gives, see [collections](collections.html). 0 means no limit. | 320 |
| `markdown` | The markdown settings of the whole site, see [pages](pages.html#markdown). A page can change them in its front matter. | both false |

A key qwc does not know stops the build, so a typo such as `page_szie` is never ignored without a word.

## The site address

The `url` is the full address of the site, such as `https://example.com/`.
It must start with `http://` or `https://` and have a host.

The path of the address matters. A site at the root of a domain has the path `/`.
A site in a folder of a domain, such as `https://user.github.io/project/`, has the path `/project/`.
qwc puts that path in front of every link that goes through the [url plugin](plugins.html#url),
so the same source works in both places.

```html
<a href="{{ (use "std/url").Relative "/posts/" }}">Posts</a>
```

With the url `https://example.com/` the link is `/posts/`.
With the url `https://user.github.io/project/` the link is `/project/posts/`.

Links written by hand, such as `<a href="/posts/">`, are never changed.
They only work on a site at the root of a domain.
Relative links such as `../posts/` work everywhere, because the browser resolves them.

## Building for another address

`qwc build --url` builds the site for another address, and leaves `qwcconfig.json` as it is.
This is how a deploy workflow builds a site for the address it is published at:

```sh
qwc build --url https://user.github.io/project/
```

`qwc serve` always serves on localhost, and keeps the path of the url.
So a site with the url `https://user.github.io/project/` is served at `http://localhost:8080/project/`,
and every link works the same way as on the real site.
`qwc serve --url` sets the address the path is taken from.

`qwc serve` reads `qwcconfig.json` again on every rebuild, so a change to it is used without a restart.
