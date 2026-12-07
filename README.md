# CivicFlow — Complaint Management System

CivicFlow is a complaint management application with a Spring Boot backend and a browser-based HTML/CSS/JavaScript frontend.

## Repository layout

```text
.
├── backend/                 # Spring Boot application (Maven)
│   ├── src/main/java/       # Controllers, services, security, entities
│   ├── src/main/resources/
│   ├── src/test/
│   ├── pom.xml
│   ├── mvnw
│   └── Dockerfile
├── frontend/                # Static HTML, CSS and JavaScript client
│   ├── CSS/
│   ├── JavaScript/
│   └── *.html
├── assets/screenshots/       # README screenshots
├── .gitignore
└── README.md
```

## Technology

- Backend: Java, Spring Boot, Spring Security, JWT, Spring Data JPA
- Frontend: HTML, CSS, JavaScript, Bootstrap and Chart.js
- Database: MySQL

## Run the backend

From the repository root:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
cd backend
.mvnw.cmd spring-boot:run
```

Configure the database connection in `backend/src/main/resources/application.properties` before starting the application. Do not commit real database passwords or signing secrets.

## Frontend

Open `frontend/index.html` in a browser or serve the `frontend/` directory with a local static file server. Update the API base URL in the frontend scripts to match the backend address.

## Screenshots

Screenshots are stored in [assets/screenshots](./assets/screenshots).

## Project status

This repository contains the application source and setup scaffolding. Deployment URLs and production configuration should be added only after they are verified.
