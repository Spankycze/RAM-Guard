# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

## v14.5.215 (2026-12-24)
- **RAM Guard UI přepsáno do nativního GPU frameworku Rune:** Tauri/WebView2 vrstva (`ui-tauri/`) je kompletně nahrazena nativním Rust UI ve frameworku Rune (`ui-rune/`). Zachováno je všech 10 obrazovek (Přehled, Prohlížeče, Optimalizace, Paměť, Procesy, Doplňky, Tweaky, Ochrana, Blokování reklam, Nastavení), 4 barevné motivy (výchozí Karmín), 4 režimy skla (Sklo, Černé sklo, Mat, Tmavé), 4 jazyky (čeština, angličtina, němčina, slovenština), okno 1180×760, sidebar 220 px a text `RAM GUARD` bez loga. Komunikace s daemonem zůstává přes autentizované lokální HTTP IPC (`/api/state` s ETag/304, `/api/action`, `/api/updater`), pumpa stavu 2,5 s, updater watch 200 ms, toasty, dvoukroková potvrzení, updater popup, What's new, kopírování diagnostiky a všechny akce obrazovek.
- **Build a vydání:** `build-current.ps1` nyní kompiluje `ui-rune/Cargo.lock` (`cargo build --release --locked`), výstup `ram-guard-ui.exe` jde jako `artifacts/RAMGuardUI.exe` do instalátoru a jako `RAM_Guard_UI.exe` do Runtime. Verzovací gate, release skript, tray fallback cesta, `.gitignore`, README/README.en, PRODUCT a atlas byly aktualizovány; `ui-tauri/` odstraněn.
- **Ověřeno:** `cargo test` v `ui-rune` 8/8 PASS (IPC ETag/304, živý loopback test stavové pumpy a akce `toggle_guard`, render všech 10 stránek v 1180×760, klik navigace a přepínače v demo režimu), `verify-fast.ps1 -Area UI` PASS, `verify-fast.ps1 -Area All` PASS, headless snapshoty všech 10 obrazovek bez horizontálního overflow, release `RAM_Guard_UI.exe` 32,5 MB (SHA `7E50F363143C0AE99D6AEFD75F3C1898C9A72FB937720886C79E5A9AF35D7F40`) a živý snapshot nainstalovaného Rune UI PASS; build/publish PASS.
## v14.5.214 (2026-12-24)
- **Kick Flow – automatické Full HD znovu funguje:** Automatická MAX kvalita zase nejdřív zkusí nativní CTA „Zkus 1080p“ / „Try 1080p“ a když na streamu není, přejde do nabídky kvality přehrávače a vybere 1080p/Source (řádky „Vyžadováno přihlášení“ zůstávají vyloučené a menu backoffy omezené). V `media_probe` bylo v 14.5.208 automatické volání `kickTryQuality(true,false)` nahrazeno jen CTA cestou, takže na streamech bez nativního CTA se automatická MAX kvalita neděla – vráceno zpět.
- **Ověřeno:** Kick testy 83/83 PASS, `verify-fast.ps1 -Area Kick` PASS, `node --check`, složený `media_probe` syntax; nový test hlídá automatické volání `kickTryQuality`, pořadí CTA-first i vyloučení gated řádků; build/publish PASS.
## v14.5.213 (2026-12-24)
- **Kick Flow – blur a průhlednost panelu i nastavení i při reduced-transparency v Chrome:** Odstraněny `@media(prefers-reduced-transparency:reduce)` override v `kick_settings.js` (panel i dialog), které při tomto systému/Chrome nastavení překlápěly `.rg-panel` a `.rg-settings-dialog` na plnou barvu `#0b0e13` bez backdrop-filter. Panel (blur 12 px, tint .54/.66) i dialog (blur 16 px + backdrop 3 px) tak zůstávají průhledné se skleněným blurem stejně jako ve Firefox addonu.
- **Ověřeno:** emulace `prefers-reduced-transparency:reduce` v Chromiu → computed `backdrop-filter` blur(12px)/blur(16px) + průhledné gradienty; Kick testy 81/81 PASS, `verify-fast.ps1 -Area Kick` PASS, `node --check`, parity; build/publish PASS.
## v14.5.212 (2026-12-24)
- **Kick Flow – odstraněn GIF picker (Tenor/Giphy) a mrtvý kód:** Z `kick_flow_plus.js` zmizel celý GIF picker (modal, hledání, přepínač Tenor/Giphy, CSS i stav), z `sidekick.js` celá GIF služba (Tenor/Giphy fetch, cache, zpráva `RG_KICK_SIDEKICK_GIF_1940`) – zůstává jen Shazam. Z manifestů `payload/Kick/Chrome.json` a `Firefox.json` odebrána host oprávnění `tenor.com`, `tenor.googleapis.com` a `giphy.com`; chatové náhledy už nepodporují Giphy/Tenor hosty a emote guard cílí jen na `.gif`. README a README.en aktualizovány (včetně odstranění zmínek o přebarvovacích motivech).
- **Mrtvý kód:** Biome `correctness/noUnusedVariables` na všech 10 vestavěných JS souborech Kick addonu hlásí 0 varování. Odstraněny nepoužívané proměnné/funkce v `kick_flow_plus.js`, `kick_more.js`, `kick_stats.js`, `kick_settings.js` a `media_probe`, dále mrtvé CSS selektory (`.rg-settings-label`, `.rg-brand-icon`, `.rg-card-hint`, `.rgpf-vip`) a nepoužité `const` obaly v `plus.js`/`sidekick.js`.
- **Ověřeno:** Kick testy 81/81 PASS, `verify-fast.ps1 -Area Kick` PASS, `node --check`, parity fragmentů, Biome `noUnusedVariables` 0 nálezů; build/publish PASS.
## v14.5.211 (2026-12-24)
- **Kick Flow – pouze výchozí motiv Kicku:** Z Vzhledu Kicku jsou odstraněny všechny přebarvovací motivy, volba intenzity motivu, ambientní efekty i zaoblení prvků – včetně celého kódu v `kick_quality.js` i `kick_settings.js` (a fragmentů `kick_settings/part-*.js`) pro Chrome i Firefox. Zůstává jen výchozí vzhled Kicku; staré hodnoty motivů v localStorage se ignorují. GPU Saver zůstává v kategorii Vzhled.
- **Ověřeno:** Kick testy 79/79 PASS, `verify-fast.ps1 -Area Kick` PASS, `node --check`, parity fragmentů; izolovaný test Chromium + Firefox se starými klíči motivů v localStorage (žádný skin styl/vrstvy, žádné odstraněné volby, GPU Saver ve Vzhledu funkční); build/publish PASS.
## v14.5.210 (2026-12-24)
- **Kick Flow – motivy už nepřebarvují pozadí Kicku:** Motivy ve Vzhledu Kicku dál mění akcent, tlačítka, panely, texty a efekty, ale nativní barvu pozadí stránky Kicku nechávají beze změny. Z přebarvení jsou vyňaté nativní tokeny pozadí (`--background-color`, `--edge-color-surface-bg-lowest`, `--edge-color-kick-asphaltBlack-950`) v obou rendererech (`kick_quality.js` i `kick_settings.js`) a odstraněny celoplošné `body`/`html` backdrop gradienty; přepnutí motivu tak barvu pozadí nezmění.
- **Ověřeno:** Kick testy 81/81 PASS, `verify-fast.ps1 -Area Kick` PASS, `node --check`, parity fragmentů; živý Chromium test všech 11 motivů (`body` background-color i background-image shodné s vypnutými motivy, nativní tokeny `#090b0f`, akcenty se mění); build/publish PASS.
## v14.5.209 (2026-12-24)
- **Kick Flow – oprava panelu odměn a animací ikon:** (1) Po otevření Kick Flow panelu se spolehlivě načte obnovené sklo, styl odměn a přehled odměn (týdenní/sezónní karty) – opravena vazba mezi panelem a sekcí odměn, takže velký obrázek odměny už nepřetéká přes panel a karty mají správné rozměry (ikona 40×40). (2) Vráceny animace malých ikon pod streamem (oko, chat, FPS, hodiny, obrazovka, ozubené kolo) i při zapnuté Úspoře GPU; vypnuté zůstávají jen přechody a statický GPU indikátor, takže odlehčení zůstává.
- **Ověřeno:** Kick testy 81/81 PASS, `verify-fast.ps1 -Area Kick` PASS, `node --check`, parity fragmentů; izolovaný render test panelu s odměnami (styl přítomen, obrázek 40×40, žádné přetečení) v Chromiu; syntetický test animací (11 SVG animací běží, 0 layoutů / ~9 ms Task za 3 s při 4× CPU throttlingu); build/publish PASS.
## v14.5.208 (2026-12-24)
- **Kick Flow – plynulý Chrome a rychlejší načtení Kicku:** (1) Automatická MAX kvalita už neotvírá nastavení přehrávače Kick; čeká na dokončení načtení stránky a použije jen nativní tlačítko „Zkus 1080p“ (HLS lock zůstává). Opakované otevírání menu, skenování možností a klikání na řádek „Vyžadováno přihlášení“ (které otvíralo login dialog) jsou pryč; ruční MAX tlačítko v panelu menu použít může. (2) Kick Flow sklo má v Chromiu i Firefoxu zpět skutečný backdrop blur: hlavní panel 12 px, dialog nastavení 16 px, backdrop 3 px a karta Kick Flow Plus 14 px, s tmavším tintem pro čitelnost; dialog se otevírá s hostem přesunutým do rootu, takže blur není uvězněný v hlavičce. (3) Start je lehčí: CSS hráče se aktivuje až po načtení bez layout přechodů (dřív ~20+ layoutů), mount lišty aktivity se odkládá po startu, loot a přehled sledování se staví až při otevření panelu/nastavení, negativní skeny nativní lišty a slotu kanálu se cachují a `ensureAttached` nevolá `getComputedStyle` na každého předka.
- **Ověřeno:** Kick testy 81/81 PASS, `verify-fast.ps1 -Area Kick` PASS, `node --check`, parity fragmentů; izolované render testy Chromium + Firefox (computed `backdrop-filter` na panelu i dialogu); živý Chromium A/B test startu a fallbacku bez CTA (žádné automatické menu ani login dialog, nízký klidový výkon); build/publish PASS.

