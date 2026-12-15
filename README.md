<p align="center">
  <img src="docs/images/ram-guard-hero.jpg" alt="RAM Guard & Kick Flow — Hero Banner" width="100%" />
</p>

<h1 align="center">RAM Guard &amp; Kick Flow</h1>

<p align="center">
  <strong>Chytrá ochrana paměti prohlížečů pro Windows · Kick Flow Full HD &amp; iOS 27 Liquid Glass HUD</strong>
</p>

<p align="center">
  <a href="https://github.com/Spankycze/RAM-Guard/releases/latest">
    <img src="https://img.shields.io/badge/St%C3%A1hnout-v14.5.107%20(Releases)-22C55E?style=for-the-badge&logo=github&logoColor=white" alt="Stáhnout v14.5.107" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Chrome%20%7C%20Edge%20%7C%20Brave-MV3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome MV3" />
  <img src="https://img.shields.io/badge/Firefox-XPI-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firefox XPI" />
</p>

---

## Přehled

**RAM Guard** hlídá spotřebu paměti prohlížečů na Windows, aniž by kdykoliv uspal běžící stream nebo rozpracovaný formulář. Součástí vydání je také lehký doplněk pro Kick.com:

- **RAM Guard Desktop (Windows)** — nativní Rust runtime s Halo Dark rozhraním a bezpečnou správou paměti prohlížečů bez zásahu do profilů, přihlášení ani certifikátů.
- **Kick Flow (Kick.com)** — čistá **iOS 27 Liquid Glass** lišta pod streamem (`FULL HD · diváci · píšících · FPS · latence`), zámek Full HD (1080p60), automatické vyzvedávání denních odměn a Kick Drops, odhad času do dalšího levelu, zesílení zvuku (100–300 %), audio-only režim, snímky a rychlé klipy.

<p align="center">
  <img src="docs/images/kick-flow-showcase.jpg" alt="RAM Guard & Kick Flow — Přehled funkcí" width="100%" />
</p>

---

## Hlavní funkce

| Modul | Co umí |
| :--- | :--- |
| **RAM Guard Desktop** | Nativní Rust runtime pro Windows, Halo Dark rozhraní, bezpečná správa paměti prohlížečů bez zásahu do profilů, přihlášení ani certifikátů. |
| **Kick Flow — Liquid Glass lišta** | Průsvitná skleněná lišta pod přehrávačem s ostrým bílým písmem, zeleným `FULL HD` štítkem, diváky, aktivitou chatu, FPS a živou latencí. |
| **Kick Flow — Odměny & Level** | Automatické vyzvedávání připravených denních odměn a Kick Drops, správný odpočet do dalšího resetu a živý odhad času do dalšího Kick levelu. |
| **Kick Flow — Přehrávač & Chat** | Zámek nejvyšší kvality (1080p60 / MAX), opatrná obnova zamrzlého videa, skok na živě (`Shift + L`), zesílení zvuku, zmínky, mod feed, copypasty a úklid chatu. |

---

## Instalace

### 1. Desktop aplikace (Windows)
1. Stáhni si **`RAM_Guard_Setup.exe`** z [**nejnovějšího vydání (GitHub Releases)**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Spusť instalátor — nainstaluje RAM Guard bez nutnosti upravovat profily prohlížečů.

---

### 2. Instalace doplňku Kick Flow do prohlížeče

> [!WARNING]
> **Důležité upozornění k nepodepsaným / neschváleným doplňkům (čti před instalací!):**
>
> Dokud není doplněk oficiálně schválený a podepsaný v obchodech **Chrome Web Store** a **Mozilla Add-ons (AMO)**:
> - **Ve standardním Firefoxu** se doplněk načítá přes `about:debugging` jako **dočasný doplněk** — **po každém zavření Firefoxu se automaticky smaže** a při příštím spuštění ho musíš načíst znovu.
> - **V Chrome / Edge / Brave** rozbalený doplněk v režimu pro vývojáře **zůstává i po restartu prohlížeče**, ale **nesmíš smazat ani přesunout složku `Kick-Flow-Chrome`**, ze které jsi ho načetl (a prohlížeč může při startu občas zobrazit upozornění na vývojářská rozšíření).

#### Google Chrome / Microsoft Edge / Brave
1. Stáhni **`Kick-Flow_Chrome_Addon.zip`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest) a rozbal ho na pevné místo na disku (např. `C:\Rozsireni\Kick-Flow-Chrome`). **Rozbalenou složku po instalaci nemaž ani nepřesouvej.**
2. Otevři v prohlížeči adresu:
   - Chrome / Brave: `chrome://extensions`
   - Edge: `edge://extensions`
3. Vpravo nahoře zapni **Režim pro vývojáře** (*Developer mode*).
4. Klikni na **Načíst rozbalené** (*Load unpacked*) a vyber rozbalenou složku `Kick-Flow-Chrome`.
5. Hotovo — připni si ikonu do lišty a obnov otevřenou stránku Kick.com.

#### Mozilla Firefox (běžná verze — dočasné načtení)
1. Stáhni **`Kick-Flow_Firefox_Addon.xpi`** z [**GitHub Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Otevři ve Firefoxu adresu `about:debugging#/runtime/this-firefox`.
3. Klikni na **Načíst dočasný doplněk…** (*Load Temporary Add-on…*).
4. Vyber stažený soubor `Kick-Flow_Firefox_Addon.xpi`.

> [!TIP]
> **Jak mít doplněk ve Firefoxu nastálo i před schválením na AMO:**
> V běžném Firefoxu Mozilla blokuje trvalou instalaci nepodepsaných `.xpi`. Pokud nechceš doplněk načítat po každém spuštění znovu, můžeš použít **Firefox Developer Edition** nebo **Firefox Nightly**, otevřít `about:config`, nastavit `xpinstall.signatures.required` na `false` a pak `.xpi` jednoduše přetáhnout do okna prohlížeče.

---

## Soukromí a bezpečnost

- **100 % lokální běh:** žádná telemetrie, žádný sběr tokenů ani odesílání dat třetím stranám.
- **Žádné tiché úpravy prohlížeče:** instalátor nikdy sám nevkládá doplňky do profilů, nerestartuje prohlížeč a nemění certifikáty.
- **Výkon na prvním místě:** nulové zbytečné smyčky na pozadí, GPU-kompozitované animace respektující `prefers-reduced-motion` a izolace layoutu (`contain: layout style`) proti zpomalování živých streamů.

---

## Stažení

Všechny oficiální instalační soubory a kontrolní SHA-256 součty najdeš v sekci [**Releases**](https://github.com/Spankycze/RAM-Guard/releases/latest).
