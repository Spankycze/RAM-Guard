# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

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

## v14.5.143 (2026-12-18)
- **Kick Flow – video opravdu od kraje ke kraji:** přehrávač na Kick Next už není zúžený nativním výškovým limitem (kvůli kterému zůstávaly po stranách velké mezery); na šířku vyplní celý sloupec mezi výběrem kanálů a chatem (100 % šířky, 16:9, bez horního odsazení a zaoblených rohů). Při zavřeném chatu vyplní celou šířku vedle levého panelu.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

## v14.5.142 (2026-12-18)
- **Kick Flow – videa od kraje ke kraji, integrovaná lišta aktivit bez pilulky a menší Odebírat:** přehrávač na Kick Next vyplní celý prostor mezi výběrem kanálů a chatem (bez 2rem bočních mezer, horního odsazení a zaoblených rohů), lišta FULL HD/diváci/píšící/FPS/latence/Shazam ztratila skleněný pill obal (jen čisté metriky s oddělovači a tlačítkem Shazam) a zelené tlačítko Odebírat je kompaktnější (36 px, menší písmo i ikona).
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

