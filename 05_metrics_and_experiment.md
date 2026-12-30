# Metrics and experiment

All targets are proposals to be revised after Shadow Mode. The only baseline given is from the assignment scenario: 68% of beta customers stop using the product by Week 3.

| Type | Metric | Baseline | Target and window |
|---|---|---|---|
| North Star | Invoices correctly resolved using ClearPay per active team per week, confirmed after a 30-day audit window | None yet; measure in week 1 of Assisted Review | Upward trend over 4 weeks, read per active team |
| Activation | New teams reaching their first checked invoice within 2 minutes | None yet | 70% of teams that sign up, over 4 weeks |
| Retention | Teams still reviewing invoices in Week 3 | 32% (100% minus 68%) | 50% for the first cohort |
| Guardrail: silent error rate | Wrong invoices ÷ audited invoices marked "all checks passed" | None yet | Under 1%, audited weekly |
| Guardrail: override rate | AI suggestions rejected or corrected ÷ suggestions reviewed, split by reason (AI error, business exception, missing data) | None yet | Under 15% AI-error overrides over 4 weeks; an override is not always a failure |

Also track median active review time per invoice, before and after ClearPay. One baseline so far: Interview 1 estimated 3 to 4 hours per week on invoices over the past 3 to 4 months (self-reported). Target: under 1 hour per week after 4 weeks of Assisted Review.

## Ship-or-kill rule: Shadow Mode to Assisted Review
In Shadow Mode the AI checks invoices, but users don't see its verdict and work as usual.

**Window:** 4 weeks and at least 100 invoices, pooled across beta teams.

**Metric:** agreement between the AI verdict and the audited human decision.

- **Ship:** agreement is 95% or higher, and no wrong invoice was marked "all checks passed".
- **Extend once by 2 weeks:** agreement is 90% to under 95%, with no such miss.
- **Stop and fix:** agreement is below 90%, or any wrong invoice was marked "all checks passed".

**Limit of this test:** zero misses in 100 invoices still allows a true miss rate of up to about 3% (95% confidence). It is enough for Assisted Review, where a person decides, but not for auto-approval. The 1% silent error target needs about 300 clean invoices to support.

## Staged rollout (stretch)
| Stage | Who decides | Hypothesis | Sample and window | Move forward when | Go back when |
|---|---|---|---|---|---|
| 1. Shadow | Person, without seeing the AI | The AI agrees with audited decisions at least 95% of the time | 100+ invoices, 4 weeks | Ship rule above is met | Not applicable |
| 2. Assisted Review | Person, with evidence | Median review time falls by at least 50% against the team's manual time, with no more errors | 300+ audited "all checks passed" invoices, at least 8 weeks | No silent errors in 300, and time target met | Any wrong payment traced to a missed check, or AI-error override rate above 15% for 2 weeks |
| 3. Selective Auto-Approve | AI for eligible invoices only | Eligible invoices can skip review with a silent error rate under 1% | First 4 weeks: every auto-approval audited; then a random 10% | Widen only after another 300 audited with no error | One wrong auto-approval: pause and return to Stage 2 |

**Eligible for Stage 3:** USD 1,000 or less, recurring vendor with at least 3 correct earlier invoices, signed active contract, exact price match, no change in bank details, usage confirmed. The company must opt in.

### Sample-size logic
To show the true error rate is below 1% with 95% confidence, count only audited invoices marked "all checks passed", not all processed invoices:

| Errors found | Audited invoices needed (approximate) |
|---|---|
| 0 | 300 |
| 1 | 475 |
| 2 | 630 |

This assumes invoices are independent and typical of real use. Repeat invoices from one vendor are alike, so also check results by vendor. A small team gets few invoices, so samples are pooled across beta teams. The 50% time target and the 100-invoice Shadow sample are judgement calls, not power calculations.
