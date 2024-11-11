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


## Glavne funkcionalnosti

### Prijava in Registracija uporabnikov
Prijavni obrazec za obstoječe uporabnike, ki uporablja JWT za obvladovanje seje.  
Obrazec za registracijo novega uporabnika, kjer uporabnik vnese svoje podatke (uporabniško ime in geslo).  
![obrazec za registracijo](https://github.com/user-attachments/assets/05778192-6520-4a11-84f5-d14566b1ae96)
![obrazec za prijavo](https://github.com/user-attachments/assets/dd7d0023-8de1-4a91-b856-7b2be78fb6ee)

**Registracija uporabnika**  
  - **API klic**: Ko uporabnik izpolni obrazec za registracijo, se podatki pošljejo na strežnik za ustvarjanje novega uporabniškega računa.  
  - **URL**:
    ```http
    POST http://localhost:3080/users/register
    ```
  - **Podatki, ki se pošljejo v telo zahtevka (request body)**
    - ```username```: Uporabniško ime uporabnika
    - ```email```: Elektronski naslov uporabnika
    - ```password```: Geslo uporabnika

**Prijava uporabnika**  
  - **API klic**: Ko uporabnik izpolni obrazec za prijavo, se podatki pošljejo na strežnik za pridobitev uporabniškega računa.  
  - **URL**:
    ```http
    POST http://localhost:3080/users/login
    ```
  - **Podatki, ki se pošljejo v telo zahtevka (request body)**
    - ```username```: Uporabniško ime uporabnika
    - ```password```: Geslo uporabnika


### Uporabniške nastavitve  
Obrazec za urejanje uporabniških nastavitev, kjer lahko uporabniki posodobijo svojo konfiguracijo (npr. spremenijo program ali letnik).  
Po potrditvi izbire se podatki posodobijo v ```ProgramDataSharingService``` za uporabo v drugih delih aplikacije (stran timetable).  

**Pridobivanje Podatkov o programih in letnikih**  
  - **API klic**: Aplikacija pridobi programe, letnike in skupine računalniških vaj s klicem na API.
  - **URL**:
    ```http
    GET http://localhost:3080/schedule/getPrograms
    ```
**Shranjene lastnosti v ProgramDataSharingService**
  - ```selectedGradeId```: ID izbranega programa in letnika, uporabljen za API klice.
  - ```selectedProgram```: Ime programa, ki ga je uporabnik izbral.
  - ```selectedYear```: Letnik, ki ga je izbral uporabnik.
  - ```classes```: Seznam predmetov, ki jih uporabnik obiskuje.


### Urnik 
Tedenski pregled urnika, ki je prilagojen uporabnikovi izbrani konfiguraciji.  
Podatki o izbranem programu in letniku so shranjeni v ```ProgramDataSharingService```.

**Pridobivanje Podatkov o Urniku**  
  - **API klic**: Aplikacija pridobi urnik s klicem na API, ki vrača podatke na podlagi uporabnikove izbire programa, letnika in tedna.
  - **URL**:
    ```http
    GET http://localhost:3080/schedule/getFull/{selectedGradeId}/{timetableWeekNum}
    ```
  - **Parametri URL**
    - ```selectedGradeId```: ID izbranega programa in letnika uporabnika.
    - ```timetableWeekNum```: Številka tedna, za katerega želi uporabnik pridobiti urnik (prvi teden študijskega leta ima številko/index 0)


### Koledar
Uporabniku omogoča izbiro datuma ter dodajanje lastnih opomb in opravil, kar omogoča enostavno sledenje pomembnim dogodkom in nalogam.

### Integracija z API-jem 
Za pridobivanje podatkov iz baze in izvajanje operacij na strani uporabnika (prijava, pridobivanje urnika, itd.) uporabimo ustrezne klice API-ja.  
Za podrobnosti o vseh API klicih in parametrih si oglejte [dokumentacijo API-ja](https://github.com/feri-jager-boys/feri-schedule-docs/wiki/Backend#api).

### Uporabniški vmesnik
Uporaba [Ionic komponent](https://ionicframework.com/docs/components).  
Reaktivni dizajn (responsive design) za mobilne naprave in različne velikosti zaslonov.

