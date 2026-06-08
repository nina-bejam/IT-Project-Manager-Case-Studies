# Case 07: Unrealistic Deadline

## 1. Scenario

The CEO announces at an all-hands that our new customer portal will launch on September 30 — "a firm date for our biggest product moment this year." Nobody told the delivery team before the announcement. Today is July 8.

I am TPM for the portal. Based on current velocity, known scope, and team allocation, we are tracking toward mid-October for a quality release. The PO is already being asked by other departments for firm dates for training, marketing assets, and sales enablement.

A director stopped me in the hallway: "You're the PM — just make it happen, right?"

## 2. Background

The portal project started in May with a rough "Q3 launch" target — intentionally vague. Scope includes authentication migration, self-service billing, support ticket integration, and a redesigned dashboard. We have four developers, one designer at 50%, and ongoing production support obligations.

Estimates were story-pointed but never reconciled to a calendar with non-development work: security review, penetration test, UAT, data migration rehearsal.

The CEO's date is driven by a partner co-marketing agreement, but Partner Relations has not confirmed penalties if we slip.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| CEO | Public launch moment | Committed date publicly |
| Product Owner | Scope and readiness | Caught between CEO and team |
| Development Team | Sustainable delivery | Demoralized by surprise |
| Marketing | Campaign timing | Building around Sept 30 |
| Security / Compliance | Review gates | Not scheduled |
| Partner Relations | Co-marketing | Unclear contractual binding |
| Me | Honest plan | Expected to absorb impossible date |

## 4. Risks

* **Quality failure** — Rushed launch with billing or auth bugs
* **Team burnout** — Crunch to hit arbitrary date
* **False readiness** — "Launched" on Sept 30 with critical features behind flags
* **Stakeholder whiplash** — Marketing trains on features that slip
* **My credibility** — If I nod along, team stops trusting me
* **Security bypass pressure** — Someone suggests skipping pen test

## 5. Immediate Actions

**First 24 hours:**

1. Team session — acknowledge the announcement, no toxic positivity; gather facts on remaining work
2. Build a **date-backed plan**: work remaining, dependencies, review gates, realistic calendar
3. Ask Partner Relations: is Sept 30 contractual or aspirational?
4. Ask Security: earliest pen test slot if we submit in two weeks

**Within 48 hours:**

1. Prepare **three delivery scenarios** for leadership: Sept 30 limited launch, mid-Sept beta, mid-Oct full launch
2. Define **MVP for Sept 30** if any date is immovable — explicit feature list
3. Tell the PO we need a joint message: we are not saying "no," we are saying "here is what Sept 30 can mean"

I would not tell the team "we'll figure it out" without a plan. That is how good people quit.

## 6. Options Considered

**Option A: Commit to full scope on Sept 30**

Add overtime, cut testing, hope.

*Pros:* Matches CEO announcement  
*Cons:* Unacceptable quality and burnout risk

**Option B: Limited launch on Sept 30**

Ship dashboard + read-only billing; defer self-service changes and ticket integration.

*Pros:* Public date preserved with honest boundaries  
*Cons:* Marketing and Sales must rewrite narrative

**Option C: Private beta Sept 30, GA mid-October**

Invite-only partners on the date; full launch later.

*Pros:* Co-marketing moment preserved with lower risk  
*Cons:* CEO may see as "soft launch" not "launch"

**Option D: Escalate date change now**

Recommend CEO revise public statement.

*Pros:* Aligns expectations early  
*Cons:* High political cost; may be rejected

## 7. Recommended Decision

**Option C as primary recommendation, Option B as fallback.**

Rationale:

1. Partner co-marketing likely needs a **demonstrable milestone**, not full feature parity
2. Security and pen test gates cannot be skipped — I will state that plainly
3. Private beta preserves CEO date language while protecting production quality

If CEO rejects beta framing, move to Option B with written acceptance of deferred features signed by PO and CEO office.

I would **not** recommend Option A under any circumstances. If forced, I document dissent and required quality compromises in writing.

## 8. Communication Strategy

**To the CEO (via sponsor or direct if invited):**  
One page: original Q3 target vs. Sept 30 public date, three scenarios, recommendation, ask for decision within 72 hours.

**To the team (after leadership direction):**  
Clear scope for target date, explicit descopes, no hidden crunch. "If overtime happens, it is voluntary and time-boxed."

**To Marketing:**  
Feature list for Sept 30 vs. October — force them to update campaigns now, not in September.

**To Security:**  
Book reviews early; I remove bureaucratic blockers on our side.

**Public / all-hands follow-up:**  
CEO or PO reframes Sept 30 as "partner beta milestone" if that is the decision — alignment between public and internal language.

## 9. Lessons Learned

* Dates announced without delivery input are liabilities, not motivations
* My job is to translate story points into calendar reality with gates visible
* "Make it happen" is not a plan — scenarios are
* Limited launch is not failure if limitations are leadership-approved and customer-safe
* Documenting dissent protects the team and my professional integrity when quality is at risk
