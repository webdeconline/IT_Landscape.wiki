<p align="center">
  <img src="https://github.com/user-attachments/assets/743d9667-3833-43c3-b0cb-abe94d604863" width="600" alt="CI/CD">
</p>

# CI/CD met GitHub Actions

## Wat is CI/CD?

CI/CD staat voor **Continuous Integration** en **Continuous Delivery / Deployment**.

Continuous Integration betekent dat wijzigingen aan de broncode regelmatig worden samengevoegd en automatisch gecontroleerd of gebouwd.

Continuous Delivery of Deployment gaat een stap verder en automatiseert het beschikbaar maken of publiceren van een nieuwe versie van de software.

Het doel van CI/CD is om software sneller, consistenter en met minder manuele handelingen te bouwen en publiceren.

Voordelen van CI/CD:

- Minder manuele stappen
- Snellere builds en deployments
- Minder kans op menselijke fouten
- Automatische builds bij wijzigingen
- Reproduceerbare builds
- Betere samenwerking binnen teams

---

# Opdracht

Voor dit onderdeel werd een eenvoudige webapplicatie gemaakt en verpakt in een Docker-image.

Met behulp van GitHub Actions wordt bij een wijziging op de `main`-branch automatisch:

1. de repository opgehaald;
2. ingelogd op GitHub Container Registry;
3. een Docker-image gebouwd;
4. het Docker-image gepubliceerd naar GitHub Container Registry.

Daarna kan het gepubliceerde image opnieuw worden gedownload en als container worden uitgevoerd.

---

# Projectstructuur

De belangrijkste bestanden voor dit onderdeel zijn:

```text
IT_Landscape
│
├── .github
│   └── workflows
│       └── docker-publish.yml
│
└── CICD
    ├── Dockerfile
    └── index.html
```

Het workflowbestand staat in `.github/workflows`.

GitHub Actions gebruikt deze map om workflowbestanden te vinden en automatisch uit te voeren.

---

# Applicatie

Voor de demonstratie werd een eenvoudige HTML-pagina gemaakt.

## index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>IT Landscape CI/CD</title>
</head>
<body>
    <h1>IT Landscape CI/CD Demo</h1>
    <p>Docker Image gepubliceerd via GitHub Actions.</p>
</body>
</html>
```

<img width="697" alt="CI/CD HTML-pagina" src="https://github.com/user-attachments/assets/d8cffc8d-b40a-4046-81e8-2a72a155ede8">

---

# Dockerfile

Voor de applicatie werd een Dockerfile gemaakt.

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

<img width="597" alt="CI/CD Dockerfile" src="https://github.com/user-attachments/assets/616046b7-fb91-4d7f-a71b-6b153fc9d128">

## Uitleg van de Dockerfile

### Base image

```dockerfile
FROM nginx:alpine
```

Hiermee wordt een lichte Nginx-image op basis van Alpine Linux gebruikt.

Nginx wordt gebruikt als webserver voor de HTML-pagina.

### HTML-bestand kopiëren

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Hiermee wordt `index.html` gekopieerd naar de standaard webmap van Nginx.

### Poort

```dockerfile
EXPOSE 80
```

Hiermee wordt aangegeven dat de applicatie in de container HTTP-verkeer gebruikt via poort `80`.

---

# Docker-image lokaal bouwen

Voordat de automatische pipeline werd gebruikt, werd de Docker-image lokaal gebouwd en getest.

```bash
docker build -t cicd-demo .
```

Hiermee wordt vanuit de Dockerfile een image gebouwd met de naam:

```text
cicd-demo
```

<img width="1297" alt="CI/CD Docker build" src="https://github.com/user-attachments/assets/b88f7820-3e40-4adc-a063-26b05987ef38">

---

# Container lokaal starten

De lokaal gebouwde image werd gestart met:

```bash
docker run -d -p 8083:80 --name cicd-demo-container cicd-demo
```

Hierbij wordt poort:

```text
8083
```

van de computer gekoppeld aan poort:

```text
80
```

van de container.

De optie:

```text
-d
```

zorgt ervoor dat de container op de achtergrond blijft draaien.

---

# Lokaal resultaat

Na het starten van de container werd de applicatie geopend via:

```text
http://localhost:8083
```

De webpagina werd succesvol weergegeven.

<img width="393" alt="CI/CD lokale webpagina" src="https://github.com/user-attachments/assets/a251787c-4bbb-4459-9a07-6995e50c2e33">

Hiermee werd eerst lokaal gecontroleerd of de Dockerfile en applicatie correct werkten voordat de automatische pipeline werd gebruikt.

---

# GitHub Actions Workflow

Voor het automatisch bouwen en publiceren van de Docker-image werd GitHub Actions gebruikt.

Het workflowbestand staat in:

```text
.github/workflows/docker-publish.yml
```

## docker-publish.yml

```yaml
name: Build and Push Docker Image

on:
  push:
    branches:
      - main

