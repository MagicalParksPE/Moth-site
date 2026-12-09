# Moth site
Standalone Astro site, independent of the Rust workspace.
`npm install && npm run dev` / `npm run build` (output in `dist/`).
Status lives in `src/data/status.json`; update it from the repo roadmap and bump `verified`.

## Deploy (Vercel)
1. Push this folder to GitHub (its own repo, or a `site/` folder; if so, set Vercel's Root Directory to `site`).
2. Import the repo in Vercel; the Astro preset is detected and `vercel.json` sets the rest.
3. Add `moth.misclassify.org` under Project Settings, Domains, and create the DNS record Vercel shows
   (a CNAME for a subdomain, pointing at the value Vercel gives you).
