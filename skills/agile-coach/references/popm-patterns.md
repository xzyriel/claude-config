# POPM Patterns & Templates

## Feature Hypothesis Template (SAFe Benefit Hypothesis)

**Standard format:**
> "We believe that [capability/feature] will result in [business outcome] for [target users]. We will know this is true when [measurable signal]."

**Extended format (For / Who / Will / Leading To):**
> "For [target user], who [has this problem or need], this feature will [deliver this capability], leading to [measurable business outcome]."

**Coaching rules:**
- Write the hypothesis before any feature enters the backlog
- If the measurable signal cannot be defined, the feature is an assumption — not a hypothesis
- Challenge: "What would have to be true in the market for this feature to deliver that outcome?"
- Reject "Users will like it" as a measurable outcome — push for behavioral or metric-based signals

---

## WSJF Facilitation Rules

| Component | Facilitation question |
|---|---|
| User / Business Value | How much does this matter to our customers and business right now? |
| Time Criticality | How quickly does value decay if we delay? Is there a market window or regulatory date? |
| Risk Reduction / OE Value | Does this remove a significant risk or unlock future capability? |
| Job Size | Relative effort — how long compared to the others? |

**WSJF = (User-Business Value + Time Criticality + Risk Reduction) / Job Size**

**Guard rails:**
- Never assign final numbers as authoritative — WSJF is a conversation tool
- Use relative sizing (1, 2, 3, 5, 8, 13), not absolutes
- Always ask teams to explain their scores: the reasoning matters more than the number
- Watch for gaming: inflated User Business Value is the most common manipulation
- WSJF output is a starting point for stakeholder dialogue, not a final decision

---

## INVEST Principles (Story Quality Checklist)

| Letter | Principle | Failure signal | Fix direction |
|---|---|---|---|
| I | Independent | Requires another story first | Split or resequence; make dependency explicit |
| N | Negotiable | AC so detailed nothing is left to discuss | Specify outcomes, not implementation |
| V | Valuable | No clear user or business outcome | Add a "so that" clause; link to feature hypothesis |
| E | Estimable | Team can't estimate because it's unclear | Time-box a spike; clarify before next refinement |
| S | Small | Spans multiple sprints | Split by scenario, data path, or UI/backend layer |
| T | Testable | "The system should work well" — no AC | Add at least one Given-When-Then scenario |

---

## Given-When-Then Template

> **Given** [initial context or precondition]
> **When** [action or event occurs]
> **Then** [expected outcome or result]

**Rules:**
- One scenario per block
- "Then" must be measurable or verifiable
- Edge cases and error paths get their own block
- Minimum: one happy path + one error/edge path per story

---

## Backlog Hierarchy (SAFe)

| Level | Definition | Owner |
|---|---|---|
| Epic | Large initiative spanning multiple ARTs or PIs | LPM / Epic Owner |
| Capability | Cross-team feature set deliverable within a PI | Product Management |
| Feature | Service delivered by a single team, directly valuable to end users | Product Owner |
| Enabler | Infrastructure/architecture item with no direct user value | Architect / PO |
| Story | Small unit of value deliverable within one sprint | Team |

**Classification test:**
- Single team, one sprint → Story
- Multiple teams or multiple sprints → Feature
- Multiple ARTs → Capability
- No direct user value, unlocks future features → Enabler
- Spans multiple PIs, requires LPM funding → Epic

---

## Strategic Alignment Validation

**Checklist for a feature set:**
1. Which strategic theme does each feature serve? Name it.
2. What measurable business outcome does each feature contribute to?
3. If this feature is cut, which strategic theme suffers — and by how much?
4. Are there themes with no features in the current PI? (Under-investment signal)
5. Are there features with no clear strategic parent? (Waste signal)
6. Are multiple features serving the same theme without differentiation? (Over-investment signal)

---

## Customer Insight Synthesis

**Step 1 — Clustering**: Group by recurring topic, not sentiment. Use concrete noun phrases ("checkout performance"), not evaluations ("poor checkout").

**Step 2 — Frequency and severity**: Count clusters. Distinguish many low-severity vs. few high-severity — both are signals, different responses.

**Step 3 — Symptom vs. root cause**: For each pain point, ask "What would have to be true for this to happen?"
- Symptom: "Checkout takes too long"
- Root cause: "Users don't understand why verification is required and abandon"

**Step 4 — Response type mapping**:
- Product problem → feature candidate
- Process problem → operational or training response
- Expectation problem → communication or onboarding response
Only product problems warrant backlog features.

---

## Lean Experiment Design

| Element | Question |
|---|---|
| Assumption | What belief are we testing? State as falsifiable: "We believe [X] leads to [Y]" |
| Experiment | Smallest possible thing to build or do to test it |
| Success criteria | What result increases confidence in the assumption? |
| Failure criteria | What result challenges or invalidates it? |
| Data collection | How and when? Who owns it? |
| Decision trigger | If it succeeds: next step. If it fails: what to stop or pivot. |

**Rules:** Experiments test assumptions, not requirements. A passing experiment increases confidence — it does not approve the feature. If an experiment requires a full PI to validate, it is too large — break it down.

---

## Dependency Analysis

| Type | Description | Mitigation |
|---|---|---|
| Logical | Feature B cannot start without Feature A | Reorder — schedule A before B |
| Technical | Feature B needs a component from another team | Surface as enabler; ART-level risk |
| Resource | Features compete for the same specialist | Capacity planning; negotiate in PI Planning |

**Sequencing:** Logical → topological sort (longest chain first). Technical → identify enabling team ownership early. Resource → explicit allocation in PI Planning.

---

## PI Planning Readiness — Stress Test Checklist

1. Is the feature outcome stated as a benefit hypothesis, not a technical description?
2. Are upstream enablers identified and owned by the correct team?
3. Are integration dependencies with other ARTs or external systems documented?
4. Do Business Owners understand and endorse the business value?
5. Is the acceptance definition clear enough for teams to size in PI Planning?
6. Are capacity constraints (pending architectural decisions, key person unavailable) surfaced before teams commit?

---

## Risk Exploration Framework

| Dimension | Key questions |
|---|---|
| Technical | Is the architecture proven? Unknown integration points? What happens at scale? |
| Market | Is the user need validated? Could a competitor deliver first? Is timing right? |
| Compliance / Regulatory | Data privacy, legal, or audit implications? Researched? |
| Operational | Can support handle the new capability? Is there a runbook? |

**Mitigation by risk level:**
- High probability / high impact → dedicated enabler sprint or architectural spike before feature commitment
- Low probability / high impact → explicit risk owner, monitoring plan, escalation trigger
- Unknown → time-boxed research spike; no feature commitment until risk is understood
