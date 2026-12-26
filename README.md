# atto-orleans-demo.atto

Virtual actor identities, activation, deactivation and durable state using Atto durable objects. Like Microsoft Orleans.

## Proof of concept

Evict an actor, reactivate it on demand and recover its persisted state.

## Related proposals

This project covers the scope proposed under `atto-virtual-actors.atto`.

## Status

**Tip-of-spec Atto implementation (2026-12-26, TARGET SOURCE, NOT_EXECUTED).** `src/` implements the scenario above: single-flight activation, write-through CAS state, eviction that drains before forgetting, and on-demand reactivation. `tests/scenarios/orleans_fixture.atto` tests the activation rules deterministically. See [docs/TIP_CONSTRUCTS.md](docs/TIP_CONSTRUCTS.md) for the construct map and the bugs fixed (including concurrent double activation).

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

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

### Component ownership and interfaces
Identity directory; activation coordinator; grain mailbox; versioned store; eviction timer. Define typed operations and explicit success/error results; keep mutable domain state actor-local. Interfaces are planned, not claims of existing APIs.

### Implementation algorithm and sequencing
Use logical (type,key) identities and an activation epoch. Serialize activation per key; load versioned state before publishing the activation. Persist via compare-and-swap before acknowledging a mutation; fence stale writers. Implement idle eviction and retry with request IDs.

### Reproducible acceptance scenario
Increment grain A ten times, evict it, issue 20 concurrent calls, and assert exactly one new activation and state 30; inject persistence failure and stale writer.

### Formal verification obligations
Model two coordinators, activation lease expiry, and durable version CAS; prove no two generations can commit for the same logical identity under assumed store semantics. Record the state space, fairness and failure assumptions, solver version, and counterexample traces. Model checking does not certify the compiled implementation without refinement evidence.

### Performance experiment
Measure cold/warm activation latency, idle memory and persistence throughput. Compare against a deterministic single-process baseline using identical inputs; report raw samples, warmup, resource ceilings and exact source/compiler hashes.

### Delivery gates
- P1: implement a pure deterministic Atto fixture with a failing negative test and a package entry point.
- P2: connect the actual actor/runtime adapter and run the scenario above; no host-only substitution.
- P3: add fault injection and bounded formal checks; qualify applicable backends independently, then publish AOT/zero-guest-GC evidence only when measured.
- Record unsupported capabilities in canonical compiler/runtime issues. Existing README status remains authoritative.
<!-- /atto-poc-implementation-v2 -->
