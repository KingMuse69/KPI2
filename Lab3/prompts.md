AI interaction log (Lab 3)
This is the list of interactions with my AI that were used to assist me with this lab work. Prompts are translated from Ukrainian.

1. Gap analysis of the draft
Prompt:

"Analyze this draft against the Lab 3 requirements, the Task 1 ER model and the Task 2 scenarios and requirements (REQ-01…09, NFR-01…07). List the gaps and inconsistencies."

Outcome:

- SC-04 starts from an abstract "System": nobody triggers the timeout (REQ-07 does not say who).
- SC-02 and SC-03 ignore the webhook signature check (NFR-05) and the case of an order that is not pending_payment any more ("Out of scope": late confirmations).
- "Backend" and "DB" do not correspond to the entities and services of the Task 1 model.
- Most diagrams have no alt/opt/loop, and in SC-05 and SC-06 the activation bar ends inside one branch.

2. Check of the corrected version

Prompt:
"Check my corrected spec and diagrams: do activation bars continue across the fragments? Does every diagram have at least one alt/opt/loop? Do the steps match the Gherkin scenarios?"

Outcome:
- Confirmed that every diagram has a fragment and that activation bars of OrderService, PaymentService and Database are not interrupted inside a single branch.
- Pointed out that the extra webhook branches (invalid signature, non-pending order) are not in the Gherkin scenarios; I documented them in section 4 of spec.md with the NFR / "Out of scope" source.
