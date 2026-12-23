<div align="center">

[🇨🇿 Čeština](README.md) · **🇬🇧 English**

# RAM Guard &amp; Kick Flow

**Smart browser memory protection for Windows**  
Native Rust runtime · Tauri Dark Glass UI · Kick Flow Full HD &amp; Liquid Glass HUD

<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
<img src="https://img.shields.io/badge/Rust-native-B7410E?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/Tauri-Dark%20Glass-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri" />
<img src="https://img.shields.io/badge/Local-100%25-22C55E?style=for-the-badge&logo=shield&logoColor=white" alt="100% local" />

<br /><br />

[<img src="https://img.shields.io/badge/Download-RAM%20Guard-22C55E?style=for-the-badge&logo=github&logoColor=white" alt="Download RAM Guard" />](https://github.com/Spankycze/RAM-Guard/releases/latest)
[<img src="https://img.shields.io/badge/Chrome%20Web%20Store-Kick%20Flow-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Kick Flow on Chrome Web Store" />](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh)
[<img src="https://img.shields.io/badge/Mozilla%20Add--ons-Kick%20Flow-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Kick Flow on Mozilla Add-ons" />](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/)

<br /><br />

<img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/total?style=for-the-badge&label=Total%20downloads&logo=github&logoColor=white&color=2563EB" alt="Total downloads" />
<img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/latest/total?style=for-the-badge&label=Latest%20release&logo=github&logoColor=white&color=0EA5E9" alt="Latest release downloads" />
<img src="https://img.shields.io/github/v/release/Spankycze/RAM-Guard?style=for-the-badge&label=Version&logo=github&logoColor=white&color=22C55E" alt="Latest version" />

</div>

---

## ✨ Overview

**RAM Guard** monitors browser memory usage on Windows without putting an active stream or an unfinished form to sleep. The separate **Kick Flow** add-on for Kick.com is available in the browser stores.

> **Calm performance, zero compromises.** No telemetry, no browser profile changes — just local memory management and a clean dark UI.

<table>
  <tr>
    <td align="center" width="33%">🛡️<br /><strong>Memory protection</strong><br /><sub>Watches browsers without sleeping streams or forms</sub></td>
    <td align="center" width="33%">⚡<br /><strong>Native Rust + Tauri</strong><br /><sub>Fast runtime and dark glass with minimal overhead</sub></td>
    <td align="center" width="33%">🔒<br /><strong>100% local</strong><br /><sub>No telemetry and no browser profile changes</sub></td>
  </tr>
</table>

## 🖼️ Interface preview

<p align="center">
  <img src="docs/images/ram-guard-overview.png" alt="RAM Guard — Overview" width="100%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-tweaks.png" alt="RAM Guard — Browser tweaks" width="49%" />
  <img src="docs/images/ram-guard-adblock.png" alt="RAM Guard — Ad blocking" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-browsers.png" alt="RAM Guard — Browsers" width="49%" />
  <img src="docs/images/ram-guard-settings.png" alt="RAM Guard — Settings" width="49%" />
</p>

## 🚀 Key features

| | Module | What it does |
| :---: | :--- | :--- |
| 🛡️ | **RAM Guard Desktop** | Native Rust runtime + Tauri Dark Glass UI (4 themes: Crimson, Aurora, Emerald, Violet), safe browser memory management, protection shields, browser tweaks and optional ad blocking via Windows HOSTS (380 domains + AI suggestions). |
| 📊 | **Kick Flow — Liquid Glass bar** | Translucent bar below the player (`FULL HD · viewers · chat activity · FPS · latency`) matched to the RAM Guard theme; individual metrics can be turned off. |
| ⚡ | **Kick Flow — GPU Saver & themes** | GPU Saver switches off demanding effects in one click (ambient canvases, blur, marquee animations and theme glow). Themes: Crimson, Aurora, Emerald, Violet, iOS 27 Liquid Glass, GTA 6 / Vice City, AMOLED black and more. |
| 🎁 | **Kick Flow — Rewards & Level** | Automatic claiming of daily rewards and Kick Drops, streak/chest/collectible card overview, reset countdown and time-to-next-level estimate. |
| 🎬 | **Kick Flow — Player** | 1080p60 / MAX quality lock, frozen video recovery, jump to live (`Shift + L`), audio-only mode, per-channel volume memory and player cleanup. |
| 💬 | **Kick Flow — Chat & community** | Compact mode, old chat cleanup, animated emote protection, mod actions, @ mentions, copypastas, GIF picker (Tenor / Giphy), optional image previews, polls, predictions, clips and favourite channels. |
| 🎵 | **Kick Flow — Audio & Shazam** | Volume boost 100–300 %, equalizer and now-playing song recognition right from the bar — Shazam without an API token, optionally AudD with your own token. |

## 🔒 Privacy and performance

- **100 % local operation** — no telemetry, no token collection and no silent browser profile modifications.
- **Low overhead** — blocking IPC without polling loops, DOM cache and GPU-composited animations respecting `prefers-reduced-motion`.

---

<div align="center">

### 📚 Documentation

[Changelog](CHANGELOG.md) · [Privacy policy](PRIVACY.md)

<sub>RAM Guard &amp; Kick Flow · Windows · Rust + Tauri</sub>

</div>
