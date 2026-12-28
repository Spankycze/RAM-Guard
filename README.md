<div align="center">

**🇨🇿 Čeština** · [🇬🇧 English](README.en.md)

# RAM Guard &amp; Kick Flow

**Chytrá ochrana paměti prohlížečů pro Windows**  
Nativní Rust runtime · Rune Liquid Glass UI · Kick Flow Full HD &amp; Liquid Glass HUD

<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
<img src="https://img.shields.io/badge/Rust-native-B7410E?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/Rune-Liquid%20Glass-8D7CF7?style=for-the-badge&logo=rust&logoColor=white" alt="Rune" />
<img src="https://img.shields.io/badge/Lok%C3%A1ln%C3%AD-100%25-22C55E?style=for-the-badge&logo=shield&logoColor=white" alt="100 % lokální" />

<br /><br />

[<img src="https://img.shields.io/badge/St%C3%A1hnout-RAM%20Guard-22C55E?style=for-the-badge&logo=github&logoColor=white" alt="Stáhnout RAM Guard" />](https://github.com/Spankycze/RAM-Guard/releases/latest)
[<img src="https://img.shields.io/badge/Chrome%20Web%20Store-Kick%20Flow-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Kick Flow v Chrome Web Store" />](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh)
[<img src="https://img.shields.io/badge/Mozilla%20Add--ons-Kick%20Flow-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Kick Flow na Mozilla Add-ons" />](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/)

<br /><br />

<img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/total?style=for-the-badge&label=Sta%C5%BEen%C3%AD%20celkem&logo=github&logoColor=white&color=2563EB" alt="Celkem stažení" />
<img src="https://img.shields.io/github/v/release/Spankycze/RAM-Guard?style=for-the-badge&label=Verze&logo=github&logoColor=white&color=22C55E" alt="Nejnovější verze" />

</div>

---

## Přehled

**RAM Guard** hlídá spotřebu paměti prohlížečů na Windows, aniž by uspal běžící stream nebo rozpracovaný formulář. Samostatný doplněk **RAM Guard - ChatGPT** přidává panel, Automatické pokračování a Chat Booster přímo do ChatGPT a **Kick Flow** pro Kick.com je dostupný v obchodech prohlížečů.

Od verze **14.5.237** má RAM Guard zcela předělané **Rune Liquid Glass UI** ve stylu **Smooth**: plovoucí skleněný sidebar (220 px), pill navigaci, stavové chipy, spodní status dock a mléčné karty. Okno je skutečně průhledné se zaoblenými rohy (30 px) a na Windows 11 rozostřuje skutečný obsah za sklem; k dispozici je **10 obrazovek**, **6 motivů** (Karmín, Aurora, Smaragd, Fialová, Světlá, Automatický), **4 režimy skla** (Sklo, Černé sklo, Mat, Tmavé) a **4 jazyky** (CS / EN / DE / SK).

> **Klidný výkon bez kompromisů.** Žádná telemetrie, žádné zásahy do profilů prohlížečů – jen lokální správa paměti a přehledné tmavé sklo.

## Ukázka rozhraní

<p align="center">
  <img src="docs/images/ram-guard-overview.png" alt="RAM Guard – Přehled" width="100%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-settings.png" alt="RAM Guard – Nastavení" width="49%" />
  <img src="docs/images/ram-guard-optimize.png" alt="RAM Guard – Optimalizace" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-browsers.png" alt="RAM Guard – Prohlížeče" width="49%" />
  <img src="docs/images/ram-guard-tweaks.png" alt="RAM Guard – Tweaky" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-protection.png" alt="RAM Guard – Ochrana" width="100%" />
</p>

## Hlavní funkce

| Modul | Co umí |
| :--- | :--- |
| **RAM Guard Desktop** | Nativní Rust runtime + Rune Liquid Glass UI s průhledným sklem, 4 motivy, 4 režimy skla a 4 jazyky. Bezpečná správa paměti prohlížečů, ochranné štíty, tweaky prohlížečů, přehled paměti, procesů, doplňků a optimalizace. |
| **RAM Guard - ChatGPT** | Doplněk pro ChatGPT: rychlý panel, Automatické pokračování, Chat Booster a optimalizace výkonu chatu. |
| **Kick Flow - Liquid Glass lišta** | Průsvitná lišta pod přehrávačem (FULL HD · diváci · aktivita chatu · FPS · latence); jednotlivé metriky lze vypnout. |
| **Kick Flow - GPU Optimalizace (GPU Saver)** | GPU Saver jedním klikem vypne náročné efekty (dekorativní animace, rozostření, marquee). Kick Flow ponechává výchozí vzhled Kicku. |
| **Kick Flow - Odměny &amp; Level** | Automatické vyzvedávání denních odměn a Kick Drops, přehled streaku, beden a sběratelských karet, odpočet resetu a odhad času do dalšího levelu. |
| **Kick Flow - Přehled a rychlý panel** | Rychlý panel v popupu, přehled statistik, VOD a klipů, správce funkcí a nastavení přímo z lišty. |
| **Kick Flow - Player Toolkit &amp; přehrávač** | Zámek 1080p60 / MAX kvality, obnova zamrzlého videa, skok na živé (Shift + L), režim pouze zvuku, paměť hlasitosti kanálů a úklid přehrávače. |
| **Kick Flow - Chat &amp; komunita** | Kompaktní režim, úklid starého chatu, ochrana animovaných emotů, moderátorské akce, @ zmínky, copypasty, volitelné náhledy obrázků a odkazů, ankety, predikce, klipy, oblíbené kanály, volitelné BTTV/FFZ emotikony, Chat Watchdog a překlad zpráv. |
| **Kick Flow - Zvuk &amp; Shazam** | Zesílení zvuku 100–300 %, ekvalizér a rozpoznání právě hrající skladby přímo z lišty – přes Shazam bez API tokenu, volitelně i přes AudD s vlastním tokenem. |

## Co je nového ve verzi 14.5.236

- **Smooth redesign Rune UI:** plovoucí skleněný sidebar, pill navigace, horní lišta se stavovými chipy, spodní status dock, mléčné karty s jemným odleskem a přepracované obrazovky Přehled, Nastavení a Optimalizace.
- **Skutečně průhledné sklo:** průhledné okno se zaoblenými rohy (30 px) bez vnějšího DWM rámečku; Sklo, Černé sklo i Mat používají Windows 11 HostBackdropBrush rozostření bez tmavého WinUI tónování, Mat/Tmavé aurora pozadí používá barvy aktivního motivu.
- **Polish podle GlassKit &amp; Motion:** vícevrstvé spéculární rámečky, jemný horní odlesk karet, pružinový pohyb přepínačů a čitelnější podložení karet, sidebaru a chipů.
- **Světlý motiv a pohodlnější okna:** nový 5. motiv Světlá, minimální velikost okna 1180×760 a scrollovatelné stránky při menší výšce.
- **Sjednocení verzí:** UI, runtime, instalátor, shared doplňky i Kick Flow jsou na **14.5.237**.
- **Kick Flow 14.5.237:** stejné funkce jako 14.5.236 (viz níže), verze sjednocena. volitelné BTTV/FFZ emotikony, Chat Watchdog, kontrola a náhled odkazů, překlad zpráv, Player Toolkit, VOD a klipy, rychlý panel v popupu a další optimalizace a opravy.

## Soukromí a výkon

- **100 % lokální běh** – žádná telemetrie, žádné sbírání tokenů ani tiché úpravy profilů prohlížečů.
- **Nízká režie** – nativní Rust runtime, blokující IPC bez polling smyček, DOM cache a GPU-kompozitované animace respektující omezený pohyb.
- **Bez automatických zásahů** – doplňky se do prohlížečů neinstalují samy; stahují se z oficiálních obchodů nebo z přiložených balíčků.

## Instalace

1. Stáhni **`RAM_Guard_Setup.exe`** z [nejnovějšího vydání](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Spusť instalátor a postupuj podle průvodce. Instalace nezasahuje do profilů prohlížečů.
3. Kick Flow nainstaluj z [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) nebo [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/).

---

<div align="center">

### Dokumentace

[Historie změn](CHANGELOG.md) · [Zásady ochrany osobních údajů](PRIVACY.md) · [GitHub Releases](https://github.com/Spankycze/RAM-Guard/releases)

<sub>RAM Guard &amp; Kick Flow · Windows · Rust + Rune</sub>

</div>
