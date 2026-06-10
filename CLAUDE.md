# awesome-ai-pulse-georgia

Curated awesome-list of AI agent frameworks, dev tools, and automation resources with
**Georgian editorial descriptions**, maintained by [AI Pulse Georgia](https://aipulsegeorgia.ge).
Companion website: https://aipulsegeorgia.ge · automation: n8n cloud (aipulsegeorgia2025.app.n8n.cloud).

## Architecture: README.md is the database

- `README.md` — canonical source of truth: 9 categories, one Markdown table row per repo
  (`| [Name](url) | 42K | Georgian description |`). Everything else derives from it.
- `mcp/` — TypeScript MCP server (`@aipulsegeorgia/mcp-server` on npm) that parses the
  README into `mcp/data/repos.json` and serves it via 5 query tools. Node 20+, tsup, stdio.
- `docs/index.html` — visual "repo map" page.
- `.github/workflows/` — `mcp-data-sync.yml` (README change on main → rebuild data → patch
  version bump) and `mcp-publish.yml` (version change → npm publish). README edits on main
  auto-publish; never hand-edit `mcp/data/*.json`.

## Skills — read before working

| Task | Skill |
|---|---|
| Add/update a repo entry in the README | `.claude/skills/add-repo-entry/SKILL.md` |
| Write Georgian descriptions / any user-facing Georgian text | `.claude/skills/georgian-editorial-style/SKILL.md` |
| Touch `mcp/` code, parser, or the release pipeline | `.claude/skills/mcp-server-release/SKILL.md` |
| Research candidates, refresh stars, prune dead repos, audits | `.claude/skills/curate-collection/SKILL.md` |

## Invariants

1. Table rows must match the parser format exactly (3 cells, ` | ` separator, no pipes
   inside descriptions) — malformed rows are silently dropped from the MCP data.
2. Header badge count == `grep -c "^| \[" README.md` == `totalRepos` in `repos.json`;
   bump the badge's `&v=` cache-buster on change.
3. Category `##` headings are matched verbatim by `mcp/scripts/build-data.ts` — never
   rename one without updating `CATEGORY_MAP`.
4. Verification: `cd mcp && SKIP_GH_FETCH=1 npm run build:data && npm run build && npm run smoke`.
5. Languages: README prose is Georgian (license: CC0); `mcp/` code and docs are English (MIT).
