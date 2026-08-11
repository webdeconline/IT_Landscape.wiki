<p align="center">
  <img src="https://github.com/user-attachments/assets/743d9667-3833-43c3-b0cb-abe94d604863" width="600" alt="CI/CD">
</p>

# CI/CD met GitHub Actions

## Wat is CI/CD?

CI/CD staat voor **Continuous Integration** en **Continuous Delivery / Deployment**.

Continuous Integration betekent dat wijzigingen aan de broncode regelmatig worden samengevoegd en automatisch gecontroleerd of gebouwd.

Continuous Delivery of Deployment gaat een stap verder en automatiseert het beschikbaar maken of publiceren van een nieuwe versie.

Het doel van CI/CD is om software sneller en consistenter te bouwen, testen en publiceren.

Voordelen van CI/CD:

- Minder manuele stappen
- Snellere builds en deployments
- Minder kans op menselijke fouten
- Automatische controle bij wijzigingen
- Reproduceerbare builds
- Betere samenwerking binnen teams

---

# Opdracht

Voor dit onderdeel werd een eenvoudige webapplicatie in een Docker-image verpakt.

Met behulp van GitHub Actions wordt bij een wijziging op de `main`-branch automatisch:

1. de repository opgehaald;
2. ingelogd op GitHub Container Registry;
3. een Docker-image gebouwd;
4. het image gepubliceerd naar GitHub Container Registry.

De gepubliceerde image kan daarna opnieuw worden gedownload en als container worden uitgevoerd.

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

Het workflowbestand staat in `.github/workflows`, omdat GitHub Actions alleen workflows uit deze map automatisch detecteert.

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

## Uitleg

### Base image

```dockerfile
FROM nginx:alpine
```

Hiermee wordt een lichte Nginx-image op basis van Alpine Linux gebruikt.

### HTML-bestand kopiëren

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Het HTML-bestand wordt gekopieerd naar de standaardmap die Nginx gebruikt voor webpagina's.

### Poort

```dockerfile
EXPOSE 80
```

De container gebruikt poort `80` voor HTTP-verkeer.

---

# Docker-image lokaal bouwen

Voordat de automatische pipeline werd gebruikt, werd de image lokaal getest.

```bash
docker build -t cicd-demo .
```

Hiermee wordt vanuit de Dockerfile een image gemaakt met de lokale naam:

```text
cicd-demo
```

<img width="1297" alt="CI/CD Docker build" src="https://github.com/user-attachments/assets/b88f7820-3e40-4adc-a063-26b05987ef38">

---

# Container lokaal starten

De image werd lokaal gestart met:

```bash
docker run -d -p 8083:80 --name cicd-demo-container cicd-demo
```

Hierbij wordt:

```text
localhost:8083
```

gekoppeld aan poort `80` in de container.

De optie `-d` zorgt ervoor dat de container op de achtergrond draait.

---

# Lokaal resultaat

Na het starten van de container kon de pagina geopend worden via:

```text
http://localhost:8083
```

De webpagina werd succesvol weergegeven.

<img width="393" alt="CI/CD lokale webpagina" src="https://github.com/user-attachments/assets/a251787c-4bbb-4459-9a07-6995e50c2e33">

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

De workflow wordt automatisch uitgevoerd wanneer er nieuwe wijzigingen naar de `main`-branch worden gepusht.

---

## Runner

```yaml
runs-on: ubuntu-latest
```

De workflow wordt uitgevoerd op een virtuele Ubuntu-machine van GitHub Actions.

---

## Rechten

```yaml
permissions:
  contents: read
  packages: write
```

De workflow heeft:

- leesrechten op de repository;
- schrijfrechten voor GitHub Packages / GitHub Container Registry.

Deze rechten zijn nodig om het Docker-image naar GHCR te kunnen publiceren.

---

## Repository ophalen

```yaml
- name: Checkout code
  uses: actions/checkout@v4
```

Met `actions/checkout` wordt de inhoud van de repository beschikbaar gemaakt op de GitHub Actions-runner.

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

Dit is de GitHub-gebruiker die de workflow uitvoert.

Als authenticatie wordt gebruikt:

```yaml
${{ secrets.GITHUB_TOKEN }}
```

GitHub maakt deze token automatisch beschikbaar tijdens de workflow.

