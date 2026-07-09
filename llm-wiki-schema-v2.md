# LLM Wiki Schema — Design Document (v2, OKF-Conformant)

A self-maintained, markdown-based knowledge base living inside a VS Code/Windsurf workspace, used by a coding agent as reverse-engineered architecture documentation for an enterprise system-of-systems (50–70 repos, 12–20 services, plus black-box external domains).

**v2 change:** the wiki is now a conformant **Open Knowledge Format (OKF) v0.1 bundle** (spec: `github.com/GoogleCloudPlatform/knowledge-catalog/okf/SPEC.md`). What v1 called an *entity* is an OKF *concept*; the wiki is an OKF *knowledge bundle*. All v1 domain semantics (checkpoints, provenance, relationship registry, HEAD) are retained as producer extensions, which OKF explicitly permits. A v1→v2 delta summary is in Appendix B.

Everything in a YAML/markdown code block below is copy-ready for the real wiki.

---

## 0. OKF Conformance Statement

OKF v0.1 hard requirements, and how this schema satisfies them:

| OKF requirement | This schema |
|---|---|
| Bundle = directory tree of markdown files | The wiki root is the bundle root; distributable as a subdirectory of the workspace repo |
| Every non-reserved `.md` file has parseable YAML frontmatter | All concept files carry frontmatter; imported documents are wrapped as `Reference` concepts (§3, `references/`) |
| Every frontmatter block has a non-empty `type` | `type` is required on every concept (HEAD enforces this plus stricter house rules) |
| Reserved filenames `index.md` / `log.md` follow spec §6/§7 structure | Index files are listing-only (no frontmatter, bullet+description format); root `index.md` carries only the permitted `okf_version` block; `log.md` is date-grouped, newest first |

Adopted OKF conventions beyond the hard requirements: path-based concept IDs, the standard frontmatter fields (`title`, `description`, `resource`, `tags`, `timestamp`), bundle-relative absolute links, per-directory `index.md` for progressive disclosure, `log.md` update history, `# Citations` sections, and a `references/` directory for imported material.

Producer extensions (legal per OKF §4.1 — consumers MUST tolerate unknown keys and types): `aliases`, `status`, `provenance`, all relationship fields, provenance comments in bodies, derived Backlinks sections, the Checkpoint concept type, and HEAD itself. A generic OKF consumer (e.g., the reference visualizer) sees a valid bundle with typed concepts and a link graph; our own agent additionally understands the extensions.

**Terminology mapping:** v1 *entity* = OKF *concept*; v1 *entity type* = OKF `type` value; v1 *wiki* = OKF *bundle*; a concept's identity is its **concept ID** = file path minus `.md`.

---

## 1. Design Principles

1. **Frontmatter is authoritative; body is narrative.** Structured facts and relationships live in YAML frontmatter. Body markdown carries prose, tables, and navigational links.
2. **One file per concept; one folder per concept type.** Service additionally owns a child folder so its Endpoints, Jobs, and Config colocate.
3. **Forward links stored once, on a defined owning side** (declared in HEAD). Reverse links appear only in derived `Backlinks` sections the agent regenerates.
4. **Uniform provenance at section granularity**, with a per-fact escape hatch. Frontmatter counts as one provenance section.
5. **Checkpoints tie wiki state to repo state.** Verified facts point at the checkpoint they were last verified against.
6. **The schema is data.** `HEAD.md` defines everything above and is agent-editable under amendment rules.
7. **Capabilities, not brands.** `wide-column`, `document`, `cache`, `event-hub-pubsub` — the schema survives product swaps.
8. **(New) Interop before cleverness.** Where a house convention and an OKF convention both work, the OKF convention wins, so the bundle stays consumable by generic OKF tooling.

---

## 2. Concept–Relationship Model

Seventeen domain concept types, plus system concept types Checkpoint, Reference, and HEAD (`Schema Handbook`).

