# AI Disclosures

STRATA is human-directed software built with AI-assisted development tools. The human maintainer
owns the product decisions, memory-model semantics, architecture, security boundaries, and final
release judgment. AI assistance is used to reduce the time spent on routine execution, not to
replace human responsibility for the parts of the system that require information-architecture
reasoning, API design, or risk judgment.

This document describes responsibility and decision ownership. It is not a line-by-line authorship
ledger: AI tools may generate, transform, or suggest code inside a human-owned area, but the human
maintainer defines the behavior, reviews the result, and remains accountable for accepting it.

A note on terminology: STRATA is tooling **for** AI-assisted workflows — it stores and serves
project memory to agents and humans. That is distinct from how the software itself was built, which
is what this document covers.

## Human responsibility

The human maintainer is responsible for the following parts of the project.

### Product direction and domain interpretation

- Choosing which team-memory problems STRATA should solve and deliberately keeping it small: not a
  task manager, chat archive, terminal recorder, or secret store.
- Defining what counts as durable context (handoffs, blueprints, reports, decisions) and the
  uniform `.md/` workspace layout.
- Deciding the capture → queue → sync → search lifecycle and its failure behavior.

### Complex functional areas

The human maintainer owns the design, invariants, acceptance criteria, and final review for the
functional core, including:

- `api/app/main.py` and the service layer: memory events, search, sync/batch semantics, and the
  team provisioning contract (`POST /v1/provision/team`, idempotent on slug).
- `api/app/core/auth.py` and `api/app/services/key_service.py`: hashed per-user API keys, bearer
  validation, and organization/actor provisioning.
- `cli/cxl_strata/local_store.py` and the local SQLite workspace index: queue durability, indexing
  rules, and what the localhost app may serve.
- `cli/cxl_strata/bridge.py` and the MCP server: the retrieval contracts native clients and agents
  depend on, including the rule that clients never open the SQLite index directly.
- Installer and `strata init` behavior: idempotency and the promise never to overwrite existing
  files.

AI tools may assist with implementation inside these files, but they do not independently define
the rules above. The human maintainer decides the intended behavior, resolves ambiguity, evaluates
tradeoffs, and accepts or rejects the implementation.

### Privacy, security, and architecture

- Establishing the trust model: per-user hashed API keys, secrets in `~/.strata/secrets.json` or
  environment variables, and a local-first bridge that works without the central API.
- Defining what is synchronized to the central PostgreSQL store versus what stays on the
  workstation.
- Making architecture and distribution decisions across the API, CLI, MCP server, and installers.

### User experience, quality bar, and release approval

- Defining CLI commands, output formats, the localhost app, and Cursor rule/skill scaffolding.
- Reviewing all code changes. Code review is performed by the human maintainer for every change,
  whether the change was written by a human or with AI assistance.
- Reviewing builds and tests, deciding when the system is ready, and approving releases.

## AI-assisted execution

AI assistance is used primarily for repeatable, mechanical, or high-volume work performed within
human-defined constraints.

### Routine implementation

- Scaffolding routes, CLI subcommands, schemas, and repetitive data-access code from an established
  pattern.
- Applying mechanical refactors, import updates, naming changes, and syntax formatting across
  files.
- Implementing routine plumbing (installers, migrations, packaging scripts) after inputs, outputs,
  and failure rules are defined.

### Testing and QA support

- Expanding test matrices, fixtures, and regression cases from human-defined invariants.
- Running automated tests and builds, collecting failures, and narrowing likely causes.
- Checking repeated edge cases such as empty queues, stale indexes, and malformed sync payloads.

Passing automation is evidence, not final authority. The human maintainer decides whether the test
models the intended behavior and whether the behavior is correct for the product.

### Documentation and maintenance

- Drafting and restructuring documentation from confirmed project behavior.
- Producing checklists, release notes, and other repetitive maintenance material.

## Execution layers

Work follows a human-controlled sequence:

1. **Human intent:** the maintainer defines the problem, constraints, and expected outcome.
2. **Human functional design:** memory semantics, API contracts, security boundaries, and
   acceptance criteria are established before routine implementation is delegated.
3. **AI-assisted execution:** AI tools may scaffold, implement repetitive code, perform mechanical
   changes, draft tests, or propose a solution inside those boundaries.
4. **Automated verification:** tests, builds, and focused diagnostics exercise the implementation.
5. **Human review:** the maintainer reviews every change for behavior, security, contract
   correctness, and usability.
6. **Human release decision:** only the maintainer accepts the change and decides whether it ships.

When a task moves from routine execution into memory semantics, authentication, privacy, or
architecture, responsibility returns to the human decision layer. AI output is treated as a
proposal until it has been reviewed and accepted.

## Runtime boundary

STRATA stores and retrieves text written by humans and by AI agents, and it serves that text to AI
clients (Cursor, Claude, Codex, MCP consumers) on request. STRATA itself does not call an AI model:
search, sync, indexing, and provisioning are deterministic application code. No stored memory is
sent to an AI service by STRATA in order for STRATA to operate — AI clients decide what they fetch
through the documented CLI, bridge, and MCP interfaces.

---

*Owner: Craft & Logic. Last reviewed: 2026-12-10.*
