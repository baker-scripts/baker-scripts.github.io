# baker-scripts.github.io

[![Deploy Site](https://github.com/baker-scripts/baker-scripts.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/baker-scripts/baker-scripts.github.io/actions/workflows/deploy.yml)

Source for <https://baker-scripts.github.io>, the landing site for the [baker-scripts](https://github.com/baker-scripts) organization. It is an [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) site. Each project page is a copy of that repo's README, fetched on every build.

## Quick start

```bash
pip install mkdocs-material
mkdocs serve    # http://127.0.0.1:8000
```

`mkdocs build` writes `site/`, which is gitignored.

## Configuration

| File | Purpose |
| --- | --- |
| `mkdocs.yml` | Site name, URL, theme (Material, slate, deep purple and amber), extensions, and nav |
| `docs/index.md` | Home page: hero, project cards, live-app cards |
| `docs/projects/*.md` | Placeholder copies of the project READMEs for local builds. The deploy workflow overwrites them at build time and does not commit the result; do not edit by hand. |
| `docs/stylesheets/extra.css`, `docs/assets/` | Styling and images |
| `scripts/fix-readme-links.sh` | Rewrites mirrored README links that break on this site and adds a "View on GitHub" button |
| `renovate.json`, `.coderabbit.yaml` | Dependency updates and review config |

## Deploy

`.github/workflows/deploy.yml` runs on push to `main`, `workflow_dispatch`, and a weekly cron (Monday 06:00 UTC). It has two jobs:

1. `build` fetches the README of `StarrScripts`, `Scripts`, `autodns`, `docker-compose-debugger`, `docs-templates`, `pmm-config`, `qui_workflows`, and `RedditModLog` through `gh api`, runs `scripts/fix-readme-links.sh`, builds the site, and uploads the Pages artifact.
2. `deploy` publishes it to GitHub Pages.

## Add a project

1. Add the repo name to the `for repo in ...` list in the `build` job.
2. Add a nav entry to `mkdocs.yml` and a card to `docs/index.md`.
3. Run the workflow with `workflow_dispatch`.

## Development

Run `pre-commit install` once per clone to install the commit and push hooks.

- Commit hooks build the docs with mkdocs, matching CI.
- Run everything with `pre-commit run --all-files --hook-stage pre-push`.
