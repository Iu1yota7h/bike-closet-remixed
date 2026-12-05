# Bike Closet Remixed recovery guide

## Current recovery status — December 4, 2026

The public repository `Iu1yota7h/bike-closet-remixed` contains the application, locked dependencies, authoritative catalog/research/status/CSV inputs, refresh/validation workflows and compact data/research history. No extra content repository or original computer is needed for the current approved site. Generated browsing files rebuild from those inputs.

Approved website/data revision `dda9ee88551d90b7ceffbe3443c8fc14ede16486` matches successful Cloudflare Pages production deployment `104310d5-8d17-453a-b5bb-2e7c40a00d59`, triggered by a GitHub push on December 4. The included inventory check is `2026-12-04T17:03:15.696Z` (9:03 AM Pacific); it is a dated snapshot, not guaranteed current stock.

A fresh GitHub clone installed with `npm ci` and rebuilt successfully on Node 22.23.3. The following passed: React peer consistency and its two tests; `npm run check:catalog`; discovery checks; TypeScript; `npm run build`; and output quality checks. The rebuild reproduced 787 products / 2,852 in-stock options and the one-URL sitemap without collecting new inventory or performing research.

Ten live files were compared: source catalog, research, status, CSV, generated browse catalog/reviews, sitemap, llms.txt, reading CSS and favicon. Seven matched SHA-256 exactly; CSV, CSS and SVG differed only in Windows CRLF versus deployed Linux LF line endings. Generated browse data matched exactly. Quality checks confirmed review parity, stock parity, payload budgets, static output, heading/fallback/metadata and cache paths. This is source/data and clean-build verification, not a provider restoration drill.

## Clean-machine rebuild

1. Clone the selected approved revision into a new directory. Choose a revision containing this guide; the recovery-only integration into main does not change the approved website/data inputs.
2. Use Node 22 (verified here with 22.23.3) and `npm ci`. GitHub validation and Cloudflare production use the Node 22 family.
3. Run `node scripts/check-react-peers.mjs`, `node --test scripts/check-react-peers.test.mjs`, `npm run check:catalog`, `node scripts/test-discovery.mjs` and `npx --no-install tsc --noEmit`.
4. Set `SITE_URL=https://bcremixed.ispithotfire.com`. For analytics parity, recover the existing public `NEXT_PUBLIC_CF_WEB_ANALYTICS_TOKEN` from the Cloudflare production build setting; keep that token out of source Git as required by README. The audit omitted this optional token, so it did not verify analytics.
5. Run `npm run build`, then `node scripts/test-quality.mjs`. Publishable output is only `dist/client`; never publish `dist/server`, environment files or the repository root.
6. Review the restored local browse/filter flow and dates before any separately approved restoration. Accept only a zero-exit build. The historical Windows Node 24 native handle-closing failure was not reused as a pass.

The normal prebuild runs `scripts/prepare-public.mjs`, deriving ignored browsing data, llms.txt, robots.txt and sitemap from tracked inputs. No retailer images or copied descriptions/review articles are required or allowed.

## Hosting and refresh recovery

Cloudflare Pages project `bike-closet-remixed` is connected to this GitHub repository, production branch `main`, root `/`, build `npm run build`, output `dist/client`, with automatic production deployments and all branch previews enabled. Current domains: `bike-closet-remixed.pages.dev` and `bcremixed.ispithotfire.com`. Non-secret build settings are `NODE_VERSION=22`, the public `SITE_URL` above and the existing production analytics token setting.

There is no required live application backend, database, contact service or AI service. Hosting account access, domain/DNS, GitHub app connection and analytics configuration remain separate recovery dependencies. Their restoration was not exercised or changed. The earlier October 2 restore remains historical evidence; the December 4 fresh rebuild above supersedes its source/snapshot references.

The existing daily refresh is `.github/workflows/refresh.yml`, at 00:17 America/Los_Angeles following PST/PDT. Preserve that schedule, its public read-only feed pacing, bounded retry budget and all completeness/shrink/identity/freshness guards. Do not add another schedule, paid research or a key. A retailer outage can prevent a new snapshot; the last successful GitHub snapshot remains the recovery input. Short-lived Actions artifacts supplement failed refresh recovery but are not the only durable copy of the current successful catalog.

Validate restored data and permissions before resuming a separately authorized provider restore. Do not infer current stock from a historical backup or overwrite newer catalog data with this audit branch. A new restore must first reconcile fresh main and deployed revisions.

## Preservation and release boundaries

Keep credentials, private preferences/bike records, copied retailer pages/images and review articles outside this public repository. Recovery-only commits, including the owner-approved merge into main, use `[CF-Pages-Skip]` to suppress a provider deployment without changing settings: https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/#skipping-a-build-via-a-commit-message.

No source/runtime behavior, live data, refresh schedule, DNS, analytics setting or deployment integration changed in this audit. Future merges, releases and provider restoration retain their approval boundaries.
