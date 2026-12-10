# AreaPro CMA Support Documentation

Static HTML/CSS site for AreaPro CMA (Beta) Support documentation:

- `index.html` — Support 1-Pager Overview & Error States Guide (single tabbed page with self-contained styles; supports `#overview` and `#error-states` links)
- `screenshots/` — UI error-state reference screenshots

## Deploy on Cloudflare Pages (Free Plan)

No build step required:

1. Push this folder to a Git repository (GitHub / GitLab).
2. In Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Set:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `.`
4. Deploy.
