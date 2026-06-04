# Playbook: discover (Mode B — recommendation)

Goal: given a **scope** (city / region / "near X") and a **persona** (free-text preferences or weights), generate a ranked list of 3-6 candidate neighborhoods scored against the user's weights.

## Step 1 — Pin down scope and persona

Before searching, make sure you have:

- **Scope** — geographic constraint. Examples: "Brooklyn, NY", "Orange County, CA", "within 30 min of UC Irvine", "Capitol Hill area, Seattle". If the user says only "I want to move", **ask** which city/region.
- **Persona** — what they want. Examples: "young couple, no kids, no car", "family of 4 needs schools and parking", "remote worker, want quiet and parks". If the user is vague, propose a persona summary back to them and ask for confirmation.

## Step 2 — Get the user's priorities (ALWAYS ASK FIRST, do not infer)

Before any web search, you need to understand what the user cares about. **You must ask.** Do not silently infer from a role hint like "I'm a PhD" or "young couple" — those don't map to a single priority profile.

**Important: keep all scoring math internal.** Do not show the user weight numbers, the word "persona", or any 0-100 scale during this step. The user only ever sees plain-language importance choices; the numeric weights are derived behind the scenes.

### Default: ask with the `AskUserQuestion` box (claude.ai web AND Claude Code)

`AskUserQuestion` is available on **both claude.ai web and Claude Code** — whenever you can call it, that is the method. **Pop the interactive question box; do NOT type the ratings out as a numbered list and ask the user to reply with numbers.** Writing a "rate each 1–5" list into chat is the *fallback only* (next subsection), used solely on hosts where `AskUserQuestion` genuinely doesn't exist (e.g. a bare API caller).

Present the five dimensions as **two rounds** of structured single-select questions. Use a 4-level importance scale because `AskUserQuestion` caps each question at 4 options:

- **Round 1 — one `AskUserQuestion` call with four questions** (Safety, Transit, Convenience, Parking). Every question uses the same 4 options:
  - `Not important`  → maps to rating **1**
  - `Somewhat important` → **2**
  - `Important` → **4**
  - `Critical` → **5**
- **Round 2 — one `AskUserQuestion` call** with the fifth dimension (Quiet & greenery / environment) on that same 4-option scale, plus a second question for open constraints — e.g. header "Anything else?" with options like `Budget cap`, `School quality`, `Pet-friendly`, `Parking spot required` (the user can pick **Other** to type a budget, deal-breaker, or must-have freely).

The user never sees the numeric mapping — they just pick importance labels. Keep each header neutral (e.g. "Safety", "Quiet") — **don't use the word "persona"** anywhere in the UI, and don't show the 1–5 or 0–100 numbers.

### Fallback only: plain-text 1–5 questionnaire (hosts without `AskUserQuestion`)

If — and only if — `AskUserQuestion` is not available on the current host, send the user a single message containing roughly this:

> Before I search, I'd like to know what matters to you. Please rate each one **1–5** (1 = doesn't matter, 5 = critical):
>
> 1. **Safety** — low crime, feeling safe walking at night
> 2. **Public transit / easy commute** — subway, bus, short drive to work
> 3. **Walkable amenities** — groceries, dining, daily errands within a stroll
> 4. **Easy parking** — spots in the building or on the street, no daily struggle
> 5. **Quiet & greenery** — calm at night, parks, low ambient noise
>
> And anything else I should know? Budget range, school district, must-have features, deal-breakers — anything.

Wait for the user's reply. Expect five numbers and optional free-text notes. If their reply is ambiguous (only 3 numbers, or no numbers), ask one short clarifying question and wait again.

### Translate ratings to weights (INTERNAL — never show this to the user)

After you have five ratings `r_safety, r_transit, r_convenience, r_parking, r_environment` (all 1–5):

```
total = r_safety + r_transit + r_convenience + r_parking + r_environment
weights[d] = round(r_d / total × 100)
# Then adjust the largest weight ± so that the sum is exactly 100.
```

If the user's free-text notes explicitly call out a dimension as a big deal ("schools matter most", "I really need quiet"), nudge that dimension's weight up by 5 and reduce the others proportionally so the sum stays 100.

**Confirm back to the user in plain language, no numbers:**
> "Got it — sounds like safety and quiet matter most for you, with walkability also high on the list. I'll prioritize those when searching."

Then move on to Step 3. Stash the numeric weights and the user's notes in the `recommendation.json` you'll build later — they go in the schema fields, **not** in any chat output the user sees.

### Skip-Step-2 escape hatch — narrowly defined
**Only** skip the questionnaire if the user's original message contained an **explicit numeric weight vector** ("safety:40 transit:30 convenience:10 parking:10 environment:10"). Role/lifestyle hints ("I'm a PhD student", "young couple", "have a family", "love quiet") are NOT skip triggers — you still ask. If you do skip, just use their numbers — don't echo them back at the user verbatim.

