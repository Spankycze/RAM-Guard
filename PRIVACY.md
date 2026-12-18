# Kick Flow – zásady ochrany osobních údajů / Privacy Policy

**Platí pro:** doplněk **Kick Flow – Kick** (Kick Flow pro Chrome / Edge / Brave a Firefox), verze 14.5.149 a novější.
**Poslední aktualizace:** 18. 12. 2026
**Kontakt:** vývojář Spankycze – [GitHub Issues](https://github.com/Spankycze/RAM-Guard/issues)

## Česky

### Shrnutí
Kick Flow je doplněk pro kick.com, který přidává panel nástrojů, statistiky pod videem, vylepšení přehrávače a chatu, přehled odměn a volitelnou GPU Optimalizaci. **Běží celý lokálně ve vašem prohlížeči.** Nemáme vlastní servery, analytiku, reklamu ani telemetrii a žádné údaje neprodáváme ani nepředáváme pro reklamní účely. Doplněk nikdy nestahuje ani nespouští vzdálený kód.

### Co doplněk ukládá lokálně
V prohlížeči (chrome.storage.local, případně localStorage na stránce) se ukládají pouze:
- nastavení a přepínače funkcí, vzhledový motiv, volby lišty a rozložení,
- oblíbené a nedávno navštívené kanály, copypasty, volby GIF pickeru,
- stav automatického vyzvedávání odměn/Drops a lokální cache (např. poslední zobrazené hodnoty),
- volitelný AudD API token, pokud ho sami zadáte,
- stav vyzvednutí Blerp bonusu (pouze lokálně).

Tato data zůstávají ve vašem zařízení, dokud doplněk neodinstalujete nebo nesmažete data rozšíření.

### Kdy doplněk komunikuje se službami třetích stran
Doplněk odesílá data pouze tehdy, když používáte příslušnou funkci, a vždy jen na služby potřebné k jejímu fungování:
- **Kick.com / web.kick.com:** načítání stránek a veřejného/API obsahu Kicku, statistiky, chat, odměny, Drops, ankety, predikce, klipy a úroveň. U funkcí vyžadujících přihlášení (vyzvednutí odměn, hlasování, klipy, přehled úrovně) použije doplněk vaši přihlašovací session cookie `session_token` z kick.com výhradně jako hlavičku `Authorization: Bearer` vůči doménám Kicku; cookie neposílá nikam jinam.
- **Pusher (wss://ws-us2.pusher.com):** veřejný WebSocket kanál chatu pro volitelný moderátorský přehled; bez přihlašovacích údajů.
- **Blerp (blerp.com):** pokud je povrch Blerpu přítomen, skript na stránce vyhledá viditelné bonusové prvky a klikne na ně. Doplněk sám neodesílá obsah na servery Blerpu.
- **Shazam (amp.shazam.com):** pouze po kliknutí na Shazam – z přehrávače se lokálně vytvoří zvukový podpis a ten se odešle na Shazam pro rozpoznání skladby. Bez cookies.
- **AudD (api.audd.io):** pouze po kliknutí na rozpoznání přes AudD a po vložení vlastního tokenu – odešle se 6 sekund zvuku z přehrávaného streamu spolu s vaším tokenem.
- **Tenor a Giphy:** pouze při použití GIF pickeru – vyhledávací dotaz se odešle Tenoru nebo Giphy. Požadavky neobsahují cookies.
- **Náhledy v chatu:** volitelné náhledy obrázků se načítají přímo z povolených veřejných hostů (např. imgur, Tenor, Giphy, ctrlv.cz, redd.it, Discord CDN, twimg, Kick/Blerp CDN) bez referreru a bez cookies. Volitelné náhledy odkazů stahují veřejné HTTPS stránky bez cookies, pouze z veřejných adres a s limitem 256 kB.
- **Twitch.tv:** pouze pokud sami otevřete vložený Twitch chat nebo přehrávač VOD; obsah se načítá přímo z Twitche.

Žádná z těchto komunikací nejde na servery vývojáře.

### Co neděláme
- Neprodáváme ani nepředáváme osobní údaje třetím stranám pro reklamu, profilování či hodnocení.
- Nepoužíváme analytické ani sledovací skripty, cookies třetích stran ani reklamní identifikátory.
- Nepřistupujeme ke stránkám mimo domény uvedené v oprávněních manifestu.
- Data používáme výhradně k poskytování funkcí doplňku, které si sami zapnete.

### Vaše kontrola a práva
Doplněk můžete kdykoli vypnout nebo odinstalovat; smazáním dat rozšíření odstraníte všechna lokálně uložená nastavení a tokeny. S dotazy k ochraně údajů nás kontaktujte přes GitHub Issues. Pokud jde o údaje zpracovávané samotnými službami Kick, Shazam, AudD, Tenor, Giphy nebo Blerp, vztahují se na ně jejich vlastní zásady ochrany údajů.

### Děti
Doplněk není určen dětem mladším 13 let a vědomě nesbíráme údaje od dětí.

### Změny
Tento dokument můžeme aktualizovat při změně funkcí nebo právních požadavků; aktuální verze je vždy v tomto repozitáři.

## English

### Summary
Kick Flow is an add-on for kick.com that adds a tools panel, activity statistics below the player, player/chat enhancements, a rewards overview and optional GPU Saver. **It runs entirely locally in your browser.** We have no servers, analytics, ads or telemetry, and we do not sell or share data for advertising. The add-on never downloads or executes remote code.

### Data stored locally
The extension stores only settings and feature toggles, theme choices, favourite/recent channels, chat copypastas, GIF picker choices, reward/Drops claim state and local cache, an optional AudD API token if you enter one, and local Blerp claim state in your browser (chrome.storage.local / localStorage). This stays on your device until you uninstall the extension or clear its data.

### Third-party requests
Requests are made only when you use the relevant feature, and only to services needed for it:
- **Kick.com / web.kick.com:** pages and Kick API content for statistics, chat, rewards, Drops, polls, predictions, clips and level. For signed-in features the extension reads your `session_token` cookie on kick.com and sends it only as an `Authorization: Bearer` header to Kick domains.
- **Pusher (wss://ws-us2.pusher.com):** public chat WebSocket for the optional moderator feed; no credentials.
- **Blerp (blerp.com):** clicks visible bonus elements in the page; the extension sends no content to Blerp servers itself.
- **Shazam (amp.shazam.com):** only after you click Shazam – an audio signature is built locally and sent to Shazam for song recognition, without cookies.
- **AudD (api.audd.io):** only after you click AudD recognition with your own token – sends a 6-second audio sample and your token.
- **Tenor / Giphy:** only when using the GIF picker; search queries go to Tenor or Giphy without cookies.
- **Chat previews:** optional image previews load directly from allowed public hosts without referrer/cookies; optional link previews fetch public HTTPS pages without cookies, public hosts only, 256 KB cap.
- **Twitch.tv:** only when you open the embedded Twitch chat or VOD player.

No data is sent to the developer's servers.

### What we do not do
We do not sell or transfer data for advertising, profiling or creditworthiness; use analytics/tracking scripts; access pages outside manifest permissions; or use data for anything other than providing the features you enable.

### Your control
You can disable or uninstall the add-on at any time and clear locally stored settings and tokens by removing the extension's data. For privacy questions contact us via GitHub Issues. Data handled directly by Kick, Shazam, AudD, Tenor, Giphy or Blerp is covered by their own privacy policies.

### Children
The add-on is not directed to children under 13 and we do not knowingly collect their data.

### Changes
We may update this policy when features or legal requirements change; the current version is always in this repository.
