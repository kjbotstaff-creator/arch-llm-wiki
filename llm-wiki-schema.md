# LLM Wiki Schema — Design Document

A self-maintained, markdown-based knowledge base living inside a VS Code/Windsurf workspace, used by a coding agent as reverse-engineered architecture documentation for an enterprise system-of-systems (50–70 repos, 12–20 services, plus black-box external domains).

Everything in a YAML code block below is copy-ready for the real wiki. Prose carries rationale.

---

## 1. Design Principles

1. **Frontmatter is authoritative; body is narrative.** Structured facts and relationships live in YAML frontmatter (machine-parseable, cheap for the agent to read). Body markdown carries prose, tables, and navigational links.
2. **One file per entity, one folder per entity type** — with the single exception of Service, which owns a folder so its Endpoints, Jobs, and Config colocate (progressive disclosure: everything about a service is under one path).
3. **Forward links are stored once, on a defined "owning" side** (declared in HEAD per relationship). Reverse links appear only in derived `Backlinks` sections that the agent regenerates — never hand-maintained truth, so they can go stale without corrupting the model.
4. **Uniform provenance at section granularity**, with a per-fact escape hatch. Frontmatter counts as one provenance section.
5. **Checkpoints tie wiki state to repo state.** Every verified fact points at the checkpoint it was last verified against.
6. **The schema is data.** `HEAD.md` defines all of the above and is itself editable by the agent under amendment rules.
7. **Capabilities, not brands.** Data stores are `wide-column`, `document`, `cache`, etc.; messaging is `event-hub-pubsub`; the schema survives product swaps.

---

## 2. Entity–Relationship Model

Seventeen entity types plus one system record type (Checkpoint). HEAD governs all types and is omitted from the diagram as a peer.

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

### Relationship registry (authoritative table)

| Relationship | From → To | Cardinality | Directional | Stored on (owning side) |
|---|---|---|---|---|
| contains | Domain → External System | 1:N (nullable until placed) | — | External System (`domain:` field) |
| produces | Repo → Service | M:N (monorepos, multi-repo services) | — | Repo (`produces_services:`) |
| exposes | Service → Endpoint | strict 1:N | — | Implicit by folder location |
| delivers | Service/Flow → Capability | M:N | — | Service / Flow (`capabilities:`) |
| traverses | Flow → Endpoint/Service (ordered) | ordered list | yes (sequence) | Flow (`steps:`) |
| serves | Flow → Use Case | M:N | — | Flow (`serves_use_cases:`) |
| owns | Team → Repo/Service | M:N, primary/secondary | — | Owned entity (`teams:` with role) |
| reads / writes | Service ↔ Data Store | M:N | yes | Service (`reads:` / `writes:`) |
| publishes / subscribes | Service ↔ Topic | M:N | yes | Service (`publishes:` / `subscribes:`) |
| runs_in | Service ↔ Environment | M:N | — | Service (`environments:`) |
| depends_on | Service → External System | M:N | yes | Service (`depends_on_external:`) |
| belongs_to | Config/Flag → Service(s) | N:M, env-scoped | — | Config file (`services:` + `scope:`) |
| belongs_to | Job → Service | N:1 | — | Implicit by folder + `service:` |
| touches / calls | Job → Data Store / Endpoint | M:N | yes | Job (`touches:`) |
| aligns | Contract Ref ↔ two Endpoints (or External interface) | the entity *is* the link | — | Contract file (`side_a:` / `side_b:`) |

Ownership stored on the owned entity (Service/Repo) rather than the Team file, because ownership evidence is usually discovered *in* the repo (CODEOWNERS, deploy configs) — the agent updates it where it finds it.

---

## 3. File/Folder Layout

```
wiki/
├── HEAD.md                      # schema-of-the-schema (singleton)
├── INDEX.md                     # entry point — PROVISIONAL, see §10
├── checkpoints/
│   └── cp-2026-07-04-baseline.md
├── domains/
│   ├── our-domain.md
│   └── billing-enterprise.md    # external domain, sparse
├── external-systems/
│   └── ext-fraud-check.md
├── teams/
│   └── payments-team.md
├── repos/
│   └── payment-svc.md           # thin files; 50–70 of these
├── services/                    # 12–20 service folders
│   └── payment-service/
│       ├── _index.md            # the Service entity itself
│       ├── endpoints/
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
└── _imports/                    # raw imported documents (provenance targets)
    └── 2026-06-payments-runbook.pdf.md
```