Er hoeft hiervoor dus geen persoonlijk wachtwoord in de repository opgeslagen te worden.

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

Dit betekent dat de Dockerfile en bijhorende applicatiebestanden uit de map `CICD` gebruikt worden.

Met:

```yaml
push: true
```

wordt het resultaat na de build naar de registry gepubliceerd.

De image krijgt de tag:

```text
ghcr.io/webdeconline/it_landscape:latest
```

---

# GitHub Actions resultaat

Na een push naar de `main`-branch wordt de workflow automatisch gestart.

Tijdens een succesvolle workflow worden onder andere volgende stappen uitgevoerd:

1. Repository ophalen
2. Inloggen bij GHCR
3. Docker-build uitvoeren
4. Docker-image publiceren

<img width="1377" alt="Geslaagde GitHub Actions workflow" src="https://github.com/user-attachments/assets/dae9929b-b395-4cda-93c3-bf95b622f910">

Een groene workflow-run betekent dat alle stappen succesvol werden uitgevoerd.

---

# GitHub Container Registry

Na een succesvolle workflow wordt het Docker-image gepubliceerd naar GitHub Container Registry.

De naam van het image is:

```text
ghcr.io/webdeconline/it_landscape:latest
```

<img width="363" alt="Gepubliceerd Docker package" src="https://github.com/user-attachments/assets/efb9e1b4-f3a8-4c5b-8f28-e62e56c063dd">

<img width="600" alt="GitHub Container Registry image" src="https://github.com/user-attachments/assets/fb696a6f-278d-4e2d-a056-0ffa2281e919">

---

# Gepubliceerde image gebruiken

De image kan opnieuw uit GitHub Container Registry worden opgehaald met:

```bash
docker pull ghcr.io/webdeconline/it_landscape:latest
```

Daarna kan er een container uit worden gestart:

```bash
docker run -d -p 8083:80 ghcr.io/webdeconline/it_landscape:latest
```

Hiermee kan exact het image dat door GitHub Actions gebouwd werd lokaal opnieuw worden uitgevoerd.

Dit is een belangrijk voordeel van een container registry: hetzelfde gebouwde artifact kan op verschillende systemen gebruikt worden.

---

# Pipeline in het kort

De volledige flow ziet er als volgt uit:

```text
Code aanpassen
      ↓
Git commit
      ↓
Push naar main
      ↓
GitHub Actions start
      ↓
Repository checkout
      ↓
Login bij GHCR
      ↓
Docker-image bouwen
      ↓
Docker-image publiceren
      ↓
Image beschikbaar via ghcr.io
```

---

# Hulp bij problemen

Wanneer de workflow faalt, controleer ik eerst de GitHub Actions-log.

Belangrijke punten om te controleren zijn:

- staat `docker-publish.yml` in `.github/workflows`;
- staat de Dockerfile in `CICD`;
- is `context: ./CICD` correct;
- heeft de workflow `packages: write`;
- is de image-tag correct;
- is de Dockerfile lokaal buildbaar.

De Dockerfile kan lokaal gecontroleerd worden met:

```bash
docker build -t cicd-demo ./CICD
```

De lokaal beschikbare images kunnen bekeken worden met:

```bash
docker images
```

Actieve containers kunnen bekeken worden met:

```bash
docker ps
```

---

# CI en CD in deze opdracht

Het CI-gedeelte bestaat uit het automatisch uitvoeren van de build wanneer nieuwe code naar `main` wordt gepusht.

Het CD-gedeelte in deze opdracht bestaat uit het automatisch publiceren van de gebouwde Docker-image naar GitHub Container Registry.

De applicatie wordt dus niet automatisch naar een productieserver gedeployed. De pipeline levert automatisch een nieuw container-image op dat daarna op een server of andere computer gebruikt kan worden.

---

# Besluit

Met GitHub Actions werd een automatische CI/CD-pipeline opgezet.

Bij een push naar de `main`-branch wordt:

- de repository automatisch opgehaald;
- de Docker-image automatisch gebouwd;
- ingelogd op GitHub Container Registry;
- en de gebouwde image automatisch gepubliceerd.

De image wordt gepubliceerd als:

```text
ghcr.io/webdeconline/it_landscape:latest
```

Hierdoor is het buildproces reproduceerbaar en hoeft het Docker-image niet telkens handmatig gebouwd en gepubliceerd te worden.