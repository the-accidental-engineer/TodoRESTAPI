# ✅ Todo REST API

A secure, RESTful backend web service built with **Java 17** and **Spring Boot 3** for managing user todo tasks, featuring Spring Security, OAuth2/JWT authentication, and an in-memory H2 database.

## ✨ Features

* **RESTful CRUD Operations:** Create, read, update, and delete todo tasks per user.
* **Authentication & Security:** Secured with **Spring Security** and **OAuth2 Resource Server** (JWT token validation).
* **In-Memory Database & Seeding:** Uses **H2 Database** with Spring Data JPA and automatically preloads sample tasks on startup via `data.sql`.
* **Developer Productivity:** Includes **Spring Boot DevTools** for fast local restarts and live reloading.

## 🛠️ Tech Stack

* **Language:** Java 17
* **Framework:** Spring Boot 3.0 (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`)
* **Security:** Spring Security & OAuth2 Resource Server
* **Database:** H2 In-Memory Database
* **Build Tool:** Apache Maven (`pom.xml`)

## 📂 Project Structure

```text
src/
├── main/
│   ├── java/               # Controllers, JWT/Security config, entities, and JPA repositories
│   └── resources/
│       ├── application.properties  # Server, H2 console, and security configurations
│       └── data.sql                # Initial SQL seed data for todos
└── test/                   # Unit and integration tests
pom.xml                     # Maven dependencies and build configuration
```

## 🚀 Getting Started

1. **Prerequisites:**
   * Java 17 or higher installed
   * Maven (or use the included `./mvnw` wrapper)

2. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```

3. **Navigate to the project directory:**
   ```bash
   cd rest-api-todo
   ```

4. **Run the application:**
   ```bash
   ./mvnw spring-boot:run
   ```

5. **Access the API & H2 Console:**
   * **API Base URL:** `http://localhost:8080`
   * **H2 Database Console:** `http://localhost:8080/h2-console` *(if enabled in `application.properties`)*
