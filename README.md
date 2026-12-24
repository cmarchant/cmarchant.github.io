# cmarchant.github.io

Home, privacy policy and support pages for Chris Marchant's apps, published with GitHub Pages
at https://cmarchant.github.io.

- `_config.yml` holds the developer's name and the contact email for every page. A page can show its
  own address instead, with `email:` in its front matter (as `morse/` does).
- Each app has a folder: `index.md` (its home), `privacy.md` and `support.md`. Pages are found
  at `/<folder>/`, `/<folder>/privacy/` and `/<folder>/support/`.
- To add an app, copy `_app-template` to a new folder, fill in its front matter and text. It
  appears on the home page by itself (`app_home: true`).

Preview locally with `bundle exec jekyll serve`, or just push: GitHub builds it.
