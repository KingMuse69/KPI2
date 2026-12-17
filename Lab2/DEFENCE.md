| DoD Criterion | How Addressed in Lab 2 | Evidence / Location |
| :--- | :--- | :--- |
| Depth on one UC + 6 Gherkin scenarios | UC-02 ("Place and pay for an order") detailed with single-trigger scenarios SC-01 to SC-06. | Lab2/spec.md |
| Testable EARS & numeric NFRs | REQ-01 to REQ-09 define exact statuses, values, and Ukrainian messages; NFR-01 to NFR-07 specify limits, greater than 500 session behavior, and p95 window/sample size. | Lab2/spec.md |
| Acceptance criteria in spec.md | Explicit acceptance criteria and include/extend rationale are placed directly in spec.md (kept concise, ~1 page). | Lab2/spec.md |
| M:N traceability & uncovered UCs | Many-to-many requirement-to-scenario matrix and explicit reasons for UC-01, UC-03, UC-04, UC-06. | Lab2/spec.md |
| Real audit & top-3 mismatches | Fixed gift certificate (6526f73, c6179da), removed "cart" across spec/EARS/out-of-scope (6526f73, ac28397, ad5fe20), and separated declined vs. 15-min timeout (ac28397). | Lab2/spec.md, git history |
| Honest AI log & MADR ADR | prompt/response is stored in Lab2/prompts.md (AI used for gap analysis, It also suggested the idea of fixed commits, which i decided to utilize prior to this current version); architectural decision with consequences recorded in MADR format. | Lab2/prompts.md, Lab2/ADR |
| Alignment with Lab 1 & diagram check | Entities (Theme, Set, Customer, Address, Order, OrderItem, Payment), 1:0..1 payment link, and 3NF rules match Lab 1; PNG matches .puml. | Lab1/spec.md, Lab2/useCaseDiagram.puml, Fixed_Diagram_Lab2.png |
