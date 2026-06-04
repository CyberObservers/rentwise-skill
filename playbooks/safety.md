# Playbook: safety

Goal: produce a `Dimension` object for `safety` (see `schemas/community_research.json`).

## What "safety" means here
Crime levels, walking-at-night feel, residents' subjective sense of security. Numeric where possible (violent + property crime per 100k); qualitative where not.

## Queries to run (in order; stop when you have enough)

1. **Tier-1 numeric anchor** — run at least one of:
   - `web_fetch https://crimegrade.org/safest-places-in-<state>/<city>/` (look for the neighborhood's A-F grade in the page; CrimeGrade aggregates multiple government sources)
   - `web_fetch https://www.areavibes.com/<city>-<state>/<neighborhood>/livability/` — Crime grade + crime/100k vs national
   - If neither URL resolves, `web_search "<neighborhood> <city> crimegrade"` or `web_search "<neighborhood> <city> areavibes crime"` to find the right landing page.
2. `web_fetch https://www.neighborhoodscout.com/<state>/<city>/<neighborhood>` — extract crime index, "safer than X% of US neighborhoods" (secondary numeric source).
3. `web_search "<neighborhood> <city> crime rate 2025"` — pull FBI UCR / city PD dashboards if surfaced.
4. `web_search "<neighborhood> <city> safe at night reddit"` — sample 3-5 Reddit comments with stable URLs.
5. `web_search "<neighborhood> <city> niche safety grade"` — Niche.com letter grade.

## What to extract
- Numeric: violent crime/100k, property crime/100k, "safer than X%" percentile, letter grade.
- Qualitative: 2-3 representative resident sentiments (one positive, one cautionary if applicable).

## Scoring (apply the shared rubric from SKILL.md)

Anchors specific to safety:
- 90+ — Park Slope, Brooklyn / Quail Hill, Irvine (very low crime, residents call it walkable at night)
- 70 — solid mid-tier urban, "fine but stay aware after midnight"
- 50 — US median
- 30–40 — high-crime urban pockets where residents flag specific blocks/times to avoid

If multiple sources conflict (AreaVibes "C" but residents say "fine"), prefer a moderate score and note the conflict in evidence.

`confidence`:
- **high** — 2+ numeric sources agree within ~15 points + corroborating Reddit
- **medium** — one numeric source OR strong qualitative consensus
- **low** — no numeric source, < 2 useful comments

## Output
Append to `community_research.dimensions.safety`. Each evidence bullet should be ≤ 25 words and ideally name its source inline ("AreaVibes rates crime B+; …").
