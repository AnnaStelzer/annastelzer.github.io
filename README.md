# annastelzer.github.io

Personal academic website for **Anna Stelzer**, built with Jekyll on top of [al-folio](https://github.com/alshedivat/al-folio) using a single-page editorial layout (self-hosted fonts, tri-state light/dark/system theme toggle, sticky table of contents, timeline CV rail, and BibTeX-driven research section).

## Where to edit content

- **Bio & Hero**: [`_pages/about.md`](_pages/about.md) (eyebrow subtitle, headline, intro paragraphs, and portrait image filename).
- **Profile photo**: drop your portrait into `assets/img/` (e.g. `assets/img/prof_pic.jpg`) and set `profile.image: prof_pic.jpg` in `_pages/about.md`. Optionally set `profile.image_dark` for dark mode.
- **CV, Education, Teaching, Activities & section order**: [`_data/cv.yml`](_data/cv.yml).
- **Publications & working papers**: [`_bibliography/papers.bib`](_bibliography/papers.bib).
  - `@unpublished` entries appear under **Working papers**; `@article` entries appear under **Published papers** (with expandable search/filter and automatic reverse numbering).
  - Supported pill fields per entry: `arxiv` (arXiv ID), `html` (DOI or URL), `pdf` (URL or filename in `assets/pdf/`), `code` (repository URL), and `bibtex_show = {true}` (collapsible BibTeX + copy button).
- **Social & academic links**: [`_data/socials.yml`](_data/socials.yml) (email, Google Scholar, ORCID, RePEc, GitHub, LinkedIn).
- **Site metadata**: [`_config.yml`](_config.yml).
- **Legal notice**: [`_pages/legal.md`](_pages/legal.md).

## Deployment

Pushing to `main` triggers the GitHub Actions workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds the Jekyll site, runs PurgeCSS, and publishes `_site/` to the `gh-pages` branch.
