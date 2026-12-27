# Astrology History independent website v0.1

Upload wrangler.jsonc and the public folder to the root of the astrology-history repository. Keep the public folder intact. Do not upload the ZIP itself or nest these files inside an extra parent folder.

Cloudflare Workers Builds settings:
- Root directory: repository root
- Build command: leave empty
- Deploy command: npx wrangler deploy
- Worker name: astrology-history

Committing to the connected repository can trigger automatic deployment. These files are prepared for your separate astrology-history project, not the existing Unbound site. No deployment has been performed by the assistant.

57 resource cards are rendered in HTML, with browser-side text/category search, reset, result count, empty state and per-record verification/rights notes. JSON metadata is included for download. No external fonts, image licenses, API keys or runtime dependencies. Research leads remain labelled; no new historical verification is implied.

Cloudflare configuration follows https://developers.cloudflare.com/workers/static-assets/ . Actual Wrangler deployment was not run. Static structure and JavaScript syntax were checked locally; full browser testing and hosting verification remain outstanding.
