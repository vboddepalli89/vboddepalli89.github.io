# vboddepalli89.github.io

Source for the personal academic website of Venkata Naresh Boddepalli, plant breeder in the Department of Agronomy, Iowa State University: <https://vboddepalli89.github.io>.

The site is built with Jekyll using the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT License) and deployed with GitHub Actions.

## Where content lives

| Content | File |
| --- | --- |
| About page | `_pages/about.md` |
| Publications | `_bibliography/papers.bib` |
| News items | `_news/` |
| CV page | `assets/json/resume.json` and `assets/pdf/Naresh_CV.pdf` |
| Code repositories shown on the site | `_data/repositories.yml` |

## Local preview

```bash
docker compose pull && docker compose up
# then open http://localhost:8080
```

See `INSTALL.md` for other setup options from the theme.
