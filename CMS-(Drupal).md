
<img width="1536" height="1024" alt="CMS" src="https://github.com/user-attachments/assets/ef2d62c0-6eb5-4127-98c2-c4afebf9fb65" />

## Inleiding tot Drupal

Voor deze opdracht heb ik gekozen voor Drupal als Content Management Systeem (CMS).

Drupal is een open-source CMS waarmee websites en webapplicaties gebouwd kunnen worden zonder alles zelf te moeten programmeren.

Enkele kenmerken van Drupal:

- Open source
- Geschreven in PHP
- Ondersteunt modules en thema's
- Geschikt voor kleine en grote websites
- Sterke gebruikers- en rollenbeheer

Drupal wordt gebruikt door bedrijven, overheden en onderwijsinstellingen wereldwijd.

---

## Opstarten van Drupal met Docker Compose

Voor Drupal werd gebruik gemaakt van Docker Compose.

Hierdoor kon zowel Drupal als MariaDB automatisch worden opgestart.

### Docker Compose bestand

```yaml
version: '3'

services:
  drupal:
    image: drupal:latest
    ports:
      - "8081:80"

  db:
    image: mariadb:latest
```

---

## Installatiestappen

### Stap 1 - Docker Compose bestand aanmaken



<img width="1280" height="430" alt="3" src="https://github.com/user-attachments/assets/b1b4ec8f-313a-4a31-92c2-e5dc665393a5" />

---

### Stap 2 - Containers starten

```bash
docker compose up -d
```

<img width="1482" height="392" alt="4" src="https://github.com/user-attachments/assets/973e6ff7-34cd-4b9b-92ea-e91f26996149" />

<img width="1472" height="232" alt="5" src="https://github.com/user-attachments/assets/956f4472-0b51-41b7-920b-f92b9285cf9c" />


---

### Stap 3 - Containers controleren

```bash
docker ps
```
<img width="1453" height="282" alt="6" src="https://github.com/user-attachments/assets/5fb7b593-5a8d-43a3-a021-7ab08a9dcf99" />



---

### Stap 4 - Drupal installatie starten

De Drupal installatie werd geopend via:

```text
http://localhost:8081
```


---

### Stap 5 - Taal kiezen
<img width="1361" height="618" alt="7" src="https://github.com/user-attachments/assets/6d3ff676-5157-4847-9c50-2fcad543c133" />


---

### Stap 6 - Installatieprofiel kiezen


---



### Stap 7 - Database configureren


Voor de database werden volgende instellingen gebruikt:

Database naam:

```text
drupal
```

Gebruikersnaam:

```text
drupal
```

Host:

```text
db
```

Poort:

```text
3306
```

<img width="633" height="802" alt="8" src="https://github.com/user-attachments/assets/8f8b61f4-d8f2-482d-8c10-d1ed45457d01" />


---

### Stap 8 - Site configureren

Tijdens de configuratie werden volgende gegevens ingevoerd:

- Sitenaam
- E-mailadres
- Administrator account
- Tijdzone
<img width="617" height="897" alt="9" src="https://github.com/user-attachments/assets/84bb9a6b-9446-42ed-8da6-fab2ced89934" />

---

### Stap 9 - Installatie voltooid

Na de installatie werd de Drupal homepage succesvol weergegeven.


<img width="965" height="907" alt="10" src="https://github.com/user-attachments/assets/6084b8cd-16b7-4bac-9851-822d121c7191" />

---

## Mijn CV-pagina

Voor deze opdracht werd een persoonlijke CV-pagina aangemaakt binnen Drupal.

De pagina bevat informatie over:

- Persoonlijke gegevens
- Opleiding
- Programmeervaardigheden
- Ervaring
- Projecten


---

## Besluit

Drupal werd succesvol opgezet met Docker Compose en gekoppeld aan een MariaDB database. Dankzij Docker konden alle onderdelen eenvoudig worden geïnstalleerd en beheerd.