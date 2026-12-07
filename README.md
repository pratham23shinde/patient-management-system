# Patient Management System

A microservices-based healthcare application where patients register, book appointments with physicians, and view their digital health records. Physicians manage their availability and record visits, tests and prescriptions.

Built as a 5-member team capstone during my Revature training for CitiusTech (Dec 2022 - Jun 2023), where I led the team.

## Architecture

```mermaid
flowchart LR
    UI[Angular 15 UI<br/>Material + Auth0] --> GW[API Gateway<br/>Spring Cloud Gateway<br/>Resilience4j fallbacks]
    GW --> AUTH[Authentication service]
    GW --> A0[Auth0 service]
    GW --> PI[Patient info service]
    GW --> PH[Physician availability service]
    GW --> AP[Appointment service]
    GW --> HR[Patient health record service]
    GW --> AL[Allergy service]
    AP --> SMTP[SMTP mail service]
    CONSUL[(Consul<br/>discovery and config)] -.-> GW
    AUTH --> DB1[(MySQL)]
    PI --> DB1
    PH --> DB1
    AP --> DB1
    HR --> DB1
    AL --> DB1
```

## Services

| Service | Port | Responsibility |
|---|---|---|
| `g3-gateway-service` | 9001 | Single entry point, discovery-based routing, CORS, circuit-breaker fallbacks |
| `g3-allergy-service` | 9002 | Allergy master list and lookup |
| `g3-appointment-service` | 9003 | Book, update, cancel and track appointment status |
| `g3-authentication-service` | 9004 | Patient registration, login, password change |
| `g3-patient-health-record-service` | 9005 | Health records, visits, tests and prescriptions |
| `g3-patient-info-service` | 9006 | Patient profile data |
| `g3-physician-availability-service` | 9007 | Physician schedules and availability by date |
| `g3-auth0-service` | 9010 | Auth0 user provisioning for role-based access |
| `G3-SMTP-mailService` | - | Email notifications |

Ports come from each service's `application.properties`.

## Tech stack

- **Backend:** Java 17, Spring Boot 3, Spring Data JPA, Spring Cloud Gateway, Resilience4j, Consul, springdoc OpenAPI (Swagger UI), Log4j2, Spring Boot Actuator and Micrometer/Prometheus
- **Frontend:** Angular 15, Angular Material, auth0-angular with a route guard
- **Database:** MySQL 8 (one database per service)
- **Security:** Auth0 role-based authentication and authorization
- **DevOps:** Docker (Dockerfile per service), Jenkins pipeline per service (Maven build, Docker image build and push), sample Kubernetes Deployment for the allergy service

## Project layout

```
Microservices/        Spring Boot services, one folder per service
capstone_pms/         Angular frontend
database/             MySQL schema and seed scripts
```

## Running locally

**Prerequisites:** JDK 17, Node.js and Angular CLI 15, MySQL 8, Consul (`consul agent -dev`).

1. **Create the databases** by running the scripts in `database/` against your local MySQL (`allergy_database`, `appointment_db`, `patient_info_db`, `physician_availability_db`).
2. **Set your DB credentials** in each service's `src/main/resources/application.properties` (`spring.datasource.username` and `spring.datasource.password`).
3. **Start the services**, one terminal each, starting with the gateway:
   ```bash
   cd Microservices/g3-gateway-service/g3-gateway-service && ./mvnw spring-boot:run
   cd Microservices/g3-authentication-service && ./mvnw spring-boot:run
   # repeat for the other services
   ```
4. **Start the UI:**
   ```bash
   cd capstone_pms && npm install && ng serve
   ```
   Open http://localhost:4200.

Each service exposes Swagger UI at `/swagger-ui.html` on its own port, for example http://localhost:9003/swagger-ui.html for the appointment service.

## What I worked on

<!-- Edit this section to describe YOUR modules specifically. Interviewers will ask. -->
- Led a 5-member team: sprint planning, code reviews, integration of the services
- Designed and built backend services with Spring Boot, Spring Data and JPA
- Built responsive UI screens with Angular Material
- Set up CI/CD with Jenkins and Docker, and deployed on AWS (RDS, S3, CloudFront, Load Balancer) and Kubernetes
- Reached 90% test coverage with JUnit, Mockito and Selenium

## Screenshots

<!-- Add 3-4 screenshots to docs/screenshots/ and link them here, for example:
![Appointment booking](docs/screenshots/booking.png) -->

## Planned improvements

- Move database credentials to environment variables
- Add a `docker-compose.yml` to start the full stack with one command
- Expand automated test coverage on the gateway and appointment services
