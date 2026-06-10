---
name: curate-collection
description: Research, audit, and maintain the awesome-ai-pulse-georgia collection as a whole - finding new candidate repos, refreshing star counts, detecting dead/renamed projects, and running consistency audits. Use for tasks like "refresh the list", "find new trending AI tools to add", "audit the collection", or periodic maintenance.
---

# Curating the collection

The list's value is editorial trust: every entry is vetted, current, and honestly
described. Maintenance work splits into research (what to add) and auditing (what to fix
or remove).

## Researching new candidates

Sources, in order of usefulness:

1. **GitHub Trending** (daily/weekly) — several existing entries were added the day they
   hit Trending #1; the README records this („2026 წლის 21 მაისის GitHub Trending #1").
2. Web search for launch coverage (Hacker News, X, Reddit) to confirm organic traction —
   the README treats fork-to-star ratio as a signal („4,000+ fork — organic signal").
3. The collection's own meta-entries (Awesome Claude Code, awesome lists) for cross-pollination.

Acceptance bar (inferred from existing entries):

- Fits one of the 9 categories; AI-agent / dev-tooling / automation relevance.
- Real adoption (stars, installs, named maintainer/org) **or** strategic local value —
  Georgian-made projects are accepted with single-digit stars but framed honestly.
- Actively maintained, or the entry must disclose otherwise (see the Void entry's
  „paused" warning as the template).
- Verify "official" claims against the actual GitHub org before repeating them; the list
  flags lookalike orgs explicitly (see the Claude Plugins Official entry's org caveat).

When adding, follow the `add-repo-entry` skill; for descriptions, `georgian-editorial-style`.

## Refreshing star counts

Star cells go stale. To refresh:

1. Get current counts — preferably via the GitHub API in bulk (the parser's cache at
   `mcp/data/github-cache.json` lists every `owner/repo` slug already).
2. Update the `⭐` cell (format `42K` / `4.2K`) and any in-prose star mentions
   („42,000+ ვარსკვლავი") in the same row. Both must stay consistent.
3. Bump the badge `&v=` param so the shields.io cache refreshes, run the data rebuild
   (`SKIP_GH_FETCH=1 npm run build:data` in `mcp/`), and sanity-check `repos.json`.

## Detecting dead and renamed projects

For each entry periodically check: HTTP status of the repo URL (301 → renamed/transferred,
404 → gone), archive status, and last-commit date.

- **Renamed/transferred**: keep the working URL, rename the display name using the house
  pattern „NewName (ex-OldName)" + a note „repo URL ჯერ ძველ სახელს ინახავს". Update the
  description's rename sentence with the date and new owner (see Goose → `aaif-goose`).
- **Paused/archived but still useful**: keep, add a bolded „**მნიშვნელოვანი**:" status
  warning in the description.
- **Dead/abandoned/scam**: remove the row, decrement the badge count, rebuild data.

## Consistency audit checklist

Run these after any batch edit:

```bash
grep -c "^| \[" README.md          # row count == badge count == repos.json totalRepos
cd mcp && SKIP_GH_FETCH=1 npm run build:data && npm run build && npm run smoke
```

- No duplicate URLs: every repo appears once (check `repos.json` for repeated `url`).
- Every row parses (compare row count vs `totalRepos`).
- Category headings untouched, or `CATEGORY_MAP` in `mcp/scripts/build-data.ts` updated to match.
- Cross-references in descriptions („ასევე ამ კოლექციაში", bolded entry names) still point
  at entries that exist in the list.
