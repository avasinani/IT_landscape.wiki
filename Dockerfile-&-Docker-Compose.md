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
