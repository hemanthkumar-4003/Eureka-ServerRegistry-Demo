# Eureka Service Discovery - Demo

A Spring Cloud Netflix Eureka setup demonstrating service registration and discovery across microservices.

---


## Projects

| Project | Port | Role |
|---|---|---|
| `eureka-server-demo` | `8008` | Service Registry (Eureka Server) |
| `order-service` | `8081` | Eureka Client — fetches order + payment details |
| `payment-service` | `8082` | Eureka Client — processes and returns payment info |

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│             Eureka Server (:8008)               │
│           http://localhost:8008/server          │
│  ┌────────────────────────────────────────────┐ │
│  │  order-service   → localhost:8081          │ │
│  │  payment-service → localhost:8082          │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
              ▲ register & heartbeat
              │
     ┌────────┴──────────────┐
     │                       │
┌────┴──────────┐   ┌────────┴────────┐
│ order-service │──▶│ payment-service │
│   (:8081)     │   │   (:8082)       │
└───────────────┘   └─────────────────┘
  fetches order &     returns payment
  payment details     details by orderId
```

`order-service` calls `payment-service` internally via Eureka — no hardcoded host/port.

---

## Prerequisites

- Java 17+
- Maven 3.8+

---

## Running the Projects

### 1. Start Eureka Server

```bash
cd eureka-server-demo
./mvnw spring-boot:run
```

Dashboard: http://localhost:8008/server

### 2. Start Payment Service

```bash
cd payment-service
./mvnw spring-boot:run
```

### 3. Start Order Service

```bash
cd order-service
./mvnw spring-boot:run
```

Once started, both `ORDER-SERVICE` and `PAYMENT-SERVICE` will appear on the Eureka dashboard.

---

## Eureka Server Configuration

**`application.properties`**
```properties
spring.application.name=eureka-server-demo
server.port=8008
server.servlet.context-path=/server

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false

# Prevents peer replication error (Connection refused: localhost:8761)
eureka.client.service-url.defaultZone=http://localhost:8008/server/eureka/
```

- `register-with-eureka=false` — server does not register itself as a client
- `fetch-registry=false` — server does not fetch registry from peers
- `defaultZone` pointing to itself — stops Eureka from trying to replicate to the default peer at `localhost:8761`

---

## Order Service

### Configuration

```properties
spring.application.name=order-service
server.port=8081
eureka.client.service-url.defaultZone=http://localhost:8008/server/eureka/
```

### Endpoints

| Method | URL | Description |
|---|---|---|
| `GET` | `/orders/{orderId}` | Get order details along with payment status |

### Example Request

```bash
curl http://localhost:8081/orders/ORD-001
```

### Example Response

```json
{
  "orderId": "ORD-001",
  "item": "Laptop",
  "totalAmount": 99.99,
  "payment": {
    "paymentId": "e3d7a1bc-...",
    "orderId": "ORD-001",
    "amount": 99.99,
    "status": "SUCCESS"
  }
}
```

### How Order Service Calls Payment Service

`order-service` uses a `@LoadBalanced` RestTemplate — Eureka resolves `payment-service` by name.

```java
@Bean
@LoadBalanced
public RestTemplate restTemplate() {
    return new RestTemplate();
}

// Eureka resolves "payment-service" → localhost:8082 automatically
Payment payment = restTemplate.getForObject(
    "http://payment-service/payments/" + orderId, Payment.class
);
```

---

## Payment Service

### Configuration

```properties
spring.application.name=payment-service
server.port=8082
eureka.client.service-url.defaultZone=http://localhost:8008/server/eureka/
```

### Endpoints

| Method | URL | Description |
|---|---|---|
| `POST` | `/payments?orderId=ORD-001&amount=99.99` | Process a payment |
| `GET` | `/payments/{orderId}` | Get payment status by order ID |

### Example Requests

```bash
# Process a payment
curl -X POST "http://localhost:8082/payments?orderId=ORD-001&amount=99.99"

# Get payment status
curl http://localhost:8082/payments/ORD-001
```

### Example Response

```json
{
  "paymentId": "e3d7a1bc-...",
  "orderId": "ORD-001",
  "amount": 99.99,
  "status": "SUCCESS"
}
```

---

## Common Issue: `Connection refused: localhost:8761`

**Error:**
```
c.n.e.cluster.ReplicationTaskProcessor : Network level connection to peer localhost; retrying after delay
HttpHostConnectException: Connect to localhost:8761 failed: Connection refused
```

**Cause:** Eureka Server defaults to clustering mode and tries to replicate to a peer at `localhost:8761`.

**Fix:** Add `defaultZone` pointing to itself in `application.properties`:
```properties
eureka.client.service-url.defaultZone=http://localhost:8008/server/eureka/
```

---

## Tech Stack

- Java 17
- Spring Boot 3.2.5
- Spring Cloud 2023.0.1
- Netflix Eureka Server / Client
