# DoorDash Round 1 Prep Kit

Self-contained interview prep for the DoorDash Data Scientist (Consumer Growth, Lead DS) Round 1 — 30-minute SQL CodePair + 30-minute marketplace case study.

## Contents

- **`index.html`** — landing page linking to both kits
- **`sql-prep.html`** — 30-min CodePair prep: concept refresher (windows, CTEs, date math, joins), 15 DoorDash-flavored problems with hidden solutions and pattern annotations, timed mock set, one-page cheat sheet
- **`case-prep.html`** — 30-min case study prep: logically-built 6-step framework with WHY annotations at each step, DoorDash domain primer (3-sided marketplace, MAU tree, DashPass economics, switchback experiments), 5 canonical cases worked end-to-end, day-of cheat sheet
- **`Doordash Prep Kit - Round 1.pdf`** — the official DoorDash prep PDF (source of truth on round structure)
- **`Consumer Growth Lead DS.pdf`** — the role JD

## Quick start

Open `index.html` in any browser. Each kit is a single self-contained HTML file — no build step, no dependencies, no internet needed once loaded. Works on iPad, phone, laptop. Dark/light toggle in the header; preference is remembered per device.

For iPad: open in Safari → Share → **Add to Home Screen** for a one-tap launcher.

## Pushing to git

From this folder:

```bash
git init
git add .
git commit -m "Initial DoorDash prep kit"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

To enable GitHub Pages so you can view the kits from any device by URL:

1. Push the repo to GitHub (private is fine).
2. Repo settings → Pages → Source: `main` branch, root.
3. Wait ~30 seconds; the site will be live at `https://<username>.github.io/<repo>/`.
4. The landing page (`index.html`) will be the default; the SQL and case kits link from there.

## Suggested study plan (8 days, 20 hours)

See `index.html` for the day-by-day breakdown. High level: SQL on weekends (4h blocks for drilling and timed mocks), case study on weekday evenings (1.5h reading + rehearsing aloud per case).

## Closed-book reminder

Per the official prep kit, the SQL CodePair is closed-book — no internet, no AI, no docs. Practice that way. The case round is over Zoom with the camera on; rehearse out loud, ideally with a recording you can review.
