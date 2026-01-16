# Mobile App WS (User Management API)

A Spring Boot RESTful web service that provides basic **User Management** functionality for a mobile application.
This project demonstrates CRUD operations, request validation, exception handling, and REST best practices.

## Features

- Create new users
- Retrieve user details
- Update user information
- Delete users
- Input validation using `javax.validation`
- Global exception handling
- Supports **JSON** and **XML**
- In-memory data storage (HashMap)

## Technology Stack

- Java 8+
- Spring Boot
- Spring Web (REST)
- Hibernate Validator
- Maven

---

## Project Structure

```
com.appsdeveloperblog.app.ws
│
├── MobileAppWsApplication.java
├── ui
│   ├── controllers
│   │   └── UserController.java
│   ├── model
│   │   ├── request
│   │   │   ├── UserDetailsRequestModel.java
│   │   │   └── UpdateUserDetailsRequestModel.java
│   │   └── response
│   │       ├── UserRest.java
│   │       └── ErrorMessage.java
├── userservice
│   ├── UserService.java
│   └── impl
│       └── UserServiceImpl.java
├── exceptions
│   ├── AppExceptionsHandler.java
│   └── UserServiceException.java
└── shared
    └── Utils.java
```

---

## API Endpoints

### GET /users

Retrieve all users with pagination parameters.

### GET /users/{userId}

Retrieve a user by ID.

### POST /users

Create a new user.

### PUT /users/{userId}

Update an existing user.

### DELETE /users/{userId}

Delete a user.

---

## ▶Running the Application

```bash
mvn spring-boot:run
```

Application runs at:

```
http://localhost:8080
```

---

## License

Educational use only.
