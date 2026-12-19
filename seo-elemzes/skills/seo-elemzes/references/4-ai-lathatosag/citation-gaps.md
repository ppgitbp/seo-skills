# Where Competitors Get Cited Instead

## Required inputs

| Input | Required? |
|---|---|
| Brand + 3–5 competitors | Yes |
| AI answers with cited sources (from `prompt-mentions` or pasted) | Yes |
| Backlink exports for competitors | Optional |

## Workflow

1. Collect every cited URL across the AI answers.
2. Group by domain and by type: listicle/"best of" article, review platform, forum (Reddit, Quora), directory, news/press, YouTube, Wikipedia, competitor's own site.
3. For each cited URL, check (by reading the page) whether it mentions the brand and which competitors it mentions.
4. A **citation gap** = a cited page that mentions ≥ 1 competitor but not the brand.
5. Score each gap: times cited × number of engines citing it.
6. Assign an approach per type.

## Decision rules

| Source type | Approach |
|---|---|
| "Best X" listicle | Pitch the author with real proof (reviews, data, unique feature) for inclusion |
| Review platform (G2, Trustpilot, Capterra, Google) | Create/claim profile; ask real customers for reviews |
| Reddit / forums | Participate honestly as the brand where rules allow; no fake accounts |
| Directory | Get listed with consistent name/address/details |
| Competitor's own page (e.g. "X vs Y") | Publish your own fair comparison page |
| News | PR with a genuine story or data |

## Output format (magyar sablon — a kimenet nyelve magyar)

```
## Hivatkozási rések — <márka>
| Idézett oldal | Típus | Idézések száma | Motorok | Említett versenytársak | Mi szerepelünk? | Megközelítés |
### Top 10 célpont
### Megkeresési levélsablon (a felhasználó személyre szabja)
```

## Guardrails

- No fake reviews, sock-puppet accounts, or paid links presented as editorial.
- Never send outreach yourself.
