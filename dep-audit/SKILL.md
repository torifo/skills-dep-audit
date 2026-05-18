---
name: dep-audit
description: Use when auditing project dependencies for vulnerabilities, outdated versions, or unused packages - reports findings with severity and recommended actions
---

# Dependency Auditor

## Overview

Audit dependencies for security vulnerabilities, outdated versions,
and unused packages. Report findings categorized by severity with
clear upgrade or removal paths.

## When to Use

- Periodic security review
- Before a major release
- After CVE alerts
- Reducing bundle size by removing unused deps
- Onboarding to a project (assess debt)

## Workflow

### Step 1: Detect Package Manager

```bash
ls package-lock.json yarn.lock pnpm-lock.yaml bun.lockb 2>/dev/null
ls Pipfile.lock poetry.lock requirements.txt 2>/dev/null
ls go.sum Cargo.lock 2>/dev/null
```

### Step 2: Run Vulnerability Audit

| Manager | Command |
|---------|---------|
| npm | `npm audit --json` |
| yarn | `yarn audit --json` |
| pnpm | `pnpm audit --json` |
| bun | `bun pm ls --all` (then check against advisory DB) |
| pip | `pip-audit` |
| poetry | `poetry export -f requirements.txt \| pip-audit -r /dev/stdin` |
| go | `govulncheck ./...` |
| cargo | `cargo audit` |

### Step 3: Check Outdated

```bash
npm outdated --json
yarn outdated --json
pnpm outdated --json
pip list --outdated
```

### Step 4: Find Unused

```bash
# Node
npx depcheck
# or
npx knip

# Python
pip-autoremove --check
```

### Step 5: Categorize Findings

```
Severity ranking:
  CRITICAL — RCE, auth bypass, data exfiltration
  HIGH     — significant vulnerability, easy exploit
  MEDIUM   — limited impact, requires conditions
  LOW      — informational, low impact
  INFO     — outdated but no known vuln
```

### Step 6: Report

```
📊 Dependency Audit Report

🔴 CRITICAL (1) — patch immediately:
  lodash@4.17.20 → 4.17.21+ (CVE-2021-23337, RCE)
    Fix: npm install lodash@^4.17.21

🟠 HIGH (2):
  axios@0.21.0 → 0.21.4+ (CVE-2021-3749, ReDoS)
    Fix: npm install axios@^0.21.4
  ...

🟡 MEDIUM (3): ...

📦 OUTDATED (no CVE) (12):
  react@17.0.2 → 18.3.0 (major)
  typescript@4.5.0 → 5.4.0 (major)
  ...

🗑 UNUSED (4):
  moment              (no imports found, 290KB)
  lodash.debounce     (no imports found, 8KB)
  ⚠️ Verify these aren't used dynamically before removing

Total: 6 vulnerabilities, 12 outdated, 4 unused
```

### Step 7: Propose Fix Plan

For each finding, propose action:
- Patch version: `npm install pkg@^current.x.latest` (safe)
- Minor version: usually safe, test before merge
- Major version: breaking changes, plan migration
- Removal: confirm not used dynamically

Group by impact:
- **No-risk** (patch versions): can apply immediately
- **Low-risk** (minor versions): apply, run tests
- **Plan needed** (major versions): separate task

## Rules

1. ALWAYS show CVE IDs for vulnerabilities
2. ALWAYS group by severity
3. NEVER auto-upgrade major versions without user approval
4. ALWAYS verify "unused" deps with grep before removing
5. ALWAYS run tests after any dependency change

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Upgrading all to latest blindly | Patch first, then minor, then major |
| Removing "unused" deps used dynamically | Grep for string references |
| Ignoring transitive vulnerabilities | Report them too, may need overrides |
| Skipping post-upgrade tests | Always run tests after changes |

## Red Flags — STOP

- "It's just a low-severity CVE, ignore it" → fix or document why
- "Major version is just a number bump" → read changelog first
- "Unused deps add no risk, leave them" → bundle bloat + supply chain risk
- "I'll upgrade everything in one commit" → atomic commits per upgrade
