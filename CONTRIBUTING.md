<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stuxapis.net/logo-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stuxapis.net/logo-dark.png"><img src="https://global.media.stuxapis.net/logo-dark.png" height="80" alt="StuxAPIs Logo"></picture>
</p>

# Contributing to StuxAPIs Services

StuxAPIs Services is a StuxAPIs project, part of the Stux.Group brand of businesses. The repository isn't open to public pull requests,
and per the [License](README.md#license) section it isn't licensed for redistribution or reuse.
This document exists for anyone with write access working on it consistently.

Questions: [hello@stuxapis.net](mailto:hello@stuxapis.net).

## Local setup

```
git clone https://github.com/StuxAPIs/Services.git
cd Services
./dev-server.sh
```

No install step: there's no `package.json`, no dependencies, nothing to build. `dev-server.js` is
a single dependency-free Node script; the only requirement is having Node itself installed. Pass
`--no-dev-mode` to test the site as it behaves in production (no dev banner).
Add `--lan` to open it from a phone or tablet on the same network: the server then listens on all interfaces instead of `127.0.0.1` only, and prints the addresses to open (usually the `192.168.x.x` one).

## Project conventions

- **Plain HTML/CSS/JS, no framework, no build step.** Every page is a real `.html` file: no
  templating engine, no client-side router. The layout follows
  [StuxieDev Projects](https://github.com/StuxieDev/Projects), recoloured in StuxAPIs purple
  (`#7a1fd6`, with a `#BF7FF9` highlight).
- The sitemap (`sitemap.xml`, `sitemap/index.html`, `robots.txt`) is generated: after adding or removing a page, edit the `PAGES` list in `scripts/build-sitemap.py` and run `python scripts/build-sitemap.py`, then commit the result. Add new root files to the copy step in `.github/workflows/pages.yml`.
- Every page's favicon tags and Discord link-preview embed are generated: after adding or editing a page (or the home page's service cards), run `python scripts/build-head.py` and commit the result; `python tests/head.py` checks them. Run `build-head.py` after `build-sitemap.py` too.
- Clean URLs use a folder-per-page layout (`legal/privacy/index.html` → `/legal/privacy/`).
- Shared styles live in `assets/css/style.css`; shared behaviour in `assets/js/main.js`. Copy the
  existing header/footer block when adding a page rather than introducing a templating system.
- `assets/js/dev-mode.js` is the production default (`DEV_MODE = false`), committed as-is.
  `dev-server.js` intercepts that one path locally and serves a generated version instead.
- **Icons are self-hosted** in `assets/img/services/`. A service with a logo of its own uses it, resized to
  128 × 128, from its `global.media.<domain>/icon.png` or its repo. Every other service gets its own badge-style
  icon (the StuxAPIs mark on a round avatar, with a badge in the corner saying what the service is), never the
  shared StuxAPIs icon: `python -I scripts/badge-icons.py stuxapis <StuxAPIs icon-light.png> assets/img/services`,
  with `icon-light.png` downloaded from `https://global.media.stuxapis.net/icon-light.png`. Add a glyph and file
  name there for a new one.
- **Give every card its full name**, in its heading and its icon's alt text ("StuxAPIs Status", not "Status";
  `alt="StuxAPIs Status icon"`). A name that is already distinctive (Kittens, GithubStats) stays as it is.
- **Only two things load from elsewhere**, both StuxAPIs' own: live status from
  `raw.githubusercontent.com/StuxAPIs/Status` and SeasonalOverlaysLibrary from
  `seasonaloverlayslibrary.stuxapis.net`. If you add another, update the Privacy Policy.

## Adding or retiring a service card

The services list has four sections, in this order: **Featured**, **APIs & libraries**,
**Templates** and **Discontinued**. A placeholder-page template goes under Templates with
`data-state="template"`, and an archived or replaced repository goes under Discontinued.

1. Add/update the entry in the README's services table
2. Add/update the matching `<article class="project-card">` block in `index.html`. For a service
   that belongs to another brand, add `<div class="owner">Brand</div>` above the name
3. **One badge per card**, above the description (`<span class="badge-status ...">` before
   `<p class="desc">`). Declare the state on the `<article>` with `data-state="discontinued"`,
   `"template"`, `"maintenance"` or `"soon"` and render the matching badge in the HTML (e.g.
   `<span class="badge-status soon"><i class="badge-ico" aria-hidden="true"></i>Coming soon</span>`;
   Maintenance uses the `maintenance` class and the same icon element). If several states are
   listed, the first that applies wins: Discontinued, Template, Maintenance, Coming soon
