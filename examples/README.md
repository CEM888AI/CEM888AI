# Business Workflow Examples & Starter Templates

These workflows and starter templates are designed to help you evaluate and run real work inside **CEM888 Workspace** without starting from a blank page.

> **Disclosure:** These are reproducible workflow patterns and starter templates for customer evaluation — **not** claims of third-party customer deployments or guaranteed financial outcomes. Always use synthetic or explicitly authorized data before connecting live business systems.

---

## 1. Ready-to-Use Community Starter Templates

| Template | What It Gives You | File |
| --- | --- | --- |
| **Live Canvas Project Status Dashboard** | Self-contained HTML/CSS/JS dashboard (zero external scripts) you can open or adapt in CEM888's Live Canvas to track deliverables, blockers, and receipt status. | [canvas-dashboard-template.html](canvas-dashboard-template.html) |
| **Plain-English Prohibition Starter Pack** | Practical natural-language prohibition examples for engineering, marketing, finance/ops, and research workflows on hooked hosts. | [prohibition-starter-rules.md](prohibition-starter-rules.md) |
| **Multi-Agent Project Brief Template** | Structured brief defining objective, role assignments, prohibitions, acceptance criteria, and Cross-Model Critic sign-off rules. | [project-brief-template.md](project-brief-template.md) |

---

**[Agent handoff and verification checklist](handoff-verification-checklist.md)** — reusable brief and acceptance checklist for continuing interrupted work with another supported agent.

Have a useful workflow of your own? See [community contribution guidance](../CONTRIBUTING.md).

---

## 2. Business Workflow Evaluation Patterns

### A. Software Engineering: Multi-Model Implementation + Cross-Model Critic
- **Roles:** Implementation agent (e.g., Claude Code or Codex) + independent Reviewer/Critic (a different model family).
- **Standing prohibition:** *"Do not push to remote repositories or modify production deployment config."*
- **Observable steps:**
  1. Load the project folder into a CEM888 Project Room using [project-brief-template.md](project-brief-template.md).
  2. Have the implementation agent write code and run tests; inspect SHA-256 tool receipts and Summary Ring (`proven` vs. unverified claims).
  3. Trigger the **Cross-Model Critic** to audit the diff against acceptance criteria and drive structured rework until verified.
  4. Hand off mid-task to a second model seat (or after an interruption) and confirm standing decisions persist on disk.

### B. Operations & Vendor Compliance Review
- **Roles:** Document Drafter + Policy Reviewer.
- **Standing prohibition:** *"Do not send external emails or call external web search."*
- **Observable steps:**
  1. Place synthetic vendor intake forms and internal policy checklists in a local project folder.
  2. State standing review requirements and prohibitions in plain English before running.
  3. Pause after draft #1, open a new session or hand off to the Policy Reviewer seat, and verify the reviewer applies the standing rules without re-explanation.
  4. Export the session's Receipts summary as an inspectable work trail.

### C. Marketing & Content Operations (Pre-Publication Control)
- **Roles:** Research & Evidence Analyst + Copywriter + Independent Fact-Check Critic.
- **Standing prohibition:** *"Do not publish, post, or schedule anything to external platforms."*
- **Observable steps:**
  1. Supply verified source documents and an explicit claims boundary in the project folder.
  2. Draft campaign assets while requiring every factual claim to cite a local file or verified URL.
  3. Run the **Cross-Model Critic** to flag unsupported claims, stale dates, or privacy leaks before human publication approval.
  4. Render a review dashboard in **Live Canvas** so a human editor can inspect status at a glance.

### D. Research & Executive Briefing Synthesis
- **Roles:** Source Collector + Analyst + Canvas Visualizer.
- **Observable steps:**
  1. Divide source analysis across agents on the Team Board (`ASK` / `ANSWER` / `HANDOFF`).
  2. Record key decisions and unresolved gaps as explicit checkpoints rather than burying them in chat scrollback.
  3. Render an interactive, offline-safe HTML briefing in **Live Canvas** modeled on [canvas-dashboard-template.html](canvas-dashboard-template.html).

---

## Need a Workflow Tailored to Your Team?

Use our [Evaluation Protocol](../docs/evaluation.md) to benchmark one real workflow against your current tools, or email **[creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Workflow%20Example)** to discuss a Guided Business Pilot.
