# geet-audit

[![skills.sh](https://skills.sh/b/geetcr4ck/geet-audit)](https://www.skills.sh/geetcr4ck/geet-audit)

A deep audit skill for AI coding agents: usability, transparency, privacy, and security of a GitHub project or website, with reproducible self-verification instructions for every finding.

## Install

Requires Node.js 22.20 or later.

```bash
npx skills add geetcr4ck/geet-audit
```

Install it user-wide (available in every project) instead of only in the current project:

```bash
npx skills add geetcr4ck/geet-audit -g
```

Target a specific agent, for example Claude Code:

```bash
npx skills add geetcr4ck/geet-audit --skill geet-audit -a claude-code
```

Preview what the repository contains without installing anything:

```bash
npx skills add geetcr4ck/geet-audit --list
```

## Usage

Once installed, ask your agent to audit a project, for example:

> Use the geet-audit skill to audit https://github.com/OWNER/REPO

## What the audit covers

Every audit follows the same 8-chapter structure:

1. **Reconnaissance & Project Identity** — maintainer legitimacy, activity, license, typosquatting signs.
2. **Safe Acquisition & Supply Chain** — dependencies, lockfiles, version pinning.
3. **Static Code Scan** — dangerous patterns, obfuscation, hardcoded tokens/webhooks, post-install scripts.
4. **Release Integrity, Binaries & Checksums** — `SHA256SUMS`, reproducible builds, code signing.
5. **Network, Telemetry & Website Surface** — security headers, third-party domains, tracking, phishing signs.
6. **Usability & Value** — documentation, ease of use, cross-OS compatibility, hidden paywalls or limits.
7. **Safe Dynamic Testing** — runtime behavior observed in a sandbox or VM.
8. **Scoring Matrix & Audit Summary** — a 1–5 score per aspect, key findings, main risks, and unverifiable items.

Each chapter includes read-only or sandboxed self-verification commands for:

- **Windows PowerShell v5.1** (Desktop Edition, not PowerShell 7)
- **Windows CMD**
- **Linux** (`bash` / `sh`)
- **macOS** (`zsh` / `bash`)

Findings are separated into *Verified Facts*, *Risk Indicators*, and *Unverifiable Items* — no assumptions without evidence.

## Repository layout

```text
skills/
  geet-audit/
    SKILL.md
```

## License

[MIT](LICENSE)
