# ruideyin.me

Source for the personal academic website of Ruide Yin, live at [ruideyin.me](https://ruideyin.me).

The site is built with [Jekyll](https://jekyllrb.com/) on the [al-folio](https://github.com/alshedivat/al-folio) starter (MIT License, see [`LICENSE`](LICENSE)) and deployed to GitHub Pages by [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) on every push to `main`.

## Where the content lives

| Content                    | File                                                           |
| -------------------------- | -------------------------------------------------------------- |
| About page                 | [`_pages/about.md`](_pages/about.md)                           |
| Publications               | [`_bibliography/papers.bib`](_bibliography/papers.bib)         |
| Projects                   | [`_projects/`](_projects/)                                     |
| CV page data               | [`_data/cv.yml`](_data/cv.yml) (RenderCV format)               |
| CV PDF                     | [`assets/pdf/Ruide_Yin_CV.pdf`](assets/pdf/Ruide_Yin_CV.pdf)   |
| Social links               | [`_data/socials.yml`](_data/socials.yml)                       |
| Site settings              | [`_config.yml`](_config.yml)                                   |

## Building locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000/
```

Layouts, includes and styles come from the pinned al-folio gems in the `Gemfile`; see [`docs/`](docs/) for the upstream al-folio documentation.
