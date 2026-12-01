# atto-orleans-demo.atto

Virtual actor identities, activation, deactivation and durable state using Atto durable objects.

## Proof of concept

Evict an actor, reactivate it on demand and recover its persisted state.

## Related proposals

This project covers the scope proposed under `atto-virtual-actors.atto`.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap — Virtual actors and durable activation

**Target:** Virtual actors and durable activation. This section is a proposed implementation plan; existing status and executed evidence above remain authoritative. Unimplemented capabilities must be reported explicitly.

### Architecture

- identity registry
- activation cache
- durable state store
- dispatcher

Keep application state in explicit owners, expose typed message/operation contracts, bound queues and resource usage, and isolate I/O behind replaceable adapters. Begin with deterministic in-process fixtures before introducing real transport or persistence.

### First executable demonstration

Evict a counter actor, reactivate it, and recover persisted state with the same logical identity.

### Implementation milestones

1. Define the domain state, operation types, error cases, and a deterministic reference fixture; add an Atto package and entry point if absent.
2. Implement the components above in small modules; wire them into the first demo and compare results with the reference fixture.
3. Introduce actor boundaries, bounded mailboxes, cancellation and explicit ownership where applicable; test overload, duplicate input and invalid transitions.
4. Add applicable persistence/transport adapters and interruption/recovery tests. Keep unsupported dependencies visible rather than silently substituting host-only behavior.
5. Verify the invariant below with property tests and bounded model checking or SMT where practical; document assumptions and counterexamples. Qualify real Atto guest execution on applicable backends, then benchmark fixed workloads.

### Correctness and acceptance

- **Domain invariant:** At most one active generation per identity; acknowledged writes survive modeled eviction.
- Negative cases must reject invalid inputs without unplanned state changes; record deterministic seeds and expected outcomes.
- Measure throughput, p50/p95/p99 latency, peak memory, allocation behavior and relevant domain-specific correctness metrics with pinned workload and toolchain; do not publish estimated results as measurements.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JavaScript targets separately; distinguish executed pass/fail, unsupported, host-only and not executed. AOT and zero-guest-GC are targets where supported, not asserted properties.
- Preserve exact source/compiler SHAs, commands, runner receipts and actual outcomes; zero-step CI is NOT_EXECUTED. Feed missing compiler/runtime/library capabilities into their canonical AttoLang projects.

Suggested layout (adapt to existing code): `src/` domain and adapters, `tests/` fixtures and negative cases, `formal/` models and assumptions, `bench/` pinned workloads, `docs/` architecture and evidence. See [application conformance](https://github.com/atto-poc/atto-poc-conformance) and [Atto specification](https://github.com/atto-lang/atto-spec).
<!-- /atto-poc-roadmap-v1 -->
