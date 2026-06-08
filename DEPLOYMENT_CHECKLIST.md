# NexusGarden — Deployment Checklist

> Last updated: 2026-06-08
> Stack: Pure static HTML/CSS/JS — no build system, no backend, no Node

---

## Environment Variables

| Variable | Required | Status | Notes |
|---|---|---|---|
| `CLOUDFLARE_TURNSTILE_SITE_KEY` | When forms exist | N/A | No public forms currently |
| `CLOUDFLARE_TURNSTILE_SECRET_KEY` | When forms exist | N/A | No public forms currently |

**Note:** When forms are added in future, Turnstile must be wired up before the route goes live. See notes under "Turnstile Setup" below.

---

## Build Status

| Check | Status |
|---|---|
| Build step required | None — static files served directly |
| Fatal JS errors | None |
| Broken imports | None |
| Missing env var crashes | N/A |

---

## Turnstile Setup

**Current status:** No public forms exist on the site. Turnstile is not yet needed.

When forms are added:
1. Create a Cloudflare Turnstile site at https://dash.cloudflare.com/
2. Set `CLOUDFLARE_TURNSTILE_SITE_KEY` in Replit Secrets
3. If a backend is added, set `CLOUDFLARE_TURNSTILE_SECRET_KEY` as well
4. Embed `<div class="cf-turnstile" data-sitekey="..."></div>` inside each form
5. Load `<script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>`
6. Verify the token server-side before trusting any form submission

---

## Security Checks

| Check | Status | Notes |
|---|---|---|
| No secrets in frontend code | ✅ Pass | No secrets present |
| No exposed API keys | ✅ Pass | No API integrations |
| No public admin routes | ✅ Pass | Static site only |
| Forms require Turnstile | ✅ N/A | No forms exist |
| No dangerouslySetInnerHTML | ✅ Pass | No React/framework |
| No debug logs exposing private data | ✅ Pass | One scroll-listener script, no data logging |
| No stack traces shown to users | ✅ Pass | Static site |

---

## Speed / Performance

| Check | Status | Notes |
|---|---|---|
| Production build | ✅ N/A | No build step — files are production-ready |
| Bundle size | ✅ Minimal | One CSS file (~15 KB), one HTML file |
| Images optimised | ⚠️ Manual | PNG hero image is uncompressed — consider converting to WebP |
| Lazy loading | ✅ N/A | Single page, image is above fold |

**Recommendation:** Convert `images/ChatGPT Image May 23, 2026, 04_07_03 PM.png` to WebP and add `loading="lazy"` if additional images are added below the fold.

---

## PWA Readiness

| Check | Status | Notes |
|---|---|---|
| `manifest.json` exists | ✅ Added | `/manifest.json` |
| `theme-color` meta | ✅ Added | `#1a5c2e` |
| Favicon | ✅ Added | `favicon.svg` (SVG, scalable) |
| Service worker | ⚠️ Not implemented | Acceptable for current scope — site works fully offline-statically via browser cache |
| Installability | ⚠️ Partial | Manifest present; full installability requires HTTPS + service worker |
| Offline fallback | ✅ N/A | No dynamic data; static files cached by browser |

---

## SEO / Social Sharing

| Check | Status | Notes |
|---|---|---|
| `<title>` | ✅ Pass | Present |
| `<meta name="description">` | ✅ Pass | Present |
| Open Graph tags | ✅ Added | `og:title`, `og:description`, `og:image`, `og:url`, `og:type`, `og:site_name` |
| Twitter card tags | ✅ Added | `twitter:card`, `twitter:title`, `twitter:description`, `twitter:image` |
| Favicon | ✅ Added | SVG favicon |
| `robots.txt` | ✅ Added | Allows all, references sitemap |
| Sitemap | ⚠️ Not created | Optional for single-page site; add when pages are added |

**Action required:** Update the `og:url` and `robots.txt` Sitemap URL once the production domain is confirmed.

---

## Accessibility

| Check | Status | Notes |
|---|---|---|
| Buttons have labels | ✅ Pass | All interactive elements have text or `aria-label` |
| Forms have labels | ✅ N/A | No forms |
| `lang` attribute on `<html>` | ✅ Pass | `lang="en"` |
| Image alt text | ✅ Pass | Hero image has descriptive alt |
| `aria-labelledby` on sections | ✅ Pass | All sections labelled |
| Keyboard navigation | ✅ Pass | Native `<a>` and `<nav>` elements |
| Color contrast | ✅ Pass | Dark green on cream — high contrast |
| Focus states | ⚠️ Minimal | Browser defaults only; consider adding visible `:focus-visible` styles |

---

## Mobile Responsiveness

| Breakpoint | Status | Notes |
|---|---|---|
| 375px mobile | ✅ Pass | Single-column, stacked layout |
| 768px tablet | ✅ Pass | Two-column value grid |
| 1440px desktop | ✅ Pass | Full layout, hero banner at max width |
| Horizontal overflow | ✅ Pass | None observed |

---

## Known Issues

| Issue | Severity | Fix |
|---|---|---|
| Hero image is uncompressed PNG | Low | Convert to WebP for ~60–80% size saving |
| No service worker | Low | Add when offline-first is a product requirement |
| `og:image` uses a relative path | Medium | Use absolute URL once production domain is live |
| `robots.txt` sitemap URL is placeholder | Low | Update when domain is confirmed |
| No `:focus-visible` styles | Low | Add for keyboard accessibility polish |

---

## Deployment Steps

1. Confirm production domain (update `og:url`, `robots.txt`, OG image URL)
2. Optionally convert hero PNG to WebP
3. Click **Publish** in Replit — static deployment, no build required
4. Verify site loads at `.replit.app` domain
5. Test social sharing preview with [opengraph.xyz](https://www.opengraph.xyz)
6. Test mobile at 375px in browser DevTools
