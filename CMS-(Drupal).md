<p align="center">
  <img src="https://github.com/user-attachments/assets/ef2d62c0-6eb5-4127-98c2-c4afebf9fb65" width="600" alt="Drupal">
</p>

# CMS met Drupal

## Wat is Drupal?

Voor dit onderdeel heb ik Drupal gebruikt als Content Management Systeem.

Drupal is een open-source CMS waarmee je websites en webapplicaties kunt maken en beheren zonder alles volledig zelf te programmeren.

Enkele eigenschappen van Drupal:

- Open source
- Geschreven in PHP
- Ondersteunt modules en thema's
- Heeft gebruikers- en rollenbeheer
- Werkt met verschillende contenttypes
- Je kunt zelf velden toevoegen aan content

Drupal kan gebruikt worden voor kleine websites, maar ook voor grotere websites van bijvoorbeeld bedrijven en organisaties.

---
## Waarom heb ik Drupal gekozen?
Ik heb Drupal gekozen omdat ik makkelijk contenttypes , velden en themes mee kan maken. Voor deze opdracht was het hading om mijn cv in Drupal te bouwen en te gebruiken via Docker Compose.

## Belangrijke Drupal-concepten

- **Contenttypes:** bepalen welke soort inhoud je kunt maken.
- **Velden:** extra gegevens die je aan de content kan toevoegen.
- **Editor:** hiermee kan ik inhoud aanpassen.
- **Modules:** voegen extra functies toe.
- **Themes:** bepalen hoe de website eruitziet.
- **PHP:** Drupal is geschreven in PHP.
## Voorbeelden van websites die Drupal gebruiken

Drupal wordt gebruikt door verschillende grote organisaties. Enkele voorbeelden zijn:

- NASA
- BBC
- UNICEF
- United Nations
- Harvard University Library
---
# Opstelling met Docker Compose

Voor deze opdracht heb ik Drupal samen met MariaDB in Docker-containers uitgevoerd.

Drupal is het CMS zelf en MariaDB bewaart onder andere de content, gebruikers en andere databasegegevens.

Mijn `docker-compose.yml` ziet er zo uit:

```yaml
services:
  drupal:
    image: drupal:latest
    ports:
      - "8081:80"
    depends_on:
      - db
    volumes:
      - drupal_sites:/var/www/html/sites
      - ./themes/it_landscape_cv:/opt/drupal/web/themes/custom/it_landscape_cv

  db:
    image: mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: drupal
      MYSQL_USER: drupal
      MYSQL_PASSWORD: drupalpassword
    volumes:
      - drupal_db:/var/lib/mysql

volumes:
  drupal_sites:
  drupal_db:
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/compose-yaml.png" width="900" alt="Docker Compose configuratie voor Drupal">

---

# Uitleg van het Compose-bestand

## Drupal-service

```yaml
drupal:
  image: drupal:latest
```

Hiermee gebruik ik het officiële Drupal-image.

## Poorten

```yaml
ports:
  - "8081:80"
```

Drupal draait in de container op poort `80`.

Ik heb die gekoppeld aan poort `8081` op mijn computer.

Daardoor kan ik Drupal openen via:

```text
http://localhost:8081
```

## Database afhankelijkheid

```yaml
depends_on:
  - db
```

Hiermee wordt de databasecontainer eerst gestart voordat Drupal wordt gestart.

Dit zorgt vooral voor de juiste opstartvolgorde. Het betekent niet automatisch dat MariaDB op dat moment al volledig klaar is voor verbindingen.

## MariaDB

```yaml
db:
  image: mariadb:latest
```

Voor de database gebruik ik MariaDB.

De database wordt ingesteld met:

```yaml
MYSQL_ROOT_PASSWORD: rootpassword
MYSQL_DATABASE: drupal
MYSQL_USER: drupal
MYSQL_PASSWORD: drupalpassword
```

Hiermee wordt een database met de naam:

```text
drupal
```

aangemaakt en een gebruiker:

```text
drupal
```

Voor deze schoolopdracht heb ik eenvoudige testwachtwoorden gebruikt.

---

# Persistente opslag

Ik heb ook volumes toegevoegd zodat belangrijke gegevens niet verdwijnen als ik de containers opnieuw aanmaak.
Voor Drupal gebruik ik:

```yaml
volumes:
  - drupal_sites:/var/www/html/sites
  - ./themes/it_landscape_cv:/opt/drupal/web/themes/custom/it_landscape_cv
```

drupal_sites= het bewaart de Drupal sites map en in deze map staan er onder andere configuratiebestanden die bij de Drupal installatie horen.

./themes/it_landscape_cv= dit is mijn custom theme map en die word gekoppeld aan /opt/drupal/web/themes/custom/it_landscape_cv  in de Drupal container en zo kan Drupal mijn eigen gemaakte theme vinden en gebruiken 


Voor MariaDB gebruik ik:

```yaml
volumes:
  - drupal_db:/var/lib/mysql
