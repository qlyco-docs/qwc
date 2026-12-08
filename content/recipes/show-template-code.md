<!--{"layout": "recipe.html", "title": "Show template code on a page", "description": "Two ways to print template code as text.", "date": "2026-12-07T08:00:00", "tags": ["templates"], "skip_templates": true}-->
Every page is a template, so `{{` on a page starts an action. There are two ways to show it as text.

For a page that is mostly examples, turn templates off in its front matter:

```html
<!--{"title": "Show template code on a page", "skip_templates": true}-->
```

Its layouts still run. Every doc and every markdown recipe on this site works this way.

For a page that also needs templates, print the braces as a string:

```html
{{"{{"}} .URL }}
```

[List the files in the static folder](list-static-files.html) does this, because it shows its own code and runs it too.
See [templates](../docs/templates.html).
