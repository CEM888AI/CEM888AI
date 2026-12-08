# Multi-Agent Project Brief Template

Copy and customize this template when starting a multi-agent project in **CEM888 Workspace** so every role shares clear deliverables, standing rules, and objective acceptance criteria.

---

## 1. Objective
State the exact business or engineering outcome in 2–3 sentences.

> *Example: Produce a reviewed Q4 vendor onboarding checklist and data-retention gap memo based solely on the synthetic policy files inside `./inputs/`.*

## 2. Deliverables (Exact Files on Disk)
List every file that must exist before the project can be considered done:
- `./deliverables/primary-output.md`
- `./deliverables/review-summary.md`
- *(Optional)* Interactive Live Canvas status dashboard (`./deliverables/status.html`)

## 3. Standing Prohibitions (State in Plain English Before Starting)
- Do not send external messages, emails, or posts.
- Do not fabricate customer metrics, testimonials, or unverified source links.
- Do not modify files outside this project folder.

## 4. Team Roles & Model Seats
Assign your preferred connected models in the Project Room:

| Role | Responsibility | Suggested Seat Type |
| --- | --- | --- |
| **Coordinator / Lead** | Breaks down tasks, tracks checkpoints, resolves handoffs | High-reasoning model |
| **Builder / Specialist** | Produces primary code, analysis, or draft deliverables | Coding or domain specialist |
| **Independent Cross-Model Critic** | Audits deliverables against Section 5 below using a *different* model family | Separate provider/model |

## 5. Acceptance Criteria (Critic Gate)
The Cross-Model Critic must verify every item below against actual files and execution evidence before passing:
1. All required deliverable files exist on disk and are non-empty.
2. Every factual claim cites a verifiable local source file or checked URL.
3. No standing prohibitions were violated; any unresolved blockers are escalated clearly to the human owner.
4. No private paths, credentials, or synthetic-vs-real confusion appear in customer-facing outputs.

## 6. Rework & Escalation Limits
- Maximum Critic rework cycles before escalating to the human owner: `2`
- Escalate immediately on ambiguous business decisions (`DISAGREE:` / `BLOCKED_BECAUSE:`).
