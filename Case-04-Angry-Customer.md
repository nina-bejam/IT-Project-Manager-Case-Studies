# Case 04: Angry Customer

## 1. Scenario

Our largest enterprise customer — roughly 12% of ARR — escalated to their executive sponsor after a data sync failure caused incorrect reporting in their quarterly board deck. Their VP sent an email copied to our CEO: "This is the third incident in two months. We need a root cause, a permanent fix, and a call with your leadership by end of week."

Customer Success is in damage control mode. Engineering says the bug is fixed in production but the customer's historical data was not automatically corrected. The customer wants a written remediation plan by tomorrow.

I am the TPM for the integration platform. The CEO has not asked me to join the exec call yet, but Customer Success wants me on every customer thread immediately.

## 2. Background

This customer was an early adopter of our analytics sync feature. They have a complex custom field mapping that was implemented six months ago under aggressive timeline pressure. Testing covered happy-path scenarios; edge cases around partial batch failures were under-documented.

The three incidents in two months are related but not identical:

1. Delayed sync (performance)
2. Duplicate records (logic bug — fixed)
3. Incorrect aggregation on failed batch retry (current issue)

The customer is not being unreasonable. They are embarrassed in front of their board.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| Customer VP | Accountability, board credibility | Publicly angry |
| Customer Success Director | Retention, relationship | Wants fast answers |
| CEO | Reputation, exec relationship | Copied on email |
| Engineering Lead | Technical fix, data correction | Fix deployed, backfill unclear |
| Legal / Account Management | Contract obligations, concessions | Watching closely |
| My Team | Sustainable pace, clear priorities | Anxious about blame |

## 4. Risks

* **Churn** — Enterprise logo loss affects revenue and referenceability
* **Over-promising** — Committing to backfill timeline before engineering validates effort
* **Reactive engineering** — Team drops planned work without prioritization framework
* **CEO improvisation** — Exec call happens without internal alignment on facts
* **Concession spiral** — Free services promised without approval
* **Trust collapse** — Customer interprets any vague response as evasion

## 5. Immediate Actions

**First 4 hours:**

1. Internal war room with CS, Engineering Lead, and me — **facts only**: timeline of three incidents, current state, what is fixed vs. what is not
2. Draft a customer-facing incident summary — no marketing language
3. Ask Engineering: can historical data be corrected automatically, manually, or not at all? Need effort range, not a promise
4. Tell CEO's office: "We are preparing a remediation plan for your review before it goes to the customer"

**First 24 hours:**

1. Deliver internal remediation plan draft: root cause, fix status, data correction approach, validation steps, communication cadence
2. Propose exec call agenda — customer speaks first, we listen, then present plan
3. Assign single customer communication owner (CS Director) — engineering feeds facts to TPM/CS, not directly to customer email threads

I would not let engineers reply directly to the customer's VP email without coordination.

## 6. Options Considered

**Option A: Apologize and promise full data backfill in 48 hours**

*Pros:* Customer may calm down quickly  
*Cons:* We may not be able to deliver; destroys credibility if we miss

**Option B: Exec call first, written plan second**

*Pros:* Relationship repair through listening  
*Cons:* Customer asked for written plan by tomorrow — ignoring that feels dismissive

**Option C: Written plan tomorrow + exec call within 48 hours**

*Pros:* Meets customer ask, allows internal validation  
*Cons:* Requires disciplined internal alignment fast

**Option D: Offer service credits / professional services**

*Pros:* Shows goodwill  
*Cons:* Must be approved; does not replace technical remediation

## 7. Recommended Decision

**Option C**, with controlled elements of Option D if Account Management approves.

Written plan tomorrow includes:

1. **Root cause** in plain language (failed batch retry double-counted partial records)
2. **Fix status** (deployed, monitoring metrics attached)
3. **Data correction plan** with honest timeline — if backfill is 5 days, say 5 days
4. **Validation approach** — how customer confirms board-level numbers before next cycle
5. **Cadence** — weekly status until 30 days clean
6. **Single point of contact** on our side

Exec call agenda: listen → confirm understanding → walk through plan → agree on success criteria.

I would push back internally on any sentence that says "this will never happen again." Say "we are addressing the failure modes we have identified."

## 8. Communication Strategy

**To the customer (via CS, within 24 hours):**  
Written remediation plan. Tone: accountable, specific, no defensiveness. Acknowledge board impact without being performative.

**To the CEO (before customer send):**  
15-minute briefing with the doc. Flag what we can and cannot commit to. Request aligned messaging on exec call.

**To Engineering:**  
Protect focus time for backfill work. Clear priority: this customer remediation is P0 for the week — **with** explicit descope of something else.

**To the team:**  
No blame narrative. This is a systems and testing gap, not one developer's fault.

**On the exec call:**  
I would attend as the person who knows timeline and coordination. Engineering Lead owns technical credibility. CEO owns relationship and concessions.

## 9. Lessons Learned

* Enterprise anger is often embarrassment translated into demands — listening is not optional
* My job is to prevent the gap between what CS promises and what Engineering can deliver
* "Fixed in production" is not the same as "customer pain is resolved"
* Written plans build trust when they include uncomfortable timelines
* Early adopters under timeline pressure become tomorrow's escalations if edge cases are skipped
