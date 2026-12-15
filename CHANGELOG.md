# Changelog — RAM Guard & Kick Flow

## v14.5.110 (2026-12-15)
- **Kick Flow témata:** odstraněna témata Doomsday, Neon / cyber a Light / denní včetně veškerého pozadí a assetů Doomsday (storm.webp a web_accessible_resources v manifestech).
- **Nové motivy podle RAM Guardu:** přidány Karmín, Aurora, Smaragd a Fialová s paletami sladěnými s aplikací a jemným ambientním světelným efektem (bez drahých blur filtrů, respektuje prefers-reduced-motion a prefers-reduced-transparency). Výchozí motiv je Karmín.
- **Settings UI Kick Flow:** přepracovaný výběr motivů na přehledné karty s náhledem, popisem, focus-visible a nativními radio vstupy.
- **Settings UI RAM Guard:** výběr barevného motivu převeden na přístupné karty s animovaným náhledem, nativní radio skupinou (role=radiogroup) a podporou klávesnice a reduced-motion.
- **Optimalizace efektů:** dekorativní světelné vrstvy používají pouze opacity/transform animace a měkké radiální gradienty místo plošných blur filtrů.

## v14.5.109 (2026-12-15)
- **Číslo verze jen v Nastavení:** z levého horního rohu postranního panelu bylo odstraněno číslo verze vedle názvu RAM GUARD; verze zůstává zobrazená v Nastavení (a v popupu dostupné aktualizace). Ověření vydání bylo upraveno tak, aby nevyžadovalo verzi v záhlaví.

## v14.5.108 (2026-12-15)
- **Optimalizace UI:** polování stavu už nepřepisuje nezměněné texty, třídy ani styly; DOM prvky se cachují a těžké sekce (grafy, reclaim události, sparkline, seznamy, tweaky, ochrana, blokování reklam) se vykreslují jen na aktivní stránce. Grafy a sparkline přeskakují nezměněná data a leak radar se aktualizuje jen při změně podezřelých procesů.
- **Optimalizace runtime IPC:** server přešel z neblokujícího accept s 60ms smyčkou na blokující čekání s probuzením při ukončení, takže po zavření UI zbytečně neprobouzí vlákno ani nespotřebovává CPU.

## v14.5.107 (2026-12-15)
- **Úklid levého menu:** odstraněn řádek „Pozadí (daemon)“ s údajem o RAM v dolní části postranního panelu; stavový štítek ochrany zůstává.

## v14.5.106 (2026-12-15)
- **Další tweaky prohlížečů bez zhoršení výkonu:** sekce Tweaky má 10 nových volitelných voleb. Firefox doplňují Bez telemetrických pingů, Bez hlášení havárií tabů, Bez doporučení funkcí, Bez propagace Mozilly a Bez AI přednačítání; Chrome Bez online kontroly pravopisu, Bez překladu stránek, Bez dotazů na čas Googlu, Bez odesílání zpětné vazby a Bez vzdáleného ladění. Původní tweaky a jejich indexy zůstávají beze změny, nové volby se zapisují pouze po zapnutí a jdou kdykoliv vypnout.

## v14.5.105 (2026-12-15)
- **Oprava AI hledače dalších hostů:** mrtvé Pollinations API (HTTP 400/404) bylo nahrazeno zdarma dostupnou Kilo Gateway (model `upstage/solar-mini-4-5-free`, bez API klíče, anonymní limit 200 dotazů/h na IP). AI nyní nabídne až 12 návrhů a filtr odmítne známé subdomény, duplicity i placeholder domény.
- **Tlačítko Přidat všechny:** nad výsledky AI přibylo hromadné přidání všech návrhů s busy stavem a přehledem přidaných a přeskočených hostů. Při nedostupnosti AI se zobrazí všech 18 validních vestavěných záložních návrhů místo původních 4.

