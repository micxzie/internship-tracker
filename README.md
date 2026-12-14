# Internship Tracker

A web app for tracking internship applications: companies, roles, status and deadlines, all in one place. Work in progress.

## Tech stack
- Java 21, Spring Boot (Web, Data JPA, Validation)
- PostgreSQL
- Maven, Lombok

## Getting started

### Prerequisites
- JDK 21 or newer
- PostgreSQL running on `localhost:5432`

### Setup
1. Create the database:
   ```sql
   CREATE DATABASE tracker;
   ```
2. Set your database password as an environment variable:
   ```
   DB_PASSWORD=your_postgres_password
   ```
3. Run the app:
   ```
   ./mvnw spring-boot:run
   ```
4. Check that it's up: `GET http://localhost:8080/api/health` returns `OK`.

## Roadmap
- [x] Project setup and health endpoint
- [ ] Application CRUD endpoints
- [ ] React frontend
- [ ] Docker and CI
- [ ] AI assistant service (Python)