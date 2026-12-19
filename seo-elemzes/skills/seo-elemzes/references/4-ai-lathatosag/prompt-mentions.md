# Which Prompts Actually Name You

## Required inputs

| Input | Required? |
|---|---|
| Brand name and website | Yes |
| Category / service and location (if local) | Yes |
| 3–5 competitors | Yes |
| AI answers to test | Yes — pasted by the user, or gathered from a connected AI-visibility tool |

Claude cannot reliably query other AI assistants on its own. If no tool is connected, generate the prompt list and ask the user to run it and paste the answers.

## Workflow

1. **Build a prompt set** (20–40 prompts) across stages:
   - Discovery: "best <category> in <city>", "top <category> tools for <use case>"
   - Comparison: "<brand> vs <competitor>", "alternatives to <competitor>"
   - Problem: "how do I fix <problem the product solves>"
   - Brand: "is <brand> good?", "<brand> reviews", "<brand> pricing"
2. Collect answers (user-pasted or tool).
3. For each answer record: brand mentioned? position in list? sentiment? linked/cited? which competitors mentioned? which sources cited?
4. Compute **mention rate** = prompts mentioning brand ÷ total, per engine and per stage.

## Decision rules

- Brand missing from discovery prompts but present in brand prompts → awareness gap; work on `citation-gaps`.
- Competitor mentioned in > 50% of prompts where brand is absent → that competitor is the benchmark.
- Brand mentioned with wrong facts → run `brand-accuracy`.
- AI answers vary run to run — mark results from a single run as indicative only.

## Output format (magyar sablon — a kimenet nyelve magyar)

```
## AI-említések — <márka> — <dátum>
- Összesített említési arány: X% (n prompt)
| Motor | Említési arány | Átlagos pozíció | Leggyakoribb versenytárs |
| Szakasz | Említési arány |
### Promptok, ahol a versenytárs szerepel, a márka nem
### Az AI-k által leggyakrabban idézett források
### Következő lépések
```

## Guardrails

- Never fabricate AI answers. Only analyse answers actually collected, with the date.
- Note the engine, mode (search on/off), and location of each test.