## v14.5.104 (2026-12-15)
- **Karmín jako výchozí motiv:** rozhraní startuje v motivu Karmín (červená a zlatá), Karmín je první v přepínači motivů a používá se i jako fallback. Uložený výběr se přesouvá do nového klíče `rg_color_theme_v2`; dříve ručně zvolené motivy Smaragd/Fialová zůstávají, původní automaticky zapisovaná Aurora se migruje na nový výchozí Karmín.
- **AI hledač dalších hostů v Blokování reklam:** nové tlačítko „Najít další host pomocí AI“ nabídne konkrétní reklamní a telemetrické domény s kategorií a českým důvodem. Využívá zdarma dostupný model Pollinations (bez API klíče a bez instalace) přes nativní WinINet; při free limitu, výpadku služby nebo offline se automaticky zobrazí vestavěné ověřené záložní návrhy označené jako „Záložní návrhy“.
- **Přidání kandidátů do blokování:** tlačítko „Přidat do blokování“ ověří hostitele (allowlist, chráněné služby, duplicity), uloží ho do vlastního seznamu `%LOCALAPPDATA%\RAM Guard\adblock-custom.txt`, přepne příslušnou kategorii a aplikuje změnu do Windows HOSTS. Kandidáti se po úspěšném přidání ze seznamu AI návrhů odstraní; české chybové hlášky pokrývají neplatný host, výjimku, chráněnou službu i zápis seznamu.

## v14.5.103 (2026-12-15)
- **Nová sekce Blokování reklam v levém menu:** přehledný dashboard s kruhovým ukazatelem aktivních blokací, počtem domén v seznamu, kategoriemi, výjimkami a stavem synchronizace Windows HOSTS.
- **Vestavěný seznam Spanky HOSTS:** 359 domén rozdělených do 5 kategorií (Windows/Office telemetrie, Microsoft reklamy a MSN, NVIDIA/AMD telemetrie, reklamní sítě a trackery, Firefox/Steam telemetrie). Data jsou v `rust-runtime/assets/adblock/blocklist.txt` a `allowlist.txt`, připravená pro budoucí aktualizace a rozšiřování.
- **Možnosti blokování:** hlavní přepínač, přepínání jednotlivých kategorií, aplikace do Windows HOSTS (spravovaná reverzibilní sekce), obnovení stavu, doporučené kategorie, zobrazení HOSTS, záloha původního HOSTS při první změně a automatické vyčištění DNS cache. Varovné/chybové stavy zůstávají barevně odlišené.

## v14.5.102 (2026-12-15)
- **Stavové štítky a karty podle motivu:** zelené stavové prvky (Ochrana aktivní, Kvalita, Bez varování, aktivní strážci, Sledováno, Bez úniků, karta Doplňky jsou v pořádku, uvolněná paměť) už nepoužívají pevnou zelenou a přebírají barvu aktivního motivu (Aurora, Smaragd, Fialová, Karmín). Varovné a chybové stavy zůstávají jantarové/červené.

## v14.5.101 (2026-12-15)
- **Kompletní audit a opravy UI:** opraveno 200ms sledování průběhu aktualizace (předával se celý state místo objektu updateru), chybové odpovědi akcí se už nezamlčují falešným úspěchem, dvojklik během rozpracované akce ji nespustí dvakrát, sjednocena verze v horní liště, nastavení i updater popupu (včetně kontroly verze v release gate).
- **Výkon UI:** časovače stavu i průběhu aktualizace se při skrytém/minimalizovaném okně skutečně zastaví, toggle přepínače a tweaky se cachují místo opakovaného querySelector při každém pollu, přibylo české formátování desetinných čísel a opraveno skládání tlačítek vzhledu skla.
- **Ochrana a stabilita:** baseline doplňků se ukládá pro všechny prohlížeče i s prázdnými profily (dříve se ukládání zaseklo na prvním prázdném prohlížeči), ochrana systému se už nemaže při vypnutém hlídání doplňků, LaunchWatch uvolňuje mrtvé PID, reset sítě při vypnutí Network Guardu a přesnější stavy měření v UI.
- **Runtime a tray:** odstraněn zbytečný 2s timer tray okna, vlastní WebView2 UI se už neoptimalizuje při uvolňování pozadí, updater preview používá dynamickou další verzi, IPC UI validuje HTTP status a vrací chyby místo parsování chybového JSON jako stavu.

