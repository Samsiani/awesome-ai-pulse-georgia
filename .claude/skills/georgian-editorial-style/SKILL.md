---
name: georgian-editorial-style
description: House style for writing the Georgian editorial descriptions in the awesome-ai-pulse-georgia README. Use whenever writing or rewriting a repo description, section intro, or any user-facing Georgian text in this project.
---

# Georgian editorial style (AI Pulse Georgia)

Descriptions are **editorial reviews in Georgian**, not translations of the repo's GitHub
description. They tell a Georgian developer what the tool is, why it matters, and how it
relates to the rest of the collection.

## Structure of a description (2–6 sentences, one Markdown line)

1. **Opening sentence**: name + what it is, e.g. „X არის ღია კოდის coding agent-ია ტერმინალში — Y-ის უფასო ალტერნატივა."
2. **What it does / key capabilities** — concrete features, numbers where possible.
3. **Tech facts**: implementation language („TypeScript-ში დაწერილია"), license („MIT ლიცენზია"), official website if any.
4. **Credibility signals**: star count („66,000+ ვარსკვლავი"), creator's authority (e.g. „Obsidian-ის CEO-ს, Steph Ango-ს მიერ"), release date, GitHub Trending rank with date.
5. **Positioning**: comparison or pairing with other entries in this collection, in bold — e.g. „**Graphify**-ისა და **GitNexus**-ის ბუნებრივი მონათესავე", or the alternative framing „Cursor-ის ღია ალტერნატივა".
6. Optional **who-is-it-for** closer, sometimes Georgia-localized: „ქართულ საგადახდო სისტემებთან მომუშავე დეველოპერებისთვის".

## Language conventions

- Georgian prose with **English technical terms kept in Latin script**: coding agent,
  workflow, plugin, skill, self-hosted, fork, deploy, repo. Georgian case endings attach
  with a hyphen: `Claude Code-ის`, `agent-ები`, `MCP-თავსებადი`, `GitHub-ზე`.
- Quotation marks: Georgian „...". Em-dash `—` is the main connector. `·` for inline lists.
- **Bold** for load-bearing facts: star milestones, warnings, renames, cross-references
  to other collection entries, „**მნიშვნელოვანი**:" notes.
- Numbers: stars as `66,000+ ვარსკვლავი` in prose, `66K` in the table's star cell.
- Disambiguation notes in parentheses: „(არ აერიოს OpenHands-ში — სრულიად განსხვავებული პროექტია.)"
- Renames: „X (**ახლანდელი სახელი**; ადრე Y)" plus „(repo URL ჯერ ძველ სახელს ინახავს)".
- Project-status warnings stay honest: paused development, non-commercial licenses
  („CC BY-NC 4.0 — გასათვალისწინებელია"), unofficial use of a famous name.

## Hard constraints

- One physical line per description (it lives in a Markdown table cell).
- No ` | ` sequence inside the description — it breaks the parser. Use `·` or `—`.
- No unverified claims: star counts, dates, and "official" status must come from the
  actual repo page, not memory.
- Don't oversell tiny local projects: small Georgian-made repos get an honest „N ვარსკვლავი
  — ახალი, ლოკალური პროექტი" framing (see Claude Code Setup, Georgian Payments Skills).

## Section intros

Each `##` category starts with a blockquote: English category name in bold, then 1–2
Georgian sentences saying who the section is for:

```
> **Coding Agents & CLI IDEs** — დამოუკიდებელი AI კოდის წერის ხელსაწყოები... თუ X ხარ და გინდა Y — ეს სექცია შენთვისაა.
```
