# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

## v14.5.154 (2026-12-19)
- **Blerp auto-claim kompletně odstraněn:** zmizel jeho skript, vazby v manifestech, popupu, build/verify skriptech, náhledu i dokumentaci.
- **Kick chat observatory sjednoceny:** `kick_flow_plus`, `kick_settings`, `kick_more` a `kick_stats` sdílí jeden `MutationObserver` přes `__rgKickFeatureHub.chatObserver`; sdílený observer slučuje filter options, doručuje jen relevantní typy změn, podporuje `takeRecords()` a při skrytí karty se odpojí. Mention inbox (`mentionRows`, badge, status) se při SPA navigaci čistí.
- **Dokončené regresní opravy Kick mod feedu:** obnova po `pagehide`/`pageshow`, ochrana proti stale lookup race, čistý retry timer a reset backoffu po navázání spojení.
- **Rust daemon / IPC:** `StateStore` sleduje revizi stavu (roste po dropu write guardu) a `/api/state` cachuje serializovaný snapshot, dokud se revize nezmění; čerstvé `daemon_ram_bytes` se do cachovaného payloadu patchuje při každém požadavku.
- **Ověřeno:** node --check, Kick testy 71/71, verify-fast -Area Kick, verify-fast -Area UI, cargo check, cargo test 88/88, build-current, publish-current a GitHub release.

## v14.5.153 (2026-12-19)
- **GPU Optimalizace dokončena:** při zapnutém GPU Saveru se vypnou i animace tří obálek metrik (rozlišení, diváci, píšící); indikátor GPU Optimalizace zůstává animovaný podle zadání.
- **Kick Flow – moderátorský feed:** Pusher socket se otevírá jen na skutečné kanálové route (`/channel`) a viditelné kartě; skrytím karty se odpojí, po návratu znovu připojí, backoff se po navázání resetuje a na ne-kanálových cestách (home, browse, rewards…) se nic neopakuje.
- **Méně zbytečných wakeupů:** realtime latence se měří po 500 ms jen při skutečně hrajícím videu (pauza/idle přejde na 2 s a hraní ho okamžitě probudí); watch-time a badge v Kick Flow sdílí jeden 15s interval místo dvou a badge hledá jen v cached shadow loot/event uzlech.
- **RAM Guard UI:** stavové dotazování `/api/state` sníženo z 1200 na 2500 ms (akce, návrat viditelnosti a focus nadále obnovují okamžitě), čímž klesá počet serializací snapshotu a výpočtů ETag; přidán cílený regresní test.
- **Ověřeno:** node --check, Kick testy 58/58, verify-fast -Area Kick, verify-fast -Area UI, build-current.

## v14.5.152 (2026-12-18)
- **Kritická oprava zaseknutí na Kicku (Firefox warning „Kick Flow zpomaluje Firefox“):** `syncActivityVisibility()` kontroloval `isConnected`, takže když lišta ještě nebyla připojená k dokumentu (video se načítá / není vidět), přesouval dvě tlačítka v nekonečné microtask smyčce a zablokoval hlavní vlákno. Nyní kontroluje `parentElement === activity`, takže detached lišta zůstane stabilní. Přidán regresní test pro oba prohlížeče.
- **Ověřeno:** node --check, live Kick injection test (všechny skripty doběhnou, žádná smyčka), verify-fast -Area Kick, build-current a publish-current.

## v14.5.151 (2026-12-18)
- **GPU Optimalizace rozšířena:** pod GPU Saverem mizí i zbývající blur vrstvy (launcher, HUD, Kick Flow Plus panel, plovoucí tipy, denní bedna) a nahrazují se plným pozadím; v Kick Flow shadow UI se vypnou dekorativní animace, přechody a will-change (animovaný indikátor GPU Optimalizace zůstává). Na stránce se navíc vypnou will-change, inline backdrop-filter, dekorativní blur utility, fixed background motivů a pulzní animace skinů.
- **Výkon a opravy:** placeActivity nejdřív znovu použije ověřený viditelný přehrávač (žádné skenování všech video elementů každý telemetrický tick), resize/visualViewport jsou debouncované na 120 ms včetně ensureAttached; opraven sběr času sledování (15s interval se dřív nepočítal kvůli limitu 8 s), přidán timeout 20 s pro AudD rozpoznání a syncUi v Kick More respektuje fokus v shadow DOM.
- **Ověřeno:** node --check, layout/GPU test (blur none + animace none při GPU Saveru, zpět při vypnutí, společný střed lišty), verify-fast -Area Kick 44/44, build-current a publish-current.

