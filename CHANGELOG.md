# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

## v14.5.134 (2026-12-16)
- **RAM Guard – tichá instalace (winget):** `--silent` už neselže jen proto, že se nový runtime nestihl včas ozvat v tray (na čerstvém validátoru byl start pomalejší než 2×3,5 s); v tichém režimu se na tray nečeká a instalace doběhne úspěšně, v GUI zůstává kontrola startu s delším limitem 2×6 s.
- **RAM Guard – tichá odinstalace:** registrace aplikace nově obsahuje `QuietUninstallString` (`--uninstall --silent`), takže winget odinstalaci neblokuje průvodce.
- **Ověřeno:** build-current.ps1 (všechny gate PASS včetně embedded payload/runtime, SHA256 a nativních installer lifecycle testů).

## v14.5.133 (2026-12-16)
- **RAM Guard – zpřesněná ochrana:** méně falešných poplachů díky kontrole cest a argumentů u LOLBinů (mshta, wscript, cscript, regsvr32), posuzování skriptů a LNK v Downloads podle obsahu, hlášení ISO jen při dvojité příponě a cílené kontrole startovacích příkazů.
- **RAM Guard – aktivní blokace krádeže relací:** při zapnutém Hlídání spouštění sleduje Session Theft Guard držitele otevřených cookies a přihlašovacích dat prohlížečů přes Windows Restart Manager, detekuje podezřelé příkazy včetně encoded PowerShellu, skripty a nepodepsané binárky a podezřelé procesy ukončuje; blokované pokusy se zobrazují v sekci Blokovaná krádež relací.
- **Ověřeno:** cílené testy rust-runtime 86/86, node --check, build-current s embedded payload gate, embedded runtime gate a SHA256 kontrolou artefaktů.

## v14.5.132 (2026-12-15)
- **Kick Flow – glass polish:** hlavní panel Kick Flow Plus má sjednocené glass scrollbary, jemnější hover položek a mod feedu, průsvitné chipy a odkazy v barvě motivu; Nastavení a moduly Kick More mají čitelnější popisky, průsvitné vstupy, akcentní zvýraznění hodnot a výraznější tlačítko Uložit. Select v řádku nastavení se už nezmenšuje a zobrazí celý text.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, kontrakty release retention a popup source, py -3.14 test-firefox-runtime-safety.py --native, verify-fast -Area All a build-current.

## v14.5.131 (2026-12-15)
- **Kick Flow – glass polish oken:** GIF picker a Twitch chat/VOD panel mají stejný glass vzhled jako Nastavení a Shazam popup (průsvitné pozadí, blur, akcentní rámeček, glow, jednotná kompaktní hlavička a animace). Tlačítka, vstupy, selecty, seznamy a scrollbary v Kick Flow Plus jsou sjednocené s glass stylem, GIF mřížka má jemnější hover a Twitch lišta přehlednější rozložení.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, kontrakty release retention a popup source, py -3.14 test-firefox-runtime-safety.py --native, verify-fast -Area All a build-current.

## v14.5.130 (2026-12-15)
- **Kick Flow – kompaktnější Shazam popup:** opravena výška dialogu, která se roztahovala téměř na celou obrazovku; popup má nyní výšku podle obsahu a menší hlavičku, obal, odsazení i tlačítka.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, kontrakty release retention a popup source, py -3.14 test-firefox-runtime-safety.py --native, verify-fast -Area All a build-current.

## v14.5.129 (2026-12-15)
- **Kick Flow – Shazam popup:** výsledek rozpoznání skladby se už nezobrazuje jako dlouhý text v liště pod videem; po kliknutí na Shazam se otevře samostatný popup s glass efektem podle Nastavení (průsvitné pozadí, blur, akcentní rámeček a glow, animace). Popup ukazuje průběh poslouchání, výsledek s obalem a odkazem do Shazamu, případně srozumitelnou chybu s tlačítkem Zkusit znovu; Escape, křížek i kliknutí mimo popup ho zavřou.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, kontrakty release retention a popup source, py -3.14 test-firefox-runtime-safety.py --native, verify-fast -Area All a build-current.

## v14.5.128 (2026-12-15)
- **Kick Flow – Shazam pod videem:** bezplatné rozpoznání skladby je nově dostupné přímo v liště pod přehrávačem vedle FPS a dalších údajů; tlačítko Shazam nahraje 6 s zvuku, rozpozná skladbu bez API tokenu a výsledek zobrazí v liště i v Nástrojích.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, kontrakty release retention a popup source, py -3.14 test-firefox-runtime-safety.py --native, verify-fast -Area All a build-current.

