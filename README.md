# E-commerce-backend

A RESTful E-Commerce Backend Application built using **Java, Spring Boot, Spring Data JPA, Hibernate, and MySQL**. This project provides backend functionality to manage products, users, shopping carts, and orders through REST APIs.

## 🚀 Features

- **Product Management:** Create, retrieve, update, and delete product records.
- **User Management:** Manage user information through REST APIs.
- **Cart Management:** Handle shopping cart operations.
- **Order Management:** Manage customer orders.
- **RESTful APIs:** Perform CRUD operations using HTTP methods.
- **Database Integration:** Store and manage application data using MySQL.
- **Layered Architecture:** Separate application logic into Controller, Service, and Repository layers.
- **API Testing:** Test endpoints using Postman.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Backend application framework |
| Spring Data JPA | Database operations |
| Hibernate | ORM and entity mapping |
| MySQL | Relational database |
| Maven | Dependency management and build |
| Postman | REST API testing |
| IntelliJ IDEA | Development environment |
| Git & GitHub | Version control |

## 🏗️ Project Architecture

The application follows a layered architecture:

```text
src/main/java
    └── com.example.ecommerce
          ├── controller
          │     ├── ProductController
          │     └── UserController
          │
          ├── service
          │
          ├── repository
          │
          ├── entity
          │
          └── EcommerceApplication
```

*Note: Adjust the package and class names above to match your actual project structure.*

### Architecture Explanation

- **Controller Layer:** Handles incoming HTTP requests and API responses.
- **Service Layer:** Contains application business logic.
- **Repository Layer:** Communicates with the database using Spring Data JPA.
- **Entity Layer:** Defines database entities and their mappings.

## ⚙️ Getting Started

### Prerequisites

Install the following:

- Java JDK 17 or later
- Maven
- MySQL Server
- IntelliJ IDEA or VS Code
- Postman

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the Project

Open the cloned project folder in IntelliJ IDEA or VS Code.

### 3. Create MySQL Database

Open MySQL and execute:

```sql
CREATE DATABASE ecommerce_db;
```

### 4. Configure Database Connection

Update your `application.properties` file:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

Replace the username and password with your local MySQL credentials.

### 5. Run the Application

Using Maven:

```bash
mvn spring-boot:run
```

The application will start on:

```text
http://localhost:8080
```

## 🧪 API Testing

Use Postman to test the REST API endpoints.

| HTTP Method | Operation |
|---|---|
| GET | Retrieve records |
| POST | Create new records |
| PUT | Update existing records |
| DELETE | Delete records |

Use the actual API paths defined in your controllers when testing.

## 🎯 Learning Outcomes

- Understanding Java and Spring Boot backend development.
- Implementing RESTful APIs and CRUD operations.
- Working with Spring Data JPA and Hibernate.
- Integrating a MySQL relational database.
- Understanding layered software architecture.
- Testing backend APIs using Postman.

## 👨‍💻 Author

**Adityavardhan Kakade**

- GitHub: https://github.com/Avk07-coder
- LinkedIn: https://www.linkedin.com/in/adityavardhan-kakade/

---

⭐ If you find this project useful, feel free to explore the repository and its implementation.
