# PRD and strategy

## Problem
Reviewers recheck every invoice because nothing tells them which ones are risky. The same checks are then repeated by several approvers.

## Target segment
Finance and Ops Managers at SMBs who review recurring vendor invoices and rely on team members to confirm usage.

**Job to be done:** When an invoice arrives, show me whether it matches what we agreed and used, with proof, so I can decide quickly and spend time only on exceptions.

## From research to decisions
| Finding (Interview 1) | Product decision |
|---|---|
| Approvers come back to ask if the invoice is correct | Shared approval summary |
| AI invoice workflow failed on edge cases and lost trust | Block unsupported recommendations; show what is missing |
| Vendor onboarding was difficult; vendor would not upload manually | Shared email intake instead of a mandatory vendor portal |
| Money and compliance are at risk | A person authorises every payment |
| Important outputs are verified; low-priority ones are skimmed | Risk-based review |

Interview 2 (a consulting role, written answers) also reported checking by risk and wanting sources. It did not cover invoices, so the invoice findings rest on one person.

## Sprint scope (1 AI Engineer, 1 Full-Stack Engineer, 4 weeks)
| Feature | What ships |
|---|---|
| 1. Invoice intake | A shared email inbox. Extract vendor, amount, quantity, period and invoice number |
| 2. Evidence-backed matching | Compare with a manually uploaded contract or purchase order; check duplicates and yearly limits; cite each source |
| 3. Review, override and audit log | Exceptions explained, reviewer confirms usage, reasons captured, amount confirmation above $1,000, a shared approval summary with approval history that travels to every approver (the key differentiator; all approval levels stay) |

Plan: week 1 intake, week 2 matching, week 3 review and log, week 4 Shadow Mode testing.

Bank-detail and usage checks need data from other systems. In this sprint, bank details are compared with earlier invoices and the reviewer confirms usage.

## Acceptance criteria
Proposed targets, to be tested on 50 sample invoices before Shadow Mode.

| Feature | Done when |
|---|---|
| 1. Invoice intake | At least 95% of fields are extracted correctly from readable invoices; unreadable fields are left blank, never guessed |
| 2. Evidence-backed matching | Every passed check shows its source; all seeded price conflicts, duplicates and limit breaches are flagged; a missing contract blocks "all checks passed" |
| 3. Review, override and audit log | No approval without usage confirmation; rejections and overrides require a reason; above $1,000 goes to an authorised Finance approver; every decision is logged and appears in the summary |

## Ownership
| Week | AI Engineer | Full-Stack Engineer |
|---|---|---|
| 1 | Field extraction and test set | Shared inbox intake and invoice storage |
| 2 | Contract matching and source citations | Contract upload, duplicate and limit checks |
| 3 | Uncertainty and conflict handling | Review screen, approval summary and audit log |
| 4 | Accuracy testing and error analysis | Shadow Mode setup, permissions and fixes |

## Why $1,000
The assignment gives paying an invoice above $1,000 as an example of a high-stakes action, so we use it as a starting policy. It is not based on research or risk data. Each company should set its own limit, and Finance should review ours after Shadow Mode.

## Anti-roadmap
| Cut | Reason |
|---|---|
| Auto-approval and auto-payment | Risk: a wrong payment is hard to reverse, and accuracy is unproven |
| Vendor portal and automatic vendor profiles | Effort and adoption: in Interview 1, a vendor would not upload invoices manually |
| Ledger and payment integration | Effort: each system needs its own integration and testing |
| Company-wide contract search | Effort and risk: access rules, and an old version could be picked |

## AI failure matrix
| Situation | UX pattern | Exact microcopy | Fallback | Feedback signal |
|---|---|---|---|---|
| Unreadable input | No guessed value; ask for it | "Part of this scan is unreadable. I won't guess the amount. Type the total from the original, or ask the vendor to resend." | Manual entry or resend; nothing is paid | Field corrected, resend requested |
| Sources conflict | Show both sources side by side; no recommendation | "The contract and the amendment give different prices. I can't tell which one applies, so I haven't picked one." | Reviewer chooses and gives a reason, or sends it back | Source chosen and reason |
| User overrides the AI | Require a reason, then respect the decision | Sending back: "Why not? (required)". Rejecting an escalation: "Justification or reason for override (required)" | Decision is logged; an overridden limit is flagged for Finance | Override rate and reasons |
| High-stakes, can't be undone | Retype the amount, then route to an authorised Finance approver | "Above $1,000, an authorised Finance approver must also approve. Typing the amount confirms your intent; it does not authorise payment." | Cancel returns to review | Cancellations and mismatched entries |

## Two more failure cases (stretch)
Missing data is demonstrated in the prototype with the Brightdesk invoice. The slow-response case is designed but not built.

| Situation | UX pattern | Exact microcopy | Fallback | Feedback signal |
|---|---|---|---|---|
| Response slower than 8 seconds | At 8 seconds, show progress and let the reviewer leave | "Still checking this invoice. You can carry on; I'll keep it in your inbox as 'Checking'. Nothing will be approved in the meantime." | Stop at 60 seconds; offer retry or manual review with the invoice and contract side by side | Response time, retries, switches to manual |
| Missing data (no contract or usage record) | Name the missing item; block the "all checks match" label | "I couldn't find a contract for this vendor, so I can't check the price. Upload it, or review this invoice manually." | Manual review, logged as unverified | Missing item type, uploads, manual approvals per vendor |

## Trade-offs to defend
- **Speed or safety:** we keep a human decision on every invoice and save time by shortening each review.
- **Coverage or accuracy:** only invoices with an uploaded contract or purchase order are matched.
- **Fewer approvers:** the product supports one reviewer with evidence. Removing approval levels is a company policy decision.

## Open questions for interviews
- Which check takes the longest?
- What would an approver need to see to stop rechecking?
- Is the $1,000 confirmation threshold right?
