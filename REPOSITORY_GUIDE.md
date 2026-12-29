# S-DMZ Repository Guide

**Status:** Proposed repository navigation standard  
**Canonical source:** https://github.com/ashkanjafari-tehran/S-DMZ

## Purpose
This file is the task-oriented entry point for humans and AI agents. It explains where authoritative information lives and what to read for a given task. It is a map, not a duplicate of every specification.

## Mandatory bootstrap
1. Read `AGENTS.md` — binding engineering, security, approval, testing, and operational rules.
2. Read `PROJECT_CONTEXT.md` — authority and source-of-truth hierarchy.
3. Read `PROJECT_STATE.md` — current verified status and open questions.
4. Read `repository-map.yaml` — machine-readable repository map.
5. Read the relevant domain or module README.
6. Inspect only the source, contracts, tests, and history needed for the assigned task.

For a quick human orientation, start with the Persian [Employee Guide](docs/EMPLOYEE_GUIDE_FA.md).

## Source-of-truth hierarchy
1. Explicit Project Owner-approved decisions and artifacts in GitHub.
2. Approved requirements, architecture, interface, security, and operational specifications.
3. Current source code and executable configuration for what is actually implemented (not proof that it is approved).
4. `PROJECT_STATE.md` for concise status and navigation.
5. ChatGPT/Grok/project instructions as bootstrap pointers.
6. Chat history, copied prompts, agent memory, and informal messages are non-authoritative if they conflict with repository records.

A commit or merge does not by itself mean that a proposal is approved. A test pass does not mean that a design is approved.

## Where to look
| Need | Start here | Then inspect |
|---|---|---|
| Project scope and governance | `PROJECT_CHARTER.md`, `PROJECT_STATE.md` | `docs/requirements/` |
| Requirements and acceptance | `docs/requirements/README.md` | approved requirement records and traceability |
| System architecture | `docs/architecture/README.md` | context, components, deployment, data-flow records |
| Security and threat analysis | `docs/security/README.md` | `THREAT_MODEL.md`, approved controls |
| APIs and integrations | `docs/interfaces/README.md` | interface contracts and schemas |
| Installation and release | `docs/deployment/README.md` | environment-specific approved procedures |
| Operations and recovery | `docs/operations/README.md` | monitoring, backup, incident and recovery runbooks |
| Test planning and evidence | `docs/testing/README.md` | test plans, reports, evidence |
| Design decisions | `docs/decisions/README.md` | ADRs and their status |
| Phase and milestone status | `docs/roadmap/README.md` | approved roadmap records |
| Reviews and handovers | `docs/reports/README.md` | review and change reports |
| Document formats | `docs/templates/README.md` | templates |
| Engineering conventions | `docs/standards/README.md` | applicable standards |

## Current repository shape
The current baseline contains governance and documentation domains. It does **not** define application source modules, a technology stack, deployment infrastructure, or executable pipelines. Do not create fictional module entries or imply that planned areas already exist.

Use `repository-map.yaml` as a concise index. Update it when real folders or authoritative documents are added, moved, or retired.

## Documentation rules
- A README is required for a meaningful independently navigable domain or module, not mechanically for every directory.
- A module README should cover purpose, boundaries, owner, dependencies, interfaces, execution/data flow, configuration, security, tests, and links to detailed documents where applicable.
- Add separate architecture, execution-flow, data-flow, configuration, or security documents only when complexity warrants them.
- Keep source comments focused on intent, contracts, edge cases, and non-obvious decisions; do not narrate every line.
- Use Mermaid for maintainable diagrams when a diagram materially clarifies behavior.
- Mark documents Draft, Proposed, Approved, Superseded, or Rejected. Only the Project Owner can approve project decisions.
- Keep `PROJECT_STATE.md` concise and update the domain document that contains the detail.

## Agent task protocol
Before work, record: task owner, objective, approved scope, exclusions, inputs, outputs, file ownership, dependencies, risks, acceptance criteria, and required evidence. If scope or a material design decision is unclear, stop and ask the Project Owner.

During work:
- use a task branch and meaningful commits;
- do not silently expand scope;
- do not expose secrets or copy sensitive production data;
- distinguish confirmed facts, assumptions, proposals, and unresolved questions;
- run only authorized actions.

Handover must include branch/commit, changed paths, design/config/dependency impacts, exact test commands and environment, actual results/evidence, limitations, risks, and rollback. Independent review and explicit phase approval remain required.

## CI policy
Do not add technology-specific build/test pipelines until the stack and build model are approved. Any future workflow must be minimal, version-pinned, reviewed for supply-chain risk, and must avoid false-positive gates. Documentation checks may be introduced separately after their exact behavior is agreed.

## Change control
Use pull requests into `main`. Do not merge a PR, deploy, change production, alter networks, or perform destructive/irreversible operations without explicit Project Owner authorization.
