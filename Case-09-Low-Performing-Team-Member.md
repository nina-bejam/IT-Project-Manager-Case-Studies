# Case 09: Low-Performing Team Member

## 1. Scenario

Sam, a backend developer on my project, has missed commitments on three consecutive stories. Pull requests require multiple rework cycles. In standup, Sam often says "almost done" but stories carry over across sprints.

The sprint goal for this iteration is at risk. Another developer — Riley — has quietly started redoing parts of Sam's work after hours. Riley told me, "I cannot let the integration fail because of this."

The Engineering Manager has not been closely following Sam's performance on this project. Sam was strong on a previous team two years ago.

## 2. Background

Sam joined this project six weeks ago after a reorganisation. The codebase uses event-driven patterns Sam has less experience with. Onboarding was a two-day architecture walkthrough and then straight into sprint work — no paired story.

I should have flagged onboarding risk earlier. I treated Sam as a fully ramped contributor because of seniority on paper.

The current sprint includes a critical integration story owned by Sam. We are two weeks from a stakeholder demo.

## 3. Stakeholders

| Stakeholder | Interest | Current State |
|-------------|----------|---------------|
| Sam | Success, reputation | Struggling, may not know how far behind |
| Riley | Delivery quality | Compensating unofficially |
| Other Team Members | Fair workload | Watching whether accountability exists |
| Engineering Manager | Performance management | Not yet engaged deeply |
| Product Owner | Demo date | Unaware of individual performance issue |
| Me | Delivery and fairness | Need to act without humiliating Sam |

## 4. Risks

* **Demo failure** — Integration story incomplete or unstable
* **Riley burnout** — Unofficial rescue becomes expected
* **Unfairness perception** — Team sees low accountability
* **Sam surprise** — Feedback arrives too late in a punitive way
* **HR mishandling** — Jump to performance plan without support
* **Knowledge gap untreated** — Event-driven patterns still not understood

## 5. Immediate Actions

**Same day:**

1. Stop Riley's unofficial rework — thank them, reassign support formally or not at all
2. Review Sam's stories: what is done, what is blocked, what is unknown
3. 1:1 with Sam — specific examples from last three stories, not "you are underperforming"
4. Inform EM with facts: dates, PR cycles, sprint carryover

**Within 48 hours:**

1. Reassign critical integration path: Sam pairs with Riley on **one** story with clear daily checkpoints — not silent takeover
2. Reduce Sam's concurrent WIP to a single story
3. PO conversation: demo scope may need adjustment if integration risk remains
4. Document performance concerns and support plan for EM file

**Before demo (ongoing):**

1. Daily 15-minute checkpoint on integration story — me or EM attends briefly
2. Define "done" criteria explicitly with Sam before work continues

## 6. Options Considered

**Option A: Remove Sam from the project immediately**

*Pros:* Removes demo risk quickly  
*Cons:* May be disproportionate without prior feedback; HR process

**Option B: Pairing and reduced WIP with clear expectations**

Structured support for 2 weeks with measurable targets.

*Pros:* Fair, develops skill, maintains dignity  
*Cons:* May not be enough for demo timeline

**Option C: Riley owns integration, Sam owns smaller isolated story**

*Pros:* Protects demo  
*Cons:* Sam sidelined; must be communicated carefully

**Option D: Formal performance improvement plan**

*Pros:* Clear HR trail  
*Cons:* Too heavy for first structured intervention unless behavior is egregious

## 7. Recommended Decision

**Option B for two weeks, with Option C for the demo-critical integration story only.**

Week-by-week:

1. **This week:** Riley leads integration with Sam pairing 50% of time — Sam documents what they learn
2. **Sam's ownership:** One smaller, well-defined API story with EM-reviewed acceptance criteria
3. **Checkpoint:** End of week — if Sam misses daily commitments again, move to Option C fully and engage EM on formal plan
4. **Demo:** Show integration led by Riley; Sam presents the smaller story they own if complete

I would not let the team absorb the problem through after-hours heroics. That teaches the wrong lesson to everyone.

## 8. Communication Strategy

**To Sam (1:1):**  
"I am seeing missed commitments on X, Y, Z. I want you to succeed here. Here is the support plan and what changes this week." Direct, specific, not personal.

**To Riley:**  
Formalize help as pairing — no more solo rescue. Recognize effort without normalizing it.

**To the team:**  
Adjust assignments transparently: "Riley leading integration this sprint for risk reasons." No public criticism of Sam.

**To the EM:**  
Weekly written update: commitments vs. actuals. Ask EM to join second 1:1 if no improvement.

**To the PO:**  
Early demo scope risk flag — options if integration is yellow at sprint end.

## 9. Lessons Learned

* Senior title does not mean ramped on this codebase — onboarding is a project task
* Unofficial heroics hide problems until they explode at the worst moment
* Performance conversations should be early, specific, and documented — waiting is unfair to everyone
* Pairing is support; silent rework is dysfunction
* My job is not to be Sam's manager, but I cannot ignore delivery impact while waiting for EM
