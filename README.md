# PermaNexus

PermaNexus explores a polyglot architecture for extending hardware service life. A 100-year lifetime is a research goal; the current implementation does not demonstrate that lifetime.

## Architecture

| Directory | Language | Responsibility | Current status |
| --- | --- | --- | --- |
| `proto/` | Protocol Buffers | Shared versioned contracts | Register transactions, synthetic read-only telemetry, and RAM-only command simulation |
| `src/layer1_actuator/` | C++ / Assembly | Hardware access and low-latency actuation | HPP atomic RAM simulator and benchmarks; no MMIO |
| `src/layer2_permacore/` | Rust | Memory safety and wear-leveling | Allocator-free `no_std` planner core for embedded callers, host journaled planner, safe loopback gRPC client, and demos |
| `src/layer3_omni_agent/` | Go | Concurrent orchestration | Reserved directory |
| `src/layer4_telemetry_ai/` | Python | Predictive telemetry and AI | Reserved directory |

Read [AGENTS.md](AGENTS.md) before changing the project; see [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow, [SECURITY.md](SECURITY.md) to report a vulnerability, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community standards. [feature.md](feature.md) tracks implemented features and the roadmap; [progress.md](progress.md) records daily work, checks, and corrections; [handoff.md](handoff.md) provides context for the next contributor.

## First feature: simulated register transactions

The C++ server binds only to `127.0.0.1`, stores registers in memory, and permits device `simulated-0`. Each value uses its own aligned C++ atomic and one strong compare-and-exchange operation; immutable register descriptors need no shared mutex. Validation covers identity, width, alignment, overflow, expected-value presence, and write permissions. Rejected writes leave state unchanged. Runtime lock-free support is reported by the benchmark rather than assumed for every platform.

| Byte offset | Width | Initial value | Access |
| --- | --- | --- | --- |
| 0 | 8 bits | 0 | Read / compare-and-write |
| 2 | 16 bits | 0 | Read / compare-and-write |
| 4 | 32 bits | 0 | Read / compare-and-write |
| 8 | 64 bits | 0 | Read / compare-and-write |
| 16 | 32 bits | 1 | Read only |

Actuator register state resets on restart. The Rust client only accepts `http://127.0.0.1:<port>`, sets two-second RPC deadlines, and does not automatically retry writes. A timeout does not prove a write failed. TLS, caller authentication, persistent actuator values, real MMIO, and hardware-backed wear-leveling are not implemented. Loopback does not authenticate other local processes.

## Telemetry and Micro-State contracts

`ReadTelemetry` serves immutable allowlisted synthetic fixtures: `simulated-0/core-0` exposes `synthetic-temperature` (42.5 Celsius) and `synthetic-utilization` (0.0 ratio); `simulated-0/core-1` exposes `synthetic-voltage` (1.0 Volts) and `synthetic-unavailable` (returns `UNAVAILABLE`). These are deterministic RAM simulation values, never physical measurements; their timestamp is present epoch-zero fixture metadata.

Micro-State snapshots are separate from registers and wear-planner slots: each component starts `ACTIVE` at revision zero, with a fresh OS-random 16-byte process instance ID. Randomness failure prevents startup. Direct register writes and telemetry reads cannot change these snapshots. The C++ RAM simulator applies the owner-approved state table through `ApplyCommand`; commands change only in-memory Micro-State and have no hardware meaning. The Rust client exposes a one-shot command call with a two-second deadline. The server remains unauthenticated and bound to loopback, so any local process that can connect may issue commands. Client behavior after transport failure remains an unknown outcome; automatic retries and command deduplication are not implemented. See [protocol contracts, fixture semantics, and review gates](proto/README.md).

## Simulated wear-leveling policy

The HPP layer described below accelerates local RAM primitives; it is independent of modeled storage write budgets and does not connect slots to registers.

`wear_leveling::WearLeveler` is an independent, in-memory write-budget planner. It selects a healthy, non-exhausted slot with the lowest `charged_writes / write_limit` utilization, breaking ties by numeric slot ID. Exact u128 cross-products avoid floating-point rounding and u64 multiplication overflow. Selection is O(number of slots), with no allocation per reservation and at most 4096 configured slots.

The shared `permanexus-wear-core` crate contains the bounded selection and reservation rules. With default features disabled it builds as `no_std` and uses no allocator: embedded callers provide a mutable fixed-capacity `SlotSnapshot` buffer. The main PermaCore crate wraps that same core for host use. The append-only filesystem journal remains a separate `std`-based host backend; an MCU persistence adapter, board support, flash driver, and logical-data migration are not implemented. Compile checks on a Windows host do not establish compatibility with a specific MCU target.

Each reservation charges one write immediately and quarantines the selected slot. An exclusive Rust borrow allows one outstanding lease per planner; completing the lease consumes it so it cannot be replayed. Immutable snapshots do not allow callers to modify internal counters.

| Completion | Accounting | Slot eligibility |
| --- | --- | --- |
| `Committed` | Keep the charged write | Healthy, eligible while budget remains |
| `NotWritten` | Refund the reserved write | Healthy; requires authoritative proof that no write occurred |
| `Unknown` | Keep the charged write | Quarantined |
| Dropped or forgotten lease | Keep the charged write | Quarantined |
| Explicit retirement | Preserve existing charges | Permanently excluded from this planner |

Never classify a timeout or uncertain transport failure as `NotWritten`. Quarantined slots have no reactivation API in this version. The planner does not execute writes, retry operations, move data, or map slots to actuator registers. The basic `WearLeveler` is in memory; the optional journal below preserves its counters and health across restart. Counts model configured write attempts; they are not measured endurance, physical wear, or evidence of lifetime improvement.

Run a self-contained simulation without starting the actuator:

```bash
make simulate-wear SIMULATION_ARGS="1000 4 1000"
# Arguments: requested writes, slot count, write limit per slot.
cargo run --locked --release --manifest-path src/layer2_permacore/Cargo.toml --bin wear_simulator -- 1000 4 1000
```

On Windows, use `mingw32-make simulate-wear 'SIMULATION_ARGS=1000 4 1000'` with the same PATH/PROTOC setup as below. The CLI allows up to 100000 requested writes, 1..256 slots, and positive u64 limits. Exhaustion stops the simulation and reports the committed count without exceeding any slot limit. The original gRPC demo remains Cargo's default executable.

## Persistent simulation

`wear_journal::JournaledWearLeveler` holds an exclusive OS file lock and writes a versioned, append-only journal. It flushes reservations before returning a lease and flushes definitive completions before making a slot healthy again. A process that exits after reservation leaves a charged, quarantined slot on the next load. Write/flush failures poison the live journal and stop subsequent mutations.

Initialize a new simulation once, then resume it from another process:

```powershell
.\src\layer2_permacore\target\release\wear_simulator.exe 1000 4 1000 --state state/my-demo.wearlog --init
.\src\layer2_permacore\target\release\wear_simulator.exe 1000 --state state/my-demo.wearlog
.\src\layer2_permacore\target\release\wear_simulator.exe 0 --state state/my-demo.wearlog
```

The final command displays state without reserving any writes. Existing files cannot be overwritten by `--init`. Without `--init`, a missing file is an error, never an implicit reset. Explicit slot-count/limit arguments must match an existing journal. Local `state/` and `*.wearlog` files are ignored by Git; the journal is not included in a fresh clone. Use a trusted directory owned by the operator.

CRC32, sequence checks, and semantic replay reject accidental corruption, incomplete tails, invalid transitions, and oversized files without modifying the source. CRC32 is not authentication, and a valid old copy or whole-record rollback cannot be detected without an external trusted monotonic reference. There is no compaction or quarantine reactivation yet; the bounded journal stops after 1000000 events (about 17 MB at the largest configuration). Persistence adds filesystem I/O that is not included in modeled slot wear.

See [journal format and durability boundaries](src/layer2_permacore/JOURNAL_FORMAT.md). Tests cover process interruption and filesystem errors on Windows, not physical power loss or device-cache behavior. The implementation uses Rust's [file locking and sync APIs](https://doc.rust-lang.org/std/fs/struct.File.html).

## Hardware Performance Programming (HPP)

In this project, HPP means reusable C++17 performance primitives in `src/layer1_actuator/include/hpp/`:

- `register_bits.hpp`: constexpr width/alignment checks and bounded bit replacement without invalid shifts or raw pointers.
- `atomic_register.hpp`: unsigned 8/16/32/64-bit owned RAM values, default 64-byte alignment, sequentially consistent loads/strong CAS, and runtime lock-free reporting.
- `spin_wait.hpp`: bounded CPU hints before scheduler yielding; uses x86 PAUSE where supported and a portable yield fallback. It is not a memory barrier or an RPC retry policy.

Run the optional Release benchmark without Protobuf/gRPC dependencies:

```bash
make benchmark-hpp BENCHMARK_ITERATIONS=100000 BENCHMARK_THREADS=4
```

On Windows with the existing UCRT64 compiler:

```powershell
mingw32-make benchmark-hpp 'CMAKE_FLAGS=-G "MinGW Makefiles"' BENCHMARK_ITERATIONS=100000 BENCHMARK_THREADS=4
.\build\hpp\hpp_benchmark.exe 100000 4
```

Output compares atomic and mutex primitives using equivalent single-thread and contended counter workloads, and measures the validated register-bank path separately. Checksums/final counts are verified. Timing is wall time per completed operation, not a percentile or gRPC latency. No speed threshold gates correctness. See [HPP design and benchmark scope](src/layer1_actuator/HPP.md).

## Prerequisites

- GNU Make, CMake >= 3.24, a C++17 compiler, and Rust/Cargo with stable file locking support (Rust >= 1.89; tested with 1.98).
- Protobuf with proto3 optional support (`protoc` >= 3.15) and gRPC C++ development packages, including CMake configs and `grpc_cpp_plugin`.
- Compiler, Protobuf, and gRPC binaries from a compatible toolchain.

`Cargo.lock` is committed. Generated bindings, local environments, and build products are ignored. Set `PROTOC` for Rust if the compiler is outside `PATH`. CMake accepts dependency locations through `CMAKE_FLAGS`, such as `-DCMAKE_PREFIX_PATH=...` or a toolchain file.

## Build and test

On Linux/macOS with dependencies installed:

```bash
make build
make check
make test
make test-grpc
```

On Windows with MSYS2 UCRT64 and compatible dependencies installed, use PowerShell:

```powershell
$env:PATH = "C:\msys64\ucrt64\bin;$env:PATH"
$env:PROTOC = "C:\msys64\ucrt64\bin\protoc.exe"
mingw32-make build 'CMAKE_FLAGS=-G "MinGW Makefiles" -DCMAKE_PREFIX_PATH=C:/msys64/ucrt64'
mingw32-make check
mingw32-make test 'CMAKE_FLAGS=-G "MinGW Makefiles" -DCMAKE_PREFIX_PATH=C:/msys64/ucrt64'
mingw32-make test-grpc 'CMAKE_FLAGS=-G "MinGW Makefiles" -DCMAKE_PREFIX_PATH=C:/msys64/ucrt64'
```

`test` checks the C++ backend, Rust endpoint policy, wear-leveling invariants, journal restart/corruption/locking/error handling, and simulation CLI. `test-grpc` starts the C++ server on an ephemeral loopback port and checks the Rust client, canonical errors, all widths, 32 concurrent writers, rejected stale writes, and the CLI demo. Ordinary `cargo test` explicitly ignores this integration test because it needs a C++ executable.

To test the C++ backend without gRPC installed, use a separate build directory:

```bash
cmake -S src/layer1_actuator -B build/backend -DPERMANEXUS_WITH_GRPC=OFF
cmake --build build/backend --parallel
ctest --test-dir build/backend --output-on-failure
```

With a multi-configuration generator, add `--config Release` when building and `-C Release` when running CTest. On Windows, add `-G "MinGW Makefiles"` when using the UCRT64 compiler.

## Run the demo

Start `build/actuator/actuator_server` in one terminal (`actuator_server.exe` on Windows; multi-configuration generators may put it under `Release/`). Default port: 50051. `--port 0` chooses an ephemeral port and prints its address.

In another terminal:

```bash
cargo run --locked --manifest-path src/layer2_permacore/Cargo.toml -- http://127.0.0.1:50051
```

The demo reads the 32-bit register at offset 4, compares the current value, writes the next value once, and verifies it. Each successful run increments the register. Concurrent callers can cause an `ABORTED` response or verification failure; the demo does not retry writes.

## Collaboration and budget

All committed Markdown, identifiers, and code comments use English. The owner may request Thai conversations.

The owner requires stopping feature work when observed daily use or a supported conservative estimate reaches 14% of the provider/account's full weekly allowance, then reporting completed work and tomorrow's tasks. This workflow limit does not configure subscription settings. Shared usage, reset boundaries, and unavailable metrics must be recorded honestly. See [AGENTS.md](AGENTS.md).

Cursor can load the root `AGENTS.md` directly. `CLAUDE.md` imports the shared rules for Claude Code. `.aider.conf.yml` loads shared instructions as read-only context and the two daily records as editable files. Existing model choices and credentials are not changed. These files guide agents; they are not a security sandbox or guaranteed quota enforcement. Configuration references: [Cursor rules](https://cursor.com/docs/rules), [Claude project memory](https://code.claude.com/docs/en/memory), and [Aider YAML configuration](https://aider.chat/docs/config/aider_conf.html).

## License

PermaNexus is licensed under the [Apache License, Version 2.0](LICENSE). Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this project is licensed under the same terms, without additional conditions. The license grants no warranty; this research prototype must not be used where hardware safety or data integrity depends on it.
