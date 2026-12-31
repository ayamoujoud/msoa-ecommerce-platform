---
title: "API Contract — MSOA E-commerce Platform"
subtitle: "Updated after LAB 9 — Resilience and Security"
---

**Course:** Microservice-oriented Architectures — Prof. Zouheir BANOU
**Group:** Master Big Data & Data Science

This contract describes the behaviour of the code in the team repository. Current integration gaps are listed in section 10.

| Service | Port | Owner | Technology |
|---|---|---|---|
| API Gateway | 8080 | Team | Python, FastAPI, service registry |
| Authentication | 8081 | Hiba Ouafi | FastAPI, SQLite, JWT (HS256) |
| Catalog | 8082 | Ouatile Yousra | FastAPI, PostgreSQL, Keycloak JWT (RS256) |
| Inventory | 8083 | Fouzi Hajar | FastAPI, gRPC |
| Orders | 8084 | Hiba Mhada | FastAPI, SQLite, gRPC client |
| Payments | 8085 | Aya Moujoud | FastAPI, PostgreSQL, RabbitMQ, Kafka |
| Shipping | 8086 | Ablou Fatime Zahera | FastAPI, SQLAlchemy |

# 1. Common conventions

- REST over HTTP, JSON (UTF-8). Dates are ISO 8601, UTC.
- Protected endpoints require `Authorization: Bearer <token>`.
- Identifiers: user = UUID string; product = integer; order = string (`order-<8 hex>`); payment = string (`pay-<12 hex>`); shipment = UUID string.
- Status codes: 200, 201, 400 (invalid request), 401 (not authenticated), 403 (not allowed), 404, 409 (conflict), 422 (validation), 500/502/503.

| Service | Error body |
|---|---|
| Authentication, Shipping | `{"message": string}` |
| Catalog, Inventory | `{"detail": string}` |
| Orders, Payments | `{"error": string, "message": string}` |

# 2. API Gateway

- Route: `/{service}/{path}`, where `{service}` is `auth`, `catalog`, `inventory`, `orders`, `payments` or `shipping`. Example: `/payments/api/payments`.
- The `Authorization` header is forwarded. Each service is responsible for its own checks.
- Errors: 404 unknown route, 503 service not registered or unreachable.

| Method and path | Purpose |
|---|---|
| `POST /registry/register` | Register `{name, address}` (201 new, 200 updated) |
| `GET /registry/services` | List services |
| `GET /registry/services/{name}` | Get one service |
| `DELETE /registry/services/{name}` | Remove a service |

# 3. Authentication

| Method and path | Body | Success |
|---|---|---|
| `POST /api/auth/register` | `{name, email, password (min. 8)}` | 201 User |
| `POST /api/auth/login` | `{email, password}` | 200 `{user, token}` |
| `GET /api/auth/me` | token required | 200 User |
| `POST /api/auth/logout` | token optional | 200 `{success: true}` |
| `GET /` | — | 200 status |

**User:** `{id, name, email, role}`. New accounts are `CUSTOMER`.

**Token:** HS256, 8 hours by default, claims `sub`, `jti`, `iat`, `exp`.

Errors: 400 name required, 401 bad credentials or invalid/revoked token, 409 e-mail already registered, 422.

# 4. Catalog

Tokens are issued by Keycloak (realm `msoa-shop`, audience `catalog-api`).

| Method and path | Access | Success |
|---|---|---|
| `GET /products`, `GET /products/{id}` | Public | 200, price as number |
| `GET /v2/products`, `GET /v2/products/{id}` | Public | 200, price as `{amount, currency}`; `?currency=MAD, EUR or USD` |
| `POST /products/{id}/consultations` | Authenticated | 200 event published |
| `PATCH /products/{id}/price` `{price}` | Role `admin` | 200 Product |
| `POST /products` `{name, category, price, description, image}` | Scope `catalog:create` and role `supplier` or `admin` | 201 Product |
| `PUT /products/{id}` `{name, category, description, image}` | Scope `catalog:update`; supplier owns the product, or `admin` | 200 Product |

**Product:** `{id, name, category, price, image, description}`.

# 5. Inventory

| Method and path | Success |
|---|---|
| `GET /api/inventory/{productId}` | `{productId, stock}` |
| `POST /api/inventory/check` | `{available: boolean}` |
| `POST /api/inventory/reserve` | `{success: true, message}` |
| `POST /api/inventory/release` | `{success: true, message}` |
| `GET /` | `{message}` |

Body of the POST endpoints: `{"items": [{"productId": 1, "quantity": 2}]}`. Reservations are atomic.

Errors: 400 insufficient available or reserved stock, 404 unknown product, 422.

Orders calls Inventory through gRPC (`inventory.proto`).

# 6. Orders

