# Case 03: Critical Production Bug

## 1. Scenario

At 6:40 AM I get a Slack message: "Orders are failing in production. Error rate spiked to 18%. On-call dev is looking at it."

By 7:15 AM, we know the issue is in the order validation service, but we do not know the root cause. Customer Support is already receiving tickets. The VP of Operations is asking for an ETA to fix and a customer communication draft.

I am the TPM on this product. I am not the best person to read production logs — but I am the person who can keep this from turning into five parallel firefights.

## 2. Background

The order validation service was updated three days ago as part of a routine deployment. The change passed QA and staging. Production traffic patterns are different — higher concurrency during morning order batches.

The on-call developer is strong but junior in this codebase. The senior developer who wrote the validation rules is on PTO until tomorrow. We have a rollback procedure, but rollback affects a feature flag that Marketing is running a campaign on.

This is the kind of incident where technical and business decisions get tangled fast.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| On-call Developer | Fix the issue | Debugging, needs focus time |
| Customer Support | Ticket volume, scripts | Overwhelmed |
| VP of Operations | Downtime duration, customer comms | Demanding ETA |
| Marketing | Campaign feature flag | Does not want rollback |
| Engineering Manager | Correct fix vs. fast fix | Available in 30 minutes |
| Customers / Partners | Order processing | Directly impacted |

## 4. Risks

* **Extended outage** — Every minute increases revenue and trust loss
* **Wrong fix** — Patch that fixes symptoms but not root cause
* **Rollback side effects** — Disabling feature flag breaks active campaign
* **Communication vacuum** — Stakeholders fill silence with assumptions
* **Developer distraction** — Too many people in the bridge call asking for updates
* **Premature promise** — Announcing "fixed in 30 minutes" before validation completes

## 5. Immediate Actions

**First 15 minutes:**

1. Acknowledge the on-call dev — ask what they need, not what they have tried
2. Open a dedicated incident channel with clear roles: **Incident Commander (me)**, **Technical Lead (on-call)**, **Comms (me or delegate)**
3. Post a status template: impact, start time, current hypothesis, next update time
4. Tell Support: "Next update in 30 minutes — do not promise customers a fix time yet"

**First hour:**

1. Pull Engineering Manager into technical decisions only when needed
2. Evaluate rollback as a parallel track — do not wait for root cause if rollback is safe
3. Contact Marketing lead: "If we rollback, campaign impact is X — need decision in 20 minutes"
4. Start a customer impact tally: failed orders, affected regions, revenue estimate if available

I would **not** join the deep technical debugging. I would remove blockers: access, approvals, people.

## 6. Options Considered

**Option A: Rollback immediately**

Revert to previous deployment.

*Pros:* Fastest path to stability  
*Cons:* May disable Marketing campaign feature; may not rollback DB migration if one ran

**Option B: Hotfix forward**

Identify bug and patch in production.

*Pros:* Preserves new functionality  
*Cons:* Unknown time to fix; risk of second bad deploy

**Option C: Feature flag toggle only**

Disable validation change without full rollback.

*Pros:* Surgical, may preserve most of release  
*Cons:* Requires knowing which flag controls the behavior

**Option D: Scale down traffic / queue orders**

Temporary mitigation while fixing.

*Pros:* Buys time  
*Cons:* Customer-visible delay, may not be technically available

## 7. Recommended Decision

I would pursue **Option C first, Option A second, Option B in parallel only if EM agrees**.

Decision tree:

1. If on-call can isolate a flag within 20 minutes → toggle and validate error rate
2. If not → rollback unless Marketing campaign impact is severe enough to justify delay (sponsor decides in writing)
3. Hotfix forward only after production is stable and we have a reproduced root cause in staging

ETA communication to Operations: **"Next update in 30 minutes. We are not announcing fix time until error rate drops and holds for 15 minutes."**

That is not what executives want to hear. It is what keeps us from lying.

## 8. Communication Strategy

**Internal incident channel (every 30 minutes):**  
Impact, actions taken, next steps, next update time. Same format every time.

**VP of Operations:**  
Direct message with business impact numbers and decision points (e.g., rollback vs. campaign). No technical deep dive unless they ask.

**Customer Support:**  
Holding statement approved by me and EM: acknowledge issue, no fix ETA, workaround if any (e.g., retry in 30 minutes).

**Marketing:**  
Clear trade-off if rollback affects campaign. Get explicit yes/no.

**Post-incident (within 48 hours):**  
Blameless postmortem scheduled. Draft customer follow-up if required by contract.

**What I would avoid:**  
Adding the whole team to a Zoom bridge with 12 people talking.

## 9. Lessons Learned

* Incidents need a coordinator — my highest value is structure, not code
* "ETA to fix?" is often the wrong question early; "ETA to next verified update?" is answerable
* Feature flags and campaigns should be documented in runbooks — I will add that to retro actions
* My technical background lets me understand rollback vs. flag toggle trade-offs without slowing the on-call dev down
* Promising fast recovery to calm executives can create a second crisis when the promise breaks
