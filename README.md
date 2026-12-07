# 67c9ff6e-0661-44b6-9bbf-ee8e80ab1da5-998960f1-3b63-43e6-ac40-4ab0a5cbfb3e
# Online Quiz Management System

A full-stack web application that enables instructors to create and manage quizzes while allowing students to participate in timed assessments and view their results.

## Overview

The Online Quiz Management System is designed to simplify the process of conducting online assessments. It provides separate functionalities for instructors and students through role-based access control and secure authentication.

The application uses a React.js frontend, Spring Boot backend, and MySQL database, following a RESTful API architecture.

## Key Features

### Instructor
- Create and manage quizzes.
- Add and manage quiz questions.
- Configure timed assessments.
- Manage quiz-related information.

### Student
- Access available quizzes.
- Attempt timed assessments.
- Submit quiz responses.
- View assessment results.

### Authentication & Security
- JWT-based authentication.
- Role-based access control for Instructors and Students.
- Protected application functionality based on user roles.

### Assessment Management
- Automated quiz evaluation and grading.
- Timed quiz functionality.
- Result management and dashboards.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Backend | Java, Spring Boot |
| Database | MySQL |
| API Architecture | REST APIs |
| Authentication | JWT |
| Version Control | Git, GitHub |

## Application Architecture

The application follows a three-layer architecture:

1. **Frontend – React.js:** Provides the user interface for instructors and students.
2. **Backend – Spring Boot:** Handles business logic, authentication, quiz management, and API requests.
3. **Database – MySQL:** Stores user information, quiz data, questions, and assessment results.

```text
          React.js Frontend
                 |
                 | HTTP Requests
                 v
        Spring Boot Backend
                 |
          REST API Services
                 |
                 v
            MySQL Database
```

## Getting Started

### Prerequisites

Ensure you have the following installed:

- Java JDK
- Maven
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Dharanimurugesan16/Online-Quiz-Platform.git
cd Online-Quiz-Platform
```

### 2. Configure the Database

1. Start your MySQL server.
2. Create a database for the application.
3. Configure the database connection in the Spring Boot `application.properties` file.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database
spring.datasource.username=your_username
spring.datasource.password=your_password
```

Replace the placeholder values with your local MySQL configuration.

### 3. Run the Backend

Navigate to the Spring Boot backend directory and execute:

```bash
mvn spring-boot:run
```

### 4. Run the Frontend

Navigate to the React frontend directory and execute:

```bash
npm install
npm start
```

Use the actual frontend directory and start script configured in your project.

## Project Highlights

- Developed a full-stack application using React.js, Spring Boot, and MySQL.
- Implemented secure authentication using JSON Web Tokens (JWT).
- Designed role-based access for instructors and students.
- Built timed assessments and automated grading functionality.
- Integrated frontend and backend through RESTful APIs.

## Learning Outcomes

Through this project, I gained practical experience in:

- Full-stack application development.
- REST API design and integration.
- Authentication and authorization.
- Relational database management.
- Implementing application business logic.
- Building interactive web applications.

## Author

**Dharani M**

- GitHub: [Dharanimurugesan16](https://github.com/Dharanimurugesan16)
- LinkedIn: [Dharani M](https://www.linkedin.com/in/dharani-murugesan-b71a79290/)