## v14.5.100 (2026-12-14)
- **Kick Flow průhlednost & oprava `backdrop-filter`:**
  - Obnoveno původní průhledné sklo v panelu (`.rg-panel`: `rgba(8,9,11,.20)` → `rgba(3,4,5,.30)` + `blur(10px) saturate(1.1)`) i v dialogu Nastavení (`.rg-settings-dialog`: `rgba(8,10,14,.24)` → `rgba(4,5,8,.34)` + `blur(14px)`).
  - Odstraněn `contain: layout style` a trvalý `transform` po dokončení animace (`fill-mode: backwards` + `transform: none`), které v prohlížečích rozbíjely `backdrop-filter` Backdrop Root na `.rg-panel`.
  - Odstraněn zbytkový `54px!important` přepis šířky přepínačů v `kick_more.js` (`.rg-switch` nyní všude čistě `44×24 px`).

## v14.5.99 (2026-12-14)
- **Kick Flow Liquid Dark Glass & nové SVG logo:**
  - Obnovena skutečná průhlednost kouřového skla (Liquid Dark Glass) v hlavním panelu Kick Flow (`rgba(12,16,24,.40)`–`rgba(6,8,14,.52)` + `blur(22px) saturate(1.45)`), v dialogu Nastavení (`rgba(12,16,24,.42)`–`rgba(6,8,14,.56)` + `blur(24px)`), v `Kick Flow Plus`, HUDu i inline liště aktivity; vnitřní karty převedeny na lehký skleněný tint (`rgba(255,255,255,.045)`).
  - Nahrazeno staré textové tlačítko `KF` novým `32×32 px` glass squircle tlačítkem s vlastním geometrickým **sliced-K / Flow** SVG logem v barvě aktivního motivu (`.rg-kf-mark`) — sjednoceno v liště Kicku, hlavičce panelu i `popup.html`.

## v14.5.98 (2026-12-14)
- **Kick Flow opravy & CS2 bedna polish:**
  - Skryta nechtěná horní sekce **Kick Drops** v panelu (`.rg-drop-watch`), takže nahoře je opět přímo **LVL + Denní a Týdenní odměna**.
  - Sjednoceny progress bary a prvky Denní/Týdenní odměny na aktivní motiv (`--rg-accent` / `--rg-accent-rgb`, odstraněn zadrátovaný zelený pruh).
  - Opraveny a sjednoceny všechny přepínače v panelu, Nastavení i `Kick Flow Plus` na přesnou iOS geometrii (`44×24 px`, `18 px` puntík, `translateX(20 px)`).
  - Optimalizována CS2 animace denní bedny: O(1) sliding-window culling (~7–9 karet místo 112 na snímek), subpixel skip, `contain: layout style`, cached `stageRect`.
  - Přidány nové CS2 efekty: laser ticker pulse při přejezdu každé karty pod jehlou, tension glow v závěru spinu, vertikální světelný sloup podle rarity (`.rgp-case-pillar`), 3D holografický foil odlesk podle kurzoru (`.rgp-case-holo`) a škálování jisker/konfet podle rarity.

## v14.5.97 (2026-12-14)
- **Kick Flow polish (Dark Glass & −51 KB CSS):**
  - Sloučeno 12 historických přepisujících se CSS vrstev (včetně mrtvého Stratus 1517 bloku) v `kick_settings.js` do jednoho čistého **Kick Dark Glass** stylesheetu (**−51,4 KB** na každé kartě Kicku) s vyváženým kouřovým sklem (~72–82 % krytí) v panelu i dialogu Nastavení.
  - Sjednocena karta Level/XP (`kick_stats.js`, nahrazeno 5 přepisujících se vrstev) i sekce `Kick Flow Plus` (`kick_flow_plus.js`) na dynamické proměnné `--rg-accent` / `--rg-accent-rgb` a `tabular-nums`.
  - Kompletní redesign `payload/Kick/popup.html` na moderní dark-glass kartu s rychlými odkazy na Kick/Blerp a přehledem zkratek.

