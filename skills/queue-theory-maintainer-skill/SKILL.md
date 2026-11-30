---
name: queue-theory-maintainer-skill
description: Maintain the queue-theory repository - edit the English guide in README.md, mirror it to locales/en-001, translate or add a locale, run the make targets (content, audit, check, build, verify, a11y, publish), and publish the queue-theory.github.io SvelteKit site subtree. Use when changing this repo's guide, notation, locales, or website, or reviewing a contributor PR. Not for applying queueing theory to a real system - see queue-theory-skill.
---

# queue-theory maintainer skill

A one-document guide plus translations and an embedded SvelteKit site. It is
spec-driven and has a `Makefile` for every routine task.

## Canonical guidance

- `AGENTS.md` (short rules) and `spec/README.md` (single source of truth): `spec/repository.md` (layout, delivery), `spec/locales.md`, `spec/website.md`. If anything disagrees with the spec, fix it to match.
- `Makefile` - the task runner; `CONTRIBUTING.md` does not exist here.
- `CITATION.cff`, `CODE_OF_CONDUCT.md`, `LICENSE.md`/`LICENSES/`, `cspell.json`.
- `queue-theory.github.io/.github/workflows/deploy.yml` builds and deploys Pages after the subtree publish. The root repo has no `.github/` of its own.

## Layout

```
README.md                  canonical English guide; its Tracking section holds Version/Updated
locales/<code>/            index.md (README.md symlink, .locale-peer-id, sitemap.xml generated); en-001 mirrors README.md
static/images/             SVG diagrams, copied into the site by make content
spec/                      README, repository, locales, website
queue-theory.github.io/    SvelteKit static site (own AGENTS.md)
Makefile                   tasks
```

## Rules

- Edit English **only** in `README.md`; `make content` copies it to `locales/en-001/index.md`. `make audit` fails if they differ.
- Translate from `locales/en-001/index.md`, one locale at a time (`spec/locales.md`). Every locale directory needs `index.md`, `sitemap.xml`, a `README.md` symlink to `index.md`, and `.locale-peer-id` equal to the Makefile's `PEER_ID` (never hand-edit).
- Never hand-edit generated site files: `src/content/`, `src/lib/locale-pages.json`, `static/images/`, `static/search/`, `static/sitemap.xml`, `static/llms.*` (all under `queue-theory.github.io/`).
- Keep product names, code, formulas, symbols, and URLs untranslated.
- Notation changes must be reflected in the SVGs under `static/images/` and in the notation table, definitions, and examples that use them.

## Commands (repo root)

```sh
make install     # pnpm install in the site
make content     # mirror README to en-001, copy images, regenerate site content
make audit       # locale checks (symlinks, peer id, sitemap, mirror identical)
make test        # site unit tests
make check       # audit + test + svelte-check
make build       # site build
make verify      # check built pages
make a11y        # axe-core via Chrome (PW_CHANNEL=chrome)
make all         # content check build verify
make publish     # git subtree push of queue-theory.github.io to the site repo
make dev         # dev server
```

## Delivery (spec/repository.md)

1. `make content check build verify` (plus `make a11y` for layout/style changes); `git status` in the site shows no stale generated files.
2. Commit with SSH signing, present-tense imperative title, `Co-Authored-By:` trailer for Claude-assisted work; stage by path.
3. `git push origin main` (`origin` pushes to GitHub and codefloe).
4. `make publish` if anything under `queue-theory.github.io/` changed. Do not claim the site redeployed unless checked.
5. Never force-push or rewrite history unless asked.

## Versioning

No package release; the README's `Tracking` section carries `Version` and `Updated` (semver-style). Bump them on material changes to the guide.

## Pitfalls

- Editing `locales/en-001/index.md` directly: it is overwritten by the next `make content`.
- Forgetting `make content` after a README edit leaves the site and audit stale.
- The working tree may contain other sessions' work; stage by path, never stash/reset.
- Formulas in the README (rho, Kingman, Erlang C) are approximations stated with M/M/1, G/G/1, M/M/c assumptions; keep those assumptions explicit when editing.