Conventions:

- `_index.md` names the Service entity inside its own folder (sorts first; unambiguous when globbing `services/*/_index.md` for "all services").
- Config/flags are filed under the service **whose code defines/reads them**; the frontmatter `services:` list captures multi-service flags. One canonical location beats two.
- `_imports/` holds imported source material (converted to markdown where possible) so `source: document` provenance refs point at something in-workspace.
- Filenames are the entity `id` plus `.md`.

---

## 4. IDs and Linking Conventions

**ID scheme — PROVISIONAL** (the brief reserves this for separate brainstorming; the following is a working default so examples are concrete):

- IDs are kebab-case slugs, unique wiki-wide, equal to the filename: `payment-service`, `payments-db`, `ext-fraud-check` (external systems prefixed `ext-`), `cp-<date>-<label>` (checkpoints), `ctr-<label>` (contracts).
- Endpoints and jobs are scoped by service; their global reference form is `payment-service/create-payment`.

**Reference syntax:**

- **Frontmatter references** use bare IDs (or scoped IDs for endpoints/jobs). These are the authoritative relationship data.
- **Body links** are relative markdown links for IDE navigation: `[Payment Service](../../services/payment-service/_index.md)`. Navigational only — if frontmatter and body links disagree, frontmatter wins.
- **Typed references in mixed-target lists** (e.g., Flow steps, Job `calls:`) use a `kind:` prefix: `endpoint:payment-service/create-payment`, `service:order-service`, `external:ext-fraud-check`.

**Backlinks (derived):** entities that are common link *targets* (Data Store, Topic, Capability, External System, Environment, Team) carry a body section:

```markdown
## Backlinks (derived)
<!-- derived: regenerated by agent; do not treat as source of truth -->
- Written by: [payment-service](../services/payment-service/_index.md)
- Read by: [reporting-service](../services/reporting-service/_index.md)
```

The agent regenerates these opportunistically and at checkpoint time by grepping frontmatter across the wiki. Rationale: pure forward-link storage keeps writes single-sided (no dual-maintenance bugs), while derived backlinks preserve "start anywhere" traversal for progressive disclosure.

---

## 5. Common Frontmatter Core

Every entity file starts with this core; type-specific fields follow.

```yaml
---
id: payment-service            # unique, = filename
type: service                  # one of the HEAD-registered types
name: Payment Service
aliases: [payments, "the pay svc"]   # only on alias-bearing types
status: partial                # stub | partial | verified | deprecated
created: 2026-07-04
provenance:                    # covers the frontmatter as one section
  source: code                 # code | conversation | document
  ref: "repo:payment-svc@main"
  confidence: high             # high | medium | low
  verified: cp-2026-07-04-baseline
---
```

`status` meanings: `stub` = named + placed only; `partial` = some sections filled; `verified` = all sections verified at the referenced checkpoint; `deprecated` = kept for history.

Alias-bearing types (per brief): Service, Capability, Domain, Glossary Term, Use Case, Team. Aliases are a simple array — the agent's lookup path for colloquial references in transcripts/emails is: exact id → name → alias scan.

**Informal prose header convention:** any entity with incomplete/qualitative knowledge may open its body with:

```markdown
## Overview (informal)
<!-- prov: source=conversation, ref="2026-06-12 arch sync w/ J. Rivera", confidence=medium, verified=cp-2026-07-04-baseline -->
Free text: known facts, constraints, key human contacts, hunches. May contradict
nothing; structured fields override this section when both exist.
```

Required on Domain; recommended on External System and Glossary Term; permitted anywhere.

---

## 6. Frontmatter Schemas per Entity Type

Core fields (§5) are implied throughout; only type-specific fields shown.

### 6.1 Repo — `repos/<id>.md`

```yaml
type: repo
url: https://github.example.com/org/payment-svc
default_branch: main
tech_stack: [java-17, spring-boot-3]
external_dependencies:         # listed properties, NOT entities
  - name: fraud-check-client-sdk
    kind: library
  - name: pdf-render-api
    kind: remote-api
produces_services: [payment-service]
```

