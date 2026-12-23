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
- **Army shop**: 18 zbraní. **Autorádio** se 7 vlastními písničkami (syntezátor).
- **Obloha**: přechody barev, slunce, měsíc, hvězdy jen v noci, mraky.
- **Policie** po vykradení banky honí hráče po celé mapě (auta i pěšáci, 3 vlny posil); schovat se jde v Úkrytu nebo doma.
- **Telefony** (oprava telefonu prstem, koupě mobilu – šéfové volají s prací) a **Květinářství** (rozvoz květin).
- **Můj dům** u parku: postel (přeskočí noc), sprcha s vodou, posilovna (síla = víc života), parkoviště.
- **v4 – velká mapa**: město je 3× delší (sever–jih). Na severu **les** s ohništěm, **rozhlednou** a srnkami, na jihu **velký park s jezerem**, **kemp** se stany a karavany a další rodinné domy.
- **Rozhledna** v lese: dole tlačítko VYLÉZT NA ROZHLEDNU (výstup po točitých schodech), nahoře výhled na celé město, DALEKOHLED přiblíží, uprostřed SLÉZT DOLŮ.
- **Sprcha s animací**: ZAPNOUT SPRCHU → OSPRCHOVAT SE (postavička se sama umyje, pěna, pak vyleze). Po 3 dnech a 3 nocích bez sprchy hra napíše „Musíš se osprchovat!“, kolem tebe je zelený smrad, lidé říkají „Fuj“ a navigace tě vede domů.
- **Práce s nákladákem**: Sklad Arena (na okraji lesa u severní silnice). PRÁCE: ROZVOZ NÁKLADÁKEM → navigace k obchodu → VYSKLÁDAT (postavička 20 s sama nosí bedny na hromadu) → prodavač poděkuje a zaplatí 15 ● → nákladák sám odjede po silnicích do skladu a zaparkuje.
- **Místa na procházku**: Naučná stezka v lese (5 cedulí o zvířatech, za přečtení coiny), Studánka (napít se = plný život), Lanová lávka mezi stromy (postavička sama vyleze a přejde), Ptačí pozorovatelna u jezera (dalekohled na labutě).
- **Nová obchodní ulice na východě** (mapa rozšířená o 48 m): **Pekárna** a **Cukrárna** (jídlo, zmrzlina zrychlí), **Zverimex** – mazlíček (pejsek Ťapka, kočička Micka, králíček Ušák) chodí všude s tebou a uloží se. Parkoviště nákladáků s druhým nákladákem a fotbalové hřiště.
- **Animace spaní a posilování**: postavička si lehne do postele, zhasne se a ráno vstane; při posilování zvedá činky (kamera zepředu).
- **Navigace s modrou trasou**: po zvolení cíle se v malé i velké mapě nakreslí modrá čára po silnicích až do cíle; když sjedeš z trasy, přepočítá se („Přepočítávám trasu…“).
- **Ptačí rybník** (mapa rozšířená o dalších 48 m na východ): dřevěná lávka přes rybník (PŘEJÍT LÁVKU), uprostřed NAKRMIT PTÁČKA – ptáček přiletí, krouží, sedne na ruku a zobe (kamera z boku). Kachny a labuť.
- **Krmení ve Zverimexu** (pro ptáčky, psy, kočky, králíky). Mazlíčka je potřeba krmit: po 1 dni má hlad, po 2 dnech a 2 nocích „Běž nakrmit mazlíčka, nebo ti do večera umře!“, jinak večer umře a je potřeba koupit nového.
- **Módní butik**: 32 kusů oblečení (trička, mikiny, bundy, kalhoty, boty, kšiltovky, kulichy, brýle, batohy). Co koupíš, máš hned na sobě (vidět v pohledu zezadu / zepředu), věci ve skříni jde znovu obléknout nebo sundat; ukládá se.
- **CD Shop**: 26 cédéček s vlastními písničkami (syntezátor), poslechový koutek na vyzkoušení. **Přehrávač CD doma** – pusť si koupená cédéčka.
- **Holičství** (mezi Cukrárnou a Módním butikem): 30 účesů za 3 coiny (ježek, číro, afro, dredy, mikádo, culíky, cop, drdůlky…). Animace stříhání v křesle, padající vlasy; účes, který už jsi měl, je znovu zdarma. Ukládá se.
- **Režim majitele** (jen na jednom zařízení): ve všech obchodech je všechno zdarma, benzín taky. Zapne se jednou tajným odkazem `?majitel=…`, vypne odkazem `?majitel=off`. Kód není v tomhle souboru.
- Na mobilu se obrazovka už nepřibližuje dvojitým ťuknutím ani prsty.
- **Jezero**: 3 mola, 6 lodí k řízení (motorové čluny, rychlý člun, šlapadlo, plachetnice, vodní skútr) a 3 projížďkové lodě s kapitánem; labutě a kachny.
- **Plavání**: do jezera se dá skočit, SKOK = plavat nahoru, koukni dolů a jdi = potápění. Pod vodou ukazatel dechu – po 15 s se utopíš.
- **Pohledy** (tlačítko POHLED / klávesa V): očima, zezadu (celá postavička), zepředu (obličej).
- **Motorka**: tlačítko ZADNÍ KOLO (klávesa G) – 10 s jízdy po zadním kole.
- **Benzín**: při jízdě ukazatel nádrže. Natankovat za 2 coiny jde na Benzince (klávesa B / tlačítko TANKOVAT), a když dojde jinde, přivezou kanystr (taky 2 coiny). Šlapadlo a plachetnice jedou bez benzínu.
- **Výbuchy aut**: raketomet, granátomet a plazmový kanón auto v provozu (i policejní) zničí – výbuch, kouř a auto zmizí. Pistole auto nezničí.
- **Rádio**: 7 vlastních písniček. **Banka je lehčí** (méně policistů, slabší střelba, schovat se stačí 4 s).
- **Hezčí lidé** (účesy, brýle, vousy, batohy, sukně, bundy, oči s bělmem) a **auta** (kola s paprsky, maska chladiče, měkký stín pod autem).

## Grafika
- **Hlavní hra** má realistickou grafiku: textury Poly Haven (CC0) ve složce `assets/tex/`, odrazy oblohy, 3D modely zbraní s rukama, tvarovaná auta, automatickou kvalitu (Auto / Nízká / Střední / Vysoká).
- `verze/v2-jednoducha-grafika.html` – stejná hra s jednoduchou grafikou pro slabé telefony.
- Srovnání: `verze/srovnani-realismus.jpg`, zbraně: `verze/zbrane-realismus.jpg`, novinky v4: `verze/novinky-v4.jpg`.

## Plán (zaparkováno)
- **Multiplayer – fáze 1 „Město kamarádů“:** jméno hráče na začátku, kód místnosti, hráči se ve městě vidí (jmenovky, auta). Bez chatu. Technicky Firebase Realtime Database (bezplatný tarif).
- Později: fáze 2 – společné vlny a boss.
