# Student & Course Management API

A RESTful backend project built with Spring Boot and MySQL for managing students and their enrolled courses. I built this project step-by-step while learning Enterprise Java, moving from basic in-memory CRUD APIs to a full database-backed application with validation, exception handling, unit tests, and basic security.

## Tech Stack

- **Java 17** & **Spring Boot** (Spring Web, Spring Data JPA, Spring Security, Validation)
- **MySQL** (Relational database)
- **Maven** (Dependency management)
- **JUnit 5 & MockMvc** (API testing)

## What This Project Does

- **Student & Course CRUD:** Create, read, update, and delete student records, along with linking multiple courses to each student (`One-to-Many` relationship).
- **Search & Filtering:** Search students by exact name, partial name, or email using Spring Data JPA derived query methods.
- **Input Validation:** Rejects blank names or invalid email formats using `@Valid`, `@NotBlank`, and `@Email`, returning clean `400 Bad Request` JSON messages via a global exception handler.
- **Basic Authentication:** Uses Spring Security to protect all `/students` and `/courses` endpoints with HTTP Basic Auth, while keeping `/hello` public.

## Project Structure

```text
src/main/java/com/example/ucs067/studentmanagement/
├── StudentManagementApplication.java   # Main entry point
├── Student.java                        # Student entity & validation rules
├── Course.java                         # Course entity (linked to Student)
├── HelloController.java                # REST endpoints
├── config/
│   └── SecurityConfig.java             # HTTP Basic authentication setup
├── exception/
│   └── GlobalExceptionHandler.java     # Handles validation errors cleanly
└── repository/
    ├── StudentRepository.java          # Database queries for Student
    └── CourseRepository.java           # Database queries for Course
```

## How to Run Locally

1. **Create the MySQL database:**
   ```sql
   CREATE DATABASE studentdb;
   ```
   *(Tables are created automatically by Hibernate when the app starts.)*

2. **Configure `application.properties`:**
   Open `src/main/resources/application.properties` and set your MySQL password (or set the `DB_PASSWORD` environment variable in IntelliJ):
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
   spring.datasource.username=root
   spring.datasource.password=${DB_PASSWORD:your_mysql_password}
   ```

3. **Start the server:**
   Run `StudentManagementApplication.java` in IntelliJ, or run:
   ```bash
   ./mvnw spring-boot:run
   ```
   The API runs on `http://localhost:8081`.

## API Endpoints & Sample Requests

Default login credentials configured for local testing:
- **Username:** `admin`
- **Password:** `admin123`

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/hello` | Public | Simple health check endpoint |
| `GET` | `/students` | Auth Required | Get all students and their courses |
| `GET` | `/students/{id}` | Auth Required | Get a student by ID |
| `GET` | `/students/search/name/{name}` | Auth Required | Search students by name |
| `POST` | `/students` | Auth Required | Add a new student |
| `PUT` | `/students/{id}` | Auth Required | Update a student |
| `DELETE` | `/students/{id}` | Auth Required | Delete a student |
| `GET` | `/courses` | Auth Required | Get all courses |

### Testing with cURL

**Check public endpoint:**
```bash
curl -i http://localhost:8081/hello
```

**Add a new student:**
```bash
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Karan Verma\",\"email\":\"karan@example.com\"}"
```

**Get all students:**
```bash
curl -i -u admin:admin123 http://localhost:8081/students
```