1. Components to Previous Models

| Component | Lab 1 | Lab 2 | Lab 3 | Lab 4 |
| :--- | :--- | :--- | :--- | :--- |
| WebUI | Displays Theme, Set, Address, Order | UC-01 to UC-04, UC-06, NFR-01, NFR-06 | Customer checkout action (SC-01, SC-05, SC-06) | Customer swimlane (selectData, SendOrder) |
| APIGateway | Routes requests for Customer, Address, Order | NFR-03, NFR-05, NFR-06 | API Gateway (validateSession, SC-01, SC-05, SC-06) | Part of BrickVault System (M1, M2a/b, M3) |
| OrderService | Order, OrderItem, Set, Address (1:0..1 w/ Payment) | REQ-01 to REQ-04, REQ-07 to REQ-09, NFR-07 | OrderService (SC-01 to SC-06) | BrickVault System validation, FORK/JOIN, status updates |
| PaymentService | Payment (1:0..1 w/ Order) | UC-0, REQ-01, REQ-05, REQ-06, NFR-05 | PaymentService (SC-02, SC-03) | BrickVault System webhook & signature verification (M5, M6) |
| TimeoutWorker | Reads Order.created_at and updates Order.status | REQ-07 (15-min timeout, no Payment) | TimeoutWorker (SC-04) | BrickVault System payment timer branch (TimeoutFail) |
| DataAccessLayer | All 7 entities (Theme, Set, Customer, Address, Order, OrderItem, Payment) | REQ-02 to REQ-04, NFR-07 (single transaction) | Database read/write & transaction steps (SC-01 to SC-04, SC-06) | Transactional persistence & status checks |
| PostgreSQL | Relational schema & 3NF invariants | NFR-07 (PostgreSQL 15+), REQ-01, REQ-04 | Database storage (SC-01 to SC-04, SC-06) | Persistent store behind BrickVault System |
| PaymentGateway | External source of Payment outcome | UC-05, REQ-05, REQ-06, NFR-05 | Payment Gateway (SC-02, SC-03) | Payment Gateway swimlane (M4, M5, M6) |

---

2. Interfaces & Dependencies Audit

- Boundary check: Only PaymentGateway sits outside the system boundary; IWebhook enters PaymentService directly (NFR-05), and WebUI never accesses DataAccessLayer or PostgreSQL directly.
- Provided / Required check: Every interface (IRestAPI, IOrderManagement, IWebhook, IRepository, ISqlStorage, IPaymentGateway) has one provider and at least one consumer with no dangling interfaces.
- Top-3 Mismatches & Resolutions:
  1. No direct OrderService <-> PaymentService cycle: Instead of two-way mutual calls, PaymentService invokes IOrderManagement (markOrderPaid / markOrderFailed) while OrderService does not call PaymentService during order creation (matching Lab 3 SC-01 – SC-03 and Lab 2 REQ-05 – REQ-07).
  2. Separation of TimeoutWorker polling vs. OrderService state transition: In Lab 3 SC-04, polling and expiration were grouped under OrderService; in Lab 5 TimeoutWorker is an explicit background component depending on IOrderManagement and IRepository to execute REQ-07.
  3. Catalog/Address/Repeat-Order (UC-01, UC-03, UC-04, UC-06) routing: Lab 2 lists these use cases in scope/uncovered-in-depth, while Lab 3/4 focused on UC-02 checkout/payment; Lab 5 routes all client calls cleanly through IRestAPI (APIGateway) without inventing unmodeled microservices.
