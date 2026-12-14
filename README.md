# Website Health Checklist

A practical, opinionated checklist for keeping a production website healthy: SSL, DNS, email deliverability, security headers, CMS updates, speed and SEO. Maintained by [Rejoice Software](https://www.rejoicesoftware.in/).

> Want it automated? The free [Rejoice Website Checker](https://www.rejoicesoftware.in/website-checker) runs most of these checks in about 30 seconds (10 free checks per site, no signup). There's also a [Chrome extension](https://www.rejoicesoftware.in/chrome-extension).

## 1. SSL & domain
- [ ] HTTPS on every URL; HTTP redirects to HTTPS with a single 301
- [ ] Certificate valid for 14+ days, auto-renewal confirmed
- [ ] Domain expiry date known and auto-renew on
- [ ] `www` and apex both resolve and point to one canonical host

## 2. Email records
- [ ] SPF record present, a single `v=spf1` record, ending in `~all` or `-all`
- [ ] DKIM signing enabled for the sending provider
- [ ] DMARC record (`p=none` to start, move to `quarantine`/`reject`)

## 3. Security headers
- [ ] `Strict-Transport-Security`
- [ ] `Content-Security-Policy` (start in report-only)
- [ ] `X-Content-Type-Options: nosniff`
- [ ] `Referrer-Policy` and `Permissions-Policy`
- [ ] Server and PHP version not exposed in headers

## 4. CMS (WordPress)
- [ ] Core, theme and plugins updated; abandoned plugins removed
- [ ] `/wp-json/wp/v2/users` doesn't leak usernames
- [ ] `readme.html`, `wp-config.php` backups and `.git` not publicly reachable
- [ ] XML-RPC disabled if unused

## 5. Speed (Core Web Vitals)
- [ ] LCP < 2.5 s, INP < 200 ms, CLS < 0.1 on real-user data
- [ ] Brotli/gzip compression on, images in WebP/AVIF with width/height
- [ ] Further reading: [Core Web Vitals in 2026: what actually moves rankings](https://www.rejoicesoftware.in/knowledge/core-web-vitals-2026-what-actually-matters)

## 6. SEO basics
- [ ] Unique `<title>` and meta description per page
- [ ] One H1, logical heading order
- [ ] Canonical tag, no accidental `noindex`
- [ ] `robots.txt` and XML sitemap reachable and referenced
- [ ] Open Graph tags and schema.org structured data

## 7. Backups & monitoring
- [ ] Daily off-site backups, restore tested in the last 90 days
- [ ] Uptime monitoring with alerts to a human

## Laravel-specific
- [ ] `APP_DEBUG=false` in production
- [ ] Queue workers supervised and restarted on deploy
- [ ] Down? See [Fixing 500 errors in Laravel, a battle-tested checklist](https://www.rejoicesoftware.in/knowledge/fixing-500-errors-laravel-in-production)

---
Contributions welcome: open a PR. Need hands-on help? Rejoice Software [care plans](https://www.rejoicesoftware.in/pricing) start at $39/year.

License: CC BY 4.0