## v14.5.96 (2026-12-14)
- **Vyvážené kouřové sklo instalátoru:** doladěno krytí průhledného okna instalátoru (`installer_ui.inc`) na zlatý střed (~66–76 % Midnight Sapphire závoj + ~54–66 % karty), takže pozadí stále čistě prosvítá a veškerý text i ovládací prvky mají výbornou čitelnost.

## v14.5.95 (2026-12-14)
- **Čiré průhledné sklo instalátoru:** odstraněn těžký mléčný Acrylic závoj (`SetWindowCompositionAttribute`) a nahrazen křišťálově čistou per-pixel průhledností (`WS_EX_LAYERED` + `UpdateLayeredWindow` s hladkými zaoblenými rohy a ~38% kouřovým Halo Dark Aurora tónováním), takže pozadí za oknem je jasně a ostře vidět.

## v14.5.94 (2026-12-14)
- **Skutečné průhledné Acrylic sklo instalátoru:** přepnuto vykreslování okna instalátoru (`installer.cpp`) z GDI `BitBlt` na `WS_EX_LAYERED` + `UpdateLayeredWindow` (`ULW_ALPHA`) s živým Windows 11 Acrylic blurem (`SetWindowCompositionAttribute`), takže pozadí za oknem reálně prosvítá skrz liquid dark sklo bez pevného černého podkladu (vizuálně ověřeno screenshotem).

## v14.5.93 (2026-12-14)
- **Oprava průhledného skla instalátoru:** `ApplyInstallerAcrylicGlass` nově používá primárně živý Windows 11 Acrylic (`SetWindowCompositionAttribute`, stejně jako Tauri UI) a sníženo krytí pozadí i karet v `installer_ui.inc`, takže instalátor má skutečné průhledné Halo Dark Aurora sklo.

## v14.5.92 (2026-12-14)
- **Vizuální sjednocení (Halo Dark Aurora):**
  - Nové 4 barevné motivy v Tauri UI (`aurora` výchozí, `emerald`, `violet`, `crimson`) s ukládáním do `localStorage`.
  - Sjednocená paleta **Halo Dark Aurora** (Midnight Sapphire, Electric Cyan `#00E5FF`, Vivid Violet `#8B5CF6`) napříč Tauri UI (včetně sparkline grafů, update lišty, skóre štítu a `:focus-visible` přístupnosti), instalátorem (`installer_ui.inc` včetně přepínačů a hlavičky) i nativním Win11 tray update popupem (`tray_update_popup.rs`).
- **Rozšířené štíty Ochrany a povolené nálezy:**
  - Nové kontroly: zástupci prohlížečů (`.lnk`), široká vyloučení Windows Defenderu, podezřelé `Run`/`RunOnce` záznamy, plánované úlohy a blokování bezpečnostních domén v `hosts`.
  - Bezpečné akce přímo z nálezů (`clear_proxy_hijack`, `open_protection_target`) a trvalé povolení známých nálezů v registru (`HKCU\Software\RAM Guard\ProtectionAllowedFindings`), včetně alert badge v postranním panelu.
- **Modulární architektura & UX polish:**
  - Rozděleny workery v `rust-runtime` (`worker_monitor`, `worker_extensions`, `worker_network`), parsování GitHub vydání (`updater/release.rs`), IPC (`ipc/actions.rs`, `ipc/snapshot.rs` + deduplikovaný rescan Ochrany) a frontend JS (`app.js`, `app-lists.js`, `app-charts.js`, `app-protection.js`, `app-demo.js`).
  - Doplněna podpora `@media (prefers-reduced-motion: reduce)`, `aria-label` na přepínačích, označování/kopírování nálezů Ochrany a názvů procesů a loading/busy odezva na hlavních akčních tlačítkách.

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
