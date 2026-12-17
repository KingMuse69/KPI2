# ADR: Payment integration without an outbound call to PaymentGateway
* Status: accepted
* Related: UC-05, NFR-05, Lab 3 SC-02 / SC-03, Lab 4 M4 / M5, spec.md section 6

## Context and Problem Statement
How should PaymentService integrate with the external PaymentGateway? In Lab 3/4 the customer pays on the gateway page (M4) and BrickVault only receives the webhook (M5).

## Decision Drivers
* The architecture must match the interaction (Lab 3) and process (Lab 4) models.
* Fewer dependencies and interfaces without a counterpart in earlier models.

## Considered Options
* Option A: PaymentService calls PaymentGateway to create a payment session (IPaymentGateway).
* Option B: keep the Lab 3/4 flow: the customer pays on the gateway page and BrickVault only receives the webhook.

## Decision Outcome
Chosen option: "Option B", with the amount question written down as an assumption in spec.md (section 6).

### Consequences
* Good: the architecture matches the interaction and process models exactly, with one fewer dependency and no IPaymentGateway interface.
* Bad: how the gateway learns the order amount is not modeled. If needed later, it will require a new interface and a new Lab 3/4 message.

## Pros and Cons of the Options

### Option A: outbound call (IPaymentGateway)
* Good: the gateway can get the amount from BrickVault, which is a typical integration.
* Bad: a new interface and a new message that do not exist in Lab 3/4.

### Option B: webhook only
* Good: matches Lab 3/4; one fewer dependency.
* Bad: the order amount flow is not modeled.
