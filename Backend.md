# BACKEND

## Navodila za lokalen zagon projekta

Za lokalen zagon projekta potrebujete na svoji napravi nameščen node in npm. Če nimate, lahko nalužite [tukaj](https://nodejs.org/en/download/package-manager). Nato si klonirajte backend del projekta z ukazom

`git clone`

Odprite projekt in si naložite potrebne npm pakete:

`npm install`

Nato morate dodati svojo lokalno podatkovno bazo. Aplikacija je narejena tako, da bo podpirala konekcijo z MongoDB bazo. Če baze še nimate, si jo lahko zastonj ustvarite [tukaj](https://cloud.mongodb.com/). Nato v datoteki **database/connectionInfo.js** spremenite podatke in aplikacija se bo povezala na vašo lokalno podatkovno bazo. Lahko pa tudi ustvarite katero drugo bazo (npr. mysql), ampak boste v tem primeru morali spremeniti kodo za ustvarjanje povezave do baze in vso kodo, ki komunicira z bazo.

## Struktura projekta

Projekt ima štiri glavne poddirektorije:

* ### database
Tukaj je definirana konekcija s podatkovno bazo in njena uporaba.

* ### implementations
Tukaj so definirane implementacije oz. metode, ki se izvajajo ob klicanju endpointov.

* ### Routes
Tukaj so definirani sami endpointi.

* ### Models
Tukaj so definirani MongoDB modeli s pomočjo knjižnice mongoose.

Vse skupaj je povezano v datoteki **app.js**, kjer je strežnik tudi skonfiguriran tako, da CORS pusti konekcije iz localhost domene.

## Dokumentacija posameznih delov projekta

Namen samega projekta je narediti boljši vmesnik za urnike na FERI-ju. V ta namen pa je potrebno najprej pridobiti podatke o tem, kako urnik izgleda. Ker nismo našli nobenega odprtega API-ja, ki bi kaj takšnega ponujal, smo se odločili za metodo "scraping". To je metoda, pri kateri iz HTML-ja strani pridobimo vse potrebne podatke. Uporabili smo knjižnico **puppeteer**.

### Model podatkovne baze

![er](https://github.com/user-attachments/assets/837f4632-50a5-4896-8b2d-2594519ac828)

Najpomembnejša tabela je **schedule**. V tej tabeli so shranjeni vsi podatki o posamezni postavki na urniku, ki se potem prikažejo v naši aplikaciji. Seveda pa si ne želimo naenkrat prikazati vseh podatkov za vse programe in letnike, ampak samo tistega, ki si ga uporabnik želi. V ta namen imamo tabeli **program**, ki shranjuje vse programe na FERI-ju in configuration, ki shranjuje vse povezave programov in letnikov, npr. za program Računalništvo in informacijske tehnologije (UNI) so v tej tabeli trije vnosi - za vsak letnik ena. Tabela configuration je nato povezana s tabelo schedule, kar pomeni, da lahko uporabniku v enem trenutku vrnemo le podatke o urniku ene izmed teh konfiguracij. Prav tako ima tabela schedule polje week, tako da lahko za potrebe tedenskega pregleda vrnemo podatke le za en teden.

Prav tako imamo tabelo **user**, kjer so definirani uporabniki naše aplikacije. Ti uporabniki imajo shranjeno tudi svojo konfiguracijo, kar pomeni, da ko je uporabnik enkrat prijavljen, lahko pridobi le podatke za svojo konfiguracijo, npr. RIT MAG 1. letnik.

### Avtentikacija uporabnikov

Avtentikacija uporabnikov poteka s pomočjo JWT tokenov. Ko se uporabnik prijavi, se zanj ustvari nov JWT token. Ta token vsebuje podatke o njem, ki nam omogočajo, da lahko ob prijavi takoj vemo, katera je njegova privzeta konfiguracija. Torej, ko se uporabnik prijavi, mu lahko takoj prikažemo njegov urnik.

Imamo 3 endpointe:
* /users/register - registracija uporabnika v naš sistem. Za kriptiranje gesel uporabljamo knjižnico **bcrypt**.
* /users/login - prijava uporabnika. Najprej preverimo, če obstaja in če je vnesel pravilno geslo. Če je, mu vrnemo JWT token
* /users/getLoggedInUser - glede na poslan token pridobimo uporabnika, ter ga vrnemo.

### Pridobivanje podatkov s pomočjo "srapinga"

V datoteki **/implementations/scraper.js** je vsa logika, uporabljena v namen pridobivanja podatkov. 
// TODO opiši izvajanje

### CRON

Ker je sam proces pridobivanja podatkov precej dolgotrajen, ne bi bilo smiselno, da bi vsakič, ko uporabnik želi pogledati svoj urnik, le tega zagnali. Zato smo v okviru aplikacije s pomočjo knjižnice **node-cron** naredili cron job, ki se izvede vsakih 24 ur (vsak dan ob polnoči). Podatki se nato shranijo v bazo, od koder se uporabniku pošljejo v bolj doglednem času. 

`cron.schedule('0 0 * * *', async () => {
  console.log('Updating schedule...')
  await updateSchedule();
  console.log('Schedule updated.')
});`

### Serviranje podatkov končnim uporabnikom