4. **Live status:** with no `data-state`, a card with `data-monitor="<slug>"` (`stuxapis:<slug>`, a slug monitored by
   `StuxAPIs/Status`; the bare form defaults to the `stuxapis` source) gets one live badge from `main.js`: Online, Degraded or Offline. Add
   `<span class="badge-status live" hidden></span>` above the description; don't hard-code a
   "Live" badge, because it can't be kept accurate. No monitor, or status unavailable: no badge
5. When a service is discontinued, move its card into "Discontinued", add the `discontinued`
   class and `data-state="discontinued"`, drop any dead Website link, and add a one-line `<p class="discontinued-note">` saying why
6. Update the hero's service count if it changed

### The hero eyebrow is a live status badge

The pill above the hero headline is `<a class="eyebrow" href="https://status.stuxapis.net" data-status-eyebrow="stuxapis:*">`, holding `<span class="eyebrow-label">StuxAPIs</span><span class="eyebrow-state" hidden></span>`. `data-status-eyebrow` takes `<source>:*` for the whole status page, or `<source>:<slug>` for one monitor. `main.js` fills it from the same `summary.json` request the cards use (no second fetch):

- It keeps the eyebrow's size, padding, font and pill shape, but takes a status badge's colours: green when up, amber when degraded or partial, red when down. It also gets a 7px dot, which pulses only when up, and never with `prefers-reduced-motion`.
- It shows only the state, with no brand name: All operational, Degraded, Partial outage or Major outage (for one monitor: Online, Degraded or Offline). The label is hidden once the state shows.
- If the status can't load, nothing changes: it stays the plain "StuxAPIs" eyebrow, still linking to the status page.

Keep both spans when editing the hero, and check dark mode, light mode and an outage state after changing its CSS.

## Seasonal overlays

`main.js` asks SeasonalOverlaysLibrary for today's preset from its calendar. It plays once per
browser session (a `sessionStorage` flag), never on its own for people with
`prefers-reduced-motion`, and the hero button (labelled with today's preset) replays it. If the
library can't load, the button stays hidden and nothing else changes.

## Legal pages

All six live under `legal/` (`privacy`, `terms`, `cookies`, `imprint`, `disclaimer`, `opt-out`),
each its own folder with an `index.html`, linked from the **Boring Legal Stuff** hub at
`legal/index.html`. Keep them in sync with what the site actually does.

## Branches and going live

- **`main` is what's live.** Nothing is pushed to it directly: it only changes when a pull request from `staging` is merged. Merging deploys the site to GitHub Pages.
- **`staging` is the last check before live.** It only changes when a pull request from `test` is merged.
- **Work happens on `test`**, or on a branch off `test` that's merged back into it. Releases are committed and tagged on `test`; `commit.sh` / `commit.bat` refuse to run on `staging` or `main`.
- **Going live:** push `test` with its tag (`git push origin test --tags`), open a pull request into staging (`gh pr create --base staging --head test`), check staging once it's merged, then open one from staging into main (`gh pr create --base main --head staging`). Both pull requests need CI to pass and are reviewed and merged by Leo.

## Versioning

This project uses [Date Versioning](https://datevers.ing). To release:

1. Add a `## vYY.MM.DD` entry at the top of `CHANGELOG.md`, with its sections in this order: Added, Changed, Fixed, Removed, Security, Deprecated.
2. Set `VERSION.md` to the same bare version (no `v`): today's **UTC** date as `YY.MM.DD`, or `YY.MM.DD-1`, `-2`… for later releases the same UTC day. Never a future date. Use UTC, not local time: just after midnight in the UK it is still the previous day in UTC.
3. Run `bash tests/version.sh`.
4. Run `./commit.sh` (or `commit.bat` on Windows). It checks the version, commits and tags `vYY.MM.DD`, and never pushes.

## Before committing

- Open changed pages via `./dev-server.sh` and click through: CI checks files and local links,
  but a live look is the only real check of how it renders
- Check both the dev-mode banner (default) and `--no-dev-mode` if you touched `dev-server.js` or
  `assets/js/dev-mode.js`
- Only link a repository if it is public: no "Repository" link on a card for a private or missing repo. Run `scripts/check-repo-links.sh` (needs `gh`) to list linked repos that are not public