### 6.2 Service — `services/<id>/_index.md`

```yaml
type: service
role: java-backend             # capability role: node-frontend | node-backend |
                               # java-backend | api-gateway | worker | other
repos: [payment-svc]
capabilities: [payment-processing]
teams:
  - team: payments-team
    role: primary              # primary | secondary | sme
environments: [prod, staging]
reads: [orders-db]
writes: [payments-db, session-cache]
publishes: [payment-events]
subscribes: [order-events]
depends_on_external: [ext-fraud-check]
monitor_url: https://dashboards.example.com/payment-service
api_docs_url: https://payment-service.example.com/swagger
```

Endpoints are not listed in frontmatter — they are implicit by folder (`./endpoints/`), and the body carries a generated endpoint index table for human/agent scanning.

### 6.3 Endpoint — `services/<svc>/endpoints/<id>.md`

```yaml
type: endpoint
service: payment-service       # redundant with path; kept for grep-ability
kind: http                     # http | grpc | graphql | websocket | other
method: POST
path: /api/v1/payments
auth: bearer-jwt
contracts: [ctr-payment-fraud]
```

### 6.4 Capability — `capabilities/<id>.md`

```yaml
type: capability
delivered_by_services: []      # DERIVED via backlinks; leave empty
delivered_by_flows: []         # (Service/Flow own the forward link)
```

### 6.5 Flow — `flows/<id>.md`

```yaml
type: flow
capabilities: [payment-processing]
serves_use_cases: [checkout]
steps:                         # ordered; the sequence-diagram trace
  - seq: 1
    via: endpoint:web-frontend/submit-order
    note: user submits order
  - seq: 2
    via: service:order-service        # service-level when endpoint unknown
    note: validation; exact endpoint not yet identified
  - seq: 3
    via: endpoint:payment-service/create-payment
  - seq: 4
    via: topic:payment-events
    note: settlement is async from here
```

Flows are purely cross-cutting — no containment; `via:` may reference endpoints, services, topics, or externals, at whatever precision is currently known.

### 6.6 Use Case — `use-cases/<id>.md`

```yaml
type: use-case
realized_by_flows: []          # DERIVED; Flow owns the forward link
actors: [end-customer, csr]
```

### 6.7 Team/Owner — `teams/<id>.md`

```yaml
type: team
contact: "#payments-eng (chat), payments-eng@example.com"
members:
  - name: J. Rivera
    role: lead
  - name: K. Osei
    role: sme
    notes: event streaming expert
owns: []                       # DERIVED; ownership stored on owned entities
```

### 6.8 External System — `external-systems/<id>.md`

```yaml
type: external-system
domain: null                   # nullable until confidently placed
known_interfaces:
  - name: Fraud Check API
    kind: rest
    notes: synchronous, called during payment authorization
contracts: [ctr-payment-fraud]
```

Body should open with the informal prose header (§5).

### 6.9 Data Store — `data-stores/<id>.md`

```yaml
type: data-store
store_kind: document           # relational | document | wide-column | cache |
                               # blob | search-index | other
holds: "payment records, refund state"
retention_notes: "unknown"
```

Readers/writers appear only in the derived Backlinks section.

### 6.10 Event/Topic/Channel — `topics/<id>.md`

```yaml
type: topic
transport: event-hub-pubsub    # capability role, not brand
message_kinds: ["PaymentAuthorized", "PaymentSettled"]
ordering: per-partition-key
```

### 6.11 Environment — `environments/<id>.md`

```yaml
type: environment
tier: production               # production | staging | dev | other
discovered_from:               # REQUIRED — no config evidence, no entity
  - "repo:payment-svc:/deploy/prod.values.yaml"
  - "repo:order-svc:/.github/workflows/deploy.yml"
```

Environments are global entities (prod, staging shared across services); Services link to them. Created **only** when deployment config is discoverable in repo contents — `discovered_from` is the enforcement mechanism.

### 6.12 Domain — `domains/<id>.md`

```yaml
type: domain
scope: internal                # internal (exactly one instance) | external
key_contacts:
  - name: M. Tran
    context: enterprise architect, billing side
```

