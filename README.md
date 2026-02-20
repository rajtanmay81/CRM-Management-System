CRM Management System – Java / Spring Boot

A backend Customer Relationship Management (CRM) System built using Spring Boot that provides RESTful APIs for managing customers and leads with full CRUD operations.

This project demonstrates strong understanding of:

Core Java

OOP Principles

REST API Development

Layered Architecture

Exception Handling

Database Integration

📌 Project Overview

The CRM Management System allows businesses to manage:

👤 Customers

📊 Leads

It follows a clean and maintainable layered architecture:

Controller Layer

Service Layer

Repository Layer

Exception Handling Layer

The application exposes REST APIs which were tested and validated using Postman.

🛠️ Tech Stack

Java 8+

Spring Boot

Spring Data JPA

Hibernate

MySQL

Maven

Postman

🏗️ Architecture

The project follows standard Spring Boot architecture:

src/main/java/com/example/crm
│
├── controller      -> Handles HTTP requests
├── service         -> Business logic layer
├── repository      -> Database interaction layer
├── model           -> Entity classes
└── exception       -> Custom exception handling
⚙️ Installation & Setup Guide
1️⃣ Clone the Repository
git clone https://github.com/your-username/CRM-Management-System.git
cd CRM-Management-System
2️⃣ Configure MySQL Database

Create a database in MySQL:

CREATE DATABASE crm_db;

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/crm_db
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

server.port=8080
3️⃣ Run the Application

Using Maven:

mvn spring-boot:run

Or run the main class from your IDE.

Application will start at:

http://localhost:8080
🔗 API Endpoints
📍 Customer APIs
Method	Endpoint	Description
POST	/api/customers	Create customer
GET	/api/customers	Get all customers
GET	/api/customers/{id}	Get customer by ID
PUT	/api/customers/{id}	Update customer
DELETE	/api/customers/{id}	Delete customer
📍 Lead APIs
Method	Endpoint	Description
POST	/api/leads	Create lead
GET	/api/leads	Get all leads
GET	/api/leads/{id}	Get lead by ID
PUT	/api/leads/{id}	Update lead
DELETE	/api/leads/{id}	Delete lead
🧪 API Testing

All endpoints were tested using Postman to ensure:

Proper request/response handling

Status code validation

Exception handling

Data persistence

✅ Key Learning Outcomes

Implemented RESTful API design

Applied OOP principles (Encapsulation, Abstraction, Inheritance, Polymorphism)

Created clean service-layer logic

Handled exceptions globally

Integrated MySQL using JPA & Hibernate

Followed layered architecture for maintainability

🚀 Future Enhancements

JWT Authentication & Authorization

Role-Based Access Control

Pagination & Sorting

Swagger API Documentation

Frontend Integration (React / Angular)

Docker Deployment

🧑‍💻 Author

Tanmay Raj

📜 License

This project is licensed under the MIT License.
