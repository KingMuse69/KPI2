Intent and criteria

- Intent: <y intend was to model the process "Place and pay for an order" (UC-02, with the payment result from UC-05 and scenarios from SC-01 to SC-06) in one form, an activity diagram (Mermaid flowchart TD with swimlanes), so that roles, branches, parallel parts, messages between participants and the reaction to a missing message are explicit.
- Criteria: at least one branching and one parallel branch (fork/join); every message has a sender, a receiver and a defined behaviour when no response comes; no unreachable nodes and no dead ends; the messages match the Lab 3 sequence diagrams and the statuses and rules match Lab 1 and Lab 2.

Why such structure of steps
- Activity diagram with swimlanes: the process has three participants, many conditions and messages between them. A state machine would show only Order.status and hide the messages; BPMN XML is heavier than needed.
- Fail-fast validation before the transaction: an empty selection (REQ-08) and a foreign address (REQ-09) are rejected before anything is written.
- Sequential order creation: the total depends on unit_price taken from Set.price, so it is calculated after the items are inserted, in the same transaction (NFR-07).
- Two real parallel parts: the Customer prepares sets and address independently (fork/join); after 201 Created the payment timer runs next to the webhook endpoint (fork without join, because each branch ends on its own).
- Three swimlanes: Customer, BrickVault System (API Gateway, OrderService, PaymentService, TimeoutWorker of Lab 3 grouped by responsibility) and Payment Gateway.

How disputed places were solved

- Timeout and webhook race: the timer checks Order.status before expiring an order, and a late or repeated webhook goes to the status check and is only logged for manual review.
- Invalid signature: answer 401, change nothing and keep waiting, because the order is still pending.
- No Payment on timeout: only Order.status becomes payment_failed (REQ-07, 1:0..1).
- No total_amount stored: the total is calculated from the items (REQ-04).
- Abandoned payment: the gateway sends nothing, and the timer expires the order.

Top-3 mismatches (spec → artifact) + commits

- Messages did not match Lab 3: webhook payload result / succeeded / amount instead of status / success / declined, and different submitOrder signatures. Fixed in spec.md and the diagram. 
Commits: 83a385b (spec), fe8ad0f, be88777 (diagram).

- Webhook and timeout in one decision: the late-webhook branch was unreachable and an invalid signature ended the process. Replaced by two parallel branches. 
Commits: fe8ad0f, be88777.

- Artificial fork/join in order creation: the total depends on the items. Replaced by the Customer's preparation fork/join and the timer/webhook fork.
Commits: fe8ad0f, be88777.

ADR — my choice of diagram form and parallelism
- Decision: I decided to try out one Mermaid flowchart TD activity diagram with swimlanes; parallelism only where the activities are really independent.
- Alternatives considered: a state machine (stateDiagram-v2), I rejected it due to the fact that it centers on Order states instead of messages; BPMN 2.0 XML, rejected as it is FAR too heavy for this size; a fork/join around "insert order" and "calculate total", I rejected because the total entirly depends on the inserted items.
- Consequences: clear message-to-scenario traceability and a render directly from diagram.mmd; fork and join have to be drawn with explicit nodes.

Check — traceability with previous models
- Messages (M1 to M6): each has a sender, a receiver, its Lab 3 counterpart and the behaviour without a response (Audit.md). M4 initiatePayment is the only message not present in the sequence diagrams.
- Statuses and rules: pending_payment, paid, payment_failed (Order), succeeded, failed (Payment), the 1:0..1 Order — Payment rule and the Ukrainian error messages match Lab 1 – Lab 3.
- Structure and render: every flow ends in an End node (except the intentional 401 loop) and the PNG was rendered from diagram.mmd.
- Not in this diagram: UC-01, UC-03, UC-04, UC-06 as separate flows, refunds, discounts and a persisted cart

AI usage
AI was used to analyze my draft and to suggest options for the gaps. I checked the findings, decided what to accept and made the changes myself. Ai was also used to format my information into tables for better viewing. Prompts and results are in prompts.md.
