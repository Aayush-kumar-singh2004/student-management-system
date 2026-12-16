# Student Management System

A web-based Student Management System developed using **Java 21, Spring Boot 4, Spring Data JPA, Hibernate, Spring Security, Thymeleaf, and Oracle Database XE**.

The application provides a centralized platform to manage students, courses, and course enrollments through a responsive web interface. It follows a layered architecture to maintain separation of concerns, readability, and maintainability.

---

## Project Overview

The Student Management System is designed to simplify academic administration by providing features for managing student records, courses, and enrollments.

The application supports CRUD operations, server-side validation, pagination, sorting, authentication, and dashboard statistics.

The frontend uses Thymeleaf for server-side rendering, while Spring Boot handles application logic and database operations.

## Features

### Student Management
- Add new student records.
- View student details.
- Update existing student information.
- Soft-delete student records.
- Display students with pagination and sorting.
- Validate student input on the server side.

### Course Management
- Add and manage courses.
- View course information.
- Update course details.
- Manage course availability.
- View students enrolled in courses.

### Enrollment Management
- Enroll students in courses.
- Manage student-course relationships.
- View enrollment details.
- Display enrolled students.
- Maintain enrollment records.

### Dashboard
- Display student statistics.
- Display course statistics.
- Provide an overview of application data.

### Authentication and Security
- User login and logout.
- Authentication using Spring Security.
- Protected application pages.
- CSRF protection.
- Secure access to application features.

### Application Features
- Server-side form validation.
- Centralized exception handling.
- DTO and Entity separation.
- ModelMapper integration.
- Reusable Thymeleaf fragments.
- Responsive user interface.
- Pagination and sorting.
- Soft deletion for student records.

---

## Technology Stack

### Backend
- **Java 21** – Backend programming language.
- **Spring Boot 4.0.0** – Application framework.
- **Spring MVC** – Web request handling.
- **Spring Data JPA** – Database access and persistence.
- **Hibernate** – Object-relational mapping.
- **Spring Security** – Authentication and application security.
- **Jakarta Bean Validation** – Server-side validation.
- **ModelMapper 3.2.3** – DTO and Entity mapping.

### Frontend
- **Thymeleaf** – Server-side template engine.
- **HTML5** – Page structure.
- **CSS3** – Styling.
- **JavaScript** – Client-side interactions.
- **Bootstrap 5** – Responsive UI components.
- **Bootstrap Icons** – Interface icons.

### Database
- **Oracle Database XE** – Relational database.
- **Oracle JDBC Driver (ojdbc8)** – Database connectivity.

### Development Tools
- **Apache Maven** – Build and dependency management.
- **Eclipse IDE** – Development environment.

---

## Application Architecture

The application follows a layered architecture. Each layer has a specific responsibility, helping keep business logic, database operations, and presentation logic separate.

```text
              Client / Browser
                     |
                     v
             Thymeleaf Views
                     |
                     v
              Controller Layer
                     |
                     v
               Service Layer
                     |
                     v
             Repository Layer
                     |
                     v
              Hibernate / JPA
                     |
                     v
              Oracle Database
```

### Layer Responsibilities

**Controller Layer**
- Handles incoming HTTP requests.
- Processes user input.
- Communicates with service classes.
- Returns Thymeleaf views.

**Service Layer**
- Contains business logic.
- Handles application operations.
- Coordinates repository calls.
- Performs DTO and Entity conversions where required.

**Repository Layer**
- Handles database operations.
- Uses Spring Data JPA.
- Provides methods for retrieving, saving, updating, and deleting records.

**Model Layer**
- Contains JPA Entity classes.
- Represents database tables.
- Defines entity relationships and persistence mappings.

**DTO Layer**
- Contains Data Transfer Objects.
- Transfers data between application layers.
- Helps separate presentation data from database entities.

**Configuration Layer**
- Contains application configuration classes.
- Configures components such as Spring Security and ModelMapper.
- Handles application initialization where required.

**Exception Layer**
- Handles application exceptions centrally.
- Provides consistent error handling.

---

## Project Structure

The following structure represents the application's organization. Verify filenames against your actual Eclipse Project Explorer if you have made any changes.

