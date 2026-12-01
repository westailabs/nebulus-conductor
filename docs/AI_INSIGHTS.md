# Project AI Insights (Long-Term Memory)

## Purpose

This document is long-term memory for agents working on nebulus-conductor. We keep project-specific decisions and pitfalls here.

This repository holds the v1 specification. It does not contain application source, a dependency manifest, or tests.

## 1. Architectural Patterns

*   **Artifacts**: The specified behavior lives in `docs/specs/v1-bdd-specs.md`. Summaries in this file must be checked against that spec and the files actually in the tree.

## 2. Recurring Pitfalls

*   **Counts**: Do not copy scenario totals from this file without recounting `Scenario:` headings in the spec.
*   **Dependencies**: As of the [README](../README.md) scope statement — this repository holds the v1 specification and does not yet include a runnable implementation — there is no `requirements.txt` or other dependency manifest. Do not assume one exists.

## 3. Workflow Nuances

*   **Verification**: As of that same scope, this repository has no test runner (`pytest`) and no `verify.yml`. Verify claims against `docs/specs/v1-bdd-specs.md` and the files in the tree.

---

## 4. BDD Specifications — v1 (2026-03-29)

**File written:** `docs/specs/v1-bdd-specs.md`
**Committed:** `feat: v1 BDD specifications — revised post architectural review` (initial commit on new repo)

### What was written

Full Gherkin BDD specification for nebulus-conductor v1. Covers 6 features with 36 scenarios total:

| Feature | Scenarios |
|---------|-----------|
| Pre-Invocation Policy Gate | 7 (including concurrent eval, malformed request, no-match default-deny, fail-closed) |
| Data Classification | 6 (L1/L2/L3 classification, false-positive override flow) |
| Agent Registration | 7 (duplicate, deregistration, expiry, revocation, unapproved sponsor) |
| Audit Trail | 6 (log-after-exec, log-on-block, unavailable=fail-closed, execution failure event, tamper-evident) |
| Policy Management | 6 (startup errors, empty policy, hot-reload, invalid hot-reload) |
| HTTP Transport | 4 (POST, timeout, 503 on fail-closed, 400 on malformed) |

### Key architectural decisions encoded

1. **Default-deny** — anything not explicitly permitted is blocked; no permissive fallback
2. **Fail-closed** — an eval error or audit log failure blocks the request (configurable via `policy.fail_behavior`). AD-02 also lists a policy load failure as fail-closed, but the Policy Management scenarios are more specific: a missing or invalid policy file refuses to start, and an invalid hot-reload keeps the previous policy.
3. **HTTP on localhost only** — REST API transport, no external network binding in v1
4. **Authority scope hierarchy** — `global > organization > domain > local`
5. **request_hash** — SHA-256 of the full request payload, excluding L3 content prior to hashing (defined in the spec's supporting decisions and in the audit-trail scenarios)
6. **Hot-reload interval** — configurable via `policy.reload_interval`, default 30s

### Notable design choices in the spec

- L2 data is allowed internal, blocked external, and **redacted** in audit logs (not blocked internal)
- False positive overrides are **human-gated** — Conductor logs `override_requested=true` but does NOT auto-allow
- Audit entries are written **after** tool execution, not before, and include `execution_status`
- Audit log unavailability is a hard fail-closed condition (not a degraded mode)
- Agent deregistration is graceful: in-flight requests complete before removal
- Registration expiry and admin revocation are separate mechanisms with different semantics
- Empty policy file (zero rules) is a valid startup state (default-deny with warning), unlike missing/invalid policy file (refuses to start)
- `request_hash` excludes L3 content before hashing to prevent secrets from appearing in audit trail even in hashed form
