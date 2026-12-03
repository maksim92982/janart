# JANART STUDIO — static Vercel copy

This branch is a static copy of the public JANART STUDIO frontend prepared for Vercel.

Included:

- `index.html`
- `gallery-data.json`
- public gallery images and videos

Excluded intentionally:

- PHP API, admin panel and payment backend
- SQLite/database files
- orders, authentication data and logs
- payment configuration and server-only secrets

Vercel serves the gallery frontend and public assets. The original PHP-backed admin, order and payment flows remain available only on the VPS until they are migrated to a separate serverless/API implementation.
