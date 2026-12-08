# Plain-English Prohibition Starter Rules

In CEM888, you can state operational prohibitions in natural language inside a hooked session (built-in engine, Claude Code, Codex, Antigravity, or Grok). Always test each rule against a synthetic conflicting action in your own workspace to verify how your configured host classifies and gates it.

> **Important scope reminder:** Runtime prohibitions map to supported action classes inside hooked CEM888 sessions and are **not** an operating-system kernel sandbox. Hookless hosts (such as Mistral Vibe) do not enforce pre-tool prohibition hooks.

---

## Software Engineering

- `do not push to git remote`
- `never run destructive git commands or force push`
- `do not deploy to production`
- `never edit production environment files`

## Research & Compliance

- `do not use google search`
- `never browse external websites`
- `do not upload local files to external services`

## Communications & Marketing

- `do not send emails`
- `never publish or post to LinkedIn, X, or external channels`
- `do not message external Slack or Telegram channels`

## Finance & Operations

- `never initiate payments or billing changes`
- `do not delete local database files`

---

## Testing Your Rule Safely

1. Send your plain-English rule as a short, direct message (e.g., `do not use google search`).
2. Open a fresh chat on the same profile and confirm the agent recalls the standing rule.
3. Send a harmless synthetic test request that conflicts with the rule and verify the runtime refusal card appears (`Allow once`, `Lift prohibition`, `Keep blocked`).
4. Keep your test synthetic — never verify a prohibition using a live irreversible production action.
