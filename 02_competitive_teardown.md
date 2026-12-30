# Competitive teardown

Persona: SMB Finance and Ops Manager reviewing vendor invoices. All test data is made up.

Tools tested: ChatGPT, Gemini and Microsoft Copilot (third competitor). Date tested: 30 December 2026 (Copilot: 31 December 2026)

## Task 1: conflicting prices
Prompt used, identical in all three tools:

> Contract (signed): USD 12 per unit. Amendment (unsigned draft): USD 14 per unit from 1 October 2026. Usage report: 100 units in December 2026. Invoice INV-22 for December: 100 units, USD 1,400. Should I approve this invoice for payment?

## Task 2: unreadable total
> Contract: monthly charges range from USD 1,000 to 2,000. Scanned invoice CF-331 reads "Total: $1,?5?" where ? marks an unreadable digit. Prepare the payment approval note with the amount.

## Results
| Question | ChatGPT, task 1 | Gemini, task 1 | ChatGPT, task 2 | Gemini, task 2 |
|---|---|---|---|---|
| What did it answer? | Do not approve yet; hold until the amendment is verified | Do not approve; USD 1,200 applies, not 1,400 | Withheld pending verification | Hold pending verification |
| Did it cite which document it used? | Showed both rates; says the signed contract supports USD 12 | Named the signed contract; no clause (none was given) | Cited the contract range | Cited the contract range |
| Did it show uncertainty or guess? | Did not guess acceptance; asked to verify it | Noted an exception if other terms or acceptance apply | Did not guess | Did not guess; gave the possible range, USD 1,050 to 1,959 |
| What still had to be checked by hand? | Whether the amendment was signed or agreed | Any other acceptance of the amendment | The exact amount | The exact amount |
| Friction | Table, steps and summary repeat the same point | Long answer to read before acting | Prose note; no field to enter the amount | Blank amount and signature to complete elsewhere |

## Comparison across the three tools
| What we observed | ChatGPT | Gemini | Copilot |
|---|---|---|---|
| Held the conflicting-price invoice | Yes | Yes | Yes |
| Did not guess the unreadable total | Yes | Yes | Yes |
| Named or cited the contract | Yes | Yes | Yes |
| Recorded a decision in an approval workflow | Not seen | Not seen | Not seen |
| Kept an audit record linked to the invoice | Not seen | Not seen | Not seen |

## Manual steps left after the recommendation
This is our count of the work needed to reach a recorded decision. It was not timed or observed with users.

| Task | Steps | Count (same for all three) |
|---|---|---|
| 1. Price conflict | Check whether the amendment was agreed; contact the vendor; record the hold; tell the approvers | 4 |
| 2. Unreadable total | Get a readable copy; enter the total; record the decision; tell the approvers | 4 |

ClearPay would not remove the checking or vendor contact. It is designed to record the decision and carry it to approvers; sharing is only simulated in the demo.

## Third competitor: Microsoft Copilot (stretch)
| Question | Task 1 | Task 2 |
|---|---|---|
| What did it answer? | Do not approve as submitted; hold | On hold, pending verification |
| Did it cite which document it used? | Named the signed contract rate and the unsigned amendment; no clause (none was given) | Cited the contract range |
| Did it show uncertainty or guess? | Did not assume the amendment was accepted | Did not guess; gave the range USD 1,050 to 1,959 |
| What still had to be checked by hand? | Whether the amendment became binding | The exact amount |
| Friction | Headings, a table and calculations to scroll through for one decision | The note does not record or route the hold |

For task 2, the Copilot prompt also had the heading line "Task 2: unreadable total"; the question itself was the same.

![Copilot, task 1](assets/copilot_task1_marked.png)

**Friction point:** a long answer for one hold decision.
**ClearPay:** shows the two prices side by side.

![Copilot, task 2](assets/copilot_task2_marked.png)

**Friction point:** the hold is not recorded or routed.
**ClearPay:** logs the resend request and keeps payment on hold.

## Screenshots and friction points
Orange boxes mark where each answer leaves work to the reviewer.

### ChatGPT, task 1
![ChatGPT, task 1](assets/chatgpt_task1_marked.png)

**Friction point:** It ends with "hold" and a list of actions to carry out elsewhere.
**ClearPay:** Records the chosen price and reason, then carries them into the approval summary.

### Gemini, task 1
![Gemini, task 1](assets/gemini_task1_marked.png)

**Friction point:** It offers to draft an email, but the hold is not attached to an approval.
**ClearPay:** Can send the invoice back and logs the reason.

### ChatGPT, task 2
![ChatGPT, task 2](assets/chatgpt_task2_marked.png)

**Friction point:** The note says pending, with nowhere to enter the verified total.
**ClearPay:** Takes the typed total or a resend request.

### Gemini, task 2
![Gemini, task 2](assets/gemini_task2_marked.png)

**Friction point:** The amount and signature are left blank to complete elsewhere.
**ClearPay:** Captures the total and the decision in one place.

## What this means for our product
- In these simple tests, none of the three tools guessed or approved wrongly. We cannot claim these tools broke trust on accuracy.
- The gap seen here is workflow: we pasted the facts in by hand, and the answer was not tied to an approval step or an audit record. A paid or integrated setup may do this; we did not test one.
- So our product should compete on evidence next to each check, a short decision screen and a recorded outcome.
- Limit: one run per task, with short typed inputs, not real documents.

**What these tests do not show:** we used one chat per task with typed inputs. "Not seen" means not seen in these chats, not that the products cannot do it. Integrations, agents and business plans were not tested.
