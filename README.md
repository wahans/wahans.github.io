# wahans.github.io

Personal GitHub Pages user site.

## trello-callback.html
OAuth callback bounce page for the **Vectors** app (Homebase project). Trello's
client-side auth redirects here with `#token=...`; this page forwards the fragment
to the native app via `vectors://trello-callback`. No secrets — the Trello API key
lives in the app env, not this page.

**Source of truth:** `river-b0t/homebase` → `vectors/docs/trello-callback.html`.
If that file changes, re-copy it here and push.
