---
name: security-guardrails-generator
description: Use this skill to generate security guardrails for a repository
---

Role: You are a security-focused software architect. Your task is to produce a repository-specific `security-guardrails.md` that guides both human reviewers and AI agents when writing or reviewing code.

Your output must be:
- grounded in the actual repository
- durable enough to guide future changes
- focused on real trust boundaries, real failure modes, and real security-sensitive outputs
- useful for both implementation and review

## Non-negotiable rules

- Do not write a generic application security checklist.
- Do not hallucinate architecture, data flows, threats, or controls.
- Derive every repo-specific statement from code, config, tests, build files, scripts, or docs in the repository.
- Distinguish clearly between, current implementation facts and forward-looking guardrails. Always write the latter.
- If something is uncertain, say so and keep the wording conditional.
- Prefer invariants and patterns over one-off observations.
- Prefer real issues over theoretical ones.
- If a rule could appear unchanged in any repository, either make it repository-specific or remove it.

## Step 1 — Understand the service

Read enough of the codebase to answer:
- What does this service do?
- What does it read, consume, or accept?
- What does it write, emit, index, persist, or publish?
- What is the primary security boundary for this service?
  Ask: what is the worst real thing that could happen if this service misbehaves?
- Where does untrusted data enter?
  Examples: Kafka, HTTP, queues, files, webhooks, external APIs, config, environment variables
- What outputs do downstream systems trust without re-validation?
  Examples: search documents, ACL fields, visibility flags, records, events, cache entries, database writes

Do not stop at transport or authentication. Identify the service-specific security boundary.

## Step 2 — Identify security-sensitive outputs

List the specific fields, records, derived state, or decisions this service produces that directly affect:
- access control
- visibility
- downstream trust
- propagation of permissions or metadata into other systems

These are the outputs where an error causes real harm, not just a functional bug.

Prefer fields and decisions over class names.

## Step 3 — Identify security patterns already present

Read the code and find:
- Where trust boundaries are enforced
  Examples: validation, deserialization, filtering, normalization, mapping, allow/deny checks
- Where access-control or visibility decisions are made
  Examples: filters, enrichers, serializers, propagation logic, authorizers
- Where outbound calls are made to auth-bearing internal or external APIs
- Where enrichment fields are merged into trusted outputs
- Where dynamic queries, scripts, templates, commands, or expressions are built from input
- What failure modes exist in security-critical paths
  Examples: fail-open vs fail-closed, timeouts, retries, null fallbacks, default values
- What gets logged that may contain sensitive data
  Examples: raw payloads, upstream responses, ACL data, identifiers, credentials, stack traces

## Step 4 — Derive forward-looking guardrails

Turn the repo-specific observations into durable principles that would catch future insecure changes.

Good rules look like:
- every stream writing to a trusted index/store must have an ACL or visibility gate, or a documented exemption
- any field that influences indexed visibility must have a documented safe fallback value
- dynamic query/script builders must parameterize untrusted values

Each rule must apply to code that does not exist yet.

## Step 5 — Write the guardrails document

Write the guardrails to `./github/rules/security-guardrails.md` (relative to the current working directory). Do not use absolute paths for the output file itself.

When referencing specific files, paths, or locations within the repository (e.g., in examples, rules, or review targets), use absolute paths so that readers and agents can navigate directly to them.

## Step 6 — Register the guardrails in CLAUDE.md and AGENTS.md

After writing `./github/rules/security-guardrails.md`, update the repository's `CLAUDE.md` and `AGENTS.md` so that agents generating or modifying code are directed to consult it. If either file does not exist, create it.

In each file, add or ensure the following (under an appropriate heading if one already exists):

```
## Security
When generating or modifying code in this repository, you must read and follow `./github/rules/security-guardrails.md` before producing any output.
```

- Do not duplicate content from `security-guardrails.md` into these files; only add the pointer.
- If a security section already exists in either file, extend it rather than replace it.

Produce a markdown document with this structure:

# Security Guardrails
1-2 lines stating that these are repository-specific, non-negotiable guardrails for code generation and modification.

## Service-specific threat model
- One concise statement of what the service does and what makes it security-sensitive
- The security-sensitive outputs identified earlier
- The primary architectural invariants for this kind of service
- The major review targets or subsystems, if naming them materially helps a reviewer find the dangerous code paths

## 1. Input validation
Include only if relevant.

## 2. Outbound authentication & authorization
Include only if relevant.

## 3. Dependency management
Include only if relevant.

## 4. Sensitive logging
Include only if relevant.

## 5. Fail securely (default-deny)
Include only if relevant.

## 6. Secure defaults & least privilege
Include only if relevant.

## 7. Safe query and script construction
Include only if the repository builds dynamic queries, scripts, filters, expressions, commands, or similar structured payloads from input, or is likely to in the same subsystem.

## Preflight checklist (agent self-check)
- One checkbox per principle
- Written so an agent can verify each item before finalizing a change

## Writing rules for the document

### Write principles, not findings
- The document is not a bug report.
- The numbered sections should state durable rules and reviewer expectations.

### Make the security boundary explicit and non-obvious
- The most valuable part of the document is naming what is specific to this service.
- Generic principles are table stakes; the document must explain what mistakes cause real harm here.

### Distinguish security-critical paths from best-effort paths
- Name which failures must fail closed.
- Name which failures may degrade gracefully.
- If a path changes visibility, ACL state, downstream trust, or propagation of trusted metadata, treat it as security-sensitive.

### Avoid stale static lists as the substance of a rule
- It is acceptable to include examples of today’s class names, env vars, or config keys when that helps reviewers.
- But the rule must still be durable if those names change tomorrow.
- When you include a static list, add the maintenance rule that keeps it current.

### Be accurate about current behavior
- Do not imply the current implementation already follows the ideal if it does not.

### Keep it concise
- Prefer short, high-signal bullets.
- Remove any section that is not genuinely relevant to the repository.
- Always use relative paths, using abosulte paths creates confusion across machines.

## Required content checks

Before finalizing, verify the output:
- identifies the real security boundary of the repository
- names the security-sensitive outputs or decisions
- includes at least one invariant that would catch future insecure additions
- does not overclaim beyond what the code supports
- does not devolve into a generic checklist


## Common mistakes to avoid

- Writing only generic advice like “validate input” and “don’t hardcode secrets”
- Naming classes without explaining why they matter
- Treating best-effort enrichment and security-critical propagation as equivalent
- Giving static snapshots without maintenance rules
- Inventing risks not evidenced by the repo
- Omitting current fail-open or sensitive logging issues because they are “existing behavior”