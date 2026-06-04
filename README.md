# rentwise-skill

A Claude Skill for renter-side neighborhood research. Two modes:

**Mode A — single-community deep-dive.** "Research Park Slope, Brooklyn for me." → one HTML report on that neighborhood.

**Mode B — preference-driven recommendation.** "Find me 4 good neighborhoods in Brooklyn for a quiet family with one car." → Claude infers your dimension weights, searches several candidates, scores them, and produces a ranked HTML report.

Both modes output a self-contained interactive HTML file (Leaflet map + dimension bars + sources). Designed for **claude.ai web** as primary host; also works in **Claude Code**.

```
Mode A: Research Park Slope, Brooklyn.
        → park-slope-report.html

Mode B: Find me a quiet family-friendly place in Brooklyn with parking.
        → recommendation-brooklyn-2026-05-06.html (ranked top 4)
```

## What this skill does

- Resolves a free-text neighborhood (or a region like "Brooklyn") to coordinates
- Gathers data live via `web_search` + `web_fetch`
- Scores 5 dimensions — **safety, transit, convenience, parking, environment** — each with a 0-100 score, confidence rating, evidence bullets, and citation URLs
- Mode A: pulls 5-10 resident quotes + 8-12 topic tags
- Mode B: infers 5-dim weights from your persona (you can override), generates 4-6 candidates, ranks by weighted score
- Renders a single self-contained HTML file with a Leaflet/OpenStreetMap map (no API key required)

## What this skill does **not** do

- A vs B head-to-head compare of two specific named places (use Mode B with both as candidates instead)
- Persist anything between conversations (cache lives in conversation context)
- Call any external API directly — all data goes through `web_search` / `web_fetch`

## Install: claude.ai web (recommended)

```bash
cd rentwise-skill
zip -r rentwise-skill.zip . -x "*.git*" -x ".pytest_cache/*"
```

Upload `rentwise-skill.zip` to a claude.ai Project as a custom Skill. Then in any conversation in that project, ask plain English questions:

**Mode A (deep-dive):**
> "Research Park Slope, Brooklyn for me."
> "Is Quail Hill, Irvine a good place to live with kids?"
> "Tell me about Capitol Hill, Seattle."

**Mode B (recommendation):**
> "Find me 4 good neighborhoods in Brooklyn for a young no-car couple."
> "I'm a remote worker who wants quiet — recommend places near Austin."
> "Where should I live near UC Irvine if I value safety and parking?"

Claude will run the playbooks and return a downloadable HTML report.

## Install: Claude Code

```bash
cp -R rentwise-skill ~/.claude/skills/rentwise
```

Then in any Claude Code session, just ask:

> "Use the rentwise skill to research Quail Hill, Irvine."

The HTML report is written to your current working directory (e.g., `./quail-hill-report.html`). Open it with `open quail-hill-report.html` (macOS) or `xdg-open quail-hill-report.html` (Linux).

## How a research run works

### Mode A — single-community deep-dive
1. **Resolve** — Claude identifies coordinates (training knowledge or Nominatim fallback).
2. **5 playbooks in parallel** — `playbooks/<dim>.md` tells Claude which `web_search` / `web_fetch` calls to make and what to extract for each of safety / transit / convenience / parking / environment.
3. **Reviews mini-playbook** — Claude searches Reddit, Niche, YouTube, apartment-rating sites for resident commentary.
4. **Score** — Each dimension gets a 0-100 score, confidence level (low/med/high), 2-5 evidence bullets, and source URLs, using the calibration anchors in `SKILL.md`.
5. **Assemble** — Claude builds a `community_research.json` matching `schemas/community_research.json` and prints it to the conversation (it's also the cache).
6. **Render** — Claude reads `assets/report_template.html`, inlines `assets/styles.css`, fills placeholders, writes the file.

### Mode B — preference-driven recommendation
1. **Pin scope** — Claude clarifies the city/region if it's missing.
2. **Ask priorities (always)** — Claude pops an `AskUserQuestion` box (on claude.ai web and Claude Code) asking how much each of the 5 dimensions matters on a 4-level importance scale, then derives the weights internally and confirms back in plain language. A plain-text 1-5 questionnaire is the fallback only on hosts without `AskUserQuestion`.
3. **Find candidates** — 2-4 web searches yield 4-6 distinct candidate neighborhoods.
4. **Abbreviated deep-dive per candidate** — only the primary query in each dimension's playbook (~5-8 calls per candidate). Reviews are run only for the top pick.
5. **Score + rank** — `weighted_score = Σ(dim_score × weight) / 100`, sorted desc.
6. **Assemble + render** — `recommendation.json` per `schemas/recommendation.json` + `assets/recommendation_template.html`.

## Cache & follow-ups

Within the same conversation, both modes' JSON is the cache. Cheap follow-ups:

**Mode A:** "Show again" / "Refresh" / "Redo with focus on transit"
**Mode B:** "Tell me more about #1" (upgrades to full Mode A deep-dive) / "Add Brooklyn Heights to the comparison" / "Try with these weights instead" (zero new searches — pure re-rank)

Across conversations there is no cache (Claude has no persistent filesystem on the web).

## Honest limitations

- **Scores are estimates** with ±10-15 point session-to-session variance. The cited evidence is the deterministic part.
- **Coverage varies sharply by place.** Small / rural / newly-built places: confidence will mostly be `low` because Reddit / Niche / Walk Score won't have much. The skill flags this rather than fabricating.
- **No real-time crime feed, no precise commute time, no granular POI density.** For most renter decisions this is fine.

## File layout

```
rentwise-skill/
├── SKILL.md                          # main instructions for both modes
├── README.md                         # this file
├── assets/
│   ├── report_template.html          # Mode A template
│   ├── recommendation_template.html  # Mode B template
│   └── styles.css                    # shared CSS, inlined at render time
├── playbooks/
│   ├── safety.md                     # 5 dimension playbooks (used by both modes)
│   ├── transit.md
│   ├── convenience.md
│   ├── parking.md
│   ├── environment.md
│   └── discover.md                   # Mode B step-by-step
└── schemas/
    ├── community_research.json       # Mode A intermediate shape
    └── recommendation.json           # Mode B intermediate shape
```
