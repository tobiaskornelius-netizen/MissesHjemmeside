# Misses Hundesalon – website & webshop (POC)

Et komplet, hurtigt website til en hundesalon: forside, om-side, webshop med kurv
og kasse samt et bookingsystem i fire trin. Hele sitet er **én HTML-fil**, så det
kan åbnes direkte på en iPhone – også uden server.

```
index.html          ← hele sitet (HTML + CSS + JS + ikoner)
site.webmanifest    ← app-navn og ikoner, hvis siden lægges på hjemmeskærmen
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
  for at få salonens ikon som app.
* **På et rigtigt domæne:** upload alle filer som de er. Der skal ikke bygges
  eller installeres noget.

## Sådan skifter du billederne ud

Alle billeder styres ét sted. Åbn `index.html`, find blokken `const IMAGES = {`
(ca. linje 900) og skriv filnavnet på dit eget billede:

```js
hero: { src: 'assets/hero.jpg', label: 'Nyklippet hund', tone: 0 },
```

1. Læg dit billede i mappen `assets/`.
2. Ret `src` til filnavnet.
3. Gem og genindlæs siden.

Så længe et billede ikke findes, tegner siden automatisk en pastelfarvet
placeholder med et poteaftryk – layoutet hopper ikke, fordi hvert billede har et
fast format. `tone` (0–4) vælger placeholderens farve og kan udelades.

**Anbefalede formater** (så billederne ikke beskæres skævt):

| Nøgle | Bruges til | Format |
|---|---|---|
| `hero` | forsidens hovedbillede | 4:3, ca. 1200×900 |
| `salon`, `salon2` | salonen indefra | 4:3 |
| `omhero` | om-siden, bredt billede | 16:9, ca. 1600×900 |
| `portraet` | portræt af indehaveren | 3:4 |
| `galleri1`–`galleri4` | før/efter-galleri | 1:1 |
| `team1`–`team3` | medarbejdere | 3:4 |
| `p_*` | produktbilleder | 1:1, ca. 800×800 |

Gem billeder som JPG (foto) eller WebP, gerne under 300 kB pr. styk.

## Sådan retter du tekst, priser og varer

Alt indhold ligger som almindelige lister øverst i `<script>`-blokken:

| Konstant | Indhold |
|---|---|
| `SALON` | navn, telefon, mail og adresse |
| `SERVICES` | behandlinger, varighed og pris pr. hundestørrelse |
| `SIZES` | hundestørrelser (lille/mellem/stor) |
| `PRODUCTS` | varer i webshoppen (`cat` styrer filtret) |
| `CATS` | filterknapperne i webshoppen |
| `REVIEWS`, `TEAM` | anmeldelser og medarbejdere |
| `FRAGT` | fragtpris og grænsen for fri fragt |
| `OPEN_SLOTS` | ledige klokkeslæt på hverdage og lørdage |

Farver, runding og skygger ligger samlet i `:root { … }` øverst i `<style>`.
Ret fx `--rose` ét sted, og hele sitet følger med.

## Hvad virker – og hvad er demo

Virker fuldt ud:

* Bookingflow: behandling → størrelse → kalender med ledige tider → kontaktinfo →
  kvittering med bookingnummer.
* Webshop: filtre, kurv med antal, fragtberegning, kasse med levering eller
  afhentning og ordrekvittering.
* Kurven huskes mellem besøg (localStorage), og bookinger/ordrer gemmes lokalt.
* Responsivt design, tastaturnavigation, `prefers-reduced-motion` og
  safe-area-understøttelse til iPhone med notch.

Demo indtil der kobles en backend på:

* Bookinger og ordrer sendes ikke automatisk til salonen. På kvitteringen ligger
  en knap, der åbner en færdigskrevet mail/SMS med alle oplysninger.
* Ledige tider er genereret ud fra datoen (samme dato giver altid samme billede
  af ledige tider) i stedet for en rigtig kalender.
* Der trækkes ingen penge i kassen.

Næste skridt mod produktion: erstat `submitBooking()` og `submitOrder()` med et
kald til et rigtigt endpoint (fx et bookingsystem eller Stripe), og hent
`slotsFor()` fra kalenderen i stedet for listen `OPEN_SLOTS`.
