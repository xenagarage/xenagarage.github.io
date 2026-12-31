# AGENTS.md

Jekyll blog published by GitHub Pages at https://xenagarage.github.io.
A push to `main` publishes the site, so treat every push as a deploy.

## Commands

```sh
bundle config set --local path vendor/bundle        # once
bundle install                                      # needs Ruby 3.3, see .ruby-version
bundle exec jekyll serve --drafts                   # preview at http://localhost:4000
bundle exec jekyll build --strict_front_matter      # build into _site/
bundle exec htmlproofer ./_site --disable-external  # check links, images, scripts
```

## Rules

- GitHub Pages builds with `github-pages` 232 (Jekyll 3.10, Liquid 4) in safe mode.
  Use only plugins on its allow-list and only Liquid that Jekyll 3.10 supports.
  No custom plugins, no `_plugins/` folder.
- Keep the URL structure: `permalink`, `url` and `baseurl` in `_config.yml`, and the
  filenames in `_posts/`, stay as they are. Add no `CNAME` file.
- Jekyll 3 publishes every Markdown file in the root. A new root file that is not a
  page goes into `exclude:` in `_config.yml`.
- Posts: `_posts/YYYY-MM-DD-title.md` with `layout: post` and `title`. Drafts: `_drafts/`.
- Post, draft and about-page text belongs to the owner. Fix broken markup or front
  matter there and leave the wording alone.
- One stylesheet, `assets/css/style.css`. Colours go through the CSS variables in
  `:root`, with a dark value and a print value. Text contrast stays at WCAG AA (4.5:1).
- Each page has one `h1`, images have `alt` text, links use `relative_url`.
- No analytics, trackers or new third-party requests.
- Pin GitHub Actions to a full commit SHA with the version in a trailing comment.
- Keep `LICENSE` unchanged. State only facts about the owner that the repo already holds.
- Commits: small, one topic each, on `main`.
