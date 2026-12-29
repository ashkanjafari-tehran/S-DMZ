# S-DMZ — Agent Bootstrap Context

> Canonical repository: https://github.com/ashkanjafari-tehran/S-DMZ  
> Default branch: `main`  
> Current baseline branch: `foundation/repository-baseline`

## Read-first protocol
1. Read this file.
2. Read `AGENTS.md` for mandatory working rules.
3. Read `PROJECT_STATE.md` for the current verified project state and open decisions.
4. Read `docs/PROJECT_INDEX.md` to navigate authoritative documentation.
5. Before changing an existing area, inspect the relevant source files and history. Do not assume this bootstrap snapshot replaces detailed specifications.

## Project identity
S-DMZ is an independent, greenfield engineering project. Design from first principles. Do not import assumptions, code, infrastructure, configuration, or architecture from unrelated projects unless the Project Owner explicitly authorizes it.

## Authority and approval
The Project Owner makes final decisions. Architecture and scope require approval before implementation. Implementation, test evidence, independent review, correction, and explicit phase approval are separate steps. Passing tests is not supervisor approval.

## Agent responsibilities
- ChatGPT: system architecture, technical supervision, independent review, acceptance assessment, and precise task definition.
- Grok / ZCode / other implementation agents: implement only an explicitly approved scope and submit evidence.
- All agents: follow `AGENTS.md`; identify assumptions and unknowns; never claim access, execution, testing, or approval without evidence.

## Source-of-truth hierarchy
1. Approved decisions and current artifacts in this repository.
2. Current approved requirements and architecture documents.
3. `PROJECT_STATE.md` as a concise navigation/status snapshot (not a substitute for detailed documents).
4. Chat/project instructions as short bootstrap pointers only.
5. Conversation history and agent recollection are not authoritative when they conflict with repository records.

## Important status
The repository baseline is being established. System purpose details, requirements, architecture, infrastructure, technology choices, deployment topology, and operational environment remain open until documented and approved. Do not invent them.

## Safe working rule
Prefer a task branch and pull request. Never push unreviewed implementation directly to `main`. Do not perform destructive, production, deployment, network, or irreversible actions without explicit authorization.
