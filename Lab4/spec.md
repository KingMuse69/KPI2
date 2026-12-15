1. Selected process and chosen notation
- Process: end-to-end order placement and payment (UC-02: Place and pay for an order), including the asynchronous payment result reporting from UC-05.
- Chosen form: activity diagram (Mermaid flowchart TD with swimlanes), described in diagram.mmd. One form only, no second notation.

Why an activity diagram (and not BPMN XML or a state machine):

1) Roles and messages. The process involves three participants (Customer, BrickVault System, Payment Gateway) that exchange explicit messages (submitOrder, paymentWebhook). Swimlanes show who is responsible for each step and where the messages go.
2) Branches and parallelism. The process has many conditions (validation, signature check, order status) and two parallel parts: the Customer prepares the order (sets and address) and, after the order is created, the payment timer runs in parallel with waiting for the payment webhook. A state machine would show only Order.status and hide the messages; BPMN XML is heavier than needed for this size.

---

2. Roles

- Customer: a registered buyer who selects LEGO sets (quantity >= 1) and a saved Address, submits the order and pays on the external gateway.
- BrickVault System (API Gateway, OrderService, PaymentService, TimeoutWorker from Lab 3): validates the request, creates Order and OrderItem in one transaction (NFR-07), calculates the total (REQ-04), verifies the webhook signature (NFR-05), records the Payment (REQ-05, REQ-06) and expires unpaid orders after 15 minutes (REQ-07).
- Payment Gateway: external provider (UC-05) that processes the payment and sends a signed paymentWebhook with status success or declined.

---

3. Process steps

- Prepare the order (Customer, parallel, fork/join). The Customer selects the sets and selects a saved address; these two independent activities run in parallel and join before the request is sent.
- Submit (M1). The Customer sends submitOrder(addressId, items) to the System.
- Validation (System).
	- items.length >= 1? No: the System sends 400 Bad Request ("Оберіть принаймні один набір") (M2a, REQ-08, SC-05) and ends, with no database writes.
	- Address belongs to the Customer? No: the System sends 403 Forbidden ("Оберіть власну адресу доставки") (M2b, REQ-09, SC-06) and ends, with no database writes.

- Order creation (System, sequential). In one transaction (NFR-07) the System inserts the Order (pending_payment), inserts an OrderItem per set with unit_price = Set.price (REQ-02, REQ-03), calculates the total from the items (REQ-04) and commits. The steps are sequential because the total depends on the unit_price values.

- Confirmation (M3). The System sends 201 Created (orderId, total) to the Customer (SC-01).
Payment (Customer and Gateway). The Customer sends initiatePayment(orderId) to the Payment Gateway (M4). The Gateway processes the payment. If the Customer does not finish (abandons the payment), the Gateway sends nothing.

- Parallel branches in the System (fork) after 201 Created:
	- Branch A, payment timer (REQ-07, SC-04). After 15 minutes the TimeoutWorker checks Order.status. pending_payment: it sets payment_failed and creates no Payment. Otherwise: it does nothing (the order was already paid or failed).
	- Branch B, webhook endpoint. On paymentWebhook(orderId, status, signature) (M5):
		- signature invalid (NFR-05): reply 401 Unauthorized (M6a), nothing changes, and the endpoint keeps waiting, because the order is still pending and the timer keeps running;
		- Order.status != pending_payment (duplicate or late webhook): log for manual review, reply 200 OK (M6b);
		- status == "success" (REQ-05, SC-02): create Payment(succeeded, amount = total), set Order.status = paid, reply 200 OK (M6c);
		- otherwise declined (REQ-06, SC-03): create Payment(failed, amount = total), set Order.status = payment_failed, reply 200 OK (M6c).

Important note: The second fork has no join on purpose: both of the branches end independently of eachother (a timer outcome or a handled webhook).

---

 4. Messages Summary

| # | Message | Sender | Receiver | Type | If there is no response / message is missing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| M1 | submitOrder(addressId, items) | Customer | BrickVault System | Sync request | Nothing is persisted until the request arrives; the Customer can safely resubmit. |
| M2a / M2b | 400 Bad Request / 403 Forbidden | BrickVault System | Customer | Sync error reply | The flow ends on the backend without writes; the Customer stays on the checkout page. |
| M3 | 201 Created (orderId, total) | BrickVault System | Customer | Sync reply | The order stays pending_payment and expires after 15 minutes (REQ-07) if the Customer never pays. |
| M4 | initiatePayment(orderId) | Customer | Payment Gateway | External action | If the Customer abandons the payment, no webhook is sent and the timer expires the order (SC-04). |
| M5 | paymentWebhook(orderId, status, signature) | Payment Gateway | BrickVault System | Async webhook | If it never arrives, the timer sets payment_failed without a Payment (REQ-07). |
| M6a / M6b / M6c | 401 Unauthorized / 200 OK (ignored) / 200 OK | BrickVault System | Payment Gateway | Sync webhook reply | If the reply is lost, the Gateway may resend the webhook; a repeat is ignored because the order is no longer pending_payment (M6b). |

---

5. Link to previous labs

- Process steps cover scenarios SC-01 … SC-06 of UC-02; the audit with the mapping is in Audit.md.
- M1, M2a/M2b, M3, M5 and M6 correspond to the messages of the Lab 3 sequence diagrams. M4 (initiatePayment) is not in the sequence diagrams; it is the step between SC-01 and SC-02/SC-03 that the earlier tasks left implicit.

