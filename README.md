# 🧑‍💻 Spring Boot Authentication Demo (Spring Boot 2.5.x)

A simple **user authentication** demo project built with  
**Spring Boot 2.5**, **Spring Security 5**, **Spring Data JPA**, and **MySQL**.  
It demonstrates **form-based login**, **user registration**, and **secured endpoints**.

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|-------------|
| Backend | Spring Boot 2.5.x |
| Security | Spring Security 5 |
| Database | MySQL 8 + JPA (Hibernate) |
| Build Tool | Maven |
| Language | Java 8+ |

---

## 📁 Project Structure

```
springboot-auth-demo/
 ├─ src/main/java/com/example/authdemo/
 │   ├─ config/                # Security configuration
 │   ├─ controller/            # REST endpoints
 │   ├─ model/                 # Entity classes
 │   ├─ repository/            # JPA repositories
 │   ├─ service/               # Custom UserDetailsService
 │   └─ SpringbootAuthDemoApplication.java
 ├─ src/main/resources/
 │   └─ application.properties # Database configuration
 ├─ pom.xml
 └─ README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Prerequisites
- **Java 8+** (recommended for Spring Boot 2.5)
- **Maven 3.6+**
- **MySQL 8+**

### 2️⃣ Create Database
```sql
CREATE DATABASE auth_demo;
```

### 3️⃣ Configure MySQL Connection
Edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/auth_demo?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect

server.port=8080
```

> 💡 If you see `Public Key Retrieval is not allowed`, make sure `allowPublicKeyRetrieval=true` is in your JDBC URL.

---

## 🏃‍♂️ Run the Application

Run via Maven:
```bash
mvn spring-boot:run
```

or directly run the main class:
```
SpringbootAuthDemoApplication.java
```

---

## 🌐 Endpoints

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/register` | Register a new user |
| `GET` | `/login` | Default Spring Security login form |
| `GET` | `/hello` | Secured endpoint (requires login) |

---

## 🧾 Example Request

### Register a new user
`POST http://localhost:8080/register`

**Body (JSON):**
```json
{
  "username": "john_doe",
  "password": "password123",
  "role": "USER"
}
```

**Response:**
```
✅ User registered successfully!
```

---

### Login
Visit:
```
http://localhost:8080/login
```
Enter your registered username and password.

---

### Access secured endpoint
```
GET http://localhost:8080/hello
```

If authenticated:
```
Hello! You are authenticated!
```

---

## 🔐 Security Overview
- Uses `BCryptPasswordEncoder` for password encryption.
- Uses `DaoAuthenticationProvider` with a custom `UserDetailsService`.
- `/register` is publicly accessible.
- All other routes require authentication.
- Default Spring Security login form included.

---

## 🧰 Notes
- The `users` table is auto-created via Hibernate.
- Designed for **Spring Boot 2.5** (Java 8+).
- Compatible with MySQL 8+.
- For production, consider:
  - Role-based restrictions (`@PreAuthorize`)
  - JWT authentication for APIs
  - Validation & error handling

---

## 🧑‍🏫 Author
**Sahil Kumar**

Simple and educational Spring Boot example for user authentication with form login.
