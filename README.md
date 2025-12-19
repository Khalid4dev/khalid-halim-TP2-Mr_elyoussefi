# Bank Account Service

A Spring Boot application that provides a RESTful API and GraphQL interface for managing bank accounts and customers.

## 📋 Table of Contents

- [Overview](#overview)
- [Technologies](#technologies)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Database](#database)
- [Project Structure](#project-structure)
- [Usage Examples](#usage-examples)

## 🎯 Overview

This project is a bank account management service built with Spring Boot. It demonstrates the implementation of both RESTful and GraphQL APIs for managing bank accounts and customers. The application uses an in-memory H2 database for data persistence.

## 🚀 Technologies

- **Java**: 21
- **Spring Boot**: 3.5.6
- **Spring Data JPA**: For database operations
- **Spring Data REST**: For RESTful services
- **Spring GraphQL**: For GraphQL API
- **H2 Database**: In-memory database
- **Lombok**: To reduce boilerplate code
- **SpringDoc OpenAPI**: API documentation (Swagger)
- **Maven**: Build tool

## ✨ Features

- **Dual API Support**: Both REST and GraphQL interfaces
- **CRUD Operations**: Create, Read, Update, and Delete bank accounts
- **Customer Management**: View and manage customer information
- **GraphQL Queries & Mutations**: Query accounts and customers, create/update/delete accounts
- **H2 Console**: Access to in-memory database console
- **GraphiQL Interface**: Interactive GraphQL IDE
- **Swagger UI**: Auto-generated REST API documentation
- **DTO Pattern**: Request/Response DTOs for clean API contracts
- **Exception Handling**: Custom exception resolver for data fetching errors

## 📦 Prerequisites

- Java Development Kit (JDK) 21 or higher
- Maven 3.6+ (or use the included Maven wrapper)
- Your favorite IDE (IntelliJ IDEA, Eclipse, VS Code, etc.)

## 💿 Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd TP2-ELYO
```

2. Build the project:

```bash
./mvnw clean install
```

Or on Windows:

```bash
mvnw.cmd clean install
```

## ▶️ Running the Application

Run the application using Maven:

```bash
./mvnw spring-boot:run
```

Or on Windows:

```bash
mvnw.cmd spring-boot:run
```

The application will start on **port 8081**.

## 📚 API Documentation

### REST API Endpoints

**Base URL**: `http://localhost:8081/api`

#### Bank Accounts

- `GET /api/bankAccounts` - Get all bank accounts
- `GET /api/bankAccounts/{id}` - Get account by ID
- `POST /api/bankAccounts` - Create a new bank account
- `PUT /api/bankAccounts/{id}` - Update an existing bank account
- `DELETE /api/bankAccounts/{id}` - Delete a bank account

#### Swagger UI

Access the interactive API documentation at:

```
http://localhost:8081/swagger-ui.html
```

### GraphQL API

**GraphQL Endpoint**: `http://localhost:8081/graphql`

**GraphiQL Interface**: `http://localhost:8081/graphiql`

#### Queries

```graphql
# Get all accounts
query {
  accountList {
    id
    balance
    currency
    type
    createdAt
    updatedAt
  }
}

# Get account by ID
query {
  accountById(id: "account-id-here") {
    id
    balance
    currency
    type
  }
}

# Get all customers
query {
  customerList {
    id
    firstName
    lastName
    email
    phoneNumber
    address
  }
}
```

#### Mutations

```graphql
# Create a bank account
mutation {
  addBankAccount(
    input: { balance: 1000.0, currency: "USD", type: "CURRENT_ACCOUNT" }
  ) {
    id
    balance
    currency
    type
  }
}

# Update a bank account
mutation {
  updateBankAccount(
    id: "account-id-here"
    input: { balance: 1500.0, currency: "EUR", type: "SAVINGS_ACCOUNT" }
  ) {
    id
    balance
    currency
    type
  }
}

# Delete a bank account
mutation {
  deleteBankAccount(id: "account-id-here")
}
```

### Account Types

The following account types are supported:

- `CURRENT_ACCOUNT`
- `SAVINGS_ACCOUNT`

## 💾 Database

### H2 Database Console

Access the H2 database console at:

```
http://localhost:8081/h2-console
```

**Connection Details:**

- **JDBC URL**: `jdbc:h2:mem:bankdb`
- **Username**: `sa`
- **Password**: (leave empty)

## 📁 Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/bank_account_service/
│   │       ├── BankAccountServiceApplication.java    # Main application class
│   │       ├── dto/                                   # Data Transfer Objects
│   │       │   ├── BankAccountReqDTO.java
│   │       │   └── BankAccountResDTO.java
│   │       ├── entities/                              # JPA Entities
│   │       │   ├── AccountProjection.java
│   │       │   ├── BankAccount.java
│   │       │   └── Customer.java
│   │       ├── enums/                                 # Enumerations
│   │       │   └── AccountType.java
│   │       ├── exceptions/                            # Exception handlers
│   │       │   └── CustomDataFetcherExcceptionResolver.java
│   │       ├── mappers/                               # Object mappers
│   │       │   └── AccountMapper.java
│   │       ├── repositories/                          # Spring Data repositories
│   │       │   ├── BankAccountRepository.java
│   │       │   └── CustomerRepository.java
│   │       ├── service/                               # Business logic
│   │       │   ├── AccountService.java
│   │       │   └── AccountServiceImp.java
│   │       └── web/                                   # Controllers
│   │           ├── AccountRestController.java
│   │           └── BankAccountGraphQLController.java
│   └── resources/
│       ├── application.properties                      # Application configuration
│       └── graphql/
│           └── schema.graphqls                        # GraphQL schema definition
└── test/                                              # Test files
```

## 🔧 Usage Examples

### REST API Example (using curl)

```bash
# Get all accounts
curl http://localhost:8081/api/bankAccounts

# Get account by ID
curl http://localhost:8081/api/bankAccounts/{id}

# Create a new account
curl -X POST http://localhost:8081/api/bankAccounts \
  -H "Content-Type: application/json" \
  -d '{
    "balance": 1000.0,
    "currency": "USD",
    "type": "CURRENT_ACCOUNT"
  }'
```

### GraphQL Example (using curl)

```bash
# Query all accounts
curl -X POST http://localhost:8081/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "{ accountList { id balance currency type } }"
  }'

# Create an account
curl -X POST http://localhost:8081/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation { addBankAccount(input: { balance: 1000.0, currency: \"USD\", type: \"CURRENT_ACCOUNT\" }) { id balance } }"
  }'
```

## 📝 License

This project is a demo application for educational purposes.

## 👤 Author

Created as part of TP2-ELYO

---

**Happy Coding! 🚀**
