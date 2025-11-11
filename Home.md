Welcome to the Personal-Investment-Portfolio-Tracker wiki!

## Phase 1: Backend Architecture & Data Foundation (Spring Boot & PostgreSQL)

**Goal:** Establish the persistent data layer, implement core business logic, and secure the API before starting any frontend development.

### 1.1. Project Setup & Configuration

1. **Project Initialization:** Create the Spring Boot project.
2. **Dependencies:** Include: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-security`, `postgresql` Driver, `spring-boot-starter-validation`, and `springdoc-openapi-starter-webmvc-ui`.
3. **Configuration:** Configure the `application.yml` with PostgreSQL connection details and basic application properties.

### 1.2. Data Modeling & Database Setup

1. **PostgreSQL Setup:** Ensure the PostgreSQL instance is running.
2. **JPA Entities (Updated):** Define the JPA entities: **`User`**, `Account`, **`Transaction`**, **`Stock`**, `Dividend`, and `PricesHistory`.
    - **Crucial Ownership:** All major entities (`Transaction`, `Stock`, `Account`) must establish a **One-to-Many relationship back to the `User` entity** to enforce data segregation and ownership.
3. **Data Transfer Objects (DTOs):** Define dedicated DTOs for all API interactions (input and output) to ensure internal entities are never exposed.

### 1.3. Core Data Access: Repository Layer

1. **JPA Repositories:** Create interfaces extending `JpaRepository` for **all entities** (e.g., `UserRepository`, `TransactionRepository`, `StockRepository`).
2. **Custom Queries:** Add necessary custom finder methods, focusing on querying data **filtered by the authenticated User ID** (e.g., `findAllByUserId()`).

### 1.4. Business Logic: Service Layer

1. **Service Classes:** Implement service classes (`@Service`) for all business logic and data validation.
2. **Data Ownership Check:** Implement logic in the Service layer to **always verify** that the currently authenticated user owns the data they are trying to access, update, or delete.
3. **Transactional Boundaries:** Use `@Transactional` for operations requiring data consistency.
4. **CRUD Implementation:** Implement core business methods, calling the Repository layer.

### 1.5. API Exposure: Controller Layer

1. **REST Controllers:** Create classes annotated with `@RestController`.
2. **Endpoint Definition:** Define the necessary HTTP endpoints (`@GetMapping`, `@PostMapping`, etc.).
3. **DTO Mapping:** Map incoming DTOs to entities and outgoing entities back to DTOs.

### 1.6. Security Implementation

1. **JWT Setup:** Implement the JWT Token Provider, JWT Filter, and Authentication Service. The **`User` entity** will be the foundation for loading user details and creating the JWT.
2. **Spring Security Configuration:** Configure the `SecurityFilterChain` to secure all relevant endpoints (`/api/transactions/**`, `/api/stocks/**`) and allow public access to authentication endpoints (`/api/auth/login`).

### 1.7. API Documentation

1. **Swagger/OpenAPI:** Ensure API documentation is generated and accessible (e.g., `http://localhost:8080/swagger-ui.html`).