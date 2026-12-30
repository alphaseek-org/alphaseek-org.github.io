# AlphaSeek

Industry analysis reports published at https://alphaseek.org.

The site uses [TeXt](https://github.com/kitian616/jekyll-TeXt-theme), pinned to
`v2.2.6` through Jekyll's `remote_theme` setting. The default light skin is selected
with `text_skin: default` in `_config.yml`.

## GitHub Pages

TeXt works with GitHub Pages through the supported `jekyll-remote-theme` plugin.
The required `_data/variables.yml` and `_data/locale.yml` files are copied from
the pinned release because remote themes do not import data files. Their
[MIT license](licenses/TeXt.txt) is included.
No custom build workflow is required for this theme. Configure Pages to deploy
from the repository's publishing branch and its root directory.

References: [GitHub theme setup](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll)
and [TeXt setup](https://kitian616.github.io/jekyll-TeXt-theme/docs/en/quick-start).

Report URLs, evidence pages, `/about`, `/search`, `/tags/`, `/categories/`,
`/atom.xml`, and `/feed.json` are retained. Tag and category archives use Liquid,
so they also work in GitHub Pages' safe mode and without JavaScript. Tag links
continue to use `/tags/#tag-name`.

Author profiles and visible author bylines are hidden. The small
`_includes/article-info.html` override keeps TeXt's date and tag styling while
retaining author attribution in structured metadata and feeds.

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
Page sidebars, including the report table of contents, are disabled so reports
and navigation pages share the same responsive 1200px maximum layout width.
TeXt's interactive enhancements
use its configured `unpkg` JavaScript source.
