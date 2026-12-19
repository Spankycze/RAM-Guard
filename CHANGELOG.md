# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

## v14.5.160 (2026-12-19)
- **Kick Flow – výrazné motivy a Metro 2039 pozadí:** všechny motivy nyní dostávají plnohodnotné celostránkové pozadí podle své palety, jemné akcentní zabarvení hlavičky, navigace a postranního panelu a sjednocené orámování dialogů a menu. Metro 2039 má vlastní statickou scénu: podzemní tunelové pruhy, jantarové lampy, tmavé ocelové plochy a tři linky metra se stanicemi (jantarová, rezavá, toxicky zelená) překryté v režimu screen, bez animací kvůli GPU Saveru. Karta motivu i paleta zůstávají synchronizované v `kick_quality.js` i `kick_settings.js`.
- **Ověřeno:** node --check (Kick zdroje), kick-drops-network-guard.test.cjs 83/83 (Chrome+Firefox, včetně testů všech motivů, Metro pozadí a čištění vrstev), verify-fast -Area Kick, build-current.ps1 a publish-current.ps1.

## v14.5.159 (2026-12-19)
- **Kick Flow – nové téma Metro 2039:** ve Vzhledu Kicku přibylo téma Metro 2039 – podzemní ocel, jantarová světla (`#ffb000`) a rezavý akcent (`#ff5a36`) na tmavém tunelovém pozadí. Stejná paleta je v `kick_quality.js` i `kick_settings.js`, karta je v nabídce motivů, aplikace jde přes tokeny Kicku a přidává jen statické pozadí bez animované ambientní vrstvy (šetrné ke GPU Saveru).
- **Kick Flow – další optimalizace chatu:** Kick Flow Plus při zapnutých zmínkách a vypnutých náhledech obrázků už neprohledává odkazy `a[href]` kvůli signature; text zprávy čte jednou na změněný řádek a předává ho mention kontrole.
- **Ověřeno:** node --check (Kick zdroje), kick-drops-network-guard.test.cjs 81/81 (Chrome+Firefox, včetně testů Metro 2039 a mention-only optimalizace), verify-fast -Area Kick, build-current.ps1 a publish-current.ps1.

## v14.5.158 (2026-12-19)
- **Kick Flow – chytré řízení chat observeru a scanů (DOM engine):** sdílený chat `MutationObserver` v `__rgKickFeatureHub` nyní filtruje mutace jednou na dávku pro všechny odběratele: ignoruje vlastní dekorace (`.rg-kick-localtime`, `.rg-kick-actions`, `.rgpf-imgprev`) i změny tříd, které mění jen `rg-kick-*` tokeny. Kick Flow Plus a Kick Plus už při mutaci kontejneru nenačítají `querySelectorAll` přes celou historii chatu – zpracují jen přidané nebo změněné řádky; vložení vlastního náhledu obrázku už nespustí opakované zpracování řádku. Kick More a Kick Stats přebírají sdílený filtr bez duplicitního průchodu každé dávky (i přes `takeRecords()`). Přidány cílené testy pro Chrome i Firefox: celkem 77/77.
- **Ověřeno:** node --check (Kick zdroje), kick-drops-network-guard.test.cjs 77/77 (Chrome+Firefox, včetně 6 nových testů sdíleného filtru a řádkového queueování), verify-fast -Area Kick, build-current.ps1 a publish-current.ps1.

## v14.5.157 (2026-12-19)
- **ChatGPT performance engine – chytré observer a dirty scan řízení:** sdílený `MutationObserver` nad `main` ignoruje vlastní dekorace (`.rgps-placeholder`, `.rgps-code-text`) i prvky, které nemohou změnit zprávy, bloky kódu ani obrázky (streamovací tokeny, tlačítka, běžné UI). Plné skenování se proto nespouští při každém přidaném elementu; observer probudí scan jen při novém tahu, foldovatelném kódu nebo obrázku (podle zapnutých voleb). Bloky kódu i odložené obrázky mají dirty flagy: dotaz nad `main pre` / `main img` proběhne jen při skutečné změně daného typu obsahu, změně trasy, viditelnosti nebo nastavení. Přidán cílený test pro Chrome i Firefox (8/8): irelevantní mutace nevyvolají scan ani další dotazy, dirty fold/lazy se obnoví jen pro relevantní uzly a přidání tahu funguje i s vypnutým fold/lazy.
- **Ověřeno:** node --check, biome lint (payload Chrome+Firefox), test-perf-suite-observer.js 8/8 (Chrome+Firefox), chat-booster-markup.test.cjs 7/7, test-popup-source-fast.cjs, kick-drops-network-guard.test.cjs 71/71, verify-fast -Area Browser (20 fixtures), build-current.ps1 a publish-current.ps1.

## v14.5.156 (2026-12-19)
- **Výkon nativního daemonu:** Session Theft Guard už nevolá Windows Restart Manager nad soubory profilu každých 1,5 s, ale pouze jednou za 15 s; nový nedůvěryhodný nebo uživatelský proces spustí kontrolu okamžitě, běžné podepsané systémové procesy ji nespouštějí. Trvalá zátěž jednoho jádra CPU při otevřených prohlížečích klesla z 14,1 % na 2,6 % (měřeno 30 s po ustálení).
- **Ověřeno:** cargo check, cargo test 90/90, node --check, verify-fast -Area Kick/UI, build-current a publish-current.

## v14.5.155 (2026-12-19)
- **První krok optimalizace daemonu:** Session Theft Guard přestal volat Windows Restart Manager každých 1,5 s; bez nového procesu se kontrola opakuje po 15 s (měřeno 14,1 % → 3,8 % jednoho jádra). Následně doladěno ve verzi 14.5.156.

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

