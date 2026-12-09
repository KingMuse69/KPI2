1. Actors and goals
- Guest: an unauthenticated visitor of the store.
  - Goals: browse the catalog of LEGO sets by theme (Theme), search sets (Set) by title or number (set_number), see the piece count (piece_count) and the current price (price).
- Customer (generalization: inherits Guest): a registered customer of the store.
  - Goals: manage saved delivery addresses (Address), buy sets (Order with items OrderItem), pay for orders, repeat previous orders.
- Catalog Administrator: a store manager.
  - Goals: create and edit themes (Theme) and sets (Set), update prices.
- Payment Gateway (external system that initiates the interaction itself):
  - Goal: report the final result of a payment (success or failure) to the store.

(Important Note: The BrickVault system is NOT an actor, neither are the delivery and the email services, they are all implementation details and cannot initiate interaction)

2. Use cases

| ID | Use case | Actor |
| :--- | :--- | :--- |
| UC-01 | Browse catalog and sets | Guest, Customer |
| UC-02 | Place and pay for an order | Customer |
| UC-03 | Manage delivery addresses | Customer |
| UC-04 | Manage themes and sets catalog | Catalog Administrator |
| UC-05 | Report payment result | Payment Gateway |
| UC-06 | Repeat a previous order | Customer |

Relationships: UC-02 «include» UC-05 (the payment result is required to complete a purchase);
UC-06 «include» UC-02 (repeating an order is performed as placing a new one).
Precondition of UC-02: the Customer has at least one saved address (created in UC-03).
UC-02 is described specifically in depth.

3. Out of Scope

- Automatic refunds: the data model has no refund entity; if needed, a manager does it manually.
- Promo codes, bonuses and gift certificates: the data model has no discount or balance entities; the cost is calculated only from the set price at the time of purchase.
- Stock levels: the system does not track the number of boxes in the warehouse.
- Parcel tracking: only the delivery address is stored, with no integration with carriers.
- A cart persisted between sessions: the data model has no cart entity; the selection of sets exists only during checkout.
Paying again for the same order after payment_failed: the Order — Payment relationship has cardinality 1:0..1, so for a new attempt the Customer places a new order (UC-06).
- Order cancellation: there is no separate scenario, and the cancelled status is not used.
- Handling a late payment confirmation after a timeout: requires manual review by a manager.
- Registration and authentication: the Customer is assumed to be already authenticated.

4 EARS Requirements

- REQ-01 (ubiquitous): The system SHALL allow only the values pending_payment, paid, payment_failed for Order.status.
- REQ-02 (event-driven): WHEN the customer confirms an order having selected at least one set (quantity ≥ 1) and their own Address, the system SHALL create an Order with status pending_payment and one OrderItem per selected set.
- REQ-03 (event-driven): WHEN the system creates an OrderItem, it SHALL store the current value of Set.price in OrderItem.unit_price; later changes of Set.price SHALL NOT change already created OrderItem.unit_price values.
- REQ-04 (ubiquitous): The system SHALL calculate the order total as the sum of OrderItem.quantity * OrderItem.unit_price, rounded to two decimal places, and SHALL NOT store it in Order.
- REQ-05 (event-driven): WHEN the payment gateway confirms successful payment of an order with status pending_payment, the system SHALL create a Payment with status succeeded and amount equal to the order total, and set Order.status to paid.
- REQ-06 (event-driven): WHEN the payment gateway reports a declined payment of an order with status pending_payment, the system SHALL create a Payment with status failed and set Order.status to payment_failed.
- REQ-07 (unwanted behaviour): IF the payment gateway has not sent a payment result within 15 minutes after creation of an Order with status pending_payment, THEN the system SHALL set Order.status to payment_failed and SHALL NOT create a Payment.
- REQ-08 (unwanted behaviour): IF the customer confirms an order without any selected set, THEN the system SHALL reject the request with the message "Оберіть принаймні один набір" and SHALL NOT create Order, OrderItem or Payment.
- REQ-09 (unwanted behaviour): IF the Address of the order does not belong to the customer placing it, THEN the system SHALL reject the request with the message "Оберіть власну адресу доставки" and SHALL NOT create Order, OrderItem or Payment.

2.2 Non-Functional Requirements (NFR)

