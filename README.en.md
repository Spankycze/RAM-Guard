<p align="center">
  <a href="README.md"><strong>🇨🇿 Čeština</strong></a>
</p>

<p align="center">
  <a href="docs/images/ram-guard-overview.png"><img src="docs/images/ram-guard-overview.png" alt="RAM Guard — Overview" width="100%" /></a>
</p>

<h1 align="center">RAM Guard &amp; Kick Flow</h1>

<p align="center">
  <strong>Smart browser memory protection for Windows · Kick Flow Full HD &amp; Liquid Glass HUD</strong>
</p>

## Links

| What | Where |
| :--- | :--- |
| **Kick Flow for Chrome / Edge / Brave** | [Chrome Web Store](https://chromewebstore.google.com/detail/modakjonpcmicbboecohlhbdifikgfgh) |
| **Kick Flow for Firefox** | [Mozilla Add-ons](https://addons.mozilla.org/cs/firefox/addon/kick-flow-kick/) |
| **RAM Guard Desktop (Windows)** | [GitHub Releases](https://github.com/Spankycze/RAM-Guard/releases/latest) |
| **Changelog** | [CHANGELOG.md](CHANGELOG.md) |
| **Privacy policy** | [PRIVACY.md](PRIVACY.md) |

## Overview

**RAM Guard** monitors browser memory usage on Windows without putting an active stream or an unfinished form to sleep. The separate **Kick Flow** add-on for Kick.com is available in the browser stores.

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

## Privacy and performance

- **100 % local operation:** no telemetry, no token collection and no silent browser profile modifications. Details are in the privacy policy.
- **Low overhead:** blocking IPC without polling loops, DOM cache and GPU-composited animations respecting `prefers-reduced-motion`.
