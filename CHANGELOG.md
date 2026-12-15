# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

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

## v14.5.123 (2026-12-15)
- **Kick Flow – živý indikátor:** tečka živého vysílání (`live-status-dot`) přebírá motivovou barvu, jemný glow a plynulý pulz; při prefers-reduced-motion zůstává bez animace.
- **Výkon – cache CSS motivu:** obnovení motivu po odstranění stylu už znovu nepřebuduje celé CSS z palety tokenů; vygenerovaný styl se ukládá do cache podle motivu a FX vrstvy se synchronizují i při opětovném použití cache.
- **Ověřeno:** lokální i živý Playwright test na kick.com/xqc (normal i reduced režim), node --check, Build-AddonSources a Kick testy 53/53.

## v14.5.122 (2026-12-15)
- **Kick Flow – avatary a ovládání:** avatary kanálů při hoveru jemně povyskočí s motivovým glow a při stisku se zmenší; tlačítka přepínání jazyka a dalších akcí (`More actions`) dostávají motivový hover, podbarvení a active stisk.
- **Kick Flow – přístupnost:** prefers-reduced-motion nově vypíná přechody a transformace avatarů a položek s rolemi menu/seznamů; rozšířené pravidlo pokrývá i active stisk tlačítek.
- **Výkon – obnovení motivu:** návrat do karty nebo pageshow už zbytečně nepřepisuje celé CSS motivu; skin se znovu vytvoří jen při skutečné změně nebo odstranění stylu a časovač zůstává synchronizovaný s viditelností stránky.
- **Ověřeno:** lokální i živý Playwright test na kick.com/xqc (normal i reduced režim), node --check, Build-AddonSources a Kick testy 51/51.

## v14.5.121 (2026-12-15)
- **Kick Flow – VOD karty a štítky kategorií:** VOD karty se při hoveru nadzvednou a při stisku zmenší stejně jako klipy; štítky kategorií (group/tag) dostávají motivový hover s jemným podbarvením, ringem a glow a active stisk.
- **Kick Flow – vyhledávání:** obal vyhledávacího pole reaguje už na hover jemným motivovým orámováním a glow; tlačítko pro vymazání vyhledávání má motivový hover a active stisk.
- **Kick Flow – menu:** vybrané položky menu a seznamů (aria-checked, aria-selected, data-state=checked/on) jsou zvýrazněné motivovou barvou a podbarvením.
- **Ověřeno:** lokální i živý Playwright test na kick.com/xqc (normal i reduced režim, live VOD karty 10, štítky 46), node --check, Build-AddonSources a Kick testy 51/51.

## v14.5.120 (2026-12-15)
- **Kick Flow – karty kategorií a klipů:** karty při hoveru jemně povyskočí, náhledový obrázek se přiblíží a vizuál kategorie dostane motivový ring a glow; při stisku se karta lehce zmenší. Active stisk dostaly také položky menu (výraznější akcentní pozadí).
- **Kick Flow – vyhledávání a formuláře:** vyhledávací pole v obalu dostane při fokusu motivový border a glow; focus-visible prstenec nově pokrývá i pole select a položky menu/seznamů.
- **Nastavení Kick Flow a přístupnost:** tlačítko otevření Nastavení má active stisk; prefers-reduced-motion vypíná nové transformace a přechody karet, náhledů i vyhledávání.
- **Ověřeno:** lokální i živý Playwright test na kick.com/xqc (normal i reduced režim, live category/clip karty, menu, select, vyhledávání), node --check, Build-AddonSources a Kick testy 51/51.

## v14.5.119 (2026-12-15)
- **Kick Flow – reakce a přístupnost:** náhledy streamů a položky sidebaru mají jemný active stisk; zprávy chatu při hoveru zvýrazní levý motivový pruh; položky menu a seznamů přebírají motivový hover; focus-visible prstenec pokrývá i prvky s role=button a role=tab.
- **RAM Guard – Nastavení Kick Flow:** moduly Nastavení mají plynulý hover s jemným motivovým orámováním a glow; klávesnicový focus-visible zvýrazní zavírací tlačítko, rail, přepínače i tlačítko obnovení.
- **Ověřeno:** Playwright na živém DOM Kicku (normal i reduced režim) a lokálním panelu Nastavení (qmodule hover, focus-visible, reduced-motion); node --check, Build-AddonSources a Kick testy 51/51.

## v14.5.118 (2026-12-15)
- **Kick Flow – textové odkazy a skládací seznamy:** textové odkazy (`data-slot="text-link"`) už nejsou chybně stylované jako sekundární tlačítka a při hoveru dostanou motivovou barvu a jemný textový glow; tlačítka `plain-subtle` (Zobrazit více/méně) mají hover v barvě motivu.
- **Kick Flow – záložky kanálu:** aktivní záložka (channel-*-tab) má motivovou barvu, spodní akcentní linku a glow; hover ostatních záložek je plynulý.
- **RAM Guard – Nastavení Kick Flow:** zavírací tlačítko, položky railu a tlačítko obnovení dotazů mají plynulý hover a active stisk; opraveno přepisování stylů u comma-separated selektorů (sub-button, chat, soft tlačítka) a doplněno spolehlivé prefers-reduced-motion vypnutí přechodů a transformací.
- **Ověřeno:** Playwrightem na živém DOM Kicku (normal i reduced režim), lokálním testem Nastavení (hover/active/reduced u close, rail, reload, voleb a skinů); node --check, Build-AddonSources a Kick testy 51/51.

## v14.5.117 (2026-12-15)
- **RAM Guard – Nastavení Kick Flow:** při přepínání kategorií se obsah plynule objeví (jemný fade a posun bez trvalého transformu); karty voleb a skinů mají hover nadzvednutí, active stisk a plynulé přechody, vše se vypíná při prefers-reduced-motion.
- **Kick Flow – náhledy streamů:** obrázek v kartě videa se při hoveru plynule přiblíží uvnitř zaobleného náhledu a doplní motivový prstenec a glow; při prefers-reduced-motion zůstává bez pohybu.
- **Ověřeno:** Playwright na reálném CSS Nastavení (animace první i přepnuté kategorie, hover voleb a skinů, reduced-motion) a na živém DOM Kicku (thumbnail overflow hidden, hover scale 1.045, reduced-motion bez transformu); node --check, Build-AddonSources a Kick testy 51/51.

