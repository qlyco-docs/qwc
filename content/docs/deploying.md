<!--{"layout": "doc.html", "title": "Deploying", "description": "Publish a site on GitHub Pages or any static host.", "sort_key": 11, "tags": ["deploying"], "skip_templates": true}-->
## What to publish

`qwc build` writes the whole site into `output/`. That folder is a plain static site,
so any web server or static host can serve it. Only the address matters:
build the site for the address it is served from, see [configuration](configuration.html).

```sh
qwc build --url https://example.com/
```

Then upload the contents of `output/`.

## GitHub Pages

GitHub Pages can serve a site in two places:

- A **user or organization site**, from a repository named `user.github.io`. It is served at `https://user.github.io/`.
- A **project site**, from any other repository. It is served in a folder, such as `https://user.github.io/project/`.

Both work with the same source. qwc puts the folder in front of every link that goes through `std/url`,
so a project site works as long as its templates use `Relative` and `Absolute` for site paths.

## Deploy with GitHub Actions

qwc has a reusable workflow that installs qwc, builds the site for the address GitHub Pages gives it, and publishes it.
Add this file to the repository of the site as `.github/workflows/deploy.yml`:

```yaml
name: Deploy site

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  pages:
    uses: qlyco/qwc/.github/workflows/deploy.yml@vX.Y.Z
    with:
      version: vX.Y.Z
      root: .
```

Put a released version of qwc, such as `v1.0.0`, in place of both `vX.Y.Z`.
The workflow installs that version with `go install`, so every build uses the same qwc.

`root` is the folder of the site in the repository, the one that holds `qwcconfig.json`. It is `.` when the site is the whole repository.
When it is a folder such as `site`, the `push` trigger can watch only that folder:

```yaml
on:
  push:
    branches:
      - main
    paths:
      - site/**
```

Then, on GitHub, open the settings of the repository, go to Pages, and set the source to GitHub Actions.
Every push to `main` builds and publishes the site.

The workflow builds with `--url` set to the address of the Pages site,
so the `url` in `qwcconfig.json` is only used for builds on your own computer.

## Check a project site before you publish

`qwc serve` keeps the path of the site address, so a project site can be checked on your own computer:

```sh
qwc serve --url https://user.github.io/project/
```

The site is served at `http://localhost:8080/project/`. A link that leaves out the folder shows up as a broken link here, before it is published.
