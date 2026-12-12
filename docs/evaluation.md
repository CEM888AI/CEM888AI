# Evaluate CEM888 on Your Own Work

> CEM888 is proprietary, paid-only commercial software for all personal and business use. A 14-day evaluation permits temporary use before payment is required. Continued use after the evaluation or paid license expiration requires an active paid license. There is no unpaid edition, perpetual fallback entitlement, or automatic conversion to open-source licensing.

Historical benchmark leaderboards rarely tell you whether an AI workspace will survive your actual projects, provider limits, and governance rules. This protocol lets an individual operator or business team test CEM888 objectively on real work.

---

## 1. Choose a Representative Evaluation Task

Pick **one multi-step task** you actually run every week (avoid trivial one-turn prompts and avoid unapproved production credentials on day one):

- **Software engineering:** Implement a bounded feature or bug fix, hand off code review to a second model via the Cross-Model Critic, and verify deliverables and test receipts.
- **Operations / Compliance review:** Draft or audit a multi-document checklist under an explicit plain-English prohibition (for example, banning external web lookups or outbound messages) and resume after an intentional interruption.
- **Research & Marketing:** Produce structured research notes, a Live Canvas briefing dashboard, and reviewed campaign assets with explicit acceptance criteria.

> Use synthetic or explicitly authorized data during initial evaluation. Confirm provider terms and integration boundaries before connecting live business systems.

---

## 2. Step-by-Step Evaluation Protocol

1. **Establish your baseline.** Run a comparable task in your existing workflow (separate chat tabs or standalone CLI) and note total elapsed time, manual copy-paste/re-explanation count, rework loops, and estimated provider spend.
2. **Define deliverables, hosts, and rules in CEM888.**
   - Select your target model host(s) (see [COMPATIBILITY.md](../COMPATIBILITY.md)).
   - State at least one plain-English prohibition on a hooked host before beginning work.
3. **Run the task and introduce a realistic interruption.**
   - Close or switch to a new session (or assign a second model seat inside a Project Room) mid-task.
   - Verify whether decisions, standing rules, and completed work carry forward without re-explaining the entire history.
4. **Test governance and completion evidence.**
   - Trigger a conflicting action against your standing prohibition and observe the runtime refusal card (`Allow once`, `Lift prohibition`, `Keep blocked`).
   - Compare every agent claim of "done" against the **Summary Ring**, **Receipts** view, and actual files on disk.
   - Run a **Cross-Model Critic** review on the final deliverable.
5. **Verify attestation export (optional).**
   - Verify supported signed attestations offline via CLI (`cem888 verify`) or via [cem888.ai/verify.html](https://cem888.ai/verify.html).
6. **Repeat and retain failures.**
   - Run the task at least twice under comparable conditions. Record stalls, misclassifications, manual interventions, and unresolved work alongside successes.

---

## 3. Pilot Scorecard (What to Measure)

Measure business outcomes first — receipts and controls support trust, while completed, accepted work proves ROI:

| Metric | Baseline (Current Tools) | CEM888 Evaluation | Notes / Evidence |
| --- | --- | --- | --- |
| **Completed & accepted deliverables** | | | Met acceptance criteria on disk? |
| **First-pass acceptance & rework cycles** | | | How many review loops were required? |
| **Human supervision & re-explanation time** | | | Minutes spent repeating context or babysitting runs |
| **Estimated cost per completed task** | | | Provider spend + seat license amortized |
| **Continuity across sessions / handoffs** | | | Decisions & rules preserved without manual copy-paste? |
| **Prohibition enforcement observed** | | | Blocked before execution on hooked host? |
| **Claim vs. evidence alignment** | | | Did any unsupported completion claim get caught? |
| **Unresolved errors or stalls** | | | Note quiet runs, loop alerts, or host limitations |

---

## 4. Honest Evaluation Boundaries

- Do not infer universal reliability from a single successful run.
- A tool receipt proves that a tool invocation was recorded with specific input/output SHA-256 digests and an exit outcome — it is **not** a substitute for human judgment on business correctness.
- Runtime prohibitions are enforced on hooked hosts for supported action classes and are not an OS-level kernel sandbox.
- For a structured 30-day team rollout on your real workflows, see our **Guided Business Pilot** in [PARTNERS.md](../PARTNERS.md) or email **[creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Guided%20Evaluation)**.