## v14.5.207 (2026-12-24)
- **Kick Flow – výkon na slabších PC (hlavně Chrome):** (1) Při zapnuté Úspoře GPU se přestal otáčet GPU indikátor v hlavičce a v inline liště jsou vypnuté přechody i animace GPU tlačítka; v izolovaném živém testu to srazilo layout z ~21/s na 1 layout za 4 s. (2) Chat se neskenuje kvůli aktivitě panelu, když je panel zavřený; statistiky čtou chat jen 1×/15 s při skrytém panelu/HUD (a vůbec ne, když je vypnutý průměr aktivity) a klidná observer cesta nečte geometrii. Kick Plus observer omezuje dávky na posledních 80 řádků (pending max 160) a nepozoruje chat, pokud nejsou zapnuté řádkové funkce. (3) Výběr hlavního videa nečte getBoundingClientRect/getComputedStyle (používá videoWidth/videoHeight + hidden/inert); placeActivity revaliduje umístění max 1×/30 s, extraMainVideo je bez getClientRects a media_probe currentState nečte geometrii videa na Kicku. (4) Moderační WebSocket filtruje před JSON.parse jen řídicí zprávy `pusher:` a `UserBannedEvent`, takže neparsuje každou chat zprávu.
- **Ověřeno:** Kick testy 81/81 PASS, `node --check`, parity fragmentů; izolované render testy (KF panel/průhlednost, témata) PASS; build/publish PASS.

