# Mode B — preference-driven recommendation

Use when the user wants help *choosing* a neighborhood given preferences and a region. The output is one `recommendation.json` with a ranked list of candidates and one self-contained HTML report.

## Procedure

The detailed step-by-step lives in `playbooks/discover.md` (scope/persona/weights/candidates/rank/rationale). This file covers the high-level loop and the rendering details specific to Mode B.

### Steps R-1 through R-7 — Follow `playbooks/discover.md`

1. Pin down **scope** (city/region). If missing, ask. Role hints like "I'm a PhD student" or "I have a family" are NOT a scope — ask for the city/region.
2. **Priorities — ALWAYS ASK FIRST, via the `AskUserQuestion` box.** Use the structured `AskUserQuestion` flow from `playbooks/discover.md` Step 2 (two rounds, 4-level importance options) — it works on **claude.ai web AND Claude Code**, so pop the interactive box rather than typing a "rate each 1–5" list into chat. Fall back to the plain-text 1-5 questionnaire only on a host where `AskUserQuestion` is unavailable. The user sees plain-language questions; the numeric weights are derived internally. **Do not use the word "persona" or any numbers in the user-facing question.** Only skip the whole step if the user's original message contained an explicit numeric weight vector.
3. **Only after you have ratings + weights**, generate 4-6 candidate neighborhoods via web_search.

For Mode B's per-candidate research, scale effort by rank so the top pick is richest — but **every candidate gets reviews**, never skipped:

| Per-candidate work | #1 (top pick) | #2 and below |
|---|---|---|
| Dimension playbooks | 2 queries per dim | 1 query per dim |
| Reviews mini-playbook | full (4 searches → 5-10 quotes, 8-12 topics) | light (2 searches → 3-5 quotes, 5-8 topics) |

Total per Mode B run: typically 50-80 web calls for 4-6 candidates. The extra cost is worth it — without reviews a candidate's panel feels half-empty, and "the residents say…" is often the most decision-shifting input.

