# ADR: Payment Timeout Handling Without Creating a Payment Record
Status:
Accepted

## Context:
In the LEGO "BrickVault" online store, Order and Payment have a 1:0..1 relationship in the Lab 1 ER model, and Order.status allows pending_payment, paid, and payment_failed (REQ-01). If the Payment Gateway does not report a payment result within 15 minutes (REQ-07), the unpaid order must expire. How should this be recorded by the system?

## Decision Drivers

* Payment records must reflect real gateway outcomes only.
* The Lab 1 data model (Order — Payment 1:0..1) must stay unchanged.
* The rule must be testable (SC-04).

## Considered Options

* Option 1: On timeout set Order.status to payment_failed and create no Payment.
* Option 2: On timeout create a Payment with status failed.
* Option 3: Change Order — Payment cardinality to 1:N to allow retries on the same order.

## Decision Outcome

Chosen option: "Option 1", because it is the only option that keeps the 1:0..1 model and does not invent gateway events. After payment_failed, a new payment attempt requires a new order (UC-06).

### Consequences

* Good: Order — Payment stays strictly 1:0..1; Payment records contain only real gateway outcomes (succeeded or failed).
* Bad: a customer who misses the 15-minute window cannot pay the existing Order and must create a new one (UC-06).

## Pros and Cons of the Options

### Option 2: create a failed Payment on timeout

* Bad: the gateway reported no failed transaction, so this would invent a gateway event that never occurred.

### Option 3: Order — Payment 1:N

* Bad: alters the Lab 1 data model and conflicts with the requirement specification scope.