## v14.5.206 (2026-12-24)
- **Kick Flow – KF panel v Chrome je čirý jako ve Firefoxu:** z hlavního panelu (`.rg-panel`), dialogu nastavení (`.rg-settings-dialog`), jeho backdropu a karty Kick Flow Plus (`.rgpf`) zmizel `backdrop-filter: blur(...)`; Chromium už přes sklo nekreslí mléčný šedý zákal, ale nechá prosvítat stránku skrz tmavý tint. Okraj a čitelnost zůstávají, vzhled je v Chrome i Firefoxu stejně průhledný.
- **Kick Flow – emote menu a 7TV menu nejsou v tématech průhledné:** skinstyles v tématech nově drží nativní Kick emote picker (`#chat-emotes-picker-panel > [data-expanded]`) i 7TV emote menu (`.seventv-emote-menu`) na plném povrchu barvy motivu (`rgb(--edge-color-surface-bg-default)`) a bez backdrop blur, takže přes ně neprosvítá video ani chat. Mimo témata zůstává původní chování.
- **Ověřeno:** izolované render testy v Chromiu i Firefoxu (panel: `backdrop-filter: none`, průhledný tint; témata: oba pickery plné `rgb(...)` bez blur), `verify-fast.ps1 -Area Kick` PASS, `node --check` a parity fragmentů; build/publish PASS.

