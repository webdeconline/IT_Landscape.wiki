<p align="center">
  <img src="https://github.com/user-attachments/assets/ef2d62c0-6eb5-4127-98c2-c4afebf9fb65" width="600" alt="Drupal">
</p>

# CMS met Drupal

## Inleiding tot Drupal

Voor deze opdracht heb ik gekozen voor Drupal als Content Management Systeem (CMS).

Drupal is een open-source CMS waarmee websites en webapplicaties kunnen worden gebouwd en beheerd zonder dat alle functionaliteit volledig zelf geprogrammeerd moet worden.

Enkele kenmerken van Drupal:

- Open source
- Geschreven in PHP
- Ondersteunt modules en thema's
- Geschikt voor zowel kleine als grotere websites
- Uitgebreid gebruikers- en rollenbeheer
- Ondersteunt verschillende contenttypes en velden

Drupal wordt onder andere gebruikt voor websites van bedrijven, overheden en onderwijsinstellingen.

---

# Drupal en MariaDB met Docker Compose

Voor deze opdracht worden Drupal en MariaDB uitgevoerd met Docker Compose.

Drupal verzorgt het CMS en de webinterface. MariaDB wordt gebruikt om onder andere gebruikers, configuratie en content van Drupal op te slaan.

Mijn huidige `docker-compose.yml` ziet er als volgt uit:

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

## Uitleg van de configuratie

### Drupal-service

```yaml
drupal:
  image: drupal:latest
```

De service `drupal` gebruikt het officiële Drupal-image.

### Poortmapping

```yaml
ports:
  - "8081:80"
```

Hiermee wordt poort `8081` van mijn computer gekoppeld aan poort `80` van de Drupal-container.

Daardoor is Drupal bereikbaar via:

```text
http://localhost:8081
```

### Afhankelijkheid van de database

```yaml
depends_on:
  - db
```

Hiermee wordt aangegeven dat de Drupal-service afhankelijk is van de databaseservice `db`.

`depends_on` bepaalt de opstartvolgorde van de containers. Het garandeert niet dat MariaDB intern al volledig klaar is om verbindingen te ontvangen.

### MariaDB-service

```yaml
db:
  image: mariadb:latest
```

De service `db` gebruikt het officiële MariaDB-image.

Met de environment-variabelen wordt de databaseconfiguratie ingesteld:

```yaml
MYSQL_ROOT_PASSWORD: rootpassword
MYSQL_DATABASE: drupal
MYSQL_USER: drupal
MYSQL_PASSWORD: drupalpassword
```

Hierdoor wordt een database `drupal` aangemaakt met een gebruiker `drupal`.

Voor deze lokale schoolopdracht worden eenvoudige testwachtwoorden gebruikt. In een productieomgeving zouden wachtwoorden beter via secrets of environmentbestanden worden beheerd en niet rechtstreeks in de repository worden opgeslagen.

---

# Persistente opslag

Voor zowel Drupal als MariaDB worden Docker named volumes gebruikt.

## Drupal-volume

```yaml
volumes:
  - drupal_sites:/var/www/html/sites
```

Het volume `drupal_sites` bewaart de Drupal `sites`-map.

Deze map bevat onder andere site-specifieke configuratiebestanden en bestanden die bij de Drupal-installatie horen.

## Databasevolume

```yaml
volumes:
  - drupal_db:/var/lib/mysql
```

Het volume `drupal_db` bewaart de gegevens van MariaDB.

Hierdoor blijft de opgeslagen Drupal-content bestaan wanneer de containers worden verwijderd en opnieuw aangemaakt.

De volumes worden onderaan het Compose-bestand gedefinieerd:

```yaml
volumes:
  drupal_sites:
  drupal_db:
```

---

# Installatie en opstarten

## Stap 1 - Docker Compose-bestand aanmaken

Het Compose-bestand werd aangemaakt in de map `CMS`.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/compose-yaml.png" width="900" alt="Docker Compose bestand">

---

## Stap 2 - Containers starten

De containers worden gestart met:

```bash
docker compose up -d
```

`docker compose up` maakt en start de services die in het Compose-bestand staan.

