# FRONTEND

## Tehnologije za lokalni zagon projekta

- **Node.js** in **npm**  
  Prenos: [Node.js](https://nodejs.org/en/download/package-manager) (npm je vključen v Node.js)

- **Ionic Framework**  
  ```bash
  npm install -g @ionic/cli
  ```
  Dokumentacija: [Ionic Framework](https://ionicframework.com/docs/)

## Koraki za lokalni zagon projekta

1. Klonirajte repozitorij z Git  
   ```bash
   git clone git@github.com:feri-jager-boys/feri-schedule-frontend.git
   ```
2. Pojdite v mapo projekta
   ```bash
   cd feri-schedule-frontend
   ```
3. Namestite odvisnosti
   ```bash
   npm install
   ```
4. Zaženite projekt z Ionic
   ```bash
   ionic serve
   ```
Aplikacija bo zagnana na lokalnem strežniku in bo dostopna na [http://localhost:8100](http://localhost:8100).


## Predstavitev projekta

Ta projekt omogoča enostaven pregled urnikov na FERI-ju.  
Aplikacija uporabnikom omogoča ogled urnika, izbiro programa in letnika ter dodajanje lastnih opomb/opravil.  
Prav tako vključuje funkcionalnosti za registracijo in prijavo uporabnika ter prilagoditev pogleda na urniku, kar omogoča lažje sledenje in upravljanje urnika.  

### Glavne funkcionalnost vključujejo:

- **Prijava in Registracija uporabnikov**  
  Prijavni obrazec za obstoječe uporabnike, ki uporablja JWT za obvladovanje seje.  
  Obrazec za registracijo novega uporabnika, kjer uporabnik vnese svoje podatke (uporabniško ime in geslo).

- **Uporabniške nastavitve**  
  Obrazec za urejanje uporabniških nastavitev, kjer lahko uporabniki posodobijo svojo konfiguracijo, npr. spremenijo program ali letnik.  
  Seznam predavanj in računalniških vaj za vsak predmet, uporabniku omogoča filtriranje svojih skupin.

- **Urnik**
  Tedenski pregled urnika, prilagojen uporabnikovi konfiguraciji (tip programa in letnik).  
  Uporabniki lahko filtrirajo predavanja in računalniške vaje, da si prilagodijo prikaz urnika glede na svoje potrebe.

- **Koledar**
  Uporabniku omogoča izbiro datuma ter dodajanje lastnih opomb in opravil, kar omogoča enostavno sledenje pomembnim dogodkom in nalogam.

- **Integracija z API-jem**
  Za pridobivanje podatkov iz baze in izvajanje operacij na strani uporabnika (prijava, pridobivanje urnika, itd.) bo frontend potreboval ustrezne klice 
  API-ja:  
  ```GET /users/getLoggedInUser``` – za pridobivanje podatkov o uporabniku.  
  ```GET /schedule/getPrograms``` – za pridobivanje urnika za izbran program in letnik.  
  ```POST /users/login``` in ```POST /users/register``` - za avtentikacijo uporabnika.

- **Uporabniški vmesnik**  
  Uporaba [Ionic komponent](https://ionicframework.com/docs/components).  
  Reaktivni dizajn (responsive design) za mobilne naprave in različne velikosti zaslonov.

