<p align="center">
  <img src="https://github.com/user-attachments/assets/bc5e17c3-a3e2-488d-916b-84d5f07154c3" width="600" alt="Docker">
</p>

# Docker Basics

## Wat is Docker?

Docker is een platform waarmee applicaties in containers kunnen worden uitgevoerd. Een container bevat alles wat nodig is om een applicatie te laten draaien, zoals de code, libraries en configuratiebestanden.

## Waarom Docker gebruiken?

- Eenvoudige installatie van software
- Werkt op verschillende computers op dezelfde manier
- Snelle deployment
- Minder configuratieproblemen
- Goede ondersteuning voor DevOps en CI/CD

### Historiek en huidige toepassingen

Docker bestaat sinds 2013. Containers zijn populair omdat ze lichter zijn dan volledige virtuele machines en omdat een applicatie in dezelfde omgeving kan draaien op verschillende computers.

Docker wordt tegenwoordig onder andere gebruikt voor softwareontwikkeling, testing, CI/CD, microservices en het deployen van applicaties.

---

## Docker images en containers

Een Docker image is een soort blauwdruk waarmee een container kan worden gemaakt. In een image staan bijvoorbeeld de applicatie, de benodigde bestanden en de configuratie die nodig zijn om de applicatie uit te voeren.

Een container is een actieve instantie van een image. Het image zelf verandert niet wanneer een container wordt gestart. Van hetzelfde image kunnen meerdere containers worden gemaakt.

In mijn demo is `docker-basics-demo` het Docker image. Wanneer ik dit image start, wordt er een container gemaakt waarin de Nginx-webserver en mijn HTML-pagina draaien.

---

## Basiscommando's

### Docker-versie controleren

```bash
docker --version
```

Met dit commando kan ik controleren welke versie van Docker op mijn computer geïnstalleerd is.

### Actieve containers bekijken

```bash
docker ps
```

`docker ps` toont alle containers die op dat moment actief zijn.

Tijdens mijn demo gebruikte ik dit commando om te controleren of mijn container correct was gestart.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-ps.png" width="900" alt="Docker ps">

### Alle containers bekijken

```bash
docker ps -a
```

De optie `-a` betekent *all*. Hierdoor worden niet alleen actieve containers weergegeven, maar ook containers die gestopt zijn.

### Docker images bekijken

```bash
docker images
```

Dit commando toont de Docker images die lokaal op mijn computer beschikbaar zijn.

In onderstaande screenshot is mijn eigen image `docker-basics-demo` zichtbaar.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-images.png" width="900" alt="Docker images">

### Een image bouwen

```bash
docker build -t docker-basics-demo .
```

Met `docker build` wordt een nieuw Docker image gebouwd op basis van een Dockerfile.

- `build` geeft aan dat Docker een image moet bouwen.
- `-t` geeft het image een naam of tag.
- `docker-basics-demo` is de naam die ik aan mijn image heb gegeven.
- `.` betekent dat Docker de huidige map gebruikt als build context.

Hieronder is te zien hoe mijn image succesvol werd gebouwd.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-build.png" width="900" alt="Docker build">

### Een container starten

Voor mijn demo gebruikte ik:

```bash
docker run -d -p 8080:80 --name docker-basics-container docker-basics-demo
```

Bij dit commando:

- `docker run` maakt en start een container.
- `-d` laat de container op de achtergrond draaien.
- `-p 8080:80` koppelt poort 8080 van mijn computer aan poort 80 van de container.
- `--name docker-basics-container` geeft de container een herkenbare naam.
- `docker-basics-demo` is het image waarvan de container wordt gemaakt.

Door de poortmapping kon ik mijn website openen via:

