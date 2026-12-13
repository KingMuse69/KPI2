- Intention and criteria: The goal of this work is to build an unambiguous, testable requirements specification and a use case diagram with clear scope boundaries for the LEGO "BrickVault" online store, going deep into one specific complex use case (UC-02, "Place and pay for an order"). 
The success of the work is measured by: one use case described in depth with six Gherkin scenarios, EARS requirements that can be tested, NFR with numbers and limits, a many-to-many traceability matrix, and uncovered use cases listed with a justification.

My Top 3 mismatches with the Lab 1 model:

1) Discounts are not in the data model (UC-07 gift certificate)
- Problem: the draft diagram had UC-07 "Apply a gift certificate", but the Lab 1 model has no discount or balance entity, and the "Out of scope" section already said so.
- Resolution: gift certificates moved to "Out of scope" in spec.md, then UC-07 removed from the diagram.
Fix Commit SHA: 6526f73, c6179da.
2) A cart does not exist in the data model
- Problem: requirements and scenarios used "cart" and "non-empty cart", but Lab 1 has no cart entity.
- Resolution: replaced with "selected sets" (quantity ≥ 1) in EARS and Gherkin; a cart persisted between sessions moved to "Out of scope".
3) Fix Commit SHA: ad5fe20.
- Order.status / Payment rules vs. the Lab 1 model
Problem: Lab 1 defines status : string and Order — Payment as 1:0..1, but the draft listed an unused cancelled status, wrote "Payment if the record is created", merged decline and timeout in one scenario ("or") and implied retries.
Resolution: statuses limited to pending_payment, paid, payment_failed (REQ-01); separate requirements and scenarios for decline and timeout; a retry means a new order.
Fix Commit SHA: ac28397.

Other fixes: wrong include from UC-02 to UC-03 removed (c6179da), NFR refined with numeric limits (c5b398d), matrix updated (2d82c51), audit section added (5340dcc).

Key decision — ADR:

- Chosen option: on a payment timeout the order becomes payment_failed and no Payment record is created.
- Alternatives considered: (a) create a Payment with status failed on a timeout too; (b) change Order — Payment to 1:N to allow retries.
- Rationale: on a timeout the payment gateway reported nothing, so a failed payment would describe an event that did not happen. Option (b) would change the Lab 1 model, while this task is about requirements for the existing model, so I kept 1:0..1 and made a retry a new order (UC-06).

Why the scenarios are split this way:

- UC-02 (place and pay) and UC-05 (report payment result) are separate: the customer places the order, but the payment result comes later from the payment gateway, which initiates it itself. The gateway is therefore an actor of its own use case, and UC-02 includes UC-05 because a purchase cannot be completed without the result. Delivery and email services are not actors, they do not initiate anything.
- UC-03 (manage addresses) is not included in UC-02: it also covers editing and deleting addresses, which does not happen on every checkout, so a saved address is only a precondition.
- One trigger and one path per scenario: success (SC-02), decline (SC-03) and timeout (SC-04) are separate, because the system behaves differently (a failed payment is recorded on a decline, nothing is recorded on a timeout). "No sets selected" (SC-05) and "someone else's address" (SC-06) are separate, because they check different rules (REQ-08, REQ-09).
- 15-minute timeout: if the gateway sends no result within 15 minutes after the order is created, the order becomes payment_failed (REQ-07).
- UC-01, UC-03, UC-04 and UC-06 are intentionally not described in depth: the task asks for one complex use case, and UC-06 reuses UC-02 through include. Each of them has a reason in the matrix.

- Verification — alignment with the prior data model: Alignment was verified by mapping the entities and attributes from the Lab 1 ER diagram (Theme, Set, Customer, Address, Order, OrderItem, Payment) to the actor goals in the use cases and to the EARS triggers. No new entities were invented; unit_price is copied from Set.price (REQ-03) and the order total is calculated, not stored (REQ-04), as required by the 3NF criterion of Lab 1. The allowed values of Order.status and Payment.status refine the status : string fields of Lab 1 and do not contradict them. All gaps found are documented in the audit section of spec.md. The rendered useCaseDiagram.png was checked against useCaseDiagram.puml.

AI usage: AI was used as a reviewer: it found ambiguities and inconsistencies in my draft and suggested fixes. I checked the findings, decided which ones to accept and made the changes in the repository myself. I also used AI in order to format some of the data i added into brackets and tables(as seen commonly in the Use cases table and the Tracibility Matrix) so they can be properly seen in the files preview since this makes ALOT easier to view and understand then with just plain text. Additionally, Sometimes The GitHub co-pilot was used in the commit titles if it was good enough to convey the nature of the commit itself. Prompts and results are in prompts.md.
