---
name: seo-elemzes
description: "SEO-elemző munkafolyamatok Search Console- és GA4-exportokból, plusz AI-láthatóság mérése: health check, striking distance, kannibalizáció, tartalomhanyatlás, forgalomesés oka, indexelési hibák, heti SEO-riport, AI-crawler audit, AI-említések. Csak akkor használd, ha a felhasználó kifejezetten SEO-elemzést kér, ezt a skillt név szerint hívja, vagy GSC/GA4-exportot ad elemzésre. Weboldal építésénél, landing oldal írásánál vagy általános SEO-kérdésnél ne töltsd be."
license: MIT
metadata:
  source: "github.com/jakariaofficial/claude-seo-skills (commit 7859a1e)"
  original-author: "Mohammad Jakaria"
  version: "1.0.0-hu"
---

# SEO-elemzés

20 elemző munkafolyamat egy csomagban. Ez a fájl csak kiválasztja, melyik kell: mindig csak a kért munkafolyamat fájlját nyisd meg a `references/` mappából, a többit ne.

Önállóan működik, más skill nem kell hozzá. Ha Next.js-oldalról van szó és a `nextjs-mokeropt` skill is be van töltve, a technikai javaslatok ne mondjanak ellent neki.

## Melyik fájl?

| Munkafolyamat | Mire | Fő input |
|---|---|---|
| **Keresés és kereslet** | | |
| [search-console-health-check](references/1-gsc-kereslet/search-console-health-check.md) | Általános GSC-állapotjelentés zöld/sárga/piros értékeléssel | GSC teljesítmény (16 hó) + oldalindexelés export |
| [site-structure-audit](references/1-gsc-kereslet/site-structure-audit.md) | Kattintási mélység, árva oldalak, belső linkek, sitemap | Crawl-export (Screaming Frog) + sitemap + pénzt hozó oldalak |
| [striking-distance-planner](references/1-gsc-kereslet/striking-distance-planner.md) | 8–20. helyen álló keresések, oldalankénti javítási terv | GSC query + page export (3 hó) |
| [query-breakdown-review](references/1-gsc-kereslet/query-breakdown-review.md) | Keresések bontása téma, szándék, márka és kérdések szerint | GSC query export + márkanév |
| **Tartalom és szándék** | | |
| [content-decay-review](references/2-tartalom/content-decay-review.md) | Hanyatló oldalak: frissítés, összevonás vagy hagyjuk | GSC page export havonta (16 hó) |
| [search-intent-extraction](references/2-tartalom/search-intent-extraction.md) | Mit vár a Google egy kulcsszóra: formátum, altémák | Kulcsszó + ország + top 10 URL |
| [question-objection-mining](references/2-tartalom/question-objection-mining.md) | Vásárlói kérdések és kifogások, melyik oldalon válaszoljuk meg | Legalább 2 forrás: GSC-kérdések, PAA, vélemények, sales-jegyzetek |
| [page-one-gap](references/2-tartalom/page-one-gap.md) | Mi van az első oldalas találatokon, ami nálunk nincs | Saját URL + kulcsszó + top 5–10 URL |
| **Feltérképezés és indexelés** | | |
| [indexing-diagnosis](references/3-indexeles/indexing-diagnosis.md) | Miért nincs indexelve egy adott URL | URL + GSC URL-ellenőrzés eredménye |
| [stuck-pages](references/3-indexeles/stuck-pages.md) | „Discovered / Crawled – currently not indexed” oldalcsoportok | Beragadt URL-ek + státusz + megjelenés dátuma |
| [cannibalization](references/3-indexeles/cannibalization.md) | Ugyanarra a keresésre versengő saját oldalak | GSC query + page export (3 hó) |
| [update-or-you](references/3-indexeles/update-or-you.md) | Forgalomesés oka: Google-frissítés, oldali változás, mérés, szezon | GSC napi export ±60 nap + változásnapló |
| **AI-láthatóság** | | |
| [ai-crawler-access](references/4-ai-lathatosag/ai-crawler-access.md) | Elérik-e az AI-botok az oldalt; robots.txt, CDN, schema | Domain + 3–5 kulcs-URL |
| [prompt-mentions](references/4-ai-lathatosag/prompt-mentions.md) | Mely promptokra említik a márkát az AI-asszisztensek | Márka + kategória + 3–5 versenytárs + begyűjtött AI-válaszok |
| [brand-accuracy](references/4-ai-lathatosag/brand-accuracy.md) | Mit mondanak hibásan az AI-k a márkáról, és honnan jön a hiba | Tényadatlap + AI-válaszok |
| [citation-gaps](references/4-ai-lathatosag/citation-gaps.md) | Hol idézik az AI-k a versenytársat, minket nem | AI-válaszok a hivatkozott forrásokkal |
| **Pénz és riport** | | |
| [brand-vs-nonbrand](references/5-penz-riport/brand-vs-nonbrand.md) | Márkás és nem márkás növekedés szétválasztása | GSC query export havonta (12–16 hó) + márkakifejezések |
| [ai-traffic-value](references/5-penz-riport/ai-traffic-value.md) | Konvertál-e az AI-ból érkező forgalom | GA4 export forrás/landing szerint (min. 3 hó) |
| [profit-by-page](references/5-penz-riport/profit-by-page.md) | Oldalak rangsora bevétel vagy profit szerint | Organikus GA4 landing export + GSC page export + lead-érték vagy árrés |
| [weekly-seo-readout](references/5-penz-riport/weekly-seo-readout.md) | Kétperces heti SEO-riport ügyfélnek | GSC 7 nap vs előző 7 nap + elvégzett munka listája |

