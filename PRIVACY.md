# Kick Flow – zásady ochrany osobních údajů / Privacy Policy

**Platí pro:** doplněk **Kick Flow - Kick** (Kick Flow pro Chrome / Edge / Brave a Firefox), verze **14.5.237** a novější.  
**Poslední aktualizace:** 28. 12. 2026  
**Kontakt:** vývojář Spankycze – [GitHub Issues](https://github.com/Spankycze/RAM-Guard/issues)

## Česky

### Shrnutí
Kick Flow je doplněk pro kick.com, který přidává panel nástrojů, statistiky pod videem, vylepšení přehrávače a chatu, přehled odměn, GPU Optimalizaci (GPU Saver), volitelné BTTV/FFZ emotikony, překlad zpráv a rozpoznávání hudby přes Shazam. **Běží celý lokálně ve vašem prohlížeči.** Nemáme vlastní servery, analytiku, reklamu ani telemetrii a žádné údaje neprodáváme ani nepředáváme pro reklamní účely. Doplněk nikdy nestahuje ani nespouští vzdálený kód.

### Co doplněk ukládá lokálně
V prohlížeči (chrome.storage.local, případně localStorage na stránce) se ukládají pouze:
- nastavení a přepínače funkcí, volby lišty a rozložení, jazykové a vzhledové předvolby,
- oblíbené a nedávno navštívené kanály, copypasty, volby náhledů obrázků a odkazů, volby překladu,
- stav automatického vyzvedávání odměn/Drops a lokální cache (např. poslední zobrazené hodnoty, přeložené zprávy),
- volitelné údaje pro Twitch panel (kanál/VOD) a volitelný AudD API token, pokud ho sami zadáte.

Tato data zůstávají ve vašem zařízení, dokud doplněk neodinstalujete nebo nesmažete data rozšíření.

### Kdy doplněk komunikuje se službami třetích stran
Doplněk odešle data pouze tehdy, když používáte příslušnou funkci, a vždy jen na služby potřebné k jejímu fungování:
- **Kick.com / web.kick.com / domény CDN Kicku:** načítání stránek a veřejného/API obsahu Kicku, statistiky, chat, odměny, Drops, ankety, predikce, klipy, VOD a úroveň. U funkcí vyžadujících přihlášení (vyzvednutí odměn, hlasování, klipy, přehled úrovně) použije doplněk vaši přihlašovací session cookie `session_token` z kick.com výhradně jako hlavičku `Authorization: Bearer` vůči doménám Kicku; cookie neposílá nikam jinam.
- **Pusher (wss://ws-us2.pusher.com):** veřejný WebSocket kanál chatu pro volitelný moderátorský přehled; bez přihlašovacích údajů.
- **BetterTTV (api.betterttv.net) a FrankerFaceZ (api.frankerfacez.com):** volitelné načtení veřejných třetích emotikonů, pouze pokud je tato funkce zapnutá; veřejné požadavky bez cookies a bez vašich přihlašovacích údajů.
- **MyMemory (api.mymemory.translated.net):** překlad zpráv, pouze po vyžádání překladu; odesílá se text vybrané zprávy a cílový jazyk, bez cookies a bez účtu.
- **Redirect checker (api.redirect-checker.net) a veřejné HTTPS stránky:** volitelná kontrola a náhled odkazů; stahují se pouze veřejné adresy bez cookies, s limitem 256 kB.
- **Shazam (amp.shazam.com):** pouze po kliknutí na Shazam – z přehrávače se lokálně vytvoří zvukový podpis a ten se odešle na Shazam pro rozpoznání skladby. Bez cookies.
- **AudD (api.audd.io):** pouze po kliknutí na rozpoznání přes AudD a po vložení vlastního tokenu – odešle se 6 sekund zvuku z přehrávaného streamu spolu s vaším tokenem.
- **Twitch.tv:** pouze pokud sami otevřete vestavěný Twitch chat nebo přehrávač VOD; obsah se načte přímo z Twitche.
- **Náhledy v chatu:** volitelné náhledy obrázků se načítají přímo z povolených veřejných hostů (např. imgur, ctrlv.cz, redd.it, Discord CDN, twimg, Kick CDN) bez referreru a bez cookies. Volitelné náhledy odkazů stahují veřejné HTTPS stránky bez cookies, pouze z veřejných adres a s limitem 256 kB.

Žádná z těchto komunikací nejde na servery vývojáře.

### Co neděláme
- Neprodáváme ani nepředáváme osobní údaje třetím stranám pro reklamu, profilování či hodnocení.
- Nepoužíváme analytické ani sledovací skripty, cookies třetích stran ani reklamní identifikátory.
- Nepřistupujeme ke stránkám mimo domény uvedené v oprávněních manifestu.
- Data používáme výhradně k poskytování funkcí doplňku, které si sami zapnete.
- Nestahujeme ani nespouštíme vzdálený kód a neprovádíme tiché změny profilů prohlížeče.

### Vaše kontrola a práva
Doplněk můžete kdykoli vypnout nebo odinstalovat; smazáním dat rozšíření odstraníte všechna lokálně uložená nastavení a tokeny. S dotazy k ochraně údajů nás kontaktujte přes GitHub Issues. Pokud jde o údaje zpracovávané samotnými službami Kick, BetterTTV, FrankerFaceZ, MyMemory, Redirect checker, Shazam, AudD nebo Twitch, vztahují se na ně jejich vlastní zásady ochrany osobních údajů.

### Děti
Doplněk není určen dětem mladším 13 let a vědomě nesbíráme údaje od dětí.

### Změny
Tento dokument můžeme aktualizovat při změně funkcí nebo právních požadavků; aktuální verze je vždy v tomto repozitáři.

## English

### Summary
Kick Flow is an add-on for kick.com that adds a tools panel, activity statistics below the player, player and chat enhancements, a rewards overview, GPU Optimizer (GPU Saver), optional BTTV/FFZ emotes, message translation and Shazam music recognition. **It runs entirely locally in your browser.** We have no servers, analytics, ads or telemetry, and we do not sell or share data for advertising. The add-on never downloads or executes remote code.

### Data stored locally
The extension stores only settings and feature toggles, bar layout and language/appearance preferences, favourite/recent channels, chat copypastas, image/link preview choices, translation preferences, reward/Drops claim state and local cache (e.g. last displayed values, translated messages), optional Twitch panel channel/VOD inputs, and an optional AudD API token if you enter one, in your browser (chrome.storage.local / localStorage). This stays on your device until you uninstall the extension or clear its data.

### Third-party requests
Requests are made only when you use the relevant feature, and only to services needed for it:
- **Kick.com / web.kick.com / Kick CDN domains:** pages and Kick API content for statistics, chat, rewards, Drops, polls, predictions, clips, VODs and level. For signed-in features the extension reads your `session_token` cookie on kick.com and sends it only as an `Authorization: Bearer` header to Kick domains.
- **Pusher (wss://ws-us2.pusher.com):** public chat WebSocket for the optional moderator feed; no credentials.
- **BetterTTV (api.betterttv.net) and FrankerFaceZ (api.frankerfacez.com):** optional public third-party emotes, only when enabled; public requests without cookies or credentials.
- **MyMemory (api.mymemory.translated.net):** message translation, only when translation is requested; sends the selected message text and target language, without cookies or an account.
- **Redirect checker (api.redirect-checker.net) and public HTTPS pages:** optional link check and preview; public URLs only, no cookies, 256 kB cap.
- **Shazam (amp.shazam.com):** only after you click Shazam – an audio signature is built locally and sent to Shazam for song recognition, without cookies.
- **AudD (api.audd.io):** only after you click AudD recognition with your own token – sends a 6-second audio sample and your token.
- **Twitch.tv:** only when you open the embedded Twitch chat or VOD player; content loads directly from Twitch.
- **Chat previews:** optional image previews load directly from allowed public hosts (e.g. imgur, ctrlv.cz, redd.it, Discord CDN, twimg, Kick CDN) without referrer/cookies; optional link previews fetch public HTTPS pages without cookies, public hosts only, 256 kB cap.

No data is sent to the developer's servers.

### What we do not do
We do not sell or transfer data for advertising, profiling or creditworthiness; use analytics/tracking scripts; access pages outside manifest permissions; use data for anything other than providing the features you enable; download or execute remote code; or silently modify browser profiles.

### Your control
You can disable or uninstall the add-on at any time and clear locally stored settings and tokens by removing the extension's data. For privacy questions contact us via GitHub Issues. Data handled directly by Kick, BetterTTV, FrankerFaceZ, MyMemory, Redirect checker, Shazam, AudD or Twitch is covered by their own privacy policies.

### Children
The add-on is not directed to children under 13 and we do not knowingly collect their data.

### Changes
We may update this policy when features or legal requirements change; the current version is always in this repository.
