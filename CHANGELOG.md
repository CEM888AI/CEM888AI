# Changelog

Customer-facing release notes for **CEM888 Workspace** (Desktop App) and **CEM888 Engine**. For the web changelog, see [cem888.ai/changelog.html](https://cem888.ai/changelog.html).

> **Current verified versions (December 8, 2026):** Desktop App **`v0.1.211`** · Engine **`v1.0.117`**

---

## December 2026

### Desktop App `v0.1.211` (2026-12-08)
- **Stability fix:** Resolved a crash where non-ASCII characters (such as em dashes) in chat or output could close the desktop application.
- **Cross-platform release parity:** Published matching `v0.1.211` builds across macOS Apple Silicon (verified) plus early-access macOS Intel, Windows x64, and Linux x86_64 AppImage packages.

### Desktop App `v0.1.210` & Engine `v1.0.117` (2026-12-08)
- **Live stream steering & hookless host guidance:** Expanded live mid-run steering support and added plan + Live Canvas prompt guidance for hookless CLI lanes (such as Mistral Vibe).
- **Project seat marks:** Clearer visual indicators showing which model/agent holds each role in a Project Room.
- **Prohibition ingress hardening (Engine `v1.0.117`):** Refined prohibition capture so internal team board updates and pasted multi-line task briefs are not mistakenly recorded as owner prohibitions.

### Desktop App `v0.1.208` – `v0.1.209` (2026-12-07)
- **Autonomous Cross-Model Benchmark Critic:** Added an independent cross-model reviewer for Projects (driving structured rework cycles against acceptance criteria with optional cost/token ceilings) plus an on-demand Critic selector in single Chat.
- **Agent Performance Ledger:** Records first-pass acceptance, rework cycles, token totals, and prohibition blocks per agent across project runs.

### Desktop App `v0.1.204` – `v0.1.207` (2026-12-07)
- **Live mid-run steering (`v0.1.207`):** Steer running Claude Code, Codex, and Antigravity turns live without cancelling the session.
- **Group-chat project wakeups (`v0.1.207`):** Improved Team Board coordination so teammates wake on targeted questions without creating infinite reply loops.
- **Credit-limit & stale-model recovery (`v0.1.204` – `v0.1.206`):** Automatically surfaces a recovery card when a provider hits a usage limit or a pinned project model goes stale, letting you switch models and continue deliberately.
- **Resizable Plan / Checklist panel (`v0.1.204`):** Added draggable split controls and preserved past plans for review.

### Desktop App `v0.1.201` – `v0.1.203` & Engine `v1.0.113` – `v1.0.116` (2026-12-07)
- **Cryptographic Proof Layer:** Added offline-verifiable cryptographic signatures for verification attestations and policy rulings, native in-app verification badges requiring strict payload/key consistency, offline CLI verification (`cem888 verify`), and the public client-side web verifier at [cem888.ai/verify.html](https://cem888.ai/verify.html).
- **Opt-in local at-rest encryption (Engine `v1.0.113`):** Added CLI encryption for supported local record stores backed by OS-protected keys.

### Desktop App `v0.1.198` – `v0.1.200` (2026-12-05 – 2026-12-06)
- **Stall & loop detection (`v0.1.200`):** Automatically flags quiet runs (4+ minutes without observable activity) and consecutive identical tool-call loops in Projects and Chat.
- **Subscription quota visibility (`v0.1.200`):** Displays real 5-hour and weekly subscription window usage and reset timers where exposed by the connected host, alongside real token totals.
- **Live Canvas switching fix (`v0.1.199`):** Agents can reliably switch the Canvas panel to the latest rendered HTML/SVG artifact.
- **In-chat prohibition refusal cards (`v0.1.198`):** Surfaced interactive runtime refusal cards (`Allow once`, `Lift prohibition`, `Keep blocked`) directly inside the chat thread.

### Desktop App `v0.1.190` – `v0.1.197` & Engine `v1.0.105` – `v1.0.112` (2026-12-01 – 2026-12-04)
- **Native macOS Voice Dictation & TTS (`v0.1.196`):** Added native macOS live voice input and configurable voice playback.
- **Update-safe customization preservation:** Standardized update behavior so local personas, memories, skills, plugins, and workspace extensions survive updates intact.
- **Core-runtime prohibition enforcement & checkpoint hardening (`v1.0.105` – `v1.0.112`):** Moved prohibition enforcement into the core runtime and tightened checkpoint semantics so user requests are not mistakenly promoted into standing decisions.
- **Receipts attribution (`v0.1.194`):** Receipts clearly display both the profile and the acting host for every recorded action.
- **Projects Room redesign & failed-review recovery (`v0.1.190`):** Unified Team Chat, step panel, and one-click `Fix & resume` recovery when a review fails.

---

## November 2026

- **Zero-interference external tool isolation (2026-11-26):** CEM888 Workspace stopped modifying standalone external CLI configs by default; standalone integration is strictly opt-in with clean backup and restore.
- **Unified commercial release channel (2026-11-19):** Consolidated desktop app and engine delivery into the commercial in-app update channel.

---

*For upgrade help or to report a release regression, see [CONTRIBUTING.md](CONTRIBUTING.md) or email [creator@cem888.ai](mailto:creator@cem888.ai).*
