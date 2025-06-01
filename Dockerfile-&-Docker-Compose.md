# Dockerfile & Docker Compose

Op deze pagina combineren we de documentatie van zowel **Dockerfile** als **Docker Compose**, omdat ze vaak samen gebruikt worden bij het bouwen en uitvoeren van containergebaseerde applicaties.

* **Dockerfile**: Hiermee definieer je stap voor stap hoe een Docker-image moet worden gebouwd, inclusief opstartcommando's, basisimage en dependencies.

* **Docker Compose**: Hiermee maak en beheer je multi-containeromgevingen door meerdere services(bv. webserver, database, cache) in één **docker-compose.yml**-bestand te beschrijven.

### Dockerfile

* Een **Dockerfile** is een tekstbestand met instructies om een Docker-image te bouwen.

![Schermafbeelding 2025-06-01 om 20 59 15](https://github.com/user-attachments/assets/ac6c0d02-70b4-4837-a650-6a046491ca4c)

**Hier wat uitleg per regel:**

1. **FROM**: basisimage
2. **WORKDIR**: werkdirectory in de container
3. **COPY**: bestanden kopiëren
4. **ENV**: stelt omgevings­variabelen in die tijdens de build én in de draaiende container beschikbaar zijn
5. **RUN**: voert commando uit tijdens build
6. **EXPOSE**: opent de poort
7. **CMD**: standaardcommando bij containerstart


# Docker Compose

* **Docker Compose** is een tool om multi-container Docker-applicaties te definiëren en te beheren via een **docker-compose.yml**-bestand.

![Schermafbeelding 2025-06-01 om 21 54 50](https://github.com/user-attachments/assets/b8f7b0d0-ae45-403c-9acd-f1436609f9db)

**Hier wat uitleg per regel:**

1. services: definieert containers
2. image/build: gebruikt images of bouwt er lokaal aan
3. environment: omgevingsvariabelen
4. ports: poortmapping
5. depends_on: afhankelijkheden tussen services zoals databases

Om een Docker Compose te starten of stoppen gebruik je de volgende commando's:
> docker-compose up -d

![Schermafbeelding 2025-06-01 om 22 01 34](https://github.com/user-attachments/assets/5da4efa3-ba8d-42f4-86a6-2b7cb00a5f00)

> docker-compose down

![Schermafbeelding 2025-06-01 om 22 02 43](https://github.com/user-attachments/assets/6018f6f4-caf1-496a-9006-de13f755454f)