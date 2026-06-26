# Borrow CRUD Spring Boot

A RESTful CRUD API for managing borrow requests, built with Spring Boot 3.3.5 and Java 17. The application uses an in-memory H2 database and follows a standard layered architecture (Controller → Service → Repository).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.3.5 |
| Web | Spring Web (REST) |
| Persistence | Spring Data JPA + Hibernate |
| Database | H2 (in-memory) |
| Validation | Spring Boot Starter Validation (Jakarta) |
| Testing | Spring Boot Test + MockMvc |
| Build | Maven |

---

## Project Structure

```
src/
└── main/
│   ├── java/com/example/borrow/
│   │   ├── Application.java                        # Entry point
│   │   ├── controller/
│   │   │   └── BorrowRequestController.java        # REST endpoints
│   │   ├── dto/
│   │   │   └── BorrowRequestDto.java               # Data Transfer Object
│   │   ├── entity/
│   │   │   └── BorrowRequest.java                  # JPA entity
│   │   ├── exception/
│   │   │   ├── GlobalExceptionHandler.java         # @ControllerAdvice
│   │   │   └── NotFoundException.java              # Custom 404 exception
│   │   ├── repository/
│   │   │   └── BorrowRequestRepository.java        # JpaRepository
│   │   └── service/
│   │       ├── BorrowRequestService.java           # Service interface
│   │       └── impl/
│   │           └── BorrowRequestServiceImpl.java   # Service implementation
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/example/borrow/
        └── BorrowRequestControllerIntegrationTest.java
```

---

## Data Model

### BorrowRequest Entity (table: `borrow_requests`)

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | `Long` | Primary Key, auto-generated | Unique identifier |
| `borrowerName` | `String` | NOT NULL | Name of the borrower |
| `itemId` | `Long` | NOT NULL | ID of the item being borrowed |
| `startDate` | `LocalDate` | nullable | Borrow start date |
| `endDate` | `LocalDate` | nullable | Borrow end date |
| `justification` | `String` | nullable | Reason for borrowing |
| `bookId` | `String` | nullable | Optional book reference |
| `status` | `String` | NOT NULL | `PENDING`, `APPROVED`, or `REJECTED` |

### BorrowRequestDto (Request/Response body)

Same fields as the entity with the following validation rules:

| Field | Validation |
|---|---|
| `borrowerName` | `@NotBlank` — required, cannot be blank |
| `itemId` | `@NotNull` — required |
| `status` | `@NotBlank` — required, cannot be blank |

---

## API Endpoints

Base URL: `/borrow-requests`

### Create a Borrow Request
```
POST /borrow-requests
```
**Request body:**
```json
{
  "borrowerName": "Alice",
  "itemId": 101,
  "startDate": "2025-01-01",
  "endDate": "2025-01-08",
  "justification": "Study purposes",
  "bookId": "BK-999",
  "status": "PENDING"
}
```
**Responses:**
- `201 Created` — returns the created borrow request with generated `id`
- `400 Bad Request` — validation failure (missing required fields)
- `404 Not Found` — if `id` is supplied and is non-null/negative

---

### Get a Borrow Request by ID
```
GET /borrow-requests/{id}
```
**Responses:**
- `200 OK` — returns the borrow request
- `404 Not Found` — if no record exists for the given `id`

---

### Get All Borrow Requests
```
GET /borrow-requests
```
**Response:**
- `200 OK` — returns a list of all borrow requests

---

### Update a Borrow Request
```
PUT /borrow-requests/{id}
```
**Request body:** same structure as create (id in path takes priority).

**Responses:**
- `200 OK` — returns the updated borrow request
- `400 Bad Request` — validation failure
- `404 Not Found` — if no record exists for the given `id`

---

### Delete a Borrow Request
```
DELETE /borrow-requests/{id}
```
**Responses:**
- `204 No Content` — successfully deleted
- `404 Not Found` — if no record exists for the given `id`

---

## Error Handling

All errors are returned as JSON via `GlobalExceptionHandler` (`@ControllerAdvice`):

**404 Not Found:**
```json
{
  "error": "BorrowRequest id=99 not found"
}
```

**400 Bad Request (validation):**
```json
{
  "borrowerName": "borrowerName is required",
  "status": "status is required"
}
```

---

## Configuration

**`src/main/resources/application.properties`**

