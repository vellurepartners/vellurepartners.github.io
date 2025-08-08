# Vellure Partners — Static Landing Page

This is a simple, single‑page site ready for GitHub Pages.

## How to publish (GitHub Pages)

1. Create a public repo named **vellurepartners.github.io** (must match exactly).
2. Upload these files to the repo root (index.html, styles.css, /assets).
3. Commit changes. Wait 1–2 minutes.
4. Visit: https://vellurepartners.github.io/

## Where to edit

- Main HTML: `index.html`
- Styling: `styles.css`
- Logo: `assets/logo.svg`

## Replace the affiliate link

Find this in `index.html`:
```
<a class="btn-outline" href="#" onclick="alert('Affiliate link placeholder...');return false;">Preview Offer</a>
```
Replace with your program URL, e.g.:
```
<a class="btn-outline" href="https://YOUR-PROGRAM-LINK" target="_blank" rel="noopener">Preview Offer</a>
```