jobs:
  docker:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push Image
        uses: docker/build-push-action@v5
        with:
          context: ./CICD
          push: true
          tags: ghcr.io/webdeconline/it_landscape:latest
```

---

# Uitleg van de workflow

## Trigger

```yaml
on:
  push:
    branches:
      - main
```

De workflow wordt automatisch uitgevoerd wanneer nieuwe wijzigingen naar de `main`-branch worden gepusht.

Daardoor hoeft de Docker-image niet telkens handmatig gebouwd en gepubliceerd te worden.

---

## Runner

```yaml
runs-on: ubuntu-latest
```

De workflow wordt uitgevoerd op een tijdelijke Ubuntu-runner die door GitHub Actions beschikbaar wordt gesteld.

Op deze omgeving worden de verschillende stappen van de workflow uitgevoerd.

---

## Rechten

```yaml
permissions:
  contents: read
  packages: write
```

De workflow krijgt:

- leesrechten op de inhoud van de repository;
- schrijfrechten voor GitHub Packages.

De schrijfrechten zijn nodig om het Docker-image naar GitHub Container Registry te kunnen publiceren.

---

## Repository ophalen

```yaml
- name: Checkout code
  uses: actions/checkout@v4
```

Met `actions/checkout` wordt de broncode van de repository opgehaald en beschikbaar gemaakt op de GitHub Actions-runner.

---

## Inloggen op GitHub Container Registry

```yaml
- name: Login to GitHub Container Registry
  uses: docker/login-action@v3
```

De workflow logt in op:

```text
ghcr.io
```

Als gebruikersnaam wordt gebruikt:

```yaml
${{ github.actor }}
```

Dit verwijst naar het GitHub-account dat de workflow uitvoert.

Voor authenticatie wordt gebruikt:

```yaml
${{ secrets.GITHUB_TOKEN }}
```

GitHub maakt deze token automatisch beschikbaar tijdens de workflow.

Hierdoor hoeft geen persoonlijk wachtwoord of persoonlijke access token rechtstreeks in het workflowbestand opgeslagen te worden.

---

## Docker-image bouwen en publiceren

```yaml
- name: Build and Push Image
  uses: docker/build-push-action@v5
```

De buildcontext is:

```yaml
context: ./CICD
```

Hiermee wordt aangegeven dat de Dockerfile en applicatiebestanden uit de map `CICD` gebruikt worden.

Met:

```yaml
push: true
```

wordt het gebouwde Docker-image na een succesvolle build automatisch gepubliceerd.

De image krijgt de naam:

```text
ghcr.io/webdeconline/it_landscape:latest
```

---

# GitHub Actions resultaat

Na een push naar de `main`-branch werd de workflow automatisch uitgevoerd.

Tijdens de workflow werden onder andere de volgende stappen uitgevoerd:

1. Repository ophalen
2. Inloggen op GitHub Container Registry
3. Docker-image bouwen
4. Docker-image publiceren

<img width="1377" alt="Geslaagde GitHub Actions workflow" src="https://github.com/user-attachments/assets/dae9929b-b395-4cda-93c3-bf95b622f910">

De groene status geeft aan dat de workflow succesvol is afgerond.

---

# GitHub Container Registry

Na een succesvolle workflow werd het Docker-image gepubliceerd naar GitHub Container Registry.

De naam van het image is:

```text
ghcr.io/webdeconline/it_landscape:latest
```

<img width="363" alt="Gepubliceerd Docker package" src="https://github.com/user-attachments/assets/efb9e1b4-f3a8-4c5b-8f28-e62e56c063dd">

<img width="600" alt="GitHub Container Registry image" src="https://github.com/user-attachments/assets/fb696a6f-278d-4e2d-a056-0ffa2281e919">

Hiermee is het Docker-image beschikbaar als herbruikbaar artifact.

---

# Gepubliceerde image downloaden

Om te controleren of het gepubliceerde image werkelijk bruikbaar was, werd het opnieuw gedownload vanuit GitHub Container Registry.

Hiervoor werd het volgende commando gebruikt:

```bash
docker pull ghcr.io/webdeconline/it_landscape:latest
```

Docker kon het image succesvol downloaden.

Daarna werd rechtstreeks vanuit het gedownloade GHCR-image een nieuwe container gestart:

```bash
docker run -d -p 8084:80 --name cicd-ghcr-test ghcr.io/webdeconline/it_landscape:latest
```

De container gebruikt hierbij poort:

```text
8084
```

op de computer en poort:

```text
80
```

in de container.

Met:

```bash
docker ps
```

werd gecontroleerd dat de container actief was.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CICD/Screenshots/ghcr-pull-run.png" width="900" alt="Docker image downloaden vanuit GHCR en container starten">

In de uitvoer is te zien dat:

```text
ghcr.io/webdeconline/it_landscape:latest
```

wordt gebruikt door de container:

```text
cicd-ghcr-test
```

met de poortmapping:

```text
8084 -> 80
```

---

# Resultaat van het gepubliceerde image

Vervolgens werd de applicatie geopend via:

```text
http://localhost:8084
```

De webpagina werd opnieuw succesvol weergegeven.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CICD/Screenshots/ghcr-resultaat.png" width="700" alt="CI/CD applicatie gestart vanuit GitHub Container Registry">

Op de pagina wordt weergegeven:

```text
IT Landscape CI/CD Demo
Docker Image gepubliceerd via GitHub Actions.
```

Hiermee werd aangetoond dat het Docker-image dat door GitHub Actions gebouwd en gepubliceerd werd ook werkelijk opnieuw kan worden gedownload en uitgevoerd.

---

# Volledige CI/CD-flow

De volledige workflow van broncode tot werkende container ziet er als volgt uit:

```text
Code aanpassen
      ↓
