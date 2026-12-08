<!--{"layout": "doc.html", "title": "Getting started", "description": "Install qwc, make a site, and build it.", "sort_key": 1, "tags": ["@start-here"], "skip_templates": true}-->
## Install

qwc is one Go program, and it needs Go 1.26 or newer. Go 1.21 and newer download a newer Go by themselves when it is needed. Install qwc with:

```sh
go install github.com/qlyco/qwc@latest
```

This puts `qwc` in the `bin` folder of your Go path, which is `~/go/bin` by default.
Check that it works:

```sh
qwc version
```

To use a fixed version, put a version tag in place of `latest`, such as `@v1.0.0`.

## Make a site

qwc always works on the current folder. Make a folder and turn it into a site:

```sh
mkdir my-site
cd my-site
qwc init
```

`qwc init` makes these folders and one file:

```text
my-site/
  content/          the pages of the site
  layouts/          the templates that wrap pages
  includes/         small templates that layouts and pages share
  static/           files that are copied as they are, such as images and CSS
  data/             JSON files that templates can read
  qwcconfig.json    the settings of the site
```

It stops with an error when the folder already has a `qwcconfig.json`, so it never overwrites a site.
Any folder that is missing later counts as empty, so a site only needs the folders it uses.

## Add a page

Make the file `content/index.md`:

```markdown
# Hello

This is my first qwc site.
```

## Build

```sh
qwc build
```

qwc writes the site into the `output` folder. `content/index.md` becomes `output/index.html`.
The `output` folder belongs to qwc. Every build replaces it, so do not keep anything else in it.
qwc builds the site in a hidden `.output.temp` folder first, and only puts it in place of `output` when every page worked.
So `output` always holds a complete site, and when a build fails it keeps the last good one.

## Look at it

```sh
qwc serve
```

This builds the site and serves it at <http://localhost:8080/>.
Type `r` and press Enter to build again after a change. Press Ctrl+C to stop.
When a rebuild fails, the error is printed and the last good build is still served.

`qwc serve` is for testing on your own computer only. To publish a site, see [deploying](deploying.html).

## The commands

| Command | What it does |
| --- | --- |
| `qwc init` | Turn the current folder into a new site. |
| `qwc build [--url URL]` | Build the site into `output/`. |
| `qwc serve [--port N] [--url URL]` | Build the site and serve it on localhost. The port is 8080 by default. |
| `qwc version` | Print the version of qwc. |
| `qwc help` | Print the list of commands. |

`--url` builds the site for another address than the `url` in `qwcconfig.json`, see [configuration](configuration.html).
Add `-h` after a command, such as `qwc serve -h`, to see its options.

## Next

Read [configuration](configuration.html), then [pages](pages.html).
