<p align="center">
  <a href="docs/images/ram-guard-overview.png"><img src="docs/images/ram-guard-overview.png" alt="RAM Guard — Přehled / Overview" width="100%" /></a>
</p>

<h1 align="center">RAM Guard &amp; Kick Flow</h1>

<p align="center">
  <a href="#cestina"><strong>🇨🇿 Čeština</strong></a> ·
  <a href="#english"><strong>🇬🇧 English</strong></a>
</p>

<p align="center">
  <strong>Chytrá ochrana paměti prohlížečů pro Windows · Kick Flow Full HD &amp; Liquid Glass HUD</strong>
</p>

<p align="center">
  <a href="https://github.com/Spankycze/RAM-Guard/releases/latest">
    <img src="https://img.shields.io/github/v/release/Spankycze/RAM-Guard?style=for-the-badge&label=St%C3%A1hnout&logo=github&logoColor=white&color=22C55E" alt="Stáhnout nejnovější vydání RAM Guard" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Chrome%20%7C%20Edge%20%7C%20Brave-MV3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome MV3" />
</p>

<p align="center">
  <a href="https://github.com/Spankycze/RAM-Guard/releases">
    <img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/total?style=for-the-badge&label=Sta%C5%BEen%C3%AD&logo=github&logoColor=white&color=2563EB" alt="Celkem stažení RAM Guard" />
  </a>
  <a href="https://github.com/Spankycze/RAM-Guard/releases/latest">
    <img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/latest/total?style=for-the-badge&label=Nejnov%C4%9Bj%C5%A1%C3%AD%20vyd%C3%A1n%C3%AD&logo=github&logoColor=white&color=0EA5E9" alt="Stažení nejnovějšího vydání RAM Guard" />
  </a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh">
    <img src="https://img.shields.io/badge/Chrome%20Web%20Store-Kick%20Flow-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Kick Flow v Chrome Web Store" />
  </a>
  <a href="https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/">
    <img src="https://img.shields.io/amo/v/kick-flow-kick?style=for-the-badge&label=Kick%20Flow%20na%20AMO&logo=firefoxbrowser&logoColor=white&color=FF7139" alt="Kick Flow na Mozilla Add-ons" />
  </a>
  <a href="https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/">
    <img src="https://img.shields.io/amo/users/kick-flow-kick?style=for-the-badge&label=U%C5%BEivatel%C3%A9&logo=firefoxbrowser&logoColor=white&color=22C55E" alt="Počet uživatelů Kick Flow na Mozilla Add-ons" />
  </a>
</p>

---

<a id="cestina"></a>

## Přehled

**RAM Guard** hlídá spotřebu paměti prohlížečů na Windows, aniž by uspal běžící stream nebo rozpracovaný formulář. Součástí vydání je také doplněk **Kick Flow** pro Kick.com — k dispozici v Chrome Web Store i na Mozilla Add-ons.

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

### Kick Flow

<p align="center">
  <a href="docs/images/kick-flow-marquee.png"><img src="docs/images/kick-flow-marquee.png" alt="Kick Flow — Více z Kicku, méně zátěže" width="100%" /></a>
</p>
<p align="center">
  <img src="docs/images/kick-flow-panel.png" alt="Kick Flow — panel nástrojů a denní odměny" width="49%" />
  <img src="docs/images/kick-flow-settings.png" alt="Kick Flow — nastavení a motivy" width="49%" />
</p>
<p align="center">
  <img src="docs/images/kick-flow-bar.png" alt="Kick Flow — lišta pod videem" width="49%" />
  <img src="docs/images/kick-flow-shazam.png" alt="Kick Flow — rozpoznávání skladeb přes Shazam" width="49%" />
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

## Instalace

### 1. Desktop aplikace (Windows)
1. Stáhni **`RAM_Guard_Setup.exe`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Spusť instalátor — bez zásahu do profilů prohlížečů, přihlášení ani certifikátů.

### 2. Doplňky Kick Flow do prohlížeče

<p align="center">
  <a href="https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh">
    <img src="https://img.shields.io/badge/Chrome%20Web%20Store-P%C5%99idat%20do%20Chrome-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Přidat Kick Flow do Chrome" />
  </a>
  <a href="https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/">
    <img src="https://img.shields.io/badge/Mozilla%20Add--ons-P%C5%99idat%20do%20Firefoxu-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Přidat Kick Flow do Firefoxu" />
  </a>
</p>

#### Chrome / Edge / Brave
1. Otevři [**Kick Flow – Kick v Chrome Web Store**](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) a klikni na **Přidat do Chrome**. Aktualizace řeší obchod automaticky.

> [!NOTE]
> Alternativa: ruční instalace jako rozbalený doplněk (režim pro vývojáře). **Nemaž ani nepřesouvej složku `Kick-Flow-Chrome`** — zůstává i po restartu prohlížeče.

