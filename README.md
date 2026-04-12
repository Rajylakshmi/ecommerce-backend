# E-Commerce Microservices Platform

This project is a cloud-native e-commerce platform built using a microservices architecture. Each service is independently deployable and communicates via REST APIs.

---

## 🚀 Microservices Overview

| Service Name              | Description                         | Repository |
|--------------------------|-------------------------------------|-----------|
| User Service             | Manages user data                  | https://github.com/Rajylakshmi/user-service |
| Auth Service             | Handles authentication & security  | https://github.com/Rajylakshmi/auth-service |
| Config Server            | Centralized configuration management | https://github.com/Rajylakshmi/config-server |
| Eureka Server            | Service discovery                  | https://github.com/Rajylakshmi/eureka-server |
| API Gateway              | Entry point for all client requests | https://github.com/Rajylakshmi/api-gateway |
| Cart Service             | Manages shopping cart              | https://github.com/Rajylakshmi/cart-service |
| Order Service            | Handles order processing           | https://github.com/Rajylakshmi/order-service |
| Product Service          | Manages product catalog            | https://github.com/Rajylakshmi/product-service |
| Payment Service          | Handles payment processing         | https://github.com/Rajylakshmi/payment-service |
| Payment Gateway Service  | Integrates with external payment providers | https://github.com/Rajylakshmi/payment-gateway-service |

---

## 🏗️ Architecture

- Microservices-based architecture
- Service discovery using Eureka
- Centralized configuration using Config Server
- API Gateway for routing and filtering
- Each service is independently deployable

---

## ⚙️ Tech Stack

- Java (Spring Boot)
- Spring Cloud (Eureka, Config Server, Gateway)
- Docker
- REST APIs
- PostgreSQL (User DB, Order DB, Payment DB) 
- MongoDB (Product DB) 
- Redis (Cart Service)

---

## ▶️ How to Run

1. Start Config Server
2. Start Eureka Server
3. Start required database by using docker compose up -d command
4. Start all microservices
5. Start API Gateway

---

## 📌 Notes

- Each service has its own repository
- Services communicate via REST APIs
- Designed for scalability and fault isolation

---

## 👤 Author

Rajyalakshmi Reddy Nallamilli
