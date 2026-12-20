# 3D Aréna – Honzíkova hra

Hra běžící v prohlížeči (mobil i PC).

**Hrát online:** https://jansevcik-ai.github.io/3d-arena/

## Struktura
- `index.html` – celá hra (HTML + CSS + JavaScript v jednom souboru, 3D grafika přes three.js r128 z CDN)
- `.nojekyll` – GitHub Pages servíruje soubory tak, jak jsou

## Zveřejnění
GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
Každá změna ve větvi `main` je za 1–2 minuty online.

## Verze
- **v2** (aktuální `index.html`) – skok, sprint 3×, dvakrát větší mapa s novou čtvrtí (Pizzerie, Úkryt, Army shop, Kamuflant, Bertík, Autosalon), coiny, inventář a 10 nových zbraní, řízení aut, boss každou 5. vlnu, poklady v popelnicích, minimapa. Coiny, zbraně a koupená auta se ukládají mezi hrami (v prohlížeči daného zařízení).
- `verze/honzik-v1.html` – původní hra, jak ji Honzík vytvořil na mobilu (beze změn). Hratelná na https://jansevcik-ai.github.io/3d-arena/verze/honzik-v1.html

## Co ve hře je (v3)
- **Mapa** 2× větší: na jihu park s rybníkem, člunem a dětským hřištěm, rodinné domy, benzinka a Motorohlík; na severu sídliště, stadion a nemocnice. Okružní silnice kolem města, posouvací minimapa, velká mapa (M).
- **Lidé** mají vlasy a obličej, zdraví tě (klepnutí nebo akce PROMLUVIT). **Zvířata**: psi, kočky, králíci, kachny.
- **Práce v pizzerii** (1 coin/min + spropitné), **rozvozové mise** (pizza, nákupy) s dodávkami.
- **Motorohlík**: 4 motorky na prodej. **Auta**: sedan, hatchback, SUV, taxi, sporťáky; auta z provozu jdou ukrást.
- **Banka**: vykradení přivolá policii, za její poražení +20 coinů. Auta v provozu hráče jen odhodí, život neberou.
- **Army shop**: 18 zbraní. **Autorádio** se 3 vlastními písničkami (syntezátor).
- **Obloha**: přechody barev, slunce, měsíc, hvězdy jen v noci, mraky.
- **Policie** po vykradení banky honí hráče po celé mapě (auta i pěšáci, 3 vlny posil); schovat se jde v Úkrytu nebo doma.
- **Telefony** (oprava telefonu prstem, koupě mobilu – šéfové volají s prací) a **Květinářství** (rozvoz květin).
- **Můj dům** u parku: postel (přeskočí noc), sprcha s vodou, posilovna (síla = víc života), parkoviště.

## Grafika
- **Hlavní hra** má realistickou grafiku: textury Poly Haven (CC0) ve složce `assets/tex/`, odrazy oblohy, 3D modely zbraní s rukama, tvarovaná auta, automatickou kvalitu (Auto / Nízká / Střední / Vysoká).
- `verze/v2-jednoducha-grafika.html` – stejná hra s jednoduchou grafikou pro slabé telefony.
- Srovnání: `verze/srovnani-realismus.jpg`, zbraně: `verze/zbrane-realismus.jpg`.

## Plán (zaparkováno)
- **Multiplayer – fáze 1 „Město kamarádů“:** jméno hráče na začátku, kód místnosti, hráči se ve městě vidí (jmenovky, auta). Bez chatu. Technicky Firebase Realtime Database (bezplatný tarif).
- Později: fáze 2 – společné vlny a boss.
