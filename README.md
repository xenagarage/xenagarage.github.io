# xenagarage.github.io

Source of <https://xenagarage.github.io>, the xena garage site: notes from the garage. All content that will be provided open on Xena Garage lives here.

The site is a Jekyll blog served by GitHub Pages. It has a home page with the post list, an about page, the posts, an Atom feed at `/feed.xml` and a sitemap at `/sitemap.xml`.

## What is in the repo

| Path | Purpose |
|---|---|
| `_config.yml` | Site title, description, URL, permalink pattern and plugins |
| `_layouts/` | `default.html` (page shell) and `post.html` (a single post) |
| `_posts/` | Published posts, one Markdown file each |
| `_drafts/` | Unpublished posts |
| `index.html`, `about.md`, `404.html` | Home page, about page and the not-found page |
| `assets/css/style.css` | The one stylesheet |
| `robots.txt` | Allows all crawlers and points them to the sitemap |
| `.github/` | CI workflow and Dependabot settings |

## Run it locally

You need Ruby 3.3 (the exact version is in `.ruby-version`) and Bundler.

```sh
bundle config set --local path vendor/bundle   # keep gems inside the repo folder
bundle install
bundle exec jekyll serve --drafts
```

Then open <http://localhost:4000>. `--drafts` also shows the files in `_drafts/`.

To run the same checks as CI:

```sh
bundle exec jekyll build --strict_front_matter
bundle exec htmlproofer ./_site --disable-external
```

## How it deploys

GitHub Pages builds the `main` branch from the repository root and publishes the result. Every push to `main` is a deploy, and the rebuild takes about a minute.

Pages runs its own copy of Jekyll in safe mode. It ignores the `Gemfile` and uses the versions listed at <https://pages.github.com/versions.json>. The `Gemfile` pins the same `github-pages` gem version so that a local build and the CI build match the published one. Only plugins on the [GitHub Pages allow-list](https://pages.github.com/versions/) work.

The workflow in `.github/workflows/ci.yml` builds the site and runs html-proofer on every push and pull request. It checks only and has no part in publishing.

## Writing a post

- New post: add `_posts/YYYY-MM-DD-some-title.md` with front matter (`layout: post`, `title`, optional `subtitle` and `tags`), then push. The URL is `/YYYY/some-title/`.
- Drafts go in `_drafts/` (no date in the filename). They aren't published until you move them to `_posts/`.
- Renaming a published post file changes its public URL, so keep published filenames as they are.

```yaml
---
layout: post
title: A title
subtitle: One optional line under the title.
tags: [gpu, lora]
---
```

## Design

One CSS file (`assets/css/style.css`), Inter + JetBrains Mono loaded from Google Fonts, safety-orange accent, automatic dark mode, a print stylesheet and reduced-motion support. Body, muted, accent and code text colours meet WCAG AA contrast (4.5:1) in both the light and the dark theme.

## License

See `LICENSE`.
