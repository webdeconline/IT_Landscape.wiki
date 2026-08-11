<p align="center">
  <img src="https://github.com/user-attachments/assets/e3bb231e-b690-4bac-b56a-04a5eb1f932e" width="600" alt="MongoDB">
</p>

# MongoDB

## Inleiding tot MongoDB

MongoDB is een NoSQL-database die gegevens opslaat in documenten in plaats van in klassieke tabellen.

In tegenstelling tot relationele databases zoals MySQL werkt MongoDB met databases, collections en documenten. De documenten hebben een structuur die sterk lijkt op JSON.

Enkele voordelen van MongoDB:

- Flexibele datastructuur
- Goede prestaties
- Gemakkelijk schaalbaar
- Geschikt voor grote hoeveelheden data
- Veel gebruikt in moderne webapplicaties
- Documenten hoeven niet allemaal exact dezelfde structuur te hebben

MongoDB wordt onder andere gebruikt voor:

- Webapplicaties
- Mobiele applicaties
- Real-time systemen
- IoT-toepassingen
- Cloudtoepassingen
- Applicaties waarbij flexibel gestructureerde gegevens nodig zijn

---

# MongoDB met Docker Compose

Voor deze opdracht werden MongoDB en Mongo Express uitgevoerd met Docker Compose.

MongoDB verzorgt de database.

Mongo Express is een webinterface waarmee databases, collections en documenten bekeken en beheerd kunnen worden.

Mijn huidige `docker-compose.yml` ziet er als volgt uit:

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

## Uitleg van de configuratie

### MongoDB-service

```yaml
mongodb:
  image: mongo:latest
```

De service `mongodb` gebruikt het officiële MongoDB-image.

De container krijgt de naam:

```yaml
container_name: mongodb
```

### MongoDB-poort

```yaml
ports:
  - "27017:27017"
```

MongoDB gebruikt standaard poort `27017`.

Hiermee wordt poort `27017` van mijn computer gekoppeld aan poort `27017` van de container.

### MongoDB administrator

```yaml
environment:
  MONGO_INITDB_ROOT_USERNAME: admin
  MONGO_INITDB_ROOT_PASSWORD: password123
```

Met deze environment-variabelen wordt bij de eerste initialisatie een administratoraccount aangemaakt.

Voor deze lokale schoolopdracht worden eenvoudige testgegevens gebruikt. In een productieomgeving zouden wachtwoorden beter via secrets of een `.env`-bestand worden beheerd.

---

# Mongo Express

Mongo Express wordt gebruikt als grafische webinterface voor MongoDB.

```yaml
mongo-express:
  image: mongo-express:latest
```

Mongo Express is bereikbaar via:

```yaml
ports:
  - "8082:8081"
```

Daardoor kan de webinterface geopend worden via:

```text
http://localhost:8082
```

De verbinding met MongoDB wordt ingesteld met:

```yaml
ME_CONFIG_MONGODB_SERVER: mongodb
```

`mongodb` is hier de servicenaam van de MongoDB-container.

De twee containers bevinden zich binnen hetzelfde Docker Compose-netwerk en kunnen elkaar daarom via hun servicenaam bereiken.

---

# Persistente opslag

Voor MongoDB wordt een Docker named volume gebruikt.

```yaml
volumes:
  - mongodb_data:/data/db
```

MongoDB bewaart zijn databasebestanden standaard in:

```text
/data/db
```

Door deze map te koppelen aan het named volume `mongodb_data` blijven de gegevens bestaan wanneer de MongoDB-container verwijderd en opnieuw aangemaakt wordt.

Het volume wordt onderaan het Compose-bestand gedefinieerd:

```yaml
volumes:
  mongodb_data:
```

---

# Installatie en opstarten

## Stap 1 - Docker Compose-bestand aanmaken

Het bestand `docker-compose.yml` werd aangemaakt in de map:

```text
MongoDB
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/compose-yaml.png" width="900" alt="MongoDB Docker Compose bestand">

---

## Stap 2 - Containers starten

De containers worden gestart met:

```bash
docker compose up -d
```

De optie `-d` zorgt ervoor dat de containers op de achtergrond blijven draaien.

---

## Stap 3 - Containers controleren

De status van de Compose-services wordt gecontroleerd met:

```bash
docker compose ps
```

Hierbij zijn zowel `mongodb` als `mongo-express` zichtbaar.

MongoDB is beschikbaar op:

```text
27017
```

Mongo Express is beschikbaar op:

```text
8082
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/docker-compose-ps.png" width="900" alt="MongoDB en Mongo Express containers actief">

---

# Mongo Express openen

Mongo Express wordt geopend via:

```text
http://localhost:8082
```

Daar kunnen databases, collections en documenten beheerd worden.

---

# Testdatabase aanmaken

Om MongoDB praktisch te testen heb ik een eigen database aangemaakt:

```text
it_landscape
```

Daarin werd een collection aangemaakt:

```text
students
```

Vervolgens werd een document toegevoegd:

```json
{
  "name": "Daniel",
  "course": "Programmeren",
  "school": "UCLL Leuven"
}
```

In MongoDB krijgt ieder document automatisch een unieke `_id` wanneer deze niet zelf wordt opgegeven.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/student-document.png" width="900" alt="Student document in MongoDB">

---

# Persistentie testen

Om te controleren of de MongoDB-data persistent wordt opgeslagen, werden de containers eerst verwijderd:

```bash
docker compose down
```

Daarna werden ze opnieuw aangemaakt:

```bash
docker compose up -d
```