| Method and path | Body / parameter | Success |
|---|---|---|
| `POST /api/orders` | `{userId, customer: {name, address, city}, items: [{productId, quantity}]}` | 201 Order |
| `GET /api/orders` | `?userId=` (required) | 200 array |
| `GET /api/orders/{orderId}` | — | 200 Order |
| `PATCH /api/orders/{orderId}/status` | `{status}` | 200 Order |
| `POST /api/orders/{orderId}/cancel` | — | 200 Order |
| `GET /health` | — | 200 status |

**Order:** `{id, userId, customer, shippingAddress, items: [{productId, name, quantity, price}], total, status, createdAt}`.

**Lifecycle:** `PENDING_PAYMENT → PAID or CANCELLED`; `PAID → SHIPPED or CANCELLED`; `SHIPPED → DELIVERED`.

Errors: 400 invalid request or unknown product, 404 order not found, 409 insufficient stock or invalid transition, 502/503 supplier error.

# 7. Payments

| Method and path | Access | Success |
|---|---|---|
| `GET /health` | Public | `{status: "UP", service: "payments"}` |
| `GET /api/payments` (`?userId=`) | Customer (own), admin, partner `payments:read` | 200 array |
| `GET /api/payments/order/{orderId}` | Customer (own), admin, partner `payments:read` | 200 Payment |
| `POST /api/payments` `{orderId, method}` | Customer (own order), admin | 201 Payment |
| `POST /api/payments/order/{orderId}/refund` | Admin | 200 Payment |

**Payment:** `{id, orderId, userId, amount, method, status, createdAt}`; status `SUCCESS`, `FAILED` or `REFUNDED`.

**Methods:** `CARD`, `PAYPAL`, `CASH_ON_DELIVERY`, `CARD_DECLINED` (returns 201 with status `FAILED`).

**Rules:** `orderId` is a string. The amount comes from Orders. The order must be payable (`PENDING_PAYMENT`, `PENDING` or `CREATED`). Only one successful payment per order. After success, Orders is set to `PAID` and a shipment is requested through RabbitMQ.

Errors: 400 invalid method, 401, 403, 404, 409 already paid or not payable, 422, 500, 502, 503.

**Token checks:** HS256, issuer `auth-service`, claims `sub`, `role`, `iss`, `iat`, `exp`.

**Events (Kafka):** `PaymentSucceeded`, `PaymentFailed`, `PaymentRefunded`. `OrderCancelled` and `ShipmentFailed` trigger a refund.

## 7.1 Partner access (OAuth 2.0 Client Credentials)

`POST http://localhost:9000/oauth/token`, HTTP Basic client authentication, form body `grant_type=client_credentials&scope=payments:read`.

Returns `{access_token, token_type: "Bearer", expires_in: 900, scope}`. Errors: 401 `invalid_client`, 400 `unsupported_grant_type` or `invalid_scope`.

## 7.2 mTLS

NGINX on port 8443 requires a client certificate signed by the internal CA. Refunds are accepted only from CN `orders-service`, and also require an admin token.

# 8. Shipping

| Method and path | Access | Success |
|---|---|---|
| `GET /` | Public | 200 status |
| `GET /api/shipments` | `ADMIN` | 200 array |
| `GET /api/shipments/order/{orderId}` | `ADMIN`, `CUSTOMER` | 200 Shipment |
| `POST /api/shipments` `{orderId, address: {name, address, city}}` | `ADMIN`, `SERVICE` | 201 Shipment |
| `PATCH /api/shipments/{id}/status` `{status}` | `ADMIN`, `CARRIER` | 200 Shipment |

**Shipment:** `{id, orderId, name, address, city, trackingNumber, status, createdAt, updatedAt}`.

**Lifecycle:** `PREPARING → SHIPPED or CANCELLED`; `SHIPPED → IN_TRANSIT → DELIVERED`.

Errors: 400 unknown status or invalid transition, 401, 403, 404, 409 shipment already exists, 422.

# 9. Main flow and dependencies

`Login → Create order → Pay → Shipment → Delivery`

| Customer | Supplier | Purpose |
|---|---|---|
| Orders | Catalog, Inventory | Prices, stock reservation |
| Payments | Orders | Read the order, set it to `PAID` |
| Payments | Shipping (RabbitMQ) | Request a shipment |
| Orders | Shipping | Check or cancel a shipment on cancellation |

# 10. Known integration gaps

1. Authentication tokens have no `role` or `iss` claim, so Payments and Shipping reject them (401).
2. Catalog uses Keycloak (RS256), while Authentication, Payments and Shipping use HS256.
3. Orders and Inventory endpoints do not check any token.
4. Orders calls Shipping without a token, so cancelling a `PAID` order is expected to fail (502).