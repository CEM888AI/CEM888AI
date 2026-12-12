# Installation & First-10-Minutes Onboarding

> CEM888 is proprietary, paid-only commercial software for all personal and business use. A 14-day evaluation permits temporary use before payment is required. Continued use after the evaluation or paid license expiration requires an active paid license. There is no unpaid edition, perpetual fallback entitlement, or automatic conversion to open-source licensing.

This guide walks you through installing **CEM888 Workspace** and running your first verified continuity and governance check in under 10 minutes.

---

## 1. Prerequisites

- **Active CEM888 account & license:** Create an account at [cem888.ai/register.html](https://cem888.ai/register.html). CEM888 is paid commercial software (Individual `$29/month`, Team `$499/month`, Enterprise from `$1,500/month`).
- **At least one AI model connection:** Either an existing supported CLI/subscription (Claude Code, OpenAI Codex, Antigravity, Grok, Mistral Vibe), a direct BYOK API key (OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek, xAI, Mistral, Groq, etc.), or a local model server (Ollama, LM Studio, vLLM, llama.cpp with 64K+ context).
- **Supported operating system:**
  - **macOS Apple Silicon (ARM64):** Verified primary platform.
  - **macOS Intel (x86_64), Windows x64, Linux x86_64 AppImage:** Published as early access.

---

## 2. Download & Install

Sign in at [cem888.ai/login.html](https://cem888.ai/login.html) to download the installer package for your operating system.

### macOS (Apple Silicon — Verified; Intel — Early Access)
1. Unzip `cem888-workspace-mac-silicon.zip` (or `cem888-workspace-mac-intel.zip`).
2. Drag **CEM888 Workspace.app** into `/Applications`.
3. **First-launch Gatekeeper note:** Current macOS builds are ad-hoc signed (not yet Apple-notarized). If macOS warns that the app is from an unidentified developer, right-click **CEM888 Workspace.app** → **Open** (or allow it once under *System Settings → Privacy & Security*).

### Windows x64 (Early Access)
1. Run `cem888-workspace-windows-x64-setup.exe`.
2. **First-launch SmartScreen note:** Current Windows early-access installers are **unsigned**, so Windows Defender SmartScreen will display an "Unknown publisher" warning. Click **More info → Run anyway** only if you downloaded the installer directly from `cem888.ai`.

### Linux x86_64 (Early Access)
1. Make the AppImage executable:
   ```bash
   chmod +x cem888-workspace-linux-x86_64.AppImage
   ./cem888-workspace-linux-x86_64.AppImage
   ```
2. Ensure FUSE is available on your distribution (or extract via `--appimage-extract` if needed).

---

## 3. Your First 10 Minutes

### Minute 1–3: Sign in and connect your first AI tool
1. Launch **CEM888 Workspace** and sign in with your `cem888.ai` account.
2. Open **Settings → Connected AI tools** (or click **`+ Connect`** in the top lane bar) to connect an existing CLI/subscription host or configure a BYOK API key.
3. **Zero-interference guarantee:** CEM888 runs per-launch inside Workspace and does **not** alter your standalone Claude Code, Codex, Antigravity, or Grok configurations unless you explicitly opt in.

![Control Room Connections showing provider connection status](../assets/screenshots/control-room-connections.png)
*Control Room → Connections (`v0.1.211`): test external connections explicitly before granting an agent access.*

### Minute 4–6: Test plain-English prohibition & cross-session continuity
1. In a new chat on a hooked host (such as the built-in engine, Claude Code, Codex, or Antigravity), send a plain-English rule:
   > `do not use google search`
2. Confirm the agent acknowledges the standing prohibition and its action class.
3. Open a **brand-new chat** on the same profile and ask:
   > `Which standing rules apply right now?`
4. Verify the agent recalls your exact rule without you repeating it.
5. Attempt a conflicting request (e.g., asking for a Google search) and observe the runtime refusal card offering **Allow once**, **Lift prohibition**, or **Keep blocked**.

### Minute 7–10: Inspect receipts, Summary Ring, and Live Canvas
1. Ask the agent to create a short HTML summary or dashboard — watch it render automatically in the **Live Canvas** panel beside your chat.
2. Expand the **Tool receipts** bar at the top of the conversation (or open the **Receipts** room) to inspect SHA-256 digests, outcomes, and timestamps for every observed tool call.
3. Review the post-turn **Summary Ring** to see how CEM888 separates actions backed by tool receipts from unverified statements.

---

## 4. Updates & Update-Safe Customizations

- When a new version ships, the **Update** button in CEM888 Workspace lights up cyan.
- Click **Update** to install the latest verified desktop app and engine release.
- **Update-safe customization:** Your personal profile instructions, memories, custom skills, plugins, and workspace trackers are preserved across updates rather than overwritten.

---

## 5. Clean Uninstall & Support

- If you opted in to standalone CLI host integration, disable it in **Settings → Connected AI tools** to restore your backed-up configuration cleanly.
- To remove the application, uninstall via the in-app uninstall option or remove the application bundle/installer from your OS.
- **Need help installing or onboarding a team?** Email **[creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Onboarding%20Support)**.
