1. Structural and control-flow audit

- Completeness of transitions: every decision node (items.length >= 1?, Address belongs to Customer?, Order.status == pending_payment? in the timer and in the webhook branch, HMAC-SHA256 signature valid?, status == success?, Customer finished the payment?) has explicit outgoing branches. Every flow in every lane ends in an End node, except the 401 branch, which returns to waiting on purpose.
- Reachability of states: all End nodes are reachable from Start: rejection (SC-05, SC-06), timeout (SC-04), timer no-op (the order was already final), duplicate/late webhook, final webhook result (SC-02, SC-03), Customer end, Gateway end and the abandoned payment.
- Conditions: the conditions use the same statuses and messages as Task 2 (pending_payment, paid, payment_failed, succeeded, failed; webhook status success / declined).
- Parallel branches:
	- Fork 1 (Customer): selecting sets and selecting an address are independent; both are required before submitOrder, so they are joined.
	- Fork 2 (System): after 201 Created the payment timer and the webhook endpoint run in parallel. They have no common join because each branch ends independently; the timer checks Order.status before expiring, so the two branches cannot overwrite each other.

---

2. Message audit

| ID | Message | Sender → Receiver | Lab 3 counterpart | What the process does without a response |
| :--- | :--- | :--- | :--- | :--- |
| M1 | submitOrder(addressId, items) | Customer → System | SC-01, SC-05, SC-06 (submitOrder) | Nothing is created; the Customer can resubmit. |
| M2a / M2b | 400 / 403 | System → Customer | SC-05, SC-06 | The flow ends without writes. |
| M3 | 201 Created (orderId, total) | System → Customer | SC-01 | The order expires after 15 minutes if the Customer never pays. |
| M4 | initiatePayment(orderId) | Customer → Payment Gateway | none (implicit step) | If the payment is abandoned, no webhook comes and the timer expires the order. |
| M5 | paymentWebhook(orderId, status, signature) | Payment Gateway → System | SC-02, SC-03 | The timer sets payment_failed with no Payment. |
| M6a / M6b / M6c | 401 / 200 OK (ignored) / 200 OK | System → Payment Gateway | SC-02, SC-03 | If the reply is lost, a resent webhook is ignored as a duplicate. |

---

3. Consistency with Lab 2 (UC-02) and Lab 3 (sequence diagrams)
- SC-01: parallel preparation → M1 → validation passes → order creation → M3.
- SC-02: M4 → M5 (success) → signature valid → order pending → Payment(succeeded) and paid → M6c.
- SC-03: M4 → M5 (declined) → signature valid → order pending → Payment(failed) and payment_failed → M6c.
- SC-04: payment timer → 15 minutes → order still pending → payment_failed, no Payment.
- SC-05: M1 → items.length >= 1? no → M2a.
- SC-06: M1 → items valid → address check no → M2b.

Data model: the order total is calculated, not stored (REQ-04); no Payment is created on a timeout (REQ-07, 1:0..1); the error messages are the same as REQ-08 and REQ-09.

---

4. Top-3 discrepancies found in the first draft and fixed
- Messages did not match Lab 3 and were inconsistent inside the draft. The draft called the webhook payload result with the value succeeded (Lab 3 uses status with success / declined; succeeded is the Payment.status), sent amount in the webhook (Lab 3 has none; the amount is the order total calculated by the System), and wrote submitOrder with three different signatures in the spec, the table and the diagram.
	- Fix: one signature per message everywhere, aligned with Lab 3: submitOrder(addressId, items), paymentWebhook(orderId, status, signature), initiatePayment(orderId).
- The webhook and the timeout were modeled as one decision, so some branches were unreachable and some cases were lost. In the draft the decision "webhook within 15 minutes?" came before the signature and status checks. So Order.status != pending_payment could never be true (a late webhook after a timeout was impossible), and an invalid signature ended the process even though the order was still pending and would never expire.
	- Fix: the timer and the webhook endpoint became two parallel branches; the timer checks the order status before expiring it; a late or duplicate webhook reaches the status check; an invalid signature returns to waiting.
- The fork/join in order creation was artificial. The draft ran "insert Order and OrderItems" in parallel with "calculate the total" inside one database transaction, but the total depends on the unit_price values created by the first branch, and one transaction is not parallel work.
	- Fix: order creation became sequential; real parallelism was added where it exists: the Customer's independent preparation (sets and address, with a join) and the payment timer next to the webhook endpoint (fork).

Other fixes: the Customer lane ended at initiatePayment with no End node, the 400 and 403 branches had no End node in the System lane, and the Gateway lane had no path for an abandoned payment.
