---
name: mcp-server-release
description: Develop, build, test, and publish the @aipulsegeorgia/mcp-server npm package in mcp/. Use for any change to mcp/src, the build-data parser, tool schemas, the publish pipeline, or when diagnosing failed mcp-data-sync / mcp-publish GitHub Actions runs.
---

# MCP server development & release

`mcp/` contains a TypeScript MCP (Model Context Protocol) server exposing the curated
collection over stdio. Published to npm as `@aipulsegeorgia/mcp-server` (ESM, Node 20+,
bundled with `tsup`). Also listed on Smithery via `mcp/smithery.yaml`.

## Layout

- `src/index.ts` — server bootstrap + the 5 tools: `list_categories`, `list_repos`,
  `search_repos`, `get_repo`, `stats`. All tools take `lang: "en" | "ka" | "both"` (default `en`).
- `src/data.ts` — loads the snapshot.
- `scripts/build-data.ts` — parses root `README.md` → `data/repos.json` (canonical data).
  Enriches each repo with `descriptionEn` from the GitHub API, cached in
  `data/github-cache.json` (100 ms delay between fetches; `GITHUB_TOKEN` raises rate limits;
  `SKIP_GH_FETCH=1` for offline builds).
- `scripts/smoke-test.ts` — smoke test, run via `npm run smoke`.
- `data/repos.json`, `data/github-cache.json` — **generated, committed, never hand-edited**.

## Commands (run inside `mcp/`)

| Command | Effect |
|---|---|
| `npm run build:data` | Re-parse README → `data/repos.json` |
| `npm run build` | build:data + compile bundle to `dist/` |
| `npm run smoke` | Smoke test against the built bundle |
| `npm run dev` | Run from source via `tsx` |
| `npm start` | Run compiled bundle |

Definition of done for any `mcp/` change: `npm run build && npm run smoke` passes locally.

## Release pipeline (two workflows in `.github/workflows/`)

1. **`mcp-data-sync.yml`** — on push to `main` touching `README.md` or
   `scripts/build-data.ts`: rebuilds `repos.json`; if it changed, runs
   `npm version patch --no-git-tag-version`, commits data + package.json back to `main`,
   and explicitly dispatches the publish workflow (`gh workflow run mcp-publish.yml`) —
   required because GITHUB_TOKEN commits don't trigger workflows. Skipped if the commit
   message contains `[skip ci]` (the anti-loop guard).
2. **`mcp-publish.yml`** — on push to `main` touching `mcp/package.json` (or manual
   dispatch): build → smoke → publish to npm, **idempotent** (skips if the version already
   exists on npm). Needs repo secret `NPM_TOKEN`.

Consequences for you:

- README edits on `main` auto-publish a **patch** release. You don't bump versions for
  data-only changes.
- Changes to `src/` (tool behavior, schemas) do **not** auto-bump — run
  `npm version minor` (or major) in `mcp/` and push, which triggers the publish.
- Don't put `[skip ci]` in commits that should publish; do consider it for
  whitespace-only README edits where republishing is pointless.

## Troubleshooting (from mcp/PUBLISHING.md)

- npm `403` → expired auth/token; `402` → missing `--access public` (scoped package).
- Action `401 Unauthorized` → `NPM_TOKEN` secret missing/expired.
- Publish loop → check the sync workflow's auto-commit still carries the guard logic.
- Parser changes: verify `totalRepos` in regenerated `repos.json` still matches the README
  badge count — a parsing regression shows up as silently dropped rows.
