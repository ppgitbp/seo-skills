# Search Console Health Check

A one-page health report built only from the Search Console data the user provides.

## Required inputs

| Input | Where it comes from | Required? |
|---|---|---|
| Performance report (last 16 months, by date) | GSC → Performance → Export | Yes |
| Page indexing report | GSC → Indexing → Pages → Export | Yes |
| Core Web Vitals report | GSC → Experience → Core Web Vitals | Optional |
| Manual actions / security issues | GSC → Security & Manual Actions | Optional (ask the user) |

If a required input is missing, ask for it. Never estimate numbers that were not provided.

## Workflow

1. **Traffic trend.** Compare the last 28 days with the previous 28 days and with the same period last year (clicks, impressions, CTR, average position).
2. **Spot breaks.** Find any day-over-day drop of more than 30% in clicks that lasts more than 3 days. Note the date.
3. **Indexing.** List the top reasons pages are not indexed, with page counts. Separate "expected" reasons (noindex on purpose, redirects, canonical alternates) from "problem" reasons (server errors, soft 404, crawled - currently not indexed, discovered - currently not indexed).
4. **Experience.** Report the count of Poor / Needs improvement URLs for mobile and desktop.
5. **Penalties & security.** Report anything the user shares from manual actions or security issues.
6. **Score each area** Green / Amber / Red using the rules below.

## Decision rules

| Area | Green | Amber | Red |
|---|---|---|---|
| Clicks vs last year | ≥ 0% | -1% to -20% | < -20% |
| Problem-indexing pages / indexed pages | < 5% | 5–20% | > 20% |
| Poor CWV URLs | 0 | 1–10% of URLs | > 10% of URLs |
| Manual action | None | — | Any |

- A sudden break that lines up with a known Google update date → also recommend the `update-or-you` skill.
- Many "Discovered/Crawled - currently not indexed" pages → recommend `indexing-diagnosis` or `stuck-pages`.

## Output format (magyar sablon — a kimenet nyelve magyar)

```
## Search Console állapotjelentés — <oldal> — <időszak>
| Terület | Állapot (zöld / sárga / piros) | Kulcsszám | Mit jelent |
...
### A 3 legfontosabb teendő (hatás szerint)
1. ...
```

## Guardrails

- Read-only. Never change site settings, robots.txt, or submit anything to Google.
- Use only provided data. Never guess; ask for missing required inputs before starting.
- Always state the date range analysed.
