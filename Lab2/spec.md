## 1. Actors and goals
- Guest: This dude is an unauthenticated visitor — browses catalog by Theme, searches Set by title/set_number, viewes piece_count and price.
- Customer (inherits Guest): he is a registered buyer — manages Address, places Order with OrderItem, pays orders and repeats past orders.
- Catalog Administrator: He is a store manager — creates/edits Theme and Set, as well as updates prices.
- Payment Gateway (external system): reports final payment result (whether it's a success or declined) to the store.
(important note: BrickVault system, delivery, and email services are not actors.)

---

## 2. Use cases
| ID | Use case | Actor |
| :--- | :--- | :--- |
| UC-01 | Browse catalog and sets | Guest, Customer |
| UC-02 | Place and pay for an order | Customer |
| UC-03 | Manage delivery addresses | Customer |
| UC-04 | Manage themes and sets catalog | Catalog Administrator |
| UC-05 | Report payment result | Payment Gateway |
| UC-06 | Repeat a previous order | Customer |

-  Relations: UC-06 «include» UC-02. UC-05 is initiated externally by Payment Gateway after checkout, so it is not an «include» inside UC-02. No «extend» use cases are modeled because discounts, automatic refunds, and order cancellations are out of scope, and retry after payment_failed creates a new order (UC-06).
Precondition for UC-02: Customer is authenticated and has at least one saved Address (UC-03). UC-02 is detailed below.

---

## 3. Out of Scope
- Automatic refunds; promo codes, bonuses, and gift certificates; stock levels; parcel tracking; persistent cart between sessions (selection exists only at checkout); paying again for the same order after payment_failed (requires a new order via UC-06); order cancellation / cancelled status; late payment confirmation after timeout (manual review); registration/login flows.

---

## 4. UC-02 Scenarios (Gherkin)
```gherkin
Feature: Place and pay for an order of LEGO sets

  Background:
    Given customer "Maria" is logged in with saved address "Kyiv, Khreshchatyk St., 1"
    And catalog set "X-Wing Starfighter" has Set.price = 2500.00

  Scenario: SC-01 Order is created successfully
    Given "Maria" selects "X-Wing Starfighter" (quantity = 1)
    When she confirms order to "Kyiv, Khreshchatyk St., 1"
    Then system creates Order (pending_payment) and OrderItem (quantity = 1, unit_price = 2500.00)
    And order total = 2500.00

  Scenario: SC-02 Order is paid successfully
    Given Order (pending_payment, total 2500.00)
    When Payment Gateway confirms success
    Then system creates Payment (succeeded, amount 2500.00)
    And sets Order status to paid

  Scenario: SC-03 Payment gateway declines the payment
    Given Order (pending_payment, total 2500.00)
    When Payment Gateway reports declined
    Then system creates Payment (failed, amount 2500.00)
    And sets Order status to payment_failed

  Scenario: SC-04 Payment wait timeout
    Given Order (pending_payment) with no payment result
    When 15 minutes pass since the Order was created
    Then Order status becomes payment_failed
    And no Payment is created

  Scenario: SC-05 Attempt to place an order without any sets
    Given no set is selected
    When "Maria" confirms order
    Then system rejects with "Оберіть принаймні один набір"
    And creates no Order, OrderItem, or Payment

  Scenario: SC-06 Attempt to place an order with another customer's address
    Given set selected (quantity = 1)
    And address_id = 42 belongs to another customer
    When "Maria" confirms order to address_id = 42
    Then system rejects with "Оберіть власну адресу доставки"
    And creates no Order, OrderItem, or Payment
```

---

## 5. EARS Requirements
- REQ-01 (ubiquitous): System SHALL allow only pending_payment, paid, payment_failed for Order.status.
- REQ-02 (event-driven): WHEN customer confirms order with ≥1 set (quantity ≥ 1) and own Address, system SHALL create Order (pending_payment) and one OrderItem per set.
- REQ-03 (event-driven): WHEN creating OrderItem, system SHALL store current Set.price in OrderItem.unit_price; later Set.price changes SHALL NOT alter existing OrderItem.unit_price.
- REQ-04 (ubiquitous): System SHALL calculate order total as sum(OrderItem.quantity * OrderItem.unit_price) rounded to 2 decimals and SHALL NOT store it in Order.
- REQ-05 (event-driven): WHEN Payment Gateway confirms payment for pending_payment order, system SHALL create Payment (succeeded, amount = order total) and set Order status to paid.
- REQ-06 (event-driven): WHEN Payment Gateway reports declined for pending_payment order, system SHALL create Payment (failed, amount = order total) and set Order status to payment_failed.
- REQ-07 (unwanted): IF no payment result arrives within 15 minutes of creating pending_payment Order, THEN system SHALL set Order status to payment_failed and SHALL NOT create Payment.
- REQ-08 (unwanted): IF customer confirms order with no selected set, THEN system SHALL reject with "Оберіть принаймні один набір" and create no Order, OrderItem, or Payment.
- REQ-09 (unwanted): IF Address does not belong to ordering customer, THEN system SHALL reject with "Оберіть власну адресу доставки" and create no Order, OrderItem, or Payment.

---

## 6. Non-Functional Requirements (NFR)
- NFR-01: Web UI SHALL work in Chrome, Firefox, Edge (120+), Safari (17+) on 1280×720..2560×1440 and mobile/tablets (Android 11+, iOS 16+, width ≥360 px).
- NFR-02: System SHALL support up to 10,000 registered customers and up to 500 concurrent sessions with ≥99.5% monthly availability; above 500 concurrent sessions, new sessions SHALL be queued or rejected with HTTP 503 without dropping active transactions.
- NFR-03: Order service SHALL handle 10 RPS normal and up to 80 RPS peak; above 80 RPS it SHALL return HTTP 429.
- NFR-04: Measured server-side over a rolling 5-minute window on ≥100 requests, p95 response time for order creation and payment webhook handling SHALL NOT exceed 400 ms (≤10 RPS) and 1000 ms (≤80 RPS).
- NFR-05: Traffic SHALL use HTTPS (TLS 1.3); payment webhooks SHALL pass HMAC-SHA256 verification or return HTTP 401 without changing Order/Payment; only owner accesses own orders/addresses.
- NFR-06: Checkout UI and 100% of error messages SHALL be in Ukrainian.
- NFR-07: Backend SHALL run on Node.js 20+ LTS with PostgreSQL 15+; creating Order and all its OrderItem rows SHALL execute in a single transaction.

---

## 7. Traceability Matrix & Uncovered Use Cases
| REQ | UC | Scenarios |
| :--- | :--- | :--- |
| REQ-01 | UC-02, UC-05 | SC-01, SC-02, SC-03, SC-04 |
| REQ-02, REQ-03 | UC-02 | SC-01 |
| REQ-04 | UC-02, UC-05 | SC-01, SC-02 |
| REQ-05 | UC-02, UC-05 | SC-02 |
| REQ-06 | UC-02, UC-05 | SC-03 |
| REQ-07 | UC-02 | SC-04 |
| REQ-08 | UC-02 | SC-05 |
| REQ-09 | UC-02 | SC-06 |
Uncovered in depth: UC-01 & UC-04 (this specific lab requires only one deep UC: UC-02), UC-03 (precondition ONLY), UC-06 (reuses UC-02 via «include»).

## 8. Audit & Acceptance Criteria
- Top-3 mismatches with Lab 1 ER (Theme, Set, Customer, Address, Order, OrderItem, Payment, 1:0..1 payment link):
	- (1) gift certificates (UC-07) moved to Out of Scope and removed from diagram (6526f73, c6179da); 
	- (2) non-existent "cart" replaced with selected sets (quantity ≥ 1) across Out of Scope, EARS, and Gherkin (6526f73, ac28397, ad5fe20); 
	- (3) ambiguous payment rule split into declined (creates failed Payment) vs. 15-min timeout (payment_failed, no Payment, 1:0..1 kept, retry = new order, ac28397).

Acceptance Criteria:
- UC-02 has 6 single-trigger scenarios (SC-01 to SC-06); 
- REQ-01 to REQ-09 and NFR-01 to NFR-07 have explicit testable limits/messages; matrix is M:N; model aligns with Lab 1 ER and useCaseDiagram.puml / Fixed_Diagram_Lab2.png. 
