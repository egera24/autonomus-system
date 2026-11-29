# autonomus-system

Implementation repository for the **Autonomus System** — an autonomous software-engineering platform that takes a
task from intake to a reviewed, mergeable change while a human keeps authority over goals, risk, money and
irreversible actions.

**Status: empty by design.** Nothing is implemented yet. The architecture is being designed in the planning phase;
the E0 "Foundations" scaffold will be created here only after the planning gates (G2–G6) are passed.

- Planning workspace (local, not this repo): `C:\Python Projects\AI Coding\Autonomus System`
- Reference architecture and decisions live there (`DECISIONS.md`, `docs/`, `research/notes/`).
- This repository will hold code, tests, infrastructure definitions and CI for the platform itself.

## Ground rules for this repository

- No secrets, credentials, customer data or private repository contents. Ever.
- No production merge/deploy automation until the human gates are approved.
- Small changes, trunk-based flow, pull requests, required checks.
- **Visibility note:** this repository is currently **private** on GitHub Free, so server-side branch protection is
  not available until it is made public or the account is upgraded. Until then, protection is procedural: no direct
  pushes to `main`, PR-only merges, human review.

## Where things will go (E0, not yet created)

```text
src/            # control plane, workflow engine, adapters
tests/          # unit + contract tests
infra/          # local compose, migrations, scripts
docs/           # architecture pointers (canonical docs stay in the planning workspace)
```
