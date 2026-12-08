# Verified Feature Matrix

This document maps CEM888's customer-facing capabilities against **Desktop App `v0.1.211`** and **Engine `v1.0.117`** (verified December 8, 2026).

**Status key:**
- **Shipped:** Available in the current release and verified in operation.
- **Partial:** Core capability is available, with important scope limits or host differences noted explicitly.
- **Not Supported:** Not available in the current product.

---

## 1. AI Connections, Subscriptions & Local Models

| Capability | Status | What You Can Do Today | Important Caveats |
| --- | --- | --- | --- |
| **Connect existing AI subscriptions & CLI hosts** | **Shipped** | Connect Claude Code, OpenAI Codex, Antigravity (Gemini), Grok, and Mistral Vibe alongside CEM888's built-in engine in one workspace. | Provider terms govern automated/tool use of your subscriptions. Mistral Vibe runs without runtime hooks. |
| **Zero-interference external tool isolation** | **Shipped** | CEM888 runs per-launch inside Workspace and does not modify your standalone CLI configurations unless you explicitly opt in. | Opt-in integration includes backup/uninstall support. |
| **Direct API keys (BYOK)** | **Shipped** | Use OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek, xAI, Mistral, Groq, 100+ catalog providers, or custom OpenAI-compatible endpoints with zero token markup. | API keys are stored locally in restricted-permission profile config files (not OS Keychain). |
| **Local model runtimes** | **Supported** | Connect Ollama, LM Studio, vLLM, or llama.cpp endpoints via CLI/config. Run local agents on customer hardware; integrated local-model participation in Projects and hybrid workflows has been demonstrated. | Requires a minimum **64K context window**. Model performance and compatibility with individual features, including Cross-Model Critic, depend on the selected configuration. |

---

## 2. Continuity, Context & Memory

| Capability | Status | What You Can Do Today | Important Caveats |
| --- | --- | --- | --- |
| **Cross-session continuity** | **Shipped** | Working state, decisions, and standing rules persist on disk and reload into new chats on the same profile so you do not start from scratch. | Per-turn prompts still go to the cloud model you select. Cross-session recall is local to your machine, not cloud-synced. |
| **Cross-model & cross-agent handoff** | **Partial** | Switch models in chat or assign different models to project roles so another model picks up from recorded project state and deliverables on disk. | Handoff transfers structured state and project records, not hidden internal model reasoning. Hookless hosts (Mistral Vibe) do not receive automatic continuity injection. |
| **Checkpoints & decision preservation** | **Shipped** | Inspect saved checkpoints, recorded decisions, and working-state history in the Checkpoints panel; user requests are kept distinct from standing decisions. | Promoting certain preferences to permanent standing rules may require explicit confirmation. |
| **Shared project context** | **Partial** | Agents inside a Project Room share a local project directory, deliverables, acceptance criteria, and Team Board records. | Individual agent memory remains per-profile. Multi-human cloud workspaces and RBAC are **Not Supported** (each seat is an independent local install). |

---

## 3. Autonomous Planning, Projects & Review

| Capability | Status | What You Can Do Today | Important Caveats |
| --- | --- | --- | --- |
| **Multi-agent Project Rooms** | **Shipped** | Describe a project in plain English, review an AI-proposed plan and team roster, assign models to each role, and coordinate work on a structured Team Board (`ASK`, `ANSWER`, `HANDOFF`, `BLOCKED`, `DISAGREE`). | Autonomous project execution runs while the desktop app stays open. |
| **Live Plan & Checklist Panel** | **Shipped** | Watch agents create and update step-by-step live checklists alongside chat, with past plans preserved for review. | Checklist adherence is model-guided. |
| **Autonomous Cross-Model Critic** | **Shipped** | Assign a separate AI model to critique deliverables against acceptance criteria, trigger automatic rework cycles in Projects, or invoke an on-demand Critic review in single Chat. | Projects support automatic rework and budget caps on the rework path; single-chat Critic is on-demand. |
| **Agent Performance Ledger** | **Shipped** | Tracks first-pass acceptance, rework cycles, token usage, and prohibition blocks across project runs so you can compare which models perform best on your tasks. | Stored locally per machine. |
| **Live Mid-Run Steering** | **Shipped** | Send steering updates mid-turn to active Claude Code, Codex, and Antigravity sessions without killing the run. | Other hosts queue steering messages until the turn finishes. |
| **Scheduled / Recurring Tasks (Cron)** | **Partial** | Schedule recurring jobs via the CEM888 CLI and background service. | CLI-only today; no graphical Missions/Schedule editor in the Desktop App yet. |

---

## 4. Verification, Receipts & Human Authority

