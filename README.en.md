<div align="center">

[🇨🇿 Čeština](README.md) · **🇬🇧 English**

<img src="docs/images/ram-guard-overview.png" alt="RAM Guard — Overview" width="100%" />

# RAM Guard &amp; Kick Flow

**Smart browser memory protection for Windows**  
Native Rust runtime · Tauri Dark Glass UI · Kick Flow Full HD &amp; Liquid Glass HUD

<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
<img src="https://img.shields.io/badge/Rust-native-B7410E?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/Tauri-Dark%20Glass-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri" />

<br /><br />

[<img src="https://img.shields.io/badge/Download-RAM%20Guard-22C55E?style=for-the-badge&logo=github&logoColor=white" alt="Download RAM Guard" />](https://github.com/Spankycze/RAM-Guard/releases/latest)
[<img src="https://img.shields.io/badge/Chrome%20Web%20Store-Kick%20Flow-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Kick Flow on Chrome Web Store" />](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh)
[<img src="https://img.shields.io/badge/Mozilla%20Add--ons-Kick%20Flow-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Kick Flow on Mozilla Add-ons" />](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/)

</div>

---

## ✨ Overview

**RAM Guard** monitors browser memory usage on Windows without putting an active stream or an unfinished form to sleep. The separate **Kick Flow** add-on for Kick.com is available in the browser stores.

> **Calm performance, zero compromises.** No telemetry, no browser profile changes — just local memory management and a clean dark UI.

## 🖼️ Interface preview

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
