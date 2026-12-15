# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

## v14.5.114 (2026-12-15)
- **Kick Flow – další polish všech 7 motivů:** sekundární a výchozí tlačítka (Gift, Share, nastavení chatu apod.) dostávají jemné motivové sklo, hover glow a active stisk; dialogy, menu a seznamy mají akcentní orámování a stín; textová pole mimo chat mají motivový focus ring.
- **Kick Flow – plynulé přepínání motivů:** pozadí, hlavička, navigace, postranní panel i dialogy plynule mění barvu, orámování a stín; přechody respektují prefers-reduced-motion.
- **RAM Guard EXE – animace grafů:** hlavní graf se při prvním zobrazení plynule vykreslí s neonovým glow, výplň se plynule objeví a koncový bod vyskočí; všechny sparkline grafy se také plynule vykreslí.
- **RAM Guard EXE – přepínání rozsahů:** změna rozsahu (Live / 1 h / 6 h) už křivku nepřeskočí, ale plynule přemorfuje z předchozího průběhu na nový.

## v14.5.113 (2026-12-15)
- **Kick Flow – tlačítka Odebírat a Chat podle motivu:** opraveny reálné selektory Kicku (Subscribe/Odebírat včetně malé ikonové varianty a popover tlačítka, desktop tlačítko Chat `#chat-expand-button`, odesílací `#send-message-button`); všechny varianty nyní přebírají gradient, barvu, glow a hover/active animaci zvoleného motivu.
- **Kick Flow – všech 7 motivů:** brand tokeny a stylování tlačítek/textarea/scrollbaru už nejsou jen uvnitř větve rich témat; nově je dostávají i iOS, GTA6 a AMOLED.
- **Kick Flow – chat composer:** zvýraznění při psaní přes rodičovský `:has(> div > [data-testid='chat-input']):focus-within` s motivovým prstencem a glow, bez rámečku vkresleného dovnitř vstupu.
- **Ověřeno na živém DOM Kicku:** barvy a gradienty se skutečně aplikují na Subscribe, malé Subscribe, Chat, Send i focus composeru (Playwright headless, dočasný profil).

## v14.5.112 (2026-12-15)
- **Kick Flow – oprava chat inputu:** focus-visible rámeček už se nevkresluje dovnitř textového pole a contenteditable oblastí chatu; obnoveno nativní chování vstupu, zachován motivový caret a jemné zvýraznění formuláře při psaní.
- **Kick Flow – Nastavení podle motivu:** panel i dialog Nastavení přebírají barvu zvoleného motivu (Karmín, Aurora, Smaragd, Fialová) přímo přes host CSS proměnné – akcent hlavičky, aktivní karty, focus, orámování a jemné podbarvení skla; při přepnutí motivu se okamžitě aktualizují a po vypnutí se vrátí výchozí vzhled.

## v14.5.111 (2026-12-15)
- **Kick Flow – tlačítka a chat podle motivu:** tlačítka Subscribe/Odebírat, karta Chat, odesílací tlačítko i vstup chatu nyní přebírají barvu a gradient zvoleného motivu (Karmín, Aurora, Smaragd, Fialová), včetně brand tokenů, hover/active animací, focus-visible a čitelného kontrastu textu.
- **Kick Flow – dolazení Settings UI:** karty motivů mají plynulý hover/active pohyb, výraznější focus-visible a sladěné glow zvýraznění vybrané karty.
- **RAM Guard EXE – animované grafy:** hlavní graf vývoje paměti dostal vrstvený neonový glow, gradientní křivku, pulzující koncový bod a plynulé přemorfování při každé aktualizaci dat.
- **RAM Guard EXE – sparkline grafy:** všechny čtyři mini grafy nyní kreslí hladké křivky s jemnou výplní, glow a plynulým přechodem mezi vzorky.
- **Přístupnost a výkon:** animace grafu i sparkline se řídí prefers-reduced-motion a přeskakují se na skryté kartě; efekty zůstávají na opacity/transform a SVG křivkách bez plošných blur filtrů.

## v14.5.110 (2026-12-15)
- **Motivy Kick Flow & RAM Guard:** odstraněna témata Doomsday, Neon a Light; přidány 4 sjednocené motivy **Karmín** (výchozí), **Aurora**, **Smaragd** a **Fialová** s přístupnými kartami (`role="radiogroup"`), klávesnicovou obsluhou a podporou `prefers-reduced-motion`.
- **Optimalizace efektů:** dekorativní světelné vrstvy používají lehké radiální gradienty a `opacity`/`transform` místo plošných blur filtrů.

## v14.5.109 (2026-12-15)
- **Čisté záhlaví:** číslo verze skryto vedle názvu RAM GUARD v levém menu; zůstává v Nastavení a v updater popupu.

## v14.5.108 (2026-12-15)
- **Optimalizace UI a IPC:** DOM cache a vykreslování těžkých sekcí (grafy, sparkline, seznamy, tweaky, ochrana, blokování reklam) jen na aktivní stránce; IPC server přešel z 60ms smyčky na blokující čekání s nulovou zátěží CPU v klidu.

## v14.5.107 (2026-12-15)
- **Úklid levého menu:** odstraněn řádek „Pozadí (daemon)“ s RAM v dolní části sidebaru.

## v14.5.106 (2026-12-15)
- **Tweaky prohlížečů:** přidáno 10 volitelných voleb bez dopadu na výkon (5× Firefox, 5× Chrome); zapisují se až po zapnutí a jsou plně vratné.

## v14.5.105 (2026-12-15)
- **AI hledač hostů:** přepnuto na bezplatnou Kilo Gateway (`upstage/solar-mini-4-5-free`, až 12 návrhů s filtrem duplicit/placeholderů), přidáno tlačítko „Přidat všechny“ a rozšířeno na 18 vestavěných záložních návrhů.

## v14.5.103 (2026-12-15)
- **Sekce Blokování reklam (Spanky HOSTS):** dashboard s 359 doménami v 5 kategoriích (`rust-runtime/assets/adblock/`), spravovanou reverzibilní sekcí ve Windows HOSTS, zálohou původního HOSTS a čištěním DNS cache.

## v14.5.102 (2026-12-15)
- **Barevná konzistence:** stavové štítky a karty přebírají barvu aktivního motivu; varování a chyby zůstávají jantarové/červené.

## v14.5.101 (2026-12-15)
- **Audit stability a výkonu:** oprava 200ms sledování updateru, ochrana proti dvojkliku, zastavení časovačů při skrytém okně, baseline doplňků pro všechny prohlížeče, úklid mrtvých PID v LaunchWatch a přísnější IPC validace.