```mermaid
erDiagram
    DOMAIN ||--o{ EXTERNAL_SYSTEM : contains
    REPO }o--o{ SERVICE : produces
    SERVICE ||--|{ ENDPOINT : exposes
    SERVICE }o--o{ CAPABILITY : delivers
    FLOW }o--o{ CAPABILITY : delivers
    FLOW }o--o{ USE_CASE : serves
    FLOW }o--o{ ENDPOINT : traverses_ordered
    TEAM }o--o{ REPO : owns
    TEAM }o--o{ SERVICE : owns
    SERVICE }o--o{ DATA_STORE : reads_writes
    SERVICE }o--o{ TOPIC : pub_sub
    SERVICE }o--o{ ENVIRONMENT : runs_in
    SERVICE }o--o{ EXTERNAL_SYSTEM : depends_on
    SERVICE ||--o{ CONFIG_FLAG : defines
    SERVICE ||--o{ JOB : schedules
    JOB }o--o{ DATA_STORE : touches
    JOB }o--o{ ENDPOINT : calls
    CONTRACT_REF }|--|| ENDPOINT : side_a
    CONTRACT_REF }|--|| ENDPOINT : side_b
```

The relationship registry (owning sides, cardinality, directionality) is unchanged from v1 — see HEAD §3 in §9 below; the normative table lives there. OKF note: OKF treats all cross-links as untyped directed edges whose meaning is carried by surrounding prose (spec §5.3). Our typed, directional relationship semantics live in frontmatter extension fields — richer than OKF requires, invisible-but-harmless to generic consumers, who still get the full link graph.

---

## 3. Bundle File/Folder Layout

```
wiki/                                # OKF bundle root
├── index.md                         # RESERVED: bundle entry point (okf_version here)
├── log.md                           # RESERVED: update history, newest first
├── HEAD.md                          # Schema Handbook concept (singleton)
├── checkpoints/
│   ├── index.md
│   └── cp-2026-07-04-baseline.md
├── domains/
│   ├── index.md
│   ├── our-domain.md
│   └── billing-enterprise.md        # external domain, sparse
├── external-systems/
│   └── ext-fraud-check.md
├── teams/
│   └── payments-team.md
├── repos/
│   ├── index.md
│   └── payment-svc.md               # thin files; 50–70 of these
├── services/
│   ├── index.md
│   ├── payment-service.md           # the Service concept
│   └── payment-service/             # the Service's child concepts
│       ├── endpoints/
│       │   ├── index.md
│       │   └── create-payment.md
│       ├── jobs/
│       │   └── nightly-settlement.md
│       └── config/
│           └── flag-instant-refunds.md
├── capabilities/
│   └── payment-processing.md
├── flows/
│   └── card-payment-flow.md
├── use-cases/
│   └── checkout.md
├── data-stores/
│   └── payments-db.md
├── topics/
│   └── payment-events.md
├── environments/
│   └── prod.md
├── contracts/
│   └── ctr-payment-fraud.md
├── glossary/
│   └── sor.md
└── references/                      # imported material as Reference concepts
    ├── index.md
    └── 2026-06-payments-runbook.md
```

Changes from v1 and why:

