# FoodConnect – Food Waste Redistribution Platform

FoodLoop is a web-based platform that connects food providers (restaurants, hotels, college canteens, wedding halls, and event organizers) with verified community partners (shelters, community kitchens, charities, and food banks) to reduce food waste and redistribute surplus food efficiently.

---

## User Roles

1. **Food Provider:** Registers surplus food listings, manages donations, and tracks collection status.
2. **Community Partner:** Discovers available nearby food listings, accepts requests, and updates pickup/delivery progress.
3. **Admin:** Verifies community partner accounts, manages users, monitors food listings, handles reported issues, and views platform analytics.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
- **Backend:** Java 17, Spring Boot, Spring MVC, Spring Data JPA, Hibernate, Spring Security
- **Database:** MySQL 8
- **Build & Testing Tools:** Maven, Postman, Git & GitHub

---

## Architecture

FoodLoop follows a layered client–server architecture:

1. **Presentation Layer (Frontend):** HTML/CSS/Bootstrap/JavaScript pages communicating with the backend via REST APIs (`fetch` + JSON).
2. **Controller Layer (`@RestController`):** Handles incoming HTTP requests, validates inputs, and returns JSON responses.
3. **Service Layer (`@Service`):** Implements business rules (donation workflows, location matching, QR verification, notifications).
4. **Repository Layer (`@Repository` / Spring Data JPA):** Interfaces extending `JpaRepository` for database access via Hibernate.
5. **Entity & DTO Layers:** JPA `@Entity` models mapped to MySQL tables, paired with DTOs for clean API contracts.
6. **Database Layer (MySQL):** Normalized relational schema (`foodloop_db`).

### Planned Core Database Entities

- `Users` — Account credentials, roles (`PROVIDER`, `PARTNER`, `ADMIN`), and status
- `Providers` — Food provider organization/profile and location details
- `Partners` — Community partner registration, verification status, and service location
- `FoodDonations` — Surplus food listings, quantities, preparation time, deadlines, and status
- `DonationRequests` — Community partner acceptance/claim records linked to food listings
- `PickupDetails` — Community partner pickup assignment, schedule, and QR verification records
- `Notifications` — In-app status and availability alerts

---

## Development Roadmap

- [x] **Phase 1:** Project Setup, Layered Architecture, MySQL Connectivity & Health Check
- [ ] **Phase 2:** User Registration & Role-Based Authentication (Spring Security + BCrypt)
- [ ] **Phase 3:** Food Donation Management (Food Provider CRUD & Listings)
- [ ] **Phase 4:** Community Partner Management & Donation Acceptance
- [ ] **Phase 5:** Donation & Pickup Status Tracking
- [ ] **Phase 6:** Location-Based Matching
- [ ] **Phase 7:** QR-Based Pickup Verification
- [ ] **Phase 8:** In-App & Email Notifications
- [ ] **Phase 9:** Admin Dashboard & Analytics
- [ ] **Phase 10:** End-to-End Testing & Deployment

---

## Getting Started (Phase 1 Setup)

### Prerequisites

- Java Development Kit (JDK) 17 or higher
- MySQL Server 8.x
- Maven (or use the included Maven Wrapper `./mvnw`)
- IntelliJ IDEA or Eclipse (optional)
- Postman (for API testing)

### 1. Create the MySQL Database

Open MySQL Workbench or the MySQL CLI and run:

```sql
CREATE DATABASE foodloop_db;
```

### 2. Configure Database Credentials

In `src/main/resources/application.properties`, set your MySQL password or export the `MYSQL_PASSWORD` environment variable:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/foodloop_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=${MYSQL_PASSWORD:YOUR_MYSQL_PASSWORD}
```

### 3. Run the Application

```bash
./mvnw spring-boot:run
```

*(On Windows Command Prompt, run `mvnw.cmd spring-boot:run`.)*

### 4. Verify Setup

- **Browser:** Open `http://localhost:8080/` and click **Test Backend & MySQL Connection**.
- **API / Postman:** Send a `GET` request to `http://localhost:8080/api/health`.

Expected JSON response (`200 OK`):

```json
{
  "application": "FoodLoop",
  "timestamp": "2026-12-08T08:30:00",
  "status": "UP",
  "database": "CONNECTED",
  "dbCheckResult": 1
}
```
