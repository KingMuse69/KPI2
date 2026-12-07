1.1 Actors & Goals

Guest: is just an unauthenticated visitor of the store.
- Goals in the system: browse the catalog of LEGO sets by theme (Theme), search for specific sets (Set) by title or number (set_number), view the piece count (piece_count) and the current price (price).
Customer (inherits Guest): is a registered customer of the online store.
- Goals in the system: manage saved delivery addresses (Address), create orders (Order) with a set of items (OrderItem), pay for orders and view the purchase history.
Catalog Administrator: is a store manager responsible for filling the storefront.
- Goals in the system: create and edit themes (Theme) and LEGO sets (Set), update current prices in the catalog.
Payment Gateway (external initiator system): is an external payment provider.
- Goal in the system: initiate an incoming event (webhook) with the final result of a transaction (success or failure) to update the Payment record and the status of the Order.

(Important Note: The BrickVault system is NOT an actor, neither are the delivery and the email services, they are all implementation details and cannot initiate interaction)

1.2 Out of Scope

these are the capabilities which are deliberately excluded:
- Automatic refunds: if a paid order is cancelled, the refund through the payment gateway is not automated (done manually by a manager).
- Promo codes and bonus programs: the data model has no entities for discounts or loyalty points — the calculation is based only on the set price at the time of purchase.
- Inventory stock management: the system does not track the physical number of boxes in the warehouse.
- Parcel tracking by postal operators: the system records only the delivery address (Address) in the order, without integration with carrier APIs.

2.1 EARS Requirements

- REQ-01 (ubiquitous): The system SHALL support the order status Order.status strictly within the list: pending_payment, paid, payment_failed, cancelled.
- REQ-02 (event-driven): WHEN the customer confirms placing an order with a non-empty cart and a delivery address Address that belongs to this customer, the system SHALL create an Order record with status pending_payment and the corresponding OrderItem records, copying the current value of Set.price into OrderItem.unit_price.
- REQ-03 (state-driven): WHILE an order is being formed or displayed, the system SHALL calculate its total cost dynamically as the sum of OrderItem.quantity * OrderItem.unit_price, without storing the derived field total_amount in the Order table.
- REQ-04 (event-driven): WHEN the payment gateway sends a confirmation of successful payment for the order amount, the system SHALL record a Payment with status succeeded (no more than one payment per order according to the 1:0..1 relationship) and change Order.status to paid.
- REQ-05 (unwanted event): IF the payment gateway returns a failure/error status of the transaction or the 15-minute payment wait timeout expires, THEN the system SHALL move Order.status to payment_failed, record Payment.status as failed (if a payment record has been created) and not consider the order paid.
- REQ-06 (unwanted event): IF the customer tries to place an order with an empty cart or specifies an Address that does not belong to the current Customer, THEN the system SHALL reject the request with an error message and not create Order, OrderItem and Payment records.