```

MariaDB: het bewaart de databestanden in /var/lib/mysql

Het volume `drupal_db` zorgt ervoor dat de database buiten de container blijft bestaan. Als ik containers verwijder en opnieuw aanmaak dan is de data nog altijd zichtbaar en niet mee verwijdert.

Onderaan het Compose bestand worden de volumes aangemaakt:

```yaml
volumes:
  drupal_sites:
  drupal_db:
```

---

# Drupal installeren

## Stap 1 - Containers starten

Ik start Drupal en MariaDB met:

```bash
docker compose up -d
```

De optie `-d` zorgt ervoor dat de containers op de achtergrond blijven draaien.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/compose-up.png" width="900" alt="Docker Compose up">

---

## Stap 2 - Containers controleren

Daarna controleer ik of beide services draaien:

```bash
docker compose ps
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/compose-ps.png" width="900" alt="Drupal en MariaDB containers actief">

Hier is te zien dat zowel Drupal als MariaDB actief zijn.

Drupal gebruikt de poortmapping:

```text
8081 -> 80
```

---

## Stap 3 - Drupal openen

Daarna open ik:

```text
http://localhost:8081
```

Bij een nieuwe installatie verschijnt automatisch de Drupal-installatiewizard.

---

## Stap 4 - Taal kiezen

Ik heb Nederlands gekozen als taal voor Drupal.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-language.png" width="900" alt="Drupal taal kiezen">

---

## Stap 5 - Installatieprofiel kiezen

Bij het installatieprofiel heb ik **Standaard** gekozen.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-profiel.png" width="900" alt="Drupal installatieprofiel kiezen">

---

## Stap 6 - Database instellen

Daarna moest Drupal verbonden worden met MariaDB.

Ik gebruikte:

```text
Databasetype: MySQL / MariaDB
Databasenaam: drupal
Gebruikersnaam: drupal
Wachtwoord: drupalpassword
Host: db
Poort: 3306
```

De host is:

```text
db
```

en niet `localhost`.

Dat komt doordat `db` de servicenaam van MariaDB is in mijn Docker Compose-bestand.

De containers kunnen elkaar via die servicenaam bereiken.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-database.png" width="900" alt="Drupal databaseconfiguratie">

---

## Stap 7 - Website instellen

Daarna heb ik de basisinstellingen van Drupal ingevuld.

Onder andere:

- Naam van de website
- E-mailadres
- Administratoraccount
- Wachtwoord
- Tijdzone

De site kreeg de naam:

```text
IT Landscape CMS
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-website-instellen1.png" width="900" alt="Drupal website configureren">

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-website-instellen2.png" width="900" alt="Drupal administrator en tijdzone configureren">

---

## Stap 8 - Installatie klaar

Na de installatie kon ik de Drupal-site openen via:

```text
http://localhost:8081
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-finish.png" width="900" alt="Drupal installatie voltooid">

---

# Eigen CV-contenttype maken

Voor deze opdracht moest ik ook een persoonlijke CV-pagina maken.

Omdat mijn Drupal-versie geen standaard Basic Page-contenttype had, heb ik zelf een contenttype gemaakt.

## Contenttype CV

Onder:

```text
Structuur → Inhoudstypen
```

heb ik een nieuw contenttype gemaakt met de naam:

```text
CV
```

Als beschrijving gebruikte ik:

