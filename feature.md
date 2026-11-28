# PermaNexus feature inventory and roadmap

Last updated: 2026-11-03, Asia/Bangkok.

This file tracks delivered capabilities and future work. Daily actions, mistakes, and usage observations belong in [progress.md](progress.md); reproduction commands and contributor context belong in [handoff.md](handoff.md). Security rules are defined in [AGENTS.md](AGENTS.md).

## Status definitions

- **Implemented**: code or infrastructure exists; available verification and limits are recorded below.
- **In progress**: an approved milestone has implementation work completed, with remaining phases and acceptance checks listed.
- **Planned**: next work with acceptance criteria; implementation has not started.
- **Design required**: contracts, scope, or safety decisions must be settled before implementation.
- **Research**: a long-term direction without demonstrated feasibility or a delivery commitment.

The current system simulates owned RAM registers and storage write budgets. A 100-year hardware lifetime remains a research goal. Listing a roadmap item does not authorize privileged hardware operations or network exposure.

## Implemented features

F001-F010 were initially delivered on 2026-10-11; F011 was delivered on 2026-10-25. Verification distinguishes implemented endpoints from contract scaffolding.

| ID | Feature | Implementation and scope | Verification and limits |
| --- | --- | --- | --- |
| F001 | Monorepo and build infrastructure | Four layer directories, shared contracts, [Makefile](Makefile), CMake, locked Cargo dependencies; build, generation, checks, tests, simulation, and benchmark targets. | C++/Rust builds exercised on Windows. Go/Python remain placeholders. |
| F002 | Versioned register RPC contract | [actuator.proto](proto/actuator.proto): reads and atomic compare-and-write with expected-value validation. | Real C++/Rust integration passed; preserve published field numbers and error semantics. |
| F003 | C++ actuator simulator | [register_bank.cpp](src/layer1_actuator/register_bank.cpp) and [server.cpp](src/layer1_actuator/server.cpp): five registers, immutable descriptors, per-register strong CAS, request validation, loopback binding, bounded messages/shutdown. | Checks cover rejected-write immutability, all widths, stale writes, 32 concurrent writers, and independent registers. No MMIO, caller authentication, or persistent register values. |
| F004 | Safe Rust client and demo | [lib.rs](src/layer2_permacore/src/lib.rs) and [main.rs](src/layer2_permacore/src/main.rs): loopback endpoint policy, two-second deadlines, increment-and-verify demo, no automatic write retries. | Endpoint tests and real C++/Rust integration passed. A timeout can have an unknown write outcome. |
| F005 | Simulated wear-leveling planner | [wear-core](src/layer2_permacore/wear-core/src/lib.rs) provides a bounded `no_std`, allocator-free core over caller-provided storage; [wear_leveling.rs](src/layer2_permacore/src/wear_leveling.rs) wraps it for host use. Exact normalized-budget selection, exclusive charged reservations, quarantine, evidence-based refunds, permanent retirement. | Core and host invariant tests pass on Windows; `--no-default-features` host compile/test passes. No MCU cross-target, board, flash adapter, register/slot mapping, data migration, or physical endurance measurement is verified. |
| F006 | Persistent journal and simulation CLI | [wear_journal.rs](src/layer2_permacore/src/wear_journal.rs) and [wear_simulator.rs](src/layer2_permacore/src/bin/wear_simulator.rs): exclusive file lock, flushed append-only events, bounded CRC/sequence/semantic replay, explicit initialization, resume/configuration checks, I/O-failure poisoning. | Tests cover interruption, locking, corruption, incomplete tails, capacity, and I/O errors. Owner resumed 500 writes per slot / 2000 remaining. See [journal specification](src/layer2_permacore/JOURNAL_FORMAT.md); no compaction, authenticated anti-rollback, or quarantine reactivation. |
| F007 | HPP primitives and atomic backend | Three C++17 headers for integer bit validation, aligned owned RAM atomics, and bounded spin hints; optional atomic-link fallback. See [HPP.md](src/layer1_actuator/HPP.md). | Bit-boundary, all-width, alignment, stale-write, and concurrency checks passed on Windows x86_64 GCC. ARM/MSVC/libatomic fallback execution remains unverified. |
| F008 | HPP benchmark | [hpp_benchmark.cpp](src/layer1_actuator/benchmarks/hpp_benchmark.cpp): bounded atomic/mutex single-thread and contended workloads, separate validated-bank workload, checksums, lock-free reporting. | Four benchmark-build CTest checks passed. Two agent-run samples and one owner-reported sample are in HPP.md. No RPC latency, energy, or lifespan measurement; lock-free does not guarantee higher throughput. |
| F009 | Contributor rules and records | AGENTS, CLAUDE, Aider configuration, README, feature inventory, progress, and handoff. English documentation; every AI contributor follows the daily 14-percentage-point weekly-allowance cap per provider/account pool and must stop feature work and update handoff when reached. | Guidance does not enforce a sandbox or provider quota settings. Daily totals must not be invented when metrics are incomplete. |
| F010 | Telemetry and targeted Micro-State protocol | Additive `ReadTelemetry`/`ApplyCommand` RPCs and typed telemetry/command messages. See [protocol contract](proto/README.md). | Wire presence/enum tests passed. ReadTelemetry is implemented by F011; the C++ ApplyCommand RAM handler and one-shot Rust client method are implemented in P001 Phases 1-2. No physical sensors, hardware transition executor, persistent revision store, or wear-planner mapping. |
| F011 | Allowlisted synthetic read-only telemetry | Immutable component/sensor fixtures, finite/unit/ID validation, separate locked per-component ACTIVE/revision-zero snapshots, OS-random 16-byte process identity with startup failure on randomness failure. No register/planner mapping. | Four C++ checks, 22 Rust tests, and two real gRPC integration tests passed; includes failure handling, 32 concurrent RPC readers, restart identity, and unchanged registers. Windows verified; Linux/macOS random paths and physical sensors unverified/out of scope. |

