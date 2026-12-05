# joshw66.github.io

Source for my personal website, **https://joshw66.github.io**, built with [Jekyll](https://jekyllrb.com/) and the
[al-folio](https://github.com/alshedivat/al-folio) theme (v1.x).

Every push to `main` builds the site with GitHub Actions (`.github/workflows/deploy.yml`) and publishes it to the `gh-pages` branch, which GitHub
Pages serves. Don't edit `gh-pages` by hand.

## Where things live

| What                    | File                                                                      |
| ----------------------- | ------------------------------------------------------------------------- |
| Name, site title, URL   | `_config.yml` (`first_name`, `last_name`, `description`, ...)             |
| Bio / home page         | `_pages/about.md`                                                         |
| Profile photo           | `assets/img/prof_pic.jpg`, then set `profile.image` in `_pages/about.md`  |
| CV (web page + PDF)     | `_data/cv.yml` ([RenderCV format](https://docs.rendercv.com/user_guide/)) |
| Blog posts              | `_posts/YYYY-MM-DD-title.md`                                              |
| Social links / icons    | `_data/socials.yml`                                                       |
| GitHub page             | `_data/repositories.yml` (`github_users`, `github_repos`)                 |
| Menu order / visibility | `nav` and `nav_order` in each file's front matter under `_pages/`         |

Pushing a change to `_data/cv.yml` also runs `.github/workflows/render-cv.yml`, which rebuilds the PDF in
`assets/rendercv/rendercv_output/` and commits it, so run `git pull` before your next push.

## Adding more sections

The template's demo pages (publications, projects, teaching, news, people, books) were removed to keep the site focused. To bring one back,
copy it from the [al-folio repository](https://github.com/alshedivat/al-folio/tree/main/_pages), along with its content folder
(e.g. `_projects/`), and set `nav: true`.

## Running locally

With Docker installed:

```bash
docker compose pull
docker compose up
```

Then open http://localhost:8080. See `docs/` for the full al-folio documentation (customization, FAQ, troubleshooting).
