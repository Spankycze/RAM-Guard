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

**RAM Guard** hlídá spotřebu paměti prohlížečů na Windows, aniž by uspal běžící stream nebo rozpracovaný formulář. Součástí vydání je také doplněk **Kick Flow** pro Kick.com.

## Ukázka rozhraní

Skutečné snímky aplikace RAM Guard 14.5.134:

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
| **RAM Guard Desktop** | Nativní Rust runtime + Tauri Dark Glass UI (4 motivy: Karmín, Aurora, Smaragd, Fialová), bezpečná správa paměti prohlížečů, ochranné štíty, tweaky prohlížečů a volitelné blokování reklam přes Windows HOSTS (378 domén + AI návrhy). |
| **Kick Flow — Liquid Glass lišta** | Průsvitná lišta pod přehrávačem (`FULL HD · diváci · aktivita chatu · FPS · latence`) sladěná s motivem RAM Guard. |
| **Kick Flow — Odměny & Level** | Automatické vyzvedávání denních odměn a Kick Drops, odpočet resetu a odhad času do dalšího levelu. |
| **Kick Flow — Přehrávač & Chat** | Zámek 1080p60 / MAX, obnova zamrzlého videa, skok na živě (`Shift + L`), zesílení zvuku (100–300 %), zmínky, mod feed a úklid chatu. |

## Instalace

### 1. Desktop aplikace (Windows)
1. Stáhni **`RAM_Guard_Setup.exe`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Spusť instalátor — bez zásahu do profilů prohlížečů, přihlášení ani certifikátů.

### 2. Doplněk Kick Flow do prohlížeče

#### Firefox (doporučeno)
1. Otevři [**Kick Flow – Kick na Mozilla Add-ons**](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) a klikni na **Přidat do Firefoxu**.
2. Firefox doplněk automaticky aktualizuje.

#### Chrome / Edge / Brave
> [!NOTE]
> Kick Flow pro Chrome / Edge / Brave zatím není v Chrome Web Store, instaluje se ručně jako rozbalený doplněk (režim pro vývojáře). **Nemaž ani nepřesouvej složku `Kick-Flow-Chrome`** — zůstává i po restartu prohlížeče.

1. Stáhni **`Kick-Flow_Chrome_Addon.zip`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Vytvoř trvalou složku, např. `C:\Rozsireni\Kick-Flow-Chrome`, a **do ní** rozbal obsah ZIPu tak, aby v ní přímo ležel `manifest.json` (ne o úroveň hlouběji). Po instalaci RAM Guard můžeš použít i složku `Desktop\RAM Guard\ChromeExtension_KICK_Kick-Flow`.
3. Otevři `chrome://extensions` (Edge `edge://extensions`, Brave `brave://extensions`), zapni **Režim pro vývojáře**, klikni na **Načíst rozbalené** a vyber složku `Kick-Flow-Chrome` (nebo `ChromeExtension_KICK_Kick-Flow`).
4. Po aktualizaci ZIPu přepiš soubory ve stejné složce a v `chrome://extensions` klikni u doplňku na **Reload** (ikona kruhové šipky), potom obnov stránku Kicku.

## Soukromí a výkon

- **100 % lokální běh:** žádná telemetrie, žádný sběr tokenů ani tiché úpravy profilů prohlížečů.
- **Nízká režie:** blokující IPC bez polling smyček, DOM cache a GPU-kompozitované animace respektující `prefers-reduced-motion`.

## Stažení a historie

Instalační balíček RAM Guard, doplněk Kick Flow pro Chrome a SHA-256 součty najdeš v [**Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest). Kick Flow pro Firefox se instaluje z [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/). Poslední změny sleduje [CHANGELOG.md](CHANGELOG.md).

---

<a id="english"></a>

<p align="center">
  <a href="#cestina"><strong>🇨🇿 Čeština</strong></a> ·
  <a href="#english"><strong>🇬🇧 English</strong></a>