De optie `-d` zorgt ervoor dat de containers op de achtergrond blijven draaien.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/compose-up.png" width="900" alt="Docker Compose up">

---

## Stap 3 - Containers controleren

De actieve Compose-services kunnen gecontroleerd worden met:

```bash
docker compose ps
```

Hierbij zijn zowel Drupal als MariaDB zichtbaar.

Drupal gebruikt de poortmapping:

```text
8081 -> 80
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/compose-ps.png" width="900" alt="Drupal en MariaDB containers actief">

---

## Stap 4 - Drupal openen

Drupal wordt geopend via:

```text
http://localhost:8081
```

Bij een nieuwe installatie wordt automatisch de Drupal-installatiewizard geopend.

---

## Stap 5 - Taal kiezen

Voor deze installatie werd Nederlands gekozen.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-language.png" width="900" alt="Drupal taal kiezen">

---

## Stap 6 - Installatieprofiel kiezen

Als installatieprofiel werd **Standaard** gekozen.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-profiel.png" width="900" alt="Drupal installatieprofiel kiezen">

---

## Stap 7 - Database configureren

Drupal gebruikt de MariaDB-container als database.

De volgende instellingen werden gebruikt:

```text
Databasetype: MySQL / MariaDB
Databasenaam: drupal
Gebruikersnaam: drupal
Wachtwoord: drupalpassword
Host: db
Poort: 3306
```

De host is `db` en niet `localhost`.

Dit komt doordat `db` de servicenaam van MariaDB in Docker Compose is. Containers binnen hetzelfde Compose-netwerk kunnen elkaar via hun servicenaam bereiken.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-database.png" width="900" alt="Drupal databaseconfiguratie">

---

## Stap 8 - Website configureren

Tijdens de installatie werden onder andere de volgende gegevens ingesteld:

- Naam van de website
- E-mailadres van de website
- Administratoraccount
- Administratorwachtwoord
- Tijdzone

Voor deze opdracht kreeg de website de naam:

```text
IT Landscape CMS
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-website-instellen1.png" width="900" alt="Drupal website configureren">

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-website-instellen2.png" width="900" alt="Drupal administrator en tijdzone configureren">

---

## Stap 9 - Installatie voltooid

Na het voltooien van de installatie kon de Drupal-website succesvol worden geopend via:

```text
http://localhost:8081
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-finish.png" width="900" alt="Drupal installatie voltooid">

---

# Persoonlijke CV-pagina

Voor deze opdracht heb ik binnen Drupal een persoonlijke CV-pagina gemaakt.

Omdat de gebruikte Drupal-versie geen standaard Basic Page-contenttype bevatte, heb ik zelf een contenttype **CV** aangemaakt.

---

## Stap 1 - Contenttype CV aanmaken

Onder:

```text
Structuur → Inhoudstypen
```

werd een nieuw contenttype aangemaakt.

Naam:

```text
CV
```

Beschrijving:

```text
Inhoudstype voor mijn persoonlijke CV-pagina.
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/drupal-inhoudstype.png" width="900" alt="Drupal CV contenttype">

---

## Stap 2 - Inhoudsveld toevoegen

Het contenttype bevat standaard een titelveld.

Daarna heb ik een extra veld toegevoegd:

```text
Inhoud
```

Als veldtype werd een lang geformatteerd tekstveld gebruikt.

Hierdoor kunnen in mijn CV onder andere:

- koppen
- paragrafen
- opsommingen
- links
- HTML-opmaak

worden gebruikt.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/velden-beheren.png" width="900" alt="Velden van CV contenttype beheren">

---

## Stap 3 - CV-content aanmaken

Via:

```text
Inhoud → Inhoud toevoegen → CV
```

werd mijn persoonlijke CV aangemaakt.

De pagina bevat de volgende onderdelen:

- Over mij
- Opleiding
- Technische vaardigheden
- Projecten
- Interesses

Onder de technische vaardigheden staan onder andere:

- Python
- C#
- .NET
- JavaScript
- SQL
- HTML en CSS
- Git en GitHub
- Docker

Bij projecten worden onder andere vermeld:

