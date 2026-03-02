# Sample Java Docker App

Minimal Java HTTP server with Docker support.

## Prerequisites

- Java 21+
- Maven 3.9+
- Docker

## Run locally

```bash
mvn clean package
java -jar target/sample-java-docker-app-1.0.0.jar
```

Then open:

- `http://localhost:8080/`
- `http://localhost:8080/health`

## Build and run with Docker

```bash
docker build -t sample-java-docker-app .
docker run --rm -p 8080:8080 sample-java-docker-app
```
