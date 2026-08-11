<p align="center">
  <img src="https://github.com/user-attachments/assets/743d9667-3833-43c3-b0cb-abe94d604863" width="600" alt="CI/CD">
</p>

# CI/CD met GitHub Actions

## Wat is CI/CD?

CI/CD staat voor **Continuous Integration** en **Continuous Delivery / Deployment**.

Bij Continuous Integration worden wijzigingen aan de code regelmatig samengevoegd en automatisch gecontroleerd of gebouwd.

Continuous Delivery of Deployment gaat nog een stap verder. Hierbij kan een nieuwe versie van de software automatisch klaargezet of gepubliceerd worden.

Het voordeel hiervan is dat er minder handmatig werk nodig is en dat fouten sneller opgemerkt kunnen worden.

Enkele voordelen van CI/CD:

- Minder manuele stappen
- Snellere builds
- Minder kans op fouten
- Automatische uitvoering bij wijzigingen
- Hetzelfde buildproces kan telkens opnieuw gebruikt worden
- Handig wanneer meerdere mensen aan hetzelfde project werken

---

# Opdracht

Voor dit onderdeel heb ik een eenvoudige webpagina gemaakt en deze in een Docker-image geplaatst.

Daarna heb ik GitHub Actions gebruikt om het Docker-image automatisch te bouwen en te publiceren.

Wanneer ik iets naar de `main`-branch push, gebeurt automatisch het volgende:

1. GitHub haalt mijn repository op
2. De workflow logt in op GitHub Container Registry
3. Er wordt een Docker-image gebouwd
4. Het image wordt gepubliceerd naar GitHub Container Registry

Daarna kan ik het gepubliceerde image opnieuw downloaden en lokaal uitvoeren.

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

Het workflowbestand staat in:

```text
.github/workflows
```

GitHub Actions zoekt in deze map naar workflows die automatisch uitgevoerd moeten worden.

---

# HTML-pagina

Voor de test heb ik een eenvoudige HTML-pagina gemaakt.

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

De pagina is bewust eenvoudig gehouden. Voor deze opdracht was het vooral belangrijk om aan te tonen dat het Docker-image automatisch gebouwd en gepubliceerd kan worden.

---

# Dockerfile

Om de HTML-pagina in een container te laten draaien heb ik deze Dockerfile gebruikt:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

<img width="597" alt="CI/CD Dockerfile" src="https://github.com/user-attachments/assets/616046b7-fb91-4d7f-a71b-6b153fc9d128">

## Uitleg

Met:

```dockerfile
FROM nginx:alpine
```

gebruik ik Nginx als webserver. De Alpine-versie is een kleine en lichte versie van het image.

Daarna wordt mijn HTML-bestand naar de webmap van Nginx gekopieerd:

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Tot slot wordt poort `80` gebruikt:

```dockerfile
EXPOSE 80
```

Via deze poort kan Nginx de webpagina aanbieden.

---

# Docker-image lokaal testen

Voordat ik GitHub Actions gebruikte, heb ik eerst gecontroleerd of mijn Dockerfile lokaal werkte.

Ik bouwde het image met:

```bash
docker build -t cicd-demo .
```

Hierbij krijgt het image de naam:

```text
cicd-demo
```

<img width="1297" alt="CI/CD Docker build" src="https://github.com/user-attachments/assets/b88f7820-3e40-4adc-a063-26b05987ef38">

---

# Container starten

Daarna heb ik een container gestart met:

```bash
docker run -d -p 8083:80 --name cicd-demo-container cicd-demo
```

Poort `8083` van mijn computer wordt hierbij gekoppeld aan poort `80` van de container.

De optie `-d` zorgt ervoor dat de container op de achtergrond blijft draaien.

---

# Lokaal resultaat

Na het starten van de container kon ik de pagina openen via:

```text
http://localhost:8083
```

De pagina werd correct weergegeven.

<img width="393" alt="CI/CD lokale webpagina" src="https://github.com/user-attachments/assets/a251787c-4bbb-4459-9a07-6995e50c2e33">

Op deze manier wist ik dat de Dockerfile en mijn HTML-pagina correct werkten voordat ik de automatische workflow ging gebruiken.

---

# GitHub Actions workflow

Voor het automatisch bouwen en publiceren van het Docker-image heb ik GitHub Actions gebruikt.

