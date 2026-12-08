# CEM888.AI

### Don't just use AI. Make it yours.

**Your knowledge. Your work. Your rules.**

CEM888 is a local-first, model-independent desktop workspace and agent runtime that brings the AI subscriptions, API keys, and local models you already pay for into one environment you control — with persistent project continuity, human-defined runtime rules, multi-agent project execution, and inspectable execution receipts.

> **Commercial Proprietary Software:** This repository is the public product documentation, release notes, demonstration index, and evaluation guide for **CEM888.AI** (operated by CEM Unlimited LLC). CEM888 is **paid commercial software, not open source**. Production source code is proprietary and is not distributed here.

**[Get CEM888](https://cem888.ai/) · [Create Account](https://cem888.ai/register.html) · [Verify a Receipt](https://cem888.ai/verify.html) · [Watch Demos](demos/README.md) · [Enterprise & Partners](PARTNERS.md)**

---

![CEM888 multi-agent workspace with Live Canvas preview and tool receipt bar](assets/screenshots/live-canvas-workbench.png)
*CEM888 Workspace showing multi-provider agent lanes, the tool receipts indicator bar, and the side-by-side Live Canvas workbench.*

---

## Why CEM888?

Most teams work **inside** separate AI vendors' silos — copying context from one tab to another, repeating standing instructions every session, losing track of decisions when a model hits a usage cap, and taking an agent's word that a task was completed.

CEM888 reverses that relationship: **your AI agents work inside a locally maintained working environment owned by you.**

- **Your AI should work inside your business — not the other way around.** Working state, project artifacts, rules, and execution receipts live on your machine under your control.
- **The models may change. Your intelligence stays with you.** Switch models or sessions without starting from a blank chat.
- **Delegate the project, not the prompt.** Assign different models to project roles in a shared local Project Room with structured handoffs and cross-model review.
- **Your rules, enforced before anything runs.** State prohibitions in plain English; matching actions are intercepted by the runtime on supported hosts before execution.
- **Every project leaves a trail you can check.** Inspect recorded tool-call hash digests and cryptographically verifiable attestations instead of relying solely on an agent's self-report.
- **More finished work from the budget you already spend.** Bring your existing subscriptions and API keys with zero token markup.

---

## What You Can Accomplish Today

Verified against **Desktop App `v0.1.211`** and **Engine `v1.0.117`** (December 2026). See [FEATURES.md](FEATURES.md) for the complete capability matrix with exact caveats.

| Capability | What It Does Today | Current Status |
| --- | --- | --- |
| **Connect existing subscriptions, APIs & local models** | Work with Claude Code, OpenAI Codex, Antigravity (Gemini), Grok, Mistral Vibe, direct BYOK APIs (OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, xAI, Mistral, Groq, custom OpenAI-compatible endpoints), and local models (Ollama, LM Studio, vLLM, llama.cpp). Does not alter standalone CLI configs unless you opt in. | **Shipped** *(local models CLI-configured, 64K+ context required)* |
| **Cross-session & cross-model continuity** | Persists working state, checkpoints, and standing rules on disk and reloads them into new sessions and project handoffs so you do not re-explain your context. | **Shipped** *(structured state handoff; hookless hosts excluded from auto-injection)* |
| **Multi-agent Projects & Team Board** | Define a project in plain English, assign models to distinct roles, coordinate via structured Team Board handoffs, and review deliverables in one Project Room. | **Shipped** *(runs while desktop app is open; independent per-machine install)* |
| **Autonomous Cross-Model Critic** | Route completed project deliverables — or any single chat reply — to a second AI model to benchmark, critique, and drive structured rework against acceptance criteria. | **Shipped** *(autonomous rework in Projects; on-demand in Chat)* |
| **Human-defined prohibitions** | Write rules in plain English (e.g., *"do not use google search"*). Matching action classes trigger a runtime refusal card (`Allow once`, `Lift prohibition`, `Keep blocked`) before execution on hooked hosts. | **Shipped** *(hooked hosts; coarse action classes; fails open on internal error)* |
| **Tool hash receipts & cryptographic verification** | Records SHA-256 input/output digests per observed tool call and supports offline-verifiable signed verification attestations in-app, via CLI, and at [cem888.ai/verify.html](https://cem888.ai/verify.html). | **Shipped** *(tool calls are hash-digested; attestations are signed)* |
| **Summary Ring (Claim vs. Proof)** | After each turn finishes, summarizes what was done — separating receipt-backed actions from claims without tool evidence, unresolved items, and questions waiting on you. | **Shipped** |
| **Live Canvas & update-safe customization** | Agents render interactive HTML/SVG previews, dashboards, and diagrams beside the chat automatically. Local customizations (personas, memories, skills, extensions) are preserved across app updates. | **Shipped** *(custom widgets currently support observation trackers; not arbitrary app pages)* |
| **Prompt Builder** | Rewrites rough instructions into clear, structured prompts tailored to your target agent or workflow. | **Shipped** *(requires configured model)* |
| **Stall, loop & quota visibility** | Alerts on quiet runs and repeated identical tool-call loops; displays subscription usage windows and surfaces a recovery card when a provider quota is exhausted. | **Shipped** *(human-initiated handoff on quota exhaustion)* |
| **External tools, browser & MCP** | Connects to Model Context Protocol (MCP) servers, Playwright browser automation, desktop/file tools, and CLI messaging gateways (Telegram, Matrix, Email, Webhooks, QQ Bot). | **Shipped / Partial** *(see [COMPATIBILITY.md](COMPATIBILITY.md))* |

---

## See It Working

Real product captures from **Desktop App `v0.1.211`** on an isolated demo profile — no fabricated metrics, no simulated UI.

| Cross-Session Continuity Recall (`v0.1.211`) | Runtime Prohibition Gate Card (`v0.1.211`) |
| :---: | :---: |
| ![New chat recalling a standing prohibition from disk](assets/screenshots/continuity-new-chat-recall.png) | ![Runtime prohibition gate blocking a conflicting request](assets/screenshots/prohibition-gate-refusal.png) |
| *A brand-new chat recalls a previously stated rule without repeating it.* | *Runtime gate intercepts a conflicting action with Allow once / Lift / Keep blocked.* |

**Watch real runtime recordings on [cem888.ai](https://cem888.ai/):**
- [One Shared Environment — Product Overview Video (MP4)](https://cem888.ai/assets/demos/one-shared-environment.mp4)
- [Multi-Agent Projects & Enterprise Workflow (MP4)](https://cem888.ai/assets/demos/enterprise-demo.mp4)
- [Tool Receipts & Inspection (MP4)](https://cem888.ai/assets/demos/receipts-demo.mp4)
- [Runtime Prohibitions Enforcement (MP4)](https://cem888.ai/assets/demos/prohibitions-demo.mp4)
- [Intelligent Prompt Builder (MP4)](https://cem888.ai/assets/demos/prompt-builder-demo.mp4)

See [demos/README.md](demos/README.md) for full walkthroughs, screenshots, and reproducible evaluation scenarios.

---

## Supported Platforms & Connections Snapshot

- **Operating Systems:** Verified on **macOS Apple Silicon** (ad-hoc signed). **macOS Intel**, **Windows x64** (unsigned installer; SmartScreen prompt expected), and **Linux x86_64 AppImage** are published as **early access**.
- **AI Subscriptions & CLI Hosts:** Claude Code, OpenAI Codex, Antigravity (Gemini), Grok, Mistral Vibe *(hookless)*, and the built-in local CEM888 engine.
- **Direct APIs (BYOK):** OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek, xAI, Mistral, Groq, and OpenAI-compatible endpoints.
- **Local Models:** Ollama, LM Studio, vLLM, and llama.cpp *(CLI-configured; 64K+ context required)*.

Full OS, provider, local-inference, and integration matrix: **[COMPATIBILITY.md](COMPATIBILITY.md)**.

---

## What You Own — And What We Will Not Pretend

| Dimension | Honest Boundary |
| --- | --- |
| **You own** | Your local workspace files, project artifacts, checkpoints, memory records, rules, and exported receipts on your machine. |
| **You choose** | Which subscriptions, API keys, local models, and MCP integrations to connect — and which model holds each project seat. |
| **Models are accessed via** | Provider-sanctioned APIs, CLI hosts, or local runtimes under each provider's own terms. CEM888 does not resell tokens or manufacture provider quota. |
| **You do not control** | Third-party model behavior, upstream rate limits, or changes to external providers' terms and APIs. |
| **You bear** | Local machine security, backups, disk retention, and provider billing. |

**Explicitly not claimed today:**
- **Not a cloud multi-user SaaS:** Each license seat is an independent local desktop installation (no hosted shared multi-human workspaces or RBAC).
- **Not "zero cloud traffic" when using cloud models:** Local-first means your workspace state lives on disk; prompts sent to cloud models still go to the provider you chose.
- **Not SOC 2 / HIPAA / ISO 27001 / EU AI Act certified.**
- **Not automatic quota failover:** When a provider hits a limit, CEM888 detects it and lets you switch or hand off deliberately.
- **Not an OS-level kernel sandbox:** Runtime prohibitions enforce supported action classes inside hooked CEM888 sessions and fail open on internal error.

---

## Plans & Getting Started

You pay your CEM888 license directly plus your existing model providers directly — **no per-token markup**.

| Plan | Published Pricing | Includes |
| --- | --- | --- |
| **Individual** | **$29 / month** | 1 commercial seat, all supported model hosts & BYOK APIs, local continuity, Projects, Live Canvas, Cross-Model Critic, Prohibitions, Receipts. |
| **Team** | **$499 / month** | Up to 10 commercial seats (independent local installs), guided onboarding, priority engineering support. |
| **Enterprise** | **Custom, from $1,500 / month** | 11+ seats, custom commercial licensing, architecture & workflow review. |
| **Guided Business Pilot** | **$2,000 one-time** *(contact sales)* | 30-day structured business rollout (up to 10 seats) on your own workflows. |

1. **Install & onboard in 10 minutes:** [docs/installation.md](docs/installation.md)
2. **Test CEM888 on your own real workflow:** [docs/evaluation.md](docs/evaluation.md)
3. **Create an account & download:** [cem888.ai/register.html](https://cem888.ai/register.html)

---

## Documentation Index

| Document | Purpose |
| --- | --- |
| [FEATURES.md](FEATURES.md) | Verified capability matrix across all 17 product areas with honest status & caveats |
| [COMPATIBILITY.md](COMPATIBILITY.md) | Operating systems, subscriptions, APIs, local models, MCPs & offline boundaries |
| [docs/installation.md](docs/installation.md) | Installation, first-10-minutes setup, updates & support |
| [demos/README.md](demos/README.md) | Clean `v0.1.211` screenshots, hosted runtime videos & observable test demos |
| [examples/README.md](examples/README.md) | Business workflow guides & safe community starter templates (Canvas, rules, briefs) |
| [docs/evaluation.md](docs/evaluation.md) | Objective self-evaluation protocol & pilot scorecard |
| [CHANGELOG.md](CHANGELOG.md) | Customer-facing release notes (`v0.1.211` app / `v1.0.117` engine) |
| [FAQ.md](FAQ.md) | Technical, commercial, privacy & licensing FAQ |
| [SECURITY.md](SECURITY.md) | Data-flow boundaries, encryption scope & responsible vulnerability reporting |
| [PARTNERS.md](PARTNERS.md) | Enterprise deployment, implementation partners & reseller/OEM inquiries |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Public feedback, bug reporting & community template contributions |

---

## For Businesses & Implementation Partners

Looking to deploy CEM888 across an engineering, operations, or consulting team — or partner to deliver CEM888 workflows for clients?

- **Enterprise rollouts & guided pilots:** [PARTNERS.md](PARTNERS.md)
- **Direct contact:** [creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Enterprise%20%26%20Partner%20Inquiry)
- **Licensing & legal inquiries:** [legal@cem888.ai](mailto:legal@cem888.ai)

---

## About CEM888.AI

CEM888.AI is independently built and funded by founder Chandler Morone through **CEM Unlimited LLC** (Florida, USA).

- **Website:** [cem888.ai](https://cem888.ai/)
- **Licensing & privacy:** [Proprietary Commercial Notice](LICENSE) · [Privacy Policy](https://cem888.ai/privacy.html) · [legal@cem888.ai](mailto:legal@cem888.ai)
- **Support & commercial inquiries:** [creator@cem888.ai](mailto:creator@cem888.ai)

*© 2026 CEM Unlimited LLC. All rights reserved. CEM888 and CEM888.AI are trademarks of CEM Unlimited LLC. All third-party product names and trademarks belong to their respective owners. This documentation repository does not grant software, source, or redistribution rights.*