Git commit
      ↓
Push naar main
      ↓
GitHub Actions wordt gestart
      ↓
Repository wordt opgehaald
      ↓
Login bij GitHub Container Registry
      ↓
Docker-image wordt gebouwd
      ↓
Docker-image wordt gepubliceerd
      ↓
Image beschikbaar op ghcr.io
      ↓
docker pull
      ↓
Container starten
      ↓
Werkende webapplicatie
```

Hiermee werd de volledige keten getest.

---

# CI en CD in deze opdracht

## Continuous Integration

Het CI-gedeelte bestaat uit het automatisch uitvoeren van de Docker-build wanneer nieuwe code naar de `main`-branch wordt gepusht.

De workflow haalt de broncode op en probeert automatisch een nieuw image te bouwen.

Hierdoor wordt snel duidelijk wanneer een wijziging ervoor zorgt dat de Docker-build niet meer werkt.

## Continuous Delivery

Het CD-gedeelte in deze opdracht bestaat uit het automatisch publiceren van het succesvol gebouwde Docker-image naar GitHub Container Registry.

De applicatie wordt in deze opdracht niet automatisch naar een productieserver uitgerold.

In plaats daarvan wordt een uitvoerbaar container-image opgeleverd dat daarna op een computer of server kan worden gedownload en gestart.

---

# Handige commando's

## Docker-image lokaal bouwen

```bash
docker build -t cicd-demo ./CICD
```

## Docker-images bekijken

```bash
docker images
```

## Actieve containers bekijken

```bash
docker ps
```

## GHCR-image downloaden

```bash
docker pull ghcr.io/webdeconline/it_landscape:latest
```

## Container vanuit GHCR starten

```bash
docker run -d -p 8084:80 --name cicd-ghcr-test ghcr.io/webdeconline/it_landscape:latest
```

## Testcontainer stoppen

```bash
docker stop cicd-ghcr-test
```

## Testcontainer verwijderen

```bash
docker rm cicd-ghcr-test
```

---

# Hulp bij problemen

Wanneer de GitHub Actions-workflow faalt, controleer ik eerst de logs van de workflow in GitHub.

Belangrijke punten om te controleren zijn:

- staat `docker-publish.yml` in `.github/workflows`;
- staat de Dockerfile in de map `CICD`;
- is `context: ./CICD` correct;
- heeft de workflow `packages: write`;
- is de GHCR image-tag correct;
- is de Dockerfile lokaal buildbaar.

De Dockerfile kan lokaal getest worden met:

```bash
docker build -t cicd-demo ./CICD
```

Als het publiceren lukt maar het image lokaal niet gedownload kan worden, kan gecontroleerd worden of het package bestaat in GitHub Container Registry.

Het image kan getest worden met:

```bash
docker pull ghcr.io/webdeconline/it_landscape:latest
```

Daarna kan gecontroleerd worden of de container draait:

```bash
docker ps
```

---

# Besluit

Met GitHub Actions werd een automatische CI/CD-pipeline opgezet.

Bij een push naar de `main`-branch wordt:

- de repository automatisch opgehaald;
- de Docker-image automatisch gebouwd;
- ingelogd op GitHub Container Registry;
- en het gebouwde Docker-image automatisch gepubliceerd.

De gepubliceerde image is beschikbaar als:

```text
ghcr.io/webdeconline/it_landscape:latest
```

Om de volledige pipeline te controleren, werd dit image daarna opnieuw vanuit GitHub Container Registry gedownload met `docker pull`.

Vervolgens werd rechtstreeks vanuit dit gepubliceerde image een nieuwe container gestart.

De applicatie was daarna succesvol bereikbaar via:

```text
http://localhost:8084
```

Hiermee werd de volledige keten van broncode tot gepubliceerd en uitvoerbaar Docker-image succesvol getest.

De volledige flow is:

```text
Git push
→ GitHub Actions
→ Docker-image bouwen
→ Publiceren naar GitHub Container Registry
→ Docker-image downloaden
→ Container starten
→ Werkende webapplicatie
```

Hierdoor is het build- en publicatieproces reproduceerbaar en hoeft het Docker-image niet telkens handmatig gebouwd en gepubliceerd te worden.