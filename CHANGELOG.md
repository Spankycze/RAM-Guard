# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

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

## v14.5.139 (2026-12-18)
- **Kick Flow – animované ikony v liště aktivity:** monitor (Full HD), oko (diváci), bublina (písící), tachometr (FPS), hodiny (latence) a Shazam ekvalizér mají jemné nekonečné animace; při omezeném pohybu se animace vypnou.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, verify-fast -Area Kick, build-current a publish-current.

## v14.5.138 (2026-12-18)
- **Kick Flow – lišta aktivity:** FULL HD už není zvýrazněný jako samostatné tlačítko; má stejný styl jako ostatní metriky (ikona monitoru, hodnota a oddělovač) a jediným tlačítkem v liště zůstává Shazam.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, verify-fast -Area Kick, build-current a publish-current.

## v14.5.137 (2026-12-18)
- **Kick Flow – lišta aktivity v novém Kicku:** panel s FULL HD, diváky, FPS, latencí a Shazamem se v novém rozložení vycentruje do volného středu spodního řádku kanálu mezi informace o kanálu a tlačítka; díky absolutnímu umístění uvnitř řádku už nevzniká mezera pod videem. Na úzkých obrazovkách zůstává bezpečný záložní layout a po změně velikosti okna se lišta okamžitě přepočítá.
- **Kick Flow – doladění vzhledu:** hover akcent pro záložky Centra odměn a vyhledávání v hlavičce, sjednocené přechody a použití nových tokenů motivů na celém rozhraní Kicku.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, verify-fast -Area Kick, build-current a publish-current.

## v14.5.136 (2026-12-18)
- **Kick Flow – nové rozhraní Kick (Next):** motivy znovu správně vykreslují celé pozadí a doplňují nové designové tokeny (scrim, průsvitné vrstvy, gradienty, stíny) včetně stránky Centrum odměn.
- **Kick Flow – chat po aktualizaci Kicku:** opraveno rozpoznání autorů a textu zpráv v novém virtualizovaném chatu (role, zmínky, skrytí botů, aktivita chatu, náhledy obrázků a mazání zpráv) včetně opakovaně používaných řádků.
- **Kick Flow – Centrum odměn:** po automatickém vyzvednutí denní odměny se obnoví i nové cache klíče Kick Rewards Hubu (bedny, série, kampaně), takže se stav projeví bez reloadu.
- **Ověřeno:** node --check, build-kick.py, Kick testy, verify-fast -Area All a build-current.

