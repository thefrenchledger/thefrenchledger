# The French Ledger website

A small static website for Netlify. There is no build step or framework.

## Edit the site

- Main page copy and section order: `index.html`
- Colours, layout and responsive styles: `assets/site.css` (`--blue`, `--ink` and `--paper` are at the top)
- Mobile navigation and the footer year: `assets/site.js`
- Logo shown on the site: `assets/the-french-ledger-logo.png`
- Social-share image: `assets/the-french-ledger-social.png`

The original upload, `the french (1).png`, is preserved in the repository. The site uses a cropped copy in `assets/` so it can be updated without changing the original.

## Add the Sifonn font

The heading style is wired to load `assets/fonts/Sifonn.woff2`. If you have a webfont file that you are licensed to use, upload it to that exact path in GitHub. Until then, headings fall back to Inter. Inter is loaded from Google Fonts; the page remains readable if that external font service is unavailable.

## Contact form

The contact form uses Netlify Forms and redirects to `thank-you.html`. Submissions are available in the Netlify site's Forms area. Add notification preferences in Netlify if you want new submissions sent to an email address. The form asks visitors not to include sensitive financial details.

## Publish

The Netlify site is connected to this GitHub repository's `main` branch. A push to `main` starts the deployment automatically. The site is configured for `https://thefrenchledger.com`.

## Colour note

The logo and requested hero blue use `#7e9eff`. The supplied text and white colours had five digits, which CSS does not accept; this implementation uses the standard intended values `#000000` and `#ffffff`.
