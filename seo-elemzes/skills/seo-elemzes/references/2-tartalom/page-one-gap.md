# What Page One Has That You Don't

## Required inputs

| Input | Required? |
|---|---|
| User's page URL | Yes |
| Target keyword + country | Yes |
| Top 5–10 ranking URLs | Yes (pasted or from a connected SEO tool) |
| Backlink counts per URL | Optional (from Ahrefs/Semrush/etc.) |

## Workflow

Read the user's page and each ranking page, then compare on this checklist:

| Dimension | Check |
|---|---|
| Intent & format | Same type of page? |
| Coverage | Subtopics covered by ≥ 3 competitors but missing on user's page |
| Depth | Word count range, number of sections, examples, steps |
| Freshness | Visible update date, current year info |
| Proof / E-E-A-T | Author, credentials, reviews, case studies, original photos, data |
| Media | Images, video, tables, calculators |
| Answer-first | Direct answer near the top |
| Schema | Types used (Article, FAQ, Product, LocalBusiness, HowTo, Review) |
| Internal links | How many internal links point to it (if crawl data available) |
| Backlinks | Referring domains (if provided) |
| Page experience | Obvious speed / mobile / intrusive pop-up problems |

## Decision rules

- Fix **intent/format** mismatches first — nothing else matters until they match.
- Then **coverage gaps** found in ≥ 3 competitors.
- Then **proof** gaps.
- If content is equal or better but referring domains are far fewer (e.g. < 25% of the median) → the gap is authority; say so instead of asking for more words.
- Don't recommend making the page longer just to match word count.

## Output format (magyar sablon — a kimenet nyelve magyar)

```
## Első oldalas hiánylista — <url> — „<kulcsszó>”
| Szempont | Saját oldal | Első oldal (jellemző) | Hiány? |
### Hiányzó altémák (melyik versenytárs fedi le)
### Javítási sorrend (1 = első)
```

## Guardrails

- Summarise competitors; never copy their text.
- Leave out any metric you could not measure; never estimate it.
