# Mode A — single-community deep-dive

Use when the user names a specific neighborhood and wants to understand it. The output is one `community_research.json` and one self-contained HTML report.

## Procedure

### Step 1 — Resolve the place

Get the canonical name and `lat`, `lng`. Use your training knowledge for well-known neighborhoods (Park Slope, Quail Hill, Capitol Hill DC, etc.). For obscure places, fall back to:

```
web_fetch https://nominatim.openstreetmap.org/search?format=json&q=<urlencoded query>
```

Decide the canonical `name`, `city`, `state` (two-letter code), `lat`, `lng`. If you genuinely cannot resolve the place after one fallback attempt, tell the user what you couldn't find and stop.

### Step 2 — Check the conversation cache

If you already produced a `community_research.json` for this exact neighborhood earlier in this conversation, **skip to Step 5** and reuse it. (See "Caching" below.) For a follow-up like "redo with focus on transit", **only re-run the affected playbook(s)**, splice the result into the existing JSON, then regenerate.

### Step 3 — Run the five dimension playbooks

For each of `safety`, `transit`, `convenience`, `parking`, `environment`, read the corresponding file in `playbooks/<dim>.md` and execute its queries. Each playbook tells you which `web_search` and `web_fetch` calls to make, what to extract, and how to apply the shared scoring rubric (see SKILL.md).

You can run the five playbooks **in parallel** by issuing multiple `web_search` / `web_fetch` calls in a single batch — that's the fastest way.

### Step 4 — Run the reviews mini-playbook

In addition to the per-dimension searches, gather resident commentary. Aim for **breadth across source types** — Reddit voice + YouTube vlog + Google Maps Reviews + apartment-rating sites — so the "what residents say" section reflects multiple kinds of resident input, not one echo chamber.

1. `web_search "<neighborhood> <city> living reddit"` — highest-signal text source.
2. `web_search "<neighborhood> <city> youtube tour"` or `web_search "<neighborhood> <city> neighborhood walk youtube"` — surface video titles + descriptions + comment snippets from neighborhood-tour vlogs.
3. `web_search "<neighborhood> <city> google maps reviews"` or `web_search "places to visit <neighborhood> <city>"` — pull short review snippets that surface in Google Maps SERP for places inside the neighborhood (parks, cafes, apartments).
4. `web_search "<neighborhood> <city> apartment review"` — apartment-rating sites (apartmentratings.com, niche.com neighborhood pages, etc.).

From the results, extract:
- **5–10 short verbatim quotes** (≤ 280 chars each) with source URL and source label (`Reddit`, `YouTube`, `Google Reviews`, `ApartmentRatings`, `Niche`, etc.). Pick a mix of positive and cautionary, and try to span ≥ 3 different source labels — if all 8 quotes are Reddit, you missed the point of running 4 search types.
- **8–12 topic tags** — short noun phrases that recur (e.g. "great parks", "tight parking", "loud weekends"). Count rough frequency manually (how many of the comments you read mention each).

### Step 5 — Apply the shared scoring rubric

For each dimension, output a `Dimension` JSON (see `schemas/community_research.json`) using the calibration anchors, confidence rules, and evidence-bullet rules in **SKILL.md → "Shared scoring rubric"**.

### Step 6 — Assemble `community_research.json`

Build a single JSON object matching `schemas/community_research.json`. Print it to the conversation in a fenced ```json block before rendering — this is your **conversation cache** for future follow-ups, and it lets the user audit your reasoning.

The `pois` field is optional. If during the convenience or environment playbooks you found 3-8 named places (groceries, parks, transit stations) with reliable lat/lng, include them. If you don't have lat/lng, leave `pois: []` — the map still works, just without extra pins.

### Step 7 — Render the HTML report

1. Read `assets/report_template.html` and `assets/styles.css`.
2. Inline the CSS: replace the `{{INLINE_CSS}}` placeholder with the full contents of `styles.css`.
3. Replace each top-level placeholder (`{{NAME}}`, `{{CITY}}`, `{{STATE}}`, `{{DATE}}`, `{{SUMMARY}}`, `{{LAT}}`, `{{LNG}}`).
4. For each dimension `<DIM>` in `[SAFETY, TRANSIT, CONVENIENCE, PARKING, ENVIRONMENT]`:
   - `{{<DIM>_SCORE}}` → integer
   - `{{<DIM>_CONFIDENCE}}` → `low` | `medium` | `high` (lowercase; the CSS class is `conf-<value>`)
   - `{{<DIM>_EVIDENCE_LIST_HTML}}` → concatenated `<li>…</li>` items, one per evidence bullet. **HTML-escape** each bullet's text.
   - `{{<DIM>_SOURCES_LIST_HTML}}` → concatenated `<li><a href="<url>" target="_blank" rel="noopener">…</a></li>` items
5. `{{TOPICS_HTML}}` → concatenated chips: `<span class="tag">{label} <span class="count">×{count}</span></span>`, one per topic (HTML-escape labels).
6. `{{QUOTES_HTML}}` → concatenated `<li><blockquote>…</blockquote><cite><a href="<url>" target="_blank" rel="noopener">— <source label></a></cite></li>` items. HTML-escape quote text.
7. `{{POIS_JSON}}` → a valid JS array literal of `{name, kind, lat, lng}` objects. Use `[]` if empty. The values must be valid JSON; do not use trailing commas.

**HTML-escape rule:** any text from search results, resident quotes, evidence bullets, or topic labels MUST have `&`, `<`, `>`, `"` replaced with `&amp;`, `&lt;`, `&gt;`, `&quot;` before being substituted. URLs go in `href` attributes — escape `"` and `&` but they are otherwise fine.

### Step 8 — Output the file (depends on host)

**On claude.ai web (no host filesystem):** Use the code-execution tool (Python) to write the rendered HTML to a file like `<slug>-report.html` and surface it as a downloadable artifact. Tell the user: "Your report is ready — click the download to open it in your browser. The map is interactive."

**On Claude Code (full filesystem):** Write the rendered HTML to `./<slug>-report.html` in the user's current working directory. Tell the user the path and offer to open it: `open <slug>-report.html` on macOS.

`<slug>` = lowercase, hyphenated `name`, e.g. `park-slope-report.html`.

After writing, **also** give the user a brief 3-4 sentence summary of the most important findings in chat (the highest and lowest dimensions, one notable resident quote, one caveat about confidence). The HTML is the artifact; the chat summary is the headline.

## Follow-ups

The printed `community_research.json` is the conversation cache. Reuse it on:
- "Show the report again" → re-render from cache; no fresh searches.
- "Refresh the data" → re-run all playbooks; replace cached JSON.
- "Redo with focus on transit" → re-run only that playbook; splice in; regenerate.