## v14.5.205 (2026-12-23)
- **RAM Guard UI – skutečně čiré sklo bez šedého zákalu:** režim Sklo (liquid) na Windows 11 už nepoužívá systémový DWM acrylic (`DWMSBT_TRANSIENTWINDOW` ignoruje vlastní tint a kreslí šedý/mléčný zákal); okno zůstává průhledné a přes tmavé tónované vrstvy je vidět skutečná plocha a barvy za oknem. Vrstvy vráceny na čitelné hodnoty (shell 0.28, sidebar 0.36, karty 0.46, hover 0.58), topbar a okenní tlačítka mají vlastní tmavý tint pro čitelnost na světlé tapetě, texty sidebaru jemný stín. Mat (frosted), Černé sklo (obsidian) a Tmavé (solid) beze změny.
- **Ověřeno:** živý snímek z release EXE – sklo je výrazně průhledné, tapeta prosvítá, text zůstává čitelný; verify-fast -Area UI PASS, cargo test UI 2/2, node --check PASS.

## v14.5.204 (2026-12-23)
- **RAM Guard UI – průhlednější sklo (méně mléčného zákalu):** v režimu Sklo (liquid) snížena DWM acrylic tint alpha 138 → 92 (fallback blur 160 → 112) a zesvětleny tmavé vrstvy motivů: shell 0.22 → 0.10, sidebar 0.24 → 0.12, karty 0.42 → 0.22, hover 0.56 → 0.32; jemnější horní gradient a blur karet 16 → 12 px. Motivy (Crimson/Aurora/Emerald/Violet) tak nechávají víc prosvítat obsah za oknem; Mat/Obsidian/Tmavé beze změny.
- **RAM Guard UI – nativní průběh aktualizace:** během stahování/instalace už frontend nepolluje `/api/updater` každých 200 ms přes JS `invoke`; nový Rust `rg-updater-pump` tlačí průběh přes Tauri event `rg-updater` (200 ms, jen dokud je sledování zapnuté). JS sledování zapíná/vypíná podle fáze updateru a viditelnosti okna (`set_updater_watch`), při skrytí se pumpa uspí; fallback 200ms polling zůstává jen mimo Tauri. Vzhled a chování beze změny.
- **Ověřeno:** `RAM_GUARD_UI_EVENT_SOURCE_PASS` (3 eventy rg-state, rg-state-error, rg-updater), `cargo test` UI 2/2, `node --check`; build-current/publish PASS.

