# Playbook: transit

Goal: produce a `Dimension` object for `transit`.

## What "transit" means here
Ease of getting around without a car: subway/bus/train access, commute times to major employment centers, frequency of service.

## Queries to run

1. `web_fetch https://www.walkscore.com/score/<address>` — extract Transit Score (0-100). This is the primary numeric anchor when available.
2. `web_search "<neighborhood> <city> public transit"` — identify subway / metro / bus lines serving the area; note station names.
3. `web_search "<neighborhood> <city> commute downtown"` or commute to the nearest major employment hub — surface ranges like "30-45 min by subway" or "rush hour 1h+ by car".
4. `web_search "<neighborhood> <city> car required reddit"` — sample 2-3 comments on whether residents drive vs use transit.

## What to extract
- Walk Score's Transit Score (0-100) if present.
- Names of the transit lines / stations within ~1 km.
- A commute range (text) to the city's main downtown.
- 1-2 resident sentiments on transit reliability or "is a car required".

## Scoring

Anchors:
- 95 — Midtown Manhattan, downtown SF (multiple subway lines, no car needed)
- 80 — well-served urban (e.g., Park Slope, Capitol Hill DC)
- 60 — light-rail / commuter-rail accessible suburb
- 40 — bus-only with infrequent service
- 25 — exurban, car required for everything

If Walk Score's Transit Score exists, weight it ~60% and adjust ±15 based on commute ranges and resident commentary. If no Transit Score, build the score primarily from named transit infrastructure + commute estimates.

`confidence`:
- **high** — Walk Score Transit Score present + corroborated by named lines + commute estimates
- **medium** — qualitative consensus + named infrastructure but no Walk Score
- **low** — only general impressions, no named lines or stations

## Output
`community_research.dimensions.transit`. Cite Walk Score URL in `sources` if used.
