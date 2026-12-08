# Product Demonstrations

We prioritize **observable product behavior** over benchmark leaderboards. Every screenshot and video linked below comes from genuine CEM888 runtime captures — with no fabricated customer deployments, no simulated metrics, and clear notes on what is and is not demonstrated.

---

## 1. Hosted Runtime Video Demonstrations

Real product recordings hosted on [cem888.ai](https://cem888.ai/):

| Demo | What You Will Observe | Watch |
| --- | --- | --- |
| **One Shared Environment** | Connecting multiple AI providers into one persistent local desktop workspace. | [Watch MP4](https://cem888.ai/assets/demos/one-shared-environment.mp4) |
| **Enterprise & Multi-Agent Projects** | Coordinating specialized agent roles in a shared Project Room with structured handoffs and review. | [Watch MP4](https://cem888.ai/assets/demos/enterprise-demo.mp4) |
| **Tool Receipts & Verification** | Inspecting recorded tool calls, SHA-256 digests, and execution evidence rather than trusting prose alone. | [Watch MP4](https://cem888.ai/assets/demos/receipts-demo.mp4) |
| **Runtime Prohibitions** | Stating a plain-English rule and watching the runtime block a conflicting action before execution. | [Watch MP4](https://cem888.ai/assets/demos/prohibitions-demo.mp4) |
| **Intelligent Prompt Builder** | Turning a brief instruction into a structured, agent-ready prompt inside the workspace. | [Watch MP4](https://cem888.ai/assets/demos/prompt-builder-demo.mp4) |

**Interactive self-serve check:** Inspect or verify a signed CEM888 receipt directly in your browser (client-side, no account required) at **[cem888.ai/verify.html](https://cem888.ai/verify.html)**.

---

## 2. Verified `v0.1.211` Product Screenshots

Captured on an isolated demo profile (`v0.1.211`, December 8, 2026).

### A. Plain-English Prohibition Recorded
The user sends `"do not use google search"` in natural language; the runtime records the standing rule immediately.

![Plain-English prohibition recorded in CEM888 Workspace v0.1.211](../assets/screenshots/prohibition-recorded.png)
*Shows a standing prohibition being recorded (not yet blocking an action or verifying a completed deliverable).*

### B. Cross-Session Continuity Recall in a Brand-New Chat
In a separate, brand-new chat on the same local profile, the agent recalls the exact standing prohibition and its action scope without being reminded.

![New chat recalling the standing prohibition from local disk](../assets/screenshots/continuity-new-chat-recall.png)
*Cross-chat recall inside one local profile on one machine (not cloud sync).*

### C. Runtime Prohibition Gate Refusal Card
When a conflicting action is attempted, the **runtime** raises an in-chat refusal card offering `Allow once`, `Lift prohibition`, or `Keep blocked` before execution.

![Runtime prohibition gate blocking a conflicting request](../assets/screenshots/prohibition-gate-refusal.png)
*Raised by the runtime for a matched action class on a hooked session; not a claim that every possible action across all hosts is OS-sandboxed.*

### D. Control Room Connections (BYOK & External Tools)
Manage and explicitly test external tool connections in one place — adding a connector never silently signs you in or claims verified access until tested.

![Control Room Connections showing connection test controls](../assets/screenshots/control-room-connections.png)
*Control Room → Connections (`v0.1.211`): "Connected" indicates a passed connection test on the demo profile.*

### E. Multi-Agent Lane Bar & Live Canvas Workbench
Switch between connected AI lanes while agents render interactive HTML/SVG previews side-by-side in the Live Canvas panel.

![Multi-agent workspace with Live Canvas preview](../assets/screenshots/live-canvas-workbench.png)

---

## Corrective execution: from detected to verified

CEM888's supported Resolve workflow addresses unfinished tool calls in four stages: **Detected → Returned → Executed → Verified**. Inspect the outstanding call, return it to the agent, execute the missing work and check the resulting evidence. Evidence checks require the active verifier and supported host. See the [product workbench](https://cem888.ai/) and [handoff and verification checklist](../examples/handoff-verification-checklist.md).

---

## 3. Priority Observable Test Scenarios (Live Guided Demos & Self-Tests)

Want to see CEM888 tested against your specific failure modes? Request a live founder-led demonstration or run these scenarios yourself using [docs/evaluation.md](../docs/evaluation.md):

| Priority Scenario | What to Observe | Available Evidence Today |
| --- | --- | --- |
| **1. Unsupported completion claim detection** | Compare an agent's "done" statement against the post-turn **Summary Ring** (which distinguishes receipt-backed actions from unproven claims) and run a **Cross-Model Critic** review. | Live in-app + [Receipts Demo MP4](https://cem888.ai/assets/demos/receipts-demo.mp4) |
| **2. Continuing work when provider quota runs dry** | Observe subscription usage readouts and the **Credit-Limit Recovery Card** letting you deliberately hand off a project seat to another configured model using preserved project state on disk. | Shipped UI (`v0.1.204+`); guided live demo *(human-initiated handoff, not automatic failover)* |
| **3. Multi-agent collaboration on one project** | Assign distinct models to roles in a **Project Room**, watch structured Team Board handoffs (`ASK` / `ANSWER` / `HANDOFF`), and inspect deliverables + Critic rework. | [Enterprise Demo MP4](https://cem888.ai/assets/demos/enterprise-demo.mp4) + guided live demo |
| **4. Human-defined prohibition enforcement** | Type a plain-English prohibition, start a fresh session, trigger a conflicting action, and verify the runtime refusal card (`Allow once / Lift / Keep blocked`). | Screenshots A–C above + [Prohibitions Demo MP4](https://cem888.ai/assets/demos/prohibitions-demo.mp4) |
| **5. Agents customizing layouts, dashboards & tools** | Ask an agent to render an interactive HTML/SVG dashboard in **Live Canvas** or configure a custom observation tracker that survives app updates. | Screenshot E above + [examples/canvas-dashboard-template.html](../examples/canvas-dashboard-template.html) |
| **6. Operating real business workflows** | Run an end-to-end engineering, vendor-review, research, or campaign workflow with acceptance criteria and pre-publication review. | [examples/README.md](../examples/README.md) + guided pilot |
| **7. Persistent continuity after interruptions** | Stop mid-task, reopen a fresh session or switch model seats in a project, and confirm standing rules, checkpoints, and completed deliverables remain intact. | Screenshot B above + [One Shared Environment MP4](https://cem888.ai/assets/demos/one-shared-environment.mp4) |

**Book a live workflow demonstration:** Email **[creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Live%20Workflow%20Demo)** with your target workflow and current AI stack.