```properties
spring.datasource.url=jdbc:h2:mem:borrowdb;DB_CLOSE_DELAY=-1;MODE=LEGACY
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

The H2 console is accessible at [http://localhost:8080/h2-console](http://localhost:8080/h2-console) while the app is running. Use JDBC URL `jdbc:h2:mem:borrowdb` with username `sa` and no password.

---

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.6+

### Run the Application

```bash
# Clone the repository
git clone https://github.com/your-username/Borrow_SpringBoot.git
cd Borrow_SpringBoot

# Build and run
mvn spring-boot:run
```

The server starts on `http://localhost:8080` by default.

### Build a JAR

```bash
mvn clean package
java -jar target/borrow-crud-springboot-1.0.0.jar
```

---

## Running Tests

```bash
mvn test
```

The integration test suite (`BorrowRequestControllerIntegrationTest`) uses `@SpringBootTest` with `MockMvc` and covers:

| Test | Scenario |
|---|---|
| `createBorrowRequest_returns201AndBody` | Create — happy path |
| `getBorrowRequest_returns200` | Get by ID — happy path |
| `getBorrowRequest_notFound_returns404` | Get by ID — not found |
| `updateBorrowRequest_returns200` | Update — happy path |
| `updateBorrowRequest_notFound_returns404` | Update — not found |
| `deleteBorrowRequest_returns204` | Delete — happy path |
| `deleteBorrowRequest_notFound_returns404` | Delete — not found |
| `getAll_returnsList` | List all |
| `validation_onCreate_missingBorrowerName_returns400` | Validation — missing field |
| `dtoConversion_methods_workAsExpected` | DTO ↔ entity conversion |

---

## Architecture Notes

- **Controller** — validates input with `@Valid` and delegates to the service layer. Returns appropriate HTTP status codes.
- **Service interface + implementation** — `BorrowRequestService` defines 5 CRUD methods and 2 helper conversion methods (`entityToDto`, `dtoToEntity`). The implementation is annotated with `@Transactional`; read-only operations use `@Transactional(readOnly = true)`.
- **Repository** — extends `JpaRepository<BorrowRequest, Long>` with no custom queries needed for this API.
- **Exception handling** — `NotFoundException` (HTTP 404) is thrown from the service layer and handled globally by `GlobalExceptionHandler`. Validation errors from `@Valid` are also caught and returned as a structured map.

---

## Future Scope

### Database
- **Replace H2 with a persistent database** — swap the in-memory H2 datasource for PostgreSQL or MySQL for production-grade data persistence across restarts.
- **Database migrations** — introduce Flyway or Liquibase to manage schema evolution with versioned migration scripts instead of relying on `ddl-auto=update`.

### API & Business Logic
- **Status transition validation** — enforce allowed state transitions (e.g. `PENDING → APPROVED`, `PENDING → REJECTED`) in the service layer rather than accepting any arbitrary string.
- **Pagination and filtering** — add `GET /borrow-requests?page=0&size=10&status=PENDING` support using Spring Data's `Pageable` and query-by-example or JPA Specifications.
- **Search by borrower or item** — expose `GET /borrow-requests?borrowerName=Alice&itemId=101` for common lookup patterns without loading all records.
- **Partial updates** — add a `PATCH /borrow-requests/{id}` endpoint so callers can update individual fields (e.g. only `status`) without sending the full body.
- **Date overlap validation** — reject new borrow requests where `startDate`/`endDate` overlaps with an existing active request for the same `itemId`.

### Security
- **Authentication & authorisation** — integrate Spring Security with JWT or OAuth2 so that only authenticated users can create/update requests, and only admins can approve or reject them.
- **Role-based access control** — define `ROLE_BORROWER` (create, view own requests) and `ROLE_ADMIN` (approve, reject, view all) roles.

### Observability & Quality
- **API documentation** — add SpringDoc OpenAPI (Swagger UI) so the REST contract is self-documenting and testable via browser at `/swagger-ui.html`.
- **Logging** — introduce structured logging with SLF4J/Logback and correlate requests with a trace ID for easier debugging.
- **Unit tests** — complement the existing integration tests with focused unit tests for `BorrowRequestServiceImpl` using Mockito to mock the repository.
- **Code quality** — add Checkstyle, SpotBugs, or SonarQube integration to the Maven build for static analysis.

### Infrastructure
- **Dockerisation** — provide a `Dockerfile` and `docker-compose.yml` to run the application and a PostgreSQL instance together in containers.
- **CI/CD pipeline** — set up a GitHub Actions workflow to build, test, and optionally publish a Docker image on every push.
- **Actuator & health checks** — enable `spring-boot-actuator` to expose `/actuator/health` and `/actuator/metrics` endpoints for container orchestration readiness probes.
