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
- Ondersteunt verschillende soorten content en velden

Drupal wordt onder andere gebruikt voor websites van bedrijven, overheden en onderwijsinstellingen.

---

## Drupal en MariaDB met Docker Compose

Voor deze opdracht worden Drupal en MariaDB uitgevoerd met Docker Compose.

Drupal verzorgt het CMS en de webinterface. MariaDB wordt gebruikt om gegevens van Drupal op te slaan, zoals gebruikers, configuratie en content.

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

### Uitleg van de configuratie

De service `drupal` gebruikt het officiële Drupal-image.

```yaml
image: drupal:latest
```

De volgende poortmapping:

```yaml
ports:
  - "8081:80"
```

zorgt ervoor dat Drupal via poort `8081` van mijn computer bereikbaar is, terwijl de webserver in de container op poort `80` draait.

Met:

```yaml
depends_on:
  - db
```

wordt aangegeven dat Drupal afhankelijk is van de databaseservice `db`.

De databaseservice gebruikt MariaDB:

```yaml
image: mariadb:latest
```

De environment-variabelen maken de database `drupal` en de bijhorende databasegebruiker aan.

---

## Persistente opslag

Voor Drupal en MariaDB worden Docker volumes gebruikt.

```yaml
volumes:
  - drupal_sites:/var/www/html/sites
```

Het volume `drupal_sites` bewaart gegevens uit de Drupal `sites`-map, zoals configuratie en bestanden.

```yaml
volumes:
  - drupal_db:/var/lib/mysql
```

Het volume `drupal_db` bewaart de bestanden van de MariaDB-database.

Hierdoor blijven de Drupal-site en de opgeslagen content bestaan wanneer de containers worden gestopt en opnieuw worden aangemaakt.

> Voeg hier de nieuwe screenshot van je aangepaste `docker-compose.yml` toe.

---

# Installatie en opstarten

## Stap 1 - Docker Compose-bestand aanmaken

Het Compose-bestand werd aangemaakt in de map `CMS`.

<img width="1280" alt="Docker Compose-bestand" src="https://github.com/user-attachments/assets/b1b4ec8f-313a-4a31-92c2-e5dc665393a5">

---

## Stap 2 - Containers starten

De containers worden gestart met:

```bash
docker compose up -d
```

De optie `-d` zorgt ervoor dat de containers op de achtergrond blijven draaien.

<img width="1482" alt="Docker Compose up" src="https://github.com/user-attachments/assets/973e6ff7-34cd-4b9b-92ea-e91f26996149">

---

## Stap 3 - Containers controleren

De actieve services kunnen gecontroleerd worden met:

```bash
docker compose ps
```

Hierbij zijn zowel Drupal als MariaDB zichtbaar.

> Gebruik hier bij voorkeur je nieuwe screenshot van `docker compose ps`, omdat daarop duidelijk zowel `cms-db-1` als `cms-drupal-1` en de poortmapping `8081:80` zichtbaar zijn.

---

## Stap 4 - Drupal openen

Drupal is bereikbaar via:

```text
http://localhost:8081
```

Bij een eerste installatie wordt automatisch de Drupal-installatiewizard geopend.

---

## Stap 5 - Taal kiezen

Voor deze installatie werd Nederlands gekozen.

<img width="1361" alt="Drupal taal kiezen" src="https://github.com/user-attachments/assets/6d3ff676-5157-4847-9c50-2fcad543c133">

---

## Stap 6 - Installatieprofiel kiezen

Als installatieprofiel werd **Standaard** gekozen.

> Voeg hier je nieuwe screenshot `drupal-profiel.png` toe.

---

## Stap 7 - Database configureren

Drupal gebruikt de MariaDB-container als database.

De volgende gegevens werden gebruikt:

```text
Databasetype: MySQL / MariaDB
Databasenaam: drupal
Gebruikersnaam: drupal
Wachtwoord: drupalpassword
Host: db
Poort: 3306
```

De host is `db` omdat dit de naam van de databaseservice in Docker Compose is. Containers binnen dezelfde Compose-configuratie kunnen elkaar via hun servicenaam bereiken.

> Voeg hier je nieuwe screenshot `drupal-database.png` toe.

---

## Stap 8 - Website configureren

Tijdens de configuratie werden onder andere de volgende gegevens ingesteld:

- Naam van de website
- E-mailadres
- Administratoraccount
- Tijdzone

