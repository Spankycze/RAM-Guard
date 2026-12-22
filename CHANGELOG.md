# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

## v14.5.180 (2026-12-22)
- **RAM Guard – bezpečnější automatické čištění aplikací na pozadí:** automatika nyní před uvolněním pozadí ověří dvousnímkové CPU vytížení (<3 %) a první neznámý vzorek přeskočí, takže nezasáhne stahování, hovory ani aktivní aplikace. Díky tomu se automatické čištění pozadí spouští dřív — už při zatížení ≥88 %, predikci ≥92 %, ≤2 GB volné nebo low-memory signálu. Ruční optimalizace zůstává bez čekání na vzorek (výslovný klik).
- **Ověřeno:** `cargo test` 95/95, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`.

## v14.5.179 (2026-12-22)
- **RAM Guard – AI měří i neúspěšné pokusy po prohlížečích:** pokud byl Chrome/Firefox zkusmo uvolněn, ale nic neuvolnil, započítá se to jako výsledek s nízkým přínosem (dříve se takový prohlížeč nepočítal vůbec a nemohl být utlumen). Per-browser přínos kombinuje skutečně uvolněné MB (70 %) a udržení nižšího zatížení (30 %).
- **Ruční optimalizace učí AI:** ruční čištění nyní předává výsledek do stejného 90s vyhodnocení jako automatika (`ai_pending_reclaim`), takže i kliknutí „Uvolnit paměť“ / „Provést navržený plán“ zlepšuje budoucí odhady a priority.
- **Ověřeno:** `cargo test` 95/95, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`.

## v14.5.178 (2026-12-22)
- **RAM Guard – AI samooptimalizace řídí automatické čištění:** per-browser benefit EMA nyní ovlivňuje pořadí kandidátů (váha pracovního setu dle úspěšnosti prohlížeče) a při ≥3 výsledcích s benefitem <25 % se daný prohlížeč v automatice přestane čistit, dokud není urgentní tlak (≥95 % RAM, predikce ≥98 %, ≤1 GB volné nebo low-memory signál).
- **Leak Radar a guard doplňků v prioritě:** procesy hlášené Leak Radarem mají nyní stejnou 2× prioritu jako proces označený guardem doplňků.
- **UI AI přehled:** opraveno zobrazení průměrného přínosu EMA (0,74 se nyní zobrazí jako 74 %, dříve chybně 0,7 %); přidány řádky „Účinnost uvolnění – Chrome / Firefox“ s překlady do EN/DE/SK a demo hodnotami.
- **Ověřeno:** `cargo test` 95/95, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`.

## v14.5.177 (2026-12-22)
- **RAM Guard – AI se učí efektivitu po prohlížečích:** výsledky uvolnění se nově evidují zvlášť pro Chrome a Firefox (počty výsledků + benefit EMA v registru). Odhad uvolnění v plánovači násobí nečinnou paměť každého prohlížeče jeho vlastní úspěšností, takže opakovaně málo výnosné čištění jednoho prohlížeče sníží odhad a AI se zaměří na to, co reálně pomáhá.
- **Přesnější učení:** globální refault penalizace, neefektivní série a celkový benefit EMA zůstávají; zásahy jen do aplikací na pozadí se do statistik prohlížečů nepočítají.
- **Ověřeno:** `cargo test` 95/95, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`.

## v14.5.176 (2026-12-22)
- **RAM Guard – propojení optimalizace s doplňky:** varování guardu doplňků (`extension_guard_warning`) už neznamená klidový stav — AI plánovač nabídne uvolnění i při nízkém celkovém zatížení RAM, důkaz ukáže proces doplňku, PID a velikost a doporučení přidá PID.
- **Priorita při automatickém čištění:** proces označený guardem doplňků má dvojnásobnou prioritu v dávce a je zahrnut i tehdy, když by ho filtr fokusovaného prohlížeče přeskočil (stále platí CPU idle limit a práh uvolnění); při přetížení se uvolní dřív než běžné taby.
- **Doporučení pro velký počet doplňků:** AI upozorní při ≥20 zapnutých doplňcích napříč prohlížeči na vypnutí nepoužívaných.
- **Ověřeno:** `cargo test` 95/95, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`.

## v14.5.175 (2026-12-22)
- **RAM Guard – zpětná vazba ručního čištění:** výsledek ruční optimalizace se nyní zapisuje i do živého stavu (`manual_result`), takže se hned zobrazí v UI pod tlačítkem (dříve jen v registru a tray notifikaci); počítají se skutečně uvolněné procesy.
- **RAM Guard – leak při nízkém zatížení:** ruční optimalizace už neodmítne kliknutí, pokud Leak Radar hlásí rostoucí proces i při nízkém celkovém zatížení RAM (srovnáno s plánovačem, který plán nabízel).
- **AI Plánovač – průhlednější důkaz:** místo obecného největšího procesu ukazuje nečinné procesy po prohlížečích (Chrome / Firefox) a jejich uvolnitelnou paměť.
- **Demo režim:** doplněna ukázková data AI plánovače a samooptimalizace, takže i samostatné UI ukazuje reálné hodnoty místo výchozích.
- **Ověřeno:** `cargo test` 94/94, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`.

