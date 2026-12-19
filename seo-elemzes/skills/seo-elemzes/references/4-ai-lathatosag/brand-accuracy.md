# What ChatGPT Gets Wrong About You

## Required inputs

| Input | Required? |
|---|---|
| **Fact sheet** from the user: name, what you do, services/products, prices, locations, hours, founding year, founders, key differentiators | Yes — this is the source of truth |
| AI answers to brand prompts (pasted or from a tool) | Yes |
| Sources cited in those answers | Optional but very useful |

## Workflow

1. If not supplied, give the user a prompt set to run: "What is <brand>?", "What does <brand> charge?", "Where is <brand> located?", "Who owns <brand>?", "What are <brand>'s pros and cons?", "Is <brand> legit?"
2. Split each answer into individual claims.
3. Mark each claim against the fact sheet: **Correct**, **Wrong**, **Outdated**, **Missing** (important fact never mentioned), **Unverifiable**.
4. For each Wrong/Outdated claim, find the likely source: cited URL, old pages on the brand's own site, directory listings, review sites, Wikipedia/Wikidata, press articles.
5. Recommend a fix per source.

## Decision rules

| Error source | Fix |
|---|---|
| Brand's own old page | Update or redirect it |
| Directory / profile (Google Business Profile, Crunchbase, LinkedIn, Yelp, etc.) | Update that listing |
| Third-party article | Contact the publisher with a correction |
| No clear source, fact simply missing | Publish a clear About/FAQ/pricing page with the correct fact + Organization schema |
- Prioritise errors that affect buying decisions (price, location, services, legitimacy) over trivia.

## Output format (magyar sablon — a kimenet nyelve magyar)

```
## Márkapontosság — <márka> — <dátum>
- Ellenőrzött állítások: N | Helyes: x | Hibás: y | Elavult: z
| Motor | Állítás | Állapot | Valóság | Valószínű forrás | Javítás |
### Az első 5 javítandó
```

## Guardrails

- The user's fact sheet is the truth; don't "correct" it with outside guesses — ask if something conflicts.
- Never contact third parties yourself; draft the correction message if asked.
