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




---

## Docker images en containers

## Docker images en containers

Een Docker image is een soort blauwdruk waarmee een container kan worden gemaakt. In een image staan bijvoorbeeld de applicatie ,  de benodigde bestanden en de configuratie die nodig zijn om de applicatie te kunnen uitvoeren.

Een container is een actieve instantie van een image. Het image zelf verandert  niet wanneer een container wordt gestart. Van hetzelfde image kunnen meerdere containers worden gemaakt.

In mijn demo is `docker-basics-demo` het Docker image. Wanneer ik dit image start, wordt er een container gemaakt waarin de Nginx-webserver en mijn HTML-pagina draaien.

---

## Basiscommando's

### Docker-versie controleren

```bash
docker --version