| Capability | Status | What You Can Do Today | Important Caveats |
| --- | --- | --- | --- |
| **Per-tool hash receipts** | **Shipped** | Records SHA-256 input/output digests, tool names, outcomes, acting host, and timestamps for observed tool calls; inspectable and exportable from the Receipts view. | Per-tool receipts store SHA-256 digests rather than full raw artifacts and are not individually Ed25519-signed. |
| **Cryptographic verification attestations** | **Partial** | Verification attestations and policy rulings support offline-verifiable cryptographic signatures checked in-app, via CLI (`cem888 verify`), and at [cem888.ai/verify.html](https://cem888.ai/verify.html). | Signing keys reside on the local host (no external third-party timestamping authority). Legacy unsigned records are explicitly distinguished from verified records. |
| **Corrective execution (Resolve)** | **Partial** | Use the four-stage workflow — Detected → Returned → Executed → Verified — to address unfinished tool calls and check resulting evidence. | Scope depends on supported hosts and active verifier; distinct from automatic Project Critic rework. Not a guarantee of semantic correctness. |
| **Unsupported completion claim detection** | **Partial** | The post-turn Summary Ring distinguishes actions backed by successful tool receipts from statements without tool proof; Projects run independent Cross-Model Critic reviews against acceptance criteria. | Automated claim checks rely on structured receipt matching and review rules, not infallible semantic verification; guard hooks fail open on internal error. |
| **Human-defined prohibitions** | **Partial** | State rules in plain English (e.g., *"do not use google search"*). Matching actions trigger an in-chat runtime refusal card (`Allow once`, `Lift prohibition`, `Keep blocked`) on hooked hosts before execution. | Enforced on hooked hosts (Claude Code, Codex, Antigravity, Grok, built-in engine); not enforced on hookless hosts (Mistral Vibe). Maps to supported action classes and is not an OS-level kernel sandbox. |

---

## 5. Workspace, Productivity & Operational Controls

| Capability | Status | What You Can Do Today | Important Caveats |
| --- | --- | --- | --- |
| **Live Canvas Workbench** | **Shipped** | Agents render self-contained HTML and SVG layouts, dashboards, charts, and mocks beside the chat automatically, or preview local dev servers in the browser pane. | Preview intentionally blocks external network scripts (inline CSS/JS and built-in Tailwind only). |
| **Update-safe workspace customization** | **Shipped** | Customize personas, user instructions, skills, plugins, and observation trackers; app updates preserve local customizations instead of overwriting them. | Custom in-app workspace extensions currently support observation trackers (list/graph), not arbitrary custom React navigation screens. |
| **Prompt Builder** | **Shipped** | Turns rough prompts into structured, target-aware instructions inside the app. | Requires a configured model (runs a live model call). |
| **Summary Ring (Summarizer)** | **Shipped** | Produces a concise post-turn summary separating proven actions, unverified claims, incomplete items, and questions needing your input — outside the agent's active context window. | Uses a configured API model when available, with a deterministic receipt-only fallback offline. |
| **Cost, token & quota visibility** | **Partial** | Displays real subscription window usage (5-hour and weekly reset clocks where exposed by host) and token counts; triggers a recovery card on exhausted quota; supports cost/token ceilings on project rework. | USD figures are estimates, not vendor invoices; detailed per-model cost breakdown is CLI-only; quota-exhaustion switching is human-initiated, not automatic failover. |
| **Stall & loop detection** | **Shipped** | Detects quiet runs (no observable activity for 4+ minutes) and consecutive identical tool-call loops, surfacing clear alerts in Projects and Chat; Team Board escalation prevents infinite agent ping-pong. | Alerts the human operator rather than silently auto-terminating custom workflows. |
| **Native voice dictation & TTS** | **Partial** | Built-in live voice input and text-to-speech playback on macOS. | Live native dictation is macOS-only; Windows/Linux dictation is not supported. |
| **External apps, browser & MCP integrations** | **Partial** | Connects to Model Context Protocol (MCP) servers, Playwright browser automation, desktop/file tools, Control Room connection tests, and CLI messaging gateways (Telegram, Matrix, Email, Webhooks, QQ Bot). | Native built-in Slack, Discord, and WhatsApp gateway adapters and customer Plane/Jira/Linear sync are not shipped in the current release (connect via MCP or CLI tools where supported). |
| **Opt-in local at-rest encryption** | **Partial** | CLI command to encrypt supported local JSONL state stores using OS-protected keys. | Opt-in; covers supported JSONL stores only (local SQLite indexes and `.env` keys are not encrypted by this toggle). |

---

## Explicitly Not Supported Today

- Multi-human shared cloud workspaces, team cloud sync, or role-based access control (RBAC)
- Third-party compliance certifications (SOC 2, HIPAA, ISO 27001, EU AI Act conformity)
- Automatic, unattended cross-provider quota failover
- Running autonomous multi-agent projects while the desktop application is closed
- Open-source distribution (CEM888 is proprietary, paid commercial software — see [LICENSE](LICENSE))

Need a specific workflow or integration verified before purchase? Contact **[creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Capability%20Verification)**.
