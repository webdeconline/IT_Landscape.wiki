<p align="center">
  <img src="https://github.com/user-attachments/assets/bc5e17c3-a3e2-488d-916b-84d5f07154c3" width="600" alt="Docker">
</p>

# Docker Basics

## Wat is Docker?

Docker is een platform waar je applicaties in containers kan draaien, zo een container heeft alles om een applicatie te kunnen uitvoeren zoals code, libraries en configuratiebestanden. Het voordeel ervan is  dat een applicatie op verschillende computers in ongeveer dezelfde omgeving kan draaien.

---

# Waarom Docker gebruiken?

Enkele voordelen van Docker zijn:

- Software is eenvoudiger op te starten
- De omgeving blijft op verschillende computers hetzelfde
- Containers starten snel
- Minder problemen met verschillende configuraties
- Handig voor development, testing en CI/CD
- Applicaties kunnen eenvoudiger verplaatst worden tussen systemen

## Historiek en toepassingen

Docker bestaat sinds 2013.

Containers werden populair omdat ze meestal lichter zijn dan volledige virtuele machines. Bij een virtuele machine draait er meestal een volledig apart besturingssysteem.


Docker wordt tegenwoordig bijvoorbeeld gebruikt voor:

- Softwareontwikkeling
- Testing
- CI/CD
- Microservices
- Webapplicaties
- Deployment naar servers en cloudomgevingen

---

# Docker images en containers

Een Docker image kan je zien als een soort basis of blauwdruk. In het image staan de bestanden en de instellingen die je nodig hebt om een applicatie te laten draaien.

In mijn demo heet mijn image:

```text
docker-basics-demo
```

Wanneer ik deze image start, wordt er een container gemaakt waarin Nginx mijn HTML pagina uitvoert.
Van hetzelfde image kunnen ook meerdere containers gestart worden.

---

# Basiscommando's

## Docker-versie controleren

```bash
docker --version
```

Met dit commando controleer ik welke Docker-versie op mijn computer geïnstalleerd is.

---

## Actieve containers bekijken

```bash
docker ps
```

Dit toont de containers die op dit moment actief zijn.
Tijdens mijn demo heb ik dit gebruikt om te controleren of mijn container correct draaide.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-ps.png" width="900" alt="Docker ps">

---

## Alle containers bekijken

```bash
docker ps -a
```

Met `-a` worden ook de containers getoond die niet meer actief zijn.

Zo kon ik bijvoorbeeld controleren of een gestopte container nog aanwezig was.

---

## Docker images bekijken

```bash
docker images
```

Dit commando toont de Docker images die lokaal op mijn computer staan.
Hier is mijn eigen image `docker-basics-demo` zichtbaar.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-images.png" width="900" alt="Docker images">

---

# Een eigen Docker image bouwen

Voor mijn demo heb ik eerst een image gebouwd met:

```bash
docker build -t docker-basics-demo .
```

Hierbij betekent:

- `docker build` dat Docker een nieuw image moet bouwen
- `-t` geeft het image een naam
- `docker-basics-demo` is de naam van mijn image
- `.` betekent dat Docker de bestanden uit de huidige map gebruikt

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-build.png" width="900" alt="Docker build">

---

# Container starten

Daarna heb ik de container gestart met:

```bash
docker run -d -p 8080:80 --name docker-basics-container docker-basics-demo
```

Bij dit commando:

- `docker run` maakt en start een container
- `-d` laat de container op de achtergrond draaien
- `-p 8080:80` koppelt poort 8080 van mijn computer aan poort 80 van de container
- `--name` geeft de container een eigen naam
- `docker-basics-demo` is het image dat gebruikt wordt

Daarna kon ik de pagina openen via:

