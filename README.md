# Workbooks

Interactive pages published at https://notes.saumya.eu (Cloudflare Workers).

- Each page lives in `pages/<slug>/` as `index.html` (self-contained) or `index.md` (rendered automatically).
- `python3 scripts/build.py` builds `_site/` and generates the root index; `npx wrangler deploy` publishes `_site/` (see `wrangler.jsonc`).
- Everything here is public. Private pages are not kept in this repo.

## Add a page
1. Create `pages/my-page/index.html` or `index.md`.
2. Commit and push to `main`.
3. Run `python3 scripts/build.py`, then `npx wrangler deploy` (needs `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`).

## Link an external site
Add an entry to `links.json` (title + url). It appears under "More sites" on the home page.
