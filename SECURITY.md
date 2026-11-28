# Security policy

PermaNexus is a research prototype. It simulates registers and storage write budgets in memory; it does not access real hardware, MMIO, or physical storage. Please read the limits below before judging the severity of a finding.

## Reporting a vulnerability

Do not post exploit details, proofs of concept, or sensitive data in a public issue.

1. Open the repository's **Security** tab and choose **Report a vulnerability** (GitHub private vulnerability reporting), if the option is shown.
2. If it is not shown, open a public issue titled "Security contact request" that contains no technical detail. A maintainer will arrange a private channel.

Please include the affected component and commit, the preconditions, reproduction steps, and the observed versus expected behavior. This is a volunteer-run research project: we aim to acknowledge reports promptly but give no response-time guarantee.

## Supported versions

Only the latest commit on `main` is supported. There are no tagged releases and no production deployment.

## Known limits (not vulnerabilities by themselves)

These are documented design boundaries. A report that only restates one of them is a roadmap item, not a vulnerability; a way to bypass the stated mitigation is a vulnerability.

- The C++ simulator server is unauthenticated and has no TLS. It must bind only to `127.0.0.1`. Loopback does not authenticate other local processes. Exposing it to a network is unsupported until authentication and TLS exist (roadmap item P006).
- Registers are simulated in RAM. No MMIO, `/dev/mem`, or privileged driver is used, and none may be added without a reviewed safety design.
- The journal checksum (CRC32) detects accidental corruption only. It does not authenticate the file or detect rollback to a valid older copy.
- Durability claims cover only the tested host and filesystem, not physical power loss or a specific microcontroller.
- Wear counters model configured write attempts. They are not measured endurance and do not demonstrate a 100-year lifetime.

## In scope

- Rejected register writes that still mutate state, or compare-and-write that is not atomic.
- Validation bypasses: device allowlist, offset, width, alignment, value range, permissions.
- A wear-planner or journal path that refunds, reactivates, or silently resets a slot without definitive evidence, or that accepts corrupt or incomplete state instead of failing closed.
- Memory-safety problems in the C++ or Rust code, unbounded resource use from a single request, and path or lock-file handling flaws in the journal.
- Dependency or build-pipeline weaknesses, for example an unpinned or unverified source.

## Handling

Keep private any credential, token, key, or personal data you come across. Test only against your own local build. Do not test against systems you do not own.
