# George Tsebelis — Interactive Spatial Voting Simulations

This repository hosts the browser-based interactive simulations linked from George Tsebelis's website (`https://sites.lsa.umich.edu/tsebelis/`). They run entirely in the visitor's browser with no backend server, database, or paid hosting required.

## Live Site

- **Hub:** `https://tsebelis-simulations.github.io/`
- **The Core, Winset, and Yolk of an Institution:** `https://tsebelis-simulations.github.io/core-and-winset.html`
- **1D Preference Shift Simulator:** `https://tsebelis-simulations.github.io/preference-shift.html`
- **The Yolk:** `https://tsebelis-simulations.github.io/yolk.html`

## Files

- `index.html` — Landing page with plain-English summaries, preview images, and links to all three simulations.
- `core-and-winset.html` — Collective veto players, voting rules, core, winset, yolk, and book-figure presets.
- `preference-shift.html` — One-dimensional preference shift simulator (*Changing the Rules*, Ch. 2).
- `yolk.html` — Interactive yolk and median-lines demo (Ferejohn, McKelvey & Packel 1984).
- `assets/` — Preview screenshots used on the hub page and on WordPress.
- `.nojekyll` — Tells GitHub Pages to serve these static files directly without processing them through Jekyll.

## Shareable Configuration Links

Every simulation supports sharing a specific setup directly in the URL hash (`#...`) with no backend required: click **Copy shareable link** / **Copy link** (or copy the address bar after making changes). In `core-and-winset.html`, built-in book figures also have short links such as `#preset=figure-2-5` and `#preset=vp-fig-1-2`.

## How Deployment Works

GitHub Pages automatically publishes whatever is on the `main` branch (root folder `/`). To update a simulation, replace the file on `main` and push—changes typically go live within a minute.

## Handing Off Ownership Later

This site lives inside the dedicated `tsebelis-simulations` GitHub Organization rather than a personal account, so ownership can transfer smoothly whenever an RA rotates off:

1. Have George Tsebelis (or the incoming RA) create or sign in to a free GitHub account.
2. Go to **Organization Settings → People → Invite member** and invite them with the **Owner** role.
3. Once they accept, the outgoing RA can remove themselves (or step down to Member/remove access) without changing any URLs or breaking any links on `sites.lsa.umich.edu/tsebelis/`.
