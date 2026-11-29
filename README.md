# Nebulus Conductor

Not an agent runtime. A policy check that runs before an AI agent calls a tool, and allows the call only when a rule says it may.

This repository holds the v1 specification for Conductor, a pre-invocation policy gate we are building at West AI Labs. It does not yet include a runnable implementation.

## What v1 specifies

When an agent wants to call a tool, the v1 specification has it ask Conductor first. Conductor evaluates the request against a loaded policy and returns allow or block.

The v1 specification covers six features:

- **Policy gate** — default-deny. A call with no matching rule is blocked. If evaluation fails or the audit log is unavailable, Conductor fails closed and blocks the request. That stance is configurable per deployment via `policy.fail_behavior`. AD-02 also lists a policy load failure as fail-closed, but the Policy Management scenarios are more specific: a missing or invalid policy file refuses to start, and an invalid hot-reload keeps the previous policy.
- **Data classification** — L1 (internal) may flow. L2 (sensitive) is allowed internally, blocked externally, and redacted in audit logs. L3 (restricted/secret) is blocked from egress. False-positive overrides are human-gated: Conductor records that an override was requested and does not auto-allow.
- **Agent registration** — only registered agents whose registration hasn't expired or been revoked may submit requests. Registrations expire (default 24 hours). An admin can deregister an agent (in-flight requests finish first) or revoke it immediately. External bridge agents need an approved sponsor.
- **Audit trail** — append-only and tamper-evident. Allowed calls are logged after execution, including `execution_status`. Blocked calls are logged as well. `request_hash` is a SHA-256 of the request payload with L3 content removed, so secrets are not hashed into the log.
- **Policy management** — a missing or invalid policy file refuses to start. A valid file with zero rules starts in default-deny and logs a warning. Policy can hot-reload; an invalid reload is rejected and the previous policy stays in effect.
- **HTTP transport** — in v1, a localhost-only REST API. A valid POST returns HTTP 200 with a JSON allow/block decision. Fail-closed returns 503. A malformed request returns 400 and is not evaluated.

The full Gherkin scenarios are in [docs/specs/v1-bdd-specs.md](docs/specs/v1-bdd-specs.md) (36 scenarios, revised 2026-03-29 after an architectural review).

## How v1 is designed to work

Under the v1 specification, agents submit a tool-call request with an HTTP POST to a Conductor endpoint bound to localhost. Conductor matches the request against the loaded policy and returns a JSON body with the decision, a reason when the call is blocked, a `request_id`, and a timestamp. Authority scopes, when they conflict, follow `global > organization > domain > local`. Each evaluation is independent and does not mutate shared policy state.

TODO: the v1 specification does not define the HTTP path, listen port, or policy file format. Those will be documented here when they are specified or implemented.

## Requirements

TODO: this repository does not yet contain application source, a dependency manifest, or tests, so runtime requirements are not documented.

## Quick start

There is no installable entry point in this repository yet. To read the intended v1 behavior:

```bash
git clone https://github.com/westailabs/nebulus-conductor.git
cd nebulus-conductor
```

Then see [docs/specs/v1-bdd-specs.md](docs/specs/v1-bdd-specs.md).

## Configuration

These keys are named in the v1 specification. They are not implemented in this repository.

| Key | Specified default | Role |
|-----|-------------------|------|
| `policy.fail_behavior` | fail-closed | What to do when evaluation, audit logging, or policy load fails |
| `policy.reload_interval` | 30s | How often to check the policy file for changes |
| `registry.ttl` | 24h | How long an agent registration lasts |
| `conductor.eval_timeout_ms` | 500ms | Evaluation timeout in milliseconds; a timeout is treated as an eval failure (fail-closed) |

TODO: the specification does not define a config file format or environment-variable names.

## Status

Specification. The v1 BDD document was revised on 2026-03-29 after an architectural review. This repository does not yet include application source, tests, or a package manifest.

## License

[MIT](LICENSE). Copyright (c) 2026 West AI Labs.
