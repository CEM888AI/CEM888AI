# Security, Data Boundaries & Responsible Disclosure

CEM888 is built as a local-first desktop application and runtime designed to run on customer-controlled hardware. Because actual security posture depends on your operating system, connected model providers, MCP servers, and workflow approvals, this page states clearly what CEM888 does and does not claim.

---

## 1. Data-Flow & Trust Boundaries

- **Local-first storage:** Project files, continuity records, checkpoints, prohibition rules, and execution receipts reside on your local machine. CEM888 does not centrally execute customer agents on hosted CEM888 servers.
- **Third-party model providers:** When you connect cloud AI subscriptions or BYOK APIs (such as Anthropic, OpenAI, Google, xAI, DeepSeek, Mistral, or OpenRouter), your prompts and the context required for a turn are sent directly to the provider you selected under that provider's terms and privacy policy.
- **Account & update checks:** CEM888 communicates with `cem888.ai` for account registration, initial installation, periodic entitlement refresh, and software updates. It does not proxy your model prompts or bill per token.
- **Credentials & local disk security:** Provider API keys configured locally are stored in user-restricted local profile files on disk; opt-in local store encryption is available via CLI for supported record stores (local SQLite indexes and `.env` files are not encrypted by that toggle). Customers should enable full-disk encryption (such as macOS FileVault or Windows BitLocker) and standard OS user-account protections.
- **Runtime prohibitions & guardrails:** Human-defined prohibitions enforce supported action classes inside hooked CEM888 sessions before tool execution. They are a human-authority control layer, **not** an operating-system kernel sandbox or a guarantee against every possible model or host failure mode.
- **Live Canvas isolation:** The built-in Canvas preview restricts external network scripts by design so rendered HTML/SVG previews run self-contained.

---

## 2. Explicit Compliance & Certification Disclaimer

CEM888.AI does **not** currently hold or claim:

- SOC 2 Type I or Type II attestation
- HIPAA Business Associate Agreement (BAA) or compliance certification
- ISO/IEC 27001 certification
- EU AI Act conformity certification
- Apple notarization (macOS builds are currently ad-hoc signed) or Windows Authenticode code signing (Windows early-access installers are currently unsigned)

If your organization requires formal security documentation or a deployment review before evaluation, contact **[creator@cem888.ai](mailto:creator@cem888.ai?subject=CEM888%20Security%20Review)**.

---

## 3. Responsible Vulnerability Reporting

**Do not** post security vulnerabilities, exploit payloads, credentials, API keys, private project records, or customer information in public GitHub issues, discussions, or pull requests.

Please report suspected vulnerabilities privately by email:

- **Security & engineering contact:** [creator@cem888.ai](mailto:creator@cem888.ai?subject=SECURITY%20-%20CEM888%20Vulnerability%20Report)

### What to include in a report

1. Affected product component and exact version (e.g., Desktop App `v0.1.211` or Engine `v1.0.117`) and operating system.
2. Clear, minimal reproduction steps using **synthetic data** only.
3. Observed security impact and any suggested remediation.
4. Whether you have observed active exploitation or shared the issue elsewhere.

### Our commitment

- We aim to acknowledge private security reports within **3 business days** and keep reporters updated as we investigate, remediate, and ship fixes.
- Please allow reasonable time for investigation and coordinated remediation before any public disclosure.

---

## 4. Safe Evaluation & Public Issue Hygiene

When opening public feedback or sharing screenshots/logs:

- Redact personal usernames, local absolute paths, API keys, tokens, and confidential business data.
- Use an isolated demo profile and synthetic project data when demonstrating bugs.
- Review our [Privacy Policy](https://cem888.ai/privacy.html) and [Proprietary Commercial Notice](LICENSE), or contact [legal@cem888.ai](mailto:legal@cem888.ai) for legal terms governing account and website data.
