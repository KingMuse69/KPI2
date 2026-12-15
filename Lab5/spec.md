 1. System Boundary and Context
- Inside System Boundary: Web UI, Backend (APIGateway, OrderService, PaymentService, TimeoutWorker), and Data layer (DataAccessLayer, PostgreSQL) running on Node.js 20+ LTS and PostgreSQL 15+ (NFR-07) over HTTPS / TLS 1.3 (NFR-05).
- Outside System Boundary: PaymentGateway (external payment provider from UC-05 in Lab 2 and Lab 3/4).
- Boundary Crossings:
  - Customer interacts with WebUI (IRestAPI via APIGateway in Ukrainian, NFR-06).
  - PaymentService calls PaymentGateway (IPaymentGateway) and receives asynchronous signed webhooks (IWebhook with HMAC-SHA256 verification, NFR-05, bypassing APIGateway as in Lab 3/4).
  - No external actor accesses DataAccessLayer or PostgreSQL directly.

---

 2. Modules (Components)

 Presentation & Gateway
- C-01 WebUI [Presentation]: Browser/mobile SPA (NFR-01, NFR-06) for browsing themes/sets (UC-01), managing saved addresses (UC-03), managing catalog (UC-04), and placing orders (UC-02, UC-06).
- C-02 APIGateway [API / Gateway]: Single entry point routing HTTPS requests, validating session/auth tokens, enforcing load limits (up to 10 RPS normal / 80 RPS peak, HTTP 429 above 80 RPS per NFR-03), and forwarding calls to domain services.

 Domain Services & Background Worker
- C-03 OrderService [Service]: Validates order items (REQ-08) and address ownership (REQ-09), creates Order and OrderItem records in one transaction (REQ-02, REQ-03, NFR-07), calculates order total (REQ-04), and updates Order.status (pending_payment, paid, payment_failed per REQ-01).
- C-04 PaymentService [Service]: Verifies webhook HMAC-SHA256 signatures (NFR-05, HTTP 401 on invalid signature), enforces idempotency (Order.status == 'pending_payment'), creates Payment records (succeeded per REQ-05, failed per REQ-06), and coordinates order status transitions via OrderService.
- C-05 TimeoutWorker [Background Worker]: Periodically scans for pending_payment orders older than 15 minutes (REQ-07, SC-04) and triggers expiration via OrderService without creating a Payment.

 Data Access & Database
- C-06 DataAccessLayer [Data Access]: Repositories and transaction boundaries (BEGIN / COMMIT per NFR-07) for Theme, Set, Customer, Address, Order, OrderItem, and Payment (Lab 1).
- C-07 PostgreSQL [Database]: Relational store (NFR-07) persisting all 7 entities from Lab 1 (1:0..1 relation between Order and Payment; derived order total instead of persisted total_amount per REQ-04).

---

 3. External Integrations
- X-01 PaymentGateway [External System]: External payment service (UC-05) that processes customer payments and delivers asynchronous HMAC-SHA256-signed webhooks (succeeded / declined) to PaymentService.

---

 4. Interfaces
- IRestAPI (provided by APIGateway, required by WebUI): order creation (POST /orders), catalog/address/repeat-order requests (UC-01 – UC-04, UC-06; Lab 3 SC-01, SC-05, SC-06).
- IOrderManagement (provided by OrderService, required by APIGateway, PaymentService, TimeoutWorker): createOrder, markOrderPaid, markOrderFailed, expireOrder (Lab 3 SC-01 – SC-06, Lab 4).
- IWebhook (provided by PaymentService, required by PaymentGateway): handlePaymentWebhook(orderId, status, amount, signature) returning 200 OK or 401 Unauthorized (Lab 2 NFR-05, Lab 3 SC-02 – SC-03, Lab 4).
- IRepository (provided by DataAccessLayer, required by OrderService, PaymentService, TimeoutWorker): transactional CRUD and queries for Address, Set, Order, OrderItem, and Payment (Lab 1, Lab 3, Lab 4).
- ISqlStorage (provided by PostgreSQL, required by DataAccessLayer): SQL transactions and relational storage for Lab 1 entities (NFR-07).
- IPaymentGateway (provided by PaymentGateway, required by PaymentService): external payment processing and webhook dispatch (UC-05, Lab 4).

---

 5. Dependencies (Consumer → Provider)
- WebUI -> IRestAPI (APIGateway)
- APIGateway -> IOrderManagement (OrderService)
- OrderService -> IRepository (DataAccessLayer)
- PaymentService -> IOrderManagement (OrderService)
- PaymentService -> IRepository (DataAccessLayer)
- PaymentService -> IPaymentGateway (PaymentGateway)
- PaymentGateway -> IWebhook (PaymentService)
- TimeoutWorker -> IOrderManagement (OrderService)
- TimeoutWorker -> IRepository (DataAccessLayer)
- DataAccessLayer -> ISqlStorage (PostgreSQL)