Domains do not nest and do not relate to Capability (capabilities are ours). External domains stay sparse; the required informal prose header carries most of their content early on. In-boundary membership of Repos/Services is implicit (everything not marked external is ours), so no per-service `domain:` field is needed.

### 6.13 Interface/Contract Reference — `contracts/<id>.md`

```yaml
type: contract
side_a: endpoint:payment-service/create-payment
side_b: external:ext-fraud-check#fraud-check-api   # entity, or entity#interface
expectation: >
  Request must carry order-id and amount fields the fraud API validates;
  payload shapes NOT stored here — this entity only records that alignment
  is required and where each side is defined.
alignment_status: assumed      # assumed | verified | drifted
```

The entity *is* the relationship — no generic "relates-to" link type exists in the schema.

### 6.14 Configuration/Feature Flag — `services/<svc>/config/<id>.md`

```yaml
type: config
kind: feature-flag             # feature-flag | config-value
services: [payment-service, refund-service]
scope:                         # optional per-environment scoping
  - environment: prod
    value_note: "disabled"
  - environment: staging
    value_note: "enabled"
defined_in: "repo:payment-svc:/src/main/resources/flags.yaml"
```

### 6.15 Schedule/Job — `services/<svc>/jobs/<id>.md`

```yaml
type: job
service: payment-service
schedule: "0 2 * * *"          # cron or prose ("nightly, exact trigger unknown")
trigger_kind: cron             # cron | queue-drain | manual | unknown
touches:
  reads: [payments-db]
  writes: [settlement-db]
  calls: [endpoint:ledger-service/post-entries]
```

Distinct from Endpoint because nothing calls it directly.

### 6.16 Glossary Term — `glossary/<id>.md`

```yaml
type: glossary-term
term: SOR
aliases: [system of record]
see_also: [payments-db]
```

Definition lives in the body (informal prose header pattern applies).

### 6.17 HEAD — see §9.

---

## 7. Checkpoint Mechanism

A checkpoint is a named, timestamped snapshot binding wiki state to repo state — the system-of-systems analog of a commit.

`checkpoints/cp-2026-07-04-baseline.md`:

```yaml
---
type: checkpoint
id: cp-2026-07-04-baseline
timestamp: 2026-07-04T15:30:00Z
previous: null                 # forms a chain; null = first checkpoint
wiki_ref: "a9f3c21"            # git SHA of the wiki's own repo/workspace, if versioned
repos:
  - repo: payment-svc
    branch: main
    sha: 4be91d02
  - repo: order-svc
    branch: main
    sha: 77aa10ef
  # ... one entry per tracked repo (50–70)
summary: >
  Baseline after first discovery pass: all services stubbed, payment path
  flows documented, external billing domain identified but sparse.
---
```

**Procedure (defined in HEAD, executed by the agent):**

1. Record `git rev-parse origin/main` (or the default branch) for every tracked repo into a new checkpoint file; set `previous:` to the prior checkpoint.
2. Regenerate all derived Backlinks sections.
3. Optionally sweep entities: any section re-verified during this pass gets its `verified:` bumped to the new checkpoint id.

**Answering the two key questions:**

- *"What did we know as of X?"* — the wiki's own git history at `wiki_ref`, plus per-section `verified:` markers.
- *"What changed since X?"* — for each repo, `git log <old-sha>..<new-sha>` between two checkpoints' recorded SHAs identifies code drift; any entity section whose `verified:` predates the current checkpoint **and** whose backing repo(s) moved is a staleness candidate. Staleness is thus computed, not stored.

---

## 8. Provenance Mechanism

**Granularity decision: section-level, with a per-fact escape hatch.** Per-field tracking was rejected as primary mechanism — it roughly doubles frontmatter size, makes diffs noisy for human review, and most facts within a section share a source anyway (a "Runtime & Dependencies" section is typically all code-derived; an "Overview (informal)" section all conversation-derived). Per-file is too coarse because single entities routinely mix code-derived structure with conversation-derived context. Section-level grouping is the middle ground the brief anticipated, and it is confirmed here as the design.

**Mechanism:**

