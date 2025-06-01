# Hier vind je essentiële Docker-commando's

In deze sectie behandelen we de nodige Docker-commando's die je nodig hebt om containers te beheren. Basiscommando's heb je nodig voor al je Docker-werk: van het starten en stoppen van containers tot het bouwen van eigen images. Door deze commando's goed te begrijpen, kan je snel al je applicaties in containers laten draaien.
***

### 1. docker run

* Start een container vanuit een image.
> docker run [opties] <image> [commando]

| Optie            | Omschrijving                     |
|------------------|----------------------------------|
| `-d`             | Detached mode (achtergrond)      |
| `-p <host>:<cont>` | Poortmapping                    |
| `--name <naam>`  | Geeft de container een naam       |

**Voorbeeld:**
> docker run -d -p 8080:80 --name webserver nginx

Dit start een Nginx-server op poort 8080.

![Schermafbeelding 2025-06-01 om 20 07 13](https://github.com/user-attachments/assets/0b4f58df-3faa-4af8-9c6a-f357fa78e476)

### 2. docker ps

* Toont lopende containers.
* Optie: **-a** dit toont ook gestopte containers.
> docker ps -a

![Schermafbeelding 2025-06-01 om 20 10 31](https://github.com/user-attachments/assets/b9336d7e-93cc-42f2-94b9-41b31ed4fcb1)

### 3. docker stop/ docker start

* Stopt of start een container.
> docker stop webserver
> docker start webserver

![Schermafbeelding 2025-06-01 om 20 16 41](https://github.com/user-attachments/assets/cb7af45d-87f9-48d1-a389-864544631777)
![Schermafbeelding 2025-06-01 om 20 17 44](https://github.com/user-attachments/assets/ed4e6a6a-ba33-4e9d-9043-3be616cfcc8a)
![Schermafbeelding 2025-06-01 om 20 18 41](https://github.com/user-attachments/assets/f444baeb-d34f-4c36-bac7-ce3a9ff19eef)

### 4. docker build 

* Bouwt een image vanuit een Dockerfile.
> docker build [opties] `<pad>`

> docker build -t mijn-image:latest .

### 5. docker pull/ docker push
* Haalt een image op van of stuurt een image naar een registry.

> docker pull ubuntu:latest

![Schermafbeelding 2025-06-01 om 20 34 35](https://github.com/user-attachments/assets/1f6af539-33fc-46c1-8e9c-f2fe8115c2a2)

> docker push mijngebruiker/mijn-image:latest


### 6. docker exec
* Voert een commando uit in een lopende container.
> docker exec [opties] `<container> <commando>`

* **-i** houdt je invoer open.
* **-t** geeft je een echte terminal.
* **-it** = interactieve sessie, perfect voor shells en REPL’s.

> docker exec -it webserver bash


![Schermafbeelding 2025-06-01 om 20 44 31](https://github.com/user-attachments/assets/17948eb6-f1ca-42bc-983b-edec50d5240e)

Opent dus een interactieve bash-shell in de container **webserver**.
