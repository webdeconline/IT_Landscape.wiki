<p align="center">
  <img src="https://github.com/user-attachments/assets/e3bb231e-b690-4bac-b56a-04a5eb1f932e" width="600" alt="MongoDB">
</p>

# MongoDB

## Wat is MongoDB?

MongoDB is een NoSQL-database.

In plaats van gegevens in tabellen en rijen op te slaan, werkt MongoDB met databases, collections en documenten.

Die documenten lijken sterk op JSON-objecten.

Enkele voordelen van MongoDB zijn:

- Flexibele datastructuur
- Gemakkelijk uit te breiden
- Geschikt voor grote hoeveelheden data
- Goede prestaties
- Handig voor moderne webapplicaties
- Documenten binnen dezelfde collection hoeven niet altijd exact dezelfde structuur te hebben

MongoDB wordt bijvoorbeeld gebruikt voor:

- Webapplicaties
- Mobiele applicaties
- Real-time systemen
- IoT-toepassingen
- Cloudapplicaties

---

# MongoDB en Mongo Express met Docker Compose

Voor deze opdracht heb ik MongoDB en Mongo Express met Docker Compose uitgevoerd.

MongoDB is de database zelf.

Mongo Express is een webinterface waarmee ik databases, collections en documenten kan bekijken en beheren.

Mijn `docker-compose.yml` ziet er zo uit:

```yaml
services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password123
    volumes:
      - mongodb_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    ports:
      - "8082:8081"
    environment:
      ME_CONFIG_BASICAUTH_USERNAME: admin
      ME_CONFIG_BASICAUTH_PASSWORD: password123
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: password123
      ME_CONFIG_MONGODB_SERVER: mongodb
    depends_on:
      - mongodb

volumes:
  mongodb_data:
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/compose-yaml.png" width="900" alt="MongoDB Docker Compose configuratie">

---

# Uitleg van het Compose-bestand

## MongoDB-service

```yaml
mongodb:
  image: mongo:latest
```

Hiermee gebruik ik het officiële MongoDB-image.

De container krijgt de naam:

```yaml
container_name: mongodb
```

---

## Poort van MongoDB

```yaml
ports:
  - "27017:27017"
```

MongoDB gebruikt standaard poort `27017`.

Hiermee wordt poort `27017` van mijn computer gekoppeld aan dezelfde poort in de container.

---

## Administratoraccount

```yaml
environment:
  MONGO_INITDB_ROOT_USERNAME: admin
  MONGO_INITDB_ROOT_PASSWORD: password123
```

Met deze instellingen wordt bij de eerste initialisatie een administratoraccount aangemaakt.

Voor deze opdracht heb ik eenvoudige testgegevens gebruikt.

---

# Mongo Express

Voor het beheer van MongoDB heb ik Mongo Express gebruikt.

```yaml
mongo-express:
  image: mongo-express:latest
```

De webinterface draait in de container op poort `8081`.

Ik heb die gekoppeld aan poort `8082` op mijn computer:

```yaml
ports:
  - "8082:8081"
```

Daardoor kan ik Mongo Express openen via:

```text
http://localhost:8082
```

De verbinding met MongoDB wordt ingesteld met:

```yaml
ME_CONFIG_MONGODB_SERVER: mongodb
```

Hier staat `mongodb` en niet `localhost`, omdat `mongodb` de servicenaam van de databasecontainer is binnen Docker Compose.

---

# Persistente opslag

Ik wilde voorkomen dat mijn database zou verdwijnen wanneer de container opnieuw werd aangemaakt.

Daarom heb ik een Docker-volume toegevoegd:

```yaml
volumes:
  - mongodb_data:/data/db
```

MongoDB bewaart zijn databasebestanden in:

```text
/data/db
```

Door deze map aan het volume `mongodb_data` te koppelen blijft de database bestaan buiten de container.

Onderaan het Compose-bestand wordt het volume aangemaakt:

```yaml
volumes:
  mongodb_data:
```

---

# Containers starten

Ik start MongoDB en Mongo Express met:

```bash
docker compose up -d
```

De optie `-d` zorgt ervoor dat de containers op de achtergrond blijven draaien.

---

# Containers controleren

Daarna controleer ik met:

```bash
docker compose ps
```

of beide containers actief zijn.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/docker-compose-ps.png" width="900" alt="MongoDB en Mongo Express containers actief">

Hier is te zien dat:

- MongoDB actief is op poort `27017`
- Mongo Express actief is op poort `8082`

---

# Mongo Express openen

Daarna open ik:

```text
http://localhost:8082
```

Via Mongo Express kan ik databases, collections en documenten bekijken en aanpassen.

---

# Eigen database maken

Om MongoDB te testen heb ik een eigen database gemaakt:

```text
it_landscape
```

Daarin heb ik een collection gemaakt:

```text
students
```

Vervolgens heb ik dit document toegevoegd:

```json
{
  "name": "Daniel",
  "course": "Programmeren",
  "school": "UCLL Leuven"
}
```

MongoDB maakt automatisch een uniek `_id` aan wanneer ik dat zelf niet opgeef.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/student-document.png" width="900" alt="Student document in MongoDB">

---

# Testen of de data bewaard blijft

Om te controleren of het volume werkt heb ik eerst de containers verwijderd met:

```bash
docker compose down
```

Daarna heb ik ze opnieuw gestart:

```bash
docker compose up -d
```

Toen ik Mongo Express opnieuw opende waren:

```text
it_landscape
```

en:

```text
students
```

nog steeds aanwezig.

Ook het document met mijn testgegevens stond er nog.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/mongodb-persistent.png" width="900" alt="MongoDB gegevens blijven bestaan na restart">

Hiermee heb ik gecontroleerd dat het volume:

```text
mongodb_data
```

correct werkt.

---

# Backup maken

Naast het Docker-volume heb ik ook een echte backup van de database gemaakt.

Daarvoor heb ik `mongodump` gebruikt.

Het commando werd in de MongoDB-container uitgevoerd:

```bash
mongodump \
  --username admin \
  --password password123 \
  --authenticationDatabase admin \
  --db it_landscape \
  --out /tmp/backup
