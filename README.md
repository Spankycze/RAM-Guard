<div align="center">

**🇨🇿 Čeština** · [🇬🇧 English](README.en.md)

# RAM Guard &amp; Kick Flow

**Chytrá ochrana paměti prohlížečů pro Windows**  
Nativní Rust runtime · Tauri Dark Glass UI · Kick Flow Full HD &amp; Liquid Glass HUD

<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
<img src="https://img.shields.io/badge/Rust-native-B7410E?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/Tauri-Dark%20Glass-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri" />
<img src="https://img.shields.io/badge/Lok%C3%A1ln%C3%AD-100%25-22C55E?style=for-the-badge&logo=shield&logoColor=white" alt="100 % lokálně" />

<br /><br />

[<img src="https://img.shields.io/badge/St%C3%A1hnout-RAM%20Guard-22C55E?style=for-the-badge&logo=github&logoColor=white" alt="Stáhnout RAM Guard" />](https://github.com/Spankycze/RAM-Guard/releases/latest)
[<img src="https://img.shields.io/badge/Chrome%20Web%20Store-Kick%20Flow-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Kick Flow v Chrome Web Store" />](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh)
[<img src="https://img.shields.io/badge/Mozilla%20Add--ons-Kick%20Flow-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Kick Flow na Mozilla Add-ons" />](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/)

<br /><br />

<img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/total?style=for-the-badge&label=Sta%C5%BEen%C3%AD%20celkem&logo=github&logoColor=white&color=2563EB" alt="Celkem stažení" />
<img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/latest/total?style=for-the-badge&label=Posledn%C3%AD%20vyd%C3%A1n%C3%AD&logo=github&logoColor=white&color=0EA5E9" alt="Stažení posledního vydání" />
<img src="https://img.shields.io/github/v/release/Spankycze/RAM-Guard?style=for-the-badge&label=Verze&logo=github&logoColor=white&color=22C55E" alt="Nejnovější verze" />

</div>

---

## ✨ Přehled

**RAM Guard** hlídá spotřebu paměti prohlížečů na Windows, aniž by uspal běžící stream nebo rozpracovaný formulář. Samostatný doplněk **Kick Flow** pro Kick.com je dostupný v obchodech prohlížečů.

> **Klidný výkon bez kompromisů.** Žádná telemetrie, žádné zásahy do profilů prohlížečů — jen lokální správa paměti a přehledné tmavé UI.

<table>
  <tr>
    <td align="center" width="33%">🛡️<br /><strong>Ochrana paměti</strong><br /><sub>Hlídá prohlížeče bez uspání streamu či formulářů</sub></td>
    <td align="center" width="33%">⚡<br /><strong>Nativní Rust + Tauri</strong><br /><sub>Rychlý runtime a tmavé sklo bez zbytečné režie</sub></td>
    <td align="center" width="33%">🔒<br /><strong>100 % lokálně</strong><br /><sub>Žádná telemetrie ani zásahy do profilů</sub></td>
  </tr>
</table>

## 🖼️ Ukázka rozhraní

<p align="center">
  <img src="docs/images/ram-guard-overview.png" alt="RAM Guard — Přehled" width="100%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-tweaks.png" alt="RAM Guard — Tweaky prohlížečů" width="49%" />
  <img src="docs/images/ram-guard-adblock.png" alt="RAM Guard — Blokování reklam" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-browsers.png" alt="RAM Guard — Prohlížeče" width="49%" />
  <img src="docs/images/ram-guard-settings.png" alt="RAM Guard — Nastavení" width="49%" />
</p>

## 🚀 Hlavní funkce

| | Modul | Co umí |
| :---: | :--- | :--- |
| 🛡️ | **RAM Guard Desktop** | Nativní Rust runtime + Tauri Dark Glass UI (4 motivy: Karmín, Aurora, Smaragd, Fialová), bezpečná správa paměti prohlížečů, ochranné štíty, tweaky prohlížečů a volitelné blokování reklam přes Windows HOSTS (380 domén + AI návrhy). |
| 📊 | **Kick Flow — Liquid Glass lišta** | Průsvitná lišta pod přehrávačem (`FULL HD · diváci · aktivita chatu · FPS · latence`) sladěná s motivem RAM Guard; jednotlivé metriky lze vypnout. |
| ⚡ | **Kick Flow — GPU Optimalizace & motivy** | GPU Saver jedním klikem vypne náročné efekty (ambient canvasy, rozostření, marquee animace i dekorativní záři motivů). Motivy: Karmín, Aurora, Smaragd, Fialová, iOS 27 Liquid Glass, GTA 6 / Vice City, AMOLED black a další. |
| 🎁 | **Kick Flow — Odměny & Level** | Automatické vyzvedávání denních odměn a Kick Drops, přehled streaku, beden a sběratelských karet, odpočet resetu a odhad času do dalšího levelu. |
| 🎬 | **Kick Flow — Přehrávač** | Zámek 1080p60 / MAX kvality, obnova zamrzlého videa, skok na živě (`Shift + L`), režim pouze zvuku, paměť hlasitosti kanálů a úklid přehrávače. |
| 💬 | **Kick Flow — Chat & komunita** | Kompaktní režim, úklid starého chatu, ochrana animovaných emotů, moderátorské akce, @ zmínky, copypasty, GIF picker (Tenor / Giphy), volitelné náhledy obrázků, ankety, predikce, klipy a oblíbené kanály. |
| 🎵 | **Kick Flow — Zvuk & Shazam** | Zesílení zvuku 100–300 %, ekvalizér a rozpoznání právě hrající skladby přímo z lišty — přes Shazam bez API tokenu, volitelně i přes AudD s vlastním tokenem. |

## 🔒 Soukromí a výkon

- **100 % lokální běh** — žádná telemetrie, žádný sběr tokenů ani tiché úpravy profilů prohlížečů.
- **Nízká režie** — blokující IPC bez polling smyček, DOM cache a GPU-kompozitované animace respektující `prefers-reduced-motion`.

---

<div align="center">

### 📚 Dokumentace

[Historie změn](CHANGELOG.md) · [Zásady ochrany osobních údajů](PRIVACY.md)

<sub>RAM Guard &amp; Kick Flow · Windows · Rust + Tauri</sub>

</div>
