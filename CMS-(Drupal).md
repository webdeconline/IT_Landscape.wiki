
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

<img width="1905" height="761" alt="1" src="https://github.com/user-attachments/assets/86b0b190-dde6-45b6-adfd-6931eccc91e4" />


---

### Stap 2 - Containers starten

```bash
docker compose up -d
```

<img width="1451" height="157" alt="2" src="https://github.com/user-attachments/assets/92562b6d-b62f-4fc0-ab7f-1e7232a23d40" />


---

### Stap 3 - Containers controleren

```bash
docker ps
```

[SCREENSHOT 3]

---

### Stap 4 - Drupal installatie starten

De Drupal installatie werd geopend via:

```text
http://localhost:8081
```

[SCREENSHOT 4]

---

### Stap 5 - Taal kiezen

[SCREENSHOT 5]

---

### Stap 6 - Installatieprofiel kiezen

[SCREENSHOT 6]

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

[SCREENSHOT 7]

---

### Stap 8 - Site configureren

Tijdens de configuratie werden volgende gegevens ingevoerd:

- Sitenaam
- E-mailadres
- Administrator account
- Tijdzone

[SCREENSHOT 8]

---

### Stap 9 - Installatie voltooid

Na de installatie werd de Drupal homepage succesvol weergegeven.

[SCREENSHOT 9]

---

## Mijn CV-pagina

Voor deze opdracht werd een persoonlijke CV-pagina aangemaakt binnen Drupal.

De pagina bevat informatie over:

- Persoonlijke gegevens
- Opleiding
- Programmeervaardigheden
- Ervaring
- Projecten

[SCREENSHOT CV PAGINA]

---

## Besluit

Drupal werd succesvol opgezet met Docker Compose en gekoppeld aan een MariaDB database. Dankzij Docker konden alle onderdelen eenvoudig worden geïnstalleerd en beheerd.