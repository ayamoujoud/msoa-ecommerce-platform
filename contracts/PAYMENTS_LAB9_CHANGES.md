# Payments: changes since the Lab 3 contract

These rules replace the Payments parts of API_CONTRACT.md.

- Database: PostgreSQL (instead of SQLite).
- Payments validates the JWT itself. All endpoints except GET /health require: Authorization: Bearer <token>
- Customers see and pay only their own orders. Admins can access all.
- External accountant: OAuth 2.0 Client Credentials, scope payments:read (read only).
- New endpoint: POST /api/payments/order/{orderId}/refund (admin only).
- New payment status: REFUNDED.
- New errors: 401 (missing, invalid or expired token), 403 (not allowed).
