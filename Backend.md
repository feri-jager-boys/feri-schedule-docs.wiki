# BACKEND

## Navodila za lokalen zagon projekta

Za lokalen zagon projekta potrebujete na svoji napravi nameščen node in npm. Če nimate, lahko nalužite [tukaj](https://nodejs.org/en/download/package-manager). Nato si klonirajte backend del projekta z ukazom

`git clone`

Odprite projekt in si naložite potrebne npm pakete:

`npm install`

Nato morate dodati svojo lokalno podatkovno bazo. Aplikacija je narejena tako, da bo podpirala konekcijo z MongoDB bazo. Če baze še nimate, si jo lahko zastonj ustvarite [tukaj](https://cloud.mongodb.com/). Nato v datoteki **database/connectionInfo.js** spremenite podatke in aplikacija se bo povezala na vašo lokalno podatkovno bazo. Lahko pa tudi ustvarite katero drugo bazo (npr. mysql), ampak boste v tem primeru morali spremeniti kodo za ustvarjanje povezave do baze in vso kodo, ki komunicira z bazo.

## Struktura projekta

Projekt ima tri glavne poddirektorije:

* ### database
Tukaj je definirana konekcija s podatkovno bazo in njena uporaba.

* ### implementations
Tukaj so definirane implementacije oz. metode, ki se izvajajo ob klicanju endpointov.

* ### Routes
Tukaj so definirani sami endpointi.

Vse skupaj je povezano v datoteki **app.js**, kjer je strežnik tudi skonfiguriran tako, da CORS pusti konekcije iz localhost domene.

## Dokumentacija posameznih delov projekta

Namen samega projekta je narediti boljši vmesnik za urnike na FERI-ju. V ta namen pa je potrebno najprej pridobiti podatke o tem, kako urnik izgleda. Ker nismo našli nobenega odprtega API-ja, ki bi kaj takšnega ponujal, smo se odločili za metodo "scraping". To je metoda, pri kateri iz HTML-ja strani pridobimo vse potrebne podatke. Uporabili smo knjižnico **puppeteer**.

### Model podatkovne baze

// TODO

### CRON

Ker je sam proces pridobivanja podatkov precej dolgotrajen, ne bi bilo smiselno, da bi vsakič, ko uporabnik želi pogledati svoj urnik, le tega zagnali. Zato smo v okviru aplikacije s pomočjo knjižnice **node-cron** naredili cron job, ki se izvede vsakih 24 ur (vsak dan ob polnoči). Podatki se nato shranijo v bazo, od koder se uporabniku pošljejo v bolj doglednem času. 

`cron.schedule('0 0 * * *', async () => {
  console.log('Updating schedule...')
  await updateSchedule();
  console.log('Schedule updated.')
});`

### Pridobivanje podatkov s pomočjo "srapinga"

V datoteki **/implementations/scraper.js** je vsa logika, uporabljena v namen pridobivanja podatkov. 
// TODO opiši izvajanje

### Serviranje podatkov končnim uporabnikom

