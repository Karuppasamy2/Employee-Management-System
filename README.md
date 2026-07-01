# Employee Management System (Minimal)

A minimal full-stack CRUD web application built with **Java, Spring Boot, Spring Data JPA, Hibernate, MySQL, Thymeleaf, and Maven**, following the MVC architecture.

## Features
- Add a new employee
- View all employees in a table
- Edit an existing employee
- Delete an employee

## Tech Stack
- Java 17
- Spring Boot 3.2.5
- Spring Data JPA (Hibernate)
- MySQL
- Thymeleaf (server-rendered views)
- Maven

## Architecture
Follows a layered MVC architecture:

```
Controller  ->  Service  ->  Repository  ->  Database
(HTTP/View)     (business    (Spring Data
                 logic)       JPA)
```

## Project Structure
```
employee-management-system/
├── pom.xml
├── src/main/java/com/example/ems/
│   ├── EmsApplication.java          # main entry point
│   ├── model/Employee.java          # JPA entity
│   ├── repository/EmployeeRepository.java   # Spring Data JPA repository
│   ├── service/
│   │   ├── EmployeeService.java     # service interface
│   │   └── EmployeeServiceImpl.java # service implementation (business logic)
│   └── controller/
│       ├── EmployeeController.java  # CRUD endpoints (MVC), delegates to service
│       └── HomeController.java      # redirects "/" to "/employees"
└── src/main/resources/
    ├── application.properties       # DB config
    ├── templates/
    │   ├── employee-list.html
    │   └── employee-form.html
    └── static/style.css
```

## Setup Instructions

### 1. Prerequisites
- Java 17+
- Maven 3.6+
- MySQL server running locally

### 2. Configure the database
Edit `src/main/resources/application.properties` and set your MySQL username/password:
```properties
spring.datasource.username=root
spring.datasource.password=your_password
```
The database `employee_db` will be created automatically on first run (`createDatabaseIfNotExist=true`), and the `employees` table is auto-created by Hibernate (`ddl-auto=update`).

### 3. Run the application
```bash
mvn spring-boot:run
```

### 4. Open in browser
```
http://localhost:8080
```
This redirects to `/employees`, where you can add, edit, and delete employee records.

## Notes
- This is intentionally minimal — no authentication, validation library, or REST API layer — to match a resume project scope (CRUD + MVC + JPA + Thymeleaf).
- Easy to extend: add a `@RestController` for a JSON API, add `spring-boot-starter-validation` for form validation, or add Spring Security for login.
