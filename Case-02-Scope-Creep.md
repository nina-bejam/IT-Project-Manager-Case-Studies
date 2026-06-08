# Case 02: Scope Creep

## 1. Scenario

We are four weeks into an eight-week integration project connecting our CRM to a new analytics platform. Yesterday, the VP of Sales joined our sprint review and said, "While you are in there, can we also pull in lead scoring and sync it to the outbound email tool? Sales really needs this for Q3."

The Product Owner nodded in the meeting. Afterward, they told me, "It's probably just another API call — shouldn't be a big deal."

The team lead messaged me privately: "That is not a small ask. We do not have the data model for lead scoring, and nobody has specced the email integration."

## 2. Background

The original scope was deliberately narrow: bi-directional sync of accounts, contacts, and opportunity stages. We sized eight weeks with two developers at roughly 60% allocation because they support production one day per week.

The sales organization has been pushing for lead scoring for months. It was explicitly deferred to Phase 2 in the project charter. The VP was not in the charter sign-off meeting.

I have seen this pattern before as a developer — stakeholders hear "integration" and assume it means "whatever we need integrated."

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| VP of Sales | Revenue tools, Q3 campaign | Requested new scope publicly |
| Product Owner | Stakeholder satisfaction | Minimizing perceived effort |
| Development Team | Realistic delivery | Frustrated by meeting surprise |
| Data Engineering | Source data for scoring | Not engaged in this project |
| Project Sponsor | On-time, on-budget Phase 1 | May not know scope changed |
| Marketing Ops | Email tool integration | Potential hidden dependency |

## 4. Risks

* **Silent scope expansion** — Team starts work without formal approval
* **Phase 1 delay** — Original commitment slips while chasing new features
* **Quality shortcuts** — Developers implement scoring without proper data validation
* **Sponsor surprise** — Budget and timeline were approved for different scope
* **Team trust erosion** — PO agreeing in public undermines TPM/team estimates
* **Cross-team dependency** — Data Engineering may be required but not resourced

## 5. Immediate Actions

**Same day:**

1. Thank the VP for the input and say we will assess impact — do not commit in the room
2. Pull the PO aside: "I need us aligned that new scope requires change control, not hallway agreements"
3. Ask the team lead for a rough t-shirt estimate: small / medium / large / unknown
4. Check the project charter and change log — confirm Phase 2 deferral is documented

**Within 48 hours:**

1. Schedule a 45-minute scope review with PO, team lead, and me
2. Document the new request formally: description, dependencies, rough effort, impact on Phase 1
3. Identify whether Data Engineering and Marketing Ops must be involved
4. Prepare a one-page change request for the sponsor

I would pause any informal work on lead scoring until the change request is reviewed.

## 6. Options Considered

**Option A: Absorb the work silently**

Team works nights and weekends to fit it in.

*Pros:* VP is happy immediately  
*Cons:* Unsustainable, Phase 1 quality suffers, sets terrible precedent

**Option B: Formal change request — extend timeline and budget**

Add 3–4 weeks and a third developer for Phase 1.

*Pros:* Transparent, properly resourced  
*Cons:* Sponsor approval required, Sales may escalate

**Option C: Defer to Phase 2 as originally planned**

Hold the line on original scope.

*Pros:* Protects Phase 1 commitment  
*Cons:* VP may go around the process and apply political pressure

**Option D: Deliver a thin "Phase 1.5"**

Ship basic lead score sync with manual data prep, no full model.

*Pros:* Partial win for Sales, smaller than full scope  
*Cons:* May create technical debt and support burden

## 7. Recommended Decision

I would recommend **Option C as the default, with Option D only if the sponsor explicitly reprioritizes**.

Process:

1. Present the change request showing full lead scoring is **3–5 weeks of additional work** with Data Engineering dependency
2. Ask the sponsor: "Do we slip Phase 1, add budget, or keep scoring in Phase 2?"
3. If the sponsor says Q3 is non-negotiable for scoring, propose Option D with explicit limitations documented

I would not let the PO's "it's just an API call" framing stand unchallenged. My job is to translate business language into delivery reality without being dismissive.

## 8. Communication Strategy

**To the VP of Sales (within 48 hours):**  
"I heard the request. Here is what it touches, what it was deferred from, and what it costs in time. Here are your options." Respectful, factual, no jargon.

**To the Product Owner (private, same week):**  
Align on change control: public agreements in sprint review create downstream chaos. Agree on a phrase for future meetings: "We will assess impact and come back with options."

**To the team (sprint planning):**  
Confirm Phase 1 scope is unchanged unless sponsor approves otherwise. Acknowledge the meeting was frustrating.

**To the sponsor:**  
One-page decision memo. Force a choice. Do not let ambiguity linger.

**To Data Engineering (if Option D or full scope):**  
Early heads-up on dependency — even if not approved yet.

## 9. Lessons Learned

* Scope creep rarely arrives as a document — it arrives as a confident sentence in a meeting
* My engineering background helps me push back with specifics instead of saying "that feels hard"
* The PO and I must present a united front on process, even when we disagree on priority
* "Yes in the meeting, panic in Slack" is a sign change control failed
* Partial solutions (Phase 1.5) can work if limitations are documented and accepted upfront
