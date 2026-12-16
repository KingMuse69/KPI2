1. Place in the chain
Lab1 (data) -> Lab2 (requirements) -> Lab3 (interaction) -> Lab4 (process) -> Lab5 (component architecture).

The component diagram puts the four previous models into one nice structure. Every component has an owner in one of the earlier models, every dependency matches a message in the sequence scenarios (With the exception of ICatalog, that one comes from use cases that Lab 3 does not exactly describe in depth), and every entity has a component that owns it.

---

2. How the model integrates all my previous labs

- Lab1 (ER): There7 entities. Order, OrderItem and Address belong to OrderService; Payment belongs to PaymentService; Theme and Set belong to CatalogService (OrderService only reads Set.price). The Customer identity comes from the token that APIGateway validates (registration is out of scope in Lab 2). Everything goes through DataAccessLayer to PostgreSQL.
- Lab2 (Requirements): actors, REQ-01 to REQ-09, NFR-01 to NFR-07, SC-01 to SC-06. Examples: WebUI covers NFR-01 and NFR-06; APIGateway covers the load limit (HTTP 429, NFR-03) and TLS from NFR-05; PaymentService covers the HMAC-SHA256 signature from NFR-05; TimeoutWorker covers REQ-07; OrderService covers the transaction from NFR-07; Node.js and PostgreSQL cover NFR-07.
- Lab3 (Interaction): participants and messages of scenarios SC-01…SC-06. Every message became a dependency with a named interface (validateToken, createOrder, getOrderForPayment, markOrderPaid, markOrderPaymentFailed, cancelExpiredOrders). The webhook goes directly to PaymentService.
- Lab4 (Process): lanes and steps. The lane "Payment Gateway" became the external system X-01, the lane "BrickVault System" was split into APIGateway, OrderService, PaymentService and TimeoutWorker, and the payment timer became a separate component.

---

3. What is agreed

- The main scenario (order creation, payment, decline, timeout, rejected requests) is traced from start to end: REQ-01 to REQ-09, SC-01 to SC-06, Lab 3 diagrams, Lab 4 steps, components C-02, C-03, C-04, C-05 and X-01.
- The boundary is clear and there is only one external system, PaymentGateway. SMS, email, OAuth and a calendar were not invented.
- All 6 interfaces (IRestAPI, IOrderManagement, ICatalog, IWebhook, IRepository, ISqlStorage) have a provided side and a required side, with no dangling interfaces.
- The route of the webhook (directly to PaymentService, signature check there) is the same in Lab 2 NFR-05, Lab 3 SC-02 / SC-03, Lab 4 M5 and the architecture.

---

4. Intent & Criteria

- The intent is to Design the component-level architecture (C-01 to C-08 and the external system X-01) for the LEGO BrickVault store, so that it will:
1) cover the order and payment lifecycle (Lab 1–4)
2) isolates data access through DataAccessLayer to PostgreSQL
3) handles the asynchronous entry point (the payment webhook) securely (NFR-05).

---

5. What mismatches the audit found

- Outbound call PaymentService → PaymentGateway (IPaymentGateway) had no counterpart in Lab 3/4.
	- Problem: in Lab 3/4 the customer pays on the gateway page (M4) and BrickVault only receives the webhook (M5).
	- Resolution: removed the dependency and the interface, and documented the assumption in spec.md (section 6).
	- Commits: c64aa21(spec), effd685, ea7e482(diagram).

- No provider for UC-01, UC-03, UC-04, UC-06, and the entity Theme had no owner.
	- Problem: IRestAPI promised these use cases, but no component served them.
	- Resolution: added CatalogService (ICatalog); address operations were assigned to OrderService, as in Lab 3; UC-06 reuses createOrder.
	- Commits: c64aa21(spec), effd685, ea7e482(diagram).

- Interface contracts and one dependency differed from Lab 3/4.
	- Problem: the webhook had amount and succeeded (Lab 3/4: status = success / declined, no amount); markOrderFailed, expireOrder and validateSession instead of markOrderPaymentFailed, cancelExpiredOrders and validateToken; TimeoutWorker bypassed OrderService through IRepository.
	- Resolution: aligned the names with Lab 3 and removed the extra dependency.
	- Commits: c64aa21(spec), effd685, ea7e482(diagram).

- Other fixes: added the Guest actor to the context diagram, added a system boundary to BackendandInterfaces, and corrected Lab 4 node names in traceability.md.

---

6. ADR — payment integration without an outbound call

- Alternatives: (A) PaymentService calls PaymentGateway to create a payment session (IPaymentGateway). Pros: the gateway can get the amount from BrickVault, which is a typical integration. Cons: a new interface and a new message that do not exist in Lab 3/4. (B) Keep the Lab 3/4 flow: the customer pays on the gateway page and BrickVault will only receive the webhook. Pros: the architecture matches the interaction and process models exactly, with one fewer dependency. Cons: how the gateway learns the order amount is not modeled.
- Decision: option B, with the amount question written down as an assumption in spec.md.

---

7. Verification & Traceability

- I checked the trace chains in traceability.md: ER entities (Lab 1) and requirements (Lab 2) are mapped to sequence steps (Lab 3) and process activities (Lab 4), and every component and interface has a source in an earlier model.
- Compared the names of the interface operations with Lab 3 call by call; the table "Interfaces to Lab 3/4 Messages" in traceability.md shows the result.
- spec.md stays short; the detailed traceability is in traceability.md.
- The rendered SVG files were checked against the .puml files.

---

8. AI usage
AI was used to analyze my draft and to suggest different options. I checked the findings, decided what to accept and made the changes myself. The Data i instructed was sorted into table with the help of Ai, Prompts and results are in prompts.md.
