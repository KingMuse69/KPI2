1. Components to Previous Models

| Component | Lab 1 | Lab 2 | Lab 3 | Lab 4 |
| :--- | :--- | :--- | :--- | :--- |
| WebUI | Displays Theme, Set, Address, Order | UC-01..UC-04, UC-06, NFR-01, NFR-06 | Customer checkout action (SC-01, SC-05, SC-06) | Customer swimlane (SelectSets, SelectAddr, SendOrder) |
| APIGateway | Routes requests for Customer, Address, Order | NFR-03, NFR-05, NFR-06 | API Gateway (validateToken, SC-01, SC-05, SC-06) | Part of BrickVault System (M1, M2a/b, M3) |
| OrderService | Order, OrderItem, Set, Address (1:0..1 w/ Payment) | UC-03, UC-06, REQ-01 to REQ-04, REQ-07 to REQ-09, NFR-07 | OrderService (SC-01 to SC-06) | BrickVault System validation (ValidateItems, ValidateAddr), order creation (CreateOrder to Send201), status updates |
| PaymentService | Payment (1:0..1 w/ Order) | UC-05, REQ-01, REQ-05, REQ-06, NFR-05 | PaymentService (SC-02, SC-03) | BrickVault System webhook & signature verification (M5, M6) |
| TimeoutWorker | Order.created_at and Order.status (accessed through OrderService) | REQ-07 (15-min timeout, no Payment) | TimeoutWorker (SC-04) | BrickVault System payment timer branch (TimeoutFail) |
| CatalogService | Theme, Set | UC-01, UC-04 (not described in depth in Lab 2) | not described in depth (Lab 3 covers UC-02 only) | outside the checkout process |
| DataAccessLayer | All 7 entities (Theme, Set, Customer, Address, Order, OrderItem, Payment) | REQ-02 to REQ-04, NFR-07 (single transaction) | Database read/write & transaction steps (SC-01 to SC-04, SC-06) | Transactional persistence & status checks |
| PostgreSQL | Relational schema & 3NF invariants | NFR-07 (PostgreSQL 15+), REQ-01, REQ-04 | Database storage (SC-01 to SC-04, SC-06) | Persistent store behind BrickVault System |
| PaymentGateway | External source of Payment outcome | UC-05, REQ-05, REQ-06, NFR-05 | Payment Gateway (SC-02, SC-03) | Payment Gateway swimlane (M4, M5, M6) |

---

2. Interfaces & Dependencies Audit

- Boundary check: Only PaymentGateway sits outside the system boundary; IWebhook enters PaymentService directly (NFR-05), and WebUI never accesses DataAccessLayer or PostgreSQL directly.
- Provided / Required check: Every interface (IRestAPI, IOrderManagement, ICatalog, IWebhook, IRepository, ISqlStorage) has one provider and at least one consumer with no dangling interfaces.
- Top-3 Mismatches & Resolutions:
  - Outbound call PaymentService → PaymentGateway (IPaymentGateway) had no counterpart in Lab 3/4. There the Customer pays on the gateway page (Lab 4 M4) and BrickVault only receives the webhook (M5).
    - Fix: the dependency and the interface were removed; the assumption is documented in spec.md section 6.
  - IRestAPI promised UC-01, UC-03, UC-04, UC-06, but nothing provided them (entity Theme had no owner).
    - Fix: CatalogService (ICatalog, Theme / Set) was added; address operations were assigned to OrderService, which already owns Address in Lab 3; UC-06 reuses createOrder.
  - Interface contracts and one dependency differed from Lab 3/4. The webhook had amount and succeeded (Lab 3/4: status = success / declined, no amount); IOrderManagement used markOrderFailed / expireOrder instead of markOrderPaymentFailed / cancelExpiredOrders and lacked getOrderForPayment; the gateway used validateSession instead of validateToken; TimeoutWorker also depended on IRepository, while in Lab 3 SC-04 it only calls OrderService.
    - Fix: names aligned with Lab 3, the extra dependency removed.

---

3. Interfaces to Lab 3 and 4 Messages

| Interface | Provider | Consumers | Lab 3 / Lab 4 counterpart |
| :--- | :--- | :--- | :--- |
| IRestAPI | APIGateway | WebUI | submitOrder (SC-01, SC-05, SC-06), M1, M2a/b, M3 |
| IOrderManagement | OrderService | APIGateway, PaymentService, TimeoutWorker | createOrder, getOrderForPayment, markOrderPaid, markOrderPaymentFailed, cancelExpiredOrders |
| ICatalog | CatalogService | APIGateway | none (UC-01, UC-04 are not described in depth) |
| IWebhook | PaymentService | PaymentGateway | paymentWebhook (SC-02, SC-03, M5, M6a/b/c) |
| IRepository | DataAccessLayer | OrderService, PaymentService, CatalogService | Database calls (insertOrder, insertPayment, findSetById, ...) |
| ISqlStorage | PostgreSQL | DataAccessLayer | transactions (beginTransaction, commitTransactio |
