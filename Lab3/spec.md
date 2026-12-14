1. Use case and scenarios from Task 2
Use case: UC-02 Place and pay for an order. One sequence diagram per scenario:

| Scenario | Description | Diagram | requirements |
| :--- | :--- | :--- | :--- |
| SC-01 | Order is created successfully | SC-01.puml | REQ-01, 02, 03, 04 |
| SC-02 | Order is paid successfully | SC-02.puml | REQ-01, 04, 05 |
| SC-03 | Payment gateway declines the payment | SC-03.puml | REQ-01, 06 |
| SC-04 | Payment wait timeout | SC-04.puml | REQ-01, 07 |
| SC-05 | Attempt to place an order without any sets | SC-05.puml | REQ-08 |
| SC-06 | Attempt to place an order with another customer's address | SC-06.puml | REQ-09 |

2. Participants and their link to the Task 1 data model
Only participants that take part in UC-02 are shown, but NOT the whole system.

| Participant | Kind | Link to the ER model |
| :--- | :--- | :--- |
| Customer | actor | entity Customer (Task 1), actor Customer |
| Payment Gateway | external actor (<<system>>) | actor of UC-05; sends the payment result |
| API Gateway | component | routing, token validation (HTTPS, NFR-05) |
| OrderService | service | entities Order, OrderItem, Address, Set |
| PaymentService | service | entity Payment; verifies the webhook signature (NFR-05) |
| TimeoutWorker | system component | executes REQ-07; not an actor, it is not a need of any user |
| Database | storage | PostgreSQL (NFR-07); stores all entities |

3. Steps of every scenario

SC-01 (Customer, API Gateway, OrderService, Database)

- The Customer submits the order (submitOrder); the API Gateway validates the token.
- OrderService checks that the address belongs to the Customer (findAddressByIdAndCustomer).
- In one transaction (NFR-07) OrderService inserts the Order with status pending_payment and, in a loop over the selected sets, reads Set.price and inserts an OrderItem with unit_price (REQ-02, REQ-03).
- OrderService calculates the total (REQ-04) and returns 201 Created.

SC-02 (Payment Gateway, PaymentService, OrderService, Database)
- The Payment Gateway sends paymentWebhook with status success; PaymentService verifies the HMAC signature.
- PaymentService asks OrderService for the order status and the calculated total.
- If the order is pending_payment, in one transaction PaymentService inserts a Payment with status succeeded and amount = total, and OrderService sets the order status to paid (REQ-05); the gateway gets 200 OK.

SC-03 (same participants as SC-02)
- Same flow as SC-02, but the status is declined: PaymentService inserts a Payment with status failed and OrderService sets the order status to payment_failed (REQ-06).

SC-04 (TimeoutWorker, OrderService, Database)
- Every 60 seconds TimeoutWorker asks OrderService to cancel expired orders.
- OrderService finds orders with status pending_payment created more than 15 minutes ago.
- If there are such orders, OrderService sets each of them to payment_failed. No Payment is created (REQ-07).

SC-05 (Customer, API Gateway, OrderService) 
- The Customer submits an order without sets; OrderService validates the items, rejects the request with "Оберіть принаймні один набір" (400), and creates no records (REQ-08).

SC-06 (Customer, API Gateway, OrderService, Database)
- The Customer submits an order with address 42; OrderService does not find this address among the customer's own addresses, rejects the request with "Оберіть власну адресу доставки" (403), and creates no records (REQ-09).

4. Branches that are not in the Gherkin scenarios

The diagrams of SC-02 and SC-03 contain two extra branches. They do not change the Gherkin scenarios of my lab2; they come from other parts of that task:

- Invalid webhook signature returns 401 and changes nothing (NFR-05).
- The order is not in pending_payment (duplicate or late webhook): the event is logged for manual review and the gateway gets 200 OK; this follows REQ-05/REQ-06 (which apply only to pending_payment orders) and the "Out of scope" item about late confirmations.

5. Audit

Top-3 discrepancies and fixes:

- The timeout had no executor. The first draft of SC-04 started from an abstract "System", and REQ-07 does not say who detects the timeout. 
	- Fix: a TimeoutWorker participant that periodically polls through OrderService (loop with opt and a nested loop).

- Webhook handling was incomplete. The first drafts of SC-02 and SC-03 skipped signature verification (NFR-05) and did not say what happens with an order that is no longer pending_payment. 
	- Fix: alt branches for both cases, described in section 4.

Participants did not match the Task 1 model. The first drafts used generic "Backend" and "DB". 
	- Fix: participants split into API Gateway, OrderService (Order, OrderItem, Address, Set), PaymentService (Payment) and Database, with the mapping in section 2.

6. Other fixes, that i feel the need to point out:

- every diagram now has at least one alt, opt or loop fragment, and activation bars of OrderService, PaymentService and Database continue across the fragments instead of ending in one branch;
- call names are realistic (submitOrder, validateToken, findAddressByIdAndCustomer, insertOrderItem).

7. Checks:

- participants correspond to the entities and services of the main model that is featured in Lab1;
- the steps of every diagram match the Gherkin scenarios SC-01 … SC-06 (statuses, amounts, messages);
- the decline and timeout paths follow the 1:0..1 Order — Payment relationship (a Payment is created on a decline, not on a timeout).
