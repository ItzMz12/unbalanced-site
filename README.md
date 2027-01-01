# unbalanced

Personal moderation portfolio site for Discord user `land_m1nes`.

Live site: https://unbalanced-gq54ih.freebuff.site

## Files

- `files/index.html` — the full page, with its built-in visual editor.
- `worker.js` — small Cloudflare Worker that serves the static files.
- `freebuff-site.json` — deploy manifest for Freebuff Sites.

## Editor

The editor button is the small pencil at the end of the footer. It asks for a password.

All edits are saved in the visitor's own browser with `localStorage`. To keep a copy, use **Export** in the editor. Edited copies do not change the public page for other visitors.
