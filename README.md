# Stock Info API

A Spring Boot REST API starter template for stock information services.

## Requirements

- Java 21
- Maven 3.6+

## Build & Run

```bash
# Build the project
mvn clean package

# Run the application
mvn spring-boot:run
```

The API will start on `http://localhost:8080`

## API Endpoints

### Health Check
```
GET /api/health
```

Returns the health status of the service.

### Service Info
```
GET /api/info
```

Returns basic information about the service.

## Project Structure

```
stock-info/
├── src/
│   ├── main/
│   │   ├── java/com/stockinfo/
│   │   │   ├── Application.java
│   │   │   └── controller/
│   │   │       └── HealthController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/stockinfo/
├── pom.xml
└── README.md
```

## Development

This is a starter template. Add your controllers, services, and repositories as needed.

## Technology Stack

- Spring Boot 3.2.5
- Java 21
- Maven
