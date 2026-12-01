# atto-sensor-fusion.atto

Combine asynchronous virtual sensor measurements into a time-aligned state estimate.

## Proof of concept

Drop one sensor stream and compare estimates against synthetic ground truth.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Combine noisy synthetic observations and compare estimated state with known truth.

### Architecture
- synthetic sensor sources
- time alignment
- estimator
- reference model

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Numeric tolerance and out-of-order policy documented; no live safety use.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Synthetic sensor sources, timestamp aligner, estimator, state history. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Implement simple 1D/2D tracking with known synthetic truth and bounded Kalman-style update; handle missing/out-of-order observations with explicit policy.

### Executable acceptance workload
Generate noisy samples, compare estimate to numeric reference and evaluate dropout; reject nonfinite inputs.

### Formal obligations
Finite state, covariance constraints within numeric tolerance, monotonic published timestamp. Document bounds, assumptions and counterexamples.

### Benchmark
Estimation error, updates/sec and latency. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
