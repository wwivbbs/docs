# WWIV BBS Documentation

Source for https://docs.wwivbbs.org, written in Markdown and built with
[MkDocs](https://www.mkdocs.org/) using the `readthedocs` theme.

## Branches and versions

| Branch    | What it is                                  | Published at                          |
|-----------|---------------------------------------------|---------------------------------------|
| `main`    | Docs for the version in development         | https://docs.wwivbbs.org/en/latest/   |
| `wwivNN`  | Docs for released version N.N (e.g. `wwiv59` = 5.9) | https://docs.wwivbbs.org/en/wwivNN/ |

The site root (https://docs.wwivbbs.org/) redirects to the **default
version**, which should always be the current GA release branch. Older
releases stay published and appear in the Read the Docs version menu.

Fixes that apply to the GA release go to its `wwivNN` branch. Fixes that
apply to both the release and `main` are merged into both.

## Previewing locally

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve        # http://127.0.0.1:8000, reloads as you edit
```

## How publishing works

Publishing is fully automatic: [Read the Docs](https://readthedocs.org/projects/wwivbbs/)
(project `wwivbbs`) rebuilds a version whenever its branch is pushed to
GitHub. There is no manual deploy step.

- The build is configured by `.readthedocs.yaml`. **Every branch Read the
  Docs builds must have this file**, and the build image, Python version,
  and `requirements.txt` live in it.
- `mkdocs.yml` controls navigation and the site title. New pages must be
  added to its `nav:` section.
- Build logs: https://readthedocs.org/projects/wwivbbs/builds/

## Release checklist

When a new release branch is cut in the `wwiv` source repo (say `wwiv510`,
making 5.10 GA and 5.11 the new development version):

1. Create the docs branch from `main`: `git switch -c wwiv510 main`
2. On `wwiv510`, set `site_name` in `mkdocs.yml` and the heading in
   `docs/index.md` to `5.10`, then push the branch.
3. On `main`, change both to `5.11 (development)`.
4. In the Read the Docs dashboard (Admin → Settings), set **Default
   version** to `wwiv510`. The new version is activated automatically by
   the automation rule for branches matching `^wwiv\d+$`; if not, activate
   it under Versions.
5. Check that https://docs.wwivbbs.org/ opens the new version.
