# E-Commerce Microservices Backend

A distributed e-commerce backend system built with Java Spring Boot, consisting of 4 independent microservices.

## Architecture

| Service | Port | Database | Description |
|---|---|---|---|
| user-service | 8081 | PostgreSQL | Registration, login, JWT auth |
| order-service | 8082 | PostgreSQL | Place and track orders |
| inventory-service | 8083 | MySQL | Product and stock management |
| payment-service | 8084 | PostgreSQL | Payment processing |

## Tech Stack

- **Java 21** + **Spring Boot 3.3.5**
- **Spring Security** + **JWT** (stateless authentication)
- **Spring Data JPA** + **Hibernate**
- **PostgreSQL** (per-service databases)
- **Docker** + **Docker Compose**
- **REST APIs**

## Getting Started

### Prerequisites
- Java 21
- Docker Desktop
- Postman

### Run the project

1. Start databases:
```bash
docker compose up -d
```

2. Run each service in IntelliJ on their respective ports.

## API Endpoints

### User Service (port 8081)
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | /api/users/register | Register new user | No |
| POST | /api/users/login | Login and get JWT | No |
| GET | /api/users/{id} | Get user by ID | Yes |
| GET | /api/users | Get all users | Yes |

### Order Service (port 8082)
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | /api/orders | Place new order | Yes |
| GET | /api/orders/{id} | Get order by ID | Yes |
| GET | /api/orders/user/{userId} | Get orders by user | Yes |
| PUT | /api/orders/{id}/status | Update order status | Yes |

## Project Structure
ecommerce-microservices/
├── user-service/
│   ├── src/main/java/com/ecom/user_service/
│   │   ├── controller/
│   │   ├── service/
│   │   ├── repository/
│   │   ├── model/
│   │   ├── dto/
│   │   └── security/
│   └── docker-compose.yml
└── order-service/
└── src/main/java/com/ecom/order_service/
├── controller/
├── service/
├── repository/
├── model/
├── dto/
└── security/

## Author
Umesha Mahipala — [GitHub](https://github.com/Tharushi-Umesha)