The light-reviews mini-playbook (for #2 and below): run only 2 searches — `web_search "<n> <city> living reddit"` and `web_search "<n> <city> apartment review"`. Pull 3-5 representative quotes and 5-8 recurring topic tags. Mix positive and cautionary.
4. Run an **abbreviated** dimension deep-dive per candidate (~5-8 web calls each, vs ~15 in Mode A). Use only the *first* query in each dim's playbook unless results are sparse. Then run the reviews mini-playbook at the tier shown above — **every candidate gets reviews**.
5. Compute `weighted_score = Σ(dim_score_i × weight_i) / 100` per candidate. Round to integer.
6. Write a 1-2 sentence rationale per candidate (why this rank, for this persona).
7. Assemble `recommendation.json` matching `schemas/recommendation.json`. Print to chat as fenced ```json. This is the conversation cache.

For dimension scoring inside each candidate, apply the same shared rubric from **SKILL.md → "Shared scoring rubric"**. Expect `confidence` to skew lower than in Mode A because each candidate only got 1-2 queries per dimension — flag honestly.

### Step R-8 — Render the recommendation HTML

The new layout: **left pane = radar chart of the currently-selected candidate's 5 dimension scores (all candidates shown faded for comparison); right pane = a row of tab buttons + a content panel that swaps when a tab is clicked.** One self-contained file, Chart.js loaded from CDN.

1. Read `assets/recommendation_template.html` and `assets/styles.css`.
2. Inline the CSS: replace `{{INLINE_CSS}}` with the full contents of `styles.css`.
3. Replace top-level placeholders:
   - `{{SCOPE}}`, `{{DATE}}`, `{{CANDIDATE_COUNT}}`
   - `{{PRIORITIES_SUMMARY}}` — **plain-language sentence**, no numbers, no jargon. Generated from the user's 1-5 ratings + free-text notes; never expose numeric weights here.
4. `{{PINS_JSON}}` — JS array literal of `{rank, name, lat, lng, score}` per candidate, in rank order. Use `[]` if empty (the map block will hide itself).
5. `{{COMMUNITIES_JSON}}` — JS array literal feeding the radar chart, in rank order. Each item:
   ```js
   {
     name: "Mar Vista",
     scores: { safety: 72, transit: 55, convenience: 55, parking: 70, environment: 80 }
   }
   ```
   The order in this array MUST match the tab/panel order (both rank-sorted) — the radar binds dataset `i` to tab/panel `i`.
6. `{{TABS_HTML}}` — concatenated `<button class="cand-tab">` elements, one per candidate, in rank order. **The first tab gets `class="cand-tab active"`** (default selection). Per-tab structure:
   ```html
   <button class="cand-tab active" data-target="panel-<SLUG>">
     <span class="rank-label">#<RANK></span>
     <NAME>
     <span class="score-badge"><WEIGHTED_SCORE></span>
   </button>
   ```
   HTML-escape `NAME`. `<SLUG>` matches the `id` of the corresponding panel below.
7. `{{PANELS_HTML}}` — concatenated `<div class="cand-panel">` blocks, one per candidate, in rank order. **The first panel gets `class="cand-panel active"`** (visible by default; all others hidden via CSS). Per-panel structure embeds the full Mode A content for that candidate:
   ```html
   <div class="cand-panel active" id="panel-<SLUG>">
     <header class="panel-header">
       <h3><NAME></h3>
       <span class="place"><CITY>, <STATE></span>
       <span class="composite"><WEIGHTED_SCORE><small>/100</small></span>
       <!-- only for rank 1: <span class="winner-badge">Top pick</span> -->
     </header>
     <p class="rationale-box"><RATIONALE></p>
     <p class="dim-summary"><SUMMARY></p>
     <div class="dimensions">
       <!-- 5 .dim-card blocks, IDENTICAL to the Mode A template's per-dim card.
            For each dim in safety, transit, convenience, parking, environment: -->
       <article class="dim-card dim-<dim>">
         <header>
           <h3><dim></h3>
           <span class="score"><dim_score>/100</span>
           <span class="confidence conf-<dim_confidence>"><dim_confidence> confidence</span>
         </header>
         <div class="bar"><div class="bar-fill" style="width: <dim_score>%"></div></div>
         <ul class="evidence"><dim_evidence_list_html></ul>
         <details class="sources">
           <summary>Sources</summary>
           <ul><dim_sources_list_html></ul>
         </details>
       </article>
       <!-- … 4 more dim cards … -->
     </div>
     <section class="reviews">
       <h3>What residents say</h3>
       <!-- Always include topics + quotes — every candidate gets reviews per R-3 (top tier full, others light). -->
       <div class="tags"><topics_html></div>
       <ul class="quotes"><quotes_html></ul>
       <!-- ONLY use this fallback if web_search returned essentially nothing for this neighborhood
            (rural / obscure / brand-new development). Don't use it just because the candidate is
            lower-ranked — they still get the light reviews tier. -->
       <p class="empty-note">No resident commentary surfaced in public search for this neighborhood — small or recently-developed area.</p>
     </section>
   </div>
   ```
   - `<SLUG>` = lowercase, hyphenated `name` (e.g. `mar-vista`). Must match the `data-target` on the corresponding tab.
   - `<SUMMARY>` = 1-2 sentence neutral overview of the neighborhood (same vibe as Mode A's `community_research.summary`).
   - `<dim_evidence_list_html>` and `<dim_sources_list_html>` follow the same per-`<li>` rules as Mode A (see `modes/deepdive.md` Step 7).
   - For "reviews": always include the `<div class="tags">` + `<ul class="quotes">` blocks — every candidate has reviews per R-3 (top tier full, others light). The `<p class="empty-note">` line is only for the rare case where web_search returns essentially nothing for an obscure / rural / brand-new neighborhood.
   - HTML-escape `NAME`, `CITY`, `STATE`, `RATIONALE`, `SUMMARY`, and every text bullet/tag/quote.

The JS at the bottom of the template wires up the tab buttons: clicking a button hides all panels, shows the targeted one, and redraws the radar so the selected candidate's polygon is bold/filled (others fade to thin gray lines for visual comparison).

### Step R-9 — Output (a single file)

The whole experience — overview map + radar + tab selector + per-candidate deep-dive content — lives in **one** HTML file:

- **claude.ai web**: write to `recommendation-<scope-slug>-<date>.html` via code execution; surface as a single download.
- **Claude Code**: write to `./recommendation-<scope-slug>.html` in cwd; tell user the path. Suggest `open <path>` (macOS) or `xdg-open <path>` (Linux).

In chat, give a 4-5 sentence summary: top pick + 1 sentence why, runner-up + tradeoff, one caveat about confidence/coverage. Mention that the file is interactive — click any candidate's tab to see its full deep-dive and update the radar comparison. Offer follow-ups: "want me to upgrade the reviews on #3?", "want me to tweak the priorities?", "should I add another candidate?".

## Follow-ups

The printed `recommendation.json` is the conversation cache. Cheap follow-ups:

- "Tell me more about #1" → upgrade that candidate to a full Mode A deep-dive (follow `modes/deepdive.md`); reuse the existing dimension data as a starting point and only fill in the gaps (run reviews mini-playbook + extra dim queries to push confidence higher).
- "Add Brooklyn Heights to the comparison" → run abbreviated deep-dive on it, splice into existing `recommendation.json`, re-rank, regenerate.
- "Try with these weights instead" → reuse all existing dimension data; just recompute `weighted_score` and re-render. **Zero new web calls.**
