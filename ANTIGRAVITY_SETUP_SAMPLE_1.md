# Calbar. — Antigravity Automated Setup & Build Guide (Sample 1)

> **Instructions for Antigravity:**
> The user sharing this file with you is **non-technical**. Do **NOT** ask them to run terminal commands, edit code, or configure tools manually. You will handle all setup, installations, cloning, file edits, local previewing, and git operations yourself, asking only for one-click approvals (e.g., network access or browser sign-in) when the environment requires it. Keep all explanations to the user plain, visual, and jargon-free.

---

## Project Goal

Set up and continue building the **Calbar.** website redesign starting from **Sample 1 (`sample-1-cartelle.html`)**, using the public repository:

- **GitHub Repository:** `https://github.com/Fedo-dsgn/calbar-redesign`
- **Current Live Reference:** `https://calbar-redesign.vercel.app/sample-1-cartelle.html`
- **Original Live Site (for factual reference):** `https://calbar-officiel.netlify.app/`

---

## Phase 1 — Check & Install Prerequisites (Automated)

Run quick environment checks silently and install anything missing before proceeding:

1. **Git** (`git --version`)
   - **macOS:** If missing, check Homebrew (`brew --version`) and run `brew install git` (or prompt the user once to approve Apple's Xcode Command Line Tools dialog via `xcode-select --install`).
   - **Windows:** If missing, run `winget install --id Git.Git -e --source winget`.
2. **Local Preview Server Runtime** (`python3 --version` or `node --version`)
   - Python 3 (`python3 -m http.server 8123`) is preferred because it requires zero packages.
   - If neither `python3` nor `node` is installed, install Python 3 (`brew install python` on macOS / `winget install Python.Python.3.12` on Windows) or Node.js LTS (`brew install node` / `winget install OpenJS.NodeJS.LTS`).
3. **Impeccable Design Tooling (Recommended for UI & Motion Polish)**
   - If `node`/`npx` is available and Impeccable is not yet installed, run:
     ```sh
     npx --yes impeccable install --providers=antigravity --global --yes
     ```
4. **GitHub CLI (`gh`) — Only needed when ready to save/push changes back to GitHub**
   - Check `gh --version` (also check `~/.local/bin/gh` on macOS).
   - If missing when it's time to push: `brew install gh` (macOS) or `winget install --id GitHub.cli -e` (Windows).

---

## Phase 2 — Clone the Project & Configure Workspace

1. Clone the public repository into a clean folder inside the user's projects/workspace directory (for example `calbar-redesign` inside the current workspace or `~/Documents/calbar-redesign` / default scratch directory):
   ```sh
   git clone https://github.com/Fedo-dsgn/calbar-redesign.git
   ```
   *(If sandbox blocks network access, retry outside the sandbox and let the user know they just need to click Allow once.)*
2. If the user does not have that cloned `calbar-redesign` folder set as their active workspace yet, clearly ask them to open/set it as their active workspace folder.

---

## Phase 3 — Promote Sample 1 (`sample-1-cartelle.html`) & Launch Preview

Since the team has chosen **Sample 1** as the production direction:

1. **Preserve the comparison hub without losing anything:**
   - Copy `index.html` to `samples-hub.html` (if `samples-hub.html` does not already exist).
2. **Make Sample 1 the homepage (`index.html`):**
   - Copy `sample-1-cartelle.html` to `index.html`.
   - Inside the new `index.html`, update the `"4 Samples"` header/footer link (if kept) to point to `samples-hub.html`, or remove it cleanly if the user wants a pure standalone storefront.
3. **Start a background local preview server:**
   ```sh
   python3 -m http.server 8123
   ```
   *(Or `npx --yes serve -l 8123 .` if Python is unavailable.)*
4. **Open `http://localhost:8123/` in the built-in browser** (or show the user the live preview) and confirm zero console errors and all images load cleanly.
5. **Summarize in plain language** that Calbar Sample 1 is now live locally for them to look at, and ask what they would like to customize first (text, photos, product availability, order flow, etc.).

---

## Phase 4 — Design System & Codebase Reference (Do Not Break These)

### Brand Identity & Design Tokens (Sample 1 — Architectural Luxury Grid)
- **Brand:** `Calbar.` — Caleçons upcyclés en éditions limitées (`29 €` le caleçon, coton peigné longues fibres issu de l'agriculture biologique, chutes d'une maison de literie de luxe, imprimé et confectionné en France).
- **Instagram Ordering Handle:** `@calbar.officiel` (`https://www.instagram.com/calbar.officiel/`)
- **Color Palette (keep consistent across all edits):**
  - Background (`--bg`): `#F3ECE6` (warm cream)
  - Card Surface (`--surface`): `#FFFFFF`
  - Soft Band Surface (`--surface-soft`): `#FAF6F2`
  - Sand / Image Frame (`--sand`): `#D9C8BB`
  - Primary Brand Accent (`--burgundy`): `#8E3030`
  - Deep Footer / Contrast (`--burgundy-deep`): `#241615`
  - Body Text (`--text`): `#4A2A2A`
  - Muted Text (`--text-muted`): `#7C5B58`
  - Hairline Borders (`--border`): `#DFCFC3`
- **Typography:**
  - Headings, UI, Logo, Buttons: `'Poppins', system-ui, sans-serif` (tight `-0.03em` display tracking)
  - Editorial Notes & Descriptions: `'Libre Baskerville', Georgia, serif`
- **Geometry & Motion Language (Sample 1):**
  - Sharp `0px` square geometry throughout (no rounded corners on cards, buttons, inputs, or modals).
  - Tight `8px` image grids (`grid-3`, `grid-4`) and `40px` desktop gutters.
  - Hero carousel uses horizontal `clip-path` curtain wipes with progress-bar dots (pauses on hover).
  - Product cards use a dual-image crossfade on hover (`@media (hover: hover) and (pointer: fine)` gated).
  - Search modal (`⌘K` / magnifying glass) scales `0.96 → 1` with zero item stagger; product detail drawer slides symmetrically from the right (`cubic-bezier(0.32, 0.72, 0, 1)`).
  - Always preserve `@media (prefers-reduced-motion: reduce)` fallbacks.

### File Map
- `index.html` — Main site (Sample 1 once promoted)
- `data/catalog.js` — Single source of truth (`window.CALBAR_DATA`):
  - `brand`: tagline, subtitle, price (`"29 €"`), fabric provenance, 3 concept pillars, Christmas gift section, Instagram link
  - `drops`: `4e`, `3e`, `2e`, `1er`
  - `models`: All 26 models (`id`, `name`, `drop`, `dropLabel`, `epuise`, `note`, `photos: [{ src, pos, scale }]`)
- `assets/` — 47 local JPEG images (`img_00.jpg`–`img_45.jpg` for boxers, `img_49.jpg` for Christmas kraft bags)
- `sample-2-sudiv.html`, `sample-3-lunera.html`, `sample-4-tidelabel-runway.html` — Alternative design concepts kept for reference

---

## Phase 5 — How to Work With This User

- **Update products easily:** When the user asks to mark a boxer sold out (`Épuisé`), change a name/note, or add a new model/photo, edit `data/catalog.js` (and save new photos in `assets/`).
- **Always verify visually:** After every visual or interactive edit, check the updated page in the browser on both desktop (`1440×900`) and mobile (`390×844`) with zero JS console errors and zero broken images before telling the user it's ready.
- **No jargon:** Explain what changed visually (e.g., *"I updated the hero text and marked Le Basil as Épuisé"*) instead of discussing CSS/DOM internals.

---

## Phase 6 — Saving & Publishing Changes Back to GitHub / Vercel

When the user says they want to save, share, or publish their changes:

1. Check `git status` and commit all changes with a clear message:
   ```sh
   git add -A
   git commit -m "Update Calbar Sample 1 site"
   ```
2. Check GitHub authentication (`gh auth status`). If not signed in, guide the user through the browser login:
   ```sh
   gh auth login --web
   ```
3. Push changes cleanly:
   - **If the user has collaborator write access to `Fedo-dsgn/calbar-redesign`:**
     Create a branch and open a Pull Request (or push to `main` if requested):
     ```sh
     git checkout -b sample-1-updates
     git push -u origin sample-1-updates
     gh pr create --fill
     ```
   - **If the user does NOT have write access to `Fedo-dsgn/calbar-redesign`:**
     Fork the repo under their own GitHub account and open a Pull Request back to `Fedo-dsgn/calbar-redesign`:
     ```sh
     gh repo fork Fedo-dsgn/calbar-redesign --remote=true --remote-name=fork
     git checkout -b sample-1-updates
     git push -u fork sample-1-updates
     gh pr create --repo Fedo-dsgn/calbar-redesign --fill
     ```
4. **Optional live preview on their own Vercel account** (if they want their own preview link before merging):
   - Install Vercel CLI if needed (`npm i -g vercel`), sign in (`vercel login`), and run `vercel --prod`.
