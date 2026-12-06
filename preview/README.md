# Preview Mode lab pages

Live: `https://quynhnguyenepi.github.io/qa-lab-login/preview/` · Snippet project `4868003032989696` (Production) · Built for CJS-8228 (Preview Mode, React preview bundle).

Every page is a copy of BASE (`https://quynhnguyenepi.github.io/qa-lab-1/Index.html`: `#promo-banner`, `#hero-title`, `#cta-primary`, `#price`) plus exactly one difference. The CSP `<meta>` sits **before** the snippet tag so it applies to the snippet too. Fake data only.

| Key | Page | Difference from BASE |
|---|---|---|
| PV-CSP-NOEVAL | `pv-csp-noeval.html` | CSP `default-src 'self' https:; script-src 'self' 'unsafe-inline' https:; style-src 'self' 'unsafe-inline' https:; img-src * data: blob:; font-src * data:; connect-src *` (no `unsafe-eval`) |
| PV-CSP-NOSCRIPT-INLINE | `pv-csp-noscript-inline.html` | as PV-CSP-NOEVAL but `script-src 'self' https:` (no `unsafe-inline`, no `unsafe-eval`) |
| PV-CSP-NOSTYLE-INLINE | `pv-csp-nostyle-inline.html` | as PV-CSP-NOEVAL but `style-src 'self' https:` (no `unsafe-inline`) |
| PV-HOST-DIALOG | `pv-host-dialog.html` | button `#open-host-dialog` opens `<dialog id="host-dialog">` with `showModal()` (close `#close-host-dialog`); button `#open-host-popover` opens `<div id="host-popover" popover>` |
| PV-HOST-CSS | `pv-host-css.html` | global CSS `* { font-family: "Times New Roman" !important; color: #0000FF !important } div, button { border: 3px dashed #FF00FF !important }` |

Checked: 2026-12-06, all five pages answer HTTP 200 and hold the snippet `cdn.optimizely.com/js/4868003032989696.js` once (curl). Not yet opened in a browser.

## Maintenance

Never edit a page: designs quote its content. A variant is a new file with a new key and a new row here.
