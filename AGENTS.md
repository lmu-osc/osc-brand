# AGENTS.md: osc-brand

Instructions for AI coding agents (and a quick orientation for people) working on the
LMU Open Science Center's Quarto branding extension. Human documentation: `README.md`.

## What this is

A Quarto extension with a `brand.yml` and three formats: `osc-brand-html`,
`osc-brand-revealjs`, `osc-brand-pptx`.

- `_extensions/osc-brand/`: the extension. `brand.yml` (colors, fonts, logos),
  `brand-shared.scss`, `html/`, `revealjs/`, `powerpoint/` (PPTX reference template),
  `assets/` (logos, favicon).
- `index.qmd`, `revealjs-example.qmd`, `template.qmd`: demo pages, published to GitHub
  Pages by `.github/workflows/publish.yaml` on every push to `main`.

## Who uses it, and how changes travel

- **Tutorials**: `lmu-osc/tutorial-template` embeds this extension and refreshes it monthly
  (`update-branding.yml`); about 20 tutorials then pull the template extension monthly
  (`update-extension.yml`). A change here reaches them within about two months, without
  anyone reviewing it in each tutorial.
- **Slide decks** (`slides-*` repositories): installed directly as
  `_extensions/lmu-osc/osc-brand/`, updated by hand (`quarto update lmu-osc/osc-brand`).
  Their copies can lag behind this repository.

So every change is a change to many published sites. Keep it backward compatible: don't
rename or remove formats, SCSS variables, CSS classes, logo names or brand keys that
consumers may use. If a breaking change is unavoidable, list the affected repositories
and plan their update with a maintainer.

## Checking a change

- Render all three demos: `quarto render` (HTML and RevealJS) and check the PPTX output if
  `powerpoint/` or the PPTX format changed.
- Then test the changed extension in one tutorial and one slide deck (copy it into their
  `_extensions/`) and compare before/after. Report what you checked.
- Brand decisions (colors, logos, fonts, the PowerPoint template) need a maintainer's
  approval; propose them, don't just make them.

## Conventions

- Branch names: `<issue-number>-<kebab-title>` when there is an issue; small changes
  without one use `fix/…`, `feature/…`, `docs/…` or `refactor/…`. Significant changes
  start with an issue. Pull request with at
  least one review; never commit directly to `main`.
- Releases are archived on Zenodo (DOI badge in `README.md`); don't create releases or
  change versions without a maintainer.

## Rules for AI agents

- Don't push, open, merge or close PRs or issues, or change repository settings, without
  explicit approval from a maintainer. Show the diff before every commit.
- Ask before anything that needs network access (`quarto add`/`update`, fetching).