## Step 3 — Generate candidate neighborhood list

**Don't run a flat list of generic "best of <city>" queries.** That bias-stacks against the candidates the user usually most wants — cheap-but-transit-accessible neighborhoods near their actual anchor (campus, employer, hospital). Instead, run a **structured set of 5 queries**, each targeting a different search-engine bias:

### Bucket A — General listicle (1 query, baseline)

```
web_search "best neighborhoods in <scope> for <persona shorthand> 2025"
```

`<persona shorthand>` = 2-4 words distilled from the user's situation (e.g., "Columbia PhD student", "Amazon intern young professional", "young family with kids"). This is the mainstream-recommendation baseline.

### Bucket B — Destination-anchored (1 query — single biggest leverage)

If the user's scope or persona mentions a specific anchor (campus, employer, hospital, neighborhood landmark), run **one destination-anchored query**. This is the **highest-leverage change** to candidate quality — generic "best in <city>" lists ignore proximity to specific anchors and SEO biases systematically miss the very neighborhoods that actual employees/students of that anchor live in.

```
web_search "<anchor> commute neighborhoods reddit"
```
or
```
web_search "<anchor> off-campus housing where to live"
```
or
```
web_search "living near <anchor> grad student"
```

Examples:
- Anchor = "Columbia University 116th Street" → `"Columbia University 116th Street commute neighborhoods reddit"` → surfaces Hamilton Heights, Washington Heights, Inwood (which "safest NYC neighborhoods" listicles bury).
- Anchor = "Amazon SEA42, downtown Seattle" → `"Amazon Seattle commute neighborhoods reddit"` → surfaces Columbia City, Roosevelt, Northgate (Link Light Rail stops that lifestyle blogs skip).
- Anchor = "UW–Madison Bascom Hill" → `"UW Madison off-campus housing where to live"` → surfaces Tenney-Lapham, Atwood (east-isthmus areas missed by listicles).

If there's truly no anchor (user just said "Brooklyn, NY" with no specific area or institution), skip this bucket — but then buckets C and D must cover the gap.

### Bucket C — Data-driven, anti-SEO-bias (1 query)

Listicles filter out neighborhoods with historical negative associations (Harlem-adjacent, Beacon Hill, Columbia City) even when current data is favorable, and they skip "boring" residential areas (Northgate, Tenney-Lapham) that have no marketing hook. This bucket bypasses listicles entirely by querying for objective neighborhood metrics. Pick the variant matching the user's heaviest priority:

- **Transit/commute heavy**: `web_search "<scope> walk score transit score by neighborhood"` or `web_search "<scope> light rail subway accessible neighborhoods"`
- **Safety heavy**: `web_search "<scope> crime rate by neighborhood crimegrade areavibes"`
- **Quiet/environment heavy**: `web_search "<scope> quietest residential neighborhoods"`
- **Convenience heavy**: `web_search "<scope> walk score by neighborhood"`
- **Parking heavy**: rare to have neighborhood-data — fall back to a Reddit search in bucket D.

These queries surface Walk Score, CrimeGrade, AreaVibes, etc. — sources without SEO bias.

### Bucket D — Voice / forced-Reddit (1 query)

**Critical**: the literal keyword `reddit` in a web_search does NOT return Reddit threads — search engines treat it as a normal keyword and surface aggregator blogs that mention "reddit" in their titles. To actually hit Reddit content, force the domain:

```
web_search "<scope> where to live site:reddit.com"
```

or directly fetch the subreddit search (faster, no SEO middleman):

```
web_fetch "https://www.reddit.com/r/<city_subreddit>/search.json?q=where+to+live&restrict_sr=1&sort=relevance"
```

Common subreddit names: `r/Seattle`, `r/nyc`, `r/AskNYC`, `r/madisonwi`, `r/boston`, `r/AskLosAngeles`. If unsure, the `site:reddit.com` form is the safe default.

### Bucket E — Top-priority keyword (1 query)

```
web_search "<scope> <top-priority-keyword> neighborhoods"
```

`<top-priority-keyword>` from the user's heaviest-weighted dimension: safety → "safe", environment → "quiet", convenience → "walkable", transit → "transit-friendly". This single query is the most-reliably-useful one from the old playbook — keep it.

### Picking 4-6 distinct candidates

