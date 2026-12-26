# Tip-of-spec Atto source: construct traceability

Status: **TARGET SOURCE, NOT_EXECUTED.** Written on 2026-12-26 against
[atto-spec](https://github.com/atto-lang/atto-spec) `main` @ `a4902dfb`.
This repository has no compiler-backed CI, so nothing here is executed
evidence.

| File | Role |
| --- | --- |
| `src/identity.atto` | `GrainType` newtype and `GrainId` value class |
| `src/store.atto` | Versioned store with a pure compare-and-swap (`cas`) rule |
| `src/grains.atto` | `serial virtual actor CounterGrain`: pure `decide`, write-through CAS before every acknowledgement |
| `src/silo.atto` | Pure activation table (`route`, `activated`, `begin_deactivation`, `deactivated`) and the `Silo` supervisor |
| `src/main.atto` | The README acceptance scenario end to end |
| `src/gap-fill.atto` | Hot upgrade: only a strictly newer generation of the same grain type |
| `tests/scenarios/orleans_fixture.atto` | Deterministic test of the activation table and CAS (must execute, exit 0) |
| `tests/scenarios/{features,globals,tuples}.atto` | Syntax galleries |

## Bugs fixed in this pass

- **The README invariant could break.** The old `get_or_activate` awaited the
  store load *before* recording the activation, so concurrent callers could
  each spawn a grain for the same identity. Activation is now single-flight:
  the first caller loads and spawns, and later callers park until it is
  published (`Slot.Activating`).
- **The second eviction would have been wrongly fenced.** A reactivated grain
  was seeded with epoch 0, so its next CAS save no longer matched the store.
  Grains now load the store's current version, and every acknowledged write is
  a CAS made before the reply. Eviction therefore has nothing to flush.
- **Eviction could race new calls.** An identity being evicted is now
  `Deactivating`. Calls park until the grain drains, then reactivate it once.
- **Actor rules.** Two same-arity `receive` handlers distinguished only by
  tuple shape, direct actor-state writes, and synchronous calls into the
  supervisor (`directory.activation_count()`) are invalid under
  `decisions/2026-12-22-actor-hop-fences.md`. They are replaced by one typed
  `receive` per actor, sealed `handle_state`, and typed request/reply.
- **`src/gap-fill.atto` did not parse.** Its class was missing `end`.
- **Galleries.** `features.atto` wrote actor state directly, used a `guard`
  block that did not leave the scope, and declared `mut int last = 0`, which
  is invalid under `language/local-binding-mutability-v1.md`.

## Owner rules applied (2026-12-26)

1. **Explicit returns.** A value-producing `{ ... }` block ends with `^ value`.
   Implicit results are allowed only in `if x then y else z fi` and in `::`
   callable bodies (`decide`, `upgrade` and `counter_id` use `::`).
2. **`using ... as @name` / `as mut @name`.**
3. **Ownership sigils at call sites only** (`take! call.reply`). There are
   none in signatures, and no `borrow!`.
4. **Paren-free callable members.** Checks use `check::do cond, "why";` and
   `assert.equal::do a, b;`; bare calls inside expressions are grouped:
   `(ids.counter_id::do 1)`. `tests/scenarios/tuples.atto` exercises `::do`,
   `::call`, `::apply`, `::partial ::, b` and `::signature!`. A bare call whose
   first argument would start with `(` is avoided: that reads as a
   conventional call (`language/unparenthesized-invocation-v1.md`).

## Constructs used, and where they are specified

| Construct | Spec source |
| --- | --- |
| `define serial virtual actor ... receives A \| B` | `spec/20-virtual-actors-directory-inspection.md`, `spec/05-actors-and-state.md` |
| Sealed `handle_state(critical-read \| critical-write ...)` | `decisions/2026-12-22-actor-hop-fences.md` |
| Typed request/reply, detached replies (`mail.detach_reply()`, `settle`), `request_to` forwarding | `language/actor-job-envelope-v1.md` |
| `define supervisor`, `spawn_actor(..., restart: #permanent)`, `spawn ... with { init resources }` | `spec/13-supervisor-hierarchies.md`, `language/actor-spawn-options-v1.md` |
| Delayed self-messages for idle sweeps | `language/timers-and-sleep-v1.md` |
| `terminate!` | `language/actor-lifecycle-bang-v1.md` |
| `define newtype`, `define value class`, `eq` | `language/opaque-newtypes-bounds-const-generics-v1.md`, `language/value-classes-v1.md` |
| `requires` / `ensures`, `::` bodies, `^` | `language/design-by-contract-v1.md`, `language/callable-body-styles-v1.md`, `language/return-shorthand-and-sequences-v1.md` |
| Map literals and `with_entry` / `without`, `with { }` copy-update, list spread | `language/inline-collection-literals-v1.md`, `language/with-copy-update-v1.md`, `language/collection-slice-spread-v1.md` |
| Typed `match<T>` with `on P ->`, `is T as x`, ADT payload discard `Err()` | `language/typed-match-switch-arms-v1.md`, `language/adt-payload-discard-patterns-v1.md` |
| `::do`, `::call`, `::apply`, `::partial`, `::signature!` | `language/callable-invocation-intrinsics-v1.md`, `language/unparenthesized-invocation-v1.md` |
| `task<T> { }`, `TaskFuture`, `trap!`, `defer`, `unless`, `guard` | `language/typed-task-payload-sync-v1.md`, `language/trap-result-v1.md`, `spec/ifnot-unless.md`, `spec/29-guard.md` |
| `#[test]`, `import assert from std.assert;` | `language/unified-annotations-attributes-v1.md`, `language/standard-assert-module-v1.md` |

## Surfaces assumed but not yet named by the spec

`mail.detach_reply()` / `Reply.settle`, `ActorRef.request_to(message, reply)`,
`actors.self_ref().send_after`, and the test-only helpers
`actors.Reply.detached_for_test()` and `ActorRef.placeholder_for_test()`.