- **`INDEX.md` → `index.md`** (reserved name, listing-only format per OKF §6). Every concept-type directory MAY carry one; the agent regenerates them like backlinks.
- **Service hub `_index.md` → sibling file.** `services/payment-service.md` is the Service concept; `services/payment-service/` holds its children. This exists because OKF reserves `index.md` (a directory's index cannot be a concept), and it yields the clean concept ID `services/payment-service` instead of `services/payment-service/_index`.
- **`_imports/` → `references/`.** OKF §8 names this pattern. Each imported document is wrapped as a first-class concept (`type: Reference`, frontmatter on top, original content in the body or linked as a sibling asset) — required, because *every* non-reserved `.md` in the bundle must have frontmatter with a `type`.
- **`log.md` added** (see §7a).
- Filenames remain kebab-case; filename = last segment of the concept ID.

---

## 4. Concept IDs and Linking Conventions

**Concept ID = file path minus `.md`** (OKF §2). Examples: `services/payment-service`, `services/payment-service/endpoints/create-payment`, `data-stores/payments-db`, `checkpoints/cp-2026-07-04-baseline`. This replaces v1's wiki-unique bare slugs and its `kind:` prefix syntax — the path already encodes the type, so `endpoint:` / `service:` / `external:` prefixes are gone.

The v1 brief reserved the ID scheme for separate brainstorming; OKF settles it. Only the *slug vocabulary* (how to name a given service) remains open.

**Reference syntax:**

- **Frontmatter references** are bundle-relative concept IDs with a leading `/`: `reads: [/data-stores/orders-db]`. Authoritative relationship data.
- **Body links** are bundle-relative absolute markdown links, the OKF-recommended form (§5.1), stable under file moves within a subdirectory: `[Payment Service](/services/payment-service.md)`. (v1 used relative links; changed.)
- **Broken links are legal** (OKF §5.3): a link to a not-yet-written concept is a deliberate stub signal, not an error. This replaces any temptation to pre-create empty files.

**Backlinks (derived)** — unchanged mechanism, updated link form:

```markdown
# Backlinks (derived)
<!-- derived: regenerated by agent; do not treat as source of truth -->
* [payment-service](/services/payment-service.md) - writes this store
* [reporting-service](/services/reporting-service.md) - reads this store
```

---

## 5. Common Frontmatter Core

OKF requires only `type`. HEAD (house policy) additionally requires `title`, `description`, `status`, and `provenance` on every domain concept. The OKF standard fields are adopted with their spec meanings:

```yaml
---
type: Service                    # REQUIRED (OKF). Title Case, from HEAD registry.
title: Payment Service           # OKF standard: display name (was v1 `name`)
description: Authorizes and settles customer payments; system of record for payment state.
                                 # OKF standard: one-line summary; feeds index.md entries
resource: https://dashboards.example.com/payment-service
                                 # OKF standard: canonical URI of the underlying asset,
                                 # when one exists (see per-type guidance in §6)
tags: [payments]                 # OKF standard: cross-cutting categorization (optional)
timestamp: 2026-07-04T15:30:00Z  # OKF standard: last meaningful change (ISO 8601)
aliases: [payments, "the pay svc"]   # extension; alias-bearing types only
status: partial                  # extension: stub | partial | verified | deprecated
provenance:                      # extension; covers the frontmatter as one section
  source: code                   # code | conversation | document
  ref: "repo:payment-svc@main"
  confidence: high               # high | medium | low
  verified: cp-2026-07-04-baseline
---
```

Notes:

- **`id:` field dropped.** Identity is the path (OKF); a redundant frontmatter id would drift when files move.
- **`type` values are Title Case descriptive strings** (OKF idiom, e.g. `BigQuery Table`): `Repository`, `Service`, `Endpoint`, `Capability`, `Flow`, `Use Case`, `Team`, `External System`, `Data Store`, `Event Topic`, `Environment`, `Domain`, `Contract Reference`, `Configuration`, `Scheduled Job`, `Glossary Term`, `Reference`, `Checkpoint`, `Schema Handbook`.
- **`timestamp`** is bumped on any meaningful edit (v1's `created` is retired; git history covers creation dates).
- Alias-bearing types unchanged: Service, Capability, Domain, Glossary Term, Use Case, Team. Lookup path: title → alias scan.
- **Informal prose header convention** unchanged, but body headings are now H1 (OKF body idiom):

```markdown
# Overview (informal)
<!-- prov: source=conversation, ref="2026-06-12 arch sync w/ J. Rivera", confidence=medium, verified=cp-2026-07-04-baseline -->
Free text: known facts, constraints, key human contacts, hunches.
Structured fields override this section when both exist.
```

---

## 6. Frontmatter Schemas per Concept Type

Core fields (§5) implied throughout; type-specific fields shown. All references are bundle-relative concept IDs.

**Per-type `resource` guidance** (the URI of the *underlying asset*, absent for abstract concepts): Repository → repo URL; Service → monitoring dashboard URL; Endpoint → API-docs deep link; Data Store / Event Topic → admin-console URL if one exists; Environment, Capability, Flow, Use Case, Domain, Glossary Term, Team → usually absent.

### 6.1 Repository — `repos/<slug>.md`

```yaml
type: Repository
resource: https://github.example.com/org/payment-svc
default_branch: main
tech_stack: [java-17, spring-boot-3]
external_dependencies:           # listed properties, NOT concepts
  - name: fraud-check-client-sdk
    kind: library
  - name: pdf-render-api
    kind: remote-api
produces_services: [/services/payment-service]
```

### 6.2 Service — `services/<slug>.md` (children under `services/<slug>/`)

```yaml
type: Service
role: java-backend               # node-frontend | node-backend | java-backend |
                                 # api-gateway | worker | other
repos: [/repos/payment-svc]
capabilities: [/capabilities/payment-processing]
teams:
  - team: /teams/payments-team
    role: primary                # primary | secondary | sme
environments: [/environments/prod, /environments/staging]
reads: [/data-stores/orders-db]
writes: [/data-stores/payments-db, /data-stores/session-cache]
publishes: [/topics/payment-events]
subscribes: [/topics/order-events]
depends_on_external: [/external-systems/ext-fraud-check]
monitor_url: https://dashboards.example.com/payment-service   # also mirrored as resource
api_docs_url: https://payment-service.example.com/swagger
```

Endpoints remain implicit by folder (`services/<slug>/endpoints/`); that folder's `index.md` is the endpoint listing.

### 6.3 Endpoint — `services/<slug>/endpoints/<slug>.md`

```yaml
type: Endpoint
service: /services/payment-service    # redundant with path; kept for grep-ability
kind: http                            # http | grpc | graphql | websocket | other
method: POST
path: /api/v1/payments
auth: bearer-jwt
resource: https://payment-service.example.com/swagger#/payments/post
contracts: [/contracts/ctr-payment-fraud]
```

### 6.4 Capability — `capabilities/<slug>.md`

```yaml
type: Capability
# delivered-by relationships are DERIVED (Backlinks); Service/Flow own the forward link
```

### 6.5 Flow — `flows/<slug>.md`

```yaml
type: Flow
capabilities: [/capabilities/payment-processing]
serves_use_cases: [/use-cases/checkout]
steps:                               # ordered; the sequence-diagram trace
  - seq: 1
    via: /services/web-frontend/endpoints/submit-order
    note: user submits order
  - seq: 2
    via: /services/order-service     # service-level when endpoint unknown
    note: validation; exact endpoint not yet identified
  - seq: 3
    via: /services/payment-service/endpoints/create-payment
  - seq: 4
    via: /topics/payment-events
    note: settlement is async from here
```

Mixed-precision `via:` targets are disambiguated by path shape — no type prefixes needed.

### 6.6 Use Case — `use-cases/<slug>.md`

```yaml
type: Use Case
actors: [end-customer, csr]
# realized-by flows are DERIVED; Flow owns the forward link
```

### 6.7 Team — `teams/<slug>.md`

```yaml
type: Team
contact: "#payments-eng (chat), payments-eng@example.com"
members:
  - name: J. Rivera
    role: lead
  - name: K. Osei
    role: sme
    notes: event streaming expert
# ownership is DERIVED; stored on owned entities
```

### 6.8 External System — `external-systems/<slug>.md`

```yaml
type: External System
domain: null                         # nullable until confidently placed; else /domains/<slug>
known_interfaces:
  - name: Fraud Check API
    kind: rest
    notes: synchronous, called during payment authorization
contracts: [/contracts/ctr-payment-fraud]
```

Body opens with the informal prose header (§5).

### 6.9 Data Store — `data-stores/<slug>.md`

```yaml
type: Data Store
store_kind: document                 # relational | document | wide-column | cache |
                                     # blob | search-index | other
holds: "payment records, refund state"
retention_notes: "unknown"
```

### 6.10 Event Topic — `topics/<slug>.md`

```yaml
type: Event Topic
transport: event-hub-pubsub          # capability role, not brand
message_kinds: ["PaymentAuthorized", "PaymentSettled"]
ordering: per-partition-key
```

### 6.11 Environment — `environments/<slug>.md`

```yaml
type: Environment
tier: production                     # production | staging | dev | other
discovered_from:                     # REQUIRED — no config evidence, no concept
  - "repo:payment-svc:/deploy/prod.values.yaml"
  - "repo:order-svc:/.github/workflows/deploy.yml"
```

### 6.12 Domain — `domains/<slug>.md`

```yaml
type: Domain
scope: internal                      # internal (exactly one instance) | external
key_contacts:
  - name: M. Tran
    context: enterprise architect, billing side
```

Unchanged semantics: no nesting, no Capability relationship, informal prose header required, in-boundary membership implicit.

### 6.13 Contract Reference — `contracts/<slug>.md`

```yaml
type: Contract Reference
side_a: /services/payment-service/endpoints/create-payment
side_b: /external-systems/ext-fraud-check#fraud-check-api   # concept, or concept#interface
expectation: >
  Request must carry order-id and amount fields the fraud API validates;
  payload shapes NOT stored here — only that alignment is required and
  where each side is defined.
alignment_status: assumed            # assumed | verified | drifted
```

### 6.14 Configuration — `services/<slug>/config/<slug>.md`

```yaml
type: Configuration
kind: feature-flag                   # feature-flag | config-value
services: [/services/payment-service, /services/refund-service]
scope:
  - environment: /environments/prod
    value_note: "disabled"
  - environment: /environments/staging
    value_note: "enabled"
defined_in: "repo:payment-svc:/src/main/resources/flags.yaml"
```

### 6.15 Scheduled Job — `services/<slug>/jobs/<slug>.md`

```yaml
type: Scheduled Job
service: /services/payment-service
schedule: "0 2 * * *"                # cron or prose ("nightly, exact trigger unknown")
trigger_kind: cron                   # cron | queue-drain | manual | unknown
touches:
  reads: [/data-stores/payments-db]
  writes: [/data-stores/settlement-db]
  calls: [/services/ledger-service/endpoints/post-entries]
```

### 6.16 Glossary Term — `glossary/<slug>.md`

```yaml
type: Glossary Term
term: SOR
aliases: [system of record]
see_also: [/data-stores/payments-db]
```

### 6.17 Reference (new) — `references/<slug>.md`

Wraps imported material as a first-class concept so the bundle stays conformant (every `.md` needs frontmatter) and so provenance/citations have an in-bundle target.

```yaml
type: Reference
title: Payments Runbook (imported)
description: Ops runbook for the payments pipeline, imported from the team wiki.
resource: https://wiki.example.internal/payments/runbook   # original location
imported: 2026-06-20
format_note: converted from PDF; original stored outside the bundle
```

Body = the imported content (converted to markdown), or a pointer when conversion isn't practical.

### 6.18 HEAD — see §9.

---

## 7. Reserved Files: `index.md` and `log.md`

### 7a. Index files (progressive-disclosure listings)

Per OKF §6: no frontmatter (one exception below), body = sections of bullet entries `* [Title](url) - description`, where descriptions come from each concept's `description` frontmatter. The agent regenerates index files the same way it regenerates backlinks — they are derived views, never source of truth.

**Bundle root `index.md`** — the entry point (v1's provisional `INDEX.md`, now spec-shaped). The only index permitted frontmatter, carrying exactly the version declaration:

```markdown
---
okf_version: "0.1"
---

# System Wiki

* [HEAD](HEAD.md) - schema handbook: concept types, relationships, checkpoint & provenance rules
* [Our Domain](domains/our-domain.md) - top-level orientation for the in-boundary system

# Browse

* [Services](services/) - the 12–20 deployable services (start here for "how does X work")
* [Capabilities](capabilities/) - business/technical capabilities and what delivers them
* [Flows](flows/) - end-to-end traces across services
* [Use Cases](use-cases/) - user-level scenarios
* [Repos](repos/) - source repositories
* [Data Stores](data-stores/) - persisted state
* [Topics](topics/) - event streams
* [External Systems](external-systems/) - black-box integrations
* [Domains](domains/) - our domain and external domains
* [Teams](teams/) - owners and SMEs
* [Environments](environments/) - deployment targets
* [Contracts](contracts/) - interface alignment references
* [Glossary](glossary/) - domain jargon
* [References](references/) - imported documents
* [Checkpoints](checkpoints/) - wiki-to-repo state snapshots
```

**Per-directory `index.md`** — e.g. `services/index.md`:

```markdown
# Services

* [Payment Service](payment-service.md) - authorizes and settles customer payments
* [Order Service](order-service.md) - order intake and validation
```

### 7b. Log file (update history)

`log.md` at bundle root, OKF §7 format — date-grouped, newest first, appended by the agent at each curation pass; checkpoint creation always gets an entry:

```markdown
# Wiki Update Log

## 2026-07-04
* **Checkpoint**: Created [cp-2026-07-04-baseline](/checkpoints/cp-2026-07-04-baseline.md); regenerated all index and backlink sections.
* **Creation**: Documented [payment-service](/services/payment-service.md) and its 6 endpoints from code inspection.
* **Update**: Placed [ext-fraud-check](/external-systems/ext-fraud-check.md) in the billing enterprise domain per conversation with M. Tran.
```

The log complements (does not replace) git history: git answers "what changed in this file"; `log.md` answers "what did the librarian do, in domain terms" — cheap for an agent to scan for recency without walking git.

---

## 8. Checkpoint Mechanism

Unchanged in substance; checkpoints are now first-class concepts (`type: Checkpoint`).

`checkpoints/cp-2026-07-04-baseline.md`:

```yaml
---
type: Checkpoint
title: Baseline 2026-07-04
description: First full discovery pass; all services stubbed, payment path flows documented.
timestamp: 2026-07-04T15:30:00Z
previous: null                   # concept ID of prior checkpoint; forms a chain
wiki_ref: "a9f3c21"              # git SHA of the wiki's own repo, if versioned
repos:
  - repo: /repos/payment-svc
    branch: main
    sha: 4be91d02
  - repo: /repos/order-svc
    branch: main
    sha: 77aa10ef
  # ... one entry per tracked repo (50–70)
---
```

Procedure (normative copy in HEAD): (1) record default-branch SHA for every tracked repo into a new Checkpoint concept, chained via `previous:`; (2) regenerate derived index.md and Backlinks sections; (3) bump `verified:` on any section re-verified in the pass; (4) append a `log.md` entry.

Staleness remains **computed, not stored**: a section is a staleness candidate when its `verified:` predates the current checkpoint and its backing repo's SHA moved between the two checkpoints (`git log <old>..<new>`).

---

## 9. Provenance Mechanism (+ Citations)

Granularity decision unchanged from v1: **section-level with a per-fact escape hatch**; frontmatter counts as one provenance section (its `provenance:` block, §5).

Body sections are H1 (OKF body idiom); each carries a provenance comment immediately below the heading — invisible rendered, greppable, visible in diffs:

```markdown
# Runtime & Dependencies
<!-- prov: source=code, ref="repo:payment-svc@4be91d0:/pom.xml", confidence=high, verified=cp-2026-07-04-baseline -->
```

Per-fact override:

```markdown
The settlement job also backfills the reporting cache.
<!-- prov-fact: source=conversation, ref="2026-06-12 sync w/ K. Osei", confidence=low, verified=cp-2026-07-04-baseline -->
```

Vocabulary unchanged: `source: code | conversation | document`; `confidence: high | medium | low`; `verified: <checkpoint slug>` (resolves under `/checkpoints/`). Conflict rule unchanged: code > document > conversation at equal confidence; conflicts recorded in the informal prose section, never silently overwritten.

**New — Citations (OKF §8):** when a concept carries `source: document` or external-URL provenance, the human-facing sources are mirrored under a `# Citations` heading at the bottom of the body, numbered:

```markdown
# Citations

[1] [Payments Runbook (imported)](/references/2026-06-payments-runbook.md)
[2] [Vendor fraud API overview](https://fraudvendor.example.com/docs/api)
```

Division of labor: `prov:` comments are the machine-oriented, per-section record our agent maintains and queries; `# Citations` is the OKF-conventional, human/consumer-facing summary of external backing. The agent derives Citations from document/external provenance refs — one mechanism, two views.

---

## 10. HEAD — the Schema Handbook

Singleton concept, `type: Schema Handbook`, unchanged in role: the agent-librarian's handbook and sole schema authority. v2 structure:

```markdown
---
type: Schema Handbook
title: HEAD — Wiki Schema & Librarian's Handbook
description: Defines all concept types, relationships, and the checkpoint, provenance, and OKF-conformance rules for this bundle.
timestamp: 2026-07-09T00:00:00Z
schema_version: 2.0.0
okf_version: "0.1"
status: verified
provenance:
  source: document
  ref: "/references/llm-wiki-schema-v2"
  confidence: high
  verified: cp-2026-07-04-baseline
---

# 1. OKF Conformance Rules
(Normative version of design-doc §0: reserved filenames, frontmatter-required
 rule, type-required rule, index/log formats, okf_version declaration.
 The agent MUST keep the bundle conformant through every edit.)

# 2. Conventions
(Concept-ID = path; bundle-relative links; frontmatter-authoritative rule;
 backlink/index derivation; informal prose header pattern; broken-links-as-stubs.)

# 3. Concept Type Registry
# 4. Relationship Registry
# 5. Controlled Vocabularies
# 6. Checkpoint Procedure
# 7. Provenance & Citation Rules
# 8. Amendment Rules
# 9. Schema Changelog
```

**Concept Type Registry** — one entry per type; two shown, all follow the pattern (populate from §6). Note the split between OKF's floor (`type` only) and house-required fields:

```yaml
concept_types:
  Service:
    folder: "services/<slug>.md"
    children_folder: "services/<slug>/"
    has_aliases: true
    required: [type, title, description, status, provenance]   # house rule; OKF requires only `type`
    optional: [aliases, resource, tags, timestamp, role, repos, capabilities,
               teams, environments, reads, writes, publishes, subscribes,
               depends_on_external, monitor_url, api_docs_url]
    owns_children: [Endpoint, Scheduled Job, Configuration]
  Endpoint:
    folder: "services/<service-slug>/endpoints/<slug>.md"
    has_aliases: false
    required: [type, title, description, status, service, kind, provenance]
    optional: [method, path, auth, resource, contracts]
    owns_children: []
```

**Relationship Registry** — unchanged content, path-form references:

```yaml
relationships:
  reads:
    from: Service
    to: Data Store
    cardinality: many-to-many
    directional: true
    stored_on: Service
    reverse_rendered_as: backlink
  # ... one entry per relationship in §2 (v1 table carries over intact)
```

**Controlled Vocabularies** — as v1, plus type-value list:

```yaml
vocabularies:
  concept_type: [Repository, Service, Endpoint, Capability, Flow, Use Case, Team,
                 External System, Data Store, Event Topic, Environment, Domain,
                 Contract Reference, Configuration, Scheduled Job, Glossary Term,
                 Reference, Checkpoint, Schema Handbook]
  status: [stub, partial, verified, deprecated]
  provenance_source: [code, conversation, document]
  confidence: [high, medium, low]
  store_kind: [relational, document, wide-column, cache, blob, search-index, other]
  service_role: [node-frontend, node-backend, java-backend, api-gateway, worker, other]
  endpoint_kind: [http, grpc, graphql, websocket, other]
  team_role: [primary, secondary, sme]
  alignment_status: [assumed, verified, drifted]
```

**Amendment Rules** — v1 rules plus one:

```yaml
amendment_rules:
  - The agent MAY add optional fields, vocabulary values, or new concept types
    when discovery reveals structures the schema cannot express.
  - Every HEAD change MUST bump schema_version (semver) and append a Schema
    Changelog entry (date, version, change, motivation).
  - Breaking changes MUST migrate all affected concept files in the same edit.
  - HEAD edits surface as normal diffs for user review.
  - No amendment may break OKF conformance (§1 of this handbook). Adopting a
    newer OKF version is itself a schema amendment (minor bump).
```

**Schema Changelog:**

```yaml
changelog:
  - version: 2.0.0
    date: 2026-07-09
    change: >
      OKF v0.1 conformance: path-based concept IDs (id field dropped), name→title,
      added description/resource/tags/timestamp, Title Case type values,
      reserved index.md/log.md adopted, service hub moved from _index.md to
      sibling file, _imports/ replaced by references/ with Reference concept
      type, bundle-relative links, Citations convention, okf_version declared.
    motivation: Interoperability with generic OKF producers/consumers.
  - version: 1.0.0
    date: 2026-07-04
    change: Initial schema (17 entity types, checkpoint + provenance mechanisms)
    motivation: Founding design document
```

---

## 11. Progressive Disclosure — Linking Strategy Rationale

The three-tier cone survives intact and gets sharper, because OKF's `index.md` convention *is* a progressive-disclosure mechanism:

**Tier 1 — bundle root `index.md`.** No longer provisional: OKF §6 dictates its shape (listing + one-line descriptions). Always cheap to load; also what generic OKF consumers open first.

**Tier 2 — hub concepts + per-directory indexes.** Domain, Capability, Use Case, and Service concepts, plus each directory's `index.md`. The `description` field earning its keep: every index entry carries it, so an agent scanning `services/index.md` gets a one-liner per service without opening any concept.

**Tier 3 — leaf concepts.** Endpoints, jobs, configs, contracts, glossary terms, references.

Supporting decisions, carried over with OKF reinforcement:

- **Frontmatter-first reading** — unchanged, still the biggest context-saver; OKF's standard fields make the first ~30 lines even more predictable.
- **Folder-per-service colocation** — unchanged; the sibling-file pattern (`payment-service.md` + `payment-service/`) preserves it while keeping concept IDs clean.
- **Single-sided forward links + derived backlinks/indexes** — index.md joins backlinks in the "derived views" bucket: regenerable, allowed to lag, never truth.
- **Grep-friendliness** — bundle-relative paths are *more* greppable than v1's bare slugs (a ripgrep for `/services/payment-service` finds every reference, frontmatter and body alike, with no false positives from prose mentioning "payment service").
- **Small leaf files** — unchanged.

---

## Appendix A — Ambiguities Resolved & Open Items

Carried over from v1 (unchanged reasoning): config colocated with defining service; ownership stored on owned concept; global Environments gated by `discovered_from`; implicit internal-domain membership; mixed-precision flow steps; checkpoint chain with computed staleness; section-level provenance; code > document > conversation conflict rule.

Resolved *by adopting OKF* (previously open or house-invented):

1. **Entry point structure** — was deferred; OKF §6 settles it (root `index.md`, listing format, `okf_version` frontmatter).
2. **ID scheme** — was provisional; OKF §2 settles it (path-based concept IDs). Only slug wording remains open.
3. **Link form** — bundle-relative absolute links per OKF §5.1 (v1 used relative).
4. **Imported documents** — `references/` with `Reference` concepts per OKF §8 (v1's `_imports/` of raw files was, in OKF terms, nonconformant).

Still open:

- Slug naming vocabulary (what to call each service/capability) — genuinely a discovery-time decision.
- Whether to emit per-directory `log.md` files or keep a single root log — start with root-only; HEAD amendment if scoped logs prove useful.
- OKF is v0.1 draft; track spec evolution, adopt via HEAD amendment.

## Appendix B — v1 → v2 Delta Summary

| # | Change | Driver |
|---|---|---|
| 1 | Wiki framed as an OKF **bundle**; entities renamed **concepts**; conformance statement added (§0) | OKF adoption |
| 2 | `INDEX.md` → reserved `index.md`, listing-only format, `okf_version: "0.1"` declared; per-directory indexes added as derived views | Hard conformance (§6, §9, §11 of spec) |
| 3 | `_imports/` raw files → `references/` directory of `Reference` concepts (new type #18) | Hard conformance (every `.md` needs frontmatter + type) |
| 4 | Concept identity = file path (`services/payment-service`); frontmatter `id:` dropped; typed reference prefixes (`endpoint:`, `service:`) dropped | OKF §2; path encodes type |
| 5 | Service hub `services/<slug>/_index.md` → sibling `services/<slug>.md` + child folder | Clean concept IDs; `index.md` now reserved |
| 6 | `name` → `title`; added `description` (required by house rules), `resource`, `tags`, `timestamp`; `created` retired | OKF standard fields §4.1 |
| 7 | `type` values → Title Case descriptive strings (`Service`, `Data Store`, `Scheduled Job`, …) | OKF idiom |
| 8 | Frontmatter refs and body links → bundle-relative absolute form (`/data-stores/orders-db`) | OKF §5.1 recommended form |
| 9 | Body section headings H2 → H1; provenance comments unchanged otherwise | OKF body convention |
| 10 | `# Citations` sections added, derived from document/external provenance refs | OKF §8 |
| 11 | Root `log.md` adopted; checkpoint passes and curation batches logged | OKF §7 |
| 12 | Checkpoints formalized as `Checkpoint` concepts; HEAD as `Schema Handbook`; HEAD gains OKF-conformance section, `okf_version`, no-conformance-breaking amendment rule; schema_version → 2.0.0 | Consistency under conformance rule 1 |
| 13 | Broken links reframed as legal stub signals | OKF §5.3 |

Unchanged: the 17-type domain model and all relationships; owning-side link storage + derived backlinks; checkpoint chain and computed staleness; section-level provenance with per-fact override; conflict rule; capability-role (brand-free) vocabulary; the three-tier progressive-disclosure model.
