# Totalforsvaret Ressursportal

IS-200 / IS-201 / IS-202 – Kriseberedskap, ressurs- og behovsportal for Totalforsvaret.

## Om Prosjektet

BeredskapsPortalen (tidligere Nabohjelp) er en ASP.NET Core MVC-applikasjon utviklet som et gruppeprosjekt.

Innbyggere melder behov, frivillige registrerer ressurser, og kommunens kriseledelse ser begge deler på et kart og kobler dem sammen.

## Gruppe 15

| Navn | E-post | GitHub | Ansvarsområde |
|---|---|---|---|
| Marceli Majcher | marcelim@uia.no | VlexUIA | Ressurser, design og layout |
| Ayat Youssef Farhat | ayatyf@uia.no | ayatfarhat | Kart, tildeling og matching |
| Hassan Al-Musawi | hsalmusawi@uia.no | Hassanmufc | Innlogging, roller og sikkerhet |
| Torbjørn Pedersen | torbjornp@uia.no | TorbjornPedersen | Datamodell og database |
| Thea Marie Stendal-Karlsen | theamste@uia.no | Elarixx | Infrastruktur og sanntid |
| Christian Eretveit | christiae@uia.no | INeedThing | Behov og statusflyt |

## Hovedfunksjoner

- **Ressurser:** frivillige registrerer utstyr, kjøretøy, lokaler eller innsats med type, kommune, adresse, posisjon på kart og bilde. Det viktigste er påkrevd: type, kommune, adresse, når ressursen er tilgjengelig, beskrivelse, og navn og telefon til en kontaktperson. «Tilgjengelig fra» er fylt inn med tiden nå, så brukeren slipper feilen for en tid som har vært. Eieren (og Kommune/Admin) kan endre og slette ressursen. En ressurs som er eller har vært tildelt, kan ikke slettes.
- **Behov:** innbyggere melder behov med type, hast, posisjon, kommune og kontaktinfo. Beskrivelsen får forslag etter type. Behovet kan endres og trekkes tilbake så lenge det ikke er tildelt, og statusen følges under «Mine behov».
- **Statushistorikk:** hvert behov viser når det ble meldt og hver statusendring etterpå (for eksempel «Under vurdering» og «Tildelt: Aggregat»). Den som meldte behovet, ser historikken under «Mine behov». Kriseledelsen ser den i behovskøen, sammen med hvem som gjorde endringen. Endringene lagres i `Models/StatusEndring.cs`.
- **Behovskø og statusflyt:** Kommune og Admin ser alle behov med posisjon (kommune og punkt på kart), nyeste først, og flytter dem gjennom Ny → Under vurdering → Tildelt → Løst (eller Avvist). Køen er delt i fanene Åpne, Pågår, Lukket og Alle og kan filtreres på type, hast og kommune og sorteres med akutte først. Reglene ligger i `Models/BehovStatusflyt.cs`.
- **Ressursliste** (`/Ressurs/Oversikt`): Kommune og Admin ser alle ressursene, delt i Tilgjengelige og Tildelte, med filter på type og kommune.
- **Kommune fra kartet:** når brukeren trykker «Bruk min posisjon» eller på kartet, slår siden opp kommunen og nærmeste adresse hos Kartverket og fyller dem inn. Kommunen kan også skrives inn selv (med forslag mens man skriver).
- **Menyer:** innloggede har en brukermeny (Min konto, Mine behov, Mine ressurser, Logg ut). Kommune og Admin har i tillegg menyen «Kriseledelse» med behovskø, ressursliste, tildeling og Kommandobro.
- **Tildeling og matching:** løsningen foreslår ressurser som passer til behovstypen. Når et behov markeres som løst, blir ressursene ledige igjen.
- **Angre tildeling:** en tildeling kan angres så lenge behovet har status «Tildelt», fra resultatsiden eller fra behovskøen. Ressursen blir ledig igjen, behovet går tilbake til «Under vurdering» (eller blir stående som «Tildelt» hvis en annen ressurs fortsatt er tildelt), og angringen står i historikken.
- **Varsel om tildeling:** når en ressurs blir tildelt, får eieren et varsel på forsiden og på «Mine ressurser», og et tall på brukermenyen. Varselet forsvinner når eieren trykker «Jeg har sett det» (`Services/Tildelingsvarsel.cs`). Varselet vises på nettsiden; appen sender ikke e-post.
- **Mine registreringer:** innloggede får en snarvei på forsiden til «Mine behov» og «Mine ressurser». De to sidene har hver sin farge (rød for behov, grønn for ressurser), både i menyen, på Min konto og i overskriften, så de er lettere å skille.
- **Ressursliste per kommune:** Kommune og Admin kan filtrere på fylke eller kommune og skrive ut listen (eller lagre som PDF).
- **Ønskede ressurser:** kriseledelsen legger ut hva de trenger, og frivillige kan registrere en ressurs rett fra ønsket.
- **Kommandobro:** kart og tall over aktive behov og ressurser for kriseledelsen.
- **Sanntid (SignalR):** når et behov eller en ressurs blir meldt, endret, tildelt eller slettet, får alle åpne nettlesere beskjed med en gang. Kartet på Kommandobro henter nye data av seg selv. Behovskøen, «Mine behov» og ressurslisten viser meldingen «Det kan ha kommet endringer i listen» med knappen «Oppdater listen», så det brukeren holder på med (filter, åpen historikk) ikke forsvinner. Beskjeden inneholder ingen personopplysninger, bare at noe er endret.
- **«Annet» med egen tekst:** finnes ikke typen i lista, velger brukeren «Annet» og skriver hva det er. Gjelder behov, ressurser og ønskede ressurser.
- **Søk** (`/Sok`): alle kan søke i sidene og i «Spørsmål og svar». Innloggede får også treff i behov og ressurser: frivillige i sine egne, Kommune og Admin i alle.
- **Infosider:** spørsmål og svar, personvernerklæring, vilkår for bruk, cookies og tilgjengelighetserklæring, med «Sist oppdatert»-dato. En egen side for «Siden finnes ikke» (404) har søk og lenker videre.
- **Nødnumre:** 110, 112 og 113 øverst på alle sider er knapper som ringer nummeret på mobil.

## Drift og kjøring

### Forutsetninger

Applikasjonen kan kjøres på to måter:

| | Med Docker (anbefalt) | Uten Docker |
|---|---|---|
| **Må være installert** | [Docker Desktop](https://www.docker.com/products/docker-desktop/) og [Git](https://git-scm.com/) | [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0), Docker Desktop og Git |
| **Startes med** | `docker compose up --build` | `docker compose up -d mariadb` og `dotnet run` |
| **Åpnes på** | <http://localhost:8080> | <http://localhost:5144> |
| **Brukes til** | Vanlig kjøring og testing | Utvikling |

> [!IMPORTANT]
> Docker Desktop må være startet før du kjører `docker compose`.

> [!NOTE]
> **Windows:** Docker Desktop krever WSL 2. Installasjonen spør om det. Ellers kan du kjøre `wsl --install` i PowerShell som administrator og starte maskinen på nytt. Kommandoene i denne README-en virker likt i PowerShell, Git Bash og Terminal på Mac.
Begge bruker den samme MariaDB-databasen for brukere, behov, ressurser, tildelinger og ønskede ressurser. Bilder av ressurser lagres som filer i `wwwroot/uploads/ressurser/`. Kjør bare én av kjøremåtene om gangen.

### Starte applikasjonen med Docker

```bash
git clone https://github.com/ayatfarhat/-totalforsvaret-ressursportal.git ressursportal
cd ressursportal
docker compose up --build
```

Åpne deretter <http://localhost:8080> i nettleseren.

> [!TIP]
> Første gang tar det noen minutter, fordi Docker må laste ned .NET- og MariaDB-bildene.

`docker compose` starter to containere: selve webapplikasjonen og en MariaDB-database. Applikasjonen kjører databasemigrasjoner automatisk ved oppstart, så databasen er klar til bruk med det samme.

### Stoppe Applikasjonen

Trykk `Ctrl + C` i terminalen. For å fjerne containerne helt:

```bash
docker compose down
```

Databasen beholdes i et Docker-volum.

> [!CAUTION]
> Kommandoen under sletter databasen og alle data i den permanent.

```bash
docker compose down -v
```

### Testbrukere

Når appen kjører i utviklingsmodus (`Development`, som Docker og `dotnet run` bruker), opprettes tre testbrukere ved oppstart:

| E-post | Passord | Rolle |
|---|---|---|
| admin@test.no | Admin123! | Admin |
| kommune@test.no | Kommune123! | Kommune |
| privatperson@test.no | Privat123! | Frivillig |

> [!WARNING]
> Passordene står i klartekst i denne fila. Derfor opprettes disse brukerne aldri i produksjon.

Tilgangsstyringen i appen bruker rollene `Admin`, `Kommune` og `Frivillig`.

### Docker-oppsett

Applikasjonen bygges med en Dockerfile i to steg: først bygges appen med .NET SDK, deretter kopieres det ferdige resultatet over i et mindre bilde som bare kjører appen. Containeren lytter på port 8080.

Statiske filer (CSS, JavaScript og Bootstrap) ligger i standardmappen `wwwroot`, som `dotnet publish` tar med automatisk.

Databasen er MariaDB, som kjører i en egen container definert i `docker-compose.yml`. Data lagres i et eget Docker-volum og overlever både at containeren stoppes og startes på nytt.

Krypteringsnøklene ligger i volumet `nabohjelp_nokler`, adskilt fra databasen (se «Kryptering av personopplysninger»).

### Kjøre uten Docker

Dette krever .NET 9 SDK. Databasen må fortsatt kjøre, og startes i Docker:

```bash
docker compose up -d mariadb
dotnet run
```

`-d` gjør at databasen kjører i bakgrunnen. Terminalen viser adressen applikasjonen kjører på, for eksempel:

```text
http://localhost:5144
```

### Hvis det ikke virker

| Problem | Løsning |
|---|---|
| `no configuration file provided: not found` | Du står ikke i prosjektmappen. Gå inn i mappen som har `docker-compose.yml` (`cd ressursportal`) og prøv igjen. |
| `Cannot connect to the Docker daemon` eller kommandoen blir hengende | Docker Desktop er ikke startet. Start den og vent til den står som kjørende. |
| `port is already allocated` eller `address already in use` for 8080 | Et annet program bruker porten. Endre `"8080:8080"` under `web` i `docker-compose.yml` til for eksempel `"8081:8080"`, og åpne <http://localhost:8081>. |
| Samme feil for 3306 (ofte en MySQL eller MariaDB du har installert fra før) | Endre `"3306:3306"` under `mariadb` til `"3307:3306"`. Appen i Docker merker ingen forskjell, fordi den snakker med databasen inne i Docker (`Server=mariadb`). Kjører du uten Docker, må du også endre `Port=3306` til `Port=3307` i `appsettings.json`. |
| Testbrukerne kan ikke logge inn | De lages bare i `Development`, som `docker-compose.yml` allerede bruker. Har du en database fra en eldre versjon, start med en tom database: `docker compose down -v` og så `docker compose up --build`. **`-v` sletter alle data.** |
| Første oppstart tar lang tid | Docker laster ned .NET- og MariaDB-bildene første gang. Appen er klar når terminalen viser `Now listening on: http://[::]:8080`. |
| Windows: `WSL 2 installation is incomplete` eller Docker starter ikke | Kjør `wsl --update` i PowerShell som administrator og start Docker Desktop på nytt. |
| Kartet er grått, men markørene vises | Kartbildene hentes fra OpenStreetMap og krever internett. Markørene og resten av appen virker uten. |

## Navigasjon i applikasjonen

![Navigasjonskart: hva hver rolle kan nå](docs/navigasjonskart.png)

*Hva hver rolle kan nå. Den uthevede veien er tildelingen, som er kjernen i systemet.*

Alle sider har den samme toppen: nødnumrene 110, 112 og 113, språkknappen («English» / «Norsk») og menyen. Bunnen av siden har lenker til spørsmål og svar, personvern, vilkår, cookies og tilgjengelighetserklæringen. Hva man ser i menyen, avhenger av rollen.

**Uten å være logget inn**
- Menyen har «Forside», «Ressurser» og «Søk».
- Forsiden har to innganger: «Jeg trenger hjelp» og «Jeg kan hjelpe». Begge krever innlogging. Man sendes til innloggingssiden og kommer tilbake til skjemaet etterpå.
- Har man ikke konto, trykker man «Registrer deg» og får rollen Frivillig.

**Frivillig** (testbruker `privatperson@test.no`)
- **Melde behov:** «Jeg trenger hjelp» eller «Meld behov», fyll ut skjemaet, og man får en kvittering. Under «Mine behov» ser man statusen og historikken.
- **Registrere ressurs:** «Jeg kan hjelpe» eller «Registrer en ressurs», fyll ut skjemaet, og man får en kvittering. Under «Mine ressurser» kan man endre eller slette ressursen.
- Brukermenyen (e-posten øverst til høyre) har «Min konto», «Mine behov», «Mine ressurser» og «Logg ut».
- Når en ressurs blir tildelt, får eieren et varsel på forsiden og på «Mine ressurser». Det forsvinner når man trykker «Jeg har sett det».

**Kommune** (testbruker `kommune@test.no`)

Får i tillegg menyen «Kriseledelse» med «Behovskø», «Ressursliste», «Tildeling» og «Kommandobro». Slik går et behov fra meldt til løst:
1. **Behovskø**, fanen «Åpne»: trykk «Start vurdering» på behovet.
2. **Tildeling**: trykk «Finn ressurs» på behovet. Siden «Match ressurs» viser ressursene som passer, nærmeste først. Det samme kan gjøres ved å trykke på behovet på kartet i Kommandobro.
3. Trykk «Tildel ressurs». Ble det feil, trykker man «Angre tildeling» på resultatsiden eller i behovskøen.
4. Når hjelpen er gitt: **Behovskø**, fanen «Pågår», trykk «Marker som løst». Ressursen blir ledig igjen.

Under «Ressursliste» ser man alle ressursene og kan skrive ut en liste per fylke eller kommune. Under «Ønskede ressurser» (lenke i bunnen av siden) kan kommunen legge ut hva den trenger.

**Admin** (testbruker `admin@test.no`)

Har alt Kommune har, og i tillegg «Brukere» i menyen «Kriseledelse»: endre roller, låse kontoer, nullstille 2FA, slette brukere og lage invitasjonslenker (se «Administrasjon av brukerkontoer»).

## Teknologi

Prosjektet bruker:

- ASP.NET Core MVC
- .NET 9
- C#
- Razor
- HTML
- CSS
- JavaScript
- Bootstrap
- Leaflet
- OpenStreetMap
- Kartverkets åpne API-er (kommune og adresse fra et punkt på kartet)
- MariaDB
- Entity Framework Core (migrasjoner)
- Docker og Docker Compose
- Git og GitHub

## Systemarkitektur

![Arkitekturdiagram for BeredskapsPortalen](docs/Arkitektur.png)

Prosjektet følger MVC-arkitekturen. Hver funksjon har sin egen Controller, View-mappe og (ved behov) en egen Model eller ViewModel:

| Funksjon | Controller | Views | Model / ViewModel |
|---|---|---|---|
| Innlogging og konto | `AccountController` | `Views/Account/` | `LoginViewModel`, `RegisterViewModel`, `KontoViewModel`, `TofaViewModel`, `EndrePassordViewModel`, `SlettKontoViewModel` |
| Brukeradministrasjon | `AdminController` | `Views/Admin/` | `AdminBrukerViewModel` |
| Ressurser (registrere, endre, slette, ressursliste, utskrift) | `RessursController` | `Views/Ressurs/` | `Ressurs`, `RessursFormViewModel`, `RessursListeViewModel`, `RessursUtskriftViewModel`, `Fane`, `Kommuner` |
| Ønskede ressurser | `OnsketRessursController` | `Views/OnsketRessurs/` | `OnsketRessurs` |
| Behov (melde, endre, trekke tilbake, kø med faner og filter, statushistorikk) | `BehovController` | `Views/Behov/` | `Behov`, `StatusEndring`, `BehovViewModel`, `BehovListeViewModel`, `HistorikkViewModel`, `Fane`, `BehovStatusflyt` |
| Tildeling, matching og angre tildeling | `TildelingController` | `Views/Tildeling/` | `TildelingViewModel` |
| Kommandobro og kart | `KommandobroController` | `Views/Kommandobro/` | `MapViewModel`, `KartPunkt` |
| Forside (med varsler og «Mine registreringer»), infosider (personvern, vilkår, cookies, tilgjengelighet, spørsmål og svar), feilsider og språkvalg | `HomeController` | `Views/Home/` | `ForsideViewModel`, `TildelingsvarselViewModel`, `VanligeSporsmal` |
| Søk på nettsiden | `SokController` | `Views/Sok/` | `SokViewModel` |

`Models/` inneholder det som lagres i databasen (`Behov`, `Ressurs`, `Tildeling`, `OnsketRessurs`, `StatusEndring`, `Invitasjon`) og regler som hører til dem (`BehovStatusflyt`, `Kommuner`, `Visningstekst`). `ViewModels/` inneholder klassene som bare brukes til å vise sider og ta imot skjemaer, slik at brukeren aldri sender inn felt som eier, status eller ID direkte til databasen.

Database-tilgangen går gjennom `ApplicationDbContext` i `Data/`, sammen med `SeedData.cs` (testbrukere) og `RoleInitializer.cs` (roller). Selve databasestrukturen styres av migrasjonsfilene i `Migrations/`.

Kode som brukes av flere controllere, ligger i `Services/`:

| Fil | Hva den gjør |
|---|---|
| `Tilgang.cs` | Én regel for hvem som er ansatt (Admin/Kommune, med 2FA når det kreves). Brukes av policyene, controllerne og sidene. |
| `Avstandsberegning.cs` | Luftlinjeavstand mellom behov og ressurs (Haversine-formelen). |
| `KontoService.cs` | Sletter en konto med data, og lager «Last ned mine data» (GDPR). |
| `Ressursbilder.cs` | Sjekker, lagrer, finner og sletter bildene til ressursene (`wwwroot/uploads/ressurser`). Brukes av RessursController og KontoService. |
| `PersonvernOpprydding.cs` | Fjerner kontaktinfo fra gamle, avsluttede behov og sletter gamle invitasjonslenker ved oppstart (GDPR). |
| `Nettstedsok.cs` | Søket på nettsiden: sidene, spørsmål og svar, behov og ressurser. |
| `Nettsted.cs` | Datoen nettsiden sist ble oppdatert (vises nederst), og navnet på cookien for cookie-informasjonen. |
| `Ressursmatching.cs` | Hvilke ressurstyper som passer til hvilke behov, og nærmeste ledige ressurs. Brukes av tildelingen og Kommandobro-kartet. |
| `Invitasjonsregler.cs` | Lager og sjekker invitasjonslenker som gir rollen Kommune eller Admin. |
| `Sikkerhet.cs` | Sikkerhetshoder, fartsgrenser og beskyttelse mot søppelpost (se «Sikkerhetstiltak» under). |
| `Oversetter.cs` | Gir tekst på valgt språk i kode som ikke har `T["..."]`, for eksempel modeller og tjenester. Svarer også på hvilket språk som er valgt. |
| `EksternInnlogging.cs` | Setter opp innlogging med Vipps og Apple (se «Innlogging med Vipps og Apple» under). |
| `Kryptering.cs` | Krypterer personopplysninger før de lagres (se «Kryptering av personopplysninger» under). |
| `Tildelingsvarsel.cs` | Finner tildelingene eieren av en ressurs ikke har sett ennå. Brukes av forsiden, «Mine ressurser» og tallet på brukermenyen. |

### Slik går en forespørsel gjennom koden

Alle sidene følger samme vei. Eksempelet er behovskøen (`/Behov/Ko`):

1. Nettleseren ber om `/Behov/Ko` med en GET-forespørsel. ASP.NET finner `BehovController` og metoden `Ko`. `[Authorize(Policy = "Ansatt")]` slipper bare inn Admin og Kommune.
2. `Ko` henter behovene fra databasen gjennom `ApplicationDbContext` (`_db.Behovsliste`).
3. ASP.NET har allerede fylt en `BehovListeViewModel` med valgene i adressen (fane og kommune). Controlleren kaller `Fyll`, som sorterer behovene, teller dem per fane og plukker ut dem som passer filteret.
4. `return View(modell)` sender modellen til `Views/Behov/Ko.cshtml`, som bare viser det den får. Tekster som status og type hentes fra `Visningstekst`, slik at de blir like på alle sidene.
5. `Views/Shared/_Layout.cshtml` legger menyen og bunnteksten rundt siden, og `T["..."]` bytter teksten til engelsk når det er valgt.

Et skjema går samme vei tilbake: skjemaet sendes med POST til controlleren, ASP.NET fyller en ViewModel og sjekker reglene (`[Required]` og lignende), controlleren kopierer feltene over i modellen og lagrer med `_db.SaveChangesAsync()`.

Kartet er det eneste stedet der JavaScript henter data selv: `wwwroot/js/kart.js` spør `/Kommandobro/Kartdata` hvert 15. sekund og tegner nålene på nytt.

Sanntid går gjennom SignalR. Nettleseren kobler seg til `/oppdateringer` (`Hubs/OppdateringsHub.cs`) med `wwwroot/js/sanntid.js`. Når en controller har lagret en endring, sender den `BehovOppdatert` eller `RessurserOppdatert` til alle med `_hub.Clients.All.SendAsync(...)`. Da henter kartet nye data med en gang, i stedet for å vente på neste runde på 15 sekunder, og listene viser meldingen med «Oppdater listen».

### Filene på toppnivå

| Fil/mappe | Hvorfor den trengs |
|---|---|
| `.github/` | GitHub Actions bygger og tester koden ved hver pull request. |
| `.dockerignore` | Hindrer at `bin/`, `obj/` og opplastede bilder kopieres inn i Docker-bildet. |
| `.gitignore` | Hindrer at byggefiler og lokale innstillinger havner på GitHub. |
| `Controllers/`, `Models/`, `ViewModels/`, `Views/` | MVC-delene av appen. |
| `Data/`, `Migrations/` | Databasen: oppsett, testbrukere, roller og migrasjoner. |
| `Services/` | Kode som brukes av flere controllere (se over). |
| `Hubs/` | `OppdateringsHub.cs`: adressen nettleserne kobler seg til for sanntid (SignalR). |
| `Resources/` | Engelske tekster for språkvalget. |
| `SharedResource.cs` | Tom klasse som gir oversettelsene et navn. Må ligge utenfor `Resources/`, ellers finner ikke appen de engelske tekstene. |
| `Nabohjelp.Tests/` | Enhetstestene. |
| `wwwroot/` | CSS, JavaScript, skrifter, ikoner og bibliotekene Bootstrap, jQuery og SignalR (bare filene som brukes). |
| `libman.json` | Sier hvor SignalR-biblioteket i `wwwroot/lib/signalr/` er hentet fra (Library Manager i Visual Studio). |
| `Properties/launchSettings.json` | Port og miljø når appen startes med `dotnet run`. |
| `appsettings.json`, `appsettings.Development.json` | Innstillinger, og egne innstillinger under utvikling (for eksempel at 2FA ikke kreves). |
| `Dockerfile`, `docker-compose.yml` | Bygger og starter appen og MariaDB i Docker. |
| `Nabohjelp.csproj`, `Nabohjelp.slnx` | Prosjektfilen, og løsningsfilen som åpner appen og testene sammen i Visual Studio/Rider. |
| `Program.cs` | Starter appen og setter opp database, innlogging, roller og språk. |

## Database

Databasen er MariaDB. Strukturen styres av migrasjonene i `Migrations/`, som appen kjører selv ved oppstart. Tabellene som hører til appen:

| Tabell | Hva den lagrer |
|---|---|
| `Behovsliste` | Behovene: type, hast, status, posisjon, kommune og kontaktinfo (telefon og e-post er kryptert) |
| `Ressurser` | Ressursene: type, posisjon, når de er tilgjengelige, status og kontaktperson (navn og telefon er kryptert) |
| `Tildelinger` | Hvilken ressurs som ble tildelt hvilket behov, hvem som gjorde det, når, og om eieren har sett varselet |
| `StatusEndringer` | Historikken til hvert behov: fra og til status, tid og hvem som endret |
| `OnskedeRessurser` | Ressurser kriseledelsen ønsker seg |
| `Invitasjoner` | Invitasjonslenker til rollene Kommune og Admin (bare et fingeravtrykk av koden) |
| `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles` m.fl. | Brukere og roller, laget av ASP.NET Core Identity |

```mermaid
erDiagram
    Behovsliste ||--o{ Tildelinger : "RESTRICT"
    Ressurser ||--o{ Tildelinger : "RESTRICT"
    AspNetUsers ||--o{ Tildelinger : "tildelte, RESTRICT"
    Behovsliste ||--o{ StatusEndringer : "CASCADE"
    AspNetUsers ||--o{ AspNetUserRoles : "CASCADE"
    AspNetRoles ||--o{ AspNetUserRoles : "CASCADE"
```

**Hva skjer når noe slettes?** Hver fremmednøkkel har en regel (satt i `Data/ApplicationDbContext.cs`):

| Fremmednøkkel | Regel | Betyr |
|---|---|---|
| `Tildelinger` → `Behovsliste`, `Ressurser` og `AspNetUsers` | RESTRICT | Et behov, en ressurs eller en bruker kan ikke slettes så lenge en tildeling viser til dem. Tildelingene er historikk for kriseledelsen og skal ikke forsvinne. |
| `StatusEndringer` → `Behovsliste` | CASCADE | Slettes et behov, slettes historikken med det. |
| Identity-tabellene → `AspNetUsers` og `AspNetRoles` | CASCADE | Slettes en bruker, forsvinner rollene og innloggingene hennes. |

Hvem som eier et behov eller en ressurs (`OpprettetAvBrukerId`), har **ingen** fremmednøkkel. Eierskapet sjekkes i koden, og `Services/KontoService.cs` sletter brukerens behov og ressurser før kontoen. Sletter man en bruker direkte i databasen, blir ressursene liggende uten eier (se «Integritetstester» under «Testing»).

## Kartfunksjonalitet

Kartet viser en oversikt over registrerte ressurser og aktive behov, direkte på Kommandobro-siden. Det oppdateres av seg selv: med en gang noe endres (SignalR), og ellers hvert 15. sekund. Det er laget med Leaflet og bruker kartdata fra OpenStreetMap.

Oversiktskartet er bare tilgjengelig for brukere med rollen `Admin` eller `Kommune`, på samme måte som resten av Kommandobro. Skjemaene for å melde behov og registrere ressurs har i tillegg et eget, lite kart der brukeren velger posisjon.

### Hvordan kartfunksjonen fungerer

1. Brukeren logger inn som `Admin` eller `Kommune` og åpner Kommandobro.
2. `KommandobroController` henter ressurser med registrert posisjon og aktive behov (ikke løst, avvist eller trukket tilbake) fra databasen.
3. Første gang siden åpnes, sendes punktene til viewet og tegnes på kartet med Leaflet. Etterpå henter `wwwroot/js/kart.js` oppdaterte punkter fra `/Kommandobro/Kartdata`.
4. Fargen viser hva punktet er: rødt er et akutt behov, gult et planlagt behov, grønt en ledig ressurs og grått en ressurs som er tildelt.
5. Et klikk på et punkt åpner en boks med alt om det. Øverst står typen og fargede merker for prioritet og status, og under det når behovet ble meldt (eller kommune og adresse for en ressurs). Beskrivelsen står i en egen grå boks, og telefon og e-post er lenker man kan ringe eller skrive til.
   - **Behov:** nederst står nærmeste ledige ressurs som passer, med avstand i luftlinje (`Services/Ressursmatching.cs`), i en grønn boks. Knappene «Finn ressurs» og «Endre» går rett til tildeling og redigering.
   - **Ressurs:** tilgjengelig fra, navn og telefon, med knappen «Endre».
6. Avstandsfilteret over kartet viser bare punktene innenfor valgt avstand fra et sted man klikker på.

Når brukeren melder et behov (`Views/Behov/Opprett.cshtml`) eller registrerer en ressurs (`Views/Ressurs/_Skjema.cshtml`), velger hen posisjonen på et kart. Et klikk, eller «Bruk min posisjon», plasserer en markør og fyller ut breddegrad og lengdegrad. Siden slår også opp kommunen og nærmeste adresse hos Kartverket og fyller dem inn. Posisjonen lagres sammen med resten av registreringen.

## Universell utforming og responsivt design

Målet er WCAG 2.1 nivå AA.

- **Mobil:** Bootstrap og egne bruddpunkter gjør at sidene virker fra mobil til PC. På små skjermer blir menyen en menyknapp, og kartet tilpasser seg bredden.

- **Tastatur:** alt kan brukes med Tab, Enter og mellomrom. Den første lenken på hver side er «Hopp til innhold», og alt som får fokus, får en tydelig ramme. Spørsmål og svar bruker `<details>`, som virker med tastatur uten JavaScript.
- **Skjermleser:** valgt side i menyen har `aria-current="page"`, ikoner er skjult med `aria-hidden`, og nødnummer-knappene leses opp som «Ring 110, Brann».
- **Kontrast:** tekst har minst 4,5:1 mot bakgrunnen, og kanter rundt felt minst 3:1. Teksten i tomme felt (placeholder) er gjort mørkere for å nå kravet.
- **Sjekket med** [axe-core](https://github.com/dequelabs/axe-core) på alle sidene for alle roller (WCAG 2.1 A og AA): ingen feil.
- **Tilgjengelighetserklæring** på `/Home/Tilgjengelighet` (lenke i bunnen av alle sider): hva som er på plass, hva som ikke virker godt nok ennå (kartet med skjermleser), og hvor man sier fra.

## Innlogging, roller, personvern og språk

### Tilgang for de ulike brukerrollene

| Rolle | Hvem | Tilgang |
|---|---|---|
| Frivillig | Alle nye brukere | Melde behov, registrere ressurser, se og endre sine egne registreringer |
| Kommune | Beredskapsansatte | I tillegg: Kommandobro, behovskø, tildeling, ressursliste per kommune, ønskede ressurser |
| Admin | Systemansvarlig | I tillegg: brukeradministrasjon (`/Admin`) |

Hvem som regnes som ansatt er definert ett sted, i `Services/Tilgang.cs`. `Program.cs` registrerer den som policyen `Ansatt`, og controllerne bruker `[Authorize(Policy = "Ansatt")]` i stedet for å gjenta rollene. Brukeradministrasjonen bruker policyen `Admin`.

### Autentisering for ulike brukergrupper

- **Frivillige:** e-post og passord. 2FA er frivillig, så terskelen for å hjelpe blir lav.
- **Kommune og Admin:** ser personopplysninger om andre, så de kan kreves å logge inn med 2FA. Det styres med `Sikkerhet:KrevTofaForAnsatte` i `appsettings.json`. Innstillingen er `true` i produksjon og `false` i utvikling (`appsettings.Development.json`), så testbrukerne kan brukes uten autentiseringsapp. Når kravet er på, sjekker policyen at innloggingen har merket `amr = mfa`, som Identity legger til når brukeren har brukt 2FA.
- **Felles for alle:** passord lagres som hash, kontoen låses i 5 minutter etter 5 feil passord, innloggings-cookien er `HttpOnly`, og alle skjemaer har `[ValidateAntiForgeryToken]`.
- Rolleendringer og låsing gjelder innen ett minutt, fordi innloggingen sjekkes mot databasen hvert minutt (`SecurityStampValidatorOptions` i `Program.cs`).
- **Vipps og Apple:** knappene «Logg inn med Vipps» og «Logg inn med Apple» finnes på innloggings- og registreringssiden (se «Innlogging med Vipps og Apple» under).

### Sikkerhetstiltak

| Trussel | Tiltak | Hvor i koden |
|---|---|---|
| Gjetting av passord | Kontoen låses i 5 minutter etter 5 feil passord. Maks 10 forsøk per minutt per IP-adresse på innlogging, 2FA-kode, registrering, Vipps/Apple og invitasjoner (feilkode 429) | `Program.cs`, `Services/Sikkerhet.cs` |
| Svake passord | Minst 8 tegn med stor og liten bokstav, tall og spesialtegn, både i skjemaene og i Identity | `RegisterViewModel`, `Program.cs` |
| Stjålet passord | 2FA med autentiseringsapp. Kan kreves for Kommune og Admin (`Sikkerhet:KrevTofaForAnsatte`) | `AccountController`, `Services/Tilgang.cs` |
| Tilgang til andres data | Policyene `Ansatt` og `Admin`, og sjekk av eier før endring og sletting | Controllerne, `Services/Tilgang.cs` |
| Falske skjemaer fra andre nettsider (CSRF) | `[ValidateAntiForgeryToken]` på alle POST-handlinger, og cookies med `SameSite` | Controllerne, `Program.cs` |
| Skript i tekst brukere skriver (XSS) | Razor gjør om all tekst til trygg HTML. Content-Security-Policy bestemmer hvor skript kan hentes fra | Sidene, `Services/Sikkerhet.cs` |
| Siden vist inne i en falsk nettside (clickjacking) | `X-Frame-Options: DENY` og `frame-ancestors 'none'` | `Services/Sikkerhet.cs` |
| Farlige filer lastet opp som bilder | Sjekk av filtype, størrelse (maks 5 MB) og de første bytene i filen. Filnavnet lages av appen | `Services/Ressursbilder.cs` |
| Videresending til falske nettsider etter innlogging | Bare adresser på egen side godtas (`Url.IsLocalUrl`) | `AccountController`, `HomeController` |
| Misbruk av invitasjonslenker | Tilfeldig kode på 32 byte, lagret som SHA-256, kan brukes én gang og går ut | `Services/Invitasjonsregler.cs` |
| Søppelpost fra roboter | Et skjult felt («honningkrukke») i registrering, behov og ressurser. Er det fylt ut, avvises skjemaet. Maks 20 nye behov eller ressurser per minutt for hver bruker | `Services/Sikkerhet.cs`, `Views/Shared/_Honningkrukke.cshtml` |
| Informasjon om serveren | Svarhodet `Server` er fjernet, og feilsider viser ingen detaljer i drift | `Program.cs` |
| Lekket database eller sikkerhetskopi | Telefon, e-post og navn på behov og ressurser lagres kryptert (AES-256). Nøklene ligger utenfor databasen | `Services/Kryptering.cs`, `Data/ApplicationDbContext.cs` |
| Passord på avveie hos oss | Med Vipps og Apple får brukeren ingen konto med passord hos oss | `Services/EksternInnlogging.cs` |

Tiltakene testes av enhetstestene og systemtestene (se «Testing»).

### Administrasjon av brukerkontoer

**Admin (`/Admin`, menyvalget «Brukere»):**
- Se alle brukere med rolle, 2FA-status og om kontoen er låst. Søk på e-post.
- Endre rolle (Frivillig, Kommune eller Admin).
- Låse og låse opp kontoer.
- Nullstille 2FA for brukere som har mistet telefonen.
- Slette brukere med tilhørende behov og ressurser.
- Lage invitasjonslenker (`/Admin/Invitasjoner`) som gir rollen Kommune eller Admin. Lenken gjelder i 1, 3 eller 7 dager og kan brukes én gang. Den som åpner lenken, logger inn eller lager konto og trykker «Ta imot rollen». Databasen lagrer bare et fingeravtrykk (SHA-256) av koden, så lenken vises bare én gang for admin.

Admin kan ikke endre, låse eller slette sin egen konto fra listen, så den siste administratoren ikke kan låse seg selv ute.

**Alle brukere (Min konto):**
- Endre passord (krever nåværende passord).
- Slå 2FA på og av.
- Laste ned egne data og slette kontoen.

### Personvern og GDPR

| Krav i GDPR | Slik er det løst |
|---|---|
| Informasjon om behandlingen | Personvernerklæring på `/Home/Personvern`, vilkår for bruk på `/Home/Vilkar` og cookie-erklæring på `/Home/Cookies`, lenket fra bunnen av alle sider |
| Samtykke | Avkrysning for vilkårene og personvernerklæringen ved registrering |
| Cookies | Bare nødvendige cookies, så samtykke trengs ikke (ekomloven § 3-15). En boks nederst forteller om dem til brukeren trykker «OK» (`Views/Shared/_CookieInfo.cshtml`) |
| Rett til innsyn og dataportabilitet | «Last ned mine data» på Min konto gir en JSON-fil med alt som er lagret om brukeren |
| Rett til sletting | «Slett konto» sletter kontoen, behovene, ressursene og bildene. Statushistorikken slettes med behovet, og e-posten til en ansatt som slettes, fjernes fra historikken |
| Lagringsbegrensning | Telefon og e-post på behov som er løst, avvist eller trukket tilbake, slettes automatisk etter 90 dager (`Services/PersonvernOpprydding.cs`, kjøres ved oppstart). Antall dager settes i `Personvern:SlettKontaktinfoEtterDager`. Invitasjonslenker slettes like mange dager etter at de er brukt eller har gått ut, fordi de inneholder e-posten til den som brukte dem |
| Tilgangskontroll | Bare eieren, Kommune og Admin ser kontaktinformasjon |
| Dataminimering | Kontoen lagrer bare e-post, passord-hash, rolle og 2FA-nøkkel. På ressurser spør vi bare om det kriseledelsen trenger (kontaktperson og telefon). Bare nødvendige cookies brukes |
| Sikkerhet ved behandlingen (artikkel 32) | Personopplysninger på behov og ressurser lagres kryptert. Se «Kryptering av personopplysninger» under |

Sletting av en bruker skjer i `Services/KontoService.cs`, som brukes både når brukeren sletter seg selv og når admin sletter en bruker. Tildelinger er historikk for kriseledelsen, så en konto med tildelinger må håndteres manuelt av administrator.

### Innlogging med Vipps og Apple

Knappene ligger på innloggings- og registreringssiden, og koden er ferdig (OpenID Connect, `Services/EksternInnlogging.cs`), men innloggingen er **slått av**. Vipps krever en bedrift med avtale og organisasjonsnummer, og Apple krever Apple Developer Program og et ekte domene med https. Det har vi ikke som studentgruppe. Trykker man på en av knappene, får man en melding om at innloggingen ikke er slått på, og kan logge inn med e-post og passord.

Første innlogging med Vipps eller Apple lager en konto med rollen Frivillig, uten passord. Har brukeren 2FA, må koden fortsatt skrives inn. Finnes det allerede en konto med samme e-post, kobles den **ikke** automatisk, så ingen kan ta over en konto gjennom leverandøren. Vi ber bare om e-post (dataminimering).

**Slå på:** legg nøklene i `EksternInnlogging:Vipps` eller `EksternInnlogging:Apple` som miljøvariabler eller user secrets, ikke i `appsettings.json`:

```bash
EksternInnlogging__Vipps__ClientId=...
EksternInnlogging__Vipps__ClientSecret=...
```

Tilbakeadressene er `https://<domene>/signin-vipps` og `https://<domene>/signin-apple`.

### Kryptering av personopplysninger

Telefon og e-post på behov, og navn og telefon på ressurser, lagres kryptert i databasen. Ser man i tabellen, står det for eksempel `kryptert:CfDJ8N...` i stedet for telefonnummeret.

- **Hvordan:** ASP.NET Core Data Protection (AES-256-CBC med HMAC-SHA256). Den samme teksten gir ny kryptert tekst hver gang, så man kan ikke se hvem som har samme nummer. Endrer noen den krypterte teksten, oppdages det.
- **Hvor:** `HasConversion` i `Data/ApplicationDbContext.cs` sender feltene gjennom `Kryptering.Krypter` når de lagres og `Kryptering.Dekrypter` når de leses. Resten av koden ser vanlig tekst.
- **Nøklene** ligger i mappen `nokler`, som er et eget Docker-volum (`nabohjelp_nokler`), atskilt fra databasen. Mappen står i `.gitignore` og kommer aldri på GitHub. Uten volumet ville nye nøkler blitt laget hver gang containeren bygges, og ingen kunne lest opplysningene.
- **Gamle data:** verdier lagret før krypteringen fantes, krypteres automatisk når appen starter (`Kryptering.KrypterGamleOpplysninger`).
- **Hvis nøklene forsvinner**, vises «(kan ikke vises)» i stedet for at siden krasjer.
- **Passord** krypteres ikke, men lagres som hash (Identity). En hash kan ikke gjøres om til passordet igjen.
- **Ikke kryptert:** e-posten på brukerkontoen (Identity trenger den til innlogging og søk), beskrivelser og posisjon (kriseledelsen må kunne søke og vise dem på kartet).
- **I drift** bør nøklene i tillegg beskyttes med et sertifikat eller et nøkkelhvelv (for eksempel Azure Key Vault), og nettsiden kjøres med https (`UseHttpsRedirection` og HSTS er allerede på).

### Språkvalg (norsk og engelsk)

- Språkknappen øverst til høyre («English» / «Norsk») bytter språk. Valget lagres i en cookie i ett år.
- Tekstene skrives på norsk i koden som `@T["Logg inn"]`. Den engelske teksten ligger i `Resources/SharedResource.en.resx`. Mangler en oversettelse, vises den norske teksten.
- Bare språket på teksten endres. Tall leses fortsatt med punktum, så koordinatene fra kartet virker på begge språk.
- Alle sider er oversatt, også meldinger fra controllerne, feilmeldinger i skjemaene og boksene på kartet. Kode som ikke har `T` (modeller og tjenester), bruker `Oversetter.Tekst("...")`.
- Tekstene i JavaScript (`kart.js` og `ressurs-skjema.js`) hentes med `tekst('...')`. Listen over dem står i `Views/Shared/_JsTekster.cshtml`.
- Enhetstesten `AlleTeksterISidene_HarEngelskOversettelse` feiler hvis en ny tekst mangler i resx-filen.
- Nytt språk, for eksempel samisk: lag `Resources/SharedResource.se.resx` med de samme nøklene, legg `new CultureInfo("se")` til i `SupportedUICultures` i `Program.cs`, og legg til en knapp i `Views/Shared/_SprakValg.cshtml`.

### Testing av innlogging, roller, personvern og språk

Enhetstester: `Nabohjelp.Tests/Personvern_Tests.cs` tester regelen for automatisk sletting av kontaktinformasjon og passordreglene ved bytte av passord. `Nabohjelp.Tests/Kryptering_Tests.cs` tester krypteringen og at bare Vipps og Apple godtas. Kjør med `dotnet test Nabohjelp.Tests`.

| # | Scenario | Forventet resultat | Resultat |
|---|---|---|---|
| H1 | Registrer uten å krysse av for personvern | Feilmelding, ingen konto lages | OK. «Du må godta personvernerklæringen …». Med avkrysning lages kontoen som Frivillig |
| H2 | Frivillig åpner `/Admin` og `/Kommandobro` | «Ingen tilgang» | OK. Sendes til «Ingen tilgang» for begge |
| H3 | Admin endrer rolle for en bruker til Kommune | Brukeren får tilgang til Kommandobro innen ett minutt | OK. Kommune-brukeren kom inn på Kommandobro, men ikke på `/Admin`. Ugyldig rolle gir 400 |
| H4 | Admin låser en bruker | Brukeren kan ikke logge inn. Står som «Låst» i listen | OK. «Låst» i listen og innlogging avvises. Lås opp virker. Fem feil passord låser også kontoen |
| H5 | Admin prøver å endre sin egen konto | Ikke mulig, ingen knapper på egen rad | OK. Ingen knapper på egen rad |
| H6 | Bruker endrer passord med feil nåværende passord | «Feil passord.» | OK. «Feil passord.» |
| H7 | Bruker endrer passord riktig | «Passordet er endret.» og nytt passord virker | OK. Innlogging med nytt passord virker |
| H8 | «Last ned mine data» | JSON-fil med konto, behov og ressurser | OK. `mine-data-beredskapsportalen.json` med konto, behov og ressurser |
| H9 | Admin sletter en bruker uten tildelinger | Brukeren og registreringene er borte | OK. Brukeren er slettet og kan ikke logge inn |
| H10 | Bytt til EN | Menyen, forsiden og kontosidene vises på engelsk. Valget huskes | OK. Meny, forside, innlogging, registrering, Min konto, Brukere og personvern på engelsk. Valget huskes |
| H11 | Registrer en ressurs med kartet på engelsk | Koordinatene lagres riktig | OK. Lagret som 58.1467 / 7.9956 |
| H12 | `KrevTofaForAnsatte = true`, Kommune uten 2FA åpner Kommandobro | Forklaring om at 2FA kreves, med lenke til Min konto | Bestått (29.11.2026) |
| H13 | Trykk «Logg inn med Vipps» | Melding om at Vipps ikke er slått på ennå | OK. Meldingen vises på innloggingssiden. En ukjent leverandør (for eksempel «Google») gir 400 |
| H14 | Trykk «Logg inn med Apple» | Melding om at Apple ikke er slått på ennå | OK |
| H15 | Registrer en ressurs med navn og telefon, og se i databasen | Navn og telefon står som `kryptert:...` i tabellen `Ressurser`, men vises riktig i appen | OK. Begge felt er `kryptert:CfDJ8...` i databasen, også for en ressurs lagret før krypteringen fantes. Vises riktig på kvitteringen, Kommandobroen og i «Last ned mine data» |
| H16 | Bygg containeren på nytt (`docker compose up -d --build --force-recreate web`) | Navn og telefon vises fortsatt riktig (nøklene er beholdt) | OK |

## Testing

### Automatiske tester

Testene ligger i `Nabohjelp.Tests/` (xUnit) og er av to slag.

**Enhetstester** tester én klasse om gangen, uten database eller nettleser. De dekker blant annet statusflyten for behov, statushistorikken og angring av tildeling (`Statushistorikk_Tests.cs`, `TildelingController_Tests.cs`), skjemaene, telefon med landskode, ønskede ressurser, kommunelisten, utskrift per kommune, tilgangsregelen, bilder, invitasjonslenker, matching av ressurser, nærmeste ressurs, fanene og filteret i behovskøen og ressurslisten, søket, beskyttelsen mot søppelpost, sletting av gamle invitasjoner og at alle tekster har engelsk oversettelse.

```bash
dotnet test Nabohjelp.Tests/Nabohjelp.Tests.csproj --filter "Kategori!=Systemtest&Kategori!=Fartsgrense"
```

**Systemtester** (`Systemtester.cs`) tester hele appen med ekte database, slik en bruker møter den. De logger inn som testbrukerne og sender de samme forespørslene som nettleseren:

| Test | Hva den sjekker |
|---|---|
| `Forsiden_HarSikkerhetshoder` | Sikkerhetshodene er med, og `Server`-hodet er fjernet |
| `IkkeInnlogget_SendesTilInnlogging` | Beskyttede sider krever innlogging |
| `Frivillig_FarIkkeTilgangTilKriseledelsensSider` | Frivillige kommer ikke inn på Kommandobro, behovskø, tildeling, utskrift og admin |
| `Kommune_FarIkkeTilgangTilBrukeradministrasjon` | Kommune kommer inn på Kommandobro, men ikke på admin |
| `Skjema_UtenAntiForgeryToken_Avvises` | Skjema uten token avvises (CSRF) |
| `Skjema_MedSkjultFeltUtfylt_AvvisesSomSoppelpost` | Et behov med det skjulte feltet utfylt (slik roboter gjør) avvises med 400 |
| `FeilPassord_GirFeilmeldingOgIngenInnlogging` | Feil passord gir feilmelding |
| `Hovedflyt_MeldeBehov_RegistrereRessurs_Tildele` | Frivillig melder behov og registrerer aggregat, kommunen tildeler, og statusen blir «Tildelt». Eieren av ressursen får varsel, kommunen angrer tildelingen, ressursen blir ledig igjen, og historikken viser angringen |
| `Invitasjonslenke_GirRollenEnGang` | En ny bruker får rollen Kommune fra lenken, og lenken virker ikke en gang til |
| `Sprakvalg_ViserSidenPaEngelsk` | Språkknappen gir engelsk side |
| `MangeInnloggingsforsok_GirFeilkode429` | Fartsgrensen stopper forsøk nr. 11 innen ett minutt |

Systemtestene trenger at appen kjører. Lokalt:

```bash
docker compose up -d --build
SYSTEMTEST_URL=http://localhost:8080 dotnet test Nabohjelp.Tests/Nabohjelp.Tests.csproj --filter "Kategori=Systemtest"
```

Uten `SYSTEMTEST_URL` hopper systemtestene over seg selv.

Fartsgrensetesten kjøres for seg med `--filter "Kategori=Fartsgrense"`, fordi den bruker opp innloggingsgrensen.

GitHub Actions (`.github/workflows/ci.yml`) kjører enhetstestene ved hver pull request og push mot `main`. Jobben `systemtest` starter appen og MariaDB med Docker og kjører systemtestene, så den sjekker også at Docker-oppsettet og migrasjonene virker.

**Brukertest** med ekte personer kan ikke automatiseres. Oppgavene, spørsmålene og resultatet står under «Brukervennlighetstest» lenger ned.

### Manuelle tester av kartet

| # | Test | Forventet resultat | Resultat |
|---|---|---|---|
| K1 | Admin eller Kommune åpner Kommandobro | Kartet vises med markører for ressurser og behov | Bestått |
| K2 | En Frivillig prøver å åpne Kommandobro | Ingen tilgang | Bestått. Dekkes også av systemtesten `Frivillig_FarIkkeTilgangTilKriseledelsensSider` |
| K3 | Klikk på kartet i skjemaet for ny ressurs | En markør vises, og koordinatene fylles ut | Bestått |
| K4 | Lagre en ny ressurs med valgt posisjon | Ressursen vises som en grønn markør på riktig sted på Kommandobro | Bestått (29.11.2026). Verifisert med MariaDB |
| K5 | Åpne appen i et smalt vindu | Menyen blir en mobilmeny, og kartet vises riktig | Bestått |

### Dokumentasjon av manuelle tester H12 og K4

**Testdato:** 29.11.2026

#### H12 – Krav om tofaktorautentisering

Applikasjonen ble startet med
`Sikkerhet:KrevTofaForAnsatte = true` ved hjelp av
testkonfigurasjonen `test-2fa.yml`.

En kommunebruker uten aktivert tofaktorautentisering
forsøkte å åpne Kommandobro.

Systemet nektet tilgang og viste en forklaring om
2FA-kravet med lenke til Min konto.

**Resultat:** Bestått.

![H12 – Tilgang nektet uten tofaktorautentisering](dokumentasjon/testbilder/H12.png)

*Figur: Tilgangsavslag for kommunebruker uten aktivert 2FA.*

#### K4 – Lagring av koordinater

Testen ble gjennomført med MariaDB som database.

En privatperson registrerte en traktor som testressurs
og valgte en posisjon på kartet i Grimstad sentrum.
Deretter ble det logget inn som kommunebruker for å
kontrollere plasseringen i Kommandobro.

**Testdata:**

- Ressurstype: Traktor
- Kommune: Grimstad
- Adresse: Storgaten 15B, Grimstad
- Breddegrad: 58.3414
- Lengdegrad: 8.59294
- Status: Tilgjengelig

Registreringskvitteringen viste valgt posisjon og
koordinater. Ressursen ble identifisert som en grønn
markør i Kommandobro. Visuell sammenligning viste
samsvar mellom plasseringen på de to kartene.

**Resultat:** Bestått.

![K4 – Registreringskvittering](dokumentasjon/testbilder/K4-1.png)

*Figur: Registreringskvittering med koordinater og kartplassering.*

![K4 – Ressursens plassering i Kommandobro](dokumentasjon/testbilder/K4-2.png)

*Figur: Ressursens plassering i Kommandobro, vist med en grønn markør.*

### Tester av universell utforming

- Alle sidene er sjekket med [axe-core](https://github.com/dequelabs/axe-core) mot WCAG 2.1 A og AA, for alle tre rollene, både i full bredde og i mobilbredde. Ingen feil.
- Hovedflytene (melde behov, registrere ressurs, tildele) er gått gjennom med bare tastatur.
- Ingen side må rulles sideveis i 390 piksler bredde. Det ble sjekket automatisk for alle sidene.
- Det som ikke virker godt nok ennå, står i tilgjengelighetserklæringen: kartet kan ikke brukes med skjermleser. De samme behovene og ressursene finnes i behovskøen og ressurslisten.

### Integritetstester av databasen

Vi testet hva som skjer når man sletter noe andre rader er avhengige av. Testene ble kjørt rett i MariaDB inne i en transaksjon (`START TRANSACTION` og til slutt `ROLLBACK`), så alt ble angret etterpå. Databasen hadde én tildeling: ressurs 1 var tildelt behov 2 av `admin@test.no`.

```sql
START TRANSACTION;
DELETE FROM Ressurser WHERE Id = 1;
ROLLBACK;
```

| Test | Resultat | Hvorfor |
|---|---|---|
| Slette en bruker som har gjort en tildeling (`admin@test.no`) | Stoppet med `ERROR 1451` | RESTRICT på `Tildelinger.TildeltAvBrukerId` |
| Slette en bruker som eier en ressurs, men ikke har gjort noen tildeling | Tillatt. Rollekoblingen slettes (CASCADE), men ressursen blir liggende uten eier | `Ressurser` har ingen fremmednøkkel til brukeren |
| Slette en ressurs som er brukt i en tildeling | Stoppet med `ERROR 1451` | RESTRICT på `Tildelinger.RessursId` |
| Slette et behov som er brukt i en tildeling | Stoppet med `ERROR 1451`. Historikken (CASCADE) ble heller ikke slettet | RESTRICT på `Tildelinger.BehovId`, og en `DELETE` er alt eller ingenting |

Etter testene fantes ressurs 1, behov 2 og tildeling 1 fortsatt, og alle tre testbrukerne var på plass. Gjennom appen kan det ikke oppstå ressurser uten eier, fordi `KontoService` sletter dem før kontoen. Men databasen hindrer det ikke selv. En fremmednøkkel med SET NULL, sammen med at navn og telefon tømmes, ville løst det uten å bryte personvernet. Det er ikke laget ennå.

### Sikkerhetstesting

Vi testet de eksisterende sikkerhetstiltakene lokalt med Docker og MariaDB.

- **Kryptering:** Alle 13 testene i den filtrerte testkjøringen bestod. Vi registrerte også en testressurs og kontrollerte at navn og telefonnummer hadde krypteringsmarkøren `kryptert:` i databasen.
- **Tilgangskontroll:** En vanlig bruker ble nektet tilgang til `/Admin`. En bruker med rollen Admin kunne åpne samme adresse og se siden «Brukere».
- **SQL-injeksjon:** Vi kontrollerte SQL-loggen for e-postsøket på adminsiden. Loggen viste at EF Core sendte søketeksten som parameteren `@__sok_0_contains`. Dette bekrefter at den testede spørringen behandler søketeksten som data.
- **Skriptinjeksjon (XSS):** Ved gjennomgang av koden så vi at Razor HTML-koder ressursbeskrivelsen på bekreftelsessiden, og at kartet bruker `textContent` for å vise brukerinnhold som tekst. Dette ble kontrollert i koden.


### Brukervennlighetstest
Vi har gjennomført en innledende brukervennlighetstest av BeredskapsPortalen (tidligere Nabohjelp) for å undersøke hvor enkelt det er for en ny bruker å navigere applikasjonen og gjennomføre essensielle oppgaver.

Målet med testen var å identifisere eventuelle utfordringer i brukergrensesnittet og samle konkrete tilbakemeldinger som kan brukes til videreutvikling.

Det er den eneste brukervennlighetstesten vi rakk å gjennomføre.

Testperson var en mann i 30 årene, testtypen var moderat brukervennlighetstest og den samlede tidsbruken for alle oppgavene var ca. 7 minutter.

Testpersonen fikk tre oppgaver som skulle gjennomføres i applikasjonen på en bærbar datamaskin. Oppgavene ble presentert uten en forhåndsforklaring.

Oppgave 1: Registrere en ny brukerkonto - Resultat: Fullført.

Oppgave 2: Strømmen er borte hjemme, og du trenger en aggregat. Registrer behovet. - Resultat: Fullført, men med utfordringer.

Oppgave 3: Du har en tilhenger du ønsker å låne bort. Registrer ressursen. -
Resultat: Fullført.

Samlet resultat: Testperson fullførte alle tre oppgaver på omtrent 7 minutter.

Vurdering av brukervennlighet:
Testperson ble bedt om å vurdere applikasjonen på en skala fra 1 til 5. (1= svært vanskelig, 5= svært enkelt)

Spørsmål:
Hvor enkelt oppleves systemet å bruke?
Svar: 4

Hvor mye hjelp ville du hatt behov for?
Svar: 1

Generelle spørsmål etter testen:
1. Hvilken oppgave var vanskeligst?

Svar: Legge inn ressurs var mest krevende, prosessen krevde mer informasjon og hadde flere steg, testperson fikk også en feilmelding grunnet tiden som ble lagt inn var i "fortid".

2. Var det noen knapper eller begreper du ikke forstod?

Svar: Ikke underveis i testen, men når testperson skulle se over sine registreringer, syntes vedkommende at det var vanskelig å skille mellom "Mine Behov" og "Mine Ressurser" og mente at de burde skilles mer tydelig med farge.

3. Var det tydelig når en registrering var fullført?

Svar: Ja, det var tydelig og vedkommende fikk en kvittering med oppsummering.

4. Hva ville du forbedret i applikasjonen?

Svar: En egen knapp på forsiden der mine registreringer står tydelig, da vedkommende brukte litt tid på å finne frem til den i etterkant av testen. Testperson mente også at kommandobro burde ha en oversikt over alle tilgjengelige ressurser på lik linje som registrerte behov.

Resultatene av denne brukervennlighetstesten er foreløpige og basert på kun én testperson. Flere tester med ulike målgrupper vil være nødvendig for å vurdere hvor representative funnene er.

**Endringer etter testen:**

| Det testpersonen fant | Det vi endret |
|---|---|
| Feilmelding fordi «Tilgjengelig fra» var satt til en tid som hadde vært | Feltet er nå fylt inn med tiden nå, så feilen kommer ikke med mindre brukeren endrer det |
| Vanskelig å skille «Mine behov» og «Mine ressurser» | De har fått hver sin farge (rød og grønn) i menyen, på Min konto og i overskriften |
| Brukte tid på å finne egne registreringer | Innloggede får boksen «Mine registreringer» på forsiden |
| Kommandobro burde liste ressursene slik den lister behovene | Ikke endret. Ressursene vises på kartet, og hele listen ligger under «Ressursliste» |

**Funn fra egen gjennomgang:**

| Det vi fant | Status |
|---|---|
| Melder man et behov uten å velge posisjon i kartet, skjer det ingenting når man trykker «Meld inn». Feilmeldingene om breddegrad og lengdegrad skrives inn i «Skriv inn koordinater selv», som er lukket, så brukeren ser dem ikke | Ikke endret. Testet på nytt 01.12.2026, feilen står fortsatt |
| Kartet åpner zoomet ut over hele Norge, og man må zoome langt inn for å treffe en bestemt adresse | Ikke endret |
| Ressursskjemaet har eget adressefelt og valgfritt kart, mens behovsskjemaet krever punkt i kartet og ikke har adressefelt | Ikke endret. De to skjemaene ble laget hver for seg |

### Sanntidsoppdateringer

Testet 01.12.2026 med to nettlesere samtidig: Chrome innlogget som Admin og Edge som Frivillig, begge mot localhost. Admin rørte ikke siden underveis.

| #  | Test | Forventet resultat | Resultat |
|----|------|--------------------|----------|
| S1 | Frivillig melder inn et behov mens Admin har Kommandobro åpen | Markøren vises på Admins kart, og tallet for aktive behov øker, uten at siden lastes på nytt | Bestått. Markøren kom, og tallet gikk fra 10 til 11 |
| S2 | Frivillig registrerer en ressurs mens Admin har Kommandobro åpen | Markøren vises, og tallet for ressurser øker | Bestått. Markøren kom, og tallet gikk fra 5 til 6 |
| S3 | Admin tildeler en ressurs mens Frivillig har «Mine behov» åpen | Frivillig får beskjed om at lista har endret seg | Bestått. Banneret «Det kan ha kommet endringer i listen» kom av seg selv. Etter klikk på «Oppdater listen» flyttet behovet seg fra Åpne til Pågår, og statuslinja viste Tildelt |

Tellerne i oversikten oppdaterte seg ikke da vi testet 29.11.2026. Det ble rettet i pull request #64 og bekreftet i testen over.

## Git og GitHub

Hver funksjon utvikles på sin egen branch, for eksempel `feature/sanntidsoppdatering-hele-nettsiden` eller `fiks/etter-signalr`, og kommer inn i `main` gjennom en pull request som en annen i gruppa ser over.

Slik var det ikke fra starten. Før pushet vi ofte rett til `main`. 11. november gjorde en slik commit at `Program.cs` mistet 145 linjer og README ble redusert fra 634 til 34 linjer, så appen ikke kunne bygges. Etter det ble regelen at alt skal gjennom en pull request.

GitHub Actions (`.github/workflows/ci.yml`) bygger appen og kjører testene ved hver pull request og hver push til `main`. En endring som ødelegger hovedflyten, blir stoppet før den kommer inn.

Oppgavene ligger i GitHub Projects, med MoSCoW-prioritet og sprint.

### Kodestopp

Gruppen har satt kodestopp mandag 30. november kl. 20.00, to dager før innleveringsfristen. Formålet er å unngå at applikasjonen slutter å virke rett før levering.

Etter kodestopp gjelder:
- Ingen ny funksjonalitet.
- Bare retting av feil som hindrer applikasjonen i å starte eller kjøre.
- Alle endringer går gjennom pull request. `main` er låst for direkte push.
- Gruppen avgjør i fellesskap om en feil er alvorlig nok til å rettes.

Dokumentasjon, kommentarer og testresultater kan oppdateres etter kodestopp, siden de ikke påvirker om applikasjonen kjører.

## Dokumentasjon i kode

Koden er kommentert på enkel norsk, slik at også de i gruppa som ikke skrev en del, kan forstå den. De fleste filene starter med en kommentar om hva filen gjør, og kommentarene inne i koden forklarer hvorfor noe er gjort, ikke bare hva. Noen eksempler:

- `Data/ApplicationDbContext.cs` forklarer slettereglene (Restrict og Cascade) og hvilke felt som krypteres.
- `Services/KontoService.cs` forklarer hvorfor en konto med tildelinger ikke slettes automatisk, og hvorfor alt slettes i én transaksjon.
- `Models/BehovStatusflyt.cs` viser hele statusflyten som en tegning i en kommentar, og samler reglene for hvilke overganger som er lov.
- `wwwroot/js/sanntid.js` forklarer hvorfor listene viser «Oppdater listen» i stedet for å laste siden på nytt.

Testene i `Nabohjelp.Tests/` har navn som sier hva de sjekker, for eksempel `Hovedflyt_MeldeBehov_RegistrereRessurs_Tildele` og `MangeInnloggingsforsok_GirFeilkode429`.

## Bruk av kunstig intelligens

KI har blitt brukt som et støtteverktøy under utviklingen av prosjektet.

KI har ikke blitt brukt som erstatning for testing av løsningen. Forslag til kode og løsninger har blitt kontrollert og testet i applikasjonen.

### KI-verktøy

Følgende KI-verktøy har blitt brukt:

- ChatGPT
- Claude

### Bruksområder

KI har blant annet blitt brukt til:

**Idé og planlegging**
- Gjennomgang av casen og tolkning av kravene i oppgaven.
- Planlegging av MVC-strukturen og oppgavefordeling i gruppen.

**Utvikling**
- Forklaring av ASP.NET Core MVC, GET/POST og overføring av data med ViewModel.
- Implementering av Leaflet-kart og henting av koordinater.
- Utvikling av matching- og tildelingslogikk.
- Oppsett av MariaDB og Entity Framework, og tilkobling til applikasjonen.
- Brukeradministrasjon, personvern (GDPR), språkvalg og ulike krav til innlogging for frivillige og ansatte.
- Kryptering av personopplysninger i databasen, og innlogging med Vipps og Apple (OpenID Connect), inkludert hva som kreves for å få nøkler.

**Docker, Git og drift**
- Oppsett av Dockerfile og docker-compose.yml, med forklaring av hvert steg.
- Branches, pull requests og samarbeid i GitHub.

**Feilsøking**
- Model binding og koordinater som ble vist som 0.
- Byggefeil, manglende pakker og database-feilmeldinger.
- Kloning som feilet på Windows, tegnkoding og manglende CSS i Docker.

**Dokumentasjon**
- Struktur i README, testscenarioer og kommentarer i koden.

### Eksempler på prompts

Under utviklingen ble KI blant annet spurt om:

- "Hvordan henter jeg latitude og longitude når brukeren klikker på et Leaflet-kart?"
- "Hvorfor blir Latitude og Longitude 0 etter POST i ASP.NET Core MVC?"
- "Hvordan kan behov og tilgjengelige ressurser matches etter type?"
- "Hvordan kan jeg implementere tildeling med GET og POST i ASP.NET Core MVC?"
- "Hvordan lager jeg en admin-side der admin kan endre roller, låse og slette brukere i ASP.NET Core Identity?"
- "Hva krever GDPR av en app som lagrer telefon og e-post, og hvordan kan brukeren laste ned og slette sine egne data?"
- "Hvordan legger jeg til språkvalg mellom norsk og engelsk uten at desimaltall fra kartet slutter å virke?"
- "Er det mulig å lage innlogging med Vipps og Apple i et studentprosjekt, eller trenger man godkjenning?"
- "Hvordan krypterer jeg telefonnummer og e-post i databasen med Entity Framework, uten å endre resten av koden?"

### Hvordan KI-forslag ble kontrollert

KI-forslag ble ikke automatisk tatt i bruk.

Under utviklingen ble forslagene:

1. Lest og vurdert.
2. Lagt inn i prosjektet.
3. Kjørt lokalt.
4. Testet i nettleseren.
5. Feilsøkt dersom resultatet ikke var riktig.
6. Justert før fungerende kode ble beholdt.

Et eksempel var overføring av koordinater fra kartet. Kartet viste riktige koordinater, men resultatsiden viste først `0`. Network-verktøyet i nettleseren ble brukt for å kontrollere at koordinatene faktisk ble sendt med POST. Deretter ble problemet isolert til behandlingen av dataene i ASP.NET Core, og implementasjonen ble justert og testet på nytt.

I databasearbeidet fungerte ikke alle forslag med en gang. Flere løsninger måtte gjøres om, og feilmeldinger ble feilsøkt steg for steg før databasen fungerte i Docker.
