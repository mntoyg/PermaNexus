# Contributing to PermaNexus

Thank you for your interest. PermaNexus is a research prototype for extending hardware service life, and correctness and safety matter more than speed of change. It is licensed under [Apache-2.0](LICENSE); by submitting a contribution you agree it is licensed under the same terms.

## Before you start

- Read [README.md](README.md) for the architecture and [feature.md](feature.md) for what is implemented, planned, or still needs design.
- Open an issue before large changes. Items marked **Design required** in `feature.md` (for example P003 and P004) must have an agreed design before any implementation.
- Report security problems privately; see [SECURITY.md](SECURITY.md).
- Be respectful; see the [code of conduct](CODE_OF_CONDUCT.md).
- Contributions must follow [AGENTS.md](AGENTS.md), the shared rules for human and AI contributors.

## Project rules in short

- Write all code identifiers, comments, Markdown, and commit messages in English.
- Preserve published protobuf field numbers and RPC semantics. Reserve removed field numbers and names.
- Do not add MMIO, raw physical addresses, `/dev/mem`, privileged drivers, or any real-hardware access without an authorized, reviewed safety design.
- Keep the simulator bound to loopback. Authentication and TLS must come before any network exposure.
- Never retry writes automatically after a timeout. An unknown outcome stays charged and quarantined until reviewed evidence says otherwise.
- Do not claim demonstrated longevity, power-loss durability, MCU support, or production readiness without evidence.
- Add no dependency without checking that its exact name exists in the official registry. Commit lockfiles and do not bypass signature checks.

## Build and test

Prerequisites and Windows commands are in the README. On Linux or macOS with dependencies installed:

```bash
make check
make test
make test-grpc
```

The Linux CI workflow runs `make check test test-grpc` on every pull request. A change that touches register behavior needs validation, no-mutation-on-rejection, and concurrent-atomicity tests. A transport change needs C++/Rust integration coverage. A test must be able to fail: show that it goes red without your fix.

## Pull requests

1. Keep each pull request to one slice, with a small diff and no drive-by refactors.
2. Run the checks above and report what ran, what was ignored, and what was not run. Do not write "tested" without a run.
3. Update `feature.md`, `README.md`, or the relevant design note when behavior, an interface, or a limit changes.
4. Never commit credentials, tokens, private keys, environment dumps, generated bindings, or build output.
5. Use clear English commit messages. Do not force-push shared branches.

## Using AI assistants

AI-assisted contributions are welcome under the same rules. You are responsible for reviewing and verifying every line you submit.