Het workflowbestand staat hier:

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

## Wanneer wordt de workflow gestart?

```yaml
on:
  push:
    branches:
      - main
```

Dit betekent dat de workflow automatisch wordt uitgevoerd wanneer er iets naar de `main`-branch wordt gepusht.

Ik moet het Docker-image dus niet elke keer zelf opnieuw bouwen en publiceren.

---

## GitHub Actions runner

```yaml
runs-on: ubuntu-latest
```

GitHub voert de workflow uit op een Ubuntu-machine die tijdelijk voor de workflow wordt aangemaakt.

---

## Rechten

```yaml
permissions:
  contents: read
  packages: write
```

De workflow moet de inhoud van mijn repository kunnen lezen.

Daarnaast heeft hij schrijfrechten nodig voor packages, omdat het Docker-image naar GitHub Container Registry wordt gestuurd.

---

## Code ophalen

```yaml
- name: Checkout code
  uses: actions/checkout@v4
```

Deze stap haalt mijn repository op zodat de volgende stappen de Dockerfile en andere bestanden kunnen gebruiken.

---

## Inloggen bij GitHub Container Registry

```yaml
- name: Login to GitHub Container Registry
  uses: docker/login-action@v3
```

Hiermee logt de workflow in bij:

```text
ghcr.io
```

Als gebruikersnaam wordt mijn GitHub-account gebruikt:

```yaml
${{ github.actor }}
```

Voor het wachtwoord wordt de automatisch beschikbare GitHub-token gebruikt:

```yaml
${{ secrets.GITHUB_TOKEN }}
```

Hierdoor hoef ik mijn eigen wachtwoord niet in het workflowbestand te zetten.

---

## Docker-image bouwen en publiceren

De laatste belangrijke stap is:

```yaml
- name: Build and Push Image
  uses: docker/build-push-action@v5
```

De map `CICD` wordt gebruikt als buildcontext:

```yaml
context: ./CICD
```

Met:

```yaml
push: true
```

wordt het image na een succesvolle build automatisch gepubliceerd.

Het image wordt gepubliceerd als:

```text
ghcr.io/webdeconline/it_landscape:latest
```

---

# Resultaat in GitHub Actions

Na een push naar `main` werd de workflow automatisch gestart.

De workflow voerde onder andere deze stappen uit:

1. Repository ophalen
2. Inloggen bij GitHub Container Registry
3. Docker-image bouwen
4. Docker-image publiceren

<img width="1377" alt="Geslaagde GitHub Actions workflow" src="https://github.com/user-attachments/assets/dae9929b-b395-4cda-93c3-bf95b622f910">

De workflow werd succesvol afgerond.

---

# GitHub Container Registry

Na het uitvoeren van de workflow stond het Docker-image in GitHub Container Registry.

De naam van het image is:

```text
ghcr.io/webdeconline/it_landscape:latest
```

<img width="363" alt="Gepubliceerd Docker package" src="https://github.com/user-attachments/assets/efb9e1b4-f3a8-4c5b-8f28-e62e56c063dd">

<img width="600" alt="GitHub Container Registry image" src="https://github.com/user-attachments/assets/fb696a6f-278d-4e2d-a056-0ffa2281e919">

Hiermee wist ik dat de workflow het image daadwerkelijk naar GitHub had gepubliceerd.

---

# Image opnieuw downloaden en testen

Ik wilde ook controleren of het gepubliceerde image echt opnieuw gebruikt kon worden.

Daarom heb ik het image rechtstreeks uit GitHub Container Registry gedownload:

```bash
docker pull ghcr.io/webdeconline/it_landscape:latest
```

De download werd succesvol uitgevoerd.

Daarna heb ik rechtstreeks vanuit dat image een nieuwe container gestart:

```bash
docker run -d -p 8084:80 --name cicd-ghcr-test ghcr.io/webdeconline/it_landscape:latest
```

Ik gebruikte hiervoor poort `8084`.

Daarna controleerde ik de container met:

```bash
docker ps
```

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CICD/Screenshots/ghcr-pull-run.png" width="900" alt="Docker image uit GitHub Container Registry downloaden en starten">

Hier is te zien dat container:

```text
cicd-ghcr-test
```

actief is en het image:

```text
ghcr.io/webdeconline/it_landscape:latest
```

