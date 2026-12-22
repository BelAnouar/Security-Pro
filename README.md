# Security-Pro — Spring Boot Backend

A Java 21 and Spring Boot backend project organized around web APIs and persistence. The repository includes Docker and Jenkins configuration for containerization and CI/CD experimentation.

## Technology Stack

- Java 21
- Spring Boot 3.4.0
- Spring Web and Spring Data JPA
- Oracle JDBC driver
- H2 database dependency
- Lombok
- Maven
- Docker / Docker Compose
- Jenkins pipeline

## Repository Contents

- `src/` — application source code
- `pom.xml` — Maven build and dependencies
- `Dockerfile` — container build definition
- `docker-compose.yml` — local container orchestration
- `Jenkinsfile` — pipeline definition
- `init.sql` — database initialization script

## Build

Prerequisites: JDK 21 and Maven (or use the Maven wrapper).

```bash
./mvnw clean verify
```

Run the application from your IDE or with the configured Spring Boot Maven plugin:

```bash
./mvnw spring-boot:run
```

## Docker

Review the Docker Compose configuration and provide local environment variables before starting containers:

```bash
docker compose up --build
```

## Security Notes

- Never commit real passwords, API keys, tokens, or production connection strings.
- Configure secrets through environment variables or a secret manager.
- Review repository history if credentials were ever committed; removing a file from the latest commit does not invalidate an exposed credential.
- Rotate any credential that may have been published.

## Project Status

This README documents the technologies and infrastructure files currently present in the repository. Verify implemented endpoints and deployment behavior directly in the source before treating this project as production-ready.

## Author

**Anouar Belhassan** · [GitHub](https://github.com/BelAnouar) · [LinkedIn](https://www.linkedin.com/in/anouar-belhassan)
