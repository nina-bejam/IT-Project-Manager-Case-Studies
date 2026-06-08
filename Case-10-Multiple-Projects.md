# Case 10: Multiple Projects

## 1. Scenario

I am TPM for Project Aurora (customer portal) and dotted-line coordinator for Project Beacon (internal data pipeline). This week:

* Aurora has a hard stakeholder demo on Thursday
* Beacon's executive sponsor wants a "first data available" milestone by Friday
* Two of the same four developers are allocated to both projects
* Production support escalated a P2 bug that may need the same backend developer
* The PO for Aurora says their work is "non-negotiable." The Beacon sponsor says the same.

I am the one getting pinged on Slack from both sides.

## 2. Background

Aurora is customer-facing and has been running for four months. Beacon is a six-week internal initiative to consolidate reporting data — newer, but politically visible because the CFO is the sponsor.

Capacity planning assumed 50/50 split on two shared developers. Reality this sprint: Aurora stories were underestimated, Beacon's ingestion job hit performance issues, and nobody updated the capacity model when support load increased.

I was trying to keep both sponsors happy by "making it work." That is not a strategy. That is slow-motion failure.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| Aurora PO | Customer demo success | Non-negotiable tone |
| Beacon Sponsor (CFO office) | Friday milestone | Non-negotiable tone |
| Shared Developers | Clarity, not thrashing | Context-switching daily |
| Engineering Manager | Team health | Says I need to escalate priorities |
| Production Support | P2 resolution | Competing for same person |
| Me | Coherent plan | Stuck in the middle |

## 4. Risks

* **Both milestones slip** — Split focus guarantees partial failure
* **Context switching tax** — Developers lose hours to reorientation
* **Sponsor conflict** — I get used as messenger between executives
* **Quality drops** — Rushed demo and fragile data pipeline in same week
* **Team resentment** — They stop telling me when they are overloaded
* **My role confusion** — Dotted-line on Beacon may mean I lack authority to say no

## 5. Immediate Actions

**First 2 hours:**

1. Stop committing to both full milestones in Slack — "I am consolidating capacity today"
2. Build a **capacity table**: who is on what, hours available Thu–Fri, support load included
3. List **minimum viable outcomes** for Aurora demo and Beacon milestone separately
4. Message both sponsors: "I will present options today — we have a capacity conflict"

**Same day:**

1. Meeting with EM + both tech leads: what is truly required vs. nice-to-have for each milestone
2. Escalate joint priority session with sponsors — I facilitate, EM backs capacity numbers
3. Assign production P2 with explicit swap: if backend dev does support, which milestone loses them?

I would not ask developers to choose which executive to disappoint. That is leadership work.

## 6. Options Considered

**Option A: Prioritize Aurora demo, slip Beacon**

Customer-facing wins.

*Pros:* Protects external commitment  
*Cons:* CFO sponsor anger; internal political cost

**Option B: Prioritize Beacon Friday milestone, trim Aurora demo**

Internal executive wins.

*Pros:* Satisfies CFO visibility  
*Cons:* Customer-facing PO escalates

**Option C: Split team by person for the week**

Dev 1 + Dev 2 on Aurora only; Dev 3 on Beacon only; support on rotation.

*Pros:* Reduces context switching  
*Cons:* One project runs understaffed — must choose which

**Option D: Renegotiate both milestones**

Aurora does demo with mocked data for one module; Beacon delivers sample dataset not full pipeline.

*Pros:* Honest partial wins  
*Cons:* Requires sponsor maturity

## 7. Recommended Decision

**Option D as the goal, achieved through Option C with Aurora priority on shared senior backend dev.**

Recommended package:

1. **Aurora Thursday demo:** Full flow except live billing write — use read-only with staged data (PO approves narrative)
2. **Beacon Friday:** First validated dataset for one business unit, not enterprise-wide ingestion — CFO office briefed today
3. **Shared developers:** No split-day allocation — daily focus per person, decided at start of week
4. **P2 support:** Backend dev spends Tuesday AM only; if not resolved, EM pulls someone off Beacon

Joint sponsor call today. I bring the capacity table. I ask for **explicit ranking**, not simultaneous "non-negotiable."

If sponsors cannot rank, EM escalates to CTO for decision in 24 hours.

## 8. Communication Strategy

**To both sponsors (joint call):**  
"Here is 32 hours of backend capacity and 48 hours of demand. Here are options. I need a ranked priority." No apologizing for math.

**To developers (after decision):**  
One-page weekly focus per person. No Slack drive-bys from sponsors — requests come through me for this week.

**To Aurora PO:**  
Demo script adjusted for read-only billing — practice run Wednesday.

**To Beacon sponsor:**  
Friday deliverable redefined as "Unit A dataset validated" with sample report screenshot.

**To Production Support:**  
Time-boxed support window with EM approval for extension.

**Going forward:**  
Weekly capacity review across projects I touch — no more imaginary 50/50.

## 9. Lessons Learned

* Two "non-negotiable" priorities means nobody decided — my job is to force the decision upward
* Capacity tables are more persuasive than paragraphs of urgency
* Context switching is a line item, not a personality flaw
* Partial milestones are valid if sponsors accept them **before** Friday, not after
* Dotted-line responsibility without authority still requires escalation — avoiding conflict is not neutral
