# USBless Dualboot docs

Status: current
Last verified: 2026-12-25 (classification pass, not a line-by-line re-verification).
Owner: this index for doc status, ownership and precedence. Read this before any other doc.

Precedence: code and live tool output (`probe --json`, `status --json`) >
current runbook or safety doc below > plan > archived snapshot or case study.
A doc with no status header, date or index row here is unverified: check it
against code before citing it.

## Canonical owners (one owner per fact, other copies point here)

- Validated versus pending coverage: `COVERAGE.md`. README, `llms.txt` and
  release notes point here; they do not restate results.
- Acceptance criteria for coverage work: `PARITY-PLAN.md` (plan, expires when
  its criteria are met or superseded).
- Destructive-operation policy: `SAFETY.md`. Recovery procedure: `RECOVERY.md`.
- Agent workflow and guardrails: root `AGENTS.md` plus `SKILL.md` (agent-loaded,
  exempt from status headers). `llms.txt` is the one-file brief derived from
  them; update it in the same PR when they change.
- Windows-native platform facts: `platforms/windows/README.md`; its validation
  state is separate from the Linux side and is not claimed here.

## Current docs

| Doc | Owns |
| --- | --- |
| `COVERAGE.md` | Validated versus pending installation coverage, per platform and operation. |
| `DESIGN.md` | Architecture, phase model, portability. |
| `DIRECTIONS.md` | The add-windows and add-linux directions and their maturity. |
| `GUI.md` | Graphical app workflow, state and privilege model, validation limits. |
| `OFFLINE-EXT4.md` | Offline ext4 shrink procedure and evidence boundary. |
| `PARITY-PLAN.md` | Coverage acceptance criteria (plan, see expiry line in the doc). |
| `RECOVERY.md` | Progress, interrupted phases and recovery procedure. |
| `SAFETY.md` | Destructive-operation policy. |
| `SECUREBOOT.md` | Signing the Linux boot chain and enrolling keys. |
| `VM-LAB.md` | Disposable VM lab setup and diagnostics. |
| `integrations.md` | Framework integrations and adapter validation. |
| `case-studies/README.md` | Index of real-hardware case studies. |
| `case-studies/TEMPLATE.md` | Case-study template (exempt from headers beyond its status line; copied, then dated). |
| `validation/` | Machine-readable validation records (JSON and screenshots), evidence, not guidance. |

## Root and platform docs

| Doc | Status |
| --- | --- |
| `../README.md` | Current. User overview and quickstart; coverage claims point at `COVERAGE.md`. |
| `../AGENTS.md` | Current. Agent instructions plus the docs write rules. |
| `../SKILL.md`, `../integrations/cli-anything/SKILL.md` | Current, agent-loaded skills, exempt from status headers. |
| `../llms.txt` | Current. One-file brief derived from README, AGENTS and SKILL; same-PR update rule. |
| `../CONTRIBUTING.md`, `../SECURITY.md`, `../THIRD_PARTY_NOTICES.md` | Current. |
| `../CHANGELOG.md`, `../platforms/windows/CHANGELOG.md` | Historical release records, append-only. |
| `../assets/README.md` | Current. Mascot asset note. |
| `../platforms/windows/README.md`, `CONTRIBUTING.md`, `SECURITY.md` | Current, Windows platform only. |

## Historical

| Path | Why |
| --- | --- |
| `archive/HANDOFF.md` | 2026-11-02 session handoff, updated 2026-11-09. Snapshot, not guidance. |
| `archive/SESSION-STATUS.md` | 2026-11-09 status snapshot, superseded by `COVERAGE.md`. |
| `case-studies/dell-g15-omarchy-limine-windows11.md` | Historical case study (2026-09-23), kept in place for provenance. |
| `HANDOFF.md`, `SESSION-STATUS.md` (this folder) | Archived pointer stubs only. |

## Rules

- Every doc carries a `Status:` line: `current`, `current (plan)` with an
  expiry line, or `historical <date>` / `archived`.
- Snapshots (handoff, session status, audit, dated plan) are born historical:
  date them, archive them when the session ends, never label them current.
- Superseded docs move to `docs/archive/` with a banner and a pointer stub at
  the old path; never delete the only copy.
- Live state comes from the tools, never from a doc.
- Full write rules for agents are in root `AGENTS.md` (Docs write rules).
