LLM Wiki Schema Design Prompt
Design a schema for an "LLM wiki" — a self-maintained, markdown-based knowledge base living inside a VS Code/Windsurf workspace, used by a coding agent (GitHub Copilot or Windsurf Cascade) as reverse-engineered architecture documentation for a large enterprise system-of-systems.
Context
The workspace contains local clones of 50–70 repositories comprising roughly 12–20 services. Representative capabilities present in this system include: Node.js-based frontend/backend services, Java Spring Boot services, an Express-based API layer, event streaming/messaging (event hub-style pub/sub), and polyglot storage/caching (wide-column store, document store, in-memory cache). Describe entities in terms of these capabilities/roles, not branded products, so the schema stays valid if underlying products change.
This system ("our domain") integrates with other enterprise domains/applications outside its boundary. Those are modeled as black-box entities, documented in less depth, filled in over time from conversation or imported documents.
The wiki is stored as cross-linked markdown files, with YAML frontmatter for structured metadata, alongside the repo clones — not in a separate database.
The same agent that maintains the wiki also queries it, using the IDE's native file search/RAG plus explicit markdown links for traversal — no custom embeddings/vector layer.
The wiki must support progressive disclosure: an agent orienting itself on a question starts from a high-level entry point and follows links only as deep as needed, without loading unrelated context. File/folder structure and linking conventions are part of the schema design.
(Entry point structure and entity naming/ID scheme are intentionally left open — to be brainstormed separately before finalizing.)
Curation is autonomous: the agent edits wiki files directly as part of its normal IDE editing flow; changes surface as diffs for the user to review like any other code change. No separate approval workflow needed in the schema.
Checkpoints (staleness/versioning): support a "checkpoint" concept — a named, timestamped snapshot tying the state of the entire wiki to the state of all tracked repos at that moment (e.g., commit SHA on each repo's main branch at snapshot time). A system-of-systems-level analog to a git commit: "this is what we knew, and what the code looked like, as of checkpoint X," and later "what's changed since checkpoint X." Entities reference the checkpoint(s) they were last verified against.
Provenance: track provenance per fact/field within an entity (not just per-file), so the agent knows whether information came from direct code inspection, a user conversation, or an imported document — while keeping the mechanism lightweight. Consider whether grouping fields into a few provenance-bearing sections per entity is a reasonable middle ground versus per-field tracking.
HEAD entity: a singleton entity that is the schema-of-the-schema — the agent-librarian's handbook. It defines all entity types, their properties, and relationship types, and formally defines the checkpoint and provenance mechanisms. The agent can discover and evolve this schema over time.
Entity Types Identified So Far
(Uneven level of detail below is intentional — some entities were discussed in depth, others only named and roughly placed; part of the task is producing a consistent, well-formed schema from this raw material, not assuming the level of detail reflects relative importance.)
Repo — source repository; properties include tech stack, external dependencies (as listed properties, not their own entities)
Service — a deployable microservice/app; related to but distinct from Repo (allow 1:many or many:1, e.g. monorepos); has Endpoints; properties include monitor/dashboard URL, Swagger/API docs URL; supports aliases
Endpoint — belongs to exactly one Service
Capability — a business/technical capability delivered by Service(s)/Flow(s), many-to-many; supports aliases
Flow — an ordered, sequence-diagram-style trace across Endpoints/Services; purely cross-cutting, no containment relationship to Service/Endpoint
Use Case — a higher-level scenario served by Flow(s), many-to-many; supports aliases
Team/Owner — owns Repo(s)/Service(s), many-to-many (may include primary + secondary owners); represents owners and SMEs; supports aliases
External System — black-box outside application; belongs to exactly one Domain, but that relationship is optional/nullable until enough is known to place it
Data Store — a specific instance of persisted state; Services read/write Data Stores, many-to-many, directional
Event/Topic/Channel — a named message stream; Services publish/subscribe, many-to-many, directional
Environment — a deployment target; derived from discoverable deployment config in repo contents (e.g., manifests, env files, CI/CD deploy configs) — if no such config exists for a repo, no Environment entity is created for it; Services run in Environment(s), many-to-many; Configuration/Feature Flags may be scoped per Environment
Domain — an enterprise-level grouping. One instance represents "our domain" (all in-boundary Repos/Services) and is fully populated; other instances represent external/outside domains and are sparsely populated, filled in as discovered. Domain does NOT relate to Capability — Capabilities are ours, delivered by our Services; we don't track other domains' capabilities in the same structured way. Domains do not nest. Every Domain entity supports an informal prose header — free text for qualitative/uncertain knowledge (known facts, constraints, key human contacts) alongside structured fields. This prose-header pattern should be considered as a general convention available to other entities with incomplete knowledge (e.g., External System, Glossary Term), not just Domain.
Interface/Contract Reference — a lightweight pointer noting that two Endpoints (or an Endpoint and an External System's known interface) are meant to align, without storing the actual payload shape; the entity itself is the link, so no separate generic relationship type is needed on top of it
Configuration/Feature Flag — belongs to Service(s), possibly scoped per Environment
Schedule/Job — a cron-like/batch process, distinct from Endpoint since nothing calls it directly; belongs to a Service; may read/write Data Store(s) or call Endpoints
Glossary Term — plain-language definition of domain jargon/acronyms; supports aliases
HEAD — singleton; the schema/handbook (see above)
Aliases
Rather than a separate cross-linking relationship, aliases are a simple array property (1-to-many) on human-nameable entities: Service, Capability, Domain, Glossary Term, Use Case, Team/Owner. This lets the agent recognize colloquial references (e.g., "the chat service," "the orchestrator") encountered in informal sources like meeting transcripts or email threads, and resolve them back to the canonical entity.
Relationships Summary
(Directionality noted where it matters.)
Domain (external instance) → contains External System(s)
Repo → produces Service(s) (1:many or many:1)
Service → exposes Endpoint(s) (strict 1:many)
Service(s)/Flow(s) → deliver Capability (many-to-many)
Flow → traverses Endpoints/Services in order (cross-cutting, no containment)
Flow(s) → serve Use Case (many-to-many)
Team/Owner → owns Repo(s)/Service(s) (many-to-many)
Service ↔ Data Store (read/write, many-to-many, directional)
Service ↔ Event/Topic/Channel (publish/subscribe, many-to-many, directional)
Service ↔ Environment (many-to-many)
Service → depends on External System(s) (directional)
Configuration/Feature Flag → belongs to Service(s), optionally scoped per Environment
Schedule/Job → belongs to a Service; may touch Data Store(s)/Endpoint(s)
HEAD → governs all entity types and relationships (schema authority, not a peer relationship)
Task
Define a concrete schema — entity types, their attributes/frontmatter fields, relationship/linking conventions, checkpoint mechanism, and provenance mechanism — realizing the entities and relationships above, including:
File/folder organization supporting progressive disclosure
Example frontmatter schema per entity type
The checkpoint mechanism (tying wiki state to repo commit state over time)
The provenance mechanism (per-fact or per-section, source: code inspection / user conversation / imported document; confidence; last-verified checkpoint)
The HEAD entity's structure as schema-of-the-schema
Rationale for the progressive-disclosure linking strategy and for any structural decisions where this brief leaves room for interpretation
Output Format
Respond as structured Markdown (using headers for navigation), with YAML code blocks for every concrete artifact — example frontmatter, the HEAD schema definition, checkpoint records, provenance blocks, etc. — so those blocks can be copied directly into the real wiki. A Mermaid diagram is acceptable for the entity-relationship overview, since this is a one-time planning document rather than a wiki page the agent will maintain long-term. Prose sections should carry the rationale and any notes on how ambiguity or gaps in this brief were resolved.
Output should include: the entity/relationship model, an example file/folder layout, an example frontmatter schema per entity type, and rationale for key design choices — including how it resolved any ambiguity or gaps left in this brief.
Output should be written to a new file at the workspace root called initial-plan.md
