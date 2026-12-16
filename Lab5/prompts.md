1. Cross-Model Traceability & Mismatch Audit

Prompt:
"Trace my purposed components, interfaces, and dependencies against the ER model, requirements, sequence diagrams, and activity diagram. Identify the top 3 mismatches and verify there are no dangling interfaces or direct UI-to-database access."

Outcome:
- Verified that all 6 interfaces have one provider and at least one consumer with no dangling connections.
- Documented `traceability.md` and the top 3 mismatches in `DEFENSE.md`.

2. Gap Analysis of the Draft

Prompt:
"Analyze my Lab 5 draft against the context i have provided from previous of my labs: does every dependency and interface have a matching message in the sequence diagrams and in the process, does every use case have a provider component, do the call names match. list the mismatches"

Outcome:
- The dependency PaymentService → PaymentGateway (IPaymentGateway) has no message in Lab 3/4 (there the customer pays on the gateway page and the system only receives the webhook).
- IRestAPI promises UC-01, UC-03, UC-04, UC-06, but there is no provider component (the entity Theme has no owner).
- Names and parameters do not match Lab 3/4: amount and succeeded in the webhook, markOrderFailed / expireOrder, validateSession; TimeoutWorker depends on IRepository, although in Lab 3 it only calls OrderService.
- The BackendandInterfaces diagram has no system boundary, and the context diagram has no Guest actor.
