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
`thoughtfire-hq/offers/front-desk-dental/`.

## Deploy

**This repo is retired as a deploy source (2026-12-02).** The live site now
builds directly from `thoughtfirestudio/thoughtfire-hq`, base directory
`offers/front-desk-dental/site`. Edit and push there; changes here no longer
reach production. The files were byte-identical when the switch was made, so
this repo is kept only for history.

## Current state (2026-12-02)

- **Live** at frontdesk.thoughtfirestudio.com (200, valid cert). Coolify app
  `ung5on8yonfkyve6ywcmldho` on studio `178.104.35.18`, static buildpack, base
  directory `/offers/front-desk-dental/site`, publish `/`, auto-deploy from
  `thoughtfirestudio/thoughtfire-hq` @ `master`. Cloudflare
  `A frontdesk → 178.104.35.18`, proxied.
- Open items:
  1. **The demo number `(760) 555-0199` is a placeholder** while the box reads
     "Line active". Replace with the real line before any walk-in outreach — the
     page is public and the claim is false.
  2. `ThoughtFire Front Desk` exists only for dental. Home services is a planned
     second vertical on the same service-line name — clone this template, don't
     invent a brand.
