# Student Course Manager

A REST API built with Java and Spring Boot to manage students, courses, and enrollments.

## Tech Stack
- Java 17
- Spring Boot
- Spring Data JPA (Hibernate)
- H2 in-memory database
- Bean Validation
- Maven

## Features
- Create and list courses
- Create and list students
- Enroll a student in a course (many-to-many)
- Input validation with clean 400 error messages

## API Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | /courses | List all courses |
| POST | /courses | Add a course |
| GET | /students | List all students |
| POST | /students | Add a student (validated) |
| POST | /students/{studentId}/enroll/{courseId} | Enroll a student in a course |

## Sample Request
POST /students
{
"name": "Aman",
"email": "aman@example.com"
}

## How to Run
1. Install Java 17
2. Clone the repository
3. Run `CoursemanagerApplication` in IntelliJ, or use `mvnw spring-boot:run`
4. Open http://localhost:8080/courses