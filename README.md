# 🛒 E-Commerce Backend API (Spring Boot)

A fully functional backend API for a simple e-commerce system built using **Spring Boot**, **MySQL**, and **JPA/Hibernate**.

This project demonstrates real-world backend concepts such as layered architecture, DTOs, pagination, and business logic handling.

---

## 🚀 Features

### 📦 Product Management

* Create products
* Retrieve products
* Pagination & sorting support
* Stock tracking

### 🧾 Order System

* Create orders from multiple products
* Automatically calculates total price
* Prevents ordering more than available stock
* Reduces product stock when orders are placed

### 🧠 Backend Architecture

* Clean layered structure:

    * Controller
    * Service
    * Repository
* DTO pattern (Request & Response separation)
* Global exception handling
* RESTful API design

---

## 🛠️ Tech Stack

* Java 17+
* Spring Boot
* Spring Data JPA
* Spring Security (basic setup)
* MySQL
* Hibernate
* Maven

---

## 📂 Project Structure

```
src/main/java/com/example/ecommerce
│
├── controller        # API endpoints
├── service           # Business logic
├── repository        # Database access
├── entity            # JPA entities
├── dto               # Request/Response models
├── config            # Security & config classes
└── exception         # Global exception handling
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```
git clone https://github.com/YOUR_USERNAME/ecommerce.git
cd ecommerce
```

---

### 2. Configure Database

Update your `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 3. Run the Application

In IntelliJ or terminal:

```
mvn spring-boot:run
```

App will run on:

```
http://localhost:8080
```

---

## 📡 API Endpoints

### Products

#### Create Product

```
POST /api/products
```

#### Get Products (Paginated)

```
GET /api/products?page=0&size=5&sort=price,desc
```

---

### Orders

#### Create Order

```
POST /api/orders
```

Example request:

```json
{
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 2, "quantity": 1 }
  ]
}
```

---

## 🧪 Testing

You can test endpoints using:

* Postman
* Curl
* (Swagger can be added for UI testing)

---

## 📈 Future Improvements

* User authentication (JWT)
* Product search & filtering
* Order history per user
* Docker support
* Swagger/OpenAPI documentation
* Database migrations (Flyway)

---

## 💡 What I Learned

* Building REST APIs with Spring Boot
* Structuring scalable backend applications
* Handling business logic in services
* Using DTOs to control API responses
* Implementing pagination and validation

---

## 📌 Author

Created as a backend portfolio project to demonstrate Java & Spring Boot skills.
