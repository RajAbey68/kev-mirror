# AGENTS.md — Open Agent Harness contract

Repo: `RajAbey68/kev-mirror`
Ticket: CAT-171 / C6F-81

This file is the shared contract for every agent that works in this repo.

## Stack

- Machine-generated mirror of the CISA Known Exploited Vulnerabilities catalog.
- Artifact: `known_exploited_vulnerabilities.json`
- Refresh workflow: `.github/workflows/update-kev.yml` (every 6 hours; falls back to r.jina.ai)
- Gate workflow: `.github/workflows/gates-main.yml`
- Local hooks: `.pre-commit-config.yaml` and `.semgrep/`
- No application runtime, package manager, or compile step.

## Commands

Run these from the repository root.

### Tests

Validate the catalog JSON the same way `.github/workflows/update-kev.yml` does:

```bash
python3 -c "import json;d=json.load(open('known_exploited_vulnerabilities.json'));assert d.get('vulnerabilities');print('catalogVersion',d.get('catalogVersion'),'count',len(d['vulnerabilities']))"
```

### Lint

Local invariant scan from `.pre-commit-config.yaml`:

```bash
semgrep scan --config .semgrep --error --severity ERROR --metrics=off --quiet --exclude node_modules --exclude .venv --exclude .next --exclude dist --exclude build .
```

Secret scan used by `.github/workflows/gates-main.yml`:

```bash
gitleaks detect --source . --redact --no-banner -v
```

Python lint from the same gate workflow (this repo currently has no `.py` files):

```bash
ruff check --output-format concise --exclude node_modules --exclude .venv --exclude .next .
```

### Build

This repository has no build command. The published artifact is `known_exploited_vulnerabilities.json`.

## Rules

1. PR-only. Do not push to `main`. Open a pull request for every change. Do not merge without Raj's explicit approval.
2. No secrets. Never print, echo, log, or commit a secret, token, password, or API key.
3. TDD. Write the named failing test first, then implement the change that makes it pass.
4. Two-fail stop. After two failed fix rounds, stop and report the failure. Do not keep retrying.
