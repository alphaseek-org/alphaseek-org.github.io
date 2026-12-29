# AlphaSeek

Industry analysis reports published at https://alphaseek.org.

The site uses [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes),
pinned to version 4.28.1 through Jekyll's `remote_theme` setting. The `dirt` skin is
selected in `_config.yml`.

## GitHub Pages

Minimal Mistakes supports GitHub Pages as a remote theme. Both
`jekyll-remote-theme` and `jekyll-include-cache` are supported by GitHub Pages;
no custom build workflow is required for this theme. Configure Pages to deploy
from the repository's publishing branch and its root directory.

References: [GitHub theme setup](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll),
[supported dependencies](https://pages.github.com/versions/), and
[theme installation](https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/).

Tag and category archives use the theme's Liquid layouts, so they also work in
GitHub Pages' safe mode. The former custom Ruby tag generator is no longer needed.
Existing report URLs, `/about`, `/search`, `/atom.xml`, and `/feed.json` are retained.
Tag links now use `/tags/#tag-name`.

## Local preview

Use Ruby 3.3 to match the GitHub Pages runtime, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000. To check the production build with custom plugins
disabled, run:

```sh
JEKYLL_ENV=production bundle exec jekyll build --safe --strict_front_matter
```

Reports live in `_posts/`, pages in `_pages/`, and the top navigation in
`_data/navigation.yml`. The homepage shows five reports per page. Search keeps
its existing full-text implementation for the site's English and Chinese content.
