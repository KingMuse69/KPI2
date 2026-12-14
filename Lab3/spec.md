1. Use case and scenarios from Task 2

Use case: UC-02 Place and pay for an order. One sequence diagram per scenario:

| Scenario | Description | Diagram |
| :--- | :--- | :--- |
| SC-01 | Order is created successfully | SC-01.puml |
| SC-02 | Order is paid successfully | SC-02.puml |
| SC-03 | Payment gateway declines the payment | SC-03.puml |
| SC-04 | Payment wait timeout | SC-04.puml |
| SC-05 | Attempt to place an order without any sets | SC-05.puml |
| SC-06 | Attempt to place an order with another customer's address | SC-06.puml |

2. Participants
- Customer: places the order.
- Payment Gateway: external system, sends the payment result.
- Backend: the store server.
- DB: the database.
- System: starts the timeout check.

3. Steps
- SC-01: the Customer submits the order, the Backend saves the order with status pending_payment and its items, and returns the order total.
- SC-02: the Payment Gateway sends a success notification, the Backend saves a Payment with status succeeded and sets the order status to paid.
- SC-03: the Payment Gateway sends a decline notification, the Backend saves a Payment with status failed and sets the order status to payment_failed.
- SC-04: after 15 minutes without a result the System sets the order status to payment_failed.
- SC-05: the Customer submits an order without sets, the Backend rejects it with an error message.
- SC-06: the Customer submits an order with another customer's address, the Backend rejects it with an error message.
