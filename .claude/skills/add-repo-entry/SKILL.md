---
name: add-repo-entry
description: Add a new repository entry to the awesome-ai-pulse-georgia README, or update an existing one. Use whenever the task is "add repo X to the list", "include this tool", or editing/moving table entries. Covers the exact table format the MCP parser requires, category selection, the repo-count badge, and the data rebuild that must follow.
---

# Adding a repository entry

The root `README.md` is the **canonical source of truth** for the whole project. The MCP
server (`mcp/`), the npm package `@aipulsegeorgia/mcp-server`, and `docs/index.html` are all
generated from it. A malformed row silently disappears from the parsed data — follow the
format exactly.

## 1. Verify the repository first

Never add a repo on faith. Before writing the entry:

- Fetch the GitHub repo page (or use the GitHub MCP tools / web search) and confirm:
  current **star count**, primary **language**, **license**, last-commit recency,
  and that the project is what the description claims.
- Check it is not already in the list (`grep -i "repo-name" README.md`) — including under
  an old name. Renamed projects are kept at their old URL with a "(ex-OldName)" note in the
  display name (see `RuFlo (ex-Claude Flow)` and `omo (ex-oh-my-openagent)` for the pattern).
- Check for confusable near-duplicates already in the list and add a disambiguation
  sentence if needed (existing pattern: „არ აერიოს X-ში — სრულიად განსხვავებული პროექტია").

## 2. Pick the category

Section headings are matched **verbatim** by `mcp/scripts/build-data.ts` (`CATEGORY_MAP`).
Never rename a heading without updating that map. The 9 categories:

| Heading (exact) | slug |
|---|---|
| `## 🤖 კოდინგ აგენტები` | coding |
| `## ⚡ Claude Code პლაგინები და უნარები` | plugins |
| `## 🔌 MCP ინტეგრაციები` | mcp |
| `## 🕷️ ვებ სკრეიპინგი და ბრაუზერი` | scraping |
| `## 🧬 AI აგენტების ფრეიმვორკები` | frameworks |
| `## 💼 მზა AI აგენტები ბიზნესისთვის` | business |
| `## 🧠 მეხსიერება და RAG` | memory |
| `## ⚙️ AI ინფრასტრუქტურა და ხელსაწყოები` | infra |
| `## 📚 რესურსები და სასწავლო მასალები` | resources |

## 3. Write the row in the exact parser format

```
| [Display Name](https://github.com/owner/repo) | 42K | ქართული სარედაქციო აღწერა... |
```

Parser rules from `mcp/scripts/build-data.ts` (`parseRow`):

- The line must start with `| [` and contain **exactly 3 cells** split by ` | `
  (space-pipe-space). The description must therefore be a single line with **no
  unescaped ` | ` inside it** — use `·` or `—` as separators instead.
- Stars cell: `493K`, `4.2K`, `1.5K`, `9`, or a label like `Guide`/`Gist` for non-repo
  links (label → `starsNumeric: null`, which is fine for guides).
- Name link: a single `[text](url)` — nothing else in the first cell.
- Write the Georgian description per the `georgian-editorial-style` skill.

Place the row by descending star count within its section (the list is roughly
star-sorted; exceptions exist for thematic grouping — match the neighborhood).

## 4. Update the header badge

The README header has a repo-count badge that must stay in sync with the number of
table rows (`grep -c "^| \[" README.md`):

```
https://img.shields.io/badge/repos-207-00D0FF?style=flat-square&labelColor=111827&v=34
```

Increment the count **and** bump the `&v=` cache-buster (e.g. `v=34` → `v=35`).
If the README intro prose mentions the total ("207 რეპოს ეძებ ერთი ბრძანებით",
mcp section text, `mcp/README.md`), update those mentions too.

## 5. Rebuild the data snapshot and verify

```bash
cd mcp
npm ci            # first time only
SKIP_GH_FETCH=1 npm run build:data   # offline parse; drop SKIP_GH_FETCH if GITHUB_TOKEN is set
```

Then verify the new entry landed: check `mcp/data/repos.json` contains the repo with the
right `categorySlug` and `starsNumeric`, and `totalRepos` matches the badge. Run
`npm run build && npm run smoke` if you touched anything beyond the README.

Note: on `main`, the `mcp-data-sync.yml` workflow does this rebuild automatically and
publishes to npm — but committing a pre-verified `repos.json` locally is how you prove the
row parses. Never hand-edit `repos.json` or `github-cache.json`.
