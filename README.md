# ClearPay: invoice review that shows its evidence

**Live prototype:** https://chukunju.github.io/clearpay-invoice-review/

**Persona:** SMB Finance and Ops Managers who review vendor invoices.

## The problem
The assignment scenario says 68% of beta teams stop using an AI copilot by Week 3: they lose trust, don't know when to check, and wait too long for value. In our one invoice-focused interview so far, an analyst estimated 3 to 4 hours a week spent clearing invoices, with repeated approvals and slow vendor setup.

## Key idea: verify once, share the proof
In our interview, approvers came back to the analyst to ask whether an invoice was correct.

- **Today:** analyst checks → approvers ask again → each approval waits.
- **With ClearPay:** evidence is checked → the requester confirms usage → one approval summary travels with the invoice → each approver still decides.

No approval level is removed. Whether this reduces repeat questions is untested.

## How ClearPay is designed to solve it
| Problem | What ClearPay does |
|---|---|
| One confident mistake breaks trust | Shows the source for each check; does not guess unreadable totals or pick between conflicting prices |
| Nobody knows when to check | Separates invoices that match from those that need attention, and says why |
| Value comes too slowly | Starts with a shared inbox and one contract, with no vendor portal |
| Later approvers ask the same questions | Provides an approval summary with proof and usage confirmation |

A person makes every decision.

ClearPay is designed to reduce repeated verification while keeping evidence, accuracy checks and human control.

## What is different from the tools we tested
ChatGPT, Gemini and Microsoft Copilot all held both test invoices and did not guess. Our difference is **not** better answers. In our short tests, we typed the facts in by hand, and the answers were not tied to an approval step or an audit log. ClearPay is designed to connect the check, the proof, the decision and the record in one flow. We did not test these tools' paid or integrated setups.

## Why it could matter
Finance and ops teams could spend their review time on exceptions instead of rechecking everything. This is a hypothesis: we will measure it in Shadow Mode and Assisted Review.

## Files
1. [User research](01_user_research.md)
2. [Competitive teardown](02_competitive_teardown.md)
3. [PRD and strategy](03_prd_and_strategy.md)
4. [Metrics and experiment](05_metrics_and_experiment.md)

## Try the prototype
1. Use the sample inbox, then the sample contract.
2. Approve the clean Northwind invoice.
3. In the Inbox, resolve the Relaybird price conflict.
4. Try the Paperline limit, the unreadable Cloudfern scan and the missing Brightdesk contract.
5. Reopen a decided invoice to see its approval summary.
6. Open the audit log.

## Limits
- All vendors, data and AI results in the prototype are mocked.
- Progress is saved in your browser only. Use Restart demo to clear it.
- Research: 1 interview (a business analyst) and 1 written reply (a consultant), so short of the 3 interviews asked for. Only the analyst covers invoices.
- AI tools helped build the prototype and draft the documents.
