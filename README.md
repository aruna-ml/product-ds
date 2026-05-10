# DoorDash Round 1 Prep Kit

Self-contained interview prep for the DoorDash Data Scientist (Consumer Growth, Lead DS) Round 1 — 30-minute SQL CodePair + 30-minute marketplace case study.

## Contents

- **`index.html`** — password-gated landing page linking to both kits
- **`sql-prep-em3ymgvt08.html`** — 30-min CodePair prep: concept refresher (windows, CTEs, date math, joins), 15 DoorDash-flavored problems with hidden solutions and pattern annotations, timed mock set, one-page cheat sheet
- **`case-prep-owshg5sef2.html`** — 30-min case study prep: logically-built 6-step framework with WHY annotations at each step, DoorDash domain primer (3-sided marketplace, MAU tree, DashPass economics, switchback experiments), 5 canonical cases worked end-to-end, day-of cheat sheet
- **`Doordash Prep Kit - Round 1.pdf`** — the official DoorDash prep PDF (source of truth on round structure)
- **`Consumer Growth Lead DS.pdf`** — the role JD

## Access (semi-private)

The landing page is gated by a static password (SHA-256 hashed in the JS). Once entered correctly, the unlock state is stored in localStorage on the device — you only enter it once per device. The two kit files have random 10-character suffixes so the URLs aren't guessable. Anyone who can View Source on `index.html` can extract the password hash and the kit URLs, so this is a casual barrier (suitable for sharing with mock-interview partners), not a real auth boundary. For real auth, use Cloudflare Pages + Cloudflare Access.

## Quick start

Open `index.html` in any browser. Enter the password on the lock screen. Once unlocked, the two kits are linked from the landing page. Each kit is a single self-contained HTML file — no build step, no dependencies, no internet needed once loaded. Works on iPad, phone, laptop. Dark/light toggle in the header; preference is remembered per device.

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
