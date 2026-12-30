# Payments API (port 8085)

| Method and path | Access |
|---|---|
| GET /health | Public |
| GET /api/payments | Customer (own), admin, partner with payments:read |
| GET /api/payments/order/{orderId} | Customer (own), admin, partner with payments:read |
| POST /api/payments | Customer (own order), admin |
| POST /api/payments/order/{orderId}/refund | Admin |

POST /api/payments body: {"orderId": "order-1", "method": "CARD"}

Protected endpoints require: Authorization: Bearer <token>

Errors: {"error": "...", "message": "..."}
