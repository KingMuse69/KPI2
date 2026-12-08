AI interaction log (Lab 2)
This is the list of interactions with my AI that were used to assist me with this lab work. Prompts are translated from Ukrainian.

1. Draft review

Prompt:
Analyze my Lab 2 draft (use case diagram, Gherkin scenarios, EARS, NFR, traceability matrix): find ambiguities, include/extend mistakes, and inconsistencies with the Lab 1 data model and with the lab requirements.

Outcome:
UC-07 (gift certificate) contradicts the "Out of scope" section: the data model has no discounts.
"Cart" in the requirements and scenarios does not exist in the Lab 1 data model.
The Payment creation rule in REQ-05 and Scenario 2 did not match; scenarios contained "OR" (two paths in one scenario).
UC02 include UC03 is wrong: UC-03 also covers editing and deleting addresses, which does not happen on every checkout.
Spec sections did not follow the order required by the lab (UC → scenarios → requirements); the audit section had no top-3 discrepancies.

2. Corrections

Prompt:
Fix the issues found and tell me in which order to commit them.

Outcome:
Spec and diagram corrected; commit order: spec changes first, then diagram synchronization.