1. **Frontmatter = one provenance section**, covered by the `provenance:` block in the core schema (§5).
2. **Every body H2 section** carries a provenance comment immediately below the heading — invisible in rendered view, trivially greppable, visible in diffs:

```markdown
## Runtime & Dependencies
<!-- prov: source=code, ref="repo:payment-svc@4be91d0:/pom.xml", confidence=high, verified=cp-2026-07-04-baseline -->
```

3. **Per-fact override** for a single fact within a section that has a different source:

```markdown
The settlement job also backfills the reporting cache.
<!-- prov-fact: source=conversation, ref="2026-06-12 sync w/ K. Osei", confidence=low, verified=cp-2026-07-04-baseline -->
```

**Vocabulary:**

```yaml
source: code | conversation | document
# ref format by source:
#   code:         "repo:<repo-id>@<sha-or-branch>:/path"
#   conversation: "<date> <short description / person>"
#   document:     "_imports/<file>" or external doc title
confidence: high | medium | low
verified: <checkpoint-id>
```

Default trust ordering when facts conflict: `code` > `document` > `conversation` at equal confidence; higher confidence wins across sources; the agent records the conflict in the entity's informal prose section rather than silently overwriting.

---

## 9. HEAD — the Schema-of-the-Schema

`HEAD.md` is the agent-librarian's handbook: a singleton, self-describing, and the sole authority on what entities/relationships exist and how the mechanisms work. Structure:

```markdown
---
type: head
id: HEAD
schema_version: 1.0.0
status: verified
provenance:
  source: document
  ref: "llm-wiki-schema.md (initial design)"
  confidence: high
  verified: cp-2026-07-04-baseline
---

# HEAD — Wiki Schema & Librarian's Handbook

## 1. Conventions
(ID scheme, file naming, folder layout, frontmatter-authoritative rule,
 reference syntax, backlink-derivation rule, informal prose header pattern
 — the normative statements of §3–§5 of the design doc.)

## 2. Entity Type Registry
## 3. Relationship Registry
## 4. Controlled Vocabularies
## 5. Checkpoint Procedure        (normative version of §7)
## 6. Provenance Rules            (normative version of §8)
## 7. Amendment Rules
## 8. Schema Changelog
```

**Entity Type Registry** — one YAML block, one entry per type. Two entries shown; all seventeen follow the identical pattern (populate from §6):

```yaml
entity_types:
  service:
    folder: "services/<id>/_index.md"
    has_aliases: true
    required: [id, type, name, status, provenance]
    optional: [role, repos, capabilities, teams, environments,
               reads, writes, publishes, subscribes,
               depends_on_external, monitor_url, api_docs_url]
    owns_folder_children: [endpoint, job, config]
  endpoint:
    folder: "services/<service>/endpoints/<id>.md"
    has_aliases: false
    required: [id, type, name, status, service, kind, provenance]
    optional: [method, path, auth, contracts]
    owns_folder_children: []
```

**Relationship Registry** — the table from §2, as YAML:

```yaml
relationships:
  reads:
    from: service
    to: data-store
    cardinality: many-to-many
    directional: true
    stored_on: service
    reverse_rendered_as: backlink   # derived section on data-store
  # ... one entry per relationship in §2
```

**Controlled Vocabularies:**

```yaml
vocabularies:
  status: [stub, partial, verified, deprecated]
  provenance_source: [code, conversation, document]
  confidence: [high, medium, low]
  store_kind: [relational, document, wide-column, cache, blob, search-index, other]
  service_role: [node-frontend, node-backend, java-backend, api-gateway, worker, other]
  endpoint_kind: [http, grpc, graphql, websocket, other]
  team_role: [primary, secondary, sme]
  alignment_status: [assumed, verified, drifted]
```

**Amendment Rules** (schema evolution):

```yaml
amendment_rules:
  - The agent MAY add optional fields, vocabulary values, or new entity types
    when discovery reveals structures the schema cannot express.
  - Every HEAD change MUST bump schema_version (semver: new type/relationship
    = minor; field addition/vocab value = patch; breaking rename = major) and
    append a Schema Changelog entry (date, version, change, motivation).
  - Breaking changes MUST include, in the same edit, migration of all
    affected entity files — the wiki is never left half-migrated.
  - HEAD edits surface as normal diffs for user review, like all wiki edits.
```

