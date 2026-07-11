# Big-O Field Guide

Two interactive, self-contained study pages for learning **Big-O notation** from zero — built for people with little to no coding experience. No frameworks, no build step, no external dependencies: each page is a single HTML file that works offline and on any phone.

## The pages

| Page | What it teaches |
|---|---|
| [`index.html`](index.html) | Landing page — links to both guides |
| [`big-o-from-zero.html`](big-o-from-zero.html) | **Start here.** What Big-O is, the seven complexity classes, a live chart, how to calculate Big-O line by line, the three simplification rules, and a 10-question quiz |
| [`exponential-vs-logarithmic-v3.html`](exponential-vs-logarithmic-v3.html) | The companion deep-dive: exponential vs. logarithmic growth — the same rule read two ways — with interactive clocks, milestone tables, and what a logarithm actually *is* |

## Try it locally

No server needed — double-click either `.html` file, or from this folder:

```bash
open big-o-from-zero.html        # macOS: opens in your default browser
```

---

## Deploy to GitHub Pages (free hosting)

GitHub Pages turns this folder into a public website. One-time setup, ~5 minutes.

### 1. Create the repo on GitHub

On [github.com](https://github.com) → **New repository** → name it (e.g. `big-o-field-guide`) → **Public** → do **not** add a README/.gitignore/license (this folder already has them) → **Create repository** → copy the HTTPS URL.

### 2. Push this folder up

From inside this `Big-O/` folder:

```bash
git init                                  # make this folder a repo (creates .git)
git add .                                 # stage everything
git commit -m "Big-O interactive study guides"
git branch -M main                        # name the default branch main
git remote add origin https://github.com/YOUR-USERNAME/big-o-field-guide.git
git push -u origin main                   # first push; plain `git push` after this
```

> Swap `YOUR-USERNAME` for your GitHub username. The `-u` links your local `main` to GitHub's, so every later push is just `git push`.

### 3. Turn on Pages

On the repo page: **Settings → Pages** (left sidebar) → under **Build and deployment**:

- **Source:** Deploy from a branch
- **Branch:** `main` · folder `/ (root)` → **Save**

Wait ~1 minute (refresh the page). GitHub shows your live URL at the top:

```
https://YOUR-USERNAME.github.io/big-o-field-guide/
```

That URL serves `index.html`, which links to both guides. The pages are also directly addressable:

```
https://YOUR-USERNAME.github.io/big-o-field-guide/big-o-from-zero.html
https://YOUR-USERNAME.github.io/big-o-field-guide/exponential-vs-logarithmic-v3.html
```

### 4. Updating the site later

Edit the HTML → then:

```bash
git add .
git commit -m "describe the change"
git push
```

Pages redeploys automatically in about a minute. If you don't see the change, hard-refresh (see Troubleshooting).

---

## View it on your phone

The pages are fully responsive — sliders, quiz, and charts all work by touch.

### iPhone (Safari)

1. Open the Pages URL in Safari.
2. Optional, recommended: tap **Share** (square with ↑) → **Add to Home Screen** → **Add**. The guide now opens full-screen from an icon like an app.

### Android (Chrome)

1. Open the Pages URL in Chrome.
2. Optional: tap **⋮** (top-right) → **Add to Home screen** → **Add**. Same result — one tap from your home screen.

### Sharing it with classmates

- Text/AirDrop the URL, or
- Generate a free QR code (any QR generator) pointing at the URL — good for classrooms: people scan it off a projector.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Pages URL shows **404** | Pages not enabled yet, or still building | Settings → Pages: confirm branch `main` / root is saved; wait a minute and refresh |
| Changes pushed but site looks old | Browser cached the page | Hard refresh — desktop: `Cmd+Shift+R`; phone: close the tab and reopen, or clear site data |
| `fatal: not a git repository` | Ran git commands outside this folder | `cd` into the `Big-O` folder (the one with `.git`) first |
| `remote origin already exists` | `git remote add` run twice | `git remote -v` to inspect; `git remote remove origin` then re-add if the URL is wrong |
| Site works on desktop, layout odd on phone | Old cached CSS | Same hard-refresh; both pages are built mobile-first, so a stale cache is the usual culprit |

---

## Credits

Leans on Justin Abrahms' three-part Big-O series ([explained](https://justin.abrah.ms/blog/2013-07-23-big-o-notation-explained.html) · [how to calculate](https://justin.abrah.ms/blog/2013-10-14-how-to-calculate-big-o.html) · [formal definition](https://justin.abrah.ms/blog/2018-04-17-understanding-big-o-formal-definition.html)). Practice problems: [algo-big-o-i](https://github.com/Code-Platoon-Assignments/algo-big-o-i). Built during Code Platoon's Dakota cohort.
