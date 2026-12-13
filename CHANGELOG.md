# Changelog — RAM Guard & Kick Flow

## v14.5.83 (2026-12-14)
- **Zásadní posílení sekce Ochrana:**
  - Nové štíty: detekce únosu **Proxy / PAC skriptu**, detekce **IFEO Debugger únosu prohlížečů** (Chrome/Firefox/Edge/Opera/Brave), detekce podezřelých **LOLBin skriptů** (`mshta`, `wscript`, `cscript`, `regsvr32`) a read-only kontrola stavu **Windows Defender (reálný čas)**.
  - Zesílené stávající štíty: **Vzdálené ladění (DevTools)** nově hlídá Chrome, Edge, Brave i Opera; kontrola **Stažených souborů** nově chytá i rizikové skripty (`.vbs`, `.js`, `.hta`, `.ps1`, `.bat`, `.cmd`, `.lnk`, `.iso`), **dvojité přípony** (např. `.pdf.exe`) a prověřuje až 24 souborů (limit nálezů zvýšen ze 6 na 12).
  - Nové **Skóre štítu (0–100 %)**, 6 přehledných dlaždic stavu a okamžité akce **„Hloubková kontrola“** a **„Potvrdit baseline doplňků“**.
- **Oprava běhu po instalaci:** po aktualizaci se RAM Guard spouští odpojeně mimo Job Object shellu (`Shell.Application`), takže nová verze zůstává běžet v oznamovací oblasti bez nutnosti ručního spouštění.

## v14.5.82 (2026-12-14)
- **Oprava scrollování v Tauri UI:** doplněno `min-height: 0` a `grid-template-rows: minmax(0, 1fr)` na `.glass-shell` / `.main-area` / `.content-scroll`, takže dlouhé seznamy (např. všech 36+ zjištěných doplňků, procesy, tweaky) jdou plynule srolovat až dolů.
- **Seznam doplňků:** zvýšen IPC limit zobrazených doplňků ze 40 na 200.

## v14.5.81 (2026-12-14)
- **Stabilita reclaim jádra:** odstraněn poslední `.expect()` v `policy.rs` (náhrada za bezpečný jednoduchý lookup bez rizika pádu daemona).
- **Plynulost Tauri UI:** doplněna `renderSig` diff-cache i pro mřížku inventáře doplňků (`ext-inventory-grid`), aby se při pollingu nic nepřepisovalo beze změny.
- **Release automatizace:** `devtools/release-github.ps1` nově automaticky synchronizuje `README.md` a `CHANGELOG.md` přes GitHub Contents API (bez pushování zdrojového kódu).

## v14.5.80 (2026-12-14)
- **Nižší zátěž CPU/DOM v Tauri UI:** přidána hlavička `ETag` / `304 Not Modified` pro `GET /api/state` (UI nepřekresluje DOM beze změny) a samostatný lehký endpoint `GET /api/updater` pro 200ms sledování stahování aktualizace.
- **Kick build brána:** přidána automatická kontrola parity v `devtools/build-kick.py`, aby se složené soubory a jejich `part-*.js` nemohly rozejít; srovnán 1bajtový drift v `kick_more.js`.
- **Modulární Rust struktura:** rozděleny velké moduly `ipc` (`ipc/mod.rs` + `ipc/http.rs`) a `updater` (`updater/mod.rs` + `updater/crypto.rs`) při zachování 64/64 testů a 0 Clippy varování.

## v14.5.79 (2026-12-14)
- **Tauri UI:** opravena automatická tichá kontrola aktualizací při otevření/aktivaci okna (`send_action`).
- **Tauri UI:** při výpadku spojení s daemonem UI uchovává poslední známý stav a jasně zobrazí *„Daemon neodpovídá“* místo tichého přepnutí na ukázková data.
- **Výkon UI:** IPC příkazy `get_state` a `send_action` běží asynchronně (`spawn_blocking`), takže neblokují vykreslování okna.
- **Bezpečnost IPC:** token generovaný přes kryptografický generátor Windows (`BCryptGenRandom`), konstantní porovnání tokenu a kompletní čtení HTTP těla podle `Content-Length` (limit 64 KiB).
- **Bezpečnost updateru:** přepnuto ověření `SHA256SUMS.txt` do režimu fail-closed — bez platného kontrolního součtu z GitHubu se instalátor nespustí.
- **Kvalita kódu:** nulová varování `cargo clippy --all-targets -- -D warnings` v `rust-runtime` i `ui-tauri`.

## v14.5.77 (2026-12-13)
- Nové Tauri UI (Obsidian / Liquid / Frosted Glass) s 0 MB WebView2 na pozadí po zavření.
- Integrovaný GitHub Releases updater s ověřením SHA256 a nativním Win11 tray popupem.
- Vyčištění kódu a ověřené vydání instalátoru i doplňků pro Chrome a Firefox.