## v14.5.203 (2026-12-23)
- **RAM Guard UI – Tauri v2 naplno (bez změny vzhledu):** stav z daemonu teď tlačí nativní Rust pump přes Tauri eventy (`rg-state`, `rg-state-error`) místo JS pollingu; sledování se zapíná/vypíná podle viditelnosti okna (`set_state_watch`), takže minimalizované UI zůstává na 0 % CPU. JS polling zůstává jen jako fallback mimo Tauri.
- **Nativní okno:** `tauri-plugin-window-state` pamatuje velikost, pozici a maximalizaci okna (ukládá se při `close_ui` i zavření okna); `tauri-plugin-single-instance` při druhém spuštění předá fokus existujícímu oknu místo dalšího WebView2 procesu. Okno 1180×760, sidebar 220 a Halo Dark zůstávají beze změny.
- **Ověřeno:** UI verify-fast PASS, cargo test 2/2, node syntax; build-current.ps1 PASS → publish-current.ps1 PASS.

## v14.5.202 (2026-12-23)
- **Kick Flow – lišta aktivity skutečně doprostřed řádku:** místo centrovaní mezi nejdelší text (dlouhý název streamu) a tlačítka se lišta nejdřív zkusí vycentrovat na střed celého řádku kanálu; překážky se měří jen v horním pruhu řádku (jméno/hodnost na stejném řádku), takže dlouhý titulek pod lištou už ji nevytlačuje doprava. Když se plná lišta na střed nevejde, zkusí se kompaktní režim na středu, poté původní mezera a nakonec fallback pod přehrávač.
- **Ověřeno:** Kick testy 81/81 PASS; živý test s rozšířením 2560×1440: lišta vycentrovaná na střed řádku (střed lišty = střed řádku, bez kolize s hodností i tlačítky), 2320×1200 a 2250×1200 kompaktní režim vycentrovaný na střed řádku.

## v14.5.201 (2026-12-23)
- **Kick Flow – lišta aktivity se opravdu vejde doprostřed řádku kanálu:** kompaktní režim lišty (menší písmo/ikony/mezery a užší tlačítka Obraz/Shazam), který se aktivuje, jen když se plná lišta nevejde do volného místa mezi informacemi kanálu a tlačítky Follow/Odebírat. Měření volného místa nově počítá skutečný pravý okraj vykresleného textu (Range), ne šířku celého blokového elementu. Tím se lišta vycentruje i na širokém logged-in layoutu s tlačítky zvonku/srdce/Dárkové sudy/Odebírat; na úzkých oknech zůstává fallback pod přehrávačem.
- **Ověřeno:** Kick testy 81/81 PASS; živý test s rozšířením při 2560×1440 (plná lišta v řádku), 2320×1200 a 2250×1200 (kompaktní lišta 551 px vycentrovaná ve volném místě řádku).

## v14.5.200 (2026-12-23)
- **Kick Flow – lišta aktivity zpět uprostřed řádku kanálu:** detekce volného místa v řádku s informacemi kanálu a tlačítky Follow/Odebírat teď počítá i s vyšším řádkem aktuálního Kick layoutu (limit 84 → 140 px). Lišta s diváky, FPS, latencí, tlačítky Obraz a Shazam se tak znovu vycentruje doprostřed lišty vedle Odebírat, místo aby spadla pod video doprava. Na úzkých oknech zůstává původní fallback pod přehrávačem.
- **Ověřeno:** Kick testy 81/81 PASS; živý test Kick stránky s rozšířením (2560×1440): `data-rg-placement="channel"` a vycentrovaná lišta mezi informacemi kanálu a tlačítky Follow/Odebírat; na 1920×1080 fallback beze změny.

