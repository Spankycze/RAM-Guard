<div align="center">

[🇨🇿 Čeština](README.md) · **🇬🇧 English**

# RAM Guard &amp; Kick Flow

**Smart browser memory protection for Windows**  
Native Rust runtime · Rune Liquid Glass UI · Kick Flow Full HD &amp; Liquid Glass HUD

<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
<img src="https://img.shields.io/badge/Rust-native-B7410E?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/Rune-Liquid%20Glass-8D7CF7?style=for-the-badge&logo=rust&logoColor=white" alt="Rune" />
<img src="https://img.shields.io/badge/Local-100%25-22C55E?style=for-the-badge&logo=shield&logoColor=white" alt="100% local" />

<br /><br />

[<img src="https://img.shields.io/badge/Download-RAM%20Guard-22C55E?style=for-the-badge&logo=github&logoColor=white" alt="Download RAM Guard" />](https://github.com/Spankycze/RAM-Guard/releases/latest)
[<img src="https://img.shields.io/badge/Chrome%20Web%20Store-Kick%20Flow-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Kick Flow on Chrome Web Store" />](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh)
[<img src="https://img.shields.io/badge/Mozilla%20Add--ons-Kick%20Flow-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Kick Flow on Mozilla Add-ons" />](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/)

<br /><br />

<img src="https://img.shields.io/github/downloads/Spankycze/RAM-Guard/total?style=for-the-badge&label=Total%20downloads&logo=github&logoColor=white&color=2563EB" alt="Total downloads" />
<img src="https://img.shields.io/github/v/release/Spankycze/RAM-Guard?style=for-the-badge&label=Version&logo=github&logoColor=white&color=22C55E" alt="Latest version" />

</div>

---

## Overview

**RAM Guard** monitors browser memory usage on Windows without putting an active stream or an unfinished form to sleep. The separate **RAM Guard - ChatGPT** add-on brings a panel, Automatic continuation and Chat Booster right into ChatGPT, and **Kick Flow** for Kick.com is available in the browser stores.

Since version **14.5.237**, RAM Guard ships a completely redesigned **Rune Liquid Glass UI** in the **Smooth** style: a floating glass sidebar (220 px), pill navigation, status chips, a bottom status dock and milky cards. The window is genuinely transparent with rounded corners (30 px) and blurs the real content behind the glass on Windows 11; it includes **10 screens**, **6 themes** (Crimson, Aurora, Emerald, Violet, Light, Auto), **4 glass modes** (Glass, Black glass, Matte, Dark) and **4 languages** (CS / EN / DE / SK).

> **Calm performance, zero compromises.** No telemetry, no browser profile changes – just local memory management and a clean dark glass UI.

## Interface preview

<p align="center">
  <img src="docs/images/ram-guard-overview.png" alt="RAM Guard – Overview" width="100%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-settings.png" alt="RAM Guard – Settings" width="49%" />
  <img src="docs/images/ram-guard-optimize.png" alt="RAM Guard – Optimization" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-browsers.png" alt="RAM Guard – Browsers" width="49%" />
  <img src="docs/images/ram-guard-tweaks.png" alt="RAM Guard – Browser tweaks" width="49%" />
</p>
<p align="center">
  <img src="docs/images/ram-guard-protection.png" alt="RAM Guard – Protection" width="100%" />
</p>

## Key features

| Module | What it does |
| :--- | :--- |
| **RAM Guard Desktop** | Native Rust runtime + Rune Liquid Glass UI with transparent glass, 4 themes, 4 glass modes and 4 languages. Safe browser memory management, protection shields, browser tweaks, memory/process/extension overview and optimization. |
| **RAM Guard - ChatGPT** | ChatGPT add-on: quick panel, Automatic continuation, Chat Booster and chat performance optimizations. |
| **Kick Flow - Liquid Glass bar** | Translucent bar below the player (FULL HD · viewers · chat activity · FPS · latency); individual metrics can be turned off. |
| **Kick Flow - GPU Optimizer (GPU Saver)** | GPU Saver switches off demanding effects in one click (decorative animations, blur, marquee). Kick Flow keeps the default Kick appearance. |
| **Kick Flow - Rewards &amp; Level** | Automatic claiming of daily rewards and Kick Drops, streak/chest/collectible card overview, reset countdown and time-to-next-level estimate. |
| **Kick Flow - Overview &amp; quick panel** | Quick popup panel, statistics overview, VODs and clips, feature manager and settings right from the bar. |
| **Kick Flow - Player Toolkit &amp; player** | 1080p60 / MAX quality lock, frozen video recovery, jump to live (Shift + L), audio-only mode, per-channel volume memory and player cleanup. |
| **Kick Flow - Chat &amp; community** | Compact mode, old chat cleanup, animated emote protection, mod actions, @ mentions, copypastas, optional image/link previews, polls, predictions, clips, favourite channels, optional BTTV/FFZ emotes, Chat Watchdog and message translation. |
| **Kick Flow - Audio &amp; Shazam** | Volume boost 100–300 %, equalizer and now-playing song recognition right from the bar – Shazam without an API token, optionally AudD with your own token. |

## What's new in 14.5.236

- **Smooth Rune UI redesign:** floating glass sidebar, pill navigation, top bar with status chips, bottom status dock, milky cards with subtle glow and rebuilt Overview, Settings and Optimization screens.
- **Truly transparent glass:** transparent window with rounded corners (30 px) and no outer DWM frame; Glass, Black glass and Matte use Windows 11 HostBackdropBrush blur without the dark WinUI tint, and Matte/Dark aurora backgrounds follow the active theme colours.
- **GlassKit &amp; Motion polish:** layered specular rims, soft top card glow, spring switch knobs and more readable card/sidebar/chip backing.
- **Light theme &amp; roomier windows:** new 5th Light theme, minimum window size 1180×760 and scrollable pages at smaller heights.
- **Unified versions:** UI, runtime, installer, shared add-ons and Kick Flow are all on **14.5.237**.
- **Kick Flow 14.5.237:** same features as 14.5.236 (see below), version unified. optional BTTV/FFZ emotes, Chat Watchdog, link check and previews, message translation, Player Toolkit, VODs and clips, quick popup panel plus further optimizations and fixes.

## Privacy and performance

- **100 % local operation** – no telemetry, no token collection and no silent browser profile modifications.
- **Low overhead** – native Rust runtime, blocking IPC without polling loops, DOM cache and GPU-composited animations respecting reduced motion.
- **No automatic changes** – add-ons are never installed into browsers automatically; they come from official stores or bundled packages.

## Installation

1. Download **`RAM_Guard_Setup.exe`** from the [latest release](https://github.com/Spankycze/RAM-Guard/releases/latest).
2. Run the installer and follow the wizard. Installation does not touch browser profiles.
3. Install Kick Flow from [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) or [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/).

---

<div align="center">

### Documentation

[Changelog](CHANGELOG.md) · [Privacy policy](PRIVACY.md) · [GitHub Releases](https://github.com/Spankycze/RAM-Guard/releases)

<sub>RAM Guard &amp; Kick Flow · Windows · Rust + Rune</sub>

</div>
