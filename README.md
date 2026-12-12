# Student Management System

A Spring Boot backend project I built from scratch. I started with basic CRUD, then added authentication and security as I learned more, and finally deployed it online. Still improving it.

## Live Demo
Swagger UI: https://student-management-system-80uv.onrender.com/swagger-ui/index.html



### How to test
1. Open the Swagger link and call `POST /auth/login` with the demo login.
2. Copy the token from the response.
3. Click **Authorize**, paste the token, and click **Authorize**.
4. Now test the student APIs.

Note: the app runs on a free plan, so the first load can take about 1 minute.

## The Journey
I started with basic student CRUD operations using Spring Boot and MySQL. Once that was working, I added Spring Security with JWT authentication and role-based access control. Later I added Swagger, packaged the app with Docker, and deployed it on Render with a PostgreSQL database on Aiven. Small steps, but each one taught me something new.

## What It Does
- Store and manage student records in a database
- Login system: you get a JWT token after logging in
- Two roles: Admin (full access) and User (view only)
- All passwords are BCrypt hashed, never stored as plain text
- Clean layered code: Controller handles requests, Service has logic, Repository talks to the database
- API documentation and testing with Swagger UI

## Tech Stack
- Java 21
- Spring Boot 4
- Spring Security + JWT
- Spring Data JPA + Hibernate
- MySQL (local) and PostgreSQL (cloud)
- Maven
- Swagger (springdoc OpenAPI)
- Docker
- Render (app hosting) and Aiven (database)

## Project Structure
```
src/main/java/com/example/student/
├── config/       -> SecurityConfig
├── controller/   -> AuthController, StudentController
├── dto/          -> AuthRequest, AuthResponse
├── entity/       -> Student, User
├── repository/   -> StudentRepository, UserRepository
├── security/     -> JwtAuthFilter, JwtService
└── service/      -> StudentService, StudentServiceImpl
```

## API Reference

### Public routes (no token needed)
| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Create a new user |
| POST | `/auth/login` | Login and get a JWT token |

### Protected routes (send `Authorization: Bearer <token>`)
| Method | Endpoint | Access |
|---|---|---|
| GET | `/students` | Admin, User |
| GET | `/students/{id}` | Admin, User |
| POST | `/students` | Admin only |
| PUT | `/students/{id}` | Admin only |
| DELETE | `/students/{id}` | Admin only |

## Running Locally
You need Java 21, MySQL, and Maven installed.

```bash
# Clone
git clone https://github.com/vikash2004-star/student-management-system.git

# Create the database in MySQL
CREATE DATABASE student_db;
```

Create `src/main/resources/application-local.properties` (it is in `.gitignore`):

```properties
spring.datasource.password=your_mysql_password
jwt.secret=any_random_string_with_at_least_32_characters
```

Run with the `local` profile:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Runs on `http://localhost:8080`. Swagger: `http://localhost:8080/swagger-ui/index.html`

## Deployment
The app is packaged with a multi-stage Dockerfile and deployed on Render. The database is PostgreSQL on Aiven. Secrets are passed as environment variables: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`.

## What I Learned
Honestly, the Security part was confusing at first. Understanding how the JWT filter intercepts every request, validates the token, and sets the authentication in SecurityContext took me a while. But once it clicked, it made complete sense. BCrypt hashing, stateless sessions, and role-based access all came together in this project. Deployment taught me about environment variables, Docker, and why `localhost` does not work on a server.