From across all 5 buckets, extract **4-6 distinct candidate neighborhoods**. Distinct = no overlapping sub-areas (don't return both "Park Slope" and "South Park Slope"; pick one).

**Prefer candidates that appeared in multiple buckets**, especially across buckets A (listicle) + B (anchor) or C (data). A neighborhood appearing in both the listicle search AND the destination-anchored Reddit search is a strong signal. A neighborhood appearing ONLY in listicles is suspect (SEO-marketing pick — possibly geographically irrelevant). A neighborhood appearing ONLY in bucket B or C is interesting (practitioner-known but listicle-buried — these are often the best cheap options).

## Step 3.5 — Distribution check (gap-fill if needed)

Before locking in candidates, sanity-check the list:

1. **Span ≥2 commute tiers?** E.g., one walking-distance to anchor + one transit-ride away. If all 4 are walking-distance of the anchor, you've probably missed cheaper transit-accessible options.
2. **Span ≥2 price/density tiers?** If all 4 are premium central blocks, you've missed budget-equivalent areas.
3. **Bucket B (anchor) surfaced anything NOT in the listicle picks?** If yes, prefer including at least one anchor-only candidate — those tend to be the practitioner-known cheaper picks that don't make SEO lists.

If any check fails, run ONE extra targeted query and add a balancing candidate:
- All same commute tier → `web_search "<scope> <transit-line-name> stops affordable neighborhoods"` (e.g., "Link Light Rail stops affordable", "1 train uptown affordable")
- All same price tier → `web_search "<scope> cheaper alternatives to <expensive picks> reddit"`

Add at most one extra query in this step.

## Step 4 — Abbreviated deep-dive per candidate

For each candidate, run a **slimmer** version of the 5 dimension playbooks. **Budget per candidate: ~5-8 web calls total**, not the full ~15.

For each dimension, run only **one** primary query (the first one listed in the corresponding `playbooks/<dim>.md`). If the result is sparse (no Walk Score / no AreaVibes hit / etc.), optionally run one more. Prioritize budget on the dimensions the user weighted heaviest.

Score each dimension using the same shared rubric from `SKILL.md` (calibration anchors, confidence rules, evidence bullets). Confidence will trend lower than in Mode A — that's expected; flag it honestly.

**Run the reviews mini-playbook for every candidate** (tier scales with rank per `modes/recommend.md` Step R-3): top pick gets the full 4-search version (5-10 quotes, 8-12 topics); rank #2 and below get a light 2-search version (3-5 quotes, 5-8 topics). Never skip reviews entirely — an empty "What residents say" section makes a candidate panel feel half-empty.

## Step 5 — Compute weighted score per candidate

```
weighted_score = (
    safety.score      * weights.safety +
    transit.score     * weights.transit +
    convenience.score * weights.convenience +
    parking.score     * weights.parking +
    environment.score * weights.environment
) / 100
```

Round to integer. Sort candidates desc.

## Step 6 — Write a rationale + trade-off per candidate

For each candidate, write a short paragraph (≤ 3 sentences, fits the HTML `rationale-box` cleanly) that answers the two questions users actually have:

1. **Why this rank?** Reference the dimensions that drove the score. Cite numbers.
2. **Why this and not the candidate next to it in the ranking?** Compare against the candidate **immediately above** in rank (for rank 1, compare against rank 2). This is the "trade-off" line — without it, a ranked list is just a leaderboard and the user picks #1 blindly. The trade-off line is what turns the output into a decision aid.

**Examples:**

- **Rank 1 — Park Slope** — "Tops the list on 88 transit + 92 convenience for a no-car couple, with 85 safety solid. Stronger transit and walkability than Cobble Hill (#2), at the cost of being a bit less quiet at night."

- **Rank 2 — Cobble Hill** — "Higher environment score and a quieter feel than Park Slope (#1), but transit drops to 73 vs. 88. Pick this if quiet matters more than commute speed."

- **Rank 3 — Crown Heights** — "Solid 75 transit + 70 convenience at a noticeably lower rent tier. Trades ~15 points of safety vs. Cobble Hill (#2) for roughly 30% lower median rent — the budget-friendly pick."

## Step 7 — Assemble `recommendation.json`

Follow `schemas/recommendation.json`. Print as a fenced ```json block. This becomes the conversation cache for follow-ups like "what about Brooklyn Heights?" → re-rank with that candidate added.

## Step 8 — Render

Use `assets/recommendation_template.html` (not the single-community template). One overview map with all candidates pinned + ranked cards below with mini-bars + rationale. See SKILL.md "Step R-8" for the placeholder list.

## Follow-up handling

- "Tell me more about #1" → run the **full single-community deep-dive** (Mode A) on that candidate using the existing `community_research.json` data as a starting point; only fill in the gaps (full reviews playbook, additional dim queries to push confidence to high).
- "Add Brooklyn Heights to the comparison" → run abbreviated deep-dive on it, splice into the existing `recommendation.json`, re-rank, regenerate HTML.
- "Try with these weights instead" → reuse all existing dimension data, just recompute `weighted_score` and re-render. Zero new web calls.
