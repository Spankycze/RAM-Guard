<p align="center">
  <a href="README.en.md"><strong>🇬🇧 English</strong></a>
</p>

<p align="center">
  <a href="docs/images/ram-guard-overview.png"><img src="docs/images/ram-guard-overview.png" alt="RAM Guard — Přehled" width="100%" /></a>
</p>

<h1 align="center">RAM Guard &amp; Kick Flow</h1>

<p align="center">
  <strong>Chytrá ochrana paměti prohlížečů pro Windows · Kick Flow Full HD &amp; Liquid Glass HUD</strong>
</p>

## Odkazy

| Co | Kde |
| :--- | :--- |
| **Kick Flow pro Chrome / Edge / Brave** | [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) |
| **Kick Flow pro Firefox** | [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) |
| **RAM Guard Desktop (Windows)** | [GitHub Releases](https://github.com/Spankycze/RAM-Guard/releases/latest) |
| **Historie změn** | [CHANGELOG.md](CHANGELOG.md) |
| **Zásady ochrany osobních údajů** | [PRIVACY.md](PRIVACY.md) |

## Přehled

**RAM Guard** hlídá spotřebu paměti prohlížečů na Windows, aniž by uspal běžící stream nebo rozpracovaný formulář. Samostatný doplněk **Kick Flow** pro Kick.com je k dispozici v obchodech prohlížečů.

## Ukázka rozhraní

### RAM Guard Desktop

<p align="center">
  <img src="docs/images/ram-guard-tweaks.png" alt="RAM Guard — Tweaky prohlížečů" width="49%" />
  <img src="docs/images/ram-guard-adblock.png" alt="RAM Guard — Blokování reklam" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-settings.png" alt="RAM Guard — Nastavení" width="49%" />
  <img src="docs/images/ram-guard-browsers.png" alt="RAM Guard — Prohlížeče" width="49%" />
</p>

## Hlavní funkce

| Modul | Co umí |
| :--- | :--- |
| **RAM Guard Desktop** | Nativní Rust runtime + Tauri Dark Glass UI (4 motivy: Karmín, Aurora, Smaragd, Fialová), bezpečná správa paměti prohlížečů, ochranné štíty, tweaky prohlížečů a volitelné blokování reklam přes Windows HOSTS (380 domén + AI návrhy). |
| **Kick Flow — Liquid Glass lišta** | Průsvitná lišta pod přehrávačem (`FULL HD · diváci · aktivita chatu · FPS · latence`) sladěná s motivem RAM Guard; jednotlivé metriky lze vypnout. |
| **Kick Flow — GPU Optimalizace & motivy** | GPU Saver jedním klikem vypne náročné efekty (ambient canvasy, rozostření, marquee animace i dekorativní záři motivů). Motivy: Karmín, Aurora, Smaragd, Fialová, iOS 27 Liquid Glass, GTA 6 / Vice City, AMOLED black a další. |
| **Kick Flow — Odměny & Level** | Automatické vyzvedávání denních odměn a Kick Drops, přehled streaku, beden a sběratelských karet, odpočet resetu a odhad času do dalšího levelu. |
| **Kick Flow — Přehrávač** | Zámek 1080p60 / MAX kvality, obnova zamrzlého videa, skok na živě (`Shift + L`), režim pouze zvuku, paměť hlasitosti kanálů a úklid přehrávače. |
| **Kick Flow — Chat & komunita** | Kompaktní režim, úklid starého chatu, ochrana animovaných emotů, moderátorské akce, @ zmínky, copypasty, GIF picker (Tenor / Giphy), volitelné náhledy obrázků, ankety, predikce, klipy a oblíbené kanály. |
| **Kick Flow — Zvuk & Shazam** | Zesílení zvuku 100–300 %, ekvalizér a rozpoznání právě hrající skladby přímo z lišty — přes Shazam bez API tokenu, volitelně i přes AudD s vlastním tokenem. |

## Soukromí a výkon

- **100 % lokální běh:** žádná telemetrie, žádný sběr tokenů ani tiché úpravy profilů prohlížečů. Podrobnosti jsou v zásadách ochrany osobních údajů.
- **Nízká režie:** blokující IPC bez polling smyček, DOM cache a GPU-kompozitované animace respektující `prefers-reduced-motion`.
