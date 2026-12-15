 1. Selected Process and Chosen Notation

- Process: End-to-end order placement and payment processing (UC-02: Place and pay for an order, including asynchronous payment result reporting from UC-05).
- Chosen Form: Activity Diagram (`Mermaid flowchart TD` with swimlanes).
- Why Activity Diagram (and not BPMN XML or State Machine):
  1. Cross-role orchestration & messages: The process spans three distinct participants (Customer, BrickVault System (OrderService & PaymentService), and Payment Gateway) exchanging explicit requests and asynchronous webhook messages (`submitOrder`, `paymentWebhook`). Swimlanes clearly visualize responsibility boundaries and message flows without the verbosity of raw BPMN 2.0 XML.
  2. Parallelism & Validation: Unlike a pure entity state machine (which focuses solely on `Order.status`), an activity diagram naturally models parallel actions (`fork` / `join` when reading `Set.price` and creating `OrderItem` records alongside order total calculation) as well as early validation branches (`REQ-08`, `REQ-09`).

---

 2. Roles (Swimlanes)

- Customer: Registered buyer who selects LEGO sets (`quantity >= 1`), picks a saved `Address`, submits the order, and completes payment on the external gateway.
- BrickVault System (OrderService & PaymentService): Backend services that validate input, persist `Order` and `OrderItem` in a single PostgreSQL transaction (`NFR-07`), calculate order total (`REQ-04`), verify HMAC-SHA256 webhook signatures (`NFR-05`), record `Payment` (`REQ-05`, `REQ-06`), and enforce the 15-minute payment timeout (`REQ-07`).
- Payment Gateway: External payment provider (`UC-05`) that processes the payment transaction and sends an asynchronous signed webhook (`succeeded` or `declined`) back to BrickVault.
---
 3. Process Steps & Branching Logic
1. Order Submission (Customer → BrickVault System):
   - Customer selects sets and a saved delivery address and sends message `submitOrder(customerId, addressId, items)` to BrickVault System (`SC-01`, `SC-05`, `SC-06`).
2. Input & Ownership Validation (BrickVault System):
   - Branch 1 (`items.length >= 1`?):
     - No: System sends error message `400 Bad Request ("Оберіть принаймні один набір")` to Customer (`REQ-08`, `SC-05`) and terminates without DB writes.
     - Yes: System checks address ownership (`Address.customer_id == customerId`).
   - Branch 2 (`Address belongs to Customer`?):
     - No: System sends error message `403 Forbidden ("Оберіть власну адресу доставки")` to Customer (`REQ-09`, `SC-06`) and terminates without DB writes.
     - Yes: Proceeds to order creation.
3. Parallel Order Creation & Total Calculation (`fork` / `join`, `REQ-02`, `REQ-03`, `REQ-04`, `NFR-07`):
   - Fork:
     - Branch A: Insert `Order` with `status = "pending_payment"` and create `OrderItem` records storing current `Set.price` as `unit_price`.
     - Branch B: Calculate `total = sum(quantity * unit_price)` rounded to 2 decimal places (not stored in `Order`).
   - Join: Commit transaction and send confirmation message `201 Created (orderId, total, pending_payment)` to Customer (`SC-01`).
4. Payment Execution & Asynchronous Webhook Wait:
   - Customer initiates payment on Payment Gateway (Message: `initiatePayment(orderId, total)`).
     - Branch 3 (Payment outcome within 15 minutes?):
     - Path A — Timeout (`> 15 min` with no webhook, `REQ-07`, `SC-04`): `TimeoutWorker` triggers expiration; BrickVault System sets `Order.status = "payment_failed"` without creating a `Payment` record, and the process ends.
     - Path B — Webhook received within 15 minutes (`UC-05`): Payment Gateway sends asynchronous message `paymentWebhook(orderId, result, amount, signature)` to BrickVault System.
5. Webhook Signature & State Verification (`NFR-05`, `SC-02`, `SC-03`):
   - Branch 4 (`HMAC-SHA256 signature valid`?):
     - No: System replies `401 Unauthorized` to Payment Gateway without modifying `Order` or `Payment`, and terminates.
     - Yes: System checks if `Order.status == "pending_payment"`.
   - Branch 5 (`Order.status == "pending_payment"`?):
     - No (duplicate or late webhook): System logs event for manual review, replies `200 OK (ignored)` to Payment Gateway, and ends.
     - Yes: Checks `result` payload.
   - Branch 6 (`result == "succeeded"`?):
     - Yes (`REQ-05`, `SC-02`): Create `Payment(status="succeeded", amount=total)` and update `Order.status = "paid"`.
     - No / `"declined"` (`REQ-06`, `SC-03`): Create `Payment(status="failed", amount=total)` and update `Order.status = "payment_failed"`.
   - In both valid outcomes, BrickVault System replies `200 OK` to Payment Gateway, and the process terminates.

---

