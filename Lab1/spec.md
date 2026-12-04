Entites and their attributes
- Theme
- Set
- Customer
- Address
- Order
- OrderItem
- Payment

Relationships
- Theme — Set (1:N): one theme can group zero or many sets (0..N), but each set only belongs to one theme (1..1).
- Customer — Address (1:N): one customer can save zero or many shipping addresses (0..N), but each address is for only one customer (1..1).
- Customer — Order (1:N): one customer can place zero or many orders (0..N), while each order is placed by only one customer (1..1).
- Address — Order (1:N): one address can be used for zero or many orders (0..N), while each order ships to only one address (1..1).
- Order — Set (N:M through associative entity OrderItem): One order contains one or more order items (Order 1 ||--|{ OrderItem). One set can appear in zero or many order items (Set 1 ||--o{ OrderItem). Each order item ONLY belongs to one order and one set, and it stores its own attributes (quantity, unit_price).
- Order — Payment (1:0..1): one order can have at most one payment record (0..1), while each payment belongs to strictly one order (1..1).

Acceptance Criteria
