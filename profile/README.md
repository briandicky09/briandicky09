# Profile README Generator

Generates the root `README.md` and every animated SVG bento tile it embeds for `briandicky09`.
Runs daily via `.github/workflows/profile.yml` (or manually via `workflow_dispatch`).

## Run locally

```sh
cd profile
npm ci
npm run generate          # fetch live GitHub data (GraphQL with GH_TOKEN, or public fallback), render tiles, write ../README.md
node src/index.mjs --offline
npm test
```

## Edit content

- `data/profile.json`: identity, headline, development track, education, engineering focus, featured projects, socials, and skillicons.
- `templates/README.md`: root page layout. **Edit the template, not `README.md`.**
- `data/stats.json`: cached snapshot populated automatically by `src/github/collect.mjs`.
- `assets/icons/skillicons/`: sanitized, cached SVG icons fetched from `skillicons.dev`.
- `dist/cards/`: generated animated SVG tiles (theme-independent loud tiles + light/dark neutral tiles).