```text
http://localhost:8080
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/basis-demo.png" width="700" alt="Docker Basics demo">

### Container stoppen

```bash
docker stop <containernaam>
```

Dit commando stopt een container die momenteel actief is.

Na het stoppen blijft de container bestaan, maar hij draait niet meer. Met `docker ps -a` kan een gestopte container nog steeds worden teruggevonden.

### Container verwijderen

```bash
docker rm <containernaam>
```

Dit commando verwijdert een gestopte container.

Tijdens mijn demo heb ik eerst de container gestopt en daarna verwijderd.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-delete.png" width="900" alt="Docker container verwijderen">

---

# Installatie van Docker Desktop

Voor dit project werd Docker Desktop geïnstalleerd op Windows 11.

Docker Desktop zorgt ervoor dat Docker containers op mijn Windows-computer kunnen worden gebouwd en uitgevoerd.

## Docker Desktop downloaden

Docker Desktop werd eerst gedownload voor Windows.

<img width="770" alt="Docker Desktop downloaden" src="https://github.com/user-attachments/assets/51994e8d-d885-4665-bb44-1bfbd1948594">

---

## Docker configureren

Tijdens de installatie werd Docker Desktop ingesteld om gebruik te maken van **WSL 2**.

WSL staat voor Windows Subsystem for Linux. Hierdoor kunnen Linux-omgevingen binnen Windows worden uitgevoerd. Dit is nuttig omdat veel Docker containers gebaseerd zijn op Linux.

<img width="508" alt="Docker Desktop configuratie" src="https://github.com/user-attachments/assets/7e48ccd4-238d-4e47-907c-3e0b5f59715a">

---

## Installatie voltooid

Na de installatie kon Docker Desktop succesvol worden gestart.

<img width="1020" alt="Docker Desktop geïnstalleerd" src="https://github.com/user-attachments/assets/e2918b51-d600-4c16-bf8c-114ccd205935">

---

# Dockerfile

## Wat is een Dockerfile?

Een Dockerfile is een tekstbestand met instructies waarmee Docker automatisch een image kan bouwen.

In de Dockerfile wordt bijvoorbeeld bepaald:

- welk basisimage gebruikt wordt;
- welke bestanden naar het image gekopieerd worden;
- welke poort door de applicatie gebruikt wordt.

Voor mijn Docker Basics-demo heb ik de volgende Dockerfile gemaakt:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/dockerfile.png" width="700" alt="Dockerfile">

## Uitleg van mijn Dockerfile

### FROM

```dockerfile
FROM nginx:alpine
```

`FROM` bepaalt welk bestaand Docker image als basis wordt gebruikt.

Voor mijn demo gebruik ik `nginx:alpine`.

Nginx is een webserver en de Alpine-versie is een relatief kleine Linux-gebaseerde image.

### COPY

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Met `COPY` wordt mijn lokale `index.html`-bestand naar het Docker image gekopieerd.

`/usr/share/nginx/html/` is de standaard locatie waar Nginx de bestanden van een website verwacht.

### EXPOSE

```dockerfile
EXPOSE 80
```

`EXPOSE 80` geeft aan dat de applicatie in de container gebruikmaakt van poort 80.

Bij het starten van de container heb ik deze poort gekoppeld aan poort 8080 van mijn computer.

---

# Docker Compose

## Wat is Docker Compose?

Docker Compose maakt het mogelijk om de configuratie van één of meerdere Docker services in een YAML-bestand te beschrijven.

In plaats van telkens een lang `docker run`-commando te gebruiken, kan de configuratie in een `compose.yaml`-bestand worden opgeslagen.

Voor mijn Docker Basics-demo heb ik het volgende bestand gebruikt:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/compose-yaml.png" width="700" alt="Docker Compose configuratie">

## Uitleg van compose.yaml

### services

```yaml
services:
```

Onder `services` worden de containers of applicaties beschreven die Docker Compose moet beheren.

### web

```yaml
web:
```

`web` is de naam die ik aan mijn service heb gegeven.

### build

```yaml
build: .
```

`build: .` betekent dat Docker Compose het Docker image moet bouwen met de Dockerfile uit de huidige map.

### ports

```yaml
ports:
  - "8080:80"
```

Hier wordt poort `8080` van mijn computer gekoppeld aan poort `80` van de container.

Daardoor kan ik de website openen via:

```text
http://localhost:8080
```

---

## Docker Compose starten

Ik heb de Compose-configuratie gestart met:

```bash
docker compose up -d
```

- `up` maakt en start de services uit het Compose-bestand.
- `-d` zorgt ervoor dat de containers op de achtergrond blijven draaien.

Tijdens het uitvoeren bouwde Docker Compose automatisch mijn image, maakte het een Docker-netwerk aan en startte het de container.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-compose.png" width="900" alt="Docker Compose uitvoeren">

## Docker Compose controleren

De actieve Compose-services kunnen gecontroleerd worden met:

```bash
docker compose ps
```

Hiermee kon ik controleren dat mijn webservice actief was en dat de poortmapping `8080:80` correct ingesteld was.

---

## Docker Compose stoppen

Om alle containers en netwerken van deze Compose-configuratie te stoppen en op te ruimen gebruikte ik:

```bash
docker compose down
```

`docker compose down` stopt de containers die door Compose werden gestart en verwijdert ook het bijbehorende Compose-netwerk.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-down.png" width="900" alt="Docker Compose down">

---

# Resultaat

Met deze demo heb ik een eenvoudige HTML-pagina:

1. in een eigen Docker image geplaatst;
2. met een Dockerfile gebouwd;
3. als container gestart;
4. via poort `8080` bereikbaar gemaakt;
5. en dezelfde configuratie daarna ook met Docker Compose uitgevoerd.

De werkende pagina was bereikbaar via:

```text
http://localhost:8080
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/basis-demo.png" width="700" alt="Werkende Docker Basics demo">