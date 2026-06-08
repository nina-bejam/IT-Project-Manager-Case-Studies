# Case 06: Team Conflict

## 1. Scenario

Two mid-level developers on my team — Alex (frontend) and Jordan (API) — have stopped collaborating effectively. In the last two sprint reviews, Jordan publicly criticized Alex's component design as "unmaintainable." Alex replied that Jordan's API responses are "inconsistent and undocumented."

Velocity has not crashed, but pull requests sit open for days. Other team members are picking sides in Slack. Yesterday, Alex asked to be reassigned off the project.

The Engineering Manager says, "Fix the delivery issue — HR can get involved if it gets worse."

## 2. Background

Alex and Jordan worked together successfully on a smaller project six months ago. This initiative is larger, with vague UI requirements and API contracts that evolved during development instead of being specced upfront.

As a former developer, I recognize the pattern: integration pain becomes personal when interfaces are unstable and nobody owns the contract between frontend and backend.

The PO has been adding UI tweaks late in sprints. Jordan has been making API changes to accommodate without updating the shared schema document — because we never created one.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| Alex | Respect for craft, clear APIs | Wants off project |
| Jordan | Delivery speed, autonomy | Frustrated with frontend rework |
| Other Developers | Team atmosphere | Avoiding conflict |
| Engineering Manager | Output, team health | Minimizing HR involvement |
| Product Owner | Features shipping | Unaware of interpersonal root cause |
| Me | Delivery + sustainable team | Caught between tech and people issues |

## 4. Risks

* **Reassignment cascade** — Losing Alex loses frontend context
* **Silent sabotage** — Passive resistance via slow reviews and vague comments
* **Quality decline** — Merged code with unresolved design disagreements
* **HR escalation** — Public criticism may cross into hostile behavior if unchecked
* **PO misread** — Blaming developers instead of fixing process gaps
* **My avoidance** — Treating it as "just a personality clash"

## 5. Immediate Actions

**Same day:**

1. Separate conversations with Alex and Jordan — 30 minutes each, listen first, no judging in meeting one
2. Confirm with EM: is this performance, behavior, or process? All three need different responses
3. Pause public sprint review critiques of individuals — redirect to system issues

**Within 48 hours:**

1. Joint session with Alex, Jordan, and me — **working agreement** for API contracts, PR turnaround times, and review tone
2. Create a lightweight API schema doc (OpenAPI or even a shared markdown table) — owned by both, updated before merge
3. PO conversation: late UI tweaks need change control or they stop mid-sprint

**Within one week:**

1. Check in individually — is the working agreement holding?
2. If public personal attacks continue → escalate to EM with documented examples

I would not reassign Alex in week one unless safety or harassment is involved. Reassignment rewards avoidance before we fix the system.

## 6. Options Considered

**Option A: Reassign Alex immediately**

*Pros:* Removes pairing friction  
*Cons:* Loses frontend knowledge; does not fix API contract gap

**Option B: Mediation + process fix**

Working agreements, API schema, definition of ready for integration stories.

*Pros:* Addresses root cause  
*Cons:* Requires behavior change from both; takes 1–2 weeks

**Option C: EM-led HR conversation**

Formal behavior expectations.

*Pros:* Clear boundary on public criticism  
*Cons:* May increase tension short-term; EM was reluctant

**Option D: Split the work stream**

Alex owns UI module A, Jordan owns unrelated API work with minimal overlap.

*Pros:* Reduces daily friction  
*Cons:* Integration points still collide eventually

## 7. Recommended Decision

**Option B first, with Option C if behavior does not improve in two weeks.**

Specific commitments:

1. **API changes** require schema update before PR merge — I enforce in sprint planning
2. **PR reviews** focus on code, not character — EM backs this norm
3. **Integration stories** are not "done" until both sides sign off on contract
4. **Sprint review** critiques features, not people

If Alex still wants reassignment after two weeks of process improvement, revisit with EM using facts: is the project healthy with Alex leaving?

My technical credibility matters here — I can facilitate the API schema conversation without it feeling like management theater.

## 8. Communication Strategy

**To Alex and Jordan (1:1s):**  
"What would need to be true for you to work together effectively for the next six weeks?" Document answers.

**To the team (without naming drama):**  
Reset norms on reviews and API contracts. Neutral tone.

**To the PO:**  
Late changes are a delivery risk — connect interpersonal friction to unstable requirements.

**To the EM:**  
Weekly check-in on behavior + process metrics (PR age, schema updates). Clear escalation trigger.

**What I avoid:**  
Slack threads diagnosing who is "right." Take it offline or don't take it at all.

## 9. Lessons Learned

* Most "personality conflicts" on software teams are interface and process conflicts first
* Letting public criticism continue in sprint review normalizes it — interrupt early
* As a TPM with dev background, I can fix the API contract gap myself in week one instead of waiting for architects
* Reassignment is sometimes right, but it should not be the first lever
* Engineering Managers saying "HR if it gets worse" means I need documented examples ready
