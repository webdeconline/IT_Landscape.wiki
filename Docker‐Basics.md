# Docker-Basics

Docker is een platform waar applicaties in containers kunnen worden uitgevoerd. Een container bevat alles om een applicatie te laten draaien, zoals de code, libraries en config bestanden.

## Waarom Docker gebruiken?

- Eenvoudige installatie van software
- Werkt hetzelfde op elke computer
- Snelle deployment
- Minder configuratieproblemen
- Goede ondersteuning voor DevOps en CI/CD

Docker werd uitgebracht in 2013. Tegenwoordig wordt Docker wereldwijd gebruikt voor softwareontwikkeling, testing en deployment.

---

## Basis commando's

### Docker versie controleren

```bash
docker --version
```

### Actieve containers bekijken

```bash
docker ps
```

### Alle containers bekijken

```bash
docker ps -a
```

### Docker images bekijken

```bash
docker images
```

### Container stoppen

```bash
docker stop <containernaam>
```

### Container verwijderen

```bash
docker rm <containernaam>
```

---

## Installatie van Docker Desktop

Voor dit project werd Docker Desktop geïnstalleerd op Windows 11.

Installatiestappen, hieronder bevind zich de screenshots van de installatie.

### Keuze Docker versie

<img width="770" height="575" alt="1" src="https://github.com/user-attachments/assets/51994e8d-d885-4665-bb44-1bfbd1948594" />

---

### Docker Configuratie

<img width="508" height="367" alt="2" src="https://github.com/user-attachments/assets/7e48ccd4-238d-4e47-907c-3e0b5f59715a" />

---

### Finish installatie

<img width="1020" height="550" alt="3" src="https://github.com/user-attachments/assets/e2918b51-d600-4c16-bf8c-114ccd205935" />

---

## Voorbeeld van Docker gebruik

Na de installatie kan Docker gebruikt worden via de terminal.

### Beschikbare containers bekijken

```bash
docker ps
```

### Alle containers bekijken

```bash
docker ps -a
```

### Beschikbare images bekijken

```bash
docker images
```

### Container stoppen

```bash
docker stop nginx
```

### Container verwijderen

```bash
docker rm nginx
```

### Voorbeeld resultaat

Hieronder is een screenshot van Docker Desktop nadat de installatie succesvol werd afgerond.

<img width="1020" height="550" alt="3" src="https://github.com/user-attachments/assets/e2918b51-d600-4c16-bf8c-114ccd205935" />