Voor deze opdracht kreeg de site de naam:

```text
IT Landscape CMS
```

> Voeg hier je screenshot `drupal-site-config.png` toe.

---

## Stap 9 - Installatie voltooid

Na de installatie werd de Drupal-website succesvol geopend op:

```text
http://localhost:8081
```

> Voeg hier je nieuwe screenshot `drupal-installed.png` toe.

---

# CV-pagina maken

Voor deze opdracht werd binnen Drupal een persoonlijke CV-pagina aangemaakt.

Omdat mijn Drupal-versie geen standaard Basic Page-contenttype bevatte, heb ik zelf een contenttype **CV** aangemaakt.

## Stap 1 - Contenttype CV maken

Het nieuwe contenttype kreeg de naam:

```text
CV
```

en de beschrijving:

```text
Inhoudstype voor mijn persoonlijke CV-pagina.
```

> Voeg hier je screenshot van het aangemaakte CV-contenttype toe.

---

## Stap 2 - Inhoudsveld toevoegen

Aan het contenttype werd een veld `Inhoud` toegevoegd.

Voor dit veld werd gebruikgemaakt van een lang geformatteerd tekstveld zodat koppen, lijsten en andere HTML-opmaak gebruikt konden worden.

> Voeg hier je screenshot van **Velden beheren** toe waarop `Titel` en `Inhoud` zichtbaar zijn.

---

## Stap 3 - CV-content aanmaken

Daarna werd via:

```text
Inhoud → Inhoud toevoegen → CV
```

een nieuwe CV-pagina aangemaakt.

De pagina bevat onder andere:

- Over mij
- Opleiding
- Technische vaardigheden
- Projecten
- Interesses

De CV bevat bijvoorbeeld programmeervaardigheden zoals:

- Python
- C#
- .NET
- JavaScript
- SQL
- HTML en CSS
- Git en GitHub
- Docker

> Voeg hier je screenshot van het ingevulde CV-formulier toe.

---

## Eindresultaat CV

Na het opslaan werd de CV als gepubliceerde Drupal-content weergegeven.

> Voeg hier `cv-resultaat.png` toe.

De gepubliceerde content is ook zichtbaar in het Drupal-beheer onder **Inhoud**.

> Voeg hier `cv-content-list.png` toe.

---

# Persistentie testen

Om te controleren of de gegevens werkelijk persistent worden opgeslagen, heb ik de containers volledig gestopt en opnieuw aangemaakt.

Eerst:

```bash
docker compose down
```

Daarna:

```bash
docker compose up -d
```

Na het opnieuw starten van de containers was de CV-content nog steeds aanwezig in Drupal.

Dit toont aan dat de databasegegevens behouden blijven in het Docker-volume `drupal_db`.

> Voeg hier `cv-persistent.png` toe.

---

# Handige beheercommando's

## Containers starten

```bash
docker compose up -d
```

## Status controleren

```bash
docker compose ps
```

## Logs bekijken

```bash
docker compose logs
```

## Containers stoppen en verwijderen

```bash
docker compose down
```

Bij normaal gebruik van `docker compose down` blijven de named volumes bestaan.

Het commando:

```bash
docker compose down -v
```

zou ook de volumes verwijderen en daardoor de persistente gegevens wissen. Dit commando wordt daarom niet gebruikt wanneer de opgeslagen Drupal-data behouden moet blijven.

---

# Hulp bij problemen

Bij problemen kan eerst gecontroleerd worden of beide containers actief zijn:

```bash
docker compose ps
```

Daarna kunnen de logs bekeken worden:

```bash
docker compose logs
```

Specifiek voor Drupal:

```bash
docker compose logs drupal
```

Specifiek voor MariaDB:

```bash
docker compose logs db
```

Bij databaseproblemen is het belangrijk dat Drupal als databasehost `db` gebruikt en niet `localhost`, omdat `db` de servicenaam van MariaDB binnen Docker Compose is.

---

# Besluit

Drupal werd succesvol opgezet met Docker Compose en gekoppeld aan een MariaDB-database.

Daarnaast werd een eigen CV-contenttype aangemaakt en een persoonlijke CV-pagina gepubliceerd. Door Docker volumes te gebruiken blijven zowel de Drupal-configuratie als de databasegegevens bestaan wanneer de containers worden gestopt en opnieuw gestart.

Hierdoor is de CMS-omgeving reproduceerbaar en blijven de opgeslagen gegevens persistent.