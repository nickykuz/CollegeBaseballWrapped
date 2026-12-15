# College Career Wrapped

Static site: `index.html` plus the `data/` folder. No build step.
All of D1, 2014-2026: 318 schools, about 84,000 players.

## Easiest: upload straight to Cloudflare Pages (no GitHub)
1. Unzip this file.
2. Cloudflare dashboard: Workers & Pages -> Create -> Pages -> "Upload assets".
3. Name the project (e.g. college-wrapped), then drag in the unzipped `college-wrapped` folder.
4. Deploy. To update later: open the project -> Create deployment -> drag the folder in again.

## Or: through GitHub (Cloudflare redeploys on every change)
Use GitHub Desktop: copy everything in this folder into the repo folder, commit, push.
(GitHub's website only takes 100 files per upload; GitHub Desktop has no such cap.)
1. Create a GitHub repository (e.g. `college-wrapped`) and add everything in this folder.
2. Cloudflare: Workers & Pages -> Create -> Pages -> Connect to Git -> pick the repo.
3. Build settings: Framework preset None, build command (leave empty), build output directory /.
4. Save and Deploy.

## Updating the data
Replace the files in `data/` (index.json, schools.json, pct.json, states.json, s/*.json) and redeploy.