```text
studentmanagement/
│
├── src/
│   │
│   ├── main/
│   │   │
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── cwm/
│   │   │           └── studentmanagement/
│   │   │               │
│   │   │               ├── StudentmanagementApplication.java
│   │   │               │
│   │   │               ├── config/
│   │   │               │   ├── DataInitializer.java
│   │   │               │   ├── ModelMapperConfig.java
│   │   │               │   └── SpringConfig.java
│   │   │               │
│   │   │               ├── controller/
│   │   │               │   ├── AuthController.java
│   │   │               │   ├── CourseController.java
│   │   │               │   ├── DashboardController.java
│   │   │               │   ├── EnrollmentController.java
│   │   │               │   └── StudentController.java
│   │   │               │
│   │   │               ├── dto/
│   │   │               │   ├── CourseDTO.java
│   │   │               │   ├── DashboardStatsDTO.java
│   │   │               │   ├── EnrollmentDTO.java
│   │   │               │   ├── EnrollmentSummaryDTO.java
│   │   │               │   └── StudentDTO.java
│   │   │               │
│   │   │               ├── exception/
│   │   │               │   └── GlobalExceptionHandler.java
│   │   │               │
│   │   │               ├── model/
│   │   │               │   ├── Courses.java
│   │   │               │   ├── Enrollment.java
│   │   │               │   ├── Students.java
│   │   │               │   └── Users.java
│   │   │               │
│   │   │               ├── repository/
│   │   │               │   ├── CourseRepository.java
│   │   │               │   ├── EnrollmentRepository.java
│   │   │               │   ├── StudentRepository.java
│   │   │               │   └── UsersRepository.java
│   │   │               │
│   │   │               ├── service/
│   │   │               │   ├── CourseService.java
│   │   │               │   ├── DashboardService.java
│   │   │               │   ├── EnrollmentService.java
│   │   │               │   └── StudentService.java
│   │   │               │
│   │   │               └── service/impl/
│   │   │                   ├── CourseServiceImpl.java
│   │   │                   ├── DashboardServiceImpl.java
│   │   │                   ├── EnrollmentServiceImpl.java
│   │   │                   ├── StudentServiceImpl.java
│   │   │                   └── UserServiceImpl.java
│   │   │
│   │   └── resources/
│   │       │
│   │       ├── static/
│   │       │   ├── css/
│   │       │   │   └── style.css
│   │       │   └── favicon.ico
│   │       │
│   │       ├── templates/
│   │       │   ├── fragments/
│   │       │   │   └── layout.html
│   │       │   ├── 500.html
│   │       │   ├── add-course.html
│   │       │   ├── add-student.html
│   │       │   ├── courses.html
│   │       │   ├── dashboard.html
│   │       │   ├── edit-course.html
│   │       │   ├── edit-student.html
│   │       │   ├── enroll-course.html
│   │       │   ├── enrolled-students.html
│   │       │   ├── enrollment-details.html
│   │       │   ├── login.html
│   │       │   ├── students.html
│   │       │   ├── view-course.html
│   │       │   └── view-student.html
│   │       │
│   │       ├── application.properties
│   │       └── logback-spring.xml
│   │
│   └── test/
│       └── java/
│           └── com/
│               └── cwm/
│                   └── studentmanagement/
│                       └── StudentmanagementApplicationTests.java
│
├── pom.xml
└── README.md
```

---

## Database Configuration

The application uses Oracle Database XE as its relational database.

### Database Connection

Update the following properties in `src/main/resources/application.properties` according to your local Oracle configuration.

```properties
spring.datasource.url=jdbc:oracle:thin:@localhost:1521:XE
spring.datasource.username=YOUR_DATABASE_USERNAME
spring.datasource.password=YOUR_DATABASE_PASSWORD
spring.datasource.driver-class-name=oracle.jdbc.OracleDriver
```

Do not commit actual database credentials to a public repository.

---

## Prerequisites

Before running the application, make sure you have installed:

- Java Development Kit (JDK) 21.
- Apache Maven.
- Oracle Database XE.
- Eclipse IDE or another Java IDE.
- Git (optional, for version control).

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the Project

Import the project into Eclipse as an existing Maven project.

### 3. Configure the Database

- Start Oracle Database XE.
- Create or select your database user.
- Update the database username and password in `application.properties`.
- Ensure the configured database service is running.

### 4. Build the Project

Open a terminal in the project root directory and execute:

```bash
mvn clean install
```

### 5. Run the Application

Execute:

```bash
mvn spring-boot:run
```

Alternatively, run `StudentmanagementApplication.java` from Eclipse as a Java application.

---

## Accessing the Application

After successfully starting the application, open:

```text
http://localhost:8081
```

Use the configured application login credentials to access protected pages.

---

## Testing

The project includes a test source structure using Spring Boot testing dependencies.

Run the available tests using:

```bash
mvn test
```

The application has also been manually verified for key workflows, including:

- Student CRUD operations.
- Course management.
- Student enrollment.
- Form validation.
- Authentication and authorization.
- Pagination and sorting.
- Oracle database operations.
- Exception handling.

---

## Future Enhancements

Possible improvements for future versions include:

- RESTful API development.
- React-based frontend integration.
- Role-based authorization.
- Automated integration testing.
- API documentation using Swagger/OpenAPI.
- Docker-based deployment.
- Cloud deployment.

---

## Author

**Mahesh Shet**

---

## License

No open-source license has currently been specified for this project. All rights are reserved by the author unless a separate license is added.

---

## Acknowledgement

This project was developed as a practical application of Java, Spring Boot, database management, server-side rendering, and full-stack web application development.