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

## Grafika
- **Hlavní hra** má realistickou grafiku: textury Poly Haven (CC0) ve složce `assets/tex/`, odrazy oblohy, 3D modely zbraní s rukama, tvarovaná auta, automatickou kvalitu (Auto / Nízká / Střední / Vysoká).
- `verze/v2-jednoducha-grafika.html` – stejná hra s jednoduchou grafikou pro slabé telefony.
- Srovnání: `verze/srovnani-realismus.jpg`, zbraně: `verze/zbrane-realismus.jpg`.

## Plán (zaparkováno)
- **Multiplayer – fáze 1 „Město kamarádů“:** jméno hráče na začátku, kód místnosti, hráči se ve městě vidí (jmenovky, auta). Bez chatu. Technicky Firebase Realtime Database (bezplatný tarif).
- Později: fáze 2 – společné vlny a boss.
