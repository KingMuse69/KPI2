 ## 1. System Boundary and Context
- Inside System Boundary: Web UI, Backend (APIGateway, OrderService, PaymentService, CatalogService, TimeoutWorker), and Data layer (DataAccessLayer, PostgreSQL) running on Node.js 20+ LTS and PostgreSQL 15+ (NFR-07) over HTTPS / TLS 1.3 (NFR-05).
- Outside System Boundary: PaymentGateway (external payment provider from UC-05 in Lab 2 and Lab 3/4).
- Boundary Crossings:
	- Guest, Customer and Catalog Administrator interact with WebUI (IRestAPI via APIGateway in Ukrainian, NFR-06).
	- Customer pays on the PaymentGateway payment page (Lab 4 M4, initiatePayment); this crossing does not pass through BrickVault components.
	- PaymentGateway sends asynchronous signed webhooks to PaymentService (IWebhook with HMAC-SHA256 verification, NFR-05, bypassing APIGateway as in Lab 3/4); BrickVault does not call the gateway, because Lab 3/4 contain no such message.
	- No external actor accesses DataAccessLayer or PostgreSQL directly.

---
## 2. Modules (Components)
Presentation & Gateway
- C-01 WebUI [Presentation]: Browser/mobile SPA (NFR-01, NFR-06) for browsing themes/sets (UC-01), managing saved addresses (UC-03), managing catalog (UC-04), and placing orders (UC-02, UC-06).
- C-02 APIGateway [API / Gateway]: Single entry point routing HTTPS requests, validating session/auth tokens, enforcing load limits (up to 10 RPS normal / 80 RPS peak, HTTP 429 above 80 RPS per NFR-03), and forwarding calls to domain services.
Domain Services & Background Worker
- C-03 OrderService [Service]: Validates order items (REQ-08) and address ownership (REQ-09), creates Order and OrderItem records in one transaction (REQ-02, REQ-03, NFR-07), calculates order total (REQ-04), and updates Order.status (pending_payment, paid, payment_failed per REQ-01). Also manages the Customer's saved Address records (UC-03) and reuses createOrder for repeat orders (UC-06).
- C-04 PaymentService [Service]: Verifies webhook HMAC-SHA256 signatures (NFR-05, HTTP 401 on invalid signature), enforces idempotency (Order.status == 'pending_payment'), creates Payment records (succeeded per REQ-05, failed per REQ-06), and coordinates order status transitions via OrderService.
- C-05 TimeoutWorker [Background Worker]: Every 60 seconds (Lab 3 SC-04) calls OrderService.cancelExpiredOrders for pending_payment orders older than 15 minutes (REQ-07) without creating a Payment; it has no direct database access.
- C-08 CatalogService [Service]: Serves the catalog: browsing and searching Theme / Set (UC-01) and creating/editing themes, sets and prices for the Catalog Administrator (UC-04). Lab 2 lists these use cases as not described in depth, so they are not detailed in Lab 3/4.
Data Access & Database
- C-06 DataAccessLayer [Data Access]: Repositories and transaction boundaries (BEGIN / COMMIT per NFR-07) for Theme, Set, Customer, Address, Order, OrderItem, and Payment (Lab 1).
- C-07 PostgreSQL [Database]: Relational store (NFR-07) persisting all 7 entities from Lab 1 (1:0..1 relation between Order and Payment; derived order total instead of persisted total_amount per REQ-04).

---
## 3. External Integrations
- X-01 PaymentGateway [External System]: External payment service (UC-05) that processes customer payments on its own payment page (Lab 4 M4) and delivers asynchronous HMAC-SHA256-signed webhooks (success / declined) to PaymentService.

---
## 4. Interfaces
- IRestAPI (provided by APIGateway, required by WebUI): order creation (POST /orders), catalog/address/repeat-order requests (UC-01–UC-04, UC-06; Lab 3 SC-01, SC-05, SC-06).
- IOrderManagement (provided by OrderService, required by APIGateway, PaymentService, TimeoutWorker): createOrder, getOrderForPayment, markOrderPaid, markOrderPaymentFailed, cancelExpiredOrders, address operations for UC-03 (Lab 3 SC-01–SC-06, Lab 4).
- IWebhook (provided by PaymentService, required by PaymentGateway): handlePaymentWebhook(orderId, status, signature) returning 200 OK or 401 Unauthorized (Lab 2 NFR-05, Lab 3 SC-02–SC-03, Lab 4).
- IRepository (provided by DataAccessLayer, required by OrderService, PaymentService, CatalogService): transactional CRUD and queries for Theme, Set, Address, Order, OrderItem, and Payment (Lab 1, Lab 3, Lab 4).
- ISqlStorage (provided by PostgreSQL, required by DataAccessLayer): SQL transactions and relational storage for Lab 1 entities (NFR-07).
- ICatalog (provided by CatalogService, required by APIGateway): browse and search Theme / Set (UC-01), manage themes and sets (UC-04).

Ports (external entry points, shown on BackendandInterfaces.puml):
- APIGateway port "HTTPS (TLS 1.3)": the only entry for WebUI traffic; exposes IRestAPI (NFR-05).
- PaymentService port "Webhook (HMAC-SHA256)": the only entry for PaymentGateway; exposes IWebhook (NFR-05).

---
## 5. Dependencies (Consumer -> Provider)
- WebUI -> IRestAPI (APIGateway)
- APIGateway -> IOrderManagement (OrderService)
- APIGateway -> ICatalog (CatalogService)
- CatalogService -> IRepository (DataAccessLayer)
- OrderService -> IRepository (DataAccessLayer)
- PaymentService -> IOrderManagement (OrderService)
- PaymentService -> IRepository (DataAccessLayer)
- PaymentGateway -> IWebhook (PaymentService)
- TimeoutWorker -> IOrderManagement (OrderService)
- DataAccessLayer -> ISqlStorage (PostgreSQL)

---
## 6. Some Assumptions
- No call from PaymentService to PaymentGateway is modeled: in Lab 3/4 the Customer pays on the gateway page (M4) and BrickVault only receives the webhook. How the gateway learns the order amount is not modeled in Lab 1–4; if needed later, it would be a new interface and a new Lab 3/4 message.
- Registration and authentication are out of scope (Lab 2); APIGateway only validates the token (validateToken) and extracts the customerId.

---

## 7. Intent & Acceptance Criteria

Intent: design the component-level architecture (C-01 to C-08 and the external system X-01) for the LEGO BrickVault store, so that it will:
1. cover the order and payment lifecycle (Lab 1-4);
2. isolate data access through DataAccessLayer to PostgreSQL;
3. handle the asynchronous entry point (the payment webhook) securely (NFR-05).

Acceptance criteria:
- The main scenario (order creation, payment, decline, timeout, rejected requests) is traced from start to end: REQ-01 to REQ-09, SC-01 to SC-06, Lab 3 diagrams, Lab 4 steps, components C-02, C-03, C-04, C-05 and X-01.
- The boundary is clear and there is only one external system, PaymentGateway.
- All 6 interfaces (IRestAPI, IOrderManagement, ICatalog, IWebhook, IRepository, ISqlStorage) have a provided side and a required side, with no dangling interfaces.
- The webhook route (directly to PaymentService, signature check there) is the same in Lab 2 NFR-05, Lab 3 SC-02 / SC-03, Lab 4 M5 and the architecture.
- spec.md, traceability.md, BackendandInterfaces.puml and contextAndSystemBoundary.puml name the same components and interfaces.
