ADR-0001: Payment Timeout Handling Without Creating a Payment Record
Status:
Accepted

Context:
In the LEGO "BrickVault" online store, Order and Payment have a 1:0..1 relationship in the Lab 1 ER model, and Order.status allows pending_payment, paid, and payment_failed (REQ-01). If the Payment Gateway does not report a payment result within 15 minutes (REQ-07), the unpaid order must expire.

Decision:
When 15 minutes pass without a payment result for an order in pending_payment status, the system sets Order.status to payment_failed and does not create a Payment record (SC-04, REQ-07). Retrying payment after payment_failed requires placing a new order (UC-06) rather than reusing the expired order.

Alternatives Considered:
Create a Payment record with status failed on timeout: rejected because the payment gateway reported no failed transaction; creating a failed payment would invent a gateway event that never occurred.
Change Order — Payment cardinality to 1:N to allow retries on the same order: rejected because it alters the Lab 1 data model and conflicts with the requirement specification scope.

Consequences
Positive: Keeps Order — Payment strictly 1:0..1 and ensures Payment records reflect actual payment gateway outcomes (succeeded or failed).
Negative: A customer who misses the 15-minute payment window cannot pay the existing Order ID and must create a new order (UC-06).
