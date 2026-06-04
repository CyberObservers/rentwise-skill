# Playbook: parking

Goal: produce a `Dimension` object for `parking`.

## What "parking" means here
How easy it is to park a car: street parking availability, building / lot supply, permit zones, towing/ticketing reputation. This dimension is **mostly qualitative** — there is rarely a clean numeric source.

## Queries to run

1. `web_search "<neighborhood> <city> street parking reddit"` — primary signal. 3-5 comments.
2. `web_search "<neighborhood> <city> apartment covered parking"` — rental-listing language often signals scarcity ("rare!" / "included"). 2-3 listings or rental sites.
3. `web_search "<neighborhood> <city> parking permit zone"` — does the area have residential permit parking?
4. `web_search "<neighborhood> <city> garage rental cost"` — if monthly garages cost $300+/mo, parking is genuinely scarce.

## What to extract
- Resident sentiment on availability (easy / mixed / nightmare).
- Whether covered/garage parking is a marketed feature in listings.
- Whether permit zones exist.
- Any concrete monthly garage cost.

## Scoring

Anchors:
- 85+ — suburban Irvine, exurban CA / TX (everyone has a driveway, never an issue)
- 60 — mid-density urban with a mix of street and garage, "circling the block sometimes"
- 40 — dense urban with permit zones, "expect to walk 2-3 blocks"
- 20 — Manhattan / Boston Back Bay (residents pay $400+/mo for a spot or skip cars)

This is the dimension most likely to be `confidence: low` for places without strong Reddit presence. That's expected — say so.

`confidence`:
- **high** — 3+ Reddit comments converge + listing language confirms
- **medium** — some Reddit signal OR listing language but not both
- **low** — generic suburbia/urbanism inference only

## Output
`community_research.dimensions.parking`. Each evidence bullet should reference a specific source. If you fall back on "this is a typical car-friendly suburb", flag it as inferred.