- NFR-01 (Client devices and browsers): The store web interface SHALL work correctly in Google Chrome (v120+), Mozilla Firefox (v120+), Safari (v17+) and Edge (v120+) on desktop screens (from 1280×720 to 2560×1440) and on mobile devices/tablets (Android 11+, iOS 16+, screen width from 360px).
- NFR-02 (Performance and load): The order-processing backend service SHALL withstand a base load of 10 requests/sec and a peak load of up to 80 simultaneous requests/sec during releases of new LEGO collections; when 80 requests/sec is exceeded, the system SHALL return HTTP 429 (Too Many Requests).
- NFR-03 (Response time): The 95th percentile of API response time (p95) for order creation and for handling the payment gateway webhook SHALL NOT exceed 400 ms under normal load.
- NFR-04 (Security): All client requests and payment gateway webhook notifications SHALL be transferred exclusively over HTTPS (TLS 1.3); incoming webhook requests from the payment gateway SHALL be verified by the HMAC-SHA256 cryptographic signature, and access to orders and addresses SHALL be restricted to the owner (Customer).
- NFR-05 (Localization): The checkout interface and all validation error messages SHALL be localized in Ukrainian.
- NFR-06 (Technology stack and DB): The server side SHALL run on Node.js (v20+ LTS) with a relational DBMS PostgreSQL (v15+), using ACID transactions for atomic creation of Order and OrderItem.

6. UC-02 scenarios (user stories in Gherkin)

The user interface is in Ukrainian (as mentioned in NFR-06), so system messages are given in Ukrainian with an English gloss in comments.

Feature: Place and pay for an order of LEGO sets
  As a registered Customer,
  I want to place an order for selected LEGO sets, delivered to my saved address, and pay for it online,
  so that the price is fixed at the time of purchase and I get a confirmed order.
Background:
    Given customer "Maria" is logged in
    And "Maria" has a saved delivery address "Kyiv, Khreshchatyk St., 1"
    And the catalog contains the set "X-Wing Starfighter" with Set.price = 2500.00

1) Scenario: SC-01 Order is created successfully
    Given "Maria" has selected the set "X-Wing Starfighter" with quantity 1
    When "Maria" confirms the order to the address "Kyiv, Khreshchatyk St., 1"
    Then the system creates an Order with status "pending_payment"
    And the system creates an OrderItem with quantity = 1 and unit_price = 2500.00
    And the order total equals 2500.00

 2) Scenario: SC-02 Order is paid successfully
    Given there is an Order of "Maria" with status "pending_payment" and total 2500.00
    When the payment gateway confirms successful payment of this order
    Then the system creates a Payment with status "succeeded" and amount = 2500.00
    And the Order gets status "paid"

 3) Scenario: SC-03 Payment gateway declines the payment
    Given there is an Order of "Maria" with status "pending_payment" and total 2500.00
    When the payment gateway reports that the payment was declined ("declined")
    Then the system creates a Payment with status "failed"
    And the Order gets status "payment_failed"

 4) Scenario: SC-04 Payment wait timeout
    Given there is an Order of "Maria" with status "pending_payment" created 15 minutes ago
    And the payment gateway has not sent any payment result
    When 15 minutes pass since the Order was created
    Then the Order gets status "payment_failed"
    And no Payment record is created

 5) Scenario: SC-05 Attempt to place an order without any sets
    Given "Maria" has not selected any set
    When "Maria" confirms the order
    Then the system rejects the request with the message "Оберіть принаймні один набір"
    "Select at least 1 set" in English
    And no Order, OrderItem or Payment records are created

 6) Scenario: SC-06 Attempt to place an order with another customer's address
    Given "Maria" has selected the set "X-Wing Starfighter" with quantity 1
    And the address with address_id = 42 belongs to another customer
    When "Maria" confirms the order to the address with address_id = 42
    Then the system rejects the request with the message "Оберіть власну адресу доставки"
    "Select your order delivery" in English
    And no Order, OrderItem or Payment records are created

4. Traceability Matrix

| EARS Req ID | Short requirement description | Use Case ID | Gherkin Scenario ID | Status |
| :--- | :--- | :--- | :--- | :--- |
| REQ-01 | Restriction of allowed Order.status values | UC-02, UC-05, UC-06 | Scenario 1, Scenario 2 | Covered |
| REQ-02 | Creation of Order and OrderItem with copying Set.price into unit_price | UC-02, UC-03, UC-06 | Scenario 1 | Covered |
| REQ-03 | Dynamic calculation of the order total without total_amount in Order (3NF) | UC-02, UC-05 | Scenario 1, Scenario 2 | Covered |
| REQ-04 | Handling a successful webhook and creating a Payment (1:0..1) | UC-02, UC-05 | Scenario 1 | Covered |
| REQ-05 | Moving the order to payment_failed on failure or timeout | UC-02, UC-05 | Scenario 2 | Covered |
| REQ-06 | Blocking checkout with an empty cart or someone else's address | UC-02, UC-03 | Scenario 3 | Covered |
| — | Catalog browsing, administration of themes/sets, gift certificates | UC-01, UC-04, UC-07 | — | Not covered |

5. Uncovered elements and justification Uncovered use cases:

- Why there is no Gherkin and EARS: according to the assignment, only one complex use case is described in depth (UC-02: Place and pay for an order). UC-03 (addresses) and UC-05 (payment status) are partially involved through the <<include>> relationship, while catalog browsing (UC-01), administration (UC-04) and the certificate extension (UC-07) remain at the level of the overview use case diagram.