## v14.5.174 (2026-12-22)
- **RAM Guard – chytřejší AI plánovač a samooptimalizace:** studený start už neblokuje automatiku (efektivní důvěra 72–74 % při silném tlaku), odhad úspory se učí z `benefit EMA`, penalizuje refault a neúspěšné série; skóre zdraví zohledňuje refault a neefektivitu, doporučení přidávají rostoucí trend/predikci a vypnutou automatiku.
- **RAM Guard – důkladnější čištění RAM:** ruční optimalizace uvolní až 8 největších nečinných procesů prohlížečů (dříve 3), práh 16 MB místo 24 MB, plán lze aplikovat už od 32 % zatížení (srovnáno s plánovačem), rozšířený seznam bezpečných aplikací na pozadí (Vivaldi, Telegram, WhatsApp, Signal) a počítají se jen skutečně uvolněné procesy.
- **RAM Guard – automatická údržba:** při zaměřeném prohlížeči se automatika nově stará o nečinné taby druhého prohlížeče na pozadí (fokusovaný prohlížeč nechá být, dokud není tlak urgentní: ≥ 90 %, predikce ≥ 94 %, ≤ 2 GB volné nebo low-memory signál), dávka až 10 procesů (dříve 6) a při silném tlaku automaticky uklidí až 6 bezpečných aplikací na pozadí s 15minutovým cooldownem.
- **AI hledač hostů:** parser zvládá vedle `|` i čárky, středníky, taby, ` - ` a tabulkové/adblock tvary (`||host^`), prompt zdůrazňuje méně známé trackery a telemetrii; fallback beze změny.
- **Ověřeno:** `cargo test` 94/94, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`.

## v14.5.173 (2026-12-22)
- **RAM Guard – doladění 3D detailů a odstranění posledních barevných rámečků:** neutrální bevel dostaly posture dlaždice na Ochraně, karta „Doplňky jsou v pořádku“, Leak Radar s varováním, nebezpečná karta v Nastavení, badge růstu procesu i tlačítko Smazat v Doplňcích; varovné/stavové stavy nesou barvu výplně a vnitřního glow, ne obrysu.
- **Adblock statistiky bez ořezávání:** dlaždice „V seznamu / Kategorie / Výjimky / Verze seznamu“ mají upravené odsazení a velikost písma, takže se plně vejde i datum „22. 12. 2026“.
- **3D progress prvky:** alokační ribbon, pressure bar s lesklým markerem, CPU/proces/inventář tracks a adblock statistiky mají zapuštěné drážky a highlighty.
- **Ověřeno:** `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, Playwright audit všech 10 stránek (0 přetečených textů, 0 barevných rámečků kromě stavových indikátorů), vizuální kontrola.

## v14.5.172 (2026-12-22)
- **RAM Guard – 3D bevel polish celého UI:** sjednocený neutrální 3D systém (světlý highlight nahoře/vlevo, tmavý stín dole/vpravo, jemný odlesk) pro karty, dlaždice, řádky přepínačů, tlačítka, segmentované ovladače, přepínače, odznaky, inputy, scrollbar, toast a aktualizační lištu.
- **Pryč s plochými barevnými rámečky:** aktivní navigační pilulka, stavový štítek, theme karty, badge a tlačítka už nemají barevný obrys; barvu nese výplň/glow a okraj je neutrální se 3D bevel efektem. Karty na hover mají neutrální zvýraznění místo accent rámečku.
- **Opravena chybějící proměnná `--border`:** adblock panely, AI hledač a posture dlaždice nyní mají platný neutrální okraj; adblock statistiky, doménové skupiny, AI výsledky a tlačítka nalezení dostaly stejný 3D bevel.
- **Detail:** značka RAM GUARD dostala jemný reliéfní stín, gauge track jemný 3D prstenec, přepínače lesklý 3D knoflík, inputy a graf zapuštěný vnitřní stín.
- **Ověřeno:** `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, vizuální kontrola přesunu okna proti světlému pozadí.

## v14.5.171 (2026-12-22)
- **RAM Guard – zaoblené rohy okna na Windows 11:** nativní okno Tauri nyní žádá DWM o zaoblené rohy (`DWMWA_WINDOW_CORNER_PREFERENCE = DWMWCP_ROUND`) a `.glass-shell` má přesně 8px poloměr, který odpovídá systémovému zaoblení; za rohy už neprosvítá čtvercová acrylic/backdrop vrstva.
- **RAM Guard – 3D orámování místo plochého barevného okraje:** vnější barevný accent rim byl nahrazen neutrálním vícevrstvým 3D bevel rámem (gradientní světlý okraj nahoře/vlevo, tmavý stín dole/vpravo, vrstvené vnitřní highlighty a jemný akcentní odlesk). Karty dostaly stejný 3D bevel (světlý horní highlight, tmavý spodní stín) místo plochého barevného okraje; oddělovač sidebaru je neutrální.
- **Ověřeno:** `cargo build --release` UI, vizuální kontrola rohů proti světlému pozadí (8px DWM clip bez čtvercového acrylic rohu), `verify-fast -Area All`, `build-current.ps1` a `publish-current.ps1`.
