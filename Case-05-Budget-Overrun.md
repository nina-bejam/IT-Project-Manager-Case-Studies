# Case 05: Budget Overrun

## 1. Scenario

Month five of a six-month platform modernization project. Finance sends me a report: we have spent 82% of the approved budget with one month of work remaining. The contractor line item is already 15% over plan because we extended a specialist for an extra integration phase. The sponsor has not been notified yet — Finance assumed the project manager knew.

The Product Owner says, "We cannot stop now — the launch window is tied to a partner conference."

## 2. Background

Original budget was approved based on internal team capacity plus one contractor for eight weeks. Mid-project, we discovered the legacy authentication module needed more rework than estimated. I recommended extending the contractor — the sponsor approved verbally in a steering meeting but no budget amendment was processed.

I tracked schedule risk in my RAID log. I did not update the financial forecast weekly — that was my gap.

Internal labor is absorbed in salaried headcount, so the overrun shows up primarily in contractor spend and cloud environment costs for extra staging environments.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| Project Sponsor | ROI, launch date | Unaware of formal overrun |
| Finance | Budget compliance | Requesting explanation |
| Product Owner | Feature completeness | Pushing to finish |
| Engineering Manager | Team and contractor staffing | Knew about extension |
| Procurement | Contractor renewals | Renewal due in 10 days |
| Partner Relations | Conference launch | Committed externally |

## 4. Risks

* **Work stoppage** — Finance freezes spend mid-sprint
* **Sponsor trust** — Verbal approval without documentation looks like poor governance
* **Rushed delivery** — Team cuts testing to avoid more spend
* **Contractor loss** — Non-renewal stalls critical path work
* **Scope-budget mismatch** — Launch proceeds with unpaid work absorbed as debt
* **Personal credibility** — I look like I lost control of the numbers

## 5. Immediate Actions

**Same day:**

1. Reconcile actuals vs. budget line by line — contractor, cloud, licenses, travel
2. Pull the steering meeting notes where verbal approval was mentioned
3. Forecast spend to complete: best case, likely case, worst case
4. Stop any new discretionary spend (extra environments, tool upgrades)

**Within 48 hours:**

1. Meeting with Engineering Manager and PO: what scope is mandatory for conference vs. what can ship after
2. Draft budget amendment request with justification tied to auth rework discovery
3. Notify sponsor proactively — do not let Finance be the first messenger
4. Decision on contractor renewal: how many weeks, at what cost, for what deliverables

I would not hide behind "verbal approval" without also owning that I did not process the amendment.

## 6. Options Considered

**Option A: Request supplemental budget**

Ask for 20% increase to finish full scope on time.

*Pros:* Delivers original vision  
*Cons:* May be rejected; sets scrutiny on all future spend

**Option B: Descope to conference-critical features**

Ship MVP for partner demo; defer admin tooling and secondary integrations.

*Pros:* Controls spend, preserves external date  
*Cons:* Internal users wait; PO may resist

**Option C: Replace contractor with internal staff**

Pull two internal developers full-time off other work.

*Pros:* Reduces contractor burn rate  
*Cons:* Creates capacity hole elsewhere; onboarding lag on auth module

**Option D: Slip launch past conference**

Hold spend flat and extend timeline.

*Pros:* Financially disciplined  
*Cons:* Partner Relations impact; sponsor may oppose strongly

## 7. Recommended Decision

**Option B + partial Option A.**

1. Present sponsor a **two-tier finish line**: Conference MVP (defined list) vs. Full Release (deferred 4–6 weeks)
2. Request **modest supplemental budget** (e.g., 10%) only for conference MVP completion and contractor wind-down
3. Document verbal approval gap and commit to weekly financial forecast going forward
4. Renew contractor for **3 weeks with explicit deliverables**, not open-ended

If sponsor rejects supplemental budget, fall back to Option C with explicit capacity impact signed off by their managers.

I would not recommend Option D unless partner commitments are softer than PO claims — that requires Partner Relations in the room.

## 8. Communication Strategy

**To the sponsor (this week):**  
"We are at 82% spend with one month left. Here is why, here is what was approved verbally, here is my gap on forecasting, here are options." Own the process miss without drowning in self-blame.

**To Finance:**  
Aligned numbers, amendment request, weekly forecast cadence going forward.

**To the Product Owner:**  
Conference MVP list workshop — painful but necessary. "Cannot stop now" becomes "cannot stop everything — pick what matters."

**To the team:**  
No spend panic that encourages skipping tests. Clarify scope freeze on non-MVP items.

**To Procurement:**  
Contractor renewal only after sponsor decision — no automatic extension.

## 9. Lessons Learned

* Verbal approval is not approval — my job is to chase the paperwork
* Weekly budget forecast is as important as weekly status for any project with contractors
* Technical discoveries that change cost must trigger immediate sponsor conversation, not end-of-month surprise
* Conference dates create emotional pressure that obscures financial math — make the math visible early
* Descoping is a leadership skill, not a failure admission
