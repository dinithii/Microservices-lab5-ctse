# Microservices Lab — SE4010 CTSE

A complete microservices system built with **Node.js + Express** and **NGINX API Gateway**, containerised with **Docker**.

## Architecture

```
Client (Postman / Browser)
        ↓ HTTP Requests
┌─────────────────────────────┐
│     API Gateway :8080       │
│  /items  /orders  /payments │
└──────┬──────────┬───────────┘
       ↓          ↓          ↓
  Item :8081  Order :8082  Payment :8083
  (Node.js)   (Node.js)    (Node.js)
```

## Services

| Service         | Technology        | Port |
|-----------------|-------------------|------|
| Item Service    | Node.js + Express | 8081 |
| Order Service   | Node.js + Express | 8082 |
| Payment Service | Node.js + Express | 8083 |
| API Gateway     | NGINX             | 8080 |

---

## How to Run

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

### 1. Build and start all containers

```bash
# From the project root (where docker-compose.yml lives)
docker-compose up --build
```

### 2. Run in background (detached mode)

```bash
docker-compose up --build -d
```

### 3. Check running containers

```bash
docker ps
```

### 4. View logs for a specific service

```bash
docker-compose logs item-service
docker-compose logs order-service
docker-compose logs payment-service
docker-compose logs api-gateway
```

### 5. Stop all containers

```bash
docker-compose down
```

---

## API Endpoints (via Gateway on port 8080)

All requests go through `http://localhost:8080`

### Item Service

| Method | Endpoint      | Description        |
|--------|---------------|--------------------|
| GET    | /items        | Get all items      |
| POST   | /items        | Create a new item  |
| GET    | /items/{id}   | Get item by ID     |

### Order Service

| Method | Endpoint      | Description        |
|--------|---------------|--------------------|
| GET    | /orders       | Get all orders     |
| POST   | /orders       | Place a new order  |
| GET    | /orders/{id}  | Get order by ID    |

### Payment Service

| Method | Endpoint           | Description            |
|--------|--------------------|------------------------|
| GET    | /payments          | Get all payments       |
| POST   | /payments/process  | Process a payment      |
| GET    | /payments/{id}     | Get payment by ID      |

---

## Sample Requests (Postman)

### POST /items
```json
{
  "name": "Headphones"
}
```

### POST /orders
```json
{
  "item": "Laptop",
  "quantity": 2,
  "customerId": "C001"
}
```

### POST /payments/process
```json
{
  "orderId": 1,
  "amount": 1299.99,
  "method": "CARD"
}
```

---

## Testing with Postman

1. Start Docker containers: `docker-compose up --build`
2. Open **Postman** and create a new Collection called **"Microservices Lab"**
3. Add requests using the base URL `http://localhost:8080`
4. Test all endpoints listed above
5. Verify the API Gateway correctly routes each request to the correct service
