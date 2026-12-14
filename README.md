# Stolos for Claude

<img src="./.claude-plugin/icon.png" alt="Stolos logo" width="120">

**Every Startup, before everyone else**

- Français — Toutes les startups, avant tout le monde
- 한국어 — 모든 스타트업을 누구보다 먼저

Search for existing company memos, read and summarize them, or research a company and save a new memo. Requires a Stolos account. Available actions depend on your account permissions.

## Legal

- [Privacy Policy](https://app.stolos.net/privacy)
- [Terms of Service](https://app.stolos.net/terms-of-service)

## Test in Claude Code

Run these commands from this plugin directory.

```sh
claude plugin validate . --strict
claude --plugin-dir .
```

In the session, run `/mcp` and sign in to Stolos. Use the full command with a company name or website.

- Find an existing memo link with `/stolos:search Acme`.
- Read an existing memo with `/stolos:get Acme`.
- Generate a memo with `/stolos:generate Acme`.

Generating a memo can save it to Stolos, so use a test account with permission to generate memos.
