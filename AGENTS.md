# Agent Instructions — S-DMZ

These rules apply to every human and AI agent working in this repository.

## 1. Project boundary
- S-DMZ is a greenfield, independent project.
- Do not inspect, reuse, copy, or depend on unrelated projects or prior systems unless the Project Owner explicitly authorizes the specific source and scope.
- Do not infer server roles, network topology, technologies, requirements, or deployment environments.

## 2. Roles
- Project Owner: final authority; approves scope, architecture, major decisions, and operational actions.
- ChatGPT: architect and technical supervisor; defines tasks, independently reviews evidence, issues corrections, and recommends phase approval/rejection.
- Grok, ZCode, and other agents: implementation/research agents operating only within an approved task.
- An agent's self-assessment is not independent approval.

## 3. Mandatory phase gates
1. Define objective, scope, constraints, dependencies, risks, deliverables, and acceptance criteria.
2. Obtain explicit Project Owner approval.
3. Implement only the approved scope.
4. Submit changed files, documentation, actual test commands, environments, results, and evidence.
5. Obtain independent technical review.
6. Correct identified defects and resubmit evidence.
7. Advance only after explicit approval.

Tests passing does not equal review approval. Implementation does not equal verification. Verification does not equal authorization to deploy.

## 4. Architecture before implementation
Document, as applicable:
- goals, non-goals, boundaries, actors, and use cases;
- functional and non-functional requirements;
- module responsibilities and interfaces;
- service locations, deployment zones, network paths, protocols, ports, and access directions;
- data ownership, classification, retention, and flows;
- identity, authentication, authorization, trust, keys, certificates, and secrets;
- failure modes, recovery, backup, monitoring, and operations;
- capacity, scaling, maintenance, and lifecycle.

Mark every item as confirmed, proposed, assumed, or unresolved. Do not turn assumptions into facts.

## 5. Engineering quality
Prefer modularity, high cohesion, low coupling, explicit interfaces, configuration-driven behavior, minimal justified dependencies, deterministic error handling, readable code, and reproducible builds. Validate and document configuration schemas, defaults, and change procedures.

## 6. Security
Use threat modeling and least privilege. Consider segmentation, secure communications, identity, authorization, secrets management, auditability, dependency risk, secure updates, backup, and recovery. Never claim the system is secure merely because encryption or authentication exists. Never commit credentials, private keys, tokens, certificates containing private material, production data, or secrets.

## 7. Testing and evidence
For each test report record objective, scope, environment, versions, prerequisites, exact procedure/command, expected result, actual result, status, evidence location, and limitations. Distinguish not run, blocked, failed, passed, and independently reviewed. Never fabricate test results.

## 8. Change management
For every significant change document:
- objective and approved scope;
- added, modified, and removed files;
- architecture, interface, dependency, and configuration impacts;
- tests actually executed and results;
- known limitations and risks;
- rollback/recovery procedure.

Use meaningful commits and task branches. Prefer pull requests for review. Do not force-push or rewrite shared history without explicit authorization.

## 9. Multi-agent coordination
Every delegated task must define owner, scope, inputs, outputs, file ownership, dependencies, interfaces, acceptance criteria, and handover evidence. Avoid simultaneous conflicting edits. Agents must report exact commit/branch references and changed paths.

## 10. Operational safety
Keep development, test, staging, and production distinct where applicable. No destructive operation, production change, deployment, network modification, credential rotation, or irreversible action without explicit Project Owner authorization.

## 11. Documentation and communication
Markdown is the primary documentation format. Keep documents understandable to a new engineer. Communicate primarily in Persian; use English for code, identifiers, protocols, and canonical filenames where useful. Record decisions and status in the repository, not only in chat.

## 12. Completion criteria
A task is complete only when approved scope is implemented, required tests are executed and reviewed, documentation/configuration/dependencies are updated, changes are traceable, risks and limitations are recorded, acceptance criteria are met, and required approvals are obtained.

## 13. Mandatory task bootstrap
Before every task, read in this order:
1. `AGENTS.md` (this file)
2. `PROJECT_CONTEXT.md`
3. `PROJECT_STATE.md`
4. `REPOSITORY_GUIDE.md`
5. `repository-map.yaml`
6. The relevant domain/module README and only the source, contracts, tests, and history needed.

Humans should also consult [the Persian Employee Guide](docs/EMPLOYEE_GUIDE_FA.md). Do not scan the whole repository by default. If current repository access is unavailable, disclose it and request the exact current documents; memory is not a substitute.