2. Stáhni **`Kick-Flow_Chrome_Addon.zip`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
3. Vytvoř trvalou složku, např. `C:\Rozsireni\Kick-Flow-Chrome`, a **do ní** rozbal obsah ZIPu tak, aby v ní přímo ležel `manifest.json` (ne o úroveň hlouběji). Po instalaci RAM Guard můžeš použít i složku `Desktop\RAM Guard\ChromeExtension_KICK_Kick-Flow`.
4. Otevři `chrome://extensions` (Edge `edge://extensions`, Brave `brave://extensions`), zapni **Režim pro vývojáře**, klikni na **Načíst rozbalené** a vyber složku `Kick-Flow-Chrome` (nebo `ChromeExtension_KICK_Kick-Flow`).
5. Po aktualizaci ZIPu přepiš soubory ve stejné složce a v `chrome://extensions` klikni u doplňku na **Reload** (ikona kruhové šipky), potom obnov stránku Kicku.

#### Firefox (Mozilla Add-ons)
1. Otevři [**Kick Flow – Kick na Mozilla Add-ons**](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) a klikni na **Přidat do Firefoxu**.
2. Firefox doplněk automaticky aktualizuje.

## Odkazy

| Co | Kde |
| :--- | :--- |
| **Kick Flow pro Chrome / Edge / Brave** | [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) |
| **Kick Flow pro Firefox** | [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) |
| **RAM Guard Desktop (Windows)** | [GitHub Releases](https://github.com/Spankycze/RAM-Guard/releases/latest) |
| **Ruční ZIP pro Chrome** | [`Kick-Flow_Chrome_Addon.zip`](https://github.com/Spankycze/RAM-Guard/releases/latest) |
| **Historie změn** | [CHANGELOG.md](CHANGELOG.md) |
| **Zásady ochrany osobních údajů** | [PRIVACY.md](PRIVACY.md) |

## Soukromí a výkon

- **100 % lokální běh:** žádná telemetrie, žádný sběr tokenů ani tiché úpravy profilů prohlížečů. Podrobnosti v [zásadách ochrany osobních údajů](PRIVACY.md).
- **Nízká režie:** blokující IPC bez polling smyček, DOM cache a GPU-kompozitované animace respektující `prefers-reduced-motion`.

## Stažení a historie

Instalační balíček RAM Guard, doplněk Kick Flow pro Chrome a SHA-256 součty najdeš v [**Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest). Kick Flow pro Chrome / Edge / Brave je v [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh), pro Firefox na [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/). Poslední změny sleduje [CHANGELOG.md](CHANGELOG.md).

---

<a id="english"></a>

<p align="center">
  <a href="#cestina"><strong>🇨🇿 Čeština</strong></a> ·
  <a href="#english"><strong>🇬🇧 English</strong></a>
</p>

# 🇬🇧 RAM Guard &amp; Kick Flow

**Smart browser memory protection for Windows · Kick Flow Full HD & Liquid Glass HUD**

[Download the latest RAM Guard release](https://github.com/Spankycze/RAM-Guard/releases/latest) · [Kick Flow for Chrome / Edge / Brave on Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) · [Kick Flow for Firefox on Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/)

## Overview

**RAM Guard** monitors browser memory usage on Windows without putting an active stream or an unfinished form to sleep. The release also includes the **Kick Flow** add-on for Kick.com — available on both Chrome Web Store and Mozilla Add-ons.

## Interface preview

### RAM Guard Desktop

<p align="center">
  <img src="docs/images/ram-guard-tweaks.png" alt="RAM Guard — Browser tweaks" width="49%" />
  <img src="docs/images/ram-guard-adblock.png" alt="RAM Guard — Ad blocking" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-settings.png" alt="RAM Guard — Settings" width="49%" />
  <img src="docs/images/ram-guard-browsers.png" alt="RAM Guard — Browsers" width="49%" />
</p>

### Kick Flow

<p align="center">
  <a href="docs/images/kick-flow-marquee.png"><img src="docs/images/kick-flow-marquee.png" alt="Kick Flow — More from Kick, less overhead" width="100%" /></a>
</p>
<p align="center">
  <img src="docs/images/kick-flow-panel.png" alt="Kick Flow — toolbar panel and daily rewards" width="49%" />
  <img src="docs/images/kick-flow-settings.png" alt="Kick Flow — settings and themes" width="49%" />
</p>
<p align="center">
  <img src="docs/images/kick-flow-bar.png" alt="Kick Flow — stream stats bar" width="49%" />
  <img src="docs/images/kick-flow-shazam.png" alt="Kick Flow — Shazam song recognition" width="49%" />
</p>

## Key features

| Module | What it does |
| :--- | :--- |
| **RAM Guard Desktop** | Native Rust runtime + Tauri Dark Glass UI (4 themes: Crimson, Aurora, Emerald, Violet), safe browser memory management, protection shields, browser tweaks and optional ad blocking via Windows HOSTS (380 domains + AI suggestions). |
| **Kick Flow — Liquid Glass bar** | Translucent bar below the player (`FULL HD · viewers · chat activity · FPS · latency`) matched to the RAM Guard theme; individual metrics can be turned off. |
| **Kick Flow — GPU Saver & themes** | GPU Saver switches off demanding effects in one click (ambient canvases, blur, marquee animations and theme glow). Themes: Crimson, Aurora, Emerald, Violet, iOS 27 Liquid Glass, GTA 6 / Vice City, AMOLED black and more. |
| **Kick Flow — Rewards & Level** | Automatic claiming of daily rewards and Kick Drops, streak/chest/collectible card overview, reset countdown and time-to-next-level estimate. |
| **Kick Flow — Player** | 1080p60 / MAX quality lock, frozen video recovery, jump to live (`Shift + L`), audio-only mode, per-channel volume memory and player cleanup. |
| **Kick Flow — Chat & community** | Compact mode, old chat cleanup, animated emote protection, mod actions, @ mentions, copypastas, GIF picker (Tenor / Giphy), optional image previews, polls, predictions, clips and favourite channels. |
| **Kick Flow — Audio & Shazam** | Volume boost 100–300 %, equalizer and now-playing song recognition right from the bar — Shazam without an API token, optionally AudD with your own token. |

## Installation

### 1. Desktop app (Windows)
1. Download **`RAM_Guard_Setup.exe`** from [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Run the installer — it does not touch browser profiles, sign-ins or certificates.

### 2. Kick Flow browser add-ons

<p align="center">
  <a href="https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh">
    <img src="https://img.shields.io/badge/Chrome%20Web%20Store-Add%20to%20Chrome-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Add Kick Flow to Chrome" />
  </a>
  <a href="https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/">
    <img src="https://img.shields.io/badge/Mozilla%20Add--ons-Add%20to%20Firefox-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Add Kick Flow to Firefox" />
  </a>
</p>

#### Chrome / Edge / Brave
1. Open [**Kick Flow – Kick in the Chrome Web Store**](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) and click **Add to Chrome**. The store handles updates automatically.

> [!NOTE]
> Alternative: manual install as an unpacked add-on (developer mode). **Do not delete or move the `Kick-Flow-Chrome` folder** — it must stay in place across browser restarts.

2. Download **`Kick-Flow_Chrome_Addon.zip`** from [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
3. Create a permanent folder, e.g. `C:\Extensions\Kick-Flow-Chrome`, and extract the ZIP **into it** so `manifest.json` is directly inside that folder (not nested one level deeper). After installing RAM Guard you can also use `Desktop\RAM Guard\ChromeExtension_KICK_Kick-Flow`.
4. Open `chrome://extensions` (Edge `edge://extensions`, Brave `brave://extensions`), enable **Developer mode**, click **Load unpacked** and select the `Kick-Flow-Chrome` folder (or `ChromeExtension_KICK_Kick-Flow`).
5. After updating the ZIP, overwrite the files in the same folder, click **Reload** (circular arrow) on the extension in `chrome://extensions`, then refresh the Kick page.

#### Firefox (Mozilla Add-ons)
1. Open [**Kick Flow – Kick on Mozilla Add-ons**](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) and click **Add to Firefox**.
2. Firefox updates the add-on automatically.

## Links

| What | Where |
| :--- | :--- |
| **Kick Flow for Chrome / Edge / Brave** | [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) |
| **Kick Flow for Firefox** | [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) |
| **RAM Guard Desktop (Windows)** | [GitHub Releases](https://github.com/Spankycze/RAM-Guard/releases/latest) |
| **Manual Chrome ZIP** | [`Kick-Flow_Chrome_Addon.zip`](https://github.com/Spankycze/RAM-Guard/releases/latest) |
| **Changelog** | [CHANGELOG.md](CHANGELOG.md) |
| **Privacy policy** | [PRIVACY.md](PRIVACY.md) |

## Privacy and performance

- **100 % local operation:** no telemetry, no token collection and no silent browser profile modifications. See the [privacy policy](PRIVACY.md) for details.
- **Low overhead:** blocking IPC without polling loops, DOM cache and GPU-composited animations respecting `prefers-reduced-motion`.

## Downloads and history

The RAM Guard installer, Kick Flow add-on for Chrome and SHA-256 checksums are available in [**Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest). Kick Flow for Chrome / Edge / Brave is on the [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh), for Firefox on [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/). Recent changes are tracked in [CHANGELOG.md](CHANGELOG.md).
