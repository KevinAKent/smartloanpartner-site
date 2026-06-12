# Smart Loan Partner — Single-Page Website

A clean, senior-friendly single-page site for Smart Loan Partner (reverse mortgage consulting). Pure static HTML — no build step, no dependencies to install.

## Files

- `index.html` — the entire site (HTML, CSS, and JS in one file)
- `vercel.json` — minor config for clean headers

## Deploy to GitHub + Vercel

1. **Create a GitHub repo** (e.g. `smartloanpartner-site`) and push these files:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/YOUR_USERNAME/smartloanpartner-site.git
   git push -u origin main
   ```
2. **Import to Vercel**: at [vercel.com/new](https://vercel.com/new), import the repo. Framework preset: **Other**. No build command, no output directory needed. Deploy.
3. **Custom domain**: in the Vercel project → Settings → Domains, add `smartloanpartner.com` and update DNS at the registrar per Vercel's instructions.

## Connect the contact form (2 minutes)

The form is Formspree-ready. Until connected, it shows a friendly fallback message instead of failing silently.

1. Create a free account at [formspree.io](https://formspree.io) and make a new form (point it at kevin@smartloanpartner.com).
2. Copy your form ID and replace `YOUR_FORM_ID` in `index.html`:
   ```html
   <form ... action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
3. Commit and push — Vercel redeploys automatically.

## Customizing

- **Phone / email**: search `949` and `kevin@` in `index.html`.
- **Colors**: edit the CSS variables at the top of the `<style>` block (`--navy`, `--gold`, `--cream`).
- **Calculator assumptions**: the `plf()` function in the script holds the age-based estimate factors. These are intentionally conservative, educational approximations — keep the disclaimer.
- **Compliance text**: NMLS/DRE numbers and disclaimers live in the footer. Have Kevin's compliance contact review before launch.

## Notes

- Designed for senior readability: 18px+ base type, high contrast, large touch targets, FAQ uses native accessible `<details>` elements, animations respect `prefers-reduced-motion`.
- Only external dependencies are Google Fonts and GSAP (CDN) — the page works fine if either fails to load.
