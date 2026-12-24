# QueueLess

QueueLess is a smart appointment and queue management application. Customers can reserve an appointment, receive a daily queue token, and follow queue progress. Staff and administrators have protected tools to operate services and queues.

## Features

- Customer registration and sign-in using BCrypt password hashes and JWT bearer tokens.
- Role-protected ADMIN, STAFF, and CUSTOMER APIs.
- Service browsing and administrator service management.
- Appointment slots generated from configurable business hours and service duration.
- Transactional booking with database constraints that prevent overlapping active reservations.
- Daily service-specific tokens such as `S2-014`.
- Queue operations with guarded transitions: WAITING, CALLED, SERVING, COMPLETED, SKIPPED, and CANCELLED.
- Estimated queue position and wait time based on active tokens and average service duration. Estimates are not guarantees.
- STOMP/WebSocket queue broadcasts and per-user notifications, published after database commits.
- Admin and staff dashboards, staff/service assignment management, and daily reports.
- Responsive Thymeleaf, Bootstrap, and JavaScript screens for customers, staff, and administrators.
- Flyway-managed MySQL schema and example services.

## Technology

| Area | Technology |
| --- | --- |
| Runtime | Java 17+ |
| Backend | Spring Boot 3.5.6, Spring Web, Spring Data JPA, Spring Security, Bean Validation |
| Database | MySQL 8, Hibernate, Flyway |
| Authentication | BCrypt, JWT (JJWT) |
| Real-time | WebSocket, STOMP, SockJS |
| UI | Thymeleaf, Bootstrap 5, JavaScript, Chart.js |
| Tests | JUnit 5, Mockito, Spring Boot Test, H2 test database |
| Build | Maven Wrapper 3.10.2 |

## Architecture

The application is a single Spring Boot service organized into layers:

```text
src/main/java/com/queueless/
├── config/       Spring, booking, security, and WebSocket configuration
├── controller/   REST API and page controllers
├── dto/          Validated requests and API response objects
├── entity/       JPA entities and shared timestamp fields
├── enums/        Appointment, queue, role-related notification states
├── event/        Transactional queue and notification events
├── exception/    Domain errors and JSON API error handling
├── mapper/       Entity-to-response mapping
├── messaging/    After-commit WebSocket listeners
├── repository/   Spring Data JPA repositories
├── security/     JWT filters, user details, and STOMP authentication
└── service/      Transactional business logic
```

### Database relationships

```mermaid
erDiagram
    USERS }o--o{ ROLES : has
    USERS ||--o| CUSTOMERS : profile
    USERS ||--o| STAFF : profile
    STAFF }o--o{ SERVICE_OFFERINGS : assigned_to
    CUSTOMERS ||--o{ APPOINTMENTS : books
    SERVICE_OFFERINGS ||--o{ APPOINTMENTS : provides
    STAFF o|--o{ APPOINTMENTS : serves
    APPOINTMENTS ||--o| QUEUE_TOKENS : creates
    SERVICE_OFFERINGS ||--o{ QUEUE_TOKENS : orders
    USERS ||--o{ NOTIFICATIONS : receives
    APPOINTMENTS o|--o{ NOTIFICATIONS : relates_to
```

Flyway creates the tables, indexes, foreign keys, uniqueness rules, and initial role/service rows from `src/main/resources/db/migration/V1__create_initial_schema.sql`. Hibernate validates the mapped schema at startup; it does not silently alter the production schema.

## Prerequisites

1. Java 17 or newer. The Maven build targets Java 17.
2. MySQL 8 running locally.
3. Internet access the first time you use the Maven Wrapper (to download Maven and dependencies).
4. No separate Maven installation is needed; use `mvnw.cmd` on Windows.

## Zero-config demo mode

To run immediately without MySQL or a local JWT secret, use the bundled H2 demo profile:

```powershell
.\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=h2
```

The demo stores data in `data/queueless` and seeds roles and the three example services. This profile is for local demonstration only; use the MySQL setup below for the production database.

