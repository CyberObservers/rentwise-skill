# Playbook: environment

Goal: produce a `Dimension` object for `environment`.

## What "environment" means here
Quiet streets, calm at night, greenery, parks, low ambient noise. **Higher score = quieter / greener.** Bars and nightlife *reduce* this score.

## Queries to run

1. `web_search "<neighborhood> <city> quiet at night reddit"` — primary signal for ambient noise.
2. `web_search "<neighborhood> <city> bars nightlife"` — count named bars/clubs that come up. High density = lower score on this dimension (it's separate from "is it fun" — fun belongs elsewhere).
3. `web_search "<neighborhood> <city> parks green space"` — enumerate named parks; estimate park count within 1 mile.
4. `web_search "<neighborhood> <city> noise complaints"` or "<neighborhood> highway airport noise" — surface specific noise sources (freeway adjacency, flight paths).

## What to extract
- Resident sentiment on quiet (specific quotes).
- Named parks / green spaces.
- Named noise sources to flag (e.g., "I-405 runs along the eastern edge").
- Bar/nightlife density (rough — "few", "moderate", "very dense").

## Scoring

Anchors:
- 90 — leafy residential (Quail Hill Irvine, suburban Princeton): residents say "you hear birds"
- 75 — calm urban with parks (Park Slope's residential blocks)
- 55 — mixed-use urban with some bar streets but mostly quiet at night
- 35 — bar-heavy / freeway-adjacent / flight-path
- 20 — Bourbon Street vibes, raucous nightly

`confidence`:
- **high** — 3+ resident comments + at least one named park or named noise source
- **medium** — partial signal
- **low** — nothing concrete

## Output
`community_research.dimensions.environment`. If you found 1-2 named parks with addresses, those are good candidates for `pois` with `kind: "park"`.
