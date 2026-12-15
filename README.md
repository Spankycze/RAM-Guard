<p align="center">
  <img src="docs/images/ram-guard-hero.jpg" alt="RAM Guard & Kick Flow — Hero Banner" width="100%" />
</p>

<h1 align="center">RAM Guard &amp; Kick Flow</h1>

<p align="center">
  <strong>Chytrá ochrana paměti prohlížečů pro Windows · Kick Flow Full HD &amp; Liquid Glass HUD</strong>
</p>

<p align="center">
  <a href="https://github.com/Spankycze/RAM-Guard/releases/latest">
    <img src="https://img.shields.io/github/v/release/Spankycze/RAM-Guard?style=for-the-badge&label=St%C3%A1hnout&logo=github&logoColor=white&color=22C55E" alt="Stáhnout nejnovější vydání RAM Guard" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Chrome%20%7C%20Edge%20%7C%20Brave-MV3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome MV3" />
  <img src="https://img.shields.io/badge/Firefox-XPI-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firefox XPI" />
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

## Přehled

**RAM Guard** hlídá spotřebu paměti prohlížečů na Windows, aniž by uspal běžící stream nebo rozpracovaný formulář. Součástí vydání je také doplněk **Kick Flow** pro Kick.com.

<p align="center">
  <img src="docs/images/kick-flow-showcase.jpg" alt="RAM Guard & Kick Flow — Přehled funkcí" width="100%" />
</p>

## Hlavní funkce

| Modul | Co umí |
| :--- | :--- |
| **RAM Guard Desktop** | Nativní Rust runtime + Tauri Dark Glass UI (4 motivy: Karmín, Aurora, Smaragd, Fialová), bezpečná správa paměti prohlížečů, ochranné štíty, tweaky prohlížečů a volitelné blokování reklam přes Windows HOSTS (359 domén + AI návrhy). |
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

<details>
<summary>Ruční instalace XPI z GitHub Releases</summary>

1. Stáhni **`Kick-Flow_Firefox_Addon.xpi`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Otevři `about:debugging#/runtime/this-firefox` → **Načíst dočasný doplněk…** → vyber `.xpi`.
   - *Tip pro trvalou instalaci:* v **Firefox Developer Edition / Nightly** nastav v `about:config` `xpinstall.signatures.required = false` a `.xpi` přetáhni do okna.

</details>

#### Chrome / Edge / Brave
> [!NOTE]
> Kick Flow pro Chrome / Edge / Brave zatím není v Chrome Web Store, instaluje se ručně jako rozbalený doplněk. **Nemaž ani nepřesouvej složku `Kick-Flow-Chrome`** — zůstává i po restartu prohlížeče.

1. Stáhni **`Kick-Flow_Chrome_Addon.zip`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest) a rozbal ho na pevné místo (např. `C:\Rozsireni\Kick-Flow-Chrome`).
2. Otevři `chrome://extensions` (nebo `edge://extensions`), zapni **Režim pro vývojáře**, klikni na **Načíst rozbalené** a vyber složku `Kick-Flow-Chrome`.

## Soukromí a výkon

- **100 % lokální běh:** žádná telemetrie, žádný sběr tokenů ani tiché úpravy profilů prohlížečů.
- **Nízká režie:** blokující IPC bez polling smyček, DOM cache a GPU-kompozitované animace respektující `prefers-reduced-motion`.

## Stažení a historie

Instalační balíčky a SHA-256 součty najdeš v [**Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest). Poslední změny sleduje [CHANGELOG.md](CHANGELOG.md).
