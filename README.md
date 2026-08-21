# Christianshavns Hundeklip – website & webshop (POC)

Website til en hjemmesalon for små hunde på Christianshavn: forside, om-side,
webshop med kurv og kasse samt et bookingsystem i tre trin. Hele sitet er
**én HTML-fil**, så det kan åbnes direkte på en iPhone – også uden server.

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

**Anbefalede formater:**

| Nøgle | Bruges til | Format |
|---|---|---|
| `hero` | forsidens hovedbillede | 4:3, ca. 1200×900 |
| `salon`, `haven` | salonen og haven | 4:3 |
| `omhero` | om-siden, bredt billede | 16:9, ca. 1600×900 |
| `portraet` | portræt af hundefrisøren | 3:4 |
| `galleri1`–`galleri4` | før/efter-galleri | 1:1 |
| `p_*` | produktbilleder | 1:1, ca. 800×800 |

Gem billeder som JPG eller WebP, gerne under 300 kB pr. styk.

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
