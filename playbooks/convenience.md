# Playbook: convenience

Goal: produce a `Dimension` object for `convenience`.

## What "convenience" means here
Daily errands within walking or short-driving distance: groceries, pharmacies, restaurants, coffee, dry cleaners. Walkability of the surrounding streets.

## Queries to run

1. `web_fetch https://www.walkscore.com/score/<address>` — extract Walk Score (0-100), the primary anchor. Also note "Most Walkable Neighborhood" descriptors if present.
2. `web_search "grocery stores near <neighborhood> <city>"` — enumerate 3-5 named groceries (Trader Joe's, Whole Foods, local markets).
3. `web_search "<neighborhood> <city> restaurants coffee shops"` — get a sense of dining density.
4. `web_search "<neighborhood> <city> walkable reddit"` — 1-2 resident comments on errand-walking experience.

## What to extract
- Walk Score (0-100).
- 3-5 named amenities (groceries, then coffee/dining as relevant).
- 1-2 resident sentiments.

## Scoring

Anchors:
- 95 — West Village NYC, downtown Cambridge MA (everything within 5 min walk)
- 80 — dense urban with a clear "main street"
- 60 — walkable mixed-use suburb
- 40 — drivable strip-mall convenience but not walkable
- 25 — car required for groceries

If Walk Score exists, weight it ~70% and adjust based on the named-amenity richness and resident commentary.

`confidence`:
- **high** — Walk Score + 3+ named groceries within 1 mile
- **medium** — Walk Score OR strong amenity enumeration
- **low** — neither anchor; just general impressions

## Output
`community_research.dimensions.convenience`. Include Walk Score URL in `sources` and at least one search result URL for amenity confirmation.

## POI hint
The 3-5 named groceries you found are good candidates for the map's `pois` array. If you can find lat/lng for them (Walk Score listings sometimes include them, otherwise skip), include them with `kind: "grocery"`.
