# STREAMYANKA Lead Form Bridge & Privacy Policy

Lightweight static Thank-You bridge + Privacy Policy site for Meta Instant Lead Forms (`GEO-494`).

## Files
- `index.html` — Thank-You confirmation screen with explicit `Написать в Telegram` CTA linking to `https://t.me/tiktok_streamyanka?text=...` (zero auto-redirect, zero external CDN dependencies).
- `privacy.html` — Meta Lead Ads Privacy Policy for `STREAM AGENCY LIMITED` (`STREAMYANKA`, Hong Kong BRN `78226335`) covering the 5 Lead Form fields (`Имя`, `Пол`, `Возраст`, `Телефон`, `Telegram`) and amoCRM processing.
- `config.js` — Single-line `telegramHandle` and `prefillText` setting (remember to also sync the static `href` fallback in `index.html` for non-JS crawlers).
- `styles.css` + `fonts/` — Self-hosted `Manrope` & `Roboto` woff2 fonts.

## Updating Pre-Fill Message
1. Update `prefillText` in `config.js`.
2. Update the static `href` fallback and `#prefill-preview` text in `index.html` to match.

## Hosting
Deploy as plain static files behind HTTPS (Caddy, Cloudflare Pages, or Vercel) once Nikita chooses the public domain/subdomain, then plug:
- Thank-You CTA URL: `https://<domain>/`
- Privacy Policy URL: `https://<domain>/privacy.html`
