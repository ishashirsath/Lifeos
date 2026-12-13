# LifeOS

**Modular Task & Note Management Workspace with JWT Security and Containerized Deployment**

[![Java 17](https://img.shields.io/badge/Java-17-B07219?style=flat&logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot 3.2.5](https://img.shields.io/badge/Spring%20Boot-3.2.5-0F766E?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular 12.2](https://img.shields.io/badge/Angular-12.2-C3002F?style=flat&logo=angular&logoColor=white)](https://angular.io/)
[![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Deployment: Local](https://img.shields.io/badge/Deployment-Local-475569?style=flat)](#local-setup)

[Overview](#overview) · [Architecture](#architecture) · [Local Setup](#local-setup) · [Configuration](#configuration) · [API Reference](#api-reference) · [Project Structure](#project-structure)

---

## Overview

LifeOS is a personal productivity platform built with **Spring Boot 3.2.5 (Java 17)** and **Angular 12**. It provides authenticated task tracking and searchable note management backed by stateless JWT security, OpenAPI documentation via Springdoc, an automatic H2 in-memory fallback for zero-setup local runs, and PostgreSQL 16 support via Docker Compose.

### Key Features

- **JWT Authentication & Route Guards**: Registration and login (`/api/auth/**`) with client-side `authGuard` and `JwtInterceptor`.
- **Task Management**: Create, list, inspect, update (priority, status, due date, completion state), and delete tasks.
- **Searchable Notes**: Paginated note management with dedicated keyword search (`/api/notes/search?q=...`).
- **Dual Database Mode**: Uses H2 in-memory storage out of the box for manual local runs and switches to PostgreSQL 16 when launched with Docker Compose.
- **Interactive Swagger UI**: Built-in API documentation exposed via `springdoc-openapi-starter-webmvc-ui`.

---

## Architecture

```mermaid
flowchart LR
    SPA["Angular 12 Frontend (:4005)"] -->|HTTP + JWT Interceptor| API["Spring Boot 3.2.5 API (:8085)"]
    API --> AUTH["Spring Security + jjwt"]
    API --> DOCS["Springdoc OpenAPI / Swagger UI"]
    API -->|"Manual Dev Default"| H2[("H2 In-Memory DB")]
    API -->|"Docker Compose"| PG[("PostgreSQL 16 (5433:5432)")]
```

---

## Tech Stack

| Layer | Technology | Version / Notes |
| --- | --- | --- |
| Backend | Java & Spring Boot | Java 17, Spring Boot `3.2.5`, Spring Security, Spring Data JPA |
| API Docs & Auth | Springdoc OpenAPI & `jjwt` | `springdoc-openapi-starter-webmvc-ui 2.3.0`, `jjwt 0.11.5` |
| Databases | H2 & PostgreSQL | H2 in-memory fallback locally; `postgres:16-alpine` in Docker Compose |
| Frontend | Angular & TypeScript | Angular `~12.2.0`, TypeScript `~4.3.5`, Lucide Icons (`unpkg.com/lucide@latest`), Dark/Light CSS |
| Containers | Docker & Docker Compose | Multi-stage Maven/JRE 17 backend + Node 18 `serve` static frontend |

---

## Local Setup

### Option A: Docker Compose (Recommended)

```bash
git clone https://github.com/ishashirsath/Lifeos.git
cd Lifeos
docker compose up --build
```

- **Frontend:** `http://localhost:4005` (container port `4000` mapped to host `4005`)
- **Backend API:** `http://localhost:8085`
- **Swagger UI:** `http://localhost:8085/swagger-ui/index.html`
- **PostgreSQL:** `localhost:5433` (`lifeos_db` / `lifeos_user`)

### Option B: Manual Local Execution (H2 In-Memory Default)

1. **Start the backend** (runs on `http://localhost:8085` with in-memory H2 by default):
   ```bash
   cd backend
   ./mvnw spring-boot:run
   # Windows: .\mvnw.cmd spring-boot:run
   ```
   To connect to a local PostgreSQL instance instead of H2, set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_DRIVER=org.postgresql.Driver`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` before starting.

2. **Start the frontend** in a new terminal:
   ```bash
   cd frontend
   npm install
   npm start
   ```
   The Angular dev server binds to `http://localhost:4005` and connects to `http://localhost:8085` (`src/environments/environment.ts`).

---

## Configuration

| Variable | Default (`application.properties`) | Docker Compose Override |
| --- | --- | --- |
| `SERVER_PORT` | `8085` | `8085` |
| `SPRING_DATASOURCE_URL` | `jdbc:h2:mem:lifeosdb;DB_CLOSE_DELAY=-1;MODE=PostgreSQL` | `jdbc:postgresql://db:5432/lifeos_db` |
| `SPRING_DATASOURCE_DRIVER` | `org.h2.Driver` | `org.postgresql.Driver` |
| `SPRING_DATASOURCE_USERNAME` | `sa` | `lifeos_user` |
| `SPRING_DATASOURCE_PASSWORD` | _(empty)_ | `lifeos_password` |
| `JWT_SECRET` | Dev fallback string | Override with a strong secret in deployment |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:4005,http://localhost:4200,http://localhost:4000,http://localhost:8085` | `http://localhost:4005,http://localhost:4200,http://localhost:4000` |

---

## API Reference

| Group | Method & Path | Purpose |
| --- | --- | --- |
| Auth | `POST /api/auth/register` | Register a new user account |
| Auth | `POST /api/auth/login` | Authenticate credentials and receive JWT token |
| Notes | `GET /api/notes` | List paginated notes (`size=50` default) |
| Notes | `GET /api/notes/search?q=...` | Search notes by query string (`size=20` default) |
| Notes | `GET /api/notes/{id}`, `POST /api/notes`, `PUT /api/notes/{id}`, `DELETE /api/notes/{id}` | Full CRUD for user notes |
| Tasks | `GET /api/tasks`, `GET /api/tasks/{id}`, `POST /api/tasks`, `PUT /api/tasks/{id}`, `DELETE /api/tasks/{id}` | Full CRUD for user tasks |

---

## Project Structure

```text
Lifeos/
├── backend/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/lifeos/          # controller (Auth, Note, Task), dto, model, service
│       └── resources/
│           └── application.properties
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/app/
│       ├── core/                     # auth.guard.ts, jwt.interceptor.ts
│       └── features/                 # auth (login, register), notes (note-list, note-detail), tasks (task-list)
└── docker-compose.yml
```

---

Maintained by [Isha Shirsath](https://github.com/ishashirsath) · [Repository](https://github.com/ishashirsath/Lifeos)
