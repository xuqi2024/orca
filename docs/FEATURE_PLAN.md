# Feature Development Plan

Status: Proposed | Version: 0.1 | Upstream: [stablyai/orca](https://github.com/stablyai/orca)

## 1. Product vision

Extend Orca into a unified autonomous software engineering environment. Keep Orca's existing development experience and integrate persistent expert Bots, reusable templates, engineering resources, and controlled delivery workflows. The product name is intentionally undecided; use `orca` as the repository name for now.

The same Bot must support interactive standalone use and externally dispatched tasks from Multica. A task can progress from analysis and coding through build, deployment, verification, independent review, and pull request creation. Never auto-merge.

## 2. Architecture principles

- Bot is the domain expert; do not create a duplicate expert system.
- Template defines reusable initial capabilities; Bot instance owns its project-specific assets and experience.
- Agent runtime is replaceable; reuse Orca's sessions, workspaces, orchestration, editor, Git and MCP features where supported.
- Harness defines enforceable constraints, Workflow defines mandatory execution stages, MCP exposes tools, and Bench represents physical verification resources.
- One task execution path for local and Multica-originated tasks. Persist task identities, state and evidence independently of UI lifecycle.
- Docker server deployment is a first-class requirement, not a desktop GUI wrapped in a container.
- Keep upstream-compatible changes small; validate extension points against the actual source before implementing.
- No company-specific source, credentials, internal URLs, proprietary knowledge, or real bench identifiers in this public fork. Use synthetic examples only.

## 3. Feature backlog

| ID | Feature | Priority | Acceptance criteria |
|---|---|---|---|
| F01 | Docker deployment | P0 | Build a pinned image; compose starts a headless service; persistent configuration, Bots, assets and task state survive recreation; health check, non-root defaults, graceful shutdown. Confirm upstream server/client compatibility before adding a Web UI. |
| F02 | User settings | P0 | Configure execution host, paths, proxy, runtime, tools and credential references; validate and persist settings; expose diagnostics; keep secrets outside exported settings. |
| F03 | Multica integration | P0 | Detect/configure CLI, server, authentication, workspace, daemon lifecycle and runtime profile; validate protocol compatibility; map external task IDs to local tasks; report progress, errors and results without duplicate execution. |
| F04 | Built-in MCP catalog | P0 | Extend existing Orca MCP management with versioned catalog, install/configure/test controls and per-Bot authorization; register safe read-only defaults; write/flash/shell operations are opt-in and policy controlled. |
| F05 | Bot templates | P0 | Create Bot from a versioned template or blank template; preview identity, instructions, knowledge, skills, MCP dependencies and workflow; bind environment separately; save a Bot as a sanitized template; preview upgrades without overwriting local assets. |
| F06 | Bot engineering profile | P0 | Extend existing Bot with domain, parent/peer relationships, modules, permitted MCPs, harness, workflow, bench pool and Multica mapping; reuse existing Bot identity and lifecycle. |
| F07 | Bot asset manager | P0 | Persistent, runtime-independent assets; tree browse, edit, search, history, versioning, rollback and import/export; Git-backed structured files; separate large artifacts and credentials. |
| F08 | Asset resolver | P0 | Resolve versioned global/project/template/Bot/module assets, references and task context; track provenance and immutable task snapshots; prevent permission widening by inherited assets. |
| F09 | Bot collaboration | P1 | Delegate structured tasks to authorized Bots/Workers; propagate dependencies, status, artifacts, errors and cancellation; avoid duplicate scheduling and circular delegation. |
| F10 | Project manager | P0 | Configure projects, source roots, manifests and fixed revisions; validate repo multi-repository topology; support isolated task workspaces without copying the entire source tree unnecessarily. |
| F11 | Module manager | P0 | Configure source paths, owner Bot, dependencies, build method, artifact, deploy destination, process/log paths and verification; distinguish individually deployable modules from image-only modules; validate dependency cycles. |
| F12 | Harness manager | P0 | Resolve global/project/domain/Bot/module rules, pin versions and inject relevant context and registered engineering methods; reject conflicts and unauthorized overrides. |
| F13 | Policy guard | P0 | Enforce writable repository/path allowlists, tool permissions and controlled execution outside the LLM; isolate credentials; reject forbidden commands and direct side-effect bypasses; record audit decisions. |
| F14 | Bench manager | P0 | CRUD for bench profiles and drivers; SSH/ADB/Telnet/BMP/SCP connection settings; capability labels, health checks, exclusive leases, queue, cleanup and safe recovery; require explicit permission for flash. |
| F15 | Workflow designer | P1 | Visual system/domain/module workflows; Bot, Agent, MCP, script, build, deploy, test, condition, parallel, approval, review and delivery nodes; validate graphs; compile to executable definitions and reuse Orca orchestration. |
| F16 | Engineering task lifecycle | P1 | Local and Multica submission share execution; durable state, bounded retry, cancellation, resume, failure classification and reconciliation; avoid repeating non-idempotent deployment; support user feedback and approval. |
| F17 | Quality gates | P0 | Registered build, required verification and independent review must pass for the exact revision/artifact before PR; no auto-merge; missing configuration blocks delivery rather than silently skipping checks. |
| F18 | Execution trace and evidence | P1 | Link task, Bot, runtime, worktree, configuration version, build outputs, artifact hashes, bench lease, test results, review and PR; redact secrets; support logs and structured exports. |
| F19 | Bot learning | P2 | Generate candidate knowledge, skills, tests and troubleshooting cases from completed tasks; deduplicate, validate and review before promotion; never self-elevate permissions or modify mandatory policy without approval. |
| F20 | Template sharing | P2 | Publish/import sanitized, versioned template bundles; declare dependencies and compatibility; preview updates, verify provenance and prevent secret leakage. |

P0 = foundation or mandatory safety capability; P1 = full delivery experience; P2 = growth and reuse. Priorities do not imply all P0 features must land in one PR.

## 4. Proposed data and interface contracts

### Bot template and assets

A template has a stable ID, version, role, instructions, asset references, supported runtimes, required tools, workflow references and parameter schema. A Bot instance records its source template version, project bindings, local asset overlay and permission grants. Example portable layout (not an assertion about upstream paths):

```text
bot-assets/<bot-id>/
  bot.yaml
  instructions.md
  knowledge/
  memory/
  skills/
  rules/
  scripts/
  workflows/
  testcases/
  solutions/
```

Large logs/build artifacts live in artifact storage with references and hashes. Template updates must not overwrite instance memory or broaden permissions.

### Task contract

Stable internal task ID, optional external provider/ID, Bot ID, project/module references, objective, acceptance criteria, configuration snapshot, attempt ID, status, artifacts and event timestamps. External submissions must be idempotent. Task states include queued, running, waiting_resource, waiting_input, failed, canceled and completed; stage status is tracked separately.

### Engineering workflow

Resolve harness -> isolate workspace -> analyze/code -> build -> acquire bench (when required) -> deploy/run -> verify -> independent review -> quality gate -> create PR -> report result. Failed validation returns to a bounded repair loop. A new code revision invalidates previous build/test/review evidence as appropriate. The PR credential belongs to a controlled delivery service, not an unrestricted coding worker.

### MCP catalog

Candidate tools: repository, harness, build, bench, ADB, BMP, SCP, flash, logs, verification, Bot, assets, Multica and delivery. These are proposed catalog entries, not claims that all implementations exist. Reuse upstream implementations and existing approved tools first.

## 5. Development sequence and PR boundaries

| Milestone | Scope | Exit criteria |
|---|---|---|
| M0 | Fork, plan, upstream audit | Record baseline SHA, license, source extension points and existing feature gaps; run baseline build/tests where feasible. |
| M1 | F01 Docker | Reproducible headless container smoke test, persistent volumes, health check and documented client connection. |
| M2 | F02/F04 settings and MCP | Persist settings safely; catalog registration, permission checks, diagnostics; no regression to existing MCP behavior. |
| M3 | F05/F06/F07/F08 templates and assets | Create two independent Bots from one template; edit, export/import and restore assets; prove template update does not clobber instance data. |
| M4 | F03 Multica | Demonstrate one external task with idempotent dispatch and state/result round trip; standalone mode remains usable. |
| M5 | F10/F11/F12/F13/F14/F17 engineering foundation | Synthetic multi-repo project and mock bench; demonstrate correct rule resolution, exclusive lease, rejected unauthorized writes and blocked premature PR. |
| M6 | F09/F15/F16/F18 delivery | End-to-end synthetic task, failure repair, restart recovery, cancellation, review, evidence and PR; then approved hardware POC. |
| M7 | F19/F20 | Reviewed learning candidates and sanitized template sharing. |

Suggested first implementation PR: Docker/server feasibility and smoke test. If upstream already supports headless Docker, extend or document that implementation instead of duplicating it. Do not bundle unrelated rebranding into this PR.

## 6. Test and release policy

- One focused feature branch and PR per coherent change; no automatic merge.
- Add unit tests for schemas, asset resolution, policy decisions and task transitions; integration tests for persistence, restart, Multica protocol and mock hardware; end-to-end tests for standalone and managed paths.
- Test parallel tasks for workspace isolation, duplicate submissions, bench lease contention, cancellation and stale evidence.
- Run upstream regression tests and record baseline versus changed behavior; verify actual physical hardware only with explicit authorization.
- Default bind to localhost or authenticated endpoint; use scoped credentials, no privileged Docker or unrestricted Docker socket mount by default; redact sensitive logs.
- Version configuration schemas and define migrations/backup/rollback for persistent data. Preserve upstream license and notices.

## 7. Open decisions / audit questions

- Final product name and repository visibility strategy (a public upstream fork normally remains public).
- Actual Orca server/headless, Web client, Bot storage, orchestration, MCP and workspace extension points at the pinned revision.
- Whether Multica custom runtime can transport task lifecycle and cancellation directly or needs an adapter.
- Storage backend, multi-user authentication and worker isolation requirements for Docker deployments.
- Which existing engineering tools may be safely reused under their licenses and organization policy.

This is a proposed feature plan, not a claim that any feature has been implemented or tested. Update it after the source audit and keep feature status linked to actual commits and PRs.
