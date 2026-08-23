# AGENTS.md

Guidance for coding agents working on `albertopizarro.dev`.

## Project Scope

This repository is the public source for the static personal site
`albertopizarro.dev`, published through GitHub Pages.

The site is intentionally simple: plain static files in the repository root.
There is no build step, package manager, framework, or runtime server required
for normal edits.

## Repository Layout

- `index.html`: main page content.
- `styles.css`: site styling.
- `script.js`: small client-side behavior.
- `CNAME`: GitHub Pages custom domain.
- `README.md`: short project description.

## Working Rules

- Keep the repository public-safe. Do not add private operational details,
  credentials, personal account data, local hostnames, or private paths.
- Preserve the static GitHub Pages model unless a change explicitly requires a
  build system.
- Prefer small HTML/CSS/JavaScript edits over adding dependencies.
- Keep the custom domain in `CNAME` intact unless the user explicitly asks to
  change the publication domain.
- If changing visible content, verify the page locally by opening `index.html`
  or serving the directory with a simple static server.

## Validation

For content-only changes, inspect the rendered page in a browser.

For structural HTML/CSS/JavaScript changes, also check that:

- links still point to the intended public destinations;
- the layout remains readable on mobile and desktop widths;
- no private local information is exposed.