</p>

# 🇬🇧 RAM Guard &amp; Kick Flow

**Smart browser memory protection for Windows · Kick Flow Full HD & Liquid Glass HUD**

[Download the latest RAM Guard release](https://github.com/Spankycze/RAM-Guard/releases/latest) · [Kick Flow for Firefox on Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/)

## Overview

**RAM Guard** monitors browser memory usage on Windows without putting an active stream or an unfinished form to sleep. The release also includes the **Kick Flow** add-on for Kick.com.

## Interface preview

Real screenshots of RAM Guard 14.5.134:

<p align="center">
  <img src="docs/images/ram-guard-tweaks.png" alt="RAM Guard — Browser tweaks" width="49%" />
  <img src="docs/images/ram-guard-adblock.png" alt="RAM Guard — Ad blocking" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-settings.png" alt="RAM Guard — Settings" width="49%" />
  <img src="docs/images/ram-guard-browsers.png" alt="RAM Guard — Browsers" width="49%" />
</p>

## Key features

| Module | What it does |
| :--- | :--- |
| **RAM Guard Desktop** | Native Rust runtime + Tauri Dark Glass UI (4 themes: Crimson, Aurora, Emerald, Violet), safe browser memory management, protection shields, browser tweaks and optional ad blocking via Windows HOSTS (378 domains + AI suggestions). |
| **Kick Flow — Liquid Glass bar** | Translucent bar below the player (`FULL HD · viewers · chat activity · FPS · latency`) matched to the RAM Guard theme. |
| **Kick Flow — Rewards & Level** | Automatic claiming of daily rewards and Kick Drops, reset countdown and time-to-next-level estimate. |
| **Kick Flow — Player & Chat** | 1080p60 / MAX lock, frozen video recovery, jump to live (`Shift + L`), volume boost (100–300 %), mentions, mod feed and chat cleanup. |

## Installation

### 1. Desktop app (Windows)
1. Download **`RAM_Guard_Setup.exe`** from [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Run the installer — it does not touch browser profiles, sign-ins or certificates.

### 2. Kick Flow browser add-on

#### Firefox (recommended)
1. Open [**Kick Flow – Kick on Mozilla Add-ons**](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) and click **Add to Firefox**.
2. Firefox updates the add-on automatically.

#### Chrome / Edge / Brave
> [!NOTE]
> Kick Flow for Chrome / Edge / Brave is not in the Chrome Web Store yet and is installed manually as an unpacked add-on (developer mode). **Do not delete or move the `Kick-Flow-Chrome` folder** — it must stay in place across browser restarts.

1. Download **`Kick-Flow_Chrome_Addon.zip`** from [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Create a permanent folder, e.g. `C:\Extensions\Kick-Flow-Chrome`, and extract the ZIP **into it** so `manifest.json` is directly inside that folder (not nested one level deeper). After installing RAM Guard you can also use `Desktop\RAM Guard\ChromeExtension_KICK_Kick-Flow`.
3. Open `chrome://extensions` (Edge `edge://extensions`, Brave `brave://extensions`), enable **Developer mode**, click **Load unpacked** and select the `Kick-Flow-Chrome` folder (or `ChromeExtension_KICK_Kick-Flow`).
4. After updating the ZIP, overwrite the files in the same folder, click **Reload** (circular arrow) on the extension in `chrome://extensions`, then refresh the Kick page.

## Privacy and performance

- **100 % local operation:** no telemetry, no token collection and no silent browser profile modifications.
- **Low overhead:** blocking IPC without polling loops, DOM cache and GPU-composited animations respecting `prefers-reduced-motion`.

## Downloads and history

The RAM Guard installer, Kick Flow add-on for Chrome and SHA-256 checksums are available in [**Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest). Kick Flow for Firefox is installed from [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/). Recent changes are tracked in [CHANGELOG.md](CHANGELOG.md).
