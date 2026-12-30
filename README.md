# Shadow Portfolio — Rohan Raj “The Shadow”

Personal portfolio for **rohanraj20102010-coder**, published as a live GitHub Pages site:
https://rohanraj20102010-coder.github.io/shadow-portfolio/

## What's inside
- Hero with typing roles, animated counters, dark/light theme
- About + animated skill bars
- Filterable, searchable project gallery (data-driven, editable)
- Journey timeline, contact form with a demo message inbox
- Admin dashboard (demo, front-end only): add/edit/delete projects, read/delete
  messages, export projects JSON, reset to defaults — persisted in `localStorage`
- Ambient canvas background, scroll reveals, `prefers-reduced-motion` support,
  skip-link and a mobile menu for accessibility/responsiveness

## Caveats
- The admin login is a **front-end demo** (`shadow123`). It is not real security:
  anyone can view the page source. Use a real backend (e.g. Flask + database +
  server-side auth) before storing anything sensitive.
- Contact messages are stored only in the visitor's own browser `localStorage`.
  A production version needs a backend/email service to actually receive them.
- Admin edits are local to each browser. To publish edited projects for everyone,
  use “Export projects JSON”, paste the data into `DEFAULT_PROJECTS` in
  `index.html`, and re-run `publish-to-github.ps1`.

## Originality
This is an original, single-file implementation written for this portfolio.
No code, text, or assets were copied from any other portfolio (including
Barath Raj's proprietary `Barath-Portfolio`); only generic portfolio
conventions (hero / skills / projects / contact) are used.

## Publish / update
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
$env:PATH = "C:\Program Files\GitHub CLI;$env:PATH"
& "C:\Users\user\shadow-portfolio\publish-to-github.ps1"
```
Requires the GitHub CLI (`gh`) signed in as `rohanraj20102010-coder`.
