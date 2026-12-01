# Inskick – Tidslinjen

**Titel:** Tidslinjen
**URL:** https://tidslinjen.shipholm.dev (kortbild/adress: https://tidslinjen.skolappar.com väntas när raden godkänns)
**Katalograd:** id 36c99fc9-e944-4adb-80fe-d5891428ff48, status **pending** (godkänns av granskningsjobbet)

**Kort beskrivning (500 tecken):**
Lägg händelserna i rätt ordning – äldst först. Elva uppgifter från vikingatiden till idag:
Kalmarunionen, Reformationen, förlusten av Finland och EU-medlemskapet. Årstalet visas först
när ordningen stämmer – korten bär inga siffror. Historia åk 4–6, Lgr22. Gratis, ingen
inloggning, ingen reklam.

**Kategorier:** Samhälle → ämne **Samhälle**, årskurs **3–6**, typ **Öva**, enhet **Alla enheter**
(fyller den tomma cellen Samhälle × 3–6: 0 av 84 rader hade den).

**Lgr22 (ordagrant ur Skolverkets Syllabus API, hämtat 2026-11-23, md5-kontrollerade mot API:s
text i både startskärm och long_description):**
- HI.4-6.1.2 — ”Statsbildning och kristendomens etablerande i Norden samt konsekvenser av dessa förändringar.”
- HI.4-6.2.1 — ”Kampen om den politiska makten i Norden. Reformationen och framväxten av en stark kungamakt i Sverige. Uppror och motstånd mot kungamakten.”
- HI.4-6.3.1 — ”Nya maktförhållanden i Sverige och mellan länder i Norden.”

(Samma citat, inklusive ett som rättades till ordagrant efter inskick, finns i `public/index.html`
under Lgr22-detailsrutan. Kontrollera alltid mot `get_curriculum` – inte mot minnet.)

**Kategorier:** Samhälle / 3–6 / Öva / Alla enheter

**Kortbild:** `public/kort.png` – 1200×900 spelmoment från nivå 2 (3 fyllda led + 2 kvar,
frågefält och tidslinje syns), ingen pålagd text. Servas av appen och laddad till katalogen som
`/images/a1277d5a0aa1eb8014202cad87ab6e78.png` (200, image/png).

**/test:** `node verify.cjs` → 14 händelser mot oberoende faktabell, 190/639/1260 giltiga
kombinationer per nivå, 6000 rundor (66 000 uppgifter, 258 000 korttryck) utan lås, 0 fel.
Hela rundan spelad med äkta touch (`Input.dispatchTouchEvent`) både lokalt och på den driftsatta
adressen: alla tre nivåer till "Alla nivåer klara! 10 av 11 stjärnor" (det extra felet kostade
medvetet en stjärna). 0 px scroll i 1024×768, 768×1024, 390×844, 1440×900 och 1200×900 –
startskärm och spel. `check_app` 15/15, 0 warnings.