# The French Ledger website

A small static website for Netlify. There is no build step or framework.

## Edit the site

- Main page copy and section order: `index.html`
- Colours, layout and responsive styles: `assets/site.css` (`--blue`, `--ink` and `--paper` are at the top)
- Mobile navigation and the footer year: `assets/site.js`
- Logo shown on the site: `assets/the-french-ledger-logo.png`
- Social-share image: `assets/the-french-ledger-social.png`

The original upload, `the french (1).png`, is preserved in the repository. The displayed copy trims only the surrounding empty blue margin; the logo artwork and its colours are unchanged.

## Typography

Inter is used for all live website text, including the H1. The logo is displayed as artwork, preserving its original Sifonn lettering; no separate Sifonn webfont file is needed for this version.

## Contact details

The contact section provides a `mailto:` link to `max@thefrenchledger.com` and a `tel:` link for `0487 358 464`. It does not collect enquiries through a website form.

## Publish

The Netlify site is connected to this GitHub repository's `main` branch. A push to `main` starts the deployment automatically. The site is configured for `https://thefrenchledger.com`.

## Colour palette

The confirmed palette is hero blue `#7e9eff`, white `#ffffff`, and black `#000000`.
