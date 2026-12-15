AI interaction log

This is the list of all interactions with my AI that were used to assist me with this lab. Prompts are translated from Ukrainian(like i mentioned in previous labs).

1. Gap analysis of the draft
Prompt:

"Analyze my Lab 4 draft (activity diagram, spec, audit) against the lab requirements, the Lab 2 scenarios and the Lab 3 sequence diagrams. Check: completeness of transitions, reachability of states, correctness of conditions, fork/join, and for every message who sends it, who receives it and what the process does without a response. List the gaps and ask me clarifying questions."

Outcome:
- Message names and payloads differ from Lab 3 (result / succeeded / amount instead of status / success / declined), and submitOrder has different signatures in different places.
- The "webhook within 15 minutes?" decision makes the late-webhook branch unreachable, and an invalid signature ends the process although the order is still pending.
- The fork/join in order creation is not real parallelism: the total depends on unit_price from the other branch.
- Missing End nodes (Customer lane after initiatePayment, the 400 / 403 branches) and no path for an abandoned payment.


2. Check of the corrected version
Prompt:

"Check my corrected diagram: do all messages match Lab 3, does every branch end in an End node, and does the audit list the real differences from my first draft?"

Outcome:
- The corrected diagram renders without errors, every flow ends in an End node (except the 401 loop, which is intentional), and the message names match Lab 3. M4 is the only message that is not in the sequence diagrams, and it is documented in spec.md.
