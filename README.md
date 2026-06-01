# VideoForge Landing Page

Static landing page for VideoForge — suitable for Vercel deployment and Stripe business verification.

## Files

- `index.html` — main page (hero, features, how it works, pricing, contact, footer)
- `styles.css` — all styles (mobile-responsive, no external dependencies)
- `README.md` — this file

## Deploy to Vercel

### Option A — Vercel CLI

```bash
npm install -g vercel
cd videoforge-landing
vercel
```

Follow the prompts. Vercel auto-detects static sites with no config needed.

### Option B — Vercel Dashboard

1. Go to [vercel.com](https://vercel.com) and sign in.
2. Click **Add New → Project**.
3. Import this folder (push to GitHub first, or drag-and-drop).
4. Framework preset: **Other** (or leave as auto-detected Static Site).
5. Click **Deploy**.

### Option C — GitHub + Vercel (recommended)

1. Create a GitHub repo (e.g. `videoforge-landing`).
2. Push this folder to the repo root.
3. Connect the repo to Vercel — it deploys automatically on every push.

## Custom Domain

In Vercel Dashboard → Project → Settings → Domains, add:
- `usevideoforge.com`
- `www.usevideoforge.com`

## Stripe Business Verification

This page covers the requirements typically checked during Stripe business verification:

- Clear product/service description
- Pricing page with plan tiers
- Contact email(s)
- No misleading income or earnings claims
- No placeholder or fake testimonials

## Updating Content

All content is in `index.html`. No build step, no framework, no JavaScript required. Edit directly and redeploy.

To add payment buttons later, add `data-checkout-btn data-plan="pro" data-billing="monthly"` attributes to the plan CTAs and wire up to your backend checkout route.

## Contact

- support@usevideoforge.com
- vandanak.sinha@gmail.com
