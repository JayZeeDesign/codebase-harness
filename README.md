# codebase harness

Portable, codebase-agnostic skills for spinning up unfamiliar repos fast and
shipping reliably. Together they form a small **harness**: a reproducible stack,
a real test gate, and a verify-before-ship loop — the scaffolding that lets an
agent build and verify software with minimal human attention.

## Skills

### [`setup-codebase-harness`](skills/setup-codebase-harness/SKILL.md) — the master skill

The orchestrator. Sets up the whole harness for an unfamiliar repo so an agent can
work it reliably: **legible** (map-not-manual docs + custom lints), **executable**
(one-command dev stack), **verifiable** (e2e gate + verify-before-ship loop), plus
commit hygiene and entropy control. Delegates to the three focused skills below.

**Use it:** *"set up the harness for this repo"* / *"make this codebase agent-ready."*

---

### [`dev-local-setup`](skills/dev-local-setup/SKILL.md)

Scaffolds a one-command `dev-local` launcher for **any** codebase. An agent
investigates the repo (services, ports, infra deps, package manager), then
generates a single `scripts/dev-local.sh` that runs every dev server in one tmux
session — plus a short skill doc so it's discoverable later.

- `SKILL.md` — the procedure (discover → generate → document → hand off).
- `assets/dev-local.template.sh` — a fill-in-the-blanks bash skeleton with
  `up`/`down`/`status`/`logs`/`restart`/`attach`.

**Use it:** *"set up dev-local for this project."*

### [`e2e-setup`](skills/e2e-setup/SKILL.md)

Sets up a trustworthy end-to-end test suite — the per-PR gate. Encodes the
practices that keep e2e honest: real flows over bypass, a reusable auth/session
helper, layered (client → server → product) assertions, video+trace evidence,
test-vs-bug triage, and sandbox-only external services.

**Use it:** *"set up e2e tests for this repo."* (Builds on `dev-local-setup`.)

### [`pr`](skills/pr/SKILL.md)

The verify-before-ship loop. The main agent orchestrates and fixes; a fresh
**verifier sub-agent drives the real app** to prove the just-built feature works
(the subjective check), the main agent runs the objective codified checks as a
regression sweep, then opens a PR with a reviewable video link. Never ships on red.

**Use it:** *"/pr"* / *"open a PR for this."* (Builds on `dev-local-setup` + `e2e-setup`.)

`setup-codebase-harness` orchestrates these into the three pillars — **legible**
(docs map + custom lints) · **executable** (`dev-local-setup`) · **verifiable**
(`e2e-setup` → gate, `pr` → ship) — plus commit hygiene and entropy control.

## Install

Drop a skill folder into your agent's skills directory (e.g.
`~/.claude/skills/` for Claude Code, or a project's `.claude/skills/`), or copy
this whole repo there.
