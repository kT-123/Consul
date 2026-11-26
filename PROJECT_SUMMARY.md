# Project Summary: ConsulCart (Project-on-MSA)

## 1. Executive Summary

**Project Name:** ConsulCart — Distributed Microservices Commerce Platform  
**Repository:** [Project-on-MSA](https://github.com/Rishabh-Dubey56/Project-on-MSA)  
**Cloned Location:** `/Users/sandeepdubey/Desktop/Project-on-MSA`  
**Current Repository Status:** Single-commit specification repository containing the full architectural blueprint, API contracts, deployment specifications, and component design in `README.md`.

ConsulCart is designed as an enterprise-grade distributed e-commerce architecture demonstrating Microservices Architecture (MSA) principles. It integrates modern Java backend services, event-driven reactive messaging, dynamic service discovery, an API gateway, and a React frontend dashboard.

---

## 2. Core Architectural Principles & Highlights

* **Pure In-Memory Persistence (Zero Database Policy):**
  A defining design constraint is the strict **NO DATABASE WHATSOEVER** guarantee. No relational (PostgreSQL, MySQL), NoSQL (MongoDB), cache (Redis), or embedded (H2) databases are used. All business entities (`Orders`, `Products`, `Payments`, `Notifications`) reside entirely within thread-safe Java collections (`ConcurrentHashMap`). All application state resets cleanly when services restart.
* **Event-Driven Asynchronous Messaging:**
  Uses Apache Kafka (KRaft mode) strictly as a distributed event broker for asynchronous message dispatch (e.g., publishing `OrderCreatedEvent` to topic `order-created`), decoupled from storage persistence.
* **Dynamic Service Discovery & Routing:**
  HashiCorp Consul acts as the service registry and health check monitor. Spring Cloud Gateway dynamically resolves service instances via Consul to route incoming client traffic.
* **Concurrency & Idempotency Controls:**
  - **Inventory Service:** Implements atomic lock and reservation mechanisms to mathematically prevent overselling under high concurrency.
  - **Payment Service:** Enforces idempotency via client-provided `idempotencyKey` preventing duplicate charges.
  - **Notification Service:** Deduplicates consumed Kafka events against processed event IDs.

---

## 3. Technology Stack

| Layer | Technology |
|---|---|
| **Backend Runtime** | Java 21 |
| **Frameworks** | Spring Boot 3.4.x, Spring Cloud 2024.0.x |
| **Service Discovery** | HashiCorp Consul (Discovery + Health Checks + Dashboard on port 8500) |
| **Message Broker** | Apache Kafka 3.x (KRaft mode, port 9092) |
| **API Gateway** | Spring Cloud Gateway (Port 8080) |
| **Frontend** | React 18, Vite, Tailwind/CSS (Port 5173 / Nginx) |
| **Testing** | JUnit 5 (Concurrency testing, validation, idempotency checks) |
| **Orchestration** | Docker & Docker Compose |

---

## 4. System Topology & Service Breakdown

```
                       +----------------------------------+
                       |   React 18 + Vite Web Client     |
                       |       (Port 5173 / Nginx)        |
                       +----------------+-----------------+
                                        | HTTP REST
                                        v
                       +----------------+-----------------+
                       |    Spring Cloud API Gateway      |
                       |          (Port 8080)             |
                       +-------+--------+---------+-------+
                               |        |         |       |
            +------------------+        |         |       +------------------+
            |                           |         |                          |
            v                           v         v                          v
 +--------------------+       +---------+-------+ |                 +--------+-----------+
 | Inventory Service  |       |  Order Service  | |                 |  Payment Service   |
 |    (Port 8082)     |       |   (Port 8081)   | |                 |    (Port 8083)     |
 | ConcurrentHashMap  |       |ConcurrentHashMap| |                 | ConcurrentHashMap  |
 +---------+----------+       +--------+--------+ |                 +---------+----------+
           |                           |          |                           |
           |                           | Event    |                           |
           |                           v          |                           |
           |                  +--------+--------+ |                           |
           |                  |  Apache Kafka   | |                           |
           |                  |   (Port 9092)   | |                           |
           |                  |  order-created  | |                           |
           |                  +--------+--------+ |                           |
           |                           |          |                           |
           |                           v          v                           |
           |                  +--------+----------+-------+                   |
           |                  |   Notification Service    |                   |
           |                  |        (Port 8084)        |                   |
           |                  |    ConcurrentHashMap      |                   |
           |                  +---------------------------+                   |
           |                                                                  |
           +-----------------------+   +--------------------------------------+
                                   |   |
                                   v   v
                       +-----------+---+------------------+
                       |    HashiCorp Consul Discovery    |
                       |       (Port 8500 Dashboard)     |
                       +----------------------------------+
```

### Microservices Details:

1. **API Gateway (`port 8080`):**
   - Single point of entry for clients (`/api/**`).
   - Handles CORS and dynamic load-balanced routing to services registered with Consul.
2. **Order Service (`port 8081`):**
   - Handles order creation, status lifecycle (`PENDING`, `CONFIRMED`, `PAID`, `CANCELLED`), and `BigDecimal` price calculations.
   - Publishes `OrderCreatedEvent` to Kafka topic `order-created`.
   - Data stored in `ConcurrentHashMap<String, Order>`.
3. **Inventory Service (`port 8082`):**
   - Product catalog management and stock reservations/releases.
   - Provides thread-safe stock locking to prevent race conditions during checkout.
   - Data stored in `ConcurrentHashMap<String, Product>`.
4. **Payment Service (`port 8083`):**
   - Simulates payment transactions.
   - Tracks processed transactions in an idempotency map to ensure repeated requests with the same key do not double-bill.
   - Data stored in `ConcurrentHashMap<String, Payment>`.
5. **Notification Service (`port 8084`):**
   - Listens to Kafka topic `order-created`.
   - Idempotently deduplicates event messages and prepares dispatch alerts.
   - Data stored in `ConcurrentHashMap<String, Notification>`.
6. **Frontend Dashboard (`port 5173`):**
   - Modern React single-page app displaying real-time order, inventory, payment, and notification updates.

---

## 5. End-to-End Execution Flow

1. **Browsing:** Frontend loads catalog from `inventory-service` via API Gateway.
2. **Order Creation:** Client sends `POST /api/orders` to Gateway, which routes to `order-service` via Consul discovery.
3. **In-Memory Order Storage:** `order-service` creates order record in `ConcurrentHashMap`.
4. **Kafka Publishing:** `order-service` emits `OrderCreatedEvent` into Kafka topic `order-created`.
5. **Event Consumption & Deduplication:** `notification-service` consumes event, checks against processed IDs, stores alert in memory.
6. **Real-time Feedback:** Frontend reflects order completion and notification alerts.

---

## 6. Execution & Deployment Methods

* **Docker Compose (Full Stack):**
  Uses `docker-compose.yml` to spin up Consul, Kafka KRaft, all 5 Spring Boot microservices, and React/Nginx.
  ```bash
  docker compose up -d --build
  ```
* **Local Native Execution:**
  Individual services can be built via Maven (`mvn clean test`) and run via `mvn spring-boot:run` alongside `npm run dev` for the frontend.
