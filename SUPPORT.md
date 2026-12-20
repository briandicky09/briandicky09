# Support & GitHub API Integration

This repository powers the automated profile `README.md` and animated SVG analytics cards for [`briandicky09`](https://github.com/briandicky09) via the **GitHub GraphQL API**.

## How the GitHub API Integration Works

- **Client (`profile/src/github/client.mjs`):** Connects to `https://api.github.com/graphql` using `GH_TOKEN` / `GITHUB_TOKEN`, with timeout handling, exponential backoff + jitter retries, and `x-ratelimit-remaining` / `retry-after` awareness.
- **Queries (`profile/src/github/queries.mjs`) & Collector (`profile/src/github/collect.mjs`):** Fetches public profile statistics, yearly contribution counts, language shares, and repository activity, falling back gracefully to public data when unauthenticated.
- **Renderer (`profile/src/cards/` & `profile/src/render/`):** Produces validated, light/dark-aware SVG tiles embedded in the root `README.md`.
- **Automation (`.github/workflows/profile.yml`):** Refreshes data daily via GitHub Actions (`schedule` and `workflow_dispatch`), runs `npm test` (`node --test test/selfcheck.test.mjs`), and opens/updates a tracking issue automatically on failure.

## Getting Support & Reporting Issues

- **Bug reports & questions:** Open an issue in [briandicky09/briandicky09/issues](https://github.com/briandicky09/briandicky09/issues) with steps to reproduce, workflow run link (if applicable), and Node.js version.
- **Security issues:** Do not post tokens, secrets, or sensitive credentials in public issues. Report security concerns privately through GitHub Security Advisories if enabled, or via LinkedIn ([linkedin.com/in/briandicky](https://www.linkedin.com/in/briandicky)).
- **Local setup & customization:** See [`profile/README.md`](profile/README.md).

## Maintainer

Maintained by **Brian Dicky Vanka Andaraneva** ([`@briandicky09`](https://github.com/briandicky09)), Informatics Student at UPN "Veteran" Jawa Timur.
