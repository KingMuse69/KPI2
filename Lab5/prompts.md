1. Cross-Model Traceability & Mismatch Audit

Prompt:
"Trace my purposed components, interfaces, and dependencies against the ER model, requirements, sequence diagrams, and activity diagram. Identify the top 3 mismatches and verify there are no dangling interfaces or direct UI-to-database access."

Outcome:
- I verified that all 6 interfaces have one provider and at least one consumer with no dangling connections.
- As well as i documented `traceability.md` and the top 3 mismatches in `DEFENSE.md`.

2. Gap Analysis of the Draft

Prompt:
"Analyze my Lab 5 draft against the context i have provided from previous of my labs: does every dependency and interface have a matching message in the sequence diagrams and in the process, does every use case have a provider component, do the call names match. list the mismatches"

Outcome:
- The dependency PaymentService → PaymentGateway (IPaymentGateway) has no message in Lab 3/4 (there the customer pays on the gateway page and the system only receives the webhook).
- IRestAPI promises UC-01, UC-03, UC-04, UC-06, but there is no provider component (the entity Theme has no owner).
- Names and parameters do not match Lab 3/4: amount and succeeded in the webhook, markOrderFailed / expireOrder, validateSession; TimeoutWorker depends on IRepository, although in Lab 3 it only calls OrderService.
- The BackendandInterfaces diagram has no system boundary, and the context diagram has no Guest actor.

3. Fixes after the AI-CHECK review

My prompt: My work was returned due to not passing the AI-check can you explain to me simply and efficiently how to fix it

AI response (summary): Your work was returned because it did not pass the check, this is what you should do to fix it:
- Update the main component diagram (BackendandInterfaces.puml and its SVG):
- Remove IPaymentGateway (the PS ..> IPG link) and the TW ..> IRepo dependency.
- Add CatalogService providing the ICatalog interface, along with the dependencies APIGateway ..> ICatalog and CatalogService ..> IRepo.
- Add a system boundary with the external PaymentGateway placed outside of it.
- Regenerate the BackendandInterfaces.svg file after updating the .puml source.

In DEFENSE.md, replace the reference to ea7e482 (the initial commit that introduced the defects) with the actual commit SHA that fixes the diagram.
- Clean up outdated leftovers in spec.md:
- Delete the old dependency list at spec.md:61–66 (including PaymentService -> IPaymentGateway (PaymentGateway) and TimeoutWorker -> IRepository (DataAccessLayer)).
- Double-check that spec.md, tracability.md, and both diagrams use the exact same component and interface names.
- Add entry ports and move criteria into spec.md:
- Show explicit ports for external entry points: HTTPS to APIGateway and the webhook to PaymentService (Topic 11).
- Move the project intent and acceptance criteria that are currently only in DEFENSE.md (Section 4) into spec.md.

Fix the AI log, ADR, DEFENSE.md workflow
- Save verbatim AI prompts and responses in an ai/ folder.
- Format DEFENSE.md as a table following DoD §4 and attach it to the Google Classroom submission.
