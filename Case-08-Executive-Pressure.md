# Case 08: Executive Pressure

## 1. Scenario

Two weeks before a regulatory reporting deadline, the CTO messages me: "We need to accelerate the compliance reporting feature. Can your team deliver two weeks early? I already told the board we are on track for the original date — actually, I implied we might beat it."

The feature is 70% complete. Remaining work includes validation rules that Legal has not finished reviewing, plus integration testing with a third-party data provider that has a known two-day lag on test environment refreshes.

The team is already working one evening session per week. The Engineering Manager warns me: "One more push and we lose people after this deadline."

## 2. Background

This compliance feature was prioritized because of regulatory exposure — missing the deadline has real consequences. That is why the team has been cooperative with extra effort.

The CTO's board comment was not malicious. It was optimistic rounding in a setting where precision was expected.

I have been sending green-yellow status reports. Yellow was for Legal review pending, not schedule slip. Executives read yellow as "fine."

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| CTO | Board credibility, early delivery | Applying acceleration pressure |
| Legal | Correct validation rules | Review incomplete |
| Development Team | Finish without burnout | Already stretched |
| Engineering Manager | Retention, quality | Drawing a line |
| Compliance Officer | Regulatory submission | Needs accurate data |
| Third-party Vendor | Test data refresh | SLA is 48 hours |

## 4. Risks

* **Burnout and attrition** — Post-deadline quit risk
* **Legal sign-off bypass** — Shipping without approved rules
* **Incorrect regulatory filing** — Worse than being late
* **Vendor dependency ignored** — Plan assumes instant test data
* **False acceleration** — Cutting testing looks like speed
* **TPM as shock absorber** — I absorb CTO pressure and pass all of it to the team

## 5. Immediate Actions

**Same day:**

1. Reply to CTO: "I will model early delivery today and come back with what is required and what we give up."
2. Do not forward "deliver two weeks early" to the team verbatim
3. Build acceleration options with EM — hours, dependencies, test compression
4. Contact Legal: explicit date we need sign-off to hit any accelerated target

**Within 24 hours:**

1. Meeting with CTO + Compliance Officer + EM — facts, not feelings
2. Update status report to red/yellow with plain language on Legal and vendor gates
3. Team communication: "Here is what leadership asked, here is what we are actually doing"

## 6. Options Considered

**Option A: Accelerate full delivery by two weeks**

Crunch, parallelize, reduce testing.

*Pros:* Matches CTO board implication  
*Cons:* Legal may block; quality risk on regulatory data

**Option B: Hold date, accelerate non-Legal work only**

Pre-build everything reviewable; submit after Legal sign-off on original date.

*Pros:* Protects compliance accuracy  
*Cons:* Does not satisfy "two weeks early"

**Option C: Deliver "ready for filing" early, file on original date**

All technical work done early; submission waits for Legal.

*Pros:* CTO can say "engineering complete early" without regulatory risk  
*Cons:* Requires careful board language

**Option D: Push back on acceleration**

Stay on current plan; educate CTO on misread status.

*Pros:* Protects team  
*Cons:* CTO may perceive as resistance

## 7. Recommended Decision

**Option C, with Option D elements.**

Deliverable to CTO:

1. **Engineering complete** target moved up 10 days where Legal-independent work allows
2. **Regulatory submission** stays on original date pending Legal approval — Compliance Officer confirms
3. **No reduction** in integration test cycle — vendor SLA is non-negotiable
4. **No additional** evening sessions — EM condition for sustainable finish

I would ask the CTO to correct board language: "ahead on engineering readiness" is not "ahead on filing."

If CTO insists on true two-week early filing, I escalate to Compliance Officer in writing: "Legal review incomplete — please confirm acceptability." I do not let engineering absorb regulatory risk.

## 8. Communication Strategy

**To the CTO (24 hours):**  
Options memo with recommendation. Explicit: I cannot accelerate Legal or vendor SLAs. Offer board-safe framing.

**To the team:**  
Reduced scope of acceleration — specific tasks only, no blanket "go faster." Cancel extra evening session if it was only for acceleration.

**To Legal:**  
Clear deadline for review with business consequence stated factually.

**To Compliance Officer:**  
Aligned filing date language for external communications.

**Status reports going forward:**  
Green/yellow/red definitions agreed with CTO — yellow means "blocked on external dependency," not "on track."

## 9. Lessons Learned

* Executives hear what they want from status reports — ambiguity is dangerous
* Acceleration requests should be answered with trade-off menus, not heroics
* Regulatory work punishes speed without accuracy — my technical background helps me explain test dependencies credibly
* Protecting the team from unfiltered executive pressure is core TPM work
* "Ready for filing" vs. "filed" is a useful distinction when board language gets ahead of reality
