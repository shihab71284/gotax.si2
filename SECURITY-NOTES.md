# Security notes — gotax.si (21 Dec 2026)

## Serving setup (verified from repo)
The repo had **no `vercel.json`**, but `api/chat.js` is a Vercel serverless
function and the live site redirects apex → www on Vercel with HSTS already
present, so the site is Vercel-served and a new `vercel.json` will take effect
on the next deploy. API keys in `api/chat.js` are read from environment
variables (`GEMINI_API_KEY`, `GROQ_API_KEY`, `CLOUDFLARE_API_TOKEN`, …) — no
hardcoded secrets found in the fetched files.

## What this change does
`vercel.json` adds response headers for all paths:
- `Strict-Transport-Security: max-age=63072000; includeSubDomains`
  (2 years; preload deliberately not set — submit to hstspreload.org only
  after a clean period, as preload is hard to undo).
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `X-Frame-Options: SAMEORIGIN`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`
  (no page uses camera/mic/geolocation/Payment Request in the fetched pages).
- `Content-Security-Policy-Report-Only` scoped to what the pages actually
  load: self, inline script/style (GA config + page scripts are inline, so
  `'unsafe-inline'` is required for now), Google Tag Manager / Analytics
  (G-EWEL5GNQY6), Google Fonts, and same-origin `/api/chat`.
  Report-Only means violations are logged in the browser console but nothing
  is blocked. After a week with no unexpected violations, rename the header
  to `Content-Security-Policy` to enforce.
- Adds `.well-known/security.txt` and `.github/dependabot.yml`.

## Baseline (live audit, 21 Dec 2026)
HSTS present (Vercel), no other security headers; TLS 1.0 rejected;
`/.env` and `/.git` return 404.
