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

4. EARS Requirements

- REQ-01 (ubiquitous): The system SHALL allow only the values pending_payment, paid, payment_failed for Order.status.
- REQ-02 (event-driven): WHEN the customer confirms an order having selected at least one set (quantity ≥ 1) and their own Address, the system SHALL create an Order with status pending_payment and one OrderItem per selected set.
- REQ-03 (event-driven): WHEN the system creates an OrderItem, it SHALL store the current value of Set.price in OrderItem.unit_price; later changes of Set.price SHALL NOT change already created OrderItem.unit_price values.
- REQ-04 (ubiquitous): The system SHALL calculate the order total as the sum of OrderItem.quantity * OrderItem.unit_price, rounded to two decimal places, and SHALL NOT store it in Order.
- REQ-05 (event-driven): WHEN the payment gateway confirms successful payment of an order with status pending_payment, the system SHALL create a Payment with status succeeded and amount equal to the order total, and set Order.status to paid.
- REQ-06 (event-driven): WHEN the payment gateway reports a declined payment of an order with status pending_payment, the system SHALL create a Payment with status failed and set Order.status to payment_failed.
- REQ-07 (unwanted behaviour): IF the payment gateway has not sent a payment result within 15 minutes after creation of an Order with status pending_payment, THEN the system SHALL set Order.status to payment_failed and SHALL NOT create a Payment.
- REQ-08 (unwanted behaviour): IF the customer confirms an order without any selected set, THEN the system SHALL reject the request with the message "Оберіть принаймні один набір" and SHALL NOT create Order, OrderItem or Payment.
- REQ-09 (unwanted behaviour): IF the Address of the order does not belong to the customer placing it, THEN the system SHALL reject the request with the message "Оберіть власну адресу доставки" and SHALL NOT create Order, OrderItem or Payment.

5. Non-Functional Requirements (NFR)

- NFR-01 (devices and browsers): The web interface SHALL work correctly in Google Chrome, Mozilla Firefox and Microsoft Edge (versions 120+), Safari 17+ on screens from 1280×720 to 2560×1440, and on mobile devices and tablets (Android 11+, iOS 16+) with a screen width of at least 360 px.
- NFR-02 (users and availability): The system SHALL serve up to 10,000 registered customers and up to 500 concurrent sessions and SHALL be available at least 99.5% of the time per month.
- NFR-03 (load): The order service SHALL handle 10 requests per second in normal mode and up to 80 requests per second at peak periods (releases of new collections); above 80 requests per second the system SHALL return HTTP 429.
- NFR-04 (response time): The 95th percentile (p95) of API response time for order creation and for handling the payment gateway notification SHALL NOT exceed 400 ms at up to 10 requests per second and 1000 ms at up to 80 requests per second (measured on the server side).
- NFR-05 (security): All client and payment gateway requests SHALL be transferred over HTTPS only (TLS 1.3); payment gateway notifications SHALL be verified by an HMAC-SHA256 signature, and if verification fails the system SHALL return HTTP 401 and SHALL NOT change Order or Payment; only the owner SHALL have access to orders and addresses.
- NFR-06 (language): The whole checkout interface and 100% of error messages SHALL be in Ukrainian.
- NFR-07 (technology): The server side SHALL run on Node.js 20+ LTS with PostgreSQL 15+; creation of an Order and all its OrderItem records SHALL be done in one transaction (either all records are created or none).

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

7. Traceability Matrix

| REQ | Description | UC | Scenarios |
| :--- | :--- | :--- | :--- |
| REQ-01 | Allowed values of Order.status | UC-02, UC-05 | SC-01, SC-02, SC-03, SC-04 |
| REQ-02 | Creation of Order and OrderItem | UC-02 | SC-01 |
| REQ-03 | unit_price fixed at order time | UC-02 | SC-01 |
| REQ-04 | Order total is calculated, not stored | UC-02, UC-05 | SC-01, SC-02 |
| REQ-05 | Successful payment: Payment succeeded, Order paid | UC-02, UC-05 | SC-02 |
| REQ-06 | Decline: Payment failed, Order payment_failed | UC-02, UC-05 | SC-03 |
| REQ-07 | 15-minute timeout: Order payment_failed, no Payment | UC-02 | SC-04 |
| REQ-08 | Reject an order without sets | UC-02 | SC-05 |
| REQ-09 | Reject an order with another customer's address | UC-02 | SC-06 |

I did not include NFR in the matrix

8. Uncovered use cases

| UC | Why it is not described in depth |
| :--- | :--- |
| UC-01 Browse catalog | The lab requires describing one use case (UC-02) in depth |
| UC-03 Manage addresses | Used in UC-02 only as a precondition |
| UC-04 Manage catalog | The lab requires describing one use case (UC-02) in depth |
| UC-06 Repeat order | Performed through UC-02 (include), so it inherits its requirements and scenarios |

9. Audit

The diagram contradicted "Out of scope". 
- The diagram had UC-07 "Apply a gift certificate", while the "Out of scope" section said the data model has no discounts.
- Fix: gift certificates moved to "Out of scope", UC-07 removed from the spec and the diagram.

A cart does not exist in the Lab 1 data model. 
- The requirements and scenarios mentioned a "cart" and a "non-empty cart", although there is no cart entity. 
- Fix: replaced with "selected sets" (quantity ≥ 1), a cart persisted between sessions moved to "Out of scope".

The Payment creation rule was ambiguous. 
- In REQ-05 the Payment was created "if the record is created", while the scenario created it unconditionally; scenarios and requirements merged two paths ("or"), and the 1:0..1 cardinality makes a retry impossible. 
- Fix: separate requirements and scenarios for decline and timeout, a clear rule that on timeout no Payment is created, and a retry means a new order.
