# BACKEND

## Navodila za lokalen zagon projekta

Za lokalen zagon projekta potrebujete na svoji napravi nameščen node in npm. Če nimate, lahko nalužite [tukaj](https://nodejs.org/en/download/package-manager). Nato si klonirajte backend del projekta z ukazom

`git clone https://github.com/feri-jager-boys/feri-schedule-backend.git`

Odprite projekt in si naložite potrebne npm pakete:

`npm install`

Nato morate dodati svojo lokalno podatkovno bazo. Aplikacija je narejena tako, da bo podpirala konekcijo z MongoDB bazo. Če baze še nimate, si jo lahko zastonj ustvarite [tukaj](https://cloud.mongodb.com/). Nato v datoteki **database/connectionInfo.js** spremenite podatke in aplikacija se bo povezala na vašo lokalno podatkovno bazo. Lahko pa tudi ustvarite katero drugo bazo (npr. mysql), ampak boste v tem primeru morali spremeniti kodo za ustvarjanje povezave do baze in vso kodo, ki komunicira z bazo.

<br>

---

## Cilj projekta

Namen samega projekta je narediti boljši vmesnik za urnike na FERI-ju. V ta namen pa je potrebno najprej pridobiti podatke o tem, kako urnik izgleda. Ker nismo našli nobenega odprtega API-ja, ki bi kaj takšnega ponujal, smo se odločili za metodo "scraping". To je metoda, pri kateri iz HTML-ja strani pridobimo vse potrebne podatke. Uporabili smo knjižnico **puppeteer**. Te podatke je nato treba v primerni obliki servirati frontend delu, ki jih potem prikaže.

<br>

---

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

<br>

---

## Delovanje projekta

### Model podatkovne baze

![er-2](https://github.com/user-attachments/assets/9765840c-322e-4d73-8b88-edc60588eabf)

Najpomembnejša tabela je **schedule**. V tej tabeli so shranjeni vsi podatki o posamezni postavki na urniku, ki se potem prikažejo v naši aplikaciji. Seveda pa si ne želimo naenkrat prikazati vseh podatkov za vse programe in letnike, ampak samo tistega, ki si ga uporabnik želi. V ta namen imamo tabeli **program**, ki shranjuje vse programe na FERI-ju in **grade**, ki shranjuje vse povezave programov in letnikov, npr. za program Računalništvo in informacijske tehnologije (UNI) so v tej tabeli trije vnosi - za vsak letnik ena. Tabela grade je nato povezana s tabelo schedule, kar pomeni, da lahko uporabniku v enem trenutku vrnemo le podatke o urniku ene izmed teh konfiguracij. Prav tako ima tabela schedule polje week, tako da lahko za potrebe tedenskega pregleda vrnemo podatke le za en teden.

Prav tako imamo tabelo **user**, kjer so definirani uporabniki naše aplikacije. Ti uporabniki imajo shranjen tudi svoj grade, kar pomeni, da ko je uporabnik enkrat prijavljen, lahko pridobi le podatke za svoj razred, npr. RIT MAG 1. letnik.

<br>

### Pridobivanje podatkov s pomočjo "scrapinga"

V datoteki **/implementations/scraper.js** je vsa logika, uporabljena v namen pridobivanja podatkov.

Za scraper se uporablja knjižnjica puppeeter, ki v ozadju odpre (headless) browser in oponaša klikanje uporabnika. Med klikanjem se stvari berejo in shranjujejo v našo podatkovno bazo.

Najprej se odpre glavna stran <https://www.wise-tt.com/wtt_um_feri/index.jsp>. Prebere seznam programov iz dropdown menija ter začne tako, da izbere prvega. Naslednji korak je izbrati letnik ter da se teden premakne na prvi teden. Ko so ti trije podatki izbrani, se prebere stran urnika.

<img width="357" alt="Screenshot 2024-11-11 at 4 28 52 PM" src="https://github.com/user-attachments/assets/105ed589-8469-4732-986c-5effaed31f0e">

Branje urnika poteka tako da klikne na vsak vnos in prebere njegove podatke iz modalnega okna.
<img width="804" alt="Screenshot 2024-11-11 at 4 29 51 PM" src="https://github.com/user-attachments/assets/38175c0c-7c53-4ede-aa7b-b570288d04e0">

Ta postopek se ponavalja za vse kombinacije programa, letnika in tedna.

> NOTE: za točno delovanje puppeter zahteva čakanje med raznimi akcijami kot so kliki, zato lahko branje traja dolgo

<br>

### CRON

Ker je sam proces pridobivanja podatkov precej dolgotrajen, ne bi bilo smiselno, da bi vsakič, ko uporabnik želi pogledati svoj urnik, le tega zagnali. Zato smo v okviru aplikacije s pomočjo knjižnice **node-cron** naredili cron job, ki se izvede vsakih 24 ur (vsak dan ob polnoči). Podatki se nato shranijo v bazo, od koder se uporabniku pošljejo v bolj doglednem času. 

`cron.schedule('0 0 * * *', async () => {
  console.log('Updating schedule...')
  await updateSchedule();
  console.log('Schedule updated.')
});`

**Proces je mogoče tudi ročno zagnati, in sicer z GET klicom na /update/schedule.**

<br>

# API

## Avtentikacija uporabnikov

Avtentikacija uporabnikov poteka s pomočjo JWT tokenov. Ko se uporabnik prijavi, se zanj ustvari nov JWT token. Ta token vsebuje podatke o njem, ki nam omogočajo, da lahko ob prijavi takoj vemo, katera je njegova privzeta konfiguracija. Torej, ko se uporabnik prijavi, mu lahko takoj prikažemo njegov urnik.

Imamo 4 endpointe

### POST /users/register 

Registracija uporabnika v naš sistem. Za kriptiranje gesel uporabljamo knjižnico **bcrypt**.

Request
```json
{
    "username": "testuser",
    "email": "test@test.com",
    "password": "test2024!"
}
````

Response

- Success: 201 status code

<br>

### POST /users/login

Prijava uporabnika. Najprej preverimo, če obstaja in če je vnesel pravilno geslo. Če je, mu vrnemo JWT token.

Request
```json
{
    "username": "testuser",
    "password": "test2024!"
}
```

Response
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2NzMyMjc4Y2VjYjJlMTU0ZWFjNzI4NDgiLCJ1c2VybmFtZSI6InRlc3R1c2VyMiIsImlhdCI6MTczMTM0MDIzOH0.5y1CvcapZQZRupG_5lA37e1dxjBhu2r4_fHD1qIS9XI"
}
```

<br>

### GET /users/getLoggedInUser

Glede na poslan token pridobimo uporabnika, ter ga vrnemo.

Request

HTTP Header:
```
Authorization          eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2NzMyMjc4Y2VjYjJlMTU0ZWFjNzI4NDgiLCJ1c2VybmFtZSI6InRlc3R1c2VyMiIsImlhdCI6MTczMTM0MDIzOH0.5y1CvcapZQZRupG_5lA37e1dxjBhu2r4_fHD1qIS9XI
```

Response

```json
{
  "id": "6732278cecb2e154eac72848",
  "username": "testuser"
}
```

<br>

### POST /users/updateUserGrade

Ko prijavljen uporabnik izbere svoj razred se ta shrani v bazo.

Request

HTTP Header:
```
Authorization          eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2NzMyMjc4Y2VjYjJlMTU0ZWFjNzI4NDgiLCJ1c2VybmFtZSI6InRlc3R1c2VyMiIsImlhdCI6MTczMTM0MDIzOH0.5y1CvcapZQZRupG_5lA37e1dxjBhu2r4_fHD1qIS9XI
```

```json
{
  "grade": "672f9cecd2755aeff565cf72"
}
```

Če je request prazen se zgolj vrne uporabnikova trenutna konfiguracija.

Response

```json
{
  "id": "6732278cecb2e154eac72848",
  "username": "testuser2",
  "grade": "673228a9ecb2e154eac7284d"
}
```

<br>

## Serviranje podatkov končnim uporabnikom

Za namen serviranja podatkov imamo 3 endpointe

### GET /schedule/getPrograms

Vrne vse programe in njihove pripadajoče letnike.

Response:
```json
[
    {
        "id": "672f9cecd2755aeff565cf6f",
        "name": "ELEKTROTEHNIKA (BV10)",
        "gradeItems": [
            {
                "grade": 1,
                "gradeId": "672f9cecd2755aeff565cf72",
                "groups": [
                    "E 1 VS SV 1. sk.",
                    "E 1 VS SV 2. sk",
                    "E 1 VS LV 3. sk.",
                    "E 1 VS LV 4. sk.",
                    "E 1 VS LV 5. sk.",
                ],
                "subjects": [
                    "MATERIALI IN TEHNOLOGIJE",
                    "MATEMATIKA I",
                    "OSNOVE ELEKTROTEHNIKE I",
                    "MERITVE",
                    "FIZIKA I"
                ]
            }
        ]
    }
]
```

<br>

### /schedule/getFullForUser/:week

Pridobimo tedenski urnik za uporabnika. Če uporabnik pošlje veljaven JWT token, se mu vrne urnik za izbran teden za njegov razred, sicer napaka.

<br>

### GET /schedule/getFull/:grade/:week

Vrne tedenski urnik za izbran razred brez potrebe po tem, da smo prijavljeni.

```json
[
    {
        "_id": "672f9cf1d2755aeff565cf80",
        "gradeId": "672f9cecd2755aeff565cf72",
        "professor": "JAKOB VIZJAK",
        "classroom": "A-301",
        "type": "SV",
        "groups": [
            "E 1 VS"
        ],
        "subject": "MATERIALI IN TEHNOLOGIJE",
        "day": 1,
        "hourFrom": "18:00",
        "hourTo": "20:00",
        "week": 1,
        "createdAt": "2024-11-09T17:35:02.160Z",
        "updatedAt": "2024-11-09T17:35:02.160Z"
    }
]
```