## v14.5.150 (2026-12-18)
- **Kick Flow – zarovnání lišty pod videem:** položky lišty jsou v jedné flex řadě vertikálně vycentrované (display:inline-flex, align-items:center) a tlačítko GPU Optimalizace má stejnou výšku 28 px i padding jako Shazam – Nastavení, GPU Optimalizace i Shazam jsou přesně v jedné linii. Mezery mezi metrikami zůstaly zachované.
- **Ověřeno:** node --check, layout test (středy všech prvků lišty na stejné ose), verify-fast -Area Kick, build-current a publish-current.

## v14.5.149 (2026-12-18)
- **Kick Flow – GPU Optimalizace přímo v liště pod videem:** nové tlačítko v pořadí metriky → Nastavení → GPU Optimalizace → Shazam. Zapnuto = zelené zvýraznění s animovanou ikonou (rotující kruh + pulzující blesk), vypnuto = červené zvýraznění; tooltip hlásí „zapnuto/vypnuto – kliknutím …“ a stav se přepíná i v Nastavení → Vzhled. Respektuje prefers-reduced-motion.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

## v14.5.148 (2026-12-18)
- **Kick Flow – integrovaný GPU Saver:** v Nastavení → Vzhled je nový přepínač **Úspora GPU (GPU Saver)**, výchozí zapnuto. Vypne nativní Kick ambient canvasy, backdrop/progressive blur včetně pseudoelů, leaderboard marquee, dekorativní záři skinů Kick Flow (#rg-kick-ambient/#rg-kick-sunset/#rg-kick-ios) a backdrop-filter vlastních panelů/dialogů (nahrazeno plnějším pozadím). Vypnutím se původní vzhled vrátí.
- **Výkon a DOM:** cache metrik lišty bez opakovaných querySelectorů, observer reaguje jen na strukturální změny přímých dětí lišty místo každé změny textu metrik, v GPU Saver režimu vypnuto will-change ikon. Dříve odstraněné Ambient mode a Komba emotů zůstávají pryč.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

## v14.5.147 (2026-12-18)
- **Kick Flow – Shazam úplně vpravo:** v liště pod videem je pořadí metrik → Nastavení → Shazam; tlačítko Shazam je nyní poslední (nejvíc vpravo) v liště. Volba zobrazených metrik a otevírání dialogu nastavení fungují beze změny.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

## v14.5.146 (2026-12-18)
- **Kick Flow – Nastavení přímo v liště pod videem:** přibylo tlačítko „Nastavení“ s plynule rotujícím ozubeným kolečkem (respektuje omezený pohyb); otevírá dialog nastavení i bez otevřeného panelu K. Dialog jde rovnou na kategorii Statistiky.
- **Volba zobrazených metrik:** v Nastavení → Statistiky → Lišta pod videem lze zapnout/vypnout Rozlišení (FULL HD), Diváky, Píšící, FPS, Latence a Shazam. Volby se ukládají, oddělovače se přepočítají a lišta se znovu vycentruje.
- **Zjednodušení:** odstraněn Ambient mode (Kick ho má nativně) i náhodná bublina „Komba emotů“ (`collectibles… ×N`).
- **Nové logo KF:** místo K je v horním tlačítku, hlavičce panelu i v dialogu nastavení elegantní monogram KF.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

## v14.5.144 (2026-12-18)
- **Kick Flow – menší i Dárkové suby a ostatní akce u kanálu:** `Dárkové suby` (gift-sub-button) má stejně kompaktní 36px výšku, padding 0 10px, písmo 13px a ikonu 16px jako Odebírat; v akční skupině u kanálu se na 36×36 px zmenšily i ikonové akce (oznámení, sledování, další akce) a mezera mezi nimi. Tlačítko Odebírat zůstává 95×36 px i v icon-only stavu.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