```

Hiermee werd een backup gemaakt van de database:

```text
it_landscape
```

De backup bevatte onder andere:

```text
students.bson
students.metadata.json
```

Het `.bson`-bestand bevat de gegevens van de collection.

Het metadata-bestand bevat informatie over de collection.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/mongodump-backup.png" width="900" alt="MongoDB backup met mongodump">

---

# Backup terugzetten

Ik wilde ook controleren of de backup werkelijk bruikbaar was.

Daarom heb ik hem teruggezet naar een aparte database:

```text
it_landscape_restore
```

Zo bleef mijn originele database gewoon bestaan.

Voor de restore gebruikte ik `mongorestore`.

Na het uitvoeren van de restore kreeg ik:

```text
1 document(s) restored successfully
```

Daarna heb ik met `mongosh` gecontroleerd of het document terug aanwezig was.

Ik kreeg opnieuw:

```text
name: Daniel
course: Programmeren
school: UCLL Leuven
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/mongorestore-result.png" width="900" alt="MongoDB restore succesvol uitgevoerd">

Hiermee wist ik dat zowel de backup als de restore werkte.

---

# Belangrijkste MongoDB-concepten
## Schaalbaarheid

MongoDB kan opgeschaald worden wanneer een applicatie groeit. Dat kan bijvoorbeeld door data over meerdere servers te verdelen. Daardoor kan MongoDB grotere hoeveelheden data en meer gebruikers verwerken.

## Database

Een database bevat collections.

In mijn opdracht gebruik ik:

```text
it_landscape
```

---

## Collection

Een collection bevat documenten.

Mijn collection heet:

```text
students
```

Een collection lijkt een beetje op een tabel bij een relationele database.

Het verschil is dat documenten in MongoDB flexibeler kunnen zijn en niet altijd exact dezelfde velden hoeven te bevatten.

---

## Document

Een document bevat de eigenlijke gegevens.

Bijvoorbeeld:

```json
{
  "name": "Daniel",
  "course": "Programmeren",
  "school": "UCLL Leuven"
}
```

---
## BSON

MongoDB bewaart documenten intern in BSON-formaat. BSON lijkt op JSON, maar ondersteunt extra datatypes die handig zijn voor databases.
---
## _id

MongoDB geeft standaard elk document een uniek `_id`.

Dit wordt gebruikt om het document te identificeren.

---

# Handige commando's

## MongoDB en Mongo Express starten

```bash
docker compose up -d
```

## Status controleren

```bash
docker compose ps
```

## Alles stoppen

```bash
docker compose down
```

## Logs van MongoDB bekijken

```bash
docker compose logs mongodb
```

## Logs van Mongo Express bekijken

```bash
docker compose logs mongo-express
```

## Alleen MongoDB stoppen

```bash
docker stop mongodb
```

## Alleen MongoDB opnieuw starten

```bash
docker start mongodb
```

---

# Container verwijderen tegenover volume verwijderen

Met:

```bash
docker compose down
```

worden de containers en het Docker-netwerk verwijderd.

Het volume blijft wel bestaan.

Daardoor blijft mijn MongoDB-data bewaard.

Als ik ook de volumes zou verwijderen met:

```bash
docker compose down -v
```

dan wordt ook:

```text
mongodb_data
```

verwijderd.

Dan zou de opgeslagen database verloren kunnen gaan.

Daarom gebruik ik `-v` niet als ik mijn gegevens wil bewaren.

---

# Problemen oplossen

Wanneer Mongo Express niet direct werkt na:

```bash
docker compose up -d
```

kan het zijn dat MongoDB zelf nog aan het opstarten is.

Dan controleer ik eerst:

```bash
docker compose ps
```

Daarna kan ik de logs bekijken.

Voor MongoDB:

```bash
docker compose logs mongodb
```

Voor Mongo Express:

```bash
docker compose logs mongo-express
```

Als Mongo Express geen verbinding kan maken met MongoDB controleer ik ook of deze instelling correct staat:

```text
ME_CONFIG_MONGODB_SERVER=mongodb
```

De host moet `mongodb` zijn omdat dat de servicenaam van de MongoDB-container is.

---

# Besluit

Voor dit onderdeel heb ik MongoDB en Mongo Express met Docker Compose opgezet.

Daarna heb ik:

- MongoDB in een container uitgevoerd
- Mongo Express gebruikt om de database te beheren
- een volume toegevoegd voor persistente opslag
- de database `it_landscape` gemaakt
- de collection `students` gemaakt
- een document toegevoegd
- gecontroleerd of de data na een restart nog aanwezig was
- een backup gemaakt met `mongodump`
- de backup hersteld met `mongorestore`
- en het resultaat gecontroleerd met `mongosh`

Mijn databasegegevens worden bewaard via:

```text
mongodb_data
```

Door het volume blijft de data bestaan wanneer de container opnieuw wordt aangemaakt.

Met `mongodump` en `mongorestore` heb ik daarnaast getest hoe ik een aparte backup kan maken en terugzetten.