## v14.5.199 (2026-12-23)
- **Kick Flow – výkon chatu:** chatové moduly už neparsují stejnou zprávu každý zvlášť. Sdílený fast-path parse autora a textu zprávy (Kick Plus, Mo'Kick funkce i statistiky) běží jednou na řádek; sdílený MutationObserver průběžně invaliduje cache a sleduje epochy změn řádků, takže periodické scany přeskakují čtení nezměněných zpráv (s 30s watchdogem a plným rescanem po změně observeru). Statistiky a rychlé funkce navíc čtou přímo poslední řádky, pokud jsou přímými potomky kontejneru, místo průchodu všech vnořených uzlů; vnořené/sparse layouty dál používají původní fallback.
- **Kick Flow – další úspory:** dotaz na roli (moderátor/VIP/odběratel) se dělá jen při zapnutých barvách rolí, statistiky používají rychlou cestu pro běžné Kick DOM (autor + tělo zprávy) a přeskakují zbytečné ancestor dotazy u přímých řádků. Ověřeno: Kick testy 81/81; deterministický CPU-time microbench: průchod 90 řádky statistik −91 %, 56 řádky rychlých funkcí −84 %, parseRow −59 %; browser chat harness potvrdil nižší časy scanChat/parseRow bez funkčních regresí.

## v14.5.198 (2026-12-23)
- **RAM Guard – úklid periodického Restart Manager skenu:** holder scan otevřených souborů relací prohlížečů (RmStartSession/RmRegisterResources/RmGetList, nejdražší periodická operace) už neběží každých 15 s, ale každých 60 s; okamžitý scan při novém untrusted/user-writable procesu zůstává. Nativní procesní snapshot přes NtQuerySystemInformation s jedním reuse bufferem 512 KiB (místo dvou velkých dotazů za tik) + bez alokací v session scanu.
- **Ověřeno (A/B):** 3×20 s okna běžícího runtime po ustálení: klidová spotřeba CPU klesla z ~2,06 % jednoho jádra (14.5.194) na 0,16–0,94 % (průměr ~0,50 %, zhruba −75 %); pracovní sada zůstává ~18 MB, thready/handly bez růstu. cargo test 99/99, build-current.ps1, publish-current.ps1.

## v14.5.197 (2026-12-23)
- **RAM Guard – výkon guard smyček:** monitor a session/extension guard už na každém tiku (3 s / 1,5 s) nevolají `CreateToolhelp32Snapshot` + `OpenProcess`/`GetProcessTimes`/`GetProcessMemoryInfo` pro každý prohlížečový proces. Procesní data (název, parent, časy, working set, private bytes) čtou jedním `NtQuerySystemInformation(SystemProcessInformation)` a handle otevírají jen při prvním ověření cesty/role (cache); session guard navíc nealokuje `String` pro každý proces při každém scanu. Fallback na původní Toolhelp cestu zůstává, pokud nativní dotaz selže.
- **Ověřeno:** A/B měření běžícího runtime před/po (viz handoff), cargo test 99/99, verify-fast -Area Kick, build-current.ps1, publish-current.ps1.

## v14.5.194 (2026-12-23)
- **Kick Flow – sklo video popupu:** panel „Nastavení obrazu“ má stejné průhledné sklo jako Nastavení a Shazam (stejný gradient, backdrop blur 14 px, okraj a stín), takže přes panel prosvítá přehrávané video; zůstává plovoucí ukotvený panel bez tmavého modalu/backdropu a živé změny filtrů.
- **Ověřeno:** Kick testy 81/81, build-current.ps1, publish-current.ps1.

## v14.5.193 (2026-12-23)
- **Kick Flow – živý video popup „Nastavení obrazu“:** panel už není modal s tmavým rozmazaným pozadím, ale plovoucí skleněná lišta ukotvená nad tlačítkem **Obraz** přímo nad videem — video zůstává vidět a změny jasu, kontrastu, sytosti, odstínu, ostrosti i převrácení jsou vidět okamžitě na přehrávaném obraze. Přibylo obnovení jednotlivého filtru (↺ u každého slideru) i „Obnovit vše“, kompaktnější řazení podle Mo'Kick; Escape, kliknutí mimo i druhé kliknutí na Obraz panel zavře.
- **Ověřeno:** Kick testy 81/81, živý test na kick.com (nemodální panel ukotvený nad videem, živý filtr na videu, reset jednoho filtru, reset všeho, zavření kliknutím mimo/Escape/tlačítkem, bez chyb), build-current.ps1, publish-current.ps1.

## v14.5.192 (2026-12-23)
- **Kick Flow – nastavení obrazu:** nové skleněné okno „Nastavení obrazu“ otevírané tlačítkem **Obraz** vedle Shazamu v liště pod videem — slidery pro jas, kontrast, sytost, odstín a ostrost (SVG doostření), plus převrácení vodorovně/svisle, obnovení výchozích hodnot a ukládání jen lokálně; změny platí živě na videu.
- **Kick Flow – opravy a přehlednost:** Shazam popup už neztrácí průhlednost při zapnuté Úspoře GPU (stejné sklo jako nastavení); nastavení má přehlednější kategorie s ikonami, jasnější popisky a štítek automatického ukládání.
- **Ověřeno:** Kick testy 81/81, smoke test všech přepínačů, checkboxů a sliderů v nastavení (bez chyb), build-current.ps1, publish-current.ps1.

## v14.5.191 (2026-12-23)
- **Kick Flow – UI fix:** moderační lišta (1 min / 10 min / Ban) se už neukazuje při najetí kamkoli na zprávu, ale jen při najetí na jméno autora; při odpovídání (reply) tak nepřekrývá nativní akční/reply ikony Kicku.
- **Ověřeno:** `cargo test` 98/98, UI testy 2/2, verify-fast -Area All, build-current.ps1, publish-current.ps1.

## v14.5.190 (2026-12-23)
- **RAM Guard – UI polish:** pryč s bílým rámováním okna — Windows 11 už kolem průhledného okna nekreslí světlý 1px DWM obrys a vnější skořápka má místo bílé linky dokola jen jemný odlesk vlevo nahoře a tmavou hloubku vpravo dole.
- **Ověřeno:** `cargo test` 98/98, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, vizuální kontrola okna (bez bílého rámu).

## v14.5.189 (2026-12-22)
- **RAM Guard – UI polish:** stránka Optimalizace přeuspořádána pro lepší vyvážení — „Všichni strážci“ a „AI Plánovač uvolnění“ jsou nahoře vedle sebe a „Sebe-optimalizace AI“ je samostatná karta přes celou šířku ve dvousloupcové mřížce statistik; zmizel prázdný spodní prostor levé karty a přehled je kratší a čitelnější.
- **Ověřeno:** `cargo test` 98/98, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, Playwright vizuální audit 10 stran + i18n audit (CS/EN/DE/SK).

## v14.5.188 (2026-12-22)
- **RAM Guard – UI polish:** malé dlaždice (Volná paměť / Uvolněno / Predikce, inventář doplňků, statistiky adblocku) mají stejný jemný hover efekt jako ostatní karty; výběr textu používá barvu aktuálního motivu.
- **Ověřeno:** `cargo test` 98/98, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, Playwright vizuální audit 10 stran + i18n audit (CS/EN/DE/SK).

## v14.5.187 (2026-12-22)
- **RAM Guard – UI polish:** toast a tooltip grafu nyní používají barvy aktuálního motivu (žádný pevný modrý podklad) a toast se zobrazuje vždy nad modály; aktivní karta motivu má zvýrazněný rámeček barevného vzorníku, takže je výběr motivu jasně vidět.
- **Ověřeno:** `cargo test` 98/98, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, Playwright vizuální audit 10 stran + i18n audit (CS/EN/DE/SK).