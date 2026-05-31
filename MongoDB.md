
<img width="1536" height="1024" alt="mongodb" src="https://github.com/user-attachments/assets/e3bb231e-b690-4bac-b56a-04a5eb1f932e" />

## Inleiding tot MongoDB

MongoDB is een NoSQL database die gegevens opslaat in documenten in plaats van tabellen.

In tegenstelling tot relationele databases zoals MySQL werkt MongoDB met collections en documenten in JSON-formaat.

De voordelen van MongoDB:

- Heeft een flexibele datastructuur
- Hoge prestaties
- Gemakkelijk schaalbaar
- Geschikt voor grote hoeveelheden data
- Veel gebruikt in moderne webapplicaties

De praktische toepassingen van MongoDB:

- Webapplicaties
- Mobiele applicaties
- Real-time systemen
- IoT toepassingen
- Cloud gebaseerde toepassingen

---

## Installatie met Docker Compose

Voor deze opdracht werd MongoDB opgezet met Docker Compose.

### Docker Compose bestand

```yaml
services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    ports:
      - "8082:8081"
```

---

## Installatiestappen

### Stap 1 - Docker Compose bestand aanmaken




---

### Stap 2 - Containers starten

```bash
docker compose up -d
```

<img width="1481" height="443" alt="4" src="https://github.com/user-attachments/assets/d4edec40-d619-453e-ba9d-5314e8a5fbee" />

---

### Stap 3 - Containers controleren

```bash
docker ps
```

<img width="1473" height="408" alt="5" src="https://github.com/user-attachments/assets/a19a6f81-3bba-4f87-9e37-b3d318da132e" />


---

### Stap 4 - Mongo Express openen

Mongo Express werd geopend via:

```text
http://localhost:8082
```



---

### Stap 5 - MongoDB succesvol beheerd via Mongo Express

Via Mongo Express konden databases bekeken en beheerd worden.
<img width="988" height="858" alt="6" src="https://github.com/user-attachments/assets/4e95f74e-9b95-4d20-9d4d-cb4ebdddbe82" />

---



## Beheer van MongoDB

### Containers bekijken

```bash
docker ps
```

### Containers stoppen

```bash
docker stop mongodb
```

### Containers starten

```bash
docker start mongodb
```

### Logs bekijken

```bash
docker logs mongodb
```

### Container verwijderen

```bash
docker rm mongodb
```

---

## Gebruik van Docker Volumes

Docker volumes zorgen ervoor dat gegevens bijgehouden worden wanneer containers worden verwijderd of opnieuw worden gestart.

Voordelen van volumes:

- Permanente opslag
- Back-ups mogelijk
- Data blijft behouden
- Gemakkelijk beheer

---

## Besluit

MongoDB werd succesvol opgezet met Docker Compose. Daarnaast werd Mongo Express gebruikt als beheeromgeving om databases te bekijken en te beheren. Dankzij Docker konden de containers eenvoudig gestart, gestopt en beheerd worden.