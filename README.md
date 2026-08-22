# Christianshavns Hundeklip – website & webshop (POC)

## Live link

**https://tobiaskornelius-netizen.github.io/MissesHjemmeside/**

Linket kan deles frit – modtageren åbner det bare i browseren på telefon eller
computer. Ingen download, ingen login. Siden hostes gratis på GitHub Pages fra
branchen `main`, så **hvert push til `main` opdaterer den live side** inden for
et minut eller to.

Siden er sat til `noindex`, så den ikke dukker op i Google-søgninger – den er
kun tilgængelig for dem, du sender linket til. Fjern
`<meta name="robots" content="noindex, nofollow">` i `index.html`, når siden
skal kunne findes af kunder (ret placeholder-kontaktinfoen nedenfor først).

Website til en hjemmesalon for små hunde på Christianshavn: forside, om-side,
webshop med kurv og kasse samt et bookingsystem i tre trin. Hele sitet er
**én HTML-fil**, så det kan åbnes direkte på en iPhone – også uden server.

```
index.html          ← hele sitet (HTML + CSS + JS + ikoner)
site.webmanifest    ← app-navn og ikoner, hvis siden lægges på hjemmeskærmen
robots.txt          ← tillader crawl, men siden er noindex (se ovenfor)
.nojekyll           ← siger til GitHub Pages at den ikke skal køre Jekyll
assets/
  logo.svg              logo til print, mail og sociale medier
  apple-touch-icon.png  ikon på iPhone-hjemmeskærmen (180×180)
  icon-512.png          stort app-ikon (512×512)
  favicon-32.png        ikon til browserfanen (fallback)
```

## Sådan åbner du det

* **På computer:** dobbeltklik på `index.html`.
* **På iPhone:** send `index.html` + mappen `assets` til telefonen (AirDrop, iCloud
  Drive eller mail) og åbn filen i Safari. Tryk på Del → *Føj til hjemmeskærm*
  for at få ikonet som app.
* **På et rigtigt domæne:** upload alle filer, som de er. Der skal ikke bygges
  eller installeres noget.

## Placeholdere du skal rette

Følgende er gættet og skal rettes, før siden går i luften. Alt ligger samlet i
`const SALON = { … }` øverst i `<script>`-blokken plus i footeren:

| Placeholder | Ret til |
|---|---|
| `12 34 56 78` / `+4512345678` | dit rigtige telefonnummer (også i footer og CTA-knapper) |
| `hej@kbhhundeklip.dk` | din rigtige mailadresse |
| `CVR 12345678` | dit CVR-nummer (i footeren) |
| Navnet i teksten på om-siden | dit eget navn og din egen historie |
| Anmeldelserne i `REVIEWS` | rigtige kundeudtalelser |

Adressen står med vilje kun som "Christianshavn, 1400 København K", fordi det er
en hjemmesalon. Den præcise adresse loves sendt med bookingbekræftelsen.

## Sådan skifter du billederne ud

Alle billeder styres ét sted. Åbn `index.html`, find blokken `const IMAGES = {`
og skriv filnavnet på dit eget billede:

```js
hero: { src: 'assets/hero.jpg', label: 'Nyklippet lille hund', tone: 0 },
```

1. Læg dit billede i mappen `assets/`.
2. Ret `src` til filnavnet.
3. Gem og genindlæs siden.

Så længe et billede ikke findes, tegner siden automatisk en pastelfarvet
placeholder med et poteaftryk – layoutet hopper ikke, fordi hvert billede har et
fast format. `tone` (0–4) låser placeholderens farve og kan udelades.

**Sådan står det nu:**

| Nøgle | Bruges til | Billede | Format |
|---|---|---|---|
| `hero` | forsidens hovedbillede | `hero.jpg` ✅ | 4:3 |
| `omhero` | om-sidens banner | `hero.jpg` ✅ (samme foto, anden beskæring) | 16:9 |
| `galleri1` | galleri: efter klippet | `galleri-1.jpg` ✅ | 1:1 |
| `galleri2` | galleri: bad og skylning | `galleri-2.jpg` ✅ | 1:1 |
| `galleri3` | galleri: hvalp | `galleri-3.jpg` ✅ | 1:1 |
| `galleri4` | galleri: i haven | `haven.jpg` ✅ (samme foto som herunder) | 1:1 |
| `haven` | om-siden, "Find os" | `haven.jpg` ✅ | 4:3 |
| `salon` | forsiden, om-teaser | **mangler** – et billede af selve rummet | 4:3 |
| `portraet` | om-siden, portræt | **mangler** – et billede af hundefrisøren | 3:4 |
| `p_*` | produktbilleder (9 stk.) | **mangler** | 1:1, ca. 800×800 |

Gem nye billeder som JPG eller WebP, gerne under 300 kB pr. styk.

### Beskæring

Billederne er portrætformat, men vises i brede rammer. Derfor kan hver
billednøgle få en `pos` (CSS `object-position`), der bestemmer hvilken del af
billedet der bliver stående, når rammen beskærer:

```js
haven: { src: 'assets/haven.jpg', label: 'Haven', pos: 'center 72%' },
```

`center 0%` holder toppen af billedet, `center 100%` holder bunden. Rykker et
motiv ud af billedet, er det den værdi, du skal skrue på.

## Sådan retter du tekst, pris og varer

| Konstant | Indhold |
|---|---|
| `SALON` | navn, telefon, mail og område |
| `PAKKE` | ydelsens navn, pris (700 kr.), varighed og de fem punkter i pakken |
| `FORLOEB` | de fire trin i "Fra aflevering til afhentning" |
| `VAEGT`, `PELS` | valgmulighederne i bookingens hunde-trin |
| `OPEN_SLOTS` | ledige klokkeslæt på hverdage og lørdage |
| `PRODUCTS` | varer i webshoppen (`cat` styrer filtret) |
| `CATS` | filterknapperne i webshoppen |
| `REVIEWS` | anmeldelser |
| `FRAGT` | fragtpris og grænsen for fri fragt |

`PAKKE.price` er den eneste pris på behandlingen. Ændrer du den, følger
forsiden, bookingen og kvitteringen automatisk med.

Farver, runding og skygger ligger samlet i `:root { … }` øverst i `<style>`.

## Hvad virker – og hvad er demo

Virker fuldt ud:

* Booking i tre trin: dato og tid → oplysninger om hunden → dine oplysninger,
  med kvittering og bookingnummer. Vælger man over 10 kg, får man en venlig
  besked om at kontakte salonen først.
* Webshop: filtre, kurv med antal, fragtberegning, kasse med levering eller
  afhentning og ordrekvittering.
* Kurven huskes mellem besøg (localStorage), og bookinger/ordrer gemmes lokalt.
* Responsivt design, tastaturnavigation, `prefers-reduced-motion` og
  safe-area-understøttelse til iPhone med notch.

Demo indtil der kobles en backend på:

* Bookinger og ordrer sendes ikke automatisk til salonen. På kvitteringen ligger
  en knap, der åbner en færdigskrevet mail/SMS med alle oplysninger.
* Ledige tider er genereret ud fra datoen i stedet for en rigtig kalender.
* Der trækkes ingen penge i kassen.

Næste skridt mod produktion: erstat `submitBooking()` og `submitOrder()` med et
kald til et rigtigt endpoint, og hent `slotsFor()` fra en rigtig kalender i
stedet for listen `OPEN_SLOTS`.
