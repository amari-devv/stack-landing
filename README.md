# Stack — Landing Site

🌐 **Live at [whatsyourstack.app](https://www.whatsyourstack.app)**

Marketing site for **Stack**, the iOS peptide tracking & analytics app.

Stack helps users run complex peptide protocols — dose logging, stack
scheduling, vial tracking, injection site rotation, Apple Health
analytics, and nutrition — engineered for the protocol-obsessed.

Site copy must match what the app actually ships. Before adding a claim
here, check it against the app repo
([amari-devv/rork-peptide-log---analytics](https://github.com/amari-devv/rork-peptide-log---analytics)).

## Tech

Static HTML / CSS / vanilla JS. No build step. Hosts anywhere.

## Pages

| Route | File |
|---|---|
| Home | `index.html` |
| Privacy Policy | `privacy.html` |
| Terms of Use | `terms.html` |
| Affiliate Program | `affiliate.html` |

## Local preview

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Structure

```
.
├── index.html          Landing page (hero, features, showcase, pricing, CTA)
├── privacy.html        Privacy Policy
├── terms.html          Terms of Use
├── affiliate.html      Affiliate program + application form
├── styles.css          Shared styles (dark, brand-gradient theme)
├── script.js           Nav, reveal-on-scroll, mobile menu, affiliate form
└── assets/             Logo, background, in-app screenshots
```

## Pricing reflected on site

The app sells two auto-renewing plans, **monthly** and **yearly**, priced
through RevenueCat / App Store Connect. The site deliberately shows no
numbers — prices are localized and can change, so each plan links to the
App Store instead. If you want the amounts on the site, take the current
US prices from App Store Connect and update the two `.plan` blocks in
`index.html`.

## Affiliate form

`script.js` holds a single `AFFILIATE_ENDPOINT` constant. While it is
empty, submitting the form opens the visitor's mail client with the
application pre-filled and addressed to `contact@whatsyourstack.app` — it
never shows a success message for something that wasn't sent.

To collect applications automatically, create a form endpoint that
accepts a browser `POST` of JSON without a secret (Formspree, Basin,
Getform, or your own Worker), set `AFFILIATE_ENDPOINT` to its URL, and
submit a test application. The form falls back to email whenever the
endpoint returns an error.

## Affiliate terms

15% recurring commission on every subscription paid through a creator's
custom referral link. 60-day cookie window. Paid monthly via PayPal or
Stripe with no minimums.

## Deploy

The site is fully static — drop into Netlify, Vercel, Cloudflare Pages,
GitHub Pages, S3 + CloudFront, or any other static host. No environment
variables, no build, no server.

## License

All rights reserved.