- IT Landscape-projecten
- Softwareprojecten voor school
- Stallaris
- Racecore
- Webdeconline

---

# Eindresultaat van de CV-pagina

Na het opslaan werd de CV gepubliceerd als Drupal-content.

De koppen werden met HTML-opmaak duidelijk van elkaar onderscheiden en de verschillende onderdelen worden als lijsten weergegeven.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/cv-resultaat.png" width="800" alt="Eindresultaat persoonlijke CV in Drupal">

---

# Persistentie testen

Een belangrijk onderdeel van de configuratie is dat de gegevens niet verdwijnen wanneer de containers opnieuw worden aangemaakt.

Hiervoor heb ik eerst de containers gestopt en verwijderd met:

```bash
docker compose down
```

Daarna werden ze opnieuw gestart:

```bash
docker compose up -d
```

Vervolgens werd Drupal opnieuw geopend.

De eerder aangemaakte content:

```text
CV - Daniel Stanciu
```

was nog steeds aanwezig en stond nog steeds als **Gepubliceerd** in Drupal.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CMS/Screenshots/cv-persistent.png" width="900" alt="Drupal CV blijft bestaan na container restart">

Dit toont aan dat de gegevens van MariaDB correct persistent worden opgeslagen in het volume:

```text
drupal_db
```

Ook de Drupal `sites`-map gebruikt een afzonderlijk persistent volume:

```text
drupal_sites
```

---

# Handige beheercommando's

## Containers starten

```bash
docker compose up -d
```

Start de Drupal- en MariaDB-services.

## Status controleren

```bash
docker compose ps
```

Toont de status van de services binnen deze Compose-configuratie.

## Logs bekijken

```bash
docker compose logs
```

Toont de logs van alle services.

### Alleen Drupal-logs

```bash
docker compose logs drupal
```

### Alleen MariaDB-logs

```bash
docker compose logs db
```

## Containers stoppen

```bash
docker compose down
```

Hiermee worden de containers en het Compose-netwerk gestopt en verwijderd.

De named volumes blijven hierbij bestaan.

Daarom blijven ook de opgeslagen gegevens beschikbaar wanneer de containers later opnieuw worden aangemaakt.

---

## Volumes verwijderen

Het volgende commando verwijdert naast de containers ook de volumes:

```bash
docker compose down -v
```

Dit zou ook de persistente Drupal- en databasegegevens verwijderen.

Daarom wordt `-v` niet gebruikt wanneer de opgeslagen gegevens behouden moeten blijven.

---

# Hulp bij problemen

Wanneer Drupal niet correct start, controleer ik eerst de status van de containers:

```bash
docker compose ps
```

Daarna kunnen de logs gecontroleerd worden:

```bash
docker compose logs
```

Voor Drupal:

```bash
docker compose logs drupal
```

Voor MariaDB:

```bash
docker compose logs db
```

Wanneer Drupal geen verbinding met MariaDB kan maken, controleer ik onder andere:

- of de MariaDB-container actief is;
- of de database `drupal` bestaat;
- of de gebruikersnaam en het wachtwoord overeenkomen;
- of de host op `db` staat;
- of beide containers onderdeel zijn van dezelfde Compose-configuratie.

De databasehost moet binnen Drupal `db` zijn en niet `localhost`, omdat `db` de servicenaam van de MariaDB-container is.

---

# Besluit

Drupal werd succesvol uitgevoerd met Docker Compose en gekoppeld aan een MariaDB-database.

Tijdens deze opdracht heb ik:

- Drupal en MariaDB met Docker Compose gestart;
- de Drupal-installatie uitgevoerd;
- Drupal met MariaDB verbonden;
- een eigen CV-contenttype gemaakt;
- een geformatteerd inhoudsveld toegevoegd;
- een persoonlijke CV-pagina gepubliceerd;
- Docker named volumes toegevoegd;
- en gecontroleerd dat de opgeslagen content na het opnieuw aanmaken van de containers behouden blijft.

Door gebruik te maken van de volumes `drupal_sites` en `drupal_db` blijven de belangrijke site- en databasegegevens persistent opgeslagen.