<!--{"layout": "recipe.html", "title": "Order pages by hand", "description": "Use sort_key when the order of a list matters more than its dates.", "date": "2026-10-19T08:30:00Z", "tags": ["collections", "front-matter"], "skip_templates": true}-->
Lists are newest first. For a guide, a reading order is better. Give each page a `sort_key`:

```html
<!--{"title": "Getting started", "sort_key": 1}-->
```

Pages with a key come first, smallest key first. Keys are compared in natural order, so `2` comes before `10`.
Pages without a key follow, newest first.

The docs of this site use keys from 1 to 12. That is why a topic page shows its docs first, in reading order, and then its recipes by date.
See [collections](../docs/collections.html).
