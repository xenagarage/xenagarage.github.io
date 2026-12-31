source "https://rubygems.org"

# GitHub Pages builds this site with the github-pages gem, which pins Jekyll,
# the allowed plugins, kramdown and Liquid to exact versions. 232 is the
# version listed at https://pages.github.com/versions.json (Jekyll 3.10.0,
# Ruby 3.3.4). Check that page before accepting a version bump.
gem "github-pages", "233", group: :jekyll_plugins

# `jekyll serve` needs webrick on Ruby 3 and later.
gem "webrick", "~> 1.8"

# Link and markup checks on the built site. CI runs them.
group :test do
  gem "html-proofer", "~> 5.2"
end
