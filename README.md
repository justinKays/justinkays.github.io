# justinkays.github.io

Personal homepage hosted on GitHub Pages at <https://justinkays.github.io>.

## Template Credit

This site is built with [Jekyll](https://jekyllrb.com/) using the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme via the [Chirpy Starter](https://github.com/cotes2020/chirpy-starter) template.

## Editing the Site

- `index.md` — Main homepage sections (About, Education, Projects, Contact)
- `_config.yml` — Site title, tagline, description, and profile metadata
- `_data/contact.yml` — Sidebar contact links
- `_posts/` — Blog posts (displayed in the `Posts` tab via `_tabs/posts.md`)

## Running Locally

Install dependencies (requires Ruby and Bundler):

```bash
bundle install
```

Start the local development server:

```bash
bash tools/run.sh
# or: bundle exec jekyll serve -l
```

Build and validate HTML/links locally:

```bash
bash tools/test.sh
```

## License

This repository is licensed under the [MIT License](LICENSE).
