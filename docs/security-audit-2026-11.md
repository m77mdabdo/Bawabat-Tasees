# Security & quality audit — November 2026

Scope: PHP and npm dependencies, application code, configuration and the full test suite.

## Result

| Check | Before | After |
|---|---|---|
| Known-vulnerable PHP packages | 5 packages, 7 production advisories | 0 |
| npm advisories | 6 (2 critical, 3 high, 1 moderate) | 0 |
| Test suite (after the update) | — | 787 / 788 pass (1 environment-only, see below) |

## Fixed

### PHP dependency updates

Each package moved to the newest release of its current line, which is what `composer update <package>` does for a
patch release. Packages with no advisory moved only because an updated package requires the newer version.

| Package | From | To | Why |
|---|---|---|---|
| symfony/mailer | 7.4.22 | 7.4.24 | 2 advisories (CVE-2026-133755, CVE-2026-133751) |
| symfony/routing | 7.4.23 | 7.4.24 | 2 advisories (CVE-2026-133746, CVE-2026-133754) |
| league/csv | 9.29.0 | 9.29.1 | 1 advisory — CharsetConverter - Denial of Service through unbounded buffering of… |
| symfony/html-sanitizer | 8.1.11 | 8.1.13 | 1 advisory (CVE-2026-133756) |
| symfony/http-kernel | 7.4.23 | 7.4.25 | 1 advisory (CVE-2026-133743) |
| symfony/http-foundation | 7.4.23 | 7.4.25 | none — required by another updated package |

### npm

`npm audit fix` (no breaking upgrades). These are build tools (Vite and its dependencies); none of them ship to the browser. `npm run build` passes.

## Reviewed, no change needed

- CMS content rendered with `{!! !!}` (service, article and page bodies) is cleaned on save by `HtmlSanitizerService` through the `SanitizesContent` concern, so stored HTML cannot carry scripts.
- Public forms validate through Form Requests, take only whitelisted fields (`$request->safe()->only(...)`) and are rate limited (`throttle:5,1`).
- Uploads go through the CMS media services with server-side validation.
- Session cookies are HTTPS-only in production; `.env.example` ships `APP_DEBUG=false`.
- No secrets or `.env` files tracked in git.

The one failing test (`SecurityHeadersTest › session cookie is secure in production and not locally`) failed only because the test machine's `.env` was copied from the production-style `.env.example` (`SESSION_SECURE_COOKIE=true`). It passes with a local `.env`.

## After merging

On the server: `composer install --no-dev --optimize-autoloader`, then `php artisan optimize`.