Latest telemetry verification: four C++ checks, 22 Rust tests, and two dedicated C++/Rust integration tests passed on Windows. Ordinary Cargo deliberately ignores both transport tests before the separate run. Earlier HPP benchmark evidence remains in HPP.md; no new performance sample is claimed. Linux/macOS execution and physical power-loss durability remain unverified.

## Planned work and design dependencies

Prioritize contract review and simulation safety before hardware integration. Delivery dates and implementation ownership remain unassigned. Items requiring design are not approved implementation specifications.

| ID | Status | Feature or milestone | Dependencies and acceptance criteria |
| --- | --- | --- | --- |
| P001 | In progress — Phase 3A verified | RAM-only ApplyCommand implementation | Phase 1 C++ handler/tests, Phase 2 one-shot Rust client/targeted real C++/Rust gRPC test, Phase 3A Windows checks, and final diff/whitespace review passed as recorded in `progress.md`. Post-commit transport-loss and induced-deadline behavior remain unverified. Preserve unauthenticated loopback access, planner independence, atomic preconditions, and no-retry semantics. Hardware and external network behavior remain out of scope. |
| P002 | Planned | HPP portability and representative measurements | Execute checks on intended platforms, including ARM/MSVC and required atomic-link fallback; gather repeated representative timing distributions before changing alignment, memory order, or defaults. |
| P003 | Design required | Journal durability, integrity, and compaction | Review target filesystem/device flush behavior; design authenticated metadata, a trusted monotonic reference, bounded compaction, and interruption recovery preserving charges/quarantine. CRC alone is insufficient. |
| P004 | Design required | Quarantine reconciliation | Specify authoritative evidence and auditable transitions. Unknown outcomes remain charged and quarantined until evidence supports a reviewed decision; never silently reactivate slots. |
| P005 | Design required | Logical placement and wear-aware migration for embedded/MCU and Linux edge targets | After P001/P003/P004, define logical-data ownership, bounded-buffer sizing, platform-specific persistence, movement, consistency, and recovery invariants; validate on a mock backend for both target classes before device-backed writes. |
| P006 | Design required | Authenticated transport | Define local caller identity and TLS/authentication policy. Verify unauthorized requests cannot mutate state before any endpoint is exposed beyond loopback. |
| P007 | Design required | Go Omni Agent orchestration | After P001, define bounded concurrency, cancellation, deadlines, ownership, and unknown-outcome handling. Require integration coverage before orchestrated actuation. |
| P008 | Design required | Python telemetry and prediction | Define schema, provenance, retention, and evaluation data; demonstrate reproducible prediction quality. Predictive control requires a separate reviewed actuation policy. |
| P009 | Design required | Hardware actuator backend | Requires explicit owner authorization and reviewed device-specific safety design. Validate register side effects, supported atomicity, ordering, and recovery on approved targets before access. |
| P010 | In progress — license added 2026-11-29 | Project license | Owner selected Apache-2.0 on 2026-11-29; the unmodified official text is in [LICENSE](LICENSE) and both Cargo manifests declare `license = "Apache-2.0"`. [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) added 2026-11-29. GitHub private vulnerability reporting enabled 2026-11-29. [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) added 2026-11-29. Remaining: optional per-file SPDX headers. |
| P011 | Research | Long-term hardware service-life validation | Establish measurable endurance, energy, reliability, and maintenance evidence on intended devices. Simulation and benchmarks do not demonstrate 100-year longevity. |

## Maintenance rules

Keep IDs stable; never reuse removed IDs. Record completion dates and evidence when changing status. Update this file whenever capabilities, limitations, or agreed plans change, together with progress and handoff. Do not mark a feature implemented solely because a directory, plan, or generated interface exists. Preserve AGENTS.md security rules when revising the roadmap.
