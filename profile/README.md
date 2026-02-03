# Ackraum

**Ackraum** is a cloud-based workspace that unifies **documents, databases, and project workflows** into a deeply **customizable, automation-first platform**.

Think of it as a next-generation workspace where:
- content is block-based and composable
- data is structured but flexible
- automations are first-class (not an afterthought)
- integrations and modules are part of the core design

Ackraum is built with **scalability, extensibility, and reliability** as first principles.

---

## What we are building

Ackraum combines:

- **Block-based documents**  
  Rich text, embeds, databases, and custom blocks

- **Structured databases**  
  Schemas, relations, views (table, kanban, calendar, etc.)

- **Real-time collaboration**  
  Conflict-free editing with presence and awareness

- **Strong automations**  
  Event-driven workflows with conditions, branching, retries, timers, and auditability

- **Modules & integrations**  
  Installable apps, custom views, automation actions, and third-party embeds

All of this runs on a **cloud-native, open-source–first stack**, designed to scale from early MVP to enterprise workloads.

---

## Repository overview
 
| Repository | Purpose |
|---|---|
| **ackraum-platform** | Core application runtime: web app, API, collaboration server, workers |
| **ackraum-infra** | Infrastructure-as-code, Kubernetes, GitOps, operational runbooks |
| **ackraum-sdk** | Public SDK and contracts for modules, integrations, and automations |
| **ackraum-modules** | Official modules, examples, and extension templates |
| **ackraum-docs** | Product, developer, and operations documentation |

> The platform is the runtime.  
> The SDK is the contract.  
> Modules are the ecosystem.

---

## Architecture principles

Ackraum is designed around a few non-negotiable principles:

- **Event-driven by default**  
  Core actions emit events used by automations, indexing, and integrations.

- **Permission-aware everywhere**  
  Every read, write, automation, and module action is evaluated against workspace ACLs.

- **Isolation by design**  
  Third-party modules run sandboxed and interact only through scoped APIs.

- **Durability over cleverness**  
  Automations and background work are built for retries, recovery, and observability.

- **Replaceable infrastructure**  
  Cloud-provider-neutral, self-hostable, and portable by design.

---

## Automation-first philosophy

Automations are not “scripts glued on top” — they are part of the core model.

Ackraum supports:
- triggers from content, databases, time, and external systems
- conditional logic and branching
- long-running workflows with wait/resume semantics
- reliable retries and idempotency
- full audit logs per execution

This makes Ackraum suitable for:
- knowledge management
- operations tracking
- internal tooling
- lightweight CRM / PM systems
- workflow-heavy teams

---

## Extensibility & modules

Ackraum is built to be extended safely:

- sandboxed module runtime (iframe-based)
- typed SDK with stable contracts
- manifest-driven capabilities and permissions
- custom blocks, views, commands, and automation nodes

The goal is an ecosystem where:
- core stays stable
- extensions evolve independently
- users can deeply customize without compromising security

---

## Status

Ackraum is under **active development**.

Some repositories may be private while core systems are stabilized.  
The SDK, modules, and documentation are intended to be progressively opened as the ecosystem matures.

---

## Contributing

Contribution guidelines are repository-specific.  
See each repo’s `README.md` and `CONTRIBUTING.md` for details.

High-level expectations:
- clean, reviewable PRs
- strong respect for permissions and security boundaries
- tests for core logic
- documentation for user-facing changes

---

## Security

Security is taken seriously.

- Modules are treated as untrusted code.
- Secrets are never stored in Git.
- Automations and integrations are permission-scoped and auditable.

Security issues should be reported privately.  
See `SECURITY.md` in the relevant repository.

---

## Vision

Ackraum’s long-term goal is to become a **general-purpose workspace platform**:
- flexible enough for individuals
- powerful enough for teams
- robust enough for enterprises
- extensible enough to grow beyond its creators

---

**Ackraum — structured knowledge, programmable workflows, without rigidity.**
