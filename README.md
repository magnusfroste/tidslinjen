# Tidslinjen

Lägg händelserna i rätt ordning – äldst först. Elva uppgifter från vikingatiden till idag: Kalmarunionen, Reformationen, förlusten av Finland och EU-medlemskapet. Årstalet visas först när ordningen stämmer – korten bär inga siffror. Historia åk 4–6, Lgr22. Gratis, ingen inloggning, ingen reklam.

![Tidslinjen](public/kort.png)

**Spela:** https://tidslinjen.skolappar.org · **På Skolappar:** [skolappar.org/app/tidslinjen](https://www.skolappar.org/app/tidslinjen) · öppen källkod (MIT)

## Om appen

Tidslinjen tränar kronologisk ordning i historien: barnet pekar på korten i den ordning händelserna hände, äldst till vänster. Tre nivåer – tre kort med minst 100 år mellan grannarna, fyra kort med 40 år, fem kort med 25 år, alltså allt närmare varandra när barnet kan mer. Frågan är skriven och läses upp, fel tryck flyttar ingenting och kostar inget, och efter två försök pulserar det äldsta kortet som återstår.

När ordningen stämmer avslöjas årstalet och perioden på varje kort och raden "Rätt! 793 · 1361 · 1397" skrivs och läses upp. Korttexten innehåller inga siffror alls – annars kunde barnet sortera siffror i stället för att veta historien. Elva händelser, 11 uppgifter per runda, stjärnor utan tidsgräns och utan liv – en omgång har ett tydligt slut: "Alla nivåer klara! 11 stjärnor".

Lgr22, historia åk 4–6 (ordagrant): ”Statsbildning och kristendomens etablerande i Norden samt konsekvenser av dessa förändringar.” (Kalmarunionen 1397), ”Kampen om den politiska makten i Norden. Reformationen och framväxten av en stark kungamakt i Sverige. Uppror och motstånd mot kungamakten.” (blodbadet 1520, Gustav Vasa 1523, Västerås 1527) och ”Nya maktförhållanden i Sverige och mellan länder i Norden.” (Finland 1809, Norge 1814/1905, EU 1995). Årtalen är kontrollerade mot SO-rummet, Världens Historia, Riksarkivet, Regeringen.se, Riksdagen.se och Wikipedia. Källa: Skolverket, läroplanen för grundskolan (Lgr22).

verify.cjs prövar 14 händelser mot en oberoende faktatabell, alla giltiga kortkombinationer per nivå (190/639/1260) och 6000 simuleringar av hela rundor – 66 000 uppgifter, 0 fel och 0 lås. Allt är ritat i kod, ingen inloggning, ingen reklam, inga länkar ut.

## Läroplanen

Tidslinjen följer Lgr22 och tränar det här centrala innehållet:

- **Historia, åk 4–6 – Kulturmöten och statsbildning i Norden, cirka 800–1500:** Statsbildning och kristendomens etablerande i Norden samt konsekvenser av dessa förändringar. (HI.4-6.1.2)
- **Historia, åk 4–6 – Maktförhållanden och levnadsvillkor i Norden, cirka 1500–1800:** Kampen om den politiska makten i Norden. Reformationen och framväxten av en stark kungamakt i Sverige. Uppror och motstånd mot kungamakten. (HI.4-6.2.1)
- **Historia, åk 4–6 – Folkökning, ändrade maktförhållanden och emigration, cirka 1800–1900:** Nya maktförhållanden i Sverige och mellan länder i Norden. (HI.4-6.3.1)

## Om Skolappar

Tidslinjen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Tidslinjen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
