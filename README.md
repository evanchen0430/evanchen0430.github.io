# evanchen0430.github.io

Personal academic website of Evan (Yi-Huan) Chen, PhD student in Computer Engineering at Purdue University.
Live at **https://evanchen0430.github.io**.

Built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll template (MIT license) and deployed by
GitHub Actions (`.github/workflows/deploy.yml`) to the `gh-pages` branch.

## Where to edit

| What | File |
| --- | --- |
| Bio, photo | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| News items | `_news/*.md` |
| Publications | `_bibliography/papers.bib` |
| Projects | `_projects/*.md` (figures in `assets/img/projects/`) |
| CV (PDF opened by the "CV" menu item) | `assets/pdf/Evan_Chen_CV.pdf` |
| Social links | `_data/socials.yml` |
| Repositories page | `_data/repositories.yml` |
| Site-wide settings | `_config.yml` |

## Local preview

```bash
/opt/homebrew/opt/ruby@3.3/bin/bundle exec jekyll serve   # http://localhost:4000, Ctrl+C to stop
```

Gems are installed in `~/.local/share/website-gems` (set in the git-ignored `.bundle/config`).
The full name is bold thanks to local copies of two template files: `_layouts/about.liquid` (home-page heading) and `_includes/header.liquid` (top-left name).

## Publish a change

```bash
git add .
git commit -m "describe the change"
git push
```

GitHub Actions rebuilds the site and it is live a few minutes later.

Template documentation lives in [`docs/`](docs/).
