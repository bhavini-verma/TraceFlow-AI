# TraceFlow AI: Microservices Platform (Spring Boot + Spring Cloud)

A microservices backend built with **Java, Spring Boot and Spring Cloud**. Independent services register with a **Eureka** discovery server and are reached through a single **Spring Cloud Gateway**. The project is being extended step by step toward a cloud-native, observable platform.

## Architecture

```
Client
  |
  v
API Gateway (:8080)  --- service discovery --->  Eureka Server (:8761)
  |                                                  ^
  |-- /api/users/**      -->  User Service (:8082) --+--> MySQL
  |-- /api/activities/** -->  Activity Service (:8081) -> MongoDB
                                  |
                                  +-- validates users via WebClient --> User Service
```

## Built so far

| Service | Port | What it does | Tech |
|---|---|---|---|
| **Eureka Server** | 8761 | Service registry and discovery | Spring Cloud Netflix Eureka |
| **API Gateway** | 8080 | Single entry point; routes requests to services using load-balanced (`lb://`) routes | Spring Cloud Gateway |
| **User Service** | 8082 | User management REST API with validation | Spring Boot, Spring Data JPA, MySQL |
| **Activity Service** | 8081 | Activity tracking REST API; checks the user exists by calling User Service with WebClient before saving | Spring Boot, Spring Data MongoDB, WebFlux WebClient |

**Concepts demonstrated:** service discovery, API gateway routing, client-side load balancing, inter-service communication, polyglot persistence (MySQL + MongoDB).

## Planned

- Authentication and authorization with Keycloak and JWT
- Asynchronous messaging between services with RabbitMQ
- Containerising every service with Docker and Docker Compose
- Distributed tracing with OpenTelemetry, metrics with Prometheus and Grafana
- React frontend dashboard
- AI-assisted monitoring and incident insights
- Kubernetes deployment and CI/CD with GitHub Actions

## Tech Stack

Java, Spring Boot, Spring Cloud (Eureka, Gateway), Spring Data JPA, Spring Data MongoDB, WebFlux WebClient, MySQL, MongoDB, Lombok, Maven

## Repository Structure

```
eureka/          Eureka discovery server
apigateway/      Spring Cloud Gateway
userservice/     User service (MySQL)
activityservice/ Activity service (MongoDB)
```

## Running locally

**Prerequisites:** JDK 17+, Maven, MySQL and MongoDB running locally.

1. Create a MySQL database and set its URL, username and password in `userservice/.../application.properties`.
2. Start the services in this order, each with `./mvnw spring-boot:run`:
   1. `eureka`
   2. `userservice`
   3. `activityservice`
   4. `apigateway`
3. Open the Eureka dashboard at `http://localhost:8761` to see the registered services.
4. Call the APIs through the gateway at `http://localhost:8080/api/users/...` and `http://localhost:8080/api/activities/...`.

---
**Author:** Bhavini Verma, B.Tech ECE, VIT Vellore
