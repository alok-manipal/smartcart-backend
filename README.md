# SmartCart Backend

## Overview

SmartCart Backend is a Spring Boot REST API project developed to manage products and users for an e-commerce platform. The application demonstrates backend development concepts including CRUD operations, database integration, REST APIs, and basic authentication functionality.

---

## Tech Stack

* Java 21
* Spring Boot 3
* Spring Data JPA
* Hibernate
* MySQL
* Maven
* Git & GitHub

---

## Features

### Product Management

* Add Product
* View All Products
* Update Product
* Delete Product

### User Management

* User Registration (Signup)
* Login Module
* JWT Authentication Structure

---

## Project Structure

src/main/java/com/smartcart/product_service

* controller

  * ProductController
  * AuthController

* entity

  * Product
  * User

* repository

  * ProductRepository
  * UserRepository

* service

  * ProductService

* security

  * JwtUtil
  * SecurityConfig

---

## API Endpoints

### Product APIs

#### Create Product

POST /products

#### Get All Products

GET /products

#### Update Product

PUT /products/{id}

#### Delete Product

DELETE /products/{id}

---

### Authentication APIs

#### Signup

POST /auth/signup

#### Login

POST /auth/login

---

## Database

MySQL is used as the database.

Configuration is available in:

src/main/resources/application.properties

---

## How to Run

### Clone Repository

git clone https://github.com/alok-manipal/smartcart-backend.git

### Navigate to Project

cd smartcart-backend

### Run Application

./mvnw spring-boot:run

or

mvn spring-boot:run

### Access Application

http://localhost:8080

---

## Future Enhancements

* Complete JWT Authentication
* Password Encryption using BCrypt
* Swagger API Documentation
* Exception Handling
* DTO Layer
* Docker Deployment
* Cloud Deployment

---

## Author

Alok Kumar

Spring Boot Backend Training Project
