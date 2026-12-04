# screenshots: lab pages for the QA Agent checks of CJS-13192 (save QA screenshots)

Published at `https://quynhnguyenepi.github.io/qa-lab-login/screenshots/`. The root `Index.html` of this repo (the login wall of CJS-12300) and `activation/` are not touched.

Every page is the BASE lab page (`https://quynhnguyenepi.github.io/qa-lab-1/Index.html`) plus **one** thing the QA screenshot's sensitive-data check reads. All pages carry the snippet of project `4868003032989696` and keep `#hero-title`, `#promo-banner`, `#cta-primary`, `#price`. The values are test data.

| Key | Page | Defect |
|---|---|---|
| SHOT-PASSWORD | `password.html` | a filled `<input type="password" id="pw" value="Sup3rSecret!">` |
| SHOT-CARD | `card.html` | visible text `4242 4242 4242 4242` (Luhn-valid) in `#card-number` |
| SHOT-CARD-BAD | `card-invalid.html` | visible text `4242 4242 4242 4243` (Luhn-invalid) in `#card-number`; negative control |
| SHOT-EMAIL | `email.html` | visible text `Signed in as jane.doe@example.com` in `#contact`, not a link |
| SHOT-MAILTO | `mailto.html` | footer link `<a id="contact-link" href="mailto:support@example.com">support@example.com</a>`; negative control |
| SHOT-OTP | `otp.html` | a filled `<input id="otp" autocomplete="one-time-code" value="123456">` |

## Maintenance

- Pages are written by hand (no generator). To add one, copy a page, keep the four BASE ids and change one thing, then add a row here.
- Checked on 2026-12-04 by fetching each live page with curl: the element or text above is in the HTML. Not checked: how the QA Agent's probe reads them (that is what the test case does).