```text
http://localhost:8080
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/basis-demo.png" width="700" alt="Docker Basics demo">

---

# Container stoppen

Om mijn container te stoppen gebruikte ik:

```bash
docker stop docker-basics-container
```

Na het stoppen bestaat de container nog wel, maar hij draait niet meer.

Met:

```bash
docker ps -a
```

kan ik hem dan nog terugvinden.

---

# Container verwijderen

Een gestopte container kan verwijderd worden met:

```bash
docker rm docker-basics-container
```

Tijdens mijn demo heb ik de container eerst gestopt en daarna verwijderd.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-delete.png" width="900" alt="Docker container verwijderen">

---

# Docker Desktop installeren

Voor deze opdracht heb ik Docker Desktop gebruikt op Windows 11.
Docker Desktop geeft mij een eenvoudige manier om Docker containers en images op Windows te gebruiken en te beheren.

## Docker Desktop downloaden

Eerst heb ik Docker Desktop voor Windows gedownload.

<img width="770" alt="Docker Desktop downloaden" src="https://github.com/user-attachments/assets/51994e8d-d885-4665-bb44-1bfbd1948594">

---

## Docker configureren

Tijdens de installatie werd Docker ingesteld om WSL 2 te gebruiken.

WSL staat voor:

```text
Windows Subsystem for Linux
```

Zo kan ik een windows Linux omgevingen uitvoeren en dat is handig omdat veel Docker images gebaseerd zijn op Linux.

<img width="508" alt="Docker Desktop configuratie" src="https://github.com/user-attachments/assets/7e48ccd4-238d-4e47-907c-3e0b5f59715a">

---

## Installatie voltooid

Na de installatie kon Docker Desktop correct gestart worden.

<img width="1020" alt="Docker Desktop geïnstalleerd" src="https://github.com/user-attachments/assets/e2918b51-d600-4c16-bf8c-114ccd205935">

Daarna heb ik Docker getest door containers en images lokaal uit te voeren.

---

# Dockerfile

## Wat is een Dockerfile?

Een Dockerfile is een tekstbestand waarin staat hoe Docker een image moet bouwen.

In zo'n bestand kan ik bijvoorbeeld aangeven:

- welk bestaand image als basis gebruikt wordt
- welke bestanden gekopieerd moeten worden
- welke poort de applicatie gebruikt

Voor mijn demo heb ik deze Dockerfile gemaakt:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/dockerfile.png" width="700" alt="Dockerfile">

---

# Uitleg van mijn Dockerfile

## FROM

```dockerfile
FROM nginx:alpine
```

Hiermee gebruik ik het Nginx-image als basis. Nginx is een webserver.
Ik heb de Alpine variant gebruikt.
---

## COPY

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Hiermee kopieer ik mijn eigen `index.html` naar de map waar Nginx de bestanden van de website verwacht.

---

## EXPOSE

```dockerfile
EXPOSE 80
```

Zo geef ik aan dat de webserver in de container poort '80' word gebruikt. Dus als ik een container start dan koppel ik deze poort aan poort '8080' van mijn computer.

---

# Docker Compose

## Wat is Docker Compose?

Met Docker compose kan ik dus de configuratie van de containers in een YAML bestand opslaan. Zo hoef ik niet telkens een 'docker run' commando opnieuw uit te voeren.
Voor mijn demo heb ik dit `compose.yaml`-bestand gebruikt:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/compose-yaml.png" width="700" alt="Docker Compose configuratie">

---

# Uitleg van compose.yaml

## services

```yaml
services:
```

Hieronder worden de services beschreven die Docker Compose moet beheren.

---

## web

```yaml
web:
```

`web` is de naam die ik aan mijn service heb gegeven.

---

## build

```yaml
build: .
```

Hiermee geef ik aan dat Docker Compose een image moet bouwen met de Dockerfile uit de huidige map.

---

## ports

```yaml
ports:
  - "8080:80"
```

Zo wordt poort `8080` van mijn computer gekoppeld aan poort `80` van de container.

Zo blijft de pagina bereikbaar via:

```text
http://localhost:8080
```

---

# Docker Compose starten

Ik startte mijn Compose-configuratie met:

```bash
docker compose up -d
```

`up` zorgt ervoor dat de services aangemaakt en gestart worden.

`-d` zorgt ervoor dat ze op de achtergrond blijven draaien.

Tijdens deze stap bouwde Docker Compose mijn image en maakte het netwerk aan en startte het de container.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-compose.png" width="900" alt="Docker Compose uitvoeren">

---

# Status van Docker Compose controleren

Daarna controleerde ik de service met:

```bash
docker compose ps
```

Hier kon ik zien dat de webservice actief was en dat de poortmapping correct ingesteld was.

---

# Docker Compose stoppen

Om alles opnieuw te stoppen gebruikte ik:

```bash
docker compose down
```

Dit stopt en verwijdert de containers die gestart werden en ook de bijhorende Compose netwerk word verwijdert.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/docker-down.png" width="900" alt="Docker Compose down">

---

# Verschil tussen Docker run en Docker Compose

Voor deze kleine demo kon ik de container rechtstreeks starten met:

```bash
docker run
```
Het werkt goed wanneer ik maar 1 eenvoudige container heb, docker compose is handiger wanneer ik de configuratie in een bestand wil bewaren of meerdere services samen wil beheren.
Bij mijn CMS- en MongoDB-opdrachten was compose bijvoorbeeld handig omdat daar meerdere containers samen moesten werken.

---

# Resultaat

Voor deze Docker Basics-demo heb ik:

- een eigen HTML-pagina gemaakt
- een Dockerfile gemaakt
- een Docker-image gebouwd
- een container gestart
- poortmapping gebruikt
- de container gestopt en verwijderd
- Docker Compose gebruikt
- en gecontroleerd dat de webpagina vanuit de container werkte

De pagina was bereikbaar via:

```text
http://localhost:8080
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/DockerBasics/Screenshots/basis-demo.png" width="700" alt="Werkende Docker Basics demo">

---

# Besluit
In deze opdracht heb ik dus de basis van Docker getest en ik heb ook geleerd wat her verschil is tussen een docker image en container en hoe dat ik zelf een image kan bouwen met een dockerfile. Ik heb ook geleerd hoe ik de containers moet starten, controlleren , stoppen en verwijderen.
Met de docker compose heb ik dezelfde configuratie in een YAML bestand gezet en zo hoefde ik dezelfde configuratie niet telkens opnieuw als een lange commando uit te voeren.
