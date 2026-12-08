<!--{"layout": "recipe.html", "title": "Keep a page unlisted", "description": "A draft page is built but left out of every list.", "date": "2026-11-30", "tags": ["front-matter", "collections"], "skip_templates": true}-->
Mark a page as a draft:

```html
<!--{"title": "How this site is built", "draft": true}-->
```

It is still built, so it works at its address and links to it work.
But no collection lists it, so it is not on a paginated list, a topic page, an archive page or a sitemap that is made from collections.

This site has one. [How this site is built](how-this-site-is-built.html) sits in the recipes folder, and it is linked from the footer of every page, but it is not on the [list of recipes](./).
See [pages](../docs/pages.html).
