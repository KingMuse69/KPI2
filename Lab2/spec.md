1. Actors & Goals

Guest: is just an unauthenticated visitor of the store.
- Goals in the system: browse the catalog of LEGO sets by theme (Theme), search for specific sets (Set) by title or number (set_number), view the piece count (piece_count) and the current price (price).
Customer (inherits Guest): is a registered customer of the online store.
- Goals in the system: manage saved delivery addresses (Address), create orders (Order) with a set of items (OrderItem), pay for orders and view the purchase history.
Catalog Administrator: is a store manager responsible for filling the storefront.
- Goals in the system: create and edit themes (Theme) and LEGO sets (Set), update current prices in the catalog.
Payment Gateway (external initiator system): is an external payment provider.
- Goal in the system: initiate an incoming event (webhook) with the final result of a transaction (success or failure) to update the Payment record and the status of the Order.

(Important Note: The BrickVault system is NOT an actor, neither are the delivery and the email services, they are all implementation details and cannot initiate interaction)

2. Out of Scope

these are the capabilities which are deliberately excluded:
- Automatic refunds: if a paid order is cancelled, the refund through the payment gateway is not automated (done manually by a manager).
- Promo codes and bonus programs: the data model has no entities for discounts or loyalty points — the calculation is based only on the set price at the time of purchase.
- Inventory stock management: the system does not track the physical number of boxes in the warehouse.
- Parcel tracking by postal operators: the system records only the delivery address (Address) in the order, without integration with carrier APIs.