## Ha nem egyértelmű

- Általános „hogy áll az oldal” kérés → search-console-health-check. „Esett a forgalom” → update-or-you. Heti vagy havi riport → weekly-seo-readout.
- Ha a kérés több munkafolyamatra is illik, egy mondatban kérdezz rá, vagy válaszd azt, amelyikhez megvan az input.
- A fájlok egymásra név szerint hivatkoznak (pl. `page-one-gap`). Ezeket a fenti tábla alapján találod meg. Másik munkafolyamatot ne futtass magadtól: javasold következő lépésként, és csak kérésre nyisd meg.

## Közös szabályok

Ezek felülírják a munkafolyamat-fájlokat, ha ütköznek.

1. **Nyelv.** A munkafolyamatok leírása angol, a kimeneti sablonok magyarok. A válasz és a jelentés mindig magyar.
2. **Csak olvasás.** Nem publikálsz, nem szerkesztesz oldalt, robots.txt-t vagy sitemapet, nem küldesz be semmit a Google-nek, és nem írsz meg senkinek semmit. Javaslatot adsz, a végrehajtás a felhasználóé.
3. **Nincs kitalált adat.** Csak a kapott exportokból és a ténylegesen lekért oldalakból dolgozol. A szükséges inputot a munka elején kérd be, ne menet közben.
4. **Ügyfélnek szóló anyag.** Ha a kimenet ügyfélnek vagy vezetőnek megy (riport, stratégiai anyag), ne legyen benne szakasz arról, mire nincs adat („Data gaps”, „not provided”, „not available”). Ami nincs, az kimarad. A `[NEEDS FACT]` jelöléseket átadás előtt ki kell tölteni vagy törölni. Belső munkajegyzetben a hiány jelölhető.
5. **Statisztikai minimum.** Ahol a fájl mintaméret-minimumot ad (pl. ≥ 30 konverzió, ≥ 100 munkamenet), azt ne lazítsd. Kis mintánál az ítélet bizonyossága legyen „alacsony”.
6. **Küszöbök magyar oldalakhoz.** A listaszűrők forgalmi küszöbei (megjelenés, kattintás/hó) nagyobb, angol nyelvű oldalakra készültek. Ha egy szűrővel 10-nél kevesebb elem marad, csökkentsd a küszöböt (felére, negyedére), és a kimenetben írd ki a ténylegesen használt szűrőt.
7. **Friss adat.** Google-frissítések dátumát (status.search.google.com), az AI-botok nevét és az AI-referrer domaineket mindig aktuális forrásból ellenőrizd, ne emlékezetből.