**Schema Changelog:**

```yaml
changelog:
  - version: 1.0.0
    date: 2026-07-04
    change: Initial schema (17 entity types, checkpoint + provenance mechanisms)
    motivation: Founding design document
```

---

## 10. Progressive Disclosure — Linking Strategy Rationale

The traversal model is a three-tier cone: an agent answering a question loads only the spine of files on its path, never the whole wiki.

**Tier 1 — entry point (`INDEX.md`, PROVISIONAL).** The brief reserves entry-point design for separate brainstorming; as a placeholder, `INDEX.md` should contain only: a one-paragraph system description, a link to `HEAD.md`, the current checkpoint, and links into `domains/our-domain.md`, the capability list, and the service registry (a generated table of `services/*/_index.md` with one-line summaries). Small enough to always load.

**Tier 2 — hub entities.** Domain, Capability, Use Case, and Service `_index.md` files. These answer "where does X live?" and fan out via links. A question like "how do refunds work?" resolves: INDEX → capability `payment-processing` → backlinks to services/flows → the one relevant Flow.

**Tier 3 — leaf entities.** Endpoints, jobs, configs, contracts, glossary terms. Loaded only when the question needs that depth.

Supporting decisions and why:

- **Frontmatter-first reading.** Because relationships are in frontmatter, the agent can answer many structural questions by reading only the first ~30 lines of a file (or grepping frontmatter keys across a folder) without loading bodies. This is the single biggest context-saver.
- **Folder-per-service colocation.** "Everything about payment-service" is one subtree — a glob, not a link-chase. Conversely, cross-cutting entities (flows, capabilities, contracts) sit outside service folders precisely because they must not imply containment.
- **Single-sided forward links + derived backlinks** keep writes cheap and consistent while preserving bidirectional traversal. A stale backlink degrades navigation, never truth.
- **Grep-friendliness over cleverness.** Bare-ID references, predictable filenames, and `prov:` comments are all designed for the IDE's native file search — the only retrieval layer available. Every convention was checked against "can a ripgrep one-liner find this?"
- **Small leaf files.** Endpoints/jobs/configs as separate files (rather than sections in the service file) keep the service `_index.md` loadable as a Tier-2 hub even for services with 40 endpoints; the hub carries only an index table.

---

## 11. Ambiguities Resolved & Open Items

Judgment calls where the brief left room, and how they were resolved:

1. **Endpoints as files vs. sections** — separate files under the service folder, with an index table in `_index.md`. Keeps hubs small (progressive disclosure) at the cost of more files; acceptable because endpoint files are tiny.
2. **Config/flag location** — colocated under the service whose code defines the flag; `services:` frontmatter list covers multi-service flags. One canonical home avoids the agent guessing between two.
3. **Ownership stored on owned entity, not Team** — ownership evidence lives in repos (CODEOWNERS, pipelines); store the fact where it's discovered. Team files show ownership via derived backlinks.
4. **Environments are global entities** — prod/staging are shared deployment targets, not per-service; `discovered_from` enforces the brief's "no config evidence → no entity" rule.
5. **Domain membership is implicit for in-boundary entities** — only External Systems carry a `domain:` field. Avoids adding a redundant field to every Repo/Service in the single-internal-domain model.
6. **Flow steps allow mixed precision** (`service:` when the endpoint is unknown) — reverse-engineering is incremental; the schema shouldn't block recording partial traces.
7. **Checkpoints as a chain** (`previous:` pointer) — makes "since checkpoint X" a walk, and staleness a computation (repo SHA drift × section `verified:` age) rather than stored state that itself goes stale.
8. **Provenance granularity** — section-level with per-fact override, per §8; the middle ground the brief floated, adopted.
9. **Conflict rule added** (code > document > conversation at equal confidence) — the brief didn't specify; some deterministic rule is needed for an autonomous curator, and recording conflicts in prose keeps the human in the loop via diffs.

Explicitly deferred, per the brief:

- **Entry point structure** — §10 Tier 1 is a placeholder pending the separate brainstorm.
- **Entity naming/ID scheme** — the kebab-slug + scoped-endpoint convention in §4 is provisional; swapping it touches only §4 and filenames, not the model.
