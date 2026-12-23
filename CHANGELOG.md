# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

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

## v14.5.186 (2026-12-22)
- **RAM Guard – UI polish:** liché seznamy přepínačů (Tweaky, Aplikace a notifikace v Nastavení) vyplní posledním řádkem celou šířku, takže v mřížce nezůstává prázdné místo; selecty mají hover zvýraznění a jejich rozevírací nabídka používá barvy motivu místo pevné modré.
- **Ověřeno:** `cargo test` 98/98, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, Playwright vizuální audit 10 stran + i18n audit (CS/EN/DE/SK).

## v14.5.185 (2026-12-22)
- **RAM Guard – UI polish:** dlaždice „Volná paměť“ už neláme jednotku na druhý řádek (18,20 GB na jednom řádku); zakázaná tlačítka jsou zřetelně ztlumená a bez hover efektu; sjednocen hover přepínačů v segmentových přepínačích a jemné nadzvednutí karet motivů; opraveny drobné ořezané popisky v adblock hlavičce pro němčinu a slovenštinu.
- **Ověřeno:** `cargo test` 98/98, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, vizuální Playwright audit všech 10 stran a i18n audit (CS/EN/DE/SK).

## v14.5.184 (2026-12-22)
- **RAM Guard – „Co je nového“ i ručně v Nastavení:** v Nastavení přibylo tlačítko „Co je nového“, které kdykoli otevře stejný popup s poznámkami k aktuální verzi (i po zavření jednorázového popupu). Text pod titulkem se přizpůsobí ručnímu zobrazení; v demu se tlačítko nezobrazuje. Řádek aktualizací se při třech tlačítkách zalomí přehledně na další řádek.
- **Ověřeno:** `cargo test` 98/98, `verify-fast -Area All`, `build-current.ps1`, `publish-current.ps1`, Playwright scénář auto/manuál/Esc/demo.