Open [http://localhost:8081](http://localhost:8081). The demo uses port 8081 so it can run beside another process on port 8080.

## Local setup

### 1. Create a database user

In MySQL Workbench, create a local schema and a dedicated application user. Choose your own password; do not commit it:

```sql
CREATE DATABASE queueless CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'queueless_app'@'localhost' IDENTIFIED BY '<choose-a-local-password>';
GRANT ALL PRIVILEGES ON queueless.* TO 'queueless_app'@'localhost';
```

The application uses Flyway on startup to apply the initial schema and insert three example services and the ADMIN, STAFF, and CUSTOMER roles.

### 2. Configure environment variables

`application.properties` reads configuration from environment variables. `.env.example` is a reference file; Spring Boot does not load a `.env` file automatically.

In PowerShell, set the database values for the current terminal:

```powershell
$env:DB_URL = 'jdbc:mysql://127.0.0.1:3306/queueless?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC'
$env:DB_USERNAME = 'queueless_app'
$env:DB_PASSWORD = '<the-password-you-chose>'
```

Generate a signing secret locally and set it in the same terminal. The value is not part of the repository:

```powershell
$secretBytes = New-Object byte[] 32
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($secretBytes)
$env:JWT_SECRET = [Convert]::ToBase64String($secretBytes)
$rng.Dispose()
```

`JWT_SECRET` must be Base64 that decodes to at least 32 random bytes. The application intentionally fails at startup if it is missing or too weak. Never paste the value into source control or chat.

Optional configuration:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERVER_PORT` | `8080` | HTTP port |
| `JWT_EXPIRATION_MS` | `3600000` | Token lifetime in milliseconds |
| `BOOKING_OPENING_TIME` | `09:00` | First daily appointment slot |
| `BOOKING_CLOSING_TIME` | `17:00` | End of daily business hours |
| `BOOKING_DAYS_AHEAD` | `30` | Maximum advance-booking window |
| `WEBSOCKET_ALLOWED_ORIGINS` | `http://localhost:8080,http://127.0.0.1:8080` | Allowed browser origins for the STOMP endpoint |

### 3. Build, test, and run

From the project root:

```powershell
.\mvnw.cmd clean test
.\mvnw.cmd spring-boot:run
```

Open [http://localhost:8080](http://localhost:8080). The customer landing page and service list are public. Registration creates a CUSTOMER account; the application does not create an administrator with a hard-coded password.

### 4. Bootstrap the first administrator

Register the account that should administer the local instance, then promote that account using MySQL Workbench. Replace the email with the registered account:

```sql
INSERT INTO user_roles (user_id, role_id)
SELECT u.id, r.id
FROM users u
JOIN roles r ON r.name = 'ADMIN'
WHERE u.email = '<administrator-email>';
```

The account can retain CUSTOMER as well as ADMIN. Sign out and sign back in to receive a token with the updated role. Use the Admin page to create staff accounts and assign services.

## API overview

All protected requests use `Authorization: Bearer <accessToken>`. Login and registration return an access token; the browser UI keeps it in session storage.

### Authentication

```http
POST /api/auth/register
Content-Type: application/json

{
  "fullName": "Taylor Example",
  "email": "taylor@example.com",
  "password": "choose-a-strong-password",
  "phoneNumber": "555-0101"
}
```

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "taylor@example.com",
  "password": "choose-a-strong-password"
}
```

### Main endpoints

| Method | Path | Access |
| --- | --- | --- |
| GET | `/api/services` | Public |
| POST, PUT, DELETE | `/api/services`, `/api/services/{id}` | ADMIN |
| GET | `/api/appointments/availability?serviceId=1&date=YYYY-MM-DD` | Public |
| POST | `/api/appointments` | CUSTOMER |
| GET | `/api/appointments/my` | CUSTOMER |
| GET | `/api/appointments/{id}` | ADMIN or owner |
| PUT | `/api/appointments/{id}/cancel` | ADMIN or owner |
| GET | `/api/queue/{serviceId}?date=YYYY-MM-DD` | Authenticated |
| GET | `/api/queue/token/{tokenNumber}?date=YYYY-MM-DD` | Authenticated |
| POST | `/api/queue/next/{serviceId}` | ADMIN or assigned STAFF |
| PUT | `/api/queue/{tokenId}/start` | ADMIN or assigned STAFF |
| PUT | `/api/queue/{tokenId}/complete` | ADMIN or assigned STAFF |
| PUT | `/api/queue/{tokenId}/skip` | ADMIN or assigned STAFF |
| PUT | `/api/queue/{tokenId}/recall` | ADMIN or assigned STAFF |
| GET | `/api/admin/dashboard` | ADMIN |
| GET | `/api/staff/dashboard` | STAFF |
| GET | `/api/admin/reports/daily?from=YYYY-MM-DD&to=YYYY-MM-DD` | ADMIN (31-day maximum) |
| GET | `/api/admin/staff` | ADMIN |
| POST | `/api/admin/staff` | ADMIN |
| PUT, DELETE | `/api/admin/staff/{id}/services`, `/api/admin/staff/{id}` | ADMIN |
| GET | `/api/notifications/my` | Authenticated |
| PUT | `/api/notifications/{id}/read` | Owner |

### Queue WebSocket

Connect to `/ws` using STOMP and send the JWT in the `Authorization` CONNECT header. Subscribe to `/topic/queue/{serviceId}` for queue updates or `/user/queue/notifications` for the signed-in user's notifications. Queue and notification events are emitted after the related database transaction commits.

## Postman

Import [`postman/QueueLess.postman_collection.json`](postman/QueueLess.postman_collection.json). Set `baseUrl`, `customerEmail`, and `customerPassword` in the collection variables, then run Register or Login; the collection saves the returned token to the `token` variable for protected requests. Update IDs and dates as needed when testing with your local data.

## Tests

```powershell
.\mvnw.cmd test
```

The suite includes service-level unit tests, JWT signature checks, a Spring application-context test, public/protected endpoint checks, and a role-based access check using an isolated H2 database. H2 is test-only; local development and deployment use MySQL.

## Screenshots

Add screenshots after running the application:

- Landing page
- Customer appointment and live-token view
- Staff queue controls
- Administrator dashboard and reports
