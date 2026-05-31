
<p align="center">
  <img src="https://github.com/user-attachments/assets/743d9667-3833-43c3-b0cb-abe94d604863" width="600">
</p>

## Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Deployment.

Het doel van CI/CD is om software automatisch te bouwen, testen en publiceren wanneer wijzigingen worden uitgevoerd.

Voordelen van CI/CD:

- Minder manuele taken
- Snellere deployment
- Minder fouten
- Automatische builds
- Betere samenwerking binnen teams

---

## Opdracht

Voor dit onderdeel werd een Docker image automatisch gepubliceerd naar GitHub Container Registry met behulp van GitHub Actions.

---

## Applicatie

Voor de demonstratie werd een eenvoudige HTML pagina gemaakt.

### index.html

```html
<h1>IT Landscape CI/CD Demo</h1>
<p>Docker Image gepubliceerd via GitHub Actions.</p>
```
<img width="697" height="400" alt="5" src="https://github.com/user-attachments/assets/d8cffc8d-b40a-4046-81e8-2a72a155ede8" />



---

## Dockerfile

Voor de applicatie werd onderstaande Dockerfile gebruikt.

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

<img width="597" height="222" alt="3" src="https://github.com/user-attachments/assets/616046b7-fb91-4d7f-a71b-6b153fc9d128" />

---

## Docker image bouwen

De image werd lokaal getest met:

```bash
docker build -t cicd-demo .
```


<img width="1297" height="487" alt="2" src="https://github.com/user-attachments/assets/b88f7820-3e40-4adc-a063-26b05987ef38" />

---

## Container starten

```bash
docker run -d -p 8083:80 cicd-demo
```

---

## Resultaat

Na het starten van de container werd de webpagina succesvol weergegeven.


<img width="393" height="176" alt="4" src="https://github.com/user-attachments/assets/a251787c-4bbb-4459-9a07-6995e50c2e33" />

---

## GitHub Actions Workflow

Voor automatische builds werd GitHub Actions gebruikt.

### docker-publish.yml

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

## GitHub Actions Resultaat

Na het pushen naar GitHub werd de workflow automatisch gestart.

GitHub Actions voerde automatisch volgende taken uit:

1. Repository ophalen
2. Inloggen op GitHub Container Registry
3. Docker image bouwen
4. Docker image publiceren


<img width="1377" height="798" alt="9" src="https://github.com/user-attachments/assets/dae9929b-b395-4cda-93c3-bf95b622f910" />
SS]

---

## Gepubliceerde Docker Image

De Docker image werd automatisch gepubliceerd naar GitHub Container Registry.

Image naam:

```text
ghcr.io/webdeconline/it_landscape:latest
```

<img width="363" height="137" alt="8" src="https://github.com/user-attachments/assets/efb9e1b4-f3a8-4c5b-8f28-e62e56c063dd" />

<img width="1698" height="896" alt="image" src="https://github.com/user-attachments/assets/fb696a6f-278d-4e2d-a056-0ffa2281e919" />

---

## Besluit

De CI/CD pipeline werd succesvol opgezet met GitHub Actions. Wanneer een wijziging naar de main branch wordt gepusht, wordt automatisch een nieuwe Docker image gebouwd en gepubliceerd naar GitHub Container Registry.