## v14.5.127 (2026-12-15)
- **Kick Flow – Twitch chat a VOD:** v Nástrojích přibyl panel pro Twitch kanál a VOD (ID nebo odkaz twitch.tv/videos/…). Chat i přehrávač se otevřou přímo v okně přes oficiální Twitch iframy, s možností otevřít je externě; poslední kanál a VOD se pamatují.
- **Kick Flow – Shazam bez API tokenu:** rozpoznávání hudby nově umí Shazam přímo z přehrávaného zvuku videa bez klíče; AudD s tokenem zůstává jako druhá volba. Zpracování podpisu běží lokálně a dotaz na Shazam odesílá až na výslovné kliknutí.
- **Kick Flow – GIF picker:** v chatu lze otevřít výběr GIFů s hledáním a populárními výsledky; Tenor funguje bez klíče, u Giphy lze zadat volitelný klíč nebo použít veřejné výsledky. Kliknutím se GIF vloží do chatu.
- **Kick Flow Plus – oprava rozložení:** ovládací prvky jednotlivých sekcí (obrázky/GIF, zmínky, přezdívka, copypasty, komunita, ankety, klipy) se už správně zobrazují jen v příslušné kategorii nastavení.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, kontrakty release retention a popup source, py -3.14 test-firefox-runtime-safety.py --native, verify-fast -Area All a build-current.
## v14.5.126 (2026-12-15)
- **RAM Guard – instalačka:** z průvodce instalací byl odstraněn spodní text „Lokální instalace RAM Guard · Bez úprav profilů prohlížečů“.
- **Kick Flow – přehlednější nastavení:** kategorie jsou nově uspořádané (Přehrávač, Chat a emoty, Zvuk a hlasitost, Vzhled, Statistiky, Upozornění, Odměny a Drops, Nástroje) a sekce mají čitelnější názvy a popisy. Upozornění, zvukové volby a chatové funkce jsou ve správných kategoriích, rychlé přepínače a další nastavení podle oblastí jsou přehledněji rozdělené a prázdný zbytek původního modulu zůstal skrytý.
- **Kick Flow – Nástroje:** obrázky/GIF, @ zmínky, přezdívka, mod feed a copypasty jsou v sekci Chatu, režim pouze zvuku v Přehrávači a oblíbené kanály, komunita, klipy a rozpoznávání hudby v Nástrojích; tlačítko Klipy v okně se přesunulo do Nástrojů.
- **Ověřeno:** node --check, build-kick.py, Kick testy 44/44, kontrakty release retention a popup source, py -3.14 test-firefox-runtime-safety.py --native, verify-fast -Area All a build-current.

## v14.5.125 (2026-12-15)
- **RAM Guard EXE – komprimovaný payload:** RCDATA zdroje se před vložením do Setupu komprimují LZMS (Cabinet) s hlavičkou RGC1, velikostí a CRC32; instalační WriteRes je při zápisu transparentně rozbalí a ověří. Malé soubory bez zisku a raw instalační orb 2020 zůstávají nekomprimované; payload se zmenšil z 6 292 947 B na 3 048 646 B (12 z 28 zdrojů) a Setup z 6 859 776 B na 3 593 728 B (o 3 266 048 B).
- **RAM Guard – úklid embedu:** z resources-current.rc byly odstraněny nepoužívané scény 201–203; --verify-payload, Test-InstallerEmbeddedPayload i verify-installer-runtime ověřují aktuální sadu 28 RCDATA včetně rozbalení a CRC32.
- **Ověřeno:** py -3.14 test-firefox-runtime-safety.py --native, kontrakty release retention a popup source, Assert-ReleaseVersion a build-current s embedded payload gate.
## v14.5.124 (2026-12-15)
- **RAM Guard EXE – menší instalačka:** Firefox rozšíření už v RCDATA neukládá duplicitní kopie sdílených souborů a přebírá stejné resource ID jako Chrome; ikona icon256 sdílí resource s instalačním orbem a nepoužívaná Doomsday grafika byla z embedu odstraněna (31 RCDATA místo 48). Překladač a linker nově používají /Gw /Gy /GL /LTCG /OPT:REF /OPT:ICF /INCREMENTAL:NO; Setup se zmenšil z 8 248 320 B na 6 859 776 B (o 1 388 544 B).
- **Kick Flow – ovládání:** tlačítko sbalení sidebaru ([data-testid='sidebar-collapse']) dostává stejný motivový hover, podbarvení a active stisk jako ostatní ikonová tlačítka.
- **Ověřeno:** node --check, Build-AddonSources, Assert-ReleaseVersion, Kick/Blerp testy 53/53, verify-fast -Area All a build-current (31 RCDATA, kontrola SHA256).

