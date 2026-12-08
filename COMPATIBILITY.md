# Compatibility & Deployment Matrix

Confirm exact release compatibility before production deployment. This matrix reflects **Desktop App `v0.1.211`** and **Engine `v1.0.117`** (verified December 8, 2026).

---

## 1. Operating Systems & Desktop Packages

| Platform | Package Format | Current Status | Installation & Signing Notes |
| --- | --- | --- | --- |
| **macOS Apple Silicon (ARM64)** | `.zip` app bundle | **Verified (Primary)** | Ad-hoc signed (not Apple-notarized). Primary verified platform for desktop workflows, Live Canvas, Projects, and macOS live voice dictation. |
| **macOS Intel (x86_64)** | `.zip` app bundle | **Early Access** | Published alongside Apple Silicon releases; limited direct local verification. |
| **Windows x64** | `-setup.exe` installer | **Early Access** | Installer is currently **unsigned**; Windows SmartScreen will prompt on first install. Native voice dictation not available. |
| **Linux x86_64** | `.AppImage` | **Early Access** | Portable AppImage (`chmod +x` to run); limited direct desktop verification across distros. Native voice dictation not available. |

---

## 2. Connected AI Subscriptions & CLI Hosts

CEM888 connects to existing CLI/subscription hosts **without modifying your standalone CLI configurations** unless you explicitly opt in. You remain responsible for complying with each provider's terms of service.

| Host / Agent | Connection Method | Runtime Hooks (Continuity & Prohibitions) | Mid-Run Steering | Notes |
| --- | --- | --- | --- | --- |
| **Built-in CEM888 Engine** | Native local engine | Full supported runtime controls | Supported | Supports direct BYOK APIs, OAuth providers, MCPs, and local models. |
| **Claude Code** | Local CLI / Anthropic subscription | Supported (hooked) | Supported | Curated model list in Workspace UI; shows local token usage. |
| **OpenAI Codex** | Local CLI / ChatGPT-Codex subscription | Supported (hooked) | Supported | Exposes subscription window usage where available from local host state. |
| **Antigravity (Gemini)** | Local CLI / Google subscription | Supported (hooked) | Supported | Replaces legacy individual Gemini CLI path. |
| **Grok** | Local CLI / xAI | Supported (hooked) | Queued | One-shot stream observation for tool receipts. |
| **Mistral Vibe** | Local CLI / Mistral | **Hookless** *(prompt guidance only)* | Queued | Does not receive injected hook continuity or pre-tool prohibition gating. |

---

## 3. Direct Model APIs (Bring Your Own Key — Zero Markup)

Supported through the built-in CEM888 engine with direct billing from your provider:

- **First-class configured providers:** OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek, xAI (Grok), Mistral, Groq.
- **Additional catalog & cloud providers:** GitHub Copilot, Azure AI Foundry, AWS Bedrock, Hugging Face, NVIDIA NIM, Qwen, MiniMax, Z.ai (GLM), StepFun, Novita, and 100+ providers via the models catalog.
- **Custom endpoints:** Any OpenAI-compatible HTTP endpoint via local profile configuration.

---

## 4. Local Model Runtimes

| Runtime | Support Status | Requirements & Boundaries |
| --- | --- | --- |
| **Ollama** | **Supported (CLI / Engine config)** | Must expose **at least 64K context**; smaller context models are refused by the runtime. |
| **LM Studio** | **Supported (CLI / Engine config)** | Standard local server (`http://127.0.0.1:1234/v1`); 64K+ context required. |
| **vLLM** | **Supported (CLI / Engine config)** | OpenAI-compatible local endpoint; 64K+ context required. |
| **llama.cpp** | **Supported (CLI / Engine config)** | OpenAI-compatible local server; 64K+ context required. |

> **Local and hybrid workflows:** Local CLI/engine execution is supported when hardware meets the 64K context floor. Local-model participation in **Project Rooms and hybrid workflows** has been demonstrated with our integrated local model. Configure the model to suit your hardware and workload; compatibility with individual features such as Cross-Model Critic should be evaluated for the selected model.

---

## 5. Integrations, Tools & Messaging Gateways

| Category | Supported Today | Status / Notes |
| --- | --- | --- |
| **Model Context Protocol (MCP)** | stdio & HTTP MCP servers, curated optional catalog, OAuth-capable MCPs | **Shipped** (configure via CLI or Control Room) |
| **Browser Automation** | Playwright + Chromium engine browser tools; in-app embedded preview browser | **Shipped** (agent automation runs through engine Playwright tools) |
| **Desktop & File Operations** | Local terminal, file editing, desktop automation MCP / macOS computer-use tools | **Shipped** (macOS-primary for GUI automation) |
| **Web Search & Extraction** | Native search, Brave, DuckDuckGo, Exa, Firecrawl, Tavily, SearXNG, xAI | **Shipped** (requires provider key where applicable) |
| **Messaging Gateways (CLI Engine)** | Telegram, Matrix, Email, Webhook, Local API Server, QQ Bot | **Shipped (CLI)** — Native built-in Slack, Discord, and WhatsApp gateway adapters are **not** included in the current engine release (use MCP or webhooks if needed). |
| **Project / Issue Trackers** | Local CLI/MCP Kanban; external apps (Slack, Airtable, Linear, Notion, GitHub, Gmail, Obsidian, etc.) via Control Room / MCP | **Partial** — "Connected" in Control Room confirms a passed connection test; customer Jira/Plane/Linear native two-way sync is not built in. |

---

## 6. Local-First, Hybrid & Offline Execution Boundaries

A local-first desktop app does **not** automatically mean zero network usage or full offline inference. Verify each layer for your environment:

| Layer | Local / Offline Behavior | Network Behavior |
| --- | --- | --- |
| **Workspace state, checkpoints, rules & receipts** | Stored locally on your machine. | Not uploaded to CEM888 servers for agent execution. |
| **Model inference** | Fully local only if configured with a local runtime (Ollama, LM Studio, vLLM, llama.cpp). | Cloud subscriptions and BYOK APIs send prompts and tool context directly to the provider you chose. |
| **Receipt & attestation verification** | Offline verification supported via in-app verifier and CLI (`cem888 verify`). | Optional web verification available at [cem888.ai/verify.html](https://cem888.ai/verify.html). |
| **Account, licensing & app updates** | Active license entitlements verify locally during their valid period. | Requires network access to `cem888.ai` for initial account/install claim, periodic entitlement refresh, and in-app updates. |
| **Summary Ring** | Deterministic receipt-only summary works without a cloud call. | Natural-language turn summaries use a configured cloud API key when present. |

---

## Deployment Verification Checklist

Before rolling CEM888 out to a team, confirm:

1. Target operating system (`macOS Apple Silicon` verified vs early-access `macOS Intel`, `Windows x64`, `Linux x86_64`).
2. Approved model providers and your organization's compliance with each provider's subscription or API terms.
3. Which hosts require runtime prohibition hooks (use hooked hosts rather than hookless hosts for gated workflows).
4. Local backup and disk-encryption policy (e.g., macOS FileVault / BitLocker) for workstations holding workspace state and `.env` API keys.

Questions about a specific stack or enterprise environment? Email **[creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Compatibility%20Inquiry)**.
