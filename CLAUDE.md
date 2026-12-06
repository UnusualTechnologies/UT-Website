# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
hugo server          # Dev server at http://localhost:1313/ with live reload
hugo                 # Production build → public/
hugo --minify        # Production build with minification (used by CI)
```

No test runner, linter, or package manager. This is a pure Hugo static site with no Node/npm.

## Architecture

Hugo static site for [Unusual Technologies](https://unusualtechnologies.com/). No server-side code, no database.

**Content flows from three sources into HTML:**

1. `content/` — Markdown files with YAML front matter. Projects live in `content/projects/<slug>/index.md` (page bundles). Each project front matter drives the case study page and the projects grid card.
2. `data/*.yaml` — Shared structured data (team, clients, awards, testimonials, values, contact CTAs). Each file has a top-level `items` list. Templates access these via `hugo.Data.<filename>.items` (`.Site.Data` was removed in Hugo after 0.157).
3. `hugo.toml` — Site-wide settings: title, email, phone, social URLs, booking URLs, nav menus. Not editable through the CMS.

**Templates (`layouts/`):**
- `_default/baseof.html` — Shell: loads `css/style.css` and `js/main.js`, renders header/footer partials, defines the `main` block
- `index.html` — Homepage
- `projects/list.html` — Projects grid with JS tag filter (`js/projects-filter.js`)
- `projects/single.html` — Individual case study page
- `about/list.html`, `contact/list.html`, `concept-and-design/list.html` — Section pages
- `partials/` — `header.html`, `footer.html`, `hero-text.html`, `flip-box.html`

**CMS:** Sveltia CMS (`static/admin/`). Config in `static/admin/config.yml` defines the editable collections and maps them to content/data files. On the live site the CMS authenticates via GitHub and commits directly to `main`.

**Deployment:**
- **Production (Cloudflare Pages):** Builds automatically on every push to `main` using `hugo --minify` with output directory `public`. Serves from `https://unusualtechnologies.com/`.
- **Review site (Cloudflare Pages preview):** Every push to a non-`main` branch builds a preview. `dev` is always at `https://dev.unusualtechnologies.com` (also `https://dev.ut-hugo-site.pages.dev`). Both are kept out of search engines: Cloudflare marks `*.pages.dev` previews `noindex`, and a Cloudflare response-header rule adds `X-Robots-Tag: noindex, nofollow` on `dev.unusualtechnologies.com`. Cloudflare's Hugo version is pinned by the `HUGO_VERSION` env var (0.157.0).
- The old GitHub Pages staging site was switched off on 2026-11-27. Any build whose base URL isn't the live domain still gets a `noindex` meta tag.

**Branch workflow:** All work goes to the `dev` branch (feature branches merge into `dev`). `dev` is the review version of the site. Only a person pushes `dev` to `main`, which goes live. Never push or merge to `main` yourself. Note that Sveltia CMS still commits straight to `main`.

**GitHub repo:** `UnusualTechnologies/UT-Website`

## Project front matter fields

Key fields for `content/projects/*/index.md`:
- `type` — must always be `"projects"`
- `tags` — slug format: lowercase with hyphens (e.g. `science-and-research`)
- `prominence` — integer; higher = appears first on projects list; negative = pushed to end
- `featured_image` — path starting with `/images/projects/...`
- `overview_video_id` — YouTube video ID only (not full URL)
- `banner_image` — optional hero banner (different from featured_image)
- `try_it`, `overview_image`, `client`, `testimonial` — optional nested objects

## Design docs

The design is the source of truth in `docs/design/`: start at `docs/design/README.md`
(index + code-path map), then read only the pages you need.

- Before changing user/player-facing behaviour or values, use the `design-docs` skill.
- If a change contradicts a recorded decision (vision, Intent, Tried & rejected, or a
  stamped line), stop: show who made it and when, suggest talking to them, and only
  proceed when the person you're working with says so.
- At the end of a task that changed designed behaviour, update the relevant page(s)
  in place, or say "no design change" with a one-line reason.
- Keep pages short: vision ≤150 lines, system pages ≤250, index ≤60.
