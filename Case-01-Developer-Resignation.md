# Case 01: Developer Resignation

## 1. Scenario

On a Tuesday morning, I learn that our senior backend developer — the person who built most of the payment integration module — has submitted their resignation. Their last day is in two weeks. We are mid-sprint, three stories depend on changes in that module, and the next release is scheduled in four weeks.

The team is quiet in standup. One junior developer asks, "Are we still hitting the release date?"

In this situation, my first priority would be understanding the actual business impact before making promises to stakeholders.

## 2. Background

The project is a B2B SaaS platform migrating customers to a new billing engine. The payment integration is not a nice-to-have feature — it is the core of the release. The departing developer also owns the deployment runbook for that service and is the only person who has debugged the third-party API quirks in production.

We knew they had been interviewing. I had flagged bus-factor risk in the last retrospective, but we prioritized feature work over documentation because of deadline pressure. That decision is now coming due.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| Product Owner | Release date, customer commitments | Anxious, asking for certainty |
| Engineering Manager | Team stability, knowledge transfer | Wants a structured handover plan |
| Departing Developer | Clean exit, not blamed | Cooperative but checked out |
| Junior Developers | Clarity on ownership | Uncertain who picks up the work |
| Customer Success | Customer communication | Needs to know if dates move |
| CTO | Delivery risk, long-term staffing | Expects options, not panic |

## 4. Risks

* **Knowledge loss** — Tribal knowledge in payment integration may not transfer in two weeks
* **Quality regression** — Rushed handover increases bug risk in a revenue-critical path
* **Team morale** — Remaining developers may absorb unsustainable workload
* **Missed release** — Customer migration commitments may slip
* **Blame dynamics** — Team may point at the departing developer instead of addressing systemic risk
* **Incomplete documentation** — Runbooks and edge cases may not exist in usable form

## 5. Immediate Actions

**First 4 hours:**

1. Private conversation with the departing developer — ask what they are willing to document and pair on before leaving
2. Map every story, bug, and deployment step they currently own
3. Pull the engineering manager into a 30-minute risk assessment — no stakeholders yet
4. Freeze non-critical changes to the payment module until ownership is reassigned

**First 48 hours:**

1. Create a handover checklist: code areas, environments, credentials, known issues, test scenarios
2. Schedule daily 90-minute pairing sessions for the remaining two weeks
3. Identify the strongest internal candidate to take primary ownership — with EM approval
4. Draft a release impact assessment with three scenarios: on-time, one-week slip, two-week slip

I would not announce a new release date externally until I have engineering input on the handover plan.

## 6. Options Considered

**Option A: Keep the original release date**

Push the team to absorb the work. Pair aggressively and defer non-critical scope.

*Pros:* Honors customer commitments  
*Cons:* High burnout risk, likely quality issues, unfair to remaining team

**Option B: Slip the release by 2–3 weeks**

Use the time for proper knowledge transfer and controlled testing.

*Pros:* More realistic, reduces production risk  
*Cons:* Customer Success must renegotiate expectations, PO may push back hard

**Option C: Hire a contractor immediately**

Bring in external help to maintain velocity while internal knowledge transfers.

*Pros:* Adds capacity quickly  
*Cons:* Onboarding lag, expensive, contractor won't have historical context

**Option D: Descope the release**

Ship billing migration without the full payment enhancement set.

*Pros:* May preserve date for core functionality  
*Cons:* Requires PO and customer alignment, may reduce business value

## 7. Recommended Decision

I would recommend **Option B with elements of Option D**.

Specifically:

1. Negotiate a **2-week release slip** with Product and Customer Success
2. **Descope two non-critical payment stories** that the departing developer was sole owner of
3. Assign one internal developer as primary owner with structured pairing in weeks 1–2
4. Request budget approval for a **short-term contractor** only if pairing reveals gaps we cannot close internally in time

This is not the heroic answer. It is the answer that protects production, the team, and customer trust. A billing bug in production costs more than a two-week delay.

## 8. Communication Strategy

**To the team (same day, in person or video):**  
Acknowledge the situation directly. Share the handover plan, new ownership, and that I will shield them from premature date commitments. No blaming the departing developer.

**To the Product Owner (within 24 hours):**  
Present the impact assessment with three scenarios. Lead with recommended slip + descope. Bring the story map showing what still ships.

**To Customer Success (after PO alignment):**  
Provide customer-facing talking points: what is unaffected, what moves, why quality is the reason.

**To the CTO (after internal alignment):**  
Short briefing: risk, decision, ask (contractor budget if needed). Do not dump the problem — bring a recommendation.

**To the departing developer (ongoing):**  
Respectful, structured asks. Specific documentation tasks with deadlines. Thank them for cooperation.

## 9. Lessons Learned

* Bus-factor risk is a project risk and should be tracked like any other dependency
* "We will document later" is almost always a lie under deadline pressure
* My technical background helps here — I can read the payment module and identify what actually needs handover vs. what looks scary on paper
* Promising the original date to calm stakeholders would have made me the person who lied to everyone, including the team
* Exits are normal; unprepared exits are a process failure, not a personal betrayal
