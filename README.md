# frontdesk-site

The public site for **ThoughtFire Front Desk** — after-hours and overflow phone
reception for independent dental practices, a service of ThoughtFire Studio.

Live at <https://frontdesk.thoughtfirestudio.com>.

## What this is

A single self-contained static page. No build step, no framework.

| File | Role |
|------|------|
| `index.html` | The whole page (styles inline) |
| `tokens.css` | Vendored mirror of `thoughtfire-hq/brand/tokens.css` |
| `og-card.html` | Render source for the 1200×630 social card |
| `og.png` | Rendered social card |
| `favicon.svg` | Ring mark |

Source of truth for copy, pricing, and the offer itself is
`thoughtfire-hq/offers/front-desk-dental/`. Edit there first, then copy the
`site/` folder here.

## Deploy

Coolify (forge → studio), static buildpack, publish directory `/`.
Pushes to `master` auto-deploy.