```text
Inhoudstype voor mijn persoonlijke CV-pagina.
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-inhoudstype.png" width="900" alt="Drupal CV contenttype">

---

# Veld toevoegen

Het contenttype had standaard al een titelveld.

Ik heb daarna nog een extra veld toegevoegd met de naam:

```text
Inhoud
```

Als type heb ik een lang geformatteerd tekstveld gekozen.

Daardoor kan ik in de CV onder andere:

- titels
- tekst
- opsommingen
- links
- HTML-opmaak

gebruiken.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/velden-beheren.png" width="900" alt="Velden van CV contenttype beheren">

---

# CV-pagina maken

Daarna ben ik naar:

```text
Inhoud → Inhoud toevoegen → CV
```

gegaan.

In mijn CV heb ik deze onderdelen gezet:

- Over mij
- Opleiding
- Technische vaardigheden
- Projecten
- Interesses

Bij mijn technische vaardigheden staan onder andere:

- Python
- C#
- .NET
- JavaScript
- SQL
- HTML en CSS
- Git en GitHub
- Docker

Bij mijn projecten heb ik onder andere:

- IT Landscape-projecten
- Softwareprojecten voor school
- Stallaris
- Racecore
- Webdeconline

toegevoegd.

---

# Resultaat van mijn CV

Na het opslaan werd de CV als gewone Drupal-content gepubliceerd.

De tussenkoppen heb ik duidelijker gemaakt met HTML-opmaak en de onderdelen staan als lijsten.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/cv-resultaat.png" width="800" alt="Eindresultaat persoonlijke CV in Drupal">

---
# Custom theme voor mijn CV

Voor mijn CV heb ik ook een eigen Drupal theme gemaakt.

De map van de theme staat in mijn project onder:

```text
CMS/themes/it_landscape_cv
```
De belangrijkste bestanden zijn:

```text
it_landscape_cv.info.yml
it_landscape_cv.libraries.yml
css/style.css
```

In deze bestanden bevind zich de configuratie van de theme en de koppeling naar mijn css bestand.

## Theme beschikbaar maken in Docker

Om mijn eigen theme te kunnen gebruiken heb ik deze map gekoppeld aan de Drupal container:

```yaml
- ./themes/it_landscape_cv:/opt/drupal/web/themes/custom/it_landscape_cv
```
## Theme activeren

Daarna ben ik in Drupal naar:

```text
Uiterlijk
```

gegaan.

Daar verscheen mijn theme:

```text
IT Landscape CV
```
Ik heb dat dit theme geinstalleerd en als standardtheme gezet.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/custom-theme-active.png" width="900" alt="IT Landscape CV als standaardtheme">


## Resultaat met custom theme

Na het activeren van het theme werd mijn CV met mijn eigen gemaakte stijl weergegeven.

Ik heb via CSS de opmaak van de tekst, tussenkoppen, marges en lijsten aangepast.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/cv-custom-theme.png" width="800" alt="CV met eigen Drupal theme">

---
# Testen of de data bewaard blijft

Ik wilde ook controleren of mijn CV niet zou verdwijnen wanneer de containers opnieuw worden gemaakt.

Daarom heb ik eerst uitgevoerd:

```bash
docker compose down
```

Hiermee werden de containers en het netwerk verwijderd.

Daarna heb ik alles opnieuw gestart:

```bash
docker compose up -d
```

Toen ik Drupal opnieuw opende stond:

```text
CV - Daniel Stanciu
```

nog steeds in de contentlijst.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/cv-persistent.png" width="900" alt="Drupal CV blijft bestaan na container restart">

Dit toont aan dat de data in MariaDB bewaard blijft via:

```text
drupal_db
```

Ook de Drupal `sites`-map wordt apart bewaard via:

```text
drupal_sites
```

---

# Handige commando's

## Drupal en MariaDB starten

```bash
docker compose up -d
```

## Status bekijken

```bash
docker compose ps
```

## Logs bekijken

```bash
docker compose logs
```

## Alleen Drupal-logs

```bash
docker compose logs drupal
```

## Alleen MariaDB-logs

```bash
docker compose logs db
```

## Containers stoppen en verwijderen

```bash
docker compose down
```

Bij dit commando blijven de volumes bestaan.

Daardoor blijft mijn Drupal-data bewaard.

---

# Volumes verwijderen

Wanneer ik ook de volumes zou willen verwijderen, kan dit met:

```bash
docker compose down -v
```

Dit verwijdert ook:

```text
drupal_sites
drupal_db
```

en daardoor kunnen de opgeslagen gegevens verdwijnen.

Voor normaal gebruik wil ik `-v` dus niet gebruiken als ik mijn site wil behouden.

---

# Problemen oplossen

Als Drupal niet werkt, controleer ik eerst:

```bash
docker compose ps
```

Daarmee kan ik zien of zowel Drupal als MariaDB actief zijn.

Daarna kan ik de logs bekijken:

```bash
docker compose logs
```

Voor alleen Drupal:

```bash
docker compose logs drupal
```

Voor alleen MariaDB:

```bash
docker compose logs db
```

Als Drupal geen verbinding met de database kan maken, controleer ik:

- of MariaDB draait;
- of de database `drupal` bestaat;
- of gebruikersnaam en wachtwoord kloppen;
- of de databasehost op `db` staat.

De host moet `db` zijn omdat dat de servicenaam van MariaDB is binnen Docker Compose.

---

# Besluit

Voor dit onderdeel heb ik Drupal en MariaDB met Docker Compose opgezet.

Daarna heb ik:

- Drupal geïnstalleerd;
- Drupal verbonden met MariaDB;
- een eigen CV-contenttype gemaakt;
- een extra tekstveld toegevoegd;
- een persoonlijke CV-pagina gemaakt;
- een eigen Drupal-theme gemaakt en als standaardtheme ingesteld;
- volumes toegevoegd voor persistente opslag;
- getest of mijn CV na het opnieuw aanmaken van de containers nog bleef bestaan.

De databasegegevens worden bewaard in:

```text
drupal_db
```

en de Drupal `sites`-map wordt bewaard in:

```text
drupal_sites
```

Door deze volumes te gebruiken blijft de belangrijkste data behouden wanneer de containers opnieuw worden gestart of aangemaakt.