DEFENSE — Task 3: Sequence diagrams

- Intention and criteria: The goal is to show off everything that happens inside the LEGO "BrickVault" system in every scenario of UC-02. Success in our case is measured by: one sequence diagram per Gherkin scenario (six in total), participants that match the original model, at least one alt/opt/loop fragment in every diagram, correct activation bars (not interrupted inside one branch), and realistic call names.

Top 3 mismatches:

The timeout had no executor
- Problem: the first draft of SC-04 started from an abstract "System", and REQ-07 does not say who detects the timeout.
- Resolution: added a TimeoutWorker participant that polls OrderService periodically (loop, opt, nested loop). It is a system component, not an actor.
- Fix Commit SHA: f1dea31 (spec), 80ebd17 (diagram).

Webhook handling was incomplete
- Problem: the first drafts of SC-02 and SC-03 skipped the HMAC signature check (NFR-05) and did not say what happens with an order that is no longer pending_payment.
- Resolution: alt branches for an invalid signature (401) and for a duplicate or late webhook (logged for manual review, 200 OK), documented in spec.md.
- Fix Commit SHA: f1dea31 (spec), 3fc62bf, b94aeb7 (diagrams).

Participants did not match the model in Lab1
- Problem: the first drafts used generic "Backend" and "DB".
- Resolution: split into API Gateway, OrderService (Order, OrderItem, Address, Set), PaymentService (Payment) and Database, with a mapping table in spec.md.
- Fix Commit SHA: f1dea31 (spec), 039062c , 0a5d03a, 6fe3ec5 (diagrams).

Other fixes: every diagram got a fragment and activation bars that continue across fragments ([SHA of steps 10–12]).

Key decision — ADR:

- Chosen option: model the timeout as a periodic TimeoutWorker that calls OrderService every 60 seconds.
- Alternatives considered: (a) a delayed timer created for each order at creation time; (b) a lazy check when the order is read.
- Rationale: a periodic worker keeps no state in memory, so it survives a server restart. Per-order timers would be lost on a restart. A lazy check would leave an unpaid order in pending_payment forever if nobody opens it.

How the diagrams detail the scenarios:

- One diagram per Gherkin scenario (SC-01 … SC-06); each shows the same statuses, amounts and messages as in Lab 2, but adds the internal calls between the services and the database.
- Decline (SC-03) and timeout (SC-04) are separate diagrams, because the system behaves differently: a failed Payment is recorded on a decline, nothing is recorded on a timeout (1:0..1 Order — Payment).
- The payment webhook goes directly to PaymentService, because it comes from the external Payment Gateway and not from a logged-in customer.
- SC-05 and SC-06 stop before any database write, which shows that no Order, OrderItem or Payment is created (REQ-08, REQ-09).

Verification — alignment with the prior models: Participants were mapped to the Task 1 entities (Customer, Address, Order, OrderItem, Set, Payment) and to the actors; the steps of every diagram were compared with the Gherkin scenarios and EARS requirements. The differences found are listed in the audit section of spec.md. The rendered PNG files were checked against the .puml files.

AI usage: AI was used to asses the first draft and to review it for gaps. I checked the findings, decided which ones to accept and made the changes in the repository myself. Similarly to the previous Lab, AI was used to sort data into a table format, as well as use of co-pilot to name certain commits. Prompts and results are in prompts.md.