Na het opnieuw starten werd Mongo Express opnieuw geopend.

De database:

```text
it_landscape
```

en de collection:

```text
students
```

waren nog steeds aanwezig.

Ook het eerder aangemaakte studentdocument bleef bestaan.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/mongodb-persistend.png" width="900" alt="MongoDB gegevens blijven bestaan na restart">

Hiermee werd aangetoond dat het Docker-volume:

```text
mongodb_data
```

correct werkt.

---

# Backup maken met mongodump

Naast persistente opslag werd ook een backup van de MongoDB-database gemaakt.

Hiervoor werd `mongodump` gebruikt.

Het gebruikte commando was:

```bash
mongodump \
  --username admin \
  --password password123 \
  --authenticationDatabase admin \
  --db it_landscape \
  --out /tmp/backup
```

Omdat MongoDB in Docker draait, werd dit commando uitgevoerd in de MongoDB-container.

De backup werd daarna vanuit de container naar de computer gekopieerd.

De backup bevat onder andere:

```text
students.bson
students.metadata.json
```

Het `.bson`-bestand bevat de daadwerkelijke gegevens van de collection.

Het `.metadata.json`-bestand bevat metadata over de collection.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/mongodump-backup.png" width="900" alt="MongoDB backup met mongodump">

---

# Backup herstellen met mongorestore

Om te controleren of de backup bruikbaar was, heb ik deze teruggezet naar een aparte database.

De herstelde database kreeg de naam:

```text
it_landscape_restore
```

Hierdoor bleef de originele database `it_landscape` onaangetast.

Voor de restore werd `mongorestore` gebruikt.

Na de restore meldde MongoDB:

```text
1 document(s) restored successfully
```

Daarna werd het resultaat met `mongosh` gecontroleerd.

Het herstelde document bevatte opnieuw:

```text
name: Daniel
course: Programmeren
school: UCLL Leuven
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/MongoDB/Screenshots/mongorestore-result.png" width="900" alt="MongoDB restore succesvol uitgevoerd">

Hiermee werd aangetoond dat zowel de backup als de restore correct werken.

---

# MongoDB beheren

## Compose-services starten

```bash
docker compose up -d
```

## Status bekijken

```bash
docker compose ps
```

## Compose-services stoppen

```bash
docker compose down
```

## Logs van MongoDB bekijken

```bash
docker logs mongodb
```

Of via Docker Compose:

```bash
docker compose logs mongodb
```

## Logs van Mongo Express bekijken

```bash
docker compose logs mongo-express
```

## Alleen MongoDB-container stoppen

```bash
docker stop mongodb
```

## Alleen MongoDB-container starten

```bash
docker start mongodb
```

---

# Verschil tussen container verwijderen en volume verwijderen

Het commando:

```bash
docker compose down
```

verwijdert de containers en het netwerk, maar laat de named volumes bestaan.

Daardoor blijft de MongoDB-data behouden.

Wanneer het volgende commando gebruikt wordt:

```bash
docker compose down -v
```

worden ook de volumes verwijderd.

Hierdoor zouden de gegevens uit `mongodb_data` verloren gaan.

Daarom wordt `-v` niet gebruikt wanneer de opgeslagen databasegegevens behouden moeten blijven.

---

# Hulp bij problemen

Wanneer Mongo Express niet onmiddellijk bereikbaar is na:

```bash
docker compose up -d
```

kan MongoDB nog bezig zijn met opstarten.

Eerst controleer ik de status:

```bash
docker compose ps
```

Daarna kunnen de logs bekeken worden.

MongoDB:

```bash
docker compose logs mongodb
```

Mongo Express:

```bash
docker compose logs mongo-express
```

Mongo Express gebruikt als MongoDB-host:

```text
mongodb
```

en niet `localhost`.

Dit komt doordat `mongodb` de servicenaam van de MongoDB-container is binnen Docker Compose.

---

# Belangrijkste MongoDB-concepten

## Database

Een database bevat één of meerdere collections.

Voor deze opdracht werd bijvoorbeeld gebruikt:

```text
it_landscape
```

## Collection

Een collection is vergelijkbaar met een tabel in een relationele database, maar documenten binnen dezelfde collection hoeven niet noodzakelijk exact dezelfde structuur te hebben.

Voor deze opdracht werd gebruikt:

```text
students
```

## Document

Een document bevat de daadwerkelijke gegevens.

Voorbeeld:

```json
{
  "name": "Daniel",
  "course": "Programmeren",
  "school": "UCLL Leuven"
}
```

## _id

MongoDB geeft ieder document standaard een uniek `_id`-veld.

Dit veld identificeert het document binnen de collection.

---

# Besluit

MongoDB werd succesvol opgezet met Docker Compose.

Tijdens deze opdracht heb ik:

- MongoDB uitgevoerd in een Docker-container;
- Mongo Express als beheerinterface gebruikt;
- administratorgegevens ingesteld;
- een persistent Docker-volume toegevoegd;
- een eigen database `it_landscape` aangemaakt;
- een collection `students` aangemaakt;
- een document toegevoegd;
- gecontroleerd dat de gegevens na een containerrestart behouden blijven;
- een backup gemaakt met `mongodump`;
- de backup teruggezet met `mongorestore`;
- en de herstelde gegevens gecontroleerd met `mongosh`.

Door gebruik te maken van het volume `mongodb_data` blijven de databasegegevens persistent opgeslagen, terwijl `mongodump` en `mongorestore` gebruikt kunnen worden om afzonderlijke backups te maken en te herstellen.