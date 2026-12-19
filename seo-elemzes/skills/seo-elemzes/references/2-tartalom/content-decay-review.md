# Content Decay Review

Pages rarely die overnight. This skill catches slow declines before they cost real traffic.

## Required inputs

| Input | Required? |
|---|---|
| GSC page export by month, as far back as available (16 months ideal) | Yes |
| GSC query + page export for the last 3 months | Yes (for diagnosis) |
| Publish / last-updated date per page | Optional — read from page if visible |

## Workflow

1. For each page, compare clicks in the **last 3 months** vs the **peak 3-month period**.
2. Mark a page as **decaying** if clicks fell ≥ 25% from peak and the page had ≥ 50 clicks/month at peak (scale for small sites).
3. Exclude seasonal pages: if the same months last year show the same dip, mark "seasonal" not "decaying".
4. For each decaying page, diagnose using the query data and the live page:
   - **Ranking loss** — position dropped on main queries.
   - **Demand loss** — impressions dropped but position held (people search less).
   - **CTR loss** — position and impressions steady but CTR fell (SERP features / AI Overviews took clicks).
   - **Outdated** — page mentions old years, prices, tools, or stats.
   - **Intent shift** — top results now a different format (video, list, tool).
5. Assign an action.

## Decision rules

| Diagnosis | Action |
|---|---|
| Ranking loss + outdated | Refresh: update facts, add new sections, update date honestly |
| Ranking loss + newer competitor pages are deeper | Refresh + expand (use `page-one-gap`) |
| Demand loss | Leave or lightly update; don't over-invest |
| CTR loss | Rewrite title/meta, add structured answers for AI Overviews |
| Intent shift | Rebuild in the new format |
| Two decaying pages on the same topic | Merge into the stronger one + 301 (user decides) |

## Output format (magyar sablon — a kimenet nyelve magyar)

```
## Tartalomhanyatlás — <oldal>
| Oldal | Csúcs kattintás/hó | Most | Változás | Diagnózis | Teendő | Prioritás |
### Részletek a top 5 oldalhoz
```

## Guardrails

- Never change dates or content yourself. Never recommend changing the date without a real update.
- Merge/redirect is a suggestion only — the user decides.
- Separate seasonality from decay explicitly.
