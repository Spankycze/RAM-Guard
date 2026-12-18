# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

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

## v14.5.141 (2026-12-18)
- **Kick Flow – rychlá lišta emotů nad chatem už nemizí:** lišta se po zásahu Reactu/Kicku do chatu sama vrací na správné místo před vstup chatu; hlídá změny v okolí vstupu, fokus/klik do chatu i pravidelnou 15s kontrolu a respektuje vypnutí funkce i skrytou kartu.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

## v14.5.140 (2026-12-18)
- **Kick Flow – vylepšené ikony a barevný puls (varianta 4):** monitor se skenovací linkou, oko s duhovkou, odleskem a pohledem do stran, chat s odskakujícími tečkami, tachometr s pevnou stupnicí, značkami a jehlou a stopky s korunkou a dvěma ručičkami. Ikony jsou v klidu světlé a při změně hodnoty krátce bliknou zeleně (zlepšení/nárůst) nebo červeně (zhoršení); čísla se stejně zabarví. Shazam ekvalizér zůstává barevný a animovaný. Při omezeném pohybu se animace vypnou.
- **Ověřeno:** node --check, verify-fast -Area Kick, build-current a publish-current.