gebruikt.

De poortmapping is:

```text
8084 -> 80
```

---

# Eindresultaat

Als laatste heb ik de container geopend via:

```text
http://localhost:8084
```

De pagina verscheen opnieuw correct.

<img src="https://raw.githubusercontent.com/webdeconline/IT_Landscape/main/CICD/Screenshots/ghcr-resultaat.png" width="700" alt="CI/CD applicatie vanuit GitHub Container Registry">

Op de pagina staat:

```text
IT Landscape CI/CD Demo
Docker Image gepubliceerd via GitHub Actions.
```

Dit toont aan dat het image dat door GitHub Actions werd gebouwd en gepubliceerd ook werkelijk opnieuw gebruikt kan worden.

---

# Volledige werking

De volledige werkwijze ziet er uiteindelijk als volgt uit:

```text
Code aanpassen
      ↓
Commit maken
      ↓
Push naar main
      ↓
GitHub Actions start
      ↓
Docker-image bouwen
      ↓
Image naar GHCR sturen
      ↓
Docker pull
      ↓
Container starten
      ↓
Webpagina openen
```

Hiermee heb ik de volledige flow getest.

---

# CI en CD in mijn opdracht

## Continuous Integration

Het CI-gedeelte is vooral het automatisch bouwen van het Docker-image nadat er code naar `main` wordt gepusht.

Als de Docker-build zou mislukken, is dit zichtbaar in GitHub Actions.

## Continuous Delivery

Het CD-gedeelte is het automatisch publiceren van het gebouwde Docker-image naar GitHub Container Registry.

In deze opdracht wordt de website niet automatisch op een echte productieserver geplaatst.

Het resultaat van de pipeline is een Docker-image dat daarna bijvoorbeeld op een server kan worden gedownload en gestart.

---

# Handige commando's

## Lokaal image bouwen

```bash
docker build -t cicd-demo ./CICD
```

## Images bekijken

```bash
docker images
```

## Actieve containers bekijken

```bash
docker ps
```

## Image uit GHCR downloaden

```bash
docker pull ghcr.io/webdeconline/it_landscape:latest
```

## Container vanuit GHCR starten

```bash
docker run -d -p 8084:80 --name cicd-ghcr-test ghcr.io/webdeconline/it_landscape:latest
```

## Container stoppen

```bash
docker stop cicd-ghcr-test
```

## Container verwijderen

```bash
docker rm cicd-ghcr-test
```

---

# Problemen oplossen

Als de workflow niet werkt, controleer ik eerst de foutmelding in GitHub Actions.

Dingen die ik daarbij kan controleren:

- staat `docker-publish.yml` in `.github/workflows`;
- staat de Dockerfile in de map `CICD`;
- klopt `context: ./CICD`;
- heeft de workflow `packages: write`;
- klopt de naam van het GHCR-image;
- werkt de Dockerfile lokaal.

De Dockerfile kan lokaal opnieuw getest worden met:

```bash
docker build -t cicd-demo ./CICD
```

Als het image wel gepubliceerd is maar lokaal niet werkt, kan ik het opnieuw downloaden met:

```bash
docker pull ghcr.io/webdeconline/it_landscape:latest
```

Daarna controleer ik met:

```bash
docker ps
```

of de container effectief actief is.

---

# Besluit

Voor dit onderdeel heb ik GitHub Actions gebruikt om een eenvoudige CI/CD-pipeline op te zetten.

Wanneer ik wijzigingen naar de `main`-branch push, wordt automatisch een Docker-image gebouwd en gepubliceerd naar GitHub Container Registry.

Het gepubliceerde image is:

```text
ghcr.io/webdeconline/it_landscape:latest
```

Daarna heb ik het image opnieuw gedownload met `docker pull` en er een nieuwe container mee gestart.

De webpagina was vervolgens bereikbaar via:

```text
http://localhost:8084
```

Hiermee heb ik gecontroleerd dat niet alleen de GitHub Actions-workflow succesvol is, maar ook dat het gepubliceerde Docker-image werkelijk bruikbaar is.

De volledige flow die ik heb getest is:

```text
Git push
→ GitHub Actions
→ Docker-image bouwen
→ Image publiceren naar GHCR
→ Image downloaden
→ Container starten
→ Webpagina werkt
```