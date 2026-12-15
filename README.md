# ruideyin.me

Source for the personal academic website of Ruide Yin, live at [ruideyin.me](https://ruideyin.me).

The site is built with [Jekyll](https://jekyllrb.com/) on the [al-folio](https://github.com/alshedivat/al-folio) starter (MIT License, see [`LICENSE`](LICENSE)) and deployed to GitHub Pages by [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) on every push to `main`.

## Where the content lives

| Content                    | File                                                           |
| -------------------------- | -------------------------------------------------------------- |
| About page                 | [`_pages/about.md`](_pages/about.md)                           |
| Publications               | [`_bibliography/papers.bib`](_bibliography/papers.bib)         |
| Projects                   | [`_projects/`](_projects/)                                     |
| CV page (embeds the PDF)   | [`_pages/cv.md`](_pages/cv.md)                                 |
| CV PDF                     | [`assets/pdf/Ruide_Yin_CV.pdf`](assets/pdf/Ruide_Yin_CV.pdf)   |
| Profile photo              | [`assets/img/prof_pic.jpg`](assets/img/prof_pic.jpg)           |
| Social links               | [`_data/socials.yml`](_data/socials.yml)                       |
| Site settings              | [`_config.yml`](_config.yml)                                   |
| Site-specific CSS          | [`_sass/_custom.scss`](_sass/_custom.scss)                     |

## Building locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000/
```

Layouts, includes and styles come from the pinned al-folio gems in the `Gemfile`; see [`docs/`](docs/) for the upstream al-folio documentation.

One gem file is overridden locally: [`assets/css/main.scss`](assets/css/main.scss) is the `al_folio_core` 1.0.15 file plus a final `@use "custom";` that loads `_sass/_custom.scss`. The override is recorded in [`.al-folio-overrides.yml`](.al-folio-overrides.yml); after bumping `al_folio_core`, run `bundle exec al-folio upgrade overrides audit` and re-apply the one-line addition if the upstream file changed.

[`_includes/hook/bib.liquid`](_includes/hook/bib.liquid) is not an override: `al_folio_core`'s publication layout includes it when present. It drops the year from every entry's periodical line (so a preprint shows just its italic venue), since the page already groups entries by year.
