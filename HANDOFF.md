# Calbar. — Developer & Design Handoff

This repository contains four interactive redesign concepts for **Calbar.** (`https://calbar-officiel.netlify.app/`), preserving the brand's French copy, color palette, typography, 26 boxer-short models, 4 drops, and product photography.

- **GitHub:** https://github.com/Fedo-dsgn/calbar-redesign
- **Live Vercel Preview:** https://calbar-redesign.vercel.app

---

## Local Development

No build step or package manager is required. Serve the root folder with any static server:

```sh
git clone https://github.com/Fedo-dsgn/calbar-redesign.git
cd calbar-redesign
python3 -m http.server 8123
```

Open `http://localhost:8123/index.html`.

---

## Project Structure

- `index.html` — Comparison hub linking all 4 redesign samples.
- `sample-1-cartelle.html` — **Architectural Grid (`0px`)**: curtain-wipe hero carousel, dual-image hover swap, `⌘K` live search modal, right-side detail drawer.
- `sample-2-sudiv.html` — **Dark Burgundy 3D Garment Rack**: `100dvh` dark showroom (`#241615`), 3D parting hangers on a chrome rail, directional lightbox (`←` / `→` / `Échap`), bottom marquee ticker.
- `sample-3-lunera.html` — **Numbered Editorial Lookbook (`01`–`05`)**: asymmetric hero with 3-thumbnail switcher, inline expandable `Commande express` card drawers, stateful `Favori` toggles, selection bag drawer.
- `sample-4-tidelabel-runway.html` — **Diagonal Perspective Runway & Color Stack**: interactive diagonal runway queue, sliding filter pill indicator, expandable drop product grids (`#dropProductsPanel`), floating product detail drawer (`#lookDrawer`), 4 sticky color-blocked concept bands, FAQ accordion.
- `data/catalog.js` — Single source of truth (`window.CALBAR_DATA`) containing brand copy, 4 drop definitions, and all 26 models with `epuise` flags and photo arrays.
- `assets/` — `47` JPEG images (`img_00.jpg`–`img_45.jpg` for models, `img_49.jpg` for the Christmas kraft gift bags).

---

## Brand & Design Tokens

### Light Palette
- Background (`--bg`): `#F3ECE6`
- Sand / Taupe (`--sand` / `--bg2`): `#D9C8BB`
- Primary Accent (`--burgundy` / `--ink`): `#8E3030`
- Body Ink (`--text`): `#4A2A2A`
- Card Surface: `#FFFFFF` / `#FAF6F2`

### Dark Palette (used in Sample 2 & footers)
- Deep Espresso (`--bg`): `#241615`
- Mahogany Surface: `#3A2523`
- Blush Terracotta Accent: `#E7A9A0`
- Cream Ink: `#F3ECE6`

### Typography
- Headings & UI: `'Poppins', sans-serif`
- Editorial Body & Notes: `'Libre Baskerville', serif`

---

## Recommended Next Steps to Ship

1. **Choose the final direction:** Promote the chosen `sample-*.html` file to `index.html` and archive or delete the remaining sample files.
2. **Data & inventory updates:** Edit `data/catalog.js` to toggle `epuise: true/false`, add new drops, or update model notes/photos. Note that 7 models in the original catalog (`Le Nelly bleu`, `Le Harry`, `Le Marlow`, `Le Marius`, `Le Andréa`, `Le Isis`, `Le Blanc`) are labeled `drop: "archive"` (`Hors-série`) because they were not assigned to drops 1–4 on the original site.
3. **Ordering / Checkout:** Currently directs buyers to `@calbar.officiel` on Instagram with a copyable DM order summary. Swap for Stripe Payment Links or Shopify Buy Button if moving to on-site checkout.
4. **Drop Alert Form (Sample 4):** `#alertForm` currently shows a client-side confirmation message only; wire it to a form backend (e.g., Resend, Brevo, or Vercel Serverless Function) before launch.
5. **Custom Domain & Analytics:** Connect the production domain in Vercel Project Settings (`calbar-redesign`). Pushing to `main` triggers automatic Vercel deployments.
