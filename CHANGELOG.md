# Changelog — RAM Guard & Kick Flow

Zobrazuje se 10 nejnovějších vydání (starší historie je v Git commitech).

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

## v14.5.104 (2026-12-15)
- **Výchozí motiv Karmín** (klíč `rg_color_theme_v2`, migrace výchozí Aurory).
- **AI hledač v Blokování reklam:** vyhledání dalších reklamních/telemetrických domén a jejich bezpečné přidání do `%LOCALAPPDATA%\RAM Guard\adblock-custom.txt` a Windows HOSTS s kontrolou allowlistu a chráněných služeb.

## v14.5.103 (2026-12-15)
- **Sekce Blokování reklam (Spanky HOSTS):** dashboard s 359 doménami v 5 kategoriích (`rust-runtime/assets/adblock/`), spravovanou reverzibilní sekcí ve Windows HOSTS, zálohou původního HOSTS a čištěním DNS cache.

## v14.5.102 (2026-12-15)
- **Barevná konzistence:** stavové štítky a karty přebírají barvu aktivního motivu; varování a chyby zůstávají jantarové/červené.

## v14.5.101 (2026-12-15)
- **Audit stability a výkonu:** oprava 200ms sledování updateru, ochrana proti dvojkliku, zastavení časovačů při skrytém okně, baseline doplňků pro všechny prohlížeče, úklid mrtvých PID v LaunchWatch a přísnější IPC validace.
