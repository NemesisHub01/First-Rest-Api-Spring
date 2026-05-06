#  First REST API with Spring Boot

A simple RESTful API built with **Spring Boot** that demonstrates full CRUD operations for managing products.  
This project was created as a learning exercise to understand backend development using **Spring Boot, Spring Data JPA, Hibernate, and H2 database**.

---

## 📌 Features

This API supports full CRUD functionality:

- ➕ Create a product
- 📖 Get a product by ID
- 📋 Get all products
- ✏️ Update a product
- ❌ Delete a product

All endpoints are accessible via REST and can be tested using Postman or Swagger UI.

---

##  Architecture

The project follows a layered architecture:

###  Controller Layer
Handles incoming HTTP requests and defines REST endpoints:
- `POST /api/v1/products`
- `GET /api/v1/products`
- `GET /api/v1/products/{id}`
- `PUT /api/v1/products/{id}`
- `DELETE /api/v1/products/{id}`

---

###  Service Layer
Contains business logic and acts as a bridge between controller and repository:
- Handles CRUD operations
- Maps entities to response DTOs
- Manages exceptions (e.g. product not found)

---

### Repository Layer
Implemented using **Spring Data JPA**:
- Provides built-in database methods:
  - `save()`
  - `findById()`
  - `findAll()`
  - `deleteById()`
- No manual SQL required

---

### Entity Layer
Defines the database model:

- `Product` entity
- Annotated with `@Entity`
- Uses `@Id` and `@GeneratedValue`
- Automatically mapped to H2 database table

---

## Database

- Uses **H2 in-memory database**
- No installation required
- Data exists only while the application is running
- Ideal for development and testing

H2 Console:
http://localhost:8080/console


JDBC URL:
jdbc:h2:mem:testdb


---

## Request Flow
Client (Postman / Swagger)
↓
Controller
↓
Service
↓
Repository (Spring Data JPA)
↓
H2 Database (Hibernate ORM)


---

##  Technologies Used

- Java 17
- Spring Boot
- Spring Web (REST API)
- Spring Data JPA (Hibernate)
- H2 Database
- Maven
- Postman
- Swagger / OpenAPI

---

## 🧪 Example Request

**POST** `/api/v1/products`

```json
{
  "name": "Phone"
}
```

## Learning Outcomes

This project demonstrates:

- Building REST APIs with Spring Boot
- Layered architecture design
- CRUD operations with Spring Data JPA
- Hibernate ORM integration
- Using H2 in-memory database
- API testing with Postman
- DTO usage for clean architecture

## Summary
- This project simulates a real backend system where HTTP requests flow through 
- Controller → Service → Repository → Database, returning structured JSON responses. 
- It provides a strong foundation for understanding modern Java backend development.
