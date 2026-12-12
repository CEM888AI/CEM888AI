# Frequently Asked Questions

## Product & Positioning

### How is CEM888 different from using ChatGPT, Claude, or Gemini directly?
Vendor apps keep your context, rules, and chat history inside that vendor's cloud. When you switch tools or hit a usage cap, you start over. CEM888 keeps your project context, checkpoints, standing prohibitions, deliverables, and execution receipts locally on your machine — and lets your chosen AI subscriptions, API keys, and local models work inside that shared environment.

### How is CEM888 different from BYOK chat wrappers or open-source agent CLIs?
Chat wrappers focus on sending prompts to multiple APIs; standalone CLIs focus on single-agent terminal runs. CEM888 combines multi-provider CLI/subscription and BYOK connections with local continuity, structured multi-agent Project Rooms, an independent Cross-Model Critic, plain-English runtime prohibitions, inspectable SHA-256 tool receipts, a post-turn Summary Ring, and a Live Canvas workbench in one desktop application.

### Do I still pay my AI model providers?
**Yes.** You bring the AI subscriptions (Claude, Codex/ChatGPT, Gemini/Antigravity, Grok, Mistral) and/or API keys you already pay for — or run local models. CEM888 charges only for the CEM888 software license with **zero per-token markup** and never resells provider quota. You are responsible for following each provider's terms of service.

---

## Privacy, Local-First & Security

### Does "local-first" mean nothing ever leaves my machine?
**No — and we will not pretend it does.** Local-first means CEM888 stores your workspace state, files, checkpoints, rules, and receipts on your own machine and does not centrally run your agents on CEM888 servers. Whenever you choose a cloud model (such as Claude, GPT/Codex, Gemini, Grok, or OpenRouter), your prompts and turn context are sent directly to that provider. Fully local inference requires configuring a local model runtime (Ollama, LM Studio, vLLM, or llama.cpp).

### Does CEM888 modify my existing Claude Code, Codex, or other CLI setups?
**No, not by default.** CEM888 runs per-launch inside Workspace and leaves your standalone CLI configurations untouched unless you explicitly opt in via **Settings → Connected AI tools**.

### Do you have SOC 2, HIPAA, ISO 27001, or EU AI Act certification?
**No.** CEM888 does not currently hold or claim those certifications. See [SECURITY.md](SECURITY.md) for exact data-flow boundaries and security disclosures.

### What happens to my customizations when CEM888 updates?
Updates are designed to be **update-safe**: your local persona files, user instructions, memories, custom skills, plugins, and workspace trackers are preserved across app and engine updates rather than overwritten.

---

## Platforms, Local Models & Limits

### Which operating systems are supported?
**macOS Apple Silicon** is our verified primary platform (currently ad-hoc signed, not Apple-notarized). **macOS Intel**, **Windows x64** (currently unsigned — SmartScreen prompt expected), and **Linux x86_64 AppImage** are published as **early access**. See [COMPATIBILITY.md](COMPATIBILITY.md).

### Can I run 100% local models?
Yes. CEM888 supports local inference through configured Ollama, LM Studio, vLLM, and llama.cpp endpoints with **at least a 64K context window**. Our integrated local model has also demonstrated project participation and hybrid workflows alongside cloud intelligence. Choose models based on your hardware and workload; evaluate specific model compatibility with features such as Cross-Model Critic.

### Does CEM888 automatically fail over when one provider hits a quota limit?
**No automatic unattended failover.** CEM888 tracks subscription window usage where exposed by the host and displays a recovery card when a limit is hit so you can **deliberately** switch models or hand off a project seat while keeping your local state intact.

### Can multiple teammates collaborate in a shared cloud workspace?
**Not today.** Multi-human shared cloud workspaces and RBAC are not supported. On Team and Enterprise plans, each seat is an independent local desktop installation on that person's machine (teams can still share project repositories via Git or their own internal file systems).

### Do autonomous projects keep running if I close the desktop app?
**No.** Autonomous multi-agent project execution runs while CEM888 Workspace stays open. Scheduled recurring CLI jobs are available via the CLI background service.

---

## Licensing, Pricing & Partners

### Is CEM888 open source?
**No.** CEM888 is **proprietary, paid commercial software** owned and operated by CEM Unlimited LLC. CEM888 is proprietary, paid-only commercial software for all personal and business use. A 14-day evaluation permits temporary use before payment is required. Continued use after the evaluation or paid license expiration requires an active paid license. There is no unpaid edition, perpetual fallback entitlement, or automatic conversion to open-source licensing. See [LICENSE](LICENSE).

### What does CEM888 cost?
- **Individual:** `$29 / month` (1 commercial seat)
- **Team:** `$499 / month` (up to 10 commercial seats + guided onboarding & priority support)
- **Enterprise:** Custom, from `$1,500 / month` (11+ seats, custom commercial licensing & architecture review)
- **Guided Business Pilot:** `$2,000` one-time (30-day rollout for up to 10 seats — contact sales)

### Can agencies, consultants, or resellers deploy CEM888 for clients?
Standard Individual, Team, and internal Business licenses do **not** grant resale, client-deployment, hosting, white-label, or OEM rights. Implementation partnerships and reseller/OEM licensing are available under separate written agreements — see [PARTNERS.md](PARTNERS.md) or email **[creator@cem888.ai](mailto:creator@cem888.ai)**.
